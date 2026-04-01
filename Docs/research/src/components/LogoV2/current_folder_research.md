# LogoV2 目录研究文档

> 研究范围说明：本文仅基于代码、脚本、配置、测试以及必要实现上下文整理；未将 README、docs、Docs、markdown 文档作为研究来源。

## 场景与职责

`src/components/LogoV2` 是 Claude Code CLI 启动画面与主消息页头部的 UI 目录，承担两类不同场景：

1. **主会话页头**：`LogoV2.tsx` 作为消息列表最顶部的欢迎头，在 `src/components/Messages.tsx:47-76` 被包成 `LogoHeader` 并放在所有 `MessageRow` 之前。
2. **首次进入/授权类流程欢迎页**：`WelcomeV2.tsx` 被 `src/components/Onboarding.tsx:204-212` 和 `src/cli/handlers/util.tsx:20-49` 的 `setup-token` 流程复用，提供纯装饰性的欢迎画面。

这个目录的核心职责不是“画一个 logo”这么简单，而是把**启动期状态、订阅/权限状态、近期活动、变更提示、增长运营提示、渠道接入状态**压缩成一个终端首屏区域，并且严格控制重渲染成本。

从调用关系上看：

- `Messages.tsx` 对 `LogoV2` 做了专门的 `React.memo` 包装，并在注释里说明如果这个头部频繁变脏，会让后续所有消息行失去 blit 优化，在超长会话里导致极高 CPU 占用，见 `src/components/Messages.tsx:47-55`。
- `LogoV2` 和 `CondensedLogo` 又大量使用 `OffscreenFreeze`、`useState(() => snapshot)`、同步缓存读取，目的是在首屏进入 scrollback 后避免再次触发完整终端重绘，见 `src/components/LogoV2/LogoV2.tsx:81-115`、`src/components/LogoV2/CondensedLogo.tsx:35-71`、`src/components/LogoV2/ChannelsNotice.tsx:18-28`。

目录内部职责可分为四层：

- **壳层渲染**：`LogoV2.tsx`、`CondensedLogo.tsx`、`WelcomeV2.tsx`
- **视觉素材与动画**：`Clawd.tsx`、`AnimatedClawd.tsx`、`AnimatedAsterisk.tsx`
- **右侧 feed 体系**：`Feed.tsx`、`FeedColumn.tsx`、`feedConfigs.tsx`
- **状态/notice/upsell 组件**：`ChannelsNotice.tsx`、`VoiceModeNotice.tsx`、`Opus1mMergeNotice.tsx`、`EmergencyTip.tsx`、`GuestPassesUpsell.tsx`、`OverageCreditUpsell.tsx`

## 功能点目的

### 1. 主欢迎头的三态布局

`LogoV2.tsx` 有三个实际展示分支：

- **Condensed 模式**：没有 release notes、没有 project onboarding、且未设置 `CLAUDE_CODE_FORCE_FULL_LOGO` 时走 `CondensedLogo`，见 `src/components/LogoV2/LogoV2.tsx:117-123`、`179-247`。
- **Compact 模式**：非 condensed 且终端列数 `< 70` 时，渲染一个紧凑单栏欢迎框，见 `src/components/LogoV2/LogoV2.tsx:249-329`。
- **Horizontal 模式**：终端列数 `>= 70` 时，左侧欢迎信息 + 右侧 feed 列，见 `src/components/LogoV2/LogoV2.tsx:331-520` 和 `src/utils/logoV2Utils.ts:35-75`。

设计目的分别是：

- Condensed：在“没有新内容需要解释”时尽量节省垂直空间。
- Compact：小终端里保持信息完整但不挤爆宽度。
- Horizontal：大终端里展示近期活动、更新内容或增长提示，提升首屏信息密度。

### 2. 启动期信息聚合

主欢迎头聚合的内容并不单一，至少包括：

- 当前版本、cwd、直连服务器地址、计费类型、agent 名称：`src/utils/logoV2Utils.ts:242-266`
- 当前模型与 effort：`src/components/LogoV2/LogoV2.tsx:159-178`、`src/components/LogoV2/CondensedLogo.tsx:26-34`
- 最近会话活动：`src/utils/logoV2Utils.ts:182-226`
- 最近 release notes：`src/utils/logoV2Utils.ts:312-350`
- project onboarding 提示：`src/projectOnboardingState.ts:19-83`
- guest passes / extra usage credit 运营提示：`src/components/LogoV2/GuestPassesUpsell.tsx:22-69`、`src/components/LogoV2/OverageCreditUpsell.tsx:27-165`
- voice / Opus 1M / channels / sandbox / emergency tip 等 notice：`src/components/LogoV2/*.tsx`

它的目的不是单纯欢迎，而是成为**一次会话开始时的状态总览面板**。

### 3. 首屏“只读快照”策略

目录内多个组件故意把状态冻结在挂载时刻：

- `LogoV2` 用 `useState(() => ...)` 固定 announcement，见 `src/components/LogoV2/LogoV2.tsx:81-87`
- `VoiceModeNotice`、`ChannelsNotice`、`useShowGuestPassesUpsell`、`useShowOverageCreditUpsell` 都把显示资格在 mount 时求值一次，见 `src/components/LogoV2/VoiceModeNotice.tsx:23-66`、`src/components/LogoV2/ChannelsNotice.tsx:18-28`、`src/components/LogoV2/GuestPassesUpsell.tsx:36-42`、`src/components/LogoV2/OverageCreditUpsell.tsx:48-55`
- `EmergencyTip` 通过 `useMemo` 固定 tip 和上次展示值，见 `src/components/LogoV2/EmergencyTip.tsx:7-26`

目的很明确：**一旦欢迎头进入 scrollback，不再因后续缓存刷新、登录、设置变化而重排整个终端 UI**。

### 4. 运营与能力提示入口

目录不仅负责“信息展示”，还承担多个产品化提示入口：

- `/passes` 之前的 guest passes upsell
- `/extra-usage` 之前的 overage credit upsell
- `VOICE_MODE` 开启后的语音可用提示
- Opus 默认切到 1M context 的合并提示
- `--channels` / `--dangerously-load-development-channels` 的状态说明
- GrowthBook 动态 emergency tip

这些功能都被放在欢迎头附近，原因是它们都属于“会话开始时最合适显示、且无需抢占主消息区域”的信息。

## 具体技术实现（关键流程/数据结构/协议/命令）

### 1. 启动预热与同步渲染链路

`LogoV2` 在 render 中主要走同步读取，因此它依赖启动阶段先做预热：

1. `src/setup.ts:383-393`
   - 非 bare 模式下先 `await checkForReleaseNotes(...)`
   - 若存在 release notes，再 `await getRecentActivity()`
2. `src/utils/releaseNotes.ts:287-327`
   - 异步版本负责预热内存 changelog，并在版本变化时后台拉新
3. `src/utils/releaseNotes.ts:329-359`
   - `checkForReleaseNotesSync()` 只读内存缓存，供 `LogoV2` render 安全调用
4. `src/utils/logoV2Utils.ts:189-226`
   - `getRecentActivity()` 预读最近 10 条 session log，再过滤为最多 3 条缓存到内存
5. `src/components/LogoV2/LogoV2.tsx:49`、`75-90`
   - render 阶段通过 `getRecentActivitySync()` 和 `checkForReleaseNotesSync()` 读取结果

这条链路的关键设计是：**欢迎头首屏渲染时不做阻塞网络/磁盘 I/O，只消费预热好的内存数据**。

### 2. LogoV2 的主渲染流程

主流程可以概括为：

```text
setup.ts 预热 release notes / recent activity
  -> LogoV2 render
    -> 读取 terminal columns / app state / global config / settings
    -> 计算 hasReleaseNotes / showOnboarding / showSandboxStatus
    -> 判断是否 guest passes / overage credit upsell
    -> 生成 model / cwd / billing / agent 展示文本
    -> 选择 condensed / compact / horizontal 分支
    -> 追加 notices: voice / opus / channels / emergency / sandbox / announcement / tmux / debug
```

更细的实现点：

- `getLayoutMode(columns)` 用 70 列做紧凑阈值，见 `src/utils/logoV2Utils.ts:35-38`
- `calculateOptimalLeftWidth()` 以 welcome/cwd/model 三行宽度决定左栏宽度上限 50，见 `src/utils/logoV2Utils.ts:80-92`
- `calculateLayoutDimensions()` 在 horizontal 模式下给右栏至少保留 30 列，见 `src/utils/logoV2Utils.ts:43-75`
- `truncatePath()` 是宽度感知的路径截断，使用 `stringWidth()` 兼容 CJK/emoji，见 `src/utils/logoV2Utils.ts:104-180`

### 3. Feed 数据结构与右栏拼装

Feed 系统的数据结构在 `src/components/LogoV2/Feed.tsx:6-19`：

```ts
type FeedLine = { text: string; timestamp?: string }
type FeedConfig = {
  title: string
  lines: FeedLine[]
  footer?: string
  emptyMessage?: string
  customContent?: { content: React.ReactNode; width: number }
}
```

关键实现：

- `calculateFeedWidth()` 会综合标题、正文、时间戳列、footer、自定义内容宽度计算 feed 的自然宽度，见 `src/components/LogoV2/Feed.tsx:24-50`
- `FeedColumn` 先求所有 feeds 的最大自然宽度，再按 `maxWidth` 截断，并在 feed 之间插入 divider，见 `src/components/LogoV2/FeedColumn.tsx:11-58`
- `LogoV2` 在 horizontal 模式下只会渲染一个 `FeedColumn`，feed 组合取决于当前状态，见 `src/components/LogoV2/LogoV2.tsx:421`

具体 feed 构造来源：

- `createRecentActivityFeed()`：把日志 summary/firstPrompt + relative time 转成列表，见 `src/components/LogoV2/feedConfigs.tsx:11-26`
- `createWhatsNewFeed()`：把 release notes 转成 “What’s new”，见 `src/components/LogoV2/feedConfigs.tsx:27-49`
- `createProjectOnboardingFeed()`：把 onboarding step 列出来，并在 cwd 是 home 目录时追加警告，见 `src/components/LogoV2/feedConfigs.tsx:50-73`
- `createGuestPassesFeed()`：用 customContent 渲染 3 个 guest pass 图案和副标题，见 `src/components/LogoV2/feedConfigs.tsx:74-91`
- `createOverageCreditFeed()`：在 `OverageCreditUpsell.tsx:153-165` 里单独定义，和 guest passes feed 结构保持一致

### 4. Condensed 模式实现

`src/components/LogoV2/CondensedLogo.tsx:19-154` 是简版欢迎头：

- 左侧是 `Clawd` 或 `AnimatedClawd`，是否可点击动画取决于 `isFullscreenEnvEnabled()`，见 `src/components/LogoV2/CondensedLogo.tsx:83-88`
- 右侧展示 `Claude Code vX`、模型/计费信息、cwd、以及可能存在的 guest passes 或 overage credit 提示
- `formatModelAndBilling()` 会根据可用宽度决定模型和 billing 是否拆成两行，见 `src/utils/logoV2Utils.ts:272-305`

它的定位是：**没有 release notes / onboarding 时，把完整首屏压成一行猫头 + 几行文本**。

### 5. Clawd 与动画素材实现

#### 5.1 `Clawd.tsx`

- 支持 `default`、`arms-up`、`look-left`、`look-right` 四种 pose，见 `src/components/LogoV2/Clawd.tsx:5-7`
- 常规终端用 `POSES` 拆分三行 ASCII/块字符片段，便于只替换眼睛和手势，见 `src/components/LogoV2/Clawd.tsx:13-63`
- Apple Terminal 因字符垂直间距问题走单独渲染路径，用背景色填充主体，见 `src/components/LogoV2/Clawd.tsx:65-72`、`183-239`

#### 5.2 `AnimatedClawd.tsx`

- 点击动画只有两套：`JUMP_WAVE` 和 `LOOK_AROUND`，见 `src/components/LogoV2/AnimatedClawd.tsx:27-46`
- 通过固定容器高度 `CLAWD_HEIGHT = 3` + `marginTop` 偏移模拟“下蹲/起跳”，避免布局抖动，见 `src/components/LogoV2/AnimatedClawd.tsx:22-25`、`47-90`
- `prefersReducedMotion` 在 mount 时读一次，动画中使用 `setTimeout` 推进帧，见 `src/components/LogoV2/AnimatedClawd.tsx:97-122`

#### 5.3 `AnimatedAsterisk.tsx`

- notice 前的星标/箭头做 2 轮 hue sweep，最终收敛到固定灰色，见 `src/components/LogoV2/AnimatedAsterisk.tsx:7-49`
- 依赖 `useAnimationFrame`，并通过 ref 让组件进入 scrollback 后自动暂停，避免闪烁

### 6. Notice 与 Upsell 逻辑

#### 6.1 Guest passes

- eligibility 仅取缓存，不阻塞网络，见 `src/components/LogoV2/GuestPassesUpsell.tsx:22-35`
- 当 `remaining_passes` 增长时，重置 `passesUpsellSeenCount` 和 `hasVisitedPasses`，见 `src/components/LogoV2/GuestPassesUpsell.tsx:8-21`
- impression 上限为 3 次；访问 `/passes` 后停止展示，见 `src/components/LogoV2/GuestPassesUpsell.tsx:31-34`
- 展示时写全局配置并打点 `tengu_guest_passes_upsell_shown`，见 `src/components/LogoV2/GuestPassesUpsell.tsx:43-55`
- `/passes` 命令首次访问会设置 `hasVisitedPasses`，见 `src/commands/passes/passes.tsx:7-22`

#### 6.2 Overage credit

- eligibility 完全以后端 `/overage_credit_grant` 响应为准，CLI 不自行复制权限/角色判断，见 `src/components/LogoV2/OverageCreditUpsell.tsx:12-31`
- 欢迎头促销面遵守 `hasVisitedExtraUsage` 和最多 3 次 impression，见 `src/components/LogoV2/OverageCreditUpsell.tsx:32-38`
- 若缓存为空，`maybeRefreshOverageCreditCache()` 会后台拉一次数据，见 `src/components/LogoV2/OverageCreditUpsell.tsx:40-55`
- `/usage` 页面不走促销上限，而是只要后端认为可领就常驻显示，见 `src/components/Settings/Usage.tsx:257-260`
- `/extra-usage` 命令会设置 `hasVisitedExtraUsage`，并且清掉当前 org 的 cache 以便下一次读到新 granted 状态，见 `src/commands/extra-usage/extra-usage-core.ts:18-25`

#### 6.3 Voice / Opus 1M / Emergency

- `VoiceModeNotice` 受 `feature('VOICE_MODE')` 控制，且要求 voice mode 可用、用户本地未开启语音、展示次数少于 3、且 Opus notice 不在展示窗口内，见 `src/components/LogoV2/VoiceModeNotice.tsx:12-66`
- `Opus1mMergeNotice` 要求 `isOpus1mMergeEnabled()` 且展示次数少于 6，见 `src/components/LogoV2/Opus1mMergeNotice.tsx:9-54`
- `EmergencyTip` 从 GrowthBook 动态配置 `tengu-top-of-feed-tip` 读取文案，并把最后展示的字符串写入 `lastShownEmergencyTip`，见 `src/components/LogoV2/EmergencyTip.tsx:4-57`

### 7. Channels 协议、命令与安全门控

#### 7.1 命令入口

- CLI 提供隐藏参数 `--channels <servers...>` 与 `--dangerously-load-development-channels <servers...>`，见 `src/main.tsx:3844-3846`
- `main.tsx` 在启动阶段把参数解析为 `ChannelEntry`，支持两种格式：
  - `plugin:<name>@<marketplace>`
  - `server:<name>`
  见 `src/main.tsx:1635-1700`
- 结果被写入 bootstrap state 的 `allowedChannels` / `hasDevChannels`，见 `src/bootstrap/state.ts:33-39`、`208-217`、`1676-1689`

#### 7.2 dev channels 确认流程

- `interactiveHelpers.tsx:237-287` 会在交互式启动时弹确认框
- 用户接受后，只给 dev entries 打 `dev: true`
- 这样 allowlist bypass 是**按 entry 生效**，不会泄漏给普通 `--channels` 条目

#### 7.3 实际门控顺序

`src/services/mcp/channelNotification.ts:175-316` 定义了完整门控顺序：

1. 服务器是否声明 `experimental['claude/channel']`
2. `isChannelsEnabled()` 总开关是否开启
3. 是否具有 claude.ai OAuth
4. team/enterprise 是否被 org policy 显式开启
5. 当前 session 是否在 `--channels` 列表中声明
6. plugin 类型是否通过 marketplace 校验
7. plugin/server 是否通过 allowlist，或该 entry 是否为 dev

`ChannelsNotice.tsx` 并不是门控实现本身，而是把这套状态翻译为用户能看懂的提示文案。它还会：

- 从四个 scope 汇总 MCP server 配置：`enterprise/user/project/local`，见 `src/components/LogoV2/ChannelsNotice.tsx:206-216`
- 从 `installed_plugins.json` 判断 plugin 是否已安装，见 `src/components/LogoV2/ChannelsNotice.tsx:218-220`
- 对同一条 entry 给出多条 warning，例如“未安装”同时“未在 allowlist 中”，见 `src/components/LogoV2/ChannelsNotice.tsx:232-264`

### 8. 外部 API 与协议

#### 8.1 Referral / passes

`src/services/api/referral.ts`：

- `GET {BASE_API_URL}/api/oauth/organizations/{orgUUID}/referral/eligibility`
- `GET {BASE_API_URL}/api/oauth/organizations/{orgUUID}/referral/redemptions`
- 通过 OAuth header + `x-organization-uuid` 调用，见 `src/services/api/referral.ts:26-65`
- eligibility cache TTL 为 24h，见 `src/services/api/referral.ts:20-24`
- 启动预取通过 `prefetchPassesEligibility()` 触发，见 `src/services/api/referral.ts:271-280`、`src/main.tsx:2355-2356`

#### 8.2 Overage credit

`src/services/api/overageCreditGrant.ts`：

- `GET {BASE_API_URL}/api/oauth/organizations/{orgUUID}/overage_credit_grant`
- cache TTL 为 1h，见 `src/services/api/overageCreditGrant.ts:22-55`
- 刷新逻辑避免在数据未变时频繁重写 config，但会更新时间戳，见 `src/services/api/overageCreditGrant.ts:77-121`

## 关键代码路径与文件引用

### 1. 目录内核心文件

| 文件 | 关键职责 |
| --- | --- |
| `src/components/LogoV2/LogoV2.tsx:47-521` | 主欢迎头，分支选择、notice 拼装、feed 组合 |
| `src/components/LogoV2/CondensedLogo.tsx:19-154` | 简版欢迎头 |
| `src/components/LogoV2/WelcomeV2.tsx:5-203` | onboarding/setup-token 欢迎页 |
| `src/components/LogoV2/Clawd.tsx:5-239` | Clawd ASCII 素材与 Apple Terminal 分支 |
| `src/components/LogoV2/AnimatedClawd.tsx:12-123` | 可点击 Clawd 动画 |
| `src/components/LogoV2/AnimatedAsterisk.tsx:7-49` | notice 前动画标识 |
| `src/components/LogoV2/Feed.tsx:6-108` | feed 基础结构与渲染 |
| `src/components/LogoV2/FeedColumn.tsx:11-58` | 多 feed 容器 |
| `src/components/LogoV2/feedConfigs.tsx:11-91` | recent activity / what's new / onboarding / passes feed 构造 |
| `src/components/LogoV2/GuestPassesUpsell.tsx:8-69` | guest passes 展示资格、计数与行内文案 |
| `src/components/LogoV2/OverageCreditUpsell.tsx:12-165` | extra usage credit 展示资格、刷新和 feed 构造 |
| `src/components/LogoV2/VoiceModeNotice.tsx:11-67` | voice mode notice |
| `src/components/LogoV2/Opus1mMergeNotice.tsx:9-54` | Opus 1M notice |
| `src/components/LogoV2/ChannelsNotice.tsx:18-265` | channels 说明与 warning 生成 |
| `src/components/LogoV2/EmergencyTip.tsx:6-57` | 动态 tip 提示 |

### 2. 直接调用方

| 文件 | 调用方式 |
| --- | --- |
| `src/components/Messages.tsx:47-76` | 主消息页头部的 `LogoHeader`，并显式说明其性能敏感性 |
| `src/components/Onboarding.tsx:18`、`204-212` | onboarding 首屏调用 `WelcomeV2` |
| `src/cli/handlers/util.tsx:10`、`20-49` | `setup-token` 流程调用 `WelcomeV2` |

### 3. 关键上下文依赖

| 文件 | 与 LogoV2 的关系 |
| --- | --- |
| `src/utils/logoV2Utils.ts:17-350` | layout、路径截断、recent activity、display data、release notes 汇总 |
| `src/utils/releaseNotes.ts:287-359` | async/sync release notes 预热与读取 |
| `src/setup.ts:383-393` | 为 LogoV2 首屏预热 release notes 和 recent activity |
| `src/projectOnboardingState.ts:19-83` | onboarding steps 与展示条件 |
| `src/services/api/referral.ts:20-280` | guest passes 缓存和接口 |
| `src/services/api/overageCreditGrant.ts:22-135` | overage credit cache 与接口 |
| `src/main.tsx:1635-1700`、`3844-3846` | channels CLI 参数解析与注册 |
| `src/interactiveHelpers.tsx:237-287` | dev channels 确认对话框与 `dev:true` 注入 |
| `src/services/mcp/channelNotification.ts:127-316` | channels 真正门控 |
| `src/services/mcp/channelAllowlist.ts:1-76` | channels ledger allowlist 与总开关 |
| `src/utils/config.ts:301-345`、`455-456`、`797-858`、`1039-1055` | LogoV2 相关持久化字段、写锁和内存快取 |
| `src/commands/passes/passes.tsx:7-22` | `/passes` 会关闭 guest passes upsell |
| `src/commands/extra-usage/extra-usage-core.ts:18-25` | `/extra-usage` 会关闭 overage credit upsell |
| `src/components/Settings/Usage.tsx:257-260` | `/usage` 页面复用 `OverageCreditUpsell` |

### 4. 当前可见测试与配置快照

本次代码研究里额外检查了测试和构建配置的可见性：

- 当前工作区快照下未找到可见的 `*.test.ts`、`*.test.tsx`、`*.spec.ts`、`*.spec.tsx`、`test/`、`tests/` 测试文件。
- 当前工作区快照下未找到顶层或近顶层的 `package.json`、`tsconfig*.json`、`bunfig.toml`、`vitest.config.*`、`jest.config.*`、`biome.json*`。

这意味着针对 `LogoV2` 的研究可以读到较完整的源码实现链，但**无法从当前仓库快照中补足显式测试覆盖或构建脚本上下文**。

## 依赖与外部交互

### 1. 内部状态依赖

- **GlobalConfig**：保存 passes/overage/voice/opus/emergency 等展示计数与缓存，见 `src/utils/config.ts:301-345`、`455-456`
- **ProjectConfig**：保存 project onboarding 是否完成与已展示次数，见 `src/projectOnboardingState.ts:63-83`
- **Bootstrap State**：保存 `allowedChannels`、`hasDevChannels`、直连服务器 URL 等 session 级状态，见 `src/bootstrap/state.ts:208-217`
- **AppState**：欢迎头读取当前 agent 和 effort 值，见 `src/components/LogoV2/LogoV2.tsx:72-73`、`src/components/LogoV2/CondensedLogo.tsx:24-25`

### 2. 系统/环境依赖

- 终端宽度：`useTerminalSize()` 决定 compact/horizontal 布局
- 终端类型：Apple Terminal 触发特殊 ASCII 渲染分支，见 `Clawd.tsx`、`WelcomeV2.tsx`
- 环境变量：
  - `CLAUDE_CODE_FORCE_FULL_LOGO`
  - `CLAUDE_CODE_TMUX_SESSION`
  - `CLAUDE_CODE_TMUX_PREFIX`
  - `DEMO_VERSION`
  - `USER_TYPE`
  - `IS_DEMO`

### 3. 外部服务交互

- **OAuth / Claude AI 账号信息**：决定 subscriptionType、billingType、orgUUID、channels auth 状态
- **GrowthBook**：
  - `tengu_harbor` 控制 channels 总开关
  - `tengu_harbor_ledger` 提供 plugin allowlist
  - `tengu-top-of-feed-tip` 提供 emergency tip
- **Session storage / JSONL 日志**：`loadMessageLogs(10)` 为 recent activity 提供数据
- **Referral API**：guest passes eligibility / redemptions
- **Overage Credit API**：extra usage credit eligibility
- **MCP 配置与插件安装表**：channels notice 需要读取各 scope MCP server 和 installed plugins

### 4. 与命令层的耦合

这个目录和命令层不是弱耦合，而是有明确的交互闭环：

- `/passes`、`/extra-usage` 会反向影响欢迎头是否再展示 upsell
- `--channels` / `--dangerously-load-development-channels` 直接决定 `ChannelsNotice`
- `/login` 会影响 channels auth 分支
- `/sandbox` 会影响 sandbox warning 是否显示
- onboarding 流程与 `shouldShowProjectOnboarding()` 一起决定 welcome 右栏是否被 onboarding feed 占用

## 风险、边界与改进建议

### 1. 首屏快照设计的代价

当前实现大量使用 mount-time snapshot，优点是性能稳定，代价是**会话中途状态变化不一定反映到欢迎头**。典型例子：

- `OverageCreditUpsell` 在无缓存时会后台触发刷新，但 `useShowOverageCreditUpsell()` 只在 mount 求值一次，当前会话首屏未命中时通常要下次启动才会显示。
- `ChannelsNotice`、`VoiceModeNotice`、`EmergencyTip` 都不会因为后续登录、GrowthBook 刷新、设置变化而重算。

建议：

- 保留首屏冻结原则，但把“下一次会话可见”写成更显式的代码注释或测试约束。
- 对确实需要同会话刷新生效的 notice，考虑放到 `StatusNotices` 一类非首屏冻结区域，而不是继续塞进 `LogoV2`。

### 2. `LogoV2.tsx` 过于集中

`src/components/LogoV2/LogoV2.tsx` 已经承担：

- 模式选择
- display data 拼装
- onboarding / release notes / upsell / announcement / tmux / debug / sandbox 逻辑
- compact / horizontal 两套布局

文件长度和条件分支都偏大，后续继续加新 notice 很容易让回归范围失控。

建议：

- 拆出“左栏显示数据组装器”和“右栏 feed 选择器”两个纯函数模块。
- 为 compact/horizontal 分支各抽一个无状态子组件，只把 snapshot 数据作为 props 传入。

### 3. 展示计数跨 org 污染

`passesEligibilityCache` 和 `overageCreditGrantCache` 是按 org keyed 的，但：

- `passesUpsellSeenCount`
- `hasVisitedPasses`
- `passesLastSeenRemaining`
- `overageCreditUpsellSeenCount`
- `hasVisitedExtraUsage`

这些 suppression 字段都是全局字段，不按 org 区分，见 `src/utils/config.ts:313-335`。

对多 org 用户来说，可能出现：

- 在 org A 看过 3 次后，org B 也不再展示
- 在 org A 访问 `/extra-usage` 后，org B 的欢迎头也被抑制

建议按 orgUUID 做 impression/dismiss key。

### 4. channels warning 逻辑复杂且重复读取较重

`ChannelsNotice.findUnmatched()` 会：

- 遍历四个 scope 的 MCP 配置
- 读 installed plugins
- 对同一条 entry 输出多条 warning

这在欢迎头挂载时只做一次，性能上还能接受，但复杂度较高，且文案很容易与真正 gate 结果漂移。

建议：

- 把 UI warning 解释尽量复用 `gateChannelServer()` 的 reason 枚举或共享文案常量。
- 给 `findUnmatched()` 增加面向纯函数的单测，至少覆盖 server/plugin、dev/non-dev、org allowlist 等分支。

### 5. 缺少可见测试覆盖

当前工作区快照没有看到 `LogoV2` 目录或其上下文的显式测试文件。对于一个强依赖缓存、feature gate、terminal 宽度、平台差异、org policy 的组件群，这属于明显风险。

建议优先补三类测试：

- 纯函数测试：`truncatePath()`、`calculateLayoutDimensions()`、feed config 构造器
- 状态门控测试：guest passes / overage / voice / opus / channels 的 should-show 逻辑
- 渲染快照测试：condensed / compact / horizontal 三种模式，至少验证关键文本分支

### 6. Apple Terminal 分支天然更脆弱

`Clawd` 和 `WelcomeV2` 都有 Apple Terminal 特化路径，这类实现对字体、背景色、终端渲染细节高度敏感。

建议：

- 把 Apple Terminal 分支的关键字符画宽高约束记录成测试或截图基线。
- 新增视觉改动时先确认普通终端和 Apple Terminal 两套输出都不破版。

### 7. 启动预热依赖顺序是隐含契约

`LogoV2` 的同步 render 安全性依赖 `setup.ts` 预先 `await checkForReleaseNotes()` 与 `await getRecentActivity()`。如果未来有人重排 setup 时序，欢迎头很容易退化成空 feed 或行为不一致。

建议：

- 在 `LogoV2` 或 `logoV2Utils` 附近补一条更强的注释，明确“此处同步读缓存，必须由 setup.ts 先预热”。
- 为 setup 首屏预热路径补启动集成测试或 smoke test。

### 8. 目录职责边界建议

当前目录已经混合了：

- 视觉素材
- 首页布局
- 增长促销
- 能力公告
- channels 安全说明

这在短期上方便集中展示，但长期会持续放大“欢迎头是任何新提示的默认投放位”的趋势。

建议的边界划分是：

- `LogoV2` 保留欢迎壳、feed 容器、Clawd/Welcome 素材
- 各类促销/能力提示抽成更清晰的 `startup-notices` 或 `startup-promotions` 子域
- `ChannelsNotice` 这类安全/权限说明优先与 MCP/session 启动状态模块靠近，避免 UI 目录继续承载越来越多策略逻辑
