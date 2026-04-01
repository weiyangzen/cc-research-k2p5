# HybridTransport.ts 深度研究文档

## 1. 场景与职责

### 1.1 核心定位
`HybridTransport` 是 Claude Code CLI 的**混合传输层实现**，采用 **WebSocket 读取 + HTTP POST 写入**的架构模式。它是 CCR (Claude Code Remote) v1 协议演进的重要组成部分，旨在解决纯 WebSocket 传输在高并发写入场景下的性能瓶颈。

### 1.2 使用场景
- **CCR v1.5 模式**: 当环境变量 `CLAUDE_CODE_POST_FOR_SESSION_INGRESS_V2` 启用时使用
- **高并发事件上报**: 需要频繁发送 stream_event（如内容增量更新）的场景
- **避免 Firestore 写入冲突**: 解决并发 POST 导致的同一文档并发写入冲突问题

### 1.3 架构角色
```
┌─────────────────────────────────────────────────────────────────┐
│                        HybridTransport                           │
├─────────────────────────────────────────────────────────────────┤
│  读取通道 (继承 WebSocketTransport)                               │
│  └── WebSocket 连接 ←── 服务器推送消息                            │
│                                                                  │
│  写入通道 (HTTP POST)                                             │
│  ├── SerialBatchEventUploader (串行批量上传器)                    │
│  │   ├── 批量缓冲 (maxBatchSize: 500)                            │
│  │   ├── 队列背压控制 (maxQueueSize: 100,000)                     │
│  │   └── 指数退避重试机制                                         │
│  │                                                              │
│  └── stream_event 延迟缓冲 (100ms 批处理)                         │
│      └── 减少高频内容增量的 POST 请求数量                         │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 混合传输模式 (WebSocket + HTTP POST)
| 维度 | WebSocket 读取 | HTTP POST 写入 |
|------|---------------|----------------|
| **目的** | 实时接收服务器推送 | 可靠有序地发送客户端事件 |
| **优势** | 低延迟、服务器主动推送 | 可序列化、可重试、避免并发冲突 |
| **实现** | 继承 WebSocketTransport | SerialBatchEventUploader |

### 2.2 写入序列化机制
**核心问题**: Bridge 模式使用 `void transport.write()`（fire-and-forget），如果并发 POST 会导致：
1. 并发 Firestore 写入同一文档
2. 产生写入冲突 (collision)
3. 引发重试风暴 (retry storm)
4. 最终导致 oncall 告警

**解决方案**: 
- 使用 `SerialBatchEventUploader` 确保**最多一个 POST 在飞行中**
- 新事件在飞行期间累积到下一批次
- 失败时重新排队并指数退避重试

### 2.3 Stream Event 延迟缓冲
```
stream_event 写入流程:

write(stream_event) ──► streamEventBuffer ──┐
                                            │ (100ms 定时器)
write(other) ─────────► 触发 flush ──────────┤
                                            ▼
                              uploader.enqueue([...streamEvents, other])
                                            │
                                            ▼
                              postOnce() ──► HTTP POST /events
```

**目的**: 
- 高频内容增量（text_delta）在 100ms 窗口内累积
- 减少 POST 请求数量
- 非 stream_event 写入会立即 flush 缓冲，保证消息顺序

### 2.4 背压与流量控制
- **maxQueueSize: 100,000** - 队列满时 `enqueue()` 阻塞，给调用方背压信号
- **maxBatchSize: 500** - 单次 POST 最多 500 个事件
- **maxConsecutiveFailures** - 可选配置，超过后丢弃批次（防止无限重试）

---

## 3. 具体技术实现

### 3.1 关键配置常量

```typescript
const BATCH_FLUSH_INTERVAL_MS = 100        // stream_event 批处理窗口
const POST_TIMEOUT_MS = 15_000             // 单次 POST 超时
const CLOSE_GRACE_MS = 3000                // close() 时的优雅关闭等待
```

### 3.2 类定义与继承关系

```typescript
export class HybridTransport extends WebSocketTransport {
  private postUrl: string                                    // HTTP POST 端点
  private uploader: SerialBatchEventUploader<StdoutMessage>  // 串行上传器
  private streamEventBuffer: StdoutMessage[] = []           // stream_event 延迟缓冲
  private streamEventTimer: ReturnType<typeof setTimeout> | null = null
  
  constructor(
    url: URL,
    headers: Record<string, string> = {},
    sessionId?: string,
    refreshHeaders?: () => Record<string, string>,
    options?: WebSocketTransportOptions & {
      maxConsecutiveFailures?: number
      onBatchDropped?: (batchSize: number, failures: number) => void
    },
  )
}
```

### 3.3 核心方法实现

#### 3.3.1 write() - 消息写入入口
```typescript
override async write(message: StdoutMessage): Promise<void> {
  if (message.type === 'stream_event') {
    // stream_event: 延迟缓冲，不等待
    this.streamEventBuffer.push(message)
    if (!this.streamEventTimer) {
      this.streamEventTimer = setTimeout(
        () => this.flushStreamEvents(),
        BATCH_FLUSH_INTERVAL_MS,
      )
    }
    return  // Promise 立即 resolve，fire-and-forget
  }
  // 非 stream_event: 立即 flush 缓冲并写入
  await this.uploader.enqueue([...this.takeStreamEvents(), message])
  return this.uploader.flush()  // 等待 POST 完成
}
```

#### 3.3.2 postOnce() - 单次 POST 实现
```typescript
private async postOnce(events: StdoutMessage[]): Promise<void> {
  const sessionToken = getSessionIngressAuthToken()
  if (!sessionToken) {
    logForDiagnosticsNoPII('warn', 'cli_hybrid_post_no_token')
    return  // 永久失败（无 token），不重试
  }

  const response = await axios.post(
    this.postUrl,
    { events },
    {
      headers: {
        Authorization: `Bearer ${sessionToken}`,
        'Content-Type': 'application/json',
      },
      validateStatus: () => true,  // 手动处理状态码
      timeout: POST_TIMEOUT_MS,
    },
  )

  // 状态码处理策略
  if (response.status >= 200 && response.status < 300) {
    return  // 成功
  }
  
  // 4xx (except 429): 永久失败，丢弃不重试
  if (response.status >= 400 && response.status < 500 && response.status !== 429) {
    return
  }
  
  // 429 / 5xx: 可重试，抛出错误让 uploader 处理
  throw new Error(`POST failed with ${response.status}`)
}
```

#### 3.3.3 close() - 优雅关闭
```typescript
override close(): void {
  // 1. 清理 stream_event 定时器和缓冲
  if (this.streamEventTimer) {
    clearTimeout(this.streamEventTimer)
    this.streamEventTimer = null
  }
  this.streamEventBuffer = []

  // 2. 给予上传器优雅关闭时间（3秒）
  const uploader = this.uploader
  let graceTimer: ReturnType<typeof setTimeout> | undefined
  void Promise.race([
    uploader.flush(),           // 等待队列排空
    new Promise<void>(r => {
      graceTimer = setTimeout(r, CLOSE_GRACE_MS)  // 或超时
    }),
  ]).finally(() => {
    clearTimeout(graceTimer)
    uploader.close()
  })

  // 3. 调用父类关闭 WebSocket
  super.close()
}
```

### 3.4 URL 转换逻辑

```typescript
function convertWsUrlToPostUrl(wsUrl: URL): string {
  const protocol = wsUrl.protocol === 'wss:' ? 'https:' : 'http:'
  let pathname = wsUrl.pathname
  
  // 替换路径: /ws/ → /session/
  pathname = pathname.replace('/ws/', '/session/')
  
  // 确保以 /events 结尾
  if (!pathname.endsWith('/events')) {
    pathname = pathname.endsWith('/') 
      ? pathname + 'events' 
      : pathname + '/events'
  }
  
  return `${protocol}//${wsUrl.host}${pathname}${wsUrl.search}`
}

// 示例转换:
// wss://api.example.com/v2/session_ingress/ws/<session_id>
// → https://api.example.com/v2/session_ingress/session/<session_id>/events
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖关系

```
HybridTransport.ts
├── 继承: WebSocketTransport.ts (读取通道)
├── 组合: SerialBatchEventUploader.ts (写入通道)
│   └── 依赖: slowOperations.ts (jsonStringify)
├── 依赖: sessionIngressAuth.ts (getSessionIngressAuthToken)
├── 依赖: debug.ts (logForDebugging)
├── 依赖: diagLogs.ts (logForDiagnosticsNoPII)
└── 类型: StdoutMessage from entrypoints/sdk/controlTypes.ts
```

### 4.2 关键调用链

#### 写入路径
```
1. 外部调用: transport.write(message)
   ↓
2. HybridTransport.write()
   ├── stream_event → streamEventBuffer (延迟)
   └── 其他消息 → uploader.enqueue() + flush()
       ↓
3. SerialBatchEventUploader.enqueue()
   ├── 背压检查 (maxQueueSize)
   └── 触发 drain()
       ↓
4. SerialBatchEventUploader.drain()
   ├── takeBatch() - 取出批次
   └── 调用 config.send(batch) → postOnce()
       ↓
5. HybridTransport.postOnce()
   ├── getSessionIngressAuthToken()
   └── axios.post() → session-ingress/events
```

#### 关闭路径
```
transport.close()
  ↓
HybridTransport.close()
  ├── 清理 streamEventBuffer/timer
  ├── Promise.race(flush(), timeout)
  └── super.close() → WebSocketTransport.close()
      └── doDisconnect() → ws.close()
```

### 4.3 诊断日志事件

| 事件名称 | 级别 | 触发条件 |
|---------|------|---------|
| `cli_hybrid_transport_initialized` | info | 构造完成 |
| `cli_hybrid_post_no_token` | warn | POST 时无 token |
| `cli_hybrid_post_network_error` | warn | 网络错误 |
| `cli_hybrid_post_client_error` | warn | 4xx 错误（非 429）|
| `cli_hybrid_post_retryable_error` | warn | 429/5xx 错误 |
| `cli_hybrid_batch_dropped_max_failures` | error | 达到最大失败次数 |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 | 版本要求 |
|-----|------|---------|
| `axios` | HTTP POST 请求 | ^1.x |
| `WebSocketTransport` | 继承基类（读取通道）| 内部模块 |
| `SerialBatchEventUploader` | 串行批量上传 | 内部模块 |

### 5.2 环境变量依赖

| 变量名 | 用途 | 必需 |
|-------|------|------|
| `CLAUDE_CODE_SESSION_ACCESS_TOKEN` | 认证令牌（Bearer）| 是 |
| `CLAUDE_CODE_WEBSOCKET_AUTH_FILE_DESCRIPTOR` | 遗留 FD 认证 | 备选 |
| `CLAUDE_SESSION_INGRESS_TOKEN_FILE` | 令牌文件路径 | 备选 |

### 5.3 服务端交互

| 端点 | 方法 | 用途 |
|-----|------|------|
| `/v2/session_ingress/session/{id}/events` | POST | 批量发送客户端事件 |
| WebSocket `/v2/session_ingress/ws/{id}` | WebSocket | 接收服务器推送 |

### 5.4 与 SerialBatchEventUploader 的协作

```typescript
this.uploader = new SerialBatchEventUploader<StdoutMessage>({
  maxBatchSize: 500,           // 批次大小
  maxQueueSize: 100_000,       // 队列上限（背压阈值）
  baseDelayMs: 500,            // 退避基础延迟
  maxDelayMs: 8000,            // 退避最大延迟
  jitterMs: 1000,              // 抖动范围
  maxConsecutiveFailures,      // 可选：最大连续失败
  onBatchDropped,              // 可选：丢弃回调
  send: batch => this.postOnce(batch),  // 实际发送函数
})
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 内存溢出风险
- **场景**: 高频 stream_event + 网络中断
- **机制**: streamEventBuffer 无限增长（仅受 100ms 定时器限制）
- **缓解**: maxQueueSize 背压，但 bridge 使用 fire-and-forget 不等待
- **建议**: 考虑为 streamEventBuffer 添加大小上限

#### 风险 2: 消息丢失（优雅关闭期间）
- **场景**: close() 被调用时，队列中仍有未发送消息
- **机制**: CLOSE_GRACE_MS (3s) 后强制关闭
- **缓解**: replBridge 现在在 close 前等待 archive
- **建议**: 调用方应在 close 前显式调用 flush()

#### 风险 3: 背压失效（Bridge 模式）
- **场景**: Bridge 使用 `void transport.write()` 不 await
- **机制**: 背压通过阻塞 enqueue() 实现，但 fire-and-forget 不感知
- **影响**: 队列可能填满导致死锁（注释中提到）
- **建议**: Bridge 应改为 await write() 以正确感知背压

### 6.2 边界条件

| 边界 | 行为 |
|-----|------|
| 无认证令牌 | POST 立即返回（永久失败），不重试 |
| 429 响应 | 指数退避重试，支持 Retry-After |
| 5xx 响应 | 指数退避重试，无限重试（除非配置 maxConsecutiveFailures）|
| 4xx 响应（非 429）| 永久失败，丢弃批次 |
| 队列满（100k）| enqueue() 阻塞，直到有空间 |
| close() 期间 | 给予 3s 优雅关闭时间，然后强制关闭 |

### 6.3 改进建议

#### 建议 1: 统一背压处理
```typescript
// 当前: Bridge 使用 fire-and-forget
void transport.write(message)

// 建议: Bridge 应 await 以感知背压
await transport.write(message)
```

#### 建议 2: streamEventBuffer 上限
```typescript
// 当前: 无上限，仅依赖 100ms flush
private streamEventBuffer: StdoutMessage[] = []

// 建议: 添加上限保护
if (this.streamEventBuffer.length > MAX_STREAM_BUFFER_SIZE) {
  this.flushStreamEvents()
}
```

#### 建议 3: 可配置的关闭超时
```typescript
// 当前: 硬编码 3s
const CLOSE_GRACE_MS = 3000

// 建议: 构造函数参数化
options?.closeGraceMs ?? 3000
```

#### 建议 4: 更细粒度的诊断
- 添加 `cli_hybrid_queue_depth` 指标，用于监控队列积压
- 添加 `cli_hybrid_batch_size` 直方图，用于优化批次大小

### 6.4 测试建议

| 测试场景 | 验证点 |
|---------|--------|
| 高频 stream_event 写入 | 验证批处理减少 POST 数量 |
| 网络中断恢复 | 验证指数退避和重试 |
| 队列满 | 验证背压阻塞行为 |
| close() 时队列非空 | 验证优雅关闭和消息丢失 |
| 4xx 错误 | 验证永久失败，不重试 |
| 429 带 Retry-After | 验证遵守服务器退避提示 |

---

## 7. 相关文件索引

| 文件路径 | 关系 | 说明 |
|---------|------|------|
| `src/cli/transports/WebSocketTransport.ts` | 父类 | 读取通道实现 |
| `src/cli/transports/SerialBatchEventUploader.ts` | 依赖 | 串行批量上传器 |
| `src/cli/transports/transportUtils.ts` | 使用方 | 运输层工厂函数 |
| `src/cli/transports/ccrClient.ts` | 使用方 | CCR v2 客户端 |
| `src/utils/sessionIngressAuth.ts` | 依赖 | 认证令牌获取 |
| `src/utils/debug.ts` | 依赖 | 调试日志 |
| `src/utils/diagLogs.ts` | 依赖 | 诊断日志 |
