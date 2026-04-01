# query.ts 研究文档

## 场景与职责

`query.ts` 是 Claude Code 的核心查询处理模块，实现了与 Claude API 的完整交互循环。该模块负责管理对话状态、处理工具调用、执行上下文压缩、处理错误恢复等复杂逻辑，是整个应用最关键的组件之一。

**核心职责：**
- 管理与 Claude API 的流式对话循环
- 处理工具调用（Tool Use）和工具结果（Tool Result）
- 实现上下文压缩（Auto-compact、Micro-compact、Snip、Context Collapse）
- 处理各种错误恢复（Prompt Too Long、Max Output Tokens、Model Fallback）
- 管理 Token 预算和回合限制
- 执行 Stop Hooks 和 Post-sampling Hooks

## 功能点目的

### 1. 查询循环架构

```
query() → queryLoop() → while(true) 循环
    ├── 上下文压缩阶段
    │   ├── Snip Compact（历史裁剪）
    │   ├── Micro-compact（微压缩）
    │   ├── Context Collapse（上下文折叠）
    │   └── Auto-compact（自动压缩）
    ├── API 调用阶段
    │   └── 流式响应处理
    ├── 工具执行阶段
    │   ├── 流式工具执行
    │   └── 批量工具执行
    ├── Stop Hooks 处理
    └── 递归继续或终止
```

### 2. 上下文压缩策略

| 压缩类型 | 触发条件 | 作用 | 优先级 |
|---------|---------|------|-------|
| Snip | 启用 HISTORY_SNIP | 裁剪旧消息 | 1（最先） |
| Micro-compact | 始终运行 | 压缩工具结果 | 2 |
| Context Collapse | 启用 CONTEXT_COLLAPSE | 折叠历史为摘要 | 3 |
| Auto-compact | Token 超阈值 | 完整上下文摘要 | 4（最后） |

### 3. 错误恢复机制

| 错误类型 | 恢复策略 | 限制 |
|---------|---------|------|
| Prompt Too Long (413) | Context Collapse → Reactive Compact | 最多一次尝试 |
| Max Output Tokens | 1) 升级到 64k tokens<br>2) 多轮恢复消息 | 最多 3 次恢复 |
| Model Fallback | 切换到 fallback 模型重试 | 一次 |
| Media Size Error | Reactive Compact 带图片剥离 | 一次 |

### 4. Token 预算管理

- 支持按回合设置 Token 预算
- 自动继续机制：当使用率达到 90% 且进展良好时自动继续
- 收益递减检测：连续低产出时停止

## 具体技术实现

### 核心类型定义

```typescript
export type QueryParams = {
  messages: Message[]
  systemPrompt: SystemPrompt
  userContext: { [k: string]: string }
  systemContext: { [k: string]: string }
  canUseTool: CanUseToolFn
  toolUseContext: ToolUseContext
  fallbackModel?: string
  querySource: QuerySource
  maxOutputTokensOverride?: number
  maxTurns?: number
  skipCacheWrite?: boolean
  taskBudget?: { total: number }
  deps?: QueryDeps
}

type State = {
  messages: Message[]
  toolUseContext: ToolUseContext
  autoCompactTracking: AutoCompactTrackingState | undefined
  maxOutputTokensRecoveryCount: number
  hasAttemptedReactiveCompact: boolean
  maxOutputTokensOverride: number | undefined
  pendingToolUseSummary: Promise<ToolUseSummaryMessage | null> | undefined
  stopHookActive: boolean | undefined
  turnCount: number
  transition: Continue | undefined
}
```

### 关键流程详解

#### 1. 查询入口 (`query`)
```typescript
export async function* query(params: QueryParams): AsyncGenerator<...> {
  const consumedCommandUuids: string[] = []
  const terminal = yield* queryLoop(params, consumedCommandUuids)
  // 通知所有已消费命令完成
  for (const uuid of consumedCommandUuids) {
    notifyCommandLifecycle(uuid, 'completed')
  }
  return terminal
}
```

#### 2. 查询循环 (`queryLoop`)
循环结构：
- 使用 `while (true)` 实现无限递归
- 每次迭代代表一个"回合"（turn）
- 通过 `continue` 和状态更新实现递归

状态管理：
```typescript
let state: State = {
  messages: params.messages,
  toolUseContext: params.toolUseContext,
  // ... 其他字段
}

// 每次迭代解构状态
const { toolUseContext } = state
// ...
// Continue 时创建新状态
state = { ...state, messages: newMessages }
```

#### 3. 上下文压缩流水线
```typescript
// 1. Snip Compact
if (feature('HISTORY_SNIP')) {
  const snipResult = snipModule!.snipCompactIfNeeded(messagesForQuery)
  messagesForQuery = snipResult.messages
  snipTokensFreed = snipResult.tokensFreed
}

// 2. Micro-compact
const microcompactResult = await deps.microcompact(messagesForQuery, ...)
messagesForQuery = microcompactResult.messages

// 3. Context Collapse
if (feature('CONTEXT_COLLAPSE') && contextCollapse) {
  const collapseResult = await contextCollapse.applyCollapsesIfNeeded(...)
  messagesForQuery = collapseResult.messages
}

// 4. Auto-compact
const { compactionResult } = await deps.autocompact(messagesForQuery, ...)
if (compactionResult) {
  messagesForQuery = buildPostCompactMessages(compactionResult)
}
```

#### 4. 流式响应处理
```typescript
for await (const message of deps.callModel({...})) {
  // 处理流式回退
  if (streamingFallbackOccured) {
    // 清除孤儿消息，重置状态
  }
  
  // 工具输入回填
  if (message.type === 'assistant') {
    // 为 Observable 输入回填字段
  }
  
  // 错误消息暂存
  let withheld = false
  if (reactiveCompact?.isWithheldPromptTooLong(message)) {
    withheld = true
  }
  if (!withheld) {
    yield yieldMessage
  }
  
  // 收集工具调用
  if (msgToolUseBlocks.length > 0) {
    toolUseBlocks.push(...msgToolUseBlocks)
    needsFollowUp = true
  }
  
  // 流式工具执行
  if (streamingToolExecutor) {
    for (const result of streamingToolExecutor.getCompletedResults()) {
      yield result.message
    }
  }
}
```

#### 5. 工具执行
```typescript
const toolUpdates = streamingToolExecutor
  ? streamingToolExecutor.getRemainingResults()
  : runTools(toolUseBlocks, assistantMessages, canUseTool, toolUseContext)

for await (const update of toolUpdates) {
  if (update.message) {
    yield update.message
    toolResults.push(...)
  }
  if (update.newContext) {
    updatedToolUseContext = update.newContext
  }
}
```

#### 6. 错误恢复流程

**Prompt Too Long 恢复：**
```typescript
if (isWithheld413) {
  // 先尝试 Context Collapse
  if (feature('CONTEXT_COLLAPSE') && state.transition?.reason !== 'collapse_drain_retry') {
    const drained = contextCollapse.recoverFromOverflow(...)
    if (drained.committed > 0) {
      state = { ..., transition: { reason: 'collapse_drain_retry' } }
      continue
    }
  }
  
  // 再尝试 Reactive Compact
  if (reactiveCompact) {
    const compacted = await reactiveCompact.tryReactiveCompact(...)
    if (compacted) {
      state = { ..., transition: { reason: 'reactive_compact_retry' } }
      continue
    }
  }
  
  // 恢复失败，返回错误
  yield lastMessage
  return { reason: 'prompt_too_long' }
}
```

**Max Output Tokens 恢复：**
```typescript
if (isWithheldMaxOutputTokens(lastMessage)) {
  // 升级到 64k
  if (capEnabled && maxOutputTokensOverride === undefined) {
    state = { ..., maxOutputTokensOverride: ESCALATED_MAX_TOKENS }
    continue
  }
  
  // 多轮恢复消息
  if (maxOutputTokensRecoveryCount < MAX_OUTPUT_TOKENS_RECOVERY_LIMIT) {
    const recoveryMessage = createUserMessage({...})
    state = { ..., maxOutputTokensRecoveryCount: maxOutputTokensRecoveryCount + 1 }
    continue
  }
}
```

#### 7. Stop Hooks 处理
```typescript
const stopHookResult = yield* handleStopHooks(
  messagesForQuery,
  assistantMessages,
  systemPrompt,
  userContext,
  systemContext,
  toolUseContext,
  querySource,
  stopHookActive,
)

if (stopHookResult.preventContinuation) {
  return { reason: 'stop_hook_prevented' }
}

if (stopHookResult.blockingErrors.length > 0) {
  state = { 
    ..., 
    messages: [...messagesForQuery, ...assistantMessages, ...stopHookResult.blockingErrors],
    transition: { reason: 'stop_hook_blocking' }
  }
  continue
}
```

#### 8. Token 预算检查
```typescript
if (feature('TOKEN_BUDGET')) {
  const decision = checkTokenBudget(
    budgetTracker!,
    toolUseContext.agentId,
    getCurrentTurnTokenBudget(),
    getTurnOutputTokens(),
  )

  if (decision.action === 'continue') {
    incrementBudgetContinuationCount()
    state = {
      ...,
      messages: [..., createUserMessage({ content: decision.nudgeMessage, isMeta: true })],
      transition: { reason: 'token_budget_continuation' }
    }
    continue
  }
}
```

#### 9. 递归继续
```typescript
const next: State = {
  messages: [...messagesForQuery, ...assistantMessages, ...toolResults],
  toolUseContext: toolUseContextWithQueryTracking,
  autoCompactTracking: tracking,
  turnCount: nextTurnCount,
  maxOutputTokensRecoveryCount: 0,
  hasAttemptedReactiveCompact: false,
  pendingToolUseSummary: nextPendingToolUseSummary,
  maxOutputTokensOverride: undefined,
  stopHookActive,
  transition: { reason: 'next_turn' },
}
state = next
```

## 关键代码路径与文件引用

### 导出内容
| 名称 | 类型 | 用途 |
|-----|------|------|
| `query` | 函数 | 主查询入口 |
| `QueryParams` | 类型 | 查询参数定义 |

### 核心依赖

**查询子模块：**
- `src/query/deps.ts`: 依赖注入定义（`QueryDeps`, `productionDeps`）
- `src/query/config.ts`: 查询配置（`QueryConfig`, `buildQueryConfig`）
- `src/query/tokenBudget.ts`: Token 预算逻辑
- `src/query/stopHooks.ts`: Stop Hooks 处理

**API 层：**
- `src/services/api/claude.ts`: `queryModelWithStreaming`
- `src/services/api/withRetry.ts`: `FallbackTriggeredError`

**压缩服务：**
- `src/services/compact/autoCompact.ts`: `autoCompactIfNeeded`
- `src/services/compact/microCompact.ts`: `microcompactMessages`
- `src/services/compact/reactiveCompact.ts`: 响应式压缩
- `src/services/compact/snipCompact.ts`: 历史裁剪
- `src/services/contextCollapse/index.ts`: 上下文折叠

**工具执行：**
- `src/services/tools/StreamingToolExecutor.ts`: 流式工具执行器
- `src/services/tools/toolOrchestration.ts`: `runTools`

**工具与消息：**
- `src/Tool.ts`: `ToolUseContext`, `findToolByName`
- `src/utils/messages.ts`: 消息创建工具函数
- `src/utils/attachments.ts`: 附件处理

### 调用方
- `src/QueryEngine.ts`: 主查询引擎
- `src/tasks/LocalMainSessionTask.ts`: 本地主会话任务
- `src/screens/REPL.tsx`: REPL 界面
- `src/tools/AgentTool/runAgent.ts`: Agent 运行
- `src/utils/handlePromptSubmit.ts`: 提示提交处理
- `src/utils/sideQuery.ts`: 侧边查询
- `src/cli/print.ts`: CLI 打印模式

## 依赖与外部交互

### 特性开关（feature flags）
使用 `bun:bundle` 的 `feature()` 函数：
- `REACTIVE_COMPACT`: 响应式压缩
- `CONTEXT_COLLAPSE`: 上下文折叠
- `HISTORY_SNIP`: 历史裁剪
- `EXPERIMENTAL_SKILL_SEARCH`: 实验性技能搜索
- `TEMPLATES`: 模板/任务分类
- `TOKEN_BUDGET`: Token 预算
- `CACHED_MICROCOMPACT`: 缓存微压缩
- `BG_SESSIONS`: 后台会话
- `CHICAGO_MCP`: MCP 相关

### 配置与状态
- `src/bootstrap/state.ts`: 全局状态（Token 计数、预算等）
- `src/services/analytics/growthbook.ts`: 功能开关

### 分析追踪
- `src/utils/queryProfiler.ts`: `queryCheckpoint` 性能分析
- `src/services/analytics/index.ts`: `logEvent` 事件日志

## 风险、边界与改进建议

### 潜在风险

1. **无限循环风险**
   - `while (true)` 循环依赖正确的 `continue` 和 `return` 逻辑
   - 状态更新错误可能导致无限循环
   - 已有保护：`maxTurns` 限制、各种恢复计数器

2. **内存泄漏**
   - 生成器可能积累大量消息历史
   - 压缩机制缓解但长期运行仍可能增长
   - `dumpPromptsFetch` 闭包捕获请求体

3. **竞态条件**
   - 流式工具执行与中止信号的竞争
   - `pendingToolUseSummary` 异步 Promise 管理

4. **错误处理复杂性**
   - 多种错误类型和恢复路径交织
   - 新错误类型添加容易破坏现有逻辑

### 边界情况

1. **空消息处理**
   - 压缩后消息数组可能为空
   - API 调用前需要验证

2. **工具调用不匹配**
   - `yieldMissingToolResultBlocks` 处理孤儿工具调用
   - 流式回退时清除状态

3. **中止信号处理**
   - 多个检查点检查 `abortController.signal.aborted`
   - 需要确保所有异步操作都可中止

4. **Token 计数不准确**
   - 客户端估计可能与服务器不一致
   - 使用 `snipTokensFreed` 等调整

### 改进建议

1. **状态管理简化**
   - 当前 `State` 类型包含 10+ 字段，可考虑拆分
   - 使用状态机模式替代嵌套 if/continue

2. **错误恢复策略配置化**
   - 将恢复策略提取为配置而非硬编码
   - 便于 A/B 测试和调优

3. **性能优化**
   - 消息数组使用链表或持久化数据结构
   - 避免每次迭代创建新数组

4. **可观测性增强**
   - 添加更多 `queryCheckpoint` 标记
   - 导出循环指标（回合数、压缩次数等）

5. **测试覆盖**
   - 当前依赖集成测试，单元测试困难
   - 提取纯逻辑函数便于测试

### 关键设计决策

1. **生成器 vs Promise**
   - 使用 `AsyncGenerator` 允许中间结果流式输出
   - 权衡：代码复杂度 vs 用户体验

2. **函数式状态更新**
   - `state = { ...state, ...updates }` 模式
   - 优点：不可变性、可预测
   - 缺点：性能开销、代码冗长

3. **依赖注入**
   - `QueryDeps` 允许测试注入 mock
   - 生产环境使用 `productionDeps()`
