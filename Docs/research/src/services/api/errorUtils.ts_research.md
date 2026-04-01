# errorUtils.ts 深度研究文档

## 场景与职责

`errorUtils.ts` 是 Claude Code API 错误处理的工具模块，专注于：

1. **连接错误分析**：从错误链中提取 SSL/TLS 错误、超时错误等连接层问题
2. **错误信息格式化**：将原始 API 错误转换为用户友好的错误消息
3. **HTML 内容清理**：处理 CloudFlare 等返回的 HTML 错误页面
4. **嵌套错误解析**：处理不同 API 提供商（Bedrock、Vertex 等）的错误格式差异

该模块作为 `errors.ts` 的底层支持，提供更细粒度的错误处理工具。

## 功能点目的

### 1. SSL/TLS 错误识别

企业用户常在 TLS 拦截代理（如 Zscaler）后遇到 SSL 证书错误。模块提供：
- SSL 错误代码集合定义
- 错误链遍历提取根因
- 用户友好的错误提示

### 2. 连接错误提取

从 SDK 包装的错误中提取底层连接错误信息：
- 错误代码（如 `ECONNRESET`, `ETIMEDOUT`）
- 错误消息
- SSL 错误标识

### 3. HTML 错误页面处理

API 网关（如 CloudFlare）可能返回 HTML 错误页面而非 JSON。模块提供：
- HTML 检测
- 标题提取
- 内容清理

### 4. 嵌套错误消息提取

不同 API 提供商的错误格式：
- **Bedrock/Proxy**：`{ error: { message: "..." } }`
- **标准 Anthropic API**：`{ error: { error: { message: "..." } } }`

## 具体技术实现

### SSL 错误代码定义

```typescript
const SSL_ERROR_CODES = new Set([
  // 证书验证错误
  'UNABLE_TO_VERIFY_LEAF_SIGNATURE',
  'UNABLE_TO_GET_ISSUER_CERT',
  'UNABLE_TO_GET_ISSUER_CERT_LOCALLY',
  'CERT_SIGNATURE_FAILURE',
  'CERT_NOT_YET_VALID',
  'CERT_HAS_EXPIRED',
  'CERT_REVOKED',
  'CERT_REJECTED',
  'CERT_UNTRUSTED',
  // 自签名证书错误
  'DEPTH_ZERO_SELF_SIGNED_CERT',
  'SELF_SIGNED_CERT_IN_CHAIN',
  // 链错误
  'CERT_CHAIN_TOO_LONG',
  'PATH_LENGTH_EXCEEDED',
  // 主机名/备用名错误
  'ERR_TLS_CERT_ALTNAME_INVALID',
  'HOSTNAME_MISMATCH',
  // TLS 握手错误
  'ERR_TLS_HANDSHAKE_TIMEOUT',
  'ERR_SSL_WRONG_VERSION_NUMBER',
  'ERR_SSL_DECRYPTION_FAILED_OR_BAD_RECORD_MAC',
])
```

### 连接错误提取

```typescript
export type ConnectionErrorDetails = {
  code: string
  message: string
  isSSLError: boolean
}

export function extractConnectionErrorDetails(
  error: unknown,
): ConnectionErrorDetails | null
```

**算法：**
1. 遍历错误链（通过 `cause` 属性）
2. 最大深度限制为 5，防止无限循环
3. 查找带有 `code` 属性的错误
4. 检查代码是否在 `SSL_ERROR_CODES` 集合中

```typescript
let current: unknown = error
const maxDepth = 5
let depth = 0

while (current && depth < maxDepth) {
  if (current instanceof Error && 'code' in current && typeof current.code === 'string') {
    const code = current.code
    const isSSLError = SSL_ERROR_CODES.has(code)
    return { code, message: current.message, isSSLError }
  }
  
  if (current instanceof Error && 'cause' in current && current.cause !== current) {
    current = current.cause
    depth++
  } else {
    break
  }
}
```

### SSL 错误提示

```typescript
export function getSSLErrorHint(error: unknown): string | null
```

返回可操作的提示：
```
SSL certificate error (${details.code}). If you are behind a corporate proxy or TLS-intercepting firewall, set NODE_EXTRA_CA_CERTS to your CA bundle path, or ask IT to allowlist *.anthropic.com. Run /doctor for details.
```

### HTML 内容清理

```typescript
function sanitizeMessageHTML(message: string): string
```

**逻辑：**
- 检测 `<!DOCTYPE html` 或 `<html`
- 尝试提取 `<title>` 标签内容
- 如果无法提取，返回空字符串

### API 错误格式化

```typescript
export function formatAPIError(error: APIError): string
```

**处理流程：**

1. **提取连接错误详情**
   ```typescript
   const connectionDetails = extractConnectionErrorDetails(error)
   ```

2. **超时错误**
   ```typescript
   if (code === 'ETIMEDOUT') {
     return 'Request timed out. Check your internet connection and proxy settings'
   }
   ```

3. **SSL 错误分类处理**
   - `UNABLE_TO_VERIFY_LEAF_SIGNATURE` / `UNABLE_TO_GET_ISSUER_CERT` / `UNABLE_TO_GET_ISSUER_CERT_LOCALLY`
     → "Unable to connect to API: SSL certificate verification failed..."
   - `CERT_HAS_EXPIRED` → "SSL certificate has expired"
   - `CERT_REVOKED` → "SSL certificate has been revoked"
   - `DEPTH_ZERO_SELF_SIGNED_CERT` / `SELF_SIGNED_CERT_IN_CHAIN`
     → "Self-signed certificate detected..."
   - `ERR_TLS_CERT_ALTNAME_INVALID` / `HOSTNAME_MISMATCH`
     → "SSL certificate hostname mismatch"
   - `CERT_NOT_YET_VALID` → "SSL certificate is not yet valid"

4. **通用连接错误**
   ```typescript
   if (error.message === 'Connection error.') {
     if (connectionDetails?.code) {
       return `Unable to connect to API (${connectionDetails.code})`
     }
     return 'Unable to connect to API. Check your internet connection'
   }
   ```

5. **消息清理和返回**
   ```typescript
   const sanitizedMessage = sanitizeAPIError(error)
   return sanitizedMessage !== error.message && sanitizedMessage.length > 0
     ? sanitizedMessage
     : error.message
   ```

### 嵌套错误消息提取

```typescript
type NestedAPIError = {
  error?: {
    message?: string
    error?: { message?: string }
  }
}

function extractNestedErrorMessage(error: APIError): string | null
```

**检查顺序（从深到浅）：**
1. `error.error.error.message` - 标准 Anthropic API
2. `error.error.message` - Bedrock 格式

## 关键代码路径与文件引用

### 依赖文件

| 文件 | 用途 |
|------|------|
| `@anthropic-ai/sdk` | `APIError` 类型 |

### 被调用方

| 文件 | 导入内容 |
|------|---------|
| `src/services/api/errors.ts` | `extractConnectionErrorDetails`, `formatAPIError` |
| `src/services/api/logging.ts` | `extractConnectionErrorDetails` |
| `src/services/api/withRetry.ts` | `extractConnectionErrorDetails` |

在 `errors.ts` 中的使用：
```typescript
import { extractConnectionErrorDetails, formatAPIError } from './errorUtils.js'
```

在 `logging.ts` 中的使用：
```typescript
import { extractConnectionErrorDetails } from './errorUtils.js'
```

在 `withRetry.ts` 中的使用：
```typescript
import { extractConnectionErrorDetails } from './errorUtils.js'
```

## 依赖与外部交互

### 外部依赖

| 包名 | 用途 |
|------|------|
| `@anthropic-ai/sdk` | `APIError` 类型定义 |

### 无环境变量依赖

该模块是纯工具函数，不依赖环境变量。

## 风险、边界与改进建议

### 已知风险

1. **SSL 错误代码不完整**：OpenSSL 错误代码集合可能不完整，新的 Node.js 版本可能引入新的错误代码
2. **HTML 解析简单**：使用正则匹配 `<title>`，对于复杂的 HTML 结构可能失效
3. **错误链深度限制**：最大深度 5 可能不足以遍历某些深层嵌套的错误

### 边界情况

1. **循环引用**：错误链中如果存在循环引用（`error.cause === error`），代码通过 `current.cause !== current` 检查避免无限循环
2. **非标准错误**：非 Error 对象或没有 `code` 属性的错误会被忽略
3. **空消息处理**：当 `error.message` 为空时，返回基于状态码的通用消息

### 改进建议

1. **更完整的 SSL 错误代码**：
   - 参考 Node.js 和 OpenSSL 文档补充更多错误代码
   - 考虑使用正则匹配 `ERR_SSL_*` 和 `ERR_TLS_*` 模式

2. **HTML 解析增强**：
   - 使用专门的 HTML 解析库（如 `node-html-parser`）
   - 或者使用更健壮的正则表达式

3. **错误链遍历优化**：
   - 使用 `WeakSet` 记录已访问的错误对象，更可靠地检测循环

```typescript
export function extractConnectionErrorDetails(
  error: unknown,
): ConnectionErrorDetails | null {
  if (!error || typeof error !== 'object') {
    return null
  }

  const visited = new WeakSet()
  let current: unknown = error

  while (current && typeof current === 'object') {
    if (visited.has(current)) break
    visited.add(current)
    
    // ... 其余逻辑
  }
  return null
}
```

4. **国际化支持**：
   - 错误消息目前都是英文，考虑添加多语言支持

5. **更详细的 SSL 诊断**：
   - 添加证书信息提取（如果可用）
   - 提供 `NODE_EXTRA_CA_CERTS` 设置指南的链接

6. **单元测试**：
   - 添加针对各种 SSL 错误代码的测试
   - 测试 HTML 清理功能
   - 测试嵌套错误提取

### 安全考虑

1. **错误信息泄露**：确保格式化的错误消息不包含敏感信息（如 API keys、内部路径等）
2. **HTML 注入**：虽然模块清理 HTML，但消费者应确保错误消息不会被直接渲染到 DOM 中而不经过适当的转义
