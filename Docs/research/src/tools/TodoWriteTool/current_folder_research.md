# TodoWriteTool 研究文档

## 1. 场景与职责

### 1.1 定位
`TodoWriteTool` 是 Claude Code CLI 中的一个核心任务管理工具，用于在会话期间创建和管理结构化的待办事项列表（todo list）。它是 V1 版本的任务管理系统，与 V2 版本的 Task 工具（TaskCreateTool/TaskUpdateTool/TaskListTool/TaskGetTool）并存。

### 1.2 核心职责
- **任务追踪**：帮助 AI 助手在复杂多步骤任务中跟踪进度
- **用户可见性**：让用户了解任务执行进度和整体状态
- **会话状态管理**：将待办事项列表存储在 AppState 中，按 agentId 或 sessionId 隔离
- **验证提醒**：在完成任务列表时，智能提示是否需要验证步骤（verification agent）

### 1.3 使用场景
根据 `prompt.ts` 中的定义，以下场景应该使用 TodoWriteTool：
1. 复杂多步骤任务（3个或更多不同步骤）
2. 非平凡复杂任务（需要仔细规划或多个操作）
3. 用户明确要求使用待办列表
4. 用户提供多个任务（编号或逗号分隔）
5. 收到新指令后，立即将用户需求捕获为待办事项
6. 开始处理任务时，将其标记为 `in_progress`
7. 完成任务后，标记为 `completed` 并添加后续任务

**不应使用场景**：单一简单任务、纯粹对话或信息查询、少于3个简单步骤的任务。

---

## 2. 功能点目的

### 2.1 任务状态管理
- **pending**: 任务尚未开始
- **in_progress**: 当前正在处理（任何时刻只能有一个任务处于此状态）
- **completed**: 任务已完成

### 2.2 双形式任务描述
每个任务必须提供两种形式：
- `content`: 祈使形式（如 "Run tests", "Build the project"）
- `activeForm`: 现在进行时形式（如 "Running tests", "Building the project"）

### 2.3 验证提醒功能（Verification Nudge）
当满足以下条件时，工具会在结果中附加验证提醒：
1. 功能开关 `VERIFICATION_AGENT` 启用
2. GrowthBook 配置 `tengu_hive_evidence` 为 true
3. 非子代理上下文（`!context.agentId`）
4. 所有任务都已完成（`allDone`）
5. 任务数量 >= 3
6. 没有任何任务包含 "verif" 字样（不区分大小写）

提醒内容会建议用户调用验证代理（`subagent_type="verification"`）来验证工作成果。

### 2.4 自动清理
当所有任务都标记为 `completed` 时，工具会自动清空待办列表（返回空数组），避免已完成任务的累积。

---

## 3. 具体技术实现

### 3.1 文件结构
```
src/tools/TodoWriteTool/
├── TodoWriteTool.ts  # 主工具实现
├── constants.ts      # 工具名称常量
└── prompt.ts         # 工具描述和提示词
```

### 3.2 数据结构

#### 输入 Schema
```typescript
{
  todos: TodoList  // 更新后的待办事项列表
}
```

#### 输出 Schema
```typescript
{
  oldTodos: TodoList,           // 更新前的列表
  newTodos: TodoList,           // 更新后的列表
  verificationNudgeNeeded?: boolean  // 是否需要验证提醒
}
```

#### TodoItem 结构（来自 `src/utils/todo/types.ts`）
```typescript
{
  content: string,      // 任务内容（祈使形式）
  status: 'pending' | 'in_progress' | 'completed',
  activeForm: string    // 进行时形式
}
```

### 3.3 核心流程

#### 调用流程
1. **接收输入**：获取新的 `todos` 列表
2. **获取上下文**：
   - 通过 `context.getAppState()` 获取当前应用状态
   - 使用 `context.agentId ?? getSessionId()` 确定 todo 键
3. **读取旧状态**：从 `appState.todos[todoKey]` 获取旧列表
4. **判断完成状态**：检查是否所有任务都已完成
5. **自动清理**：如果全部完成，新列表设为空数组
6. **验证提醒检查**：根据条件决定是否添加验证提醒
7. **更新状态**：通过 `context.setAppState()` 更新 todos
8. **返回结果**：包含旧列表、新列表和验证提醒标志

#### 关键代码路径
```typescript
// 获取 todo 键（支持子代理隔离）
const todoKey = context.agentId ?? getSessionId()
const oldTodos = appState.todos[todoKey] ?? []

// 自动清理逻辑
const allDone = todos.every(_ => _.status === 'completed')
const newTodos = allDone ? [] : todos

// 验证提醒逻辑
let verificationNudgeNeeded = false
if (
  feature('VERIFICATION_AGENT') &&
  getFeatureValue_CACHED_MAY_BE_STALE('tengu_hive_evidence', false) &&
  !context.agentId &&
  allDone &&
  todos.length >= 3 &&
  !todos.some(t => /verif/i.test(t.content))
) {
  verificationNudgeNeeded = true
}

// 状态更新
context.setAppState(prev => ({
  ...prev,
  todos: {
    ...prev.todos,
    [todoKey]: newTodos,
  },
}))
```

### 3.4 工具配置

| 属性 | 值 | 说明 |
|------|-----|------|
| `name` | `'TodoWrite'` | 工具名称 |
| `searchHint` | `'manage the session task checklist'` | 工具搜索提示 |
| `maxResultSizeChars` | `100_000` | 最大结果大小 |
| `strict` | `true` | 启用严格模式 |
| `shouldDefer` | `true` | 支持延迟加载 |
| `isEnabled` | `!isTodoV2Enabled()` | V2 启用时禁用 |

### 3.5 权限控制
- **无需权限检查**：`checkPermissions` 直接返回 `allow`
- **自动分类器输入**：返回 `${input.todos.length} items`

---

## 4. 关键代码路径与文件引用

### 4.1 工具定义文件
- **`src/tools/TodoWriteTool/TodoWriteTool.ts`**：主实现文件
- **`src/tools/TodoWriteTool/constants.ts`**：导出 `TODO_WRITE_TOOL_NAME = 'TodoWrite'`
- **`src/tools/TodoWriteTool/prompt.ts`**：工具描述和使用指南（184行详细提示词）

### 4.2 类型定义
- **`src/utils/todo/types.ts`**：TodoItem 和 TodoList 的 Zod Schema 定义
- **`src/state/AppStateStore.ts`**：AppState 中的 `todos: { [agentId: string]: TodoList }` 定义

### 4.3 工具注册
- **`src/tools.ts`**：
  - 第56行：`import { TodoWriteTool } from './tools/TodoWriteTool/TodoWriteTool.js'`
  - 第208行：在 `getAllBaseTools()` 中注册

### 4.4 常量定义
- **`src/constants/tools.ts`**：
  - 第11行：导入 `TODO_WRITE_TOOL_NAME`
  - 第58行：加入 `ASYNC_AGENT_ALLOWED_TOOLS` 集合

### 4.5 系统集成

#### 系统提示词集成
- **`src/constants/prompts.ts`**：
  - 第17行：导入工具名称
  - 第270行：在任务工具名称解析中使用

#### 会话恢复
- **`src/utils/sessionRestore.ts`**：
  - 第22行：导入工具名称
  - 第77-93行：`extractTodosFromTranscript()` 从历史消息中提取待办列表

#### 附件系统
- **`src/utils/attachments.ts`**：
  - 第25行：导入工具名称
  - 第3271-3277行：检查工具是否可用
  - 第3296-3310行：`getTodoReminderAttachments()` 待办提醒附件生成

#### 自动模式分类器
- **`src/utils/permissions/classifierDecision.ts`**：
  - 第20行：导入工具名称
  - 第67行：加入 `SAFE_YOLO_ALLOWLISTED_TOOLS` 白名单

#### 远程代理任务
- **`src/tasks/RemoteAgentTask/RemoteAgentTask.tsx`**：
  - 第7行：导入 TodoWriteTool
  - 第365-379行：`extractTodoListFromLog()` 从 SDK 日志提取待办列表

#### 工具选择器
- **`src/components/agents/ToolSelector.tsx`**：
  - 第21行：导入 TodoWriteTool
  - 第53行：归类为只读工具（READ_ONLY bucket）

#### BashTool 提示词
- **`src/tools/BashTool/prompt.ts`**：
  - 第24行：导入 TodoWriteTool
  - 第114、156行：在提示词中引用，禁止在 Bash 中使用 TodoWriteTool

#### TaskUpdateTool
- **`src/tools/TaskUpdateTool/TaskUpdateTool.ts`**：
  - 第330行注释：说明其验证提醒逻辑镜像 TodoWriteTool

---

## 5. 依赖与外部交互

### 5.1 直接依赖

| 依赖 | 来源 | 用途 |
|------|------|------|
| `z` (zod/v4) | zod | Schema 验证 |
| `feature` | bun:bundle | 功能开关检查 |
| `getSessionId` | ../../bootstrap/state.js | 获取会话 ID |
| `getFeatureValue_CACHED_MAY_BE_STALE` | ../../services/analytics/growthbook.js | GrowthBook 配置读取 |
| `buildTool`, `ToolDef` | ../../Tool.js | 工具构建基架 |
| `lazySchema` | ../../utils/lazySchema.js | 延迟 Schema 构造 |
| `isTodoV2Enabled` | ../../utils/tasks.js | V2 任务系统状态 |
| `TodoListSchema` | ../../utils/todo/types.js | 待办列表类型定义 |
| `VERIFICATION_AGENT_TYPE` | ../AgentTool/constants.js | 验证代理类型常量 |

### 5.2 状态交互
- **读取**：`context.getAppState().todos[todoKey]`
- **写入**：`context.setAppState(prev => ({ ...prev, todos: {...} }))`

### 5.3 功能开关依赖
- `VERIFICATION_AGENT`：控制验证提醒功能是否启用
- `tengu_hive_evidence` (GrowthBook)：控制验证提醒的具体行为

### 5.4 与 V2 任务系统的关系
- V2 任务系统（TaskCreateTool 等）启用时（`isTodoV2Enabled()` 返回 true），TodoWriteTool 自动禁用
- V2 系统适用于交互式 CLI 会话，TodoWriteTool 保留用于非交互式会话或特定场景

---

## 6. 风险、边界与改进建议

### 6.1 风险点

#### 6.1.1 状态隔离风险
- **问题**：`todoKey` 使用 `context.agentId ?? getSessionId()`，子代理和主线程有独立的待办列表
- **影响**：子代理无法直接更新主线程的待办列表，可能导致进度不同步
- **缓解**：通过 `TaskOutputTool` 或其他机制在子代理完成时同步状态

#### 6.1.2 自动清理的潜在数据丢失
- **问题**：所有任务完成时自动清空列表（`allDone ? [] : todos`）
- **影响**：用户无法查看已完成的任务历史
- **缓解**：这是设计决策，历史可通过消息记录查看

#### 6.1.3 验证提醒的误触发
- **问题**：正则 `/verif/i` 检查任务内容是否包含验证步骤，可能误匹配（如 "verification" 出现在其他上下文）
- **影响**：可能遗漏真正的验证步骤提醒

#### 6.1.4 GrowthBook 缓存值
- **问题**：使用 `getFeatureValue_CACHED_MAY_BE_STALE` 读取配置，可能使用过期值
- **影响**：验证提醒功能可能在配置变更后行为不一致

### 6.2 边界条件

#### 6.2.1 空列表处理
- 输入空数组 `[]` 时，`allDone` 为 `true`（`every()` 对空数组返回 true）
- 结果：新列表仍为空，符合预期

#### 6.2.2 大量任务
- `maxResultSizeChars` 设为 100,000，可支持大量任务
- 无单个任务数量限制，但受限于结果大小

#### 6.2.3 并发访问
- 工具本身无锁机制，依赖 React/AppState 的更新机制
- 同一 agent 的并发调用可能产生竞态条件

### 6.3 改进建议

#### 6.3.1 持久化支持
- **现状**：待办列表仅存储在内存中，会话重启后丢失（除非从历史消息恢复）
- **建议**：可选的磁盘持久化，或自动同步到 V2 任务系统

#### 6.3.2 验证提醒增强
- **现状**：简单的正则匹配检测验证步骤
- **建议**：
  - 使用更精确的匹配模式
  - 支持配置验证步骤的关键字
  - 考虑任务依赖关系判断是否需要验证

#### 6.3.3 与 V2 系统统一
- **现状**：V1 和 V2 系统并存，逻辑分散
- **建议**：
  - 考虑将 TodoWriteTool 实现为 V2 系统的包装器
  - 统一验证提醒逻辑（当前在 TodoWriteTool 和 TaskUpdateTool 中重复）

#### 6.3.4 子代理同步
- **现状**：子代理的待办列表与主线程隔离
- **建议**：
  - 支持子代理更新父代理的待办列表
  - 或在子代理完成时自动合并进度

#### 6.3.5 测试覆盖
- **现状**：未发现针对 TodoWriteTool 的单元测试
- **建议**：添加测试覆盖：
  - 基本 CRUD 操作
  - 自动清理逻辑
  - 验证提醒条件判断
  - 子代理隔离

### 6.4 相关 TODO/FIXME
- 代码中未发现明确的 TODO 或 FIXME 标记
- 但在 `TaskUpdateTool.ts` 中有注释说明验证提醒逻辑是镜像 TodoWriteTool 的，暗示需要保持同步

---

## 7. 附录

### 7.1 工具使用示例

```typescript
// 创建待办列表
await TodoWriteTool.call({
  todos: [
    { content: 'Analyze codebase', status: 'in_progress', activeForm: 'Analyzing codebase' },
    { content: 'Implement feature', status: 'pending', activeForm: 'Implementing feature' },
    { content: 'Run tests', status: 'pending', activeForm: 'Running tests' }
  ]
}, context)

// 更新任务状态
await TodoWriteTool.call({
  todos: [
    { content: 'Analyze codebase', status: 'completed', activeForm: 'Analyzing codebase' },
    { content: 'Implement feature', status: 'in_progress', activeForm: 'Implementing feature' },
    { content: 'Run tests', status: 'pending', activeForm: 'Running tests' }
  ]
}, context)

// 完成所有任务（自动清空）
await TodoWriteTool.call({
  todos: [
    { content: 'Analyze codebase', status: 'completed', activeForm: 'Analyzing codebase' },
    { content: 'Implement feature', status: 'completed', activeForm: 'Implementing feature' },
    { content: 'Run tests', status: 'completed', activeForm: 'Running tests' }
  ]
}, context)
// 结果：newTodos 为 []，可能附带验证提醒
```

### 7.2 版本历史
- **V1**：当前实现（TodoWriteTool）
- **V2**：文件系统持久化的任务系统（TaskCreateTool/TaskUpdateTool/TaskListTool/TaskGetTool）
- 两者通过 `isTodoV2Enabled()` 互斥启用
