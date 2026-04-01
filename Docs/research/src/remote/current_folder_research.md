# src/remote 目录研究报告

> 研究范围：`src/remote` 及其直接调用方、被调用方、配置与实现上下文。  
> 执行时间：2026-04-01  
> 代码版本：以当前工作目录 HEAD 为准。

---

## 1. 场景与职责

`src/remote` 是 Claude Code CLI 的**远程会话基础设施层**，负责将本地 TUI REPL 与云端 CCR（Claude Code Remote）容器、直接连接服务器（`claude connect`）以及 SSH 远程进程桥接起来。其核心职责包括：

1. **WebSocket 生命周期管理**：建立、维持、自动重连到 Anthropic Sessions API 的订阅端点。
2. **双通道通信**：通过 WebSocket 接收 CCR 下发的消息/控制指令，通过 HTTP POST 将用户输入发送到远程会话。
3. **消息协议适配**：将 SDK 格式的消息（`SDKMessage`）转换为 REPL 内部渲染用的 `Message`/`StreamEvent` 类型。
4. **权限桥接**：把远程容器发起的工具使用权限请求（`can_use_tool`）映射为本地已有的 `ToolUseConfirm` 队列机制，使用户在本地 TUI 中即可审批远程操作。
5. **三种远程模式的统一抽象**：
   - `--remote`（CCR 云端会话，完整交互）
   - `claude assistant`（CCR 云端会话，viewerOnly 纯观看模式）
   - `claude connect`（Direct Connect，WebSocket 直连本地/私有服务器）
   - `claude ssh`（SSH 子进程模式，stdin/stdout 传输）

---

## 2. 功能点目的

| 功能点 | 目的 |
|--------|------|
| `RemoteSessionManager` | 对 CCR 会话的高级封装：协调 WS 订阅、HTTP 发送、权限请求/响应、中断信号。 |
| `SessionsWebSocket` | 底层 WS 客户端，处理连接、认证、心跳 ping、断线重连、错误码分级策略。 |
| `sdkMessageAdapter` | 类型转换器，屏蔽 SDK 消息格式与 REPL 内部消息格式的差异；决定哪些消息需要渲染、哪些忽略。 |
| `remotePermissionBridge` | 解决“远程容器执行工具，但权限确认要在本地 TUI 弹出”的桥接问题：构造合成 `AssistantMessage` 和最小 `Tool` stub。 |
| `createRemoteSessionConfig` | 工厂函数，统一生成远程会话配置，区分普通 remote 与 viewerOnly（assistant）模式。 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 CCR 会话启动流程（`--remote` / `claude assistant`）

```
main.tsx
├── 用户执行 claude --remote <prompt>
│   └── 调用 Sessions API 创建/获取 session
│   └── prepareApiRequest() 获取 accessToken + orgUUID
│   └── createRemoteSessionConfig(sessionId, getAccessToken, orgUUID, hasInitialPrompt, viewerOnly)
│   └── launchRepl(root, ..., remoteSessionConfig)
│
REPL.tsx
├── useRemoteSession({ config: remoteSessionConfig, ... })
│   └── new RemoteSessionManager(config, callbacks)
│   └── manager.connect()
│       └── new SessionsWebSocket(sessionId, orgUuid, getAccessToken, wsCallbacks)
│       └── websocket.connect()
│           └── Bun: new globalThis.WebSocket(url, { headers, proxy, tls })
│           └── Node: new WS(url, { headers, agent, ...tls })
│
└── 用户输入提交
    └── activeRemote.sendMessage(content, { uuid })
        └── RemoteSessionManager.sendMessage()
            └── sendEventToRemoteSession(sessionId, content, { uuid })
                └── axios.post(/v1/sessions/{id}/events, { events: [userEvent] })
```

#### 3.1.2 消息下行流程（WebSocket → REPL 渲染）

```
SessionsWebSocket (on message)
├── jsonParse(data)
├── isSessionsMessage() 校验（只检查有 string type 字段）
├── callbacks.onMessage(message)
│   └── RemoteSessionManager.handleMessage()
│       ├── control_request → handleControlRequest()
│       ├── control_cancel_request → 清理 pendingPermissionRequests
│       ├── control_response → debug log，忽略
│       └── SDKMessage → callbacks.onMessage(message)
│
useRemoteSession.onMessage(sdkMessage)
├── Echo 过滤（BoundedUUIDSet 去重用户消息）
├── 系统消息特殊处理（init / task_started / task_notification / status / compact_boundary）
├── convertSDKMessage(sdkMessage, opts)
│   └── 返回 { type: 'message' | 'stream_event' | 'ignored' }
└── setMessages(prev => [...prev, converted.message])
```

#### 3.1.3 权限请求/响应流程

```
CCR 容器需要执行工具
└── WS 发送 control_request (subtype: can_use_tool)
    └── RemoteSessionManager.handleControlRequest()
        └── pendingPermissionRequests.set(request_id, inner)
        └── callbacks.onPermissionRequest(inner, request_id)
            └── useRemoteSession.onPermissionRequest()
                ├── findToolByName(tools, request.tool_name) ?? createToolStub(toolName)
                ├── createSyntheticAssistantMessage(request, requestId)
                └── 构造 ToolUseConfirm 并入队 setToolUseConfirmQueue

用户本地审批
└── onAllow(updatedInput)
    └── manager.respondToPermissionRequest(requestId, { behavior: 'allow', updatedInput })
        └── SessionsWebSocket.sendControlResponse(response)
            └── ws.send(jsonStringify(response))
```

### 3.2 数据结构

#### 3.2.1 RemoteSessionConfig

```typescript
export type RemoteSessionConfig = {
  sessionId: string
  getAccessToken: () => string
  orgUuid: string
  hasInitialPrompt?: boolean   // true 表示 CCR 正在处理初始 prompt，REPL 初始显示 loading
  viewerOnly?: boolean         // true 表示纯观看模式（claude assistant）
}
```

`viewerOnly` 的语义约束（在 `useRemoteSession` 中体现）：
- `Ctrl+C/Escape` **不发送** interrupt 到远程 agent。
- 60 秒响应超时检测被禁用（避免远程容器 idle-shut 后误触发重连）。
- 会话标题**永不更新**（远程 agent 拥有标题所有权）。
- `convertSDKMessage` 启用 `convertToolResults: true` 和 `convertUserTextMessages: true`，因为 `claude assistant` 运行的是 `BriefTool`，其实际内容在 `tool_result` 中。

#### 3.2.2 WebSocket 状态机

```typescript
type WebSocketState = 'connecting' | 'connected' | 'closed'
```

`SessionsWebSocket` 内部维护：
- `reconnectAttempts`: 普通断线重连计数（上限 5）。
- `sessionNotFoundRetries`: 4001 错误码的独立重试计数（上限 3），用于应对 compaction 期间服务器短暂认为 session stale 的情况。
- `pingInterval`: 30 秒一次 `ws.ping()`。
- `reconnectTimer`: 延迟重连的定时器。

#### 3.2.3 消息类型层级

```typescript
type SessionsMessage =
  | SDKMessage
  | SDKControlRequest
  | SDKControlResponse
  | SDKControlCancelRequest
```

`SDKMessage`（来自 `src/entrypoints/sdk/coreTypes.generated.ts`）包含：
- `assistant` — 完整助手消息
- `user` — 用户消息（含 tool_result）
- `stream_event` — 流式增量事件
- `result` — 会话结束结果（成功/错误）
- `system` — 系统消息（init, status, compact_boundary, hook_response 等子类型）
- `tool_progress` — 工具执行进度
- `auth_status`, `tool_use_summary`, `rate_limit_event` — 内部信号，不渲染

### 3.3 协议与命令

#### 3.3.1 WebSocket 端点与认证

```
URL: wss://api.anthropic.com/v1/sessions/ws/{sessionId}/subscribe?organization_uuid={orgUuid}
Headers:
  Authorization: Bearer {accessToken}
  anthropic-version: 2023-06-01
```

**运行时适配**：
- **Bun**：使用 `globalThis.WebSocket`，原生支持 `headers`/`proxy`/`tls` 选项。
- **Node.js**：动态导入 `ws` 包，使用 `headers` + `agent`（代理）+ 展开 TLS 选项。

#### 3.3.2 HTTP 事件发送端点

```
POST /v1/sessions/{sessionId}/events
Headers: OAuth + anthropic-beta: ccr-byoc-2025-07-29 + x-organization-uuid
Body: { events: [{ uuid, session_id, type: 'user', parent_tool_use_id: null, message: { role: 'user', content } }] }
Timeout: 30s（允许冷启动容器）
```

#### 3.3.3 控制协议（Control Protocol）

控制消息 schema 定义在 `src/entrypoints/sdk/controlSchemas.ts`（Zod）。`src/remote` 实际使用的子集：

| 消息类型 | 字段 | 说明 |
|----------|------|------|
| `control_request` | `request_id`, `request: { subtype: 'can_use_tool', tool_name, input, tool_use_id, ... }` | 远程请求工具权限 |
| `control_request` | `request: { subtype: 'interrupt' }` | 客户端发送中断 |
| `control_response` | `response: { subtype: 'success', request_id, response: { behavior, updatedInput? \| message? } }` | 权限审批结果 |
| `control_response` | `response: { subtype: 'error', request_id, error }` | 错误响应 |
| `control_cancel_request` | `request_id` | 服务器取消待处理的权限请求 |

#### 3.3.4 断线重连策略

```typescript
const RECONNECT_DELAY_MS = 2000
const MAX_RECONNECT_ATTEMPTS = 5
const MAX_SESSION_NOT_FOUND_RETRIES = 3
const PERMANENT_CLOSE_CODES = new Set([4003]) // unauthorized
```

- **4003**：永久拒绝，立即停止重连，触发 `onClose`。
- **4001**（session not found）：可能是 compaction 期间的瞬态错误，独立重试最多 3 次，延迟逐次递增（`2000ms * retryCount`）。
- 其他关闭码：若之前状态为 `connected`，则最多重试 5 次，固定 2 秒间隔；否则直接放弃。

### 3.4 Echo 过滤与去重

`useRemoteSession` 使用 `BoundedUUIDSet(capacity=50)`（来自 `src/bridge/bridgeMessaging.ts`）记录本地通过 HTTP POST 发送的用户消息 UUID。当 WebSocket 将同一条消息回传时（服务器广播 + worker echo 可能导致多次），通过 `has(uuid)` 过滤，避免消息在 REPL 中重复显示。

**关键实现细节**：
- `add(uuid)` 在 POST 之前执行，防止 race condition。
- 使用**环形缓冲区**而非简单 `Set.delete`，因为同一 UUID 可能 echo 多次（服务器广播 + worker 回写）。

---

## 4. 关键代码路径与文件引用

### 4.1 src/remote 内部文件

| 文件 | 核心导出 | 行数 | 说明 |
|------|----------|------|------|
| `RemoteSessionManager.ts` | `RemoteSessionManager`, `RemoteSessionConfig`, `RemoteSessionCallbacks`, `RemotePermissionResponse`, `createRemoteSessionConfig` | ~343 | 远程会话管理器，协调 WS + HTTP + 权限 |
| `SessionsWebSocket.ts` | `SessionsWebSocket`, `SessionsWebSocketCallbacks` | ~404 | 底层 WS 客户端，含重连、ping、Bun/Node 双适配 |
| `sdkMessageAdapter.ts` | `convertSDKMessage`, `isSessionEndMessage`, `isSuccessResult`, `getResultText` | ~302 | SDK → REPL 消息转换器 |
| `remotePermissionBridge.ts` | `createSyntheticAssistantMessage`, `createToolStub` | ~78 | 权限桥接辅助函数 |

### 4.2 直接调用方（上游）

| 文件 | 调用内容 | 作用 |
|------|----------|------|
| `src/main.tsx:185` | `import { createRemoteSessionConfig }` | 构造 remote / assistant 配置 |
| `src/main.tsx:3329` | `createRemoteSessionConfig(..., viewerOnly=true)` | `claude assistant` 启动 |
| `src/main.tsx:3467` | `createRemoteSessionConfig(..., viewerOnly=false)` | `claude --remote` 启动 |
| `src/hooks/useRemoteSession.ts` | `RemoteSessionManager`, `convertSDKMessage`, `createSyntheticAssistantMessage`, `createToolStub` | `--remote` 的 React Hook 封装 |
| `src/hooks/useDirectConnect.ts` | `convertSDKMessage`, `createSyntheticAssistantMessage`, `createToolStub`, `RemotePermissionResponse` | `claude connect` 的 React Hook 封装 |
| `src/hooks/useSSHSession.ts` | `convertSDKMessage`, `createSyntheticAssistantMessage`, `createToolStub` | `claude ssh` 的 React Hook 封装 |
| `src/hooks/useAssistantHistory.ts` | `RemoteSessionConfig`, `convertSDKMessage` | `claude assistant` 历史懒加载 |
| `src/screens/REPL.tsx:60` | `useRemoteSession`, `useDirectConnect`, `useSSHSession` | REPL 中整合三种远程模式 |
| `src/server/directConnectManager.ts` | `RemotePermissionResponse` | Direct Connect 的类 `RemoteSessionManager` 等价物 |

### 4.3 被调用方（下游依赖）

| 文件 | 被调用内容 | 作用 |
|------|------------|------|
| `src/utils/teleport/api.ts` | `sendEventToRemoteSession`, `updateSessionTitle`, `RemoteMessageContent` | HTTP 发送用户消息、更新会话标题 |
| `src/entrypoints/agentSdkTypes.ts` | `SDKMessage` | SDK 消息类型入口 |
| `src/entrypoints/sdk/controlSchemas.ts` | `SDKControlPermissionRequest`, `SDKControlRequest`, `SDKControlResponse`, `SDKControlCancelRequest` 的 schema 定义 | 控制协议结构（Zod） |
| `src/utils/debug.ts` | `logForDebugging` | 调试日志 |
| `src/utils/log.ts` | `logError` | 错误日志 |
| `src/utils/slowOperations.ts` | `jsonParse`, `jsonStringify` | JSON 序列化/反序列化 |
| `src/utils/messages/mappers.ts` | `fromSDKCompactMetadata` | compact_boundary 元数据转换 |
| `src/utils/messages.ts` | `createUserMessage`, `handleMessageFromStream`, `extractTextContent` | REPL 消息构造与流处理 |
| `src/bridge/bridgeMessaging.ts` | `BoundedUUIDSet` | Echo 去重环形集合 |
| `src/constants/oauth.ts` | `getOauthConfig` | 获取 API Base URL |
| `src/utils/mtls.ts` | `getWebSocketTLSOptions` | mTLS 配置 |
| `src/utils/proxy.ts` | `getWebSocketProxyAgent`, `getWebSocketProxyUrl` | 代理配置 |
| `src/utils/sessionTitle.ts` | `generateSessionTitle` | 自动生成会话标题 |
| `src/Tool.ts` | `findToolByName` | 按名称查找本地 Tool 定义 |

---

## 5. 依赖与外部交互

### 5.1 网络依赖

| 依赖 | 协议 | 端点 | 用途 |
|------|------|------|------|
| Anthropic Sessions API | WebSocket | `wss://api.anthropic.com/v1/sessions/ws/{id}/subscribe` | 订阅远程会话消息流 |
| Anthropic Sessions API | HTTP POST | `/v1/sessions/{id}/events` | 发送用户输入事件 |
| Anthropic Sessions API | HTTP PATCH | `/v1/sessions/{id}` | 更新会话标题 |

### 5.2 认证依赖

- OAuth Access Token（Claude.ai 账号）
- Organization UUID
- 通过 `getOauthConfig().BASE_API_URL` 解析 API 域名

### 5.3 运行时环境差异

`SessionsWebSocket` 显式区分 Bun 与 Node.js：
- **Bun**：`globalThis.WebSocket` 支持 `headers` 原生传参，代理通过 `proxy` 选项。
- **Node.js**：动态 `import('ws')`，代理通过 `agent` 选项，TLS 通过展开 `...getWebSocketTLSOptions()`。

这意味着任何对 Bun WebSocket API 或 `ws` 包行为的变更都需要同步修改 `SessionsWebSocket.ts`。

### 5.4 与 REPL 的集成点

`useRemoteSession` 向 REPL 暴露的接口：

```typescript
type UseRemoteSessionResult = {
  isRemoteMode: boolean
  sendMessage: (content: RemoteMessageContent, opts?: { uuid?: string }) => Promise<boolean>
  cancelRequest: () => void
  disconnect: () => void
}
```

REPL 通过 `activeRemote = sshRemote.isRemoteMode ? sshRemote : directConnect.isRemoteMode ? directConnect : remoteSession` 选择当前生效的远程后端，三者在回调形状上保持一致。

---

## 6. 风险、边界与改进建议

### 6.1 风险

1. **无单元测试覆盖**：`src/remote` 目录下没有任何 `*.test.ts` 或 `*.spec.ts` 文件。`SessionsWebSocket` 的重连逻辑、`convertSDKMessage` 的分支行为、`RemoteSessionManager` 的权限状态机均依赖集成测试或手动验证，回归风险较高。

2. **Bun/Node 双路径维护成本**：`SessionsWebSocket.connect()` 中有近 100 行代码是平台分支。若未来增加 TLS 选项、代理认证或 WebSocket 子协议，需要同时修改两个分支，容易遗漏。

3. **4001 重试的隐式假设**：`MAX_SESSION_NOT_FOUND_RETRIES = 3` 的假设是 compaction 期间服务器会在 ~6 秒内恢复。若 compaction 耗时更长（如大上下文窗口），客户端仍会提前放弃并断开，用户需手动重连。

4. **权限请求内存泄漏风险**：`RemoteSessionManager` 使用 `Map<string, SDKControlPermissionRequest>` 存储 pending 权限请求。虽然 `disconnect()` 会 `clear()`，但如果服务器在客户端未感知断线的情况下发送大量权限请求且从不取消，Map 会持续增长。

5. **Echo 过滤的容量边界**：`BoundedUUIDSet(50)` 对普通打字足够，但在自动化脚本或粘贴大量消息时，旧 UUID 可能被环形缓冲区覆盖，导致极少数情况下 echo 漏过。

6. **合成消息的 `as` 类型断言**：`remotePermissionBridge.ts` 中 `createSyntheticAssistantMessage` 对 `message` 字段使用 `as AssistantMessage['message']`，绕过了部分类型检查；若 `AssistantMessage` 结构变更，此处为静默错误源。

### 6.2 边界行为

- **viewerOnly 模式**：
  - 不发送 interrupt（`cancelRequest` 中短路）。
  - 不启动 60s 响应超时（避免 idle-shut 容器误触发）。
  - `convertSDKMessage` 强制开启 `convertToolResults` 和 `convertUserTextMessages`。
- **任务生命周期**：`useRemoteSession` 通过 `task_started` / `task_notification` 系统消息维护 `remoteBackgroundTaskCount`，但 WebSocket 断线重连期间可能丢失 `task_notification`，因此 `onReconnecting` 会主动 `clear()` 该集合，接受短暂 undercount。
- **compaction 期间超时延长**：正常响应超时 60s，检测到 `status='compacting'` 时延长至 180s。

### 6.3 改进建议

1. **补充单元测试**：建议为以下模块增加测试：
   - `SessionsWebSocket`：模拟 `ws` 的 `open`/`close`/`message` 事件，验证重连策略（4001、4003、普通断线）。
   - `convertSDKMessage`：覆盖所有 `SDKMessage` 分支，尤其是 `user`（tool_result vs text）、`system`（init/status/compact_boundary）、未知类型。
   - `RemoteSessionManager`：验证权限请求/响应/取消的状态机转换。

2. **抽象 WebSocket 平台差异**：将 Bun/Node 的 WS 构造封装为单一工厂函数或适配器接口，减少 `SessionsWebSocket` 中的重复代码。

3. **暴露 compaction 重试配置**：将 `MAX_SESSION_NOT_FOUND_RETRIES` 和延迟系数改为可配置（如通过 GrowthBook 或环境变量），以便在服务端 compaction 耗时增加时无需发版即可调整。

4. **权限请求 Map 增加上限保护**：对 `pendingPermissionRequests` 设置最大容量（如 100），超限时报错或自动拒绝最旧的请求，防止异常场景下的内存泄漏。

5. **统一控制类型来源**：当前 `src/remote` 多处从 `../entrypoints/sdk/controlTypes.js` 导入类型，但该文件在源码树中不存在（类型由 `controlSchemas.ts` 的 Zod schema 生成）。建议显式记录生成脚本（`bun scripts/generate-sdk-types.ts`）与类型的对应关系，避免新开发者困惑。

6. **考虑将 `remotePermissionBridge` 的 Tool stub 逻辑下沉**：`createToolStub` 目前硬编码了渲染和权限行为，若 MCP 工具在远程端持续扩展，建议将 stub 逻辑与本地 Tool 注册表打通，或至少将 schema 回退为 `{ type: 'object' }` 而非空对象 `{}`。

---

*文档结束*
