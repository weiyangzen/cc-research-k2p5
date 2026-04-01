# 研究文档：src/utils/messages/mappers.ts

> 生成时间：2026-04-01  
> 研究执行器：kimi (k2p5)  
> 文件大小：9,031 bytes

---

## 场景与职责

`src/utils/messages/mappers.ts` 是 Claude Code 内部消息体系与 SDK 公开消息协议之间的**核心转换层（adapter / mapper）**。它的职责是：

1. **双向桥接**：将内部使用的 `Message` 类型转换为对外 SDK 消费的 `SDKMessage` 类型（`toSDKMessages`），以及将外部接收的 `SDKMessage` 还原为内部 `Message`（`toInternalMessages`）。
2. **兼容层**：处理移动端、Web 端、session-ingress 等下游消费者对消息格式的限制（例如本地命令输出必须以 `SDKAssistantMessage` 形式下发，而非自定义 system 子类型）。
3. **元数据序列化**：对 conversation compaction 产生的边界元数据 `CompactMetadata` 进行 SDK 格式（snake_case）与内部格式（camelCase）的双向转换。
4. **速率限制信息脱敏**：将内部 `ClaudeAILimits` 裁剪为 SDK 可消费的 `SDKRateLimitInfo`，剔除内部专用字段。

该文件处于消息管道的“最后一公里”——上游是 `QueryEngine.ts`、`replBridge.ts`、`print.ts` 等核心模块，下游是 SDK 消费者、CCR（Claude Code Remote）、移动端 App。

---

## 功能点目的

| 导出符号 | 目的 |
|---------|------|
| `toInternalMessages` | 将 `SDKMessage[]`（来自远程会话、CCR、或历史回放）转换为内部 `Message[]`，供 REPL 渲染、权限检查、模型上下文使用。 |
| `toSDKMessages` | 将内部 `Message[]` 转换为 `SDKMessage[]`，附加 `session_id`，并过滤掉不适合外发的 system 消息（如普通 local_command 元数据）。 |
| `toSDKCompactMetadata` / `fromSDKCompactMetadata` | `CompactMetadata` 的 snake_case ↔ camelCase 双向转换，用于 compaction 边界消息的持久化与恢复。 |
| `localCommandOutputToSDKAssistantMessage` | 把本地 slash 命令（如 `/cost`、`/voice`）的 stdout/stderr 输出包装成合成 `SDKAssistantMessage`，让 Android/iOS 等没有 `local_command_output` 处理器的客户端能正常渲染。 |
| `toSDKRateLimitInfo` | 从 `ClaudeAILimits` 中抽取公开字段，生成 `SDKRateLimitInfo`，供 CLI print 模式通过 `rate_limit_event` 推送给 SDK。 |
| `normalizeAssistantMessageForSDK` (private) | 在对外发送前，把 `ExitPlanModeV2` 的 `tool_input` 中注入当前 plan 内容，弥补 V2 工具从文件读取 plan 导致 SDK 消费者看不到 `tool_input.plan` 的问题。 |

---

## 具体技术实现

### 3.1 内部 → SDK 转换：`toSDKMessages`

实现采用 `messages.flatMap((message): SDKMessage[] => { ... })`，每条内部消息可能产生 0 条或 1 条 SDK 消息：

- **assistant**：调用 `normalizeAssistantMessageForSDK` 处理 content 中的 `tool_use` 块，注入 `session_id`、`parent_tool_use_id: null`、`uuid`、`error`。
- **user**：除基本字段外，若存在 `toolUseResult`（结构化工具输出，如 `BriefTool` 的 `file_uuid`），通过展开运算符附加到 SDK 消息。该字段通过 protobuf catchall 传输，供 Web viewer 读取，但不污染模型上下文。`isSynthetic` 由 `isMeta \|\| isVisibleInTranscriptOnly` 决定。
- **system**：
  - `compact_boundary` 子类型：转换为 `SDKCompactBoundaryMessage`，序列化 `compactMetadata`。
  - `local_command` 子类型：**严格过滤**——仅当 `content` 包含 `<local-command-stdout>` 或 `<local-command-stderr>` 时才外发；其他 local_command 输入元数据（如 `<command-name>`）被丢弃，防止泄漏到 RC Web UI。

### 3.2 SDK → 内部转换：`toInternalMessages`

同样使用 `flatMap`，按 `message.type` 分支：

- **assistant**：映射为内部 `AssistantMessage`，`requestId` 固定为 `undefined`，`timestamp` 取当前 ISO 时间。
- **user**：映射为内部 `UserMessage`，若 `uuid` 缺失则生成 `randomUUID()`；`isMeta` 由 `isSynthetic` 映射而来。
- **system**：仅处理 `subtype === 'compact_boundary'`，调用 `fromSDKCompactMetadata` 还原元数据，其余 system 消息被忽略（`return []`）。

### 3.3 本地命令输出兼容：`localCommandOutputToSDKAssistantMessage`

由于 Android 的 `SdkMessageTypes.kt` 和 api-go 的 `session-ingress convertSystemEvent` 都不识别 `system/local_command_output` 子类型，该函数采取以下策略：

1. 用 `strip-ansi` 去除 chalk 样式（如 `/cost` 中的 `chalk.dim()`）。
2. 用正则替换去除 `<local-command-stdout>` / `<local-command-stderr>` XML 包装标签。
3. 调用 `createAssistantMessage({ content: cleanContent })` 构造一条**合成 assistant 消息**，包含完整的 `APIAssistantMessage` 骨架（`id`, `type`, `model: SYNTHETIC_MODEL`, `role`, `stop_reason`, `usage`），确保下游反序列化器（如 Android）不会缺字段报错。

### 3.4 速率限制信息裁剪：`toSDKRateLimitInfo`

通过条件展开运算符逐个透传字段：`status`、`resetsAt`、`rateLimitType`、`utilization`、`overageStatus`、`overageResetsAt`、`overageDisabledReason`、`isUsingOverage`、`surpassedThreshold`。内部字段 `unifiedRateLimitFallbackAvailable` 被显式剔除。

### 3.5 ExitPlanModeV2 的 plan 注入：`normalizeAssistantMessageForSDK`

遍历 assistant message 的 `content`（`BetaContentBlock[]`），当遇到 `tool_use` 且 `block.name === EXIT_PLAN_MODE_V2_TOOL_NAME` 时：

- 调用 `getPlan()`（从 `src/utils/plans.ts`）读取当前 plan 文件内容。
- 若 plan 存在，将其合并到 `block.input` 中：`input: { ...(block.input as Record<string, unknown>), plan }`。

这弥补了 V2 工具将 plan 存于文件而非 `tool_input` 的设计差异，保证 SDK 消费者（如 Web viewer）能在 `tool_input.plan` 中看到完整计划。

### 3.6 CompactMetadata 双向转换

```ts
// 内部 → SDK
toSDKCompactMetadata(meta: CompactMetadata): SDKCompactMetadata
// SDK → 内部
fromSDKCompactMetadata(meta: SDKCompactMetadata): CompactMetadata
```

字段映射表：

| 内部 (camelCase) | SDK (snake_case) |
|------------------|------------------|
| `trigger`        | `trigger`        |
| `preTokens`      | `pre_tokens`     |
| `preservedSegment` | `preserved_segment` |
| `headUuid`       | `head_uuid`      |
| `anchorUuid`     | `anchor_uuid`    |
| `tailUuid`       | `tail_uuid`      |

`preservedSegment` / `preserved_segment` 为可选对象，仅在存在时通过展开运算符附加。

---

## 关键代码路径与文件引用

### 调用方（上游）

| 文件 | 调用符号 | 场景 |
|------|---------|------|
| `src/QueryEngine.ts:92-94` | `localCommandOutputToSDKAssistantMessage`, `toSDKCompactMetadata` | 每轮查询中，将 local_command 输出和 compact_boundary 系统消息 yield 到 SDK 流。 |
| `src/QueryEngine.ts:264` | `sdkCompatToolName`（实际在 `systemInit.ts` 导出，同目录共用） | 记录权限拒绝时，将 `Agent` 工具名回退为 `Task`。 |
| `src/cli/print.ts:257-259` | `toInternalMessages`, `toSDKRateLimitInfo` | Print 模式下处理 CCR 历史回放消息，以及推送 rate_limit_event。 |
| `src/bridge/replBridge.ts:860, 1271, 1750` | `toSDKMessages`（通过依赖注入传入） | REPL 桥接的 initial-flush、drain、writeMessages 路径，将内部消息批量转为 SDK 事件。 |
| `src/bridge/initReplBridge.ts:38` | `toSDKMessages` | 初始化 REPL bridge 时注入转换函数。 |
| `src/hooks/useReplBridge.tsx` | `buildSystemInitMessage`（`systemInit.ts`） | React Hook 层在桥接连接成功后发送 system/init。 |
| `src/components/tasks/RemoteSessionDetailDialog.tsx:795` | `toInternalMessages` | 将远程会话的 `session.log`（`SDKMessage[]`）转换为内部消息，取最近 3 条用于 UI 展示。 |
| `src/remote/sdkMessageAdapter.ts:138` | `fromSDKCompactMetadata` | CCR 后端通过 WebSocket 下发 SDK 格式消息，适配器将其还原为内部 `SystemMessage`。 |

### 被调用方（下游依赖）

| 文件 | 依赖符号 | 说明 |
|------|---------|------|
| `src/bootstrap/state.ts` | `getSessionId` | 所有外发 SDK 消息必须附加 `session_id`。 |
| `src/utils/messages.ts` | `createAssistantMessage` | 合成 assistant 消息时构造完整 API 消息骨架。 |
| `src/utils/plans.ts` | `getPlan` | `normalizeAssistantMessageForSDK` 读取当前 plan 文件内容。 |
| `src/constants/xml.ts` | `LOCAL_COMMAND_STDOUT_TAG`, `LOCAL_COMMAND_STDERR_TAG` | 判断 local_command 消息是否包含实际输出。 |
| `src/entrypoints/agentSdkTypes.ts` | `SDKAssistantMessage`, `SDKCompactBoundaryMessage`, `SDKMessage`, `SDKRateLimitInfo` | SDK 类型定义。 |
| `src/services/claudeAiLimits.ts` | `ClaudeAILimits` | 速率限制信息的内部类型。 |
| `src/tools/ExitPlanModeTool/constants.ts` | `EXIT_PLAN_MODE_V2_TOOL_NAME` | 识别需要注入 plan 的 tool_use 块。 |
| `@anthropic-ai/sdk/resources/beta/messages/messages.mjs` | `BetaContentBlock` | assistant message content 块类型。 |
| `strip-ansi` | `default` | 去除本地命令输出中的 ANSI 转义序列。 |

---

## 依赖与外部交互

### 运行时依赖

- **状态中心**：`src/bootstrap/state.ts` 提供 `getSessionId()`，保证所有 SDK 消息带有统一会话标识。
- **消息工厂**：`src/utils/messages.ts` 的 `createAssistantMessage()` 负责构造符合 Anthropic API 格式的合成消息，避免下游反序列化失败。
- **计划文件系统**：`src/utils/plans.ts` 的 `getPlan()` 从磁盘读取 plan 内容，V2 模式下 plan 不存于 tool_input。
- **XML 常量**：`src/constants/xml.ts` 定义本地命令输出的标签名，用于内容过滤。
- **SDK 类型定义**：`src/entrypoints/agentSdkTypes.ts` 是 SDK 的公开类型入口，实际 schema 定义在 `src/entrypoints/sdk/coreSchemas.ts`（如 `SDKCompactBoundaryMessageSchema`、`SDKRateLimitInfoSchema`）。

### 数据流交互

```
内部 Message[]
    │
    ▼
toSDKMessages() ──► SDKMessage[] ──► replBridge / QueryEngine / print.ts
    │                                    │
    │                                    ▼
    │                              SDK 消费者 / CCR / 移动端
    │
fromSDKCompactMetadata() ◄── SDKCompactBoundaryMessage ◄── CCR WebSocket
    │
    ▼
内部 SystemMessage (compact_boundary)
```

---

## 风险、边界与改进建议

### 风险与边界

1. **类型断言（Type Cast）较多**
   - `toInternalMessages` 中多次使用 `as Message` 进行强制类型转换（如 `message.isSynthetic` 映射到 `isMeta`）。若上游 SDK 类型变更而内部类型未同步，编译期无法发现字段不匹配。
   - **建议**：逐步用严格类型守卫替代 `as` 断言，或在 CI 中增加 schema-to-type 的一致性检查。

2. **本地命令输出的硬编码标签过滤**
   - `toSDKMessages` 对 `local_command` 的过滤逻辑直接硬编码了 `<local-command-stdout>` 和 `<local-command-stderr>` 字符串包含检查。若未来新增本地命令输出标签（如 `local-command-caveat`），容易遗漏。
   - **建议**：将过滤逻辑收敛到 `src/constants/xml.ts` 的 `TERMINAL_OUTPUT_TAGS` 常量集合，统一维护。

3. **合成 assistant 消息的模型硬编码**
   - `localCommandOutputToSDKAssistantMessage` 依赖 `createAssistantMessage()`，后者内部将 `model` 设为 `SYNTHETIC_MODEL`。下游消费者若对模型字段做校验，需确保 `SYNTHETIC_MODEL` 在允许列表内。
   - **边界**：该函数注释已明确说明这是为了兼容 Android 和 api-go 的权宜之计，未来若这些下游支持 `local_command_output` 子类型，应迁移回专用 system 子类型。

4. **ExitPlanModeV2 的 plan 注入有副作用**
   - `normalizeAssistantMessageForSDK` 在转换时动态读取磁盘文件（`getPlan()`），若 plan 文件较大或 I/O 延迟高，可能影响消息推送延迟。当前未做缓存或异步优化。
   - **建议**：评估将 plan 内容缓存在内存中（如 `bootstrap/state.ts` 的 plan slug cache 旁），避免每次 `toSDKMessages` 都触发文件读取。

5. **UDS Messaging 的缺失文件引用**
   - `systemInit.ts` 中通过 `require('../udsMessaging.js')` 条件引入 UDS 路径，但当前仓库中 `src/utils/udsMessaging.ts` 不存在。该文件可能在主仓库（`claude-code`）或构建产物中。
   - **风险**：本地开发或测试时，若 `feature('UDS_INBOX')` 为 true，会导致运行时 `MODULE_NOT_FOUND` 错误。

### 改进建议

| 优先级 | 建议 | 预期收益 |
|--------|------|---------|
| 中 | 将 `sdkCompatToolName` 的 `Task → Agent` 兼容层在下一个 minor 版本中移除（代码注释已有 `TODO(next-minor)`）。 | 减少技术债务，统一工具命名。 |
| 中 | 对 `toSDKMessages` / `toInternalMessages` 增加单元测试，覆盖 `compact_boundary`、`local_command`、缺失 uuid、plan 注入等分支。 | 提高转换层的可靠性，防止 SDK 契约被破坏。 |
| 低 | 在 `toSDKRateLimitInfo` 中使用显式 allow-list 对象映射，而非条件展开运算符，增强字段裁剪的可读性。 | 降低维护成本，明确 SDK 公开契约。 |
| 低 | 将 `normalizeAssistantMessageForSDK` 的 plan 读取改为可选注入（由调用方传入 plan 字符串），解除对 `plans.ts` 的隐式依赖。 | 提升可测试性，避免转换层耦合文件系统。 |

---

*文档结束*
