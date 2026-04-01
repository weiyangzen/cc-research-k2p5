# WebSocketTransport.ts 深度研究文档

## 1. 场景与职责

### 1.1 核心定位
`WebSocketTransport` 是 Claude Code CLI 的**WebSocket 传输层基础实现**，提供全双工、低延迟的实时通信能力。它是所有传输层的基类（`HybridTransport` 继承它），也是 CCR v1 协议的默认传输方式。

### 1.2 使用场景
- **CCR v1 模式**: 默认传输方式（当 `CLAUDE_CODE_USE_CCR_V2` 和 `CLAUDE_CODE_POST_FOR_SESSION_INGRESS_V2` 都未设置）
- **实时双向通信**: 需要低延迟读写的场景
- **本地开发环境**: 无 Cloudflare 超时限制的环境

### 1.3 架构角色
```
┌─────────────────────────────────────────────────────────────────┐
│                      WebSocketTransport                          │
├─────────────────────────────────────────────────────────────────┤
│  核心能力                                                         │
│  ├── 双运行时支持 (Bun + Node.js)                                 │
│  │   ├── Bun: 原生 WebSocket (globalThis.WebSocket)              │
│  │   └── Node: ws 库 (npm:ws)                                    │
│  │                                                              │
│  ├── 自动重连                                                    │
│  │   ├── 指数退避 (1s → 30s)                                     │
│  │   ├── 时间预算 (10 分钟)                                       │
│  │   ├── 睡眠检测 (60s 间隔)                                      │
│  │   └── 消息回放 (CircularBuffer)                                │
│  │                                                              │
│  ├── 连接健康检测                                                │
│  │   ├── Ping/Pong (10s 间隔)                                    │
│  │   ├── 睡眠检测 (ping 间隔异常)                                  │
│  │   └── 活性超时处理                                             │
│  │                                                              │
│  ├── 代理穿透                                                    │
│  │   ├── HTTP_PROXY/HTTPS_PROXY 支持                             │
│  │   ├── NO_PROXY 支持                                           │
│  │   └── mTLS 支持                                               │
│  │                                                              │
│  └── 消息缓冲与回放                                              │
│      ├── CircularBuffer (默认 1000 条)                           │
│      ├── X-Last-Request-Id 头                                   │
│      └── 服务器确认后清理                                          │
│                                                                  │
│  状态管理                                                         │
│  ├── 状态机: idle/connected/reconnecting/closing/closed          │
│  ├── 重连计数器                                                  │
│  └── 活动计时器 (诊断 Cloudflare 超时)                             │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 双运行时支持 (Bun + Node.js)

#### 2.1.1 为什么需要双运行时？
- **Bun**: 更快的启动速度，原生 WebSocket 支持
- **Node.js**: 更广泛的兼容性，成熟的生态
- **运行时检测**: `typeof Bun !== 'undefined'`

#### 2.1.2 差异处理
| 特性 | Bun | Node.js |
|-----|-----|---------|
| WebSocket 类 | `globalThis.WebSocket` | `ws` 库 |
| 代理配置 | `proxy` 选项 | `agent` 选项 |
| TLS 配置 | `tls` 选项 | 展开运算符 |
| 事件监听 | `addEventListener` | `on` 方法 |
| Pong 事件 | `'pong'` 事件 | `'pong'` 事件 |
| 升级响应头 | 不支持 | `upgradeReq.headers` |

### 2.2 自动重连机制

#### 2.2.1 重连触发条件
- WebSocket 连接意外关闭（非 1000/1001）
- Ping/Pong 超时（未收到 Pong）
- 睡眠检测（进程暂停后恢复）

#### 2.2.2 重连策略
```
延迟计算: min(1000 * 2^(attempts-1), 30000) + jitter

尝试 1: ~1000ms
尝试 2: ~2000ms
尝试 3: ~4000ms
尝试 4: ~8000ms
尝试 5+: ~16000-30000ms (封顶)

总预算: 10 分钟 (RECONNECT_GIVE_UP_MS)
```

#### 2.2.3 睡眠检测
```typescript
// 检测系统睡眠/唤醒
if (now - this.lastReconnectAttemptTime > SLEEP_DETECTION_THRESHOLD_MS) {
  // 60s 间隔异常，可能是笔记本合盖
  this.reconnectStartTime = now  // 重置预算
  this.reconnectAttempts = 0     // 重置计数
}
```

### 2.3 消息缓冲与回放

#### 2.3.1 目的
- 连接断开期间发送的消息不会丢失
- 重连后自动回放未确认的消息
- 服务器通过 `X-Last-Request-Id` 去重

#### 2.3.2 实现
```typescript
// 发送时缓冲
async write(message: StdoutMessage): Promise<void> {
  if ('uuid' in message && typeof message.uuid === 'string') {
    this.messageBuffer.add(message)
    this.lastSentId = message.uuid
  }
  // ...
}

// 重连后回放
private replayBufferedMessages(lastId: string): void {
  // 1. 根据服务器确认的 lastId 清理已确认消息
  // 2. 发送剩余未确认消息
  // 3. 不清空 buffer，等待下次确认
}
```

### 2.4 连接健康检测

#### 2.4.1 Ping/Pong 机制
```
每 10 秒:
  1. 检查上次 Pong 是否收到
  2. 未收到 → 连接死亡 → 触发重连
  3. 收到 → 发送新 Ping，重置 pongReceived = false
```

#### 2.4.2 睡眠检测（Ping 间隔）
```typescript
// 检测进程暂停（如笔记本合盖）
const gap = now - lastTickTime
if (gap > SLEEP_DETECTION_THRESHOLD_MS) {
  // 10s 间隔变成了 60s+，进程可能被暂停
  // 连接很可能已死，直接重连
  this.handleConnectionError()
}
```

### 2.5 代理与 mTLS 支持

#### 2.5.1 代理配置
- 支持 `HTTP_PROXY`/`HTTPS_PROXY` 环境变量
- 支持 `NO_PROXY` 绕过规则
- Bun 和 Node.js 使用不同的代理配置方式

#### 2.5.2 mTLS 配置
- 通过 `CLAUDE_CODE_CLIENT_CERT`/`CLAUDE_CODE_CLIENT_KEY` 配置
- 支持密钥密码 `CLAUDE_CODE_CLIENT_KEY_PASSPHRASE`
- 支持自定义 CA 证书

---

## 3. 具体技术实现

### 3.1 关键配置常量

```typescript
const DEFAULT_MAX_BUFFER_SIZE = 1000           // 消息缓冲大小
const DEFAULT_BASE_RECONNECT_DELAY = 1000      // 重连基础延迟
const DEFAULT_MAX_RECONNECT_DELAY = 30000      // 重连最大延迟
const DEFAULT_RECONNECT_GIVE_UP_MS = 600_000   // 重连总预算 (10分钟)
const DEFAULT_PING_INTERVAL = 10000            // Ping 间隔
const DEFAULT_KEEPALIVE_INTERVAL = 300_000     // Keepalive 帧间隔 (5分钟)
const SLEEP_DETECTION_THRESHOLD_MS = 60000     // 睡眠检测阈值

// 永久关闭码（不重连）
const PERMANENT_CLOSE_CODES = new Set([
  1002, // 协议错误
  4001, // session 过期/未找到
  4003, // 未授权
])
```

### 3.2 状态机

```
                    ┌─────────┐
         ┌─────────►│  idle   │◄────────┐
         │          └────┬────┘         │
         │               │ connect()    │ close()
         │               ▼              │
         │          ┌─────────┐         │
         │    ┌────►│connected│─────────┤
         │    │     └────┬────┘         │
         │    │          │ 断开          │
         │    │          ▼              │
         │    │     ┌──────────┐        │
         └────┘─────┤reconnecting│───────┘
              预算耗尽└──────────┘
                         │
                         ▼
                    ┌─────────┐
                    │  closed │
                    └─────────┘
```

### 3.3 双运行时连接实现

```typescript
async connect(): Promise<void> {
  // 构建请求头
  const headers = { ...this.headers }
  if (this.lastSentId) {
    headers['X-Last-Request-Id'] = this.lastSentId
  }

  if (typeof Bun !== 'undefined') {
    // ===== Bun 运行时 =====
    const ws = new globalThis.WebSocket(this.url.href, {
      headers,
      proxy: getWebSocketProxyUrl(this.url.href),
      tls: getWebSocketTLSOptions() || undefined,
    } as unknown as string[])
    
    this.ws = ws
    this.isBunWs = true
    
    // 使用 addEventListener
    ws.addEventListener('open', this.onBunOpen)
    ws.addEventListener('message', this.onBunMessage)
    ws.addEventListener('error', this.onBunError)
    ws.addEventListener('close', this.onBunClose)
    ws.addEventListener('pong', this.onPong)
    
  } else {
    // ===== Node.js 运行时 =====
    const { default: WS } = await import('ws')
    const ws = new WS(this.url.href, {
      headers,
      agent: getWebSocketProxyAgent(this.url.href),
      ...getWebSocketTLSOptions(),
    })
    
    this.ws = ws
    this.isBunWs = false
    
    // 使用 on 方法
    ws.on('open', this.onNodeOpen)
    ws.on('message', this.onNodeMessage)
    ws.on('error', this.onNodeError)
    ws.on('close', this.onNodeClose)
    ws.on('pong', this.onPong)
  }
}
```

### 3.4 事件处理器（类属性箭头函数）

```typescript
// 使用类属性箭头函数，确保 this 绑定且可移除监听

// === Bun 处理器 ===
private onBunOpen = () => {
  this.handleOpenEvent()
  // Bun 不支持 upgradeReq，回放所有缓冲消息
  if (this.lastSentId) {
    this.replayBufferedMessages('')
  }
}

private onBunMessage = (event: MessageEvent) => {
  const message = typeof event.data === 'string' 
    ? event.data 
    : String(event.data)
  this.lastActivityTime = Date.now()
  this.onData?.(message)
}

private onBunClose = (event: CloseEvent) => {
  this.handleConnectionError(event.code)
}

// === Node 处理器 ===
private onNodeOpen = () => {
  const ws = this.ws
  this.handleOpenEvent()
  if (!ws) return
  
  // Node ws 支持 upgradeReq，可读取服务器确认的 lastId
  const nws = ws as unknown as WsWebSocket & {
    upgradeReq?: { headers?: Record<string, string> }
  }
  const serverLastId = nws.upgradeReq?.headers?.['x-last-request-id']
  this.replayBufferedMessages(serverLastId ?? '')
}

private onNodeMessage = (data: Buffer) => {
  const message = data.toString()
  this.lastActivityTime = Date.now()
  this.onData?.(message)
}

private onNodeClose = (code: number, _reason: Buffer) => {
  this.handleConnectionError(code)
}

// === 共享处理器 ===
private onPong = () => {
  this.pongReceived = true
}
```

### 3.5 消息回放实现

```typescript
private replayBufferedMessages(lastId: string): void {
  const messages = this.messageBuffer.toArray()
  if (messages.length === 0) return

  // 1. 找到服务器确认的位置
  let startIndex = 0
  if (lastId) {
    const lastConfirmedIndex = messages.findIndex(
      m => 'uuid' in m && m.uuid === lastId
    )
    if (lastConfirmedIndex >= 0) {
      startIndex = lastConfirmedIndex + 1
      // 清理已确认消息
      const remaining = messages.slice(startIndex)
      this.messageBuffer.clear()
      this.messageBuffer.addAll(remaining)
    }
  }

  // 2. 发送未确认消息
  const messagesToReplay = messages.slice(startIndex)
  for (const message of messagesToReplay) {
    const line = jsonStringify(message) + '\n'
    const success = this.sendLine(line)
    if (!success) {
      this.handleConnectionError()
      break
    }
  }
  // 注意: 不清空 buffer，等待下次确认
}
```

### 3.6 Ping/Pong 实现

```typescript
private startPingInterval(): void {
  this.stopPingInterval()
  this.pongReceived = true
  let lastTickTime = Date.now()

  this.pingInterval = setInterval(() => {
    if (this.state !== 'connected' || !this.ws) return

    const now = Date.now()
    const gap = now - lastTickTime
    lastTickTime = now

    // 睡眠检测
    if (gap > SLEEP_DETECTION_THRESHOLD_MS) {
      this.handleConnectionError()
      return
    }

    // Pong 超时检测
    if (!this.pongReceived) {
      this.handleConnectionError()
      return
    }

    // 发送新 Ping
    this.pongReceived = false
    this.ws.ping?.()
  }, DEFAULT_PING_INTERVAL)
}
```

### 3.7 Keepalive 帧

```typescript
const KEEP_ALIVE_FRAME = '{"type":"keep_alive"}\n'

private startKeepaliveInterval(): void {
  this.stopKeepaliveInterval()
  
  // CCR 会话使用 sessionActivity 心跳，不需要 keepalive 帧
  if (isEnvTruthy(process.env.CLAUDE_CODE_REMOTE)) {
    return
  }
  
  this.keepAliveInterval = setInterval(() => {
    if (this.state === 'connected' && this.ws) {
      this.ws.send(KEEP_ALIVE_FRAME)
      this.lastActivityTime = Date.now()
    }
  }, DEFAULT_KEEPALIVE_INTERVAL)
}
```

### 3.8 重连逻辑

```typescript
private handleConnectionError(closeCode?: number): void {
  this.doDisconnect()

  if (this.state === 'closing' || this.state === 'closed') return

  // 处理 4003 未授权（可能 token 已刷新）
  let headersRefreshed = false
  if (closeCode === 4003 && this.refreshHeaders) {
    const freshHeaders = this.refreshHeaders()
    if (freshHeaders.Authorization !== this.headers.Authorization) {
      Object.assign(this.headers, freshHeaders)
      headersRefreshed = true
    }
  }

  // 永久关闭码（且未刷新头）→ 不重连
  if (closeCode != null && PERMANENT_CLOSE_CODES.has(closeCode) && !headersRefreshed) {
    this.state = 'closed'
    this.onCloseCallback?.(closeCode)
    return
  }

  // 自动重连禁用 → 直接关闭
  if (!this.autoReconnect) {
    this.state = 'closed'
    this.onCloseCallback?.(closeCode)
    return
  }

  // 检查时间预算
  const now = Date.now()
  if (!this.reconnectStartTime) {
    this.reconnectStartTime = now
  }

  // 睡眠检测
  if (this.lastReconnectAttemptTime && 
      now - this.lastReconnectAttemptTime > SLEEP_DETECTION_THRESHOLD_MS) {
    this.reconnectStartTime = now
    this.reconnectAttempts = 0
  }
  this.lastReconnectAttemptTime = now

  const elapsed = now - this.reconnectStartTime
  if (elapsed < DEFAULT_RECONNECT_GIVE_UP_MS) {
    // 计算退避延迟
    this.reconnectAttempts++
    const baseDelay = Math.min(
      DEFAULT_BASE_RECONNECT_DELAY * Math.pow(2, this.reconnectAttempts - 1),
      DEFAULT_MAX_RECONNECT_DELAY
    )
    const delay = baseDelay + baseDelay * 0.25 * (2 * Math.random() - 1)

    // 刷新头后调度重连
    if (!headersRefreshed && this.refreshHeaders) {
      Object.assign(this.headers, this.refreshHeaders())
    }

    this.reconnectTimer = setTimeout(() => {
      this.reconnectTimer = null
      void this.connect()
    }, delay)
  } else {
    // 预算耗尽
    this.state = 'closed'
    this.onCloseCallback?.(closeCode)
  }
}
```

### 3.9 清理与断开

```typescript
private removeWsListeners(ws: WebSocketLike): void {
  if (this.isBunWs) {
    const nws = ws as unknown as globalThis.WebSocket
    nws.removeEventListener('open', this.onBunOpen)
    nws.removeEventListener('message', this.onBunMessage)
    nws.removeEventListener('error', this.onBunError)
    nws.removeEventListener('close', this.onBunClose)
    nws.removeEventListener('pong' as 'message', this.onPong)
  } else {
    const nws = ws as unknown as WsWebSocket
    nws.off('open', this.onNodeOpen)
    nws.off('message', this.onNodeMessage)
    nws.off('error', this.onNodeError)
    nws.off('close', this.onNodeClose)
    nws.off('pong', this.onPong)
  }
}

protected doDisconnect(): void {
  this.stopPingInterval()
  this.stopKeepaliveInterval()
  unregisterSessionActivityCallback()

  if (this.ws) {
    this.removeWsListeners(this.ws)  // 先移除监听，避免内存泄漏
    this.ws.close()
    this.ws = null
  }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖关系

```
WebSocketTransport.ts
├── 实现: Transport 接口
├── 依赖: CircularBuffer.ts (消息缓冲)
├── 依赖: debug.ts (logForDebugging)
├── 依赖: diagLogs.ts (logForDiagnosticsNoPII)
├── 依赖: envUtils.ts (isEnvTruthy)
├── 依赖: mtls.ts (getWebSocketTLSOptions)
├── 依赖: proxy.ts (getWebSocketProxyAgent, getWebSocketProxyUrl)
├── 依赖: sessionActivity.ts (registerSessionActivityCallback)
├── 依赖: slowOperations.ts (jsonStringify)
├── 依赖: analytics/index.ts (logEvent)
└── 类型: StdoutMessage from entrypoints/sdk/controlTypes.ts
```

### 4.2 关键调用链

#### 连接路径
```
1. transport.connect()
   ↓
2. 运行时检测 (Bun vs Node)
   ↓
3. 创建 WebSocket 实例
   ├── Bun: new globalThis.WebSocket()
   └── Node: new (await import('ws')).default()
   ↓
4. 绑定事件处理器
   ↓
5. onOpen → handleOpenEvent()
   ├── 启动 Ping 定时器
   ├── 启动 Keepalive 定时器
   └── replayBufferedMessages()
```

#### 写入路径
```
1. transport.write(message)
   ↓
2. 添加到 CircularBuffer（如果有 uuid）
   ↓
3. sendLine(jsonStringify(message) + '\n')
   ↓
4. ws.send(line)
   └── 更新 lastActivityTime
```

#### 断开/重连路径
```
1. onClose / onError / ping 超时
   ↓
2. handleConnectionError(closeCode)
   ├── doDisconnect() - 清理资源
   ├── 检查永久关闭码
   ├── 检查时间预算
   └── scheduleReconnect() - 指数退避
```

### 4.3 诊断日志事件

| 事件名称 | 级别 | 触发条件 |
|---------|------|---------|
| `cli_websocket_connect_opening` | info | 开始连接 |
| `cli_websocket_connect_connected` | info | 连接成功 |
| `cli_websocket_connect_failed` | error | 连接失败（状态错误）|
| `cli_websocket_connect_error` | error | 连接异常 |
| `cli_websocket_connect_closed` | error | 连接关闭 |
| `cli_websocket_disconnected` | info | 断开连接 |
| `cli_websocket_reconnect_attempt` | error | 重连尝试 |
| `cli_websocket_reconnect_exhausted` | error | 重连预算耗尽 |
| `cli_websocket_permanent_close` | error | 永久关闭码 |
| `cli_websocket_sleep_detected` | info | 睡眠检测 |
| `cli_websocket_sleep_detected_on_ping` | info | ping 间隔异常 |
| `cli_websocket_pong_timeout` | error | Pong 超时 |
| `cli_websocket_ping_failed` | error | Ping 发送失败 |
| `cli_websocket_message_received` | info | 收到消息 |
| `cli_websocket_send_not_connected` | info | 发送时未连接 |
| `cli_websocket_send_error` | error | 发送错误 |
| `cli_websocket_evicted_confirmed_messages` | info | 清理已确认消息 |
| `cli_websocket_no_messages_to_replay` | info | 无消息需要回放 |
| `cli_websocket_messages_to_replay` | info | 回放消息 |

### 4.4 Bridge 模式遥测

当 `isBridge = true` 时，额外发送：
- `tengu_ws_transport_closed`: 连接关闭时
- `tengu_ws_transport_reconnecting`: 重连时
- `tengu_ws_transport_reconnected`: 重连成功时

包含字段：closeCode, msSinceLastActivity, wasConnected, reconnectAttempts, downtimeMs

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 | 版本要求 |
|-----|------|---------|
| `ws` | Node.js WebSocket 实现 | ^8.x |
| `CircularBuffer` | 消息缓冲 | 内部模块 |

### 5.2 环境变量依赖

| 变量名 | 用途 | 必需 |
|-------|------|------|
| `CLAUDE_CODE_REMOTE` | 禁用 keepalive 帧 | 可选 |
| `CLAUDE_CODE_CLIENT_CERT` | mTLS 客户端证书 | 可选 |
| `CLAUDE_CODE_CLIENT_KEY` | mTLS 客户端密钥 | 可选 |
| `HTTP_PROXY`/`HTTPS_PROXY` | 代理配置 | 可选 |
| `NO_PROXY` | 代理绕过 | 可选 |

### 5.3 服务端交互

| 端点 | 协议 | 用途 |
|-----|------|------|
| `wss://host/v2/session_ingress/ws/{id}` | WebSocket | 双向通信 |

### 5.4 消息格式

```typescript
// 发送消息（换行分隔 JSON）
{"type":"...","uuid":"...",...}\n
// 接收消息（同样是换行分隔 JSON）
{"type":"...",...}\n
// Keepalive 帧
{"type":"keep_alive"}\n
// Ping/Pong 是 WebSocket 控制帧，无应用层数据
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: Cloudflare 100 秒空闲超时
- **场景**: 无数据传输 100 秒后，Cloudflare 会 RST 连接
- **症状**: closeCode 1006，msSinceLastActivity ≈ 300000
- **缓解**: 
  - 5 分钟 keepalive 帧（但可能不够）
  - sessionActivity 心跳（CCR 模式）
- **建议**: 缩短 keepalive 间隔或改用 SSETransport

#### 风险 2: 内存泄漏（事件监听）
- **场景**: 每次重连创建新的 WebSocket 实例
- **风险**: 旧实例的事件监听未移除，导致内存泄漏
- **缓解**: `removeWsListeners()` 在 `doDisconnect()` 中调用
- **验证**: 注释提到" Mirrors the pattern in src/utils/mcpWebSocketTransport.ts"

#### 风险 3: 消息缓冲溢出
- **场景**: 高频写入 + 长时间断开
- **风险**: CircularBuffer (1000 条) 满后旧消息被丢弃
- **缓解**: 1000 条通常足够（重连通常在秒级完成）
- **建议**: 监控 `messageBuffer.length()`

#### 风险 4: Bun 与 Node 行为差异
- **场景**: 升级响应头（Bun 不支持）
- **影响**: Bun 运行时无法精确清理已确认消息
- **缓解**: Bun 时回放所有缓冲消息，依赖服务器去重
- **风险**: 更多重复消息，但正确性有保障

### 6.2 边界条件

| 边界 | 行为 |
|-----|------|
| 连接时无网络 | 立即失败，触发重连 |
| 发送时未连接 | 缓冲消息，返回 false |
| 发送时抛出异常 | 触发 handleConnectionError |
| 1000/1001 关闭码 | 干净关闭，不重连 |
| 1002/4001/4003 | 永久关闭，不重连（除非 4003 且头已刷新）|
| autoReconnect = false | 任何断开都进入 closed |
| 10 分钟重连预算耗尽 | 进入 closed |
| close() 调用 | 清理所有资源，停止重连 |

### 6.3 改进建议

#### 建议 1: 可配置的缓冲大小
```typescript
// 当前硬编码
const DEFAULT_MAX_BUFFER_SIZE = 1000

// 建议构造函数参数化
constructor(options?: {
  maxBufferSize?: number
  // ...
}) {
  this.messageBuffer = new CircularBuffer(
    options?.maxBufferSize ?? DEFAULT_MAX_BUFFER_SIZE
  )
}
```

#### 建议 2: 消息丢弃通知
```typescript
// CircularBuffer 满时丢弃旧消息，当前无通知
// 建议:
onBufferOverflow?: (droppedCount: number) => void
```

#### 建议 3: 更智能的 keepalive
```typescript
// 当前: 固定 5 分钟间隔
// 建议: 根据环境动态调整
const keepaliveInterval = isCloudflareEnvironment() 
  ? 60000  // 1 分钟（Cloudflare）
  : 300000 // 5 分钟（其他）
```

#### 建议 4: 重连预算可配置
```typescript
// 当前硬编码 10 分钟
const DEFAULT_RECONNECT_GIVE_UP_MS = 600_000

// 建议构造函数参数化
options?.reconnectGiveUpMs ?? DEFAULT_RECONNECT_GIVE_UP_MS
```

#### 建议 5: 连接质量指标
```typescript
// 添加更多诊断指标
logForDiagnosticsNoPII('info', 'cli_websocket_connection_stats', {
  totalReconnects: this.totalReconnects,
  avgReconnectDelayMs: this.avgReconnectDelay,
  bufferOverflowCount: this.bufferOverflowCount,
})
```

### 6.4 测试建议

| 测试场景 | 验证点 |
|---------|--------|
| Bun 运行时 | 连接、发送、接收、重连 |
| Node 运行时 | 连接、发送、接收、重连 |
| 消息回放 | 重连后正确回放未确认消息 |
| 服务器确认清理 | 收到 X-Last-Request-Id 后清理缓冲 |
| Ping/Pong | 超时检测工作 |
| 睡眠检测 | 进程暂停后正确重连 |
| 永久关闭码 | 1002/4001/4003 不重连 |
| 4003 + 刷新头 | token 刷新后允许重连 |
| 代理连接 | HTTP_PROXY 正确生效 |
| mTLS 连接 | 客户端证书正确发送 |
| 背压 | 高频写入时 buffer 行为 |

---

## 7. 相关文件索引

| 文件路径 | 关系 | 说明 |
|---------|------|------|
| `src/cli/transports/HybridTransport.ts` | 子类 | 继承 WebSocketTransport，覆盖写入通道 |
| `src/cli/transports/Transport.ts` | 接口 | Transport 接口定义 |
| `src/cli/transports/transportUtils.ts` | 使用方 | 运输层工厂 |
| `src/utils/CircularBuffer.ts` | 依赖 | 循环缓冲区 |
| `src/utils/mtls.ts` | 依赖 | mTLS 配置 |
| `src/utils/proxy.ts` | 依赖 | 代理配置 |
| `src/utils/sessionActivity.ts` | 依赖 | 会话活动跟踪 |
| `src/utils/debug.ts` | 依赖 | 调试日志 |
| `src/utils/diagLogs.ts` | 依赖 | 诊断日志 |
| `src/services/analytics/index.ts` | 依赖 | 遥测事件 |
