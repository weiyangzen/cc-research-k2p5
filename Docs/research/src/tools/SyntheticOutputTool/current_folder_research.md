# SyntheticOutputTool 深度研究文档

> 研究范围：`src/tools/SyntheticOutputTool/` 及其直接上下文依赖（调用方、被调用方、配置、常量、SDK 协议、Hook 系统）。
> 研究时间：2026-04-01
> 执行器：kimi (k2p5)

---

## 一、场景与职责

### 1.1 定位
`SyntheticOutputTool`（对外暴露名称为 `StructuredOutput`）是一个**非交互式场景专用的合成工具（synthetic tool）**。它不属于用户可直接操控的常规工具池，而是作为 **SDK/CLI 结构化输出（Structured Output）能力的基础设施**存在。

### 1.2 核心职责
1. **Schema 承载与校验**：接收调用方传入的动态 JSON Schema，通过 Ajv 校验其合法性，并在运行时对模型传入的工具参数进行严格校验。
2. **结构化输出通道**：为 `--json-schema`（CLI）或 `jsonSchema`（SDK init）提供一条“工具调用”通道，让模型以 `tool_use` 的形式返回符合 schema 的结构化数据。
3. **Hook 系统的结构化响应**：被 Agent Hook（停止条件验证）复用，要求子 Agent 必须以该工具返回 `{ok, reason?}` 的确定性结果。
4. **结果提取与透传**：工具执行成功后，在 `toolExecution.ts` 中将 `structured_output` 字段提取为 `attachment` 消息，最终随 SDK `result` 消息返回给调用方。

### 1.3 使用场景矩阵

| 场景 | 入口 | Schema 来源 | 工具注入位置 |
|------|------|-------------|--------------|
| CLI `--print` + `--json-schema` | `src/main.tsx` | `options.jsonSchema` CLI 参数 | `run()` 中动态注入 tools 数组 |
| SDK 初始化 `jsonSchema` | `src/cli/print.ts` | `getInitJsonSchema()`（来自 SDK control message） | `getAllToolsForRepl()` / `runHeadless()` |
| Agent Stop Hook | `src/utils/hooks/execAgentHook.ts` | 硬编码 `{ok: boolean, reason?: string}` | 子 Agent 的 tools 数组 |
| Coordinator Mode | `src/coordinator/coordinatorMode.ts` | 同 CLI/SDK | 保留在允许工具白名单中 |

---

## 二、功能点目的

### 2.1 动态 Schema 工具创建
- 由于 JSON Schema 由外部调用方在运行时提供，无法在编译期写死。
- `createSyntheticOutputTool(jsonSchema)` 基于基工具 `SyntheticOutputTool` 做**浅拷贝 + 覆写**：
  - `inputJSONSchema` = 外部 schema
  - `call()` = Ajv 编译后的校验函数包裹的 call
- 使用 `WeakMap<object, CreateResult>` 做**引用级缓存**：同一 schema 对象引用多次创建时（如 workflow 脚本 30-80 次/运行），Ajv 编译开销从 ~110ms 降至 ~4ms。

### 2.2 非交互式会话门控
```ts
export function isSyntheticOutputToolEnabled(opts: { isNonInteractiveSession: boolean }): boolean {
  return opts.isNonInteractiveSession
}
```
- 仅在 `isNonInteractiveSession === true` 时启用（即 `--print`、SDK、headless 模式）。
- 交互式 REPL 中不会注入该工具，避免污染用户可见的工具列表。

### 2.3 强制调用 enforcement（Stop Hook）
- `registerStructuredOutputEnforcement(setAppState, sessionId)` 注册一个 session-level 的 function hook。
- 当模型在 stop 时未调用 `StructuredOutput` 工具，hook 会拦截并追加系统提示：
  > "You MUST call the StructuredOutput tool to complete this request. Call this tool now."
- 该机制用于 QueryEngine（`jsonSchema && hasStructuredOutputTool` 时注册）以及 Agent Hook 子 Agent。

### 2.4 重试上限保护
- `QueryEngine.ts` 中通过 `countToolCalls(messages, SYNTHETIC_OUTPUT_TOOL_NAME)` 统计本轮查询中该工具的调用次数。
- 上限由环境变量 `MAX_STRUCTURED_OUTPUT_RETRIES` 控制（默认 5）。
- 超过上限后 yield `error_max_structured_output_retries` 结果，防止无限循环。

---

## 三、具体技术实现

### 3.1 关键流程

#### 流程 A：CLI `--json-schema` 注入
```
main.tsx:run()
  └─> isSyntheticOutputToolEnabled({isNonInteractiveSession})
      └─> true
  └─> jsonParse(options.jsonSchema)
  └─> createSyntheticOutputTool(parsedSchema)
      ├─> WeakMap cache hit? return cached
      └─> miss: buildSyntheticOutputTool()
          ├─> new Ajv({allErrors: true})
          ├─> ajv.validateSchema(jsonSchema)
          ├─> ajv.compile(jsonSchema) -> validateSchema
          └─> return {tool: {...SyntheticOutputTool, inputJSONSchema: schema, call: validatedCall}}
  └─> tools = [...tools, syntheticOutputResult.tool]
  └─> 进入 query / ask 循环
```

#### 流程 B：模型调用与结果提取
```
query.ts / toolExecution.ts
  └─> 模型生成 tool_use(name="StructuredOutput", input={...})
  └─> toolExecution.ts:executeTool()
      ├─> tool.call(input) -> validateSchema(input)
      │   ├─> 失败：throw TelemetrySafeError_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS
      │   └─> 成功：return {data: "Structured output provided successfully", structured_output: input}
      └─> if ('structured_output' in result)
          └─> resultingMessages.push(createAttachmentMessage({type: 'structured_output', data: result.structured_output}))
```

#### 流程 C：QueryEngine 结果产出
```
QueryEngine.submitMessage()
  └─> for-await message of query()
      └─> case 'attachment':
          └─> if (message.attachment.type === 'structured_output')
              structuredOutputFromTool = message.attachment.data
  └─> 循环结束，isResultSuccessful() 通过
  └─> yield {type: 'result', subtype: 'success', structured_output: structuredOutputFromTool, ...}
```

#### 流程 D：Agent Stop Hook 子 Agent
```
execAgentHook()
  └─> createStructuredOutputTool() // 硬编码 schema {ok, reason}
  └─> filteredTools = parentTools.filter(t => t.name !== SYNTHETIC_OUTPUT_TOOL_NAME)
  └─> tools = [...filteredTools.filter(t => !ALL_AGENT_DISALLOWED_TOOLS.has(t.name)), structuredOutputTool]
  └─> registerStructuredOutputEnforcement(toolUseContext.setAppState, hookAgentId)
  └─> for-await message of query({tools, ...})
      └─> 检测到 attachment.type === 'structured_output'
          └─> hookResponseSchema().safeParse(data)
          └─> 得到 {ok, reason?} -> 决定 outcome: 'success' | 'blocking' | 'cancelled'
```

### 3.2 数据结构

#### 3.2.1 基工具定义（SyntheticOutputTool）
```ts
export const SyntheticOutputTool = buildTool({
  isMcp: false,
  isEnabled() { return true },
  isConcurrencySafe() { return true },
  isReadOnly() { return true },
  isOpenWorld() { return false },
  name: SYNTHETIC_OUTPUT_TOOL_NAME, // 'StructuredOutput'
  searchHint: 'return the final response as structured JSON',
  maxResultSizeChars: 100_000,
  description: async () => 'Return structured output in the requested format',
  prompt: async () => 'Use this tool to return your final response in the requested structured format. You MUST call this tool exactly once at the end of your response to provide the structured output.',
  inputSchema: lazySchema(() => z.object({}).passthrough()),
  outputSchema: lazySchema(() => z.string().describe('Structured output tool result')),
  async call(input) {
    return {
      data: 'Structured output provided successfully',
      structured_output: input,
    }
  },
  async checkPermissions(input) {
    return { behavior: 'allow', updatedInput: input }
  },
  // ...render methods (minimal UI)
})
```

#### 3.2.2 动态创建结果类型
```ts
type CreateResult = { tool: Tool<InputSchema> } | { error: string }
```
- 成功返回 `{tool}`，失败返回 `{error}`（包含 Ajv 诊断信息）。

#### 3.2.3 SDK 结果消息中的字段
```ts
// src/entrypoints/sdk/coreSchemas.ts
SDKResultSuccessSchema = z.object({
  // ...
  structured_output: z.unknown().optional(),
})
```

#### 3.2.4 Attachment 类型
```ts
// src/utils/attachments.ts
| { type: 'structured_output'; data: unknown }
```

### 3.3 协议与命令

#### 3.3.1 CLI 参数
- `--json-schema <schema>`：JSON 字符串，例如 `{"type":"object","properties":{"name":{"type":"string"}},"required":["name"]}`
- 仅与 `--print` / `-p` 或 `--output-format json/stream-json` 组合有效。

#### 3.3.2 SDK Control Message
```ts
// src/entrypoints/sdk/controlSchemas.ts
initialize: {
  jsonSchema: z.record(z.string(), z.unknown()).optional(),
}
```
- SDK 初始化时传入 `jsonSchema`，由 `main.tsx` 中 `setInitJsonSchema(request.jsonSchema)` 保存，后续在 `print.ts` 中读取并注入工具。

#### 3.3.3 Ajv 校验协议
- 使用 `Ajv({ allErrors: true })`：收集全部校验错误，便于一次性反馈给模型。
- `ajv.validateSchema(jsonSchema)`：先校验 schema 本身的合法性。
- `ajv.compile(jsonSchema)`：生成运行时校验函数。
- 运行时错误格式：`${instancePath || 'root'}: ${e.message}`，多个错误以 `, ` 连接。

---

## 四、关键代码路径与文件引用

### 4.1 目标目录
| 文件 | 说明 |
|------|------|
| `src/tools/SyntheticOutputTool/SyntheticOutputTool.ts` | **核心实现**：基工具定义、动态创建、Ajv 校验、WeakMap 缓存。 |

### 4.2 调用方（上游注入与消费）
| 文件 | 作用 |
|------|------|
| `src/main.tsx` | CLI 入口：解析 `--json-schema`，调用 `createSyntheticOutputTool()` 注入 tools 数组；SDK init 时调用 `setInitJsonSchema()`。 |
| `src/cli/print.ts` | Headless/SDK 路径：从 `getInitJsonSchema()` 读取 schema，在 `getAllToolsForRepl()` / `runHeadless()` 中注入工具。 |
| `src/QueryEngine.ts` | 查询引擎：检测 tools 中是否包含 `StructuredOutput`，若存在则注册 `registerStructuredOutputEnforcement`；统计调用次数并实施重试上限。 |
| `src/utils/hooks/hookHelpers.ts` | Hook 辅助：提供 `createStructuredOutputTool()`（硬编码 schema）和 `registerStructuredOutputEnforcement()`。 |
| `src/utils/hooks/execAgentHook.ts` | Agent Hook 执行器：创建结构化输出子 Agent，过滤重复/冲突的 `StructuredOutput` 工具，消费其返回的 attachment。 |
| `src/coordinator/coordinatorMode.ts` | Coordinator 模式：将 `SYNTHETIC_OUTPUT_TOOL_NAME` 加入 `INTERNAL_WORKER_TOOLS` 与 `COORDINATOR_MODE_ALLOWED_TOOLS`。 |
| `src/tasks/LocalAgentTask/LocalAgentTask.tsx` | Agent 任务追踪：在生成活动预览时显式忽略 `StructuredOutput` 工具调用，避免内部工具污染用户可见摘要。 |

### 4.3 被调用方/基础设施（下游支撑）
| 文件 | 作用 |
|------|------|
| `src/Tool.ts` | `Tool` 类型、`ToolDef`、`buildTool`、`toolMatchesName`、`ToolInputJSONSchema` 定义。 |
| `src/tools.ts` | `getTools()` 中将 `SYNTHETIC_OUTPUT_TOOL_NAME` 放入 `specialTools` 集合，排除在常规过滤之外；导出 `SYNTHETIC_OUTPUT_TOOL_NAME`。 |
| `src/constants/tools.ts` | `ASYNC_AGENT_ALLOWED_TOOLS`、`COORDINATOR_MODE_ALLOWED_TOOLS` 包含 `SYNTHETIC_OUTPUT_TOOL_NAME`。 |
| `src/services/tools/toolExecution.ts` | 通用工具执行层：检测 `result.structured_output` 并生成 `attachment` 消息。 |
| `src/utils/attachments.ts` | 定义 `structured_output` attachment 类型；`getAttachments()` 不主动生成该 attachment（由 toolExecution 生成）。 |
| `src/utils/messages.ts` | `countToolCalls()`、`hasSuccessfulToolCall()` 被用于统计/检测 `StructuredOutput` 工具调用。 |
| `src/bootstrap/state.ts` | 全局状态 `STATE.initJsonSchema`；提供 `setInitJsonSchema()` / `getInitJsonSchema()` / `resetSdkInitState()`。 |
| `src/entrypoints/sdk/controlSchemas.ts` | SDK control message schema：定义 `initialize.jsonSchema`。 |
| `src/entrypoints/sdk/coreSchemas.ts` | SDK 输出 schema：定义 `result.structured_output` 与 `error_max_structured_output_retries`。 |

### 4.4 关键函数签名速查
```ts
// SyntheticOutputTool.ts
export const SYNTHETIC_OUTPUT_TOOL_NAME = 'StructuredOutput'
export function isSyntheticOutputToolEnabled(opts: { isNonInteractiveSession: boolean }): boolean
export function createSyntheticOutputTool(jsonSchema: Record<string, unknown>): CreateResult

// hookHelpers.ts
export function createStructuredOutputTool(): Tool
export function registerStructuredOutputEnforcement(setAppState: SetAppState, sessionId: string): void

// bootstrap/state.ts
export function setInitJsonSchema(schema: Record<string, unknown>): void
export function getInitJsonSchema(): Record<string, unknown> | null
```

---

## 五、依赖与外部交互

### 5.1 第三方依赖
| 包 | 用途 |
|----|------|
| `ajv` | JSON Schema 校验与编译。 |
| `zod/v4` | 基工具的 `inputSchema` / `outputSchema` 类型定义（动态创建后实际使用 `inputJSONSchema`）。 |

### 5.2 内部模块依赖图（精简）
```
SyntheticOutputTool.ts
    ├─> Tool.ts (buildTool, ToolDef, ToolInputJSONSchema)
    ├─> utils/errors.ts (TelemetrySafeError_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS)
    ├─> utils/lazySchema.ts
    ├─> utils/permissions/PermissionResult.ts
    ├─> utils/slowOperations.ts (jsonStringify)
    └─> ajv, zod

main.tsx
    ├─> SyntheticOutputTool.ts (createSyntheticOutputTool, isSyntheticOutputToolEnabled)
    └─> bootstrap/state.ts (setInitJsonSchema)

print.ts
    ├─> SyntheticOutputTool.ts (createSyntheticOutputTool)
    └─> bootstrap/state.ts (getInitJsonSchema)

QueryEngine.ts
    ├─> SyntheticOutputTool.ts (SYNTHETIC_OUTPUT_TOOL_NAME)
    └─> utils/hooks/hookHelpers.ts (registerStructuredOutputEnforcement)

toolExecution.ts
    └─> 消费 result.structured_output (约定字段，无显式 import)
```

### 5.3 与 Anthropic API 的交互
- `StructuredOutput` 作为普通 `tool` 定义传入 API（通过 `inputJSONSchema`）。
- 模型以 `tool_use` 块调用它，系统以 `tool_result` 块返回结果。
- 无原生 `response_format: {type: "json_object", schema: ...}` 依赖，完全通过工具调用协议实现结构化输出，兼容所有支持 function calling 的模型。

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### R1：Ajv 编译失败导致静默降级
- `createSyntheticOutputTool` 返回 `{error: string}` 时，调用方（`main.tsx`、`print.ts`）仅记录 telemetry event（`tengu_structured_output_failure`），**未向用户/调用方抛出错误或终止执行**。
- 结果：传入非法 schema 时，程序继续运行但无 `StructuredOutput` 工具，模型可能以普通文本回复，导致 SDK 调用方拿不到 `structured_output`。
- **建议**：在 headless/SDK 路径中将 schema 编译失败提升为显式错误（`error_during_execution` 或 SDK error），避免调用方预期落空。

#### R2：WeakMap 缓存的 key 稳定性
- 缓存以 `jsonSchema` 对象引用为 key。若调用方每次传入新对象（如 `JSON.parse` 新字符串），缓存失效，Ajv 重新编译。
- 在 CLI `--json-schema` 单次调用中影响小；但在 SDK 长连接或多轮 resume 中可能重复编译。
- **建议**：考虑对常见 schema 做内容哈希缓存（如 `stable-stringify` + Map），但需权衡内存泄漏风险。

#### R3：Agent Hook 中的工具去重逻辑过于粗暴
- `execAgentHook.ts` 中过滤掉所有 `SYNTHETIC_OUTPUT_TOOL_NAME` 工具，再注入自己的硬编码版本。
- 若父上下文已有一个与 hook 需求**兼容**的 `StructuredOutput` 工具（如同样 schema 为 `{ok, reason}`），仍会被替换，导致不必要的工具池变动。
- **建议**：增加 schema 兼容性检查，仅在冲突时替换。

#### R4：重试上限仅统计工具调用次数，不区分成功/失败
- `QueryEngine.ts` 中 `callsThisQuery >= maxRetries` 统计的是**总调用次数**（含成功调用）。
- 若模型在第一轮就成功调用，后续因其他原因继续对话，仍可能意外触发上限。
- **建议**：改为统计**连续失败次数**或**无效调用次数**。

#### R5：TelemetrySafeError 的命名与信息截断
- 错误信息被截断到 150 字符：`errors.slice(0, 150)`。
- 对于深层嵌套 schema（如数组内对象），截断后可能丢失关键路径信息，不利于模型自我修正。
- **建议**：保留前 N 条完整错误（如最多 3 条），而非简单字符串截断。

### 6.2 边界行为

#### B1：交互式 REPL 中不可用
- `isSyntheticOutputToolEnabled` 严格依赖 `isNonInteractiveSession`。
- 即使用户在 REPL 中通过 `/config` 或其他方式传入 schema，也不会注入该工具。
- 这是设计上的有意限制，避免 REPL 用户被强制要求调用内部工具。

#### B2：`maxResultSizeChars: 100_000` 对结构化输出的实际约束
- 该限制作用于 `mapToolResultToToolResultBlockParam` 的 `content` 字符串。
- 但 `structured_output` 数据通过 `attachment` 旁路传递，不受此字符上限直接影响。
- 真正约束结构化输出大小的是 API 的 tool result 预算（由 `query.ts` / `toolExecution.ts` 统一管控）。

#### B3：权限系统完全放行
- `checkPermissions` 恒返回 `allow`。
- 由于该工具是只读的（`isReadOnly: true`）且非开放世界（`isOpenWorld: false`），不会触发任何权限弹窗或自动模式分类器拦截。

### 6.3 改进建议

| 优先级 | 建议 | 预期收益 |
|--------|------|----------|
| P1 | **Schema 编译失败显式报错**：在 `main.tsx` 和 `print.ts` 中检测 `createSyntheticOutputTool` 返回的 `error`，向调用方抛出可识别的错误码。 | 避免静默失败，提升 SDK 可靠性。 |
| P2 | **优化重试计数逻辑**：在 `QueryEngine.ts` 中仅统计校验失败的 `StructuredOutput` 调用次数。 | 减少误触发，允许更多正常对话轮次。 |
| P3 | **增强 Ajv 错误反馈**：将 Ajv 错误按条目格式化（如 JSON 数组），而非拼接后截断字符串。 | 模型更容易根据错误信息修正输出。 |
| P4 | **考虑引入 schema 内容哈希缓存**：对频繁变化引用但内容相同的 schema 避免重复编译。 | 降低长会话/高频调用下的 CPU 开销。 |
| P5 | **增加测试覆盖**：当前无针对 `SyntheticOutputTool` 的单元测试。建议补充：合法/非法 schema 创建、Ajv 校验失败路径、WeakMap 缓存命中、Hook 集成路径。 | 提升可维护性，防止回归。 |

---

## 七、附录：无专门测试文件说明

经全面检索（`find` + `grep` 覆盖 `*.test.ts`、`*.test.tsx`、`*.spec.ts`、`*.spec.tsx`），**项目内不存在专门针对 `SyntheticOutputTool` 的测试文件**。该工具的行为主要通过以下间接路径被覆盖：
- `QueryEngine.ts` 的集成测试（若有）
- `toolExecution.ts` 的通用工具执行测试
- SDK end-to-end 测试（通过 `--json-schema` 或 `jsonSchema` init 参数）

因此，任何对 `SyntheticOutputTool.ts` 的修改都建议配合新增单元测试，以降低回归风险。
