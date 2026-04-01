# src/components/diff 目录研究文档

## 目录

- [场景与职责](#场景与职责)
- [功能点目的](#功能点目的)
- [具体技术实现](#具体技术实现)
- [关键代码路径与文件引用](#关键代码路径与文件引用)
- [依赖与外部交互](#依赖与外部交互)
- [风险、边界与改进建议](#风险边界与改进建议)

---

## 场景与职责

`src/components/diff` 目录包含用于在终端界面中显示代码差异（diff）的 React 组件集合。这些组件构成了 Claude Code CLI 的 `/diff` 命令的核心 UI，允许用户：

1. **查看当前工作区的 Git 变更** - 显示未提交的代码修改（`git diff HEAD`）
2. **查看历史 Turn 的文件变更** - 回顾对话历史中每个用户回合的文件编辑记录
3. **浏览文件列表和详细差异** - 在文件列表视图和详细差异视图之间切换

该目录是 Claude Code 终端 UI 系统的核心组成部分，专门处理差异可视化，支持语法高亮、行号显示、分页浏览等功能。

### 核心职责

- **差异数据可视化**：将 Git diff 数据和工具编辑结果渲染为终端友好的格式
- **双源差异支持**：同时支持当前 Git 工作区状态和对话历史中的文件编辑
- **交互式浏览**：提供键盘导航（上下键选择文件、Enter 查看详情、Esc 返回等）
- **性能优化**：通过缓存、分页、懒加载等机制处理大型差异

---

## 功能点目的

### 1. DiffDialog - 差异对话框主组件

**文件**: `DiffDialog.tsx`

作为差异查看功能的主入口，管理整个差异查看会话的状态和交互。

**核心功能**：
- **双源数据管理**：整合当前 Git 差异 (`useDiffData`) 和历史 Turn 差异 (`useTurnDiffs`)
- **视图模式切换**：支持 `list`（文件列表）和 `detail`（详细差异）两种视图
- **键盘导航**：处理方向键、Enter、Esc 等键盘事件
- **源切换**：当存在多个 Turn 的差异时，支持左右键切换不同来源

**数据结构**：
```typescript
type ViewMode = 'list' | 'detail';
type DiffSource = 
  | { type: 'current' }           // 当前 Git 工作区
  | { type: 'turn'; turn: TurnDiff }; // 历史 Turn
```

### 2. DiffFileList - 文件列表组件

**文件**: `DiffFileList.tsx`

显示变更文件的列表，支持分页和选择高亮。

**核心功能**：
- **分页显示**：最多显示 5 个文件（`MAX_VISIBLE_FILES = 5`），超出时显示滚动提示
- **文件统计**：每行显示文件路径、添加/删除行数、特殊状态标记
- **选择状态**：当前选中文件高亮显示，使用 `figures.pointer` 指示器
- **特殊文件处理**：
  - `isUntracked`: 显示 "untracked"
  - `isBinary`: 显示 "Binary file"
  - `isLargeFile`: 显示 "Large file modified"
  - `isTruncated`: 显示 "(truncated)"

### 3. DiffDetailView - 差异详情组件

**文件**: `DiffDetailView.tsx`

显示单个文件的详细差异内容，使用 `StructuredDiff` 组件进行渲染。

**核心功能**：
- **文件内容读取**：读取实际文件内容以支持语法高亮上下文
- **特殊状态显示**：
  - `isUntracked`: 提示用户运行 `git add` 查看行数
  - `isBinary`: 显示 "Binary file - cannot display diff"
  - `isLargeFile`: 显示 "Large file - diff exceeds 1 MB limit"
  - `isTruncated`: 显示截断提示
- **差异渲染**：将 hunk 数据传递给 `StructuredDiff` 进行带语法高亮的渲染

---

## 具体技术实现

### 关键流程

#### 1. 差异数据获取流程

```
DiffDialog 挂载
├── useDiffData()           # 获取当前 Git 差异
│   ├── fetchGitDiff()      # 获取统计信息
│   └── fetchGitDiffHunks() # 获取详细 hunks
└── useTurnDiffs(messages)  # 从历史消息提取差异
    └── 遍历 messages，识别 FileEditTool/FileWriteTool 结果
```

#### 2. 视图渲染流程

```
DiffDialog 渲染
├── 标题栏：显示 "Uncommitted changes" 或 "Turn N"
├── 源选择器：左右箭头切换不同来源（多 Turn 时）
├── 统计信息：文件数、添加行数、删除行数
└── 内容区：
    ├── list 模式 → DiffFileList
    └── detail 模式 → DiffDetailView → StructuredDiff
```

#### 3. 键盘事件处理流程

```
键盘输入
├── left/right → 切换差异源（diff:previousSource / diff:nextSource）
├── up/down    → 选择文件（diff:previousFile / diff:nextFile）
├── Enter      → 进入详情视图（diff:viewDetails）
├── left (detail 模式) → 返回列表（diff:back）
└── Esc        → 关闭对话框（diff:dismiss）
```

### 数据结构

#### DiffFile 类型

```typescript
// src/hooks/useDiffData.ts
type DiffFile = {
  path: string;           // 文件路径
  linesAdded: number;     // 添加行数
  linesRemoved: number;   // 删除行数
  isBinary: boolean;      // 是否为二进制文件
  isLargeFile: boolean;   // 是否超过 1MB
  isTruncated: boolean;   // 是否超过 400 行限制
  isNewFile?: boolean;    // 是否新文件
  isUntracked?: boolean;  // 是否未跟踪
};
```

#### TurnDiff 类型

```typescript
// src/hooks/useTurnDiffs.ts
type TurnDiff = {
  turnIndex: number;           // Turn 序号
  userPromptPreview: string;   // 用户提示预览（前 30 字符）
  timestamp: string;           // 时间戳
  files: Map<string, TurnFileDiff>;  // 文件差异映射
  stats: {
    filesChanged: number;
    linesAdded: number;
    linesRemoved: number;
  };
};

type TurnFileDiff = {
  filePath: string;
  hunks: StructuredPatchHunk[];
  isNewFile: boolean;
  linesAdded: number;
  linesRemoved: number;
};
```

### 协议与命令

#### Git 命令使用

```typescript
// 获取统计信息（快速）
git --no-optional-locks diff HEAD --shortstat
git --no-optional-locks diff HEAD --numstat

// 获取详细差异（按需）
git --no-optional-locks diff HEAD

// 获取未跟踪文件
git --no-optional-locks ls-files --others --exclude-standard
```

#### 限制常量

```typescript
// src/utils/gitDiff.ts
const GIT_TIMEOUT_MS = 5000;           // Git 命令超时
const MAX_FILES = 50;                  // 最大文件数
const MAX_DIFF_SIZE_BYTES = 1_000_000; // 1MB 差异大小限制
const MAX_LINES_PER_FILE = 400;        // 每文件最大行数（GitHub 风格）
const MAX_FILES_FOR_DETAILS = 500;     // 超过此数跳过详情

// src/hooks/useDiffData.ts
const MAX_LINES_PER_FILE = 400;        // 同上，用于截断检测
```

---

## 关键代码路径与文件引用

### 目录内文件

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `DiffDialog.tsx` | 差异对话框主组件，管理状态和交互 | `DiffDialog` |
| `DiffFileList.tsx` | 文件列表显示，支持分页 | `DiffFileList` |
| `DiffDetailView.tsx` | 单个文件的详细差异显示 | `DiffDetailView` |

### 直接依赖文件

#### Hooks

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `src/hooks/useDiffData.ts` | 获取当前 Git 差异数据 | `useDiffData`, `DiffFile`, `DiffData` |
| `src/hooks/useTurnDiffs.ts` | 从历史消息提取差异 | `useTurnDiffs`, `TurnDiff`, `TurnFileDiff` |
| `src/hooks/useTerminalSize.ts` | 获取终端尺寸 | `useTerminalSize` |

#### 工具函数

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `src/utils/gitDiff.ts` | Git 差异获取和解析 | `fetchGitDiff`, `fetchGitDiffHunks`, `parseGitDiff`, `parseGitNumstat` |
| `src/utils/file.ts` | 文件操作工具 | `readFileSafe`, `isFileWithinReadSizeLimit` |
| `src/utils/format.ts` | 格式化工具 | `truncateStartToWidth` |
| `src/utils/stringUtils.ts` | 字符串工具 | `plural` |

#### 组件

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `src/components/StructuredDiff.tsx` | 带语法高亮的差异渲染 | `StructuredDiff` |
| `src/components/StructuredDiff/Fallback.tsx` | 纯 JS 差异渲染降级 | `StructuredDiffFallback` |
| `src/components/StructuredDiff/colorDiff.ts` | 语法高亮模块接口 | `expectColorDiff`, `getSyntaxTheme` |
| `src/components/design-system/Dialog.tsx` | 对话框容器 | `Dialog` |
| `src/components/design-system/Byline.tsx` | 内联元数据分隔 | `Byline` |
| `src/components/design-system/Divider.tsx` | 分隔线 | `Divider` |

#### 键盘绑定

| 文件 | 职责 | 相关内容 |
|------|------|----------|
| `src/keybindings/defaultBindings.ts` | 默认键盘绑定 | `DiffDialog` 上下文绑定 |
| `src/keybindings/useKeybinding.ts` | 键盘绑定 Hook | `useKeybindings` |

#### Ink 组件

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `src/ink.ts` | Ink 组件统一导出 | `Box`, `Text`, `useTheme`, `RawAnsi`, `NoSelect` |

### 调用方文件

| 文件 | 调用方式 | 用途 |
|------|----------|------|
| `src/commands/diff/diff.tsx` | 动态导入 | `/diff` 命令入口 |
| `src/commands/diff/index.ts` | 导出 | 命令注册 |

---

## 依赖与外部交互

### 外部依赖

#### NPM 包

| 包名 | 用途 | 版本约束 |
|------|------|----------|
| `diff` | 差异计算和解析 | `StructuredPatchHunk` 类型 |
| `figures` | 终端符号（pointer） | 文件选择指示器 |
| `react` | UI 框架 | React 18+ with Compiler |

#### 原生模块

| 模块 | 用途 |
|------|------|
| `color-diff-napi` | Rust 实现的语法高亮（通过 `src/native-ts/color-diff/index.ts`） |

### 环境变量

| 变量 | 影响 |
|------|------|
| `CLAUDE_CODE_SYNTAX_HIGHLIGHT` | 设置为 `false` 可禁用语法高亮 |

### 外部系统集成

#### Git 集成

- **命令执行**：通过 `src/utils/execFileNoThrow.ts` 执行 Git 命令
- **仓库检测**：通过 `src/utils/git.ts` 检测 Git 仓库状态
- **暂态检测**：自动跳过 merge/rebase/cherry-pick/revert 状态的差异计算

#### 文件系统

- **安全读取**：`readFileSafe` 处理读取失败情况
- **大小限制**：超过 1MB 的文件标记为 `isLargeFile`
- **未跟踪文件**：通过 `git ls-files --others` 检测

---

## 风险、边界与改进建议

### 已知风险

#### 1. 性能风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| 大型差异内存压力 | 超大 diff 可能导致内存问题 | 1MB 文件大小限制，400 行截断 |
| Git 命令超时 | 慢速 Git 操作阻塞 UI | 5 秒超时，优雅降级 |
| 频繁重新渲染 | 终端尺寸变化触发重渲染 | React Compiler 缓存，WeakMap 缓存 |

#### 2. 功能边界

| 边界 | 描述 |
|------|------|
| 二进制文件 | 无法显示差异内容，仅显示 "Binary file" |
| 未跟踪文件 | 仅显示文件名，不显示内容（需 `git add`） |
| 大型文件 | 超过 1MB 的差异跳过处理 |
| 行数限制 | 每文件最多显示 400 行 |
| 文件数限制 | 最多处理 50 个文件的详细信息 |

#### 3. 并发和状态风险

```typescript
// useDiffData.ts 中的取消处理
useEffect(() => {
  let cancelled = false
  async function loadDiffData() {
    // ... 异步操作
    if (!cancelled) {  // 组件卸载时取消
      setDiffResult(...)
    }
  }
  return () => { cancelled = true }
}, [])
```

### 改进建议

#### 1. 性能优化

- **虚拟滚动**：当前分页固定为 5 个文件，可考虑根据终端高度动态调整
- **增量加载**：大型差异支持按需加载更多行
- **Web Worker**：Git 命令执行移至 Worker 避免阻塞主线程

#### 2. 功能增强

- **搜索/过滤**：在文件列表中添加搜索功能
- **差异对比模式**：支持选择两个 Turn 进行差异对比
- **文件操作**：支持直接从差异视图执行 `git add` 等操作

#### 3. 可访问性

- **屏幕阅读器支持**：为差异内容添加 ARIA 标签
- **高对比度模式**：增强差异颜色的可辨识度

#### 4. 代码质量

- **测试覆盖**：当前无直接测试文件，建议添加：
  - `DiffFileList` 的分页逻辑测试
  - `turnDiffToDiffData` 的数据转换测试
  - 键盘导航的集成测试

### 关键实现细节注意

#### React Compiler 缓存

所有组件都经过 React Compiler 处理，使用 `_c` 函数进行自动缓存：

```typescript
// DiffDialog.tsx
export function DiffDialog(t0) {
  const $ = _c(73)  // 73 个缓存槽位
  // ... 自动缓存逻辑
}
```

#### 缓存策略

`StructuredDiff` 使用两级缓存策略：

```typescript
// WeakMap<StructuredPatchHunk, Map<cacheKey, CachedRender>>
const RENDER_CACHE = new WeakMap<StructuredPatchHunk, Map<string, CachedRender>>()

// 缓存键包含：theme|width|dim|gutterWidth|firstLine|filePath
// 每 hunk 最多缓存 4 个变体（防止终端调整大小时无限增长）
if (perHunk.size >= 4) perHunk.clear()
```

#### 字符串处理优化

```typescript
// gitDiff.ts 中强制扁平化字符串，避免 V8 切片字符串引用大内存
currentHunk.lines.push('' + line)  // 强制复制而非引用
```

---

## 总结

`src/components/diff` 目录实现了 Claude Code CLI 中功能完整的差异查看系统。其核心设计特点：

1. **双源架构**：同时支持 Git 工作区和对话历史两种差异来源
2. **分层渲染**：文件列表 → 详情视图 → 结构化差异 → 语法高亮，逐级细化
3. **性能优先**：多层缓存、分页、限制和超时机制确保大型仓库的可用性
4. **键盘优先**：完整的键盘导航支持，符合终端用户习惯

该模块与 Git 紧密集成，通过 `useDiffData` 和 `useTurnDiffs` 两个核心 Hook 获取数据，最终通过 `StructuredDiff` 组件实现高质量的语法高亮差异显示。
