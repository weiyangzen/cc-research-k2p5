# 研究文档：src/ink/hooks

> 研究范围：`src/ink/hooks` 目录下的全部源码及其直接上下文依赖（调用方、被调用方、配置、测试、脚本、文档仅限实现层面）。
> 研究时间：2026-03-31
> 执行器：kimi (k2p5)

---

## 一、场景与职责

`src/ink/hooks` 是 Ink（基于 React 的终端 UI 渲染引擎）的**公共 Hooks 层**，为上层业务组件提供声明式访问终端能力、输入事件、动画时钟、布局视口、文本选择/搜索高亮以及终端原生通知的接口。

该目录共包含 12 个源文件，导出 13 个可调用单元：

| 文件 | 导出符号 | 职责一句话 |
|------|----------|-----------|
| `use-animation-frame.ts` | `useAnimationFrame` | 基于共享时钟的同步动画帧驱动，支持视口可见性感知与自动暂停。 |
| `use-app.ts` | `useApp` | 暴露手动退出应用（unmount）的方法。 |
| `use-declared-cursor.ts` | `useDeclaredCursor` | 声明终端物理光标应停放的位置（用于 IME 内联输入与无障碍工具跟踪）。 |
| `use-input.ts` | `useInput` | 注册键盘/输入事件处理器，自动管理 raw mode 生命周期。 |
| `use-interval.ts` | `useAnimationTimer`, `useInterval` | 基于共享 Clock 的定时器（前者返回时间值，后者执行回调），避免每个 hook 单独创建 `setInterval`。 |
| `use-search-highlight.ts` | `useSearchHighlight` | 设置搜索高亮查询、扫描 DOM 子树匹配位置、管理当前高亮索引。 |
| `use-selection.ts` | `useSelection`, `useHasSelection` | 提供文本选择操作（复制、清除、移动焦点、滚动捕获）及响应式选择存在状态。 |
| `use-stdin.ts` | `useStdin` | 暴露 stdin 流及 raw mode 控制等底层能力。 |
| `use-tab-status.ts` | `useTabStatus` | 通过 OSC 21337 设置终端标签页状态指示器（彩色圆点+文字）。 |
| `use-terminal-focus.ts` | `useTerminalFocus` | 返回终端是否获得焦点（基于 DECSET 1004 focus reporting）。 |
| `use-terminal-title.ts` | `useTerminalTitle` | 通过 OSC 0 设置终端窗口/标签标题。 |
| `use-terminal-viewport.ts` | `useTerminalViewport` | 检测组件是否位于终端可视区域内（支持 ScrollBox 滚动偏移）。 |

这些 Hooks 被大量业务组件直接调用，例如：
- `useAnimationFrame` → `Spinner`、`ShimmeredInput`、`VoiceIndicator`、`AnimatedAsterisk`、`useBlink` 等；
- `useInput` → `REPL.tsx`、`PromptInput.tsx`、`ScrollKeybindingHandler.tsx`、`useKeybinding.ts` 等；
- `useSelection` / `useHasSelection` → `ScrollKeybindingHandler.tsx`、`PromptInputFooterLeftSide.tsx`；
- `useSearchHighlight` → `REPL.tsx`；
- `useTerminalTitle` / `useTabStatus` → `REPL.tsx`。

---

## 二、功能点目的

### 2.1 输入处理层（useStdin / useInput）

**目的**：让 React 组件以声明式方式消费终端输入，而不必直接监听 Node.js `stdin` 的 `data` 事件。

- `useStdin` 只是 `StdinContext` 的透传，提供 `stdin` 流、`setRawMode`、`isRawModeSupported`、`internal_eventEmitter`（内部事件总线）、`internal_querier`（终端查询器）。
- `useInput` 在此基础上做两件事：
  1. **管理 raw mode**：通过 `useLayoutEffect` 在 commit 阶段同步启用/禁用 raw mode，避免 `useEffect` 的异步调度导致终端在 cooked mode 下短暂回显按键。
  2. **注册输入监听器**：使用 `useEventCallback` 保持监听器引用稳定，确保 `stopImmediatePropagation()` 的调用顺序不受 `isActive` 切换影响；同时过滤掉 `Ctrl+C`（当 `exitOnCtrlC` 为 true 时）。

### 2.2 动画与时钟层（useAnimationFrame / useAnimationTimer / useInterval）

**目的**：将分散在组件中的 `setInterval` 收敛到单一共享时钟，降低事件循环唤醒次数，并在终端失焦或组件离屏时自动降频/暂停。

- `useAnimationFrame` 是 **keepAlive 订阅者**：只要至少有一个 keepAlive 实例可见，共享 Clock 就会以 `FRAME_INTERVAL_MS`（16ms，约 60fps）运行；终端失焦时自动降为 32ms。
- `useAnimationTimer` 与 `useInterval` 是 **非 keepAlive 订阅者**：它们自己不驱动时钟，只在时钟 tick 时按需触发更新或回调。
- `useAnimationFrame` 还组合了 `useTerminalViewport`，当组件滚动出视口时自动暂停（`intervalMs` 传 `null` 也会暂停）。

### 2.3 终端状态感知层（useTerminalFocus / useTerminalViewport）

**目的**：让组件能够响应终端级别的焦点与可见性变化，实现性能优化（如失焦降频、离屏暂停动画）。

- `useTerminalFocus` 读取 `TerminalFocusContext`，该 Context 通过 `useSyncExternalStore` 订阅全局信号 `terminal-focus-state.js`。终端通过 DECSET 1004 发送 `FOCUS_IN` / `FOCUS_OUT` 序列，由 `App.tsx` 解析后调用 `setTerminalFocused()`。
- `useTerminalViewport` 在 `useLayoutEffect` 中遍历 DOM 祖先链（Yoga 布局节点 + `scrollTop` 偏移），计算元素是否落在终端行可视区域内。它**不触发 setState**，只更新 ref，避免 layout effect 之间的级联重渲染。

### 2.4 原生光标声明层（useDeclaredCursor）

**目的**：解决终端物理光标与 Ink 渲染光标分离的问题。

Ink 默认隐藏物理光标（`HIDE_CURSOR`），但在以下场景需要将其精确停放在输入框的 caret 位置：
- **IME 预编辑文本**：终端模拟器在物理光标位置渲染 IME 候选词；
- **无障碍工具**：屏幕阅读器/放大镜跟踪物理光标。

`useDeclaredCursor` 通过 `CursorDeclarationContext` 将 `{ relativeX, relativeY, node }` 声明到 `Ink` 实例。`ink.tsx` 的 `onRender` 在每一帧结束时，根据 `nodeCache` 中该节点的绝对屏幕坐标，将物理光标移动到正确位置。

### 2.5 文本选择与搜索高亮层（useSelection / useSearchHighlight）

**目的**：在 alt-screen（全屏）模式下提供类原生终端的鼠标选择、复制、搜索高亮能力。

- `useSelection` 通过 `instances.get(process.stdout)` 获取当前 `Ink` 实例，暴露一组操作：
  - `copySelection` / `copySelectionNoClear`：调用 `ink.copySelection()`，内部通过 `setClipboard()` 走 OSC 52 / tmux load-buffer / 原生剪贴板工具（pbcopy 等）多路径写入剪贴板；
  - `moveFocus`、`shiftAnchor`、`shiftSelection`、`captureScrolledRows`：支持键盘扩展选择、滚动时保持选择锚定；
  - `setSelectionBgColor`：将选择高亮从默认的 SGR 7 反色替换为指定背景色，保证语法高亮可读性。
- `useHasSelection` 使用 `useSyncExternalStore` 提供响应式布尔状态，供 UI（如底部提示栏）根据是否有选择来显示/隐藏 copy/escape 提示。
- `useSearchHighlight` 同样通过 `Ink` 实例暴露：
  - `setQuery`：设置全局搜索词，触发下一帧对所有可见匹配项做反色高亮；
  - `scanElement`：对指定 DOM 子树执行一次离屏渲染（`ink.scanElementSubtree`），返回匹配位置数组 `MatchPosition[]`；
  - `setPositions`：设置基于位置的高亮状态（当前匹配项用黄色高亮），配合 `rowOffset` 实现滚动跟随。

### 2.6 终端通知层（useTerminalTitle / useTabStatus）

**目的**：向终端发送 OSC 序列，设置窗口标题和标签页状态指示器。

- `useTerminalTitle`：非 Windows 平台写 `OSC 0`（`ESC ] 0 ; title BEL`），Windows 回退到 `process.title`；自动用 `stripAnsi` 去除 ANSI 转义。
- `useTabStatus`：通过 `OSC 21337` 发送彩色圆点和状态文本（idle / busy / waiting），内部使用 `wrapForMultiplexer` 对 tmux/screen 做 DCS 透传包装。当前通过 `USER_TYPE === 'ant'` 做功能门控。

---

## 三、具体技术实现

### 3.1 共享 Clock 机制

**文件**：`src/ink/components/ClockContext.tsx`

```ts
export type Clock = {
  subscribe: (onChange: () => void, keepAlive: boolean) => () => void;
  now: () => number;
  setTickInterval: (ms: number) => void;
};
```

实现要点：
- `subscribers` 是一个 `Map<() => void, boolean>`，value 表示该订阅者是否为 keepAlive。
- `updateInterval()` 检查是否存在任意 `keepAlive === true` 的订阅者：
  - 有 → 启动 `setInterval(tick, currentTickIntervalMs)`；
  - 无 → 清除 interval，时钟暂停。
- `tick()` 计算 `tickTime = Date.now() - startTime`，然后遍历所有订阅者调用 `onChange()`。**同一 tick 内所有订阅者看到相同的 `tickTime`**，保证多组件动画同步。
- `ClockProvider` 自身调用 `useTerminalFocus()`，在焦点变化时通过 `clock.setTickInterval()` 切换 16ms（聚焦）与 32ms（失焦）。

### 3.2 useAnimationFrame 的节流与可见性逻辑

**文件**：`src/ink/hooks/use-animation-frame.ts`

```ts
export function useAnimationFrame(intervalMs: number | null = 16):
  [ref: (element: DOMElement | null) => void, time: number]
```

实现流程：
1. 获取 `clock`（`ClockContext`）与 `[viewportRef, { isVisible }]`（`useTerminalViewport`）。
2. `active = isVisible && intervalMs !== null`。
3. `useEffect` 中，当 `active` 为真时，订阅 Clock（`keepAlive: true`），回调内做时间差判断：
   ```ts
   if (now - lastUpdate >= intervalMs!) {
     lastUpdate = now;
     setTime(now);
   }
   ```
4. 返回 `viewportRef` 供调用方绑定到动画元素，`time` 供调用方计算帧索引（如 `Math.floor(time / 120) % FRAMES.length`）。

### 3.3 useInput 的 raw mode 与监听器稳定性

**文件**：`src/ink/hooks/use-input.ts`

实现要点：
- **raw mode 启用时机**：使用 `useLayoutEffect`（而非 `useEffect`），确保在 React commit 阶段**同步**调用 `setRawMode(true)`。这样 `render()` 返回前终端已进入 raw mode，不会出现按键回显或光标闪烁的窗口期。
- **监听器稳定性**：使用 `useEventCallback`（来自 `usehooks-ts`）包装 `handleData`。该 hook 通过内部的 `useLayoutEffect` 同步更新回调引用，因此：
  - 对外返回的函数引用稳定（不会导致 `EventEmitter` 的监听器数组重新排序）；
  - 内部始终读取最新的 `options.isActive` 和 `inputHandler` 闭包值。
- **Ctrl+C 过滤**：在 `handleData` 中，如果 `input === 'c' && key.ctrl && internal_exitOnCtrlC` 为真，则**不**调用用户传入的 `inputHandler`，由 `App.tsx` 的 `handleInput` 统一处理进程退出。

### 3.4 useDeclaredCursor 的声明竞争处理

**文件**：`src/ink/hooks/use-declared-cursor.ts`

实现要点：
- 使用两个 `useLayoutEffect`：
  1. **无依赖数组的 effect**：每次 render 都执行。如果 `active && node` 则声明；否则调用 `setCursorDeclaration(null, node)` —— 带 `node` 参数的**条件清除**，确保不会误清兄弟组件的声明。
  2. **空依赖数组的 effect**：仅在 unmount 时执行清理，同样使用条件清除。
- 这种设计解决了两个竞争场景：
  - `memo()` 化的活跃实例未重新渲染，而当前实例变为 inactive；
  - 焦点在同级列表项之间移动（sibling handoff），inactive 项的 effect 执行顺序可能晚于 active 项的 set。

### 3.5 useTerminalViewport 的滚动容器感知

**文件**：`src/ink/hooks/use-terminal-viewport.ts`

实现要点：
- 在 `useLayoutEffect` 中（无依赖数组，每次 render 执行），从元素出发向上遍历 `parentNode` 链：
  - 累加 `yogaNode.getComputedTop()` 得到 `absoluteTop`；
  - 如果父节点有 `scrollTop`（由 `ScrollBox` 设置），则减去该偏移。
- 计算视口范围：
  ```ts
  const cursorRestoreScroll = screenHeight > rows ? 1 : 0;
  const viewportY = Math.max(0, screenHeight - rows) + cursorRestoreScroll;
  const viewportBottom = viewportY + rows;
  const visible = bottom > viewportY && absoluteTop < viewportBottom;
  ```
- `cursorRestoreScroll` 的存在是为了与 `log-update.ts` 的 `scrollbackRows = viewportY + 1` 行为保持一致，避免边界元素被判定为可见但随后被当作 scrollback 处理导致闪烁。

### 3.6 useSelection 的 Ink 实例查找与 no-op 回退

**文件**：`src/ink/hooks/use-selection.ts`

实现要点：
- 通过 `instances.get(process.stdout)` 获取当前进程的 `Ink` 实例。`useContext(StdinContext)` 的调用只是为了**满足 React Hook 规则**（确保 hook 在 App 子树中调用），其实际值未被使用。
- 如果 `ink` 不存在（例如在非 Ink 环境中调用），返回一组 no-op 函数，避免调用方崩溃。
- `useMemo` 包裹返回对象，使调用方可以安全地将其放入依赖数组。
- `useHasSelection` 使用 `useSyncExternalStore` 订阅 `ink.subscribeToSelectionChange`，实现跨 React 更新的同步响应。

### 3.7 useSearchHighlight 的扫描与位置高亮

**文件**：`src/ink/hooks/use-search-highlight.ts`

实现要点：
- 同样通过 `instances.get(process.stdout)` 获取 `Ink` 实例。
- `scanElement` 调用 `ink.scanElementSubtree(el)`，其内部实现（`ink.tsx`）会：
  1. 获取元素的 Yoga 宽高；
  2. 创建临时 `Screen` 和 `Output`；
  3. 调用 `renderNodeToOutput(el, output, { offsetX: -elLeft, offsetY: -elTop })` 将子树渲染到以 `(0,0)` 为原点的缓冲区；
  4. 调用 `scanPositions(rendered, query)` 扫描匹配位置；
  5. 调用 `dom.markDirty(el)` 标记该子树脏，防止临时渲染污染 `nodeCache` 导致下一帧主渲染的 blit 坐标错误。
- `setPositions` 将 `MatchPosition[]` + `rowOffset` + `currentIdx` 传给 Ink，由 `onRender` 每帧在 `applySearchHighlight` 之后叠加黄色高亮。

### 3.8 useTabStatus 的 OSC 21337 与清除逻辑

**文件**：`src/ink/hooks/use-tab-status.ts`

实现要点：
- 预设三种状态的颜色与文本（idle / busy / waiting）。
- `useEffect` 中检测 `kind` 从非 null 变为 null 的转换：如果之前设置过状态，则写入 `CLEAR_TAB_STATUS` 清除旧指示器，避免用户中途关闭功能后标签页仍残留圆点。
- 输出通过 `wrapForMultiplexer()` 包装，确保在 tmux/screen 中也能透传到外层终端。

---

## 四、关键代码路径与文件引用

### 4.1 Hooks 目录结构

```
src/ink/hooks/
├── use-animation-frame.ts    # useAnimationFrame
├── use-app.ts                  # useApp
├── use-declared-cursor.ts      # useDeclaredCursor
├── use-input.ts                # useInput
├── use-interval.ts             # useAnimationTimer, useInterval
├── use-search-highlight.ts     # useSearchHighlight
├── use-selection.ts            # useSelection, useHasSelection
├── use-stdin.ts                # useStdin
├── use-tab-status.ts           # useTabStatus
├── use-terminal-focus.ts       # useTerminalFocus
├── use-terminal-title.ts       # useTerminalTitle
└── use-terminal-viewport.ts    # useTerminalViewport
```

### 4.2 核心依赖文件

| 依赖文件 | 与 hooks 的关系 |
|----------|----------------|
| `src/ink/components/App.tsx` | 提供 `StdinContext`、`AppContext`、`TerminalSizeContext`、`TerminalFocusProvider`、`ClockProvider`、`CursorDeclarationContext` 的顶层 Provider；处理 stdin 读取、按键解析、鼠标事件、raw mode 引用计数。 |
| `src/ink/components/StdinContext.ts` | `useStdin` 直接消费；`useInput` 从中取 `setRawMode`、`internal_eventEmitter`、`internal_exitOnCtrlC`。 |
| `src/ink/components/ClockContext.tsx` | `useAnimationFrame`、`useAnimationTimer`、`useInterval` 消费；实现共享 Clock 与 keepAlive 机制。 |
| `src/ink/components/TerminalFocusContext.tsx` | `useTerminalFocus` 消费；通过 `useSyncExternalStore` 订阅 `terminal-focus-state.js`。 |
| `src/ink/components/TerminalSizeContext.tsx` | `useTerminalViewport` 消费；提供 `columns` / `rows`。 |
| `src/ink/components/CursorDeclarationContext.ts` | `useDeclaredCursor` 消费；类型定义 `CursorDeclarationSetter`。 |
| `src/ink/terminal-focus-state.ts` | 全局信号源，DECSET 1004 事件最终落到这里。 |
| `src/ink/ink.tsx` | Ink 核心类；处理 `cursorDeclaration` 的物理光标定位、`selection` 状态管理、`searchHighlightQuery` / `searchPositions` 的每帧渲染、剪贴板复制。 |
| `src/ink/selection.ts` | 选择状态的数据结构与操作函数（`createSelectionState`、`startSelection`、`clearSelection`、`shiftAnchor` 等）。 |
| `src/ink/render-to-screen.ts` | 提供 `MatchPosition` 类型与 `scanPositions` 函数；`renderToScreen` 用于搜索的离屏渲染。 |
| `src/ink/termio/osc.ts` | OSC 序列生成器；`useTerminalTitle` 与 `useTabStatus` 依赖其 `osc()`、`wrapForMultiplexer()`、`tabStatus()`、`CLEAR_TAB_STATUS`。 |
| `src/ink/useTerminalNotification.ts` | 提供 `TerminalWriteContext`；`useTerminalTitle` 与 `useTabStatus` 通过它获取原始写入函数。 |
| `src/ink/instances.ts` | `Map<NodeJS.WriteStream, Ink>`；`useSelection` 与 `useSearchHighlight` 通过 `process.stdout` 查找实例。 |
| `src/ink/constants.ts` | 定义 `FRAME_INTERVAL_MS = 16`。 |
| `src/ink/events/emitter.ts` | 自定义 `EventEmitter`，支持 `stopImmediatePropagation()`；`useInput` 的 `internal_eventEmitter` 即此类型。 |

### 4.3 关键调用链示例

#### 4.3.1 按键输入流

```
stdin 'readable' event
  → App.tsx handleReadable()
    → App.tsx processInput()
      → parseMultipleKeypresses()
      → processKeysInBatch()
        → App.tsx handleInput() (Ctrl+C 退出)
        → EventEmitter.emit('input', InputEvent)
          → useInput 的 handleData (useEventCallback)
            → 用户传入的 inputHandler(input, key, event)
```

#### 4.3.2 动画帧流

```
ClockContext.tsx setInterval(tick, 16ms)
  → tick()
    → 遍历 subscribers (Map)
      → useAnimationFrame 的 onChange()
        → 若时间差 >= intervalMs，则 setTime(now)
          → 组件重渲染，计算 frame index
```

#### 4.3.3 物理光标定位流

```
TextInput / BaseTextInput 调用 useDeclaredCursor({ line, column, active })
  → useLayoutEffect 声明 { relativeX, relativeY, node }
    → CursorDeclarationContext.Provider value = App.tsx props.onCursorDeclaration
      → ink.tsx 在构造时传入 onCursorDeclaration = (decl) => this.cursorDeclaration = decl
        → ink.tsx onRender()
          → nodeCache.get(decl.node) 获取绝对屏幕坐标 rect
            → 生成 cursorPosition(row, col) 或 cursorMove(dx, dy)
              → 写入终端 stdout
```

#### 4.3.4 搜索高亮流

```
REPL.tsx 调用 useSearchHighlight()
  → setQuery(query) → ink.setSearchHighlight(query) → scheduleRender()
  → scanElement(el) → ink.scanElementSubtree(el)
    → 创建临时 Screen → renderNodeToOutput(el, output, offset) → scanPositions(rendered, query)
      → 返回 MatchPosition[]
  → setPositions({ positions, rowOffset, currentIdx }) → ink.setSearchPositions(state) → scheduleRender()
    → ink.tsx onRender()
      → applySearchHighlight(frame.screen, query, stylePool)  // 反色所有匹配
      → applyPositionedHighlight(frame.screen, stylePool, positions, rowOffset, currentIdx)  // 黄色当前匹配
```

#### 4.3.5 文本选择复制流

```
鼠标释放 / 键盘复制触发
  → ScrollKeybindingHandler.tsx 调用 useSelection().copySelection()
    → ink.copySelection()
      → getSelectedText(selection, frontFrame.screen)
      → setClipboard(text) 异步执行
        → 本地：pbcopy / wl-copy / xclip / xsel / clip.exe
        → tmux：tmux load-buffer -w -
        → 回写 stdout：OSC 52 序列（raw 或 DCS 透传）
      → clearSelection(selection) + notifySelectionChange()
```

---

## 五、依赖与外部交互

### 5.1 React 内部机制依赖

- **`useLayoutEffect` 的同步性**：`useInput` 和 `useDeclaredCursor` 都依赖 `useLayoutEffect` 在 commit 阶段同步执行，以保证 raw mode 和光标声明在下一帧渲染前生效。
- **`useSyncExternalStore`**：`useHasSelection` 和 `TerminalFocusProvider` 使用此 API 将外部可变状态（`selectionListeners`、`terminal-focus-state`）桥接到 React。
- **`useEventCallback`**：`useInput` 依赖 `usehooks-ts` 的该 hook 保持监听器引用稳定，避免 `EventEmitter` 监听器重新排序。
- **React Compiler 标记**：`ClockContext.tsx` 和 `TerminalFocusContext.tsx` 源码顶部带有 `import { c as _c } from "react/compiler-runtime"`，说明这些文件已经过 React Compiler（或类似编译器）处理，包含自动记忆化逻辑。

### 5.2 终端协议与序列依赖

- **DECSET 1004**（Focus Reporting）：`App.tsx` 在启用 raw mode 时发送 `EFE`（enable focus event），在禁用时发送 `DFE`。终端回复 `FOCUS_IN` / `FOCUS_OUT` 序列，由 `parse-keypress.js` 解析后传入 `processKeysInBatch`。
- **OSC 0**（Set Title）：`useTerminalTitle` 在非 Windows 平台使用。
- **OSC 21337**（Tab Status）：`useTabStatus` 使用，当前受 `USER_TYPE === 'ant'` 门控。
- **OSC 52**（Clipboard）：`ink.tsx` 的 `copySelectionNoClear` 通过 `setClipboard()` 发送，支持 DCS 透传（tmux/screen）。
- **Kitty Keyboard Protocol / modifyOtherKeys**：`App.tsx` 在 raw mode 启用时发送 `CSI >1u` 和 `CSI >4;2m`，禁用时发送对应的 disable 序列。

### 5.3 与上层业务代码的交互边界

- **公共 API 导出**：`src/ink.ts` 将这些 hooks 作为 Ink 的公共 API 重新导出（如 `export { useAnimationFrame } from './ink/hooks/use-animation-frame.js'`）。上层业务代码通常直接从 `ink` 包（或内部路径）导入。
- **非 Ink 环境的安全回退**：`useSelection` 和 `useSearchHighlight` 在找不到 `Ink` 实例时返回 no-op 函数，而不是抛出错误。这使得在测试环境或静态渲染中调用更安全。

### 5.4 与 Yoga 布局引擎的交互

- `useTerminalViewport` 直接读取 `element.yogaNode.getComputedTop()`、`getComputedHeight()`，并遍历 `parentNode` 链。这意味着它**强依赖** Yoga 节点在 layout 阶段已计算完成。`App.tsx` 的 `onComputeLayout` 在 React commit 阶段调用 Yoga 的 `calculateLayout`，因此 `useLayoutEffect` 能读到最新值。

---

## 六、风险、边界与改进建议

### 6.1 已知风险与边界

#### 6.1.1 `useAnimationFrame` 的 keepAlive 累积风险

- **风险**：如果调用方忘记在组件卸载或不可见时传入 `null`，该订阅者会持续作为 keepAlive 存在，导致共享 Clock 永不暂停。
- **边界**：`useAnimationFrame` 自身通过 `useTerminalViewport` 的 `isVisible` 做了部分防护，但如果元素本身不在任何 ScrollBox 内且始终可见，则完全依赖调用方传入 `null`。

#### 6.1.2 `useInput` 的 `isActive` 切换与监听器顺序

- **风险**：虽然 `useEventCallback` 保持了监听器引用稳定，但 `isActive === false` 时 `handleData` 直接 return。如果多个 `useInput` 实例交替激活/失活，事件总线中的顺序是固定的（按挂载顺序），这通常是预期行为，但在复杂嵌套中可能出现“后挂载的监听器先响应”的需求无法满足。
- **边界**：`stopImmediatePropagation()` 可以阻止后续监听器，但无法重新排序。

#### 6.1.3 `useDeclaredCursor` 的 nodeCache 缺失

- **风险**：如果声明的节点在下一帧由于条件渲染被移除，`nodeCache.get(decl.node)` 返回 `undefined`，`ink.tsx` 将不会移动物理光标。这在输入框快速挂载/卸载时可能导致光标停留在旧位置一帧。
- **边界**：`ink.tsx` 在 `target === null && parked !== null` 时会将光标移回 `frame.cursor`，因此长期不会错位，但瞬态可能有一帧残留。

#### 6.1.4 `useSelection` / `useSearchHighlight` 的 stdout 单例假设

- **风险**：这两个 hook 通过 `instances.get(process.stdout)` 查找 `Ink` 实例。如果未来一个进程内存在多个 Ink 实例（不同的 stdout），该查找会返回错误的实例或 `undefined`。
- **边界**：当前 Claude Code 架构中，一个进程只有一个 Ink 实例，因此该假设成立。

#### 6.1.5 `useTerminalViewport` 的 scrollTop 依赖约定

- **风险**：`useTerminalViewport` 假设只有 ScrollBox 会在 DOM 节点上设置 `scrollTop`。如果其他组件也设置该属性，计算会出错。
- **边界**：目前 `scrollTop` 的使用是内部约定，未在类型层面强制约束。

#### 6.1.6 `useTabStatus` 的功能门控

- **风险**：`supportsTabStatus()` 硬编码检查 `process.env.USER_TYPE === 'ant'`。如果该功能要对外发布，需要移除或替换门控逻辑。
- **边界**：不支持的终端会静默丢弃 OSC 21337，因此即使无条件发送也不会造成可见错误。

### 6.2 改进建议

#### 6.2.1 为 `useSelection` / `useSearchHighlight` 引入 Context 绑定

- **建议**：与其通过全局 `instances.get(process.stdout)` 查找，不如让 `Ink` 实例通过一个新的 `InkInstanceContext` 提供。这样可以在多实例场景下正确工作，也更符合 React 的依赖注入模式。
- **收益**：消除单例假设，提升可测试性。

#### 6.2.2 统一 `scrollTop` 的类型约束

- **建议**：在 `DOMElement` 类型定义中显式声明 `scrollTop?: number`，并添加注释说明只有 ScrollBox 及其等效滚动容器应设置此属性。
- **收益**：降低误用风险，增强代码可读性。

#### 6.2.3 `useAnimationFrame` 增加开发模式断言

- **建议**：在开发模式下，如果 `useAnimationFrame` 被调用且 `intervalMs !== null`，但组件挂载后超过 N 秒始终未绑定 ref（`viewportRef` 从未被调用），可以在控制台发出警告，提示调用方可能忘记将 ref 附加到 DOM 元素。
- **收益**：帮助开发者快速定位动画未暂停导致的性能问题。

#### 6.2.4 `useInput` 暴露优先级/分组能力

- **建议**：如果未来需要更复杂的输入处理优先级（如模态框覆盖全局快捷键），可以考虑在 `useInput` 的 `Options` 中增加 `priority` 或 `group` 字段，由 `EventEmitter` 或一个中间调度器实现分层消费。
- **收益**：支持更复杂的交互模式，而不需要每个调用方手动维护 `isActive` 状态。

#### 6.2.5 将 `useTabStatus` 的门控外化为配置

- **建议**：将 `supportsTabStatus()` 的判断从硬编码环境变量改为读取 `options` 或 `process.env` 中的显式功能开关（如 `CLAUDE_CODE_TAB_STATUS`），便于渐进式发布和 A/B 测试。
- **收益**：减少对外部环境变量 `USER_TYPE` 的隐式依赖。

---

## 七、附录：类型与接口速查

### 7.1 `CursorDeclaration`

```ts
export type CursorDeclaration = {
  readonly relativeX: number;
  readonly relativeY: number;
  readonly node: DOMElement;
};
```

### 7.2 `CursorDeclarationSetter`

```ts
export type CursorDeclarationSetter = (
  declaration: CursorDeclaration | null,
  clearIfNode?: DOMElement | null,
) => void;
```

### 7.3 `MatchPosition`

```ts
export type MatchPosition = {
  row: number;
  col: number;
  len: number;
};
```

### 7.4 `SelectionState`（节选）

```ts
export type SelectionState = {
  anchor: Point | null;
  focus: Point | null;
  isDragging: boolean;
  anchorSpan: { lo: Point; hi: Point; kind: 'word' | 'line' } | null;
  scrolledOffAbove: string[];
  scrolledOffBelow: string[];
  scrolledOffAboveSW: boolean[];
  scrolledOffBelowSW: boolean[];
  virtualAnchorRow?: number;
  virtualFocusRow?: number;
  lastPressHadAlt: boolean;
};
```

### 7.5 `TabStatusKind`

```ts
export type TabStatusKind = 'idle' | 'busy' | 'waiting';
```

---

*文档结束*
