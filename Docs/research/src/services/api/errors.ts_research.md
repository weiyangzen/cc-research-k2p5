# errors.ts 深度研究文档

## 场景与职责

`errors.ts` 是 Claude Code 的 API 错误处理核心模块，负责：

1. **错误分类与转换**：将各种 API 错误（SDK 错误、HTTP 错误、连接错误）转换为标准化的内部错误消息
2. **用户友好错误消息**：根据错误类型生成适合展示给用户的错误提示
3. **错误分析工具**：提供错误类型检测、token 计数解析等辅助功能
4. **诊断日志**：记录工具使用不匹配等内部错误用于调试

该模块是 API 层与 UI 层之间的桥梁，确保错误信息既准确又易于理解。

## 功能点目的

### 1. 错误消息创建

`createAssistantAPIErrorMessage`（从 `utils/messages.js` 导入）用于创建标准化的错误消息对象。

### 2. 提示过长（Prompt Too Long）处理

- 检测提示过长错误
- 解析实际 token 数和限制 token 数
- 计算超出限制的 token 差距

### 3. 媒体大小错误处理

检测和处理图片/PDF 大小超限错误：
- 图片大小超限
- 多图片尺寸超限
- PDF 页数超限

### 4. 认证错误处理

处理各种认证相关错误：
- API Key 无效
- OAuth token 被撤销
- 组织未授权
- 组织被禁用
- CCR（Claude Code Remote）模式特殊处理

### 5. 速率限制处理

处理 429 速率限制错误：
- 解析新的统一速率限制头
- 超额使用状态检测
- 生成适当的错误消息

### 6. 工具使用错误诊断

记录和诊断 `tool_use`/`tool_result` 不匹配问题，用于追踪消息规范化中的 bug。

### 7. 错误分类

`classifyAPIError` 函数将错误分类为标准化类型，用于分析统计。

## 具体技术实现

### 核心常量定义

```typescript
export const API_ERROR_MESSAGE_PREFIX = 'API Error'
export const PROMPT_TOO_LONG_ERROR_MESSAGE = 'Prompt is too long'
export const CREDIT_BALANCE_TOO_LOW_ERROR_MESSAGE = 'Credit balance is too low'
export const INVALID_API_KEY_ERROR_MESSAGE = 'Not logged in · Please run /login'
export const INVALID_API_KEY_ERROR_MESSAGE_EXTERNAL = 'Invalid API key · Fix external API key'
export const ORG_DISABLED_ERROR_MESSAGE_ENV_KEY_WITH_OAUTH = 'Your ANTHROPIC_API_KEY belongs to a disabled organization · Unset the environment variable to use your subscription instead'
export const ORG_DISABLED_ERROR_MESSAGE_ENV_KEY = 'Your ANTHROPIC_API_KEY belongs to a disabled organization · Update or unset the environment variable'
export const TOKEN_REVOKED_ERROR_MESSAGE = 'OAuth token revoked · Please run /login'
export const CCR_AUTH_ERROR_MESSAGE = 'Authentication error · This may be a temporary network issue, please try again'
export const REPEATED_529_ERROR_MESSAGE = 'Repeated 529 Overloaded errors'
export const CUSTOM_OFF_SWITCH_MESSAGE = 'Opus is experiencing high load, please use /model to switch to Sonnet'
export const API_TIMEOUT_ERROR_MESSAGE = 'Request timed out'
export const OAUTH_ORG_NOT_ALLOWED_ERROR_MESSAGE = 'Your account does not have access to Claude Code. Please run /login.'
```

### 提示过长检测与解析

```typescript
export function isPromptTooLongMessage(msg: AssistantMessage): boolean

export function parsePromptTooLongTokenCounts(rawMessage: string): {
  actualTokens: number | undefined
  limitTokens: number | undefined
}

export function getPromptTooLongTokenGap(msg: AssistantMessage): number | undefined
```

**解析正则：**
```typescript
const match = rawMessage.match(
  /prompt is too long[^0-9]*(\d+)\s*tokens?\s*>\s*(\d+)/i,
)
```

### 媒体大小错误检测

```typescript
export function isMediaSizeError(raw: string): boolean {
  return (
    (raw.includes('image exceeds') && raw.includes('maximum')) ||
    (raw.includes('image dimensions exceed') && raw.includes('many-image')) ||
    /maximum of \d+ PDF pages/.test(raw)
  )
}

export function isMediaSizeErrorMessage(msg: AssistantMessage): boolean
```

### 核心错误处理函数：`getAssistantMessageFromError`

这是模块的核心函数，处理所有类型的 API 错误：

```typescript
export function getAssistantMessageFromError(
  error: unknown,
  model: string,
  options?: {
    messages?: Message[]
    messagesForAPI?: (UserMessage | AssistantMessage)[]
  },
): AssistantMessage
```

**处理流程（按优先级）：**

1. **SDK 超时错误**
   ```typescript
   if (error instanceof APIConnectionTimeoutError ||
       (error instanceof APIConnectionError && error.message.toLowerCase().includes('timeout'))) {
     return createAssistantAPIErrorMessage({
       content: API_TIMEOUT_ERROR_MESSAGE,
       error: 'unknown',
     })
   }
   ```

2. **图片大小/调整错误**（API 调用前抛出）
   ```typescript
   if (error instanceof ImageSizeError || error instanceof ImageResizeError) {
     return createAssistantAPIErrorMessage({
       content: getImageTooLargeErrorMessage(),
     })
   }
   ```

3. **Opus 紧急容量关闭**
   ```typescript
   if (error instanceof Error && error.message.includes(CUSTOM_OFF_SWITCH_MESSAGE)) {
     return createAssistantAPIErrorMessage({
       content: CUSTOM_OFF_SWITCH_MESSAGE,
       error: 'rate_limit',
     })
   }
   ```

4. **429 速率限制**
   - 解析 `anthropic-ratelimit-unified-representative-claim` 头
   - 解析 `anthropic-ratelimit-unified-overage-status` 头
   - 使用 `getRateLimitErrorMessage` 生成消息
   - 支持静默回退（`NO_RESPONSE_REQUESTED`）

5. **提示过长错误**（400/413）
   - Vertex 返回 413
   - 直接 API 返回 400
   - 提取原始错误到 `errorDetails`

6. **PDF 相关错误**
   - 页数超限
   - 密码保护
   - 无效 PDF

7. **图片大小错误**
   - 单图超限
   - 多图尺寸超限

8. **AFK 模式 Beta 头被拒绝**

9. **请求过大（413）**

10. **工具使用/结果并发错误**
    - `tool_use` 缺少对应 `tool_result`
    - 记录诊断日志到 Statsig

11. **重复 tool_use ID**

12. **无效模型名**
    - 订阅用户尝试使用 Opus
    - Ant 用户使用未授权模型

13. **余额不足**

14. **组织被禁用**
    - 检测环境变量中的 API Key
    - 区分有/无 OAuth 的情况

15. **X-API-Key 错误**
    - CCR 模式特殊处理
    - 区分外部/内部 API Key

16. **OAuth Token 被撤销**

17. **OAuth 组织未授权**

18. **通用 401/403 认证错误**

19. **Bedrock 特定错误**
    - 模型 ID 访问错误
    - 提供回退模型建议

20. **404 模型不存在**

21. **连接错误**
    - 使用 `formatAPIError` 获取详细信息

22. **通用错误回退**

### 工具使用不匹配诊断

```typescript
function logToolUseToolResultMismatch(
  toolUseId: string,
  messages: Message[],
  messagesForAPI: (UserMessage | AssistantMessage)[],
): void
```

**功能：**
- 在原始消息和规范化消息中查找 tool_use 位置
- 构建消息序列用于对比
- 记录到 Statsig 用于分析

### 3P 模型回退建议

```typescript
function get3PModelFallbackSuggestion(model: string): string | undefined
```

**回退链：**
- `opus-4-6` → `opus41`
- `sonnet-4-6` → `sonnet45`
- `sonnet-4-5` → `sonnet40`

### 错误分类

```typescript
export function classifyAPIError(error: unknown): string
```

**返回类型：**
- `aborted` - 请求被中止
- `api_timeout` - API 超时
- `repeated_529` - 重复 529 错误
- `capacity_off_switch` - 容量关闭
- `rate_limit` - 速率限制
- `prompt_too_long` - 提示过长
- `pdf_too_large` - PDF 过大
- `pdf_password_protected` - PDF 密码保护
- `image_too_large` - 图片过大
- `tool_use_mismatch` - 工具使用不匹配
- `unexpected_tool_result` - 意外工具结果
- `duplicate_tool_use_id` - 重复 tool_use ID
- `invalid_model` - 无效模型
- `credit_balance_low` - 余额不足
- `invalid_api_key` - 无效 API Key
- `token_revoked` - Token 被撤销
- `oauth_org_not_allowed` - OAuth 组织未授权
- `auth_error` - 通用认证错误
- `bedrock_model_access` - Bedrock 模型访问错误
- `server_error` - 服务器错误（5xx）
- `client_error` - 客户端错误（4xx）
- `ssl_cert_error` - SSL 证书错误
- `connection_error` - 连接错误
- `unknown` - 未知错误

### CCR 模式检测

```typescript
function isCCRMode(): boolean {
  return isEnvTruthy(process.env.CLAUDE_CODE_REMOTE)
}
```

CCR 模式下认证错误显示为临时网络问题而非登录提示。

## 关键代码路径与文件引用

### 依赖文件

| 文件 | 用途 |
|------|------|
| `@anthropic-ai/sdk` | SDK 错误类型 |
| `src/constants/betas.js` | `AFK_MODE_BETA_HEADER` |
| `src/entrypoints/agentSdkTypes.js` | `SDKAssistantMessageError` |
| `src/types/message.js` | 消息类型 |
| `src/utils/auth.js` | 认证相关函数 |
| `src/utils/messages.js` | `createAssistantAPIErrorMessage` |
| `src/utils/model/model.js` | 模型相关函数 |
| `src/utils/model/modelStrings.js` | 模型字符串 |
| `src/utils/model/providers.js` | `getAPIProvider` |
| `src/bootstrap/state.js` | `getIsNonInteractiveSession` |
| `src/constants/apiLimits.js` | PDF 限制常量 |
| `src/utils/envUtils.js` | `isEnvTruthy` |
| `src/utils/format.js` | `formatFileSize` |
| `src/utils/imageResizer.js` | `ImageResizeError` |
| `src/utils/imageValidation.js` | `ImageSizeError` |
| `src/services/analytics/index.js` | `logEvent` |
| `src/services/claudeAiLimits.js` | 速率限制相关 |
| `src/services/rateLimitMocking.js` | `shouldProcessRateLimits` |
| `src/services/api/errorUtils.js` | `extractConnectionErrorDetails`, `formatAPIError` |

### 被调用方

该模块被广泛使用，主要调用方包括：

- `src/services/api/claude.ts` - API 调用错误处理
- `src/services/api/logging.ts` - 错误日志分类
- `src/services/api/withRetry.ts` - 重试逻辑
- `src/utils/*.ts` - 各种工具函数

## 依赖与外部交互

### 外部依赖

| 包名 | 用途 |
|------|------|
| `@anthropic-ai/sdk` | SDK 错误类型 |

### 环境变量依赖

- `USER_TYPE` - 'ant' 或 'external'
- `ANTHROPIC_API_KEY` - 检测环境变量 API Key
- `CLAUDE_CODE_REMOTE` - CCR 模式检测
- `CLAUDE_CODE_USE_BEDROCK` - Bedrock 模式检测
- `ANTHROPIC_MODEL` - 模型覆盖检测

## 风险、边界与改进建议

### 已知风险

1. **字符串匹配脆弱性**：许多错误检测依赖错误消息字符串匹配，API 消息变化可能导致检测失败
2. **复杂条件判断**：错误处理逻辑复杂，条件分支众多，维护困难
3. **Ant 特定代码**：部分逻辑仅对 `USER_TYPE === 'ant'` 生效，外部用户可能看到不同的行为

### 边界情况

1. **错误消息为空**：代码处理了 `error.message` 为空的情况
2. **嵌套错误格式**：不同提供商的错误格式差异通过多层检查处理
3. **并发错误**：工具使用不匹配诊断可能在并发场景下产生竞争条件

### 改进建议

1. **错误代码标准化**：
   - 推动 API 返回标准化的错误代码而非依赖消息匹配
   - 使用错误类型枚举替代字符串比较

2. **错误处理重构**：
   - 将错误处理拆分为独立的策略类
   - 使用责任链模式处理错误

```typescript
interface ErrorHandler {
  canHandle(error: unknown): boolean
  handle(error: unknown, model: string): AssistantMessage
}
```

3. **更好的测试覆盖**：
   - 为每种错误类型添加单元测试
   - 使用模拟错误对象测试各种边界情况

4. **国际化**：
   - 错误消息支持多语言
   - 根据用户区域设置返回本地化消息

5. **错误恢复建议**：
   - 为更多错误类型提供自动恢复机制
   - 添加 `/doctor` 命令集成，自动诊断和修复问题

6. **遥测增强**：
   - 记录更多错误上下文信息
   - 添加错误恢复成功率指标
