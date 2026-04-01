# useCancelRequest.ts 深度研究文档

## 场景与职责

`useCancelRequest.ts` 实现了 `CancelRequestHandler` 组件，负责处理用户的取消/中断请求。这是一个"隐形"组件（渲染为 `null`），其核心职责是注册键盘快捷键处理器来响应用户的取消操作。

主要处理三种取消场景：
1. **Escape 键取消** (`chat:cancel`) - 取消当前运行的任务
2. **Ctrl+C 中断** (`app:interrupt`) - 强制中断，支持查看队友时退出
3. **杀死后台 Agent** (`chat:killAgents`) - 双按键确认机制停止所有后台 Agent

## 功能点目的

### 1. 优先级化的取消处理
取消处理遵循严格的优先级顺序：
- **P1**: 如果有正在运行的任务（`abortSignal` 未中止），优先取消该任务
- **P2**: 如果命令队列中有待处理命令，弹出队列中的命令
- **P3**: 默认取消处理

### 2. 上下文感知激活
取消处理器的激活状态取决于多种上下文条件：
- 当前屏幕（必须在 transcript 屏幕）
- 是否有覆盖层/对话框打开
- 是否在搜索历史
- 是否在查看队友的 transcript
- Vim 模式状态（不在 INSERT 模式）
- 输入模式（特殊模式下空输入时不激活 Escape）

### 3. 后台 Agent 管理
- 双按键确认机制（3 秒窗口期）防止误操作
- 支持杀死所有运行中的本地 Agent
- 向用户显示聚合的通知消息
- 向 SDK 发射任务终止事件

### 4. 队友查看模式特殊处理
当用户正在查看队友的 transcript 时：
- Ctrl+C 会停止所有后台 Agent 并退出队友视图
- Escape 键不处理（由 `useBackgroundTaskNavigation` 处理）

## 具体技术实现

### 关键流程

```
Escape (chat:cancel) 处理流程:
│
├─► 检查激活条件:
│   ├─ 当前屏幕是 transcript
│   ├─ 不在搜索历史
│   ├─ 不在消息选择器
│   ├─ 不在本地 JSX 命令
│   ├─ 不在帮助界面
│   ├─ 没有覆盖层打开
│   └─ 不在 Vim INSERT 模式
│
├─► 检查是否有可取消的内容:
│   ├─ 有运行中的任务 (abortSignal 未中止)
│   └─ 有队列中的命令
│
├─► 执行取消:
│   ├─ 清空工具使用确认队列
│   ├─ 调用 onCancel 回调
│   └─ 记录分析事件
│
└─► 或者弹出队列命令

Ctrl+C (app:interrupt) 处理流程:
│
├─► 检查激活条件（类似 Escape）
│
├─► 如果在查看队友:
│   └─► killAllAgentsAndNotify()
│       ├─ 杀死所有运行中的本地 Agent
│       ├─ 退出队友视图
│       └─ 发送 SDK 事件
│
└─► 如果有运行任务或队列命令:
    └─► 执行 handleCancel()

杀死后台 Agent (chat:killAgents) 处理流程:
│
├─► 检查是否有运行中的 Agent
│   └─ 如果没有，显示"无后台 Agent 运行"提示
│
├─► 检查按键时间窗口（3 秒）
│   ├─ 第一次按键: 显示确认提示
│   └─ 第二次按键（3 秒内）: 执行杀死操作
│
└─► killAllAgentsAndNotify():
    ├─ 获取所有运行中的本地 Agent 任务
    ├─ 调用 killAllRunningAgentTasks()
    ├─ 标记 Agent 已通知
    ├─ 发射 SDK 任务终止事件
    ├─ 生成聚合通知消息
    └─ 清空命令队列
```

### 核心数据结构

```typescript
interface CancelRequestHandlerProps {
  setToolUseConfirmQueue: (f: (queue: ToolUseConfirm[]) => ToolUseConfirm[]) => void
  onCancel: () => void                    // 取消回调
  onAgentsKilled: () => void              // Agent 被杀死回调
  isMessageSelectorVisible: boolean       // 消息选择器是否可见
  screen: Screen                          // 当前屏幕
  abortSignal?: AbortSignal               // 中止信号
  popCommandFromQueue?: () => void        // 弹出队列命令
  vimMode?: VimMode                       // Vim 模式
  isLocalJSXCommand?: boolean             // 是否在本地 JSX 命令
  isSearchingHistory?: boolean            // 是否在搜索历史
  isHelpOpen?: boolean                    // 帮助是否打开
  inputMode?: PromptInputMode             // 输入模式
  inputValue?: string                     // 输入值
  streamMode?: SpinnerMode                // 流模式
}

// 杀死 Agent 确认窗口期
const KILL_AGENTS_CONFIRM_WINDOW_MS = 3000
```

### 关键代码路径

1. **组件初始化与状态获取**（lines 63-85）
   - 从 props 解构所有配置
   - 获取 AppState store 和 setter
   - 获取命令队列长度
   - 获取通知管理器
   - 初始化 `lastKillAgentsPressRef` 追踪按键时间

2. **Escape 处理器**（lines 87-122）
   ```typescript
   const handleCancel = useCallback(() => {
     // P1: 取消运行中的任务
     if (abortSignal !== undefined && !abortSignal.aborted) {
       logEvent('tengu_cancel', cancelProps)
       setToolUseConfirmQueue(() => [])
       onCancel()
       return
     }
     // P2: 弹出队列命令
     if (hasCommandsInQueue()) {
       if (popCommandFromQueue) {
         popCommandFromQueue()
         return
       }
     }
     // P3: 默认取消
     // ...
   }, [...])
   ```

3. **激活条件计算**（lines 124-166）
   - `isOverlayActive`: 检查是否有覆盖层
   - `canCancelRunningTask`: 是否有可取消的运行任务
   - `hasQueuedCommands`: 是否有队列命令
   - `isInSpecialModeWithEmptyInput`: 特殊模式+空输入检测
   - `isViewingTeammate`: 是否在查看队友
   - `isContextActive`: 综合上下文检查
   - `isEscapeActive` / `isCtrlCActive`: 最终激活状态

4. **杀死 Agent 处理器**（lines 225-266）
   - 使用 `useRef` 追踪上次按键时间
   - 双按键确认逻辑
   - 显示确认提示（带快捷键显示）

5. **共享杀死路径**（lines 172-195）
   ```typescript
   const killAllAgentsAndNotify = useCallback((): boolean => {
     const tasks = store.getState().tasks
     const running = Object.entries(tasks).filter(
       ([, t]) => t.type === 'local_agent' && t.status === 'running',
     )
     if (running.length === 0) return false
     
     killAllRunningAgentTasks(tasks, setAppState)
     // 生成通知消息（单数/复数处理）
     const summary = running.length === 1
       ? `Background agent "${descriptions[0]}" was stopped...`
       : `${descriptions.length} background agents were stopped...`
     enqueuePendingNotification({ value: summary, mode: 'task-notification' })
     onAgentsKilled()
     return true
   }, [])
   ```

## 依赖与外部交互

### 直接依赖模块

| 模块 | 用途 |
|------|------|
| `useAppState`, `useAppStateStore`, `useSetAppState` | 应用状态管理 |
| `useNotifications` | 通知系统 |
| `useCommandQueue` | 命令队列订阅 |
| `useIsOverlayActive` | 覆盖层状态检测 |
| `useKeybinding` | 键盘快捷键注册 |
| `messageQueueManager.ts` | 命令队列操作（clearCommandQueue, hasCommandsInQueue 等） |
| `LocalAgentTask.ts` | Agent 任务管理（killAllRunningAgentTasks, markAgentsNotified） |
| `teammateViewHelpers.ts` | 队友视图操作（exitTeammateView） |
| `sdkEventQueue.ts` | SDK 事件发射 |

### 键盘快捷键注册

```typescript
// Escape 键 - chat:cancel
useKeybinding('chat:cancel', handleCancel, {
  context: 'Chat',
  isActive: isEscapeActive,
})

// Ctrl+C - app:interrupt
useKeybinding('app:interrupt', handleInterrupt, {
  context: 'Global',
  isActive: isCtrlCActive,
})

// Ctrl+X Ctrl+K - chat:killAgents（始终活跃）
useKeybinding('chat:killAgents', handleKillAgents, {
  context: 'Chat',
  // isActive 未指定，始终活跃
})
```

### 调用方

- `src/screens/REPL.tsx` - 主 REPL 界面
- `src/components/PromptInput/PromptInput.tsx` - 提示输入组件

## 风险、边界与改进建议

### 已知风险

1. **快捷键冲突**
   - `chat:killAgents` 使用 `ctrl+x` 作为 chord 前缀，与 Emacs 风格的 `ctrl+x ctrl+e` 等快捷键共享前缀
   - 注释说明必须保持始终活跃，否则会泄露 `ctrl+k` 到 readline

2. **竞态条件**
   - `lastKillAgentsPressRef` 是组件级别的 ref，组件卸载后会重置
   - 如果用户在 3 秒窗口期内切换屏幕，确认状态会丢失

3. **过度取消**
   - `clearCommandQueue()` 在杀死 Agent 时清空整个队列，可能丢失非 Agent 相关的命令

### 边界情况

1. **Vim 模式处理**
   - 在 Vim INSERT 模式下 Escape 有特殊含义（退出插入模式）
   - 当前实现通过 `!(isVimModeEnabled() && vimMode === 'INSERT')` 让 Escape 透传给 Vim 处理

2. **空输入特殊模式**
   - 当在 bash/background 模式且输入为空时，Escape 应该退出模式而不是取消
   - 这个逻辑依赖父组件正确传递 `inputMode` 和 `inputValue`

3. **队友视图与主线程**
   - 查看队友时 Ctrl+C 的行为与正常模式不同（会退出视图）
   - 注释说明这是有意为之：从主提示符杀死 Agent 应该是刻意的手势

### 改进建议

1. **提取纯逻辑**
   - 当前组件混合了 UI（通知）和业务逻辑
   - 建议将取消逻辑提取为自定义 hook，便于测试和复用

2. **配置化超时**
   ```typescript
   // 硬编码的 3 秒窗口期可配置化
   const KILL_AGENTS_CONFIRM_WINDOW_MS = 
     getConfig().killAgentsConfirmWindowMs ?? 3000
   ```

3. **更精确的队列清理**
   - 当前 `clearCommandQueue()` 清空所有命令
   - 建议只清理与被杀死的 Agent 相关的命令

4. **状态持久化**
   - 考虑将杀死 Agent 的确认状态持久化到 sessionStorage
   - 防止页面刷新/组件重渲染导致确认状态丢失

5. **可访问性改进**
   - 添加音频反馈（当 Agent 被杀死时）
   - 考虑添加视觉指示器显示后台 Agent 数量
