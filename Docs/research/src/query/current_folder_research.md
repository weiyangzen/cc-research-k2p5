# src/query 目录研究文档

> 研究范围：`src/query/` 目录下的 4 个源文件及其在核心查询循环中的调用上下文。  
> 研究时间：2026-04-01  
> 执行器：kimi (k2p5)

---

## 一、场景与职责

`src/query/` 是 Claude Code 核心 **query-loop（查询循环）** 的辅助模块集合。主查询逻辑位于 `src/query.ts`（约 1729 行），而 `src/query/` 目录负责将 query-loop 中高度耦合、但又需要独立测试/注入/配置的部分抽离出来，形成 4 个高内聚、低耦合的子模块：

| 文件 | 职责定位 |
|------|----------|
| `config.ts` | 在 `query()` 入口处一次性快照（snapshot）所有**不可变**的运行时配置（sessionId、feature gates、env 开关）。避免这些值在长达数秒甚至数分钟的流式迭代中被外部状态变化污染。 |
| `deps.ts` | 定义 `query()` 的 **I/O 依赖接口** `QueryDeps`，并提供生产实现 `productionDeps()`。核心目的是让测试用例可以直接注入 mock，而无需对每个被 mock 的模块做 `spyOn`。 |
| `stopHooks.ts` | 在模型返回 assistant 消息且本 turn 不需要继续 tool-use 时，执行 **Stop hooks / TaskCompleted hooks / TeammateIdle hooks**。负责 hook 的编排、错误收集、continuation 拦截、以及各类后台任务（prompt suggestion、memory extraction、auto-dream、job classification）的触发。 |
| `tokenBudget.ts` | 实现 **+500k token budget（用户通过输入如 "+500k" 触发的自动延续）** 的决策逻辑。跟踪每轮消耗的 token，判断是否应继续自动发送 nudge message 让模型保持工作。 |

整个目录的设计哲学是：**把 `query.ts` 这个巨型生成器函数中“可以纯化”的部分拆出来**，使其更接近 `(state, event, config) -> (state, output)` 的 reducer 形态，为未来的 `step()` 提取做准备。

---

## 二、功能点目的

### 2.1 config.ts —— 运行时配置快照

**解决的问题**：`query()` 是一个异步生成器，一次调用可能持续多轮（while true 循环）。如果循环过程中环境变量或 Statsig gate 发生变化，会导致行为不一致或难以复现的 bug。

**策略**：
- 在 `queryLoop` 入口处调用 `buildQueryConfig()`，将所有需要“冻结”的值封装进 `QueryConfig`。
- 明确排除 `feature()` gates（`bun:bundle` 的 tree-shaking 边界），这些必须留在被 guard 的代码块内，以便死代码消除。

**包含的 gates**：
- `streamingToolExecution`（Statsig: `tengu_streaming_tool_execution2`）
- `emitToolUseSummaries`（env: `CLAUDE_CODE_EMIT_TOOL_USE_SUMMARIES`）
- `isAnt`（env: `USER_TYPE === 'ant'`）
- `fastModeEnabled`（env: `CLAUDE_CODE_DISABLE_FAST_MODE` 的取反）

### 2.2 deps.ts —— 依赖注入边界

**解决的问题**：`query.ts` 直接硬依赖 `queryModelWithStreaming`、`autoCompactIfNeeded` 等模块，导致单元测试需要大量 `spyOn` 和模块级 mock，测试脆弱且启动慢。

**策略**：
- 定义 `QueryDeps` 接口，使用 `typeof fn` 自动同步真实函数签名。
- `query()` 通过 `params.deps ?? productionDeps()` 获取依赖。
- 目前仅提取了 4 个最常见的 mock 点（callModel、microcompact、autocompact、uuid），注释明确说明“这是有意保持窄范围的，后续 PR 可扩展”。

### 2.3 stopHooks.ts —— Turn 结束后的 Hook 编排与后台任务

**解决的问题**：当一轮模型输出结束（没有 tool_use 或 tool 已全部执行完毕）时，需要执行用户/系统定义的 stop hooks 来做验证、格式化、拦截；同时还需要触发一系列后台任务（prompt suggestion、memory extraction、auto-dream 等）。

**核心功能**：
1. **参数快照保存**：对 `repl_main_thread` 和 `sdk` 来源的查询，调用 `saveCacheSafeParams()` 保存当前上下文，供 `/btw` 命令和 side_question SDK 控制请求读取。
2. **Job Classification**（`TEMPLATES` feature）：当运行在 `CLAUDE_JOB_DIR` 环境下时，对主线程的完整 turn history 进行分类并写入 `state.json`。
3. **后台任务触发**（非 bare mode）：
   - Prompt Suggestion（`executePromptSuggestion`）
   - Memory Extraction（`executeExtractMemories`，需 `EXTRACT_MEMORIES` gate + extract mode active）
   - Auto Dream（`executeAutoDream`）
4. **Chicago MCP 清理**：自动 unhide + 释放 CU lock（仅主线程）。
5. **Stop Hooks 执行**：
   - 调用 `executeStopHooks()` 生成器，消费所有 progress/attachment 消息并 yield 出去。
   - 收集 `blockingError`，将其转换为 meta user message 注入对话。
   - 支持 `preventContinuation`：如果 hook 要求停止，返回 `{ preventContinuation: true }`。
   - 如果 hook 实际运行了（`hookCount > 0`），生成 `createStopHookSummaryMessage` 汇总消息。
6. **Teammate Hooks**：如果是 teammate 模式，依次执行 `TaskCompleted` hooks（针对该 teammate 负责的 in-progress tasks）和 `TeammateIdle` hooks。

### 2.4 tokenBudget.ts —— Token Budget 自动延续

**解决的问题**：用户可以通过在 prompt 中输入类似 "+500k" 或 "use 2M tokens" 的指令，让 Claude Code 在当前 turn 内自动继续工作，直到达到指定 token 预算。

**核心机制**：
- `createBudgetTracker()`：初始化追踪器，记录 `continuationCount`、`lastDeltaTokens`、`lastGlobalTurnTokens`、`startedAt`。
- `checkTokenBudget()`：每轮模型输出结束后调用，决策是 `continue` 还是 `stop`。
- **阈值**：
  - `COMPLETION_THRESHOLD = 0.9`：已用 token 必须小于预算的 90% 才会继续。
  - `DIMINISHING_THRESHOLD = 500`：如果连续 3 次以上的延续，每次新增 token 都小于 500，则判定为收益递减（diminishing returns），强制停止。
- **Nudge Message**：当决定 continue 时，生成 `Stopped at X% of token target (...). Keep working — do not summarize.` 的 meta message，注入下一轮对话。

---

## 三、具体技术实现

### 3.1 config.ts 实现细节

```typescript
// src/query/config.ts
export type QueryConfig = {
  sessionId: SessionId
  gates: {
    streamingToolExecution: boolean
    emitToolUseSummaries: boolean
    isAnt: boolean
    fastModeEnabled: boolean
  }
}

export function buildQueryConfig(): QueryConfig {
  return {
    sessionId: getSessionId(),
    gates: {
      streamingToolExecution: checkStatsigFeatureGate_CACHED_MAY_BE_STALE('tengu_streaming_tool_execution2'),
      emitToolUseSummaries: isEnvTruthy(process.env.CLAUDE_CODE_EMIT_TOOL_USE_SUMMARIES),
      isAnt: process.env.USER_TYPE === 'ant',
      fastModeEnabled: !isEnvTruthy(process.env.CLAUDE_CODE_DISABLE_FAST_MODE),
    },
  }
}
```

**关键设计**：
- `fastModeEnabled` 的注释特别说明这是从 `fastMode.ts` 内联过来的，目的是避免把 `fastMode.ts` 沉重的模块图（axios, settings, auth, model, oauth, config）拉入原本不加载它的测试分片。
- `CACHED_MAY_BE_STALE` 后缀是团队约定：承认 Statsig 缓存可能过期，因此“每 query 快照一次”是符合现有契约的。

### 3.2 deps.ts 实现细节

```typescript
// src/query/deps.ts
export type QueryDeps = {
  callModel: typeof queryModelWithStreaming
  microcompact: typeof microcompactMessages
  autocompact: typeof autoCompactIfNeeded
  uuid: () => string
}

export function productionDeps(): QueryDeps {
  return {
    callModel: queryModelWithStreaming,
    microcompact: microcompactMessages,
    autocompact: autoCompactIfNeeded,
    uuid: randomUUID,
  }
}
```

**关键设计**：
- 使用 `typeof` 保持签名同步，避免重复定义类型。
- 注释说明：导入此文件做类型的测试已经导入了 `query.ts`（而 `query.ts` 导入了所有东西），因此没有额外的模块图成本。

### 3.3 stopHooks.ts 实现细节

`handleStopHooks` 是一个异步生成器，签名如下：

```typescript
export async function* handleStopHooks(
  messagesForQuery: Message[],
  assistantMessages: AssistantMessage[],
  systemPrompt: SystemPrompt,
  userContext: { [k: string]: string },
  systemContext: { [k: string]: string },
  toolUseContext: ToolUseContext,
  querySource: QuerySource,
  stopHookActive?: boolean,
): AsyncGenerator<StreamEvent | RequestStartEvent | Message | TombstoneMessage | ToolUseSummaryMessage, StopHookResult>
```

**执行流程**：

1. **构造 `REPLHookContext`**：合并 messages、systemPrompt、contexts、toolUseContext、querySource。
2. **CacheSafeParams 保存**：仅对 `repl_main_thread` 和 `sdk` 来源保存，子代理（subagent）不允许覆盖。
3. **Job Classification**（60s 超时）：
   ```typescript
   await Promise.race([
     p,
     new Promise<void>(r => setTimeout(r, 60_000).unref()),
   ])
   ```
4. **后台任务**（bare mode 跳过）：
   - Prompt Suggestion：fire-and-forget (`void executePromptSuggestion(...)`)
   - Memory Extraction：fire-and-forget，受 `EXTRACT_MEMORIES` feature gate 保护
   - Auto Dream：fire-and-forget，仅非 subagent
5. **Chicago MCP 清理**：try/catch 静默失败。
6. **Stop Hooks 消费循环**：
   - 通过 `executeStopHooks()` 获取异步迭代结果。
   - 对 `progress` 消息：提取 `toolUseID`、统计 `hookCount`、收集 `hookInfos`（command, promptText, durationMs）。
   - 对 `attachment` 消息：根据 `hookEvent`（Stop / SubagentStop）和 `type`（`hook_non_blocking_error`、`hook_error_during_execution`、`hook_success`）收集错误和输出标志。
   - 对 `blockingError`：生成 meta `user` message 并 yield，同时加入 `blockingErrors` 数组。
   - 对 `preventContinuation`：yield `hook_stopped_continuation` attachment，最终返回 `preventContinuation: true`。
   - 中断检查：如果 `abortController.signal.aborted`，yield `user_interruption` 并提前返回。
7. **Summary 生成**：如果 `hookCount > 0`，调用 `createStopHookSummaryMessage(...)` 生成汇总 system message。
8. **Teammate Hooks**（仅 `isTeammate()`）：
   - 先执行 `executeTaskCompletedHooks`（遍历该 teammate 的 in-progress tasks）
   - 再执行 `executeTeammateIdleHooks`
   - 两者都支持 `preventContinuation` 和 `blockingError` 的收集逻辑。
9. **异常处理**：整个 try 块被 catch，出错时记录 `tengu_stop_hook_error` 事件，yield 一个 warning system message，返回空错误列表并允许继续。

### 3.4 tokenBudget.ts 实现细节

```typescript
const COMPLETION_THRESHOLD = 0.9
const DIMINISHING_THRESHOLD = 500

export type BudgetTracker = {
  continuationCount: number
  lastDeltaTokens: number
  lastGlobalTurnTokens: number
  startedAt: number
}

export function checkTokenBudget(
  tracker: BudgetTracker,
  agentId: string | undefined,
  budget: number | null,
  globalTurnTokens: number,
): TokenBudgetDecision {
  // 1. 子代理或没有预算 -> 直接 stop
  if (agentId || budget === null || budget <= 0) {
    return { action: 'stop', completionEvent: null }
  }

  const turnTokens = globalTurnTokens
  const pct = Math.round((turnTokens / budget) * 100)
  const deltaSinceLastCheck = globalTurnTokens - tracker.lastGlobalTurnTokens

  // 2. 收益递减检测：连续3次以上，且最近两次增量都 < 500
  const isDiminishing =
    tracker.continuationCount >= 3 &&
    deltaSinceLastCheck < DIMINISHING_THRESHOLD &&
    tracker.lastDeltaTokens < DIMINISHING_THRESHOLD

  // 3. 未达 90% 阈值且非递减 -> continue
  if (!isDiminishing && turnTokens < budget * COMPLETION_THRESHOLD) {
    tracker.continuationCount++
    tracker.lastDeltaTokens = deltaSinceLastCheck
    tracker.lastGlobalTurnTokens = globalTurnTokens
    return {
      action: 'continue',
      nudgeMessage: getBudgetContinuationMessage(pct, turnTokens, budget),
      continuationCount: tracker.continuationCount,
      pct,
      turnTokens,
      budget,
    }
  }

  // 4. 已达阈值或递减 -> stop，并带上 completionEvent 用于埋点
  if (isDiminishing || tracker.continuationCount > 0) {
    return {
      action: 'stop',
      completionEvent: {
        continuationCount: tracker.continuationCount,
        pct,
        turnTokens,
        budget,
        diminishingReturns: isDiminishing,
        durationMs: Date.now() - tracker.startedAt,
      },
    }
  }

  // 5. 从未 continue 过 -> 静默 stop
  return { action: 'stop', completionEvent: null }
}
```

**关键设计**：
- `agentId` 检查确保子代理不会触发 budget continuation（子代理的 token 消耗应计入父代理）。
- `completionEvent` 仅在至少发生过一次 continuation 时才非 null，用于区分“用户没设 budget”和“budget 用完了”。

---

## 四、关键代码路径与文件引用

### 4.1 调用关系图

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           调用方 (Callers)                               │
├─────────────────────────────────────────────────────────────────────────┤
│ src/screens/REPL.tsx          ──import { query } from '../query.js'     │
│ src/tasks/LocalMainSessionTask.ts ──import { query } from '../query.js' │
│ src/utils/forkedAgent.ts      ──import { query } from '../query.js'     │
│ src/QueryEngine.ts            ──import { query } from './query.js'      │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                        src/query.ts (核心查询循环)                        │
│  query() -> queryLoop()                                                │
│  ├── buildQueryConfig()        [src/query/config.ts]                   │
│  ├── productionDeps() / params.deps   [src/query/deps.ts]              │
│  ├── createBudgetTracker()     [src/query/tokenBudget.ts]              │
│  ├── handleStopHooks()         [src/query/stopHooks.ts]                │
│  └── checkTokenBudget()        [src/query/tokenBudget.ts]              │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 query.ts 中各模块的集成点

| 模块 | 集成位置（行号） | 上下文 |
|------|-----------------|--------|
| `config.ts` | L101-102, L295 | `import { buildQueryConfig } from './query/config.js'`；在 `queryLoop` 开头调用 `const config = buildQueryConfig()` |
| `deps.ts` | L103, L263 | `import { productionDeps, type QueryDeps } from './query/deps.js'`；`const deps = params.deps ?? productionDeps()` |
| `tokenBudget.ts` | L111, L280, L1308-1354 | `import { createBudgetTracker, checkTokenBudget } from './query/tokenBudget.js'`；在 loop 开头创建 tracker；在 turn 结束时调用 `checkTokenBudget()` 决策是否 continue |
| `stopHooks.ts` | L101, L1267-1276 | `import { handleStopHooks } from './query/stopHooks.js'`；在 `needsFollowUp === false` 且非 API error 时 yield* `handleStopHooks(...)` |

### 4.3 stopHooks.ts 的下游依赖

```
handleStopHooks
├── saveCacheSafeParams / createCacheSafeParams  [src/utils/forkedAgent.ts]
├── jobClassifierModule.classifyAndWriteState    [src/jobs/classifier.js] (require-gated)
├── executePromptSuggestion                      [src/services/PromptSuggestion/promptSuggestion.ts]
├── extractMemoriesModule.executeExtractMemories [src/services/extractMemories/extractMemories.ts] (require-gated)
├── executeAutoDream                             [src/services/autoDream/autoDream.ts]
├── cleanupComputerUseAfterTurn                  [src/utils/computerUse/cleanup.ts] (dynamic import)
├── executeStopHooks                             [src/utils/hooks.ts]
├── executeTaskCompletedHooks                    [src/utils/hooks.ts]
├── executeTeammateIdleHooks                     [src/utils/hooks.ts]
├── getStopHookMessage / getTaskCompletedHookMessage / getTeammateIdleHookMessage [src/utils/hooks.ts]
├── createStopHookSummaryMessage                 [src/utils/messages.ts]
├── createUserMessage / createUserInterruptionMessage / createSystemMessage [src/utils/messages.ts]
├── createAttachmentMessage                      [src/utils/attachments.ts]
├── getShortcutDisplay                           [src/keybindings/shortcutFormat.ts]
├── getAgentName / getTeamName / isTeammate      [src/utils/teammate.ts]
├── getTaskListId / listTasks                    [src/utils/tasks.ts]
└── logEvent                                     [src/services/analytics/index.ts]
```

### 4.4 tokenBudget.ts 的下游依赖

```
checkTokenBudget
└── getBudgetContinuationMessage  [src/utils/tokenBudget.ts]
    └── 使用 Intl.NumberFormat('en-US') 格式化数字
```

### 4.5 deps.ts 的下游依赖

```
productionDeps
├── queryModelWithStreaming  [src/services/api/claude.ts]
├── microcompactMessages     [src/services/compact/microCompact.ts]
├── autoCompactIfNeeded      [src/services/compact/autoCompact.ts]
└── randomUUID               [node:crypto]
```

---

## 五、依赖与外部交互

### 5.1 环境变量依赖

| 变量 | 使用位置 | 说明 |
|------|----------|------|
| `CLAUDE_CODE_EMIT_TOOL_USE_SUMMARIES` | `config.ts` | 控制是否生成 tool use summary |
| `USER_TYPE` | `config.ts` | `isAnt` 判断 |
| `CLAUDE_CODE_DISABLE_FAST_MODE` | `config.ts` | fast mode 开关 |
| `CLAUDE_CODE_ENABLE_PROMPT_SUGGESTION` | `stopHooks.ts` | prompt suggestion 开关 |
| `CLAUDE_JOB_DIR` | `stopHooks.ts` | job classification 触发条件 |

### 5.2 Feature Gates (bun:bundle)

`src/query/` 目录内的代码大量依赖 `feature('...')` 进行编译期死代码消除：

- `config.ts` 本身不直接使用 `feature()`，但其消费的 `checkStatsigFeatureGate_CACHED_MAY_BE_STALE` 来自 growthbook。
- `stopHooks.ts` 使用了：
  - `feature('EXTRACT_MEMORIES')`
  - `feature('TEMPLATES')`
  - `feature('CHICAGO_MCP')`
- `tokenBudget.ts` 本身不使用 `feature()`，但 `query.ts` 中它的调用被 `feature('TOKEN_BUDGET')` 包裹。

### 5.3 状态管理交互

- `tokenBudget.ts` 依赖 `src/bootstrap/state.ts` 中的全局状态函数：
  - `getCurrentTurnTokenBudget()`
  - `getTurnOutputTokens()`
  - `incrementBudgetContinuationCount()`
- `config.ts` 依赖 `src/bootstrap/state.ts` 的 `getSessionId()`。

### 5.4 测试可注入性

- `deps.ts` 的 `QueryDeps` 是测试注入的核心边界。
- `config.ts` 的 `QueryConfig` 目前没有被参数化注入（`query.ts` 直接调用 `buildQueryConfig()`），但类型设计已经预留了未来改为参数传入的可能性。

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### R1: stopHooks.ts 的 fire-and-forget 后台任务可能丢失错误
`executePromptSuggestion`、`executeExtractMemories`、`executeAutoDream` 均以 `void fn(...)` 方式启动，错误仅在各自模块内部捕获。如果这些后台任务在进程退出前未完成（尤其是 `-p` 脚本模式），可能导致未处理的 rejection 或数据丢失。

> 代码中已有部分缓解：`print.ts` 会在 graceful shutdown 前 drain `pendingExtraction`。

#### R2: Job Classification 的 60s 超时可能阻塞 turn 返回
虽然使用了 `Promise.race` + `setTimeout(...).unref()`，但 `unref()` 在某些测试环境或特殊 runtime 中的行为可能不一致，导致意外阻塞。

#### R3: tokenBudget 的递减检测阈值固定为 500
`DIMINISHING_THRESHOLD = 500` 是硬编码的 magic number，没有根据模型或预算大小动态调整。对于 2M 的预算，500 token 的增量可能过于敏感；对于 10k 的预算，500 又可能过于宽松。

#### R4: query.ts 对 `src/query/transitions.js` 的导入无法解析源文件
`src/query.ts` 第 104 行导入 `type { Terminal, Continue } from './query/transitions.js'`，但仓库中不存在 `src/query/transitions.ts` 或 `.js`。这可能是：
- 编译时由构建系统生成的文件；
- 或是一个遗留/错误的导入路径，实际类型在 `src/query.ts` 内部推断。

**建议**：确认该文件是否由构建流程生成；如果不是，应将类型定义内联或移动到可追踪的源文件中。

### 6.2 边界情况

| 边界 | 行为 |
|------|------|
| Subagent 调用 | `agentId` 存在时，`tokenBudget.ts` 直接返回 stop；`stopHooks.ts` 跳过 teammate 无关的清理和后台任务。 |
| Bare mode (`--bare`) | `stopHooks.ts` 跳过所有后台任务（prompt suggestion、memory extraction、auto-dream）。 |
| API Error 后的 stop hooks | `query.ts` 在 L1262 明确跳过：如果最后一条消息是 API error，不执行 stop hooks，避免“error → hook blocking → retry → error”的死循环。 |
| Abort 信号 | `stopHooks.ts` 在消费循环中多次检查 `abortController.signal.aborted`，一旦中断立即 yield interruption 并返回。 |
| Max output tokens recovery | 与 token budget 是独立系统。`query.ts` 在 L1188-1256 处理 `max_output_tokens` 的 withheld 错误和 escalating retry。 |

### 6.3 改进建议

#### S1: 将 `buildQueryConfig()` 也参数化注入
目前 `query.ts` 直接调用 `buildQueryConfig()`，测试无法在不修改全局状态的情况下控制 config。建议：

```typescript
export type QueryParams = {
  // ... existing fields
  config?: QueryConfig
}
// 在 queryLoop 中：
const config = params.config ?? buildQueryConfig()
```

这与 `deps` 注入模式保持一致。

#### S2: 扩展 `QueryDeps` 以覆盖更多高频 mock 点
注释已说明这是有意保持窄范围的。建议后续按优先级逐步加入：
- `runTools`
- `handleStopHooks`
- `logEvent`
- `buildQueryConfig`（见 S1）

#### S3: 为 `tokenBudget.ts` 增加模型感知的递减阈值
可将 `DIMINISHING_THRESHOLD` 改为基于预算百分比的动态值，例如：

```typescript
const DIMINISHING_THRESHOLD = Math.max(500, budget * 0.001)
```

#### S4: 统一 stopHooks.ts 中后台任务的 lifecycle 管理
当前 fire-and-forget 模式分散在多个模块中。建议引入一个 `PendingBackgroundTasks` 集合，由 `query.ts` 在 turn 结束或进程退出前统一 await/drain，避免数据丢失。

#### S5: 补充单元测试
仓库中目前没有找到针对 `src/query/` 目录的独立单元测试文件。建议为以下函数补充测试：
- `checkTokenBudget` 的各种阈值边界（90%、递减、子代理、null budget）
- `buildQueryConfig` 在不同环境变量组合下的返回值
- `handleStopHooks` 的 generator 行为（blocking error、prevent continuation、abort 信号）

---

## 附录：文件清单

| 文件路径 | 行数 | 说明 |
|----------|------|------|
| `src/query/config.ts` | 46 | 运行时配置快照 |
| `src/query/deps.ts` | 40 | 依赖注入接口与生产实现 |
| `src/query/stopHooks.ts` | 473 | Stop hooks 编排与后台任务 |
| `src/query/tokenBudget.ts` | 93 | Token budget 决策逻辑 |
| `src/query.ts` | ~1729 | 核心查询循环（调用方） |
| `src/QueryEngine.ts` | ~1000+ | SDK/Headless 查询引擎（调用方） |
| `src/bootstrap/state.ts` | ~758 | 全局状态（sessionId、token budget 状态） |
| `src/utils/tokenBudget.ts` | 73 | Budget continuation message 生成与解析 |
