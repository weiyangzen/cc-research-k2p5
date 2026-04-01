# src/cli/transports 深度研究文档

## 1. 场景与职责

`src/cli/transports` 目录是 Claude Code CLI 的**网络传输层核心模块**，负责管理与远程服务器（CCR - Claude Code Remote）的实时双向通信。该模块在以下场景中发挥关键作用：

### 1.1 核心使用场景

| 场景 | 描述 |
|------|------|
| **Remote Control (REPL Bridge)** | 用户通过 claude.ai 网页/移动端远程控制本地 CLI 会话 |
| **SDK Mode** | 作为 MCP (Model Context Protocol) 服务器与外部 IDE 集成 |
| **Daemon Mode** | 后台代理进程处理多会话工作负载 |
| **Session Resume** | 断线重连后恢复会话状态和消息历史 |

### 1.2 架构演进 (v1 → v2)

该目录实现了**双版本传输协议**以支持渐进式迁移：

- **v1 (WebSocket)**：`WebSocketTransport` + `HybridTransport` - 基于 WebSocket 的双向通信
- **v2 (CCR v2)**：`SSETransport` + `CCRClient` - 基于 SSE (Server-Sent Events) 的读取 + HTTP POST 写入

版本选择通过环境变量控制：
- `CLAUDE_CODE_USE_CCR_V2` → 启用 v2 (SSE + POST)
- `CLAUDE_CODE_POST_FOR_SESSION_INGRESS_V2` → 启用 v1.5 (WebSocket 读取 + HTTP POST 写入)

---

## 2. 功能点目的

### 2.1 传输层核心功能

```
┌─────────────────────────────────────────────────────────────────┐
│                        Transport Layer                          │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │ WebSocketTransport │  │ HybridTransport    │  │ SSETransport         │  │
│  │              │  │              │  │                      │  │
│  │ • WS 读/写   │  │ • WS 读      │  │ • SSE 读取           │  │
│  │ • 自动重连   │  │ • POST 写入  │  │ • POST 写入          │  │
│  │ • 心跳保活   │  │ • 批量上传   │  │ • 序列号追踪         │  │
│  │ • 消息缓冲   │  │ • 流事件缓冲 │  │ • 自动恢复           │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                  CCRClient (v2 核心)                     │   │
│  │  • Worker 生命周期管理 (epoch/heartbeat/state)          │   │
│  │  • 事件上传队列 (SerialBatchEventUploader)              │   │
│  │  • 流事件聚合 (text_delta 合并)                         │   │
│  │  • 内部事件持久化 (transcript 恢复)                     │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 各组件职责详解

| 组件 | 核心职责 | 关键特性 |
|------|----------|----------|
| `WebSocketTransport` | v1 基础传输 | 支持 Bun/Node 双运行时、自动重连、消息重放、ping/pong 心跳 |
| `HybridTransport` | v1.5 混合传输 | 继承 WebSocketTransport，写入改为 HTTP POST，解决并发写入冲突 |
| `SSETransport` | v2 读取通道 | SSE 帧解析、Last-Event-ID 恢复、序列号去重、活性检测 |
| `CCRClient` | v2 业务逻辑 | Worker 注册、心跳、状态上报、事件批处理、会话恢复 |
| `SerialBatchEventUploader` | 通用上传器 | 串行批量、指数退避、背压控制、无限重试 |
| `WorkerStateUploader` | 状态上传器 | PUT /worker 状态合并、RFC 7396 元数据合并 |

### 2.3 关键业务目标

1. **可靠性**：网络抖动/断线时自动恢复，消息不丢失
2. **有序性**：保证消息按序送达，避免并发写入导致的 Firestore 冲突
3. **效率**：批量上传、text_delta 合并、压缩重复事件
4. **可恢复性**：支持会话断点续传，恢复 transcript 状态

---

## 3. 具体技术实现

### 3.1 传输协议对比

| 特性 | v1 (WebSocket) | v1.5 (Hybrid) | v2 (CCR v2) |
|------|----------------|---------------|-------------|
| 读取通道 | WebSocket | WebSocket | SSE |
| 写入通道 | WebSocket | HTTP POST | HTTP POST |
| 消息格式 | NDJSON | NDJSON + POST JSON | SSE 帧 + POST JSON |
| 重连机制 | 指数退避 (10分钟预算) | 同 v1 | SSE 恢复 (Last-Event-ID) |
| 心跳 | WebSocket ping/pong | WebSocket ping/pong | HTTP POST heartbeat |
| Worker 管理 | Session Ingress | Session Ingress | CCR /worker 端点 |

### 3.2 关键流程详解

#### 3.2.1 HybridTransport 写入流程

```typescript
// HybridTransport.ts 核心流程

write(message: StdoutMessage) {
  if (message.type === 'stream_event') {
    // 1. 流事件进入 100ms 延迟缓冲
    this.streamEventBuffer.push(message)
    // 2. 启动定时器批量 flush
    this.streamEventTimer = setTimeout(() => this.flushStreamEvents(), 100)
    return
  }
  
  // 3. 非流事件：先 flush 缓冲的流事件，保证顺序
  await this.uploader.enqueue([...this.takeStreamEvents(), message])
  // 4. 等待队列排空（背压控制）
  return this.uploader.flush()
}

// SerialBatchEventUploader 内部流程
private async drain() {
  while (pending.length > 0 && !closed) {
    const batch = this.takeBatch()  // 最多 500 条
    try {
      await this.config.send(batch)  // HTTP POST
      failures = 0
    } catch (err) {
      // 失败：指数退避后重试
      failures++
      await sleep(retryDelay(failures))
      // 重新入队（放队首）
      this.pending = batch.concat(this.pending)
    }
  }
}
```

**设计要点**：
- `stream_event` 延迟 100ms 批量发送，减少 POST 次数
- 非流事件强制 flush，保证控制指令及时送达
- `SerialBatchEventUploader` 保证**单线程发送**，避免并发 Firestore 写入冲突
- 背压阈值 100,000 条，防止内存溢出

#### 3.2.2 SSETransport 连接与恢复流程

```typescript
// SSETransport.ts 连接流程

async connect() {
  // 1. 构建 SSE URL，附加序列号恢复点
  const sseUrl = new URL(this.url.href)
  if (this.lastSequenceNum > 0) {
    sseUrl.searchParams.set('from_sequence_num', String(this.lastSequenceNum))
  }
  
  // 2. 设置 Last-Event-ID 头部用于服务端恢复
  if (this.lastSequenceNum > 0) {
    headers['Last-Event-ID'] = String(this.lastSequenceNum)
  }
  
  // 3. fetch 建立 SSE 连接
  const response = await fetch(sseUrl.href, { headers, signal })
  
  // 4. 读取流并解析 SSE 帧
  await this.readStream(response.body)
}

// SSE 帧解析
private async readStream(body: ReadableStream) {
  const reader = body.getReader()
  let buffer = ''
  
  while (true) {
    const { done, value } = await reader.read()
    buffer += decoder.decode(value, { stream: true })
    
    // 解析 SSE 帧（以 \n\n 分隔）
    const { frames, remaining } = parseSSEFrames(buffer)
    buffer = remaining
    
    for (const frame of frames) {
      // 更新序列号高水位
      if (frame.id) {
        const seqNum = parseInt(frame.id, 10)
        this.lastSequenceNum = Math.max(this.lastSequenceNum, seqNum)
        // 去重检查
        if (this.seenSequenceNums.has(seqNum)) {
          logForDiagnosticsNoPII('warn', 'cli_sse_duplicate_sequence')
        }
      }
      
      // 处理事件
      this.handleSSEFrame(frame.event, frame.data)
    }
  }
}
```

**设计要点**：
- `from_sequence_num` 查询参数 + `Last-Event-ID` 头部双重恢复机制
- 序列号去重集合限制 1000 条，防止内存无限增长
- 45 秒活性超时（服务器每 15 秒发送 keepalive）
- 10 分钟重连预算，指数退避 + 抖动

#### 3.2.3 CCRClient Worker 生命周期

```typescript
// CCRClient.ts 初始化流程

async initialize(epoch?: number) {
  // 1. 从环境变量或参数获取 worker epoch
  this.workerEpoch = epoch ?? parseInt(process.env.CLAUDE_CODE_WORKER_EPOCH)
  
  // 2. 并发执行：注册 Worker + 获取历史状态
  const restoredPromise = this.getWorkerState()
  
  const result = await this.request('put', '/worker', {
    worker_status: 'idle',
    worker_epoch: this.workerEpoch,
    external_metadata: { pending_action: null, task_summary: null },
  })
  
  // 3. 启动心跳定时器（默认 20s 间隔）
  this.startHeartbeat()
  
  // 4. 返回恢复的状态（用于会话恢复）
  return restoredPromise
}

// 心跳发送
private async sendHeartbeat() {
  await this.request('post', '/worker/heartbeat', {
    session_id: this.sessionId,
    worker_epoch: this.workerEpoch,
  })
}

// 状态上报（如 requires_action）
reportState(state: SessionState, details?: RequiresActionDetails) {
  this.workerState.enqueue({
    worker_status: state,
    requires_action_details: details ? { ...details } : null,
  })
}
```

**设计要点**：
- Worker epoch 用于解决多实例冲突（新实例取代旧实例时返回 409）
- 心跳间隔 20 秒（服务器 TTL 60 秒，3 倍余量）
- 状态上报通过 `WorkerStateUploader` 合并，最多 1 个在途 + 1 个待处理
- 连续 10 次 401/403 且 token 未过期时触发退出

#### 3.2.4 流事件聚合 (text_delta 合并)

```typescript
// CCRClient.ts 流事件聚合

// 缓冲 text_delta 事件，合并为完整快照
export function accumulateStreamEvents(
  buffer: SDKPartialAssistantMessage[],
  state: StreamAccumulatorState,
): EventPayload[] {
  const out: EventPayload[] = []
  const touched = new Map<string[], CoalescedStreamEvent>()
  
  for (const msg of buffer) {
    switch (msg.event.type) {
      case 'message_start':
        // 记录消息 ID 到 scope 的映射
        state.scopeToMessage.set(scopeKey(msg), msg.event.message.id)
        state.byMessage.set(msg.event.message.id, [])
        out.push(msg)
        break
        
      case 'content_block_delta':
        if (msg.event.delta.type !== 'text_delta') {
          out.push(msg)
          break
        }
        
        // 累积文本块
        const messageId = state.scopeToMessage.get(scopeKey(msg))
        const blocks = state.byMessage.get(messageId)
        const chunks = (blocks[msg.event.index] ??= [])
        chunks.push(msg.event.delta.text)
        
        // 更新或创建快照事件
        const existing = touched.get(chunks)
        if (existing) {
          existing.event.delta.text = chunks.join('')
        } else {
          const snapshot: CoalescedStreamEvent = {
            type: 'stream_event',
            uuid: msg.uuid,
            session_id: msg.session_id,
            parent_tool_use_id: msg.parent_tool_use_id,
            event: {
              type: 'content_block_delta',
              index: msg.event.index,
              delta: { type: 'text_delta', text: chunks.join('') },
            },
          }
          touched.set(chunks, snapshot)
          out.push(snapshot)
        }
        break
    }
  }
  return out
}
```

**设计要点**：
- 同一内容块的多个 text_delta 合并为**完整快照**
- 客户端中途连接时看到的是完整文本，而非片段
- 按 `session_id:parent_tool_use_id` 分组管理消息生命周期
- 完整 assistant 消息到达时清理累积器

### 3.3 关键数据结构

#### 3.3.1 Transport 接口

```typescript
// Transport.ts (隐式接口)
interface Transport {
  // 连接管理
  connect(): Promise<void>
  close(): void
  
  // 状态查询
  isConnectedStatus(): boolean
  isClosedStatus(): boolean
  
  // 回调注册
  setOnData(callback: (data: string) => void): void
  setOnClose(callback: (closeCode?: number) => void): void
  setOnConnect(callback: () => void): void
  
  // 写入
  write(message: StdoutMessage): Promise<void>
}
```

#### 3.3.2 SSE 帧格式

```typescript
// SSETransport.ts
type SSEFrame = {
  event?: string    // 事件类型 (如 'client_event')
  id?: string       // 序列号
  data?: string     // JSON 载荷
}

// 服务端发送格式示例：
// event: client_event
// id: 123
// data: {"event_id": "...", "sequence_num": 123, "payload": {...}}
//
```

#### 3.3.3 Worker 事件类型

```typescript
// CCRClient.ts
type ClientEvent = {
  payload: EventPayload
  ephemeral?: boolean  // 流事件标记（可被合并/丢弃）
}

type WorkerEvent = {
  payload: EventPayload
  is_compaction?: boolean  // 压缩标记
  agent_id?: string
}

type InternalEvent = {
  event_id: string
  event_type: string
  payload: Record<string, unknown>
  is_compaction: boolean
  created_at: string
  agent_id?: string
}
```

### 3.4 命令/协议规范

#### 3.4.1 URL 转换规则

```typescript
// WebSocket → POST URL (HybridTransport)
// From: wss://api.example.com/v2/session_ingress/ws/<session_id>
// To:   https://api.example.com/v2/session_ingress/session/<session_id>/events

// Session URL → SSE URL (CCR v2)
// From: https://api.example.com/v1/code/sessions/<session_id>
// To:   https://api.example.com/v1/code/sessions/<session_id>/worker/events/stream

// Session URL → POST URL (CCR v2)
// From: https://api.example.com/v1/code/sessions/<session_id>
// To:   https://api.example.com/v1/code/sessions/<session_id>/worker/events
```

#### 3.4.2 环境变量配置

| 环境变量 | 作用 |
|----------|------|
| `CLAUDE_CODE_USE_CCR_V2` | 启用 v2 协议 (SSE + CCRClient) |
| `CLAUDE_CODE_POST_FOR_SESSION_INGRESS_V2` | 启用 v1.5 协议 (HybridTransport) |
| `CLAUDE_CODE_WORKER_EPOCH` | Worker 实例 epoch（用于冲突解决） |
| `CLAUDE_CODE_SESSION_ACCESS_TOKEN` | 认证令牌 |
| `CLAUDE_CODE_WEBSOCKET_AUTH_FILE_DESCRIPTOR` | 遗留认证文件描述符 |

---

## 4. 关键代码路径与文件引用

### 4.1 调用关系图

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           调用方 (Callers)                               │
├─────────────────────────────────────────────────────────────────────────┤
│  remoteIO.ts          - SDK 模式主入口，创建 Transport 和 CCRClient      │
│  replBridge.ts        - REPL Bridge 核心，管理连接生命周期               │
│  replBridgeTransport.ts - v1/v2 Transport 适配器工厂                     │
│  transportUtils.ts    - Transport 选择器 (getTransportForUrl)            │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                        src/cli/transports/                               │
├─────────────────────────────────────────────────────────────────────────┤
│  Transport.ts (隐式)   - Transport 接口定义                               │
│  WebSocketTransport.ts - v1 WebSocket 传输实现                            │
│  HybridTransport.ts    - v1.5 WS 读 + POST 写混合传输                     │
│  SSETransport.ts       - v2 SSE 读取通道                                  │
│  CCRClient.ts          - v2 Worker 生命周期和事件管理                     │
│  SerialBatchEventUploader.ts - 通用串行批量上传器                         │
│  WorkerStateUploader.ts - Worker 状态上传器                               │
│  transportUtils.ts     - Transport 工厂函数                               │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                          依赖模块 (Dependencies)                          │
├─────────────────────────────────────────────────────────────────────────┤
│  sessionIngressAuth.ts - 认证令牌获取                                    │
│  sessionState.ts       - 会话状态管理                                    │
│  sessionActivity.ts    - 会话活性回调                                    │
│  proxy.ts              - HTTP/WS 代理配置                                │
│  mtls.ts               - mTLS 配置                                       │
│  CircularBuffer.ts     - 消息环形缓冲区                                  │
│  diagLogs.ts           - 诊断日志                                        │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 关键文件索引

| 文件 | 行数 | 核心功能 | 关键导出 |
|------|------|----------|----------|
| `WebSocketTransport.ts` | 800 | v1 WebSocket 传输 | `WebSocketTransport` 类 |
| `HybridTransport.ts` | 282 | v1.5 混合传输 | `HybridTransport` 类 |
| `SSETransport.ts` | 711 | v2 SSE 读取 | `SSETransport` 类, `parseSSEFrames` |
| `CCRClient.ts` | 998 | v2 Worker 管理 | `CCRClient` 类, `accumulateStreamEvents` |
| `SerialBatchEventUploader.ts` | 275 | 批量上传器 | `SerialBatchEventUploader` 类, `RetryableError` |
| `WorkerStateUploader.ts` | 131 | 状态上传器 | `WorkerStateUploader` 类 |
| `transportUtils.ts` | 45 | Transport 工厂 | `getTransportForUrl` |

### 4.3 核心代码路径

#### 4.3.1 消息写入路径 (v2)

```
print.ts / hooks
    │
    ▼
RemoteIO.write(message)
    │
    ▼
CCRClient.writeEvent(message)
    │
    ├─ stream_event ──► streamEventBuffer (100ms 延迟)
    │                      │
    │                      ▼
    │                   flushStreamEventBuffer()
    │                      │
    │                      ▼
    │                   accumulateStreamEvents() (text_delta 合并)
    │                      │
    │                      ▼
    └─────────────────► eventUploader.enqueue()
                           │
                           ▼
                        SerialBatchEventUploader.drain()
                           │
                           ▼
                        CCRClient.request('POST', '/worker/events')
                           │
                           ▼
                        axios.post()
```

#### 4.3.2 消息读取路径 (v2)

```
SSETransport.connect()
    │
    ▼
fetch(sseUrl) ──► readStream(response.body)
                      │
                      ▼
                   parseSSEFrames(buffer)
                      │
                      ▼
                   handleSSEFrame(event, data)
                      │
                      ├─► 解析 StreamClientEvent
                      │
                      ├─► 提取 payload
                      │
                      ├─► setOnData callback ──► RemoteIO inputStream
                      │
                      └─► setOnEvent callback ──► CCRClient.reportDelivery('received')
```

#### 4.3.3 断线重连路径

```
SSETransport: 检测到连接断开
    │
    ▼
handleConnectionError()
    │
    ├─ 检查重连预算 (10分钟)
    │
    ├─ 指数退避计算延迟
    │
    ├─ refreshHeaders() 刷新认证
    │
    └─ setTimeout ──► connect() 重试

replBridge: transport.setOnClose callback
    │
    ▼
handleTransportPermanentClose()
    │
    ├─ 捕获 lastSequenceNum
    │
    ├─ wakePollLoop() 唤醒轮询
    │
    └─ reconnectEnvironmentWithSession() 环境重建
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖模块

| 模块路径 | 用途 |
|----------|------|
| `src/utils/sessionIngressAuth.ts` | 获取/刷新 session ingress 认证令牌 |
| `src/utils/sessionState.ts` | 会话状态管理（idle/running/requires_action）|
| `src/utils/sessionActivity.ts` | 注册会话活性回调（keepalive 触发）|
| `src/utils/proxy.ts` | HTTP/HTTPS/WebSocket 代理配置 |
| `src/utils/mtls.ts` | mTLS 证书配置 |
| `src/utils/CircularBuffer.ts` | WebSocket 消息环形缓冲区 |
| `src/utils/diagLogs.ts` | PII-free 诊断日志记录 |
| `src/utils/debug.ts` | 调试日志记录 |
| `src/bridge/replBridgeTransport.ts` | v1/v2 Transport 适配器 |

### 5.2 外部依赖包

| 包名 | 用途 |
|------|------|
| `axios` | HTTP POST 请求 |
| `ws` | Node.js WebSocket 客户端 |
| `@modelcontextprotocol/sdk` | MCP 协议类型定义 |

### 5.3 服务端交互端点 (CCR v2)

| 方法 | 端点 | 用途 | 实现位置 |
|------|------|------|----------|
| PUT | `/sessions/{id}/worker` | Worker 注册/状态更新 | CCRClient.request |
| POST | `/sessions/{id}/worker/heartbeat` | 心跳保活 | CCRClient.sendHeartbeat |
| POST | `/sessions/{id}/worker/events` | 客户端事件上传 | eventUploader.send |
| POST | `/sessions/{id}/worker/internal-events` | 内部事件上传 | internalEventUploader.send |
| GET | `/sessions/{id}/worker/internal-events` | 读取内部事件（会话恢复）| CCRClient.readInternalEvents |
| POST | `/sessions/{id}/worker/events/delivery` | 投递状态上报 | deliveryUploader.send |
| GET | `/sessions/{id}/worker/events/stream` | SSE 事件流订阅 | SSETransport.connect |

### 5.4 配置与开关

| 配置项 | 来源 | 默认值 | 说明 |
|--------|------|--------|------|
| `heartbeatIntervalMs` | 构造函数参数 | 20,000ms | CCR v2 心跳间隔 |
| `maxBatchSize` | SerialBatchEventUploader 配置 | 100 (v2) / 500 (v1.5) | 每批最大事件数 |
| `maxQueueSize` | SerialBatchEventUploader 配置 | 100,000 | 队列背压阈值 |
| `STREAM_EVENT_FLUSH_INTERVAL_MS` | 常量 | 100ms | 流事件缓冲窗口 |
| `RECONNECT_GIVE_UP_MS` | 常量 | 600,000ms (10分钟) | 重连预算 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 高优先级风险

| 风险 | 影响 | 缓解措施 | 代码位置 |
|------|------|----------|----------|
| **Epoch 冲突未正确处理** | 多实例竞争可能导致消息丢失或重复 | 409 响应触发 onEpochMismatch 退出 | CCRClient.ts:586-674 |
| **JWT 过期未刷新** | 长会话可能因 token 过期断开 | 检查 token exp 字段，10 次 401 后退出 | CCRClient.ts:589-613 |
| **SSE 序列号回退** | 会话重建时若 seq 未重置会丢失事件 | reusedPriorSession 时重置 seq | replBridge.ts:805 |
| **背压死锁** | 队列满时 enqueue 阻塞可能导致死锁 | maxQueueSize 设置较大值 (100k) | HybridTransport.ts:85 |

#### 6.1.2 边界情况

```typescript
// 1. 消息 UUID 重复导致服务器断开连接
// - 初始消息重放时若未过滤已发送 UUID
// - 缓解：initialMessageUUIDs + recentPostedUUIDs 双重去重

// 2. 系统睡眠/唤醒检测
// - 重连间隔 > 60s 时判定为睡眠，重置重连预算
// - 代码：WebSocketTransport.ts:476-488

// 3. 进程暂停检测（ping 间隔）
// - tick 间隔 > 60s 时强制重连
// - 代码：WebSocketTransport.ts:724-734

// 4. 流事件累积器内存泄漏
// - message_start 未到达时 delta 事件累积
// - 缓解：完整 assistant 消息到达时清理
// - 代码：CCRClient.ts:747-749
```

### 6.2 改进建议

#### 6.2.1 架构层面

| 建议 | 优先级 | 说明 |
|------|--------|------|
| 统一 Transport 接口 | 中 | 当前 v1/v2 接口不完全一致，建议抽象统一接口 |
| 提取公共重试逻辑 | 中 | SerialBatchEventUploader 和 SSETransport 有重复的重试/退避逻辑 |
| 支持可插拔序列化 | 低 | 当前固定使用 JSON，未来可能需要二进制协议 |

#### 6.2.2 可靠性增强

| 建议 | 优先级 | 说明 |
|------|--------|------|
| 添加端到端消息确认 | 高 | 当前仅依赖 transport 层确认，应用层需显式 ack |
| 持久化待发送队列 | 中 | 进程崩溃时丢失未发送消息，可本地持久化 |
| 更细粒度的错误分类 | 中 | 当前网络错误和逻辑错误混用，建议细分错误类型 |

#### 6.2.3 可观测性

| 建议 | 优先级 | 说明 |
|------|--------|------|
| 添加消息延迟指标 | 中 | 记录消息从生成到发送的延迟分布 |
| 添加队列深度指标 | 低 | 实时监控 SerialBatchEventUploader 队列深度 |
| 添加重连原因追踪 | 低 | 区分网络错误、服务器拒绝、客户端主动关闭 |

#### 6.2.4 性能优化

| 建议 | 优先级 | 说明 |
|------|--------|------|
| 流事件压缩 | 低 | text_delta 合并后仍有压缩空间 |
| 批量读取优化 | 低 | readInternalEvents 分页读取可并行化 |
| 连接预热 | 低 | 预测性建立 SSE 连接减少延迟 |

### 6.3 测试建议

```typescript
// 建议补充的测试场景：

// 1. 序列号恢复测试
// - 模拟断线后重连，验证 from_sequence_num 正确传递
// - 验证重复序列号事件被正确过滤

// 2. Epoch 冲突测试
// - 模拟 409 响应，验证 onEpochMismatch 被正确触发

// 3. 背压测试
// - 模拟网络延迟，验证 enqueue 阻塞行为
// - 验证 maxConsecutiveFailures 后批次被丢弃

// 4. 流事件合并测试
// - 验证多个 text_delta 合并为完整快照
// - 验证 message_start 缺失时的降级行为

// 5. 睡眠恢复测试
// - 模拟系统睡眠 > 60s，验证重连预算重置
```

---

## 7. 总结

`src/cli/transports` 是 Claude Code CLI 的网络通信核心，实现了从 v1 WebSocket 到 v2 SSE+HTTP 的渐进式演进。其设计重点在于：

1. **可靠性**：多层重试、指数退避、会话恢复机制
2. **有序性**：串行批量上传避免并发冲突
3. **效率**：流事件缓冲合并、批量上传
4. **可恢复性**：序列号追踪、Worker epoch 管理

代码结构清晰，职责分离明确，但在统一抽象和可观测性方面仍有改进空间。
