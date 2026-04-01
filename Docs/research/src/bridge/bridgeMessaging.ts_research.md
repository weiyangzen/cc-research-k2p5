# bridgeMessaging.ts 研究文档

## 场景与职责

`bridgeMessaging.ts` 是 Remote Control 桥接层的**共享传输层辅助模块**，负责桥接消息的入口解析、控制请求处理、回声去重以及会话归档触发消息的构造。该模块从 `replBridge.ts` 抽离，使基于环境变量的核心（`initBridgeCore`）和无环境变量的核心（`initEnvLessBridgeCore`/`remoteBridgeCore.ts`）复用同一套消息处理逻辑。设计为纯函数风格，不闭包任何桥接专属状态，所有协作者均通过参数传入。

## 功能点目的

1. **类型守卫**：`isSDKMessage`、`isSDKControlResponse`、`isSDKControlRequest` 安全窄化从 WebSocket/SSE 接收的未知消息类型。
2. **桥接消息过滤（`isEligibleBridgeMessage`）**：决定哪些本地 `Message` 应转发到桥接传输层。仅允许 `user`、`assistant` 及 subtype 为 `local_command` 的 `system` 消息通过；过滤虚拟消息和内部 REPL 消息。
3. **标题提取（`extractTitleText`）**：从用户消息中提取可用于会话标题的文本，过滤 meta 消息、工具结果、紧凑摘要、非人类来源消息及纯 display-tag 内容。
4. **入口消息路由（`handleIngressMessage`）**：解析入站消息字符串并分发。实现基于 UUID 的**回声去重**（过滤自己刚发的消息）和**重投递去重**（防止传输切换后服务器重复发送历史消息）。
5. **服务器控制请求响应（`handleServerControlRequest`）**：处理服务器下发的 `control_request`（`initialize`、`set_model`、`set_max_thinking_tokens`、`set_permission_mode`、`interrupt`），必须在 ~10-14 秒内响应。
6. **结果消息构造（`makeResultMessage`）**：在 teardown 时构造最小 `SDKResultSuccess` 消息，触发服务器端会话归档。
7. **有界 UUID 集合（`BoundedUUIDSet`）**：基于循环数组的 FIFO 有界集合，用于回声/重投递去重的二级安全网，内存占用 O(capacity)。

## 具体技术实现

### 类型守卫（L31-70）

- `isSDKMessage`：检查值为非 null 对象且 `type` 为字符串。`SDKMessage` 是基于 `type` 的判别联合，验证判别式足以让 TS 窄化。
- `isSDKControlResponse`：检查 `type === 'control_response'` 且存在 `response` 字段。需在 `isSDKMessage` 之前检查。
- `isSDKControlRequest`：检查 `type === 'control_request'` 且存在 `request_id` 和 `request` 字段。

### 入口消息路由（L132-208）

流程：`jsonParse(data)` → `normalizeControlMessageKeys(parsed)` → 按类型分发：
- `isSDKControlResponse` → `onPermissionResponse?.(parsed)`
- `isSDKControlRequest` → `onControlRequest?.(parsed)`
- `isSDKMessage` → 检查 UUID：
  - `recentPostedUUIDs.has(uuid)` → drop（echo）
  - `recentInboundUUIDs.has(uuid)` → drop（re-delivery）
  - `type === 'user'` → `recentInboundUUIDs.add(uuid)`；`logEvent('tengu_bridge_message_received')`；`void onInboundMessage?.(parsed)`

`normalizeControlMessageKeys`（`src/utils/controlMessageCompat.js`）兼容大小写变体（如 `requestId` vs `request_id`）。所有回调采用 fire-and-forget 模式。解析失败被 `try/catch` 捕获，仅记录 debug 日志。

### 服务器控制请求处理（L243-391）

| subtype | 行为 |
|---------|------|
| `initialize` | 返回最小能力集（空命令、normal 输出风格、空模型列表、空账户、当前 pid） |
| `set_model` | 调用 `onSetModel`，返回 success |
| `set_max_thinking_tokens` | 调用 `onSetMaxThinkingTokens`，返回 success |
| `set_permission_mode` | 调用 `onSetPermissionMode`，根据 verdict 返回 success/error |
| `interrupt` | 调用 `onInterrupt`，返回 success |
| default | 返回 error，防止服务器挂起 |

- **outboundOnly 模式**（L222-283）：为 true 时，除 `initialize` 外所有可变请求返回 `OUTBOUND_ONLY_ERROR`，避免 claude.ai 显示虚假成功。`initialize` 必须返回 success，否则服务器会断连。
- 响应通过 `transport.write(event)` 发送，`event` 注入 `session_id`（L386-387）。
- `onSetPermissionMode` 返回 `{ ok: true } | { ok: false; error: string }`，这种设计避免了在 `bridgeMessaging.ts` 中直接导入权限模式重依赖模块（bootstrap 隔离）。

### BoundedUUIDSet（L429-461）

- 底层：固定容量的 `(string | undefined)[]` 环形数组 + `Set<string>`。
- `add(uuid)`：若已存在则跳过；否则驱逐写指针位置的旧元素，写入新 UUID，写指针循环递增。
- `has(uuid)`：O(1)。`clear()`：清空 Set 并填充数组为 `undefined`。
- 容量在 v2 桥接中由 `envLessBridgeConfig.uuid_dedup_buffer_size` 控制（默认 2000）。

### makeResultMessage（L399-416）

构造最小化 `SDKResultSuccess`：
- `type: 'result'`, `subtype: 'success'`, `duration_ms: 0`, `duration_api_ms: 0`, `is_error: false`, `num_turns: 0`
- `result: ''`, `stop_reason: null`, `total_cost_usd: 0`, `usage: { ...EMPTY_USAGE }`, `modelUsage: {}`, `permission_denials: []`
- `session_id`, `uuid: randomUUID()`

该消息在 WebSocket 关闭前发送，作为服务器触发会话归档的信号。

## 关键代码路径与文件引用

- **本文件**：`src/bridge/bridgeMessaging.ts`（461 行）
- **调用方**：
  - `src/bridge/replBridge.ts`：`handleIngressMessage`、`handleServerControlRequest`、`BoundedUUIDSet`、`isEligibleBridgeMessage`、`extractTitleText`、`makeResultMessage`
  - `src/bridge/remoteBridgeCore.ts`：复用同样的函数集合
  - `src/hooks/useRemoteSession.ts`：`BoundedUUIDSet(capacity=50)` 进行 HTTP POST 回声去重
- **依赖类型**：`src/entrypoints/agentSdkTypes.js`（`SDKMessage`）、`src/entrypoints/sdk/controlTypes.js`（`SDKControlRequest`、`SDKControlResponse`）、`src/entrypoints/sdk/coreTypes.js`（`SDKResultSuccess`）、`src/types/message.js`（`Message`）、`src/utils/permissions/PermissionMode.js`（`PermissionMode`）、`src/bridge/replBridgeTransport.js`（`ReplBridgeTransport`）
- **依赖工具**：`src/utils/controlMessageCompat.js`（`normalizeControlMessageKeys`）、`src/utils/debug.js`（`logForDebugging`）、`src/utils/displayTags.js`（`stripDisplayTagsAllowEmpty`）、`src/utils/errors.js`（`errorMessage`）、`src/utils/slowOperations.js`（`jsonParse`）、`src/services/api/emptyUsage.js`（`EMPTY_USAGE`）、`src/services/analytics/index.js`（`logEvent`）

## 依赖与外部交互

- **WebSocket / SSE 传输层**：通过 `ReplBridgeTransport` 写入控制响应；通过回调接收入站消息。模块本身不感知底层协议差异。
- **服务器协议**：必须严格遵循 `control_request` / `control_response` 协议，超时窗口约 10-14 秒。未响应会导致服务器强制断连。
- **分析系统**：记录 `tengu_bridge_message_received` 事件，标记 `is_repl: true`。

## 风险、边界与改进建议

1. **UUID 去重边界**：`BoundedUUIDSet` 是二级安全网，主要去重依赖外部序列号。极端高频消息场景下（容量 2000，持续高并发），旧 UUID 可能被驱逐，导致理论上可能的重复注入。
2. **outboundOnly 硬编码错误信息**：`OUTBOUND_ONLY_ERROR` 直接内嵌在模块中（L231-232），国际化或文案调整需改源码。
3. **`extractTitleText` 的 synthetic interrupt 过滤缺口**：注释（L97-101）指出 synthetic interrupts 不在此处过滤，因为 `isSyntheticMessage` 在 `messages.ts` 中会引入命令注册表重依赖。极端情况下（中断作为第一条消息），标题提取可能包含无意义文本。
4. **类型守卫宽松性**：`isSDKMessage` 仅检查 `type` 为字符串，任何 `{ type: "foo" }` 都会通过，真正字段校验由下游分支完成。解析后的对象可能缺少预期字段，下游需做好防御。
5. **`makeResultMessage` 硬编码零值**：`duration_ms` 等均为 0，是"最小"归档触发器。下游分析若未做 null-safe 处理，零值可能污染指标。
6. **`handleServerControlRequest` 的 transport null 处理**：`transport` 为 null 时直接返回（L256-261），不发送任何响应。在服务器已发送 `control_request` 的情况下，会导致服务器挂起直至超时断连。竞态条件下存在风险。
7. **改进建议**：将 `OUTBOUND_ONLY_ERROR` 提取为可配置参数；为 `BoundedUUIDSet` 添加命中率/驱逐率调试日志；在 `transport === null` 时返回显式 error 响应或增加 warn 日志。
