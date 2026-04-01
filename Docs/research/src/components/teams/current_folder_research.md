# src/components/teams 目录研究报告

## 概述

`src/components/teams` 目录包含 Claude Code 的**团队管理 UI 组件**，用于在 Agent Swarm（多代理协作）模式下显示和管理团队成员。该目录是 Agent Swarms 功能的核心 UI 组成部分，提供团队成员状态显示、详情查看、权限控制和生命周期管理等功能。

---

## 一、场景与职责

### 1.1 业务场景

Agent Swarms 是 Claude Code 的多代理协作功能，允许用户：
- 创建由多个 AI 代理（队友）组成的团队来并行处理任务
- 每个队友在独立的执行环境中运行（tmux pane、iTerm2 pane 或同进程内）
- 团队领导者（Team Lead）可以监控、管理和协调所有队友的工作

### 1.2 核心职责

`src/components/teams` 目录的组件负责：

| 职责 | 说明 |
|------|------|
| **状态显示** | 在底部状态栏显示当前队友数量（`TeamStatus`） |
| **团队管理** | 提供全屏对话框查看和管理所有队友（`TeamsDialog`） |
| **权限控制** | 支持切换队友的权限模式（default/plan/acceptEdits/auto 等） |
| **生命周期管理** | 支持杀死、关闭、隐藏/显示队友 |
| **任务查看** | 查看每个队友当前分配的任务列表 |

### 1.3 与类似组件的关系

- **vs `BackgroundTaskStatus`**：`TeamStatus` 专门用于 Agent Swarms 的队友状态，而 `BackgroundTaskStatus` 用于通用的后台任务
- **vs `CoordinatorAgentStatus`**：Coordinator 模式用于本地代理任务协调，而 Teams 用于分布式队友管理

---

## 二、功能点目的

### 2.1 TeamStatus 组件

**文件**: `src/components/teams/TeamStatus.tsx`

**目的**: 在底部状态栏显示当前团队中的队友数量

**核心功能**:
- 从 `AppState.teamContext` 读取队友信息（无文件系统 I/O）
- 过滤掉 `team-lead`（团队领导者不计入队友数量）
- 显示格式：`"N teammate"` 或 `"N teammates"`
- 支持选中状态的高亮显示（inverse 颜色）
- 当选中时显示提示 `"Enter to view"`

**Props 接口**:
```typescript
type Props = {
  teamsSelected: boolean;  // 是否被选中（用于导航）
  showHint: boolean;       // 是否显示提示文本
}
```

### 2.2 TeamsDialog 组件

**文件**: `src/components/teams/TeamsDialog.tsx`

**目的**: 提供全屏对话框界面，用于查看和管理团队成员

**核心功能**:

#### 2.2.1 双层导航结构
- ** teammateList 层**: 显示团队中所有队友的列表
- **teammateDetail 层**: 显示单个队友的详细信息

#### 2.2.2 键盘交互

| 按键 | 功能 |
|------|------|
| `↑/↓` | 在列表中上下选择 |
| `←` | 从详情页返回列表页 |
| `Enter` | 进入详情页 / 查看队友输出（切换到对应 pane） |
| `k` | 杀死选中的队友（killTeammate） |
| `s` | 请求关闭队友（ graceful shutdown ） |
| `h` | 隐藏/显示单个队友的 pane |
| `H` | 隐藏/显示所有队友的 pane |
| `p` | 清理所有空闲（idle）的队友 |
| `Shift+Tab` | 循环切换队友的权限模式 |

#### 2.2.3 队友信息展示

**列表项显示**:
- 队友名称（带 `@` 前缀）
- 权限模式符号（▶▶ 等）
- 模型信息（如 `claude-sonnet-4-20250514`）
- 状态标记：`[hidden]`、`[idle]`
- 选中指示器（`>` 指针）

**详情页显示**:
- 队友名称（带主题色）
- 使用的模型
- 工作目录（worktree 或 cwd）
- 当前分配的任务列表（带完成状态）
- 系统提示词（Prompt，支持展开/折叠）

#### 2.2.4 权限模式循环

支持两种模式切换：
- **单个队友模式切换**: 在详情页按 `Shift+Tab` 切换当前队友的模式
- **批量模式同步**: 在列表页按 `Shift+Tab` 同步所有队友到同一模式

权限模式包括：`default` → `plan` → `acceptEdits` → `auto`（如果可用）

---

## 三、具体技术实现

### 3.1 关键数据结构

#### 3.1.1 TeammateStatus（队友状态）

**来源**: `src/utils/teamDiscovery.ts`

```typescript
export type TeammateStatus = {
  name: string;                    // 队友名称
  agentId: string;                 // 代理 ID（格式：name@teamName）
  agentType?: string;              // 代理类型/角色
  model?: string;                  // 使用的模型
  prompt?: string;                 // 系统提示词
  status: 'running' | 'idle' | 'unknown';  // 运行状态
  color?: string;                  // UI 颜色
  idleSince?: string;              // 空闲开始时间（ISO 时间戳）
  tmuxPaneId: string;              // tmux pane ID
  cwd: string;                     // 当前工作目录
  worktreePath?: string;           // git worktree 路径
  isHidden?: boolean;              // 是否隐藏
  backendType?: PaneBackendType;   // 后端类型（tmux/iterm2）
  mode?: string;                   // 当前权限模式
}
```

#### 3.1.2 TeamSummary（团队摘要）

```typescript
export type TeamSummary = {
  name: string;         // 团队名称
  memberCount: number;  // 成员数量
  runningCount: number; // 运行中数量
  idleCount: number;    // 空闲数量
}
```

#### 3.1.3 DialogLevel（对话框层级）

```typescript
type DialogLevel = 
  | { type: 'teammateList'; teamName: string }
  | { type: 'teammateDetail'; teamName: string; memberName: string }
```

### 3.2 关键流程

#### 3.2.1 获取队友状态流程

```
getTeammateStatuses(teamName)
  ├── readTeamFile(teamName)  // 读取 ~/.claude/teams/{team}/config.json
  ├── 过滤 team-lead 成员
  ├── 读取 hiddenPaneIds
  └── 映射为 TeammateStatus[]
```

**实现细节**:
- 从团队配置文件中读取成员列表
- `isActive` 字段决定状态：`true` = running，`false` = idle
- 排除 `team-lead`（团队领导者）

#### 3.2.2 杀死队友流程

```
killTeammate(paneId, backendType, teamName, teammateId, teammateName, setAppState)
  ├── 如果 backendType 存在:
  │     ├── ensureBackendsRegistered()  // 确保后端类已注册
  │     └── getBackendByType(backendType).killPane(paneId)
  ├── removeMemberFromTeam(teamName, paneId)  // 从 config.json 移除
  ├── unassignTeammateTasks(teamName, teammateId, teammateName)  // 解除任务分配
  └── setAppState()  // 更新 UI 状态，发送系统通知
```

#### 3.2.3 权限模式切换流程

**单个队友切换**:
```
cycleTeammateMode(teammate, teamName, isBypassAvailable)
  ├── permissionModeFromString(teammate.mode)  // 解析当前模式
  ├── getNextPermissionMode(context)           // 计算下一个模式
  └── sendModeChangeToTeammate(name, teamName, targetMode)
        ├── setMemberMode(teamName, memberName, mode)  // 更新 config.json
        └── writeToMailbox(teammateName, message)      // 发送邮箱消息
```

**批量模式同步**:
```
cycleAllTeammateModes(teammates, teamName, isBypassAvailable)
  ├── 检查所有队友模式是否一致
  ├── 如果不一致，重置为 default
  ├── 如果一致，切换到下一个模式
  ├── setMultipleMemberModes(teamName, modeUpdates)  // 批量更新 config.json
  └── 为每个队友发送邮箱消息
```

#### 3.2.4 查看队友输出流程

```
viewTeammateOutput(paneId, backendType)
  ├── 如果 backendType === 'iterm2':
  │     └── execFileNoThrow(IT2_COMMAND, ['session', 'focus', '-s', paneId])
  └── 否则（tmux）:
        └── execFileNoThrow(TMUX_COMMAND, ['select-pane', '-t', paneId])
```

### 3.3 关键工具函数

#### 3.3.1 团队辅助函数（teamHelpers.ts）

| 函数 | 功能 |
|------|------|
| `readTeamFile(teamName)` | 同步读取团队配置文件 |
| `removeMemberFromTeam(teamName, paneId)` | 从团队中移除成员 |
| `setMemberMode(teamName, memberName, mode)` | 设置单个成员的权限模式 |
| `setMultipleMemberModes(teamName, updates)` | 批量设置成员权限模式 |
| `addHiddenPaneId(teamName, paneId)` | 添加隐藏 pane ID |
| `removeHiddenPaneId(teamName, paneId)` | 移除隐藏 pane ID |

#### 3.3.2 队友邮箱（teammateMailbox.ts）

| 函数 | 功能 |
|------|------|
| `writeToMailbox(recipient, message, teamName)` | 写入消息到队友邮箱 |
| `sendShutdownRequestToMailbox(targetName, teamName, reason)` | 发送关闭请求 |
| `createModeSetRequestMessage(params)` | 创建模式设置请求消息 |

### 3.4 状态管理

#### 3.4.1 AppState 中的团队相关状态

**来源**: `src/state/AppStateStore.ts`

```typescript
teamContext?: {
  teamName: string;           // 团队名称
  teamFilePath: string;       // 团队配置文件路径
  leadAgentId: string;        // 领导者代理 ID
  selfAgentId?: string;       // 自己的代理 ID（队友用）
  selfAgentName?: string;     // 自己的名称
  isLeader?: boolean;         // 是否为领导者
  selfAgentColor?: string;    // 自己的颜色
  teammates: {
    [teammateId: string]: {
      name: string;
      agentType?: string;
      color?: string;
      tmuxSessionName: string;
      tmuxPaneId: string;
      cwd: string;
      worktreePath?: string;
      spawnedAt: number;
    }
  }
}
```

#### 3.4.2 Footer 导航状态

```typescript
footerSelection: FooterItem | null  // 'tasks' | 'tmux' | 'bagel' | 'teams' | 'bridge' | 'companion'
```

---

## 四、关键代码路径与文件引用

### 4.1 组件文件

| 文件 | 职责 |
|------|------|
| `src/components/teams/TeamStatus.tsx` | 底部状态栏队友数量显示 |
| `src/components/teams/TeamsDialog.tsx` | 团队管理对话框（列表+详情） |

### 4.2 依赖的工具文件

| 文件 | 职责 |
|------|------|
| `src/utils/teamDiscovery.ts` | 发现团队和队友状态 |
| `src/utils/swarm/teamHelpers.ts` | 团队配置文件读写操作 |
| `src/utils/teammateMailbox.ts` | 队友间消息传递 |
| `src/utils/teammate.ts` | 队友身份识别工具 |
| `src/utils/teammateContext.ts` | 同进程队友上下文（AsyncLocalStorage） |
| `src/utils/tasks.ts` | 任务管理（listTasks, unassignTeammateTasks） |
| `src/utils/swarm/backends/registry.ts` | 后端注册表（tmux/iTerm2） |
| `src/utils/swarm/backends/types.ts` | 后端类型定义 |
| `src/utils/swarm/constants.ts` | 团队相关常量 |
| `src/utils/permissions/PermissionMode.ts` | 权限模式定义和工具 |
| `src/utils/permissions/getNextPermissionMode.ts` | 获取下一个权限模式 |

### 4.3 调用方文件

| 文件 | 调用方式 |
|------|----------|
| `src/components/PromptInput/PromptInput.tsx` | 导入 `TeamsDialog`，管理 `showTeamsDialog` 状态 |
| `src/components/PromptInput/PromptInputFooterLeftSide.tsx` | 导入 `TeamStatus`，在底部栏渲染 |
| `src/state/AppStateStore.ts` | 定义 `teamContext` 类型 |

### 4.4 关键代码片段

#### 4.4.1 TeamStatus 渲染逻辑

```typescript
// src/components/teams/TeamStatus.tsx
const totalTeammates = teamContext
  ? Object.values(teamContext.teammates).filter(t => t.name !== 'team-lead').length
  : 0

if (totalTeammates === 0) {
  return null
}

const statusText = `${totalTeammates} ${totalTeammates === 1 ? 'teammate' : 'teammates'}`
```

#### 4.4.2 TeamsDialog 输入处理

```typescript
// src/components/teams/TeamsDialog.tsx
useInput((input, key) => {
  // 左箭头返回列表
  if (key.leftArrow && dialogLevel.type === 'teammateDetail') {
    goBackToList()
    return
  }
  
  // Enter 进入详情或查看输出
  if (key.return) {
    if (dialogLevel.type === 'teammateList') {
      setDialogLevel({
        type: 'teammateDetail',
        teamName: dialogLevel.teamName,
        memberName: teammateStatuses[selectedIndex].name
      })
    } else if (currentTeammate) {
      void viewTeammateOutput(currentTeammate.tmuxPaneId, currentTeammate.backendType)
      onDone()
    }
    return
  }
  
  // 'k' 杀死队友
  if (input === 'k') {
    void killTeammate(...)
  }
  
  // 's' 请求关闭
  if (input === 's') {
    void sendShutdownRequestToMailbox(teammate.name, dialogLevel.teamName, reason)
  }
  
  // ...
})
```

#### 4.4.3 权限模式切换

```typescript
// src/components/teams/TeamsDialog.tsx
function cycleTeammateMode(teammate: TeammateStatus, teamName: string, isBypassAvailable: boolean): void {
  const currentMode = teammate.mode ? permissionModeFromString(teammate.mode) : 'default'
  const context = {
    ...getEmptyToolPermissionContext(),
    mode: currentMode,
    isBypassPermissionsModeAvailable: isBypassAvailable
  }
  const nextMode = getNextPermissionMode(context)
  sendModeChangeToTeammate(teammate.name, teamName, nextMode)
}
```

---

## 五、依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 |
|------|------|
| `react` / `react/compiler-runtime` | UI 框架（使用 React Compiler 优化） |
| `ink.js` | 终端 UI 渲染（Text, Box, useInput） |
| `figures` | 终端符号（箭头、勾选等） |
| `usehooks-ts` | useInterval 钩子 |
| `crypto` (randomUUID) | 生成系统消息 ID |

### 5.2 内部模块依赖图

```
src/components/teams/
├── TeamStatus.tsx
│   ├── react
│   ├── ../../ink.js (Text)
│   └── ../../state/AppState.js (useAppState)
│
└── TeamsDialog.tsx
    ├── react, usehooks-ts, figures
    ├── ../../ink.js (Box, Text, useInput)
    ├── ../../context/overlayContext.js (useRegisterOverlay)
    ├── ../../state/AppState.js (useAppState, useSetAppState)
    ├── ../../utils/swarm/teamHelpers.js
    │   └── 团队配置文件操作
    ├── ../../utils/teamDiscovery.js (getTeammateStatuses)
    ├── ../../utils/teammateMailbox.js (writeToMailbox, sendShutdownRequestToMailbox)
    ├── ../../utils/swarm/backends/registry.js (ensureBackendsRegistered, getBackendByType)
    ├── ../../utils/swarm/backends/types.js (PaneBackendType)
    ├── ../../utils/swarm/constants.js (TMUX_COMMAND, getSwarmSocketName)
    ├── ../../utils/permissions/PermissionMode.js (permissionModeFromString, getModeColor)
    ├── ../../utils/permissions/getNextPermissionMode.js
    ├── ../../utils/tasks.js (listTasks, unassignTeammateTasks)
    └── ../design-system/Dialog.js, ThemedText.js
```

### 5.3 文件系统交互

| 路径 | 用途 |
|------|------|
| `~/.claude/teams/{teamName}/config.json` | 团队配置文件（成员列表、隐藏 pane IDs、权限模式） |
| `~/.claude/teams/{teamName}/inboxes/{agentName}.json` | 队友邮箱（消息传递） |
| `~/.claude/tasks/{teamName}/` | 任务存储目录 |

### 5.4 子进程/命令交互

| 命令 | 用途 |
|------|------|
| `tmux select-pane -t {paneId}` | 切换到队友 pane |
| `tmux kill-pane -t {paneId}` | 杀死队友 pane |
| `it2 session focus -s {paneId}` | iTerm2 中聚焦 pane |

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 竞态条件风险

**风险**: 多个 Claude 实例同时修改团队配置文件可能导致数据丢失。

**当前缓解措施**:
- `teamHelpers.ts` 使用同步文件操作（`readFileSync`, `writeFileSync`）
- 邮箱系统使用 `proper-lockfile` 进行文件锁定

**潜在问题**: 团队配置文件的读写没有显式锁定，高并发场景下可能出现问题。

#### 6.1.2 后端类型不匹配

**风险**: 存储的 `backendType` 与当前环境不匹配时，`killTeammate` 可能失败。

**当前处理**:
```typescript
if (backendType) {
  try {
    await ensureBackendsRegistered()
    await getBackendByType(backendType).killPane(paneId, !isInsideTmuxSync())
  } catch (error) {
    logForDebugging(`[TeamsDialog] Failed to kill pane ${paneId}: ${error}`)
  }
}
```

#### 6.1.3 隐藏/显示功能限制

**代码注释**:
```typescript
/**
 * Hide a teammate pane using the backend abstraction.
 * Only available for ant users (gated for dead code elimination in external builds)
 */
async function hideTeammate(teammate: TeammateStatus, teamName: string): Promise<void> {}
```

`hideTeammate` 和 `showTeammate` 函数目前为空实现，仅在 ant 内部版本中有实际功能。

### 6.2 边界情况

| 边界情况 | 行为 |
|----------|------|
| 团队配置文件不存在 | `getTeammateStatuses` 返回空数组 |
| 所有队友都被杀死 | `TeamStatus` 返回 null（不显示） |
| backendType 为 undefined | 跳过 pane 杀死步骤，仅更新配置文件 |
| 队友已在 idle 状态 | `prune idle` 操作会杀死该队友 |
| 权限模式字符串无效 | `permissionModeFromString` 返回 `'default'` |

### 6.3 改进建议

#### 6.3.1 添加文件锁定

**建议**: 为团队配置文件的读写添加文件锁定机制，防止竞态条件。

```typescript
// 建议实现
import * as lockfile from '../lockfile.js'

export function writeTeamFileWithLock(teamName: string, teamFile: TeamFile): void {
  const lockPath = `${getTeamFilePath(teamName)}.lock`
  const release = lockfile.lockSync(lockPath)
  try {
    writeTeamFile(teamName, teamFile)
  } finally {
    release()
  }
}
```

#### 6.3.2 优化状态刷新

**当前实现**: 使用 `useInterval` 每秒刷新一次

```typescript
useInterval(() => {
  setRefreshKey(k => k + 1)
}, 1000)
```

**建议**: 考虑使用文件系统监听（如 `fs.watch`）或基于事件的刷新机制，减少不必要的轮询。

#### 6.3.3 统一错误处理

**当前问题**: `killTeammate` 中的错误仅记录到调试日志，用户无感知。

**建议**: 添加用户通知机制，当操作失败时显示错误信息。

```typescript
// 建议添加
setAppState(prev => ({
  ...prev,
  notifications: {
    ...prev.notifications,
    messages: [...prev.notifications.messages, {
      id: randomUUID(),
      from: 'system',
      text: `Failed to kill teammate ${teammateName}: ${errorMessage}`,
      timestamp: new Date().toISOString(),
      status: 'pending'
    }]
  }
}))
```

#### 6.3.4 支持更多后端

**当前支持**: tmux, iTerm2, in-process

**建议**: 考虑支持更多终端后端（如 Windows Terminal、WezTerm 等），扩大功能适用范围。

#### 6.3.5 批量操作确认

**当前行为**: `p`（prune idle）和 `H`（hide/show all）操作立即执行，无确认提示。

**建议**: 添加确认对话框，防止误操作导致大量队友被杀死或隐藏。

---

## 七、测试相关

### 7.1 测试注意事项

- 测试需要在启用 Agent Swarms 功能的环境中运行
- 需要 tmux 或 iTerm2 环境才能完整测试 pane 相关功能
- 团队配置文件操作需要清理测试数据，避免污染用户数据

### 7.2 Mock 建议

```typescript
// Mock AppState
const mockAppState = {
  teamContext: {
    teamName: 'test-team',
    teammates: {
      'agent1@test-team': {
        name: 'researcher',
        tmuxSessionName: 'claude-swarm',
        tmuxPaneId: '%1',
        cwd: '/home/user/project',
        spawnedAt: Date.now()
      }
    }
  }
}

// Mock team file
jest.mock('../../utils/swarm/teamHelpers.js', () => ({
  readTeamFile: jest.fn(() => ({
    name: 'test-team',
    members: [
      { name: 'team-lead', agentId: 'lead@test-team', tmuxPaneId: '%0', ... },
      { name: 'researcher', agentId: 'researcher@test-team', tmuxPaneId: '%1', ... }
    ]
  })),
  setMemberMode: jest.fn()
}))
```

---

## 八、总结

`src/components/teams` 目录是 Claude Code Agent Swarms 功能的核心 UI 组件，提供了：

1. **轻量级状态显示** (`TeamStatus`): 在底部栏实时显示队友数量
2. **全屏管理界面** (`TeamsDialog`): 提供队友查看、权限控制、生命周期管理等功能
3. **统一的交互模型**: 支持键盘导航、批量操作、权限模式切换

该组件与底层的团队配置文件系统、邮箱消息系统、任务管理系统紧密集成，共同构成了完整的 Agent Swarms 用户体验。
