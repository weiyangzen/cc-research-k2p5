# MCP (Model Context Protocol) Service Research Document

> **研究范围**: `src/services/mcp/` 目录及其直接依赖上下文  
> **研究执行器**: kimi (k2p5)  
> **生成时间**: 2026-04-01

---

## 1. 场景与职责

### 1.1 核心定位

MCP Service 是 Claude Code CLI 与外部 MCP 服务器（Model Context Protocol）交互的核心枢纽，负责：

- **服务器连接管理**：建立、维护和自动重连 MCP 服务器（stdio/SSE/HTTP/WebSocket/SDK/Claude.ai Proxy）
- **工具/命令/资源发现**：从 MCP 服务器获取可用工具、prompts 和资源
- **OAuth 认证流程**：处理远程 MCP 服务器的 OAuth 2.0 认证（含 XAA 跨应用访问）
- **权限与策略管控**：企业策略（allowlist/denylist）、项目级审批、频道通知权限
- **IDE 集成**：与 VSCode 等 IDE 的双向通信（文件更新通知、实验门控同步）

### 1.2 使用场景

| 场景 | 描述 |
|------|------|
| 本地开发工具 | 通过 stdio 连接本地 MCP 服务器（如 rust-analyzer、自定义工具） |
| 远程服务集成 | 通过 SSE/HTTP/WebSocket 连接远程 MCP 服务（如 Slack、GitHub） |
| Claude.ai 连接器 | 从 Claude.ai 获取组织配置的 MCP 服务器（需 OAuth） |
| 插件扩展 | 插件动态注入 MCP 服务器配置 |
| IDE 协同 | VSCode 扩展通过 MCP 协议与 CLI 通信 |
| 频道通知 | MCP 服务器推送消息到对话（如 Telegram、Discord 消息） |

---

## 2. 功能点目的

### 2.1 配置管理 (`config.ts`)

**目的**：统一管理多来源 MCP 配置，支持分层覆盖和策略过滤。

**配置来源（按优先级排序）**：
1. **dynamic** - 命令行 `--mcp-config` 传入
2. **claudeai** - Claude.ai 组织配置（需 OAuth）
3. **enterprise** - 企业托管配置（`managed-mcp.json`）
4. **project** - 项目级 `.mcp.json`（向上遍历目录树）
5. **user** - 用户级全局配置
6. **local** - 项目本地配置（存储在全局配置中，按项目隔离）

**关键功能**：
- 环境变量展开（`${VAR:-default}` 语法）
- 插件服务器去重（通过命令/URL 签名识别重复）
- Claude.ai 连接器去重（避免与手动配置重复）
- 企业策略过滤（allowlist/denylist，支持名称/命令/URL 匹配）

### 2.2 连接管理 (`client.ts`)

**目的**：建立和维护与 MCP 服务器的连接，处理多种传输协议。

**支持的传输类型**：

| 类型 | 用途 | 认证方式 |
|------|------|----------|
| `stdio` | 本地子进程 | 无（环境变量传递） |
| `sse` | 远程服务器（Server-Sent Events） | OAuth 2.0 |
| `http` | 远程服务器（Streamable HTTP） | OAuth 2.0 / Session Ingress Token |
| `ws` | 远程服务器（WebSocket） | Session Ingress Token / Headers |
| `sse-ide` / `ws-ide` | IDE 扩展通信 | Token-based |
| `sdk` | SDK 内嵌服务器（控制消息桥接） | 内部认证 |
| `claudeai-proxy` | Claude.ai 代理 | Claude.ai OAuth |

**关键功能**：
- 连接缓存（memoized，避免重复连接）
- 自动重连（指数退避，最多 5 次）
- 会话过期检测（HTTP 404 + JSON-RPC -32001）
- 请求超时控制（默认 60 秒，可配置）
- 代理支持（HTTP_PROXY/HTTPS_PROXY）

### 2.3 认证管理 (`auth.ts`)

**目的**：处理 MCP 服务器的 OAuth 认证流程，支持标准 OAuth 和 XAA（跨应用访问）。

**标准 OAuth 流程**：
1. 发现授权服务器元数据（RFC 8414 / RFC 9728）
2. 启动本地回调服务器（随机端口）
3. 打开浏览器进行用户授权
4. 交换授权码获取 token
5. 安全存储（keychain/keyring）

**XAA（Cross-App Access）流程**（`xaa.ts`, `xaaIdpLogin.ts`）：
1. 从 IdP 获取 OIDC id_token（一次浏览器登录，缓存复用）
2. RFC 8693 Token Exchange：id_token → ID-JAG
3. RFC 7523 JWT Bearer Grant：ID-JAG → access_token
4. 支持企业级无浏览器认证体验

**Token 管理**：
- 安全存储：macOS Keychain / Windows Credential / Linux Secret Service
- Token 刷新：自动检测过期并刷新
- Token 撤销：RFC 7009 兼容的撤销流程
- Step-up 认证：处理需要额外权限的场景

### 2.4 连接状态管理 (`MCPConnectionManager.tsx`, `useManageMCPConnections.ts`)

**目的**：React 上下文和 Hook，管理 MCP 连接生命周期和状态同步。

**核心状态**：
```typescript
interface MCPState {
  clients: MCPServerConnection[]  // 连接状态
  tools: Tool[]                   // 发现的工具
  commands: Command[]             // 发现的 prompts/commands
  resources: Record<string, ServerResource[]>  // 按服务器分组的资源
}
```

**连接状态类型**：
- `connected` - 已连接，可用
- `failed` - 连接失败
- `needs-auth` - 需要认证
- `pending` - 连接中/等待重连
- `disabled` - 用户禁用

**自动重连逻辑**：
- 仅对远程传输（非 stdio/sdk）启用
- 指数退避：1s → 2s → 4s → 8s → 16s（上限 30s）
- 最多 5 次尝试
- 用户禁用后立即停止

### 2.5 频道通知 (`channelNotification.ts`, `channelAllowlist.ts`, `channelPermissions.ts`)

**目的**：允许 MCP 服务器推送消息到用户对话（双向通信）。

**门控检查（顺序）**：
1. **Capability** - 服务器声明 `claude/channel` 能力
2. **Runtime Gate** - GrowthBook `tengu_harbor` 开关
3. **Auth** - 需要 Claude.ai OAuth（API Key 用户被阻止）
4. **Policy** - 企业组织需显式启用 `channelsEnabled`
5. **Session** - 必须在 `--channels` 参数中列出
6. **Marketplace** - 插件来源验证
7. **Allowlist** - 插件在批准的频道列表中

**权限回复**：
- 服务器可声明 `claude/channel/permission` 能力
- 用户通过频道回复 "yes tbxkq"（5 字母 ID）
- 服务器解析后发送结构化通知
- CC 匹配 request_id 完成权限授权

### 2.6 引导式交互 (`elicitationHandler.ts`)

**目的**：处理 MCP 服务器的引导式交互请求（Elicitation）。

**模式**：
- **Form 模式**：请求用户填写表单（schema 定义）
- **URL 模式**：打开外部 URL，等待完成通知

**流程**：
1. 服务器发送 `elicit` 请求
2. UI 展示对话框（URL 或表单）
3. 用户完成操作
4. 服务器发送 `elicitation/complete` 通知
5. 返回结果给服务器

### 2.7 VSCode 集成 (`vscodeSdkMcp.ts`)

**目的**：与 VSCode 扩展的双向通信。

**功能**：
- 文件更新通知（`file_updated`）
- 实验门控同步（`experiment_gates`）
- 事件日志上报（`log_event`）

### 2.8 工具包装 (`MCPTool.ts`, `McpAuthTool.ts`)

**目的**：将 MCP 工具包装为 Claude Code 内部 Tool 接口。

**MCPTool**：
- 动态生成工具定义（名称、描述、输入 schema）
- 调用时转发到 MCP 服务器
- 结果截断和格式化

**McpAuthTool**：
- 为需要认证的服务器生成伪工具
- 触发 OAuth 流程
- 认证完成后自动替换为真实工具

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### MCP 服务器配置（`types.ts`）

```typescript
// 基础配置（Zod 校验）
McpStdioServerConfig: { type?: 'stdio', command: string, args: string[], env?: Record<string, string> }
McpSSEServerConfig: { type: 'sse', url: string, headers?: Record<string, string>, oauth?: McpOAuthConfig }
McpHTTPServerConfig: { type: 'http', url: string, headers?: Record<string, string>, oauth?: McpOAuthConfig }
McpWebSocketServerConfig: { type: 'ws', url: string, headers?: Record<string, string> }
McpSdkServerConfig: { type: 'sdk', name: string }
McpClaudeAIProxyServerConfig: { type: 'claudeai-proxy', url: string, id: string }

// 带作用域的配置（内部使用）
ScopedMcpServerConfig = McpServerConfig & { scope: ConfigScope, pluginSource?: string }
```

#### 连接状态（`types.ts`）

```typescript
type ConnectedMCPServer = {
  client: Client  // @modelcontextprotocol/sdk Client 实例
  name: string
  type: 'connected'
  capabilities: ServerCapabilities
  serverInfo?: { name: string, version: string }
  instructions?: string
  config: ScopedMcpServerConfig
  cleanup: () => Promise<void>
}

type MCPServerConnection = 
  | ConnectedMCPServer 
  | FailedMCPServer 
  | NeedsAuthMCPServer 
  | PendingMCPServer 
  | DisabledMCPServer
```

### 3.2 关键流程

#### 连接建立流程（`client.ts:connectToServer`）

```
1. 检查缓存（memoized，基于 serverKey）
2. 根据 config.type 创建对应 Transport：
   - sse: SSEClientTransport + ClaudeAuthProvider
   - http: StreamableHTTPClientTransport + ClaudeAuthProvider
   - ws: WebSocketTransport（自定义实现）
   - stdio: StdioClientTransport（子进程）
   - claudeai-proxy: StreamableHTTPClientTransport + Claude.ai OAuth
   - sdk: SdkControlClientTransport（控制消息桥接）
3. 创建 MCP Client（声明 roots + elicitation 能力）
4. 连接并初始化
5. 获取 capabilities、serverInfo、instructions
6. 注册通知处理器（tools/list_changed, prompts/list_changed, resources/list_changed）
7. 注册引导式交互处理器
8. 获取工具列表（并行获取 prompts 和 resources）
9. 返回 ConnectedMCPServer
```

#### OAuth 认证流程（`auth.ts:performMCPOAuthFlow`）

```
1. 检查是否需要 XAA（oauth.xaa: true）
   - 是：执行 XAA 流程（performMCPXaaAuth）
2. 清除现有 token
3. 查找可用回调端口
4. 创建 ClaudeAuthProvider
5. 发现授权服务器元数据
6. 启动本地回调服务器
7. 打开浏览器进行授权
8. 等待回调（code + state 验证）
9. 交换 token
10. 安全存储 token
11. 连接服务器
```

#### XAA 认证流程（`auth.ts:performMCPXaaAuth`, `xaa.ts`, `xaaIdpLogin.ts`）

```
1. 检查 XAA 是否启用（CLAUDE_CODE_ENABLE_XAA）
2. 获取 IdP 配置（settings.xaaIdp）
3. 获取 AS 配置（server.oauth.clientId/clientSecret）
4. 获取/刷新 IdP id_token（缓存或 OIDC 登录）
5. PRM 发现（RFC 9728）
6. AS 元数据发现（RFC 8414）
7. Token Exchange（RFC 8693）：id_token → ID-JAG
8. JWT Bearer Grant（RFC 7523）：ID-JAG → access_token
9. 存储 token（含 authorizationServerUrl）
```

#### 自动重连流程（`useManageMCPConnections.ts`）

```
1. 检测到连接断开（onclose 回调）
2. 检查服务器是否被禁用
3. 更新状态为 pending，记录重连次数
4. 指数退避等待
5. 尝试重新连接（reconnectMcpServerImpl）
6. 成功：更新为 connected，获取新工具
7. 失败且未达最大次数：继续退避重试
8. 失败且已达最大次数：更新为 failed
```

### 3.3 传输层实现

#### InProcessTransport（`InProcessTransport.ts`）

用于同进程内 MCP 服务器（Chrome MCP、Computer Use MCP）：
- 创建成对 Transport
- `send()` 通过 `queueMicrotask` 异步投递到对端 `onmessage`
- `close()` 双向关闭

#### SdkControlTransport（`SdkControlTransport.ts`）

用于 SDK 内嵌 MCP 服务器：
- **SdkControlClientTransport**（CLI 侧）：将 MCP 消息包装为控制请求发送到 SDK
- **SdkControlServerTransport**（SDK 侧）：接收控制请求，转发给 MCP 服务器

#### WebSocketTransport（`utils/mcpWebSocketTransport.ts`）

自定义 WebSocket 传输：
- 支持 Bun 原生 WebSocket 和 Node.js ws 库
- 支持 headers、proxy、TLS 选项

### 3.4 安全机制

#### 企业策略（`config.ts`）

**Denylist（优先）**：
- 按服务器名称匹配
- 按命令数组匹配（stdio 服务器）
- 按 URL 模式匹配（支持通配符 `*`）

**Allowlist**：
- 空数组 = 阻止所有
- 未定义 = 允许所有
- 支持名称/命令/URL 三种匹配方式

#### 项目级审批（`utils.ts:getProjectMcpServerStatus`）

- 首次使用 `.mcp.json` 中的服务器需用户批准
- 存储在 `enabledMcpjsonServers` / `disabledMcpjsonServers`
- 支持 `--dangerously-skip-permissions` 绕过（非 projectSettings 来源）

#### Headers Helper（`headersHelper.ts`）

- 支持动态获取 headers（如临时 token）
- 执行外部脚本获取 headers
- 安全限制：project/local 配置需先通过信任对话框

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件结构

```
src/services/mcp/
├── types.ts                    # 类型定义和 Zod Schema
├── config.ts                   # 配置管理（加载、合并、策略过滤）
├── client.ts                   # 连接管理（建立、缓存、工具获取）
├── auth.ts                     # OAuth 认证（标准 + XAA）
├── utils.ts                    # 工具函数（过滤、哈希、状态检查）
├── normalization.ts            # 名称规范化（API 兼容）
├── mcpStringUtils.ts           # 字符串解析（工具名 ↔ 服务器名）
├── envExpansion.ts             # 环境变量展开
├── headersHelper.ts            # 动态 headers 获取
├── elicitationHandler.ts       # 引导式交互处理
├── channelNotification.ts      # 频道通知门控和包装
├── channelAllowlist.ts         # 频道插件白名单
├── channelPermissions.ts       # 频道权限回复处理
├── MCPConnectionManager.tsx    # React Context 提供者
├── useManageMCPConnections.ts  # 连接管理 Hook
├── InProcessTransport.ts       # 进程内传输
├── SdkControlTransport.ts      # SDK 控制传输桥
├── claudeai.ts                 # Claude.ai 连接器配置获取
├── officialRegistry.ts         # 官方 MCP 注册表
├── vscodeSdkMcp.ts             # VSCode 集成
├── xaa.ts                      # XAA 核心实现（Token Exchange + JWT Bearer）
├── xaaIdpLogin.ts              # XAA IdP 登录（OIDC）
└── oauthPort.ts                # OAuth 回调端口管理
```

### 4.2 关键调用路径

#### 启动加载路径

```
main.tsx
  ├── prefetchOfficialMcpUrls()           # 预加载官方注册表
  ├── getClaudeCodeMcpConfigs()           # 获取所有配置
  │     ├── getMcpConfigsByScope('project')   # .mcp.json
  │     ├── getMcpConfigsByScope('user')      # 全局配置
  │     ├── getMcpConfigsByScope('local')     # 本地配置
  │     ├── getPluginMcpServers()             # 插件配置
  │     └── dedupPluginMcpServers()           # 去重
  ├── fetchClaudeAIMcpConfigsIfEligible() # Claude.ai 配置
  ├── MCPConnectionManager                # React 上下文
  │     └── useManageMCPConnections
  │           └── getMcpToolsCommandsAndResources()
  │                 └── connectToServer()   # 逐个连接
```

#### 工具调用路径

```
QueryEngine
  └── 匹配到 MCP 工具（mcp__server__tool）
        └── MCPTool.call()
              └── ensureConnectedClient()   # 确保连接
                    └── client.callTool()   # MCP SDK 调用
```

#### 认证路径

```
用户执行 /mcp → 选择服务器
  └── MCPRemoteServerMenu
        ├── performMCPOAuthFlow()         # 标准 OAuth
        │     └── auth.ts:performMCPOAuthFlow
        └── performMCPXaaAuth()           # XAA
              └── auth.ts:performMCPXaaAuth
                    ├── xaaIdpLogin.ts:acquireIdpIdToken  # 获取 id_token
                    └── xaa.ts:performCrossAppAccess      # Token Exchange
```

### 4.3 外部依赖

#### NPM 包

| 包名 | 用途 |
|------|------|
| `@modelcontextprotocol/sdk` | MCP 协议实现（Client、Transport、Auth） |
| `zod` | Schema 校验和类型推断 |
| `axios` | HTTP 请求（Claude.ai API、注册表） |
| `ws` | WebSocket 客户端（Node.js 环境） |
| `lodash-es` | 工具函数（memoize、mapValues 等） |

#### 内部依赖

| 模块 | 用途 |
|------|------|
| `utils/secureStorage` | Token 安全存储 |
| `utils/proxy` | HTTP/HTTPS 代理配置 |
| `utils/auth` | Claude.ai OAuth Token 管理 |
| `services/analytics` | 事件上报 |
| `state/AppStateStore` | React 状态管理 |

---

## 5. 依赖与外部交互

### 5.1 与 AppState 的交互

```typescript
// AppStateStore.ts
interface AppState {
  mcp: {
    clients: MCPServerConnection[]
    tools: Tool[]
    commands: Command[]
    resources: Record<string, ServerResource[]>
    normalizedNames?: Record<string, string>
    pluginReconnectKey: number  // 用于触发插件重载
  }
  elicitation: {
    queue: ElicitationRequestEvent[]
  }
  channelPermissionCallbacks?: ChannelPermissionCallbacks
}
```

### 5.2 与权限系统的交互

- **Tool 权限**：MCP 工具通过 `checkPermissions` 委托给权限系统
- **频道权限**：`interactiveHandler.ts` 通过 `channelPermissionCallbacks` 发送权限请求到频道

### 5.3 与插件系统的交互

- **配置注入**：`mcpPluginIntegration.ts` 从插件读取 MCP 配置
- **去重**：插件服务器与手动配置通过签名去重
- **作用域标记**：插件服务器标记 `scope: 'dynamic'` 和 `pluginSource`

### 5.4 与 IDE 的交互

- **文件更新通知**：`FileEditTool`, `FileWriteTool`, `BashTool` 调用 `notifyVscodeFileUpdated`
- **IDE RPC**：`callIdeRpc` 用于执行 IDE 命令（如 `executeCode`, `getDiagnostics`）
- **状态同步**：VSCode 连接时同步实验门控

### 5.5 与 Claude.ai 的交互

- **配置获取**：`fetchClaudeAIMcpConfigsIfEligible` 从 `/v1/mcp_servers` 获取
- **认证**：复用 Claude.ai OAuth Token（`getClaudeAIOAuthTokens`）
- **代理**：通过 `MCP_PROXY_URL` 路由请求

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 安全风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| OAuth Token 泄露 | Token 存储在系统 keychain，但进程内存中可能存在 | 使用安全存储，定期刷新 |
| Headers Helper 执行 | 项目配置可指定任意脚本获取 headers | 信任检查（需先通过 Trust Dialog） |
| 频道权限伪造 | 被入侵的频道服务器可伪造权限回复 | 依赖 allowlist 信任模型，明确告知用户风险 |
| XAA IdP 欺骗 | 恶意 IdP 配置可导致 token 泄露 | 仅通过 CLI 配置，不暴露给用户设置文件 |

#### 稳定性风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| 连接风暴 | 大量 MCP 服务器同时连接 | 批处理（默认 3 个并发）和延迟连接 |
| 内存泄漏 | 断开的连接未清理 | onclose 回调清理缓存和定时器 |
| 重连死循环 | 网络抖动导致频繁重连 | 指数退避和最大重试次数限制 |
| 僵尸进程 | stdio 服务器子进程未终止 | cleanup 回调 kill 子进程 |

### 6.2 边界情况

1. **配置热重载**：
   - `/reload-plugins` 触发插件配置重新加载
   - 配置变更检测通过 config hash 实现
   - 旧连接清理后再建立新连接

2. **认证状态变更**：
   - 登录/登出时清除 Claude.ai MCP 缓存
   - 需要重新获取配置和连接

3. **网络切换**：
   - 远程连接自动重连
   - 本地 stdio 连接需手动重启

4. **并发请求**：
   - MCP SDK 内部处理请求队列
   - 超时控制通过 AbortSignal

### 6.3 改进建议

#### 架构层面

1. **连接池管理**：
   - 当前：每个服务器独立连接
   - 建议：对同一主机的 HTTP/SSE 连接复用 HTTP 连接池

2. **配置热更新**：
   - 当前：仅支持插件重载触发
   - 建议：监听 `.mcp.json` 文件变化自动重载

3. **健康检查**：
   - 当前：依赖连接断开事件
   - 建议：定期 ping 检测连接健康

#### 功能层面

1. **更好的错误诊断**：
   - 当前：错误信息分散在日志
   - 建议：统一错误码和诊断报告

2. **工具调用链路追踪**：
   - 当前：仅记录成功/失败
   - 建议：完整链路追踪（请求→响应→截断→存储）

3. **配置验证**：
   - 当前：连接时才验证
   - 建议：`claude mcp add` 时预验证配置

#### 性能层面

1. **并行工具发现**：
   - 当前：tools/prompts/resources 顺序获取
   - 建议：并行获取，减少连接时间

2. **资源缓存**：
   - 当前：仅内存缓存
   - 建议：持久化缓存，减少重启后重新发现

3. **懒加载**：
   - 当前：启动时连接所有服务器
   - 建议：按需连接（首次工具调用时）

#### 安全层面

1. **Token 作用域限制**：
   - 当前：Token 存储按 serverKey
   - 建议：增加 Token 作用域绑定（防止配置篡改后复用 Token）

2. **审计日志**：
   - 当前：仅 analytics 事件
   - 建议：完整的 MCP 操作审计日志

---

## 附录：关键常量

```typescript
// client.ts
const DEFAULT_MCP_TOOL_TIMEOUT_MS = 100_000_000  // ~27.8 小时
const MAX_MCP_DESCRIPTION_LENGTH = 2048
const MCP_REQUEST_TIMEOUT_MS = 60000
const MCP_BATCH_FLUSH_MS = 16

// useManageMCPConnections.ts
const MAX_RECONNECT_ATTEMPTS = 5
const INITIAL_BACKOFF_MS = 1000
const MAX_BACKOFF_MS = 30000

// auth.ts
const AUTH_REQUEST_TIMEOUT_MS = 30000
const MCP_AUTH_CACHE_TTL_MS = 15 * 60 * 1000  // 15 分钟

// xaa.ts
const XAA_REQUEST_TIMEOUT_MS = 30000

// xaaIdpLogin.ts
const IDP_LOGIN_TIMEOUT_MS = 5 * 60 * 1000  // 5 分钟
const ID_TOKEN_EXPIRY_BUFFER_S = 60
```

---

*文档结束*
