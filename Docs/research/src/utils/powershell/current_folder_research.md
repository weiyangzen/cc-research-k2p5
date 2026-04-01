# 研究报告：src/utils/powershell

> 研究范围：代码、脚本、配置、测试及必要实现上下文  
> 执行器：kimi（model=k2p5）  
> 生成时间：2026-04-01

---

## 1. 场景与职责

`src/utils/powershell` 是 Claude Code 的 **PowerShell 工具权限与安全体系的核心基础设施层**。该目录不直接面向用户交互，而是为上层 `PowerShellTool` 提供：

1. **AST 级命令解析**：通过调用本地 `pwsh` 进程，利用 .NET `System.Management.Automation.Language.Parser` 将任意 PowerShell 命令解析为结构化 JSON，供后续安全分析使用。
2. **静态前缀提取**：为权限弹窗的 "Yes, and don't ask again for: ___" 可编辑输入框生成最佳猜测前缀（wildcard/prefix suggestion）。
3. **危险 cmdlet 清单**：集中维护各类高危 PowerShell cmdlet（代码执行、下载、模块加载、别名劫持、WMI/CIM 进程孵化等），供权限引擎与 UI 建议门共用。

**上层调用方（Callers）**：
- `src/tools/PowerShellTool/powershellPermissions.ts` — 主权限流（exact/prefix/wildcard 规则匹配、collect-then-reduce 决策）
- `src/tools/PowerShellTool/powershellSecurity.ts` — AST 安全分析（script block、subexpression、download cradle、COM 对象等检测）
- `src/tools/PowerShellTool/readOnlyValidation.ts` — 只读命令白名单与 `argLeaksValue` 检查
- `src/tools/PowerShellTool/pathValidation.ts` — 基于 AST 的文件路径提取与 Edit/Read 规则校验
- `src/tools/PowerShellTool/modeValidation.ts` — `acceptEdits` 模式下的自动放行逻辑
- `src/tools/PowerShellTool/gitSafety.ts` — git 内部路径（hooks/HEAD/refs/objects）检测
- `src/components/permissions/PowerShellPermissionRequest/PowerShellPermissionRequest.tsx` — 权限弹窗 UI，调用 `getCompoundCommandPrefixesStatic` 生成可编辑前缀

---

## 2. 功能点目的

### 2.1 parser.ts — PowerShell AST 解析器

**目的**：把用户输入的 PowerShell 命令字符串转化为 TypeScript 可消费的结构化对象，解决纯文本正则无法可靠分析 PowerShell 语法的问题。

**关键能力**：
- 解析出所有语句（PipelineAst、AssignmentStatementAst、IfStatementAst 等）
- 提取每个 pipeline 中的命令元素（CommandAst / CommandExpressionAst / ParenExpressionAst）
- 给出每个命令的 `name`、`nameType`（cmdlet / application / unknown）、`args`、`elementTypes`
- 提取变量引用（含 splatting `@var`）
- 提取重定向操作符与目标（`>`, `>>`, `2>`, `2>&1` 等）
- 识别安全相关 AST 模式：`hasScriptBlocks`、`hasSubExpressions`、`hasExpandableStrings`、`hasMemberInvocations`
- 识别 `typeLiterals`（`[int]`、`[Reflection.Assembly]` 等）供 CLM（Constrained Language Mode）白名单检查
- 识别 `hasUsingStatements` 与 `hasScriptRequirements`（曾是被 AST walker 遗漏的代码加载入口）

### 2.2 staticPrefix.ts — 静态前缀提取

**目的**：在权限弹窗中给出一个合理的默认前缀规则（如 `git status:*`），让用户一键保存 "以后不再询问"。

**关键能力**：
- 对单条命令提取前缀 `getCommandPrefixStatic`
- 对复合命令（`;`、`&&`、`||`）提取并折叠前缀 `getCompoundCommandPrefixesStatic`
- 复用 bash 侧的 fig-spec walker（`src/utils/shell/specPrefix.ts`），因此 git/npm/kubectl 等跨 shell CLI 的前缀逻辑与 bash 一致
- 通过 `NEVER_SUGGEST` 门控，禁止对高危 cmdlet（如 `Invoke-Expression`、`Start-Process`、`Import-Module`）生成前缀建议
- 词对齐 LCP（Longest Common Prefix）折叠：`npm run test && npm run lint` → `npm run`

### 2.3 dangerousCmdlets.ts — 危险 cmdlet 常量库

**目的**：避免权限引擎与 UI 建议门各自维护一份黑名单导致同步漂移（sync drift）。

**关键集合**：
- `FILEPATH_EXECUTION_CMDLETS`：接受 `-FilePath` 并执行脚本文件的 cmdlet（`Invoke-Command`、`Start-Job` 等）
- `DANGEROUS_SCRIPT_BLOCK_CMDLETS`：接受 scriptblock 并执行任意代码的 cmdlet
- `MODULE_LOADING_CMDLETS`：加载/安装模块（`Import-Module`、`Install-Module` 等）
- `NETWORK_CMDLETS`：网络下载 cmdlet（`Invoke-WebRequest`、`Invoke-RestMethod`）
- `ALIAS_HIJACK_CMDLETS`：可劫持运行时命令解析的 cmdlet（`Set-Alias`、`Set-Variable` 等）
- `WMI_CIM_CMDLETS`：可通过 `Win32_Process` 孵化进程的 WMI/CIM cmdlet
- `ARG_GATED_CMDLETS`：带 `additionalCommandIsDangerousCallback` 的白名单 cmdlet，禁止以 wildcard 前缀形式被建议（防止 callback 永久绕过）
- `NEVER_SUGGEST`：由上述集合自动推导并合并别名后的最终门控集合

---

## 3. 具体技术实现

### 3.1 parser.ts 的核心流程

#### 3.1.1 进程外解析架构

由于 TypeScript/JavaScript 没有原生 PowerShell 解析器，代码采用 **"嵌入 PS1 脚本 → Base64 编码 → 通过 `-EncodedCommand` 传给 pwsh"** 的架构：

```ts
// 伪代码
const script = `$EncodedCommand = '${base64(command)}'\n${PARSE_SCRIPT_BODY}`
const encodedScript = toUtf16LeBase64(script)
await execa(pwshPath, ['-NoProfile', '-NonInteractive', '-NoLogo', '-EncodedCommand', encodedScript], { timeout: 5000 })
```

**安全设计**：
- 用户命令先以 UTF-8 Base64 编码嵌入 `$EncodedCommand` 变量，再由 PS1 脚本解码，避免命令行注入或 here-string 攻击。
- `-EncodedCommand` 接收的是 UTF-16LE Base64，这是 PowerShell 原生支持的参数形式，避免 stdin 交互模式带来的 ANSI 转义与提示符问题。

#### 3.1.2 PS1 解析脚本（PARSE_SCRIPT_BODY）

PS1 脚本长度约 10.6K 字符，直接内嵌在 `parser.ts` 中（不依赖磁盘文件，防止打包后丢失）。主要逻辑：

1. 调用 `[System.Management.Automation.Language.Parser]::ParseInput` 获取 `$ast`、`$tokens`、`$parseErrors`
2. `Get-RawCommandElements`：遍历 `CommandAst.CommandElements`，输出每个元素的 `.GetType().Name`、`.Extent.Text`、`.Value`（字符串常量时可用）、`.Expression.GetType().Name`（CommandExpressionAst 时）、以及 `CommandParameterAst.Argument` 的一级子节点
3. `Get-RawRedirections`：提取 `FileRedirectionAst` 与 `MergingRedirectionAst`
4. `Get-SecurityPatterns`：通过 `FindAll` 深度搜索 `MemberExpressionAst`、`SubExpressionAst`、`ArrayExpressionAst`、`ExpandableStringExpressionAst`、`ScriptBlockExpressionAst`、`ParenExpressionAst`
5. 变量提取：`FindAll` 搜索 `VariableExpressionAst`
6. 类型字面量提取：`FindAll` 搜索 `TypeExpressionAst` + `TypeConstraintAst`
7. `--%`（stop-parsing token）检测：遍历 token stream，匹配 `MinusMinus` 或 `Generic` 且文本为 `--%`
8. **块语句处理 `Process-BlockStatements`**：遍历 `BeginBlock`、`ProcessBlock`、`EndBlock`、`CleanBlock`、`DynamicParamBlock`
9. **ParamBlock 专门处理**：`ParamBlockAst` 是 named block 的 sibling，之前被所有下游 walker 遗漏。此处单独 `FindAll` 提取其中的 `CommandAst`、`FileRedirectionAst` 与安全模式
10. `using` 语句与 `#Requires` 检测：直接读取 `$ast.UsingStatements` 与 `$ast.ScriptRequirements`

#### 3.1.3 Windows argv 长度限制与计算

Windows `CreateProcess` 命令行上限为 **32,767 字符**。由于编码链为：

```
command (N UTF-8 bytes) → Base64 (~4N/3 chars) → $EncodedCommand = '...'\n → full script → UTF-16LE (2× bytes) → Base64 (4/3× chars) → -EncodedCommand argv
```

代码在模块加载时**动态计算** `WINDOWS_MAX_COMMAND_LENGTH`（约 1,092 UTF-8 bytes），并在 `parsePowerShellCommandImpl` 中通过 `Buffer.byteLength(command, 'utf8')` 进行门控。若超限则返回 `valid: false`（降级为 ask，而非 deny）。

> 历史漏洞：早期使用硬编码 4,500 且比较 `command.length`（UTF-16 code units），导致含 CJK 字符的命令在 Windows 上实际溢出，CreateProcess 失败 → `valid:false` → 所有 AST 安全检查被跳过。

#### 3.1.4 缓存与容错

```ts
const parsePowerShellCommandCached = memoizeWithLRU(..., 256)
```

- 按命令字符串 LRU 缓存解析结果（256 条）。
- 瞬态错误（`PwshSpawnError`、`PwshError`、`PwshTimeout`、`EmptyOutput`、`InvalidJson`）在 Promise resolve 后从缓存中驱逐，允许后续重试；确定性错误（`CommandTooLong`、语法错误）保留缓存。
- 解析超时默认 5 秒，带 **1 次重试**（Windows CI 在 Defender/AMSI 负载下偶发超时）。

#### 3.1.5 类型映射与安全标记

`mapElementType` 将 .NET AST 类型名映射为内部 `CommandElementType`：

| 原始 .NET 类型 | 映射结果 | 安全含义 |
|---|---|---|
| `ScriptBlockExpressionAst` | `ScriptBlock` | 可能包含任意代码 |
| `SubExpressionAst` / `ArrayExpressionAst` / `ParenExpressionAst` | `SubExpression` | `$(...)` 或 `@(...)` 可执行嵌套 pipeline |
| `ExpandableStringExpressionAst` | `ExpandableString` | `"...$()..."` 可能隐藏代码/变量 |
| `InvokeMemberExpressionAst` / `MemberExpressionAst` | `MemberInvocation` | `[Type]::Method()` 或 `$obj.Method()` |
| `VariableExpressionAst` | `Variable` | 动态值，静态不可解析 |
| `StringConstantExpressionAst` / `ConstantExpressionAst` | `StringConstant` | 安全字面量 |
| `CommandParameterAst` | `Parameter` | 参数名（如 `-Path`） |

`transformCommandAst` 还做了多项安全处理：
- `nameType` 在 `stripModulePrefix` **之前**计算，防止 `scripts\Get-Process` 被误判为 cmdlet。
- 非 ASCII 字符（`[\u0080-\uFFFF]`）的命令名强制分类为 `application`，防御 Unicode 同形攻击（如 `ſtart-proceſſ`）。
- 引号剥离：`.value` 不可用时，从 `.text` 中剥离首尾引号。

### 3.2 staticPrefix.ts 的核心流程

#### 3.2.1 单条命令前缀提取 `extractPrefixFromElement`

1. `nameType === 'application'`（含 `.`/`\`/`/` 的路径名）→ 返回 `null`（不建议）
2. `NEVER_SUGGEST.has(name.toLowerCase())` → 返回 `null`
3. `nameType === 'cmdlet'` → 返回 cmdlet 名本身（PowerShell cmdlet 没有子命令概念）
4. 外部命令：检查 `elementTypes[0] === 'StringConstant'`（命令名必须是字面量），且所有 args 的 `elementTypes` 为 `StringConstant` 或 `Parameter`（拒绝动态参数）
5. 调用 `getCommandSpec(nameLower)` 获取 fig spec，再调用 `buildPrefix(name, args, spec)` 计算前缀
6. **Post-buildPrefix 词完整性校验**：遍历 `prefix.split(' ').slice(1)`，要求每个词必须按顺序精确匹配 `cmd.args` 中的下一个非 flag 参数。这防止了 `git 'push origin'` 被错误地展开为 `git push origin`（1 个 argv 元素被当成 3 个词）。
7. **Bare-root guard**：若前缀只有 1 个词，且该命令的 fig spec 声明了 subcommands 或在 `DEPTH_RULES` 中有条目，则返回 `null`（防止 `git:*` 这种过宽规则）。

#### 3.2.2 复合命令前缀折叠 `getCompoundCommandPrefixesStatic`

1. 解析命令，过滤出所有 `CommandAst`
2. 对每个子命令调用 `extractPrefixFromElement`
3. 按首词（root command）分组，组内做 **word-aligned LCP**（不截断词中字符）
4. 若 LCP 折叠后只剩 1 个词，且该 root 有 fig spec subcommands 或 `DEPTH_RULES` 条目，则丢弃该组（防止过宽规则）

### 3.3 dangerousCmdlets.ts 的推导机制

`NEVER_SUGGEST` 是一个自推导的 `ReadonlySet`：

```ts
const core = new Set([
  ...SHELLS_AND_SPAWNERS,
  ...FILEPATH_EXECUTION_CMDLETS,
  ...DANGEROUS_SCRIPT_BLOCK_CMDLETS,
  ...MODULE_LOADING_CMDLETS,
  ...NETWORK_CMDLETS,
  ...ALIAS_HIJACK_CMDLETS,
  ...WMI_CIM_CMDLETS,
  ...ARG_GATED_CMDLETS,
  'foreach-object',
  ...CROSS_PLATFORM_CODE_EXEC.filter(p => !p.includes(' ')),
])
return new Set([...core, ...aliasesOf(core)])
```

`aliasesOf` 通过 `COMMON_ALIASES`（定义在 `parser.ts`）自动展开别名。这意味着：**只要向某个 validator list 添加 cmdlet，UI 门控会自动同步，无需手动维护两份列表**。

---

## 4. 关键代码路径与文件引用

### 4.1 解析入口

| 函数 | 文件 | 行号 | 说明 |
|---|---|---|---|
| `parsePowerShellCommand` | `src/utils/powershell/parser.ts` | ~1294 | 对外暴露的缓存入口 |
| `parsePowerShellCommandImpl` | `src/utils/powershell/parser.ts` | ~1136 | 实际执行解析的实现 |
| `buildParseScript` | `src/utils/powershell/parser.ts` | ~687 | 组装 PS1 脚本 |
| `PARSE_SCRIPT_BODY` | `src/utils/powershell/parser.ts` | ~315 | 内嵌的 PowerShell 解析脚本 |
| `transformRawOutput` | `src/utils/powershell/parser.ts` | ~1106 | 将 PS1 JSON 输出转为 TS 类型 |
| `transformCommandAst` | `src/utils/powershell/parser.ts` | ~830 | 核心：RawCommandElement → ParsedCommandElement |
| `transformStatement` | `src/utils/powershell/parser.ts` | ~1002 | 处理语句级重定向与嵌套命令 |

### 4.2 前缀提取入口

| 函数 | 文件 | 行号 | 说明 |
|---|---|---|---|
| `getCommandPrefixStatic` | `src/utils/powershell/staticPrefix.ts` | ~166 | 单条命令前缀 |
| `getCompoundCommandPrefixesStatic` | `src/utils/powershell/staticPrefix.ts` | ~204 | 复合命令前缀 |
| `extractPrefixFromElement` | `src/utils/powershell/staticPrefix.ts` | ~30 | 单元素提取逻辑 |
| `wordAlignedLCP` | `src/utils/powershell/staticPrefix.ts` | ~294 | 词对齐最长公共前缀 |

### 4.3 危险 cmdlet 入口

| 常量/函数 | 文件 | 行号 | 说明 |
|---|---|---|---|
| `NEVER_SUGGEST` | `src/utils/powershell/dangerousCmdlets.ts` | ~158 | UI 门控集合 |
| `DANGEROUS_SCRIPT_BLOCK_CMDLETS` | `src/utils/powershell/dangerousCmdlets.ts` | ~28 | 危险 scriptblock cmdlet |
| `FILEPATH_EXECUTION_CMDLETS` | `src/utils/powershell/dangerousCmdlets.ts` | ~17 | -FilePath 执行型 cmdlet |
| `MODULE_LOADING_CMDLETS` | `src/utils/powershell/dangerousCmdlets.ts` | ~45 | 模块加载型 cmdlet |

### 4.4 上层调用链（关键路径示例）

**权限决策主流程**：
```
src/tools/PowerShellTool/powershellPermissions.ts:powershellToolHasPermission
  → parsePowerShellCommand (parser.ts)
  → powershellCommandIsSafe (powershellSecurity.ts)
  → getSubCommandsForPermissionCheck
  → checkPathConstraints (pathValidation.ts)
  → checkPermissionMode (modeValidation.ts)
  → isReadOnlyCommand / isAllowlistedCommand (readOnlyValidation.ts)
```

**权限弹窗前缀生成**：
```
src/components/permissions/PowerShellPermissionRequest/PowerShellPermissionRequest.tsx
  → getCompoundCommandPrefixesStatic (staticPrefix.ts)
    → parsePowerShellCommand (parser.ts)
    → buildPrefix (src/utils/shell/specPrefix.ts)
      → getCommandSpec (src/utils/bash/registry.ts)
```

---

## 5. 依赖与外部交互

### 5.1 同层/下层依赖（被调用方）

| 依赖模块 | 路径 | 用途 |
|---|---|---|
| `getCachedPowerShellPath` | `src/utils/shell/powershellDetection.ts` | 探测并缓存 pwsh/powershell 可执行文件路径 |
| `buildPrefix` / `DEPTH_RULES` | `src/utils/shell/specPrefix.ts` | fig-spec 驱动的前缀深度计算 |
| `getCommandSpec` | `src/utils/bash/registry.ts` | 加载 fig autocomplete spec（先查内嵌 specs，再动态 import `@withfig/autocomplete`） |
| `memoizeWithLRU` | `src/utils/memoize.ts` | 解析结果 LRU 缓存 |
| `logForDebugging` | `src/utils/debug.ts` | 调试日志 |
| `jsonParse` | `src/utils/slowOperations.ts` | 解析 pwsh 输出的 JSON |
| `CROSS_PLATFORM_CODE_EXEC` | `src/utils/permissions/dangerousPatterns.ts` | 跨平台代码执行模式（node、python 等） |

### 5.2 上层调用方（调用本目录的模块）

| 调用方 | 导入内容 | 用途 |
|---|---|---|
| `src/tools/PowerShellTool/powershellSecurity.ts` | `DANGEROUS_SCRIPT_BLOCK_CMDLETS`, `FILEPATH_EXECUTION_CMDLETS`, `MODULE_LOADING_CMDLETS` (dangerousCmdlets.ts); `COMMON_ALIASES`, `deriveSecurityFlags`, `getAllCommands`, `getVariablesByScope`, `hasCommandNamed`, `commandHasArgAbbreviation` (parser.ts) | 20+ 项 AST 安全检查 |
| `src/tools/PowerShellTool/powershellPermissions.ts` | `classifyCommandName`, `deriveSecurityFlags`, `getAllCommandNames`, `getFileRedirections`, `parsePowerShellCommand`, `stripModulePrefix`, `PS_TOKENIZER_DASH_CHARS`, `type ParsedCommandElement`, `type ParsedPowerShellCommand` (parser.ts) | 主权限流：规则匹配、子命令拆分、collect-then-reduce |
| `src/tools/PowerShellTool/readOnlyValidation.ts` | `COMMON_ALIASES`, `deriveSecurityFlags`, `getPipelineSegments`, `isNullRedirectionTarget`, `isPowerShellParameter` (parser.ts) | 只读白名单、argLeaksValue |
| `src/tools/PowerShellTool/pathValidation.ts` | `type ParsedCommandElement`, `type ParsedPowerShellCommand`, `isNullRedirectionTarget`, `isPowerShellParameter` (parser.ts) | 路径提取与校验 |
| `src/tools/PowerShellTool/modeValidation.ts` | `deriveSecurityFlags`, `getPipelineSegments`, `PS_TOKENIZER_DASH_CHARS` (parser.ts); `argLeaksValue`, `isAllowlistedPipelineTail`, `isCwdChangingCmdlet`, `isSafeOutputCommand`, `resolveToCanonical` (readOnlyValidation.ts) | acceptEdits 模式自动放行 |
| `src/tools/PowerShellTool/gitSafety.ts` | `PS_TOKENIZER_DASH_CHARS` (parser.ts) | git 内部路径规范化 |
| `src/components/permissions/PowerShellPermissionRequest/PowerShellPermissionRequest.tsx` | `getCompoundCommandPrefixesStatic` (staticPrefix.ts) | 弹窗可编辑前缀 |

### 5.3 外部进程交互

- **pwsh / powershell**：`parser.ts` 通过 `execa` 启动本地 PowerShell 进程，传递 `-EncodedCommand`。
  - 超时：默认 5,000 ms（可通过环境变量 `CLAUDE_CODE_PWSH_PARSE_TIMEOUT_MS` 覆盖）
  - 重试：1 次
  - 平台差异：Windows 有严格的 argv 长度限制；Unix（Linux/macOS）限制宽松（4,500 bytes）。

---

## 6. 风险、边界与改进建议

### 6.1 已知风险与边界

#### 6.1.1 Windows argv 长度瓶颈导致安全检查降级

- **问题**：`WINDOWS_MAX_COMMAND_LENGTH` 仅约 **1,092 UTF-8 bytes**。超过此长度的命令在 Windows 上会被拒绝解析（`valid: false`），从而跳过所有 AST 级安全检查（script block、subexpression、type literal 等），降级为 generic ask。
- **攻击面**：攻击者可通过在命令中插入大量注释/空白/无意义字符，使长度刚好超过阈值，将本应被 `powershellSecurity.ts` 拒绝的命令（如 `Invoke-Expression`）包装成 "ask" 状态，依赖用户误点允许。
- **缓解**：`powershellPermissions.ts` 在 `!parsed.valid` 分支做了 fallback 的文本级 deny 规则扫描（按 `;|&|\n\r{}()` 分割片段并匹配 prefix deny），以及 `Remove-Item` 的危险路径硬拒绝。但这无法覆盖所有 AST 级安全检测。

#### 6.1.2 外部进程依赖（pwsh 可用性）

- **问题**：若系统未安装 pwsh/powershell，或 pwsh 在 PATH 中但启动超时（如 snap 包在 Linux 上的初始化延迟），解析失败 → 同样降级为 ask。
- **缓解**：`powershellDetection.ts` 在 Linux 上检测到 snap 路径时会回退到 `/opt/microsoft/powershell/7/pwsh` 或 `/usr/bin/pwsh`；`parser.ts` 有 1 次超时重试。

#### 6.1.3 AST 覆盖盲区（历史漏洞已修复，但模式值得警惕）

- **ParamBlockAst**：脚本级 `param()` 曾与 named blocks 并列而非嵌套，导致 `param($x = (Remove-Item /))` 中的 `Remove-Item` 不可见。已在 `PARSE_SCRIPT_BODY` 中专门处理。
- **using module / using assembly / #Requires**：同样位于 ScriptBlockAst 的 sibling 位置，曾被所有 downstream walker 遗漏。现通过 `hasUsingStatements` / `hasScriptRequirements` 显式检测。
- **CommandExpressionAst 上的重定向**：`1 > /tmp/x` 的 `FileRedirectionAst` 附着在 `CommandExpressionAst` 上，而非 `CommandAst`。`transformStatement` 已专门提取并合并到 statement-level redirections。

#### 6.1.4 无单元测试覆盖

- **问题**：在整个代码库中未找到针对 `src/utils/powershell` 的 `*.test.ts` / `*.spec.ts` 文件。该目录逻辑高度安全敏感，且依赖外部 pwsh 进程，缺乏自动化回归测试意味着未来的重构或新增功能容易引入回归漏洞。

#### 6.1.5 前缀提取中的潜在误报/漏报

- **bare-root guard**：`git`（无 subcommand）会被拒绝建议，但 `git.exe` 经过 `stripModulePrefix` 和 PATHEXT 处理后也可能遇到类似问题（不过 `nameType` 门控会先拦截路径型名称）。
- **fig spec 缺失**：对于没有 fig spec 的命令，`buildPrefix` 默认深度为 2。若某 CLI 的第三个词才是有意义的子命令（未在 `DEPTH_RULES` 中注册），则前缀会过宽或过窄。

### 6.2 改进建议

#### 6.2.1 解决 Windows argv 长度限制（高优先级）

**建议**：当命令长度接近或超过 `WINDOWS_MAX_COMMAND_LENGTH` 时，改用 **临时文件 + `-File` 参数** 传递解析脚本，而非 `-EncodedCommand`。

- 优点：彻底解除 32K 命令行限制，避免安全检查降级。
- 注意事项：需确保临时文件在解析后立即删除，并处理好并发场景下的文件命名冲突。

#### 6.2.2 增加单元/集成测试（高优先级）

**建议**：
- 若 CI 环境已安装 pwsh，可添加针对 `parser.ts` 的集成测试，覆盖：
  - 基本 cmdlet 解析（`Get-Process`）
  - 复合命令与控制流（`if`、`foreach`、`&&`）
  - 安全模式检测（script block、subexpression、expandable string、member invocation）
  - ParamBlockAst、using 语句、#Requires
  - 重定向提取（包括 `CommandExpressionAst` 上的重定向）
  - Windows 长度边界与 CJK 字符
- 对 `staticPrefix.ts` 和 `dangerousCmdlets.ts` 添加纯单元测试（无需 pwsh 进程）。

#### 6.2.3 缓存键优化（中优先级）

**建议**：当前缓存键是原始命令字符串。PowerShell 是大小写不敏感的，且空白差异不影响语义。可考虑对缓存键做规范化（如统一小写、压缩连续空白），提高缓存命中率。

#### 6.2.4 解析失败时的安全降级策略再审视（中优先级）

**建议**：当前 `!parsed.valid` 时的 fallback 仅做了 deny 规则扫描和 `Remove-Item` 硬拒绝。可考虑在文本级 fallback 中增加更多轻量级模式匹配：
- 检测 `Invoke-Expression` / `iex` / `Invoke-Command` / `Start-Process` 等明显危险 cmdlet 的文本出现
- 检测 `-EncodedCommand` / `-e` 参数
- 检测 `http://` / `https://` 与 `IEX`/`Invoke-Expression` 的组合（download cradle）

这能在 pwsh 不可用时提供最后一道防线。

#### 6.2.5 文档化 PS1 脚本与 TS 侧的对应关系（低优先级）

**建议**：`PARSE_SCRIPT_BODY` 中的注释因 argv 预算限制而非常精简。可在 `parser.ts` 的 TS 注释中增加一份 "PS1 输出字段 ↔ TS RawType ↔ TS 消费函数" 的对照表，方便后续维护者快速定位。

---

## 7. 附录：文件清单

| 文件 | 行数 | 核心职责 |
|---|---|---|
| `src/utils/powershell/parser.ts` | ~1805 | AST 解析、类型映射、安全标记提取、缓存管理 |
| `src/utils/powershell/staticPrefix.ts` | ~316 | 静态前缀提取、fig-spec 集成、复合命令折叠 |
| `src/utils/powershell/dangerousCmdlets.ts` | ~185 | 危险 cmdlet 集合定义与 `NEVER_SUGGEST` 推导 |
