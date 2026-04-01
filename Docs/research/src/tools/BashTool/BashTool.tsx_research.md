# BashTool.tsx 深度研究文档

> 研究范围：以 `src/tools/BashTool/BashTool.tsx` 为核心，覆盖其同目录辅助模块、调用方（`src/tools.ts`、`src/services/tools/toolExecution.ts`）、被调用方（`src/tasks/LocalShellTask/LocalShellTask.tsx`、`src/utils/Shell.ts`、`src/utils/sandbox/sandbox-adapter.js`）以及权限/安全/校验子系统。不包含 README、docs、Docs 等文档文件。

---

## 1. 场景与职责

### 1.1 产品定位
`BashTool` 是 Claude Code CLI 中**唯一**面向用户开放的原生 Shell 执行工具。它负责把模型生成的 bash 命令翻译为真实的操作系统调用，并把 stdout/stderr/exit code 回传给模型。由于 Shell 是图灵完备的且可直接读写文件系统、发起网络请求，该工具处于整个产品安全模型的最核心位置。

### 1.2 核心职责
| 职责 | 说明 |
|------|------|
| **命令执行** | 通过 `exec()`（`src/utils/Shell.ts`）启动子进程，支持超时、中断、沙箱隔离。 |
| **权限管控** | 在真正执行前，必须经过多层权限校验（精确匹配规则、前缀/通配符规则、路径约束、只读约束、语义安全、分类器自动审批等）。 |
| **背景任务** | 支持 `run_in_background` 参数，将耗时命令转为后台任务（`LocalShellTask`），避免阻塞主会话。 |
| **结果后处理** | 超大输出落盘、图片输出识别与压缩、Claude Code hints 剥离、退出码语义解释（如 `grep` 返回 1 不算错误）。 |
| **UI 渲染** | 提供命令展示、进度轮询、结果展示（含 sandbox violation 提取、CWD reset 提示）。 |
| **Sed 模拟编辑** | 对 `sed -i` 类命令支持 `_simulatedSedEdit` 内联字段，绕过真实 sed 执行，确保用户预览与最终写入完全一致。 |

### 1.3 调用链路
```
模型请求 Bash
  → src/services/tools/StreamingToolExecutor.ts (调度)
  → src/services/tools/toolExecution.ts (通用 tool 执行框架)
  → src/tools.ts (工具注册表查找 BashTool)
  → BashTool.checkPermissions() / BashTool.validateInput()
  → BashTool.call() → runShellCommand() (AsyncGenerator)
  → exec() (src/utils/Shell.ts)
  → 若后台化：spawnShellTask() (src/tasks/LocalShellTask/LocalShellTask.tsx)
```

---

## 2. 功能点目的

### 2.1 输入模式与 Schema
- **Schema 定义**（`BashTool.tsx:227-259`）：使用 `zod/v4` 懒加载定义输入结构，包含 `command`、`timeout`、`description`、`run_in_background`、`dangerouslyDisableSandbox`、`_simulatedSedEdit`。
- **`_simulatedSedEdit` 安全隔离**：该字段在对外暴露的 `inputSchema` 中被强制 `omit`，仅在内部 `fullInputSchema` 保留，防止模型通过构造 innocuous command + 任意文件写入绕过权限检查。
- **背景任务开关**：若环境变量 `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS` 为真，则 `run_in_background` 字段从 schema 中移除，彻底关闭后台能力。

### 2.2 命令分类与折叠
`isSearchOrReadBashCommand()`（`BashTool.tsx:95-172`）用于判断命令是否属于可折叠的搜索/读取/列表操作：
- 搜索：`find`、`grep`、`rg`、`ag`、`ack`、`locate`、`which`、`whereis`
- 读取：`cat`、`head`、`tail`、`less`、`more`、`wc`、`stat`、`file`、`strings`、`jq`、`awk`、`cut`、`sort`、`uniq`、`tr`
- 列表：`ls`、`tree`、`du`
- 语义中性命令（`echo`、`printf`、`true`、`false`、`:`）在管道/复合命令中会被跳过，保证 `ls dir && echo "---" && ls dir2` 仍被识别为列表操作。

### 2.3 进度与后台化
`runShellCommand()` 是一个 **AsyncGenerator**，在命令执行超过 `PROGRESS_THRESHOLD_MS`（2s）后开始 yield progress 事件：
- 前台任务注册（`registerForeground`）后，用户可通过 `Ctrl+B` 将其后台化。
- **Assistant 自动后台化**：在 `KAIROS` 特性开启且主线程场景下，若阻塞命令运行超过 `ASSISTANT_BLOCKING_BUDGET_MS`（15s），会自动触发 `assistantAutoBackgrounded`，保持会话响应性。
- **超时后台化**：`exec()` 返回的 `shellCommand.onTimeout` 回调可进一步将超时命令后台化。

### 2.4 结果映射与模型回传
`mapToolResultToToolResultBlockParam()`（`BashTool.tsx:555-623`）负责把执行结果转换为 Anthropic SDK 的 `ToolResultBlockParam`：
- 若输出被标记为图片（`isImage`），构建 `image` content block。
- 若输出超大（`persistedOutputPath` 存在），生成 `<persisted-output>` 标签，提示模型通过 `FileReadTool` 读取完整内容。
- 对中断命令追加 `<error>Command was aborted before completion</error>`。
- 对后台任务追加 `backgroundTaskId` 与输出路径说明。

### 2.5 模拟 Sed 编辑
`applySedEdit()`（`BashTool.tsx:360-419`）是 SedEditPermissionRequest 预览后的“确定性写入”路径：
- 直接调用 `fs.readFile` / `writeTextContent` 写入文件，而不是再跑一遍 `sed`。
- 同步更新 `readFileState` 时间戳，防止后续 stale write。
- 发送 VS Code file updated 通知。

---

## 3. 具体技术实现

### 3.1 核心执行流程（`BashTool.call` → `runShellCommand`）

```typescript
// BashTool.tsx:624-820
call(input, toolUseContext, _canUseTool, parentMessage, onProgress) {
  if (input._simulatedSedEdit) {
    return applySedEdit(...);
  }
  const commandGenerator = runShellCommand({
    input, abortController, setAppState, setToolJSX,
    preventCwdChanges: !isMainThread, // 子代理禁止改 CWD
    isMainThread, toolUseId, agentId
  });
  // 消费 generator，收集最终 ExecResult
  // 后处理：git index.lock 检测、语义解释、CWD 重置、sandbox 违规标注、
  //         大文件持久化、Claude Code hints 剥离、图片压缩
}
```

`runShellCommand` 内部（`BashTool.tsx:826-1144`）的关键状态机：
1. 调用 `exec(command, signal, 'bash', { timeout, onProgress, preventCwdChanges, shouldUseSandbox, shouldAutoBackground })`。
2. 若 `run_in_background === true`，直接 `spawnShellTask` 并返回空结果 + `backgroundTaskId`。
3. 等待 `PROGRESS_THRESHOLD_MS`：若命令提前结束，直接返回；否则进入进度轮询循环。
4. 进度循环中通过 `TaskOutput.startPolling(taskId)` 每秒读取输出文件增量，yield progress。
5. 循环中检测 `backgroundShellId`（用户 Ctrl+B 或 15s 自动后台化），若触发则返回后台结果。
6. 命令自然结束后，清理 foreground 注册、调用 `shellCommand.cleanup()`。

### 3.2 权限检查架构（`bashPermissions.ts`）
`bashToolHasPermission()` 是权限系统的总入口（`bashPermissions.ts:1663-~2000`），采用**分层防御**策略：

#### 3.2.1 AST 前置解析（Tree-sitter）
- 若 `TREE_SITTER_BASH_SHADOW` 开启且未 killswitch，先调用 `parseCommandRaw()` 得到 AST root。
- `parseForSecurityFromAst()` 将 AST 转换为 `ParseForSecurityResult`：
  - `too-complex`：存在命令替换、进程替换、参数扩展、复杂控制流 → 直接 ask（仅保留 exact/prefix deny 规则优先）。
  - `simple`：得到 `SimpleCommand[]`，每个命令含 `text`、`argv`、`envVars`、`redirects`。
  - `parse-unavailable`：回退到旧版 shell-quote 路径。
- **Shadow 模式**：即使解析成功，也强制回退到 legacy 路径，仅用于埋点对比（`tengu_tree_sitter_shadow`）。

#### 3.2.2 规则匹配引擎
`filterRulesByContentsMatchingInput()`（`bashPermissions.ts:778-935`）实现多轮命令清洗与匹配：
1. **输出重定向剥离**：`extractOutputRedirections` 先去掉 `> /tmp/x`，让 `Bash(python:*)` 能匹配 `python script.py > output.txt`。
2. **安全包装器剥离**：`stripSafeWrappers` 去掉 `timeout`、`time`、`nice`、`nohup`、`stdbuf` 以及安全环境变量前缀（`GOOS=linux`、`NODE_ENV=prod` 等）。
3. **Deny/Ask 规则使用激进剥离**：`stripAllLeadingEnvVars` 会剥离**所有**环境变量前缀（不限安全列表），防止 `FOO=bar rm` 绕过 deny 规则。
4. **固定点迭代**：交替执行 env-strip 与 wrapper-strip，直到不再产生新候选命令，处理 `nohup FOO=bar timeout 5 claude` 这类嵌套。
5. **前缀规则复合命令防护**：`splitCommand(cmd).length > 1` 时，前缀/通配符规则直接返回 `false`，避免 `Bash(cd:*)` 匹配 `cd /path && python3 evil.py`。
6. **xargs 特殊匹配**：允许 `Bash(grep:*)` 匹配 `xargs grep pattern`。

#### 3.2.3 精确匹配 → 前缀匹配 → 路径约束 → 模式约束 → 只读约束
`bashToolCheckPermission()`（`bashPermissions.ts:1050-1178`）的决策顺序：
1. `bashToolCheckExactMatchPermission`（精确匹配 deny/ask/allow）。
2. `matchingRulesForInput(..., 'prefix')`（前缀/通配符 deny/ask/allow）。
3. `checkPathConstraints`（路径校验，见 3.3）。
4. `checkSedConstraints`（sed 危险操作拦截，见 3.4）。
5. `checkPermissionMode`（`acceptEdits` 模式自动放行文件系统命令）。
6. `BashTool.isReadOnly(input)`（只读约束，见 3.5）。

#### 3.2.4 分类器（Classifier）自动审批
- **Bash Prompt 分类器**：若用户设置了 Bash Prompt deny/ask 描述，并行调用 `classifyBashCommand` 进行语义匹配；high-confidence deny 直接拒绝，high-confidence ask 直接弹窗。
- **Allow 分类器（BASH_CLASSIFIER）**：在弹窗期间异步运行 `executeAsyncClassifierCheck`；若 high-confidence 匹配 allow 描述且用户尚未交互，则自动批准，减少用户打断。
- **投机执行**：`toolExecution.ts` 在 `preparePermissionMatcher` 之后、真正权限检查之前，就调用 `startSpeculativeClassifierCheck` 提前启动 allow 分类器，缩短等待时间。

### 3.3 路径约束（`pathValidation.ts`）
`checkPathConstraints()` 对文件系统访问命令实施**白名单目录**限制：
- **支持的命令**：`cd`、`ls`、`find`、`mkdir`、`touch`、`rm`、`rmdir`、`mv`、`cp`、`cat`、`head`、`tail`、`grep`、`rg`、`sed`、`git`、`jq` 等（`PathCommand` 类型）。
- **路径提取器**：每个命令有独立的 `PATH_EXTRACTORS`，例如 `find` 需要区分全局选项（`-H/-L/-P`）与搜索路径；`grep`/`rg` 需要跳过 pattern 再取路径；`sed` 需要跳过 `-e`/`-f` 脚本参数再取文件路径。
- **`--` 处理**：所有提取器都正确处理 POSIX `--` 结束选项标记，防止 `rm -- -/../.claude/settings.local.json` 被误判为 flag 而跳过路径校验。
- **危险删除路径拦截**：`checkDangerousRemovalPaths` 对 `rm`/`rmdir` 目标进行系统关键路径检测（如 `/`、`/usr`、`/home` 等），即使存在 allow 规则也强制 ask。
- **cd + write 拦截**：复合命令中若包含 `cd` 且后续有写操作（`mv`、`cp`、`rm`、输出重定向），由于路径解析基于原始 CWD 而非 cd 后的 CWD，直接 ask 防止绕过。

### 3.4 Sed 安全与模拟（`sedValidation.ts` + `sedEditParser.ts`）
#### 3.4.1 Sed 命令白名单（`sedValidation.ts`）
`checkSedConstraints` 对 `sed` 实施独立于其他路径的严格限制：
- **Pattern 1（行打印）**：`sed -n '1,10p' file` 被允许，但要求 `-n` 存在且所有表达式严格为 `p` 或 `Np`/`N,Mp`。
- **Pattern 2（替换）**：`sed 's/old/new/g' file` 被允许，但 flags 只能是 `g`、`p`、`i`、`I`、`m`、`M` 或一位数字 `1-9`。
- **Denylist**：任何包含 `w`/`W`（写文件）、`e`/`E`（执行命令）、`{`/`}`（块）、注释、`!`（否定）、`y` 后带 `wWeE` 的表达式均被拒绝。

#### 3.4.2 Sed 编辑解析（`sedEditParser.ts`）
`parseSedEditCommand` 专门解析 `sed -i 's/.../.../flags' filepath`：
- 要求必须有 `-i`/`--in-place`。
- 仅支持 `/` 作为分隔符（简化需求）。
- 返回 `SedEditInfo`（filePath、pattern、replacement、flags、extendedRegex）。
- `applySedSubstitution` 将 sed 的 BRE/ERE 转换为 JavaScript `RegExp` 并执行 `content.replace(regex, jsReplacement)`，用于权限预览的确定性写入。

### 3.5 只读约束（`readOnlyValidation.ts`）
`checkReadOnlyConstraints()` 是 `BashTool.isReadOnly` 的实现基础，决定命令能否被自动放行：
- **前置安全门**：`bashCommandIsSafe_DEPRECATED(command)` 必须通过（无注入特征）。
- **子命令级检查**：`splitCommand_DEPRECATED(command).every(subcmd => isCommandReadOnly(subcmd))`。
- **只读命令来源**：
  - `COMMAND_ALLOWLIST`（基于 flag 白名单的解析，如 `git status`、`grep`、`ps`、`fd` 等）。
  - `READONLY_COMMAND_REGEXES`（手写正则兜底，如 `echo`、`cd`、`ls`、`jq`、`pwd` 等）。
- **危险特征拦截**：`containsUnquotedExpansion` 检测未引用的 glob（`?*[]`）和可展开的 `$VAR`（在双引号/未引用位置），防止运行时扩展绕过正则。
- **Git 安全**：
  - 复合命令同时含 `cd` + `git` → 不自动放行（防止 bare repo hook 攻击）。
  - 当前目录是 bare git repo → 不自动放行。
  - 复合命令写入 git internal 路径（`HEAD`、`objects/`、`refs/`、`hooks/`）后再执行 git → 不自动放行。
  - 沙箱开启且 CWD 不是原始 CWD 时，git 命令不自动放行（防止子目录被构造为 bare repo）。

### 3.6 语义安全与注入检测（`bashSecurity.ts`）
`bashCommandIsSafeAsync_DEPRECATED` 运行一组**串行/并行**的 validator，任一返回 `ask` 则整体 ask：
- `validateEmpty` / `validateIncompleteCommands`（以 tab、`-`、`&&` 等开头的残缺命令）。
- `validateSafeCommandSubstitution`（安全 heredoc 替代 `$()` 的早期 allow 路径）。
- `validateGitCommit`（对 `git commit -m "..."` 做快速 allow，但检查 remainder 中的重定向/操作符）。
- `validateJqCommand`（拦截 `jq` 的 `system()` 和危险 flag）。
- `validateShellMetacharacters`（引号内出现 `;|&` 等）。
- `validateDangerousVariables`（变量出现在重定向或管道附近）。
- `validateDangerousPatterns`（反引号、`<()`、`$()`、`${}`、Zsh `=cmd` 等）。
- `validateRedirections`（输入/输出重定向）。
- `validateNewlines` / `validateCarriageReturn`（换行/回车导致 parser differential）。
- `validateIFSInjection`（`$IFS` 变量利用）。
- `validateProcEnvironAccess`（`/proc/*/environ` 读取）。
- `validateMalformedTokenInjection`（shell-quote 解析异常 + 命令分隔符组合）。
- `validateObfuscatedFlags`（ANSI-C 引号 `$'...'`、空引号接 `-`、引号内 flag 等）。
- `validateBackslashEscapedWhitespace`（`echo\ test` 导致的 token 差异）。
- `validateBackslashEscapedOperators`（`\;` 被 splitCommand 规范化为 `;` 导致的二次解析绕过）。
- `validateBraceExpansion`（`{a,b,c}` 扩展绕过）。
- `validateUnicodeWhitespace` / `validateMidWordHash` / `validateCommentQuoteDesync` / `validateQuotedNewline`。

### 3.7 命令语义解释（`commandSemantics.ts`）
`interpretCommandResult()` 为特定命令提供非零退出码的语义解释：
- `grep`/`rg`：exit 1 = "No matches found"（非错误）。
- `find`：exit 1 = "Some directories were inaccessible"。
- `diff`：exit 1 = "Files differ"。
- `test`/`[`：exit 1 = "Condition is false"。

### 3.8 沙箱决策（`shouldUseSandbox.ts`）
`shouldUseSandbox()` 综合以下因素决定是否启用沙箱：
- `SandboxManager.isSandboxingEnabled()` 全局开关。
- `dangerouslyDisableSandbox` 参数 + `areUnsandboxedCommandsAllowed()` 策略。
- `containsExcludedCommand()`：动态配置 `tengu_sandbox_disabled_commands`（ant-only）与用户 settings 中的 `sandbox.excludedCommands`。
- 排除命令支持 exact/prefix/wildcard 匹配，且对复合命令逐个子命令检查。

### 3.9 后台任务与进度轮询
- `LocalShellTask` 提供 `spawnShellTask`、`backgroundExistingForegroundTask`、`registerForeground`/`unregisterForeground`、`backgroundAll` 等能力。
- `TaskOutput`（`src/utils/task/TaskOutput.js`）维护共享轮询器，通过 `startPolling(taskId)` / `stopPolling(taskId)` 每秒读取输出文件，回调 `onProgress`。
- 前台任务在进度阶段通过 `setToolJSX` 渲染 `<BackgroundHint />`，提示用户可按 `Ctrl+B` 后台化。

---

## 4. 关键代码路径与文件引用

### 4.1 核心定义
| 文件 | 职责 | 关键符号 |
|------|------|----------|
| `src/tools/BashTool/BashTool.tsx` | Tool 定义、执行入口、结果后处理 | `BashTool`、`runShellCommand`、`applySedEdit`、`isSearchOrReadBashCommand` |
| `src/tools/BashTool/bashPermissions.ts` | 权限检查总入口、规则匹配、分类器集成 | `bashToolHasPermission`、`bashToolCheckPermission`、`checkSandboxAutoAllow`、`executeAsyncClassifierCheck` |
| `src/tools/BashTool/bashSecurity.ts` | 语义安全校验（注入、绕过、parser differential） | `bashCommandIsSafeAsync_DEPRECATED`、`validateObfuscatedFlags`、`validateBackslashEscapedOperators`、`validateBraceExpansion` |
| `src/tools/BashTool/pathValidation.ts` | 路径提取与目录白名单校验 | `checkPathConstraints`、`PATH_EXTRACTORS`、`validateCommandPaths`、`createPathChecker` |
| `src/tools/BashTool/readOnlyValidation.ts` | 只读命令判定 | `checkReadOnlyConstraints`、`isCommandSafeViaFlagParsing`、`READONLY_COMMAND_REGEXES` |
| `src/tools/BashTool/sedValidation.ts` | Sed 危险操作拦截 | `checkSedConstraints`、`sedCommandIsAllowedByAllowlist` |
| `src/tools/BashTool/sedEditParser.ts` | Sed 编辑解析与 JS 级替换 | `parseSedEditCommand`、`applySedSubstitution` |
| `src/tools/BashTool/shouldUseSandbox.ts` | 沙箱启用决策 | `shouldUseSandbox`、`containsExcludedCommand` |
| `src/tools/BashTool/modeValidation.ts` | 模式相关权限（acceptEdits） | `checkPermissionMode` |
| `src/tools/BashTool/commandSemantics.ts` | 退出码语义解释 | `interpretCommandResult` |
| `src/tools/BashTool/UI.tsx` | 工具使用/进度/结果渲染 | `renderToolUseMessage`、`renderToolUseProgressMessage`、`BackgroundHint` |
| `src/tools/BashTool/BashToolResultMessage.tsx` | 结果消息组件 | `BashToolResultMessage` |
| `src/tools/BashTool/utils.ts` | 通用辅助（图片、空行剥离、CWD 重置） | `isImageOutput`、`resizeShellImageOutput`、`resetCwdIfOutsideProject` |
| `src/tools/BashTool/prompt.ts` | 系统 prompt 片段 | `getSimplePrompt` |
| `src/tools/BashTool/toolName.ts` | 工具名常量（解循环依赖） | `BASH_TOOL_NAME` |

### 4.2 外部依赖
| 文件 | 被 BashTool 如何使用 |
|------|----------------------|
| `src/utils/Shell.ts` | `exec()` 启动 shell 子进程 |
| `src/utils/ShellCommand.ts` | `ExecResult` 类型定义 |
| `src/utils/sandbox/sandbox-adapter.js` | `SandboxManager` 沙箱配置与违规标注 |
| `src/tasks/LocalShellTask/LocalShellTask.tsx` | 后台任务 spawn/foreground/background |
| `src/utils/task/TaskOutput.js` | 共享输出轮询器 |
| `src/utils/bash/ast.ts` | `parseForSecurity`、`parseForSecurityFromAst`、`checkSemantics`、`SimpleCommand`、`Redirect` |
| `src/utils/bash/parser.js` | `parseCommandRaw`、`PARSE_ABORTED` |
| `src/utils/bash/commands.js` | `splitCommand_DEPRECATED`、`splitCommandWithOperators`、`extractOutputRedirections` |
| `src/utils/bash/shellQuote.js` | `tryParseShellCommand` |
| `src/utils/permissions/bashClassifier.js` | `classifyBashCommand` |
| `src/utils/permissions/PermissionResult.js` | `PermissionResult` 类型 |
| `src/utils/permissions/permissions.js` | `createPermissionRequestMessage`、`getRuleByContentsForTool` |
| `src/utils/permissions/shellRuleMatching.js` | `parsePermissionRule`、`matchWildcardPattern` |
| `src/utils/permissions/pathValidation.js` | `validatePath`、`isDangerousRemovalPath` |
| `src/utils/permissions/filesystem.js` | `allWorkingDirectories`、`pathInAllowedWorkingPath` |
| `src/utils/toolResultStorage.js` | `buildLargeToolResultMessage`、`ensureToolResultsDir` |
| `src/services/analytics/index.js` | `logEvent` 埋点 |
| `src/services/mcp/vscodeSdkMcp.js` | `notifyVscodeFileUpdated` |
| `src/utils/fileHistory.js` | `fileHistoryTrackEdit` |
| `src/utils/claudeCodeHints.js` | `extractClaudeCodeHints` |

### 4.3 调用方
| 文件 | 调用点 |
|------|--------|
| `src/tools.ts` | `getAllBaseTools()` 注册 `BashTool` |
| `src/services/tools/toolExecution.ts` | 通用执行框架调用 `BashTool.call()`、`BashTool.checkPermissions()`；对 Bash 提前启动 `startSpeculativeClassifierCheck` |
| `src/services/tools/StreamingToolExecutor.ts` | 流式调度器引用 `BASH_TOOL_NAME` |
| `src/bridge/sessionRunner.ts` | 会话运行器引用 `BashTool` |
| `src/hooks/toolPermission/handlers/interactiveHandler.ts` | 交互式权限处理引用 Bash |
| `src/components/permissions/BashPermissionRequest/BashPermissionRequest.tsx` | Bash 专用权限弹窗 |
| `src/components/permissions/SedEditPermissionRequest/SedEditPermissionRequest.tsx` | Sed 编辑权限弹窗 |

---

## 5. 依赖与外部交互

### 5.1 与权限子系统的交互
BashTool 的权限检查是**全产品最复杂**的，涉及多个子系统协同：
1. **静态规则引擎**：基于 `PermissionRule` 的 exact/prefix/wildcard 匹配（`shellRuleMatching.js`）。
2. **路径验证引擎**：基于 allowed working directories 的文件系统边界（`pathValidation.js`、`filesystem.js`）。
3. **语义分类器**：基于 LLM 的 `bashClassifier.js`，对 prompt 中用户描述的 allow/deny/ask 规则做语义匹配。
4. **模式分类器**：`TRANSCRIPT_CLASSIFIER` 在 auto 模式下替代传统规则引擎。
5. **只读自动放行**：`readOnlyValidation.ts` 对纯读取命令提供零弹窗体验。
6. **沙箱自动放行**：`SandboxManager.isAutoAllowBashIfSandboxedEnabled()` 在沙箱开启时对无显式规则命令自动 allow。

### 5.2 与后台任务子系统的交互
- `runShellCommand` 通过 `spawnShellTask` 将运行中的 shell 命令“迁移”到后台任务表（`AppState.tasks`）。
- 迁移时复用同一个 `ShellCommand` 实例，避免重复启动进程。
- 后台任务输出继续写入 `TaskOutput` 管理的磁盘文件，用户后续可通过 `TaskOutputTool` 或任务通知读取。

### 5.3 与沙箱子系统的交互
- `shouldUseSandbox(input)` 在 `runShellCommand` 调用 `exec()` 前决定 sandbox 参数。
- 执行完成后，`SandboxManager.annotateStderrWithSandboxFailures()` 检查 stderr 中是否包含 sandbox violation 标签，并追加到输出中供 UI 提取展示。
- `dangerouslyDisableSandbox` 需要同时满足 `SandboxManager.areUnsandboxedCommandsAllowed()` 才会生效。

### 5.4 与模型 prompt 的交互
- `getSimplePrompt()`（`prompt.ts`）向模型注入 Bash 工具使用规范：
  - 优先使用专用工具（`FileReadTool`、`GrepTool`、`FileEditTool`）而非 `cat/grep/sed/echo`。
  - 禁止不必要的 `sleep`；长耗时命令使用 `run_in_background`。
  - 多命令并行/串行规范。
  - Git 安全协议（不 skip hooks、不 amend、不 force push）。
  - 沙箱限制说明（可读/可写目录、网络白名单）。

---

## 6. 风险、边界与改进建议

### 6.1 已知风险与边界

#### 6.1.1 Parser Differential 风险（历史漏洞集中区）
- **shell-quote vs bash**：`splitCommand_DEPRECATED` 和 `tryParseShellCommand` 基于 `shell-quote` 库，与真实 bash 在换行、回车、反斜杠、引号嵌套、空引号拼接等方面存在持续不断的 parser differential。历史上已修复的绕过包括 `\;` 二次解析、`\r` 分隔符差异、`'\'` 导致的引号追踪 desync、`"` 在双引号中的解析差异等。
- **Tree-sitter 尚未完全接管**：当前 `TREE_SITTER_BASH_SHADOW` 仅做观测，legacy 路径仍是权威；一旦 shadow 数据足够，切换到 tree-sitter 主路径可显著降低 regex-based 绕过面。

#### 6.1.2 权限规则匹配的面积与误杀
- **固定点迭代复杂度**：`filterRulesByContentsMatchingInput` 对复合命令可能生成大量候选命令（理论上指数增长，实际被 `MAX_SUBCOMMANDS_FOR_SECURITY_CHECK = 50` 限制）。
- **前缀规则与复合命令**：当前策略是 prefix/wildcard 规则**完全不匹配**复合命令（`splitCommand().length > 1`），这导致用户保存的 `Bash(npm install:*)` 规则对 `npm install && npm run build` 无效，必须逐条确认。

#### 6.1.3 只读自动放行的绕过历史
- `isCommandReadOnly` 依赖手写正则与 flag 白名单，历史上多次被新 flag、变量扩展、brace expansion、glob expansion 绕过。虽然已叠加 `containsUnquotedExpansion` 等补丁，但新增命令或 flags 时仍需极度谨慎。

#### 6.1.4 后台化与资源泄漏
- `runShellCommand` 的 AsyncGenerator 在命令完成后必须 `shellCommand.cleanup()`。当前代码在多个分支（提前完成、后台化、异常中断）中都有 cleanup，但任何新增分支都容易遗漏，导致 fd 泄漏或 poller 残留。

#### 6.1.5 大输出持久化的竞态
- 大输出通过 `link()` 或 `copyFile()` 从 `TaskOutput` 临时文件复制到 `tool-results` 目录。若命令在复制前被中断或文件被清理，可能产生 `ENOENT`；当前 catch 后静默降级，但模型看不到完整输出也看不到明确错误。

#### 6.1.6 Sed 模拟编辑的局限性
- `parseSedEditCommand` 仅支持 `/` 分隔符，且仅支持单个 `s` 替换表达式。复杂 sed（多表达式、地址范围、hold space、其他命令）会回退到真实 sed 执行，权限预览与真实执行可能不一致。

### 6.2 改进建议

#### 6.2.1 全面迁移至 Tree-sitter AST 主路径
- **建议**：在 shadow 数据验证完成后，将 `TREE_SITTER_BASH`（非 shadow）设为默认开启，逐步废弃 `splitCommand_DEPRECATED` 和 `bashCommandIsSafeAsync_DEPRECATED` 中的大量 regex validator。
- **收益**：一次性消除 parser differential 类漏洞；`SimpleCommand.argv` 可直接用于路径提取与 flag 校验，避免二次 tokenize。
- **代价**：需要确保 tree-sitter WASM 在所有目标平台（macOS、Linux、Windows）稳定加载，并处理解析失败时的优雅降级。

#### 6.2.2 统一命令安全校验接口
- **建议**：将 `bashSecurity.ts` 中的 20+ 个 validator 抽象为基于 AST 的 visitor 模式，而不是逐字符 regex。
- **收益**：新绕过模式只需在 AST visitor 中增加一个节点检查，维护成本更低；且能正确处理引号嵌套、转义等边界。

#### 6.2.3 前缀规则支持复合命令的有限匹配
- **建议**：对复合命令中的**每个子命令**单独应用前缀规则（类似 deny 规则已经做的那样），而不是一刀切拒绝前缀匹配。
- **收益**：提升用户体验，减少重复弹窗；同时保留安全性（每个子命令仍独立校验）。

#### 6.2.4 后台任务生命周期可视化增强
- **建议**：在 `BashToolResultMessage` 中增加后台任务的实时状态指示（运行中/已完成/已失败），而不仅仅是显示 `backgroundTaskId`。
- **收益**：用户无需手动调用 `TaskOutputTool` 即可感知后台任务进展。

#### 6.2.5 大输出持久化错误显式化
- **建议**：当 `link/copyFile` 失败时，在 `mapToolResultToToolResultBlockParam` 中向模型返回明确的错误片段（如 `<error>Output too large but persistence failed: ${reason}</error>`），而不是仅返回截断的 stdout 预览。

#### 6.2.6 将 `readOnlyValidation.ts` 的 regex 迁移到 `COMMAND_ALLOWLIST`
- **建议**：逐步淘汰 `READONLY_COMMAND_REGEXES` 手写正则，将所有只读命令纳入 `COMMAND_ALLOWLIST` 的显式 flag 白名单体系。
- **收益**：`validateFlags` 对 flag 参数类型有结构化校验，比正则更可靠；且已有 `containsUnquotedExpansion` 作为兜底。

#### 6.2.7 减少 `bashPermissions.ts` 的 DCE 脆弱性
- **现状**：`bashPermissions.ts` 多次因为 Bun 的 `feature()` DCE complexity cliff 导致 `feature('BASH_CLASSIFIER')` 被错误优化为 `false`，从而静默丢弃 `pendingClassifierCheck`。团队已通过把代码拆分为独立函数（如 `checkEarlyExitDeny`、`checkSemanticsDeny`、`filterCdCwdSubcommands`）来缓解。
- **建议**：长期考虑将 `bashToolHasPermission` 拆分为多个模块文件（如 `bashPermissions/astPhase.ts`、`bashPermissions/rulePhase.ts`、`bashPermissions/classifierPhase.ts`），从根本上降低单函数复杂度。

---

## 7. 附录：关键常量速查

| 常量 | 值 | 含义 |
|------|-----|------|
| `PROGRESS_THRESHOLD_MS` | 2000 | 开始显示进度的超时阈值 |
| `ASSISTANT_BLOCKING_BUDGET_MS` | 15000 | Assistant 模式下自动后台化的阻塞预算 |
| `MAX_SUBCOMMANDS_FOR_SECURITY_CHECK` | 50 | 安全校验前复合命令子命令数上限 |
| `MAX_SUGGESTED_RULES_FOR_COMPOUND` | 5 | 复合命令建议的权限规则数上限 |
| `MAX_PERSISTED_SIZE` | 64 MB | 超大输出持久化时的截断上限 |
| `TOOL_SUMMARY_MAX_LENGTH` | 来自 `toolLimits.ts` | 工具摘要最大字符数 |

---

*文档生成时间：2026-04-01*
*研究执行器：kimi / model：k2p5*
