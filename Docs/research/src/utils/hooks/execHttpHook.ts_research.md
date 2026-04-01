# execHttpHook.ts 研究文档

## 场景与职责

`execHttpHook.ts` 实现了 HTTP 类型的 Hook 执行器。HTTP Hook 允许通过向外部 HTTP 端点发送 POST 请求来执行验证逻辑，适用于与外部系统集成、调用 Webhook、或者使用外部服务进行验证的场景。

**核心职责：**
1. 执行 HTTP POST 请求到配置的 URL
2. 管理请求超时和取消信号
3. 支持环境变量插值（用于安全地传递密钥）
4. 实施 URL 白名单和 SSRF 防护
5. 支持沙箱代理和环境变量代理

**典型使用场景：**
- 调用外部 CI/CD 系统进行验证
- 发送事件到监控/日志服务
- 使用外部策略引擎进行权限检查
- 与内部企业系统集成

## 功能点目的

### HTTP Hook 配置类型

```typescript
type HttpHook = {
  type: 'http'
  url: string              // 目标 URL
  if?: string             // 条件过滤
  timeout?: number        // 超时时间（秒，默认600）
  headers?: Record<string, string>  // 自定义请求头
  allowedEnvVars?: string[]  // 允许插值的环境变量列表
  statusMessage?: string  // 状态消息
  once?: boolean          // 是否只执行一次
}
```

### 执行结果类型

```typescript
Promise<{
  ok: boolean              // 是否成功（2xx 状态码）
  statusCode?: number      // HTTP 状态码
  body: string            // 响应体
  error?: string          // 错误信息
  aborted?: boolean       // 是否被取消
}>
```

## 具体技术实现

### 默认超时

```typescript
const DEFAULT_HTTP_HOOK_TIMEOUT_MS = 10 * 60 * 1000 // 10 分钟
```

### URL 白名单检查

```typescript
const policy = getHttpHookPolicy()
if (policy.allowedUrls !== undefined) {
  const matched = policy.allowedUrls.some(p => urlMatchesPattern(hook.url, p))
  if (!matched) {
    const msg = `HTTP hook blocked: ${hook.url} does not match any pattern in allowedHttpHookUrls`
    return { ok: false, body: '', error: msg }
  }
}
```

**URL 模式匹配：**
```typescript
function urlMatchesPattern(url: string, pattern: string): boolean {
  const escaped = pattern.replace(/[.+?^${}()|[\]\\]/g, '\\$&')
  const regexStr = escaped.replace(/\*/g, '.*')
  return new RegExp(`^${regexStr}$`).test(url)
}
```

### 环境变量插值

```typescript
function interpolateEnvVars(
  value: string,
  allowedEnvVars: ReadonlySet<string>,
): string {
  const interpolated = value.replace(
    /\$\{([A-Z_][A-Z0-9_]*)\}|\$([A-Z_][A-Z0-9_]*)/g,
    (_, braced, unbraced) => {
      const varName = braced ?? unbraced
      if (!allowedEnvVars.has(varName)) {
        return ''  // 不在白名单中的变量替换为空
      }
      return process.env[varName] ?? ''
    },
  )
  return sanitizeHeaderValue(interpolated)
}
```

**安全考虑：**
- 只有明确列在 `allowedEnvVars` 中的变量才会被插值
- 其他变量引用会被替换为空字符串，防止密钥泄露
- 响应头值会被清理，防止 CRLF 注入攻击

### 主执行函数 execHttpHook

```typescript
export async function execHttpHook(
  hook: HttpHook,
  _hookEvent: HookEvent,
  jsonInput: string,
  signal?: AbortSignal,
): Promise<{ ok: boolean; statusCode?: number; body: string; error?: string; aborted?: boolean }>
```

**执行流程：**

1. **URL 白名单检查**
   ```typescript
   const policy = getHttpHookPolicy()
   if (policy.allowedUrls !== undefined) {
     const matched = policy.allowedUrls.some(p => urlMatchesPattern(hook.url, p))
     if (!matched) return { ok: false, body: '', error: msg }
   }
   ```

2. **超时设置**
   ```typescript
   const timeoutMs = hook.timeout ? hook.timeout * 1000 : DEFAULT_HTTP_HOOK_TIMEOUT_MS
   const { signal: combinedSignal, cleanup } = createCombinedAbortSignal(signal, { timeoutMs })
   ```

3. **请求头构建**
   ```typescript
   const headers: Record<string, string> = { 'Content-Type': 'application/json' }
   if (hook.headers) {
     const hookVars = hook.allowedEnvVars ?? []
     const effectiveVars = policy.allowedEnvVars !== undefined
       ? hookVars.filter(v => policy.allowedEnvVars!.includes(v))
       : hookVars
     const allowedEnvVars = new Set(effectiveVars)
     for (const [name, value] of Object.entries(hook.headers)) {
       headers[name] = interpolateEnvVars(value, allowedEnvVars)
     }
   }
   ```

4. **代理配置**
   ```typescript
   const sandboxProxy = await getSandboxProxyConfig()
   const envProxyActive = !sandboxProxy && getProxyUrl() !== undefined && !shouldBypassProxy(hook.url)
   ```

5. **HTTP 请求**
   ```typescript
   const response = await axios.post<string>(hook.url, jsonInput, {
     headers,
     signal: combinedSignal,
     responseType: 'text',
     validateStatus: () => true,  // 接受所有状态码
     maxRedirects: 0,             // 禁止重定向
     proxy: sandboxProxy ?? false,
     lookup: sandboxProxy || envProxyActive ? undefined : ssrfGuardedLookup,
   })
   ```

6. **结果处理**
   ```typescript
   return {
     ok: response.status >= 200 && response.status < 300,
     statusCode: response.status,
     body: response.data ?? '',
   }
   ```

### SSRF 防护

```typescript
// 当不使用代理时，使用 SSRF 防护的 DNS 查询
lookup: sandboxProxy || envProxyActive ? undefined : ssrfGuardedLookup
```

`ssrfGuardedLookup` 函数（在 `ssrfGuard.ts` 中定义）会：
- 阻止私有 IP 范围（10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16）
- 阻止链路本地地址（169.254.0.0/16）
- 允许回环地址（127.0.0.1, ::1）用于本地开发

### 沙箱代理支持

```typescript
async function getSandboxProxyConfig(): Promise<{ host: string; port: number; protocol: string } | undefined> {
  const { SandboxManager } = await import('../sandbox/sandbox-adapter.js')
  if (!SandboxManager.isSandboxingEnabled()) return undefined
  await SandboxManager.waitForNetworkInitialization()
  const proxyPort = SandboxManager.getProxyPort()
  if (!proxyPort) return undefined
  return { host: '127.0.0.1', port: proxyPort, protocol: 'http' }
}
```

## 关键代码路径与文件引用

### 依赖关系

**导入依赖：**
- `axios` - HTTP 客户端
- `src/entrypoints/agentSdkTypes.js` - `HookEvent`
- `../combinedAbortSignal.js` - `createCombinedAbortSignal`
- `../debug.js` - `logForDebugging`
- `../errors.js` - `errorMessage`
- `../proxy.js` - `getProxyUrl`, `shouldBypassProxy`
- `../settings/settings.js` - 获取设置（动态导入避免循环依赖）
- `../settings/types.js` - `HttpHook`
- `./ssrfGuard.js` - `ssrfGuardedLookup`

**被调用方：**
- `src/utils/hooks.ts` - 主 Hook 执行逻辑

### 安全策略来源

```typescript
function getHttpHookPolicy(): { allowedUrls: string[] | undefined; allowedEnvVars: string[] | undefined } {
  const settings = settingsModule.getInitialSettings()
  return {
    allowedUrls: settings.allowedHttpHookUrls,
    allowedEnvVars: settings.httpHookAllowedEnvVars,
  }
}
```

策略来自合并后的设置，支持：
- `allowedHttpHookUrls`: URL 白名单模式数组
- `httpHookAllowedEnvVars`: 允许插值的环境变量列表

## 依赖与外部交互

### 与设置系统的交互

通过动态导入避免静态导入循环：
```typescript
import * as settingsModule from '../settings/settings.js'
// ...
const settings = settingsModule.getInitialSettings()
```

### 与沙箱系统的交互

```typescript
const { SandboxManager } = await import('../sandbox/sandbox-adapter.js')
```

当沙箱启用时，HTTP 请求通过沙箱网络代理路由，代理会强制执行自己的域名白名单。

### 与代理系统的交互

支持通过环境变量配置的代理（HTTP_PROXY/HTTPS_PROXY）：
```typescript
const envProxyActive = !sandboxProxy && getProxyUrl() !== undefined && !shouldBypassProxy(hook.url)
```

当环境代理激活时，跳过 SSRF 防护（因为代理会执行 DNS 解析）。

### 与 SSRF 防护的交互

```typescript
lookup: sandboxProxy || envProxyActive ? undefined : ssrfGuardedLookup
```

只有在不使用任何代理时才启用 SSRF 防护。

## 风险、边界与改进建议

### 已知风险

1. **URL 白名单绕过**
   - 当前的模式匹配使用简单的通配符（`*`）
   - 可能无法覆盖所有绕过场景（如 DNS 重绑定）
   - 建议：使用更严格的 URL 解析和验证

2. **环境变量插值风险**
   - 虽然只允许白名单中的变量，但仍可能泄露敏感信息
   - 如果变量值本身包含敏感数据，会被发送到外部 URL

3. **请求体过大**
   - `jsonInput` 可能包含大量数据
   - 没有大小限制检查

4. **DNS 解析时间**
   - SSRF 防护需要额外的 DNS 查询
   - 可能增加请求延迟

### 边界情况

1. **URL 格式错误**
   - 如果 `hook.url` 不是有效的 URL，`axios.post` 会抛出异常
   - 被 catch 块捕获并返回错误结果

2. **空响应体**
   - 某些服务器可能返回空响应
   - `response.data` 会是空字符串

3. **网络分区**
   - 如果目标服务器不可达，会返回网络错误
   - 错误信息可能包含敏感的网络细节

4. **并发限制**
   - 没有限制并发 HTTP Hook 的数量
   - 大量并发可能导致资源耗尽

### 改进建议

1. **添加请求体大小限制**
   ```typescript
   const MAX_BODY_SIZE = 10 * 1024 * 1024 // 10MB
   if (jsonInput.length > MAX_BODY_SIZE) {
     return { ok: false, body: '', error: 'Request body too large' }
   }
   ```

2. **增强 URL 验证**
   ```typescript
   function validateUrl(url: string): boolean {
     try {
       const parsed = new URL(url)
       return ['http:', 'https:'].includes(parsed.protocol)
     } catch {
       return false
     }
   }
   ```

3. **添加请求超时细分**
   ```typescript
   const response = await axios.post(..., {
     timeout: timeoutMs,
     // 分别设置连接超时和读取超时
   })
   ```

4. **实现重试机制**
   ```typescript
   const MAX_RETRIES = 3
   for (let i = 0; i < MAX_RETRIES; i++) {
     try {
       return await axios.post(...)
     } catch (error) {
       if (i === MAX_RETRIES - 1) throw error
       await delay(1000 * Math.pow(2, i))  // 指数退避
     }
   }
   ```

5. **添加请求/响应日志**
   - 记录请求方法、URL、状态码
   - 用于调试和审计
   - 注意：不要记录敏感的头信息（如 Authorization）

6. **支持更多 HTTP 方法**
   - 当前只支持 POST
   - 可以扩展支持 GET、PUT、DELETE 等

7. **响应解析选项**
   - 当前只返回原始响应体
   - 可以添加 JSON 解析选项
