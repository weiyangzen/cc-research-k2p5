# SerialBatchEventUploader.ts 深度研究文档

## 1. 场景与职责

### 1.1 核心定位
`SerialBatchEventUploader` 是 Claude Code CLI 的**串行有序事件上传器**，是一个通用的批量事件队列组件。它提供**批处理、重试、背压**三大核心能力，被多个传输层组件复用。

### 1.2 使用场景
- **HybridTransport**: WebSocket 读取 + HTTP POST 写入的批处理层
- **CCRClient**: CCR v2 协议的事件上报（client events、internal events、delivery updates）
- **任何需要可靠有序上传的场景**: 保证事件顺序，处理失败重试

### 1.3 架构角色
```
┌─────────────────────────────────────────────────────────────────┐
│                 SerialBatchEventUploader<T>                      │
├─────────────────────────────────────────────────────────────────┤
│  核心能力                                                         │
│  ├── 批处理 (Batching)                                           │
│  │   ├── maxBatchSize: 单批次最大事件数                          │
│  │   └── maxBatchBytes: 单批次最大字节数（可选）                  │
│  │                                                              │
│  ├── 串行化 (Serialization)                                      │
│  │   └── 最多 1 个 POST 在飞行中                                 │
│  │       ├── 新事件在飞行期间累积到下一批次                       │
│  │       └── 避免并发写入导致的冲突                               │
│  │                                                              │
│  ├── 重试 (Retry)                                                │
│  │   ├── 指数退避 (exponential backoff)                          │
│  │   ├── 抖动 (jitter)                                           │
│  │   ├── 可配置最大连续失败次数                                   │
│  │   └── 支持服务器指定的 Retry-After                            │
│  │                                                              │
│  └── 背压 (Backpressure)                                         │
│      ├── maxQueueSize: 队列上限                                  │
│      └── enqueue() 队列满时阻塞                                   │
│                                                                  │
│  状态管理                                                         │
│  ├── pending: T[] - 待处理队列                                   │
│  ├── draining: boolean - 是否正在 drain                          │
│  ├── closed: boolean - 是否已关闭                                │
│  └── droppedBatches: number - 丢弃批次计数                       │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 批处理 (Batching)

#### 2.1.1 目的
- **减少 HTTP 请求数量**: 将多个小事件合并为一次 POST
- **提高吞吐量**: 摊销网络延迟开销
- **控制 payload 大小**: 通过 maxBatchBytes 限制单次请求大小

#### 2.1.2 批处理策略
```
事件流入:
enqueue(event1) ──┐
enqueue(event2) ──┼──► pending 队列 ──► takeBatch() ──► send(batch)
enqueue(event3) ──┘                         │
                                            ▼
                                   考虑 maxBatchSize
                                   考虑 maxBatchBytes
```

### 2.2 串行化 (Serialization)

#### 2.2.1 核心问题
在 Bridge 模式下，写入使用 fire-and-forget 模式：
```typescript
void transport.write(message)  // 不等待
```

如果允许多个 POST 并发：
1. 并发 Firestore 写入同一文档
2. 产生写入冲突 (collision)
3. 服务器端重试风暴
4. 最终导致 oncall 告警

#### 2.2.2 解决方案
- **最多一个 POST 在飞行中** (`draining` 标志保护)
- 新事件在飞行期间累积到 `pending` 队列
- 当前 POST 完成后，立即发送下一批次

```
时间线:
T0: send(batch1) ─────────────► success
    │                           │
    └──► pending 累积 batch2 ────┘──► send(batch2)
```

### 2.3 重试机制 (Retry)

#### 2.3.1 指数退避
```
失败次数:  1    2    3    4    5    6    7    8+
延迟(ms): 500 1000 2000 4000 8000 8000 8000 8000 (maxDelayMs=8000)
+ jitter: 0-1000ms 随机抖动
```

#### 2.3.2 服务器指定退避
通过 `RetryableError` 支持服务器返回的 `Retry-After`：
```typescript
throw new RetryableError('rate limited', 5000)  // 等待 5 秒
```

服务器指定值会被 clamp 到 `[baseDelayMs, maxDelayMs]` 范围，并添加抖动。

#### 2.3.3 最大失败次数
- 默认: 无限重试（直到成功或 close()）
- 可配置: `maxConsecutiveFailures`
- 超过后: 丢弃批次，调用 `onBatchDropped` 回调，继续下一批次

### 2.4 背压 (Backpressure)

#### 2.4.1 目的
防止内存无限增长，给上游调用方流量控制信号。

#### 2.4.2 实现
```typescript
async enqueue(events: T | T[]): Promise<void> {
  // 背压: 队列满时阻塞
  while (
    this.pending.length + items.length > this.config.maxQueueSize &&
    !this.closed
  ) {
    await new Promise<void>(resolve => {
      this.backpressureResolvers.push(resolve)
    })
  }
  // ...
}

// drain 成功后释放背压
private releaseBackpressure(): void {
  const resolvers = this.backpressureResolvers
  this.backpressureResolvers = []
  for (const resolve of resolvers) resolve()
}
```

---

## 3. 具体技术实现

### 3.1 配置接口

```typescript
type SerialBatchEventUploaderConfig<T> = {
  maxBatchSize: number           // 单批次最大事件数
  maxBatchBytes?: number         // 单批次最大字节数（可选）
  maxQueueSize: number           // 队列上限（背压阈值）
  send: (batch: T[]) => Promise<void>  // 实际发送函数（由调用方提供）
  baseDelayMs: number            // 退避基础延迟
  maxDelayMs: number             // 退避最大延迟
  jitterMs: number               // 抖动范围
  maxConsecutiveFailures?: number // 最大连续失败次数（可选）
  onBatchDropped?: (batchSize: number, failures: number) => void  // 丢弃回调
}
```

### 3.2 核心类定义

```typescript
export class SerialBatchEventUploader<T> {
  private pending: T[] = []                    // 待处理队列
  private pendingAtClose = 0                   // 关闭时的队列深度
  private draining = false                     // 是否正在 drain
  private closed = false                       // 是否已关闭
  private backpressureResolvers: Array<() => void> = []  // 背压等待者
  private sleepResolve: (() => void) | null = null       // 睡眠中断
  private flushResolvers: Array<() => void> = []         // flush 等待者
  private droppedBatches = 0                   // 丢弃批次计数
  private readonly config: SerialBatchEventUploaderConfig<T>

  constructor(config: SerialBatchEventUploaderConfig<T>)
}
```

### 3.3 关键方法实现

#### 3.3.1 enqueue() - 事件入队

```typescript
async enqueue(events: T | T[]): Promise<void> {
  if (this.closed) return
  const items = Array.isArray(events) ? events : [events]
  if (items.length === 0) return

  // 背压: 等待直到有空间
  while (
    this.pending.length + items.length > this.config.maxQueueSize &&
    !this.closed
  ) {
    await new Promise<void>(resolve => {
      this.backpressureResolvers.push(resolve)
    })
  }

  if (this.closed) return
  this.pending.push(...items)
  void this.drain()  // 触发 drain，不等待
}
```

#### 3.3.2 drain() - 串行 drain 循环

```typescript
private async drain(): Promise<void> {
  if (this.draining || this.closed) return
  this.draining = true
  let failures = 0

  try {
    while (this.pending.length > 0 && !this.closed) {
      const batch = this.takeBatch()
      if (batch.length === 0) continue

      try {
        await this.config.send(batch)
        failures = 0  // 成功后重置失败计数
      } catch (err) {
        failures++
        
        // 检查是否超过最大失败次数
        if (
          this.config.maxConsecutiveFailures !== undefined &&
          failures >= this.config.maxConsecutiveFailures
        ) {
          this.droppedBatches++
          this.config.onBatchDropped?.(batch.length, failures)
          failures = 0
          this.releaseBackpressure()
          continue  // 丢弃本批次，继续下一批次
        }
        
        // 重新入队失败批次（放在队列头部）
        this.pending = batch.concat(this.pending)
        
        // 计算退避延迟
        const retryAfterMs =
          err instanceof RetryableError ? err.retryAfterMs : undefined
        await this.sleep(this.retryDelay(failures, retryAfterMs))
        continue
      }

      // 成功后释放背压
      this.releaseBackpressure()
    }
  } finally {
    this.draining = false
    // 通知 flush 等待者
    if (this.pending.length === 0) {
      for (const resolve of this.flushResolvers) resolve()
      this.flushResolvers = []
    }
  }
}
```

#### 3.3.3 takeBatch() - 批次提取

```typescript
private takeBatch(): T[] {
  const { maxBatchSize, maxBatchBytes } = this.config
  
  // 无字节限制: 直接按数量取
  if (maxBatchBytes === undefined) {
    return this.pending.splice(0, maxBatchSize)
  }
  
  // 有字节限制: 逐个检查大小
  let bytes = 0
  let count = 0
  while (count < this.pending.length && count < maxBatchSize) {
    let itemBytes: number
    try {
      itemBytes = Buffer.byteLength(jsonStringify(this.pending[count]))
    } catch {
      // 无法序列化的项就地丢弃
      this.pending.splice(count, 1)
      continue
    }
    // 第一个项总是包含（避免死锁）
    // 后续项只在不超过限制时包含
    if (count > 0 && bytes + itemBytes > maxBatchBytes) break
    bytes += itemBytes
    count++
  }
  return this.pending.splice(0, count)
}
```

#### 3.3.4 retryDelay() - 退避计算

```typescript
private retryDelay(failures: number, retryAfterMs?: number): number {
  const jitter = Math.random() * this.config.jitterMs
  
  if (retryAfterMs !== undefined) {
    // 服务器指定值: clamp 到 [baseDelayMs, maxDelayMs] 并加抖动
    const clamped = Math.max(
      this.config.baseDelayMs,
      Math.min(retryAfterMs, this.config.maxDelayMs),
    )
    return clamped + jitter
  }
  
  // 指数退避: baseDelayMs * 2^(failures-1)，不超过 maxDelayMs
  const exponential = Math.min(
    this.config.baseDelayMs * 2 ** (failures - 1),
    this.config.maxDelayMs,
  )
  return exponential + jitter
}
```

#### 3.3.5 flush() - 等待排空

```typescript
flush(): Promise<void> {
  // 队列为空且未在 drain: 立即 resolve
  if (this.pending.length === 0 && !this.draining) {
    return Promise.resolve()
  }
  
  void this.drain()  // 确保 drain 已启动
  
  // 返回 Promise，在 drain 完成后 resolve
  return new Promise<void>(resolve => {
    this.flushResolvers.push(resolve)
  })
}
```

#### 3.3.6 close() - 关闭清理

```typescript
close(): void {
  if (this.closed) return
  this.closed = true
  this.pendingAtClose = this.pending.length  // 记录关闭时深度
  this.pending = []  // 清空队列
  
  // 中断睡眠
  this.sleepResolve?.()
  this.sleepResolve = null
  
  // 释放所有等待者
  for (const resolve of this.backpressureResolvers) resolve()
  this.backpressureResolvers = []
  for (const resolve of this.flushResolvers) resolve()
  this.flushResolvers = []
}
```

### 3.4 RetryableError 类

```typescript
export class RetryableError extends Error {
  constructor(
    message: string,
    readonly retryAfterMs?: number,  // 服务器指定的等待时间
  ) {
    super(message)
  }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖关系

```
SerialBatchEventUploader.ts
├── 依赖: slowOperations.ts (jsonStringify)
└── 无其他外部依赖（设计为可独立使用）
```

### 4.2 关键调用链

#### 正常写入路径
```
1. 外部调用: uploader.enqueue(event)
   ↓
2. enqueue()
   ├── 背压检查 (maxQueueSize)
   ├── 添加到 pending
   └── 触发 drain()
       ↓
3. drain()
   ├── takeBatch() - 提取批次
   │   ├── 考虑 maxBatchSize
   │   └── 考虑 maxBatchBytes
   ├── config.send(batch) - 调用方提供的发送函数
   └── 成功后 releaseBackpressure()
```

#### 失败重试路径
```
1. config.send(batch) 抛出错误
   ↓
2. drain() catch 块
   ├── failures++
   ├── 检查 maxConsecutiveFailures
   │   └── 超过: droppedBatches++, onBatchDropped(), continue
   └── 未超过:
       ├── pending = batch.concat(pending)  // 重新入队到头部
       ├── retryDelay() 计算退避
       └── sleep() 等待后 continue
```

#### 背压路径
```
1. enqueue() 发现队列满
   ↓
2. await new Promise(resolve => backpressureResolvers.push(resolve))
   ↓
3. drain() 成功发送后
   └── releaseBackpressure() 唤醒等待者
```

#### 关闭路径
```
1. uploader.close()
   ↓
2. closed = true
   ├── pending = [] (清空)
   ├── pendingAtClose = 原长度
   ├── sleepResolve?.() (中断睡眠)
   └── 唤醒所有 backpressureResolvers 和 flushResolvers
```

### 4.3 使用方配置示例

#### HybridTransport 配置
```typescript
this.uploader = new SerialBatchEventUploader<StdoutMessage>({
  maxBatchSize: 500,
  maxQueueSize: 100_000,  // 高背压阈值
  baseDelayMs: 500,
  maxDelayMs: 8000,
  jitterMs: 1000,
  maxConsecutiveFailures,  // 从 options 传入
  onBatchDropped,
  send: batch => this.postOnce(batch),
})
```

#### CCRClient 配置
```typescript
// Client events
this.eventUploader = new SerialBatchEventUploader<ClientEvent>({
  maxBatchSize: 100,
  maxBatchBytes: 10 * 1024 * 1024,  // 10MB
  maxQueueSize: 100_000,
  send: async batch => { /* POST /worker/events */ },
  baseDelayMs: 500,
  maxDelayMs: 30_000,
  jitterMs: 500,
})

// Internal events
this.internalEventUploader = new SerialBatchEventUploader<WorkerEvent>({
  maxBatchSize: 100,
  maxBatchBytes: 10 * 1024 * 1024,
  maxQueueSize: 200,  // 较小队列
  // ...
})

// Delivery updates
this.deliveryUploader = new SerialBatchEventUploader({
  maxBatchSize: 64,
  maxQueueSize: 64,  // 严格限制
  // ...
})
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 | 版本要求 |
|-----|------|---------|
| `slowOperations.ts` | JSON 序列化（带性能监控）| 内部模块 |

### 5.2 设计特点

- **零外部运行时依赖**: 除内部工具函数外，不依赖任何第三方库
- **泛型设计**: `<T>` 支持任意事件类型
- **回调注入**: `send` 函数由调用方提供，保持传输方式灵活
- **纯异步**: 所有方法都是 async/await，无阻塞操作

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 重新入队性能
```typescript
// 失败时重新入队
this.pending = batch.concat(this.pending)
```
- **问题**: `concat` 创建新数组，时间复杂度 O(n)
- **缓解**: 仅在失败路径执行（非热路径）
- **替代方案**: 使用 `unshift(...batch)` 会更慢（会移动所有元素）

#### 风险 2: 背压死锁
```typescript
// HybridTransport 中的注释:
// "A batch >maxQueueSize deadlocks (see backpressure check)"
```
- **场景**: 单次 enqueue 的事件数 > maxQueueSize
- **结果**: `while` 条件永远不满足，死锁
- **缓解**: HybridTransport 设置 maxQueueSize = 100_000（足够大）
- **建议**: 添加断言检查单次 enqueue 大小

#### 风险 3: 关闭时事件丢失
```typescript
close(): void {
  this.pending = []  // 直接清空，未发送
}
```
- **设计选择**: close() 是"硬关闭"，不保证发送完成
- **缓解**: 调用方应在 close() 前调用 flush()
- **建议**: 文档中明确说明此行为

#### 风险 4: 无法序列化的事件
```typescript
try {
  itemBytes = Buffer.byteLength(jsonStringify(this.pending[count]))
} catch {
  this.pending.splice(count, 1)  // 就地丢弃
  continue
}
```
- **行为**: 无法序列化的事件被静默丢弃
- **风险**: 数据丢失，无通知
- **建议**: 添加 onItemDropped 回调或日志

### 6.2 边界条件

| 边界 | 行为 |
|-----|------|
| enqueue 空数组 | 立即返回，无操作 |
| enqueue 在 closed 状态 | 立即返回，无操作 |
| takeBatch 第一个项超 maxBatchBytes | 仍包含（避免死锁）|
| send 同步抛出 | 正常进入 catch 块，重试逻辑 |
| sleep 期间 close | sleepResolve 中断睡眠 |
| flush 时 closed | pendingAtClose 返回关闭时深度 |

### 6.3 改进建议

#### 建议 1: 添加单次 enqueue 大小检查
```typescript
async enqueue(events: T | T[]): Promise<void> {
  const items = Array.isArray(events) ? events : [events]
  
  // 新增: 断言检查
  if (items.length > this.config.maxQueueSize) {
    throw new Error(
      `Batch size ${items.length} exceeds maxQueueSize ${this.config.maxQueueSize}`
    )
  }
  // ...
}
```

#### 建议 2: 可配置的关闭策略
```typescript
type CloseStrategy = 'immediate' | 'flush' | 'timeout'

close(strategy: CloseStrategy = 'immediate'): void {
  switch (strategy) {
    case 'immediate': /* 当前行为 */ break
    case 'flush': /* 等待 drain 完成 */ break
    case 'timeout': /* 带超时的 flush */ break
  }
}
```

#### 建议 3: 丢弃事件通知
```typescript
type SerialBatchEventUploaderConfig<T> = {
  // ...
  onItemDropped?: (item: T, reason: 'unserializable') => void
}
```

#### 建议 4: 队列深度指标
```typescript
get queueDepth(): number { return this.pending.length }
get maxQueueDepth(): number { /* 历史最大值 */ }
```

#### 建议 5: 更高效的重新入队
```typescript
// 当前: concat 创建新数组
this.pending = batch.concat(this.pending)

// 建议: 使用双端队列结构
// 或预分配数组避免频繁扩容
```

### 6.4 测试建议

| 测试场景 | 验证点 |
|---------|--------|
| 正常批处理 | 事件按批次发送，顺序正确 |
| 串行化 | 同时调用 enqueue，send 不并发 |
| 指数退避 | 失败延迟按预期增长 |
| 服务器指定退避 | RetryableError.retryAfterMs 生效 |
| 最大失败次数 | 超过后丢弃批次，onBatchDropped 触发 |
| 背压 | 队列满时 enqueue 阻塞， drain 后恢复 |
| 关闭 | pending 清空，等待者被唤醒 |
| 字节限制 | maxBatchBytes 正确限制批次大小 |
| 无法序列化 | 静默丢弃，不阻塞队列 |

---

## 7. 相关文件索引

| 文件路径 | 关系 | 说明 |
|---------|------|------|
| `src/cli/transports/HybridTransport.ts` | 使用方 | WebSocket + POST 混合传输 |
| `src/cli/transports/ccrClient.ts` | 使用方 | CCR v2 客户端（3 个 uploader）|
| `src/utils/slowOperations.ts` | 依赖 | JSON 序列化（带性能监控）|

---

## 8. 设计哲学

### 8.1 为什么这样设计？

1. **串行而非并发**: 避免 Firestore 写入冲突，简化错误处理
2. **批量而非单条**: 减少 HTTP 请求，提高吞吐量
3. **背压而非无限缓冲**: 防止内存溢出，给上游控制信号
4. **指数退避而非固定间隔**: 快速恢复临时故障，避免服务器过载
5. **泛型而非特定类型**: 复用性强，适用于各种事件类型

### 8.2 权衡取舍

| 权衡 | 选择 | 理由 |
|-----|------|------|
| 串行 vs 并发 | 串行 | 正确性优先于性能 |
| 内存 vs 丢弃 | 可配置 | maxConsecutiveFailures 让调用方选择 |
| 阻塞 vs 失败 | 阻塞 | 背压比静默丢弃更安全 |
| 简单 vs 功能丰富 | 中等 | 核心功能完备，但不过度设计 |
