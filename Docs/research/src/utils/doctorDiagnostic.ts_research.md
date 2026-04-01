# Research: src/utils/doctorDiagnostic.ts

## 场景与职责

该模块是 `/doctor` 命令的核心诊断引擎，负责全面检测 Claude Code 的安装状态、配置正确性、环境兼容性，并生成结构化的诊断报告。它覆盖 npm 全局/本地安装、原生安装、包管理器安装、开发模式等多种安装来源，能够识别冲突安装、PATH 配置问题、权限问题、自动更新状态、ripgrep 可用性等。

## 功能点目的

1. **安装类型判定 (`getCurrentInstallationType`)**
   - `development`：`NODE_ENV === 'development'`。
   - `package-manager` / `native`：通过 `isInBundledMode()` 区分，进一步检测 Homebrew、Winget、Mise、Asdf、Pacman、Deb、Rpm、Apk。
   - `npm-local`：通过 `isRunningFromLocalInstallation()` 判断。
   - `npm-global`：通过标准 npm 全局路径前缀或 `npm config get prefix` 判定。
   - `unknown`：无法识别时回退。

2. **安装路径解析 (`getInstallationPath` / `getInvokedBinary`)**
   - 开发模式返回 `cwd`；原生安装返回 `realpath(process.execPath)` 或 `which('claude')`；npm 安装返回 `process.argv[0]` 或 `process.argv[1]`。

3. **多安装冲突检测 (`detectMultipleInstallations`)**
   - 检测本地安装（`~/.claude/local`）。
   - 检测全局 npm 安装（通过 `npm -g config get prefix` 定位 bin 与 lib 目录）。
   - 区分正常 npm-global 与 orphaned package（有包无 bin 链接）。
   - 排除当前正在运行的 Homebrew cask 安装（通过解析 symlink 到 `Caskroom` 判断）。
   - 检测原生安装（`~/.local/bin/claude`、`~/.local/share/claude`）。

4. **配置问题检测 (`detectConfigurationIssues`)**
   - **managed-settings 前向兼容**：读取原始 `managed-settings.json`，检查 `strictPluginOnlyCustomization` 是否为预期类型（`boolean` 或已知 surface 数组），提前发现管理员配置错误。
   - **PATH 检查**：原生安装时检查 `~/.local/bin` 是否在 `PATH` 中（支持 Windows 与 Unix，处理尾部斜杠、`~`/`$HOME` 展开）。
   - **安装方式与配置不匹配**：如实际为 `npm-local` 但配置为 `native`，或相反。
   - **别名检查**：`npm-local` 未在 PATH 中时，检查 `claude` alias 是否存在及是否有效。

5. **Linux Sandbox Glob 警告 (`detectLinuxGlobPatternWarnings`)**
   - 在 Linux 平台上，若 sandbox 权限规则包含 glob 模式，提示用户这些模式在 Linux 下对 Edit/Read 规则不生效。

6. **综合诊断入口 (`getDoctorDiagnostic`)**
   - 聚合上述所有检查，生成 `DiagnosticInfo`。
   - 额外添加：
     - 原生安装场景下遗留 npm 安装的清理建议。
     - npm-global 安装时的全局更新权限检查（`checkGlobalInstallPermissions`）。
     - ripgrep 状态（`getRipgrepStatus`）。
     - 包管理器信息（若为 `package-manager` 安装）。
     - 自动更新状态（`getAutoUpdaterDisabledReason`）。

## 具体技术实现

- **路径标准化**：Windows 下统一将反斜杠替换为正斜杠后再做字符串匹配。
- **命令执行**：大量使用 `execFileNoThrow` 与 `execa`，默认不抛异常，失败时优雅降级。
- **文件系统探测**：通过 `getFsImplementation().stat()` 探测安装目录存在性。
- **配置读取**：`getGlobalConfig()` 提供用户全局配置；`getManagedFilePath()` 提供受管策略文件路径。
- **版本信息**：`MACRO.VERSION` 提供当前构建版本；`MACRO.PACKAGE_URL` 用于生成卸载命令。

## 关键代码路径与文件引用

- 当前文件：`src/utils/doctorDiagnostic.ts`
- 被调用方：
  - `src/screens/Doctor.tsx`
  - `src/commands/doctor/doctor.tsx`
  - `src/cli/update.ts`
  - `src/cli/handlers/util.tsx`
  - `src/hooks/notifs/useNpmDeprecationNotification.tsx`
  - `src/utils/status.tsx`
  - `src/components/AutoUpdater.tsx` / `src/components/AutoUpdaterWrapper.tsx`
  - `src/utils/nativeInstaller/installer.ts`
- 依赖：
  - `src/utils/autoUpdater.js` → `checkGlobalInstallPermissions`
  - `src/utils/bundledMode.js` → `isInBundledMode`
  - `src/utils/config.js` → `getGlobalConfig`, `getAutoUpdaterDisabledReason`, `formatAutoUpdaterDisabledReason`
  - `src/utils/cwd.js` → `getCwd`
  - `src/utils/envUtils.js` → `isEnvTruthy`
  - `src/utils/execFileNoThrow.js` → 命令执行
  - `src/utils/fsOperations.js` → `getFsImplementation`
  - `src/utils/localInstaller.js` → `isRunningFromLocalInstallation`, `localInstallationExists`, `getShellType`
  - `src/utils/nativeInstaller/packageManagers.js` → 各包管理器检测
  - `src/utils/platform.js` → `getPlatform`
  - `src/utils/ripgrep.js` → `getRipgrepStatus`
  - `src/utils/sandbox/sandbox-adapter.js` → `SandboxManager`
  - `src/utils/settings/managedPath.js` → `getManagedFilePath`
  - `src/utils/settings/types.js` → `CUSTOMIZATION_SURFACES`
  - `src/utils/shellConfig.js` → `findClaudeAlias`, `findValidClaudeAlias`, `getShellConfigPaths`
  - `src/utils/slowOperations.js` → `jsonParse`
  - `src/utils/which.js` → `which`

## 依赖与外部交互

| 依赖 | 说明 |
|------|------|
| `execa` | `npm config get prefix` 等命令执行 |
| `fs/promises` | `readFile`, `realpath` |
| `os.homedir`, `path` | 路径拼接与标准化 |
| 大量内部 utils | 配置、安装器、权限、沙箱等 |

## 风险、边界与改进建议

- **风险**：`npm config get prefix` 在 WSL 或某些自定义 npm 配置下可能返回意外路径，导致全局安装检测误判。
- **边界**：Windows 路径标准化通过字符串替换完成，对 UNC 路径或某些极端路径格式可能不够严谨。
- **边界**：managed-settings 的原始文件读取与解析错误被静默吞掉，若文件损坏，用户不会收到此模块的提示（但 settings loader 会单独报错）。
- **改进建议**：
  1. 将平台相关的检测逻辑（macOS/Windows/Linux）拆分为独立策略模块，降低 `doctorDiagnostic.ts` 的复杂度。
  2. 增加缓存机制：doctor 结果在单次会话中通常不会变化，避免重复执行大量子进程命令。
  3. 对 `detectMultipleInstallations` 中的 orphaned package 检测增加版本比对，帮助用户判断哪个安装是最新的。
