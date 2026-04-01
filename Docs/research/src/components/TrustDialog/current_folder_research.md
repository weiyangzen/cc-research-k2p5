# `src/components/TrustDialog` 研究

## 场景与职责

`TrustDialog` 是交互式启动链路中的 workspace trust 边界。主入口在 `src/main.tsx:2241` 调用 `showSetupScreens(...)`，而 `showSetupScreens` 会在 onboarding 之后、正式进入 REPL 之前判断当前目录是否已经被信任；若未被信任，则动态导入并展示 `src/components/TrustDialog/TrustDialog.tsx:23`。对应说明和调用位于 `src/interactiveHelpers.tsx:104-190`，其中注释明确把它定义为 “workspace trust boundary”。

它的职责不是逐项授予工具权限，而是先完成“这个目录本身是否值得信任”的总门禁。只有这一步通过，后续才会发生：

- session 级 trust 标记建立，允许本进程内依赖 trust 的能力继续工作，见 `src/bootstrap/state.ts:1317-1322`、`src/interactiveHelpers.tsx:144`。
- 全量环境变量注入，包含可能危险的 `PATH` / `LD_PRELOAD` 等，见 `src/utils/managedEnv.ts:184-196`、`src/interactiveHelpers.tsx:180-190`。
- 系统上下文预取、GrowthBook 重新初始化、MCP server 审批、外部 `CLAUDE.md` include 警告、插件后台安装等后续链路，见 `src/interactiveHelpers.tsx:146-190`。

它同时承担一个“目录级信任持久化”职责：对非 home 目录，将 trust 结果持久化到全局配置中的 `projects[...]`；对 home 目录，只做 session 内存态信任，不写盘，见 `src/components/TrustDialog/TrustDialog.tsx:163-177`、`src/utils/config.ts:697-756`。

## 功能点目的

- 向用户明确提示：接受后 Claude Code 可以读、改、执行当前目录中的文件，UI 文案位于 `src/components/TrustDialog/TrustDialog.tsx:205-257`。
- 阻止未审查目录在启动早期就触发高风险执行面。代码把以下内容视为需要 trust 才安全的能力：
  - `.mcp.json` 里的 project MCP server。
  - `.claude/settings.json` / `.claude/settings.local.json` 里的 hooks、statusLine、fileSuggestion。
  - 允许 Bash 的 permission rule、slash command、skills/plugin prompt command。
  - `apiKeyHelper`、`awsAuthRefresh`、`awsCredentialExport`、`gcpAuthRefresh`、`otelHeadersHelper`。
  - 非 `SAFE_ENV_VARS` 的环境变量。
- 给 analytics 记录“当前工作区是否包含高风险配置”。`TrustDialog` 会扫描上述风险源，并把结果打到 `tengu_trust_dialog_shown` / `tengu_trust_dialog_accept` 事件里，见 `src/components/TrustDialog/TrustDialog.tsx:128-171`。
- 对 bridge / headless bridge 等无 UI 路径提供前置约束：这些路径不会展示 `TrustDialog`，而是要求目录已被之前的正常 `claude` 交互会话信任，见 `src/bridge/bridgeMain.ts:2084-2089`、`src/bridge/bridgeMain.ts:2831-2833`。

需要特别指出的是：`TrustDialog` 采集了大量风险信号，但当前 UI 只展示固定文案，不会根据检测结果动态列出“为什么这个目录更危险”。这些信号当前主要用于 telemetry，而不是用户提示。

## 具体技术实现（关键流程/数据结构/协议/命令）

### 1. 启动阶段的 trust 流程

1. `init()` 先启用配置系统，并只应用“安全环境变量”，避免在 trust 前注入危险 env，见 `src/entrypoints/init.ts:71-74`、`src/utils/managedEnv.ts:112-177`。
2. `main.tsx` 完成前置初始化后调用 `showSetupScreens(root, permissionMode, allowDangerouslySkipPermissions, commands, ...)`，见 `src/main.tsx:2241`。
3. `showSetupScreens` 在交互模式下始终执行 workspace trust 检查；如果 `checkHasTrustDialogAccepted()` 已经为真，则直接跳过动态 import；否则渲染 `TrustDialog`，见 `src/interactiveHelpers.tsx:125-139`。
4. `TrustDialog` 内部再次调用 `checkHasTrustDialogAccepted()`；若此时已为真，会 `setTimeout(onDone)` 直接 auto-resolve，见 `src/components/TrustDialog/TrustDialog.tsx:128,199-202`。这相当于组件级兜底。
5. 用户选择 “Yes, I trust this folder” 后：
   - 记录 `tengu_trust_dialog_accept`。
   - 若 `homedir() === getCwd()`，只执行 `setSessionTrustAccepted(true)`。
   - 否则 `saveCurrentProjectConfig(current => ({ ...current, hasTrustDialogAccepted: true }))`，写入全局配置。
   - 最后调用 `onDone()`，见 `src/components/TrustDialog/TrustDialog.tsx:163-177,273-277`。
6. `showSetupScreens` 在 trust 流程结束后还会再次 `setSessionTrustAccepted(true)`，随后重置并初始化 GrowthBook、预取 system context、执行 MCP 审批、检查外部 `CLAUDE.md` include、应用全量 env、初始化 telemetry，见 `src/interactiveHelpers.tsx:144-190`。

### 2. trust 状态的数据模型

`ProjectConfig` 中定义了 `hasTrustDialogAccepted?: boolean`，默认值为 `false`，见 `src/utils/config.ts:108-145`。

`checkHasTrustDialogAccepted()` 的实现有几个关键点：

- `_trustAccepted` 只对 `true` 做 latch；`false` 不缓存，意味着“未信任”每次都会重新计算，便于中途接受 trust 后马上生效，见 `src/utils/config.ts:689-702`。
- `computeTrustDialogAccepted()` 的判定顺序是：
  - `getSessionTrustAccepted()`。
  - `getProjectPathForConfig()` 对应的 `config.projects[projectPath].hasTrustDialogAccepted`。
  - 从 `getCwd()` 开始一路向上遍历父目录，只要任意祖先目录 `projects[path].hasTrustDialogAccepted` 为真即返回真。
  - 否则返回假。见 `src/utils/config.ts:705-736`。
- `getProjectPathForConfig()` 会优先取 `getOriginalCwd()` 的 canonical git root；如果不在 git repo，则取 `originalCwd` 自身，见 `src/utils/config.ts:1588-1597`。这意味着：
  - 在 git repo 中接受一次 trust，本质上是把 trust 绑定到 repo root。
  - 进入该 repo 的子目录时，会因为祖先路径遍历而继承信任。
- `isPathTrusted(dir)` 明确不看 session trust，也不依赖 memoized projectPath；它只看持久化结果，适用于“检查任意目录”的场景，见 `src/utils/config.ts:748-756`。

### 3. home 目录特例

home 目录是唯一的 session-only trust 场景。`TrustDialog` 在 `homedir() === getCwd()` 时不会写持久化配置，只会设置 `sessionTrustAccepted`，见 `src/components/TrustDialog/TrustDialog.tsx:163-177`。`computeTrustDialogAccepted()` 也把 `getSessionTrustAccepted()` 放在最前面，见 `src/utils/config.ts:705-711`。

这说明设计目标是：允许用户在 home 目录本次会话中继续使用 trust-gated 功能，但不把整个 home 永久标记为可信。

### 4. 风险源探测逻辑

`src/components/TrustDialog/utils.ts` 负责识别 project/local 作用域下的高风险配置来源：

- `getHooksSources()`：只检查 `projectSettings` / `localSettings` 是否存在 `statusLine`、`fileSuggestion` 或任意 hook，且 `disableAllHooks` 为假，见 `src/components/TrustDialog/utils.ts:7-39`。
- `getBashPermissionSources()`：解析 permission rule，匹配 `allow` 且工具名为 `Bash` 或 `Bash(...)`，见 `src/components/TrustDialog/utils.ts:41-67`。
- `getApiKeyHelperSources()`、`getAwsCommandsSources()`、`getGcpCommandsSources()`、`getOtelHeadersHelperSources()`：分别检查设置项是否存在，见 `src/components/TrustDialog/utils.ts:100-238`。
- `getDangerousEnvVarsSources()`：只要 `settings.env` 中存在不在 `SAFE_ENV_VARS` 集合内的 key，就标记为危险，见 `src/components/TrustDialog/utils.ts:220-241`。

`TrustDialog` 还会扫描 `commands?: Command[]`：

- `hasSlashCommandBash`：仅匹配 `loadedFrom === 'commands_DEPRECATED'` 且来源为 `projectSettings` / `localSettings` 的 prompt command，并检查 `allowedTools` 中是否含 Bash，见 `src/components/TrustDialog/TrustDialog.tsx:99-111,283-291`。
- `hasSkillsBash`：匹配 `loadedFrom === 'skills' | 'plugin'` 且来源为 `projectSettings` / `localSettings` / `plugin` 的 prompt command，同样检查 Bash 工具，见 `src/components/TrustDialog/TrustDialog.tsx:112-126,277-282`。

最终的 `hasAnyBashExecution = bashSettingSources.length > 0 || hasSlashCommandBash || hasSkillsBash`，只用于 analytics，不参与 UI 分支，见 `src/components/TrustDialog/TrustDialog.tsx:127-171`。

### 5. MCP 审批链路与 trust 的关系

`TrustDialog` 只解决“工作区是否可信”，不直接批准 `.mcp.json` 里的每个 server。MCP 单服审批是 trust 之后的第二阶段。

- `getMcpConfigsByScope('project')` 会沿当前目录到根目录逐级读取 `.mcp.json`，按“根到当前目录”的顺序合并，离当前目录更近的配置覆盖父级配置，见 `src/services/mcp/config.ts:888-957`。
- `showSetupScreens` 在 trust 完成且 settings 无错误时调用 `handleMcpjsonServerApprovals(root)`，见 `src/interactiveHelpers.tsx:156-160`。
- `handleMcpjsonServerApprovals` 只筛选 `getProjectMcpServerStatus(serverName) === 'pending'` 的 project server，再展示单选或多选审批对话框，见 `src/services/mcpServerApproval.tsx:15-35`。
- `getProjectMcpServerStatus()` 的判定优先级是：
  - `disabledMcpjsonServers` => rejected。
  - `enabledMcpjsonServers` 或 `enableAllProjectMcpServers` => approved。
  - bypass permissions 且 projectSettings enabled => approved。
  - non-interactive 且 projectSettings enabled => approved。
  - 否则 pending。见 `src/services/mcp/utils.ts:351-405`。
- 审批结果写入 `localSettings` 而不是 `ProjectConfig`：
  - 单服批准对话框写 `enabledMcpjsonServers` / `disabledMcpjsonServers`，`yes_all` 还会写 `enableAllProjectMcpServers: true`，见 `src/components/MCPServerApprovalDialog.tsx:12-88`。
  - 多服审批对话框把选中的 server 并入 `enabledMcpjsonServers`，未选中的并入 `disabledMcpjsonServers`，Esc 直接 reject all，见 `src/components/MCPServerMultiselectDialog.tsx:17-112`。
- `updateSettingsForSource('localSettings', ...)` 在写 `.claude/settings.local.json` 后会自动加入 `.gitignore`，见 `src/utils/settings/settings.ts:428-523` 中的 `508-513`。

因此，这里存在两条明确分离的持久化通道：

- workspace trust：`GlobalConfig.projects[projectPath].hasTrustDialogAccepted`。
- MCP 单服审批：`.claude/settings.local.json` 中的 `enabledMcpjsonServers` / `disabledMcpjsonServers` / `enableAllProjectMcpServers`。

两者互相关联但不互相替代。

### 6. trust gate 如何扩散到其它高风险执行面

`TrustDialog` 本身只是入口，但 `checkHasTrustDialogAccepted()` 被大量高风险执行面复用：

- hooks / statusLine / fileSuggestion：
  - `shouldSkipHookDueToTrust()` 在交互模式下统一要求 trust，见 `src/utils/hooks.ts:281-295`。
  - 多个执行点在真正跑 hook 前直接 short-circuit，见 `src/utils/hooks.ts:1992-1999`、`src/utils/hooks.ts:3029-3035`、`src/utils/hooks.ts:4595-4601`、`src/utils/hooks.ts:4685-4691`。
- auth helper / cloud auth 命令：
  - `_executeApiKeyHelper()` 在 helper 来源为 project/local settings 时要求 trust，见 `src/utils/auth.ts:538-558`。
  - `runAwsAuthRefresh()`、`getAwsCredsFromCredentialExport()`、`runGcpAuthRefresh()`、`getOtelHeadersFromHelper()` 都有相同模式，见 `src/utils/auth.ts:612-628`、`src/utils/auth.ts:705-725`、`src/utils/auth.ts:875-892`、`src/utils/auth.ts:1770-1793`。
  - 对应的 safe prefetch 也会在 trust 前主动跳过，见 `src/utils/auth.ts:591-600`、`src/utils/auth.ts:994-1012`、`src/utils/auth.ts:1023-1045`。
- MCP `headersHelper`：
  - 仅当 server scope 为 project/local 且非非交互模式时要求 trust；helper 需输出 JSON key-value header map，见 `src/services/mcp/headersHelper.ts:27-111`。
- analytics / telemetry：
  - GrowthBook、first-party event logging、BigQuery exporter 都会在 trust 建立前跳过 auth header 获取，以避免提前执行 `apiKeyHelper`，见 `src/services/analytics/growthbook.ts:509-520,631-636`、`src/services/analytics/firstPartyEventLoggingExporter.ts:545-548`、`src/utils/telemetry/bigqueryExporter.ts:92-98`。
- system context / git：
  - `prefetchSystemContextIfSafe()` 明确把 git hook / config 看成潜在代码执行面，trust 前不预取，见 `src/main.tsx:354-379`。
- plugin 安装：
  - `performStartupChecks()` 在 trust 缺失时直接跳过插件后台安装，见 `src/utils/plugins/performStartupChecks.tsx:16-30`。
- assistant / bridge：
  - assistant mode 未信任则直接禁用，见 `src/main.tsx:1058-1075`。
  - bridge / headless bridge 不弹框，只允许“已被普通会话信任过”的目录进入，见 `src/bridge/bridgeMain.ts:2084-2089,2831-2833`。

## 关键代码路径与文件引用

- `src/components/TrustDialog/TrustDialog.tsx:23`
  - `TrustDialog` 组件本体。
- `src/components/TrustDialog/TrustDialog.tsx:128-177`
  - trust 检查、analytics 事件、accept 后的 home/session 与 project/persist 分支。
- `src/components/TrustDialog/TrustDialog.tsx:199-257`
  - auto-resolve、固定 UI 文案、`PermissionDialog` 渲染。
- `src/components/TrustDialog/utils.ts:29,58,117,144,171,198,231`
  - hooks / bash rule / otel helper / apiKeyHelper / AWS / GCP / dangerous env source 检测。
- `src/interactiveHelpers.tsx:104-190`
  - 交互式 setup 主流程；TrustDialog 之后串联 session trust、GrowthBook、MCP 审批、外部 include 警告、env、telemetry。
- `src/utils/config.ts:108-145`
  - `ProjectConfig` 中与 trust / MCP 兼容字段相关的数据结构和默认值。
- `src/utils/config.ts:693-756`
  - `checkHasTrustDialogAccepted()`、`computeTrustDialogAccepted()`、`isPathTrusted()`。
- `src/utils/config.ts:1588-1694`
  - `getProjectPathForConfig()` 与 `saveCurrentProjectConfig()` 持久化路径和写入逻辑。
- `src/bootstrap/state.ts:1317-1322`
  - `sessionTrustAccepted` 的 session 状态读写。
- `src/utils/settings/settings.ts:239-309,428-523`
  - project/local settings 的根路径、文件路径、写入实现，以及 `settings.local.json` 自动加入 `.gitignore`。
- `src/services/mcp/config.ts:888-957`
  - project scope `.mcp.json` 的祖先遍历与 merge 逻辑。
- `src/services/mcp/utils.ts:351-405`
  - `getProjectMcpServerStatus()`，决定 approved / rejected / pending。
- `src/services/mcpServerApproval.tsx:15-35`
  - trust 之后触发的 project MCP 审批对话框分发。
- `src/components/MCPServerApprovalDialog.tsx:12-88`
  - 单服审批写入 `localSettings`。
- `src/components/MCPServerMultiselectDialog.tsx:17-112`
  - 多服审批批量写入 `localSettings`。
- `src/utils/hooks.ts:281-295,1992-1999,3029-3035,4595-4601,4685-4691`
  - hooks / statusLine / fileSuggestion 的统一 trust gate。
- `src/utils/auth.ts:538-558,612-628,705-725,875-892,994-1045,1770-1793`
  - auth helper / cloud auth / otel helper 的 trust gate 与 prefetch gate。
- `src/services/mcp/headersHelper.ts:27-111`
  - MCP `headersHelper` 的 trust 校验与 JSON 返回协议。
- `src/services/analytics/growthbook.ts:509-520,631-636`
  - GrowthBook 在 trust 建立前跳过 auth headers。
- `src/services/analytics/firstPartyEventLoggingExporter.ts:545-548`
  - 1P event logging trust gate。
- `src/utils/telemetry/bigqueryExporter.ts:92-98`
  - BigQuery exporter trust gate。
- `src/main.tsx:354-379,1058-1075,2241`
  - system context 预取、assistant mode trust 校验、setup screen 调用点。
- `src/bridge/bridgeMain.ts:2084-2089,2831-2833`
  - bridge / headless bridge 的“必须已信任目录”约束。
- `src/main.tsx:976,3924,3930,4346`
  - `--print`、`mcp list/get`、`doctor` 等“跳过 trust dialog，但帮助文本显式要求只在可信目录使用”的 CLI 边界。

## 依赖与外部交互

### 配置与文件依赖

- 全局配置：
  - `GlobalConfig.projects[projectPath].hasTrustDialogAccepted` 持久化 workspace trust。
- project/local settings：
  - `.claude/settings.json`
  - `.claude/settings.local.json`
  - 这些文件提供 hooks、permissions、env、apiKeyHelper、cloud auth helper、otel helper 等风险源。
- MCP 配置：
  - 当前目录及祖先目录的 `.mcp.json`。

### 运行时外部交互

- analytics 事件：
  - `tengu_trust_dialog_shown`
  - `tengu_trust_dialog_accept`
  - `tengu_mcp_dialog_choice`
  - `tengu_mcp_multidialog_choice`
  - 以及若越过 trust gate 的安全告警事件，如 `tengu_apiKeyHelper_missing_trust11`、`tengu_awsAuthRefresh_missing_trust`、`tengu_gcpAuthRefresh_missing_trust`、`tengu_mcp_headersHelper_missing_trust`。
- shell / 子进程执行：
  - `apiKeyHelper`
  - `awsAuthRefresh`
  - `awsCredentialExport`
  - `gcpAuthRefresh`
  - `otelHeadersHelper`
  - MCP `headersHelper`
  - hooks / statusLine / fileSuggestion
  - git 相关 system context 预取
- 网络与远端系统：
  - GrowthBook。
  - first-party event logging。
  - BigQuery metrics export。
  - bridge / remote control。
  - MCP 远程服务连接（在 trust 和单服审批之后）。

### 测试与脚本上下文

- 仓库快照中未发现 `*.test.ts` / `*.test.tsx` / `*.spec.ts` / `*.spec.tsx` 文件，说明这里缺少直接自动化测试覆盖。
- 代码本身保留了若干 test-only 钩子，例如 `resetTrustDialogAcceptedCacheForTesting()`、`TEST_GLOBAL_CONFIG_FOR_TESTING`、`TEST_PROJECT_CONFIG_FOR_TESTING`，见 `src/utils/config.ts:693-773`，说明作者预留了可测试入口，但当前仓库快照没有相应测试文件。
- 仓库根目录未发现产品运行时 `scripts/` 目录或 `package.json`。`.ops/research_guard.sh` 等脚本属于研究自动化，不参与 `src/components/TrustDialog` 的运行时逻辑。

## 风险、边界与改进建议

### 1. 风险信号只进 telemetry，不进 UI

`TrustDialog` 费力计算了 MCP / hooks / Bash / helper / dangerous env 等多类风险信号，但最终对用户只显示一段固定文案，见 `src/components/TrustDialog/TrustDialog.tsx:128-171,205-257`。这会导致：

- 用户无法直接知道“为什么这个目录更值得警惕”。
- telemetry 能看见风险，终端用户却看不见。

改进建议：在不增加噪音的前提下，把检测到的高风险项按来源简短列出，例如 “检测到 `.claude/settings.local.json` 启用了 hooks / apiKeyHelper / Bash allow rule”。

### 2. workspace trust 与 MCP 审批分属两套持久化模型，认知成本较高

workspace trust 存在 `GlobalConfig.projects[...]`，而 MCP 审批存在 `.claude/settings.local.json`。此外 `ProjectConfig` 里还保留了 `enabledMcpjsonServers` 等兼容字段，但运行期的 `getProjectMcpServerStatus()` 实际读取的是 merged settings，见 `src/utils/config.ts:114-120`、`src/services/mcp/utils.ts:351-405`。

这套拆分在安全上是合理的，但理解门槛高，容易让维护者误以为“接受 trust = 批准所有 MCP server”。

改进建议：

- 在代码层加入更明确的注释和不变量测试，说明两条持久化链路的分工。
- 若兼容字段已经不再被主路径使用，应补充迁移策略或清理计划。

### 3. 缺少直接自动化测试，多个关键边界只能靠注释与人工推断

当前仓库快照里没有直接测试 `TrustDialog` / `checkHasTrustDialogAccepted()` / MCP 审批链的测试文件。这导致以下行为缺少回归保护：

- home 目录 session-only trust。
- git root 持久化与子目录继承。
- 已信任目录的 fast-path 与组件级 auto-resolve。
- bridge / headless bridge 的拒绝策略。
- MCP 审批写入 `localSettings` 且自动 gitignore。
- hooks / statusLine / auth helper 在 trust 前的拒绝行为。

改进建议：补充最少一组配置层单元测试和一组交互/流程测试。

### 4. 取消/退出语义并不完全一致

当前退出路径存在至少三种状态：

- 选择 “No, exit” => `gracefulShutdownSync(1)`，见 `src/components/TrustDialog/TrustDialog.tsx:154-157`。
- `Esc` 对应 `confirm:no` keybinding => `gracefulShutdownSync(0)`，见 `src/components/TrustDialog/TrustDialog.tsx:193-198,263-267`。
- Ctrl-C 双击退出 => `gracefulShutdownSync(1)`，见 `src/components/TrustDialog/TrustDialog.tsx:181-198,269-271`。

这意味着“拒绝 trust”的不同交互动作返回码不同，可能影响外层脚本或自动化对失败/取消的判断。

改进建议：统一退出码语义，并为其补测试。

### 5. `checkHasTrustDialogAccepted()` 只会缓存 `true`

这是有意设计，优点是接受 trust 后即时生效；代价是如果用户在进程运行中外部撤销了信任，本进程不会重新降级，见 `src/utils/config.ts:697-702`。

改进建议：如果未来需要支持“运行中撤销信任”，需要给 config watcher 增加 `_trustAccepted` 失效逻辑。

### 6. home 目录判定依赖字符串相等

home 特例通过 `homedir() === getCwd()` 判定，见 `src/components/TrustDialog/TrustDialog.tsx:132-177`。如果未来出现 symlink、大小写归一化差异、容器挂载路径映射等情况，严格字符串比较可能带来边界误判。

改进建议：必要时改成 canonical path 比较。

### 7. 非交互路径默认把 trust 视为隐式成立，边界需要持续自律维护

`--print`、部分 `mcp` 子命令、`doctor`、SDK/bridge 等路径会绕过交互 trust dialog，并通过帮助文本或代码约束来声明“只有在可信目录使用”，见 `src/main.tsx:363-365,976,3924,3930,4346`、`src/bridge/bridgeMain.ts:2084-2089,2831-2833`。

这意味着产品整体安全性依赖两层前提同时成立：

- 交互路径必须始终把 `TrustDialog` 放在足够靠前的位置。
- 非交互路径必须持续复用 `checkHasTrustDialogAccepted()` 或等效安全约束。

改进建议：为所有跳过 dialog 的路径建立显式的安全清单和回归测试，防止新入口绕过 trust gate。
