# src/tasks 目录深度研究文档

## 1. 场景与职责

`src/tasks` 目录是 Claude Code 的任务管理核心模块，负责统一管理和协调各类后台任务的完整生命周期。该模块作为系统的基础架构组件，支撑着多种任务类型的创建、执行、监控和终止。

### 1.1 核心职责

- **任务生命周期管理**：统一管理任务的创建、运行、暂停、恢复、完成和终止
- **后台执行支持**：支持将前台任务转为后台运行（Ctrl+B 快捷键）
- **状态持久化**：通过磁盘输出文件和元数据存储实现任务状态恢复
- **跨会话恢复**：支持 `--resume` 模式下的远程任务重连
- **通知机制**：任务完成/失败时向主会话发送通知

### 1.2 业务场景

| 场景 | 说明 |
|------|------|
| 后台 Bash 执行 | 长时间运行的 shell 命令（如构建、测试） |
| 本地 Agent 任务 | 通过 AgentTool 启动的子代理任务 |
| 远程 Agent 任务 | 在 Claude.ai 云端执行的远程会话 |
| 主会话后台化 | 用户通过 Ctrl+B 将当前查询转为后台运行 |
| 进程内队友 | 同进程内的多代理协作（Swarm 模式） |
| Dream 任务 | 自动内存整合子代理（auto-dream） |

---

## 2. 功能点目的

### 2.1 任务类型体系

```
TaskType = 'local_bash' | 'local_agent' | 'remote_agent' | 
           'in_process_teammate' | 'local_workflow' | 'monitor_mcp' | 'dream'
```

| 任务类型 | 对应文件 | 核心目的 |
|----------|----------|----------|
| `local_bash` | `LocalShellTask/LocalShellTask.tsx` | 本地 shell 命令的后台执行 |
| `local_agent` | `LocalAgentTask/LocalAgentTask.tsx` | 本地子代理任务管理 |
| `remote_agent` | `RemoteAgentTask/RemoteAgentTask.tsx` | 远程 Claude.ai 会话管理 |
| `in_process_teammate` | `InProcessTeammateTask/` | 进程内多代理协作 |
| `dream` | `DreamTask/DreamTask.ts` | 自动内存整合任务展示 |

### 2.2 核心功能模块

#### 2.2.1 任务注册与状态管理 (`types.ts`, `utils/task/framework.ts`)

- **统一状态类型**：`TaskState` 联合类型涵盖所有任务状态
- **后台任务识别**：`isBackgroundTask()` 函数判断任务是否应显示在后台指示器中
- **状态更新框架**：`updateTaskState()` 提供类型安全的状态更新
- **任务注册**：`registerTask()` 统一处理任务注册和 SDK 事件发射

#### 2.2.2 任务终止 (`stopTask.ts`)

- **统一终止接口**：`stopTask()` 函数支持通过任务 ID 终止任何类型的运行中任务
- **错误分类**：`StopTaskError` 区分 `not_found`/`not_running`/`unsupported_type`
- **通知抑制**：LocalShellTask 终止时抑制 exit code 137 通知噪音

#### 2.2.3 后台任务标签 (`pillLabel.ts`)

- **统一标签生成**：`getPillLabel()` 为 footer pill 和 transcript 生成一致的标签
- **类型感知**：根据任务类型显示 "1 shell" / "1 local agent" / "1 cloud session" 等
- **Ultraplan 状态**：支持显示 ◇/◆ 钻石图标表示计划状态

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 基础任务状态 (`Task.ts`)

```typescript
export type TaskStateBase = {
  id: string                    // 任务唯一标识
  type: TaskType               // 任务类型
  status: TaskStatus           // pending/running/completed/failed/killed
  description: string          // 任务描述
  toolUseId?: string           // 关联的工具调用 ID
  startTime: number            // 开始时间戳
  endTime?: number             // 结束时间戳
  outputFile: string           // 输出文件路径
  outputOffset: number         // 已读取的输出偏移量
  notified: boolean            // 是否已发送通知
}
```

#### 3.1.2 LocalAgentTask 状态扩展

```typescript
export type LocalAgentTaskState = TaskStateBase & {
  type: 'local_agent'
  agentId: string              // 代理 ID
  prompt: string               // 任务提示
  selectedAgent?: AgentDefinition  // 选中的代理定义
  agentType: string            // 代理类型
  abortController?: AbortController  // 用于取消任务
  progress?: AgentProgress     // 进度信息
  isBackgrounded: boolean      // 是否已后台化
  pendingMessages: string[]    // 待处理消息队列
  retain: boolean              // UI 是否持有此任务
  diskLoaded: boolean          // 是否已从磁盘加载
  evictAfter?: number          // 驱逐截止时间
}
```

#### 3.1.3 LocalShellTask 状态扩展

```typescript
export type LocalShellTaskState = TaskStateBase & {
  type: 'local_bash'
  command: string              // 执行的命令
  result?: { code: number; interrupted: boolean }
  shellCommand: ShellCommand | null  // ShellCommand 实例
  isBackgrounded: boolean
  agentId?: AgentId            // 创建此任务的代理
  kind?: 'bash' | 'monitor'    // 任务种类
}
```

### 3.2 关键流程

#### 3.2.1 任务创建流程

```
调用方 (AgentTool/BashTool)
    ↓
registerAsyncAgent() / spawnShellTask()
    ↓
initTaskOutputAsSymlink() - 初始化输出文件
    ↓
createTaskStateBase() - 创建基础状态
    ↓
registerTask() - 注册到 AppState
    ↓
emit SDK 'task_started' 事件
```

#### 3.2.2 任务后台化流程

```
用户按 Ctrl+B
    ↓
backgroundAll() (LocalShellTask.tsx)
    ↓
遍历所有前台任务
    ↓
backgroundTask() / backgroundAgentTask()
    ↓
1. 调用 shellCommand.background() 解除 UI 绑定
2. 更新 isBackgrounded = true
3. 启动 stall watchdog（检测交互式输入等待）
4. 设置结果处理器
```

#### 3.2.3 任务终止流程

```
stopTask(taskId, context)
    ↓
查找任务 → 检查状态 → 获取 Task 实现
    ↓
taskImpl.kill(taskId, setAppState)
    ↓
updateTaskState() 更新状态为 'killed'
    ↓
调用 abortController?.abort()
    ↓
清理资源 (unregisterCleanup, evictTaskOutput)
    ↓
emit SDK 'task_terminated' 事件
```

#### 3.2.4 远程任务轮询流程 (`RemoteAgentTask`)

```
registerRemoteAgentTask()
    ↓
persistRemoteAgentMetadata() - 持久化到 sidecar
    ↓
startRemoteSessionPolling() - 启动轮询
    ↓
每 POLL_INTERVAL_MS (1s):
    - pollRemoteSessionEvents() 获取新事件
    - 更新 accumulatedLog
    - 检查完成条件 (result/sessionDone/timeout)
    - 更新任务状态
    - 发送通知
```

### 3.3 协议与接口

#### 3.3.1 Task 接口 (`Task.ts`)

```typescript
export type Task = {
  name: string
  type: TaskType
  kill(taskId: string, setAppState: SetAppState): Promise<void>
}
```

所有任务类型必须实现此接口，提供终止能力。

#### 3.3.2 任务通知 XML 协议

任务完成时发送的 XML 格式通知：

```xml
<task_notification>
  <task_id>{taskId}</task_id>
  <tool_use_id>{toolUseId}</tool_use_id>
  <output_file>{outputPath}</output_file>
  <status>completed|failed|killed</status>
  <summary>任务描述和结果</summary>
  <result>...</result>  <!-- 可选 -->
  <usage>...</usage>    <!-- 可选 -->
</task_notification>
```

#### 3.3.3 SDK 事件协议

```typescript
// task_started 事件
{
  type: 'system'
  subtype: 'task_started'
  task_id: string
  tool_use_id?: string
  description: string
  task_type: TaskType
  workflow_name?: string
  prompt?: string
}

// task_terminated 事件
{
  type: 'system'
  subtype: 'task_terminated'
  task_id: string
  status: 'completed' | 'failed' | 'stopped'
  tool_use_id?: string
  summary?: string
}
```

### 3.4 磁盘输出管理

#### 3.4.1 DiskTaskOutput 类 (`utils/task/diskOutput.ts`)

- **安全写入**：使用 `O_NOFOLLOW` 防止符号链接攻击
- **队列批处理**：批量写入减少 I/O 开销
- **磁盘上限**：5GB 上限防止磁盘耗尽
- **内存优化**：使用 `.splice()` 及时释放已写入数据

```typescript
export class DiskTaskOutput {
  #queue: string[] = []        // 写入队列
  #bytesWritten = 0            // 已写字节数
  #capped = false              // 是否已达上限
  
  append(content: string): void
  flush(): Promise<void>
  cancel(): void
}
```

#### 3.4.2 输出文件路径

```
{projectTempDir}/{sessionId}/tasks/{taskId}.output
```

会话 ID 隔离确保并发会话不会相互覆盖。

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件结构

```
src/tasks/
├── types.ts                    # TaskState 联合类型和 isBackgroundTask
├── stopTask.ts                 # 统一任务终止逻辑
├── pillLabel.ts                # Footer pill 标签生成
├── LocalMainSessionTask.ts     # 主会话后台化
├── tasks.ts                    # 任务注册表 (getAllTasks, getTaskByType)
│
├── LocalShellTask/
│   ├── LocalShellTask.tsx      # Bash 任务实现 (523 lines)
│   ├── guards.ts               # LocalShellTaskState 类型守卫
│   └── killShellTasks.ts       # 纯函数 kill 辅助
│
├── LocalAgentTask/
│   └── LocalAgentTask.tsx      # 本地 Agent 任务 (683 lines)
│
├── RemoteAgentTask/
│   └── RemoteAgentTask.tsx     # 远程 Agent 任务 (856 lines)
│
├── InProcessTeammateTask/
│   ├── InProcessTeammateTask.tsx  # 进程内队友管理
│   └── types.ts                # Teammate 状态类型定义
│
└── DreamTask/
    └── DreamTask.ts            # Dream 任务 UI 展示
```

### 4.2 关键代码路径

#### 4.2.1 任务创建路径

| 起点 | 路径 | 终点 |
|------|------|------|
| `AgentTool.tsx:466` | `registerAsyncAgent()` | `LocalAgentTask.tsx:466-515` |
| `BashTool.tsx:XXX` | `spawnShellTask()` | `LocalShellTask.tsx:180-252` |
| `commands/ultraplan.tsx` | `registerRemoteAgentTask()` | `RemoteAgentTask.tsx:386-466` |

#### 4.2.2 任务终止路径

| 起点 | 路径 | 终点 |
|------|------|------|
| `TaskStopTool.ts` | `stopTask()` | `stopTask.ts:38-100` |
| `stopTask.ts:65` | `taskImpl.kill()` | 各 Task 实现 |
| `LocalShellTask.tsx:176-178` | `killTask()` | `killShellTasks.ts:16-46` |

#### 4.2.3 后台化路径

| 起点 | 路径 | 终点 |
|------|------|------|
| `SessionBackgroundHint.tsx` | `backgroundAll()` | `LocalShellTask.tsx:390-410` |
| `UI.tsx` (Ctrl+B) | `backgroundAll()` | `LocalShellTask.tsx:390-410` |

#### 4.2.4 状态更新路径

| 起点 | 路径 | 终点 |
|------|------|------|
| 各任务实现 | `updateTaskState()` | `utils/task/framework.ts:48-72` |
| `framework.ts:77` | `registerTask()` | 更新 AppState.tasks |

### 4.3 重要常量

```typescript
// framework.ts
const POLL_INTERVAL_MS = 1000           // 轮询间隔
const STOPPED_DISPLAY_MS = 3000         // 终止任务显示时长
const PANEL_GRACE_MS = 30000            // 面板任务宽限期

// diskOutput.ts
const MAX_TASK_OUTPUT_BYTES = 5 * 1024 * 1024 * 1024  // 5GB 输出上限

// LocalShellTask.tsx
const STALL_CHECK_INTERVAL_MS = 5000    // 卡顿检测间隔
const STALL_THRESHOLD_MS = 45000        // 卡顿阈值

// RemoteAgentTask.tsx
const REMOTE_REVIEW_TIMEOUT_MS = 30 * 60 * 1000  // 30分钟超时
const STABLE_IDLE_POLLS = 5             // 稳定空闲轮询次数
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖图

```
src/tasks/
    ├── depends on → src/Task.ts (基础类型)
    ├── depends on → src/tasks.ts (任务注册表)
    ├── depends on → src/state/AppState.ts (全局状态)
    ├── depends on → src/utils/task/framework.ts (状态更新)
    ├── depends on → src/utils/task/diskOutput.ts (磁盘输出)
    └── depends on → src/utils/messageQueueManager.ts (通知队列)
```

### 5.2 主要调用方

| 调用方 | 用途 |
|--------|------|
| `tools/AgentTool/AgentTool.tsx` | 创建和管理 Agent 任务 |
| `tools/BashTool/BashTool.tsx` | 创建和管理 Shell 任务 |
| `commands/ultraplan.tsx` | 创建远程 Ultraplan 任务 |
| `screens/REPL.tsx` | 恢复远程任务、注入消息 |
| `components/tasks/BackgroundTaskStatus.tsx` | 显示后台任务状态 |
| `components/tasks/BackgroundTasksDialog.tsx` | 任务详情对话框 |
| `cli/print.ts` | 打印任务通知 |
| `tools/TaskStopTool/TaskStopTool.ts` | 终止任务 |

### 5.3 外部服务交互

#### 5.3.1 远程会话 API (`utils/teleport/`)

```typescript
// RemoteAgentTask 使用
fetchSession(sessionId)           // 获取会话状态
pollRemoteSessionEvents(sessionId, lastEventId)  // 轮询事件
archiveRemoteSession(sessionId)   // 归档会话
```

#### 5.3.2 会话存储 (`utils/sessionStorage.ts`)

```typescript
writeRemoteAgentMetadata(taskId, meta)  // 持久化远程任务元数据
listRemoteAgentMetadata()               // 列出持久化的任务
deleteRemoteAgentMetadata(taskId)       // 删除元数据
```

### 5.4 配置依赖

| 配置项 | 用途 |
|--------|------|
| `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS` | 禁用后台任务 |
| `CLAUDE_AUTO_BACKGROUND_TASKS` | 启用自动后台化 |
| `SESSION_INGRESS_URL` | 远程会话入口 URL |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 并发与竞态条件

**风险**：任务状态可能在异步操作期间发生变化。

```typescript
// RemoteAgentTask.tsx:693-719
updateTaskState<RemoteAgentTaskState>(taskId, context.setAppState, prevTask => {
  if (prevTask.status !== 'running') {
    raceTerminated = true
    return prevTask  // 检测到竞态，放弃更新
  }
  // ...
})
```

**缓解**：所有状态更新都使用函数式更新，并在更新前重新检查状态。

#### 6.1.2 内存泄漏风险

**风险**：`InProcessTeammateTask` 的 `task.messages` 可能无限增长。

**缓解**：已实现 `TEAMMATE_MESSAGES_UI_CAP = 50` 上限和 `appendCappedMessage()` 函数。

#### 6.1.3 磁盘空间耗尽

**风险**：长时间运行的任务可能产生大量输出。

**缓解**：`DiskTaskOutput` 实施 5GB 上限，超出后截断输出。

#### 6.1.4 符号链接攻击

**风险**：恶意代码可能创建符号链接指向敏感文件。

**缓解**：使用 `O_NOFOLLOW` 标志防止跟随符号链接。

### 6.2 边界情况

#### 6.2.1 任务 ID 冲突

- 使用 `randomBytes(8)` 和 36 字符字母表生成 8 位随机 ID
- 冲突概率：1/(36^8) ≈ 1/2.8万亿

#### 6.2.2 /clear 命令影响

- 背景任务输出文件通过 `initTaskOutputAsSymlink` 链接到独立路径
- 使用 `recordSidechainTranscript` 确保输出在 `/clear` 后仍然可访问

#### 6.2.3 会话恢复

- 远程任务元数据持久化到 sidecar
- 恢复时重新获取远程状态，已归档任务不恢复

### 6.3 改进建议

#### 6.3.1 架构层面

1. **统一任务存储**
   - 当前：任务状态分散在 AppState.tasks 和各组件中
   - 建议：考虑引入集中式任务存储，简化状态管理

2. **任务优先级**
   - 当前：所有任务平等调度
   - 建议：引入优先级机制，重要任务优先处理

3. **资源配额**
   - 当前：仅限制单个任务输出大小
   - 建议：引入全局资源配额（CPU、内存、磁盘）

#### 6.3.2 代码层面

1. **类型安全**
   - 当前：部分类型守卫使用 `typeof task === 'object'`
   - 建议：使用更严格的类型守卫，如 `zod` schema 验证

2. **错误处理**
   - 当前：部分异步错误仅记录日志
   - 建议：建立统一的错误恢复机制

3. **测试覆盖**
   - 当前：`src/tasks` 目录无直接测试文件
   - 建议：为核心逻辑添加单元测试

#### 6.3.3 性能优化

1. **轮询优化**
   - 当前：固定 1 秒轮询间隔
   - 建议：引入指数退避，空闲时降低轮询频率

2. **输出渲染**
   - 当前：每次轮询读取磁盘
   - 建议：引入内存缓存和文件监听

### 6.4 监控与可观测性

建议添加以下指标：

- 任务创建/完成/失败速率
- 平均任务执行时长
- 后台任务队列深度
- 磁盘输出大小分布
- 远程 API 调用延迟

---

## 附录：文件清单

| 文件 | 行数 | 描述 |
|------|------|------|
| `types.ts` | 46 | TaskState 联合类型定义 |
| `stopTask.ts` | 100 | 统一任务终止逻辑 |
| `pillLabel.ts` | 82 | Footer pill 标签生成 |
| `LocalMainSessionTask.ts` | 479 | 主会话后台化实现 |
| `tasks.ts` | 39 | 任务注册表 |
| `LocalShellTask/LocalShellTask.tsx` | 523 | Bash 任务实现 |
| `LocalShellTask/guards.ts` | 41 | 类型守卫 |
| `LocalShellTask/killShellTasks.ts` | 76 | Kill 辅助函数 |
| `LocalAgentTask/LocalAgentTask.tsx` | 683 | 本地 Agent 任务 |
| `RemoteAgentTask/RemoteAgentTask.tsx` | 856 | 远程 Agent 任务 |
| `InProcessTeammateTask/InProcessTeammateTask.tsx` | 126 | 进程内队友管理 |
| `InProcessTeammateTask/types.ts` | 121 | 队友类型定义 |
| `DreamTask/DreamTask.ts` | 157 | Dream 任务 |

**总计**：约 3,300 行核心任务管理代码
