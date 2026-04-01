# LocalShellTask 研究文档

## 1. 场景与职责

### 1.1 核心定位

`LocalShellTask` 是 Claude Code CLI 中负责管理**本地 Shell 命令后台任务**的核心模块。它提供了完整的生命周期管理，包括：

- **前台任务注册**：长时间运行的命令可注册为前台任务，支持后续后台化
- **后台任务执行**：将 Shell 命令转为后台运行，不阻塞主会话
- **任务监控与通知**：任务完成/失败时向用户发送通知
- **任务终止**：支持用户或系统自动终止正在运行的任务
- **交互式输入检测**：检测命令是否卡在等待用户输入的状态

### 1.2 使用场景

| 场景 | 说明 |
|------|------|
| 显式后台执行 | 用户通过 `run_in_background: true` 显式要求后台运行 |
| 超时自动后台化 | 命令执行超时时自动转为后台（避免阻塞）|
| 助手模式自动后台化 | KAIROS 助手模式下，阻塞命令运行 15 秒后自动后台化 |
| 用户手动后台化 | 用户按 `Ctrl+B` 将前台任务转为后台 |
| Agent 子任务 | Agent 工具启动的 Shell 命令作为子任务运行 |
| Monitor 工具 | 监控类脚本使用 `kind: 'monitor'` 变体 |

### 1.3 架构位置

```
BashTool/PowerShellTool (工具层)
         ↓
    Shell.ts (执行层) → ShellCommand.ts (命令封装)
         ↓
   LocalShellTask (任务管理层) ←→ TaskOutput (输出管理)
         ↓
   AppState.tasks (状态存储) ←→ UI 组件 (进度显示)
```

---

## 2. 功能点目的

### 2.1 文件职责矩阵

| 文件 | 职责 |
|------|------|
| `LocalShellTask.tsx` | 主模块：任务注册、后台化、通知、状态管理 |
| `guards.ts` | 类型定义与类型守卫：任务状态结构、类型判断 |
| `killShellTasks.ts` | 终止逻辑：单个任务终止、Agent 退出时批量终止 |

### 2.2 核心功能详解

#### 2.2.1 任务注册与后台化

```typescript
// 直接启动为后台任务
spawnShellTask(input, context) → TaskHandle

// 先注册为前台任务（用于长时间运行命令）
registerForeground(input, setAppState, toolUseId) → taskId

// 将已注册的前台任务转为后台
backgroundTask(taskId, getAppState, setAppState) → boolean

// 批量后台化所有前台任务（Ctrl+B 处理）
backgroundAll(getAppState, setAppState) → void

// 检查是否存在可后台化的前台任务
hasForegroundTasks(state) → boolean
```

#### 2.2.2 任务终止

```typescript
// 终止单个任务
killTask(taskId, setAppState) → void

// Agent 退出时终止其所有 Shell 任务（防止僵尸进程）
killShellTasksForAgent(agentId, getAppState, setAppState) → void
```

#### 2.2.3 停滞检测（Stall Detection）

当后台任务输出停止增长时，检测是否卡在交互式输入等待状态：

```typescript
// 检测提示符模式
looksLikePrompt(tail: string): boolean

// 启动停滞监控定时器
startStallWatchdog(taskId, description, kind, toolUseId, agentId) → () => void
```

检测的提示符模式包括：
- `(y/n)`, `[y/n]`, `(yes/no)` - 确认提示
- `Do you|Would you|Shall I|Are you sure|Ready to` - 问题提示
- `Press (any key|Enter)`, `Continue?`, `Overwrite?` - 操作提示

#### 2.2.4 任务通知

```typescript
// 发送任务完成/失败/终止通知
enqueueShellNotification(taskId, description, status, exitCode, setAppState, toolUseId, kind, agentId) → void

// 标记任务已通知（用于竞态条件处理）
markTaskNotified(taskId, setAppState) → void
```

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 任务状态 (LocalShellTaskState)

```typescript
// src/tasks/LocalShellTask/guards.ts
type LocalShellTaskState = TaskStateBase & {
  type: 'local_bash'           // 任务类型标识
  command: string              // 执行的命令
  result?: {                   // 执行结果（完成后填充）
    code: number
    interrupted: boolean
  }
  completionStatusSentInAttachment: boolean  // SDK 附件标记
  shellCommand: ShellCommand | null          // 运行时命令引用
  unregisterCleanup?: () => void             // 清理注册器
  cleanupTimeoutId?: NodeJS.Timeout          // 清理超时
  lastReportedTotalLines: number             // 进度追踪
  isBackgrounded: boolean                    // 是否已后台化
  agentId?: AgentId                          // 所属 Agent
  kind?: 'bash' | 'monitor'                  // 任务变体
}
```

#### 3.1.2 基础任务状态 (TaskStateBase)

```typescript
// src/Task.ts
type TaskStateBase = {
  id: string                   // 任务 ID（如 bxxxxx）
  type: TaskType               // 任务类型
  status: TaskStatus           // pending/running/completed/failed/killed
  description: string          // 任务描述
  toolUseId?: string           // 关联的工具使用 ID
  startTime: number            // 开始时间戳
  endTime?: number             // 结束时间戳
  outputFile: string           // 输出文件路径
  outputOffset: number         // 读取偏移量
  notified: boolean            // 是否已发送通知
}
```

### 3.2 关键流程

#### 3.2.1 后台任务启动流程

```
spawnShellTask()
    ↓
生成 taskId（来自 ShellCommand.taskOutput.taskId）
    ↓
注册 cleanup 函数（进程退出时自动 kill）
    ↓
创建 LocalShellTaskState（status='running', isBackgrounded=true）
    ↓
registerTask() → 写入 AppState.tasks
    ↓
shellCommand.background(taskId) → 标记 ShellCommand 为后台状态
    ↓
启动 stallWatchdog（检测交互式输入等待）
    ↓
等待 shellCommand.result Promise
    ↓
完成后更新状态（status='completed'|'failed'）
    ↓
发送任务通知
    ↓
evictTaskOutput() → 清理输出缓冲区
```

#### 3.2.2 前台转后台流程

```
registerForeground()  // 命令运行 2 秒后显示 BackgroundHint 时调用
    ↓
创建 LocalShellTaskState（isBackgrounded=false）
    ↓
用户按 Ctrl+B 或超时触发
    ↓
backgroundTask() / backgroundExistingForegroundTask()
    ↓
shellCommand.background(taskId) → 状态转为 'backgrounded'
    ↓
更新 AppState（isBackgrounded=true）
    ↓
启动 stallWatchdog
    ↓
设置 result Promise 回调（与 spawnShellTask 相同）
```

#### 3.2.3 任务终止流程

```
killTask()
    ↓
updateTaskState() 内执行：
    - 调用 shellCommand.kill() → tree-kill 发送 SIGKILL
    - 调用 shellCommand.cleanup() → 清理资源
    - 执行 unregisterCleanup()
    - 清除 cleanupTimeoutId
    - 设置 status='killed', notified=true
    ↓
evictTaskOutput() → 刷新并清理输出
```

### 3.3 协议与命令

#### 3.3.1 任务通知 XML 协议

任务完成时发送的 XML 通知格式：

```xml
<task_notification>
  <task_id>bxxxxx</task_id>
  <tool_use_id>toolu_xxxxx</tool_use_id>  <!-- 可选 -->
  <output_file>/path/to/task.output</output_file>
  <status>completed|failed|killed</status>
  <summary>Background command "description" completed (exit code 0)</summary>
</task_notification>
```

停滞检测通知（无 status 标签，避免被误判为完成）：

```xml
<task_notification>
  <task_id>bxxxxx</task_id>
  <output_file>/path/to/task.output</output_file>
  <summary>Background command "description" appears to be waiting for interactive input</summary>
</task_notification>
Last output:
[最后 1KB 输出内容]

The command is likely blocked on an interactive prompt...
```

#### 3.3.2 输出文件管理

- **路径**：`<project-temp-dir>/<session-id>/tasks/<task-id>.output`
- **安全**：使用 `O_NOFOLLOW` 标志防止符号链接攻击
- **大小限制**：5GB（`MAX_TASK_OUTPUT_BYTES`）
- **清理**：任务完成后通过 `evictTaskOutput()` 清理

### 3.4 关键常量

```typescript
// 停滞检测
const STALL_CHECK_INTERVAL_MS = 5_000      // 检查间隔
const STALL_THRESHOLD_MS = 45_000          // 输出停止阈值
const STALL_TAIL_BYTES = 1_024             // 检测时读取的尾部字节

// 输出限制
const MAX_TASK_OUTPUT_BYTES = 5 * 1024 * 1024 * 1024  // 5GB
const MAX_TASK_OUTPUT_BYTES_DISPLAY = '5GB'

// 后台任务摘要前缀（用于 UI 折叠）
const BACKGROUND_BASH_SUMMARY_PREFIX = 'Background command '
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件路径 | 行数 | 核心职责 |
|---------|------|---------|
| `src/tasks/LocalShellTask/LocalShellTask.tsx` | 523 | 主实现：任务生命周期、后台化、通知 |
| `src/tasks/LocalShellTask/guards.ts` | 41 | 类型定义与类型守卫 |
| `src/tasks/LocalShellTask/killShellTasks.ts` | 76 | 任务终止逻辑 |

### 4.2 调用方（入口点）

| 调用方 | 调用函数 | 场景 |
|--------|---------|------|
| `src/tools/BashTool/BashTool.tsx` | `spawnShellTask`, `registerForeground`, `backgroundExistingForegroundTask`, `markTaskNotified`, `unregisterForeground` | Bash 工具执行命令 |
| `src/tools/PowerShellTool/PowerShellTool.tsx` | 同上 | PowerShell 工具执行命令 |
| `src/components/SessionBackgroundHint.tsx` | `backgroundAll`, `hasForegroundTasks` | Ctrl+B 快捷键处理 |
| `src/components/tasks/BackgroundTasksDialog.tsx` | `LocalShellTask.kill` | UI 终止任务 |
| `src/tools/AgentTool/runAgent.ts` | `killShellTasksForAgent` | Agent 退出清理 |
| `src/tasks/stopTask.ts` | `isLocalShellTask` | 通用任务终止 |

### 4.3 被调用方（依赖）

| 被调用模块 | 用途 |
|-----------|------|
| `src/utils/ShellCommand.ts` | `ShellCommand` 类型与实现封装 |
| `src/utils/task/TaskOutput.ts` | 任务输出管理与轮询 |
| `src/utils/task/diskOutput.ts` | 输出文件路径与清理 |
| `src/utils/task/framework.ts` | `registerTask`, `updateTaskState` |
| `src/utils/messageQueueManager.ts` | `enqueuePendingNotification` |
| `src/utils/cleanupRegistry.ts` | `registerCleanup` |
| `src/services/PromptSuggestion/speculation.ts` | `abortSpeculation` |

### 4.4 关键代码片段

#### 4.4.1 任务注册（LocalShellTask.tsx:180-252）

```typescript
export async function spawnShellTask(
  input: LocalShellSpawnInput & { shellCommand: ShellCommand },
  context: TaskContext
): Promise<TaskHandle> {
  const { command, description, shellCommand, toolUseId, agentId, kind } = input
  const { setAppState } = context

  // TaskOutput owns the data — use its taskId
  const { taskOutput } = shellCommand
  const taskId = taskOutput.taskId

  const unregisterCleanup = registerCleanup(async () => {
    killTask(taskId, setAppState)
  })

  const taskState: LocalShellTaskState = {
    ...createTaskStateBase(taskId, 'local_bash', description, toolUseId),
    type: 'local_bash',
    status: 'running',
    command,
    completionStatusSentInAttachment: false,
    shellCommand,
    unregisterCleanup,
    lastReportedTotalLines: 0,
    isBackgrounded: true,
    agentId,
    kind
  }
  registerTask(taskState, setAppState)

  // Data flows through TaskOutput automatically
  shellCommand.background(taskId)
  
  const cancelStallWatchdog = startStallWatchdog(taskId, description, kind, toolUseId, agentId)
  
  void shellCommand.result.then(async result => {
    cancelStallWatchdog()
    await flushAndCleanup(shellCommand)
    // ... 状态更新与通知
  })
  
  return { taskId, cleanup: () => { unregisterCleanup() } }
}
```

#### 4.4.2 停滞检测（LocalShellTask.tsx:46-104）

```typescript
function startStallWatchdog(
  taskId: string,
  description: string,
  kind: BashTaskKind | undefined,
  toolUseId?: string,
  agentId?: AgentId
): () => void {
  if (kind === 'monitor') return () => {}  // Monitor 不检测
  
  const outputPath = getTaskOutputPath(taskId)
  let lastSize = 0
  let lastGrowth = Date.now()
  let cancelled = false
  
  const timer = setInterval(() => {
    void stat(outputPath).then(s => {
      if (s.size > lastSize) {
        lastSize = s.size
        lastGrowth = Date.now()
        return
      }
      if (Date.now() - lastGrowth < STALL_THRESHOLD_MS) return
      
      void tailFile(outputPath, STALL_TAIL_BYTES).then(({ content }) => {
        if (cancelled) return
        if (!looksLikePrompt(content)) {
          lastGrowth = Date.now()  // 重置计时器
          return
        }
        // 发送停滞通知
        cancelled = true
        clearInterval(timer)
        // ... 构建并发送通知
      })
    })
  }, STALL_CHECK_INTERVAL_MS)
  
  return () => { cancelled = true; clearInterval(timer) }
}
```

#### 4.4.3 任务终止（killShellTasks.ts:16-46）

```typescript
export function killTask(taskId: string, setAppState: SetAppStateFn): void {
  updateTaskState(taskId, setAppState, task => {
    if (task.status !== 'running' || !isLocalShellTask(task)) {
      return task
    }

    try {
      logForDebugging(`LocalShellTask ${taskId} kill requested`)
      task.shellCommand?.kill()      // tree-kill SIGKILL
      task.shellCommand?.cleanup()   // 清理资源
    } catch (error) {
      logError(error)
    }

    task.unregisterCleanup?.()
    if (task.cleanupTimeoutId) {
      clearTimeout(task.cleanupTimeoutId)
    }

    return {
      ...task,
      status: 'killed',
      notified: true,
      shellCommand: null,
      unregisterCleanup: undefined,
      cleanupTimeoutId: undefined,
      endTime: Date.now(),
    }
  })
  void evictTaskOutput(taskId)
}
```

---

## 5. 依赖与外部交互

### 5.1 模块依赖图

```
LocalShellTask/
├── LocalShellTask.tsx
│   ├── ../../constants/xml.js (XML 标签常量)
│   ├── ../../services/PromptSuggestion/speculation.js (推测取消)
│   ├── ../../state/AppState.js (状态类型)
│   ├── ../../Task.js (基础类型与工具函数)
│   ├── ../../types/ids.js (AgentId)
│   ├── ../../utils/cleanupRegistry.js (清理注册)
│   ├── ../../utils/fsOperations.js (tailFile)
│   ├── ../../utils/log.js (logError)
│   ├── ../../utils/messageQueueManager.js (通知队列)
│   ├── ../../utils/ShellCommand.js (ShellCommand 类型)
│   ├── ../../utils/task/diskOutput.js (输出文件管理)
│   ├── ../../utils/task/framework.js (任务框架)
│   ├── ../../utils/xml.js (XML 转义)
│   ├── ../LocalAgentTask/LocalAgentTask.js (Agent 任务交互)
│   ├── ../LocalMainSessionTask.js (主会话任务)
│   ├── ./guards.js (类型守卫)
│   └── ./killShellTasks.js (终止逻辑)
├── guards.ts
│   └── ../../Task.js (TaskStateBase)
└── killShellTasks.ts
    ├── ../../state/AppState.js
    ├── ../../types/ids.js
    ├── ../../utils/debug.js
    ├── ../../utils/log.js
    ├── ../../utils/messageQueueManager.js
    ├── ../../utils/task/diskOutput.js
    ├── ../../utils/task/framework.js
    └── ./guards.js
```

### 5.2 与 Agent 系统的交互

```
AgentTool/runAgent.ts
    ↓ 启动时
创建 Agent 上下文
    ↓ 执行中
Agent 调用 BashTool → 创建 LocalShellTask（agentId 指向父 Agent）
    ↓ Agent 退出时
killShellTasksForAgent(agentId) → 终止所有关联的 Shell 任务
```

此机制防止 Agent 启动的长时间运行脚本（如 `fake-logs.sh`）在 Agent 退出后成为僵尸进程。

### 5.3 与 UI 的交互

| UI 组件 | 交互 |
|--------|------|
| `SessionBackgroundHint.tsx` | Ctrl+B 触发 `backgroundAll()` |
| `BackgroundTasksDialog.tsx` | 显示任务列表，支持 `kill` 操作 |
| `ShellDetailDialog.tsx` | 显示 Shell 任务详情与输出 |
| `ShellProgress.tsx` | 显示任务状态（running/completed/failed/killed）|
| `BackgroundTask.tsx` | 通用后台任务显示组件 |

### 5.4 与 SDK 的交互

通过 `generateTaskAttachments()`（`src/utils/task/framework.ts`）向 SDK 发送任务状态更新：

```typescript
// 任务开始时
enqueueSdkEvent({
  type: 'system',
  subtype: 'task_started',
  task_id: task.id,
  // ...
})

// 任务终止时（stopTask.ts）
emitTaskTerminatedSdk(taskId, 'stopped', { toolUseId, summary })
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 竞态条件

**问题**：任务完成与后台化之间的竞态

```typescript
// BashTool.tsx:1047-1065
if (result.backgroundTaskId !== undefined) {
  markTaskNotified(result.backgroundTaskId, setAppState)
  // ... 修复结果，避免重复通知
}
```

**缓解**：`markTaskNotified()` 原子性地设置 `notified` 标志，`enqueueShellNotification()` 检查该标志避免重复。

#### 6.1.2 僵尸进程风险

**问题**：Agent 启动的后台脚本可能在 Agent 退出后继续运行

**缓解**：`killShellTasksForAgent()` 在 Agent 退出时批量终止关联任务，并清理消息队列中针对该 Agent 的通知。

#### 6.1.3 磁盘空间风险

**问题**：后台任务输出无限制增长可能填满磁盘

**缓解**：
- 文件模式：`ShellCommandImpl` 启动大小监控定时器，超过 5GB 自动 kill
- Pipe 模式：`DiskTaskOutput` 丢弃超出限制的块

#### 6.1.4 符号链接攻击

**问题**：恶意代码可能通过符号链接让 Claude Code 写入任意文件

**缓解**：
- 打开文件时使用 `O_NOFOLLOW` 标志
- 使用 `O_EXCL` 确保创建新文件

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| 命令在后台化前完成 | `unregisterForeground()` 清理前台注册，不发送后台通知 |
| 命令在停滞检测期间完成 | `cancelled` 标志阻止通知发送 |
| 输出文件被删除 | `getStdout()` 返回诊断信息而非空字符串 |
| 跨会话任务 | 输出目录包含 session ID，避免冲突 |
| `/clear` 后后台任务 | `initTaskOutputAsSymlink` 使用符号链接，支持会话切换 |

### 6.3 改进建议

#### 6.3.1 可观测性增强

- **建议**：添加任务生命周期指标（启动时间、后台化时间、完成时间）
- **位置**：`LocalShellTask.tsx` 的状态转换点

#### 6.3.2 停滞检测优化

- **建议**：支持更多交互式提示模式（如密码输入 `password:`）
- **当前**：仅检测特定的 Y/N 和确认提示

#### 6.3.3 资源限制细化

- **建议**：支持按任务类型设置不同的输出限制
- **场景**：Monitor 任务可能需要更大的输出缓冲区

#### 6.3.4 错误处理增强

- **建议**：在 `killTask()` 中添加更详细的错误分类
- **当前**：所有错误统一记录到 `logError`

#### 6.3.5 测试覆盖

- **建议**：添加以下场景的单元测试：
  - 前台任务在 `backgroundAll()` 调用前完成
  - 停滞检测触发通知后任务立即完成
  - `killShellTasksForAgent()` 同时终止多个任务
  - 输出文件在读取时被删除

### 6.4 技术债务

| 项目 | 说明 | 建议 |
|------|------|------|
| `kind: 'monitor'` 硬编码 | Monitor 工具与 Bash 工具共享任务类型 | 考虑分离为独立任务类型 |
| `type: 'local_bash'` 命名 | 历史遗留，实际支持多种 shell | 保持兼容性或添加别名 |
| 重复的通知逻辑 | `enqueueShellNotification` 与 `enqueueMainSessionNotification` 结构相似 | 提取通用函数 |

---

## 附录：相关文件清单

### 核心实现
- `src/tasks/LocalShellTask/LocalShellTask.tsx` (523 lines)
- `src/tasks/LocalShellTask/guards.ts` (41 lines)
- `src/tasks/LocalShellTask/killShellTasks.ts` (76 lines)

### 类型定义
- `src/Task.ts` - 基础任务类型
- `src/tasks/types.ts` - 任务联合类型

### 调用方
- `src/tools/BashTool/BashTool.tsx` - Bash 工具
- `src/tools/PowerShellTool/PowerShellTool.tsx` - PowerShell 工具
- `src/components/SessionBackgroundHint.tsx` - Ctrl+B 处理
- `src/components/tasks/BackgroundTasksDialog.tsx` - 任务管理 UI
- `src/tools/AgentTool/runAgent.ts` - Agent 退出清理
- `src/tasks/stopTask.ts` - 通用任务终止

### 依赖模块
- `src/utils/ShellCommand.ts` - Shell 命令封装
- `src/utils/task/TaskOutput.ts` - 输出管理
- `src/utils/task/diskOutput.ts` - 磁盘输出
- `src/utils/task/framework.ts` - 任务框架
- `src/utils/messageQueueManager.ts` - 消息队列
- `src/utils/cleanupRegistry.ts` - 清理注册

### UI 组件
- `src/components/tasks/ShellDetailDialog.tsx` - Shell 详情对话框
- `src/components/tasks/ShellProgress.tsx` - 进度显示
- `src/components/tasks/BackgroundTask.tsx` - 后台任务组件

### 工具函数
- `src/utils/collapseBackgroundBashNotifications.ts` - 通知折叠
- `src/tasks/pillLabel.ts` - 状态栏标签
