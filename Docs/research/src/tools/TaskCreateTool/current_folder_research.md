# TaskCreateTool 研究文档

## 1. 场景与职责

### 1.1 定位
`TaskCreateTool` 是 Claude Code 任务管理系统（Todo V2）的核心工具之一，负责在任务列表中创建新的结构化任务。它是替代旧版 `TodoWriteTool` 的新一代任务管理工具集（TaskCreateTool/TaskGetTool/TaskUpdateTool/TaskListTool）的一部分。

### 1.2 使用场景
- **复杂多步骤任务**：当任务需要3个或更多不同步骤或操作时
- **非平凡复杂任务**：需要仔细规划或多重操作的任务
- **计划模式**：使用计划模式时，创建任务列表跟踪工作
- **用户明确要求**：用户直接要求使用待办列表时
- **多任务输入**：用户提供待办事项列表（编号或逗号分隔）时
- **接收新指令后**：立即将用户需求捕获为任务
- **Agent Swarms 协作**：在团队模式下，任务可以分配给队友

### 1.3 职责边界
- 仅负责任务的**创建**，不负责更新、删除或查询
- 所有创建的任务初始状态为 `pending`（待处理）
- 支持通过 `TaskUpdateTool` 后续设置依赖关系（blocks/blockedBy）
- 支持通过 `TaskUpdateTool` 后续分配任务所有者（owner）

---

## 2. 功能点目的

### 2.1 核心功能
| 功能 | 说明 |
|------|------|
| 任务创建 | 创建带有主题、描述、状态、所有者等属性的任务 |
| 自动展开任务列表 | 创建任务时自动展开任务列表面板 |
| Hook 集成 | 支持 `TaskCreated` Hook，允许外部逻辑拦截或响应任务创建 |
| 并发安全 | 支持多 Agent 并发环境下的任务创建（文件锁机制） |

### 2.2 输入参数
```typescript
{
  subject: string;           // 任务标题（祈使句，如 "Fix authentication bug"）
  description: string;       // 任务详细描述
  activeForm?: string;       // 进行时在进度条中显示（如 "Fixing authentication bug"）
  metadata?: Record<string, unknown>; // 任意元数据
}
```

### 2.3 输出结果
```typescript
{
  task: {
    id: string;      // 任务唯一ID（数字字符串，如 "1", "2"）
    subject: string; // 任务主题
  }
}
```

### 2.4 启用条件
- 默认在**交互式会话**中启用
- 非交互式会话（SDK模式）需设置环境变量 `CLAUDE_CODE_ENABLE_TASKS=true`
- 通过 `isTodoV2Enabled()` 函数判断

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 任务创建流程
```
TaskCreateTool.call()
  ├── 调用 createTask() 创建任务文件
  │     ├── 获取任务列表锁（文件锁）
  │     ├── 读取当前最高任务ID
  │     ├── 生成新ID = highestId + 1
  │     ├── 写入任务文件到 ~/.claude/tasks/{taskListId}/{id}.json
  │     └── 释放锁
  ├── 执行 TaskCreated Hooks
  │     ├── 遍历所有匹配的 hooks
  │     ├── 执行 hook（命令/prompt/agent/http/callback/function）
  │     └── 收集 blocking errors
  ├── 如果 hook 返回 blocking error
  │     └── 删除刚创建的任务，抛出错误
  └── 更新 AppState 展开任务列表
```

#### 3.1.2 Hook 执行流程
```
executeTaskCreatedHooks()
  ├── 构建 TaskCreatedHookInput
  │     ├── session_id, transcript_path, cwd
  │     ├── task_id, task_subject, task_description
  │     └── teammate_name, team_name（如果是 Agent Swarm）
  ├── 获取匹配的 hooks
  ├── 并行执行所有 hooks
  └── 返回 AggregatedHookResult 生成器
```

### 3.2 数据结构

#### 3.2.1 Task 结构（文件存储）
```typescript
type Task = {
  id: string;                    // 任务ID（如 "1"）
  subject: string;               // 主题
  description: string;           // 描述
  activeForm?: string;           // 进行时形式
  owner?: string;                // 所有者（agent ID 或名称）
  status: 'pending' | 'in_progress' | 'completed';
  blocks: string[];              // 阻塞的任务ID列表
  blockedBy: string[];           // 被阻塞的任务ID列表
  metadata?: Record<string, unknown>;
}
```

#### 3.2.2 TaskCreatedHookInput 结构
```typescript
type TaskCreatedHookInput = {
  hook_event_name: 'TaskCreated';
  session_id: string;
  transcript_path: string;
  cwd: string;
  permission_mode?: string;
  agent_id?: string;
  agent_type?: string;
  task_id: string;
  task_subject: string;
  task_description?: string;
  teammate_name?: string;
  team_name?: string;
}
```

### 3.3 存储协议

#### 3.3.1 文件存储位置
```
~/.claude/tasks/{taskListId}/
  ├── {id}.json          # 任务文件
  ├── .highwatermark     # 最高任务ID标记（防止ID重用）
  └── .lock              # 任务列表锁文件
```

#### 3.3.2 taskListId 解析优先级
1. `CLAUDE_CODE_TASK_LIST_ID` 环境变量
2. In-process teammate 上下文中的 teamName
3. `CLAUDE_CODE_TEAM_NAME` 环境变量
4. Leader team name（通过 TeamCreateTool 设置）
5. Session ID（独立会话回退）

#### 3.3.3 并发控制
- 使用 `proper-lockfile` 库实现文件锁
- 锁选项：最多30次重试，最小5ms，最大100ms超时
- 适用于多 Agent 并发环境（Agent Swarms）

### 3.4 关键命令/函数

#### 3.4.1 任务操作 API（src/utils/tasks.ts）
```typescript
// 创建任务
async function createTask(taskListId: string, taskData: Omit<Task, 'id'>): Promise<string>

// 获取任务
async function getTask(taskListId: string, taskId: string): Promise<Task | null>

// 更新任务
async function updateTask(taskListId: string, taskId: string, updates: Partial<Omit<Task, 'id'>>): Promise<Task | null>

// 删除任务
async function deleteTask(taskListId: string, taskId: string): Promise<boolean>

// 列出所有任务
async function listTasks(taskListId: string): Promise<Task[]>

// 认领任务
async function claimTask(taskListId: string, taskId: string, claimantAgentId: string, options?: ClaimTaskOptions): Promise<ClaimTaskResult>
```

#### 3.4.2 Hook 执行 API（src/utils/hooks.ts）
```typescript
async function* executeTaskCreatedHooks(
  taskId: string,
  taskSubject: string,
  taskDescription?: string,
  teammateName?: string,
  teamName?: string,
  permissionMode?: string,
  signal?: AbortSignal,
  timeoutMs?: number,
  toolUseContext?: ToolUseContext,
): AsyncGenerator<AggregatedHookResult>
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心实现文件
| 文件路径 | 说明 |
|---------|------|
| `src/tools/TaskCreateTool/TaskCreateTool.ts` | 工具主实现 |
| `src/tools/TaskCreateTool/constants.ts` | 工具名称常量 `TASK_CREATE_TOOL_NAME = 'TaskCreate'` |
| `src/tools/TaskCreateTool/prompt.ts` | 工具提示词和描述 |

### 4.2 依赖文件
| 文件路径 | 说明 |
|---------|------|
| `src/Tool.ts` | `buildTool` 工具构建器和 `Tool` 类型定义 |
| `src/utils/tasks.ts` | 任务 CRUD 操作和存储管理 |
| `src/utils/hooks.ts` | Hook 执行框架，`executeTaskCreatedHooks` |
| `src/utils/teammate.ts` | Agent Swarm 相关工具函数（getAgentName, getTeamName） |
| `src/utils/lazySchema.ts` | Zod schema 延迟加载工具 |

### 4.3 配置与注册
| 文件路径 | 说明 |
|---------|------|
| `src/tools.ts` | 工具注册，`getAllBaseTools()` 包含 TaskCreateTool |
| `src/constants/tools.ts` | 工具名称常量导出，Agent 工具白名单配置 |

### 4.4 Hook 相关
| 文件路径 | 说明 |
|---------|------|
| `src/entrypoints/sdk/coreSchemas.ts` | `TaskCreatedHookInputSchema` 定义 |
| `src/entrypoints/sdk/coreTypes.ts` | `HOOK_EVENTS` 包含 `'TaskCreated'` |
| `src/utils/hooks/hooksConfigManager.ts` | Hook 配置管理 |
| `src/utils/plugins/loadPluginHooks.ts` | 插件 Hook 加载 |

### 4.5 Agent Swarm 集成
| 文件路径 | 说明 |
|---------|------|
| `src/utils/swarm/inProcessRunner.ts` | In-process teammate 运行器，注入 TaskCreateTool 到工具列表 |
| `src/utils/teammateContext.ts` | Teammate AsyncLocalStorage 上下文 |

### 4.6 关键代码片段

#### 3.6.1 工具定义（TaskCreateTool.ts:48-138）
```typescript
export const TaskCreateTool = buildTool({
  name: TASK_CREATE_TOOL_NAME,
  searchHint: 'create a task in the task list',
  maxResultSizeChars: 100_000,
  shouldDefer: true,
  isEnabled() { return isTodoV2Enabled() },
  isConcurrencySafe() { return true },
  
  async call({ subject, description, activeForm, metadata }, context) {
    const taskId = await createTask(getTaskListId(), {
      subject, description, activeForm, status: 'pending',
      owner: undefined, blocks: [], blockedBy: [], metadata,
    })
    
    // 执行 hooks
    const blockingErrors: string[] = []
    const generator = executeTaskCreatedHooks(...)
    for await (const result of generator) {
      if (result.blockingError) {
        blockingErrors.push(getTaskCreatedHookMessage(result.blockingError))
      }
    }
    
    // 如果 hook 阻塞，删除任务并抛出错误
    if (blockingErrors.length > 0) {
      await deleteTask(getTaskListId(), taskId)
      throw new Error(blockingErrors.join('\n'))
    }
    
    // 自动展开任务列表
    context.setAppState(prev => ({
      ...prev,
      expandedView: 'tasks'
    }))
    
    return { data: { task: { id: taskId, subject } } }
  },
  
  mapToolResultToToolResultBlockParam(content, toolUseID) {
    const { task } = content as Output
    return {
      tool_use_id: toolUseID,
      type: 'tool_result',
      content: `Task #${task.id} created successfully: ${task.subject}`,
    }
  },
})
```

#### 3.6.2 Hook 消息格式化（src/utils/hooks.ts:1914-1918）
```typescript
export function getTaskCreatedHookMessage(blockingError: HookBlockingError): string {
  return `TaskCreated hook feedback:\n${blockingError.blockingError}`
}
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

#### 5.1.1 工具框架
- `buildTool`：工具构建器，提供默认值和类型安全
- `ToolUseContext`：工具执行上下文，包含 AppState、AbortController 等

#### 5.1.2 任务系统
- `createTask`：核心创建函数，处理文件存储和ID生成
- `deleteTask`：Hook 阻塞时回滚使用
- `getTaskListId`：解析当前任务列表ID
- `isTodoV2Enabled`：功能开关检查

#### 5.1.3 Hook 系统
- `executeTaskCreatedHooks`：执行所有 TaskCreated hooks
- `getTaskCreatedHookMessage`：格式化 hook 阻塞错误消息

#### 5.1.4 Agent Swarm
- `getAgentName`：获取当前 Agent 名称（用于 hook 输入）
- `getTeamName`：获取团队名称（用于任务列表隔离）

### 5.2 外部交互

#### 5.2.1 文件系统
- 任务存储在 `~/.claude/tasks/{taskListId}/` 目录
- 每个任务一个 JSON 文件
- 使用文件锁保证并发安全

#### 5.2.2 Hook 系统
- 支持多种 hook 类型：command、prompt、agent、http、callback、function
- Hook 可以通过返回 `blockingError` 阻止任务创建
- Hook 输入包含任务信息和上下文信息

#### 5.2.3 状态管理
- 通过 `context.setAppState` 更新 UI 状态（展开任务列表）
- 通过 `notifyTasksUpdated()` 通知任务列表更新

### 5.3 工具关系图
```
TaskCreateTool
  ├── depends on ──> TaskCreateTool/prompt.ts（提示词）
  ├── depends on ──> tasks.ts（CRUD操作）
  ├── depends on ──> hooks.ts（Hook执行）
  ├── depends on ──> teammate.ts（Agent信息）
  ├── depends on ──> Tool.ts（工具框架）
  ├── used by ────> tools.ts（工具注册）
  └── used by ────> inProcessRunner.ts（Agent Swarm）
```

---

## 6. 风险、边界与改进建议

### 6.1 风险点

#### 6.1.1 Hook 阻塞导致任务回滚
- **风险**：如果 TaskCreated hook 返回 blocking error，任务会被删除
- **影响**：用户可能看到任务创建成功后又消失
- **缓解**：Hook 应该谨慎使用 blocking 行为

#### 6.1.2 并发 ID 冲突
- **风险**：虽然使用文件锁，但在极端并发下（30+ Agents）可能超时
- **影响**：任务创建失败
- **缓解**：锁选项配置了30次重试，总等待时间约2.6秒

#### 6.1.3 任务列表ID解析复杂性
- **风险**：`getTaskListId()` 有多种解析路径，可能导致任务存储位置不一致
- **影响**：Agent 可能看不到其他 Agent 创建的任务
- **缓解**：Agent Swarm 使用统一的 teamName 作为 taskListId

### 6.2 边界情况

#### 6.2.1 任务ID上限
- 任务ID是数字字符串，从1开始递增
- 使用 `.highwatermark` 文件防止ID重用（即使任务被删除）
- 理论上无上限，但受限于文件系统

#### 6.2.2 任务主题长度
- 无明确长度限制
- 但过长主题可能影响 UI 显示

#### 6.2.3 元数据限制
- `metadata` 字段支持任意 JSON 对象
- 实际受限于文件系统存储和 JSON 序列化

### 6.3 改进建议

#### 6.3.1 增强错误处理
```typescript
// 建议：区分 hook 错误类型，提供更详细的错误信息
if (blockingErrors.length > 0) {
  await deleteTask(getTaskListId(), taskId)
  const errorDetails = blockingErrors.map(e => ({
    message: e,
    hookName: /* 记录哪个 hook 阻塞 */,
  }))
  throw new TaskCreationBlockedError(errorDetails)
}
```

#### 6.3.2 添加批量创建支持
- 当前每个任务需要一次工具调用
- 建议支持 `tasks: Array<{subject, description}>` 批量创建

#### 6.3.3 任务模板支持
- 支持预定义任务模板
- 通过 `templateId` 快速创建标准任务

#### 6.3.4 增强 Hook 输入
- 当前 hook 输入缺少创建者信息（除非是 teammate）
- 建议添加 `creatorType: 'user' | 'agent' | 'system'`

#### 6.3.5 任务创建事务
- 当前是先创建再可能回滚
- 建议改为预验证 hooks，通过后再真正创建

### 6.4 测试建议

#### 6.4.1 单元测试覆盖点
- Hook 阻塞时的回滚行为
- 并发任务创建（模拟多 Agent）
- 各种 taskListId 解析场景
- 元数据序列化/反序列化

#### 6.4.2 集成测试场景
- Agent Swarm 环境下任务共享
- Hook 链式执行（多个 hooks）
- 任务列表持久化恢复

---

## 7. 附录

### 7.1 相关工具对比

| 工具 | 功能 | 与 TaskCreateTool 关系 |
|------|------|----------------------|
| TodoWriteTool | 旧版任务管理 | 被 TaskCreateTool 替代 |
| TaskGetTool | 获取任务详情 | 读取 TaskCreateTool 创建的任务 |
| TaskUpdateTool | 更新任务 | 可修改 TaskCreateTool 创建的任务状态/所有者 |
| TaskListTool | 列出所有任务 | 可查询 TaskCreateTool 创建的任务 |
| TeamCreateTool | 创建团队 | 设置 teamName，影响 TaskCreateTool 的任务列表隔离 |

### 7.2 环境变量

| 变量名 | 作用 |
|--------|------|
| `CLAUDE_CODE_ENABLE_TASKS` | 强制启用任务系统（非交互式模式） |
| `CLAUDE_CODE_TASK_LIST_ID` | 显式指定任务列表ID |
| `CLAUDE_CODE_TEAM_NAME` | 团队名称（用于任务列表隔离） |

### 7.3 版本历史

- **初始版本**：TaskCreateTool 作为 Todo V2 的一部分引入
- **Agent Swarms 支持**：添加 teammate_name/team_name 到 hook 输入
- **并发安全**：添加文件锁机制支持多 Agent 并发
