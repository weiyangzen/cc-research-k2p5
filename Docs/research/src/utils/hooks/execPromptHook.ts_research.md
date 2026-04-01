# execPromptHook.ts 研究文档

## 场景与职责

`execPromptHook.ts` 实现了 Prompt 类型的 Hook 执行器。Prompt Hook 是一种轻量级的 Hook 类型，它使用单次 LLM 查询来验证条件，适用于简单的验证场景，不需要多轮对话或工具调用。

**核心职责：**
1. 执行基于提示词的 LLM 查询
2. 强制 JSON 结构化输出
3. 解析响应并判断条件是否满足
4. 支持超时控制和取消信号
5. 提供清晰的阻塞/成功/错误结果

**典型使用场景：**
- 简单的条件验证（如 "检查提交信息是否符合规范"）
- 快速内容审查
- 轻量级策略检查
- 不需要工具调用的验证任务

## 功能点目的

### Prompt Hook 配置类型

```typescript
type PromptHook = {
  type: 'prompt'
  prompt: string           // 验证提示词
  if?: string             // 条件过滤
  timeout?: number        // 超时时间（秒，默认30）
  model?: string          // 模型选择（默认使用小快模型）
  statusMessage?: string  // 状态消息
  once?: boolean          // 是否只执行一次
}
```

### HookResult 返回类型

```typescript
type HookResult =
  | { hook: PromptHook; outcome: 'success'; message?: Message }
  | { hook: PromptHook; outcome: 'blocking'; blockingError: {...}; preventContinuation: true; stopReason: string }
  | { hook: PromptHook; outcome: 'cancelled' }
  | { hook: PromptHook; outcome: 'non_blocking_error'; message: Message }
```

## 具体技术实现

### 主执行函数 execPromptHook

```typescript
export async function execPromptHook(
  hook: PromptHook,
  hookName: string,
  hookEvent: HookEvent,
  jsonInput: string,
  signal: AbortSignal,
  toolUseContext: ToolUseContext,
  messages?: Message[],      // 可选的历史消息
  toolUseID?: string,
): Promise<HookResult>
```

**执行流程：**

1. **输入处理**
   ```typescript
   const effectiveToolUseID = toolUseID || `hook-${randomUUID()}`
   const processedPrompt = addArgumentsToPrompt(hook.prompt, jsonInput)
   const userMessage = createUserMessage({ content: processedPrompt })
   ```

2. **消息准备**
   ```typescript
   const messagesToQuery = messages && messages.length > 0
     ? [...messages, userMessage]
     : [userMessage]
   ```

3. **超时设置**
   ```typescript
   const hookTimeoutMs = hook.timeout ? hook.timeout * 1000 : 30000
   const { signal: combinedSignal, cleanup: cleanupSignal } =
     createCombinedAbortSignal(signal, { timeoutMs: hookTimeoutMs })
   ```

4. **LLM 查询**
   ```typescript
   const response = await queryModelWithoutStreaming({
     messages: messagesToQuery,
     systemPrompt: asSystemPrompt([
       `You are evaluating a hook in Claude Code.

Your response must be a JSON object matching one of the following schemas:
1. If the condition is met, return: {"ok": true}
2. If the condition is not met, return: {"ok": false, "reason": "Reason for why it is not met"}`,
     ]),
     thinkingConfig: { type: 'disabled' },
     tools: toolUseContext.options.tools,
     signal: combinedSignal,
     options: {
       async getToolPermissionContext() {
         const appState = toolUseContext.getAppState()
         return appState.toolPermissionContext
       },
       model: hook.model ?? getSmallFastModel(),
       toolChoice: undefined,
       isNonInteractiveSession: true,
       hasAppendSystemPrompt: false,
       agents: [],
       querySource: 'hook_prompt',
       mcpTools: [],
       agentId: toolUseContext.agentId,
       outputFormat: {
         type: 'json_schema',
         schema: {
           type: 'object',
           properties: {
             ok: { type: 'boolean' },
             reason: { type: 'string' },
           },
           required: ['ok'],
           additionalProperties: false,
         },
       },
     },
   })
   ```

5. **响应解析**
   ```typescript
   const content = extractTextContent(response.message.content)
   toolUseContext.setResponseLength(length => length + content.length)
   const fullResponse = content.trim()
   ```

6. **JSON 验证**
   ```typescript
   const json = safeParseJSON(fullResponse)
   if (!json) {
     return {
       hook,
       outcome: 'non_blocking_error',
       message: createAttachmentMessage({
         type: 'hook_non_blocking_error',
         hookName,
         toolUseID: effectiveToolUseID,
         hookEvent,
         stderr: 'JSON validation failed',
         stdout: fullResponse,
         exitCode: 1,
       }),
     }
   }
   ```

7. **Schema 验证**
   ```typescript
   const parsed = hookResponseSchema().safeParse(json)
   if (!parsed.success) {
     return {
       hook,
       outcome: 'non_blocking_error',
       message: createAttachmentMessage({
         type: 'hook_non_blocking_error',
         hookName,
         toolUseID: effectiveToolUseID,
         hookEvent,
         stderr: `Schema validation failed: ${parsed.error.message}`,
         stdout: fullResponse,
         exitCode: 1,
       }),
     }
   }
   ```

8. **结果处理**
   - `ok: true` → `{ outcome: 'success', message: ... }`
   - `ok: false` → `{ outcome: 'blocking', blockingError: ..., preventContinuation: true, stopReason: parsed.data.reason }`

### 系统提示词

```typescript
const systemPrompt = asSystemPrompt([
  `You are evaluating a hook in Claude Code.

Your response must be a JSON object matching one of the following schemas:
1. If the condition is met, return: {"ok": true}
2. If the condition is not met, return: {"ok": false, "reason": "Reason for why it is not met"}`,
])
```

### JSON Schema 约束

```typescript
outputFormat: {
  type: 'json_schema',
  schema: {
    type: 'object',
    properties: {
      ok: { type: 'boolean' },
      reason: { type: 'string' },
    },
    required: ['ok'],
    additionalProperties: false,
  },
}
```

## 关键代码路径与文件引用

### 依赖关系

**导入依赖：**
- `crypto` - `randomUUID()`
- `src/entrypoints/agentSdkTypes.js` - `HookEvent`
- `../../services/api/claude.js` - `queryModelWithoutStreaming`
- `../../Tool.js` - `ToolUseContext`
- `../../types/message.js` - `Message`
- `../attachments.js` - `createAttachmentMessage`
- `../combinedAbortSignal.js` - `createCombinedAbortSignal`
- `../debug.js` - `logForDebugging`
- `../errors.js` - `errorMessage`
- `../hooks.js` - `HookResult`
- `../json.js` - `safeParseJSON`
- `../messages.js` - `createUserMessage`, `extractTextContent`
- `../model/model.js` - `getSmallFastModel`
- `../settings/types.js` - `PromptHook`
- `../systemPromptType.js` - `asSystemPrompt`
- `./hookHelpers.js` - `addArgumentsToPrompt`, `hookResponseSchema`

**被调用方：**
- `src/utils/hooks.ts` - 主 Hook 执行逻辑

### hookResponseSchema 定义

```typescript
export const hookResponseSchema = lazySchema(() =>
  z.object({
    ok: z.boolean().describe('Whether the condition was met'),
    reason: z.string().describe('Reason, if the condition was not met').optional(),
  })
)
```

## 依赖与外部交互

### 与 Claude API 的交互

通过 `queryModelWithoutStreaming` 调用 Claude API：
- 使用非流式模式
- 强制 JSON Schema 输出（通过 `outputFormat`）
- 使用小快模型（默认）
- 温度未显式设置（使用模型默认）

### 与权限系统的交互

```typescript
async getToolPermissionContext() {
  const appState = toolUseContext.getAppState()
  return appState.toolPermissionContext
}
```

### 与消息系统的交互

支持传入历史消息：
```typescript
const messagesToQuery = messages && messages.length > 0
  ? [...messages, userMessage]
  : [userMessage]
```

这允许在更丰富的上下文中评估条件。

## 风险、边界与改进建议

### 已知风险

1. **JSON 输出不可靠**
   - 虽然使用了 `outputFormat: { type: 'json_schema' }`，但模型仍可能不遵循
   - 需要额外的解析和验证逻辑

2. **工具传递问题**
   - 当前传递了 `tools: toolUseContext.options.tools`
   - 但 Prompt Hook 通常不需要工具调用
   - 可能导致意外的工具使用

3. **提示词注入风险**
   - `jsonInput` 直接拼接到提示词中
   - 如果输入包含恶意内容，可能影响模型行为

4. **无重试机制**
   - 如果 API 调用失败，直接返回错误
   - 没有重试逻辑

### 边界情况

1. **空提示词**
   - 如果 `hook.prompt` 为空，处理后可能只有 JSON 输入
   - 模型可能无法理解任务

2. **超大 JSON 输入**
   - `jsonInput` 可能包含大量数据
   - 可能超出上下文限制

3. **模型不可用**
   - 如果指定的 `hook.model` 不可用
   - 会回退到默认模型

4. **并发执行**
   - 多个 Prompt Hook 可能同时运行
   - 每个都独立调用 API

### 改进建议

1. **禁用工具调用**
   ```typescript
   tools: [],  // Prompt Hook 不需要工具
   toolChoice: { type: 'none' },  // 强制不使用工具
   ```

2. **添加上下文长度检查**
   ```typescript
   const estimatedTokens = estimateTokens(processedPrompt)
   if (estimatedTokens > MAX_CONTEXT_TOKENS * 0.5) {
     return {
       hook,
       outcome: 'non_blocking_error',
       message: createAttachmentMessage({
         type: 'hook_non_blocking_error',
         stderr: 'Input too large for prompt hook',
         ...
       })
     }
   }
   ```

3. **添加重试机制**
   ```typescript
   let lastError: Error | undefined
   for (let i = 0; i < 3; i++) {
     try {
       const response = await queryModelWithoutStreaming({...})
       // 处理响应...
       break
     } catch (error) {
       lastError = error as Error
       if (i < 2) await delay(1000)
     }
   }
   if (lastError) {
     return { hook, outcome: 'non_blocking_error', ... }
   }
   ```

4. **改进错误分类**
   - 区分 API 错误、解析错误、验证错误
   - 提供更详细的错误信息

5. **支持流式响应**
   - 对于长响应，考虑支持流式模式
   - 可以更快地向用户显示进度

6. **添加提示词模板**
   ```typescript
   const defaultPromptTemplate = `Evaluate the following condition:
{prompt}

Input: {input}

Respond with JSON: {"ok": true} or {"ok": false, "reason": "..."}`
   ```
