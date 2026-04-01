# src/utils/task 目录深度研究文档

## 1. 场景与职责

`src/utils/task` 目录是 Claude Code 任务系统的核心基础设施，负责管理所有异步任务（bash 命令、agent 任务、hooks 等）的输出捕获、存储、进度追踪和生命周期管理。

### 1.1 核心职责

| 职责 | 说明 |
|------|------|
| **输出捕获** | 捕获 shell 命令、agent 任务等的 stdout/stderr 输出 |
| **存储管理** | 支持内存缓冲和磁盘溢出两种模式，防止大输出耗尽内存 |
| **进度追踪** | 实时追踪任务输出的行数、字节数，支持 UI 进度展示 |
| **文件管理** | 管理任务输出文件的创建、写入、读取、清理 |
| **安全隔离** | 使用 O_NOFOLLOW 等安全标志防止符号链接攻击 |

### 1.2 使用场景

1. **Bash/PowerShell 命令执行** (`src/tools/BashTool`, `src/tools/PowerShellTool`)
2. **Agent 任务** (`src/tasks/LocalAgentTask`, `src/tasks/RemoteAgentTask`)
3. **Hooks 执行** (`src/utils/hooks.ts`)
4. **Shell 命令** (`src/utils/Shell.ts`, `src/utils/ShellCommand.ts`)
5. **工作流任务** (`src/tasks/LocalMainSessionTask`)

---

## 2. 功能点目的

### 2.1 TaskOutput 类 - 统一输出管理

`TaskOutput.ts` 中的 `TaskOutput` 类是任务输出的单一真相源，支持两种工作模式：

**File Mode（文件模式）**：
- 用于 bash 命令执行
- stdout/stderr 直接写入文件描述符，绕过 JS 层
- 通过轮询文件尾部获取进度
- `getStderr()` 返回空字符串（stderr 已混入输出文件）

**Pipe Mode（管道模式）**：
- 用于 hooks 执行
- 数据通过 `writeStdout()`/`writeStderr()` 流经 JS 层
- 内存缓冲，超出限制时溢出到磁盘

### 2.2 DiskTaskOutput 类 - 异步磁盘写入

`diskOutput.ts` 中的 `DiskTaskOutput` 类封装了异步磁盘写入逻辑：

- 使用扁平数组作为写入队列
- 单 drain 循环处理，避免链式 `.then()` 闭包导致的内存保留问题
- 支持 5GB 的磁盘上限保护
- 使用 `O_NOFOLLOW` 安全标志防止符号链接攻击

### 2.3 framework.ts - 任务状态管理

提供任务框架级别的功能：

- `registerTask()`: 在 AppState 中注册新任务
- `updateTaskState()`: 更新任务状态
- `pollTasks()`: 轮询运行中任务获取更新
- `generateTaskAttachments()`: 生成任务附件通知
- `evictTerminalTask()`: 清理已终止任务

### 2.4 outputFormatting.ts - 输出格式化

- `formatTaskOutput()`: 格式化任务输出，支持截断
- `getMaxTaskOutputLength()`: 获取最大输出长度限制（默认 32KB，上限 160KB）

### 2.5 sdkProgress.ts - SDK 进度事件

- `emitTaskProgress()`: 发射 `task_progress` SDK 事件
- 被后台 agent 和工作流共享使用

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 任务输出创建流程

```
1. 生成任务 ID (generateTaskId)
2. 创建 TaskOutput 实例
   - file mode: stdoutToFile=true, 输出到文件
   - pipe mode: stdoutToFile=false, 输出到内存
3. 注册到轮询注册表（如有 onProgress 回调）
4. 执行命令/任务
5. 获取输出 (getStdout/getStderr)
6. 清理资源 (clear/deleteOutputFile)
```

#### 3.1.2 内存溢出到磁盘流程

```
writeStdout/writeStderr 调用
    ↓
#writeBuffered 处理
    ↓
检查是否已溢出到磁盘 (#disk !== null)
    ↓ 是 → 直接追加到磁盘
    否 → 检查内存限制
              ↓ 超出限制
         #spillToDisk 调用
              ↓
    创建 DiskTaskOutput 实例
              ↓
    刷新现有缓冲区到磁盘
              ↓
    后续写入直接到磁盘
```

#### 3.1.3 文件模式进度轮询流程

```
React 组件挂载
    ↓
TaskOutput.startPolling(taskId)
    ↓
添加到 #activePolling Map
    ↓
启动全局轮询定时器 (1秒间隔)
    ↓
#tick 执行 → tailFile 读取文件尾部 4KB
    ↓
解析行数、计算进度统计
    ↓
调用 onProgress 回调
    ↓
React 组件更新 UI
```

### 3.2 数据结构

#### 3.2.1 TaskOutput 内部状态

```typescript
class TaskOutput {
  readonly taskId: string           // 任务唯一标识
  readonly path: string             // 输出文件路径
  readonly stdoutToFile: boolean    // 是否文件模式
  
  #stdoutBuffer: string             // stdout 内存缓冲区
  #stderrBuffer: string             // stderr 内存缓冲区
  #disk: DiskTaskOutput | null     // 磁盘输出实例
  #recentLines: CircularBuffer<string> // 最近 1000 行缓存
  #totalLines: number              // 总行数统计
  #totalBytes: number              // 总字节数统计
  #maxMemory: number               // 内存上限（默认 8MB）
  #onProgress: ProgressCallback | null // 进度回调
  
  // 类级别共享状态
  static #registry: Map<string, TaskOutput>     // 所有需要轮询的实例
  static #activePolling: Map<string, TaskOutput> // 当前正在轮询的实例
  static #pollInterval: ReturnType<typeof setInterval> | null
}
```

#### 3.2.2 DiskTaskOutput 内部状态

```typescript
class DiskTaskOutput {
  #path: string                    // 输出文件路径
  #fileHandle: FileHandle | null  // 文件句柄
  #queue: string[]                 // 写入队列
  #bytesWritten: number            // 已写字节数
  #capped: boolean                 // 是否已达 5GB 上限
  #flushPromise: Promise<void> | null
  #flushResolve: (() => void) | null
}
```

#### 3.2.3 TaskAttachment 类型

```typescript
type TaskAttachment = {
  type: 'task_status'
  taskId: string
  toolUseId?: string
  taskType: TaskType
  status: TaskStatus
  description: string
  deltaSummary: string | null  // 自上次附件以来的新输出
}
```

### 3.3 协议与命令

#### 3.3.1 任务通知 XML 协议

任务状态更新通过 XML 格式发送给模型：

```xml
<task_notification>
  <task_id>{taskId}</task_id>
  <tool_use_id>{toolUseId}</tool_use_id>
  <task_type>{taskType}</task_type>
  <output_file>{outputPath}</output_file>
  <status>{status}</status>
  <summary>Task "{description}" {statusText}</summary>
</task_notification>
```

#### 3.3.2 SDK 事件协议

```typescript
// TaskStartedEvent
type: 'system'
subtype: 'task_started'
task_id: string
tool_use_id?: string
description: string
task_type?: string

// TaskProgressEvent  
type: 'system'
subtype: 'task_progress'
task_id: string
usage: { total_tokens, tool_uses, duration_ms }
last_tool_name?: string
summary?: string

// TaskNotificationSdkEvent
type: 'system'
subtype: 'task_notification'
task_id: string
status: 'completed' | 'failed' | 'stopped'
output_file: string
summary: string
```

### 3.4 安全机制

#### 3.4.1 O_NOFOLLOW 保护

```typescript
const O_NOFOLLOW = fsConstants.O_NOFOLLOW ?? 0

// 打开文件时使用 O_NOFOLLOW 防止符号链接攻击
await open(
  outputPath,
  process.platform === 'win32'
    ? 'wx'  // Windows: 使用字符串标志
    : fsConstants.O_WRONLY |
        fsConstants.O_CREAT |
        fsConstants.O_EXCL |  // 确保创建新文件
        O_NOFOLLOW            // 不跟随符号链接
)
```

#### 3.4.2 5GB 磁盘上限保护

```typescript
export const MAX_TASK_OUTPUT_BYTES = 5 * 1024 * 1024 * 1024  // 5GB

append(content: string): void {
  if (this.#capped) return
  
  this.#bytesWritten += content.length
  if (this.#bytesWritten > MAX_TASK_OUTPUT_BYTES) {
    this.#capped = true
    this.#queue.push(`\n[output truncated: exceeded ${MAX_TASK_OUTPUT_BYTES_DISPLAY} disk cap]\n`)
  }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `TaskOutput.ts` | 统一输出管理 | `TaskOutput` 类 |
| `diskOutput.ts` | 磁盘写入管理 | `DiskTaskOutput` 类, `getTaskOutputPath`, `appendTaskOutput` |
| `framework.ts` | 任务框架 | `registerTask`, `updateTaskState`, `pollTasks` |
| `outputFormatting.ts` | 输出格式化 | `formatTaskOutput`, `getMaxTaskOutputLength` |
| `sdkProgress.ts` | SDK 进度 | `emitTaskProgress` |

### 4.2 关键代码路径

#### 4.2.1 Bash 命令执行路径

```
src/tools/BashTool/BashTool.tsx
    ↓ 创建 TaskOutput
src/utils/task/TaskOutput.ts
    ↓ 执行命令
src/utils/Shell.ts exec()
    ↓ 包装子进程
src/utils/ShellCommand.ts wrapSpawn()
    ↓ 文件模式写入
src/utils/task/diskOutput.ts (通过 TaskOutput.path)
    ↓ 获取输出
TaskOutput.getStdout() → readFileRange
```

#### 4.2.2 Hook 执行路径

```
src/utils/hooks.ts execCommandHook()
    ↓ 创建 TaskOutput (pipe mode)
new TaskOutput(`hook_${child.pid}`, null, false)  // stdoutToFile=false
    ↓ 包装子进程
wrapSpawn(child, signal, timeout, hookTaskOutput)
    ↓ StreamWrapper 接收数据
src/utils/ShellCommand.ts StreamWrapper
    ↓ 写入 TaskOutput
TaskOutput.writeStdout/writeStderr
    ↓ 内存溢出检查
#writeBuffered → #spillToDisk (如需要)
```

#### 4.2.3 Agent 任务路径

```
src/tasks/LocalAgentTask/LocalAgentTask.tsx
    ↓ 注册任务
src/utils/task/framework.ts registerTask()
    ↓ 创建输出文件
initTaskOutputAsSymlink() 或 initTaskOutput()
    ↓ 轮询输出
pollTasks() → getTaskOutputDelta()
    ↓ 生成通知
enqueueTaskNotification() → XML 格式
```

### 4.3 依赖文件

| 依赖文件 | 用途 |
|----------|------|
| `src/utils/CircularBuffer.ts` | 最近行缓存 |
| `src/utils/fsOperations.ts` | `readFileRange`, `tailFile` |
| `src/utils/shell/outputLimits.ts` | `getMaxOutputLength` |
| `src/utils/stringUtils.ts` | `safeJoinLines` |
| `src/utils/debug.ts` | `logForDebugging` |
| `src/utils/errors.ts` | `getErrnoCode` |
| `src/utils/log.ts` | `logError` |
| `src/utils/envValidation.ts` | `validateBoundedIntEnvVar` |
| `src/utils/permissions/filesystem.ts` | `getProjectTempDir` |
| `src/bootstrap/state.ts` | `getSessionId` |
| `src/utils/messageQueueManager.ts` | `enqueuePendingNotification` |
| `src/utils/sdkEventQueue.ts` | `enqueueSdkEvent` |

---

## 5. 依赖与外部交互

### 5.1 被调用方（调用 task 模块的代码）

#### 5.1.1 工具层

| 调用方 | 调用内容 | 用途 |
|--------|----------|------|
| `src/tools/BashTool/BashTool.tsx` | `TaskOutput`, `getTaskOutputPath` | Bash 命令执行 |
| `src/tools/PowerShellTool/PowerShellTool.tsx` | `TaskOutput`, `getTaskOutputPath` | PowerShell 命令执行 |
| `src/tools/TaskOutputTool/TaskOutputTool.tsx` | `getTaskOutput`, `updateTaskState`, `formatTaskOutput` | 获取任务输出 |
| `src/tools/AgentTool/AgentTool.tsx` | `getTaskOutputPath` | Agent 输出路径 |
| `src/tools/FileReadTool/UI.tsx` | `getTaskOutputDir` | 读取任务输出目录 |

#### 5.1.2 任务层

| 调用方 | 调用内容 | 用途 |
|--------|----------|------|
| `src/tasks/LocalShellTask/LocalShellTask.tsx` | `evictTaskOutput`, `getTaskOutputPath`, `registerTask`, `updateTaskState` | 本地 Shell 任务 |
| `src/tasks/LocalAgentTask/LocalAgentTask.tsx` | `evictTaskOutput`, `getTaskOutputPath`, `initTaskOutputAsSymlink`, `registerTask`, `updateTaskState`, `emitTaskProgress` | 本地 Agent 任务 |
| `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx` | `appendTaskOutput`, `evictTaskOutput`, `getTaskOutputPath`, `initTaskOutput`, `registerTask`, `updateTaskState` | 远程 Agent 任务 |
| `src/tasks/DreamTask/DreamTask.ts` | `registerTask`, `updateTaskState` | Dream 任务 |
| `src/tasks/LocalMainSessionTask.ts` | `evictTaskOutput`, `getTaskOutputPath`, `initTaskOutputAsSymlink`, `registerTask`, `updateTaskState` | 主会话任务 |

#### 5.1.3 工具层（其他）

| 调用方 | 调用内容 | 用途 |
|--------|----------|------|
| `src/utils/Shell.ts` | `getTaskOutputDir`, `TaskOutput` | Shell 执行 |
| `src/utils/ShellCommand.ts` | `MAX_TASK_OUTPUT_BYTES`, `TaskOutput` | 命令包装 |
| `src/utils/hooks.ts` | `TaskOutput` | Hook 执行 |
| `src/utils/swarm/spawnInProcess.ts` | `evictTaskOutput` | 进程内任务 |
| `src/utils/swarm/inProcessRunner.ts` | `evictTaskOutput`, `evictTerminalTask` | 进程内运行器 |
| `src/utils/attachments.ts` | `getTaskOutputPath` | 附件处理 |

#### 5.1.4 组件层

| 调用方 | 调用内容 | 用途 |
|--------|----------|------|
| `src/components/CoordinatorAgentStatus.tsx` | `evictTerminalTask` | 任务清理 |
| `src/components/tasks/ShellDetailDialog.tsx` | `getTaskOutputPath` | Shell 详情对话框 |
| `src/cli/print.ts` | `getRunningTasks` | CLI 打印 |
| `src/commands/ultraplan.tsx` | `updateTaskState` | Ultrplan 命令 |
| `src/commands/clear/conversation.ts` | `cleanupTaskOutput`, `getTaskOutputDir` | 清理命令 |
| `src/services/compact/prompt.ts` | `getTaskOutputPath` | 压缩服务 |

### 5.2 调用依赖（task 模块调用的代码）

```
task 模块
    ↓
src/utils/CircularBuffer.ts          # 最近行缓存
src/utils/fsOperations.ts            # 文件读写操作
src/utils/shell/outputLimits.ts      # 输出长度限制
src/utils/stringUtils.ts             # 字符串工具
src/utils/debug.ts                   # 调试日志
src/utils/errors.ts                  # 错误处理
src/utils/log.ts                     # 错误日志
src/utils/envValidation.ts           # 环境变量验证
src/utils/permissions/filesystem.ts  # 临时目录
src/bootstrap/state.ts               # Session ID
src/utils/messageQueueManager.ts     # 消息队列
src/utils/sdkEventQueue.ts           # SDK 事件队列
src/Task.ts                          # 任务类型定义
src/constants/xml.ts                 # XML 标签常量
src/state/AppState.ts                # 应用状态
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 并发会话冲突风险

**问题**：早期版本使用固定路径存储任务输出，并发会话可能互相删除对方的输出文件。

**缓解措施**：
- 使用 `getSessionId()` 隔离会话输出目录
- 路径格式：`{projectTempDir}/{sessionId}/tasks/{taskId}.output`

**代码**：
```typescript
export function getTaskOutputDir(): string {
  if (_taskOutputDir === undefined) {
    _taskOutputDir = join(getProjectTempDir(), getSessionId(), 'tasks')
  }
  return _taskOutputDir
}
```

#### 6.1.2 符号链接攻击风险

**问题**：攻击者可能在 tasks 目录创建符号链接指向任意文件，导致 Claude Code 写入敏感文件。

**缓解措施**：
- 使用 `O_NOFOLLOW` 标志打开文件
- 使用 `O_EXCL` 确保创建新文件

#### 6.1.3 磁盘耗尽风险

**问题**：后台任务可能无限写入输出文件，耗尽磁盘空间（历史上发生过 768GB 事件）。

**缓解措施**：
- 5GB 磁盘上限 (`MAX_TASK_OUTPUT_BYTES`)
- 后台任务文件大小监控 (`SIZE_WATCHDOG_INTERVAL_MS`)
- 超出限制时自动终止任务

#### 6.1.4 内存耗尽风险

**问题**：大输出可能耗尽 JS 堆内存。

**缓解措施**：
- 8MB 内存缓冲上限 (`DEFAULT_MAX_MEMORY`)
- 超出时自动溢出到磁盘

### 6.2 边界情况

#### 6.2.1 文件模式与管道模式差异

| 特性 | File Mode | Pipe Mode |
|------|-----------|-----------|
| 使用场景 | Bash 命令 | Hooks |
| stdout 流向 | 直接到文件 fd | 通过 JS 层 |
| stderr 获取 | 混入 stdout | 独立获取 |
| 进度获取 | 轮询文件尾部 | 实时回调 |
| 背景化支持 | 是 | 是（需 spill） |

#### 6.2.2 输出文件生命周期

```
小输出（≤ maxOutputLength）:
  创建 → 写入 → 读取 → 删除（outputFileRedundant=true）

大输出（> maxOutputLength）:
  创建 → 写入 → 读取部分 → 保留文件（outputFilePath 返回给调用方）

后台任务:
  创建 → 写入 → 背景化 → 继续写入 → 完成后清理
```

#### 6.2.3 跨平台差异

**Windows**：
- 使用字符串文件标志（`'w'`, `'wx'`, `'a'`）
- 数值标志可能通过 libuv 产生 `EINVAL`

**Unix**：
- 使用数值标志（`O_WRONLY | O_CREAT | O_APPEND | O_NOFOLLOW`）
- `O_APPEND` 保证写入原子性

### 6.3 改进建议

#### 6.3.1 监控与可观测性

1. **添加任务输出指标**：
   - 输出大小分布（内存/磁盘/截断）
   - 轮询延迟统计
   - 溢出频率

2. **增强调试信息**：
   - 记录模式切换（内存→磁盘）
   - 记录轮询开始/停止事件

#### 6.3.2 性能优化

1. **批量读取优化**：
   - 当前 `tailFile` 每次读取 4KB
   - 考虑根据输出速率动态调整

2. **减少轮询开销**：
   - 当前固定 1 秒轮询间隔
   - 考虑使用文件系统事件（如可用）

#### 6.3.3 代码结构改进

1. **分离关注点**：
   - `framework.ts` 目前混合了状态管理和通知逻辑
   - 考虑拆分为 `taskState.ts` 和 `taskNotifications.ts`

2. **统一错误处理**：
   - 当前错误处理分散在各处
   - 考虑引入统一的 TaskError 类型

#### 6.3.4 安全增强

1. **更严格的文件权限**：
   - 创建输出文件时使用 `0o600` 权限
   - 防止其他用户读取敏感输出

2. **路径遍历防护**：
   - 虽然 `O_NOFOLLOW` 防止了符号链接攻击
   - 建议添加额外的路径规范化验证

---

## 7. 附录

### 7.1 常量定义

| 常量 | 值 | 说明 |
|------|-----|------|
| `DEFAULT_MAX_MEMORY` | 8MB | 默认内存缓冲上限 |
| `POLL_INTERVAL_MS` | 1000ms | 进度轮询间隔 |
| `PROGRESS_TAIL_BYTES` | 4096 | 进度读取尾部字节数 |
| `MAX_TASK_OUTPUT_BYTES` | 5GB | 磁盘输出上限 |
| `SIZE_WATCHDOG_INTERVAL_MS` | 5000ms | 后台任务大小监控间隔 |
| `STOPPED_DISPLAY_MS` | 3000ms | 停止任务显示持续时间 |
| `PANEL_GRACE_MS` | 30000ms | 终端任务面板宽限期 |
| `TASK_MAX_OUTPUT_DEFAULT` | 32000 | 默认最大输出长度 |
| `TASK_MAX_OUTPUT_UPPER_LIMIT` | 160000 | 最大输出长度上限 |

### 7.2 测试工具函数

```typescript
// diskOutput.ts
export function _resetTaskOutputDirForTest(): void
export async function _clearOutputsForTest(): Promise<void>
```

### 7.3 文件位置

```
src/utils/task/
├── TaskOutput.ts          # 统一输出管理类
├── diskOutput.ts          # 磁盘输出管理
├── framework.ts           # 任务框架
├── outputFormatting.ts    # 输出格式化
└── sdkProgress.ts         # SDK 进度事件
```
