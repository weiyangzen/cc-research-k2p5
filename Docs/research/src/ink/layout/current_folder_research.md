# src/ink/layout 目录研究文档

## 1. 场景与职责

`src/ink/layout` 目录是 Ink 终端 UI 框架的核心布局引擎，负责将 React 组件树计算为终端屏幕上的精确坐标和尺寸。该目录作为 Yoga Flexbox 布局引擎的适配层，架起了声明式 UI 与终端命令行界面之间的桥梁。

### 核心职责

1. **Flexbox 布局计算**：基于 CSS Flexbox 规范计算组件的位置和尺寸
2. **抽象层封装**：将底层 Yoga 布局引擎（原生 TypeScript 移植版）封装为 Ink 内部使用的统一接口
3. **几何类型定义**：定义点、矩形、边距等基础几何类型和运算
4. **测量集成**：与文本测量系统集成，支持自动换行和文本维度计算

### 在架构中的位置

```
React Components → Reconciler → DOM (dom.ts) → Layout Engine (layout/) → Renderer → Screen
```

- **上游调用方**：`dom.ts` 创建布局节点，`styles.ts` 应用样式属性，`renderer.ts` 触发布局计算
- **下游依赖**：`src/native-ts/yoga-layout/` 提供底层 Flexbox 算法实现
- **横向协作**：`geometry.ts` 被 `screen.ts`、`output.ts`、`render-node-to-output.ts` 等渲染管道广泛使用

---

## 2. 功能点目的

### 2.1 engine.ts - 布局引擎入口

**目的**：提供创建布局节点的工厂函数，作为布局子系统的单一入口点。

**关键设计**：
- 简单的工厂模式封装，当前直接委托给 `createYogaLayoutNode()`
- 为未来替换或扩展布局引擎预留抽象层

### 2.2 node.ts - 布局节点接口定义

**目的**：定义 `LayoutNode` 类型和相关的枚举常量，作为 Yoga 引擎的 TypeScript 接口契约。

**核心类型系统**：

| 枚举/类型 | 用途 |
|-----------|------|
| `LayoutEdge` | 边距/边框/内边距的边缘：All, Horizontal, Vertical, Left, Right, Top, Bottom, Start, End |
| `LayoutGutter` | Flex 间距：All, Column, Row |
| `LayoutDisplay` | 显示模式：Flex, None |
| `LayoutFlexDirection` | 主轴方向：Row, RowReverse, Column, ColumnReverse |
| `LayoutAlign` | 交叉轴对齐：Auto, Stretch, FlexStart, Center, FlexEnd |
| `LayoutJustify` | 主轴对齐：FlexStart, Center, FlexEnd, SpaceBetween, SpaceAround, SpaceEvenly |
| `LayoutWrap` | 换行模式：NoWrap, Wrap, WrapReverse |
| `LayoutPositionType` | 定位类型：Relative, Absolute |
| `LayoutOverflow` | 溢出处理：Visible, Hidden, Scroll |
| `LayoutMeasureMode` | 测量模式：Undefined, Exactly, AtMost |

**LayoutNode 接口**：包含 50+ 个方法，涵盖：
- 树操作：`insertChild`, `removeChild`, `getChildCount`, `getParent`
- 布局计算：`calculateLayout`, `setMeasureFunc`, `markDirty`
- 读取计算结果：`getComputedLeft`, `getComputedTop`, `getComputedWidth`, `getComputedHeight`, `getComputedBorder`, `getComputedPadding`
- 样式设置：完整的 Flexbox 属性设置器（width/height/flex/align/justify/margin/padding/border/gap 等）
- 生命周期：`free`, `freeRecursive`

### 2.3 yoga.ts - Yoga 引擎适配器

**目的**：实现 `LayoutNode` 接口，将调用桥接到底层的 `src/native-ts/yoga-layout` 引擎。

**核心实现**：

```typescript
export class YogaLayoutNode implements LayoutNode {
  readonly yoga: YogaNode  // 底层 Yoga 节点实例
  
  // 枚举值映射（LayoutEdge → Yoga Edge）
  // 样式设置方法（调用底层 yoga 节点的对应方法）
  // 计算结果读取（从 yoga.layout 对象读取）
}
```

**关键映射表**：
- `EDGE_MAP`: 将 Ink 的 `LayoutEdge` 映射到 Yoga 的 `Edge` 枚举
- `GUTTER_MAP`: 将 `LayoutGutter` 映射到 Yoga 的 `Gutter` 枚举
- 各样式设置方法内部进行枚举值转换（如 `LayoutFlexDirection` → `FlexDirection`）

### 2.4 geometry.ts - 几何工具库

**目的**：提供基础几何类型和运算函数，支持布局计算和渲染管道。

**类型定义**：

```typescript
export type Point = { x: number; y: number }
export type Size = { width: number; height: number }
export type Rectangle = Point & Size  // { x, y, width, height }
export type Edges = { top: number; right: number; bottom: number; left: number }
```

**工具函数**：

| 函数 | 用途 |
|------|------|
| `edges()` | 创建 Edges 对象，支持 1/2/4 参数重载（CSS 风格） |
| `addEdges()` | 两个 Edges 相加 |
| `ZERO_EDGES` | 零边距常量 |
| `resolveEdges()` | 将 Partial<Edges> 转为完整 Edges |
| `unionRect()` | 计算两个矩形的并集 |
| `clampRect()` | 将矩形限制在指定尺寸范围内 |
| `withinBounds()` | 检查点是否在尺寸范围内 |
| `clamp()` | 数值限制在 min/max 之间 |

---
## 3. 具体技术实现

### 3.1 布局计算流程

```
┌─────────────────────────────────────────────────────────────────┐
│                        布局计算生命周期                          │
├─────────────────────────────────────────────────────────────────┤
│ 1. DOM 创建 (dom.ts:createNode)                                  │
│    └─ 调用 createLayoutNode() → YogaLayoutNode 实例化            │
│                                                                 │
│ 2. 样式应用 (styles.ts:applyStyles)                              │
│    └─ 遍历样式对象，调用 node.setWidth/setFlexDirection 等       │
│                                                                 │
│ 3. 树构建 (dom.ts:appendChildNode)                               │
│    └─ 调用 yogaNode.insertChild() 构建布局树                     │
│                                                                 │
│ 4. 脏标记 (dom.ts:markDirty)                                     │
│    └─ 调用 yogaNode.markDirty() 标记需要重新布局                 │
│                                                                 │
│ 5. 布局计算 (renderer.ts)                                        │
│    └─ 调用 node.yogaNode.calculateLayout(width, height)          │
│       └─ Yoga 引擎递归计算所有节点位置尺寸                       │
│                                                                 │
│ 6. 结果读取 (render-node-to-output.ts)                           │
│    └─ 调用 getComputedLeft/Top/Width/Height 获取结果             │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 Yoga 引擎架构（src/native-ts/yoga-layout）

**Node 类核心属性**：

```typescript
class Node {
  style: Style           // 输入样式（用户设置）
  layout: Layout         // 输出布局（计算结果）{left, top, width, height, border[4], padding[4], margin[4]}
  parent: Node | null    // 父节点
  children: Node[]       // 子节点
  measureFunc: MeasureFunction | null  // 测量函数（文本节点使用）
  isDirty_: boolean      // 脏标记
  
  // 性能优化缓存字段（详见下文）
  _hasL, _lW, _lH, ...   // 布局缓存
  _hasM, _mW, _mH, ...   // 测量缓存
  _cIn, _cOut, _cN       // 多入口缓存
  _fbBasis, _fbGen       // flex-basis 缓存
}
```

**布局算法核心（layoutNode 函数）**：

1. **缓存检查**：多层级缓存系统避免重复计算
2. **边距解析**：`resolveEdges4Into` 一次性解析 padding/border/margin
3. **尺寸约束**：应用 min/max 约束（`boundAxis`）
4. **叶节点处理**：
   - 有 measureFunc：调用测量函数（文本节点）
   - 无 measureFunc：返回 padding + border 尺寸
5. **容器节点处理**：
   - **STEP 1**: 计算 flex-basis（`computeFlexBasis`）
   - **STEP 2+3**: 解析弹性长度（`resolveFlexibleLengths`）并布局子节点
   - **STEP 4**: 确定容器最终尺寸
   - **STEP 5**: 定位子节点（justify-content, align-items, auto margins）
   - **STEP 6**: 布局绝对定位子节点

### 3.3 性能优化策略

**1. 脏标记系统**
```typescript
markDirty(): void {
  this.isDirty_ = true
  if (this.parent && !this.parent.isDirty_) this.parent.markDirty()
}
```
- 仅重新计算脏节点及其祖先路径

**2. 多级缓存系统**

| 缓存 | 用途 | 字段 |
|------|------|------|
| 单槽布局缓存 | 存储最近一次布局调用的输入输出 | `_hasL`, `_lW`, `_lH`, `_lOutW`, `_lOutH` |
| 单槽测量缓存 | 存储最近一次测量调用的输入输出 | `_hasM`, `_mW`, `_mH`, `_mOutW`, `_mOutH` |
| 多入口缓存 (4槽) | 存储不同输入组合的输出 | `_cIn`, `_cOut`, `_cN`, `_cWr` |
| Flex-basis 缓存 | 缓存计算出的 flex-basis | `_fbBasis`, `_fbGen` |
| 代际标记 | 区分同一代/跨代缓存有效性 | `_generation`, `_cGen`, `_fbGen` |

**3. 快速路径标志**
```typescript
_hasAutoMargin: boolean  // 是否有 auto margin
_hasPosition: boolean    // 是否有 position insets
_hasPadding: boolean     // 是否有 padding
_hasBorder: boolean      // 是否有 border
_hasMargin: boolean      // 是否有 margin
```
- 避免对无相关属性的节点进行昂贵的边解析

**4. 缓存命中率统计**
```typescript
export function getYogaCounters(): { visited, measured, cacheHits, live }
```
- 用于性能监控和优化验证

### 3.4 测量函数集成

文本节点的特殊处理（`dom.ts`）：

```typescript
if (nodeName === 'ink-text') {
  node.yogaNode?.setMeasureFunc(measureTextNode.bind(null, node))
}
```

`measureTextNode` 函数：
1. 获取原始文本（或合并子文本节点）
2. 展开制表符
3. 测量文本维度
4. 根据 `widthMode` 决定是否自动换行
5. 返回 `{width, height}`

### 3.5 几何运算实现

**edges 函数重载实现**：
```typescript
export function edges(a: number, b?: number, c?: number, d?: number): Edges {
  if (b === undefined) {
    return { top: a, right: a, bottom: a, left: a }  // 单值：四边相同
  }
  if (c === undefined) {
    return { top: a, right: b, bottom: a, left: b }  // 双值：垂直/水平
  }
  return { top: a, right: b, bottom: c, left: d! }  // 四值：上右下左
}
```

**矩形运算**：
- `unionRect`: 计算包含两个矩形的最小矩形
- `clampRect`: 将矩形裁剪到指定边界内（用于屏幕边界处理）

---
## 4. 关键代码路径与文件引用

### 4.1 布局节点创建路径

```
dom.ts:110 createNode()
  └─ layout/engine.ts:4 createLayoutNode()
      └─ layout/yoga.ts:306 createYogaLayoutNode()
          └─ src/native-ts/yoga-layout/index.ts:498 new Node()
```

### 4.2 样式应用路径

```
reconciler.ts:456 commitUpdate()
  └─ styles.ts:755 applyStyles(node, styleDiff, resolvedStyle)
      ├─ applyPositionStyles()   // position, top, left, right, bottom
      ├─ applyOverflowStyles()   // overflow, overflowX, overflowY
      ├─ applyMarginStyles()     // margin, marginX, marginY, marginTop...
      ├─ applyPaddingStyles()    // padding, paddingX, paddingY...
      ├─ applyFlexStyles()       // flexGrow, flexShrink, flexDirection...
      ├─ applyDimensionStyles()  // width, height, minWidth, maxWidth...
      ├─ applyDisplayStyles()    // display
      ├─ applyBorderStyles()     // borderStyle, borderTop...
      └─ applyGapStyles()        // gap, columnGap, rowGap
```

### 4.3 布局计算触发路径

```
reconciler.ts:277 resetAfterCommit()
  └─ ink.tsx:onComputeLayout wrapper
      └─ renderer.ts:52 createRenderer() returned function
          ├─ node.yogaNode?.getComputedHeight()  // 检查有效性
          └─ render-node-to-output.ts: default export
              └─ 内部读取 yogaNode.getComputedLeft/Top/Width/Height
```

### 4.4 关键文件引用矩阵

| 文件 | 引用 layout/ 的方式 | 用途 |
|------|---------------------|------|
| `dom.ts` | `createLayoutNode`, `LayoutNode`, `LayoutDisplay`, `LayoutMeasureMode` | DOM 节点创建和测量 |
| `styles.ts` | `LayoutNode`, `LayoutEdge`, `LayoutGutter`, `LayoutFlexDirection`, `LayoutAlign`, `LayoutJustify`, `LayoutWrap`, `LayoutPositionType`, `LayoutOverflow`, `LayoutDisplay` | 样式应用到布局节点 |
| `renderer.ts` | `yogaNode.getComputedWidth/Height` | 获取根节点尺寸创建屏幕缓冲区 |
| `render-node-to-output.ts` | `Rectangle`, `LayoutDisplay`, `LayoutEdge`, `LayoutNode` | 渲染时读取布局结果 |
| `output.ts` | `Rectangle`, `unionRect` | 输出操作的几何计算 |
| `screen.ts` | `Point`, `Rectangle`, `Size`, `unionRect` | 屏幕缓冲区和损伤区域计算 |
| `frame.ts` | `Size` | 帧结构定义 |
| `log-update.ts` | `Point` | 光标位置管理 |
| `node-cache.ts` | `Rectangle` | 节点缓存的矩形区域 |
| `get-max-width.ts` | `LayoutEdge`, `LayoutNode` | 计算节点内容宽度 |
| `selection.ts` | `clamp` | 选择范围限制 |
| `reconciler.ts` | `LayoutDisplay` | 隐藏/显示实例 |

---
## 5. 依赖与外部交互

### 5.1 内部依赖（同目录）

```
engine.ts ──import──> node.ts (LayoutNode type)
           ──import──> yoga.ts (createYogaLayoutNode)

yoga.ts ───import───> node.ts (所有类型和接口)
          ───import───> src/native-ts/yoga-layout/index.ts (Yoga 引擎)
```

### 5.2 外部依赖（调用方）

**核心调用方**：
- `dom.ts`: 创建节点、设置测量函数、树操作
- `styles.ts`: 应用所有 Flexbox 样式属性
- `renderer.ts`: 触发布局计算、读取根节点尺寸
- `render-node-to-output.ts`: 递归读取每个节点的布局结果进行渲染

**辅助调用方**：
- `get-max-width.ts`: 计算内容宽度（用于文本换行）
- `screen.ts`, `output.ts`, `frame.ts`: 几何类型和运算

### 5.3 底层依赖（Yoga 引擎）

**文件**: `src/native-ts/yoga-layout/index.ts` (~2578 行)

**核心导出**：
- `Node` 类：完整的 Flexbox 布局节点实现
- 枚举：`Align`, `Display`, `Edge`, `FlexDirection`, `Gutter`, `Justify`, `MeasureMode`, `Overflow`, `PositionType`, `Wrap`
- 工具：`loadYoga()`, `getYogaCounters()`

**关键特性**：
- 纯 TypeScript 实现，无 WASM 依赖
- 同步加载，无需异步初始化
- 完整 Flexbox 规范实现（包括 flex-wrap, align-content, baseline 等）
- 多层级缓存系统优化性能

### 5.4 依赖关系图

```
┌─────────────────────────────────────────────────────────────┐
│                        调用方层                              │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────────────┐   │
│  │  dom.ts │ │styles.ts│ │renderer.ts│ │render-node-to- │   │
│  │         │ │         │ │           │ │output.ts       │   │
│  └────┬────┘ └────┬────┘ └────┬──────┘ └────────┬────────┘   │
│       │           │           │                 │            │
│       └───────────┴─────┬─────┴─────────────────┘            │
│                         │                                    │
├─────────────────────────┼────────────────────────────────────┤
│                      layout/                                │
│  ┌─────────┐    ┌──────┴──────┐    ┌─────────┐              │
│  │engine.ts│───>│  yoga.ts    │───>│ node.ts │              │
│  │(入口)   │    │(Yoga适配器) │    │(接口定义)│              │
│  └─────────┘    └──────┬──────┘    └─────────┘              │
│                        │                                    │
│  ┌─────────────────────┘                                    │
│  │geometry.ts (几何工具)                                     │
│  └─────────────────────────────────────────────────────────┘
│                         │                                    │
├─────────────────────────┼────────────────────────────────────┤
│                      底层引擎                                │
│              ┌──────────┴──────────┐                        │
│              │ src/native-ts/yoga- │                        │
│              │ layout/index.ts     │                        │
│              │ (Flexbox 算法实现)   │                        │
│              └─────────────────────┘                        │
└─────────────────────────────────────────────────────────────┘
```

---
## 6. 风险、边界与改进建议

### 6.1 已知风险

**1. Yoga 节点内存管理**
- 风险：`freeRecursive()` 会释放 Yoga 节点及其所有子节点，但 DOM 树中可能仍持有引用
- 缓解：`dom.ts:clearYogaNodeReferences()` 在释放前清除所有 yogaNode 引用
- 代码位置：`reconciler.ts:cleanupYogaNode`, `dom.ts:clearYogaNodeReferences`

**2. 测量模式与文本换行不一致**
- 风险：Yoga 的 AtMost 测量模式可能导致文本节点宽度超过实际可用空间
- 影响：在 column 方向的 flex 容器中，文本可能溢出
- 缓解：`get-max-width.ts` 注释明确警告此行为，调用方需自行限制

**3. 脏标记传播**
- 风险：`markDirty` 仅向上传播到父节点，不会通知子节点
- 影响：子节点可能持有过期的布局缓存
- 缓解：Yoga 引擎内部通过 `_generation` 代际标记区分缓存有效性

**4. 绝对定位节点清除**
- 风险：绝对定位节点可能覆盖非兄弟节点，移除时需要全局清除
- 缓解：`dom.ts:collectRemovedRects` 检测绝对定位并标记 `fromAbsolute`

### 6.2 边界情况

**1. 尺寸约束边界**
```typescript
// renderer.ts:52-62
const hasInvalidHeight =
  computedHeight === undefined ||
  !Number.isFinite(computedHeight) ||
  computedHeight < 0
```
- 处理 NaN、Infinity、负数的边界保护

**2. 零尺寸节点**
```typescript
// yoga.ts:layoutNode - 叶节点无子节点且无测量函数
node.layout.width = wMode === MeasureMode.Exactly
  ? width
  : boundAxis(style, true, paddingBorderWidth, ...)
```
- 无内容节点返回 padding + border 尺寸

**3. 百分比值解析**
```typescript
// 当 ownerSize 为 NaN 时，百分比值返回 NaN
function resolveValue(v: Value, ownerSize: number): number {
  if (v.unit === Unit.Percent) {
    return isNaN(ownerSize) ? NaN : (v.value * ownerSize) / 100
  }
}
```

**4. 文本测量边界**
```typescript
// dom.ts:353-355
if (dimensions.width >= 1 && width > 0 && width < 1) {
  return dimensions  // 拒绝 <1px 的容器
}
```

### 6.3 改进建议

**1. 缓存系统优化**
- **现状**：4 槽多入口缓存，LRU 替换
- **建议**：考虑自适应缓存槽数，根据节点更新频率动态调整
- **收益**：高频更新节点（如滚动容器）可减少缓存抖动

**2. 布局计算并行化**
- **现状**：单线程递归布局
- **建议**：探索将独立子树的布局计算移至 Worker（需谨慎处理测量函数）
- **风险**：测量函数通常依赖主线程的文本测量 API

**3. 增量布局优化**
- **现状**：脏节点触发祖先链重新布局
- **建议**：实现更精细的增量布局，仅重新计算受影响的几何属性
- **参考**：浏览器渲染引擎的增量布局策略

**4. 类型安全增强**
- **现状**：`YogaLayoutNode` 使用类型断言 `(child as YogaLayoutNode).yoga`
- **建议**：添加运行时类型检查或符号标记，防止错误类型的节点传入

**5. 内存使用监控**
- **现状**：`getYogaCounters()` 提供节点计数
- **建议**：添加每个节点的内存占用估算，帮助检测内存泄漏

**6. 布局调试工具**
- **建议**：添加可视化布局树导出功能（如 Chrome DevTools 的 Layers 面板）
- **用途**：帮助调试复杂的布局问题

**7. 几何类型优化**
- **现状**：`Rectangle` 使用对象形式 `{x, y, width, height}`
- **建议**：考虑使用 TypedArray（Float64Array）存储批量矩形数据
- **收益**：减少 GC 压力，提高 blit 操作性能

### 6.4 测试建议

当前未发现针对 `layout/` 目录的单元测试文件。建议添加：

1. **几何运算测试**：`edges()`, `unionRect()`, `clampRect()` 的边界情况
2. **布局节点生命周期**：创建、插入、删除、释放的内存安全
3. **样式应用测试**：各样式属性是否正确映射到 Yoga 节点
4. **缓存系统测试**：缓存命中/未命中、代际切换、脏标记传播

---

## 附录：关键代码片段

### A.1 LayoutNode 完整接口
```typescript
// node.ts:93-152
type LayoutNode = {
  // Tree
  insertChild(child: LayoutNode, index: number): void
  removeChild(child: LayoutNode): void
  getChildCount(): number
  getParent(): LayoutNode | null

  // Layout computation
  calculateLayout(width?: number, height?: number): void
  setMeasureFunc(fn: LayoutMeasureFunc): void
  unsetMeasureFunc(): void
  markDirty(): void

  // Layout reading (post-layout)
  getComputedLeft(): number
  getComputedTop(): number
  getComputedWidth(): number
  getComputedHeight(): number
  getComputedBorder(edge: LayoutEdge): number
  getComputedPadding(edge: LayoutEdge): number

  // Style setters (50+ methods)
  setWidth(value: number): void
  setWidthPercent(value: number): void
  setWidthAuto(): void
  setHeight(value: number): void
  // ... flex, align, justify, margin, padding, border, gap

  // Lifecycle
  free(): void
  freeRecursive(): void
}
```

### A.2 Yoga 引擎缓存实现
```typescript
// src/native-ts/yoga-layout/index.ts:1086-1151
// 单槽缓存检查
if (!node.isDirty_ && node._hasL && 
    node._lWM === widthMode && node._lHM === heightMode &&
    sameFloat(node._lW, availableWidth) && ...) {
  _yogaCacheHits++
  layout.width = node._lOutW
  layout.height = node._lOutH
  return
}

// 多入口缓存扫描
if (node._cN > 0 && (sameGen || !node.isDirty_)) {
  for (let i = 0; i < node._cN; i++) {
    if (/* inputs match */) {
      layout.width = node._cOut![i * 2]!
      layout.height = node._cOut![i * 2 + 1]!
      _yogaCacheHits++
      return
    }
  }
}
```

### A.3 几何工具实现
```typescript
// geometry.ts:63-69
export function unionRect(a: Rectangle, b: Rectangle): Rectangle {
  const minX = Math.min(a.x, b.x)
  const minY = Math.min(a.y, b.y)
  const maxX = Math.max(a.x + a.width, b.x + b.width)
  const maxY = Math.max(a.y + a.height, b.y + b.height)
  return { x: minX, y: minY, width: maxX - minX, height: maxY - minY }
}
```

---

*文档生成时间：2026-03-31*
*研究范围：src/ink/layout/*, src/native-ts/yoga-layout/*, 及相关调用方*
