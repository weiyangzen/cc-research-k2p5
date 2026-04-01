# rateLimitMocking.ts 深度研究文档

## 场景与职责

`rateLimitMocking.ts` 是 Claude Code CLI 的**速率限制 Mock 门面模块**，作为生产代码与 `mockRateLimits.ts` 之间的隔离层。该模块通过门面模式（Facade Pattern）确保 Mock 功能仅影响开发/测试环境，不会意外进入生产代码路径。

### 核心场景

1. **Mock 隔离**：将 Mock 实现与生产代码解耦
2. **头处理**：在 API 响应中应用 Mock 限流头
3. **Mock 错误生成**：根据 Mock 配置生成 429 错误
4. **权限控制**：确保只有内部员工能启用 Mock

### 职责边界

- 仅作为转发层，不实现具体 Mock 逻辑
- 所有功能委托给 `mockRateLimits.ts`
- 不直接修改生产代码的业务逻辑
- 不处理 UI 或用户交互

---

## 功能点目的

### 1. HTTP 头处理门面 (`processRateLimitHeaders`)

**目的**：在 API 响应处理流程中插入 Mock 头。

**逻辑**：
```typescript
export function processRateLimitHeaders(headers: globalThis.Headers): globalThis.Headers {
  if (shouldProcessMockLimits()) {
    return applyMockHeaders(headers)  // 转发到 mockRateLimits.ts
  }
  return headers  // 生产环境：原样返回
}
```

### 2. Mock 限流检查 (`shouldProcessRateLimits`)

**目的**：确定是否应该处理限流（真实订阅用户或 Mock 测试）。

```typescript
export function shouldProcessRateLimits(isSubscriber: boolean): boolean {
  return isSubscriber || shouldProcessMockLimits()
}
```

### 3. Mock 429 错误生成 (`checkMockRateLimitError`)

**目的**：根据 Mock 配置生成 429 错误对象。

**复杂逻辑**：
- 检查无头 429 消息
- 检查 Opus 模型特定限流
- 检查快速模式限流
- 根据超额状态决定是否抛出错误

### 4. Mock 错误识别 (`isMockRateLimitError`)

**目的**：识别错误是否来自 Mock 系统（用于重试逻辑）。

```typescript
export function isMockRateLimitError(error: APIError): boolean {
  return shouldProcessMockLimits() && error.status === 429
}
```

---

## 具体技术实现

### 关键流程

#### 头处理流程

```
API 响应到达
    ↓
claudeAiLimits.ts: extractQuotaStatusFromHeaders(headers)
    ↓
rateLimitMocking.ts: processRateLimitHeaders(headers)
    ├── shouldProcessMockLimits() [检查 USER_TYPE 和 mockEnabled]
    ├── 如启用 → mockRateLimits.ts: applyMockHeaders(headers)
    │           └── 用 Mock 头覆盖原始头
    └── 返回处理后的头
    ↓
继续解析头信息
```

#### Mock 错误生成流程

```
checkMockRateLimitError(currentModel, isFastModeActive)
    ├── shouldProcessMockLimits() 检查
    ├── getMockHeaderless429Message() 检查无头 429
    │     └── 如存在 → 返回 APIError(429, ...)
    ├── getMockHeaders() 获取 Mock 头
    ├── 检查 Opus 限流（模型特定）
    │     └── 如使用 Opus 且有限流 → 返回错误
    ├── isMockFastModeRateLimitScenario() 检查快速模式
    │     └── 如启用且激活 → 返回动态错误
    └── 检查标准限流状态
          └── 如 rejected 且无超额 → 返回错误
```

### 数据结构

```typescript
// 从 mockRateLimits.ts 导入的函数
import {
  applyMockHeaders,
  checkMockFastModeRateLimit,
  getMockHeaderless429Message,
  getMockHeaders,
  isMockFastModeRateLimitScenario,
  shouldProcessMockLimits,
} from './mockRateLimits.js'

// 从 @anthropic-ai/sdk 导入
import { APIError } from '@anthropic-ai/sdk'
```

### Opus 限流特殊处理

```typescript
// 检查是否为 Opus 特定限流
const isOpusLimit = rateLimitType === 'seven_day_opus'
const isUsingOpus = currentModel.includes('opus')

// 对于 Opus 限制，仅在实际使用 Opus 时抛出 429
// 这模拟真实 API 行为：回退到 Sonnet 会成功
if (isOpusLimit && !isUsingOpus) {
  return null  // 不抛出错误，允许回退
}
```

### 快速模式限流处理

```typescript
if (isMockFastModeRateLimitScenario()) {
  const fastModeHeaders = checkMockFastModeRateLimit(isFastModeActive)
  if (fastModeHeaders === null) {
    return null  // 快速模式未激活或已过期
  }
  // 创建带动态 retry-after 的 429 错误
  return new APIError(429, {...}, 'Rate limit exceeded', 
    new globalThis.Headers(Object.entries(fastModeHeaders)))
}
```

---

## 关键代码路径与文件引用

### 核心文件

| 文件路径 | 职责 |
|----------|------|
| `src/services/rateLimitMocking.ts` | Mock 门面模块 |
| `src/services/mockRateLimits.ts` | Mock 实现模块 |
| `src/services/claudeAiLimits.ts` | 生产限流逻辑 |

### 调用方文件

| 文件路径 | 用途 |
|----------|------|
| `src/services/claudeAiLimits.ts` | 处理 API 响应头 |
| `src/services/api/errors.ts` | 检查 Mock 429 错误 |
| `src/services/api/withRetry.ts` | 识别 Mock 错误避免重试 |
| `src/components/messages/RateLimitMessage.tsx` | 检查 Mock 状态 |

### 依赖关系图

```
生产代码
    ├── rateLimitMocking.ts [门面]
    │     └── mockRateLimits.ts [实现，仅限内部]
    └── claudeAiLimits.ts [生产限流逻辑]

调用关系：
- claudeAiLimits.ts → processRateLimitHeaders()
- api/errors.ts → checkMockRateLimitError()
- api/withRetry.ts → isMockRateLimitError()
- RateLimitMessage.tsx → shouldProcessMockLimits()
```

---

## 依赖与外部交互

### 外部依赖

| 依赖 | 类型 | 说明 |
|------|------|------|
| `@anthropic-ai/sdk` | npm | `APIError` 类型 |

### 内部依赖

```typescript
import {
  applyMockHeaders,
  checkMockFastModeRateLimit,
  getMockHeaderless429Message,
  getMockHeaders,
  isMockFastModeRateLimitScenario,
  shouldProcessMockLimits,
} from './mockRateLimits.js'
```

### 与生产代码的集成点

| 函数 | 调用位置 | 用途 |
|------|----------|------|
| `processRateLimitHeaders` | `claudeAiLimits.ts: extractQuotaStatusFromHeaders` | 应用 Mock 头 |
| `shouldProcessRateLimits` | `claudeAiLimits.ts: checkQuotaStatus` | 确定是否处理限流 |
| `checkMockRateLimitError` | `api/errors.ts` | 生成 Mock 429 错误 |
| `isMockRateLimitError` | `api/withRetry.ts` | 识别 Mock 错误 |

---

## 风险、边界与改进建议

### 已知风险

1. **门面层冗余**
   - 当前实现主要是简单转发
   - 增加了代码复杂度
   - 但提供了良好的隔离性

2. **循环依赖风险**
   - `claudeAiLimits.ts` 导入 `rateLimitMocking.ts`
   - `rateLimitMocking.ts` 导入 `mockRateLimits.ts`
   - `mockRateLimits.ts` 导入 `claudeAiLimits.ts`（类型）
   - 需要小心管理导入关系

3. **测试覆盖**
   - 门面层的测试可能重复底层测试
   - 需要确保集成测试覆盖

### 边界情况

| 场景 | 行为 |
|------|------|
| 非内部员工 | `shouldProcessMockLimits()` 返回 `false`，所有函数直通 |
| Mock 未启用 | 同上 |
| 无 Mock 头 | `checkMockRateLimitError` 返回 `null` |
| Opus 限流但使用 Sonnet | 不抛出错误，允许请求 |
| 快速模式限流过期 | 自动清理，返回 `null` |

### 改进建议

1. **简化门面**
   - 考虑是否所有函数都需要门面层
   - 部分简单转发可直接在调用方处理

2. **类型安全**
   - 添加更严格的类型检查
   - 确保 Mock 头和生产头类型一致

3. **文档生成**
   - 自动生成 Mock 和生产代码的对比文档
   - 便于测试人员理解差异

4. **编译时剔除**
   - 考虑使用条件编译剔除 Mock 代码
   - 减少生产包体积

5. **集成测试**
   - 添加端到端 Mock 场景测试
   - 验证完整流程

### 设计模式价值

尽管当前门面层较薄，但其价值在于：

1. **单一职责**：生产代码不直接依赖 Mock 实现
2. **可替换性**：未来可轻松替换 Mock 实现
3. **安全隔离**：Mock 功能被限制在明确的路径中
4. **代码清晰**：读者能清楚区分生产和测试代码路径

### 测试要点

- 门面函数正确转发到实现
- 非内部员工的直通行为
- 与生产代码的集成
- 错误处理和边界情况
- Mock 状态变更后的行为
