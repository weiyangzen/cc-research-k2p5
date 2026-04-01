# Doctor Command 深度研究文档

## 1. 场景与职责

### 1.1 功能定位

`doctor` 命令是 Claude Code CLI 的诊断与验证工具，用于帮助用户诊断和验证 Claude Code 的安装状态、配置正确性以及系统环境健康状况。它是用户排查安装问题、配置冲突和环境异常的主要入口。

### 1.2 使用场景

- **安装后验证**: 用户首次安装或更新 Claude Code 后，验证安装是否成功
- **故障排查**: 当用户遇到功能异常时，检查系统状态和配置问题
- **配置审核**: 检查设置文件、权限规则、MCP 配置等是否存在问题
- **环境健康检查**: 检测 ripgrep、沙盒、自动更新等子系统的状态
- **多安装实例检测**: 发现并警告用户系统中存在的多个 Claude Code 安装

### 1.3 命令启用控制

```typescript
// src/commands/doctor/index.ts
const doctor: Command = {
  name: 'doctor',
  description: 'Diagnose and verify your Claude Code installation and settings',
  isEnabled: () => !isEnvTruthy(process.env.DISABLE_DOCTOR_COMMAND),
  type: 'local-jsx',
  load: () => import('./doctor.js'),
}
```

命令可通过环境变量 `DISABLE_DOCTOR_COMMAND` 禁用。

---

## 2. 功能点目的

### 2.1 核心诊断功能

| 功能模块 | 目的 | 关键检查项 |
|---------|------|-----------|
| **安装类型诊断** | 识别当前运行实例的安装来源 | npm-global, npm-local, native, package-manager, development |
| **版本信息** | 显示当前版本和可用更新 | 当前版本、最新版本、稳定版本 |
| **多安装检测** | 发现系统中其他 Claude Code 安装 | npm-local, npm-global, native 安装路径 |
| **配置一致性** | 检查配置与安装类型是否匹配 | installMethod 配置值验证 |
| **ripgrep 状态** | 验证搜索功能可用性 | embedded/builtin/system 模式检测 |
| **自动更新状态** | 检查更新机制和权限 | 更新通道、权限状态、禁用原因 |

### 2.2 配置验证功能

| 功能模块 | 目的 | 验证内容 |
|---------|------|---------|
| **设置错误检测** | 发现 settings.json 配置错误 | Zod schema 验证、MCP 配置错误 |
| **环境变量验证** | 检查关键环境变量设置 | BASH_MAX_OUTPUT_LENGTH, TASK_MAX_OUTPUT_LENGTH, CLAUDE_CODE_MAX_OUTPUT_TOKENS |
| **密钥绑定警告** | 检查 keybindings.json 配置问题 | 保留快捷键冲突、无效绑定 |
| **MCP 配置诊断** | 检查 MCP 服务器配置 | 解析错误、警告信息 |

### 2.3 上下文警告功能

| 功能模块 | 目的 | 阈值/条件 |
|---------|------|----------|
| **CLAUDE.md 文件警告** | 提醒大文件可能影响性能 | > 40,000 字符 |
| **Agent 描述警告** | 检测 agent 描述占用过多 token | > 15,000 tokens |
| **MCP 工具警告** | 检测 MCP 工具占用过多 token | > 25,000 tokens |
| **不可达权限规则** | 检测被 shadow 的权限规则 | 特定 allow 规则被 tool-wide ask 规则覆盖 |

### 2.4 沙盒诊断功能

| 功能模块 | 目的 | 检查内容 |
|---------|------|---------|
| **沙盒状态** | 检查沙盒功能可用性 | 平台支持、依赖项 (bubblewrap, socat) |
| **Linux Glob 模式警告** | 提醒 Linux 下 glob 模式限制 | sandbox 权限规则中的 glob 模式 |

### 2.5 版本锁定功能

| 功能模块 | 目的 | 机制 |
|---------|------|------|
| **PID 版本锁定** | 防止并发更新冲突 | 基于进程 PID 的锁文件机制 |
| **陈旧锁清理** | 自动清理过期锁 | 检测进程是否存活，清理僵尸锁 |

---

## 3. 具体技术实现

### 3.1 架构概览

```
┌─────────────────────────────────────────────────────────────────┐
│                        Doctor Command                            │
├─────────────────────────────────────────────────────────────────┤
│  Entry Point                                                     │
│  ├── src/commands/doctor/index.ts       # 命令定义与加载         │
│  ├── src/commands/doctor/doctor.tsx     # JSX 命令入口           │
│  └── src/screens/Doctor.tsx             # 主 UI 组件             │
├─────────────────────────────────────────────────────────────────┤
│  Core Diagnostic Logic                                           │
│  ├── src/utils/doctorDiagnostic.ts      # 核心诊断逻辑           │
│  └── src/utils/doctorContextWarnings.ts # 上下文警告检查         │
├─────────────────────────────────────────────────────────────────┤
│  Sub-system Components                                           │
│  ├── src/components/sandbox/SandboxDoctorSection.tsx  # 沙盒诊断 │
│  ├── src/components/KeybindingWarnings.tsx            # 密钥绑定 │
│  ├── src/components/mcp/McpParsingWarnings.tsx        # MCP 诊断 │
│  └── src/components/ValidationErrorsList.tsx          # 错误列表 │
├─────────────────────────────────────────────────────────────────┤
│  Supporting Utilities                                            │
│  ├── src/utils/nativeInstaller/pidLock.ts    # PID 锁机制        │
│  ├── src/utils/ripgrep.ts                    # ripgrep 状态      │
│  ├── src/utils/autoUpdater.ts                # 自动更新状态      │
│  └── src/utils/envValidation.ts              # 环境变量验证      │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 关键数据类型

#### 3.2.1 诊断信息类型 (DiagnosticInfo)

```typescript
// src/utils/doctorDiagnostic.ts
export type DiagnosticInfo = {
  installationType: InstallationType  // 'npm-global' | 'npm-local' | 'native' | 'package-manager' | 'development' | 'unknown'
  version: string
  installationPath: string
  invokedBinary: string
  configInstallMethod: InstallMethod | 'not set'
  autoUpdates: string
  hasUpdatePermissions: boolean | null
  multipleInstallations: Array<{ type: string; path: string }>
  warnings: Array<{ issue: string; fix: string }>
  recommendation?: string
  packageManager?: string
  ripgrepStatus: {
    working: boolean
    mode: 'system' | 'builtin' | 'embedded'
    systemPath: string | null
  }
}
```

#### 3.2.2 上下文警告类型

```typescript
// src/utils/doctorContextWarnings.ts
export type ContextWarning = {
  type: 'claudemd_files' | 'agent_descriptions' | 'mcp_tools' | 'unreachable_rules'
  severity: 'warning' | 'error'
  message: string
  details: string[]
  currentValue: number
  threshold: number
}

export type ContextWarnings = {
  claudeMdWarning: ContextWarning | null
  agentWarning: ContextWarning | null
  mcpWarning: ContextWarning | null
  unreachableRulesWarning: ContextWarning | null
}
```

#### 3.2.3 版本锁定信息类型

```typescript
// src/utils/nativeInstaller/pidLock.ts
export type LockInfo = {
  version: string
  pid: number
  isProcessRunning: boolean
  execPath: string
  acquiredAt: Date
  lockFilePath: string
}

export type VersionLockContent = {
  pid: number
  version: string
  execPath: string
  acquiredAt: number
}
```

### 3.3 关键流程

#### 3.3.1 安装类型检测流程

```typescript
// src/utils/doctorDiagnostic.ts
export async function getCurrentInstallationType(): Promise<InstallationType> {
  // 1. 开发模式检查
  if (process.env.NODE_ENV === 'development') return 'development'

  // 2. 获取标准化路径
  const [invokedPath] = getNormalizedPaths()

  // 3. 检查 bundled 模式 (native 安装)
  if (isInBundledMode()) {
    // 检查是否通过包管理器安装
    if (detectHomebrew() || detectWinget() || detectMise() || detectAsdf() || 
        await detectPacman() || await detectDeb() || await detectRpm() || await detectApk()) {
      return 'package-manager'
    }
    return 'native'
  }

  // 4. 检查本地 npm 安装
  if (isRunningFromLocalInstallation()) return 'npm-local'

  // 5. 检查全局 npm 路径
  const npmGlobalPaths = [
    '/usr/local/lib/node_modules',
    '/usr/lib/node_modules',
    '/opt/homebrew/lib/node_modules',
    '/opt/homebrew/bin',
    '/usr/local/bin',
    '/.nvm/versions/node/',
  ]
  if (npmGlobalPaths.some(path => invokedPath.includes(path))) return 'npm-global'

  // 6. 检查 npm prefix
  const npmConfigResult = await execa('npm config get prefix', { shell: true, reject: false })
  const globalPrefix = npmConfigResult.exitCode === 0 ? npmConfigResult.stdout.trim() : null
  if (globalPrefix && invokedPath.startsWith(globalPrefix)) return 'npm-global'

  return 'unknown'
}
```

#### 3.3.2 多安装实例检测流程

```typescript
// src/utils/doctorDiagnostic.ts
async function detectMultipleInstallations(): Promise<Array<{ type: string; path: string }>> {
  const installations = []

  // 1. 检查本地安装
  const localPath = join(homedir(), '.claude', 'local')
  if (await localInstallationExists()) {
    installations.push({ type: 'npm-local', path: localPath })
  }

  // 2. 检查全局 npm 安装
  const npmResult = await execFileNoThrow('npm', ['-g', 'config', 'get', 'prefix'])
  if (npmResult.code === 0 && npmResult.stdout) {
    const npmPrefix = npmResult.stdout.trim()
    const globalBinPath = isWindows 
      ? join(npmPrefix, 'claude') 
      : join(npmPrefix, 'bin', 'claude')
    
    // 检查是否为 Homebrew cask 安装（避免误判）
    let isCurrentHomebrewInstallation = false
    try {
      const realPath = await realpath(globalBinPath)
      if (realPath.includes('/Caskroom/')) {
        isCurrentHomebrewInstallation = detectHomebrew()
      }
    } catch {}

    if (!isCurrentHomebrewInstallation && globalBinExists) {
      installations.push({ type: 'npm-global', path: globalBinPath })
    }
  }

  // 3. 检查 native 安装
  const nativeBinPath = join(homedir(), '.local', 'bin', 'claude')
  try {
    await fs.stat(nativeBinPath)
    installations.push({ type: 'native', path: nativeBinPath })
  } catch {}

  return installations
}
```

#### 3.3.3 配置问题检测流程

```typescript
// src/utils/doctorDiagnostic.ts
async function detectConfigurationIssues(type: InstallationType): Promise<Array<{ issue: string; fix: string }>> {
  const warnings = []

  // 1. 检查 managed-settings 前向兼容性
  try {
    const raw = await readFile(join(getManagedFilePath(), 'managed-settings.json'), 'utf-8')
    const parsed = jsonParse(raw)
    const field = parsed?.strictPluginOnlyCustomization
    if (field !== undefined && typeof field !== 'boolean') {
      if (!Array.isArray(field)) {
        warnings.push({
          issue: `managed-settings.json: strictPluginOnlyCustomization has invalid value`,
          fix: `Set to true or an array of: ${CUSTOMIZATION_SURFACES.join(', ')}`,
        })
      } else {
        const unknown = field.filter(x => !CUSTOMIZATION_SURFACES.includes(x))
        if (unknown.length > 0) {
          warnings.push({
            issue: `managed-settings.json: ${unknown.length} unrecognized value(s)`,
            fix: `Known surfaces: ${CUSTOMIZATION_SURFACES.join(', ')}`,
          })
        }
      }
    }
  } catch {}

  // 2. 检查 PATH 配置（native 安装）
  if (type === 'native') {
    const path = process.env.PATH || ''
    const pathDirectories = path.split(delimiter)
    const localBinPath = join(homedir(), '.local', 'bin')
    
    const localBinInPath = pathDirectories.some(dir => {
      // 处理 Windows 路径、尾部斜杠、~ 展开等
      const normalizedDir = normalizePath(dir)
      return normalizedDir === normalizedLocalBinPath ||
             trimmedRawDir === '~/.local/bin' ||
             trimmedRawDir === '$HOME/.local/bin'
    })

    if (!localBinInPath) {
      warnings.push({
        issue: 'Native installation exists but ~/.local/bin is not in your PATH',
        fix: `Run: echo 'export PATH="$HOME/.local/bin:$PATH"' >> ${displayPath}`,
      })
    }
  }

  // 3. 检查安装类型与配置的一致性
  if (!isEnvTruthy(process.env.DISABLE_INSTALLATION_CHECKS)) {
    if (type === 'npm-local' && config.installMethod !== 'local') {
      warnings.push({
        issue: `Running from local installation but config install method is '${config.installMethod}'`,
        fix: 'Consider using native installation: claude install',
      })
    }
    if (type === 'native' && config.installMethod !== 'native') {
      warnings.push({
        issue: `Running native installation but config install method is '${config.installMethod}'`,
        fix: 'Run claude install to update configuration',
      })
    }
  }

  return warnings
}
```

#### 3.3.4 上下文警告检查流程

```typescript
// src/utils/doctorContextWarnings.ts
export async function checkContextWarnings(
  tools: Tool[],
  agentInfo: AgentDefinitionsResult | null,
  getToolPermissionContext: () => Promise<ToolPermissionContext>,
): Promise<ContextWarnings> {
  const [claudeMdWarning, agentWarning, mcpWarning, unreachableRulesWarning] =
    await Promise.all([
      checkClaudeMdFiles(),           // 检查 CLAUDE.md 大文件
      checkAgentDescriptions(agentInfo),  // 检查 agent 描述 token 数
      checkMcpTools(tools, getToolPermissionContext, agentInfo),  // 检查 MCP 工具
      checkUnreachableRules(getToolPermissionContext),  // 检查不可达权限规则
    ])

  return { claudeMdWarning, agentWarning, mcpWarning, unreachableRulesWarning }
}
```

#### 3.3.5 PID 版本锁定机制

```typescript
// src/utils/nativeInstaller/pidLock.ts

// 检查 PID 锁定是否启用
export function isPidBasedLockingEnabled(): boolean {
  const envVar = process.env.ENABLE_PID_BASED_VERSION_LOCKING
  if (isEnvTruthy(envVar)) return true
  if (isEnvDefinedFalsy(envVar)) return false
  // GrowthBook 控制渐进式推出
  return getFeatureValue_CACHED_MAY_BE_STALE('tengu_pid_based_version_locking', false)
}

// 检查进程是否运行
export function isProcessRunning(pid: number): boolean {
  if (pid <= 1) return false  // PID 0/1 特殊处理
  try {
    process.kill(pid, 0)  // 信号 0 不发送信号，仅检查进程是否存在
    return true
  } catch {
    return false
  }
}

// 验证锁是否有效
export function isLockActive(lockFilePath: string): boolean {
  const content = readLockContent(lockFilePath)
  if (!content) return false

  const { pid, execPath } = content

  // 主要检查：进程是否运行
  if (!isProcessRunning(pid)) return false

  // 次要验证：是否确实是 Claude 进程（防止 PID 重用）
  if (!isClaudeProcess(pid, execPath)) {
    logForDebugging(`Lock PID ${pid} is running but does not appear to be Claude`)
    return false
  }

  // 回退检查：锁文件是否过于陈旧（>2小时）
  const stats = fs.statSync(lockFilePath)
  const age = Date.now() - stats.mtimeMs
  if (age > FALLBACK_STALE_MS) {
    if (!isProcessRunning(pid)) return false
  }

  return true
}

// 清理陈旧锁
export function cleanupStaleLocks(locksDir: string): number {
  let cleanedCount = 0
  const lockEntries = fs.readdirStringSync(locksDir).filter(f => f.endsWith('.lock'))

  for (const lockEntry of lockEntries) {
    const lockFilePath = join(locksDir, lockEntry)
    const stats = fs.lstatSync(lockFilePath)

    if (stats.isDirectory()) {
      // 遗留的 proper-lockfile 目录锁
      fs.rmSync(lockFilePath, { recursive: true, force: true })
      cleanedCount++
    } else if (!isLockActive(lockFilePath)) {
      // PID 文件锁，进程已不存在
      fs.unlinkSync(lockFilePath)
      cleanedCount++
    }
  }

  return cleanedCount
}
```

### 3.4 关键子组件

#### 3.4.1 沙盒诊断组件

```typescript
// src/components/sandbox/SandboxDoctorSection.tsx
export function SandboxDoctorSection() {
  // 1. 检查平台支持
  if (!SandboxManager.isSupportedPlatform()) return null

  // 2. 检查沙盒是否启用
  if (!SandboxManager.isSandboxEnabledInSettings()) return null

  // 3. 检查依赖
  const depCheck = SandboxManager.checkDependencies()
  const hasErrors = depCheck.errors.length > 0
  const hasWarnings = depCheck.warnings.length > 0

  if (!hasErrors && !hasWarnings) return null

  return (
    <Box flexDirection="column">
      <Text bold>Sandbox</Text>
      <Text>└ Status: <Text color={statusColor}>{statusText}</Text></Text>
      {depCheck.errors.map(e => <Text color="error">└ {e}</Text>)}
      {depCheck.warnings.map(w => <Text color="warning">└ {w}</Text>)}
      {hasErrors && <Text dimColor>└ Run /sandbox for install instructions</Text>}
    </Box>
  )
}
```

#### 3.4.2 密钥绑定警告组件

```typescript
// src/components/KeybindingWarnings.tsx
export function KeybindingWarnings() {
  // 仅当密钥绑定自定义启用时显示
  if (!isKeybindingCustomizationEnabled()) return null

  const warnings = getCachedKeybindingWarnings()
  if (warnings.length === 0) return null

  const errors = warnings.filter(w => w.severity === 'error')
  const warns = warnings.filter(w => w.severity === 'warning')

  return (
    <Box flexDirection="column" marginTop={1} marginBottom={1}>
      <Text bold color={errors.length > 0 ? 'error' : 'warning'}>
        Keybinding Configuration Issues
      </Text>
      <Box>
        <Text dimColor>Location: </Text>
        <Text dimColor>{getKeybindingsPath()}</Text>
      </Box>
      {errors.map(error => <ErrorDisplay error={error} />)}
      {warns.map(warning => <WarningDisplay warning={warning} />)}
    </Box>
  )
}
```

#### 3.4.3 MCP 解析警告组件

```typescript
// src/components/mcp/McpParsingWarnings.tsx
export function McpParsingWarnings() {
  // 收集所有作用域的配置
  const scopes = [
    { scope: 'user', config: getMcpConfigsByScope('user') },
    { scope: 'project', config: getMcpConfigsByScope('project') },
    { scope: 'local', config: getMcpConfigsByScope('local') },
    { scope: 'enterprise', config: getMcpConfigsByScope('enterprise') },
  ]

  const hasParsingErrors = scopes.some(s => filterErrors(s.config.errors, 'fatal').length > 0)
  const hasWarnings = scopes.some(s => filterErrors(s.config.errors, 'warning').length > 0)

  if (!hasParsingErrors && !hasWarnings) return null

  return (
    <Box flexDirection="column" marginTop={1} marginBottom={1}>
      <Text bold>MCP Config Diagnostics</Text>
      {scopes.map(({ scope, config }) => (
        <McpConfigErrorSection
          key={scope}
          scope={scope}
          parsingErrors={filterErrors(config.errors, 'fatal')}
          warnings={filterErrors(config.errors, 'warning')}
        />
      ))}
    </Box>
  )
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 命令入口路径

```
CLI 命令注册
└── src/main.tsx:4346
    └── program.command('doctor')
        └── import('./cli/handlers/util.js')
            └── doctorHandler()
                └── import('../../screens/Doctor.js')
                    └── <Doctor onDone={...} />

交互式 /doctor 命令
└── src/utils/handlePromptSubmit.ts:227
    └── 处理 local-jsx 命令
        └── src/commands/doctor/index.ts
            └── load: () => import('./doctor.js')
                └── src/commands/doctor/doctor.tsx
                    └── <Doctor onDone={onDone} />
```

### 4.2 核心诊断逻辑路径

```
Doctor 屏幕组件
└── src/screens/Doctor.tsx
    ├── useEffect() 初始化诊断
    │   ├── getDoctorDiagnostic()           # 获取核心诊断信息
    │   ├── 收集 agent 信息
    │   └── checkContextWarnings()          # 检查上下文警告
    │
    ├── 渲染诊断信息
    │   ├── 安装类型、版本、路径
    │   ├── 自动更新状态
    │   ├── ripgrep 状态
    │   └── 多安装实例警告
    │
    ├── 渲染子组件
    │   ├── <SandboxDoctorSection />        # 沙盒诊断
    │   ├── <McpParsingWarnings />          # MCP 配置诊断
    │   ├── <KeybindingWarnings />          # 密钥绑定警告
    │   └── 环境变量验证错误
    │
    └── 渲染版本锁定信息
        └── versionLockInfo (PID 锁状态)
```

### 4.3 核心诊断函数路径

```
getDoctorDiagnostic()
└── src/utils/doctorDiagnostic.ts:514
    ├── getCurrentInstallationType()        # 检测安装类型
    ├── getInstallationPath()               # 获取安装路径
    ├── getInvokedBinary()                  # 获取调用二进制路径
    ├── detectMultipleInstallations()       # 检测多安装实例
    ├── detectConfigurationIssues()         # 检测配置问题
    │   ├── managed-settings 前向兼容性检查
    │   ├── PATH 配置检查
    │   └── 安装类型与配置一致性检查
    ├── detectLinuxGlobPatternWarnings()    # Linux glob 模式警告
    ├── checkGlobalInstallPermissions()     # 全局安装权限检查
    └── getRipgrepStatus()                  # ripgrep 状态
```

### 4.4 上下文警告路径

```
checkContextWarnings()
└── src/utils/doctorContextWarnings.ts:246
    ├── checkClaudeMdFiles()                # 检查 CLAUDE.md 大文件
    │   └── getLargeMemoryFiles()           # 获取超过 40k 字符的文件
    ├── checkAgentDescriptions()            # 检查 agent 描述
    │   └── getAgentDescriptionsTotalTokens()  # 计算 token 数
    ├── checkMcpTools()                     # 检查 MCP 工具
    │   └── countMcpToolTokens()            # 计算 MCP 工具 token
    └── checkUnreachableRules()             # 检查不可达权限规则
        └── detectUnreachableRules()        # 检测被 shadow 的规则
```

### 4.5 PID 版本锁定路径

```
Doctor.tsx 中的版本锁定显示
└── src/screens/Doctor.tsx:191-208
    └── if (isPidBasedLockingEnabled())
        ├── cleanupStaleLocks(locksDir)     # 清理陈旧锁
        ├── getAllLockInfo(locksDir)        # 获取所有锁信息
        └── setVersionLockInfo({...})       # 设置状态用于渲染

PID 锁核心实现
└── src/utils/nativeInstaller/pidLock.ts
    ├── isPidBasedLockingEnabled()          # 检查功能是否启用
    ├── isProcessRunning(pid)               # 检查进程是否存活
    ├── isClaudeProcess(pid, execPath)      # 验证是否为 Claude 进程
    ├── isLockActive(lockFilePath)          # 检查锁是否有效
    ├── cleanupStaleLocks(locksDir)         # 清理陈旧锁
    └── getAllLockInfo(locksDir)            # 获取锁信息列表
```

### 4.6 关键文件清单

| 文件路径 | 职责 | 关键导出 |
|---------|------|---------|
| `src/commands/doctor/index.ts` | 命令定义 | `doctor` 命令配置 |
| `src/commands/doctor/doctor.tsx` | JSX 命令入口 | `call` 函数 |
| `src/screens/Doctor.tsx` | 主 UI 组件 | `Doctor` 组件 |
| `src/utils/doctorDiagnostic.ts` | 核心诊断逻辑 | `getDoctorDiagnostic()`, `DiagnosticInfo` |
| `src/utils/doctorContextWarnings.ts` | 上下文警告 | `checkContextWarnings()`, `ContextWarnings` |
| `src/utils/nativeInstaller/pidLock.ts` | PID 版本锁定 | `isPidBasedLockingEnabled()`, `cleanupStaleLocks()`, `LockInfo` |
| `src/utils/ripgrep.ts` | ripgrep 状态 | `getRipgrepStatus()`, `ripgrepCommand()` |
| `src/utils/autoUpdater.ts` | 自动更新状态 | `getNpmDistTags()`, `getGcsDistTags()` |
| `src/utils/envValidation.ts` | 环境变量验证 | `validateBoundedIntEnvVar()` |
| `src/components/sandbox/SandboxDoctorSection.tsx` | 沙盒诊断 UI | `SandboxDoctorSection` |
| `src/components/KeybindingWarnings.tsx` | 密钥绑定警告 UI | `KeybindingWarnings` |
| `src/components/mcp/McpParsingWarnings.tsx` | MCP 诊断 UI | `McpParsingWarnings` |
| `src/utils/nativeInstaller/packageManagers.ts` | 包管理器检测 | `detectHomebrew()`, `detectWinget()`, `getPackageManager()` |
| `src/utils/localInstaller.ts` | 本地安装工具 | `localInstallationExists()`, `isRunningFromLocalInstallation()` |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

#### 5.1.1 核心工具依赖

| 依赖模块 | 用途 | 关键函数 |
|---------|------|---------|
| `src/utils/config.ts` | 全局配置读写 | `getGlobalConfig()`, `saveGlobalConfig()` |
| `src/utils/settings/settings.ts` | 设置管理 | `getInitialSettings()`, `getSettingsWithAllErrors()` |
| `src/utils/envUtils.ts` | 环境变量工具 | `isEnvTruthy()`, `getClaudeConfigHomeDir()` |
| `src/utils/platform.ts` | 平台检测 | `getPlatform()` |
| `src/utils/file.ts` | 文件操作 | `pathExists()` |
| `src/utils/execFileNoThrow.ts` | 安全执行命令 | `execFileNoThrow()` |

#### 5.1.2 状态管理依赖

| 依赖模块 | 用途 | 关键导出 |
|---------|------|---------|
| `src/state/AppState.ts` | 应用状态 | `useAppState()` |
| `src/context/notifications.ts` | 通知系统 | `useNotifications()` |

#### 5.1.3 组件依赖

| 依赖模块 | 用途 | 关键导出 |
|---------|------|---------|
| `src/ink.ts` | Ink UI 组件 | `Box`, `Text` |
| `src/components/design-system/Pane.ts` | 面板组件 | `Pane` |
| `src/components/PressEnterToContinue.ts` | 交互组件 | `PressEnterToContinue` |
| `src/components/ValidationErrorsList.ts` | 错误列表 | `ValidationErrorsList` |

### 5.2 外部依赖

#### 5.2.1 运行时依赖

| 依赖 | 用途 |
|------|------|
| `react` | UI 组件框架 |
| `figures` | 终端图标字符 |
| `execa` | 进程执行（安装类型检测） |

#### 5.2.2 系统交互

| 系统组件 | 交互方式 | 用途 |
|---------|---------|------|
| npm CLI | `execFileNoThrow('npm', ...)` | 检测全局安装、获取 prefix |
| 包管理器 | `execFileNoThrow('pacman'/'dpkg'/'rpm'/'apk', ...)` | 检测包管理器安装 |
| 文件系统 | `fs.stat()`, `fs.readFile()` | 检查安装路径、读取配置 |
| 进程系统 | `process.kill(pid, 0)` | 检查进程存活 |

### 5.3 配置与数据交互

#### 5.3.1 配置文件读取

```
读取的配置文件
├── ~/.claude/config.json                   # 全局配置
├── ~/.claude/settings.json                 # 用户设置
├── <project>/.claude/settings.json         # 项目设置
├── <project>/.claude/settings.local.json   # 本地设置
├── /etc/claude-code/managed-settings.json  # 托管设置（企业）
├── ~/.claude/keybindings.json              # 密钥绑定配置
└── ~/.claude/agents/                       # Agent 定义目录
```

#### 5.3.2 锁文件位置

```
PID 锁文件位置
└── $XDG_STATE_HOME/claude/locks/           # 默认: ~/.local/state/claude/locks/
    └── <version>.lock                      # 版本锁文件（JSON 格式）
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安装类型检测风险

| 风险 | 描述 | 缓解措施 |
|------|------|---------|
| 路径误判 | 基于路径字符串匹配可能误判 | 使用多层级检查（npm prefix + 路径模式） |
| Homebrew 混淆 | npm 通过 Homebrew 安装时路径重叠 | 解析 symlink 检查 Caskroom |
| 未知安装类型 | 无法识别的安装方式 | 返回 'unknown'，不阻止使用 |

#### 6.1.2 PID 锁定风险

| 风险 | 描述 | 缓解措施 |
|------|------|---------|
| PID 重用 | 进程退出后 PID 被其他程序重用 | 二次验证进程命令名包含 'claude' |
| 跨平台差异 | Windows 和 Unix 进程检测差异 | 平台特定实现 |
| 网络文件系统 | NFS 上 PID 检查可能失败 | 2 小时陈旧锁回退超时 |

#### 6.1.3 并发与竞态条件

| 风险 | 描述 | 缓解措施 |
|------|------|---------|
| 锁获取竞态 | 多进程同时尝试获取锁 | 原子写临时文件 + rename |
| 锁清理竞态 | 清理与获取锁的竞争 | 清理前重新验证锁的陈旧状态 |

### 6.2 边界条件

#### 6.2.1 功能启用边界

```typescript
// PID 锁定启用条件（优先级从高到低）
1. 环境变量 ENABLE_PID_BASED_VERSION_LOCKING=true  → 强制启用
2. 环境变量 ENABLE_PID_BASED_VERSION_LOCKING=false → 强制禁用
3. GrowthBook 功能开关 tengu_pid_based_version_locking → 控制推出
4. 默认 → 禁用（外部用户）
```

#### 6.2.2 警告阈值边界

| 警告类型 | 阈值 | 触发条件 |
|---------|------|---------|
| CLAUDE.md 大文件 | 40,000 字符 | 单个文件超过阈值 |
| Agent 描述 | 15,000 tokens | 所有 agent 描述总和 |
| MCP 工具 | 25,000 tokens | 所有 MCP 工具定义总和 |
| 不可达规则 | 0 | 存在任何被 shadow 的规则 |

#### 6.2.3 环境变量验证边界

| 环境变量 | 默认值 | 上限 | 验证规则 |
|---------|-------|------|---------|
| BASH_MAX_OUTPUT_LENGTH | 50,000 | 1,000,000 | 正整数，超限截断 |
| TASK_MAX_OUTPUT_LENGTH | 50,000 | 1,000,000 | 正整数，超限截断 |
| CLAUDE_CODE_MAX_OUTPUT_TOKENS | 模型相关 | 模型相关 | 正整数，超限截断 |

### 6.3 改进建议

#### 6.3.1 架构改进

1. **诊断结果缓存**
   - 当前：每次执行 /doctor 都重新计算所有诊断
   - 建议：对不频繁变化的项目（如安装类型、ripgrep 状态）添加短期缓存
   - 收益：减少重复计算，提升响应速度

2. **诊断插件化**
   - 当前：所有诊断逻辑集中在 doctorDiagnostic.ts
   - 建议：定义诊断插件接口，各子系统（MCP、沙盒、LSP）注册自己的诊断器
   - 收益：更好的模块化，降低核心文件复杂度

3. **异步诊断并行化**
   - 当前：部分诊断已并行（Promise.all），但仍有优化空间
   - 建议：将诊断分为"关键"和"非关键"两类，关键诊断优先显示，非关键诊断后台加载
   - 收益：更快呈现核心信息

#### 6.3.2 功能增强

1. **诊断报告导出**
   - 建议：添加 `--json` 或 `--output` 选项，支持导出结构化诊断报告
   - 用途：便于用户提交 issue 时提供环境信息

2. **自动修复建议**
   - 当前：仅显示修复建议文本
   - 建议：对简单问题（如 PATH 配置）提供一键修复选项
   - 实现：通过交互式 UI 让用户确认后自动执行修复命令

3. **诊断历史记录**
   - 建议：记录诊断结果历史，支持 `/doctor --history` 查看变化趋势
   - 用途：帮助用户追踪环境变化

#### 6.3.3 健壮性改进

1. **超时控制**
   - 当前：部分外部命令（如 npm config get prefix）无显式超时
   - 建议：为所有外部命令调用添加超时控制
   - 收益：防止诊断过程挂起

2. **错误隔离**
   - 当前：单个诊断失败可能影响其他诊断
   - 建议：为每个诊断步骤添加 try-catch 隔离，确保部分失败不影响整体
   - 收益：更稳定的诊断体验

3. **权限降级**
   - 当前：某些诊断可能需要特定权限
   - 建议：检测权限不足时优雅降级，跳过相关检查并提示
   - 收益：在非标准环境下仍能工作

#### 6.3.4 可观测性改进

1. **诊断遥测**
   - 建议：添加诊断执行时间和结果统计的遥测事件
   - 用途：识别常见问题和性能瓶颈

2. **详细模式**
   - 建议：添加 `--verbose` 标志，输出更详细的诊断过程信息
   - 用途：帮助高级用户和开发者调试

---

## 7. 附录

### 7.1 命令使用方式

```bash
# 交互式使用
claude doctor

# 在 Claude Code REPL 中使用
/doctor
```

### 7.2 环境变量参考

| 环境变量 | 作用 |
|---------|------|
| `DISABLE_DOCTOR_COMMAND` | 禁用 doctor 命令 |
| `DISABLE_INSTALLATION_CHECKS` | 跳过安装类型一致性检查 |
| `ENABLE_PID_BASED_VERSION_LOCKING` | 控制 PID 版本锁定功能 |
| `USE_BUILTIN_RIPGREP` | 强制使用内置 ripgrep |
| `CLAUDE_CODE_GLOB_TIMEOUT_SECONDS` | 设置 glob 搜索超时 |

### 7.3 相关命令

| 命令 | 关系 |
|------|------|
| `/status` | 复用 doctor 诊断的部分信息 |
| `/update` | 在更新失败时建议运行 doctor |
| `/sandbox` | 提供沙盒功能的详细配置 |
| `/config` | 设置管理，doctor 验证设置正确性 |
