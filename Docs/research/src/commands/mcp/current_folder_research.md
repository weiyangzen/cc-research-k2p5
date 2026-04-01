# src/commands/mcp 目录研究文档

## 1. 场景与职责

`src/commands/mcp` 目录是 Claude Code CLI 中负责 **MCP (Model Context Protocol)** 服务器管理的命令模块。MCP 是 Anthropic 提出的开放协议，用于标准化 AI 助手与外部工具、数据源和服务的集成。

### 1.1 核心职责

- **MCP 服务器管理**: 提供添加、删除、启用/禁用 MCP 服务器的 CLI 命令
- **配置管理**: 支持多种配置作用域（local/user/project/enterprise）
- **XAA 身份验证**: 实现 SEP-990 跨应用访问（Cross-App Access）企业级认证流程
- **交互式 UI**: 提供基于 Ink/React 的 TUI 界面用于服务器管理

### 1.2 使用场景

| 场景 | 命令示例 | 说明 |
|------|----------|------|
| 添加 stdio 服务器 | `claude mcp add my-server -- npx my-mcp-server` | 本地子进程类型 MCP 服务器 |
| 添加 HTTP 服务器 | `claude mcp add --transport http sentry https://mcp.sentry.dev/mcp` | 远程 HTTP 类型服务器 |
| 启用/禁用服务器 | `/mcp enable <server>` 或 `/mcp disable <server>` | 交互式命令 |
| 配置 XAA IdP | `claude mcp xaa setup --issuer <url> --client-id <id>` | 企业级身份提供商配置 |
| 重新连接服务器 | `/mcp reconnect <server>` | 手动触发重连 |

---

## 2. 功能点目的

### 2.1 文件功能矩阵

| 文件 | 类型 | 核心功能 |
|------|------|----------|
| `index.ts` | 命令定义 | 定义 `/mcp` 命令的元数据（类型、描述、参数提示） |
| `mcp.tsx` | JSX 组件 | 处理 `/mcp` 命令的交互式 UI 渲染，包括 enable/disable/reconnect 子命令 |
| `addCommand.ts` | CLI 子命令 | 实现 `claude mcp add` 子命令，支持 stdio/sse/http 传输类型 |
| `xaaIdpCommand.ts` | CLI 子命令 | 实现 `claude mcp xaa` 子命令，管理 XAA IdP 连接 |

### 2.2 功能详细说明

#### 2.2.1 `/mcp` 交互式命令 (`mcp.tsx`)

- **无参数**: 打开 MCP 设置面板（`MCPSettings` 组件）
- **`no-redirect`**: 绕过重定向直接显示设置面板（测试用）
- **`reconnect <server>`**: 触发指定服务器的重新连接（`MCPReconnect` 组件）
- **`enable/disable [server]`**: 启用/禁用服务器，支持 `all` 批量操作

#### 2.2.2 `claude mcp add` 子命令 (`addCommand.ts`)

支持三种传输类型：

1. **stdio** (默认): 本地子进程，支持环境变量注入
2. **sse**: Server-Sent Events 远程连接，支持 OAuth
3. **http**: HTTP Streamable 远程连接，支持 OAuth

关键选项：
- `-s, --scope`: 配置作用域（local/user/project）
- `-t, --transport`: 传输类型
- `-e, --env`: 环境变量（stdio）
- `-H, --header`: HTTP 头（sse/http）
- `--client-id/--client-secret`: OAuth 凭证
- `--xaa`: 启用 XAA 认证（需先 `xaa setup`）

#### 2.2.3 `claude mcp xaa` 子命令 (`xaaIdpCommand.ts`)

XAA (Cross-App Access) 实现 SEP-990 规范，提供企业级单点登录：

- **`setup`**: 配置 IdP 连接（issuer URL、client ID、client secret）
- **`login`**: 执行 OIDC 浏览器登录，缓存 id_token
- **`show`**: 显示当前 IdP 配置状态
- **`clear`**: 清除 IdP 配置和缓存的 token

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 MCP 服务器添加流程 (`addCommand.ts`)

```
用户输入: claude mcp add <name> <command> [args...]
    ↓
参数解析（Commander.js）
    ↓
验证服务器名称（正则: [a-zA-Z0-9_-]+）
    ↓
检查保留名称（claude-in-chrome, computer-use 等）
    ↓
检查企业配置冲突（enterprise config 存在时禁止添加）
    ↓
验证配置（Zod Schema）
    ↓
检查企业策略（allowlist/denylist）
    ↓
检查服务器是否已存在（按 scope）
    ↓
写入配置（userSettings → settings.json, project → .mcp.json）
    ↓
保存 client secret 到 keychain（如提供）
```

#### 3.1.2 XAA 认证流程 (`xaa.ts` + `xaaIdpLogin.ts`)

```
用户调用: claude mcp xaa login
    ↓
检查 settings.xaaIdp 配置
    ↓
检查缓存的 id_token（getCachedIdpIdToken）
    ↓
[缓存未命中] 启动本地回调服务器（waitForCallback）
    ↓
打开浏览器进行 OIDC 授权码流程（authorization_code + PKCE）
    ↓
接收回调 code，交换 token（exchangeAuthorization）
    ↓
缓存 id_token（keychain，按 issuer 索引）
    ↓
MCP 连接时: 执行 Cross-App Access 流程（performCrossAppAccess）
    ↓
1. RFC 9728 PRM 发现（discoverProtectedResource）
2. RFC 8414 AS 元数据发现（discoverAuthorizationServer）
3. RFC 8693 Token Exchange（id_token → ID-JAG）
4. RFC 7523 JWT Bearer Grant（ID-JAG → access_token）
```

#### 3.1.3 MCP 连接管理流程 (`MCPConnectionManager.tsx`)

```
应用启动
    ↓
MCPConnectionManager 组件挂载
    ↓
useManageMCPConnections hook 初始化
    ↓
加载所有 MCP 配置（getAllMcpConfigs）
    ↓
批量连接服务器（p-map 并发控制，默认 batch=3）
    ↓
按类型创建 Transport:
  - stdio → StdioClientTransport
  - sse → SSEClientTransport + ClaudeAuthProvider
  - http → StreamableHTTPClientTransport + ClaudeAuthProvider
  - ws → WebSocketTransport
    ↓
初始化 Client，调用 initialize()
    ↓
获取 tools/resources/prompts，注册到 AppState
```

### 3.2 数据结构

#### 3.2.1 MCP 服务器配置类型 (`src/services/mcp/types.ts`)

```typescript
// 配置作用域
type ConfigScope = 'local' | 'user' | 'project' | 'dynamic' | 'enterprise' | 'claudeai' | 'managed'

// stdio 服务器配置
interface McpStdioServerConfig {
  type?: 'stdio'
  command: string
  args: string[]
  env?: Record<string, string>
}

// SSE 服务器配置
interface McpSSEServerConfig {
  type: 'sse'
  url: string
  headers?: Record<string, string>
  oauth?: {
    clientId?: string
    callbackPort?: number
    authServerMetadataUrl?: string
    xaa?: boolean  // 启用 XAA
  }
}

// HTTP 服务器配置
interface McpHTTPServerConfig {
  type: 'http'
  url: string
  headers?: Record<string, string>
  oauth?: McpOAuthConfig
}

// 带作用域的服务器配置（内部使用）
type ScopedMcpServerConfig = McpServerConfig & {
  scope: ConfigScope
  pluginSource?: string
}
```

#### 3.2.2 MCP 服务器连接状态

```typescript
type MCPServerConnection =
  | ConnectedMCPServer    // 已连接，包含 client、capabilities、tools
  | FailedMCPServer       // 连接失败，包含 error
  | NeedsAuthMCPServer    // 需要认证（OAuth 401）
  | PendingMCPServer      // 连接中/重试中
  | DisabledMCPServer     // 用户禁用
```

### 3.3 协议实现

#### 3.3.1 OAuth 2.0 / OIDC 支持 (`auth.ts`)

- **RFC 8414**: OAuth 2.0 Authorization Server Metadata 发现
- **RFC 9728**: OAuth 2.0 Protected Resource Metadata 发现
- **RFC 8252**: OAuth 2.0 for Native Apps（PKCE + 本地回调端口）
- **RFC 7009**: OAuth 2.0 Token Revocation
- **RFC 8693**: Token Exchange（XAA 核心）
- **RFC 7523**: JWT Profile for OAuth 2.0 Client Authentication

#### 3.3.2 MCP 协议传输类型

| 传输类型 | SDK 类 | 用途 |
|----------|--------|------|
| stdio | `StdioClientTransport` | 本地子进程 |
| sse | `SSEClientTransport` | Server-Sent Events |
| http | `StreamableHTTPClientTransport` | HTTP Streamable（MCP 2025-03-26 规范） |
| ws | `WebSocketTransport` | WebSocket（自定义实现） |
| sdk | `SdkControlClientTransport` | SDK 控制消息代理 |

---

## 4. 关键代码路径与文件引用

### 4.1 命令入口点

```
CLI 入口: src/main.tsx
    ├── import { registerMcpAddCommand } from 'src/commands/mcp/addCommand.js'
    ├── import { registerMcpXaaIdpCommand } from 'src/commands/mcp/xaaIdpCommand.js'
    └── mcp 命令注册:
        ├── registerMcpAddCommand(mcp)      // line 3912
        └── registerMcpXaaIdpCommand(mcp)   // line 3914 (if XAA enabled)

交互式命令: src/commands.ts
    └── import mcp from './commands/mcp/index.js'
    └── COMMANDS() 包含 mcp (line 287)
```

### 4.2 核心服务依赖

```
src/commands/mcp/
    ├── addCommand.ts
    │   ├── src/services/mcp/config.ts          → addMcpConfig()
    │   ├── src/services/mcp/auth.ts            → saveMcpClientSecret()
    │   ├── src/services/mcp/xaaIdpLogin.ts     → isXaaEnabled(), getXaaIdpSettings()
    │   └── src/services/mcp/utils.ts           → ensureConfigScope(), ensureTransport()
    │
    ├── xaaIdpCommand.ts
    │   ├── src/services/mcp/xaaIdpLogin.ts     → acquireIdpIdToken(), saveIdpClientSecret()
    │   └── src/utils/settings/settings.ts      → updateSettingsForSource()
    │
    └── mcp.tsx
        ├── src/components/mcp/MCPSettings.tsx  → 主设置面板
        ├── src/components/mcp/MCPReconnect.tsx → 重连组件
        └── src/services/mcp/MCPConnectionManager.tsx → useMcpToggleEnabled()
```

### 4.3 配置管理路径

```
src/services/mcp/config.ts
    ├── getAllMcpConfigs()          // 合并所有来源的配置
    ├── addMcpConfig()              // 添加服务器
    ├── removeMcpConfig()           // 删除服务器
    ├── filterMcpServersByPolicy()  // 企业策略过滤
    └── dedupPluginMcpServers()     // 插件服务器去重

配置存储位置:
    ├── user scope      → ~/.claude/settings.json (mcpServers)
    ├── project scope   → ./.mcp.json
    ├── local scope     → ~/.claude/settings.json [per-project]
    └── enterprise scope → ~/.claude/managed/managed-mcp.json
```

### 4.4 认证实现路径

```
src/services/mcp/auth.ts (1800+ 行)
    ├── ClaudeAuthProvider 类        // SDK OAuthClientProvider 实现
    │   ├── tokens()                 // 获取/刷新 access_token
    │   ├── xaaRefresh()             // XAA 静默刷新
    │   └── performMCPOAuthFlow()    // 完整 OAuth 流程
    ├── revokeServerTokens()         // 令牌撤销
    └── wrapFetchWithStepUpDetection() // 403 step-up 检测

src/services/mcp/xaa.ts (511 行)
    ├── performCrossAppAccess()      // 完整 XAA 流程编排
    ├── requestJwtAuthorizationGrant() // RFC 8693 Token Exchange
    └── exchangeJwtAuthGrant()       // RFC 7523 JWT Bearer

src/services/mcp/xaaIdpLogin.ts (487 行)
    ├── acquireIdpIdToken()          // OIDC 登录流程
    ├── discoverOidc()               // OIDC 发现
    └── getCachedIdpIdToken()        // 缓存读取
```

### 4.5 客户端连接路径

```
src/services/mcp/client.ts (2000+ 行)
    ├── connectToServer()            // 连接入口（memoized）
    ├── ensureConnectedClient()      // 获取/创建客户端
    ├── callMcpTool()                // 工具调用
    └── disconnectServer()           // 断开连接

src/services/mcp/MCPConnectionManager.tsx
    ├── MCPConnectionContext         // React Context
    ├── useMcpReconnect()            // 重连 hook
    └── useMcpToggleEnabled()        // 启用/禁用 hook

src/services/mcp/useManageMCPConnections.ts
    └── 实际连接管理逻辑
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 |
|------|------|
| `@modelcontextprotocol/sdk` | MCP 协议 SDK（Client、Transport、Auth） |
| `@commander-js/extra-typings` | CLI 命令解析 |
| `zod` | 配置数据验证 |
| `react` / `ink` | TUI 渲染 |
| `ws` | WebSocket 客户端 |
| `axios` | HTTP 请求（token revocation） |

### 5.2 内部模块依赖

```
上游调用方:
    ├── src/main.tsx                    // CLI 入口，注册命令
    ├── src/commands.ts                 // 命令列表
    └── src/cli/handlers/mcp.tsx        // 非交互式 MCP 命令处理

下游被调用方:
    ├── src/services/mcp/               // MCP 核心服务
    ├── src/components/mcp/             // MCP UI 组件
    ├── src/utils/settings/             // 配置管理
    └── src/utils/secureStorage/        // 密钥链存储

同级依赖:
    ├── src/commands/plugin/            // 插件系统（MCP 服务器来源之一）
    └── src/state/AppState.ts           // 全局状态管理
```

### 5.3 配置与策略交互

```
企业策略（Policy）:
    ├── allowedMcpServers   // 白名单（名称/命令/URL 匹配）
    ├── deniedMcpServers    // 黑名单
    └── allowManagedMcpServersOnly // 仅允许托管配置

设置系统:
    ├── settings.xaaIdp     // XAA IdP 配置
    ├── settings.enabledMcpjsonServers
    └── settings.disabledMcpjsonServers
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全风险

| 风险 | 位置 | 缓解措施 |
|------|------|----------|
| Client Secret 泄露 | `addCommand.ts:170` | 通过 `readClientSecret()` 从环境变量或交互式输入读取，避免命令行历史泄露 |
| OAuth 参数泄露 | `auth.ts:112-125` | `redactSensitiveUrlParams()` 脱敏日志中的 state/code 等敏感参数 |
| Token 缓存安全 | `xaaIdpLogin.ts:99-123` | 使用系统 keychain 存储，按 issuer 隔离 |
| XAA 降级攻击 | `auth.ts:871-876` | XAA 未启用时明确报错，不自动降级到 consent flow |

#### 6.1.2 稳定性风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| 配置竞争 | 并发 `add/remove` 可能导致配置损坏 | `writeMcpjsonFile()` 使用原子写入（temp + rename） |
| 连接泄漏 | 重连时未正确清理旧连接 | `clearServerCache()` 强制清理，带 timeout 保护 |
| 内存泄漏 | React Context 循环引用 | 使用 `useMemo` 缓存 context value |

### 6.2 边界条件

#### 6.2.1 配置边界

```typescript
// 服务器名称限制（addCommand.ts:630-634）
if (name.match(/[^a-zA-Z0-9_-]/)) {
  throw new Error('Invalid name...')
}

// 保留名称限制（addCommand.ts:636-648）
- "claude-in-chrome"
- "computer-use" (feature gated)

// 企业配置独占模式（addCommand.ts:651-655）
if (doesEnterpriseMcpConfigExist()) {
  throw new Error('enterprise MCP configuration is active...')
}
```

#### 6.2.2 OAuth 边界

```typescript
// 回调端口冲突（xaaIdpLogin.ts:364-378）
// EADDRINUSE 时提供诊断命令（lsof/netstat）

// Token 过期缓冲（xaaIdpLogin.ts:53）
const ID_TOKEN_EXPIRY_BUFFER_S = 60  // 提前 60 秒视为过期

// 请求超时（xaa.ts:29）
const XAA_REQUEST_TIMEOUT_MS = 30000
```

### 6.3 改进建议

#### 6.3.1 代码组织

1. **拆分 `auth.ts`**: 该文件超过 1800 行，建议拆分为：
   - `oauth.ts` - 标准 OAuth 流程
   - `xaaAuth.ts` - XAA 相关认证
   - `tokenStorage.ts` - 令牌存储管理

2. **统一错误处理**: 当前 OAuth 错误分散在多个地方，建议统一错误分类和映射

#### 6.3.2 功能增强

1. **MCP 服务器健康检查**: 当前仅在连接时检查，建议添加周期性健康检查
2. **配置验证增强**: 添加 `mcp validate` 命令验证配置格式
3. **批量操作优化**: `enable/disable all` 当前是串行，可改为并发

#### 6.3.3 可观测性

1. **连接指标**: 添加连接成功率、延迟等指标上报
2. **配置变更审计**: 记录谁/何时修改了 MCP 配置
3. **XAA 流程追踪**: 添加更详细的 XAA 各阶段耗时日志

#### 6.3.4 安全加固

1. **配置签名**: 企业配置支持数字签名验证
2. **Token 轮换提醒**: 接近过期时主动提醒用户
3. **Scope 验证**: XAA 流程中验证返回的 scope 是否符合预期

---

## 附录：关键文件清单

| 文件路径 | 行数 | 职责 |
|----------|------|------|
| `src/commands/mcp/index.ts` | 12 | 命令定义入口 |
| `src/commands/mcp/mcp.tsx` | 85 | 交互式命令处理 |
| `src/commands/mcp/addCommand.ts` | 280 | `mcp add` 子命令 |
| `src/commands/mcp/xaaIdpCommand.ts` | 266 | `mcp xaa` 子命令 |
| `src/services/mcp/config.ts` | 1000+ | 配置管理 |
| `src/services/mcp/auth.ts` | 1800+ | OAuth/XAA 认证 |
| `src/services/mcp/xaa.ts` | 511 | XAA 协议实现 |
| `src/services/mcp/xaaIdpLogin.ts` | 487 | IdP OIDC 登录 |
| `src/services/mcp/client.ts` | 2000+ | MCP 客户端连接 |
| `src/services/mcp/types.ts` | 258 | 类型定义 |
| `src/services/mcp/utils.ts` | 575 | 工具函数 |
| `src/components/mcp/MCPSettings.tsx` | 398 | 设置面板 UI |
| `src/components/mcp/MCPReconnect.tsx` | 167 | 重连 UI |
| `src/services/mcp/MCPConnectionManager.tsx` | 73 | 连接管理 Context |

---

*文档生成时间: 2026-03-31*
*研究范围: src/commands/mcp 及其直接依赖*
