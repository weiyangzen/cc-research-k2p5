# 研究文档: src/commands/files

## 概述

本目录包含 `/files` 命令的实现，这是一个**内部命令（Internal-only）**，用于列出当前 Claude Code 会话中已加载到上下文中的所有文件。

---

## 1. 场景与职责

### 1.1 使用场景

`/files` 命令是一个诊断/调试工具，主要用于以下场景：

1. **上下文检查**：用户或开发者需要查看当前会话中已经读取了哪些文件
2. **调试支持**：验证文件读取工具是否正确加载了目标文件
3. **远程会话支持**：该命令被标记为 `BRIDGE_SAFE_COMMAND`，可在 Remote Control 桥接模式（移动端/网页端）下安全执行

### 1.2 核心职责

- 读取当前会话的 `readFileState` 缓存
- 将绝对路径转换为相对路径（相对于当前工作目录）
- 以文本列表形式返回所有已加载的文件路径

### 1.3 访问控制

该命令是 **Anthropic 内部专用** 的：

```typescript
isEnabled: () => process.env.USER_TYPE === 'ant'
```

只有 `USER_TYPE=ant` 环境变量设置时，命令才会被启用。

---

## 2. 功能点目的

### 2.1 文件列表展示

命令的核心功能是展示当前上下文中已跟踪的文件列表：

- 当没有文件在上下文中时：返回 `"No files in context"`
- 当有文件时：返回 `"Files in context:"` 后跟文件列表（每行一个文件）

### 2.2 路径处理

- 使用 `relative(getCwd(), file)` 将绝对路径转换为相对路径
- 便于用户识别文件相对于项目根目录的位置

### 2.3 非交互式支持

```typescript
supportsNonInteractive: true
```

该命令支持非交互式模式（如 print/SDK 模式），无需 TUI 即可执行。

---

## 3. 具体技术实现

### 3.1 文件结构

```
src/commands/files/
├── index.ts    # 命令定义与配置
└── files.ts    # 命令实现逻辑
```

### 3.2 命令定义 (index.ts)

```typescript
import type { Command } from '../../commands.js'

const files = {
  type: 'local',                    // 本地命令类型（非 prompt 类型）
  name: 'files',
  description: 'List all files currently in context',
  isEnabled: () => process.env.USER_TYPE === 'ant',  // 内部启用条件
  supportsNonInteractive: true,     // 支持非交互式执行
  load: () => import('./files.js'), // 懒加载实现
} satisfies Command

export default files
```

**命令类型说明**：
- `type: 'local'` - 本地执行的命令，直接返回结果，不涉及模型 prompt 扩展
- 与 `type: 'prompt'`（技能命令）和 `type: 'local-jsx'`（TUI 命令）相区别

### 3.3 命令实现 (files.ts)

```typescript
import { relative } from 'path'
import type { ToolUseContext } from '../../Tool.js'
import type { LocalCommandResult } from '../../types/command.js'
import { getCwd } from '../../utils/cwd.js'
import { cacheKeys } from '../../utils/fileStateCache.js'

export async function call(
  _args: string,                    // 命令参数（本命令忽略）
  context: ToolUseContext,          // 工具使用上下文
): Promise<LocalCommandResult> {
  // 从上下文中获取已读取的文件列表
  const files = context.readFileState ? cacheKeys(context.readFileState) : []

  if (files.length === 0) {
    return { type: 'text' as const, value: 'No files in context' }
  }

  // 转换为相对路径并返回
  const fileList = files.map(file => relative(getCwd(), file)).join('\n')
  return { type: 'text' as const, value: `Files in context:\n${fileList}` }
}
```

### 3.4 关键数据结构

#### 3.4.1 FileStateCache

文件状态缓存是核心数据结构，定义于 `src/utils/fileStateCache.ts`：

```typescript
export type FileState = {
  content: string                   // 文件内容
  timestamp: number                 // 读取时间戳
  offset: number | undefined        // 读取偏移（如部分读取）
  limit: number | undefined         // 读取限制（如部分读取）
  isPartialView?: boolean           // 是否为部分视图（如 CLAUDE.md 注入）
}

export class FileStateCache {
  private cache: LRUCache<string, FileState>
  // 提供 get/set/has/delete/keys/entries 等方法
}
```

#### 3.4.2 ToolUseContext

上下文定义于 `src/Tool.ts`（第 158-300 行）：

```typescript
export type ToolUseContext = {
  options: { /* 各种选项 */ }
  abortController: AbortController
  readFileState: FileStateCache       // ← 本命令使用的关键字段
  getAppState(): AppState
  setAppState(f: (prev: AppState) => AppState): void
  // ... 其他字段
}
```

#### 3.4.3 LocalCommandResult

命令返回类型，定义于 `src/types/command.ts`（第 16-23 行）：

```typescript
export type LocalCommandResult =
  | { type: 'text'; value: string }
  | {
      type: 'compact'
      compactionResult: CompactionResult
      displayText?: string
    }
  | { type: 'skip' }
```

### 3.5 关键流程

#### 3.5.1 文件状态缓存的填充流程

`readFileState` 缓存由以下机制填充：

1. **会话恢复时** (`src/cli/print.ts:1151`):
   ```typescript
   let readFileState = extractReadFilesFromMessages(
     initialMessages,
     cwd(),
     READ_FILE_STATE_CACHE_SIZE,
   )
   ```

2. **REPL 恢复时** (`src/screens/REPL.tsx:1972`):
   ```typescript
   const extracted = extractReadFilesFromMessages(messages, cwd, READ_FILE_STATE_CACHE_SIZE);
   readFileState.current = mergeFileStateCaches(readFileState.current, extracted);
   ```

3. **推测执行时** (`src/services/PromptSuggestion/speculation.ts:910`):
   ```typescript
   const extracted = extractReadFilesFromMessages(cleanMessages, cwd, READ_FILE_STATE_CACHE_SIZE)
   readFileState.current = mergeFileStateCaches(readFileState.current, extracted)
   ```

#### 3.5.2 extractReadFilesFromMessages 函数

位于 `src/utils/queryHelpers.ts:346-494`，该函数：

1. **第一遍扫描**：从助手消息中提取 `FileReadTool`、`FileWriteTool`、`FileEditTool` 的使用
2. **第二遍扫描**：从用户消息（tool_result）中提取实际内容
3. **缓存构建**：将文件路径和内容存入 `FileStateCache`

关键逻辑：
- 范围读取（offset/limit 设置）不加入缓存
- 去重 stub 内容（`FILE_UNCHANGED_STUB`）被过滤
- 系统提醒块（`<system-reminder>`）被移除
- 行号前缀被剥离

---

## 4. 关键代码路径与文件引用

### 4.1 本目录文件

| 文件 | 职责 | 代码行数 |
|------|------|----------|
| `src/commands/files/index.ts` | 命令定义、元数据、懒加载配置 | 12 行 |
| `src/commands/files/files.ts` | 命令实现逻辑 | 19 行 |

### 4.2 依赖文件

| 文件 | 被引用处 | 用途 |
|------|----------|------|
| `src/commands.ts:132` | `import files from './commands/files/index.js'` | 命令注册 |
| `src/commands.ts:279` | `files` 加入 `COMMANDS` 数组 | 命令暴露 |
| `src/commands.ts:658` | `BRIDGE_SAFE_COMMANDS` 集合 | 桥接安全标记 |
| `src/Tool.ts:181` | `ToolUseContext.readFileState` | 上下文类型定义 |
| `src/utils/fileStateCache.ts:116` | `cacheKeys()` | 获取缓存键列表 |
| `src/utils/cwd.ts:26` | `getCwd()` | 获取当前工作目录 |
| `src/types/command.ts:16` | `LocalCommandResult` | 返回类型定义 |

### 4.3 调用链

```
用户输入 /files
    ↓
src/utils/processUserInput/processUserInput.ts:findCommand()
    ↓
src/commands.ts:findCommand() → 匹配 'files' 命令
    ↓
命令类型: 'local' → 调用 load() → import('./files.js')
    ↓
src/commands/files/files.ts:call()
    ↓
读取 context.readFileState → cacheKeys() → 返回文件列表
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖

```typescript
// Node.js 内置
import { relative } from 'path'

// 项目内部类型
import type { ToolUseContext } from '../../Tool.js'
import type { LocalCommandResult } from '../../types/command.js'

// 项目内部工具
import { getCwd } from '../../utils/cwd.js'
import { cacheKeys } from '../../utils/fileStateCache.js'
```

### 5.2 间接依赖

| 模块 | 说明 |
|------|------|
| `lru-cache` | `FileStateCache` 底层使用 LRUCache 实现 |
| `async_hooks` | `getCwd()` 使用 AsyncLocalStorage 实现上下文隔离 |

### 5.3 外部交互

该命令为**纯查询命令**，无副作用：

- **不读取磁盘文件** - 仅从内存缓存读取
- **不修改状态** - 只读访问 `readFileState`
- **无网络交互** - 纯本地计算
- **无 TUI 渲染** - 返回文本结果（非 JSX）

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 访问控制风险

```typescript
isEnabled: () => process.env.USER_TYPE === 'ant'
```

- **风险**：依赖环境变量进行访问控制，可能被绕过
- **缓解**：该命令为只读操作，即使被访问也无安全风险

#### 6.1.2 缓存一致性问题

`readFileState` 缓存可能不完全反映实际文件系统状态：

- 文件在外部被修改后，缓存中的时间戳可能过时
- 范围读取（offset/limit）的文件不会进入缓存
- 部分视图文件（`isPartialView=true`）的内容可能与磁盘不同

#### 6.1.3 路径处理问题

```typescript
const fileList = files.map(file => relative(getCwd(), file)).join('\n')
```

- 如果 `getCwd()` 在异步上下文中被覆盖，可能导致路径计算错误
- 无错误处理：如果 `relative()` 抛出异常，整个命令失败

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| 无文件在上下文 | 返回 `"No files in context"` |
| 大量文件（>1000） | 所有文件都会列出，但可能占用大量屏幕空间 |
| 文件在工作目录外 | 显示相对路径（如 `../other/file.ts`） |
| `readFileState` 为 undefined | 视为空缓存，返回无文件提示 |
| 非 ant 用户 | 命令不可见，无法执行 |

### 6.3 改进建议

#### 6.3.1 功能增强

1. **添加文件统计信息**：
   ```typescript
   // 建议：显示文件数量和总大小
   `Files in context (${files.length} files, ${totalSize} bytes):`
   ```

2. **添加时间戳信息**：
   ```typescript
   // 建议：显示文件最后读取时间
   `src/foo.ts (read 2 minutes ago)`
   ```

3. **支持过滤参数**：
   ```typescript
   // 建议：支持 /files *.ts 过滤特定类型
   ```

#### 6.3.2 代码质量

1. **添加错误边界**：
   ```typescript
   try {
     const fileList = files.map(file => relative(getCwd(), file)).join('\n')
     return { type: 'text' as const, value: `Files in context:\n${fileList}` }
   } catch (error) {
     return { type: 'text' as const, value: `Error listing files: ${error}` }
   }
   ```

2. **添加空参数验证**：
   ```typescript
   // 当前 _args 被忽略，可以添加帮助信息
   if (_args.trim() === '--help') {
     return { type: 'text', value: 'Usage: /files - List all files in context' }
   }
   ```

#### 6.3.3 测试覆盖

当前未发现针对此命令的单元测试。建议添加：

1. 空缓存场景测试
2. 多文件场景测试
3. 路径转换正确性测试
4. 权限控制测试（ant vs 非 ant 用户）

### 6.4 相关安全考虑

该命令被标记为 `BRIDGE_SAFE_COMMAND`，意味着：

1. 可以在 Remote Control 桥接模式下执行
2. 不会暴露敏感信息（仅显示文件路径，不显示内容）
3. 不会产生副作用

**验证**（`src/commands.ts:651-660`）：
```typescript
export const BRIDGE_SAFE_COMMANDS: Set<Command> = new Set(
  [
    compact,
    clear,
    cost,
    summary,
    releaseNotes,
    files,  // ← 本命令
  ].filter((c): c is Command => c !== null),
)
```

---

## 7. 总结

`/files` 命令是一个简单但实用的诊断工具，用于列出当前 Claude Code 会话上下文中已加载的文件。其实现简洁（仅 31 行代码），依赖清晰，无复杂逻辑。

**核心特点**：
- 内部命令（ant-only）
- 只读操作，无副作用
- 支持非交互式模式
- 桥接安全（可在移动端使用）

**关键依赖**：`FileStateCache` 机制，该缓存由 `FileReadTool`、`FileWriteTool`、`FileEditTool` 等工具在会话过程中填充。
