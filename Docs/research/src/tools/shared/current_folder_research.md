# src/tools/shared 目录研究文档

> 研究范围：`src/tools/shared` 及其直接上下文依赖（调用方、被调用方、配置、测试、脚本）。
> 研究时间：2026-04-01
> 执行器：kimi (k2p5)

---

## 场景与职责

`src/tools/shared` 是 Claude Code 工具链的共享能力层，当前仅包含两个核心模块，分别支撑两条独立但关键的产品能力线：

### 1. Git 操作追踪（`gitOperationTracking.ts`）

在 AI 辅助编程的闭环中，用户大量通过 `BashTool` / `PowerShellTool` 执行 `git commit`、`git push`、`gh pr create` 等命令。该模块负责：
- **指标采集**：将成功的 Git 操作转化为 OTLP Counter（`commitCounter`、`prCounter`）和 analytics 事件（`tengu_git_operation`），用于产品使用分析。
- **会话摘要增强**：在 `collapseReadSearch` 折叠组中，把 "committed abc123, created PR #42" 等高价值操作提取出来，提升 transcript 可读性。
- **会话-PR 自动关联**：当检测到 `gh pr create` 成功并输出 PR URL 时，自动调用 `linkSessionToPR`，把当前 session 与 GitHub PR 绑定，支持跨会话恢复上下文。

### 2. 多智能体 Spawning（`spawnMultiAgent.ts`）

支撑 Agent Swarms（Teammate）功能，允许 Leader 智能体动态创建子智能体（Teammate）并行执行任务。该模块是 `AgentTool` 的底层执行器，负责：
- **进程级隔离**：通过 tmux / iTerm2 pane 创建独立的子 Claude Code 进程，每个子进程拥有独立的终端界面。
- **进程内隔离**：当 pane backend 不可用时，回退到 In-Process 模式，利用 `AsyncLocalStorage` 在同进程内创建轻量级 teammate。
- **配置继承**：将 Leader 的权限模式（`--dangerously-skip-permissions` / `--permission-mode`）、模型（`--model`）、设置文件（`--settings`）、插件（`--plugin-dir`）、Chrome 标志等通过 CLI flags 传递给子进程。
- **生命周期管理**：注册后台任务、写入团队文件（team file）、通过 mailbox 发送初始指令、绑定 abort 事件以在任务取消时自动 kill pane。

---

## 功能点目的

### `gitOperationTracking.ts`

| 导出符号 | 可见性 | 功能目的 | 主要调用方 |
|---------|--------|---------|-----------|
| `trackGitOperations` | `export` | 在 Shell 命令执行成功后，检测命令类型并上报指标/事件 | `BashTool.tsx`, `PowerShellTool.tsx` |
| `detectGitOperation` | `export` | 扫描命令+输出，提取 commit/push/branch/PR 结构化信息 | `collapseReadSearch.ts` |
| `parseGitCommitId` | `export` | 从 `git commit` / `git cherry-pick` 输出解析 7+ 位 SHA | `toolExecution.ts`（遥测） |
| `gitCmdRe` | `private` | 构建容忍 git 全局选项的正则工厂 | 模块内部 |
| `parsePrUrl` / `findPrInStdout` | `private` | 从 stdout 提取 GitHub PR URL 并解析仓库/编号 | 模块内部 |
| `parseGitPushBranch` | `private` | 从 push ref update 行解析分支名 | 模块内部 |
| `parsePrNumberFromText` | `private` | 从 `gh pr merge/close/ready` 纯文本输出提取 PR 编号 | 模块内部 |
| `parseRefFromCommand` | `private` | 从 `git merge <ref>` / `git rebase <ref>` 提取目标 ref | 模块内部 |

### `spawnMultiAgent.ts`

| 导出符号 | 可见性 | 功能目的 | 主要调用方 |
|---------|--------|---------|-----------|
| `spawnTeammate` | `export` | 创建 teammate 的**唯一公共入口** | `AgentTool.tsx` |
| `resolveTeammateModel` | `export` | 解析 teammate 模型：处理 `'inherit'` 别名、用户配置、leader 模型、hardcoded fallback | `AgentTool.tsx`, 模块内部 |
| `generateUniqueTeammateName` | `export` | 在 team 内去重名称，自动追加数字后缀（`tester-2`） | 模块内部 |
| `handleSpawn` | `private` | 路由分发：优先 in-process，否则 pane backend，失败则 fallback | 模块内部 |
| `handleSpawnSplitPane` | `private` | **默认 pane 模式**：在当前窗口（tmux 内）或外部 `claude-swarm` session（tmux 外）创建 split pane | 模块内部 |
| `handleSpawnSeparateWindow` | `private` | **Legacy 窗口模式**：每个 teammate 独占一个 tmux window | 模块内部 |
| `handleSpawnInProcess` | `private` | **进程内模式**：调用 `spawnInProcessTeammate` + `startInProcessTeammate` | 模块内部 |
| `registerOutOfProcessTeammateTask` | `private` | 为 tmux/iTerm2 teammate 注册 `InProcessTeammateTaskState`，绑定 abort → `killPane` | 模块内部 |
| `buildInheritedCliFlags` | `private` | 构建需要传递给子进程的 CLI flags 字符串 | 模块内部 |
| `getTeammateCommand` | `private` | 决定启动 teammate 的二进制路径（bundled 用 `execPath`，node 用 `argv[1]`） | 模块内部 |
| `hasSession` / `ensureSession` | `private` | tmux session 存在性检查与创建（仅用于 `handleSpawnSeparateWindow`） | 模块内部 |

---

## 具体技术实现

### 一、Git 操作追踪实现

#### 1.1 正则匹配策略（Shell-Agnostic）

模块不解析 AST，而是对**原始命令字符串**做正则匹配。这一定位使其同时兼容 Bash 和 PowerShell（两者都以相同 argv 调用外部二进制）。

```typescript
// src/tools/shared/gitOperationTracking.ts:23-27
function gitCmdRe(subcmd: string, suffix = ''): RegExp {
  return new RegExp(
    `\\bgit(?:\\s+-[cC]\\s+\\S+|\\s+--\\S+=\\S+)*\\s+${subcmd}\\b${suffix}`,
  )
}
```

该正则特意容忍 git 全局选项（如 `git -c commit.gpgsign=false commit`、`git --git-dir=/path commit`），以覆盖模型在 signing 失败后重试的常见模式。

#### 1.2 检测矩阵

| 操作 | 命令检测 | 输出验证 | 输出解析逻辑 |
|------|---------|---------|-------------|
| `git commit` | `GIT_COMMIT_RE.test(command)` | 必须匹配 `[branch abc1234] message` | `parseGitCommitId` 提取 SHA |
| `git cherry-pick` | `GIT_CHERRY_PICK_RE.test(command)` | 同上 | SHA 提取，kind 标记为 `cherry-picked` |
| `git push` | `GIT_PUSH_RE.test(command)` | 匹配 ref update 行 | `parseGitPushBranch` 提取分支名 |
| `git merge` | `GIT_MERGE_RE.test(command)` | 输出含 `Fast-forward` 或 `Merge made by` | `parseRefFromCommand` 提取 ref |
| `git rebase` | `GIT_REBASE_RE.test(command)` | 输出含 `Successfully rebased` | `parseRefFromCommand` 提取 ref |
| `gh pr *` | 6 条独立正则（create/edit/merge/comment/close/ready） | 提取 PR URL 或 PR 编号 | `findPrInStdout` / `parsePrNumberFromText` |
| `glab mr create` | `/\bglab\s+mr\s+create\b/` | 无（仅命令匹配） | 直接计数 |
| `curl` PR 创建 | `\bcurl\b` + (`-X POST` / `--request POST` / `-d`) | URL 匹配 `/pulls\|pull-requests\|merge_requests`（不含子资源 `/\d`） | 直接计数 |

**关键设计**：`detectGitOperation` 采用"命令匹配 + 输出验证"双重门，避免 `git log` 等只读命令的输出被误检。`trackGitOperations` 则仅依赖命令匹配（因为它在命令成功执行后即被调用，无需再次验证输出语义）。

#### 1.3 指标与事件上报流程

```
BashTool.call() / PowerShellTool.call()
  └── trackGitOperations(command, exitCode, stdout)
        ├── exitCode !== 0 → 直接返回（仅追踪成功操作）
        ├── git commit 匹配
        │     ├── logEvent('tengu_git_operation', { operation: 'commit' })
        │     ├── 若含 --amend → 额外 logEvent('tengu_git_operation', { operation: 'commit_amend' })
        │     └── getCommitCounter()?.add(1)          // OTLP Counter
        ├── git push 匹配
        │     └── logEvent('tengu_git_operation', { operation: 'push' })
        ├── gh pr create 匹配
        │     ├── logEvent('tengu_git_operation', { operation: 'pr_create' })
        │     ├── getPrCounter()?.add(1)
        │     └── 若 stdout 含 PR URL
        │           └── 动态 import('../../utils/sessionStorage.js')
        │                 └── linkSessionToPR(sessionId, prNumber, prUrl, prRepository)
        ├── gh pr edit/merge/comment/close/ready 匹配
        │     └── 对应 logEvent
        ├── glab mr create 匹配
        │     ├── logEvent('tengu_git_operation', { operation: 'pr_create' })
        │     └── getPrCounter()?.add(1)
        └── curl POST + PR endpoint 匹配
              ├── logEvent('tengu_git_operation', { operation: 'pr_create' })
              └── getPrCounter()?.add(1)
```

**注意**：`linkSessionToPR` 采用**动态 import**（`void import('../../utils/sessionStorage.js').then(...)`），目的是避免与 `sessionStorage.ts` 之间产生静态循环依赖。

#### 1.4 摘要检测流程（collapseReadSearch）

```
collapseReadSearchGroups()
  └── scanBashResultForGitOps(msg, group)
        ├── 仅处理 type === 'user' 且含 stdout/stderr 的消息
        ├── 合并 stdout + '\n' + stderr（git push 的 ref update 在 stderr）
        └── 对 group.bashCommands 中记录的每个命令
              └── detectGitOperation(command, combined)
                    ├── commit  → group.commits.push({ sha, kind })
                    ├── push    → group.pushes.push({ branch })
                    ├── branch  → group.branches.push({ ref, action })
                    └── pr      → group.prs.push({ number, url?, action })
```

最终 `createCollapsedGroup()` 将这些数组渲染为 "committed abc123, pushed main, created PR #42" 的折叠摘要文本。

---

### 二、多智能体 Spawning 实现

#### 2.1 架构总览

```
AgentTool.call()
  └── spawnTeammate(config, toolUseContext)
        └── handleSpawn(input, context)
              ├── isInProcessEnabled() === true
              │     └── handleSpawnInProcess()
              │
              └── isInProcessEnabled() === false
                    ├── detectAndGetBackend() 预检
                    │     ├── 成功 → 继续 pane 模式
                    │     └── 失败
                    │           └── getTeammateModeFromSnapshot() === 'auto'
                    │                 ? markInProcessFallback() → handleSpawnInProcess()
                    │                 : throw error（显式 tmux 配置时报错）
                    │
                    └── use_splitpane !== false
                          ? handleSpawnSplitPane()
                          : handleSpawnSeparateWindow()
```

三种执行后端的对比：

| 后端 | 实现文件 | 进程隔离 | UI 呈现 | 适用场景 |
|------|---------|---------|---------|---------|
| **In-Process** | `spawnInProcess.ts` + `inProcessRunner.ts` | 同进程 `AsyncLocalStorage` | 无独立 pane，通过任务 pill 可见 | 非交互式会话、无 tmux/iTerm2、auto fallback |
| **Split Pane** | `teammateLayoutManager.ts` + backend registry | 独立进程（tmux/iTerm2） | 当前窗口 split（leader 左，teammates 右）或外部 `claude-swarm` session | 默认首选 |
| **Separate Window** | `spawnMultiAgent.ts` 内联 tmux 命令 | 独立进程（tmux） | 每个 teammate 一个 tmux window | Legacy，需显式 `use_splitpane: false` |

#### 2.2 Backend 检测与选择（`detectAndGetBackend`）

检测逻辑位于 `src/utils/swarm/backends/registry.ts`，核心规则：

1. **非交互式会话**（`-p` 模式）：`isInProcessEnabled()` 强制返回 `true`。
2. **显式 `teammateMode: 'in-process'`**：强制 in-process。
3. **显式 `teammateMode: 'tmux'`**：强制 pane backend，检测失败则抛出错误（不 fallback）。
4. **Auto 模式**（默认）：
   - 如果在 tmux 内 → `TmuxBackend`
   - 如果在 iTerm2 且 `it2` CLI 可用 → `ITermBackend`
   - 如果 tmux 命令可用 → `TmuxBackend`（外部 session）
   - 否则 → 抛出错误，由 `handleSpawn` 捕获并 fallback 到 in-process

**iTerm2 未配置处理**：当 `detectAndGetBackend()` 返回 `needsIt2Setup === true` 时，`handleSpawnSplitPane` 会渲染 `It2SetupPrompt`（React JSX），等待用户选择：
- `'installed'`：重新检测（此时 it2 已可用）
- `'use-tmux'`：保存偏好为 tmux，重置检测缓存后重新检测
- `'cancelled'`：抛出错误，终止 spawn

#### 2.3 Split Pane 模式详细流程

```typescript
// 关键代码路径：spawnMultiAgent.ts:305-539
async function handleSpawnSplitPane(input, context) {
  // 1. 解析模型与团队
  const model = resolveTeammateModel(input.model, getAppState().mainLoopModel)
  const teamName = input.team_name || appState.teamContext?.teamName
  if (!teamName) throw new Error('team_name is required...')

  // 2. 名称去重与 ID 生成
  const uniqueName = await generateUniqueTeammateName(name, teamName)
  const sanitizedName = sanitizeAgentName(uniqueName)   // 去除 @ 符号
  const teammateId = formatAgentId(sanitizedName, teamName)  // name@team

  // 3. Backend 检测与 it2 setup 处理
  let detectionResult = await detectAndGetBackend()
  if (detectionResult.needsIt2Setup) { /* 显示 It2SetupPrompt */ }

  // 4. 创建 pane 并分配颜色
  const insideTmux = await isInsideTmux()
  const teammateColor = assignTeammateColor(teammateId)
  const { paneId, isFirstTeammate } = await createTeammatePaneInSwarmView(sanitizedName, teammateColor)
  if (isFirstTeammate && insideTmux) await enablePaneBorderStatus()

  // 5. 构建启动命令
  const binaryPath = getTeammateCommand()  // bundled ? execPath : argv[1]
  const teammateArgs = [
    `--agent-id ${quote([teammateId])}`,
    `--agent-name ${quote([sanitizedName])}`,
    `--team-name ${quote([teamName])}`,
    `--agent-color ${quote([teammateColor])}`,
    `--parent-session-id ${quote([getSessionId()])}`,
    plan_mode_required ? '--plan-mode-required' : '',
    agent_type ? `--agent-type ${quote([agent_type])}` : '',
  ].filter(Boolean).join(' ')

  let inheritedFlags = buildInheritedCliFlags({
    planModeRequired: plan_mode_required,
    permissionMode: appState.toolPermissionContext.mode,
  })
  // 若 teammate 指定了自定义 model，移除继承的 --model 并替换
  if (model) {
    inheritedFlags = inheritedFlags
      .split(' ')
      .filter((flag, i, arr) => flag !== '--model' && arr[i - 1] !== '--model')
      .join(' ')
    inheritedFlags = inheritedFlags
      ? `${inheritedFlags} --model ${quote([model])}`
      : `--model ${quote([model])}`
  }

  const envStr = buildInheritedEnvVars()  // 来自 spawnUtils.ts
  const spawnCommand = `cd ${quote([workingDir])} && env ${envStr} ${quote([binaryPath])} ${teammateArgs}${flagsStr}`

  // 6. 发送命令到 pane（外部 session 时使用 swarm socket）
  await sendCommandToPane(paneId, spawnCommand, !insideTmux)

  // 7. 注册 AppState、后台任务、团队文件
  setAppState(prev => ({ ...prev, teamContext: { teammates: { [teammateId]: {...} } } }))
  registerOutOfProcessTeammateTask(setAppState, { teammateId, sanitizedName, teamName, ... })
  teamFile.members.push({ agentId: teammateId, name: sanitizedName, ... })
  await writeTeamFileAsync(teamName, teamFile)

  // 8. 通过 mailbox 发送初始 prompt（tmux 模式 teammate 会轮询 inbox）
  await writeToMailbox(sanitizedName, { from: TEAM_LEAD_NAME, text: prompt }, teamName)
}
```

#### 2.4 In-Process 模式详细流程

```typescript
// 关键代码路径：spawnMultiAgent.ts:840-1032
async function handleSpawnInProcess(input, context) {
  // 1-2. 解析配置、查找 CustomAgentDefinition（若 agent_type 存在）
  let agentDefinition: CustomAgentDefinition | undefined
  if (agent_type) {
    const foundAgent = allAgents.find(a => a.agentType === agent_type)
    if (foundAgent && isCustomAgent(foundAgent)) agentDefinition = foundAgent
  }

  // 3. 创建 in-process teammate 上下文
  const config = { name: sanitizedName, teamName, prompt, color: teammateColor, planModeRequired, model }
  const result = await spawnInProcessTeammate(config, context)
  if (!result.success) throw new Error(result.error)

  // 4. 启动执行循环（fire-and-forget）
  if (result.taskId && result.teammateContext && result.abortController) {
    startInProcessTeammate({
      identity: { agentId: teammateId, agentName: sanitizedName, teamName, ... },
      taskId: result.taskId,
      prompt,
      description: input.description,
      model,
      agentDefinition,
      teammateContext: result.teammateContext,
      toolUseContext: { ...context, messages: [] },  // 关键：不传递父消息，避免 pin 住历史
      abortController: result.abortController,
      invokingRequestId: input.invokingRequestId,
    })
  }

  // 5. 更新 AppState 与团队文件（**不通过 mailbox 发送 prompt**，避免与 startInProcessTeammate 重复）
  setAppState(prev => { /* ... */ })
  await writeTeamFileAsync(teamName, teamFile)
}
```

**关键差异**：in-process teammate **不**使用 mailbox 接收初始 prompt，因为 `startInProcessTeammate` 已直接将 prompt 注入其对话循环；若同时写 mailbox，会导致重复欢迎消息。

#### 2.5 配置继承机制（`buildInheritedCliFlags`）

`spawnMultiAgent.ts` 内部定义了一个 `buildInheritedCliFlags`，与 `src/utils/swarm/spawnUtils.ts` 中的同名函数**存在代码重复**。两者功能高度重叠，但 `spawnUtils.ts` 版本额外传递了 `--teammate-mode`。

`spawnMultiAgent.ts` 版本的继承规则：

| 配置项 | 继承条件 | 生成的 flag |
|--------|---------|------------|
| Bypass Permissions | `permissionMode === 'bypassPermissions'` 或 `getSessionBypassPermissionsMode()` 为 true，且 **非 plan mode** | `--dangerously-skip-permissions` |
| Accept Edits | `permissionMode === 'acceptEdits'` | `--permission-mode acceptEdits` |
| Auto Mode | `permissionMode === 'auto'` | `--permission-mode auto` |
| Model Override | `getMainLoopModelOverride()` 有值 | `--model <value>` |
| Settings Path | `getFlagSettingsPath()` 有值 | `--settings <path>` |
| Inline Plugins | `getInlinePlugins()` 非空 | 每个生成 `--plugin-dir <dir>` |
| Chrome Flag | `getChromeFlagOverride() === true/false` | `--chrome` / `--no-chrome` |

**安全设计**：当 `planModeRequired === true` 时，**显式跳过** `--dangerously-skip-permissions` 的继承，确保 plan mode 的审批流程不被绕过。

#### 2.6 模型解析策略（`resolveTeammateModel`）

```typescript
// spawnMultiAgent.ts:93-101
export function resolveTeammateModel(inputModel: string | undefined, leaderModel: string | null): string {
  if (inputModel === 'inherit') {
    return leaderModel ?? getDefaultTeammateModel(leaderModel)
  }
  return inputModel ?? getDefaultTeammateModel(leaderModel)
}
```

- `'inherit'` 别名（来自 agent frontmatter）被解析为 leader 的当前模型；若 leader 模型尚未设置（`null`），则 fallback 到默认模型。
- `getDefaultTeammateModel` 的优先级：
  1. `getGlobalConfig().teammateDefaultModel`（用户显式配置）
  2. `leaderModel`（用户选择 "Default" 时跟随 leader）
  3. `getHardcodedTeammateModelFallback()`（最终兜底，通常是 Opus）

#### 2.7 后台任务注册与生命周期清理

`registerOutOfProcessTeammateTask` 为 tmux/iTerm2 teammate 创建 `InProcessTeammateTaskState` 并注册到 `AppState.tasks`：

```typescript
// spawnMultiAgent.ts:760-834
function registerOutOfProcessTeammateTask(setAppState, { teammateId, paneId, insideTmux, backendType, ... }) {
  const taskId = generateTaskId('in_process_teammate')
  const taskState: InProcessTeammateTaskState = {
    ...createTaskStateBase(taskId, 'in_process_teammate', description, toolUseId),
    type: 'in_process_teammate',
    status: 'running',
    identity: { agentId: teammateId, agentName: sanitizedName, teamName, ... },
    prompt,
    abortController,
    // ...
  }
  registerTask(taskState, setAppState)

  abortController.signal.addEventListener('abort', () => {
    if (isPaneBackend(backendType)) {
      void getBackendByType(backendType).killPane(paneId, !insideTmux)
    }
  }, { once: true })
}
```

这使得 tmux teammate 也能像 in-process teammate 一样出现在任务 pill 和任务对话框中，并且当用户点击取消时，自动调用对应 backend 的 `killPane` 进行清理。

---

## 关键代码路径与文件引用

### Git 操作追踪

| 文件 | 引用方式 | 用途 |
|------|---------|------|
| `src/tools/shared/gitOperationTracking.ts` | 核心实现 | Git 操作检测、指标上报、PR 关联 |
| `src/tools/BashTool/BashTool.tsx:683` | `import { trackGitOperations } from '../shared/gitOperationTracking.js'` | Bash 执行成功后调用追踪 |
| `src/tools/PowerShellTool/PowerShellTool.tsx:504` | 同上 | PowerShell 执行成功后调用追踪（含 pre-flight sentinel 保护） |
| `src/utils/collapseReadSearch.ts:570` | `import { detectGitOperation } from '../tools/shared/gitOperationTracking.js'` | 生成折叠摘要中的 Git 操作信息 |
| `src/services/tools/toolExecution.ts:46` | `import { parseGitCommitId } from '../../tools/shared/gitOperationTracking.js'` | 提取 commit ID 用于遥测 |

### 多智能体 Spawning

| 文件 | 引用方式 | 用途 |
|------|---------|------|
| `src/tools/shared/spawnMultiAgent.ts` | 核心实现 | Teammate spawning 主逻辑（1093 行） |
| `src/tools/AgentTool/AgentTool.tsx:290` | `import { spawnTeammate } from '../shared/spawnMultiAgent.js'` | AgentTool 中 spawn teammate |
| `src/utils/swarm/spawnInProcess.ts` | 被 `handleSpawnInProcess` import | In-process spawning 实现 |
| `src/utils/swarm/inProcessRunner.ts` | 被 `handleSpawnInProcess` import | In-process 执行循环 |
| `src/utils/swarm/teammateLayoutManager.ts` | 被 `handleSpawnSplitPane` import | Pane 创建与管理 |
| `src/utils/swarm/backends/registry.ts` | 被 `handleSpawn` import | Backend 检测与注册 |
| `src/utils/swarm/teamHelpers.ts` | 被多个 handler import | 团队文件读写 |
| `src/utils/teammateMailbox.ts` | 被 `handleSpawnSplitPane` / `handleSpawnSeparateWindow` import | Mailbox 消息发送 |
| `src/utils/swarm/spawnUtils.ts` | 被 `handleSpawnSplitPane` / `handleSpawnSeparateWindow` import | `buildInheritedEnvVars` |
| `src/utils/agentId.ts` | 被 `spawnMultiAgent.ts` import | `formatAgentId` |
| `src/Task.ts` | 被 `spawnMultiAgent.ts` import | `createTaskStateBase`, `generateTaskId` |
| `src/Tool.ts` | 被 `spawnMultiAgent.ts` import | `ToolUseContext` 类型 |

---

## 依赖与外部交互

### Git 操作追踪依赖图

```
gitOperationTracking.ts
├── ../../bootstrap/state.js
│   ├── getCommitCounter() → OTLP Counter (AttributedCounter | null)
│   └── getPrCounter() → OTLP Counter
├── ../../services/analytics/index.js
│   └── logEvent(eventName, metadata) → 分析事件上报（支持采样与队列）
└── ../../utils/sessionStorage.js (动态导入，避免循环依赖)
    └── linkSessionToPR(sessionId, prNumber, prUrl, prRepository) → 会话-PR 关联持久化
```

### Spawning 依赖图

```
spawnMultiAgent.ts
├── React
│   └── It2SetupPrompt (JSX 组件，用于 iTerm2 配置引导)
├── ../../bootstrap/state.js
│   ├── getSessionId(), getMainLoopModelOverride(), getFlagSettingsPath()
│   ├── getInlinePlugins(), getChromeFlagOverride(), getSessionBypassPermissionsMode()
│   └── getGlobalConfig() → teammateDefaultModel
├── ../../state/AppState.js → AppState 类型定义
├── ../../Task.js → createTaskStateBase, generateTaskId
├── ../../Tool.js → ToolUseContext, SetToolJSXFn 等类型
├── ../../utils/swarm/backends/registry.js
│   ├── detectAndGetBackend(), getBackendByType(), resetBackendDetection()
│   ├── isInProcessEnabled(), markInProcessFallback()
│   └── getTeammateModeFromSnapshot()
├── ../../utils/swarm/backends/types.js → BackendType, isPaneBackend
├── ../../utils/swarm/teammateLayoutManager.js
│   ├── createTeammatePaneInSwarmView(), sendCommandToPane()
│   ├── assignTeammateColor(), enablePaneBorderStatus()
│   └── isInsideTmux()
├── ../../utils/swarm/spawnInProcess.js → spawnInProcessTeammate
├── ../../utils/swarm/inProcessRunner.js → startInProcessTeammate
├── ../../utils/swarm/teamHelpers.js → readTeamFileAsync, writeTeamFileAsync, sanitizeAgentName
├── ../../utils/swarm/constants.js → SWARM_SESSION_NAME, TEAM_LEAD_NAME, TEAMMATE_COMMAND_ENV_VAR
├── ../../utils/swarm/spawnUtils.js → buildInheritedEnvVars
├── ../../utils/teammateMailbox.js → writeToMailbox
├── ../../utils/agentId.js → formatAgentId
├── ../../utils/task/framework.js → registerTask
├── ../../utils/bash/shellQuote.js → quote
├── ../../utils/cwd.js → getCwd
├── ../../utils/execFileNoThrow.js → execFileNoThrow
├── ../../utils/model/model.js → parseUserSpecifiedModel
├── ../../utils/permissions/PermissionMode.js → PermissionMode 类型
├── ../../utils/config.js → getGlobalConfig
├── ../../utils/debug.js → logForDebugging
├── ../../utils/errors.js → errorMessage
├── ../../utils/bundledMode.js → isInBundledMode
├── ../AgentTool/loadAgentsDir.js → CustomAgentDefinition, isCustomAgent
└── ../AgentTool/agentColorManager.js → AGENT_COLORS (间接通过 teammateLayoutManager)
```

### 外部系统交互

| 外部系统 | 交互方式 | 数据/命令 | 用途 |
|---------|---------|----------|------|
| **tmux** | `execFileNoThrow('tmux', [...])` | `has-session`, `new-session`, `new-window`, `send-keys`, `split-window`, `kill-pane` | Session/window/pane 生命周期管理 |
| **iTerm2** | `it2` CLI（通过 `ITermBackend` 封装） | `it2 split-pane`, `it2 set-color` 等 | Native split pane 创建 |
| **文件系统** | `readTeamFileAsync`, `writeTeamFileAsync` | `~/.claude/teams/{team_name}/team.json` | 团队元数据持久化 |
| **Mailbox** | `writeToMailbox` | `~/.claude/teams/{team_name}/inboxes/{agent_name}.json` | 跨进程消息传递（tmux 模式） |
| **AsyncLocalStorage** | `createTeammateContext`, `runWithAgentContext` | 运行时上下文隔离 | In-process  teammate 的上下文隔离 |
| **OTLP/Analytics** | `logEvent`, `counter.add` | `tengu_git_operation` 等事件 | 指标与使用分析 |

---

## 风险、边界与改进建议

### 已知风险

#### Git 操作追踪

| 风险 | 描述 | 当前缓解措施 |
|------|------|-------------|
| **正则绕过** | 复杂 shell 结构（如 `eval "git commit"`、函数封装）可能绕过正则 | 使用宽松正则容忍全局选项，但无法覆盖所有 shell 语义 |
| **误报/漏报** | `git log` 输出含 SHA，但 `detectGitOperation` 已做双重验证；`git commit --dry-run` 仍会被 `trackGitOperations` 计数 | `detectGitOperation` 要求命令+输出双重匹配；`trackGitOperations` 仅追踪成功执行（exitCode === 0） |
| **curl PR 检测过度宽泛** | 任何 POST 到 `/pulls` 的 curl 都会被计数，不一定是 PR 创建成功 | 仅作为启发式检测，无严重后果 |
| **无单元测试覆盖** | 整个模块无 `.test.ts` / `.spec.ts` 覆盖 | 依赖集成测试和手动验证 |

#### Spawning

| 风险 | 描述 | 当前缓解措施 |
|------|------|-------------|
| **代码重复** | `handleSpawnSplitPane` 与 `handleSpawnSeparateWindow` 约 60% 逻辑重复（命令构建、AppState 更新、团队文件写入、mailbox 发送） | 无（当前为内联重复） |
| **buildInheritedCliFlags 重复定义** | `spawnMultiAgent.ts` 和 `spawnUtils.ts` 各有一个同名函数，行为略有差异（后者多传 `--teammate-mode`） | 无（可能导致 flag 不一致） |
| **模型 flag 替换脆弱** | 用 `.split(' ').filter(...)` 移除继承的 `--model`，若 flag 含空格或引号可能解析错误 | 当前通过 `quote()` 包裹，但字符串 split 仍非 100% 安全 |
| **命名冲突** | 同名 teammate 在 team 内会导致 ID 冲突 | `generateUniqueTeammateName` 自动追加数字后缀 |
| **权限继承错误** | 子智能体可能继承错误的权限模式 | `planModeRequired` 时显式阻止 bypass 权限继承 |
| **Backend 检测竞争** | 并发 spawn 可能触发多次 backend 检测 | `detectAndGetBackend` 内部有缓存机制 |
| **iTerm2 未配置** | 用户在 iTerm2 中但未安装 `it2` CLI | 显示 `It2SetupPrompt` 引导用户安装或切换 tmux |
| **进程泄漏** | tmux pane 可能在异常退出后残留 | `registerOutOfProcessTeammateTask` 注册 abort 监听器调用 `killPane` |
| **无单元测试覆盖** | 整个模块无 `.test.ts` / `.spec.ts` 覆盖 | 依赖集成测试和手动验证 |

### 边界条件

#### Git 操作追踪

1. **命令格式边界**：
   - 支持 `git -c key=val commit`、`git -C path commit`、`git --git-dir=path commit` 等全局选项。
   - 不支持 heredoc、subshell、`$(git commit)` 等复杂结构中的内嵌命令检测。

2. **输出解析边界**：
   - `git push` 的 ref update 写入 **stderr**，因此 `detectGitOperation` 要求调用方合并 stdout + stderr。
   - `gh pr merge/close/ready` 输出格式为纯文本 `pull request owner/repo#123`，无 URL，需单独解析编号。

3. **curl PR 创建检测边界**：
   - 必须同时满足：① `\bcurl\b` 存在；② 显式/隐式 POST（`-X POST`、`--request POST`、`-d`）；③ URL 匹配 `/pulls|pull-requests|merge_requests`（且不能是子资源如 `/pulls/123/comments`）。

#### Spawning

1. **模型解析边界**：
   - `'inherit'` 别名在 gh-31069 中引入，解决直接传递导致 "model may not exist" 的问题。
   - Leader model 为 `null`（尚未设置）时，fallback 到 `getHardcodedTeammateModelFallback()`。

2. **Backend 选择边界**：
   - Auto 模式下：非交互式 > tmux 内 > iTerm2（it2 可用）> tmux（系统可用）> in-process fallback。
   - 显式 `teammateMode: 'tmux'` 时，无 backend 可用会**报错**而非 fallback，确保用户看到安装指引。

3. **配置继承边界**：
   - Plan 模式下**不继承** `--dangerously-skip-permissions`（安全设计）。
   - 子智能体的 `--model` 会**替换**继承的 `--model`，而非追加。
   - `--permission-mode auto` 会传递给 teammate，但 teammate 自身启动时还会独立做 GrowthBook gate 检查和 `setAutoModeActive(true)`。

4. **In-Process 与 Pane 的行为差异**：
   - In-process **不**写 mailbox 初始消息；Pane 模式**必须**写 mailbox，因为子进程通过轮询 inbox 获取首条指令。
   - In-process teammate 的 `tmuxSessionName` / `tmuxWindowName` / `tmuxPaneId` 均标记为 `'in-process'`。

### 改进建议

#### 1. 代码结构重构

**拆分 `spawnMultiAgent.ts`**：
当前文件 1093 行，包含 3 种 spawn handler + 多个工具函数，职责过重。建议拆分为：
- `spawnTeammate.ts`：保留公共入口 `spawnTeammate` 和路由逻辑 `handleSpawn`
- `spawnSplitPane.ts`：`handleSpawnSplitPane`
- `spawnSeparateWindow.ts`：`handleSpawnSeparateWindow`
- `spawnInProcessHandler.ts`：`handleSpawnInProcess`
- `spawnCommon.ts`：`resolveTeammateModel`、`generateUniqueTeammateName`、`registerOutOfProcessTeammateTask`、`getTeammateCommand` 等共享函数

**消除 `buildInheritedCliFlags` 重复**：
`spawnMultiAgent.ts:208-260` 与 `src/utils/swarm/spawnUtils.ts:38-89` 存在大量重复代码。建议：
- 将 `spawnMultiAgent.ts` 中的实现删除，统一复用 `spawnUtils.ts` 的导出；
- 或提取到公共模块，由两者共同引用。

#### 2. 模型 flag 替换安全化

当前移除继承 `--model` 的方式依赖字符串 split：
```typescript
inheritedFlags.split(' ').filter((flag, i, arr) => flag !== '--model' && arr[i - 1] !== '--model')
```
建议改为基于 shell-quote 解析的 token 数组操作，再重新序列化，避免含空格的 flag 值被错误分割。

#### 3. 增加单元测试

两个模块目前均无单元测试。建议补充：
- `gitOperationTracking.test.ts`：覆盖 `detectGitOperation` 和 `trackGitOperations` 的各种命令/输出组合，包括边界情况（`--amend`、`-c` 选项、`gh pr merge` 纯文本输出、curl POST 检测）。
- `spawnMultiAgent.test.ts`：覆盖 `resolveTeammateModel`（`inherit`、null leader、用户配置）、`generateUniqueTeammateName`（去重逻辑）、`buildInheritedCliFlags`（plan mode 安全绕过、auto 模式传递）。

#### 4. 提取类型定义

`SpawnOutput`、`SpawnTeammateConfig`、`SpawnInput` 当前定义在 `spawnMultiAgent.ts` 内部。建议迁移到 `src/types/spawn.ts` 或 `src/utils/swarm/types.ts`，便于 `AgentTool.tsx`、遥测模块、测试桩等更安全地引用，减少跨模块的类型耦合。

#### 5. Git 操作追踪扩展

- 可考虑追踪 `git worktree add` 和 `git switch`/`git checkout -b`，以分析多工作区和分支切换的使用模式。
- `trackGitOperations` 目前仅检查 `exitCode === 0`，对于 `git push --force-with-lease` 被拒绝（non-zero exit）的情况不会追踪，这是符合预期的，但可考虑单独追踪失败事件以分析错误模式。

#### 6. 错误日志增强

`handleSpawn` 的 in-process fallback 仅在 auto 模式下静默发生：
```typescript
logForDebugging(`[handleSpawn] No pane backend available, falling back to in-process: ${errorMessage(error)}`)
```
建议将 fallback 原因和原始错误以结构化方式记录到 analytics 事件（如 `tengu_teammate_spawn_fallback`），便于产品分析 pane backend 不可用问题的发生频率和根因分布。
