# bridgeConfig.ts 研究文档

## 场景与职责

`bridgeConfig.ts` 是 Claude Code CLI 中 Remote Control 功能的认证和 URL 配置中心模块。它负责统一管理和提供 Bridge API 调用所需的认证令牌（access token）和基础 URL（base URL），解决了之前这些配置分散在十几个文件中导致的代码重复和维护困难问题。

该模块作为 Bridge 架构的配置层，为所有需要与 CCR（Claude Code Remote）后端通信的组件提供标准化的配置获取接口。

## 功能点目的

### 1. 开发环境覆盖配置
为 Anthropic 内部开发者（`USER_TYPE=ant`）提供环境变量覆盖机制：
- **`getBridgeTokenOverride()`**: 从 `CLAUDE_BRIDGE_OAUTH_TOKEN` 环境变量获取开发覆盖令牌
- **`getBridgeBaseUrlOverride()`**: 从 `CLAUDE_BRIDGE_BASE_URL` 环境变量获取开发覆盖 URL

### 2. 生产环境配置获取
- **`getBridgeAccessToken()`**: 获取 Bridge API 调用的访问令牌，优先使用开发覆盖，其次使用 OAuth keychain 中的 token
- **`getBridgeBaseUrl()`**: 获取 Bridge API 的基础 URL，优先使用开发覆盖，其次使用生产 OAuth 配置中的 `BASE_API_URL`

## 具体技术实现

### 关键数据结构

```typescript
// 无显式接口定义，函数返回类型如下：

// 开发覆盖函数返回类型
function getBridgeTokenOverride(): string | undefined
function getBridgeBaseUrlOverride(): string | undefined

// 生产配置函数返回类型  
function getBridgeAccessToken(): string | undefined
function getBridgeBaseUrl(): string
```

### 配置优先级逻辑

```
getBridgeAccessToken():
  1. 检查 USER_TYPE === 'ant' 且 CLAUDE_BRIDGE_OAUTH_TOKEN 存在 → 返回该值
  2. 否则 → 返回 getClaudeAIOAuthTokens()?.accessToken

getBridgeBaseUrl():
  1. 检查 USER_TYPE === 'ant' 且 CLAUDE_BRIDGE_BASE_URL 存在 → 返回该值
  2. 否则 → 返回 getOauthConfig().BASE_API_URL
```

### 代码实现细节

```typescript
// Ant-only dev override: CLAUDE_BRIDGE_OAUTH_TOKEN, else undefined.
export function getBridgeTokenOverride(): string | undefined {
  return (
    (process.env.USER_TYPE === 'ant' &&
      process.env.CLAUDE_BRIDGE_OAUTH_TOKEN) ||
    undefined
  )
}

// Ant-only dev override: CLAUDE_BRIDGE_BASE_URL, else undefined.
export function getBridgeBaseUrlOverride(): string | undefined {
  return (
    (process.env.USER_TYPE === 'ant' && process.env.CLAUDE_BRIDGE_BASE_URL) ||
    undefined
  )
}

// Access token for bridge API calls: dev override first, then the OAuth keychain.
export function getBridgeAccessToken(): string | undefined {
  return getBridgeTokenOverride() ?? getClaudeAIOAuthTokens()?.accessToken
}

// Base URL for bridge API calls: dev override first, then the production OAuth config.
export function getBridgeBaseUrl(): string {
  return getBridgeBaseUrlOverride() ?? getOauthConfig().BASE_API_URL
}
```

## 关键代码路径与文件引用

### 核心实现
- `/home/sansha/Github/claude-code-instructkr/src/bridge/bridgeConfig.ts` (48 行)

### 依赖模块
- `/home/sansha/Github/claude-code-instructkr/src/constants/oauth.ts` - `getOauthConfig()` 提供生产环境 API URL
- `/home/sansha/Github/claude-code-instructkr/src/utils/auth.ts` - `getClaudeAIOAuthTokens()` 提供 OAuth 令牌

### 调用方
| 文件 | 使用函数 | 用途 |
|------|----------|------|
| `/home/sansha/Github/claude-code-instructkr/src/bridge/bridgeMain.ts` | `getBridgeAccessToken`, `getBridgeBaseUrl` | `claude remote-control` 命令 |
| `/home/sansha/Github/claude-code-instructkr/src/bridge/remoteBridgeCore.ts` | `getBridgeAccessToken`, `getBridgeBaseUrl` | 远程桥接核心 |
| `/home/sansha/Github/claude-code-instructkr/src/bridge/initReplBridge.ts` | `getBridgeAccessToken`, `getBridgeBaseUrl` | REPL 桥接初始化 |
| `/home/sansha/Github/claude-code-instructkr/src/bridge/inboundAttachments.ts` | `getBridgeAccessToken`, `getBridgeBaseUrl` | 入站附件处理 |
| `/home/sansha/Github/claude-code-instructkr/src/commands/bridge/bridge.tsx` | `getBridgeAccessToken` | `/remote-control` 命令 |
| `/home/sansha/Github/claude-code-instructkr/src/commands/rename/rename.ts` | `getBridgeAccessToken`, `getBridgeBaseUrl` | 会话重命名 |
| `/home/sansha/Github/claude-code-instructkr/src/tools/BriefTool/upload.ts` | `getBridgeAccessToken`, `getBridgeBaseUrl` | 文件上传 |

## 依赖与外部交互

### 外部依赖
| 依赖 | 用途 |
|------|------|
| `../constants/oauth.js` | 获取生产环境 OAuth 配置（BASE_API_URL） |
| `../utils/auth.js` | 获取 Claude AI OAuth 令牌（accessToken） |

### 环境变量
| 变量名 | 用途 | 适用用户 |
|--------|------|----------|
| `USER_TYPE` | 标识用户类型，'ant' 为 Anthropic 内部开发者 | ant-only |
| `CLAUDE_BRIDGE_OAUTH_TOKEN` | 开发环境 OAuth 令牌覆盖 | ant-only |
| `CLAUDE_BRIDGE_BASE_URL` | 开发环境 API URL 覆盖 | ant-only |

### 配置来源层级
```
Level 1 (最高): 环境变量覆盖 (ant-only)
  ├─ CLAUDE_BRIDGE_OAUTH_TOKEN
  └─ CLAUDE_BRIDGE_BASE_URL

Level 2 (默认): OAuth 配置
  ├─ getClaudeAIOAuthTokens()?.accessToken
  └─ getOauthConfig().BASE_API_URL
```

## 风险、边界与改进建议

### 已知风险

1. **环境变量依赖**
   - 模块直接读取 `process.env`，在测试环境中需要正确设置环境变量或使用 mock
   - `USER_TYPE` 检查是运行时行为，无法被 tree-shaking 优化

2. **隐式依赖关系**
   - `getClaudeAIOAuthTokens()` 和 `getOauthConfig()` 可能抛出异常（如配置未初始化），但本模块没有 try-catch 保护
   - 调用方需要自行处理可能的 undefined 返回值

3. **Token 过期处理**
   - 本模块只提供静态 token 获取，不处理 token 刷新逻辑
   - Token 刷新由调用方（如 `bridgeApi.ts` 的 `withOAuthRetry`）处理

### 边界情况

1. **未登录状态**
   - `getBridgeAccessToken()` 可能返回 `undefined`，调用方需要检查并提示用户登录

2. **混合使用场景**
   - 某些调用者（如 daemon）可能使用 IPC 认证而非 OAuth，它们直接使用 `getBridgeTokenOverride()` 获取覆盖值

3. **Bare 模式**
   - 在 `--bare` 模式下，OAuth 可能被禁用，此时 `getClaudeAIOAuthTokens()` 可能返回 null

### 改进建议

1. **添加缓存机制**
   ```typescript
   // 建议：添加简单缓存避免重复读取 keychain
   let cachedToken: string | undefined | null = null
   export function getBridgeAccessToken(): string | undefined {
     if (cachedToken === null) {
       cachedToken = getBridgeTokenOverride() ?? getClaudeAIOAuthTokens()?.accessToken
     }
     return cachedToken
   }
   export function clearBridgeTokenCache(): void { cachedToken = null }
   ```

2. **增强错误处理**
   ```typescript
   // 建议：包装异常，提供更清晰的错误信息
   export function getBridgeAccessToken(): string | undefined {
     try {
       return getBridgeTokenOverride() ?? getClaudeAIOAuthTokens()?.accessToken
     } catch (err) {
       logForDebugging(`[bridge:config] Failed to get access token: ${errorMessage(err)}`)
       return undefined
     }
   }
   ```

3. **类型安全增强**
   ```typescript
   // 建议：添加 branded type 区分不同来源的 token
   type BridgeAccessToken = string & { __brand: 'BridgeAccessToken' }
   type DevOverrideToken = string & { __brand: 'DevOverrideToken' }
   ```

4. **文档化环境变量**
   - 在代码注释或 README 中明确说明 `CLAUDE_BRIDGE_*` 环境变量的用途和限制

5. **统一配置接口**
   - 考虑将 `getBridgeAccessToken` 和 `getBridgeBaseUrl` 合并为一个配置对象接口：
   ```typescript
   interface BridgeConnectionConfig {
     accessToken: string | undefined
     baseUrl: string
   }
   export function getBridgeConfig(): BridgeConnectionConfig
   ```

### 测试要点
- 环境变量覆盖的优先级正确性
- `USER_TYPE !== 'ant'` 时忽略覆盖值
- 未登录状态下返回 undefined
- OAuth 配置不可用时优雅降级
