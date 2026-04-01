# getOauthProfile.ts 深度研究文档

## 场景与职责

`getOauthProfile.ts` 是 Claude Code CLI OAuth 模块的用户信息获取层，负责从 Anthropic API 获取用户的 OAuth profile 信息。它支持两种认证方式：API Key 认证和 OAuth Token 认证。

### 核心职责
1. **API Key 方式获取 Profile**: 使用 API Key 调用 `/api/claude_cli_profile` 端点
2. **OAuth Token 方式获取 Profile**: 使用 Bearer Token 调用 `/api/oauth/profile` 端点
3. **错误处理**: 优雅处理网络错误和认证失败
4. **Beta Header 支持**: 发送必要的 beta header 以访问新 API

### 使用场景
- 登录后获取用户订阅类型、组织信息
- 刷新令牌时更新用户 profile 信息
- 验证用户是否有权访问特定功能
- 获取用户显示名称用于 UI 展示

---

## 功能点目的

### 1. 双认证方式支持
- **API Key 方式**: 用于已有 API Key 的场景（如从 API Key 迁移到 OAuth）
- **OAuth Token 方式**: 标准 OAuth 流程使用

### 2. Profile 信息获取
获取以下用户信息：
- 账户信息：UUID、邮箱、显示名称、创建时间
- 组织信息：UUID、组织类型、计费类型、订阅创建时间
- 配额信息：Rate limit tier、额外使用权限

### 3. 错误处理
- 网络错误：记录日志但不抛出，返回 undefined
- 认证错误：记录日志，调用方决定如何处理

---

## 具体技术实现

### 关键数据结构

```typescript
// OAuth Profile 响应类型
interface OAuthProfileResponse {
  account: {
    uuid: string
    email: string
    display_name?: string
    created_at?: string
  }
  organization: {
    uuid: string
    organization_type?: 'claude_max' | 'claude_pro' | 'claude_enterprise' | 'claude_team' | string
    rate_limit_tier?: string
    has_extra_usage_enabled?: boolean
    billing_type?: 'stripe_subscription' | 'apple_subscription' | 'google_play_subscription' | string
    subscription_created_at?: string
  }
}
```

### 核心流程

#### 1. API Key 方式获取 Profile
```
getOauthProfileFromApiKey()
  ↓
从全局配置获取 accountUuid
  ↓
从 auth utils 获取 API Key
  ↓
检查两者是否存在
  ↓
GET /api/claude_cli_profile?account_uuid={uuid}
  Headers:
    - x-api-key: {apiKey}
    - anthropic-beta: oauth-2025-04-20
  ↓
返回 OAuthProfileResponse 或 undefined
```

#### 2. OAuth Token 方式获取 Profile
```
getOauthProfileFromOauthToken(accessToken)
  ↓
GET /api/oauth/profile
  Headers:
    - Authorization: Bearer {accessToken}
    - Content-Type: application/json
  ↓
返回 OAuthProfileResponse 或 undefined
```

### 关键代码路径

#### API Key 方式
```typescript
// 行 7-35
export async function getOauthProfileFromApiKey(): Promise<OAuthProfileResponse | undefined> {
  const config = getGlobalConfig()
  const accountUuid = config.oauthAccount?.accountUuid
  const apiKey = getAnthropicApiKey()

  // 需要同时有 account UUID 和 API Key
  if (!accountUuid || !apiKey) {
    return
  }

  const endpoint = `${getOauthConfig().BASE_API_URL}/api/claude_cli_profile`
  try {
    const response = await axios.get<OAuthProfileResponse>(endpoint, {
      headers: {
        'x-api-key': apiKey,
        'anthropic-beta': OAUTH_BETA_HEADER,  // 'oauth-2025-04-20'
      },
      params: {
        account_uuid: accountUuid,
      },
      timeout: 10000,  // 10 秒超时
    })
    return response.data
  } catch (error) {
    logError(error as Error)
  }
}
```

#### OAuth Token 方式
```typescript
// 行 37-53
export async function getOauthProfileFromOauthToken(
  accessToken: string,
): Promise<OAuthProfileResponse | undefined> {
  const endpoint = `${getOauthConfig().BASE_API_URL}/api/oauth/profile`
  try {
    const response = await axios.get<OAuthProfileResponse>(endpoint, {
      headers: {
        Authorization: `Bearer ${accessToken}`,
        'Content-Type': 'application/json',
      },
      timeout: 10000,  // 10 秒超时
    })
    return response.data
  } catch (error) {
    logError(error as Error)
  }
}
```

---

## 依赖与外部交互

### 直接依赖

| 模块 | 路径 | 用途 |
|------|------|------|
| axios | npm 包 | HTTP 请求库 |
| getOauthConfig | src/constants/oauth.js | 获取 API 基础 URL |
| OAUTH_BETA_HEADER | src/constants/oauth.js | Beta header 常量 |
| OAuthProfileResponse | src/services/oauth/types.js | TypeScript 类型 |
| getAnthropicApiKey | src/utils/auth.js | 获取 API Key |
| getGlobalConfig | src/utils/config.js | 获取全局配置 |
| logError | src/utils/log.js | 错误日志记录 |

### API 端点

| 端点 | 方法 | 认证方式 | 用途 |
|------|------|----------|------|
| /api/claude_cli_profile | GET | x-api-key | API Key 方式获取 profile |
| /api/oauth/profile | GET | Bearer Token | OAuth Token 方式获取 profile |

### 被调用方

| 调用方 | 路径 | 用途 |
|--------|------|------|
| client.ts | ./client.ts | fetchProfileInfo, refreshOAuthToken |
| auth.ts | ../../utils/auth.ts | validateForceLoginOrg |

---

## 风险、边界与改进建议

### 安全风险

1. **Token 泄露风险**
   - **问题**: accessToken 和 apiKey 在 HTTP 头中传输
   - **缓解**: 使用 HTTPS（生产环境）
   - **建议**: 确保生产环境 BASE_API_URL 始终使用 HTTPS

2. **Beta Header 过期**
   - **问题**: `OAUTH_BETA_HEADER` 是临时值 'oauth-2025-04-20'
   - **风险**: API 正式发布后 header 可能变更
   - **建议**: 跟踪 API 发布状态，及时更新 header

3. **敏感信息日志**
   - **问题**: `logError` 可能记录包含敏感信息的错误
   - **缓解**: 当前实现只记录错误对象，不记录请求详情
   - **建议**: 确保 logError 不会记录请求头中的 token

### 边界情况

1. **超时处理**
   - 当前超时为 10 秒
   - 慢网络环境可能导致频繁超时
   - **建议**: 考虑根据网络状况动态调整超时

2. **部分响应处理**
   - API 可能返回部分字段缺失的响应
   - 调用方使用 `?.` 和 `??` 进行空值处理

3. **并发请求**
   - 多个地方可能同时调用这些函数
   - 当前无去重机制，可能导致重复请求

### 改进建议

1. **添加重试机制**
```typescript
// 建议添加
async function fetchWithRetry<T>(
  fn: () => Promise<T>,
  maxRetries = 3,
): Promise<T | undefined> {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await fn()
    } catch (error) {
      if (i === maxRetries - 1) {
        logError(error as Error)
        return undefined
      }
      await sleep(Math.pow(2, i) * 1000)
    }
  }
}
```

2. **缓存机制**
   - Profile 信息变化不频繁，可考虑短期缓存
   - 减少 API 调用，提升性能
```typescript
// 建议添加
const profileCache = new Map<string, { data: OAuthProfileResponse; timestamp: number }>()
const CACHE_TTL = 5 * 60 * 1000  // 5 分钟
```

3. **更详细的错误分类**
```typescript
// 建议添加
enum ProfileErrorType {
  NETWORK_ERROR = 'network_error',
  AUTH_ERROR = 'auth_error',
  NOT_FOUND = 'not_found',
  UNKNOWN = 'unknown',
}

interface ProfileError {
  type: ProfileErrorType
  message: string
  retryable: boolean
}
```

4. **请求去重**
   - 使用 in-flight promise 去重并发请求
```typescript
// 建议添加
const inFlightRequests = new Map<string, Promise<OAuthProfileResponse | undefined>>()

export async function getOauthProfileFromOauthToken(
  accessToken: string,
): Promise<OAuthProfileResponse | undefined> {
  const key = `oauth_${accessToken.slice(0, 8)}`
  if (inFlightRequests.has(key)) {
    return inFlightRequests.get(key)
  }
  
  const promise = fetchProfile(accessToken)
  inFlightRequests.set(key, promise)
  promise.finally(() => inFlightRequests.delete(key))
  return promise
}
```

5. **增强类型安全**
   - 添加运行时响应验证（如使用 zod）
   - 确保 API 返回符合预期结构

### 测试要点

1. **正常响应**: 验证正确解析 profile 数据
2. **错误响应**: 验证 401、403、404、500 等错误处理
3. **网络故障**: 验证超时和断网情况
4. **空值处理**: 验证部分字段缺失的情况
5. **并发请求**: 验证多个同时调用的行为

### API 演进考虑

1. **Beta Header 移除**
   - 当 API 正式发布后，需要移除 `anthropic-beta` header
   - 建议添加版本检测或配置开关

2. **端点合并**
   - 未来可能两个端点合并为一个
   - 建议封装统一的 `getProfile` 函数，内部选择合适端点

3. **GraphQL 迁移**
   - 如果 API 迁移到 GraphQL，需要重构请求逻辑
   - 当前 REST 实现相对简单，迁移成本可控
