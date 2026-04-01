# mailbox.ts 研究文档

## 场景与职责

`mailbox.ts` 实现了一个轻量级的消息邮箱系统，用于 Claude Code 内部组件间的异步消息通信。它是多智能体（multi-agent）架构的核心基础设施，支持：

1. **同进程内 teammate 通信**：In-process teammate 之间通过 Mailbox 交换消息
2. **用户消息桥接**：将外部输入（如系统通知、定时任务）桥接到主对话流程
3. **消息排队与订阅**：提供消息队列的发布/订阅模式，支持阻塞式接收和非阻塞式轮询

该模块是 Claude Code 实现"Agent Teams"功能的基础，允许主 agent 创建和管理多个 sub-agent（teammate），并通过 Mailbox 进行协调。

## 功能点目的

### 1. Message 类型定义
```typescript
type Message = {
  id: string
  source: MessageSource  // 'user' | 'teammate' | 'system' | 'tick' | 'task'
  content: string
  from?: string      // 发送者标识
  color?: string     // 显示颜色（用于UI区分）
  timestamp: string
}
```

### 2. Mailbox 核心功能

| 方法 | 用途 |
|------|------|
| `send(msg)` | 发送消息，优先匹配等待中的接收者，否则入队 |
| `poll(fn?)` | 非阻塞轮询，匹配条件则取出消息 |
| `receive(fn?)` | 阻塞式接收，消息立即可用则同步返回，否则返回 Promise |
| `subscribe` | 订阅消息变化通知（基于 Signal 机制） |

### 3. 关键设计特点

- **等待者优先**：`send()` 优先检查是否有匹配的 `receive` 等待者，实现即时交付
- **条件匹配**：支持通过谓词函数过滤消息（如只接收来自特定 teammate 的消息）
- **版本追踪**：`revision` 计数器用于 React 集成（`useSyncExternalStore`）

## 具体技术实现

### 消息分发流程

```
send(msg)
  ├─ 遍历 waiters 列表，寻找第一个匹配 fn(msg) === true 的等待者
  ├─ 如果找到：立即 resolve Promise，消息不入队
  └─ 如果没找到：push 到 queue，触发 notify()

receive(fn)
  ├─ 遍历 queue，寻找第一个匹配 fn(msg) === true 的消息
  ├─ 如果找到：splice 取出，立即返回 Promise.resolve(msg)
  └─ 如果没找到：将 {fn, resolve} 加入 waiters，返回 pending Promise
```

### Signal 集成

```typescript
private changed = createSignal()
private _revision = 0

// 每次 send 增加 revision，触发订阅者
private notify(): void {
  this._revision++
  this.changed.emit()
}
```

React 组件通过 `useMailboxBridge` hook 订阅 revision 变化，实现消息到 React 状态的同步。

### 与 React 的集成

```typescript
// useMailboxBridge.ts
const subscribe = useMemo(() => mailbox.subscribe.bind(mailbox), [mailbox])
const getSnapshot = useCallback(() => mailbox.revision, [mailbox])
const revision = useSyncExternalStore(subscribe, getSnapshot)

useEffect(() => {
  if (isLoading) return
  const msg = mailbox.poll()
  if (msg) onSubmitMessage(msg.content)
}, [isLoading, revision, mailbox, onSubmitMessage])
```

## 关键代码路径与文件引用

### 核心实现
- `src/utils/mailbox.ts` - Mailbox 类实现（73行）
- `src/utils/signal.ts` - Signal 原语（createSignal，43行）

### React 上下文集成
- `src/context/mailbox.tsx` - MailboxProvider 和 useMailbox hook
- `src/hooks/useMailboxBridge.ts` - 将 Mailbox 桥接到 React 输入处理

### 调用方（消息生产者）
- `src/tools/SendMessageTool/SendMessageTool.ts` - teammate 发送消息到 Mailbox
- `src/tools/TaskUpdateTool/TaskUpdateTool.ts` - 任务状态更新
- `src/utils/swarm/teammateInit.ts` - teammate 初始化时注册 Mailbox

### 调用方（消息消费者）
- `src/screens/REPL.tsx` - 主 REPL 循环消费 Mailbox 消息
- `src/utils/inProcessTeammateHelpers.ts` - in-process teammate 消息处理
- `src/utils/teammateMailbox.ts` - teammate 专用 Mailbox 封装

## 依赖与外部交互

### 依赖模块
```typescript
import { createSignal } from './signal.js'  // 唯一内部依赖
```

### 被依赖模块（通过 Grep 统计）
- `src/context/mailbox.tsx` - React Context 封装
- `src/hooks/useMailboxBridge.ts` - React Hook 桥接
- `src/utils/teammateMailbox.ts` - teammate 专用封装
- `src/utils/inProcessTeammateHelpers.ts` - in-process 助手
- `src/utils/swarm/backends/InProcessBackend.ts` - in-process 后端
- `src/utils/swarm/backends/PaneBackendExecutor.ts` - pane 后端执行器
- `src/utils/swarm/permissionSync.ts` - 权限同步
- `src/tools/SendMessageTool/SendMessageTool.ts` - 消息发送工具
- `src/tools/TaskUpdateTool/TaskUpdateTool.ts` - 任务更新工具
- `src/tools/ExitPlanModeTool/ExitPlanModeV2Tool.ts` - 退出计划模式
- `src/tools/shared/spawnMultiAgent.ts` - 多 agent 启动
- `src/tasks/InProcessTeammateTask/types.ts` - 任务类型定义
- `src/hooks/toolPermission/handlers/swarmWorkerHandler.ts` - 权限处理
- `src/hooks/useSwarmPermissionPoller.ts` - 权限轮询
- `src/hooks/useInboxPoller.ts` - 收件箱轮询
- `src/state/AppState.tsx` - 应用状态
- `src/components/teams/TeamsDialog.tsx` - Teams UI
- `src/components/messages/UserTeammateMessage.tsx` - 消息UI
- `src/components/messages/TaskAssignmentMessage.tsx` - 任务分配UI

## 风险、边界与改进建议

### 风险点

1. **内存泄漏风险**：
   - `waiters` 列表中的 Promise 如果在组件卸载前未 resolve，可能导致内存泄漏
   - 当前实现没有超时机制，长时间等待的 receive 可能永远挂起

2. **消息丢失风险**：
   - 如果 `receive` 使用了特定的过滤函数，而消息不匹配，消息会留在 queue 中
   - 没有消息过期机制，queue 可能无限增长

3. **并发问题**：
   - `send()` 和 `receive()` 都修改共享状态（queue/waiters），虽然 JS 单线程避免了竞态，但需要确保原子性

### 边界情况

1. **空队列轮询**：`poll()` 在空队列时返回 `undefined`，调用方需要处理
2. **谓词函数异常**：如果 `fn(msg)` 抛出异常，会中断遍历，可能导致消息处理不完整
3. **Revision 溢出**：`_revision` 是 number 类型，理论上可能溢出（实际运行中几乎不可能）

### 改进建议

1. **添加超时机制**：
   ```typescript
   receive(fn, timeoutMs?): Promise<Message | null>
   ```

2. **消息持久化**：对于关键系统消息，考虑添加持久化层防止丢失

3. **队列大小限制**：添加 `maxQueueSize` 配置，防止内存无限增长

4. **更好的错误处理**：谓词函数异常时记录日志并继续处理其他消息

5. **类型安全增强**：当前 `Message.content` 是 string，考虑支持结构化内容（JSON）

6. **Metrics 集成**：添加消息吞吐量、队列深度等指标，便于监控
