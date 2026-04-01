# withRetry.ts 深度研究文档

## 1. 场景与职责

### 1.1 核心定位
`withRetry.ts` 是 Claude Code CLI 的 API 调用重试机制核心模块，负责封装所有与 Anthropic API (及第三方提供商如 Bedrock/Vertex) 的交互，提供智能重试、错误处理、认证刷新和降级策略。

### 1.2 使用场景
- **主查询循环**: `query.ts` 中的模型调用通过 `claude.ts` 间接使用 `withRetry`
- **API 密钥验证**: `verifyApiKey()` 函数使用重试机制验证密钥有效性
- **非流式回退**: 当流式请求失败时，使用 `executeNonStreamingRequest` 进行重试
- **后台任务**: Agent、compact、session_memory 等后台查询源的重试处理

### 1.3 架构位置
```
query.ts (查询主循环)
  └── claude.ts (API 调用封装)
        └── withRetry.ts (重试逻辑核心)
              ├── client.ts (Anthropic 客户端创建)
              ├── auth.ts (认证刷新)
              └── errors.ts (错误处理)
```

## 2. 功能点目的

### 2.1 核心功能列表

| 功能 | 目的 | 触发条件 |
|------|------|----------|
| 指数退避重试 | 避免雪崩效应，给服务端恢复时间 | API 返回 5xx、429、529 等可重试错误 |
| 认证自动刷新 | 处理 OAuth token 过期、API key 失效 | 401/403 错误 |
| Fast Mode 降级 | 在容量不足时自动切换到标准模式 | 429/529 + fast mode 激活 |
| 模型回退 | Opus 模型过载时降级到 Sonnet | 连续 3 次 529 错误 |
| 持久化重试 | 无人值守模式下的长时间重试 | `CLAUDE_CODE_UNATTENDED_RETRY` 启用 |
| 连接错误恢复 | 处理 ECONNRESET/EPIPE 等连接错误 | 连接异常后禁用 keep-alive 并重试 |
| 上下文溢出处理 | 自动调整 max_tokens 以适应上下文限制 | 400 错误包含上下文溢出信息 |

### 2.2 重试决策矩阵

```typescript
// 关键决策点 (shouldRetry 函数)
- Mock 错误: 永不重试
- 持久模式 + (429|529): 总是重试
- CCR 模式 + (401|403): 总是重试 (视为临时故障)
- overloaded_error (消息包含): 总是重试
- 上下文溢出错误: 总是重试 (带调整)
- x-should-retry: true + (非订阅者|企业用户): 重试
- x-should-retry: false + 5xx + Ant 用户: 仍重试
- 连接错误 (APIConnectionError): 总是重试
- 408 (超时): 重试
- 409 (锁超时): 重试
- 429 (限流): 非订阅者或企业用户重试
- 401: 清除缓存后重试
- 403 "token revoked": 重试
- 5xx: 重试
```

## 3. 具体技术实现

### 3.1 核心数据结构

```typescript
// 重试上下文 - 在重试过程中传递状态
interface RetryContext {
  maxTokensOverride?: number  // 上下文溢出后调整的最大 token 数
  model: string               // 当前使用的模型
  thinkingConfig: ThinkingConfig  // 思考模式配置
  fastMode?: boolean          // 是否启用 fast mode
}

// 重试选项
interface RetryOptions {
  maxRetries?: number         // 最大重试次数 (默认 10)
  model: string               // 主模型
  fallbackModel?: string      // 回退模型 (如 Opus->Sonnet)
  thinkingConfig: ThinkingConfig
  fastMode?: boolean
  signal?: AbortSignal        // 用于取消请求
  querySource?: QuerySource   // 查询来源 (决定 529 重试策略)
  initialConsecutive529Errors?: number  // 预置的 529 错误计数
}
```

### 3.2 关键常量定义

```typescript
const DEFAULT_MAX_RETRIES = 10           // 默认最大重试次数
const FLOOR_OUTPUT_TOKENS = 3000         // 上下文溢出后的最小输出 token
const MAX_529_RETRIES = 3                // 触发模型回退前的最大 529 错误数
const BASE_DELAY_MS = 500                // 退避基数 (首次重试等待 500ms)

// 持久化重试模式 (无人值守)
const PERSISTENT_MAX_BACKOFF_MS = 5 * 60 * 1000   // 最大退避 5 分钟
const PERSISTENT_RESET_CAP_MS = 6 * 60 * 60 * 1000 // 重置上限 6 小时
const HEARTBEAT_INTERVAL_MS = 30_000     // 心跳间隔 30 秒

// Fast Mode 降级阈值
const DEFAULT_FAST_MODE_FALLBACK_HOLD_MS = 30 * 60 * 1000  // 30 分钟
const SHORT_RETRY_THRESHOLD_MS = 20 * 1000                 // 20 秒
const MIN_COOLDOWN_MS = 10 * 60 * 1000                     // 10 分钟
```

### 3.3 核心流程: withRetry 生成器

```typescript
export async function* withRetry<T>(
  getClient: () => Promise<Anthropic>,      // 延迟创建客户端
  operation: (client: Anthropic, attempt: number, context: RetryContext) => Promise<T>,
  options: RetryOptions,
): AsyncGenerator<SystemAPIErrorMessage, T>  // 产出错误消息，返回最终结果
```

**执行流程:**

1. **初始化阶段**
   - 计算 `maxRetries` (环境变量可覆盖)
   - 初始化 `RetryContext`
   - 设置 `consecutive529Errors` 计数器

2. **尝试循环** (for attempt = 1 to maxRetries+1)
   - 检查 `signal.aborted`，若中止抛出 `APIUserAbortError`
   - 记录 fast mode 状态 (用于后续降级判断)

3. **预请求检查**
   - Ant 用户: 检查 mock 限流 (`checkMockRateLimitError`)
   - 处理陈旧连接: 若上次错误为 ECONNRESET/EPIPE，禁用 keep-alive

4. **客户端获取**
   - 首次尝试或认证错误后: 调用 `getClient()` 获取新客户端
   - 401/OAuth token 被撤销: 调用 `handleOAuth401Error` 刷新 token

5. **执行操作**
   - 调用 `operation(client, attempt, retryContext)`
   - 成功: 返回结果
   - 失败: 进入错误处理

6. **错误处理**
   - 记录调试日志
   - Fast Mode 处理 (见 3.4)
   - 529 错误处理 (见 3.5)
   - 判断是否应该重试 (`shouldRetry`)
   - 计算退避延迟 (`getRetryDelay`)
   - 持久化模式: 分块睡眠并产出心跳消息
   - 普通模式: 睡眠后产出错误消息

### 3.4 Fast Mode 降级逻辑

```typescript
if (wasFastModeActive && !isPersistentRetryEnabled() && 
    error instanceof APIError && (error.status === 429 || is529Error(error))) {
  
  // 1. 检查是否因超额使用被拒绝
  const overageReason = error.headers?.get('anthropic-ratelimit-unified-overage-disabled-reason')
  if (overageReason) {
    handleFastModeOverageRejection(overageReason)  // 永久禁用 fast mode
    retryContext.fastMode = false
    continue  // 立即重试
  }

  // 2. 短延迟: 等待后保持 fast mode 重试 (保留缓存)
  const retryAfterMs = getRetryAfterMs(error)
  if (retryAfterMs !== null && retryAfterMs < SHORT_RETRY_THRESHOLD_MS) {
    await sleep(retryAfterMs, options.signal, { abortError })
    continue
  }

  // 3. 长延迟/未知: 触发冷却期，切换到标准模式
  const cooldownMs = Math.max(retryAfterMs ?? DEFAULT_FAST_MODE_FALLBACK_HOLD_MS, MIN_COOLDOWN_MS)
  triggerFastModeCooldown(Date.now() + cooldownMs, is529Error(error) ? 'overloaded' : 'rate_limit')
  retryContext.fastMode = false
  continue
}
```

### 3.5 529 错误与模型回退

```typescript
if (is529Error(error) && 
    (process.env.FALLBACK_FOR_ALL_PRIMARY_MODELS || 
     (!isClaudeAISubscriber() && isNonCustomOpusModel(options.model)))) {
  
  consecutive529Errors++
  
  if (consecutive529Errors >= MAX_529_RETRIES) {
    if (options.fallbackModel) {
      // 触发模型回退 (如 Opus -> Sonnet)
      throw new FallbackTriggeredError(options.model, options.fallbackModel)
    }
    
    // 外部用户: 抛出特殊错误提示切换模型
    if (process.env.USER_TYPE === 'external' && !process.env.IS_SANDBOX) {
      throw new CannotRetryError(new Error(REPEATED_529_ERROR_MESSAGE), retryContext)
    }
  }
}
```

### 3.6 退避延迟计算

```typescript
export function getRetryDelay(
  attempt: number,
  retryAfterHeader?: string | null,
  maxDelayMs = 32000,
): number {
  // 优先使用服务器指定的 Retry-After
  if (retryAfterHeader) {
    const seconds = parseInt(retryAfterHeader, 10)
    if (!isNaN(seconds)) return seconds * 1000
  }

  // 指数退避 + 抖动
  const baseDelay = Math.min(BASE_DELAY_MS * Math.pow(2, attempt - 1), maxDelayMs)
  const jitter = Math.random() * 0.25 * baseDelay
  return baseDelay + jitter
}
```

**退避示例:**
| 尝试次数 | 基础延迟 | 最大延迟 | 抖动范围 |
|---------|---------|---------|---------|
| 1 | 500ms | 500ms | 0-125ms |
| 2 | 1000ms | 1000ms | 0-250ms |
| 3 | 2000ms | 2000ms | 0-500ms |
| 4 | 4000ms | 4000ms | 0-1000ms |
| 5+ | 8000ms+ | 32000ms | 0-2000ms+ |

### 3.7 持久化重试模式

当 `CLAUDE_CODE_UNATTENDED_RETRY` 启用且遇到 429/529 时:

```typescript
if (persistent) {
  persistentAttempt++
  
  // 检查限流重置时间戳
  const resetDelay = getRateLimitResetDelayMs(error)
  delayMs = resetDelay ?? Math.min(
    getRetryDelay(persistentAttempt, retryAfter, PERSISTENT_MAX_BACKOFF_MS),
    PERSISTENT_RESET_CAP_MS
  )

  // 分块睡眠以保持心跳
  let remaining = delayMs
  while (remaining > 0) {
    if (options.signal?.aborted) throw new APIUserAbortError()
    yield createSystemAPIErrorMessage(error, remaining, reportedAttempt, maxRetries)
    const chunk = Math.min(remaining, HEARTBEAT_INTERVAL_MS)
    await sleep(chunk, options.signal, { abortError })
    remaining -= chunk
  }
  
  // 防止 for 循环终止
  if (attempt >= maxRetries) attempt = maxRetries
}
```

### 3.8 上下文溢出处理

当 API 返回 400 且消息包含 "input length and `max_tokens` exceed context limit":

```typescript
const regex = /input length and `max_tokens` exceed context limit: (\d+) \+ (\d+) > (\d+)/
const match = error.message.match(regex)

if (match) {
  const inputTokens = parseInt(match[1], 10)
  const maxTokens = parseInt(match[2], 10)
  const contextLimit = parseInt(match[3], 10)
  
  const safetyBuffer = 1000
  const availableContext = Math.max(0, contextLimit - inputTokens - safetyBuffer)
  
  // 确保有足够 token 用于思考 + 至少 1 个输出 token
  const minRequired = (thinkingConfig.type === 'enabled' ? thinkingConfig.budgetTokens : 0) + 1
  const adjustedMaxTokens = Math.max(FLOOR_OUTPUT_TOKENS, availableContext, minRequired)
  
  retryContext.maxTokensOverride = adjustedMaxTokens
  continue  // 使用调整后的 token 数重试
}
```

## 4. 关键代码路径与文件引用

### 4.1 入口调用链

```
src/query.ts:893
  └── catch (innerError) {
        if (innerError instanceof FallbackTriggeredError && fallbackModel) {
          // 处理模型回退
        }
      }

src/services/api/claude.ts:843
  └── executeNonStreamingRequest()
        └── withRetry() 调用

src/services/api/claude.ts:543
  └── verifyApiKey()
        └── withRetry() 调用
```

### 4.2 核心依赖文件

| 文件 | 用途 |
|------|------|
| `src/services/api/client.ts` | 创建 Anthropic/Bedrock/Vertex 客户端 |
| `src/services/api/errors.ts` | 错误分类和用户友好错误消息生成 |
| `src/services/api/errorUtils.ts` | 连接错误详情提取 (SSL/TLS 错误识别) |
| `src/services/rateLimitMocking.ts` | Ant 内部限流模拟 (/mock-limits 命令) |
| `src/utils/auth.ts` | OAuth/API Key 认证管理和刷新 |
| `src/utils/fastMode.ts` | Fast Mode 状态管理和降级逻辑 |
| `src/utils/sleep.ts` | 可中止的睡眠函数 |
| `src/utils/messages.ts` | 系统错误消息创建 |
| `src/utils/model/model.ts` | 模型检测 (isNonCustomOpusModel) |
| `src/utils/model/providers.ts` | 提供商检测和统计 |
| `src/services/analytics/index.ts` | 事件日志记录 |
| `src/services/analytics/growthbook.ts` | 功能开关检查 |
| `src/utils/proxy.ts` | Keep-alive 禁用功能 |
| `src/utils/aws.ts` | AWS 凭证错误检测 |

### 4.3 错误类定义

```typescript
// 不可重试错误包装器
export class CannotRetryError extends Error {
  constructor(
    public readonly originalError: unknown,
    public readonly retryContext: RetryContext,
  ) {
    super(errorMessage(originalError))
    this.name = 'RetryError'
    if (originalError instanceof Error && originalError.stack) {
      this.stack = originalError.stack
    }
  }
}

// 模型回退触发信号
export class FallbackTriggeredError extends Error {
  constructor(
    public readonly originalModel: string,
    public readonly fallbackModel: string,
  ) {
    super(`Model fallback triggered: ${originalModel} -> ${fallbackModel}`)
    this.name = 'FallbackTriggeredError'
  }
}
```

## 5. 依赖与外部交互

### 5.1 外部依赖

```typescript
// Anthropic SDK
import type Anthropic from '@anthropic-ai/sdk'
import {
  APIConnectionError,
  APIError,
  APIUserAbortError,
} from '@anthropic-ai/sdk'

// 构建时特性标志
import { feature } from 'bun:bundle'
```

### 5.2 环境变量依赖

| 环境变量 | 用途 |
|----------|------|
| `CLAUDE_CODE_MAX_RETRIES` | 覆盖默认最大重试次数 |
| `CLAUDE_CODE_UNATTENDED_RETRY` | 启用持久化重试模式 |
| `CLAUDE_CODE_DISABLE_FAST_MODE` | 禁用 Fast Mode |
| `FALLBACK_FOR_ALL_PRIMARY_MODELS` | 对所有主模型启用回退 |
| `USER_TYPE` | 区分 ant/external 用户行为 |
| `IS_SANDBOX` | 沙盒模式检测 |
| `CLAUDE_CODE_USE_BEDROCK` | Bedrock 提供商检测 |
| `CLAUDE_CODE_USE_VERTEX` | Vertex 提供商检测 |
| `CLAUDE_CODE_REMOTE` | CCR (Claude Code Remote) 模式 |

### 5.3 API 响应头处理

```typescript
// 限流相关头
'anthropic-ratelimit-unified-representative-claim'  // 限流类型
'anthropic-ratelimit-unified-overage-status'        // 超额使用状态
'anthropic-ratelimit-unified-overage-disabled-reason' // 超额禁用原因
'anthropic-ratelimit-unified-reset'                 // 限流重置时间戳
'x-should-retry'                                    // 服务器重试建议
'retry-after'                                       // 标准重试等待时间
```

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 529 错误检测脆弱性
```typescript
// 当前实现依赖消息字符串匹配
return (
  error.status === 529 ||
  (error.message?.includes('"type":"overloaded_error"') ?? false)
)
```
**风险**: SDK 错误消息格式变更会导致 529 检测失效。
**缓解**: 代码注释明确记录了此风险，依赖集成测试捕获。

#### 6.1.2 Fast Mode 未启用检测
```typescript
// TODO: 等待 API 提供专用响应头
function isFastModeNotEnabledError(error: unknown): boolean {
  return (
    error.status === 400 &&
    (error.message?.includes('Fast mode is not enabled') ?? false)
  )
}
```
**风险**: 错误消息文案变更会导致检测失效。

#### 6.1.3 持久化重试的无限循环风险
```typescript
// 持久化模式下，attempt 被钳制在 maxRetries，但 persistentAttempt 持续增长
if (attempt >= maxRetries) attempt = maxRetries
```
**风险**: 若服务器持续返回 429/529 且无 Retry-After 头，退避会达到 5 分钟上限并持续重试。
**缓解**: 这是设计行为 (无人值守模式)，但需确保调用方有外部超时控制。

### 6.2 边界条件

| 场景 | 行为 |
|------|------|
| querySource 为 undefined | 保守策略: 529 错误会重试 |
| 后台查询源 (如 summaries) | 529 错误立即放弃，避免级联放大 |
| 连续 529 达到 MAX_529_RETRIES | 触发模型回退或抛出 CannotRetryError |
| OAuth token 刷新失败 | 抛出 CannotRetryError，外层引导用户重新登录 |
| ECONNRESET 后禁用 keep-alive | 全局生效，影响后续所有请求 |
| 上下文溢出后可用 token < FLOOR_OUTPUT_TOKENS | 直接抛出错误，不重试 |

### 6.3 改进建议

#### 6.3.1 高优先级
1. **API 头标准化**: 推动后端提供 `x-fast-mode-rejected` 专用头，替代字符串匹配
2. **529 状态码标准化**: 确保 SDK 始终传递 529 状态码，消除消息匹配依赖
3. **细粒度退避策略**: 根据限流类型 (5小时/7天/Opus专用) 应用不同退避策略

#### 6.3.2 中优先级
4. **连接池隔离**: 当前 ECONNRESET 后全局禁用 keep-alive，可考虑按端点隔离
5. **重试指标暴露**: 添加 `onRetry` 回调，供调用方实时观测重试状态
6. **退避策略可配置**: 允许通过环境变量调整 BASE_DELAY_MS 和 maxDelayMs

#### 6.3.3 低优先级
7. **单元测试覆盖**: 当前重试逻辑重度依赖集成测试，建议添加更多单元测试
8. **类型安全增强**: `RetryContext` 的 `maxTokensOverride` 可考虑改为不可变更新
9. **文档生成**: 重试策略决策树复杂，建议生成可视化流程图

### 6.4 测试建议

关键测试场景:
- 各 HTTP 状态码的重试行为验证
- Fast Mode 降级触发和恢复
- 模型回退触发和消息清理
- OAuth token 刷新流程
- 持久化模式心跳产出
- 上下文溢出自动调整
- 连接错误后的 keep-alive 禁用
- Mock 限流命令的正确拦截
