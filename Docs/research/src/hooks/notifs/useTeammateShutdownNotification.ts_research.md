# useTeammateShutdownNotification.ts 深度研究文档

## 场景与职责

`useTeammateLifecycleNotification` 是一个 React Hook，负责在队友（Teammate）代理启动或关闭时向用户显示通知。该 Hook 监听应用状态中的任务列表，检测队友任务的状态变化，并使用通知系统的 `fold` 功能将重复事件合并为单一通知。

**使用场景：**
- 用户启动多个队友代理时，显示聚合的启动通知（如 "3 agents spawned"）
- 队友代理完成任务关闭时，显示聚合的关闭通知
- 避免大量队友同时启动/关闭时产生通知风暴

## 功能点目的

1. **监控队友任务状态**：从 AppState 中订阅任务列表
2. **检测生命周期事件**：识别队友任务的启动（running）和完成（completed）状态
3. **聚合重复通知**：使用 `fold` 函数合并相同类型的通知
4. **防止重复触发**：使用 ref 跟踪已处理的任务

## 具体技术实现

### 关键数据结构

```typescript
// 队友任务状态
type InProcessTeammateTaskState = TaskStateBase & {
  type: 'in_process_teammate'
  identity: TeammateIdentity
  prompt: string
  status: 'running' | 'completed' | 'error' | 'cancelled'
  // ... 其他字段
}

// 通知类型
type Notification = {
  key: string
  text?: string
  jsx?: React.ReactNode
  priority: 'low' | 'medium' | 'high' | 'immediate'
  timeoutMs?: number
  fold?: (accumulator: Notification, incoming: Notification) => Notification
}
```

### 核心流程

1. **获取任务列表和通知函数**
   ```typescript
   const tasks = useAppState(s => s.tasks)
   const { addNotification } = useNotifications()
   ```

2. **创建跟踪 refs**
   ```typescript
   const seenRunningRef = useRef<Set<string>>(new Set())
   const seenCompletedRef = useRef<Set<string>>(new Set())
   ```

3. **监听任务变化**（useEffect）
   ```typescript
   useEffect(() => {
     if (getIsRemoteMode()) return
     
     for (const [id, task] of Object.entries(tasks)) {
       if (!isInProcessTeammateTask(task)) continue
       
       // 检测启动
       if (task.status === 'running' && !seenRunningRef.current.has(id)) {
         seenRunningRef.current.add(id)
         addNotification(makeSpawnNotif(1))
       }
       
       // 检测关闭
       if (task.status === 'completed' && !seenCompletedRef.current.has(id)) {
         seenCompletedRef.current.add(id)
         addNotification(makeShutdownNotif(1))
       }
     }
   }, [tasks, addNotification])
   ```

### 通知创建函数

**启动通知：**
```typescript
function makeSpawnNotif(count: number): Notification {
  return {
    key: 'teammate-spawn',
    text: count === 1 ? '1 agent spawned' : `${count} agents spawned`,
    priority: 'low',
    timeoutMs: 5000,
    fold: foldSpawn,
  }
}

function foldSpawn(acc: Notification, _incoming: Notification): Notification {
  return makeSpawnNotif(parseCount(acc) + 1)
}
```

**关闭通知：**
```typescript
function makeShutdownNotif(count: number): Notification {
  return {
    key: 'teammate-shutdown',
    text: count === 1 ? '1 agent shut down' : `${count} agents shut down`,
    priority: 'low',
    timeoutMs: 5000,
    fold: foldShutdown,
  }
}

function foldShutdown(acc: Notification, _incoming: Notification): Notification {
  return makeShutdownNotif(parseCount(acc) + 1)
}
```

### 计数解析函数

```typescript
function parseCount(notif: Notification): number {
  if (!('text' in notif)) return 1
  const match = notif.text.match(/^(\d+)/)
  return match?.[1] ? parseInt(match[1], 10) : 1
}
```

### 通知聚合流程

```
第1个队友启动
    │
    ▼
addNotification({ key: 'teammate-spawn', text: '1 agent spawned', ... })
    │
    ▼
显示通知: "1 agent spawned"
    │
第2个队友启动（在通知消失前）
    │
    ▼
addNotification({ key: 'teammate-spawn', ... })
    │
    ▼
通知系统发现 key 匹配，调用 foldSpawn
    │
    ▼
foldSpawn(当前通知, 新通知) → makeSpawnNotif(2)
    │
    ▼
更新通知为: "2 agents spawned"
```

## 关键代码路径与文件引用

### 当前文件
- `src/hooks/notifs/useTeammateShutdownNotification.ts` - 主实现文件

### 依赖文件
| 路径 | 用途 |
|------|------|
| `src/context/notifications.tsx` | 通知系统上下文，提供 `useNotifications` 和 `Notification` 类型 |
| `src/state/AppState.tsx` | 应用状态管理，提供 `useAppState` |
| `src/bootstrap/state.ts` | 提供 `getIsRemoteMode()` |
| `src/tasks/InProcessTeammateTask/types.ts` | 队友任务类型定义和 `isInProcessTeammateTask` 守卫 |

### 队友任务类型
- `src/tasks/InProcessTeammateTask/types.ts` - 定义了队友任务的完整结构
- `isInProcessTeammateTask` - 类型守卫函数，确保任务类型正确

### 通知系统 fold 机制
- `src/context/notifications.tsx` - 实现通知的 fold/merge 逻辑
- 当添加具有相同 key 的通知时，调用 fold 函数合并

## 依赖与外部交互

### 通知系统交互
- **启动通知**
  - 键值: `'teammate-spawn'`
  - 优先级: `low`
  - 超时: 5秒后自动消失
  - fold 函数: `foldSpawn`

- **关闭通知**
  - 键值: `'teammate-shutdown'`
  - 优先级: `low`
  - 超时: 5秒后自动消失
  - fold 函数: `foldShutdown`

### AppState 交互
通过 `useAppState` 订阅 `s.tasks`：
- 任务以对象形式存储：`{ [taskId: string]: TaskState }`
- 使用 `Object.entries(tasks)` 遍历所有任务
- 使用 `isInProcessTeammateTask` 过滤队友任务

### 状态跟踪机制
- `seenRunningRef` - 跟踪已启动的队友 ID
- `seenCompletedRef` - 跟踪已完成的队友 ID
- 使用 `Set` 确保 O(1) 查找效率
- 只在组件生命周期内有效，刷新后重置

## 风险、边界与改进建议

### 潜在风险

1. **内存泄漏**
   - `seenRunningRef` 和 `seenCompletedRef` 会持续增长
   - 长时间运行的会话中，ID 集合可能变得很大
   - 风险较低，因为通常队友数量不会太多

2. **状态同步问题**
   - 如果任务状态从 `completed` 变回 `running`（理论上不应发生）
   - 不会重新触发通知，因为 ID 已在 `seenCompletedRef` 中

3. **通知丢失**
   - 如果通知在 fold 过程中超时消失
   - 新的通知可能无法正确合并
   - 依赖通知系统的实现细节

4. **远程模式限制**
   - 只在 effect 开始时检查 `getIsRemoteMode()`
   - 如果模式在会话中变化，行为可能不一致

### 边界情况

1. **非队友任务**
   ```typescript
   if (!isInProcessTeammateTask(task)) continue
   ```
   - 自动跳过非队友任务（如本地代理任务）

2. **其他状态**
   - 只处理 `running` 和 `completed` 状态
   - `error`、`cancelled` 等状态不触发通知

3. **重复 ID**
   - 使用 `Set` 自动处理重复
   - 同一 ID 不会触发多次通知

4. **计数解析失败**
   ```typescript
   function parseCount(notif: Notification): number {
     if (!('text' in notif)) return 1
     const match = notif.text.match(/^(\d+)/)
     return match?.[1] ? parseInt(match[1], 10) : 1
   }
   ```
   - 如果通知没有 text 字段，返回 1
   - 如果正则匹配失败，返回 1

### 改进建议

1. **内存优化**
   - 定期清理已完成的队友 ID
   - 或使用 LRU 缓存限制集合大小

2. **错误状态处理**
   - 考虑为错误状态的队友显示通知
   - 帮助用户了解队友执行失败

3. **取消状态处理**
   - 用户取消队友时显示通知
   - 与正常完成区分

4. **持久化跟踪**
   - 将会话内已通知的队友 ID 持久化
   - 避免页面刷新后重复通知

5. **批量通知优化**
   - 当前每个队友启动都触发一次通知
   - 可考虑批量收集后统一显示

6. **国际化支持**
   - 当前通知文本硬编码为英文
   - 建议接入 i18n 系统

### 代码优化建议

1. **类型安全**
   ```typescript
   // 当前
   const seenRunningRef = useRef<Set<string>>(new Set())
   
   // 明确任务 ID 类型
   type TaskId = string
   const seenRunningRef = useRef<Set<TaskId>>(new Set())
   ```

2. **提取通用逻辑**
   ```typescript
   // 启动和关闭通知逻辑相似，可提取通用函数
   function useTeammateStatusNotification(
     status: 'running' | 'completed',
     makeNotif: (count: number) => Notification
   ) { ... }
   ```

3. **计数解析优化**
   ```typescript
   // 当前使用正则解析
   // 可考虑在通知对象中存储计数
   return {
     key: 'teammate-spawn',
     text: `${count} agents spawned`,
     priority: 'low',
     timeoutMs: 5000,
     fold: foldSpawn,
     // 添加元数据
     _meta: { count }
   }
   ```

### 测试建议

1. 测试远程模式下不显示通知
2. 测试单个队友启动/关闭
3. 测试多个队友快速启动时的聚合
4. 测试非队友任务被正确跳过
5. 测试不同状态（running/completed/error）的处理
6. 测试组件卸载时清理

### 架构思考

该 Hook 展示了通知系统 `fold` 机制的典型用法：
1. **防通知风暴**：通过 fold 合并重复通知
2. **状态跟踪**：使用 ref 避免重复处理
3. **关注点分离**：通知创建逻辑与业务逻辑分离

这种设计模式适用于：
- 批量操作进度通知
- 重复事件聚合
- 高频事件节流显示
