# McpAuthTool 研究文档

## 1. 场景与职责

### 1.1 定位

`McpAuthTool` 是 Claude Code 中专门处理 MCP (Model Context Protocol) 服务器 OAuth 认证的伪工具(pseudo-tool)。它的核心职责是：

- **认证代理**: 当 MCP 服务器需要 OAuth 认证但尚未完成授权时，提供一个可由模型调用的工具来触发认证流程
- **桥接层**: 连接用户界面与底层 OAuth 实现 (`performMCPOAuthFlow`)，让模型能够代表用户启动认证
- **状态转换**: 在认证完成后自动将服务器状态从 "needs-auth" 转换为 "connected"，并替换伪工具为真实工具

### 1.2 使用场景

1. **SSE/HTTP 传输类型的 MCP 服务器返回 401 Unauthorized 时**
   - `client.ts` 中的连接逻辑检测到 `UnauthorizedError` 异常
   - 将服务器状态标记为 `needs-auth`，并创建 `McpAuthTool` 作为占位工具

2. **缓存的 needs-auth 状态**
   - 15 分钟内重复连接失败的服务器会被缓存 (`MCP_AUTH_CACHE_TTL_MS = 15 * 60 * 1000`)
   - 避免不必要的网络往返和 OAuth 发现请求

3. **用户主动触发认证**
   - 模型通过调用 `mcp__<server>__authenticate` 工具启动 OAuth 流程
   - 用户获得授权 URL，在浏览器中完成授权后自动完成后续连接

### 1.3 与其他组件的关系

```
┌─────────────────────────────────────────────────────────────────┐
│                         调用关系图                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌──────────────┐     ┌─────────────────┐                     │
│   │  Model/Agent │────▶│  McpAuthTool    │                     │
│   └──────────────┘     └────────┬────────┘                     │
│                                  │                              │
│                    ┌─────────────┼─────────────┐                │
│                    ▼             ▼             ▼                │
│           ┌────────────┐ ┌──────────────┐ ┌──────────────┐     │
│           │performMCPO-│ │reconnectMcp- │ │clearMcpAuth- │     │
│           │AuthFlow    │ │ServerImpl    │ │Cache         │     │
│           └────────────┘ └──────────────┘ └──────────────┘     │
│                  │               │                              │
│                  ▼               ▼                              │
│           ┌────────────┐   ┌──────────────┐                     │
│           │ClaudeAuth- │   │updateServer  │ (useManageMCP      │
│           │Provider    │   │              │  Connections)      │
│           └────────────┘   └──────────────┘                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 核心功能

| 功能 | 目的 | 实现方式 |
|------|------|----------|
| **伪工具创建** | 向模型暴露可调用接口以启动认证 | `createMcpAuthTool()` 函数返回符合 `Tool` 接口的对象 |
| **OAuth 流程触发** | 执行完整的 OAuth 2.0 + PKCE 流程 | 调用 `performMCPOAuthFlow()`，支持 `skipBrowserOpen` 模式 |
| **后台重连** | 认证完成后自动恢复服务器连接 | `oauthPromise.then()` 链式调用 `reconnectMcpServerImpl()` |
| **工具替换** | 移除伪工具，注入真实工具 | 使用 `reject()` 过滤前缀匹配的工具，然后追加新工具 |
| **多传输支持检测** | 仅支持需要 OAuth 的传输类型 | 检查 `config.type === 'sse' \|\| config.type === 'http'` |

### 2.2 输出状态

工具调用返回 `McpAuthOutput` 类型结果：

```typescript
type McpAuthOutput = {
  status: 'auth_url' | 'unsupported' | 'error'
  message: string
  authUrl?: string  // 仅在 status='auth_url' 时存在
}
```

| 状态 | 含义 | 触发条件 |
|------|------|----------|
| `auth_url` | 需要用户手动授权 | 正常 OAuth 流程，返回授权 URL |
| `unsupported` | 不支持的传输类型 | `claudeai-proxy` 或 stdio 等不支持 OAuth 的传输 |
| `error` | 流程失败 | `performMCPOAuthFlow` 抛出异常 |

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 工具命名规范

```typescript
// 伪工具名称格式: mcp__<serverName>__authenticate
name: buildMcpToolName(serverName, 'authenticate')
// 示例: mcp__github__authenticate
```

命名通过 `mcpStringUtils.ts` 中的工具函数构建：
- `getMcpPrefix(serverName)` → `mcp__<normalizedServerName>__`
- `buildMcpToolName(serverName, toolName)` → 完整工具名

#### 3.1.2 配置类型

```typescript
// 支持的传输配置类型
McpSSEServerConfig | McpHTTPServerConfig

// OAuth 配置项
interface McpOAuthConfig {
  clientId?: string
  callbackPort?: number
  authServerMetadataUrl?: string  // 必须是 https://
  xaa?: boolean  // Cross-App Access 标志
}
```

### 3.2 关键流程

#### 3.2.1 工具调用流程

```
┌────────────────────────────────────────────────────────────────┐
│                     createMcpAuthTool.call()                   │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│  1. 传输类型检查                                                │
│     ├─ claudeai-proxy → 返回 unsupported                       │
│     └─ 非 sse/http → 返回 unsupported                          │
│                                                                │
│  2. 准备 OAuth 回调                                            │
│     ├─ 创建 authUrlPromise (等待 URL)                          │
│     └─ 创建 AbortController (用于取消)                         │
│                                                                │
│  3. 启动 OAuth 流程                                            │
│     ├─ performMCPOAuthFlow(serverName, config, onAuthUrl, ...) │
│     │   └─ skipBrowserOpen: true (不自动打开浏览器)            │
│     │                                                            │
│     └─ 后台链式操作 (void oauthPromise.then(...))              │
│         ├─ clearMcpAuthCache()                                 │
│         ├─ reconnectMcpServerImpl(name, config)                │
│         └─ setAppState() 更新 tools/clients/commands           │
│                                                                │
│  4. 返回结果                                                   │
│     ├─ 获得 authUrl → 返回 {status: 'auth_url', authUrl, msg}  │
│     ├─ 静默完成 → 返回 {status: 'auth_url', message}           │
│     └─ 异常 → 返回 {status: 'error', message}                  │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

#### 3.2.2 后台状态更新机制

```typescript
// OAuth 完成后的状态更新逻辑 (McpAuthTool.ts:137-161)
void oauthPromise
  .then(async () => {
    clearMcpAuthCache()
    const result = await reconnectMcpServerImpl(serverName, config)
    const prefix = getMcpPrefix(serverName)
    setAppState(prev => ({
      ...prev,
      mcp: {
        ...prev.mcp,
        clients: prev.mcp.clients.map(c =>
          c.name === serverName ? result.client : c
        ),
        tools: [
          ...reject(prev.mcp.tools, t => t.name?.startsWith(prefix)),
          ...result.tools
        ],
        commands: [
          ...reject(prev.mcp.commands, c => c.name?.startsWith(prefix)),
          ...result.commands
        ],
        resources: result.resources
          ? { ...prev.mcp.resources, [serverName]: result.resources }
          : prev.mcp.resources
      }
    }))
  })
```

关键操作：
1. **清除认证缓存** - 允许后续连接尝试
2. **重新连接服务器** - 获取新的 client、tools、commands、resources
3. **前缀匹配替换** - `mcp__<server>__*` 匹配所有该服务器的工具，包括 authenticate 伪工具
4. **原子状态更新** - 一次性更新 clients、tools、commands、resources

### 3.3 协议与标准

#### 3.3.1 OAuth 2.0 + PKCE 流程

`performMCPOAuthFlow` 实现了完整的 OAuth 2.0 授权码流程：

1. **发现阶段** - RFC 9728 → RFC 8414 元数据发现
2. **客户端注册** - 动态客户端注册 (DCR) 或 CIMD (Client ID Metadata Document)
3. **授权请求** - PKCE (Proof Key for Code Exchange) 扩展
4. **回调监听** - 本地 HTTP 服务器监听 `127.0.0.1:<port>/callback`
5. **令牌交换** - 授权码换 access_token + refresh_token

#### 3.3.2 跨应用认证 (XAA)

当 `serverConfig.oauth.xaa === true` 时：
- 使用 `performMCPXaaAuth()` 替代标准 OAuth 流程
- 通过 IdP 缓存的 id_token 进行 RFC 8693 Token Exchange
- 无需浏览器交互（如果 id_token 有效）

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件路径 | 职责 |
|----------|------|
| `src/tools/McpAuthTool/McpAuthTool.ts` | **主文件**，定义 `createMcpAuthTool` 函数 |
| `src/services/mcp/auth.ts` | OAuth 实现，`performMCPOAuthFlow`、`ClaudeAuthProvider` |
| `src/services/mcp/client.ts` | MCP 客户端管理，`reconnectMcpServerImpl`、连接逻辑 |
| `src/services/mcp/types.ts` | 类型定义，`McpSSEServerConfig`、`McpHTTPServerConfig` |
| `src/services/mcp/mcpStringUtils.ts` | 工具名称解析和构建函数 |

### 4.2 调用链

#### 4.2.1 创建路径

```
getMcpToolsCommandsAndResources (client.ts:2226)
  └─ processServer (client.ts:2282)
       ├─ isMcpAuthCached(name) → true
       │    └─ onConnectionAttempt({
       │         client: {name, type: 'needs-auth', config},
       │         tools: [createMcpAuthTool(name, config)],  ← 创建点
       │         commands: []
       │       })
       │
       └─ connectToServer() → UnauthorizedError
            └─ handleRemoteAuthFailure()
                 └─ 返回 {type: 'needs-auth', ...}
                      └─ onConnectionAttempt({
                           tools: [createMcpAuthTool(name, config)]  ← 创建点
                         })
```

#### 4.2.2 调用路径

```
Model 调用 mcp__<server>__authenticate
  └─ McpAuthTool.call() (McpAuthTool.ts:85)
       ├─ performMCPOAuthFlow() (auth.ts:847)
       │    ├─ XAA 路径: performMCPXaaAuth() (auth.ts:664)
       │    └─ 标准路径: SDK auth() + 回调服务器
       │
       └─ oauthPromise.then() 后台链
            ├─ clearMcpAuthCache() (client.ts:311)
            ├─ reconnectMcpServerImpl() (client.ts:2137)
            │    ├─ clearServerCache()
            │    ├─ connectToServer()
            │    └─ fetchToolsForClient() / fetchCommandsForClient()
            └─ setAppState() 更新
```

### 4.3 关键代码片段

#### 4.3.1 工具定义 (McpAuthTool.ts:62-84)

```typescript
return {
  name: buildMcpToolName(serverName, 'authenticate'),
  isMcp: true,
  mcpInfo: { serverName, toolName: 'authenticate' },
  isEnabled: () => true,
  isConcurrencySafe: () => false,
  isReadOnly: () => false,
  // ... 其他 Tool 接口实现
}
```

#### 4.3.2 权限检查 (McpAuthTool.ts:82-84)

```typescript
async checkPermissions(input): Promise<PermissionDecision> {
  return { behavior: 'allow', updatedInput: input }
}
```

认证工具始终允许执行，不经过权限系统拦截。

---

## 5. 依赖与外部交互

### 5.1 依赖模块

| 模块 | 用途 |
|------|------|
| `lodash-es/reject` | 从数组中排除匹配前缀的工具 |
| `zod/v4` | 输入验证（空对象 schema） |
| `@modelcontextprotocol/sdk` | MCP 协议类型和 OAuth 实现 |

### 5.2 服务依赖

```typescript
// auth.ts 中的 OAuth 实现
import { performMCPOAuthFlow } from '../../services/mcp/auth.js'

// client.ts 中的连接管理
import {
  clearMcpAuthCache,
  reconnectMcpServerImpl,
} from '../../services/mcp/client.js'

// 工具名称构建
import {
  buildMcpToolName,
  getMcpPrefix,
} from '../../services/mcp/mcpStringUtils.js'

// 类型定义
import type {
  McpHTTPServerConfig,
  McpSSEServerConfig,
  ScopedMcpServerConfig,
} from '../../services/mcp/types.js'
```

### 5.3 外部系统交互

| 系统 | 交互方式 | 目的 |
|------|----------|------|
| **OAuth 授权服务器** | HTTP (RFC 8414/9728) | 元数据发现、令牌端点 |
| **浏览器** | `openBrowser()` 或 URL 返回 | 用户授权交互 |
| **本地回调服务器** | `createServer()` @ 127.0.0.1 | 接收授权码回调 |
| **安全存储** | `getSecureStorage()` | 存取 OAuth tokens |
| **AppState** | `setAppState()` | 更新 UI 状态 |

### 5.4 缓存机制

```typescript
// client.ts:257-316
const MCP_AUTH_CACHE_TTL_MS = 15 * 60 * 1000  // 15 分钟

type McpAuthCacheData = Record<string, { timestamp: number }>

// 缓存写入 (串行化防止竞态)
let writeChain = Promise.resolve()
function setMcpAuthCacheEntry(serverId: string): void {
  writeChain = writeChain.then(async () => {
    // 读取 → 修改 → 写入文件
  })
}

// 缓存清除
export function clearMcpAuthCache(): void {
  authCachePromise = null
  void unlink(getMcpAuthCachePath()).catch(() => {})
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 竞态条件

| 风险点 | 描述 | 缓解措施 |
|--------|------|----------|
| **OAuth 回调竞态** | 用户可能多次点击授权 URL | Promise.race 处理，authUrlPromise 只 resolve 一次 |
| **状态更新竞态** | 多个服务器同时完成认证 | setAppState 使用函数式更新，基于 prev state |
| **缓存写入竞态** | 多个 401 同时触发缓存写入 | `writeChain` 串行化写入队列 |
| **Token 刷新竞态** | 多进程同时刷新同一 token | `lockfile` 文件锁 (auth.ts:2096-2174) |

#### 6.1.2 安全风险

| 风险点 | 描述 | 缓解措施 |
|--------|------|----------|
| **CSRF 攻击** | OAuth state 参数被篡改 | 随机生成 state，回调时严格校验 |
| **XSS 注入** | OAuth 错误消息包含恶意脚本 | `xss()` 库对错误消息进行转义 |
| **敏感信息泄露** | URL 中包含 code_challenge、state | `redactSensitiveUrlParams()` 脱敏日志 |
| **中间人攻击** | 元数据发现使用 HTTP | 强制 `authServerMetadataUrl` 必须是 `https://` |

#### 6.1.3 可靠性风险

| 风险点 | 描述 | 缓解措施 |
|--------|------|----------|
| **回调端口占用** | 默认端口被其他进程占用 | `findAvailablePort()` 动态寻找可用端口 |
| **Keychain 溢出** | 元数据过大导致 macOS keychain 损坏 | 只存储 URL，不存储完整元数据 (auth.ts:2007-2034) |
| **静默认证失败** | XAA 流程失败无用户反馈 | 详细日志记录，错误消息返回给模型 |

### 6.2 边界情况

#### 6.2.1 传输类型边界

```typescript
// claudeai-proxy 不支持从此工具认证
if (config.type === 'claudeai-proxy') {
  return {
    data: {
      status: 'unsupported' as const,
      message: `This is a claude.ai MCP connector. Ask the user to run /mcp...`
    }
  }
}

// stdio 传输理论上不会到达此处（401 只发生在 HTTP 传输）
if (config.type !== 'sse' && config.type !== 'http') {
  return {
    data: {
      status: 'unsupported' as const,
      message: `Server "${serverName}" uses ${transport} transport which does not support OAuth...`
    }
  }
}
```

#### 6.2.2 OAuth 流程边界

| 场景 | 行为 |
|------|------|
| 用户取消授权 | `AuthenticationCancelledError`，工具返回 error 状态 |
| 5 分钟超时 | 回调服务器自动关闭，返回 timeout 错误 |
| 端口被占用 | 返回 `port_unavailable` 错误，提示用户检查进程 |
| State 不匹配 | 返回 `state_mismatch` 错误，提示可能的 CSRF 攻击 |
| 静默认证成功 | 某些 XAA 配置下无需浏览器，直接完成认证 |

### 6.3 改进建议

#### 6.3.1 可观测性

1. **增加结构化日志**
   ```typescript
   // 当前: 分散的 logMCPDebug 调用
   // 建议: 统一的事件日志，包含 flowAttemptId 全程传递
   logEvent('tengu_mcp_auth_tool_invoked', { serverName, transportType, ... })
   ```

2. **认证流程追踪**
   - 当前 `flowAttemptId` 只在标准 OAuth 流程中使用
   - 建议扩展到 XAA 流程，并关联到后续的 `reconnectMcpServerImpl` 调用

#### 6.3.2 用户体验

1. **进度反馈**
   - 当前: OAuth 流程在后台运行，用户只看到 "等待回调"
   - 建议: 通过 `onProgress` 回调暴露关键步骤（发现元数据、打开浏览器、收到回调等）

2. **重试机制**
   - 当前: OAuth 失败需要用户重新调用工具
   - 建议: 对 transient 错误（网络超时）提供自动重试选项

#### 6.3.3 代码质量

1. **错误分类细化**
   ```typescript
   // 当前: 简单的字符串匹配判断错误原因
   // 建议: 使用错误码枚举，便于程序化处理和国际化
   enum OAuthFlowErrorCode {
     CANCELLED = 'cancelled',
     TIMEOUT = 'timeout',
     NETWORK_ERROR = 'network_error',
     // ...
   }
   ```

2. **类型安全**
   - `McpAuthTool` 的 `call` 方法返回 `Promise<ToolResult<McpAuthOutput>>`
   - 建议: 确保所有分支都正确返回，避免隐式 `undefined`

#### 6.3.4 架构优化

1. **解耦 OAuth 与 UI**
   - 当前: `performMCPOAuthFlow` 直接处理浏览器打开
   - 建议: 注入 `BrowserOpener` 接口，便于测试和 Headless 环境

2. **状态机建模**
   - 当前: 分散的状态检查（`isMcpAuthCached`、`hasMcpDiscoveryButNoToken` 等）
   - 建议: 明确的状态机（pending → discovering → authorizing → connected/failed）

---

## 7. 附录

### 7.1 相关配置环境变量

| 变量 | 用途 | 默认值 |
|------|------|--------|
| `MCP_TOOL_TIMEOUT` | MCP 工具调用超时 | 100_000_000ms (~27.8h) |
| `MCP_TIMEOUT` | MCP 连接超时 | 30000ms |
| `MCP_SERVER_CONNECTION_BATCH_SIZE` | 本地服务器并发连接数 | 3 |
| `MCP_REMOTE_SERVER_CONNECTION_BATCH_SIZE` | 远程服务器并发连接数 | 20 |
| `MCP_OAUTH_CLIENT_METADATA_URL` | CIMD 覆盖 URL | - |
| `CLAUDE_CODE_ENABLE_XAA` | 启用 XAA 认证 | undefined |

### 7.2 文件位置汇总

```
src/
├── tools/
│   └── McpAuthTool/
│       └── McpAuthTool.ts          # 本研究目标文件
├── services/
│   └── mcp/
│       ├── auth.ts                 # OAuth 核心实现
│       ├── client.ts               # 连接管理和工具获取
│       ├── types.ts                # 类型定义
│       ├── mcpStringUtils.ts       # 工具名称处理
│       └── useManageMCPConnections.ts  # React Hook 状态管理
└── Tool.ts                         # Tool 接口定义
```
