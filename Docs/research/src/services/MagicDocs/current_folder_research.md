# MagicDocs 服务深度研究文档

## 1. 场景与职责

### 1.1 功能定位
MagicDocs 是 Claude Code 中的一项**自动文档维护服务**，用于在后台自动更新带有特殊标记的 Markdown 文档。当用户读取包含 `# MAGIC DOC: [title]` 头部的文件时，系统会在对话空闲期自动 fork 子代理来更新该文档，整合对话中的新学习内容和洞察。

### 1.2 核心价值
- **自动化文档维护**：无需手动更新，文档始终保持最新状态
- **知识沉淀**：将对话中的重要信息自动归档到文档
- **架构概览**：专注于高层架构、设计决策和入口点，而非代码细节
- **非侵入式**：仅在 `USER_TYPE === 'ant'` 时启用，对普通用户透明

### 1.3 触发条件
1. 文件被 FileReadTool 读取
2. 文件内容匹配 Magic Doc 头部模式：`/^#\s*MAGIC\s+DOC:\s*(.+)$/im`
3. 当前为 ant 内部用户（`process.env.USER_TYPE === 'ant'`）
4. 对话处于空闲状态（最后一轮没有工具调用）

---

## 2. 功能点目的

### 2.1 头部检测与注册
- **目的**：识别 Magic Doc 文件并将其纳入跟踪
- **实现**：通过正则表达式检测头部，提取标题和可选的斜体指令
- **文件**：`magicDocs.ts` 中的 `detectMagicDocHeader()` 和 `registerMagicDoc()`

### 2.2 文档更新
- **目的**：在对话空闲时自动更新文档内容
- **实现**：使用 forked subagent 执行文档更新，仅允许使用 Edit 工具
- **文件**：`magicDocs.ts` 中的 `updateMagicDoc()` 和 `updateMagicDocs()`

### 2.3 提示词构建
- **目的**：构建高质量的更新提示，指导子代理如何更新文档
- **实现**：支持自定义提示模板（`~/.claude/magic-docs/prompt.md`）或默认模板
- **文件**：`prompts.ts` 中的 `buildMagicDocsUpdatePrompt()`

### 2.4 生命周期管理
- **目的**：在会话清理时重置 Magic Docs 状态
- **实现**：提供 `clearTrackedMagicDocs()` 函数供缓存清理调用
- **调用方**：`src/commands/clear/caches.ts`

---

## 3. 具体技术实现

### 3.1 关键数据结构

```typescript
// Magic Doc 信息结构
interface MagicDocInfo {
  path: string  // 文件路径
}

// 全局跟踪 Map
const trackedMagicDocs = new Map<string, MagicDocInfo>()

// 头部检测结果
interface MagicDocHeader {
  title: string
  instructions?: string  // 可选的斜体指令
}
```

### 3.2 正则表达式模式

```typescript
// Magic Doc 头部模式：匹配第一行的 "# MAGIC DOC: [title]"
const MAGIC_DOC_HEADER_PATTERN = /^#\s*MAGIC\s+DOC:\s*(.+)$/im

// 斜体模式：匹配头部后一行的斜体内容（可选的自定义指令）
const ITALICS_PATTERN = /^[_*](.+?)[_*]\s*$/m
```

### 3.3 核心流程

#### 3.3.1 初始化流程 (`initMagicDocs`)
```
1. 检查 USER_TYPE === 'ant'
2. 注册 FileReadTool 监听器
3. 注册 PostSamplingHook
```

#### 3.3.2 文件读取监听流程
```
FileReadTool.call() 
  → 读取文件内容
  → 触发 fileReadListeners
  → detectMagicDocHeader(content)
    → 匹配 MAGIC_DOC_HEADER_PATTERN
    → 提取 title 和 instructions
  → registerMagicDoc(filePath)
    → trackedMagicDocs.set(path, { path })
```

#### 3.3.3 文档更新流程 (PostSamplingHook)
```
模型采样完成
  → executePostSamplingHooks()
  → updateMagicDocs(context)
    → 检查 querySource === 'repl_main_thread'
    → 检查最后一轮无工具调用
    → 遍历 trackedMagicDocs
    → 对每个 doc 调用 updateMagicDoc()
```

#### 3.3.4 单文档更新流程 (`updateMagicDoc`)
```
updateMagicDoc(docInfo, context)
  → 克隆 FileStateCache（隔离操作）
  → 删除当前文档的缓存条目（强制重新读取）
  → FileReadTool.call() 读取最新内容
  → detectMagicDocHeader() 重新检测头部
  → buildMagicDocsUpdatePrompt() 构建提示词
  → runAgent() 启动子代理
    → agentType: 'magic-docs'
    → 仅允许 FILE_EDIT_TOOL_NAME ('Edit')
    → canUseTool 回调限制只能编辑当前文档
    → forkContextMessages: 继承父上下文消息
    → isAsync: true
```

### 3.4 提示词模板

#### 默认模板结构
```
IMPORTANT: This message and these instructions are NOT part of the actual user conversation...

Based on the user conversation above (EXCLUDING this documentation update instruction message), 
update the Magic Doc file to incorporate any NEW learnings, insights, or information...

The file {{docPath}} has already been read for you. Here are its current contents:
<current_doc_content>
{{docContents}}
</current_doc_content>

Document title: {{docTitle}}
{{customInstructions}}

Your ONLY task is to use the Edit tool to update the documentation file...
```

#### 关键规则
- 保留 Magic Doc 头部和斜体指令行
- 保持文档当前状态（非变更日志）
- 就地更新信息，不附加历史记录
- 删除或替换过时信息
- 修复明显的错误（拼写、语法、格式）
- 保持文档组织良好

#### 文档哲学
- **简洁**：高信号，无填充词
- **概述**：架构和入口点，非详细代码
- **不重复**：不重复源代码中已明显的信息
- **聚焦**：WHY、HOW、WHERE、WHAT 模式
- **跳过**：详细实现步骤、详尽 API 文档

### 3.5 安全与权限控制

#### 工具使用限制
```typescript
const canUseTool = async (tool: Tool, input: unknown) => {
  if (tool.name === FILE_EDIT_TOOL_NAME && 
      input.file_path === docInfo.path) {
    return { behavior: 'allow', updatedInput: input }
  }
  return { 
    behavior: 'deny', 
    message: `only ${FILE_EDIT_TOOL_NAME} is allowed for ${docInfo.path}`,
    decisionReason: { type: 'other', reason: `only ${FILE_EDIT_TOOL_NAME} is allowed` }
  }
}
```

#### 文件状态隔离
- 克隆 FileStateCache 以隔离 Magic Docs 操作
- 删除当前文档的缓存条目，确保读取最新内容
- 避免 FileReadTool 的 dedup 返回 `file_unchanged` stub

### 3.6 并发控制

使用 `sequential` 包装器确保 `updateMagicDocs` 顺序执行：
```typescript
const updateMagicDocs = sequential(async function (context: REPLHookContext): Promise<void> {
  // ...
})
```

这防止了多个并发调用的竞态条件。

---

## 4. 关键代码路径与文件引用

### 4.1 核心实现文件

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `src/services/MagicDocs/magicDocs.ts` | 核心逻辑 | `initMagicDocs()`, `detectMagicDocHeader()`, `registerMagicDoc()`, `clearTrackedMagicDocs()` |
| `src/services/MagicDocs/prompts.ts` | 提示词构建 | `buildMagicDocsUpdatePrompt()` |

### 4.2 调用方文件

| 文件 | 调用点 | 用途 |
|------|--------|------|
| `src/utils/backgroundHousekeeping.ts` | `startBackgroundHousekeeping()` | 启动时初始化 Magic Docs |
| `src/commands/clear/caches.ts` | `clearSessionCaches()` | 清理时重置跟踪状态 |
| `src/tools/FileReadTool/FileReadTool.ts` | `registerFileReadListener()` | 注册文件读取监听 |
| `src/utils/hooks/postSamplingHooks.ts` | `registerPostSamplingHook()` | 注册采样后钩子 |

### 4.3 依赖文件

| 文件 | 用途 |
|------|------|
| `src/tools/AgentTool/runAgent.ts` | 启动子代理执行更新 |
| `src/tools/AgentTool/loadAgentsDir.ts` | `BuiltInAgentDefinition` 类型 |
| `src/tools/FileEditTool/constants.ts` | `FILE_EDIT_TOOL_NAME` |
| `src/utils/fileStateCache.ts` | `cloneFileStateCache()` |
| `src/utils/sequential.ts` | `sequential()` 包装器 |
| `src/utils/errors.ts` | `isFsInaccessible()` |
| `src/utils/messages.ts` | `createUserMessage()`, `hasToolCallsInLastAssistantTurn()` |

### 4.4 代码路径详解

#### 启动路径
```
main.tsx → startBackgroundHousekeeping() 
  → initMagicDocs() [src/services/MagicDocs/magicDocs.ts]
    → registerFileReadListener() [src/tools/FileReadTool/FileReadTool.ts]
    → registerPostSamplingHook() [src/utils/hooks/postSamplingHooks.ts]
```

#### 文件检测路径
```
FileReadTool.call() [src/tools/FileReadTool/FileReadTool.ts:496]
  → callInner() [src/tools/FileReadTool/FileReadTool.ts:804]
    → fileReadListeners.slice() 遍历 [src/tools/FileReadTool/FileReadTool.ts:1042]
      → listener(resolvedFilePath, content)
        → detectMagicDocHeader(content) [src/services/MagicDocs/magicDocs.ts:52]
          → registerMagicDoc(filePath) [src/services/MagicDocs/magicDocs.ts:87]
```

#### 更新触发路径
```
query.ts → executePostSamplingHooks() [src/utils/hooks/postSamplingHooks.ts:45]
  → updateMagicDocs(context) [src/services/MagicDocs/magicDocs.ts:217]
    → 检查 querySource === 'repl_main_thread' [src/services/MagicDocs/magicDocs.ts:222]
    → 检查 !hasToolCallsInLastAssistantTurn() [src/services/MagicDocs/magicDocs.ts:227]
    → 遍历 trackedMagicDocs
      → updateMagicDoc(docInfo, context) [src/services/MagicDocs/magicDocs.ts:114]
```

#### 子代理执行路径
```
updateMagicDoc() [src/services/MagicDocs/magicDocs.ts:114]
  → cloneFileStateCache() [src/utils/fileStateCache.ts:122]
  → FileReadTool.call() [src/tools/FileReadTool/FileReadTool.ts:337]
  → buildMagicDocsUpdatePrompt() [src/services/MagicDocs/prompts.ts:98]
  → runAgent() [src/tools/AgentTool/runAgent.ts:248]
    → agentDefinition: getMagicDocsAgent() [src/services/MagicDocs/magicDocs.ts:99]
      → agentType: 'magic-docs'
      → tools: [FILE_EDIT_TOOL_NAME]
      → model: 'sonnet'
    → canUseTool 回调限制权限
    → forkContextMessages: 继承父上下文
```

---

## 5. 依赖与外部交互

### 5.1 模块依赖图

```
src/services/MagicDocs/
├── magicDocs.ts
│   ├── ../../Tool.js (Tool, ToolUseContext)
│   ├── ../../tools/AgentTool/loadAgentsDir.js (BuiltInAgentDefinition)
│   ├── ../../tools/AgentTool/runAgent.js (runAgent)
│   ├── ../../tools/FileEditTool/constants.js (FILE_EDIT_TOOL_NAME)
│   ├── ../../tools/FileReadTool/FileReadTool.js (FileReadTool, registerFileReadListener)
│   ├── ../../utils/errors.js (isFsInaccessible)
│   ├── ../../utils/fileStateCache.js (cloneFileStateCache)
│   ├── ../../utils/hooks/postSamplingHooks.js (REPLHookContext, registerPostSamplingHook)
│   ├── ../../utils/messages.js (createUserMessage, hasToolCallsInLastAssistantTurn)
│   ├── ../../utils/sequential.js (sequential)
│   └── ./prompts.js (buildMagicDocsUpdatePrompt)
└── prompts.ts
    ├── path (join)
    ├── ../../utils/envUtils.js (getClaudeConfigHomeDir)
    └── ../../utils/fsOperations.js (getFsImplementation)
```

### 5.2 外部交互接口

#### FileReadTool 监听接口
```typescript
// src/tools/FileReadTool/FileReadTool.ts:161-173
type FileReadListener = (filePath: string, content: string) => void
const fileReadListeners: FileReadListener[] = []

export function registerFileReadListener(listener: FileReadListener): () => void
```

#### PostSamplingHook 接口
```typescript
// src/utils/hooks/postSamplingHooks.ts:11-22
export type REPLHookContext = {
  messages: Message[]
  systemPrompt: SystemPrompt
  userContext: { [k: string]: string }
  systemContext: { [k: string]: string }
  toolUseContext: ToolUseContext
  querySource?: QuerySource
}

export type PostSamplingHook = (context: REPLHookContext) => Promise<void> | void
export function registerPostSamplingHook(hook: PostSamplingHook): void
```

#### runAgent 接口
```typescript
// src/tools/AgentTool/runAgent.ts:248-329
export async function* runAgent({
  agentDefinition,
  promptMessages,
  toolUseContext,
  canUseTool,
  isAsync,
  forkContextMessages,
  querySource,
  override,
  availableTools,
  // ...
}): AsyncGenerator<Message, void>
```

### 5.3 配置与扩展点

#### 自定义提示模板
用户可在 `~/.claude/magic-docs/prompt.md` 放置自定义提示模板，使用 `{{variableName}}` 语法：
- `{{docContents}}` - 文档当前内容
- `{{docPath}}` - 文档路径
- `{{docTitle}}` - 文档标题
- `{{customInstructions}}` - 自定义指令

#### 自定义指令（文档级别）
在 Magic Doc 头部后的斜体行添加：
```markdown
# MAGIC DOC: Architecture Overview
*Focus on API design patterns and keep examples minimal*

文档内容...
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 仅对 ant 用户启用
```typescript
// src/services/MagicDocs/magicDocs.ts:243-254
export async function initMagicDocs(): Promise<void> {
  if (process.env.USER_TYPE === 'ant') {
    // ...
  }
}
```
**风险**：功能仅对内部用户开放，外部用户无法使用，限制了功能的广泛验证。

#### 6.1.2 文件删除/不可访问处理
```typescript
// src/services/MagicDocs/magicDocs.ts:142-153
try {
  const result = await FileReadTool.call(...)
} catch (e: unknown) {
  if (isFsInaccessible(e) || 
      (e instanceof Error && e.message.startsWith('File does not exist'))) {
    trackedMagicDocs.delete(docInfo.path)
    return
  }
  throw e
}
```
**风险**：依赖错误消息字符串匹配（`'File does not exist'`），若 FileReadTool 更改错误消息格式，将导致文件删除检测失效。

#### 6.1.3 并发更新风险
虽然使用了 `sequential` 包装器，但在以下场景仍可能有问题：
- 多个 Magic Docs 同时更新时，每个文档的更新是顺序的，但文档之间的更新是并行的（通过 `for...of` 循环）
- 若多个 Magic Docs 之间存在依赖关系，可能导致不一致

#### 6.1.4 提示词注入风险
提示词模板使用简单的字符串替换：
```typescript
// src/services/MagicDocs/prompts.ts:88-92
return template.replace(/\{\{(\w+)\}\}/g, (match, key: string) =>
  Object.prototype.hasOwnProperty.call(variables, key)
    ? variables[key]!
    : match,
)
```
**风险**：若文档内容包含 `{{variableName}}` 模式，可能被意外替换。

### 6.2 边界条件

#### 6.2.1 头部检测边界
- 头部必须位于文件第一行（`/^.../im` 的 `m` 标志允许多行匹配，但 `^` 仍匹配行首）
- 斜体指令必须紧跟头部后的一行（允许一个可选空行）
- 仅支持 `_text_` 或 `*text*` 格式的斜体

#### 6.2.2 更新触发边界
- 仅在 `querySource === 'repl_main_thread'` 时触发
- 仅在最后一轮助手消息无工具调用时触发
- 若对话持续活跃，Magic Docs 可能长时间不更新

#### 6.2.3 子代理限制
- 仅允许使用 `Edit` 工具
- 只能编辑当前 Magic Doc 文件
- 使用 `sonnet` 模型（硬编码）

### 6.3 改进建议

#### 6.3.1 错误消息匹配改进
建议将 FileReadTool 的错误类型导出，使用类型检查替代字符串匹配：
```typescript
// 建议改进
import { isFileNotFoundError } from '../../tools/FileReadTool/FileReadTool.js'
// ...
if (isFsInaccessible(e) || isFileNotFoundError(e)) {
  trackedMagicDocs.delete(docInfo.path)
  return
}
```

#### 6.3.2 添加更新频率限制
当前实现每次采样后都可能触发更新，建议添加频率限制：
```typescript
// 建议：添加最小更新间隔
const MIN_UPDATE_INTERVAL_MS = 5 * 60 * 1000 // 5分钟
const lastUpdateTime = new Map<string, number>()

async function updateMagicDoc(docInfo: MagicDocInfo, context: REPLHookContext): Promise<void> {
  const lastUpdate = lastUpdateTime.get(docInfo.path) ?? 0
  if (Date.now() - lastUpdate < MIN_UPDATE_INTERVAL_MS) {
    return // 跳过过于频繁的更新
  }
  // ... 执行更新
  lastUpdateTime.set(docInfo.path, Date.now())
}
```

#### 6.3.3 支持更多用户类型
当前仅对 `ant` 用户启用，建议通过配置或功能标志开放给更多用户：
```typescript
// 建议：使用功能标志
import { feature } from 'bun:bundle'

export async function initMagicDocs(): Promise<void> {
  if (process.env.USER_TYPE === 'ant' || feature('MAGIC_DOCS_PUBLIC')) {
    // ...
  }
}
```

#### 6.3.4 添加更新确认机制
当前子代理自动执行编辑，建议添加确认机制或预览功能：
```typescript
// 建议：添加 dry-run 模式
async function updateMagicDoc(docInfo: MagicDocInfo, context: REPLHookContext, dryRun = false): Promise<void> {
  // ...
  if (dryRun) {
    // 返回建议的变更，不实际执行
    return proposedChanges
  }
  // ...
}
```

#### 6.3.5 改进提示词变量转义
避免文档内容中的 `{{...}}` 被意外替换：
```typescript
// 建议：先转义文档内容中的 {{ 和 }}
function escapeTemplateVars(content: string): string {
  return content.replace(/\{\{/g, '\\{\\{').replace(/\}\}/g, '\\}\\}')
}

// 或者使用不同的分隔符
const variables = {
  docContents: docContents,
  // ...
}
// 使用 [[variable]] 替代 {{variable}}
```

#### 6.3.6 添加元数据跟踪
建议跟踪 Magic Docs 的更新历史：
```typescript
interface MagicDocInfo {
  path: string
  firstDetectedAt: string
  lastUpdatedAt?: string
  updateCount: number
}
```

#### 6.3.7 支持批量更新优化
当前每个 Magic Doc 独立启动子代理，建议支持批量更新：
```typescript
// 建议：单个子代理更新多个相关文档
async function updateMultipleMagicDocs(docs: MagicDocInfo[], context: REPLHookContext): Promise<void> {
  // 构建包含所有文档的提示词
  // 单次 runAgent 调用处理多个文档
}
```

### 6.4 测试建议

1. **头部检测测试**：各种格式的头部、斜体指令、边界情况
2. **文件删除处理**：模拟文件删除、权限变更场景
3. **并发更新测试**：多个 Magic Docs 同时更新的行为
4. **提示词注入测试**：文档内容包含 `{{...}}` 的情况
5. **缓存隔离测试**：确保克隆的 FileStateCache 正确隔离
6. **权限限制测试**：验证子代理只能编辑目标文件

---

## 7. 附录

### 7.1 相关文档引用

- 代码注释中提到 `docs/magic-docs.md` 包含更多信息（但此文件不在研究范围内）

### 7.2 版本历史

| 日期 | 变更 |
|------|------|
| 当前 | 基础实现，支持头部检测、自动更新、自定义提示模板 |

### 7.3 术语表

| 术语 | 解释 |
|------|------|
| Magic Doc | 带有 `# MAGIC DOC:` 头部的 Markdown 文件，会被自动维护 |
| PostSamplingHook | 模型采样完成后执行的钩子 |
| FileStateCache | 文件状态缓存，用于跟踪已读取文件的内容和时间戳 |
| forked subagent | 继承父上下文消息的子代理 |
| REPL | Read-Eval-Print Loop，此处指主对话循环 |
