# 研究报告：src/services/toolUseSummary

> 研究范围：代码、脚本、配置、测试及必要实现上下文  
> 研究对象：`src/services/toolUseSummary/toolUseSummaryGenerator.ts` 及其上下游调用链  
> 生成时间：2026-04-01

---

## 1. 场景与职责

### 1.1 业务场景

`src/services/toolUseSummary` 目录仅包含一个核心文件 `toolUseSummaryGenerator.ts`，其职责是**为每一批次已完成的工具调用生成人类可读的摘要标签**。该摘要主要用于：

1. **SDK / Headless 模式进度展示**：当 Claude Code 以 SDK 模式运行时，向客户端提供高层次的进度更新，让用户了解模型刚刚执行了哪些工具。该消息通过 `QueryEngine.ts` 透传给 SDK 消费者。
2. **会话历史可视化**：在支持 `tool_use_summary` 消息类型的消费端，以单行标签形式展示工具批次结果（设计约束为约 30 字符截断，类似 git commit subject）。

### 1.2 核心职责

- 接收一批 `tool_use` + `tool_result` 对（名称、输入、输出）。
- 调用轻量级模型（默认 Haiku，通过 `queryHaiku`）生成一句过去时的短标签。
- 将生成结果包装为 `ToolUseSummaryMessage` 消息，供 `queryLoop` 在下一回合开始时 `yield` 出去。
- 对失败做**静默降级**：任何异常只记录错误日志，不阻塞主流程。

### 1.3 明确不承担的职责

- **单工具摘要**：各工具自身的 `getToolUseSummary(input)` 方法（定义在 `src/Tool.ts:539`）负责为单个工具调用提供简短描述，用于 UI spinner、权限对话框等场景。该能力与 `src/services/toolUseSummary` 目录无关。
- **Streamlined 模式聚合**：`src/utils/streamlinedTransform.ts` 独立实现了一套基于规则的工具分类计数逻辑（Searches/Reads/Writes/Commands/Other），生成 `streamlined_tool_use_summary` 消息。这与 AI 驱动的 `tool_use_summary` 是两条并行的摘要通道。

---

## 2. 功能点目的

### 2.1 `generateToolUseSummary` — AI 驱动的批量摘要生成

**目的**：将一组 `tool_use` + `tool_result` 转换为一句人类可读的过去时短标签。

**触发条件**（`src/query.ts:1415-1419`）：
- `config.gates.emitToolUseSummaries === true`（由环境变量 `CLAUDE_CODE_EMIT_TOOL_USE_SUMMARIES` 控制）
- 当前回合有工具调用完成 (`toolUseBlocks.length > 0`)
- 会话未被中断 (`!toolUseContext.abortController.signal.aborted`)
- **非子 Agent 执行** (`!toolUseContext.agentId`) — 注释明确说明 "subagents don't surface in mobile UI — skip the Haiku call"

**输入参数**（`GenerateToolUseSummaryParams`）：
| 字段 | 类型 | 说明 |
|------|------|------|
| `tools` | `ToolInfo[]` | 每个元素包含 `name`（工具名）、`input`（输入参数）、`output`（执行结果） |
| `signal` | `AbortSignal` | 用于取消 Haiku 请求 |
| `isNonInteractiveSession` | `boolean` | 透传给 `queryHaiku` 的 options |
| `lastAssistantText` | `string \| undefined` | 上一回合 assistant 的最后一条 text block，用于给 Haiku 提供用户意图上下文 |

### 2.2 `createToolUseSummaryMessage` — SDK 消息包装

**目的**：将生成的摘要字符串包装成标准化的 `ToolUseSummaryMessage`，包含 `precedingToolUseIds` 以便消费者知道该摘要对应哪一批工具调用。

**消息结构**（`src/utils/messages.ts:5109-5115`）：
```typescript
{
  type: 'tool_use_summary',
  summary: string,
  precedingToolUseIds: string[],
  uuid: string,        // randomUUID()
  timestamp: string,   // ISO 8601
}
```

---

## 3. 具体技术实现（关键流程/数据结构/协议/命令）

### 3.1 核心文件结构

```
src/services/toolUseSummary/
└── toolUseSummaryGenerator.ts   (112 行，唯一文件)
```

### 3.2 关键数据类型

```typescript
// toolUseSummaryGenerator.ts:26-37
type ToolInfo = {
  name: string
  input: unknown
  output: unknown
}

export type GenerateToolUseSummaryParams = {
  tools: ToolInfo[]
  signal: AbortSignal
  isNonInteractiveSession: boolean
  lastAssistantText?: string
}
```

### 3.3 摘要生成流程

```
┌─────────────────────────────────────────────────────────────────┐
│  queryLoop 工具批次执行完毕 (query.ts:1409)                     │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│  条件检查 (query.ts:1415-1419)                                  │
│  - emitToolUseSummaries === true                                │
│  - toolUseBlocks.length > 0                                     │
│  - !aborted                                                     │
│  - !agentId                                                     │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│  构建 toolInfoForSummary (query.ts:1436-1466)                   │
│  - 提取 lastAssistantMessage 的最后 text block                  │
│  - 遍历 toolUseBlocks，按 tool_use_id 匹配 tool_result          │
│  - 收集 { name, input, output }                                 │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│  generateToolUseSummary()                                       │
│  ├── 空工具列表检查: 直接返回 null (toolUseSummaryGenerator.ts:51-53)
│  ├── 构建 prompt:                                               │
│  │   System: TOOL_USE_SUMMARY_SYSTEM_PROMPT                     │
│  │   User: "User's intent: ...\n\nTools completed:\n\n...\n\nLabel:"
│  ├── 调用 queryHaiku()                                          │
│  │   - model: getSmallFastModel() (默认 Haiku)                  │
│  │   - thinking: disabled                                       │
│  │   - enablePromptCaching: true                                │
│  │   - querySource: 'tool_use_summary_generation'               │
│  └── 提取 response 中的 text 块并 trim                          │
│      返回 summary 字符串或 null                                 │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│  包装为 ToolUseSummaryMessage (query.ts:1475-1480)              │
│  createToolUseSummaryMessage(summary, toolUseIds)               │
│  └── { type: 'tool_use_summary', summary, precedingToolUseIds } │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│  存入 State.pendingToolUseSummary (query.ts:1722)               │
│  随 State 进入下一次 queryLoop 迭代                             │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│  下一次迭代开头 yield (query.ts:1055-1060)                      │
│  await pendingToolUseSummary; if (summary) yield summary;       │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│  QueryEngine.ts headless 模式透传 (QueryEngine.ts:959-968)      │
│  转换为 SDK schema 并 yield 给外部消费者                        │
└─────────────────────────────────────────────────────────────────┘
```

### 3.4 Prompt 工程细节

**System Prompt**（`toolUseSummaryGenerator.ts:15-24`）：
```text
Write a short summary label describing what these tool calls accomplished.
It appears as a single-line row in a mobile app and truncates around 30 characters,
so think git-commit-subject, not sentence.

Keep the verb in past tense and the most distinctive noun.
Drop articles, connectors, and long location context first.

Examples:
- Searched in auth/
- Fixed NPE in UserService
- Created signup endpoint
- Read config.json
- Ran failing tests
```

**User Prompt 结构**：
```text
User's intent (from assistant's last message): {lastAssistantText.slice(0, 200)}

Tools completed:

Tool: {name}
Input: {truncateJson(input, 300)}
Output: {truncateJson(output, 300)}

...

Label:
```

### 3.5 异步时序设计：隐藏延迟

`query.ts` 的 `queryLoop` 是一个 `while (true)` 的异步生成器。`pendingToolUseSummary` 的流转机制如下：

1. **设置**：在工具执行完成后的回合末尾，`nextPendingToolUseSummary` 被赋值为 `generateToolUseSummary()` 返回的 Promise，随后存入 `State.pendingToolUseSummary`（`query.ts:1722`）。
2. **消费**：在下一次循环迭代的开头（即模型开始流式响应之前），如果 `pendingToolUseSummary` 存在，则 `await` 它并 `yield` 结果（`query.ts:1055-1060`）。
3. **透传**：`src/QueryEngine.ts:959-968` 在 headless 模式下遇到 `tool_use_summary` 消息时，将其转换为 SDK 格式并 `yield` 出去：
   ```typescript
   case 'tool_use_summary':
     yield {
       type: 'tool_use_summary' as const,
       summary: message.summary,
       preceding_tool_use_ids: message.precedingToolUseIds,
       session_id: getSessionId(),
       uuid: message.uuid,
     }
   ```

**设计意图**：Haiku 调用约需 1 秒，而主模型流式响应通常需 5-30 秒。通过将摘要生成与下一次模型调用**并行化**，Haiku 的延迟被主模型响应时间所掩盖，对用户体验几乎无影响。

### 3.6 数据截断策略

`truncateJson(value, maxLength)`（`toolUseSummaryGenerator.ts:102-111`）：
- 使用 `jsonStringify(value)` 序列化输入/输出。
- 若长度超过 `maxLength`（固定 300），则截断为 `str.slice(0, maxLength - 3) + '...'`。
- 序列化失败时返回 `'[unable to serialize]'`。

该截断发生在 Prompt 构建阶段，目的是控制发送给 Haiku 的 token 数量，避免大工具结果（如长文件读取、大量 grep 结果）撑爆轻量级模型的上下文窗口。

---

## 4. 关键代码路径与文件引用

### 4.1 本目录及直接相关文件

| 文件路径 | 职责 | 关键导出 |
|----------|------|----------|
| `src/services/toolUseSummary/toolUseSummaryGenerator.ts` | 批量摘要生成器 | `generateToolUseSummary`, `GenerateToolUseSummaryParams` |
| `src/utils/messages.ts:5105-5116` | 消息工厂 | `createToolUseSummaryMessage` |
| `src/query.ts` | 触发、流转、状态管理 | `State.pendingToolUseSummary`, 调用 `generateToolUseSummary` |
| `src/query/config.ts:29-45` | 功能开关快照 | `buildQueryConfig()`, `emitToolUseSummaries` |

### 4.2 下游被调用方

| 文件路径 | 职责 | 关键代码位置 |
|----------|------|--------------|
| `src/query.ts:1410-1482` | 触发摘要生成 | 工具批次完成后构建 `toolInfoForSummary` 并调用 `generateToolUseSummary` |
| `src/query.ts:1054-1060` | 消费并 yield 摘要 | `await pendingToolUseSummary` 后 `yield summary` |
| `src/QueryEngine.ts:959-968` | Headless 模式透传 | `case 'tool_use_summary': yield { ... }` |
| `src/query/stopHooks.ts:65-80` | 类型兼容 | `handleStopHooks` 的生成器类型包含 `ToolUseSummaryMessage` |
| `src/tools/AgentTool/runAgent.ts:220-225` | 类型兼容 | `QueryMessage` 联合类型包含 `ToolUseSummaryMessage` |

### 4.3 上游依赖方

| 文件路径 | 职责 | 关键代码位置 |
|----------|------|--------------|
| `src/services/api/claude.ts:3241-3291` | 轻量级模型调用 | `queryHaiku()` 函数，使用 `getSmallFastModel()` |
| `src/utils/model/model.ts:36-38` | 模型选择 | `getSmallFastModel()` 默认返回 Haiku |
| `src/utils/slowOperations.ts` | JSON 序列化 | `jsonStringify()` 被 `truncateJson` 调用 |
| `src/utils/systemPromptType.ts` | Prompt 类型 | `asSystemPrompt()` |
| `src/constants/errorIds.ts:15` | 错误码 | `E_TOOL_USE_SUMMARY_GENERATION_FAILED = 344` |

### 4.4 忽略/过滤 `tool_use_summary` 的节点

| 文件路径 | 行为 | 原因 |
|----------|------|------|
| `src/utils/messages.ts:2959-2961` | `if (message.type === 'tool_use_summary') return` | Stream 处理中忽略，该消息仅用于 SDK |
| `src/remote/sdkMessageAdapter.ts:258-261` | `return { type: 'ignored' }` | REPL 远程适配器中忽略，不渲染到终端 |
| `src/cli/print.ts:907` | 过滤 `streamlined_tool_use_summary` | CLI 打印层不显示 streamlined 摘要（注意：不是 `tool_use_summary`，但属于同一设计哲学） |

---

## 5. 依赖与外部交互

### 5.1 运行时依赖

```
toolUseSummaryGenerator.ts
├── queryHaiku()              ← src/services/api/claude.ts
│   └── queryModelWithoutStreaming()
│       └── getSmallFastModel()  ← src/utils/model/model.ts (默认 Haiku)
├── asSystemPrompt()          ← src/utils/systemPromptType.ts
├── jsonStringify()           ← src/utils/slowOperations.ts
├── toError()                 ← src/utils/errors.ts
├── logError()                ← src/utils/log.ts
└── E_TOOL_USE_SUMMARY_GENERATION_FAILED ← src/constants/errorIds.ts
```

### 5.2 配置与环境变量

| 环境变量 | 用途 | 默认值 |
|---------|------|--------|
| `CLAUDE_CODE_EMIT_TOOL_USE_SUMMARIES` | 启用 `tool_use_summary` 生成 | `false` |
| `ANTHROPIC_SMALL_FAST_MODEL` | 覆盖 `queryHaiku` 使用的轻量级模型 | 未设置时使用默认 Haiku |
| `DISABLE_PROMPT_CACHING_HAIKU` | 若为 truthy，对 Haiku 禁用 prompt caching | 未设置时启用 caching |

### 5.3 协议与 Schema

SDK 对外暴露的消息 schema 定义在 `src/entrypoints/sdk/coreSchemas.ts`：

```typescript
// coreSchemas.ts:1769-1777
export const SDKToolUseSummaryMessageSchema = lazySchema(() =>
  z.object({
    type: z.literal('tool_use_summary'),
    summary: z.string(),
    preceding_tool_use_ids: z.array(z.string()),
    uuid: UUIDPlaceholder(),
    session_id: z.string(),
  }),
)
```

该 schema 被纳入 `SDKMessageSchema` 的 union 中，供 SDK 消费者类型安全地消费。

### 5.4 与 `streamlined_tool_use_summary` 的关系

`src/utils/streamlinedTransform.ts` 实现了一套**不依赖 AI** 的摘要通道：
- 基于规则统计工具类型数量（Search/Read/Write/Command/Other）。
- 生成格式如 `"Read 2 files, wrote 1 file"` 的 `streamlined_tool_use_summary` 消息。
- 该通道与 `tool_use_summary` 是**并行存在**的，服务于不同的消费端（streamlined 可能用于更紧凑的 UI 或 CLI）。

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### R1: 静默失败导致可观测性不足
`generateToolUseSummary` 在 catch 块中仅调用 `logError(err)` 并返回 `null`（`toolUseSummaryGenerator.ts:90-96`）。没有结构化日志事件（`logEvent`），也没有 metrics，导致生产环境中难以统计摘要生成失败率或分析失败原因。

#### R2: Prompt 截断可能丢失关键上下文
`truncateJson` 对输入和输出各截断到 300 字符。对于输出巨大的工具（如 `GlobTool` 返回大量路径、`GrepTool` 返回大量匹配），Haiku 可能只看到 `"..."`，生成的摘要可能与实际结果偏差较大。

#### R3: 子 Agent 完全跳过摘要
`!toolUseContext.agentId` 的硬性排除意味着所有子 Agent 执行的工具批次都不会产生摘要。如果未来移动端 UI 需要展示嵌套 Agent 的进度，该设计将成为瓶颈。

#### R4: 环境变量开关无动态切换能力
`emitToolUseSummaries` 在 `query()` 入口通过 `buildQueryConfig()` 快照一次（`query.ts:295`）。会话期间无法动态开启或关闭，必须重启进程。

#### R5: 无测试覆盖
在项目代码库中未找到针对 `toolUseSummaryGenerator.ts` 或 `createToolUseSummaryMessage` 的单元测试、集成测试或快照测试。

### 6.2 边界行为

| 边界条件 | 行为 |
|----------|------|
| `tools.length === 0` | 立即返回 `null`，不调用 Haiku |
| `signal.aborted` | `queryHaiku` 内部可能抛出 `AbortError`，被 catch 后返回 `null` |
| `summary` 为空字符串 | `return summary \|\| null`，即返回 `null` |
| `jsonStringify` 失败 | `truncateJson` 返回 `'[unable to serialize]'`，继续生成 prompt |
| 工具结果无对应 `tool_result` | `output` 设为 `null`（`query.ts:1462-1464`） |

### 6.3 改进建议

#### S1: 添加结构化遥测
当前没有针对摘要生成成功/失败的结构化日志事件。建议添加：

```typescript
logEvent('tengu_tool_use_summary_generated', {
  toolCount: tools.length,
  summaryLength: summary.length,
  hasLastAssistantText: !!lastAssistantText,
})
```

以及失败事件：

```typescript
logEvent('tengu_tool_use_summary_failed', {
  toolCount: tools.length,
  errorId: E_TOOL_USE_SUMMARY_GENERATION_FAILED,
})
```

#### S2: 智能截断策略
对于输出过大的工具，可在截断前做一层**语义摘要**（例如：
- `GlobTool` 输出：保留前 5 个路径 + `... and N more`
- `GrepTool` 输出：保留匹配行数 + 前 2 个匹配片段
），而不是直接 JSON 截断为 `"..."`。

#### S3: 支持子 Agent 摘要（可选）
如果产品需要，可将 `!toolUseContext.agentId` 的排除改为由调用方（如 `query.ts`）通过配置控制，或在子 Agent 内部也生成摘要但由父 Agent 决定是否向上透传。

#### S4: 增加单元测试
建议为 `toolUseSummaryGenerator.ts` 添加测试：
- 正常输入下的 prompt 构建断言。
- `truncateJson` 的边界测试（刚好 300 字符、超过 300 字符、循环引用对象）。
- 空工具列表、异常 `queryHaiku`、空字符串返回等降级路径。

#### S5: 考虑缓存重复摘要
对于相同工具名 + 相同输入的重复调用，可考虑在应用层做轻量级 LRU 缓存，减少不必要的 Haiku 调用和成本。

---

## 7. 附录

### 7.1 相关常量

| 常量 | 值 | 位置 |
|------|-----|------|
| `E_TOOL_USE_SUMMARY_GENERATION_FAILED` | `344` | `src/constants/errorIds.ts:15` |
| `TOOL_SUMMARY_MAX_LENGTH` | `50` | `src/constants/toolLimits.ts:56`（注意：这是 `getToolUseSummary()` 的单工具限制，不是 AI 批量摘要的限制） |

### 7.2 环境变量汇总

| 环境变量 | 用途 | 默认值 |
|---------|------|--------|
| `CLAUDE_CODE_EMIT_TOOL_USE_SUMMARIES` | 启用 `tool_use_summary` 生成 | `false` |
| `ANTHROPIC_SMALL_FAST_MODEL` | 覆盖 `queryHaiku` 使用的轻量级模型 | 未设置时使用默认 Haiku |
| `DISABLE_PROMPT_CACHING_HAIKU` | 对 Haiku 禁用 prompt caching | 未设置时启用 caching |

### 7.3 文件变更历史（基于代码注释与结构推断）

| 时间 | 变更 | 文件 |
|------|------|------|
| 2024 | 初始实现 | `toolUseSummaryGenerator.ts` 创建 |
| 2024 | 添加环境变量开关 | `src/query/config.ts` 引入 `emitToolUseSummaries` |
| 2024+ | Prompt Caching | `queryHaiku` 调用中设置 `enablePromptCaching: true` |
| 2024+ | 子 Agent 排除 | `query.ts:1419` 添加 `!toolUseContext.agentId` 条件 |
