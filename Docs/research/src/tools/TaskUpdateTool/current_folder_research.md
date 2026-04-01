# TaskUpdateTool 研究文档

## 1. 场景与职责

TaskUpdateTool 是 Claude Code 任务管理系统（Todo V2）的核心组件之一，负责**更新、删除和状态流转**任务列表中的任务。它是任务生命周期管理的关键工具，与 TaskCreateTool、TaskGetTool、TaskListTool 共同构成完整的任务管理工具链。

### 1.1 核心使用场景

| 场景 | 描述 |
|------|------|
| **任务状态流转** | `pending` → `in_progress` → `completed` 的标准工作流 |
| **任务删除** | 将任务标记为 `deleted` 状态并永久移除 |
| **任务属性更新** | 修改标题(subject)、描述(description)、活跃形式(activeForm)、负责人(owner) |
| **任务依赖管理** | 通过 `addBlocks`/`addBlockedBy` 建立任务间的阻塞关系 |
| **元数据管理** | 合并/删除任务的自定义元数据(metadata) |
| **自动所有权分配** | Agent Swarm 模式下自动设置任务负责人 |

### 1.2 在系统中的定位

```
┌─────────────────────────────────────────────────────────────┐
│                     任务管理工具链                           │
├──────────────┬──────────────┬──────────────┬────────────────┤
│ TaskCreate   │ TaskGet      │ TaskUpdate   │ TaskList       │
│   (创建)      │   (读取)      │   (更新)      │   (列表)        │
└──────────────┴──────────────┴──────────────┴────────────────┘
         │              │              │              │
         └──────────────┴───────┬──────┴──────────────┘
                                │
                    ┌───────────┴───────────┐
                    │   src/utils/tasks.ts   │
                    │   (核心任务操作逻辑)    │
                    └───────────────────────┘
```

---

## 2. 功能点目的

### 2.1 主要功能点

#### 2.1.1 任务状态管理
- **目的**: 实现任务的标准生命周期流转
- **状态值**: `pending` | `in_progress` | `completed` | `deleted`
- **特殊处理**: 
  - `deleted` 不是真正的状态，而是触发物理删除操作
  - 状态变更时触发 TaskCompleted hooks（当标记为 completed 时）

#### 2.1.2 自动所有权分配（Agent Swarm）
- **目的**: 在团队协作中自动追踪任务归属
- **触发条件**: 
  - `isAgentSwarmsEnabled()` 返回 true
  - 状态变更为 `in_progress`
  - 未显式指定 owner
  - 任务当前无 owner
- **行为**: 自动将当前 agent 名称设为任务 owner

#### 2.1.3 任务依赖管理
- **addBlocks**: 添加此任务阻塞的其他任务（此任务完成后，被阻塞任务才能开始）
- **addBlockedBy**: 添加阻塞此任务的其他任务（依赖任务完成后，此任务才能开始）
- **实现**: 通过 `blockTask()` 函数维护双向关系

#### 2.1.4 TaskCompleted Hooks 集成
- **目的**: 在任务完成时执行用户自定义的验证/检查逻辑
- **触发时机**: 任务状态变更为 `completed` 时
- **阻塞能力**: Hooks 可以通过 exit code 2 阻止任务完成

#### 2.1.5 验证代理提示（Verification Agent Nudge）
- **目的**: 当主线程 agent 完成 3+ 任务且没有验证步骤时，提示启动验证代理
- **触发条件**:
  - `VERIFICATION_AGENT` feature 启用
  - `tengu_hive_evidence` GrowthBook 标志为 true
  - 非子代理（`!context.agentId`）
  - 所有任务完成且数量 ≥ 3
  - 没有任务标题匹配 `/verif/i`

---

## 3. 具体技术实现

### 3.1 输入/输出 Schema

```typescript
// 输入 Schema (zod)
{
  taskId: string;                    // 必填：任务ID
  subject?: string;                  // 可选：新标题
  description?: string;              // 可选：新描述
  activeForm?: string;               // 可选：进行时的显示文本
  status?: TaskStatus | 'deleted';   // 可选：新状态
  addBlocks?: string[];              // 可选：添加阻塞的任务ID
  addBlockedBy?: string[];           // 可选：添加被阻塞的任务ID
  owner?: string;                    // 可选：新负责人
  metadata?: Record<string, unknown>; // 可选：元数据（合并语义）
}

// 输出 Schema
{
  success: boolean;
  taskId: string;
  updatedFields: string[];
  error?: string;
  statusChange?: { from: string; to: string };
  verificationNudgeNeeded?: boolean;
}
```

### 3.2 核心执行流程

```
┌─────────────────────────────────────────────────────────────────┐
│                     TaskUpdateTool.call()                        │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 1. 获取 taskListId 并自动展开任务列表面板（UI状态更新）            │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 2. 验证任务存在性 (getTask)                                       │
│    - 不存在 → 返回 { success: false, error: 'Task not found' }   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 3. 构建更新对象 (updates)                                         │
│    - 比较新旧值，仅记录实际变化的字段                              │
│    - 特殊：metadata 使用合并语义（null 值表示删除）                │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 4. 处理状态变更（如提供）                                          │
│    ├─ status === 'deleted': 调用 deleteTask() 物理删除           │
│    │                      返回早期结果                            │
│    │
│    ├─ status === 'completed': 执行 TaskCompleted hooks           │
│    │    ├─ hooks 返回 blockingError → 返回失败结果               │
│    │    └─ hooks 通过 → 继续更新流程                              │
│    │
│    └─ 其他状态: 直接应用更新                                       │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 5. 应用基本字段更新 (updateTask)                                  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 6. Agent Swarm: 通知新 owner（如变更）                            │
│    - 通过 writeToMailbox 发送 task_assignment 消息               │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 7. 处理依赖关系（addBlocks/addBlockedBy）                         │
│    - 调用 blockTask() 建立双向阻塞关系                            │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 8. 验证代理提示检查                                               │
│    - 检查是否需要 verificationNudgeNeeded                        │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 9. 返回结果                                                       │
└─────────────────────────────────────────────────────────────────┘
```

### 3.3 关键数据结构

#### 3.3.1 Task 结构（来自 tasks.ts）
```typescript
interface Task {
  id: string;
  subject: string;
  description: string;
  activeForm?: string;           // 进行时显示文本（如 "Running tests"）
  owner?: string;                // Agent 名称
  status: 'pending' | 'in_progress' | 'completed';
  blocks: string[];              // 此任务阻塞的任务ID列表
  blockedBy: string[];           // 阻塞此任务的任务ID列表
  metadata?: Record<string, unknown>;
}
```

#### 3.3.2 文件存储结构
```
~/.claude/tasks/{taskListId}/
├── {taskId}.json          # 任务数据文件
├── .highwatermark         # 最高任务ID水位线（防止ID重用）
└── .lock                  # 任务列表级锁文件
```

### 3.4 并发安全机制

TaskUpdateTool 声明为**并发安全**（`isConcurrencySafe: () => true`），依赖底层任务系统的锁机制：

```typescript
// tasks.ts 中的锁配置
const LOCK_OPTIONS = {
  retries: {
    retries: 30,
    minTimeout: 5,
    maxTimeout: 100,
  },
}

// updateTask 使用文件级锁
async function updateTask(taskListId, taskId, updates) {
  const release = await lockfile.lock(taskPath, LOCK_OPTIONS)
  try {
    // 执行更新
  } finally {
    await release()
  }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 主要文件

| 文件路径 | 职责 |
|---------|------|
| `src/tools/TaskUpdateTool/TaskUpdateTool.ts` | 工具主实现（406行） |
| `src/tools/TaskUpdateTool/constants.ts` | 工具名称常量 |
| `src/tools/TaskUpdateTool/prompt.ts` | 工具描述和提示模板 |
| `src/utils/tasks.ts` | 核心任务操作（创建、读取、更新、删除、阻塞） |
| `src/utils/hooks.ts` | TaskCompleted hooks 执行逻辑 |
| `src/utils/teammate.ts` | Agent Swarm 身份识别 |
| `src/utils/teammateMailbox.ts` | 团队成员间消息传递 |

### 4.2 关键代码片段

#### 4.2.1 工具定义（TaskUpdateTool.ts:88-123）
```typescript
export const TaskUpdateTool = buildTool({
  name: TASK_UPDATE_TOOL_NAME,
  searchHint: 'update a task',
  maxResultSizeChars: 100_000,
  shouldDefer: true,
  isEnabled() { return isTodoV2Enabled() },
  isConcurrencySafe() { return true },
  // ... 其他方法
})
```

#### 4.2.2 自动所有权分配（TaskUpdateTool.ts:188-199）
```typescript
if (
  isAgentSwarmsEnabled() &&
  status === 'in_progress' &&
  owner === undefined &&
  !existingTask.owner
) {
  const agentName = getAgentName()
  if (agentName) {
    updates.owner = agentName
    updatedFields.push('owner')
  }
}
```

#### 4.2.3 TaskCompleted Hooks 执行（TaskUpdateTool.ts:232-265）
```typescript
if (status === 'completed') {
  const blockingErrors: string[] = []
  const generator = executeTaskCompletedHooks(
    taskId,
    existingTask.subject,
    existingTask.description,
    getAgentName(),
    getTeamName(),
    undefined,
    context?.abortController?.signal,
    undefined,
    context,
  )
  for await (const result of generator) {
    if (result.blockingError) {
      blockingErrors.push(getTaskCompletedHookMessage(result.blockingError))
    }
  }
  if (blockingErrors.length > 0) {
    return { data: { success: false, taskId, updatedFields: [], error: blockingErrors.join('\n') } }
  }
}
```

#### 4.2.4 任务分配通知（TaskUpdateTool.ts:277-298）
```typescript
if (updates.owner && isAgentSwarmsEnabled()) {
  const senderName = getAgentName() || 'team-lead'
  const senderColor = getTeammateColor()
  const assignmentMessage = JSON.stringify({
    type: 'task_assignment',
    taskId,
    subject: existingTask.subject,
    description: existingTask.description,
    assignedBy: senderName,
    timestamp: new Date().toISOString(),
  })
  await writeToMailbox(updates.owner, { from: senderName, text: assignmentMessage, ... }, taskListId)
}
```

#### 4.2.5 验证代理提示（TaskUpdateTool.ts:333-349）
```typescript
let verificationNudgeNeeded = false
if (
  feature('VERIFICATION_AGENT') &&
  getFeatureValue_CACHED_MAY_BE_STALE('tengu_hive_evidence', false) &&
  !context.agentId &&
  updates.status === 'completed'
) {
  const allTasks = await listTasks(taskListId)
  const allDone = allTasks.every(t => t.status === 'completed')
  if (allDone && allTasks.length >= 3 && !allTasks.some(t => /verif/i.test(t.subject))) {
    verificationNudgeNeeded = true
  }
}
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖模块

```
TaskUpdateTool
├── zod/v4                          # Schema 验证
├── bun:bundle (feature)            # Feature flags
├── ../../Tool.js                   # buildTool 工具构建器
├── ../../utils/agentSwarmsEnabled.js    # Agent Swarm 开关
├── ../../utils/hooks.js            # TaskCompleted hooks
├── ../../utils/lazySchema.js       # 懒加载 Schema
├── ../../utils/tasks.js            # 核心任务操作
├── ../../utils/teammate.js         # Agent 身份获取
├── ../../utils/teammateMailbox.js  # 邮箱消息发送
├── ../AgentTool/constants.js       # VERIFICATION_AGENT_TYPE
├── ./constants.js                  # 工具名称常量
└── ./prompt.ts                     # 提示模板
```

### 5.2 工具权限与可见性

#### 5.2.1 启用条件（isEnabled）
```typescript
isEnabled() { return isTodoV2Enabled() }
```
`isTodoV2Enabled()` 逻辑：
- 非交互式会话（SDK模式）：通过 `CLAUDE_CODE_ENABLE_TASKS` 环境变量强制启用
- 交互式会话：默认启用（返回 `!getIsNonInteractiveSession()`）

#### 5.2.2 代理工具权限

| 代理类型 | TaskUpdateTool 权限 |
|---------|-------------------|
| 主线程 | ✅ 允许 |
| 异步子代理 | ❌ 禁止（不在 `ASYNC_AGENT_ALLOWED_TOOLS` 中） |
| 进程内队友 | ✅ 允许（在 `IN_PROCESS_TEAMMATE_ALLOWED_TOOLS` 中） |
| 协调器模式 | ❌ 禁止（不在 `COORDINATOR_MODE_ALLOWED_TOOLS` 中） |

#### 5.2.3 自动模式白名单
TaskUpdateTool 在 `SAFE_YOLO_ALLOWLISTED_TOOLS` 中，被自动模式分类器视为**安全工具**，无需额外权限检查。

### 5.3 与 Agent Swarm 的集成

```
┌─────────────────────────────────────────────────────────────┐
│                    Agent Swarm 架构                          │
├─────────────────────────────────────────────────────────────┤
│  Team Lead (主线程)                                          │
│    ├─ 创建/分配任务 via TaskCreateTool                      │
│    ├─ 查看任务 via TaskListTool                             │
│    └─ 更新任务 via TaskUpdateTool                           │
├─────────────────────────────────────────────────────────────┤
│  In-Process Teammates (进程内队友)                            │
│    ├─ 获取任务 via TaskGetTool                              │
│    ├─ 更新任务 via TaskUpdateTool  ← 共享任务列表             │
│    └─ 发送消息 via SendMessageTool                          │
├─────────────────────────────────────────────────────────────┤
│  共享状态：~/.claude/tasks/{teamName}/*.json                 │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 并发竞争条件
- **风险**: 虽然工具声明为并发安全，但在极端并发场景（30+ agents）下，文件锁重试可能耗尽
- **缓解**: 锁配置支持 30 次重试，总等待时间约 2.6 秒
- **建议**: 监控高并发场景下的锁竞争指标

#### 6.1.2 Hooks 阻塞风险
- **风险**: TaskCompleted hooks 可能长时间运行（默认超时 10 分钟），阻塞任务完成
- **缓解**: 支持 AbortSignal 取消
- **建议**: 考虑为 hooks 设置更短的默认超时

#### 6.1.3 验证代理提示的误报
- **风险**: 正则 `/verif/i` 可能匹配到非验证任务（如 "Verify configuration" 作为普通任务）
- **建议**: 使用更精确的匹配模式或元数据标记

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| 更新不存在的任务 | 返回 `success: false, error: 'Task not found'` |
| 删除已删除的任务 | 返回 `success: false, error: 'Failed to delete task'` |
| 设置相同值 | 字段不会加入 `updatedFields`，不会触发更新 |
| metadata 合并 null 值 | 从现有 metadata 中删除对应键 |
| 阻塞不存在的任务 | `blockTask` 返回 false，不加入 updatedFields |

### 6.3 改进建议

#### 6.3.1 功能增强
1. **批量更新支持**: 当前仅支持单任务更新，考虑支持 `taskIds: string[]` 批量操作
2. **事务性更新**: 当前多字段更新非原子性，考虑增加事务包装
3. **更新历史**: 记录任务变更历史，支持审计和回滚

#### 6.3.2 性能优化
1. **缓存层**: 高频读取场景下，考虑在内存中缓存任务列表
2. **增量同步**: 大规模任务列表的 UI 更新可考虑增量同步

#### 6.3.3 可观测性
1. **Metrics**: 添加任务状态流转的计数器（如 `task_completed_total`）
2. **Tracing**: 在 TaskCompleted hooks 执行中添加 span 标记

#### 6.3.4 代码质量
1. **类型安全**: `metadata` 当前为 `Record<string, unknown>`，考虑使用更严格的类型
2. **错误分类**: 当前错误为字符串，建议改为结构化错误码

### 6.4 测试建议

当前未发现针对 TaskUpdateTool 的专用单元测试。建议补充：

1. **基础功能测试**: 各字段的更新、删除操作
2. **并发测试**: 多 agent 同时更新同一任务
3. **Hooks 集成测试**: TaskCompleted hooks 的阻塞和通过场景
4. **Agent Swarm 测试**: 自动所有权分配、邮箱通知
5. **边界测试**: 不存在的任务、无效的状态流转

---

## 附录：相关常量与配置

### A.1 工具名称常量
```typescript
// src/tools/TaskUpdateTool/constants.ts
export const TASK_UPDATE_TOOL_NAME = 'TaskUpdate'
```

### A.2 任务状态常量
```typescript
// src/utils/tasks.ts
export const TASK_STATUSES = ['pending', 'in_progress', 'completed'] as const
```

### A.3 锁配置
```typescript
// src/utils/tasks.ts
const LOCK_OPTIONS = {
  retries: { retries: 30, minTimeout: 5, maxTimeout: 100 }
}
```

### A.4 验证代理类型
```typescript
// src/tools/AgentTool/constants.ts
export const VERIFICATION_AGENT_TYPE = 'verification'
```
