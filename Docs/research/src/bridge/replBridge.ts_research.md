# replBridge.ts 深度研究文档

> 文件路径：`src/bridge/replBridge.ts`  
> 文件大小：约 100,537 bytes / 2,406 行  
> 研究日期：2026-04-01  
> 研究范围：本文件、直接依赖、调用方（`initReplBridge.ts`、`useReplBridge.tsx`）、被调用方（Transport、API、Messaging）及配置上下文。

---

## 一、场景与职责

### 1.1 核心定位
`replBridge.ts` 是 Claude Code CLI **Remote Control（远程控制）** 功能的**环境层核心引擎**。它负责将本地 REPL 会话桥接到 claude.ai 云端，使用户可以通过 Web 或移动端与本地 CLI 实例交互。该模块采用**无 Bootstrap 依赖**的设计（`initBridgeCore` 不读取任何全局状态），既服务于 REPL 模式，也被守护进程/SDK 模式复用。

### 1.2 主要职责

| 职责 | 说明 |
|------|------|
| **环境注册与生命周期** | 向云端 Environments API 注册桥接环境，获取 `environment_id` + `environment_secret` |
| **工作轮询（Poll Loop）** | 持续轮询 `/work/poll`，获取云端派发的工作项（work item） |
| **传输层管理（Transport）** | 根据服务器指令创建 v1（WebSocket + POST）或 v2（SSE + CCRClient）传输通道 |
| **消息双向路由** | 将本地消息写入云端，将云端消息（用户输入、控制请求）注入本地 REPL |
| **会话恢复与重连** | 支持 `perpetual` 模式、崩溃恢复指针（`bridge-pointer.json`）、环境丢失后的自动重连 |
| **优雅关闭** | 发送结果、停止工作项、归档会话、注销环境、清理指针 |

### 1.3 架构位置

```
claude.ai 云端
    ├─ Work Queue (Redis) ─────┐
    ├─ Session Ingress (SI) ───┤
    └─ CCR v2 /worker/* ───────┘
              ▲
              │ HTTP / WS / SSE
              ▼
    ┌─────────────────────┐
    │   replBridge.ts     │  ← 本文件（环境层核心）
    │  ├─ Poll Loop       │
    │  ├─ Transport Mgmt  │
    │  └─ Message Router  │
    └─────────────────────┘
              ▲
              │ callbacks
              ▼
    ┌─────────────────────┐
    │  initReplBridge.ts  │  ← REPL 包装层（Bootstrap、OAuth、标题推导）
    │  useReplBridge.tsx  │  ← React Hook（UI 状态、消息注入）
    └─────────────────────┘
```

---

## 二、功能点目的

### 2.1 功能矩阵

| 功能模块 | 目的 | 关键特性 |
|---------|------|---------|
| `initBridgeCore` | 初始化整个桥接核心 | 读取崩溃恢复指针、注册环境、创建会话、启动轮询 |
| `startWorkPollLoop` | 后台轮询工作项 | 心跳保活、容量管理、进程挂起检测、指数退避 |
| `onWorkReceived` | 收到工作项后建立传输通道 | v1/v2 协议自适应、序列号续传、竞态防护 |
| `reconnectEnvironmentWithSession` | 环境丢失后恢复 | 双策略恢复（原地重连 / 新建会话）、最多 3 次 |
| `writeMessages` / `writeSdkMessages` | 向云端发送本地消息 | FlushGate 门控、UUID 去重、Echo 过滤 |
| `handleServerControlRequest` | 响应云端控制请求 | initialize / set_model / interrupt / set_permission_mode 等 |
| `teardown` | 优雅关闭 | perpetual 模式特殊处理、结果发送、归档、注销 |

### 2.2 关键设计决策

1. **Bootstrap 隔离**：`initBridgeCore` 的所有依赖通过 `BridgeCoreParams` 显式注入，避免直接引用 `sessionStorage`、`commands.ts` 等重型模块，使 Agent SDK bundle 不膨胀。
2. **双协议支持**：服务器通过 `work.secret.use_code_sessions` 驱动 v1/v2 选择；`CLAUDE_BRIDGE_USE_CCR_V2` 仅作为 Ant 内部开发覆盖开关。
3. **Perpetual 模式**：干净退出时不发送结果、不注销环境、不清理指针，下次启动可通过 `readBridgePointer` 恢复同一会话。
4. **崩溃恢复**：`bridge-pointer.json` 在会话创建后立即写入，每小时刷新 mtime，4h TTL 过期后自动丢弃。

---

## 三、具体技术实现

### 3.1 核心数据结构与类型

#### 3.1.1 `BridgeCoreParams`（第 91–221 行）

```typescript
export type BridgeCoreParams = {
  dir: string
  machineName: string
  branch: string
  gitRepoUrl: string | null
  title: string
  baseUrl: string
  sessionIngressUrl: string
  workerType: string
  getAccessToken: () => string | undefined
  createSession: (opts: { environmentId: string; title: string; gitRepoUrl: string | null; branch: string; signal: AbortSignal }) => Promise<string | null>
  archiveSession: (sessionId: string) => Promise<void>
  getCurrentTitle?: () => string
  toSDKMessages?: (messages: Message[]) => SDKMessage[]
  onAuth401?: (staleAccessToken: string) => Promise<boolean>
  getPollIntervalConfig?: () => PollIntervalConfig
  initialHistoryCap?: number
  initialMessages?: Message[]
  previouslyFlushedUUIDs?: Set<string>
  onInboundMessage?: (msg: SDKMessage) => void
  onPermissionResponse?: (response: SDKControlResponse) => void
  onInterrupt?: () => void
  onSetModel?: (model: string | undefined) => void
  onSetMaxThinkingTokens?: (maxTokens: number | null) => void
  onSetPermissionMode?: (mode: PermissionMode) => { ok: true } | { ok: false; error: string }
  onStateChange?: (state: BridgeState, detail?: string) => void
  onUserMessage?: (text: string, sessionId: string) => boolean
  perpetual?: boolean
  initialSSESequenceNum?: number
}
```

**设计意图**：所有可能引入重型依赖的函数（如 `createSession`、`toSDKMessages`、`onAuth401`）均通过注入提供，使 `replBridge.ts` 可被 `daemonBridge.ts` 直接引用而不拖入 React/命令树。

#### 3.1.2 `BridgeState`（第 83 行）

```typescript
export type BridgeState = 'ready' | 'connected' | 'reconnecting' | 'failed'
```

- `ready`：环境注册成功，轮询已启动，但尚未收到工作项（无 transport）。
- `connected`：transport 已连接，初始消息 flush 完成，可双向通信。
- `reconnecting`：transport 断开或环境丢失，正在恢复。
- `failed`：不可恢复错误（认证失败、重连次数耗尽、用户主动结束会话）。

#### 3.1.3 `ReplBridgeHandle` / `BridgeCoreHandle`（第 70–81 行、228–235 行）

```typescript
export type ReplBridgeHandle = {
  bridgeSessionId: string
  environmentId: string
  sessionIngressUrl: string
  writeMessages(messages: Message[]): void
  writeSdkMessages(messages: SDKMessage[]): void
  sendControlRequest(request: SDKControlRequest): void
  sendControlResponse(response: SDKControlResponse): void
  sendControlCancelRequest(requestId: string): void
  sendResult(): void
  teardown(): Promise<void>
}

export type BridgeCoreHandle = ReplBridgeHandle & {
  getSSESequenceNum(): number
}
```

`getSSESequenceNum` 供守护进程在关闭时持久化序列号，下次启动作为 `initialSSESequenceNum` 传入，避免服务器重放完整历史。

### 3.2 关键流程详解

#### 3.2.1 初始化流程 `initBridgeCore`（第 260–1839 行）

```
1. 读取崩溃恢复指针（perpetual 模式）
   └─► readBridgePointer(dir) → prior?

2. 创建 Bridge API Client
   └─► createBridgeApiClient({ baseUrl, getAccessToken, runnerVersion: MACRO.VERSION, onAuth401, getTrustedDeviceToken })
   └─► Ant 内部构建时 wrapApiForFaultInjection(rawApi) 注入故障测试能力

3. 注册桥接环境
   └─► api.registerBridgeEnvironment(bridgeConfig)
   └─► 获取 environmentId + environmentSecret
   └─► 若失败且存在 prior，清除指针避免下次重复尝试死 ID

4. 尝试原地重连（perpetual 模式）
   └─► tryReconnectInPlace(prior.environmentId, prior.sessionId)
   └─► 成功：复用旧会话，将 initialMessages 的 UUID 加入 previouslyFlushedUUIDs
   └─► 失败：清除指针，后续创建新会话

5. 创建会话（重连失败时）
   └─► createSession({ environmentId, title, gitRepoUrl, branch, signal: AbortSignal.timeout(15_000) })
   └─► 失败则注销环境并返回 null

6. 写入崩溃恢复指针
   └─► writeBridgePointer(dir, { sessionId: currentSessionId, environmentId, source: 'repl' })

7. 初始化去重集合
   └─► initialMessageUUIDs: Set<string>
   └─► recentPostedUUIDs: BoundedUUIDSet(2000)
   └─► recentInboundUUIDs: BoundedUUIDSet(2000)

8. 启动工作轮询循环
   └─► startWorkPollLoop(pollOpts)

9. 启动定时器
   └─► pointerRefreshTimer（perpetual 模式每小时刷新指针 mtime）
   └─► keepAliveTimer（按 GrowthBook 配置发送 keep_alive，默认 120s）

10. 注册优雅关闭回调
    └─► registerCleanup(() => doTeardownImpl?.())

11. 返回 BridgeCoreHandle
```

#### 3.2.2 工作轮询流程 `startWorkPollLoop`（第 1851–2398 行）

```
while (!signal.aborted):
  ├─► 获取 credentials 和 pollConfig
  ├─► work = await api.pollForWork(envId, envSecret, signal, reclaim_older_than_ms)
  │
  ├─► 成功轮询后重置 environmentRecreations / consecutiveErrors
  │
  ├─► 若 work 为 null:
  │   └─► isAtCapacity() === true:
  │       ├─► 进入 heartbeat mode（若配置启用）
  │       │   └─► 循环调用 api.heartbeatWork() 直到 poll deadline / 容量释放 / 配置禁用
  │       ├─► 若 heartbeat fatal（401/403/404/410），调用 onHeartbeatFatal 快速恢复
  │       └─► 否则 sleep(atCapMs) 并检测进程挂起（overrun > 60s）
  │   └─► isAtCapacity() === false:
  │       └─► sleep(poll_interval_ms_not_at_capacity)
  │
  ├─► 若 work 不为 null:
  │   ├─► decodeWorkSecret(work.secret) → JWT
  │   ├─► acknowledgeWork(envId, work.id, sessionToken) 显式确认防重投
  │   ├─► 过滤 healthcheck
  │   └─► session 类型 → onWorkReceived(sessionId, ingressToken, workId, useCodeSessions)
  │
  └─► 错误处理:
      ├─► 404 + onEnvironmentLost → reconnectEnvironmentWithSession()
      ├─► 401/403/410 BridgeFatalError → fatal，触发 onFatalError → teardown
      └─► 其他网络/5xx 错误 → 指数退避（2s → 4s → ... → 60s），15min 后放弃
```

**心跳模式（heartbeat mode）**：当 transport 已连接时，轮询不退出，而是进入内层循环，按 `non_exclusive_heartbeat_interval_ms` 间隔发送 `heartbeatWork`，并在 `poll_interval_ms_at_capacity` 到期后重新 `pollForWork`。这避免了 transport 存活时完全停止轮询导致的环境过期问题。

**进程挂起检测**：在 at-capacity sleep 结束后，计算 `overrun = Date.now() - sleepStart - sleepMs`。若 `overrun > 60_000`，判定为笔记本合盖/VM 暂停/SIGSTOP，设置 `suspensionDetected = true`，跳过下一次 at-capacity 分支，强制进行一次 fast-poll。

#### 3.2.3 传输层创建 `onWorkReceived`（第 1077–1501 行）

```
onWorkReceived(workSessionId, ingressToken, workId, serverUseCcrV2):
  ├─► 验证 sameSessionId(workSessionId, currentSessionId)
  │   └─► 比较底层 UUID，兼容 cse_* vs session_* 标签差异
  ├─► 保存 currentWorkId / currentIngressToken
  ├─► useCcrV2 = serverUseCcrV2 || CLAUDE_BRIDGE_USE_CCR_V2
  │
  ├─► 关闭旧 transport（若存在）
  │   └─► 捕获 lastSequenceNum → lastTransportSequenceNum
  │   └─► transport = null
  │   └─► flushGate.deactivate()（保留 pending，新 transport 负责 drain）
  │
  ├─► v2Generation++（使旧的 v2 handshake 失效）
  │
  ├─► 若 useCcrV2:
  │   ├─► sessionUrl = buildCCRv2SdkUrl(baseUrl, workSessionId)
  │   ├─► thisGen = v2Generation
  │   ├─► createV2ReplTransport({ sessionUrl, ingressToken, sessionId: workSessionId, initialSequenceNum: lastTransportSequenceNum })
  │   │   └─► 异步注册 worker，获取 epoch
  │   │   └─► 返回后检查 thisGen === v2Generation（防竞态）
  │   │   └─► 若 teardown 已触发则丢弃并 close
  │   │   └─► wireTransport(t)
  │   └─► 若失败：stopWork(force=false) 释放工作项，唤醒轮询
  │
  └─► 否则 v1:
      ├─► wsUrl = buildSdkUrl(sessionIngressUrl, workSessionId)
      ├─► 使用 OAuth Token（非 JWT）作为 auth
      ├─► createV1ReplTransport(new HybridTransport(...))
      └─► wireTransport(t)
```

**v2 Generation 竞态防护**：`createV2ReplTransport` 是异步的。如果在其 pending 期间又有新的 `onWorkReceived` 被触发（例如服务器重新派发带新 JWT 的工作项），`v2Generation` 会递增。旧 handshake 返回后通过 `thisGen !== v2Generation` 检测到自己已过期，主动 `close()` 丢弃，避免安装指向死会话的 transport。

**wireTransport 回调绑定**（第 1208–1371 行）：
- `setOnConnect`：首次连接时执行 initial flush（ capped 到 `initialHistoryCap`），flush 完成后 `drainFlushGate()`，然后 `onStateChange('connected')`。
- `setOnData`：调用 `handleIngressMessage` 解析并路由入站消息。
- `setOnClose`：调用 `handleTransportPermanentClose`，区分 clean close（1000 → teardown）与异常关闭（重连或 teardown）。

#### 3.2.4 环境重连 `reconnectEnvironmentWithSession`（第 605–836 行）

双策略恢复：

**策略 1：原地重连（Reconnect-in-place）**
- 以 `reuseEnvironmentId = requestedEnvId` 重新注册环境。
- 若后端返回相同 `environmentId`，调用 `api.reconnectSession(environmentId, sessionId)` 强制停止旧 worker 并重新排队会话。
- 成功则 `currentSessionId` 不变，URL 不变，`previouslyFlushedUUIDs` 不变，无需重新发送历史。

**策略 2：全新会话（Fresh session fallback）**
- 若后端返回不同 envId（说明原环境已过期/被回收），或 `reconnectSession` 失败：
  1. `archiveSession(currentSessionId)` 归档旧会话。
  2. `createSession({ environmentId, title: getCurrentTitle(), ... })` 创建新会话。
  3. 更新 `currentSessionId`，重置 `lastTransportSequenceNum = 0`，清空 `recentInboundUUIDs`。
  4. `updateSessionBridgeId(toCompatSessionId(newSessionId))` 更新本地 peer 记录。
  5. `previouslyFlushedUUIDs?.clear()` 允许重新发送历史（新会话 UUID 作用域独立）。

**重入锁**：使用 `reconnectPromise` 保证并发调用共享同一次重连尝试。

#### 3.2.5 消息发送 `writeMessages`（第 1694–1756 行）

```
writeMessages(messages):
  ├─► 过滤: isEligibleBridgeMessage(m) && !initialMessageUUIDs.has(m.uuid) && !recentPostedUUIDs.has(m.uuid)
  ├─► 若过滤后为空，直接返回
  ├─► 触发 onUserMessage 标题推导（直到返回 true）
  ├─► flushGate.enqueue(...filtered)?
  │   └─► 若返回 true：消息被队列化，等待 initial flush 完成后 drain
  ├─► 若 transport 不存在：记录 warn 并丢弃
  ├─► 将 UUID 加入 recentPostedUUIDs
  └─► toSDKMessages(filtered) → 附加 session_id → transport.writeBatch(events)
```

`writeSdkMessages`（第 1757–1778 行）是守护进程路径，跳过 `toSDKMessages` 转换和 `initialMessageUUIDs` 过滤。

### 3.3 关键算法与机制

#### 3.3.1 指数退避与放弃策略

```typescript
const POLL_ERROR_INITIAL_DELAY_MS = 2_000
const POLL_ERROR_MAX_DELAY_MS = 60_000
const POLL_ERROR_GIVE_UP_MS = 15 * 60 * 1000

backoff = Math.min(POLL_ERROR_INITIAL_DELAY_MS * 2 ** (consecutiveErrors - 1), POLL_ERROR_MAX_DELAY_MS)
```

- 退避序列：2s → 4s → 8s → 16s → 32s → 60s（封顶）。
- 若从首次错误起累计超过 15 分钟，则放弃并进入 `failed` 状态。
- 系统睡眠检测：若两次错误间隔超过 `POLL_ERROR_MAX_DELAY_MS * 2`（即 120s），重置错误计数器。

#### 3.3.2 `BoundedUUIDSet`（定义在 `bridgeMessaging.ts`，使用于本文件第 518、527 行）

FIFO 环形缓冲区，容量 2000，O(1) 增删查，用于：
- `recentPostedUUIDs`：过滤自己发送的消息被服务器 Echo 回来。
- `recentInboundUUIDs`：防御服务器历史重放（seq-num 协商失败时的安全网）。

#### 3.3.3 `FlushGate`（`flushGate.ts`）

在 initial flush 期间门控新消息，防止历史消息与新消息在服务器端交错：
- `start()`：在 transport `connect()` 前调用，开始拦截 `writeMessages`。
- `end()`：flush POST 完成后调用，返回队列消息并允许正常写入。
- `drop()`：transport 永久关闭时调用，丢弃队列并解除门控。
- `deactivate()`：transport 被替换时调用，仅解除门控但不丢弃（新 transport 会 drain）。

#### 3.3.4 `capacityWake`（`capacityWake.ts`）

合并 `outerSignal`（shutdown）与内部 `wakeController.signal`（transport 丢失），使 at-capacity sleep 能被立即中断，切换到 fast-poll。

### 3.4 控制请求处理

通过 `bridgeMessaging.ts` 的 `handleServerControlRequest` 统一处理：

| 子类型 | 本地动作 | 响应 |
|--------|---------|------|
| `initialize` | 返回空命令列表、当前 PID 等 | `success` |
| `set_model` | `onSetModel?.(model)` | `success` |
| `set_max_thinking_tokens` | `onSetMaxThinkingTokens?.(maxTokens)` | `success` |
| `set_permission_mode` | `onSetPermissionMode?.(mode)` | `success` / `error` |
| `interrupt` | `onInterrupt?.()` | `success` |
| 未知类型 | 记录日志 | `error`（防止服务器 10s 超时杀 WS） |

`outboundOnly` 模式下，除 `initialize` 外均返回错误，告知云端此会话只发不收。

---

## 四、关键代码路径与文件引用

### 4.1 核心依赖图

```
replBridge.ts
├── bridgeApi.ts              # createBridgeApiClient, BridgeFatalError, validateBridgeId
│   └── types.ts              # BridgeConfig, BridgeApiClient, WorkResponse
├── bridgeMessaging.ts        # handleIngressMessage, handleServerControlRequest, makeResultMessage, BoundedUUIDSet, isEligibleBridgeMessage, extractTitleText
├── replBridgeTransport.ts    # ReplBridgeTransport, createV1ReplTransport, createV2ReplTransport
├── workSecret.ts             # decodeWorkSecret, buildSdkUrl, buildCCRv2SdkUrl, sameSessionId
├── bridgePointer.ts          # readBridgePointer, writeBridgePointer, clearBridgePointer
├── flushGate.ts              # FlushGate<T>
├── capacityWake.ts           # createCapacityWake
├── pollConfigDefaults.ts     # DEFAULT_POLL_CONFIG
├── bridgeDebug.ts            # wrapApiForFaultInjection, registerBridgeDebugHandle, clearBridgeDebugHandle, injectBridgeFault
├── sessionIdCompat.ts        # toCompatSessionId, toInfraSessionId
├── concurrentSessions.ts     # updateSessionBridgeId
├── trustedDevice.ts          # getTrustedDeviceToken
├── sessionIngressAuth.ts     # updateSessionIngressAuthToken
├── HybridTransport.ts        # v1 WebSocket + POST 传输
├── SSETransport.ts           # v2 SSE 读取（间接通过 replBridgeTransport.ts）
├── ccrClient.ts              # v2 CCRClient（间接通过 replBridgeTransport.ts）
└── 注入依赖（BridgeCoreParams）
    ├── createSession.ts      # createBridgeSession
    ├── archiveSession        # archiveBridgeSession
    ├── getAccessToken        # bridgeConfig.ts → auth.ts
    ├── onAuth401             # auth.ts handleOAuth401Error
    ├── getPollIntervalConfig # pollConfig.ts
    ├── toSDKMessages         # utils/messages/mappers.ts
    └── onSetPermissionMode   # useReplBridge.tsx
```

### 4.2 精确代码路径

#### 4.2.1 消息发送路径

```
writeMessages(messages) @ L1694
  ├─► isEligibleBridgeMessage @ bridgeMessaging.ts:L77
  ├─► extractTitleText @ bridgeMessaging.ts:L103
  ├─► flushGate.enqueue @ flushGate.ts:L46
  ├─► toSDKMessages (injected)
  └─► transport.writeBatch
      ├─► v1: HybridTransport.writeBatch @ HybridTransport.ts
      └─► v2: CCRClient.writeEvent → SerialBatchEventUploader @ ccrClient.ts
```

#### 4.2.2 消息接收路径

```
transport.setOnData(data) @ L1332
  └─► handleIngressMessage(data, ...) @ bridgeMessaging.ts:L132
      ├─► jsonParse + normalizeControlMessageKeys
      ├─► isSDKControlResponse → onPermissionResponse
      ├─► isSDKControlRequest → onServerControlRequest @ bridgeMessaging.ts:L243
      └─► isSDKMessage → echo/re-delivery dedup → onInboundMessage
```

#### 4.2.3 优雅关闭路径

```
teardown() @ L1832
  ├─► unregisterCleanup
  ├─► doTeardownImpl @ L1553
  │   ├─► perpetual 模式 @ L1595
  │   │   ├─► transport = null（不 close，不发送结果）
  │   │   ├─► flushGate.drop()
  │   │   └─► writeBridgePointer（刷新 mtime）
  │   └─► 非 perpetual @ L1618
  │       ├─► transport.write(makeResultMessage)
  │       ├─► api.stopWork(force=true)
  │       ├─► archiveSession(currentSessionId)
  │       ├─► transport.close()
  │       ├─► api.deregisterEnvironment(environmentId)
  │       └─► clearBridgePointer(dir)
  └─► logEvent('tengu_bridge_repl_teardown')
```

### 4.3 环境变量与配置

| 变量/配置 | 作用位置 | 说明 |
|----------|---------|------|
| `CLAUDE_BRIDGE_USE_CCR_V2` | L1140 | Ant 开发覆盖，强制启用 v2 |
| `USER_TYPE=ant` | L329, L972, L987 | 启用故障注入、SIGUSR2、/bridge-kick |
| `CLAUDE_BRIDGE_SESSION_INGRESS_URL` | `initReplBridge.ts` | Ant 内部覆盖 SI URL |
| `tengu_bridge_poll_interval_config` | `getPollIntervalConfig()` | GrowthBook 动态轮询/心跳间隔 |
| `tengu_bridge_initial_history_cap` | `initReplBridge.ts` | 初始历史消息上限，默认 200 |
| `MACRO.VERSION` | L322 | Runner 版本号，传给 API |

---

## 五、依赖与外部交互

### 5.1 外部 API 端点

| 端点 | 方法 | 调用位置 | 用途 |
|------|------|---------|------|
| `/v1/environments/bridge` | POST | `bridgeApi.ts` | 注册环境 |
| `/v1/environments/{id}/work/poll` | GET | `bridgeApi.ts` | 轮询工作项 |
| `/v1/environments/{id}/work/{workId}/ack` | POST | `bridgeApi.ts` | 确认工作项 |
| `/v1/environments/{id}/work/{workId}/stop` | POST | `bridgeApi.ts` | 停止/释放工作项 |
| `/v1/environments/{id}/work/{workId}/heartbeat` | POST | `bridgeApi.ts` | 工作项心跳 |
| `/v1/environments/bridge/{id}` | DELETE | `bridgeApi.ts` | 注销环境 |
| `/v1/environments/{id}/bridge/reconnect` | POST | `bridgeApi.ts` | 重连会话（策略 1）|
| `/v1/sessions/{id}/archive` | POST | `createSession.ts` | 归档会话 |
| `/v1/code/sessions/{id}/worker/register` | POST | `replBridgeTransport.ts` | v2 worker 注册 |
| `/v1/code/sessions/{id}/worker/events/stream` | SSE | `replBridgeTransport.ts` | v2 事件流 |

### 5.2 调用方

| 文件 | 调用方式 | 说明 |
|------|---------|------|
| `src/bridge/initReplBridge.ts` | 直接 `import { initBridgeCore }` | REPL 包装层，注入 OAuth、标题、Git 上下文 |
| `src/hooks/useReplBridge.tsx` | 通过 `initReplBridge` 间接调用 | React Hook，管理 UI 状态、消息注入、权限回调 |
| `src/bridge/bridgeMain.ts` | 可能引用类型或类似逻辑 | 独立 `claude remote-control` 入口 |

### 5.3 被调用方（直接依赖）

- **`bridgeApi.ts`**：提供 `createBridgeApiClient`、`BridgeFatalError`、`validateBridgeId`。
- **`bridgeMessaging.ts`**：提供消息解析、控制请求处理、UUID 集合、结果消息构造。
- **`replBridgeTransport.ts`**：提供 `ReplBridgeTransport` 抽象及 v1/v2 工厂函数。
- **`bridgePointer.ts`**：崩溃恢复指针读写。
- **`flushGate.ts`** / **`capacityWake.ts`**：并发控制与唤醒原语。
- **`workSecret.ts`** / **`sessionIdCompat.ts`**：ID 解析与格式兼容。

---

## 六、风险、边界与改进建议

### 6.1 已知风险

| 风险 | 描述 | 代码位置 | 缓解措施 |
|------|------|---------|---------|
| **JWT 过期死窗** | v2 的 JWT 有 TTL，过期后 transport 所有请求 401，若未触发 `onHeartbeatFatal` 可能进入长达 ~25min 的死窗 | `onHeartbeatFatal` @ L1038 | 心跳 fatal 时立即 teardown work state，唤醒 fast-poll |
| **v2 Handshake 竞态** | 两个并发的 `onWorkReceived` 都看到 `transport === null`，先返回的 handshake 可能是 stale epoch | `v2Generation` @ L1139, L1375, L1408 | 用 generation 计数器检测并丢弃 stale transport |
| **指针写入竞态** | `pointerRefreshTimer` 可能在 `doReconnect` 非原子赋值窗口覆盖指针，导致指向已归档的旧会话 | `pointerRefreshTimer` @ L1510 | 检测 `reconnectPromise` 存在时跳过刷新 |
| **Session ID 标签差异** | v1 API 返回 `session_*`，v2 基础设施层使用 `cse_*`，直接字符串比较会误判为 foreign session | `sameSessionId` @ L1120 | 比较底层 UUID，忽略标签前缀 |
| **OAuth 401 循环** | 死 token 会导致 `withOAuthRetry` → `onAuth401` → 刷新失败 → 再 401 的无限循环 | `initReplBridge.ts` | 跨进程 backoff（`bridgeOauthDeadExpiresAt`）和 in-process fuse（`MAX_CONSECUTIVE_INIT_FAILURES`） |

### 6.2 边界条件

1. **BoundedUUIDSet 容量边界**：容量 2000，超限时驱逐最旧 UUID。若 Echo 窗口极长（理论上不应超过几秒），可能漏过滤。主要去重仍依赖 hook 的 `lastWrittenIndexRef`。
2. **环境重建限制**：`MAX_ENVIRONMENT_RECREATIONS = 3`，连续 3 次失败后进入 `failed`。成功轮询后计数器归零，因此是按“连续失败事件簇”而非终身总数限制。
3. **轮询放弃边界**：`POLL_ERROR_GIVE_UP_MS = 15 * 60 * 1000`，连续错误累计 15 分钟后放弃。
4. **Initial History Cap**：默认 200，≤0 时禁用 cap。大量历史消息被截断后仅发送最近 N 条，降低 Firestore 写入压力。
5. **Pointer TTL**：`BRIDGE_POINTER_TTL_MS = 4 * 60 * 60 * 1000`（4 小时），超过即视为 stale 并删除。
6. **Perpetual 模式边界**：干净退出时不发送 result、不 stopWork、不 deregister。依赖服务器 300s 的 work lease TTL 自动回收。若进程在 300s 内重启且指针有效，可无缝恢复。

### 6.3 潜在问题

1. **代码体积与复杂度**：`initBridgeCore` 函数体超过 1,800 行，`startWorkPollLoop` 超过 500 行，闭包变量多达 20+ 个（`transport`、`currentWorkId`、`lastTransportSequenceNum`、`flushGate` 等）。长期维护成本高，状态机逻辑分散在多个嵌套函数中。
2. **测试覆盖不足**：项目中未找到针对 `replBridge.ts` 或 `startWorkPollLoop` 的单元测试文件（`__tests__` 目录无匹配）。竞态条件、网络故障、v1/v2 双路径均需大量集成测试覆盖。
3. **类型安全薄弱点**：`jsonParse` 返回 `unknown` 后通过类型守卫收窄，但 `handleIngressMessage` 对非预期结构仅做静默 `return` 或 catch-log，缺乏结构化校验（如 Zod）。
4. **FlushGate 与 transport 状态耦合**：`writeMessages` 中 `!transport` 时直接丢弃消息并 warn。在 rapid reconnect 期间，用户消息可能短暂丢失（设计上接受，因为 bridge 是“尽力同步”而非可靠队列）。

### 6.4 改进建议

#### 6.4.1 架构层面

1. **状态机显式化**
   当前状态分散在多个 `let` 闭包变量中，建议引入显式状态机：
   ```typescript
   type BridgeFsm =
     | { state: 'idle' }
     | { state: 'registering' }
     | { state: 'polling'; credentials: Credentials }
     | { state: 'connected'; transport: ReplBridgeTransport; workId: string }
     | { state: 'reconnecting'; reason: string }
     | { state: 'failed'; error: string }
   ```
   所有状态转换集中处理，避免闭包变量在不同回调中不一致。

2. **轮询循环拆分**
   将 `startWorkPollLoop` 拆分为：
   - `pollForWorkWithBackoff`（退避逻辑）
   - `runHeartbeatLoop`（心跳逻辑）
   - `handleWorkItem`（工作项处理）
   - `handlePollError`（错误分类与恢复）

3. **Transport 工厂统一错误接口**
   v1 的 `HybridTransport` 与 v2 的 `createV2ReplTransport` 错误模式不同，建议统一 `TransportFactoryResult = { ok: true; transport: ReplBridgeTransport } | { ok: false; error: string }`。

#### 6.4.2 可靠性提升

1. **消息本地队列持久化**
   在 transport 断开期间，将 `writeMessages` 的待发送消息暂存到内存队列（当前直接丢弃），并在 transport 恢复后批量补发。注意需与 `previouslyFlushedUUIDs` 机制协调，避免跨会话重复。

2. **v2 → v1 自动降级**
   当 `createV2ReplTransport` 持续失败（如服务器未开启 `ccr_v2_compat_enabled`）时，可尝试回退到 v1，而非直接放弃会话。

3. **结构化日志与追踪**
   当前日志多为字符串拼接。建议在所有关键路径（`pollForWork`、`onWorkReceived`、`doReconnect`、`teardown`）中统一输出包含 `environmentId`、`sessionId`、`workId` 的 JSON 结构化日志，便于 Datadog/BQ 关联分析。

#### 6.4.3 代码质量

1. **减少巨型闭包**
   将 `initBridgeCore` 中的内嵌函数（`tryReconnectInPlace`、`doReconnect`、`wireTransport`、`handleTransportPermanentClose` 等）提取为模块级纯函数，通过显式参数传递依赖，提升可测试性。

2. **Branded Types 区分 ID**
   ```typescript
   type EnvironmentId = string & { __brand: 'EnvironmentId' }
   type SessionId = string & { __brand: 'SessionId' }
   type WorkId = string & { __brand: 'WorkId' }
   ```
   防止 `environmentId` 与 `sessionId` 在复杂逻辑中意外混用。

3. **增加单元测试**
   为 `startWorkPollLoop` 设计基于 mock `BridgeApiClient` 的测试；为 `BoundedUUIDSet`、`FlushGate`、`capacityWake` 增加独立单元测试（这些纯逻辑模块测试成本低、收益高）。

### 6.5 监控建议

| 指标 | 类型 | 用途 |
|------|------|------|
| `bridge_init_duration_ms` | Histogram | 从 `initBridgeCore` 到 `ready` 的耗时 |
| `bridge_reconnect_strategy` | Counter (labels: strategy={in_place,fresh_session}) | 重连策略分布 |
| `bridge_poll_error_rate` | Gauge | 单位时间内轮询错误占比 |
| `bridge_transport_swap_count` | Counter | transport 创建/替换次数 |
| `bridge_message_dropped_total` | Counter (labels: reason={no_transport,flush_gate_drop}) | 丢弃消息统计 |
| `bridge_heartbeat_fatal_count` | Counter (labels: status) | 心跳 fatal 错误分类 |
| `bridge_suspension_detected_count` | Counter | 进程挂起检测触发次数 |

---

## 七、附录

### 7.1 术语表

| 术语 | 解释 |
|------|------|
| **Bridge** | 连接本地 REPL 与云端的桥接器 |
| **Environment** | 云端注册的运行环境，一个环境可承载多个 session |
| **Session** | 单次对话会话，对应 claude.ai 上的一条对话记录 |
| **Work Item** | 云端分配给环境的工作单元，包含 session ID 和 ingress JWT |
| **Ingress** | 消息入口，负责将云端消息下发到本地 |
| **CCR v2** | Claude Code Remote v2 协议，基于 SSE + HTTP POST |
| **Perpetual** | 持久模式，环境在干净退出后保持存活，支持下次恢复 |
| **Flush Gate** | 初始消息刷新门控，防止历史消息与新消息乱序 |
| **BoundedUUIDSet** | 有界 FIFO UUID 集合，用于 Echo 过滤与去重 |

### 7.2 相关文件速查

- `src/bridge/initReplBridge.ts` — REPL 包装层，注入 Bootstrap 状态
- `src/hooks/useReplBridge.tsx` — React Hook，桥接 UI 状态与消息流
- `src/bridge/replBridgeTransport.ts` — v1/v2 Transport 抽象与工厂
- `src/bridge/bridgeMessaging.ts` — 消息解析、控制请求处理、UUID 集合
- `src/bridge/bridgeApi.ts` — Environments API 客户端
- `src/bridge/bridgePointer.ts` — 崩溃恢复指针
- `src/bridge/flushGate.ts` — 刷新门控
- `src/bridge/capacityWake.ts` — 容量唤醒原语
- `src/bridge/remoteBridgeCore.ts` — Env-less（无轮询）桥接核心
