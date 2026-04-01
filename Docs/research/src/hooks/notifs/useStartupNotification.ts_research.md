# useStartupNotification.ts 深度研究文档

## 场景与职责

`useStartupNotification` 是一个 React Hook，用于在组件挂载时一次性触发通知。该 Hook 封装了远程模式检查、单次执行保护和错误处理等通用逻辑，简化了各种启动通知的实现。

**使用场景：**
- 应用启动时显示欢迎消息
- 显示一次性提示或公告
- 检查并通知用户某些初始化状态
- 任何只需要在应用启动时显示一次的通知

## 功能点目的

1. **简化启动通知**：封装通用的启动通知逻辑，避免重复代码
2. **单次执行保证**：使用 ref 确保通知只触发一次
3. **远程模式隔离**：在远程模式下不显示通知
4. **异步支持**：支持同步和异步的通知计算函数
5. **错误处理**：自动捕获并记录错误，不中断应用流程

## 具体技术实现

### 关键类型定义

```typescript
// 通知类型（来自 notifications.tsx）
type Notification = TextNotification | JSXNotification

// 计算函数返回类型
type Result = Notification | Notification[] | null

// Hook 签名
function useStartupNotification(
  compute: () => Result | Promise<Result>
): void
```

### 核心流程

1. **获取通知上下文**
   ```typescript
   const { addNotification } = useNotifications()
   ```

2. **创建执行标记 ref**
   ```typescript
   const hasRunRef = useRef(false)
   ```

3. **保持计算函数引用**
   ```typescript
   const computeRef = useRef(compute)
   computeRef.current = compute  // 始终更新为最新函数
   ```

4. **执行通知逻辑**（useEffect）
   ```typescript
   useEffect(() => {
     if (getIsRemoteMode() || hasRunRef.current) return
     hasRunRef.current = true

     void Promise.resolve()
       .then(() => computeRef.current())
       .then(result => {
         if (!result) return
         for (const n of Array.isArray(result) ? result : [result]) {
           addNotification(n)
         }
       })
       .catch(logError)
   }, [addNotification])
   ```

### 执行流程图

```
组件挂载
    │
    ▼
useEffect 触发
    │
    ├── 检查远程模式 ──是──→ 直接返回
    │
    ├── 检查已执行 ───是──→ 直接返回
    │
    └── 标记已执行
           │
           ▼
    Promise.resolve()
           │
           ▼
    执行 compute()
           │
           ├── 返回 null ──→ 不显示通知
           │
           ├── 返回 Notification ──→ 显示单个通知
           │
           └── 返回 Notification[] ──→ 循环显示多个通知
           │
           ▼
    捕获错误并记录
```

## 关键代码路径与文件引用

### 当前文件
- `src/hooks/notifs/useStartupNotification.ts` - 主实现文件

### 依赖文件
| 路径 | 用途 |
|------|------|
| `src/context/notifications.tsx` | 通知系统上下文，提供 `useNotifications` 和 `Notification` 类型 |
| `src/bootstrap/state.ts` | 提供 `getIsRemoteMode()` |
| `src/utils/log.ts` | 提供 `logError` 错误记录 |

### 使用示例

```typescript
// 显示单个通知
useStartupNotification(() => ({
  key: 'welcome',
  text: 'Welcome to Claude Code!',
  priority: 'low'
}))

// 显示多个通知
useStartupNotification(() => [
  { key: 'notice-1', text: 'Notice 1', priority: 'low' },
  { key: 'notice-2', text: 'Notice 2', priority: 'low' }
])

// 异步获取通知
useStartupNotification(async () => {
  const shouldShow = await checkSomeCondition()
  if (!shouldShow) return null
  return {
    key: 'conditional',
    text: 'Conditional notification',
    priority: 'medium'
  }
})

// 条件性显示（返回 null 跳过）
useStartupNotification(() => {
  if (someCondition) return null
  return { key: 'conditional', text: '...', priority: 'low' }
})
```

## 依赖与外部交互

### 通知系统交互
- 通过 `addNotification` 添加通知到全局队列
- 支持单个通知或通知数组
- 不处理通知的优先级、超时等配置，由调用方决定

### 远程模式检查
- 使用 `getIsRemoteMode()` 检查是否在远程模式
- 远程模式下完全跳过通知逻辑
- 这是为了支持远程 CLI 会话场景

### 错误处理
- 使用 `logError` 记录任何执行错误
- 错误不会中断应用流程
- 用户不会看到错误提示（静默失败）

## 风险、边界与改进建议

### 潜在风险

1. **Ref 更新时机**
   - `computeRef.current = compute` 在渲染时更新
   - 如果组件在 effect 执行前卸载，可能导致内存泄漏
   - 但 React 保证 ref 更新是同步的，风险较低

2. **Effect 依赖**
   - 只依赖 `[addNotification]`
   - 如果 `compute` 函数捕获了其他依赖，可能导致闭包问题
   - 使用 `computeRef` 模式解决了这个问题

3. **异步竞态**
   - 如果组件在 `compute()` 异步执行期间卸载
   - 可能尝试在已卸载组件上调用 `addNotification`
   - 但 `addNotification` 来自上下文，通常是稳定的

### 边界情况

1. **远程模式**
   - 远程模式下 `hasRunRef` 不会被设置
   - 如果模式从远程变为本地，需要重新挂载组件才会触发

2. **空结果**
   - `compute()` 返回 `null` 时，不显示任何通知
   - 这是设计上的预期行为

3. **空数组**
   - `compute()` 返回空数组 `[]` 时，循环不执行任何操作
   - 与返回 `null` 效果相同

4. **错误处理**
   - 任何错误都被捕获并记录
   - 不会显示错误通知给用户
   - 应用继续正常运行

### 改进建议

1. **重试机制**
   - 对于异步通知获取失败的情况，可考虑重试
   - 但需谨慎避免无限重试

2. **延迟执行**
   - 可考虑添加延迟参数，在挂载后延迟一段时间再显示
   - 避免启动时通知过多

3. **条件重渲染**
   - 当前每次渲染都更新 `computeRef`
   - 可考虑使用 `useEffectEvent`（如果可用）优化

4. **调试支持**
   - 添加调试日志，帮助排查通知未显示的问题
   ```typescript
   logForDebugging(`Startup notification: ${hasRunRef.current ? 'skipped' : 'executing'}`)
   ```

5. **取消支持**
   - 对于长时间运行的异步计算，可考虑支持取消
   ```typescript
   useEffect(() => {
     let cancelled = false
     // ... 检查 cancelled 标志
     return () => { cancelled = true }
   }, [])
   ```

### 代码优化建议

1. **类型优化**
   ```typescript
   // 当前使用 void Promise.resolve()
   // 可明确类型
   Promise.resolve().then(...)
   ```

2. **数组处理优化**
   ```typescript
   // 当前
   for (const n of Array.isArray(result) ? result : [result]) {
     addNotification(n)
   }
   
   // 优化：使用 concat 避免条件判断
   const notifications = [].concat(result || [])
   notifications.forEach(addNotification)
   ```

3. **Ref 初始化**
   ```typescript
   // 当前
   const computeRef = useRef(compute)
   computeRef.current = compute
   
   // 优化：使用 useEffectEvent（React 18+）
   const computeEvent = useEffectEvent(compute)
   ```

### 测试建议

1. 测试远程模式下不执行
2. 测试单次执行保证（多次渲染只触发一次）
3. 测试同步/异步计算函数
4. 测试单个/多个/空结果
5. 测试错误处理（计算函数抛出错误）
6. 测试组件卸载时的清理

### 架构价值

该 Hook 展示了良好的抽象设计：
1. **DRY 原则**：封装了 10+ 个通知 Hook 中重复的逻辑
2. **关注点分离**：调用方只关心"显示什么"，不关心"如何显示"
3. **灵活性**：支持同步/异步、单个/多个通知
4. **健壮性**：内置错误处理和远程模式检查

使用此 Hook 的调用方代码可大幅简化：
```typescript
// 使用前（每个 Hook 都需要）
const { addNotification } = useNotifications()
const hasRun = useRef(false)
useEffect(() => {
  if (getIsRemoteMode() || hasRun.current) return
  hasRun.current = true
  addNotification({ ... })
}, [addNotification])

// 使用后
useStartupNotification(() => ({ ... }))
```
