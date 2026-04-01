# `/upgrade` Command Research Document

## 1. 场景与职责

### 1.1 功能定位
`/upgrade` 命令是 Claude Code CLI 中用于引导用户升级订阅计划的核心命令。其主要职责包括：

1. **引导用户访问升级页面**：打开浏览器跳转到 `https://claude.ai/upgrade/max`，引导用户完成付费升级
2. **检测用户当前订阅状态**：检查用户是否已经是 Max 20x 订阅者（最高级别）
3. **触发重新登录**：升级完成后引导用户执行 `/login` 以刷新认证状态

### 1.2 使用场景
- 用户当前为 Claude Pro/Max 低级别订阅，希望提升使用限额
- 用户收到速率限制提示后，选择升级以获取更高额度
- 用户主动查询升级选项

### 1.3 命令可用性控制
该命令具有严格的可用性控制：
- **环境变量控制**：通过 `DISABLE_UPGRADE_COMMAND` 环境变量可禁用此命令
- **订阅类型限制**：Enterprise 订阅用户看不到此命令（`getSubscriptionType() !== 'enterprise'`）
- **平台限制**：仅在 `claude-ai` 平台可用（`availability: ['claude-ai']`）

---

## 2. 功能点目的

### 2.1 核心功能

| 功能点 | 目的 |
|--------|------|
| 订阅状态检测 | 避免已经是 Max 20x 的用户重复升级，提供友好提示 |
| 浏览器跳转 | 将用户引导至官方升级页面完成支付流程 |
| 登录状态刷新 | 升级完成后通过重新登录获取新的订阅凭证 |

### 2.2 与其他命令的关系

```
/upgrade
├── 被 /rate-limit-options 调用（当用户选择"Upgrade your plan"时）
├── 与 /extra-usage 互斥（Max 20x 用户无需升级，应使用 extra-usage）
├── 与 /login 配合（升级后需要重新登录）
└── 受 RateLimitMessage 组件引用（推荐升级文案）
```

---

## 3. 具体技术实现

### 3.1 文件结构

```
src/commands/upgrade/
├── index.ts      # 命令定义、元数据、可用性控制
└── upgrade.tsx   # JSX 命令实现，包含核心逻辑
```

### 3.2 命令定义（index.ts）

```typescript
const upgrade = {
  type: 'local-jsx',           // 本地 JSX 类型命令
  name: 'upgrade',
  description: 'Upgrade to Max for higher rate limits and more Opus',
  availability: ['claude-ai'], // 仅 claude.ai 订阅者可用
  isEnabled: () =>
    !isEnvTruthy(process.env.DISABLE_UPGRADE_COMMAND) &&
    getSubscriptionType() !== 'enterprise',
  load: () => import('./upgrade.js'),
} satisfies Command
```

### 3.3 核心实现流程（upgrade.tsx）

```
┌─────────────────────────────────────────────────────────────┐
│                     call(onDone, context)                   │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  Step 1: 检查是否已是 Max 20x 订阅者                          │
│  - isClaudeAISubscriber()                                   │
│  - 检查 tokens.subscriptionType === 'max'                   │
│  - 检查 tokens.rateLimitTier === 'default_claude_max_20x'   │
└─────────────────────────────────────────────────────────────┘
                              │
                    ┌─────────┴─────────┐
                    │                   │
                    ▼                   ▼
            ┌───────────┐        ┌───────────┐
            │  是 Max20x │        │ 非 Max20x │
            └─────┬─────┘        └─────┬─────┘
                  │                    │
                  ▼                    ▼
    ┌─────────────────────┐   ┌─────────────────────┐
    │ 返回提示信息         │   │ 打开浏览器升级页面   │
    │ "You are already..."│   │ openBrowser(url)    │
    └─────────────────────┘   └──────────┬──────────┘
                                         │
                                         ▼
                              ┌─────────────────────┐
                              │ 渲染 Login 组件      │
                              │ 触发重新登录流程     │
                              └─────────────────────┘
```

### 3.4 关键代码路径

**文件**: `src/commands/upgrade/upgrade.tsx`

```typescript
export async function call(
  onDone: LocalJSXCommandOnDone,
  context: LocalJSXCommandContext
): Promise<React.ReactNode | null> {
  try {
    // 检查是否已是最高级别订阅
    if (isClaudeAISubscriber()) {
      const tokens = getClaudeAIOAuthTokens();
      let isMax20x = false;
      
      // 优先从本地 token 判断
      if (tokens?.subscriptionType && tokens?.rateLimitTier) {
        isMax20x = tokens.subscriptionType === 'max' && 
                   tokens.rateLimitTier === 'default_claude_max_20x';
      } else if (tokens?.accessToken) {
        // 本地无缓存时，调用 profile API 获取
        const profile = await getOauthProfileFromOauthToken(tokens.accessToken);
        isMax20x = profile?.organization?.organization_type === 'claude_max' && 
                   profile?.organization?.rate_limit_tier === 'default_claude_max_20x';
      }
      
      if (isMax20x) {
        setTimeout(onDone, 0, 'You are already on the highest Max subscription plan...');
        return null;
      }
    }
    
    // 打开升级页面
    const url = 'https://claude.ai/upgrade/max';
    await openBrowser(url);
    
    // 渲染登录组件，升级后重新登录
    return <Login 
      startingMessage="Starting new login following /upgrade..."
      onDone={success => {
        context.onChangeAPIKey();
        onDone(success ? 'Login successful' : 'Login interrupted');
      }} 
    />;
  } catch (error) {
    logError(error as Error);
    setTimeout(onDone, 0, 'Failed to open browser...');
  }
}
```

### 3.5 数据结构

#### 3.5.1 OAuthTokens（认证令牌）
```typescript
type OAuthTokens = {
  accessToken: string;           // 访问令牌
  refreshToken: string | null;   // 刷新令牌
  expiresAt: number | null;      // 过期时间戳
  scopes: string[];              // 权限范围
  subscriptionType: SubscriptionType | null;  // 订阅类型
  rateLimitTier: RateLimitTier | null;        // 速率限制层级
  profile?: OAuthProfileResponse;
  tokenAccount?: {...};
}
```

#### 3.5.2 SubscriptionType（订阅类型）
```typescript
type SubscriptionType = 'max' | 'enterprise' | 'team' | 'pro';
```

#### 3.5.3 RateLimitTier（速率限制层级）
```typescript
type RateLimitTier = 
  | 'default_claude_max_20x'   // Max 最高级别
  | 'default_claude_max_5x'    // Team Premium
  | string;                    // 其他层级
```

#### 3.5.4 OAuthProfileResponse（OAuth 用户信息）
```typescript
type OAuthProfileResponse = {
  account: {
    uuid: string;
    email: string;
    display_name?: string;
    created_at?: string;
  };
  organization: {
    uuid: string;
    organization_type: 'claude_max' | 'claude_pro' | 'claude_enterprise' | 'claude_team';
    rate_limit_tier?: RateLimitTier;
    has_extra_usage_enabled?: boolean;
    billing_type?: BillingType;
    subscription_created_at?: string;
  };
};
```

---

## 4. 关键代码路径与文件引用

### 4.1 本模块文件

| 文件路径 | 职责 |
|----------|------|
| `src/commands/upgrade/index.ts` | 命令定义、可用性控制、懒加载配置 |
| `src/commands/upgrade/upgrade.tsx` | 核心实现：状态检查、浏览器跳转、登录刷新 |

### 4.2 直接依赖文件

| 文件路径 | 用途 |
|----------|------|
| `src/commands.ts` | 命令注册（第179行导入，第313行加入命令列表） |
| `src/utils/auth.ts` | 认证工具：`isClaudeAISubscriber()`, `getClaudeAIOAuthTokens()`, `getSubscriptionType()` |
| `src/utils/envUtils.ts` | 环境变量检查：`isEnvTruthy()` |
| `src/utils/browser.ts` | 浏览器打开：`openBrowser()` |
| `src/services/oauth/getOauthProfile.ts` | OAuth Profile 获取：`getOauthProfileFromOauthToken()` |
| `src/commands/login/login.tsx` | 登录组件复用：`Login` 组件 |
| `src/types/command.ts` | 类型定义：`LocalJSXCommandContext`, `LocalJSXCommandOnDone` |

### 4.3 间接依赖（调用链上游）

| 文件路径 | 关联说明 |
|----------|----------|
| `src/commands/rate-limit-options/rate-limit-options.tsx` | 调用 `upgradeCall()` 作为菜单选项 |
| `src/components/messages/RateLimitMessage.tsx` | 显示升级推荐文案 |
| `src/services/oauth/client.ts` | `fetchProfileInfo()` 获取订阅信息 |
| `src/utils/planModeV2.ts` | 使用 `rateLimitTier` 判断 agent 数量 |

---

## 5. 依赖与外部交互

### 5.1 外部服务调用

```
┌──────────────────────────────────────────────────────────────┐
│                     外部服务交互图                             │
└──────────────────────────────────────────────────────────────┘

  ┌─────────────┐         ┌─────────────────────────────────┐
  │  upgrade.tsx │ ──────▶ │  https://claude.ai/upgrade/max  │
  │  openBrowser │         │  (浏览器打开，用户完成支付)       │
  └─────────────┘         └─────────────────────────────────┘
         │
         │ 条件调用（token 信息不完整时）
         ▼
  ┌──────────────────────────────────────────────────────────┐
  │  GET ${BASE_API_URL}/api/oauth/profile                   │
  │  Headers: Authorization: Bearer ${accessToken}           │
  │  Timeout: 10000ms                                        │
  └──────────────────────────────────────────────────────────┘
```

### 5.2 依赖模块详解

#### 5.2.1 认证模块（auth.ts）

```typescript
// 检查是否为 Claude.ai 订阅者
isClaudeAISubscriber(): boolean

// 获取 OAuth 令牌（含订阅信息）
getClaudeAIOAuthTokens(): OAuthTokens | null

// 获取订阅类型
getSubscriptionType(): SubscriptionType | null

// 获取速率限制层级
getRateLimitTier(): string | null
```

#### 5.2.2 OAuth Profile 服务

```typescript
// 通过 access token 获取用户 profile
getOauthProfileFromOauthToken(accessToken: string): Promise<OAuthProfileResponse | undefined>
```

#### 5.2.3 浏览器工具

```typescript
// 打开系统默认浏览器
openBrowser(url: string): Promise<boolean>

// 平台适配：
// - Windows: rundll32 url,OpenURL
// - macOS: open
// - Linux: xdg-open
// - 支持 BROWSER 环境变量覆盖
```

### 5.3 与相关命令的协作

```
┌─────────────────────────────────────────────────────────────────┐
│                        命令协作关系                               │
└─────────────────────────────────────────────────────────────────┘

  ┌──────────────────┐
  │ /rate-limit-options │
  │   (速率限制菜单)   │
  └────────┬─────────┘
           │ 用户选择 "Upgrade your plan"
           ▼
  ┌──────────────────┐
  │     /upgrade      │
  │  (打开升级页面)   │
  └────────┬─────────┘
           │ 升级完成后
           ▼
  ┌──────────────────┐
  │     /login        │
  │  (刷新认证状态)   │
  └──────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 浏览器打开失败
- **风险**：用户系统可能未配置默认浏览器，或 `openBrowser` 调用失败
- **当前处理**：捕获异常，返回友好错误消息提示用户手动访问 URL
- **代码位置**：`upgrade.tsx` 第 32-34 行

#### 6.1.2 Profile API 调用失败
- **风险**：网络异常或 API 服务不可用导致无法获取最新订阅状态
- **当前处理**：`getOauthProfileFromOauthToken` 内部捕获异常并返回 `undefined`
- **影响**：可能导致误判用户订阅状态（但本地 token 缓存通常足够）

#### 6.1.3 重复升级提示
- **风险**：Max 20x 用户仍可能看到升级推荐（其他组件判断逻辑不一致）
- **相关代码**：`RateLimitMessage.tsx` 第 27-31 行显示 `/login to switch to an API usage-billed account`

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| 用户已是 Max 20x | 显示提示信息，不打开浏览器 |
| 用户是 Enterprise | 命令被禁用（`isEnabled` 返回 false）|
| 浏览器打开失败 | 返回错误消息，包含手动访问 URL |
| OAuth token 无效 | `getOauthProfileFromOauthToken` 返回 undefined，可能误判为非 Max20x |
| 升级过程中取消 | Login 组件返回 `success=false`，显示 "Login interrupted" |

### 6.3 改进建议

#### 6.3.1 增强错误处理
```typescript
// 建议：区分不同类型的错误，提供更具体的指导
if (error.code === 'NETWORK_ERROR') {
  return 'Network error. Please check your connection and try again.';
}
if (error.code === 'BROWSER_NOT_FOUND') {
  return 'Could not open browser. Please manually visit: https://claude.ai/upgrade/max';
}
```

#### 6.3.2 添加升级状态检测
```typescript
// 建议：在登录后验证订阅是否确实升级成功
const beforeTier = tokens?.rateLimitTier;
// ... 登录后 ...
const afterTier = newTokens?.rateLimitTier;
if (afterTier === beforeTier) {
  return 'Login successful, but subscription tier unchanged. Please complete the upgrade process on the website first.';
}
```

#### 6.3.3 优化 Max 20x 检测逻辑
- 当前逻辑依赖本地 token 缓存或 API 调用
- 建议增加缓存机制，避免频繁调用 profile API
- 考虑在登录流程中自动刷新订阅信息

#### 6.3.4 支持非交互式模式
- 当前 `/upgrade` 仅支持交互式模式（`local-jsx` 类型）
- 建议添加非交互式版本，支持 CI/CD 场景下的脚本化升级检查

### 6.4 测试建议

| 测试场景 | 验证点 |
|----------|--------|
| Max 20x 用户执行 /upgrade | 正确显示已是最高级别提示 |
| Enterprise 用户 | 命令不可见 |
| 浏览器打开失败 | 显示手动访问 URL 的提示 |
| 网络异常时获取 profile | 优雅降级，不阻塞升级流程 |
| 升级后登录 | 正确刷新 API key 和订阅状态 |

---

## 7. 附录：关键常量与配置

### 7.1 升级页面 URL
```typescript
const UPGRADE_URL = 'https://claude.ai/upgrade/max';
```

### 7.2 环境变量
| 变量名 | 用途 |
|--------|------|
| `DISABLE_UPGRADE_COMMAND` | 禁用 /upgrade 命令 |
| `BROWSER` | 覆盖默认浏览器 |

### 7.3 订阅层级常量
```typescript
const RATE_LIMIT_TIER_MAX_20X = 'default_claude_max_20x';
const ORG_TYPE_MAX = 'claude_max';
```

---

*文档生成时间: 2026-03-31*
*研究范围: src/commands/upgrade/ 及其直接依赖*
