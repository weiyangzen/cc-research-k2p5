# TaskStopTool 深度研究文档

## 1. 场景与职责

### 1.1 核心定位
TaskStopTool 是 Claude Code 中用于**终止后台任务**的核心工具。它提供了统一的接口来停止各种类型的后台执行任务，包括：
- **LocalShellTask** (`local_bash`): 本地 shell 命令（如长时间运行的 bash 命令）
- **LocalAgentTask** (`local_agent`): 本地异步 Agent（子代理）
- **RemoteAgentTask** (`remote_agent`): 远程 Claude.ai 会话任务

### 1.2 使用场景

| 场景 | 说明 |
|------|------|
| 用户主动停止 | 用户通过 UI（如 BackgroundTasksDialog）或 LLM 调用停止任务 |
| 协调器模式 | Coordinator 停止工作进程（worker）当发现方向错误或需求变更 |
| 清理孤儿任务 | Agent 退出时自动清理其产生的 shell 任务 |
| SDK 控制请求 | 外部 SDK 通过 `stop_task` 控制请求停止任务 |

### 1.3 历史演进
- **原名**: `KillShell`（已弃用，但保留为别名以保持向后兼容）
- **当前名**: `TaskStop`
- **演进原因**: 从仅支持 shell 任务扩展到支持多种任务类型（Agent、远程会话等）

---

## 2. 功能点目的

### 2.1 主要功能

```typescript
// 输入参数
{
  task_id?: string;  // 要停止的任务 ID（优先）
  shell_id?: string; // 向后兼容：旧版 KillShell 使用 shell_id
}

// 输出结果
{
  message: string;   // 操作状态消息
  task_id: string;   // 被停止的任务 ID
  task_type: string; // 任务类型（local_bash/local_agent/remote_agent）
  command?: string;  // 被停止任务的命令/描述
}
```

### 2.2 功能特性

| 特性 | 说明 |
|------|------|
| 多任务类型支持 | 统一接口支持 shell、agent、远程任务 |
| 向后兼容 | 保留 `KillShell` 别名和 `shell_id` 参数 |
| 并发安全 | `isConcurrencySafe() => true`，可与其他工具并行执行 |
| 延迟加载 | `shouldDefer: true`，属于延迟加载工具 |
| 自动分类器白名单 | 属于 `SAFE_YOLO_ALLOWLISTED_TOOLS`，自动模式无需额外确认 |

### 2.3 权限控制

TaskStopTool 被明确列入**禁止异步 Agent 使用的工具列表** (`ALL_AGENT_DISALLOWED_TOOLS`)：

```typescript
// src/constants/tools.ts
export const ALL_AGENT_DISALLOWED_TOOLS = new Set([
  // ...
  TASK_STOP_TOOL_NAME,  // 子代理不能停止其他任务
  // ...
])
```

**原因**: TaskStopTool 需要访问主线程的 `AppState.tasks`，子代理的 `setAppState` 是 no-op，无法实际停止任务。

但在 **Coordinator 模式**下，TaskStopTool 是协调器的核心工具之一：

```typescript
// src/constants/tools.ts
export const COORDINATOR_MODE_ALLOWED_TOOLS = new Set([
  AGENT_TOOL_NAME,
  TASK_STOP_TOOL_NAME,  // 协调器可以停止工作进程
  SEND_MESSAGE_TOOL_NAME,
  SYNTHETIC_OUTPUT_TOOL_NAME,
])
```

---

## 3. 具体技术实现

### 3.1 核心文件结构

```
src/tools/TaskStopTool/
├── TaskStopTool.ts    # 主工具实现
├── UI.tsx             # UI 渲染组件
└── prompt.ts          # 工具名称和描述常量
```

### 3.2 关键流程

#### 3.2.1 工具调用流程

```
┌─────────────────┐
│  LLM 调用工具    │
│  TaskStop({     │
│    task_id: "x" │
│  })             │
└────────┬────────┘
         ▼
┌─────────────────┐
│ validateInput() │  验证：检查 task_id 是否存在且状态为 running
│                 │  - 不存在 → 返回错误
│                 │  - 非 running 状态 → 返回错误
└────────┬────────┘
         ▼
┌─────────────────┐
│    call()       │  调用 stopTask() 核心逻辑
└────────┬────────┘
         ▼
┌─────────────────┐
│   stopTask()    │  位于 src/tasks/stopTask.ts
│                 │  1. 查找任务
│                 │  2. 验证状态
│                 │  3. 调用 taskImpl.kill()
│                 │  4. 处理通知抑制
└────────┬────────┘
         ▼
┌─────────────────┐
│   task.kill()   │  根据任务类型分发：
│                 │  - LocalShellTask → killTask()
│                 │  - LocalAgentTask → killAsyncAgent()
│                 │  - RemoteAgentTask → kill() + archiveRemoteSession()
└─────────────────┘
```

#### 3.2.2 核心代码：TaskStopTool.ts

```typescript
export const TaskStopTool = buildTool({
  name: TASK_STOP_TOOL_NAME,  // 'TaskStop'
  searchHint: 'kill a running background task',
  aliases: ['KillShell'],     // 向后兼容
  maxResultSizeChars: 100_000,
  shouldDefer: true,
  isConcurrencySafe: () => true,
  
  // 输入验证
  async validateInput({ task_id, shell_id }, { getAppState }) {
    const id = task_id ?? shell_id
    if (!id) {
      return { result: false, message: 'Missing required parameter: task_id', errorCode: 1 }
    }
    
    const appState = getAppState()
    const task = appState.tasks?.[id]
    
    if (!task) {
      return { result: false, message: `No task found with ID: ${id}`, errorCode: 1 }
    }
    
    if (task.status !== 'running') {
      return { result: false, message: `Task ${id} is not running`, errorCode: 3 }
    }
    
    return { result: true }
  },
  
  // 实际调用
  async call({ task_id, shell_id }, { getAppState, setAppState }) {
    const id = task_id ?? shell_id
    const result = await stopTask(id, { getAppState, setAppState })
    
    return {
      data: {
        message: `Successfully stopped task: ${result.taskId} (${result.command})`,
        task_id: result.taskId,
        task_type: result.taskType,
        command: result.command,
      },
    }
  },
  // ...
})
```

#### 3.2.3 核心逻辑：stopTask.ts

```typescript
export async function stopTask(
  taskId: string,
  context: { getAppState; setAppState }
): Promise<StopTaskResult> {
  const { getAppState, setAppState } = context
  const appState = getAppState()
  const task = appState.tasks?.[taskId]
  
  // 1. 验证任务存在
  if (!task) {
    throw new StopTaskError(`No task found with ID: ${taskId}`, 'not_found')
  }
  
  // 2. 验证任务运行中
  if (task.status !== 'running') {
    throw new StopTaskError(`Task ${taskId} is not running`, 'not_running')
  }
  
  // 3. 获取任务实现并调用 kill
  const taskImpl = getTaskByType(task.type)
  await taskImpl.kill(taskId, setAppState)
  
  // 4. 特殊处理：LocalShellTask 抑制通知
  if (isLocalShellTask(task)) {
    // 标记 notified=true 防止重复通知
    // 但直接 emit SDK 事件
    emitTaskTerminatedSdk(taskId, 'stopped', { ... })
  }
  
  return { taskId, taskType: task.type, command }
}
```

### 3.3 各任务类型的 Kill 实现

#### 3.3.1 LocalShellTask (`src/tasks/LocalShellTask/killShellTasks.ts`)

```typescript
export function killTask(taskId: string, setAppState: SetAppStateFn): void {
  updateTaskState(taskId, setAppState, task => {
    if (task.status !== 'running' || !isLocalShellTask(task)) {
      return task
    }
    
    try {
      task.shellCommand?.kill()     // 杀死进程
      task.shellCommand?.cleanup()  // 清理资源
    } catch (error) {
      logError(error)
    }
    
    task.unregisterCleanup?.()  // 注销清理处理器
    if (task.cleanupTimeoutId) {
      clearTimeout(task.cleanupTimeoutId)
    }
    
    return {
      ...task,
      status: 'killed',
      notified: true,  // 抑制后续通知
      shellCommand: null,
      unregisterCleanup: undefined,
      endTime: Date.now(),
    }
  })
  void evictTaskOutput(taskId)  // 清理磁盘输出
}
```

#### 3.3.2 LocalAgentTask (`src/tasks/LocalAgentTask/LocalAgentTask.tsx`)

```typescript
export function killAsyncAgent(taskId: string, setAppState: SetAppState): void {
  let killed = false
  updateTaskState<LocalAgentTaskState>(taskId, setAppState, task => {
    if (task.status !== 'running') {
      return task
    }
    killed = true
    task.abortController?.abort()  // 中止 AbortController
    task.unregisterCleanup?.()      // 注销清理处理器
    return {
      ...task,
      status: 'killed',
      endTime: Date.now(),
      evictAfter: task.retain ? undefined : Date.now() + PANEL_GRACE_MS,
      abortController: undefined,
      unregisterCleanup: undefined,
    }
  })
  if (killed) {
    void evictTaskOutput(taskId)
  }
}
```

#### 3.3.3 RemoteAgentTask (`src/tasks/RemoteAgentTask/RemoteAgentTask.tsx`)

```typescript
export const RemoteAgentTask: Task = {
  name: 'RemoteAgentTask',
  type: 'remote_agent',
  async kill(taskId, setAppState) {
    let killed = false
    updateTaskState<RemoteAgentTaskState>(taskId, setAppState, task => {
      if (task.status !== 'running') return task
      killed = true
      return {
        ...task,
        status: 'killed',
        notified: true,
        endTime: Date.now(),
      }
    })
    
    if (killed) {
      emitTaskTerminatedSdk(taskId, 'stopped', { toolUseId, summary: description })
      // 归档远程会话，释放云资源
      if (sessionId) {
        void archiveRemoteSession(sessionId).catch(...)
      }
    }
    void evictTaskOutput(taskId)
    void removeRemoteAgentMetadata(taskId)
  }
}
```

### 3.4 数据结构

#### 3.4.1 TaskStateBase（任务状态基类）

```typescript
export type TaskStateBase = {
  id: string
  type: TaskType           // 'local_bash' | 'local_agent' | 'remote_agent' | ...
  status: TaskStatus       // 'pending' | 'running' | 'completed' | 'failed' | 'killed'
  description: string
  toolUseId?: string
  startTime: number
  endTime?: number
  outputFile: string
  outputOffset: number
  notified: boolean        // 关键：标记是否已发送通知
}
```

#### 3.4.2 任务类型定义

```typescript
export type Task = {
  name: string
  type: TaskType
  kill(taskId: string, setAppState: SetAppState): Promise<void>
}
```

### 3.5 通知机制

TaskStopTool 对通知的处理有特殊逻辑：

```
┌─────────────────────────────────────────────────────────────┐
│                     通知抑制机制                             │
├─────────────────────────────────────────────────────────────┤
│  LocalShellTask:                                             │
│    - 设置 notified=true（抑制 enqueueShellNotification）    │
│    - 但直接调用 emitTaskTerminatedSdk() 发送 SDK 事件        │
│                                                              │
│  LocalAgentTask:                                             │
│    - 设置 notified=true（抑制 enqueueAgentNotification）    │
│    - SDK 事件由 AgentTool 处理                               │
│                                                              │
│  RemoteAgentTask:                                            │
│    - 设置 notified=true（抑制 enqueueRemoteNotification）   │
│    - 直接调用 emitTaskTerminatedSdk() 发送 SDK 事件          │
└─────────────────────────────────────────────────────────────┘
```

**为什么需要抑制通知？**
- 防止重复：TaskStopTool 已经返回了明确的结果，不需要额外的 `<task_notification>` XML 通知
- SDK 一致性：SDK 消费者通过 `task_notification` 事件获知任务终止

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 职责 |
|------|------|
| `src/tools/TaskStopTool/TaskStopTool.ts` | 工具主实现：参数验证、调用逻辑 |
| `src/tools/TaskStopTool/UI.tsx` | UI 渲染：工具使用和结果展示 |
| `src/tools/TaskStopTool/prompt.ts` | 常量定义：工具名、描述 |
| `src/tasks/stopTask.ts` | 核心停止逻辑：查找任务、调用 kill、处理通知 |

### 4.2 任务类型实现

| 文件 | 职责 |
|------|------|
| `src/tasks/LocalShellTask/LocalShellTask.tsx` | LocalShellTask 实现，包含 spawn/background/kill |
| `src/tasks/LocalShellTask/killShellTasks.ts` | killTask() 和 killShellTasksForAgent() |
| `src/tasks/LocalShellTask/guards.ts` | 类型守卫 isLocalShellTask |
| `src/tasks/LocalAgentTask/LocalAgentTask.tsx` | LocalAgentTask 实现，包含 killAsyncAgent() |
| `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx` | RemoteAgentTask 实现，包含 kill() 和轮询逻辑 |

### 4.3 框架支持

| 文件 | 职责 |
|------|------|
| `src/Task.ts` | TaskStateBase、TaskType、TaskStatus 类型定义 |
| `src/tasks.ts` | getTaskByType() 任务类型分发 |
| `src/utils/task/framework.ts` | updateTaskState()、registerTask()、任务轮询框架 |
| `src/utils/task/diskOutput.ts` | 任务磁盘输出管理（evictTaskOutput） |
| `src/utils/sdkEventQueue.ts` | SDK 事件队列（emitTaskTerminatedSdk） |

### 4.4 配置与权限

| 文件 | 职责 |
|------|------|
| `src/constants/tools.ts` | 工具白名单/黑名单定义 |
| `src/tools.ts` | 工具注册和组装 |
| `src/utils/permissions/classifierDecision.ts` | 自动分类器白名单 |
| `src/utils/permissions/permissionRuleParser.ts` | 旧名映射（KillShell → TaskStop） |
| `src/coordinator/coordinatorMode.ts` | Coordinator 模式系统提示词 |

### 4.5 UI 组件

| 文件 | 职责 |
|------|------|
| `src/components/tasks/BackgroundTasksDialog.tsx` | 后台任务列表，调用 killShellTask |
| `src/components/tasks/ShellDetailDialog.tsx` | Shell 任务详情，支持 "x" 键停止 |
| `src/components/agents/ToolSelector.tsx` | 工具选择器，将 TaskStop 归类为只读工具 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖图

```
TaskStopTool.ts
├── stopTask.ts
│   ├── Task.ts (类型)
│   ├── tasks.ts (getTaskByType)
│   ├── sdkEventQueue.ts (emitTaskTerminatedSdk)
│   └── LocalShellTask/guards.ts (isLocalShellTask)
├── Tool.ts (buildTool, ToolDef)
└── lazySchema.ts (Zod schema)

stopTask.ts
├── LocalShellTask/killShellTasks.ts (killTask)
├── LocalAgentTask/LocalAgentTask.tsx (killAsyncAgent)
└── RemoteAgentTask/RemoteAgentTask.tsx (RemoteAgentTask.kill)
```

### 5.2 外部交互

| 交互方 | 交互方式 | 说明 |
|--------|----------|------|
| LLM | ToolUse | 通过 `TaskStop` 或 `KillShell` 调用 |
| SDK | 控制请求 | `stop_task` 控制请求也路由到 stopTask.ts |
| UI | 快捷键/按钮 | BackgroundTasksDialog、ShellDetailDialog 支持停止 |
| Coordinator | 工具调用 | Coordinator 使用 TaskStop 停止工作进程 |
| 远程 CCR | API 调用 | RemoteAgentTask.kill() 调用 archiveRemoteSession() |

### 5.3 向后兼容

```typescript
// 1. 别名支持
aliases: ['KillShell']

// 2. 参数兼容
inputSchema: {
  task_id: z.string().optional(),  // 新参数
  shell_id: z.string().optional(),  // 旧参数（KillShell 使用）
}

// 3. 权限规则映射
// src/utils/permissions/permissionRuleParser.ts
const LEGACY_TOOL_NAME_ALIASES: Record<string, string> = {
  KillShell: TASK_STOP_TOOL_NAME,  // 'KillShell' → 'TaskStop'
  // ...
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 竞态条件

```typescript
// RemoteAgentTask 轮询中的竞态处理
updateTaskState<RemoteAgentTaskState>(taskId, context.setAppState, prevTask => {
  if (prevTask.status !== 'running') {
    raceTerminated = true  // TaskStopTool 已经停止了任务
    return prevTask
  }
  // ... 更新状态
})
if (raceTerminated) return  // 放弃当前轮询结果
```

**风险**: 轮询和 TaskStopTool 可能同时操作同一任务，需要仔细处理状态检查。

#### 6.1.2 通知重复/丢失

- **重复**: 如果 `notified` 标志未正确设置，可能同时收到 TaskStopTool 结果和任务完成通知
- **丢失**: 如果 `emitTaskTerminatedSdk` 未被调用，SDK 消费者可能看不到任务终止

#### 6.1.3 远程会话泄漏

```typescript
// RemoteAgentTask.kill() 必须归档远程会话
if (sessionId) {
  void archiveRemoteSession(sessionId).catch(...)
}
```

如果归档失败，远程会话可能继续消耗云资源。

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| 任务不存在 | 返回错误：`No task found with ID: xxx` |
| 任务非运行状态 | 返回错误：`Task xxx is not running (status: completed)` |
| 不支持的任务类型 | 抛出 `StopTaskError` with code `unsupported_type` |
| 重复停止同一任务 | 第二次返回错误（状态已变为 killed） |
| 停止已完成的任务 | 返回错误（状态检查失败） |

### 6.3 改进建议

#### 6.3.1 增强错误信息

当前错误信息较为简单，可以增加更多上下文：

```typescript
// 建议改进
throw new StopTaskError(
  `Task ${taskId} (${task.description}) cannot be stopped: ` +
  `status=${task.status}, type=${task.type}, ` +
  `runningTime=${Date.now() - task.startTime}ms`,
  'not_running'
)
```

#### 6.3.2 批量停止支持

当前只支持单个任务停止，可以考虑支持批量停止：

```typescript
// 潜在改进
inputSchema: {
  task_id: z.string().optional(),
  task_ids: z.array(z.string()).optional(),  // 新增
  agent_id: z.string().optional(),            // 停止某 agent 的所有任务
}
```

#### 6.3.3 停止原因追踪

当前停止后无法区分是用户主动停止还是系统清理：

```typescript
// 建议改进
type TaskStateBase = {
  // ...
  stoppedBy?: 'user' | 'coordinator' | 'cleanup' | 'parent_exit'
  stopReason?: string
}
```

#### 6.3.4 优雅停止超时

当前 `kill()` 是同步的，对于某些任务可能需要优雅停止超时机制：

```typescript
async kill(taskId: string, setAppState: SetAppState, timeoutMs = 5000): Promise<void> {
  // 1. 发送优雅停止信号
  // 2. 等待 timeoutMs
  // 3. 强制终止
}
```

#### 6.3.5 测试覆盖

当前未发现针对 TaskStopTool 的单元测试，建议增加：

```typescript
// 建议测试用例
describe('TaskStopTool', () => {
  it('should stop a running shell task')
  it('should stop a running agent task')
  it('should return error for non-existent task')
  it('should return error for already completed task')
  it('should handle KillShell alias')
  it('should suppress duplicate notifications')
  it('should emit SDK event for shell task')
})
```

---

## 7. 总结

TaskStopTool 是 Claude Code 后台任务管理的核心组件，通过统一的接口支持多种任务类型的停止操作。其设计考虑了：

1. **向后兼容**: 保留 `KillShell` 别名和 `shell_id` 参数
2. **并发安全**: 允许多个停止请求并行执行
3. **通知一致性**: 通过 `notified` 标志和 SDK 事件确保通知不重复、不丢失
4. **资源清理**: 确保进程、远程会话、磁盘输出都被正确清理

在 Coordinator 模式下，TaskStopTool 是协调器控制工作进程生命周期的关键工具，与 `AgentTool` 和 `SendMessageTool` 共同构成完整的任务管理闭环。
