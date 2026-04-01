# SSETransport.ts 深度研究文档

## 1. 场景与职责

### 1.1 核心定位
`SSETransport` 是 Claude Code CLI 的 **Server-Sent Events (SSE) 传输层实现**，用于 CCR (Claude Code Remote) v2 协议。它采用 **SSE 读取 + HTTP POST 写入**的混合架构，是 WebSocket 的轻量级替代方案。

### 1.2 使用场景
- **CCR v2 模式**: 当环境变量 `CLAUDE_CODE_USE_CCR_V2` 启用时使用
- **Cloudflare 环境**: 规避 Cloudflare 100 秒空闲超时限制
- **防火墙限制环境**: SSE 基于 HTTP，更容易穿透企业防火墙
- **多会话并发**: 支持并发多会话，每个会话独立认证

### 1.3 架构角色
```
┌─────────────────────────────────────────────────────────────────┐
│                         SSETransport                             │
├─────────────────────────────────────────────────────────────────┤
│  读取通道 (SSE - Server-Sent Events)                              │
│  ├── fetch() 建立长连接                                           │
│  ├── ReadableStream 增量解析                                       │
│  ├── SSE Frame 解析器 (parseSSEFrames)                            │
│  ├── 自动重连 + Last-Event-ID 恢复                                 │
│  └── 活性检测 (45s 超时)                                          │
│                                                                  │
│  写入通道 (HTTP POST)                                             │
│  ├── 独立 POST 端点                                               │
│  ├── 指数退避重试 (最多 10 次)                                     │
│  └── 认证头动态刷新                                               │
│                                                                  │
│  状态管理                                                         │
│  ├── 序列号追踪 (sequence_num)                                    │
│  ├── 重复帧去重 (seenSequenceNums)                                │
│  └── 连接状态机 (idle/connected/reconnecting/closing/closed)       │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 SSE 读取通道

#### 2.1.1 为什么选择 SSE？
| 特性 | WebSocket | SSE |
|-----|-----------|-----|
| 协议基础 | TCP + WebSocket 握手 | HTTP/1.1 或 HTTP/2 |
| 方向 | 双向 | 服务器→客户端单向 |
| 重连恢复 | 需自定义 | 原生 Last-Event-ID |
| 防火墙穿透 | 可能受阻 | HTTP 端口通常开放 |
| 浏览器支持 | 需处理兼容 | 原生 EventSource |
| Cloudflare 超时 | 100s 空闲超时 | 无此限制 |

#### 2.1.2 帧格式解析
SSE 协议使用纯文本格式：
```
event: client_event
id: 123
data: {"event_id":"...","sequence_num":123,"payload":{...}}

:keepalive

event: client_event
id: 124
data: {...}
```

### 2.2 自动重连与恢复

#### 2.2.1 重连策略
```
连接断开
    │
    ▼
┌─────────────────┐
│ 指数退避重连     │
│ • 基础延迟: 1s  │
│ • 最大延迟: 30s │
│ • 抖动: ±25%    │
└─────────────────┘
    │
    ▼
┌─────────────────┐     ┌─────────────────┐
│ 发送恢复参数     │────►│ from_sequence_num│
│                 │     │ Last-Event-ID    │
└─────────────────┘     └─────────────────┘
```

#### 2.2.2 时间预算机制
- **总预算**: 10 分钟 (`RECONNECT_GIVE_UP_MS = 600_000`)
- 超过预算后进入 `closed` 状态，不再重连
- 每次重连前刷新认证头（支持动态 token 更新）

### 2.3 序列号追踪与去重

#### 2.3.1 目的
- 服务器可能在重连后重发部分事件
- 客户端需要识别并跳过已处理的事件

#### 2.3.2 实现
```typescript
private lastSequenceNum = 0              // 高水位标记
private seenSequenceNums = new Set<number>()  // 已见序列号集合

// 去重逻辑
if (this.seenSequenceNums.has(seqNum)) {
  logForDebugging(`DUPLICATE frame seq=${seqNum}`)
  return  // 跳过重复帧
}

// 内存保护: 超过 1000 条时清理旧条目
if (this.seenSequenceNums.size > 1000) {
  const threshold = this.lastSequenceNum - 200
  for (const s of this.seenSequenceNums) {
    if (s < threshold) this.seenSequenceNums.delete(s)
  }
}
```

### 2.4 活性检测 (Liveness Detection)

#### 2.4.1 机制
- 服务器每 15 秒发送 `:keepalive` 注释帧
- 客户端 45 秒无帧接收则判定连接死亡
- 触发强制重连

#### 2.4.2 目的
- 检测"僵尸连接"（TCP 连接存在但无数据传输）
- NAT 超时、代理空闲超时等场景

### 2.5 HTTP POST 写入通道

#### 2.5.1 与 HybridTransport 的差异
| 特性 | HybridTransport | SSETransport |
|-----|-----------------|--------------|
| 批处理 | 是 (SerialBatchEventUploader) | 否 (单条 POST) |
| 重试 | 无限（可配置） | 最多 10 次 |
| 背压 | 有 | 无 |
| 序列化 | 是 | 否 |

#### 2.5.2 重试策略
```typescript
const POST_MAX_RETRIES = 10
const POST_BASE_DELAY_MS = 500
const POST_MAX_DELAY_MS = 8000

// 4xx (except 429): 永久失败，不重试
// 429 / 5xx: 指数退避重试
```

---

## 3. 具体技术实现

### 3.1 关键配置常量

```typescript
const RECONNECT_BASE_DELAY_MS = 1000       // 重连基础延迟
const RECONNECT_MAX_DELAY_MS = 30_000      // 重连最大延迟
const RECONNECT_GIVE_UP_MS = 600_000       // 重连总预算 (10分钟)
const LIVENESS_TIMEOUT_MS = 45_000         // 活性检测超时
const PERMANENT_HTTP_CODES = new Set([401, 403, 404])  // 永久错误码
const POST_MAX_RETRIES = 10                // POST 最大重试
const POST_BASE_DELAY_MS = 500             // POST 退避基础延迟
const POST_MAX_DELAY_MS = 8000             // POST 退避最大延迟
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

### 3.3 SSE 帧解析器

```typescript
export function parseSSEFrames(buffer: string): {
  frames: SSEFrame[]
  remaining: string
} {
  const frames: SSEFrame[] = []
  let pos = 0

  // SSE 帧以双换行符分隔
  while ((idx = buffer.indexOf('\n\n', pos)) !== -1) {
    const rawFrame = buffer.slice(pos, idx)
    pos = idx + 2

    if (!rawFrame.trim()) continue  // 跳过空帧

    const frame: SSEFrame = {}
    for (const line of rawFrame.split('\n')) {
      if (line.startsWith(':')) {
        // 注释行 (如 :keepalive)
        continue
      }

      const colonIdx = line.indexOf(':')
      if (colonIdx === -1) continue

      const field = line.slice(0, colonIdx)
      // SSE 规范: 冒号后可选一个空格
      const value = line[colonIdx + 1] === ' '
        ? line.slice(colonIdx + 2)
        : line.slice(colonIdx + 1)

      switch (field) {
        case 'event': frame.event = value; break
        case 'id': frame.id = value; break
        case 'data':
          // 多行 data: 用 \n 连接
          frame.data = frame.data 
            ? frame.data + '\n' + value 
            : value
          break
      }
    }

    if (frame.data || isComment) {
      frames.push(frame)
    }
  }

  return { frames, remaining: buffer.slice(pos) }
}
```

### 3.4 连接建立

```typescript
async connect(): Promise<void> {
  // 1. 构建 SSE URL（带恢复参数）
  const sseUrl = new URL(this.url.href)
  if (this.lastSequenceNum > 0) {
    sseUrl.searchParams.set('from_sequence_num', String(this.lastSequenceNum))
  }

  // 2. 构建请求头
  const authHeaders = this.getAuthHeaders()
  const headers: Record<string, string> = {
    ...this.headers,
    ...authHeaders,
    Accept: 'text/event-stream',
    'anthropic-version': '2023-06-01',
    'User-Agent': getClaudeCodeUserAgent(),
  }
  
  // Cookie 认证时移除 Authorization 头
  if (authHeaders['Cookie']) {
    delete headers['Authorization']
  }
  
  // 添加 Last-Event-ID 头用于恢复
  if (this.lastSequenceNum > 0) {
    headers['Last-Event-ID'] = String(this.lastSequenceNum)
  }

  // 3. 建立 fetch 连接
  this.abortController = new AbortController()
  const response = await fetch(sseUrl.href, {
    headers,
    signal: this.abortController.signal,
  })

  // 4. 处理响应
  if (!response.ok) {
    if (PERMANENT_HTTP_CODES.has(response.status)) {
      this.state = 'closed'
      this.onCloseCallback?.(response.status)
      return
    }
    this.handleConnectionError()
    return
  }

  // 5. 开始读取流
  this.state = 'connected'
  await this.readStream(response.body)
}
```

### 3.5 流读取实现

```typescript
private async readStream(body: ReadableStream<Uint8Array>): Promise<void> {
  const reader = body.getReader()
  const decoder = new TextDecoder()
  let buffer = ''

  try {
    while (true) {
      const { done, value } = await reader.read()
      if (done) break

      // 增量解码
      buffer += decoder.decode(value, { stream: true })
      
      // 解析完整帧
      const { frames, remaining } = parseSSEFrames(buffer)
      buffer = remaining

      for (const frame of frames) {
        // 任何帧都重置活性定时器
        this.resetLivenessTimer()

        // 更新序列号
        if (frame.id) {
          const seqNum = parseInt(frame.id, 10)
          if (!isNaN(seqNum)) {
            // 去重检查
            if (this.seenSequenceNums.has(seqNum)) {
              logForDiagnosticsNoPII('warn', 'cli_sse_duplicate_sequence')
              continue
            }
            this.seenSequenceNums.add(seqNum)
            if (seqNum > this.lastSequenceNum) {
              this.lastSequenceNum = seqNum
            }
          }
        }

        // 处理事件帧
        if (frame.event && frame.data) {
          this.handleSSEFrame(frame.event, frame.data)
        }
      }
    }
  } finally {
    reader.releaseLock()
  }

  // 流结束，触发重连
  if (this.state !== 'closing' && this.state !== 'closed') {
    this.handleConnectionError()
  }
}
```

### 3.6 事件帧处理

```typescript
private handleSSEFrame(eventType: string, data: string): void {
  // 只处理 client_event 类型
  if (eventType !== 'client_event') {
    logForDiagnosticsNoPII('warn', 'cli_sse_unexpected_event_type', {
      event_type: eventType,
    })
    return
  }

  // 解析 JSON 数据
  const ev: StreamClientEvent = jsonParse(data)
  const payload = ev.payload

  // 提取 payload 并传递给消费者
  if (payload && typeof payload === 'object' && 'type' in payload) {
    // 包装为换行分隔 JSON，匹配 StructuredIO 格式
    this.onData?.(jsonStringify(payload) + '\n')
  }

  // 触发原始事件回调（用于投递确认）
  this.onEventCallback?.(ev)
}
```

### 3.7 POST 写入实现

```typescript
async write(message: StdoutMessage): Promise<void> {
  const authHeaders = this.getAuthHeaders()
  if (Object.keys(authHeaders).length === 0) {
    logForDiagnosticsNoPII('warn', 'cli_sse_post_no_token')
    return
  }

  const headers = {
    ...authHeaders,
    'Content-Type': 'application/json',
    'anthropic-version': '2023-06-01',
    'User-Agent': getClaudeCodeUserAgent(),
  }

  // 重试循环
  for (let attempt = 1; attempt <= POST_MAX_RETRIES; attempt++) {
    try {
      const response = await axios.post(this.postUrl, message, {
        headers,
        validateStatus: () => true,
      })

      if (response.status === 200 || response.status === 201) {
        return  // 成功
      }

      // 4xx (except 429): 永久失败
      if (response.status >= 400 && response.status < 500 && response.status !== 429) {
        logForDiagnosticsNoPII('warn', 'cli_sse_post_client_error')
        return
      }

      // 429 / 5xx: 重试
      logForDiagnosticsNoPII('warn', 'cli_sse_post_retryable_error', {
        status: response.status,
        attempt,
      })
    } catch (error) {
      logForDiagnosticsNoPII('warn', 'cli_sse_post_network_error', { attempt })
    }

    // 指数退避
    if (attempt < POST_MAX_RETRIES) {
      const delayMs = Math.min(
        POST_BASE_DELAY_MS * Math.pow(2, attempt - 1),
        POST_MAX_DELAY_MS,
      )
      await sleep(delayMs)
    }
  }

  // 重试耗尽
  logForDiagnosticsNoPII('warn', 'cli_sse_post_retries_exhausted')
}
```

### 3.8 URL 转换

```typescript
function convertSSEUrlToPostUrl(sseUrl: URL): string {
  let pathname = sseUrl.pathname
  // 移除 /stream 后缀得到 POST 端点
  if (pathname.endsWith('/stream')) {
    pathname = pathname.slice(0, -'/stream'.length)
  }
  return `${sseUrl.protocol}//${sseUrl.host}${pathname}`
}

// 示例:
// https://api.example.com/v2/session_ingress/session/<id>/events/stream
// → https://api.example.com/v2/session_ingress/session/<id>/events
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖关系

```
SSETransport.ts
├── 实现: Transport 接口
├── 依赖: sessionIngressAuth.ts (getSessionIngressAuthHeaders)
├── 依赖: debug.ts (logForDebugging)
├── 依赖: diagLogs.ts (logForDiagnosticsNoPII)
├── 依赖: errors.ts (errorMessage)
├── 依赖: sleep.ts (sleep)
├── 依赖: slowOperations.ts (jsonParse, jsonStringify)
├── 依赖: userAgent.ts (getClaudeCodeUserAgent)
└── 类型: StdoutMessage from entrypoints/sdk/controlTypes.ts
```

### 4.2 关键调用链

#### 读取路径
```
1. transport.connect()
   ↓
2. fetch() 建立 SSE 连接
   ↓
3. readStream(response.body)
   ├── reader.read() 增量读取
   ├── decoder.decode() 文本解码
   ├── parseSSEFrames() 帧解析
   └── handleSSEFrame() 事件处理
       ↓
4. onData?.(jsonStringify(payload) + '\n')
   └── 传递给 StructuredIO 消费者
```

#### 写入路径
```
1. transport.write(message)
   ↓
2. axios.post(this.postUrl, message)
   ├── 重试循环 (最多 10 次)
   ├── 指数退避
   └── 状态码分类处理
```

#### 重连路径
```
1. 连接断开 / 活性超时
   ↓
2. handleConnectionError()
   ├── 检查时间预算
   ├── 计算退避延迟 (指数 + 抖动)
   ├── refreshHeaders() 刷新认证
   └── setTimeout(() => this.connect())
```

### 4.3 诊断日志事件

| 事件名称 | 级别 | 触发条件 |
|---------|------|---------|
| `cli_sse_transport_initialized` | info | 构造完成 |
| `cli_sse_connect_opening` | info | 开始连接 |
| `cli_sse_connect_connected` | info | 连接成功 |
| `cli_sse_connect_http_error` | error | HTTP 错误 |
| `cli_sse_connect_error` | error | 连接异常 |
| `cli_sse_stream_read_error` | error | 流读取错误 |
| `cli_sse_duplicate_sequence` | warn | 收到重复序列号 |
| `cli_sse_unexpected_event_type` | warn | 非 client_event 类型 |
| `cli_sse_reconnect_attempt` | error | 重连尝试 |
| `cli_sse_reconnect_exhausted` | error | 重连预算耗尽 |
| `cli_sse_liveness_timeout` | error | 活性检测超时 |
| `cli_sse_post_no_token` | warn | POST 无 token |
| `cli_sse_post_client_error` | warn | 4xx 错误 |
| `cli_sse_post_retryable_error` | warn | 429/5xx 错误 |
| `cli_sse_post_network_error` | warn | 网络错误 |
| `cli_sse_post_retries_exhausted` | warn | POST 重试耗尽 |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 | 版本要求 |
|-----|------|---------|
| `axios` | HTTP POST 请求 | ^1.x |
| `fetch` (原生) | SSE 连接 | Node 18+ / Bun |
| `AbortController` | 连接取消 | Node 15+ / Bun |

### 5.2 环境变量依赖

| 变量名 | 用途 | 必需 |
|-------|------|------|
| `CLAUDE_CODE_SESSION_ACCESS_TOKEN` | 认证令牌 | 是 |
| `CLAUDE_CODE_ORGANIZATION_UUID` | 组织 UUID（Cookie 认证）| 可选 |

### 5.3 服务端交互

| 端点 | 方法 | 用途 |
|-----|------|------|
| `/v2/session_ingress/session/{id}/events/stream` | SSE | 事件流订阅 |
| `/v2/session_ingress/session/{id}/events` | POST | 发送客户端事件 |

### 5.4 认证机制

```typescript
getSessionIngressAuthHeaders(): Record<string, string> {
  const token = getSessionIngressAuthToken()
  if (!token) return {}
  
  if (token.startsWith('sk-ant-sid')) {
    // Session Key 使用 Cookie 认证
    const headers: Record<string, string> = {
      Cookie: `sessionKey=${token}`,
    }
    const orgUuid = process.env.CLAUDE_CODE_ORGANIZATION_UUID
    if (orgUuid) {
      headers['X-Organization-Uuid'] = orgUuid
    }
    return headers
  }
  
  // JWT 使用 Bearer 认证
  return { Authorization: `Bearer ${token}` }
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 序列号集合内存增长
- **场景**: 长时间运行 + 高频事件
- **机制**: `seenSequenceNums` 集合可能无限增长
- **缓解**: 超过 1000 条时清理低于阈值（lastSequenceNum - 200）的条目
- **风险**: 极端情况下仍可能内存溢出

#### 风险 2: fetch 兼容性
- **场景**: 旧版本 Node.js (< 18)
- **机制**: 原生 fetch 在 Node 18 才稳定
- **缓解**: 项目要求 Node 18+
- **建议**: 添加运行时检查

#### 风险 3: POST 无批处理
- **场景**: 高频写入
- **机制**: 每条消息独立 POST
- **影响**: 相比 HybridTransport 的批处理，请求数量更多
- **建议**: 考虑添加批处理层

#### 风险 4: 重连期间的背压
- **场景**: 重连期间持续调用 write()
- **机制**: POST 重试 10 次后放弃，无队列机制
- **影响**: 消息可能丢失
- **建议**: 添加写入队列或背压机制

### 6.2 边界条件

| 边界 | 行为 |
|-----|------|
| 无认证头 | connect() 返回，不建立连接 |
| 401/403/404 | 永久失败，进入 closed 状态 |
| 5xx / 429 | 指数退避重连 |
| 45s 无帧 | 活性超时，强制重连 |
| 10 分钟重连预算耗尽 | 进入 closed 状态 |
| POST 10 次重试失败 | 放弃，记录日志 |

### 6.3 改进建议

#### 建议 1: 添加批处理层
```typescript
// 类似 HybridTransport，使用 SerialBatchEventUploader
this.uploader = new SerialBatchEventUploader({
  maxBatchSize: 100,
  maxQueueSize: 1000,
  send: batch => this.postBatch(batch),
})
```

#### 建议 2: 可配置的重连预算
```typescript
// 当前硬编码 10 分钟
const RECONNECT_GIVE_UP_MS = 600_000

// 建议构造函数参数化
options?.reconnectGiveUpMs ?? 600_000
```

#### 建议 3: 更细粒度的序列号清理策略
```typescript
// 当前: 固定阈值 200
const threshold = this.lastSequenceNum - 200

// 建议: 基于时间的 LRU 策略
// 保留最近 N 分钟内的序列号
```

#### 建议 4: 连接质量指标
```typescript
// 添加诊断指标
logForDiagnosticsNoPII('info', 'cli_sse_connection_quality', {
  reconnect_count: this.reconnectAttempts,
  avg_reconnect_delay_ms: this.calculateAvgDelay(),
  duplicate_frame_rate: this.duplicateCount / this.totalFrames,
})
```

### 6.4 测试建议

| 测试场景 | 验证点 |
|---------|--------|
| SSE 连接建立 | 正确设置 Accept 头 |
| 帧解析 | 正确处理多行 data、注释、空帧 |
| 重连恢复 | Last-Event-ID 正确传递 |
| 去重 | 重复序列号正确跳过 |
| 活性超时 | 45s 无帧触发重连 |
| 重连预算耗尽 | 10 分钟后进入 closed |
| POST 重试 | 429/5xx 重试，4xx 不重试 |
| 认证刷新 | 重连前刷新 headers |

---

## 7. 相关文件索引

| 文件路径 | 关系 | 说明 |
|---------|------|------|
| `src/cli/transports/Transport.ts` | 接口 | Transport 接口定义 |
| `src/cli/transports/HybridTransport.ts` | 相关 | WebSocket + POST 混合传输 |
| `src/cli/transports/WebSocketTransport.ts` | 相关 | WebSocket 传输实现 |
| `src/cli/transports/transportUtils.ts` | 使用方 | 运输层工厂 |
| `src/cli/transports/ccrClient.ts` | 使用方 | CCR v2 客户端 |
| `src/utils/sessionIngressAuth.ts` | 依赖 | 认证令牌获取 |
| `src/utils/debug.ts` | 依赖 | 调试日志 |
| `src/utils/diagLogs.ts` | 依赖 | 诊断日志 |
| `src/utils/sleep.ts` | 依赖 | 睡眠函数 |
| `src/utils/slowOperations.ts` | 依赖 | JSON 操作 |
| `src/utils/userAgent.ts` | 依赖 | User-Agent |
