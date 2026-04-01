# PowerShellTool.tsx 深度研究文档

> 研究范围：以 `src/tools/PowerShellTool/PowerShellTool.tsx` 为核心，覆盖其直接依赖、调用方、权限校验、AST 解析、执行后端、任务背景化与相关配置。不涉及 README/Docs 等文档材料。

---

## 1. 场景与职责

### 1.1 存在场景
`PowerShellTool` 是 Claude Code CLI 的 **Windows 专属 shell 执行工具**，用于在原生 Windows 环境（以及通过 WSL2/Linux/macOS 上可选安装的 PowerShell Core）中执行 PowerShell 命令。它与 `BashTool` 并列构成产品的两大 shell 执行后端：
- **BashTool**：POSIX 环境（Linux/macOS/WSL）的默认 shell。
- **PowerShellTool**：Windows 原生环境的 PowerShell 入口。

### 1.2 核心职责
1. **命令执行**：接收模型生成的 PowerShell 命令，调用本地 `pwsh`/`powershell` 进程执行，并收集 stdout/stderr/exit code。
2. **权限校验**：在命令执行前，通过多层安全机制（AST 解析、命令允许列表、路径校验、模式校验）判断命令是否可被自动允许，或需要用户审批/拒绝。
3. **背景化支持**：支持 `run_in_background` 参数，将长时间运行的命令转为后台 `LocalShellTask`，用户可通过 `TaskOutputTool` 或任务通知获取结果。
4. **进度反馈**：在命令执行期间通过异步生成器周期性产出 `PowerShellProgress`，驱动 UI 的 `ShellProgressMessage` 组件显示实时输出、耗时、行数、字节数。
5. **平台适配**：处理 Windows 特有的路径分隔符、编码（UTF-16 LE vs UTF-8）、进程参数限制（CreateProcess 32K argv 上限）、PowerShell 版本差异（5.1 vs 7+）等问题。

---

## 2. 功能点目的

### 2.1 命令执行与结果映射
- **目的**：让模型能够像使用 Bash 一样使用 PowerShell 完成文件操作、git、npm、系统信息查询等任务。
- **特殊处理**：PowerShell native cmdlets（如 `Select-String`、`Test-Path`）在“无匹配”时仍返回 exit code 0，而外部可执行文件（如 `grep.exe`、`robocopy.exe`）的非零退出码可能仅表示“无匹配”而非失败。为此引入了 `commandSemantics.ts` 进行语义化 exit code 解释，避免误报错误。

### 2.2 权限与沙箱
- **目的**：防止模型通过 PowerShell 执行危险操作（删除系统文件、下载并执行远程代码、修改注册表、创建计划任务等）。
- **多层防御**：
  - 第 1 层：用户配置的精确/前缀/通配符权限规则（deny/ask/allow）。
  - 第 2 层：PowerShell AST 解析后的安全扫描（`powershellSecurity.ts`），检测 `Invoke-Expression`、下载 cradle、`Start-Process -Verb RunAs`、COM 对象、脚本块注入等。
  - 第 3 层：路径级校验（`pathValidation.ts`），确保读写操作落在允许的工作目录内。
  - 第 4 层：模式校验（`modeValidation.ts`），在 `acceptEdits` 模式下仅自动允许安全的文件修改 cmdlet（如 `Set-Content`、`Remove-Item`）。
  - 第 5 层：只读命令自动允许（`readOnlyValidation.ts`），对 `Get-ChildItem`、`Get-Content` 等白名单 cmdlet 在确认无危险参数后自动放行。

### 2.3 后台任务与超时管理
- **目的**：避免长时间命令（如 `npm install`、编译）阻塞对话流。
- **机制**：
  - 用户显式指定 `run_in_background: true` 时直接后台化。
  - 前台命令运行超过 `PROGRESS_THRESHOLD_MS`（2s）后，UI 显示 `BackgroundHint`，提示用户可按 `Ctrl+B` 后台化。
  - 在 Assistant 模式（Kairos）下，主线程的前台阻塞命令超过 `ASSISTANT_BLOCKING_BUDGET_MS`（15s）会自动后台化。
  - 超时发生时，若命令允许自动后台化，则调用 `shellCommand.onTimeout()` 触发后台化逻辑，而非直接 kill。

### 2.4 图像输出支持
- **目的**：与 BashTool 对齐，支持 shell 命令输出图像数据（如通过 PowerShell 生成图表）。
- **机制**：检测 stdout 是否包含图像数据 URL，调用 `resizeShellImageOutput` 进行尺寸/大小压缩，并通过 `buildImageToolResult` 向 Claude 发送图像 content block。

### 2.5 版本感知提示
- **目的**：PowerShell 5.1（Windows PowerShell）与 7+（PowerShell Core）语法差异显著（`&&`/`||` 管道链运算符、三元运算符 `?:`、默认编码等）。
- **机制**：`prompt.ts` 通过 `getPowerShellEdition()` 检测当前可用 PowerShell 版本，在 tool prompt 中给出版本特定的语法指导，降低模型生成不兼容命令的概率。

---

## 3. 具体技术实现

### 3.1 核心数据流（PowerShellTool.call）

```
PowerShellTool.call(input, toolUseContext)
  │
  ├─ 1. Windows 沙箱策略检查（isWindowsSandboxPolicyViolation）
  │     若企业策略强制沙箱但平台为原生 Windows（不支持），直接拒绝。
  │
  ├─ 2. 启动 runPowerShellCommand 异步生成器
  │     ├─ a. 检测 PowerShell 可执行文件（getCachedPowerShellPath）
  │     ├─ b. 调用 exec(command, abortSignal, 'powershell', opts)
  │     │        → 通过 createPowerShellProvider 构建带 CWD 跟踪的 PS 命令
  │     │        → spawn 子进程，wrapSpawn 返回 ShellCommand
  │     ├─ c. 设置超时后台化（onTimeout）
  │     ├─ d. 设置 Assistant 模式自动后台化定时器（15s）
  │     └─ e. 进入 progress 轮询循环（Promise.race 结果/定时/进度信号）
  │            产出 progress 事件；处理用户中断（Ctrl+B / 新消息提交）
  │
  ├─ 3. 收集生成器最终返回值（ExecResult）
  │
  ├─ 4. 结果后处理
  │     ├─ git 操作埋点（trackGitOperations）
  │     ├─ CWD 越界恢复（resetCwdIfOutsideProject）
  │     ├─ 提取并剥离 Claude Code hints（extractClaudeCodeHints）
  │     ├─ exit code 语义解释（interpretCommandResult）
  │     ├─ preSpawnError 直接抛错
  │     ├─ 非中断错误抛 ShellError
  │     ├─ 大输出持久化（>64MB 截断后硬链接到 tool-results 目录）
  │     └─ 图像输出检测与压缩
  │
  └─ 5. 返回 OutputSchema 结构给模型
```

### 3.2 PowerShell 进程构建与执行协议

#### 3.2.1 可执行文件发现
- **文件**：`src/utils/shell/powershellDetection.ts`
- **逻辑**：
  1. 优先查找 `pwsh`（PowerShell Core 7+）。
  2. 在 Linux 上若 PATH 指向 snap 启动器（`/snap/...`），会探测 `/opt/microsoft/powershell/7/pwsh` 或 `/usr/bin/pwsh` 以绕过 snap 子进程挂起问题。
  3. 回退到 `powershell`（Windows PowerShell 5.1）。
  4. 结果缓存于模块级变量 `cachedPowerShellPath`。

#### 3.2.2 命令字符串构建
- **文件**：`src/utils/shell/powershellProvider.ts`
- **关键函数**：`createPowerShellProvider.buildExecCommand`
- **构建逻辑**：
  1. 将用户命令与 CWD 跟踪脚本拼接：
     ```powershell
     <user-command>
     ; $_ec = if ($null -ne $LASTEXITCODE) { $LASTEXITCODE } elseif ($?) { 0 } else { 1 }
     ; (Get-Location).Path | Out-File -FilePath '<cwdFile>' -Encoding utf8 -NoNewline
     ; exit $_ec
     ```
  2. **沙箱路径**：当启用沙箱时，provider 返回的 `commandString` 是 `pwsh -NoProfile -NonInteractive -EncodedCommand <base64>`，且外层使用 `/bin/sh -c` 包裹。这是为了绕过沙箱运行时的 `shellquote.quote()` 层对 `'` 和 `!` 的破坏（base64 字符集安全）。
  3. **非沙箱路径**：直接返回 PS 命令字符串，由 `getSpawnArgs` 添加 `-NoProfile -NonInteractive -Command` 参数。

#### 3.2.3 exec 中的 spawn 与沙箱适配
- **文件**：`src/utils/Shell.ts`
- **关键逻辑**：
  - `isSandboxedPowerShell` 判断为真时，`spawnBinary` 和 `sandboxBinShell` 均使用 `/bin/sh`，而真正的 `pwsh` 调用被编码在 `commandString` 内部。
  - 子进程 stdout/stderr 在文件模式下重定向到同一文件 fd（Windows 用 `'w'` 模式避免 MSYS2/Cygwin 的 FILE_WRITE_DATA 探测问题；POSIX 用 `O_APPEND | O_CREAT | O_WRONLY | O_NOFOLLOW`）。
  - 命令完成后同步读取 `cwdFilePath` 更新全局 CWD 状态。

### 3.3 AST 解析协议（安全校验的基石）

#### 3.3.1 解析器架构
- **文件**：`src/utils/powershell/parser.ts`
- **核心设计**：由于 TypeScript/Node 无法原生解析 PowerShell AST，代码通过 **spawn 本地 pwsh** 运行一段内嵌的 PowerShell 脚本（`PARSE_SCRIPT_BODY`），利用 .NET 的 `System.Management.Automation.Language.Parser::ParseInput` 进行 AST 遍历，最终输出 JSON。
- **输入传递**：用户命令先经 UTF-8 Base64 编码，注入到 `$EncodedCommand` 变量中，PS 脚本再解码并解析。这避免了命令注入到 here-string 或引号中。
- **输出转换**：`transformRawOutput` 将 PS JSON 映射为 `ParsedPowerShellCommand` TypeScript 结构。

#### 3.3.2 解析脚本的安全覆盖
PS1 脚本在 AST 遍历中覆盖了以下常被攻击者利用的隐蔽位置：
- **ParamBlockAst**：顶层 `param()` 的默认值表达式和属性参数（如 `[ValidateScript({...})]`）会被 `FindAll` 提取，防止 `param($x = (Remove-Item /)); Get-Process` 这类绕过。
- **Using 语句 / #Requires**：`hasUsingStatements` 和 `hasScriptRequirements` 标记外部模块/程序集加载。
- **CommandExpressionAst 重定向**：`1 > /tmp/evil` 这类非 `CommandAst` 的重定向会被 `FindAll(FileRedirectionAst)` 捕获并合并到语句级 redirections。
- **嵌套命令**：`if`/`for`/`foreach`/`while`/`switch`/`try`/`trap`/`&&`/`||` 块体内的所有 `CommandAst` 通过 `FindAll` 提取为 `nestedCommands`。

#### 3.3.3 命令长度限制（Windows CreateProcess 32K）
- **计算逻辑**：`WINDOWS_MAX_COMMAND_LENGTH` 根据 `PARSE_SCRIPT_BODY` 长度动态计算（约 ~1,092 UTF-8 字节）。
- **安全原因**：命令需经两层 Base64（内层 UTF-8→Base64，外层 UTF-16LE→Base64），若超过 Windows 的 32,767 字符 argv 上限，`CreateProcess` 会静默失败，导致 `valid=false`，进而使 deny 规则降级为 ask。因此使用 `Buffer.byteLength` 而非 `.length` 来防止多字节字符（如 CJK）绕过限制。

### 3.4 权限校验的六层架构

权限校验入口为 `powershellToolHasPermission`（`src/tools/PowerShellTool/powershellPermissions.ts`），其内部采用 **Collect-then-Reduce** 模式，将所有检查的结果推入 `decisions[]` 数组，最后按 `deny > ask > allow > passthrough` 优先级统一归约，防止早期 `ask` 遮蔽后期 `deny` 的漏洞类。

#### 3.4.1 规则匹配（Step 1-2）
- **精确匹配**：`powershellToolCheckExactMatchPermission`
- **前缀/通配符匹配**：`filterRulesByContentsMatchingInput`
- **大小写不敏感**：所有比较均经 `.toLowerCase()` 处理。
- **别名规范化**：`resolveToCanonical` 利用 `COMMON_ALIASES` 将 `rm`→`remove-item`、`iex`→`invoke-expression` 等，确保 deny 规则能拦截别名形式。
- **模块前缀处理**：`stripModulePrefix` 会去掉 `Microsoft.PowerShell.Management\Get-ChildItem` 的模块前缀，但 **allow 规则不会剥离**（防止 allow 规则过度匹配）。

#### 3.4.2 解析失败回退（Step 2b fallback）
若 `parsed.valid === false`（如 pwsh 不可用、命令过长、超时），不会直接放行，而是：
1. 对命令按 `;|&\n\r{}()` 分片，逐个进行前缀 deny 规则匹配。
2. 对 `Remove-Item` 的位置参数进行 `isDangerousRemovalRawPath` 硬拒绝（保护 `/`、`~`、`/etc`、`/usr` 等）。
3. 规范化赋值前缀（`$x = iex`）和调用运算符（`&` / `.`）后再匹配。

#### 3.4.3 AST 安全扫描（Step 3+）
- **文件**：`src/tools/PowerShellTool/powershellSecurity.ts`
- **检测项**（均返回 ask）：
  - `Invoke-Expression` / `iex`
  - 动态命令名（name element type 非 `StringConstant`）
  - 编码命令参数（`-EncodedCommand`）
  - 嵌套 PowerShell 进程调用
  - 下载 cradle（`IWR | IEX`）
  - `Add-Type`（编译 .NET 代码）
  - `New-Object -ComObject`
  - `Start-Process -Verb RunAs`（UAC 提权）
  - `ForEach-Object -MemberName`（方法名字符串调用）
  - 脚本块注入（仅允许 `Where-Object`、`Sort-Object`、`Select-Object` 等安全消费脚本块）
  - 子表达式 `$()`、可展开字符串 `"...$()..."`、splatting `@var`、stop-parsing `--%`、成员调用 `.Method()` / `::Method()`
  - 类型字面量超出 ConstrainedLanguage 白名单（`clmTypes.ts`）
  - `Invoke-Item`（ShellExecute）
  - 计划任务持久化（`Register-ScheduledTask`、`schtasks /create`）
  - 环境变量修改（`Set-Item env:`、赋值结合 `env:` 变量）
  - 模块加载（`Import-Module`、`Install-Module`）
  - 别名/变量运行时状态篡改（`Set-Alias`、`Set-Variable`）

#### 3.4.4 路径校验（Step 4+）
- **文件**：`src/tools/PowerShellTool/pathValidation.ts`
- **Cmdlet 路径配置**：`CMDLET_PATH_CONFIG` 为每个涉及文件系统的 cmdlet 定义了：
  - `operationType`: `read` | `write` | `create`
  - `pathParams`: 哪些参数接受文件路径（如 `-Path`、`-LiteralPath`、`-OutFile`）
  - `knownSwitches`: 已知开关参数（不消耗后续 token 作为值）
  - `knownValueParams`: 已知非路径值参数（如 `-Encoding`、`-Method`）
  - `leafOnlyPathParams`: 仅接受简单文件名的参数（如 `New-Item -Name`）
  - `positionalSkip`: 跳过前 N 个位置参数（如 `Invoke-WebRequest` 的位置 0 是 URI 而非路径）
  - `optionalWrite`: 无路径参数时不写磁盘（如 bare `iwr`）
- **提取逻辑**：`extractPathsFromCommand` 遍历 `ParsedCommandElement.args`，利用 `elementTypes` 区分参数与位置参数，结合 cmdlet 配置提取所有路径参数值，再经 `validatePath` 解析并校验是否落在允许目录内。
- **危险删除硬拒绝**：`isDangerousRemovalRawPath` 在解析失败回退路径和正常路径校验中均会触发，保护系统根目录、用户主目录等。

#### 3.4.5 Git 安全（Step 4.7）
- **文件**：`src/tools/PowerShellTool/gitSafety.ts`
- **目的**：防止通过 PowerShell 在 cwd 中创建 bare repo 结构（`HEAD`/`objects`/`refs`/`hooks`）后调用 `git`，导致 git 执行恶意 hook。
- **实现**：
  - `isGitInternalPathPS`：检测参数是否解析为 cwd 内的 git 内部路径（含 `../<cwd-basename>` 重入解析）。
  - `isDotGitPathPS`：检测 `.git/` 子目录路径。
  - 在 `powershellPermissions.ts` 中，若命令包含 `GIT_SAFETY_WRITE_CMDLETS` 且任一参数命中 git 内部路径，则 deny；若包含 archive 解压工具（`tar`、`7z`、`Expand-Archive`）则 ask（因为无法静态检查压缩包内容）。

#### 3.4.6 模式校验（acceptEdits）
- **文件**：`src/tools/PowerShellTool/modeValidation.ts`
- **逻辑**：
  - 仅在 `toolPermissionContext.mode === 'acceptEdits'` 时生效。
  - 只允许 `Set-Content`、`Add-Content`、`Remove-Item`、`Clear-Content` 及其别名自动通过。
  - 拒绝含子表达式/脚本块/成员调用/splatting/赋值/可展开字符串的命令。
  - **复合命令 CWD 脱同步防护**：若复合命令中同时存在 `Set-Location`/`Push-Location`/`Pop-Location` 和写操作，拒绝自动允许（因为路径校验基于进程 CWD，而 PowerShell 在运行时可能已改变 CWD）。
  - **符号链接创建防护**：若复合命令包含 `New-Item -ItemType SymbolicLink/Junction/HardLink`，拒绝自动允许（链接目标在验证时还不存在，导致路径解析差异）。

#### 3.4.7 只读自动允许（readOnlyValidation）
- **文件**：`src/tools/PowerShellTool/readOnlyValidation.ts`
- **逻辑**：
  - 维护 `CMDLET_ALLOWLIST`（约 60+ 个 cmdlet 及 git/gh/docker/dotnet 等外部命令），每个条目声明 `safeFlags`、`allowAllFlags`、`regex` 和 `additionalCommandIsDangerousCallback`。
  - 通过 `isAllowlistedCommand` 进行参数级白名单校验：
    - `elementTypes` 必须是 `StringConstant` 或 `Parameter`（拒绝变量 `$env:X`、Hashtable `@{}`、ScriptBlock `{}`、ParenExpression `()` 等）。
    - 对 `Parameter` 进一步检查 `children` 或字符串考古（colon-bound 值中是否含 `$`、`(`、`@{`、`[`）。
    - 对 git/gh/docker 调用共享的 `readOnlyCommandValidation.ts` 配置进行子命令和 flag 校验。
    - 对 `Write-Output`、`Write-Host`、`Start-Sleep`、`Format-*`、`Select-Object` 等使用 `argLeaksValue` 防止参数泄露环境变量。
  - 管道尾部的安全输出 cmdlet（`Out-Null` 等）可跳过审批。

### 3.5 后台化与任务系统

#### 3.5.1 前台→后台状态转换
- **文件**：`src/tasks/LocalShellTask/LocalShellTask.tsx`
- **关键函数**：
  - `registerForeground`：命令运行超过 2s 时注册前台任务，返回 `taskId`。
  - `backgroundExistingForegroundTask`：超时或用户中断时，将已注册的前台任务原地转为后台，避免重复注册和 SDK 事件重复发射。
  - `spawnShellTask`：显式后台化（`run_in_background: true`）时直接创建后台任务。
- **ShellCommand 后台化**：`ShellCommandImpl.background(taskId)` 将状态设为 `'backgrounded'`，清理超时监听器，并启动文件大小看门狗（防止后台任务写爆磁盘）。

#### 3.5.2 进度与中断处理
- `runPowerShellCommand` 中的 `while(true)` 循环通过 `Promise.race` 同时监听：
  1. `resultPromise`（命令完成）
  2. `setTimeout`（下一次进度报告，默认 1s 间隔）
  3. `progressSignal`（后台化完成时立即唤醒，避免等待 setTimeout 的 1s 延迟）
- **用户中断**：当 `abortController.signal.reason === 'interrupt'`（用户提交新消息）时，若后台任务未禁用，则调用 `startBackgrounding` 将任务转为后台；否则直接 `shellCommand.kill()`。
- **Ctrl+B**：`backgroundAll` 遍历所有前台 `LocalShellTask` 和 `LocalAgentTask`，统一后台化。

### 3.6 UI 渲染

- **文件**：`src/tools/PowerShellTool/UI.tsx`
- **组件**：
  - `renderToolUseMessage`：显示命令文本，过长时截断到 2 行/160 字符。
  - `renderToolUseProgressMessage`：使用 `ShellProgressMessage` 显示实时输出、耗时、行数、字节数。
  - `renderToolResultMessage`：显示最终 stdout/stderr，处理图像标记、背景任务提示、`returnCodeInterpretation`、空输出占位。
  - `renderToolUseErrorMessage`：回退到 `FallbackToolUseErrorMessage`。
- **背景提示**：`BackgroundHint` 组件从 `../BashTool/UI.js` 复用，提示用户可按 `Ctrl+B` 后台化命令。

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件
| 文件 | 行数 | 职责 |
|------|------|------|
| `src/tools/PowerShellTool/PowerShellTool.tsx` | ~662 | Tool 定义、命令执行编排、结果后处理、生成器循环 |
| `src/tools/PowerShellTool/powershellPermissions.ts` | ~1000+ | 主权限校验入口、规则匹配、collect-then-reduce 决策 |
| `src/tools/PowerShellTool/powershellSecurity.ts` | ~1000+ | AST 安全扫描（20+ 种攻击向量检测） |
| `src/tools/PowerShellTool/readOnlyValidation.ts` | ~1823 | 只读 cmdlet 白名单、参数级安全校验 |
| `src/tools/PowerShellTool/pathValidation.ts` | ~1000+ | 路径提取、目录允许校验、危险删除硬拒绝 |
| `src/tools/PowerShellTool/modeValidation.ts` | ~404 | acceptEdits 模式自动允许、复合命令 CWD/链接防护 |
| `src/tools/PowerShellTool/gitSafety.ts` | ~176 | git bare repo / hook 攻击防护 |
| `src/tools/PowerShellTool/commandSemantics.ts` | ~142 | 外部可执行文件 exit code 语义解释 |
| `src/tools/PowerShellTool/UI.tsx` | ~131 | React 组件渲染 |
| `src/tools/PowerShellTool/prompt.ts` | ~145 | Tool prompt 构建、版本感知语法指导 |
| `src/tools/PowerShellTool/toolName.ts` | ~2 | 常量 `'PowerShell'` |

### 4.2 依赖文件
| 文件 | 职责 |
|------|------|
| `src/utils/powershell/parser.ts` | PowerShell AST 解析器（spawn pwsh + JSON 转换） |
| `src/utils/powershell/dangerousCmdlets.ts` | 危险 cmdlet 集合（DANGEROUS_SCRIPT_BLOCK_CMDLETS 等） |
| `src/utils/powershell/staticPrefix.ts` | 静态前缀相关辅助（未在本次详读，但被 parser 引用） |
| `src/utils/shell/powershellDetection.ts` | pwsh/powershell 可执行文件发现与缓存 |
| `src/utils/shell/powershellProvider.ts` | PowerShell 进程参数构建、CWD 跟踪、沙箱适配 |
| `src/utils/shell/shellToolUtils.ts` | `isPowerShellToolEnabled()` 平台/用户类型开关 |
| `src/utils/Shell.ts` | 通用 shell 执行（spawn、沙箱包装、CWD 恢复） |
| `src/utils/ShellCommand.ts` | `ShellCommandImpl`（后台化、kill、超时、结果承诺） |
| `src/tasks/LocalShellTask/LocalShellTask.tsx` | 后台任务注册、前台任务转后台、stall 看门狗、通知入队 |
| `src/tasks/LocalShellTask/killShellTasks.ts` | 任务 kill 实现 |
| `src/utils/task/TaskOutput.ts` | stdout/stderr 收集、文件轮询、进度回调 |
| `src/utils/toolResultStorage.ts` | 大输出持久化、图像结果构建 |
| `src/utils/permissions/shellRuleMatching.ts` | 共享的权限规则解析与通配符匹配 |
| `src/utils/permissions/filesystem.ts` | 工作目录允许校验、内部路径校验 |
| `src/utils/permissions/pathValidation.ts` | `isDangerousRemovalPath` 等共享路径危险判定 |
| `src/utils/shell/readOnlyCommandValidation.ts` | git/gh/docker 外部命令只读配置 |

### 4.3 调用方文件
| 文件 | 调用方式 | 说明 |
|------|----------|------|
| `src/tools.ts` | `getPowerShellTool()` lazy require | 工具列表组装，受 `isPowerShellToolEnabled()` 控制 |
| `src/utils/processUserInput/processBashCommand.tsx` | `PowerShellTool.call({command, dangerouslyDisableSandbox:true}, ...)` | 用户输入 `!cmd` 的 shell 路由 |
| `src/utils/promptShellExecution.ts` | `shellTool.call({command}, context)` | Skill Markdown 中的 `!`command`` / ```!``` 代码块执行 |
| `src/components/permissions/PowerShellPermissionRequest/PowerShellPermissionRequest.tsx` | UI 组件 | 权限请求弹窗（未详读，但属于调用链下游） |

### 4.4 关键代码行引用
- **Windows 沙箱策略拒绝**：`PowerShellTool.tsx:220-222`、`PowerShellTool.tsx:444-446`
- **生成器入口**：`PowerShellTool.tsx:663-1000`（`runPowerShellCommand`）
- **进度阈值与自动后台化**：`PowerShellTool.tsx:159-162`、`PowerShellTool.tsx:833-840`
- **AST 解析脚本体**：`src/utils/powershell/parser.ts:315-568`（`PARSE_SCRIPT_BODY`）
- **Windows argv 长度计算**：`src/utils/powershell/parser.ts:611-641`（`WINDOWS_MAX_COMMAND_LENGTH`）
- **Collect-then-Reduce 决策归约**：`src/tools/PowerShellTool/powershellPermissions.ts:876-930`
- **解析失败回退 deny 扫描**：`src/tools/PowerShellTool/powershellPermissions.ts:764-874`
- **git 安全写入检测**：`src/tools/PowerShellTool/powershellPermissions.ts:70-112`（`GIT_SAFETY_WRITE_CMDLETS` / `GIT_SAFETY_ARCHIVE_EXTRACTORS`）
- **argLeaksValue 实现**：`src/tools/PowerShellTool/readOnlyValidation.ts:76-115`
- **isAllowlistedCommand 参数白名单**：`src/tools/PowerShellTool/readOnlyValidation.ts:1310-1516`
- **PowerShell 命令构建（含 CWD 跟踪）**：`src/utils/shell/powershellProvider.ts:35-97`
- **沙箱 PowerShell 的 /bin/sh 包装**：`src/utils/Shell.ts:246-278`

---

## 5. 依赖与外部交互

### 5.1 运行时依赖
1. **本地 PowerShell 可执行文件**：`pwsh` 或 `powershell` 必须在 PATH 中可用。若不可用，所有命令执行前会优雅返回 `"PowerShell is not available on this system."`（`PowerShellTool.tsx:718-727`）。
2. **Node.js/Bun 子进程 API**：`child_process.spawn`、文件描述符重定向、`fs/promises`。
3. **tree-kill**：用于终止子进程树（`ShellCommand.ts`）。
4. **execa**：仅用于 AST 解析脚本的 spawn（`parser.ts`）。

### 5.2 内部模块交互
- **与 BashTool 的共享**：大量借用 BashTool 的成熟模式：
  - `../BashTool/UI.js` 中的 `BackgroundHint`
  - `../BashTool/utils.js` 中的 `buildImageToolResult`、`resetCwdIfOutsideProject`、`resizeShellImageOutput`
  - `../BashTool/shouldUseSandbox.js` 中的沙箱判定
  - `../shared/gitOperationTracking.js` 中的 git 操作埋点
- **与权限系统的交互**：通过 `ToolPermissionContext` 读取用户配置的 deny/ask/allow 规则，并通过 `PermissionResult` 返回决策。
- **与任务系统的交互**：通过 `LocalShellTask` 注册后台任务，通过 `TaskOutput` 进行输出文件持久化与进度轮询。
- **与分析系统的交互**：通过 `logEvent` 上报命令类型、输出长度、退出码等遥测数据。

### 5.3 环境变量开关
| 变量 | 作用 |
|------|------|
| `CLAUDE_CODE_USE_POWERSHELL_TOOL` | 显式开启/关闭 PowerShellTool（Ant 用户默认开启，外部用户默认关闭） |
| `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS` | 禁用后台任务功能（从 schema 中移除 `run_in_background`） |
| `CLAUDE_CODE_PWSH_PARSE_TIMEOUT_MS` | 覆盖 PowerShell AST 解析超时（默认 5s） |
| `CLAUDE_CODE_SHELL` / `SHELL` | 仅影响 BashTool，不影响 PowerShellTool |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险与边界

#### 6.1.1 解析器可用性降级风险
- **问题**：当 pwsh 未安装、命令超过 `WINDOWS_MAX_COMMAND_LENGTH`、或 CI 负载导致解析超时时，`parsed.valid === false`。此时系统进入“解析失败回退”路径，仅能做基于字符串分片和规则匹配的 **最佳 effort** 校验。
- **影响**：复杂的嵌套命令或经过混淆的攻击可能绕过 AST 安全扫描，导致 deny 规则降级为 ask（虽然 ask 仍需要用户确认，但降低了自动拦截的确定性）。
- **缓解**：回退路径中仍保留了 `Remove-Item` 的危险删除硬拒绝和 deny 规则前缀匹配，且 ask 行为本身不会自动执行。

#### 6.1.2 Windows 原生平台无沙箱支持
- **问题**：`bwrap` 和 `sandbox-exec` 均为 POSIX 专属，Windows 原生不支持沙箱。
- **影响**：若企业策略强制 `sandbox.enabled` 且 `!areUnsandboxedCommandsAllowed()`，PowerShellTool 会直接拒绝所有命令（`WINDOWS_SANDBOX_POLICY_REFUSAL`）。这在某些企业环境中可能导致功能完全不可用。
- **缓解**：明确的错误提示，避免静默绕过策略。

#### 6.1.3 CWD 脱同步与路径校验 TOCTOU
- **问题**：`pathValidation.ts` 中的路径解析基于 **当前进程 CWD**。若命令中包含 `Set-Location` 或 `New-PSDrive`，后续相对路径在 PowerShell 运行时解析结果与校验时不同。
- **影响**：`modeValidation.ts` 和 `readOnlyValidation.ts` 均已加入复合命令 CWD 变更检测，但单一命令内部的参数交叉引用（如 `New-Item -Path /allowed -Name ../evil`）仍存在校验偏差（注释中已明确标记为已知降级）。

#### 6.1.4 外部可执行文件参数注入
- **问题**：PowerShell 可以调用任意外部 `.exe`（如 `git.exe`、`7z.exe`）。这些程序的参数语法不在 PowerShell AST 中暴露，属于“不透明字符串”。
- **影响**：`commandSemantics.ts` 仅对 `grep`、`rg`、`findstr`、`robocopy` 做了 exit code 语义解释；其他外部程序的参数注入风险依赖于 git/gh/docker 的共享只读配置，无法覆盖所有 Windows 原生工具。

#### 6.1.5 图像解析失败的信息泄露
- **问题**：`resizeShellImageOutput` 若解析失败会返回 `null`，此时代码将 `isImage` 设为 `false`（`PowerShellTool.tsx:633`）。
- **影响**：虽然不会发送损坏的图像块，但 stdout 中仍可能包含图像数据 URL 的文本形式，被当作普通文本发给模型，可能浪费 token。

### 6.2 改进建议

#### 6.2.1 解析失败回退增强
- **建议**：在解析失败路径中引入更激进的 **字符串级安全扫描**（如正则检测 `Invoke-Expression`、`iex`、`Start-Process`、`-EncodedCommand`、`-e ` 等），即使无法做 AST 分析，也能提高危险命令的拦截率。
- **优先级**：中

#### 6.2.2 引入基于文件的解析器替代方案
- **建议**：对于超过 Windows argv 限制的大命令，当前直接拒绝解析。可改为将命令写入临时 `.ps1` 文件，通过 `pwsh -File` 执行解析脚本（而非 `-EncodedCommand`），从而绕过 argv 长度限制。
- **优先级**：低（注释中已提到该方向，但实际触发场景较少）

#### 6.2.3 统一 BashTool 与 PowerShellTool 的进度/后台化抽象
- **建议**：`runPowerShellCommand` 的生成器循环与 `BashTool.tsx` 中的对应逻辑高度重复（进度轮询、中断后台化、race 条件修复、大输出持久化）。可将公共逻辑提取到 `src/utils/shell/` 下的共享生成器或高阶函数中，减少双端维护成本。
- **优先级**：中

#### 6.2.4 增强 Windows 沙箱替代方案
- **建议**：调研 Windows 上的进程隔离技术（如 Windows Sandbox、AppContainer、Job Object 限制）作为 `bwrap` 的替代，以在企业策略场景下恢复功能。
- **优先级**：低（涉及较大架构变更）

#### 6.2.5 命令执行前的预检（Pre-flight）统一
- **建议**：当前 `PowerShellTool` 的 pre-flight（pwsh 未找到、spawn 失败）返回 `code: 0` 并附带 stderr，以便 `call()` 优雅展示。这种 sentinel 模式（`isPreFlightSentinel`）与 `BashTool` 的 `createFailedCommand(code: 1)` 不一致。建议统一 pre-flight 错误编码策略，避免埋点跳过逻辑（`PowerShellTool.tsx:502-505`）成为长期技术债。
- **优先级**：低

#### 6.2.6 增加单元/集成测试覆盖
- **现状**：项目中未找到针对 `PowerShellTool` 或其权限校验模块的 `.test.ts` 文件。
- **建议**：
  1. 为 `parser.ts` 的 `transformCommandAst`、`deriveSecurityFlags`、`getPipelineSegments` 等纯函数添加单元测试。
  2. 为 `readOnlyValidation.ts` 的 `isAllowlistedCommand` 和 `argLeaksValue` 添加参数级边界测试。
  3. 为 `powershellPermissions.ts` 的 `filterRulesByContentsMatchingInput` 添加规则匹配测试（覆盖别名、模块前缀、Unicode dash）。
  4. 在 CI 中增加 Windows runner 的集成测试，验证 `PowerShellTool.call()` 对真实 `pwsh` 进程的调用链。
- **优先级**：高

---

*文档生成时间：2026-04-01*
*研究执行器：kimi (model=k2p5)*
