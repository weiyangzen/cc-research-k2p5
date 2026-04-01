# FullscreenLayout.tsx 深度研究文档

> 研究对象：`src/components/FullscreenLayout.tsx`  
> 执行器：kimi (k2p5)  
> 生成时间：2026-04-01

---

## 一、场景与职责

`FullscreenLayout.tsx` 是 Claude Code REPL 的**核心布局 orchestrator**，专门负责区分并管理两种终端渲染模式：

1. **Fullscreen（alt-screen）模式**：启用时，整个应用进入终端的 alternate screen buffer（`\x1b[?1049h`），通过自定义的 `ScrollBox` 实现虚拟滚动、sticky 底部输入区、悬浮 pill、modal 对话框等现代 TUI 体验。
2. **非 Fullscreen（main-screen）模式**：回退到传统的行式顺序渲染，依赖终端原生 scrollback，保持与旧版行为兼容。

该组件不仅是布局容器，还承担了以下跨模块职责：
- **未读消息分隔线（unseen divider）管理**：追踪用户 scroll-away 时的消息基线，计算并渲染 "N new messages" 分隔线与跳转 pill。
- **Sticky Prompt Header**：当用户向上滚动历史记录时，在视口顶部固定显示当前对话轮次的用户提示，提供上下文锚点。
- **Modal / Overlay 层级管理**：为 slash-command 对话框提供绝对定位的 bottom-anchored pane，并通过 `ModalContext` 向内部组件传递可用尺寸。
- **Prompt Overlay Portal**：通过 `PromptOverlayProvider` 将 suggestion / dialog 内容从被 `overflowY:hidden` 裁剪的 bottom slot 中"逃逸"出来。
- **Hyperlink 点击处理**：在 fullscreen 模式下注册 Ink 实例的 `onHyperlinkClick`，支持 OSC 8 hyperlink 的浏览器/文件打开。

---

## 二、功能点目的

### 2.1 FullscreenLayout 组件

| 功能 | 目的 |
|------|------|
| `scrollable` slot | 放入消息列表、工具输出等需要滚动的内容。fullscreen 模式下被包裹在 `ScrollBox` 中；非 fullscreen 模式下顺序渲染。 |
| `bottom` slot | 固定底部的内容（输入框、spinner、权限请求选项）。通过 flexbox `flexShrink:0` 保证不被挤压。 |
| `overlay` slot | 渲染在 ScrollBox 内部、消息之后的覆盖层（如 `PermissionRequest`），用户可滚动查看上下文。 |
| `bottomFloat` slot | 绝对定位在 ScrollBox 右下角、悬浮于滚动内容之上的元素。专用于 `CompanionFloatingBubble`（buddy 语音气泡）。 |
| `modal` slot | 绝对定位的底部 pane，用于 slash-command 对话框（如 `/theme`、`/status`）。提供 `ModalContext` 使内部 `Pane`/`Dialog` 跳过自身边框。 |

### 2.2 useUnseenDivider Hook

管理"未读消息分隔线"的完整生命周期：
- **首次 scroll-away 时 snapshot**：记录当时的 `messageCount` 作为 `dividerIndex`，并记录 `scrollHeight` 作为 `dividerYRef`。
- **repin 时清除**：用户提交新消息或显式滚动到底部时，清除 divider。
- **无限滚动 prepend 时偏移**：`shiftDivider` 在 lazy-load 历史消息时调整 divider 的 index 和 y 坐标。
- **竞态保护**：`onRepin` 只清 state（`dividerIndex`），不清 ref（`dividerYRef`），真正的 ref 清除延迟到 `useEffect` 中执行，防止同 batch 的 wheel 事件因看到 `null` 而重新 snapshot。

### 2.3 computeUnseenDivider / countUnseenAssistantTurns

- `countUnseenAssistantTurns`：从 `dividerIndex` 开始向后遍历，统计**真正的 assistant turn**数量。会跳过 `progress` 消息和纯 `tool_use` 无可见文本的 assistant 条目。
- `computeUnseenDivider`：构建 `UnseenDivider` 对象，包含 `firstUnseenUuid`（用于 Messages.tsx 定位渲染位置）和 `count`（pill 显示数量）。`count` 下限为 1，确保即使在 tool-call 序列中无 assistant 文本时，pill 也会从 "Jump to bottom" 变为 "1 new message"。

### 2.4 ScrollChromeContext

为 `VirtualMessageList` 内部的 `StickyTracker` 提供反向写入通道：
- `StickyTracker` 订阅滚动事件，计算当前 viewport 上方最后一个用户提示，通过 `setStickyPrompt` 更新 header。
- 使用 Context 而非 callback prop 是为了避免将回调从 `VirtualMessageList` → `Messages` → `REPL` → `FullscreenLayout` 层层传递。

---

## 三、具体技术实现

### 3.1 编译产物特征

该文件是 **React Compiler（React 19 Memo Compiler）** 的编译产物。代码中大量出现：
```js
import { c as _c } from "react/compiler-runtime";
const $ = _c(47);
```
`_c(n)` 返回一个长度为 `n` 的 memo cache 数组（`$`），组件通过比较依赖项是否变化来决定是否复用缓存的 JSX 节点。这解释了代码中大量 `if ($[0] === Symbol.for("react.memo_cache_sentinel"))` 或 `if ($[7] !== headerPrompt)` 的模式。

### 3.2 pillVisible 的零 REPL re-render 设计

FullscreenLayout 使用 `useSyncExternalStore` 直接订阅 `ScrollBoxHandle`：
```js
const subscribe = useMemo(() => listener => scrollRef?.current?.subscribe(listener) ?? _temp, [scrollRef]);
const pillVisible = useSyncExternalStore(subscribe, () => {
  const s = scrollRef?.current;
  const dividerY = dividerYRef?.current;
  if (!s || dividerY == null) return false;
  return s.getScrollTop() + s.getPendingDelta() + s.getViewportHeight() < dividerY;
});
```
- **subscribe** 注册到 ScrollBox 的监听器集合。
- **snapshot** 在每次滚动事件时同步计算：viewport bottom 是否还未到达 `dividerY`。
- 结果：`pillVisible` 的更新只触发 **FullscreenLayout 自身的 re-render**，不会向上冒泡到 REPL。这是该文件最核心的性能设计之一。

### 3.3 Modal Pane 的尺寸计算

```js
<ModalContext value={{
  rows: terminalRows - MODAL_TRANSCRIPT_PEEK - 1,
  columns: columns - 4,
  scrollRef: modalScrollRef ?? null
}}>
```
- `MODAL_TRANSCRIPT_PEEK = 2`：modal 上方始终保留 2 行 transcript 上下文，让用户知道自己在哪。
- `columns - 4`：左右各留 2 列 padding（`paddingX={2}`）。
- `modalScrollRef`：供 Tabs 等内部组件挂载自己的 ScrollBox，与外层键盘滚动解耦。

### 3.4 Hyperlink 点击的全局注册

```js
useLayoutEffect(() => {
  if (!isFullscreenEnvEnabled()) return;
  const ink = instances.get(process.stdout);
  if (!ink) return;
  ink.onHyperlinkClick = (url) => { /* openBrowser / openPath */ };
  return () => { ink.onHyperlinkClick = undefined; };
}, []);
```
- 仅在 fullscreen 模式下生效（main-screen 的 hyperlink 由其他机制处理）。
- 通过 `instances`（Ink 内部单例 map）获取当前 stdout 对应的 Ink 实例，直接赋值事件处理器。

### 3.5 SuggestionsOverlay / DialogOverlay 的 Clip Escape

FullscreenLayout 的 `bottom` slot 被包裹在：
```js
<Box flexDirection="column" flexShrink={0} width="100%" maxHeight="50%">
  ...
  <Box flexDirection="column" width="100%" flexGrow={1} overflowY="hidden">
    {bottom}
  </Box>
</Box>
```
`overflowY:hidden` 是 load-bearing 的（防止 tall paste 压扁 ScrollBox），但它也会裁剪 suggestion 列表。
解决方案：
- `PromptInputFooter` 通过 `useSetPromptOverlay` 将 suggestion 数据写入 `PromptOverlayContext`。
- `FullscreenLayout` 在 `bottom` slot **之外**读取该 context，渲染 `SuggestionsOverlay` 和 `DialogOverlay`：
  ```js
  <Box position="absolute" bottom="100%" left={0} right={0} ...>
  ```
- 这样 suggestion 列表向上展开时不会被 `overflowY:hidden` 裁剪。

### 3.6 StickyPromptHeader 的固定高度策略

Header 高度被硬编码为 `height={1}`，并使用 `wrap="truncate-end"`：
- 如果允许自动换行（variable height），header 高度在切换 sticky prompt 时会变化，导致 ScrollBox 的可用高度变化。
- 在 DECSTBM（alt-screen）环境下，ScrollBox 高度变化会使内容整体上下跳动 1 行，即使用户没有滚动。
- 固定高度消除了这种 layout shift。

---

## 四、关键代码路径与文件引用

### 4.1 调用方（谁在使用 FullscreenLayout）

| 文件 | 使用方式 |
|------|----------|
| `src/screens/REPL.tsx` | **唯一调用方**。在 prompt 模式和 transcript 模式（virtual-scroll 分支）各渲染一次 `FullscreenLayout`。传递 `scrollRef`、`dividerYRef`、`unseenDivider`、`modal`、`bottomFloat`、`overlay`、`bottom` 等所有 slot。 |

### 4.2 被调用方 / 依赖（FullscreenLayout 使用了谁）

| 文件 | 用途 |
|------|------|
| `src/ink/components/ScrollBox.tsx` | 核心依赖。`ScrollBoxHandle` 提供 imperative scroll API 和订阅机制。 |
| `src/context/modalContext.tsx` | 提供 `ModalContext`。FullscreenLayout 在渲染 `modal` slot 时注入尺寸上下文。 |
| `src/context/promptOverlayContext.tsx` | 提供 `PromptOverlayProvider` 和读取 hook。FullscreenLayout 包裹整个布局以捕获 overlay 数据。 |
| `src/utils/fullscreen.ts` | `isFullscreenEnvEnabled()` 决定走 fullscreen 分支还是 fallback 分支。 |
| `src/hooks/useTerminalSize.ts` | 获取 `rows` / `columns`，用于 modal 尺寸计算。 |
| `src/ink/instances.ts` | 获取当前 Ink 实例以注册 hyperlink 点击。 |
| `src/utils/browser.ts` | `openBrowser(url)` / `openPath(path)` 供 hyperlink 处理器调用。 |
| `src/components/PromptInput/PromptInputFooterSuggestions.tsx` | 渲染 suggestion overlay 的内容。 |

### 4.3 与 FullscreenLayout 协同的下游组件

| 文件 | 协同关系 |
|------|----------|
| `src/components/Messages.tsx` | 接收 `unseenDivider` 并在 `dividerBeforeIndex` 处渲染分隔线；接收 `scrollRef` 以启用 virtual scroll。 |
| `src/components/VirtualMessageList.tsx` | 消费 `ScrollChromeContext` 的 `setStickyPrompt`，实现 sticky header 逻辑。 |
| `src/buddy/CompanionSprite.tsx` | `CompanionFloatingBubble` 被放入 `bottomFloat` slot，在 fullscreen 下悬浮显示。 |
| `src/components/permissions/ExitPlanModePermissionRequest.tsx` | 通过 `setStickyFooter` 将选项 UI 注入 REPL 的 `permissionStickyFooter`，最终进入 FullscreenLayout 的 `bottom` slot。 |
| `src/components/ScrollKeybindingHandler.tsx` | 驱动 scrollRef 的 scrollTo/scrollBy，触发 FullscreenLayout 中 pill/sticky 的状态变化。 |

---

## 五、依赖与外部交互

### 5.1 环境变量依赖

FullscreenLayout 本身不直接读取 env，但其行为被 `src/utils/fullscreen.ts` 控制：
- `CLAUDE_CODE_NO_FLICKER`：显式 falsy 关闭 fullscreen；显式 truthy 开启。
- `USER_TYPE === 'ant'`：默认开启 fullscreen（ants 内测）。
- `TMUX` + `TERM_PROGRAM`：自动检测 `tmux -CC`（iTerm2 integration mode），检测到则禁用 fullscreen（因为 alt-screen + mouse tracking 在该模式下会损坏终端状态）。

### 5.2 Ink 渲染器层面的耦合

FullscreenLayout 的多个视觉元素（`NewMessagesPill`、`SuggestionsOverlay`、`DialogOverlay`、`bottomFloat`）都使用 `position="absolute"`。
这些绝对定位元素与 `ScrollBox` 的 DECSTBM 滚动区域共存，会产生 **scroll smear**（滚动时绝对定位元素的像素被物理终端滚动带走）。
修复点在 Ink 渲染器内部：
- `src/ink/render-node-to-output.ts` 中的 `absoluteRectsPrev` 第三遍修复逻辑（PR #23939）。
- `src/ink/ink.tsx` 中的 `onRender` 处理 selection/highlight 的 follow-scroll 位移。

### 5.3 数据流图（简化）

```
REPL.tsx
  │─ useUnseenDivider(messages.length)
  │     → dividerIndex, dividerYRef, onScrollAway, onRepin, jumpToNew
  │─ computeUnseenDivider(messages, dividerIndex)
  │     → unseenDivider
  │
  ▼
FullscreenLayout
  │─ scrollRef (ScrollBoxHandle)
  │─ dividerYRef (用于 pillVisible 的 useSyncExternalStore)
  │─ unseenDivider?.count (用于 NewMessagesPill 文本)
  │─ onPillClick → jumpToNew(scrollRef.current)
  │
  ├─ ScrollChromeContext.Provider
  │     ▼
  │   VirtualMessageList (inside Messages.tsx)
  │     → StickyTracker → setStickyPrompt
  │
  ├─ ScrollBox (scrollable)
  │     ▼
  │   Messages → dividerBeforeIndex 渲染 unseen-divider
  │
  ├─ ModalContext.Provider (modal slot)
  │     ▼
  │   Tabs / Pane / Dialog 获取裁剪后的可用尺寸
  │
  └─ PromptOverlayProvider (包裹整个布局)
        ▼
      PromptInputFooter → useSetPromptOverlay(suggestions)
        ▼
      FullscreenLayout 读取并渲染 SuggestionsOverlay
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

1. **React Compiler 产物的可维护性**
   - 代码是编译后的 memo cache 机器码风格，人工阅读和修改门槛极高。任何手改都极易破坏 cache 一致性，导致 silent bailout 或 stale JSX。
   - **建议**：若需修改，优先在源码（假设存在未编译的 `.tsx` 源文件）中修改后重新编译；或确保修改严格遵循 `$[n]` 依赖比较模式。

2. **`useSyncExternalStore` 的 tearing 风险**
   - `pillVisible` 的 snapshot 函数读取 `scrollRef.current`（可变 ref）和 `dividerYRef.current`。虽然 scroll 事件是同步触发的，但在并发渲染（React 18+）下，如果 render 被中断并恢复，snapshot 值可能与实际 DOM 状态不一致。
   - **现状缓解**：Ink 的渲染是单线程、同步的 microtask 调度，实际遇到 tearing 的概率极低。

3. **hyperlink 点击的全局副作用**
   - `useLayoutEffect` 直接修改 `ink.onHyperlinkClick`。如果未来出现多个 Ink 实例或嵌套 FullscreenLayout，后挂载的会覆盖先挂载的处理器。
   - **建议**：考虑将 hyperlink 处理逻辑上提到 App 级别，或通过事件委托/队列避免覆盖。

4. **modal 尺寸与终端 resize 的竞态**
   - `modal` pane 的 `rows` / `columns` 来自 `useTerminalSize()`。终端 resize 时，React 会先 re-render FullscreenLayout，再重新计算 Yoga layout。如果 modal 内部组件（如 Select）在 layout 更新前就用旧尺寸裁剪选项列表，可能出现 1 帧的 overflow。
   - **现状缓解**：`useModalOrTerminalSize` 在 consumer 侧做了 fallback，但无法完全消除 race。

5. **`bottomFloat` 与 selection 的交互**
   - `bottomFloat`（companion bubble）是绝对定位在 ScrollBox 区域右下角。用户用鼠标选择文本时，如果起点在 bubble 下方，Ink 的 hit-test 可能将事件 dispatch 到 bubble 上而非 ScrollBox 内容。
   - **现状**：bubble 有生命周期（10s 后自动消失），且用户可通过滚动 dismiss，影响有限。

### 6.2 边界情况

| 边界 | 处理逻辑 |
|------|----------|
| 空会话/短会话 scroll-away | `onScrollAway` 中检查 `scrollTop + pendingDelta >= maxScrollHeight`，若已在底部则直接 return，防止空会话也显示 pill。 |
| 连续多次 scroll-away | `dividerYRef.current === null` 守卫确保只在第一次 snapshot，后续 wheel 事件为 no-op。 |
| `/clear` 或 rewind 后消息数下降 | `useEffect` 中检查 `messageCount < dividerIndex`，自动清除 divider。 |
| 非 fullscreen 模式 | 所有复杂逻辑短路，直接返回 `<>{scrollable}{bottom}{overlay}{modal}</>`。 |
| 无 hyperlink 的 Ink 实例 | `instances.get(process.stdout)` 可能返回 undefined，代码已做防御。 |

### 6.3 改进建议

1. **将编译产物还原为可维护源码**
   - 当前文件是 React Compiler 输出，建议仓库中保留原始 `.tsx` 源码，并将编译作为构建步骤。这能显著降低后续迭代成本。

2. **提取 hyperlink 处理器**
   - `FullscreenLayout` 作为布局组件不应该负责全局 hyperlink 交互。建议将 `onHyperlinkClick` 的注册逻辑迁移到 `App.tsx` 或专门的 `HyperlinkManager` 中。

3. **统一 bottomFloat 的 z-index/事件处理**
   - 如果未来需要更多 `bottomFloat` 元素（如 toast、tooltip），当前硬编码的 `position="absolute" bottom={0} right={0}` 可能产生重叠和事件冲突。建议引入轻量级的 float layer manager。

4. **pillVisible 的并发安全增强**
   - 可考虑将 `dividerYRef` 和 `scrollRef` 的读取封装进一个真正的 external store（而非内联函数），让 `useSyncExternalStore` 的 `subscribe` 和 `getSnapshot` 契约更严谨。

5. **测试覆盖**
   - 当前未找到针对 `FullscreenLayout.tsx` 的单元测试。建议补充：
     - `useUnseenDivider` 的 scroll-away / repin / shiftDivider 状态机测试。
     - `computeUnseenDivider` 对 progress/tool_use-only 消息的过滤测试。
     - fullscreen vs non-fullscreen 分支的渲染快照测试。

---

## 附录：关键常量与类型速查

```ts
const MODAL_TRANSCRIPT_PEEK = 2;

type Props = {
  scrollable: ReactNode;
  bottom: ReactNode;
  overlay?: ReactNode;
  bottomFloat?: ReactNode;
  modal?: ReactNode;
  modalScrollRef?: RefObject<ScrollBoxHandle | null>;
  scrollRef?: RefObject<ScrollBoxHandle | null>;
  dividerYRef?: RefObject<number | null>;
  hidePill?: boolean;
  hideSticky?: boolean;
  newMessageCount?: number;
  onPillClick?: () => void;
};

export type UnseenDivider = {
  firstUnseenUuid: Message['uuid'];
  count: number;
};

export const ScrollChromeContext = createContext<{
  setStickyPrompt: (p: StickyPrompt | null) => void;
}>();
```
