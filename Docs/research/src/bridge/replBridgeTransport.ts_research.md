# replBridgeTransport.ts 研究文档

## 场景与职责

`replBridgeTransport.ts` 是 REPL Bridge 的传输层抽象与适配器工厂，负责将上层桥接逻辑（`replBridge.ts`、`remoteBridgeCore.ts`）与底层网络传输实现解耦。它的核心使命是：**在单一类型 `ReplBridgeTransport` 下封装两套完全不同的协议栈**，让调用方无感知地在 v1（Session-Ingress WebSocket + HTTP POST）与 v2（CCR SSE + CCRClient HTTP）之间切换。

该文件直接服务于：
- `replBridge.ts` 中的 `initBridgeCore`（env-based 轮询路径）
- `remoteBridgeCore.ts` 中的 `initEnvLessBridgeCore`（env-less /bridge 直连路径）
- `bridgeMessaging.ts` 通过类型引用使用 `ReplBridgeTransport`

## 功能点目的

1. **统一传输接口**：定义 `ReplBridgeTransport` 类型，覆盖读写、连接状态、生命周期回调、序列号续传、批量丢弃计数、状态/元数据/投递报告、刷新队列等完整表面。
2. **v1 适配（`createV1ReplTransport`）**：对 `HybridTransport` 做零成本包装，将 WS+POST 的混合传输映射到统一接口。v1 不支持 SSE 序列号、状态报告、投递追踪，因此相关方法为空实现或返回常量。
3. **v2 适配（`createV2ReplTransport`）**：组合 `SSETransport`（只读 SSE 流）与 `CCRClient`（只写 HTTP POST + 心跳 + 状态管理），完成 CCR v2 worker 协议的全套握手与运行时管理。
4. **序列号续传（seq-num carryover）**：在 transport swap（如轮询重新分派、401 恢复）时，通过 `getLastSequenceNum()` 将旧 transport 的 SSE 高水位传递给新 transport，避免服务器从 0 重放整个会话历史。
5. **epoch 冲突自毁**：v2 下若 CCR 返回 409（epoch 被取代），通过 `onEpochMismatch` 回调主动关闭 transport 并向上抛错，触发调用方的恢复/重试逻辑。
6. **delivery ACK 修正**：覆盖 `SSETransport` 构造器中默认的仅 `received` ACK，改为 `received` + `processed` 双 ACK，解决 daemon 重启时事件被重复入队导致的“幻影提示”问题。

## 具体技术实现

### 关键流程

#### v2 Transport 构建流程（`createV2ReplTransport`）

```
1. 解析 auth：优先使用 per-instance 的 getAuthToken 闭包，否则回退到进程级 env var（updateSessionIngressAuthToken）
2. 注册 worker：若调用方未提供 epoch，则 POST {sessionUrl}/worker/register 获取 worker_epoch
3. 构造 SSETransport：从 sessionUrl 派生 /worker/events/stream SSE 端点，传入 initialSequenceNum 实现续传
4. 构造 CCRClient：绑定 SSETransport、sessionBaseUrl、auth、心跳参数、onEpochMismatch 回调
5. 覆盖 setOnEvent：双 ACK（received + processed）
6. 返回 ReplBridgeTransport 对象，connect() 时并行启动 SSE 读流与 CCRClient initialize()
```

#### connect() 时序

- `sse.connect()`：fire-and-forget（`void` 丢弃 Promise），因为 `SSETransport.connect()` 会 await 读循环，仅在流关闭/出错时才 resolve。
- `ccr.initialize(epoch)`：同样 fire-and-forget，但内部 PUT /worker 成功后设置 `ccrInitialized = true` 并触发 `onConnectCb`。
- 写路径 readiness 以 `ccrInitialized` 为准，而非 SSE 是否已打开。

#### 批量写入（`writeBatch`）

v2 下没有 `maxConsecutiveFailures` 机制，因此 `droppedBatchCount` 恒为 0。`writeBatch` 通过顺序 `await ccr.writeEvent(m)` 实现，并在每次写入前检查 `closed` 标志，防止 transport teardown 后发送残批。

### 数据结构

- `ReplBridgeTransport`：接口对象，包含 15+ 个方法/属性。
- `createV2ReplTransport opts`：
  - `sessionUrl: string` — CCR v2 session 基础 URL（HTTP(S)）
  - `ingressToken: string` — 用于 worker 注册与 auth 的 JWT
  - `sessionId: string`
  - `initialSequenceNum?: number` — SSE 续传序列号
  - `epoch?: number` — worker epoch，若省略则内部调用 `registerWorker`
  - `heartbeatIntervalMs?: number` / `heartbeatJitterFraction?: number`
  - `outboundOnly?: boolean` — 镜像模式，跳过 SSE 读流
  - `getAuthToken?: () => string | undefined` — 多会话安全 auth 源

### 协议与命令

- **v1 协议**：`HybridTransport`（`WebSocketTransport` 子类），读走 WebSocket，写走 HTTP POST `/v1/session_ingress/events/{sessionId}`。
- **v2 协议**：
  - 读：`GET /worker/events/stream`（SSE，带 `from_sequence_num` / `Last-Event-ID`）
  - 写：`POST /worker/events`（通过 `CCRClient.writeEvent` → `SerialBatchEventUploader`）
  - 心跳：`POST /worker/events` 发送 `keep_alive`
  - 状态：`PUT /worker` 报告 `worker_status`、`worker_epoch`、`external_metadata`
  - 投递：`POST /worker/events/delivery` 报告事件处理状态

## 关键代码路径与文件引用

| 路径 | 作用 |
|------|------|
| `src/bridge/replBridgeTransport.ts` | 本文件：接口定义 + v1/v2 工厂 |
| `src/bridge/replBridge.ts:1170-1280` | `wireTransport` 回调绑定、transport swap、seq-num 保存 |
| `src/bridge/remoteBridgeCore.ts:140-220` | env-less 路径调用 `createV2ReplTransport`，处理 401 恢复与 proactive refresh |
| `src/bridge/bridgeMessaging.ts:29` | 类型引用 `ReplBridgeTransport` |
| `src/cli/transports/HybridTransport.ts` | v1 底层实现 |
| `src/cli/transports/SSETransport.ts` | v2 SSE 读流实现 |
| `src/cli/transports/ccrClient.ts` | v2 CCRClient：写队列、心跳、状态、投递 |
| `src/utils/sessionIngressAuth.ts` | 进程级 auth token 管理（v1 回退路径） |
| `src/bridge/workSecret.ts` | `registerWorker` 实现 |

## 依赖与外部交互

### 上游调用方
- `replBridge.ts`：`createV1ReplTransport(hybrid)` / `await createV2ReplTransport(...)`
- `remoteBridgeCore.ts`：仅使用 `createV2ReplTransport`
- `bridgeMessaging.ts`：类型依赖

### 下游被调用方
- `CCRClient`（`src/cli/transports/ccrClient.ts`）
- `SSETransport`（`src/cli/transports/SSETransport.ts`）
- `HybridTransport`（`src/cli/transports/HybridTransport.ts`）
- `registerWorker`（`src/bridge/workSecret.ts`）
- `updateSessionIngressAuthToken`（`src/utils/sessionIngressAuth.ts`）

### 配置/环境变量
- `CLAUDE_CODE_SESSION_ACCESS_TOKEN`：v1 及 v2 单会话回退 auth 源
- `CLAUDE_CODE_USE_CCR_V2`：由调用方（`sessionRunner`、`replBridge`）设置给子进程，非本文件直接读取
- `CLAUDE_CODE_WORKER_EPOCH`：由 `sessionRunner` 或 env-manager 设置，但 `createV2ReplTransport` 优先使用显式 `opts.epoch`

## 风险、边界与改进建议

### 风险

1. **env var  stomping（多会话场景）**：当 `getAuthToken` 未提供时，v2 会调用 `updateSessionIngressAuthToken(ingressToken)` 写入进程级 env var。若同一进程并发管理多个 session，后一个 session 的 token 会覆盖前一个，导致前一个 session 的 CCR 请求携带错误 JWT。`getAuthToken` 闭包参数正是为修复此问题而引入。
2. **SSE 与 CCRClient 初始化竞态**：`connect()` 中 `sse.connect()` 和 `ccr.initialize()` 均为 fire-and-forget。若 `ccr.initialize()` 失败（如 409 epoch 冲突），`onCloseCb` 会被触发，但 `sse.connect()` 可能仍在运行，造成资源短暂泄漏。代码中已在 `onEpochMismatch` 和 `initialize` 失败路径显式调用 `ccr.close()` + `sse.close()`，但 race 仍理论上存在。
3. **delivery ACK 语义妥协**：将 `processed` ACK 提前到事件刚收到时发送，意味着若后续子进程崩溃，服务器会认为事件已处理完毕，导致该条 prompt 丢失（而非重复）。注释中已明确这是权衡后的选择：丢失单条优于每次重启 N 条幻影提示。
4. **close code 映射**：SSE 读流耗尽重连预算时，`SSETransport` 传递 `undefined` 给 `onClose`，本文件将其映射为 `4092`。该映射是约定俗成的内部诊断码，但无文档化枚举，维护者需阅读源码才能理解。

### 边界

- **v1 `getLastSequenceNum()` 恒返回 0**：Session-Ingress WS 不使用 SSE 序列号，因此 seq-num carryover 对 v1 是 no-op。
- **v2 `droppedBatchCount` 恒为 0**：CCRClient 的 `SerialBatchEventUploader` 未配置 `maxConsecutiveFailures`，因此不存在批量丢弃。
- **outboundOnly 模式**：跳过 `sse.connect()`，仅激活 CCRClient 写路径。适用于 CCR mirror 模式，但此时没有 inbound 事件，也没有 delivery ACK 的触发源（除了显式调用）。

### 改进建议

1. **强制多会话使用 `getAuthToken`**：在 `createV2ReplTransport` 中增加开发时断言或日志警告，当并发调用未提供 `getAuthToken` 时提示潜在 stomping 风险。
2. **统一 close code 枚举**：将 `4090`（epoch mismatch）、`4091`（init failure）、`4092`（SSE budget exhausted）提取为具名常量或枚举，提升可读性。
3. **考虑将 delivery ACK 下沉到 CCRClient**：当前在 `replBridgeTransport.ts` 中覆盖 `setOnEvent` 是一种补丁式修复。若 `CCRClient` 构造器支持配置 ACK 策略（如 `'received' | 'received+processed'`），可将该逻辑下沉，减少跨层耦合。
4. **增加 `connect()` 的并发安全**：`connect()` 被设计为单次调用，但无运行时防护。若调用方误调用两次，会启动重复的 SSE 读流和 CCRClient 心跳。可添加 `connecting` / `connected` 状态机进行防护。
