# TaskOutputTool 深度研究文档

## 1. 场景与职责

### 1.1 核心定位
TaskOutputTool 是 Claude Code CLI 中用于**检索后台任务输出**的专用工具。它提供了一个统一的接口，允许主会话或代理查询各种类型后台任务（Shell、Agent、Remote）的执行状态和输出内容。

### 1.2 使用场景
- **后台 Shell 任务输出获取**：用户通过 BashTool 以 background 模式启动的命令（如长时间运行的构建、测试）
- **子代理任务结果获取**：通过 AgentTool 启动的本地子代理（local_agent）执行结果
- **远程会话任务获取**：通过 RemoteAgentTask 启动的云端代理任务输出
- **任务状态轮询**：非阻塞方式检查任务是否完成

### 1.3 架构位置
```
┌─────────────────────────────────────────────────────────────┐
│                      Claude Code CLI                        │
├─────────────────────────────────────────────────────────────┤
│  Tool Layer:  TaskOutputTool ◄────┬────► AgentTool         │
│           (统一任务输出获取)        │    (创建子代理)          │
│                                    │                        │
│  Task Layer: LocalShellTask  LocalAgentTask  RemoteAgentTask│
│              (本地Shell)      (本地代理)       (远程代理)     │
│                                    │                        │
│  Storage:   DiskTaskOutput ◄───────┘ (磁盘输出存储)          │
│             getTaskOutput()                                 │
└─────────────────────────────────────────────────────────────┘
```

### 1.4 重要状态说明
该工具已被标记为 **DEPRECATED**（代码注释：`[Deprecated] — prefer Read on the task output file path`）。推荐的做法是直接使用 Read 工具读取任务输出文件路径，而非通过 TaskOutputTool 间接获取。

---

## 2. 功能点目的

### 2.1 核心功能

| 功能 | 描述 | 输入参数 |
|------|------|----------|
| 获取任务输出 | 读取指定任务的 stdout/stderr 输出 | `task_id` |
| 阻塞等待 | 等待任务完成后再返回结果 | `block: true` (默认) |
| 非阻塞检查 | 立即返回当前状态，不等待 | `block: false` |
| 超时控制 | 设置最大等待时间 | `timeout` (默认 30s, 最大 600s) |

### 2.2 输出数据结构

```typescript
type TaskOutputToolOutput = {
  retrieval_status: 'success' | 'timeout' | 'not_ready';
  task: TaskOutput | null;
};

type TaskOutput = {
  task_id: string;
  task_type: TaskType;      // 'local_bash' | 'local_agent' | 'remote_agent' | ...
  status: string;           // 'pending' | 'running' | 'completed' | 'failed' | 'killed'
  description: string;
  output: string;
  exitCode?: number | null; // Shell 任务特有
  error?: string;           // 错误信息
  prompt?: string;          // Agent 任务特有（输入提示）
  result?: string;          // Agent 任务特有（清理后的结果）
};
```

### 2.3 向后兼容
- 支持别名：`['AgentOutputTool', 'BashOutputTool']` —— 这两个是工具重命名前的旧名称
- 统一了原本分散的 AgentOutputTool 和 BashOutputTool 功能

---

## 3. 具体技术实现

### 3.1 输入参数 Schema

```typescript
const inputSchema = z.strictObject({
  task_id: z.string().describe('The task ID to get output from'),
  block: semanticBoolean(z.boolean().default(true))
    .describe('Whether to wait for completion'),
  timeout: z.number().min(0).max(600000).default(30000)
    .describe('Max wait time in ms')
});
```

### 3.2 核心执行流程

```
call(input, context)
  │
  ├─► 1. 验证输入（validateInput）
  │     - 检查 task_id 是否存在
  │     - 检查任务是否存在于 AppState.tasks 中
  │
  ├─► 2. 获取任务状态
  │     - 从 context.getAppState().tasks[task_id] 读取
  │
  ├─► 3. 分支处理
  │     │
  │     ├─► block=false（非阻塞）
  │     │     - 任务已完成 → 标记 notified=true, 返回 success
  │     │     - 任务运行中 → 返回 not_ready
  │     │
  │     └─► block=true（阻塞）
  │           - 发送进度消息：waiting_for_task
  │           - 调用 waitForTaskCompletion() 轮询等待
  │           - 超时 → 返回 timeout
  │           - 完成 → 标记 notified=true, 返回 success
  │
  └─► 4. 返回 ToolResult<TaskOutputToolOutput>
```

### 3.3 等待任务完成机制

```typescript
async function waitForTaskCompletion(
  taskId: string,
  getAppState: () => { tasks?: Record<string, TaskState> },
  timeoutMs: number,
  abortController?: AbortController
): Promise<TaskState | null>
```

- **轮询间隔**：100ms (`sleep(100)`)
- **终止条件**：
  - 任务状态变为非 running/pending（completed/failed/killed）
  - 超时（timeoutMs 耗尽）
  - 收到 AbortSignal（用户取消）

### 3.4 任务输出获取（getTaskOutputData）

针对不同任务类型的差异化处理：

```typescript
async function getTaskOutputData(task: TaskState): Promise<TaskOutput> {
  if (task.type === 'local_bash') {
    // Shell 任务：优先从内存中的 shellCommand.taskOutput 获取
    // 回退到磁盘文件读取
  }
  
  if (task.type === 'local_agent') {
    // Agent 任务：优先使用内存中的 cleanResult（清理后的最终结果）
    // 回退到磁盘输出（JSONL 转录的文本提取）
  }
  
  if (task.type === 'remote_agent') {
    // 远程任务：从磁盘获取输出
  }
}
```

### 3.5 磁盘输出管理

磁盘输出由 `src/utils/task/diskOutput.ts` 中的 `DiskTaskOutput` 类管理：

```typescript
class DiskTaskOutput {
  #path: string;           // 输出文件路径
  #fileHandle: FileHandle | null;
  #queue: string[];        // 写入队列
  #bytesWritten = 0;
  #capped = false;         // 是否达到 5GB 上限
  
  append(content: string): void;
  flush(): Promise<void>;
  cancel(): void;
}
```

**关键设计**：
- 使用**私有字段**（#path）确保封装
- **队列+单 drain 循环**避免内存泄漏（避免 chained .then() 闭包累积）
- **O_NOFOLLOW 标志**：防止沙箱内的符号链接攻击
- **5GB 上限**：`MAX_TASK_OUTPUT_BYTES = 5 * 1024 * 1024 * 1024`

### 3.6 输出格式化

```typescript
// src/utils/task/outputFormatting.ts
export function formatTaskOutput(
  output: string,
  taskId: string
): { content: string; wasTruncated: boolean }
```

- 默认上限：32,000 字符（`TASK_MAX_OUTPUT_DEFAULT`）
- 可配置上限：160,000 字符（`TASK_MAX_OUTPUT_UPPER_LIMIT`）
- 截断策略：保留尾部内容，添加文件路径提示

### 3.7 UI 渲染

TaskOutputTool 实现了完整的 React UI 渲染：

| 方法 | 功能 |
|------|------|
| `renderToolUseMessage` | 渲染工具使用消息（显示 blocking/non-blocking） |
| `renderToolUseTag` | 渲染任务 ID 标签 |
| `renderToolUseProgressMessage` | 渲染等待进度（"Waiting for task (esc to give additional instructions)"） |
| `renderToolResultMessage` | 渲染结果（TaskOutputResultDisplay 组件） |

**TaskOutputResultDisplay** 根据任务类型差异化渲染：
- `local_bash` → 使用 `BashToolResultMessage` 组件
- `local_agent` → 使用 `AgentPromptDisplay` + `AgentResponseDisplay`
- `remote_agent` → 简单文本输出

### 3.8 结果映射到 API

```typescript
mapToolResultToToolResultBlockParam(data, toolUseID): ToolResultBlockParam
```

生成 XML 格式的工具结果：
```xml
<retrieval_status>success</retrieval_status>
<task_id>a1b2c3d4</task_id>
<task_type>local_bash</task_type>
<status>completed</status>
<exit_code>0</exit_code>
<output>
[命令输出内容]
</output>
```

---

## 4. 关键代码路径与文件引用

### 4.1 主要文件

| 文件路径 | 职责 |
|----------|------|
| `src/tools/TaskOutputTool/TaskOutputTool.tsx` | 工具主实现（584 行） |
| `src/tools/TaskOutputTool/constants.ts` | 工具名称常量 `TASK_OUTPUT_TOOL_NAME = 'TaskOutput'` |
| `src/utils/task/diskOutput.ts` | 磁盘输出管理（DiskTaskOutput 类） |
| `src/utils/task/framework.ts` | 任务框架（updateTaskState, pollTasks） |
| `src/utils/task/outputFormatting.ts` | 输出格式化 |

### 4.2 类型定义

| 文件路径 | 类型 |
|----------|------|
| `src/Tool.ts` | `Tool<ToolInput, ToolOutput, Progress>` 接口定义 |
| `src/Task.ts` | `TaskType`, `TaskStatus`, `TaskStateBase` |
| `src/tasks/types.ts` | `TaskState` 联合类型 |
| `src/tasks/LocalShellTask/guards.ts` | `LocalShellTaskState` |
| `src/tasks/LocalAgentTask/LocalAgentTask.tsx` | `LocalAgentTaskState` |
| `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx` | `RemoteAgentTaskState` |

### 4.3 调用方

| 调用方 | 用途 |
|--------|------|
| `src/tools.ts` | 注册到全局工具列表 `getAllBaseTools()` |
| `src/constants/tools.ts` | 被加入 `ALL_AGENT_DISALLOWED_TOOLS`（子代理禁止调用） |

### 4.4 被调用方

| 被调用模块 | 用途 |
|------------|------|
| `src/utils/task/diskOutput.ts` | `getTaskOutput()` 读取磁盘输出 |
| `src/utils/task/framework.ts` | `updateTaskState()` 更新任务状态 |
| `src/utils/task/outputFormatting.ts` | `formatTaskOutput()` 格式化输出 |
| `src/utils/messages.ts` | `extractTextContent()` 提取文本内容 |
| `src/tools/BashTool/BashToolResultMessage.tsx` | 渲染 Bash 结果 |
| `src/tools/AgentTool/UI.tsx` | `AgentPromptDisplay`, `AgentResponseDisplay` |

---

## 5. 依赖与外部交互

### 5.1 依赖模块

```typescript
// 核心依赖
import { buildTool, type ToolDef } from '../../Tool.js';
import type { TaskType } from '../../Task.js';
import type { TaskState } from '../../tasks/types.js';
import type { LocalAgentTaskState } from '../../tasks/LocalAgentTask/LocalAgentTask.js';
import type { LocalShellTaskState } from '../../tasks/LocalShellTask/guards.js';
import type { RemoteAgentTaskState } from '../../tasks/RemoteAgentTask/RemoteAgentTask.js';

// 工具函数
import { getTaskOutput } from '../../utils/task/diskOutput.js';
import { updateTaskState } from '../../utils/task/framework.js';
import { formatTaskOutput } from '../../utils/task/outputFormatting.js';
import { extractTextContent } from '../../utils/messages.js';
import { sleep } from '../../utils/sleep.js';
import { jsonParse } from '../../utils/slowOperations.js';

// UI 组件
import { AgentPromptDisplay, AgentResponseDisplay } from '../AgentTool/UI.js';
import BashToolResultMessage from '../BashTool/BashToolResultMessage.js';
```

### 5.2 全局状态交互

TaskOutputTool 通过 `ToolUseContext` 访问和修改全局状态：

```typescript
type ToolUseContext = {
  getAppState(): AppState;           // 读取任务状态
  setAppState(f: (prev: AppState) => AppState): void;  // 更新任务状态
  abortController: AbortController;  // 取消信号
  // ... 其他上下文
};
```

**状态更新模式**：
```typescript
// 标记任务已通知（防止重复通知）
updateTaskState(task_id, toolUseContext.setAppState, t => ({
  ...t,
  notified: true
}));
```

### 5.3 权限控制

- `isReadOnly`: 返回 `true` —— 该工具是只读的，不会修改系统状态
- `isConcurrencySafe`: 返回 `this.isReadOnly?.(_input) ?? false` —— 只读工具可并发执行
- `checkPermissions`: 使用默认实现（自动允许）

### 5.4 工具禁用规则

在 `src/constants/tools.ts` 中，TaskOutputTool 被加入以下禁用集合：

```typescript
export const ALL_AGENT_DISALLOWED_TOOLS = new Set([
  TASK_OUTPUT_TOOL_NAME,  // 子代理禁止调用
  // ... 其他禁用工具
]);
```

**原因**：防止子代理递归获取任务输出，避免复杂的嵌套依赖。

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 描述 | 严重程度 |
|------|------|----------|
| 已弃用状态 | 工具已被标记为 DEPRECATED，未来可能移除 | 中 |
| 超时处理 | 默认 30s 超时可能不足以等待长时间任务 | 低 |
| 输出截断 | 大输出（>32KB）会被截断，需读取文件 | 低 |
| 磁盘空间 | 任务输出上限 5GB，超限后丢弃内容 | 低 |
| 符号链接攻击 | 已通过 O_NOFOLLOW 缓解 | 已缓解 |

### 6.2 边界情况

1. **任务不存在**：返回错误 `No task found with ID: ${task_id}`
2. **任务被删除后调用**：`waitForTaskCompletion` 返回 null
3. **超时后任务仍运行**：返回 `retrieval_status: 'timeout'`，但仍包含当前输出
4. **取消操作**：支持通过 `abortController` 取消等待
5. **并发调用**：只读工具支持并发，但同一任务的多次调用可能产生竞态

### 6.3 改进建议

#### 6.3.1 迁移路径（高优先级）
由于工具已弃用，建议：
1. **文档更新**：明确推荐直接使用 `Read` 工具读取任务输出文件
2. **迁移助手**：提供自动迁移脚本，将 `TaskOutputTool` 调用替换为 `Read` 调用
3. **移除计划**：设定版本时间表，逐步移除该工具

#### 6.3.2 功能增强
1. **流式输出**：当前需等待任务完成才能获取输出，可考虑支持流式推送
2. **输出过滤**：增加正则/关键字过滤功能，只返回匹配行
3. **进度回调**：提供更细粒度的进度回调（如每 10% 输出进度）

#### 6.3.3 性能优化
1. **轮询间隔可配置**：当前固定 100ms，可根据任务类型动态调整
2. **内存优化**：大输出处理时使用生成器而非一次性加载
3. **缓存策略**：对已完成任务的输出增加缓存层

#### 6.3.4 可观测性
1. **指标收集**：添加任务等待时间、超时率等指标
2. **日志增强**：增加更详细的调试日志（当前仅依赖错误日志）
3. **Tracing**：集成 OpenTelemetry 追踪任务输出获取链路

### 6.4 测试建议

关键测试场景：
1. 阻塞/非阻塞模式的行为差异
2. 超时处理（包括超时后任务完成的情况）
3. 不同任务类型（bash/agent/remote）的输出格式
4. 大输出截断和文件引用
5. 取消信号处理
6. 任务不存在/已被清理的边界情况

---

## 7. 附录

### 7.1 相关命令

```bash
# 查看任务列表（获取 task_id）
/tasks

# 使用 TaskOutputTool 获取输出（已弃用）
TaskOutput({ task_id: "a1b2c3d4", block: true, timeout: 60000 })

# 推荐方式：直接读取输出文件
Read({ file_path: "/tmp/claude-code/session-id/tasks/a1b2c3d4.output" })
```

### 7.2 相关常量

```typescript
// src/tools/TaskOutputTool/constants.ts
export const TASK_OUTPUT_TOOL_NAME = 'TaskOutput';

// src/utils/task/outputFormatting.ts
export const TASK_MAX_OUTPUT_DEFAULT = 32_000;
export const TASK_MAX_OUTPUT_UPPER_LIMIT = 160_000;

// src/utils/task/diskOutput.ts
export const MAX_TASK_OUTPUT_BYTES = 5 * 1024 * 1024 * 1024; // 5GB
export const DEFAULT_MAX_READ_BYTES = 8 * 1024 * 1024;       // 8MB
```

### 7.3 版本历史

- **初始版本**：作为 `AgentOutputTool` 和 `BashOutputTool` 分别实现
- **合并版本**：统一为 `TaskOutputTool`，保留别名向后兼容
- **当前状态**：已弃用，推荐使用 `Read` 工具直接读取输出文件

---

*文档生成时间：2026-04-01*
*研究范围：src/tools/TaskOutputTool/ 及其直接依赖*
