# `src/components/Passes` 研究

## 场景与职责

`src/components/Passes` 当前只有一个实现文件：`src/components/Passes/Passes.tsx`。它不是独立页面，而是 Claude Code 终端 REPL 中 `/passes` 本地 JSX 命令的主体 UI，负责把“guest passes / referral”能力从缓存与网络层投射成可交互的终端卡片。

这一目录的职责边界比较清晰：

- 命令发现与入口不在本目录，而在 `src/commands.ts:129`、`src/commands/passes/index.ts:7-21`、`src/commands/passes/passes.tsx:7-22`。
- 资格判断、缓存、网络请求不在本目录，而在 `src/services/api/referral.ts:26-280`。
- 首屏预热与“本次会话是否能看到 `/passes`”的前提不在本目录，而在 `src/main.tsx:2338-2356`。
- 欢迎页 upsell、右侧 feed 和旋转 tips 也会消费同一份 guest passes 缓存，但不直接复用 `Passes` 组件本身，分别位于 `src/components/LogoV2/GuestPassesUpsell.tsx:8-68`、`src/components/LogoV2/feedConfigs.tsx:74-90`、`src/services/tips/tipRegistry.ts:591-607`。

因此，`Passes` 目录本质上承担的是“终端内 guest passes 展示层”的责任：

- 展示当前剩余可分享 pass 数量和已兑换状态。
- 展示 referral link，并允许用户按 Enter 复制。
- 根据 eligibility 返回的奖励信息切换文案和 Terms 链接。
- 处理 Esc / Ctrl-C / Ctrl-D 等退出路径，向命令框架回传 `onDone(...)`。

## 功能点目的

### 1. `/passes` 命令入口后的主视图

`src/commands/passes/passes.tsx:7-22` 在真正渲染 `Passes` 组件前，会把 `hasVisitedPasses` 写入全局配置，并记录 `passesLastSeenRemaining`。这一步的目的不是 UI 本身，而是“看过 `/passes` 后停止继续做 upsell 提示”。

### 2. 将资格判断与兑换明细拆成两段

`Passes.tsx` 的 `useEffect` 先调用 `getCachedOrFetchPassesEligibility()`，再根据 campaign 调用 `fetchReferralRedemptions()`（`src/components/Passes/Passes.tsx:53-107`）。设计意图是：

- eligibility 走缓存优先，降低命令打开时的阻塞。
- redemptions 只有在已确认 eligible 后才请求，避免无意义调用。

### 3. 终端化展示剩余 pass

`Passes.tsx` 不使用通用列表，而是把 pass 渲染成 ASCII ticket（`src/components/Passes/Passes.tsx:134-154`），已兑换状态用灰色和斜杠表现。目的不是复杂逻辑，而是让 REPL 内部体验保持轻量、低依赖、跨终端可读。

### 4. 复制 referral link

组件没有用通用 keybinding action 处理 Enter，而是直接使用 `useInput` 监听 `key.return`（`src/components/Passes/Passes.tsx:44-52`）。其目的很直接：当页面里有 referral link 时，Enter 变成“复制链接并退出”的快捷动作。

### 5. 与首页 upsell / tips 共用状态

guest passes 相关状态不是局部的。`passesEligibilityCache`、`passesUpsellSeenCount`、`hasVisitedPasses`、`passesLastSeenRemaining` 都存在 `GlobalConfig` 中（`src/utils/config.ts:301-316`），这样：

- 启动预取可以提前准备 `/passes` 的可见性。
- 欢迎页 upsell 可以在用户尚未手动输入 `/passes` 前先提示。
- 当剩余 pass 数增加时，upsell 计数会被重置（`src/components/LogoV2/GuestPassesUpsell.tsx:8-20`）。

## 具体技术实现（关键流程/数据结构/协议/命令）

### 1. 触发链路

完整链路可以概括为：

1. REPL 启动后，`src/main.tsx:2347-2356` 在非 bare 且未被节流时调用 `prefetchPassesEligibility()`。
2. `src/services/api/referral.ts:274-280` 在隐私级别不是 `essential-traffic` 时，触发 `getCachedOrFetchPassesEligibility()`。
3. `src/services/api/referral.ts:231-268` 根据 `GlobalConfig.passesEligibilityCache[orgId]` 决定：
   - 无缓存：后台发请求，但当前返回 `null`。
   - 缓存过期：先返回旧值，再后台刷新。
   - 缓存新鲜：直接返回缓存。
4. 命令注册层 `src/commands/passes/index.ts:17-19` 用 `checkCachedPassesEligibility()` 决定 `/passes` 是否隐藏。
5. 用户进入 `/passes` 后，`src/commands/passes/passes.tsx:7-22` 写入已访问状态并渲染 `<Passes onDone={...} />`。
6. `src/components/Passes/Passes.tsx:53-107` 再次读取 eligibility，并串行请求 redemptions，最终构造本地 `PassStatus[]`。

### 2. 资格与缓存模型

`src/services/api/referral.ts` 是整个 guest passes 能力的中心：

- `shouldCheckForPasses()`（`71-77`）要求同时满足：
  - 存在 `organizationUuid`
  - `isClaudeAISubscriber()` 为真（`src/utils/auth.ts:1564-1570`）
  - `getSubscriptionType() === 'max'`（`src/utils/auth.ts:1662-1672`）
- `checkCachedPassesEligibility()`（`83-126`）只看缓存，不做网络请求。
- `fetchAndStorePassesEligibility()`（`174-220`）通过 `fetchInProgress` 去重并写回 `passesEligibilityCache`。
- `CACHE_EXPIRATION_MS = 24 * 60 * 60 * 1000`（`20-24`），说明缓存窗口是 24 小时。

这意味着 `/passes` 是否可见，首先取决于“用户是不是 Claude.ai Max 订阅用户”，其次取决于“本地是否已有缓存”。

### 3. 组件内部状态结构

`src/components/Passes/Passes.tsx:28-32` 有 5 个核心 state：

- `loading: boolean`
- `passStatuses: PassStatus[]`
- `isAvailable: boolean`
- `referralLink: string | null`
- `referrerReward: ReferrerRewardInfo | null | undefined`

本目录唯一显式定义的数据结构是：

```ts
type PassStatus = {
  passNumber: number;
  isAvailable: boolean;
};
```

另外几个远端类型来自 `../../services/oauth/types.js`，但当前工作区没有找到该文件。结合消费方代码，可做如下“基于消费方推断”：

- `ReferralEligibilityResponse` 至少包含：
  - `eligible: boolean`
  - `referral_code_details?: { referral_link?: string; campaign?: string }`
  - `referrer_reward?: ReferrerRewardInfo | null`
  - `remaining_passes?: number`
- `ReferralRedemptionsResponse` 至少包含：
  - `redemptions?: unknown[]`
  - `limit?: number`
- `ReferrerRewardInfo` 至少包含：
  - `currency: string`
  - `amount_minor_units: number`

这组推断同时被 `src/services/api/referral.ts:139-167`、`src/components/Passes/Passes.tsx:57-90`、`src/utils/config.ts:11-14,301-305` 共同印证。

### 4. 请求协议与外部 API

guest passes 依赖两个 OAuth API：

```text
GET {BASE_API_URL}/api/oauth/organizations/{orgUUID}/referral/eligibility?campaign=...
GET {BASE_API_URL}/api/oauth/organizations/{orgUUID}/referral/redemptions?campaign=...
```

请求构造来自：

- `src/constants/oauth.ts:60-104`
- `src/utils/teleport/api.ts:181-198,276-281`
- `src/services/api/referral.ts:26-65`

公共请求头包括：

- `Authorization: Bearer <accessToken>`
- `Content-Type: application/json`
- `anthropic-version: 2023-06-01`
- `x-organization-uuid: <orgUUID>`

其中 `orgUUID` 与 OAuth token 来自 `prepareApiRequest()`（`src/utils/teleport/api.ts:181-198`）。如果当前不是 Claude.ai 认证会话，而只是 API key，会直接抛错。

### 5. UI 渲染与排序策略

`Passes.tsx` 的渲染分三段：

- `loading === true`：显示 “Loading guest pass information…”（`109-117`）
- `!isAvailable`：显示 “Guest passes are not currently available.”（`119-127`）
- available：渲染标题、ticket、referral link、文案、Terms 链接、底部交互提示（`155-182`）

可用数量通过 `count(passStatuses, p => p.isAvailable)` 计算（`129`），随后又做了一次排序：

```ts
const sortedPasses = [...passStatuses].sort((a, b) => +b.isAvailable - +a.isAvailable);
```

这会把未兑换 pass 放在前面，再显示已兑换 pass。最终 UI 只渲染 `sortedPasses.slice(0, 3)`（`159-160`），这和服务端 `limit` 是解耦的。

### 6. 键盘交互与退出行为

组件有三条输入链：

- `useKeybinding('confirm:no', handleCancel, { context: 'Confirmation' })`
  - 代码在 `src/components/Passes/Passes.tsx:36-43`
  - keybinding 解析逻辑在 `src/keybindings/useKeybinding.ts:33-97`
  - UI 文案把它描述为 `Esc to cancel`，但真实键位仍由 keybinding 配置解析器决定。
- `useExitOnCtrlCDWithKeybindings(...)`
  - 代码在 `src/components/Passes/Passes.tsx:33-35`
  - hook 封装在 `src/hooks/useExitOnCtrlCDWithKeybindings.ts:18-24`
  - 核心实现 `src/hooks/useExitOnCtrlCD.ts:21-94` 说明 Ctrl-C / Ctrl-D 是硬编码的双击退出路径，第一次按下只把 `exitState.pending` 置为 true，第二次才真正退出。
- `useInput` 直接监听 Enter
  - 代码在 `src/components/Passes/Passes.tsx:44-52`
  - 文件顶部有 lint disable 注释，明确承认这是一个刻意绕过统一 keybinding 系统的交互。

### 7. 终端剪贴板协议

复制链接依赖 `setClipboard(referralLink)`（`src/components/Passes/Passes.tsx:45-49`），其实现位于 `src/ink/termio/osc.ts:138-218`。这是一个真实的终端协议链路，而不是简单的 JS clipboard：

- 优先尝试原生 clipboard 工具：
  - macOS: `pbcopy`
  - Linux: `wl-copy` / `xclip` / `xsel`
  - Windows: `clip`
- 若处于 tmux，先执行 `tmux load-buffer`（`90-102`）
- 同时构造 OSC 52 序列：
  - 非 tmux 场景输出原始 OSC 52
  - tmux 场景输出 DCS passthrough 包裹后的 OSC 52（`117-157`）

`Passes` 组件随后把返回字符串手动写到 `process.stdout`（`47`），说明复制并不是 React UI 行为，而是“向终端输出 escape sequence”。

### 8. 文案与奖励金额格式化

`formatCreditAmount()` 在 `src/services/api/referral.ts:128-144` 内维护货币符号表，将 `amount_minor_units / 100` 格式化为展示金额。`Passes`、`GuestPassesUpsell`、`createGuestPassesFeed()`、spinner tips 都共享这套金额格式化逻辑。

### 9. upsell / feed / tip 的复用逻辑

虽然这些代码不在 `src/components/Passes` 目录内，但它们是理解本目录职责的必要上下文：

- `src/components/LogoV2/GuestPassesUpsell.tsx:8-34`
  - 当 `remaining > passesLastSeenRemaining` 时重置 `passesUpsellSeenCount` 和 `hasVisitedPasses`
  - 只在 `eligible && hasCache` 且未超过展示次数、未访问过 `/passes` 时才显示
- `src/components/LogoV2/GuestPassesUpsell.tsx:43-54`
  - 每次展示都会记录 `tengu_guest_passes_upsell_shown`
- `src/components/LogoV2/CondensedLogo.tsx:35-42,124-125`
  - condensed logo 中触发 upsell 展示并累加 seen count
- `src/components/LogoV2/LogoV2.tsx:70,126-129,421`
  - 常规 LogoV2 布局里同样展示 guest passes upsell，并把 `/passes` feed 放进右栏
- `src/components/LogoV2/feedConfigs.tsx:74-90`
  - `/passes` feed 的 footer 直接是 `/passes`
- `src/services/tips/tipRegistry.ts:591-607`
  - 旋转 tip 在 `hasVisitedPasses === false` 且缓存 eligibility 为真时才显示

从这一组代码可以看出，`Passes` 页面并不是功能起点，而是被多路营销/引导入口指向的“最终详情页”。

## 关键代码路径与文件引用

- `src/commands.ts:129`
  - 将 `passes` 命令注册进命令表。
- `src/commands/passes/index.ts:7-21`
  - 决定 `/passes` 命令描述文案与隐藏条件；隐藏逻辑依赖缓存，不主动发请求。
- `src/commands/passes/passes.tsx:7-22`
  - 首次访问时写入 `hasVisitedPasses` 与 `passesLastSeenRemaining`，然后渲染 `Passes`。
- `src/components/Passes/Passes.tsx:25-183`
  - 本目录核心实现；负责状态、数据加载、票券渲染、复制、退出与 Terms 展示。
- `src/services/api/referral.ts:26-280`
  - guest passes 的资格请求、兑换请求、缓存、预取与格式化逻辑。
- `src/main.tsx:2347-2356`
  - REPL 启动时的 passes eligibility 预热入口。
- `src/utils/config.ts:11-14,301-316`
  - `ReferralEligibilityResponse` 的配置缓存类型引用，以及 guest passes 相关持久化字段。
- `src/utils/auth.ts:1564-1570,1615-1617,1662-1672`
  - 判断是否 Claude.ai 订阅用户、读取 OAuth account info、获取订阅类型。
- `src/utils/teleport/api.ts:181-198,276-281`
  - referral API 请求所需的 accessToken / orgUUID / OAuth headers。
- `src/constants/oauth.ts:60-104`
  - `BASE_API_URL` 等 OAuth 环境配置来源。
- `src/hooks/useExitOnCtrlCDWithKeybindings.ts:18-24`
  - `Passes` 使用的退出 hook 封装层。
- `src/hooks/useExitOnCtrlCD.ts:21-94`
  - Ctrl-C / Ctrl-D 双击退出机制的真正实现。
- `src/keybindings/useKeybinding.ts:33-97`
  - `confirm:no` 动作的注册与解析。
- `src/ink/termio/osc.ts:46-70,90-157,171-218`
  - 剪贴板路径选择、tmux buffer、OSC 52 与原生 clipboard fallback。
- `src/components/design-system/Pane.tsx:15-75`
  - `/passes` 页面使用的标准 slash-command 容器。
- `src/constants/figures.ts:3-6`
  - ticket ASCII 中的 `TEARDROP_ASTERISK` 来源。
- `src/components/LogoV2/GuestPassesUpsell.tsx:8-68`
  - 与 `/passes` 页面共享缓存、访问状态、展示次数控制。
- `src/components/LogoV2/feedConfigs.tsx:74-90`
  - 首页右侧 feed 中的 “3 guest passes” 条目。
- `src/services/tips/tipRegistry.ts:591-607`
  - spinner tip 层面的 guest passes 引导。

## 依赖与外部交互

### 内部依赖

- React / Ink 渲染：
  - `react`
  - `Box` / `Text` / `Link` / `useInput`
- 命令框架：
  - `onDone(...)`
  - `CommandResultDisplay`
- 配置与状态：
  - `getGlobalConfig`
  - `saveGlobalConfig`
  - `passesEligibilityCache`
  - `hasVisitedPasses`
- 业务服务：
  - `fetchReferralEligibility`
  - `fetchReferralRedemptions`
  - `getCachedOrFetchPassesEligibility`
  - `getCachedReferrerReward`
  - `getCachedRemainingPasses`
- 引导系统：
  - `GuestPassesUpsell`
  - `createGuestPassesFeed`
  - `guest-passes` spinner tip

### 外部网络交互

- OAuth backend：
  - `/api/oauth/organizations/{orgUUID}/referral/eligibility`
  - `/api/oauth/organizations/{orgUUID}/referral/redemptions`
- 依赖认证：
  - Claude.ai OAuth token
  - organization UUID
- 依赖环境：
  - `BASE_API_URL` 可因 prod/staging/local/custom OAuth 环境切换（`src/constants/oauth.ts:3-31,83-104`）

### 终端/系统交互

- 复制 referral link 会触发：
  - 原生 clipboard 工具
  - `tmux load-buffer`
  - OSC 52 escape sequence 输出到 stdout
- Terms 文案会在终端中渲染为可打开链接：
  - reward 存在时使用 `13456702-claude-code-guest-passes`
  - 否则使用 `12875061-claude-code-guest-passes`

### 测试、脚本、配置可见性

基于当前仓库快照检索结果：

- 未发现 `src` 下与 `Passes` 直接相关的 `*.test.*` / `*.spec.*` / `__tests__` 文件。
- 未发现 `Passes` 专用脚本。
- 仓库根目录当前可见文件只有 `README.md`，未看到 `package.json`、`bunfig.toml`、`tsconfig*.json` 等根级构建配置文件；因此无法从当前快照继续追到更高层测试/构建脚本。
- `src/services/oauth/types.js` / `types.ts` 在当前工作区不可见，因此远端类型形状只能基于消费方推断，不能当作已验证事实。

## 风险、边界与改进建议

### 1. 冷启动可见性依赖缓存，首次 eligible 会话可能看不到 `/passes`

`src/commands/passes/index.ts:17-19` 只看 `checkCachedPassesEligibility()` 的缓存结果。`src/services/api/referral.ts:245-252` 在无缓存时只会后台请求并返回 `null`。这意味着刚刚变成 eligible 的用户，本次会话可能仍然看不到 `/passes`，要等下一次会话或后续刷新后才出现。

改进建议：

- 在用户显式输入 `/passes` 时允许一次前台拉取。
- 或者把隐藏态改成“延迟可用/加载中”，而不是彻底隐藏命令。

### 2. redemptions 请求失败会被等同于“功能不可用”

`src/components/Passes/Passes.tsx:77-85` 在 redemptions 接口报错时直接 `setIsAvailable(false)`。这会把“有资格但网络失败”的情况和“无资格”合并成同一 UI 文案 `Guest passes are not currently available.`，误导性较强。

改进建议：

- 增加独立错误态或重试按钮。
- 至少区分 eligibility false 与 redemptions 拉取失败。

### 3. 组件显示最多 3 张票，但服务端 limit 是动态值

`maxRedemptions` 使用 `redemptionsData.limit || 3` 构建全部状态（`89-97`），但最终 UI 又只 `slice(0, 3)`（`159-160`）。如果未来 campaign 的 limit 大于 3，则：

- 标题里的 `availableCount` 可能大于 UI 实际展示的票数。
- 用户无法从界面看到第 4 张及之后的 pass。

改进建议：

- 要么改成完全按 `limit` 渲染。
- 要么在服务端/产品层明确保证 limit 永远等于 3。

### 4. `isHidden` 不考虑 `needsRefresh`，stale positive cache 会继续暴露入口

`checkCachedPassesEligibility()` 会返回 `needsRefresh`（`83-126`），但 `src/commands/passes/index.ts:17-19` 完全忽略它。结果是：

- 只要旧缓存里 `eligible === true`，命令仍会显示。
- 即使后台已撤销资格，用户在缓存刷新前依然会看到 `/passes`。

这可能是有意的“可用性优先”设计，但也意味着资格撤销的传播有最长 24 小时窗口。

### 5. Enter 复制逻辑绕过统一 keybinding 体系

`src/components/Passes/Passes.tsx:44-52` 直接使用 `useInput`，文件顶部还专门关闭了 lint 规则。这会带来几个边界：

- Enter 不能通过 keybinding 配置重映射。
- 如果上层 future modal/dialog 也想占用 Enter，冲突更难统一管理。
- 行为更难做自动化测试。

改进建议：

- 抽象成明确的 action，例如 `passes:copy-link`。
- 至少把“只有当存在 referralLink 时才消费 Enter”写成更显式的 guard。

### 6. 终端复制成功判定是“尽力而为”，不是强一致

`setClipboard()` 可能走 native、tmux buffer、OSC52 任一路径（`src/ink/termio/osc.ts:46-157`）。但 `Passes.tsx` 只要 Promise resolve，就记录 `tengu_guest_passes_link_copied` 并提示 `Referral link copied to clipboard!`。这并不保证系统剪贴板真的写入成功，尤其在：

- 远程 SSH
- tmux 未开启 `allow-passthrough`
- 终端禁用 OSC 52
- Linux 缺少 clipboard 工具

改进建议：

- 基于 `getClipboardPath()` 暴露“best-effort / native / tmux buffer”级别提示。
- 对 native path 成功和 best-effort path 成功做不同 toast。

### 7. 当前快照缺少类型源文件与测试，维护风险偏高

当前工作区没有 `src/services/oauth/types.js`，也没有 `Passes` 相关测试文件。结果是：

- 类型形状只能从消费方逆推出，存在误读风险。
- `/passes` 的关键行为，如缓存失效、冷启动、reward 文案分支、ticket 排序、tmux/OSC52 复制路径，都缺乏可见自动化保障。

改进建议：

- 补齐 `referral` 类型定义的可见源文件。
- 增加至少两层测试：
  - `referral.ts` 的缓存/资格逻辑单测
  - `Passes.tsx` 的 loading / unavailable / available 分支渲染测试

### 8. 页面文案与底层键位之间存在“默认配置假设”

UI 多处提示 `Esc to cancel`（`src/components/Passes/Passes.tsx:114,124,178`），而实际取消动作绑定的是 `confirm:no`（`41-43`）。在默认 keybinding 配置下它大概率就是 Esc，但从代码上看这是“约定”，不是强约束。

改进建议：

- 如果要支持自定义 keybindings，底部文案应读取真实绑定。
- 如果不允许自定义，就不应通过通用 `confirm:no` 动作来表达。
