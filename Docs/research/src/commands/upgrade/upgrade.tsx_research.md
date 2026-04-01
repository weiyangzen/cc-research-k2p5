# 研究文档: src/commands/upgrade/upgrade.tsx

## 场景与职责

`src/commands/upgrade/upgrade.tsx` 是 Claude Code CLI 中 `/upgrade` 命令的实际实现文件。该组件负责处理用户升级到 Claude Max 订阅计划的完整流程，包括检查当前订阅状态、打开浏览器引导用户完成升级、以及升级后的重新登录流程。

**核心职责：**
1. 检查用户当前是否已经是最高级别的 Max 订阅（20x 速率限制）
2. 打开浏览器跳转到 Claude.ai 的升级页面
3. 引导用户完成升级后的重新登录流程
4. 处理各种错误情况（浏览器打开失败、网络错误等）

**使用场景：**
- 用户希望从 Pro/Team 升级到 Max 订阅
- 用户希望获得更高的 API 速率限制
- 用户需要更多的 Opus 模型使用额度

---

## 功能点目的

### 1. 订阅状态检查

在打开升级页面之前，系统会检查用户是否已经是最高级别的 Max 订阅：

```typescript
// 检查用户是否已经在最高 Max 计划（20x）
if (isClaudeAISubscriber()) {
  const tokens = getClaudeAIOAuthTokens();
  let isMax20x = false;
  if (tokens?.subscriptionType && tokens?.rateLimitTier) {
    isMax20x = tokens.subscriptionType === 'max' && tokens.rateLimitTier === 'default_claude_max_20x';
  } else if (tokens?.accessToken) {
    const profile = await getOauthProfileFromOauthToken(tokens.accessToken);
    isMax20x = profile?.organization?.organization_type === 'claude_max' && 
               profile?.organization?.rate_limit_tier === 'default_claude_max_20x';
  }
  if (isMax20x) {
    setTimeout(onDone, 0, 'You are already on the highest Max subscription plan...');
    return null;
  }
}
```

**检查逻辑：**
1. 首先检查本地缓存的 token 中的 `subscriptionType` 和 `rateLimitTier`
2. 如果本地信息不完整，调用 OAuth Profile API 获取最新信息
3. 如果已经是 Max 20x 用户，显示提示信息并结束命令

### 2. 浏览器引导升级

```typescript
const url = 'https://claude.ai/upgrade/max';
await openBrowser(url);
```

- 打开系统默认浏览器
- 跳转到 Claude.ai 的 Max 升级页面
- 用户需要在网页端完成支付和订阅流程

### 3. 升级后重新登录

```typescript
return <Login startingMessage={'Starting new login following /upgrade. Exit with Ctrl-C to use existing account.'} 
              onDone={success => {
                context.onChangeAPIKey();
                onDone(success ? 'Login successful' : 'Login interrupted');
              }} />;
```

升级完成后，系统会：
1. 显示登录组件，引导用户重新登录
2. 重新登录后刷新 API Key 和认证状态
3. 通知用户登录成功或中断

---

## 具体技术实现

### 关键数据结构

#### OAuth Tokens 结构
```typescript
// src/services/oauth/types.ts
interface OAuthTokens {
  accessToken: string;
  refreshToken: string | null;
  expiresAt: number | null;
  scopes: string[];
  subscriptionType: 'max' | 'enterprise' | 'team' | 'pro' | null;
  rateLimitTier: string | null;
}
```

#### OAuth Profile Response 结构
```typescript
// src/services/oauth/types.ts
interface OAuthProfileResponse {
  organization: {
    uuid: string;
    organization_type: string;
    rate_limit_tier: string;
    // ...
  };
  // ...
}
```

#### LocalJSXCommandContext 结构
```typescript
// src/types/command.ts
type LocalJSXCommandContext = ToolUseContext & {
  setMessages: (updater: (prev: Message[]) => Message[]) => void;
  onChangeAPIKey: () => void;
  // ... 其他字段
};
```

### 核心函数流程

```typescript
export async function call(
  onDone: LocalJSXCommandOnDone, 
  context: LocalJSXCommandContext
): Promise<React.ReactNode | null> {
  try {
    // 1. 检查是否已经是最高级别订阅
    const isMax20x = await checkIfMax20x();
    if (isMax20x) {
      notifyUserAlreadyMax();
      return null;
    }
    
    // 2. 打开浏览器引导升级
    await openBrowser('https://claude.ai/upgrade/max');
    
    // 3. 显示登录组件等待用户重新登录
    return <Login ... />;
    
  } catch (error) {
    // 4. 错误处理
    handleError(error);
    return null;
  }
}
```

### 订阅级别检查详解

```
isMax20x 判断逻辑:
├── 本地 Token 检查 (优先)
│   ├── tokens.subscriptionType === 'max'
│   └── tokens.rateLimitTier === 'default_claude_max_20x'
│
└── OAuth Profile API 检查 (fallback)
    ├── profile.organization.organization_type === 'claude_max'
    └── profile.organization.rate_limit_tier === 'default_claude_max_20x'
```

---

## 关键代码路径与文件引用

### 直接依赖

| 文件路径 | 用途 |
|---------|------|
| `src/commands.js` | `LocalJSXCommandContext` 类型定义 |
| `src/services/oauth/getOauthProfile.js` | `getOauthProfileFromOauthToken()` 获取 OAuth 用户信息 |
| `src/types/command.js` | `LocalJSXCommandOnDone` 类型定义 |
| `src/utils/auth.js` | `getClaudeAIOAuthTokens()`, `isClaudeAISubscriber()` |
| `src/utils/browser.js` | `openBrowser()` 打开浏览器 |
| `src/utils/log.js` | `logError()` 错误日志 |
| `../login/login.js` | `Login` 组件用于重新登录 |

### 调用关系图

```
upgrade.tsx:call()
├── isClaudeAISubscriber() 
│   └── src/utils/auth.ts:isClaudeAISubscriber()
│       └── shouldUseClaudeAIAuth()
│
├── getClaudeAIOAuthTokens()
│   └── src/utils/auth.ts:getClaudeAIOAuthTokens()
│       └── getSecureStorage().read()
│
├── getOauthProfileFromOauthToken()
│   └── src/services/oauth/getOauthProfile.ts
│       └── axios.get('/api/oauth/profile')
│
├── openBrowser()
│   └── src/utils/browser.ts
│       └── execFileNoThrow('open' | 'xdg-open' | 'rundll32')
│
└── Login 组件
    └── src/commands/login/login.tsx
        └── ConsoleOAuthFlow 组件
```

### 相关代码路径

```
用户输入 /upgrade
    ↓
src/commands/upgrade/index.ts (命令定义)
    ↓
懒加载 ./upgrade.js → upgrade.tsx
    ↓
call() 函数执行
    ├── 检查 isClaudeAISubscriber()
    ├── 获取 getClaudeAIOAuthTokens()
    ├── 条件调用 getOauthProfileFromOauthToken()
    ├── 打开浏览器 openBrowser()
    └── 渲染 Login 组件
```

---

## 依赖与外部交互

### 导入依赖详解

```typescript
import * as React from 'react';
import type { LocalJSXCommandContext } from '../../commands.js';
import { getOauthProfileFromOauthToken } from '../../services/oauth/getOauthProfile.js';
import type { LocalJSXCommandOnDone } from '../../types/command.js';
import { getClaudeAIOAuthTokens, isClaudeAISubscriber } from '../../utils/auth.js';
import { openBrowser } from '../../utils/browser.js';
import { logError } from '../../utils/log.js';
import { Login } from '../login/login.js';
```

### 外部服务交互

| 服务 | 交互方式 | 目的 |
|-----|---------|------|
| Claude.ai OAuth API | HTTP GET `/api/oauth/profile` | 获取用户组织和订阅信息 |
| 系统浏览器 | 子进程调用 (`open`/`xdg-open`/`rundll32`) | 打开升级页面 |
| 安全存储 | 文件系统/Keychain | 读取 OAuth tokens |

### OAuth Profile API 调用

```typescript
// src/services/oauth/getOauthProfile.ts
export async function getOauthProfileFromOauthToken(
  accessToken: string,
): Promise<OAuthProfileResponse | undefined> {
  const endpoint = `${getOauthConfig().BASE_API_URL}/api/oauth/profile`;
  try {
    const response = await axios.get<OAuthProfileResponse>(endpoint, {
      headers: {
        Authorization: `Bearer ${accessToken}`,
        'Content-Type': 'application/json',
      },
      timeout: 10000,
    });
    return response.data;
  } catch (error) {
    logError(error as Error);
  }
}
```

### 浏览器打开机制

```typescript
// src/utils/browser.ts
export async function openBrowser(url: string): Promise<boolean> {
  validateUrl(url);  // 安全校验：仅允许 http/https
  
  const browserEnv = process.env.BROWSER;
  const platform = process.platform;

  if (platform === 'win32') {
    if (browserEnv) {
      const { code } = await execFileNoThrow(browserEnv, [`"${url}"`]);
      return code === 0;
    }
    const { code } = await execFileNoThrow('rundll32', ['url,OpenURL', url]);
    return code === 0;
  } else {
    const command = browserEnv || (platform === 'darwin' ? 'open' : 'xdg-open');
    const { code } = await execFileNoThrow(command, [url]);
    return code === 0;
  }
}
```

---

## 风险、边界与改进建议

### 潜在风险

1. **网络请求阻塞**
   - `getOauthProfileFromOauthToken()` 是同步网络请求，可能阻塞 UI
   - 如果 API 响应慢（10秒超时），用户会看到无响应状态
   - **建议：** 添加加载状态提示

2. **Token 过期**
   - 如果用户的 access token 在调用时已过期，profile API 会返回 401
   - 当前代码只是静默记录错误，不会自动刷新 token
   - **建议：** 在调用前检查并刷新 token

3. **浏览器打开失败**
   - `openBrowser` 可能失败（无浏览器、WSL 环境、SSH 会话等）
   - 当前错误处理只显示通用消息，未提供手动链接
   - **建议：** 在浏览器打开失败时显示可点击的 URL

4. **竞态条件**
   - 用户可能在浏览器中完成升级后，不立即重新登录
   - 如果用户继续使用当前会话，可能仍然使用旧的速率限制
   - **建议：** 添加会话刷新机制或定期检查订阅状态

### 边界情况

| 场景 | 当前行为 | 潜在问题 |
|-----|---------|---------|
| 已经是 Max 20x | 显示提示并退出 | 正确行为 |
| Token 过期 | 静默失败，可能误判为非 Max | 可能允许重复升级 |
| 浏览器打开失败 | 显示错误消息 | 用户无法继续升级流程 |
| 用户取消登录 | 显示 "Login interrupted" | 正确行为 |
| 网络不可用 | 可能超时或报错 | 用户体验不佳 |
| WSL/无 GUI 环境 | 浏览器打开失败 | 需要提供替代方案 |

### 改进建议

1. **增强错误处理和用户引导**

```typescript
// 建议改进
try {
  const opened = await openBrowser(url);
  if (!opened) {
    return (
      <Text>
        Could not open browser automatically. Please visit:{' '}
        <Link url={url}>{url}</Link>
      </Text>
    );
  }
} catch (error) {
  logError(error as Error);
  return (
    <Text color="red">
      Failed to open browser. Please manually visit: {url}
    </Text>
  );
}
```

2. **添加加载状态**

```typescript
// 建议添加
const [isChecking, setIsChecking] = React.useState(true);

React.useEffect(() => {
  checkSubscription().then(() => setIsChecking(false));
}, []);

if (isChecking) {
  return <Spinner message="Checking subscription status..." />;
}
```

3. **Token 自动刷新**

```typescript
// 在调用 profile API 前刷新 token
if (tokens?.accessToken) {
  await checkAndRefreshOAuthTokenIfNeeded();
  // 刷新后再获取最新 token
  const freshTokens = getClaudeAIOAuthTokens();
  // ...
}
```

4. **支持非交互式环境**

```typescript
// 检测无 GUI 环境，提供替代方案
if (process.env.SSH_CLIENT || !process.env.DISPLAY) {
  return (
    <Text>
      Please visit the following URL to upgrade:
      {'\n'}{url}
      {'\n\n'}After upgrading, run /login to refresh your session.
    </Text>
  );
}
```

5. **添加遥测事件**

```typescript
// 记录升级流程的关键节点
logEvent('tengu_upgrade_started', { currentTier: subscriptionType });
logEvent('tengu_upgrade_browser_opened', { success: opened });
logEvent('tengu_upgrade_login_completed', { success });
```

### 测试建议

1. **单元测试场景：**
   - Max 20x 用户被正确识别并阻止重复升级
   - Token 过期时的错误处理
   - 浏览器打开成功/失败的场景
   - 登录成功/取消的流程

2. **集成测试场景：**
   - 完整的升级流程 E2E 测试
   - 与 OAuth 服务的集成
   - 与登录组件的集成

3. **边界测试：**
   - 无网络连接
   - 无效/过期的 token
   - 各种订阅类型的组合
   - 不同操作系统下的浏览器打开
