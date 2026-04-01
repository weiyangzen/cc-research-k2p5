# `src/components/Spinner` 研究

本研究仅基于当前仓库可见的代码、配置类型、hooks、任务实现、调用链与测试文件检索结果完成；未把 `README`、`Docs`、`docs`、其他 Markdown 文档作为研究输入。

## 场景与职责

`Spinner` 的真正主入口不是目录内的 `index.ts`，而是上层文件 `src/components/Spinner.tsx`。`src/components/Spinner/` 目录主要承载三个职责：

1. 承载 REPL 底部主状态行里的高频动画热路径，把 50ms 刷新的部分从 `SpinnerWithVerb` 主体中拆出去，避免整棵 REPL/任务树跟着频繁重渲染。
2. 提供多人协作场景下的队友树（teammate spinner tree）与单行状态渲染，用于 leader/teammate 转录切换、查看、折叠、预览。
3. 提供可复用的底层动画原语，例如 `SpinnerGlyph`、`GlimmerMessage`、`useShimmerAnimation`、`useStalledAnimation`，这些能力也被权限解释、权限自动审批提示等非 Spinner 页面复用。

围绕它的主要运行场景有：

- 普通单轮请求：显示动词、glimmer 文本、耗时、token 计数、thinking 状态。
- 流式协议切换：根据 `requesting / thinking / responding / tool-input / tool-use` 模式改变动画速度与状态文案。
- leader 空闲但 teammate 仍在运行：不继续转红色 spinner，而是切换为静态 idle 显示并展示队友树。
- brief 模式：单独走 `BriefSpinner` / `BriefIdleStatus` 分支，避免 `Rules of Hooks` 问题，并维持输入栏位置稳定。
- TodoV2 展开视图：在未展示 teammate tree 时显示任务列表。
- 叶子加载场景：很多组件直接使用简单版 `<Spinner />`，只要一个字符级别的 loading 反馈。

## 功能点目的

- 动词与消息反馈：`SpinnerWithVerb` 会根据 `overrideMessage`、流模式、队友上下文、用户配置动词表，生成底部状态行的主消息，目的是让“现在系统在做什么”始终可读。
- 热路径隔离：`SpinnerAnimationRow` 把 50ms 动画时钟收敛到单独组件，避免 `useAppState`、任务过滤、队友树、tips 等非动画逻辑一起进入高频 render。
- 卡顿感知：`useStalledAnimation` 依据 token 增长停滞时间，把 spinner 与消息颜色逐渐插值到红色，向用户显式暴露“模型没继续产出”的状态。
- 可访问性：`prefersReducedMotion` 打开后，glimmer/flash/快速帧动画会降级为静态或低频闪烁点，避免持续动画。
- 多 agent 观察与导航：`TeammateSpinnerTree`/`TeammateSpinnerLine` 负责把 leader 和所有运行中的 teammate 组织成可选择、可 foreground、可折叠的树。
- 队友上下文预览：当开启 `showTeammateMessagePreview` 时，会从队友最近消息中抽出最多 3 行简短内容，帮助用户在不切换视图时预判队友在做什么。
- TodoV2 融合：Spinner 区域不仅展示“思考中”，也兼作任务面板入口，在 swarm/todo 打开时承担状态总览角色。
- 共享动画原语：`useShimmerAnimation`、`ShimmerChar`、`SpinnerGlyph` 已经被权限解释、自动审批等待文案、`btw` 命令等其他模块复用，说明这个目录也承担了跨模块动画基础设施职责。

## 具体技术实现（关键流程/数据结构/协议/命令）

### 1. 渲染主流程

1. `src/screens/REPL.tsx:838` 持有 `streamMode` 状态，初始为 `responding`。
2. 同文件 `src/screens/REPL.tsx:931-962` 维护 `loadingStartTimeRef`、`totalPausedMsRef`、`pauseStartTimeRef`，避免在 REPL 顶层用 interval 刷整页耗时。
3. `src/screens/REPL.tsx:1427-1453` 维护 `responseLengthRef` 与 `apiMetricsRef`；前者驱动 token 计数和卡顿检测，后者原本用于 ant-only TTFT/OTPS 指标。
4. `src/screens/REPL.tsx:1527-1582` 每轮结束时挑选一个 spinner tip，并在 `resetLoadingState` 时清空加载态引用。
5. `src/screens/REPL.tsx:1672-1684` 用 `showSpinner` 统一控制 Spinner 是否显示，条件包含本轮是否 loading、用户输入是否仍在处理中、是否仍有 teammate 在运行、是否仍有后台命令队列待处理等。
6. `src/screens/REPL.tsx:4587-4588` 最终渲染 `<SpinnerWithVerb />` 或 brief idle 状态。
7. `src/components/Spinner.tsx:62-80` 的 `SpinnerWithVerb` 先按 `isBriefOnly`、Kairos 开关、当前是否正在查看队友 transcript 分流到 `BriefSpinner` 或 `SpinnerWithVerbInner`。
8. `src/components/Spinner.tsx:82-299` 的 `SpinnerWithVerbInner` 读取 AppState、settings、tasks、terminal 宽度，决定当前是：
   - 动画主状态行
   - leader idle 静态行
   - foregrounded teammate 静态行
   - teammate tree
   - TodoV2 task list
   - spinner tip / budget 提示
9. `src/components/Spinner/SpinnerAnimationRow.tsx:81-230` 承接真正的 50ms 动画时钟，计算 frame、glimmer、flash、卡顿强度、thinking shimmer、token 数平滑动画与按宽度折叠的状态行。

### 2. 流式协议到 SpinnerMode 的映射

当前 checkout 中缺失 `src/components/Spinner/types.ts`/`types.js`，但可以从调用链反推出 `SpinnerMode` 至少包含：

- `requesting`
- `thinking`
- `responding`
- `tool-input`
- `tool-use`

映射逻辑在 `src/utils/messages.ts:2984-3093`：

- `stream_request_start` -> `requesting`
- `message.event.type === message_stop` -> `tool-use`
- `content_block_start.thinking/redacted_thinking` -> `thinking`
- `content_block_start.text` -> `responding`
- `content_block_start.tool_use` 与多种 tool-result block -> `tool-input`
- `message_delta` 与默认分支 -> `responding`

这意味着 Spinner 本质上是流式协议事件的 UI 投影层，而不是独立的状态机。

### 3. 热路径动画与宽度折叠

`SpinnerAnimationRow` 的核心点：

- `src/components/Spinner/SpinnerAnimationRow.tsx:103` 使用 `useAnimationFrame(reducedMotion ? null : 50)`，在 reduced motion 下直接取消 50ms 时钟订阅。
- `src/components/Spinner/SpinnerAnimationRow.tsx:105-118` 每帧根据 refs 计算当前耗时；多人运行时额外维护 `turnStartRef`，确保 leader 的 API 请求切换不会让 swarm 总耗时倒退。
- `src/components/Spinner/SpinnerAnimationRow.tsx:127-130` 通过 `useStalledAnimation` 检测“token 长时间不增长”，但当 `hasActiveTools || leaderIsIdle` 时压制该逻辑，避免 leader 已经停下、只剩队友在跑时出现误报红色卡顿。
- `src/components/Spinner/SpinnerAnimationRow.tsx:141-158` 用一个平滑计数器把 `responseLengthRef` 的原始字符增长转换成较顺滑的 token 计数增长。
- `src/components/Spinner/SpinnerAnimationRow.tsx:171-193` 用 `stringWidth` 和当前 terminal `columns` 做渐进式折叠，优先保留主消息，再择机保留 thinking、计时器、token 数。
- `src/components/Spinner/SpinnerAnimationRow.tsx:195-214` 把 thinking shimmer 与主 spinner 共用同一时钟，不再单独开第二个 `useAnimationFrame(50)`。

### 4. 字符、颜色与文本 glimmer

- `src/components/Spinner/utils.ts:4-10` 根据终端环境选默认字符集：
  - Ghostty 用 `*` 替代 `✽`
  - macOS 与其他平台使用不同帧集合
- `src/components/Spinner/SpinnerGlyph.tsx:36-47` 在 reduced motion 下退化为一个每 1 秒明暗切换的 `●`。
- `src/components/Spinner/SpinnerGlyph.tsx:49-68` 在 stalled 时按主题色到错误红色做插值，若主题不支持 RGB 解析，则退化为 `error`/原色切换。
- `src/components/Spinner/GlimmerMessage.tsx:42-82` 通过 `getGraphemeSegmenter()` 和 `stringWidth()` 先把消息拆成 grapheme 段并记录宽度，避免 emoji/CJK/组合字符的 shimmer 错位。
- `src/components/Spinner/GlimmerMessage.tsx:87-132` stalled 时整段文本向红色插值。
- `src/components/Spinner/GlimmerMessage.tsx:134-190` `tool-use` 模式下改用整段 flash，而不是扫光。
- `src/components/Spinner/GlimmerMessage.tsx:211-260` 其他模式下按 glimmer index 扫过文本，仅把当前窗口覆盖到的 grapheme 切到 shimmer 色。

### 5. 卡顿检测算法

`src/components/Spinner/useStalledAnimation.ts:6-74` 的逻辑很直接，但影响体验很大：

- 只要 `currentResponseLength` 增长，就重置 `lastTokenTime`。
- 若 `hasActiveTools` 为真，则把“距离上次 token 时间”强制视为 0。
- 超过 3000ms 没有新 token，则 `isStalled = true`。
- 红色强度在接下来的 2000ms 内从 0 线性升到 1。
- 非 reduced motion 模式下，再用 50ms tick 做一次平滑过渡，避免突兀跳红。

### 6. 队友树、预览与键盘命令

相关状态结构来自 `src/tasks/InProcessTeammateTask/types.ts:22-76`，其中与 Spinner 强相关的字段有：

- `identity.agentName` / `identity.color`
- `progress.toolUseCount` / `progress.tokenCount` / `progress.lastActivity` / `progress.recentActivities`
- `messages`
- `isIdle`
- `shutdownRequested`
- `awaitingPlanApproval`
- `spinnerVerb` / `pastTenseVerb`

队友树实现：

- `src/components/Spinner/TeammateSpinnerTree.tsx:44-52` 先取运行中的 teammate 并排序；`selectedIndex === -1` 代表 leader，`selectedIndex === teammateCount` 代表 “hide” 行。
- `src/tasks/InProcessTeammateTask/InProcessTeammateTask.tsx:123-124` 当前排序规则是按 `identity.agentName.localeCompare` 排序。
- `src/components/Spinner/TeammateSpinnerTree.tsx:49-149` leader 本身也会被渲染为特殊的一行 `team-lead`，并根据是否 foregrounded/selected 决定高亮、提示与 token 显示。
- `src/components/Spinner/TeammateSpinnerTree.tsx:212-260` 选择模式下额外渲染 `hide` 行，按 Enter 后折叠树。

单行状态实现：

- `src/components/Spinner/TeammateSpinnerLine.tsx:29-70` 从队友最近消息里抽取最多 3 行预览；文本块取最新非空行，`tool_use` 则优先取 `description/prompt/command/query/pattern` 等字段。
- `src/components/Spinner/TeammateSpinnerLine.tsx:89-118` 用 `idleStartRef` 和 `frozenDurationRef` 区分“当前 idle 了多久”和“全员 idle 时，本轮一共工作了多久”。
- `src/components/Spinner/TeammateSpinnerLine.tsx:137-157` 按终端宽度决定是否显示名字、统计和 hint。
- `src/components/Spinner/TeammateSpinnerLine.tsx:159-169` 活动文案优先级是 `recentActivities` 汇总 > `lastActivity.activityDescription` > 随机 spinner verb。
- `src/components/Spinner/TeammateSpinnerLine.tsx:171-195` 状态显示分为 `[stopping]`、`[awaiting approval]`、`Idle for X`、`<past tense> for X`、活动描述五类。
- `src/components/Spinner/TeammateSpinnerLine.tsx:197-230` 如果开启预览，则在主行下方追加树形 continuation 预览行。

键盘命令来自 `src/hooks/useBackgroundTaskNavigation.ts:147-239` 与 `src/components/Spinner/teammateSelectHint.ts:1`：

- `Shift + ↑ / ↓`：在 leader / teammates / hide 行之间循环选择
- `Enter`：确认当前选择；leader=回到 leader 视图，hide=折叠树，teammate=进入该队友 transcript
- `f`：在选择模式下直接进入当前队友 transcript
- `k`：在选择模式下 kill 当前运行中的 teammate
- `Esc`：
  - viewing-agent 模式：若队友仍在运行，则中断其当前工作；否则退出该视图
  - selecting-agent 模式：退出选择

补充的全局开关：

- `src/hooks/useGlobalKeybindings.tsx:198-205` 注册了 `app:toggleTeammatePreview`，只在这里看得到 action 名，具体物理按键绑定不在本次研究范围内。

### 7. TodoV2 与 tips 融合

- `src/hooks/useTasksV2.ts:21-28` 明确说明 Spinner 会频繁 mount/unmount，因此 TodoV2 改成共享单例 watcher，避免每次挂载都重新 `fs.watch`。
- `src/hooks/useTasksV2.ts:90-117` 会把 watcher 指向当前 task list 目录，目录不存在时允许失败并依赖轮询/回调兜底。
- `src/hooks/useTasksV2.ts:212-228` 对外暴露 `useTasksV2()`。
- `src/components/Spinner.tsx:282-284` 当未显示 teammate tree 且 TodoV2 打开时，把 `TaskListV2` 直接塞进 spinner 区域。
- `src/services/tips/tipScheduler.ts:32-46` 只有 `spinnerTipsEnabled !== false` 时才会选 tip。
- `src/components/Spinner.tsx:256` 再次读取 `settings.spinnerTipsEnabled`，作为最终渲染门控。

### 8. 动词配置与 reduced motion

- `src/utils/settings/types.ts:664-676` 定义 `spinnerTipsEnabled` 与 `spinnerVerbs` 配置。
- `src/constants/spinnerVerbs.ts:3-12` 支持两种模式：
  - `append`：默认动词表后面拼接用户自定义 verbs
  - `replace`：仅使用自定义 verbs，若为空则回退默认表
- `src/utils/settings/types.ts:932-936` 定义 `prefersReducedMotion`。
- `src/components/Spinner.tsx:98` 和 `src/components/Spinner.tsx:323` 在完整模式、brief 模式都读取该设置。

## 关键代码路径与文件引用

- `src/components/Spinner.tsx:42-57`
  - `SpinnerWithVerb` 的 props 定义；这里也是后文风险项中 `apiMetricsRef` 缺失的直接证据。
- `src/components/Spinner.tsx:62-80`
  - brief 分流壳层，目的是保证 brief/full 两套 hooks 链独立。
- `src/components/Spinner.tsx:82-299`
  - 主 Spinner 逻辑：状态拼装、队友聚合、TodoV2/tips/tree 分流。
- `src/components/Spinner.tsx:205-223`
  - `elapsedSnapshot`、`leaderTokenCount` 与 ant-only `ttftText` 计算残留位置。
- `src/components/Spinner.tsx:226-249`
  - leader idle / foregrounded teammate 的静态分支。
- `src/components/Spinner.tsx:310-451`
  - `BriefSpinner` 与 brief 布局注释；此处和输入框布局高度耦合。
- `src/components/Spinner.tsx:507-521`
  - 简单版 `<Spinner />`，供大量叶子 loading UI 复用。
- `src/components/Spinner/index.ts:1-10`
  - 导出可复用动画原语，但明确不导出 teammate 组件以配合 dead code elimination。
- `src/components/Spinner/SpinnerAnimationRow.tsx:71-80`
  - 热路径拆分设计说明。
- `src/components/Spinner/SpinnerAnimationRow.tsx:103-138`
  - 动画时钟、glimmer index、flash/stall 派生。
- `src/components/Spinner/SpinnerAnimationRow.tsx:141-160`
  - token 数平滑增长。
- `src/components/Spinner/SpinnerAnimationRow.tsx:171-229`
  - 按宽度折叠 status，并渲染 `SpinnerGlyph` / `GlimmerMessage`。
- `src/components/Spinner/GlimmerMessage.tsx:42-82`
  - grapheme-aware 分段与宽度缓存。
- `src/components/Spinner/GlimmerMessage.tsx:87-190`
  - stalled/tool-use 两种特殊着色分支。
- `src/components/Spinner/useStalledAnimation.ts:21-74`
  - 3s 卡顿门槛与 2s 红色渐变。
- `src/components/Spinner/SpinnerGlyph.tsx:36-78`
  - reduced motion 与 stalled 颜色插值。
- `src/components/Spinner/TeammateSpinnerTree.tsx:44-52`
  - leader / teammate / hide 三类索引语义。
- `src/components/Spinner/TeammateSpinnerTree.tsx:149-181`
  - 渲染队友行及 hide 行。
- `src/components/Spinner/TeammateSpinnerLine.tsx:29-70`
  - 队友消息预览提取。
- `src/components/Spinner/TeammateSpinnerLine.tsx:137-157`
  - 响应式宽度策略。
- `src/components/Spinner/TeammateSpinnerLine.tsx:171-230`
  - 单行状态与预览行渲染。
- `src/components/Spinner/useShimmerAnimation.ts:6-30`
  - 共享 shimmer hook，stalled 时取消时钟订阅。
- `src/screens/REPL.tsx:918-962`
  - Spinner 耗时 refs 的来源与 “56 years” 修复注释。
- `src/screens/REPL.tsx:1427-1453`
  - `responseLengthRef` / `apiMetricsRef` 的真实维护位置。
- `src/screens/REPL.tsx:1527-1582`
  - 每轮 spinner tip 的挑选和 reset。
- `src/screens/REPL.tsx:1672-1684`
  - `showSpinner` 是否显示的总门控。
- `src/screens/REPL.tsx:4587-4588`
  - Spinner 最终挂载点。
- `src/utils/messages.ts:2984-3093`
  - 流式消息事件到 `SpinnerMode` 的实际映射。
- `src/state/AppStateStore.ts:95-110,166-167,476-481`
  - `expandedView`、`showTeammateMessagePreview`、`selectedIPAgentIndex`、`viewSelectionMode`、`spinnerTip`、`viewingAgentTaskId` 等 Spinner 相关状态。
- `src/state/onChangeAppState.ts:114-126`
  - `expandedView` 向 `showExpandedTodos/showSpinnerTree` 的兼容持久化桥接。
- `src/tasks/InProcessTeammateTask/types.ts:22-76,101-120`
  - Spinner 依赖的 teammate 状态结构与消息 UI cap。
- `src/tasks/InProcessTeammateTask/InProcessTeammateTask.tsx:123-124`
  - 运行中 teammate 的排序规则。
- `src/hooks/useBackgroundTaskNavigation.ts:147-239`
  - 键盘选择/查看/折叠/kill 行为。
- `src/hooks/useTasksV2.ts:21-28,90-117,212-238`
  - TodoV2 的共享 watcher 与 Spinner 交互原因。
- `src/constants/spinnerVerbs.ts:3-12`
  - 用户动词配置的 append/replace 策略。

## 依赖与外部交互

### 内部依赖

- 状态层：`useAppState`、`AppStateStore`、`onChangeAppState`。
- 设置层：`useSettings`、`getInitialSettings`、`getSettings_DEPRECATED`、`settings/types.ts`。
- REPL 调用方：`src/screens/REPL.tsx` 是完整 Spinner 的唯一核心挂载方。
- 任务系统：`useTasksV2`、`TaskListV2`、`InProcessTeammateTask`、`getAllInProcessTeammateTasks`、`getRunningTeammatesSorted`。
- 终端/渲染：`Ink` 的 `Box`、`Text`、`useAnimationFrame`、`useTheme`、`stringWidth`、`useTerminalSize`。
- 文本国际化：`getGraphemeSegmenter`。
- 视觉辅助：`Byline`、`theme`、颜色插值工具、figures 字符集。

### 外部交互

- 与流式协议交互：Spinner 完全依赖 `src/utils/messages.ts` 提供的协议事件投影，不自己解析 SSE/stream payload。
- 与文件系统交互：TodoV2 通过 `fs.watch` 监听任务目录变化，Spinner 只是消费 `useTasksV2()` 的结果，但该交互是 Spinner 展示任务列表的前提。
- 与 analytics/tips 交互：tip 选择和展示记录会调用 analytics 事件。
- 与 keyboard 输入交互：队友树支持 raw key 事件导航；预览开关通过全局 keybinding action 切换。

### 其他消费者

- 共享的简单 `<Spinner />` 被大量叶子加载界面使用，例如：
  - `src/screens/ResumeConversation.tsx:301,307`
  - `src/commands/thinkback/thinkback.tsx:264,528`
  - `src/components/ConsoleOAuthFlow.tsx:520,557`
  - `src/components/ResumeTask.tsx:121`
  - `src/components/design-system/LoadingState.tsx:60`
  - `src/components/MessageSelector.tsx:342`
- `SpinnerGlyph` 还被 `src/commands/btw/btw.tsx:143` 独立使用。
- `useShimmerAnimation` 被 Spinner 目录外部复用：
  - `src/components/permissions/BashPermissionRequest/BashPermissionRequest.tsx:36-44`
  - `src/components/permissions/PermissionExplanation.tsx:10-39`

### 测试与配置可见性

- 以 `find src -type f \( -iname '*test.*' -o -iname '*spec.*' \)` 检索，当前 checkout 只看到 `src/ink/hit-test.ts`，没有发现 Spinner 或其调用链的直接测试。
- 当前仓库根目录只可见 `Docs`、`README.md`、`src`，未看到常见的 `package.json`、`tsconfig`、测试运行脚本等根级配置文件；因此本次研究能确认的是“源代码内部约束”，不能据此断言完整构建系统状态。

## 风险、边界与改进建议

### 1. 当前 checkout 存在缺失类型文件风险

`src/components/Spinner/types.ts` 或 `types.js` 在当前仓库里找不到，但多个文件仍显式导入它：

- `src/components/Spinner/index.ts:5`
- `src/components/Spinner/SpinnerAnimationRow.tsx:14`
- `src/components/Spinner/GlimmerMessage.tsx:7`
- `src/components/Spinner/useShimmerAnimation.ts:4`
- `src/hooks/useCancelRequest.ts:17`
- `src/hooks/useRemoteSession.ts:4`
- `src/utils/handlePromptSubmit.ts:6`

这说明当前 checkout 很可能是不完整快照、产物裁剪后残留、或同步遗漏。风险在于：

- SpinnerMode 的真实类型契约不可直接审阅。
- 任何依赖该类型的重构都容易“靠猜”。
- 如果这是源码仓而非产物仓，现状可能直接影响类型检查或构建。

建议：

- 恢复 `src/components/Spinner/types.ts`（至少把 `SpinnerMode` 与 `RGBColorType` 的定义补回源码）。
- 在恢复前，不要继续扩大 Spinner 相关重构面。

### 2. `SpinnerWithVerb` 存在 ant-only 残留与 props 不一致

`src/screens/REPL.tsx:4587` 给 `SpinnerWithVerb` 传了 `apiMetricsRef`，但 `src/components/Spinner.tsx:42-57` 的 `Props` 并没有这个字段；同时 `src/components/Spinner.tsx:221-223` 还直接引用了 `apiMetricsRef` 和 `computeTtftText`，却看不到对应参数/导入。

从代码看，这段逻辑被 `"external" === 'ant'` 包住，在当前构建分支里是编译期恒假，因此运行时通常不会触发；但它仍然暴露出两个问题：

- 当前源代码快照与真实构建目标之间存在未清理的死代码残留。
- 维护者阅读 Spinner 时会被误导，以为 TTFT/OTPS 仍在主状态行中生效。

建议：

- 要么补回完整 ant-only 契约并显式线程化 props。
- 要么在当前发行分支彻底删除这段残留代码，避免悬空引用。

### 3. 测试覆盖明显不足

当前未发现 Spinner 直接测试，这对一个包含动画、宽度折叠、流模式投影、队友树交互的组件群是明显风险。尤其缺少以下高价值用例：

- `SpinnerMode` 从 stream 事件切换的映射测试。
- `useStalledAnimation` 的 3s 阈值、2s 渐变、`hasActiveTools/leaderIsIdle` 抑制测试。
- reduced motion 下动画取消订阅与静态显示测试。
- teammate tree 的 `selectedIndex = -1 / 0..N-1 / N` 语义测试。
- `GlimmerMessage` 对宽字符、emoji、CJK 的渲染安全测试。

### 4. 队友消息预览仍然复制了会话内容，只是做了上限裁剪

`src/tasks/InProcessTeammateTask/types.ts:89-120` 已经通过 `TEAMMATE_MESSAGES_UI_CAP = 50` 缓解了内存问题，注释也明确提到历史上的 whale session 内存成本；但 `TeammateSpinnerLine` 的预览功能仍建立在这份 UI mirror 上。

这意味着边界仍在：

- 大量并发 agent 时，消息镜像依然有额外内存成本。
- 预览只看近 50 条 UI mirror，不代表完整 transcript。
- 若后续想提升预览质量，不能再无限扩充这个数组。

建议：

- 若预览需求继续增强，优先考虑从 transcript 摘要/最近活动摘要生成，而不是继续扩大消息镜像。

### 5. Spinner 布局仍有明显的 UI 耦合边界

`src/components/Spinner.tsx:59-61`、`src/components/Spinner.tsx:310-451` 的注释已经表明 brief/full 两条分支是为规避 hooks 问题和输入栏跳动问题而存在；这属于“有效但耦合度高”的实现。

风险在于：

- PromptInput / Notifications / BriefSpinner 任一布局调整，都可能造成底部区域抖动。
- 这类问题通常不容易通过纯逻辑测试捕获。

建议：

- 后续如果继续演进底部 UI，优先把 brief 布局约束抽成更明确的布局契约，而不是继续堆条件分支。

### 6. 建议的可执行改进方向

- 恢复或补建 `src/components/Spinner/types.ts`，让 `SpinnerMode`、颜色类型和导出关系重新自洽。
- 清理 ant-only TTFT/OTPS 残留，把 `apiMetricsRef` 的实际生效范围说清楚。
- 将 `SpinnerWithVerbInner` 中部分“纯计算”提取为纯函数，降低动画/状态/布局逻辑混在同一组件内的复杂度。
- 为 stream mode 映射、stalled 动画、teammate tree 选择逻辑补齐直接测试。
- 统一队友树的“提示文案”和“真实键盘协议”，避免 `TEAMMATE_SELECT_HINT`、`useBackgroundTaskNavigation`、全局 keybinding action 未来漂移。

