# src/components/StructuredDiff 研究

本研究只覆盖 `src/components/StructuredDiff/` 目录及其必要实现上下文，来源限于代码、脚本、配置、测试与运行时实现。未把仓库内 README、docs、Docs、Markdown 文档作为研究依据。

需要先说明一个结构事实：`src/components/StructuredDiff/` 目录本身只包含两个文件：

- `src/components/StructuredDiff/Fallback.tsx`
- `src/components/StructuredDiff/colorDiff.ts`

真正对外暴露并承接调用的是同级文件 `src/components/StructuredDiff.tsx`，所以要理解该目录的职责，必须连同这个入口文件和它的调用方一起看。

## 场景与职责

`StructuredDiff` 是终端 UI 中的“结构化补丁渲染器”。它接收 `diff` 包产出的 `StructuredPatchHunk`，把补丁渲染成带行号、增删标记、可选语法高亮、可选词级差异强调的终端视图。它服务的不是单一页面，而是多个编辑、权限、审阅场景中的通用底层能力。

从调用链看，它至少承担了这些场景职责：

- 文件编辑工具预览：`src/components/FileEditToolDiff.tsx:106-159` 负责读取文件或局部上下文，生成 hunk 后交给 `StructuredDiffList`。
- 工具更新消息：`src/components/FileEditToolUpdatedMessage.tsx:88-103` 用它展示“已应用修改”的 patch 详情。
- 工具拒绝消息：`src/components/FileEditToolUseRejectedMessage.tsx:146-161` 用 `dim=true` 的方式展示被拒绝的更新 diff。
- 文件详情视图：`src/components/diff/DiffDetailView.tsx:54-80,241-243` 在文件 diff 详情页逐个 hunk 渲染。
- 权限确认：`src/components/permissions/FileWritePermissionRequest/FileWriteToolDiff.tsx:34-43,64-78` 和 `src/components/permissions/NotebookEditPermissionRequest/NotebookEditToolDiff.tsx:132-150,208-223` 都直接调用它。
- 主题选择器预览：`src/components/ThemePicker.tsx:232-252` 使用一个 demo hunk 来展示不同主题下的 diff 呈现效果。

目录内两个文件的职责分工如下：

- `colorDiff.ts` 是高亮能力的适配与可用性判定层。
- `Fallback.tsx` 是当高亮模块不可用、被配置关闭、或主渲染路径返回空时的纯 React fallback。

因此，这个目录的真实职责不是“自己渲染整个 diff”，而是为外层 `StructuredDiff.tsx` 提供两条关键支撑路径：高亮适配层和降级渲染层。

## 功能点目的

### 1. 把 `StructuredPatchHunk` 转成终端可读的可视 diff

`StructuredDiff` 面向的是 `diff` 包的 hunk 数据，不是任意文本。它保留了旧行号、新行号、每行前缀（`+` / `-` / 空格）这些结构信息，使终端输出仍然能反映补丁语义，而不是仅仅打印颜色文本。

### 2. 在终端中提供语法高亮版补丁

主路径通过 `ColorDiff` 根据 `filePath`、`firstLine`、`fileContent` 推断语言，再对新增和上下文行做语法高亮，保留删除行的专门视觉样式。这样同一份 diff 在 JS、TS、Markdown、脚本文件中会有不同的 token 呈现。

### 3. 在全屏模式下拆分“不可选 gutter”和“可选内容区”

`src/components/StructuredDiff.tsx:148-177` 会在 `isFullscreenEnvEnabled()` 为真时，把 ANSI 文本预切成 gutter 与 content 两列。gutter 放进 `NoSelect`，让终端复制选择时更偏向得到干净代码内容，而不是把行号和 `+/-` 一起复制出去。

### 4. 在高亮不可用时保留词级 diff 体验

`Fallback.tsx` 并不是简单退回成纯文本。它会尝试把相邻的删除行和新增行配对，使用 `diffWordsWithSpace` 做词级差异比较，在小改动场景下继续提供“字词级背景高亮”。

### 5. 支持多 hunk 串联显示

`src/components/StructuredDiffList.tsx:15-28` 负责把多个 hunk 串起来，并在 hunk 之间插入 `...` 分隔。这说明 `StructuredDiff` 的定位是“单 hunk 渲染器”，多段补丁拼接是由外层列表组件负责的。

### 6. 支持用户设置、环境变量和主题选择联动

语法高亮会同时受到用户设置和环境变量控制：

- 用户设置：`syntaxHighlightingDisabled`
- 环境变量：`CLAUDE_CODE_SYNTAX_HIGHLIGHT`
- 主题选择器快捷键：`ctrl+t`

这使 `StructuredDiff` 不只是一个视觉组件，还被纳入了应用整体的主题与设置系统。

## 具体技术实现（关键流程/数据结构/协议/命令）

### 1. 上游 patch 生成与上下文裁剪

`StructuredDiff` 自己不生成 diff；它消费的是上游准备好的 `StructuredPatchHunk`。

上游核心逻辑在 `src/utils/diff.ts`：

- `CONTEXT_LINES = 3`，`DIFF_TIMEOUT_MS = 5000`，定义了 patch 生成的上下文窗口和超时边界，见 `src/utils/diff.ts:9-10`。
- `getPatchForDisplay()` 调用 `structuredPatch(...)` 生成 hunk，并在显示前把前导 tab 统一替换为空格，见 `src/utils/diff.ts:128-177`。
- `adjustHunkLineNumbers()` 用于把局部切片的相对行号还原成原文件行号，见 `src/utils/diff.ts:17-27`。

`src/components/FileEditToolDiff.tsx:106-159` 展示了最典型的上游流程：

- 单编辑且 `old_string` 很大时，直接对工具输入做 diff，避免巨大扫描成本。
- 普通单编辑时，通过 `scanForContext()` 在文件中寻找局部上下文，再对局部切片生成 patch。
- 多编辑或空 `old_string` 时，读取整文件后顺序应用编辑，再生成 patch。
- 如果只 diff 了局部切片，会调用 `adjustHunkLineNumbers()` 修正行号。

这说明 `StructuredDiff` 的显示精度依赖于上游上下文裁剪质量；它不是文件真相来源，而是 hunk 的“终端可视化层”。

### 2. 主渲染路径：`StructuredDiff.tsx`

主入口在 `src/components/StructuredDiff.tsx:95-189`。关键流程如下：

1. 从 `useTheme()` 读取当前主题，从 `useSettings()` 读取设置，见 `src/components/StructuredDiff.tsx:107-109` 与 `src/hooks/useSettings.ts:15-16`。
2. 读取 `settings.syntaxHighlightingDisabled` 决定是否跳过高亮，见 `src/components/StructuredDiff.tsx:109-114`。
3. 把 `width` 收敛为 `safeWidth = Math.max(1, Math.floor(width))`，避免宽度为 0 或负数时触发底层渲染异常，见 `src/components/StructuredDiff.tsx:110`。
4. 根据 `isFullscreenEnvEnabled()` 决定是否走 gutter/content 两列拆分路径，见 `src/components/StructuredDiff.tsx:113`。
5. 如果允许高亮，则调用 `renderColorDiff(...)`；否则直接走 fallback，见 `src/components/StructuredDiff.tsx:112-140`。
6. 如果拿到了缓存后的 ANSI 结果：
   - gutter 宽度大于 0 时，使用 `RawAnsi` 渲染两列，gutter 包在 `NoSelect` 中，见 `src/components/StructuredDiff.tsx:148-177`。
   - 否则直接把整行数组作为单列 `RawAnsi` 输出，见 `src/components/StructuredDiff.tsx:179-188`。

### 3. 主渲染路径的缓存策略

`src/components/StructuredDiff.tsx:21-41` 明确解释了缓存设计目标：REPL 中消息树在不同位置重挂载时，React memo cache 会丢失，所以这里把渲染结果提升到模块级缓存，避免重新做高亮和 ANSI 切分。

缓存结构：

- `WeakMap<StructuredPatchHunk, Map<string, CachedRender>>`
- `CachedRender` 包含：
  - `lines: string[]`
  - `gutterWidth: number`
  - `gutters: string[] | null`
  - `contents: string[] | null`

关键实现见 `src/components/StructuredDiff.tsx:32-41,50-93`。

缓存键由以下字段拼接而成：

- `theme`
- `width`
- `dim`
- `gutterWidth`
- `firstLine`
- `filePath`

命中后直接返回 ANSI 行数组和预切分列数据，不再重新实例化 `ColorDiff`。

### 4. gutter 计算与 ANSI 安全切分

`computeGutterWidth()` 根据 hunk 的最大可见行号位数，计算 `marker + 2 个 padding + 行号位数` 的 gutter 宽度，见 `src/components/StructuredDiff.tsx:43-49`。

ANSI 切分依赖 `src/utils/sliceAnsi.ts:26-90`。这个工具的实现重点不是普通字符串切片，而是：

- 保留 ANSI 状态机的开启与关闭；
- 兼容 OSC 8 hyperlink；
- 以显示单元宽度而非 code unit 计数；
- 避免组合字符、零宽字符在切片边界处损坏显示。

这是 `StructuredDiff` 能安全把一整行 ANSI 文本分成 gutter/content 两部分的前提。

### 5. fallback 路径：`Fallback.tsx`

fallback 不是简单打印 patch，而是做了一套轻量词级 diff 管线。

关键数据结构：

- `LineObject` / `DiffLine`：保存 `code`、`type`、`originalCode`、`wordDiff`、`matchedLine`，见 `src/components/StructuredDiff/Fallback.tsx:47-72`。
- `DiffPart`：保存 `diffWordsWithSpace()` 的单段结果，见 `src/components/StructuredDiff/Fallback.tsx:67-72`。

关键流程：

1. `transformLinesToObjects()` 根据每行前缀把 hunk 行转成 `add/remove/nochange` 对象，见 `src/components/StructuredDiff/Fallback.tsx:125-150`。
2. `processAdjacentLines()` 只在“连续 remove 后面紧跟连续 add”时尝试配对，按位置一一匹配删除行与新增行，见 `src/components/StructuredDiff/Fallback.tsx:153-224`。
3. `calculateWordDiffs()` 调用 `diffWordsWithSpace()`，保留空白差异，见 `src/components/StructuredDiff/Fallback.tsx:227-234`。
4. `generateWordDiffElements()` 计算改动比例，若 `changeRatio > 0.4` 或 `dim === true` 则放弃词级 diff，退回普通整行渲染，见 `src/components/StructuredDiff/Fallback.tsx:237-347`。
5. `numberDiffLines()` 给 diff 行分配终端显示行号；删除行块会先推进计数、再回退，以保持删除/新增块的视觉对齐，见 `src/components/StructuredDiff/Fallback.tsx:423-486`。
6. `formatDiff()` 串联以上步骤，最后用 `wrapText()` 做宽度折行，并把 gutter 放进 `NoSelect`，见 `src/components/StructuredDiff/Fallback.tsx:349-422`。

这条 fallback 路径和主路径的共同点是都保留了：

- 行号
- 增删 sigil
- 背景色块
- 宽度填充
- gutter 不可选

不同点是 fallback 不做真正的语言高亮，只在轻量改动时做词级高亮。

### 6. `colorDiff.ts`：高亮能力的适配与开关

`src/components/StructuredDiff/colorDiff.ts:1-37` 直接从 `'color-diff-napi'` 导入：

- `ColorDiff`
- `ColorFile`
- `getSyntaxTheme`

这个适配层只做一件事：把“高亮模块是否可用”的规则集中起来。

当前规则非常简单：

- 如果 `CLAUDE_CODE_SYNTAX_HIGHLIGHT` 被显式设置为 falsy，则返回 `env`，见 `src/components/StructuredDiff/colorDiff.ts:18-23`。
- 否则 `expectColorDiff()` / `expectColorFile()` 直接返回构造器，见 `src/components/StructuredDiff/colorDiff.ts:25-31`。

注释里写得很清楚：当前 TS 版 color-diff 在所有构建模式中都可工作，所以高亮的唯一禁用路径就是环境变量。

### 7. 底层高亮实现：`src/native-ts/color-diff/index.ts`

尽管 `StructuredDiff` 通过 `'color-diff-napi'` 导入高亮模块，但当前仓库同时存在一个 TypeScript 版实现：`src/native-ts/color-diff/index.ts`。从代码层次上看，这就是当前高亮能力的核心实现；但本次研究范围内未找到显式构建别名配置，所以“`color-diff-napi` 如何解析到该实现”只能从代码结构推断，不能在当前快照中直接证明。

这个文件做的事情比 `StructuredDiff` 自身复杂得多，核心包括：

- 懒加载 `highlight.js`，避免模块初始化成本拖慢启动和测试，见 `src/native-ts/color-diff/index.ts:24-43`。
- 定义与原生接口兼容的 `Hunk`、`SyntaxTheme`、`NativeModule`，见 `src/native-ts/color-diff/index.ts:52-69`。
- 根据主题和 `COLORTERM` 推断 `truecolor` / `color256` / `ansi` 颜色模式，见 `src/native-ts/color-diff/index.ts:75-145`。
- 根据主题名选择默认语法主题名，暗色走 `Monokai Extended`，亮色走 `GitHub`，ANSI 主题走 `ansi`，见 `src/native-ts/color-diff/index.ts:182-185`。
- 使用 `highlight.js` scope 到颜色表的映射，尽量逼近原 Rust 模块的视觉输出，见 `src/native-ts/color-diff/index.ts:188-243`。

词级 diff 实现位于 `src/native-ts/color-diff/index.ts:544-636`：

- `tokenize(text)` 把文本切成词、空白和单字符标点；
- `findAdjacentPairs(markers)` 只配对相邻的 `-` / `+` 行；
- `wordDiffStrings(oldStr, newStr)` 基于 `diffArrays()` 计算字节范围；
- 仍然使用 `CHANGE_THRESHOLD = 0.4`，超过阈值就不做词级高亮。

渲染管线位于 `src/native-ts/color-diff/index.ts:648-826`：

- `removeNewlines`
- `wrapText`
- `addLineNumber`
- `addMarker`
- `dimContent`
- `applyBackground`
- `intoLines`

真正的公共入口是两个类：

- `ColorDiff.render()`：面向 diff hunk，见 `src/native-ts/color-diff/index.ts:842-932`
- `ColorFile.render()`：面向普通代码块，供 `HighlightedCode` 复用，见 `src/native-ts/color-diff/index.ts:935-968`

其中 `ColorDiff.render()` 的步骤非常关键：

1. 检测颜色模式和主题。
2. 依据 `filePath` 与 `firstLine` 推断语言。
3. 首轮遍历 hunk，为每行分配 marker 与显示行号。
4. 若 `dim === false`，按相邻删改块生成词级差异范围。
5. 对每行依次执行高亮、背景色应用、折行、marker 插入、行号插入。
6. 最后把 `Block[][]` 序列化为 ANSI 字符串数组。

### 8. 全屏、键位与运行时命令

`StructuredDiff` 的显示行为还依赖几组外部协议/命令/配置：

- `CLAUDE_CODE_SYNTAX_HIGHLIGHT`
  - 控制语法高亮是否从环境层被关闭，见 `src/components/StructuredDiff/colorDiff.ts:18-23`。
- `syntaxHighlightingDisabled`
  - 用户设置层的关闭开关，schema 在 `src/utils/settings/types.ts:686-689`。
- `ctrl+t`
  - `ThemePicker` 中的切换快捷键，绑定定义见 `src/keybindings/defaultBindings.ts:190-193`，动作 schema 见 `src/keybindings/schema.ts:122-123`。
- `CLAUDE_CODE_NO_FLICKER`
  - 控制全屏 alt-screen 模式；`StructuredDiff` 是否拆 gutter 也依赖它，见 `src/utils/fullscreen.ts:112-129`。
- `tmux display-message -p '#{client_control_mode}'`
  - `isFullscreenEnvEnabled()` 内部会通过这个同步命令探测 tmux -CC，从而禁用全屏 gutter 拆分路径，见 `src/utils/fullscreen.ts:38-86,112-129`。
- `COLORTERM`
  - 决定 truecolor 与 256 色模式，见 `src/native-ts/color-diff/index.ts:95-99`。
- `BAT_THEME`
  - 当前只用于诊断位；TS 版 `getSyntaxTheme()` 不会真正根据它切换主题，见 `src/native-ts/color-diff/index.ts:970-976`。

## 关键代码路径与文件引用

- `src/components/StructuredDiff.tsx:21-41`
  - 模块级缓存设计与 REPL 重挂载场景说明。
- `src/components/StructuredDiff.tsx:43-49`
  - gutter 宽度计算。
- `src/components/StructuredDiff.tsx:50-93`
  - `renderColorDiff()`，包括缓存键、ColorDiff 实例化、ANSI 预切分和缓存上限。
- `src/components/StructuredDiff.tsx:95-189`
  - `StructuredDiff` 组件主流程，高亮/降级/双列渲染分支都在这里。

- `src/components/StructuredDiff/Fallback.tsx:125-150`
  - hunk 行到 `LineObject` 的类型化转换。
- `src/components/StructuredDiff/Fallback.tsx:153-224`
  - 相邻删除/新增行配对逻辑。
- `src/components/StructuredDiff/Fallback.tsx:227-234`
  - `diffWordsWithSpace()` 调用点。
- `src/components/StructuredDiff/Fallback.tsx:237-347`
  - 词级 diff 渲染与阈值判定。
- `src/components/StructuredDiff/Fallback.tsx:349-422`
  - fallback 总格式化流程。
- `src/components/StructuredDiff/Fallback.tsx:423-486`
  - diff 显示行号编号逻辑。

- `src/components/StructuredDiff/colorDiff.ts:1-37`
  - color-diff 适配层与环境变量开关。

- `src/native-ts/color-diff/index.ts:24-43`
  - `highlight.js` 懒加载。
- `src/native-ts/color-diff/index.ts:52-69`
  - 对外 API 类型定义。
- `src/native-ts/color-diff/index.ts:95-145`
  - 颜色模式推断与 ANSI 转义生成。
- `src/native-ts/color-diff/index.ts:182-243`
  - 默认语法主题名与 scope 颜色映射。
- `src/native-ts/color-diff/index.ts:546-636`
  - 词级 diff token 化与范围计算。
- `src/native-ts/color-diff/index.ts:648-826`
  - 高亮后的折行、背景、marker、行号处理管线。
- `src/native-ts/color-diff/index.ts:842-932`
  - `ColorDiff.render()` 主实现。
- `src/native-ts/color-diff/index.ts:935-968`
  - `ColorFile.render()`，与 `HighlightedCode` 共享底层能力。
- `src/native-ts/color-diff/index.ts:970-976`
  - `getSyntaxTheme()` 当前的诊断/占位实现。
- `src/native-ts/color-diff/index.ts:990-999`
  - 暴露 `__test` 钩子，但当前快照未看到对应测试文件消费它。

- `src/components/StructuredDiffList.tsx:15-28`
  - 多 hunk 串联与 `...` 分隔。

- `src/components/FileEditToolDiff.tsx:106-159`
  - 文件编辑 diff 的核心数据准备路径。
- `src/components/FileEditToolUpdatedMessage.tsx:88-103`
  - 更新成功消息中的 diff 预览。
- `src/components/FileEditToolUseRejectedMessage.tsx:146-161`
  - 被拒绝更新中的 dim diff 预览。
- `src/components/diff/DiffDetailView.tsx:54-80,241-243`
  - 从磁盘读取文件内容并显示每个 hunk。
- `src/components/permissions/FileWritePermissionRequest/FileWriteToolDiff.tsx:34-43,64-78`
  - 文件写权限确认中的 diff 展示。
- `src/components/permissions/NotebookEditPermissionRequest/NotebookEditToolDiff.tsx:132-150,208-223`
  - notebook 单元格 replace 模式下的 diff 展示。
- `src/components/ThemePicker.tsx:53-67,79-109,232-252`
  - 语法高亮可用性判断、快捷键切换、demo hunk 预览。

- `src/components/HighlightedCode.tsx:18-135`
  - 与 `StructuredDiff` 共享 `ColorFile`、`sliceAnsi`、fullscreen gutter 拆分设计，属于并行实现参照。

- `src/utils/diff.ts:9-27,128-177`
  - 上游 patch 生成、上下文行数与行号修正。
- `src/utils/fullscreen.ts:38-86,112-129`
  - tmux -CC 探测与全屏开关。
- `src/utils/sliceAnsi.ts:26-90`
  - ANSI 安全切分。
- `src/hooks/useSettings.ts:15-16`
  - 设置读取入口。
- `src/utils/settings/types.ts:686-689`
  - `syntaxHighlightingDisabled` schema。
- `src/keybindings/defaultBindings.ts:190-193`
  - `ctrl+t` 默认绑定。
- `src/keybindings/schema.ts:122-123`
  - `theme:toggleSyntaxHighlighting` 动作定义。

## 依赖与外部交互

### 代码依赖

直接或间接参与 `StructuredDiff` 工作流的外部依赖包括：

- `diff`
  - 提供 `StructuredPatchHunk`、`structuredPatch`、`diffWordsWithSpace`、`diffArrays`。
- `highlight.js`
  - TS 版 color-diff 的词法高亮后端。
- `color-diff-napi`
  - `StructuredDiff`/`HighlightedCode` 当前导入的高亮模块入口。
- `@alcalzone/ansi-tokenize`
  - `sliceAnsi` 的 ANSI tokenization 基础。

### 与文件系统的交互

- `DiffDetailView` 会通过 `readFileSafe(resolve(getCwd(), filePath))` 直接读磁盘文件内容，见 `src/components/diff/DiffDetailView.tsx:56-59`。
- `FileEditToolDiff` 会通过 `openForScan()`、`readCapped()`、`scanForContext()` 读取整文件或切片，见 `src/components/FileEditToolDiff.tsx:117-152`。
- notebook 权限 diff 会通过 `getFsImplementation().readFile(...)` 读取 notebook JSON，见 `src/components/permissions/NotebookEditPermissionRequest/NotebookEditToolDiff.tsx:37-46`。

### 与应用状态/设置系统的交互

- `useSettings()` 从 `AppState.settings` 中读取显示设置，见 `src/hooks/useSettings.ts:15-16`。
- `ThemePicker` 会调用 `updateSettingsForSource("userSettings", { syntaxHighlightingDisabled: newValue })` 并同步更新 AppState，见 `src/components/ThemePicker.tsx:79-91`。

### 与终端环境的交互

- `COLORTERM` 决定颜色输出模式。
- `CLAUDE_CODE_NO_FLICKER` 决定是否走 fullscreen gutter 分裂路径。
- `CLAUDE_CODE_SYNTAX_HIGHLIGHT` 决定是否从环境层关闭高亮。
- `tmux display-message -p '#{client_control_mode}'` 用于侦测 tmux -CC。

### 测试与配置可见性

- 当前仓库快照中未找到可见的 `package.json`、`tsconfig*.json`、`vite/webpack/rollup/esbuild` 构建配置文件，因此 `color-diff-napi` 的具体解析映射在本次研究范围内不可见。
- 当前仓库快照中未找到与 `StructuredDiff`、`StructuredDiff/Fallback`、`native-ts/color-diff` 直接对应的 `*.test.*` 或 `*.spec.*` 文件；但 `src/native-ts/color-diff/index.ts:990-999` 暴露了 `__test`，说明作者为测试保留了内部钩子。

## 风险、边界与改进建议

### 1. 缓存键未包含 `fileContent`，存在理论上的陈旧渲染风险

`renderColorDiff()` 的缓存键包含主题、宽度、dim、gutterWidth、firstLine、filePath，但不包含 `fileContent`，见 `src/components/StructuredDiff.tsx:61`。然而 `new ColorDiff(patch, firstLine, filePath, fileContent)` 明确把 `fileContent` 传进了底层高亮器，见 `src/components/StructuredDiff.tsx:65`。如果同一个 `patch` 对象身份被复用，而 `fileContent` 变了，缓存就可能返回基于旧上下文的高亮结果。

建议：

- 把 `fileContent` 的稳定哈希或版本标识纳入缓存键。
- 或明确保证 hunk 与 fileContent 的对象生命周期始终绑定。

### 2. TypeScript 版 `ColorDiff` 预留了 `prefixContent`，但当前是 no-op

`ColorDiff` 构造器接收 `prefixContent`，但 `render()` 中只是 `void this.prefixContent`，见 `src/native-ts/color-diff/index.ts:846-868`。这表示“用前置上下文暖高亮器以改善多行字符串/注释状态”的接口被保留了，但 TS 版尚未真正实现语法状态延续。

建议：

- 如果后续要提高多行字符串、shell heredoc、Markdown fenced block 等跨行语义的正确性，应把 `prefixContent` 接入实际高亮状态机。

### 3. fallback 的词级 diff 只基于相邻删除/新增配对

`processAdjacentLines()` 与 TS 版 `findAdjacentPairs()` 都只处理“连续 `-` 后面直接跟连续 `+`”的局部模式，且按顺序一一配对，见 `src/components/StructuredDiff/Fallback.tsx:153-224` 与 `src/native-ts/color-diff/index.ts:576-602`。对于重排、跨块移动、删除与新增数量不等、插入了上下文行的复杂修改，这种策略会迅速退化为整行 diff。

建议：

- 如果未来要提升复杂补丁的词级体验，可以引入基于相似度的最佳匹配，而不是纯相邻位置配对。

### 4. `dim=true` 会关闭词级细节强化

无论 fallback 还是 TS 版 `ColorDiff`，在 `dim=true` 场景下都不会做词级 diff，见 `src/components/StructuredDiff/Fallback.tsx:256-257` 与 `src/native-ts/color-diff/index.ts:897-909`。这使得“被拒绝的修改预览”虽然视觉上更克制，但信息密度也显著下降。

建议：

- 评估是否保留轻度词级强调，同时只 dim 背景或前景，而不是直接跳过词级计算。

### 5. `getSyntaxTheme()` 目前更像诊断接口，不是真正的主题解析

TS 版 `getSyntaxTheme()` 始终返回默认主题名与 `source: null`，即使 `BAT_THEME` 存在也不会真正切换主题，见 `src/native-ts/color-diff/index.ts:970-976`。`ThemePicker` 里展示的“Syntax theme”因此更接近“当前默认映射名”，而不是完整来源链路。

建议：

- 若产品层要展示更可信的高亮主题来源，需要补齐环境主题解析，或在 UI 中明确标识“默认语法主题映射”。

### 6. `StructuredDiff` 与 `HighlightedCode` 存在并行实现重复

`StructuredDiff.tsx` 和 `HighlightedCode.tsx` 都各自实现了：

- 设置层高亮开关判断
- fullscreen gutter 宽度计算
- `sliceAnsi` 切 gutter/content
- `RawAnsi` 双列渲染

这两处实现现在是相似而非统一抽象，见 `src/components/StructuredDiff.tsx:50-188` 与 `src/components/HighlightedCode.tsx:84-189`。

建议：

- 可以抽出一个共享的 ANSI 双列渲染 helper，减少后续行为分叉风险。

### 7. 构建映射在当前快照中不可见，是理解成本和移植风险点

`StructuredDiff` 代码直接依赖 `'color-diff-napi'`，但仓库里同时存在 `src/native-ts/color-diff/index.ts`。当前快照未见构建配置，所以这层映射关系需要靠代码阅读推断，而不是配置证明。

建议：

- 在代码中增加更显式的注释，或让适配层 import 路径与仓库实现目录更一致。
- 如果未来发生构建链迁移，这里是需要优先回归验证的点。

### 8. 可见测试覆盖不足

当前快照中没有看到 `StructuredDiff` 和 `native-ts/color-diff` 的直接自动化测试文件，但这里同时承载：

- 宽度折行
- ANSI 分裂
- 词级 diff
- 颜色模式推断
- tmux / fullscreen 行为联动

这些都是典型的边界条件密集区域。

建议：

- 为 `tokenize`、`findAdjacentPairs`、`wordDiffStrings`、`wrapText`、`sliceAnsi` 与缓存键行为补充单元测试。
- 为 fullscreen 与 non-fullscreen 两种 render 路径补一个最小快照级测试或字符串级断言测试。
