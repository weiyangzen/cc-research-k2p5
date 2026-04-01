# 研究文档：src/utils/messageQueueManager.ts

> 研究执行器：kimi (k2p5)  
> 研究范围：代码、脚本、配置、测试及必要实现上下文（不含 README/docs/Docs 等文档目录作为研究目标）  
> 日期：2026-04-01

---

## 一、场景与职责

`src/utils/messageQueueManager.ts` 是 Claude Code 中**统一的命令队列（Command Queue）管理器**。它维护一个模块级（module-level）的可变数组 `commandQueue`，作为所有“待处理用户输入与系统通知”的单一汇聚点。无论是键盘输入、后台任务通知、MCP 频道消息、bridge 远程消息，还是孤儿权限（orphaned permission），最终都会以 `QueuedCommand` 的形式进入该队列，再由不同的消费者按优先级和场景 drain（出队）并执行。

核心场景包括：

1. **REPL/TUI 模式**：React 组件通过 `useSyncExternalStore` 订阅队列变化，`useQueueProcessor` 在空闲时触发 `processQueueIfReady`，将命令批量或单独交给 `handlePromptSubmit` → `executeUserInput` 执行。
2. **SDK/Headless 模式（`src/cli/print.ts`）**：非 React 的 streaming 主循环直接调用 `dequeue()` / `peek()` / `hasCommandsInQueue()`，在 turn 之间 drain 队列，支持 `now` 优先级中断当前操作。
3. **后台任务通知**：`LocalMainSessionTask`、`LocalAgentTask`、`LocalShellTask`、`RemoteAgentTask` 等任务完成后，将结果以 XML 格式包装为 `task-notification` 模式，通过 `enqueuePendingNotification` 入队，供模型在下一回合读取。
4. **定时任务（Cron）**：`useScheduledTasks` 在触发时将提示文本以 `later` 优先级入队，避免阻塞用户输入。
5. **输入编辑与恢复**：用户在 PromptInput 中按 UP 键或 ESC 取消时，可调用 `popAllEditable` 将队列中的可编辑命令合并到当前输入缓冲区，支持图片（`PastedContent`）的恢复。

---

## 二、功能点目的

| 功能点 | 目的 |
|--------|------|
| **统一队列 (`commandQueue`)** | 替代早期分散的 pending-notifications 与 input-queue 双轨制，消除子代理通知泄漏到主线程等 bug（PR #18453）。 |
| **优先级调度 (`now`/`next`/`later`)** | `now` 立即中断当前 turn（如用户强制发送）；`next` 在当前 tool 结束后插入（用户输入、频道消息）；`later` 等当前 turn 完全结束后再处理（任务通知）。 |
| **React 外订阅 (`useSyncExternalStore`)** | 提供 `subscribeToCommandQueue` + `getCommandQueueSnapshot`，让 Ink/React 组件在队列变化时精准重渲染，同时避免 context 传播延迟导致通知丢失。 |
| **非 React 读接口 (`getCommandQueue` / `peek` / `dequeue`)** | 供 `print.ts` 的异步 streaming loop 直接读取，无需 React 生命周期。 |
| **Editable 弹出 (`popAllEditable`)** | 让用户能把已排队但未发送的 prompt/bash 命令重新拉回输入框编辑；系统生成的 `task-notification` 等不可编辑命令则留在队列中。 |
| **日志审计 (`recordQueueOperation`)** | 每次 enqueue/dequeue/remove/popAll 都写入 session JSONL（`queue-operation` entry），用于调试与行为分析。 |
| **子代理隔离 (`agentId` filter)** | `dequeue` / `peek` / `dequeueAllMatching` 支持可选 filter，使主线程 loop 只消费 `agentId === undefined` 的命令，防止子代理通知被错误消费。 |
| **向后兼容别名** | 保留 `subscribeToPendingNotifications`、`getPendingNotificationsSnapshot` 等旧名称，降低迁移成本。 |

---

## 三、具体技术实现

### 3.1 模块级状态与信号机制

文件顶部定义了三个模块级变量（第 53–56 行）：

```ts
const commandQueue: QueuedCommand[] = []
let snapshot: readonly QueuedCommand[] = Object.freeze([])
const queueChanged = createSignal()
```

- `commandQueue` 是**唯一真实数据源**（mutable）。
- `snapshot` 是每次 mutation 后重新冻结的数组副本，引用仅在 mutation 时改变，天然兼容 `useSyncExternalStore` 的“通过引用不等判断变化”语义。
- `queueChanged` 来自 `src/utils/signal.ts`，是一个极简的 listener-set 原语：`subscribe` 返回 unsubscribe；`emit` 遍历所有 listener。

任何写操作（enqueue / dequeue / remove / clear 等）都会调用 `notifySubscribers()`：

```ts
function notifySubscribers(): void {
  snapshot = Object.freeze([...commandQueue])
  queueChanged.emit()
}
```

### 3.2 优先级模型

```ts
const PRIORITY_ORDER: Record<QueuePriority, number> = {
  now: 0,
  next: 1,
  later: 2,
}
```

`dequeue` 和 `peek` 的实现采用**线性扫描**（O(n)）：遍历整个队列，在通过 `filter` 的命令中挑选 `PRIORITY_ORDER` 最小（即优先级最高）的第一个。同优先级保持 FIFO（因为扫描从左到右，遇到更小 priority 才更新 `bestIdx`）。

```ts
export function dequeue(filter?: (cmd: QueuedCommand) => boolean): QueuedCommand | undefined {
  // ...
  for (let i = 0; i < commandQueue.length; i++) {
    const cmd = commandQueue[i]!
    if (filter && !filter(cmd)) continue
    const priority = PRIORITY_ORDER[cmd.priority ?? 'next']
    if (priority < bestPriority) {
      bestIdx = i
      bestPriority = priority
    }
  }
  // splice(bestIdx, 1) 并 notifySubscribers
}
```

### 3.3 写操作族

| 函数 | 行为 | 默认优先级 | 日志 |
|------|------|------------|------|
| `enqueue(command)` | push + notify | `next` | `enqueue` |
| `enqueuePendingNotification(command)` | push + notify | `later` | `enqueue` |
| `dequeue(filter?)` | 移除最高优先级（满足 filter） | — | `dequeue` |
| `dequeueAll()` | 清空全部 | — | 每条一个 `dequeue` |
| `dequeueAllMatching(predicate)` | 保留未匹配项，返回匹配项 | — | 每条一个 `dequeue` |
| `remove(commandsToRemove)` | 按**引用相等** (`includes`) 移除 | — | 每条一个 `remove` |
| `removeByFilter(predicate)` | 按 predicate 移除 | — | 每条一个 `remove` |
| `clearCommandQueue()` | 清空 | — | 无 |
| `resetCommandQueue()` | 清空 + 重置 snapshot | — | 无（仅测试用） |

### 3.4 Editable 命令处理

`isPromptInputModeEditable` 定义了不可编辑模式集合：

```ts
const NON_EDITABLE_MODES = new Set<PromptInputMode>([
  'task-notification',
])
```

`isQueuedCommandEditable` 在此基础上增加 `!cmd.isMeta` 限制：系统生成的 meta 命令（如 proactive tick、teammate 消息）即使模式是 `prompt`，也不允许被拉回输入框。

`popAllEditable` 的工作流程（第 428–484 行）：

1. 用 `objectGroupBy` 将队列分成 `editable` 和 `nonEditable` 两组。
2. 对 `editable` 命令提取文本：`extractTextFromValue` 处理 `string | ContentBlockParam[]`。
3. 合并文本：`[...queuedTexts, currentInput].filter(Boolean).join('\n')`。
4. 计算光标偏移：`queuedTexts.join('\n').length + 1 + currentCursorOffset`。
5. 提取图片：
   - 如果命令带有 `pastedContents`（来自本地输入），直接保留原 `PastedContent` id。
   - 如果命令的 `value` 是 `ContentBlockParam[]` 且包含 image block（如 bridge/remote 消息），则转换为 `PastedContent`，id 以 `Date.now()` 为基准递增。
6. 将 `nonEditable` 写回 `commandQueue`，notifySubscribers，返回 `{ text, cursorOffset, images }`。

### 3.5 Slash 命令检测

```ts
export function isSlashCommand(cmd: QueuedCommand): boolean {
  return (
    typeof cmd.value === 'string' &&
    cmd.value.trim().startsWith('/') &&
    !cmd.skipSlashCommands
  )
}
```

`skipSlashCommands` 用于 bridge/CCR 等远程来源：这些消息以 `/` 开头但不应触发本地 slash command，而是作为纯文本发给模型。

### 3.6 日志记录

```ts
function logOperation(operation: QueueOperation, content?: string): void {
  const sessionId = getSessionId()
  const queueOp: QueueOperationMessage = {
    type: 'queue-operation',
    operation,
    timestamp: new Date().toISOString(),
    sessionId,
    ...(content !== undefined && { content }),
  }
  void recordQueueOperation(queueOp)
}
```

`recordQueueOperation` 来自 `src/utils/sessionStorage.ts`（第 1464–1466 行），最终调用 `Project.insertQueueOperation`，将 entry append 到当前 session 的 JSONL 文件。这些 entry 的类型字段为 `queue-operation`，在 `src/types/logs.ts` 的 `Entry` union 中有声明。

---

## 四、关键代码路径与文件引用

### 4.1 本文件内部结构

- **第 1–21 行**：导入（类型、工具函数、日志）。
- **第 27–38 行**：`logOperation` 私有辅助。
- **第 53–61 行**：模块级队列状态 + `notifySubscribers`。
- **第 67–99 行**：`useSyncExternalStore` 接口与非 React 读接口。
- **第 119–337 行**：写操作族（enqueue / dequeue / peek / remove / clear / reset）。
- **第 343–484 行**：Editable 模式辅助函数与 `popAllEditable`。
- **第 490–516 行**：向后兼容别名。
- **第 525–546 行**：`getCommandsByMaxPriority` 与 `isSlashCommand`。

### 4.2 上游调用方（Enqueue 侧）

| 文件 | 调用函数 | 场景说明 |
|------|----------|----------|
| `src/utils/handlePromptSubmit.ts` (第 336 行) | `enqueue()` | 用户输入在 query active 时入队。 |
| `src/utils/processUserInput/processSlashCommand.tsx` (第 126 行) | `enqueuePendingNotification()` | forked slash command 后台子代理完成后，将结果以 notification 形式重新入队。 |
| `src/tasks/LocalMainSessionTask.ts` (第 262 行) | `enqueuePendingNotification()` | 主 session 后台任务完成后发送 `task-notification`。 |
| `src/tasks/LocalShellTask/LocalShellTask.tsx` (第 89, 166, 360, 470 行) | `enqueuePendingNotification()` | Bash/Shell 任务完成或 stall 时发送通知。 |
| `src/tasks/LocalAgentTask/LocalAgentTask.tsx` (第 258 行) | `enqueuePendingNotification()` | 本地 Agent 任务完成后发送通知。 |
| `src/tasks/RemoteAgentTask/RemoteAgentTask.tsx` (第 179, 235, 338, 356 行) | `enqueuePendingNotification()` | 远程 Agent 任务完成后发送通知。 |
| `src/hooks/useScheduledTasks.ts` (第 72 行) | `enqueuePendingNotification()` | Cron 定时任务触发时入队，`workload: WORKLOAD_CRON`。 |
| `src/hooks/useCancelRequest.ts` (第 192, 249 行) | `enqueuePendingNotification()` / `clearCommandQueue()` | Kill agents 后发送聚合通知；或清空队列。 |
| `src/cli/print.ts` (多处) | `enqueue()` | SDK 模式下的自动恢复中断消息、proactive tick、cron 触发、bridge 消息、MCP 频道消息等。 |
| `src/screens/REPL.tsx` (第 2877, 4090 行) | `enqueue()` | TUI 模式下并发 query 检测后的消息重入队；proactive tick 入队。 |
| `src/services/mcp/channelNotification.ts` (注释引用) | `enqueue()` | MCP 频道消息以 `priority: 'next'` 入队。 |

### 4.3 下游消费方（Dequeue / 订阅侧）

| 文件 | 使用方式 | 说明 |
|------|----------|------|
| `src/hooks/useCommandQueue.ts` | `useSyncExternalStore(subscribeToCommandQueue, getCommandQueueSnapshot)` | React hook，供组件订阅队列长度/内容。 |
| `src/hooks/useQueueProcessor.ts` | 同上 + `processQueueIfReady` | 在 `isQueryActive === false` 且队列非空时触发消费。 |
| `src/utils/queueProcessor.ts` | `peek`, `dequeue`, `dequeueAllMatching`, `hasCommandsInQueue` | 决定单条处理（slash/bash）还是批量处理（同 mode 非 slash）。 |
| `src/cli/print.ts` | `dequeue`, `peek`, `hasCommandsInQueue`, `getCommandsByMaxPriority`, `subscribeToCommandQueue` | SDK 主循环 drain；`now` 优先级触发 `abortController.abort('interrupt')`。 |
| `src/screens/REPL.tsx` | `getCommandQueueLength`, `getCommandQueue`, `popAllEditable`, `removeByFilter` | TUI 中判断 spinner 显示、ESC 取消时弹出 editable 命令、并发检测时检查队列。 |
| `src/components/PromptInput/PromptInput.tsx` | `popAllEditable`, `isQueuedCommandEditable` | UP 键/ESC 时将 queued 命令拉回输入框。 |
| `src/tasks/LocalShellTask/killShellTasks.ts` | `dequeueAllMatching(cmd => cmd.agentId === agentId)` | Agent 退出时清理属于该 agent 的未消费通知，防止泄漏。 |

### 4.4 依赖文件详情

| 文件 | 提供内容 | 与本文件关系 |
|------|----------|--------------|
| `src/types/textInputTypes.ts` | `QueuedCommand`, `PromptInputMode`, `EditablePromptInputMode`, `QueuePriority`, `OrphanedPermission`, `isValidImagePaste`, `getImagePasteIds` | 核心数据模型。 |
| `src/utils/signal.ts` | `createSignal` | 极简事件订阅原语，驱动 `notifySubscribers`。 |
| `src/utils/sessionStorage.ts` | `recordQueueOperation` | 将队列操作持久化到 session JSONL。 |
| `src/utils/objectGroupBy.ts` | `objectGroupBy` | `popAllEditable` 内部分组 editable/nonEditable。 |
| `src/utils/messages.ts` | `extractTextContent` | 从 `ContentBlockParam[]` 中提取文本。 |
| `src/utils/config.ts` | `PastedContent` (type) | 图片粘贴的数据结构。 |
| `src/bootstrap/state.ts` | `getSessionId` | 日志记录时获取当前 session ID。 |
| `bun:bundle` | `feature` | 特性开关（`KAIROS`, `KAIROS_CHANNELS`）用于 `isQueuedCommandVisible`。 |

---

## 五、依赖与外部交互

### 5.1 与 React / Ink 的交互

`messageQueueManager.ts` **本身不依赖 React**。它通过 `createSignal` 提供一个与 `useSyncExternalStore` 签名兼容的接口：

```ts
export const subscribeToCommandQueue = queueChanged.subscribe
export function getCommandQueueSnapshot(): readonly QueuedCommand[] { return snapshot }
```

这允许 `src/hooks/useCommandQueue.ts` 一行代码完成订阅：

```ts
export function useCommandQueue(): readonly QueuedCommand[] {
  return useSyncExternalStore(subscribeToCommandQueue, getCommandQueueSnapshot)
}
```

### 5.2 与 QueryGuard 的交互

`useQueueProcessor.ts` 同时订阅 `queryGuard` 和 `commandQueue`。只有当 `queryGuard` 处于非活跃状态（无查询在执行）且队列非空时，才会调用 `processQueueIfReady`。`handlePromptSubmit` 内部会在 `executeUserInput` 开始时调用 `queryGuard.reserve()`，从而阻塞后续队列处理，直到当前 turn 结束。

### 5.3 与 Session Persistence 的交互

每次队列变更都会通过 `logOperation` 写入磁盘（JSONL append）。这是一个**异步 fire-and-forget** 操作（`void recordQueueOperation(...)`），不阻塞 enqueue/dequeue 的同步路径，因此不会影响 UI 响应或队列吞吐。

### 5.4 与 AgentId / 子代理的交互

`QueuedCommand` 带有可选的 `agentId?: AgentId` 字段。主线程的 drain loop（`print.ts` 和 `queueProcessor.ts`）都会使用 `isMainThread = (cmd) => cmd.agentId === undefined` 的 filter：

```ts
// src/utils/queueProcessor.ts 第 61 行
const isMainThread = (cmd: QueuedCommand) => cmd.agentId === undefined
const next = peek(isMainThread)
```

这确保了子代理（in-process teammate、background agent）的通知不会错误地进入主线程的查询上下文。

---

## 六、风险、边界与改进建议

### 6.1 已识别的风险与边界

#### 6.1.1 缺失的类型定义文件

**问题**：`src/types/messageQueueTypes.ts` 被 `messageQueueManager.ts`、`sessionStorage.ts`、`types/logs.ts` 多处引用，但**该文件在仓库中不存在**。这会导致 TypeScript 编译失败（除非构建系统通过某种方式生成或映射了该文件）。

**推断的缺失类型**（从使用处反推）：

```ts
// 推断内容，非仓库现有代码
export type QueueOperation = 'enqueue' | 'dequeue' | 'popAll' | 'remove'

export type QueueOperationMessage = {
  type: 'queue-operation'
  operation: QueueOperation
  timestamp: string
  sessionId: string
  content?: string
}
```

#### 6.1.2 模块级全局状态

`commandQueue` 是模块级单例，所有子代理与主线程共享同一实例。虽然 `agentId` filter 提供了隔离，但：
- 测试必须在 teardown 时调用 `resetCommandQueue()` 或 `resetPendingNotifications()`，否则状态泄漏。
- 任何直接修改 `commandQueue` 的代码（目前只有本文件内部）都必须小心维护 `snapshot` 一致性。

#### 6.1.3 `popAllEditable` 的图片 ID 生成策略

```ts
let nextImageId = Date.now()
```

虽然冲突概率极低，但如果用户在极短时间内多次调用 `popAllEditable`，或系统时间回调，可能出现 ID 碰撞，导致 `imageStore` 查找异常。

#### 6.1.4 `remove` 的引用相等语义

```ts
export function remove(commandsToRemove: QueuedCommand[]): void {
  // ...
  if (commandsToRemove.includes(commandQueue[i]!)) {
    commandQueue.splice(i, 1)
  }
}
```

调用方必须传入**与队列中对象完全相同的引用**。如果调用方基于快照重新构造对象数组，将无法正确移除。目前唯一调用方是 `getCommandsByMaxPriority` 的返回结果（同一引用），风险可控，但接口本身具有陷阱性。

#### 6.1.5 `isSlashCommand` 的重复实现

`src/utils/queueProcessor.ts` 第 20–31 行也实现了一个本地版的 `isSlashCommand`，支持 `ContentBlockParam[]` 的检测；而 `messageQueueManager.ts` 导出的 `isSlashCommand` 仅处理 `string` 类型。`queueProcessor.ts` 没有复用导出函数，导致逻辑分散，未来变更容易遗漏。

#### 6.1.6 无持久化队列

`commandQueue` 是纯内存结构。如果进程在队列非空时崩溃，已排队但未执行的命令将丢失。对于用户输入这通常是可接受的（用户可重新输入），但对于后台任务通知或 cron 任务，可能需要考虑更高可靠性的投递机制。

### 6.2 改进建议

1. **补全缺失的 `src/types/messageQueueTypes.ts`**  
   将 `QueueOperation` 和 `QueueOperationMessage` 的定义补全到该文件，消除编译时类型错误。

2. **统一 `isSlashCommand` 实现**  
   删除 `src/utils/queueProcessor.ts` 中的本地实现，改为从 `messageQueueManager.ts` 导入 `isSlashCommand`，并适当扩展以覆盖 `ContentBlockParam[]` 场景（或让 `messageQueueManager.ts` 的版本支持数组检测）。

3. **强化 `popAllEditable` 的 ID 唯一性**  
   将 `Date.now()` 替换为 `crypto.randomUUID()` 或一个模块级递增计数器，避免时间相关的碰撞风险。

4. **为 `remove` 增加更安全的重载**  
   提供 `removeByFilter` 已经是一个好的补充，但可以考虑将 `remove(commandsToRemove)` 标记为 `@internal` 或增加运行时警告，当传入数组中的对象无一匹配时提示调用方。

5. **增加单元测试覆盖**  
   目前未找到直接针对 `messageQueueManager.ts` 的测试文件。建议补充测试：
   - 优先级 dequeue 顺序（`now` > `next` > `later`，同优先级 FIFO）。
   - `dequeue` / `peek` 的 `filter` 行为（特别是 `agentId` 隔离）。
   - `popAllEditable` 的文本合并、光标偏移、图片提取逻辑。
   - `dequeueAllMatching` 在空匹配和非空匹配时的行为。
   - `clearCommandQueue` 和 `resetCommandQueue` 的副作用范围。

6. **考虑队列大小上限与背压**  
   当前 `commandQueue` 没有长度上限。在极端场景下（如高频 MCP 频道消息或 cron 雪崩），队列可能无限增长。可考虑增加软性上限（如 1000 条），当超限时丢弃最旧的 `later` 优先级命令并记录警告。

---

## 附录：关键类型速查

```ts
// 来自 src/types/textInputTypes.ts
export type QueuePriority = 'now' | 'next' | 'later'

export type QueuedCommand = {
  value: string | Array<ContentBlockParam>
  mode: PromptInputMode
  priority?: QueuePriority
  uuid?: UUID
  orphanedPermission?: OrphanedPermission
  pastedContents?: Record<number, PastedContent>
  preExpansionValue?: string
  skipSlashCommands?: boolean
  bridgeOrigin?: boolean
  isMeta?: boolean
  origin?: MessageOrigin
  workload?: string
  agentId?: AgentId
}
```

```ts
// 来自 src/utils/config.ts
export type PastedContent = {
  id: number
  type: 'text' | 'image'
  content: string
  mediaType?: string
  filename?: string
  dimensions?: ImageDimensions
  sourcePath?: string
}
```
