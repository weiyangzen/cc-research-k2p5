# src/cli 目录研究文档

## 目录结构概览

```
src/cli/
├── exit.ts                    # CLI 退出辅助函数
├── ndjsonSafeStringify.ts     # NDJSON 安全序列化
├── print.ts                   # Headless/Print 模式核心实现 (~5600行)
├── remoteIO.ts                # 远程 IO 传输层
├── structuredIO.ts            # 结构化 IO 协议处理
├── update.ts                  # 更新子命令处理
├── handlers/                  # CLI 子命令处理器
│   ├── agents.ts              # agents 子命令
│   ├── auth.ts                # auth 子命令 (login/logout/status)
│   ├── autoMode.ts            # auto-mode 子命令
│   ├── mcp.tsx                # MCP 子命令
│   ├── plugins.ts             # plugin 子命令
│   └── util.tsx               # 工具子命令 (doctor/setup-token/install)
└── transports/                # 传输层实现
    ├── HybridTransport.ts     # WebSocket读+HTTP POST写混合传输
    ├── SSETransport.ts        # SSE读+HTTP POST写传输
    ├── SerialBatchEventUploader.ts  # 串行批量事件上传器
    ├── WebSocketTransport.ts  # WebSocket 传输
    ├── WorkerStateUploader.ts # Worker 状态上传器
    ├── ccrClient.ts           # CCR (Claude Code Remote) 客户端
    └── transportUtils.ts      # 传输工具函数
```

---

## 1. 场景与职责

### 1.1 核心定位

`src/cli` 是 Claude Code CLI 的**基础设施层**，负责：

1. **进程生命周期管理**：CLI 入口、退出处理、信号处理
2. **传输层抽象**：WebSocket/SSE/HTTP 多种传输协议的支持
3. **Headless 模式**：`--print` 模式下的非交互式执行引擎
4. **SDK 协议实现**：与 Claude Code SDK 的通信协议（StructuredIO）
5. **子命令处理**：各类 CLI 子命令的具体实现

### 1.2 使用场景

| 场景 | 入口 | 主要模块 |
|------|------|----------|
| 交互式 REPL | `src/entrypoints/cli.tsx` | 快速路径检查后直接加载 main.tsx |
| Headless/Print 模式 | `--print` 或 `--output-format` | `print.ts` + `structuredIO.ts` |
| Remote/Bridge 模式 | `remote-control` 子命令 | `remoteIO.ts` + transports |
| MCP Server 模式 | `mcp serve` 子命令 | `handlers/mcp.tsx` |
| 后台会话 | `ps/logs/attach/kill` | `cli/bg.js` (外部引用) |
| 自更新 | `update` 子命令 | `update.ts` |

---

## 2. 功能点目的

### 2.1 传输层 (transports/)

#### 2.1.1 WebSocketTransport
- **目的**：提供基于 WebSocket 的双向实时通信
- **关键特性**：
  - 自动重连机制（指数退避 + 抖动）
  - 消息缓冲区（CircularBuffer）支持断线重传
  - Ping/Pong 保活检测
  - 系统睡眠/唤醒检测
  - 支持 Bun 原生 WebSocket 和 Node.js ws 库

#### 2.1.2 SSETransport (CCR v2)
- **目的**：SSE (Server-Sent Events) 读取 + HTTP POST 写入的混合传输
- **关键特性**：
  - SSE 帧解析器（`parseSSEFrames`）
  - Last-Event-ID 支持断点续传
  - 序列号去重机制（防止重复处理）
  - 活跃度超时检测（45秒无数据则重连）
  - 10分钟重连时间预算

#### 2.1.3 HybridTransport
- **目的**：WebSocket 读取 + HTTP POST 写入的混合模式
- **关键特性**：
  - `stream_event` 批量缓冲（100ms 窗口）
  - 串行批量事件上传（`SerialBatchEventUploader`）
  - 背压控制（maxQueueSize: 100,000）
  - 无限重试 + 指数退避

#### 2.1.4 CCRClient
- **目的**：Claude Code Remote v2 协议客户端
- **关键特性**：
  - Worker 生命周期管理（epoch、heartbeat）
  - 事件上传（client events、internal events）
  - 送达状态报告（delivery tracking）
  - `text_delta` 流事件聚合（`accumulateStreamEvents`）
  - 会话恢复（读取 internal events）

### 2.2 协议层

#### 2.2.1 StructuredIO
- **目的**：SDK 控制协议的消息编解码和状态管理
- **核心功能**：
  - NDJSON 消息解析与生成
  - 控制请求/响应匹配（pendingRequests Map）
  - 权限请求处理（`createCanUseTool`）
  - Hook 回调支持（`createHookCallback`）
  - MCP 消息转发（`sendMcpMessage`）
  - 沙箱网络权限回调（`createSandboxAskCallback`）

#### 2.2.2 RemoteIO
- **目的**：远程会话的双向流传输
- **核心功能**：
  - 基于 `PassThrough` 流的输入处理
  - 传输层抽象（WebSocket/SSE 自动选择）
  - CCR v2 客户端集成
  - Keep-alive 心跳（Bridge 模式）
  - 会话 Ingress Token 刷新

### 2.3 Headless 执行引擎 (print.ts)

#### 2.3.1 runHeadless
- **目的**：非交互式模式的主入口
- **关键流程**：
  1. 初始化沙箱（如果启用）
  2. 加载初始消息（resume/continue/teleport 处理）
  3. 设置 MCP 客户端和工具
  4. 启动后台插件安装（可选同步）
  5. 进入主循环处理命令队列

#### 2.3.2 runHeadlessStreaming
- **目的**：核心消息处理循环（~1700 行）
- **关键机制**：
  - 命令队列批处理（`canBatchWith`）
  - 背景 Agent 等待逻辑
  - 团队/队友消息轮询
  - Cron 调度器集成
  - 控制请求处理（initialize/interrupt/set_permission_mode 等）

### 2.4 子命令处理器 (handlers/)

| 处理器 | 功能 |
|--------|------|
| `auth.ts` | OAuth 登录/登出/状态查询，支持 refresh token 快捷登录 |
| `agents.ts` | 列出配置的智能体（Agent） |
| `autoMode.ts` | auto-mode 规则管理（defaults/config/critique） |
| `mcp.tsx` | MCP 服务器管理（add/remove/list/get/serve） |
| `plugins.ts` | 插件市场管理（install/uninstall/enable/disable/update） |
| `util.tsx` | 工具命令（doctor/setup-token/install） |

---

## 3. 具体技术实现

### 3.1 传输协议选择逻辑

```typescript
// transportUtils.ts
function getTransportForUrl(url, headers, sessionId, refreshHeaders): Transport {
  if (isEnvTruthy(process.env.CLAUDE_CODE_USE_CCR_V2)) {
    // v2: SSE + POST
    return new SSETransport(sseUrl, headers, sessionId, refreshHeaders)
  }
  
  if (url.protocol === 'ws:' || url.protocol === 'wss:') {
    if (isEnvTruthy(process.env.CLAUDE_CODE_POST_FOR_SESSION_INGRESS_V2)) {
      // Hybrid: WebSocket + POST
      return new HybridTransport(url, headers, sessionId, refreshHeaders)
    }
    // v1: Pure WebSocket
    return new WebSocketTransport(url, headers, sessionId, refreshHeaders)
  }
}
```

### 3.2 消息批处理与背压

```typescript
// SerialBatchEventUploader.ts
class SerialBatchEventUploader<T> {
  private pending: T[] = []
  private draining = false
  
  async enqueue(events: T | T[]): Promise<void> {
    // 背压：等待队列有空间
    while (this.pending.length + items.length > this.config.maxQueueSize) {
      await new Promise(resolve => this.backpressureResolvers.push(resolve))
    }
    this.pending.push(...items)
    void this.drain()  // 触发 drain 循环
  }
  
  private async drain(): Promise<void> {
    while (this.pending.length > 0 && !this.closed) {
      const batch = this.takeBatch()
      try {
        await this.config.send(batch)
      } catch (err) {
        // 失败：重新入队 + 指数退避重试
        this.pending = batch.concat(this.pending)
        await this.sleep(this.retryDelay(failures))
      }
    }
  }
}
```

### 3.3 Stream Event 聚合

```typescript
// ccrClient.ts - accumulateStreamEvents
function accumulateStreamEvents(
  buffer: SDKPartialAssistantMessage[],
  state: StreamAccumulatorState,
): EventPayload[] {
  for (const msg of buffer) {
    switch (msg.event.type) {
      case 'message_start':
        // 记录当前 scope 的活跃消息 ID
        state.scopeToMessage.set(scopeKey(msg), msg.event.message.id)
        state.byMessage.set(id, [])
        break
      case 'content_block_delta':
        // 累积 text_delta 到完整快照
        const chunks = blocks[msg.event.index] ??= []
        chunks.push(msg.event.delta.text)
        // 发射完整文本快照（而非增量）
        out.push({
          event: {
            type: 'content_block_delta',
            delta: { type: 'text_delta', text: chunks.join('') }
          }
        })
        break
    }
  }
}
```

### 3.4 权限请求竞速机制

```typescript
// structuredIO.ts - createCanUseTool
async function canUseTool(tool, input, toolUseContext, ...): Promise<PermissionDecision> {
  // 1. 本地权限检查
  const mainPermissionResult = await hasPermissionsToUseTool(...)
  if (mainPermissionResult.behavior !== 'prompt') {
    return mainPermissionResult  // 直接允许/拒绝
  }
  
  // 2. 启动 Hook 评估（后台）
  const hookAbortController = new AbortController()
  const hookPromise = executePermissionRequestHooksForSDK(...)
  
  // 3. 启动 SDK 权限提示（前台）
  const sdkPromise = this.sendRequest<PermissionToolOutput>(...)
  
  // 4. 竞速：谁先完成用谁的结果
  const winner = await Promise.race([hookPromise, sdkPromise])
  if (winner.source === 'hook' && winner.decision) {
    hookAbortController.abort()  // 取消 SDK 请求
    return winner.decision
  }
  return permissionPromptToolResultToPermissionDecision(winner.result)
}
```

### 3.5 Worker 生命周期 (CCR v2)

```typescript
// CCRClient 初始化流程
async initialize(epoch?: number): Promise<...> {
  // 1. 从环境变量或参数获取 epoch
  this.workerEpoch = epoch ?? parseInt(process.env.CLAUDE_CODE_WORKER_EPOCH)
  
  // 2. 注册 worker（PUT /worker）
  await this.request('put', '/worker', {
    worker_status: 'idle',
    worker_epoch: this.workerEpoch,
  })
  
  // 3. 启动心跳（20秒间隔）
  this.startHeartbeat()
  
  // 4. 恢复 worker 状态（GET /worker）
  return this.getWorkerState()
}

// 409 冲突处理（epoch 过期）
private handleEpochMismatch(): never {
  this.onEpochMismatch()  // 默认：process.exit(1)
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 CLI 入口到 Headless 模式

```
src/entrypoints/cli.tsx
  └── main()
      └── cliMain() [src/main.tsx]
          └── 解析 --print / --output-format
              └── runHeadless() [src/cli/print.ts:455]
                  ├── 初始化 StructuredIO/RemoteIO
                  ├── loadInitialMessages()
                  └── runHeadlessStreaming() [src/cli/print.ts:976]
                      └── 主消息循环
```

### 4.2 远程会话连接

```
src/cli/print.ts
  └── getStructuredIO()
      └── 如果有 --sdk-url
          └── new RemoteIO(url, initialPrompt, replayUserMessages)
              ├── 创建 PassThrough 输入流
              ├── getTransportForUrl() → SSETransport/HybridTransport/WebSocketTransport
              ├── 初始化 CCRClient (if CCR v2)
              └── 启动连接
```

### 4.3 MCP 服务器管理

```
src/cli/handlers/mcp.tsx
  ├── mcpServeHandler() → 启动 MCP Server 模式
  ├── mcpAddJsonHandler() → 添加 MCP 配置
  ├── mcpRemoveHandler() → 移除 MCP 配置
  ├── mcpListHandler() → 列出并健康检查
  └── mcpGetHandler() → 获取单个配置详情
```

### 4.4 插件管理

```
src/cli/handlers/plugins.ts
  ├── pluginInstallHandler() → installPlugin()
  ├── pluginUninstallHandler() → uninstallPlugin()
  ├── pluginEnableHandler() → enablePlugin()
  ├── pluginDisableHandler() → disablePlugin()
  ├── pluginListHandler() → loadInstalledPluginsV2()
  └── marketplace*Handler() → 市场源管理
```

### 4.5 关键数据结构

#### Transport 接口
```typescript
// 隐式接口（通过类实现推断）
interface Transport {
  connect(): Promise<void>
  write(message: StdoutMessage): Promise<void>
  close(): void
  setOnData(callback: (data: string) => void): void
  setOnClose(callback: (closeCode?: number) => void): void
  isConnectedStatus(): boolean
  isClosedStatus(): boolean
}
```

#### SDK 控制消息类型
```typescript
// controlTypes.ts
 type StdoutMessage = 
  | SDKUserMessage
  | SDKAssistantMessage
  | SDKSystemMessage
  | SDKControlRequest
  | SDKControlResponse
  | SDKStreamEvent
  | SDKRateLimitEvent
  | ...
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 依赖模块 | 用途 |
|----------|------|
| `src/bootstrap/state.ts` | 会话状态管理（sessionId、model、flags） |
| `src/services/mcp/client.ts` | MCP 客户端连接管理 |
| `src/services/oauth/index.ts` | OAuth 认证流程 |
| `src/utils/permissions/*.ts` | 权限系统 |
| `src/utils/sessionState.ts` | 会话状态变更通知 |
| `src/utils/gracefulShutdown.ts` | 优雅关闭 |
| `src/utils/messageQueueManager.ts` | 命令队列管理 |
| `src/QueryEngine.ts` | 核心查询引擎（ask） |

### 5.2 外部依赖

| 包 | 用途 |
|----|------|
| `axios` | HTTP 请求（POST 写入、心跳） |
| `ws` | Node.js WebSocket 客户端 |
| `@modelcontextprotocol/sdk` | MCP 协议类型 |
| `zod` | 控制消息验证 |
| `react` / `ink` | TUI 组件（handlers/util.tsx） |

### 5.3 环境变量

| 变量 | 用途 |
|------|------|
| `CLAUDE_CODE_USE_CCR_V2` | 启用 CCR v2 (SSE+POST) |
| `CLAUDE_CODE_POST_FOR_SESSION_INGRESS_V2` | 启用 Hybrid 传输 |
| `CLAUDE_CODE_WORKER_EPOCH` | Worker 纪元（CCR v2） |
| `CLAUDE_CODE_SESSION_ACCESS_TOKEN` | 会话认证 Token |
| `CLAUDE_CODE_REMOTE` | 远程模式标志 |
| `CLAUDE_CODE_SYNC_PLUGIN_INSTALL` | 同步插件安装 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 消息重复处理风险
- **位置**：`SSETransport.ts` 序列号去重
- **风险**：网络重连后可能收到重复消息
- **缓解**：`seenSequenceNums` Set 去重，但仅保留最近 1000 个

#### 6.1.2 Worker Epoch 冲突
- **位置**：`ccrClient.ts` 409 处理
- **风险**：新 Worker 启动时旧 Worker 仍在运行
- **缓解**：默认 `process.exit(1)`，但 replBridge 会覆盖为优雅关闭

#### 6.1.3 背压死锁
- **位置**：`SerialBatchEventUploader.ts`
- **风险**：`maxQueueSize` 设置不当可能导致 `enqueue` 永久阻塞
- **缓解**：HybridTransport 设置 100,000 的较大队列

#### 6.1.4 沙箱初始化失败
- **位置**：`print.ts` 沙箱检查
- **风险**：用户显式启用沙箱但依赖缺失时静默禁用
- **缓解**：`getSandboxUnavailableReason()` 检查并输出警告/错误

### 6.2 边界情况

| 场景 | 处理 |
|------|------|
| 网络完全断开 | 10分钟重连预算后放弃 |
| 系统睡眠唤醒 | 检测时间间隙，重置重连预算 |
| 进程 SIGSTOP/SIGCONT | Ping 间隔检测，强制重连 |
| 超大消息体 | `maxBatchBytes` 限制（10MB） |
| 并发控制请求 | `pendingRequests` Map 匹配 request_id |
| 孤儿权限响应 | `setUnexpectedResponseCallback` 处理 |

### 6.3 改进建议

#### 6.3.1 可观测性
- 当前：依赖 `logForDiagnosticsNoPII` 和 `logForDebugging`
- 建议：结构化日志输出，支持 OpenTelemetry 追踪

#### 6.3.2 传输层抽象
- 当前：Transport 接口隐式，通过类实现推断
- 建议：显式 TypeScript 接口定义，统一错误处理

#### 6.3.3 测试覆盖
- 当前：复杂的状态机（重连、批处理）缺乏单元测试
- 建议：为 `SerialBatchEventUploader`、`accumulateStreamEvents` 添加单元测试

#### 6.3.4 配置管理
- 当前：环境变量分散在各处
- 建议：集中配置模式，统一验证和默认值

#### 6.3.5 代码组织
- 当前：`print.ts` 超过 5000 行，职责过多
- 建议：拆分为多个模块（队列处理、MCP 管理、控制请求处理等）

---

## 7. 关键文件索引

| 文件 | 行数 | 核心职责 |
|------|------|----------|
| `src/cli/print.ts` | ~5600 | Headless 执行引擎 |
| `src/cli/structuredIO.ts` | ~860 | SDK 协议实现 |
| `src/cli/remoteIO.ts` | ~255 | 远程传输封装 |
| `src/cli/transports/ccrClient.ts` | ~1000 | CCR v2 客户端 |
| `src/cli/transports/WebSocketTransport.ts` | ~800 | WebSocket 传输 |
| `src/cli/transports/SSETransport.ts` | ~710 | SSE 传输 |
| `src/cli/transports/HybridTransport.ts` | ~280 | 混合传输 |
| `src/cli/transports/SerialBatchEventUploader.ts` | ~275 | 批量上传器 |
| `src/cli/handlers/plugins.ts` | ~880 | 插件管理 |
| `src/cli/handlers/mcp.tsx` | ~360 | MCP 管理 |
| `src/cli/handlers/auth.ts` | ~330 | 认证管理 |
| `src/entrypoints/cli.tsx` | ~300 | CLI 入口 |
