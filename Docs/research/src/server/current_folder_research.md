# src/server 目录研究文档

## 目录

- [场景与职责](#场景与职责)
- [功能点目的](#功能点目的)
- [具体技术实现](#具体技术实现)
- [关键代码路径与文件引用](#关键代码路径与文件引用)
- [依赖与外部交互](#依赖与外部交互)
- [风险、边界与改进建议](#风险边界与改进建议)

---

## 场景与职责

`src/server` 目录是 Claude Code CLI 的**直接连接（Direct Connect）模式**的核心实现模块。该模式允许 CLI 客户端通过 WebSocket 连接到远程运行的 Claude Code Server，实现以下场景：

1. **`claude connect <url>` 命令**：用户可以通过 URL 连接到远程服务器，获得完整的交互式 TUI 体验
2. **无头模式（Headless Mode）**：支持通过 `--print` 参数以非交互方式执行单次查询并获取结果
3. **远程会话管理**：提供与远程服务器的会话生命周期管理，包括创建、连接、消息收发和断开

### 架构定位

```
┌─────────────────┐     HTTP POST      ┌──────────────────┐
│   CLI Client    │ ─────────────────> │  Claude Server   │
│  (src/server)   │   /sessions        │  (Remote Host)   │
└─────────────────┘                    └──────────────────┘
         │                                      │
         │ WebSocket (ws_url)                   │
         │<────────────────────────────────────>│
         │  双向实时消息流                       │
```

---

## 功能点目的

### 1. 会话创建 (`createDirectConnectSession.ts`)

**目的**：与远程服务器建立初始连接并获取会话配置

**核心功能**：
- 向服务器发送 HTTP POST 请求创建新会话
- 支持可选的 Bearer Token 认证
- 支持 `dangerouslySkipPermissions` 参数跳过权限检查（用于自动化场景）
- 返回包含 `session_id`、`ws_url` 和 `work_dir` 的配置对象

### 2. 会话管理 (`directConnectManager.ts`)

**目的**：维护与远程服务器的 WebSocket 连接，处理双向消息流

**核心功能**：
- **连接管理**：建立/断开 WebSocket 连接，支持认证头
- **消息路由**：接收服务器消息并分类处理（SDK 消息、权限请求、控制响应）
- **权限处理**：拦截 `can_use_tool` 控制请求，转发给本地权限系统
- **消息发送**：将用户输入封装为 SDK 格式发送至服务器
- **中断信号**：支持发送中断请求取消当前操作

### 3. 类型定义 (`types.ts`)

**目的**：定义 Direct Connect 模式的核心数据结构和类型契约

**核心类型**：
- `ServerConfig`：服务器配置（端口、主机、认证、超时等）
- `SessionState`：会话状态机（starting/running/detached/stopping/stopped）
- `SessionInfo`：运行时会话信息
- `SessionIndexEntry`：持久化会话索引条目（支持跨服务器重启恢复）

---

## 具体技术实现

### 关键流程

#### 1. 会话创建流程

```typescript
// createDirectConnectSession.ts
async function createDirectConnectSession({
  serverUrl,
  authToken,
  cwd,
  dangerouslySkipPermissions
}) {
  // 1. 构建请求头（可选 Bearer Token）
  const headers = { 'authorization': `Bearer ${authToken}` }
  
  // 2. POST /sessions 创建会话
  const resp = await fetch(`${serverUrl}/sessions`, {
    method: 'POST',
    headers,
    body: JSON.stringify({ cwd, dangerously_skip_permissions })
  })
  
  // 3. 使用 Zod Schema 验证响应
  const result = connectResponseSchema().safeParse(await resp.json())
  
  // 4. 返回 DirectConnectConfig
  return {
    config: { serverUrl, sessionId, wsUrl, authToken },
    workDir: data.work_dir
  }
}
```

#### 2. WebSocket 连接生命周期

```typescript
// directConnectManager.ts - DirectConnectSessionManager 类
class DirectConnectSessionManager {
  connect() {
    // 1. 创建 WebSocket 连接（支持认证头）
    this.ws = new WebSocket(this.config.wsUrl, { headers })
    
    // 2. 绑定事件处理器
    this.ws.addEventListener('open', onConnected)
    this.ws.addEventListener('message', onMessage)  // 核心消息路由
    this.ws.addEventListener('close', onDisconnected)
    this.ws.addEventListener('error', onError)
  }
  
  private onMessage(event) {
    // 消息格式：每行一个 JSON 对象（NDJSON）
    const lines = event.data.split('\n').filter(l => l.trim())
    
    for (const line of lines) {
      const parsed = jsonParse(line)
      
      // 消息分类处理
      switch (parsed.type) {
        case 'control_request':
          // 权限请求 → 转发给本地权限系统
          if (parsed.request.subtype === 'can_use_tool') {
            this.callbacks.onPermissionRequest(parsed.request, parsed.request_id)
          }
          break
          
        case 'control_response':
        case 'keep_alive':
        case 'streamlined_text':
          // 内部控制消息，不转发给 UI
          break
          
        default:
          // SDK 消息（assistant、user、system 等）→ 转发给 REPL 渲染
          this.callbacks.onMessage(parsed)
      }
    }
  }
}
```

#### 3. 权限请求处理流程

```
Remote Server                    CLI Client
     │                              │
     │◄──── tool execution ────────│
     │                              │
     │──── control_request ────────>│ (can_use_tool)
     │                              │
     │                              ├──► createSyntheticAssistantMessage()
     │                              │    (创建虚拟 AssistantMessage)
     │                              │
     │                              ├──► 显示权限对话框
     │                              │
     │◄──── control_response ──────│ (allow/deny)
     │                              │
     │──── continue execution ────►│
```

#### 4. 消息发送格式

```typescript
// 用户消息格式（SDKUserMessage）
{
  type: 'user',
  message: {
    role: 'user',
    content: string | Array<content_block>
  },
  parent_tool_use_id: null,
  session_id: ''
}

// 权限响应格式（SDKControlResponse）
{
  type: 'control_response',
  response: {
    subtype: 'success',
    request_id: string,
    response: {
      behavior: 'allow' | 'deny',
      updatedInput?: Record<string, unknown>,  // allow 时携带
      message?: string                          // deny 时携带
    }
  }
}
```

### 数据结构

#### 连接配置

```typescript
// DirectConnectConfig
{
  serverUrl: string    // 服务器基础 URL
  sessionId: string    // 服务器分配的会话 ID
  wsUrl: string        // WebSocket 连接 URL
  authToken?: string   // 可选认证令牌
}
```

#### 回调接口

```typescript
// DirectConnectCallbacks
{
  onMessage: (SDKMessage) => void                    // 接收 SDK 消息
  onPermissionRequest: (SDKControlPermissionRequest, requestId) => void
  onConnected?: () => void
  onDisconnected?: () => void
  onError?: (Error) => void
}
```

#### 会话索引（持久化）

```typescript
// SessionIndexEntry - 存储在 ~/.claude/server-sessions.json
{
  sessionId: string           // 服务器分配的会话 ID
  transcriptSessionId: string // Claude 会话 ID（用于 --resume）
  cwd: string                 // 工作目录
  permissionMode?: string     // 权限模式
  createdAt: number
  lastActiveAt: number
}
```

### 协议说明

#### 通信协议

- **传输层**：WebSocket（基于 Bun 的 WebSocket 实现）
- **消息格式**：NDJSON（Newline Delimited JSON），每行一个完整 JSON 对象
- **认证方式**：HTTP Bearer Token（创建会话）+ WebSocket 头（连接）

#### 消息类型

| 类型 | 方向 | 说明 |
|------|------|------|
| `user` | Client → Server | 用户输入消息 |
| `assistant` | Server → Client | AI 助手回复 |
| `system` | Server → Client | 系统消息（init/status/compact_boundary） |
| `control_request` | Server → Client | 控制请求（权限、中断等） |
| `control_response` | Client → Server | 控制响应 |
| `stream_event` | Server → Client | 流式事件（text_delta 等） |
| `tool_progress` | Server → Client | 工具执行进度 |
| `result` | Server → Client | 会话结束结果 |
| `keep_alive` | 双向 | 心跳保活 |

---

## 关键代码路径与文件引用

### 核心文件

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `src/server/types.ts` | 类型定义 | `ServerConfig`, `SessionInfo`, `SessionIndexEntry`, `connectResponseSchema` |
| `src/server/createDirectConnectSession.ts` | 会话创建 | `createDirectConnectSession()`, `DirectConnectError` |
| `src/server/directConnectManager.ts` | 连接管理 | `DirectConnectSessionManager`, `DirectConnectConfig`, `DirectConnectCallbacks` |

### 调用方文件

| 文件 | 调用关系 | 说明 |
|------|----------|------|
| `src/main.tsx` | 导入 `createDirectConnectSession`, `DirectConnectError` | CLI 入口，处理 `claude connect` 和 `claude cc` 命令 |
| `src/hooks/useDirectConnect.ts` | 导入 `DirectConnectSessionManager`, `DirectConnectConfig` | React Hook，封装 Direct Connect 生命周期 |
| `src/screens/REPL.tsx` | 导入 `useDirectConnect`, `DirectConnectConfig` | 主界面，集成 Direct Connect 模式到 REPL |

### 依赖文件

| 文件 | 依赖关系 | 说明 |
|------|----------|------|
| `src/entrypoints/sdk/controlTypes.js` | 被 `directConnectManager.ts` 导入 | SDK 控制协议类型（`SDKControlPermissionRequest`, `StdoutMessage`） |
| `src/entrypoints/sdk/controlSchemas.ts` | 被 `types.ts` 导入 | Zod Schema 定义（`connectResponseSchema`） |
| `src/utils/lazySchema.ts` | 被 `types.ts` 导入 | 延迟 Schema 构造工具 |
| `src/utils/teleport/api.ts` | 被 `directConnectManager.ts` 导入 | `RemoteMessageContent` 类型 |
| `src/remote/sdkMessageAdapter.ts` | 被 `useDirectConnect.ts` 导入 | SDK 消息转换器（`convertSDKMessage`, `isSessionEndMessage`） |
| `src/remote/remotePermissionBridge.ts` | 被 `useDirectConnect.ts` 导入 | 权限桥接（`createSyntheticAssistantMessage`, `createToolStub`） |
| `src/remote/RemoteSessionManager.ts` | 被 `directConnectManager.ts` 导入 | `RemotePermissionResponse` 类型 |
| `src/utils/slowOperations.ts` | 被多个文件导入 | JSON 序列化/反序列化 |
| `src/utils/debug.ts` | 被多个文件导入 | 调试日志 |
| `src/utils/errors.ts` | 被 `createDirectConnectSession.ts` 导入 | 错误处理 |

### 代码引用路径图

```
src/main.tsx
├── createDirectConnectSession()  ──► src/server/createDirectConnectSession.ts
│                                      ├── connectResponseSchema ──► src/server/types.ts
│                                      │                                └── lazySchema ──► src/utils/lazySchema.ts
│                                      ├── errorMessage ──► src/utils/errors.ts
│                                      └── jsonStringify ──► src/utils/slowOperations.ts
│
└── launchRepl() with directConnectConfig ──► src/screens/REPL.tsx
                                              └── useDirectConnect() ──► src/hooks/useDirectConnect.ts
                                                    ├── DirectConnectSessionManager ──► src/server/directConnectManager.ts
                                                    │                                      ├── SDKControlPermissionRequest ──► src/entrypoints/sdk/controlTypes.js
                                                    │                                      ├── RemotePermissionResponse ──► src/remote/RemoteSessionManager.ts
                                                    │                                      └── RemoteMessageContent ──► src/utils/teleport/api.ts
                                                    ├── convertSDKMessage ──► src/remote/sdkMessageAdapter.ts
                                                    └── createSyntheticAssistantMessage ──► src/remote/remotePermissionBridge.ts
```

---

## 依赖与外部交互

### 外部依赖

| 依赖 | 用途 | 版本 |
|------|------|------|
| `zod/v4` | Schema 验证和类型推断 | v4 |
| `bun:bundle` | 特性开关（`feature()`） | 内置 |
| WebSocket (Bun) | 实时双向通信 | 内置 |

### 内部模块依赖

```
src/server/
├── types.ts
│   └── zod/v4
│   └── ../utils/lazySchema.ts
│
├── createDirectConnectSession.ts
│   └── ../utils/errors.ts
│   └── ../utils/slowOperations.ts
│   └── ./types.ts
│   └── ./directConnectManager.ts (仅类型)
│
└── directConnectManager.ts
    └── ../entrypoints/sdk/controlTypes.js (SDKControlPermissionRequest, StdoutMessage)
    └── ../remote/RemoteSessionManager.js (RemotePermissionResponse)
    └── ../utils/debug.ts
    └── ../utils/slowOperations.ts
    └── ../utils/teleport/api.ts (RemoteMessageContent)
```

### 运行时交互

| 交互方 | 协议 | 端点 | 说明 |
|--------|------|------|------|
| Claude Code Server | HTTP POST | `/sessions` | 创建新会话 |
| Claude Code Server | WebSocket | `/ws` (由服务器返回) | 实时消息流 |
| REPL 组件 | React Props | - | 消息渲染和状态更新 |
| 权限系统 | Callback | - | 工具使用权限确认 |

---

## 风险、边界与改进建议

### 已知风险

#### 1. **WebSocket 兼容性问题**

**风险**：代码使用了 Bun 特有的 WebSocket `headers` 选项，但在 TypeScript 类型定义中被强制转换为 `string[]` 以绕过 DOM 类型检查。

```typescript
// directConnectManager.ts:56-58
this.ws = new WebSocket(this.config.wsUrl, {
  headers,
} as unknown as string[])
```

**影响**：如果未来需要支持非 Bun 运行时（如 Node.js），此代码需要修改。

#### 2. **消息解析失败静默处理**

**风险**：JSON 解析失败时直接 `continue`，可能导致消息丢失。

```typescript
// directConnectManager.ts:70-74
try {
  raw = jsonParse(line)
} catch {
  continue  // 静默跳过
}
```

**影响**：网络不稳定时可能丢失关键消息，且没有日志记录。

#### 3. **未支持的控制请求子类型**

**风险**：目前仅支持 `can_use_tool` 子类型，其他子类型返回错误响应。

```typescript
// directConnectManager.ts:88-98
if (parsed.request.subtype === 'can_use_tool') {
  // 处理权限请求
} else {
  // 其他子类型返回错误
  this.sendErrorResponse(...)
}
```

**影响**：服务器如果发送其他控制请求（如 `set_permission_mode`），客户端会返回错误。

#### 4. **重复 Init 消息处理**

**风险**：服务器每轮对话都会发送 `system/init` 消息，客户端需要跳过重复消息。

```typescript
// useDirectConnect.ts:73-78
if (sdkMessage.type === 'system' && sdkMessage.subtype === 'init') {
  if (hasReceivedInitRef.current) {
    return  // 跳过重复 init
  }
  hasReceivedInitRef.current = true
}
```

**影响**：如果逻辑有误，可能导致消息丢失或重复渲染。

### 边界情况

| 场景 | 处理方式 | 代码位置 |
|------|----------|----------|
| WebSocket 未连接时发送消息 | 返回 `false` | `directConnectManager.ts:126-128` |
| 连接断开 | 调用 `onDisconnected` 回调，执行 `gracefulShutdown(1)` | `useDirectConnect.ts:165-177` |
| 从未连接成功就断开 | 输出 "Failed to connect" 错误 | `useDirectConnect.ts:167-171` |
| 权限请求超时 | 由服务器处理，客户端无超时逻辑 | - |
| 服务器返回未知消息类型 | 静默忽略，记录调试日志 | `sdkMessageAdapter.ts:268-276` |

### 改进建议

#### 1. **增强错误处理和日志**

```typescript
// 建议：在消息解析失败时记录警告
} catch (err) {
  logForDebugging(`[DirectConnect] Failed to parse message: ${errorMessage(err)}`)
  continue
}
```

#### 2. **支持更多控制请求子类型**

当前仅支持 `can_use_tool`，建议根据需求逐步支持：
- `set_permission_mode`：动态切换权限模式
- `interrupt`：中断当前操作（已实现发送，但未处理接收）
- `mcp_status`：MCP 服务器状态查询

#### 3. **添加连接状态心跳检测**

目前依赖服务器的 `keep_alive` 消息，建议添加客户端主动心跳：

```typescript
// 建议：添加心跳机制
private startHeartbeat() {
  this.heartbeatInterval = setInterval(() => {
    if (this.ws?.readyState === WebSocket.OPEN) {
      this.ws.send(JSON.stringify({ type: 'keep_alive' }))
    }
  }, 30000)
}
```

#### 4. **重连机制**

当前连接断开后直接退出，建议添加自动重连：

```typescript
// 建议：在 onDisconnected 中添加重连逻辑
onDisconnected: () => {
  if (shouldReconnect && reconnectAttempts < maxAttempts) {
    setTimeout(() => this.connect(), backoffDelay)
  } else {
    gracefulShutdown(1)
  }
}
```

#### 5. **类型安全增强**

`controlTypes.js` 是生成的文件，建议：
- 将类型定义纳入版本控制，避免运行时找不到类型
- 或者添加运行时类型检查（使用 Zod Schema）

#### 6. **消息队列**

当前如果 WebSocket 未连接，消息直接丢弃。建议添加消息队列：

```typescript
private messageQueue: RemoteMessageContent[] = []

sendMessage(content: RemoteMessageContent): boolean {
  if (!this.isConnected()) {
    this.messageQueue.push(content)  // 缓存消息
    return false
  }
  // 发送消息并清空队列
  this.flushQueue()
  return true
}
```

### 测试建议

| 测试场景 | 验证点 |
|----------|--------|
| 正常连接流程 | 会话创建、WebSocket 连接、消息收发 |
| 认证失败 | 错误提示、优雅退出 |
| 网络中断 | 断开检测、清理资源 |
| 权限请求 | 允许/拒绝/取消操作 |
| 大消息传输 | NDJSON 分帧处理 |
| 服务器异常消息 | 未知类型处理、不崩溃 |
| 快速重连 | 状态重置、无重复消息 |

---

## 总结

`src/server` 目录实现了 Claude Code CLI 的 Direct Connect 模式，提供了：

1. **会话管理**：通过 HTTP 创建会话，WebSocket 维持长连接
2. **消息协议**：基于 NDJSON 的双向实时通信
3. **权限桥接**：将远程权限请求映射到本地权限系统
4. **React 集成**：通过 `useDirectConnect` Hook 无缝集成到 REPL

该模块设计简洁，职责清晰，但在错误处理、重连机制和类型安全方面还有改进空间。
