# src/commands/diff 深度研究文档

## 1. 场景与职责

### 1.1 模块定位
`src/commands/diff` 是 Claude Code CLI 的 **Diff 查看命令模块**，负责实现 `/diff` 斜杠命令。该命令允许用户在终端内查看：
- **当前工作区的未提交 Git 变更**（`git diff HEAD`）
- **按轮次（Turn）查看文件修改历史**（基于对话消息提取的文件编辑记录）

### 1.2 使用场景
| 场景 | 描述 |
|------|------|
| 代码审查 | 用户想快速查看当前工作区有哪些未提交的修改 |
| 对话回溯 | 用户想查看某一轮对话中具体修改了哪些文件 |
| 变更确认 | 在提交前确认所有修改内容 |
| 历史追溯 | 查看之前的某轮对话对文件做了哪些具体变更 |

### 1.3 核心职责
1. **命令入口**：提供 `/diff` 命令注册和调用入口
2. **UI 渲染**：基于 Ink（React for Terminal）渲染 Diff 查看对话框
3. **数据源聚合**：整合 Git 工作区差异和对话历史中的文件编辑记录
4. **交互导航**：支持键盘导航切换文件、切换轮次、查看详情

---

## 2. 功能点目的

### 2.1 功能清单

| 功能点 | 目的 | 优先级 |
|--------|------|--------|
| Git Diff 展示 | 显示当前工作区相对于 HEAD 的变更 | P0 |
| Turn Diff 展示 | 显示对话历史中每轮的文件修改 | P0 |
| 文件列表导航 | 支持上下键选择文件，Enter 查看详情 | P0 |
| 轮次切换 | 支持左右键切换不同轮次/当前 Git 状态 | P0 |
| 语法高亮 | 对代码文件进行语法高亮显示 | P1 |
| 单词级 Diff | 在行内高亮显示具体变更的单词 | P1 |
| 大文件处理 | 对超过 1MB 的 diff 进行截断提示 | P1 |
| 二进制文件检测 | 对二进制文件显示特殊提示 | P2 |
| 未跟踪文件 | 显示新增但未加入 Git 的文件 | P2 |

### 2.2 用户交互流程

```
用户输入 /diff
    ↓
显示 DiffDialog 对话框
    ↓
默认显示"当前未提交变更"（Current）
    ↓
用户可：
  - ↑/↓ 选择文件
  - ←/→ 切换轮次（如果有历史编辑）
  - Enter 查看选中文件的 Diff 详情
  - Esc 关闭对话框
```

---

## 3. 具体技术实现

### 3.1 模块结构

```
src/commands/diff/
├── index.ts          # 命令注册入口
└── diff.tsx          # 命令调用实现（加载 DiffDialog）

src/components/diff/
├── DiffDialog.tsx    # 主对话框组件（整合数据源、处理导航）
├── DiffFileList.tsx  # 文件列表组件（虚拟滚动、选择状态）
└── DiffDetailView.tsx # Diff 详情组件（调用 StructuredDiff 渲染）

src/hooks/
├── useDiffData.ts    # 获取 Git Diff 数据的 Hook
└── useTurnDiffs.ts   # 从消息历史提取 Turn Diff 的 Hook

src/utils/
├── diff.ts           # Diff 计算工具（基于 'diff' 库）
└── gitDiff.ts        # Git 命令执行和解析工具

src/components/
├── StructuredDiff.tsx           # 语法高亮 Diff 渲染组件
└── StructuredDiff/
    ├── colorDiff.ts             # 颜色差异模块接口
    └── Fallback.tsx             # 降级 Diff 渲染（单词级高亮）

src/native-ts/color-diff/
└── index.ts          # TypeScript 版 color-diff（语法高亮实现）
```

### 3.2 关键流程

#### 3.2.1 命令调用流程

```typescript
// src/commands/diff/index.ts
export default {
  type: 'local-jsx',
  name: 'diff',
  description: 'View uncommitted changes and per-turn diffs',
  load: () => import('./diff.js'),
} satisfies Command

// src/commands/diff/diff.tsx
export const call: LocalJSXCommandCall = async (onDone, context) => {
  const { DiffDialog } = await import('../../components/diff/DiffDialog.js');
  return <DiffDialog messages={context.messages} onDone={onDone} />;
};
```

#### 3.2.2 数据获取流程

**Git Diff 数据流：**
```typescript
// src/hooks/useDiffData.ts
export function useDiffData(): DiffData {
  // 1. 调用 fetchGitDiff() 获取统计信息
  // 2. 调用 fetchGitDiffHunks() 获取详细 hunks
  // 3. 合并数据并检测大文件/截断状态
}
```

**Turn Diff 数据流：**
```typescript
// src/hooks/useTurnDiffs.ts
export function useTurnDiffs(messages: Message[]): TurnDiff[] {
  // 1. 遍历消息历史
  // 2. 识别用户消息（非工具结果）作为轮次起点
  // 3. 收集该轮次中的 FileEditTool/FileWriteTool 结果
  // 4. 生成每轮的文件修改统计和 hunks
}
```

#### 3.2.3 渲染流程

```
DiffDialog
├── 数据源选择（Current / Turn N）
├── DiffFileList（文件列表）
│   ├── 虚拟滚动（最多显示 5 个文件）
│   └── 文件状态（新增/删除行数、二进制、未跟踪）
└── DiffDetailView（详情视图）
    ├── 文件路径标题
    ├── StructuredDiff（语法高亮渲染）
    │   ├── color-diff-napi（原生 Rust 模块）
    │   └── 或 native-ts/color-diff（TS 降级实现）
    └── 降级：StructuredDiffFallback（单词级 diff）
```

### 3.3 数据结构

#### 3.3.1 Git Diff 相关

```typescript
// src/utils/gitDiff.ts
export type GitDiffStats = {
  filesCount: number
  linesAdded: number
  linesRemoved: number
}

export type PerFileStats = {
  added: number
  removed: number
  isBinary: boolean
  isUntracked?: boolean
}

export type GitDiffResult = {
  stats: GitDiffStats
  perFileStats: Map<string, PerFileStats>
  hunks: Map<string, StructuredPatchHunk[]>
}
```

#### 3.3.2 Turn Diff 相关

```typescript
// src/hooks/useTurnDiffs.ts
export type TurnFileDiff = {
  filePath: string
  hunks: StructuredPatchHunk[]
  isNewFile: boolean
  linesAdded: number
  linesRemoved: number
}

export type TurnDiff = {
  turnIndex: number
  userPromptPreview: string
  timestamp: string
  files: Map<string, TurnFileDiff>
  stats: {
    filesChanged: number
    linesAdded: number
    linesRemoved: number
  }
}
```

#### 3.3.3 Diff 数据（UI 使用）

```typescript
// src/hooks/useDiffData.ts
export type DiffFile = {
  path: string
  linesAdded: number
  linesRemoved: number
  isBinary: boolean
  isLargeFile: boolean
  isTruncated: boolean
  isNewFile?: boolean
  isUntracked?: boolean
}

export type DiffData = {
  stats: GitDiffStats | null
  files: DiffFile[]
  hunks: Map<string, StructuredPatchHunk[]>
  loading: boolean
}
```

### 3.4 协议与命令

#### 3.4.1 Git 命令执行

```typescript
// src/utils/gitDiff.ts

// 1. 快速统计（O(1) 内存）
git --no-optional-locks diff HEAD --shortstat

// 2. 详细统计
git --no-optional-locks diff HEAD --numstat

// 3. 获取 diff hunks
git --no-optional-locks diff HEAD

// 4. 获取未跟踪文件
git --no-optional-locks ls-files --others --exclude-standard

// 5. 单文件 diff（用于 IDE 集成）
git --no-optional-locks diff <merge-base> -- <filepath>
```

#### 3.4.2 瞬态 Git 状态检测

```typescript
// 在 merge/rebase/cherry-pick/revert 期间跳过 diff 计算
const transientFiles = [
  'MERGE_HEAD',
  'REBASE_HEAD', 
  'CHERRY_PICK_HEAD',
  'REVERT_HEAD',
]
```

### 3.5 关键算法

#### 3.5.1 Diff 计算（基于 'diff' npm 库）

```typescript
// src/utils/diff.ts
export function getPatchFromContents({
  filePath,
  oldContent,
  newContent,
  ignoreWhitespace = false,
  singleHunk = false,
}: {
  filePath: string
  oldContent: string
  newContent: string
  ignoreWhitespace?: boolean
  singleHunk?: boolean
}): StructuredPatchHunk[] {
  const result = structuredPatch(
    filePath,
    filePath,
    escapeForDiff(oldContent),
    escapeForDiff(newContent),
    undefined,
    undefined,
    {
      ignoreWhitespace,
      context: singleHunk ? 100_000 : CONTEXT_LINES,
      timeout: DIFF_TIMEOUT_MS,
    },
  )
  // ...
}
```

#### 3.5.2 单词级 Diff 算法

```typescript
// src/components/StructuredDiff/Fallback.tsx
function calculateWordDiffs(oldText: string, newText: string): DiffPart[] {
  return diffWordsWithSpace(oldText, newText, { ignoreCase: false })
}

// 变更率阈值（超过则使用整行高亮）
const CHANGE_THRESHOLD = 0.4
```

#### 3.5.3 语法高亮缓存策略

```typescript
// src/components/StructuredDiff.tsx
const RENDER_CACHE = new WeakMap<StructuredPatchHunk, Map<string, CachedRender>>()

// 缓存键包含：theme|width|dim|gutterWidth|firstLine|filePath
// 每个 hunk 最多缓存 4 个变体（防止终端缩放时内存泄漏）
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心调用链

```
用户输入 /diff
  ↓
src/commands.ts:274 diff 命令注册
  ↓
src/commands/diff/index.ts 命令定义
  ↓
src/commands/diff/diff.tsx:call 加载 DiffDialog
  ↓
src/components/diff/DiffDialog.tsx
  ├── src/hooks/useDiffData.ts 获取 Git Diff
  │   └── src/utils/gitDiff.ts:fetchGitDiff()
  │       ├── execFileNoThrow(git, ['diff', 'HEAD', '--shortstat'])
  │       ├── execFileNoThrow(git, ['diff', 'HEAD', '--numstat'])
  │       └── execFileNoThrow(git, ['ls-files', '--others', '--exclude-standard'])
  ├── src/hooks/useTurnDiffs.ts 获取 Turn Diff
  │   └── 遍历 context.messages 提取 FileEditTool/FileWriteTool 结果
  ├── src/components/diff/DiffFileList.tsx 渲染文件列表
  └── src/components/diff/DiffDetailView.tsx 渲染 Diff 详情
      └── src/components/StructuredDiff.tsx 语法高亮渲染
          ├── src/components/StructuredDiff/colorDiff.ts 获取 ColorDiff 类
          │   └── color-diff-napi (Rust NAPI) 或
          │   └── src/native-ts/color-diff/index.ts (TS 降级)
          └── src/components/StructuredDiff/Fallback.tsx 降级渲染
```

### 4.2 关键文件索引

| 文件路径 | 职责 | 行数 |
|---------|------|------|
| `src/commands/diff/index.ts` | 命令注册入口 | 8 |
| `src/commands/diff/diff.tsx` | 命令调用实现 | 9 |
| `src/components/diff/DiffDialog.tsx` | 主对话框组件 | 383 |
| `src/components/diff/DiffFileList.tsx` | 文件列表渲染 | 292 |
| `src/components/diff/DiffDetailView.tsx` | Diff 详情渲染 | 281 |
| `src/hooks/useDiffData.ts` | Git Diff 数据获取 | 110 |
| `src/hooks/useTurnDiffs.ts` | Turn Diff 数据提取 | 213 |
| `src/utils/diff.ts` | Diff 计算工具 | 177 |
| `src/utils/gitDiff.ts` | Git 命令封装 | 532 |
| `src/components/StructuredDiff.tsx` | 语法高亮 Diff 组件 | 190 |
| `src/components/StructuredDiff/Fallback.tsx` | 降级 Diff 渲染 | 487 |
| `src/native-ts/color-diff/index.ts` | TS 版语法高亮实现 | 999 |
| `src/keybindings/schema.ts` | 按键绑定 schema（含 DiffDialog 上下文） | 236 |
| `src/keybindings/defaultBindings.ts` | 默认按键绑定（含 diff:* 动作） | 340 |

### 4.3 关键常量

```typescript
// src/utils/gitDiff.ts
const GIT_TIMEOUT_MS = 5000
const MAX_FILES = 50                    // 最多显示文件数
const MAX_DIFF_SIZE_BYTES = 1_000_000   // 1MB diff 大小限制
const MAX_LINES_PER_FILE = 400          // 每文件最大行数（GitHub 限制）
const MAX_FILES_FOR_DETAILS = 500       // 超过则跳过详情

// src/utils/diff.ts
const CONTEXT_LINES = 3
const DIFF_TIMEOUT_MS = 5_000

// src/hooks/useDiffData.ts
const MAX_LINES_PER_FILE = 400

// src/components/diff/DiffFileList.tsx
const MAX_VISIBLE_FILES = 5             // 虚拟滚动窗口大小
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 | 类型 |
|------|------|------|
| `diff` | 统一 diff 格式解析和生成 | npm 库 |
| `color-diff-napi` | Rust NAPI 语法高亮模块（首选） | 原生模块 |
| `highlight.js` | TS 降级方案的语法高亮 | npm 库 |
| `figures` | 终端特殊字符（如指针符号） | npm 库 |

### 5.2 内部依赖

| 模块 | 用途 |
|------|------|
| `src/ink.ts` | Ink 组件（Box, Text, RawAnsi, NoSelect 等） |
| `src/hooks/useTerminalSize.ts` | 获取终端尺寸 |
| `src/keybindings/useKeybinding.ts` | 键盘绑定处理 |
| `src/context/overlayContext.ts` | 注册覆盖层 |
| `src/utils/execFileNoThrow.ts` | 安全执行 shell 命令 |
| `src/utils/git.ts` | Git 环境检测 |

### 5.3 与 IDE 的交互

```typescript
// src/hooks/useDiffInIDE.ts
// 当配置了 IDE 集成时，Diff 可以在 IDE 中打开

async function showDiffInIDE(
  file_path: string,
  edits: FileEdit[],
  toolUseContext: ToolUseContext,
  tabName: string,
): Promise<{ oldContent: string; newContent: string }> {
  // 1. 读取原文件内容
  // 2. 调用 IDE RPC: openDiff
  // 3. 等待用户操作（保存/关闭/拒绝）
  // 4. 返回最终内容
}
```

### 5.4 按键绑定

```typescript
// src/keybindings/defaultBindings.ts
{
  context: 'DiffDialog',
  bindings: {
    escape: 'diff:dismiss',
    left: 'diff:previousSource',
    right: 'diff:nextSource', 
    up: 'diff:previousFile',
    down: 'diff:nextFile',
    enter: 'diff:viewDetails',
  },
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|---------|
| 超大 diff 内存溢出 | 加载数百 MB diff 时崩溃 | 1MB 文件限制、500 文件限制、shortstat 预检 |
| Git 命令超时 | 网络文件系统或超大仓库时 | 5 秒超时、优雅降级 |
| 瞬态 Git 状态 | merge/rebase 时显示错误变更 | 检测 MERGE_HEAD 等文件并跳过 |
| 语法高亮模块缺失 | 降级到 Fallback 渲染 | 内置 TS 版 color-diff 作为降级 |
| V8 切片字符串内存泄漏 | 大 diff 行保持父字符串引用 | 使用 `'' + line` 强制复制 |

### 6.2 边界情况

1. **非 Git 仓库**：`fetchGitDiff()` 返回 `null`，UI 显示 "Working tree is clean"
2. **无变更文件**：显示空状态提示
3. **二进制文件**：显示 "Binary file" 提示，不展示内容
4. **未跟踪文件**：显示 "untracked" 提示，建议运行 `git add`
5. **大文件（>1MB）**：显示 "Large file modified" 提示
6. **截断文件（>400 行）**：显示 "(truncated)" 提示
7. **单文件多轮次编辑**：Turn Diff 会累加同一文件的多个 hunks

### 6.3 改进建议

#### 6.3.1 性能优化
- **增量加载**：目前 hunks 是一次性加载，可考虑虚拟滚动时按需加载
- **Web Worker**：大 diff 计算可移至 worker 线程避免阻塞 UI
- **更智能的缓存**：目前缓存基于 hunk 对象引用，可考虑基于内容哈希

#### 6.3.2 功能增强
- **搜索功能**：在 diff 内容中支持搜索
- **行号跳转**：支持跳转到指定行号
- **Side-by-side 模式**：支持并排 diff 视图
- **Git blame 集成**：显示每行的最后修改者
- **Patch 导出**：支持导出当前 diff 为 patch 文件

#### 6.3.3 可访问性
- **屏幕阅读器支持**：为 diff 内容添加更多 ARIA 标签
- **高对比度模式**：增强色盲用户的 diff 识别
- **键盘导航增强**：支持更多 Vim 风格快捷键

#### 6.3.4 代码质量
- **测试覆盖**：目前缺乏针对 DiffDialog 的集成测试
- **类型安全**：部分 `any` 类型可进一步细化
- **错误边界**：添加 React Error Boundary 防止渲染错误崩溃

### 6.4 技术债务

1. **React Compiler 注释**：DiffDialog 和子组件包含大量 `_c` 缓存数组操作，由 React Compiler 自动生成，人工维护困难
2. **Source Map**：编译后的文件包含内联 source map，增加文件体积
3. **重复逻辑**：`useDiffData` 和 `useTurnDiffs` 都有类似的文件状态检测逻辑
4. **魔法数字**：多处硬编码的阈值（400 行、1MB、50 文件）缺乏集中配置

---

## 附录：相关配置项

```typescript
// 语法高亮开关（环境变量）
process.env.CLAUDE_CODE_SYNTAX_HIGHLIGHT  // 设置为 false 可禁用

// Git diff 基础引用（用于 PR 风格 diff）
process.env.CLAUDE_CODE_BASE_REF

// 全局配置中的 diff 工具设置
getGlobalConfig().diffTool  // 'auto' | 'terminal' | 'ide'
```

---

*文档生成时间：2026-03-31*
*研究范围：src/commands/diff 及其上下游依赖*
