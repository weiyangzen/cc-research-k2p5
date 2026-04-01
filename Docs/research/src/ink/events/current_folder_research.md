# src/ink/events 目录研究文档

## 1. 场景与职责

`src/ink/events` 目录是 Ink（基于 React 的终端 UI 框架）的核心事件系统模块，负责处理终端环境下的所有用户输入事件和焦点管理。该目录实现了完整的 DOM 风格事件机制，包括事件对象定义、事件分发、事件捕获/冒泡、以及多种具体事件类型的实现。

### 核心职责

1. **事件对象建模**：定义了完整的事件类层次结构，包括基础 Event、TerminalEvent、以及具体的键盘、点击、焦点等事件类型
2. **事件分发机制**：实现了类似浏览器 DOM 的两阶段事件流（捕获/冒泡），支持事件传播控制
3. **事件优先级调度**：与 React Reconciler 集成，支持离散事件（键盘/点击）和连续事件（鼠标移动/滚动）的不同优先级
4. **终端输入解析**：将终端转义序列转换为结构化的事件对象（键盘、鼠标、焦点等）
5. **事件发射器**：提供 Node.js EventEmitter 风格的 API，支持 Ink 组件订阅输入事件

### 使用场景

- 键盘输入处理（useInput hook）
- 鼠标点击和悬停交互（fullscreen 模式）
- 焦点管理（Tab 切换、自动聚焦）
- 终端焦点状态监控（窗口获得/失去焦点）
- 粘贴事件处理（bracketed paste 模式）

---

## 2. 功能点目的

### 2.1 事件类层次结构

| 事件类 | 继承关系 | 用途 |
|--------|----------|------|
| `Event` | 基类 | 提供 `stopImmediatePropagation()` 基础功能 |
| `TerminalEvent` | extends Event | DOM 风格事件基类，支持 target/currentTarget/eventPhase/preventDefault |
| `InputEvent` | extends Event | 原始键盘输入事件（来自 useInput） |
| `KeyboardEvent` | extends TerminalEvent | DOM 风格的键盘事件，用于 onKeyDown 处理器 |
| `ClickEvent` | extends Event | 鼠标点击事件，支持本地坐标和空白单元格检测 |
| `FocusEvent` | extends TerminalEvent | 焦点变化事件（focus/blur），支持 relatedTarget |
| `TerminalFocusEvent` | extends Event | 终端窗口焦点事件（terminalfocus/terminalblur） |

### 2.2 事件处理器映射

`event-handlers.ts` 定义了事件类型到 React props 的映射：

```typescript
// 支持的事件处理器 props
onKeyDown / onKeyDownCapture
onFocus / onFocusCapture  
onBlur / onBlurCapture
onPaste / onPasteCapture
onResize
onClick
onMouseEnter / onMouseLeave
```

### 2.3 事件优先级

| 事件类型 | 优先级 | 说明 |
|----------|--------|------|
| keydown, keyup, click, focus, blur, paste | DiscreteEventPriority | 用户发起的离散交互，同步处理 |
| resize, scroll, mousemove | ContinuousEventPriority | 高频连续事件，可节流处理 |
| 其他 | DefaultEventPriority | 默认优先级 |

---

## 3. 具体技术实现

### 3.1 事件传播机制（Dispatcher）

`dispatcher.ts` 实现了完整的事件分发系统：

#### 核心数据结构

```typescript
type DispatchListener = {
  node: EventTarget          // DOM 节点
  handler: (event: TerminalEvent) => void  // 处理器
  phase: 'capturing' | 'at_target' | 'bubbling'  // 阶段
}
```

#### 两阶段收集算法

1. **捕获阶段**：从目标向上遍历到根节点，将捕获处理器 `unshift` 到数组开头（根优先）
2. **冒泡阶段**：从目标向上遍历，将冒泡处理器 `push` 到数组末尾（目标优先）
3. **结果顺序**：`[root-cap, ..., parent-cap, target-cap, target-bub, parent-bub, ..., root-bub]`

```typescript
function collectListeners(target: EventTarget, event: TerminalEvent): DispatchListener[] {
  const listeners: DispatchListener[] = []
  let node: EventTarget | undefined = target
  while (node) {
    const isTarget = node === target
    const captureHandler = getHandler(node, event.type, true)
    const bubbleHandler = getHandler(node, event.type, false)
    
    if (captureHandler) {
      listeners.unshift({ node, handler: captureHandler, phase: isTarget ? 'at_target' : 'capturing' })
    }
    if (bubbleHandler && (event.bubbles || isTarget)) {
      listeners.push({ node, handler: bubbleHandler, phase: isTarget ? 'at_target' : 'bubbling' })
    }
    node = node.parentNode
  }
  return listeners
}
```

#### 执行与传播控制

```typescript
function processDispatchQueue(listeners: DispatchListener[], event: TerminalEvent): void {
  for (const { node, handler, phase } of listeners) {
    // 检查是否调用了 stopImmediatePropagation
    if (event._isImmediatePropagationStopped()) break
    
    // 检查是否调用了 stopPropagation（且已移动到下一个节点）
    if (event._isPropagationStopped() && node !== previousNode) break
    
    event._setEventPhase(phase)
    event._setCurrentTarget(node)
    event._prepareForTarget(node)  // 子类钩子
    
    handler(event)
    previousNode = node
  }
}
```

### 3.2 自定义 EventEmitter

`emitter.ts` 扩展了 Node.js 的 EventEmitter：

```typescript
export class EventEmitter extends NodeEventEmitter {
  constructor() {
    super()
    // 禁用 maxListeners 警告（React 中多个组件监听同一事件是正常情况）
    this.setMaxListeners(0)
  }
  
  override emit(type: string, ...args: unknown[]): boolean {
    // 错误事件特殊处理
    if (type === 'error') return super.emit(type, ...args)
    
    const listeners = this.rawListeners(type)
    const ccEvent = args[0] instanceof Event ? args[0] : null
    
    for (const listener of listeners) {
      listener.apply(this, args)
      // 支持 stopImmediatePropagation
      if (ccEvent?.didStopImmediatePropagation()) break
    }
    return true
  }
}
```

### 3.3 键盘输入解析（InputEvent）

`input-event.ts` 将 `ParsedKey` 转换为 `InputEvent`：

```typescript
export class InputEvent extends Event {
  readonly keypress: ParsedKey  // 原始解析结果
  readonly key: Key             // 结构化按键状态
  readonly input: string        // 输入字符
  
  constructor(keypress: ParsedKey) {
    super()
    const [key, input] = parseKey(keypress)
    this.keypress = keypress
    this.key = key
    this.input = input
  }
}
```

#### Key 结构

```typescript
export type Key = {
  upArrow: boolean
  downArrow: boolean
  leftArrow: boolean
  rightArrow: boolean
  pageDown: boolean
  pageUp: boolean
  wheelUp: boolean
  wheelDown: boolean
  home: boolean
  end: boolean
  return: boolean
  escape: boolean
  ctrl: boolean
  shift: boolean
  fn: boolean
  tab: boolean
  backspace: boolean
  delete: boolean
  meta: boolean
  super: boolean  // Cmd/Win 键
}
```

### 3.4 键盘事件（KeyboardEvent）

`keyboard-event.ts` 提供 DOM 风格的键盘事件：

```typescript
export class KeyboardEvent extends TerminalEvent {
  readonly key: string      // 按键名称（'a', 'Enter', 'ArrowDown'）
  readonly ctrl: boolean
  readonly shift: boolean
  readonly meta: boolean
  readonly superKey: boolean
  readonly fn: boolean
  
  constructor(parsedKey: ParsedKey) {
    super('keydown', { bubbles: true, cancelable: true })
    this.key = keyFromParsed(parsedKey)
    // ... 修饰键映射
  }
}
```

#### key 值生成规则

- Ctrl 组合：返回字母（如 Ctrl+C → 'c'），配合 ctrl=true
- 单字符可打印：返回字符本身
- 特殊键：返回名称（'down', 'return', 'escape', 'f1' 等）

### 3.5 点击事件（ClickEvent）

`click-event.ts` 实现鼠标点击事件：

```typescript
export class ClickEvent extends Event {
  readonly col: number        // 屏幕列（0-indexed）
  readonly row: number        // 屏幕行（0-indexed）
  localCol = 0                // 相对于处理器的 Box
  localRow = 0                // 相对于处理器的 Box
  readonly cellIsBlank: boolean  // 点击的单元格是否空白
  
  constructor(col: number, row: number, cellIsBlank: boolean) {
    super()
    this.col = col
    this.row = row
    this.cellIsBlank = cellIsBlank
  }
}
```

### 3.6 焦点事件（FocusEvent）

`focus-event.ts` 实现焦点变化事件：

```typescript
export class FocusEvent extends TerminalEvent {
  readonly relatedTarget: EventTarget | null  // 相关焦点目标
  
  constructor(type: 'focus' | 'blur', relatedTarget: EventTarget | null = null) {
    super(type, { bubbles: true, cancelable: false })
    this.relatedTarget = relatedTarget
  }
}
```

特点：
- 使用 `bubbles: true` 模拟 focusin/focusout 语义
- 父组件可以观察子组件的焦点变化

### 3.7 终端焦点事件（TerminalFocusEvent）

`terminal-focus-event.ts` 处理终端窗口焦点：

```typescript
export type TerminalFocusEventType = 'terminalfocus' | 'terminalblur'

export class TerminalFocusEvent extends Event {
  readonly type: TerminalFocusEventType
  
  constructor(type: TerminalFocusEventType) {
    super()
    this.type = type
  }
}
```

基于 DECSET 1004 焦点报告：
- CSI I (\x1b[I)：终端获得焦点
- CSI O (\x1b[O)：终端失去焦点

---

## 4. 关键代码路径与文件引用

### 4.1 文件清单

| 文件 | 行数 | 职责 |
|------|------|------|
| `event.ts` | 11 | Event 基类，stopImmediatePropagation |
| `terminal-event.ts` | 107 | TerminalEvent 基类，DOM 风格事件 API |
| `emitter.ts` | 39 | EventEmitter，支持 stopImmediatePropagation |
| `dispatcher.ts` | 233 | 事件分发器，捕获/冒泡机制 |
| `event-handlers.ts` | 73 | 事件处理器类型定义和映射 |
| `input-event.ts` | 205 | InputEvent，原始键盘输入 |
| `keyboard-event.ts` | 51 | KeyboardEvent，DOM 风格键盘事件 |
| `click-event.ts` | 38 | ClickEvent，鼠标点击事件 |
| `focus-event.ts` | 21 | FocusEvent，焦点变化事件 |
| `terminal-focus-event.ts` | 19 | TerminalFocusEvent，终端窗口焦点 |

### 4.2 核心调用链

#### 键盘输入处理链

```
stdin 'readable' event
  ↓
App.handleReadable() [src/ink/components/App.tsx:332]
  ↓
App.processInput() [src/ink/components/App.tsx:309]
  ↓
parseMultipleKeypresses() [src/ink/parse-keypress.ts:213]
  ↓
processKeysInBatch() [src/ink/components/App.tsx:444]
  ↓
├─→ EventEmitter.emit('input', InputEvent) [src/ink/components/App.tsx:507]
│     ↓
│   useInput handlers [src/ink/hooks/use-input.ts:69]
│
└─→ dispatchKeyboardEvent() [src/ink/ink.tsx:1269]
      ↓
    dispatcher.dispatchDiscrete(target, KeyboardEvent) [src/ink/reconciler.ts:187]
      ↓
    collectListeners() + processDispatchQueue() [src/ink/events/dispatcher.ts:46,87]
      ↓
    onKeyDown / onKeyDownCapture handlers
```

#### 鼠标点击处理链

```
stdin SGR mouse sequence
  ↓
parseMouseEvent() [src/ink/parse-keypress.ts:594]
  ↓
handleMouseEvent() [src/ink/components/App.tsx:515]
  ↓
Ink.dispatchClick() [src/ink/ink.tsx:1260]
  ↓
dispatchClick() [src/ink/hit-test.ts:49]
  ↓
hitTest() [src/ink/hit-test.ts:18] → 找到目标 DOM 节点
  ↓
ClickEvent 创建并冒泡
  ↓
onClick handlers
```

#### 焦点管理链

```
Tab key (未 preventDefault)
  ↓
Ink.dispatchKeyboardEvent() [src/ink/ink.tsx:1269]
  ↓
dispatcher.dispatchDiscrete() [src/ink/reconciler.ts:187]
  ↓
事件未阻止，执行默认行为 [src/ink/ink.tsx:1276-1281]
  ↓
FocusManager.focusNext() / focusPrevious() [src/ink/focus.ts:102-108]
  ↓
FocusManager.focus() [src/ink/focus.ts:27]
  ↓
dispatchFocusEvent() → dispatcher.dispatchDiscrete() [src/ink/focus.ts:41]
  ↓
FocusEvent('focus'/'blur') 分发到目标节点
```

### 4.3 与 Reconciler 的集成

```typescript
// reconciler.ts [line 187]
export const dispatcher = new Dispatcher()

// reconciler.ts [line 510]
dispatcher.discreteUpdates = reconciler.discreteUpdates.bind(reconciler)

// reconciler.ts [line 411-505]
// Host config 方法读取 dispatcher 状态
getCurrentUpdatePriority: () => dispatcher.currentUpdatePriority
resolveUpdatePriority: () => dispatcher.resolveEventPriority()
resolveEventType: () => dispatcher.currentEvent?.type ?? null
resolveEventTimeStamp: () => dispatcher.currentEvent?.timeStamp ?? -1.1
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
events/
├── 依赖 parse-keypress.ts (ParsedKey, ParsedMouse)
├── 依赖 reconciler.ts (Dispatcher 实例)
├── 依赖 dom.ts (DOMElement, EventTarget)
├── 依赖 focus.ts (FocusManager 使用 dispatchDiscrete)
└── 被以下模块依赖：
    ├── ink.tsx (dispatchKeyboardEvent, dispatchClick, dispatchHover)
    ├── hit-test.ts (dispatchClick, dispatchHover)
    ├── reconciler.ts (dispatcher 实例)
    ├── hooks/use-input.ts (InputEvent)
    └── components/App.tsx (EventEmitter, InputEvent, TerminalFocusEvent)
```

### 5.2 外部 API 导出

`src/ink.ts` 导出的事件相关 API：

```typescript
export { ClickEvent } from './ink/events/click-event.js'
export { EventEmitter } from './ink/events/emitter.js'
export { Event } from './ink/events/event.js'
export type { Key } from './ink/events/input-event.js'
export { InputEvent } from './ink/events/input-event.js'
export type { TerminalFocusEventType } from './ink/events/terminal-focus-event.js'
export { TerminalFocusEvent } from './ink/events/terminal-focus-event.js'
```

### 5.3 调用方使用模式

#### useKeybinding（项目内）

```typescript
// src/keybindings/useKeybinding.ts
import type { InputEvent } from '../ink/events/input-event.js'
import { type Key, useInput } from '../ink.js'

const handleInput = useCallback((input: string, key: Key, event: InputEvent) => {
  // ... 处理逻辑
  if (handler() !== false) {
    event.stopImmediatePropagation()  // 阻止其他处理器
  }
}, [])

useInput(handleInput, { isActive })
```

#### useInput（Ink 内部）

```typescript
// src/ink/hooks/use-input.ts
const handleData = useEventCallback((event: InputEvent) => {
  if (options.isActive === false) return
  const { input, key } = event
  
  if (!(input === 'c' && key.ctrl) || !internal_exitOnCtrlC) {
    inputHandler(input, key, event)
  }
})

useEffect(() => {
  internal_eventEmitter?.on('input', handleData)
  return () => internal_eventEmitter?.removeListener('input', handleData)
}, [])
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 1. 事件循环阻塞
- **风险**：重渲染阻塞事件循环时，CSI 序列可能被分割，导致 ESC 被误解析为 Escape 键
- **缓解**：`parse-keypress.ts` 中的防御性代码（lines 82-92, 259-283）检测并重新合成孤儿鼠标事件

#### 2. 终端兼容性
- **风险**：不同终端对键盘协议的支持差异（Kitty CSI u vs xterm modifyOtherKeys）
- **缓解**：同时启用两种协议，解析时处理两种格式（`parse-keypress.ts:631-673`）

#### 3. 焦点状态不一致
- **风险**：tmux 等中间件可能丢弃焦点事件
- **缓解**：`terminal-focus-state.ts` 提供 'unknown' 状态，消费者按 'focused' 处理

#### 4. 内存泄漏
- **风险**：EventEmitter 监听器未正确清理
- **缓解**：useInput 等 hooks 在 unmount 时移除监听器

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| 无监听器的点击 | hitTest 找到节点，但无处理器触发，返回 false |
| stopImmediatePropagation | 立即停止遍历监听器数组，后续处理器不执行 |
| stopPropagation | 当前节点处理器执行完，停止向父节点传播 |
| preventDefault | 标记 defaultPrevented，供调用方检查 |
| 节点移除时的焦点 | FocusManager.handleNodeRemoved 自动恢复栈中焦点 |
| 非 TTY 环境 | isRawModeSupported() 返回 false，跳过原始模式设置 |

### 6.3 改进建议

#### 1. 事件类型扩展
- 当前仅支持 'keydown'，可考虑添加 'keyup' 支持（终端协议限制较多）
- 考虑添加 'resize' 事件到事件系统（当前通过 React props 传递）

#### 2. 性能优化
- `collectListeners` 每次事件都遍历 DOM 树，可考虑缓存监听器数组
- 对于高频事件（如 mousemove），考虑节流或基于脏检查的优化

#### 3. 类型安全
- `event-handlers.ts` 中的 `EVENT_HANDLER_PROPS` 是运行时 Set，可考虑生成 TypeScript 类型守卫
- `DOMElement._eventHandlers` 使用 `Record<string, unknown>`，可进一步细化类型

#### 4. 测试覆盖
- 当前未发现针对事件系统的单元测试
- 建议添加：
  - 事件传播顺序测试
  - stopImmediatePropagation / stopPropagation 行为测试
  - 捕获/冒泡阶段测试
  - 不同终端输入序列解析测试

#### 5. 文档完善
- 事件优先级与 React 更新批处理的交互较为复杂，建议补充流程图
- 终端焦点事件与 DOM 焦点事件的区别需要更清晰的文档

### 6.4 关键配置项

| 环境变量 | 影响 |
|----------|------|
| `CLAUDE_CODE_ACCESSIBILITY` | 为屏幕阅读器保持光标可见 |
| `CLAUDE_CODE_DISABLE_MOUSE` | 禁用鼠标点击处理 |
| `TERM_PROGRAM` | 检测 VS Code 以禁用 OSC 8 链接处理 |

---

## 附录：关键代码片段

### 事件分发完整流程

```typescript
// dispatcher.ts
export class Dispatcher {
  currentEvent: TerminalEvent | null = null
  currentUpdatePriority: number = DefaultEventPriority as number
  discreteUpdates: DiscreteUpdates | null = null

  dispatch(target: EventTarget, event: TerminalEvent): boolean {
    const previousEvent = this.currentEvent
    this.currentEvent = event
    try {
      event._setTarget(target)
      const listeners = collectListeners(target, event)
      processDispatchQueue(listeners, event)
      return !event.defaultPrevented
    } finally {
      this.currentEvent = previousEvent  // 恢复上下文
    }
  }

  dispatchDiscrete(target: EventTarget, event: TerminalEvent): boolean {
    if (!this.discreteUpdates) return this.dispatch(target, event)
    return this.discreteUpdates(
      (t, e) => this.dispatch(t, e),
      target, event, undefined, undefined
    )
  }
}
```

### 点击事件本地坐标计算

```typescript
// hit-test.ts
dispatchClick(root, col, row, cellIsBlank) {
  const event = new ClickEvent(col, row, cellIsBlank)
  while (target) {
    const handler = target._eventHandlers?.onClick
    if (handler) {
      const rect = nodeCache.get(target)
      if (rect) {
        event.localCol = col - rect.x  // 计算本地坐标
        event.localRow = row - rect.y
      }
      handler(event)
      if (event.didStopImmediatePropagation()) return true
    }
    target = target.parentNode
  }
}
```

---

*文档生成时间：2026-03-31*
*研究范围：src/ink/events 目录及其直接依赖*
