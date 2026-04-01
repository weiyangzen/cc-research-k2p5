# src/utils/ultraplan 目录研究文档

## 目录概述

`src/utils/ultraplan` 是 Claude Code CLI 中 **Ultraplan** 功能的核心工具目录。Ultraplan 是一个高级多代理规划模式，允许用户在 Claude Code on the web (CCR) 中运行远程规划会话，然后将计划返回到本地 CLI 执行。

---

## 1. 场景与职责

### 1.1 业务场景

Ultraplan 解决以下用户痛点：
- **复杂任务规划**：对于需要 10-30 分钟的高级多步骤任务，本地 CLI 的 Plan Mode 可能不够强大
- **不阻塞本地终端**：远程规划期间，用户可以继续使用本地 CLI 进行其他工作
- **人机协作规划**：在浏览器中提供更友好的计划编辑和审批界面
- **跨设备工作流**：用户可以在浏览器中审查计划，然后选择返回本地执行或在远程执行

### 1.2 核心职责

该目录负责：
1. **关键词检测**：识别用户输入中的 "ultraplan" 触发词（`keyword.ts`）
2. **CCR 会话轮询**：监控远程 Claude Code 会话状态，等待计划审批（`ccrSession.ts`）
3. **计划提取**：从远程会话中提取已批准的计划文本
4. **状态管理**：跟踪 Ultraplan 会话的各个阶段（running/needs_input/plan_ready）

---

## 2. 功能点目的

### 2.1 关键词检测 (`keyword.ts`)

**目的**：智能识别用户何时想要触发 Ultraplan 功能，同时避免误触发。

**检测规则**：
- 匹配 `"ultraplan"` 和 `"ultrareview"` 关键词（不区分大小写）
- **排除场景**：
  - 代码块/引号内的文本（`` `ultraplan` `"ultraplan"` ）
  - 文件路径（`src/ultraplan/foo.ts`）
  - 命令行参数（`--ultraplan-mode`）
  - 问题句式（`what is ultraplan?`）
  - Slash 命令输入（`/rename ultraplan foo`）

**关键词替换**：
```typescript
// "please ultraplan this" → "please plan this"
replaceUltraplanKeyword("please ultraplan this")
```

### 2.2 CCR 会话轮询 (`ccrSession.ts`)

**目的**：建立与远程 CCR 会话的持久连接，监控计划审批状态。

**核心功能**：

| 组件 | 职责 |
|------|------|
| `ExitPlanModeScanner` | 纯状态机，解析 SDKMessage[] 流，检测 ExitPlanMode 工具调用结果 |
| `pollForApprovedExitPlanMode` | 异步轮询函数，30分钟超时，支持阶段回调 |
| `UltraplanPollError` | 统一错误类型，包含失败原因和拒绝计数 |

**扫描结果类型**：
```typescript
type ScanResult = 
  | { kind: 'approved'; plan: string }      // 用户批准计划（远程执行）
  | { kind: 'teleport'; plan: string }      // 用户选择返回本地执行
  | { kind: 'rejected'; id: string }        // 用户拒绝计划（可迭代）
  | { kind: 'pending' }                     // 等待用户审批
  | { kind: 'terminated'; subtype: string } // 会话异常终止
  | { kind: 'unchanged' }                   // 无新事件
```

**阶段状态机**：
```
running → (turn ends, no ExitPlanMode) → needs_input
needs_input → (user replies) → running
running → (ExitPlanMode emitted) → plan_ready
plan_ready → (rejected) → running
plan_ready → (approved) → poll resolves
```

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 关键词触发流程

```
用户输入: "ultraplan refactor the auth system"
    ↓
processUserInput.ts (line 467-493)
    ↓
hasUltraplanKeyword(preExpansionInput) → true
    ↓
replaceUltraplanKeyword("refactor the auth system")
    ↓
processSlashCommand("/ultraplan refactor the auth system")
    ↓
launchUltraplan() in ultraplan.tsx
```

#### 3.1.2 远程会话生命周期

```
launchUltraplan()
    ↓
teleportToRemote({ permissionMode: 'plan', ultraplan: true })
    ↓
创建 CCR 会话（set_permission_mode control_request）
    ↓
registerRemoteAgentTask({ isUltraplan: true })
    ↓
startDetachedPoll() ← 独立异步轮询
    ↓
pollForApprovedExitPlanMode(sessionId, 30min, onPhaseChange)
    ↓
轮询循环（每 3 秒）:
    - pollRemoteSessionEvents() 获取新事件
    - ExitPlanModeScanner.ingest() 解析状态
    - onPhaseChange() 更新 UI 阶段指示器
    ↓
检测到批准/teleport/终止 → 返回结果
    ↓
更新 AppState (ultraplanPendingChoice / ultraplanSessionUrl)
```

#### 3.1.3 计划提取流程

**批准计划提取**（远程执行路径）：
```typescript
// ExitPlanModeV2Tool.ts (line 477-489)
const planLabel = planWasEdited
  ? 'Approved Plan (edited by user):'
  : 'Approved Plan:'

// tool_result content:
// ## Approved Plan:
// <plan text here>
```

**Teleport 计划提取**（返回本地路径）：
```typescript
// 浏览器发送拒绝反馈，但包含特殊标记
const ULTRAPLAN_TELEPORT_SENTINEL = '__ULTRAPLAN_TELEPORT_LOCAL__'

// tool_result content:
// __ULTRAPLAN_TELEPORT_LOCAL__
// <plan text here>
```

### 3.2 数据结构

#### 3.2.1 ExitPlanModeScanner 状态

```typescript
class ExitPlanModeScanner {
  private exitPlanCalls: string[] = []           // ExitPlanMode tool_use ID 列表
  private results = new Map<string, ToolResultBlockParam>()  // tool_use_id → result
  private rejectedIds = new Set<string>()        // 被拒绝的调用 ID
  private terminated: { subtype: string } | null = null
  private rescanAfterRejection = false
  everSeenPending = false                        // 用于超时错误消息
}
```

#### 3.2.2 AppState 中的 Ultraplan 状态

```typescript
interface AppState {
  // 启动中标志（防止重复启动）
  ultraplanLaunching?: boolean
  
  // 活动会话 URL
  ultraplanSessionUrl?: string
  
  // 等待用户选择（批准的计划已返回）
  ultraplanPendingChoice?: { 
    plan: string
    sessionId: string
    taskId: string 
  }
  
  // 启动前确认对话框
  ultraplanLaunchPending?: { blurb: string }
  
  // CCR 端标志
  isUltraplanMode?: boolean
}
```

#### 3.2.3 RemoteAgentTaskState 扩展

```typescript
interface RemoteAgentTaskState {
  type: 'remote_agent'
  remoteTaskType: 'ultraplan' | 'ultrareview' | ...
  isUltraplan?: boolean
  ultraplanPhase?: 'needs_input' | 'plan_ready'  // 'running' 用 undefined 表示
  sessionId: string
  // ...
}
```

### 3.3 轮询协议

**pollRemoteSessionEvents**（共享函数，位于 `teleport.tsx`）：

```typescript
async function pollRemoteSessionEvents(
  sessionId: string,
  afterId: string | null,
  opts?: { skipMetadata?: boolean }
): Promise<{
  newEvents: SDKMessage[]
  lastEventId: string | null
  branch?: string
  sessionStatus?: 'idle' | 'running' | 'requires_action' | 'archived'
}>
```

**事件分页**：
- 最多 50 页事件（安全阀）
- 使用 `after_id` 游标进行增量获取
- 过滤 `env_manager_log` 和 `control_response` 事件

**阶段判定逻辑**：

```typescript
const quietIdle =
  (sessionStatus === 'idle' || sessionStatus === 'requires_action') &&
  newEvents.length === 0

const phase: UltraplanPhase = scanner.hasPendingPlan
  ? 'plan_ready'
  : quietIdle
    ? 'needs_input'
    : 'running'
```

### 3.4 命令集成

**Slash 命令**：`/ultraplan <prompt>`
- 定义在 `src/commands/ultraplan.tsx`
- 仅在内测 builds 中启用 (`"external" === 'ant'`)

**关键词触发**：
- 在 `processUserInput.ts` 中检测
- 自动转换为 `/ultraplan` 命令
- 彩虹动画效果（与 `thinking` 触发器共享样式）

---

## 4. 关键代码路径与文件引用

### 4.1 本目录文件

| 文件 | 行数 | 核心职责 |
|------|------|----------|
| `keyword.ts` | 127 | 关键词检测与位置提取 |
| `ccrSession.ts` | 349 | CCR 会话轮询、计划提取、状态机 |

### 4.2 调用方文件

| 文件 | 引用内容 | 用途 |
|------|----------|------|
| `src/commands/ultraplan.tsx` | `pollForApprovedExitPlanMode`, `UltraplanPollError` | 主命令实现 |
| `src/utils/processUserInput/processUserInput.ts` | `hasUltraplanKeyword`, `replaceUltraplanKeyword` | 关键词触发 |
| `src/components/PromptInput/PromptInput.tsx` | `findUltraplanTriggerPositions` | 彩虹高亮效果 |
| `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx` | `UltraplanPhase` 类型 | 任务状态定义 |
| `src/tasks/pillLabel.ts` | `isUltraplan`, `ultraplanPhase` | 底部状态栏标签 |
| `src/components/tasks/RemoteSessionDetailDialog.tsx` | `EXIT_PLAN_MODE_V2_TOOL_NAME` | 工具摘要显示 |

### 4.3 依赖文件

| 文件 | 提供内容 |
|------|----------|
| `src/utils/teleport.tsx` | `pollRemoteSessionEvents`, `teleportToRemote`, `archiveRemoteSession` |
| `src/tools/ExitPlanModeTool/constants.ts` | `EXIT_PLAN_MODE_V2_TOOL_NAME` |
| `src/entrypoints/sdk/controlSchemas.ts` | `SDKControlSetPermissionModeRequestSchema` (含 `ultraplan` 字段) |
| `src/constants/xml.ts` | `ULTRAPLAN_TAG` |

---

## 5. 依赖与外部交互

### 5.1 API 依赖

**Sessions API** (`/v1/sessions`):
- `POST /v1/sessions` - 创建远程会话
- `GET /v1/sessions/{id}/events` - 轮询会话事件
- `POST /v1/sessions/{id}/archive` - 归档会话

**认证要求**：
- 需要 OAuth 登录（Claude.ai 账户）
- 需要 `accessToken` 和 `orgUUID`
- 使用 `anthropic-beta: ccr-byoc-2025-07-29` header

### 5.2 与 RemoteAgentTask 的协作

```
┌─────────────────────────────────────────────────────────────┐
│                    RemoteAgentTask                          │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Generic polling (all remote agents)                │   │
│  │  - pollRemoteSessionEvents()                        │   │
│  │  - Update task.log, task.todoList                   │   │
│  │  - Handle completion (result.success)               │   │
│  └─────────────────────────────────────────────────────┘   │
│                           │                                  │
│  ┌────────────────────────┴────────────────────────────┐   │
│  │  Ultraplan-specific (startDetachedPoll)             │   │
│  │  - ExitPlanModeScanner                              │   │
│  │  - Phase change callbacks                           │   │
│  │  - Plan extraction (approved/teleport)              │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 5.3 与 ExitPlanModeV2Tool 的协作

```
CCR 端 ExitPlanModeV2Tool.call()
    ↓
生成 tool_result 内容:
  "## Approved Plan:\n<plan>"
  或
  "## Approved Plan (edited by user):\n<plan>"
    ↓
写入 threadstore
    ↓
CLI 端 pollRemoteSessionEvents() 获取事件
    ↓
ExitPlanModeScanner.ingest() 解析 tool_result
    ↓
extractApprovedPlan() 提取计划文本
```

### 5.4 状态同步机制

**CCR → CLI 状态同步**：
1. CCR 通过 `set_permission_mode` control_request 设置 `ultraplan: true`
2. CCR 将 `is_ultraplan_mode` 写入 `external_metadata`
3. CLI 通过 `onChangeAppState` 监听并设置 `isUltraplanMode`

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 轮询可靠性

**风险**：`pollRemoteSessionEvents` 不自动重试，网络抖动可能导致失败。

**缓解**：
```typescript
// ccrSession.ts line 229-241
const transient = isTransientNetworkError(e)
if (!transient || ++failures >= MAX_CONSECUTIVE_FAILURES) {
  throw new UltraplanPollError(...)
}
```

**建议**：考虑实现指数退避重试。

#### 6.1.2 OAuth Token 过期

**风险**：30 分钟轮询期间 OAuth token 可能过期。

**代码注释**（`ultraplan.tsx:20-21`）：
```typescript
// TODO(prod-hardening): OAuth token may go stale over the 30min poll;
// consider refresh.
```

#### 6.1.3 空计划处理

**风险**：远程模型可能生成空计划或调用 `ExitPlanMode` 但不提供计划文本。

**处理**：`extractApprovedPlan` 在找不到标记时抛出错误：
```typescript
throw new Error(
  `ExitPlanMode approved but tool_result has no "## Approved Plan:" marker`
)
```

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| 用户快速连续输入 "ultraplan" | `ultraplanLaunching` 标志防止重复启动 |
| 会话已存在时关键词触发 | 检查 `ultraplanSessionUrl` 和 `ultraplanLaunching`，显示 "already polling" |
| 粘贴内容包含 "ultraplan" | 使用 `preExpansionInput` 检测，避免误触发 |
| 用户拒绝计划后迭代 | `rejectedIds` Set 跟踪拒绝，允许重新提交 |
| 远程会话崩溃 | `terminated` 状态检测，区分错误子类型 |
| 30 分钟超时 | 区分 `timeout_pending`（见过计划）和 `timeout_no_plan`（从未见过） |

### 6.3 改进建议

#### 6.3.1 架构改进

**当前问题**：Ultraplan 轮询与通用 RemoteAgentTask 轮询分离，存在代码重复。

**建议**（已有 TODO）：
```typescript
// RemoteAgentTask.tsx line 459
// TODO(#23985): fold ExitPlanModeScanner into this poller, drop startDetachedPoll.
```

#### 6.3.2 用户体验改进

1. **实时进度流**：当前只显示阶段（running/needs_input/plan_ready），可考虑显示远程代理的实时工具调用
2. **计划差异显示**：当用户编辑计划时，显示 diff 而非仅标记 "edited by user"
3. **取消确认**：提供更明确的取消流程，当前仅通过 `stopUltraplan` 函数

#### 6.3.3 可观测性改进

1. **详细分析**：当前仅记录基本事件（`tengu_ultraplan_launched`, `tengu_ultraplan_approved` 等），可添加：
   - 阶段持续时间
   - 计划长度分布
   - 拒绝/迭代次数统计

2. **调试信息**：轮询期间的详细日志仅通过 `--debug` 可见，可考虑添加进度指示器

#### 6.3.4 安全改进

1. **计划内容验证**：当前直接信任远程返回的计划文本，可考虑添加基本验证（如长度限制、格式检查）
2. **会话 URL 验证**：确保返回的 URL 属于预期域

### 6.4 测试建议

**单元测试重点**：
- `ExitPlanModeScanner.ingest()` 的各种事件序列
- `findKeywordTriggerPositions` 的边界情况（引号、路径、标点）
- 计划提取函数（`extractApprovedPlan`, `extractTeleportPlan`）

**集成测试场景**：
- 完整端到端流程（启动 → 轮询 → 批准 → 执行）
- 网络故障恢复
- 多会话并发
- 会话恢复（`--resume`）

---

## 附录：关键常量

```typescript
// ccrSession.ts
const POLL_INTERVAL_MS = 3000           // 轮询间隔
const MAX_CONSECUTIVE_FAILURES = 5      // 最大连续失败次数
const ULTRAPLAN_TIMEOUT_MS = 30 * 60 * 1000  // 30 分钟超时
const ULTRAPLAN_TELEPORT_SENTINEL = '__ULTRAPLAN_TELEPORT_LOCAL__'

// xml.ts
const ULTRAPLAN_TAG = 'ultraplan'

// ExitPlanModeTool/constants.ts
const EXIT_PLAN_MODE_V2_TOOL_NAME = 'ExitPlanMode'
```

---

## 附录：事件类型参考

```typescript
// SDKMessage 类型（相关子集）
type SDKMessage =
  | { type: 'assistant'; message: { content: ContentBlock[] } }
  | { type: 'user'; message: { content: ContentBlock[] } }
  | { type: 'result'; subtype: 'success' | 'error_during_execution' | 'error_max_turns' | ... }
  | { type: 'system'; subtype: 'hook_progress' | 'hook_response' | 'hook_started'; stdout: string; hook_event?: string }
```
