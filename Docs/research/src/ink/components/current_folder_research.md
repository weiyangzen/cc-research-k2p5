# src/ink/components 深度研究文档

## 1. 场景与职责

`src/ink/components` 目录包含 Ink 终端 UI 框架的核心 React 组件集合。Ink 是一个基于 React 的终端渲染库，允许开发者使用 JSX 和 React 组件模型来构建命令行界面。

### 1.1 核心定位

该目录是 Ink 框架的**组件层**，承担以下关键职责：

1. **UI 组件提供**：提供构建终端 UI 所需的基础组件（Box、Text、Button 等）
2. **上下文管理**：通过 React Context 提供应用状态、终端尺寸、焦点状态等全局数据
3. **事件系统桥接**：将底层终端输入事件（键盘、鼠标）转换为 React 友好的事件模型
4. **渲染协调**：与自定义的 React reconciler 配合，将组件树渲染到终端屏幕

### 1.2 使用场景

```
┌─────────────────────────────────────────────────────────────┐
│  应用场景                                                   │
├─────────────────────────────────────────────────────────────┤
│  • 全屏交互式 CLI 工具（如 Claude Code）                   │
│  • 实时数据监控面板                                         │
│  • 交互式配置向导                                           │
│  • 富文本日志查看器                                         │
│  • 带鼠标支持的终端应用                                     │
└─────────────────────────────────────────────────────────────┘
```

### 1.3 架构位置

```
应用层 (用户代码)
      ↓
组件层 (src/ink/components)  ← 本目录
      ↓
Reconciler (src/ink/reconciler.ts)
      ↓
DOM 抽象 (src/ink/dom.ts)
      ↓
渲染器 (src/ink/renderer.ts, output.ts)
      ↓
终端 IO (src/ink/termio/*)
      ↓
物理终端
```

---

## 2. 功能点目的

### 2.1 组件分类概览

| 类别 | 组件 | 目的 |
|------|------|------|
| **布局组件** | Box, Spacer, ScrollBox | 提供 Flexbox 布局能力和滚动容器 |
| **文本组件** | Text, Newline, RawAnsi | 文本渲染、样式控制和 ANSI 内容优化 |
| **交互组件** | Button, Link | 可交互元素（点击、超链接） |
| **功能组件** | AlternateScreen, NoSelect, ErrorOverview | 终端模式切换、文本选择控制、错误展示 |
| **上下文组件** | AppContext, StdinContext, TerminalSizeContext, TerminalFocusContext, ClockContext, CursorDeclarationContext | 全局状态共享 |

### 2.2 各组件详细功能

#### 2.2.1 App.tsx - 应用根组件

**核心职责**：
- 作为 Ink 应用的根组件，管理整个应用生命周期
- 处理终端原始模式（raw mode）的启用/禁用
- 解析终端输入（键盘、鼠标事件）
- 管理文本选择状态（拖拽选择、双击选词、三击选行）
- 协调多点击检测（双击、三击）
- 处理终端挂起/恢复（Ctrl+Z / SIGCONT）

**关键功能点**：
```typescript
// 原始模式管理 - 引用计数确保多个组件同时请求 raw mode 时不会冲突
rawModeEnabledCount = 0
handleSetRawMode(isEnabled: boolean) {
  // 启用：计数+1，首次启用时设置 raw mode
  // 禁用：计数-1，归零时恢复 cooked mode
}

// 输入处理流水线
stdin → parseMultipleKeypresses() → processKeysInBatch() → 
  ├→ 终端响应 → TerminalQuerier
  ├→ 鼠标事件 → handleMouseEvent() → 选择/点击/悬停
  ├→ 焦点事件 → TerminalFocusProvider
  └→ 键盘事件 → dispatchKeyboardEvent() + EventEmitter
```

#### 2.2.2 Box.tsx - 布局容器

**核心职责**：
- 提供类似 CSS Flexbox 的布局能力
- 支持事件处理（onClick, onFocus, onBlur, onKeyDown, onMouseEnter, onMouseLeave）
- 支持 tabIndex 和 autoFocus 实现焦点管理

**技术特点**：
- 编译后代码使用 React Compiler 的缓存机制（`$[n]` 模式）
- 所有样式属性通过 `ink-box` 自定义元素传递给 reconciler
- 事件处理器存储在 DOM 节点的 `_eventHandlers` 中，与属性分离以避免不必要的重渲染

#### 2.2.3 Text.tsx - 文本渲染

**核心职责**：
- 渲染带样式的文本内容
- 支持颜色、粗体/暗淡、斜体、下划线、删除线、反色等样式
- 提供文本换行/截断策略（wrap, truncate-*）

**样式系统**：
```typescript
// 文本样式通过 textStyles 传递给 reconciler
textStyles: {
  color?: Color
  backgroundColor?: Color
  bold?: boolean
  dim?: boolean
  italic?: boolean
  underline?: boolean
  strikethrough?: boolean
  inverse?: boolean
}
```

**WeightProps 类型设计**：
- 使用互斥类型确保 `bold` 和 `dim` 不能同时设置（终端中二者互斥）

#### 2.2.4 Button.tsx - 交互按钮

**核心职责**：
- 封装可交互按钮的逻辑
- 管理焦点状态、悬停状态、激活状态
- 支持键盘（Enter/Space）和鼠标点击触发

**状态管理**：
```typescript
type ButtonState = {
  focused: boolean   // 是否获得焦点
  hovered: boolean   // 鼠标是否悬停
  active: boolean    // 是否处于激活状态（点击后100ms）
}
```

**渲染模式**：
- 支持 render prop 模式：`children` 可以是函数接收 state 参数
- 支持普通子元素模式

#### 2.2.5 Link.tsx - 超链接

**核心职责**：
- 渲染 OSC 8 终端超链接
- 自动检测终端是否支持超链接
- 不支持时显示为普通文本或 fallback 内容

**OSC 8 协议**：
```
\e]8;;URL\e\\TEXT\e]8;;\e\\
```

#### 2.2.6 ScrollBox.tsx - 滚动容器

**核心职责**：
- 提供带滚动功能的容器
- 支持 imperative API（scrollTo, scrollBy, scrollToBottom 等）
- 实现 sticky scroll（自动跟随底部）
- 支持虚拟滚动优化

**关键技术**：
```typescript
// 命令式 API 设计
export type ScrollBoxHandle = {
  scrollTo: (y: number) => void
  scrollBy: (dy: number) => void
  scrollToElement: (el: DOMElement, offset?: number) => void
  scrollToBottom: () => void
  getScrollTop: () => number
  getPendingDelta: () => number
  getScrollHeight: () => number
  getFreshScrollHeight: () => number  // 直接读取 Yoga，绕过缓存
  getViewportHeight: () => number
  getViewportTop: () => number
  isSticky: () => boolean
  subscribe: (listener: () => void) => () => void
  setClampBounds: (min?: number, max?: number) => void
}
```

**滚动优化**：
- `pendingScrollDelta` 累积滚动增量，渲染器按帧率限制消耗
- `scrollAnchor` 支持渲染时计算元素位置（避免 stale 数据）
- `scrollClampMin/Max` 支持虚拟滚动的边界限制

#### 2.2.7 AlternateScreen.tsx - 备用屏幕

**核心职责**：
- 切换终端到备用屏幕缓冲区（DEC 1049）
- 启用/禁用鼠标追踪（SGR 1006 模式）
- 管理全屏模式的进入/退出

**终端序列**：
```
进入：\e[?1049h  (ENTER_ALT_SCREEN)
清除：\e[2J      (erase screen)
归位：\e[H       (cursor home)
鼠标：\e[?1006h  (SGR mouse tracking)
退出：\e[?1049l  (EXIT_ALT_SCREEN)
```

#### 2.2.8 NoSelect.tsx - 选择排除

**核心职责**：
- 标记区域内的内容不参与文本选择
- 用于边栏（行号、diff 标记等）避免被复制

**fromLeftEdge 模式**：
- 将排除区域从第 0 列延伸到组件右边缘
- 处理多行拖拽时避免选中上游缩进

#### 2.2.9 RawAnsi.tsx - 原始 ANSI 优化

**核心职责**：
- 绕过正常的 React → Yoga → 序列化 流程
- 直接输出预渲染的 ANSI 内容
- 用于外部渲染器（如 ColorDiff NAPI 模块）的输出

**性能优势**：
- 避免长 diff 内容的重复解析和重新序列化
- 常数时间测量函数（width × lines.length）

#### 2.2.10 ErrorOverview.tsx - 错误展示

**核心职责**：
- 捕获并展示 React 错误边界内的错误
- 显示源代码上下文（通过 code-excerpt）
- 解析堆栈跟踪（通过 stack-utils）

### 2.3 上下文系统

#### 2.3.1 AppContext
```typescript
{ exit: (error?: Error) => void }
```
提供应用退出方法。

#### 2.3.2 StdinContext
```typescript
{
  stdin: NodeJS.ReadStream
  setRawMode: (value: boolean) => void
  isRawModeSupported: boolean
  internal_exitOnCtrlC: boolean
  internal_eventEmitter: EventEmitter
  internal_querier: TerminalQuerier
}
```
提供 stdin 访问和原始模式控制。

#### 2.3.3 TerminalSizeContext
```typescript
{ columns: number; rows: number }
```
提供终端尺寸信息。

#### 2.3.4 TerminalFocusContext
```typescript
{
  isTerminalFocused: boolean
  terminalFocusState: 'focused' | 'blurred' | 'unknown'
}
```
提供终端焦点状态（通过 useSyncExternalStore 实现）。

#### 2.3.5 ClockContext
```typescript
{
  subscribe: (onChange: () => void, keepAlive: boolean) => () => void
  now: () => number
  setTickInterval: (ms: number) => void
}
```
提供动画时钟，支持暂停时降低 tick 频率。

#### 2.3.6 CursorDeclarationContext
```typescript
(declaration: CursorDeclaration | null, clearIfNode?: DOMElement) => void
```
允许组件声明原生光标位置（用于 IME 输入和屏幕阅读器支持）。

---

## 3. 具体技术实现

### 3.1 事件系统架构

#### 3.1.1 事件流

```
终端输入
    ↓
stdin 'readable' 事件
    ↓
App.handleReadable()
    ↓
parseMultipleKeypresses()  (状态机解析)
    ↓
processKeysInBatch()  (reconciler.discreteUpdates 包裹)
    ↓
├─ 终端响应 → TerminalQuerier
├─ 鼠标事件 → handleMouseEvent()
│              ├─ 拖拽选择
│              ├─ 点击 → dispatchClick()
│              ├─ 悬停 → dispatchHover()
│              └─ 多击检测
├─ 焦点事件 → TerminalFocusProvider
└─ 键盘事件 → dispatchKeyboardEvent() + EventEmitter
              ↓
         useInput() hooks
              ↓
         应用处理逻辑
```

#### 3.1.2 鼠标事件处理

```typescript
// 鼠标按钮编码（SGR 1006 模式）
// button & 0x03: 0=左键, 1=中键, 2=右键, 3=无按钮
// button & 0x20: 1=拖拽（按住移动）
// button & 0x08: 1=Alt 键按下

// 多击检测
const MULTI_CLICK_TIMEOUT_MS = 500
const MULTI_CLICK_DISTANCE = 1

// 检测逻辑：在时间和空间阈值内视为连续点击
const nearLast = now - lastClickTime < timeout && 
                 abs(col - lastClickCol) <= distance &&
                 abs(row - lastClickRow) <= distance
```

#### 3.1.3 键盘事件分发

```typescript
// 通过 DOM 树捕获/冒泡
dispatcher.dispatchDiscrete(target, event)

// Tab 循环默认行为
if (!event.defaultPrevented && key.name === 'tab') {
  if (key.shift) focusManager.focusPrevious(root)
  else focusManager.focusNext(root)
}
```

### 3.2 焦点管理系统

#### 3.2.1 FocusManager 实现

```typescript
class FocusManager {
  activeElement: DOMElement | null = null
  private focusStack: DOMElement[] = []  // 最大 32 个
  
  focus(node: DOMElement): void {
    // 1. 去重并限制栈大小
    // 2. 派发 blur 到前一个元素
    // 3. 派发 focus 到新元素
  }
  
  handleNodeRemoved(node: DOMElement, root: DOMElement): void {
    // 1. 从栈中移除被删除的节点
    // 2. 如果 activeElement 在被删除的子树中
    // 3. 从栈中恢复最近的可用焦点
  }
  
  moveFocus(direction: 1 | -1, root: DOMElement): void {
    // 收集所有 tabIndex >= 0 的节点
    // 计算下一个/上一个焦点
  }
}
```

#### 3.2.2 焦点恢复机制

当焦点元素被卸载时，自动从焦点栈恢复：
```typescript
while (focusStack.length > 0) {
  const candidate = focusStack.pop()
  if (isInTree(candidate, root)) {
    this.focus(candidate)
    return
  }
}
```

### 3.3 文本选择系统

#### 3.3.1 选择状态

```typescript
type SelectionState = {
  anchor: { col: number; row: number } | null  // 选择起点
  focus: { col: number; row: number } | null   // 选择终点（随鼠标移动）
  anchorSpan: { col: number; row: number } | null  // 词/行模式的起点
  isDragging: boolean
  mode: 'char' | 'word' | 'line'
  lastPressHadAlt: boolean  // 用于区分 macOS Option+点击
  scrolledOffAbove: string[]  // 滚出屏幕的内容
  scrolledOffBelow: string[]
}
```

#### 3.3.2 选择模式

| 模式 | 触发方式 | 行为 |
|------|----------|------|
| char | 单击并拖拽 | 字符级选择 |
| word | 双击 | 选词，拖拽时按词扩展 |
| line | 三击 | 选行，拖拽时按行扩展 |

#### 3.3.3 滚动跟随

当 ScrollBox 自动滚动时，选择区域需要跟随内容移动：
```typescript
// 拖拽时：仅移动 anchor，focus 保持屏幕坐标
shiftAnchor(selection, -delta, viewportTop, viewportBottom)

// 释放后：移动整个选择区域
shiftSelectionForFollow(selection, -delta, viewportTop, viewportBottom)
```

### 3.4 渲染流程

#### 3.4.1 React 渲染流水线

```
React 组件树
    ↓
Reconciler (自定义)
    ├─ createInstance → createNode('ink-box'/'ink-text')
    ├─ appendChild → appendChildNode (同步 Yoga 树)
    ├─ commitUpdate → applyProp (diff 样式)
    └─ resetAfterCommit → onComputeLayout + onRender
    
DOM 树 (DOMElement)
    ↓
Yoga 布局计算
    ↓
renderNodeToOutput (DOM → Screen 缓冲区)
    ↓
LogUpdate.diff (前后帧对比)
    ↓
终端转义序列输出
```

#### 3.4.2 脏检查优化

```typescript
// 样式比较
function stylesEqual(a: Styles, b: Styles): boolean {
  if (a === b) return true
  // 浅比较所有属性
}

// 标记脏节点
function markDirty(node: DOMNode): void {
  while (current) {
    if (current.nodeName !== '#text') {
      current.dirty = true
      // 仅对带测量函数的叶子节点标记 Yoga 脏
      if (!markedYoga && 
          (current.nodeName === 'ink-text' || current.nodeName === 'ink-raw-ansi')) {
        current.yogaNode?.markDirty()
        markedYoga = true
      }
    }
    current = current.parentNode
  }
}
```

### 3.5 数据结构与算法

#### 3.5.1 DOM 节点结构

```typescript
type DOMElement = {
  nodeName: ElementNames
  attributes: Record<string, DOMNodeAttribute>
  childNodes: DOMNode[]
  textStyles?: TextStyles
  
  // Yoga 布局节点
  yogaNode?: LayoutNode
  
  // 渲染状态
  dirty: boolean
  isHidden?: boolean
  _eventHandlers?: Record<string, unknown>
  
  // 滚动状态（ScrollBox 用）
  scrollTop?: number
  pendingScrollDelta?: number
  scrollClampMin?: number
  scrollClampMax?: number
  scrollHeight?: number
  scrollViewportHeight?: number
  stickyScroll?: boolean
  scrollAnchor?: { el: DOMElement; offset: number }
  
  // 焦点管理
  focusManager?: FocusManager
  
  // 调试
  debugOwnerChain?: string[]
} & InkNode
```

#### 3.5.2 屏幕缓冲区

```typescript
type Screen = {
  width: number
  height: number
  cells: Cell[]  // width * height 扁平数组
  damage?: { x, y, width, height }  // 脏区域
}

type Cell = {
  char: number  // charPool ID
  style: number // stylePool ID
  hyperlink?: number // hyperlinkPool ID
  width: CellWidth  // 0=头单元格, 1=尾单元格, 2=普通
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件映射

| 功能 | 文件路径 | 说明 |
|------|----------|------|
| 应用根组件 | `src/ink/components/App.tsx` | 输入处理、生命周期管理 |
| 布局容器 | `src/ink/components/Box.tsx` | Flexbox 布局、事件处理 |
| 文本渲染 | `src/ink/components/Text.tsx` | 样式文本、换行策略 |
| 交互按钮 | `src/ink/components/Button.tsx` | 状态管理、事件响应 |
| 超链接 | `src/ink/components/Link.tsx` | OSC 8 超链接 |
| 滚动容器 | `src/ink/components/ScrollBox.tsx` | 命令式滚动 API |
| 备用屏幕 | `src/ink/components/AlternateScreen.tsx` | 全屏模式切换 |
| 选择排除 | `src/ink/components/NoSelect.tsx` | 文本选择控制 |
| ANSI 优化 | `src/ink/components/RawAnsi.tsx` | 预渲染内容 |
| 错误展示 | `src/ink/components/ErrorOverview.tsx` | 错误边界 UI |
| 应用上下文 | `src/ink/components/AppContext.ts` | exit 方法 |
| 输入上下文 | `src/ink/components/StdinContext.ts` | stdin/raw mode |
| 尺寸上下文 | `src/ink/components/TerminalSizeContext.tsx` | 终端尺寸 |
| 焦点上下文 | `src/ink/components/TerminalFocusContext.tsx` | 焦点状态 |
| 时钟上下文 | `src/ink/components/ClockContext.tsx` | 动画时钟 |
| 光标上下文 | `src/ink/components/CursorDeclarationContext.ts` | 光标声明 |

### 4.2 关键代码路径

#### 4.2.1 输入处理路径

```
App.tsx:332 handleReadable()
  → App.tsx:346 processInput(chunk)
    → parse-keypress.ts:parseMultipleKeypresses()
    → App.tsx:444 processKeysInBatch()
      → reconciler.ts:discreteUpdates()
        → 分发到各处理器
```

#### 4.2.2 鼠标事件路径

```
App.tsx:515 handleMouseEvent()
  ├─ 悬停检测 → ink.tsx:1265 dispatchHover()
  │             → hit-test.ts:dispatchHover()
  ├─ 点击检测 → ink.tsx:1260 dispatchClick()
  │             → hit-test.ts:dispatchClick()
  │               → events/dispatcher.ts:dispatchEvent()
  ├─ 选择更新 → selection.ts:updateSelection()/extendSelection()
  └─ 多击处理 → ink.tsx:1328 handleMultiClick()
```

#### 4.2.3 渲染路径

```
reconciler.ts:247 resetAfterCommit()
  → dom.ts: onComputeLayout()
    → ink.tsx:239 onComputeLayout (Yoga 计算)
  → dom.ts: onRender()
    → ink.tsx:420 onRender()
      → renderer.ts (渲染到 Screen)
      → render-node-to-output.ts (DOM → 缓冲区)
      → log-update.ts:render() (diff)
      → terminal.ts:writeDiffToTerminal() (输出)
```

#### 4.2.4 焦点管理路径

```
Box.tsx: autoFocus/tabIndex
  → reconciler.ts:399 finalizeInitialChildren()
    → reconciler.ts:401 commitMount()
      → focus.ts:handleAutoFocus()
        → focus.ts:focus()
          → dispatcher.ts:dispatchDiscrete() (focus/blur 事件)
```

### 4.3 依赖关系图

```
components/
├── App.tsx
│   ├── AppContext.ts
│   ├── StdinContext.ts
│   ├── TerminalFocusContext.tsx
│   ├── ClockContext.tsx
│   ├── CursorDeclarationContext.ts
│   ├── ErrorOverview.tsx
│   └── ../events/*, ../parse-keypress.js, ../terminal-querier.js
├── Box.tsx
│   ├── ../dom.js (DOMElement)
│   ├── ../events/* (ClickEvent, FocusEvent, KeyboardEvent)
│   └── ../styles.js
├── Text.tsx
│   └── ../styles.js
├── Button.tsx
│   └── Box.tsx
├── Link.tsx
│   ├── ../supports-hyperlinks.js
│   └── Text.tsx
├── ScrollBox.tsx
│   ├── ../dom.js (markDirty, scheduleRenderFrom)
│   ├── ../reconciler.js (markCommitStart)
│   └── Box.tsx
├── AlternateScreen.tsx
│   ├── ../instances.js
│   ├── ../termio/dec.js
│   └── ../useTerminalNotification.js
└── ...
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 依赖模块 | 用途 |
|----------|------|
| `src/ink/dom.ts` | DOM 节点创建、操作、脏检查 |
| `src/ink/reconciler.ts` | React 自定义 reconciler |
| `src/ink/styles.ts` | 样式类型定义和应用 |
| `src/ink/events/*` | 事件类定义和分发器 |
| `src/ink/focus.ts` | 焦点管理器 |
| `src/ink/selection.ts` | 文本选择逻辑 |
| `src/ink/parse-keypress.ts` | 终端输入解析 |
| `src/ink/termio/*` | 终端转义序列 |
| `src/ink/screen.ts` | 屏幕缓冲区管理 |
| `src/ink/renderer.ts` | 渲染流水线 |

### 5.2 外部依赖

| 包名 | 用途 |
|------|------|
| `react` | React 核心 API |
| `react-reconciler` | 自定义 reconciler 实现 |
| `type-fest` | TypeScript 工具类型（Except, Omit） |
| `code-excerpt` | 错误源代码片段提取 |
| `stack-utils` | 堆栈跟踪解析 |
| `usehooks-ts` | useEventCallback 等 hooks |

### 5.3 与 Ink 核心交互

```
┌─────────────────────────────────────────────────────────────┐
│                    Ink 类 (ink.tsx)                        │
├─────────────────────────────────────────────────────────────┤
│  • 管理 front/back 帧缓冲区                                │
│  • 协调渲染流程                                            │
│  • 提供命令式 API 给组件                                   │
│  • 处理终端 resize/SIGCONT                                 │
└─────────────────────────────────────────────────────────────┘
                            ↑↓
┌─────────────────────────────────────────────────────────────┐
│                  App 组件 (App.tsx)                        │
├─────────────────────────────────────────────────────────────┤
│  • 接收 Ink 提供的回调（dispatchClick, onSelectionDrag）   │
│  • 管理原始模式和输入解析                                  │
│  • 维护 TerminalQuerier                                    │
└─────────────────────────────────────────────────────────────┘
                            ↑↓
┌─────────────────────────────────────────────────────────────┐
│                   业务组件                                  │
├─────────────────────────────────────────────────────────────┤
│  • 通过 Context 访问全局状态                               │
│  • 通过 ref 访问 ScrollBox 命令式 API                      │
│  • 通过 useInput 处理键盘输入                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 并发与竞态条件

**风险**：`pendingScrollDelta` 和 `scrollTop` 的并发修改
```typescript
// ScrollBox.tsx:150
el.pendingScrollDelta = (el.pendingScrollDelta ?? 0) + Math.floor(dy)

// 渲染器在另一线程（实际上是事件循环）消费
```

**缓解**：使用 `queueMicrotask` 合并多个 `scrollBy` 调用

#### 6.1.2 内存泄漏

**风险**：事件监听器未正确清理
- `App.tsx` 中的 `pendingHyperlinkTimer`
- `ScrollBox.tsx` 中的 `listenersRef`

**现状**：组件卸载时通过 `useEffect` 清理或 `componentWillUnmount` 处理

#### 6.1.3 终端兼容性

**风险**：不同终端对转义序列的支持差异
- Kitty 键盘协议 vs xterm modifyOtherKeys
- OSC 8 超链接支持检测
- 鼠标追踪模式（SGR 1006）

**处理**：特性检测 + 优雅降级

### 6.2 边界情况

#### 6.2.1 输入处理边界

| 场景 | 处理 |
|------|------|
| 不完整转义序列 | 50ms/500ms 超时机制 |
| 大量输入（粘贴） | `discreteUpdates` 批量处理 |
| Bun 流异常 | try-catch + 监听器重新附加 |
| stdin 长时间静默 | 5s 超时后重新断言终端模式 |

#### 6.2.2 渲染边界

| 场景 | 处理 |
|------|------|
| 布局变化（spinner 出现） | `didLayoutShift()` 强制全帧 damage |
| 选择覆盖层 | `prevFrameContaminated` 标记 |
| 调整大小 | `resetFramesForAltScreen()` 重置缓冲区 |
| 外部 TUI 切换 | `enterAlternateScreen()`/`exitAlternateScreen()` |

#### 6.2.3 焦点边界

| 场景 | 处理 |
|------|------|
| 焦点元素被卸载 | 从栈恢复最近焦点 |
| 栈溢出 | 最大 32 个限制 |
| 无 tabbable 元素 | `moveFocus` 提前返回 |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **虚拟滚动优化**
   - 当前：`useVirtualScroll` 需要手动计算范围
   - 建议：ScrollBox 内置虚拟滚动支持，自动计算可见区域

2. **文本测量缓存**
   - 当前：每次布局重新测量文本
   - 建议：添加 LRU 缓存，缓存 (text, width) → dimensions

3. **增量 Yoga 布局**
   - 当前：每次提交后全量计算
   - 建议：利用 Yoga 的脏标记仅计算变化节点

#### 6.3.2 可维护性改进

1. **类型安全**
   - 当前：部分 `any` 类型（如 reconciler 内部句柄）
   - 建议：完善 React 19 reconciler 类型定义

2. **错误处理**
   - 当前：部分错误静默捕获
   - 建议：统一错误边界和报告机制

3. **测试覆盖**
   - 当前：复杂交互（多击、拖拽）测试困难
   - 建议：添加输入事件模拟工具

#### 6.3.3 功能扩展

1. **手势支持**
   - 当前：仅支持基本鼠标事件
   - 建议：添加滑动手势检测（用于触摸板）

2. **剪贴板集成**
   - 当前：OSC 52 复制，无粘贴支持
   - 建议：添加 bracketed-paste 处理

3. **无障碍改进**
   - 当前：基础光标声明
   - 建议：添加屏幕阅读器标注支持

#### 6.3.4 代码组织

```
建议重构：
components/
├── core/           # 核心组件（Box, Text）
├── interactive/    # 交互组件（Button, Link）
├── containers/     # 容器组件（ScrollBox, AlternateScreen）
├── utility/        # 工具组件（Spacer, Newline, NoSelect）
├── context/        # 所有 Context 定义
└── error/          # 错误处理（ErrorOverview）
```

### 6.4 监控与调试

**现有机制**：
- `CLAUDE_CODE_DEBUG_REPAINTS`：重绘调试
- `CLAUDE_CODE_COMMIT_LOG`：提交性能日志
- `debugOwnerChain`：组件归属链追踪

**建议添加**：
- 输入事件追踪
- 焦点变化日志
- 选择状态变化追踪
- Yoga 布局性能指标

---

## 7. 总结

`src/ink/components` 是 Ink 终端 UI 框架的核心组件层，提供了：

1. **完整的组件生态**：从基础布局到复杂交互组件
2. **高效的事件系统**：支持键盘、鼠标、焦点管理
3. **终端特性集成**：备用屏幕、鼠标追踪、超链接
4. **性能优化**：脏检查、批量更新、虚拟滚动支持

该目录代码质量较高，有详细的注释和合理的抽象边界。主要复杂度集中在：
- `App.tsx` 的输入处理和状态机
- `ScrollBox.tsx` 的命令式 API 和滚动优化
- 与底层终端协议的交互

理解该目录需要熟悉：
- React reconciler 原理
- 终端转义序列（ANSI/DEC/OSC）
- Yoga Flexbox 布局引擎
