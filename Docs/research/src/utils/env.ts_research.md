# Research: src/utils/env.ts

## 场景与职责

该模块是 Claude Code 环境探测的核心基础设施，提供对运行环境的全面感知能力。它检测终端类型、部署平台、WSL、CI/CD 环境、SSH 会话、包管理器、运行时等信息，并以 `env` 对象的形式导出供全系统使用。大量分析、telemetry、功能开关、UI 适配逻辑都依赖此模块的输出。

## 功能点目的

1. **全局配置文件路径 (`getGlobalClaudeFile`)**
   - 优先返回 `~/.claude/.claude{suffix}.json`；若存在旧版 `.config.json` 则兼容返回旧路径。
   - 受 `CLAUDE_CONFIG_DIR` 环境变量覆盖。

2. **网络可达性检测 (`hasInternetAccess`)**
   - 尝试向 `1.1.1.1` 发送 HEAD 请求（1 秒超时），判断是否有外网。
   - 使用 `axios` 并 memoize 缓存结果。

3. **包管理器与运行时检测 (`detectPackageManagers` / `detectRuntimes`)**
   - 通过 `which` 检查 `npm`/`yarn`/`pnpm` 和 `bun`/`deno`/`node` 是否存在。
   - memoize 缓存，避免重复子进程调用。

4. **WSL 环境检测 (`isWslEnvironment` / `isNpmFromWindowsPath`)**
   - 检查 `/proc/sys/fs/binfmt_misc/WSLInterop` 判断是否在 WSL 中。
   - `isNpmFromWindowsPath` 进一步判断 WSL 中使用的 `npm` 是否来自 Windows 侧（`/mnt/c/...`）。

5. **Conductor 检测 (`isConductor`)**
   - 通过 `__CFBundleIdentifier` 判断是否在 Conductor 应用中运行。

6. **终端类型检测 (`detectTerminal`)**
   - 大量启发式规则，按优先级检测：
     - IDE 终端：Cursor、Windsurf、VS Code、JetBrains 全家桶、Android Studio、Visual Studio
     - 终端模拟器：Ghostty、Kitty、iTerm、tmux、screen、Konsole、GNOME Terminal、Alacritty、Windows Terminal 等
     - WSL、SSH 会话
     - 回退到 `TERM` 环境变量或 `non-interactive`
   - JetBrains IDE 列表以常量 `JETBRAINS_IDES` 导出，供 `envDynamic.ts` 复用。

7. **部署环境检测 (`detectDeploymentEnvironment`)**
   - 云开发环境：Codespaces、Gitpod、Replit、Glitch
   - 云平台：Vercel、Railway、Render、Netlify、Heroku、Fly.io、Cloudflare Pages、Deno Deploy、AWS (Lambda/Fargate/ECS/EC2)、GCP、Azure、DigitalOcean、HuggingFace Spaces
   - CI/CD：GitHub Actions、GitLab CI、CircleCI、Buildkite
   - 容器：Kubernetes、Docker
   - 回退：`unknown-{platform}`

8. **SSH 会话检测 (`isSSHSession`)**
   - 检查 `SSH_CONNECTION`、`SSH_CLIENT`、`SSH_TTY`。

9. **`env` 导出对象**
   - 聚合上述所有检测，提供统一接口：
     - `hasInternetAccess`, `isCI`, `platform`, `arch`, `nodeVersion`, `terminal`, `isSSH`, `getPackageManagers`, `getRuntimes`, `isRunningWithBun`, `isWslEnvironment`, `isNpmFromWindowsPath`, `isConductor`, `detectDeploymentEnvironment`
   - `platform` 对非 `win32`/`darwin` 统一归一化为 `linux`。

10. **分析用主机平台覆盖 (`getHostPlatformForAnalytics`)**
    - 允许通过 `CLAUDE_CODE_HOST_PLATFORM` 覆盖检测到的平台，用于容器/远程环境中主机平台与容器 OS 不一致的场景。

## 具体技术实现

- **memoize 缓存**：大量使用 `lodash-es/memoize` 缓存环境探测结果，避免热路径上的重复计算。
- **文件系统探测**：`detectDeploymentEnvironment` 中读取 `/sys/hypervisor/uuid` 判断 AWS EC2；检查 `/.dockerenv` 判断 Docker。
- **环境变量扫描**：终端和部署检测几乎完全依赖 `process.env` 的字符串匹配。
- **平台归一化**：`env.platform` 将非 Windows/macOS 平台统一视为 `linux`，简化下游判断。

## 关键代码路径与文件引用

- 当前文件：`src/utils/env.ts`
- 被调用方（极广泛，仅列部分）：
  - `src/utils/envDynamic.ts`（扩展动态检测）
  - `src/services/analytics/metadata.ts`
  - `src/setup.ts`
  - `src/utils/config.ts` / `src/utils/ide.ts` / `src/utils/theme.ts`
  - `src/components/Onboarding.tsx` / `src/components/LogoV2/*.tsx`
  - `src/commands/install.tsx` / `src/commands/chrome/chrome.tsx`
  - `src/tools/BashTool/UI.tsx` / `src/tools/BashTool/prompt.ts`
  - 以及数十个其他模块
- 依赖：
  - `lodash-es/memoize.js`
  - `os.homedir`, `path.join`
  - `axios`（网络检测）
  - `src/constants/oauth.js` → `fileSuffixForOauthConfig`
  - `src/utils/bundledMode.js` → `isRunningWithBun`
  - `src/utils/envUtils.js` → `getClaudeConfigHomeDir`, `isEnvTruthy`
  - `src/utils/findExecutable.js` → `findExecutable`
  - `src/utils/fsOperations.js` → `getFsImplementation`
  - `src/utils/which.js` → `which`

## 依赖与外部交互

| 依赖 | 说明 |
|------|------|
| `process.env` | 大量环境变量读取 |
| `axios` | 外网探测 |
| `fs` | EC2 UUID、Docker 检测 |
| `which` | 命令存在性检测 |

## 风险、边界与改进建议

- **风险**：`hasInternetAccess` 向 `1.1.1.1` 发起 HTTP 请求，在某些企业代理或防火墙环境中可能被拦截或误报；1 秒超时在慢网络下可能不够。
- **边界**：终端检测依赖环境变量，若用户手动修改 `TERM_PROGRAM` 等变量，可能导致错误识别。
- **边界**：`detectDeploymentEnvironment` 的检测列表需要随新平台出现而持续维护，否则会产生大量 `unknown`。
- **边界**：`isNpmFromWindowsPath` 仅在 WSL 中有效，且假设 Windows 盘挂载在 `/mnt/c/`，对自定义 WSL 挂载点不兼容。
- **改进建议**：
  1. `hasInternetAccess` 增加对 `http://detectportal.firefox.com` 或 `http://clients3.google.com` 的备用探测点，提高可靠性。
  2. 将 `detectTerminal` 中的 IDE/终端映射表抽离到独立 JSON/TS 配置文件，便于非工程师更新。
  3. 为 `detectDeploymentEnvironment` 增加 telemetry 回传未识别环境的信号，帮助产品团队发现新兴平台。
