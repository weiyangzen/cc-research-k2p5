# 研究文档：src/commands/extra-usage

## 1. 场景与职责

`src/commands/extra-usage/` 实现了 Claude Code CLI 的 `/extra-usage` 斜杠命令。该命令的核心职责是：**当用户遇到速率限制或需要启用额外用量（overage/extra usage）时，提供一条自助通道**。

具体场景包括：
- 用户触发了 Claude.ai 的速率限制，需要购买/启用 extra usage 以继续工作。
- Team/Enterprise 组织的普通成员没有账单权限，需要向管理员提交“提高限额”请求。
- 用户在设置页（`/usage`）或速率限制提示（RateLimitMessage）中被引导使用该命令。
- Fast Mode 因 `extra_usage_disabled` 被拒绝时，系统提示用户运行 `/extra-usage` 来启用。

该命令区分**交互式会话**（TUI）和**非交互式会话**（如 `-p` / CI / Agent SDK），分别提供 JSX 弹窗体验和纯文本输出。

---

## 2. 功能点目的

| 功能点 | 目的 |
|--------|------|
| **访问标记** | 第一次运行时在全局配置中写入 `hasVisitedExtraUsage: true`，用于控制 Overage Credit Upsell 的展示策略（避免对已知情用户重复打扰）。 |
| **缓存失效** | 调用 `invalidateOverageCreditGrantCache()`，确保用户在命令执行后能立即看到最新的 overage 授权状态，而不是 stale cache。 |
| **权限分流** | 根据 `hasClaudeAiBillingAccess()` 和订阅类型（Team/Enterprise vs Pro/Max）决定走“向管理员发请求”还是“打开浏览器自行处理”。 |
| **管理员请求流** | 对无账单权限的 Team/Enterprise 用户：检查是否已 unlimited → 检查 eligibility → 检查 pending/dismissed 请求 → 创建 `limit_increase` 类型的 admin request。 |
| **浏览器跳转** | 对有账单权限或个人订阅用户：调用系统浏览器打开 `claude.ai/settings/usage` 或 `claude.ai/admin-settings/usage`。 |
| **交互式重新登录** | 在 TUI 中，如果命令触发了浏览器跳转，执行完毕后会渲染 `<Login>` 组件，引导用户重新登录以刷新 OAuth 状态。 |

---

## 3. 具体技术实现

### 3.1 文件结构与模块划分

```
src/commands/extra-usage/
├── index.ts                      # 命令注册入口：导出 extraUsage (local-jsx) 和 extraUsageNonInteractive (local)
├── extra-usage-core.ts           # 纯逻辑核心：runExtraUsage()
├── extra-usage.tsx               # 交互式实现：call(onDone, context) → ReactNode
└── extra-usage-noninteractive.ts # 非交互式实现：call() → { type: 'text', value: string }
```

### 3.2 命令注册与启用策略（index.ts）

```ts
export const extraUsage = {
  type: 'local-jsx',
  name: 'extra-usage',
  description: 'Configure extra usage to keep working when limits are hit',
  isEnabled: () => isExtraUsageAllowed() && !getIsNonInteractiveSession(),
  load: () => import('./extra-usage.js'),
} satisfies Command

export const extraUsageNonInteractive = {
  type: 'local',
  name: 'extra-usage',
  supportsNonInteractive: true,
  description: 'Configure extra usage to keep working when limits are hit',
  isEnabled: () => isExtraUsageAllowed() && getIsNonInteractiveSession(),
  get isHidden() { return !getIsNonInteractiveSession() },
  load: () => import('./extra-usage-noninteractive.js'),
} satisfies Command
```

- `isExtraUsageAllowed()` 受 `DISABLE_EXTRA_USAGE_COMMAND` 环境变量和 `isOverageProvisioningAllowed()` 双重控制。
- `isOverageProvisioningAllowed()`（`src/utils/auth.ts:1623`）限制：必须是 Claude.ai 订阅用户，且 billingType 属于 Stripe / Apple / Google Play 订阅（排除 AWS Marketplace 等不支持购买 extra usage 的渠道）。
- 两个变体通过 `getIsNonInteractiveSession()` 互斥，确保同一时刻只有一个可见。

### 3.3 核心流程：runExtraUsage()（extra-usage-core.ts）

返回类型为 discriminated union：

```ts
type ExtraUsageResult =
  | { type: 'message'; value: string }
  | { type: 'browser-opened'; url: string; opened: boolean }
```

执行步骤：

1. **标记访问**：若 `hasVisitedExtraUsage` 为 false，设为 true。
2. **缓存失效**：调用 `invalidateOverageCreditGrantCache()` 清除当前 org 的缓存条目。
3. **获取订阅与账单状态**：
   - `subscriptionType = getSubscriptionType()`
   - `hasBillingAccess = hasClaudeAiBillingAccess()`
4. **Team/Enterprise + 无账单权限分支**（最复杂分支）：
   - 调用 `fetchUtilization()` 获取 `extra_usage` 字段；若 `is_enabled && monthly_limit === null`，返回“Your organization already has unlimited extra usage.”
   - 调用 `checkAdminRequestEligibility('limit_increase')`；若 `is_allowed === false`，返回“Please contact your admin...”
   - 调用 `getMyAdminRequests('limit_increase', ['pending', 'dismissed'])`；若存在记录，返回“You have already submitted a request...”
   - 调用 `createAdminRequest({ request_type: 'limit_increase', details: null })`；成功则返回请求已发送的消息。
   - 任何 API 错误都被 `logError` 捕获并继续 fall through，最终返回通用联系管理员消息。
5. **个人用户 / 有账单权限分支**：
   - 构造 URL：`team/enterprise` → `https://claude.ai/admin-settings/usage`，否则 `https://claude.ai/settings/usage`
   - 调用 `openBrowser(url)` 打开系统默认浏览器；返回 `browser-opened` 结果。
   - 若浏览器打开失败，返回带 URL 的文本错误消息。

### 3.4 交互式渲染层（extra-usage.tsx）

```ts
export async function call(
  onDone: LocalJSXCommandOnDone,
  context: LocalJSXCommandContext,
): Promise<React.ReactNode | null> {
  const result = await runExtraUsage()
  if (result.type === 'message') {
    onDone(result.value)
    return null
  }
  return <Login startingMessage="..." onDone={success => {
    context.onChangeAPIKey()
    onDone(success ? 'Login successful' : 'Login interrupted')
  }} />
}
```

- 当结果是纯消息时，直接 `onDone` 结束命令。
- 当结果是浏览器跳转时，渲染 `<Login>` 组件（来自 `src/commands/login/login.tsx`），强制用户完成一次 OAuth 重新登录，确保浏览器端的设置变更能同步到 CLI 的 API key / OAuth token 状态。

### 3.5 非交互式层（extra-usage-noninteractive.ts）

简单地将 `runExtraUsage()` 的结果统一转换为 `{ type: 'text', value: string }`，适用于 `-p` / CI 场景。

### 3.6 关键数据结构

**AdminRequest（`src/services/api/adminRequests.ts`）**
```ts
type AdminRequest = {
  uuid: string
  status: 'pending' | 'approved' | 'dismissed'
  requester_uuid?: string | null
  created_at: string
} & (
  | { request_type: 'limit_increase'; details: null }
  | { request_type: 'seat_upgrade'; details: AdminRequestSeatUpgradeDetails }
)
```

**ExtraUsage（`src/services/api/usage.ts`）**
```ts
type ExtraUsage = {
  is_enabled: boolean
  monthly_limit: number | null
  used_credits: number | null
  utilization: number | null
}
```

**全局配置字段（`src/utils/config.ts`）**
- `hasVisitedExtraUsage?: boolean` — 访问标记
- `overageCreditGrantCache?: Record<string, { info: {...}, timestamp: number }>` — org 级别的 overage credit grant 缓存

---

## 4. 关键代码路径与文件引用

### 4.1 本目录文件

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `src/commands/extra-usage/index.ts` | 命令定义与启用条件 | `extraUsage`, `extraUsageNonInteractive` |
| `src/commands/extra-usage/extra-usage-core.ts` | 业务逻辑核心 | `runExtraUsage(): Promise<ExtraUsageResult>` |
| `src/commands/extra-usage/extra-usage.tsx` | TUI 交互式入口 | `call(onDone, context): Promise<ReactNode \| null>` |
| `src/commands/extra-usage/extra-usage-noninteractive.ts` | 非交互式入口 | `call(): Promise<{ type: 'text', value }>` |

### 4.2 上游调用方（谁在用 extra-usage）

| 文件 | 用法 | 说明 |
|------|------|------|
| `src/commands.ts` | `import { extraUsage, extraUsageNonInteractive }` | 注册到全局命令列表 `COMMANDS()` |
| `src/commands/rate-limit-options/rate-limit-options.tsx` | `import { call as extraUsageCall } from '../extra-usage/extra-usage.js'` | 速率限制选项菜单中选择“extra-usage”时嵌套调用 |
| `src/components/messages/RateLimitMessage.tsx` | `import { extraUsage } from 'src/commands/extra-usage/index.js'` | 在 upsell 消息中根据 `extraUsage.isEnabled()` 动态决定提示文案 |
| `src/components/Settings/Usage.tsx` | `import { extraUsage as extraUsageCommand }` | 设置页展示 extra usage 状态，未启用时提示 `/extra-usage to enable` |
| `src/components/LogoV2/OverageCreditUpsell.tsx` | 读取 `config.hasVisitedExtraUsage` | 控制 overage credit upsell 的展示（已访问则隐藏） |
| `src/services/tips/tipRegistry.ts` | 在 tip 内容中硬编码 `/extra-usage` | 旋转提示中引导用户领取 extra usage credit |
| `src/services/rateLimitMessages.ts` | 引用 `isOverageProvisioningAllowed()` | 5-hour / overage 警告文案中提示 `/extra-usage to request more` |
| `src/utils/fastMode.ts` | 错误消息中硬编码 `/extra-usage to enable` | `extra_usage_disabled` 场景下的 fast mode 禁用提示 |
| `src/services/api/errors.ts` | 错误消息中硬编码 `run /extra-usage to enable` | 1M context entitlement rejection (headerless 429) 提示 |
| `src/services/mockRateLimits.ts` | 定义 `'extra-usage-required'` mock 场景 | 用于测试 1M context 需要 extra usage 的错误路径 |

### 4.3 下游依赖方（extra-usage 调用了谁）

| 文件 | 用法 | 说明 |
|------|------|------|
| `src/services/api/adminRequests.ts` | `checkAdminRequestEligibility`, `getMyAdminRequests`, `createAdminRequest` | Team/Enterprise 无账单权限用户向管理员发请求 |
| `src/services/api/overageCreditGrant.ts` | `invalidateOverageCreditGrantCache()` | 清除当前 org 的 overage credit grant 缓存 |
| `src/services/api/usage.ts` | `fetchUtilization()` | 获取包含 `extra_usage` 的利用率数据 |
| `src/utils/auth.ts` | `getSubscriptionType`, `isOverageProvisioningAllowed` | 订阅类型判断、命令启用门控 |
| `src/utils/billing.ts` | `hasClaudeAiBillingAccess()` | 判断用户是否有账单/管理员权限 |
| `src/utils/browser.ts` | `openBrowser(url)` | 打开系统默认浏览器 |
| `src/utils/config.ts` | `getGlobalConfig`, `saveGlobalConfig` | 读写 `hasVisitedExtraUsage` |
| `src/bootstrap/state.ts` | `getIsNonInteractiveSession()` | 区分交互式与非交互式命令注册 |
| `src/commands/login/login.tsx` | `<Login startingMessage ... onDone ... />` | 浏览器跳转后引导重新登录 |

---

## 5. 依赖与外部交互

### 5.1 HTTP API 端点

通过 `src/services/api/adminRequests.ts` 和 `src/services/api/usage.ts` 访问以下后端接口：

- `GET /api/oauth/usage` — 获取利用率（含 `extra_usage`）
- `GET /api/oauth/organizations/{orgUUID}/admin_requests/eligibility?request_type=limit_increase` — 检查是否可以发管理员请求
- `GET /api/oauth/organizations/{orgUUID}/admin_requests/me?request_type=limit_increase&statuses=pending&statuses=dismissed` — 查询自己已有的请求
- `POST /api/oauth/organizations/{orgUUID}/admin_requests` — 创建 `limit_increase` 请求

所有请求均通过 `prepareApiRequest()` 获取 `accessToken` 和 `orgUUID`，并携带 OAuth headers。

### 5.2 外部系统交互

- **系统浏览器**：通过 `openBrowser()`（`src/utils/browser.ts`）调用平台原生命令：
  - macOS: `open <url>`
  - Linux: `xdg-open <url>`
  - Windows: `rundll32 url,OpenURL <url>` 或 `explorer`
  - 支持 `BROWSER` 环境变量覆盖。
- **全局配置文件**：通过 `saveGlobalConfig()` 写入 `~/.claude.json`（或等效路径），更新 `hasVisitedExtraUsage` 和 `overageCreditGrantCache`。

### 5.3 运行时环境变量

- `DISABLE_EXTRA_USAGE_COMMAND` — 若设为 truthy，命令完全禁用。
- `BROWSER` — 覆盖默认浏览器打开命令。

---

## 6. 风险、边界与改进建议

### 6.1 风险点

1. **API 错误静默吞没（Swallowing）**
   - `extra-usage-core.ts` 中对 `fetchUtilization`、`checkAdminRequestEligibility`、`getMyAdminRequests`、`createAdminRequest` 的调用均包裹了 `try/catch`，仅 `logError` 后继续 fall through。
   - **风险**：用户可能看不到真实的失败原因（如网络错误、401 token 过期），只能看到一条模糊的“Please contact your admin...”。
   - **建议**：在最终 fallback 消息中区分“网络错误”与“权限不足”，或至少将原始错误附加到 debug log 中供 `--debug` 排查。

2. **浏览器打开失败后的用户体验断层**
   - `openBrowser` 返回 `opened: false` 时，交互式版本仍然会继续渲染 `<Login>` 组件，用户可能误以为浏览器已成功打开。
   - **建议**：在 `extra-usage.tsx` 中检查 `result.opened`，若失败可直接显示文本错误并跳过 Login，避免误导。

3. **硬编码 URL 与多环境支持**
   - `claude.ai/settings/usage` 和 `claude.ai/admin-settings/usage` 是硬编码的生产环境 URL。
   - **风险**：内部测试环境或 staging 无法通过该命令跳转到对应环境的管理后台。
   - **建议**：将 URL 前缀收敛到 `getOauthConfig()` 或环境变量中，与 API base URL 保持一致。

4. **无单元测试覆盖**
   - 搜索整个 `src/` 未发现任何 `*.test.*` 文件匹配 extra-usage。
   - **风险**：`runExtraUsage()` 中的多分支逻辑（eligibility → pending → create）缺乏自动化回归保障，重构时易引入回归。
   - **建议**：为核心逻辑添加单元测试，重点覆盖：
     - Team/Enterprise 各子分支（unlimited / not allowed / pending / success / error）
     - 浏览器打开成功/失败路径
     - `hasVisitedExtraUsage` 状态写入

5. **缓存失效范围**
   - `invalidateOverageCreditGrantCache()` 仅清除当前 org 的缓存，但 `fetchUtilization()` 本身没有缓存，每次调用都走网络。
   - **建议**：评估是否需要在 `runExtraUsage` 前也清除 utilization 缓存（如果未来引入缓存的话），目前无影响但值得记录。

### 6.2 边界情况

- **非交互式会话**：`extraUsageNonInteractive` 不会渲染 `<Login>`，因此浏览器打开后不会自动触发重新登录。这在 CI 场景是预期行为，但用户需要手动重新认证。
- **Mock 限制测试**：`src/services/mockRateLimits.ts` 提供了 `'extra-usage-required'` 场景，用于模拟 1M context 需要 extra usage 的 429 错误，说明该命令与错误处理链路有紧密耦合。
- **多组织用户**：`hasVisitedExtraUsage` 是全局标志，不区分 org。如果用户从 org A（已访问）切换到 org B，upsell 仍会被隐藏。这在当前产品策略下可能是可接受的（“用户已经知道这个功能”）。

### 6.3 改进建议

| 优先级 | 建议 |
|--------|------|
| P1 | 增加 `extra-usage-core.ts` 的单元测试，覆盖所有分支和错误路径。 |
| P2 | 将浏览器跳转 URL 从硬编码改为通过配置/环境变量注入，支持多环境。 |
| P3 | 优化错误处理：在最终 fallback 中向用户暴露更具体的失败原因（如网络错误 vs 服务器错误）。 |
| P4 | 在 `extra-usage.tsx` 中处理 `opened === false` 的情况，避免在浏览器未打开时仍强制进入 Login 流程。 |
| P5 | 考虑将 `hasVisitedExtraUsage` 细化为 per-org 标志，以支持多组织用户的精准 upsell 控制。 |
