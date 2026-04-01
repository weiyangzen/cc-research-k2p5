# update.ts 深度研究文档

## 1. 场景与职责

### 1.1 定位
`update.ts` 是 Claude Code CLI 的**自动更新核心模块**，负责检测、下载和安装新版本。它支持多种安装方式（npm 全局/本地、原生安装、包管理器），并提供智能的诊断和冲突解决机制。

### 1.2 核心职责
1. **版本检测**：从 npm registry 或 GCS 获取最新版本信息
2. **安装类型诊断**：自动检测当前安装方式（npm-global/npm-local/native/package-manager/development）
3. **更新执行**：根据安装类型执行相应的更新策略
4. **冲突处理**：检测并报告多安装实例、配置不匹配等问题
5. **权限检查**：验证更新操作所需的文件系统权限

### 1.3 使用场景
- **用户主动更新**：执行 `claude update` 命令
- **自动更新检查**：启动时的版本检测（通过 `assertMinVersion`）
- **安装方式迁移**：从 npm 安装迁移到原生安装
- **诊断修复**：`claude doctor` 命令的底层支持

---

## 2. 功能点目的

### 2.1 update() 主函数

```typescript
export async function update()
```

执行完整的更新流程：

| 阶段 | 功能 | 目的 |
|------|------|------|
| 诊断 | `getDoctorDiagnostic()` | 检测安装类型和潜在问题 |
| 警告 | 显示多安装/配置警告 | 防止用户在错误实例上更新 |
| 配置 | 自动设置 `installMethod` | 跟踪安装方式以便未来更新 |
| 更新 | 根据安装类型执行更新 | 支持多种安装路径 |
| 完成 | 刷新补全缓存 | 确保新版本命令可用 |

### 2.2 安装类型检测

```typescript
type InstallationType = 
  | 'npm-global'      // npm 全局安装
  | 'npm-local'       // npm 本地安装 (~/.claude/local)
  | 'native'          // 原生安装 (bundled binary)
  | 'package-manager' // Homebrew/winget/apk 等
  | 'development'     // 开发环境
  | 'unknown'         // 无法检测
```

检测逻辑：
1. 开发环境优先：`NODE_ENV === 'development'`
2. Bundle 模式检测：`isInBundledMode()`
3. 包管理器检测：Homebrew、winget、mise、asdf、pacman、deb、rpm、apk
4. 本地安装检测：`isRunningFromLocalInstallation()`
5. 全局安装检测：标准 npm 全局路径匹配

### 2.3 版本通道支持

```typescript
type ReleaseChannel = 'latest' | 'stable'
```

- **latest**：最新开发版本（默认）
- **stable**：稳定版本（通过 `autoUpdatesChannel` 设置）

---

## 3. 具体技术实现

### 3.1 主流程实现

```typescript
export async function update() {
  // 1. 记录分析事件
  logEvent('tengu_update_check', {})
  writeToStdout(`Current version: ${MACRO.VERSION}\n`)
  
  // 2. 获取更新通道
  const channel = getInitialSettings()?.autoUpdatesChannel ?? 'latest'
  writeToStdout(`Checking for updates to ${channel} version...\n`)
  
  // 3. 运行诊断
  const diagnostic = await getDoctorDiagnostic()
  
  // 4. 显示多安装警告
  if (diagnostic.multipleInstallations.length > 1) {
    writeToStdout(chalk.yellow('Warning: Multiple installations found') + '\n')
    // ... 列出所有安装
  }
  
  // 5. 显示配置警告
  if (diagnostic.warnings.length > 0) {
    for (const warning of diagnostic.warnings) {
      writeToStdout(chalk.yellow(`Warning: ${warning.issue}\n`))
      writeToStdout(chalk.bold(`Fix: ${warning.fix}\n`))
    }
  }
  
  // 6. 自动设置 installMethod（首次运行）
  if (!config.installMethod && diagnostic.installationType !== 'package-manager') {
    // 根据检测到的安装类型设置配置
    saveGlobalConfig(current => ({ ...current, installMethod: detectedMethod }))
  }
  
  // 7. 拒绝开发环境更新
  if (diagnostic.installationType === 'development') {
    writeToStdout(chalk.yellow('Warning: Cannot update development build') + '\n')
    await gracefulShutdown(1)
  }
  
  // 8. 包管理器安装：显示更新命令
  if (diagnostic.installationType === 'package-manager') {
    const packageManager = await getPackageManager()
    if (packageManager === 'homebrew') {
      writeToStdout('Claude is managed by Homebrew.\n')
      writeToStdout(chalk.bold('  brew upgrade claude-code') + '\n')
    }
    // ... winget, apk 等
    await gracefulShutdown(0)
  }
  
  // 9. 原生安装更新
  if (diagnostic.installationType === 'native') {
    const result = await installLatestNative(channel, true)
    // 处理锁竞争、版本检查、成功/失败
    await gracefulShutdown(result.success ? 0 : 1)
  }
  
  // 10. npm 安装更新（全局或本地）
  // ... 获取最新版本
  // ... 执行 npm install -g 或 npm update
  // ... 处理各种错误状态
}
```

### 3.2 版本比较逻辑

```typescript
// 使用 semver 比较
import { gte, lt } from 'src/utils/semver.js'

// 检查是否需要更新
if (latestVersion === MACRO.VERSION) {
  writeToStdout(chalk.green(`Claude Code is up to date (${MACRO.VERSION})`) + '\n')
  await gracefulShutdown(0)
}

// 版本降级保护（切换通道时）
export function shouldSkipVersion(targetVersion: string): boolean {
  const settings = getInitialSettings()
  const minimumVersion = settings?.minimumVersion
  if (!minimumVersion) return false
  return !gte(targetVersion, minimumVersion)
}
```

### 3.3 锁机制实现

```typescript
const LOCK_TIMEOUT_MS = 5 * 60 * 1000 // 5 分钟超时

async function acquireLock(): Promise<boolean> {
  const lockPath = getLockFilePath() // ~/.claude/.update.lock
  
  // 1. 检查现有锁
  try {
    const stats = await fs.stat(lockPath)
    const age = Date.now() - stats.mtimeMs
    if (age < LOCK_TIMEOUT_MS) {
      return false // 锁被占用
    }
    // 锁已过期，尝试删除（带 TOCTOU 保护）
    // ...
  } catch (err) {
    if (!isENOENT(err)) return false
  }
  
  // 2. 创建锁文件（O_EXCL 原子操作）
  try {
    await writeFile(lockPath, `${process.pid}`, { encoding: 'utf8', flag: 'wx' })
    return true
  } catch (err) {
    if (getErrnoCode(err) === 'EEXIST') return false
    // ... 处理 ENOENT（目录不存在）
  }
}
```

### 3.4 原生安装更新

```typescript
// src/utils/nativeInstaller/installer.ts
export async function installLatest(
  channel: ReleaseChannel,
  isUpdate: boolean,
): Promise<{
  success: boolean
  latestVersion?: string
  lockFailed?: boolean
  lockHolderPid?: number
}> {
  // 1. 获取架构和平台
  const arch = getArch()
  const platform = getPlatform()
  
  // 2. 获取最新版本
  const latestVersion = await getLatestVersionFromGcs(channel)
  
  // 3. 检查锁
  const lockResult = await acquireInstallLock()
  if (!lockResult.acquired) {
    return { success: false, lockFailed: true, lockHolderPid: lockResult.holderPid }
  }
  
  try {
    // 4. 下载并安装
    const downloadUrl = `${GCS_BUCKET_URL}/${platform}/${arch}/${latestVersion}/claude-code-${platform}-${arch}`
    // ... 下载、校验、安装
    
    // 5. 更新配置
    saveGlobalConfig(current => ({ ...current, installMethod: 'native' }))
    
    return { success: true, latestVersion }
  } finally {
    await releaseInstallLock()
  }
}
```

### 3.5 npm 全局安装权限检查

```typescript
export async function checkGlobalInstallPermissions(): Promise<{
  hasPermissions: boolean
  npmPrefix: string | null
}> {
  // 1. 获取 npm 前缀
  const prefix = await getInstallationPrefix()
  if (!prefix) return { hasPermissions: false, npmPrefix: null }
  
  // 2. 检查写权限
  try {
    await access(prefix, fsConstants.W_OK)
    return { hasPermissions: true, npmPrefix: prefix }
  } catch {
    return { hasPermissions: false, npmPrefix: prefix }
  }
}
```

### 3.6 本地安装更新

```typescript
// src/utils/localInstaller.ts
export async function installOrUpdateClaudePackage(
  channel: ReleaseChannel,
  specificVersion?: string | null,
): Promise<'in_progress' | 'success' | 'install_failed'> {
  // 1. 确保环境存在
  if (!(await ensureLocalPackageEnvironment())) {
    return 'install_failed'
  }
  
  // 2. 执行 npm install
  const versionSpec = specificVersion 
    ? specificVersion 
    : channel === 'stable' ? 'stable' : 'latest'
    
  const result = await execFileNoThrowWithCwd(
    'npm',
    ['install', `${MACRO.PACKAGE_URL}@${versionSpec}`],
    { cwd: getLocalInstallDir(), maxBuffer: 1000000 },
  )
  
  if (result.code !== 0) {
    return result.code === 190 ? 'in_progress' : 'install_failed'
  }
  
  // 3. 更新配置
  saveGlobalConfig(current => ({ ...current, installMethod: 'local' }))
  return 'success'
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 模块依赖图

```
update.ts
  ├── uses getDoctorDiagnostic (utils/doctorDiagnostic.ts)
  ├── uses getLatestVersion (utils/autoUpdater.ts)
  ├── uses installLatestNative (utils/nativeInstaller/installer.ts)
  ├── uses installOrUpdateClaudePackage (utils/localInstaller.ts)
  ├── uses installGlobalPackage (utils/autoUpdater.ts)
  ├── uses getGlobalConfig/saveGlobalConfig (utils/config.ts)
  ├── uses getInitialSettings (utils/settings/settings.ts)
  ├── uses regenerateCompletionCache (utils/completionCache.ts)
  └── uses gracefulShutdown (utils/gracefulShutdown.ts)
```

### 4.2 关键文件引用

| 文件路径 | 用途 |
|---------|------|
| `src/cli/update.ts` | 本文件，更新命令实现 |
| `src/utils/autoUpdater.ts` | 自动更新核心逻辑、锁机制、版本获取 |
| `src/utils/localInstaller.ts` | 本地 npm 安装管理 |
| `src/utils/nativeInstaller/installer.ts` | 原生安装管理 |
| `src/utils/nativeInstaller/packageManagers.ts` | 包管理器检测 |
| `src/utils/doctorDiagnostic.ts` | 安装诊断、多安装检测 |
| `src/utils/config.ts` | 全局配置读写 |
| `src/utils/settings/settings.ts` | 用户设置读取 |
| `src/utils/completionCache.ts` | 补全缓存刷新 |
| `src/utils/semver.ts` | 语义版本比较 |

### 4.3 调用方分析

```typescript
// commands/update.tsx - TUI 模式
export default async function updateCommand() {
  await update()
}

// main.tsx - 启动时版本检查
import { assertMinVersion } from './utils/autoUpdater.js'
await assertMinVersion() // 检查最低版本要求

// utils/backgroundHousekeeping.ts - 后台自动更新
import { checkForUpdatesInBackground } from './autoUpdater.js'
```

---

## 5. 依赖与外部交互

### 5.1 外部服务交互

```
┌─────────────────────────────────────────────────────────────────┐
│                      Update Flow                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────┐    npm view     ┌─────────────────────┐       │
│  │   update.ts │ ───────────────>│  npm registry       │       │
│  │             │                 │  (registry.npmjs.org)│       │
│  │             │<────────────────│                     │       │
│  └──────┬──────┘   version info  └─────────────────────┘       │
│         │                                                        │
│         │    GCS (fallback)                                      │
│         │    ┌─────────────────────────────────────┐            │
│         └───>│ storage.googleapis.com/...          │            │
│              │ (native installer versions)         │            │
│              └─────────────────────────────────────┘            │
│                                                                  │
│  ┌─────────────┐    download     ┌─────────────────────┐       │
│  │   update.ts │ ───────────────>│  GCS bucket         │       │
│  │             │                 │  (claude-code-dist) │       │
│  │             │<────────────────│                     │       │
│  └─────────────┘   binary file   └─────────────────────┘       │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 5.2 配置交互

```typescript
// 全局配置 (~/.claude/config.json)
interface GlobalConfig {
  installMethod?: 'local' | 'native' | 'global' | 'unknown'
  // ...
}

// 用户设置 (~/.claude/settings.json)
interface Settings {
  autoUpdatesChannel?: 'latest' | 'stable'
  minimumVersion?: string  // 版本降级保护
  // ...
}
```

### 5.3 文件系统交互

| 路径 | 用途 |
|------|------|
| `~/.claude/.update.lock` | 更新锁文件 |
| `~/.claude/local/` | 本地 npm 安装目录 |
| `~/.local/bin/claude` | 原生安装二进制文件 (Linux/macOS) |
| `~/.claude/config.json` | 全局配置 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 多安装实例冲突
```typescript
if (diagnostic.multipleInstallations.length > 1) {
  writeToStdout(chalk.yellow('Warning: Multiple installations found') + '\n')
  // 仅显示警告，不阻止更新
}
```

**风险**：用户可能在错误的实例上执行更新。

**建议**：添加交互式选择或 `--force` 标志。

#### 6.1.2 包管理器检测不完整
```typescript
// pacman, deb, rpm 没有特定命令提示
writeToStdout('Claude is managed by a package manager.\n')
writeToStdout('Please use your package manager to update.\n')
```

**风险**：用户不知道如何更新。

#### 6.1.3 npm 权限问题
```typescript
if (!hasPermissions) {
  return 'no_permissions'
}
// 后续仅显示帮助文本，无自动修复
```

**风险**：权限问题阻止更新，用户体验差。

### 6.2 边界情况

| 场景 | 处理 |
|------|------|
| 网络不可用 | 显示错误和排查建议 |
| npm registry 返回 404 | 检查内部/开发构建 |
| 锁文件过期 | TOCTOU 保护后删除 |
| 版本号相同（含 SHA） | 精确字符串比较 |
| 版本降级（切换通道） | `minimumVersion` 保护 |
| 并发更新 | 锁机制防止 |
| Windows WSL 混用 npm | 检测并拒绝 |

### 6.3 改进建议

#### 6.3.1 增强多安装管理
```typescript
// 建议：添加安装实例选择
if (diagnostic.multipleInstallations.length > 1) {
  const selected = await promptForInstallationSelection(diagnostic.multipleInstallations)
  // 或使用标志指定
  // claude update --installation=native
}
```

#### 6.3.2 自动权限修复
```typescript
// 建议：尝试自动修复权限
if (!hasPermissions && platform !== 'windows') {
  const canUseSudo = await checkSudoAccess()
  if (canUseSudo) {
    // 提示使用 sudo 或提供自动修复脚本
    writeToStdout('Attempting to fix permissions...\n')
    await fixNpmPermissions()
  }
}
```

#### 6.3.3 增量更新支持
```typescript
// 建议：支持增量更新（diff 更新）
export async function installDeltaUpdate(fromVersion: string, toVersion: string) {
  const deltaUrl = `${GCS_BUCKET_URL}/deltas/${fromVersion}-${toVersion}.patch`
  // 下载并应用增量补丁
}
```

#### 6.3.4 更新回滚
```typescript
// 建议：支持更新失败时回滚
export async function installWithRollback(channel: ReleaseChannel) {
  const backupPath = await backupCurrentInstallation()
  try {
    await installLatestNative(channel, true)
  } catch (error) {
    await restoreInstallation(backupPath)
    throw error
  }
}
```

#### 6.3.5 后台自动更新
```typescript
// 建议：支持静默后台更新
export async function checkAndInstallInBackground() {
  if (await hasUpdateAvailable()) {
    // 在后台进程执行更新
    spawn('claude', ['update', '--background'], { detached: true })
  }
}
```

### 6.4 测试建议

1. **单元测试**：
   - 安装类型检测逻辑
   - 版本比较边界情况
   - 锁机制竞态条件

2. **集成测试**：
   - 完整更新流程（mock registry）
   - 各种安装类型的更新路径
   - 错误恢复和回滚

3. **E2E 测试**：
   - 真实 npm registry 交互
   - 多平台安装测试
   - 权限场景测试

---

## 7. 配置和宏定义

### 7.1 编译时宏

```typescript
// 由构建系统注入
interface Macro {
  VERSION: string           // 当前版本
  PACKAGE_URL: string       // npm 包名 (@anthropic-ai/claude-code)
  NATIVE_PACKAGE_URL?: string // 原生包名（ant 内部使用）
}
```

### 7.2 环境变量

| 变量 | 用途 |
|------|------|
| `NODE_ENV` | 开发环境检测 |
| `USER_TYPE` | 用户类型（ant/external） |
| `DISABLE_INSTALLATION_CHECKS` | 禁用安装检查（HFI 使用） |

---

## 8. 版本演进

| 版本 | 主要变更 |
|------|---------|
| 初始 | 仅支持 npm 全局安装 |
| 本地安装 | 添加 `~/.claude/local` 安装方式 |
| 原生安装 | 添加 bundled binary 支持 |
| 包管理器 | 添加 Homebrew、winget 等检测 |
| 锁机制 | 添加文件锁防止并发更新 |
| 诊断 | 添加 `doctorDiagnostic` 综合检测 |
| 通道 | 添加 latest/stable 双通道支持 |
