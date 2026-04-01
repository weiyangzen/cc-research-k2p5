# mockRateLimits.ts 深度研究文档

## 场景与职责

`mockRateLimits.ts` 是 Claude Code CLI 的**速率限制模拟测试模块**，专为 Anthropic 内部员工（`USER_TYPE === 'ant'`）提供完整的速率限制场景模拟能力。该模块允许开发者和测试人员在不触发真实 API 限流的情况下，测试各种限流场景下的应用行为。

### 核心场景

1. **限流场景测试**：模拟各种速率限制场景（会话限制、周限制、超额使用等）
2. **UI/UX 验证**：验证限流警告和错误消息的显示效果
3. **边缘情况测试**：测试无头 429 错误、快速模式限流等特殊场景
4. **订阅类型模拟**：模拟不同订阅类型（Max/Pro/Team/Enterprise）的行为差异

### 职责边界

- **仅限内部使用**：所有功能受 `USER_TYPE !== 'ant'` 检查保护
- 仅修改 HTTP 响应头，不修改实际 API 行为
- 不处理真实的计费或配额计算
- 与生产代码隔离，通过 `rateLimitMocking.ts` 门面模式接入

---

## 功能点目的

### 1. Mock 场景系统

**支持的 Mock 场景** (`MockScenario`)：

| 场景 | 描述 |
|------|------|
| `normal` | 正常使用，无限流 |
| `session-limit-reached` | 5小时会话限制已达 |
| `approaching-weekly-limit` | 接近7天周限制 |
| `weekly-limit-reached` | 7天周限制已达 |
| `overage-active` | 正在使用超额使用 |
| `overage-warning` | 超额使用接近限制 |
| `overage-exhausted` | 订阅和超额都已耗尽 |
| `out-of-credits` | 超额积分不足 |
| `org-zero-credit-limit` | 组织信用额度为0 |
| `org-spend-cap-hit` | 组织月度支出上限已达 |
| `member-zero-credit-limit` | 成员信用额度为0 |
| `seat-tier-zero-credit-limit` | 席位层级信用额度为0 |
| `opus-limit` | Opus 模型限制已达 |
| `opus-warning` | 接近 Opus 限制 |
| `sonnet-limit` | Sonnet 模型限制已达 |
| `sonnet-warning` | 接近 Sonnet 限制 |
| `fast-mode-limit` | 快速模式限流（长时间） |
| `fast-mode-short-limit` | 快速模式限流（短时间） |
| `extra-usage-required` | 无头 429（需要超额使用） |
| `clear` | 清除所有 Mock |

### 2. 精细化 Mock 控制

**单头控制** (`setMockHeader`)：
- 支持单独设置任意限流 HTTP 头
- 自动处理 `reset` 时间戳转换（小时 → Unix 时间戳）
- 自动管理 `exceededLimits` 数组

**超额限制管理** (`addExceededLimit`)：
- 添加特定类型的超额限制
- 自定义重置时间

**早期预警模拟** (`setMockEarlyWarning`)：
- 模拟使用率接近限制的预警场景
- 支持 5小时/7天/超额 三种类型

### 3. 订阅类型模拟

**支持模拟的订阅类型**：
- `max`：Max 订阅（默认）
- `pro`：Pro 订阅
- `team`：Team 订阅
- `enterprise`：Enterprise 订阅

### 4. 快速模式限流模拟

**特殊功能**：
- 模拟快速模式下的限流场景
- 支持动态 `retry-after` 计算
- 自动过期清理

---

## 具体技术实现

### 关键流程

#### 场景设置流程

```
setMockRateLimitScenario(scenario)
    ├── USER_TYPE 检查
    ├── 'clear' 场景 → 重置所有状态
    ├── 设置基础时间戳
    ├── 根据场景配置 mockHeaders
    │     ├── 设置状态头
    │     ├── 设置超额头
    │     └── 设置重置时间
    └── 更新 exceededLimits 和 representative claim
```

#### HTTP 头应用流程

```
applyMockHeaders(headers)
    ├── getMockHeaders() - 获取当前 Mock 头
    ├── 创建新 Headers 对象（保留原始头）
    └── 用 Mock 头覆盖（如果存在）
```

#### 快速模式限流检查

```
checkMockFastModeRateLimit(isFastModeActive)
    ├── 检查是否配置了快速模式限流
    ├── 检查快速模式是否激活
    ├── 检查是否已过期
    │     └── 过期 → clearMockHeaders()
    ├── 首次触发时设置过期时间
    └── 返回带动态 retry-after 的头
```

### 数据结构

#### Mock HTTP 头类型

```typescript
type MockHeaders = {
  'anthropic-ratelimit-unified-status'?: 'allowed' | 'allowed_warning' | 'rejected'
  'anthropic-ratelimit-unified-reset'?: string
  'anthropic-ratelimit-unified-representative-claim'?: RateLimitType
  'anthropic-ratelimit-unified-overage-status'?: QuotaStatus
  'anthropic-ratelimit-unified-overage-reset'?: string
  'anthropic-ratelimit-unified-overage-disabled-reason'?: OverageDisabledReason
  'anthropic-ratelimit-unified-fallback'?: 'available'
  'retry-after'?: string
  // 早期预警头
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

#### 超额限制跟踪

```typescript
type ExceededLimit = {
  type: 'five_hour' | 'seven_day' | 'seven_day_opus' | 'seven_day_sonnet'
  resetsAt: number  // Unix 时间戳
}

let exceededLimits: ExceededLimit[] = []
```

#### 模块状态

```typescript
let mockHeaders: MockHeaders = {}
let mockEnabled = false
let mockHeaderless429Message: string | null = null
let mockSubscriptionType: SubscriptionType | null = null
let mockFastModeRateLimitDurationMs: number | null = null
let mockFastModeRateLimitExpiresAt: number | null = null
```

### 关键算法

#### Representative Claim 更新

```typescript
function updateRepresentativeClaim(): void {
  // 1. 找出重置时间最远的限制
  const furthest = exceededLimits.reduce((prev, curr) =>
    curr.resetsAt > prev.resetsAt ? curr : prev
  )
  
  // 2. 设置代表性声明
  mockHeaders['anthropic-ratelimit-unified-representative-claim'] = furthest.type
  mockHeaders['anthropic-ratelimit-unified-reset'] = String(furthest.resetsAt)
  
  // 3. 更新 retry-after
  if (status === 'rejected' && !overageAvailable) {
    mockHeaders['retry-after'] = String(secondsUntilReset)
  }
}
```

#### Retry-After 自动计算

```typescript
function updateRetryAfter(): void {
  const status = mockHeaders['anthropic-ratelimit-unified-status']
  const overageStatus = mockHeaders['anthropic-ratelimit-unified-overage-status']
  const reset = mockHeaders['anthropic-ratelimit-unified-reset']

  if (status === 'rejected' && (!overageStatus || overageStatus === 'rejected') && reset) {
    const resetTimestamp = Number(reset)
    const secondsUntilReset = Math.max(0, resetTimestamp - Math.floor(Date.now() / 1000))
    mockHeaders['retry-after'] = String(secondsUntilReset)
  } else {
    delete mockHeaders['retry-after']
  }
}
```

---

## 关键代码路径与文件引用

### 核心文件

| 文件路径 | 职责 |
|----------|------|
| `src/services/mockRateLimits.ts` | Mock 限流实现 |
| `src/services/rateLimitMocking.ts` | 门面模式，隔离生产代码 |
| `src/services/claudeAiLimits.ts` | 消费 Mock 头 |

### 调用方文件

| 文件路径 | 用途 |
|----------|------|
| `src/services/rateLimitMocking.ts` | 门面转发 |
| `src/utils/auth.ts` | 获取 Mock 订阅类型 |
| `src/utils/billing.ts` | Mock 账单访问权限 |

### 依赖文件

| 文件路径 | 用途 |
|----------|------|
| `src/services/oauth/types.ts` | `SubscriptionType` 类型 |
| `src/services/claudeAiLimits.ts` | `OverageDisabledReason` 类型 |
| `src/utils/billing.ts` | `setMockBillingAccessOverride` |

### 调用链

```
/mock-limits 命令 或 测试代码
    ↓
setMockRateLimitScenario(scenario) / setMockHeader(key, value)
    ↓
更新 mockHeaders 和 exceededLimits
    ↓
API 请求时
    ↓
rateLimitMocking.ts: processRateLimitHeaders(headers)
    ↓
mockRateLimits.ts: applyMockHeaders(headers)
    ↓
用 Mock 头覆盖原始响应头
    ↓
claudeAiLimits.ts: extractQuotaStatusFromHeaders()
    ↓
解析 Mock 头并更新状态
```

---

## 依赖与外部交互

### 外部依赖

| 依赖 | 类型 | 说明 |
|------|------|------|
| 无直接外部依赖 | - | 仅依赖内部模块 |

### 环境变量

| 变量 | 用途 |
|------|------|
| `USER_TYPE` | 必须为 `'ant'` 才能启用功能 |
| `CLAUDE_MOCK_HEADERLESS_429` | 环境变量方式设置无头 429 消息（用于 -p / SDK 测试） |

### 与账单系统的集成

```typescript
import { setMockBillingAccessOverride } from '../utils/billing.js'

export function setMockBillingAccess(hasAccess: boolean | null): void {
  if (process.env.USER_TYPE !== 'ant') return
  mockEnabled = true
  setMockBillingAccessOverride(hasAccess)
}
```

---

## 风险、边界与改进建议

### 已知风险

1. **生产环境误启用**
   - 虽然受 `USER_TYPE` 保护，但环境变量可能被误设置
   - 可能导致错误的限流状态显示

2. **Mock 状态泄漏**
   - Mock 状态在进程生命周期内持续
   - 测试间可能相互影响

3. **时间敏感测试**
   - 基于当前时间计算重置时间
   - 长时间运行的测试可能因时间流逝而行为变化

4. **头信息不完整**
   - Mock 头可能不完全匹配真实 API 响应
   - 注释中明确警告："可能不完全匹配 API 规范"

### 边界情况

| 场景 | 行为 |
|------|------|
| 非内部员工调用 | 所有函数立即返回，不执行任何操作 |
| 所有头被清除 | `mockEnabled` 自动设为 `false` |
| 设置无效 claim 类型 | 忽略，不添加到 exceededLimits |
| 快速模式限流过期 | 自动调用 `clearMockHeaders()` |
| 环境变量设置无头 429 | 优先级高于代码设置的 Mock |

### 改进建议

1. **测试隔离**
   - 添加 `beforeEach` 自动清理机制
   - 支持沙盒化的 Mock 状态

2. **时间模拟**
   - 支持冻结/模拟当前时间
   - 便于测试时间敏感的限流场景

3. **场景预设**
   - 添加更多预设场景（如渐进式限流）
   - 支持自定义场景保存和加载

4. **头验证**
   - 添加 Mock 头格式验证
   - 提前发现不兼容的头设置

5. **可视化界面**
   - 添加交互式场景选择器
   - 实时显示当前 Mock 状态

6. **文档生成**
   - 自动生成场景文档
   - 与真实 API 头对比

### 测试要点

- 所有场景的端到端测试
- Mock 头正确覆盖原始头
- 非内部员工的权限检查
- 快速模式限流的动态 retry-after
- 场景切换时的状态清理
- exceededLimits 数组管理

### 安全建议

- 定期检查 `USER_TYPE` 检查是否完整
- 避免 Mock 代码路径进入生产构建
- 考虑编译时剔除 Mock 代码（如使用 `/* @if NODE_ENV === 'development' */`）
