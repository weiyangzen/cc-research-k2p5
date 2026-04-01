# claudeAiLimits.ts 深度研究文档

## 场景与职责

`claudeAiLimits.ts` 是 Claude Code CLI 的**统一速率限制管理核心模块**，负责处理与 Anthropic API 速率限制相关的所有逻辑。该模块实现了对 Claude AI 订阅用户的多层级配额状态跟踪、早期预警系统和超额使用（Overage）管理。

### 核心场景

1. **配额状态监控**：实时跟踪用户的 API 使用配额状态（5小时会话限制、7天周限制、Opus/Sonnet 模型限制）
2. **早期预警系统**：在配额即将耗尽前向用户发出警告
3. **超额使用管理**：处理订阅配额耗尽后的超额使用逻辑
4. **限流错误处理**：解析 API 返回的 429 错误和限流头信息

### 职责边界

- 解析和处理 Anthropic API 返回的速率限制 HTTP 头
- 维护当前配额状态的单一事实来源 (`currentLimits`)
- 提供配额检查功能 (`checkQuotaStatus`)
- 不直接处理 UI 渲染（由 `useClaudeAiLimits` hook 处理）
- 不处理非订阅用户的场景

---

## 功能点目的

### 1. 速率限制类型支持

| 限制类型 | 说明 | 重置周期 |
|----------|------|----------|
| `five_hour` | 5小时会话限制 | 5小时 |
| `seven_day` | 7天周限制 | 7天 |
| `seven_day_opus` | Opus 模型专用周限制 | 7天 |
| `seven_day_sonnet` | Sonnet 模型专用周限制 | 7天 |
| `overage` | 超额使用限制 | 按月 |

### 2. 配额状态枚举

```typescript
type QuotaStatus = 'allowed' | 'allowed_warning' | 'rejected'
```

- `allowed`：配额充足，正常使用
- `allowed_warning`：配额即将耗尽，显示警告
- `rejected`：配额已耗尽，拒绝请求

### 3. 早期预警系统

**目的**：在配额耗尽前提前警告用户，避免突然中断。

**两种检测机制**：
1. **服务器端检测**：通过 `surpassed-threshold` HTTP 头
2. **客户端回退检测**：基于时间和使用量的相对阈值计算

**阈值配置**：
```typescript
// 5小时限制：使用率达 90% 且时间进度 <= 72% 时触发
{ utilization: 0.9, timePct: 0.72 }

// 7天限制：多级阈值
{ utilization: 0.75, timePct: 0.6 }
{ utilization: 0.5, timePct: 0.35 }
{ utilization: 0.25, timePct: 0.15 }
```

### 4. 超额使用（Overage）管理

**目的**：允许订阅用户在主配额耗尽后继续付费使用。

**超额禁用原因枚举** (`OverageDisabledReason`)：
- `overage_not_provisioned`：未配置超额功能
- `org_level_disabled`：组织级别禁用
- `out_of_credits`：积分不足
- `seat_tier_level_disabled`：席位层级禁用
- `member_level_disabled`：成员级别禁用
- 等 12 种具体原因

---

## 具体技术实现

### 关键流程

#### 配额状态检查流程

```
checkQuotaStatus()
    ├── 检查是否为"仅必要流量"模式
    ├── 检查是否为订阅用户或 Mock 测试
    ├── 检查是否为非交互式会话
    ├── makeTestQuery() - 发送最小化测试请求
    │     └── 使用 getSmallFastModel() 和 1 token
    └── extractQuotaStatusFromHeaders() - 解析响应头
```

#### HTTP 头解析流程

```
extractQuotaStatusFromHeaders(headers)
    ├── shouldProcessRateLimits() - 检查是否需要处理
    ├── processRateLimitHeaders() - 应用 Mock（如启用）
    ├── extractRawUtilization() - 提取原始使用率
    ├── computeNewLimitsFromHeaders() - 计算新限制状态
    │     ├── 解析 anthropic-ratelimit-unified-status
    │     ├── 解析 anthropic-ratelimit-unified-reset
    │     ├── 解析 anthropic-ratelimit-unified-representative-claim
    │     ├── 解析超额相关头信息
    │     └── getEarlyWarningFromHeaders() - 早期预警检测
    ├── cacheExtraUsageDisabledReason() - 缓存超额禁用原因
    └── emitStatusChange() - 通知监听器
```

### 数据结构

#### 核心状态类型

```typescript
export type ClaudeAILimits = {
  status: QuotaStatus                          // 当前配额状态
  unifiedRateLimitFallbackAvailable: boolean   // 是否可回退模型
  resetsAt?: number                           // 重置时间戳（秒）
  rateLimitType?: RateLimitType               // 限制类型
  utilization?: number                        // 使用率（0-1）
  overageStatus?: QuotaStatus                 // 超额配额状态
  overageResetsAt?: number                    // 超额重置时间戳
  overageDisabledReason?: OverageDisabledReason // 超额禁用原因
  isUsingOverage?: boolean                    // 是否正在使用超额
  surpassedThreshold?: number                 // 超越的阈值级别
}
```

#### 原始使用率跟踪

```typescript
type RawWindowUtilization = {
  utilization: number  // 0-1 分数
  resets_at: number    // Unix 时间戳（秒）
}

type RawUtilization = {
  five_hour?: RawWindowUtilization
  seven_day?: RawWindowUtilization
}
```

### 关键算法

#### 时间进度计算

```typescript
function computeTimeProgress(resetsAt: number, windowSeconds: number): number {
  const nowSeconds = Date.now() / 1000
  const windowStart = resetsAt - windowSeconds
  const elapsed = nowSeconds - windowStart
  return Math.max(0, Math.min(1, elapsed / windowSeconds))
}
```

#### 早期预警检测（客户端回退）

```typescript
function getTimeRelativeEarlyWarning(...): ClaudeAILimits | null {
  // 1. 获取使用率和重置时间
  // 2. 计算时间进度
  // 3. 检查是否满足任何阈值条件
  //    utilization >= threshold.utilization && timeProgress <= threshold.timePct
  // 4. 返回警告状态或 null
}
```

---

## 关键代码路径与文件引用

### 核心文件

| 文件路径 | 职责 |
|----------|------|
| `src/services/claudeAiLimits.ts` | 速率限制核心逻辑 |
| `src/services/claudeAiLimitsHook.ts` | React Hook 封装 |
| `src/services/rateLimitMessages.ts` | 限流消息生成 |
| `src/services/rateLimitMocking.ts` | Mock 限流处理 |
| `src/services/mockRateLimits.ts` | Mock 场景实现 |

### 调用方文件

| 文件路径 | 用途 |
|----------|------|
| `src/services/api/claude.ts` | 每次 API 调用后更新配额状态 |
| `src/services/api/errors.ts` | 处理 429 错误，提取限流信息 |
| `src/main.tsx` | 启动时检查配额状态 |
| `src/cli/print.ts` | 打印配额状态 |
| `src/components/StatusLine.tsx` | 状态栏显示配额信息 |
| `src/components/PromptInput/Notifications.tsx` | 显示限流通知 |
| `src/components/messages/RateLimitMessage.tsx` | 渲染限流消息 |
| `src/commands/rate-limit-options/rate-limit-options.tsx` | 限流选项命令 |
| `src/commands/cost/cost.ts` | 成本追踪 |

### 依赖文件

| 文件路径 | 用途 |
|----------|------|
| `src/utils/auth.ts` | `isClaudeAISubscriber`, `getSubscriptionType` |
| `src/utils/betas.ts` | `getModelBetas` |
| `src/utils/config.ts` | `getGlobalConfig`, `saveGlobalConfig` |
| `src/utils/privacyLevel.ts` | `isEssentialTrafficOnly` |
| `src/utils/model/model.ts` | `getSmallFastModel` |
| `src/services/api/client.ts` | `getAnthropicClient` |
| `src/services/analytics/index.ts` | `logEvent` |
| `src/bootstrap/state.ts` | `getIsNonInteractiveSession` |

### 调用链

```
API 响应
    ↓
claude.ts: extractQuotaStatusFromHeaders()
    ↓
rateLimitMocking.ts: processRateLimitHeaders() [可选 Mock]
    ↓
claudeAiLimits.ts: computeNewLimitsFromHeaders()
    ├── getHeaderBasedEarlyWarning() [服务器端预警]
    └── getTimeRelativeEarlyWarning() [客户端回退预警]
    ↓
emitStatusChange()
    ↓
statusListeners (Set) 通知所有监听器
    ├── useClaudeAiLimits hook → React 状态更新
    └── 分析日志记录
```

---

## 依赖与外部交互

### 外部依赖

| 依赖 | 类型 | 说明 |
|------|------|------|
| `@anthropic-ai/sdk` | npm | `APIError` 错误类型 |
| `lodash-es/isEqual.js` | npm | 深度相等比较 |

### HTTP 头规范

模块解析以下 Anthropic API 速率限制头：

| HTTP 头 | 说明 |
|---------|------|
| `anthropic-ratelimit-unified-status` | 统一限流状态 |
| `anthropic-ratelimit-unified-reset` | 重置时间戳 |
| `anthropic-ratelimit-unified-representative-claim` | 代表性限制类型 |
| `anthropic-ratelimit-unified-fallback` | 回退可用性 |
| `anthropic-ratelimit-unified-overage-status` | 超额状态 |
| `anthropic-ratelimit-unified-overage-reset` | 超额重置时间 |
| `anthropic-ratelimit-unified-overage-disabled-reason` | 超额禁用原因 |
| `anthropic-ratelimit-unified-{5h,7d}-utilization` | 使用率 |
| `anthropic-ratelimit-unified-{5h,7d}-reset` | 窗口重置时间 |
| `anthropic-ratelimit-unified-{5h,7d}-surpassed-threshold` | 超越的阈值 |

### 状态监听器模式

```typescript
type StatusChangeListener = (limits: ClaudeAILimits) => void
export const statusListeners: Set<StatusChangeListener> = new Set()

export function emitStatusChange(limits: ClaudeAILimits) {
  currentLimits = limits
  statusListeners.forEach(listener => listener(limits))
  // ... 分析日志记录
}
```

---

## 风险、边界与改进建议

### 已知风险

1. **状态同步延迟**
   - 配额状态仅在 API 响应后更新
   - 并发请求可能导致状态不一致
   - 缓解：使用 `isEqual` 比较避免不必要的更新

2. **Mock 测试安全风险**
   - Mock 功能仅限 `USER_TYPE === 'ant'` 使用
   - 生产环境误启用可能导致错误的状态显示

3. **时区/时钟偏移**
   - 重置时间戳依赖客户端系统时钟
   - 时钟偏移可能导致错误的剩余时间计算

4. **早期预警误报**
   - 周重置后 API 可能发送过时的 `allowed_warning` 状态
   - 缓解：70% 使用率阈值过滤

### 边界情况

| 场景 | 行为 |
|------|------|
| 非订阅用户 | 跳过所有限流处理 |
| 仅必要流量模式 | 跳过配额检查网络请求 |
| 非交互式会话 (-p) | 跳过预检，依赖实际请求响应头 |
| 429 错误无响应头 | 设置状态为 `rejected`，保留其他字段 |
| 所有 Mock 头被清除 | 自动禁用 Mock 模式 |

### 改进建议

1. **乐观更新**
   - 基于本地请求计数进行乐观状态更新
   - 减少 API 响应前的状态延迟

2. **持久化状态**
   - 将配额状态持久化到本地存储
   - 启动时显示上次已知状态，提升感知性能

3. **更智能的早期预警**
   - 基于用户历史使用模式预测配额耗尽时间
   - 个性化预警阈值

4. **多窗口同步**
   - 跨多个 Claude Code 实例同步配额状态
   - 使用广播通道或文件锁

5. **配额使用可视化**
   - 在状态栏显示使用率进度条
   - 添加 `/limits` 命令查看详细配额信息

6. **测试覆盖**
   - 当前缺乏针对时间边界（重置时刻）的测试
   - 建议添加模拟时间推进的集成测试

### 监控指标

建议添加以下分析指标：
- `tengu_claudeai_limits_status_changed`：状态变更事件（已实现）
- 预警触发率
- 超额使用切换频率
- 配额耗尽导致的会话中断次数
