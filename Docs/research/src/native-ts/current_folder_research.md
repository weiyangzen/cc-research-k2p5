# src/native-ts 目录研究文档

## 1. 场景与职责

`src/native-ts` 目录是 Claude Code CLI 项目的**纯 TypeScript 原生模块移植层**，其核心职责是将原本由 Rust/C++ 实现的高性能原生模块功能，用纯 TypeScript 重新实现，以消除原生依赖、简化跨平台部署、降低构建复杂度。

### 1.1 架构定位

```
┌─────────────────────────────────────────────────────────────────┐
│                        调用方层                                  │
│  ┌──────────────┐  ┌──────────────────┐  ┌────────────────────┐ │
│  │ StructuredDiff│  │ Ink 布局引擎      │  │ 文件建议系统        │ │
│  │ (语法高亮)    │  │ (yoga.ts)        │  │ (fileSuggestions)  │ │
│  └──────┬───────┘  └────────┬─────────┘  └──────────┬─────────┘ │
└─────────┼──────────────────┼───────────────────────┼───────────┘
          │                  │                       │
          ▼                  ▼                       ▼
┌─────────────────────────────────────────────────────────────────┐
│                      适配/封装层                                 │
│  ┌─────────────────────┐  ┌────────────────────────────────────┐│
│  │ colorDiff.ts        │  │ yoga.ts (YogaLayoutNode 适配器)    ││
│  │ (color-diff-napi    │  │                                    ││
│  │  导入封装)          │  │                                    ││
│  └──────────┬──────────┘  └──────────────┬─────────────────────┘│
└─────────────┼────────────────────────────┼──────────────────────┘
              │                            │
              ▼                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                    src/native-ts 实现层                          │
│  ┌────────────────┐ ┌────────────────┐ ┌──────────────────────┐ │
│  │ color-diff/    │ │ file-index/    │ │ yoga-layout/         │ │
│  │ 语法高亮引擎    │ │ 模糊文件搜索    │ │ Flexbox 布局引擎     │ │
│  └────────────────┘ └────────────────┘ └──────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 设计动机

| 原生模块 (Rust/C++) | TypeScript 移植版 | 优势 |
|---------------------|-------------------|------|
| `color-diff-napi` (语法高亮) | `src/native-ts/color-diff` | 消除 ~50MB highlight.js 启动开销，避免 Windows CI GC 暂停 |
| `file-index-src` (nucleo 模糊搜索) | `src/native-ts/file-index` | 移除 Rust NAPI 依赖，纯 JS 实现可移植性 |
| `yoga-layout` (WASM/C++) | `src/native-ts/yoga-layout` | 消除 WASM 加载和线性内存管理复杂性 |

---

## 2. 功能点目的

### 2.1 color-diff - 语法高亮与 Diff 渲染

**文件**: `src/native-ts/color-diff/index.ts` (999 行)

**核心功能**:
- **语法高亮**: 基于 highlight.js 的纯 TS 实现，支持 190+ 语言语法
- **彩色 Diff 渲染**: 行级和词级差异可视化
- **多主题支持**: Monokai Extended (暗色)、GitHub (亮色)、ANSI 256 色
- **词级 Diff**: 基于 `diff` 包的 `diffArrays` 实现精细差异标注

**关键类**:
```typescript
class ColorDiff {
  render(themeName: string, width: number, dim: boolean): string[] | null
}

class ColorFile {
  render(themeName: string, width: number, dim: boolean): string[] | null
}
```

### 2.2 file-index - 模糊文件搜索

**文件**: `src/native-ts/file-index/index.ts` (370 行)

**核心功能**:
- **模糊匹配**: 基于 nucleo/fzf-v2 评分算法的纯 TS 实现
- **位图预过滤**: O(1) 字符存在性检查，提前排除不匹配路径
- **异步索引构建**: 分块构建避免阻塞主线程 (CHUNK_MS = 4ms)
- **Top-K 优化**: 维护排序数组避免全量排序

**核心算法**:
```typescript
// 评分常量 (nucleo-style)
const SCORE_MATCH = 16
const BONUS_BOUNDARY = 8      // 边界匹配奖励
const BONUS_CAMEL = 6         // 驼峰匹配奖励
const BONUS_CONSECUTIVE = 4   // 连续匹配奖励
const BONUS_FIRST_CHAR = 8    // 首字符匹配奖励
const PENALTY_GAP_START = 3   // 间隙起始惩罚
const PENALTY_GAP_EXTENSION = 1 // 间隙扩展惩罚
```

### 2.3 yoga-layout - Flexbox 布局引擎

**文件**: `src/native-ts/yoga-layout/index.ts` (2578 行)、`enums.ts` (134 行)

**核心功能**:
- **Flexbox 布局**: 完整实现 CSS Flexbox 规范子集
- **多遍布局缓存**: 4 槽位输入/输出缓存，显著提升滚动性能
- **脏标记传播**: 仅重新计算变更子树
- **测量函数支持**: 文本节点等内在尺寸测量

**支持的特性**:
- flex-direction (row/column + reverse)
- flex-grow / flex-shrink / flex-basis
- align-items / align-self / align-content
- justify-content (6 种值)
- margin / padding / border / gap
- width / height / min / max (point, percent, auto)
- position: relative / absolute
- display: flex / none / contents
- flex-wrap: wrap / wrap-reverse
- baseline 对齐

---

## 3. 具体技术实现

### 3.1 color-diff 渲染管线

```
输入: Hunk (oldStart, oldLines, newStart, newLines, lines[])
       │
       ▼
┌─────────────────┐
│ 1. 解析标记符    │ 识别 '+', '-', ' ' 行
│ parseMarker()   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ 2. 词级 Diff    │ findAdjacentPairs() + wordDiffStrings()
│ (可选)          │ 仅当 !dim 时执行
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ 3. 语法高亮     │ highlight.js 逐行处理
│ highlightLine() │ 支持 scope 到颜色映射
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ 4. 后处理       │ removeNewlines → applyBackground → wrapText
│                 │ → addLineNumber → addMarker
└────────┬────────┘
         │
         ▼
输出: ANSI 转义序列字符串数组
```

**词级 Diff 算法**:
```typescript
function wordDiffStrings(oldStr: string, newStr: string): [Range[], Range[]] {
  const oldTokens = tokenize(oldStr)  // 按单词/空白/标点分词
  const newTokens = tokenize(newStr)
  const ops = diffArrays(oldTokens, newTokens)
  
  // 变化阈值: 超过 40% 变化则退化为整行 diff
  if (changedLen / totalLen > CHANGE_THRESHOLD) return [[], []]
  
  return [oldRanges, newRanges]  // 返回变化字符范围
}
```

**主题系统**:
- 暗色主题: Monokai Extended 配色 (测量自 Rust 模块输出)
- 亮色主题: GitHub 配色
- ANSI 主题: 256 色终端兼容模式
- Daltonized 模式: 色觉辅助模式

### 3.2 file-index 搜索算法

**位图预过滤**:
```typescript
// 预计算: 每个路径的 a-z 字符存在位图
private indexPath(i: number): void {
  const lp = this.paths[i]!.toLowerCase()
  let bits = 0
  for (let j = 0; j < lp.length; j++) {
    const c = lp.charCodeAt(j)
    if (c >= 97 && c <= 122) bits |= 1 << (c - 97)
  }
  this.charBits[i] = bits
}

// 搜索时: O(1) 排除不含查询字符的路径
if ((charBits[i]! & needleBitmap) !== needleBitmap) continue
```

**评分计算**:
```typescript
function scoreBonusAt(path: string, pos: number, first: boolean): number {
  if (pos === 0) return first ? BONUS_FIRST_CHAR : 0
  const prevCh = path.charCodeAt(pos - 1)
  if (isBoundary(prevCh)) return BONUS_BOUNDARY
  if (isLower(prevCh) && isUpper(path.charCodeAt(pos))) return BONUS_CAMEL
  return 0
}
```

**异步构建**:
```typescript
loadFromFileListAsync(fileList: string[]): { queryable: Promise<void>, done: Promise<void> }
// - queryable: 第一块索引完成即可查询 (5-10ms)
// - done: 完整索引构建完成
```

### 3.3 yoga-layout 布局算法

**缓存策略** (关键性能优化):
```typescript
// Node 类中的缓存字段
_lW, _lH: number           // 布局缓存输入
_lOutW, _lOutH: number     // 布局缓存输出
_lWM, _lHM: MeasureMode    // 测量模式
_cIn: Float64Array         // 多槽位缓存输入 (4 slots × 8 values)
_cOut: Float64Array        // 多槽位缓存输出 (4 slots × 2 values)
_fbBasis: number           // flexBasis 缓存
_fbGen: number             // 缓存代际标记
```

**布局流程**:
```
calculateLayout()
    │
    ├──► layoutNode() [根节点]
         │
         ├──► 缓存检查 (sameGen || !isDirty)
         │
         ├──► 解析边距/填充/边框
         │
         ├──► 测量叶子节点 (measureFunc)
         │
         ├──► 流式子节点布局:
         │    ├──► 计算 flexBasis
         │    ├──► 分行 (wrap)
         │    ├──► 解析弹性长度 (grow/shrink)
         │    ├──► 测量交叉轴尺寸
         │    └──► 定位子节点 (justify + align)
         │
         ├──► 绝对定位子节点布局
         │
         └──► 写入缓存
```

**Flex 空间分配** (CSS 规范 §9.7):
```typescript
function resolveFlexibleLengths(
  children: Node[],
  availableInnerMain: number,
  totalFlexBasis: number,
  ...
): void {
  // 多轮迭代直到无约束违反
  for (let iter = 0; iter <= n; iter++) {
    // 1. 计算剩余空间
    // 2. 按 flex factor 分配
    // 3. 检测 min/max 约束违反
    // 4. 冻结违反节点，重新分配
  }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 color-diff 调用链

```
src/components/StructuredDiff.tsx
    │
    ├──► import { expectColorDiff } from './StructuredDiff/colorDiff.js'
    │
    └──► src/components/StructuredDiff/colorDiff.ts
         │
         ├──► import { ColorDiff, ColorFile } from 'color-diff-napi'
         │    (运行时通过构建配置映射到 src/native-ts/color-diff)
         │
         └──► 返回构造器或 null (基于 CLAUDE_CODE_SYNTAX_HIGHLIGHT 环境变量)

src/components/HighlightedCode.tsx
    │
    └──► import { expectColorFile } from './StructuredDiff/colorDiff.js'
```

**关键文件**:
| 文件 | 行数 | 职责 |
|------|------|------|
| `src/native-ts/color-diff/index.ts` | 999 | 纯 TS 语法高亮实现 |
| `src/components/StructuredDiff/colorDiff.ts` | 37 | NAPI 模块导入封装 |
| `src/components/StructuredDiff.tsx` | - | Diff 渲染组件 |
| `src/components/HighlightedCode.tsx` | - | 代码高亮组件 |

### 4.2 file-index 调用链

```
src/hooks/fileSuggestions.ts
    │
    ├──► import { FileIndex, CHUNK_MS, yieldToEventLoop } from '../native-ts/file-index/index.js'
    │
    ├──► getPathsForSuggestions() → FileIndex.search()
    │
    └──► 异步索引构建: loadFromFileListAsync()
```

**关键文件**:
| 文件 | 行数 | 职责 |
|------|------|------|
| `src/native-ts/file-index/index.ts` | 370 | 模糊搜索索引实现 |
| `src/hooks/fileSuggestions.ts` | ~800 | 文件建议系统 |

### 4.3 yoga-layout 调用链

```
src/ink/layout/yoga.ts
    │
    ├──► import Yoga, { ... } from 'src/native-ts/yoga-layout/index.js'
    │
    └──► YogaLayoutNode 类 (适配器模式)
         │
         ├──► 封装 yoga Node API
         │
         └──► 提供 LayoutNode 接口

src/ink/ink.tsx
    │
    └──► import { getYogaCounters } from 'src/native-ts/yoga-layout/index.js'
        (性能调试计数器)

src/ink/reconciler.ts
    │
    └──► import { getYogaCounters } from 'src/native-ts/yoga-layout/index.js'
```

**关键文件**:
| 文件 | 行数 | 职责 |
|------|------|------|
| `src/native-ts/yoga-layout/index.ts` | 2578 | Flexbox 引擎实现 |
| `src/native-ts/yoga-layout/enums.ts` | 134 | Yoga 枚举定义 |
| `src/ink/layout/yoga.ts` | 308 | YogaLayoutNode 适配器 |
| `src/ink/layout/node.ts` | - | LayoutNode 接口定义 |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 模块 | 用途 | 版本约束 |
|------|------|----------|
| `highlight.js` | 语法高亮核心 | 懒加载，避免启动开销 |
| `diff` | 词级 diff 算法 | `diffArrays` 函数 |
| `stringWidth` | Unicode 字符宽度计算 | 来自 `src/ink/stringWidth.js` |

### 5.2 环境变量

| 变量 | 模块 | 作用 |
|------|------|------|
| `CLAUDE_CODE_SYNTAX_HIGHLIGHT` | color-diff | 禁用语法高亮 (设为 falsy) |
| `BAT_THEME` | color-diff | 主题选择 (TS 版仅诊断用途) |
| `COLORTERM` | color-diff | 颜色模式检测 (`truecolor`/`24bit`) |

### 5.3 模块间依赖

```
src/native-ts/color-diff/index.ts
    │
    ├──► import { diffArrays } from 'diff'
    ├──► import { stringWidth } from '../../ink/stringWidth.js'
    └──► import { logError } from '../../utils/log.js'

src/native-ts/file-index/index.ts
    │
    └──► 无外部运行时依赖 (纯算法实现)

src/native-ts/yoga-layout/index.ts
    │
    ├──► import { ... } from './enums.js'
    └──► 无其他外部依赖
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### color-diff
| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| highlight.js 版本不匹配 | emitter shape 变化导致高亮失效 | 类型守卫检查 `hasRootNode()`，失败时降级为无高亮 |
| 大文件渲染性能 | 超长行/超大文件导致内存压力 | `wrapText()` 强制宽度限制，但无文件大小上限 |
| 主题不完全匹配 | TS 版与 Rust 版视觉输出差异 | 颜色值测量自 Rust 输出，但 hljs grammar 有差距 |

#### file-index
| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| 超大仓库索引时间 | 270k+ 文件可能阻塞 | 异步分块构建，每 4ms 让出事件循环 |
| 位图冲突 | 不同路径相同字符集导致误匹配 | 仅用于预过滤，最终精确匹配验证 |
| 大小写敏感查询 | 含大写字符时性能下降 | Smart case: 全小写时大小写不敏感 |

#### yoga-layout
| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| 缓存失效 bug | 脏标记传播不完整导致布局错误 | 多槽位缓存 + 代际标记 `_generation` |
| 浮点精度 | 像素对齐累积误差 | `roundLayout()` 像素网格对齐 |
| 未实现特性 | aspect-ratio, RTL, content-box | 文档明确标注，调用方需检查 |

### 6.2 边界条件

#### color-diff
- **最大行宽**: 终端宽度限制，超长行自动换行
- **变化阈值**: `CHANGE_THRESHOLD = 0.4`，超过 40% 变化退化为整行 diff
- **颜色模式**: `truecolor` > `color256` > `ansi` 自动降级

#### file-index
- **最大查询长度**: `MAX_QUERY_LEN = 64`，超长查询截断
- **Top-K 限制**: `limit` 参数控制返回结果数
- **测试文件惩罚**: 含 "test" 路径得分 ×1.05 (上限 1.0)

#### yoga-layout
- **缓存槽位**: `CACHE_SLOTS = 4`，超出时 LRU 替换
- **最大迭代**: `resolveFlexibleLengths` 最多 `n` 轮 (子节点数)
- **像素缩放**: `pointScaleFactor` 默认 1.0

### 6.3 改进建议

#### 短期优化
1. **color-diff**: 实现 `prefixContent` 语法状态延续 (当前仅 `void this.prefixContent`)
2. **file-index**: 添加文件大小/修改时间索引，支持更丰富的过滤条件
3. **yoga-layout**: 实现 `aspect-ratio` 支持 (CSS 新规范)

#### 中期重构
1. **统一缓存层**: 三个模块各自实现缓存，可提取通用缓存抽象
2. **Web Worker 支持**: file-index 和 yoga-layout 的计算密集型操作可移至 Worker
3. **增量索引**: file-index 支持文件系统监听增量更新

#### 长期演进
1. **WASM 回退**: yoga-layout 可考虑 WASM 实现平衡性能和包大小
2. **Tree-sitter 集成**: color-diff 可从 highlight.js 迁移到 Tree-sitter 获得更精确语法分析
3. **GPU 加速**: 大规模布局场景考虑 GPU 并行计算

### 6.4 测试建议

当前未在仓库中发现针对 native-ts 模块的自动化测试文件，建议添加:

```typescript
// 针对 color-diff
- 主题渲染快照测试
- 词级 diff 边界条件测试
- highlight.js 版本兼容性测试

// 针对 file-index
- 模糊匹配评分准确性测试
- 大文件列表性能基准测试
- 异步构建正确性测试

// 针对 yoga-layout
- Flexbox 规范符合性测试
- 缓存命中率监控
- 内存泄漏检测 (节点生命周期)
```

---

## 7. 代码度量

| 模块 | 代码行数 | 复杂度 | 维护优先级 |
|------|----------|--------|------------|
| color-diff | 999 | 中 (渲染管线复杂) | 高 (用户可见) |
| file-index | 370 | 低 (算法清晰) | 中 |
| yoga-layout | 2712 | 高 (布局引擎) | 高 (核心依赖) |
| **总计** | **~4081** | - | - |

---

## 8. 参考文档

- [highlight.js 文档](https://highlightjs.readthedocs.io/)
- [nucleo 模糊匹配](https://github.com/helix-editor/nucleo)
- [Yoga Layout 官方文档](https://www.yogalayout.dev/)
- [CSS Flexbox 规范](https://www.w3.org/TR/css-flexbox-1/)
