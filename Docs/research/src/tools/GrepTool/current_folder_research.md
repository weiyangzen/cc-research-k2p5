# GrepTool 研究文档

## 1. 场景与职责

### 1.1 核心定位
GrepTool 是 Claude Code 的核心文件内容搜索工具，基于 ripgrep (rg) 实现高性能正则表达式搜索。它是代码库探索、代码理解、重构分析等任务的基础设施。

### 1.2 使用场景
- **代码搜索**: 查找特定函数、类、变量或模式的定义和引用
- **代码分析**: 分析代码结构、依赖关系、调用链
- **重构准备**: 定位需要修改的所有代码位置
- **问题排查**: 查找错误日志、异常处理、调试信息
- **代码审查**: 检查特定模式的使用情况（如 TODO、FIXME）

### 1.3 与相关工具的协作关系
- **GlobTool**: 文件路径搜索（按文件名），GrepTool 专注于文件内容搜索
- **FileReadTool**: GrepTool 定位文件后，FileReadTool 负责读取详细内容
- **BashTool**: 系统提示明确禁止通过 BashTool 调用 `grep` 或 `rg`，必须使用 GrepTool
- **AgentTool**: 对于需要多轮搜索的开放式探索任务，建议使用 AgentTool 而非直接使用 GrepTool

### 1.4 工具注册与可用性
- 工具名称: `Grep` (代码中常量 `GREP_TOOL_NAME`)
- 注册位置: `src/tools.ts` 通过 `getAllBaseTools()` 注册
- 条件排除: 在 Ant-native 构建中，如果启用了嵌入式搜索工具 (`hasEmbeddedSearchTools()`)，GrepTool 和 GlobTool 会被排除，因为 Bash 中的 `find`/`grep` 已被别名到嵌入式 bfs/ugrep
- 异步 Agent 允许列表: `ASYNC_AGENT_ALLOWED_TOOLS` 包含 `GREP_TOOL_NAME`

---

## 2. 功能点目的

### 2.1 输入参数 (Input Schema)

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| `pattern` | string | 是 | - | 正则表达式搜索模式 |
| `path` | string | 否 | CWD | 搜索路径（文件或目录） |
| `glob` | string | 否 | - | Glob 模式过滤文件（如 `"*.js"`） |
| `type` | string | 否 | - | 文件类型过滤（如 `"js"`, `"py"`） |
| `output_mode` | enum | 否 | `files_with_matches` | 输出模式: `content`/`files_with_matches`/`count` |
| `-B` | number | 否 | - | 匹配前行数（仅 content 模式） |
| `-A` | number | 否 | - | 匹配后行数（仅 content 模式） |
| `-C`/`context` | number | 否 | - | 匹配前后行数（仅 content 模式） |
| `-n` | boolean | 否 | true | 显示行号（仅 content 模式） |
| `-i` | boolean | 否 | false | 忽略大小写 |
| `head_limit` | number | 否 | 250 | 结果数量限制（0=无限制） |
| `offset` | number | 否 | 0 | 结果偏移量（分页） |
| `multiline` | boolean | 否 | false | 启用多行模式（rg `-U --multiline-dotall`） |

### 2.2 输出模式详解

#### 2.2.1 `files_with_matches` (默认)
- 返回匹配的文件路径列表
- 结果按修改时间排序（最新的在前）
- 测试环境下按文件名排序以确保确定性
- 输出包含文件数量和路径列表

#### 2.2.2 `content`
- 返回匹配行的实际内容
- 支持上下文行（-B/-A/-C）
- 支持行号显示（-n）
- 路径转换为相对路径以节省 token

#### 2.2.3 `count`
- 返回每个文件的匹配计数
- 格式: `filepath:count`
- 汇总总匹配数和文件数

### 2.3 安全与权限

#### 2.3.1 权限检查流程
1. **路径验证**: 检查路径是否存在（ENOENT 时提供建议）
2. **UNC 路径防护**: 跳过 UNC 路径的文件系统操作以防止 NTLM 凭证泄漏
3. **读取权限检查**: 通过 `checkReadPermissionForTool` 检查文件读取权限
4. **权限匹配器**: 支持通配符模式匹配（`preparePermissionMatcher`）

#### 2.3.2 自动排除的目录
以下版本控制目录自动排除以避免噪音：
```typescript
const VCS_DIRECTORIES_TO_EXCLUDE = [
  '.git', '.svn', '.hg', '.bzr', '.jj', '.sl'
]
```

---

## 3. 具体技术实现

### 3.1 核心数据结构

#### 3.1.1 输入 Schema (Zod)
```typescript
const inputSchema = z.strictObject({
  pattern: z.string(),
  path: z.string().optional(),
  glob: z.string().optional(),
  output_mode: z.enum(['content', 'files_with_matches', 'count']).optional(),
  '-B': semanticNumber(z.number().optional()),
  '-A': semanticNumber(z.number().optional()),
  '-C': semanticNumber(z.number().optional()),
  context: semanticNumber(z.number().optional()),
  '-n': semanticBoolean(z.boolean().optional()),
  '-i': semanticBoolean(z.boolean().optional()),
  type: z.string().optional(),
  head_limit: semanticNumber(z.number().optional()),
  offset: semanticNumber(z.number().optional()),
  multiline: semanticBoolean(z.boolean().optional()),
})
```

#### 3.1.2 输出 Schema
```typescript
const outputSchema = z.object({
  mode: z.enum(['content', 'files_with_matches', 'count']).optional(),
  numFiles: z.number(),
  filenames: z.array(z.string()),
  content: z.string().optional(),
  numLines: z.number().optional(),
  numMatches: z.number().optional(),
  appliedLimit: z.number().optional(),
  appliedOffset: z.number().optional(),
})
```

### 3.2 关键流程

#### 3.2.1 主调用流程 (`call` 方法)

1. **路径解析**
   ```typescript
   const absolutePath = path ? expandPath(path) : getCwd()
   ```

2. **构建 ripgrep 参数**
   - 基础参数: `--hidden`（包含隐藏文件）
   - 自动排除 VCS 目录: `--glob !{dir}`
   - 行长度限制: `--max-columns 500`（防止 minified 内容）
   - 多行模式: `-U --multiline-dotall`（可选）
   - 忽略大小写: `-i`（可选）
   - 输出模式: `-l`（files_with_matches）或 `-c`（count）
   - 行号: `-n`（content 模式，默认启用）
   - 上下文: `-B`/`-A`/`-C`（content 模式）

3. **Glob 模式处理**
   ```typescript
   // 支持逗号和空格分隔的多个模式
   // 保留大括号模式（如 *.{ts,tsx}）不分割
   const globPatterns: string[] = []
   const rawPatterns = glob.split(/\s+/)
   for (const rawPattern of rawPatterns) {
     if (rawPattern.includes('{') && rawPattern.includes('}')) {
       globPatterns.push(rawPattern)
     } else {
       globPatterns.push(...rawPattern.split(',').filter(Boolean))
     }
   }
   ```

4. **忽略模式应用**
   - 从权限上下文获取文件读取忽略模式
   - 转换为 ripgrep glob 格式（`!**/{pattern}`）
   - 添加孤儿插件缓存排除（`getGlobExclusionsForPluginCache`）

5. **执行搜索**
   ```typescript
   const results = await ripGrep(args, absolutePath, abortController.signal)
   ```

6. **结果处理**
   - **content 模式**: 应用 head_limit/offset，转换绝对路径为相对路径
   - **count 模式**: 解析计数，计算总匹配数
   - **files_with_matches 模式**: 按修改时间排序，应用分页限制

#### 3.2.2 分页限制逻辑 (`applyHeadLimit`)

```typescript
function applyHeadLimit<T>(
  items: T[],
  limit: number | undefined,
  offset: number = 0,
): { items: T[]; appliedLimit: number | undefined } {
  // limit=0 表示无限制
  if (limit === 0) {
    return { items: items.slice(offset), appliedLimit: undefined }
  }
  const effectiveLimit = limit ?? DEFAULT_HEAD_LIMIT  // 默认 250
  const sliced = items.slice(offset, offset + effectiveLimit)
  const wasTruncated = items.length - offset > effectiveLimit
  return {
    items: sliced,
    appliedLimit: wasTruncated ? effectiveLimit : undefined,
  }
}
```

### 3.3 ripgrep 集成 (`src/utils/ripgrep.ts`)

#### 3.3.1 配置模式
支持三种 ripgrep 运行模式：
- **system**: 使用系统安装的 `rg`
- **builtin**: 使用内置的 vendor 二进制（npm 构建）
- **embedded**: 使用 Bun 二进制内嵌的 ripgrep（Ant-native 构建）

#### 3.3.2 错误处理与重试
- **EAGAIN 错误**: 资源临时不可用（Docker/CI 环境），自动单线程重试（`-j 1`）
- **超时处理**: WSL 60秒，其他 20秒（可通过 `CLAUDE_CODE_GLOB_TIMEOUT_SECONDS` 配置）
- **关键错误**: `ENOENT`, `EACCES`, `EPERM` 直接抛出
- **部分结果**: 超时或缓冲区溢出时返回已收集的结果（丢弃可能不完整的最后一行）

#### 3.3.3 超时错误
```typescript
export class RipgrepTimeoutError extends Error {
  constructor(
    message: string,
    public readonly partialResults: string[],
  ) {
    super(message)
    this.name = 'RipgrepTimeoutError'
  }
}
```

### 3.4 UI 渲染 (`UI.tsx`)

#### 3.4.1 工具使用消息 (`renderToolUseMessage`)
显示搜索模式和路径：
```
pattern: "searchPattern", path: "searchPath"
```

#### 3.4.2 工具结果消息 (`renderToolResultMessage`)
- **content 模式**: 显示行数和匹配内容
- **count 模式**: 显示总匹配数和跨文件统计
- **files_with_matches 模式**: 显示文件数量和列表

#### 3.4.3 搜索结果摘要组件 (`SearchResultSummary`)
可复用的搜索结果展示组件，支持：
- 主计数显示（加粗）
- 次要计数显示（跨文件统计）
- 详细内容展示（verbose 模式）
- Ctrl+O 展开提示

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件路径 | 职责 |
|---------|------|
| `src/tools/GrepTool/GrepTool.ts` | 主工具实现，包含输入验证、权限检查、搜索逻辑 |
| `src/tools/GrepTool/UI.tsx` | UI 渲染组件（工具使用消息、结果消息、错误消息） |
| `src/tools/GrepTool/prompt.ts` | 工具名称常量和描述文本 |
| `src/utils/ripgrep.ts` | ripgrep 底层封装，包含配置、执行、错误处理 |

### 4.2 依赖文件

| 文件路径 | 用途 |
|---------|------|
| `src/Tool.ts` | 基础 Tool 类型定义和 `buildTool` 工厂函数 |
| `src/tools.ts` | 工具注册和组装 |
| `src/constants/tools.ts` | 工具名称常量、允许列表定义 |
| `src/constants/prompts.ts` | 系统提示文本（包含 GrepTool 使用指导） |
| `src/utils/permissions/filesystem.ts` | 文件读取权限检查 |
| `src/utils/permissions/shellRuleMatching.ts` | 通配符模式匹配 |
| `src/utils/semanticNumber.ts` | 语义数字（支持字符串数字） |
| `src/utils/semanticBoolean.ts` | 语义布尔（支持字符串布尔） |
| `src/utils/path.ts` | 路径处理（`expandPath`, `toRelativePath`） |
| `src/utils/plugins/orphanedPluginFilter.ts` | 孤儿插件缓存排除 |

### 4.3 调用关系图

```
GrepTool.call()
├── validateInput()
│   └── fs.stat() 检查路径存在
├── checkPermissions()
│   └── checkReadPermissionForTool()
│       └── pathInAllowedWorkingPath()
├── buildRipgrepArgs()
│   ├── VCS_DIRECTORIES_TO_EXCLUDE
│   ├── getFileReadIgnorePatterns()
│   └── getGlobExclusionsForPluginCache()
├── ripGrep()
│   ├── getRipgrepConfig()
│   ├── ripGrepRaw()
│   │   └── spawn/execFile()
│   └── handleResult() 错误处理与重试
└── processResults()
    ├── applyHeadLimit()
    ├── toRelativePath()
    └── sort by mtime
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

#### 5.1.1 ripgrep 二进制
- **npm 构建**: 使用 `src/vendor/ripgrep/{arch}-{platform}/rg`
- **Ant-native 构建**: 使用 Bun 二进制内嵌的 ripgrep（通过 argv0='rg' 调度）
- **系统回退**: 可通过 `USE_BUILTIN_RIPGREP=false` 使用系统 rg

#### 5.1.2 Node.js/Bun API
- `child_process.spawn/execFile`: 执行 ripgrep
- `fs.stat`: 文件存在检查和修改时间获取
- `AbortController`: 取消长时间运行的搜索

### 5.2 内部服务依赖

| 服务 | 用途 |
|------|------|
| `getCwd()` | 获取当前工作目录 |
| `expandPath()` | 路径展开（支持 `~`、相对路径等） |
| `toRelativePath()` | 转换为相对路径以节省 token |
| `getFsImplementation()` | 获取文件系统操作实现 |
| `checkReadPermissionForTool()` | 读取权限检查 |
| `getFileReadIgnorePatterns()` | 获取读取忽略模式 |
| `getGlobExclusionsForPluginCache()` | 孤儿插件缓存排除 |
| `matchWildcardPattern()` | 通配符模式匹配 |

### 5.3 与 GlobTool 的关系

GlobTool 在 UI 层面复用 GrepTool 的组件：
```typescript
// GlobTool/UI.tsx
import { GrepTool } from '../GrepTool/GrepTool.js'
export const renderToolResultMessage = GrepTool.renderToolResultMessage
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全风险
- **UNC 路径**: 已防护，跳过 UNC 路径的文件系统操作以防止 NTLM 凭证泄漏
- **路径遍历**: 通过 `containsPathTraversal` 检查和路径规范化防护
- **大文件处理**: `--max-columns 500` 限制单行长度，防止 minified 内容充斥输出

#### 6.1.2 性能风险
- **大仓库超时**: WSL 60秒/其他 20秒超时，大仓库可能无法完成搜索
- **内存使用**: 20MB 缓冲区限制（`MAX_BUFFER_SIZE`），超大结果集可能截断
- **EAGAIN 错误**: 资源受限环境（Docker/CI）可能出现，已实施单线程重试

#### 6.1.3 功能边界
- **正则表达式语法**: 使用 ripgrep 语法（PCRE2），与 JavaScript RegExp 有差异
- **大括号转义**: 字面量大括号需要转义（如 `interface\{\}` 匹配 `interface{}`）
- **多行模式**: 默认单行匹配，跨行模式需显式启用 `multiline: true`

### 6.2 错误处理边界

| 场景 | 处理方式 |
|------|---------|
| 路径不存在 | 返回错误消息，建议可能的正确路径 |
| ripgrep 超时 | 抛出 `RipgrepTimeoutError`，提示用户缩小搜索范围 |
| EAGAIN 错误 | 自动单线程重试一次 |
| 缓冲区溢出 | 返回部分结果，丢弃可能不完整的最后一行 |
| 无匹配结果 | 返回空数组/"No matches found" |

### 6.3 改进建议

#### 6.3.1 功能增强
1. **搜索结果缓存**: 对频繁搜索的模式实施短期缓存
2. **增量搜索**: 支持基于文件修改时间的增量结果更新
3. **搜索历史**: 提供最近搜索模式的历史记录
4. **结果预览**: content 模式下支持语法高亮

#### 6.3.2 性能优化
1. **并行搜索**: 多路径搜索时的并行化
2. **流式结果**: 大结果集的流式返回（当前为全量缓冲）
3. **智能分页**: 基于结果重要性的智能分页（而非简单时间排序）

#### 6.3.3 可观测性
1. **搜索指标**: 记录搜索延迟、结果数量、超时率
2. **慢查询日志**: 识别和记录慢搜索模式
3. **结果大小分布**: 监控结果集大小分布以优化 head_limit

#### 6.3.4 用户体验
1. **搜索建议**: 基于当前代码库提供搜索模式建议
2. **结果折叠**: 大量结果时的交互式折叠/展开
3. **搜索范围可视化**: 显示实际搜索的文件范围

### 6.4 测试建议

当前未发现针对 GrepTool 的专门测试文件。建议添加：

1. **单元测试**: 参数构建、结果处理、分页逻辑
2. **集成测试**: 与 ripgrep 的集成、权限检查流程
3. **边界测试**: 大文件、特殊字符、超时场景
4. **跨平台测试**: Windows/WSL/Linux/macOS 的行为一致性

---

## 7. 附录

### 7.1 环境变量

| 变量 | 说明 |
|------|------|
| `USE_BUILTIN_RIPGREP` | 设置为 `false` 使用系统 ripgrep |
| `CLAUDE_CODE_GLOB_TIMEOUT_SECONDS` | 搜索超时时间（秒） |
| `CLAUDE_CODE_GLOB_NO_IGNORE` | 是否忽略 .gitignore（默认 `true`） |
| `CLAUDE_CODE_GLOB_HIDDEN` | 是否包含隐藏文件（默认 `true`） |
| `EMBEDDED_SEARCH_TOOLS` | Ant-native 构建中启用嵌入式搜索工具 |

### 7.2 默认限制

| 限制项 | 默认值 | 说明 |
|--------|--------|------|
| `DEFAULT_HEAD_LIMIT` | 250 | 默认结果数量限制 |
| `MAX_BUFFER_SIZE` | 20MB | ripgrep 输出缓冲区 |
| `--max-columns` | 500 | 单行最大字符数 |
| 超时（WSL） | 60秒 | WSL 文件 IO 性能较差 |
| 超时（其他） | 20秒 | 标准超时 |

### 7.3 代码统计

- **GrepTool.ts**: ~577 行
- **UI.tsx**: ~201 行
- **prompt.ts**: ~18 行
- **总计**: ~796 行（不含注释和空行）
