# auth-code-listener.ts 深度研究文档

## 场景与职责

`AuthCodeListener` 是一个临时本地 HTTP 服务器，专门用于在 OAuth 2.0 授权码流程中捕获浏览器重定向回调。它是 Claude Code CLI 实现 OAuth 自动登录的关键组件。

### 核心职责
1. **监听 OAuth 回调**: 在本地启动 HTTP 服务器，监听 OAuth 提供商（Claude.ai/Console）的授权码回调
2. **捕获授权码**: 从回调 URL 中提取 `code` 和 `state` 参数
3. **CSRF 防护**: 验证 state 参数防止跨站请求伪造攻击
4. **浏览器重定向**: 成功或失败后向浏览器返回适当的重定向响应
5. **双模式支持**: 支持自动流程（浏览器自动回调）和手动流程（用户复制粘贴授权码）

### 使用场景
- 用户执行 `/login` 或 `claude auth login` 命令时
- 需要获取 Claude.ai 或 Console 的 OAuth 访问令牌时
- 支持两种授权方式：
  - **自动流程**: 打开浏览器，用户授权后自动重定向回 localhost
  - **手动流程**: 在无浏览器环境中，用户手动复制授权码

---

## 功能点目的

### 1. 本地 HTTP 服务器管理
- **动态端口分配**: 使用端口 0 让操作系统分配可用端口，避免端口冲突
- **单例监听**: 每个 OAuth 流程创建一个监听器实例
- **生命周期管理**: 明确的服务器启动、运行、关闭流程

### 2. 授权码捕获与验证
- **回调路径匹配**: 可配置的回调路径（默认 `/callback`）
- **参数提取**: 从 URL 查询参数中提取 `code` 和 `state`
- **State 验证**: 将接收到的 state 与预期值比对，防止 CSRF 攻击

### 3. 浏览器交互
- **成功重定向**: 根据授权范围决定跳转到 Claude.ai 或 Console 的成功页面
- **错误处理**: 在验证失败时返回 400 错误页面
- **挂起响应**: 保持 HTTP 响应对象，允许异步完成重定向

### 4. 流程协调
- **Promise 模式**: 使用 Promise 异步等待授权码到达
- **并发安全**: 处理自动和手动流程的竞态条件
- **清理机制**: 确保服务器资源被正确释放

---

## 具体技术实现

### 关键数据结构

```typescript
class AuthCodeListener {
  private localServer: Server           // Node.js HTTP 服务器实例
  private port: number = 0              // 监听的端口号
  private promiseResolver: ((authorizationCode: string) => void) | null = null
  private promiseRejecter: ((error: Error) => void) | null = null
  private expectedState: string | null = null           // CSRF 防护的 state 值
  private pendingResponse: ServerResponse | null = null // 待处理的 HTTP 响应
  private callbackPath: string          // 回调路径，默认 '/callback'
}
```

### 核心流程

#### 1. 服务器启动流程
```
start(port?: number) -> Promise<number>
  ↓
创建 HTTP 服务器 (createServer)
  ↓
监听指定端口或 OS 分配端口 (listen)
  ↓
返回实际监听的端口号
```

#### 2. 授权等待流程
```
waitForAuthorization(state, onReady) -> Promise<string>
  ↓
存储 resolve/reject 回调和预期 state
  ↓
设置请求处理器 (handleRedirect)
  ↓
调用 onReady 回调（通常打开浏览器）
  ↓
等待 handleRedirect 被调用
  ↓
验证 code 和 state
  ↓
resolve 返回授权码
```

#### 3. 请求处理流程
```
handleRedirect(req, res)
  ↓
解析 URL
  ↓
检查路径是否匹配 callbackPath
  ↓
提取 code 和 state 参数
  ↓
调用 validateAndRespond
  ↓
验证 code 存在且 state 匹配
  ↓
存储 res 到 pendingResponse
  ↓
resolve Promise 返回 code
```

#### 4. 成功重定向流程
```
handleSuccessRedirect(scopes, customHandler?)
  ↓
检查 pendingResponse 是否存在
  ↓
如果有 customHandler，使用自定义处理器
  ↓
否则根据 scopes 判断使用哪个成功页面
  ↓
发送 HTTP 302 重定向响应
```

### 关键代码路径

#### 服务器启动与端口绑定
```typescript
// 行 37-52
async start(port?: number): Promise<number> {
  return new Promise((resolve, reject) => {
    this.localServer.once('error', err => {
      reject(new Error(`Failed to start OAuth callback server: ${err.message}`))
    })

    // 端口 0 让 OS 分配可用端口
    this.localServer.listen(port ?? 0, 'localhost', () => {
      const address = this.localServer.address() as AddressInfo
      this.port = address.port
      resolve(this.port)
    })
  })
}
```

#### State 验证与安全检查
```typescript
// 行 152-175
private validateAndRespond(
  authCode: string | undefined,
  state: string | undefined,
  res: ServerResponse,
): void {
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

  // 存储响应对象供后续重定向使用
  this.pendingResponse = res
  this.resolve(authCode)
}
```

#### 成功页面重定向逻辑
```typescript
// 行 80-105
handleSuccessRedirect(scopes: string[], customHandler?: Function): void {
  if (!this.pendingResponse) return

  if (customHandler) {
    customHandler(this.pendingResponse, scopes)
    this.pendingResponse = null
    logEvent('tengu_oauth_automatic_redirect', { custom_handler: true })
    return
  }

  // 根据授权范围选择成功页面
  const successUrl = shouldUseClaudeAIAuth(scopes)
    ? getOauthConfig().CLAUDEAI_SUCCESS_URL
    : getOauthConfig().CONSOLE_SUCCESS_URL

  this.pendingResponse.writeHead(302, { Location: successUrl })
  this.pendingResponse.end()
  this.pendingResponse = null
}
```

---

## 依赖与外部交互

### 直接依赖

| 模块 | 路径 | 用途 |
|------|------|------|
| http | Node.js 内置 | 创建 HTTP 服务器 |
| net | Node.js 内置 | 获取 AddressInfo 类型 |
| logEvent | src/services/analytics/index.js | 记录分析事件 |
| getOauthConfig | ../../constants/oauth.js | 获取 OAuth 配置（成功页面 URL） |
| logError | ../../utils/log.js | 错误日志记录 |
| shouldUseClaudeAIAuth | ./client.js | 判断是否使用 Claude.ai 授权 |

### 被调用方

| 调用方 | 路径 | 用途 |
|--------|------|------|
| OAuthService | ./index.ts | 创建实例并管理 OAuth 流程 |

### 配置依赖

通过 `getOauthConfig()` 获取以下配置：
- `CLAUDEAI_SUCCESS_URL`: Claude.ai 授权成功页面
- `CONSOLE_SUCCESS_URL`: Console 授权成功页面

---

## 风险、边界与改进建议

### 安全风险

1. **State 验证绕过风险**
   - **问题**: state 为 `null` 时验证会失败，但代码中没有明确禁止 null state 的创建
   - **建议**: 在构造函数或 waitForAuthorization 中强制要求非空 state

2. **端口占用竞争**
   - **问题**: 虽然使用 OS 分配端口，但在高并发场景下仍可能遇到端口耗尽
   - **缓解**: 当前实现已使用端口 0 让 OS 分配，风险较低

3. **未验证的回调路径**
   - **问题**: callbackPath 由调用方传入，没有验证格式
   - **建议**: 添加路径格式验证，防止路径遍历攻击

### 边界情况

1. **并发请求处理**
   - 服务器只处理第一个匹配的回调请求，后续请求返回 404
   - 这是设计意图，防止重放攻击

2. **浏览器超时**
   - 如果用户长时间不完成授权，Promise 会一直保持 pending
   - **建议**: 添加超时机制

3. **进程终止清理**
   - `close()` 方法会被调用来清理资源，但在异常终止时可能泄漏
   - **缓解**: 已通过 `registerCleanup` 在进程退出时清理

### 改进建议

1. **添加超时机制**
```typescript
// 建议添加
async waitForAuthorization(state: string, onReady: () => Promise<void>, timeoutMs = 300000): Promise<string> {
  return new Promise((resolve, reject) => {
    const timeout = setTimeout(() => {
      this.close()
      reject(new Error('OAuth authorization timeout'))
    }, timeoutMs)
    
    this.promiseResolver = (code) => {
      clearTimeout(timeout)
      resolve(code)
    }
    // ...
  })
}
```

2. **增强错误页面**
   - 当前错误只返回纯文本，建议返回 HTML 页面提升用户体验
   - 可复用 Claude.ai/Console 的错误页面样式

3. **日志增强**
   - 添加更多调试日志，便于排查 OAuth 流程问题
   - 记录回调 URL 的 origin 和路径（注意脱敏）

4. **IPv6 支持**
   - 当前只监听 `localhost`，在纯 IPv6 环境可能有问题
   - 建议检测并支持 `::1`

### 测试要点

1. **正常流程测试**: 验证完整的授权码捕获流程
2. **State 不匹配测试**: 验证 CSRF 防护有效性
3. **并发请求测试**: 验证多个请求的处理行为
4. **端口冲突测试**: 验证端口占用时的错误处理
5. **自定义处理器测试**: 验证 customHandler 参数
