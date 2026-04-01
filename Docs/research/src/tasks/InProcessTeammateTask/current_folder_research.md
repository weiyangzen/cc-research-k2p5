# InProcessTeammateTask 深度研究文档

## 1. 场景与职责

### 1.1 核心定位

`InProcessTeammateTask` 是 Claude Code 中**进程内队友(In-Process Teammate)** 的任务管理组件，负责管理在同 Node.js 进程中运行的 AI 队友生命周期。与基于 tmux/iTerm2 的进程外队友不同，进程内队友：

1. **共享进程资源** - 与主 Leader 运行在同一 Node.js 进程中，使用 `AsyncLocalStorage` 进行上下文隔离
2. **低资源开销** - 无需创建新进程，避免了进程间通信开销
3. **即时响应** - 通过内存状态共享实现更快的协调

### 1.2 适用场景

- **轻量级并发** - 需要同时运行多个 AI 代理但资源受限的场景
- **快速原型开发** - 不需要完整的 tmux 环境即可测试多代理协作
- **集成测试** - 在测试环境中模拟多代理交互
- **后台任务处理** - 作为 LocalAgentTask 的替代方案，提供更强的状态管理能力

### 1.3 与相关概念的区别

| 特性 | InProcessTeammate | LocalAgentTask | 进程外 Teammate (tmux) |
|------|-------------------|----------------|------------------------|
| 运行环境 | 同 Node.js 进程 | 同 Node.js 进程 | 独立 tmux/iTerm2 进程 |
| 上下文隔离 | AsyncLocalStorage | 独立函数调用 | 进程隔离 |
| 通信方式 | 内存状态 + 邮箱 | 内存状态 | 文件邮箱 |
| 资源占用 | 低 | 中 | 高 |
| 生命周期 | 与 Leader 绑定 | 独立 | 独立 |
| UI 展示 | Spinner Tree | 任务列表 | 独立 Pane |

---

## 2. 功能点目的

### 2.1 核心功能模块

#### 2.1.1 任务生命周期管理

```typescript
// src/tasks/InProcessTeammateTask/InProcessTeammateTask.tsx
export const InProcessTeammateTask: Task = {
  name: 'InProcessTeammateTask',
  type: 'in_process_teammate',
  async kill(taskId, setAppState) {
    killInProcessTeammate(taskId, setAppState);
  }
};
```

- **创建** (`spawnInProcessTeammate`): 注册任务状态、创建 TeammateContext、启动 Agent 循环
- **运行** (`runInProcessTeammate`): 主执行循环，处理提示词、工具调用、状态更新
- **终止** (`killInProcessTeammate`): 强制中止，清理资源
- **优雅关闭** (`requestTeammateShutdown`): 请求队友自行关闭

#### 2.1.2 消息与对话管理

- **消息追加** (`appendTeammateMessage`): 将消息添加到队友的对话历史
- **用户消息注入** (`injectUserMessageToTeammate`): 允许用户直接向队友发送消息
- **消息上限控制** (`TEAMMATE_MESSAGES_UI_CAP = 50`): 限制内存中保留的消息数量

#### 2.1.3 状态查询与导航

- **按 Agent ID 查找** (`findTeammateTaskByAgentId`): 通过 `agentName@teamName` 定位任务
- **获取所有队友任务** (`getAllInProcessTeammateTasks`): 枚举所有进程内队友
- **获取运行中的队友** (`getRunningTeammatesSorted`): 按名称排序的活跃队友列表

#### 2.1.4 Plan Mode 支持

- **等待 Plan 审批** (`awaitingPlanApproval`): 标记队友是否需要 Leader 审批计划
- **Plan 审批响应处理** (`handlePlanApprovalResponse`): 处理 Leader 的审批决定

### 2.2 状态流转

```
[spawn] → pending → running → [正常完成] → completed
                         ↓
                    [被杀死] → killed
                         ↓
                    [执行出错] → failed
                         ↓
                    [空闲等待] → isIdle = true
```

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 TeammateIdentity - 队友身份标识

```typescript
// src/tasks/InProcessTeammateTask/types.ts
export type TeammateIdentity = {
  agentId: string           // 完整 ID: "researcher@my-team"
  agentName: string         // 显示名称: "researcher"
  teamName: string          // 所属团队
  color?: string            // UI 颜色
  planModeRequired: boolean // 是否需要 Plan Mode
  parentSessionId: string   // Leader 会话 ID
}
```

#### 3.1.2 InProcessTeammateTaskState - 完整任务状态

```typescript
export type InProcessTeammateTaskState = TaskStateBase & {
  type: 'in_process_teammate'
  identity: TeammateIdentity
  prompt: string
  model?: string
  selectedAgent?: AgentDefinition
  
  // 执行控制
  abortController?: AbortController              // 生命周期中止
  currentWorkAbortController?: AbortController   // 当前工作中止
  
  // Plan Mode
  awaitingPlanApproval: boolean
  permissionMode: PermissionMode
  
  // 状态
  error?: string
  result?: AgentToolResult
  progress?: AgentProgress
  messages?: Message[]
  inProgressToolUseIDs?: Set<string>
  pendingUserMessages: string[]
  
  // UI
  spinnerVerb?: string
  pastTenseVerb?: string
  
  // 生命周期
  isIdle: boolean
  shutdownRequested: boolean
  onIdleCallbacks?: Array<() => void>
  
  // 进度追踪
  lastReportedToolCount: number
  lastReportedTokenCount: number
}
```

### 3.2 关键流程

#### 3.2.1 队友创建流程

```
1. spawnInProcessTeammate(config, context)
   ├── 生成 agentId: formatAgentId(name, teamName)
   ├── 生成 taskId: generateTaskId('in_process_teammate')
   ├── 创建独立 AbortController
   ├── 创建 TeammateContext (AsyncLocalStorage)
   ├── 构建 InProcessTeammateTaskState
   ├── 注册 cleanup handler
   └── 注册任务到 AppState (registerTask)
```

**代码路径**: `src/utils/swarm/spawnInProcess.ts:104-216`

#### 3.2.2 Agent 执行循环

```
runInProcessTeammate(config)
├── 构建系统提示词 (system prompt)
├── 创建 AgentContext (用于分析归因)
├── 主循环 (while !aborted && !shouldExit)
│   ├── 创建 currentWorkAbortController
│   ├── 检查并执行 compaction (token 超限)
│   ├── runWithTeammateContext + runWithAgentContext
│   │   └── runAgent()  // 复用 AgentTool 的核心逻辑
│   ├── 更新进度和消息到 AppState
│   └── 标记 isIdle = true
├── 发送 idle 通知给 Leader
├── 等待下一提示词或关闭请求
│   └── waitForNextPromptOrShutdown()
│       ├── 检查 pendingUserMessages
│       ├── 轮询 mailbox (500ms)
│       ├── 优先处理 shutdown_request
│       ├── 处理 team-lead 消息
│       └── 尝试认领任务列表任务
└── 循环结束，标记 completed/failed
```

**代码路径**: `src/utils/swarm/inProcessRunner.ts:883-1534`

#### 3.2.3 工具权限处理

进程内队友使用与 Leader 相同的权限系统，但通过 `createInProcessCanUseTool` 包装：

```typescript
function createInProcessCanUseTool(
  identity: TeammateIdentity,
  abortController: AbortController,
  onPermissionWaitMs?: (waitMs: number) => void
): CanUseToolFn
```

权限处理流程：
1. 首先检查 `hasPermissionsToUseTool` (与 Leader 相同)
2. 如果 behavior 为 'ask'，尝试 Bash Classifier 自动审批
3. **标准路径**: 使用 Leader 的 ToolUseConfirm 队列，显示 Worker Badge
4. **Fallback 路径**: 通过 Mailbox 发送权限请求，轮询等待响应

**代码路径**: `src/utils/swarm/inProcessRunner.ts:128-451`

### 3.3 协议与通信

#### 3.3.1 邮箱系统 (Mailbox)

进程内队友使用与进程外队友相同的**文件邮箱系统**进行通信：

```
~/.claude/teams/{team_name}/inboxes/{agent_name}.json
```

**消息类型** (定义在 `src/utils/teammateMailbox.ts`):

| 消息类型 | 方向 | 用途 |
|---------|------|------|
| `idle_notification` | Worker → Leader | 通知空闲状态 |
| `permission_request` | Worker → Leader | 请求工具使用权限 |
| `permission_response` | Leader → Worker | 权限审批结果 |
| `sandbox_permission_request` | Worker → Leader | 沙箱网络权限请求 |
| `plan_approval_request` | Worker → Leader | Plan 审批请求 |
| `plan_approval_response` | Leader → Worker | Plan 审批结果 |
| `shutdown_request` | Leader → Worker | 请求关闭 |
| `shutdown_approved` | Worker → Leader | 确认关闭 |
| `shutdown_rejected` | Worker → Leader | 拒绝关闭 |

#### 3.3.2 AsyncLocalStorage 上下文

```typescript
// src/utils/teammateContext.ts
const teammateContextStorage = new AsyncLocalStorage<TeammateContext>();

export function runWithTeammateContext<T>(
  context: TeammateContext,
  fn: () => T
): T {
  return teammateContextStorage.run(context, fn);
}
```

这允许在同一线程中并发执行多个队友，每个都有自己的：
- Agent ID 和名称
- 团队信息
- AbortController
- 工具权限上下文

### 3.4 关键命令与快捷键

| 快捷键 | 上下文 | 功能 |
|--------|--------|------|
| `Shift+Up/Down` | 全局 | 在 Leader 和队友之间切换 |
| `Enter` | 选择模式 | 进入选中的队友视图 |
| `f` | 选择模式 | 查看队友详情对话框 |
| `k` | 选择模式 | 杀死选中的队友 |
| `Escape` | 查看模式 | 中止当前工作 (currentWorkAbortController) |
| `Escape` | 选择模式 | 退出选择模式 |
| `x` | 详情对话框 | 停止队友 |
| `f` | 详情对话框 | 前台化队友 |

**实现代码**: `src/hooks/useBackgroundTaskNavigation.ts`

---

## 4. 关键代码路径与文件引用

### 4.1 核心实现文件

| 文件路径 | 职责 |
|---------|------|
| `src/tasks/InProcessTeammateTask/types.ts` | 类型定义、类型守卫、消息上限工具 |
| `src/tasks/InProcessTeammateTask/InProcessTeammateTask.tsx` | Task 接口实现、状态管理函数 |
| `src/utils/swarm/spawnInProcess.ts` | 队友创建、终止、清理 |
| `src/utils/swarm/inProcessRunner.ts` | Agent 执行循环、权限处理、消息轮询 |
| `src/utils/swarm/backends/InProcessBackend.ts` | Backend 接口实现 (spawn/kill/sendMessage) |
| `src/utils/teammateContext.ts` | AsyncLocalStorage 上下文管理 |
| `src/utils/teammateMailbox.ts` | 文件邮箱系统、消息类型定义 |
| `src/utils/inProcessTeammateHelpers.ts` | 辅助函数 (查找任务、Plan 审批) |

### 4.2 UI 组件文件

| 文件路径 | 职责 |
|---------|------|
| `src/components/Spinner/TeammateSpinnerTree.tsx` | 队友 Spinner 树展示 |
| `src/components/Spinner/TeammateSpinnerLine.tsx` | 单个队友 Spinner 行 |
| `src/components/Spinner/SpinnerAnimationRow.tsx` | Spinner 动画行 |
| `src/components/tasks/InProcessTeammateDetailDialog.tsx` | 队友详情对话框 |
| `src/components/tasks/BackgroundTasksDialog.tsx` | 后台任务对话框 |
| `src/components/tasks/taskStatusUtils.tsx` | 任务状态显示工具 |

### 4.3 Hook 文件

| 文件路径 | 职责 |
|---------|------|
| `src/hooks/useBackgroundTaskNavigation.ts` | 队友导航快捷键处理 |
| `src/hooks/useTeammateViewAutoExit.ts` | 队友视图自动退出 |
| `src/hooks/useInboxPoller.ts` | 邮箱轮询、消息处理 |
| `src/hooks/notifs/useTeammateShutdownNotification.ts` | 队友关闭通知 |

### 4.4 集成点

| 文件路径 | 集成方式 |
|---------|---------|
| `src/screens/REPL.tsx` | 注入用户消息、获取运行中队友、Agent 提交处理 |
| `src/tools/shared/spawnMultiAgent.ts` | 多代理创建 (handleSpawnInProcess) |
| `src/tools/SendMessageTool/SendMessageTool.ts` | 通过 Agent ID 查找队友任务 |
| `src/tools/ExitPlanModeTool/ExitPlanModeV2Tool.ts` | Plan 审批状态更新 |
| `src/state/selectors.ts` | 获取查看的队友任务 |
| `src/commands/clear/conversation.ts` | 清理时保留队友任务 |

---

## 5. 依赖与外部交互

### 5.1 上游依赖 (调用方)

```
spawnMultiAgent.ts
├── handleSpawnInProcess() → spawnInProcessTeammate()
└── 触发条件: AgentTool/TeammateTool 调用且 isInProcessEnabled()

InProcessBackend.ts
├── spawn() → spawnInProcessTeammate() + startInProcessTeammate()
├── terminate() → requestTeammateShutdown() + writeToMailbox()
└── kill() → killInProcessTeammate()
```

### 5.2 下游依赖 (被调用方)

```
InProcessTeammateTask
├── Task 框架: createTaskStateBase, registerTask, updateTaskState
├── Agent 执行: runAgent (来自 AgentTool)
├── 权限系统: hasPermissionsToUseTool, ToolUseConfirm 队列
├── 邮箱系统: readMailbox, writeToMailbox, markMessageAsReadByIndex
├── 上下文: runWithTeammateContext, runWithAgentContext
├── 分析: logEvent (tengu_api_call, tengu_agent_memory_loaded)
├── 遥测: registerPerfettoAgent, unregisterPerfettoAgent
└── SDK 事件: emitTaskTerminatedSdk
```

### 5.3 状态依赖

```
AppState.tasks[taskId] → InProcessTeammateTaskState
AppState.teamContext.teammates[agentId] → TeammateInfo
AppState.viewingAgentTaskId → 当前查看的队友
AppState.selectedIPAgentIndex → 选中的队友索引
AppState.expandedView → 'teammates' | 'none'
```

### 5.4 配置依赖

| 配置项 | 来源 | 用途 |
|--------|------|------|
| `isInProcessEnabled()` | `src/utils/swarm/backends/registry.ts` | 是否启用进程内队友 |
| `getGlobalConfig().teammateDefaultModel` | 全局配置 | 队友默认模型 |
| `TEAMMATE_MESSAGES_UI_CAP = 50` | 常量 | 消息数量上限 |
| `PERMISSION_POLL_INTERVAL_MS = 500` | 常量 | 权限轮询间隔 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 内存管理风险

**问题**: 虽然 `TEAMMATE_MESSAGES_UI_CAP` 限制了 `task.messages` 的大小，但 `inProcessRunner.ts` 中的 `allMessages` 数组会无限增长。

**代码位置**: `src/utils/swarm/inProcessRunner.ts:1004`

```typescript
const allMessages: Message[] = []  // 无限增长，仅 compact 时清理
```

**影响**: 长时间运行的队友可能导致内存泄漏。

#### 6.1.2 竞态条件风险

**问题**: `pendingUserMessages` 的读写没有显式锁保护。

**代码位置**: 
- `inProcessRunner.ts:706-730` (读取并弹出消息)
- `InProcessTeammateTask.tsx:68-84` (注入消息)

**影响**: 极端情况下可能丢失用户消息。

#### 6.1.3 邮箱文件锁竞争

**问题**: 文件邮箱使用 `proper-lockfile`，但在高并发场景下可能出现：
- 锁等待超时
- 文件描述符耗尽

**代码位置**: `src/utils/teammateMailbox.ts:165-191`

### 6.2 边界情况

#### 6.2.1 生命周期边界

| 场景 | 行为 |
|------|------|
| Leader 崩溃 | 进程内队友随进程终止，状态可能不一致 |
| 队友执行中 Leader 退出 | 队友 AbortController 可能被触发 |
| 同一 agentName 重复创建 | 生成唯一名称 (name-2, name-3) |
| 消息注入到已终止队友 | 通过 `isTerminalTaskStatus` 检查拒绝 |

#### 6.2.2 权限边界

- **Bash Classifier**: 队友等待分类器结果，而非与用户交互竞争
- **权限回写**: 队友的权限更新会回写到 Leader 的 `toolPermissionContext`
- **Mode 隔离**: `preserveMode: true` 防止队友的 acceptEdits 模式泄漏给 Leader

### 6.3 改进建议

#### 6.3.1 短期改进

1. **内存优化**
   - 为 `allMessages` 添加上限，超过时强制 compact
   - 考虑使用环形缓冲区存储历史消息

2. **错误处理增强**
   - 为邮箱操作添加重试机制
   - 增加对 `EACCES`、`ENOSPC` 等文件系统错误的处理

3. **可观测性**
   - 添加队友间消息延迟指标
   - 记录权限等待时间分布

#### 6.3.2 中期改进

1. **状态持久化**
   - 考虑将队友状态持久化到磁盘，支持 Leader 重启后恢复
   - 实现队友状态的快照/恢复机制

2. **通信优化**
   - 进程内队友可使用内存队列替代文件邮箱，减少 I/O
   - 实现真正的消息总线替代轮询

3. **资源限制**
   - 添加每个队友的 token/工具使用配额
   - 实现队友级别的内存限制

#### 6.3.3 长期架构思考

1. **Actor 模型**
   - 考虑将每个队友实现为独立的 Actor，通过消息传递通信
   - 使用 Worker Threads 实现真正的并行执行

2. **分布式扩展**
   - 设计支持跨机器的多代理架构
   - 考虑使用 gRPC/HTTP 替代文件邮箱

### 6.4 测试建议

| 测试类型 | 覆盖点 |
|---------|--------|
| 单元测试 | `spawnInProcessTeammate`, `killInProcessTeammate`, 状态转换 |
| 集成测试 | 完整的 Agent 执行循环、权限流程 |
| 压力测试 | 大量并发队友创建、消息注入 |
| 故障测试 | Leader 崩溃恢复、邮箱文件损坏 |
| 内存测试 | 长时间运行后的内存占用 |

---

## 7. 附录

### 7.1 关键常量

```typescript
// src/tasks/InProcessTeammateTask/types.ts
export const TEAMMATE_MESSAGES_UI_CAP = 50;

// src/utils/swarm/inProcessRunner.ts
const PERMISSION_POLL_INTERVAL_MS = 500;

// src/utils/teammateMailbox.ts
const LOCK_OPTIONS = {
  retries: { retries: 10, minTimeout: 5, maxTimeout: 100 }
};
```

### 7.2 调试日志标记

所有进程内队友相关的调试日志使用统一前缀：

```
[spawnInProcessTeammate] ...
[inProcessRunner] ...
[InProcessBackend] ...
[TeammateMailbox] ...
```

启用方式: 设置环境变量 `CLAUDE_CODE_DEBUG=1`

### 7.3 相关 Issue/PR 参考

- BQ 分析 (round 9, 2026-03-20): 内存优化背景，~20MB RSS per agent at 500+ turns
- Whale session 9a990de8: 292 agents in 2 minutes, 36.8GB 峰值内存
- Task #11: Plan mode approval flow
- Task #14: InProcessTeammateTask component
- gh-31069: 'inherit' model alias fix
