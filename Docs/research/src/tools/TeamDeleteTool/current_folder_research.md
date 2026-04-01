# TeamDeleteTool 深度研究文档

## 1. 场景与职责

### 1.1 功能定位

TeamDeleteTool 是 Claude Code 多智能体集群（Agent Swarm）系统的核心清理工具，负责在团队协作完成后执行资源回收和状态重置。它与 TeamCreateTool 形成完整的生命周期闭环：

- **TeamCreateTool**: 创建团队，初始化团队目录、任务列表、成员配置
- **TeamDeleteTool**: 解散团队，清理目录、重置状态、释放资源

### 1.2 使用场景

| 场景 | 描述 |
|------|------|
| 正常解散 | 所有团队成员完成任务后，Leader 调用 TeamDelete 清理资源 |
| 会话结束清理 | 程序退出时自动清理未显式删除的团队（通过 `cleanupSessionTeams`） |
| 强制清理 | 当用户需要重置团队状态时，强制解散当前团队 |

### 1.3 核心约束

**关键安全机制**：TeamDelete 会检查团队中是否还有活跃成员（active members）。如果存在未终止的团队成员，工具将拒绝执行并返回错误，要求先调用 `requestShutdown` 优雅终止队友。

---

## 2. 功能点目的

### 2.1 主要功能

1. **团队成员状态检查**
   - 读取团队配置文件（`~/.claude/teams/{team-name}/config.json`）
   - 过滤出非 Leader 成员
   - 检查是否有活跃成员（`isActive !== false`）
   - 如有活跃成员，拒绝清理并返回错误信息

2. **目录清理**
   - 清理团队目录：`~/.claude/teams/{team-name}/`
   - 清理任务目录：`~/.claude/tasks/{team-name}/`
   - 清理 Git worktrees（通过 `cleanupTeamDirectories`）

3. **状态重置**
   - 清除团队成员颜色分配（`clearTeammateColors`）
   - 清除 Leader 团队名称（`clearLeaderTeamName`）
   - 重置 AppState 中的团队上下文和收件箱

4. **会话清理注册表更新**
   - 从会话清理注册表中移除团队（`unregisterTeamForSessionCleanup`）
   - 防止重复清理

5. **分析事件记录**
   - 记录 `tengu_team_deleted` 事件用于遥测分析

### 2.2 工具特性

| 特性 | 值 | 说明 |
|------|-----|------|
| 工具名称 | `TeamDelete` | 通过 `TEAM_DELETE_TOOL_NAME` 常量定义 |
| 输入参数 | 无 | `z.strictObject({})` - 空对象 |
| 输出结果 | `{ success, message, team_name? }` | 操作结果和团队名称 |
| 是否延迟加载 | 是 | `shouldDefer: true` |
| 最大结果大小 | 100,000 字符 | `maxResultSizeChars: 100_000` |
| 启用条件 | `isAgentSwarmsEnabled()` | 受功能开关控制 |

---

## 3. 具体技术实现

### 3.1 文件结构

```
src/tools/TeamDeleteTool/
├── TeamDeleteTool.ts  # 主工具实现
├── UI.tsx             # UI 渲染组件
├── constants.ts       # 工具名称常量
└── prompt.ts          # 工具提示词
```

### 3.2 核心数据结构

#### 3.2.1 输入/输出类型

```typescript
// TeamDeleteTool.ts
const inputSchema = lazySchema(() => z.strictObject({}))

export type Output = {
  success: boolean
  message: string
  team_name?: string
}
```

#### 3.2.2 TeamFile 结构（来自 teamHelpers.ts）

```typescript
type TeamFile = {
  name: string
  description?: string
  createdAt: number
  leadAgentId: string
  leadSessionId?: string
  hiddenPaneIds?: string[]
  teamAllowedPaths?: TeamAllowedPath[]
  members: Array<{
    agentId: string
    name: string
    agentType?: string
    model?: string
    prompt?: string
    color?: string
    planModeRequired?: boolean
    joinedAt: number
    tmuxPaneId: string
    cwd: string
    worktreePath?: string
    sessionId?: string
    subscriptions: string[]
    backendType?: BackendType
    isActive?: boolean  // false when idle, undefined/true when active
    mode?: PermissionMode
  }>
}
```

### 3.3 关键流程

#### 3.3.1 工具调用流程

```
TeamDeleteTool.call()
├── 从 AppState 获取 teamName
├── 检查 teamName 是否存在
│   └── 不存在 → 返回成功（无团队可清理）
├── 读取团队配置文件（readTeamFile）
│   └── 文件不存在 → 继续清理流程
├── 检查活跃成员
│   ├── 过滤非 Leader 成员
│   ├── 筛选 isActive !== false 的成员
│   └── 如有活跃成员 → 返回错误
├── 执行清理
│   ├── cleanupTeamDirectories(teamName)
│   │   ├── 读取 teamFile 获取 worktree 路径
│   │   ├── 销毁 Git worktrees（destroyWorktree）
│   │   ├── 删除团队目录（rm -rf ~/.claude/teams/{team}）
│   │   └── 删除任务目录（rm -rf ~/.claude/tasks/{team}）
│   ├── unregisterTeamForSessionCleanup(teamName)
│   ├── clearTeammateColors()
│   └── clearLeaderTeamName()
├── 更新 AppState
│   ├── teamContext = undefined
│   └── inbox.messages = []
├── 记录分析事件（tengu_team_deleted）
└── 返回成功结果
```

#### 3.3.2 活跃成员检查逻辑

```typescript
// TeamDeleteTool.ts:76-98
if (teamName) {
  const teamFile = readTeamFile(teamName)
  if (teamFile) {
    // 过滤出非 Leader 成员
    const nonLeadMembers = teamFile.members.filter(
      m => m.name !== TEAM_LEAD_NAME,
    )

    // 筛选真正活跃的成员（isActive !== false）
    const activeMembers = nonLeadMembers.filter(m => m.isActive !== false)

    if (activeMembers.length > 0) {
      const memberNames = activeMembers.map(m => m.name).join(', ')
      return {
        data: {
          success: false,
          message: `Cannot cleanup team with ${activeMembers.length} active member(s): ${memberNames}. Use requestShutdown to gracefully terminate teammates first.`,
          team_name: teamName,
        },
      }
    }
  }
  // ... 继续清理
}
```

### 3.4 关键依赖函数

#### 3.4.1 cleanupTeamDirectories（teamHelpers.ts:641-683）

```typescript
export async function cleanupTeamDirectories(teamName: string): Promise<void> {
  const sanitizedName = sanitizeName(teamName)

  // 1. 读取团队文件获取 worktree 路径
  const teamFile = readTeamFile(teamName)
  const worktreePaths: string[] = []
  if (teamFile) {
    for (const member of teamFile.members) {
      if (member.worktreePath) {
        worktreePaths.push(member.worktreePath)
      }
    }
  }

  // 2. 清理 worktrees
  for (const worktreePath of worktreePaths) {
    await destroyWorktree(worktreePath)
  }

  // 3. 清理团队目录
  const teamDir = getTeamDir(teamName)
  try {
    await rm(teamDir, { recursive: true, force: true })
  } catch (error) { /* 记录日志 */ }

  // 4. 清理任务目录
  const tasksDir = getTasksDir(sanitizedName)
  try {
    await rm(tasksDir, { recursive: true, force: true })
    notifyTasksUpdated()
  } catch (error) { /* 记录日志 */ }
}
```

#### 3.4.2 destroyWorktree（teamHelpers.ts:492-551）

```typescript
async function destroyWorktree(worktreePath: string): Promise<void> {
  // 1. 尝试读取 .git 文件获取主仓库路径
  const gitFilePath = join(worktreePath, '.git')
  let mainRepoPath: string | null = null
  try {
    const gitFileContent = (await readFile(gitFilePath, 'utf-8')).trim()
    const match = gitFileContent.match(/^gitdir:\s*(.+)$/)
    if (match && match[1]) {
      const worktreeGitDir = match[1]
      const mainGitDir = join(worktreeGitDir, '..', '..')
      mainRepoPath = join(mainGitDir, '..')
    }
  } catch { /* 忽略错误 */ }

  // 2. 尝试使用 git worktree remove 命令
  if (mainRepoPath) {
    const result = await execFileNoThrowWithCwd(
      gitExe(),
      ['worktree', 'remove', '--force', worktreePath],
      { cwd: mainRepoPath },
    )
    if (result.code === 0) return
    if (result.stderr?.includes('not a working tree')) return
  }

  // 3. 回退到手动删除目录
  try {
    await rm(worktreePath, { recursive: true, force: true })
  } catch (error) { /* 记录日志 */ }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 职责 |
|------|------|
| `src/tools/TeamDeleteTool/TeamDeleteTool.ts` | 工具主实现，包含调用逻辑和状态检查 |
| `src/tools/TeamDeleteTool/constants.ts` | 定义 `TEAM_DELETE_TOOL_NAME = 'TeamDelete'` |
| `src/tools/TeamDeleteTool/prompt.ts` | 工具提示词，描述工具用途和使用时机 |
| `src/tools/TeamDeleteTool/UI.tsx` | UI 渲染，工具使用和结果的消息渲染 |

### 4.2 依赖文件

| 文件 | 依赖函数/常量 |
|------|--------------|
| `src/utils/swarm/teamHelpers.ts` | `cleanupTeamDirectories`, `readTeamFile`, `unregisterTeamForSessionCleanup`, `TEAM_LEAD_NAME` |
| `src/utils/swarm/teammateLayoutManager.ts` | `clearTeammateColors` |
| `src/utils/tasks.ts` | `clearLeaderTeamName` |
| `src/utils/agentSwarmsEnabled.ts` | `isAgentSwarmsEnabled()` |
| `src/services/analytics/index.ts` | `logEvent` |

### 4.3 调用方

| 文件 | 调用方式 |
|------|----------|
| `src/tools.ts` | 懒加载导出：`getTeamDeleteTool()` |
| `src/coordinator/coordinatorMode.ts` | 导入 `TEAM_DELETE_TOOL_NAME` 用于内部工具白名单 |
| `src/utils/permissions/classifierDecision.ts` | 导入 `TEAM_DELETE_TOOL_NAME` 用于 YOLO 自动模式白名单 |
| `src/utils/swarm/inProcessRunner.ts` | 导入 `TEAM_DELETE_TOOL_NAME` 用于队友工具列表 |

### 4.4 工具注册

```typescript
// src/tools.ts:61-68
// Lazy require to break circular dependency: tools.ts -> TeamCreateTool/TeamDeleteTool -> ... -> tools.ts
const getTeamDeleteTool = () =>
  require('./tools/TeamDeleteTool/TeamDeleteTool.js')
    .TeamDeleteTool as typeof import('./tools/TeamDeleteTool/TeamDeleteTool.js').TeamDeleteTool

// src/tools.ts:228-230
...(isAgentSwarmsEnabled()
  ? [getTeamCreateTool(), getTeamDeleteTool()]
  : []),
```

---

## 5. 依赖与外部交互

### 5.1 工具依赖图

```
TeamDeleteTool
├── zod (输入验证)
├── analytics (logEvent)
├── Tool.ts (buildTool, ToolDef)
├── agentSwarmsEnabled.ts (isAgentSwarmsEnabled)
├── lazySchema.ts (输入 schema 延迟加载)
├── slowOperations.ts (jsonStringify)
├── constants.ts (TEAM_DELETE_TOOL_NAME)
├── prompt.ts (getPrompt)
├── UI.tsx (renderToolResultMessage, renderToolUseMessage)
└── swarm/teamHelpers.ts
    ├── cleanupTeamDirectories
    ├── readTeamFile
    └── unregisterTeamForSessionCleanup
        └── bootstrap/state.ts (getSessionCreatedTeams)
├── swarm/teammateLayoutManager.ts (clearTeammateColors)
└── tasks.ts (clearLeaderTeamName)
```

### 5.2 与 TeamCreateTool 的关系

| TeamCreateTool | TeamDeleteTool |
|----------------|----------------|
| `setLeaderTeamName()` | `clearLeaderTeamName()` |
| `registerTeamForSessionCleanup()` | `unregisterTeamForSessionCleanup()` |
| `assignTeammateColor()` | `clearTeammateColors()` |
| 创建团队目录 | 删除团队目录 |
| 创建任务目录 | 删除任务目录 |
| `tengu_team_created` 事件 | `tengu_team_deleted` 事件 |

### 5.3 与 inProcessRunner 的集成

在 `src/utils/swarm/inProcessRunner.ts` 中，TeamDeleteTool 被注入到队友的可用工具列表中：

```typescript
// inProcessRunner.ts:982-995
tools: agentDefinition?.tools
  ? [
      ...new Set([
        ...agentDefinition.tools,
        SEND_MESSAGE_TOOL_NAME,
        TEAM_CREATE_TOOL_NAME,
        TEAM_DELETE_TOOL_NAME,  // 队友可以调用 TeamDelete
        TASK_CREATE_TOOL_NAME,
        TASK_GET_TOOL_NAME,
        TASK_LIST_TOOL_NAME,
        TASK_UPDATE_TOOL_NAME,
      ]),
    ]
  : ['*'],
```

### 5.4 权限与白名单

TeamDeleteTool 被多个权限系统引用：

1. **Coordinator 模式内部工具白名单**（`coordinatorMode.ts:29-34`）
2. **YOLO 自动模式安全白名单**（`classifierDecision.ts:80-82`）

```typescript
// classifierDecision.ts:80-82
TEAM_CREATE_TOOL_NAME,
TEAM_DELETE_TOOL_NAME,
SEND_MESSAGE_TOOL_NAME,
```

---

## 6. 风险、边界与改进建议

### 6.1 潜在风险

#### 6.1.1 活跃成员检查竞态条件

**风险**：活跃成员检查基于磁盘上的 teamFile，存在竞态窗口：
1. TeamDelete 读取 teamFile
2. 新成员加入（写入 teamFile）
3. TeamDelete 基于旧数据继续执行

**缓解**：目前依赖 Leader 正确使用工具，在确认所有成员已终止后才调用 TeamDelete。

#### 6.1.2 目录清理失败

**风险**：`cleanupTeamDirectories` 使用 `force: true` 的 `rm`，但以下情况可能失败：
- 文件被其他进程占用（Windows）
- 权限不足
- 磁盘 I/O 错误

**当前行为**：错误被捕获并记录到调试日志，不影响工具返回成功。

#### 6.1.3 会话清理重复执行

**风险**：如果 TeamDelete 成功但程序异常退出，`cleanupSessionTeams` 可能在下次启动时尝试清理已不存在的目录。

**缓解**：`unregisterTeamForSessionCleanup` 确保显式删除的团队不会进入会话清理列表。

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| 无团队上下文 | 返回成功，消息为 "No team name found, nothing to clean up" |
| 团队文件不存在 | 继续清理流程（目录可能已被手动删除）|
| 部分目录清理失败 | 记录错误，继续其他清理步骤 |
| Leader 尝试删除有其他活跃成员的团队 | 返回错误，要求先终止成员 |
| 团队成员 isActive = undefined | 被视为活跃成员（`isActive !== false`）|

### 6.3 改进建议

#### 6.3.1 增强活跃成员检查

```typescript
// 建议：添加更严格的检查
const activeMembers = nonLeadMembers.filter(m => {
  // 明确检查 isActive === true 或 undefined（视为活跃）
  if (m.isActive === false) return false
  
  // 额外检查：成员对应的进程是否仍然存在
  // 这需要额外的进程跟踪机制
  return true
})
```

#### 6.3.2 添加清理确认机制

```typescript
// 建议：添加可选的 force 参数
const inputSchema = lazySchema(() =>
  z.strictObject({
    force: z.boolean().optional().describe(
      'Force cleanup even if active members exist. Use with caution.'
    ),
  })
)
```

#### 6.3.3 改进错误处理

当前清理失败仅记录调试日志，建议：
- 将清理错误包含在返回结果中
- 提供部分清理状态

```typescript
export type Output = {
  success: boolean
  message: string
  team_name?: string
  cleanupDetails?: {
    teamDirRemoved: boolean
    tasksDirRemoved: boolean
    worktreesRemoved: number
    errors: string[]
  }
}
```

#### 6.3.4 添加超时机制

对于大规模团队（大量 worktrees 或任务），清理操作可能耗时较长，建议添加超时控制。

#### 6.3.5 事务性清理

当前清理是"尽力而为"的，建议实现事务性语义：
1. 先标记团队为"正在删除"状态
2. 执行清理
3. 确认清理完成后移除标记

这可以防止在清理过程中新成员加入。

### 6.4 测试建议

| 测试场景 | 验证点 |
|----------|--------|
| 正常清理 | 目录删除、状态重置、事件记录 |
| 存在活跃成员 | 拒绝执行、返回正确错误信息 |
| 无团队上下文 | 返回成功但不执行操作 |
| 部分目录已删除 | 继续清理其他目录 |
| 并发调用 | 幂等性验证 |
| 会话清理 | 未显式删除的团队在退出时被清理 |

---

## 7. 附录

### 7.1 工具提示词（prompt.ts）

```
# TeamDelete

Remove team and task directories when the swarm work is complete.

This operation:
- Removes the team directory (`~/.claude/teams/{team-name}/`)
- Removes the task directory (`~/.claude/tasks/{team-name}/`)
- Clears team context from the current session

**IMPORTANT**: TeamDelete will fail if the team still has active members. Gracefully terminate teammates first, then call TeamDelete after all teammates have shut down.

Use this when all teammates have finished their work and you want to clean up the team resources. The team name is automatically determined from the current session's team context.
```

### 7.2 UI 渲染行为

```typescript
// UI.tsx
export function renderToolUseMessage(_input: Record<string, unknown>): React.ReactNode {
  return 'cleanup team: current'
}

export function renderToolResultMessage(content: Output | string, _progressMessages: unknown, {
  verbose: _verbose
}: { verbose: boolean }): React.ReactNode {
  const result: Output = typeof content === 'string' ? jsonParse(content) : content

  // Suppress cleanup result - the batched shutdown message covers this
  if ('success' in result && 'team_name' in result && 'message' in result) {
    return null
  }
  return null
}
```

UI 渲染被抑制（返回 `null`），因为清理结果由批量的 shutdown 消息覆盖。

### 7.3 相关常量

```typescript
// constants.ts
export const TEAM_DELETE_TOOL_NAME = 'TeamDelete'

// swarm/constants.ts
export const TEAM_LEAD_NAME = 'team-lead'
```
