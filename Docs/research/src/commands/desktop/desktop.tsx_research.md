# 研究报告：`src/commands/desktop/desktop.tsx`

## 场景与职责

`desktop.tsx` 是 `/desktop`（别名 `/app`）斜杠命令的**实际执行入口**，属于 `local-jsx` 类型命令的懒加载模块。它的唯一职责是：当用户在 REPL 中输入 `/desktop` 并被调度器匹配后，返回一个 React 元素 `<DesktopHandoff />`，由 Ink 在终端内渲染，引导用户将当前 CLI 会话无缝迁移到 Claude Desktop 应用。

该文件本身**不包含业务逻辑**，是一个极其轻量的“命令实现壳层”，遵循项目统一的 `local-jsx` 命令懒加载约定：
- `index.ts` 负责命令元数据（名称、别名、可用性、平台开关、懒加载入口）。
- `desktop.tsx` 负责在被 `load()` 动态导入后，暴露 `call` 函数并返回 JSX。

## 功能点目的

1. **会话迁移入口**：提供从 Claude Code CLI 到 Claude Desktop 的显式切换路径。
2. **懒加载隔离**：将 DesktopHandoff 组件及其依赖（deep link、浏览器打开、session flush 等）从主包中剥离，避免启动时加载。
3. **REPL 集成**：通过 `onDone` 回调与 REPL 的本地 JSX 命令生命周期对接，在 handoff 完成后向用户展示系统级结果消息并触发优雅退出。

## 具体技术实现

### 关键流程

```
用户输入 /desktop
    ↓
REPL.tsx 匹配到 Command(type='local-jsx', name='desktop')
    ↓
await matchingCommand.load()  // 动态导入 ./desktop.js
    ↓
mod.call(onDone, context, args)  // 调用本文件导出的 call
    ↓
返回 <DesktopHandoff onDone={onDone} />
    ↓
REPL 通过 setToolJSX({ jsx, isLocalJSXCommand: true }) 渲染 Ink UI
    ↓
DesktopHandoff 内部执行：检测安装 → flush session → 打开 deep link → onDone 回调
    ↓
_onDone_ 触发 gracefulShutdown(0, "other") 关闭 CLI
```

### 数据结构

- **函数签名**：
  ```ts
  export async function call(
    onDone: (
      result?: string,
      options?: { display?: CommandResultDisplay }
    ) => void
  ): Promise<React.ReactNode>
  ```
  该签名与 `src/types/command.ts` 中定义的 `LocalJSXCommandCall` 一致（本文件只接收 `onDone`，未使用 `context` 与 `args`）。

- **返回的 React 元素**：
  ```tsx
  <DesktopHandoff onDone={onDone} />
  ```
  无额外 props，所有状态与副作用封装在组件内部。

### 协议与命令

- 不涉及网络协议。
- 不涉及子进程命令（这些细节全部下沉到 `DesktopHandoff` 及其依赖 `desktopDeepLink.ts`）。

## 关键代码路径与文件引用

| 路径 | 角色 |
|------|------|
| `src/commands/desktop/desktop.tsx` | 本文件：local-jsx 命令执行体，返回 `<DesktopHandoff />` |
| `src/commands/desktop/index.ts` | 命令元数据与懒加载配置（`load: () => import('./desktop.js')`） |
| `src/components/DesktopHandoff.tsx` | 实际 UI 与 handoff 业务逻辑（检测安装、版本校验、flush、deep link） |
| `src/types/command.ts` | `Command`、`LocalJSXCommandCall`、`CommandResultDisplay` 等类型定义 |
| `src/commands.ts` | 命令注册表，将 `desktop` 导入并加入 `COMMANDS()` 列表 |
| `src/screens/REPL.tsx` | local-jsx 命令调度与 `toolJSX` 渲染（行 ~3264 `mod.call(onDone, context, commandArgs)`） |
| `src/utils/desktopDeepLink.ts` | deep link 构建、桌面端安装检测、版本比较、打开协议 |
| `src/utils/browser.ts` | 当未安装时打开浏览器下载页 |
| `src/utils/sessionStorage.ts` | `flushSessionStorage()` 持久化当前会话 |
| `src/utils/gracefulShutdown.ts` | handoff 成功后优雅退出进程 |

## 依赖与外部交互

### 直接依赖

- `react`：返回 React 元素。
- `../../commands.js`：仅导入类型 `CommandResultDisplay`。
- `../../components/DesktopHandoff.js`：核心 UI 组件。

### 间接依赖（通过 DesktopHandoff）

- `../utils/desktopDeepLink.js`：平台特定的安装检测与 deep link 打开。
- `../utils/browser.js`：下载页跳转。
- `../utils/sessionStorage.js`：会话落盘。
- `../utils/gracefulShutdown.js`：进程退出。
- `../ink.js`：Ink 组件（`Box`, `Text`, `useInput`, `LoadingState` 等）。

### 外部系统交互

- **Claude Desktop 应用**：通过 `claude://resume?session={id}&cwd={cwd}` 或 `claude-dev://` deep link 唤醒。
- **操作系统**：
  - macOS：`/Applications/Claude.app` 检测、`defaults read` 读版本、`open` 打开链接。
  - Windows：注册表协议检测、`%LOCALAPPDATA%/AnthropicClaude/app-*` 版本扫描、`cmd /c start` 打开链接。
- **浏览器**：未安装或版本过旧时跳转 `https://clau.de/desktop` 与平台下载链接。

## 风险、边界与改进建议

### 风险

1. **平台白名单硬编码**：命令仅在 `darwin` 与 `win32 && x64` 启用。Linux 用户完全看不到该命令，即使其系统可通过 `xdg-open` 处理 `claude://`（`desktopDeepLink.ts` 内部其实有 Linux 实现，但命令层面被屏蔽）。
2. **无测试覆盖**：项目内未找到针对 `desktop.tsx`、`DesktopHandoff.tsx` 或 `desktopDeepLink.ts` 的单元/集成测试。
3. **懒加载路径耦合**：`index.ts` 中 `load: () => import('./desktop.js')` 假设构建产物为 `.js`；若打包工具变更输出格式，需同步修改。
4. **异常处理在上游**：`desktop.tsx` 本身不捕获 `DesktopHandoff` 抛出的异常，依赖 REPL 的 `mod.call` 调用处已有 `try/catch`（见 REPL.tsx）。

### 边界

- **claude.ai 专属**：`availability: ['claude-ai']` 意味着 Console API key 用户、Bedrock/Vertex 用户不会看到该命令。
- **非桥接安全**：`isBridgeSafeCommand` 在 `commands.ts` 中默认阻止所有 `local-jsx` 命令从 Remote Control 桥接执行；`/desktop` 无法在移动端/web 客户端被触发。
- **无参数**：命令不接受任何参数；用户无法指定目标会话或自定义行为。

### 改进建议

1. **扩展 Linux 支持**：若产品策略允许，可在 `index.ts` 的 `isSupportedPlatform()` 中加入 Linux，利用 `desktopDeepLink.ts` 已有的 `xdg-open` 路径。
2. **增加自动化测试**：至少为 `desktopDeepLink.ts` 中的 `getDesktopInstallStatus` 与 `buildDesktopDeepLink` 增加单元测试；为 `DesktopHandoff` 增加 Ink 渲染测试（模拟不同状态流转）。
3. **参数化 handoff**：可考虑允许 `/desktop --no-exit` 或 `/desktop --copy-url`，让用户仅获取 deep link 而不强制退出 CLI。
4. **错误信息国际化**：当前 `DesktopHandoff` 与 `desktopDeepLink.ts` 中的提示文本均为硬编码英文，若产品未来需要多语言，需抽离文案。
5. **版本号常量外置**：`MIN_DESKTOP_VERSION = '1.1.2396'` 写死在 `desktopDeepLink.ts` 中，建议改为从远程配置或 package 元数据读取，避免每次 Desktop 发版都要改 CLI 代码。
