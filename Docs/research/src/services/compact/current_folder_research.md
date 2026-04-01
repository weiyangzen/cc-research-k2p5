# 研究报告：src/services/compact

> 研究范围：代码、脚本、配置、测试及必要实现上下文  
> 执行器：kimi | 模型：k2p5  
> 生成时间：2026-04-01

---

## 一、场景与职责

`src/services/compact/` 是 Claude Code 的**对话上下文压缩（Context Compaction）服务**，负责在长对话超出模型上下文窗口前，通过算法或 LLM  summarization 将历史消息替换为更紧凑的表示，从而释放 token 预算、保证后续轮次可用。

### 1.1 业务场景

| 场景 | 说明 |
|------|------|
| **自动压缩（Auto-Compact）** | 当对话 token 数逼近阈值时，在查询循环（query loop）中自动触发，无需用户干预。 |
| **手动压缩（/compact）** | 用户通过 slash command 主动发起，可附带自定义 summarization 指令。 |
| **部分压缩（Partial Compact）** | REPL UI 中用户选中某条消息，选择 "Compact from here" 或 "Compact up to here"，只压缩消息的一部分。 |
| **微压缩（Micro-Compact）** | 在发送 API 请求前，通过清除旧 tool results 的内容（而非 summarization）快速释放 token，成本低、速度快。 |
| **会话记忆压缩（Session-Memory Compact）** | 实验性功能，利用后台持续维护的 `session-memory` 文件作为摘要，避免再调一次 LLM。 |

### 1.2 目录文件一览

```
src/services/compact/
├── compact.ts              (1705 行)  核心压缩引擎：full / partial compact、post-compact 附件重建
├── autoCompact.ts          (351 行)   自动压缩决策与 orchestration
├── microCompact.ts         (530 行)   微压缩实现（time-based + cached cache-editing）
├── sessionMemoryCompact.ts (630 行)   会话记忆压缩实验
├── prompt.ts               (374 行)   compaction 的 system/user prompt 模板与格式化
├── grouping.ts             (63 行)    API-round 级别的消息分组工具
├── postCompactCleanup.ts   (77 行)    压缩后全局状态清理
├── apiMicrocompact.ts      (153 行)   基于 API 原生 context management 的策略配置
├── timeBasedMCConfig.ts    (43 行)    time-based microcompact 的 GrowthBook 配置
├── compactWarningState.ts  (18 行)    压缩警告的 React-free store
└── compactWarningHook.ts   (16 行)    订阅压缩警告状态的 React hook
```

---

## 二、功能点目的

### 2.1 Full Compaction（`compactConversation`）

**目的**：将整个对话历史交给一个专门的 "compaction agent"（forked agent 或 streaming fallback），生成结构化摘要，随后用一条 `compact_boundary` system message + 一条用户可见的 summary user message 替换全部历史。

**关键设计**：
- **Prompt Cache Sharing**：默认开启（`tengu_compact_cache_prefix`），通过 `runForkedAgent` 复用主对话的 cache prefix，降低 API 成本。
- **PTL Retry（CC-1180）**：如果 compaction 请求本身触发 `prompt_too_long`，会按 API round 分组从头部丢弃最旧消息，最多重试 3 次。
- **Post-Compact 附件重建**：压缩后会丢失文件读取记录、skill 内容、plan mode 状态等，因此需要重新注入附件（recent files、invoked skills、plan file、deferred tools delta、MCP instructions 等）。

### 2.2 Auto-Compact（`autoCompactIfNeeded`）

**目的**：在每次用户发消息后、调用主模型前，检测当前 token 数是否超过阈值，若超过则自动触发压缩。

**关键设计**：
- **阈值计算**：`effectiveContextWindow - AUTOCOMPACT_BUFFER_TOKENS(13_000)`，支持环境变量覆盖（`CLAUDE_AUTOCOMPACT_PCT_OVERRIDE`、`CLAUDE_CODE_AUTO_COMPACT_WINDOW`）。
- **Circuit Breaker**：连续失败 3 次后停止尝试，防止在不可恢复的超限场景下无限浪费 API 调用。
- **Session-Memory 优先**：在回退到传统 full compact 之前，先尝试 `trySessionMemoryCompaction`。
- **Recompaction 诊断**：通过 `RecompactionInfo` 追踪同一 chain 内是否重复压缩、距上次压缩轮数等，用于遥测。

### 2.3 Micro-Compact（`microcompactMessages`）

**目的**：在不调用 summarization LLM 的情况下，通过**内容清除**旧 tool results 来快速释放 token。

**两条子路径**：

1. **Time-Based Microcompact**：当距上次 assistant 消息超过阈值（默认 60 分钟）时，认为 server-side prompt cache 已过期，直接将旧 tool results 内容替换为占位符 `[Old tool result content cleared]`。
2. **Cached Microcompact（CACHED_MICROCOMPACT）**：通过 Anthropic 的 `cache_edits` API 在服务端删除旧 tool results，不修改本地消息内容，从而保留 cache prefix。仅对主线程（`repl_main_thread` 前缀）生效，子代理不共享该全局状态。

### 2.4 Session-Memory Compact（`trySessionMemoryCompaction`）

**目的**：利用后台独立运行的 session-memory extraction agent 持续维护的笔记文件（`~/.claude/session-memory/...`）作为摘要，避免在压缩时再次调用 LLM。

**关键设计**：
- 需要两个 GrowthBook flag 同时开启：`tengu_session_memory` + `tengu_sm_compact`。
- 通过 `lastSummarizedMessageId` 知道哪些消息已被纳入 session memory，只保留其后的消息。
- 支持 resumed session（无 `lastSummarizedMessageId` 但 session memory 有内容）。
- 保留消息数受 `minTokens / minTextBlockMessages / maxTokens` 动态配置约束。

### 2.5 Partial Compact（`partialCompactConversation`）

**目的**：用户可基于某条消息做定向压缩：
- `direction='from'`：保留该消息之前的所有消息，压缩之后的消息。
- `direction='up_to'`：保留该消息之后的所有消息，压缩之前的消息。

**关键设计**：
- `up_to` 会主动过滤掉旧的 compact boundary 和 summary，防止 loader 的反向扫描误删新摘要。
- 同样支持 PTL retry 和 post-compact 附件重建。

---

## 三、具体技术实现

### 3.1 关键数据结构

#### `CompactionResult`（`compact.ts:299`）

```typescript
export interface CompactionResult {
  boundaryMarker: SystemMessage           // compact_boundary 系统消息
  summaryMessages: UserMessage[]          // 格式化后的摘要用户消息
  attachments: AttachmentMessage[]        // post-compact 重新注入的附件
  hookResults: HookResultMessage[]        // session_start hooks 产出
  messagesToKeep?: Message[]              // partial/session-memory 保留的消息
  userDisplayMessage?: string             // pre/post compact hooks 的展示文本
  preCompactTokenCount?: number
  postCompactTokenCount?: number          // 历史字段：实际为 compact API call 总 usage
  truePostCompactTokenCount?: number      // 新字段：压缩后上下文的实际 token 估算
  compactionUsage?: ReturnType<typeof getTokenUsage>
}
```

#### `AutoCompactTrackingState`（`autoCompact.ts:51`）

```typescript
export type AutoCompactTrackingState = {
  compacted: boolean
  turnCounter: number
  turnId: string
  consecutiveFailures?: number
}
```

#### `CacheSafeParams`（`src/utils/forkedAgent.ts:57`）

用于 forked agent 路径，确保 system prompt、user context、system context 与主线程一致，从而命中 prompt cache。

```typescript
export type CacheSafeParams = {
  systemPrompt: SystemPrompt
  userContext: { [k: string]: string }
  systemContext: { [k: string]: string }
  toolUseContext: ToolUseContext
  forkContextMessages: Message[]
}
```

### 3.2 关键流程

#### 3.2.1 Full Compaction 流程（`compactConversation`）

```
1. 前置校验（messages 非空）
2. 执行 Pre-Compact Hooks（用户可注入 custom instructions）
3. 构建 compact prompt（NO_TOOLS_PREAMBLE + BASE_COMPACT_PROMPT + custom instructions）
4. 调用 streamCompactSummary
   ├─ 优先 runForkedAgent（cache sharing）
   │   └─ 失败则 fallback 到 queryModelWithStreaming
   └─ 支持 MAX_COMPACT_STREAMING_RETRIES 次重试
5. 校验 summary（非空、非 API error、非 PTL）
6. 清空 readFileState / loadedNestedMemoryPaths（但**不**重置 sentSkillNames，省 ~4K tokens）
7. 并行生成 post-compact 附件
   ├─ createPostCompactFileAttachments（最近 5 个文件，预算 50K tokens）
   ├─ createAsyncAgentAttachmentsIfNeeded
   ├─ createPlanAttachmentIfNeeded
   ├─ createPlanModeAttachmentIfNeeded
   ├─ createSkillAttachmentIfNeeded（skill 预算 25K，单个 skill 上限 5K）
   ├─ deferred tools delta attachment
   ├─ agent listing delta attachment
   └─ MCP instructions delta attachment
8. 执行 SessionStart Hooks（恢复 CLAUDE.md 等上下文）
9. 创建 compact boundary message + summary user message
10. 记录遥测（tengu_compact）
11. 执行 Post-Compact Hooks
12. 返回 CompactionResult
```

#### 3.2.2 Auto-Compact 决策流程（`shouldAutoCompact`）

```
1. 递归守卫：querySource 为 'session_memory' / 'compact' / 'marble_origami' 时直接返回 false
2. 检查功能开关：DISABLE_COMPACT / DISABLE_AUTO_COMPACT / userConfig.autoCompactEnabled
3. Reactive-only 模式（若开启）直接返回 false，让 reactive compact 处理
4. Context-collapse 模式（若开启）直接返回 false，避免与 collapse 竞争
5. tokenCount = tokenCountWithEstimation(messages) - snipTokensFreed
6. 与 getAutoCompactThreshold(model) 比较，返回布尔值
```

#### 3.2.3 Micro-Compact 流程（`microcompactMessages`）

```
1. clearCompactWarningSuppression()
2. 评估 time-based trigger（距上次 assistant 消息 > gapThresholdMinutes）
   └─ 若触发：content-clear 旧 tool results，返回结果
3. 评估 cached microcompact（feature('CACHED_MICROCOMPACT') + 主线程 + 模型支持）
   ├─ 遍历消息，注册 compactable tool_use IDs 和 tool_results
   ├─ 按配置（triggerThreshold / keepRecent）决定删除哪些 tools
   ├─ 生成 cache_edits block，放入 pendingCacheEdits
   └─ 返回 { messages: 原消息不变, compactionInfo: { pendingCacheEdits } }
4. 若都不触发：返回 { messages }
```

### 3.3 Prompt 工程（`prompt.ts`）

- **NO_TOOLS_PREAMBLE**：强约束 compaction agent 只能输出文本，禁止调用任何工具，防止在 adaptive-thinking 模型上浪费 turn。
- **BASE_COMPACT_PROMPT**：要求模型输出 `<analysis>` + `<summary>` 两部分，summary 包含 9 个结构化章节（Primary Request、Key Technical Concepts、Files and Code、Errors、Problem Solving、All user messages、Pending Tasks、Current Work、Optional Next Step）。
- **formatCompactSummary**：在将摘要注入主对话前，**剥离 `<analysis>` 草稿块**，并将 `<summary>` 标签替换为可读标题，减少无信息量的 token 浪费。

### 3.4 API-Round 分组（`grouping.ts`）

`groupMessagesByApiRound` 按 `assistant.message.id` 变化作为边界，将消息切分为若干组。这是 CC-1180 修复的核心：相比旧的人类 turn 分组，API-round 分组更细粒度，允许在单轮长 agentic 会话（SDK/CCR/eval）中也能正确丢弃头部消息。

---

## 四、关键代码路径与文件引用

### 4.1 入口调用方

| 调用方文件 | 调用函数 | 场景 |
|-----------|---------|------|
| `src/query/deps.ts` | `autoCompactIfNeeded`, `microcompactMessages` | 查询循环依赖注入 |
| `src/commands/compact/compact.ts` | `trySessionMemoryCompaction`, `microcompactMessages`, `compactConversation` | `/compact` slash command |
| `src/screens/REPL.tsx` | `partialCompactConversation`, `runPostCompactCleanup` | 消息选择器 UI |
| `src/utils/swarm/inProcessRunner.ts` | `compactConversation`, `buildPostCompactMessages` | 队友代理内部压缩 |
| `src/utils/analyzeContext.ts` | `microcompactMessages` | 上下文分析前预处理 |
| `src/commands/context/context.tsx` | `microcompactMessages` | `/context` 命令 |
| `src/commands/clear/caches.ts` | `runPostCompactCleanup` | `/clear` 后清理 |

### 4.2 核心实现路径

| 功能 | 主实现文件 | 关键函数/行号 |
|------|-----------|--------------|
| Full Compact | `src/services/compact/compact.ts` | `compactConversation` (L387) |
| Partial Compact | `src/services/compact/compact.ts` | `partialCompactConversation` (L772) |
| Stream Summary | `src/services/compact/compact.ts` | `streamCompactSummary` (L1136) |
| Auto Compact 决策 | `src/services/compact/autoCompact.ts` | `shouldAutoCompact` (L160), `autoCompactIfNeeded` (L241) |
| Micro Compact | `src/services/compact/microCompact.ts` | `microcompactMessages` (L253) |
| Cached MC Path | `src/services/compact/microCompact.ts` | `cachedMicrocompactPath` (L305) |
| Time-Based MC | `src/services/compact/microCompact.ts` | `maybeTimeBasedMicrocompact` (L446) |
| Session Memory Compact | `src/services/compact/sessionMemoryCompact.ts` | `trySessionMemoryCompaction` (L514) |
| Post-Compact Cleanup | `src/services/compact/postCompactCleanup.ts` | `runPostCompactCleanup` (L31) |
| Prompt 模板 | `src/services/compact/prompt.ts` | `getCompactPrompt`, `getPartialCompactPrompt`, `formatCompactSummary` |
| API-Round 分组 | `src/services/compact/grouping.ts` | `groupMessagesByApiRound` |

### 4.3 关键常量

```typescript
// autoCompact.ts
const MAX_OUTPUT_TOKENS_FOR_SUMMARY = 20_000
const AUTOCOMPACT_BUFFER_TOKENS = 13_000
const WARNING_THRESHOLD_BUFFER_TOKENS = 20_000
const MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES = 3

// compact.ts
const POST_COMPACT_MAX_FILES_TO_RESTORE = 5
const POST_COMPACT_TOKEN_BUDGET = 50_000
const POST_COMPACT_MAX_TOKENS_PER_FILE = 5_000
const POST_COMPACT_MAX_TOKENS_PER_SKILL = 5_000
const POST_COMPACT_SKILLS_TOKEN_BUDGET = 25_000
const MAX_PTL_RETRIES = 3
const MAX_COMPACT_STREAMING_RETRIES = 2

// sessionMemoryCompact.ts
const DEFAULT_SM_COMPACT_CONFIG = {
  minTokens: 10_000,
  minTextBlockMessages: 5,
  maxTokens: 40_000,
}
```

---

## 五、依赖与外部交互

### 5.1 上游依赖（被 compact 调用）

| 模块 | 用途 |
|------|------|
| `src/services/api/claude.ts` | `queryModelWithStreaming`, `runForkedAgent`, `getMaxOutputTokensForModel` |
| `src/utils/forkedAgent.ts` | `CacheSafeParams` 类型定义 |
| `src/utils/hooks.ts` | `executePreCompactHooks`, `executePostCompactHooks` |
| `src/utils/messages.ts` | `createCompactBoundaryMessage`, `createUserMessage`, `getMessagesAfterCompactBoundary`, `isCompactBoundaryMessage` 等 |
| `src/utils/sessionStart.ts` | `processSessionStartHooks` |
| `src/utils/sessionStorage.ts` | `getTranscriptPath`, `reAppendSessionMetadata`, `clearSessionMessagesCache` |
| `src/services/SessionMemory/sessionMemoryUtils.ts` | `getLastSummarizedMessageId`, `getSessionMemoryContent`, `waitForSessionMemoryExtraction` |
| `src/services/SessionMemory/prompts.ts` | `truncateSessionMemoryForCompact`, `isSessionMemoryEmpty` |
| `src/services/analytics/index.ts` | `logEvent`（大量遥测事件） |
| `src/services/analytics/growthbook.ts` | `getFeatureValue_CACHED_MAY_BE_STALE`, `getDynamicConfig_BLOCKS_ON_INIT` |
| `src/bootstrap/state.js` | `markPostCompaction`, `getInvokedSkillsForAgent`, `getSdkBetas` |
| `bun:bundle` 的 `feature()` | 条件编译/功能开关（ANT-ONLY 代码消除） |

### 5.2 下游调用方（调用 compact）

- **查询循环**：`src/query.ts` 通过 `src/query/deps.ts` 注入 `autocompact` 和 `microcompact`。
- **命令层**：`src/commands/compact/compact.ts` 处理 `/compact`。
- **UI 层**：`src/screens/REPL.tsx` 处理消息选择器的 partial compact。
- **子代理/队友**：`src/utils/swarm/inProcessRunner.ts` 在 teammate 上下文超限时压缩。
- **分析工具**：`src/utils/analyzeContext.ts` 在分析上下文前先微压缩。

### 5.3 配置与功能开关

| 开关/环境变量 | 作用 |
|--------------|------|
| `DISABLE_COMPACT` | 完全禁用压缩 |
| `DISABLE_AUTO_COMPACT` | 仅禁用自动压缩，保留手动 |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | 覆盖自动压缩的上下文窗口上限 |
| `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` | 按百分比覆盖自动压缩阈值 |
| `CLAUDE_CODE_BLOCKING_LIMIT_OVERRIDE` | 覆盖阻塞上限 |
| `ENABLE_CLAUDE_CODE_SM_COMPACT` / `DISABLE_CLAUDE_CODE_SM_COMPACT` | 强制开启/关闭 session-memory compact |
| `USE_API_CLEAR_TOOL_RESULTS` / `USE_API_CLEAR_TOOL_USES` | 开启 API 原生 context management 策略（`apiMicrocompact.ts`） |
| `API_MAX_INPUT_TOKENS` / `API_TARGET_INPUT_TOKENS` | API microcompact 的触发/保留阈值 |
| GrowthBook flags | `tengu_compact_cache_prefix`, `tengu_compact_streaming_retry`, `tengu_session_memory`, `tengu_sm_compact`, `tengu_sm_compact_config`, `tengu_slate_heron`, `tengu_cobalt_raccoon` 等 |

---

## 六、风险、边界与改进建议

### 6.1 已知风险与边界

#### 6.1.1 PTL Retry 的丢失性

`truncateHeadForPTLRetry`（`compact.ts:243`）在 compaction 请求本身触发 `prompt_too_long` 时，会**按 API round 丢弃最旧的消息组**。这是 last-resort 逃生舱，但会**永久丢失被丢弃部分的历史**，且摘要质量可能下降。注释明确说明 reactive compact 有更优雅的尾部剥离逻辑，但 proactive/manual 路径尚未统一。

#### 6.1.2 Circuit Breaker 后的静默失败

`MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES = 3` 触发后，该会话后续所有轮次都会**静默跳过自动压缩**。如果用户对话继续增长，最终可能触发 API 级别的 `prompt_too_long` 错误，体验较差。当前没有向用户显式通知 circuit breaker 已触发。

#### 6.1.3 Session-Memory Compact 的阈值回退

`trySessionMemoryCompaction` 在 `postCompactTokenCount >= autoCompactThreshold` 时会回退到 `null`，导致**已经避免了 LLM 调用的机会被浪费**，随后可能再次触发传统 full compact。该阈值检查在 resumed session 或保留消息较多时容易命中。

#### 6.1.4 Cached Microcompact 的模块级状态污染

`cachedMCState` 和 `pendingCacheEdits` 是 `microCompact.ts` 的**模块级变量**。虽然通过 `isMainThreadSource` 限制只在主线程注册 tools，但任何主线程路径的 bug（如错误地调用了 `resetMicrocompactState`）都会影响全局行为。time-based microcompact 触发后也会主动 `resetMicrocompactState()` 来避免 stale state。

#### 6.1.5 Partial Compact 的 `messagesToKeep` 与 Loader 交互复杂

`annotateBoundaryWithPreservedSegment` 在 boundary message 上写入 `preservedSegment`（headUuid / anchorUuid / tailUuid），用于磁盘加载时的 relink。这个逻辑涉及 REPL 的 dedup-skip 和 tail→head walk，是**高耦合的隐式协议**，修改时容易破坏 resume 行为。

#### 6.1.6 Post-Compact 附件的 Token 估算不精确

`roughTokenCountEstimation` 使用 ~4 chars/token 的粗略估算来决定是否保留 skill 附件或文件附件。在边界情况下可能低估，导致注入后实际上下文仍然接近阈值。

### 6.2 改进建议

#### 6.2.1 统一 PTL Retry 逻辑

建议将 `reactiveCompact.ts` 的尾部剥离逻辑提取为共享模块，替换 `truncateHeadForPTLRetry` 的粗暴头部丢弃，使 proactive/manual compact 也能优雅地处理 compaction PTL。

#### 6.2.2 增加 Circuit Breaker 的用户可见通知

当 `MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES` 触发时，应向用户发送一次通知（如 `addNotification`），提示 "Auto-compact has been disabled for this session due to repeated failures"，避免用户困惑于后续突然出现的 API 错误。

#### 6.2.3 优化 Session-Memory Compact 的保留策略

当前 `calculateMessagesToKeepIndex` 使用 `estimateMessageTokens`（非常粗略）来决定保留范围。可考虑：
- 引入更精确的 token 计数（如复用 `tokenCountWithEstimation`）。
- 在 `postCompactTokenCount >= autoCompactThreshold` 时，不是直接回退到 null，而是尝试进一步缩减 `messagesToKeep`（牺牲最近消息保留量），优先使用零 LLM 成本的 SM compact。

#### 6.2.4 将 Cached MC 状态封装为显式 Context

将 `cachedMCState` 从模块级变量改为由调用方（如 query loop）显式传入和管理的对象，减少隐式全局状态，也便于测试注入。

#### 6.2.5 增加 Partial Compact 的集成测试覆盖

`preservedSegment` 和 loader 的交互是 resume 正确性的关键路径，但当前代码库中未找到针对 compact 模块的单元测试或集成测试文件。建议补充：
- `groupMessagesByApiRound` 的边界测试（streaming chunks、orphan tool_use）。
- `adjustIndexToPreserveAPIInvariants` 的 tool pair / thinking block 测试。
- `createPostCompactFileAttachments` 的预算截断测试。

#### 6.2.6 遥测事件标准化

当前 compact 相关遥测事件分散在多个文件中（`tengu_compact`, `tengu_partial_compact`, `tengu_compact_failed`, `tengu_compact_ptl_retry`, `tengu_compact_cache_sharing_success/fallback`, `tengu_cached_microcompact`, `tengu_time_based_microcompact`, `tengu_sm_compact_*`）。建议维护一份事件字典文档，确保每个事件的字段含义和采样策略清晰。

---

## 七、附录：未找到测试文件

在本次研究中，未在 `src/` 目录下发现任何以 `*.test.*` 或 `*.spec.*` 命名、且与 compact 模块相关的测试文件。该模块的验证似乎主要依赖：
- 类型检查（TypeScript）
- 运行时遥测与 feature flag 控制
- 生产环境的灰度观察

---

*文档结束*
