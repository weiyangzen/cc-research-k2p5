# 研究文档：src/commands/desktop

> 研究范围：代码、脚本、配置、测试及必要实现上下文。不涉及 README / docs / Docs / markdown 等文档内容。
> 生成时间：2026-03-31

---

## 一、场景与职责

`src/commands/desktop/` 是 Claude Code CLI 中 `/desktop`（别名 `/app`）斜杠命令的实现目录。该命令的核心职责是：**将当前终端会话无缝迁移到 Claude Desktop 应用继续执行**。

典型使用场景：
- 用户在终端中使用 Claude Code CLI 进行了一段时间的交互，希望切换到具有图形界面、视觉差异对比、实时应用预览、并行会话等能力的 Claude Desktop。
- 用户输入 `/desktop` 后，CLI 检测本地是否安装了兼容版本的 Claude Desktop，若满足条件则通过深度链接（deep link）将当前 `sessionId` 和 `cwd` 传递给 Desktop 应用，随后 CLI 优雅退出。
- 若 Desktop 未安装或版本过旧，则提示用户下载或更新。

该命令属于 **local-jsx** 类型命令，即通过 Ink（React for Terminal）渲染交互式 TUI，而非直接输出文本。

---

## 二、功能点目的

| 功能点 | 目的 |
|--------|------|
| **平台可用性控制** | 仅对 macOS 和 Windows x64 平台暴露命令；Linux 及非 x64 Windows 隐藏或禁用。 |
| **订阅权限控制** | 命令标记 `availability: ['claude-ai']`，仅对 claude.ai 订阅用户可见（通过 `meetsAvailabilityRequirement` 过滤）。 |
| **Desktop 安装检测** | 检查 `/Applications/Claude.app`（macOS）、注册表协议（Windows）、`xdg-mime`（Linux，虽然命令本身不支持 Linux，但底层工具函数支持）。 |
| **版本兼容性校验** | 要求 Desktop 版本不低于 `1.1.2396`，过旧时引导用户更新。 |
| **会话持久化刷新** | 在打开 Desktop 前调用 `flushSessionStorage()`，确保当前会话的 JSONL 转录文件已落盘，Desktop 可以完整恢复上下文。 |
| **深度链接跳转** | 构造 `claude://resume?session=<id>&cwd=<path>`（开发模式为 `claude-dev://`）并调用系统命令打开。 |
| **优雅关闭 CLI** | 会话成功转移后，调用 `gracefulShutdown(0, "other")` 关闭终端进程，避免用户同时在 CLI 和 Desktop 中操作同一会话。 |
| **下载引导** | 未安装/版本过旧时，通过 `openBrowser()` 打开官方下载页，并给出 `https://clau.de/desktop` 文档链接。 |

---

## 三、具体技术实现

### 3.1 目录结构与文件清单

```
src/commands/desktop/
├── index.ts          # 命令元数据定义（类型、名称、别名、可用性、平台开关）
└── desktop.tsx       # 命令入口：导出 call 函数，渲染 DesktopHandoff 组件
```

### 3.2 命令注册与类型

在 `src/commands.ts` 中，`desktop` 被静态导入并加入 `COMMANDS` 数组：

```ts
import desktop from './commands/desktop/index.js'
// ...
const COMMANDS = memoize((): Command[] => [
  // ...
  desktop,
  // ...
])
```

命令类型定义（`src/types/command.ts`）：
- `type: 'local-jsx'` — 使用 React/Ink 渲染交互界面。
- `load: () => import('./desktop.js')` — 懒加载实现，减少启动开销。

### 3.3 平台与权限开关

`src/commands/desktop/index.ts`：

```ts
function isSupportedPlatform(): boolean {
  if (process.platform === 'darwin') return true
  if (process.platform === 'win32' && process.arch === 'x64') return true
  return false
}

const desktop = {
  type: 'local-jsx',
  name: 'desktop',
  aliases: ['app'],
  description: 'Continue the current session in Claude Desktop',
  availability: ['claude-ai'],
  isEnabled: isSupportedPlatform,
  get isHidden() { return !isSupportedPlatform() },
  load: () => import('./desktop.js'),
} satisfies Command
```

- `isEnabled` 和 `isHidden` 双重控制：不满足平台条件时，命令既不可用，也不在帮助/自动补全中显示。
- `availability: ['claude-ai']` 使得 `getCommands()` 中的 `meetsAvailabilityRequirement()` 会进一步过滤，确保仅对 claude.ai OAuth 订阅者展示。

### 3.4 核心交互组件：DesktopHandoff

`src/components/DesktopHandoff.tsx` 是状态机驱动的 Ink 组件，状态定义：

```ts
type DesktopHandoffState =
  | 'checking'
  | 'prompt-download'
  | 'flushing'
  | 'opening'
  | 'success'
  | 'error'
```

**状态流转：**

1. `checking`（初始）
   - 调用 `getDesktopInstallStatus()` 检测安装与版本。
   - 结果分支：
     - `not-installed` → `prompt-download`
     - `version-too-old` → `prompt-download`
     - `ready` → `flushing`

2. `prompt-download`
   - 显示原因（未安装 / 版本过旧）并询问 `Download now? (y/n)`。
   - 用户按 `y/Y`：调用 `openBrowser(getDownloadUrl())`，然后 `onDone(...)` 返回系统消息，命令结束。
   - 用户按 `n/N`：返回取消消息，命令结束。
   - 错误状态下按任意键：返回错误消息，命令结束。

3. `flushing`
   - 调用 `flushSessionStorage()` 强制将当前会话的 JSONL 写入磁盘。
   - 完成后进入 `opening`。

4. `opening`
   - 调用 `openCurrentSessionInDesktop()` 打开深度链接。
   - 成功 → `success`；失败 → `error`。

5. `success`
   - 渲染 "Opening in Claude Desktop…" 500ms 后：
     - `onDone("Session transferred to Claude Desktop", { display: "system" })`
     - `gracefulShutdown(0, "other")` 退出进程。

6. `error`
   - 显示错误信息，等待用户按任意键确认后 `onDone(error, { display: "system" })`。

### 3.5 深度链接与 Desktop 检测逻辑

`src/utils/desktopDeepLink.ts` 是全部 Desktop 交互的底层实现。

#### 3.5.1 开发模式判定

```ts
function isDevMode(): boolean {
  if (process.env.NODE_ENV === 'development') return true
  const pathsToCheck = [process.argv[1] || '', process.execPath || '']
  const buildDirs = ['/build-ant/', '/build-ant-native/', '/build-external/', '/build-external-native/']
  return pathsToCheck.some(p => buildDirs.some(dir => p.includes(dir)))
}
```

开发模式影响深度链接协议：`claude-dev://` vs `claude://`。

#### 3.5.2 Desktop 安装检测

| 平台 | 检测方式 |
|------|----------|
| macOS | `pathExists('/Applications/Claude.app')` |
| Linux | `xdg-mime query default x-scheme-handler/claude`（虽然命令对 Linux 用户隐藏，但工具函数支持） |
| Windows | `reg query HKEY_CLASSES_ROOT\claude /ve` |
| 开发模式 | 直接返回 `true`（假设开发者正在运行 Electron 调试版本） |

#### 3.5.3 版本检测

- **macOS**：`defaults read /Applications/Claude.app/Contents/Info.plist CFBundleShortVersionString`
- **Windows**：扫描 `%LOCALAPPDATA%\AnthropicClaude` 下的 `app-X.Y.Z` 目录，按 semver 排序取最高版本。
- 最低版本要求：`MIN_DESKTOP_VERSION = '1.1.2396'`

#### 3.5.4 深度链接构造

```ts
function buildDesktopDeepLink(sessionId: string): string {
  const protocol = isDevMode() ? 'claude-dev' : 'claude'
  const url = new URL(`${protocol}://resume`)
  url.searchParams.set('session', sessionId)
  url.searchParams.set('cwd', getCwd())
  return url.toString()
}
```

示例：`claude://resume?session=550e8400-e29b-41d4-a716-446655440000&cwd=/home/user/project`

#### 3.5.5 打开深度链接

| 平台 | 命令 |
|------|------|
| macOS 生产 | `open <url>` |
| macOS 开发 | `osascript -e 'tell application "Electron" to open location "<url>"'` |
| Linux | `xdg-open <url>` |
| Windows | `cmd /c start "" <url>` |

### 3.6 会话刷新与优雅关闭

- `flushSessionStorage()`（`src/utils/sessionStorage.ts`）
  - 触发 `Project.flush()`，将内存中的 JSONL 写入队列全部落盘。
  - 包含 `pendingEntries`、`writeQueues` 的排空，以及 `activeDrain` 的等待。

- `gracefulShutdown()`（`src/utils/gracefulShutdown.ts`）
  - 清理终端模式（Kitty keyboard、alt screen、mouse tracking 等）。
  - 打印 resume hint（`claude --resume <sessionId>`）。
  - 运行 cleanup registry、SessionEnd hooks、analytics flush。
  - 最终 `process.exit(0)`。

### 3.7 Desktop Upsell（关联功能）

`src/components/DesktopUpsell/DesktopUpsellStartup.tsx` 是一个与 `/desktop` 命令共享 `DesktopHandoff` 组件的推广入口。它在 CLI 启动时根据 GrowthBook 配置 `tengu_desktop_upsell` 决定是否弹出对话框：

- 选项："Open in Claude Code Desktop" / "Not now" / "Don't ask again"
- 选择 "try" 后，直接渲染 `<DesktopHandoff onDone={...} />`，复用相同的手递手逻辑。
- 全局配置字段：`desktopUpsellDismissed`、`desktopUpsellSeenCount`（最多展示 3 次）。

---

## 四、关键代码路径与文件引用

### 4.1 命令定义与注册

| 文件 | 作用 |
|------|------|
| `src/commands/desktop/index.ts` | 命令元数据：名称、别名、平台开关、可用性、懒加载入口。 |
| `src/commands/desktop/desktop.tsx` | `local-jsx` 命令实现，导出 `call` 函数渲染 `DesktopHandoff`。 |
| `src/commands.ts` | 全局命令注册表，静态导入 `desktop` 并加入 `COMMANDS` 列表。 |
| `src/types/command.ts` | `Command`、`LocalJSXCommand`、`LocalJSXCommandOnDone` 等类型定义。 |

### 4.2 UI 与状态机

| 文件 | 作用 |
|------|------|
| `src/components/DesktopHandoff.tsx` | 核心 Ink 组件，管理 `checking → ... → success/error` 状态机，处理用户输入、刷新会话、打开深度链接、关闭 CLI。 |
| `src/components/DesktopUpsell/DesktopUpsellStartup.tsx` | 启动时推广弹窗，选择 "try" 后复用 `DesktopHandoff`。 |
| `src/components/design-system/LoadingState.tsx` | `DesktopHandoff` 在 `checking/flushing/opening/success` 状态下渲染的加载组件。 |

### 4.3 Desktop 检测与深度链接

| 文件 | 作用 |
|------|------|
| `src/utils/desktopDeepLink.ts` | 安装检测、版本读取、semver 比较、深度链接构造与打开。 |
| `src/utils/browser.ts` | `openBrowser()`，用于引导用户到下载页。 |
| `src/utils/sessionStorage.ts` | `flushSessionStorage()`，确保会话落盘。 |
| `src/utils/gracefulShutdown.ts` | `gracefulShutdown()`，成功转移后退出 CLI。 |
| `src/bootstrap/state.ts` | `getSessionId()`、`getCwd()` 提供深度链接所需参数。 |

### 4.4 相关但非直接调用的同域代码

| 文件 | 作用 |
|------|------|
| `src/utils/claudeDesktop.ts` | 读取 Claude Desktop 的 `claude_desktop_config.json`（MCP 服务器配置），被 `/mcp` 等命令使用，与 `/desktop` 无直接调用关系，但属于同一功能域。 |
| `src/utils/deepLink/registerProtocol.ts` | 注册 `claude-cli://` 协议（让 OS 能打开 CLI），方向与 `/desktop` 发出的 `claude://` 相反。 |
| `src/utils/deepLink/protocolHandler.ts` | 处理 `--handle-uri` 参数，解析并启动终端。 |

---

## 五、依赖与外部交互

### 5.1 内部依赖图（简化）

```
src/commands/desktop/index.ts
    └── src/commands/desktop/desktop.tsx
        └── src/components/DesktopHandoff.tsx
            ├── src/utils/desktopDeepLink.ts
            │   ├── src/bootstrap/state.ts (getSessionId, getCwd)
            │   ├── src/utils/execFileNoThrow.ts
            │   ├── src/utils/file.ts (pathExists)
            │   └── semver (coerce, gte)
            ├── src/utils/sessionStorage.ts (flushSessionStorage)
            ├── src/utils/gracefulShutdown.ts (gracefulShutdown)
            ├── src/utils/browser.ts (openBrowser)
            ├── src/utils/errors.ts (errorMessage)
            └── src/ink.js (Box, Text, useInput)
```

### 5.2 外部系统交互

| 外部系统 | 交互方式 | 说明 |
|----------|----------|------|
| **macOS 文件系统** | `fs/promises` + `pathExists` | 检查 `/Applications/Claude.app` 是否存在。 |
| **macOS defaults** | `execFileNoThrow('defaults', ['read', ...])` | 读取 Desktop 应用版本号。 |
| **macOS open** | `execFileNoThrow('open', [deepLinkUrl])` | 打开 `claude://` 深度链接。 |
| **Windows 注册表** | `execFileNoThrow('reg', ['query', ...])` | 检测协议处理器是否存在。 |
| **Windows 文件系统** | `fs/promises.readdir` | 扫描 `%LOCALAPPDATA%\AnthropicClaude\app-*` 获取版本。 |
| **Windows cmd** | `execFileNoThrow('cmd', ['/c', 'start', '', url])` | 打开深度链接。 |
| **Linux xdg** | `xdg-mime` / `xdg-open` | 工具函数支持，但命令本身不对 Linux 用户暴露。 |
| **浏览器** | `openBrowser(getDownloadUrl())` | 引导用户到 `claude.ai/api/desktop/.../latest/redirect`。 |
| **Claude Desktop** | `claude://resume?session=...&cwd=...` | 通过 OS 协议处理器将 session 和 cwd 传递给 Desktop 应用。 |

### 5.3 配置与特性开关

- **GrowthBook**：`tengu_desktop_upsell` 控制启动弹窗是否展示（`DesktopUpsellStartup`）。
- **全局配置**（`src/utils/config.ts`）：`desktopUpsellDismissed`、`desktopUpsellSeenCount` 控制弹窗频次。
- **环境变量**：`NODE_ENV`、`process.argv[1]`、`process.execPath` 共同决定 `isDevMode()`，影响协议头。

---

## 六、风险、边界与改进建议

### 6.1 已知风险

1. **平台判断与工具函数不一致**
   - `src/commands/desktop/index.ts` 仅支持 `darwin` 和 `win32+x64`。
   - 但 `src/utils/desktopDeepLink.ts` 中的 `isDesktopInstalled()` 和 `openDeepLink()` 却包含了对 `linux` 的实现。
   - **风险**：如果未来有其他入口（如 SDK、测试、脚本）直接调用 `openCurrentSessionInDesktop()`，可能在 Linux 上产生未经验证的执行路径，而命令层没有兜底。

2. **开发模式硬编码路径**
   - `isDevMode()` 通过检查 `process.execPath` 是否包含 `/build-ant/`、`/build-external/` 等字符串来判断。
   - **风险**：如果构建目录命名变更或新增 CI 路径，开发模式判断会失效，导致开发环境使用 `claude://` 而非 `claude-dev://`，可能把开发 session 发送到用户安装的正式版 Desktop。

3. **Windows 版本检测依赖 Squirrel 目录结构**
   - 通过扫描 `%LOCALAPPDATA%\AnthropicClaude\app-*` 获取版本。
   - **风险**：如果 Desktop 安装程序从 Squirrel 迁移到 MSIX 或其他打包格式，目录结构变化将导致版本检测失败，用户会被误判为 "version-too-old" 或 "not-installed"。

4. **macOS 开发模式 AppleScript 硬编码 "Electron"**
   - `osascript -e 'tell application "Electron" to open location "..."'`
   - **风险**：如果开发者本地运行了多个 Electron 应用，或 Desktop 开发版本的 bundle ID / 应用名称不是 "Electron"，AppleScript 会打开错误的应用或失败。

5. **会话刷新与深度链接打开之间无原子性保证**
   - `flushSessionStorage()` 和 `openDeepLink()` 是两个独立的异步调用。
   - **风险**：虽然概率极低，但如果 `flush` 成功后、打开 Desktop 前 CLI 进程被杀死，会话已落盘但用户未收到 Desktop 窗口，只能手动通过 `--resume` 恢复。

6. **无单元测试覆盖**
   - 搜索整个 `src` 目录，未找到任何 `*.test.*` 文件与 `desktop` 相关。
   - **风险**：对 `desktopDeepLink.ts` 中的平台特定逻辑（注册表读取、plist 读取、Squirrel 目录扫描）缺乏回归保护，重构时容易引入跨平台回归。

### 6.2 边界情况

| 边界 | 当前行为 |
|------|----------|
| Desktop 未安装 | 进入 `prompt-download` 状态，询问是否下载。 |
| Desktop 版本过旧 | 同样进入 `prompt-download`，但提示文案包含所需最低版本。 |
| 非支持平台（Linux / ARM Windows） | 命令在注册阶段即被 `isHidden` / `isEnabled` 过滤，用户看不到 `/desktop`。 |
| 非 claude.ai 订阅用户 | `availability: ['claude-ai']` 过滤，命令不可见。 |
| 开发模式 | 跳过安装检测，直接构造 `claude-dev://` 链接；macOS 开发模式使用 AppleScript 定位 Electron。 |
| 打开深度链接失败 | 返回 `error` 状态，显示 `Failed to open Claude Desktop. Please try opening it manually.` |
| 用户按 `n` 拒绝下载 | 返回系统消息：`The desktop app is required for /desktop. Learn more at https://clau.de/desktop` |

### 6.3 改进建议

1. **统一平台支持策略**
   - 建议将 `desktopDeepLink.ts` 中的 Linux 支持明确标记为实验性，或在 `isDesktopInstalled` 最前面加入与命令层一致的 `isSupportedPlatform()` 守卫，避免非预期调用。

2. **为开发模式增加更可靠的检测机制**
   - 除了路径字符串匹配，可引入环境变量（如 `CLAUDE_CODE_DEV_MODE=1`）作为显式开关，降低对构建目录命名的耦合。

3. **增强 Windows 版本检测的鲁棒性**
   - 在 Squirrel 目录扫描失败时，可尝试读取 Windows 注册表中 Desktop 的 `DisplayVersion` 或 Uninstall 键值，作为 fallback。

4. **macOS 开发模式使用 bundle identifier 而非应用名称**
   - 将 `tell application "Electron"` 改为 `tell application id "<bundle-id>"`，避免与其他 Electron 应用冲突。

5. **添加单元测试 / 集成测试**
   - 对 `desktopDeepLink.ts` 中的 `buildDesktopDeepLink`、`getDesktopInstallStatus`（通过 mock `execFileNoThrow` 和 `pathExists`）进行测试。
   - 对 `DesktopHandoff` 组件的状态机流转进行 Ink 测试（项目已使用 Ink，可参考其他命令的测试模式）。

6. **考虑在 `flushing` 成功后预生成 `--resume` 提示**
   - 如果 `openDeepLink` 失败，当前仅显示错误信息；可以在错误消息中附带 `claude --resume <sessionId>` 的精确命令，帮助用户手动恢复。

7. **Telemetry 增强**
   - 当前 `DesktopUpsellStartup` 有 `tengu_desktop_upsell_shown` 事件，但 `/desktop` 命令本身似乎没有独立的 analytics event。建议在手递手成功/失败时分别记录事件，便于分析转化率与失败原因分布。

---

## 七、附录：快速引用

### 7.1 命令元数据

```ts
// src/commands/desktop/index.ts
{
  type: 'local-jsx',
  name: 'desktop',
  aliases: ['app'],
  description: 'Continue the current session in Claude Desktop',
  availability: ['claude-ai'],
  isEnabled: () => process.platform === 'darwin' || (process.platform === 'win32' && process.arch === 'x64'),
}
```

### 7.2 深度链接格式

```
生产: claude://resume?session=<uuid>&cwd=<encoded_path>
开发: claude-dev://resume?session=<uuid>&cwd=<encoded_path>
```

### 7.3 最低版本要求

```ts
// src/utils/desktopDeepLink.ts
const MIN_DESKTOP_VERSION = '1.1.2396'
```

### 7.4 下载链接

```ts
// src/components/DesktopHandoff.tsx
macOS: https://claude.ai/api/desktop/darwin/universal/dmg/latest/redirect
Windows: https://claude.ai/api/desktop/win32/x64/exe/latest/redirect
```
