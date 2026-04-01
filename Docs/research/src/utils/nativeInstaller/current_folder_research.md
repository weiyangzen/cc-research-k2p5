# 研究文档：src/utils/nativeInstaller

> 研究范围：代码、脚本、配置、测试及必要实现上下文  
> 执行器：kimi | 模型：k2p5  
> 生成时间：2026-04-01

---

## 1. 场景与职责

`src/utils/nativeInstaller` 是 Claude Code CLI 的**原生二进制安装器核心模块**，负责将用户从传统的 npm/Node.js 分发模式迁移到独立的原生二进制分发模式。其设计目标是在不依赖用户本地 Node.js 环境的前提下，完成以下生命周期管理：

- **下载**：从 Artifactory（内部 ant 用户）或 GCS（外部用户）获取对应平台的原生二进制。
- **安装**：将二进制原子性地部署到 `~/.local/share/claude/versions/<version>`，并在 `~/.local/bin/claude` 创建符号链接（Windows 为直接复制）。
- **更新**：支持自动/手动更新通道（`latest` / `stable` / 具体版本号），并处理服务器端版本上限（maxVersion）和本地最低版本（minimumVersion）约束。
- **并发安全**：通过版本级锁（PID-based 或 mtime-based）防止多进程同时写入同一版本文件。
- **清理**：保留最近 2 个版本，删除旧版本；清理 staging 目录、Windows 旧可执行文件、shell 别名及遗留的 npm 安装。
- **诊断**：检测安装完整性（PATH、symlink 有效性）、识别包管理器安装（Homebrew、winget、pacman 等）。

该模块是 `claude install`、`claude update`、`claude doctor` 以及后台自动更新（`NativeAutoUpdater`）的底层支撑。

---

## 2. 功能点目的

| 功能点 | 目的 | 对应文件/函数 |
|--------|------|---------------|
| **版本下载** | 按用户类型路由到 Artifactory NPM 包或 GCS 直链，校验完整性（integrity / SHA-256） | `download.ts` |
| **原子安装** | 避免半写二进制：先复制到临时文件再 `rename` 覆盖；Windows 用重命名旧文件策略处理文件锁定 | `installer.ts` |
| **Symlink 管理** | Unix 创建原子 symlink；Windows 直接复制 `.exe` 并处理运行中文件替换 | `installer.ts` |
| **进程级版本锁** | 防止当前运行版本被其他安装进程误删；支持 PID 锁（可立即识别崩溃进程）和 mtime 锁（30 天过期） | `pidLock.ts` + `installer.ts` |
| **版本清理** | 控制磁盘占用，保留 2 个非保护版本；保护当前运行版本、当前 symlink 指向版本及持有活跃锁的版本 | `installer.ts` |
| **npm 迁移清理** | 原生安装成功后卸载全局/本地 npm 包，移除 shell 别名，避免命令冲突 | `installer.ts` |
| **包管理器检测** | 识别 Homebrew、winget、pacman、deb、rpm、apk、mise、asdf，用于 `doctor` 和 `update` 提示 | `packageManagers.ts` |
| **安装诊断** | 检查 `~/.local/bin/claude` 是否存在、有效、是否在 PATH 中，输出可操作的修复消息 | `installer.ts` |

---

## 3. 具体技术实现

### 3.1 目录结构（XDG 规范）

由 `src/utils/xdg.ts` 定义，native installer 使用以下目录：

- **Data**: `~/.local/share/claude/versions` — 永久存储各版本二进制。
- **Cache**: `~/.cache/claude/staging` — 下载临时目录，可安全删除。
- **State**: `~/.local/state/claude/locks` — 版本锁文件存放地。
- **Bin**: `~/.local/bin/claude` — 用户可执行入口（symlink 或 Windows 下的复制文件）。

### 3.2 下载流程

入口：`downloadVersion(version, stagingPath)`（`download.ts:487`）

1. **测试版本短路**：`99.99.x` 版本在 `feature('ALLOW_TEST_VERSIONS')` 开启时路由到私有 sentinel bucket（`gcloud` 取 token）。该分支在发布构建中会被 DCE 消除。
2. **ant 用户**：调用 `downloadVersionFromArtifactory`：
   - 用 `npm view <pkg>@<version> dist.integrity` 获取平台子包（`@anthropic-ai/claude-cli-native-<platform>`）的 integrity。
   - 在 staging 目录构造最小 `package.json` + `package-lock.json`（含 integrity）。
   - 执行 `npm ci --prefer-online` 完成带校验的下载。
3. **外部用户**：调用 `downloadVersionFromBinaryRepo`：
   - 先拉取 `${baseUrl}/${version}/manifest.json` 获取平台 checksum。
   - 通过 `downloadAndVerifyBinary` 用 axios 下载二进制，带 **stall detection**（60 秒无数据则 AbortController 中断，仅对 stall 重试，最多 3 次）。
   - 下载后计算 SHA-256 与 manifest 比对，写入磁盘并 `chmod 0o755`。

### 3.3 安装与 Symlink 更新

入口：`performVersionUpdate`（`installer.ts:441`）

- **lockless 模式**：当 `ENABLE_LOCKLESS_UPDATES` 为真时，跳过文件锁，依赖原子 rename 和唯一 staging path（`${baseStagingPath}.${pid}.${timestamp}`）避免冲突。
- **锁定模式**：默认通过 `tryWithVersionLock` 获取版本文件锁，最多重试 3 次，带指数退避。
- **原子移动**：`atomicMoveToInstallPath` 先 `copyFile` 到同设备临时文件，再 `rename` 到目标路径，解决 staging 与 versions 可能跨文件系统（`EXDEV`）的问题。
- **Symlink 更新**（`updateSymlink`，`installer.ts:639`）：
  - **Windows**：不创建 symlink，而是直接复制 `.exe`。若文件正在运行，先将旧文件重命名为 `claude.exe.old.<timestamp>`，再复制新文件；失败时回滚重命名。
  - **Unix**：创建临时 symlink 后 `rename` 原子替换，避免并发下出现无效 symlink 窗口。

### 3.4 PID-Based 版本锁

`pidLock.ts` 实现了两套锁机制，由 GrowthBook feature gate `tengu_pid_based_version_locking` 控制（环境变量 `ENABLE_PID_BASED_VERSION_LOCKING` 可强制覆盖）。

#### 数据结构

```ts
// pidLock.ts:54
type VersionLockContent = {
  pid: number
  version: string
  execPath: string
  acquiredAt: number
}
```

锁文件路径：`~/.local/state/claude/locks/<version>.lock`

#### 锁获取流程（`tryAcquireLock`）

1. 检查现有锁是否 `isLockActive`：
   - `process.kill(pid, 0)` 判断进程是否存活。
   - 若存活，进一步通过 `getProcessCommand(pid)` 验证命令行是否包含 "claude" 或预期执行路径，缓解 PID 复用问题。
   - 若锁文件超过 2 小时且进程不可见，视为过期。
2. 写入临时文件后原子 `rename` 为锁文件。
3. 再次读取锁文件验证 PID 是否为自己，防止竞态失败。

#### 生命周期锁（`lockCurrentVersion`）

在 `src/setup.ts:303` 启动时异步调用：

- 仅当当前执行路径位于 `versions` 目录内时才加锁。
- PID 锁：注册 `exit` / `SIGINT` / `SIGTERM` 监听器自动释放。
- mtime 锁：通过 `registerCleanup` 在进程退出时显式释放（解决 `signal-exit` v3/v4 的不可靠清理问题）。

### 3.5 版本清理

`cleanupOldVersions`（`installer.ts:1184`）在以下时机触发：

- `installLatest` 成功安装后异步调用。
- `backgroundHousekeeping.ts` 启动后 10 分钟及每 24 小时调用（throttled）。
- `cleanup.ts` 的 `cleanupOldVersionsThrottled` 每日清理路径。

清理规则：

1. **Windows 旧可执行文件**：删除匹配 `claude.exe.old.\d+` 的文件。
2. **Staging 目录**：删除 mtime 超过 1 小时的孤儿 staging 目录。
3. **Stale locks**：PID 锁模式下清理无活跃进程的锁文件；同时清理 legacy `proper-lockfile` 创建的目录锁。
4. **Temp install 文件**：删除 versions 目录中 `*.tmp.{pid}.{timestamp}` 且 mtime 超 1 小时的文件。
5. **版本保留**：
   - 保护当前运行版本（`process.execPath` 在 `versions` 内）。
   - 保护当前 symlink 指向版本。
   - 保护持有活跃锁的版本（其他进程正在运行）。
   - 其余版本按 mtime 降序排列，保留前 `VERSION_RETENTION_COUNT`（2）个，删除更旧的。
   - 删除前再次通过 `tryWithVersionLock` 获取该版本锁，避免与其他安装/删除进程冲突。

### 3.6 npm 迁移与 Shell 别名清理

- `cleanupNpmInstallations`：执行 `npm uninstall -g @anthropic-ai/claude-code`（及 `MACRO.PACKAGE_URL` 若不同）。若遇到 `ENOTEMPTY`，回退到手动删除 bin 脚本/symlink（保留 `node_modules` 安全）。同时删除 `~/.claude/local` 目录。
- `cleanupShellAliases`：遍历常见 shell 配置文件（bash/zsh/fish），用 `filterClaudeAliases` 移除 `claude` 别名。

### 3.7 包管理器检测

`packageManagers.ts` 提供同步/异步检测函数：

| 包管理器 | 检测方式 |
|----------|----------|
| homebrew | `execPath.includes('/Caskroom/')`（仅限 Caskroom，避免与 npm global 混淆） |
| winget | 路径匹配 `Microsoft\WinGet\Packages` 或 `Links` |
| mise | 路径匹配 `mise/installs` |
| asdf | 路径匹配 `asdf/installs` |
| pacman | 先检查 `/etc/os-release` 属于 arch 家族，再执行 `pacman -Qo <execPath>` |
| deb | 检查 debian 家族，执行 `dpkg -S <execPath>` |
| rpm | 检查 fedora/rhel/suse 家族，执行 `rpm -qf <execPath>` |
| apk | 检查 alpine 家族，执行 `apk info --who-owns <execPath>` |

所有 Linux 包管理器检测都先通过 `getOsRelease` 做发行版家族过滤，避免在 Ubuntu 上把 `/usr/games/pacman` 游戏误判为包管理器。

### 3.8 安装诊断（`checkInstall`）

返回 `SetupMessage[]`，检查项：

1. `DISABLE_INSTALLATION_CHECKS` 环境变量可完全跳过。
2. 仅对 `installationType === 'native'` 或 `config.installMethod === 'native'` 或 `force === true` 生效。
3. 检查 `~/.local/bin` 目录是否存在。
4. 检查 `claude` 可执行文件：
   - Windows：直接 `isPossibleClaudeBinary`（stat + `access(X_OK)`）。
   - Unix：优先 `readlink`；ENOENT 则报缺失；EINVAL 则当作普通文件再校验；symlink 目标无效也报错误。
5. 检查 `~/.local/bin` 是否在 `PATH` 中（Windows 大小写不敏感）。若不在，返回带具体 shell 配置命令的修复提示。

---

## 4. 关键代码路径与文件引用

### 4.1 本目录文件

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `index.ts` | 公共 API 聚合 | `installLatest`, `checkInstall`, `cleanupOldVersions`, `cleanupNpmInstallations`, `cleanupShellAliases`, `lockCurrentVersion`, `removeInstalledSymlink` |
| `installer.ts` | 安装、更新、清理、诊断核心 | `installLatest`, `checkInstall`, `cleanupOldVersions`, `lockCurrentVersion`, `cleanupNpmInstallations`, `cleanupShellAliases`, `removeInstalledSymlink` |
| `download.ts` | 版本解析与二进制下载 | `getLatestVersion`, `downloadVersion`, `downloadVersionFromArtifactory`, `downloadVersionFromBinaryRepo` |
| `pidLock.ts` | PID 锁实现与诊断 | `isPidBasedLockingEnabled`, `tryAcquireLock`, `acquireProcessLifetimeLock`, `withLock`, `isLockActive`, `cleanupStaleLocks`, `getAllLockInfo`, `readLockContent` |
| `packageManagers.ts` | 包管理器来源检测 | `getPackageManager`, `detectHomebrew`, `detectWinget`, `detectPacman`, `detectDeb`, `detectRpm`, `detectApk`, `detectMise`, `detectAsdf` |

### 4.2 核心调用链

#### 启动时锁定当前版本
```
src/setup.ts:303
  └── lockCurrentVersion() [installer.ts:1048]
        ├── isPidBasedLockingEnabled() [pidLock.ts:35]
        ├── acquireProcessLifetimeLock() [pidLock.ts:299]
        │     └── tryAcquireLock() [pidLock.ts:238]
        └── lockfile.lock() [src/utils/lockfile.ts] (fallback)
```

#### 用户执行 `claude install`
```
src/commands/install.tsx:111
  └── installLatest(channelOrVersion, force) [installer.ts:956]
        ├── in-flight singleflight guard（防止 remount 导致重复下载）
        ├── updateLatest() [installer.ts:495]
        │     ├── getLatestVersion() [download.ts:112]
        │     ├── performVersionUpdate() [installer.ts:441]
        │     │     ├── downloadVersion() [download.ts:487]
        │     │     ├── installVersion() [installer.ts:424]
        │     │     └── updateSymlink() [installer.ts:639]
        │     └── tryWithVersionLock() [installer.ts:181]
        ├── saveGlobalConfig({ installMethod: 'native', autoUpdates: false })
        └── cleanupOldVersions() [installer.ts:1184]
```

#### 后台自动更新（Native）
```
src/components/NativeAutoUpdater.tsx:96
  └── installLatest(channel)
        └── 同上
```

#### `claude update` CLI
```
src/cli/update.ts:219
  └── installLatestNative(channel, true)  // force reinstall
        └── 同上
```

#### `claude doctor` 诊断
```
src/screens/Doctor.tsx:191
  ├── getDoctorDiagnostic() [doctorDiagnostic.ts:514]
  │     └── getPackageManager() [packageManagers.ts:302]
  └── isPidBasedLockingEnabled() / cleanupStaleLocks() / getAllLockInfo() [pidLock.ts]
```

#### 启动消息通知
```
src/hooks/notifs/useInstallMessages.tsx:7
  └── checkInstall() [installer.ts:800]
```

#### 状态面板
```
src/utils/status.tsx:176
  └── buildInstallationDiagnostics()
        └── checkInstall()
```

---

## 5. 依赖与外部交互

### 5.1 外部命令

| 命令 | 用途 | 所在文件 |
|------|------|----------|
| `npm view ... version` / `dist.integrity` | 查询 Artifactory 最新版本及包完整性 | `download.ts` |
| `npm ci --prefer-online` | 在 staging 目录安装并校验平台子包 | `download.ts` |
| `npm uninstall -g ...` | 清理旧 npm 全局安装 | `installer.ts` |
| `npm config get prefix` | 获取 npm 全局前缀以手动删除残留 | `installer.ts` |
| `gcloud auth print-access-token` | 测试版本访问 sentinel bucket（DCE 消除） | `download.ts` |
| `pacman -Qo <path>` | Arch 包管理器检测 | `packageManagers.ts` |
| `dpkg -S <path>` | Debian 包管理器检测 | `packageManagers.ts` |
| `rpm -qf <path>` | RPM 包管理器检测 | `packageManagers.ts` |
| `apk info --who-owns <path>` | Alpine 包管理器检测 | `packageManagers.ts` |

### 5.2 外部网络端点

| 端点 | 用途 | 所在文件 |
|------|------|----------|
| `https://artifactory.infra.ant.dev/artifactory/api/npm/npm-all/` | ant 用户 NPM registry | `download.ts:28` |
| `https://storage.googleapis.com/claude-code-dist-.../claude-code-releases` | 外部用户 GCS 版本发布桶 | `download.ts:25` |
| `https://storage.googleapis.com/claude-code-ci-sentinel` | CI 测试版本 sentinel bucket | `download.ts:503` |

### 5.3 内部依赖模块

| 模块 | 用途 |
|------|------|
| `src/utils/xdg.ts` | XDG 目录解析（data/cache/state/bin） |
| `src/utils/lockfile.ts` | `proper-lockfile` 的懒加载封装（mtime-based 锁） |
| `src/utils/fsOperations.ts` | `getFsImplementation()` 提供可测试/可替换的 fs 抽象 |
| `src/utils/execFileNoThrow.ts` | 安全执行外部命令，返回 `{code, stdout, stderr}` |
| `src/utils/shellConfig.ts` | 读取/写入/过滤 shell 配置文件中的别名和 PATH |
| `src/utils/config.ts` | 全局配置读写（`installMethod`, `autoUpdates`） |
| `src/utils/autoUpdater.ts` | `getMaxVersion`, `shouldSkipVersion` 等版本策略 |
| `src/utils/semver.ts` | `gt`, `gte` 等语义化版本比较 |
| `src/services/analytics/index.ts` | 埋点事件（`logEvent`） |
| `src/services/analytics/growthbook.ts` | `getFeatureValue_CACHED_MAY_BE_STALE` 用于功能开关 |

### 5.4 编译期宏与特性开关

- `MACRO.NATIVE_PACKAGE_URL`：原生包在 Artifactory 上的名称（如 `@anthropic-ai/claude-cli`）。
- `MACRO.VERSION`：当前构建版本号。
- `MACRO.PACKAGE_URL`：JS 包名称（如 `@anthropic-ai/claude-code`）。
- `feature('ALLOW_TEST_VERSIONS')`：仅测试构建启用，允许安装 `99.99.x` 测试版本。
- `process.env.USER_TYPE === 'ant'`：决定使用 Artifactory 还是 GCS。
- `process.env.ENABLE_PID_BASED_VERSION_LOCKING`：PID 锁强制开关。
- `process.env.ENABLE_LOCKLESS_UPDATES`：无锁更新模式开关。
- `process.env.DISABLE_INSTALLATION_CHECKS`：跳过安装诊断。

---

## 6. 风险、边界与改进建议

### 6.1 并发与竞态风险

- **风险**：`cleanupOldVersions` 与 `installLatest` 并发时，若一个进程正在删除版本 A，另一个进程正在将 symlink 指向版本 A，可能出现短暂不可用窗口。
- **现状缓解**：删除前通过 `tryWithVersionLock` 获取版本锁；symlink 更新使用原子 rename。
- **建议**：考虑在 symlink 更新期间也持有全局或版本级锁，进一步缩小竞态窗口。

### 6.2 Windows 文件锁定

- **风险**：Windows 不允许删除正在运行的可执行文件。当前策略是重命名为 `.old.<timestamp>`，但旧文件可能长期残留（尤其是进程崩溃时）。
- **现状缓解**：启动时 `cleanupOldVersions` 会尝试删除 `.old.*` 文件。
- **建议**：增加定期后台任务（如每次启动后 30 秒）再次尝试清理 Windows 旧可执行文件，并记录失败原因。

### 6.3 PID 复用与网络文件系统

- **风险**：`isProcessRunning` 使用 `process.kill(pid, 0)`，在 PID 复用或网络文件系统（NFS）上可能误判。
- **现状缓解**：`isClaudeProcess` 通过命令行二次验证；`FALLBACK_STALE_MS`（2 小时）作为兜底过期时间。
- **建议**：在 `isClaudeProcess` 中增加对 `/proc/<pid>/exe` 符号链接的解析（Linux），提高验证精度。

### 6.4 npm ENOTEMPTY 回退

- **风险**：`npm uninstall -g` 因目录非空失败时，手动回退仅删除 bin 入口，保留 `node_modules`，可能留下孤儿包。
- **现状缓解**：向用户返回 warning，提示可手动删除 `node_modules` 路径。
- **建议**：在手动删除 bin 入口成功后，尝试安全删除空的 `node_modules/<pkg>` 目录，减少残留。

### 6.5 下载 stall 与重试

- **风险**：`downloadAndVerifyBinary` 仅对 stall timeout 重试，HTTP 5xx 或网络瞬断不会重试。
- **现状缓解**：5 分钟总超时 + 60 秒 stall 检测已覆盖大部分慢速网络场景。
- **建议**：对可重试的 HTTP 错误（如 502/503/504、ECONNRESET）增加有限重试，提升弱网环境下的成功率。

### 6.6 包管理器检测的误报

- **风险**：`detectHomebrew` 仅检查 `Caskroom`，若用户通过 Homebrew formula 安装（非 cask）会漏检；`detectWinget` 依赖路径匹配，若用户自定义安装路径会漏检。
- **现状缓解**：`getPackageManager` 按优先级返回第一个匹配，未知时回退到通用提示。
- **建议**：对 Homebrew 增加 `brew list --cask claude-code` 或 `brew info` 的二次确认；对 winget 增加 `winget list` 查询作为补充。

### 6.7 测试覆盖

- **现状**：本次研究未在仓库内找到针对 `nativeInstaller` 目录的单元测试文件（`*.test.ts` / `*.spec.ts`）。
- **建议**：为核心函数补充测试，尤其是：
  - `downloadAndVerifyBinary` 的 stall timeout 与 checksum mismatch 路径。
  - `tryAcquireLock` / `isLockActive` 的 PID 复用模拟。
  - `cleanupOldVersions` 的版本保留与保护逻辑（可通过 mock `fsOperations` 实现）。
  - `getPackageManager` 各检测分支的平台模拟。

### 6.8 配置漂移

- **风险**：用户可能通过多种方式（npm global、npm local、native、包管理器）安装 Claude，配置中的 `installMethod` 可能与实际运行来源不一致。
- **现状缓解**：`doctorDiagnostic.ts` 检测 `config/reality mismatch` 并自动修正配置；`AutoUpdater.tsx` 在更新前会移除 native symlink（若未迁移到 native）。
- **建议**：在 `setup.ts` 启动路径中增加一次轻量诊断，若检测到严重漂移（如 `installMethod='native'` 但二进制缺失），主动提示用户运行 `claude install` 修复。
