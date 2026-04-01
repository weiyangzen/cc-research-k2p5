# src/utils/shell 目录研究文档

## 1. 场景与职责

`src/utils/shell` 目录是 Claude Code CLI 的**Shell 执行抽象层**，负责统一管理和执行 Bash 与 PowerShell 命令。它是整个代码库中所有 Shell 相关操作的核心枢纽，为上层工具（BashTool、PowerShellTool）提供统一的命令构建、执行和环境管理能力。

### 1.1 核心职责

| 职责领域 | 说明 |
|---------|------|
| **Shell  Provider 抽象** | 定义统一的 `ShellProvider` 接口，屏蔽 Bash 和 PowerShell 的差异 |
| **命令构建与包装** | 构建安全的命令字符串，包括沙箱包装、快照加载、环境注入 |
| **进程生命周期管理** | 提供 spawn 参数生成、环境变量覆盖、工作目录跟踪 |
| **权限与安全支撑** | 提供只读命令白名单、UNC 路径检测、输出限制等安全基础设施 |
| **命令前缀提取** | 为权限系统提供命令前缀（command prefix）提取能力，支持自动权限规则生成 |

### 1.2 在架构中的位置

```
┌─────────────────────────────────────────────────────────────┐
│                    上层工具层                                │
│  ┌─────────────┐  ┌─────────────────┐  ┌─────────────────┐  │
│  │  BashTool   │  │ PowerShellTool  │  │   hooks.ts      │  │
│  └──────┬──────┘  └────────┬────────┘  └────────┬────────┘  │
└─────────┼──────────────────┼───────────────────┼───────────┘
          │                  │                   │
          └──────────────────┼───────────────────┘
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                 src/utils/Shell.ts                           │
│              (Shell 执行主入口)                              │
└─────────────────────────────────────────────────────────────┘
                             │
          ┌──────────────────┼───────────────────┐
          ▼                  ▼                   ▼
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│  bashProvider   │  │powershellProvider│  │  shellProvider  │
│   .ts           │  │    .ts          │  │    .ts          │
│ (Bash 具体实现)  │  │(PowerShell 实现) │  │  (接口定义)      │
└─────────────────┘  └─────────────────┘  └─────────────────┘
          │                  │
          ▼                  ▼
┌─────────────────┐  ┌─────────────────┐
│powershellDetection│  │resolveDefaultShell│
│    .ts          │  │    .ts          │
└─────────────────┘  └─────────────────┘
```

## 2. 功能点目的

### 2.1 ShellProvider 接口 (`shellProvider.ts`)

**目的**：定义所有 Shell 类型必须实现的契约，实现跨平台、跨 Shell 类型的统一调用。

**核心设计**：
```typescript
type ShellProvider = {
  type: ShellType                    // 'bash' | 'powershell'
  shellPath: string                  // 可执行文件路径
  detached: boolean                  // 是否分离进程
  
  // 构建完整命令字符串（包括快照加载、环境设置等）
  buildExecCommand(command, opts): Promise<{commandString, cwdFilePath}>
  
  // 生成 spawn 参数
  getSpawnArgs(commandString): string[]
  
  // 获取环境变量覆盖
  getEnvironmentOverrides(command): Promise<Record<string, string>>
}
```

### 2.2 Bash Provider (`bashProvider.ts`)

**目的**：为 Bash 提供完整的命令构建和执行支持，包括：
- Shell 快照加载（恢复用户环境）
- 会话环境变量注入
- extglob 安全禁用（防止恶意文件名扩展）
- 管道命令特殊处理（stdin 重定向位置修正）
- tmux socket 隔离（Ant 内部用户）
- 沙箱 TMPDIR 设置

### 2.3 PowerShell Provider (`powershellProvider.ts`)

**目的**：为 PowerShell 提供适配支持，解决以下问题：
- Windows 平台原生支持
- Base64 编码命令（绕过 shellquote 转义问题）
- 退出码捕获（`$LASTEXITCODE` vs `$?` 的复杂性）
- 沙箱模式下的特殊包装

### 2.4 PowerShell 检测 (`powershellDetection.ts`)

**目的**：可靠地检测系统中 PowerShell 的安装位置和版本：
- 优先 `pwsh` (PowerShell Core 7+)，回退 `powershell` (5.1)
- Linux snap 启动器规避（snap 启动器在子进程中会挂起）
- 缓存机制避免重复检测
- 版本推断（core vs desktop）用于提示生成

### 2.5 默认 Shell 解析 (`resolveDefaultShell.ts`)

**目的**：为 `!` 快捷命令解析默认 Shell：
- 从设置中读取 `defaultShell`
- 默认始终为 `bash`（即使 Windows 也不自动切换，避免破坏现有用户）

### 2.6 Shell 工具工具函数 (`shellToolUtils.ts`)

**目的**：提供跨工具的共享判断逻辑：
- `isPowerShellToolEnabled()`: PowerShell 工具运行时开关（Windows 专用）
- `SHELL_TOOL_NAMES`: 工具名称常量

### 2.7 输出限制 (`outputLimits.ts`)

**目的**：统一管理 Shell 命令输出大小限制：
- 默认 30,000 字符
- 上限 150,000 字符
- 通过 `BASH_MAX_OUTPUT_LENGTH` 环境变量可配置

### 2.8 命令前缀提取 (`prefix.ts`, `specPrefix.ts`)

**目的**：为权限系统的"记住我的选择"功能提取稳定的命令前缀：
- `prefix.ts`: 基于 Haiku LLM 的前缀提取（带缓存）
- `specPrefix.ts`: 基于 Fig spec 的纯本地前缀计算（无 LLM 依赖）

### 2.9 只读命令验证 (`readOnlyCommandValidation.ts`)

**目的**：提供跨 Shell 的只读命令白名单和安全验证：
- Git 只读命令完整配置（20+ 子命令，带安全标志验证）
- GitHub CLI (`gh`) 只读命令
- Docker、Ripgrep、Pyright 等工具配置
- UNC 路径检测（防止 NTLM/Kerberos 凭证泄露）
- 通用标志验证框架

## 3. 具体技术实现

### 3.1 Bash 命令构建流程

```
原始命令
    │
    ▼
┌─────────────────────────────────────┐
│  1. 加载 Shell 快照 (source)         │
│     - 恢复用户 shell 环境            │
│     - 如果快照不存在，使用 -l 登录 shell│
├─────────────────────────────────────┤
│  2. 注入会话环境变量                  │
│     - 从 sessionEnvironment.ts 获取   │
├─────────────────────────────────────┤
│  3. 禁用 extglob                     │
│     - 安全防御：防止恶意文件名扩展    │
│     - 支持 bash/zsh 两种语法         │
├─────────────────────────────────────┤
│  4. 包装命令                         │
│     - eval 包装（支持别名扩展）       │
│     - 管道命令特殊处理                │
│     - Windows 空重定向修复            │
├─────────────────────────────────────┤
│  5. CWD 跟踪                         │
│     - pwd -P >| $cwdFilePath         │
│     - 用于命令执行后更新工作目录      │
├─────────────────────────────────────┤
│  6. CLAUDE_CODE_SHELL_PREFIX 包装    │
│     - 支持自定义 shell 前缀（如 ssh） │
└─────────────────────────────────────┘
    │
    ▼
最终命令字符串
```

**关键代码** (`bashProvider.ts:77-197`):
```typescript
async buildExecCommand(command, opts) {
  // 1. 加载快照
  if (snapshotFilePath) {
    commandParts.push(`source ${quote([finalPath])} 2>/dev/null || true`)
  }
  
  // 2. 注入会话环境
  const sessionEnvScript = await getSessionEnvironmentScript()
  if (sessionEnvScript) commandParts.push(sessionEnvScript)
  
  // 3. 禁用 extglob
  const disableExtglobCmd = getDisableExtglobCommand(shellPath)
  if (disableExtglobCmd) commandParts.push(disableExtglobCmd)
  
  // 4. eval 包装
  commandParts.push(`eval ${quotedCommand}`)
  
  // 5. CWD 跟踪
  commandParts.push(`pwd -P >| ${quote([shellCwdFilePath])}`)
  
  let commandString = commandParts.join(' && ')
  
  // 6. 自定义前缀包装
  if (process.env.CLAUDE_CODE_SHELL_PREFIX) {
    commandString = formatShellPrefixCommand(process.env.CLAUDE_CODE_SHELL_PREFIX, commandString)
  }
  
  return { commandString, cwdFilePath }
}
```

### 3.2 PowerShell 命令构建流程

**核心差异**：
1. **Base64 编码**：使用 `-EncodedCommand` 参数传递 UTF-16LE Base64 编码命令，避免 shellquote 转义问题
2. **退出码捕获**：PowerShell 5.1 中 stderr 重定向会导致 `$?` 为 false 即使命令成功，需优先检查 `$LASTEXITCODE`
3. **沙箱特殊处理**：沙箱硬编码使用 `/bin/sh -c`，因此需要在命令字符串内部再调用 pwsh

**关键代码** (`powershellProvider.ts:35-96`):
```typescript
async buildExecCommand(command, opts) {
  // CWD 跟踪代码注入
  const cwdTracking = `\n; $_ec = if ($null -ne $LASTEXITCODE) { $LASTEXITCODE } elseif ($?) { 0 } else { 1 }
; (Get-Location).Path | Out-File -FilePath '${escapedCwdFilePath}' -Encoding utf8 -NoNewline
; exit $_ec`
  const psCommand = command + cwdTracking
  
  // 沙箱模式：构建自包含的 pwsh 调用
  const commandString = opts.useSandbox
    ? [`'${shellPath.replace(/'/g, `'\\''`)}'`, '-NoProfile', '-NonInteractive', 
       '-EncodedCommand', encodePowerShellCommand(psCommand)].join(' ')
    : psCommand
  
  return { commandString, cwdFilePath }
}
```

### 3.3 UNC 路径检测实现

**威胁模型**：UNC 路径（`\\server\share`）可能触发：
- NTLM/Kerberos 凭证泄露
- WebDAV 攻击（`DavWWWRoot`）
- 网络请求侧信道

**检测模式** (`readOnlyCommandValidation.ts:1562-1638`):
```typescript
export function containsVulnerableUncPath(pathOrCommand: string): boolean {
  if (getPlatform() !== 'windows') return false
  
  // 1. 反斜杠 UNC: \\server\share
  const backslashUncPattern = /\\\\[^\s\\/]+(?:@(?:\d+|ssl))?(?:[\\/]|$|\s)/i
  
  // 2. 正斜杠 UNC: //server/share（排除 URL 协议）
  const forwardSlashUncPattern = /(?<!:)\/\/[^\s\\/]+(?:@(?:\d+|ssl))?(?:[\\/]|$|\s)/i
  
  // 3. 混合斜杠: /\\server 或 \\/server
  const mixedSlashUncPattern = /\/\\{2,}[^\s\\/]/
  const reverseMixedSlashUncPattern = /\\{2,}\/[^\s\\/]/
  
  // 4. WebDAV SSL/端口模式
  if (/@SSL@\d+/i.test(pathOrCommand) || /@\d+@SSL/i.test(pathOrCommand)) return true
  
  // 5. DavWWWRoot 标记
  if (/DavWWWRoot/i.test(pathOrCommand)) return true
  
  // ... IPv4/IPv6 检测
}
```

### 3.4 标志验证框架

**设计目标**：验证命令行标志是否安全，防止通过未知标志绕过权限。

**类型系统** (`readOnlyCommandValidation.ts:18-38`):
```typescript
type FlagArgType = 
  | 'none'     // 无参数 (--color, -n)
  | 'number'   // 整数 (--context=3)
  | 'string'   // 任意字符串 (--relative=path)
  | 'char'     // 单字符 (delimiter)
  | '{}'       // 字面量 "{}"
  | 'EOF'      // 字面量 "EOF"

type ExternalCommandConfig = {
  safeFlags: Record<string, FlagArgType>
  additionalCommandIsDangerousCallback?: (rawCommand, args) => boolean
  respectsDoubleDash?: boolean  // 是否尊重 POSIX -- 结束标志
}
```

**验证流程** (`readOnlyCommandValidation.ts:1684-1893`):
1. 遍历 token 数组
2. 识别标志（`-x`, `--xxx`）
3. 处理 `--flag=value` 和 `--flag value` 两种形式
4. 验证参数类型（数字、字符串等）
5. 处理组合短标志（`-rf`）
6. 处理 `--` 结束标志
7. 调用额外的危险回调（用于子命令验证）

### 3.5 基于 Fig Spec 的前缀计算

**算法流程** (`specPrefix.ts:88-137`):
```typescript
export async function buildPrefix(command, args, spec): Promise<string> {
  const maxDepth = await calculateDepth(command, args, spec)
  const parts = [command]
  
  for (let i = 0; i < args.length; i++) {
    const arg = args[i]
    if (parts.length >= maxDepth) break
    
    if (arg.startsWith('-')) {
      // 跳过全局标志和其值
      if (hasSubcommands && !foundSubcommand) {
        if (flagTakesArg(arg, args[i + 1], spec)) i++
        continue
      }
      break
    }
    
    if (await shouldStopAtArg(arg, args.slice(0, i), spec)) break
    parts.push(arg)
  }
  
  return parts.join(' ')
}
```

**深度规则** (`specPrefix.ts:21-34`):
```typescript
export const DEPTH_RULES: Record<string, number> = {
  rg: 2,                    // pattern 参数是必需的
  'pre-commit': 2,
  gcloud: 4,                // 深层子命令树
  'gcloud compute': 6,
  aws: 4,
  kubectl: 3,
  docker: 3,
  'git push': 2,
}
```

## 4. 关键代码路径与文件引用

### 4.1 核心文件清单

| 文件 | 行数 | 核心职责 | 关键导出 |
|------|------|---------|---------|
| `shellProvider.ts` | 33 | 接口定义 | `ShellProvider`, `ShellType`, `SHELL_TYPES` |
| `bashProvider.ts` | 255 | Bash 实现 | `createBashShellProvider` |
| `powershellProvider.ts` | 123 | PowerShell 实现 | `createPowerShellProvider`, `buildPowerShellArgs` |
| `powershellDetection.ts` | 107 | PowerShell 检测 | `findPowerShell`, `getCachedPowerShellPath`, `getPowerShellEdition` |
| `resolveDefaultShell.ts` | 14 | 默认 Shell 解析 | `resolveDefaultShell` |
| `shellToolUtils.ts` | 22 | 工具函数 | `isPowerShellToolEnabled`, `SHELL_TOOL_NAMES` |
| `outputLimits.ts` | 14 | 输出限制 | `getMaxOutputLength`, `BASH_MAX_OUTPUT_*` |
| `prefix.ts` | 367 | LLM 前缀提取 | `createCommandPrefixExtractor`, `createSubcommandPrefixExtractor` |
| `specPrefix.ts` | 241 | Spec 前缀计算 | `buildPrefix`, `DEPTH_RULES` |
| `readOnlyCommandValidation.ts` | 1893 | 只读验证 | `GIT_READ_ONLY_COMMANDS`, `validateFlags`, `containsVulnerableUncPath` |

### 4.2 关键调用链

#### 4.2.1 Shell 执行链
```
BashTool.call() / PowerShellTool.call()
    ↓
exec() in src/utils/Shell.ts:181
    ↓
resolveProvider[shellType]() → getShellConfig() / getPsProvider()
    ↓
createBashShellProvider() / createPowerShellProvider()
    ↓
provider.buildExecCommand() → 构建命令字符串
    ↓
provider.getSpawnArgs() → 生成 spawn 参数
    ↓
spawn() → 执行进程
```

#### 4.2.2 权限前缀提取链
```
bashPermissions.ts / powershellPermissions.ts
    ↓
getCommandPrefixStatic() in bash/prefix.ts 或 powershell/staticPrefix.ts
    ↓
buildPrefix() in shell/specPrefix.ts
    ↓
getCommandSpec() from bash/registry.ts
```

#### 4.2.3 只读命令验证链
```
BashTool.isReadOnly() / PowerShellTool.isReadOnly()
    ↓
readOnlyValidation.ts (各工具内部)
    ↓
GIT_READ_ONLY_COMMANDS[command] 获取配置
    ↓
validateFlags() in shell/readOnlyCommandValidation.ts
    ↓
additionalCommandIsDangerousCallback() 子命令验证
```

### 4.3 配置与常量

**Git 只读命令配置** (`readOnlyCommandValidation.ts:107-923`):
- 20+ Git 子命令完整配置
- 每个命令包含：安全标志映射、危险回调函数
- 特别处理：`git tag`, `git branch`, `git reflog` 等可写子命令的拦截

**PowerShell 版本检测** (`powershellDetection.ts:87-100`):
```typescript
export async function getPowerShellEdition(): Promise<PowerShellEdition | null> {
  const p = await getCachedPowerShellPath()
  if (!p) return null
  const base = p.split(/[/\\]/).pop()!.toLowerCase().replace(/\.exe$/, '')
  return base === 'pwsh' ? 'core' : 'desktop'
}
```

## 5. 依赖与外部交互

### 5.1 上游依赖（被调用方）

| 依赖模块 | 用途 | 关键函数 |
|---------|------|---------|
| `../bash/ShellSnapshot.js` | Bash 快照创建 | `createAndSaveSnapshot` |
| `../bash/shellPrefix.js` | Shell 前缀格式化 | `formatShellPrefixCommand` |
| `../bash/shellQuoting.js` | 命令引用处理 | `quoteShellCommand`, `rewriteWindowsNullRedirect` |
| `../bash/bashPipeCommand.js` | 管道命令重排 | `rearrangePipeCommand` |
| `../sessionEnvironment.js` | 会话环境 | `getSessionEnvironmentScript` |
| `../sessionEnvVars.js` | 会话环境变量 | `getSessionEnvVars` |
| `../tmuxSocket.js` | Tmux socket 管理 | `ensureSocketInitialized`, `getClaudeTmuxEnv` |
| `../settings/settings.js` | 用户设置 | `getInitialSettings` |
| `../envValidation.js` | 环境变量验证 | `validateBoundedIntEnvVar` |

### 5.2 下游调用方

| 调用方 | 用途 | 导入内容 |
|--------|------|---------|
| `src/utils/Shell.ts` | 主 Shell 执行 | `createBashShellProvider`, `createPowerShellProvider`, `ShellProvider` |
| `src/tools/BashTool/*.ts` | Bash 工具 | `getMaxOutputLength`, `readOnlyCommandValidation` 相关 |
| `src/tools/PowerShellTool/*.ts` | PowerShell 工具 | `getCachedPowerShellPath`, `containsVulnerableUncPath` |
| `src/utils/hooks.ts` | Hook 执行 | `getCachedPowerShellPath`, `DEFAULT_HOOK_SHELL`, `buildPowerShellArgs` |
| `src/schemas/hooks.ts` | Hook schema | `SHELL_TYPES` |
| `src/utils/processUserInput/processBashCommand.tsx` | 命令处理 | `resolveDefaultShell`, `isPowerShellToolEnabled` |
| `src/utils/bash/prefix.ts` | Bash 前缀提取 | `buildPrefix` |
| `src/utils/powershell/staticPrefix.ts` | PS 前缀提取 | `buildPrefix`, `DEPTH_RULES` |
| `src/utils/permissions/pathValidation.ts` | 路径验证 | `containsVulnerableUncPath` |
| `src/utils/permissions/filesystem.ts` | 文件系统 | `containsVulnerableUncPath` |
| `src/constants/tools.ts` | 工具常量 | `SHELL_TOOL_NAMES` |
| `src/tools.ts` | 工具注册 | `isPowerShellToolEnabled` |
| `src/screens/Doctor.tsx` | 诊断 | `BASH_MAX_OUTPUT_DEFAULT`, `BASH_MAX_OUTPUT_UPPER_LIMIT` |
| `src/utils/task/TaskOutput.ts` | 任务输出 | `getMaxOutputLength` |
| `src/utils/stats.ts` | 统计 | `SHELL_TOOL_NAMES` |
| `src/utils/streamlinedTransform.ts` | 流转换 | `SHELL_TOOL_NAMES` |
| `src/services/compact/*.ts` | 紧凑模式 | `SHELL_TOOL_NAMES` |

### 5.3 环境变量依赖

| 变量 | 用途 | 文件 |
|------|------|------|
| `CLAUDE_CODE_SHELL` | 强制指定 shell 路径 | `src/utils/Shell.ts` |
| `CLAUDE_CODE_SHELL_PREFIX` | Shell 前缀包装 | `bashProvider.ts` |
| `CLAUDE_CODE_TMPDIR` | 临时目录 | `bashProvider.ts`, `powershellProvider.ts` |
| `BASH_MAX_OUTPUT_LENGTH` | 输出长度限制 | `outputLimits.ts` |
| `CLAUDE_CODE_USE_POWERSHELL_TOOL` | PowerShell 工具开关 | `shellToolUtils.ts` |
| `USER_TYPE=ant` | 内部用户功能 | `bashProvider.ts` |

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全风险

1. **extglob 绕过风险**
   - 位置：`bashProvider.ts:39-56`
   - 风险：如果 `CLAUDE_CODE_SHELL_PREFIX` 设置不当，wrapper shell 可能与 `shellPath` 不同，导致 extglob 禁用命令不匹配
   - 缓解：同时包含 bash 和 zsh 的禁用命令

2. **快照 TOCTOU**
   - 位置：`bashProvider.ts:93-103`
   - 风险：`access()` 检查后到 `source` 执行前，快照文件可能被删除
   - 缓解：`|| true` 保证即使 source 失败也继续执行

3. **UNC 路径凭证泄露**
   - 位置：`readOnlyCommandValidation.ts:1562-1638`
   - 风险：Windows UNC 路径可能触发 NTLM/Kerberos 认证，导致凭证泄露
   - 缓解：多层正则检测，但复杂 Unicode 同形字符可能绕过

4. **标志解析器差异**
   - 位置：`readOnlyCommandValidation.ts:1684-1893`
   - 风险：验证器与 GNU getopt 的解析行为可能不一致
   - 历史：`git diff -S -- --output=/tmp/pwned` 曾导致任意文件写入（已修复）

5. **PowerShell Base64 绕过**
   - 位置：`powershellProvider.ts:23-25`
   - 风险：`-EncodedCommand` 参数可能被滥用执行任意代码
   - 缓解：仅用于沙箱模式，且经过权限系统检查

#### 6.1.2 稳定性风险

1. **Snap 启动器挂起**
   - 位置：`powershellDetection.ts:31-47`
   - 风险：Linux snap 安装的 PowerShell 在子进程中可能挂起
   - 缓解：检测 snap 路径，直接探测 `/opt/microsoft/powershell/7/pwsh`

2. **PowerShell 5.1 退出码 bug**
   - 位置：`powershellProvider.ts:55-65`
   - 风险：stderr 重定向时 `$?` 为 false 即使命令成功
   - 缓解：优先检查 `$LASTEXITCODE`

3. **tmux socket 延迟初始化**
   - 位置：`bashProvider.ts:220-226`
   - 风险：首次 tmux 命令可能触发 socket 初始化延迟
   - 缓解：延迟初始化，仅在需要时创建

### 6.2 边界条件

1. **命令长度限制**
   - `MAX_COMMAND_LENGTH` 在 parser.ts 中定义，超长命令会被拒绝解析

2. **子命令数量限制**
   - `MAX_SUBCOMMANDS_FOR_SECURITY_CHECK = 50`（`bashPermissions.ts:103`）
   - 超过此限制的复合命令将回退到 'ask' 模式

3. **前缀提取深度限制**
   - `recursionDepth > 10` 或 `wrapperCount > 2` 时返回 null（`bash/prefix.ts:33`）

4. **缓存大小限制**
   - `prefix.ts`: LRU 缓存 200 条目
   - `powershellDetection.ts`: 单例缓存

### 6.3 改进建议

#### 6.3.1 安全改进

1. **强化 UNC 检测**
   ```typescript
   // 建议：增加 IDN (国际化域名) 检测
   const idnPattern = /\\[^\s\\/]*\u{61F0}/u  // 检测同形字符
   ```

2. **统一标志验证**
   - 当前 Bash 和 PowerShell 有独立的验证逻辑
   - 建议：将 `validateFlags` 进一步抽象，支持更多 Shell 类型

3. **命令签名验证**
   - 对于频繁使用的命令，考虑缓存其安全签名
   - 避免重复解析和验证的开销

#### 6.3.2 性能改进

1. **并行快照加载**
   - 当前：`await snapshotPromise` 阻塞命令构建
   - 建议：在 shell 启动时预加载快照

2. **Spec 缓存优化**
   - `getCommandSpec` 使用 LRU 缓存，但首次加载仍可能较慢
   - 建议：预加载常用命令的 spec

3. **减少正则编译**
   - `readOnlyCommandValidation.ts` 中的正则表达式在每次调用时重新编译
   - 建议：提取为模块级常量

#### 6.3.3 可维护性改进

1. **统一错误处理**
   - 当前各 Provider 的错误处理不一致
   - 建议：定义统一的 `ShellError` 类型

2. **日志增强**
   - 增加更多调试日志，特别是在命令构建阶段
   - 便于排查权限绕过问题

3. **文档完善**
   - 增加架构图和流程图
   - 详细说明安全决策的理由

#### 6.3.4 功能扩展

1. **Fish Shell 支持**
   - 当前仅支持 Bash 和 PowerShell
   - Fish 用户需要兼容层

2. **Windows CMD 支持**
   - 某些遗留系统可能需要 CMD
   - 可作为 PowerShell 的降级选项

3. **远程 Shell 支持**
   - `CLAUDE_CODE_SHELL_PREFIX` 支持 ssh，但体验不完善
   - 建议：原生支持 SSH 远程执行

---

*文档生成时间：2026-04-01*
*研究范围：src/utils/shell 目录及其直接依赖*
*模型：k2p5*
