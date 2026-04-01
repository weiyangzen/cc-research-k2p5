# hookEvents.ts 研究文档

## 场景与职责

`hookEvents.ts` 实现了 Hook 事件系统，用于广播 Hook 执行的生命周期事件。这个模块提供了一个通用的事件系统，与主消息流分离，允许处理器注册接收事件并决定如何处理（例如转换为 SDK 消息、记录日志等）。

**核心职责：**
1. 定义 Hook 执行事件类型（started/progress/response）
2. 管理事件处理器注册
3. 支持事件队列和缓冲（当无处理器时）
4. 实现进度轮询机制
5. 控制事件发射范围（始终发射 vs 条件发射）

**典型使用场景：**
- SDK 集成（将 Hook 事件转换为 SDK 消息）
- 监控和调试（记录 Hook 执行详情）
- UI 更新（显示 Hook 执行进度）

## 功能点目的

### 事件类型定义

```typescript
export type HookStartedEvent = {
  type: 'started'
  hookId: string
  hookName: string
  hookEvent: string
}

export type HookProgressEvent = {
  type: 'progress'
  hookId: string
  hookName: string
  hookEvent: string
  stdout: string
  stderr: string
  output: string
}

export type HookResponseEvent = {
  type: 'response'
  hookId: string
  hookName: string
  hookEvent: string
  output: string
  stdout: string
  stderr: string
  exitCode?: number
  outcome: 'success' | 'error' | 'cancelled'
}

export type HookExecutionEvent = HookStartedEvent | HookProgressEvent | HookResponseEvent
```

### 始终发射的事件

```typescript
const ALWAYS_EMITTED_HOOK_EVENTS = ['SessionStart', 'Setup'] as const
```

这些事件无论 `includeHookEvents` 选项如何设置，始终会发射（向后兼容）。

### 事件队列限制

```typescript
const MAX_PENDING_EVENTS = 100
```

当没有注册处理器时，事件会缓冲到队列中，最多保留 100 个事件。

## 具体技术实现

### 模块级状态

```typescript
const pendingEvents: HookExecutionEvent[] = []      // 待处理事件队列
let eventHandler: HookEventHandler | null = null    // 事件处理器
let allHookEventsEnabled = false                    // 是否启用所有事件
```

### 处理器注册

```typescript
export function registerHookEventHandler(handler: HookEventHandler | null): void {
  eventHandler = handler
  if (handler && pendingEvents.length > 0) {
    for (const event of pendingEvents.splice(0)) {
      handler(event)
    }
  }
}
```

**关键流程：**
1. 设置新的处理器
2. 如果有缓冲的事件，立即发送给新处理器
3. 清空缓冲队列

### 事件发射

```typescript
function emit(event: HookExecutionEvent): void {
  if (eventHandler) {
    eventHandler(event)
  } else {
    pendingEvents.push(event)
    if (pendingEvents.length > MAX_PENDING_EVENTS) {
      pendingEvents.shift()  // 移除最旧的事件
    }
  }
}
```

**缓冲策略：**
- 有处理器：立即发送
- 无处理器：缓冲到队列
- 队列满：丢弃最旧的事件（FIFO）

### 事件过滤

```typescript
function shouldEmit(hookEvent: string): boolean {
  if ((ALWAYS_EMITTED_HOOK_EVENTS as readonly string[]).includes(hookEvent)) {
    return true
  }
  return (
    allHookEventsEnabled &&
    (HOOK_EVENTS as readonly string[]).includes(hookEvent)
  )
}
```

**过滤逻辑：**
1. 如果是 `SessionStart` 或 `Setup`，始终发射
2. 否则，需要 `allHookEventsEnabled` 为 true 且事件在有效 Hook 事件列表中

### 启动事件发射

```typescript
export function emitHookStarted(hookId: string, hookName: string, hookEvent: string): void {
  if (!shouldEmit(hookEvent)) return
  emit({ type: 'started', hookId, hookName, hookEvent })
}
```

### 进度轮询

```typescript
export function startHookProgressInterval(params: {
  hookId: string
  hookName: string
  hookEvent: string
  getOutput: () => Promise<{ stdout: string; stderr: string; output: string }>
  intervalMs?: number
}): () => void {
  if (!shouldEmit(params.hookEvent)) return () => {}

  let lastEmittedOutput = ''
  const interval = setInterval(() => {
    void params.getOutput().then(({ stdout, stderr, output }) => {
      if (output === lastEmittedOutput) return  // 无变化，跳过
      lastEmittedOutput = output
      emitHookProgress({ hookId, hookName, hookEvent, stdout, stderr, output })
    })
  }, params.intervalMs ?? 1000)
  interval.unref()

  return () => clearInterval(interval)
}
```

**关键特性：**
- 使用 `setInterval` 定期获取输出
- 只在输出变化时发射事件（去重）
- 使用 `unref()` 避免阻止进程退出
- 返回停止函数供调用者使用

### 响应事件发射

```typescript
export function emitHookResponse(data: {...}): void {
  // 始终记录到调试日志
  const outputToLog = data.stdout || data.stderr || data.output
  if (outputToLog) {
    logForDebugging(`Hook ${data.hookName} (${data.hookEvent}) ${data.outcome}:\n${outputToLog}`)
  }

  if (!shouldEmit(data.hookEvent)) return
  emit({ type: 'response', ...data })
}
```

**注意：** 即使事件不发射给处理器，也会记录到调试日志。

### 全局启用控制

```typescript
export function setAllHookEventsEnabled(enabled: boolean): void {
  allHookEventsEnabled = enabled
}
```

由 SDK 的 `includeHookEvents` 选项或 `CLAUDE_CODE_REMOTE` 模式调用。

### 状态清理

```typescript
export function clearHookEventState(): void {
  eventHandler = null
  pendingEvents.length = 0
  allHookEventsEnabled = false
}
```

用于测试或重置状态。

## 关键代码路径与文件引用

### 依赖关系

**导入依赖：**
- `src/entrypoints/sdk/coreTypes.js` - `HOOK_EVENTS` 常量
- `../debug.js` - `logForDebugging`

**被调用方：**
- `src/utils/hooks/AsyncHookRegistry.ts` - 调用 `startHookProgressInterval` 和 `emitHookResponse`
- `src/utils/hooks.ts` - 调用 `emitHookStarted`
- `src/entrypoints/sdk/` - SDK 注册处理器

### 事件流向

```
Hook 执行代码
    ↓
emitHookStarted / startHookProgressInterval / emitHookResponse
    ↓
shouldEmit (过滤)
    ↓
emit (缓冲或直接发送)
    ↓
eventHandler (如果已注册)
    ↓
SDK / 日志 / UI
```

## 依赖与外部交互

### 与 SDK 的交互

SDK 通过 `registerHookEventHandler` 注册处理器：
```typescript
registerHookEventHandler((event) => {
  // 转换为 SDK 消息
  sdk.sendMessage({
    type: 'hook_event',
    data: event
  })
})
```

### 与配置系统的交互

通过 `setAllHookEventsEnabled` 控制事件发射：
- SDK `includeHookEvents` 选项
- `CLAUDE_CODE_REMOTE` 环境变量

### 与调试系统的交互

所有 Hook 输出都会记录到调试日志：
```typescript
logForDebugging(`Hook ${data.hookName} (${data.hookEvent}) ${data.outcome}:\n${outputToLog}`)
```

## 风险、边界与改进建议

### 已知风险

1. **内存泄漏**
   - 如果事件处理器没有注册，事件会缓冲到队列
   - 虽然有限制（100个），但在高频率 Hook 场景下仍可能占用内存

2. **事件丢失**
   - 当队列满时，旧事件被丢弃
   - 对于关键事件（如错误），可能导致信息丢失

3. **处理器阻塞**
   - 如果处理器是同步的且耗时，会阻塞后续事件
   - 当前没有异步处理或背压机制

4. **竞态条件**
   - `registerHookEventHandler` 和 `emit` 之间可能存在竞态
   - 新处理器注册时，缓冲事件的发送不是原子的

### 边界情况

1. **重复注册**
   - 如果多次调用 `registerHookEventHandler`，旧的处理器会被覆盖
   - 旧处理器不会收到新事件，但也不会收到通知

2. **处理器抛出异常**
   - 如果处理器抛出异常，会传播到调用者
   - 可能导致后续事件无法处理

3. **快速连续事件**
   - 对于高频 Hook，进度事件可能大量产生
   - 虽然有过滤（只在变化时发射），但仍可能 overwhelm 处理器

4. **进程退出**
   - 使用 `interval.unref()` 避免阻止退出
   - 但如果有缓冲的事件，它们会在退出时丢失

### 改进建议

1. **添加处理器错误隔离**
   ```typescript
   function emit(event: HookExecutionEvent): void {
     if (eventHandler) {
       try {
         eventHandler(event)
       } catch (error) {
         logForDebugging(`Hook event handler error: ${error}`, { level: 'error' })
         // 继续运行，不传播错误
       }
     } else {
       pendingEvents.push(event)
       // ...
     }
   }
   ```

2. **支持多个处理器**
   ```typescript
   const eventHandlers: HookEventHandler[] = []
   
   export function registerHookEventHandler(handler: HookEventHandler): () => void {
     eventHandlers.push(handler)
     return () => {
       const index = eventHandlers.indexOf(handler)
       if (index > -1) eventHandlers.splice(index, 1)
     }
   }
   ```

3. **添加事件优先级**
   ```typescript
   export type HookExecutionEvent = {
     priority?: 'high' | 'normal' | 'low'
     // ...
   }
   
   // 高优先级事件不进入缓冲，如果没有处理器则丢弃
   ```

4. **实现背压机制**
   ```typescript
   let pendingCount = 0
   const MAX_PENDING = 10
   
   function emit(event: HookExecutionEvent): void {
     if (eventHandler) {
       pendingCount++
       if (pendingCount > MAX_PENDING) {
         // 丢弃低优先级事件
         pendingCount--
         return
       }
       Promise.resolve().then(() => {
         eventHandler(event)
         pendingCount--
       })
     }
   }
   ```

5. **添加事件统计**
   ```typescript
   const stats = {
     emitted: 0,
     dropped: 0,
     buffered: 0,
   }
   ```

6. **改进队列策略**
   - 当前是 FIFO，可以考虑优先级队列
   - 或者根据事件类型使用不同的队列

7. **支持事件持久化**
   - 对于关键事件，考虑持久化到磁盘
   - 应用重启后可以恢复
