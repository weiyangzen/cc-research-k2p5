# 研究文档：src/utils/todo

> 研究范围：代码、脚本、配置、测试及必要实现上下文  
> 目标对象：`src/utils/todo/types.ts` 及其在全库中的调用链与状态流转  
> 执行器：kimi (k2p5)  
> 生成时间：2026-04-01

---

## 一、场景与职责

`src/utils/todo` 是 Claude Code 中**旧版待办事项（Todo v1）的核心类型定义目录**。整个目录仅包含一个文件 `types.ts`，职责非常聚焦：

1. **用 Zod v4 定义 Todo 数据结构的运行时校验 Schema**（`TodoItemSchema`、`TodoListSchema`、`TodoStatusSchema`）。
2. **导出对应的 TypeScript 类型别名**（`TodoItem`、`TodoList`），供全库在编译期使用。
3. **通过 `lazySchema` 延迟 Schema 构造**，避免模块初始化时立即创建复杂的 Zod 对象，减少启动开销。

该目录本身不包含业务逻辑，但它是以下关键能力的**数据契约层**：
- `TodoWriteTool`（模型写入 todo 列表的工具）
- `AppStateStore` 中 `todos` 状态的类型约束
- 会话恢复（`sessionRestore.ts`）从 transcript 反序列化 todo 列表
- 附件系统（`attachments.ts`）生成 `todo_reminder` 提醒
- 远程代理任务（`RemoteAgentTask`）展示远程会话的 todo 进度

> 注意：Claude Code 目前存在两套任务系统并行：
> - **Todo v1**：以 `TodoWriteTool` + `AppState.todos` + `src/utils/todo/types.ts` 为代表，主要服务于非交互式/SDK 场景。
> - **Task v2**：以 `TaskCreateTool` / `TaskUpdateTool` + `src/utils/tasks.ts` 为代表，基于文件持久化，主要服务于交互式场景。切换由 `isTodoV2Enabled()` 控制。

---

## 二、功能点目的

### 2.1 数据契约：TodoItem

```ts
// src/utils/todo/types.ts
export const TodoItemSchema = lazySchema(() =>
  z.object({
    content: z.string().min(1, 'Content cannot be empty'),
    status: TodoStatusSchema(),
    activeForm: z.string().min(1, 'Active form cannot be empty'),
  }),
)
export type TodoItem = z.infer<ReturnType<typeof TodoItemSchema>>
```

| 字段 | 类型 | 业务含义 |
|------|------|----------|
| `content` | `string` (min 1) | 任务描述的祈使形式，如 "Run tests" |
| `status` | `"pending" \| "in_progress" \| "completed"` | 任务状态 |
| `activeForm` | `string` (min 1) | 任务描述的现在进行时形式，用于 UI 展示，如 "Running tests" |

### 2.2 数据契约：TodoList

```ts
export const TodoListSchema = lazySchema(() => z.array(TodoItemSchema()))
export type TodoList = z.infer<ReturnType<typeof TodoListSchema>>
```

`TodoList` 即 `TodoItem[]`，是 `AppState.todos[agentId]`、`TodoWriteTool` 输入输出、以及远程任务状态中的统一列表类型。

### 2.3 延迟初始化机制

依赖 `src/utils/lazySchema.ts`：

```ts
export function lazySchema<T>(factory: () => T): () => T {
  let cached: T | undefined
  return () => (cached ??= factory())
}
```

所有 Schema 导出的是**工厂函数**而非 Zod 对象本身。调用方在首次访问时才会触发 `z.object(...)` 的构造，并缓存结果。这在大型工具链注册阶段有助于减少不必要的初始化开销。

---

## 三、具体技术实现

### 3.1 关键流程 1：模型更新 Todo 列表（写入路径）

**入口**：`src/tools/TodoWriteTool/TodoWriteTool.ts`

1. 模型在需要跟踪进度时调用 `TodoWriteTool`，输入为 `{ todos: TodoList }`。
2. `call` 方法获取当前 `appState`，以 `context.agentId ?? getSessionId()` 作为 `todoKey`。
3. 如果所有任务状态均为 `completed`，则将 `newTodos` 设为空数组（自动清空已完成列表）；否则保留传入的列表。
4. 更新 `AppState.todos[todoKey]`。
5. 若满足特定条件（主线程、3+ 项全部完成、无 verification 步骤、且 feature gate 开启），在返回结果中附加 `verificationNudgeNeeded`，提示模型 spawn verification agent。

```ts
// TodoWriteTool.ts 核心逻辑片段
const oldTodos = appState.todos[todoKey] ?? []
const allDone = todos.every(_ => _.status === 'completed')
const newTodos = allDone ? [] : todos

context.setAppState(prev => ({
  ...prev,
  todos: { ...prev.todos, [todoKey]: newTodos },
}))
```

### 3.2 关键流程 2：会话恢复时重建 Todo 状态（读取路径）

**入口**：`src/utils/sessionRestore.ts` -> `extractTodosFromTranscript`

1. 当用户通过 `--resume` 或 `--continue` 恢复会话时，系统会扫描 transcript（`Message[]`）。
2. 从后向前遍历，找到**最后一次**模型调用 `TodoWrite`（工具名匹配 `TODO_WRITE_TOOL_NAME`）的 `tool_use` 块。
3. 提取该 `tool_use` 的 `input.todos`，用 `TodoListSchema().safeParse(...)` 进行校验。
4. 若解析成功，将结果写入 `AppState.todos[getSessionId()]`。

> 该恢复逻辑仅在 `!isTodoV2Enabled()` 时执行。交互式模式默认启用 v2，因此 v1 的 todo 恢复主要服务于 SDK/非交互式用户。

### 3.3 关键流程 3：Todo Reminder 附件注入

**入口**：`src/utils/attachments.ts` -> `getTodoReminderAttachments`

1. 每轮模型请求前，附件系统会检查当前工具箱是否包含 `TodoWriteTool`。
2. 若存在 `BriefTool`，则跳过 reminder（避免与 brief 工作流冲突）。
3. 扫描消息历史，计算：
   - `turnsSinceLastTodoWrite`：自上次使用 TodoWrite 以来的 assistant 轮数
   - `turnsSinceLastReminder`：自上次收到 `todo_reminder` attachment 以来的轮数
4. 当两者均达到阈值 `10`（`TODO_REMINDER_CONFIG.TURNS_SINCE_WRITE` / `TURNS_BETWEEN_REMINDERS`）时，从 `AppState.todos[todoKey]` 读取当前列表，生成 `type: 'todo_reminder'` 的附件。

```ts
// attachments.ts 阈值配置
export const TODO_REMINDER_CONFIG = {
  TURNS_SINCE_WRITE: 10,
  TURNS_BETWEEN_REMINDERS: 10,
} as const
```

### 3.4 关键流程 4：远程代理任务展示 Todo 进度

**入口**：`src/tasks/RemoteAgentTask/RemoteAgentTask.tsx`

1. `RemoteAgentTaskState` 包含 `todoList: TodoList` 字段。
2. 在轮询远程会话事件时（`startRemoteSessionPolling`），当 `logGrew` 为真，调用 `extractTodoListFromLog(accumulatedLog)`。
3. 该函数同样从后向前扫描 assistant 消息，找到最后一次 `TodoWrite` 的 `tool_use`，用 `TodoWriteTool.inputSchema.safeParse(input)` 提取 `todos`。
4. 提取结果更新到任务状态的 `todoList`，供 UI 进度展示使用。

### 3.5 数据结构汇总

| Schema / Type | 定义位置 | 运行时形状 | 主要消费方 |
|---------------|----------|------------|------------|
| `TodoStatusSchema` | `src/utils/todo/types.ts` | `z.enum(['pending','in_progress','completed'])` | `TodoItemSchema` |
| `TodoItemSchema` | `src/utils/todo/types.ts` | `{ content, status, activeForm }` | `TodoListSchema`, `TodoWriteTool` |
| `TodoListSchema` | `src/utils/todo/types.ts` | `TodoItem[]` | `AppStateStore`, `sessionRestore.ts`, `attachments.ts` |
| `TodoItem` / `TodoList` | `src/utils/todo/types.ts` | TS 类型别名 | 全库 6+ 处直接 import |

---

## 四、关键代码路径与文件引用

### 4.1 目标目录

```
src/utils/todo/
└── types.ts          # 唯一文件，定义 Schema 与类型
```

### 4.2 直接调用方（按引用类型分类）

| 文件 | 引用内容 | 作用 |
|------|----------|------|
| `src/tools/TodoWriteTool/TodoWriteTool.ts` | `TodoListSchema` | 工具输入/输出 Schema 定义 |
| `src/state/AppStateStore.ts` | `TodoList` (type) | `AppState.todos: { [agentId: string]: TodoList }` |
| `src/utils/sessionRestore.ts` | `TodoList`, `TodoListSchema` | 从 transcript 恢复 todo 状态 |
| `src/utils/attachments.ts` | `TodoList` (type) | `todo_reminder` attachment 内容类型 |
| `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx` | `TodoList` (type) | 远程任务状态中的 `todoList` |
| `src/utils/background/remote/remoteSession.ts` | `TodoList` (type) | `BackgroundRemoteSession.todoList` |

### 4.3 间接依赖

| 文件 | 作用 |
|------|------|
| `src/utils/lazySchema.ts` | 提供 `lazySchema` 工厂，延迟 Zod 对象构造 |
| `src/tools/TodoWriteTool/constants.ts` | `TODO_WRITE_TOOL_NAME = 'TodoWrite'` |
| `src/tools/TodoWriteTool/prompt.ts` | 定义 TodoWrite 的 Prompt 与 Description |
| `src/utils/tasks.ts` | v2 任务系统，包含 `isTodoV2Enabled()` 切换逻辑 |

---

## 五、依赖与外部交互

### 5.1 运行时依赖

- **`zod/v4`**：Schema 定义的核心库。`types.ts` 直接 `import { z } from 'zod/v4'`。
- **`src/utils/lazySchema.ts`**：本地工具函数，无外部依赖。

### 5.2 与 v2 任务系统的关系

`src/utils/tasks.ts` 中的 `isTodoV2Enabled()` 是两套系统的总开关：

```ts
export function isTodoV2Enabled(): boolean {
  if (isEnvTruthy(process.env.CLAUDE_CODE_ENABLE_TASKS)) {
    return true
  }
  return !getIsNonInteractiveSession()
}
```

- **交互式模式**（默认）：`isTodoV2Enabled() === true`，`TodoWriteTool` 被 `isEnabled` 关闭（`return !isTodoV2Enabled()`），`TaskCreateTool` / `TaskUpdateTool` 启用，`AppState.todos` 基本不被使用。
- **非交互式/SDK 模式**：`isTodoV2Enabled() === false`，`TodoWriteTool` 启用，`AppState.todos` 活跃，`src/utils/todo/types.ts` 成为数据契约核心。
- 用户可通过环境变量 `CLAUDE_CODE_ENABLE_TASKS=1` 强制在任意模式下启用 v2。

### 5.3 与状态管理的关系

`AppStateStore.ts` 中 `todos` 的默认值为空对象：

```ts
// AppStateStore.ts
export type AppState = DeepImmutable<{
  // ...
}> & {
  // ...
  todos: { [agentId: string]: TodoList }
  // ...
}

// getDefaultAppState()
todos: {}
```

`agentId` 的解析优先级：
1. 子 agent 的 `context.agentId`
2. 当前会话的 `getSessionId()`

这意味着主线程和每个子 agent 拥有独立的 todo 命名空间。

---

## 六、风险、边界与改进建议

### 6.1 已识别的风险

1. **无测试覆盖**
   - `src/utils/todo` 目录及直接调用链中，未找到针对 `TodoListSchema` 解析、`extractTodosFromTranscript`、或 `getTodoReminderAttachments` 的单元测试。Schema 变更或 transcript 格式变化容易引入回归。

2. **v1 / v2 双轨运行的维护成本**
   - 两套任务系统（`TodoWriteTool` vs `TaskCreateTool`/`TaskUpdateTool`）在代码库中并行存在，状态存储方式完全不同（内存 `AppState.todos` vs 文件系统 `~/.claude/tasks/`）。
   - 新功能（如任务阻塞关系、任务认领）仅在 v2 中实现，v1 用户无法享受。

3. **`activeForm` 的强约束**
   - `TodoItemSchema` 要求 `activeForm` 为必填且 `min(1)`。若未来有自动化脚本或迁移逻辑生成 todo 数据时遗漏该字段，会导致 `safeParse` 失败，进而静默丢失 todo 列表（`sessionRestore.ts` 和 `RemoteAgentTask` 在解析失败时均返回 `[]`）。

4. **RemoteAgentTask 使用 `inputSchema` 而非 `TodoListSchema` 直接解析**
   - `extractTodoListFromLog` 调用的是 `TodoWriteTool.inputSchema.safeParse(input)`，虽然底层也包含 `TodoListSchema`，但多了一层工具级封装。若未来 `TodoWriteTool` 的输入结构变化（如增加新字段），该解析逻辑可能产生意外行为。

5. **附件 reminder 的硬编码阈值**
   - `TURNS_SINCE_WRITE: 10` 和 `TURNS_BETWEEN_REMINDERS: 10` 是固定常量，未与模型能力或用户偏好关联。对于长会话，10 轮的间隔可能过短或过长。

### 6.2 边界情况

- **所有任务完成即清空**：`TodoWriteTool` 在 `allDone` 时写入空数组 `[]`，而非保留已完成记录。这意味着用户无法在历史中查看已完成的 todo 项（除非从 transcript 中手动提取）。
- **跨恢复会话的 todo 丢失**：若 v1 用户在交互式客户端恢复一个非交互式会话，`isTodoV2Enabled()` 为 true，导致 `extractTodosFromTranscript` 被跳过，`AppState.todos` 不会被恢复。
- **子 agent 的独立命名空间**：子 agent 的 todo 列表以 `agentId` 为 key，主线程以 `sessionId` 为 key。子 agent 完成后，其 todo 列表仍留在 `AppState.todos` 中，目前未见显式清理逻辑。

### 6.3 改进建议

1. **补充单元测试**
   - 为 `TodoListSchema` 添加边界测试（空数组、缺少 `activeForm`、非法 `status`）。
   - 为 `extractTodosFromTranscript` 和 `extractTodoListFromLog` 添加模拟 transcript 测试，覆盖解析成功、解析失败、无 TodoWrite 记录等场景。

2. **统一任务系统或明确弃用路径**
   - 若 v2 是长期方向，建议为 v1 添加明确的弃用计划，并逐步将 SDK/非交互式场景迁移到 v2，减少双轨维护成本。

3. **Schema 兼容性考虑**
   - 若未来需要向后兼容旧数据，可考虑将 `activeForm` 设为 `.optional()` 并在消费端提供默认值（如 `content + 'ing'`），降低迁移风险。

4. **RemoteAgentTask 解析对齐**
   - 建议 `extractTodoListFromLog` 直接使用 `TodoListSchema().safeParse(input.todos)`，与 `sessionRestore.ts` 保持一致，减少因工具输入结构变化带来的耦合。

5. **清理僵尸 todo 数据**
   - 在子 agent 任务终止时，考虑清理 `AppState.todos[agentId]`，避免状态膨胀。

---

## 七、附录：引用文件完整列表

```
src/utils/todo/types.ts
src/utils/lazySchema.ts
src/tools/TodoWriteTool/TodoWriteTool.ts
src/tools/TodoWriteTool/constants.ts
src/tools/TodoWriteTool/prompt.ts
src/state/AppStateStore.ts
src/utils/sessionRestore.ts
src/utils/attachments.ts
src/utils/tasks.ts
src/tasks/RemoteAgentTask/RemoteAgentTask.tsx
src/utils/background/remote/remoteSession.ts
```
