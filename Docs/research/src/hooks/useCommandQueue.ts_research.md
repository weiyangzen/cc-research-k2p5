# useCommandQueue.ts 深度研究文档

## 场景与职责

`useCommandQueue` 是一个轻量级的 React Hook，提供对统一命令队列的订阅接口。它是命令队列的 React 绑定层，使组件能够响应队列变化而重新渲染。

主要职责：
1. 使用 `useSyncExternalStore` 订阅命令队列变化
2. 返回队列的只读快照（`readonly QueuedCommand[]`）
3. 确保组件只在队列变化时重新渲染

## 功能点目的

### 1. 统一命令队列接入
- 提供标准化的 React 接口访问全局命令队列
- 队列包含用户输入、任务通知、孤儿权限请求等

### 2. 性能优化
- 使用 `useSyncExternalStore` 实现高效的订阅模式
- 返回冻结的数组快照，避免意外修改
- 只在队列引用变化时触发重渲染

### 3. 与全局队列同步
- 底层使用 `messageQueueManager.ts` 的模块级队列
- 支持 React 和非 React 代码共享同一队列状态

## 具体技术实现

### 关键流程

```
命令队列订阅流程:
│
├─► 组件调用 useCommandQueue()
│   │
│   └─► useSyncExternalStore(
│       subscribeToCommandQueue,     // 订阅函数
│       getCommandQueueSnapshot      // 获取快照函数
│   )
│
├─► React 管理订阅生命周期:
│   ├─ 组件挂载 → 调用 subscribeToCommandQueue(callback)
│   ├─ 队列变化 → callback 被调用 → React 调度重渲染
│   └─ 组件卸载 → 取消订阅
│
└─► 返回: readonly QueuedCommand[]
```

### 核心数据结构

```typescript
// Hook 返回类型
export function useCommandQueue(): readonly QueuedCommand[]

// QueuedCommand 结构（来自 textInputTypes.ts）
interface QueuedCommand {
  value: string | ContentBlockParam[]  // 命令内容
  mode: PromptInputMode                // 输入模式
  priority?: QueuePriority             // 优先级（now/next/later）
  agentId?: string                     // Agent ID（用于多 Agent）
  pastedContents?: PastedContent[]     // 粘贴的内容
  isMeta?: boolean                     // 是否元命令
  skipSlashCommands?: boolean          // 是否跳过斜杠命令处理
  origin?: { kind: string }            // 来源信息
}

// useSyncExternalStore 接口
const subscribeToCommandQueue = queueChanged.subscribe  // 来自 signal.ts
const getCommandQueueSnapshot = (): readonly QueuedCommand[] => snapshot
```

### 关键代码路径

1. **Hook 实现**（lines 13-14）
   ```typescript
   export function useCommandQueue(): readonly QueuedCommand[] {
     return useSyncExternalStore(subscribeToCommandQueue, getCommandQueueSnapshot)
   }
   ```

2. **底层队列管理**（来自 messageQueueManager.ts，lines 52-61）
   ```typescript
   const commandQueue: QueuedCommand[] = []
   let snapshot: readonly QueuedCommand[] = Object.freeze([])
   const queueChanged = createSignal()
   
   function notifySubscribers(): void {
     snapshot = Object.freeze([...commandQueue])  // 创建新冻结数组
     queueChanged.emit()  // 触发订阅回调
   }
   ```

3. **队列操作**（来自 messageQueueManager.ts）
   ```typescript
   // 入队
   export function enqueue(command: QueuedCommand): void
   export function enqueuePendingNotification(command: QueuedCommand): void
   
   // 出队
   export function dequeue(filter?: (cmd: QueuedCommand) => boolean): QueuedCommand | undefined
   export function dequeueAll(): QueuedCommand[]
   export function dequeueAllMatching(predicate: (cmd: QueuedCommand) => boolean): QueuedCommand[]
   
   // 查询
   export function getCommandQueue(): QueuedCommand[]
   export function getCommandQueueLength(): number
   export function hasCommandsInQueue(): boolean
   export function peek(filter?: (cmd: QueuedCommand) => boolean): QueuedCommand | undefined
   ```

## 依赖与外部交互

### 直接依赖模块

| 模块 | 用途 |
|------|------|
| `useSyncExternalStore` | React 18+ 的外部状态同步 Hook |
| `messageQueueManager.ts` | 命令队列实现（subscribeToCommandQueue, getCommandQueueSnapshot） |
| `textInputTypes.ts` | QueuedCommand 类型定义 |

### 队列优先级

```typescript
const PRIORITY_ORDER: Record<QueuePriority, number> = {
  now: 0,    // 立即执行（最高优先级）
  next: 1,   // 下一个执行
  later: 2   // 稍后执行（最低优先级）
}
```

### 调用方

- `src/screens/REPL.tsx` - 主 REPL 界面（获取队列长度显示）
- `src/hooks/useCancelRequest.ts` - 取消请求处理（检查队列长度）
- `src/hooks/useScheduledTasks.ts` - 定时任务（检查队列状态）
- `src/components/PromptInput/PromptInput.tsx` - 提示输入（队列预览）
- `src/components/PromptInput/PromptInputQueuedCommands.tsx` - 队列命令显示
- `src/components/PromptInput/usePromptInputPlaceholder.ts` - 占位符逻辑

## 风险、边界与改进建议

### 已知风险

1. **快照一致性**
   - `getCommandQueueSnapshot()` 返回的是上次 `notifySubscribers()` 时的快照
   - 如果在渲染期间队列变化，快照可能过时
   - 但这是 `useSyncExternalStore` 的预期行为（ tearing 问题）

2. **内存开销**
   - 每次队列变化都创建新的冻结数组
   - 频繁变化可能导致大量临时数组对象

3. **无选择器支持**
   - 当前 Hook 返回整个队列
   - 组件如果只关心队列长度或特定命令，仍会重渲染

### 边界情况

1. **空队列**
   - 返回空冻结数组 `Object.freeze([])`
   - 引用稳定，不会触发不必要的重渲染

2. ** hydration 不匹配**
   - 服务器端渲染时队列为空
   - 客户端激活后队列可能有内容
   - 需要确保应用能处理这种差异

3. **并发更新**
   - 非 React 代码可能同步修改队列
   - `useSyncExternalStore` 的 `getSnapshot` 必须在渲染期间返回稳定值

### 改进建议

1. **添加选择器支持**
   ```typescript
   // 允许组件只订阅关心的部分
   export function useCommandQueueSelector<T>(
     selector: (queue: readonly QueuedCommand[]) => T,
     deps: DependencyList
   ): T {
     const queue = useCommandQueue()
     return useMemo(() => selector(queue), [queue, ...deps])
   }
   
   // 使用示例
   const queueLength = useCommandQueueSelector(q => q.length, [])
   ```

2. **添加队列长度专用 Hook**
   ```typescript
   // 更轻量的 Hook，只返回长度
   export function useCommandQueueLength(): number {
     return useSyncExternalStore(
       subscribeToCommandQueue,
       getCommandQueueLength  // 直接返回数字，不创建数组
     )
   }
   ```

3. **支持暂停订阅**
   ```typescript
   export function useCommandQueue({ 
     enabled = true 
   }: { enabled?: boolean } = {}): readonly QueuedCommand[] {
     return useSyncExternalStore(
       enabled ? subscribeToCommandQueue : () => () => {},
       getCommandQueueSnapshot
     )
   }
   ```

4. **添加队列变化原因**
   ```typescript
   // 在通知中包含变化原因，便于调试
   interface QueueChangeEvent {
     type: 'enqueue' | 'dequeue' | 'clear'
     command?: QueuedCommand
   }
   
   const queueChanged = createSignal<QueueChangeEvent>()
   ```

5. **性能优化**
   ```typescript
   // 使用结构共享减少内存分配
   import { produce } from 'immer'
   
   function notifySubscribers() {
     snapshot = Object.freeze(produce(snapshot, draft => {
       draft.length = 0
       draft.push(...commandQueue)
     }))
     queueChanged.emit()
   }
   ```

6. **类型安全增强**
   ```typescript
   // 使用 branded type 区分不同来源的命令
   type UserCommand = QueuedCommand & { __brand: 'user' }
   type NotificationCommand = QueuedCommand & { __brand: 'notification' }
   ```
