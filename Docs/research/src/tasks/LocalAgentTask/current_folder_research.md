# LocalAgentTask 深度研究文档

## 1. 场景与职责

### 1.1 核心定位
`LocalAgentTask` 是 Claude Code 中负责**本地后台 Agent 执行**的核心任务模块。它实现了 `Task` 接口，管理从 Agent 创建到完成/终止的完整生命周期。

### 1.2 主要使用场景

| 场景 | 说明 |
|------|------|
| **后台 Agent 执行** | 用户通过 `Agent` 工具启动 `run_in_background=true` 的子代理 |
| **Fork 子代理** | 启用 fork-subagent 功能时，所有子代理统一走异步生命周期 |
| **协调者模式** | Coordinator 模式下，子代理在后台运行并通过任务面板管理 |
| **Agent 恢复** | 通过 `SendMessage` 向已停止的 Agent 发送消息时自动恢复 |
| **自动后台化** | 同步 Agent 运行超过阈值(2秒)后，可转为后台继续执行 |

### 1.3 与其他任务类型的关系

```
Task (接口)
├── LocalAgentTask      ← 本模块：本地后台 Agent
├── LocalShellTask      ← 本地 Shell 命令
├── RemoteAgentTask     ← 远程 Agent (CCR)
├── InProcessTeammateTask ← 进程内队友
├── LocalWorkflowTask   ← 工作流任务
├── MonitorMcpTask      ← MCP 监控任务
└── DreamTask           ← Dream 模式任务
```

---

## 2. 功能点目的

### 2.1 核心功能

#### 2.1.1 Agent 生命周期管理
- **注册**: `registerAsyncAgent()` / `registerAgentForeground()`
- **执行**: 通过 `runAsyncAgentLifecycle()` 驱动 Agent 运行
- **完成**: `completeAgentTask()` 标记成功完成
- **失败**: `failAgentTask()` 标记执行失败
- **终止**: `killAsyncAgent()` / `killAllRunningAgentTasks()` 强制停止

#### 2.1.2 进度追踪与报告
- **工具使用计数**: 追踪 Agent 调用的工具次数
- **Token 消耗统计**: 监控输入/输出 token 使用量
- **最近活动记录**: 保存最近 5 个工具活动用于 UI 展示
- **背景摘要**: 支持周期性生成 1-2 句进度摘要

#### 2.1.3 前台/后台状态切换
- **前台模式**: Agent 同步运行，UI 显示 BackgroundHint
- **自动后台化**: 运行超过阈值后自动转为后台
- **手动后台化**: 用户主动触发 `backgroundAgentTask()`

#### 2.1.4 消息队列管理
- **待处理消息**: `pendingMessages` 队列存储 SendMessage 发送的消息
- **消息追加**: `appendMessageToLocalAgent()` 实时更新对话记录
- **消息排空**: `drainPendingMessages()` 在工具轮次边界处理消息

#### 2.1.5 通知机制
- **完成通知**: Agent 完成/失败/终止时发送 XML 格式的任务通知
- **防重复**: `notified` 标志确保通知只发送一次
- **推测取消**: 任务状态变化时取消提示建议的推测结果

### 2.2 功能特性矩阵

| 功能 | 说明 | 关键函数 |
|------|------|----------|
| 父子取消传播 | 支持通过 `parentAbortController` 链接 | `createChildAbortController()` |
| 清理注册 | 注册优雅关闭时的清理函数 | `registerCleanup()` |
| 面板管理 | Coordinator 模式下的任务面板展示 | `isPanelAgentTask()` |
| 保留机制 | UI 查看时阻止任务被清理 | `retain` 字段 |
| 磁盘加载 | 从 JSONL 恢复对话历史 | `diskLoaded` 字段 |

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 LocalAgentTaskState
```typescript
type LocalAgentTaskState = TaskStateBase & {
  type: 'local_agent'
  agentId: string
  prompt: string
  selectedAgent?: AgentDefinition
  agentType: string
  model?: string
  abortController?: AbortController
  unregisterCleanup?: () => void
  error?: string
  result?: AgentToolResult
  progress?: AgentProgress
  retrieved: boolean
  messages?: Message[]
  lastReportedToolCount: number
  lastReportedTokenCount: number
  isBackgrounded: boolean        // 是否已转入后台
  pendingMessages: string[]      // SendMessage 队列
  retain: boolean                // UI 是否持有此任务
  diskLoaded: boolean            // 是否已从磁盘加载
  evictAfter?: number            // 清理截止时间戳
}
```

#### 3.1.2 AgentProgress
```typescript
type AgentProgress = {
  toolUseCount: number
  tokenCount: number
  lastActivity?: ToolActivity      // 最近一个活动
  recentActivities?: ToolActivity[] // 最近 5 个活动
  summary?: string                 // 背景摘要
}
```

#### 3.1.3 ProgressTracker
```typescript
type ProgressTracker = {
  toolUseCount: number
  latestInputTokens: number        // API 返回的累积输入 token
  cumulativeOutputTokens: number   // 累加的输出 token
  recentActivities: ToolActivity[]
}
```

### 3.2 关键流程

#### 3.2.1 后台 Agent 启动流程
```
AgentTool.call()
  └── shouldRunAsync = true
       └── registerAsyncAgent()
            ├── initTaskOutputAsSymlink()  // 初始化输出文件
            ├── createAbortController()     // 创建取消控制器
            ├── registerCleanup()           // 注册清理函数
            └── registerTask()              // 注册到 AppState
       └── void runWithAgentContext()
            └── runAsyncAgentLifecycle()
                 ├── createProgressTracker()
                 ├── startAgentSummarization() // 可选：启动摘要
                 └── for await (message of makeStream())
                      ├── agentMessages.push(message)
                      ├── updateProgressFromMessage()
                      ├── updateAsyncAgentProgress()
                      └── emitTaskProgress()
```

#### 3.2.2 前台 Agent 转后台流程
```
AgentTool.call()
  └── shouldRunAsync = false
       └── registerAgentForeground()
            ├── 注册前台任务
            └── 返回 backgroundSignal Promise
       └── 运行循环中 race 检测
            └── Promise.race([nextMessage, backgroundSignal])
                 └── 用户触发 backgroundAgentTask()
                      ├── 设置 isBackgrounded = true
                      └── resolve backgroundSignal
                 └── 前台循环退出，后台循环接管
```

#### 3.2.3 Agent 终止流程
```
killAsyncAgent(taskId, setAppState)
  ├── 检查 status === 'running'
  ├── abortController?.abort()     // 触发取消信号
  ├── unregisterCleanup?.()        // 移除清理注册
  ├── 更新状态为 'killed'
  ├── 设置 endTime 和 evictAfter
  └── evictTaskOutput()            // 清理输出文件
```

#### 3.2.4 通知发送流程
```
enqueueAgentNotification()
  ├── 原子性检查 notified 标志
  ├── abortSpeculation()           // 取消推测
  ├── 构建 XML 通知消息
  │   ├── <task-notification>
  │   ├── <task-id>
  │   ├── <tool-use-id> (可选)
  │   ├── <output-file>
  │   ├── <status>
  │   ├── <summary>
  │   ├── <result> (可选)
  │   ├── <usage> (可选)
  │   └── <worktree> (可选)
  └── enqueuePendingNotification() // 加入队列
```

### 3.3 协议与命令

#### 3.3.1 XML 通知协议
任务完成时发送的 XML 格式通知（定义于 `src/constants/xml.ts`）：

```xml
<task-notification>
  <task-id>a1b2c3d4</task-id>
  <tool-use-id>toolu_xxx</tool-use-id>
  <output-file>/tmp/.../a1b2c3d4.output</output-file>
  <status>completed|failed|killed</status>
  <summary>Agent "description" completed</summary>
  <result>最终回复内容</result>
  <usage>
    <total_tokens>1234</total_tokens>
    <tool_uses>5</tool_uses>
    <duration_ms>60000</duration_ms>
  </usage>
  <worktree>
    <worktreePath>/path/to/worktree</worktreePath>
    <worktreeBranch>agent-branch</worktreeBranch>
  </worktree>
</task-notification>
```

#### 3.3.2 任务状态流转
```
pending → running → completed
   ↓         ↓
   └────┬────┘
        ↓
     failed/killed
```

### 3.4 关键算法

#### 3.4.1 Token 计数算法
```typescript
export function getTokenCountFromTracker(tracker: ProgressTracker): number {
  return tracker.latestInputTokens + tracker.cumulativeOutputTokens
}

// 更新逻辑：
// - input_tokens: 直接使用 API 返回的累积值（包含缓存 token）
// - output_tokens: 累加每轮的输出 token
```

#### 3.4.2 活动描述解析
```typescript
export function createActivityDescriptionResolver(tools: Tools): ActivityDescriptionResolver {
  return (toolName, input) => {
    const tool = findToolByName(tools, toolName)
    return tool?.getActivityDescription?.(input) ?? undefined
  }
}
```

#### 3.4.3 工具分类（搜索/读取）
通过 `getToolSearchOrReadInfo()` 判断工具类型，用于 UI 展示：
- `isSearch`: Grep, Glob 等搜索类工具
- `isRead`: Read, cat 等读取类工具

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 职责 |
|------|------|
| `src/tasks/LocalAgentTask/LocalAgentTask.tsx` | 本模块：Agent 任务生命周期管理 |
| `src/tasks/types.ts` | TaskState 联合类型定义 |
| `src/tasks.ts` | 任务注册表，getTaskByType 分发 |
| `src/Task.ts` | Task 接口定义，TaskStateBase，ID 生成 |

### 4.2 调用方（入口）

| 文件 | 调用点 | 用途 |
|------|--------|------|
| `src/tools/AgentTool/AgentTool.tsx` | `registerAsyncAgent()` / `registerAgentForeground()` | 启动 Agent |
| `src/tools/AgentTool/agentToolUtils.ts` | `runAsyncAgentLifecycle()` | 驱动 Agent 执行 |
| `src/tools/AgentTool/resumeAgent.ts` | `registerAsyncAgent()` | 恢复已停止 Agent |
| `src/tools/SendMessageTool/SendMessageTool.ts` | `queuePendingMessage()` / `isLocalAgentTask()` | 向 Agent 发消息 |
| `src/tools/TaskOutputTool/TaskOutputTool.tsx` | `isLocalAgentTask()` / `updateTaskState()` | 读取任务输出 |
| `src/tasks/stopTask.ts` | `taskImpl.kill()` | 停止任务 |
| `src/state/teammateViewHelpers.ts` | `isLocalAgentTask()` / `release()` | 查看/退出 Agent 视图 |

### 4.3 被调用方（依赖）

| 文件 | 被调用内容 | 用途 |
|------|------------|------|
| `src/utils/task/framework.ts` | `registerTask()`, `updateTaskState()`, `PANEL_GRACE_MS` | 任务框架 |
| `src/utils/task/diskOutput.ts` | `initTaskOutputAsSymlink()`, `evictTaskOutput()`, `getTaskOutputPath()` | 磁盘输出管理 |
| `src/utils/task/sdkProgress.ts` | `emitTaskProgress()` | SDK 进度事件 |
| `src/utils/abortController.ts` | `createAbortController()`, `createChildAbortController()` | 取消控制 |
| `src/utils/cleanupRegistry.ts` | `registerCleanup()` | 清理注册 |
| `src/utils/messageQueueManager.ts` | `enqueuePendingNotification()` | 消息队列 |
| `src/utils/sessionStorage.ts` | `getAgentTranscriptPath()` | Agent 会话存储 |
| `src/constants/xml.ts` | XML 标签常量 | 通知格式 |
| `src/services/AgentSummary/agentSummary.ts` | `updateAgentSummary()` | 背景摘要更新 |

### 4.4 UI 组件

| 文件 | 用途 |
|------|------|
| `src/components/CoordinatorAgentStatus.tsx` | Coordinator 任务面板 |
| `src/components/tasks/AsyncAgentDetailDialog.tsx` | Agent 详情弹窗 |
| `src/components/tasks/BackgroundTaskStatus.tsx` | 后台任务状态展示 |
| `src/components/tasks/taskStatusUtils.tsx` | 任务状态工具函数 |

---

## 5. 依赖与外部交互

### 5.1 状态管理

```
AppState.tasks: Record<string, TaskState>
  └── LocalAgentTaskState (type: 'local_agent')
       ├── 与 LocalShellTaskState、RemoteAgentTaskState 等并列
       └── 通过 updateTaskState() 进行不可变更新
```

### 5.2 与 AgentTool 的交互

```
AgentTool (调用方)
  ├── 创建 Agent 配置 (AgentDefinition)
  ├── 调用 registerAsyncAgent() 注册任务
  ├── 调用 runAsyncAgentLifecycle() 执行
  └── 通过回调更新进度和状态

LocalAgentTask (被调用方)
  ├── 维护任务状态
  ├── 驱动 Agent 执行循环
  └── 发送完成通知
```

### 5.3 与 SendMessageTool 的交互

```
SendMessageTool
  └── 目标为 Agent 时
       ├── 检查 Agent 是否运行中
       ├── 运行中: queuePendingMessage() 入队
       └── 已停止: 调用 resumeAgentBackground() 恢复
```

### 5.4 与 TaskOutputTool 的交互

```
TaskOutputTool
  └── 读取 Agent 输出
       ├── 优先使用内存中的 result.content
       └──  fallback 到磁盘文件
```

### 5.5 跨模块事件

| 事件类型 | 来源 | 消费方 |
|----------|------|--------|
| `task_started` | `registerTask()` | SDK 消费者 |
| `task_progress` | `emitTaskProgress()` | SDK 消费者 |
| `task_notification` | `enqueueAgentNotification()` | 消息队列 → REPL |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 内存管理
- **风险**: `messages` 数组可能累积大量消息，占用内存
- **缓解**: 
  - `retain=false` 时 `messages` 被清空
  - 磁盘输出使用 symlink 到 JSONL 文件，非内存存储

#### 6.1.2 竞态条件
- **风险**: 前台转后台时，两个执行循环可能短暂共存
- **缓解**: 
  - `backgroundSignal` 使用 Promise 竞速
  - `isBackgrounded` 状态标志同步更新

#### 6.1.3 通知重复
- **风险**: 多个路径可能尝试发送完成通知
- **缓解**: `notified` 标志的原子性检查（在 `updateTaskState` 回调中）

#### 6.1.4 取消传播
- **风险**: 父任务取消时子 Agent 可能继续运行
- **缓解**: 
  - 后台 Agent 不链接到父 `abortController`
  - 仅前台 Agent 使用 `parentAbortController`

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| Agent 完成前用户退出视图 | `evictAfter` 设置 30s 后清理 |
| Agent 运行中用户再次查看 | `retain=true`，实时追加消息 |
| 磁盘文件被外部删除 | 尝试恢复，失败则报错 |
| 消息队列溢出 | `pendingMessages` 无上限，可能累积 |
| 摘要生成失败 | 静默失败，不影响主 Agent |

### 6.3 改进建议

#### 6.3.1 短期优化
1. **消息队列上限**: 为 `pendingMessages` 添加最大长度限制，防止内存泄漏
2. **进度节流**: `updateAgentProgress` 可添加节流，减少 React 重渲染
3. **错误分类**: `failAgentTask` 可区分可重试/不可重试错误

#### 6.3.2 中期改进
1. **持久化状态**: 考虑将 Agent 状态持久化到磁盘，支持跨会话恢复
2. **资源限制**: 添加 Agent 级别的 token/工具使用上限
3. **并发控制**: 限制同时运行的后台 Agent 数量

#### 6.3.3 长期架构
1. **任务调度器**: 将任务管理从 AppState 抽离到独立调度服务
2. **分布式执行**: 支持 Agent 在独立进程中运行（类似 teammates）
3. **可观测性**: 添加 Agent 执行链路追踪，便于调试性能问题

### 6.4 测试建议

| 测试类型 | 覆盖点 |
|----------|--------|
| 单元测试 | `ProgressTracker` 更新逻辑、`enqueueAgentNotification` 防重复 |
| 集成测试 | 前台转后台流程、Agent 恢复流程 |
| E2E 测试 | 完整 Agent 生命周期、Coordinator 面板交互 |
| 压力测试 | 大量并发 Agent、长时间运行 Agent |

---

## 7. 附录

### 7.1 相关常量

```typescript
// src/utils/task/framework.ts
const PANEL_GRACE_MS = 30_000  // 面板任务清理宽限期

// src/tasks/LocalAgentTask/LocalAgentTask.tsx
const MAX_RECENT_ACTIVITIES = 5  // 最近活动保留数量

// src/tools/AgentTool/AgentTool.tsx
const PROGRESS_THRESHOLD_MS = 2000  // 显示 BackgroundHint 的阈值
```

### 7.2 类型守卫

```typescript
// 判断是否为 LocalAgentTask
export function isLocalAgentTask(task: unknown): task is LocalAgentTaskState {
  return typeof task === 'object' && task !== null && 'type' in task && task.type === 'local_agent'
}

// 判断是否为面板管理的 Agent 任务（非 main-session）
export function isPanelAgentTask(t: unknown): t is LocalAgentTaskState {
  return isLocalAgentTask(t) && t.agentType !== 'main-session'
}
```

### 7.3 版本历史要点

- **AsyncAgent 重构**: 本模块替代了早期的 `asyncAgentUtils.ts`，统一了 Task 接口
- **Coordinator 模式**: 新增 `isPanelAgentTask` 区分面板管理的任务
- **Fork Subagent**: 支持前台 Agent 自动/手动转为后台执行
- **保留机制**: 新增 `retain` 和 `diskLoaded` 支持 UI 查看时状态保持
