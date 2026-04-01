# OAuthFlowStep.tsx 深度研究文档

## 场景与职责

`OAuthFlowStep.tsx` 是 Claude CLI 中 `install-github-app` 命令的一个关键 React 组件，专门负责处理 OAuth 2.0 授权流程的 UI 交互。该组件用于为 GitHub Actions 设置创建长期有效的身份验证令牌（long-lived token）。

### 核心职责
1. **引导用户完成 OAuth 授权流程**：打开浏览器让用户登录 Claude 账户
2. **处理手动授权码输入**：当自动浏览器流程失败时，允许用户手动粘贴授权码
3. **管理 OAuth 状态机**：处理从启动、等待登录、处理中、成功到错误的完整状态流转
4. **令牌持久化**：成功获取 OAuth 令牌后保存到安全存储

### 在 install-github-app 流程中的位置
该组件在 `install-github-app.tsx` 主流程的 `oauth-flow` 步骤中被调用：
```tsx
case 'oauth-flow':
  return <OAuthFlowStep onSuccess={handleOAuthSuccess} onCancel={handleOAuthCancel} />;
```

用户选择 OAuth 方式获取 API Key 时，会进入此步骤。

---

## 功能点目的

### 1. 自动浏览器 OAuth 流程
- 自动打开浏览器跳转到 Claude.ai 授权页面
- 使用本地 HTTP 服务器监听回调（localhost callback）
- 支持 PKCE（Proof Key for Code Exchange）安全流程

### 2. 手动授权码回退
- 当浏览器无法自动打开时（如 SSH 环境、容器环境），显示手动输入选项
- 3 秒后显示 "Paste code here" 提示
- 支持用户粘贴格式为 `authorizationCode#state` 的完整回调 URL

### 3. URL 复制功能
- 用户输入 'c' 键可复制授权 URL 到剪贴板
- 使用 OSC 52 序列实现终端剪贴板集成
- 显示 "Copied!" 反馈 2 秒

### 4. 错误处理与重试
- 捕获并显示 OAuth 过程中的各种错误
- 支持重试机制（Enter 键重试，其他键取消）
- 保持之前的 URL 状态以便快速重试

---

## 具体技术实现

### 关键数据结构

#### OAuthStatus 状态联合类型
```typescript
type OAuthStatus = 
  | { state: 'starting' }
  | { state: 'waiting_for_login'; url: string }
  | { state: 'processing' }
  | { state: 'success'; token: string }
  | { state: 'error'; message: string; toRetry?: OAuthStatus }
  | { state: 'about_to_retry'; nextState: OAuthStatus };
```

该设计使用 TypeScript 的 discriminated union 模式，确保每个状态关联的正确数据。

#### 组件 Props
```typescript
interface OAuthFlowStepProps {
  onSuccess: (token: string) => void;  // 成功回调，传递 access token
  onCancel: () => void;                 // 取消回调
}
```

### 核心流程实现

#### 1. OAuth 流程启动 (startOAuth)
```typescript
const startOAuth = useCallback(async () => {
  // 清理旧定时器
  timersRef.current.forEach(timer => clearTimeout(timer));
  timersRef.current.clear();
  
  try {
    const result = await oauthService.startOAuthFlow(async url => {
      setOAuthStatus({ state: 'waiting_for_login', url });
      // 3秒后显示粘贴提示
      const timer = setTimeout(setShowPastePrompt, 3000, true);
      timersRef.current.add(timer);
    }, {
      loginWithClaudeAi: true,
      inferenceOnly: true,  // 仅推理权限，长期令牌
      expiresIn: 365 * 24 * 60 * 60  // 1年有效期
    });
    
    // 保存令牌（不执行 performLogout）
    saveOAuthTokensIfNeeded(result);
    
    // 延迟显示成功状态并回调
    // ...
  } catch (err) {
    // 错误处理...
  }
}, [oauthService, onSuccess]);
```

**关键设计决策**：
- 使用 `inferenceOnly: true` 请求仅包含 `user:inference` scope 的令牌
- 设置 1 年超长有效期（`expiresIn: 31536000`）
- 直接调用 `saveOAuthTokensIfNeeded` 而非 `installOAuthTokens`，避免执行 `performLogout` 破坏用户现有会话

#### 2. 手动授权码处理
```typescript
async function handleSubmitCode(value: string, url: string) {
  try {
    // 期望格式: "authorizationCode#state"
    const [authorizationCode, state] = value.split('#');
    if (!authorizationCode || !state) {
      setOAuthStatus({
        state: 'error',
        message: 'Invalid code. Please make sure the full code was copied',
        toRetry: { state: 'waiting_for_login', url }
      });
      return;
    }
    
    logEvent('tengu_oauth_manual_entry', {});
    oauthService.handleManualAuthCodeInput({ authorizationCode, state });
  } catch (err) {
    // 错误处理...
  }
}
```

#### 3. 剪贴板复制功能
```typescript
useEffect(() => {
  if (pastedCode === 'c' && oauthStatus.state === 'waiting_for_login' 
      && showPastePrompt && !urlCopied) {
    void setClipboard(oauthStatus.url).then(raw => {
      if (raw) process.stdout.write(raw);
      setUrlCopied(true);
      // 2秒后重置状态
      urlCopiedTimerRef.current = setTimeout(setUrlCopied, 2000, false);
    });
    setPastedCode('');  // 清空输入
  }
}, [pastedCode, oauthStatus, showPastePrompt, urlCopied]);
```

### 定时器管理策略
组件使用 `timersRef`（Set<NodeJS.Timeout>）集中管理所有定时器：
- 启动新流程时清理所有旧定时器
- 组件卸载时清理所有定时器
- 单独的 `urlCopiedTimerRef` 用于 URL 复制反馈，避免被流程重启清除

---

## 关键代码路径与文件引用

### 直接依赖
| 文件路径 | 用途 |
|---------|------|
| `src/services/oauth/index.ts` | `OAuthService` 类，处理核心 OAuth 流程 |
| `src/utils/auth.ts` | `saveOAuthTokensIfNeeded` 函数，保存 OAuth 令牌 |
| `src/services/analytics/index.js` | `logEvent` 分析事件上报 |
| `src/components/design-system/KeyboardShortcutHint.tsx` | 键盘快捷键提示组件 |
| `src/components/Spinner.tsx` | 加载动画组件 |
| `src/components/TextInput.tsx` | 文本输入组件 |
| `src/hooks/useTerminalSize.ts` | 获取终端尺寸 |
| `src/ink/termio/osc.ts` | `setClipboard` OSC 52 剪贴板操作 |
| `src/ink.ts` | `Box`, `Link`, `Text` 等 Ink UI 组件 |

### 调用方
- `src/commands/install-github-app/install-github-app.tsx`：主流程控制器，在 `oauth-flow` 步骤渲染此组件

### 被调用方（OAuthService 深入）
- `src/services/oauth/auth-code-listener.ts`：本地 HTTP 服务器监听 OAuth 回调
- `src/services/oauth/client.ts`：OAuth API 客户端（构建授权 URL、交换令牌）
- `src/services/oauth/crypto.ts`：PKCE 加密辅助（生成 code_verifier, code_challenge）

---

## 依赖与外部交互

### OAuth 2.0 + PKCE 流程
1. **生成 PKCE 参数**：`crypto.generateCodeVerifier()` / `generateCodeChallenge()`
2. **构建授权 URL**：`client.buildAuthUrl()` 包含 `code_challenge`, `state`, `redirect_uri`
3. **打开浏览器**：`openBrowser()` 自动打开授权页面
4. **监听回调**：`AuthCodeListener` 在 localhost 启动 HTTP 服务器
5. **交换令牌**：`client.exchangeCodeForTokens()` 用授权码换取 access/refresh token
6. **获取用户信息**：`client.fetchProfileInfo()` 获取订阅类型、速率限制等级

### 令牌存储
通过 `saveOAuthTokensIfNeeded()` 将令牌保存到系统安全存储：
- macOS: Keychain
- Linux: Secret Service API (libsecret)
- Windows: Windows Credential API
- 回退: 加密文件存储 (`~/.claude/.credentials.json`)

### 分析事件
| 事件名 | 触发时机 |
|-------|---------|
| `tengu_oauth_manual_entry` | 用户手动输入授权码 |
| `tengu_oauth_error` | OAuth 流程出错 |

---

## 风险、边界与改进建议

### 已知风险

#### 1. 定时器内存泄漏风险
**问题**：虽然使用 `timersRef` 集中管理，但在快速状态切换时可能存在竞态条件。

**缓解**：组件卸载时清理所有定时器，但需确保 `useEffect` 的 cleanup 函数正确执行。

#### 2. 剪贴板操作失败
**问题**：`setClipboard` 依赖 OSC 52 序列，在某些终端模拟器中可能不工作。

**当前处理**：失败静默，用户看不到 "Copied!" 反馈。

#### 3. 手动授权码格式依赖
**问题**：严格依赖 `authorizationCode#state` 格式，用户可能只复制 code 部分。

**当前处理**：显示错误消息并允许重试。

### 边界情况

#### 1. 无浏览器环境（SSH/容器）
- 自动流程会失败，但手动回退会在 3 秒后自动显示
- 用户可复制 URL 到本地浏览器，然后粘贴回调 URL

#### 2. 端口占用
- `AuthCodeListener` 会尝试找可用端口（通常 3000+）
- 如果所有端口都被占用，流程会报错

#### 3. 令牌有效期
- 请求 1 年有效期，但实际由服务端决定
- 如果服务端返回更短有效期，组件不会警告

### 改进建议

#### 1. 增强剪贴板反馈
```typescript
// 建议：添加复制失败提示
setClipboard(url).then(
  () => setUrlCopied(true),
  () => setCopyError('Press Ctrl+C to copy the URL manually')
);
```

#### 2. 授权码格式容错
```typescript
// 建议：支持仅粘贴 code 部分，自动提取 state
const handleSubmitCode = (value: string) => {
  // 如果是完整 URL，提取 code 和 state
  if (value.includes('?')) {
    const url = new URL(value);
    const code = url.searchParams.get('code');
    const state = url.searchParams.get('state');
    // ...
  }
  // 原有逻辑...
};
```

#### 3. 添加超时处理
当前没有全局超时，用户可能永远卡在 "waiting_for_login" 状态。建议添加 5 分钟全局超时。

#### 4. 改进错误分类
当前所有错误都显示相同格式，建议根据错误类型（网络错误、用户取消、服务端错误）显示不同帮助信息。

#### 5. 支持 QR Code
对于无浏览器环境，显示 QR Code 让用户手机扫描可能比复制 URL 更方便。

### 测试建议
- 模拟 `openBrowser` 失败场景
- 测试手动授权码输入的各种格式
- 测试组件快速挂载/卸载（定时器清理）
- 测试网络中断时的错误处理
