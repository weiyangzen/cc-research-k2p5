# fastMode.ts 研究文档

## 场景与职责

`fastMode.ts` 是 Claude Code Fast Mode（内部代号 "penguin mode"）的完整状态管理与可用性判定中心。它负责：
1. 判定 Fast Mode 对用户是否可用（环境开关、订阅状态、组织策略、网络状态、模型兼容性）。
2. 管理 Fast Mode 的运行时状态（active / cooldown）。
3. 与后端 API 交互，预取组织级别的 Fast Mode 启用状态。
4. 处理 API 拒绝 Fast Mode 的各种场景（组织禁用、额外使用配额耗尽等）。
5. 提供 UI/调用方所需的统一状态查询接口。

## 功能点目的

### 1. 可用性判定

- **`isFastModeEnabled()`**: 环境级总开关。仅当 `CLAUDE_CODE_DISABLE_FAST_MODE` 为 falsy 时启用。
- **`isFastModeAvailable()` / `getFastModeUnavailableReason()`**: 综合判定 Fast Mode 不可用的原因，优先级如下：
  1. **Statsig/GrowthBook 开关**: `tengu_penguins_off` 可直接关闭并附带 reason 字符串。
  2. **Bundle 模式检查**: 非 bundled 模式下若 `tengu_marble_sandcastle` 为 true，则要求原生二进制。
  3. **非交互式会话/SDK 限制**: 非交互会话 + 优先第三方认证 + 非 Kairos 模式下，需要 `flagSettings.fastMode` 显式开启。
  4. **API Provider 限制**: 仅 First Party 可用（Bedrock/Vertex/Foundry 不可用）。
  5. **组织状态 (`orgStatus`)**: 从 API 预取的组织级启用状态。支持 `free`/`preference`/`extra_usage_disabled`/`network_error`/`unknown` 等 reason。
     - 对于 `network_error`/`unknown`，可通过 `CLAUDE_CODE_SKIP_FAST_MODE_NETWORK_ERRORS=1` 跳过（供企业代理环境使用）。

### 2. 模型与设置集成

- **`FAST_MODE_MODEL_DISPLAY`**: 当前 Fast Mode 使用的模型显示名（`Opus 4.6`）。
- **`getFastModeModel()`**: 返回 `opus` 或 `opus[1m]`（取决于 `isOpus1mMergeEnabled()`）。
- **`getInitialFastModeSetting()`**: 结合可用性、模型支持度、用户设置 `fastModePerSessionOptIn` 计算会话初始 Fast Mode 状态。
- **`isFastModeSupportedByModel()`**: 仅支持解析后模型名包含 `opus-4-6` 的模型。

### 3. 运行时状态管理

- **`FastModeRuntimeState`**: 区分 `active` 和 `cooldown`（带 `resetAt` 和 `reason`）。
- **`getFastModeRuntimeState()`**: 惰性检查 cooldown 是否过期，过期后自动切回 `active` 并 emit `cooldownExpired`。
- **`triggerFastModeCooldown(resetTimestamp, reason)`**: 进入 cooldown，记录 analytics 事件 `tengu_fast_mode_fallback_triggered`，emit `cooldownTriggered`。
- **`clearFastModeCooldown()`**: 手动清除 cooldown。
- **`getFastModeState(model, fastModeUserEnabled)`**: 对外暴露的统一状态：`off` / `cooldown` / `on`。

### 4. API 拒绝处理

- **`handleFastModeRejectedByAPI()`**: API 返回 400 "Fast mode is not enabled for your organization" 时，永久禁用并清除用户设置。
- **`handleFastModeOverageRejection(reason)`**: 处理 429 因额外使用配额不足导致的拒绝。
  - 区分多种 reason（`out_of_credits`、`org_level_disabled`、`member_level_disabled` 等）。
  - 仅当 reason 不是"信用耗尽"时永久禁用；否则保留，允许用户充值后恢复。
  - emit `overageRejection` 信号，供 UI 展示针对性提示。

### 5. 组织状态预取

- **`fetchFastModeStatus(auth)`**: 向 `/api/claude_code_penguin_mode` 发送 GET，支持 OAuth Bearer 或 API Key 认证。
- **`prefetchFastModeStatus()`**: 带节流（30s 最小间隔）、in-flight promise 去重、缓存 fallback 的预取逻辑。
  - 若 OAuth 无 `profile` scope 且无 API Key，直接从缓存推断状态。
  - 遇到 401/403（token revoked）时自动调用 `handleOAuth401Error` 刷新 token 后重试。
  - 失败时：ant 用户默认 enabled；外部用户回退到 `penguinModeOrgEnabled` 缓存值，无缓存则标记 `network_error`。
- **`resolveFastModeStatusFromCache()`**: 在启动节流窗口内不发起网络请求，仅从全局配置缓存推断状态，保证可用性检查不阻塞。

## 具体技术实现

### 核心类型

```ts
export type FastModeRuntimeState =
  | { status: 'active' }
  | { status: 'cooldown'; resetAt: number; reason: CooldownReason }

export type CooldownReason = 'rate_limit' | 'overloaded'

export type FastModeDisabledReason =
  | 'free'
  | 'preference'
  | 'extra_usage_disabled'
  | 'network_error'
  | 'unknown'

type FastModeOrgStatus =
  | { status: 'pending' }
  | { status: 'enabled' }
  | { status: 'disabled'; reason: FastModeDisabledReason }
```

### 信号系统

- `cooldownTriggered`: `createSignal<[resetAt: number, reason: CooldownReason]>`
- `cooldownExpired`: `createSignal()`
- `orgFastModeChange`: `createSignal<[orgEnabled: boolean]>`
- `overageRejection`: `createSignal<[message: string]>`

### API 预取流程

```
prefetchFastModeStatus()
  -> isEssentialTrafficOnly()? return
  -> isFastModeEnabled()? return
  -> inflightPrefetch? return 同一 promise
  -> 30s 节流检查
  -> 无可用 auth? 从缓存推断
  -> fetchWithCurrentAuth()
     -> axios.get(endpoint, { headers })
     -> 401/403 revoked? -> handleOAuth401Error -> retry
  -> 更新 orgStatus
  -> 若状态变化 -> updateSettingsForSource / saveGlobalConfig / emit orgFastModeChange
  -> catch -> ant 默认 enabled，外部用户 fallback 到缓存/network_error
```

## 关键代码路径与文件引用

- **本文件**: `src/utils/fastMode.ts`
- **OAuth 配置**: `src/constants/oauth.js` (`getOauthConfig`, `OAUTH_BETA_HEADER`)
- **GrowthBook**: `src/services/analytics/growthbook.js` (`getFeatureValue_CACHED_MAY_BE_STALE`)
- **启动状态**: `src/bootstrap/state.js` (`getIsNonInteractiveSession`, `getKairosActive`, `preferThirdPartyAuthentication`)
- **Analytics**: `src/services/analytics/index.js` (`logEvent`)
- **认证**: `src/utils/auth.js` (`getAnthropicApiKey`, `getClaudeAIOAuthTokens`, `handleOAuth401Error`, `hasProfileScope`)
- **Bundle 模式**: `src/utils/bundledMode.js` (`isInBundledMode`)
- **全局配置**: `src/utils/config.js` (`getGlobalConfig`, `saveGlobalConfig`)
- **调试日志**: `src/utils/debug.js` (`logForDebugging`)
- **环境工具**: `src/utils/envUtils.js` (`isEnvTruthy`)
- **模型解析**: `src/utils/model/model.js` (`getDefaultMainLoopModelSetting`, `isOpus1mMergeEnabled`, `parseUserSpecifiedModel`)
- **API Provider**: `src/utils/model/providers.js` (`getAPIProvider`)
- **隐私级别**: `src/utils/privacyLevel.js` (`isEssentialTrafficOnly`)
- **设置系统**: `src/utils/settings/settings.js` (`getInitialSettings`, `getSettingsForSource`, `updateSettingsForSource`)
- **信号基元**: `src/utils/signal.js` (`createSignal`)
- **调用方**: `src/utils/modelCost.ts`（通过 `getFastModeModel` 等）

## 依赖与外部交互

- **第三方库**: `axios`
- **内部模块**: 如上所列
- **环境变量**:
  - `CLAUDE_CODE_DISABLE_FAST_MODE`
  - `CLAUDE_CODE_SKIP_FAST_MODE_NETWORK_ERRORS`
- **API 端点**: `GET /api/claude_code_penguin_mode`

## 风险、边界与改进建议

1. **`orgStatus` 的模块级可变状态**
   - `orgStatus` 是模块级 `let` 变量，在并发预取和快速状态查询之间存在竞态窗口。虽然 `inflightPrefetch` 做了去重，但 `getFastModeUnavailableReason()` 的调用方可能在 `doFetch` 执行过程中读到旧的 `pending` 或 `enabled` 状态。建议：将 `orgStatus` 的读取和更新封装为原子操作，或增加版本号校验。

2. **网络跳过的安全边界**
   - `CLAUDE_CODE_SKIP_FAST_MODE_NETWORK_ERRORS` 允许完全绕过组织禁用检查，仅用于企业代理环境。若该环境变量被恶意设置，可能导致用户持续发送会被 API 拒绝的请求。建议：增加更细粒度的跳过策略（如仅跳过一次、或要求同时满足特定安装方式）。

3. **`handleFastModeOverageRejection` 的 reason 映射硬编码**
   - 后端可能新增 overage reason，前端映射表中的 `default` 分支会返回模糊的 "extra usage not available"。建议：与后端协商维护一份共享的 reason 枚举，或至少将映射表抽离到独立配置文件中。

4. ** cooldown 的客户端时钟依赖**
   - `resetAt` 基于客户端 `Date.now()` 计算。若用户系统时钟在 cooldown 期间被调整，可能导致 cooldown 提前结束或无限延长。建议：结合服务器返回的相对时长（如 `retry-after`）进行校正。

5. **测试覆盖缺失**
   - 未找到 `fastMode.ts` 的单元测试文件。该模块涉及复杂的网络、状态、设置交互，建议增加 mock axios + mock settings + mock config 的单元测试，覆盖预取成功/失败/401/token刷新/cooldown触发/overage拒绝等场景。

6. **`fetchFastModeStatus` 的认证分支复杂度**
   - OAuth 与 API Key 的 header 构造、scope 检查、token 刷新逻辑交织在一起，增加了维护难度。建议：将认证构造抽象到 `auth.ts` 的一个专用函数（如 `getFastModeAuthHeaders()`）中。
