# ccrClient.ts 深度研究文档

## 文件信息
- **路径**: `src/cli/transports/ccrClient.ts`
- **大小**: 33,775 bytes (约998行)
- **所属模块**: CLI Transports (CCR v2 协议客户端)

---

## 一、场景与职责

### 1.1 核心定位
`CCRClient` 是 Claude Code CLI 与 **CCR (Claude Code Remote) v2 服务** 进行通信的核心客户端，负责管理 worker 生命周期、事件上报、状态同步和会话恢复。它是 SSETransport 的上层封装，提供了完整的 HTTP-based 双向通信能力。

### 1.2 主要使用场景

| 场景 | 说明 |
|------|------|
| **CCR v2 会话管理** | 当 `CLAUDE_CODE_USE_CCR_V2` 启用时，替代 WebSocket 进行服务端通信 |
| **Worker 生命周期** | 注册 worker、发送心跳、处理 epoch 冲突 |
| **事件流上报** | 将 assistant 消息、stream events 上报到 CCR 服务 |
| **会话状态恢复** | 读取 internal events 恢复会话上下文 |
| **多会话并发** | 支持注入 per-instance auth headers 实现多会话隔离 |

### 1.3 架构位置
```
┌─────────────────────────────────────────────────────────────┐
│                     Application Layer                        │
│  (print.ts, replBridge, agentSdkBridge, remoteIO.ts)        │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      CCRClient                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │ WorkerState  │  │ EventUploader│  │InternalEvent     │  │
│  │  Uploader    │  │              │  │   Uploader       │  │
│  └──────────────┘  └──────────────┘  └──────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    SSETransport                              │
│         (SSE reads + HTTP POST writes)                      │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│              CCR v2 Service (session-ingress)               │
└─────────────────────────────────────────────────────────────┘
```

---

## 二、功能点目的

### 2.1 Worker 生命周期管理

#### 2.1.1 Epoch 机制
- **目的**: 解决多实例竞争问题，确保只有一个 worker 实例处于活跃状态
- **实现**: 每个 worker 有一个单调递增的 epoch 值，服务端拒绝旧 epoch 的请求
- **冲突处理**: 收到 409 状态码时触发 `onEpochMismatch` 回调（默认 `process.exit(1)`）

#### 2.1.2 心跳机制
```typescript
const DEFAULT_HEARTBEAT_INTERVAL_MS = 20_000  // 20秒间隔
```
- 维持 worker 存活状态（服务端 TTL 60秒）
- 支持 jitter 避免惊群效应
- 支持 in-flight 保护避免并发心跳

#### 2.1.3 状态上报
| 状态 | 含义 | 触发场景 |
|------|------|----------|
| `idle` | 空闲 | 初始化完成、turn 结束 |
| `running` | 运行中 | 开始处理请求 |
| `requires_action` | 等待用户操作 | 需要用户确认的工具调用 |

### 2.2 事件流处理

#### 2.2.1 Client Events (前端可见)
- **路径**: `POST /sessions/{id}/worker/events`
- **内容**: Assistant 消息、stream events、stdout 消息
- **特性**: 支持 batching、retry、idempotency (UUID)

#### 2.2.2 Internal Events (worker 内部)
- **路径**: `POST /sessions/{id}/worker/internal-events`
- **内容**: Transcript 消息、compaction markers、agent 状态
- **用途**: 会话恢复时重建上下文

#### 2.2.3 Stream Event 合并优化
```typescript
const STREAM_EVENT_FLUSH_INTERVAL_MS = 100  // 100ms 缓冲窗口
```
- **目的**: 减少高频 text_delta 事件的 POST 次数
- **机制**: 将同一 content block 的多个 delta 合并为 "full-so-far" 快照
- **优势**: 客户端中途连接时能看到完整文本，而非碎片

### 2.3 会话恢复

#### 2.3.1 Worker State 恢复
- **路径**: `GET /sessions/{id}/worker`
- **内容**: `external_metadata` (pending_action, task_summary 等)
- **时机**: 初始化时并发获取，与 init PUT 并行

#### 2.3.2 Internal Events 读取
- **路径**: `GET /sessions/{id}/worker/internal-events`
- **分页**: 支持 cursor-based 分页
- **变体**: 支持 `?subagents=true` 读取子 agent 事件

### 2.4 投递确认

#### 2.4.1 Delivery Tracking
- **路径**: `POST /sessions/{id}/worker/events/delivery`
- **状态**: `received` → `processing` → `processed`
- **目的**: 让 CCR 服务了解事件处理状态，避免重复投递

---

## 三、具体技术实现

### 3.1 核心类定义

```typescript
export class CCRClient {
  private workerEpoch = 0
  private readonly heartbeatIntervalMs: number
  private heartbeatTimer: NodeJS.Timeout | null = null
  private heartbeatInFlight = false
  private closed = false
  private consecutiveAuthFailures = 0
  private currentState: SessionState | null = null
  private readonly sessionBaseUrl: string
  private readonly sessionId: string
  private readonly http = createAxiosInstance({ keepAlive: true })
  
  // Stream event 缓冲
  private streamEventBuffer: SDKPartialAssistantMessage[] = []
  private streamEventTimer: ReturnType<typeof setTimeout> | null = null
  private streamTextAccumulator = createStreamAccumulator()
  
  // 上传器组件
  private readonly workerState: WorkerStateUploader
  private readonly eventUploader: SerialBatchEventUploader<ClientEvent>
  private readonly internalEventUploader: SerialBatchEventUploader<WorkerEvent>
  private readonly deliveryUploader: SerialBatchEventUploader<...>
  
  // 回调
  private readonly onEpochMismatch: () => never
  private readonly getAuthHeaders: () => Record<string, string>
}
```

### 3.2 Stream Event 合并算法

#### 3.2.1 数据结构
```typescript
export type StreamAccumulatorState = {
  // API message ID → blocks[blockIndex] → chunk array
  byMessage: Map<string, string[][]>
  // {session_id}:{parent_tool_use_id} → active message ID
  scopeToMessage: Map<string, string>
}
```

#### 3.2.2 合并流程
```
message_start → 记录 message ID 到 scope
                     ↓
content_block_delta (text_delta) → 追加到对应 block 的 chunks
                     ↓
flush → 对每个 touched block 生成 snapshot (chunks.join(''))
                     ↓
assistant message complete → 清理 accumulator
```

#### 3.2.3 关键代码
```typescript
export function accumulateStreamEvents(
  buffer: SDKPartialAssistantMessage[],
  state: StreamAccumulatorState,
): EventPayload[] {
  const out: EventPayload[] = []
  const touched = new Map<string[], CoalescedStreamEvent>()
  
  for (const msg of buffer) {
    switch (msg.event.type) {
      case 'message_start':
        // 记录 message ID
        state.scopeToMessage.set(scopeKey(msg), msg.event.message.id)
        state.byMessage.set(msg.event.message.id, [])
        out.push(msg)
        break
        
      case 'content_block_delta':
        if (msg.event.delta.type !== 'text_delta') {
          out.push(msg)  // 非文本直接透传
          break
        }
        const messageId = state.scopeToMessage.get(scopeKey(msg))
        const blocks = state.byMessage.get(messageId)
        const chunks = (blocks[msg.event.index] ??= [])
        chunks.push(msg.event.delta.text)
        
        // 更新或创建 snapshot
        const existing = touched.get(chunks)
        if (existing) {
          existing.event.delta.text = chunks.join('')
        } else {
          const snapshot: CoalescedStreamEvent = { ... }
          touched.set(chunks, snapshot)
          out.push(snapshot)
        }
        break
    }
  }
  return out
}
```

### 3.3 认证失败处理

#### 3.3.1 连续失败阈值
```typescript
const MAX_CONSECUTIVE_AUTH_FAILURES = 10  // 约 200s 的容错窗口
```

#### 3.3.2 JWT 过期检测
```typescript
if (response.status === 401 || response.status === 403) {
  const tok = getSessionIngressAuthToken()
  const exp = tok ? decodeJwtExpiry(tok) : null
  if (exp !== null && exp * 1000 < Date.now()) {
    // JWT 已过期，立即退出
    this.onEpochMismatch()
  }
  // Token 看起来有效但服务端拒绝，计入连续失败
  this.consecutiveAuthFailures++
  if (this.consecutiveAuthFailures >= MAX_CONSECUTIVE_AUTH_FAILURES) {
    this.onEpochMismatch()
  }
}
```

### 3.4 初始化流程

```
initialize(epoch?)
    │
    ├── 1. 检查 auth headers
    │   └── 无 headers → throw CCRInitError('no_auth_headers')
    │
    ├── 2. 获取 epoch
    │   ├── 参数传入 → 直接使用
    │   └── 从 CLAUDE_CODE_WORKER_EPOCH 环境变量读取
    │   └── 无 epoch → throw CCRInitError('missing_epoch')
    │
    ├── 3. 并发恢复 worker state (GET /worker)
    │
    ├── 4. 注册 worker (PUT /worker)
    │   ├── 成功 → 启动心跳
    │   └── 失败 → throw CCRInitError('worker_register_failed')
    │
    ├── 5. 注册 session activity callback
    │
    └── 6. 等待 worker state 恢复完成
```

### 3.5 HTTP 请求封装

#### 3.5.1 通用请求方法
```typescript
private async request(
  method: 'post' | 'put',
  path: string,
  body: unknown,
  label: string,
  { timeout = 10_000 }: { timeout?: number } = {},
): Promise<RequestResult>
```

#### 3.5.2 特殊处理
- **409 Conflict**: 触发 epoch mismatch 处理
- **401/403**: JWT 过期检测 + 连续失败计数
- **429**: 读取 `Retry-After` header，返回 retryAfterMs
- **2xx**: 重置连续失败计数

### 3.6 上传器配置

| 上传器 | 用途 | Batch Size | Queue Size | 特性 |
|--------|------|------------|------------|------|
| `workerState` | PUT /worker | N/A (合并) | 2 slots | Coalescing |
| `eventUploader` | Client events | 100 | 100,000 | Ephemeral |
| `internalEventUploader` | Internal events | 100 | 200 | Compaction |
| `deliveryUploader` | Delivery status | 64 | 64 | 低延迟 |

---

## 四、关键代码路径与文件引用

### 4.1 内部依赖

```typescript
// 核心依赖
import { SSETransport, type StreamClientEvent } from './SSETransport.js'
import { SerialBatchEventUploader, RetryableError } from './SerialBatchEventUploader.js'
import { WorkerStateUploader } from './WorkerStateUploader.js'

// 工具函数
import { decodeJwtExpiry } from '../../bridge/jwtUtils.js'
import { createAxiosInstance } from '../../utils/proxy.js'
import { getSessionIngressAuthHeaders, getSessionIngressAuthToken } from '../../utils/sessionIngressAuth.js'
import { registerSessionActivityCallback, unregisterSessionActivityCallback } from '../../utils/sessionActivity.js'
import { sleep } from '../../utils/sleep.js'
import { logForDebugging } from '../../utils/debug.js'
import { logForDiagnosticsNoPII } from '../../utils/diagLogs.js'
import { errorMessage, getErrnoCode } from '../../utils/errors.js'
import { getClaudeCodeUserAgent } from '../../utils/userAgent.js'

// 类型
import type { SessionState, RequiresActionDetails } from '../../utils/sessionState.js'
import type { StdoutMessage, SDKPartialAssistantMessage } from 'src/entrypoints/sdk/controlTypes.js'
```

### 4.2 相关文件

| 文件 | 关系 | 说明 |
|------|------|------|
| `SSETransport.ts` | 强依赖 | 底层 SSE + HTTP POST 传输 |
| `SerialBatchEventUploader.ts` | 强依赖 | 串行批量事件上传 |
| `WorkerStateUploader.ts` | 强依赖 | Worker 状态上传（合并策略） |
| `transportUtils.ts` | 关联 | Transport 工厂函数 |
| `HybridTransport.ts` | 参考 | 类似的事件缓冲模式 |
| `WebSocketTransport.ts` | 对比 | v1 协议实现 |
| `jwtUtils.ts` | 依赖 | JWT 解码 |
| `sessionIngressAuth.ts` | 依赖 | 认证头获取 |
| `sessionActivity.ts` | 依赖 | 会话活动跟踪 |
| `sessionState.ts` | 依赖 | 会话状态类型 |

### 4.3 关键调用链

#### 4.3.1 初始化调用链
```
remoteIO.ts:connect()
    └── CCRClient.initialize()
        ├── getSessionIngressAuthHeaders()
        ├── getWorkerState() ──GET /worker──→ CCR Service
        ├── request('put', '/worker') ──PUT /worker──→ CCR Service
        └── startHeartbeat()
            └── sendHeartbeat() ──POST /worker/heartbeat──→ CCR Service
```

#### 4.3.2 消息上报调用链
```
print.ts:writeStdoutMessage()
    └── CCRClient.writeEvent(message)
        ├── stream_event → buffer (100ms)
        └── other → flushStreamEventBuffer()
            └── accumulateStreamEvents()
            └── eventUploader.enqueue()
                └── SerialBatchEventUploader.drain()
                    └── request('post', '/worker/events')
```

#### 4.3.3 会话恢复调用链
```
agentSdkBridge.ts:resumeSession()
    └── CCRClient.readInternalEvents()
        └── paginatedGet('/worker/internal-events')
            └── getWithRetry() ──GET──→ CCR Service
```

---

## 五、依赖与外部交互

### 5.1 CCR v2 服务端 API

| 端点 | 方法 | 用途 |
|------|------|------|
| `/sessions/{id}/worker` | PUT | 注册/更新 worker 状态 |
| `/sessions/{id}/worker` | GET | 获取 worker 状态和 metadata |
| `/sessions/{id}/worker/heartbeat` | POST | 心跳保活 |
| `/sessions/{id}/worker/events` | POST | 上报 client events |
| `/sessions/{id}/worker/events/delivery` | POST | 上报投递状态 |
| `/sessions/{id}/worker/internal-events` | POST | 上报 internal events |
| `/sessions/{id}/worker/internal-events` | GET | 读取 internal events |

### 5.2 环境变量

| 变量 | 用途 |
|------|------|
| `CLAUDE_CODE_WORKER_EPOCH` | Worker epoch 值（由 env-manager/bridge 设置） |
| `CLAUDE_CODE_SESSION_ACCESS_TOKEN` | 会话访问令牌 |
| `CLAUDE_CODE_USE_CCR_V2` | 启用 CCR v2 协议 |
| `CLAUDE_CODE_ORGANIZATION_UUID` | 组织 UUID（session key 认证时使用） |

### 5.3 外部库

| 库 | 用途 |
|----|------|
| `axios` | HTTP 客户端（通过 `createAxiosInstance`） |
| `crypto` | `randomUUID()` 生成事件 ID |

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 Epoch Mismatch 处理
- **风险**: 默认 `process.exit(1)` 会杀死整个进程，REPL 模式下会导致用户 REPL 会话丢失
- **缓解**: REPL bridge 注入自定义 `onEpochMismatch` 回调进行优雅关闭
- **代码**:
```typescript
this.onEpochMismatch =
  opts?.onEpochMismatch ??
  (() => {
    process.exit(1)
  })
```

#### 6.1.2 认证失败风暴
- **风险**: 服务端 auth 故障时可能快速连续失败
- **缓解**: 
  - JWT 过期检测避免无效重试
  - 连续失败阈值 (10次) 后强制退出
  - 指数退避重试

#### 6.1.3 内存压力
- **风险**: `eventUploader` 队列大小 100,000，极端情况下可能占用大量内存
- **缓解**: 背压机制（`enqueue` 阻塞当队列满）

#### 6.1.4 Stream Event 缓冲丢失
- **风险**: `close()` 直接丢弃缓冲中的 stream events
- **缓解**: 调用方应先 `flush()` 再 `close()`

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| 初始化时 auth headers 为空 | 抛出 `CCRInitError('no_auth_headers')` |
| 初始化时 epoch 无效 | 抛出 `CCRInitError('missing_epoch')` |
| 初始化 PUT 失败 | 抛出 `CCRInitError('worker_register_failed')` |
| 心跳 in-flight 时新心跳触发 | 跳过（`heartbeatInFlight` 保护）|
| Stream event 无前置 message_start | 透传原始事件（无法合并）|
| 重连时 sequence num 不连续 | SSETransport 处理，CCRClient 无感知 |

### 6.3 改进建议

#### 6.3.1 可观测性增强
- 添加 `pendingCount` 指标暴露给外部监控
- 添加 stream event 合并率指标（合并前事件数 / 合并后事件数）

#### 6.3.2 性能优化
- 考虑使用 `structuredClone` 替代 JSON 序列化（需评估兼容性）
- 大 payload 分片上传（当前 maxBatchBytes = 10MB）

#### 6.3.3 可靠性增强
- 支持优雅关闭超时配置（当前硬编码）
- 支持自定义重试策略（当前指数退避固定参数）

#### 6.3.4 代码简化
- `StreamAccumulatorState` 可考虑使用 LRU 限制内存
- `request` 方法可考虑提取为独立模块减少类体积

### 6.4 测试建议

| 测试场景 | 验证点 |
|----------|--------|
| Epoch mismatch | 409 响应触发 onEpochMismatch |
| JWT 过期 | 过期 token 立即退出，不等待重试 |
| Stream event 合并 | 多个 text_delta 合并为完整快照 |
| 背压 | 队列满时 enqueue 阻塞 |
| 会话恢复 | 正确读取 internal events 并分页 |
| 心跳抖动 | jitter 使心跳间隔随机化 |

---

## 七、总结

`CCRClient` 是 Claude Code CLI 与 CCR v2 服务通信的核心组件，通过精心设计的 epoch 机制、事件合并、批量上传和重试策略，实现了高效可靠的会话管理。其关键创新点包括：

1. **Stream Event 合并**: 100ms 缓冲窗口 + full-so-far 快照，优化高频 delta 场景
2. **多层上传器**: 针对不同事件类型配置不同的 batching 和队列策略
3. **防御性认证**: JWT 过期检测 + 连续失败阈值，避免无效重试
4. **灵活初始化**: 支持环境变量和参数两种方式传入 epoch

代码质量高，注释详尽，边界情况处理完善，是生产级网络客户端的良好范例。
