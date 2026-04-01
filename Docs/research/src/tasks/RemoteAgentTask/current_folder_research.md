# RemoteAgentTask 深度研究文档

> 研究范围：`src/tasks/RemoteAgentTask/` 及其上下游依赖  
> 研究日期：2026-04-01  
> 执行器：kimi (k2p5)

---

## 一、场景与职责

### 1.1 定位

`RemoteAgentTask` 是 Claude Code CLI 中负责**云端远程会话（Cloud Claude Runtime, CCR）**生命周期管理的核心任务模块。它将本地 CLI 与远程 CCR 会话桥接，实现：

- **远程代理执行**：本地发起任务，在云端 CCR 环境中执行
- **会话持久化与恢复**：支持 `--resume` 后恢复远程任务状态
- **多模式远程任务**：支持 ultraplan（计划模式）、ultrareview（代码审查）、autofix-pr（PR 修复）等场景
- **双向状态同步**：本地轮询远程事件流，实时更新任务状态

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| 任务注册与初始化 | `registerRemoteAgentTask()` 创建任务状态、初始化输出文件、启动轮询 |
| 远程会话轮询 | `startRemoteSessionPolling()` 每秒轮询 CCR 事件 API，同步日志和状态 |
| 任务恢复 | `restoreRemoteAgentTasks()` 在 `--resume` 时从 sidecar 文件恢复任务 |
| 任务终止 | `RemoteAgentTask.kill()` 归档远程会话、清理本地状态 |
| 完成检测 | 支持多种完成信号（result 事件、review tag、自定义 checker） |
| 通知投递 | 任务完成后通过 `enqueuePendingNotification` 将结果注入本地对话 |

---

## 二、功能点目的

### 2.1 远程任务类型（RemoteTaskType）

```typescript
const REMOTE_TASK_TYPES = [
  'remote-agent',   // 通用远程代理（AgentTool isolation=remote）
  'ultraplan',      // 计划模式：远程生成计划，本地或远程执行
  'ultrareview',    // 代码审查：远程执行 bughunter，返回审查结果
  'autofix-pr',     // PR 自动修复（长运行监控）
  'background-pr'   // 后台 PR 处理
] as const;
```

### 2.2 各功能点详细说明

#### 2.2.1 通用远程代理（remote-agent）

- **入口**：`AgentTool` 中 `isolation: 'remote'` 时触发
- **流程**：
  1. 检查远程执行资格（`checkRemoteAgentEligibility`）
  2. 调用 `teleportToRemote()` 创建 CCR 会话
  3. `registerRemoteAgentTask()` 注册任务并启动轮询
  4. 轮询检测到 `result` 事件后标记完成

#### 2.2.2 Ultraplan（ultraplan）

- **入口**：`/ultraplan` 命令或关键词触发
- **特殊逻辑**：
  - 使用 `ExitPlanModeScanner`（`ccrSession.ts`）专门轮询计划批准状态
  - 支持三种阶段：`running` → `needs_input` → `plan_ready`
  - 计划可选择在本地或远程执行
- **状态展示**：底部 pill 显示钻石图标（◇ 运行中/等待输入，◆ 计划就绪）

#### 2.2.3 Ultrareview（ultrareview）

- **入口**：`/ultrareview` 命令
- **特殊逻辑**：
  - 使用专门的 code_review 环境（`env_011111111111111111111113`）
  - 通过 `run_hunt.sh` SessionStart hook 执行 bughunter
  - 解析 `<remote-review>` 和 `<remote-review-progress>` 标签获取结果
  - 支持 PR 模式和分支模式两种启动方式

#### 2.2.4 长运行任务（autofix-pr / background-pr）

- **特点**：不会立即完成，需要持续监控
- **完成检测**：通过 `registerCompletionChecker()` 注册的自定义 checker

---

## 三、具体技术实现

### 3.1 关键数据结构

#### 3.1.1 RemoteAgentTaskState

```typescript
export type RemoteAgentTaskState = TaskStateBase & {
  type: 'remote_agent';
  remoteTaskType: RemoteTaskType;
  remoteTaskMetadata?: RemoteTaskMetadata;  // PR 号、仓库等
  sessionId: string;                        // CCR 会话 ID
  command: string;                          // 执行的命令/提示词
  title: string;
  todoList: TodoList;                       // 从日志提取的待办列表
  log: SDKMessage[];                        // 累积的远程事件日志
  isLongRunning?: boolean;                  // 是否长运行任务
  pollStartedAt: number;                    // 轮询开始时间（用于超时计算）
  isRemoteReview?: boolean;                 // 是否为审查任务
  reviewProgress?: {                        // 审查进度（bughunter）
    stage?: 'finding' | 'verifying' | 'synthesizing';
    bugsFound: number;
    bugsVerified: number;
    bugsRefuted: number;
  };
  isUltraplan?: boolean;
  ultraplanPhase?: Exclude<UltraplanPhase, 'running'>;  // needs_input | plan_ready
};
```

#### 3.1.2 RemoteAgentMetadata（持久化结构）

```typescript
export type RemoteAgentMetadata = {
  taskId: string;
  remoteTaskType: string;
  sessionId: string;        // CCR 会话 ID，恢复时用于查询状态
  title: string;
  command: string;
  spawnedAt: number;
  toolUseId?: string;
  isLongRunning?: boolean;
  isUltraplan?: boolean;
  isRemoteReview?: boolean;
  remoteTaskMetadata?: Record<string, unknown>;
};
```

**持久化路径**：`{projectDir}/{sessionId}/remote-agents/remote-agent-{taskId}.meta.json`

### 3.2 关键流程

#### 3.2.1 任务注册流程

```
registerRemoteAgentTask(options)
├── generateTaskId('remote_agent')          // 生成 rxxxxxxx 格式 ID
├── initTaskOutput(taskId)                  // 创建输出文件
├── 构建 RemoteAgentTaskState
├── registerTask(taskState, setAppState)    // 注册到 AppState
├── persistRemoteAgentMetadata(meta)        // 写入 sidecar 文件
└── startRemoteSessionPolling(taskId, context)  // 启动轮询
```

#### 3.2.2 轮询流程（startRemoteSessionPolling）

```
poll() 每秒执行一次
├── 检查任务是否仍在运行（防竞态）
├── pollRemoteSessionEvents(sessionId, lastEventId)
│   ├── 调用 CCR Events API (/v1/sessions/{id}/events)
│   ├── 分页获取新事件（最多 50 页）
│   └── 返回 {newEvents, lastEventId, branch, sessionStatus}
├── 处理新事件
│   ├── 追加到 accumulatedLog
│   ├── appendTaskOutput(taskId, deltaText)  // 写入磁盘
│   └── 提取 TodoWrite 工具调用更新 todoList
├── 状态检测
│   ├── sessionStatus === 'archived' → 完成
│   ├── completionChecker 返回非 null → 完成（长运行任务）
│   ├── isUltraplan/isLongRunning → 跳过 result 检测
│   └── result 事件 subtype === 'success' → 完成
├── 远程审查特殊逻辑
│   ├── extractReviewTagFromLog(delta) 检测 <remote-review>
│   ├── 解析 <remote-review-progress> 更新 reviewProgress
│   └── stableIdle 检测（5 次连续 idle + 无日志增长）
├── 超时检测
│   └── isRemoteReview && 超过 30 分钟 → 失败
└── 状态更新与通知
    ├── updateTaskState() 更新 AppState
    ├── enqueueRemoteNotification() 或 enqueueRemoteReviewNotification()
    └── evictTaskOutput() + removeRemoteAgentMetadata() 清理
```

#### 3.2.3 任务恢复流程（--resume）

```
restoreRemoteAgentTasks(context)
├── listRemoteAgentMetadata() 扫描 remote-agents/ 目录
├── 对每个持久化的 metadata
│   ├── fetchSession(sessionId) 查询 CCR 实时状态
│   ├── sessionStatus === 'archived' → 删除 sidecar，跳过
│   ├── 404 → 删除 sidecar（会话已消失）
│   └── 其他 → 重建 RemoteAgentTaskState，registerTask，重启轮询
```

#### 3.2.4 任务终止流程

```
RemoteAgentTask.kill(taskId, setAppState)
├── updateTaskState() 设置 status='killed', notified=true
├── emitTaskTerminatedSdk() 发送 SDK 事件
├── archiveRemoteSession(sessionId) 归档远程会话
├── evictTaskOutput(taskId) 清理输出
└── removeRemoteAgentMetadata(taskId) 删除 sidecar
```

### 3.3 协议与通信

#### 3.3.1 CCR Events API

- **端点**：`GET /v1/sessions/{sessionId}/events`
- **认证**：OAuth Bearer Token + `x-organization-uuid` header
- **分页参数**：`after_id` 游标
- **Beta 标记**：`anthropic-beta: ccr-byoc-2025-07-29`
- **返回格式**：
  ```typescript
  {
    data: SDKMessage[];
    has_more: boolean;
    first_id: string | null;
    last_id: string | null;
  }
  ```

#### 3.3.2 事件类型处理

| 事件类型 | 处理方式 |
|---------|---------|
| `assistant` | 提取文本内容，检测 TodoWrite 工具 |
| `user` | 检测 tool_result（ExitPlanMode 结果） |
| `result` | 完成信号（成功/失败） |
| `system` (hook_progress/hook_response) | ultrareview 模式解析 review tag |
| `env_manager_log` / `control_response` | 忽略 |

#### 3.3.3 XML 标签协议

```typescript
// 远程审查结果标签
const REMOTE_REVIEW_TAG = 'remote-review'
const REMOTE_REVIEW_PROGRESS_TAG = 'remote-review-progress'

// 计划内容标签
const ULTRAPLAN_TAG = 'ultraplan'

// 任务通知标签
const TASK_NOTIFICATION_TAG = 'task-notification'
const TASK_ID_TAG = 'task-id'
const STATUS_TAG = 'status'
const SUMMARY_TAG = 'summary'
```

### 3.4 关键算法

#### 3.4.1 Stable Idle 检测

```typescript
const STABLE_IDLE_POLLS = 5;  // 需要 5 次连续 idle
let consecutiveIdlePolls = 0;

if (response.sessionStatus === 'idle' && !logGrew && hasAnyOutput) {
  consecutiveIdlePolls++;
} else {
  consecutiveIdlePolls = 0;
}
const stableIdle = consecutiveIdlePolls >= STABLE_IDLE_POLLS;
```

**目的**：防止在工具调用间隙的短暂 idle 被误判为完成。

#### 3.4.2 Review Tag 提取（支持分片）

```typescript
function extractReviewTagFromLog(log: SDKMessage[]): string | null {
  // 1. 单条消息扫描（从后往前）
  for (let i = log.length - 1; i >= 0; i--) {
    const msg = log[i];
    if (msg?.type === 'system' && (msg.subtype === 'hook_progress' || msg.subtype === 'hook_response')) {
      const tagged = extractTag(msg.stdout, REMOTE_REVIEW_TAG);
      if (tagged?.trim()) return tagged.trim();
    }
  }
  // 2. 多条 hook 消息拼接（处理 tag 被分片的情况）
  const hookStdout = log.filter(...).map(msg => msg.stdout).join('');
  const hookTagged = extractTag(hookStdout, REMOTE_REVIEW_TAG);
  if (hookTagged?.trim()) return hookTagged.trim();
  return null;
}
```

#### 3.4.3 竞态防护

```typescript
let raceTerminated = false;
updateTaskState<RemoteAgentTaskState>(taskId, context.setAppState, prevTask => {
  if (prevTask.status !== 'running') {
    raceTerminated = true;
    return prevTask;  // 不覆盖已终止状态
  }
  return { ...prevTask, status: newStatus, ... };
});
if (raceTerminated) return;  // 提前退出，不发送通知
```

---

## 四、关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 职责 |
|------|------|
| `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx` | 主实现：任务注册、轮询、恢复、终止 |
| `src/tasks/types.ts` | TaskState 联合类型定义 |
| `src/tasks/pillLabel.ts` | 底部 pill 标签文案生成（含 ultraplan 状态） |
| `src/tasks/stopTask.ts` | 通用任务停止逻辑 |
| `src/tasks.ts` | 任务注册表，getAllTasks() |

### 4.2 依赖文件

| 文件 | 依赖关系 |
|------|---------|
| `src/utils/teleport.tsx` | `pollRemoteSessionEvents()`, `archiveRemoteSession()`, `teleportToRemote()` |
| `src/utils/teleport/api.ts` | `fetchSession()`, CCR API 类型定义 |
| `src/utils/background/remote/remoteSession.ts` | `checkBackgroundRemoteSessionEligibility()` |
| `src/utils/ultraplan/ccrSession.ts` | `ExitPlanModeScanner`, `pollForApprovedExitPlanMode()` |
| `src/utils/task/framework.ts` | `registerTask()`, `updateTaskState()` |
| `src/utils/task/diskOutput.ts` | `initTaskOutput()`, `appendTaskOutput()`, `evictTaskOutput()` |
| `src/utils/sessionStorage.ts` | `writeRemoteAgentMetadata()`, `listRemoteAgentMetadata()`, `deleteRemoteAgentMetadata()` |
| `src/utils/messageQueueManager.ts` | `enqueuePendingNotification()` |
| `src/utils/sdkEventQueue.ts` | `emitTaskTerminatedSdk()` |

### 4.3 调用方文件

| 文件 | 调用方式 |
|------|---------|
| `src/commands/ultraplan.tsx` | `registerRemoteAgentTask({ remoteTaskType: 'ultraplan' })` |
| `src/commands/review/reviewRemote.ts` | `registerRemoteAgentTask({ remoteTaskType: 'ultrareview', isRemoteReview: true })` |
| `src/tools/AgentTool/AgentTool.tsx` | `registerRemoteAgentTask({ remoteTaskType: 'remote-agent' })` |
| `src/state/AppStateStore.ts` | `--resume` 时调用 `restoreRemoteAgentTasks()` |

### 4.4 UI 组件

| 文件 | 职责 |
|------|------|
| `src/components/tasks/RemoteSessionProgress.tsx` | 远程会话进度展示（含 ultrareview 彩虹动画） |
| `src/components/tasks/RemoteSessionDetailDialog.tsx` | 详情对话框（ultraplan / ultrareview / 通用） |
| `src/components/tasks/BackgroundTasksDialog.tsx` | 后台任务列表，支持停止 ultraplan |

---

## 五、依赖与外部交互

### 5.1 外部服务依赖

| 服务 | 用途 | 关键 API |
|------|------|---------|
| CCR (Claude Code Runtime) | 远程会话执行 | `POST /v1/sessions`, `GET /v1/sessions/{id}/events`, `POST /v1/sessions/{id}/archive` |
| OAuth | 认证 | `getClaudeAIOAuthTokens()`, `getOrganizationUUID()` |
| GrowthBook | 功能开关 | `checkGate_CACHED_OR_BLOCKING('tengu_ccr_bundle_seed_enabled')` |

### 5.2 内部模块依赖图

```
RemoteAgentTask.tsx
├── Task Framework
│   ├── Task.ts (TaskStateBase, generateTaskId)
│   ├── tasks.ts (getTaskByType)
│   ├── tasks/types.ts (TaskState)
│   └── utils/task/framework.ts (registerTask, updateTaskState)
├── Output Management
│   └── utils/task/diskOutput.ts (DiskTaskOutput)
├── Persistence
│   └── utils/sessionStorage.ts (RemoteAgentMetadata)
├── CCR Communication
│   ├── utils/teleport.tsx (polling, archive)
│   └── utils/teleport/api.ts (fetchSession)
├── Preconditions
│   └── utils/background/remote/remoteSession.ts
├── Notifications
│   ├── utils/messageQueueManager.ts
│   └── utils/sdkEventQueue.ts
└── Ultraplan Specific
    └── utils/ultraplan/ccrSession.ts
```

### 5.3 配置与环境变量

| 变量/配置 | 用途 |
|----------|------|
| `CCR_FORCE_BUNDLE=1` | 强制使用 git bundle 模式 |
| `CCR_ENABLE_BUNDLE=1` | 启用 bundle 模式（需配合 GrowthBook gate） |
| `tengu_ccr_bundle_seed_enabled` | GrowthBook gate，控制 bundle 功能 |
| `tengu_ultraplan_model` | ultraplan 使用的模型 |
| `tengu_review_bughunter_config` | ultrareview bughunter 配置 |

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 竞态条件

- **风险**：轮询回调与 `kill()` 并发执行时可能覆盖状态
- **缓解**：`updateTaskState` 中使用 `raceTerminated` 检测，终端状态不可覆盖

#### 6.1.2 超时处理

- **风险**：30 分钟超时在 API 持续错误时可能不触发
- **缓解**：错误处理路径中单独检查超时（line 767-783）

#### 6.1.3 事件分片

- **风险**：`<remote-review>` 标签可能被拆分到多个 hook_progress 事件
- **缓解**：单条扫描失败后，拼接所有 hook 消息再扫描

#### 6.1.4 OAuth Token 过期

- **风险**：30 分钟轮询期间 token 可能过期
- **现状**：代码注释标记 TODO，当前未实现自动刷新

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| `--resume` 时远程会话已 archived | 删除 sidecar，不恢复任务 |
| `--resume` 时远程会话 404 | 删除 sidecar（会话已消失） |
| `--resume` 时 API 认证失败 | 跳过恢复（recoverable），保留 sidecar |
| 用户本地 kill 任务 | 远程会话 archived，状态变为 killed |
| 远程会话返回 error result | 本地任务标记为 failed |
| ultraplan 用户点击 teleport | 计划传回本地，远程会话 archived |

### 6.3 改进建议

#### 6.3.1 架构层面

1. **统一轮询逻辑**
   - 当前 ultraplan 有独立的 `startDetachedPoll`，与 `startRemoteSessionPolling` 分离
   - 建议将 `ExitPlanModeScanner` 整合进主轮询循环（TODO #23985）

2. **OAuth Token 自动刷新**
   - 在轮询中检测 401 错误，触发 token 刷新后重试

3. **更细粒度的进度同步**
   - 当前仅支持 bughunter 的进度标签
   - 可考虑扩展为通用进度协议

#### 6.3.2 代码层面

1. **类型安全**
   - `remoteTaskMetadata` 当前为 `Record<string, unknown>`，建议使用更严格的类型

2. **测试覆盖**
   - 补充 `--resume` 场景的集成测试
   - 模拟 CCR API 各种错误码的单元测试

3. **可观测性**
   - 增加轮询延迟、事件处理时间的 metrics
   - 区分不同 remoteTaskType 的完成率统计

#### 6.3.3 用户体验

1. **更清晰的错误提示**
   - 区分网络错误、认证错误、会话不存在等场景

2. **进度预估**
   - ultrareview 可根据历史数据提供预计完成时间

---

## 七、附录

### 7.1 关键常量

```typescript
const POLL_INTERVAL_MS = 1000;           // 轮询间隔
const REMOTE_REVIEW_TIMEOUT_MS = 30 * 60 * 1000;  // 30 分钟超时
const STABLE_IDLE_POLLS = 5;             // 稳定 idle 检测次数
const MAX_EVENT_PAGES = 50;              // 单次轮询最大分页数
```

### 7.2 任务状态流转

```
pending → running → completed
   ↓         ↓          ↓
         killed      failed
```

### 7.3 相关文档链接

- `src/utils/teleport.tsx` - CCR 会话创建与轮询底层实现
- `src/utils/ultraplan/ccrSession.ts` - ExitPlanMode 扫描器
- `src/commands/ultraplan.tsx` - ultraplan 命令实现
- `src/commands/review/reviewRemote.ts` - ultrareview 启动逻辑
