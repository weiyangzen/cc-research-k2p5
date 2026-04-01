# src/utils/swarm 深度研究文档

## 1. 场景与职责

`src/utils/swarm` 是 Claude Code 的**多智能体协同（Agent Swarm）核心模块**，负责实现团队（Team）中多个 AI 智能体（Teammate）的创建、管理、通信和协调。该模块支持两种执行模式：

1. **Pane-based 模式**：利用 tmux 或 iTerm2 的分屏功能，为每个队友创建独立的终端面板（Pane），实现可视化的多智能体并行工作
2. **In-process 模式**：在同一 Node.js 进程中通过 AsyncLocalStorage 实现上下文隔离，无需外部终端依赖

### 核心职责

| 职责 | 说明 |
|------|------|
| **后端管理** | 自动检测并管理 tmux/iTerm2/in-process 三种执行后端 |
| **队友生命周期** | 创建、启动、通信、权限同步、优雅关闭/强制终止 |
| **面板布局** | 动态分屏布局管理（Leader 占 30%，队友占 70%） |
| **消息通信** | 基于文件系统的邮箱（Mailbox）机制实现跨进程消息传递 |
| **权限协调** | 工作节点（Worker）向 Leader 请求工具使用权限的同步机制 |
| **团队状态** | 团队配置持久化、成员管理、任务分配 |

---

## 2. 功能点目的

### 2.1 多后端支持（Backend Abstraction）

**目的**：适配不同用户环境（tmux 用户、iTerm2 用户、无终端环境）

- **TmuxBackend**：通过 tmux 命令创建/管理分屏，支持外部 socket 隔离
- **ITermBackend**：通过 it2 CLI 与 iTerm2 Python API 交互创建分屏
- **InProcessBackend**：在同一进程中运行，适合无 tmux/iTerm2 环境

### 2.2 队友生命周期管理

**目的**：统一封装不同执行模式下队友的创建、通信、销毁

- `spawn()`：创建队友（ Pane 或 In-process Task）
- `sendMessage()`：通过 Mailbox 发送消息
- `terminate()`：优雅关闭（发送 shutdown_request）
- `kill()`：强制终止（kill-pane 或 AbortController）

### 2.3 权限同步系统

**目的**：工作节点需要敏感工具权限时，向 Leader 发起请求并等待用户审批

- 工作节点发送 `permission_request` 到 Leader Mailbox
- Leader UI 显示带 Worker Badge 的权限对话框
- 用户决策后通过 `permission_response` 返回结果
- 支持 Sandbox 网络访问权限的独立审批流

### 2.4 团队配置与发现

**目的**：持久化团队状态，支持会话恢复和成员发现

- 团队配置存储于 `~/.claude/teams/{team_name}/config.json`
- 成员信息包括：agentId、paneId、backendType、权限模式等
- 支持隐藏/显示 Pane、权限模式切换、活跃状态同步

---

## 3. 具体技术实现

### 3.1 后端检测与选择（registry.ts + detection.ts）

**检测优先级**：
```
1. 如果在 tmux 内 → 使用 TmuxBackend
2. 如果在 iTerm2 且 it2 CLI 可用 → 使用 ITermBackend
3. 如果在 iTerm2 但 it2 不可用 → 回退到 TmuxBackend（外部 session）
4. 如果 tmux 可用 → 使用 TmuxBackend（外部 session）
5. 否则 → 使用 InProcessBackend
```

**关键代码**（registry.ts:136-254）：
```typescript
export async function detectAndGetBackend(): Promise<BackendDetectionResult> {
  // Priority 1: Inside tmux
  if (insideTmux) {
    return { backend: createTmuxBackend(), isNative: true }
  }
  
  // Priority 2: iTerm2 with it2
  if (inITerm2 && it2Available) {
    return { backend: createITermBackend(), isNative: true }
  }
  
  // Priority 3: tmux external session
  if (tmuxAvailable) {
    return { backend: createTmuxBackend(), isNative: false }
  }
  
  throw new Error(getTmuxInstallInstructions())
}
```

### 3.2 Pane 创建与布局（TmuxBackend.ts）

**布局策略**：
- **Leader 在 tmux 内**：Leader 占左侧 30%，队友在右侧 70% 内垂直堆叠
- **Leader 不在 tmux**：创建 `claude-swarm` session，队友平铺分布

**关键流程**（TmuxBackend.ts:551-630）：
```typescript
private async createTeammatePaneWithLeader(
  teammateName: string,
  teammateColor: AgentColorName,
): Promise<CreatePaneResult> {
  const isFirstTeammate = paneCount === 1
  
  if (isFirstTeammate) {
    // 第一个队友：从 Leader 水平分屏（-h），占 70%
    splitResult = await execFileNoThrow(TMUX_COMMAND, [
      'split-window', '-t', currentPaneId, '-h', '-l', '70%', ...
    ])
  } else {
    // 后续队友：从现有队友交替垂直/水平分屏
    const splitVertically = teammateCount % 2 === 1
    splitResult = await execFileNoThrow(TMUX_COMMAND, [
      'split-window', '-t', targetPane, splitVertically ? '-v' : '-h', ...
    ])
  }
  
  // 设置边框颜色和标题
  await this.setPaneBorderColor(paneId, teammateColor)
  await this.setPaneTitle(paneId, teammateName, teammateColor)
  await this.rebalancePanesWithLeader(windowTarget)
}
```

### 3.3 In-Process 队友执行（inProcessRunner.ts + spawnInProcess.ts）

**执行模型**：
```
spawnInProcessTeammate()
  ├── 创建 TeammateContext（AsyncLocalStorage）
  ├── 创建独立 AbortController
  ├── 注册 InProcessTeammateTaskState 到 AppState
  └── 返回 { agentId, taskId, abortController }

startInProcessTeammate()
  └── runInProcessTeammate()
      ├── runWithTeammateContext()  // 隔离上下文
      ├── runWithAgentContext()     // 分析归因
      └── runAgent()                // 标准 Agent 循环
```

**主循环特性**（inProcessRunner.ts:1048-1417）：
- 支持多轮对话：完成任务后进入 idle 状态等待新指令
- 支持 Shutdown Request：Leader 发送关闭请求，模型决定是否批准
- 支持任务认领：自动从团队任务列表获取并执行任务
- 支持对话压缩：token 超过阈值时自动 compact

### 3.4 Mailbox 通信协议（teammateMailbox.ts）

**存储结构**：
```
~/.claude/teams/{team_name}/inboxes/{agent_name}.json
```

**消息类型**：
| 类型 | 用途 |
|------|------|
| `idle_notification` | 队友空闲时通知 Leader |
| `permission_request/response` | 工具权限请求/响应 |
| `sandbox_permission_request/response` | 沙箱网络权限 |
| `shutdown_request/approved/rejected` | 关闭请求流程 |
| `plan_approval_request/response` | 计划模式审批 |
| `mode_set_request` | 权限模式变更 |

**写入流程**（带文件锁）：
```typescript
export async function writeToMailbox(
  recipientName: string,
  message: Omit<TeammateMessage, 'read'>,
  teamName?: string,
): Promise<void> {
  const lockFilePath = `${inboxPath}.lock`
  const release = await lockfile.lock(inboxPath, { lockfilePath, ...LOCK_OPTIONS })
  
  const messages = await readMailbox(recipientName, teamName)
  messages.push({ ...message, read: false })
  await writeFile(inboxPath, jsonStringify(messages, null, 2), 'utf-8')
  
  await release()
}
```

### 3.5 权限同步实现（permissionSync.ts）

**工作节点侧**（inProcessRunner.ts:128-450）：
```typescript
function createInProcessCanUseTool(identity, abortController): CanUseToolFn {
  return async (tool, input, toolUseContext, assistantMessage, toolUseID) => {
    // 1. 检查本地权限
    const result = await hasPermissionsToUseTool(...)
    if (result.behavior !== 'ask') return result
    
    // 2. 尝试 Leader UI 路径
    const setToolUseConfirmQueue = getLeaderToolUseConfirmQueue()
    if (setToolUseConfirmQueue) {
      return new Promise(resolve => {
        setToolUseConfirmQueue(queue => [...queue, {
          toolUseID,
          workerBadge: { name: identity.agentName, color: identity.color },
          onAllow: (updatedInput, permissionUpdates) => resolve({ behavior: 'allow', ... }),
          onReject: (feedback) => resolve({ behavior: 'ask', message: ... }),
        }])
      })
    }
    
    // 3. 回退到 Mailbox 路径
    return new Promise(resolve => {
      sendPermissionRequestViaMailbox(request)
      pollMailboxForResponse().then(resolve)
    })
  }
}
```

### 3.6 团队配置数据结构（teamHelpers.ts）

```typescript
export type TeamFile = {
  name: string
  description?: string
  createdAt: number
  leadAgentId: string
  leadSessionId?: string
  hiddenPaneIds?: string[]           // 隐藏的 Pane ID 列表
  teamAllowedPaths?: TeamAllowedPath[]  // 团队共享的允许路径
  members: Array<{
    agentId: string
    name: string
    agentType?: string
    model?: string
    color?: string
    planModeRequired?: boolean
    joinedAt: number
    tmuxPaneId: string
    cwd: string
    worktreePath?: string
    sessionId?: string
    subscriptions: string[]
    backendType?: BackendType
    isActive?: boolean               // 活跃/空闲状态
    mode?: PermissionMode            // 当前权限模式
  }>
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件清单

| 文件 | 行数 | 职责 |
|------|------|------|
| `backends/types.ts` | 311 | 类型定义（Backend、Executor、SpawnConfig、Message） |
| `backends/registry.ts` | 464 | 后端注册、检测、缓存、模式解析 |
| `backends/TmuxBackend.ts` | 764 | tmux 面板管理实现 |
| `backends/ITermBackend.ts` | 370 | iTerm2 面板管理实现 |
| `backends/InProcessBackend.ts` | 339 | In-process 执行实现 |
| `backends/PaneBackendExecutor.ts` | 354 | PaneBackend → TeammateExecutor 适配器 |
| `backends/detection.ts` | 128 | 环境检测（tmux/iTerm2/it2） |
| `backends/it2Setup.ts` | 245 | it2 CLI 安装、验证、配置 |
| `backends/teammateModeSnapshot.ts` | 87 | 启动时捕获 teammate 模式 |
| `inProcessRunner.ts` | 1552 | In-process 队友主执行循环 |
| `spawnInProcess.ts` | 328 | In-process 队友创建与销毁 |
| `spawnUtils.ts` | 146 | CLI 参数与环境变量构建 |
| `teamHelpers.ts` | 683 | 团队配置读写、成员管理、清理 |
| `teammateLayoutManager.ts` | 107 | 颜色分配、后端委托 |
| `teammateInit.ts` | 129 | 队友初始化、团队权限应用、Stop Hook |
| `permissionSync.ts` | 928 | 权限请求/响应、Mailbox 协议、Sandbox 权限 |
| `leaderPermissionBridge.ts` | 54 | Leader UI 队列桥接 |
| `reconnection.ts` | 119 | 会话恢复、teamContext 计算 |
| `teammatePromptAddendum.ts` | 18 | 队友系统提示词附加 |
| `teammateModel.ts` | 10 | 队友默认模型回退 |
| `constants.ts` | 33 | 常量定义（session 名、环境变量名） |
| `It2SetupPrompt.tsx` | 380 | iTerm2 设置向导 UI |

### 4.2 关键调用链

**创建团队并添加队友**：
```
TeamCreateTool.ts
  └── spawnMultiAgent.ts:spawnMultiAgent()
      ├── getTeammateExecutor() → registry.ts
      │   ├── detectAndGetBackend() → 检测 tmux/iTerm2
      │   └── getInProcessBackend() → InProcessBackend
      └── executor.spawn()
          ├── PaneBackendExecutor.spawn() → TmuxBackend.createTeammatePaneInSwarmView()
          │   ├── createTeammatePaneWithLeader() / createTeammatePaneExternal()
          │   ├── sendCommandToPane() → 启动 Claude Code 子进程
          │   └── writeToMailbox() → 发送初始 prompt
          └── InProcessBackend.spawn() → spawnInProcessTeammate()
              ├── createTeammateContext() → AsyncLocalStorage
              ├── registerTask() → AppState
              └── startInProcessTeammate() → runInProcessTeammate()
```

**权限请求流程**：
```
In-process Worker
  └── runAgent() → tool use
      └── canUseTool() → createInProcessCanUseTool()
          ├── Leader UI 路径：getLeaderToolUseConfirmQueue() → REPL.tsx 显示权限对话框
          └── Mailbox 路径：sendPermissionRequestViaMailbox() → Leader inbox
              └── useInboxPoller.ts 检测到 permission_request → 显示权限对话框
                  └── 用户决策 → sendPermissionResponseViaMailbox() → Worker inbox
                      └── Worker 轮询收到 response → 继续执行
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 |
|------|------|
| `tmux` | Pane 管理、分屏、session 管理 |
| `it2` (Python CLI) | iTerm2 Python API 封装 |
| `lockfile` (内部模块) | Mailbox 和权限文件的并发控制 |
| `zod` | 配置和消息校验 |

### 5.2 内部依赖

**被 swarm 依赖**：
- `../teammateMailbox.ts` - Mailbox 读写
- `../teammate.ts` - 队友身份获取（env var 封装）
- `../teammateContext.ts` - AsyncLocalStorage 上下文
- `../agentContext.ts` - Agent 分析归因
- `../permissions/*` - 权限系统
- `../tasks.ts` - 任务列表管理
- `../../tasks/InProcessTeammateTask/*` - In-process 任务 UI
- `../../tools/AgentTool/*` - Agent 执行

**依赖 swarm 的模块**：
- `../../main.tsx` - 初始化 teamContext
- `../../screens/REPL.tsx` - 注册 Leader UI 桥接、处理权限请求
- `../../hooks/useInboxPoller.ts` - 轮询 Mailbox 消息
- `../../hooks/useSwarmInitialization.ts` - 初始化队友钩子
- `../../tools/TeamCreateTool/*` - 创建团队
- `../../tools/TeamDeleteTool/*` - 删除团队
- `../../tools/SendMessageTool/*` - 发送消息
- `../../tools/shared/spawnMultiAgent.ts` - 多智能体创建入口

### 5.3 环境变量

| 变量 | 设置者 | 用途 |
|------|--------|------|
| `CLAUDE_CODE_AGENT_ID` | spawn 时设置 | 队友唯一标识（name@team） |
| `CLAUDE_CODE_AGENT_NAME` | spawn 时设置 | 队友名称 |
| `CLAUDE_CODE_TEAM_NAME` | spawn 时设置 | 团队名称 |
| `CLAUDE_CODE_AGENT_COLOR` | spawn 时设置 | 队友颜色 |
| `CLAUDE_CODE_PARENT_SESSION_ID` | spawn 时设置 | Leader session ID |
| `CLAUDE_CODE_PLAN_MODE_REQUIRED` | spawn 时设置 | 是否强制计划模式 |
| `CLAUDE_CODE_TEAMMATE_COMMAND` | 用户可选 | 覆盖队友启动命令 |
| `TMUX` / `TMUX_PANE` | tmux | 检测是否在 tmux 内 |
| `ITERM_SESSION_ID` / `TERM_PROGRAM` | iTerm2 | 检测是否在 iTerm2 内 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| **Pane ID 失效** | iTerm2 中用户手动关闭 Pane 后 session ID 失效 | ITermBackend 检测死 session 并剪枝重试（ITermBackend.ts:184-201） |
| **文件锁竞争** | 大量并发 Mailbox 写入导致性能下降 | 使用 retry + backoff 策略（LOCK_OPTIONS: 10 retries, 5-100ms） |
| **权限响应丢失** | Leader 重启后未处理的权限请求丢失 | pending 目录持久化，但重启后需重新建立 UI 监听 |
| **In-process 内存泄漏** | 长时间运行的队友累积消息历史 | 自动 compact（token 阈值）和 eager eviction |
| **tmux socket 冲突** | 多个 Claude 实例使用相同 socket | socket 名包含 PID（`claude-swarm-${process.pid}`） |

### 6.2 边界条件

1. **最大 Pane 数**：受限于终端高度，实际约 10-15 个后难以阅读
2. **iTerm2 限制**：不支持 hide/show Pane（`supportsHideShow = false`）
3. **Windows 支持**：tmux 需要 WSL，原生 Windows 终端不支持
4. **权限模式切换**：运行时切换模式需同步到 team file，有短暂延迟

### 6.3 改进建议

#### 高优先级

1. **统一权限状态机**
   - 当前：Leader UI 路径和 Mailbox 路径并存，代码复杂
   - 建议：统一使用 Mailbox 作为唯一通信渠道，Leader UI 仅作为渲染层

2. **Pane 恢复机制**
   - 当前：Leader 重启后无法恢复对现有 Pane 的控制
   - 建议：在 team file 中存储更多恢复信息，支持 `claude --reconnect-to-team`

3. **In-process 资源隔离**
   - 当前：共享 Node.js 事件循环，一个队友 CPU 阻塞影响所有队友
   - 建议：考虑使用 Worker Threads 或子进程实现真正的并行

#### 中优先级

4. **Mailbox 性能优化**
   - 当前：轮询间隔 500ms，消息量大时延迟明显
   - 建议：考虑使用文件系统事件（fswatch）或 Unix socket 实现推送

5. **iTerm2 功能补齐**
   - 当前：不支持 Pane 标题、边框颜色、hide/show
   - 建议：探索 iTerm2 escape sequences 或改进 it2 CLI 使用

6. **团队任务调度**
   - 当前：简单 FIFO + 任务认领
   - 建议：支持优先级、依赖图、负载均衡

#### 低优先级

7. **跨机器 Swarm**
   - 当前：仅支持本地进程/Pane
   - 建议：抽象网络传输层，支持远程队友（SSH、WebSocket）

8. **可视化改进**
   - 当前：依赖终端分屏
   - 建议：可选的 Web Dashboard 显示团队状态、消息流、任务进度

---

## 附录：数据流图

```
┌─────────────────────────────────────────────────────────────────────────┐
│                              Leader (Team Lead)                          │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌───────────┐ │
│  │  REPL.tsx   │    │ useInboxPoller│   │ TeamCreateTool│   │  AppState │ │
│  │ 权限对话框   │◄───│  轮询消息     │    │   创建队友    │    │  任务状态  │ │
│  └──────┬──────┘    └──────┬──────┘    └──────┬──────┘    └─────┬─────┘ │
│         │                  │                   │                  │       │
│         │ registerLeaderToolUseConfirmQueue()  │                  │       │
│         │◄─────────────────┘                   │                  │       │
│         │                                       │                  │       │
└─────────┼───────────────────────────────────────┼──────────────────┼───────┘
          │                                       │                  │
          │ 权限请求 (UI 或 Mailbox)                │  spawn()        │
          │                                       │                  │
┌─────────┼───────────────────────────────────────┼──────────────────┼───────┐
│         │                                       │                  │       │
│  ┌──────┴──────┐    ┌─────────────┐    ┌───────┴───────┐   ┌──────┴────┐ │
│  │ permissionSync│   │   Mailbox   │◄───┤  PaneBackendExecutor│   │ InProcessBackend│ │
│  │  请求路由    │◄───│  ~/.claude/teams/  │   │  或               │   │               │ │
│  └─────────────┘    │  {team}/inboxes/   │   │  TmuxBackend      │   │               │ │
│                     └─────────────┘    └───────────────┘   └──────┬────┘ │
│                                                                   │      │
│                              ┌────────────────────────────────────┘      │
│                              │                                           │
│                       ┌──────┴──────┐                           ┌──────┴────┐
│                       │   tmux      │                           │ In-process│
│                       │ split-pane  │                           │   Task    │
│                       │ send-keys   │                           │ AsyncLocal│
│                       └──────┬──────┘                           │ Storage   │
│                              │                                  └──────┬────┘
│                              │                                         │
│                       ┌──────┴──────┐                           ┌──────┴────┐
│                       │ Claude Code │                           │ runAgent()│
│                       │  Subprocess │                           │ 主循环     │
│                       │ (Teammate)  │                           │           │
│                       └─────────────┘                           └───────────┘
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
                                    Worker (Teammate)
```

---

*文档生成时间：2026-04-01*  
*研究范围：src/utils/swarm/**/* + 直接依赖模块*  
*代码版本：基于当前工作目录 HEAD*
