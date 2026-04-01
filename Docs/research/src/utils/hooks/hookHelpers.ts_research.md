# hookHelpers.ts 研究文档

## 场景与职责

`hookHelpers.ts` 提供了 Hook 系统使用的通用辅助函数和工具。它包含参数替换、结构化输出工具创建以及结构化输出强制注册等功能，被多个 Hook 执行器共享使用。

**核心职责：**
1. 定义 Hook 响应的 Zod Schema
2. 实现参数替换功能（`$ARGUMENTS` 占位符）
3. 创建标准化的结构化输出工具
4. 注册结构化输出强制 Hook

**典型使用场景：**
- Prompt Hook 和 Agent Hook 的响应验证
- 强制子 Agent 返回结构化输出
- 参数化 Hook 提示词

## 功能点目的

### 1. hookResponseSchema

定义了 Hook 响应的标准 Schema：

```typescript
export const hookResponseSchema = lazySchema(() =>
  z.object({
    ok: z.boolean().describe('Whether the condition was met'),
    reason: z.string().describe('Reason, if the condition was not met').optional(),
  })
)
```

**用途：**
- 验证 Prompt Hook 的模型响应
- 验证 Agent Hook 的结构化输出
- 提供类型安全

### 2. addArgumentsToPrompt

将 Hook 输入 JSON 添加到提示词中：

```typescript
export function addArgumentsToPrompt(prompt: string, jsonInput: string): string {
  return substituteArguments(prompt, jsonInput)
}
```

**功能：**
- 替换 `$ARGUMENTS` 占位符
- 支持索引参数（`$ARGUMENTS[0]`, `$0`, `$1` 等）
- 如果没有占位符，追加到提示词末尾

### 3. createStructuredOutputTool

创建用于 Hook 响应的结构化输出工具：

```typescript
export function createStructuredOutputTool(): Tool {
  return {
    ...SyntheticOutputTool,
    inputSchema: hookResponseSchema(),
    inputJSONSchema: {
      type: 'object',
      properties: {
        ok: { type: 'boolean', description: 'Whether the condition was met' },
        reason: { type: 'string', description: 'Reason, if the condition was not met' },
      },
      required: ['ok'],
      additionalProperties: false,
    },
    async prompt(): Promise<string> {
      return `Use this tool to return your verification result. You MUST call this tool exactly once at the end of your response.`
    },
  }
}
```

### 4. registerStructuredOutputEnforcement

注册一个函数 Hook，强制 Agent 返回结构化输出：

```typescript
export function registerStructuredOutputEnforcement(
  setAppState: SetAppState,
  sessionId: string,
): void {
  addFunctionHook(
    setAppState,
    sessionId,
    'Stop',
    '',  // 无 matcher，适用于所有 Stop
    messages => hasSuccessfulToolCall(messages, SYNTHETIC_OUTPUT_TOOL_NAME),
    `You MUST call the ${SYNTHETIC_OUTPUT_TOOL_NAME} tool to complete this request. Call this tool now.`,
    { timeout: 5000 },
  )
}
```

## 具体技术实现

### lazySchema 模式

```typescript
export const hookResponseSchema = lazySchema(() =>
  z.object({...})
)
```

使用 `lazySchema` 延迟 Schema 创建，避免循环导入问题。

### 参数替换委托

```typescript
export function addArgumentsToPrompt(prompt: string, jsonInput: string): string {
  return substituteArguments(prompt, jsonInput)
}
```

实际实现位于 `../argumentSubstitution.ts`：
- 支持 `$ARGUMENTS` 替换为完整 JSON
- 支持 `$ARGUMENTS[0]`, `$ARGUMENTS[1]` 索引访问
- 支持 `$0`, `$1` 简写形式
- 支持嵌套属性访问（如 `$ARGUMENTS.tool_name`）

### 结构化输出工具创建

```typescript
export function createStructuredOutputTool(): Tool {
  return {
    ...SyntheticOutputTool,  // 继承基础工具属性
    inputSchema: hookResponseSchema(),  // Zod Schema
    inputJSONSchema: {...},  // JSON Schema（用于 API）
    async prompt(): Promise<string> {
      return `Use this tool to return your verification result...`
    },
  }
}
```

**关键点：**
- 继承 `SyntheticOutputTool` 的基础属性（名称、描述等）
- 覆盖输入 Schema 为 Hook 响应格式
- 提供清晰的提示词指导模型使用

### 结构化输出强制机制

```typescript
export function registerStructuredOutputEnforcement(
  setAppState: SetAppState,
  sessionId: string,
): void {
  addFunctionHook(
    setAppState,
    sessionId,
    'Stop',           // 事件类型
    '',               // matcher（空表示匹配所有）
    messages => hasSuccessfulToolCall(messages, SYNTHETIC_OUTPUT_TOOL_NAME),
    `You MUST call the ${SYNTHETIC_OUTPUT_TOOL_NAME} tool...`,
    { timeout: 5000 },
  )
}
```

**工作原理：**
1. 注册一个函数 Hook，监听 `Stop` 事件
2. 检查消息历史中是否已成功调用 `SyntheticOutputTool`
3. 如果没有，返回 `false`（阻塞）并提示模型调用工具
4. 超时时间为 5 秒

## 关键代码路径与文件引用

### 依赖关系

**导入依赖：**
- `zod/v4` - Schema 定义
- `../../Tool.js` - `Tool` 类型
- `../../tools/SyntheticOutputTool/SyntheticOutputTool.js` - `SyntheticOutputTool`, `SYNTHETIC_OUTPUT_TOOL_NAME`
- `../argumentSubstitution.js` - `substituteArguments`
- `../lazySchema.js` - `lazySchema`
- `../messageQueueManager.js` - `SetAppState`
- `../messages.js` - `hasSuccessfulToolCall`
- `./sessionHooks.js` - `addFunctionHook`

**被调用方：**
- `src/utils/hooks/execAgentHook.ts` - 调用 `addArgumentsToPrompt`, `createStructuredOutputTool`, `hookResponseSchema`, `registerStructuredOutputEnforcement`
- `src/utils/hooks/execPromptHook.ts` - 调用 `addArgumentsToPrompt`, `hookResponseSchema`
- `src/components/ask.tsx` - 调用 `registerStructuredOutputEnforcement`

### 调用链示例

**Agent Hook 执行流程：**
```
execAgentHook
  ↓
addArgumentsToPrompt (处理 prompt)
createStructuredOutputTool (创建工具)
registerStructuredOutputEnforcement (注册强制 Hook)
  ↓
addFunctionHook (在 sessionHooks.ts 中)
```

## 依赖与外部交互

### 与 SyntheticOutputTool 的交互

`SyntheticOutputTool` 是一个特殊的工具，用于强制模型返回结构化 JSON 输出：
- 工具名称：`structured_output`
- 输入 Schema：`{ ok: boolean, reason?: string }`
- 被用于 Agent Hook 和背景验证

### 与参数替换系统的交互

```typescript
// argumentSubstitution.ts 的功能
substituteArguments("Check $ARGUMENTS", '{"tool": "Bash", "command": "ls"}')
// → "Check {\"tool\": \"Bash\", \"command\": \"ls\"}"

substituteArguments("Check $0", '["arg1", "arg2"]')
// → "Check arg1"
```

### 与会话 Hooks 的交互

`registerStructuredOutputEnforcement` 使用 `addFunctionHook` 注册一个临时的函数 Hook：
- 仅在指定会话（Agent）中生效
- 在 Agent 结束时自动清理
- 不持久化到设置文件

## 风险、边界与改进建议

### 已知风险

1. **Schema 不一致**
   - `inputSchema`（Zod）和 `inputJSONSchema`（JSON Schema）是手动同步的
   - 如果修改了一个而忘记修改另一个，可能导致验证不一致

2. **强制机制依赖**
   - `registerStructuredOutputEnforcement` 依赖 `hasSuccessfulToolCall` 检查
   - 如果工具调用格式变化，检查可能失效

3. **超时硬编码**
   - 强制 Hook 的超时固定为 5 秒
   - 对于复杂场景可能不够

### 边界情况

1. **空提示词**
   - 如果 `prompt` 为空，`addArgumentsToPrompt` 返回 `jsonInput`
   - 可能导致模型收到纯 JSON 输入

2. **无效 JSON 输入**
   - `substituteArguments` 不验证 `jsonInput` 是否为有效 JSON
   - 无效 JSON 可能原样插入到提示词中

3. **多次注册**
   - 如果多次调用 `registerStructuredOutputEnforcement`，会注册多个 Hook
   - 虽然不会导致错误，但会重复检查

4. **工具调用检测**
   - `hasSuccessfulToolCall` 只检查工具是否被调用
   - 不验证调用结果是否符合 Schema

### 改进建议

1. **统一 Schema 定义**
   ```typescript
   // 从 JSON Schema 生成 Zod Schema，或反之
   const hookResponseJSONSchema = {...}
   const hookResponseSchema = zodFromJsonSchema(hookResponseJSONSchema)
   ```

2. **参数验证**
   ```typescript
   export function addArgumentsToPrompt(prompt: string, jsonInput: string): string {
     // 验证 JSON 格式
     try {
       JSON.parse(jsonInput)
     } catch {
       throw new Error(`Invalid JSON input: ${jsonInput.slice(0, 100)}`)
     }
     return substituteArguments(prompt, jsonInput)
   }
   ```

3. **可配置超时**
   ```typescript
   export function registerStructuredOutputEnforcement(
     setAppState: SetAppState,
     sessionId: string,
     options?: { timeout?: number },
   ): void {
     const timeout = options?.timeout ?? 5000
     addFunctionHook(..., { timeout })
   }
   ```

4. **添加结果验证**
   ```typescript
   // 在强制 Hook 中验证工具调用结果
   messages => {
     const call = findToolCall(messages, SYNTHETIC_OUTPUT_TOOL_NAME)
     if (!call) return false
     const parsed = hookResponseSchema().safeParse(call.input)
     return parsed.success
   }
   ```

5. **支持更多参数格式**
   ```typescript
   // 支持命名参数
   $ARGUMENTS.tool_name
   $tool_name  // 简写
   ```

6. **添加调试信息**
   ```typescript
   export function registerStructuredOutputEnforcement(...): void {
     logForDebugging(`Registered structured output enforcement for session ${sessionId}`)
     addFunctionHook(...)
   }
   ```
