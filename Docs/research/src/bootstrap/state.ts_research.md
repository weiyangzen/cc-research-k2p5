# src/bootstrap/state.ts 深度研究文档

## 1. 场景与职责

### 1.1 核心定位

`src/bootstrap/state.ts` 是 Claude Code 的**全局状态管理模块**，承担着整个应用程序的单一事实来源（Single Source of Truth）职责。它是 bootstrap 阶段的 DAG（有向无环图）叶子节点，意味着它被设计为不依赖其他业务模块，但会被几乎所有其他模块依赖。

### 1.2 主要职责

| 职责领域 | 说明 |
|---------|------|
| **会话生命周期管理** | Session ID 生成、切换、父会话追踪、会话项目目录管理 |
| **成本与用量追踪** | API 调用成本、Token 使用量、工具执行时长、代码变更行数 |
| **模型配置状态** | 主循环模型覆盖、初始模型设置、SDK Betas 管理 |
| **交互状态管理** | 交互/非交互模式、客户端类型、最后交互时间 |
| **遥测与监控** | OpenTelemetry Meter/Logger/Tracer 状态、各类计数器 |
| **功能开关状态** | Kairos 模式、严格工具结果配对、用户消息 opt-in 等 |
| **会话级功能** | 计划模式转换、自动模式管理、Cron 任务、技能调用追踪 |
| **滚动性能优化** | 滚动事件节流控制（scroll draining）|
| **Prompt 缓存优化** | Beta Header 锁存器（避免频繁切换导致缓存失效）|

### 1.3 设计原则

文件顶部注释明确指出：
```typescript
// DO NOT ADD MORE STATE HERE - BE JUDICIOUS WITH GLOBAL STATE
```

这体现了两个核心设计原则：
1. **最小化全局状态** - 只有真正需要跨模块共享的状态才放在这里
2. **DAG 叶子节点** - 通过 `bootstrap-isolation` ESLint 规则强制保证该模块不引入业务模块依赖

---

## 2. 功能点目的

### 2.1 会话管理功能

#### Session ID 管理
- `getSessionId()` - 获取当前会话 ID
- `regenerateSessionId()` - 重新生成会话 ID（用于 `/clear` 等场景）
- `switchSession()` - 原子切换会话（支持跨项目恢复）
- `onSessionSwitch` - 会话切换事件订阅（用于并发会话 PID 文件同步）

#### 会话项目目录管理
- `getSessionProjectDir()` / `setSessionProjectDir()` - 管理会话的 `.jsonl` 文件所在目录
- 支持跨项目会话恢复（如 git worktree 场景）

### 2.2 成本追踪功能

#### 核心成本指标
- `totalCostUSD` - 累计 API 调用成本（美元）
- `totalAPIDuration` - API 调用总耗时（含重试）
- `totalAPIDurationWithoutRetries` - API 调用总耗时（不含重试）
- `totalToolDuration` - 工具执行总耗时

#### Token 用量追踪
- `modelUsage` - 按模型的详细用量统计（输入/输出/缓存读/缓存写/Web 搜索）
- `getTotalInputTokens()` / `getTotalOutputTokens()` - 聚合统计

#### 代码变更追踪
- `totalLinesAdded` / `totalLinesRemoved` - 累计代码变更行数

### 2.3 轮次（Turn）统计

用于单轮交互的性能分析：
- `turnHookDurationMs` / `turnHookCount` - Hook 执行统计
- `turnToolDurationMs` / `turnToolCount` - 工具执行统计  
- `turnClassifierDurationMs` / `turnClassifierCount` - 分类器执行统计

### 2.4 模型配置管理

- `mainLoopModelOverride` - 运行时模型覆盖（如 `/model` 命令）
- `initialMainLoopModel` - 启动时初始模型
- `sdkBetas` - SDK 提供的 Beta 功能列表

### 2.5 Prompt 缓存优化（Beta Header 锁存器）

为了避免频繁切换功能导致服务器端 Prompt 缓存失效，实现了"sticky-on"锁存机制：

- `afkModeHeaderLatched` - AFK 模式 Header 锁存
- `fastModeHeaderLatched` - 快速模式 Header 锁存
- `cacheEditingHeaderLatched` - 缓存编辑 Beta Header 锁存
- `thinkingClearLatched` - 思考清除锁存（>1h 未调用 API 时触发）

### 2.6 滚动性能优化

```typescript
let scrollDraining = false
const SCROLL_DRAIN_IDLE_MS = 150
```

- `markScrollActivity()` - 标记滚动事件发生
- `getIsScrollDraining()` - 检查是否处于滚动状态
- `waitForScrollIdle()` - 等待滚动空闲（用于昂贵操作节流）

### 2.7 技能调用追踪

```typescript
invokedSkills: Map<string, InvokedSkillInfo>
```

用于在 compaction（对话压缩）时保留技能上下文：
- `addInvokedSkill()` - 记录技能调用
- `getInvokedSkillsForAgent()` - 获取特定 Agent 的技能
- `clearInvokedSkills()` - 清理技能记录（支持保留特定 Agent）

### 2.8 慢操作追踪（Dev Bar）

```typescript
slowOperations: Array<{ operation: string; durationMs: number; timestamp: number }>
```

仅 `USER_TYPE === 'ant'` 时启用，用于开发者工具栏显示慢操作。

---

## 3. 具体技术实现

### 3.1 核心数据结构

```typescript
type State = {
  // 目录与路径
  originalCwd: string           // 启动时工作目录（解析 symlinks 后）
  projectRoot: string           // 稳定的项目根目录（不受 EnterWorktreeTool 影响）
  cwd: string                   // 当前工作目录（可动态变更）
  sessionProjectDir: string | null  // 会话 JSONL 文件所在目录

  // 成本与性能指标
  totalCostUSD: number
  totalAPIDuration: number
  totalAPIDurationWithoutRetries: number
  totalToolDuration: number
  turnHookDurationMs: number
  turnToolDurationMs: number
  turnClassifierDurationMs: number
  turnToolCount: number
  turnHookCount: number
  turnClassifierCount: number
  startTime: number
  lastInteractionTime: number
  totalLinesAdded: number
  totalLinesRemoved: number
  hasUnknownModelCost: boolean

  // 模型配置
  modelUsage: { [modelName: string]: ModelUsage }
  mainLoopModelOverride: ModelSetting | undefined
  initialMainLoopModel: ModelSetting
  modelStrings: ModelStrings | null

  // 功能开关
  isInteractive: boolean
  kairosActive: boolean
  strictToolResultPairing: boolean
  sdkAgentProgressSummariesEnabled: boolean
  userMsgOptIn: boolean

  // 客户端与会话元数据
  clientType: string
  sessionSource: string | undefined
  questionPreviewFormat: 'markdown' | 'html' | undefined
  sessionId: SessionId
  parentSessionId: SessionId | undefined

  // 设置来源控制
  allowedSettingSources: SettingSource[]
  flagSettingsPath: string | undefined
  flagSettingsInline: Record<string, unknown> | null

  // 认证令牌
  sessionIngressToken: string | null | undefined
  oauthTokenFromFd: string | null | undefined
  apiKeyFromFd: string | null | undefined

  // OpenTelemetry 遥测
  meter: Meter | null
  sessionCounter: AttributedCounter | null
  locCounter: AttributedCounter | null
  prCounter: AttributedCounter | null
  commitCounter: AttributedCounter | null
  costCounter: AttributedCounter | null
  tokenCounter: AttributedCounter | null
  codeEditToolDecisionCounter: AttributedCounter | null
  activeTimeCounter: AttributedCounter | null
  statsStore: { observe(name: string, value: number): void } | null
  loggerProvider: LoggerProvider | null
  eventLogger: ReturnType<typeof logs.getLogger> | null
  meterProvider: MeterProvider | null
  tracerProvider: BasicTracerProvider | null

  // Agent 颜色管理
  agentColorMap: Map<string, AgentColorName>
  agentColorIndex: number

  // API 请求追踪
  lastAPIRequest: Omit<BetaMessageStreamParams, 'messages'> | null
  lastAPIRequestMessages: BetaMessageStreamParams['messages'] | null
  lastClassifierRequests: unknown[] | null

  // CLAUDE.md 缓存
  cachedClaudeMdContent: string | null

  // 内存错误日志
  inMemoryErrorLog: Array<{ error: string; timestamp: string }>

  // 插件与扩展
  inlinePlugins: Array<string>
  chromeFlagOverride: boolean | undefined
  useCoworkPlugins: boolean

  // 权限与会话控制
  sessionBypassPermissionsMode: boolean
  scheduledTasksEnabled: boolean
  sessionCronTasks: SessionCronTask[]
  sessionCreatedTeams: Set<string>
  sessionTrustAccepted: boolean
  sessionPersistenceDisabled: boolean

  // 模式转换追踪
  hasExitedPlanMode: boolean
  needsPlanModeExitAttachment: boolean
  needsAutoModeExitAttachment: boolean
  lspRecommendationShownThisSession: boolean

  // SDK 状态
  initJsonSchema: Record<string, unknown> | null
  registeredHooks: Partial<Record<HookEvent, RegisteredHookMatcher[]>> | null

  // 计划与传送
  planSlugCache: Map<string, string>
  teleportedSessionInfo: {
    isTeleported: boolean
    hasLoggedFirstMessage: boolean
    sessionId: string | null
  } | null

  // 技能调用
  invokedSkills: Map<string, InvokedSkillInfo>

  // 慢操作追踪
  slowOperations: Array<{
    operation: string
    durationMs: number
    timestamp: number
  }>

  // SDK Betas
  sdkBetas: string[] | undefined

  // Agent 类型与模式
  mainThreadAgentType: string | undefined
  isRemoteMode: boolean
  directConnectServerUrl: string | undefined

  // 系统提示缓存
  systemPromptSectionCache: Map<string, string | null>
  lastEmittedDate: string | null

  // CLAUDE.md 加载
  additionalDirectoriesForClaudeMd: string[]

  // Channel 通知
  allowedChannels: ChannelEntry[]
  hasDevChannels: boolean

  // Prompt 缓存优化
  promptCache1hAllowlist: string[] | null
  promptCache1hEligible: boolean | null
  afkModeHeaderLatched: boolean | null
  fastModeHeaderLatched: boolean | null
  cacheEditingHeaderLatched: boolean | null
  thinkingClearLatched: boolean | null

  // Prompt 追踪
  promptId: string | null
  lastMainRequestId: string | undefined
  lastApiCompletionTimestamp: number | null
  pendingPostCompaction: boolean
}
```

### 3.2 关键流程实现

#### 3.2.1 状态初始化流程

```typescript
function getInitialState(): State {
  // 1. 解析并规范化当前工作目录
  let resolvedCwd = ''
  if (typeof process !== 'undefined' && typeof process.cwd === 'function') {
    const rawCwd = cwd()
    try {
      resolvedCwd = realpathSync(rawCwd).normalize('NFC')
    } catch {
      // CloudStorage 挂载点可能抛出 EPERM
      resolvedCwd = rawCwd.normalize('NFC')
    }
  }

  // 2. 构建初始状态对象
  return {
    originalCwd: resolvedCwd,
    projectRoot: resolvedCwd,
    // ... 其他字段初始值
    sessionId: randomUUID() as SessionId,
    // ...
  }
}

const STATE: State = getInitialState()
```

#### 3.2.2 会话切换原子操作

```typescript
export function switchSession(
  sessionId: SessionId,
  projectDir: string | null = null,
): void {
  // 1. 清理旧会话的计划 slug 缓存
  STATE.planSlugCache.delete(STATE.sessionId)
  
  // 2. 原子更新会话 ID 和项目目录
  STATE.sessionId = sessionId
  STATE.sessionProjectDir = projectDir
  
  // 3. 触发会话切换事件
  sessionSwitched.emit(sessionId)
}
```

#### 3.2.3 交互时间更新优化

为了避免每按键都调用 `Date.now()`，实现了延迟刷新机制：

```typescript
let interactionTimeDirty = false

export function updateLastInteractionTime(immediate?: boolean): void {
  if (immediate) {
    flushInteractionTime_inner()
  } else {
    interactionTimeDirty = true  // 标记脏数据
  }
}

export function flushInteractionTime(): void {
  if (interactionTimeDirty) {
    flushInteractionTime_inner()
  }
}

function flushInteractionTime_inner(): void {
  STATE.lastInteractionTime = Date.now()
  interactionTimeDirty = false
}
```

`flushInteractionTime` 在 Ink 渲染周期前调用，批量处理多次交互。

#### 3.2.4 Token 预算追踪

用于实现输出 Token 限制和续写功能：

```typescript
let outputTokensAtTurnStart = 0
let currentTurnTokenBudget: number | null = null
let budgetContinuationCount = 0

export function snapshotOutputTokensForTurn(budget: number | null): void {
  outputTokensAtTurnStart = getTotalOutputTokens()
  currentTurnTokenBudget = budget
  budgetContinuationCount = 0
}

export function getTurnOutputTokens(): number {
  return getTotalOutputTokens() - outputTokensAtTurnStart
}
```

### 3.3 类型定义与协议

#### 3.3.1 ChannelEntry 类型

```typescript
export type ChannelEntry =
  | { kind: 'plugin'; name: string; marketplace: string; dev?: boolean }
  | { kind: 'server'; name: string; dev?: boolean }
```

用于 `--channels` 标志的通道服务器白名单，区分插件和原生服务器两种类型。

#### 3.3.2 SessionCronTask 类型

```typescript
export type SessionCronTask = {
  id: string
  cron: string
  prompt: string
  createdAt: number
  recurring?: boolean
  agentId?: string  // 由队友创建时指定
}
```

会话级 Cron 任务（`durable: false`），进程结束时自动清理。

#### 3.3.3 InvokedSkillInfo 类型

```typescript
export type InvokedSkillInfo = {
  skillName: string
  skillPath: string
  content: string
  invokedAt: number
  agentId: string | null
}
```

技能调用的复合键为 `${agentId ?? ''}:${skillName}`，防止跨 Agent 覆盖。

---

## 4. 关键代码路径与文件引用

### 4.1 核心调用方统计

| 调用模块 | 主要用途 |
|---------|---------|
| `src/main.tsx` | 启动初始化、CLI 参数处理、会话切换 |
| `src/entrypoints/init.ts` | 遥测初始化、OpenTelemetry 设置 |
| `src/cost-tracker.ts` | 成本计算与状态持久化 |
| `src/screens/REPL.tsx` | 交互轮次统计、Token 预算管理 |
| `src/query.ts` | Prompt ID 管理、API 调用追踪 |
| `src/utils/telemetry/instrumentation.ts` | 遥测计数器初始化 |
| `src/utils/gracefulShutdown.ts` | 优雅关闭、会话持久化检查 |
| `src/utils/sessionStorage.ts` | 会话 ID、原始工作目录 |
| `src/utils/permissions/*.ts` | 权限模式、远程模式检查 |
| `src/tools/*` | 工具执行状态、技能调用 |
| `src/hooks/*.tsx` | 各种功能开关状态 |
| `src/components/*.tsx` | UI 状态（远程模式、Kairos 等）|

### 4.2 关键代码路径

#### 路径 1: 启动初始化
```
main.tsx (parse CLI args)
  → setOriginalCwd(), setProjectRoot(), setIsInteractive()
  → switchSession() [if --resume]
  → init() [entrypoints/init.ts]
    → setMeter() [初始化遥测计数器]
```

#### 路径 2: API 调用成本追踪
```
query.ts (API 调用)
  → addToTotalSessionCost() [cost-tracker.ts]
    → addToTotalCostState() [bootstrap/state.ts]
    → getCostCounter()?.add() [遥测上报]
```

#### 路径 3: 会话切换
```
ResumeConversation.tsx / main.tsx
  → switchSession(sessionId, projectDir)
    → STATE.planSlugCache.delete() [清理旧缓存]
    → STATE.sessionId = sessionId [原子更新]
    → STATE.sessionProjectDir = projectDir
    → sessionSwitched.emit() [通知监听者]
      → concurrentSessions.ts [更新 PID 文件]
```

#### 路径 4: 滚动节流
```
ScrollBox.tsx (scrollBy/scrollTo)
  → markScrollActivity()
    → scrollDraining = true
    → setTimeout(..., SCROLL_DRAIN_IDLE_MS) [150ms 后清除]

Background intervals
  → getIsScrollDraining()
    → true: skip work
    → false: continue work
```

#### 路径 5: Prompt 缓存 Header 锁存
```
services/api/claude.ts (API 请求构建)
  → getAfkModeHeaderLatched() / getFastModeHeaderLatched()
  → 如果为 null: 评估条件并设置
  → 一旦设为 true: 保持 true 整个会话
```

### 4.3 测试专用接口

```typescript
// 仅测试使用
export function resetStateForTests(): void {
  if (process.env.NODE_ENV !== 'test') {
    throw new Error('resetStateForTests can only be called in tests')
  }
  // 重置所有状态到初始值
}

export function resetCostState(): void  // 重置成本统计
export function resetModelStringsForTestingOnly(): void  // 重置模型字符串
```

---

## 5. 依赖与外部交互

### 5.1 导入依赖

| 依赖类型 | 模块 | 用途 |
|---------|------|------|
| 外部 SDK | `@anthropic-ai/sdk` | API 请求类型定义 |
| 外部 SDK | `@opentelemetry/api` | 遥测属性与指标选项 |
| 外部 SDK | `@opentelemetry/sdk-*` | Logger/Meter/Tracer Provider 类型 |
| Node.js 内置 | `fs` | realpathSync |
| Node.js 内置 | `process` | cwd() |
| 内部工具 | `lodash-es/sumBy` | Token 统计聚合 |
| 内部模块 | `src/utils/signal.ts` | 信号创建（sessionSwitched）|
| 内部模块 | `src/utils/crypto.js` | randomUUID |
| 内部类型 | `src/types/ids.ts` | SessionId 品牌类型 |
| 内部类型 | `src/types/hooks.ts` | HookCallbackMatcher |
| 内部类型 | `src/entrypoints/agentSdkTypes.ts` | ModelUsage, HookEvent |
| 内部类型 | `src/utils/settings/types.ts` | PluginHookMatcher |
| 内部类型 | `src/utils/model/model.ts` | ModelSetting |
| 内部类型 | `src/utils/model/modelStrings.ts` | ModelStrings |
| 内部类型 | `src/utils/settings/constants.ts` | SettingSource |
| 内部类型 | `src/tools/AgentTool/agentColorManager.ts` | AgentColorName |

### 5.2 被依赖分析

该模块被 **200+** 个文件直接导入，主要分为：

1. **入口与启动** (3 个): `main.tsx`, `entrypoints/init.ts`, `setup.ts`
2. **命令实现** (20+ 个): `commands/*`, `tools/*`
3. **UI 组件** (30+ 个): `components/*`, `screens/*`
4. **服务层** (40+ 个): `services/*`, `utils/*`
5. **Hooks** (25+ 个): `hooks/*`

### 5.3 循环依赖规避

通过以下设计避免循环依赖：

1. **DAG 叶子节点**: 只导入类型定义和基础工具函数
2. **信号模式**: 使用 `createSignal()` 而非直接回调，避免反向依赖
3. **延迟导入**: 部分模块使用动态 `import()` 避免静态循环
4. **类型分离**: 类型定义放在 `src/types/` 和 `src/entrypoints/`

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 全局状态膨胀
- **症状**: State 类型已包含 70+ 个字段
- **影响**: 维护困难，测试覆盖不全
- **缓解**: 文件顶部有明确注释警告，ESLint 规则限制新增

#### 风险 2: 模块级变量在测试中的污染
- **症状**: `scrollDraining`, `scrollDrainTimer` 等模块级变量不在 STATE 中
- **影响**: 测试间可能相互影响
- **缓解**: 注释说明这些是"ephemeral hot-path flag, no test-reset needed"

#### 风险 3: 会话切换事件丢失
- **症状**: `onSessionSwitch` 使用信号模式，如果监听者注册前切换会丢失事件
- **影响**: 并发会话 PID 文件可能不同步
- **缓解**: `concurrentSessions.ts` 在启动时立即注册

#### 风险 4: Prompt 缓存锁存器过期策略
- **症状**: `thinkingClearLatched` 一旦触发保持 true，但新缓存 warmed 后可能不需要
- **影响**: 可能错过优化机会
- **缓解**: 设计如此，避免频繁切换导致缓存抖动

### 6.2 边界情况

| 边界情况 | 处理逻辑 |
|---------|---------|
| CloudStorage EPERM | `realpathSync` 失败时回退到 `rawCwd.normalize('NFC')` |
| 测试环境重置 | `resetStateForTests()` 检查 `NODE_ENV` |
| 空数组引用稳定 | `getSlowOperations()` 返回 `EMPTY_SLOW_OPERATIONS` 避免 React 重渲染 |
| 会话 ID 格式 | 使用品牌类型 `SessionId` 防止与 `AgentId` 混淆 |
| 跨项目恢复 | `sessionProjectDir` 为 `null` 时从 `originalCwd` 派生 |

### 6.3 改进建议

#### 建议 1: 状态分层拆分
将 State 按生命周期分层：
```typescript
// 启动时确定，永不改变
interface BootstrapState { originalCwd, projectRoot, sessionId, ... }

// 会话级，切换时重置
interface SessionState { modelUsage, totalCostUSD, ... }

// 轮次级，每轮重置
interface TurnState { turnToolDurationMs, turnHookCount, ... }
```

#### 建议 2: 引入状态持久化抽象
当前成本状态持久化逻辑散落在 `cost-tracker.ts` 和 `sessionStorage.ts`，建议：
```typescript
interface StatePersister<T> {
  save(state: T): void
  load(): T | undefined
  clear(): void
}
```

#### 建议 3: 类型安全的设置源
当前 `SettingSource` 是字符串联合类型，建议改为：
```typescript
const SETTING_SOURCES = ['userSettings', 'projectSettings', ...] as const
type SettingSource = typeof SETTING_SOURCES[number]
```
（已实现，但可进一步使用 `satisfies` 确保运行时与编译时一致）

#### 建议 4: 遥测计数器懒加载
当前 `setMeter` 在 `init.ts` 中调用，如果遥测禁用仍创建计数器，建议：
```typescript
// 使用 Proxy 模式延迟创建
costCounter: new Proxy({} as AttributedCounter, {
  get(target, prop) {
    if (!STATE.meter) return () => {}
    return STATE.costCounter?.[prop]
  }
})
```

#### 建议 5: 文档化字段生命周期
为每个 State 字段添加 JSDoc 说明：
```typescript
type State = {
  /** 
   * 稳定的项目根目录
   * @set 启动时（--worktree 标志）
   * @update 永不（EnterWorktreeTool 不应修改）
   * @use 项目身份（历史、技能、会话）
   */
  projectRoot: string
}
```

---

## 7. 附录

### 7.1 文件统计

- **总行数**: ~1758 行
- **导出函数**: ~120 个
- **类型定义**: 8 个（State, ChannelEntry, AttributedCounter, SessionCronTask, InvokedSkillInfo, 等）

### 7.2 相关文件

| 文件 | 关系 |
|------|------|
| `src/utils/signal.ts` | 信号创建工具 |
| `src/types/ids.ts` | SessionId/AgentId 品牌类型 |
| `src/cost-tracker.ts` | 成本计算与状态持久化 |
| `src/entrypoints/init.ts` | 遥测初始化 |
| `src/utils/settings/constants.ts` | SettingSource 定义 |
| `src/utils/concurrentSessions.ts` | 会话切换监听 |

### 7.3  ESLint 规则

```typescript
// eslint-disable-next-line custom-rules/bootstrap-isolation
import { randomUUID } from 'src/utils/crypto.js'
```

`bootstrap-isolation` 规则禁止 bootstrap 模块导入业务模块，但允许：
1. 类型导入
2. 其他 bootstrap 模块
3. 工具函数（需显式 disable 并说明原因）
