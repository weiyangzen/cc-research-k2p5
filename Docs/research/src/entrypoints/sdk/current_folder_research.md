# 研究文档：src/entrypoints/sdk

> 研究范围：代码、脚本、配置、测试及必要实现上下文。  
> 生成时间：2026-03-31  
> 执行器：kimi (k2p5)

---

## 1. 场景与职责

`src/entrypoints/sdk` 是 Claude Code CLI 的 **SDK 类型与协议定义入口**，承担以下核心职责：

1. **消息协议契约**：以 Zod Schema 形式定义 CLI 与外部 SDK 消费者（如 Python SDK、VS Code 扩展、远程 CCR 桥接）之间的所有可序列化消息类型。  
2. **控制协议契约**：定义 SDK 实现方与 CLI 进程之间的控制平面协议（`control_request` / `control_response`），用于权限申请、模型切换、MCP 管理、Hook 回调等。  
3. **类型统一入口**：通过 `coreTypes.ts` 与上层 `agentSdkTypes.ts` 将 Schema 映射为 TypeScript 类型，供整个仓库（bridge、transport、remote、permission、hooks 等）消费。  
4. **Hook 事件枚举**：集中维护 `HOOK_EVENTS`、`EXIT_REASONS` 等运行时常量，作为 Hook 系统与 SDK 事件系统的唯一可信来源。

简言之，该目录是 **"CLI 对外协议的事实标准（Schema）"**，任何跨进程、跨语言的集成均依赖此处定义的契约。

---

## 2. 功能点目的

### 2.1 coreSchemas.ts — 可序列化核心数据类型

- **目的**：为所有需要在 CLI ↔ SDK 之间通过网络或 stdio 传输的数据结构提供 Zod Schema。  
- **覆盖范围**：
  - 消息类型：`SDKUserMessage`、`SDKAssistantMessage`、`SDKResultMessage`、`SDKSystemMessage`、`SDKPartialAssistantMessage`（stream_event）、`SDKCompactBoundaryMessage`、`SDKStatusMessage`、`SDKPostTurnSummaryMessage` 等 20+ 种消息子类型。
  - 配置类型：`McpStdioServerConfig`、`McpSSEServerConfig`、`McpHttpServerConfig`、`McpSdkServerConfig`、`AgentDefinition`、`ModelInfo`、`AccountInfo` 等。
  - 权限类型：`PermissionUpdate`、`PermissionResult`、`PermissionMode`、`PermissionDecisionClassification`。
  - Hook 类型：`BaseHookInput` 及 20+ 种事件专属输入（`PreToolUseHookInput`、`PostToolUseHookInput`、`SessionStartHookInput`、`ElicitationHookInput` 等），以及同步/异步 Hook 输出 Schema（`SyncHookJSONOutput`、`AsyncHookJSONOutput`）。
  - 会话元数据：`SDKSessionInfo`（用于 `listSessions` / `getSessionInfo`）。
  - 其他：`RewindFilesResult`、`FastModeState`、`SettingSource`、`SdkPluginConfig`。

### 2.2 controlSchemas.ts — 控制协议类型

- **目的**：定义 SDK 消费者向 CLI 发送控制请求以及 CLI 向 SDK 消费者发送控制响应的完整协议。  
- **覆盖范围**：
  - **请求子类型**：`initialize`、`interrupt`、`can_use_tool`（权限申请）、`set_permission_mode`、`set_model`、`set_max_thinking_tokens`、`mcp_status`、`get_context_usage`、`rewind_files`、`cancel_async_message`、`seed_read_state`、`mcp_message`、`mcp_set_servers`、`reload_plugins`、`mcp_reconnect`、`mcp_toggle`、`stop_task`、`apply_flag_settings`、`get_settings`、`elicitation`、`hook_callback`。
  - **响应包装**：`SDKControlResponseSchema`（success / error 联合）、`SDKControlCancelRequestSchema`。
  - **聚合消息**：`StdoutMessageSchema`（CLI 输出侧允许的消息联合）、`StdinMessageSchema`（CLI 输入侧允许的消息联合）。

### 2.3 coreTypes.ts — 类型与常量入口

- **目的**：
  - 重新导出生成类型（`./coreTypes.generated.js`）与沙箱类型（`../sandboxTypes.js`）。
  - 提供运行时可直接引用的常量数组：`HOOK_EVENTS`、`EXIT_REASONS`。
- **注意**：文件顶部明确说明类型由 `coreSchemas.ts` 经 `bun scripts/generate-sdk-types.ts` 生成，修改流程为 "先改 Schema，再跑生成脚本"。

---

## 3. 具体技术实现

### 3.1 Schema 构造模式：lazySchema

所有 Schema 均通过 `src/utils/lazySchema.ts` 包装：

```ts
export function lazySchema<T>(factory: () => T): () => T {
  let cached: T | undefined
  return () => (cached ??= factory())
}
```

**设计意图**：
- 将 Zod Schema 的构建从模块加载时延迟到首次访问时，避免模块初始化阶段的循环依赖与性能开销。
- 所有导出均为 `() => ZodSchema` 形式的工厂函数，调用方按需实例化。

### 3.2 外部类型占位符（Placeholder）

`coreSchemas.ts` 中大量使用 `z.unknown()` 作为占位符，配合生成脚本中的 `TypeOverrideMap` 输出正确的 TS 类型引用：

| 占位符 | 实际对应类型 |
|--------|-------------|
| `APIUserMessagePlaceholder` | `@anthropic-ai/sdk` 的 `APIUserMessage` |
| `APIAssistantMessagePlaceholder` | `APIAssistantMessage` |
| `RawMessageStreamEventPlaceholder` | `RawMessageStreamEvent` |
| `NonNullableUsagePlaceholder` | `NonNullableUsage`（映射类型） |
| `UUIDPlaceholder` | `crypto` 的 `UUID`（实际用 `z.string()`） |
| `JSONRPCMessagePlaceholder` | `@modelcontextprotocol/sdk` 的 `JSONRPCMessage` |

**技术意义**：允许在 Zod Schema 层面完整描述消息结构，同时不引入重型外部依赖到 SDK 类型入口；生成脚本负责把 `unknown` 替换为精确的类型注解。

### 3.3 消息类型联合（Discriminated Union）

`SDKMessageSchema` 是一个巨大的 `z.union([...])`，包含 20+ 种消息子类型。各子类型通过 `type` 字段（以及部分通过 `subtype`）进行区分：

- `type: 'user'` → `SDKUserMessage`
- `type: 'assistant'` → `SDKAssistantMessage`
- `type: 'system'` + `subtype: 'init'` → `SDKSystemMessage`
- `type: 'system'` + `subtype: 'compact_boundary'` → `SDKCompactBoundaryMessage`
- `type: 'stream_event'` → `SDKPartialAssistantMessage`
- `type: 'result'` → `SDKResultMessage`（success / error 子联合）
- `type: 'tool_progress'` / `auth_status` / `rate_limit_event` / `prompt_suggestion` 等

**关键设计**：`SDKUserMessageReplaySchema` 与 `SDKUserMessageSchema` 共享内容结构但额外要求 `isReplay: true` 与必填 `uuid`/`session_id`，用于会话恢复时的消息重放。

### 3.4 控制协议请求/响应流程

控制协议采用 **请求-响应-取消** 三元模型：

1. **请求**：`{ type: 'control_request', request_id: string, request: <InnerRequest> }`
2. **成功响应**：`{ type: 'control_response', response: { subtype: 'success', request_id: string, response?: object } }`
3. **错误响应**：`{ type: 'control_response', response: { subtype: 'error', request_id: string, error: string, pending_permission_requests?: ... } }`
4. **取消请求**：`{ type: 'control_cancel_request', request_id: string }`

**典型交互示例**（`can_use_tool`）：
- CLI 向 SDK 消费者发送 `control_request`，subtype 为 `can_use_tool`，携带 `tool_name`、`input`、`tool_use_id`。
- SDK 消费者弹出权限对话框，用户选择后返回 `control_response`（success 或 error）。
- 若用户在 SDK 侧取消，或 CLI 侧通过 Hook 提前决策，则发送 `control_cancel_request` 使对端放弃等待。

该流程在 `src/cli/structuredIO.ts` 的 `StructuredIO` 类中被完整实现（`sendRequest` / `injectControlResponse` / `createCanUseTool`）。

### 3.5 Hook 输入/输出协议

Hook 系统支持 **25 种事件**（`HOOK_EVENTS` 常量数组），分为：

- **工具生命周期**：`PreToolUse`、`PostToolUse`、`PostToolUseFailure`、`PermissionRequest`、`PermissionDenied`
- **会话生命周期**：`SessionStart`、`SessionEnd`、`Setup`、`Stop`、`StopFailure`
- **子代理生命周期**：`SubagentStart`、`SubagentStop`
- **压缩/上下文**：`PreCompact`、`PostCompact`
- **任务/队友**：`TaskCreated`、`TaskCompleted`、`TeammateIdle`
- **MCP/用户交互**：`Elicitation`、`ElicitationResult`
- **配置/文件/工作区**：`ConfigChange`、`InstructionsLoaded`、`WorktreeCreate`、`WorktreeRemove`、`CwdChanged`、`FileChanged`
- **其他**：`Notification`、`UserPromptSubmit`

所有 Hook 输入共享 `BaseHookInput`（`session_id`、`transcript_path`、`cwd`、`permission_mode`、`agent_id`、`agent_type`），再通过 `.and()` 组合事件专属字段。

Hook 输出分为：
- **同步输出**（`SyncHookJSONOutputSchema`）：可携带 `continue`、`suppressOutput`、`stopReason`、`decision`、`systemMessage`、`reason` 及事件专属字段（如 `PreToolUse` 的 `permissionDecision`、`updatedInput`）。
- **异步输出**（`AsyncHookJSONOutputSchema`）：仅 `{ async: true, asyncTimeout?: number }`，表示 Hook 将在后台异步完成。

### 3.6 权限模式（PermissionMode）

`PermissionModeSchema` 定义 5 种模式：

| 模式 | 语义 |
|------|------|
| `default` | 标准行为，危险操作弹窗确认 |
| `acceptEdits` | 自动接受文件编辑操作 |
| `bypassPermissions` | 绕过所有权限检查（需 `allowDangerouslySkipPermissions`） |
| `plan` | 规划模式，不实际执行工具 |
| `dontAsk` | 不弹窗，未预批准则直接拒绝 |

该 Schema 在 `src/utils/teammateMailbox.ts` 的 `PlanApprovalResponseMessageSchema` 中被直接引用，说明权限模式已渗透到多代理（swarm）通信协议中。

---

## 4. 关键代码路径与文件引用

### 4.1 本目录文件清单

| 文件 | 行数 | 核心职责 |
|------|------|----------|
| `coreSchemas.ts` | ~1890 | 所有可序列化 SDK 数据类型的 Zod Schema |
| `controlSchemas.ts` | ~663 | 控制协议（request/response/cancel）的 Zod Schema |
| `coreTypes.ts` | ~62 | 类型重新导出与运行时常量（`HOOK_EVENTS`、`EXIT_REASONS`） |

### 4.2 直接引用本目录 Schema/类型的文件（按模块分组）

#### Bridge / Remote Control
- `src/bridge/replBridge.ts` — `SDKControlRequest`、`SDKControlResponse`（控制消息收发）
- `src/bridge/remoteBridgeCore.ts` — 同上
- `src/bridge/bridgeMessaging.ts` — `SDKControlRequest`、`SDKControlResponse`、`SDKResultSuccess`
- `src/bridge/replBridgeTransport.ts` — `StdoutMessage`
- `src/bridge/initReplBridge.ts` — `SDKControlResponse`

#### CLI / Transport / IO
- `src/cli/structuredIO.ts` — `SDKControlElicitationResponseSchema`、`StdoutMessage`、`StdinMessage`、`SDKControlRequest`、`SDKControlResponse`
- `src/cli/print.ts` — `SDKStatus`、`ModelInfo`、`SDKMessage`、`SDKUserMessage`、`SDKUserMessageReplay`、`PermissionResult`、`McpServerConfigForProcessTransport`、`McpServerStatus`、`RewindFilesResult`、`StdoutMessage`、`SDKControlInitializeRequest`、`SDKControlInitializeResponse`、`SDKControlRequest`、`SDKControlResponse`、`SDKControlMcpSetServersResponse`、`SDKControlReloadPluginsResponse`
- `src/cli/transports/WebSocketTransport.ts` — `StdoutMessage`
- `src/cli/transports/ccrClient.ts` — `SDKPartialAssistantMessage`、`StdoutMessage`
- `src/cli/transports/SSETransport.ts` — `StdoutMessage`
- `src/cli/transports/HybridTransport.ts` — `StdoutMessage`
- `src/cli/remoteIO.ts` — `StdoutMessage`

#### Remote / Direct Connect
- `src/remote/remotePermissionBridge.ts` — `SDKControlPermissionRequest`
- `src/remote/SessionsWebSocket.ts` — `SDKMessage`、`SDKControlCancelRequest`、`SDKControlRequest`、`SDKControlRequestInner`、`SDKControlResponse`
- `src/remote/RemoteSessionManager.ts` — `SDKMessage`、`SDKControlCancelRequest`、`SDKControlPermissionRequest`、`SDKControlRequest`、`SDKControlResponse`
- `src/server/directConnectManager.ts` — `SDKMessage`、`SDKControlPermissionRequest`、`StdoutMessage`
- `src/remote/sdkMessageAdapter.ts` — 通过 `agentSdkTypes.js` 间接消费大量 SDK 消息类型

#### Utils / Hooks / Permissions
- `src/utils/teammateMailbox.ts` — `PermissionModeSchema`
- `src/utils/hooks/hookEvents.ts` — `HOOK_EVENTS`（运行时常量）
- `src/utils/permissions/PermissionPromptToolResultSchema.ts` — 注释说明其 `decisionClassificationField` 与 `PermissionDecisionClassificationSchema` 保持一致
- `src/utils/streamlinedTransform.ts` — `SDKAssistantMessage`、`StdoutMessage`
- `src/utils/sdkEventQueue.ts` — 定义与 `SDKTaskStartedMessageSchema` / `SDKTaskProgressMessageSchema` 等结构同形的本地事件类型

#### Services / State
- `src/services/api/emptyUsage.ts` — `NonNullableUsage`（来自 `sdkUtilityTypes.js`）
- `src/services/api/logging.ts` — 同上
- `src/hooks/useReplBridge.tsx` — `PermissionMode`、`SDKMessage`、`SDKControlResponse`
- `src/bootstrap/state.ts` — `HookEvent`、`ModelUsage`（来自 `agentSdkTypes.js`）
- `src/schemas/hooks.ts` — `HOOK_EVENTS`、`HookEvent`

### 4.3 上层入口：agentSdkTypes.ts

`src/entrypoints/agentSdkTypes.ts` 是 **公共 SDK API 的顶层入口**，其职责为：
- 从 `./sdk/controlTypes.js` 导出 `SDKControlRequest`、`SDKControlResponse`（标记 `@alpha`）
- 从 `./sdk/coreTypes.js` 导出所有核心类型
- 从 `./sdk/runtimeTypes.js` 导出运行时类型（回调、接口）
- 声明若干未在仓库内实现的 SDK 函数桩（`query`、`unstable_v2_createSession`、`unstable_v2_prompt`、`listSessions`、`getSessionMessages` 等），这些函数在真正的 Agent SDK 包中实现

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 依赖 | 用途 |
|------|------|
| `zod/v4` | 所有 Schema 的构建基础 |
| `src/utils/lazySchema.ts` | 延迟初始化工厂，避免模块加载时循环依赖 |

### 5.2 外部依赖（通过 Placeholder 间接引用）

| 依赖包 | 被引用类型 | 说明 |
|--------|-----------|------|
| `@anthropic-ai/sdk` | `APIUserMessage`、`APIAssistantMessage`、`RawMessageStreamEvent` | 消息内容直接透传 Anthropic SDK 类型 |
| `@modelcontextprotocol/sdk` | `JSONRPCMessage` | MCP 服务器通信的 JSON-RPC 消息 |
| `crypto` (Node.js) | `UUID` | 消息唯一标识 |

### 5.3 生成脚本依赖

- `scripts/generate-sdk-types.ts`（被注释引用，但当前工作目录中未找到该文件）负责将 `coreSchemas.ts` 中的 Zod Schema 转换为 `coreTypes.generated.ts` 中的 TypeScript 类型。
- 类似地，`runtimeTypes.ts`、`sdkUtilityTypes.ts`、`settingsTypes.generated.ts`、`toolTypes.js` 等文件在当前源码树中不存在，推测由构建流程或外部 SDK 包提供。

### 5.4 运行时交互方

| 交互方 | 协议方向 | 说明 |
|--------|---------|------|
| Python SDK / VS Code 扩展 | stdin/stdout NDJSON | 通过 `StructuredIO` 读写 `StdinMessage` / `StdoutMessage` |
| CCR (Claude Code Remote) | WebSocket / SSE + HTTP POST | `WebSocketTransport`、`HybridTransport`、`CCRClient` 序列化 `StdoutMessage` |
| claude.ai Bridge | WebSocket + 轮询 | `replBridge.ts` 发送/接收 `SDKControlRequest` / `SDKControlResponse` / `SDKMessage` |
| MCP Servers | stdio / SSE / HTTP | `McpServerConfigForProcessTransportSchema` 定义连接配置 |
| Hook 脚本 | 子进程 stdio | `HookInputSchema` / `HookJSONOutputSchema` 定义输入输出 |

---

## 6. 风险、边界与改进建议

### 6.1 已识别的风险

#### R1：Schema 与生成类型不同步
- **风险**：`coreSchemas.ts` 是事实来源，但 TypeScript IDE 类型来自 `coreTypes.generated.ts`。若开发者只改 Schema 忘记运行 `bun scripts/generate-sdk-types.ts`，则编译期类型与运行时校验不一致。
- **缓解**：仓库似乎将生成文件提交到版本控制（`coreTypes.ts` 中 `export * from './coreTypes.generated.js'`），但当前目录中未找到生成文件，可能存在构建时生成。
- **建议**：在 CI 中增加 `generate-sdk-types` 的 diff 检查，确保 Schema 变更必伴随生成文件更新。

#### R2：巨型 Discriminated Union 的编译/运行时开销
- **风险**：`SDKMessageSchema` 是 20+ 种类型的联合，Zod 的 `.union()` 在解析时逐个尝试，消息量极大时（如流式场景）解析延迟不可忽略。
- **现状**：实际运行时解析主要在 `structuredIO.ts` 的 `processLine` 中进行，但那里使用的是轻量级的 `typeof message.type === 'string'` 前置过滤，而非直接调用 `SDKMessageSchema.parse()`。
- **建议**：若未来需要在运行时严格校验入站消息，考虑在 `SDKMessageSchema` 层面引入 `z.discriminatedUnion('type', [...])`（Zod v4 已支持）以提升解析效率。

#### R3：Placeholder 类型安全性弱
- **风险**：`APIUserMessagePlaceholder` 等使用 `z.unknown()`，生成脚本负责替换为正确 TS 类型。若生成脚本遗漏或映射错误，编译期无法发现，因为 Schema 侧永远是 `unknown`。
- **建议**：在 `generate-sdk-types.ts` 中增加占位符覆盖率检查，确保每个 `*Placeholder` 都有对应的 `TypeOverrideMap` 条目。

#### R4：控制协议子类型膨胀
- **风险**：`SDKControlRequestInnerSchema` 已包含 18 种子类型，且仍在增长（如近期新增的 `elicitation`、`apply_flag_settings`、`get_settings`）。每次新增子类型都需要修改 `controlSchemas.ts` 中的两处（定义 + `z.union` 列表），容易遗漏。
- **建议**：考虑将控制请求子类型改为基于 `type` + `subtype` 的注册表模式，或引入自动收集导出符号的构建步骤，减少手动维护。

#### R5：跨模块的类型耦合
- **风险**：`PermissionModeSchema` 被 `coreSchemas.ts` 定义，但同时在 `src/utils/teammateMailbox.ts` 中被直接引用。这意味着 swarm 模块与 SDK 入口存在硬耦合；若未来权限模式需要 swarm 专属扩展，修改会波及 SDK 公共契约。
- **建议**：评估是否应在 swarm 模块内定义扩展 Schema，通过 `.merge()` 或 `.extend()` 组合，而非直接引用 SDK 层的原始 Schema。

### 6.2 边界条件

- **Hook 事件数量上限**：`hookEvents.ts` 中 `MAX_PENDING_EVENTS = 100`，未注册 handler 时事件会被缓冲，超限后丢弃最旧事件。SDK 侧若长时间不消费 Hook 事件，可能丢失早期事件。
- **UUID 去重缓冲区**：`bridgeMessaging.ts` 中 `BoundedUUIDSet` 容量为 2000，用于过滤 WebSocket 回显。极端高频消息场景下（如大量 stream_event），旧 UUID 可能被驱逐，导致理论上可能的重复注入。
- **控制请求超时**：服务器对 `control_request` 的等待超时约为 10–14 秒（代码注释）。若 SDK 消费者（如 VS Code）的权限弹窗被用户忽略超过该时间，服务器会断开 WebSocket。

### 6.3 改进建议

| 优先级 | 建议 | 预期收益 |
|--------|------|----------|
| P1 | 为 `generate-sdk-types.ts` 添加 CI diff 门禁 | 消除 Schema/类型不同步风险 |
| P2 | 将 `SDKMessageSchema` 的 `.union()` 重构为 `z.discriminatedUnion('type', ...)` | 提升大规模消息解析性能 |
| P3 | 在 `controlSchemas.ts` 中为每个请求子类型补充 `.strict()` 或 `.passthrough()` 显式声明 | 防止未知字段静默丢失或意外通过 |
| P4 | 拆分 `coreSchemas.ts` 为按领域分层的子模块（`messageSchemas.ts`、`hookSchemas.ts`、`mcpSchemas.ts`） | 降低单文件维护成本，减少合并冲突 |
| P5 | 增加针对 `StdoutMessageSchema` / `StdinMessageSchema` 的单元测试（解析/序列化 round-trip） | 在协议变更时提供回归保护 |

---

## 附录：引用关系速查

```
src/entrypoints/sdk/
├── coreSchemas.ts      ← Zod schemas for all serializable SDK types
├── controlSchemas.ts   ← Zod schemas for control protocol
└── coreTypes.ts        ← Re-exports generated types + HOOK_EVENTS/EXIT_REASONS constants

主要消费者：
- src/entrypoints/agentSdkTypes.ts      (public SDK API entry)
- src/cli/structuredIO.ts               (stdio NDJSON protocol)
- src/cli/print.ts                      (main REPL loop)
- src/bridge/replBridge.ts              (claude.ai bridge)
- src/bridge/bridgeMessaging.ts         (message routing & dedup)
- src/cli/transports/*.ts               (WebSocket/SSE/CCR transports)
- src/remote/*.ts                       (remote session & permission bridge)
- src/utils/hooks/hookEvents.ts         (hook event broadcasting)
- src/utils/teammateMailbox.ts          (swarm permission mode)
```
