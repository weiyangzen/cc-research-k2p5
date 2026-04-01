# Research: src/commands/mock-limits/index.js

## 场景与职责

`src/commands/mock-limits/index.js` 是 Claude Code 内部测试工具链的一部分，专门用于 **Anthropic 内部员工（Ant employees）** 模拟和测试各种 API 速率限制场景。该命令是一个 **stub/占位符命令**，实际功能由配套的服务层模块实现。

### 核心职责

1. **占位符注册**: 在命令系统中注册一个名为 `mock-limits` 的命令桩，使该命令在内部构建中可见
2. **访问控制**: 通过 `isEnabled: () => false` 和 `isHidden: true` 确保该命令对外部用户完全不可见和不可用
3. **内部测试支持**: 为 Ant 员工提供模拟各种速率限制场景的能力，无需真实触发 API 限制

### 使用场景

- **本地开发测试**: 开发者在实现速率限制相关功能时，可以模拟各种限制场景
- **Demo 演示**: 向内部团队展示不同限制状态下的 UI 行为和用户引导流程
- **集成测试**: 验证 `/reset-limits`、`/extra-usage` 等相关命令的交互逻辑
- **速率限制消息测试**: 验证 `RateLimitMessage` 组件在各种状态下的渲染

---

## 功能点目的

### 1. 命令占位符 (Stub Command)

```javascript
export default { isEnabled: () => false, isHidden: true, name: 'stub' };
```

| 属性 | 值 | 说明 |
|------|-----|------|
| `isEnabled` | `() => false` | 命令默认禁用，实际启用由 `USER_TYPE` 环境变量控制 |
| `isHidden` | `true` | 命令在帮助文档和自动补全中隐藏 |
| `name` | `'stub'` | 占位符名称 |

### 2. 实际功能实现位置

实际功能分散在以下模块中实现：

| 模块 | 功能 |
|------|------|
| `src/services/mockRateLimits.ts` | 核心模拟逻辑，包括 header 生成、场景管理 |
| `src/services/rateLimitMocking.ts` | Facade 层，隔离模拟逻辑与生产代码 |
| `src/services/claudeAiLimits.ts` | 集成模拟 headers 到真实限制处理流程 |

---

## 具体技术实现

### 关键流程

#### 1. 命令注册流程

```
src/commands/mock-limits/index.js (stub)
    ↓
src/commands.ts (import mockLimits from './commands/mock-limits/index.js')
    ↓
INTERNAL_ONLY_COMMANDS 数组 (L236)
    ↓
条件注册: process.env.USER_TYPE === 'ant' && !process.env.IS_DEMO
```

**关键代码** (`src/commands.ts`):
```typescript
// L139: 导入 stub
import mockLimits from './commands/mock-limits/index.js'

// L225-254: INTERNAL_ONLY_COMMANDS 数组包含 mockLimits
export const INTERNAL_ONLY_COMMANDS = [
  // ...
  mockLimits,
  // ...
].filter(Boolean)

// L343-345: 仅在 USER_TYPE === 'ant' 时注册内部命令
...(process.env.USER_TYPE === 'ant' && !process.env.IS_DEMO
  ? INTERNAL_ONLY_COMMANDS
  : []),
```

#### 2. 模拟 Header 处理流程

```
API 请求
    ↓
src/services/api/withRetry.ts
    ↓
checkMockRateLimitError() (L201-209)
    ↓
src/services/rateLimitMocking.ts
    ↓
applyMockHeaders() / getMockHeaders()
    ↓
src/services/mockRateLimits.ts (实际 header 生成)
```

#### 3. 场景模拟流程

`src/services/mockRateLimits.ts` 支持 20+ 种模拟场景：

```typescript
export type MockScenario =
  | 'normal'                           // 正常使用
  | 'session-limit-reached'            // 5小时会话限制
  | 'approaching-weekly-limit'         // 接近7天限制
  | 'weekly-limit-reached'             // 7天限制触发
  | 'overage-active'                   // 超额使用激活
  | 'overage-warning'                  // 超额使用警告
  | 'overage-exhausted'                // 超额使用耗尽
  | 'out-of-credits'                   // 积分不足
  | 'org-zero-credit-limit'            // 组织零信用额度
  | 'org-spend-cap-hit'                // 组织支出上限
  | 'member-zero-credit-limit'         // 成员零信用额度
  | 'seat-tier-zero-credit-limit'      // 座位层级零信用额度
  | 'opus-limit'                       // Opus 模型限制
  | 'opus-warning'                     // Opus 模型警告
  | 'sonnet-limit'                     // Sonnet 模型限制
  | 'sonnet-warning'                   // Sonnet 模型警告
  | 'fast-mode-limit'                  // 快速模式限制
  | 'fast-mode-short-limit'            // 快速模式短限制
  | 'extra-usage-required'             // 需要额外使用
  | 'clear'                            // 清除模拟
```

### 数据结构

#### MockHeaders 类型定义

```typescript
type MockHeaders = {
  'anthropic-ratelimit-unified-status'?: 'allowed' | 'allowed_warning' | 'rejected'
  'anthropic-ratelimit-unified-reset'?: string
  'anthropic-ratelimit-unified-representative-claim'?: 
    'five_hour' | 'seven_day' | 'seven_day_opus' | 'seven_day_sonnet'
  'anthropic-ratelimit-unified-overage-status'?: 'allowed' | 'allowed_warning' | 'rejected'
  'anthropic-ratelimit-unified-overage-reset'?: string
  'anthropic-ratelimit-unified-overage-disabled-reason'?: OverageDisabledReason
  'anthropic-ratelimit-unified-fallback'?: 'available'
  'anthropic-ratelimit-unified-fallback-percentage'?: string
  'retry-after'?: string
  // 早期警告 headers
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
// src/services/mockRateLimits.ts (L82-97)
let mockHeaders: MockHeaders = {}
let mockEnabled = false
let mockHeaderless429Message: string | null = null
let mockSubscriptionType: SubscriptionType | null = null
let mockFastModeRateLimitDurationMs: number | null = null
let mockFastModeRateLimitExpiresAt: number | null = null

type ExceededLimit = {
  type: 'five_hour' | 'seven_day' | 'seven_day_opus' | 'seven_day_sonnet'
  resetsAt: number // Unix timestamp
}
let exceededLimits: ExceededLimit[] = []
```

### 协议与交互

#### 1. 与 API 错误处理系统的交互

```typescript
// src/services/api/errors.ts (L465-558)
if (
  error instanceof APIError &&
  error.status === 429 &&
  shouldProcessRateLimits(isClaudeAISubscriber())
) {
  // 检查新的 API 速率限制 headers
  const rateLimitType = error.headers?.get?.(
    'anthropic-ratelimit-unified-representative-claim'
  )
  // ... 使用模拟的 headers 生成错误消息
}
```

#### 2. 与重试逻辑的交互

```typescript
// src/services/api/withRetry.ts (L201-209)
if (process.env.USER_TYPE === 'ant') {
  const mockError = checkMockRateLimitError(
    retryContext.model,
    wasFastModeActive,
  )
  if (mockError) {
    throw mockError
  }
}
```

#### 3. 与 UI 组件的交互

```typescript
// src/components/messages/RateLimitMessage.tsx (L6, L78)
import { shouldProcessMockLimits } from 'src/services/rateLimitMocking.js'

const shouldShowUpsell = shouldProcessMockLimits() || isClaudeAISubscriber()
```

#### 4. 与账单系统的交互

```typescript
// src/utils/billing.ts (L46-57)
let mockBillingAccessOverride: boolean | null = null

export function setMockBillingAccessOverride(value: boolean | null): void {
  mockBillingAccessOverride = value
}

export function hasClaudeAiBillingAccess(): boolean {
  // 优先检查模拟账单访问权限
  if (mockBillingAccessOverride !== null) {
    return mockBillingAccessOverride
  }
  // ... 正常逻辑
}
```

---

## 关键代码路径与文件引用

### 核心文件

| 文件 | 行数 | 职责 |
|------|------|------|
| `src/commands/mock-limits/index.js` | 1 | 命令 stub 定义 |
| `src/services/mockRateLimits.ts` | 882 | 核心模拟逻辑实现 |
| `src/services/rateLimitMocking.ts` | 144 | Facade 层，隔离生产与测试代码 |
| `src/services/claudeAiLimits.ts` | 515 | 集成模拟 headers 到限制处理 |
| `src/services/rateLimitMessages.ts` | 344 | 速率限制消息生成 |

### 调用方文件

| 文件 | 引用方式 | 用途 |
|------|----------|------|
| `src/commands.ts` | `import mockLimits from './commands/mock-limits/index.js'` | 命令注册 |
| `src/services/api/withRetry.ts` | `import { checkMockRateLimitError, isMockRateLimitError } from '../rateLimitMocking.js'` | 重试前检查模拟限制 |
| `src/services/api/errors.ts` | `import { shouldProcessRateLimits } from '../rateLimitMocking.js'` | 错误处理中的限制检查 |
| `src/components/messages/RateLimitMessage.tsx` | `import { shouldProcessMockLimits } from 'src/services/rateLimitMocking.js'` | UI 显示控制 |
| `src/utils/billing.ts` | 注释引用 | 模拟账单访问权限 |

### 相关命令

| 命令 | 文件 | 关系 |
|------|------|------|
| `/reset-limits` | `src/commands/reset-limits/index.js` | 配套命令，清除模拟状态 |
| `/extra-usage` | `src/commands/extra-usage/index.js` | 相关功能，处理超额使用 |

---

## 依赖与外部交互

### 内部依赖

```
src/commands/mock-limits/index.js
    ↓ (被导入)
src/commands.ts
    ↓ (条件注册)
当 USER_TYPE === 'ant' 时:
    ↓
src/services/mockRateLimits.ts (实际功能)
    ↓
src/services/rateLimitMocking.ts (facade)
    ↓
    ├── src/services/claudeAiLimits.ts (限制状态管理)
    ├── src/services/api/withRetry.ts (重试逻辑)
    ├── src/services/api/errors.ts (错误处理)
    └── src/components/messages/RateLimitMessage.tsx (UI)
```

### 环境变量依赖

| 变量 | 用途 |
|------|------|
| `USER_TYPE` | 必须设置为 `'ant'` 才能启用模拟功能 |
| `IS_DEMO` | 如果设置，禁用内部命令 |
| `CLAUDE_MOCK_HEADERLESS_429` | 环境变量方式模拟无 header 的 429 错误 |

### 关键函数导出

**`src/services/mockRateLimits.ts`:**
- `setMockHeader(key, value)` - 设置单个 mock header
- `setMockRateLimitScenario(scenario)` - 设置预定义场景
- `setMockEarlyWarning(claimAbbrev, utilization, hoursFromNow)` - 设置早期警告
- `addExceededLimit(type, hoursFromNow)` - 添加超出限制
- `getMockHeaders()` - 获取当前 mock headers
- `applyMockHeaders(headers)` - 将 mock headers 应用到真实 headers
- `clearMockHeaders()` - 清除所有 mock 状态
- `shouldProcessMockLimits()` - 检查是否应该处理 mock 限制
- `setMockSubscriptionType(type)` - 设置模拟订阅类型
- `setMockBillingAccess(hasAccess)` - 设置模拟账单访问权限

**`src/services/rateLimitMocking.ts`:**
- `processRateLimitHeaders(headers)` - 处理 headers，应用 mocks
- `shouldProcessRateLimits(isSubscriber)` - 检查是否应该处理限制
- `checkMockRateLimitError(currentModel, isFastModeActive)` - 检查是否应该抛出 429
- `isMockRateLimitError(error)` - 检查是否是 mock 错误

---

## 风险、边界与改进建议

### 风险

1. **安全/访问控制风险**
   - **风险**: `USER_TYPE === 'ant'` 检查分散在多个文件中，可能被绕过
   - **位置**: `src/services/mockRateLimits.ts` (L104, L253, L322, 等)
   - **缓解**: 所有关键函数入口都有 `if (process.env.USER_TYPE !== 'ant') return` 检查

2. **生产代码污染风险**
   - **风险**: 模拟逻辑与生产代码混合，可能意外影响生产行为
   - **位置**: `src/services/api/withRetry.ts` (L201-209), `src/services/claudeAiLimits.ts` (L474, L499)
   - **缓解**: 通过 `rateLimitMocking.ts` facade 层隔离，所有模拟调用都经过此层

3. **状态泄漏风险**
   - **风险**: mock 状态是模块级全局变量，可能在测试间泄漏
   - **位置**: `src/services/mockRateLimits.ts` (L82-97)
   - **缓解**: `clearMockHeaders()` 函数可以重置所有状态

### 边界情况

1. **模型特定限制**
   - Opus 限制仅在当前模型包含 `'opus'` 时触发 (L81-86 in `rateLimitMocking.ts`)
   - 这模拟了真实 API 行为：当 Opus 限制触发时，回退到 Sonnet 可能成功

2. **Fast Mode 限制**
   - 仅在 `isFastModeActive` 为 true 时触发 (L854-856 in `mockRateLimits.ts`)
   - 支持动态 retry-after 计算 (L874-879)

3. **Headerless 429**
   - 支持通过环境变量 `CLAUDE_MOCK_HEADERLESS_429` 在 SDK/非交互模式下测试 (L606-614)

### 改进建议

1. **代码组织**
   - 建议将 `src/commands/mock-limits/index.js` 重命名为 `.ts` 以保持一致性
   - 考虑将 stub 命令扩展为实际的命令实现，提供交互式场景选择

2. **测试覆盖**
   - 当前未发现针对 mock-limits 的单元测试文件
   - 建议添加测试验证各场景的 header 生成逻辑

3. **文档**
   - 建议在代码中添加更多 JSDoc 注释说明各场景的用途
   - 考虑添加内部 wiki 页面说明如何使用这些工具进行测试

4. **安全加固**
   - 建议将 `USER_TYPE === 'ant'` 检查封装为统一的权限检查函数
   - 考虑在构建时完全剥离内部命令代码，而非运行时检查

5. **功能扩展**
   - 可考虑添加场景组合功能，支持同时模拟多种限制
   - 建议添加场景预设保存/加载功能，便于复现特定测试状态
