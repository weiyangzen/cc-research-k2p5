# WorkerStateUploader.ts 深度研究文档

## 1. 场景与职责

### 1.1 核心定位
`WorkerStateUploader` 是 Claude Code CLI 的**工作者状态上传器**，专门用于管理 `PUT /worker` 端点的状态更新。它实现了**合并上传 (Coalescing Upload)** 模式，适用于高频、可合并的状态更新场景。

### 1.2 使用场景
- **CCR v2 工作者状态上报**: 通过 `CCRClient` 上报 worker 状态变化
- **元数据更新**: 上报 external_metadata、internal_metadata
- **任务状态更新**: pending_action、task_summary 等

### 1.3 架构角色
```
┌─────────────────────────────────────────────────────────────────┐
│                     WorkerStateUploader                          │
├─────────────────────────────────────────────────────────────────┤
│  核心设计: 合并上传 (Coalescing Upload)                           │
│                                                                  │
│  约束条件                                                         │
│  ├── 1 个在飞行中的 PUT                                          │
│  ├── 1 个待处理的 patch                                          │
│  └── 新调用合并到待处理（队列永不超过 1 个 slot）                   │
│                                                                  │
│  生命周期                                                         │
│  ├── 成功: 如果有待处理，立即发送                                 │
│  └── 失败: 指数退避重试，重试前吸收新 patches                      │
│                                                                  │
│  合并规则 (coalescePatches)                                       │
│  ├── 顶层键: 后值覆盖前值 (last value wins)                       │
│  └── metadata 键: RFC 7396 合并（一层深度）                        │
│      ├── external_metadata                                       │
│      └── internal_metadata                                       │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 合并上传模式

#### 2.1.1 为什么需要合并？
在 CCR (Claude Code Remote) 场景中，工作者状态可能频繁变化：
```
T0: status = 'idle'
T1: status = 'thinking'  
T2: status = 'requires_action'
T3: status = 'idle'
```

如果每次变化都立即发送 PUT 请求：
- 产生 4 次 HTTP 请求
- 服务器需要处理 4 次写入
- 网络开销大

合并上传的优势：
- 将多个状态更新合并为一次 PUT
- 减少 HTTP 请求数量
- 降低服务器负载

#### 2.1.2 合并策略
```
状态变化序列:
  enqueue({status: 'idle'})
  enqueue({status: 'thinking'})
  enqueue({status: 'requires_action'})
  enqueue({status: 'idle'})

合并结果:
  pending = {status: 'idle'}  // 最终值覆盖中间值

实际发送:
  PUT /worker {status: 'idle'}
```

### 2.2 双槽设计 (2-Slot Design)

#### 2.2.1 设计原理
```
┌─────────────┐     ┌─────────────┐
│  in-flight  │     │   pending   │
│   (PUT)     │     │  (merged)   │
└──────┬──────┘     └──────┬──────┘
       │                   │
       ▼                   ▼
    正在发送            等待发送
    最多 1 个           最多 1 个
```

#### 2.2.2 为什么只需要 2 个槽？
- **in-flight**: 当前正在发送的请求
- **pending**: 发送期间累积的新更新

当 in-flight 完成时，如果 pending 存在，立即开始新的发送。这种设计：
- 保证最多只有一个 PUT 在飞行中（避免并发冲突）
- 自然限制内存使用（无需背压机制）
- 简化状态管理

### 2.3 合并规则 (RFC 7396)

#### 2.3.1 顶层键: 后值覆盖前值
```typescript
// 输入
patch1 = { worker_status: 'idle' }
patch2 = { worker_status: 'thinking' }

// 合并结果
merged = { worker_status: 'thinking' }  // patch2 覆盖 patch1
```

#### 2.3.2 Metadata 键: 深度合并
```typescript
// 输入
patch1 = { 
  external_metadata: { 
    pending_action: 'git_commit',
    task_summary: 'Working on...'
  }
}
patch2 = { 
  external_metadata: { 
    pending_action: null,  // 设为 null 表示删除
    // task_summary 未指定，保留原值
  }
}

// 合并结果 (RFC 7396)
merged = {
  external_metadata: {
    pending_action: null,        // 来自 patch2
    task_summary: 'Working on...' // 来自 patch1（保留）
  }
}
```

#### 2.3.3 RFC 7396 说明
RFC 7396 (JSON Merge Patch) 是一种简单的 JSON 合并格式：
- 对象键：添加或替换
- `null` 值：表示删除（由服务器处理）
- 未指定的键：保留原值

### 2.4 重试机制

#### 2.4.1 指数退避
```
失败次数:  1    2    3    4    5    6    7    8+
延迟(ms): 500 1000 2000 4000 8000 8000 8000 8000 (maxDelayMs=8000)
+ jitter: 0-jitterMs 随机抖动
```

#### 2.4.2 重试前吸收新 patches
```
失败时:
  1. 等待退避时间
  2. 检查是否有新的 pending
  3. 将 pending 合并到当前 payload
  4. 重试发送合并后的 payload

好处:
  - 减少重试次数（新状态一起发送）
  - 避免发送已过时的状态
```

---

## 3. 具体技术实现

### 3.1 配置接口

```typescript
type WorkerStateUploaderConfig = {
  send: (body: Record<string, unknown>) => Promise<boolean>
  baseDelayMs: number    // 退避基础延迟
  maxDelayMs: number     // 退避最大延迟
  jitterMs: number       // 抖动范围
}
```

### 3.2 类定义

```typescript
export class WorkerStateUploader {
  private inflight: Promise<void> | null = null  // 在飞行中的请求
  private pending: Record<string, unknown> | null = null  // 待处理 patch
  private closed = false                          // 是否已关闭
  private readonly config: WorkerStateUploaderConfig

  constructor(config: WorkerStateUploaderConfig)
}
```

### 3.3 关键方法实现

#### 3.3.1 enqueue() - 状态更新入队

```typescript
enqueue(patch: Record<string, unknown>): void {
  if (this.closed) return
  
  // 合并到 pending（如果不存在则创建）
  this.pending = this.pending 
    ? coalescePatches(this.pending, patch) 
    : patch
  
  // 触发 drain（fire-and-forget）
  void this.drain()
}
```

**特点**:
- 同步返回，不等待上传完成
- 调用方无需 await，适合高频更新场景
- 合并操作是同步的、轻量的

#### 3.3.2 drain() - 发送调度

```typescript
private async drain(): Promise<void> {
  // 已在发送中或已关闭: 直接返回
  if (this.inflight || this.closed) return
  
  // 无待处理: 直接返回
  if (!this.pending) return

  // 取出待处理 payload
  const payload = this.pending
  this.pending = null

  // 开始发送
  this.inflight = this.sendWithRetry(payload).then(() => {
    this.inflight = null
    // 发送期间可能有新 pending，继续 drain
    if (this.pending && !this.closed) {
      void this.drain()
    }
  })
}
```

**特点**:
- `draining` 标志由 `inflight` Promise 隐式提供
- 发送完成后自动检查新的 pending
- 形成链式调用，直到队列为空

#### 3.3.3 sendWithRetry() - 带重试的发送

```typescript
private async sendWithRetry(
  payload: Record<string, unknown>
): Promise<void> {
  let current = payload
  let failures = 0
  
  while (!this.closed) {
    const ok = await this.config.send(current)
    if (ok) return  // 成功，退出

    // 失败，增加计数
    failures++
    await sleep(this.retryDelay(failures))

    // 重试前吸收新 patches
    if (this.pending && !this.closed) {
      current = coalescePatches(current, this.pending)
      this.pending = null
    }
  }
}
```

**特点**:
- 无限重试（直到成功或 close()）
- 重试前合并新 pending，避免发送过时状态
- `current` 变量跟踪当前要发送的 payload

#### 3.3.4 retryDelay() - 退避计算

```typescript
private retryDelay(failures: number): number {
  const exponential = Math.min(
    this.config.baseDelayMs * 2 ** (failures - 1),
    this.config.maxDelayMs,
  )
  const jitter = Math.random() * this.config.jitterMs
  return exponential + jitter
}
```

#### 3.3.5 close() - 关闭清理

```typescript
close(): void {
  this.closed = true
  this.pending = null  // 丢弃待处理
  // 注意: 不中断 in-flight，让它自然完成或失败
}
```

**特点**:
- 硬关闭，丢弃 pending
- 不中断 in-flight（避免资源泄漏或不确定状态）
- 调用方应在 close() 前确保重要状态已发送

### 3.4 合并函数实现

```typescript
function coalescePatches(
  base: Record<string, unknown>,
  overlay: Record<string, unknown>,
): Record<string, unknown> {
  const merged = { ...base }

  for (const [key, value] of Object.entries(overlay)) {
    if (
      (key === 'external_metadata' || key === 'internal_metadata') &&
      merged[key] &&
      typeof merged[key] === 'object' &&
      typeof value === 'object' &&
      value !== null
    ) {
      // RFC 7396 合并: 一层深度
      merged[key] = {
        ...(merged[key] as Record<string, unknown>),
        ...(value as Record<string, unknown>),
      }
    } else {
      // 顶层键: 后值覆盖前值
      merged[key] = value
    }
  }

  return merged
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 内部依赖关系

```
WorkerStateUploader.ts
├── 依赖: sleep.ts (sleep)
└── 无其他外部依赖（设计为可独立使用）
```

### 4.2 关键调用链

#### 正常更新路径
```
1. 外部调用: uploader.enqueue({ worker_status: 'thinking' })
   ↓
2. enqueue()
   ├── 合并到 pending
   └── 触发 drain()
       ↓
3. drain()
   ├── 取出 pending
   └── 调用 sendWithRetry()
       ↓
4. sendWithRetry()
   ├── config.send(payload) → Promise<boolean>
   └── 成功后，检查新 pending，继续 drain
```

#### 失败重试路径
```
1. config.send(payload) 返回 false
   ↓
2. failures++
   ↓
3. sleep(retryDelay)
   ↓
4. 检查并合并新 pending
   ↓
5. 重试 config.send(mergedPayload)
```

#### 高频更新路径
```
T0: enqueue({ status: 'idle' })      → 开始发送
T1: enqueue({ status: 'thinking' })  → 合并到 pending
T2: enqueue({ status: 'working' })   → 合并到 pending（覆盖）
T3: 发送完成                          → 发现 pending，开始发送 { status: 'working' }
```

### 4.3 使用方配置示例

#### CCRClient 配置
```typescript
this.workerState = new WorkerStateUploader({
  send: body =>
    this.request(
      'put',
      '/worker',
      { worker_epoch: this.workerEpoch, ...body },
      'PUT worker',
    ).then(r => r.ok),
  baseDelayMs: 500,
  maxDelayMs: 30_000,
  jitterMs: 500,
})
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 | 版本要求 |
|-----|------|---------|
| `sleep.ts` | 退避等待 | 内部模块 |

### 5.2 设计特点

- **零外部运行时依赖**: 除 `sleep` 外，不依赖任何第三方库
- **极简 API**: 只有 `enqueue()` 和 `close()` 两个公共方法
- **fire-and-forget**: `enqueue()` 不返回 Promise，调用方不等待
- **内存安全**: 双槽设计自然限制内存使用

### 5.3 与 SerialBatchEventUploader 的对比

| 特性 | WorkerStateUploader | SerialBatchEventUploader |
|-----|---------------------|--------------------------|
| **用途** | 状态更新（可合并） | 事件上报（有序不可合并）|
| **队列深度** | 2 slots（固定） | maxQueueSize（可配置）|
| **背压** | 无（自然限制） | 有（队列满阻塞）|
| **API** | fire-and-forget | async/await |
| **重试** | 无限（直到 close） | 可配置 maxConsecutiveFailures |
| **批次** | 单条 PUT | 多事件批量 POST |
| **合并** | 是（RFC 7396） | 否 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 关闭时状态丢失
```typescript
close(): void {
  this.closed = true
  this.pending = null  // 直接丢弃！
}
```
- **场景**: 紧急关闭时，pending 中的状态更新丢失
- **缓解**: 设计为 fire-and-forget，调用方应接受此语义
- **建议**: 文档中明确说明，或添加 `flush()` 方法

#### 风险 2: 无限重试
```typescript
while (!this.closed) {
  const ok = await this.config.send(current)
  if (ok) return
  // ... 重试
}
```
- **场景**: 服务器永久不可用
- **行为**: 无限重试直到 close()
- **缓解**: 通常状态更新非关键，可接受延迟
- **建议**: 考虑添加 maxRetries 配置

#### 风险 3: 合并语义复杂性
```typescript
// 合并规则对调用方不透明
// 调用方可能期望:
{ metadata: { a: 1 } } + { metadata: { b: 2 } } = { metadata: { a: 1, b: 2 } }

// 实际:
// external_metadata/internal_metadata: 深度合并 ✓
// 其他键: 覆盖 ✓
```
- **风险**: 调用方可能误解合并行为
- **建议**: 文档中明确说明合并规则

#### 风险 4: 无发送确认
```typescript
enqueue(patch: Record<string, unknown>): void {
  // 无返回值，无 Promise
}
```
- **场景**: 调用方需要确认状态已上报
- **限制**: 当前 API 不支持
- **建议**: 添加可选的回调或返回 Promise 的变体

### 6.2 边界条件

| 边界 | 行为 |
|-----|------|
| enqueue 在 closed 状态 | 立即返回，无操作 |
| enqueue 空对象 | 合并到 pending（pending 可能不变）|
| send 同步返回 false | 正常进入重试循环 |
| send 抛出异常 | 未处理！可能导致崩溃 |
| 重试期间多次 enqueue | 多次合并到 pending |
| close 期间 in-flight | 不中断，让其自然完成 |

### 6.3 改进建议

#### 建议 1: 添加异常处理
```typescript
private async sendWithRetry(payload: Record<string, unknown>): Promise<void> {
  let current = payload
  let failures = 0
  while (!this.closed) {
    try {
      const ok = await this.config.send(current)
      if (ok) return
    } catch (error) {
      // 新增: 记录异常，继续重试
      logForDebugging(`WorkerStateUploader: send error: ${error}`)
    }
    failures++
    await sleep(this.retryDelay(failures))
    // ...
  }
}
```

#### 建议 2: 添加 flush() 方法
```typescript
async flush(): Promise<void> {
  // 等待当前 in-flight 和 pending 完成
  while (this.inflight || this.pending) {
    if (this.inflight) {
      await this.inflight
    }
    if (this.pending) {
      await this.drain()
    }
  }
}
```

#### 建议 3: 可配置的最大重试
```typescript
type WorkerStateUploaderConfig = {
  // ...
  maxRetries?: number  // undefined = 无限
}
```

#### 建议 4: 发送回调/确认
```typescript
enqueue(
  patch: Record<string, unknown>,
  onSent?: (success: boolean) => void
): void

// 或返回 Promise（可选）
enqueueAsync(patch: Record<string, unknown>): Promise<void>
```

#### 建议 5: 合并规则可配置
```typescript
type MergeStrategy = 'shallow' | 'deep' | 'replace'

type WorkerStateUploaderConfig = {
  // ...
  mergeStrategies?: Record<string, MergeStrategy>
  // 例如: { external_metadata: 'deep', worker_status: 'replace' }
}
```

### 6.4 测试建议

| 测试场景 | 验证点 |
|---------|--------|
| 正常 enqueue | pending 正确合并，触发 drain |
| 高频 enqueue | 多个更新合并为一次发送 |
| metadata 合并 | RFC 7396 规则正确应用 |
| 发送失败 | 指数退避重试 |
| 重试期间 enqueue | 新更新合并到重试 payload |
| close | pending 丢弃，in-flight 不中断 |
| send 抛出异常 | 当前未处理，需要验证行为 |

---

## 7. 相关文件索引

| 文件路径 | 关系 | 说明 |
|---------|------|------|
| `src/cli/transports/ccrClient.ts` | 使用方 | CCR v2 客户端 |
| `src/utils/sleep.ts` | 依赖 | 睡眠函数 |
| `src/cli/transports/SerialBatchEventUploader.ts` | 相关 | 有序批量上传器（对比参考）|

---

## 8. 设计哲学

### 8.1 为什么这样设计？

1. **合并而非队列**: 状态更新通常是"最终状态有效"，中间状态可丢弃
2. **fire-and-forget**: 状态更新通常非关键，不需要调用方等待
3. **双槽限制**: 自然限制内存，无需复杂背压机制
4. **吸收重试**: 失败期间的新更新不丢失，合并后一起发送

### 8.2 权衡取舍

| 权衡 | 选择 | 理由 |
|-----|------|------|
| 合并 vs 队列 | 合并 | 状态更新的语义适合合并 |
| 异步 vs 同步 | 异步 | 不阻塞调用方，适合高频更新 |
| 无限 vs 有限重试 | 无限 | 状态最终应一致，网络恢复后继续 |
| 硬关闭 vs 优雅关闭 | 硬关闭 | 简单，调用方负责重要状态确认 |

### 8.3 适用场景判断

**使用 WorkerStateUploader**:
- 状态更新（最终状态有效）
- 高频、可合并的更新
- 不需要严格顺序保证
- 不需要调用方确认

**使用 SerialBatchEventUploader**:
- 事件上报（每条都重要）
- 需要严格顺序保证
- 需要背压控制
- 需要调用方确认
