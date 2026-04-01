# FileWriteTool 深度研究文档

## 1. 场景与职责

### 1.1 核心定位
FileWriteTool 是 Claude Code 的核心文件操作工具之一，负责**创建新文件**或**完全覆盖现有文件**。它是文件操作 trio（Read/Edit/Write）中的写入组件，与 FileReadTool（读取）和 FileEditTool（编辑）协同工作。

### 1.2 主要使用场景
- **创建新文件**：生成全新的源代码文件、配置文件、文档等
- **完全重写**：当文件需要大规模重构时，比逐行编辑更高效
- **代码生成**：根据模型输出直接生成完整文件内容
- **计划文件写入**：写入 `.claude/plans/` 目录下的计划文件

### 1.3 与 FileEditTool 的分工边界
| 场景 | 推荐工具 | 原因 |
|------|----------|------|
| 创建新文件 | FileWriteTool | 专为此设计 |
| 修改现有文件（小范围）| FileEditTool | 只发送 diff，节省 token |
| 完全重写文件 | FileWriteTool | 更高效 |
| 多行替换 | FileEditTool | 精确控制 |

### 1.4 调用方（Callers）
- **工具执行系统**：`src/services/tools/toolExecution.ts` - 统一工具调用入口
- **Agent 子代理**：通过 ToolUseContext 调用
- **REPL 交互模式**：用户通过命令行触发
- **MCP 服务器**：通过 Model Context Protocol 调用

---

## 2. 功能点目的

### 2.1 输入参数
```typescript
{
  file_path: string,  // 绝对路径（必须）
  content: string     // 要写入的内容
}
```

### 2.2 输出结果
```typescript
{
  type: 'create' | 'update',     // 操作类型
  filePath: string,              // 文件路径
  content: string,               // 写入的内容
  structuredPatch: Hunk[],       // 差异补丁（用于 UI 展示）
  originalFile: string | null,   // 原始内容（null 表示新文件）
  gitDiff?: ToolUseDiff          // Git 差异（可选）
}
```

### 2.3 核心功能点

#### 2.3.1 文件状态验证（Stale Write Protection）
- **目的**：防止基于过时文件内容的写入（TOCTOU 攻击防护）
- **机制**：
  1. 记录文件读取时的时间戳和内容
  2. 写入前验证文件未被外部修改（通过 mtime 比对）
  3. 如果 mtime 不匹配，拒绝写入并要求重新读取

#### 2.3.2 权限检查
- **目的**：确保只有授权的文件操作才能执行
- **检查层级**：
  1. 工具级权限（`checkPermissions`）
  2. 文件系统规则（allow/deny/ask 规则）
  3. 危险文件检测（.gitconfig, .bashrc 等）
  4. UNC 路径防护（防止网络凭证泄露）

#### 2.3.3 原子写入
- **目的**：防止写入过程中断导致文件损坏
- **实现**：
  1. 先写入临时文件（`{path}.tmp.{pid}.{timestamp}`）
  2. 保留原文件权限
  3. 原子重命名（`fs.renameSync`）
  4. 失败时回退到非原子写入

#### 2.3.4 文件历史追踪
- **目的**：支持文件变更回滚（rewind 功能）
- **机制**：
  1. 写入前创建备份（`fileHistoryTrackEdit`）
  2. 使用内容哈希作为备份文件名
  3. 支持跨会话恢复

#### 2.3.5 LSP 集成
- **目的**：保持 IDE 语言服务器同步
- **操作**：
  1. `didChange` - 通知内容变更
  2. `didSave` - 通知文件保存
  3. 清除之前的诊断信息

#### 2.3.6 Skill 目录自动发现
- **目的**：写入 skill 文件时自动加载 skill
- **机制**：
  1. 检测写入路径是否在 skill 目录
  2. 自动添加 skill 目录
  3. 激活条件 skill

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 工具调用流程
```
┌─────────────────┐
│  Model 调用工具  │
└────────┬────────┘
         ▼
┌─────────────────┐
│ validateInput() │ ──► 检查 team memory secrets
│                 │ ──► 检查 deny 规则
│                 │ ──► 检查 UNC 路径
│                 │ ──► 验证文件已读取（防 stale write）
└────────┬────────┘
         ▼
┌─────────────────┐
│ checkPermissions│ ──► 文件系统权限检查
└────────┬────────┘
         ▼
┌─────────────────┐
│     call()      │ ──► Skill 发现
│                 │ ──► 目录创建
│                 │ ──► 文件历史备份
│                 │ ──► 原子写入
│                 │ ──► LSP 通知
│                 │ ──► VSCode 通知
│                 │ ──► 更新 readFileState
│                 │ ──► 分析日志
└────────┬────────┘
         ▼
┌─────────────────┐
│  返回结果 + UI   │
└─────────────────┘
```

#### 3.1.2 原子写入流程
```typescript
// 1. 创建临时文件路径
const tempPath = `${targetPath}.tmp.${process.pid}.${Date.now()}`

// 2. 获取原文件权限（如果存在）
const targetMode = fs.statSync(targetPath).mode

// 3. 写入临时文件（带 flush）
fs.writeFileSync(tempPath, content, { encoding, flush: true })

// 4. 应用原文件权限
if (targetExists) chmodSync(tempPath, targetMode)

// 5. 原子重命名
fs.renameSync(tempPath, targetPath)

// 6. 失败处理：回退到非原子写入
catch (atomicError) {
  fs.unlinkSync(tempPath)  // 清理
  fs.writeFileSync(targetPath, content, { encoding, flush: true })
}
```

#### 3.1.3 Stale Write 检测流程
```typescript
// 1. 获取文件当前 mtime
const fileStat = await fs.stat(fullFilePath)
const lastWriteTime = Math.floor(fileStat.mtimeMs)

// 2. 获取上次读取记录
const readTimestamp = readFileState.get(fullFilePath)

// 3. 验证
if (!readTimestamp || readTimestamp.isPartialView) {
  return { result: false, message: "File has not been read yet" }
}

if (lastWriteTime > readTimestamp.timestamp) {
  // 额外验证：内容是否真的不同（Windows 时间戳问题）
  if (meta.content !== lastRead.content) {
    throw new Error(FILE_UNEXPECTEDLY_MODIFIED_ERROR)
  }
}
```

### 3.2 数据结构

#### 3.2.1 输入 Schema（Zod）
```typescript
const inputSchema = z.strictObject({
  file_path: z.string().describe('The absolute path to the file to write'),
  content: z.string().describe('The content to write to the file'),
})
```

#### 3.2.2 输出 Schema
```typescript
const outputSchema = z.object({
  type: z.enum(['create', 'update']),
  filePath: z.string(),
  content: z.string(),
  structuredPatch: z.array(hunkSchema),
  originalFile: z.string().nullable(),
  gitDiff: gitDiffSchema().optional(),
})
```

#### 3.2.3 Hunk Schema（diff 结构）
```typescript
const hunkSchema = z.object({
  oldStart: z.number(),   // 原文件起始行
  oldLines: z.number(),   // 原文件行数
  newStart: z.number(),   // 新文件起始行
  newLines: z.number(),   // 新文件行数
  lines: z.array(z.string()), // 差异行（+ 添加, - 删除,  上下文）
})
```

#### 3.2.4 FileState（读取状态缓存）
```typescript
type FileState = {
  content: string        // 文件内容
  timestamp: number      // 读取时的时间戳
  offset: number | undefined    // 部分读取偏移
  limit: number | undefined     // 部分读取限制
  isPartialView?: boolean // 是否为部分视图（如 CLAUDE.md 注入）
}
```

### 3.3 关键协议

#### 3.3.1 权限决策协议
```typescript
type PermissionDecision = {
  behavior: 'allow' | 'deny' | 'ask'
  updatedInput?: Input           // 修改后的输入
  message?: string               // 拒绝/询问消息
  suggestions?: PermissionUpdate[] // 权限建议
  decisionReason?: PermissionDecisionReason
}
```

#### 3.3.2 权限规则源
- `cliArg` - 命令行参数
- `command` - 交互式命令
- `session` - 会话级设置
- `userSettings` - 用户设置
- `projectSettings` - 项目设置
- `localSettings` - 本地设置
- `policySettings` - 策略设置
- `flagSettings` - 功能标志

### 3.4 关键命令与工具

#### 3.4.1 文件系统操作
| 函数 | 位置 | 用途 |
|------|------|------|
| `writeTextContent` | `src/utils/file.ts` | 带行尾转换的写入 |
| `writeFileSyncAndFlush_DEPRECATED` | `src/utils/file.ts` | 原子写入实现 |
| `readFileSyncWithMetadata` | `src/utils/fileRead.ts` | 带元数据的读取 |
| `getFsImplementation` | `src/utils/fsOperations.ts` | 获取 FS 实现（可模拟）|

#### 3.4.2 权限检查
| 函数 | 位置 | 用途 |
|------|------|------|
| `checkWritePermissionForTool` | `src/utils/permissions/filesystem.ts` | 写入权限检查 |
| `matchingRuleForInput` | `src/utils/permissions/filesystem.ts` | 规则匹配 |
| `checkPathSafetyForAutoEdit` | `src/utils/permissions/filesystem.ts` | 安全路径检查 |

#### 3.4.3 Diff 生成
| 函数 | 位置 | 用途 |
|------|------|------|
| `getPatchForDisplay` | `src/utils/diff.ts` | 生成结构化补丁 |
| `structuredPatch` | `diff` 库 | 统一差异算法 |
| `fetchSingleFileGitDiff` | `src/utils/gitDiff.ts` | Git 差异获取 |

---

## 4. 关键代码路径与文件引用

### 4.1 核心实现文件

#### 4.1.1 主实现
- **文件**：`src/tools/FileWriteTool/FileWriteTool.ts`（434 行）
- **关键导出**：`FileWriteTool` - 工具定义对象
- **关键类型**：`Output`, `FileWriteToolInput`

#### 4.1.2 UI 组件
- **文件**：`src/tools/FileWriteTool/UI.tsx`（405 行）
- **关键导出**：
  - `userFacingName` - 用户显示名称
  - `getToolUseSummary` - 工具使用摘要
  - `renderToolUseMessage` - 工具使用消息渲染
  - `renderToolResultMessage` - 结果消息渲染
  - `renderToolUseRejectedMessage` - 拒绝消息渲染
  - `isResultTruncated` - 结果截断检测

#### 4.1.3 Prompt 定义
- **文件**：`src/tools/FileWriteTool/prompt.ts`（18 行）
- **关键导出**：
  - `FILE_WRITE_TOOL_NAME` = 'Write'
  - `getWriteToolDescription()` - 工具描述生成

### 4.2 依赖文件

#### 4.2.1 工具基础设施
| 文件 | 用途 |
|------|------|
| `src/Tool.ts` | Tool 类型定义、`buildTool` 工厂函数 |
| `src/tools.ts` | 工具注册表、工具池组装 |
| `src/services/tools/toolExecution.ts` | 工具执行引擎 |

#### 4.2.2 权限系统
| 文件 | 用途 |
|------|------|
| `src/utils/permissions/filesystem.ts` | 文件系统权限检查 |
| `src/utils/permissions/PermissionResult.ts` | 权限结果类型 |
| `src/components/permissions/FileWritePermissionRequest/FileWritePermissionRequest.tsx` | 权限请求 UI |

#### 4.2.3 文件操作
| 文件 | 用途 |
|------|------|
| `src/utils/file.ts` | 文件工具函数（写入、时间戳等）|
| `src/utils/fileRead.ts` | 文件读取工具 |
| `src/utils/fileStateCache.ts` | 文件状态缓存 |
| `src/utils/path.ts` | 路径处理（expandPath 等）|

#### 4.2.4 差异计算
| 文件 | 用途 |
|------|------|
| `src/utils/diff.ts` | 差异计算和补丁生成 |
| `src/tools/FileEditTool/types.ts` | Hunk 和 GitDiff Schema |

#### 4.2.5 文件历史
| 文件 | 用途 |
|------|------|
| `src/utils/fileHistory.ts` | 文件历史备份和恢复 |

#### 4.2.6 LSP 集成
| 文件 | 用途 |
|------|------|
| `src/services/lsp/manager.ts` | LSP 服务器管理 |
| `src/services/lsp/LSPDiagnosticRegistry.ts` | 诊断信息注册表 |

#### 4.2.7 Skill 系统
| 文件 | 用途 |
|------|------|
| `src/skills/loadSkillsDir.ts` | Skill 目录加载 |

#### 4.2.8 安全
| 文件 | 用途 |
|------|------|
| `src/services/teamMemorySync/teamMemSecretGuard.ts` | Team memory 密钥扫描 |

### 4.3 代码调用链

#### 4.3.1 工具注册流程
```
src/tools.ts:getAllBaseTools()
  └── 包含 FileWriteTool

src/Tool.ts:buildTool(FileWriteToolDef)
  └── 填充默认值，返回完整 Tool 对象
```

#### 4.3.2 工具执行流程
```
src/services/tools/toolExecution.ts:runToolUse()
  └── checkPermissionsAndCallTool()
        ├── tool.validateInput()  (FileWriteTool.ts:153-222)
        ├── tool.checkPermissions() (FileWriteTool.ts:135-142)
        └── tool.call() (FileWriteTool.ts:223-417)
```

#### 4.3.3 权限检查流程
```
FileWriteTool.checkPermissions()
  └── checkWritePermissionForTool()
        ├── matchingRuleForInput() - 检查 deny 规则
        ├── checkEditableInternalPath() - 内部路径检查
        ├── checkPathSafetyForAutoEdit() - 安全检查
        ├── matchingRuleForInput() - 检查 ask 规则
        └── pathInAllowedWorkingPath() - 工作目录检查
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

#### 5.1.1 NPM 包
| 包名 | 用途 |
|------|------|
| `zod/v4` | Schema 验证 |
| `diff` | 差异计算（structuredPatch）|
| `lru-cache` | 文件状态缓存 |

#### 5.1.2 Node.js 内置模块
| 模块 | 用途 |
|------|------|
| `path` | 路径处理（dirname, sep 等）|
| `fs` | 文件系统操作 |
| `crypto` | 哈希计算（文件历史备份名）|

### 5.2 内部服务交互

#### 5.2.1 分析服务
```typescript
import { logEvent } from 'src/services/analytics/index.js'
// 记录事件：tengu_write_claudemd, tengu_file_changed 等
```

#### 5.2.2 LSP 服务
```typescript
import { getLspServerManager } from '../../services/lsp/manager.js'
import { clearDeliveredDiagnosticsForFile } from '../../services/lsp/LSPDiagnosticRegistry.js'
// 通知语言服务器文件变更
```

#### 5.2.3 MCP 服务
```typescript
import { notifyVscodeFileUpdated } from '../../services/mcp/vscodeSdkMcp.js'
// 通知 VSCode 文件更新（用于 diff 视图）
```

#### 5.2.4 诊断追踪
```typescript
import { diagnosticTracker } from '../../services/diagnosticTracking.js'
// 文件编辑前追踪诊断信息
```

### 5.3 状态交互

#### 5.3.1 读取状态缓存
```typescript
// ToolUseContext 中的 readFileState
readFileState: FileStateCache
// 用于 stale write 检测和状态更新
```

#### 5.3.2 文件历史状态
```typescript
updateFileHistoryState: (updater: (prev: FileHistoryState) => FileHistoryState) => void
// 用于备份和恢复
```

#### 5.3.3 Skill 触发器
```typescript
dynamicSkillDirTriggers?: Set<string>
// 记录发现的 skill 目录
```

---

## 6. 风险、边界与改进建议

### 6.1 安全风险

#### 6.1.1 已防护的风险
| 风险 | 防护措施 |
|------|----------|
| Stale Write | mtime + 内容比对验证 |
| 路径遍历 | `containsPathTraversal` 检查 |
| UNC 路径攻击 | 前缀检测 `startsWith('\\')` |
| 危险文件写入 | DANGEROUS_FILES/DANGEROUS_DIRECTORIES 列表 |
| 密钥泄露到 team memory | `checkTeamMemSecrets` 扫描 |
| 原子写入失败 | 回退到非原子写入 + 错误日志 |
| 符号链接攻击 | 路径解析和权限检查 |

#### 6.1.2 潜在风险
| 风险 | 描述 | 建议 |
|------|------|------|
| TOCTOU 竞争条件 | validateInput 和 call 之间文件可能被修改 | 考虑在 call 中重新验证或使用文件锁 |
| 大文件内存压力 | 大文件完全加载到内存 | 考虑流式写入 |
| Windows 时间戳精度 | mtime 精度问题可能导致误判 | 使用内容哈希辅助验证 |
| 临时文件泄露 | 原子写入失败时临时文件可能残留 | 确保 cleanup 逻辑健壮 |

### 6.2 边界情况

#### 6.2.1 已处理的边界
- **文件不存在**：正常创建，标记为 'create' 类型
- **空内容写入**：支持写入空文件
- **符号链接**：保留符号链接，写入目标文件
- **权限保留**：保留原文件权限（如果存在）
- **行尾转换**：支持 LF/CRLF 转换（但当前强制使用 LF）

#### 6.2.2 需要注意的边界
- **并发写入**：多个工具同时写入同一文件
- **磁盘满**：原子写入时磁盘空间不足
- **网络文件系统**：NFS/SMB 上的时间戳不一致
- **只读文件系统**：写入到只读挂载点

### 6.3 改进建议

#### 6.3.1 高优先级
1. **流式写入支持**
   - 当前：整个文件内容加载到内存
   - 建议：对于大文件使用流式写入

2. **更强的并发控制**
   - 当前：依赖 mtime 检查
   - 建议：添加文件锁或乐观锁机制

3. **增量备份**
   - 当前：每次编辑都创建完整备份
   - 建议：使用增量备份减少存储

#### 6.3.2 中优先级
4. **更好的错误恢复**
   - 当前：简单回退到非原子写入
   - 建议：更细粒度的错误分类和恢复策略

5. **编码自动检测**
   - 当前：使用 utf8 或保留原编码
   - 建议：更智能的编码检测和转换

6. **写入冲突解决**
   - 当前：直接拒绝 stale write
   - 建议：提供合并/冲突解决选项

#### 6.3.3 低优先级
7. **写入节流**
   - 场景：快速连续写入同一文件
   - 建议：合并短时间内的多次写入

8. **异步写入队列**
   - 当前：同步阻塞写入
   - 建议：可选的异步写入队列

### 6.4 测试建议

#### 6.4.1 需要补充的测试场景
- [ ] 并发写入测试
- [ ] 磁盘满错误处理
- [ ] 网络文件系统时间戳测试
- [ ] 大文件（>100MB）写入性能测试
- [ ] 符号链接循环检测
- [ ] 权限边界测试（只读文件、无权限目录）

#### 6.4.2 现有测试覆盖
- 未发现专门针对 FileWriteTool 的单元测试文件
- 功能可能通过集成测试覆盖

---

## 7. 附录

### 7.1 相关常量
```typescript
// src/tools/FileEditTool/constants.ts
const FILE_UNEXPECTEDLY_MODIFIED_ERROR = 
  'File has been unexpectedly modified. Read it again before attempting to write it.'

// src/tools/FileWriteTool/prompt.ts
const FILE_WRITE_TOOL_NAME = 'Write'
```

### 7.2 环境变量影响
| 变量 | 影响 |
|------|------|
| `CLAUDE_CODE_DISABLE_FILE_CHECKPOINTING` | 禁用文件历史 |
| `CLAUDE_CODE_ENABLE_SDK_FILE_CHECKPOINTING` | 启用 SDK 文件检查点 |
| `CLAUDE_CODE_REMOTE` | 远程模式，启用 git diff 计算 |
| `CLAUDE_CODE_TMPDIR` | 临时目录位置 |

### 7.3 功能标志
| 标志 | 来源 | 影响 |
|------|------|------|
| `tengu_quartz_lantern` | GrowthBook | 启用 git diff 计算 |
| `tengu_scratch` | Statsig | 启用 scratchpad |
| `TEAMMEM` | bun:bundle | 启用 team memory 密钥扫描 |

### 7.4 性能指标
- **最大结果大小**：100,000 字符（`maxResultSizeChars`）
- **Diff 超时**：5 秒（`DIFF_TIMEOUT_MS`）
- **缓存大小**：25MB 默认（`DEFAULT_MAX_CACHE_SIZE_BYTES`）
- **最大快照数**：100（`MAX_SNAPSHOTS`）
