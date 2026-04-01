# 研究文档：src/bootstrap

## 1. 场景与职责

`src/bootstrap/` 是 Claude Code 项目的**全局会话状态根节点**。该目录仅包含一个文件 `state.ts`，职责非常聚焦：

- **存储进程级（session-scoped）可变状态**：从会话身份、成本统计、模型配置，到功能开关、缓存、遥测句柄等。
- **作为导入 DAG 的叶子节点（leaf）**：通过 `bootstrap-isolation` ESLint 规则强制约束，该模块只能被其他模块导入，自身不能反向导入业务模块（除 `src/...` 路径别名外），从而彻底避免循环依赖。
- **提供原子化状态访问器**：所有字段均通过显式的 getter/setter 导出，禁止外部直接修改 `STATE` 对象，便于追踪读写来源、插入断言与日志。
- **支撑测试隔离**：提供 `resetStateForTests()`，在测试运行间将全局单例重置为初始值。

简言之，`src/bootstrap/state.ts` 是整个 CLI/SDK 运行时的**共享内存与配置锚点**。任何跨模块、跨组件、跨工具的生命周期数据，若不适合放在 React 状态树或局部闭包里，就会落在这里。

---

## 2. 功能点目的

### 2.1 会话身份与目录定位
- **`sessionId` / `parentSessionId`**：唯一标识当前会话；支持会话谱系（如 plan mode → implementation 切换时保留父会话 ID）。
- **`sessionProjectDir`**：当前会话 `.jsonl` 日志文件所在的目录。`null` 表示从 `originalCwd` 推导。与 `sessionId` 原子绑定，防止 resume/branch 后出现路径漂移（gh-30217 / CC-34）。
- **`originalCwd` / `projectRoot` / `cwd`**：
  - `originalCwd`：启动时的真实 cwd（解析符号链接并 NFC 归一化）。
  - `projectRoot`：稳定项目根（仅 `--worktree` 启动时设置，mid-session 的 `EnterWorktreeTool` 不可修改），用于 skills/history/sessions 的身份识别。
  - `cwd`：当前工作目录，可被工具中途修改。

### 2.2 成本与性能统计
- **`totalCostUSD` / `modelUsage`**：按模型聚合的 token、cache、web search、成本统计。
- **`totalAPIDuration` / `totalAPIDurationWithoutRetries` / `totalToolDuration`**：API 耗时（含/不含重试）与工具执行耗时。
- **`totalLinesAdded` / `totalLinesRemoved`**：代码变更行数。
- **Turn-level 统计**：`turnHookDurationMs`、`turnToolDurationMs`、`turnClassifierDurationMs` 及其计数器，用于单轮诊断与 DevBar 展示。

### 2.3 模型与 Beta 配置
- **`mainLoopModelOverride` / `initialMainLoopModel`**：`--model` CLI 覆盖与用户配置模型。
- **`sdkBetas`**：SDK 提供的 beta 列表（如 `context-1m-2025-08-07`）。
- **Beta Header Latches**（`afkModeHeaderLatched`、`fastModeHeaderLatched`、`cacheEditingHeaderLatched`、`thinkingClearLatched`）：
  - 设计为 "sticky-on"：一旦某 beta 首次激活，后续整个会话保持发送该 header，防止 mid-session 开关导致 server-side prompt cache 被反复 bust。
- **Prompt Cache 1h TTL**：`promptCache1hAllowlist` / `promptCache1hEligible` 从 GrowthBook 拉取后 session-stable 缓存，避免 mid-session overage 翻转改变 `cache_control` TTL。

### 2.4 交互与 UI 状态
- **`isInteractive`**：区分 REPL/TUI 模式与 `--print`/`-p` 非交互模式。
- **`lastInteractionTime`**：记录用户最后交互时间。采用 **dirty + flush** 批处理策略：`updateLastInteractionTime()` 仅标记 dirty，由 Ink render 周期调用 `flushInteractionTime()` 统一 `Date.now()`，避免每个按键都触发高精度计时。
- **Scroll Drain**：`scrollDraining`（模块级，非 `STATE` 内）配合 150ms debounce。`ScrollBox` 滚动时调用 `markScrollActivity()`，后台 interval/expensive work 通过 `getIsScrollDraining()` / `waitForScrollIdle()` 避让，防止滚动掉帧。

### 2.5 遥测与可观测性
- **OpenTelemetry 句柄**：`meter`、`loggerProvider`、`meterProvider`、`tracerProvider`、`eventLogger`。
- **Attributed Counters**：`sessionCounter`、`locCounter`、`prCounter`、`commitCounter`、`costCounter`、`tokenCounter`、`codeEditToolDecisionCounter`、`activeTimeCounter`。
- **`statsStore`**：用于 FPS 等运行时指标观察。
- 这些句柄由 `src/utils/telemetry/instrumentation.ts` 初始化，shutdown 时从 state 取出做 flush。

### 2.6 功能开关与权限
- **`strictToolResultPairing`**：HFI（Human Feedback Integration）启动时开启，确保 `tool_use`/`tool_result` 严格配对，不匹配时快速失败而非注入 synthetic placeholder。
- **`sessionBypassPermissionsMode`**：会话级 `--dangerously-skip-permissions`，不持久化到磁盘。
- **`sessionTrustAccepted`**：home 目录运行的会话级信任标志。
- **`sessionPersistenceDisabled`**：禁用会话持久化（如某些子命令）。
- **`chromeFlagOverride`** / **`useCoworkPlugins`** / **`scheduledTasksEnabled`** 等。

### 2.7 缓存与临时数据
- **`planSlugCache`**：`sessionId -> wordSlug`，懒生成、去重、支持 resume/fork/clear。
- **`systemPromptSectionCache`**：系统提示各 section 的缓存。
- **`cachedClaudeMdContent`**：打破 `yoloClassifier → claudemd → filesystem → permissions` 循环的内存缓存。
- **`invokedSkills`**：跨 compaction 保留已调用 skill 的内容，键为 `${agentId ?? ''}:${skillName}` 防止跨 agent 覆盖。
- **`lastAPIRequest` / `lastAPIRequestMessages`**：供 bug report（`/share`、`Feedback.tsx`）使用，记录实际发往 API 的请求体（post-compaction、CLAUDE.md-injected）。
- **`slowOperations`**：DevBar 显示的最近 10 条慢操作（ant-only，10s TTL）。

### 2.8 多代理与团队
- **`sessionCreatedTeams`**：记录本会话通过 `TeamCreate` 创建的团队名，`gracefulShutdown` 时清理，防止子代理创建的目录永久残留（gh-32730）。
- **`agentColorMap` / `agentColorIndex`**：为不同 agent 分配稳定颜色。

### 2.9 模式转换附件状态
- **`hasExitedPlanMode` / `needsPlanModeExitAttachment`**：跟踪 plan mode 退出行为，用于向模型发送 `plan_mode_exit` attachment。
- **`needsAutoModeExitAttachment`**：同理，用于 auto mode 退出。
- `handlePlanModeTransition()` / `handleAutoModeTransition()` 管理状态机，防止快速切换时同时发送进入与退出附件。

---

## 3. 具体技术实现

### 3.1 单例初始化
```ts
const STATE: State = getInitialState()
```
模块加载时**立即执行** `getInitialState()`：
1. 调用 `process.cwd()` 获取原始目录。
2. 使用 `realpathSync()` 解析符号链接，并 `normalize('NFC')` 处理 Unicode 组合字符。
3. 若 `realpathSync` 抛出（如 CloudStorage 挂载的 EPERM），回退到原始 cwd。
4. 生成 `randomUUID()` 作为初始 `sessionId`。
5. 根据 `process.env.USER_TYPE === 'ant'` 条件注入 `replBridgeActive: false`（ant 内部构建专属字段）。

### 3.2 会话切换的原子性
```ts
export function switchSession(sessionId: SessionId, projectDir: string | null = null): void
```
- 同时修改 `sessionId` 与 `sessionProjectDir`，**不存在单独的 setter**，防止两者漂移。
- 切换前清理 outgoing session 的 `planSlugCache` 条目，避免 Map 无限增长。
- 通过 `createSignal()` 发出 `sessionSwitched` 事件，`src/utils/concurrentSessions.ts` 订阅该事件以同步更新 PID 文件中的 sessionId。

### 3.3 交互时间批处理
```ts
let interactionTimeDirty = false
export function updateLastInteractionTime(immediate?: boolean): void
export function flushInteractionTime(): void
```
- 默认路径（如按键处理）仅设置 `interactionTimeDirty = true`。
- Ink 在每次 render cycle 前调用 `flushInteractionTime()`，批量执行一次 `Date.now()`。
- `immediate = true` 用于 React `useEffect` 等 render 已结束的场景，避免时间戳永远停留在上一帧。

### 3.4 Scroll Drain 避让
```ts
let scrollDraining = false
let scrollDrainTimer: ReturnType<typeof setTimeout> | undefined
const SCROLL_DRAIN_IDLE_MS = 150

export function markScrollActivity(): void
export function getIsScrollDraining(): boolean
export async function waitForScrollIdle(): Promise<void>
```
- `markScrollActivity()` 设置标志并启动 150ms debounce timer；timer 使用 `.unref?.()` 避免阻止进程退出。
- 多个后台模块（`gracefulShutdown` 的 orphan check、`gitFilesystem.ts`、`officialMarketplaceGcs.ts`、`ide.ts`、`useLspInitializationNotification.tsx`）在 interval 回调中检查 `getIsScrollDraining()`，若为 true 则跳过本轮工作。
- `waitForScrollIdle()` 通过轮询 `setTimeout` 实现，供一次性昂贵操作（网络、子进程）在滚动结束后执行。
- **注意**：`scrollDraining` 是模块级变量，**不在 `STATE` 对象内**，因此 `resetStateForTests()` 不会重置它；注释说明 debounce timer 会自行清除，无需测试重置。

### 3.5 慢操作追踪（DevBar）
```ts
export function addSlowOperation(operation: string, durationMs: number): void
export function getSlowOperations(): ReadonlyArray<{ operation, durationMs, timestamp }>
```
- ant-only 功能，通过 `process.env.USER_TYPE !== 'ant'` 提前返回。
- 过滤掉 `claude-prompt-` 相关的 `exec` 操作（用户主动在 `$EDITOR` 中编辑，预期就是慢的）。
- 维护最多 10 条、10s TTL 的滑动窗口。
- `getSlowOperations()` 对空数组返回稳定只读引用 `EMPTY_SLOW_OPERATIONS`，避免 React 组件因引用变化而 2fps 重渲染。

### 3.6 Hook 注册
```ts
export function registerHookCallbacks(hooks: Partial<Record<HookEvent, RegisteredHookMatcher[]>>): void
export function clearRegisteredPluginHooks(): void
export function clearRegisteredHooks(): void
```
- 支持多次调用，采用合并（merge）而非覆盖策略。
- `clearRegisteredPluginHooks()` 仅移除带有 `pluginRoot` 字段的 native plugin hooks，保留 SDK callback hooks。

### 3.7 测试重置
```ts
export function resetStateForTests(): void
```
- 严格检查 `process.env.NODE_ENV === 'test'`，非测试环境抛错。
- 遍历 `getInitialState()` 的所有键值对，写回 `STATE`。
- 同时重置 turn-level token 预算变量、`sessionSwitched.clear()`。

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件
| 文件 | 角色 |
|------|------|
| `src/bootstrap/state.ts` | 全局状态定义、初始化、所有 getter/setter。 |
| `src/utils/signal.ts` | `createSignal<Args>()` 原语，用于 `sessionSwitched` 事件。 |

### 4.2 主要调用方（按职责分类）

#### 启动与生命周期
- **`src/main.tsx`**（主入口）：
  - 导入并调用 `setIsInteractive`, `setOriginalCwd`, `setProjectRoot`, `setCwdState`, `switchSession`, `setMainLoopModelOverride`, `setInitialMainLoopModel`, `setSdkBetas`, `setClientType`, `setSessionSource`, `setAllowedChannels`, `setAllowedSettingSources`, `setFlagSettingsPath`, `setInlinePlugins`, `setChromeFlagOverride`, `setSessionBypassPermissionsMode`, `setSessionPersistenceDisabled`, `setUserMsgOptIn`, `setKairosActive`, `setQuestionPreviewFormat`, `setDirectConnectServerUrl`, `setMainThreadAgentType`, `setIsRemoteMode`, `setTeleportedSessionInfo`, `setAdditionalDirectoriesForClaudeMd`, `getOriginalCwd`, `getSessionId`, `getInitialMainLoopModel`, `getIsNonInteractiveSession`, `getSdkBetas`, `getUserMsgOptIn`, `getChannelEntry` 等。
- **`src/setup.ts`**：
  - `switchSession(asSessionId(customSessionId))`（自定义会话 ID）。
  - `setOriginalCwd()`, `setProjectRoot()`（`--worktree` 模式下更新）。
  - `getIsNonInteractiveSession()`, `getSessionId()`, `getProjectRoot()`。
- **`src/entrypoints/init.ts`**：
  - 以 `import '../bootstrap/state.js'` 作为副作用导入，确保模块在初始化链最前端求值。
  - `getIsNonInteractiveSession()`, `getSessionCounter()`, `setMeter()`。

#### 成本与统计
- **`src/cost-tracker.ts`**：
  - 封装所有成本读写逻辑。调用 `addToTotalCostState`, `setCostStateForRestore`, `resetCostState`, `resetStateForTests`。
  - 导出 `addToTotalSessionCost()`, `formatTotalCost()`, `restoreCostStateForSession()`, `saveCurrentSessionCosts()`。

#### 关闭与清理
- **`src/utils/gracefulShutdown.ts`**：
  - 读取 `getIsInteractive()`, `getSessionId()`, `isSessionPersistenceDisabled()`, `getLastMainRequestId()`, `getIsScrollDraining()`。
  - `getLastMainRequestId()` 用于在 shutdown 时发送 `tengu_cache_eviction_hint`。

#### 会话并发与恢复
- **`src/utils/concurrentSessions.ts`**：
  - 订阅 `onSessionSwitch`，在 `--resume` 后同步更新 PID 文件中的 `sessionId`。
- **`src/utils/sessionStorage.ts`**：
  - `getSessionProjectDir()` 决定 transcript `.jsonl` 的写入/读取目录；涉及 `getTranscriptPath()`, `getAgentTranscriptPath()`, `loadTranscriptFromFile()` 等。
- **`src/utils/sessionRestore.ts`**：
  - `switchSession()`, `setOriginalCwd()`, `setMainLoopModelOverride()`, `setMainThreadAgentType()` 用于恢复会话状态。

#### 遥测
- **`src/utils/telemetry/instrumentation.ts`**：
  - `setMeterProvider()`, `setLoggerProvider()`, `setTracerProvider()`, `setEventLogger()` 在初始化时写入句柄。
  - `getMeterProvider()`, `getLoggerProvider()`, `getTracerProvider()` 在 shutdown/flush 时读取。

#### API 调用层
- **`src/services/api/claude.ts`**：
  - 读取/设置 beta header latches（`getAfkModeHeaderLatched`, `setFastModeHeaderLatched` 等）。
  - `getPromptCache1hAllowlist`, `setPromptCache1hEligible`。
  - `setLastMainRequestId()`, `getLastApiCompletionTimestamp()`, `setLastApiCompletionTimestamp()`。

#### 计划与任务
- **`src/utils/plans.ts`**：
  - `getPlanSlugCache()` 用于懒生成并缓存 word slug；`switchSession()` 会在切换时清理 outgoing slug。

#### 团队与多代理
- **`src/utils/swarm/teamHelpers.ts`**：
  - `getSessionCreatedTeams()` 用于注册/注销/清理本会话创建的团队目录。

#### 慢操作与开发工具
- **`src/utils/slowOperations.ts`**：
  - `addSlowOperation()` 在 `jsonStringify`, `jsonParse`, `clone`, `cloneDeep`, `writeFileSync_DEPRECATED` 超过阈值时调用。
- **`src/ink/components/ScrollBox.tsx`**：
  - `markScrollActivity()` 在滚动事件触发时调用。
- **`src/components/Feedback.tsx`** / **`src/utils/log.ts`**：
  - `setLastAPIRequest()` / `getLastAPIRequest()` 用于 bug report 与 prompt dump。

#### CWD 管理
- **`src/utils/cwd.ts`**：
  - `getCwdState()`, `getOriginalCwd()` 与 `AsyncLocalStorage` 结合，支持并发 agent 的 CWD 覆盖。

---

## 5. 依赖与外部交互

### 5.1 直接导入（state.ts 的 import 列表）
| 依赖 | 用途 |
|------|------|
| `@anthropic-ai/sdk/resources/beta/messages/messages.mjs` | `BetaMessageStreamParams` 类型（`lastAPIRequest`）。 |
| `@opentelemetry/api` / `api-logs` / `sdk-logs` / `sdk-metrics` / `sdk-trace-base` | OTEL 类型定义（`Meter`, `LoggerProvider`, `MeterProvider`, `BasicTracerProvider`, `Attributes`, `MetricOptions`）。 |
| `fs` (`realpathSync`) | 启动时解析 cwd 符号链接。 |
| `process` (`cwd`) | 获取进程当前工作目录。 |
| `lodash-es/sumBy.js` | `getTotalInputTokens` 等按模型聚合统计。 |
| `src/entrypoints/agentSdkTypes.js` | `HookEvent`, `ModelUsage` 类型。 |
| `src/tools/AgentTool/agentColorManager.js` | `AgentColorName` 类型。 |
| `src/types/hooks.js` | `HookCallbackMatcher` 类型。 |
| `src/types/ids.js` | `SessionId` 类型。 |
| `src/utils/crypto.js` | `randomUUID()`（通过 `browser` 字段可在 browser-sdk 构建时替换为 browser 版本）。 |
| `src/utils/model/model.js` | `ModelSetting` 类型。 |
| `src/utils/model/modelStrings.js` | `ModelStrings` 类型。 |
| `src/utils/settings/constants.js` | `SettingSource` 类型。 |
| `src/utils/settings/settingsCache.js` | `resetSettingsCache()`（在 `setUseCoworkPlugins()` 时触发）。 |
| `src/utils/settings/types.js` | `PluginHookMatcher` 类型。 |
| `src/utils/signal.js` | `createSignal()` 用于 `sessionSwitched` 事件总线。 |

### 5.2 架构约束：bootstrap-isolation
代码中多次出现 `// eslint-disable-next-line custom-rules/bootstrap-isolation` 注释，说明存在一条自定义 ESLint 规则：
- **禁止** `src/bootstrap/state.ts` 导入以 `./` 或 `/` 开头的相对路径（即不能导入同目录或绝对路径的业务模块）。
- **允许** `src/...` 路径别名导入类型与工具函数。
- 目的：确保 `bootstrap` 是模块依赖图的**叶子节点**，任何业务逻辑变更都不会通过 bootstrap 反向引入循环依赖。

### 5.3 被调用方规模
通过 `grep` 统计，约有 **200+** 个 `src/` 下的文件直接导入 `src/bootstrap/state.js` 或其子路径，覆盖：
- 所有 `src/commands/`
- 所有 `src/components/`
- 所有 `src/hooks/`
- 所有 `src/screens/`
- 所有 `src/services/`
- 所有 `src/tools/`
- 大量 `src/utils/`

---

## 6. 风险、边界与改进建议

### 6.1 风险

#### R1. 全局可变单例的测试污染
- `STATE` 是模块级 `const`，在 Node.js 模块缓存机制下是真正的进程级单例。
- 虽然提供了 `resetStateForTests()`，但如果测试并行运行（如 Jest 的 `--workerThreads` 或同一进程内多测试文件），一个测试对状态的修改可能泄漏到另一个测试。
- **缓解**：目前测试框架似乎通过进程隔离（不同 worker）运行，但未来若引入同一进程内的并行测试，bootstrap 状态将成为首要瓶颈。

#### R2. 状态膨胀与可维护性
- 文件顶部和中间均有醒目注释：`"DO NOT ADD MORE STATE HERE"`、`"ALSO HERE - THINK THRICE BEFORE MODIFYING"`、`"AND ESPECIALLY HERE"`。
- 当前 `State` 类型已包含约 60+ 个字段，且持续增长（如最近的 `promptId`, `lastMainRequestId`, `pendingPostCompaction`）。
- 风险：字段语义重叠、命名冲突、setter 调用来源难以追踪。

#### R3. Scroll Drain 的模块级变量遗漏
- `scrollDraining` 与 `scrollDrainTimer` 是模块级变量，**不在 `STATE` 中**，因此 `resetStateForTests()` 不会重置它们。
- 注释声称 "no test-reset needed since the debounce timer self-clears"，但在快速连续调用 `markScrollActivity()` 的测试中，timer 可能残留并影响后续断言。

#### R4. `replBridgeActive` 疑似死代码
- 该字段仅在 `process.env.USER_TYPE === 'ant'` 时注入初始值 `false`。
- 全局搜索显示没有任何文件读取 `replBridgeActive`（仅 `state.ts` 自身定义）。
- 可能是历史遗留，建议清理以减少 ant 构建与外部构建的状态差异。

#### R5. `waitForScrollIdle` 的轮询开销
- 实现为 `while (scrollDraining) { await new Promise(r => setTimeout(r, SCROLL_DRAIN_IDLE_MS)) }`。
- 若在高并发场景下大量调用，可能堆积多个轮询 Promise。
- 目前调用点有限（主要是 `gitFilesystem.ts` 等后台任务），风险可控，但非最优。

### 6.2 边界

#### B1. 会话切换的原子性边界
- `switchSession()` 确实原子修改了 `sessionId` + `sessionProjectDir`，但**不保证**调用方在切换后立刻同步更新所有依赖这两个字段的缓存（如 `planSlugCache` 仅清理 outgoing entry，incoming 的 slug 需要后续懒生成）。
- 若调用方在 `switchSession()` 后、slug 生成前读取 `getPlanSlugCache()`，会得到 undefined 并触发重新生成，这是设计上的懒加载，但需调用方容忍。

#### B2. 成本状态恢复的时间漂移
- `setCostStateForRestore()` 通过 `STATE.startTime = Date.now() - lastDuration` 来让 `getTotalDuration()` 继续累加。
- 这意味着 `startTime` 在恢复后不再是真实启动时间，而是一个**合成值**。任何直接读取 `startTime` 的代码（目前无外部 getter）会得到错误语义。

#### B3. `sessionCronTasks` 的内存-only 限制
- `SessionCronTask` 定义在 `state.ts` 中（而非 `src/utils/cronTasks.ts`），注释明确说明这是为了保持 bootstrap 为 DAG 叶子。
- 但这也意味着 cron 任务的数据结构变更需要同时修改 `state.ts` 与消费端，增加了跨文件协调成本。

### 6.3 改进建议

#### S1. 引入结构化子状态命名空间
将 `State` 按领域拆分为嵌套对象（如 `state.cost`, `state.telemetry`, `state.session`, `state.model`）， getter/setter 也按命名空间分组。好处：
- 减少扁平命名冲突。
- `resetStateForTests()` 可以按领域局部重置。
- 新贡献者更容易找到合适的放置位置。

#### S2. 将 `scrollDraining` 纳入 `STATE` 或提供显式测试重置
虽然 timer 会自清除，但为了测试确定性，建议：
- 要么将 `scrollDraining` 移入 `STATE` 并由 `resetStateForTests()` 重置；
- 要么导出 `resetScrollDrainForTests()` 并在相关测试的 `beforeEach` 中调用。

#### S3. 清理 `replBridgeActive`
确认无引用后删除该字段及其条件展开逻辑，减少 ant/external 构建差异。

#### S4. 为 `waitForScrollIdle` 提供单一 Promise 复用
将轮询改为基于单一 `Promise` 的等待机制：
```ts
let scrollIdlePromise: Promise<void> | null = null
export function waitForScrollIdle(): Promise<void> {
  if (!scrollDraining) return Promise.resolve()
  scrollIdlePromise ??= new Promise(resolve => {
    const check = () => {
      if (!scrollDraining) { scrollIdlePromise = null; resolve() }
      else setTimeout(check, SCROLL_DRAIN_IDLE_MS)
    }
    check()
  })
  return scrollIdlePromise
}
```
避免多个并发调用各自轮询。

#### S5. 文档化新增字段的审批流程
鉴于 `"DO NOT ADD MORE STATE HERE"` 的警告已存在但字段仍在增长，建议在代码库中（如 `AGENTS.md` 或 PR 模板）明确：
- 新增 bootstrap 字段必须附带使用场景说明、调用方列表、测试覆盖计划。
- 优先评估是否可放入 React 状态树（`AppState`）、局部 `AsyncLocalStorage`、或文件级持久化存储。

#### S6. 考虑用 `AsyncLocalStorage` 替代部分全局状态
对于 `cwd`、`modelOverride` 等具有明显异步上下文作用域的状态，未来可考虑迁移到 `AsyncLocalStorage`，以支持真正的并发多会话/多代理运行，而不仅依赖全局单例。
