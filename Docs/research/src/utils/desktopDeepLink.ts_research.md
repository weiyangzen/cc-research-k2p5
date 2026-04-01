# Research: src/utils/desktopDeepLink.ts

## 场景与职责

该模块负责构建并打开从 Claude CLI 到 Claude Desktop 的“深链接（deep link）”，使用户能够将当前 CLI 会话在 Desktop 应用中恢复。核心场景包括：
- 用户在 CLI 中触发“在 Desktop 中打开”功能（如 `/desktop` 命令或启动时的 DesktopHandoff 提示）。
- 需要检测 Claude Desktop 是否已安装、版本是否兼容。
- 跨平台（macOS、Linux、Windows）以不同机制打开自定义协议链接。
- 区分开发模式（`claude-dev://`）与生产模式（`claude://`）。

## 功能点目的

1. **构建深链接 (`buildDesktopDeepLink`)**
   - 生成 `claude://resume?session={sessionId}&cwd={cwd}` 格式的 URL。
   - 开发模式下使用 `claude-dev` 协议，以便与开发版 Desktop 联调。

2. **检测 Desktop 安装状态 (`isDesktopInstalled`)**
   - macOS：检查 `/Applications/Claude.app` 是否存在。
   - Linux：通过 `xdg-mime query default x-scheme-handler/claude` 判断系统是否注册了协议处理程序。
   - Windows：通过 `reg query HKEY_CLASSES_ROOT\claude` 查询注册表。
   - 开发模式直接返回 `true`（假设开发版 Desktop 正在运行）。

3. **检测 Desktop 版本 (`getDesktopVersion`)**
   - macOS：使用 `defaults read` 读取 `Claude.app` 的 `CFBundleShortVersionString`。
   - Windows：遍历 `%LOCALAPPDATA%\AnthropicClaude` 下的 `app-X.Y.Z` 目录，取最高 semver 版本。

4. **安装状态综合检查 (`getDesktopInstallStatus`)**
   - 返回 `not-installed` / `version-too-old` / `ready` 三种状态。
   - 最低兼容版本为 `1.1.2396`（`MIN_DESKTOP_VERSION`）。
   - 版本检测失败时降级为 `ready`（避免阻塞用户）。

5. **打开深链接 (`openDeepLink`)**
   - macOS 开发模式：通过 AppleScript 通知已运行的 Electron 应用打开 URL（避免 `open` 启动裸 Electron 二进制文件）。
   - macOS 生产模式：使用 `open` 命令。
   - Linux：使用 `xdg-open`。
   - Windows：使用 `cmd /c start "" <url>`。

6. **主入口 (`openCurrentSessionInDesktop`)**
   - 组合上述能力：检查安装 → 构建 URL → 打开链接 → 返回结果或错误信息。

## 具体技术实现

- **协议切换**：`isDevMode()` 通过 `NODE_ENV` 与执行路径中是否包含 `/build-ant/`、`/build-external/` 等目录判断。
- **版本比较**：使用 `semver` 的 `coerce` 与自定义的 `semverGte`（来自 `src/utils/semver.js`）。
- **容错设计**：`execFileNoThrow` 封装所有外部命令调用，非零退出码不会抛异常；版本检测失败时返回 `unknown` 或 `ready`。
- **类型导出**：`DesktopInstallStatus` 为下游组件（如 `DesktopHandoff.tsx`）提供强类型约束。

## 关键代码路径与文件引用

- 当前文件：`src/utils/desktopDeepLink.ts`
- 被调用方：
  - `src/components/DesktopHandoff.tsx`（启动时提示用户切换到 Desktop）
  - `src/commands/desktop/desktop.tsx`（`/desktop` 命令实现）
- 依赖：
  - `src/bootstrap/state.js` → `getSessionId`
  - `src/utils/cwd.js` → `getCwd`
  - `src/utils/execFileNoThrow.js` → 跨平台命令执行
  - `src/utils/file.js` → `pathExists`
  - `src/utils/semver.js` → `gte`
  - `semver`（npm）→ `coerce`

## 依赖与外部交互

| 依赖 | 说明 |
|------|------|
| `fs/promises` | `readdir`（Windows 版本目录枚举） |
| `path` | `join`（Windows 安装路径拼接） |
| `semver` | `coerce`（版本号规范化） |
| `defaults` (macOS) | 读取 app plist 版本 |
| `xdg-mime` (Linux) | 查询 MIME 协议绑定 |
| `reg` (Windows) | 查询注册表协议键 |
| `osascript` (macOS dev) | AppleScript 与 Electron 通信 |

## 风险、边界与改进建议

- **风险**：Windows 版本检测依赖 Squirrel 安装目录结构（`app-X.Y.Z`），若未来安装程序变更，检测将失效。
- **边界**：Linux 下 `xdg-mime` 返回 0 但 stdout 为空时会被正确判定为“未安装”；Windows 下注册表查询失败（如权限不足）会误判为未安装。
- **边界**：开发模式硬编码了 `Electron` 作为 AppleScript 目标应用名，若开发流程或应用 bundle 名称改变需同步更新。
- **改进建议**：
  1. 将平台相关的路径和命令常量抽离到配置对象，便于测试 mock 和后续维护。
  2. 为 Windows 增加通过 `powershell Get-ItemProperty` 的备用注册表读取路径，以应对 `cmd` 受限环境。
  3. 考虑缓存 `getDesktopVersion` 结果（同一次 CLI 会话中多次检查成本较高）。
