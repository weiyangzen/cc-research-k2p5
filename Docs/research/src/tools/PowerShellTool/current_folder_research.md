# PowerShellTool 深度研究文档

## 1. 场景与职责

### 1.1 定位与目标

PowerShellTool 是 Claude Code CLI 的 Windows 平台专用 Shell 执行工具，与 BashTool 形成平台互补：
- **BashTool**: Unix/Linux/macOS 平台的主力 Shell 工具
- **PowerShellTool**: Windows 平台的专用 PowerShell 执行工具

### 1.2 核心职责

1. **命令执行**: 在 Windows 系统上执行 PowerShell 命令（pwsh/powershell）
2. **权限管控**: 基于 AST 解析的细粒度权限控制，防止恶意代码执行
3. **安全隔离**: 支持沙箱模式（Linux/macOS/WSL2 上通过 bwrap/sandbox-exec）
4. **后台任务**: 支持长时间运行命令的后台化（run_in_background）
5. **路径验证**: 确保文件操作仅在允许的目录范围内

### 1.3 启用条件

工具仅在以下条件下启用（`isPowerShellToolEnabled()` in `src/utils/shell/shellToolUtils.ts`）：
- 平台必须是 Windows (`getPlatform() === 'windows'`)
- Ant 内部用户：默认开启，可通过 `CLAUDE_CODE_USE_POWERSHELL_TOOL=0` 关闭
- 外部用户：默认关闭，需通过 `CLAUDE_CODE_USE_POWERSHELL_TOOL=1` 开启

---

## 2. 功能点目的

### 2.1 主要功能模块

| 模块 | 文件 | 目的 |
|------|------|------|
| 核心执行 | `PowerShellTool.tsx` | 命令执行、进度跟踪、后台任务管理 |
| UI 渲染 | `UI.tsx` | 工具使用消息、进度、结果、错误渲染 |
| 权限控制 | `powershellPermissions.ts` | 主权限检查入口，协调各验证层 |
| 安全分析 | `powershellSecurity.ts` | AST 级别的安全模式检测 |
| 路径验证 | `pathValidation.ts` | 文件路径提取与访问控制验证 |
| 只读验证 | `readOnlyValidation.ts` | 只读命令白名单与参数验证 |
| 模式验证 | `modeValidation.ts` | acceptEdits 模式下的自动授权 |
| 破坏性警告 | `destructiveCommandWarning.ts` | 危险操作（如递归删除）的警告提示 |
| Git 安全 | `gitSafety.ts` | Git 内部路径攻击防护 |
| CLM 类型 | `clmTypes.ts` | PowerShell 约束语言模式允许的类型列表 |

### 2.2 安全机制分层

```
Layer 1: 输入验证 (validateInput)
  - Windows 沙箱策略检查
  - Start-Sleep 阻塞模式检测

Layer 2: 权限规则匹配 (powershellPermissions.ts)
  - 精确匹配 deny/ask/allow 规则
  - 前缀匹配规则

Layer 3: 安全分析 (powershellSecurity.ts)
  - Invoke-Expression 检测
  - 编码命令检测
  - 下载 cradle 检测
  - 脚本块注入检测
  - 子表达式检测
  - 类型字面量检查（CLM）

Layer 4: 路径验证 (pathValidation.ts)
  - 文件路径提取
  - 目录遍历防护
  - UNC 路径阻止
  - Provider 路径阻止

Layer 5: 只读验证 (readOnlyValidation.ts)
  - 命令白名单
  - 参数验证
  - 管道尾部验证

Layer 6: 模式特定验证 (modeValidation.ts)
  - acceptEdits 模式自动授权
```

---

## 3. 具体技术实现

### 3.1 核心执行流程

**入口**: `PowerShellTool.call()` in `PowerShellTool.tsx:437`

```typescript
async call(input, toolUseContext, _canUseTool, _parentMessage, onProgress)
```

**执行流程**:
1. Windows 沙箱策略违规检查
2. 调用 `runPowerShellCommand()` 生成器函数
3. 通过 `exec()` 执行 PowerShell 命令
4. 进度轮询与结果收集
5. 结果处理（图像、大输出、Git 操作跟踪）

**关键代码路径**:
```
PowerShellTool.call()
  → runPowerShellCommand() [生成器]
    → getCachedPowerShellPath() [检测 pwsh/powershell]
    → exec() [Shell.ts]
      → spawnShellTask() [后台任务]
    → TaskOutput.startPolling() [进度轮询]
    → 结果处理与返回
```

### 3.2 AST 解析架构

PowerShell 命令通过外部 PowerShell 进程解析为 JSON AST：

**解析入口**: `parsePowerShellCommand()` in `src/utils/powershell/parser.ts`

**AST 节点类型**:
```typescript
// Pipeline 元素类型
PipelineElementType = 'CommandAst' | 'CommandExpressionAst' | 'ParenExpressionAst'

// 命令元素类型
CommandElementType = 'ScriptBlock' | 'SubExpression' | 'ExpandableString' | 
                     'MemberInvocation' | 'Variable' | 'StringConstant' | 
                     'Parameter' | 'Other'

// 语句类型
StatementType = 'PipelineAst' | 'PipelineChainAst' | 'AssignmentStatementAst' | 
                'IfStatementAst' | 'ForStatementAst' | ...
```

**解析结果结构** (`ParsedPowerShellCommand`):
```typescript
{
  valid: boolean,           // 解析是否成功
  errors: ParseError[],     // 解析错误
  statements: ParsedStatement[],  // 语句列表
  variables: ParsedVariable[],    // 变量引用
  hasStopParsing: boolean,  // 是否包含 --%
  typeLiterals?: string[],  // .NET 类型字面量
  hasUsingStatements?: boolean,   // using module/assembly
  hasScriptRequirements?: boolean // #Requires 指令
}
```

### 3.3 权限检查核心逻辑

**主入口**: `powershellToolHasPermission()` in `powershellPermissions.ts:639`

**决策收集-归约模式**:
```typescript
const decisions: PermissionResult[] = []

// 各层检查将结果推入 decisions
decisions.push(preParseAskDecision)      // 预解析 ask
decisions.push(safetyResult)             // 安全分析
decisions.push(...providerPathDecisions) // Provider 路径
decisions.push(...subCommandDecisions)   // 子命令规则
decisions.push(pathResult)               // 路径约束
// ... 更多检查

// 归约: deny > ask > allow > passthrough
const denied = decisions.find(d => d.behavior === 'deny')
if (denied) return denied
const ask = decisions.find(d => d.behavior === 'ask')
if (ask) return ask
const allow = decisions.find(d => d.behavior === 'allow')
if (allow) return allow
```

### 3.4 路径验证实现

**路径提取**: `extractPathsFromCommand()` in `pathValidation.ts:1304`

**Cmdlet 路径配置** (`CMDLET_PATH_CONFIG`):
每个 cmdlet 声明：
- `operationType`: 'read' | 'write' | 'create'
- `pathParams`: 接受文件路径的参数名（如 `-Path`, `-LiteralPath`）
- `knownSwitches`: 已知开关参数（不消耗值）
- `knownValueParams`: 已知值参数（非路径）
- `leafOnlyPathParams`: 仅接受叶子文件名的参数
- `positionalSkip`: 跳过的位置参数数量

**路径安全检查** (`validatePath()`):
1. 反引号转义检测
2. Provider 路径检测 (`::`)
3. UNC 路径检测 (`\\`, `//`)
4. 变量扩展检测 (`$`, `%`)
5. 非文件系统 Provider 检测 (`env:`, `HKLM:` 等)
6. Glob 模式处理
7. 目录遍历防护

### 3.5 只读命令验证

**白名单结构** (`CMDLET_ALLOWLIST` in `readOnlyValidation.ts:129`):
```typescript
{
  'get-childitem': {
    safeFlags: ['-Path', '-LiteralPath', '-Filter', ...]
  },
  'write-output': {
    safeFlags: ['-InputObject', '-NoEnumerate'],
    additionalCommandIsDangerousCallback: argLeaksValue
  }
}
```

**参数泄漏检查** (`argLeaksValue()`):
- 检查 `elementTypes` 是否为 `StringConstant` 或 `Parameter`
- 拒绝 `Variable`, `Other`, `SubExpression`, `ScriptBlock` 等类型
- 检查冒号绑定参数值中的表达式（如 `-Path:$env:SECRET`）

### 3.6 安全分析检查清单

`powershellSecurity.ts` 中的检查器：

| 检查器 | 检测内容 |
|--------|----------|
| `checkInvokeExpression` | Invoke-Expression / iex |
| `checkDynamicCommandName` | 动态命令名（如 `& ('iex','x')[0]`） |
| `checkEncodedCommand` | -EncodedCommand / -e |
| `checkPwshCommandOrFile` | 嵌套 PowerShell 进程 |
| `checkDownloadCradles` | IWR/IRM 管道到 IEX |
| `checkDownloadUtilities` | Start-BitsTransfer, certutil -urlcache |
| `checkAddType` | Add-Type（编译 .NET 代码） |
| `checkComObject` | New-Object -ComObject |
| `checkDangerousFilePathExecution` | Invoke-Command -FilePath |
| `checkForEachMemberName` | ForEach-Object -MemberName |
| `checkStartProcess` | Start-Process -Verb RunAs / 嵌套 PS |
| `checkScriptBlockInjection` | 危险 cmdlet 的脚本块 |
| `checkSubExpressions` | $(...) 子表达式 |
| `checkExpandableStrings` | 可扩展字符串（双引号） |
| `checkSplatting` | @variable 展开 |
| `checkStopParsing` | --% 停止解析标记 |
| `checkMemberInvocations` | .NET 方法调用 |
| `checkTypeLiterals` | 非 CLM 允许的类型 |
| `checkInvokeItem` | Invoke-Item（ShellExecute） |
| `checkScheduledTask` | 计划任务创建/修改 |
| `checkEnvVarManipulation` | 环境变量修改 |
| `checkModuleLoading` | Import-Module 等 |
| `checkRuntimeStateManipulation` | Set-Alias, Set-Variable |
| `checkWmiProcessSpawn` | Invoke-WmiMethod 进程创建 |

### 3.7 CLM 类型系统

**约束语言模式（Constrained Language Mode）**:
- 源自 Microsoft 的 AppLocker/WDAC 安全模型
- 仅允许约 90 种安全类型
- 危险类型（如反射、管道、进程创建）被排除

**自定义移除的类型** (`clmTypes.ts`):
- `adsi`, `adsisearcher`（Active Directory 网络绑定）
- `wmi`, `wmiclass`, `wmisearcher`, `cimsession`（WMI 远程查询）

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件结构

```
src/tools/PowerShellTool/
├── PowerShellTool.tsx          # 主工具实现
├── UI.tsx                      # UI 渲染组件
├── toolName.ts                 # 工具名称常量
├── prompt.ts                   # 系统提示词生成
├── powershellPermissions.ts    # 主权限检查
├── powershellSecurity.ts       # 安全分析
├── pathValidation.ts           # 路径验证
├── readOnlyValidation.ts       # 只读命令验证
├── modeValidation.ts           # 模式验证
├── destructiveCommandWarning.ts # 破坏性命令警告
├── gitSafety.ts                # Git 安全
├── clmTypes.ts                 # CLM 类型列表
└── commonParameters.ts         # 通用参数
```

### 4.2 依赖文件

```
src/utils/powershell/
├── parser.ts                   # PowerShell AST 解析器
├── dangerousCmdlets.ts         # 危险 cmdlet 列表
└── staticPrefix.ts             # 静态前缀验证

src/utils/shell/
├── shellToolUtils.ts           # 工具启用检查
├── powershellDetection.ts      # PowerShell 路径检测
└── readOnlyCommandValidation.ts # 共享只读验证
```

### 4.3 调用关系

**调用方**:
- `src/tools.ts:150-155` - 工具注册与懒加载
- `src/services/tools/toolExecution.ts` - 工具执行
- `src/utils/promptShellExecution.ts` - 提示 Shell 执行
- `src/utils/processUserInput/processBashCommand.tsx` - 命令处理

**被调用方**:
- `src/utils/Shell.ts:exec()` - 命令执行
- `src/tasks/LocalShellTask/LocalShellTask.js` - 后台任务管理
- `src/utils/powershell/parser.ts` - AST 解析

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 |
|------|------|
| PowerShell (pwsh/powershell) | 命令执行与 AST 解析 |
| `execa` | 进程执行 |
| `bun:bundle` | 特性标志 |
| `@anthropic-ai/sdk` | 工具结果类型 |

### 5.2 沙箱集成

**沙箱策略** (`shouldUseSandbox`):
- Linux/macOS/WSL2: 通过 `SandboxManager.wrapWithSandbox()` 使用 bwrap/sandbox-exec
- Windows: 不支持沙箱（`getPlatform() === 'windows' ? false : ...`）

**企业策略冲突**:
```typescript
// 当企业策略要求沙箱但平台不支持时，拒绝执行
if (isWindowsSandboxPolicyViolation()) {
  throw new Error(WINDOWS_SANDBOX_POLICY_REFUSAL)
}
```

### 5.3 后台任务集成

与 `LocalShellTask` 系统集成：
- `spawnShellTask()` - 创建后台任务
- `backgroundExistingForegroundTask()` - 将前台任务转为后台
- `registerForeground()` / `unregisterForeground()` - 前台任务管理
- `TaskOutput.startPolling()` / `stopPolling()` - 输出轮询

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 解析依赖风险
- **风险**: AST 解析依赖外部 PowerShell 进程
- **影响**: 如果 pwsh 不可用，解析失败，降级为字符串匹配
- **缓解**: 解析失败时保守地要求用户确认

#### 6.1.2 Windows 沙箱缺失
- **风险**: Windows 原生不支持 bwrap/sandbox-exec
- **影响**: Windows 上无法使用沙箱隔离
- **缓解**: 企业策略可禁止 Windows 上的 PowerShell 执行

#### 6.1.3 路径解析 TOCTOU
- **风险**: 验证时的路径解析与执行时可能不同
- **场景**: `Set-Location ./subdir; Get-Content ./file.txt`
- **缓解**: 复合命令中包含 cd 时强制要求确认

#### 6.1.4 符号链接攻击
- **风险**: 验证后创建的符号链接可重定向路径
- **场景**: `New-Item -ItemType SymbolicLink -Path ./link -Value /etc; Get-Content ./link/passwd`
- **缓解**: 复合命令中包含符号链接创建时强制要求确认

### 6.2 边界限制

#### 6.2.1 平台限制
- 仅 Windows 平台可用
- Windows 上无沙箱支持

#### 6.2.2 解析限制
- 最大命令长度限制（超过则解析失败）
- 复杂脚本块内容无法完全验证
- 动态生成的命令名无法静态解析

#### 6.2.3 权限模式限制
- `acceptEdits` 模式仅支持简单的文件修改 cmdlet
- 复杂参数绑定可能无法自动授权

### 6.3 改进建议

#### 6.3.1 架构改进
1. **统一 Shell 抽象**: 考虑将 BashTool 和 PowerShellTool 的共享逻辑提取到基类
2. **解析器优化**: 探索使用原生 PowerShell 解析库替代进程调用
3. **缓存机制**: AST 解析结果缓存以减少 PowerShell 进程调用

#### 6.3.2 安全增强
1. **Windows 沙箱**: 研究 Windows 容器或 AppContainer 隔离
2. **行为监控**: 添加运行时行为监控（如网络连接检测）
3. **签名验证**: 对执行的脚本进行签名验证选项

#### 6.3.3 功能扩展
1. **PowerShell 模块管理**: 添加模块安装/管理功能
2. **远程会话支持**: 支持 PowerShell Remoting（需额外安全审查）
3. **ISE 集成**: 与 Windows PowerShell ISE 或 VS Code 集成

#### 6.3.4 可观测性
1. **详细审计日志**: 记录所有权限决策的详细原因
2. **性能指标**: 收集解析和执行性能指标
3. **错误报告**: 改进解析错误的诊断信息

### 6.4 测试建议

当前测试覆盖情况：
- 未发现专门的 PowerShellTool 测试文件
- 依赖集成测试和手动测试

建议添加：
1. **单元测试**: 各验证模块的独立测试
2. **集成测试**: 端到端命令执行测试
3. **安全测试**: 红队攻击场景测试
4. **性能测试**: 大命令解析性能基准

---

## 7. 关键数据结构

### 7.1 输入 Schema

```typescript
{
  command: string,              // 要执行的 PowerShell 命令
  timeout?: number,             // 超时（毫秒）
  description?: string,         // 命令描述
  run_in_background?: boolean,  // 后台运行
  dangerouslyDisableSandbox?: boolean  // 禁用沙箱（危险）
}
```

### 7.2 输出 Schema

```typescript
{
  stdout: string,
  stderr: string,
  interrupted: boolean,
  returnCodeInterpretation?: string,  // 退出码语义解释
  isImage?: boolean,
  persistedOutputPath?: string,       // 大输出文件路径
  persistedOutputSize?: number,
  backgroundTaskId?: string,          // 后台任务 ID
  backgroundedByUser?: boolean,
  assistantAutoBackgrounded?: boolean
}
```

### 7.3 权限结果

```typescript
{
  behavior: 'allow' | 'deny' | 'ask' | 'passthrough',
  message?: string,
  decisionReason?: PermissionDecisionReason,
  suggestions?: PermissionUpdate[],
  blockedPath?: string
}
```

---

## 8. 配置与特性标志

### 8.1 环境变量

| 变量 | 作用 |
|------|------|
| `CLAUDE_CODE_USE_POWERSHELL_TOOL` | 启用/禁用 PowerShellTool |
| `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS` | 禁用后台任务 |
| `CLAUDE_CODE_SIMPLE` | 简化模式（仅基础工具） |

### 8.2 特性标志

| 标志 | 来源 | 用途 |
|------|------|------|
| `MONITOR_TOOL` | `bun:bundle` | Start-Sleep 阻塞检测 |
| `KAIROS` | `bun:bundle` | 助手模式自动后台化 |

---

## 9. 总结

PowerShellTool 是一个功能完整但复杂度较高的 Windows Shell 执行工具。其核心设计遵循了与 BashTool 类似的安全架构，同时针对 PowerShell 的特性（AST 结构、Cmdlet 系统、类型系统）进行了专门适配。

**主要优势**:
- 细粒度的 AST 级权限控制
- 多层安全验证（安全分析、路径验证、只读验证）
- 与 BashTool 一致的 UX（后台任务、进度显示）

**主要风险**:
- Windows 平台无沙箱支持
- 解析依赖外部 PowerShell 进程
- 复杂命令的静态分析存在固有局限

**维护建议**:
- 保持与 BashTool 的安全策略同步
- 定期审查和更新危险 cmdlet 列表
- 关注 PowerShell 新版本的安全特性
