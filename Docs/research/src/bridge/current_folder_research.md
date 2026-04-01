# src/bridge 目录深度研究文档

## 1. 场景与职责

`src/bridge` 目录实现了 **Claude Code Remote Control (远程控制)** 功能，允许用户通过 claude.ai/code 网页或移动应用远程控制本地 CLI 会话。这是 Claude Code 的核心差异化功能之一，实现了"随时随地编码"的产品愿景。

### 1.1 主要使用场景

1. **REPL 桥接模式** (`/remote-control` 命令): 在交互式 CLI 会话中启用双向桥接，本地会话与远程会话实时同步
2. **独立桥接模式** (`claude remote-control` 命令): 启动持久化的桥接服务器，支持多会话并发
3. **CCR Mirror 模式**: 仅 outbound 的事件转发模式，本地会话在 claude.ai 上可见但不可远程控制
4. **Assistant 模式** (KAIROS): 持久化会话连续性，跨 CLI 重启保持会话状态

### 1.2 核心职责

- **环境注册与管理**: 向 CCR (Claude Code Remote) 后端注册本地环境
- **会话生命周期管理**: 创建、归档、恢复远程会话
- **双向消息同步**: 将本地消息实时推送到云端，接收来自云端的用户输入
- **权限桥接**: 将本地权限请求转发到远程客户端（手机/网页）进行确认
- **Token 刷新管理**: 自动处理 OAuth 和 JWT Token 的过期刷新
- **多会话支持**: 支持 worktree/same-dir/single-session 三种 spawn 模式

## 2. 功能点目的

### 2.1 双架构实现

| 组件 | v1 (Env-based) | v2 (Env-less) |
|------|---------------|---------------|
| 入口 | `initBridgeCore` in `replBridge.ts` | `initEnvLessBridgeCore` in `remoteBridgeCore.ts` |
| 传输层 | WebSocket (HybridTransport) | SSE + CCRClient |
| 认证方式 | OAuth + JWT | 仅 JWT (worker_jwt) |
| 轮询机制 | 长轮询工作队列 | 直接连接，无轮询 |
| 适用场景 | Daemon/多会话 | REPL/快速连接 |
| GrowthBook Gate | `tengu_ccr_bridge` | `tengu_bridge_repl_v2` |

### 2.2 关键功能模块

| 文件 | 功能目的 |
|------|---------|
| `bridgeMain.ts` | 独立桥接服务器主循环，支持多会话并发 |
| `replBridge.ts` | REPL 桥接核心，单会话长连接管理 |
| `remoteBridgeCore.ts` | v2 无环境桥接实现，简化连接流程 |
| `bridgeApi.ts` | Environments API 客户端（注册、轮询、心跳） |
| `codeSessionApi.ts` | Code Sessions API 客户端（创建、归档） |
| `replBridgeTransport.ts` | 传输层抽象（v1/v2 统一接口） |
| `sessionRunner.ts` | 子进程会话管理（spawn/kill/监控） |
| `bridgeMessaging.ts` | 消息路由、去重、控制请求处理 |
| `jwtUtils.ts` | JWT Token 刷新调度器 |
| `bridgeUI.ts` | 终端 UI 状态显示（QR 码、连接状态） |

## 3. 具体技术实现

### 3.1 核心数据流

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Claude Code   │◄───►│   Bridge Layer   │◄───►│  claude.ai CCR  │
│    (REPL/CLI)   │     │  (src/bridge)    │     │   (Backend)     │
└─────────────────┘     └──────────────────┘     └─────────────────┘
         │                       │                       │
         │  1. writeMessages()   │                       │
         │──────────────────────►│                       │
         │                       │  2. POST /worker/events│
         │                       │──────────────────────►│
         │                       │                       │
         │                       │  3. SSE /worker/events │
         │                       │◄──────────────────────│
         │  4. onInboundMessage  │                       │
         │◄──────────────────────│                       │
```

### 3.2 关键数据结构

#### BridgeConfig (环境配置)
```typescript
// types.ts:81-115
type BridgeConfig = {
  dir: string                    // 工作目录
  machineName: string            // 机器名
  branch: string                 // Git 分支
  gitRepoUrl: string | null      // Git 仓库 URL
  maxSessions: number            // 最大并发会话数
  spawnMode: SpawnMode           // 'single-session' | 'worktree' | 'same-dir'
  bridgeId: string               // 客户端生成的环境 UUID
  workerType: string             // 'claude_code' | 'claude_code_assistant'
  environmentId: string          // 环境 ID（用于重新连接）
  reuseEnvironmentId?: string    // 恢复已有环境
  apiBaseUrl: string             // API 基础 URL
  sessionIngressUrl: string      // Session Ingress URL
}
```

#### WorkSecret (工作项密钥)
```typescript
// types.ts:33-51
type WorkSecret = {
  version: number
  session_ingress_token: string  // JWT for Session Ingress
  api_base_url: string
  sources: Array<{...}>          // Git 源信息
  auth: Array<{...}>             // 认证信息
  use_code_sessions?: boolean    // 是否使用 CCR v2
}
```

#### SessionHandle (会话句柄)
```typescript
// types.ts:178-190
type SessionHandle = {
  sessionId: string
  done: Promise<SessionDoneStatus>
  kill(): void
  forceKill(): void
  activities: SessionActivity[]
  currentActivity: SessionActivity | null
  accessToken: string
  lastStderr: string[]
  writeStdin(data: string): void
  updateAccessToken(token: string): void
}
```

### 3.3 关键流程

#### 3.3.1 REPL 桥接初始化流程 (initReplBridge)

```typescript
// initReplBridge.ts:110-545
async function initReplBridge(options?: InitBridgeOptions): Promise<ReplBridgeHandle | null> {
  // 1. 运行时开关检查
  if (!(await isBridgeEnabledBlocking())) return null
  
  // 2. OAuth 认证检查
  if (!getBridgeAccessToken()) return null
  
  // 3. 组织策略检查
  if (!isPolicyAllowed('allow_remote_control')) return null
  
  // 4. Token 刷新检查
  await checkAndRefreshOAuthTokenIfNeeded()
  
  // 5. 会话标题派生（显式名称 > /rename > 自动生成）
  const title = deriveTitle(...)
  
  // 6. v1/v2 分支选择
  if (isEnvLessBridgeEnabled() && !perpetual) {
    return initEnvLessBridgeCore({...})  // v2 路径
  }
  
  // 7. v1 路径：收集 Git 上下文
  const branch = await getBranch()
  const gitRepoUrl = await getRemoteUrl()
  
  // 8. 委托给 initBridgeCore
  return initBridgeCore({...})
}
```

#### 3.3.2 工作轮询循环 (startWorkPollLoop)

```typescript
// replBridge.ts:1851-2100
async function startWorkPollLoop({
  api, getCredentials, signal, onWorkReceived, ...
}): Promise<void> {
  while (!signal.aborted) {
    // 1. 轮询工作项
    const work = await api.pollForWork(envId, envSecret, signal)
    
    if (!work) {
      // 2. 无工作：根据容量状态决定休眠策略
      if (isAtCapacity?.()) {
        // 容量满：心跳模式或慢速轮询
        await sleep(atCapMs, capacitySignal())
      } else {
        // 容量未满：快速轮询
        await sleep(pollIntervalMs, signal)
      }
      continue
    }
    
    // 3. 收到工作：解码 work secret
    const secret = decodeWorkSecret(work.secret)
    
    // 4. 确认工作项
    await api.acknowledgeWork(envId, work.id, secret.session_ingress_token)
    
    // 5. 建立传输连接
    onWorkReceived(work.data.id, secret.session_ingress_token, work.id, 
                   secret.use_code_sessions)
  }
}
```

#### 3.3.3 Token 刷新机制

```typescript
// jwtUtils.ts:72-256
function createTokenRefreshScheduler({
  getAccessToken, onRefresh, refreshBufferMs = 5min
}) {
  function schedule(sessionId: string, token: string): void {
    const expiry = decodeJwtExpiry(token)
    const delayMs = expiry * 1000 - Date.now() - refreshBufferMs
    
    if (delayMs <= 0) {
      // Token 即将过期，立即刷新
      void doRefresh(sessionId, gen)
    } else {
      // 设置定时器在到期前刷新
      const timer = setTimeout(doRefresh, delayMs, sessionId, gen)
      timers.set(sessionId, timer)
    }
  }
  
  async function doRefresh(sessionId: string, gen: number): Promise<void> {
    const oauthToken = await getAccessToken()
    onRefresh(sessionId, oauthToken)
    
    // 安排下一次刷新（30分钟后）
    const timer = setTimeout(doRefresh, 30min, sessionId, gen)
    timers.set(sessionId, timer)
  }
}
```

#### 3.3.4 消息去重机制 (BoundedUUIDSet)

```typescript
// bridgeMessaging.ts:429-461
class BoundedUUIDSet {
  private readonly capacity: number
  private readonly ring: (string | undefined)[]
  private readonly set = new Set<string>()
  private writeIdx = 0

  add(uuid: string): void {
    if (this.set.has(uuid)) return
    // 环形缓冲区：覆盖最旧的条目
    const evicted = this.ring[this.writeIdx]
    if (evicted !== undefined) this.set.delete(evicted)
    this.ring[this.writeIdx] = uuid
    this.set.add(uuid)
    this.writeIdx = (this.writeIdx + 1) % this.capacity
  }

  has(uuid: string): boolean {
    return this.set.has(uuid)
  }
}
```

### 3.4 协议与命令

#### 3.4.1 控制请求类型 (SDKControlRequest)

| Subtype | 方向 | 说明 |
|---------|------|------|
| `initialize` | Server → Client | 会话初始化，返回能力列表 |
| `set_model` | Server → Client | 设置当前模型 |
| `set_max_thinking_tokens` | Server → Client | 设置 thinking token 上限 |
| `set_permission_mode` | Server → Client | 切换权限模式 |
| `interrupt` | Server → Client | 中断当前 turn |
| `can_use_tool` | Client → Server | 工具使用权限请求 |

#### 3.4.2 环境 API 端点

```typescript
// bridgeApi.ts
POST   /v1/environments/bridge              // 注册环境
GET    /v1/environments/{id}/work/poll      // 轮询工作项
POST   /v1/environments/{id}/work/{id}/ack  // 确认工作项
POST   /v1/environments/{id}/work/{id}/stop // 停止工作项
POST   /v1/environments/{id}/work/{id}/heartbeat // 心跳
POST   /v1/environments/{id}/bridge/reconnect // 重新连接会话
DELETE /v1/environments/bridge/{id}         // 注销环境
```

#### 3.4.3 Code Sessions API 端点 (v2)

```typescript
// codeSessionApi.ts
POST /v1/code/sessions                    // 创建会话
POST /v1/code/sessions/{id}/bridge        // 获取 worker JWT
POST /v1/code/sessions/{id}/worker/register // 注册 worker
POST /v1/sessions/{id}/archive            // 归档会话
```

## 4. 关键代码路径与文件引用

### 4.1 初始化路径

```
REPL 模式:
REPL.tsx ──► useReplBridge.tsx:387 ──► initReplBridge.ts:110 
    ├──► v2: remoteBridgeCore.ts:140 (initEnvLessBridgeCore)
    └──► v1: replBridge.ts:260 (initBridgeCore)

独立模式:
commands/bridge/bridge.tsx ──► bridgeMain.ts:1980 (bridgeMain)
    └──► bridgeMain.ts:141 (runBridgeLoop)
```

### 4.2 消息写入路径

```
REPL 消息更新
  └── useReplBridge.tsx:685-713 (useEffect)
      └── ReplBridgeHandle.writeMessages()
          ├── v1: replBridge.ts:1694-1756
          └── v2: remoteBridgeCore.ts:767-812
              └── ReplBridgeTransport.writeBatch()
                  ├── v1: replBridgeTransport.ts:78-103 (HybridTransport)
                  └── v2: replBridgeTransport.ts:270-370 (CCRClient)
```

### 4.3 消息接收路径

```
SSE/WebSocket 数据
  └── ReplBridgeTransport.setOnData()
      ├── v1: HybridTransport (WebSocket)
      └── v2: SSETransport
          └── bridgeMessaging.ts:132-208 (handleIngressMessage)
              ├── control_response ──► handlePermissionResponse
              ├── control_request ──► handleServerControlRequest
              └── user message ──► onInboundMessage
                  └── useReplBridge.tsx:180-221 (handleInboundMessage)
```

### 4.4 权限桥接路径

```
工具权限请求
  └── interactiveHandler.ts
      └── BridgePermissionCallbacks.sendRequest()
          └── useReplBridge.tsx:540-559
              └── ReplBridgeHandle.sendControlRequest()
                  
远程权限响应
  └── handleIngressMessage()
      └── control_response
          └── useReplBridge.tsx:372-386 (handlePermissionResponse)
              └── pendingPermissionHandlers
```

## 5. 依赖与外部交互

### 5.1 内部依赖图

```
src/bridge/
├── types.ts (基础类型定义)
├── bridgeConfig.ts ──► ../utils/auth.js, ../constants/oauth.js
├── bridgeEnabled.ts ──► ../services/analytics/growthbook.js
├── bridgeApi.ts ──► axios, ./types.js, ./debugUtils.js
├── bridgeMain.ts ──► ./bridgeApi.js, ./sessionRunner.js, ./bridgeUI.js
├── replBridge.ts ──► ./bridgeApi.js, ./bridgeMessaging.js, ./replBridgeTransport.js
├── remoteBridgeCore.ts ──► ./codeSessionApi.js, ./replBridgeTransport.js, ./jwtUtils.js
├── sessionRunner.ts ──► child_process, ./types.js
├── replBridgeTransport.ts ──► ../cli/transports/*
├── bridgeMessaging.ts ──► ../entrypoints/sdk/*, ../types/message.js
├── jwtUtils.ts ──► ../services/analytics/index.js
├── bridgeUI.ts ──► ../constants/figures.js, ./bridgeStatusUtil.js
├── createSession.ts ──► ../utils/auth.js, ../services/oauth/client.js
├── codeSessionApi.ts ──► axios
└── ...
```

### 5.2 外部服务依赖

| 服务 | 用途 | 关键端点 |
|------|------|---------|
| CCR Backend | 环境管理、工作调度 | `/v1/environments/*` |
| Session Ingress | 消息收发 WebSocket | `/v1/session_ingress/ws/*` |
| Code Sessions API | v2 会话管理 | `/v1/code/sessions/*` |
| GrowthBook | 功能开关、配置 | `tengu_ccr_bridge`, `tengu_bridge_repl_v2` |
| OAuth Service | 认证 Token | `/api/oauth/*` |

### 5.3 被调用方

| 调用方 | 用途 |
|--------|------|
| `src/hooks/useReplBridge.tsx` | REPL 桥接生命周期管理 |
| `src/commands/bridge/bridge.tsx` | `/remote-control` 命令实现 |
| `src/cli/print.ts` | SDK 模式桥接支持 |
| `src/hooks/useRemoteSession.ts` | 远程会话状态管理 |
| `src/tools/SendMessageTool/SendMessageTool.ts` | 通过桥接发送消息 |
| `src/components/BridgeDialog.tsx` | 桥接状态 UI 显示 |

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 认证与授权风险

1. **Token 过期窗口**: JWT 有 5 分钟刷新缓冲期，但在网络分区期间可能错过刷新窗口
   - 缓解: `recoverFromAuthFailure` 在 401 时触发重新连接
   - 代码: `remoteBridgeCore.ts:529-590`

2. **OAuth Token 死循环**: 过期且不可刷新的 Token 可能导致无限 401
   - 缓解: 跨进程退避机制 (`bridgeOauthDeadExpiresAt` + `bridgeOauthDeadFailCount`)
   - 代码: `initReplBridge.ts:177-240`

#### 6.1.2 连接稳定性风险

1. **WebSocket 静默断开**: 某些代理/防火墙会静默断开长连接
   - 缓解: 心跳机制 (`non_exclusive_heartbeat_interval_ms`) + keepalive 帧
   - 代码: `replBridge.ts:1534-1548`

2. **SSE 序列号回退**: 传输层切换时如果序列号丢失，会导致消息重放
   - 缓解: `lastTransportSequenceNum` 跨传输层持久化
   - 代码: `replBridge.ts:556-562`

#### 6.1.3 数据一致性风险

1. **消息重复**: 网络重试可能导致同一消息多次发送
   - 缓解: `BoundedUUIDSet` 去重 + `recentPostedUUIDs` 追踪
   - 代码: `bridgeMessaging.ts:429-461`

2. **初始刷新竞态**: 历史消息刷新期间的新消息可能乱序
   - 缓解: `FlushGate` 队列机制
   - 代码: `flushGate.ts:16-71`

### 6.2 边界条件

| 场景 | 行为 | 代码位置 |
|------|------|---------|
| 连续 3 次初始化失败 | 熔断，停止重试 | `useReplBridge.tsx:40,113-127` |
| 环境丢失 (404) | 触发 `reconnectEnvironmentWithSession` | `replBridge.ts:605-836` |
| 会话超时 (24h) | 强制 kill 子进程 | `bridgeMain.ts:1180-1196` |
| 容量满载 | 进入心跳模式，等待会话结束 | `bridgeMain.ts:640-745` |
| 系统休眠唤醒 | 重置错误预算，重新计算退避 | `bridgeMain.ts:1273-1291` |
| 进程崩溃恢复 | 通过 `bridge-pointer.json` 恢复会话 | `bridgePointer.ts:22-48` |

### 6.3 改进建议

#### 6.3.1 架构层面

1. **统一 v1/v2 路径**: 当前双架构增加了维护成本，建议逐步迁移到 v2
   - 障碍: Daemon 和 print 模式仍依赖 v1 的 poll 机制
   - 路径: 为 Daemon 实现 v2 兼容层

2. **会话状态持久化**: 当前仅持久化 sessionId，可考虑持久化更多状态
   - 收益: 更快的故障恢复，更好的用户体验
   - 风险: 状态版本兼容性

#### 6.3.2 可靠性改进

1. **指数退避优化**: 当前退避逻辑分散在多个文件，可统一为可配置的策略
   ```typescript
   // 建议: 统一退避配置
   interface BackoffPolicy {
     initialDelayMs: number
     maxDelayMs: number
     giveUpMs: number
     jitterFactor: number
   }
   ```

2. **健康检查增强**: 增加更多细粒度的健康指标
   - 消息吞吐量监控
   - 端到端延迟测量
   - 重连频率告警

#### 6.3.3 可观测性改进

1. **结构化日志**: 当前日志分散，建议统一日志格式
   ```typescript
   // 当前
   logForDebugging(`[bridge:repl] Session ${sessionId} started`)
   
   // 建议
   bridgeLogger.info('session.started', { sessionId, environmentId, durationMs })
   ```

2. **Metrics 暴露**: 增加 Prometheus 风格的指标
   - `bridge_sessions_total`
   - `bridge_messages_sent_total`
   - `bridge_reconnects_total`
   - `bridge_latency_seconds`

#### 6.3.4 安全改进

1. **Token 作用域最小化**: 当前 OAuth Token 权限较宽，可考虑细粒度 scope
2. **审计日志**: 记录所有远程控制操作，便于安全审计
3. **设备指纹**: 增强可信设备验证机制

### 6.4 测试建议

1. **混沌测试**: 使用 `bridgeDebug.ts` 的故障注入能力进行自动化混沌测试
2. **网络分区模拟**: 测试各种网络故障场景下的恢复能力
3. **负载测试**: 验证多会话模式下的性能表现
4. **跨版本兼容性**: 测试新旧客户端与服务端的互操作性

---

## 附录: 文件清单

| 文件 | 行数 | 职责 |
|------|------|------|
| `types.ts` | 262 | 类型定义 |
| `bridgeMain.ts` | 1980 | 独立桥接服务器 |
| `replBridge.ts` | 1840 | REPL 桥接核心 |
| `remoteBridgeCore.ts` | 1009 | v2 无环境桥接 |
| `bridgeApi.ts` | 539 | Environments API |
| `bridgeMessaging.ts` | 461 | 消息处理 |
| `bridgeUI.ts` | 530 | 终端 UI |
| `initReplBridge.ts` | 569 | REPL 初始化包装 |
| `sessionRunner.ts` | 550 | 子进程管理 |
| `replBridgeTransport.ts` | 370 | 传输层抽象 |
| `createSession.ts` | 384 | 会话创建 |
| `jwtUtils.ts` | 256 | Token 刷新 |
| `bridgePointer.ts` | 210 | 崩溃恢复指针 |
| `trustedDevice.ts` | 210 | 可信设备 |
| `bridgeEnabled.ts` | 202 | 功能开关 |
| `envLessBridgeConfig.ts` | 165 | v2 配置 |
| `bridgeStatusUtil.ts` | 163 | 状态工具 |
| `codeSessionApi.ts` | 168 | Code Sessions API |
| `debugUtils.ts` | 141 | 调试工具 |
| `bridgeDebug.ts` | 135 | 故障注入 |
| `pollConfig.ts` | 110 | 轮询配置 |
| `pollConfigDefaults.ts` | 82 | 默认配置 |
| `inboundMessages.ts` | 80 | 入站消息处理 |
| `inboundAttachments.ts` | 175 | 附件处理 |
| `flushGate.ts` | 71 | 刷新门控 |
| `capacityWake.ts` | 56 | 容量唤醒 |
| `sessionIdCompat.ts` | 57 | ID 兼容层 |
| `workSecret.ts` | 127 | Work Secret 解码 |
| `bridgeConfig.ts` | 48 | 配置获取 |
| `bridgePermissionCallbacks.ts` | 28 | 权限回调类型 |
| `replBridgeHandle.ts` | 36 | 全局句柄 |
