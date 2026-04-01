# Fast Mode 命令研究文档

## 1. 场景与职责

### 1.1 功能定位

Fast Mode（快速模式）是 Claude Code 的一个高级功能，为用户提供**高速推理模式**，专门针对 Opus 4.6 模型优化。该模式通过 API 级别的 `speed: 'fast'` 参数启用，以更高的成本换取更快的响应速度。

### 1.2 核心职责

- **模式切换**: 提供 `/fast` 命令用于开启/关闭快速模式
- **模型绑定**: 仅支持 Opus 4.6 系列模型（`opus-4-6` 或带 `[1m]` 变体）
- **运行时状态管理**: 跟踪 fast mode 的活跃状态、冷却状态(cooldown)和不可用原因
- **组织级别控制**: 通过 API 检查组织是否启用 fast mode 功能
- **速率限制处理**: 在触发速率限制时自动进入冷却期，降级到标准速度

### 1.3 使用场景

| 场景 | 行为 |
|------|------|
| 用户执行 `/fast` | 打开选择器，可切换 on/off |
| 用户执行 `/fast on` 或 `/fast off` | 直接切换，无需确认 |
| 速率限制触发 | 自动进入 cooldown，显示倒计时 |
| 组织禁用 | 显示禁用原因，禁止开启 |
| 模型切换 | 切换到非 Opus 4.6 模型时自动关闭 fast mode |

---

## 2. 功能点目的

### 2.1 命令入口 (`/fast`)

**文件**: `src/commands/fast/index.ts`

```typescript
const fast = {
  type: 'local-jsx',
  name: 'fast',
  description: `Toggle fast mode (${FAST_MODE_MODEL_DISPLAY} only)`,
  availability: ['claude-ai', 'console'],  // 仅对 1P 用户可用
  isEnabled: () => isFastModeEnabled(),
  isHidden: () => !isFastModeEnabled(),
  argumentHint: '[on|off]',
  immediate: shouldInferenceConfigCommandBeImmediate(),
  load: () => import('./fast.js'),
}
```

**关键约束**:
- 仅对 `claude-ai` (OAuth 订阅者) 和 `console` (API Key 1P 用户) 可用
- Bedrock/Vertex/Foundry 用户无法使用
- 可通过 `CLAUDE_CODE_DISABLE_FAST_MODE=1` 全局禁用

### 2.2 UI 选择器

**文件**: `src/commands/fast/fast.tsx`

提供交互式选择器功能：
- 显示当前 fast mode 状态 (ON/OFF)
- 显示定价信息 (`$30/$150 per Mtok`)
- 显示不可用原因（如组织禁用、网络错误等）
- 显示冷却状态及重置倒计时
- 支持 Tab 切换、Enter 确认、Esc 取消

### 2.3 Fast Icon 指示器

**文件**: `src/components/FastIcon.tsx`

在 PromptInput 边框上显示闪电图标：
- 激活状态: 彩色闪电 ⚡
- 冷却状态: 灰色暗淡闪电
- 悬停提示: 显示 `/fast` 命令提示（每会话仅显示 5 秒）

---

## 3. 具体技术实现

### 3.1 核心数据结构

**文件**: `src/utils/fastMode.ts`

```typescript
// 运行时状态（独立于用户设置）
type FastModeRuntimeState =
  | { status: 'active' }
  | { status: 'cooldown'; resetAt: number; reason: CooldownReason }

// 组织级别状态
type FastModeOrgStatus =
  | { status: 'pending' }
  | { status: 'enabled' }
  | { status: 'disabled'; reason: FastModeDisabledReason }

// 禁用原因
type FastModeDisabledReason = 
  | 'free'           // 免费账户
  | 'preference'     // 组织管理员禁用
  | 'extra_usage_disabled'  // 超出使用额度
  | 'network_error'  // 网络错误
  | 'unknown'        // 未知原因

// 冷却原因
type CooldownReason = 'rate_limit' | 'overloaded'
```

### 3.2 关键流程

#### 3.2.1 初始化流程

**文件**: `src/main.tsx`

```typescript
// 1. 导入 fast mode 工具函数
import { getInitialFastModeSetting, isFastModeEnabled, prefetchFastModeStatus, resolveFastModeStatusFromCache } from './utils/fastMode.js';

// 2. 在 AppState 初始化时设置初始值
fastMode: getInitialFastModeSetting(resolvedInitialModel),

// 3. 异步预取组织级别的 fast mode 状态
await prefetchFastModeStatus();
```

**初始值计算逻辑** (`getInitialFastModeSetting`):
1. 检查 `CLAUDE_CODE_DISABLE_FAST_MODE` 环境变量
2. 检查 fast mode 是否可用 (`getFastModeUnavailableReason`)
3. 检查当前模型是否支持 fast mode (`isFastModeSupportedByModel`)
4. 检查用户设置中的 `fastModePerSessionOptIn`（如启用，每会话需手动开启）
5. 返回用户设置中的 `fastMode` 值

#### 3.2.2 可用性检查流程

**文件**: `src/utils/fastMode.ts` (`getFastModeUnavailableReason`)

检查顺序（优先级从高到低）：
1. **Statsig Feature Flag**: `tengu_penguins_off` - 全局开关
2. **Bundle 模式检查**: 非 bundle 模式下可能需要原生二进制
3. **SDK 模式检查**: Agent SDK 非交互式会话默认禁用（除非通过 `--settings` 显式启用）
4. **API Provider 检查**: 仅支持 `firstParty`，Bedrock/Vertex/Foundry 返回错误
5. **组织状态检查**: 调用 `/api/claude_code_penguin_mode` 端点检查组织是否启用

#### 3.2.3 API 请求流程

**文件**: `src/services/api/claude.ts`

```typescript
// 1. 计算是否启用 fast mode
const isFastMode =
  isFastModeEnabled() &&
  isFastModeAvailable() &&
  !isFastModeCooldown() &&
  isFastModeSupportedByModel(options.model) &&
  !!options.fastMode

// 2. 首次启用时 latch beta header（会话稳定，避免缓存失效）
let fastModeHeaderLatched = getFastModeHeaderLatched() === true
if (!fastModeHeaderLatched && isFastMode) {
  fastModeHeaderLatched = true
  setFastModeHeaderLatched(true)
}

// 3. 在 retry context 中传递 fast mode 状态
const retryContext: RetryContext = {
  model: options.model,
  thinkingConfig: options.thinkingConfig,
  ...(isFastModeEnabled() && { fastMode: options.fastMode }),
}

// 4. 实际请求参数
const params: BetaMessageStreamParams = {
  // ... 其他参数
  ...(speed !== undefined && { speed }),  // 'fast' 或 undefined
}
```

**Beta Header**: `FAST_MODE_BETA_HEADER = 'fast-mode-2026-02-01'`

#### 3.2.4 速率限制与冷却流程

**文件**: `src/services/api/withRetry.ts`

当 fast mode 激活时遇到 429/529 错误：

```typescript
// 1. 检查是否为 overage 拒绝（额外使用额度耗尽）
const overageReason = error.headers?.get('anthropic-ratelimit-unified-overage-disabled-reason')
if (overageReason !== null && overageReason !== undefined) {
  handleFastModeOverageRejection(overageReason)  // 永久禁用 fast mode
  retryContext.fastMode = false
  continue
}

// 2. 短重试窗口（<20秒）：保持 fast mode 等待重试
const retryAfterMs = getRetryAfterMs(error)
if (retryAfterMs !== null && retryAfterMs < SHORT_RETRY_THRESHOLD_MS) {
  await sleep(retryAfterMs, options.signal, { abortError })
  continue
}

// 3. 长重试窗口：进入冷却期，降级到标准速度
const cooldownMs = Math.max(retryAfterMs ?? DEFAULT_FAST_MODE_FALLBACK_HOLD_MS, MIN_COOLDOWN_MS)
const cooldownReason: CooldownReason = is529Error(error) ? 'overloaded' : 'rate_limit'
triggerFastModeCooldown(Date.now() + cooldownMs, cooldownReason)
retryContext.fastMode = false
```

**冷却期常量**:
- `DEFAULT_FAST_MODE_FALLBACK_HOLD_MS = 30 * 60 * 1000` (30分钟)
- `SHORT_RETRY_THRESHOLD_MS = 20 * 1000` (20秒)
- `MIN_COOLDOWN_MS = 10 * 60 * 1000` (10分钟)

#### 3.2.5 组织状态预取流程

**文件**: `src/utils/fastMode.ts` (`prefetchFastModeStatus`)

```typescript
async function prefetchFastModeStatus(): Promise<void> {
  // 1. 检查节流（30秒最小间隔）
  if (now - lastPrefetchAt < PREFETCH_MIN_INTERVAL_MS) return
  
  // 2. 检查认证方式（OAuth 需 profile scope，或 API Key）
  const hasUsableOAuth = getClaudeAIOAuthTokens()?.accessToken && hasProfileScope()
  if (!hasUsableOAuth && !apiKey) {
    // 使用缓存值或默认禁用
    orgStatus = isAnt || cachedEnabled ? { status: 'enabled' } : { status: 'disabled', reason: 'preference' }
    return
  }
  
  // 3. 调用 API 获取组织状态
  const status = await fetchFastModeStatus(auth)
  
  // 4. 更新状态并持久化
  orgStatus = status.enabled 
    ? { status: 'enabled' } 
    : { status: 'disabled', reason: status.disabled_reason ?? 'preference' }
  saveGlobalConfig(current => ({ ...current, penguinModeOrgEnabled: status.enabled }))
  
  // 5. 通知监听器
  orgFastModeChange.emit(status.enabled)
}
```

**API 端点**: `GET /api/claude_code_penguin_mode`

### 3.3 状态管理

**AppState 中的 fastMode 字段** (`src/state/AppStateStore.ts`):

```typescript
export type AppState = DeepImmutable<{
  // ... 其他字段
  fastMode?: boolean  // 用户级别的 fast mode 偏好
}>
```

**设置 Schema** (`src/utils/settings/types.ts`):

```typescript
fastMode: z.boolean().optional().describe('When true, fast mode is enabled.'),
fastModePerSessionOptIn: z.boolean().optional().describe('When true, requires per-session opt-in.')
```

### 3.4 事件系统

**文件**: `src/utils/fastMode.ts`

```typescript
// 冷却触发事件（rate_limit / overloaded）
const cooldownTriggered = createSignal<[resetAt: number, reason: CooldownReason]>()
export const onCooldownTriggered = cooldownTriggered.subscribe

// 冷却过期事件
const cooldownExpired = createSignal()
export const onCooldownExpired = cooldownExpired.subscribe

// 组织状态变更事件
const orgFastModeChange = createSignal<[orgEnabled: boolean]>()
export const onOrgFastModeChanged = orgFastModeChange.subscribe

// Overage 拒绝事件
const overageRejection = createSignal<[message: string]>()
export const onFastModeOverageRejection = overageRejection.subscribe
```

**通知处理** (`src/hooks/notifs/useFastModeNotification.tsx`):

监听上述事件并显示用户通知：
- 组织启用 fast mode: "Fast mode is now available · /fast to turn on"
- 组织禁用 fast mode: "Fast mode has been disabled by your organization"
- 冷却开始: "Fast limit reached and temporarily disabled · resets in X"
- 冷却结束: "Fast limit reset · now using fast mode"
- Overage 拒绝: 根据原因显示具体消息（如 "extra usage credits exhausted"）

---

## 4. 关键代码路径与文件引用

### 4.1 命令实现

| 文件 | 职责 |
|------|------|
| `src/commands/fast/index.ts` | 命令注册、元数据、可用性控制 |
| `src/commands/fast/fast.tsx` | UI 选择器、状态切换逻辑 |

### 4.2 核心工具函数

| 文件 | 职责 |
|------|------|
| `src/utils/fastMode.ts` | 所有 fast mode 状态管理、API 检查、冷却逻辑 |
| `src/utils/modelCost.ts` | Opus 4.6 fast mode 定价 (`COST_TIER_30_150`) |
| `src/utils/immediateCommand.ts` | 推理配置命令的立即执行判断 |

### 4.3 API 服务

| 文件 | 职责 |
|------|------|
| `src/services/api/claude.ts` | API 请求构造、fast mode header 处理、speed 参数 |
| `src/services/api/withRetry.ts` | 重试逻辑、速率限制处理、冷却触发 |

### 4.4 UI 组件

| 文件 | 职责 |
|------|------|
| `src/components/FastIcon.tsx` | 闪电图标组件 |
| `src/components/PromptInput/PromptInput.tsx` | Fast mode picker 集成、keybinding 处理 |
| `src/components/PromptInput/useShowFastIconHint.ts` | Fast icon 提示显示逻辑 |
| `src/components/ModelPicker.tsx` | 模型选择器中的 fast mode 通知 |
| `src/hooks/notifs/useFastModeNotification.tsx` | Fast mode 相关通知监听 |

### 4.5 状态管理

| 文件 | 职责 |
|------|------|
| `src/state/AppStateStore.ts` | AppState 类型定义、fastMode 字段 |
| `src/utils/settings/types.ts` | Settings schema 中的 fastMode 配置 |

### 4.6 常量定义

| 文件 | 职责 |
|------|------|
| `src/constants/betas.ts` | `FAST_MODE_BETA_HEADER` 定义 |
| `src/constants/figures.ts` | `LIGHTNING_BOLT` 图标字符 |

---

## 5. 依赖与外部交互

### 5.1 外部 API

**组织状态端点**:
```
GET /api/claude_code_penguin_mode
Authorization: Bearer <access_token> 或 x-api-key: <api_key>
anthropic-beta: <oauth_beta_header>

Response: {
  enabled: boolean
  disabled_reason: 'free' | 'preference' | 'extra_usage_disabled' | 'network_error' | 'unknown' | null
}
```

**请求头**:
- `FAST_MODE_BETA_HEADER = 'fast-mode-2026-02-01'` - 启用 fast mode API 功能

### 5.2 内部依赖

```
src/commands/fast
├── index.ts ─────────────────┐
│                              │
└── fast.tsx ──────────────────┼──► src/utils/fastMode.ts ◄────┐
                               │       │                      │
                               │       ▼                      │
                               │  src/state/AppState.ts       │
                               │  src/utils/settings/settings.ts
                               │       │                      │
                               │       ▼                      │
                               │  src/services/api/claude.ts ──┘
                               │       │
                               ▼       ▼
                    src/components/FastIcon.tsx
                    src/components/PromptInput/PromptInput.tsx
```

### 5.3 配置依赖

**环境变量**:
- `CLAUDE_CODE_DISABLE_FAST_MODE=1` - 全局禁用 fast mode
- `CLAUDE_CODE_SKIP_FAST_MODE_NETWORK_ERRORS=1` - 跳过网络错误检查（企业代理环境）

**GrowthBook Feature Flags**:
- `tengu_penguins_off` - 全局关闭 fast mode（可配置原因）
- `tengu_marble_sandcastle` - 强制要求原生二进制模式
- `tengu_immediate_model_command` - 立即执行模型配置命令

**全局配置** (`~/.claude/config.json`):
- `penguinModeOrgEnabled` - 缓存的组织 fast mode 状态

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 网络依赖风险

**问题**: `prefetchFastModeStatus()` 依赖外部 API 调用，在企业代理环境下可能失败。

**缓解措施**:
- 提供 `CLAUDE_CODE_SKIP_FAST_MODE_NETWORK_ERRORS` 环境变量绕过
- 使用缓存值作为 fallback
- Ant 内部用户默认启用

**代码**:
```typescript
if (isEnvTruthy(process.env.CLAUDE_CODE_SKIP_FAST_MODE_NETWORK_ERRORS)) {
  return null  // 绕过网络错误
}
```

#### 6.1.2 缓存失效风险

**问题**: Beta header 的 session-stable latch 机制可能导致切换后缓存不一致。

**缓解措施**:
- Header latch 一旦启用，整个会话保持启用（避免缓存 key 变化）
- 实际的 fast mode 通过 `speed` 参数动态控制
- 冷却期通过运行时状态管理，不修改 header

#### 6.1.3 成本风险

**问题**: Fast mode 定价为标准 Opus 4.6 的 6 倍（`$30/$150` vs `$5/$25` per Mtok），用户可能意外产生高额费用。

**缓解措施**:
- UI 明确显示定价信息
- 需要显式用户确认（通过 `/fast` 命令）
- 支持 `fastModePerSessionOptIn` 设置，每会话需重新启用

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| 当前模型不支持 fast mode | 开启时自动切换到 `opus` 或 `opus[1m]` |
| 切换到不支持 fast mode 的模型 | 自动关闭 fast mode，显示通知 |
| 组织禁用 fast mode | 显示具体原因，禁止开启，关闭现有会话的 fast mode |
| 速率限制 (429) | 短窗口(<20s)保持重试，长窗口进入冷却 |
| 服务过载 (529) | 进入冷却，reason 标记为 'overloaded' |
| Overage 额度耗尽 | 永久禁用 fast mode（除非只是临时额度耗尽） |
| 远程模式 (--remote) | Fast mode 通知被抑制 |
| Agent SDK 模式 | 默认禁用，除非显式通过 settings 启用 |

### 6.3 改进建议

#### 6.3.1 可观测性增强

**建议**: 添加更多细粒度的 fast mode 使用指标

```typescript
// 当前已有事件
tengu_fast_mode_toggled
tengu_fast_mode_fallback_triggered
tengu_fast_mode_overage_rejected
tengu_org_penguin_mode_fetch_failed

// 建议添加
tengu_fast_mode_cooldown_expired  // 明确跟踪冷却结束
tengu_fast_mode_session_cost      // 跟踪 fast mode 产生的额外成本
tengu_fast_mode_model_auto_switch // 跟踪自动模型切换事件
```

#### 6.3.2 用户体验优化

**建议 1**: 在冷却期提供明确的进度指示
- 当前: 仅显示 "resets in X minutes"
- 优化: 添加进度条或更友好的时间格式化（如 "约 15 分钟后恢复"）

**建议 2**: 成本提醒阈值
- 当 fast mode 累计使用成本超过阈值时提醒用户
- 可在 settings 中配置 `fastModeCostWarningThreshold`

**建议 3**: 智能模式切换
- 在检测到用户频繁遇到冷却时，建议切换到标准模式
- 提供 "暂时禁用 fast mode 30 分钟" 的快捷选项

#### 6.3.3 代码结构优化

**建议 1**: 分离组织状态缓存逻辑

当前 `prefetchFastModeStatus` 函数较长，职责混杂：
- 节流控制
- 认证检查
- 缓存回退
- API 调用
- 错误处理

建议拆分为更小的纯函数：

```typescript
// 建议结构
async function prefetchFastModeStatus(): Promise<void> {
  if (shouldSkipPrefetch()) return
  
  const auth = resolveAuthForFastMode()
  if (!auth) {
    applyCachedOrgStatus()
    return
  }
  
  const status = await fetchWithRetry(auth)
  updateOrgStatus(status)
}
```

**建议 2**: 统一错误处理

当前错误消息分散在多个函数中 (`getDisabledReasonMessage`, `getOverageDisabledMessage`)，建议统一错误码系统：

```typescript
const FAST_MODE_ERROR_CODES = {
  ORG_DISABLED_FREE: 'fast_mode/org_disabled/free',
  ORG_DISABLED_PREFERENCE: 'fast_mode/org_disabled/preference',
  OVERAGE_OUT_OF_CREDITS: 'fast_mode/overage/out_of_credits',
  // ...
} as const
```

#### 6.3.4 安全性增强

**建议**: 添加 fast mode 使用审计日志

对于企业用户，记录每次 fast mode 启用/禁用的上下文：
- 触发原因（用户命令、模型切换、自动降级）
- 当时的模型设置
- 当时的成本累计

#### 6.3.5 测试覆盖

**当前测试缺口**:
- 组织状态变更的边界条件
- 冷却期的精确计时
- 多并发请求下的状态一致性
- 网络失败后的缓存回退

**建议**: 添加集成测试

```typescript
describe('fast mode integration', () => {
  it('should enter cooldown on 429 and auto-recover', async () => {
    // 模拟 API 返回 429
    // 验证进入冷却状态
    // 模拟时间推进
    // 验证冷却结束，恢复 fast mode
  })
  
  it('should handle org disable mid-session', async () => {
    // 启用 fast mode
    // 模拟组织禁用 API 响应
    // 验证自动禁用并通知用户
  })
})
```

---

## 附录：关键常量参考

| 常量 | 值 | 说明 |
|------|-----|------|
| `FAST_MODE_MODEL_DISPLAY` | `'Opus 4.6'` | UI 显示的模型名称 |
| `FAST_MODE_BETA_HEADER` | `'fast-mode-2026-02-01'` | API Beta Header |
| `COST_TIER_30_150` | `$30/$150 per Mtok` | Fast mode 定价 |
| `COST_TIER_5_25` | `$5/$25 per Mtok` | 标准 Opus 4.6 定价 |
| `DEFAULT_FAST_MODE_FALLBACK_HOLD_MS` | `30 * 60 * 1000` | 默认冷却期 30 分钟 |
| `SHORT_RETRY_THRESHOLD_MS` | `20 * 1000` | 短重试阈值 20 秒 |
| `MIN_COOLDOWN_MS` | `10 * 60 * 1000` | 最小冷却期 10 分钟 |
| `PREFETCH_MIN_INTERVAL_MS` | `30_000` | 组织状态预取间隔 30 秒 |

---

*文档生成时间: 2026-03-31*
*研究范围: src/commands/fast 及其直接依赖*
