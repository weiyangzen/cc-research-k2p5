# Research: src/utils/earlyInput.ts

## 场景与职责

该模块解决 CLI 启动过程中的“输入丢失”问题：用户执行 `claude` 后立刻开始打字，但此时 REPL（Ink 应用）尚未初始化完毕，这些早期按键会被操作系统丢弃。`earlyInput.ts` 在 CLI 启动的最早期捕获 stdin 输入，缓冲起来，待 REPL 就绪后一次性注入到输入框中。

## 功能点目的

1. **启动早期输入捕获 (`startCapturingEarlyInput`)**
   - 仅在 stdin 是 TTY 且不在 `-p`/`--print` 模式下才启用（避免破坏非交互式输出）。
   - 将 stdin 设为 `rawMode(true)`，使用 `'readable'` 事件读取数据（与 Ink 的输入处理方式兼容）。
   - 初始化空缓冲区和捕获标志。

2. **处理输入块 (`processChunk`)**
   - **Ctrl+C (code 3)**：停止捕获并立即 `process.exit(130)`（此时优雅关闭机制尚未初始化）。
   - **Ctrl+D (code 4)**：停止捕获（EOF）。
   - **Backspace (code 127/8)**：使用 `lastGrapheme`（来自 `intl.js`）正确删除最后一个 Unicode 字素簇，支持 emoji 等复杂字符。
   - **Escape sequences (code 27)**：跳过箭头键、功能键、焦点事件等终端控制序列。
   - **其他控制字符**：跳过除 Tab、Newline、Carriage Return 外的所有控制字符。
   - **Carriage Return (code 13)**：转换为 `\n`。
   - **可打印字符**：追加到缓冲区。

3. **停止捕获 (`stopCapturingEarlyInput`)**
   - 移除 `'readable'` 监听器。
   - **不**调用 `setRawMode(false)`，因为 Ink 的 App 几乎同时会进行自己的 stdin 初始化，提前关闭 raw mode 会造成冲突。

4. **消费缓冲区 (`consumeEarlyInput`)**
   - 停止捕获，返回 `trim()` 后的缓冲文本，并清空缓冲区。
   - 由 REPL 层在初始化完成后调用，将文本预填充到输入框。

5. **辅助函数**
   - `hasEarlyInput()`：检查缓冲区是否有内容。
   - `seedEarlyInput(text)`：手动向缓冲区写入文本（用于某些需要预填充输入的场景）。
   - `isCapturingEarlyInput()`：检查当前是否处于捕获状态。

## 具体技术实现

- **模块级状态**：`earlyInputBuffer`、`isCapturing`、`readableHandler` 均为模块级变量，保证单例行为。
- **Escape sequence 解析**：简单状态机，从 ESC (0x1B) 开始跳过直到遇到终止字节范围 `0x40-0x7E`（`@` 到 `~`）。这覆盖了 ANSI 控制序列和大部分终端扩展序列。
- **字素簇删除**：依赖 `lastGrapheme` 处理多码点字符（如带变音符号的字母、emoji ZWJ 序列）的正确删除。

## 关键代码路径与文件引用

- 当前文件：`src/utils/earlyInput.ts`
- 被调用方：
  - `src/entrypoints/cli.tsx`（启动时尽早调用 `startCapturingEarlyInput()`）
  - `src/main.tsx`（某些入口逻辑）
  - `src/screens/REPL.tsx`（REPL 就绪后调用 `consumeEarlyInput()` 注入输入框）
  - `src/ink/components/App.tsx`（Ink 应用层）
- 依赖：
  - `src/utils/intl.js` → `lastGrapheme`

## 依赖与外部交互

| 依赖 | 说明 |
|------|------|
| `process.stdin` | Node.js TTY 可读流 |
| `lastGrapheme` | Unicode 字素簇工具 |

## 风险、边界与改进建议

- **风险**：`process.exit(130)` 在 Ctrl+C 时直接终止进程，跳过了所有后续清理逻辑（如状态保存、临时文件删除）。由于此时应用尚未完全初始化，这是可接受的权衡，但需确保不会发生在已初始化后。
- **边界**：Escape sequence 解析是简化版，不处理 UTF-8 多字节分割问题（`processChunk` 按字符串处理，Bun/Node 的 `'utf8'` 编码流通常已在底层完成 UTF-8 解码）。
- **边界**：`startCapturingEarlyInput` 在 `-p`/`--print` 模式下被禁用，因为 raw mode 会禁用 ISIG（终端 Ctrl+C 信号转换），导致 print 模式无法被中断。
- **边界**：若用户在 `startCapturingEarlyInput` 和 REPL 就绪之间粘贴了大量内容，缓冲区可能累积较大文本；当前无长度上限限制。
- **改进建议**：
  1. 为 `earlyInputBuffer` 增加长度上限（如 4KB），防止恶意或误操作导致内存无限增长。
  2. 考虑在 `stopCapturingEarlyInput` 时恢复 `process.stdin` 的引用计数（`unref()`），避免在测试环境中造成进程挂起。
  3. 将 Escape sequence 解析抽离为独立模块，供其他需要过滤终端控制序列的场景复用。
