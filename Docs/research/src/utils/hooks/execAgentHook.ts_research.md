# execAgentHook.ts 研究文档

## 场景与职责

`execAgentHook.ts` 实现了 Agent 类型的 Hook 执行器。Agent Hook 是一种高级的 Hook 类型，它使用多轮 LLM 查询来验证复杂条件，可以调用工具来检查代码库状态、验证测试通过情况等。

**核心职责：**
1. 执行基于 Agent 的验证 Hook
2. 管理多轮对话和工具调用
3. 强制结构化输出（通过 SyntheticOutputTool）
4. 处理超时和回合数限制
5. 提供详细的执行分析和日志记录

**典型使用场景：**
- 验证计划执行结果（如 "验证单元测试是否通过"）
- 复杂的代码审查和验证
- 需要多步工具调用的条件检查

## 功能点目的

### Agent Hook 配置类型（来自 schemas/hooks.ts）

```typescript
type AgentHook = {
  type: 'agent'
  prompt: string           // 验证提示词
  if?: string             // 条件过滤
  timeout?: number        // 超时时间（秒，默认60）
  model?: string          // 模型选择（默认使用小快模型）
  statusMessage?: string  // 状态消息
  once?: boolean          // 是否只执行一次
}
```

### HookResult 返回类型

```typescript
type HookResult =
  | { hook: AgentHook; outcome: 'success'; message?: Message }
  | { hook: AgentHook; outcome: 'blocking'; blockingError: {...}; ... }
  | { hook: AgentHook; outcome: 'cancelled' }
  | { hook: AgentHook; outcome: 'non_blocking_error'; message: Message }
```

## 具体技术实现

### 主执行函数 execAgentHook

```typescript
export async function execAgentHook(
  hook: AgentHook,
  hookName: string,
  hookEvent: HookEvent,
  jsonInput: string,
  signal: AbortSignal,
  toolUseContext: ToolUseContext,
  _messages: Message[],      // 保留参数用于签名稳定性
  agentName?: string,
): Promise<HookResult>
```

**执行流程：**

1. **输入处理**
   ```typescript
   const effectiveToolUseID = toolUseID || `hook-${randomUUID()}`
   const processedPrompt = addArgumentsToPrompt(hook.prompt, jsonInput)
   const userMessage = createUserMessage({ content: processedPrompt })
   ```

2. **超时设置**
   ```typescript
   const hookTimeoutMs = hook.timeout ? hook.timeout * 1000 : 60000
   const hookAbortController = createAbortController()
   const { signal: parentTimeoutSignal, cleanup: cleanupCombinedSignal } =
     createCombinedAbortSignal(signal, { timeoutMs: hookTimeoutMs })
   ```

3. **工具准备**
   ```typescript
   const structuredOutputTool = createStructuredOutputTool()
   const filteredTools = toolUseContext.options.tools.filter(
     tool => !toolMatchesName(tool, SYNTHETIC_OUTPUT_TOOL_NAME)
   )
   const tools: Tool[] = [
     ...filteredTools.filter(
       tool => !ALL_AGENT_DISALLOWED_TOOLS.has(tool.name)  // 过滤掉禁止的工具
     ),
     structuredOutputTool,
   ]
   ```

4. **Agent 上下文创建**
   ```typescript
   const hookAgentId = asAgentId(`hook-agent-${randomUUID()}`)
   const agentToolUseContext: ToolUseContext = {
     ...toolUseContext,
     agentId: hookAgentId,
     abortController: hookAbortController,
     options: {
       ...toolUseContext.options,
       tools,
       mainLoopModel: model,
       isNonInteractiveSession: true,
       thinkingConfig: { type: 'disabled' },
     },
     // 修改权限上下文以允许读取 transcript
     getAppState() { ... }
   }
   ```

5. **结构化输出强制**
   ```typescript
   registerStructuredOutputEnforcement(toolUseContext.setAppState, hookAgentId)
   ```

6. **多轮查询循环**
   ```typescript
   const MAX_AGENT_TURNS = 50
   let turnCount = 0
   let structuredOutputResult: { ok: boolean; reason?: string } | null = null
   
   for await (const message of query({...})) {
     // 处理流事件
     handleMessageFromStream(message, ...)
     
     // 统计回合数
     if (message.type === 'assistant') {
       turnCount++
       if (turnCount >= MAX_AGENT_TURNS) {
         hitMaxTurns = true
         hookAbortController.abort()
         break
       }
     }
     
     // 检查结构化输出
     if (message.type === 'attachment' && message.attachment.type === 'structured_output') {
       const parsed = hookResponseSchema().safeParse(message.attachment.data)
       if (parsed.success) {
         structuredOutputResult = parsed.data
         hookAbortController.abort()
         break
       }
     }
   }
   ```

7. **结果处理**
   - 成功：`{ outcome: 'success', message: createAttachmentMessage(...) }`
   - 条件不满足：`{ outcome: 'blocking', blockingError: {...} }`
   - 超时/无输出：`{ outcome: 'cancelled' }`
   - 错误：`{ outcome: 'non_blocking_error', message: ... }`

### 禁止的工具列表

```typescript
const ALL_AGENT_DISALLOWED_TOOLS = new Set([
  'Agent',        // 防止嵌套 Agent
  'ExitPlanMode', // 防止进入计划模式
  // 其他敏感工具...
])
```

## 关键代码路径与文件引用

### 依赖关系

**导入依赖：**
- `crypto` - `randomUUID()`
- `src/entrypoints/agentSdkTypes.js` - `HookEvent`
- `../../query.js` - `query()` 主查询函数
- `../../services/analytics/index.js` - `logEvent`
- `../../Tool.js` - `ToolUseContext`, `Tool`, `toolMatchesName`
- `../../tools/SyntheticOutputTool/SyntheticOutputTool.js` - `SYNTHETIC_OUTPUT_TOOL_NAME`
- `../../types/ids.js` - `asAgentId`
- `../abortController.js` - `createAbortController`
- `../attachments.js` - `createAttachmentMessage`
- `../combinedAbortSignal.js` - `createCombinedAbortSignal`
- `../hooks.js` - `HookResult`
- `../messages.js` - `createUserMessage`, `handleMessageFromStream`
- `../model/model.js` - `getSmallFastModel`
- `../permissions/permissions.js` - `hasPermissionsToUseTool`
- `../sessionStorage.js` - `getAgentTranscriptPath`, `getTranscriptPath`
- `../slowOperations.js` - `jsonStringify`
- `../systemPromptType.js` - `asSystemPrompt`
- `./hookHelpers.js` - `addArgumentsToPrompt`, `createStructuredOutputTool`, `hookResponseSchema`, `registerStructuredOutputEnforcement`
- `./sessionHooks.js` - `clearSessionHooks`

**被调用方：**
- `src/utils/hooks.ts` - 主 Hook 执行逻辑，在 `executeIndividualHook` 中调用

### 系统提示词模板

```typescript
const systemPrompt = asSystemPrompt([
  `You are verifying a stop condition in Claude Code. Your task is to verify that the agent completed the given plan. The conversation transcript is available at: ${transcriptPath}
You can read this file to analyze the conversation history if needed.

Use the available tools to inspect the codebase and verify the condition.
Use as few steps as possible - be efficient and direct.

When done, return your result using the ${SYNTHETIC_OUTPUT_TOOL_NAME} tool with:
- ok: true if the condition is met
- ok: false with reason if the condition is not met`,
])
```

## 依赖与外部交互

### 与主查询循环的交互

通过 `query()` 函数启动子 Agent：
- 使用独立的 `agentId` 隔离会话
- 复用主循环的工具定义
- 非交互式模式运行（`isNonInteractiveSession: true`）

### 与权限系统的交互

```typescript
canUseTool: hasPermissionsToUseTool
```

Agent Hook 中的工具调用仍需通过权限检查。

### 与结构化输出的交互

强制要求 Agent 使用 `SyntheticOutputTool` 返回结果：
```typescript
registerStructuredOutputEnforcement(toolUseContext.setAppState, hookAgentId)
```

这会在 Agent 尝试结束时触发一个 Stop Hook，提醒它调用输出工具。

### 与会话 Hooks 的交互

执行完成后清理为该 Agent 注册的所有会话级 Hooks：
```typescript
clearSessionHooks(toolUseContext.setAppState, hookAgentId)
```

### 与分析系统的交互

记录关键事件用于分析：
- `tengu_agent_stop_hook_success` - 成功完成
- `tengu_agent_stop_hook_max_turns` - 达到最大回合数
- `tengu_agent_stop_hook_error` - 执行错误（区分无输出和一般错误）

## 风险、边界与改进建议

### 已知风险

1. **无限循环风险**
   - 虽然设置了 `MAX_AGENT_TURNS = 50`，但 50 轮对于复杂任务可能仍不够
   - 如果 Agent 陷入循环，会浪费大量 token

2. **工具滥用风险**
   - 虽然过滤了部分危险工具，但仍可能滥用允许的工具
   - 例如：大量文件读取、长时间运行的 Bash 命令

3. **上下文污染**
   - Agent 可以读取完整的对话 transcript
   - 可能泄露敏感信息到验证结果中

4. **资源泄漏**
   - 如果 `query()` 迭代器异常终止，可能无法正确清理 session hooks

### 边界情况

1. **空提示词**
   - 如果 `hook.prompt` 为空，`addArgumentsToPrompt` 会原样返回
   - 可能导致 Agent 无法理解任务

2. **JSON 输入过大**
   - `jsonInput` 可能包含大量数据
   - 直接拼接到提示词中可能超出上下文限制

3. **并发执行**
   - 多个 Agent Hook 可能同时运行
   - 每个都创建独立的 Agent ID，但共享系统资源

4. **信号处理**
   - 父信号和超时信号的组合逻辑复杂
   - 可能存在竞态条件

### 改进建议

1. **添加 token 限制**
   ```typescript
   const MAX_TOKENS = 100000
   let totalTokens = 0
   for await (const message of query(...)) {
     totalTokens += estimateTokens(message)
     if (totalTokens > MAX_TOKENS) {
       hookAbortController.abort()
       break
     }
   }
   ```

2. **改进工具使用监控**
   - 记录每个工具调用的次数和耗时
   - 如果某个工具被频繁调用，提前终止

3. **添加提示词大小检查**
   ```typescript
   if (processedPrompt.length > MAX_PROMPT_LENGTH) {
     return {
       hook,
       outcome: 'non_blocking_error',
       message: createAttachmentMessage({
         type: 'hook_non_blocking_error',
         stderr: `Prompt too long: ${processedPrompt.length} chars`,
         ...
       })
     }
   }
   ```

4. **优化回合数限制**
   - 根据任务复杂度动态调整 `MAX_AGENT_TURNS`
   - 或者允许在 Hook 配置中自定义

5. **添加中间结果缓存**
   - 对于重复的验证任务，缓存结果
   - 避免重复执行相同的 Agent Hook

6. **增强错误恢复**
   - 如果 Agent 未返回结构化输出，尝试一次提醒
   - 而不是直接返回 cancelled
