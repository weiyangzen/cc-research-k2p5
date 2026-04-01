# src/commands/bridge 深度研究文档

## 1. 场景与职责

### 1.1 功能定位

`src/commands/bridge` 目录实现了 Claude Code CLI 的 **Remote Control（远程控制）** 功能，即 `/remote-control`（别名 `/rc`）命令。该功能允许用户通过 claude.ai 网站或移动应用远程连接和控制本地 CLI 会话，实现双向通信：

- **Outbound**: 本地 CLI 的消息（user/assistant）同步到云端会话
- **Inbound**: 云端用户输入注入到本地 CLI 会话

### 1.2 使用场景

1. **移动办公**: 用户在手机上通过 claude.ai 访问家中/办公室的 CLI 会话
2. **多设备协作**: 桌面端启动任务，移动端继续查看或干预
3. **团队共享**: 会话 URL 分享给团队成员（配合权限控制）

### 1.3 架构位置

```
┌─────────────────────────────────────────────────────────────┐
│                     claude.ai (Web/Mobile)                   │
└───────────────────────┬─────────────────────────────────────┘
                        │ HTTPS/WSS
┌───────────────────────▼─────────────────────────────────────┐
│              Anthropic CCR (Claude Code Remote)              │
│         - Session Ingress API (/v1/code/sessions)            │
│         - Environment API (/v1/environments/bridge)          │
└───────────────────────┬─────────────────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────────────────┐
│              src/commands/bridge (本目录)                     │
│  ┌─────────────┐  ┌──────────────┐  ┌─────────────────────┐ │
│  │ bridge.tsx  │  │ initReplBridge│  │ replBridge.ts      │ │
│  │ (UI/命令)    │  │ (初始化包装)   │  │ (核心桥接逻辑)      │ │
│  └─────────────┘  └──────────────┘  └─────────────────────┘ │
└───────────────────────┬─────────────────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────────────────┐
│              src/hooks/useReplBridge.tsx                     │
│              (REPL 集成 Hook)                                │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 命令入口 (`/remote-control`)

| 功能 | 说明 |
|------|------|
| 启用桥接 | 设置 `AppState.replBridgeEnabled = true`，触发 `useReplBridge` Hook |
| 断开连接 | 设置 `AppState.replBridgeEnabled = false`，触发清理逻辑 |
| 会话命名 | 支持 `/remote-control <name>` 为会话指定自定义标题 |
| 状态展示 | 已连接时显示会话 URL 和 QR 码，支持断开/继续操作 |

### 2.2 双模式架构

系统支持两种桥接实现路径：

#### v1: 基于 Environment API（传统模式）
- **文件**: `src/bridge/replBridge.ts` (initBridgeCore)
- **流程**: Register Environment → Poll for Work → Ack Work → WebSocket 连接
- **特点**: 支持多会话、持久化环境、复杂的生命周期管理

#### v2: 无 Environment API（env-less 模式）
- **文件**: `src/bridge/remoteBridgeCore.ts` (initEnvLessBridgeCore)
- **流程**: POST /v1/code/sessions → POST /bridge → SSE + CCRClient
- **特点**: 简化架构、直接连接、更低延迟

### 2.3 核心能力

| 能力 | 实现文件 | 说明 |
|------|----------|------|
| 消息同步 | `bridgeMessaging.ts` | 过滤、去重、转换 Message ↔ SDKMessage |
| 权限桥接 | `bridgePermissionCallbacks.ts` | 将本地权限请求转发到云端决策 |
| 会话管理 | `createSession.ts` | 创建/归档/更新会话元数据 |
| 传输抽象 | `replBridgeTransport.ts` | v1 (HybridTransport) / v2 (SSETransport + CCRClient) |
| 心跳保活 | `jwtUtils.ts` | JWT Token 自动刷新调度 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 初始化流程 (v2 env-less 路径)

```typescript
// src/bridge/remoteBridgeCore.ts:initEnvLessBridgeCore

async function initEnvLessBridgeCore(params: EnvLessBridgeParams): Promise<ReplBridgeHandle | null> {
  // 1. 创建会话 (POST /v1/code/sessions)
  const sessionId = await createCodeSession(baseUrl, accessToken, title, ...)
  
  // 2. 获取桥接凭证 (POST /bridge → worker_jwt, epoch, expires_in)
  const credentials = await fetchRemoteCredentials(sessionId, baseUrl, accessToken, ...)
  
  // 3. 创建 v2 传输层 (SSETransport + CCRClient)
  const transport = await createV2ReplTransport({
    sessionUrl: buildCCRv2SdkUrl(credentials.api_base_url, sessionId),
    ingressToken: credentials.worker_jwt,
    epoch: credentials.worker_epoch,
    ...
  })
  
  // 4. 设置 JWT 刷新调度器
  refresh.scheduleFromExpiresIn(sessionId, credentials.expires_in)
  
  // 5. 返回 handle，包含 writeMessages/sendControlRequest/teardown 等方法
  return {
    bridgeSessionId: sessionId,
    writeMessages(messages) { ... },
    sendControlRequest(request) { ... },
    teardown() { ... },
    ...
  }
}
```

#### 3.1.2 消息转发流程

```typescript
// src/hooks/useReplBridge.tsx

// 本地消息 → 云端
useEffect(() => {
  if (!replBridgeConnected) return
  const newMessages = messages.slice(lastWrittenIndexRef.current)
  handle.writeMessages(newMessages)  // 过滤、去重、批量发送
}, [messages, replBridgeConnected])

// 云端消息 → 本地
async function handleInboundMessage(msg: SDKMessage): Promise<void> {
  const fields = extractInboundMessageFields(msg)
  const content = await resolveAndPrepend(msg, sanitized)  // 处理附件
  enqueue({
    value: content,
    mode: 'prompt',
    uuid,                    // 保留原始 UUID 防止重复
    skipSlashCommands: true, // 桥接消息特殊处理
    bridgeOrigin: true
  })
}
```

#### 3.1.3 权限请求桥接流程

```typescript
// 本地工具权限请求 → 云端决策
const permissionCallbacks: BridgePermissionCallbacks = {
  sendRequest(requestId, toolName, input, ...) {
    handle.sendControlRequest({
      type: 'control_request',
      request: {
        subtype: 'can_use_tool',
        tool_name: toolName,
        input,
        ...
      }
    })
  },
  
  onResponse(requestId, handler) {
    pendingPermissionHandlers.set(requestId, handler)
    // 云端决策通过 handlePermissionResponse 回调返回
  }
}
```

### 3.2 关键数据结构

#### 3.2.1 BridgeConfig (环境配置)

```typescript
// src/bridge/types.ts

type BridgeConfig = {
  dir: string                    // 工作目录
  machineName: string            // 主机名
  branch: string                 // Git 分支
  gitRepoUrl: string | null      // Git 仓库 URL
  maxSessions: number            // 最大并发会话数
  spawnMode: SpawnMode           // 'single-session' | 'worktree' | 'same-dir'
  verbose: boolean
  sandbox: boolean
  bridgeId: string               // 客户端生成的 UUID
  workerType: string             // 'claude_code' | 'claude_code_assistant'
  environmentId: string          // 环境 ID（客户端生成）
  reuseEnvironmentId?: string    // 重连时使用的服务端环境 ID
  apiBaseUrl: string             // API 基础 URL
  sessionIngressUrl: string      // Session Ingress URL
  sessionTimeoutMs?: number      // 会话超时（默认 24h）
}
```

#### 3.2.2 ReplBridgeHandle (操作句柄)

```typescript
// src/bridge/replBridge.ts

type ReplBridgeHandle = {
  bridgeSessionId: string        // 会话 ID (cse_* 或 session_*)
  environmentId: string          // 环境 ID (v2 为空字符串)
  sessionIngressUrl: string      // Ingress 基础 URL
  
  // 消息写入
  writeMessages(messages: Message[]): void
  writeSdkMessages(messages: SDKMessage[]): void
  
  // 控制请求/响应
  sendControlRequest(request: SDKControlRequest): void
  sendControlResponse(response: SDKControlResponse): void
  sendControlCancelRequest(requestId: string): void
  
  // 会话结束标记
  sendResult(): void
  
  // 清理
  teardown(): Promise<void>
}
```

#### 3.2.3 WorkSecret (工作凭证)

```typescript
// src/bridge/types.ts

type WorkSecret = {
  version: number
  session_ingress_token: string  // JWT Token
  api_base_url: string
  sources: Array<{
    type: string
    git_info?: { type: string; repo: string; ref?: string; token?: string }
  }>
  auth: Array<{ type: string; token: string }>
  claude_code_args?: Record<string, string> | null
  mcp_config?: unknown | null
  environment_variables?: Record<string, string> | null
  use_code_sessions?: boolean    // 是否使用 CCR v2
}
```

### 3.3 通信协议

#### 3.3.1 v1 协议 (WebSocket)

```
Client                              Server
  │                                   │
  ├─ POST /v1/environments/bridge ──→│  (注册环境)
  │←─ environment_id + secret ───────┤
  │                                   │
  ├─ GET /v1/environments/{id}/work ─→│  (长轮询工作)
  │←─ WorkResponse (session/health) ─┤
  │                                   │
  ├─ POST /work/{id}/ack ───────────→│  (确认工作)
  │                                   │
  ├─ wss://.../session_ingress/ws ──→│  (WebSocket 连接)
  │←─ SSE 流 (用户消息、控制请求) ─────┤
  ├─ POST /v1/sessions/{id}/events ─→│  (发送消息)
```

#### 3.3.2 v2 协议 (SSE + HTTP)

```
Client                              Server
  │                                   │
  ├─ POST /v1/code/sessions ────────→│  (创建会话)
  │←─ session_id ────────────────────┤
  │                                   │
  ├─ POST /v1/code/sessions/{id}/bridge→│ (获取 worker JWT)
  │←─ worker_jwt + epoch + expires_in ┤
  │                                   │
  ├─ POST /worker/register ─────────→│  (注册 worker，可选)
  │                                   │
  ├─ GET /worker/events/stream ─────→│  (SSE 读取流)
  │←─ SSE 事件流 ─────────────────────┤
  ├─ POST /worker/events ───────────→│  (批量写入事件)
  ├─ PUT /worker (heartbeat/state) ─→│  (心跳/状态更新)
```

### 3.4 关键算法与机制

#### 3.4.1 UUID 去重机制 (BoundedUUIDSet)

```typescript
// src/bridge/bridgeMessaging.ts

class BoundedUUIDSet {
  private readonly capacity: number        // 默认 2000
  private readonly ring: (string | undefined)[]
  private readonly set = new Set<string>()
  private writeIdx = 0

  add(uuid: string): void {
    if (this.set.has(uuid)) return
    // 环形缓冲区淘汰最旧条目
    const evicted = this.ring[this.writeIdx]
    if (evicted !== undefined) this.set.delete(evicted)
    this.ring[this.writeIdx] = uuid
    this.set.add(uuid)
    this.writeIdx = (this.writeIdx + 1) % this.capacity
  }
}
```

用途：
- **Echo 过滤**: 防止将自己发送的消息重新注入
- **重传去重**: 防止服务器重传导致的重复处理

#### 3.4.2 指数退避重连

```typescript
// src/bridge/replBridge.ts

const POLL_ERROR_INITIAL_DELAY_MS = 2_000
const POLL_ERROR_MAX_DELAY_MS = 60_000
const POLL_ERROR_GIVE_UP_MS = 15 * 60 * 1000  // 15分钟放弃

// 轮询错误时使用指数退避
delay = Math.min(initialDelay * 2^attempts, maxDelay)
```

#### 3.4.3 JWT 刷新调度

```typescript
// src/bridge/jwtUtils.ts

function createTokenRefreshScheduler({
  refreshBufferMs = 5 * 60 * 1000,  // 默认提前 5 分钟刷新
  onRefresh
}) {
  scheduleFromExpiresIn(sessionId: string, expiresInSeconds: number) {
    const delayMs = expiresInSeconds * 1000 - refreshBufferMs
    setTimeout(() => onRefresh(sessionId, ...), delayMs)
  }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 命令入口

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `src/commands/bridge/index.ts` | 命令定义与懒加载 | `bridge` (Command 对象) |
| `src/commands/bridge/bridge.tsx` | UI 组件与业务逻辑 | `BridgeToggle`, `BridgeDisconnectDialog` |

### 4.2 核心桥接实现

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `src/bridge/initReplBridge.ts` | REPL 初始化包装 | `initReplBridge()` |
| `src/bridge/replBridge.ts` | v1 核心桥接逻辑 | `initBridgeCore()`, `BridgeCoreParams` |
| `src/bridge/remoteBridgeCore.ts` | v2 env-less 核心 | `initEnvLessBridgeCore()` |
| `src/bridge/replBridgeTransport.ts` | 传输层抽象 | `ReplBridgeTransport`, `createV1ReplTransport`, `createV2ReplTransport` |

### 4.3 协议与 API

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `src/bridge/bridgeApi.ts` | Environment API 客户端 | `createBridgeApiClient()`, `BridgeFatalError` |
| `src/bridge/createSession.ts` | 会话生命周期 API | `createBridgeSession()`, `archiveBridgeSession()` |
| `src/bridge/codeSessionApi.ts` | v2 会话 API | `createCodeSession()`, `fetchRemoteCredentials()` |
| `src/bridge/bridgeMessaging.ts` | 消息处理与路由 | `handleIngressMessage()`, `handleServerControlRequest()`, `BoundedUUIDSet` |

### 4.4 配置与状态

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `src/bridge/types.ts` | 类型定义 | `BridgeConfig`, `WorkSecret`, `SessionHandle`, `BridgeApiClient` |
| `src/bridge/bridgeEnabled.ts` | 功能开关检查 | `isBridgeEnabled()`, `getBridgeDisabledReason()` |
| `src/bridge/bridgeConfig.ts` | 配置读取 | `getBridgeAccessToken()`, `getBridgeBaseUrl()` |
| `src/bridge/envLessBridgeConfig.ts` | v2 配置 | `getEnvLessBridgeConfig()` |
| `src/bridge/pollConfig.ts` | 轮询配置 | `getPollIntervalConfig()` |

### 4.5 工具与辅助

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `src/bridge/workSecret.ts` | Work Secret 编解码 | `decodeWorkSecret()`, `buildSdkUrl()`, `registerWorker()` |
| `src/bridge/sessionIdCompat.ts` | 会话 ID 兼容性 | `toCompatSessionId()`, `toInfraSessionId()` |
| `src/bridge/jwtUtils.ts` | JWT 刷新调度 | `createTokenRefreshScheduler()` |
| `src/bridge/bridgePermissionCallbacks.ts` | 权限回调类型 | `BridgePermissionCallbacks`, `isBridgePermissionResponse()` |
| `src/bridge/inboundMessages.ts` | 入站消息处理 | `extractInboundMessageFields()` |
| `src/bridge/inboundAttachments.ts` | 附件处理 | `resolveAndPrepend()` |

### 4.6 UI 与状态管理

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `src/hooks/useReplBridge.tsx` | REPL 集成 Hook | `useReplBridge()`, `BRIDGE_FAILURE_DISMISS_MS` |
| `src/bridge/bridgeUI.ts` | 独立桥接 UI | `createBridgeLogger()` |
| `src/bridge/bridgeStatusUtil.ts` | 状态工具函数 | `buildBridgeConnectUrl()`, `formatDuration()` |
| `src/bridge/sessionRunner.ts` | 会话进程管理 | `createSessionSpawner()`, `safeFilenameId()` |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
src/commands/bridge/
  ├─→ src/bridge/* (核心桥接实现)
  ├─→ src/commands.ts (命令注册)
  ├─→ src/state/AppState.ts (全局状态)
  ├─→ src/hooks/useReplBridge.tsx (REPL 集成)
  ├─→ src/components/design-system/* (UI 组件)
  └─→ src/ink.js (终端渲染)

src/bridge/*
  ├─→ src/services/analytics/growthbook.js (功能开关)
  ├─→ src/services/oauth/client.js (OAuth 认证)
  ├─→ src/utils/auth.js (Token 管理)
  ├─→ src/utils/config.ts (配置持久化)
  ├─→ src/cli/transports/* (传输层: HybridTransport, SSETransport, CCRClient)
  └─→ src/entrypoints/sdk/* (SDK 类型定义)
```

### 5.2 外部依赖

| 依赖 | 用途 |
|------|------|
| `axios` | HTTP API 调用 |
| `qrcode` | QR 码生成 |
| `chalk` | 终端颜色输出 |
| `zod/v4` | 配置校验 |

### 5.3 服务端依赖

| 服务 | API 端点 | 用途 |
|------|----------|------|
| CCR Session API | `/v1/code/sessions` | v2 会话管理 |
| CCR Environment API | `/v1/environments/bridge` | v1 环境管理 |
| Session Ingress | `/v1/session_ingress/ws` | v1 WebSocket |
| Worker API | `/worker/events/stream` | v2 SSE 流 |
| GrowthBook | Feature flags | 功能开关与配置 |

### 5.4 配置项

```typescript
// src/utils/config.ts GlobalConfig 接口

interface GlobalConfig {
  // 远程控制启动模式
  remoteControlSpawnMode?: 'same-dir' | 'worktree'
  
  // 是否在启动时自动连接
  remoteControlAtStartup?: boolean
  
  // OAuth 死令牌追踪（跨进程退避）
  bridgeOauthDeadExpiresAt?: number
  bridgeOauthDeadFailCount?: number
  
  // 远程对话框是否已展示
  remoteDialogSeen?: boolean
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 认证与授权风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| OAuth Token 泄露 | JWT 存储在内存，可能被其他进程读取 | 使用 `getAuthToken` 闭包而非全局变量 |
| 死令牌循环 | 过期令牌导致无限 401 重试 | `bridgeOauthDeadExpiresAt` 跨进程退避机制 |
| 权限提升 | 云端用户可能通过桥接执行本地命令 | `isBridgeSafeCommand` 白名单过滤 |

#### 6.1.2 稳定性风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| 消息丢失 | 传输断开时消息可能丢失 | `FlushGate` 队列 + `recentPostedUUIDs` 去重 |
| 重复注入 | 服务器重传导致消息重复 | `BoundedUUIDSet` 双重去重保护 |
| 会话泄漏 | 异常退出未归档会话 | `registerCleanup` 钩子确保 teardown |

#### 6.1.3 兼容性风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| v1/v2 切换 | 服务端开关切换导致客户端异常 | `isCseShimEnabled` 动态适配 |
| 会话 ID 格式 | `cse_*` vs `session_*` 格式差异 | `toCompatSessionId`/`toInfraSessionId` 转换 |
| 版本不匹配 | 客户端版本低于服务端要求 | `checkBridgeMinVersion()` 前置检查 |

### 6.2 边界条件

#### 6.2.1 连接边界

```typescript
// 最大连续初始化失败次数
const MAX_CONSECUTIVE_INIT_FAILURES = 3

// 轮询错误放弃时间
const POLL_ERROR_GIVE_UP_MS = 15 * 60 * 1000  // 15 分钟

// 连接超时
const connect_timeout_ms = 15_000  // 15 秒
```

#### 6.2.2 数据边界

```typescript
// UUID 去重缓冲区大小
const uuid_dedup_buffer_size = 2000

// 初始历史消息上限
const initialHistoryCap = 200

// 最大会话数
const maxSessions = 1  // REPL 模式
const maxSessions = 32 // 独立桥接模式
```

#### 6.2.3 超时边界

```typescript
// HTTP 请求超时
const http_timeout_ms = 10_000

// 归档请求超时（teardown 阶段）
const teardown_archive_timeout_ms = 1500  // 受限于 gracefulShutdown 的 2s 预算

// Token 刷新缓冲
const token_refresh_buffer_ms = 300_000  // 到期前 5 分钟刷新
```

### 6.3 改进建议

#### 6.3.1 架构层面

1. **统一传输层**: 当前 v1/v2 双路径增加维护成本，建议逐步迁移至 v2
   - 文件: `src/bridge/replBridge.ts`, `src/bridge/remoteBridgeCore.ts`
   - 行动: 待 `tengu_bridge_repl_v2` GrowthBook 开关全量后移除 v1 代码

2. **状态机重构**: 当前状态分散在 `AppState` 和本地 ref，建议集中管理
   - 文件: `src/hooks/useReplBridge.tsx`
   - 行动: 引入 `useReducer` 或状态机库

3. **错误处理标准化**: 不同路径错误处理不一致
   - 文件: `src/bridge/bridgeApi.ts`, `src/bridge/debugUtils.ts`
   - 行动: 统一错误码和重试策略

#### 6.3.2 性能优化

1. **消息批处理**: 当前逐条发送，高频场景效率低
   ```typescript
   // 建议: 引入写缓冲队列
   const writeBuffer: Message[] = []
   setInterval(() => flushBuffer(), 100)
   ```

2. **增量同步**: 初始历史消息全量发送，大会话启动慢
   - 建议: 服务端支持增量拉取，客户端仅发送摘要

3. **内存优化**: `BoundedUUIDSet` 固定 2000 容量可能不足
   - 建议: 根据会话长度动态调整

#### 6.3.3 可观测性

1. **指标埋点**: 当前仅依赖日志和 GrowthBook 事件
   - 建议: 增加 Prometheus 风格指标（连接时长、消息吞吐量、错误率）

2. **分布式追踪**: 跨服务端/客户端链路难以追踪
   - 建议: 引入 trace_id 贯穿全链路

#### 6.3.4 安全加固

1. **命令白名单审计**: `isBridgeSafeCommand` 维护成本高
   - 建议: 改为基于权限标记的自动推导

2. **Token 作用域限制**: 当前 JWT 权限较宽泛
   - 建议: 引入细粒度 scope（read-only vs read-write）

3. **会话绑定验证**: 防止会话 ID 被猜测/遍历
   - 建议: 增加设备指纹或二次验证

---

## 7. 附录

### 7.1 相关文件清单

```
src/
├── commands/
│   ├── bridge/
│   │   ├── index.ts              # 命令定义
│   │   └── bridge.tsx            # UI 实现
│   └── bridge-kick.ts            # 调试命令（ant-only）
├── bridge/
│   ├── types.ts                  # 核心类型定义
│   ├── bridgeEnabled.ts          # 功能开关
│   ├── bridgeConfig.ts           # 配置读取
│   ├── initReplBridge.ts         # REPL 初始化包装
│   ├── replBridge.ts             # v1 核心实现
│   ├── remoteBridgeCore.ts       # v2 env-less 实现
│   ├── replBridgeTransport.ts    # 传输层抽象
│   ├── bridgeApi.ts              # Environment API 客户端
│   ├── createSession.ts          # 会话生命周期
│   ├── codeSessionApi.ts         # v2 会话 API
│   ├── bridgeMessaging.ts        # 消息处理
│   ├── bridgePermissionCallbacks.ts # 权限回调
│   ├── workSecret.ts             # Work Secret 处理
│   ├── sessionIdCompat.ts        # ID 兼容性
│   ├── jwtUtils.ts               # JWT 刷新
│   ├── pollConfig.ts             # 轮询配置
│   ├── envLessBridgeConfig.ts    # v2 配置
│   ├── bridgeUI.ts               # 独立桥接 UI
│   ├── bridgeStatusUtil.ts       # 状态工具
│   ├── sessionRunner.ts          # 会话进程管理
│   ├── inboundMessages.ts        # 入站消息解析
│   ├── inboundAttachments.ts     # 附件处理
│   ├── bridgePointer.ts          # 崩溃恢复指针
│   ├── capacityWake.ts           # 容量信号
│   ├── flushGate.ts              # 刷新门控
│   ├── debugUtils.ts             # 调试工具
│   └── trustedDevice.ts          # 可信设备
└── hooks/
    └── useReplBridge.tsx         # REPL 集成 Hook
```

### 7.2 关键 GrowthBook Flags

| Flag | 用途 | 默认值 |
|------|------|--------|
| `tengu_ccr_bridge` | 功能总开关 | false |
| `tengu_bridge_repl_v2` | v2 env-less 路径 | false |
| `tengu_bridge_min_version` | v1 最低版本要求 | '0.0.0' |
| `tengu_bridge_repl_v2_config.min_version` | v2 最低版本要求 | '0.0.0' |
| `tengu_bridge_poll_interval_config` | 轮询间隔配置 | DEFAULT_POLL_CONFIG |
| `tengu_bridge_initial_history_cap` | 初始历史消息上限 | 200 |
| `tengu_bridge_repl_v2_cse_shim_enabled` | CSE ID 兼容层 | true |

### 7.3 调试技巧

```bash
# 启用桥接调试日志
export CLAUDE_DEBUG=1

# 强制使用 v2 路径（ant-only）
export CLAUDE_BRIDGE_USE_CCR_V2=1

# 覆盖桥接服务端点（ant-only）
export CLAUDE_BRIDGE_BASE_URL=https://...
export CLAUDE_BRIDGE_OAUTH_TOKEN=...

# 查看桥接状态
claude /remote-control

# 强制断开并重新连接
claude /remote-control --disconnect
```
