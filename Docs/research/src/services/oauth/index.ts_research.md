# index.ts (OAuthService) 深度研究文档

## 场景与职责

`OAuthService` 是 Claude Code CLI 的 OAuth 2.0 流程编排器，封装了完整的授权码流程（Authorization Code Flow with PKCE）。它是 OAuth 模块的对外接口，协调 `AuthCodeListener`、`crypto` 和 `client` 等子模块完成认证。

### 核心职责
1. **完整 OAuth 流程编排**: 从启动监听器到获取令牌的端到端流程
2. **双模式支持**: 同时支持自动流程（浏览器回调）和手动流程（用户粘贴授权码）
3. **PKCE 管理**: 自动生成和管理 code_verifier、code_challenge 和 state
4. **令牌格式化**: 将原始令牌响应转换为内部使用的 `OAuthTokens` 结构
5. **资源清理**: 确保监听器和服务器资源被正确释放

### 使用场景
- 用户执行 `/login` 命令时启动 OAuth 流程
- 首次使用 Claude Code 时的引导登录
- 切换组织或重新认证时
- SDK 场景下的程序化认证（skipBrowserOpen 模式）

---

## 功能点目的

### 1. 双模式 OAuth 流程
- **自动流程**: 打开浏览器，用户授权后自动回调到 localhost
- **手动流程**: 用户复制授权码，粘贴到 CLI 中
- **竞态处理**: 两种模式同时运行，先完成的被采用

### 2. PKCE 安全机制
- **Verifier 生成**: 每个流程生成唯一的 code_verifier
- **Challenge 计算**: 使用 S256 方法计算 code_challenge
- **State 验证**: 防止 CSRF 攻击

### 3. 灵活的 URL 处理
- **自定义 Handler**: 支持 SDK 场景下的自定义 URL 处理
- **跳过浏览器**: 支持不自动打开浏览器的模式
- **双 URL 提供**: 同时提供手动和自动流程的 URL

### 4. 错误处理与清理
- **成功重定向**: 自动流程完成后重定向浏览器到成功页面
- **错误重定向**: 失败时重定向到错误页面
- **资源清理**: finally 块确保监听器关闭

---

## 具体技术实现

### 关键数据结构

```typescript
class OAuthService {
  private codeVerifier: string              // PKCE code_verifier
  private authCodeListener: AuthCodeListener | null = null  // 本地 HTTP 监听器
  private port: number | null = null        // 监听器端口
  private manualAuthCodeResolver: ((code: string) => void) | null = null  // 手动输入解析器
}

// startOAuthFlow 选项
interface StartOAuthFlowOptions {
  loginWithClaudeAi?: boolean   // 使用 Claude.ai 授权端点（而非 Console）
  inferenceOnly?: boolean       // 只请求 inference scope（长期令牌）
  expiresIn?: number           // 令牌过期时间（秒）
  orgUUID?: string             // 指定组织 UUID
  loginHint?: string           // 预填充登录邮箱
  loginMethod?: string         // 指定登录方式（sso, magic_link, google）
  skipBrowserOpen?: boolean    // 不自动打开浏览器（SDK 模式）
}
```

### 核心流程

#### 1. OAuth 流程主流程
```
startOAuthFlow(authURLHandler, options)
  ↓
创建 AuthCodeListener 并启动
  ↓
生成 PKCE 参数 (codeVerifier, codeChallenge, state)
  ↓
构建手动和自动流程的授权 URL
  ↓
等待授权码（自动或手动）
  ↓
判断是自动流程还是手动流程
  ↓
交换授权码获取令牌
  ↓
获取用户 profile 信息
  ↓
自动流程：重定向浏览器到成功页面
  ↓
返回 OAuthTokens
  ↓
finally: 清理资源
```

#### 2. 授权码等待流程
```
waitForAuthorizationCode(state, onReady)
  ↓
设置 manualAuthCodeResolver
  ↓
启动自动流程监听 (authCodeListener.waitForAuthorization)
  ↓
调用 onReady（打开浏览器或通知 SDK）
  ↓
等待任一流程完成:
  - 自动: authCodeListener 解析到授权码
  - 手动: handleManualAuthCodeInput 被调用
  ↓
返回授权码
```

#### 3. 令牌格式化
```
formatTokens(tokenResponse, subscriptionType, rateLimitTier, profile)
  ↓
提取 access_token, refresh_token
  ↓
计算 expiresAt (当前时间 + expires_in)
  ↓
解析 scope 字符串为数组
  ↓
组装 OAuthTokens 对象
```

### 关键代码路径

#### OAuth 流程主入口
```typescript
// 行 32-132
async startOAuthFlow(
  authURLHandler: (url: string, automaticUrl?: string) => Promise<void>,
  options?: StartOAuthFlowOptions,
): Promise<OAuthTokens> {
  // 1. 创建并启动本地监听器
  this.authCodeListener = new AuthCodeListener()
  this.port = await this.authCodeListener.start()

  // 2. 生成 PKCE 参数
  const codeChallenge = crypto.generateCodeChallenge(this.codeVerifier)
  const state = crypto.generateState()

  // 3. 构建授权 URL（手动和自动两种）
  const opts = { codeChallenge, state, port: this.port, ...options }
  const manualFlowUrl = client.buildAuthUrl({ ...opts, isManual: true })
  const automaticFlowUrl = client.buildAuthUrl({ ...opts, isManual: false })

  // 4. 等待授权码
  const authorizationCode = await this.waitForAuthorizationCode(state, async () => {
    if (options?.skipBrowserOpen) {
      // SDK 模式：将两个 URL 都交给调用方
      await authURLHandler(manualFlowUrl, automaticFlowUrl)
    } else {
      // 标准模式：显示手动 URL，打开自动 URL
      await authURLHandler(manualFlowUrl)
      await openBrowser(automaticFlowUrl)
    }
  })

  // 5. 判断流程类型
  const isAutomaticFlow = this.authCodeListener?.hasPendingResponse() ?? false
  logEvent('tengu_oauth_auth_code_received', { automatic: isAutomaticFlow })

  try {
    // 6. 交换授权码获取令牌
    const tokenResponse = await client.exchangeCodeForTokens(
      authorizationCode,
      state,
      this.codeVerifier,
      this.port!,
      !isAutomaticFlow,  // 手动流程使用手动 redirect_uri
      options?.expiresIn,
    )

    // 7. 获取 profile 信息
    const profileInfo = await client.fetchProfileInfo(tokenResponse.access_token)

    // 8. 自动流程：重定向浏览器到成功页面
    if (isAutomaticFlow) {
      const scopes = client.parseScopes(tokenResponse.scope)
      this.authCodeListener?.handleSuccessRedirect(scopes)
    }

    return this.formatTokens(tokenResponse, profileInfo.subscriptionType, profileInfo.rateLimitTier, profileInfo.rawProfile)
  } catch (error) {
    // 9. 错误处理：重定向到错误页面
    if (isAutomaticFlow) {
      this.authCodeListener?.handleErrorRedirect()
    }
    throw error
  } finally {
    // 10. 清理资源
    this.authCodeListener?.close()
  }
}
```

#### 双模式授权码等待
```typescript
// 行 134-167
private async waitForAuthorizationCode(
  state: string,
  onReady: () => Promise<void>,
): Promise<string> {
  return new Promise((resolve, reject) => {
    // 设置手动输入解析器
    this.manualAuthCodeResolver = resolve

    // 启动自动流程
    this.authCodeListener
      ?.waitForAuthorization(state, onReady)
      .then(authorizationCode => {
        this.manualAuthCodeResolver = null
        resolve(authorizationCode)
      })
      .catch(error => {
        this.manualAuthCodeResolver = null
        reject(error)
      })
  })
}

// 处理手动输入的授权码
handleManualAuthCodeInput(params: { authorizationCode: string; state: string }): void {
  if (this.manualAuthCodeResolver) {
    this.manualAuthCodeResolver(params.authorizationCode)
    this.manualAuthCodeResolver = null
    this.authCodeListener?.close()  // 关闭自动监听器
  }
}
```

#### 令牌格式化
```typescript
// 行 169-191
private formatTokens(
  response: OAuthTokenExchangeResponse,
  subscriptionType: SubscriptionType | null,
  rateLimitTier: RateLimitTier | null,
  profile?: OAuthProfileResponse,
): OAuthTokens {
  return {
    accessToken: response.access_token,
    refreshToken: response.refresh_token,
    expiresAt: Date.now() + response.expires_in * 1000,
    scopes: client.parseScopes(response.scope),
    subscriptionType,
    rateLimitTier,
    profile,
    tokenAccount: response.account
      ? {
          uuid: response.account.uuid,
          emailAddress: response.account.email_address,
          organizationUuid: response.organization?.uuid,
        }
      : undefined,
  }
}
```

---

## 依赖与外部交互

### 直接依赖

| 模块 | 路径 | 用途 |
|------|------|------|
| logEvent | src/services/analytics/index.js | 分析事件记录 |
| openBrowser | ../../utils/browser.js | 打开系统默认浏览器 |
| AuthCodeListener | ./auth-code-listener.js | 本地 HTTP 回调监听 |
| client | ./client.js | OAuth API 调用 |
| crypto | ./crypto.js | PKCE 参数生成 |
| OAuth types | ./types.js | TypeScript 类型定义 |

### 被调用方

| 调用方 | 路径 | 用途 |
|--------|------|------|
| auth.ts | ../../utils/auth.ts | 执行登录流程 |
| SDK 控制器 | 多处 | 程序化认证 |

---

## 风险、边界与改进建议

### 安全风险

1. **State 验证**
   - **问题**: state 验证在 AuthCodeListener 中进行，但 OAuthService 也生成 state
   - **风险**: 如果两者不一致可能导致验证失败
   - **缓解**: 当前实现将 state 传递给 AuthCodeListener，确保一致性

2. **Code Verifier 存储**
   - **问题**: codeVerifier 以明文存储在类实例中
   - **风险**: 内存中可能存在敏感信息
   - **缓解**: 流程结束后实例被销毁，verifier 失效

3. **竞态条件**
   - **问题**: 手动和自动流程同时运行
   - **风险**: 如果两者都成功，可能产生冲突
   - **缓解**: Promise 机制确保只有一个结果被采用

### 边界情况

1. **端口占用**
   - AuthCodeListener 使用 OS 分配的端口，冲突概率低
   - 但如果系统端口耗尽，启动会失败

2. **浏览器打开失败**
   - `openBrowser` 可能返回 false（如没有默认浏览器）
   - 用户仍可使用手动流程完成认证

3. **网络中断**
   - 授权码获取后，令牌交换可能因网络问题失败
   - 当前实现会抛出错误，由调用方处理

4. **用户取消**
   - 用户可能关闭浏览器或不输入授权码
   - 当前无超时机制，Promise 会永远 pending

### 改进建议

1. **添加超时机制**
```typescript
// 建议添加
async startOAuthFlow(
  authURLHandler: AuthURLHandler,
  options?: StartOAuthFlowOptions,
  timeoutMs = 300000,  // 5 分钟默认超时
): Promise<OAuthTokens> {
  const timeoutPromise = new Promise<never>((_, reject) => {
    setTimeout(() => reject(new Error('OAuth flow timeout')), timeoutMs)
  })
  
  return Promise.race([
    this.executeOAuthFlow(authURLHandler, options),
    timeoutPromise,
  ])
}
```

2. **流程取消支持**
```typescript
// 建议添加
private abortController: AbortController | null = null

async startOAuthFlow(...): Promise<OAuthTokens> {
  this.abortController = new AbortController()
  // ... 在关键步骤检查 signal
}

cancel(): void {
  this.abortController?.abort()
  this.cleanup()
}
```

3. **增强错误信息**
```typescript
// 建议添加
enum OAuthErrorCode {
  LISTENER_START_FAILED = 'listener_start_failed',
  BROWSER_OPEN_FAILED = 'browser_open_failed',
  TOKEN_EXCHANGE_FAILED = 'token_exchange_failed',
  PROFILE_FETCH_FAILED = 'profile_fetch_failed',
  TIMEOUT = 'timeout',
  CANCELLED = 'cancelled',
}

class OAuthError extends Error {
  constructor(
    message: string,
    public code: OAuthErrorCode,
    public retryable: boolean,
  ) {
    super(message)
  }
}
```

4. **进度回调**
```typescript
// 建议添加
interface OAuthProgress {
  stage: 'starting' | 'waiting' | 'exchanging' | 'fetching_profile' | 'complete'
  message: string
}

type ProgressCallback = (progress: OAuthProgress) => void

async startOAuthFlow(
  authURLHandler: AuthURLHandler,
  options?: StartOAuthFlowOptions,
  onProgress?: ProgressCallback,
): Promise<OAuthTokens> {
  onProgress?.({ stage: 'starting', message: 'Starting OAuth flow...' })
  // ... 在各阶段调用 onProgress
}
```

5. **状态机重构**
   - 当前使用 Promise 和回调的组合较为复杂
   - 建议重构为明确的状态机：
```typescript
type OAuthState = 
  | { type: 'idle' }
  | { type: 'listening'; port: number }
  | { type: 'waiting_for_code' }
  | { type: 'exchanging' }
  | { type: 'success'; tokens: OAuthTokens }
  | { type: 'error'; error: Error }
```

### 测试要点

1. **正常流程**: 验证完整的自动和手动流程
2. **竞态条件**: 验证两种模式同时完成时的行为
3. **错误处理**: 验证各阶段的错误处理和清理
4. **资源清理**: 验证 finally 块正确关闭监听器
5. **PKCE 验证**: 验证 code_challenge 和 code_verifier 匹配
6. **State 验证**: 验证 CSRF 防护有效
7. **超时**: 验证超时机制（如添加）
8. **取消**: 验证流程取消（如添加）

### 架构考虑

1. **职责分离**
   - 当前 OAuthService 职责较重，协调多个子模块
   - 可考虑将流程状态管理抽取为单独的 FlowManager

2. **可测试性**
   - 当前设计依赖外部系统（浏览器、HTTP 服务器）
   - 建议添加更多接口抽象，便于 mock 测试

3. **SDK 友好性**
   - `skipBrowserOpen` 模式已支持 SDK 场景
   - 可考虑添加更多钩子（hooks）供 SDK 定制
