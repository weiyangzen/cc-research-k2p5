# src/utils/swarm/backends 深度研究文档

> 研究范围：`src/utils/swarm/backends/*` 及其直接上下文依赖
> 研究时间：2026-04-01
> 执行器：kimi (k2p5)

---

## 1. 场景与职责

### 1.1 模块定位

`src/utils/swarm/backends` 是 Claude Code 多智能体协同（Agent Swarm）系统的**终端后端抽象层**，负责管理队友（teammate）执行环境的创建、生命周期管理和通信基础设施。

### 1.2 核心场景

| 场景 | 描述 |
|------|------|
| **Swarm 模式执行** | 用户通过 `/team` 或 AgentTool 创建队友时，需要物理或逻辑隔离的执行环境 |
| **终端可视化** | 在 tmux/iTerm2 中创建分屏（pane）展示队友活动 |
| **跨进程通信** | 队友间通过文件邮箱（mailbox）交换消息 |
| **执行模式选择** | 根据环境自动选择 pane-based（tmux/iTerm2）或 in-process 执行 |

### 1.3 职责边界

```
┌─────────────────────────────────────────────────────────────────┐
│                    Agent Swarm 架构                              │
├─────────────────────────────────────────────────────────────────┤
│  UI Layer: TeamsDialog, PromptInput, useSwarmBanner              │
├─────────────────────────────────────────────────────────────────┤
│  Tool Layer: TeammateTool, AgentTool, TeamCreateTool             │
├─────────────────────────────────────────────────────────────────┤
│  Spawn Layer: spawnMultiAgent.ts, spawnInProcess.ts              │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  BACKEND LAYER (本模块)                                  │   │
│  │  • 后端检测 (detection.ts)                               │   │
│  │  • 后端注册表 (registry.ts)                              │   │
│  │  • Pane 后端: TmuxBackend, ITermBackend                  │   │
│  │  • 进程后端: InProcessBackend                            │   │
│  │  • 适配器: PaneBackendExecutor                           │   │
│  │  • 配置: it2Setup.ts, teammateModeSnapshot.ts            │   │
│  └─────────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────────┤
│  Mailbox Layer: teammateMailbox.ts (文件通信)                    │
├─────────────────────────────────────────────────────────────────┤
│  Runner Layer: inProcessRunner.ts (in-process 执行循环)          │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 功能清单

| 功能模块 | 文件 | 目的 |
|---------|------|------|
| **类型定义** | `types.ts` | 定义 BackendType、PaneBackend、TeammateExecutor 等核心接口 |
| **环境检测** | `detection.ts` | 检测 tmux/iTerm2 环境、it2 CLI 可用性 |
| **后端注册表** | `registry.ts` | 管理后端实例生命周期、检测优先级、模式解析 |
| **Tmux 后端** | `TmuxBackend.ts` | 通过 tmux 命令管理 pane 创建、布局、销毁 |
| **iTerm2 后端** | `ITermBackend.ts` | 通过 it2 CLI 管理 iTerm2 原生分屏 |
| **Pane 执行器** | `PaneBackendExecutor.ts` | 将 PaneBackend 适配为 TeammateExecutor 接口 |
| **进程后端** | `InProcessBackend.ts` | 同进程内通过 AsyncLocalStorage 隔离执行 teammate |
| **it2 安装** | `it2Setup.ts` | 检测和安装 it2 CLI 工具 |
| **模式快照** | `teammateModeSnapshot.ts` | 启动时捕获 teammate 模式，防止运行时配置变化 |

### 2.2 执行模式对比

| 特性 | tmux | iTerm2 | in-process |
|------|------|--------|------------|
| **隔离级别** | 进程级 | 进程级 | 上下文级 (AsyncLocalStorage) |
| **可视化** | 分屏显示 | 分屏显示 | 无独立窗口 |
| **依赖** | tmux 安装 | iTerm2 + it2 CLI | 无 |
| **性能** | 中等 (进程创建) | 中等 (Python API 调用) | 高 (无进程创建) |
| **适用场景** | 服务器/远程 | macOS 本地 | 非交互式/快速任务 |

---

## 3. 具体技术实现

### 3.1 核心类型系统 (types.ts)

```typescript
// 后端类型枚举
type BackendType = 'tmux' | 'iterm2' | 'in-process'
type PaneBackendType = 'tmux' | 'iterm2'

// Pane 标识符 (tmux: "%1", iTerm2: UUID)
type PaneId = string

// PaneBackend 接口 - 底层 pane 操作
interface PaneBackend {
  readonly type: BackendType
  readonly displayName: string
  readonly supportsHideShow: boolean  // tmux 支持, iTerm2 不支持
  
  // 核心操作
  isAvailable(): Promise<boolean>
  isRunningInside(): Promise<boolean>
  createTeammatePaneInSwarmView(name: string, color: AgentColorName): Promise<CreatePaneResult>
  sendCommandToPane(paneId: PaneId, command: string, useExternalSession?: boolean): Promise<void>
  setPaneBorderColor(paneId: PaneId, color: AgentColorName, useExternalSession?: boolean): Promise<void>
  setPaneTitle(paneId: PaneId, name: string, color: AgentColorName, useExternalSession?: boolean): Promise<void>
  enablePaneBorderStatus(windowTarget?: string, useExternalSession?: boolean): Promise<void>
  rebalancePanes(windowTarget: string, hasLeader: boolean): Promise<void>
  killPane(paneId: PaneId, useExternalSession?: boolean): Promise<boolean>
  hidePane(paneId: PaneId, useExternalSession?: boolean): Promise<boolean>
  showPane(paneId: PaneId, targetWindowOrPane: string, useExternalSession?: boolean): Promise<boolean>
}

// TeammateExecutor 接口 - 高层 teammate 生命周期
interface TeammateExecutor {
  readonly type: BackendType
  isAvailable(): Promise<boolean>
  spawn(config: TeammateSpawnConfig): Promise<TeammateSpawnResult>
  sendMessage(agentId: string, message: TeammateMessage): Promise<void>
  terminate(agentId: string, reason?: string): Promise<boolean>
  kill(agentId: string): Promise<boolean>
  isActive(agentId: string): Promise<boolean>
}
```

### 3.2 环境检测逻辑 (detection.ts)

```typescript
// 关键环境变量捕获（模块加载时）
const ORIGINAL_USER_TMUX = process.env.TMUX      // 用户原始 tmux 会话
const ORIGINAL_TMUX_PANE = process.env.TMUX_PANE // 领导者 pane ID

// 检测函数
function isInsideTmuxSync(): boolean           // 同步检测（使用原始值）
async function isInsideTmux(): Promise<boolean> // 异步检测（带缓存）
function isInITerm2(): boolean                  // 检测 iTerm2 环境
async function isIt2CliAvailable(): Promise<boolean>  // 检测 it2 CLI
async function isTmuxAvailable(): Promise<boolean>    // 检测 tmux 安装
```

**重要设计决策**：
- 使用模块加载时捕获的 `ORIGINAL_USER_TMUX` 而非实时 `process.env.TMUX`，因为 Shell.ts 可能会覆盖该变量
- `isIt2CliAvailable()` 使用 `it2 session list` 而非 `--version`，因为后者在 Python API 禁用时也会成功

### 3.3 后端检测优先级 (registry.ts)

```
检测优先级流程 (detectAndGetBackend):
┌─────────────────────────────────────────────────────────────┐
│ 1. 如果在 tmux 内部 → 使用 TmuxBackend (原生模式)            │
├─────────────────────────────────────────────────────────────┤
│ 2. 如果在 iTerm2 中:                                         │
│    a. 检查用户是否偏好 tmux (getPreferTmuxOverIterm2)        │
│    b. 如果 it2 可用 → 使用 ITermBackend (原生模式)           │
│    c. 如果 tmux 可用 → 使用 TmuxBackend (降级模式)           │
│    d. 否则抛出错误（需要安装 it2 或 tmux）                   │
├─────────────────────────────────────────────────────────────┤
│ 3. 如果 tmux 可用 → 使用 TmuxBackend (外部会话模式)          │
├─────────────────────────────────────────────────────────────┤
│ 4. 否则抛出错误（tmux 未安装）                               │
└─────────────────────────────────────────────────────────────┘
```

### 3.4 TmuxBackend 实现细节

#### 3.4.1 双会话模式

```typescript
// 用户会话（当在 tmux 内部运行时）
function runTmuxInUserSession(args: string[]): Promise<ExecResult>

// Swarm 会话（当在 tmux 外部运行时，使用独立 socket）
function runTmuxInSwarm(args: string[]): Promise<ExecResult> {
  return execFileNoThrow(TMUX_COMMAND, ['-L', getSwarmSocketName(), ...args])
}

// Socket 命名包含 PID 避免多实例冲突
function getSwarmSocketName(): string {
  return `claude-swarm-${process.pid}`
}
```

#### 3.4.2 Pane 创建策略

```typescript
// 在 tmux 内部：leader 在左 (30%)，队友在右 (70%)
private async createTeammatePaneWithLeader(
  teammateName: string, 
  teammateColor: AgentColorName
): Promise<CreatePaneResult> {
  const isFirstTeammate = paneCount === 1
  
  if (isFirstTeammate) {
    // 第一个队友：从 leader pane 水平分割，占 70% 宽度
    splitResult = await execFileNoThrow(TMUX_COMMAND, [
      'split-window', '-t', currentPaneId, '-h', '-l', '70%', '-P', '-F', '#{pane_id}'
    ])
  } else {
    // 后续队友：交替垂直/水平分割现有队友 pane
    const splitVertically = teammateCount % 2 === 1
    splitResult = await execFileNoThrow(TMUX_COMMAND, [
      'split-window', '-t', targetPane, splitVertically ? '-v' : '-h', 
      '-P', '-F', '#{pane_id}'
    ])
  }
  
  // 设置边框颜色和标题
  await this.setPaneBorderColor(paneId, teammateColor)
  await this.setPaneTitle(paneId, teammateName, teammateColor)
  await this.rebalancePanesWithLeader(windowTarget)
  
  // 等待 shell 初始化完成（200ms）
  await waitForPaneShellReady()
}

// 在 tmux 外部：创建独立 claude-swarm 会话，平铺布局
private async createTeammatePaneExternal(
  teammateName: string, 
  teammateColor: AgentColorName
): Promise<CreatePaneResult> {
  const { windowTarget, paneId } = await this.createExternalSwarmSession()
  // ... 平铺布局，无 leader pane
  await this.rebalancePanesTiled(windowTarget)
}
```

#### 3.4.3 并发控制

```typescript
// Pane 创建锁，防止并行创建导致布局混乱
let paneCreationLock: Promise<void> = Promise.resolve()

function acquirePaneCreationLock(): Promise<() => void> {
  let release: () => void
  const newLock = new Promise<void>(resolve => { release = resolve })
  const previousLock = paneCreationLock
  paneCreationLock = newLock
  return previousLock.then(() => release!)
}
```

### 3.5 ITermBackend 实现细节

#### 3.5.1 分割策略

```typescript
async createTeammatePaneInSwarmView(name: string, color: AgentColorName): Promise<CreatePaneResult> {
  // 布局：leader 在左，队友在右侧垂直堆叠
  // - 第一个队友：从 leader session 垂直分割 (-v)
  // - 后续队友：从最后一个队友 session 水平分割
  
  while (true) {
    const isFirstTeammate = !firstPaneUsed
    
    if (isFirstTeammate) {
      const leaderSessionId = getLeaderSessionId()  // 从 ITERM_SESSION_ID 提取
      splitArgs = ['session', 'split', '-v', '-s', leaderSessionId]
    } else {
      const targetedTeammateId = teammateSessionIds[teammateSessionIds.length - 1]
      splitArgs = ['session', 'split', '-s', targetedTeammateId]
    }
    
    const splitResult = await runIt2(splitArgs)
    
    // 容错处理：如果目标 session 已死亡，清理并重试
    if (splitResult.code !== 0 && targetedTeammateId) {
      const listResult = await runIt2(['session', 'list'])
      if (!listResult.stdout.includes(targetedTeammateId)) {
        // 确认死亡，清理 state 并重试
        pruneDeadSession(targetedTeammateId)
        continue
      }
    }
    
    // 解析 session ID 并记录
    const paneId = parseSplitOutput(splitResult.stdout)
    teammateSessionIds.push(paneId)
    return { paneId, isFirstTeammate }
  }
}
```

#### 3.5.2 性能优化

```typescript
// 跳过高开销的 it2 调用（每个调用都启动 Python 进程）
async setPaneBorderColor(): Promise<void> { /* no-op */ }
async setPaneTitle(): Promise<void> { /* no-op */ }
async enablePaneBorderStatus(): Promise<void> { /* no-op */ }
async rebalancePanes(): Promise<void> { /* no-op - iTerm2 自动处理 */ }
```

### 3.6 InProcessBackend 实现细节

#### 3.6.1 架构

```typescript
export class InProcessBackend implements TeammateExecutor {
  readonly type = 'in-process' as const
  private context: ToolUseContext | null = null

  async spawn(config: TeammateSpawnConfig): Promise<TeammateSpawnResult> {
    // 1. 创建独立 AbortController
    // 2. 创建 TeammateContext (AsyncLocalStorage)
    // 3. 注册 InProcessTeammateTaskState 到 AppState
    // 4. 调用 startInProcessTeammate() 启动执行循环
  }

  async sendMessage(agentId: string, message: TeammateMessage): Promise<void> {
    // 写入文件邮箱（与 pane-based 队友共享机制）
    await writeToMailbox(agentName, message, teamName)
  }

  async terminate(agentId: string, reason?: string): Promise<boolean> {
    // 发送 shutdown_request 到队友邮箱
    // 队友自行决定是否退出（模型决策）
  }

  async kill(agentId: string): Promise<boolean> {
    // 通过 AbortController 强制终止
    return killInProcessTeammate(taskId, this.context.setAppState)
  }
}
```

#### 3.6.2 与 PaneBackend 的关键差异

| 方面 | PaneBackend | InProcessBackend |
|------|-------------|------------------|
| 进程模型 | 独立进程 (tmux/it2 创建) | 同进程，AsyncLocalStorage 隔离 |
| 终止方式 | kill-pane / session close | AbortController.abort() |
| 资源隔离 | 完全隔离 | 共享 API client、MCP 连接 |
| 启动延迟 | 高（进程创建） | 低（上下文切换） |
| 适用场景 | 长时间运行、需要可视化 | 快速任务、非交互式 |

### 3.7 PaneBackendExecutor 适配器

```typescript
export class PaneBackendExecutor implements TeammateExecutor {
  private backend: PaneBackend
  private spawnedTeammates: Map<string, { paneId: string; insideTmux: boolean }>

  async spawn(config: TeammateSpawnConfig): Promise<TeammateSpawnResult> {
    // 1. 通过 backend 创建 pane
    const { paneId, isFirstTeammate } = await this.backend.createTeammatePaneInSwarmView(...)
    
    // 2. 构建 Claude CLI 命令
    const spawnCommand = buildTeammateCommand(config, paneId)
    
    // 3. 发送命令到 pane
    await this.backend.sendCommandToPane(paneId, spawnCommand, !insideTmux)
    
    // 4. 通过邮箱发送初始提示
    await writeToMailbox(config.name, { from: 'team-lead', text: config.prompt }, config.teamName)
    
    // 5. 注册 cleanup 处理器
    registerCleanup(() => this.backend.killPane(paneId, !insideTmux))
  }

  // 其他方法通过 mailbox 实现（与 InProcessBackend 共享机制）
}
```

### 3.8 模式快照系统 (teammateModeSnapshot.ts)

```typescript
// 启动时捕获的模式（防止运行时配置变化影响当前会话）
let initialTeammateMode: TeammateMode | null = null  // 'auto' | 'tmux' | 'in-process'
let cliTeammateModeOverride: TeammateMode | null = null

export function captureTeammateModeSnapshot(): void {
  if (cliTeammateModeOverride) {
    initialTeammateMode = cliTeammateModeOverride
  } else {
    initialTeammateMode = getGlobalConfig().teammateMode ?? 'auto'
  }
}

export function getTeammateModeFromSnapshot(): TeammateMode {
  return initialTeammateMode ?? 'auto'
}
```

### 3.9 模式解析逻辑

```typescript
export function isInProcessEnabled(): boolean {
  // 非交互式会话强制使用 in-process
  if (getIsNonInteractiveSession()) return true

  const mode = getTeammateModeFromSnapshot()
  
  if (mode === 'in-process') return true
  if (mode === 'tmux') return false
  
  // 'auto' 模式
  if (inProcessFallbackActive) return true  // 之前已降级
  
  // 如果在 tmux 或 iTerm2 中，使用 pane backend
  return !isInsideTmuxSync() && !isInITerm2()
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 队友创建完整流程

```
用户调用 /team 或 AgentTool
    ↓
tools/shared/spawnMultiAgent.ts: spawnTeammate()
    ↓
检测模式: isInProcessEnabled()
    ↓
┌─────────────────────┬─────────────────────┐
│   in-process 模式    │    pane-based 模式   │
├─────────────────────┼─────────────────────┤
│ spawnInProcess.ts   │ teammateLayoutManager.ts
│   ↓                 │   ↓
│ createTeammateContext│ detectAndGetBackend()
│ registerTask()      │   ↓
│   ↓                 │ TmuxBackend 或 ITermBackend
│ inProcessRunner.ts  │   ↓
│ runWithTeammateContext│ PaneBackendExecutor
│ runAgent()          │   ↓
│                     │ 发送 CLI 命令到 pane
└─────────────────────┴─────────────────────┘
    ↓
通过 teammateMailbox.ts 发送初始提示
    ↓
队友开始执行
```

### 4.2 关键文件引用图

```
src/utils/swarm/backends/
├── types.ts                    # 核心接口定义
│   └── 被引用: 所有 backend 文件, registry.ts, PaneBackendExecutor.ts
│   └── 外部引用: tools/AgentTool/agentColorManager.ts (AgentColorName)
│
├── detection.ts                # 环境检测
│   └── 被引用: registry.ts, TmuxBackend.ts, ITermBackend.ts
│   └── 外部引用: utils/env.ts, utils/execFileNoThrow.ts, ../constants.ts
│
├── registry.ts                 # 后端注册表和工厂
│   └── 被引用: teammateLayoutManager.ts, spawnMultiAgent.ts, useInboxPoller.ts
│   └── 外部引用: detection.ts, InProcessBackend.ts, it2Setup.ts, teammateModeSnapshot.ts
│
├── TmuxBackend.ts              # tmux 后端实现
│   └── 被引用: registry.ts (自注册)
│   └── 外部引用: detection.ts, registry.ts, ../constants.ts, utils/execFileNoThrow.ts
│
├── ITermBackend.ts             # iTerm2 后端实现
│   └── 被引用: registry.ts (自注册)
│   └── 外部引用: detection.ts, registry.ts, utils/execFileNoThrow.ts
│
├── PaneBackendExecutor.ts      # Pane → TeammateExecutor 适配器
│   └── 被引用: registry.ts
│   └── 外部引用: types.ts, detection.ts, ../spawnUtils.ts, ../teammateLayoutManager.ts
│
├── InProcessBackend.ts         # 进程内后端实现
│   └── 被引用: registry.ts
│   └── 外部引用: types.ts, ../inProcessRunner.ts, ../spawnInProcess.ts, utils/teammateMailbox.ts
│
├── it2Setup.ts                 # it2 CLI 安装和验证
│   └── 被引用: registry.ts, It2SetupPrompt.tsx
│   └── 外部引用: utils/config.ts, utils/execFileNoThrow.ts
│
└── teammateModeSnapshot.ts     # 启动模式快照
    └── 被引用: registry.ts, spawnUtils.ts, spawnMultiAgent.ts, main.tsx, Config.tsx
    └── 外部引用: utils/config.ts
```

### 4.3 跨模块通信路径

```
┌────────────────────────────────────────────────────────────────┐
│                        消息流向                                 │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│  Leader (主 Claude)                                            │
│     │                                                          │
│     │ writeToMailbox()                                         │
│     ▼                                                          │
│  ~/.claude/teams/{team}/inboxes/{agent}.json (文件邮箱)        │
│     ▲                                                          │
│     │ readMailbox()                                            │
│     │                                                          │
│  Teammate (tmux/iTerm2/in-process)                             │
│     │                                                          │
│     │ 消息类型:                                                │
│     │ • 普通消息 (prompt)                                      │
│     │ • shutdown_request / shutdown_approved                 │
│     │ • permission_request / permission_response               │
│     │ • idle_notification                                      │
│     │                                                          │
└────────────────────────────────────────────────────────────────┘
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 | 位置 |
|------|------|------|
| **tmux** | Pane 管理、会话控制 | 系统命令 |
| **it2** | iTerm2 Python API 封装 | `pip install it2` |
| **osascript** | iTerm2 AppleScript 回退 | macOS 内置 |

### 5.2 内部依赖模块

```typescript
// 核心依赖
import { getSessionId } from '../../../bootstrap/state.js'
import type { ToolUseContext } from '../../../Tool.js'
import { formatAgentId, parseAgentId } from '../../../utils/agentId.js'
import { quote } from '../../../utils/bash/shellQuote.js'
import { logForDebugging } from '../../../utils/debug.js'
import { writeToMailbox } from '../../../utils/teammateMailbox.js'

// TmuxBackend 特有
import { 
  getSwarmSocketName, 
  HIDDEN_SESSION_NAME, 
  SWARM_SESSION_NAME,
  TMUX_COMMAND 
} from '../constants.js'

// InProcessBackend 特有
import { startInProcessTeammate } from '../inProcessRunner.js'
import { spawnInProcessTeammate, killInProcessTeammate } from '../spawnInProcess.js'
import { findTeammateTaskByAgentId, requestTeammateShutdown } from '../../../tasks/InProcessTeammateTask/InProcessTeammateTask.js'
```

### 5.3 配置项

```typescript
// ~/.claude/config.json 中的相关配置
interface GlobalConfig {
  teammateMode?: 'auto' | 'tmux' | 'in-process'  // 默认: 'auto'
  preferTmuxOverIterm2?: boolean                 // 在 iTerm2 中偏好 tmux
  iterm2It2SetupComplete?: boolean              // 是否完成 it2 设置
  teammateDefaultModel?: string | null          // 队友默认模型
}

// 环境变量
process.env.TMUX              // tmux 会话路径
process.env.TMUX_PANE         // 当前 pane ID
process.env.TERM_PROGRAM      // 'iTerm.app' 表示 iTerm2
process.env.ITERM_SESSION_ID  // iTerm2 session ID
process.env.CLAUDE_CODE_TEAMMATE_COMMAND  // 自定义队友启动命令
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 影响 | 缓解措施 |
|------|------|----------|
| **tmux socket 冲突** | 多 Claude 实例可能冲突 | Socket 命名包含 PID (`claude-swarm-${process.pid}`) |
| **it2 Python API 禁用** | iTerm2 后端无法工作 | 检测时验证 `session list` 而非 `--version` |
| **Pane 创建竞态** | 并行创建导致布局混乱 | `paneCreationLock` 串行化创建 |
| **Shell 初始化延迟** | 命令在 shell 就绪前发送 | `PANE_SHELL_INIT_DELAY_MS = 200ms` |
| **队友进程孤儿** | Leader 崩溃后队友继续运行 | `cleanupSessionTeams()` 在退出时清理 |
| **iTerm2 session 死亡** | 用户关闭 pane 后状态不一致 | ITermBackend 检测死亡 session 并清理重试 |

### 6.2 边界情况

```typescript
// 1. 非交互式会话 (-p 模式)
if (getIsNonInteractiveSession()) {
  // 强制使用 in-process，tmux 队友在无终端 UI 时无意义
  return true
}

// 2. 无 pane backend 可用时的降级
if (!tmuxAvailable && !it2Available) {
  markInProcessFallback()  // 记录降级，后续 spawn 直接走 in-process
  return true
}

// 3. 用户手动关闭 pane
// ITermBackend.killPane() 清理 state
// TmuxBackend 依赖 tmux 事件检测

// 4. 跨平台差异
// Windows: 需要 WSL + tmux
// Linux: 原生 tmux
// macOS: tmux 或 iTerm2
```

### 6.3 改进建议

#### 6.3.1 短期优化

1. **iTerm2 性能优化**
   - 当前：每个 it2 调用启动 Python 进程（~200-500ms）
   - 建议：批量设置 pane 属性，或使用 AppleScript 直接控制

2. **Pane 存活检测**
   - 当前：`isActive()` 仅检查内部状态映射
   - 建议：定期查询 tmux/iTerm2 验证 pane 存在性

3. **错误恢复**
   - 当前：部分错误直接抛出
   - 建议：增加重试机制和更友好的错误提示

#### 6.3.2 中长期改进

1. **统一通信层**
   - 当前：pane-based 和 in-process 使用不同的执行路径
   - 建议：所有队友统一通过 mailbox 通信，backend 仅负责 pane 管理

2. **动态后端切换**
   - 当前：启动时检测，会话期间固定
   - 建议：支持运行时切换（如从 in-process 升级到 tmux）

3. **可视化增强**
   - 当前：iTerm2 无颜色/标题支持
   - 建议：探索 iTerm2 escape sequences 实现轻量级样式

4. **测试覆盖**
   - 当前：backend 检测和创建逻辑难以单元测试
   - 建议：增加集成测试，使用 mock tmux/it2 命令

### 6.4 关键调试命令

```bash
# 检查后端检测状态
DEBUG=1 claude

# 查看 tmux 会话
tmux -L claude-swarm-${PID} list-sessions
tmux -L claude-swarm-${PID} list-windows
tmux -L claude-swarm-${PID} list-panes

# 检查 it2
it2 session list
it2 --version

# 查看邮箱文件
ls ~/.claude/teams/{team}/inboxes/
cat ~/.claude/teams/{team}/inboxes/{agent}.json
```

---

## 7. 附录

### 7.1 术语表

| 术语 | 定义 |
|------|------|
| **Swarm** | 多智能体协同模式，一个 leader 多个 teammate |
| **Pane** | 终端分屏，tmux/iTerm2 中的独立显示区域 |
| **Mailbox** | 基于文件的队友间异步通信机制 |
| **Backend** | 执行环境后端（tmux/iTerm2/in-process） |
| **Leader** | 主 Claude 实例，负责协调队友 |
| **Teammate** | 子 Claude 实例，执行特定任务 |

### 7.2 相关 Issue/PR 参考

- iTerm2 Python API 检测改进
- Pane 创建竞态修复（paneCreationLock）
- 非交互式会话强制 in-process
- 队友模式快照系统（防止运行时配置变化）

---

*文档结束*
