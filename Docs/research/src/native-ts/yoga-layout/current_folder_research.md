# src/native-ts/yoga-layout 目录研究文档

## 1. 场景与职责

`src/native-ts/yoga-layout` 是 Claude Code CLI 项目中 **Ink 终端 UI 框架的 Flexbox 布局引擎**，是 Meta (Facebook) Yoga 布局引擎的纯 TypeScript 移植实现。

### 1.1 架构定位

```
┌─────────────────────────────────────────────────────────────────────────┐
│                              调用方层                                    │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────────┐  │
│  │ Ink 渲染器        │  │ React 组件       │  │ 文本测量系统          │  │
│  │ (ink.tsx)        │  │ (Box/Text)       │  │ (measure-text.ts)    │  │
│  └────────┬─────────┘  └────────┬─────────┘  └──────────┬───────────┘  │
└───────────┼─────────────────────┼───────────────────────┼──────────────┘
            │                     │                       │
            ▼                     ▼                       ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         适配/封装层                                      │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │ src/ink/layout/yoga.ts (YogaLayoutNode 适配器)                    │  │
│  │  - 将 Yoga Node API 适配为 LayoutNode 接口                        │  │
│  │  - 枚举值映射 (LayoutFlexDirection ↔ FlexDirection)               │  │
│  └──────────────────────────┬───────────────────────────────────────┘  │
└─────────────────────────────┼──────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    src/native-ts/yoga-layout 实现层                      │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  index.ts (2578 行)  - Flexbox 布局引擎核心实现                    │  │
│  │  enums.ts (134 行)   - Yoga 枚举定义                              │  │
│  └──────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 设计动机

| 原生 Yoga (WASM/C++) | TypeScript 移植版 | 优势 |
|---------------------|-------------------|------|
| WASM 模块加载开销 | 纯 JS/TS 实现 | 消除异步加载，同步可用 |
| 线性内存管理复杂 | 原生 JS 对象 | 无内存泄漏风险，GC 管理 |
| 跨平台构建问题 | 零原生依赖 | 简化 CI/CD，支持所有 Node 环境 |
| 调试困难 | 可调试 TS 源码 | 直接断点调试，无 sourcemap 问题 |

### 1.3 核心职责

1. **Flexbox 布局计算**: 实现 CSS Flexbox 规范的核心算法
2. **节点树管理**: 父子关系维护、插入/删除操作
3. **样式应用**: 支持完整的 Flexbox 样式集
4. **测量回调**: 支持文本等内在尺寸测量
5. **布局缓存**: 多槽位缓存优化重复计算
6. **脏标记系统**: 仅重新计算变更子树

---

## 2. 功能点目的

### 2.1 支持的 Flexbox 特性

**已实现的 Ink 核心功能**:
- `flex-direction`: row, column, row-reverse, column-reverse
- `flex-grow` / `flex-shrink` / `flex-basis`: 完整弹性空间分配
- `align-items` / `align-self`: stretch, flex-start, center, flex-end
- `justify-content`: flex-start, center, flex-end, space-between, space-around, space-evenly
- `margin` / `padding` / `border` / `gap`: 完整盒模型
- `width` / `height` / `min` / `max`: point, percent, auto 单位
- `position`: relative, absolute
- `display`: flex, none
- `measure functions`: 文本节点动态测量

**为规范完整性实现（Ink 未使用）**:
- `margin: auto`: 主轴和交叉轴自动边距
- `flex-wrap`: wrap, wrap-reverse 多行布局
- `align-content`: 多行交叉轴对齐
- `display: contents`: 子节点提升至祖父级
- `baseline` 对齐: 基线对齐支持

**明确未实现**:
- `aspect-ratio`: CSS 新属性
- `box-sizing: content-box`: Ink 只使用 border-box
- `RTL direction`: Ink 始终使用 LTR

### 2.2 性能优化特性

| 特性 | 目的 | 实现位置 |
|------|------|----------|
| 脏标记传播 | 仅重新计算变更子树 | `Node.markDirty()` |
| 单槽位布局缓存 | 避免相同输入重复计算 | `_hasL`, `_lW`, `_lH` 等 |
| 多槽位缓存 (4 slots) | 处理不同输入组合 | `_cIn`, `_cOut` Float64Array |
| FlexBasis 缓存 | 跨代缓存基础尺寸 | `_fbBasis`, `_fbGen` |
| 快速路径标志 | 跳过空边距/位置检查 | `_hasAutoMargin`, `_hasPosition` |
| 像素网格对齐 | 避免亚像素渲染问题 | `roundLayout()` |

---

## 3. 具体技术实现

### 3.1 核心数据结构

#### Node 类 (布局节点)

```typescript
export class Node {
  // 样式输入
  style: Style           // 用户设置的样式值
  
  // 布局输出
  layout: Layout         // 计算后的位置/尺寸
  
  // 树结构
  parent: Node | null
  children: Node[]
  
  // 测量回调
  measureFunc: MeasureFunction | null
  
  // 布局缓存 (关键性能优化)
  _lW, _lH: number           // 布局缓存输入尺寸
  _lOutW, _lOutH: number     // 布局缓存输出尺寸
  _lWM, _lHM: MeasureMode    // 测量模式
  _hasL: boolean             // 布局缓存有效标志
  
  // 多槽位缓存 (4 slots)
  _cIn: Float64Array | null  // 输入缓存 [slot*8, slot*8+8)
  _cOut: Float64Array | null // 输出缓存 [slot*2, slot*2+2)
  _cN: number                // 已用槽位数
  _cWr: number               // 写入位置 (LRU)
  _cGen: number              // 缓存代际
  
  // FlexBasis 缓存
  _fbBasis: number           // 缓存的 flex basis
  _fbGen: number             // 缓存代际
  
  // 快速路径标志
  _hasAutoMargin: boolean
  _hasPosition: boolean
  _hasPadding: boolean
  _hasBorder: boolean
  _hasMargin: boolean
}
```

#### Style 类型 (输入样式)

```typescript
type Style = {
  direction: Direction
  flexDirection: FlexDirection
  justifyContent: Justify
  alignItems: Align
  alignSelf: Align
  alignContent: Align
  flexWrap: Wrap
  overflow: Overflow
  display: Display
  positionType: PositionType
  
  flexGrow: number
  flexShrink: number
  flexBasis: Value
  
  // 9-edge 数组 (Edge 枚举索引)
  margin: Value[]
  padding: Value[]
  border: Value[]
  position: Value[]
  
  // 3-gutter 数组 (Gutter 枚举索引)
  gap: Value[]
  
  // 尺寸
  width: Value
  height: Value
  minWidth: Value
  minHeight: Value
  maxWidth: Value
  maxHeight: Value
}
```

#### Layout 类型 (计算结果)

```typescript
type Layout = {
  left: number
  top: number
  width: number
  height: number
  // 物理边值 (left, top, right, bottom)
  border: [number, number, number, number]
  padding: [number, number, number, number]
  margin: [number, number, number, number]
}
```

### 3.2 布局算法流程

```
calculateLayout(ownerWidth, ownerHeight, direction)
    │
    ├──► 重置性能计数器
    ├──► _generation++ (新布局代际)
    │
    └──► layoutNode(root, width, height, wMode, hMode, ownerW, ownerH, performLayout=true)
         │
         ├──► 【缓存检查】
         │    ├──► _hasL 检查 (相同输入)
         │    ├──► _cIn/_cOut 多槽位扫描
         │    └──► 命中则恢复缓存尺寸并返回
         │
         ├──► 【解析边距/填充/边框】
         │    └──► resolveEdges4Into() (优化热点)
         │
         ├──► 【应用样式尺寸约束】
         │    └──► boundAxis() 应用 min/max
         │
         ├──► 【叶子节点处理】
         │    ├──► 有 measureFunc: 调用测量回调
         │    └──► 无子节点: 使用 padding/border 尺寸
         │
         └──► 【容器节点处理 - Flexbox 核心】
              │
              ├──► 【STEP 1: 计算 flexBasis】
              │    ├──► 遍历流式子节点
              │    ├──► computeFlexBasis() - 递归测量
              │    └──► 多行换行处理 (wrap)
              │
              ├──► 【STEP 2-3: 弹性长度解析】
              │    ├──► resolveFlexibleLengths()
              │    │    └──► 多轮迭代分配空间
              │    └──► 测量交叉轴尺寸
              │
              ├──► 【STEP 4: 确定容器尺寸】
              │    └──► 应用 AtMost/Exactly/Undefined 模式
              │
              ├──► 【STEP 5: 定位子节点】
              │    ├──► align-content (多行对齐)
              │    ├──► justify-content (主轴对齐)
              │    ├──► align-items/align-self (交叉轴对齐)
              │    └──► 相对位置偏移
              │
              ├──► 【STEP 6: 绝对定位子节点】
              │    └──► layoutAbsoluteChild()
              │
              └──► 【写入缓存】
                   ├──► commitCacheOutputs()
                   └──► cacheWrite()
```

### 3.3 关键算法详解

#### 弹性长度解析 (resolveFlexibleLengths)

实现 CSS Flexbox 规范 §9.7 "Resolving Flexible Lengths":

```typescript
function resolveFlexibleLengths(
  children: Node[],
  availableInnerMain: number,
  totalFlexBasis: number,
  isMainRow: boolean,
  ownerW: number,
  ownerH: number,
): void {
  const n = children.length
  const frozen: boolean[] = new Array(n).fill(false)
  const initialFree = availableInnerMain - totalFlexBasis
  
  // 冻结不可伸缩项
  for (let i = 0; i < n; i++) {
    const c = children[i]!
    const clamped = boundAxis(c.style, isMainRow, c._flexBasis, ownerW, ownerH)
    const inflexible = !isDefined(availableInnerMain) ||
      (initialFree >= 0 ? c.style.flexGrow === 0 : c.style.flexShrink === 0)
    if (inflexible) {
      c._mainSize = Math.max(0, clamped)
      frozen[i] = true
    } else {
      c._mainSize = c._flexBasis
    }
  }
  
  // 迭代分配直到稳定
  for (let iter = 0; iter <= n; iter++) {
    // 1. 计算剩余空间
    // 2. 按 flex factor 分配
    // 3. 检测 min/max 约束违反
    // 4. 冻结违反节点，重新分配
  }
}
```

#### 缓存策略

**单槽位缓存** (`_hasL`/`_hasM`):
- 存储最近一次布局/测量的输入输出
- 适用于稳定场景，相同输入直接命中

**多槽位缓存** (`_cIn`/`_cOut`):
- 4 个槽位存储不同输入组合
- 处理滚动场景：脏祖先的 measure→layout 级联产生多种输入
- LRU 替换策略

**代际标记** (`_generation`):
- 每次 `calculateLayout` 递增
- 同代缓存视为新鲜（即使 isDirty_ 为 true）
- 跨代缓存需检查 isDirty_

### 3.4 枚举定义

```typescript
// src/native-ts/yoga-layout/enums.ts

export const FlexDirection = {
  Column: 0,        // 垂直排列
  ColumnReverse: 1, // 垂直反向
  Row: 2,           // 水平排列
  RowReverse: 3,    // 水平反向
} as const

export const Justify = {
  FlexStart: 0,     // 起始对齐
  Center: 1,        // 居中对齐
  FlexEnd: 2,       // 末尾对齐
  SpaceBetween: 3,  // 两端对齐
  SpaceAround: 4,   // 均匀分布(含半间距)
  SpaceEvenly: 5,   // 均匀分布(含全间距)
} as const

export const Align = {
  Auto: 0,          // 继承父级
  FlexStart: 1,     // 起始对齐
  Center: 2,        // 居中对齐
  FlexEnd: 3,       // 末尾对齐
  Stretch: 4,       // 拉伸填充
  Baseline: 5,      // 基线对齐
  SpaceBetween: 6,  // 两端对齐
  SpaceAround: 7,   // 均匀分布
  SpaceEvenly: 8,   // 均匀分布
} as const

export const Edge = {
  Left: 0,          // 左
  Top: 1,           // 上
  Right: 2,         // 右
  Bottom: 3,        // 下
  Start: 4,         // 起始(逻辑)
  End: 5,           // 末尾(逻辑)
  Horizontal: 6,    // 水平
  Vertical: 7,      // 垂直
  All: 8,           // 全部
} as const

export const MeasureMode = {
  Undefined: 0,     // 未定义(使用内在尺寸)
  Exactly: 1,       // 精确值
  AtMost: 2,        // 最大值限制
} as const

export const Display = {
  Flex: 0,          // Flex 容器
  None: 1,          // 不显示
  Contents: 2,      // 仅内容(盒子移除)
} as const

export const PositionType = {
  Static: 0,        // 静态定位
  Relative: 1,      // 相对定位
  Absolute: 2,      // 绝对定位
} as const
```

---

## 4. 关键代码路径与文件引用

### 4.1 完整调用链

```
【React 组件层】
src/components/Box.tsx / Text.tsx
    │
    ├──► 样式定义 (flexDirection, margin, padding 等)
    │
    └──► React.createElement(...)

【Reconciler 层】
src/ink/reconciler.ts
    │
    ├──► createInstance() → createNode() [dom.ts]
    ├──► commitUpdate() → applyStyles() [styles.ts]
    └──► resetAfterCommit() → onComputeLayout() [ink.tsx]

【DOM 层】
src/ink/dom.ts
    │
    ├──► createNode() → createLayoutNode() [engine.ts]
    ├──► appendChildNode() → yogaNode.insertChild()
    └──► measureTextNode() → yogaNode.setMeasureFunc()

【样式应用层】
src/ink/styles.ts
    │
    ├──► applyFlexStyles() → node.setFlexDirection/Grow/Shrink...
    ├──► applyDimensionStyles() → node.setWidth/Height...
    ├──► applyMarginStyles() → node.setMargin...
    └──► applyPaddingStyles() → node.setPadding...

【布局引擎适配层】
src/ink/layout/engine.ts
    │
    └──► createLayoutNode() → createYogaLayoutNode() [yoga.ts]

src/ink/layout/yoga.ts (YogaLayoutNode 适配器)
    │
    ├──► import Yoga from 'src/native-ts/yoga-layout/index.js'
    ├──► YogaLayoutNode.yoga: YogaNode (原生 Yoga 节点)
    ├──► 枚举映射: LayoutFlexDirection → FlexDirection
    └──► calculateLayout() → yoga.calculateLayout()

【核心实现层】
src/native-ts/yoga-layout/index.ts
    │
    ├──► Node 类定义
    ├──► layoutNode() 核心算法
    ├──► resolveFlexibleLengths() 弹性分配
    ├──► computeFlexBasis() 基础尺寸计算
    ├──► roundLayout() 像素对齐
    └──► getYogaCounters() 性能计数器

src/native-ts/yoga-layout/enums.ts
    └──► 所有 Yoga 枚举定义
```

### 4.2 关键文件清单

| 文件 | 行数 | 职责 |
|------|------|------|
| `src/native-ts/yoga-layout/index.ts` | 2578 | Flexbox 引擎完整实现 |
| `src/native-ts/yoga-layout/enums.ts` | 134 | 枚举类型定义 |
| `src/ink/layout/yoga.ts` | 308 | YogaLayoutNode 适配器 |
| `src/ink/layout/node.ts` | 152 | LayoutNode 接口定义 |
| `src/ink/layout/engine.ts` | 6 | 布局节点工厂 |
| `src/ink/layout/geometry.ts` | 97 | 几何类型工具 |
| `src/ink/styles.ts` | 771 | 样式应用到布局节点 |
| `src/ink/dom.ts` | 484 | DOM 节点与 Yoga 节点关联 |
| `src/ink/ink.tsx` | 1000+ | Ink 实例，布局触发 |
| `src/ink/reconciler.ts` | 512 | React 协调器集成 |

### 4.3 性能监控点

```typescript
// src/native-ts/yoga-layout/index.ts
export function getYogaCounters(): {
  visited: number      // layoutNode 调用次数
  measured: number     // measureFunc 调用次数
  cacheHits: number    // 缓存命中次数
  live: number         // 存活节点数
}

// 使用位置:
// - src/ink/ink.tsx: 记录每帧布局耗时
// - src/ink/reconciler.ts: COMMIT_LOG 调试输出
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
src/native-ts/yoga-layout/index.ts
    │
    ├──► import { ... } from './enums.js'  (同级目录)
    │
    └──► 无其他外部依赖 (纯算法实现)

src/native-ts/yoga-layout/enums.ts
    └──► 无依赖
```

### 5.2 调用方依赖

```
src/ink/layout/yoga.ts
    │
    ├──► import Yoga, { ... } from 'src/native-ts/yoga-layout/index.js'
    │
    └──► import { ... } from './node.js' (LayoutNode 接口)

src/ink/ink.tsx
    └──► import { getYogaCounters } from 'src/native-ts/yoga-layout/index.js'

src/ink/reconciler.ts
    └──► import { getYogaCounters } from 'src/native-ts/yoga-layout/index.js'
```

### 5.3 模块边界

| 边界 | 接口 | 说明 |
|------|------|------|
| 输入 | `Node` 类实例方法 | 样式设置、子节点操作 |
| 输出 | `layout` 对象 | 计算后的位置/尺寸 |
| 回调 | `MeasureFunction` | 文本测量等内在尺寸 |
| 监控 | `getYogaCounters()` | 性能统计 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| 缓存失效 bug | 布局错误、显示异常 | 代际标记 + 脏标记双重检查 |
| 浮点精度累积 | 像素级偏移 | `roundLayout()` 像素网格对齐 |
| 深层递归 | 栈溢出 (极深节点树) | 迭代算法为主，递归有限 |
| 未实现特性误用 | 静默失败或异常 | 文档明确标注，TypeScript 类型约束 |
| 性能退化 | 大节点树卡顿 | 缓存优化，脏标记减少重算 |

### 6.2 边界条件

| 边界 | 限制 | 处理策略 |
|------|------|----------|
| 缓存槽位 | 4 slots | LRU 替换，覆盖最常见场景 |
| 弹性迭代 | 最多 n 轮 (子节点数) | 保证收敛 |
| 尺寸约束 | min/max 优先级 | 后应用约束，可能覆盖 flex 结果 |
| 测量模式 | Undefined/Exactly/AtMost | 不同模式影响尺寸计算 |
| 像素缩放 | pointScaleFactor | 默认 1.0，影响 roundLayout |

### 6.3 改进建议

#### 短期优化

1. **缓存槽位动态扩展**
   - 当前固定 4 slots，深树场景可能不足
   - 建议：根据树深度动态调整

2. **增量布局**
   - 当前脏标记会向上传播到根
   - 建议：实现增量布局，仅影响局部

3. **Web Worker 支持**
   - 大布局计算可移至 Worker 避免阻塞主线程
   - 需要序列化/反序列化 Node 树

#### 中期重构

1. **aspect-ratio 支持**
   - CSS 新规范，图片/视频布局需要
   - 实现位置：`boundAxis()` 后应用比例约束

2. **RTL 支持**
   - 国际化需求
   - 需要修改 `leadingEdge()`/`trailingEdge()` 逻辑

3. **content-box 支持**
   - 当前仅支持 border-box
   - 需要调整尺寸计算顺序

#### 长期演进

1. **WASM 回退选项**
   - 提供原生 Yoga WASM 作为高性能选项
   - 运行时检测选择实现

2. **GPU 加速布局**
   - 超大规模节点树场景
   - 使用 WebGPU 并行计算

### 6.4 测试建议

当前未在仓库中发现针对 yoga-layout 的专项测试，建议添加：

```typescript
// 布局正确性测试
- Flexbox 规范符合性测试 (参考 W3C 测试套件)
- 边界条件测试 (min/max, auto margin, wrap)
- 绝对定位测试

// 性能测试
- 缓存命中率基准测试
- 大节点树性能测试 (1000+ 节点)
- 滚动场景性能测试

// 回归测试
- 与原生 Yoga WASM 输出对比
- 内存泄漏检测
- 脏标记传播正确性
```

---

## 7. 代码度量

| 指标 | 数值 |
|------|------|
| 总代码行数 | 2712 行 (index.ts) + 134 行 (enums.ts) = 2846 行 |
| 核心算法函数 | layoutNode (800+ 行), resolveFlexibleLengths (100+ 行) |
| 缓存相关代码 | ~200 行 (多槽位缓存实现) |
| 性能计数器 | 4 个计数器 (visited, measured, cacheHits, live) |
| 枚举类型 | 15 个枚举，约 80 个枚举值 |
| 公共 API 方法 | Node 类 50+ 方法 |

---

## 8. 参考文档

- [Yoga Layout 官方文档](https://www.yogalayout.dev/)
- [CSS Flexbox 规范 (W3C)](https://www.w3.org/TR/css-flexbox-1/)
- [Meta Yoga GitHub](https://github.com/facebook/yoga)
- [Ink 文档](https://github.com/vadimdemedes/ink)
