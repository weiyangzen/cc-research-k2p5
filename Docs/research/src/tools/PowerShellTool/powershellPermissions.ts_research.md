# PowerShellTool 权限检查模块研究文档

> **研究目标**: `src/tools/PowerShellTool/powershellPermissions.ts`  
> **研究范围**: 代码实现、依赖关系、安全机制、调用链路  
> **执行器**: kimi (k2p5)

---

## 1. 场景与职责

### 1.1 模块定位

`powershellPermissions.ts` 是 Claude Code CLI 中 PowerShell 工具的**核心权限决策引擎**，负责：

1. **命令安全评估**: 解析并分析 PowerShell 命令的安全风险
2. **权限规则匹配**: 将命令与用户配置的权限规则（allow/ask/deny）进行匹配
3. **执行决策输出**: 返回 `allow`/`ask`/`deny`/`passthrough` 四种决策结果
4. **建议生成**: 为未匹配规则的命令生成权限规则建议

### 1.2 架构位置

```
PowerShellTool.tsx (Tool 实现)
    ↓ 调用
powershellPermissions.ts (权限决策)
    ↓ 依赖
├── powershellSecurity.ts    (安全风险检测)
├── readOnlyValidation.ts    (只读命令白名单)
├── pathValidation.ts        (路径权限验证)
├── modeValidation.ts        (模式特定验证)
├── gitSafety.ts            (Git 安全检测)
└── parser.ts               (PowerShell AST 解析)
```

### 1.3 与 BashTool 的关系

该模块是 `bashPermissions.ts` 的 PowerShell 适配版本，核心差异：
- **大小写不敏感**: PowerShell 命令名大小写不敏感
- **模块前缀处理**: 支持 `Module\Cmdlet` 形式的模块限定命令
- **别名解析**: 通过 `COMMON_ALIASES` 解析 `rm`→`Remove-Item` 等别名
- **参数前缀**: 支持 Unicode 破折号（en-dash/em-dash/horizontal-bar）

---

## 2. 功能点目的

### 2.1 核心功能矩阵

| 功能点 | 目的 | 关键函数 |
|--------|------|----------|
| 精确规则匹配 | 用户配置的精确命令匹配 | `powershellToolCheckExactMatchPermission` |
| 前缀/通配符匹配 | 支持 `Remove-Item:*` 和 `Remove-Item *` 模式 | `filterRulesByContentsMatchingInput` |
| 子命令分解 | 处理管道和复合语句中的每个子命令 | `getSubCommandsForPermissionCheck` |
| 安全风险评估 | 检测 Invoke-Expression、下载载体等危险模式 | `powershellCommandIsSafe` |
| 路径约束检查 | 验证文件操作路径是否在允许目录内 | `checkPathConstraints` |
| 模式自动允许 | acceptEdits 模式下自动允许特定写操作 | `checkPermissionMode` |
| Git 安全防护 | 防止裸仓库攻击和钩子植入 | Git 安全检测逻辑 |
| 只读命令白名单 | 自动允许 Get-Process 等只读命令 | `isReadOnlyCommand` |

### 2.2 权限决策优先级

```
Deny (拒绝) > Ask (询问) > Allow (允许) > Passthrough (透传)
```

决策收集-归约模式（Collect-then-Reduce）：
1. 所有检查将决策推入 `decisions[]` 数组
2. 统一按优先级归约，避免早期 Ask 掩盖后期 Deny 的漏洞

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 权限规则类型

```typescript
// src/utils/permissions/shellRuleMatching.ts
type ShellPermissionRule =
  | { type: 'exact'; command: string }
  | { type: 'prefix'; prefix: string }
  | { type: 'wildcard'; pattern: string }
```

#### 3.1.2 解析后的命令结构

```typescript
// src/utils/powershell/parser.ts
type ParsedCommandElement = {
  name: string                    // 命令名（如 "Get-Process"）
  nameType: 'cmdlet' | 'application' | 'unknown'
  elementType: PipelineElementType
  args: string[]                  // 参数列表
  text: string                    // 完整文本
  elementTypes?: CommandElementType[]  // 每个元素的 AST 类型
  children?: (CommandElementChild[] | undefined)[]  // 冒号绑定参数的子节点
  redirections?: ParsedRedirection[]  // 重定向信息
}
```

#### 3.1.3 权限结果类型

```typescript
type PermissionResult =
  | { behavior: 'allow'; updatedInput: PowerShellInput; decisionReason: PermissionDecisionReason }
  | { behavior: 'ask'; message: string; decisionReason?: PermissionDecisionReason; suggestions?: PermissionUpdate[] }
  | { behavior: 'deny'; message: string; decisionReason: PermissionDecisionReason }
  | { behavior: 'passthrough'; message: string; decisionReason?: PermissionDecisionReason; suggestions?: PermissionUpdate[] }
```

### 3.2 核心流程详解

#### 3.2.1 主入口流程 (`powershellToolHasPermission`)

```
1. 空命令检查 → 直接允许
2. 解析命令 (parsePowerShellCommand)
3. 预解析 Deny 规则检查（精确匹配）
4. 预解析 Deny/Ask 规则检查（前缀匹配）
5. 解析失败处理（回退到子命令扫描）
6. 解析成功后的决策收集阶段：
   6.1 延迟的预解析 Ask 决策
   6.2 安全检查结果 (powershellCommandIsSafe)
   6.3 using 语句 / #Requires 检查
   6.4 Provider 路径 / UNC 路径扫描
   6.5 子命令 Deny/Ask 规则检查
   6.6 cd+git 复合命令防护
   6.7 裸仓库检测
   6.8 git 内部路径写入防护
   6.9 归档提取 + git 复合防护
   6.10 .git/ 写入防护
   6.11 路径约束检查 (checkPathConstraints)
   6.12 精确允许规则（解析成功分支）
   6.13 只读命令白名单
   6.14 文件重定向检查
   6.15 模式特定处理 (checkPermissionMode)
7. 决策归约 (deny > ask > allow > passthrough)
8. 子命令独立审批收集（如需要）
```

#### 3.2.2 规则匹配算法

**大小写不敏感匹配**（PowerShell 特性）：

```typescript
function strEquals(a: string, b: string): boolean {
  return a.toLowerCase() === b.toLowerCase()
}
function strStartsWith(str: string, prefix: string): boolean {
  return str.toLowerCase().startsWith(prefix.toLowerCase())
}
```

**别名解析与规范名称匹配**：

```typescript
// 输入命令 'rm' 解析为 'remove-item'
const inputCanonical = resolveToCanonical(inputCmdName)

// 规则命令 'del' 也解析为 'remove-item'
const ruleCanonical = resolveToCanonical(stripModulePrefixForRule(rawRuleCmdName))

// 交叉匹配：deny 'rm' 也会阻止 'Remove-Item'
if (ruleCanonical === inputCanonical) { ... }
```

**模块前缀处理安全策略**：

```typescript
// Deny/Ask 规则：去除模块前缀（过度匹配可接受 - fail-safe）
// Allow 规则：保留模块前缀（防止过度匹配 - fail-open 风险）
function stripModulePrefixForRule(name: string): string {
  if (behavior === 'allow') {
    return name  // Allow 规则不过度匹配
  }
  return stripModulePrefix(name)  // Deny/Ask 可以过度匹配
}
```

### 3.3 安全检测机制

#### 3.3.1 危险命令检测 (`powershellSecurity.ts`)

| 检测项 | 检测目标 | 风险等级 |
|--------|----------|----------|
| Invoke-Expression / iex | 代码执行 | 高 |
| 动态命令名 | 无法静态分析的命令 | 高 |
| EncodedCommand | 混淆命令 | 高 |
| 嵌套 PowerShell | 子进程执行 | 高 |
| 下载载体 (IWR\|IEX) | 远程代码执行 | 高 |
| Add-Type | .NET 代码编译 | 中 |
| COM 对象 | WScript.Shell 等 | 中 |
| Start-Process -Verb RunAs | 权限提升 | 高 |
| ForEach-Object -MemberName | 反射方法调用 | 中 |
| 脚本块注入 | 任意代码执行 | 高 |
| 子表达式 $() | 隐藏命令执行 | 中 |
| 可扩展字符串 | 变量插值 | 低 |
| Splatting @var | 参数混淆 | 低 |
| 成员调用 ::/. | .NET 方法调用 | 中 |
| Type 字面量 | CLM 绕过 | 中 |
| Invoke-Item | ShellExecute | 中 |
| 计划任务 | 持久化机制 | 中 |
| 环境变量操作 | 配置篡改 | 低 |
| 模块加载 | 代码执行 | 高 |
| 运行时状态操作 | 别名/变量劫持 | 中 |

#### 3.3.2 Git 安全防护 (`gitSafety.ts`)

**裸仓库攻击防护**：
- 检测 cwd 中是否存在 `HEAD` + `objects/` + `refs/` 但无有效 `.git/HEAD`
- Git 会将 cwd 视为裸仓库并从 cwd 运行钩子

**钩子植入防护**：
- 检测向 `HEAD`、`objects/`、`refs/`、`hooks/`、`.git/` 写入的命令
- 阻止复合命令：创建钩子文件后立即执行 git

**归档提取 TOCTOU 防护**：
- 检测 `tar`、`unzip`、`7z`、`Expand-Archive` 等后跟 git 的复合命令
- 归档内容可能植入裸仓库指示器

#### 3.3.3 路径验证 (`pathValidation.ts`)

**Cmdlet 路径配置** (`CMDLET_PATH_CONFIG`)：

```typescript
type CmdletPathConfig = {
  operationType: 'read' | 'write' | 'create'
  pathParams: string[]           // 路径参数（如 -Path, -LiteralPath）
  knownSwitches: string[]        // 开关参数（不消耗值）
  knownValueParams: string[]     // 非路径值参数
  leafOnlyPathParams?: string[]  // 仅叶文件名参数
  positionalSkip?: number        // 跳过的位置参数数
  optionalWrite?: boolean        // 可选写入（如 IWR 无 -OutFile 时）
}
```

**路径验证流程**：
1. 提取命令中的所有路径参数
2. 解析并规范化路径（处理 `~`、相对路径等）
3. 检查 Deny 规则（Edit/Read）
4. 检查内部可编辑路径（如 `.claude/` 目录）
5. 安全检查（危险目录、遍历等）
6. 检查允许的工作目录
7. 检查 Allow 规则

### 3.4 解析失败回退机制

当 PowerShell 解析器不可用（超时、错误、命令过长）时：

```typescript
// 1. 反引号处理（行继续和转义）
const backtickStripped = command
  .replace(/`[\r\n]+\s*/g, '')  // 折叠行继续
  .replace(/`/g, '')             // 去除剩余转义

// 2. 按分隔符分割命令
for (const fragment of backtickStripped.split(/[;|\n\r{}()&]+/)) {
  // 3. 规范化赋值前缀和调用操作符
  let normalized = fragment
  while ((m = normalized.match(PS_ASSIGN_PREFIX_RE))) {
    normalized = normalized.slice(m[0].length)
  }
  normalized = normalized.replace(/^[&.]\s+/, '')
  
  // 4. 检查 Deny 规则
  // 5. 危险删除硬拒绝检查
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 入口点与调用链

```
PowerShellTool.checkPermissions() 
  → powershellToolHasPermission() [L639-1648]
    → powershellToolCheckExactMatchPermission() [L385-430]
    → matchingRulesForInput() [L338-380]
    → getSubCommandsForPermissionCheck() [L539-624]
    → powershellCommandIsSafe() [外部: powershellSecurity.ts]
    → checkPathConstraints() [外部: pathValidation.ts]
    → checkPermissionMode() [外部: modeValidation.ts]
    → isReadOnlyCommand() [外部: readOnlyValidation.ts]
```

### 4.2 关键常量定义

```typescript
// L70-84: Git 安全写入 Cmdlet
const GIT_SAFETY_WRITE_CMDLETS = new Set([
  'new-item', 'set-content', 'add-content', 'out-file',
  'copy-item', 'move-item', 'rename-item', 'expand-archive',
  'invoke-webrequest', 'invoke-restmethod', 'tee-object',
  'export-csv', 'export-clixml',
])

// L96-112: Git 安全归档提取器
const GIT_SAFETY_ARCHIVE_EXTRACTORS = new Set([
  'tar', 'tar.exe', 'bsdtar', 'bsdtar.exe', 'unzip', 'unzip.exe',
  '7z', '7z.exe', '7za', '7za.exe', 'gzip', 'gzip.exe',
  'gunzip', 'gunzip.exe', 'expand-archive',
])

// L62: 赋值前缀正则
const PS_ASSIGN_PREFIX_RE = /^\$[\w:]+\s*(?:[+\-*/%]|\?\?)?\s*=\s*/
```

### 4.3 安全关键代码段

**名称类型防护（防止脚本伪装）** [L1383-1390]：

```typescript
// SECURITY: nameType gate — scripts\Set-Location . 会去除模块前缀后匹配
// 'Set-Location'，但 PowerShell 实际运行的是 .ps1 脚本文件
if (element.nameType === 'application') {
  return true  // 保持命令在审批列表中，不自动允许
}
```

**参数值泄漏检查** [L76-115 in readOnlyValidation.ts]：

```typescript
export function argLeaksValue(_cmd: string, element?: ParsedCommandElement): boolean {
  const argTypes = (element?.elementTypes ?? []).slice(1)
  for (let i = 0; i < argTypes.length; i++) {
    // 拒绝非字符串常量/参数类型（变量、表达式、脚本块等）
    if (argTypes[i] !== 'StringConstant' && argTypes[i] !== 'Parameter') {
      return true
    }
    // 检查冒号绑定参数的子节点
    if (argTypes[i] === 'Parameter') {
      const paramChildren = children?.[i]
      if (paramChildren?.some(c => c.type !== 'StringConstant')) {
        return true
      }
    }
  }
  return false
}
```

**复合命令 cd+git 防护** [L1127-1145]：

```typescript
const hasCdSubCommand = allSubCommands.length > 1 &&
  allSubCommands.some(({ element }) => isCwdChangingCmdlet(element.name))
const hasSymlinkCreate = allSubCommands.length > 1 &&
  allSubCommands.some(({ element }) => isSymlinkCreatingCommand(element))
const hasGitSubCommand = allSubCommands.some(
  ({ element }) => resolveToCanonical(element.name) === 'git'
)
if (hasCdSubCommand && hasGitSubCommand) {
  decisions.push({
    behavior: 'ask',
    message: 'Compound commands with cd/Set-Location and git require approval...'
  })
}
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖模块

| 模块路径 | 用途 | 关键导出 |
|----------|------|----------|
| `../../Tool.js` | Tool 类型定义 | `ToolPermissionContext`, `ToolUseContext` |
| `../../types/permissions.js` | 权限结果类型 | `PermissionDecisionReason`, `PermissionResult` |
| `../../utils/cwd.js` | 当前工作目录 | `getCwd()` |
| `../../utils/git.js` | Git 仓库检测 | `isCurrentDirectoryBareGitRepo()` |
| `../../utils/permissions/PermissionRule.js` | 权限规则类型 | `PermissionRule` |
| `../../utils/permissions/PermissionUpdateSchema.js` | 权限更新类型 | `PermissionUpdate` |
| `../../utils/permissions/permissions.js` | 权限工具函数 | `createPermissionRequestMessage`, `getRuleByContentsForToolName` |
| `../../utils/permissions/shellRuleMatching.js` | 规则匹配 | `matchWildcardPattern`, `parsePermissionRule`, `ShellPermissionRule` |
| `../../utils/powershell/parser.js` | PowerShell 解析 | `parsePowerShellCommand`, `getAllCommandNames`, `deriveSecurityFlags`, `COMMON_ALIASES` |
| `../../utils/shell/readOnlyCommandValidation.js` | UNC 路径检测 | `containsVulnerableUncPath` |
| `./gitSafety.js` | Git 安全检测 | `isDotGitPathPS`, `isGitInternalPathPS` |
| `./modeValidation.js` | 模式验证 | `checkPermissionMode`, `isSymlinkCreatingCommand` |
| `./pathValidation.js` | 路径验证 | `checkPathConstraints`, `dangerousRemovalDeny`, `isDangerousRemovalRawPath` |
| `./powershellSecurity.js` | 安全检测 | `powershellCommandIsSafe` |
| `./readOnlyValidation.js` | 只读验证 | `argLeaksValue`, `isAllowlistedCommand`, `isCwdChangingCmdlet`, `isProvablySafeStatement`, `isReadOnlyCommand`, `isSafeOutputCommand`, `resolveToCanonical` |
| `./toolName.js` | 工具名常量 | `POWERSHELL_TOOL_NAME` |

### 5.2 与权限系统的交互

```
powershellPermissions.ts
    ↓ 调用
permissions.ts (核心权限系统)
    ├── 规则源管理 (settings, cliArg, command, session)
    ├── 分类器决策 (classifierDecision)
    └── 拒绝追踪 (denialTracking)
```

### 5.3 与 PowerShell 解析器的交互

通过 `execa` 调用 PowerShell 进程执行内联解析脚本 (`PARSE_SCRIPT_BODY`)，将命令通过 Base64 编码传递给 PowerShell AST 解析器，返回 JSON 格式的 AST 结构。

---

## 6. 风险、边界与改进建议

### 6.1 已知风险与缓解措施

| 风险类别 | 具体风险 | 缓解措施 |
|----------|----------|----------|
| **TOCTOU** | 验证时路径存在，执行时已变 | 复合命令 cd+git 检测、符号链接创建检测 |
| **解析绕过** | 反引号转义、Unicode 破折号 | 统一规范化处理 (`PS_TOKENIZER_DASH_CHARS`) |
| **模块前缀欺骗** | `scripts\Get-Content` 伪装 cmdlet | `nameType === 'application'` 检查 |
| **冒号绑定参数** | `-Path:$env:SECRET` 绕过参数检查 | `children[]` 子节点类型检查 |
| **Provider 路径** | `env:PATH` 访问非文件系统资源 | `NON_FS_PROVIDER_PATTERN` 检测 |
| **UNC 路径** | `\\server\share` 触发网络请求 | `containsVulnerableUncPath` 检测 |
| **脚本块隐藏** | `Where-Object {$true}` 后接恶意代码 | `hasScriptBlocks` 检测 + 失败关闭 |
| **变量泄漏** | `Write-Output $env:SECRET` | `argLeaksValue` 元素类型白名单 |

### 6.2 边界情况

1. **解析失败降级**: 当 PowerShell 不可用时，使用基于文本的回退扫描，可能产生误报/漏报
2. **别名解析限制**: 动态创建的别名（`Set-Alias`）无法静态解析
3. **参数绑定复杂性**: 某些 cmdlet 的参数集解析过于复杂，采用保守的 `ask` 策略
4. **Windows 路径语义**: NTFS 流、短文件名 (8.3)、尾随空格/点等特殊语义

### 6.3 改进建议

#### 6.3.1 短期改进

1. **增强测试覆盖**: 当前未发现针对 `powershellPermissions.ts` 的单元测试，建议添加：
   - 规则匹配边界情况测试
   - 安全检测绕过测试
   - 解析失败回退测试

2. **性能优化**: 
   - 缓存解析结果避免重复解析相同命令
   - 优化规则匹配（使用 Trie 树替代线性扫描）

3. **错误诊断**:
   - 添加更详细的决策原因日志，便于调试权限问题

#### 6.3.2 中长期改进

1. **统一权限框架**: 将 BashTool 和 PowerShellTool 的权限逻辑进一步抽象，减少重复代码

2. **增强静态分析**:
   - 集成 PowerShell Script Analyzer 进行更深层的代码分析
   - 支持数据流分析追踪变量传播

3. **运行时验证**:
   - 考虑使用 PowerShell Constrained Language Mode (CLM) 作为额外安全层
   - 实现命令执行前的沙箱预演验证

4. **用户体验**:
   - 提供更清晰的权限决策解释（哪个规则匹配、为什么需要审批）
   - 支持临时权限授权（如 "允许本次会话的所有 git 操作"）

### 6.4 安全审计要点

对该模块进行安全审计时应重点关注：

1. **规则匹配逻辑**: 验证大小写不敏感、别名解析、模块前缀处理是否正确
2. **决策优先级**: 确认 `deny > ask > allow` 的归约逻辑无漏洞
3. **边界情况**: 测试空命令、解析失败、超长命令等边界
4. **绕过向量**: 检查反引号、Unicode、冒号绑定等已知绕过技术
5. **复合命令**: 验证管道、控制流语句中的每个子命令都被检查

---

## 附录：代码统计

- **总行数**: ~1,650 行
- **核心函数**: 15+
- **依赖模块**: 14 个内部模块
- **安全关键常量**: 5 组（Git 安全、归档提取器、赋值前缀等）
- **权限决策点**: 20+ 个独立决策检查

---

*文档生成时间: 2026-04-01*  
*基于代码版本: 当前工作目录*
