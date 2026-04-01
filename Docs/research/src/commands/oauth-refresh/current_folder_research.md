# OAuth Refresh Command 研究文档

## 1. 场景与职责

### 1.1 命令定位

`oauth-refresh` 命令位于 `src/commands/oauth-refresh/`，是一个**内部命令（Internal Only Command）**，仅对 `USER_TYPE=ant` 的内部用户可见。该命令目前是一个**存根（stub）实现**，其功能被禁用且隐藏。

### 1.2 核心职责

虽然命令本身是一个存根，但其名称和上下文表明它设计用于：
- **手动触发 OAuth Token 刷新**：允许用户或系统在需要时强制刷新 OAuth 访问令牌
- **诊断 OAuth 状态**：用于排查 OAuth 认证相关问题
- **内部调试工具**：供 Anthropic 内部开发人员测试 OAuth 流程

### 1.3 当前状态

```javascript
// src/commands/oauth-refresh/index.js
export default { isEnabled: () => false, isHidden: true, name: 'stub' };
```

- `isEnabled: () => false` - 命令被完全禁用
- `isHidden: true` - 命令在帮助和自动补全中不可见
- `name: 'stub'` - 占位符名称

---

## 2. 功能点目的

### 2.1 设计意图

根据代码库分析，`oauth-refresh` 命令的设计目的是：

1. **手动刷新 OAuth Token**：当自动刷新机制失败或用户需要立即刷新令牌时提供手动触发点
2. **OAuth 状态诊断**：检查当前 OAuth 令牌状态、过期时间、scope 等信息
3. **开发调试**：内部开发人员测试 OAuth 授权流程的工具

### 2.2 与自动刷新的区别

代码库中已经存在**自动 OAuth Token 刷新机制**（见 `src/utils/auth.ts` 中的 `checkAndRefreshOAuthTokenIfNeeded`），该命令可能用于：
- 绕过自动刷新的条件判断，强制刷新
- 在自动刷新失败时提供手动恢复途径
- 测试刷新流程本身

---

## 3. 具体技术实现

### 3.1 命令结构

该命令遵循 Claude Code 的命令接口规范：

```typescript
// 命令基础结构（来自 src/types/command.ts）
type CommandBase = {
  availability?: CommandAvailability[]
  description: string
  isEnabled?: () => boolean  // 动态启用/禁用
  isHidden?: boolean         // 是否隐藏在帮助中
  name: string
  aliases?: string[]
  // ...
}
```

当前实现是一个最小化的存根：
- 无实际功能实现
- 无描述、无别名
- 无条件禁用和隐藏

### 3.2 OAuth 刷新核心机制

虽然命令本身是存根，但代码库中存在完整的 OAuth 刷新实现：

#### 3.2.1 Token 刷新入口

**文件**: `src/services/oauth/client.ts` (第 146-274 行)

```typescript
export async function refreshOAuthToken(
  refreshToken: string,
  { scopes }: { scopes?: string[] } = {},
): Promise<OAuthTokens> {
  const requestBody = {
    grant_type: 'refresh_token',
    refresh_token: refreshToken,
    client_id: getOauthConfig().CLIENT_ID,
    scope: (requestedScopes?.length ? requestedScopes : CLAUDE_AI_OAUTH_SCOPES).join(' '),
  }

  const response = await axios.post(getOauthConfig().TOKEN_URL, requestBody, {
    headers: { 'Content-Type': 'application/json' },
    timeout: 15000,
  })
  // ... 处理响应
}
```

#### 3.2.2 自动刷新检查

**文件**: `src/utils/auth.ts` (第 1427-1562 行)

```typescript
export function checkAndRefreshOAuthTokenIfNeeded(
  retryCount = 0,
  force = false,
): Promise<boolean> {
  // 去重并发调用
  if (retryCount === 0 && !force) {
    if (pendingRefreshCheck) {
      return pendingRefreshCheck
    }
    // ...
  }
  return checkAndRefreshOAuthTokenIfNeededImpl(retryCount, force)
}
```

关键特性：
- **并发去重**：使用 `pendingRefreshCheck` 防止重复刷新
- **文件锁**：使用 `lockfile` 实现进程间同步
- **重试机制**：最多 5 次重试，带随机退避
- **强制刷新**：`force=true` 时跳过过期检查

#### 3.2.3 刷新流程

```
checkAndRefreshOAuthTokenIfNeeded
  ├── 检查缓存和过期状态
  ├── 获取文件锁 (lockfile)
  ├── 再次检查（防止竞态）
  ├── 调用 refreshOAuthToken
  │   ├── 向 TOKEN_URL 发送 refresh_token 请求
  │   ├── 解析响应获取新 token
  │   └── 可选：获取用户 profile 信息
  ├── 保存新 token (saveOAuthTokensIfNeeded)
  └── 释放文件锁
```

### 3.3 数据结构

#### 3.3.1 OAuthTokens

```typescript
// 来自 src/services/oauth/types.js (推断)
type OAuthTokens = {
  accessToken: string
  refreshToken: string
  expiresAt: number        // 毫秒时间戳
  scopes: string[]
  subscriptionType: SubscriptionType | null  // 'max' | 'pro' | 'team' | 'enterprise'
  rateLimitTier: RateLimitTier | null
  profile?: OAuthProfileResponse
  tokenAccount?: {
    uuid: string
    emailAddress: string
    organizationUuid?: string
  }
}
```

#### 3.3.2 OAuth 配置

**文件**: `src/constants/oauth.ts`

```typescript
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
```

### 3.4 协议细节

#### 3.4.1 OAuth 2.0 + PKCE 流程

1. **授权请求** (`buildAuthUrl`):
   - `response_type=code`
   - `code_challenge` + `code_challenge_method=S256` (PKCE)
   - `state` 参数用于 CSRF 保护
   - `scope` 包含 `user:inference`, `user:profile` 等

2. **Token 交换** (`exchangeCodeForTokens`):
   - `grant_type=authorization_code`
   - 交换 code + `code_verifier` 获取 access/refresh token

3. **Token 刷新** (`refreshOAuthToken`):
   - `grant_type=refresh_token`
   - 使用 refresh token 获取新的 access token

#### 3.4.2 Scope 定义

```typescript
// src/constants/oauth.ts
export const CLAUDE_AI_INFERENCE_SCOPE = 'user:inference'
export const CLAUDE_AI_PROFILE_SCOPE = 'user:profile'

export const CLAUDE_AI_OAUTH_SCOPES = [
  CLAUDE_AI_PROFILE_SCOPE,
  CLAUDE_AI_INFERENCE_SCOPE,
  'user:sessions:claude_code',
  'user:mcp_servers',
  'user:file_upload',
]
```

---

## 4. 关键代码路径与文件引用

### 4.1 命令定义

| 文件 | 说明 |
|------|------|
| `src/commands/oauth-refresh/index.js` | 命令存根实现 |
| `src/commands.ts` (第 203, 250 行) | 命令注册到 INTERNAL_ONLY_COMMANDS |

### 4.2 OAuth 核心服务

| 文件 | 功能 | 关键函数/类 |
|------|------|------------|
| `src/services/oauth/index.ts` | OAuth 服务主类 | `OAuthService` |
| `src/services/oauth/client.ts` | OAuth 客户端 | `refreshOAuthToken`, `buildAuthUrl`, `exchangeCodeForTokens` |
| `src/services/oauth/auth-code-listener.ts` | 本地回调监听 | `AuthCodeListener` |
| `src/services/oauth/crypto.ts` | PKCE 加密 | `generateCodeVerifier`, `generateCodeChallenge` |
| `src/services/oauth/getOauthProfile.ts` | 用户信息获取 | `getOauthProfileFromOauthToken` |

### 4.3 认证工具

| 文件 | 功能 | 关键函数 |
|------|------|----------|
| `src/utils/auth.ts` | 认证工具集 | `checkAndRefreshOAuthTokenIfNeeded`, `getClaudeAIOAuthTokens` |
| `src/constants/oauth.ts` | OAuth 配置 | `getOauthConfig`, scope 常量 |

### 4.4 调用方（使用 OAuth 刷新的模块）

| 文件 | 使用场景 |
|------|----------|
| `src/services/api/client.ts` | API 请求前检查 token |
| `src/services/mcp/client.ts` | MCP 连接前刷新 |
| `src/services/settingsSync/index.ts` | 设置同步前认证 |
| `src/services/teamMemorySync/index.ts` | 团队内存同步 |
| `src/services/policyLimits/index.ts` | 策略限制检查 |
| `src/services/voiceStreamSTT.ts` | 语音服务认证 |
| `src/bridge/bridgeMain.ts` | Bridge 模式认证 |
| `src/utils/teleport.tsx` | Teleport 功能 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
oauth-refresh command
  └── src/commands.ts
       └── src/services/oauth/
            ├── client.ts
            │   ├── axios (HTTP 请求)
            │   ├── ../../constants/oauth.ts (配置)
            │   └── ../../utils/auth.ts (token 存储)
            ├── auth-code-listener.ts
            │   └── http (Node.js 内置)
            └── crypto.ts
                └── crypto (Node.js 内置)
```

### 5.2 外部服务交互

| 服务 | URL | 用途 |
|------|-----|------|
| OAuth Token Endpoint | `https://platform.claude.com/v1/oauth/token` | Token 刷新 |
| OAuth Profile API | `https://api.anthropic.com/api/oauth/profile` | 获取用户信息 |
| OAuth Authorize | `https://platform.claude.com/oauth/authorize` | 授权流程 |

### 5.3 环境变量

| 变量 | 说明 |
|------|------|
| `USER_TYPE=ant` | 启用内部命令 |
| `USE_STAGING_OAUTH` | 使用 staging 环境 |
| `USE_LOCAL_OAUTH` | 使用本地开发环境 |
| `CLAUDE_CODE_CUSTOM_OAUTH_URL` | 自定义 OAuth 端点 (FedStart) |
| `CLAUDE_CODE_OAUTH_CLIENT_ID` | 覆盖默认 Client ID |

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

1. **存根命令的混淆性**
   - 命令存在但无实际功能，可能导致开发人员困惑
   - 建议：添加注释说明其为占位符，或实现基本功能

2. **OAuth 刷新单点故障**
   - `refreshOAuthToken` 失败时缺乏降级策略
   - 建议：添加重试和错误恢复机制

3. **并发刷新竞态**
   - 虽然使用了文件锁，但在多设备场景下仍可能出现问题
   - 建议：添加设备间同步机制

### 6.2 边界情况

1. **Token 过期时间窗口**
   - 代码使用 5 分钟缓冲 (`bufferTime = 5 * 60 * 1000`)
   - 在缓冲期内 token 被视为"已过期"

2. **Refresh Token 失效**
   - 当 refresh token 本身过期或被撤销时，需要重新登录
   - 当前流程会抛出错误，需要用户手动处理

3. **网络中断处理**
   - Token 刷新有 15 秒超时
   - 网络不稳定时可能导致刷新失败

### 6.3 改进建议

1. **实现 oauth-refresh 命令**
   ```typescript
   // 建议实现
   export default {
     type: 'local',
     name: 'oauth-refresh',
     description: 'Manually refresh OAuth token',
     isEnabled: () => isAnthropicAuthEnabled(),
     isHidden: false,
     async load() {
       return {
         call: async () => {
           const refreshed = await checkAndRefreshOAuthTokenIfNeeded(0, true)
           return { type: 'text', value: refreshed ? 'Token refreshed' : 'No refresh needed' }
         }
       }
     }
   }
   ```

2. **添加诊断信息**
   - 显示当前 token 过期时间
   - 显示已授权 scope 列表
   - 显示订阅类型和速率限制层级

3. **增强错误处理**
   - 区分网络错误、认证错误、服务器错误
   - 提供用户友好的错误消息
   - 添加重试建议

4. **监控和日志**
   - 已存在 analytics 事件（`tengu_oauth_token_refresh_success` 等）
   - 建议添加更多诊断事件

---

## 附录：相关代码片段

### A.1 命令注册位置

```typescript
// src/commands.ts 第 203-250 行
import oauthRefresh from './commands/oauth-refresh/index.js'

export const INTERNAL_ONLY_COMMANDS = [
  // ...
  oauthRefresh,
  // ...
]
```

### A.2 Token 刷新条件判断

```typescript
// src/utils/auth.ts
export function isOAuthTokenExpired(expiresAt: number | null): boolean {
  if (expiresAt === null) return false
  const bufferTime = 5 * 60 * 1000  // 5 分钟缓冲
  const now = Date.now()
  const expiresWithBuffer = now + bufferTime
  return expiresWithBuffer >= expiresAt
}
```

### A.3 文件锁使用

```typescript
// src/utils/auth.ts
import * as lockfile from './lockfile.js'

const claudeDir = getClaudeConfigHomeDir()
const release = await lockfile.lock(claudeDir)
// ... 执行刷新
try {
  // 刷新逻辑
} finally {
  await release()
}
```
