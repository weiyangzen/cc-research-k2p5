# src/native-ts/color-diff 研究文档

## 1. 场景与职责

### 1.1 定位
`src/native-ts/color-diff` 是一个纯 TypeScript 实现的代码差异高亮渲染模块，是 Rust NAPI 模块 `vendor/color-diff-src` 的 TypeScript 移植版本。

### 1.2 核心职责
- **代码差异渲染**：将代码差异（diff）渲染为带语法高亮的 ANSI 转义序列
- **语法高亮**：使用 highlight.js 对代码进行语法高亮
- **词级差异**：使用 diff 包的 `diffArrays` 实现精细的词级差异高亮
- **主题支持**：支持多种主题（dark/light/ansi/daltonized）

### 1.3 使用场景
- 终端环境下的代码差异展示（如 `git diff` 输出美化）
- 文件内容展示（`ColorFile` 类）
- 结构化差异展示（`StructuredDiff` 组件）
- 主题选择器中的预览展示

---

## 2. 功能点目的

### 2.1 ColorDiff 类
负责渲染代码差异块（Hunk），提供以下功能：
- 解析 diff hunk 格式（`+` 添加行，`-` 删除行，` ` 上下文行）
- 对新增行进行语法高亮（删除行通常不高亮，避免视觉干扰）
- 词级差异高亮（识别行内具体变更的单词）
- 行号显示和标记符（+/-）
- 文本自动换行

### 2.2 ColorFile 类
负责渲染完整文件内容：
- 对文件内容进行语法高亮
- 行号显示
- 支持指定宽度自动换行

### 2.3 主题系统
支持以下主题变体：
- `dark` / `light`：标准暗色/亮色主题
- `dark-daltonized` / `light-daltonized`：色盲友好主题（使用蓝色/黄色代替红绿）
- `dark-ansi` / `light-ansi`：仅使用 ANSI 16 色

### 2.4 词级差异（Word Diff）
通过对比相邻的删除/新增行，识别具体的变更单词范围，实现更精细的差异展示。

---

## 3. 具体技术实现

### 3.1 核心数据结构

```typescript
// 差异块定义
export type Hunk = {
  oldStart: number    // 旧文件起始行号
  oldLines: number    // 旧文件行数
  newStart: number    // 新文件起始行号
  newLines: number    // 新文件行数
  lines: string[]     // 差异行内容（前缀 +/-/ ）
}

// 颜色定义（RGBA）
type Color = { r: number; g: number; b: number; a: number }

// 样式定义
type Style = { foreground: Color; background: Color }

// 带样式的文本块
type Block = [Style, string]

// 主题定义
type Theme = {
  addLine: Color           // 新增行背景
  addWord: Color           // 新增词背景
  addDecoration: Color     // 新增标记颜色
  deleteLine: Color        // 删除行背景
  deleteWord: Color        // 删除词背景
  deleteDecoration: Color  // 删除标记颜色
  foreground: Color        // 默认前景色
  background: Color        // 默认背景色
  scopes: Record<string, Color>  // 语法作用域颜色映射
}
```

### 3.2 关键流程

#### 3.2.1 ColorDiff.render() 渲染流程

```
1. 检测颜色模式（truecolor/color256/ansi）
2. 构建主题（根据 themeName）
3. 检测编程语言（通过文件路径和首行内容）
4. 计算最大行号宽度
5. 第一遍处理：解析每行的标记和行号
   - 解析 +/-/ 标记
   - 计算旧/新文件行号
6. 词级差异计算（如果不是 dim 模式）
   - 找出相邻的删除/新增行对
   - 使用 diffArrays 计算词级差异
   - 过滤掉变更比例超过阈值（40%）的结果
7. 第二遍处理：逐行渲染
   - 语法高亮（新增行）
   - 应用词级差异背景色
   - 文本换行处理
   - 添加行号和标记
   - 转换为 ANSI 转义序列
```

#### 3.2.2 语法高亮流程

```
1. 延迟加载 highlight.js（首次渲染时才加载）
2. 根据文件路径/扩展名/Shebang 检测语言
3. 调用 highlight.js 进行高亮
4. 遍历高亮结果树（rootNode），提取作用域和文本
5. 根据作用域映射到主题颜色
   - 特殊处理 storage 关键字（const/let/function 等）
6. 返回 Block[] 数组
```

#### 3.2.3 词级差异算法

```typescript
// 1. 分词：将文本分割为单词、空白、标点
tokenize(text: string): string[]
// 规则：\p{L}\p{N}_ 为单词，\s 为空白，其他单个字符

// 2. 找出相邻的删除/新增行对
findAdjacentPairs(markers: Marker[]): [number, number][]

// 3. 使用 diffArrays 计算差异
wordDiffStrings(oldStr: string, newStr: string): [Range[], Range[]]

// 4. 过滤：如果变更比例超过 40%，忽略词级差异
if (changedLen / totalLen > CHANGE_THRESHOLD) return [[], []]
```

### 3.3 颜色处理

#### 3.3.1 RGB 到 ANSI 256 转换
```typescript
// 使用 ansi_colours 算法的移植版本
// 6x6x6 色立方 + 24 级灰度
function ansi256FromRgb(r: number, g: number, b: number): number
```

#### 3.3.2 颜色转 ANSI 转义序列
```typescript
function colorToEscape(c: Color, fg: boolean, mode: ColorMode): string
// alpha=0: 调色板索引（存储在 r 中）
// alpha=1: 终端默认色
// truecolor: \x1b[38;2;r;g;bm
// color256: \x1b[38;5;idxm
```

### 3.4 文本换行处理

```typescript
function wrapText(h: Highlight, width: number, theme: Theme): void
// 使用 stringWidth 计算显示宽度（正确处理 Unicode 和 ANSI）
// 按码点逐个分割，处理 surrogate pairs
// 对变更行填充背景色至行尾
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块入口
- **文件**: `src/native-ts/color-diff/index.ts`
- **导出**:
  - `ColorDiff` 类 - 差异渲染
  - `ColorFile` 类 - 文件渲染
  - `getSyntaxTheme()` - 获取语法主题信息
  - `getNativeModule()` - 获取原生模块兼容 API
  - `__test` - 测试导出

### 4.2 调用方

| 调用方 | 用途 |
|--------|------|
| `src/components/StructuredDiff/colorDiff.ts` | 封装层，提供环境检查 |
| `src/components/StructuredDiff.tsx` | 渲染结构化差异 |
| `src/components/HighlightedCode.tsx` | 渲染高亮代码 |
| `src/components/ThemePicker.tsx` | 主题选择器预览 |

### 4.3 被调用方/依赖

| 依赖 | 用途 |
|------|------|
| `diff` 包 | `diffArrays` 用于词级差异计算 |
| `highlight.js` | 语法高亮（延迟加载） |
| `src/ink/stringWidth.ts` | Unicode 字符串宽度计算 |
| `src/utils/log.ts` | 错误日志记录 |

### 4.4 关键代码段

#### 4.4.1 延迟加载 highlight.js
```typescript
// 第 24-43 行
// 避免在模块加载时立即加载 highlight.js（约 50MB，100-200ms）
let cachedHljs: HLJSApi | null = null
function hljs(): HLJSApi {
  if (cachedHljs) return cachedHljs
  const mod = require('highlight.js')
  cachedHljs = 'default' in mod && mod.default ? mod.default : mod
  return cachedHljs!
}
```

#### 4.4.2 词级差异计算
```typescript
// 第 604-636 行
function wordDiffStrings(oldStr: string, newStr: string): [Range[], Range[]] {
  const oldTokens = tokenize(oldStr)
  const newTokens = tokenize(newStr)
  const ops = diffArrays(oldTokens, newTokens)
  // ... 计算变更范围
  if (changedLen / totalLen > CHANGE_THRESHOLD) {
    return [[], []]  // 变更太多，忽略词级差异
  }
  return [oldRanges, newRanges]
}
```

#### 4.4.3 语法高亮作用域颜色映射
```typescript
// 第 190-280 行
// MONOKAI_SCOPES 和 GITHUB_SCOPES 定义了 highlight.js 作用域到颜色的映射
// 特殊处理 storage 关键字（const/let/function 等）
const STORAGE_KEYWORDS = new Set([
  'const', 'let', 'var', 'function', 'class', 'type', 'interface', ...
])
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖包

| 包名 | 用途 | 加载方式 |
|------|------|----------|
| `diff` | 词级差异计算 | 静态导入 |
| `highlight.js` | 语法高亮 | 延迟 require |

### 5.2 项目内部依赖

| 模块 | 用途 |
|------|------|
| `src/ink/stringWidth.ts` | Unicode 字符串宽度计算（正确处理 emoji、CJK） |
| `src/utils/log.ts` | 错误日志记录（logError） |

### 5.3 环境变量

| 变量 | 用途 |
|------|------|
| `COLORTERM` | 检测 truecolor 支持（`truecolor` 或 `24bit`） |
| `CLAUDE_CODE_SYNTAX_HIGHLIGHT` | 禁用语法高亮（设为 `0`/`false`/`no`） |
| `BAT_THEME` | 主题选择（当前为 stub，未实际使用） |

### 5.4 与原生模块的兼容性

该模块 API 与 Rust NAPI 模块 `vendor/color-diff-src/index.d.ts` 完全兼容：
- `ColorDiff` 类构造函数和 `render()` 方法签名一致
- `ColorFile` 类构造函数和 `render()` 方法签名一致
- `getSyntaxTheme()` 返回值类型一致

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 highlight.js 版本兼容性
- **风险**: highlight.js 10.x 使用 `kind`，11.x 使用 `scope`，代码中虽然做了兼容处理，但 emitter 结构可能变化
- **代码**: 第 491-534 行的 `hasRootNode` 检查和错误处理
- **缓解**: 已添加类型守卫和错误日志，emitter 结构不匹配时优雅降级为无高亮

#### 6.1.2 内存占用
- **风险**: highlight.js 完整包约 50MB，虽然延迟加载，但仍会增加进程内存占用
- **代码**: 第 24-32 行的注释说明
- **缓解**: 延迟加载策略，仅在首次渲染时加载

#### 6.1.3 词级差异阈值
- **风险**: 40% 的变更阈值（`CHANGE_THRESHOLD`）是硬编码的，可能不适合所有场景
- **代码**: 第 546 行

### 6.2 边界情况

#### 6.2.1 语言检测
- 通过文件扩展名、文件名（Dockerfile/Makefile 等）、Shebang 检测
- 无法检测时返回 `null`，不进行语法高亮
- 第 422-451 行

#### 6.2.2 极端宽度
- 当 gutter 宽度超过可用宽度时，会跳过 gutter 分割
- 第 59-60 行（StructuredDiff.tsx 中的防御性检查）

#### 6.2.3 空内容处理
- `ColorFile` 会移除末尾空行（由尾随换行符产生）
- 第 948-949 行

### 6.3 改进建议

#### 6.3.1 性能优化
1. **语言检测缓存**: 当前每次渲染都重新检测语言，可以缓存结果
2. **高亮结果缓存**: 相同内容的多次高亮可以缓存（当前在调用方 StructuredDiff.tsx 中缓存）
3. **增量渲染**: 大文件差异可以只渲染可见区域

#### 6.3.2 功能增强
1. **更多主题**: 当前仅支持 Monokai 和 GitHub 主题，可以添加更多选择
2. **可配置阈值**: 词级差异的 40% 阈值可以改为可配置
3. **BAT_THEME 支持**: 当前为 stub，可以实现完整的 bat 主题支持

#### 6.3.3 代码质量
1. **测试覆盖**: 当前仅通过 `__test` 导出内部函数，建议添加完整测试套件
2. **类型安全**: highlight.js 的 emitter 结构检查可以更加严格
3. **错误处理**: 某些边界情况（如极端长的行）可能需要更多防御性处理

### 6.4 与 Rust 版本的差异

| 特性 | Rust 版本 | TS 版本 |
|------|-----------|---------|
| 语法高亮 | syntect + bat | highlight.js |
| 词级差异 | similar crate | diff npm 包 |
| 性能 | 原生，更快 | 纯 JS，稍慢 |
| 内存 | 独立进程 | 同进程 |
| BAT_THEME | 完整支持 | Stub |
| 作用域精度 | 更精细 | 较粗（hljs 限制）|

### 6.5 监控建议

建议在生产环境中监控以下指标：
1. 渲染耗时（大文件差异）
2. highlight.js 加载时间和内存占用
3. 词级差异命中率（被阈值过滤的比例）
4. 语法高亮失败率（emitter 结构不匹配的情况）
