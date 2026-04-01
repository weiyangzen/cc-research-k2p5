# Research: src/commands/compact

## 1. 场景与职责

### 1.1 模块定位
`src/commands/compact` 是 Claude Code CLI 的 **对话上下文压缩命令** 实现模块。当用户与 Claude 的长对话接近或超出模型的上下文窗口限制时，该模块负责将历史对话总结为摘要，丢弃详细历史但保留关键信息，使对话能够继续。

### 1.2 核心使用场景

| 场景 | 触发方式 | 说明 |
|------|----------|------|
| **手动压缩** | 用户输入 `/compact [自定义指令]` | 用户主动触发，可选择性地提供自定义总结指令 |
| **自动压缩** | 系统检测 token 数超过阈值时自动触发 | 由 `autoCompactIfNeeded()` 在 query 循环中调用 |
| **响应式压缩** | API 返回 prompt-too-long 错误时触发 | Reactive Compact 模式，作为兜底恢复机制 |
| **部分压缩** | REPL 中通过消息选择器触发 | 保留部分消息，仅压缩指定范围 |
| **Session Memory 压缩** | 优先尝试的轻量级压缩 | 利用已提取的 session memory 避免调用总结 API |

### 1.3 环境控制

```typescript
// 禁用 compact 相关功能的环境变量
DISABLE_COMPACT=true          # 完全禁用 compact 命令和自动压缩
DISABLE_AUTO_COMPACT=true     # 仅禁用自动压缩，保留手动 /compact
ENABLE_CLAUDE_CODE_SM_COMPACT=true  # 强制启用 session memory 压缩
```

---

## 2. 功能点目的

### 2.1 主要功能点

#### 2.1.1 传统完整压缩 (Legacy Full Compaction)
- **目的**: 将整个对话历史总结为结构化摘要
- **输出**: 系统边界消息 + 用户可见的总结消息 + 附件（文件、技能、计划等）
- **实现**: `compactConversation()` in `src/services/compact/compact.ts`

#### 2.1.2 Session Memory 压缩
- **目的**: 利用已提取的 session memory 避免昂贵的 API 调用
- **优势**: 无需调用总结 API，响应更快，成本更低
- **实现**: `trySessionMemoryCompaction()` in `src/services/compact/sessionMemoryCompact.ts`
- **条件**: 需要 `tengu_session_memory` 和 `tengu_sm_compact` feature flag 同时开启

#### 2.1.3 Microcompact (微压缩)
- **目的**: 在请求 API 前清除旧的工具结果，减少 token 数
- **两种模式**:
  - **Cached Microcompact**: 使用 Anthropic 的 cache_edits API 删除工具结果而不破坏缓存前缀
  - **Time-based Microcompact**: 当距离上次助手消息超过阈值（默认60分钟）时，清除旧工具结果
- **实现**: `microcompactMessages()` in `src/services/compact/microCompact.ts`

#### 2.1.4 响应式压缩 (Reactive Compact)
- **目的**: 当 API 返回 prompt-too-long 错误时，自动尝试压缩并重试
- **特点**: 被动触发，作为 proactive 自动压缩失败的兜底
- **条件**: `REACTIVE_COMPACT` feature flag 开启（ant-only）

#### 2.1.5 部分压缩 (Partial Compact)
- **目的**: 允许用户选择保留部分消息，仅压缩指定范围
- **方向**:
  - `'from'`: 从某消息开始向后压缩，保留前面消息
  - `'up_to'`: 压缩到某消息为止，保留后面消息
- **实现**: `partialCompactConversation()` in `src/services/compact/compact.ts`

### 2.2 压缩后附件恢复

压缩后会自动注入以下附件以保留关键上下文：

| 附件类型 | 目的 | 实现 |
|----------|------|------|
| 最近读取的文件 | 避免模型重新读取最近访问的文件 | `createPostCompactFileAttachments()` |
| 计划文件引用 | 保留当前计划状态 | `createPlanAttachmentIfNeeded()` |
| 计划模式指示 | 如果处于计划模式，保留相关指令 | `createPlanModeAttachmentIfNeeded()` |
| 调用的技能 | 保留已调用技能的完整内容 | `createSkillAttachmentIfNeeded()` |
| 异步代理状态 | 通知模型后台运行的代理 | `createAsyncAgentAttachmentsIfNeeded()` |
| 延迟加载工具 | 重新宣布已发现的延迟加载工具 | `getDeferredToolsDeltaAttachment()` |
| MCP 指令 | 重新注入 MCP 服务器指令 | `getMcpInstructionsDeltaAttachment()` |

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 CompactionResult
```typescript
export interface CompactionResult {
  boundaryMarker: SystemMessage           // 压缩边界标记
  summaryMessages: UserMessage[]          // 总结消息（用户可见）
  attachments: AttachmentMessage[]        // 附件消息
  hookResults: HookResultMessage[]        // SessionStart hook 结果
  messagesToKeep?: Message[]              // 保留的消息（部分压缩用）
  userDisplayMessage?: string             // 显示给用户的消息
  preCompactTokenCount?: number           // 压缩前 token 数
  postCompactTokenCount?: number          // 压缩后 token 数（API 调用总计）
  truePostCompactTokenCount?: number      // 真实压缩后上下文 token 数
  compactionUsage?: ReturnType<typeof getTokenUsage>  // API 使用统计
}
```

#### 3.1.2 SystemCompactBoundaryMessage
```typescript
export type SystemCompactBoundaryMessage = SystemMessage & {
  subtype: 'compact_boundary'
  compactMetadata: {
    trigger: 'manual' | 'auto'
    preTokens: number
    userContext?: string
    messagesSummarized?: number
    preCompactDiscoveredTools?: string[]  // 压缩前已发现的工具
    preservedSegment?: {                  // 保留的消息段元数据
      headUuid: UUID
      anchorUuid: UUID
      tailUuid: UUID
    }
  }
}
```

#### 3.1.3 AutoCompactTrackingState
```typescript
export type AutoCompactTrackingState = {
  compacted: boolean                      // 本轮是否已压缩
  turnCounter: number                     // 距离上次压缩的轮数
  turnId: string                          // 本轮唯一 ID
  consecutiveFailures?: number            // 连续失败次数（熔断器）
}
```

### 3.2 关键流程

#### 3.2.1 手动 /compact 命令流程

```
用户输入 /compact [自定义指令]
  ↓
commands/compact/index.ts 路由到 compact.ts
  ↓
compact.ts:call()
  ├── 1. 获取 compact 边界后的消息 (getMessagesAfterCompactBoundary)
  ├── 2. 尝试 Session Memory 压缩 (trySessionMemoryCompaction)
  │     └── 成功 → 返回结果
  ├── 3. 检查 Reactive-only 模式 (isReactiveOnlyMode)
  │     └── 是 → 走 reactiveCompactOnPromptTooLong 路径
  └── 4. 传统压缩路径
        ├── microcompactMessages (预压缩工具结果)
        ├── compactConversation (主压缩逻辑)
        │   ├── executePreCompactHooks (执行 pre_compact hooks)
        │   ├── streamCompactSummary (流式获取总结)
        │   │   ├── 优先: runForkedAgent (缓存共享路径)
        │   │   └── 回退: queryModelWithStreaming (常规流式)
        │   ├── 创建附件 (文件、技能、计划等)
        │   ├── executePostCompactHooks (执行 post_compact hooks)
        │   └── 记录分析事件 (tengu_compact)
        └── 返回 CompactionResult
```

#### 3.2.2 自动压缩流程

```
query.ts 主循环
  ↓
autoCompactIfNeeded() 检查
  ├── shouldAutoCompact()
  │   ├── 检查 querySource 排除 (session_memory, compact, marble_origami)
  │   ├── 检查 DISABLE_COMPACT / DISABLE_AUTO_COMPACT
  │   ├── 检查用户设置 (autoCompactEnabled)
  │   ├── 检查 Reactive-only 模式（如果开启则跳过 proactive）
  │   └── 检查 token 数是否超过阈值
  └── 如果满足条件
        ├── 尝试 Session Memory 压缩
        └── 失败则调用 compactConversation (isAutoCompact=true)
```

#### 3.2.3 Prompt-Too-Long 恢复流程

```
API 返回 prompt-too-long 错误
  ↓
query.ts 检测到 isWithheld413
  ↓
优先: Context Collapse 恢复 (如果开启)
  └── recoverFromOverflow() 提交暂存的 collapse
  ↓
如果仍失败或 collapse 未开启
  └── Reactive Compact 恢复
        └── reactiveCompact.tryReactiveCompact()
              └── reactiveCompactOnPromptTooLong()
                    ├── 分组消息 (groupMessagesByApiRound)
                    ├── 逐步剥离最旧的消息组
                    └── 重试直到成功或无法继续
```

### 3.3 核心算法

#### 3.3.1 消息分组 (groupMessagesByApiRound)
```typescript
export function groupMessagesByApiRound(messages: Message[]): Message[][] {
  // 按 API 往返分组：每次新的 assistant 响应开始为一个新组
  // 基于 message.id 判断（流式块共享相同的 message.id）
  // 这是 reactive compact 的剥离单元
}
```

#### 3.3.2 Token 阈值计算
```typescript
export function getAutoCompactThreshold(model: string): number {
  const effectiveContextWindow = getEffectiveContextWindowSize(model)
  // 默认: 上下文窗口 - 13K 缓冲区 (AUTOCOMPACT_BUFFER_TOKENS)
  // 可通过 CLAUDE_AUTOCOMPACT_PCT_OVERRIDE 环境变量覆盖百分比
}

export function calculateTokenWarningState(tokenUsage: number, model: string) {
  // 返回:
  // - percentLeft: 剩余百分比
  // - isAboveWarningThreshold: 是否超过警告阈值 (threshold - 20K)
  // - isAboveErrorThreshold: 是否超过错误阈值 (threshold - 20K)
  // - isAboveAutoCompactThreshold: 是否超过自动压缩阈值
  // - isAtBlockingLimit: 是否达到阻塞限制 (无法继续对话)
}
```

#### 3.3.3 Session Memory 压缩索引计算
```typescript
export function calculateMessagesToKeepIndex(
  messages: Message[],
  lastSummarizedIndex: number,
): number {
  // 从 lastSummarizedIndex + 1 开始
  // 向后扩展直到满足:
  //   - 至少 minTokens (默认 10K)
  //   - 至少 minTextBlockMessages (默认 5 条)
  // 或达到 maxTokens (默认 40K) 上限
  // 最后调整以保留完整的 tool_use/tool_result 对
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 命令入口

| 文件 | 职责 |
|------|------|
| `src/commands/compact/index.ts` | 命令定义和元数据，lazy-load 实际实现 |
| `src/commands/compact/compact.ts` | 命令主实现，处理手动 /compact 调用 |

### 4.2 核心服务

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `src/services/compact/compact.ts` | 完整压缩逻辑 | `compactConversation()`, `partialCompactConversation()`, `CompactionResult` |
| `src/services/compact/autoCompact.ts` | 自动压缩逻辑 | `autoCompactIfNeeded()`, `shouldAutoCompact()`, `getAutoCompactThreshold()` |
| `src/services/compact/microCompact.ts` | 微压缩逻辑 | `microcompactMessages()`, `resetMicrocompactState()` |
| `src/services/compact/sessionMemoryCompact.ts` | Session Memory 压缩 | `trySessionMemoryCompaction()` |
| `src/services/compact/grouping.ts` | 消息分组 | `groupMessagesByApiRound()` |
| `src/services/compact/prompt.ts` | 压缩提示词 | `getCompactPrompt()`, `getPartialCompactPrompt()`, `formatCompactSummary()` |
| `src/services/compact/postCompactCleanup.ts` | 压缩后清理 | `runPostCompactCleanup()` |
| `src/services/compact/compactWarningState.ts` | 警告状态管理 | `suppressCompactWarning()`, `clearCompactWarningSuppression()` |
| `src/services/compact/compactWarningHook.ts` | React Hook | `useCompactWarningSuppression()` |
| `src/services/compact/timeBasedMCConfig.ts` | 时间微压缩配置 | `getTimeBasedMCConfig()` |
| `src/services/compact/apiMicrocompact.ts` | API 微压缩配置 | `getAPIContextManagement()` |

### 4.3 集成点

| 文件 | 集成说明 |
|------|----------|
| `src/query.ts` | 主查询循环，调用 autoCompactIfNeeded，处理 PTL 恢复 |
| `src/utils/messages.ts` | 消息工具函数，包括 `createCompactBoundaryMessage()`, `isCompactBoundaryMessage()`, `getMessagesAfterCompactBoundary()` |
| `src/utils/processUserInput/processSlashCommand.tsx` | 处理 /compact 命令结果，构建压缩后消息列表 |
| `src/screens/REPL.tsx` | REPL 主组件，处理部分压缩 UI，重置微压缩状态 |
| `src/commands.ts` | 命令注册表，注册 compact 命令 |
| `src/types/command.ts` | 类型定义，包括 `LocalCommandResult` 中的 compact 类型 |

### 4.4 关键代码片段

#### 4.4.1 命令定义 (src/commands/compact/index.ts)
```typescript
const compact = {
  type: 'local',
  name: 'compact',
  description: 'Clear conversation history but keep a summary in context...',
  isEnabled: () => !isEnvTruthy(process.env.DISABLE_COMPACT),
  supportsNonInteractive: true,
  argumentHint: '<optional custom summarization instructions>',
  load: () => import('./compact.js'),
} satisfies Command
```

#### 4.4.2 压缩提示词结构 (src/services/compact/prompt.ts)
```typescript
const NO_TOOLS_PREAMBLE = `CRITICAL: Respond with TEXT ONLY. Do NOT call any tools...`
const BASE_COMPACT_PROMPT = `Your task is to create a detailed summary...`
// 包含 9 个部分的结构化总结要求:
// 1. Primary Request and Intent
// 2. Key Technical Concepts
// 3. Files and Code Sections
// 4. Errors and fixes
// 5. Problem Solving
// 6. All user messages
// 7. Pending Tasks
// 8. Current Work
// 9. Optional Next Step
```

#### 4.4.3 熔断器逻辑 (src/services/compact/autoCompact.ts)
```typescript
const MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES = 3

if (tracking?.consecutiveFailures !== undefined &&
    tracking.consecutiveFailures >= MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES) {
  return { wasCompacted: false }  // 熔断，停止尝试
}
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
src/commands/compact/
  ├── src/services/compact/*          # 核心压缩服务
  ├── src/utils/messages.ts           # 消息创建和查询工具
  ├── src/utils/hooks.ts              # Pre/Post compact hooks
  ├── src/utils/forkedAgent.ts        # Forked agent 路径（缓存共享）
  ├── src/services/api/claude.ts      # API 调用 (queryModelWithStreaming)
  ├── src/services/analytics/growthbook.ts  # Feature flags
  ├── src/utils/context.ts            # Token 计算
  ├── src/utils/tokens.ts             # Token 计数工具
  ├── src/utils/attachments.ts        # 附件创建
  └── src/utils/sessionStorage.ts     # 会话存储
```

### 5.2 Feature Flags

| Flag | 用途 | 位置 |
|------|------|------|
| `REACTIVE_COMPACT` | 启用响应式压缩模式 | ant-only |
| `CACHED_MICROCOMPACT` | 启用缓存微压缩 | ant-only |
| `CONTEXT_COLLAPSE` | 启用上下文折叠（与 compact 互斥） | ant-only |
| `PROMPT_CACHE_BREAK_DETECTION` | 检测提示缓存断裂 | ant-only |
| `tengu_session_memory` | 启用 session memory | GrowthBook |
| `tengu_sm_compact` | 启用 session memory 压缩 | GrowthBook |
| `tengu_compact_cache_prefix` | 启用压缩缓存共享（默认 true） | GrowthBook |
| `tengu_cobalt_raccoon` | Reactive-only 模式开关 | GrowthBook |
| `tengu_slate_heron` | 时间微压缩配置 | GrowthBook |

### 5.3 Hook 集成

压缩流程中执行的 hooks：

| Hook 类型 | 触发时机 | 用途 |
|-----------|----------|------|
| `pre_compact` | 压缩开始前 | 允许外部注入自定义指令或准备操作 |
| `post_compact` | 压缩成功后 | 允许外部基于总结执行操作 |
| `session_start` | 压缩后（替代原会话） | 重新注入 CLAUDE.md 等上下文 |

### 5.4 API 交互

| API | 用途 |
|-----|------|
| `queryModelWithStreaming` | 流式获取压缩总结（fallback 路径） |
| `runForkedAgent` | Forked agent 路径（缓存共享，优先路径） |
| `notifyCompaction` | 通知缓存断裂检测系统 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 循环压缩风险
- **问题**: 压缩后上下文仍可能超过阈值，导致连续自动压缩
- **缓解**: 
  - 熔断器机制 (`MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES = 3`)
  - `hasAttemptedReactiveCompact` 标志防止重复 reactive compact
  - `turnCounter` 跟踪距离上次压缩的轮数

#### 6.1.2 Session Memory 压缩失败回退
- **问题**: Session memory 压缩可能因多种原因失败（配置未初始化、找不到消息 ID 等）
- **缓解**: 所有路径都有明确的回退到传统压缩的逻辑

#### 6.1.3 Tool Use/Result 配对断裂
- **问题**: 压缩时可能切断 tool_use 和 tool_result 的配对关系
- **缓解**: 
  - `adjustIndexToPreserveAPIInvariants()` 调整索引保留完整配对
  - `ensureToolResultPairing` 在 API 层修复断裂配对

#### 6.1.4 缓存失效
- **问题**: 压缩后提示缓存可能断裂，导致额外的 token 成本
- **缓解**:
  - `notifyCompaction()` 重置缓存读取基线
  - Forked agent 路径尝试共享父对话的缓存前缀

### 6.2 边界情况

| 边界情况 | 处理策略 |
|----------|----------|
| 消息数不足 | 返回 `ERROR_MESSAGE_NOT_ENOUGH_MESSAGES` |
| 用户中断 (Esc) | 检测 `abortController.signal.aborted`，返回 "Compaction canceled." |
| API 返回 PTL | `truncateHeadForPTLRetry()` 逐步剥离最旧消息组，最多重试 3 次 |
| 无总结文本 | 记录 `tengu_compact_failed` 事件，抛出错误 |
| 响应式压缩媒体错误 | `isWithheldMediaSizeError` 检测并尝试 strip-images 重试 |
| 恢复会话 | Session memory 存在但 `lastSummarizedMessageId` 不存在时，视为 resumed session 处理 |

### 6.3 改进建议

#### 6.3.1 可观测性增强
- **建议**: 添加压缩质量评估指标（如压缩后模型性能对比）
- **现状**: 已有 `tengu_compact` 事件记录基本指标，但缺少质量反馈

#### 6.3.2 Session Memory 压缩优化
- **建议**: 优化 `calculateMessagesToKeepIndex` 算法，考虑消息重要性而不仅是 token 数
- **现状**: 仅基于 token 数和文本块数量做简单扩展

#### 6.3.3 部分压缩 UI 改进
- **建议**: 提供更直观的消息选择界面，支持多选和范围选择
- **现状**: 依赖 REPL 的消息选择器，交互较基础

#### 6.3.4 压缩后验证
- **建议**: 添加压缩后自动验证步骤，确保关键信息未丢失
- **现状**: 依赖模型在后续对话中自行发现信息缺失

#### 6.3.5 配置统一
- **建议**: 统一 session memory 压缩配置的来源（目前分散在 GrowthBook 和代码默认值）
- **现状**: `DEFAULT_SM_COMPACT_CONFIG` 和远程配置合并逻辑较复杂

### 6.4 测试建议

由于该模块缺乏自动化测试覆盖，建议添加：

1. **单元测试**: `groupMessagesByApiRound`, `calculateMessagesToKeepIndex`, `adjustIndexToPreserveAPIInvariants`
2. **集成测试**: 完整压缩流程，包括各种失败回退路径
3. **边界测试**: 空消息、单条消息、全工具结果消息等特殊场景
4. **性能测试**: 大上下文（10K+ 消息）下的压缩性能

---

## 附录：文件清单

### 核心文件
- `src/commands/compact/index.ts` (15 lines)
- `src/commands/compact/compact.ts` (287 lines)

### 服务文件
- `src/services/compact/compact.ts` (1705 lines)
- `src/services/compact/autoCompact.ts` (351 lines)
- `src/services/compact/microCompact.ts` (530 lines)
- `src/services/compact/sessionMemoryCompact.ts` (630 lines)
- `src/services/compact/grouping.ts` (63 lines)
- `src/services/compact/prompt.ts` (374 lines)
- `src/services/compact/postCompactCleanup.ts` (77 lines)
- `src/services/compact/compactWarningState.ts` (18 lines)
- `src/services/compact/compactWarningHook.ts` (16 lines)
- `src/services/compact/timeBasedMCConfig.ts` (43 lines)
- `src/services/compact/apiMicrocompact.ts` (153 lines)

### 相关文件（调用方/依赖方）
- `src/query.ts` - 主查询循环
- `src/utils/messages.ts` - 消息工具
- `src/utils/processUserInput/processSlashCommand.tsx` - 命令处理
- `src/screens/REPL.tsx` - REPL UI
- `src/commands.ts` - 命令注册
- `src/types/command.ts` - 类型定义
