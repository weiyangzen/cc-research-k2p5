# tasks.ts 研究文档

## 场景与职责

`tasks.ts` 是 Claude Code 的任务注册中心模块，负责管理和提供所有任务类型的统一访问接口。该模块采用与 `tools.ts` 类似的模式，通过特性开关（feature flags）实现条件任务注册，支持动态加载实验性任务类型。

**核心职责：**
- 定义所有可用任务的统一列表
- 通过特性开关控制实验性任务的启用
- 提供按类型查找任务的接口
- 避免循环依赖问题

## 功能点目的

### 1. 任务类型管理

Claude Code 支持多种后台任务类型：

| 任务类型 | 标识 | 描述 | 特性开关 |
|---------|------|------|---------|
| Local Shell | `local_bash` | 本地 shell 命令执行 | 始终启用 |
| Local Agent | `local_agent` | 本地 Agent 任务 | 始终启用 |
| Remote Agent | `remote_agent` | 远程 Agent 任务 | 始终启用 |
| Dream | `dream` | 内存整合子代理 | 始终启用 |
| Local Workflow | `local_workflow` | 本地工作流脚本 | `WORKFLOW_SCRIPTS` |
| Monitor MCP | `monitor_mcp` | MCP 监控任务 | `MONITOR_TOOL` |

### 2. 特性开关控制

使用 `bun:bundle` 的 `feature()` 函数实现条件编译：
- 特性关闭时，模块代码完全从构建中排除
- 避免外部构建包含内部/实验性功能
- 运行时检查确保类型安全

### 3. 循环依赖避免

采用函数返回数组模式而非顶层常量：
```typescript
// 避免：export const allTasks = [...]
// 采用：export function getAllTasks(): Task[] { ... }
```

原因：
- 任务模块之间可能存在相互引用
- 顶层常量可能在模块加载时触发循环依赖
- 函数延迟执行，避免加载时问题

## 具体技术实现

### 类型定义

```typescript
// 来自 Task.ts
export type Task = {
  name: string
  type: TaskType
  kill(taskId: string, setAppState: SetAppState): Promise<void>
}

// 来自 Task.ts
export type TaskType =
  | 'local_bash'
  | 'local_agent'
  | 'remote_agent'
  | 'in_process_teammate'
  | 'local_workflow'
  | 'monitor_mcp'
  | 'dream'
```

### 核心函数

#### `getAllTasks()`
```typescript
export function getAllTasks(): Task[] {
  const tasks: Task[] = [
    LocalShellTask,    // 本地 shell 任务
    LocalAgentTask,    // 本地 Agent 任务
    RemoteAgentTask,   // 远程 Agent 任务
    DreamTask,         // Dream 内存整合任务
  ]
  if (LocalWorkflowTask) tasks.push(LocalWorkflowTask)
  if (MonitorMcpTask) tasks.push(MonitorMcpTask)
  return tasks
}
```

特点：
- 每次调用创建新数组（避免共享可变状态）
- 条件添加特性任务
- 返回 `Task` 接口数组

#### `getTaskByType(type)`
```typescript
export function getTaskByType(type: TaskType): Task | undefined {
  return getAllTasks().find(t => t.type === type)
}
```

用途：
- 根据任务类型查找对应任务实现
- 主要用于 `kill` 操作分发

### 特性任务动态加载

```typescript
/* eslint-disable @typescript-eslint/no-require-imports */
const LocalWorkflowTask: Task | null = feature('WORKFLOW_SCRIPTS')
  ? require('./tasks/LocalWorkflowTask/LocalWorkflowTask.js').LocalWorkflowTask
  : null

const MonitorMcpTask: Task | null = feature('MONITOR_TOOL')
  ? require('./tasks/MonitorMcpTask/MonitorMcpTask.js').MonitorMcpTask
  : null
/* eslint-enable @typescript-eslint/no-require-imports */
```

技术要点：
1. **类型声明**：显式声明为 `Task | null`
2. **条件 require**：特性关闭时返回 `null`
3. **ESLint 禁用**：允许 require 导入（用于条件加载）
4. **路径**：使用 `.js` 扩展名（编译后模块）

## 关键代码路径与文件引用

### 导出内容
| 名称 | 类型 | 用途 |
|-----|------|------|
| `getAllTasks` | 函数 | 获取所有任务 |
| `getTaskByType` | 函数 | 按类型查找任务 |

### 依赖文件

**核心任务模块（始终加载）：**
- `src/tasks/DreamTask/DreamTask.ts`: `DreamTask`
- `src/tasks/LocalAgentTask/LocalAgentTask.tsx`: `LocalAgentTask`
- `src/tasks/LocalShellTask/LocalShellTask.tsx`: `LocalShellTask`
- `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx`: `RemoteAgentTask`

**条件任务模块（特性开关控制）：**
- `src/tasks/LocalWorkflowTask/LocalWorkflowTask.js`: `LocalWorkflowTask` (`WORKFLOW_SCRIPTS`)
- `src/tasks/MonitorMcpTask/MonitorMcpTask.js`: `MonitorMcpTask` (`MONITOR_TOOL`)

**类型定义：**
- `src/Task.ts`: `Task`, `TaskType`

### 调用方
- `src/tools.ts`: 工具注册（镜像模式）
- `src/commands.ts`: 命令注册
- `src/cli/print.ts`: CLI 打印模式
- `src/tasks/LocalMainSessionTask.ts`: 本地主会话任务
- `src/state/teammateViewHelpers.ts`: 队友视图辅助
- `src/entrypoints/agentSdkTypes.ts`: Agent SDK 类型
- `src/state/selectors.ts`: 状态选择器
- `src/state/AppStateStore.ts`: 应用状态存储
- `src/screens/REPL.tsx`: REPL 界面
- `src/tasks/stopTask.ts`: 任务停止
- `src/query/stopHooks.ts`: Stop Hooks
- `src/main.tsx`: 主入口
- `src/hooks/useScheduledTasks.ts`: 定时任务 hook
- `src/tools/BashTool/BashTool.tsx`: Bash 工具
- `src/hooks/useTeammateViewAutoExit.ts`: 队友视图自动退出
- `src/hooks/useTaskListWatcher.ts`: 任务列表监视
- `src/tools/BashTool/UI.tsx`: Bash UI
- `src/commands/review/reviewRemote.ts`: 远程审查
- `src/commands/tasks/tasks.tsx`: 任务命令
- `src/tools/TaskCreateTool/TaskCreateTool.ts`: 任务创建工具
- `src/hooks/useBackgroundTaskNavigation.ts`: 后台任务导航
- `src/tools/TaskUpdateTool/TaskUpdateTool.ts`: 任务更新工具
- `src/hooks/useCancelRequest.ts`: 取消请求
- `src/tools/TaskGetTool/TaskGetTool.ts`: 任务获取工具
- `src/hooks/useTasksV2.ts`: 任务 V2 hook
- `src/hooks/notifs/useTeammateShutdownNotification.ts`: 队友关闭通知
- `src/commands/clear/conversation.ts`: 清除对话
- `src/hooks/useInboxPoller.ts`: 收件箱轮询

## 依赖与外部交互

### 特性开关
- `WORKFLOW_SCRIPTS`: 本地工作流脚本任务
- `MONITOR_TOOL`: MCP 监控任务

### 任务接口契约

所有任务必须实现 `Task` 接口：
```typescript
type Task = {
  name: string           // 任务名称（用于日志/调试）
  type: TaskType         // 任务类型标识
  kill(taskId: string, setAppState: SetAppState): Promise<void>  // 终止任务
}
```

**注意**：`spawn` 和 `render` 方法曾被设计为任务接口的一部分，但在 #22546 中被移除，因为它们从未被多态调用。

### 与 Task.ts 的关系

`src/Task.ts` 定义：
- `TaskType` 联合类型
- `Task` 接口
- `TaskStateBase` 和任务状态类型
- `generateTaskId()` 等工具函数
- `isTerminalTaskStatus()` 状态检查

`tasks.ts` 专注于：
- 任务实例的聚合和发现
- 特性开关控制

## 风险、边界与改进建议

### 潜在风险

1. **特性开关不一致**
   - 运行时 `feature()` 和编译时条件可能不一致
   - 如果特性在运行时启用但模块未编译进构建，会报错
   - **缓解**：特性开关通常在构建时固定

2. **模块加载失败**
   - 动态 `require` 可能因文件不存在失败
   - 当前无错误处理
   - **建议**：添加 try-catch 并回退到 `null`

3. **性能考虑**
   - 每次调用 `getAllTasks()` 创建新数组
   - `getTaskByType` 线性搜索
   - **影响**：任务数量少（<10），可忽略

### 边界情况

1. **未知任务类型**
   - `getTaskByType` 返回 `undefined`
   - 调用方需要处理

2. **重复任务类型**
   - 如果两个任务声明相同 `type`
   - `getTaskByType` 返回第一个匹配
   - 无运行时检查防止重复

3. **特性开关动态变化**
   - `feature()` 在 `bun:bundle` 中通常是编译时常量
   - 不支持运行时切换

### 改进建议

1. **索引优化**
   ```typescript
   // 构建类型到任务的索引
   const taskByType = new Map<TaskType, Task>()
   
   export function getTaskByType(type: TaskType): Task | undefined {
     return taskByType.get(type)
   }
   
   // 初始化时构建
   getAllTasks().forEach(task => taskByType.set(task.type, task))
   ```

2. **验证和错误处理**
   ```typescript
   export function getAllTasks(): Task[] {
     const tasks: Task[] = []
     
     // 验证必需字段
     const validate = (task: Task) => {
       if (!task.type) throw new Error('Task missing type')
       if (!task.name) throw new Error('Task missing name')
       if (typeof task.kill !== 'function') {
         throw new Error(`Task ${task.name} missing kill method`)
       }
       return task
     }
     
     tasks.push(validate(LocalShellTask))
     // ...
     
     // 检查重复类型
     const types = new Set(tasks.map(t => t.type))
     if (types.size !== tasks.length) {
       throw new Error('Duplicate task types detected')
     }
     
     return tasks
   }
   ```

3. **不可变导出**
   ```typescript
   // 冻结任务列表防止意外修改
   export function getAllTasks(): readonly Task[] {
     return Object.freeze([...])
   }
   ```

4. **文档生成**
   ```typescript
   // 添加元数据支持自动生成文档
   export type TaskMetadata = {
     type: TaskType
     name: string
     description: string
     experimental?: boolean
     featureFlag?: string
   }
   
   export function getAllTaskMetadata(): TaskMetadata[] { ... }
   ```

5. **懒加载优化**
   ```typescript
   // 当前所有核心任务在模块加载时导入
   // 可考虑延迟加载非关键任务
   let localShellTaskCache: Task | null = null
   
   function getLocalShellTask(): Task {
     if (!localShellTaskCache) {
       localShellTaskCache = require('./tasks/LocalShellTask/LocalShellTask.tsx').LocalShellTask
     }
     return localShellTaskCache
   }
   ```

### 架构一致性

`tasks.ts` 与 `tools.ts` 遵循相同模式：
- 条件特性加载
- 函数返回数组避免循环依赖
- 统一的查找接口

这种一致性：
- 降低学习成本
- 便于代码生成和模板
- 支持统一的 UI 展示（任务列表、工具列表）

### 测试建议

1. **单元测试**
   ```typescript
   test('getAllTasks returns all enabled tasks', () => {
     const tasks = getAllTasks()
     expect(tasks.some(t => t.type === 'local_bash')).toBe(true)
     // 特性开关关闭时：
     // expect(tasks.some(t => t.type === 'local_workflow')).toBe(false)
   })
   
   test('getTaskByType finds task by type', () => {
     const task = getTaskByType('dream')
     expect(task?.name).toBe('DreamTask')
   })
   
   test('getTaskByType returns undefined for unknown type', () => {
     const task = getTaskByType('unknown' as TaskType)
     expect(task).toBeUndefined()
   })
   ```

2. **集成测试**
   - 验证所有任务实现 `kill` 方法
   - 验证任务类型唯一性
   - 测试特性开关切换行为
