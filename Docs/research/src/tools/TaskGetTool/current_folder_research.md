# src/tools/TaskGetTool 深度研究文档

> 研究范围：TaskGetTool 实现及其完整上下文依赖（调用方、被调用方、配置、测试、脚本）
> 研究时间：2026-04-01
> 执行器：kimi (k2p5)

---

## 一、场景与职责

### 1.1 定位

`TaskGetTool` 是 Claude Code CLI **任务管理 V2（TodoV2）** 体系中的**只读查询工具**，负责根据任务 ID 从本地任务列表中检索单个任务的完整详情。它与 `TaskCreateTool`、`TaskUpdateTool`、`TaskListTool` 共同构成任务管理的 CRUD 接口，是 Agent 在复杂会话中跟踪、理解和执行多步骤任务的关键基础设施。

### 1.2 核心职责

| 职责 | 说明 |
|------|------|
| **单任务检索** | 通过 `taskId` 精确查询任务详情 |
| **依赖关系暴露** | 返回任务的 `blocks`（阻塞哪些任务）和 `blockedBy`（被哪些任务阻塞） |
| **状态可读** | 返回 `pending` / `in_progress` / `completed` 三种状态 |
| **上下文支撑** | 为 Agent 在开始工作前获取完整任务描述和依赖上下文 |

### 1.3 使用场景

1. **任务启动前确认**：Agent 被分配任务后，调用 `TaskGet` 获取完整需求
2. **依赖检查**：验证 `blockedBy` 列表是否为空，确认前置任务已完成
3. **任务协调**：多 Agent（Swarm/Teammate）场景下，各 Agent 查询共享任务列表中的任务详情
4. **状态审计**：用户或 Agent 需要了解某个特定任务的当前状态和描述

---

## 二、功能点目的

### 2.1 输入输出设计

**输入 Schema**（`src/tools/TaskGetTool/TaskGetTool.ts:13-17`）：

```typescript
z.strictObject({
  taskId: z.string().describe('The ID of the task to retrieve'),
})
```

- 极简输入：仅需要 `taskId`，降低模型调用门槛
- `strictObject`：拒绝未知字段，确保输入纯净

**输出 Schema**（`src/tools/TaskGetTool/TaskGetTool.ts:20-33`）：

```typescript
z.object({
  task: z.object({
    id: z.string(),
    subject: z.string(),
    description: z.string(),
    status: TaskStatusSchema(),      // 'pending' | 'in_progress' | 'completed'
    blocks: z.array(z.string()),     // 此任务阻塞的任务 ID 列表
    blockedBy: z.array(z.string()),  // 阻塞此任务的任务 ID 列表
  }).nullable(),
})
```

- 返回 `nullable`：任务不存在时返回 `null` 而非抛错，让模型自行处理
- 字段裁剪：相比底层 `Task` 类型（`src/utils/tasks.ts:76-88`），`TaskGetTool` 刻意**不返回** `owner`、`activeForm`、`metadata` 等字段，保持输出精简

### 2.2 Prompt 设计意图

`src/tools/TaskGetTool/prompt.ts` 明确指导模型：

- **何时使用**：需要完整描述和上下文、理解依赖关系、被分配任务后
- **关键提示**：`"After fetching a task, verify its blockedBy list is empty before beginning work"`
- **与 TaskList 的关系**：`TaskList` 看概览，`TaskGet` 看详情，两者配合使用

### 2.3 与相关工具的分工

| 工具 | 职责 | 与 TaskGetTool 的关系 |
|------|------|----------------------|
| `TaskCreateTool` | 创建新任务 | TaskGet 查询 TaskCreate 创建的任务 |
| `TaskUpdateTool` | 更新/删除任务 | TaskGet 获取更新前的基准状态 |
| `TaskListTool` | 列出所有任务摘要 | TaskList 提供 ID，TaskGet 提供详情 |
| `TaskStopTool` | 停止后台任务 | 与任务管理无关，属于执行控制 |

---

## 三、具体技术实现

### 3.1 工具构建模式

`TaskGetTool` 遵循项目统一的 `buildTool` 工厂模式（`src/Tool.ts:783-792`）：

```typescript
export const TaskGetTool = buildTool({
  name: TASK_GET_TOOL_NAME,           // 'TaskGet'
  searchHint: 'retrieve a task by ID',
  maxResultSizeChars: 100_000,
  shouldDefer: true,                  // 支持延迟加载
  isEnabled() { return isTodoV2Enabled() },
  isConcurrencySafe() { return true },
  isReadOnly() { return true },
  // ...
} satisfies ToolDef<InputSchema, Output>)
```

**关键元数据决策**：

| 属性 | 值 | 原因 |
|------|-----|------|
| `shouldDefer` | `true` | 属于非核心工具，可通过 `ToolSearchTool` 延迟加载，减少上下文占用 |
| `isConcurrencySafe` | `true` | 纯文件读取，无写操作，可安全并行 |
| `isReadOnly` | `true` | 不修改任何状态，无需权限确认 |
| `maxResultSizeChars` | `100_000` | 单个任务描述通常很小，上限充裕 |

### 3.2 核心执行流程

```
call({ taskId })
  → getTaskListId()              # 解析当前任务列表 ID
  → getTask(taskListId, taskId)  # 文件系统读取任务 JSON
  → 构造输出对象（字段裁剪）
  → 返回 { data: { task: {...} } }
```

**代码路径**：`src/tools/TaskGetTool/TaskGetTool.ts:73-98`

```typescript
async call({ taskId }) {
  const taskListId = getTaskListId()
  const task = await getTask(taskListId, taskId)

  if (!task) {
    return { data: { task: null } }
  }

  return {
    data: {
      task: {
        id: task.id,
        subject: task.subject,
        description: task.description,
        status: task.status,
        blocks: task.blocks,
        blockedBy: task.blockedBy,
      },
    },
  }
}
```

### 3.3 底层存储与读取协议

#### 3.3.1 任务列表 ID 解析

`getTaskListId()`（`src/utils/tasks.ts:199-210`）按优先级解析：

1. `CLAUDE_CODE_TASK_LIST_ID` 环境变量
2. In-process teammate 的 `teamName`（通过 `getTeammateContext()`）
3. `CLAUDE_CODE_TEAM_NAME` 环境变量
4. `leaderTeamName`（通过 `TeamCreateTool` 设置）
5. `getSessionId()` 作为兜底

#### 3.3.2 文件存储路径

```typescript
getTasksDir(taskListId) => ~/.claude/tasks/<sanitized_taskListId>/
getTaskPath(taskListId, taskId) => ~/.claude/tasks/<taskListId>/<taskId>.json
```

**路径安全**：`sanitizePathComponent()` 将非 `[a-zA-Z0-9_-]` 字符替换为 `-`，防止路径遍历。

#### 3.3.3 `getTask()` 实现细节

`src/utils/tasks.ts:310-350`：

```typescript
export async function getTask(taskListId: string, taskId: string): Promise<Task | null> {
  const path = getTaskPath(taskListId, taskId)
  try {
    const content = await readFile(path, 'utf-8')
    const data = jsonParse(content) as { status?: string }

    // TEMPORARY: Migrate old status names for existing sessions (ant-only)
    if (process.env.USER_TYPE === 'ant') {
      if (data.status === 'open') data.status = 'pending'
      else if (data.status === 'resolved') data.status = 'completed'
      else if (['planning', 'implementing', 'reviewing', 'verifying'].includes(data.status)) {
        data.status = 'in_progress'
      }
    }

    const parsed = TaskSchema().safeParse(data)
    if (!parsed.success) {
      logForDebugging(`[Tasks] Task ${taskId} failed schema validation`)
      return null
    }
    return parsed.data
  } catch (e) {
    const code = getErrnoCode(e)
    if (code === 'ENOENT') return null
    logError(e)
    return null
  }
}
```

**关键行为**：
- **无锁读取**：`getTask()` 不获取文件锁，依赖文件系统原子性
- **状态迁移**：ant 内部用户的历史任务状态自动迁移到 V2 状态名
- **容错设计**：文件不存在（ENOENT）、JSON 损坏、Schema 验证失败均返回 `null`，不抛异常
- **日志策略**：调试日志记录失败原因，但不中断调用链

### 3.4 结果渲染

`mapToolResultToToolResultBlockParam()`（`src/tools/TaskGetTool/TaskGetTool.ts:99-127`）将结构化输出转换为人类可读的文本：

```
Task #3: Implement user auth
Status: in_progress
Description: Add JWT-based authentication to the API
Blocked by: #1, #2
Blocks: #4
```

- 任务不存在时返回 `"Task not found"`
- `blocks` / `blockedBy` 仅在非空时显示，保持输出简洁

### 3.5 Schema 延迟加载

```typescript
const inputSchema = lazySchema(() => z.strictObject({...}))
const outputSchema = lazySchema(() => z.object({...}))
```

`lazySchema`（`src/utils/lazySchema.ts`）是简单的 memoized factory，避免模块加载时立即构造所有 Zod schema，降低启动开销。

---

## 四、关键代码路径与文件引用

### 4.1 TaskGetTool 自身文件

| 文件 | 说明 |
|------|------|
| `src/tools/TaskGetTool/TaskGetTool.ts` | 工具主实现（128 行） |
| `src/tools/TaskGetTool/constants.ts` | 工具名称常量 `TASK_GET_TOOL_NAME = 'TaskGet'` |
| `src/tools/TaskGetTool/prompt.ts` | 工具描述和 Prompt 文本 |

### 4.2 直接依赖

| 文件 | 说明 |
|------|------|
| `src/Tool.ts` | `buildTool` 工厂、`ToolDef` 类型定义 |
| `src/utils/lazySchema.ts` | `lazySchema` 延迟加载辅助函数 |
| `src/utils/tasks.ts` | `getTask`、`getTaskListId`、`isTodoV2Enabled`、`TaskStatusSchema` |

### 4.3 工具注册与权限

| 文件 | 说明 |
|------|------|
| `src/tools.ts:83,219` | 导入并注册到 `getAllBaseTools()`，条件启用（`isTodoV2Enabled()`） |
| `src/constants/tools.ts:22,79` | 定义为 `IN_PROCESS_TEAMMATE_ALLOWED_TOOLS` 成员 |
| `src/utils/permissions/classifierDecision.ts:13,69` | 列入 `SAFE_YOLO_ALLOWLISTED_TOOLS`，自动模式免分类器检查 |

### 4.4 调用方

| 文件 | 调用方式 | 说明 |
|------|----------|------|
| `src/tools.ts` | 静态导入注册 | 工具池组装 |
| `src/utils/swarm/inProcessRunner.ts:53,990` | 常量引用 | 确保 in-process teammate 始终拥有 TaskGet 工具权限 |
| `src/utils/permissions/classifierDecision.ts` | 常量引用 | 自动模式安全白名单 |

### 4.5 被调用方（执行链）

```
QueryEngine / runAgent
  → toolExecution.ts
    → findToolByName('TaskGet')
      → validateInput (Zod)
        → TaskGetTool.call({ taskId })
          → getTaskListId()
            → getTask(taskListId, taskId)
              → fs.readFile(~/.claude/tasks/.../taskId.json)
```

---

## 五、依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 |
|------|------|
| `zod/v4` | 输入/输出 Schema 定义与验证 |
| `fs/promises`（间接） | `getTask()` 通过 `readFile` 读取任务文件 |
| `bun:bundle`（间接） | `isTodoV2Enabled()` 不直接依赖，但工具注册体系使用 `feature()` 做编译时剔除 |

### 5.2 内部依赖关系图

```
src/tools/TaskGetTool/
├── TaskGetTool.ts
│   ├── src/Tool.ts                    (buildTool, ToolDef)
│   ├── src/utils/lazySchema.ts        (lazySchema)
│   └── src/utils/tasks.ts             (getTask, getTaskListId, isTodoV2Enabled, TaskStatusSchema)
│       ├── fs/promises                (readFile)
│       ├── src/utils/envUtils.ts      (getClaudeConfigHomeDir, isEnvTruthy)
│       ├── src/utils/errors.ts        (getErrnoCode)
│       ├── src/utils/lockfile.ts      (createTask/updateTask 使用，getTask 不使用)
│       └── src/bootstrap/state.ts     (getSessionId)
├── constants.ts
└── prompt.ts
```

### 5.3 与任务管理家族的协作

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  TaskCreateTool │────→│   tasks.json    │←────│   TaskGetTool   │
│  TaskUpdateTool │     │  (filesystem)   │     │   TaskListTool  │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

所有任务工具共享同一文件系统存储后端（`src/utils/tasks.ts`），通过 `taskListId` 隔离不同会话/团队的任务列表。

### 5.4 与 Swarm/Teammate 的集成

`src/utils/swarm/inProcessRunner.ts:982-995` 在构建 teammate 的 `agentDefinition` 时，强制将 `TaskGet` 注入允许工具列表：

```typescript
tools: agentDefinition?.tools
  ? [...new Set([...agentDefinition.tools, SEND_MESSAGE_TOOL_NAME, TASK_GET_TOOL_NAME, ...])]
  : ['*']
```

这意味着即使自定义 agent 定义显式限制了工具列表，in-process teammate 仍然**必须**能够调用 `TaskGet`，以支持任务协调。

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 无独立测试覆盖

- **现状**：项目中**没有**专门针对 `TaskGetTool` 的单元测试或集成测试文件。对 `getTask()` 的测试也未能找到。
- **风险**：Schema 变更、字段裁剪逻辑、结果渲染格式的修改缺乏自动化回归保护。
- **缓解**：`TaskGetTool` 逻辑极简，主要依赖 `src/utils/tasks.ts` 的稳定性，但渲染逻辑（`mapToolResultToToolResultBlockParam`）仍可能因需求变更而漂移。

#### 6.1.2 静默失败风险

- **现状**：`getTask()` 对所有异常（ENOENT、JSON 损坏、Schema 失败）均返回 `null`。
- **风险**：模型收到 `"Task not found"` 后，无法区分"任务确实不存在"和"任务文件损坏"，可能做出错误决策（如重新创建任务导致重复）。
- **缓解**：当前设计符合"fail-soft"哲学，但在调试场景下信息不足。

#### 6.1.3 非交互式会话可用性受限

- **现状**：`isTodoV2Enabled()`（`src/utils/tasks.ts:133-139`）在非交互式会话中默认返回 `false`，除非显式设置 `CLAUDE_CODE_ENABLE_TASKS=true`。
- **风险**：SDK/CI 场景下 Agent 无法使用 TaskGet，被迫回退到 `TodoWriteTool`（V1），造成任务管理接口不一致。

#### 6.1.4 延迟加载的可用性依赖

- **现状**：`shouldDefer: true` 意味着 `TaskGet` 在启用 ToolSearch 时不会出现在初始工具列表中。
- **风险**：如果模型不知道 `TaskGet` 的存在，可能先调用 `TaskList` 后不知如何获取详情；但 `ToolSearchTool` 的 `searchHint: 'retrieve a task by ID'` 和 Prompt 中的交叉引用可以缓解此问题。

### 6.2 边界条件

| 边界 | 行为 |
|------|------|
| **taskId 不存在** | 返回 `{ task: null }`，渲染为 `"Task not found"` |
| **taskId 包含非法字符** | `sanitizePathComponent()` 替换为 `-`，可能指向错误文件 |
| **任务文件被并发修改** | 无锁读取，可能读到中间状态或旧状态；`jsonParse` 失败则返回 `null` |
| **任务文件超大** | 无大小限制，但任务 JSON 通常很小（KB 级） |
| **空任务列表目录** | `readdir` 在 `listTasks` 中失败返回 `[]`；`getTask` 直接 ENOENT → `null` |

### 6.3 改进建议

#### 6.3.1 增加测试覆盖

建议添加针对以下场景的测试：

1. **正常查询**：创建任务后通过 `TaskGetTool.call()` 成功检索
2. **不存在任务**：返回 `null` 且渲染正确
3. **字段裁剪**：确认 `owner`、`activeForm`、`metadata` 不被暴露
4. **状态迁移**：ant 环境下旧状态名（`open` → `pending` 等）正确迁移
5. **并发安全**：模拟文件被删除/损坏时的容错行为

#### 6.3.2 区分失败原因

当前 `getTask()` 对所有错误统一返回 `null`。可考虑在调试模式下返回更详细的错误信息，或在输出中增加 `error` 字段（需权衡模型理解成本）。

#### 6.3.3 统一非交互式会话行为

`isTodoV2Enabled()` 的默认逻辑对 SDK 用户不够友好。建议：
- 当检测到 `CLAUDE_CODE_ENABLE_TASKS` 时强制启用（已有）
- 或在未来版本中将 Task 工具作为默认启用项，与交互模式对齐

#### 6.3.4 考虑缓存优化

在 Swarm 场景中，多个 teammate 可能高频查询同一任务。`getTask()` 每次均触发磁盘 `readFile`，可考虑：
- 在 `src/utils/tasks.ts` 层引入短期内存缓存（需处理失效通知，已有 `onTasksUpdated` 信号机制）
- 或在 `TaskGetTool` 层缓存最近查询结果

#### 6.3.5 输出增强

当前输出不包含 `owner` 和 `metadata`，在多 Agent 协作场景下信息不足。建议评估是否将 `owner` 加入输出（`TaskListTool` 已暴露 `owner`），以便模型判断任务是否已被认领。

---

## 七、附录

### 7.1 工具常量

```typescript
// src/tools/TaskGetTool/constants.ts
export const TASK_GET_TOOL_NAME = 'TaskGet'
```

### 7.2 任务状态枚举

```typescript
// src/utils/tasks.ts:69
export const TASK_STATUSES = ['pending', 'in_progress', 'completed'] as const
```

### 7.3 环境变量控制

| 变量 | 影响 |
|------|------|
| `CLAUDE_CODE_ENABLE_TASKS=true` | 强制启用 TaskGetTool（覆盖非交互式禁用） |
| `CLAUDE_CODE_TASK_LIST_ID` | 显式指定任务列表 ID |
| `CLAUDE_CODE_TEAM_NAME` | 团队模式下共享任务列表 |

### 7.4 相关工具白名单引用

```typescript
// src/constants/tools.ts:77-88
export const IN_PROCESS_TEAMMATE_ALLOWED_TOOLS = new Set([
  TASK_CREATE_TOOL_NAME,
  TASK_GET_TOOL_NAME,
  TASK_LIST_TOOL_NAME,
  TASK_UPDATE_TOOL_NAME,
  SEND_MESSAGE_TOOL_NAME,
  // ...
])
```

```typescript
// src/utils/permissions/classifierDecision.ts:56-94
const SAFE_YOLO_ALLOWLISTED_TOOLS = new Set([
  // ...
  TASK_GET_TOOL_NAME,
  // ...
])
```

---

*文档结束*
