# markdown.ts 研究文档

## 场景与职责

`markdown.ts` 是 Claude Code 的 Markdown 渲染引擎，负责将模型输出的 Markdown 格式文本转换为终端可显示的格式化文本（带 ANSI 颜色代码）。它是对话界面的核心组件，支持：

1. **语法高亮**：代码块的语言特定高亮
2. **富文本格式**：粗体、斜体、标题、引用块、列表、表格
3. **超链接**：OSC 8 终端超链接（可点击的链接）
4. **GitHub 引用**：自动将 `owner/repo#123` 转换为可点击链接

该模块直接处理 Anthropic API 返回的消息内容，是用户体验的关键路径。

## 功能点目的

### 1. Markdown 解析与渲染流程

```
applyMarkdown(content, theme, highlight)
  ├─ configureMarked()           # 配置 marked 解析器
  ├─ stripPromptXMLTags(content) # 移除 prompt XML 标签
  ├─ marked.lexer()              # 解析为 token 数组
  ├─ formatToken()               # 递归格式化每个 token
  └─ join('').trim()             # 合并并清理
```

### 2. 支持的 Markdown 元素

| 元素 | 处理方式 |
|------|----------|
| `blockquote` | 左侧添加 `BLOCKQUOTE_BAR` (▌)，内容斜体 |
| `code` (fenced) | 调用 `highlight.highlight()` 语法高亮 |
| `codespan` (inline) | 使用 `color('permission', theme)` 着色 |
| `em` | `chalk.italic()` |
| `strong` | `chalk.bold()` |
| `heading` | h1 加粗斜体下划线，h2+ 加粗 |
| `hr` | `---` |
| `image` | 显示 URL（图片不在终端显示） |
| `link` | OSC 8 超链接（支持 `mailto:` 特殊处理） |
| `list` | 无序列表 `-`，有序列表数字/字母/罗马数字 |
| `table` | 计算列宽，对齐单元格 |
| `text` | 自动链接化 GitHub issue 引用 |

### 3. 特殊处理

**删除线禁用**：
```typescript
marked.use({
  tokenizer: {
    del() {
      return undefined  // 禁用 ~text~ 解析
    },
  },
})
```
**原因**：模型常用 `~` 表示"大约"（如 `~100`），而非删除线。

**列表编号层级**：
- 第1层：数字（1, 2, 3...）
- 第2层：字母（a, b, c...）
- 第3层：罗马数字（i, ii, iii...）
- 第4层+：数字

**GitHub 引用链接化**：
```typescript
const ISSUE_REF_PATTERN = /(^|[^\w./-])([A-Za-z0-9][\w-]*\/[A-Za-z0-9][\w.-]*)#(\d+)\b/g
```
匹配 `owner/repo#123` 格式，转换为 `https://github.com/owner/repo/issues/123`。

## 具体技术实现

### Token 递归格式化

```typescript
export function formatToken(
  token: Token,
  theme: ThemeName,
  listDepth = 0,
  orderedListNumber: number | null = null,
  parent: Token | null = null,
  highlight: CliHighlight | null = null,
): string
```

**参数说明**：
- `listDepth`：嵌套列表深度，影响缩进和编号格式
- `orderedListNumber`：有序列表当前序号
- `parent`：父 token，用于上下文判断（如是否在 link 内）
- `highlight`：语法高亮器实例

### 表格渲染算法

```typescript
case 'table': {
  // 1. 计算每列最大宽度（基于显示宽度，非字符数）
  const columnWidths = tableToken.header.map((header, index) => {
    let maxWidth = stringWidth(getDisplayText(header.tokens))
    for (const row of tableToken.rows) {
      const cellLength = stringWidth(getDisplayText(row[index]?.tokens))
      maxWidth = Math.max(maxWidth, cellLength)
    }
    return Math.max(maxWidth, 3)
  })

  // 2. 格式化表头、分隔符、数据行
  // 3. 根据 align 参数对齐单元格内容
}
```

### 文本对齐（padAligned）

```typescript
export function padAligned(
  content: string,
  displayWidth: number,    // 可见宽度（不含 ANSI 代码）
  targetWidth: number,     // 目标宽度
  align: 'left' | 'center' | 'right' | null,
): string
```

**关键**：使用 `stripAnsi()` 计算显示宽度，确保 ANSI 颜色代码不影响对齐。

## 关键代码路径与文件引用

### 核心实现
- `src/utils/markdown.ts` - 主要实现（381行）

### 依赖模块
- `marked` - Markdown 解析库
- `chalk` - ANSI 颜色代码生成
- `strip-ansi` - 移除 ANSI 代码计算显示宽度
- `src/components/design-system/color.js` - 主题颜色
- `src/constants/figures.js` - 特殊字符（BLOCKQUOTE_BAR）
- `src/ink/stringWidth.js` - 计算字符串显示宽度（处理宽字符）
- `src/ink/supports-hyperlinks.js` - 检测终端超链接支持
- `src/utils/hyperlink.js` - 生成 OSC 8 超链接
- `src/utils/cliHighlight.js` - 语法高亮接口
- `src/utils/messages.js` - `stripPromptXMLTags()`
- `src/utils/theme.js` - `ThemeName` 类型

### 调用方
- `src/components/Markdown.tsx` - React Markdown 组件
- `src/components/MarkdownTable.tsx` - 表格专用组件
- `src/components/permissions/AskUserQuestionPermissionRequest/PreviewBox.tsx` - 权限预览
- `src/utils/claudeCodeHints.ts` - 提示文本渲染
- `src/utils/computerUse/toolRendering.tsx` - 工具输出渲染
- `src/utils/claudeInChrome/toolRendering.tsx` - Chrome 集成渲染

## 依赖与外部交互

### 外部库
```typescript
import chalk from 'chalk'
import { marked, type Token, type Tokens } from 'marked'
import stripAnsi from 'strip-ansi'
```

### 内部依赖
```typescript
import { color } from '../components/design-system/color.js'
import { BLOCKQUOTE_BAR } from '../constants/figures.js'
import { stringWidth } from '../ink/stringWidth.js'
import { supportsHyperlinks } from '../ink/supports-hyperlinks.js'
import type { CliHighlight } from './cliHighlight.js'
import { createHyperlink } from './hyperlink.js'
import { stripPromptXMLTags } from './messages.js'
import type { ThemeName } from './theme.js'
```

## 风险、边界与改进建议

### 风险点

1. **性能问题**：
   - 每次消息都重新解析整个 Markdown
   - 长消息（如代码块）可能导致卡顿
   - 建议：添加虚拟滚动，只渲染可见区域

2. **XSS 风险**：
   - `token.text` 直接插入输出，如果包含恶意 ANSI 序列？
   - 实际：chalk 生成的代码是安全的，但用户输入的原始文本需要转义
   - 当前：marked 解析后的 text 应该已转义 HTML，但终端转义序列呢？

3. **内存泄漏**：
   - `markedConfigured` 是模块级变量，配置只执行一次
   - 如果 `configureMarked()` 抛出异常，`markedConfigured` 仍为 false，会重试

4. **表格渲染问题**：
   - 复杂表格（合并单元格）不支持
   - 超长内容可能导致终端换行混乱

### 边界情况

1. **空内容**：`applyMarkdown('', theme)` 返回空字符串
2. **纯文本**：无 Markdown 语法的内容原样返回（除 XML 标签剥离）
3. **不支持的 token 类型**：`def`, `del`, `html` 返回空字符串
4. **循环嵌套**：列表嵌套过深（>3）时编号回退到数字
5. **mailto 链接**：特殊处理，显示邮箱地址而非链接文本

### 改进建议

1. **增量渲染**：
   - 流式 Markdown 解析，边接收边渲染
   - 减少大消息的延迟

2. **缓存机制**：
   - 相同内容的渲染结果缓存
   - 适用于重复出现的系统提示

3. **更好的表格支持**：
   - 支持表格单元格内的 Markdown 格式
   - 支持表格标题

4. **图片处理**：
   - 当前只显示 URL，可考虑使用 iTerm2 图像协议显示图片

5. **可访问性**：
   - 为颜色编码添加文本描述（如 `[ERROR]` 前缀）
   - 支持色盲友好的主题

6. **配置化**：
   - 允许用户自定义 Markdown 渲染行为
   - 如禁用某些格式、自定义列表标记等

7. **测试覆盖**：
   - 添加更多边界情况的测试
   - 特别是表格对齐、列表嵌套、特殊字符处理
