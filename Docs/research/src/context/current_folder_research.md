# src/context 目录研究文档

## 目录概述

`src/context` 目录包含 9 个 React Context 文件，为 Claude Code CLI 提供跨组件的状态管理和共享能力。这些 Context 覆盖了消息队列、性能监控、邮箱通信、模态框、通知、覆盖层、语音状态等核心功能。

---

## 1. QueuedMessageContext.tsx

### 场景与职责

为排队等待发送的消息提供上下文环境，主要用于 `PromptInputQueuedCommands` 组件中渲染待发送命令的预览。支持 Brief 模式（紧凑布局）和正常模式两种展示风格。

### 功能点目的

- **消息队列可视化**：在用户输入前显示已排队命令的预览
- **Brief 模式适配**：根据 `useBriefLayout` 参数调整内边距，避免双重缩进
- **队列状态传递**：向子组件传递 `isQueued`、`isFirst`、`paddingWidth` 等状态

### 具体技术实现

```typescript
// 核心数据结构
type QueuedMessageContextValue = {
  isQueued: boolean;      // 标记消息处于队列中
  isFirst: boolean;       // 是否是队列中的第一个消息
  paddingWidth: number;   // 容器内边距宽度（用于 Brief 模式计算）
}

const PADDING_X = 2;  // 默认水平内边距
```

**关键流程**：
1. `PromptInputQueuedCommands` 为每个排队命令创建 `QueuedMessageProvider`
2. `HighlightedThinkingText` 消费 context 判断是否为队列消息，调整颜色样式
3. Brief 模式下 `paddingWidth=0`，避免与 `HighlightedThinkingText` 自身的 `paddingLeft={2}` 叠加

### 关键代码路径

| 文件 | 用途 |
|------|------|
| `src/context/QueuedMessageContext.tsx` | Context 定义与 Provider 实现 |
| `src/components/PromptInput/PromptInputQueuedCommands.tsx` | Provider 使用方，渲染队列命令 |
| `src/components/messages/HighlightedThinkingText.tsx` | Consumer 使用方，调整文本样式 |

### 依赖与外部交互

- **依赖**：React、`src/ink.js` 的 Box 组件
- **被调用方**：`HighlightedThinkingText` 通过 `useQueuedMessage()` 获取上下文

---

## 2. fpsMetrics.tsx

### 场景与职责

提供 FPS（每秒帧数）性能指标的跨组件访问能力。用于监控 CLI 的渲染性能，在 REPL 和 App 组件中收集和展示性能数据。

### 功能点目的

- **性能监控**：跟踪平均 FPS 和最低 1% FPS
- **性能数据透传**：通过 Context 将 `FpsTracker` 的数据传递到组件树
- **开发调试**：为性能优化提供数据支持

### 具体技术实现

```typescript
// 指标获取函数类型
type FpsMetricsGetter = () => FpsMetrics | undefined;

// 来自 fpsTracker.ts 的数据结构
export type FpsMetrics = {
  averageFps: number;     // 平均帧率
  low1PctFps: number;     // 最低 1% 帧率（P99 帧时间转换）
}
```

**FpsTracker 核心算法**：
- 记录每次渲染耗时 `frameDurations`
- 平均 FPS = 总帧数 / 总时间(秒)
- 最低 1% FPS = 1000 / P99 帧时间(毫秒)

### 关键代码路径

| 文件 | 用途 |
|------|------|
| `src/context/fpsMetrics.tsx` | Context Provider 实现 |
| `src/utils/fpsTracker.ts` | FpsTracker 类实现 |
| `src/components/App.tsx` | 顶层 Provider 包裹 |
| `src/screens/REPL.tsx` | 消费 FPS 数据用于性能监控 |

### 依赖与外部交互

- **依赖**：React、`src/utils/fpsTracker.js`
- **Provider 位置**：`App.tsx` 顶层包裹
- **消费方式**：`useFpsMetrics()` 返回 getter 函数

---

## 3. mailbox.tsx

### 场景与职责

提供跨组件的邮箱（Mailbox）实例共享。Mailbox 是一个异步消息队列，用于组件间解耦通信，支持 send/receive/poll 等操作。

### 功能点目的

- **跨组件异步通信**：支持组件间发送和接收消息
- **等待者模式**：支持 `receive(fn)` 按条件等待特定消息
- **状态变更通知**：通过 Signal 机制通知订阅者

### 具体技术实现

```typescript
// Mailbox 类核心结构（来自 mailbox.ts）
export class Mailbox {
  private queue: Message[] = []
  private waiters: Waiter[] = []
  private changed = createSignal()
  private _revision = 0

  send(msg: Message): void      // 发送消息
  poll(fn?): Message | undefined  // 轮询获取消息
  receive(fn?): Promise<Message>  // 异步等待消息
  subscribe = this.changed.subscribe  // 订阅变更
}

type MessageSource = 'user' | 'teammate' | 'system' | 'tick' | 'task'
type Message = {
  id: string
  source: MessageSource
  content: string
  from?: string
  color?: string
  timestamp: string
}
```

**关键特性**：
- **Waiter 匹配**：`send` 时优先检查是否有匹配的 waiter，直接 resolve
- **队列持久化**：未匹配的消息进入队列，可被后续 `receive` 获取
- **Revision 计数**：每次操作递增，用于乐观锁场景

### 关键代码路径

| 文件 | 用途 |
|------|------|
| `src/context/mailbox.tsx` | Context Provider 实现 |
| `src/utils/mailbox.ts` | Mailbox 类实现 |
| `src/state/AppState.tsx` | Provider 集成到应用状态树 |
| `src/screens/REPL.tsx` | 使用 mailbox 进行跨组件通信 |
| `src/hooks/useMailboxBridge.ts` | 桥接 mailbox 到应用状态 |

### 依赖与外部交互

- **依赖**：React、`src/utils/mailbox.js`、`src/utils/signal.js`
- **Provider 位置**：`AppState.tsx` 中包裹子组件
- **使用约束**：`useMailbox()` 必须在 `MailboxProvider` 内调用，否则抛错

---

## 4. modalContext.tsx

### 场景与职责

为全屏布局中的模态框（Modal）提供上下文信息。FullscreenLayout 在底部渲染模态框时，通过此 Context 向子组件传递模态框的尺寸和滚动引用。

### 功能点目的

- **模态框尺寸感知**：子组件可获取模态框可用行数/列数
- **顶级框架抑制**：Pane 组件检测到 ModalContext 时跳过全宽 Divider
- **分页大小计算**：Select 组件根据模态框尺寸计算分页
- **滚动引用传递**：Tabs 组件通过 scrollRef 重置滚动位置

### 具体技术实现

```typescript
type ModalCtx = {
  rows: number;           // 模态框可用行数
  columns: number;        // 模态框可用列数
  scrollRef: RefObject<ScrollBoxHandle | null> | null;
}

export const ModalContext = createContext<ModalCtx | null>(null);

// 判断是否在模态框内
export function useIsInsideModal() {
  return useContext(ModalContext) !== null;
}

// 获取模态框或终端尺寸（用于分页计算）
export function useModalOrTerminalSize(fallback) {
  const ctx = useContext(ModalContext);
  return ctx ? { rows: ctx.rows, columns: ctx.columns } : fallback;
}
```

**FullscreenLayout 中的计算**：
```typescript
// MODAL_TRANSCRIPT_PEEK = 2（保留的上下文行数）
<ModalContext value={{
  rows: terminalRows - MODAL_TRANSCRIPT_PEEK - 1,  // 减去预览行和分隔线
  columns: columns - 4,  // 减去两侧内边距
  scrollRef: modalScrollRef ?? null
}}>
```

### 关键代码路径

| 文件 | 用途 |
|------|------|
| `src/context/modalContext.tsx` | Context 定义与 Hooks |
| `src/components/FullscreenLayout.tsx` | Provider 设置，计算模态框尺寸 |
| `src/components/design-system/Pane.tsx` | 检测 ModalContext 跳过 Divider |
| `src/components/design-system/Tabs.tsx` | 使用 scrollRef 重置滚动 |
| `src/components/Settings/*.tsx` | 使用 useModalOrTerminalSize 计算分页 |

### 依赖与外部交互

- **依赖**：React、`src/ink/components/ScrollBox.js`
- **Provider 位置**：`FullscreenLayout.tsx` 的 modal slot 中
- **消费场景**：Settings 页面、各种 Dialog 组件

---

## 5. notifications.tsx

### 场景与职责

提供应用级通知系统，支持优先级队列、超时自动消失、通知折叠（fold）等功能。用于状态栏提示、错误通知、操作确认等场景。

### 功能点目的

- **优先级队列**：支持 `immediate` > `high` > `medium` > `low` 四级优先级
- **自动超时**：默认 8 秒后自动消失
- **通知折叠**：相同 key 的通知可合并（如多次保存操作合并为一条）
- **失效机制**：新通知可使旧通知立即失效并移除

### 具体技术实现

```typescript
type Priority = 'low' | 'medium' | 'high' | 'immediate';

type BaseNotification = {
  key: string;
  invalidates?: string[];     // 使哪些通知失效
  priority: Priority;
  timeoutMs?: number;         // 自定义超时（默认 8000ms）
  fold?: (accumulator: Notification, incoming: Notification) => Notification;
}

// 两种通知类型
type TextNotification = BaseNotification & { text: string; color?: keyof Theme };
type JSXNotification = BaseNotification & { jsx: React.ReactNode };

// 优先级数值映射
const PRIORITIES: Record<Priority, number> = {
  immediate: 0, high: 1, medium: 2, low: 3
};
```

**队列处理流程**：
1. `addNotification` 添加通知到队列
2. `immediate` 优先级立即显示，打断当前通知
3. 非 immediate 通知进入队列，按优先级排序
4. `processQueue` 在当前通知超时后从队列取出下一个
5. `fold` 函数支持相同 key 的通知合并

**全局状态管理**：
```typescript
// 模块级变量，跨组件共享
let currentTimeoutId: NodeJS.Timeout | null = null;
```

### 关键代码路径

| 文件 | 用途 |
|------|------|
| `src/context/notifications.tsx` | 通知系统核心实现 |
| `src/screens/REPL.tsx` | 使用 `useNotifications` 发送各类通知 |
| `src/components/PromptInput/Notifications.tsx` | 通知渲染组件 |
| `src/components/PromptInput/PromptInput.tsx` | 消费通知状态 |
| `src/hooks/notifs/*.tsx` | 各类通知的 Hook 封装 |

### 依赖与外部交互

- **依赖**：React、`src/state/AppState.js`、`src/utils/theme.js`
- **状态存储**：使用 `AppState` 存储 `notifications.queue` 和 `notifications.current`
- **使用方式**：`const { addNotification, removeNotification } = useNotifications()`

---

## 6. overlayContext.tsx

### 场景与职责

管理覆盖层（Overlay）的注册与状态查询，解决 Escape 键处理的协调问题。当 Select 等覆盖层打开时，CancelRequestHandler 需要知道不应取消请求。

### 功能点目的

- **覆盖层注册**：组件通过 `useRegisterOverlay` 自动注册/注销
- **Escape 键协调**：`useIsOverlayActive` 判断是否有覆盖层阻止取消操作
- **模态覆盖层检测**：`useIsModalOverlayActive` 区分模态与非模态覆盖层
- **TextInput 焦点控制**：非模态覆盖层（如 autocomplete）不阻止输入焦点

### 具体技术实现

```typescript
// 非模态覆盖层集合（不阻止 TextInput 焦点）
const NON_MODAL_OVERLAYS = new Set(['autocomplete']);

// 注册覆盖层（自动在 unmount 时注销）
export function useRegisterOverlay(id: string, enabled?: boolean) {
  useEffect(() => {
    if (!enabled) return;
    setAppState(prev => {
      const next = new Set(prev.activeOverlays);
      next.add(id);
      return { ...prev, activeOverlays: next };
    });
    return () => { /* 注销逻辑 */ };
  }, [id, enabled]);
  
  // 强制重绘以更新 Ink 帧
  useLayoutEffect(() => {
    instances.get(process.stdout)?.invalidatePrevFrame();
  });
}

// 查询是否有覆盖层激活
export function useIsOverlayActive() {
  return useAppState(s => s.activeOverlays.size > 0);
}

// 查询是否有模态覆盖层激活
export function useIsModalOverlayActive() {
  return useAppState(s => {
    for (const id of s.activeOverlays) {
      if (!NON_MODAL_OVERLAYS.has(id)) return true;
    }
    return false;
  });
}
```

**状态存储**：
```typescript
// 在 AppState 中
activeOverlays: Set<string>;
```

### 关键代码路径

| 文件 | 用途 |
|------|------|
| `src/context/overlayContext.tsx` | 覆盖层管理核心实现 |
| `src/hooks/useCancelRequest.ts` | 使用 `useIsOverlayActive` 判断取消操作 |
| `src/components/CustomSelect/use-select-input.ts` | Select 组件注册覆盖层 |
| `src/components/PromptInput/PromptInput.tsx` | 使用 `useIsModalOverlayActive` 控制焦点 |
| `src/components/*Dialog.tsx` | 各类对话框注册覆盖层 |

### 依赖与外部交互

- **依赖**：React、`src/state/AppState.js`、`src/ink/instances.js`
- **状态存储**：`AppState.activeOverlays` (Set<string>)
- **典型使用**：`useRegisterOverlay('select', !!state.onCancel)`

---

## 7. promptOverlayContext.tsx

### 场景与职责

为浮动在提示框上方的内容提供 Portal 机制。解决 FullscreenLayout 底部 slot 的 `overflowY:hidden` 裁剪问题，使建议列表和对话框能够完整显示。

### 功能点目的

- **裁剪逃逸**：让浮动内容（如建议列表）逃脱 `overflowY:hidden` 限制
- **双通道设计**：`useSetPromptOverlay` 用于结构化建议数据，`useSetPromptOverlayDialog` 用于任意对话框节点
- **避免自渲染**：数据/设置器分离，写入者不会因自己的写入而重新渲染

### 具体技术实现

```typescript
// 建议数据结构
export type PromptOverlayData = {
  suggestions: SuggestionItem[];
  selectedSuggestion: number;
  maxColumnWidth?: number;
};

// 四个 Context 分离读写
const DataContext = createContext<PromptOverlayData | null>(null);      // 读建议
const SetContext = createContext<Setter<PromptOverlayData> | null>(null);  // 写建议
const DialogContext = createContext<ReactNode>(null);                   // 读对话框
const SetDialogContext = createContext<Setter<ReactNode> | null>(null);    // 写对话框

// Hook 封装
export function useSetPromptOverlay(data) {
  const set = useContext(SetContext);
  useEffect(() => {
    if (!set) return;
    set(data);
    return () => set(null);  // unmount 时清理
  }, [set, data]);
}

export function useSetPromptOverlayDialog(node) {
  const set = useContext(SetDialogContext);
  useEffect(() => {
    if (!set) return;
    set(node);
    return () => set(null);
  }, [set, node]);
}
```

**FullscreenLayout 中的渲染**：
```typescript
function SuggestionsOverlay() {
  const data = usePromptOverlay();
  if (!data || data.suggestions.length === 0) return null;
  return (
    <Box position="absolute" bottom="100%" left={0} right={0} ...>
      <PromptInputFooterSuggestions ... />
    </Box>
  );
}

function DialogOverlay() {
  const node = usePromptOverlayDialog();
  if (!node) return null;
  return (
    <Box position="absolute" bottom="100%" ...>{node}</Box>
  );
}
```

### 关键代码路径

| 文件 | 用途 |
|------|------|
| `src/context/promptOverlayContext.tsx` | Context 定义与 Hooks |
| `src/components/FullscreenLayout.tsx` | Provider 设置，渲染 SuggestionsOverlay/DialogOverlay |
| `src/components/PromptInput/PromptInputFooter.tsx` | 使用 `useSetPromptOverlay` 设置建议 |
| `src/components/PromptInput/PromptInput.tsx` | 使用 `useSetPromptOverlayDialog` 设置对话框 |

### 依赖与外部交互

- **依赖**：React、`src/components/PromptInput/PromptInputFooterSuggestions.js`
- **Provider 位置**：`FullscreenLayout.tsx` 内部
- **使用场景**：斜杠命令建议、AutoModeOptInDialog 等浮动内容

---

## 8. stats.tsx

### 场景与职责

提供应用级统计指标收集与持久化。支持计数器（counter）、仪表盘（gauge）、直方图（histogram）、集合（set）四种指标类型，会话结束时自动保存到项目配置。

### 功能点目的

- **指标收集**：收集各类运行时指标（工具使用次数、API 调用延迟等）
- **直方图统计**：使用水库采样（Reservoir Sampling）计算 P50/P95/P99 分位数
- **会话持久化**：进程退出时将指标保存到 `lastSessionMetrics`
- **Hook 封装**：提供 `useCounter`、`useGauge`、`useTimer`、`useSet` 便捷 Hooks

### 具体技术实现

```typescript
export type StatsStore = {
  increment(name: string, value?: number): void;  // 计数器
  set(name: string, value: number): void;         // 仪表盘
  observe(name: string, value: number): void;     // 直方图观察
  add(name: string, value: string): void;         // 集合添加
  getAll(): Record<string, number>;
};

// 直方图数据结构
const RESERVOIR_SIZE = 1024;
type Histogram = {
  reservoir: number[];  // 水库采样数组
  count: number;
  sum: number;
  min: number;
  max: number;
};

// 水库采样算法（Algorithm R）
if (h.reservoir.length < RESERVOIR_SIZE) {
  h.reservoir.push(value);
} else {
  const j = Math.floor(Math.random() * h.count);
  if (j < RESERVOIR_SIZE) {
    h.reservoir[j] = value;
  }
}

// 分位数计算
function percentile(sorted: number[], p: number): number {
  const index = p / 100 * (sorted.length - 1);
  const lower = Math.floor(index);
  const upper = Math.ceil(index);
  if (lower === upper) return sorted[lower]!;
  return sorted[lower]! + (sorted[upper]! - sorted[lower]!) * (index - lower);
}
```

**持久化流程**：
```typescript
useEffect(() => {
  const flush = () => {
    const metrics = store.getAll();
    if (Object.keys(metrics).length > 0) {
      saveCurrentProjectConfig(current => ({
        ...current,
        lastSessionMetrics: metrics
      }));
    }
  };
  process.on("exit", flush);
  return () => process.off("exit", flush);
}, [store]);
```

### 关键代码路径

| 文件 | 用途 |
|------|------|
| `src/context/stats.tsx` | StatsStore 实现与 Provider |
| `src/components/App.tsx` | 顶层 Provider 包裹 |
| `src/screens/REPL.tsx` | 大量使用各类统计 Hooks |
| `src/hooks/*.ts` | 各类功能使用统计收集 |
| `src/utils/config.ts` | `saveCurrentProjectConfig` 持久化 |

### 依赖与外部交互

- **依赖**：React、`src/utils/config.js`
- **Provider 位置**：`App.tsx` 中包裹 `AppStateProvider`
- **使用方式**：`const counter = useCounter('tool_use_count'); counter(1);`

---

## 9. voice.tsx

### 场景与职责

提供语音输入状态的跨组件共享。管理语音录制状态、错误信息、临时转录文本、音频电平等状态，支持语音模式（VOICE_MODE 功能标志）。

### 功能点目的

- **语音状态管理**：`idle` | `recording` | `processing` 三种状态
- **临时转录显示**：实时显示语音转录过程中的临时文本
- **音频可视化**：提供音频电平数据用于波形显示
- **错误处理**：语音错误状态共享

### 具体技术实现

```typescript
export type VoiceState = {
  voiceState: 'idle' | 'recording' | 'processing';
  voiceError: string | null;
  voiceInterimTranscript: string;  // 临时转录文本
  voiceAudioLevels: number[];      // 音频电平数组
  voiceWarmingUp: boolean;         // 预热状态
};

const DEFAULT_STATE: VoiceState = {
  voiceState: 'idle',
  voiceError: null,
  voiceInterimTranscript: '',
  voiceAudioLevels: [],
  voiceWarmingUp: false
};

// 基于 Store 的 Context（非简单值）
type VoiceStore = Store<VoiceState>;
const VoiceContext = createContext<VoiceStore | null>(null);

// 订阅状态切片（仅当选择值变化时重新渲染）
export function useVoiceState<T>(selector: (state: VoiceState) => T): T {
  const store = useVoiceStore();
  const get = useMemo(() => () => selector(store.getState()), [selector, store]);
  return useSyncExternalStore(store.subscribe, get, get);
}

// 获取 setter（稳定引用，不触发渲染）
export function useSetVoiceState() {
  return useVoiceStore().setState;
}

// 获取同步读取器（用于事件处理器）
export function useGetVoiceState() {
  return useVoiceStore().getState;
}
```

**条件编译**：
```typescript
// AppState.tsx 中条件引入
const VoiceProvider = feature('VOICE_MODE') 
  ? require('../context/voice.js').VoiceProvider 
  : ({ children }) => children;
```

### 关键代码路径

| 文件 | 用途 |
|------|------|
| `src/context/voice.tsx` | Voice Context 实现 |
| `src/state/AppState.tsx` | 条件 Provider 集成 |
| `src/hooks/useVoice.ts` | 语音录制逻辑，写入 VoiceState |
| `src/hooks/useVoiceIntegration.tsx` | 语音与输入框集成 |
| `src/components/PromptInput/VoiceIndicator.tsx` | 音频电平可视化 |
| `src/components/TextInput.tsx` | 显示临时转录文本 |

### 依赖与外部交互

- **依赖**：React、`src/state/store.js`
- **Provider 位置**：`AppState.tsx` 中条件包裹（仅 VOICE_MODE 启用时）
- **状态存储**：基于自定义 Store 实现（类似 Redux 的 subscribe/getState/setState）
- **使用约束**：`useVoiceState` 必须在 `VoiceProvider` 内调用

---

## 整体架构关系

```
App.tsx
├── FpsMetricsProvider (fpsMetrics.tsx)
├── StatsProvider (stats.tsx)
└── AppStateProvider (state/AppState.tsx)
    ├── MailboxProvider (mailbox.tsx)
    ├── VoiceProvider (voice.tsx) [VOICE_MODE only]
    └── REPL.tsx
        ├── FullscreenLayout.tsx
        │   ├── PromptOverlayProvider (promptOverlayContext.tsx)
        │   └── ModalContext.Provider (modalContext.tsx) [modal slot]
        ├── useNotifications (notifications.tsx)
        ├── useRegisterOverlay (overlayContext.tsx)
        └── ...其他组件
```

## 风险、边界与改进建议

### 风险点

1. **全局 Timeout 变量（notifications.tsx）**
   - `currentTimeoutId` 是模块级变量，多个组件同时调用 `useNotifications` 可能产生竞争条件
   - 建议：考虑将 timeout 管理移到 AppState 中

2. **Mailbox 单例模式**
   - `MailboxProvider` 使用 `useMemo` 创建单例，但在严格模式下可能创建多个实例
   - 建议：确保 Mailbox 实例在 Provider 生命周期内稳定

3. **Stats 进程退出持久化**
   - `process.on("exit")` 监听器在异常退出时可能不触发
   - 建议：增加 `beforeExit` 和 `SIGINT` 监听

4. **Voice Context 条件编译**
   - 外部构建中 VoiceProvider 是空实现，但 Hook 调用仍可能期望真实实现
   - 建议：增加运行时检查，提供更友好的错误提示

### 边界情况

1. **Overlay 注册时机**
   - `useRegisterOverlay` 在 `useEffect` 中注册，首帧渲染时可能还未注册
   - 需要确保依赖 `activeOverlays` 的组件正确处理初始状态

2. **PromptOverlay 清理**
   - `useSetPromptOverlay` 在 unmount 时清理，但快速切换时可能有闪烁
   - 建议：考虑增加过渡动画或延迟清理

3. **ModalContext 尺寸计算**
   - 尺寸基于 `terminalRows - MODAL_TRANSCRIPT_PEEK - 1`，终端快速调整大小时可能滞后
   - 建议：监听终端尺寸变化，重新计算

### 改进建议

1. **统一 Context 创建模式**
   - 目前部分使用简单 Context，部分使用 Store 模式
   - 建议：统一使用 `createStore` + `useSyncExternalStore` 模式，获得更好的性能

2. **增加 Context 文档**
   - 各 Context 的使用约束、Provider 位置、典型使用场景应统一文档化
   - 建议：在 `src/context/README.md` 中维护

3. **性能优化**
   - `notifications.tsx` 的 `processQueue` 依赖 `setAppState`，可能触发不必要的重渲染
   - 建议：使用 `useReducer` 或独立 Store 管理通知状态

4. **类型安全**
   - 部分 Context 的默认值是 `null`，Consumer 需要重复判空
   - 建议：使用 `Context<T | undefined>` + 自定义 Hook 抛错模式
