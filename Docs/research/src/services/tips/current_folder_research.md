# 研究文档：src/services/tips

> 研究范围：代码、脚本、配置、测试及必要实现上下文  
> 执行器：kimi (k2p5)  
> 生成时间：2026-04-01

---

## 1. 场景与职责

`src/services/tips` 是 Claude Code CLI 的**旋转提示（spinner tips）系统**的核心服务层，负责在 REPL 主循环的加载动画（spinner）下方向用户展示教育性、引导性提示。其设计目标是在不干扰用户主任务的前提下，通过碎片化曝光帮助用户发现产品功能、提升使用效率。

该目录包含三个协同工作的模块：

| 文件 | 职责 |
|------|------|
| `tipHistory.ts` | 持久化记录每条 tip 的最后一次展示时机（以 `numStartups` 为时间轴），并提供"距离上次展示已过去多少 session"的查询能力。 |
| `tipRegistry.ts` | 维护完整的 tip 注册表（内置 + 自定义），定义每条 tip 的内容、冷却周期（`cooldownSessions`）和相关性判定逻辑（`isRelevant`）。 |
| `tipScheduler.ts` | 调度层：在合适的时机从注册表中筛选出当前可用的 tip，按"最久未展示"策略选出一条，并负责记录展示事件与上报分析。 |

---

## 2. 功能点目的

### 2.1 历史追踪（tipHistory）
- **目的**：避免同一 tip 在短时间内反复出现，造成用户疲劳。
- **机制**：以 `numStartups`（全局配置中的启动计数器）作为离散时间轴，记录 `{ [tipId]: 上次展示时的 numStartups }`。
- **查询**：`getSessionsSinceLastShown(tipId)` 返回 `当前 numStartups - 上次展示时的 numStartups`，若从未展示则返回 `Infinity`。

### 2.2 注册与筛选（tipRegistry）
- **目的**：集中管理所有提示文案，并根据用户状态、环境、平台、使用习惯等动态决定哪些提示当前值得展示。
- **内置提示**：覆盖新用户引导（`new-user-warmup`）、Plan Mode（`plan-mode-for-complex-tasks`）、终端集成（`terminal-setup`、`shift-enter`）、IDE 集成（`vscode-command-install`、`ide-upsell-external-terminal`）、插件推荐（`frontend-design-plugin`、`vercel-plugin`）、功能开关（`effort-high-nudge`、`subagent-fanout-nudge`、`loop-command-nudge`）、商业化 upsell（`guest-passes`、`overage-credit`、`desktop-shortcut`）等 30+ 条。
- **自定义提示**：用户可通过 `spinnerTipsOverride` 设置完全覆盖或追加自定义提示字符串。
- **内部提示**：当 `USER_TYPE === 'ant'` 时，额外展示两条 ant-only 提示（`important-claudemd`、`skillify`）。

### 2.3 调度与展示（tipScheduler）
- **目的**：在 REPL 每次用户提交后、Claude 开始工作时，异步选择一条最合适的 tip 显示在 spinner 区域。
- **策略**：
  1. 先检查用户是否关闭了 tips（`spinnerTipsEnabled === false`）。
  2. 调用 `getRelevantTips(context)` 获取当前相关且已过冷却期的提示列表。
  3. 若有多条可用，选择"距离上次展示最久"（`sessions since last shown` 最大）的那一条。
  4. 展示后调用 `recordShownTip(tip)` 写入历史并上报 `tengu_tip_shown` 分析事件。

---

## 3. 具体技术实现

### 3.1 关键流程

#### 流程 A：REPL 中的 tip 选取与渲染

```
用户提交消息
  └── REPL.tsx:pickNewSpinnerTip() 触发
        ├── 提取本轮新消息中的 bash tool 名称 → bashTools.current (Set)
        ├── 调用 getTipToShowOnSpinner({ theme, readFileState, bashTools })
        │     ├── tipScheduler.ts:36 检查 spinnerTipsEnabled !== false
        │     ├── tipRegistry.ts:668 getRelevantTips(context)
        │     │     ├── 并行执行所有 tip.isRelevant(context)
        │     │     └── 过滤掉 getSessionsSinceLastShown(id) < cooldownSessions 的 tip
        │     └── tipScheduler.ts:10 selectTipWithLongestTimeSinceShown(availableTips)
        │           └── 按 sessions 降序，取第一条
        ├── 若返回 tip，执行 tip.content({ theme }) 获取渲染字符串
        ├── setAppState({ spinnerTip: content })
        └── recordShownTip(tip) → 写历史 + logEvent('tengu_tip_shown')
```

#### 流程 B：启动预加载

在 `src/main.tsx:407` 中，启动阶段会发起一次无参数的 `void getRelevantTips()` 调用。该调用仅用于**预热缓存**（如 `isOfficialMarketplaceInstalled()` 的缓存、`detectRunningIDEsCached()` 等），实际返回值被忽略，因为 REPL 挂载后会重新发起带 `context` 的调用。

### 3.2 数据结构

#### GlobalConfig 中的历史存储
```ts
// src/utils/config.ts:265-267
tipsHistory: {
  [tipId: string]: number // 上次展示时的 numStartups
}
```

#### Tip 对象结构（从代码推断）
```ts
// 注意：src/services/tips/types.ts 或 types.js 在仓库中不存在，
// 但 tipRegistry.ts 与 tipScheduler.ts 均从 './types.js' 导入类型。
// 以下结构通过实际使用推断得出。

type Tip = {
  id: string
  content: (ctx?: TipContext) => Promise<string>
  cooldownSessions: number
  isRelevant: (context?: TipContext) => Promise<boolean>
}

type TipContext = {
  theme?: Theme           // 用于根据主题取色（如 color('suggestion', ctx.theme)）
  readFileState?: FileStateCache  // 用于基于已读文件路径的插件推荐
  bashTools?: Set<string> // 用于基于已使用 CLI 命令的插件推荐
}
```

#### 自定义提示覆盖配置
```ts
// src/utils/settings/types.ts:677-685
spinnerTipsOverride?: {
  excludeDefault?: boolean
  tips: string[]
}
```

### 3.3 协议与命令

- **持久化协议**：`tipHistory.ts` 通过 `getGlobalConfig()` / `saveGlobalConfig(updater)` 读写 `~/.claude.json`（或等效全局配置文件）。更新采用函数式 updater 模式，保证并发安全。
- **分析协议**：`recordShownTip` 调用 `logEvent('tengu_tip_shown', { tipIdLength, cooldownSessions })`，事件进入 `src/services/analytics/index.ts` 的同步事件总线，最终由 attached sink 消费。
- **设置命令**：用户可通过 `/config`（`src/components/Settings/Config.tsx:285-301`）开关 `spinnerTipsEnabled`，变更会写入 `localSettings`（项目级 `.claude/settings.local.json`）并立即生效。

---

## 4. 关键代码路径与文件引用

### 4.1 本目录核心文件

| 文件 | 关键行号 | 说明 |
|------|----------|------|
| `tipHistory.ts` | 3-9 | `recordTipShown(tipId)`：以当前 `numStartups` 写入历史，若值未变则跳过保存。 |
| `tipHistory.ts` | 12-17 | `getSessionsSinceLastShown(tipId)`：计算冷却期。 |
| `tipRegistry.ts` | 59-67 | `isOfficialMarketplaceInstalled()`：带单进程缓存的市场安装状态检查。 |
| `tipRegistry.ts` | 69-93 | `isMarketplacePluginRelevant()`：基于 `bashTools` 和 `readFileState` 的信号匹配。 |
| `tipRegistry.ts` | 95-634 | `externalTips`：30+ 条内置提示的定义数组。 |
| `tipRegistry.ts` | 635-653 | `internalOnlyTips`：ant-only 提示。 |
| `tipRegistry.ts` | 655-666 | `getCustomTips()`：将 `spinnerTipsOverride.tips` 映射为 `Tip` 对象。 |
| `tipRegistry.ts` | 668-686 | `getRelevantTips(context)`：核心筛选入口。 |
| `tipScheduler.ts` | 10-30 | `selectTipWithLongestTimeSinceShown()`：最久未展示优先策略。 |
| `tipScheduler.ts` | 32-46 | `getTipToShowOnSpinner()`：调度入口，含 `spinnerTipsEnabled` 门控。 |
| `tipScheduler.ts` | 48-58 | `recordShownTip()`：历史记录 + 分析上报。 |

### 4.2 上游调用方

| 文件 | 关键行号 | 说明 |
|------|----------|------|
| `src/main.tsx` | 149, 407 | 导入 `getRelevantTips`；启动时无参数预加载以预热缓存。 |
| `src/screens/REPL.tsx` | 237, 1531-1562 | 导入 `getTipToShowOnSpinner` 与 `recordShownTip`；每轮用户输入后异步选 tip 并写入 `spinnerTip` 状态。 |

### 4.3 下游渲染与覆盖

| 文件 | 关键行号 | 说明 |
|------|----------|------|
| `src/components/Spinner.tsx` | 256-259 | 最终渲染门控。`spinnerTipsEnabled !== false` 时，除 `spinnerTip` 外，还会根据 elapsed time 覆盖显示 `/clear` 提示（>30min）或 `/btw` 提示（>30s）。 |
| `src/components/Settings/Config.tsx` | 285-301 | `/config` 设置面板中 `Show tips` 开关的读写逻辑。 |

### 4.4 关键依赖文件

| 文件 | 被使用的符号 | 用途 |
|------|--------------|------|
| `src/utils/config.ts` | `getGlobalConfig`, `saveGlobalConfig` | 读写 `tipsHistory` 与 `numStartups`。 |
| `src/utils/settings/settings.ts` | `getInitialSettings`, `getSettings_DEPRECATED` | 读取 `spinnerTipsOverride`、`spinnerTipsEnabled` 等设置。 |
| `src/utils/settings/types.ts` | `spinnerTipsEnabled`, `spinnerTipsOverride` 的 Zod schema | 类型与校验定义。 |
| `src/services/analytics/index.ts` | `logEvent` | 展示事件上报。 |
| `src/utils/fileStateCache.ts` | `cacheKeys` | 从 `readFileState` 中提取已读文件路径列表。 |

---

## 5. 依赖与外部交互

### 5.1 配置系统
- **全局配置**（`~/.claude.json`）：`numStartups` 作为时间轴，`tipsHistory` 作为持久化存储。
- **本地设置**（`.claude/settings.local.json`）：`spinnerTipsEnabled` 控制总开关，`spinnerTipsOverride` 支持自定义提示。

### 5.2 分析系统
- 每次 tip 被实际展示时，通过 `logEvent('tengu_tip_shown', { tipIdLength, cooldownSessions })` 上报。
- 设置变更时，通过 `logEvent('tengu_tips_setting_changed', { enabled })` 上报（见 `Config.tsx`）。

### 5.3 REPL 状态系统
- `REPL.tsx` 通过 `setAppState` 将选中的 tip 字符串写入全局 Zustand 状态 `spinnerTip`。
- `Spinner.tsx` 订阅该状态并渲染。

### 5.4 平台与工具检测
`tipRegistry.ts` 大量依赖外部工具函数来判定 tip 相关性，包括但不限于：
- `src/utils/platform.ts`：`getPlatform()`（macos/windows/linux）
- `src/utils/ide.ts`：`isVSCodeInstalled`, `isCursorInstalled`, `isWindsurfInstalled`, `detectRunningIDEsCached`, `getSortedIdeLockfiles`
- `src/utils/git.ts`：`getWorktreeCount()`
- `src/utils/concurrentSessions.ts`：`countConcurrentSessions()`
- `src/utils/auth.ts`：`is1PApiCustomer()`
- `src/utils/effort.ts`：`modelSupportsEffort()`, `getEffortEnvOverride()`
- `src/tools/ScheduleCronTool/prompt.ts`：`isKairosCronEnabled()`
- `src/components/DesktopUpsell/DesktopUpsellStartup.ts`：`getDesktopUpsellConfig()`
- `src/components/LogoV2/OverageCreditUpsell.ts`：`shouldShowOverageCreditUpsell()`
- `src/services/api/referral.ts`：`checkCachedPassesEligibility()`, `getCachedReferrerReward()`
- `src/services/api/overageCreditGrant.ts`：`getCachedOverageCreditGrant()`, `formatGrantAmount()`
- `src/services/analytics/growthbook.ts`：`getFeatureValue_CACHED_MAY_BE_STALE()`（A/B 实验开关）

---

## 6. 风险、边界与改进建议

### 6.1 已识别的风险与边界

#### 6.1.1 缺失的类型定义文件
- **问题**：`src/services/tips/types.ts`（或 `types.js`）在仓库中**不存在**，但 `tipRegistry.ts:57` 和 `tipScheduler.ts:8` 均通过 `import type { Tip, TipContext } from './types.js'` 引用。
- **影响**：若项目使用严格 TypeScript 编译（如 `noEmit` 或 `declaration: true`），这会导致编译错误；若依赖某种构建时生成或路径别名重映射，则当前源码结构不完整。
- **建议**：补全 `src/services/tips/types.ts`，显式导出 `Tip` 与 `TipContext` 类型定义。

#### 6.1.2 历史记录以 `numStartups` 为时间轴的局限性
- **问题**：`numStartups` 是启动次数，不是日历时间。若用户一天启动 50 次，与 50 天启动一次，在冷却计算中等价。
- **影响**：对于高频使用者，某些 `cooldownSessions` 较小的 tip 仍可能显得过于频繁；对于低频使用者，可能永远看不到某些 tip。
- **现状**：部分 tip（如 `plan-mode-for-complex-tasks`）在 `isRelevant` 中额外使用 `Date.now() - lastPlanModeUse` 做日历时间补充，但历史冷却机制本身仍完全依赖 `numStartups`。

#### 6.1.3 `getRelevantTips` 的并发与性能
- **问题**：`tipRegistry.ts:680` 使用 `Promise.all(tips.map(_ => _.isRelevant(context)))` 并行执行所有相关性检查。虽然大多数检查是本地缓存读取，但某些检查涉及异步 I/O（如 `detectRunningIDEsCached()`、`isVSCodeInstalled()`）。
- **影响**：每次 REPL 用户提交都会触发一次 `getTipToShowOnSpinner`，即每次都会并行执行 30+ 个异步检查。虽然 `main.tsx` 的预加载可以缓解部分缓存未命中，但首次调用的延迟仍可能达到数十到数百毫秒。
- **现状**：`isOfficialMarketplaceInstalled()` 有模块级缓存，但 `detectRunningIDEsCached()` 等外部函数的缓存策略不在本目录控制范围内。

#### 6.1.4 `tipPickedThisTurnRef` 的竞态与重复记录
- **问题**：`REPL.tsx:1530-1533` 使用 `useRef` 防止一轮内多次调用 `pickNewSpinnerTip`，但该 ref 的 reset 点在 `onSubmit` 中。若存在非提交路径也能触发 `pickNewSpinnerTip`，则可能出现漏展示或重复展示。
- **现状**：从代码看，reset 逻辑与调用路径是配对的，风险较低，但仍属于隐式约定。

#### 6.1.5 自定义提示与默认提示的优先级
- **问题**：`getRelevantTips` 的逻辑是：若 `excludeDefault === true` 且存在自定义 tips，则**完全跳过**内置 tips；否则将过滤后的内置 tips 与自定义 tips 合并，且自定义 tips 放在数组末尾。
- **影响**：当 `excludeDefault !== true` 时，自定义 tips 的展示优先级低于所有已过冷却期的内置 tips（因为 `selectTipWithLongestTimeSinceShown` 按最久未展示排序，而自定义 tip 的 `id` 是 `custom-tip-{i}`，通常从未展示过，理论上 `sessions = Infinity`，应该排在最前面。但合并顺序是 `[...filtered, ...customTips]`，不影响排序，因为排序发生在合并后）。
- **修正**：实际上不影响，因为排序发生在 `tipScheduler.ts:28`，基于 `getSessionsSinceLastShown`，自定义 tip 首次出现时 `sessions = Infinity`，会被优先选中。这反而是预期行为。

#### 6.1.6 空字符串 tip 的渲染风险
- **问题**：`overage-credit` tip 的 `content` 函数在 `amount` 为 null 时返回空字符串 `''`（`tipRegistry.ts:615`）。该 tip 仍会被选中并展示，导致 spinner 下方出现空白行。
- **建议**：在 `isRelevant` 中提前过滤掉 `amount` 为 null 的情况，或在 `content` 中返回非空占位符。

### 6.2 改进建议

1. **补全类型文件**：创建 `src/services/tips/types.ts`，显式定义 `Tip` 和 `TipContext` 接口，消除隐式类型依赖。
2. **引入日历时间冷却**：在 `tipHistory.ts` 中额外记录时间戳（如 `tipsTimestamps`），允许某些 tip 同时基于真实时间做冷却，减少 `numStartups` 的偏差影响。
3. **缓存 `getRelevantTips` 结果**：由于用户状态在两轮对话之间通常不会剧烈变化，可在 `tipScheduler.ts` 或 `tipRegistry.ts` 引入基于 `context` 摘要（如 `bashTools` 内容 + `readFileState` 键哈希）的短期缓存，避免每轮都重复执行 30+ 个异步检查。
4. **空内容过滤**：在 `getTipToShowOnSpinner` 或 `Spinner.tsx` 中增加对空字符串/空白字符 tip 的过滤，避免无意义的空白行。
5. **增加测试覆盖**：当前仓库中未找到针对 `tipHistory.ts`、`tipRegistry.ts`、`tipScheduler.ts` 的单元测试。建议补充测试，覆盖：
   - `recordTipShown` 的幂等性（相同 `numStartups` 不重复写入）
   - `getSessionsSinceLastShown` 的边界值（`Infinity`、0、负数）
   - `selectTipWithLongestTimeSinceShown` 的排序与选择逻辑
   - `getRelevantTips` 对 `spinnerTipsOverride` 的 `excludeDefault` 行为
   - `getTipToShowOnSpinner` 在 `spinnerTipsEnabled === false` 时的提前返回

---

## 7. 附录：文件清单

### 目标目录
- `src/services/tips/tipHistory.ts`
- `src/services/tips/tipRegistry.ts`
- `src/services/tips/tipScheduler.ts`

### 直接调用方
- `src/main.tsx`
- `src/screens/REPL.tsx`

### 渲染与设置层
- `src/components/Spinner.tsx`
- `src/components/Settings/Config.tsx`

### 核心依赖
- `src/utils/config.ts`
- `src/utils/settings/settings.ts`
- `src/utils/settings/types.ts`
- `src/services/analytics/index.ts`
- `src/utils/fileStateCache.ts`
