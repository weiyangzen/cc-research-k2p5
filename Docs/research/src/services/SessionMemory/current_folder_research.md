# SessionMemory 服务深度研究文档

## 1. 场景与职责

### 1.1 功能定位
SessionMemory 是 Claude Code 的核心后台服务，负责**自动维护一个 Markdown 格式的会话笔记文件**，记录当前对话的关键信息。它通过 forked subagent 在后台周期性运行，在不中断主对话流的情况下提取和更新会话摘要。

### 1.2 核心目标
- **上下文压缩替代方案**: 为传统的 Compact 功能提供基于结构化笔记的替代方案
- **会话恢复支持**: 记录关键状态、文件、错误修复等信息，支持会话恢复后的上下文重建
- **Away Summary 生成**: 为用户返回会话时生成"你离开期间"的摘要卡片
- **连续性保障**: 在长时间对话中保持关键信息的可访问性

### 1.3 触发场景
- 自动触发: 当对话 token 数和工具调用数达到阈值时
- 手动触发: 通过 `/summary` 命令（当前为 stub 实现）
- Compact 时集成: 在自动/手动 compact 时优先使用 SessionMemory

---

## 2. 功能点目的

### 2.1 核心功能模块

| 模块 | 文件 | 职责 |
|------|------|------|
| 主控制器 | `sessionMemory.ts` | 初始化、提取调度、阈值判断、forked agent 执行 |
| 配置与状态 | `sessionMemoryUtils.ts` | 配置管理、状态跟踪、文件读写、等待机制 |
| 提示词与模板 | `prompts.ts` | 模板定义、提示词构建、章节大小分析、截断处理 |

### 2.2 会话笔记结构

SessionMemory 维护的笔记文件包含 9 个标准章节：

```markdown
# Session Title
_简短描述性标题（5-10词）_

# Current State
_当前正在进行的工作、待完成任务、下一步_

# Task specification
_用户要求构建的内容、设计决策、解释性上下文_

# Files and Functions
_重要文件、内容概述、相关性_

# Workflow
_常用 bash 命令及执行顺序、输出解读_

# Errors & Corrections
_遇到的错误及修复方法、用户纠正、失败的方法_

# Codebase and System Documentation
_重要系统组件、工作原理、组合方式_

# Learnings
_有效的方法、无效的方法、需要避免的_

# Key results
_用户要求的具体输出（表格、答案、文档）_

# Worklog
_逐步工作记录，每个步骤的简洁摘要_
```

### 2.3 阈值控制机制

**初始化阈值** (`minimumMessageTokensToInit`: 默认 10,000 tokens):
- 首次启用 SessionMemory 所需的最低上下文 token 数
- 使用与 autocompact 相同的 token 计算方式（input + output + cache）

**更新阈值** (`minimumTokensBetweenUpdate`: 默认 5,000 tokens):
- 两次提取之间的最小 token 增长数
- 测量自上次提取以来的实际上下文增长

**工具调用阈值** (`toolCallsBetweenUpdates`: 默认 3):
- 两次更新之间的最小工具调用次数
- 与 token 阈值共同决定是否触发提取

### 2.4 提取触发条件

```typescript
// 触发条件（需同时满足）:
// 1. token 阈值 AND 工具调用阈值 都满足，OR
// 2. token 阈值满足 AND 最后一条 assistant 消息没有工具调用（自然对话断点）
const shouldExtract =
  (hasMetTokenThreshold && hasMetToolCallThreshold) ||
  (hasMetTokenThreshold && !hasToolCallsInLastTurn)
```

**重要约束**: token 阈值始终是必需的，即使工具调用阈值已满足，也必须等待 token 阈值满足才能触发提取。这防止了过度频繁的提取。

---

## 3. 具体技术实现

### 3.1 核心数据结构与类型

**SessionMemoryConfig** (`sessionMemoryUtils.ts:18-29`):
```typescript
type SessionMemoryConfig = {
  minimumMessageTokensToInit: number  // 初始化阈值
  minimumTokensBetweenUpdate: number  // 更新间隔阈值
  toolCallsBetweenUpdates: number     // 工具调用间隔
}
```

**模块级状态变量** (`sessionMemoryUtils.ts:39-53`):
```typescript
let sessionMemoryConfig: SessionMemoryConfig     // 当前配置
let lastSummarizedMessageId: string | undefined  // 上次摘要消息ID
let extractionStartedAt: number | undefined      // 提取开始时间戳
let tokensAtLastExtraction = 0                   // 上次提取时的token数
let sessionMemoryInitialized = false             // 是否已初始化
```

**模块级状态** (`sessionMemory.ts:99`):
```typescript
let lastMemoryMessageUuid: string | undefined    // 上次提取时的消息UUID
```

### 3.2 关键流程

#### 3.2.1 初始化流程 (`initSessionMemory`)

```typescript
// src/services/SessionMemory/sessionMemory.ts:357-375
export function initSessionMemory(): void {
  // 1. 远程模式跳过
  if (getIsRemoteMode()) return
  
  // 2. 检查 autocompact 是否启用（SessionMemory 依赖此设置）
  const autoCompactEnabled = isAutoCompactEnabled()
  
  // 3. 记录初始化事件（ant-only）
  logEvent('tengu_session_memory_init', { auto_compact_enabled: autoCompactEnabled })
  
  // 4. 如果 autocompact 禁用，直接返回
  if (!autoCompactEnabled) return
  
  // 5. 注册 post-sampling hook（gate 检查延迟到 hook 运行时）
  registerPostSamplingHook(extractSessionMemory)
}
```

#### 3.2.2 提取流程 (`extractSessionMemory`)

```typescript
// src/services/SessionMemory/sessionMemory.ts:272-350
const extractSessionMemory = sequential(async function (context: REPLHookContext) {
  // 1. 仅主 REPL 线程运行
  if (querySource !== 'repl_main_thread') return
  
  // 2. 检查 feature gate（缓存值，非阻塞）
  if (!isSessionMemoryGateEnabled()) return
  
  // 3. 延迟初始化配置（仅一次）
  initSessionMemoryConfigIfNeeded()
  
  // 4. 检查阈值
  if (!shouldExtractMemory(messages)) return
  
  // 5. 标记提取开始
  markExtractionStarted()
  
  // 6. 创建隔离上下文
  const setupContext = createSubagentContext(toolUseContext)
  
  // 7. 设置文件系统并读取当前状态
  const { memoryPath, currentMemory } = await setupSessionMemoryFile(setupContext)
  
  // 8. 构建提取提示词
  const userPrompt = await buildSessionMemoryUpdatePrompt(currentMemory, memoryPath)
  
  // 9. 运行 forked agent 执行提取
  await runForkedAgent({
    promptMessages: [createUserMessage({ content: userPrompt })],
    cacheSafeParams: createCacheSafeParams(context),
    canUseTool: createMemoryFileCanUseTool(memoryPath),
    querySource: 'session_memory',
    forkLabel: 'session_memory',
    overrides: { readFileState: setupContext.readFileState },
  })
  
  // 10. 记录指标和更新状态
  logEvent('tengu_session_memory_extraction', { ... })
  recordExtractionTokenCount(tokenCountWithEstimation(messages))
  updateLastSummarizedMessageIdIfSafe(messages)
  markExtractionCompleted()
})
```

#### 3.2.3 文件设置流程 (`setupSessionMemoryFile`)

```typescript
// src/services/SessionMemory/sessionMemory.ts:183-233
async function setupSessionMemoryFile(toolUseContext: ToolUseContext) {
  // 1. 创建目录（权限 0o700）
  const sessionMemoryDir = getSessionMemoryDir()
  await fs.mkdir(sessionMemoryDir, { mode: 0o700 })
  
  // 2. 获取文件路径
  const memoryPath = getSessionMemoryPath()
  
  // 3. 如果文件不存在，创建并写入模板
  try {
    await writeFile(memoryPath, '', { encoding: 'utf-8', mode: 0o600, flag: 'wx' })
    const template = await loadSessionMemoryTemplate()
    await writeFile(memoryPath, template, { encoding: 'utf-8', mode: 0o600 })
  } catch (e) {
    if (code !== 'EEXIST') throw e  // 忽略已存在错误
  }
  
  // 4. 清除缓存并使用 FileReadTool 读取内容
  toolUseContext.readFileState.delete(memoryPath)
  const result = await FileReadTool.call({ file_path: memoryPath }, toolUseContext)
  
  return { memoryPath, currentMemory }
}
```

### 3.3 提示词构建机制

**默认模板** (`prompts.ts:11-41`):
- 9 个标准章节，每个章节包含标题和斜体描述
- 描述作为模板指令，指导 AI 填充内容

**更新提示词** (`prompts.ts:43-81`):
- 强调这是"笔记提取指令"，不是用户对话的一部分
- 要求基于用户对话更新笔记文件
- 严格约束：
  - 不得修改章节标题（`# ` 开头）
  - 不得删除斜体描述行（`_..._`）
  - 只更新描述行下方的实际内容
  - 可以并行进行多个 Edit 工具调用
  - 完成后立即停止

**章节大小控制** (`prompts.ts:134-196`):
- 每章节最大 ~2000 tokens (`MAX_SECTION_LENGTH`)
- 总文件最大 ~12000 tokens (`MAX_TOTAL_SESSION_MEMORY_TOKENS`)
- 超限时生成警告提示，要求压缩内容

### 3.4 权限控制

**工具限制** (`sessionMemory.ts:460-482`):
```typescript
export function createMemoryFileCanUseTool(memoryPath: string): CanUseToolFn {
  return async (tool: Tool, input: unknown) => {
    // 只允许对特定内存文件使用 FileEditTool
    if (tool.name === FILE_EDIT_TOOL_NAME && 
        input?.file_path === memoryPath) {
      return { behavior: 'allow', updatedInput: input }
    }
    return { behavior: 'deny', message: `only ${FILE_EDIT_TOOL_NAME} on ${memoryPath} is allowed` }
  }
}
```

### 3.5 与 Compact 的集成

**SessionMemory Compact** (`src/services/compact/sessionMemoryCompact.ts`):

1. **优先级**: SessionMemory Compact 优先于传统 Compact 尝试
2. **触发条件**: 
   - Feature gate `tengu_session_memory` 和 `tengu_sm_compact` 都启用
   - 或环境变量 `ENABLE_CLAUDE_CODE_SM_COMPACT` 设置

3. **消息保留策略**:
   - 从 `lastSummarizedMessageId` 之后的消息开始保留
   - 向后扩展以满足最小 token 数（默认 10,000）和最小文本消息数（默认 5）
   - 不超过最大 token 数（默认 40,000）
   - 调整索引以保留 tool_use/tool_result 对

4. **Compact 结果构建**:
   - 创建 compact boundary marker
   - 将会话记忆内容作为用户摘要消息
   - 执行 session start hooks 恢复 CLAUDE.md 等上下文
   - 返回 `CompactionResult`

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件路径 | 行数 | 核心职责 |
|---------|------|---------|
| `src/services/SessionMemory/sessionMemory.ts` | 495 | 主控制器：初始化、提取调度、forked agent 执行 |
| `src/services/SessionMemory/sessionMemoryUtils.ts` | 207 | 配置管理、状态跟踪、文件读写、等待机制 |
| `src/services/SessionMemory/prompts.ts` | 324 | 模板、提示词构建、章节分析、截断处理 |

### 4.2 依赖文件

| 文件路径 | 依赖类型 | 用途 |
|---------|---------|------|
| `src/utils/permissions/filesystem.ts` | 路径解析 | `getSessionMemoryDir()`, `getSessionMemoryPath()` |
| `src/utils/forkedAgent.ts` | 子代理执行 | `runForkedAgent()`, `createSubagentContext()`, `createCacheSafeParams()` |
| `src/utils/hooks/postSamplingHooks.ts` | Hook 注册 | `registerPostSamplingHook()`, `REPLHookContext` |
| `src/utils/messages.ts` | 消息处理 | `hasToolCallsInLastAssistantTurn()`, `createUserMessage()` |
| `src/services/compact/sessionMemoryCompact.ts` | Compact 集成 | `trySessionMemoryCompaction()` |
| `src/services/compact/autoCompact.ts` | 自动压缩 | `isAutoCompactEnabled()`, `autoCompactIfNeeded()` |
| `src/services/analytics/growthbook.ts` | Feature Gate | `getFeatureValue_CACHED_MAY_BE_STALE()`, `getDynamicConfig_CACHED_MAY_BE_STALE()` |
| `src/services/awaySummary.ts` | 离开摘要 | `getSessionMemoryContent()` |

### 4.3 调用方

| 调用方 | 调用点 | 用途 |
|-------|-------|------|
| `src/setup.ts:294` | `initSessionMemory()` | 应用启动时初始化 |
| `src/services/compact/autoCompact.ts:288-310` | `trySessionMemoryCompaction()` | 自动压缩时优先尝试 |
| `src/commands/compact/compact.ts:57-83` | `trySessionMemoryCompaction()` | 手动 /compact 命令 |
| `src/services/awaySummary.ts:38` | `getSessionMemoryContent()` | 生成离开摘要 |

### 4.4 关键代码路径流程图

```
应用启动
    │
    ▼
setup.ts: initSessionMemory()
    │
    ▼
注册 postSamplingHook(extractSessionMemory)
    │
    ▼
每次 API 调用后 → executePostSamplingHooks()
    │
    ▼
extractSessionMemory() [sequential 包装，防止并发]
    │
    ├── 检查 querySource === 'repl_main_thread'
    ├── 检查 feature gate (tengu_session_memory)
    ├── 检查阈值 (shouldExtractMemory)
    │       ├── tokenCountWithEstimation(messages) >= minimumMessageTokensToInit
    │       └── countToolCallsSince() >= toolCallsBetweenUpdates
    │
    ▼
setupSessionMemoryFile()
    │
    ▼
runForkedAgent()
    │
    ├── createSubagentContext() [隔离上下文]
    ├── createCacheSafeParams() [缓存安全参数]
    └── query() loop
    │
    ▼
markExtractionCompleted()
```

---

## 5. 依赖与外部交互

### 5.1 Feature Flags

| Flag | 类型 | 默认值 | 用途 |
|------|------|-------|------|
| `tengu_session_memory` | boolean | false | 主功能开关 |
| `tengu_sm_config` | JSON | `{}` | 远程配置覆盖 |
| `tengu_sm_compact` | boolean | false | Compact 集成开关 |
| `tengu_sm_compact_config` | JSON | `{}` | Compact 配置覆盖 |

### 5.2 环境变量

| 变量 | 用途 |
|------|------|
| `ENABLE_CLAUDE_CODE_SM_COMPACT` | 强制启用 SM Compact |
| `DISABLE_CLAUDE_CODE_SM_COMPACT` | 强制禁用 SM Compact |
| `USER_TYPE=ant` | 启用详细日志事件 |

### 5.3 文件系统交互

**会话记忆文件路径**:
```
{projectDir}/{sessionId}/session-memory/summary.md
```

**自定义模板路径**:
```
~/.claude/session-memory/config/template.md
~/.claude/session-memory/config/prompt.md
```

**权限**:
- 目录: `0o700` (所有者读写执行)
- 文件: `0o600` (所有者读写)

### 5.4 外部服务交互

| 服务 | 交互方式 | 用途 |
|------|---------|------|
| GrowthBook | `getFeatureValue_CACHED_MAY_BE_STALE()` | Feature gate 检查 |
| Analytics | `logEvent()` | 指标记录 (`tengu_session_memory_*`) |
| Anthropic API | `runForkedAgent()` → `query()` | 提取子代理执行 |

### 5.5 并发控制

**Sequential 包装** (`src/utils/sequential.ts`):
- `extractSessionMemory` 被 `sequential()` 包装
- 确保同时只有一个提取任务在执行
- 防止多个 hook 触发导致的并发问题

**等待机制** (`waitForSessionMemoryExtraction`):
- Compact 操作前调用，等待进行中的提取完成
- 15 秒超时，60 秒陈旧检测

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 阈值判断竞态条件
**问题**: `shouldExtractMemory` 使用模块级状态 `lastMemoryMessageUuid` 计算工具调用数，但在多线程/并发场景下可能不一致。

**缓解**: 使用 `sequential()` 包装确保单线程执行。

#### 6.1.2 文件权限安全风险
**问题**: 会话记忆文件包含敏感对话内容，文件权限 `0o600` 依赖底层文件系统正确实现。

**缓解**: 使用 `getFsImplementation()` 获取安全的文件系统实现。

#### 6.1.3 提示词缓存失效
**问题**: Forked agent 使用 `createCacheSafeParams()` 共享父级提示词缓存，但如果 `maxOutputTokens` 被覆盖，会导致 `budget_tokens` 变化，破坏缓存。

**缓解**: SessionMemory 不设置 `maxOutputTokens`，保持缓存一致性。

#### 6.1.4 无限提取循环风险
**问题**: 如果提取后的内容仍然很大，可能再次触发阈值。

**缓解**: `minimumTokensBetweenUpdate` 阈值确保至少增长 5000 tokens 才能再次触发。

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| 远程模式 | `initSessionMemory()` 直接返回，不注册 hook |
| Autocompact 禁用 | 不注册 hook，功能完全关闭 |
| Feature gate 关闭 | Hook 运行时发现 gate 关闭，静默返回 |
| 会话恢复 | `lastSummarizedMessageId` 未设置，保留所有消息 |
| 空模板 | `isSessionMemoryEmpty()` 检测，回退到传统 Compact |
| 提取超时 | 15 秒后 `waitForSessionMemoryExtraction()` 返回 |
| 子代理执行 | `querySource !== 'repl_main_thread'` 时跳过 |

### 6.3 改进建议

#### 6.3.1 配置热更新
**现状**: 配置只在首次 hook 运行时加载，之后不再更新。
**建议**: 定期刷新远程配置，或提供配置变更通知机制。

#### 6.3.2 提取失败重试
**现状**: 提取失败没有自动重试机制。
**建议**: 添加指数退避重试，或标记失败状态避免频繁尝试。

#### 6.3.3 章节内容去重
**现状**: 重复内容可能在章节中累积。
**建议**: 在提示词中添加去重指令，或实现智能合并逻辑。

#### 6.3.4 多会话记忆关联
**现状**: 每个会话独立维护记忆文件。
**建议**: 探索跨会话记忆关联，支持项目级知识累积。

#### 6.3.5 提取质量评估
**现状**: 没有自动评估提取内容的质量。
**建议**: 添加启发式检查（如章节长度分布、关键信息覆盖率），低质量时触发重新提取。

#### 6.3.6 `/summary` 命令完整实现
**现状**: `src/commands/summary/index.js` 是 stub 实现。
**建议**: 完成命令实现，允许用户手动触发提取并查看当前记忆内容。

### 6.4 监控指标

当前已记录的指标事件：
- `tengu_session_memory_init`: 初始化事件
- `tengu_session_memory_gate_disabled`: Gate 关闭检测
- `tengu_session_memory_file_read`: 文件读取
- `tengu_session_memory_extraction`: 提取完成（含 token 使用）
- `tengu_session_memory_manual_extraction`: 手动提取
- `tengu_session_memory_loaded`: 内容加载
- `tengu_sm_compact_*`: Compact 集成相关事件

建议添加：
- 提取质量评分
- 章节大小分布
- 提取失败原因分类
- 用户查看/编辑记忆文件的频率

---

## 7. 总结

SessionMemory 是 Claude Code 上下文管理架构的重要组成部分，通过自动维护结构化会话笔记，为长对话提供了比传统 Compact 更智能的上下文保留方案。其核心设计原则包括：

1. **后台异步执行**: 不阻塞主对话流
2. **阈值驱动**: 基于 token 数和工具调用数智能触发
3. **安全隔离**: Forked agent 执行，严格权限控制
4. **渐进式增强**: 与传统 Compact 共存，优先尝试
5. **可观测性**: 详细的指标记录和调试日志

该服务目前处于实验阶段（feature-gated），未来可能替代或补充传统 Compact 成为主要的上下文压缩机制。
