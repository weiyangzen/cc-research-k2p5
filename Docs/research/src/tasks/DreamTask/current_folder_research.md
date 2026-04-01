# DreamTask 深度研究文档

> 研究范围：`src/tasks/DreamTask/` 及其上下文依赖  
> 研究对象：自动内存整合（Auto-Dream）任务系统  
> 执行器：kimi | 模型：k2p5

---

## 1. 场景与职责

### 1.1 功能定位

DreamTask 是 **自动内存整合（Memory Consolidation）** 的 UI 可视化层。它将原本在后台静默运行的 forked agent（auto-dream）暴露到用户界面中，使用户能够：

1. **感知**：在底部状态栏看到正在进行的内存整合任务
2. **监控**：通过 Shift+Down 打开后台任务对话框查看详细进度
3. **控制**：随时终止正在运行的内存整合任务

### 1.2 业务场景

```
┌─────────────────────────────────────────────────────────────────┐
│  场景：用户长时间使用 Claude Code 后，系统自动触发内存整理        │
├─────────────────────────────────────────────────────────────────┤
│  触发条件：                                                      │
│    • 距离上次整合 >= 24小时（可配置）                            │
│    • 新增会话数 >= 5个（可配置）                                 │
│    • 非 KAIROS 模式、非远程模式、已启用 auto-memory              │
├─────────────────────────────────────────────────────────────────┤
│  DreamTask 职责：                                                │
│    1. 注册任务到全局任务注册表                                    │
│    2. 实时捕获 forked agent 的输出（文本 + 工具调用）            │
│    3. 追踪被修改的文件路径                                        │
│    4. 提供任务终止能力（含锁回滚）                                │
│    5. 完成后在对话中显示总结                                      │
└─────────────────────────────────────────────────────────────────┘
```

### 1.3 架构位置

```
┌─────────────────────────────────────────────────────────────────┐
│                         用户界面层                               │
│  ┌──────────────┐  ┌─────────────────┐  ┌──────────────────┐   │
│  │ Footer Pill  │  │ Shift+Down Dialog│  │ DreamDetailDialog│   │
│  └──────────────┘  └─────────────────┘  └──────────────────┘   │
├─────────────────────────────────────────────────────────────────┤
│                         任务管理层                               │
│                    ┌─────────────────┐                          │
│                    │   DreamTask     │  ← 本研究对象            │
│                    │  (Task 接口实现) │                          │
│                    └─────────────────┘                          │
├─────────────────────────────────────────────────────────────────┤
│                         业务逻辑层                               │
│              ┌─────────────────────────────────┐                │
│              │      autoDream.ts               │                │
│              │  (触发条件判断 / forked agent)   │                │
│              └─────────────────────────────────┘                │
├─────────────────────────────────────────────────────────────────┤
│                         基础设施层                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │consolidation │  │consolidation │  │    forkedAgent.ts    │  │
│  │   Lock.ts    │  │  Prompt.ts   │  │   (子代理运行框架)    │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 核心功能点清单

| 功能点 | 目的 | 用户价值 |
|--------|------|----------|
| **任务注册** | 将 forked agent 包装为标准化任务 | 统一的后台任务管理体验 |
| **进度捕获** | 实时捕获 agent 输出和文件修改 | 透明化黑盒操作 |
| **阶段追踪** | 区分 "starting" 和 "updating" 阶段 | 感知任务活跃程度 |
| **任务终止** | 支持用户主动 kill 任务 | 控制权交还用户 |
| **锁回滚** | 终止后恢复时间锁状态 | 允许下次触发重试 |
| **完成通知** | 在主对话中显示整合结果 | 闭环反馈 |

### 2.2 状态流转

```
┌─────────┐    registerDreamTask     ┌──────────┐
│  Idle   │ ───────────────────────→ │ starting │
└─────────┘                          └────┬─────┘
                                          │
                    首次 Edit/Write 工具调用 │
                                          ▼
                                    ┌──────────┐
         ┌─────────────────────────│ updating │
         │                         └────┬─────┘
         │                            │
   completeDreamTask                   │ failDreamTask
         │                            │
         ▼                            ▼
    ┌─────────┐                  ┌─────────┐
    │completed│                  │ failed  │
    └─────────┘                  └─────────┘
         ▲                            ▲
         │         DreamTask.kill     │
         └────────────────────────────┘
                   (用户触发)
```

### 2.3 数据保留策略

```typescript
// 仅保留最近 30 轮对话（内存优化）
const MAX_TURNS = 30

// 轮次数据结构
type DreamTurn = {
  text: string           // 助手的文本输出（不含 prompt）
  toolUseCount: number   // 工具调用次数（折叠显示）
}
```

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 DreamTaskState（任务状态）

```typescript
// src/tasks/DreamTask/DreamTask.ts
export type DreamTaskState = TaskStateBase & {
  type: 'dream'
  phase: DreamPhase                    // 'starting' | 'updating'
  sessionsReviewing: number            // 正在审查的会话数
  filesTouched: string[]               // 被修改的文件路径（不完整）
  turns: DreamTurn[]                   // 助手输出轮次
  abortController?: AbortController    // 用于终止任务
  priorMtime: number                   // 锁回滚用的时间戳
}
```

#### 3.1.2 类型守卫

```typescript
export function isDreamTask(task: unknown): task is DreamTaskState {
  return (
    typeof task === 'object' &&
    task !== null &&
    'type' in task &&
    task.type === 'dream'
  )
}
```

### 3.2 关键流程

#### 3.2.1 任务注册流程

```typescript
// src/tasks/DreamTask/DreamTask.ts:L52-74
export function registerDreamTask(
  setAppState: SetAppState,
  opts: {
    sessionsReviewing: number
    priorMtime: number
    abortController: AbortController
  },
): string {
  const id = generateTaskId('dream')  // 生成 'd' 前缀 ID
  const task: DreamTaskState = {
    ...createTaskStateBase(id, 'dream', 'dreaming'),
    type: 'dream',
    status: 'running',
    phase: 'starting',
    sessionsReviewing: opts.sessionsReviewing,
    filesTouched: [],
    turns: [],
    abortController: opts.abortController,
    priorMtime: opts.priorMtime,
  }
  registerTask(task, setAppState)  // 注册到全局任务表
  return id
}
```

#### 3.2.2 进度捕获流程

```typescript
// src/services/autoDream/autoDream.ts:L281-312
function makeDreamProgressWatcher(
  taskId: string,
  setAppState: SetAppState,
): (msg: Message) => void {
  return msg => {
    if (msg.type !== 'assistant') return
    let text = ''
    let toolUseCount = 0
    const touchedPaths: string[] = []
    
    for (const block of msg.message.content) {
      if (block.type === 'text') {
        text += block.text
      } else if (block.type === 'tool_use') {
        toolUseCount++
        // 仅捕获 Edit/Write 工具的文件路径
        if (block.name === FILE_EDIT_TOOL_NAME || 
            block.name === FILE_WRITE_TOOL_NAME) {
          const input = block.input as { file_path?: unknown }
          if (typeof input.file_path === 'string') {
            touchedPaths.push(input.file_path)
          }
        }
      }
    }
    addDreamTurn(taskId, { text: text.trim(), toolUseCount }, 
                 touchedPaths, setAppState)
  }
}
```

#### 3.2.3 轮次添加与阶段切换

```typescript
// src/tasks/DreamTask/DreamTask.ts:L76-104
export function addDreamTurn(
  taskId: string,
  turn: DreamTurn,
  touchedPaths: string[],
  setAppState: SetAppState,
): void {
  updateTaskState<DreamTaskState>(taskId, setAppState, task => {
    const seen = new Set(task.filesTouched)
    const newTouched = touchedPaths.filter(p => !seen.has(p) && seen.add(p))
    
    // 空轮次优化：无文本、无工具、无新文件时跳过更新
    if (turn.text === '' && turn.toolUseCount === 0 && newTouched.length === 0) {
      return task
    }
    
    return {
      ...task,
      // 有新文件被修改时切换到 'updating' 阶段
      phase: newTouched.length > 0 ? 'updating' : task.phase,
      filesTouched: newTouched.length > 0 
        ? [...task.filesTouched, ...newTouched] 
        : task.filesTouched,
      turns: task.turns.slice(-(MAX_TURNS - 1)).concat(turn),  // 保留最近30轮
    }
  })
}
```

#### 3.2.4 任务终止与锁回滚

```typescript
// src/tasks/DreamTask/DreamTask.ts:L132-157
export const DreamTask: Task = {
  name: 'DreamTask',
  type: 'dream',

  async kill(taskId, setAppState) {
    let priorMtime: number | undefined
    updateTaskState<DreamTaskState>(taskId, setAppState, task => {
      if (task.status !== 'running') return task
      task.abortController?.abort()  // 触发 forked agent 终止
      priorMtime = task.priorMtime
      return {
        ...task,
        status: 'killed',
        endTime: Date.now(),
        notified: true,
        abortController: undefined,
      }
    })
    // 回滚锁时间戳，允许下次触发
    if (priorMtime !== undefined) {
      await rollbackConsolidationLock(priorMtime)
    }
  },
}
```

### 3.3 协议与接口

#### 3.3.1 Task 接口实现

DreamTask 实现了统一的 Task 接口：

```typescript
// src/Task.ts:L72-76
export type Task = {
  name: string
  type: TaskType
  kill(taskId: string, setAppState: SetAppState): Promise<void>
}
```

#### 3.3.2 任务注册表集成

```typescript
// src/tasks.ts:L22-32
export function getAllTasks(): Task[] {
  const tasks: Task[] = [
    LocalShellTask,
    LocalAgentTask,
    RemoteAgentTask,
    DreamTask,  // ← 注册到全局任务列表
  ]
  // ...
  return tasks
}
```

#### 3.3.3 后台任务类型联合

```typescript
// src/tasks/types.ts:L12-30
export type TaskState =
  | LocalShellTaskState
  | LocalAgentTaskState
  | RemoteAgentTaskState
  | InProcessTeammateTaskState
  | LocalWorkflowTaskState
  | MonitorMcpTaskState
  | DreamTaskState  // ← 加入联合类型

export type BackgroundTaskState =
  | LocalShellTaskState
  | LocalAgentTaskState
  | RemoteAgentTaskState
  | InProcessTeammateTaskState
  | LocalWorkflowTaskState
  | MonitorMcpTaskState
  | DreamTaskState  // ← 可作为后台任务显示
```

### 3.4 触发机制

#### 3.4.1 触发条件（Gate Order）

```typescript
// src/services/autoDream/autoDream.ts:L95-100
function isGateOpen(): boolean {
  if (getKairosActive()) return false      // KAIROS 模式使用磁盘技能 dream
  if (getIsRemoteMode()) return false       // 远程模式禁用
  if (!isAutoMemoryEnabled()) return false  // auto-memory 未启用
  return isAutoDreamEnabled()               // 用户设置/功能开关
}
```

#### 3.4.2 完整触发链

```
1. Time Gate:  (Date.now() - lastConsolidatedAt) / 3_600_000 >= minHours (默认24)
2. Scan Throttle: 距离上次扫描 >= 10分钟（防止频繁扫描）
3. Session Gate: 新增会话数 >= minSessions (默认5)
4. Lock Gate: 获取 consolidation lock 成功（防止并发）
```

#### 3.4.3 触发入口

```typescript
// src/query/stopHooks.ts:L154-156
if (!toolUseContext.agentId) {
  void executeAutoDream(stopHookContext, toolUseContext.appendSystemMessage)
}
```

AutoDream 在每个主循环回合结束时（stop hooks 阶段）检查触发条件。

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件路径 | 职责 | 关键导出 |
|----------|------|----------|
| `src/tasks/DreamTask/DreamTask.ts` | DreamTask 主体实现 | `DreamTaskState`, `DreamTask`, `registerDreamTask`, `addDreamTurn`, `completeDreamTask`, `failDreamTask` |
| `src/tasks/types.ts` | 任务类型联合定义 | `TaskState`, `BackgroundTaskState`, `isBackgroundTask` |
| `src/tasks.ts` | 全局任务注册表 | `getAllTasks()`, `getTaskByType()` |
| `src/Task.ts` | Task 接口定义 | `Task`, `TaskStateBase`, `generateTaskId()`, `createTaskStateBase()` |

### 4.2 业务逻辑文件

| 文件路径 | 职责 | 关键导出 |
|----------|------|----------|
| `src/services/autoDream/autoDream.ts` | 触发判断与 forked agent 执行 | `initAutoDream()`, `executeAutoDream()` |
| `src/services/autoDream/config.ts` | 功能开关配置 | `isAutoDreamEnabled()` |
| `src/services/autoDream/consolidationLock.ts` | 分布式锁实现 | `tryAcquireConsolidationLock()`, `rollbackConsolidationLock()`, `readLastConsolidatedAt()` |
| `src/services/autoDream/consolidationPrompt.ts` | Prompt 构建 | `buildConsolidationPrompt()` |

### 4.3 UI 组件文件

| 文件路径 | 职责 | 关键导出 |
|----------|------|----------|
| `src/components/tasks/DreamDetailDialog.tsx` | Dream 任务详情弹窗 | `DreamDetailDialog` |
| `src/components/tasks/BackgroundTasksDialog.tsx` | 后台任务列表弹窗 | `BackgroundTasksDialog`, `toListItem()` |

### 4.4 基础设施文件

| 文件路径 | 职责 | 关键导出 |
|----------|------|----------|
| `src/utils/task/framework.ts` | 任务框架通用函数 | `registerTask()`, `updateTaskState()` |
| `src/utils/forkedAgent.ts` | Forked Agent 运行框架 | `runForkedAgent()`, `createCacheSafeParams()` |
| `src/utils/hooks/postSamplingHooks.ts` | Hook 上下文类型 | `REPLHookContext` |
| `src/query/stopHooks.ts` | Stop hooks 执行 | `handleStopHooks()` |

### 4.5 代码调用链

```
【触发阶段】
query.ts → handleStopHooks() in query/stopHooks.ts
    → executeAutoDream() in services/autoDream/autoDream.ts
        → isGateOpen() → getConfig() → tryAcquireConsolidationLock()
        → registerDreamTask() in tasks/DreamTask/DreamTask.ts
        → runForkedAgent() in utils/forkedAgent.ts

【运行阶段】
runForkedAgent() → query() loop
    → onMessage callback → makeDreamProgressWatcher()
        → addDreamTurn() in tasks/DreamTask/DreamTask.ts
            → updateTaskState() in utils/task/framework.ts

【终止阶段】
用户按 'x' → BackgroundTasksDialog.tsx
    → killDreamTask() → DreamTask.kill()
        → abortController.abort()
        → rollbackConsolidationLock() in services/autoDream/consolidationLock.ts

【完成阶段】
runForkedAgent() 完成 → completeDreamTask()
    → updateTaskState() → 内联完成消息
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

#### 5.1.1 上游依赖（调用 DreamTask）

```
services/autoDream/autoDream.ts
  ├── registerDreamTask()     # 任务注册
  ├── addDreamTurn()          # 进度更新
  ├── completeDreamTask()     # 完成标记
  └── failDreamTask()         # 失败标记

components/tasks/BackgroundTasksDialog.tsx
  └── DreamTask.kill()        # 用户终止
```

#### 5.1.2 下游依赖（DreamTask 调用）

```
DreamTask.ts
  ├── utils/task/framework.ts
  │   ├── registerTask()
  │   └── updateTaskState()
  ├── Task.ts
  │   ├── generateTaskId()
  │   └── createTaskStateBase()
  └── services/autoDream/consolidationLock.ts
      └── rollbackConsolidationLock()
```

### 5.2 配置依赖

```typescript
// GrowthBook 功能开关：tengu_onyx_plover
{
  enabled?: boolean
  minHours?: number      // 默认 24
  minSessions?: number   // 默认 5
}

// 用户设置：settings.json
{
  autoDreamEnabled?: boolean  // 覆盖 GrowthBook 默认值
}
```

### 5.3 文件系统交互

```
~/.claude/memory/
└── .consolidate-lock      # 锁文件（mtime = lastConsolidatedAt）
    ├── 内容：持有者 PID
    └── 作用：防止并发执行、记录上次整合时间
```

### 5.4 与 forkedAgent 的交互

```typescript
// runForkedAgent 参数配置
{
  promptMessages: [createUserMessage({ content: prompt })],
  cacheSafeParams: createCacheSafeParams(context),
  canUseTool: createAutoMemCanUseTool(memoryRoot),  // 限制工具权限
  querySource: 'auto_dream',
  forkLabel: 'auto_dream',
  skipTranscript: true,  // 不记录到主会话
  overrides: { abortController },
  onMessage: makeDreamProgressWatcher(taskId, setAppState),  // 进度回调
}
```

### 5.5 工具权限限制

```typescript
// createAutoMemCanUseTool 限制为只读工具
const ALLOWED_TOOLS = [
  'Bash', 'Read', 'Glob', 'Grep',    // 基础文件操作
  'LSTool', 'SourceMapTool',         // 代码分析
  // 显式排除：FileWriteTool, FileEditTool 等写入工具
]
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 文件追踪不完整（代码注释明确说明）

```typescript
/**
 * Paths observed in Edit/Write tool_use blocks via onMessage. This is an
 * INCOMPLETE reflection of what the dream agent actually changed — it misses
 * any bash-mediated writes and only captures the tool calls we pattern-match.
 * Treat as "at least these were touched", not "only these were touched".
 */
filesTouched: string[]
```

**影响**：用户看到的 "files touched" 可能低估实际修改范围。  
**缓解**：注释明确告知用户这是不完整列表。

#### 6.1.2 锁竞争与死锁

```typescript
// 锁过期时间：60分钟
const HOLDER_STALE_MS = 60 * 60 * 1000

// 潜在问题：
// 1. 进程崩溃后锁残留 → 60分钟后自动回收
// 2. PID 复用误判 → 通过 mtime 新鲜度检查缓解
// 3. 时钟回拨 → mtime 可能大于当前时间
```

#### 6.1.3 扫描性能问题

```typescript
// 每次触发时扫描整个会话目录
const sessionIds = await listSessionsTouchedSince(lastAt)

// 缓解措施：10分钟扫描节流
const SESSION_SCAN_INTERVAL_MS = 10 * 60 * 1000
```

### 6.2 边界情况

| 场景 | 行为 | 代码位置 |
|------|------|----------|
| 用户快速连续触发 | 锁阻止并发，返回 null | consolidationLock.ts:L60-66 |
| 终止后重新触发 | 回滚 mtime，下次时间门通过 | DreamTask.ts:L150-154 |
| 空轮次 | 跳过更新，避免无效重渲染 | DreamTask.ts:L87-93 |
| 超过30轮 | 旧轮次被丢弃 | DreamTask.ts:L101 |
| 无文件修改 | 保持 'starting' 阶段 | DreamTask.ts:L96 |
| 进程崩溃 | 锁残留，60分钟后可回收 | consolidationLock.ts:L19 |

### 6.3 改进建议

#### 6.3.1 文件追踪完整性

```typescript
// 建议：通过文件系统监控或事后扫描补充
// 方案 A：在 agent 完成后扫描 memory 目录 mtime
// 方案 B：使用 fs.watch 监控（跨平台复杂）
// 方案 C：接受现状，UI 增加 "at least" 提示
```

#### 6.3.2 可观测性增强

```typescript
// 当前：仅记录 debug 日志和 analytics 事件
// 建议：
// 1. 在 DreamDetailDialog 显示 token 使用量
// 2. 显示缓存命中率
// 3. 显示各阶段耗时（Orient/Gather/Consolidate/Prune）
```

#### 6.3.3 配置灵活性

```typescript
// 当前：minHours/minSessions 仅通过 GrowthBook 配置
// 建议：
// 1. 支持用户本地 settings.json 覆盖
// 2. 支持命令行临时覆盖（如 /dream --force）
```

#### 6.3.4 测试覆盖

```typescript
// 当前测试缺口：
// 1. DreamTask.kill() 的锁回滚逻辑
// 2. addDreamTurn 的空轮次优化
// 3. 阶段切换（starting → updating）
// 4. MAX_TURNS 截断逻辑
```

#### 6.3.5 代码组织

```typescript
// 当前：autoDream.ts 同时负责触发判断、fork 执行、进度捕获
// 建议：
// 1. 将进度捕获逻辑抽取到独立模块
// 2. 将 prompt 构建与业务逻辑分离
// 3. 增加更清晰的错误分类（重试 vs 放弃）
```

### 6.4 技术债务标记

```typescript
// DreamTask.ts 中的已知债务：

// 1. 硬编码的 MAX_TURNS
const MAX_TURNS = 30  // 考虑改为配置项

// 2. 类型强制转换
const input = block.input as { file_path?: unknown }  // 缺乏运行时验证

// 3. 注释掉的 phase 检测
// No phase detection — the dream prompt has a 4-stage structure
// (orient/gather/consolidate/prune) but we don't parse it.
```

---

## 7. 附录

### 7.1 相关文档索引

- 任务框架文档：`src/utils/task/framework.ts`  
- Forked Agent 文档：`src/utils/forkedAgent.ts`  
- 内存目录结构：`src/memdir/memdir.ts`  
- 功能开关系统：`src/services/analytics/growthbook.ts`

### 7.2 测试相关

```bash
# 相关测试文件（推测）
src/services/autoDream/__tests__/autoDream.test.ts
src/tasks/DreamTask/__tests__/DreamTask.test.ts
```

### 7.3 变更历史

| 日期 | 变更 | 作者 |
|------|------|------|
| 2024 | 初始实现 | - |
| - | 添加锁回滚机制 | - |
| - | 添加扫描节流 | - |
| - | 添加空轮次优化 | - |

---

*文档生成时间：2026-04-01*  
*基于代码版本：HEAD*
