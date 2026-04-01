# Task.ts 深度研究文档

## 1. 场景与职责

### 1.1 定位
`Task.ts` 是 Claude Code CLI 的任务系统核心类型定义模块。它提供了任务管理的基础类型、状态定义和工具函数，是整个任务子系统的类型基础。

### 1.2 核心职责
- **任务类型定义**: 定义各种任务类型（本地 bash、本地 agent、远程 agent 等）
- **任务状态管理**: 定义任务生命周期状态和状态转换判断
- **任务 ID 生成**: 提供类型安全、防冲突的任务 ID 生成算法
- **任务状态创建**: 提供任务状态基类的工厂函数
- **类型共享**: 作为任务相关类型的中央导出点，被多个模块引用

### 1.3 使用场景
- **任务创建**: 各种任务类型（LocalShellTask、LocalAgentTask 等）创建时
- **任务状态检查**: 判断任务是否处于终止状态
- **任务 ID 生成**: 为新任务生成唯一标识符
- **类型导入**: 其他模块导入任务相关类型

---

## 2. 功能点目的

### 2.1 任务类型系统 (TaskType)

#### 2.1.1 设计目标
定义 Claude Code 支持的所有任务类型，用于类型安全和运行时分发：

```typescript
export type TaskType =
  | 'local_bash'      // 本地 bash 命令执行
  | 'local_agent'     // 本地 Agent 任务
  | 'remote_agent'    // 远程 Agent 任务
  | 'in_process_teammate'  // 进程内队友任务
  | 'local_workflow'  // 本地工作流
  | 'monitor_mcp'     // MCP 监控任务
  | 'dream'           // Dream 任务（后台分析）
```

#### 2.1.2 类型用途
- **运行时类型检查**: 用于 `getTaskByType` 等多态分发
- **UI 渲染**: 根据类型渲染不同的任务进度 UI
- **权限控制**: 不同类型任务可能有不同的权限要求

### 2.2 任务状态系统 (TaskStatus)

#### 2.2.1 状态定义
```typescript
export type TaskStatus =
  | 'pending'    // 等待执行
  | 'running'    // 执行中
  | 'completed'  // 已完成
  | 'failed'     // 失败
  | 'killed'     // 被终止
```

#### 2.2.2 终止状态判断
```typescript
export function isTerminalTaskStatus(status: TaskStatus): boolean {
  return status === 'completed' || status === 'failed' || status === 'killed'
}
```

**用途**:
- 防止向已死亡的任务注入消息
- 清理已完成任务的 AppState 条目
- 孤儿任务清理路径的守卫

### 2.3 任务 ID 生成系统

#### 2.3.1 设计目标
- **类型前缀**: 通过前缀区分任务类型（便于调试和日志分析）
- **安全性**: 防止符号链接攻击（使用 O_NOFOLLOW）
- **唯一性**: 足够的熵防止冲突（36^8 ≈ 2.8 万亿组合）

#### 2.3.2 ID 前缀映射
```typescript
const TASK_ID_PREFIXES: Record<string, string> = {
  local_bash: 'b',           // 保持 'b' 向后兼容
  local_agent: 'a',
  remote_agent: 'r',
  in_process_teammate: 't',
  local_workflow: 'w',
  monitor_mcp: 'm',
  dream: 'd',
}
```

#### 2.3.3 生成算法
```typescript
export function generateTaskId(type: TaskType): string {
  const prefix = getTaskIdPrefix(type)
  const bytes = randomBytes(8)
  let id = prefix
  for (let i = 0; i < 8; i++) {
    id += TASK_ID_ALPHABET[bytes[i]! % TASK_ID_ALPHABET.length]
  }
  return id
}
```

**特点**:
- 使用 `crypto.randomBytes` 生成随机字节
- 大小写不敏感的安全字母表（数字 + 小写字母）
- 8 字符随机部分提供足够的熵

### 2.4 任务状态基类 (TaskStateBase)

#### 2.4.1 设计目标
提供所有任务类型共享的基础状态字段：

```typescript
export type TaskStateBase = {
  id: string                    // 任务唯一 ID
  type: TaskType               // 任务类型
  status: TaskStatus           // 当前状态
  description: string          // 任务描述
  toolUseId?: string           // 关联的工具使用 ID
  startTime: number            // 开始时间戳
  endTime?: number             // 结束时间戳（可选）
  totalPausedMs?: number       // 累计暂停时间
  outputFile: string           // 输出文件路径
  outputOffset: number         // 输出读取偏移量
  notified: boolean            // 是否已通知用户
}
```

#### 2.4.2 工厂函数
```typescript
export function createTaskStateBase(
  id: string,
  type: TaskType,
  description: string,
  toolUseId?: string,
): TaskStateBase
```

### 2.5 任务接口定义 (Task)

#### 2.5.1 设计目标
为 `getTaskByType` 多态分发提供统一的 kill 接口：

```typescript
export type Task = {
  name: string
  type: TaskType
  kill(taskId: string, setAppState: SetAppState): Promise<void>
}
```

**历史背景**: spawn/render 方法从未被多态调用，已在 #22546 中移除。

### 2.6 本地 Shell 生成输入 (LocalShellSpawnInput)

#### 2.6.1 用途
定义本地 shell 任务（bash、powershell）的创建参数：

```typescript
export type LocalShellSpawnInput = {
  command: string           // 要执行的命令
  description: string       // 任务描述
  timeout?: number          // 超时时间（毫秒）
  toolUseId?: string        // 关联的工具使用 ID
  agentId?: AgentId         // 关联的 Agent ID
  kind?: 'bash' | 'monitor' // UI 显示变体
}
```

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 任务句柄 (TaskHandle)
```typescript
export type TaskHandle = {
  taskId: string
  cleanup?: () => void  // 可选的清理函数
}
```

#### 3.1.2 任务上下文 (TaskContext)
```typescript
export type TaskContext = {
  abortController: AbortController
  getAppState: () => AppState
  setAppState: SetAppState
}
```

#### 3.1.3 SetAppState 类型
```typescript
export type SetAppState = (f: (prev: AppState) => AppState) => void
```

### 3.2 安全考虑

#### 3.2.1 符号链接攻击防护
- 任务输出文件使用 `O_NOFOLLOW` 标志打开
- 防止沙箱中的攻击者创建指向任意文件的符号链接
- 相关实现见 `src/utils/task/diskOutput.ts`

#### 3.2.2 ID 熵计算
- 字母表大小: 36（10 数字 + 26 小写字母）
- 随机字符数: 8
- 组合数: 36^8 ≈ 2.8 × 10^12
- 足够抵抗暴力破解和符号链接攻击

### 3.3 文件输出系统

任务输出通过 `src/utils/task/diskOutput.ts` 管理：

```typescript
// 默认最大读取字节数: 8MB
const DEFAULT_MAX_READ_BYTES = 8 * 1024 * 1024

// 磁盘上限: 5GB
export const MAX_TASK_OUTPUT_BYTES = 5 * 1024 * 1024 * 1024
```

**DiskTaskOutput 类特性**:
- 异步磁盘写入封装
- 使用扁平数组作为写入队列
- 单 drain 循环处理，避免内存泄漏
- 5GB 磁盘上限保护

---

## 4. 关键代码路径与文件引用

### 4.1 核心依赖

| 文件 | 用途 |
|------|------|
| `src/utils/task/diskOutput.ts` | 任务输出文件管理 |
| `src/state/AppState.ts` | AppState 类型定义 |
| `src/types/ids.ts` | AgentId 类型 |

### 4.2 引用本模块的文件

| 文件 | 引用内容 |
|------|----------|
| `src/tasks/*.ts` | 各种任务实现 |
| `src/tasks/types.ts` | 任务类型扩展 |
| `src/tools/BashTool/BashTool.tsx` | 本地 shell 任务创建 |
| `src/tools/TaskCreateTool/TaskCreateTool.ts` | 任务创建工具 |
| `src/tools/TaskStopTool/TaskStopTool.ts` | 任务停止工具 |
| `src/components/tasks/*.tsx` | 任务 UI 组件 |
| `src/cli/print.ts` | 打印模式任务处理 |

### 4.3 关键代码路径

#### 4.3.1 任务 ID 生成路径
```
generateTaskId(type)
  ├── getTaskIdPrefix(type) 获取前缀
  ├── randomBytes(8) 生成随机字节
  └── 模运算映射到字母表
```

#### 4.3.2 任务状态创建路径
```
createTaskStateBase(id, type, description, toolUseId)
  ├── getTaskOutputPath(id) 获取输出路径
  └── 组装 TaskStateBase 对象
```

#### 4.3.3 任务终止路径
```
Task.kill(taskId, setAppState)
  └── 各任务类型实现具体的终止逻辑
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖模块

```typescript
import { randomBytes } from 'crypto'
import type { AppState } from './state/AppState.js'
import type { AgentId } from './types/ids.js'
import { getTaskOutputPath } from './utils/task/diskOutput.js'
```

### 5.2 外部服务交互

本模块为纯类型定义和工具函数模块，不直接与外部服务交互。

### 5.3 平台兼容性

- **O_NOFOLLOW**: Unix 系统支持，Windows 回退到 0
- **文件路径**: 使用 Node.js `path` 模块处理跨平台路径

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 ID 冲突风险
- **问题**: 虽然概率极低（1/2.8万亿），但理论上可能存在 ID 冲突
- **缓解**: 当前实现未检测冲突，依赖熵的充足性
- **建议**: 在关键路径中添加冲突检测

#### 6.1.2 任务输出文件累积
- **问题**: 任务输出文件可能无限累积，占用磁盘空间
- **缓解**: 5GB 上限和会话清理机制
- **建议**: 定期清理已完成任务的输出文件

### 6.2 边界情况

#### 6.2.1 未知任务类型
```typescript
function getTaskIdPrefix(type: TaskType): string {
  return TASK_ID_PREFIXES[type] ?? 'x'  // 回退到 'x'
}
```

#### 6.2.2 任务状态转换
- 从非终止状态到终止状态是单向的
- `isTerminalTaskStatus` 不验证状态转换的合法性

### 6.3 改进建议

#### 6.3.1 类型安全增强
1. ** branded types**: 使用 branded types 区分不同类型的 ID
   ```typescript
   type TaskId = string & { __brand: 'TaskId' }
   ```

2. **状态机类型**: 使用更严格的状态机类型限制状态转换

#### 6.3.2 功能增强
1. **任务优先级**: 添加优先级字段支持任务调度
2. **任务依赖**: 支持任务间的依赖关系
3. **任务进度**: 标准化的进度报告机制

#### 6.3.3 性能优化
1. **ID 生成缓存**: 批量生成 ID 减少随机数调用
2. **输出文件内存映射**: 大输出文件的内存映射访问

### 6.4 技术债务

1. **注释中的 PR 引用**: `#22546` 等引用可能难以追踪
2. **类型定义分散**: TaskState 完整定义在 `src/tasks/types.ts`
3. **AppState 依赖**: 循环依赖风险（Task -> AppState -> Task）

---

## 7. 附录

### 7.1 文件统计
- **总行数**: 125 行
- **代码风格**: TypeScript，纯类型定义和工具函数
- **模块系统**: ES Modules

### 7.2 相关文件
- `src/tasks/types.ts`: 任务状态完整定义
- `src/tasks/LocalShellTask/LocalShellTask.tsx`: 本地 shell 任务实现
- `src/tasks/LocalAgentTask/LocalAgentTask.tsx`: 本地 agent 任务实现
- `src/tasks/InProcessTeammateTask/InProcessTeammateTask.tsx`: 进程内队友任务实现

### 7.3 任务类型实现分布

| 任务类型 | 实现文件 |
|----------|----------|
| local_bash | `src/tasks/LocalShellTask/LocalShellTask.tsx` |
| local_agent | `src/tasks/LocalAgentTask/LocalAgentTask.tsx` |
| remote_agent | `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx` |
| in_process_teammate | `src/tasks/InProcessTeammateTask/InProcessTeammateTask.tsx` |
| local_workflow | （待确认） |
| monitor_mcp | （待确认） |
| dream | `src/tasks/DreamTask/DreamTask.ts` |
