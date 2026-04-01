# Research: src/utils/editor.ts

## 场景与职责

该模块负责在 Claude Code 中调用用户系统上的外部编辑器打开文件。它需要同时支持两类编辑器：
- **GUI 编辑器**（VS Code、Cursor、Sublime 等）：应在独立窗口打开，不阻塞 CLI 交互。
- **终端编辑器**（vim、nano、emacs 等）：需要接管终端，阻塞直到用户退出编辑器。

模块还需处理跨平台差异（POSIX vs Windows）、编辑器命令解析、以及跳转到指定行号的能力。

## 功能点目的

1. **编辑器分类 (`classifyGuiEditor`)**
   - 根据编辑器命令的 basename 判断是否为 GUI 编辑器。
   - 支持的 GUI 编辑器列表：`code`、`cursor`、`windsurf`、`codium`、`subl`、`atom`、`gedit`、`notepad++`、`notepad`。
   - 返回匹配到的 family 名称（如 `code`），用于后续决定行号参数格式；实际 spawn 时仍使用用户原始命令，保留 `code-insiders` 或绝对路径。

2. **GUI 编辑器行号参数构建 (`guiGotoArgv`)**
   - VS Code 家族（含 forks）：`-g file:line`
   - Sublime：`file:line`
   - 其他：仅 `filePath`

3. **打开外部编辑器 (`openFileInExternalEditor`)**
   - **GUI 路径**：
     - Windows 使用 `shell: true` 并将参数显式用双引号包裹，解决 `.cmd` 文件无法被 `CreateProcess` 直接执行的问题。
     - POSIX 使用 `spawn(base, [...editorArgs, ...gotoArgv], { detached: true, stdio: 'ignore' })`，避免 shell 注入风险。
     - `child.unref()` 确保 CLI 不等待编辑器退出。
     - 对 `ENOENT` 错误仅做调试日志，不抛异常。
   - **终端编辑器路径**：
     - 通过 `instances.get(process.stdout)` 获取 Ink 实例，调用 `enterAlternateScreen()` 让出终端。
     - Windows 使用 `shell: true`（支持 `start` 等 cmd 内置命令）。
     - POSIX 使用 `spawnSync(base, args, { stdio: 'inherit' })` 直接阻塞执行。
     - 支持 `+N` 行号跳转（针对 vi/vim/nvim/nano/emacs/pico/micro/helix/hx）。
     - 最后在 `finally` 中调用 `exitAlternateScreen()` 恢复 TUI。

4. **获取外部编辑器命令 (`getExternalEditor`)**
   - 优先级：`$VISUAL` > `$EDITOR`。
   - Windows 默认回退到 `start /wait notepad`（跳过 `which` 检查，避免破坏 stdin）。
   - 其他平台依次尝试 `code`、`vi`、`nano`。
   - 使用 `lodash-es/memoize` 缓存结果。

## 具体技术实现

- **命令拆分**：支持多词编辑器值，如 `code --wait` 或 `start /wait notepad`，通过 `split(' ')` 分离 base 与额外参数。
- **行号支持矩阵**：
  - `PLUS_N_EDITORS` 正则匹配支持 `+N` 的终端编辑器。
  - `VSCODE_FAMILY` Set 匹配支持 `-g file:line` 的 GUI 编辑器。
- **安全考虑**：POSIX GUI 路径明确避免 `shell: true`，防止文件路径中的 `$()` 或反引号被 shell 解析导致命令注入。

## 关键代码路径与文件引用

- 当前文件：`src/utils/editor.ts`
- 被调用方：
  - `src/screens/REPL.tsx`
  - `src/utils/promptEditor.ts`
  - `src/components/PromptInput/Notifications.tsx`
  - `src/components/QuickOpenDialog.tsx`
  - `src/components/GlobalSearchDialog.tsx`
  - `src/components/permissions/ExitPlanModePermissionRequest/ExitPlanModePermissionRequest.tsx`
  - `src/components/permissions/AskUserQuestionPermissionRequest/PreviewQuestionView.tsx` / `QuestionView.tsx`
  - `src/commands/plan/plan.tsx`
  - `src/commands/memory/memory.tsx`
- 依赖：
  - `child_process` → `spawn`, `spawnSync`
  - `lodash-es/memoize.js` → 缓存
  - `path.basename` → 编辑器命令解析
  - `src/ink/instances.js` → Ink 实例管理（alt-screen 切换）
  - `src/utils/debug.js` → `logForDebugging`
  - `src/utils/which.js` → `whichSync`

## 依赖与外部交互

| 依赖 | 说明 |
|------|------|
| `child_process` | 编辑器进程启动 |
| `process.platform` | 区分 Windows/POSIX 行为 |
| `$VISUAL` / `$EDITOR` | 用户自定义编辑器 |
| Ink instances | 终端编辑器的 alt-screen 切换 |

## 风险、边界与改进建议

- **风险**：Windows 下 `shell: true` 拼接命令字符串时，若编辑器参数或文件路径包含双引号，可能导致解析错误。当前实现仅做简单双引号包裹，未处理路径中的引号转义。
- **边界**：`classifyGuiEditor` 基于 basename 包含匹配（`base.includes(g)`），`code-insiders` 能正确匹配 `code`，但某些自定义脚本名（如 `mycode`）也会误匹配。
- **边界**：终端编辑器路径使用 `spawnSync` 阻塞主线程，若编辑器进程异常挂起，整个 CLI 也会挂起。
- **边界**：`getExternalEditor` 的 memoization 在进程生命周期内不会刷新，用户若中途修改 `$EDITOR` 环境变量，需重启 CLI 才生效。
- **改进建议**：
  1. 对 Windows 路径中的双引号进行转义（`"` → `\"`），提高 shell 命令安全性。
  2. 增加对 `EDITOR` 包含环境变量展开（如 `$EDITOR` 值为 `"$HOME/bin/vim"`）的支持。
  3. 考虑为终端编辑器路径增加超时机制或异步替代方案，避免 `spawnSync` 永久阻塞。
  4. 将 GUI/终端编辑器分类与参数映射抽离为配置表，便于新增编辑器支持。
