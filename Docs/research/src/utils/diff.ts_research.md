# Research: src/utils/diff.ts

## 场景与职责

该模块为 Claude Code 的文件编辑与 diff 展示提供统一的 diff 计算封装。它基于 `diff` npm 库，处理文本对比、行号调整、特殊字符转义、以及变更行数统计（用于成本追踪和分析上报）。所有涉及“显示文件变更”的功能（FileEditTool、FileWriteTool、diff 命令、IDE diff 钩子）均依赖此模块。

## 功能点目的

1. **行号偏移调整 (`adjustHunkLineNumbers`)**
   - 当 diff 基于文件片段（而非完整文件）计算时，将 hunk 的行号加上偏移量，转换为文件绝对行号。

2. **特殊字符转义 (`escapeForDiff` / `unescapeFromDiff`)**
   - `diff` 库对 `&` 和 `$` 存在解析 bug，因此在计算 diff 前将 `&` 替换为 `<<:AMPERSAND_TOKEN:>>`、`$` 替换为 `<<:DOLLAR_TOKEN:>>`，计算完成后再还原。

3. **变更行数统计 (`countLinesChanged`)**
   - 遍历 patch hunks，统计以 `+` 开头的添加行和以 `-` 开头的删除行。
   - 对于全新文件（patch 为空但提供了 `newFileContent`），将整个内容的行数计为添加。
   - 将结果同步到：
     - `addToTotalLinesChanged`（成本追踪器）
     - `getLocCounter()?.add(...)`（启动状态中的 LOC 计数器）
     - `logEvent('tengu_file_changed', ...)`（分析事件）

4. **基于完整内容的 Patch 计算 (`getPatchFromContents`)**
   - 对比 `oldContent` 与 `newContent`，返回 `StructuredPatchHunk[]`。
   - 支持 `ignoreWhitespace` 与 `singleHunk` 选项；`singleHunk` 时将 context 设为极大值（100,000），强制合并为单个 hunk。
   - 超时限制为 5 秒（`DIFF_TIMEOUT_MS`）。

5. **基于编辑列表的 Patch 计算 (`getPatchForDisplay`)**
   - 接收 `FileEdit[]`，在 `fileContents` 上依次应用每个 edit 的 `old_string → new_string` 替换。
   - 支持 `replace_all` 标志进行全局替换。
   - 在 diff 前将文件内容的**前导制表符转为空格**（`convertLeadingTabsToSpaces`），确保显示一致性。
   - 同样应用 `&`/`$` 转义与 5 秒超时。

## 具体技术实现

- **diff 库调用**：使用 `structuredPatch(oldFile, newFile, oldStr, newStr, oldHeader, newHeader, options)`。
- **Context 行数**：默认 `CONTEXT_LINES = 3`；`singleHunk` 时设为 `100_000`。
- **超时**：`DIFF_TIMEOUT_MS = 5_000`，由 `diff` 库内部支持。
- **结果映射**：对返回的 hunks 逐行执行 `unescapeFromDiff`，恢复原始字符。

## 关键代码路径与文件引用

- 当前文件：`src/utils/diff.ts`
- 被调用方：
  - `src/tools/FileEditTool/FileEditTool.ts` / `src/tools/FileEditTool/UI.tsx`
  - `src/tools/FileWriteTool/FileWriteTool.ts` / `src/tools/FileWriteTool/UI.tsx`
  - `src/commands/diff/index.ts`
  - `src/components/FileEditToolDiff.tsx`
  - `src/components/permissions/FileWritePermissionRequest/FileWriteToolDiff.tsx`
  - `src/components/permissions/NotebookEditPermissionRequest/NotebookEditToolDiff.tsx`
  - `src/hooks/useDiffInIDE.ts`
- 依赖：
  - `diff`（npm）→ `structuredPatch`, `StructuredPatchHunk`
  - `src/services/analytics/index.js` → `logEvent`
  - `src/bootstrap/state.js` → `getLocCounter`
  - `src/cost-tracker.js` → `addToTotalLinesChanged`
  - `src/tools/FileEditTool/types.js` → `FileEdit` 类型
  - `src/utils/array.js` → `count`
  - `src/utils/file.js` → `convertLeadingTabsToSpaces`

## 依赖与外部交互

| 依赖 | 说明 |
|------|------|
| `diff` npm 库 | 核心 diff 算法与 structuredPatch |
| `logEvent` | 分析上报 |
| `addToTotalLinesChanged` | 成本追踪 |

## 风险、边界与改进建议

- **风险**：`diff` 库对 `&`/`$` 的 bug 通过 token 替换 workaround 解决，但 token 字符串 `<<:AMPERSAND_TOKEN:>>` 若恰好出现在用户代码中会导致错误替换（概率极低但非零）。
- **边界**：`singleHunk` 使用 100,000 行 context 强制合并，若文件极大（>10万行）可能产生内存/性能问题。
- **边界**：`getPatchForDisplay` 的替换是顺序执行的，若前面的 edit 改变了字符串导致后续 edit 的 `old_string` 无法匹配，diff 结果会偏离预期（这是调用方需保证 edit 正确性的前提）。
- **改进建议**：
  1. 对 token workaround 使用更不可能冲突的随机前缀或 UUID。
  2. 为 `singleHunk` 场景评估 `diff` 库是否提供原生“强制单 hunk”选项，避免依赖超大 context 的副作用。
  3. 考虑将 `countLinesChanged` 的副作用（分析、成本追踪）通过事件总线解耦，使 diff 模块更纯粹。
