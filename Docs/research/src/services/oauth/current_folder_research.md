# OAuth Service 深度研究文档

> 研究范围：`src/services/oauth/` 目录及其上下文依赖
> 
> 研究执行器：kimi (k2p5)
> 
> 研究日期：2026-04-01

---

## 1. 场景与职责

### 1.1 定位

OAuth Service 是 Claude Code CLI 的核心身份认证模块，负责处理与 Anthropic 平台（Claude.ai 和 Anthropic Console）的 OAuth 2.0 授权流程。它是整个应用访问 Anthropic API 的**唯一身份认证入口**。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **OAuth 2.0 授权流程** | 实现 Authorization Code Flow with PKCE，支持自动（浏览器回调）和手动（复制粘贴授权码）两种模式 |
| **Token 生命周期管理** | 负责 Access Token 和 Refresh Token 的获取、刷新、存储和失效处理 |
| **用户身份识别** | 获取用户订阅类型（Pro/Max/Team/Enterprise）、组织信息、权限角色等 |
| **API Key 创建** | 为 Console 用户创建和管理 API Key |
| **多环境支持** | 支持 Production、Staging、Local 三种 OAuth 环境配置 |
| **安全存储集成** | 与系统密钥链（macOS Keychain）或加密文件存储集成，安全保存凭证 |

### 1.3 业务场景

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          OAuth 业务场景                                  │
├─────────────────────────────────────────────────────────────────────────┤
│ 1. 首次登录 (claude auth login)                                         │
│    - 用户选择 Claude.ai 订阅账号 或 Console API 账号                     │
│    - 浏览器打开授权页面，用户完成授权                                    │
│    - CLI 获取 Access Token + Refresh Token                              │
│                                                                         │
│ 2. Token 自动刷新                                                        │
│    - Access Token 过期前自动刷新（默认 8 小时有效期）                     │
│    - 使用 Refresh Token 获取新的 Access Token                           │
│    - 支持并发请求的 Token 刷新去重（in-flight dedup）                    │
│                                                                         │
│ 3. 401 错误恢复                                                          │
│    - 服务端返回 401 时触发强制刷新                                       │
│    - 检查是否其他进程已刷新 Token（cross-process staleness detection）   │
│    - 使用文件锁防止多进程竞争刷新                                        │
│                                                                         │
│ 4. Setup Token 模式 (claude setup-token)                                │
│    - 创建长期有效的 Inference-only Token（1年有效期）                    │
│    - 用于 CI/CD 或自动化场景                                             │
│                                                                         │
│ 5. 环境变量注入                                                          │
│    - 支持 CLAUDE_CODE_OAUTH_TOKEN 环境变量直接注入                       │
│    - 支持文件描述符传递 Token（用于 CCR/Claude Desktop 集成）            │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 功能清单

| 功能点 | 目的 | 关键文件 |
|--------|------|----------|
| **OAuth 2.0 授权流程** | 获取用户授权并交换 Access Token | `index.ts`, `auth-code-listener.ts` |
| **PKCE 实现** | 防止授权码拦截攻击 | `crypto.ts` |
| **Token 刷新** | 在 Access Token 过期前自动刷新 | `client.ts` |
| **用户资料获取** | 获取用户订阅类型、组织信息等 | `client.ts`, `getOauthProfile.ts` |
| **角色权限获取** | 获取用户在组织中的角色 | `client.ts` |
| **API Key 创建** | 为 Console 用户创建 API Key | `client.ts` |
| **多环境配置** | 支持 Prod/Staging/Local 环境切换 | `../constants/oauth.ts` |
| **安全存储** | Token 的安全持久化存储 | `../utils/auth.ts` |

### 2.2 双模式登录设计

```
┌─────────────────────────────────────────────────────────────────┐
│                     登录方式选择                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────┐      ┌─────────────────────────────┐  │
│  │  Claude.ai 订阅     │      │  Anthropic Console          │  │
│  │  (Pro/Max/Team/     │      │  (API Usage Billing)        │  │
│  │   Enterprise)       │      │                             │  │
│  └──────────┬──────────┘      └──────────────┬──────────────┘  │
│             │                                 │                 │
│             ▼                                 ▼                 │
│  ┌─────────────────────┐      ┌─────────────────────────────┐  │
│  │ Scopes:             │      │ Scopes:                     │  │
│  │ - user:profile      │      │ - org:create_api_key        │  │
│  │ - user:inference    │      │ - user:profile              │  │
│  │ - user:sessions:cc  │      │                             │  │
│  │ - user:mcp_servers  │      │ Flow:                       │  │
│  │ - user:file_upload  │      │ 1. OAuth 授权               │  │
│  │                     │      │ 2. 创建 API Key             │  │
│  │ Flow:               │      │ 3. 使用 API Key 调用 API    │  │
│  │ 1. OAuth 授权       │      │                             │  │
│  │ 2. 直接使用 OAuth   │      │                             │  │
│  │    Token 调用 API   │      │                             │  │
│  └─────────────────────┘      └─────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. 具体技术实现

### 3.1 核心数据结构

基于代码分析，OAuth Service 涉及以下关键类型（定义在 `./types.js`，编译时生成）：

```typescript
// OAuth Token 响应结构
interface OAuthTokenExchangeResponse {
  access_token: string
  refresh_token: string
  expires_in: number
  scope: string
  account?: {
    uuid: string
    email_address: string
  }
  organization?: {
    uuid: string
  }
}

// 内部使用的 Token 结构
interface OAuthTokens {
  accessToken: string
  refreshToken: string | null
  expiresAt: number | null
  scopes: string[]
  subscriptionType: SubscriptionType | null
  rateLimitTier: RateLimitTier | null
  profile?: OAuthProfileResponse
  tokenAccount?: {
    uuid: string
    emailAddress: string
    organizationUuid?: string
  }
}

// 用户资料响应
interface OAuthProfileResponse {
  account: {
    uuid: string
    email: string
    display_name?: string
    created_at?: string
  }
  organization: {
    uuid: string
    organization_type: 'claude_max' | 'claude_pro' | 'claude_enterprise' | 'claude_team'
    rate_limit_tier?: string
    has_extra_usage_enabled?: boolean
    billing_type?: BillingType
    subscription_created_at?: string
  }
}

// 订阅类型
type SubscriptionType = 'max' | 'pro' | 'team' | 'enterprise'

// 限制等级
type RateLimitTier = string // e.g., 'default_claude_max_5x'

// 计费类型
type BillingType = 'stripe_subscription' | 'stripe_subscription_contracted' | 
                   'apple_subscription' | 'google_play_subscription'

// 用户角色响应
interface UserRolesResponse {
  organization_role: string | null
  workspace_role: string | null
  organization_name: string | null
}
```

### 3.2 关键流程

#### 3.2.1 OAuth 授权流程（自动模式）

```
┌──────────┐     ┌─────────────────┐     ┌──────────────────┐
│  用户    │────▶│  OAuthService   │────▶│ AuthCodeListener │
└──────────┘     └─────────────────┘     └──────────────────┘
                        │                         │
                        │ 1. generate code_verifier│
                        │ 2. generate code_challenge (S256)
                        │ 3. generate state        │
                        │                         │
                        ▼                         │
               ┌─────────────────┐               │
               │ 构建授权 URL     │               │
               │ - client_id     │               │
               │ - redirect_uri  │               │
               │ - code_challenge│               │
               │ - state         │               │
               │ - scope         │               │
               └────────┬────────┘               │
                        │                        │
                        ▼                        ▼
               ┌─────────────────┐      ┌──────────────┐
               │  打开浏览器      │      │ 启动本地服务  │
               │  (openBrowser)  │      │ localhost:0  │
               └────────┬────────┘      │ (OS分配端口)  │
                        │               └──────────────┘
                        │                      │
                        ▼                      ▼
               ┌──────────────────────────────────────┐
               │         Anthropic OAuth 服务器        │
               │  platform.claude.com/oauth/authorize │
               └──────────────────────────────────────┘
                               │
                               │ 用户授权后重定向
                               ▼
               ┌──────────────────────────────────────┐
               │   http://localhost:{port}/callback   │
               │   ?code=AUTH_CODE&state=STATE        │
               └──────────────────────────────────────┘
                               │
                               ▼
               ┌──────────────────────────────────────┐
               │      AuthCodeListener 捕获回调        │
               │  - 验证 state 参数（CSRF 防护）        │
               │  - 提取 authorization_code            │
               └──────────────────────────────────────┘
                               │
                               ▼
               ┌──────────────────────────────────────┐
               │      exchangeCodeForTokens()          │
               │  POST /v1/oauth/token                 │
               │  - grant_type=authorization_code      │
               │  - code_verifier (PKCE)               │
               └──────────────────────────────────────┘
                               │
                               ▼
               ┌──────────────────────────────────────┐
               │      fetchProfileInfo()               │
               │  GET /api/oauth/profile               │
               │  获取订阅类型、组织信息等              │
               └──────────────────────────────────────┘
```

#### 3.2.2 Token 刷新流程

```
┌─────────────────────────────────────────────────────────────────┐
│                     Token 刷新流程                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  触发条件：                                                       │
│  1. Access Token 即将过期（默认提前 5 分钟）                      │
│  2. API 返回 401 Unauthorized                                    │
│  3. 手动调用 checkAndRefreshOAuthTokenIfNeeded()                 │
│                                                                 │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  checkAndRefreshOAuthTokenIfNeeded()                      │  │
│  │  位于: src/utils/auth.ts                                  │  │
│  └──────────────────────┬────────────────────────────────────┘  │
│                         │                                       │
│                         ▼                                       │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  1. 检查 Token 是否已过期（带 5 分钟缓冲）                  │  │
│  │     isOAuthTokenExpired(expiresAt)                        │  │
│  └──────────────────────┬────────────────────────────────────┘  │
│                         │                                       │
│                         ▼                                       │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  2. 获取文件锁（防止多进程竞争刷新）                        │  │
│  │     lockfile.lock(claudeDir)                              │  │
│  └──────────────────────┬────────────────────────────────────┘  │
│                         │                                       │
│                         ▼                                       │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  3. 双重检查（获取锁后再次确认 Token 仍过期）               │  │
│  │     （解决竞态条件）                                       │  │
│  └──────────────────────┬────────────────────────────────────┘  │
│                         │                                       │
│                         ▼                                       │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  4. 调用 refreshOAuthToken()                              │  │
│  │     位于: src/services/oauth/client.ts                    │  │
│  │                                                           │  │
│  │     POST /v1/oauth/token                                  │  │
│  │     grant_type=refresh_token                              │  │
│  │     refresh_token=xxx                                     │  │
│  │     scope=user:profile user:inference ...                 │  │
│  └──────────────────────┬────────────────────────────────────┘  │
│                         │                                       │
│                         ▼                                       │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  5. 保存新 Token 到安全存储                                 │  │
│  │     saveOAuthTokensIfNeeded(tokens)                       │  │
│  │     - macOS: Keychain                                     │  │
│  │     - Others: 加密文件 (~/.claude/.credentials.json)      │  │
│  └──────────────────────┬────────────────────────────────────┘  │
│                         │                                       │
│                         ▼                                       │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  6. 清除缓存，释放文件锁                                    │  │
│  │     getClaudeAIOAuthTokens.cache.clear()                  │  │
│  │     lockfile.release()                                    │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

#### 3.2.3 401 错误恢复流程

```
┌─────────────────────────────────────────────────────────────────┐
│                    401 错误恢复流程                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  API 请求返回 401                                               │
│       │                                                         │
│       ▼                                                         │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  handleOAuth401Error(failedAccessToken)                   │  │
│  │  位于: src/utils/auth.ts                                  │  │
│  └──────────────────────┬────────────────────────────────────┘  │
│                         │                                       │
│                         ▼                                       │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  1. In-flight dedup（相同失败 Token 的去重）               │  │
│  │     pending401Handlers Map 检查                           │  │
│  └──────────────────────┬────────────────────────────────────┘  │
│                         │                                       │
│                         ▼                                       │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  2. 清除内存缓存，重新读取安全存储                          │  │
│  │     clearOAuthTokenCache()                                │  │
│  │     getClaudeAIOAuthTokensAsync()                         │  │
│  └──────────────────────┬────────────────────────────────────┘  │
│                         │                                       │
│                         ▼                                       │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  3. 检查安全存储中的 Token 是否与失败 Token 不同           │  │
│  │     （其他进程已刷新）                                      │  │
│  │                                                           │  │
│  │     是: 使用新 Token 重试请求 ✓                           │  │
│  │     否: 继续下一步                                        │  │
│  └──────────────────────┬────────────────────────────────────┘  │
│                         │                                       │
│                         ▼                                       │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  4. 强制刷新 Token（跳过本地过期检查）                      │  │
│  │     checkAndRefreshOAuthTokenIfNeeded(0, true)            │  │
│  └──────────────────────┬────────────────────────────────────┘  │
│                         │                                       │
│                         ▼                                       │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  5. 返回结果                                               │  │
│  │     true:  刷新成功，使用新 Token 重试请求 ✓               │  │
│  │     false: 刷新失败，需要重新登录 ✗                        │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 3.3 PKCE 实现

```typescript
// crypto.ts - PKCE 实现

import { createHash, randomBytes } from 'crypto'

// Base64URL 编码（无填充）
function base64URLEncode(buffer: Buffer): string {
  return buffer
    .toString('base64')
    .replace(/\+/g, '-')
    .replace(/\//g, '_')
    .replace(/=/g, '')
}

// 生成 code_verifier (随机 32 字节)
export function generateCodeVerifier(): string {
  return base64URLEncode(randomBytes(32))
}

// 生成 code_challenge (SHA256 哈希)
export function generateCodeChallenge(verifier: string): string {
  const hash = createHash('sha256')
  hash.update(verifier)
  return base64URLEncode(hash.digest())
}

// 生成 state 参数（CSRF 防护）
export function generateState(): string {
  return base64URLEncode(randomBytes(32))
}
```

### 3.4 AuthCodeListener 实现

```typescript
// auth-code-listener.ts - 本地回调监听

export class AuthCodeListener {
  private localServer: Server
  private port: number = 0
  private promiseResolver: ((code: string) => void) | null = null
  private promiseRejecter: ((error: Error) => void) | null = null
  private expectedState: string | null = null
  private pendingResponse: ServerResponse | null = null

  // 启动本地服务器，监听 OS 分配的端口
  async start(port?: number): Promise<number> {
    return new Promise((resolve, reject) => {
      this.localServer.once('error', err => {
        reject(new Error(`Failed to start OAuth callback server: ${err.message}`))
      })

      // 使用 port 0 让 OS 分配可用端口
      this.localServer.listen(port ?? 0, 'localhost', () => {
        const address = this.localServer.address() as AddressInfo
        this.port = address.port
        resolve(this.port)
      })
    })
  }

  // 等待授权回调
  async waitForAuthorization(state: string, onReady: () => Promise<void>): Promise<string> {
    return new Promise<string>((resolve, reject) => {
      this.promiseResolver = resolve
      this.promiseRejecter = reject
      this.expectedState = state
      this.startLocalListener(onReady)
    })
  }

  // 处理回调请求
  private handleRedirect(req: IncomingMessage, res: ServerResponse): void {
    const parsedUrl = new URL(req.url || '', `http://${req.headers.host || 'localhost'}`)
    
    if (parsedUrl.pathname !== this.callbackPath) {
      res.writeHead(404)
      res.end()
      return
    }

    const authCode = parsedUrl.searchParams.get('code') ?? undefined
    const state = parsedUrl.searchParams.get('state') ?? undefined

    this.validateAndRespond(authCode, state, res)
  }

  // 验证 state 参数（CSRF 防护）
  private validateAndRespond(authCode: string | undefined, state: string | undefined, res: ServerResponse): void {
    if (!authCode) {
      res.writeHead(400)
      res.end('Authorization code not found')
      this.reject(new Error('No authorization code received'))
      return
    }

    if (state !== this.expectedState) {
      res.writeHead(400)
      res.end('Invalid state parameter')
      this.reject(new Error('Invalid state parameter'))
      return
    }

    // 保存响应对象，用于后续重定向
    this.pendingResponse = res
    this.resolve(authCode)
  }

  // 成功时重定向浏览器到成功页面
  handleSuccessRedirect(scopes: string[]): void {
    if (!this.pendingResponse) return

    const successUrl = shouldUseClaudeAIAuth(scopes)
      ? getOauthConfig().CLAUDEAI_SUCCESS_URL
      : getOauthConfig().CONSOLE_SUCCESS_URL

    this.pendingResponse.writeHead(302, { Location: successUrl })
    this.pendingResponse.end()
    this.pendingResponse = null
  }
}
```

### 3.5 OAuth 配置

```typescript
// constants/oauth.ts - 多环境配置

type OauthConfig = {
  BASE_API_URL: string
  CONSOLE_AUTHORIZE_URL: string
  CLAUDE_AI_AUTHORIZE_URL: string
  CLAUDE_AI_ORIGIN: string
  TOKEN_URL: string
  API_KEY_URL: string
  ROLES_URL: string
  CONSOLE_SUCCESS_URL: string
  CLAUDEAI_SUCCESS_URL: string
  MANUAL_REDIRECT_URL: string
  CLIENT_ID: string
  OAUTH_FILE_SUFFIX: string
  MCP_PROXY_URL: string
  MCP_PROXY_PATH: string
}

// Production 配置
const PROD_OAUTH_CONFIG = {
  BASE_API_URL: 'https://api.anthropic.com',
  CONSOLE_AUTHORIZE_URL: 'https://platform.claude.com/oauth/authorize',
  CLAUDE_AI_AUTHORIZE_URL: 'https://claude.com/cai/oauth/authorize',
  CLAUDE_AI_ORIGIN: 'https://claude.ai',
  TOKEN_URL: 'https://platform.claude.com/v1/oauth/token',
  API_KEY_URL: 'https://api.anthropic.com/api/oauth/claude_cli/create_api_key',
  ROLES_URL: 'https://api.anthropic.com/api/oauth/claude_cli/roles',
  CONSOLE_SUCCESS_URL: 'https://platform.claude.com/buy_credits?returnUrl=/oauth/code/success%3Fapp%3Dclaude-code',
  CLAUDEAI_SUCCESS_URL: 'https://platform.claude.com/oauth/code/success?app=claude-code',
  MANUAL_REDIRECT_URL: 'https://platform.claude.com/oauth/code/callback',
  CLIENT_ID: '9d1c250a-e61b-44d9-88ed-5944d1962f5e',
  OAUTH_FILE_SUFFIX: '',
  MCP_PROXY_URL: 'https://mcp-proxy.anthropic.com',
  MCP_PROXY_PATH: '/v1/mcp/{server_id}',
}

// 环境切换逻辑
function getOauthConfigType(): 'prod' | 'staging' | 'local' {
  if (process.env.USER_TYPE === 'ant') {
    if (isEnvTruthy(process.env.USE_LOCAL_OAUTH)) return 'local'
    if (isEnvTruthy(process.env.USE_STAGING_OAUTH)) return 'staging'
  }
  return 'prod'
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件结构

```
src/services/oauth/
├── index.ts              # OAuthService 主类，封装完整 OAuth 流程
├── client.ts             # OAuth HTTP 客户端，Token 交换/刷新/资料获取
├── auth-code-listener.ts # 本地 HTTP 服务器，捕获浏览器回调
├── crypto.ts             # PKCE 实现（code_verifier/challenge 生成）
└── getOauthProfile.ts    # 用户资料获取（通过 API Key 或 OAuth Token）

src/constants/oauth.ts    # OAuth 配置（多环境 URL、Scopes、Client ID）

src/utils/auth.ts         # Token 存储/读取/刷新管理（安全存储集成）
```

### 4.2 关键调用链

#### 登录流程调用链

```
cli/handlers/auth.ts:authLogin()
    └── services/oauth/index.ts:OAuthService.startOAuthFlow()
        ├── services/oauth/auth-code-listener.ts:AuthCodeListener.start()
        ├── services/oauth/crypto.ts:generateCodeVerifier()
        ├── services/oauth/crypto.ts:generateCodeChallenge()
        ├── services/oauth/client.ts:buildAuthUrl()
        ├── utils/browser.ts:openBrowser()
        ├── services/oauth/auth-code-listener.ts:AuthCodeListener.waitForAuthorization()
        ├── services/oauth/client.ts:exchangeCodeForTokens()
        │   └── POST {TOKEN_URL}
        ├── services/oauth/client.ts:fetchProfileInfo()
        │   └── GET /api/oauth/profile
        └── services/oauth/auth-code-listener.ts:handleSuccessRedirect()

cli/handlers/auth.ts:installOAuthTokens()
    ├── commands/logout/logout.tsx:performLogout()  // 清除旧凭证
    ├── services/oauth/client.ts:fetchAndStoreUserRoles()
    │   └── GET /api/oauth/claude_cli/roles
    ├── utils/auth.ts:saveOAuthTokensIfNeeded()
    │   └── utils/secureStorage/index.ts:getSecureStorage().update()
    └── services/api/firstTokenDate.ts:fetchAndStoreClaudeCodeFirstTokenDate()
```

#### Token 刷新调用链

```
services/api/client.ts:getAnthropicClient()
    └── utils/auth.ts:checkAndRefreshOAuthTokenIfNeeded()
        ├── utils/auth.ts:getClaudeAIOAuthTokens()  // 检查过期
        ├── utils/lockfile.ts:lockfile.lock()       // 获取文件锁
        ├── services/oauth/client.ts:refreshOAuthToken()
        │   └── POST {TOKEN_URL} (grant_type=refresh_token)
        ├── utils/auth.ts:saveOAuthTokensIfNeeded()
        └── utils/lockfile.ts:release()             // 释放文件锁
```

#### 401 恢复调用链

```
services/api/errors.ts 或各 API 调用处
    └── utils/auth.ts:handleOAuth401Error()
        ├── utils/auth.ts:clearOAuthTokenCache()
        ├── utils/auth.ts:getClaudeAIOAuthTokensAsync()  // 重新读取
        └── utils/auth.ts:checkAndRefreshOAuthTokenIfNeeded(0, true)  // 强制刷新
```

### 4.3 外部依赖接口

| 接口 | 方法 | 用途 | 文件 |
|------|------|------|------|
| `/v1/oauth/token` | POST | 交换授权码/刷新 Token | `client.ts` |
| `/api/oauth/profile` | GET | 获取用户资料 | `getOauthProfile.ts` |
| `/api/oauth/claude_cli/create_api_key` | POST | 创建 API Key | `client.ts` |
| `/api/oauth/claude_cli/roles` | GET | 获取用户角色 | `client.ts` |
| `/api/claude_cli_profile` | GET | 通过 API Key 获取资料 | `getOauthProfile.ts` |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
┌─────────────────────────────────────────────────────────────────┐
│                     OAuth Service 内部依赖                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────────┐                                          │
│  │ services/oauth   │                                          │
│  └────────┬─────────┘                                          │
│           │                                                     │
│     ┌─────┴─────┬──────────────┬──────────────┐                │
│     │           │              │              │                │
│     ▼           ▼              ▼              ▼                │
│  ┌──────┐  ┌────────┐    ┌──────────┐   ┌──────────┐          │
│  │constants│  │utils/  │    │services/ │   │commands/ │          │
│  │/oauth.ts│  │auth.ts │    │api/      │   │logout/   │          │
│  └──────┘  └────────┘    └──────────┘   └──────────┘          │
│                 │              │                                │
│     ┌───────────┼───────────┐  │                                │
│     │           │           │  │                                │
│     ▼           ▼           ▼  ▼                                │
│  ┌────────┐ ┌────────┐ ┌──────────┐                            │
│  │secureSt│ │config.ts│ │lockfile.ts│                            │
│  │orage/  │ │        │ │          │                            │
│  └────────┘ └────────┘ └──────────┘                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 5.2 外部依赖

| 依赖 | 用途 | 类型 |
|------|------|------|
| `axios` | HTTP 请求（Token 交换、API 调用） | npm 包 |
| `crypto` (Node.js) | PKCE 哈希计算、随机数生成 | 内置模块 |
| `http` (Node.js) | 本地回调服务器 | 内置模块 |
| `keychain` (macOS) | 安全存储 OAuth Token | 系统服务 |
| 浏览器 | 用户授权页面 | 外部应用 |

### 5.3 环境变量依赖

| 环境变量 | 用途 | 定义位置 |
|----------|------|----------|
| `CLAUDE_CODE_OAUTH_TOKEN` | 直接注入 OAuth Token | `utils/auth.ts` |
| `CLAUDE_CODE_OAUTH_TOKEN_FILE_DESCRIPTOR` | 通过文件描述符传递 Token | `utils/authFileDescriptor.ts` |
| `CLAUDE_CODE_OAUTH_REFRESH_TOKEN` | 使用 Refresh Token 直接登录 | `cli/handlers/auth.ts` |
| `CLAUDE_CODE_OAUTH_SCOPES` | 指定 Refresh Token 的 scopes | `cli/handlers/auth.ts` |
| `USE_STAGING_OAUTH` | 切换到 Staging 环境 | `constants/oauth.ts` |
| `USE_LOCAL_OAUTH` | 切换到 Local 环境 | `constants/oauth.ts` |
| `CLAUDE_CODE_CUSTOM_OAUTH_URL` | 自定义 OAuth 端点（FedStart） | `constants/oauth.ts` |
| `CLAUDE_CODE_OAUTH_CLIENT_ID` | 覆盖 Client ID | `constants/oauth.ts` |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全风险

| 风险 | 严重程度 | 说明 | 缓解措施 |
|------|----------|------|----------|
| **Token 泄露** | 高 | 内存中的 Access Token 可能被其他进程读取 | 使用安全存储，定期刷新 |
| **CSRF 攻击** | 中 | 未验证 state 参数可能导致 CSRF | `auth-code-listener.ts` 已验证 state |
| **授权码拦截** | 低 | 不使用 PKCE 时可能被拦截 | 已实现 PKCE S256 |
| **本地端口占用** | 低 | 自动模式依赖 localhost 端口 | 使用 OS 分配端口，冲突时回退手动模式 |
| **文件锁竞争** | 中 | 多进程同时刷新可能导致死锁 | 已实现 5 次重试和随机退避 |

#### 6.1.2 可靠性风险

| 风险 | 严重程度 | 说明 | 缓解措施 |
|------|----------|------|----------|
| **时钟偏差** | 中 | 客户端时钟偏差导致过早/过晚刷新 | 服务端 401 时强制刷新 |
| **跨进程 Token 失效** | 中 | 进程 A 刷新后，进程 B 仍使用旧 Token | 文件锁 + mtime 检查 |
| **网络抖动** | 低 | Token 刷新请求失败 | 已实现重试机制 |
| **密钥链访问失败** | 中 | macOS 密钥链访问被拒绝 | 回退到加密文件存储 |

### 6.2 边界条件

```
┌─────────────────────────────────────────────────────────────────┐
│                        边界条件处理                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│ 1. Token 过期边界                                                │
│    - 提前 5 分钟刷新（bufferTime = 5 * 60 * 1000）              │
│    - 服务端 401 时强制刷新，无视本地过期时间                      │
│                                                                 │
│ 2. 并发刷新边界                                                  │
│    - In-flight dedup: 相同 Token 的并发 401 只触发一次刷新       │
│    - 文件锁: 跨进程刷新串行化                                     │
│    - 锁等待超时: 最多 5 次重试，每次 1-2 秒随机退避               │
│                                                                 │
│ 3. 存储边界                                                      │
│    - 密钥链满: 回退到加密文件                                     │
│    - 磁盘满: 刷新成功但存储失败，下次启动重新登录                 │
│    - 文件损坏: 清除后重新登录                                     │
│                                                                 │
│ 4. 网络边界                                                      │
│    - 刷新超时: 15 秒（axios timeout）                            │
│    - SSL 错误: 提供可操作的错误提示（Zscaler 等企业代理）         │
│                                                                 │
│ 5. 授权流程边界                                                  │
│    - 浏览器未打开: 3 秒后显示手动复制 URL 提示                    │
│    - 用户取消授权: 返回 error 状态                                │
│    - 回调超时: 无超时，等待用户操作                               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 6.3 改进建议

#### 6.3.1 高优先级

1. **Token 刷新指标监控**
   - 当前：仅有基础日志事件（`tengu_oauth_token_refresh_success` 等）
   - 建议：增加刷新延迟分布、失败率、竞争条件发生次数等指标

2. **刷新风暴防护**
   - 当前：依赖文件锁和随机退避
   - 建议：增加指数退避 + jitter，避免大量进程同时重试

3. **Token 预刷新**
   - 当前：同步检查过期，可能阻塞 API 请求
   - 建议：后台定时器在过期前 10 分钟预刷新

#### 6.3.2 中优先级

4. **授权流程优化**
   - 当前：手动模式需要用户复制 `code#state` 格式
   - 建议：支持仅复制 code，state 自动匹配（降低用户错误）

5. **错误诊断增强**
   - 当前：SSL 错误有专门提示，其他错误信息较简略
   - 建议：增加网络诊断（ping 授权服务器、检测代理等）

6. **多账号支持**
   - 当前：仅支持单账号登录
   - 建议：支持多账号切换（如 GitHub CLI 的 `gh auth switch`）

#### 6.3.3 低优先级

7. **Token 加密增强**
   - 当前：依赖系统密钥链或文件权限
   - 建议：增加应用级加密密钥（派生自设备指纹）

8. **OAuth 2.1 支持**
   - 当前：OAuth 2.0 + PKCE
   - 建议：跟进 OAuth 2.1 规范（如 DPoP 等）

---

## 7. 附录

### 7.1 文件清单

| 文件路径 | 行数 | 职责 |
|----------|------|------|
| `src/services/oauth/index.ts` | 198 | OAuthService 主类 |
| `src/services/oauth/client.ts` | 566 | HTTP 客户端、Token 交换/刷新 |
| `src/services/oauth/auth-code-listener.ts` | 211 | 本地回调服务器 |
| `src/services/oauth/crypto.ts` | 23 | PKCE 实现 |
| `src/services/oauth/getOauthProfile.ts` | 53 | 用户资料获取 |
| `src/constants/oauth.ts` | 234 | 配置定义 |
| `src/utils/auth.ts` | 2000+ | Token 管理 |
| `src/cli/handlers/auth.ts` | 330 | 登录命令处理 |
| `src/components/ConsoleOAuthFlow.tsx` | 631 | 交互式登录 UI |
| `src/services/api/client.ts` | 400+ | API 客户端集成 |

### 7.2 关键函数清单

| 函数 | 位置 | 用途 |
|------|------|------|
| `OAuthService.startOAuthFlow()` | `index.ts:32` | 启动完整 OAuth 流程 |
| `exchangeCodeForTokens()` | `client.ts:107` | 交换授权码获取 Token |
| `refreshOAuthToken()` | `client.ts:146` | 刷新 Access Token |
| `fetchProfileInfo()` | `client.ts:355` | 获取用户资料 |
| `checkAndRefreshOAuthTokenIfNeeded()` | `auth.ts:1427` | 检查并刷新 Token |
| `handleOAuth401Error()` | `auth.ts:1360` | 处理 401 错误恢复 |
| `saveOAuthTokensIfNeeded()` | `auth.ts:1194` | 保存 Token 到安全存储 |
| `getClaudeAIOAuthTokens()` | `auth.ts:1255` | 获取存储的 Token |

### 7.3 参考资料

- [OAuth 2.0 Authorization Code Flow](https://tools.ietf.org/html/rfc6749#section-4.1)
- [PKCE (RFC 7636)](https://tools.ietf.org/html/rfc7636)
- [OAuth 2.0 for Native Apps (RFC 8252)](https://tools.ietf.org/html/rfc8252)
