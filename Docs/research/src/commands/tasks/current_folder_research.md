# 研究文档：src/commands/tasks

## 1. 场景与职责

### 1.1 目录定位
`src/commands/tasks` 是 Claude Code CLI 中负责**后台任务管理**的命令模块。它提供了一个交互式 UI 界面，让用户可以查看、监控和管理所有正在运行的后台任务。

### 1.2 核心职责
- **任务列表展示**：展示所有后台运行的任务（Shell 命令、本地 Agent、远程 Agent、队友任务、工作流等）
- **任务详情查看**：提供每种任务类型的详细视图，包括实时输出、状态、进度等
- **任务生命周期管理**：支持停止（kill）正在运行的任务
- **任务导航**：支持在任务列表和详情视图之间导航

### 1.3 使用场景
- 用户执行 `/tasks` 或 `/bashes` 命令时触发
- 作为 `local-jsx` 类型的命令，在终端内渲染 React UI
- 与状态栏（footer）中的后台任务指示器联动

---

## 2. 功能点目的

### 2.1 命令入口 (index.ts)
| 属性 | 值 | 说明 |
|------|-----|------|
| `type` | `local-jsx` | 本地 JSX 命令类型，渲染交互式 UI |
| `name` | `tasks` | 主命令名 |
| `aliases` | `['bashes']` | 别名，历史兼容性 |
| `description` | `List and manage background tasks` | 功能描述 |
| `load` | 懒加载 | 动态导入实现模块 |

### 2.2 命令实现 (tasks.tsx)
- **核心功能**：简单的入口函数，渲染 `BackgroundTasksDialog` 组件
- **参数**：
  - `onDone`: 命令完成回调
  - `context`: 工具使用上下文（包含 AppState、工具函数等）

### 2.3 支持的任务类型
根据 `BackgroundTasksDialog.tsx` 和 `src/tasks/types.ts`，支持以下任务类型：

| 任务类型 | 说明 | 对应组件 |
|----------|------|----------|
| `local_bash` | 本地 Shell 命令 | `ShellDetailDialog` |
| `local_agent` | 本地异步 Agent | `AsyncAgentDetailDialog` |
| `remote_agent` | 远程 Claude.ai 会话 | `RemoteSessionDetailDialog` |
| `in_process_teammate` | 进程内队友（Swarm） | `InProcessTeammateDetailDialog` |
| `local_workflow` | 本地工作流（Ant 内部） | `WorkflowDetailDialog` |
| `monitor_mcp` | MCP 监控任务（Ant 内部） | `MonitorMcpDetailDialog` |
| `dream` | Dream 任务 | `DreamDetailDialog` |

---

## 3. 具体技术实现

### 3.1 架构概览

```
src/commands/tasks/
├── index.ts        # 命令定义和元数据
└── tasks.tsx       # 命令实现入口

src/components/tasks/          # UI 组件（实际实现）
├── BackgroundTasksDialog.tsx  # 主对话框
├── BackgroundTask.tsx         # 任务列表项渲染
├── ShellDetailDialog.tsx      # Shell 任务详情
├── AsyncAgentDetailDialog.tsx # Agent 任务详情
├── RemoteSessionDetailDialog.tsx # 远程会话详情
├── InProcessTeammateDetailDialog.tsx # 队友详情
├── DreamDetailDialog.tsx      # Dream 任务详情
└── ...

src/tasks/                     # 任务逻辑实现
├── types.ts                   # 任务类型定义
├── LocalShellTask/            # Shell 任务实现
├── LocalAgentTask/            # 本地 Agent 实现
├── RemoteAgentTask/           # 远程 Agent 实现
├── InProcessTeammateTask/     # 队友任务实现
├── DreamTask/                 # Dream 任务实现
├── stopTask.ts                # 停止任务逻辑
└── pillLabel.ts               # 状态栏标签生成
```

### 3.2 关键数据结构

#### 3.2.1 任务状态基类 (`src/Task.ts`)
```typescript
type TaskStateBase = {
  id: string                    // 任务唯一 ID（前缀+随机字符）
  type: TaskType               // 任务类型
  status: TaskStatus           // 状态: pending/running/completed/failed/killed
  description: string          // 任务描述
  toolUseId?: string           // 关联的工具调用 ID
  startTime: number            // 开始时间戳
  endTime?: number             // 结束时间戳
  totalPausedMs?: number       // 暂停总时长
  outputFile: string           // 输出文件路径
  outputOffset: number         // 输出读取偏移量
  notified: boolean            // 是否已通知完成
}
```

#### 3.2.2 任务类型定义 (`src/Task.ts`)
```typescript
type TaskType =
  | 'local_bash'
  | 'local_agent'
  | 'remote_agent'
  | 'in_process_teammate'
  | 'local_workflow'
  | 'monitor_mcp'
  | 'dream'
```

#### 3.2.3 Task 接口 (`src/Task.ts`)
```typescript
type Task = {
  name: string
  type: TaskType
  kill(taskId: string, setAppState: SetAppState): Promise<void>
}
```

### 3.3 关键流程

#### 3.3.1 命令执行流程
1. 用户在 REPL 输入 `/tasks`
2. `commands.ts` 中的命令注册表找到 `tasks` 命令
3. 调用 `tasks.load()` 动态加载 `tasks.tsx`
4. `call()` 函数渲染 `BackgroundTasksDialog` 组件
5. 对话框接管交互，通过 `onDone` 回调返回结果

#### 3.3.2 任务列表渲染流程 (`BackgroundTasksDialog.tsx`)
1. 从 `AppState.tasks` 获取所有任务
2. 使用 `isBackgroundTask()` 过滤出后台任务
3. 按任务类型分组排序（队友 → Shell → Monitor → 远程 → 本地 → 工作流 → Dream）
4. 渲染任务列表，支持键盘导航（↑/↓ 选择，Enter 查看详情）

#### 3.3.3 任务停止流程
1. 用户在列表或详情视图按 `x` 键
2. 根据任务类型调用对应的 `kill()` 方法：
   - `LocalShellTask.kill()` → 终止 Shell 进程
   - `LocalAgentTask.kill()` → 中止 Agent 的 AbortController
   - `RemoteAgentTask.kill()` → 归档远程会话
   - `InProcessTeammateTask.kill()` → 中止队友任务
3. 更新任务状态为 `killed`，触发通知

### 3.4 键盘交互协议

| 按键 | 列表视图 | 详情视图 |
|------|----------|----------|
| `↑/↓` | 选择任务 | - |
| `Enter` | 进入详情 | 关闭 |
| `←/Esc` | 关闭对话框 | 返回列表 |
| `x` | 停止选中任务 | 停止当前任务 |
| `f` | 前台化队友任务 | - |
| `Space` | - | 关闭 |

---

## 4. 关键代码路径与文件引用

### 4.1 命令定义与注册
- **命令定义**: `src/commands/tasks/index.ts`
- **命令注册**: `src/commands.ts` (第 45 行导入，第 340 行加入 COMMANDS 数组)

### 4.2 核心 UI 组件
| 文件 | 功能 |
|------|------|
| `src/components/tasks/BackgroundTasksDialog.tsx` | 主对话框，任务列表和导航逻辑 |
| `src/components/tasks/BackgroundTask.tsx` | 单个任务列表项的渲染 |
| `src/components/tasks/ShellDetailDialog.tsx` | Shell 任务详情（输出、状态、停止） |
| `src/components/tasks/AsyncAgentDetailDialog.tsx` | Agent 任务详情（进度、工具使用） |
| `src/components/tasks/RemoteSessionDetailDialog.tsx` | 远程会话详情（日志、进度） |
| `src/components/tasks/InProcessTeammateDetailDialog.tsx` | 队友任务详情 |
| `src/components/tasks/DreamDetailDialog.tsx` | Dream 任务详情 |

### 4.3 任务实现
| 文件 | 功能 |
|------|------|
| `src/tasks/types.ts` | 任务类型联合定义、`isBackgroundTask()` 守卫 |
| `src/Task.ts` | 任务基类、ID 生成、状态判断 |
| `src/tasks.ts` | 任务注册表、`getAllTasks()`、`getTaskByType()` |
| `src/tasks/LocalShellTask/LocalShellTask.tsx` | Shell 任务实现（spawn/kill） |
| `src/tasks/LocalAgentTask/LocalAgentTask.tsx` | 本地 Agent 实现 |
| `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx` | 远程 Agent 实现 |
| `src/tasks/InProcessTeammateTask/InProcessTeammateTask.tsx` | 队友任务实现 |
| `src/tasks/DreamTask/DreamTask.ts` | Dream 任务实现 |
| `src/tasks/stopTask.ts` | 统一停止任务逻辑（被 TaskStopTool 使用） |
| `src/tasks/pillLabel.ts` | 状态栏标签生成 |

### 4.4 状态管理
- **AppState 定义**: `src/state/AppStateStore.ts` (第 160 行 `tasks` 字段)
- **任务框架**: `src/utils/task/framework.ts` (`registerTask`, `updateTaskState`)
- **磁盘输出**: `src/utils/task/diskOutput.ts` (任务输出文件管理)

### 4.5 相关工具
- **TaskStopTool**: `src/tools/TaskStopTool/TaskStopTool.ts` (LLM 停止任务)
- **TaskListTool**: `src/tools/TaskListTool/TaskListTool.ts` (LLM 列出任务)
- **TaskOutputTool**: `src/tools/TaskOutputTool/TaskOutputTool.tsx` (LLM 获取输出)

---

## 5. 依赖与外部交互

### 5.1 上游依赖（调用方）
| 调用方 | 用途 |
|--------|------|
| `src/commands.ts` | 注册 tasks 命令到命令系统 |
| `src/hooks/useBackgroundTaskNavigation.ts` | Shift+↑/↓ 导航时可能打开任务对话框 |
| `src/tools/TaskStopTool/TaskStopTool.ts` | 通过 `stopTask.ts` 停止任务 |
| `src/tools/BashTool/BashTool.tsx` | 创建和管理 Shell 任务 |
| `src/tools/AgentTool/AgentTool.tsx` | 创建和管理 Agent 任务 |

### 5.2 下游依赖（被调用方）
| 被调用方 | 用途 |
|----------|------|
| `src/components/tasks/BackgroundTasksDialog.tsx` | 渲染任务管理 UI |
| `src/tasks/*` | 各类任务的 kill 操作 |
| `src/state/AppState.ts` | 读取和更新任务状态 |
| `src/utils/task/framework.ts` | 任务注册和状态更新辅助函数 |

### 5.3 外部交互
- **AppState**: 通过 `useAppState` 和 `useSetAppState` 读写任务状态
- **任务输出文件**: 通过 `src/utils/task/diskOutput.ts` 读取任务输出
- **远程会话 API**: `RemoteAgentTask` 通过 `src/utils/teleport.ts` 轮询远程会话状态

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 任务状态竞争
- **风险**: 任务在轮询期间可能完成或被停止，导致状态不一致
- **缓解**: `updateTaskState` 使用函数式更新，并在更新前检查当前状态
- **代码位置**: `src/utils/task/framework.ts:48-72`

#### 6.1.2 内存泄漏
- **风险**: 已完成但未清理的任务可能占用内存
- **缓解**: `evictTerminalTask()` 定期清理终端状态任务
- **代码位置**: `src/utils/task/framework.ts:125-144`

#### 6.1.3 远程会话 404
- **风险**: 恢复会话时远程会话可能已被删除
- **缓解**: `restoreRemoteAgentTasks` 捕获 404 错误并清理本地元数据
- **代码位置**: `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx:477-532`

### 6.2 边界情况

#### 6.2.1 空任务列表
- **处理**: 显示 "No tasks currently running"
- **代码**: `BackgroundTasksDialog.tsx` 第 426 行

#### 6.2.2 单任务自动跳转
- **行为**: 当只有一个任务时，自动跳过列表进入详情视图
- **代码**: `BackgroundTasksDialog.tsx` 第 152-159 行

#### 6.2.3 任务完成时自动关闭
- **行为**: 详情视图中的任务完成时，如果是自动跳转的则关闭对话框
- **代码**: `BackgroundTasksDialog.tsx` 第 325-348 行

### 6.3 改进建议

#### 6.3.1 性能优化
- **建议**: 任务列表使用虚拟滚动，支持大量任务
- **现状**: 目前全量渲染，任务数量多可能影响性能

#### 6.3.2 搜索和过滤
- **建议**: 添加任务搜索和按类型过滤功能
- **场景**: 用户同时运行数十个任务时难以定位

#### 6.3.3 批量操作
- **建议**: 支持批量停止、批量查看输出
- **现状**: 只能逐个操作

#### 6.3.4 输出持久化
- **建议**: 终端任务输出支持导出到文件
- **场景**: 用户需要保存长时间运行的命令输出

#### 6.3.5 任务排序
- **建议**: 支持按时间、类型、状态排序
- **现状**: 固定排序（运行中优先，然后按时间倒序）

### 6.4 代码质量观察

#### 6.4.1 类型安全
- 任务类型使用 TypeScript 联合类型和类型守卫
- `isBackgroundTask()` 和 `isLocalShellTask()` 等守卫函数确保类型安全

#### 6.4.2 错误处理
- 任务 kill 操作使用 `updateTaskState` 的原子更新
- 远程会话操作有完善的错误捕获和日志记录

#### 6.4.3 测试建议
- 当前未发现针对 `tasks` 命令的单元测试
- 建议添加：
  - 任务列表渲染测试
  - 任务停止流程测试
  - 键盘导航测试
  - 状态竞争场景测试

---

## 7. 附录

### 7.1 任务 ID 前缀规范
| 任务类型 | 前缀 | 示例 |
|----------|------|------|
| `local_bash` | `b` | `b12345678` |
| `local_agent` | `a` | `a12345678` |
| `remote_agent` | `r` | `r12345678` |
| `in_process_teammate` | `t` | `t12345678` |
| `local_workflow` | `w` | `w12345678` |
| `monitor_mcp` | `m` | `m12345678` |
| `dream` | `d` | `d12345678` |

### 7.2 任务状态流转
```
pending → running → completed
              ↓
            failed
              ↓
            killed
```

### 7.3 相关文档链接
- 命令系统: `src/commands.ts`
- 任务框架: `src/utils/task/framework.ts`
- 状态管理: `src/state/AppStateStore.ts`
