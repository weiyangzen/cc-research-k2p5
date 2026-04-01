# src/state 目录深度研究文档

## 1. 场景与职责

`src/state` 目录是 Claude Code CLI 应用程序的核心状态管理层，负责：

1. **全局状态管理**：提供整个应用程序的单一状态源（Single Source of Truth），管理从用户设置、任务状态到权限上下文的全部应用数据。

2. **React 集成**：通过自定义的 Store 实现与 React 的 `useSyncExternalStore` 集成，提供高性能的状态订阅机制，避免不必要的重渲染。

3. **跨组件通信**：作为组件树中不同层级间的状态共享机制，替代 prop drilling。

4. **状态持久化协调**：协调设置变更的持久化、全局配置的保存，以及会话状态的恢复。

5. **队友视图管理**：处理多代理（multi-agent）场景下的视图切换、任务保留和消息路由。

6. **权限模式同步**：作为权限模式变更的单一出口，确保所有模式变更都能同步到外部系统（CCR/SDK）。

### 使用场景

- **交互式会话**：在 REPL 模式下管理实时状态更新
- **后台任务跟踪**：监控本地代理、远程代理、shell 任务等的执行状态
- **权限决策**：管理工具权限上下文和权限模式切换
- **多代理协调**：在团队（swarm）模式下协调多个代理的状态

---

## 2. 功能点目的

### 2.1 AppStateStore.ts - 状态定义与默认值

**目的**：定义完整的应用程序状态类型和初始状态。

**核心状态域**：

| 状态域 | 用途 |
|--------|------|
| `settings` | 用户设置（模型、主题、权限规则等） |
| `tasks` | 所有后台任务的状态映射表 |
| `toolPermissionContext` | 工具权限上下文（允许/拒绝列表、模式） |
| `mcp` | MCP 服务器连接、工具、命令、资源 |
| `plugins` | 插件系统状态（启用/禁用、错误、安装状态） |
| `speculation` | 推测执行状态（用于提示建议） |
| `teamContext` | 团队/群组成员身份和队友信息 |
| `viewingAgentTaskId` | 当前正在查看的队友任务 ID |
| `expandedView` | 扩展视图模式（tasks/teammates/none） |
| `replBridge*` | 远程控制桥接状态 |
| `computerUseMcpState` | 计算机使用 MCP 会话状态 |

**关键类型定义**：
- `AppState`: 完整应用状态类型（使用 `DeepImmutable` 确保不可变性）
- `AppStateStore`: Store 实例类型
- `SpeculationState`: 推测执行的复杂状态机
- `CompletionBoundary`: 完成边界标记（用于推测执行）

### 2.2 store.ts - 轻量级 Store 实现

**目的**：提供一个零依赖、轻量级的状态管理 Store。

**设计特点**：
- 使用 `Object.is` 进行状态变更检测（严格相等）
- 支持变更回调（`onChange`）
- 订阅/取消订阅模式
- 函数式状态更新（`(prev) => next`）

**与 React 的关系**：
虽然使用 React 的 `useSyncExternalStore`，但 Store 本身是框架无关的，可以在非 React 代码中直接使用。

### 2.3 AppState.tsx - React 集成层

**目的**：将 Store 与 React 组件树集成。

**提供的 Hooks**：

| Hook | 用途 |
|------|------|
| `useAppState(selector)` | 订阅状态的特定部分，仅当选择器返回值变化时重渲染 |
| `useSetAppState()` | 获取 `setState` 函数，用于更新状态（不触发重渲染） |
| `useAppStateStore()` | 获取完整 Store 实例（用于传递 getState/setState） |
| `useAppStateMaybeOutsideOfProvider()` | 安全版本，在 Provider 外返回 `undefined` |

**组件**：
- `AppStateProvider`: 根组件包装器，初始化 Store 并提供上下文

**副作用管理**：
- 挂载时检查并禁用 bypass 权限模式（如果远程设置已加载）
- 集成设置变更监听（`useSettingsChange`）
- 提供 VoiceProvider 和 MailboxProvider

### 2.4 onChangeAppState.ts - 状态变更副作用

**目的**：集中处理状态变更的副作用，作为状态变更的"单一出口"。

**处理的状态变更**：

1. **权限模式同步**：
   - 检测 `toolPermissionContext.mode` 变更
   - 同步到 CCR（`notifySessionMetadataChanged`）
   - 同步到 SDK（`notifyPermissionModeChanged`）
   - 处理 Ultraplan 模式的特殊逻辑

2. **模型设置持久化**：
   - 当 `mainLoopModel` 变为 `null` 时，从设置中移除
   - 当设置为新值时，保存到用户设置

3. **视图状态持久化**：
   - `expandedView` 变更保存为 `showExpandedTodos` 和 `showSpinnerTree`

4. **详细模式持久化**：
   - `verbose` 变更保存到全局配置

5. **Tmux 面板可见性**：
   - `tungstenPanelVisible` 变更保存（ant-only）

6. **认证缓存清除**：
   - 设置变更时清除 API Key、AWS、GCP 凭证缓存
   - 重新应用环境变量

### 2.5 selectors.ts - 派生状态选择器

**目的**：提供纯函数用于从 AppState 中提取和派生计算状态。

**选择器**：

| 选择器 | 功能 |
|--------|------|
| `getViewedTeammateTask()` | 获取当前正在查看的队友任务 |
| `getActiveAgentForInput()` | 确定用户输入应该路由到哪个代理 |

**返回类型**：
- `ActiveAgentForInput`: 判别式联合类型，支持类型安全的输入路由
  - `{ type: 'leader' }`: 输入给领导者
  - `{ type: 'viewed', task }`: 输入给正在查看的队友
  - `{ type: 'named_agent', task }`: 输入给指定的本地代理

### 2.6 teammateViewHelpers.ts - 队友视图辅助函数

**目的**：管理队友视图的进入、退出和任务生命周期。

**核心函数**：

| 函数 | 功能 |
|------|------|
| `enterTeammateView(taskId, setAppState)` | 进入队友视图，设置 `retain: true` 阻止驱逐 |
| `exitTeammateView(setAppState)` | 退出队友视图，释放任务资源 |
| `stopOrDismissAgent(taskId, setAppState)` | 停止运行中的代理或关闭已完成的代理 |

**任务保留机制**：
- `retain: true`: 阻止任务被驱逐，启用流式追加，触发磁盘引导
- `evictAfter`: 终端状态任务的延迟驱逐时间戳
- `diskLoaded`: 标记磁盘引导是否完成

---

## 3. 具体技术实现

### 3.1 状态更新流程

```
用户操作 / 系统事件
       ↓
调用 setAppState((prev) => next)
       ↓
Store 检测变更 (Object.is)
       ↓
触发 onChange 回调
       ↓
通知所有订阅者
       ↓
React 组件重渲染（通过 useSyncExternalStore）
```

### 3.2 性能优化策略

**1. 细粒度订阅**：
```typescript
// 好的做法：只订阅需要的字段
const verbose = useAppState(s => s.verbose)
const model = useAppState(s => s.mainLoopModel)

// 避免：返回新对象会导致每次都比较为不相等
const { verbose, model } = useAppState(s => ({ verbose: s.verbose, model: s.model }))
```

**2. 选择器稳定性**：
选择器函数在每次渲染时保持稳定引用，配合 React Compiler 的缓存机制。

**3. 批量更新**：
所有状态更新通过函数式更新合并，避免中间状态导致的多次渲染。

### 3.3 权限模式同步机制

```typescript
// onChangeAppState.ts 中的权限模式同步
const prevMode = oldState.toolPermissionContext.mode
const newMode = newState.toolPermissionContext.mode
if (prevMode !== newMode) {
  const prevExternal = toExternalPermissionMode(prevMode)
  const newExternal = toExternalPermissionMode(newMode)
  if (prevExternal !== newExternal) {
    notifySessionMetadataChanged({
      permission_mode: newExternal,
      is_ultraplan_mode: isUltraplan,
    })
  }
  notifyPermissionModeChanged(newMode)
}
```

**关键设计**：
- 所有权限模式变更都通过 `setAppState` 进行
- `onChangeAppState` 作为单一出口确保同步
- 区分内部模式（如 `auto`）和外部模式（CCR 可见的）

### 3.4 队友视图状态机

```
                    enterTeammateView
   ┌─────────────────────────────────────────────────┐
   │                                                 ↓
┌──────┐    exitTeammateView    ┌──────────────┐   ┌─────────────┐
│ 空闲  │ ←──────────────────────│ 查看队友视图  │←──│ 选择队友模式  │
└──────┘                          └──────────────┘   └─────────────┘
                                     │
                                     │ 队友终止/错误
                                     ↓
                              ┌──────────────┐
                              │ 自动退出视图  │
                              │(useTeammateViewAutoExit)
                              └──────────────┘
```

### 3.5 任务保留与驱逐

```typescript
// 进入视图时保留任务
if (needsRetain) {
  tasks[taskId] = { ...task, retain: true, evictAfter: undefined }
}

// 退出视图时释放任务
function release(task: LocalAgentTaskState): LocalAgentTaskState {
  return {
    ...task,
    retain: false,
    messages: undefined,  // 清除消息释放内存
    diskLoaded: false,
    evictAfter: isTerminalTaskStatus(task.status)
      ? Date.now() + PANEL_GRACE_MS  // 终端状态设置延迟驱逐
      : undefined,
  }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `src/state/AppStateStore.ts` | 状态类型定义和初始值 | `AppState`, `AppStateStore`, `getDefaultAppState()` |
| `src/state/store.ts` | Store 实现 | `Store<T>`, `createStore()` |
| `src/state/AppState.tsx` | React 集成 | `AppStateProvider`, `useAppState`, `useSetAppState` |
| `src/state/onChangeAppState.ts` | 变更副作用 | `onChangeAppState()` |
| `src/state/selectors.ts` | 派生状态选择器 | `getViewedTeammateTask`, `getActiveAgentForInput` |
| `src/state/teammateViewHelpers.ts` | 队友视图管理 | `enterTeammateView`, `exitTeammateView` |

### 4.2 主要调用方

**初始化路径**：
```
src/main.tsx
  → createStore(initialState, onChangeAppState)
  → AppStateProvider
```

**组件使用**（高频调用）：
```
src/components/PromptInput/PromptInput.tsx
  → useAppState, useSetAppState
  → getActiveAgentForInput (from selectors.ts)
  → enterTeammateView, exitTeammateView (from teammateViewHelpers.ts)

src/components/tasks/BackgroundTasksDialog.tsx
  → useAppState(s => s.tasks)
  → enterTeammateView, exitTeammateView

src/components/Spinner.tsx
  → getViewedTeammateTask
```

**Hook 使用**：
```
src/hooks/useTeammateViewAutoExit.ts
  → useAppState, useSetAppState
  → exitTeammateView

src/hooks/useCancelRequest.ts
  → stopOrDismissAgent
```

**工具函数使用**：
```
src/utils/attachments.ts
  → getViewedTeammateTask

src/utils/settings/applySettingsChange.ts
  → AppState 类型, setAppState 回调
```

### 4.3 数据流图

```
┌─────────────────────────────────────────────────────────────────┐
│                         AppStateStore                            │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │   settings  │  │    tasks    │  │  toolPermissionContext  │  │
│  └─────────────┘  └─────────────┘  └─────────────────────────┘  │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │    mcp      │  │   plugins   │  │      speculation        │  │
│  └─────────────┘  └─────────────┘  └─────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     createStore(initialState)                    │
│                         (store.ts)                               │
└─────────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│   AppState.tsx  │ │onChangeAppState │ │   直接访问      │
│  (React 集成)   │ │   (副作用)      │ │ (非 React 代码) │
└─────────────────┘ └─────────────────┘ └─────────────────┘
        │                   │                   │
        ▼                   ▼                   ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│  useAppState    │ │  持久化到磁盘   │ │  Task.ts 等    │
│  useSetAppState │ │  同步到 CCR    │ │               │
└─────────────────┘ └─────────────────┘ └─────────────────┘
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖（被 src/state 依赖）

| 模块 | 用途 |
|------|------|
| `src/utils/settings/settings.ts` | 获取初始设置 |
| `src/utils/permissions/permissionSetup.ts` | 权限上下文初始化 |
| `src/utils/teammate.ts` | 检测队友模式和 plan_mode_required |
| `src/utils/config.ts` | 全局配置读写 |
| `src/utils/sessionState.ts` | 会话元数据同步 |
| `src/context/mailbox.tsx` | 邮箱上下文提供 |
| `src/context/voice.tsx` | 语音模式上下文（条件编译） |

### 5.2 外部依赖（依赖 src/state）

**核心调用方**：

| 模块 | 使用方式 |
|------|----------|
| `src/main.tsx` | 创建 Store，传递给 AppStateProvider |
| `src/components/App.tsx` | 根组件，包装 AppStateProvider |
| `src/screens/REPL.tsx` | 重度使用 useAppState/useSetAppState |
| `src/Task.ts` | AppState 类型定义，SetAppState 类型 |

**组件层**：
- `src/components/PromptInput/*.tsx`
- `src/components/tasks/*.tsx`
- `src/components/permissions/**/*.tsx`
- `src/components/Spinner.tsx`

**Hooks 层**：
- `src/hooks/useTeammateViewAutoExit.ts`
- `src/hooks/useCancelRequest.ts`
- `src/hooks/useBackgroundTaskNavigation.ts`
- `src/hooks/useSettings.ts`

**工具层**：
- `src/utils/settings/applySettingsChange.ts`
- `src/utils/attachments.ts`
- `src/utils/hooks/sessionHooks.ts`

### 5.3 循环依赖处理

**问题**：`teammate.ts` ↔ `AppState.tsx` 循环依赖

**解决方案**：
```typescript
// AppStateStore.ts 中使用延迟 require
const teammateUtils = require('../utils/teammate.js') as typeof import('../utils/teammate.js')
```

**问题**：`teammateViewHelpers.ts` ↔ `LocalAgentTask.tsx` 循环依赖

**解决方案**：
```typescript
// teammateViewHelpers.ts 中内联类型检查
function isLocalAgent(task: unknown): task is LocalAgentTaskState {
  return typeof task === 'object' && task !== null && 'type' in task && task.type === 'local_agent'
}
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

**1. 状态体积过大**：
- `AppState` 包含大量嵌套对象（messages、tasks、settings）
- 任何深层变更都可能导致大量组件重渲染
- **缓解**：`useAppState` 的选择器模式确保只订阅需要的部分

**2. 类型安全边界**：
- `tasks` 映射表使用 `TaskState` 联合类型
- 运行时类型检查依赖自定义守卫函数（`isLocalAgentTask` 等）
- **风险**：类型守卫与类型定义不同步可能导致运行时错误

**3. 副作用集中化风险**：
- `onChangeAppState` 成为所有状态变更副作用的瓶颈
- 新增副作用需要修改此文件，可能引入回归

**4. 队友视图复杂性**：
- `viewingAgentTaskId`、`retain`、`evictAfter` 三个字段协同工作
- 状态不一致可能导致视图卡住或任务意外驱逐

### 6.2 边界情况

**1. 嵌套 Provider**：
```typescript
// AppState.tsx 中明确禁止嵌套
if (hasAppStateContext) {
  throw new Error("AppStateProvider can not be nested within another AppStateProvider")
}
```

**2. Provider 外使用**：
```typescript
// useAppStateMaybeOutsideOfProvider 处理此边界
export function useAppStateMaybeOutsideOfProvider(selector) {
  const store = useContext(AppStoreContext)
  return useSyncExternalStore(
    store ? store.subscribe : NOOP_SUBSCRIBE,
    () => store ? selector(store.getState()) : undefined
  )
}
```

**3. 推测执行取消**：
- 推测执行状态包含可变的 `messagesRef` 和 `writtenPathsRef`
- 这些是有意为之的可变引用，用于避免每次消息都进行数组展开

### 6.3 改进建议

**1. 状态分片（State Slicing）**：
```typescript
// 建议：将大型状态域拆分为独立的 Store
const useTaskStore = create<TaskState>()(...)
const useSettingsStore = create<SettingsState>()(...)
// 保持 AppState 作为组合层
```

**2. 持久化层抽象**：
```typescript
// 建议：将持久化逻辑从 onChangeAppState 中提取
interface StatePersistence {
  shouldPersist(change: StateChange): boolean
  persist(state: AppState): Promise<void>
}
```

**3. 选择器组合**：
```typescript
// 建议：使用 reselect 风格的选择器组合
const selectViewedTask = createSelector(
  [selectTasks, selectViewingAgentTaskId],
  (tasks, taskId) => taskId ? tasks[taskId] : undefined
)
```

**4. 类型安全改进**：
```typescript
// 建议：使用 branded types 替代原始 string 类型的 ID
type TaskId = string & { __brand: 'TaskId' }
type AgentId = string & { __brand: 'AgentId' }
```

**5. 测试覆盖**：
- 当前缺乏针对状态管理的单元测试
- 建议添加：
  - Store 的订阅/取消订阅测试
  - 选择器的输入输出测试
  - `onChangeAppState` 副作用的 mock 测试

### 6.4 技术债务

1. **TODO 注释追踪**：
   - `AppState.tsx:23`: 移除向后兼容的重新导出
   - `AppStateStore.ts`: 考虑使用 `DeepReadonly` 工具类型

2. **条件编译复杂性**：
   - 多处使用 `feature('XXX')` 条件编译
   - 增加了代码理解难度和测试矩阵复杂度

3. **延迟加载模式**：
   - 多处使用 `require()` 延迟加载打破循环依赖
   - 增加了运行时错误风险和类型安全漏洞

---

## 附录：文件结构

```
src/state/
├── AppState.tsx              # React 集成层，提供 Hooks 和 Provider
├── AppStateStore.ts          # 状态类型定义和初始状态工厂
├── onChangeAppState.ts       # 状态变更副作用处理
├── selectors.ts              # 派生状态选择器
├── store.ts                  # 轻量级 Store 实现
└── teammateViewHelpers.ts    # 队友视图管理辅助函数
```

## 附录：关键类型速查

```typescript
// 状态访问
type AppStateStore = { getState(): AppState; setState(updater): void; subscribe(listener): () => void }

// 状态更新函数
type SetAppState = (f: (prev: AppState) => AppState) => void

// 队友任务状态
type LocalAgentTaskState = TaskStateBase & { type: 'local_agent'; retain: boolean; evictAfter?: number }

// 权限模式
type PermissionMode = 'default' | 'plan' | 'acceptEdits' | 'bypassPermissions' | 'dontAsk' | 'auto'
```
