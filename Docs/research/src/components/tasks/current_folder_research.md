# src/components/tasks 目录深度研究文档

## 1. 场景与职责

### 1.1 目录定位
`src/components/tasks` 是 Claude Code CLI 中**后台任务 UI 组件**的核心目录，负责展示和管理所有在后台运行的任务（Background Tasks）。这些任务包括：

- **本地 Shell 任务** (`local_bash`): 后台执行的 bash 命令
- **本地 Agent 任务** (`local_agent`): 异步运行的 AI Agent
- **远程 Agent 任务** (`remote_agent`): 运行在 Claude.ai 云端的远程会话
- **进程内队友任务** (`in_process_teammate`): Swarm 模式下的队友 Agent
- **本地工作流任务** (`local_workflow`): 工作流编排的任务
- **MCP 监控任务** (`monitor_mcp`): MCP 工具监控
- **Dream 任务** (`dream`): 内存整合任务

### 1.2 核心职责

1. **任务状态可视化**: 在底部状态栏显示运行中任务的 compact pill 指示器
2. **任务详情对话框**: 提供每个任务类型的详细视图（进度、输出、控制）
3. **任务管理**: 支持查看、终止、切换前台等操作
4. **键盘导航**: 支持 Shift+↑/↓ 在 teammate 之间切换

### 1.3 使用场景

| 场景 | 触发方式 | 展示组件 |
|------|----------|----------|
| 用户执行长时间运行的 bash 命令 | BashTool 自动后台化 | `BackgroundTaskStatus` 显示 pill |
| 用户启动异步 Agent | AgentTool 创建任务 | `BackgroundTaskStatus` + `AsyncAgentDetailDialog` |
| 用户启动远程 ultraplan/ultrareview | `/ultraplan`, `/ultrareview` 命令 | `RemoteSessionProgress` 彩虹动画 |
| Swarm 模式 teammates 运行 | Coordinator 调度 | `TeammateSpinnerTree` + pills |
| 用户按 ↓ 或 Shift+↓ | 键盘快捷键 | `BackgroundTasksDialog` 列表/详情 |

---

## 2. 功能点目的

### 2.1 BackgroundTaskStatus.tsx - 底部状态指示器

**目的**: 在 PromptInput 底部显示一个 compact 的 pill，指示当前有多少后台任务在运行。

**功能特性**:
- 显示任务数量/类型摘要（如 "3 shells", "1 team", "◇ ultraplan"）
- 支持 teammate pills 的水平滚动（当 teammate 过多时）
- 区分 leader pill 和 teammate pills
- 点击 pill 打开 `BackgroundTasksDialog`
- 支持 teammate 选择状态高亮

**关键 UX 决策**:
- 当 `showSpinnerTree=true`（teammates 展开模式）时，teammates 显示在 spinner 树中，footer pills 隐藏
- 使用 `calculateHorizontalScrollWindow` 实现水平滚动窗口
- Idle 状态的 teammate 显示为 dim color

### 2.2 BackgroundTasksDialog.tsx - 任务管理主界面

**目的**: 提供完整的后台任务列表视图和单个任务详情视图。

**功能特性**:
- **列表模式**: 按类型分组显示所有任务（Agents, Shells, Monitors, Remote agents, Local agents, Workflows, Dream）
- **详情模式**: 显示单个任务的详细信息
- **键盘导航**: ↑/↓ 选择，Enter 查看详情，x 停止任务，f 前台化 teammate
- **智能跳转**: 如果只有一个任务，直接跳转到详情视图

**支持的 Detail Dialogs**:
| 任务类型 | Detail Dialog | 功能 |
|----------|---------------|------|
| local_bash | `ShellDetailDialog` | 显示命令、状态、运行时、输出 tail |
| local_agent | `AsyncAgentDetailDialog` | 显示 prompt、进度、工具活动、token 计数 |
| remote_agent | `RemoteSessionDetailDialog` | 显示会话状态、进度、Teleport 按钮 |
| in_process_teammate | `InProcessTeammateDetailDialog` | 显示队友活动、prompt、前台化控制 |
| local_workflow | `WorkflowDetailDialog` | 显示工作流步骤、跳过/重试代理 |
| monitor_mcp | `MonitorMcpDetailDialog` | 显示监控状态 |
| dream | `DreamDetailDialog` | 显示内存整合进度、review 的 session 数量 |

### 2.3 BackgroundTask.tsx - 单行任务渲染

**目的**: 在列表视图中渲染单个任务的一行摘要。

**各类型渲染逻辑**:
- `local_bash`: 显示命令/描述 + `ShellProgress`（状态文本）
- `remote_agent`: 显示标题 + `RemoteSessionProgress`，ultrareview 模式显示彩虹动画
- `local_agent`: 显示描述 + `TaskStatusText`（done/unread 标记）
- `in_process_teammate`: 显示 `@agentName: 活动描述`，带颜色
- `local_workflow`: 显示工作流名称 + agent 计数
- `monitor_mcp`: 显示描述 + 状态
- `dream`: 显示描述 + phase（updating）+ 文件/session 计数

### 2.4 RemoteSessionProgress.tsx - 远程会话进度

**目的**: 专门渲染 `remote_agent` 任务的进度状态。

**功能特性**:
- **Ultrareview 模式**: 彩虹渐变文字动画（`RainbowText`），显示 review 阶段计数
- **普通远程会话**: 显示 todo list 完成进度（completed/total）
- **平滑计数动画**: `useSmoothCount` 让数字变化更自然
- **阶段显示**: Setup → Find → Verify → Dedupe 流水线

### 2.5 ShellProgress.tsx & TaskStatusText

**目的**: 简洁地显示 Shell/Agent 任务的状态。

**状态映射**:
| 状态 | 显示 | 颜色 |
|------|------|------|
| completed | done | success |
| failed | error | error |
| killed | stopped | warning |
| running/pending | (running) | 默认 |

### 2.6 Detail Dialogs

#### AsyncAgentDetailDialog
- 显示 agent 类型、描述、状态
- 显示运行时间、token 计数、工具使用计数
- 显示最近工具活动（`renderToolActivity`）
- 显示 prompt 或 plan 内容
- 支持 x 键停止运行中的 agent

#### InProcessTeammateDetailDialog
- 显示队友身份（带颜色的 @agentName）
- 显示活动描述（通过 `describeTeammateActivity`）
- 支持 f 键前台化、x 键停止
- 显示进度和工具活动

#### RemoteSessionDetailDialog
- **Ultraplan 子视图**: 显示 plan 阶段、agent 工作计数、工具调用计数
- **Ultrareview 子视图**: 显示阶段流水线、findings 计数
- **普通会话**: 显示状态、运行时、标题、进度、会话 URL
- 支持 t 键 Teleport 到远程会话
- 支持在浏览器中打开会话

#### ShellDetailDialog
- 使用 `Suspense` + `use` 模式异步加载输出
- 定时刷新（1秒间隔）运行中任务的输出
- 显示最后 8KB 输出（`SHELL_DETAIL_TAIL_BYTES`）
- 显示最后 10 行输出，带文件大小提示

#### DreamDetailDialog
- 显示内存整合状态
- 显示 review 的 session 数量和 touch 的文件数量
- 显示最近 turns（最多 `VISIBLE_TURNS = 6`）

### 2.7 taskStatusUtils.tsx - 共享工具函数

**核心函数**:
- `isTerminalStatus()`: 判断任务是否已完成（completed/failed/killed）
- `getTaskStatusIcon()`: 根据状态返回图标（✓, ✗, ▶, …）
- `getTaskStatusColor()`: 返回语义化颜色（success, error, warning, background）
- `describeTeammateActivity()`: 生成队友活动描述（考虑 shutdown/approval/idle 状态）
- `shouldHideTasksFooter()`: 判断是否隐藏任务 footer（当 spinner tree 显示且所有可见任务都是 teammates 时）

### 2.8 renderToolActivity.tsx - 工具活动渲染

**目的**: 将工具使用记录渲染为人类可读的文本。

**逻辑**:
1. 通过 `findToolByName` 查找工具定义
2. 使用工具的 `inputSchema` 解析输入
3. 调用 `userFacingName()` 获取用户可见名称
4. 调用 `renderToolUseMessage()` 渲染参数
5. 失败时回退到原始工具名

---

## 3. 具体技术实现

### 3.1 关键数据结构

```typescript
// 任务状态基础（src/Task.ts）
interface TaskStateBase {
  id: string
  type: TaskType
  status: TaskStatus  // 'pending' | 'running' | 'completed' | 'failed' | 'killed'
  description: string
  startTime: number
  endTime?: number
  totalPausedMs?: number
  outputFile: string
  outputOffset: number
  notified: boolean  // 是否已发送完成通知
}

// 后台任务联合类型（src/tasks/types.ts）
type BackgroundTaskState =
  | LocalShellTaskState
  | LocalAgentTaskState
  | RemoteAgentTaskState
  | InProcessTeammateTaskState
  | LocalWorkflowTaskState
  | MonitorMcpTaskState
  | DreamTaskState

// isBackgroundTask 判断逻辑
function isBackgroundTask(task: TaskState): boolean {
  // 1. 必须是 running 或 pending 状态
  // 2. 不能是显式前台化的任务（isBackgrounded === false）
}
```

### 3.2 关键流程

#### 3.2.1 任务创建流程

1. **Shell 任务**: `LocalShellTask.spawnShellTask()` → `registerTask()` → 添加到 `AppState.tasks`
2. **Agent 任务**: `AgentTool` → `registerAsyncAgent()` 或 `registerAgentForeground()` → `registerTask()`
3. **远程任务**: `RemoteAgentTask.registerRemoteAgentTask()` → `registerTask()` → 启动轮询
4. **Teammate 任务**: `InProcessTeammateTask.spawn()` → `registerTask()`

#### 3.2.2 任务后台化流程

```
用户按 Ctrl+B
  ↓
SessionBackgroundHint 检测是否有前台任务
  ↓
如果有: 调用 LocalShellTask.backgroundAll() + LocalAgentTask.backgroundAgentTask()
  ↓
更新 AppState: task.isBackgrounded = true
  ↓
BackgroundTaskStatus 检测到新后台任务，显示 pill
```

#### 3.2.3 任务查看流程

```
用户按 ↓ 或点击 pill
  ↓
BackgroundTasksDialog 打开
  ↓
如果只有一个任务: 直接进入 Detail 视图
如果有多个: 显示列表视图
  ↓
用户按 ↑/↓ 选择，Enter 查看详情
  ↓
根据 task.type 渲染对应的 Detail Dialog
```

#### 3.2.4 Teammate 切换流程

```
用户按 Shift+↓
  ↓
useBackgroundTaskNavigation.handleKeyDown()
  ↓
stepTeammateSelection(): 展开 spinner tree，选择 index = -1 (leader)
  ↓
再次 Shift+↓: index = 0 (第一个 teammate)
  ↓
用户按 Enter: enterTeammateView(taskId) → 设置 viewingAgentTaskId
  ↓
REPL 切换到 teammate 的 transcript 视图
```

### 3.3 状态管理

**AppState 相关字段**:
```typescript
interface AppState {
  tasks: Record<string, TaskState>  // 所有任务
  viewingAgentTaskId?: string  // 当前正在查看的 teammate
  viewSelectionMode: 'none' | 'selecting-agent' | 'viewing-agent'
  selectedIPAgentIndex: number  // 选择的 teammate 索引（-1 = leader）
  expandedView: 'none' | 'tasks' | 'teammates'
}
```

### 3.4 键盘快捷键

| 快捷键 | 上下文 | 功能 |
|--------|--------|------|
| ↓ | PromptInput | 打开 BackgroundTasksDialog |
| Shift+↓ | PromptInput | 展开 teammate spinner tree / 选择下一个 |
| Shift+↑ | PromptInput | 选择上一个 teammate |
| Enter | BackgroundTasksDialog 列表 | 查看选中任务详情 |
| x | BackgroundTasksDialog | 停止选中任务 |
| f | BackgroundTasksDialog (teammate) | 前台化 teammate |
| ←/Esc | Detail Dialog | 返回列表/关闭 |
| Space | Detail Dialog | 关闭 |

---

## 4. 关键代码路径与文件引用

### 4.1 组件文件

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `BackgroundTaskStatus.tsx` | 底部 pill 指示器 | `BackgroundTaskStatus` |
| `BackgroundTasksDialog.tsx` | 任务列表/详情主界面 | `BackgroundTasksDialog` |
| `BackgroundTask.tsx` | 单行任务渲染 | `BackgroundTask` |
| `AsyncAgentDetailDialog.tsx` | Agent 详情 | `AsyncAgentDetailDialog` |
| `InProcessTeammateDetailDialog.tsx` | Teammate 详情 | `InProcessTeammateDetailDialog` |
| `RemoteSessionDetailDialog.tsx` | 远程会话详情 | `RemoteSessionDetailDialog`, `formatToolUseSummary` |
| `RemoteSessionProgress.tsx` | 远程会话进度 | `RemoteSessionProgress`, `formatReviewStageCounts`, `RainbowText` |
| `ShellDetailDialog.tsx` | Shell 详情 | `ShellDetailDialog` |
| `ShellProgress.tsx` | Shell 状态文本 | `ShellProgress`, `TaskStatusText` |
| `DreamDetailDialog.tsx` | Dream 详情 | `DreamDetailDialog` |
| `renderToolActivity.tsx` | 工具活动渲染 | `renderToolActivity` |
| `taskStatusUtils.tsx` | 共享工具函数 | `isTerminalStatus`, `getTaskStatusIcon`, `getTaskStatusColor`, `describeTeammateActivity`, `shouldHideTasksFooter` |

### 4.2 调用方文件

| 文件 | 调用方式 | 用途 |
|------|----------|------|
| `src/commands/tasks/tasks.tsx` | 直接渲染 | `/tasks` 命令入口 |
| `src/components/PromptInput/PromptInput.tsx` | 条件渲染 | 在输入框上方显示任务对话框 |
| `src/components/PromptInput/PromptInputFooterLeftSide.tsx` | 渲染 `<BackgroundTaskStatus />` | 底部状态栏 |
| `src/components/Spinner.tsx` | 读取 `isBackgroundTask` | 显示 "N in background" |
| `src/hooks/useBackgroundTaskNavigation.ts` | 调用 `enterTeammateView` | 键盘导航处理 |

### 4.3 依赖的任务系统文件

| 文件 | 职责 |
|------|------|
| `src/tasks/types.ts` | `TaskState`, `BackgroundTaskState`, `isBackgroundTask()` |
| `src/Task.ts` | `TaskStateBase`, `TaskStatus`, `generateTaskId()` |
| `src/tasks/LocalShellTask/LocalShellTask.tsx` | `LocalShellTask`, `spawnShellTask()`, `backgroundAll()` |
| `src/tasks/LocalAgentTask/LocalAgentTask.tsx` | `LocalAgentTask`, `registerAsyncAgent()`, `killAsyncAgent()` |
| `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx` | `RemoteAgentTask`, `registerRemoteAgentTask()`, 轮询逻辑 |
| `src/tasks/InProcessTeammateTask/InProcessTeammateTask.tsx` | `InProcessTeammateTask`, `spawn()`, `kill()` |
| `src/tasks/pillLabel.ts` | `getPillLabel()`, `pillNeedsCta()` |
| `src/state/teammateViewHelpers.ts` | `enterTeammateView()`, `exitTeammateView()` |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
components/tasks
├── 依赖 ink.js (Box, Text, Link, useTheme)
├── 依赖 keybindings/useKeybinding.js (键盘绑定)
├── 依赖 state/AppState.js (useAppState, useSetAppState)
├── 依赖 tasks/* (任务类型定义和操作)
├── 依赖 design-system/* (Dialog, Byline, KeyboardShortcutHint)
├── 依赖 hooks/useElapsedTime.js (运行时间计算)
├── 依赖 utils/format.js (formatNumber, truncate)
└── 依赖 constants/figures.js (DIAMOND_FILLED, DIAMOND_OPEN)
```

### 5.2 外部交互

| 交互对象 | 方式 | 目的 |
|----------|------|------|
| `AppState.tasks` | 订阅 | 获取任务列表和状态 |
| `AppState.viewingAgentTaskId` | 订阅/设置 | 控制当前查看的 teammate |
| `LocalShellTask.kill()` | 函数调用 | 终止 shell 任务 |
| `LocalAgentTask.kill()` | 函数调用 | 终止 agent 任务 |
| `InProcessTeammateTask.kill()` | 函数调用 | 终止 teammate |
| `RemoteAgentTask.kill()` | 函数调用 | 终止远程会话 |
| `enterTeammateView()` | 函数调用 | 切换到 teammate 视图 |
| `exitTeammateView()` | 函数调用 | 返回 leader 视图 |
| `teleportResumeCodeSession()` | 函数调用 | Teleport 到远程会话 |
| `openBrowser()` | 函数调用 | 在浏览器中打开会话 URL |

### 5.3 Feature Flags

部分功能通过 `feature()` 编译时标志控制：
- `WORKFLOW_SCRIPTS`: 工作流相关 Dialog 和功能
- `MONITOR_TOOL`: MCP 监控任务支持
- `COORDINATOR_MODE`: Coordinator 模式下的 panel agent 过滤

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 循环依赖风险
- `taskStatusUtils.tsx` 导入 `src/tasks/LocalAgentTask/LocalAgentTask.js` 的 `isPanelAgentTask`
- `teammateViewHelpers.ts` 为了避免循环依赖，内联了 `isLocalAgent()` 而不是导入
- **建议**: 将类型守卫函数提取到独立的类型定义文件

#### 6.1.2 性能风险
- `BackgroundTaskStatus` 在 teammate 过多时使用 `calculateHorizontalScrollWindow`，但每个 pill 的宽度计算是同步的
- `RemoteSessionProgress` 的 `RainbowText` 为每个字符创建单独的 `Text` 组件，大量字符时可能影响性能
- **缓解**: 使用 React Compiler 的缓存机制（`$[n]` 模式）

#### 6.1.3 状态一致性风险
- `shouldHideTasksFooter` 中的 `"external" === 'ant'` 是编译时常量，但在 ant-only 构建中可能行为不同
- `isBackgroundTask` 的判断涉及 `isBackgrounded` 字段，需要确保所有任务类型正确设置该字段

### 6.2 边界情况

| 边界情况 | 当前处理 | 潜在问题 |
|----------|----------|----------|
| 任务完成瞬间打开 Dialog | `useEffect` 检测任务消失，自动返回列表或关闭 | 快速操作可能导致闪烁 |
| 多个 teammate 同时运行 | 水平滚动窗口限制显示数量 | 用户可能不知道有其他 teammates |
| 远程会话轮询失败 | 错误日志记录，继续轮询 | 可能无限轮询已死亡会话 |
| 用户快速连续按 x 停止 | 每个按键尝试停止对应任务 | 可能停止错误任务（如果列表变化） |
| Teleport 过程中会话完成 | 显示错误状态 | 用户可能困惑 |

### 6.3 改进建议

#### 6.3.1 代码结构
1. **提取共享类型**: 将 `ToolActivity`, `AgentProgress` 等类型提取到独立的 types 文件，减少循环依赖
2. **统一 Detail Dialog 接口**: 所有 Detail Dialog 都有相似的 `onDone`, `onBack`, `onKill` 接口，可以提取基础类型
3. **分离渲染逻辑**: `BackgroundTask.tsx` 的 switch-case 可以拆分为独立的子组件

#### 6.3.2 功能增强
1. **任务搜索/过滤**: 当任务数量很多时，支持搜索和过滤
2. **批量操作**: 支持批量停止多个任务
3. **任务排序**: 支持按时间、类型、状态排序
4. **输出搜索**: 在 ShellDetailDialog 中支持搜索输出内容

#### 6.3.3 可访问性
1. **屏幕阅读器支持**: 为任务列表添加 ARIA 标签
2. **高对比度模式**: 支持高对比度颜色方案
3. **键盘导航增强**: 支持首字母导航（按 's' 跳到 shell 任务）

#### 6.3.4 性能优化
1. **虚拟列表**: 当任务数量很多时，使用虚拟列表渲染
2. **输出节流**: ShellDetailDialog 的输出刷新可以更智能（基于内容变化而非固定间隔）
3. **彩虹动画优化**: `RainbowText` 可以优化为使用 CSS 动画或更少的 React 节点

#### 6.3.5 测试覆盖
当前目录缺少专门的测试文件。建议添加：
- `taskStatusUtils.test.ts`: 测试状态判断函数
- `BackgroundTask.test.tsx`: 测试各类型任务渲染
- `renderToolActivity.test.tsx`: 测试工具活动渲染

---

## 7. 附录

### 7.1 文件清单

```
src/components/tasks/
├── AsyncAgentDetailDialog.tsx      # Agent 详情对话框
├── BackgroundTask.tsx              # 单行任务渲染
├── BackgroundTaskStatus.tsx        # 底部状态指示器
├── BackgroundTasksDialog.tsx       # 任务列表/详情主界面
├── DreamDetailDialog.tsx           # Dream 详情对话框
├── InProcessTeammateDetailDialog.tsx  # Teammate 详情对话框
├── RemoteSessionDetailDialog.tsx   # 远程会话详情对话框
├── RemoteSessionProgress.tsx       # 远程会话进度显示
├── ShellDetailDialog.tsx           # Shell 详情对话框
├── ShellProgress.tsx               # Shell 状态文本
├── renderToolActivity.tsx          # 工具活动渲染
└── taskStatusUtils.tsx             # 共享工具函数
```

### 7.2 相关任务系统文件

```
src/tasks/
├── types.ts                        # TaskState, BackgroundTaskState
├── pillLabel.ts                    # getPillLabel()
├── stopTask.ts                     # 通用停止任务
├── LocalShellTask/
│   ├── LocalShellTask.tsx          # Shell 任务实现
│   └── guards.ts                   # 类型守卫
├── LocalAgentTask/
│   └── LocalAgentTask.tsx          # Agent 任务实现
├── RemoteAgentTask/
│   └── RemoteAgentTask.tsx         # 远程任务实现
├── InProcessTeammateTask/
│   ├── InProcessTeammateTask.tsx   # Teammate 实现
│   └── types.ts                    # Teammate 类型
└── ...
```

### 7.3 关键常量

```typescript
// RemoteSessionProgress.tsx
const TICK_MS = 80  // 彩虹动画帧间隔

// DreamDetailDialog.tsx
const VISIBLE_TURNS = 6  // 显示的最近 turns 数量

// ShellDetailDialog.tsx
const SHELL_DETAIL_TAIL_BYTES = 8192  // Shell 输出 tail 大小

// taskStatusUtils.tsx (内联)
const PANEL_GRACE_MS = 30_000  // 任务完成后保留时间

// InProcessTeammateTask/types.ts
const TEAMMATE_MESSAGES_UI_CAP = 50  // Teammate UI 消息上限
```
