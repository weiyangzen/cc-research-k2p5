# useDeferredHookMessages.ts 深度研究文档

## 场景与职责

`useDeferredHookMessages` 是一个性能优化 Hook，用于管理延迟加载的 SessionStart hook 消息。它允许 REPL 在 hook 执行期间立即渲染，而不是阻塞等待 hook 完成（约 500ms）。

主要职责：
1. 异步等待 hook 消息 Promise 解析
2. 在 Promise 解析后将消息注入到消息列表
3. 提供同步等待回调，确保在首次 API 请求前消息已注入
4. 处理组件卸载时的取消逻辑

## 功能点目的

### 1. 非阻塞启动
- SessionStart hooks 可能耗时（如读取 git 状态、检查更新）
- 允许 REPL 立即渲染，提升感知性能
- Hook 消息异步注入，不阻塞 UI

### 2. 消息顺序保证
- Hook 消息注入到消息列表的**开头**（`[...msgs, ...prev]`）
- 确保模型看到的上下文顺序正确
- 用户也能在对话历史中看到 hook 消息

### 3. 同步等待能力
- 返回的回调允许在首次 API 请求前强制等待
- 确保模型始终看到完整的 hook 上下文
- 使用 `resolvedRef` 避免重复等待

### 4. 取消处理
- 组件卸载时取消待处理的 Promise 处理
- 防止在已卸载组件上调用 `setMessages`

## 具体技术实现

### 关键流程

```
延迟 Hook 消息流程:
│
├─► 初始化:
│   ├─ pendingRef = pendingHookMessages ?? null
│   └─ resolvedRef = !pendingHookMessages（如果有初始 Promise 则为 false）
│
├─► useEffect 设置异步处理:
│   │
│   ├─► 如果有 pending Promise:
│   │   └─► Promise.then(msgs => {
│   │       ├─ 如果 cancelled → 返回
│   │       ├─ 设置 resolvedRef = true
│   │       ├─ 清空 pendingRef
│   │       └─ 如果 msgs.length > 0:
│   │           setMessages(prev => [...msgs, ...prev])
│   │       })
│   │
│   └─► Cleanup: cancelled = true
│
└─► 返回同步等待回调:
    └─► async () => {
        ├─ 如果已解析或没有 pending → 返回
        ├─ 等待 Promise 解析
        ├─ 如果已解析（竞态）→ 返回
        ├─ 设置 resolvedRef = true
        ├─ 清空 pendingRef
        └─ 如果 msgs.length > 0:
            setMessages(prev => [...msgs, ...prev])
        }

使用场景:
1. REPL 挂载 → useEffect 开始异步等待 hook 消息
2. 用户看到立即渲染的界面
3. Hook 消息解析后自动注入到消息列表开头
4. 用户提交第一条消息前调用返回的回调
5. 确保模型看到完整的上下文（包括 hook 消息）
```

### 核心数据结构

```typescript
// Hook 参数
interface UseDeferredHookMessagesParams {
  pendingHookMessages: Promise<HookResultMessage[]> | undefined
  setMessages: (action: React.SetStateAction<Message[]>) => void
}

// Hook 返回类型
export function useDeferredHookMessages(
  pendingHookMessages: Promise<HookResultMessage[]> | undefined,
  setMessages: (action: React.SetStateAction<Message[]>) => void,
): () => Promise<void>  // 返回同步等待回调

// HookResultMessage 结构
interface HookResultMessage {
  type: 'hook_result'
  hookName: string
  content: string
  // ... 其他字段
}

// 内部 refs
const pendingRef = useRef(pendingHookMessages ?? null)
const resolvedRef = useRef(!pendingHookMessages)
```

### 关键代码路径

1. **Hook 实现**（lines 12-46）
   ```typescript
   export function useDeferredHookMessages(
     pendingHookMessages: Promise<HookResultMessage[]> | undefined,
     setMessages: (action: React.SetStateAction<Message[]>) => void,
   ): () => Promise<void> {
     const pendingRef = useRef(pendingHookMessages ?? null)
     const resolvedRef = useRef(!pendingHookMessages)
     
     // 异步注入（非阻塞）
     useEffect(() => {
       const promise = pendingRef.current
       if (!promise) return
       let cancelled = false
       
       promise.then(msgs => {
         if (cancelled) return
         resolvedRef.current = true
         pendingRef.current = null
         if (msgs.length > 0) {
           setMessages(prev => [...msgs, ...prev])
         }
       })
       
       return () => { cancelled = true }
     }, [setMessages])
     
     // 同步等待回调（API 请求前调用）
     return useCallback(async () => {
       if (resolvedRef.current || !pendingRef.current) return
       const msgs = await pendingRef.current
       if (resolvedRef.current) return
       resolvedRef.current = true
       pendingRef.current = null
       if (msgs.length > 0) {
         setMessages(prev => [...msgs, ...prev])
       }
     }, [setMessages])
   }
   ```

2. **异步注入**（lines 19-34）
   - 在 effect 中等待 Promise
   - 使用 `cancelled` 标记处理卸载
   - 消息解析后注入到列表开头

3. **同步等待回调**（lines 36-46）
   - 使用 `useCallback` 保持引用稳定
   - 检查 `resolvedRef` 避免重复处理
   - 同样注入到消息列表开头

## 依赖与外部交互

### 直接依赖模块

| 模块 | 用途 |
|------|------|
| `useCallback`, `useEffect`, `useRef` | React 基础 Hooks |
| `message.ts` | HookResultMessage 和 Message 类型定义 |

### 调用方

- `src/screens/REPL.tsx` - 主 REPL 界面
  - 接收 `pendingHookMessages`（来自 SessionStart hooks）
  - 在 `onSubmit` 中调用返回的回调确保消息已注入

### 使用模式

```typescript
// REPL.tsx 中的典型使用
function REPL() {
  const [messages, setMessages] = useState<Message[]>([])
  
  // pendingHookMessages 来自 SessionStart hooks
  const pendingHookMessages = useMemo(() => 
    runSessionStartHooks(), 
    []
  )
  
  // 使用 hook
  const awaitHookMessages = useDeferredHookMessages(
    pendingHookMessages, 
    setMessages
  )
  
  const handleSubmit = async (input: string) => {
    // 确保 hook 消息已注入
    await awaitHookMessages()
    
    // 现在可以安全地发送 API 请求
    sendApiRequest([...messages, userMessage])
  }
  
  // ...
}
```

## 风险、边界与改进建议

### 已知风险

1. **竞态条件**
   - 如果用户在 hook 消息解析前提交消息，可能丢失上下文
   - `awaitHookMessages()` 回调缓解此问题，但依赖调用方正确使用

2. **消息顺序**
   - Hook 消息始终注入到列表开头
   - 如果用户已发送消息，hook 消息会出现在用户消息之前（符合预期）

3. **重复注入**
   - `resolvedRef` 防止重复注入
   - 但如果 `setMessages` 被替换（如使用不同的 state 管理），可能失效

### 边界情况

1. **空消息数组**
   - 如果 hook 返回空数组，不调用 `setMessages`
   - 避免不必要的重渲染

2. **undefined Promise**
   - 如果 `pendingHookMessages` 为 undefined，`resolvedRef` 初始为 true
   - 回调立即返回，不执行任何操作

3. **组件快速挂载/卸载**
   - Cleanup 函数设置 `cancelled = true`
   - 防止在已卸载组件上调用 `setMessages`

4. **Promise 拒绝**
   - 当前没有处理 Promise 拒绝
   - 如果 hook 抛出错误，可能导致未处理的 rejection

### 改进建议

1. **添加错误处理**
   ```typescript
   promise
     .then(msgs => { /* ... */ })
     .catch(error => {
       logError('Failed to load hook messages:', error)
       // 可选：显示错误通知
     })
   ```

2. **超时机制**
   ```typescript
   const HOOK_TIMEOUT_MS = 10000
   const timeoutPromise = new Promise<never>((_, reject) =>
     setTimeout(() => reject(new Error('Hook timeout')), HOOK_TIMEOUT_MS)
   )
   
   Promise.race([promise, timeoutPromise])
     .then(msgs => { /* ... */ })
     .catch(error => { /* ... */ })
   ```

3. **加载状态**
   ```typescript
   // 返回加载状态供 UI 显示
   return {
     awaitHookMessages: useCallback(...),
     isLoading: pendingRef.current !== null && !resolvedRef.current
   }
   ```

4. **部分注入支持**
   ```typescript
   // 支持流式注入 hook 消息
   if (msgs.length > 0) {
     // 分批注入，每批后 yield
     for (const msg of msgs) {
       setMessages(prev => [msg, ...prev])
       await new Promise(r => setTimeout(r, 0))  // 让 UI 更新
     }
   }
   ```

5. **分析跟踪**
   ```typescript
   const startTime = Date.now()
   promise.then(msgs => {
     logEvent('tengu_hook_messages_loaded', {
       count: msgs.length,
       durationMs: Date.now() - startTime
     })
     // ...
   })
   ```

6. **类型安全增强**
   ```typescript
   // 使用更精确的类型
   type AwaitHookMessages = () => Promise<void>
   
   // 确保返回的回调不能被误用
   return useCallback<AwaitHookMessages>(async () => {
     // ...
   }, [setMessages])
   ```
