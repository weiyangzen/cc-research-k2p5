# remoteIO.ts 深度研究文档

## 1. 场景与职责

### 1.1 定位
`remoteIO.ts` 是 Claude Code CLI 的**远程通信核心模块**，负责在 SDK 模式（无头模式/桥接模式）下建立与 Claude Code Remote (CCR) 服务器的双向流式通信。它是 `StructuredIO` 的远程传输层实现，将本地 stdin/stdout 的 NDJSON 协议扩展到网络传输。

### 1.2 核心职责
1. **双向流式通信管理**：建立并维护与 CCR 服务器的持久连接
2. **传输协议适配**：支持 WebSocket、SSE+POST 混合传输、纯 WebSocket 三种模式
3. **CCR v2 协议支持**：实现新一代 CCR 协议（SSE 读取 + HTTP POST 写入）
4. **会话状态同步**：心跳保活、会话状态上报、事件投递确认
5. **内部事件持久化**：支持会话恢复所需的 transcript 事件写入

### 1.3 使用场景
- **桥接模式 (Bridge Mode)**：`CLAUDE_CODE_ENVIRONMENT_KIND=bridge` 时，作为 claude.ai 与本地 CLI 的通信桥梁
- **无头 SDK 模式**：VS Code 扩展、IDE 插件等通过 SDK URL 控制 Claude Code
- **远程会话恢复**：CCR v2 模式下支持从内部事件恢复会话状态

---

## 2. 功能点目的

### 2.1 RemoteIO 类

```typescript
export class RemoteIO extends StructuredIO
```

继承自 `StructuredIO`，扩展网络传输能力：

| 功能 | 目的 |
|------|------|
| 传输层抽象 | 通过 `Transport` 接口屏蔽 WebSocket/SSE 差异 |
| 会话认证 | 动态获取并刷新 `Authorization: Bearer <token>` |
| CCR v2 集成 | 条件启用 `CCRClient` 实现新一代协议 |
| Keep-Alive | 定期发送 `keep_alive` 消息防止代理超时 |
| 优雅关闭 | 注册 cleanup 钩子确保连接正常关闭 |

### 2.2 传输协议选择逻辑

```typescript
// transportUtils.ts 中的选择逻辑
if (isEnvTruthy(process.env.CLAUDE_CODE_USE_CCR_V2)) {
  // SSE + POST (CCR v2)
  return new SSETransport(sseUrl, headers, sessionId, refreshHeaders)
}
if (url.protocol === 'ws:' || url.protocol === 'wss:') {
  if (isEnvTruthy(process.env.CLAUDE_CODE_POST_FOR_SESSION_INGRESS_V2)) {
    return new HybridTransport(url, headers, sessionId, refreshHeaders)
  }
  return new WebSocketTransport(url, headers, sessionId, refreshHeaders)
}
```

### 2.3 CCR v2 协议集成

当 `CLAUDE_CODE_USE_CCR_V2=true` 时：

1. **初始化 CCRClient**：管理 worker epoch、心跳、状态上报
2. **内部事件写入**：transcript 消息通过 `writeInternalEvent` 持久化到 CCR
3. **会话恢复支持**：通过 `readInternalEvents` 读取历史事件恢复会话
4. **事件投递确认**：`reportDelivery` 实现端到端事件确认

---

## 3. 具体技术实现

### 3.1 构造函数流程

```typescript
constructor(streamUrl: string, initialPrompt?: AsyncIterable<string>, replayUserMessages?: boolean) {
  // 1. 创建 PassThrough 输入流
  const inputStream = new PassThrough({ encoding: 'utf8' })
  super(inputStream, replayUserMessages)
  
  // 2. 解析 URL 并准备认证头
  this.url = new URL(streamUrl)
  const headers: Record<string, string> = {}
  const sessionToken = getSessionIngressAuthToken()
  if (sessionToken) {
    headers['Authorization'] = `Bearer ${sessionToken}`
  }
  
  // 3. 创建动态刷新头函数（支持 token 热更新）
  const refreshHeaders = (): Record<string, string> => {
    const h: Record<string, string> = {}
    const freshToken = getSessionIngressAuthToken()
    if (freshToken) {
      h['Authorization'] = `Bearer ${freshToken}`
    }
    return h
  }
  
  // 4. 获取适当传输层
  this.transport = getTransportForUrl(this.url, headers, getSessionId(), refreshHeaders)
  
  // 5. 设置数据回调
  this.transport.setOnData((data: string) => {
    this.inputStream.write(data)
    // Bridge 调试模式：回显到 stdout
    if (this.isBridge && this.isDebug) {
      writeToStdout(data.endsWith('\n') ? data : data + '\n')
    }
  })
  
  // 6. 设置关闭回调
  this.transport.setOnClose(() => {
    this.inputStream.end() // 触发优雅关闭
  })
  
  // 7. 条件初始化 CCR v2
  if (isEnvTruthy(process.env.CLAUDE_CODE_USE_CCR_V2)) {
    // 断言：CCR v2 必须使用 SSETransport
    if (!(this.transport instanceof SSETransport)) {
      throw new Error('CCR v2 requires SSETransport')
    }
    this.ccrClient = new CCRClient(this.transport, this.url)
    // ... 初始化并注册回调
  }
  
  // 8. 启动连接
  void this.transport.connect()
  
  // 9. Bridge 模式启动 keep-alive
  if (this.isBridge && keepAliveIntervalMs > 0) {
    this.keepAliveTimer = setInterval(() => {
      void this.write({ type: 'keep_alive' })
    }, keepAliveIntervalMs)
  }
  
  // 10. 注册清理钩子
  registerCleanup(async () => this.close())
}
```

### 3.2 关键数据结构

#### 3.2.1 消息类型 (StdoutMessage)
来自 `controlTypes.ts`：
```typescript
type StdoutMessage = 
  | { type: 'user'; session_id: string; message: UserMessage; parent_tool_use_id: string | null }
  | { type: 'assistant'; session_id: string; message: AssistantMessage; parent_tool_use_id: string | null }
  | { type: 'control_request'; request_id: string; request: ControlRequest }
  | { type: 'control_response'; response: ControlResponse }
  | { type: 'stream_event'; ... }  // CCR v2 流事件
  | { type: 'keep_alive' }  // 心跳保活
```

#### 3.2.2 CCR v2 内部事件
```typescript
type InternalEvent = {
  event_id: string
  event_type: string
  payload: Record<string, unknown>
  event_metadata?: Record<string, unknown> | null
  is_compaction: boolean
  created_at: string
  agent_id?: string
}
```

### 3.3 核心方法实现

#### 3.3.1 write() - 消息发送
```typescript
async write(message: StdoutMessage): Promise<void> {
  if (this.ccrClient) {
    // CCR v2: 通过 CCRClient 写入，支持事件批处理和投递确认
    await this.ccrClient.writeEvent(message)
  } else {
    // v1: 直接通过传输层写入
    await this.transport.write(message)
  }
  
  // Bridge 模式特殊处理：control_request 总是回显到 stdout
  if (this.isBridge) {
    if (message.type === 'control_request' || this.isDebug) {
      writeToStdout(ndjsonSafeStringify(message) + '\n')
    }
  }
}
```

#### 3.3.2 close() - 优雅关闭
```typescript
close(): void {
  // 停止 keep-alive 定时器
  if (this.keepAliveTimer) {
    clearInterval(this.keepAliveTimer)
    this.keepAliveTimer = null
  }
  // 关闭传输层连接
  this.transport.close()
  // 结束输入流
  this.inputStream.end()
}
```

### 3.4 与 CCRClient 的协作

```typescript
// 1. 初始化 CCRClient
this.ccrClient = new CCRClient(this.transport, this.url)
const init = this.ccrClient.initialize()
this.restoredWorkerState = init.catch(() => null)

// 2. 注册内部事件写入器（替代 v1 Session Ingress）
setInternalEventWriter((eventType, payload, options) =>
  this.ccrClient!.writeInternalEvent(eventType, payload, options),
)

// 3. 注册内部事件读取器（支持会话恢复）
setInternalEventReader(
  () => this.ccrClient!.readInternalEvents(),
  () => this.ccrClient!.readSubagentInternalEvents(),
)

// 4. 注册命令生命周期监听（投递确认）
setCommandLifecycleListener((uuid, state) => {
  this.ccrClient?.reportDelivery(uuid, LIFECYCLE_TO_DELIVERY[state])
})

// 5. 注册会话状态监听
setSessionStateChangedListener((state, details) => {
  this.ccrClient?.reportState(state, details)
})
setSessionMetadataChangedListener(metadata => {
  this.ccrClient?.reportMetadata(metadata)
})
```

---

## 4. 关键代码路径与文件引用

### 4.1 类图

```
RemoteIO (remoteIO.ts)
  ├── extends StructuredIO (structuredIO.ts)
  ├── uses Transport (transports/Transport.ts - 接口)
  ├── uses CCRClient (transports/ccrClient.ts) [条件]
  ├── uses SSETransport (transports/SSETransport.ts) [CCR v2]
  ├── uses WebSocketTransport (transports/WebSocketTransport.ts) [v1]
  └── uses HybridTransport (transports/HybridTransport.ts) [v1.5]
```

### 4.2 关键文件引用

| 文件路径 | 用途 |
|---------|------|
| `src/cli/remoteIO.ts` | 本文件，RemoteIO 类实现 |
| `src/cli/structuredIO.ts` | 父类，NDJSON 协议解析/序列化 |
| `src/cli/transports/ccrClient.ts` | CCR v2 协议客户端 |
| `src/cli/transports/SSETransport.ts` | SSE+POST 传输实现 |
| `src/cli/transports/WebSocketTransport.ts` | WebSocket 传输实现 |
| `src/cli/transports/HybridTransport.ts` | WebSocket+POST 混合传输 |
| `src/cli/transports/transportUtils.ts` | 传输层工厂函数 |
| `src/cli/ndjsonSafeStringify.ts` | NDJSON 安全序列化 |
| `src/utils/sessionState.ts` | 会话状态管理 |
| `src/utils/commandLifecycle.ts` | 命令生命周期通知 |
| `src/utils/sessionStorage.ts` | 内部事件读写注册 |
| `src/utils/sessionIngressAuth.ts` | 会话认证 token 获取 |
| `src/utils/cleanupRegistry.ts` | 清理钩子注册 |

### 4.3 调用方分析

```typescript
// print.ts - 无头模式主入口
function getStructuredIO(inputPrompt: string | AsyncIterable<string>, options: {...}) {
  if (options.sdkUrl) {
    // SDK URL 模式：创建 RemoteIO
    return new RemoteIO(options.sdkUrl, promptStream, options.replayUserMessages)
  }
  // 本地模式：创建普通 StructuredIO
  return new StructuredIO(createInputStream(inputPrompt), options.replayUserMessages)
}

// bridge/replBridgeTransport.ts - 桥接模式
// 同样使用 RemoteIO 建立与 CCR 的连接
```

---

## 5. 依赖与外部交互

### 5.1 环境变量依赖

| 环境变量 | 作用 |
|---------|------|
| `CLAUDE_CODE_USE_CCR_V2` | 启用 CCR v2 协议（SSE+POST） |
| `CLAUDE_CODE_ENVIRONMENT_KIND` | 环境类型：`bridge` 启用桥接模式特性 |
| `CLAUDE_CODE_ENVIRONMENT_RUNNER_VERSION` | 环境运行器版本，添加到请求头 |
| `CLAUDE_CODE_SESSION_ACCESS_TOKEN` | 会话认证 JWT |
| `CLAUDE_CODE_WORKER_EPOCH` | Worker 纪元，CCR v2 初始化用 |
| `CLAUDE_CODE_DEBUG` | 启用调试日志 |

### 5.2 外部服务交互

```
┌─────────────────────────────────────────────────────────────┐
│                        RemoteIO                              │
├─────────────────────────────────────────────────────────────┤
│  CCR v2 模式 (CLAUDE_CODE_USE_CCR_V2=true)                  │
│  ┌─────────────┐    SSE GET    ┌─────────────────────┐     │
│  │  SSETransport│◄──────────────│  CCR Event Stream   │     │
│  └─────────────┘               └─────────────────────┘     │
│         │                                                    │
│         ▼ HTTP POST                                          │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  POST /sessions/{id}/worker/events                  │   │
│  │  PUT  /sessions/{id}/worker                         │   │
│  │  POST /sessions/{id}/worker/heartbeat               │   │
│  │  POST /sessions/{id}/worker/internal-events         │   │
│  │  POST /sessions/{id}/worker/events/delivery         │   │
│  └─────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────┤
│  v1 模式 (WebSocket)                                         │
│  ┌─────────────┐    WebSocket   ┌─────────────────────┐     │
│  │WebSocketTransport│◄──────────►│  Session Ingress WS │     │
│  └─────────────┘                └─────────────────────┘     │
└─────────────────────────────────────────────────────────────┘
```

### 5.3 与父类 StructuredIO 的协作

```
┌──────────────────────────────────────────────────────────┐
│                    StructuredIO                          │
│  ┌────────────────────────────────────────────────────┐  │
│  │  输入处理 (stdin / network)                        │  │
│  │  - NDJSON 解析                                     │  │
│  │  - 消息类型路由                                    │  │
│  │  - control_request / control_response 处理        │  │
│  └────────────────────────────────────────────────────┘  │
│                         ▲                                │
│                         │ extends                        │
│  ┌────────────────────────────────────────────────────┐  │
│  │                    RemoteIO                        │  │
│  │  ┌──────────────────────────────────────────────┐  │  │
│  │  │  网络传输层                                   │  │  │
│  │  │  - Transport 连接管理                        │  │  │
│  │  │  - 认证头刷新                                │  │  │
│  │  │  - CCR v2 协议集成                           │  │  │
│  │  │  - 心跳保活                                  │  │  │
│  │  └──────────────────────────────────────────────┘  │  │
│  └────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 初始化顺序敏感
```typescript
// CCRClient 必须在 transport.connect() 之前初始化
// 否则早期 SSE 帧可能丢失投递确认
if (isEnvTruthy(process.env.CLAUDE_CODE_USE_CCR_V2)) {
  this.ccrClient = new CCRClient(this.transport, this.url)  // 必须先执行
  // ...
}
void this.transport.connect()  // 后执行
```

**风险**：如果代码重构改变了初始化顺序，会导致事件确认丢失。

#### 6.1.2 Token 刷新竞态
```typescript
const refreshHeaders = (): Record<string, string> => {
  const freshToken = getSessionIngressAuthToken()
  if (freshToken) {
    h['Authorization'] = `Bearer ${freshToken}`
  }
  return h
}
```

**风险**：token 刷新和请求发送之间可能存在竞态，导致 401 错误。

#### 6.1.3 Bridge 模式 Keep-Alive 仅支持
```typescript
if (this.isBridge && keepAliveIntervalMs > 0) {
  this.keepAliveTimer = setInterval(...)
}
```

**风险**：非 Bridge 模式的远程会话可能因空闲而被代理关闭。

### 6.2 边界情况

| 场景 | 处理 |
|------|------|
| 无认证 token | 记录错误日志，继续尝试连接 |
| 传输层关闭 | 触发 `inputStream.end()`，通知上层 |
| CCR v2 初始化失败 | 调用 `gracefulShutdown(1)` 退出 |
| 重复 tool_use_id | `resolvedToolUseIds` Set 去重（父类实现） |
| 大量并发消息 | `outbound` Stream 队列缓冲 |

### 6.3 改进建议

#### 6.3.1 增强错误恢复
```typescript
// 当前：CCR 初始化失败直接退出
init.catch((error) => {
  logError(...)
  void gracefulShutdown(1, 'other')
})

// 建议：增加重试和降级逻辑
init.catch(async (error) => {
  if (error instanceof CCRInitError && error.reason === 'worker_register_failed') {
    // 尝试降级到 v1 协议
    if (allowV1Fallback) {
      this.ccrClient = null
      return
    }
  }
  gracefulShutdown(1, 'other')
})
```

#### 6.3.2 统一 Keep-Alive 策略
当前 Keep-Alive 仅在 Bridge 模式下启用，建议：
- 根据连接空闲时间动态调整
- 所有远程模式统一支持

#### 6.3.3 增强可观测性
- 添加连接状态指标（连接时长、重连次数）
- 添加消息延迟直方图
- 添加 token 刷新成功率监控

#### 6.3.4 代码结构优化
```typescript
// 当前：构造函数过长 (~200 行)
// 建议：提取初始化步骤为私有方法
constructor(...) {
  this.setupInputStream()
  this.setupTransport()
  this.setupCCRv2()
  this.setupKeepAlive()
  this.setupCleanup()
}
```

### 6.4 测试建议

1. **单元测试**：模拟 Transport 接口测试 RemoteIO 逻辑
2. **集成测试**：使用 mock CCR 服务器测试完整流程
3. **故障注入**：测试网络中断、token 过期、epoch 冲突场景
4. **性能测试**：测试高并发消息写入的吞吐量和延迟

---

## 7. 版本历史与演进

| 版本 | 变更 |
|------|------|
| v1 | WebSocket 全双工通信 |
| v1.5 | HybridTransport: WebSocket 读 + HTTP POST 写 |
| v2 (CCR v2) | SSETransport: SSE 读 + HTTP POST 写，支持内部事件持久化 |

CCR v2 主要改进：
- 更好的可扩展性（SSE 支持更多并发连接）
- 内部事件持久化支持会话恢复
- 端到端事件投递确认
- Worker epoch 机制防止幽灵会话
