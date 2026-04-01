# src/ink 目录深度研究报告

## 1. 场景与职责

`src/ink` 是 Claude Code 的终端 UI 渲染引擎，基于 [Ink](https://github.com/vadimdemedes/ink) 构建并进行了大量定制。该目录负责：

- **React 组件到终端的渲染**：将 React 组件树渲染为终端 ANSI 转义序列
- **终端交互管理**：处理键盘输入、鼠标事件、焦点管理
- **布局计算**：使用 Yoga 布局引擎计算 Flexbox 布局
- **双缓冲渲染**：通过前后帧对比实现增量更新
- **全屏模式支持**：支持备用屏幕缓冲区（alt-screen）和文本选择

### 1.1 核心使用场景

| 场景 | 说明 |
|------|------|
| 主界面渲染 | REPL 界面、消息列表、输入框等 |
| 全屏交互 | 使用 `<AlternateScreen>` 的弹窗、帮助界面 |
| 滚动容器 | `ScrollBox` 实现虚拟滚动 |
| 文本选择 | 全屏模式下的鼠标选中文本复制 |
| 焦点管理 | Tab 键切换焦点、键盘导航 |

---

## 2. 功能点目的

### 2.1 核心功能模块

```
┌─────────────────────────────────────────────────────────────────┐
│                        渲染管线                                   │
├─────────────────────────────────────────────────────────────────┤
│  React 组件树 → DOM 树 → Yoga 布局 → Screen 缓冲 → Diff → ANSI   │
└─────────────────────────────────────────────────────────────────┘
```

#### 2.1.1 React 集成 (`reconciler.ts`)
- 实现 React 自定义渲染器
- 将 React 组件映射到 Ink 的 DOM 节点
- 处理组件生命周期和更新

#### 2.1.2 DOM 层 (`dom.ts`)
- 自定义 DOM 实现：`ink-root`, `ink-box`, `ink-text`, `ink-virtual-text`, `ink-link`, `ink-raw-ansi`
- 节点操作：创建、插入、删除、属性更新
- Yoga 节点关联与生命周期管理

#### 2.1.3 布局引擎 (`layout/`)
- **Yoga 适配** (`yoga.ts`): 将 Ink 样式映射到 Yoga 布局属性
- **布局计算** (`engine.ts`): 创建和管理 Yoga 节点
- **几何计算** (`geometry.ts`): 矩形、点、尺寸等几何类型

#### 2.1.4 渲染管线
- **渲染器** (`renderer.ts`): 协调渲染流程，管理前后帧
- **节点渲染** (`render-node-to-output.ts`): 将 DOM 节点渲染到屏幕缓冲
- **输出缓冲** (`output.ts`): 收集渲染操作并应用到 Screen
- **屏幕缓冲** (`screen.ts`): 基于 TypedArray 的高性能像素级缓冲

#### 2.1.5 终端输出
- **差异更新** (`log-update.ts`): 计算前后帧差异，生成最小化 ANSI 序列
- **优化器** (`optimizer.ts`): 合并连续的 cursorMove、styleStr 等操作
- **终端写入** (`terminal.ts`): 将差异写入 stdout

#### 2.1.6 输入处理
- **按键解析** (`parse-keypress.ts`): 解析终端输入流为结构化按键事件
- **事件分发** (`events/dispatcher.ts`): 实现 DOM 事件捕获/冒泡机制
- **焦点管理** (`focus.ts`): Tab 导航、焦点栈管理

#### 2.1.7 全屏功能
- **备用屏幕** (`components/AlternateScreen.tsx`): 进入/退出 alt-screen
- **文本选择** (`selection.ts`): 鼠标选择、复制、高亮
- **滚动容器** (`components/ScrollBox.tsx`): 虚拟滚动、sticky 滚动

---

## 3. 具体技术实现

### 3.1 核心数据结构

#### 3.1.1 DOM 节点 (`dom.ts`)

```typescript
// DOMElement - 组件节点
type DOMElement = {
  nodeName: 'ink-root' | 'ink-box' | 'ink-text' | 'ink-virtual-text' | 'ink-link' | 'ink-raw-ansi'
  attributes: Record<string, DOMNodeAttribute>
  childNodes: DOMNode[]
  style: Styles
  textStyles?: TextStyles
  yogaNode?: LayoutNode
  dirty: boolean
  isHidden?: boolean
  _eventHandlers?: Record<string, unknown>
  // 滚动相关
  scrollTop?: number
  pendingScrollDelta?: number
  scrollClampMin?: number
  scrollClampMax?: number
  stickyScroll?: boolean
  scrollAnchor?: { el: DOMElement; offset: number }
  // 焦点管理
  focusManager?: FocusManager
  // 调试
  debugOwnerChain?: string[]
}

// TextNode - 文本节点
type TextNode = {
  nodeName: '#text'
  nodeValue: string
  parentNode?: DOMElement
  style: Styles
}
```

#### 3.1.2 屏幕缓冲 (`screen.ts`)

使用 **packed typed arrays** 实现高性能存储：

```typescript
type Screen = Size & {
  // 打包的单元格数据: [charId, packed(styleId|hyperlinkId|width)]
  cells: Int32Array        // 2 Int32s per cell
  cells64: BigInt64Array   // 用于批量填充
  
  // 共享池
  charPool: CharPool
  hyperlinkPool: HyperlinkPool
  
  // 样式
  emptyStyleId: number
  
  // 损伤跟踪（用于增量渲染）
  damage: Rectangle | undefined
  
  // 选择排除
  noSelect: Uint8Array
  
  // 软换行标记
  softWrap: Int32Array
}
```

**单元格打包格式**（每单元格 2 个 Int32）：
- `word0`: charId（32 位字符索引）
- `word1`: styleId[31:17] | hyperlinkId[16:2] | width[1:0]

#### 3.1.3 帧结构 (`frame.ts`)

```typescript
type Frame = {
  screen: Screen           // 屏幕缓冲
  viewport: Size           // 视口尺寸
  cursor: Cursor           // 光标位置
  scrollHint?: ScrollHint  // DECSTBM 滚动优化提示
  scrollDrainPending?: boolean  // 待处理滚动
}
```

### 3.2 关键流程

#### 3.2.1 渲染流程 (`Ink.onRender`)

```typescript
// 1. 执行 Yoga 布局计算（在 resetAfterCommit 中）
rootNode.yogaNode.calculateLayout(terminalColumns)

// 2. 渲染 DOM 到屏幕缓冲
const frame = renderer({
  frontFrame, backFrame, isTTY, terminalWidth, terminalRows,
  altScreen, prevFrameContaminated
})

// 3. 应用选择高亮（全屏模式）
if (altScreenActive && hasSelection(selection)) {
  applySelectionOverlay(frame.screen, selection, stylePool)
}

// 4. 计算差异
const diff = log.render(prevFrame, frame, altScreen, SYNC_OUTPUT_SUPPORTED)

// 5. 优化差异
const optimized = optimize(diff)

// 6. 写入终端
writeDiffToTerminal(terminal, optimized, altScreen && !SYNC_OUTPUT_SUPPORTED)
```

#### 3.2.2 节点渲染流程 (`render-node-to-output.ts`)

```typescript
function renderNodeToOutput(node, output, options) {
  // 1. 检查 Yoga 节点有效性
  if (!node.yogaNode || node.yogaNode.getDisplay() === None) {
    // 清除旧位置
    return
  }
  
  // 2. 计算屏幕坐标
  const x = offsetX + yogaNode.getComputedLeft()
  const y = offsetY + yogaNode.getComputedTop()
  const width = yogaNode.getComputedWidth()
  const height = yogaNode.getComputedHeight()
  
  // 3. Blit 优化：如果节点未变化，从前一帧复制
  if (!node.dirty && cached && cached.x === x && cached.y === y && prevScreen) {
    output.blit(prevScreen, x, y, width, height)
    return
  }
  
  // 4. 清除旧位置
  if (cached && (node.dirty || positionChanged)) {
    output.clear(cachedRect, isAbsolute)
  }
  
  // 5. 根据节点类型渲染
  switch (node.nodeName) {
    case 'ink-text':
      renderTextNode(node, output, x, y, width)
      break
    case 'ink-box':
      renderBox(node, output, x, y, width, height)
      break
    case 'ink-raw-ansi':
      output.write(x, y, rawText)
      break
  }
  
  // 6. 缓存节点位置
  nodeCache.set(node, { x, y, width, height })
  node.dirty = false
}
```

#### 3.2.3 差异计算 (`log-update.ts`)

```typescript
function render(prev: Frame, next: Frame): Diff {
  // 1. 检查是否需要全量重置
  if (next.viewport.height < prev.viewport.height || widthChanged) {
    return fullResetSequence(next)
  }
  
  // 2. DECSTBM 滚动优化
  if (altScreen && next.scrollHint && decstbmSafe) {
    applyScrollHint(prev.screen, next.scrollHint)
  }
  
  // 3. 计算视口偏移（处理滚动回退）
  const viewportY = calculateViewportY(prev, next)
  
  // 4. 差异遍历
  diffEach(prev.screen, next.screen, (x, y, removed, added) => {
    if (y < viewportY) {
      needsFullReset = true
      return true // 提前退出
    }
    
    moveCursorTo(screen, x, y)
    
    if (added) {
      writeCell(screen, added, stylePool)
    } else if (removed) {
      clearCell(screen)
    }
  })
  
  // 5. 处理增长（新行）
  if (growing) {
    renderFrameSlice(screen, next, prev.screen.height, next.screen.height)
  }
  
  // 6. 恢复光标
  restoreCursor(screen, next.cursor)
  
  return screen.diff
}
```

### 3.3 输入处理协议

#### 3.3.1 终端输入解析 (`parse-keypress.ts`)

支持多种输入协议：

| 协议 | 格式 | 说明 |
|------|------|------|
| 标准转义序列 | `ESC [ A` | 方向键、功能键 |
| CSI u (Kitty) | `ESC [ codepoint ; modifier u` | Kitty 键盘协议 |
| modifyOtherKeys | `ESC [ 27 ; modifier ; keycode ~` | xterm 扩展 |
| SGR 鼠标 | `ESC [ < button ; col ; row M/m` | 鼠标点击/拖动 |
| X10 鼠标 | `ESC [ M Cb Cx Cy` | 传统鼠标编码 |

#### 3.3.2 事件分发 (`events/dispatcher.ts`)

实现 DOM 事件模型：

```typescript
function collectListeners(target, event): DispatchListener[] {
  const listeners = []
  let node = target
  
  while (node) {
    // 捕获阶段：unshift 到前面（根优先）
    const captureHandler = getHandler(node, event.type, true)
    if (captureHandler) {
      listeners.unshift({ node, handler: captureHandler, phase: 'capturing' })
    }
    
    // 冒泡阶段：push 到后面（目标优先）
    const bubbleHandler = getHandler(node, event.type, false)
    if (bubbleHandler) {
      listeners.push({ node, handler: bubbleHandler, phase: 'bubbling' })
    }
    
    node = node.parentNode
  }
  
  return listeners
}
```

### 3.4 滚动实现

#### 3.4.1 ScrollBox (`components/ScrollBox.tsx`)

```typescript
// 命令式 API
interface ScrollBoxHandle {
  scrollTo(y: number): void
  scrollBy(dy: number): void
  scrollToElement(el: DOMElement, offset?: number): void
  scrollToBottom(): void
  getScrollTop(): number
  getPendingDelta(): number
  isSticky(): boolean
}

// 滚动突变处理
function scrollMutated(el: DOMElement): void {
  markScrollActivity()        // 标记滚动活动（暂停后台任务）
  markDirty(el)               // 标记节点脏
  markCommitStart()           // 标记提交开始
  notify()                    // 通知监听器
  
  // 微任务中调度渲染
  queueMicrotask(() => {
    scheduleRenderFrom(el)
  })
}
```

#### 3.4.2 滚动优化 (`render-node-to-output.ts`)

```typescript
// DECSTBM + blit+shift 快速路径
if (hint && prevScreen && safeForFastPath) {
  // 1. Blit 前一帧的滚动区域
  output.blit(prevScreen, x, top, w, bottom - top + 1)
  
  // 2. 应用硬件滚动
  output.shift(top, bottom, delta)
  
  // 3. 清除边缘行
  output.clear({ x, y: edgeTop, width: w, height: edgeHeight })
  
  // 4. 裁剪到边缘区域
  output.clip({ y1: edgeTop, y2: edgeBottom })
  
  // 5. 仅渲染边缘行
  renderScrolledChildren(content, output, ...)
  
  output.unclip()
}
```

### 3.5 文本选择 (`selection.ts`)

#### 3.5.1 选择状态

```typescript
type SelectionState = {
  anchor: Point | null           // 选择起点
  focus: Point | null            // 选择终点（拖动中）
  isDragging: boolean            // 是否正在拖动
  anchorSpan: {                  // 词/行模式
    lo: Point
    hi: Point
    kind: 'word' | 'line'
  } | null
  scrolledOffAbove: string[]     // 滚动出视口的文本（上）
  scrolledOffBelow: string[]     // 滚动出视口的文本（下）
  virtualAnchorRow?: number      // 虚拟行号（用于 clamp）
  virtualFocusRow?: number
  lastPressHadAlt: boolean       // 上次点击是否有 Alt
}
```

#### 3.5.2 选择高亮

```typescript
function applySelectionOverlay(screen, selection, stylePool): void {
  const bounds = selectionBounds(selection)
  if (!bounds) return
  
  for (let row = bounds.start.row; row <= bounds.end.row; row++) {
    for (let col = startCol; col <= endCol; col++) {
      if (noSelect[row * width + col]) continue
      
      const cell = cellAt(screen, col, row)
      // 使用主题选择背景色，保留前景色
      setCellStyleId(screen, col, row, 
        stylePool.withSelectionBg(cell.styleId))
    }
  }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 渲染管线核心文件

| 文件 | 职责 | 关键函数/类 |
|------|------|-------------|
| `ink.tsx` | Ink 主类，渲染调度 | `Ink.onRender()`, `Ink.render()` |
| `renderer.ts` | 渲染协调 | `createRenderer()`, `Renderer` |
| `render-node-to-output.ts` | DOM 到屏幕缓冲 | `renderNodeToOutput()`, `renderScrolledChildren()` |
| `output.ts` | 渲染操作收集 | `Output.blit()`, `Output.write()`, `Output.clear()` |
| `screen.ts` | 屏幕缓冲管理 | `createScreen()`, `setCellAt()`, `blitRegion()` |
| `log-update.ts` | 差异计算 | `LogUpdate.render()`, `diffEach()` |
| `optimizer.ts` | 差异优化 | `optimize()` |
| `terminal.ts` | 终端写入 | `writeDiffToTerminal()` |

### 4.2 React 集成文件

| 文件 | 职责 | 关键函数/类 |
|------|------|-------------|
| `reconciler.ts` | React 渲染器 | `reconciler`, `dispatcher` |
| `dom.ts` | DOM 实现 | `createNode()`, `appendChildNode()`, `markDirty()` |
| `root.ts` | 根实例管理 | `renderSync()`, `createRoot()` |
| `instances.ts` | 实例缓存 | `instances` Map |

### 4.3 布局文件

| 文件 | 职责 | 关键函数/类 |
|------|------|-------------|
| `layout/yoga.ts` | Yoga 适配 | `YogaLayoutNode`, `createYogaLayoutNode()` |
| `layout/engine.ts` | 布局引擎 | `createLayoutNode()` |
| `layout/node.ts` | 布局节点类型 | `LayoutNode` interface |
| `layout/geometry.ts` | 几何类型 | `Point`, `Rectangle`, `Size` |
| `styles.ts` | 样式应用 | `applyStyles()`, 各种 `apply*Styles()` |

### 4.4 输入处理文件

| 文件 | 职责 | 关键函数/类 |
|------|------|-------------|
| `parse-keypress.ts` | 输入解析 | `parseMultipleKeypresses()`, `parseKeypress()` |
| `events/dispatcher.ts` | 事件分发 | `Dispatcher.dispatch()`, `collectListeners()` |
| `events/event-handlers.ts` | 事件处理器映射 | `HANDLER_FOR_EVENT` |
| `focus.ts` | 焦点管理 | `FocusManager`, `getFocusManager()` |

### 4.5 组件文件

| 文件 | 职责 | 关键函数/类 |
|------|------|-------------|
| `components/App.tsx` | 根应用组件 | `App`, `handleMouseEvent()` |
| `components/Box.tsx` | 布局容器 | `Box` |
| `components/Text.tsx` | 文本组件 | `Text` |
| `components/ScrollBox.tsx` | 滚动容器 | `ScrollBox`, `ScrollBoxHandle` |
| `components/AlternateScreen.tsx` | 备用屏幕 | `AlternateScreen` |

### 4.6 全屏功能文件

| 文件 | 职责 | 关键函数/类 |
|------|------|-------------|
| `selection.ts` | 文本选择 | `createSelectionState()`, `applySelectionOverlay()` |
| `hit-test.ts` | 点击检测 | `dispatchClick()`, `dispatchHover()` |
| `searchHighlight.ts` | 搜索高亮 | `applySearchHighlight()` |

### 4.7 终端 IO 文件

| 文件 | 职责 | 关键函数/类 |
|------|------|-------------|
| `termio/csi.ts` | CSI 序列 | `cursorMove()`, `eraseLines()` |
| `termio/dec.ts` | DEC 私有模式 | `ENTER_ALT_SCREEN`, `ENABLE_MOUSE_TRACKING` |
| `termio/osc.ts` | OSC 序列 | `link()`, `setClipboard()` |
| `termio/ansi.ts` | ANSI 常量 | `ESC`, `BEL`, `SEP` |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

```
┌─────────────────────────────────────────────────────────────┐
│                        外部依赖                               │
├─────────────────────────────────────────────────────────────┤
│ react / react-reconciler    - React 核心与自定义渲染器        │
│ yoga-layout (native-ts)     - Flexbox 布局引擎               │
│ @alcalzone/ansi-tokenize    - ANSI 序列解析                  │
│ auto-bind                   - 方法自动绑定                   │
│ lodash-es                   - 工具函数（throttle, noop）      │
│ signal-exit                 - 进程退出处理                   │
│ indent-string               - 文本缩进                      │
│ cli-truncate                - 文本截断                      │
│ slice-ansi                  - ANSI 安全切片                 │
│ wrap-ansi                   - 文本换行                      │
│ widest-line                 - 计算行宽                      │
│ type-fest                   - TypeScript 类型工具           │
└─────────────────────────────────────────────────────────────┘
```

### 5.2 项目内部依赖

```
┌─────────────────────────────────────────────────────────────┐
│                        内部依赖                               │
├─────────────────────────────────────────────────────────────┤
│ src/native-ts/yoga-layout     - Yoga 布局引擎（本地 TS 移植）  │
│ src/bootstrap/state.js        - 应用状态（滚动活动标记）       │
│ src/utils/debug.js            - 调试日志                     │
│ src/utils/log.js              - 错误日志                     │
│ src/utils/intl.js             - 国际化（grapheme 分割）        │
│ src/utils/sliceAnsi.js        - ANSI 安全切片                │
│ src/utils/envUtils.js         - 环境变量工具                 │
└─────────────────────────────────────────────────────────────┘
```

### 5.3 调用方

```
┌─────────────────────────────────────────────────────────────┐
│                        调用方                                 │
├─────────────────────────────────────────────────────────────┤
│ src/REPL.tsx                  - REPL 主界面                  │
│ src/components/               - 各种 UI 组件                  │
│ src/chat/                     - 聊天相关组件                  │
│ src/help/                     - 帮助界面                      │
│ src/pills/                    - 悬浮按钮/药丸组件             │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 性能风险

| 风险 | 说明 | 缓解措施 |
|------|------|----------|
| Yoga 布局抖动 | 频繁布局计算导致帧率下降 | 使用 `markDirty` 精确跟踪脏节点 |
| 全帧重置闪烁 | 滚动回退行变化触发全量重绘 | `diffEach` 提前检测，使用 `fullResetSequence` |
| 内存泄漏 | Yoga 节点未正确释放 | `cleanupYogaNode()` 递归释放，定期 `resetPools()` |
| 大文本渲染 | 长文本 tokenize 耗时 | `charCache` 缓存已处理的行 |

#### 6.1.2 兼容性风险

| 风险 | 说明 | 缓解措施 |
|------|------|----------|
| 终端检测错误 | 终端能力检测不准确 | 多维度检测（TERM_PROGRAM, XTVERSION, 环境变量） |
| Kitty 键盘栈溢出 | 重复启用导致栈深度增长 | `reassertTerminalModes` 使用 pop-before-push |
| tmux 同步输出 | tmux 不支持 DEC 2026 | 检测 `process.env.TMUX` 禁用 BSU/ESU |
| Windows 光标问题 | conhost 光标上滚视口 | `hasCursorUpViewportYankBug()` 检测 |

#### 6.1.3 并发风险

| 风险 | 说明 | 缓解措施 |
|------|------|----------|
| 渲染与输入竞争 | 重渲染阻塞输入处理 | `discreteUpdates` 批处理输入事件 |
| 滚动与提交竞争 | `scrollTo` 与 React 提交冲突 | `scrollClampMin/Max` 限制渲染范围 |
| 选择状态不一致 | 拖动中内容滚动导致状态错乱 | `virtualAnchorRow` 虚拟行号跟踪 |

### 6.2 边界条件

#### 6.2.1 尺寸边界

```typescript
// screen.ts - 防御性编程
if (!Number.isInteger(width) || width < 0) {
  width = Math.max(0, Math.floor(width) || 0)
}
```

- 零尺寸容器：Yoga 返回 NaN，渲染器返回空帧
- 超大尺寸：受限于终端报告的行/列数
- 负坐标：绝对定位元素 clamp 到 0

#### 6.2.2 输入边界

- 不完整转义序列：50ms/500ms 超时刷新
- 鼠标事件孤儿：孤儿检测与重合成
- 粘贴模式：200ms 超时，支持大文本

#### 6.2.3 滚动边界

- 滚动到顶部：`scrollTop = 0`
- 滚动到底部：`scrollTop = maxScroll`
- 虚拟滚动边界：`scrollClampMin/Max` 限制

### 6.3 改进建议

#### 6.3.1 性能优化

1. **SIMD 优化**: 使用 `Bun.indexOfFirstDifference` 加速 `diffEach`
2. **Web Worker**: 将 Yoga 布局计算移至 Worker（需要 SharedArrayBuffer）
3. **更智能的脏检测**: 使用位图标记脏区域而非矩形
4. **字体度量缓存**: 缓存字符宽度测量结果

#### 6.3.2 功能增强

1. **真彩色支持**: 扩展颜色系统支持 24 位色
2. **图像显示**: 集成 Kitty/ iTerm2 图像协议
3. **多光标**: 支持多位置同时编辑
4. **语法高亮优化**: 增量高亮而非全量重新 tokenize

#### 6.3.3 可维护性

1. **测试覆盖**: 增加单元测试，特别是 `log-update.ts` 和 `selection.ts`
2. **性能监控**: 内置帧时间直方图和内存分析
3. **文档**: 添加架构图和流程图
4. **类型安全**: 收紧 `any` 类型，特别是事件处理部分

#### 6.3.4 调试工具

1. **渲染检查器**: 类似 React DevTools 的 Ink 组件树查看器
2. **帧分析器**: 可视化每帧的渲染时间和操作分布
3. **差异可视化**: 高亮显示前后帧的变化区域
4. **输入记录器**: 记录和回放输入序列用于调试

---

## 7. 附录

### 7.1 文件清单

```
src/ink/
├── Ansi.tsx                    # ANSI 转义组件
├── bidi.ts                     # 双向文本处理
├── clearTerminal.ts            # 清屏序列
├── colorize.ts                 # 颜色处理
├── components/                 # React 组件
│   ├── AlternateScreen.tsx     # 备用屏幕
│   ├── App.tsx                 # 根应用
│   ├── AppContext.ts           # 应用上下文
│   ├── Box.tsx                 # 布局容器
│   ├── Button.tsx              # 按钮
│   ├── ClockContext.tsx        # 时钟上下文
│   ├── CursorDeclarationContext.ts  # 光标声明
│   ├── ErrorOverview.tsx       # 错误展示
│   ├── Link.tsx                # 链接
│   ├── Newline.tsx             # 换行
│   ├── NoSelect.tsx            # 不可选择区域
│   ├── RawAnsi.tsx             # 原始 ANSI
│   ├── ScrollBox.tsx           # 滚动容器
│   ├── Spacer.tsx              # 间距
│   ├── StdinContext.ts         # 标准输入上下文
│   ├── TerminalFocusContext.tsx    # 终端焦点
│   ├── TerminalSizeContext.tsx     # 终端尺寸
│   └── Text.tsx                # 文本
├── constants.ts                # 常量
├── dom.ts                      # DOM 实现
├── events/                     # 事件系统
│   ├── click-event.ts          # 点击事件
│   ├── dispatcher.ts           # 事件分发
│   ├── emitter.ts              # 事件发射器
│   ├── event-handlers.ts       # 事件处理器
│   ├── event.ts                # 基础事件
│   ├── focus-event.ts          # 焦点事件
│   ├── input-event.ts          # 输入事件
│   ├── keyboard-event.ts       # 键盘事件
│   ├── terminal-event.ts       # 终端事件
│   └── terminal-focus-event.ts # 终端焦点事件
├── focus.ts                    # 焦点管理
├── frame.ts                    # 帧结构
├── get-max-width.ts            # 最大宽度计算
├── hit-test.ts                 # 点击检测
├── hooks/                      # React Hooks
│   ├── use-animation-frame.ts
│   ├── use-app.ts
│   ├── use-declared-cursor.ts
│   ├── use-input.ts
│   ├── use-interval.ts
│   ├── use-search-highlight.ts
│   ├── use-selection.ts
│   ├── use-stdin.ts
│   ├── use-tab-status.ts
│   ├── use-terminal-focus.ts
│   ├── use-terminal-title.ts
│   └── use-terminal-viewport.ts
├── ink.tsx                     # Ink 主类
├── instances.ts                # 实例管理
├── layout/                     # 布局引擎
│   ├── engine.ts               # 布局引擎
│   ├── geometry.ts             # 几何类型
│   ├── node.ts                 # 布局节点
│   └── yoga.ts                 # Yoga 适配
├── line-width-cache.ts         # 行宽缓存
├── log-update.ts               # 差异更新
├── measure-element.ts          # 元素测量
├── measure-text.ts             # 文本测量
├── node-cache.ts               # 节点缓存
├── optimizer.ts                # 优化器
├── output.ts                   # 输出缓冲
├── parse-keypress.ts           # 按键解析
├── reconciler.ts               # React 渲染器
├── render-border.ts            # 边框渲染
├── render-node-to-output.ts    # 节点渲染
├── render-to-screen.ts         # 屏幕渲染
├── renderer.ts                 # 渲染协调
├── root.ts                     # 根实例
├── screen.ts                   # 屏幕缓冲
├── searchHighlight.ts          # 搜索高亮
├── selection.ts                # 文本选择
├── squash-text-nodes.ts        # 文本节点合并
├── stringWidth.ts              # 字符串宽度
├── styles.ts                   # 样式系统
├── supports-hyperlinks.ts      # 超链接支持
├── tabstops.ts                 # 制表位
├── terminal-focus-state.ts     # 终端焦点状态
├── terminal-querier.ts         # 终端查询
├── terminal.ts                 # 终端写入
├── termio/                     # 终端 IO
│   ├── ansi.ts                 # ANSI 常量
│   ├── csi.ts                  # CSI 序列
│   ├── dec.ts                  # DEC 模式
│   ├── osc.ts                  # OSC 序列
│   ├── parser.ts               # 解析器
│   ├── sgr.ts                  # SGR 属性
│   ├── tokenize.ts             # 分词器
│   └── types.ts                # 类型
├── termio.ts                   # 终端 IO 导出
├── useTerminalNotification.ts  # 终端通知
├── warn.ts                     # 警告工具
├── widest-line.ts              # 最宽行
├── wrap-text.ts                # 文本换行
└── wrapAnsi.ts                 # ANSI 换行
```

### 7.2 关键常量

```typescript
// constants.ts
export const FRAME_INTERVAL_MS = 16  // ~60fps

// termio/dec.ts
export const ENTER_ALT_SCREEN = '\x1b[?1049h'
export const EXIT_ALT_SCREEN = '\x1b[?1049l'
export const ENABLE_MOUSE_TRACKING = '\x1b[?1002h\x1b[?1006h'
export const DISABLE_MOUSE_TRACKING = '\x1b[?1002l\x1b[?1006l'

// termio/csi.ts
export const CURSOR_HOME = '\x1b[H'
export const ERASE_SCREEN = '\x1b[2J'
```

---

*文档生成时间: 2026-03-31*
*研究范围: src/ink/**/* (代码、配置、测试上下文)*
