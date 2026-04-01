# mock-limits 命令深度研究文档

## 场景与职责

`mock-limits` 是 Anthropic 内部员工（`USER_TYPE === 'ant'`）专用的调试命令，用于在开发和测试环境中模拟各种 Claude AI 速率限制场景，而无需实际触发真实的 API 限制。该命令主要用于：

1. **内部测试**: 测试不同速率限制场景下的用户体验
2. **演示/演示**: 为产品演示模拟各种限制状态
3. **开发调试**: 验证速率限制处理逻辑的正确性
4. **回归测试**: 确保限制相关的 UI 组件和错误处理在各种场景下正常工作

**重要限制**:
- 仅对 `USER_TYPE === 'ant'` 用户可用
- 命令本身是一个 stub（`isEnabled: () => false, isHidden: true`）
- 实际功能通过服务层 (`mockRateLimits.ts`) 直接暴露
- 通过环境变量 `CLAUDE_MOCK_HEADERLESS_429` 可在非交互模式下使用

## 功能点目的

### 核心功能

| 功能 | 目的 | 实现位置 |
|------|------|----------|
| 场景模拟 | 预定义20+种速率限制场景 | `mockRateLimits.ts` |
| 头部注入 | 模拟 API 响应头 | `rateLimitMocking.ts` |
| 计费权限模拟 | 测试管理员/非管理员视图 | `billing.ts` |
| 订阅类型模拟 | 测试不同订阅层级 | `auth.ts` |
| Fast Mode 限制 | 测试快速模式速率限制 | `mockRateLimits.ts` |

### 支持的场景 (MockScenario)

```typescript
type MockScenario =
  | 'normal'                    // 正常状态
  | 'session-limit-reached'     // 5小时会话限制
  | 'approaching-weekly-limit'  // 接近7天限制
  | 'weekly-limit-reached'      // 7天限制已触发
  | 'overage-active'            // 超额使用激活
  | 'overage-warning'           // 超额使用警告
  | 'overage-exhausted'         // 超额使用耗尽
  | 'out-of-credits'            // 信用额度耗尽
  | 'org-zero-credit-limit'     // 组织零信用限制
  | 'org-spend-cap-hit'         // 组织支出上限
  | 'member-zero-credit-limit'  // 成员零信用限制
  | 'seat-tier-zero-credit-limit' // 席位层级零限制
  | 'opus-limit'                // Opus 模型限制
  | 'opus-warning'              // Opus 警告
  | 'sonnet-limit'              // Sonnet 模型限制
  | 'sonnet-warning'            // Sonnet 警告
  | 'fast-mode-limit'           // 快速模式限制
  | 'fast-mode-short-limit'     // 快速模式短限制
  | 'extra-usage-required'      // 需要额外使用额度
  | 'clear'                     // 清除模拟
```

## 具体技术实现

### 1. 核心数据结构

#### MockHeaders 类型定义
```typescript
// src/services/mockRateLimits.ts:12-41
type MockHeaders = {
  'anthropic-ratelimit-unified-status'?: 'allowed' | 'allowed_warning' | 'rejected'
  'anthropic-ratelimit-unified-reset'?: string
  'anthropic-ratelimit-unified-representative-claim'?: 'five_hour' | 'seven_day' | 'seven_day_opus' | 'seven_day_sonnet'
  'anthropic-ratelimit-unified-overage-status'?: 'allowed' | 'allowed_warning' | 'rejected'
  'anthropic-ratelimit-unified-overage-reset'?: string
  'anthropic-ratelimit-unified-overage-disabled-reason'?: OverageDisabledReason
  'anthropic-ratelimit-unified-fallback'?: 'available'
  'anthropic-ratelimit-unified-fallback-percentage'?: string
  'retry-after'?: string
  // 早期警告利用率头部
  'anthropic-ratelimit-unified-5h-utilization'?: string
  'anthropic-ratelimit-unified-5h-reset'?: string
  'anthropic-ratelimit-unified-5h-surpassed-threshold'?: string
  'anthropic-ratelimit-unified-7d-utilization'?: string
  'anthropic-ratelimit-unified-7d-reset'?: string
  'anthropic-ratelimit-unified-7d-surpassed-threshold'?: string
  'anthropic-ratelimit-unified-overage-utilization'?: string
  'anthropic-ratelimit-unified-overage-surpassed-threshold'?: string
}
```

#### 状态管理
```typescript
// src/services/mockRateLimits.ts:82-97
let mockHeaders: MockHeaders = {}
let mockEnabled = false
let mockHeaderless429Message: string | null = null
let mockSubscriptionType: SubscriptionType | null = null
let mockFastModeRateLimitDurationMs: number | null = null
let mockFastModeRateLimitExpiresAt: number | null = null

// 跟踪超出限制的列表
type ExceededLimit = {
  type: 'five_hour' | 'seven_day' | 'seven_day_opus' | 'seven_day_sonnet'
  resetsAt: number // Unix 时间戳
}
let exceededLimits: ExceededLimit[] = []
```

### 2. 关键流程

#### 场景设置流程
```typescript
// src/services/mockRateLimits.ts:321-600
export function setMockRateLimitScenario(scenario: MockScenario): void {
  if (process.env.USER_TYPE !== 'ant') return
  
  if (scenario === 'clear') {
    mockHeaders = {}
    mockHeaderless429Message = null
    mockEnabled = false
    return
  }
  
  mockEnabled = true
  const fiveHoursFromNow = Math.floor(Date.now() / 1000) + 5 * 3600
  const sevenDaysFromNow = Math.floor(Date.now() / 1000) + 7 * 24 * 3600
  
  mockHeaders = {}
  mockHeaderless429Message = null
  
  switch (scenario) {
    case 'session-limit-reached':
      exceededLimits = [{ type: 'five_hour', resetsAt: fiveHoursFromNow }]
      updateRepresentativeClaim()
      mockHeaders['anthropic-ratelimit-unified-status'] = 'rejected'
      break
    // ... 其他场景
  }
}
```

#### 头部应用流程
```typescript
// src/services/rateLimitMocking.ts:19-27
export function processRateLimitHeaders(
  headers: globalThis.Headers,
): globalThis.Headers {
  // 仅为使用 /mock-limits 命令的 Ant 员工应用模拟
  if (shouldProcessMockLimits()) {
    return applyMockHeaders(headers)
  }
  return headers
}

// src/services/mockRateLimits.ts:689-709
export function applyMockHeaders(
  headers: globalThis.Headers,
): globalThis.Headers {
  const mock = getMockHeaders()
  if (!mock) {
    return headers
  }
  
  // 创建新的 Headers 对象（保留原始头部）
  const newHeaders = new globalThis.Headers(headers)
  
  // 应用模拟头部（覆盖原始值）
  Object.entries(mock).forEach(([key, value]) => {
    if (value !== undefined) {
      newHeaders.set(key, value)
    }
  })
  
  return newHeaders
}
```

#### 速率限制检查流程
```typescript
// src/services/rateLimitMocking.ts:42-132
export function checkMockRateLimitError(
  currentModel: string,
  isFastModeActive?: boolean,
): APIError | null {
  if (!shouldProcessMockLimits()) {
    return null
  }
  
  // 检查无头部 429 消息
  const headerlessMessage = getMockHeaderless429Message()
  if (headerlessMessage) {
    return new APIError(429, { error: { type: 'rate_limit_error', message: headerlessMessage } }, ...)
  }
  
  const mockHeaders = getMockHeaders()
  if (!mockHeaders) return null
  
  // 检查 Opus 特定限制
  const isOpusLimit = rateLimitType === 'seven_day_opus'
  const isUsingOpus = currentModel.includes('opus')
  if (isOpusLimit && !isUsingOpus) {
    return null // 模拟真实 API 行为：非 Opus 模型可回退到 Sonnet
  }
  
  // 检查 Fast Mode 限制
  if (isMockFastModeRateLimitScenario()) {
    const fastModeHeaders = checkMockFastModeRateLimit(isFastModeActive)
    if (fastModeHeaders === null) return null
    return new APIError(429, ..., fastModeHeaders)
  }
  
  // 检查是否应该抛出 429
  const shouldThrow429 = status === 'rejected' && (!overageStatus || overageStatus === 'rejected')
  
  if (shouldThrow429) {
    return new APIError(429, ..., mockHeaders)
  }
  
  return null
}
```

### 3. API 错误处理集成

```typescript
// src/services/api/errors.ts:465-558
if (
  error instanceof APIError &&
  error.status === 429 &&
  shouldProcessRateLimits(isClaudeAISubscriber())
) {
  // 检查新的多限制头部 API
  const rateLimitType = error.headers?.get?.('anthropic-ratelimit-unified-representative-claim')
  const overageStatus = error.headers?.get?.('anthropic-ratelimit-unified-overage-status')
  
  if (rateLimitType || overageStatus) {
    const limits: ClaudeAILimits = { status: 'rejected', ... }
    
    // 从头部提取限制信息
    const resetHeader = error.headers?.get?.('anthropic-ratelimit-unified-reset')
    if (resetHeader) limits.resetsAt = Number(resetHeader)
    if (rateLimitType) limits.rateLimitType = rateLimitType
    if (overageStatus) limits.overageStatus = overageStatus
    
    // 使用新的消息格式
    const specificErrorMessage = getRateLimitErrorMessage(limits, model)
    if (specificErrorMessage) {
      return createAssistantAPIErrorMessage({
        content: specificErrorMessage,
        error: 'rate_limit',
      })
    }
    
    // 回退机制静默处理（例如 Opus -> Sonnet 回退）
    return createAssistantAPIErrorMessage({
      content: NO_RESPONSE_REQUESTED,
      error: 'rate_limit',
    })
  }
}
```

### 4. 重试逻辑集成

```typescript
// src/services/api/withRetry.ts:201-210
// 检查模拟速率限制（Ant 员工使用 /mock-limits 命令）
if (process.env.USER_TYPE === 'ant') {
  const mockError = checkMockRateLimitError(
    retryContext.model,
    wasFastModeActive,
  )
  if (mockError) {
    throw mockError
  }
}

// src/services/api/withRetry.ts:696-700
function shouldRetry(error: APIError): boolean {
  // 从不重试模拟错误 - 它们来自 /mock-limits 命令用于测试
  if (isMockRateLimitError(error)) {
    return false
  }
  // ...
}
```

## 关键代码路径与文件引用

### 核心文件

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `src/commands/mock-limits/index.js` | 命令 stub 定义 | 默认导出（禁用状态） |
| `src/services/mockRateLimits.ts` | 模拟逻辑核心 | `setMockRateLimitScenario`, `applyMockHeaders`, `getMockHeaders` |
| `src/services/rateLimitMocking.ts` | 模拟 facade | `processRateLimitHeaders`, `checkMockRateLimitError`, `shouldProcessMockLimits` |
| `src/services/claudeAiLimits.ts` | 真实限制处理 | `extractQuotaStatusFromHeaders`, `checkQuotaStatus` |
| `src/services/rateLimitMessages.ts` | 消息生成 | `getRateLimitErrorMessage`, `getRateLimitWarning`, `getUsingOverageText` |

### 集成点

```
API 请求流程:
  src/services/api/withRetry.ts:201
    → checkMockRateLimitError() [在请求前检查]
    
API 响应处理:
  src/services/claudeAiLimits.ts:454-485
    → extractQuotaStatusFromHeaders()
      → processRateLimitHeaders() [应用模拟头部]
        → applyMockHeaders()
          
错误处理:
  src/services/api/errors.ts:465-558
    → getRateLimitErrorMessage() [生成错误消息]
      
UI 组件:
  src/components/messages/RateLimitMessage.tsx:78
    → shouldProcessMockLimits() [控制 Upsell 显示]
```

### 调用链

```
1. 场景设置:
   setMockRateLimitScenario(scenario)
   └── 设置 mockHeaders, mockEnabled

2. 请求拦截:
   withRetry() 循环
   └── checkMockRateLimitError(model, fastMode)
       ├── getMockHeaderless429Message()
       ├── getMockHeaders()
       ├── isMockFastModeRateLimitScenario()
       │   └── checkMockFastModeRateLimit()
       └── new APIError(429, ...)

3. 头部处理:
   extractQuotaStatusFromHeaders(realHeaders)
   └── processRateLimitHeaders(realHeaders)
       └── applyMockHeaders(realHeaders)
           └── 合并 mockHeaders → newHeaders

4. 错误显示:
   getAssistantMessageFromError(error)
   └── getRateLimitErrorMessage(limits, model)
       └── getRateLimitMessage(limits, model)
           ├── getLimitReachedText() [错误状态]
           └── getEarlyWarningText() [警告状态]
```

## 依赖与外部交互

### 内部依赖

```typescript
// src/services/mockRateLimits.ts
import type { SubscriptionType } from '../services/oauth/types.js'
import { setMockBillingAccessOverride } from '../utils/billing.js'
import type { OverageDisabledReason } from './claudeAiLimits.js'

// src/services/rateLimitMocking.ts
import { APIError } from '@anthropic-ai/sdk'
import {
  applyMockHeaders,
  checkMockFastModeRateLimit,
  getMockHeaderless429Message,
  getMockHeaders,
  isMockFastModeRateLimitScenario,
  shouldProcessMockLimits,
} from './mockRateLimits.js'

// src/utils/billing.ts
import {
  getMockSubscriptionType,
  shouldUseMockSubscription,
} from '../services/mockRateLimits.js'
```

### 环境变量依赖

| 变量 | 用途 | 检查位置 |
|------|------|----------|
| `USER_TYPE` | 限制为 'ant' 用户 | `mockRateLimits.ts` (多处) |
| `CLAUDE_MOCK_HEADERLESS_429` | 无头部 429 测试 | `getMockHeaderless429Message()` |

### 与真实限制系统的交互

```typescript
// src/services/claudeAiLimits.ts:220-249
export async function checkQuotaStatus(): Promise<void> {
  // 跳过非必要流量
  if (isEssentialTrafficOnly()) return
  
  // 检查是否应该处理速率限制（真实订阅者或模拟测试）
  if (!shouldProcessRateLimits(isClaudeAISubscriber())) {
    return
  }
  
  // 非交互模式下跳过预检
  if (getIsNonInteractiveSession()) return
  
  try {
    const raw = await makeTestQuery()
    extractQuotaStatusFromHeaders(raw.headers)
  } catch (error) {
    if (error instanceof APIError) {
      extractQuotaStatusFromError(error)
    }
  }
}
```

## 风险、边界与改进建议

### 已知风险

1. **安全风险**: `USER_TYPE !== 'ant'` 检查分散在多个函数中，存在遗漏风险
   - **缓解**: 所有入口点都有检查，但建议统一到一个守卫函数

2. **状态泄漏**: `mockEnabled` 是模块级状态，可能在测试间泄漏
   - **缓解**: `setMockRateLimitScenario('clear')` 可重置，但需要显式调用

3. **头部覆盖**: `applyMockHeaders` 会覆盖真实 API 返回的头部
   - **缓解**: 这是预期行为，但可能导致与真实 API 行为不一致

4. **Fast Mode 时间漂移**: `mockFastModeRateLimitExpiresAt` 使用 `Date.now()`，可能在长时间运行会话中漂移

### 边界情况

| 场景 | 行为 | 代码位置 |
|------|------|----------|
| Opus 限制 + 非 Opus 模型 | 返回 `null`（允许回退到 Sonnet） | `rateLimitMocking.ts:85-87` |
| Fast Mode 非激活 | 跳过 Fast Mode 限制检查 | `mockRateLimits.ts:855-857` |
| 超额可用 + 标准限制拒绝 | 不抛出 429（使用超额） | `rateLimitMocking.ts:111-113` |
| 无重置时间 | `retry-after` 不设置 | `updateRetryAfter():186-207` |
| 多个超出限制 | 选择最远重置时间作为代表 | `updateRepresentativeClaim():210-246` |

### 改进建议

1. **命令接口完善**
   ```typescript
   // 当前: stub 命令
   export default { isEnabled: () => false, isHidden: true, name: 'stub' }
   
   // 建议: 实现为完整的 local-jsx 命令
   export default {
     type: 'local-jsx',
     name: 'mock-limits',
     description: 'Mock rate limit scenarios for testing',
     isEnabled: () => process.env.USER_TYPE === 'ant',
     isHidden: true,
     load: () => import('./MockLimitsUI.js'),
   }
   ```

2. **统一权限检查**
   ```typescript
   // 建议添加
   function assertAntOnly(operation: string): void {
     if (process.env.USER_TYPE !== 'ant') {
       throw new Error(`${operation} is only available for Ant employees`)
     }
   }
   ```

3. **场景持久化**
   - 当前场景在进程重启后丢失
   - 建议：保存到全局配置或会话状态

4. **更细粒度的控制**
   - 支持自定义头部值
   - 支持组合场景（例如：5小时限制 + 超额警告）

5. **测试覆盖**
   - 添加单元测试验证每个场景的正确性
   - 添加集成测试验证端到端流程

### 相关命令

| 命令 | 关系 | 说明 |
|------|------|------|
| `/reset-limits` | 配套命令 | 清除模拟限制（也是 stub） |
| `/extra-usage` | 相关功能 | 超额使用管理 |
| `/rate-limit-options` | 相关功能 | 速率限制选项菜单 |

---

*研究范围: src/commands/mock-limits 及其所有依赖和调用方*
*研究日期: 2026-03-31*
