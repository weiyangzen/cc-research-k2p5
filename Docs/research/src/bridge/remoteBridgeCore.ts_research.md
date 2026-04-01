# remoteBridgeCore.ts 研究文档

## 场景与职责

`remoteBridgeCore.ts` 实现了 **v2 env-less（无环境层）REPL 桥接核心**。所谓“env-less”，是指它**完全跳过 Environments API 层**（没有 `register`、`poll`、`ack`、`heartbeat`、`deregister` 环境生命周期），直接通过 OAuth 换取 worker JWT，再基于 CCR v2 的 `/worker/*` 传输协议建立会话。

> 注意：env-less **不等于** CCR v2 传输。v1 env-based 路径在设置 `CLAUDE_CODE_USE_CCR_V2` 时也可以使用 CCR v2 传输；而本文件的核心差异是**去掉了环境分派层**。

该文件仅用于 **REPL 场景**（由 `initReplBridge.ts` 在 `isEnvLessBridgeEnabled() && !perpetual` 时动态导入）。daemon 和 `print.ts` 的 SDK 路径仍使用 v1 env-based 实现。

核心职责：
1. **创建代码会话**：`POST /v1/code/sessions`（无 `env_id`）。
2. **获取桥接凭证**：`POST /v1/code/sessions/{id}/bridge` → 返回 `worker_jwt`、`expires_in`、`api_base_url`、`worker_epoch`。
3. **构建 v2 传输**：`createV2ReplTransport`（SSE 读流 + CCRClient 写流）。
4. **令牌生命周期管理**：通过 `createTokenRefreshScheduler` 在 JWT 过期前主动调用 `/bridge` 刷新，并重建 transport。
5. **401 恢复**：SSE 收到 401 时，刷新 OAuth → 重新 `/bridge` → 用新 epoch/JWT 重建 transport（保持 seq-num 连续性）。
6. **消息写入与去重**：历史消息 flush、live 消息队列（`FlushGate`）、UUID echo/re-delivery 去重（`BoundedUUIDSet`）。
7. **优雅 teardown**：发送 `result` 事件、archive 会话、清理定时器、注销 cleanup registry。

---

## 功能点目的

### 1. `initEnvLessBridgeCore(params)`
唯一导出的公共函数。返回 `Promise<ReplBridgeHandle | null>`。`null` 表示任一预检失败（session 创建失败、`/bridge` 失败、transport 建立失败）。

### 2. 带指数退避的重试机制 `withRetry`
对 `createCodeSession` 和 `fetchRemoteCredentials` 进行包装：
- 最大尝试次数、基础延迟、抖动比例、最大延迟均来自 `EnvLessBridgeConfig`。
- 公式：`delay = min(base * 2^(attempt-1) + jitter, max_delay)`，其中 `jitter = base * jitter_fraction * (2*random()-1)`。

### 3. 消息去重体系
- **`recentPostedUUIDs`**：`BoundedUUIDSet`（容量来自配置，默认 2000），防止服务器 echo 自己发出去的消息。
- **`initialMessageUUIDs`**：普通 `Set`，保存初始 flush 的消息 UUID。作为 `recentPostedUUIDs` 的兜底——若 ring buffer 把初始 UUID 驱逐了，仍能通过此 Set 识别 echo。
- **`recentInboundUUIDs`**：`BoundedUUIDSet`，防止 seq-num 协商边缘情况下服务器重复投递同一条入站消息。

### 4. `FlushGate` 队列
- 在初始历史消息 `flushHistory` 进行 HTTP POST 期间，新到达的 live 消息通过 `flushGate.enqueue()` 入队，而不是直接写入 transport。
- flush 完成后调用 `drainFlushGate()`，将队列消息按顺序写入新 transport。避免历史消息与 live 消息乱序。
- 在 transport rebuild（401 恢复或 proactive refresh）期间也会启动 `flushGate.start()`，防止旧 epoch 的 silent drop。

### 5. 401 恢复与 proactive refresh 的竞态防护
- 使用 `authRecoveryInFlight` 标志进行串行化。
- `recoverFromAuthFailure`（SSE onClose 触发）和 `onRefresh`（定时器触发）在设置标志前**同步**检查并抢占，防止双发 `/bridge` 导致 epoch 不一致（409）。

### 6. 状态上报
- `transport.reportState('running')`：在检测到用户消息批次时推送，让 claude.ai 的会话列表显示“Running”而非卡在“Idle”。
- `transport.reportState('idle')`：teardown 时推送，触发服务器侧归档逻辑。

---

## 具体技术实现

### 关键类型
```ts
export type EnvLessBridgeParams = {
  baseUrl: string
  orgUUID: string
  title: string
  getAccessToken: () => string | undefined
  onAuth401?: (staleAccessToken: string) => Promise<boolean>
  toSDKMessages: (messages: Message[]) => SDKMessage[]
  initialHistoryCap: number
  initialMessages?: Message[]
  onInboundMessage?: (msg: SDKMessage) => void | Promise<void>
  onUserMessage?: (text: string, sessionId: string) => boolean
  onPermissionResponse?: (response: SDKControlResponse) => void
  onInterrupt?: () => void
  onSetModel?: (model: string | undefined) => void
  onSetMaxThinkingTokens?: (maxTokens: number | null) => void
  onSetPermissionMode?: (mode: PermissionMode) => { ok: true } | { ok: false; error: string }
  onStateChange?: (state: BridgeState, detail?: string) => void
  outboundOnly?: boolean
  tags?: string[]
}
```

### 初始化流程（10 步）
```
1. getEnvLessBridgeConfig()          // GrowthBook 读取 v2 专属配置
2. getAccessToken()                  // 预检 OAuth
3. withRetry(createCodeSession)      // POST /v1/code/sessions -> cse_*
4. withRetry(fetchRemoteCredentials) // POST /bridge -> worker_jwt/epoch
5. buildCCRv2SdkUrl(api_base_url, sessionId)
6. createV2ReplTransport({...})      // SSE + CCRClient
7. 初始化去重 Sets + FlushGate
8. createTokenRefreshScheduler(...)  // 5min 前刷新
9. wireTransportCallbacks()          // onConnect/onData/onClose
10. transport.connect()              // 启动 SSE + CCR initialize
```

### `fetchRemoteCredentials` 的包装逻辑
本文件中的 `fetchRemoteCredentials` 是对 `codeSessionApi.ts` 中同名函数的 CLI 侧包装：
- 注入 `getTrustedDeviceToken()`（信任设备令牌）。
- 若 `getBridgeBaseUrlOverride()` 存在（ant-only 本地开发覆盖），将返回的 `api_base_url` 强制替换为 `baseUrl`。

### `rebuildTransport(fresh, cause)` 流程
```
connectCause = cause
flushGate.start()                    // 队列化新写入
try:
  seq = transport.getLastSequenceNum()
  transport.close()
  transport = await createV2ReplTransport({
    sessionUrl: buildCCRv2SdkUrl(fresh.api_base_url, sessionId),
    ingressToken: fresh.worker_jwt,
    epoch: fresh.worker_epoch,
    initialSequenceNum: seq,         // seq-num 继承，防止历史重放
    getAuthToken: () => fresh.worker_jwt,
    ...
  })
  if tornDown: transport.close(); return
  wireTransportCallbacks()
  transport.connect()
  refresh.scheduleFromExpiresIn(sessionId, fresh.expires_in)
  drainFlushGate()                   // 排空队列
finally:
  flushGate.drop()                   // 失败路径也结束 gate
```

### `teardown()` 流程
```
if tornDown: return
tornDown = true
refresh.cancelAll()
clearTimeout(connectDeadline)
flushGate.drop()

transport.reportState('idle')
void transport.write(makeResultMessage(sessionId))  // 触发归档

// archiveSession 带 401 重试
token = getAccessToken()
status = await archiveSession(sessionId, baseUrl, token, orgUUID, cfg.teardown_archive_timeout_ms)
if status === 401 && onAuth401:
  await onAuth401(token)
  token = getAccessToken()
  status = await archiveSession(...)

transport.close()
logEvent('tengu_bridge_repl_teardown', { v2: true, archive_status, ... })
```

### `writeMessages(messages)` 流程
```
filtered = messages.filter(
  m => isEligibleBridgeMessage(m) && !initialMessageUUIDs.has(m.uuid) && !recentPostedUUIDs.has(m.uuid)
)
if empty: return

// 标题推导
if !userMessageCallbackDone:
  for m in filtered:
    text = extractTitleText(m)
    if text && onUserMessage?.(text, sessionId):
      userMessageCallbackDone = true; break

// FlushGate 队列化
if flushGate.enqueue(...filtered):
  return

// 直接写入
for msg in filtered: recentPostedUUIDs.add(msg.uuid)
events = toSDKMessages(filtered).map(m => ({ ...m, session_id: sessionId }))
if filtered.some(m => m.type === 'user'): transport.reportState('running')
void transport.writeBatch(events)
```

---

## 关键代码路径与文件引用

| 路径 | 关系 | 说明 |
|------|------|------|
| `src/bridge/remoteBridgeCore.ts` | **本文件** | v2 env-less 桥接核心 |
| `src/bridge/initReplBridge.ts` | 调用方 | 在 `isEnvLessBridgeEnabled() && !perpetual` 时动态 import 本文件 |
| `src/bridge/codeSessionApi.ts` | 依赖 | `createCodeSession`、`fetchRemoteCredentialsRaw`、`RemoteCredentials` |
| `src/bridge/replBridgeTransport.ts` | 依赖 | `createV2ReplTransport`、`ReplBridgeTransport` |
| `src/bridge/jwtUtils.ts` | 依赖 | `createTokenRefreshScheduler` |
| `src/bridge/envLessBridgeConfig.ts` | 依赖 | `getEnvLessBridgeConfig`、`EnvLessBridgeConfig` |
| `src/bridge/bridgeMessaging.ts` | 依赖 | `handleIngressMessage`、`handleServerControlRequest`、`makeResultMessage`、`isEligibleBridgeMessage`、`extractTitleText`、`BoundedUUIDSet` |
| `src/bridge/flushGate.ts` | 依赖 | `FlushGate` |
| `src/bridge/sessionIdCompat.ts` | 依赖 | `toCompatSessionId`（archive 时把 `cse_*` 转成 `session_*`） |
| `src/bridge/workSecret.ts` | 依赖 | `buildCCRv2SdkUrl` |
| `src/bridge/trustedDevice.ts` | 依赖 | `getTrustedDeviceToken` |
| `src/bridge/bridgeConfig.ts` | 依赖 | `getBridgeBaseUrlOverride` |
| `src/bridge/debugUtils.ts` | 依赖 | `logBridgeSkip` |
| `src/utils/debug.js` | 依赖 | `logForDebugging` |
| `src/utils/diagLogs.js` | 依赖 | `logForDiagnosticsNoPII` |
| `src/utils/errors.js` | 依赖 | `errorMessage` |
| `src/utils/sleep.js` | 依赖 | `sleep`（`withRetry` 退避） |
| `src/utils/cleanupRegistry.js` | 依赖 | `registerCleanup` |
| `src/utils/envUtils.js` | 依赖 | `isInProtectedNamespace` |
| `src/services/analytics/index.js` | 依赖 | `logEvent` |

---

## 依赖与外部交互

### HTTP API 交互
| 端点 | 方法 | 用途 |
|------|------|------|
| `/v1/code/sessions` | POST | 创建桥接会话（返回 `cse_*`） |
| `/v1/code/sessions/{id}/bridge` | POST | 换取 worker JWT + epoch + expires_in |
| `/v1/sessions/{compatId}/archive` | POST | 归档会话（teardown） |
| `/worker/events/stream` | SSE | 入站消息与控制请求读流 |
| `/worker/*` | PUT/POST | CCRClient 写流、心跳、状态上报 |

### 配置与门控
- `tengu_bridge_repl_v2`：v2 路径总开关（在 `initReplBridge.ts` 中判断）。
- `tengu_bridge_repl_v2_config`：v2 专属配置（`envLessBridgeConfig.ts`），包含重试、超时、心跳、刷新缓冲、archive 超时、connect 超时、最低版本等。

### 传输层
- **SSETransport**：负责 SSE 读流，支持 `from_sequence_num` / `Last-Event-ID` 续传。
- **CCRClient**：负责 HTTP POST 写流、心跳、`reportState`、`reportDelivery`。
- 两者通过 `getAuthHeaders` 闭包读取 `worker_jwt`，避免写入全局 `process.env.CLAUDE_CODE_SESSION_ACCESS_TOKEN`（防止 MCP 服务器意外获取）。

---

## 风险、边界与改进建议

### 风险
1. **`authRecoveryInFlight` 非原子性**：
   - 虽然代码在 `await` 前同步设置标志，但在极端的 event-loop 交错下，两个异步路径仍可能同时通过检查。Node.js 单线程模型使这种 race 概率极低，但并非绝对不可能。
   - 改进：可考虑使用 `AsyncLock` 或 `Promise` 链进行更严格的串行化。

2. **`initialFlushDone` 的 scope 问题**：
   - v2 将 `initialFlushDone` 放在外层闭包（而非 per-transport 闭包）。401 恢复时显式重置为 `false`，让新 transport 重新 flush。若未来增加其他 transport 失败路径，可能遗漏重置。
   - v1 的做法（`replBridge.ts` 中 per-transport 闭包）更自然，v2 需手动维护一致性。

3. **`flushGate` 在 rebuild 失败时的消息丢失**：
   - `rebuildTransport` 的 `finally` 会调用 `flushGate.drop()`。若 `createV2ReplTransport` 抛异常，队列中的消息会被丢弃且没有重试机制。对于用户可见的 live 消息，这意味着永久丢失。
   - 缓解：当前 `writeMessages` 的调用方（`useReplBridge.tsx`）不等待 `writeMessages` 的返回，因此即使想重试也难以在架构层面实现。

4. **archive 的 401 重试预算**：
   - teardown 时若 archive 401，会触发一次 `onAuth401` + 重试。但 `gracefulShutdown` 整体只有 2 秒预算，`teardown_archive_timeout_ms` 默认 1.5 秒。若第一次 archive 因网络超时挂起 1.5 秒，第二次重试几乎没有时间完成，进程可能被 `forceExit` 杀死。

5. **`outboundOnly` 模式下的 `onClose` 不触发**：
   - `createV2ReplTransport` 在 `outboundOnly=true` 时跳过 `sse.connect()`。`SSETransport` 的 `onClose` 因此永远不会触发。若 CCRClient 初始化失败（4091），`onCloseCb` 仍会被调用；但 SSE 相关的关闭码（如 4092 reconnect budget exhausted）不会出现在 outbound-only 模式中。

### 边界
- **无 `previouslyFlushedUUIDs`**：v2 每次初始化都创建全新 `cse_*` 会话，不存在跨会话 UUID 碰撞风险，因此 `initReplBridge.ts` 不传入 `previouslyFlushedUUIDs`。
- **archive 走 compat 路径**：`/v1/sessions/{compatId}/archive` 而非 `/v1/code/sessions/...`，因为归档逻辑仍在 compat gateway 上。`toCompatSessionId` 将 `cse_*` 转成 `session_*`。
- **`environmentId: ''`**：v2 没有环境概念，`ReplBridgeHandle.environmentId` 固定为空字符串。`useReplBridge.tsx` 据此判断不生成 `buildBridgeConnectUrl`。
- **connect timeout 的 race**：`connectDeadline` 在 `transport.connect()` 后设置。若 `ccr.initialize()` 在 timeout 之前 resolve，但 `onConnect` 回调因 event loop 延迟尚未执行，`connectDeadline` 仍可能触发。实际上 `onConnectTimeout` 会检查 `tornDown`，但不检查 `ccrInitialized`。

### 改进建议
1. **增加 `flushGate` 失败重试**：在 `rebuildTransport` 失败时，不直接 `drop()`，而是保留队列并在下一次成功 rebuild 后 drain，或至少将失败事件记录到 debug 日志。
2. **统一 `initialFlushDone` 管理**：将其封装进 `createV2ReplTransport` 返回的对象中，或提供一个 `resetFlushState()` 方法，避免手动重置。
3. **teardown 增加显式 flush await**：在 `transport.close()` 前调用 `await transport.flush()`（CCRClient 已支持），确保 `result` 消息确实被 POST 出去，而不是仅入队就被 close 中断。
4. **更细粒度的 archive 遥测**：当前 `archiveStatus` 把 `timeout` 和 `ECONNREFUSED` 等都归为 `network_error`。可细分出 `timeout`、`dns_error`、`refused` 等子类，便于运维定位。
5. **支持 `perpetual` 模式**：注释明确说明 v2 尚未实现 perpetual（KAIROS assistant 模式）。将 `bridge-pointer.json` 的读写逻辑下沉到本文件，可让 assistant 用户也享受 v2 的简化架构。
