# TeamCreateTool 研究文档

## 1. 场景与职责

### 1.1 核心定位

TeamCreateTool 是 Claude Code 多智能体协同系统（Agent Swarm）的入口工具，负责创建一个新的团队（Team）来协调多个 Agent 并行工作。它是整个 Swarm 系统的起点，为后续的 teammate 创建、任务分配、消息传递提供基础设施。

### 1.2 使用场景

- **用户明确请求使用团队/群/swarm**: 当用户说 "use a team"、"swarm"、"group of agents" 时
- **多 Agent 协作需求**: 任务复杂到需要并行工作（如全栈功能开发、代码重构+测试保持、多阶段项目）
- **协调与协作**: 用户提到希望 agents 一起工作、协调或协作

### 1.3 团队模型 (Team = TaskList)

TeamCreateTool 建立的团队与任务列表（TaskList）是 1:1 对应关系：
- 团队配置存储在: `~/.claude/teams/{team-name}/config.json`
- 任务列表存储在: `~/.claude/tasks/{team-name}/`
- 所有 teammates 共享同一个任务列表目录

### 1.4 权限控制

工具启用受 `isAgentSwarmsEnabled()` 控制：
- **Ant 构建**: 始终启用
- **外部构建**: 需要同时满足:
  1. 环境变量 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=true` 或 `--agent-teams` 标志
  2. GrowthBook killswitch `tengu_amber_flint` 启用

---

## 2. 功能点目的

### 2.1 主要功能

| 功能 | 目的 |
|------|------|
| 创建团队配置 | 在磁盘上建立团队元数据，供所有 teammates 发现和加入 |
| 初始化任务列表 | 确保团队有独立的任务编号空间（从1开始） |
| 注册团队领导 | 将当前 session 设为 team lead，管理 teammates |
| 会话清理注册 | 注册到 sessionCreatedTeams，确保异常退出时清理 |
| 名称去重 | 如果请求的团队名已存在，自动生成唯一名称 |

### 2.2 约束与限制

- **单团队限制**: 一个 leader 只能同时管理一个团队，创建新团队前必须先删除现有团队
- **Leader 身份**: 创建者自动成为 team-lead，ID 格式为 `team-lead@{teamName}`
- **非 teammate**: Leader 不设置 `CLAUDE_CODE_AGENT_ID`，`isTeammate()` 返回 false

### 2.3 输出结果

```typescript
{
  team_name: string;        // 最终确定的团队名称
  team_file_path: string;   // 团队配置文件路径
  lead_agent_id: string;    // 领导者的 Agent ID
}
```

---

## 3. 具体技术实现

### 3.1 输入模式 (Zod Schema)

```typescript
{
  team_name: string;        // 必填，团队名称
  description?: string;     // 可选，团队描述/目的
  agent_type?: string;      // 可选，团队领导类型/角色
}
```

### 3.2 核心执行流程

```
TeamCreateTool.call()
├── 1. 检查是否已在团队中 (appState.teamContext?.teamName)
│   └── 如果是 → 抛出错误
├── 2. 生成唯一团队名 (generateUniqueTeamName)
│   └── 如果名称已存在 → 使用 generateWordSlug() 生成新名称
├── 3. 构建 TeamFile 数据结构
│   ├── leadAgentId = formatAgentId(TEAM_LEAD_NAME, finalTeamName)
│   ├── leadSessionId = getSessionId()
│   ├── members[0] = leader (name='team-lead', agentType, model, cwd, subscriptions)
│   └── createdAt = Date.now()
├── 4. 写入团队配置 (writeTeamFileAsync)
├── 5. 注册会话清理 (registerTeamForSessionCleanup)
├── 6. 重置任务列表 (resetTaskList + ensureTasksDir)
├── 7. 设置 leader 团队名 (setLeaderTeamName)
├── 8. 更新 AppState.teamContext
│   ├── teamName, teamFilePath, leadAgentId
│   └── teammates[leadAgentId] = { name, agentType, color, cwd, spawnedAt }
└── 9. 记录分析事件 (tengu_team_created)
```

### 3.3 关键数据结构

#### TeamFile (团队配置)

```typescript
type TeamFile = {
  name: string;                    // 团队名称
  description?: string;            // 团队描述
  createdAt: number;               // 创建时间戳
  leadAgentId: string;             // 领导者 Agent ID
  leadSessionId?: string;          // 领导者 Session ID（用于发现）
  hiddenPaneIds?: string[];        // 隐藏的 Pane ID 列表
  teamAllowedPaths?: TeamAllowedPath[];  // 团队共享的允许路径
  members: Array<{
    agentId: string;               // Agent ID (name@teamName)
    name: string;                  // 显示名称
    agentType?: string;            // Agent 类型
    model?: string;                // 使用的模型
    prompt?: string;               // 自定义提示词
    color?: string;                // 颜色标识
    planModeRequired?: boolean;    // 是否需要计划模式
    joinedAt: number;              // 加入时间
    tmuxPaneId: string;            // tmux pane ID
    cwd: string;                   // 工作目录
    worktreePath?: string;         // git worktree 路径
    sessionId?: string;            // session ID
    subscriptions: string[];       // 订阅列表
    backendType?: BackendType;     // 后端类型
    isActive?: boolean;            // 是否活跃
    mode?: PermissionMode;         // 权限模式
  }>
}
```

### 3.4 Agent ID 生成

使用确定性 ID 系统 (`src/utils/agentId.ts`):
- **格式**: `agentName@teamName`
- **Leader ID**: `team-lead@my-project`
- **示例**: `researcher@my-project`, `tester@my-project`

### 3.5 颜色分配

通过 `assignTeammateColor()` 从调色板轮询分配:
```typescript
const AGENT_COLORS = ['red', 'blue', 'green', 'yellow', 'purple', 'orange', 'pink', 'cyan']
```

---

## 4. 关键代码路径与文件引用

### 4.1 工具实现文件

| 文件 | 职责 |
|------|------|
| `src/tools/TeamCreateTool/TeamCreateTool.ts` | 主工具实现，包含输入验证、团队创建逻辑 |
| `src/tools/TeamCreateTool/constants.ts` | 工具名称常量 `TEAM_CREATE_TOOL_NAME = 'TeamCreate'` |
| `src/tools/TeamCreateTool/prompt.ts` | 工具提示词，描述使用场景、工作流程、最佳实践 |
| `src/tools/TeamCreateTool/UI.tsx` | 工具使用消息渲染 (`create team: ${team_name}`) |

### 4.2 核心依赖文件

| 文件 | 提供的功能 |
|------|-----------|
| `src/utils/swarm/teamHelpers.ts` | `TeamFile` 类型定义、读写团队配置、成员管理、清理 |
| `src/utils/swarm/constants.ts` | `TEAM_LEAD_NAME = 'team-lead'` 等常量 |
| `src/utils/swarm/teammateLayoutManager.ts` | `assignTeammateColor()` 颜色分配 |
| `src/utils/swarm/backends/registry.ts` | `getResolvedTeammateMode()`  teammate 模式 |
| `src/utils/agentId.ts` | `formatAgentId()` 确定性 ID 生成 |
| `src/utils/tasks.ts` | `resetTaskList()`, `setLeaderTeamName()`, `sanitizeName()` |
| `src/utils/words.ts` | `generateWordSlug()` 随机名称生成 |
| `src/utils/agentSwarmsEnabled.ts` | `isAgentSwarmsEnabled()` 功能开关 |
| `src/utils/model/model.ts` | `parseUserSpecifiedModel()` 模型解析 |
| `src/bootstrap/state.ts` | `getSessionId()`, `getSessionCreatedTeams()` |

### 4.3 调用方/集成点

| 文件 | 集成方式 |
|------|---------|
| `src/tools.ts` | 通过 `getTeamCreateTool()` 延迟加载，条件注册到工具列表 |
| `src/utils/swarm/inProcessRunner.ts` | 导入 `TEAM_CREATE_TOOL_NAME` 作为 teammate 必备工具 |
| `src/utils/permissions/classifierDecision.ts` | 将 `TeamCreate` 加入 `SAFE_YOLO_ALLOWLISTED_TOOLS` |
| `src/coordinator/coordinatorMode.ts` | 导入工具名，用于 coordinator 模式工具过滤 |

### 4.4 代码路径示例

**工具注册路径**:
```
src/tools.ts:getAllBaseTools()
└── isAgentSwarmsEnabled() ? [getTeamCreateTool(), getTeamDeleteTool()] : []
    └── getTeamCreateTool() = require('./tools/TeamCreateTool/TeamCreateTool.js').TeamCreateTool
```

**团队创建执行路径**:
```
TeamCreateTool.call(input, context)
├── readTeamFile(team_name) [src/utils/swarm/teamHelpers.ts:131]
├── generateWordSlug() [src/utils/words.ts:785]
├── formatAgentId(TEAM_LEAD_NAME, finalTeamName) [src/utils/agentId.ts:38]
├── parseUserSpecifiedModel() [src/utils/model/model.ts:445]
├── getTeamFilePath() [src/utils/swarm/teamHelpers.ts:122]
├── writeTeamFileAsync() [src/utils/swarm/teamHelpers.ts:175]
├── registerTeamForSessionCleanup() [src/utils/swarm/teamHelpers.ts:560]
├── resetTaskList(sanitizeName(teamName)) [src/utils/tasks.ts:147]
├── setLeaderTeamName() [src/utils/tasks.ts:31]
├── assignTeammateColor() [src/utils/swarm/teammateLayoutManager.ts:22]
└── logEvent('tengu_team_created') [src/services/analytics/index.js]
```

---

## 5. 依赖与外部交互

### 5.1 文件系统交互

| 路径 | 用途 |
|------|------|
| `~/.claude/teams/{team-name}/config.json` | 团队配置文件 |
| `~/.claude/tasks/{team-name}/` | 团队任务列表目录 |
| `~/.claude/tasks/{team-name}/.lock` | 任务列表锁文件（并发控制） |
| `~/.claude/tasks/{team-name}/.highwatermark` | 任务 ID 高水位标记 |

### 5.2 状态管理

- **AppState.teamContext**: 存储当前团队的运行时状态
  - `teamName`, `teamFilePath`, `leadAgentId`
  - `teammates`: 队友映射表（包括 leader 自己）

- **Session State** (`src/bootstrap/state.ts`):
  - `sessionCreatedTeams`: Set<string>，跟踪本会话创建的团队，用于清理

### 5.3 分析事件

```typescript
logEvent('tengu_team_created', {
  team_name: finalTeamName,
  teammate_count: 1,
  lead_agent_type: leadAgentType,
  teammate_mode: getResolvedTeammateMode(),  // 'in-process' | 'tmux'
})
```

### 5.4 与 teammate 执行模式的关系

TeamCreateTool 本身不直接创建 teammates，但它为 teammate 创建奠定基础:

1. **In-process 模式**: Teammates 在当前进程中通过 `InProcessBackend` 运行
2. **Tmux 模式**: Teammates 在独立的 tmux pane 中运行

模式由 `getResolvedTeammateMode()` 决定，取决于:
- `CLAUDE_CODE_TEAMMATE_MODE` 环境变量 ('auto' | 'tmux' | 'in-process')
- 是否在 tmux/iTerm2 环境中

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险 | 描述 | 缓解措施 |
|------|------|---------|
| 团队名冲突 | 并发创建同名团队可能导致覆盖 | `generateUniqueTeamName()` 自动重命名 |
| 磁盘残留 | 异常退出时团队文件可能残留 | `registerTeamForSessionCleanup()` + `cleanupSessionTeams()` |
| 单团队限制 | Leader 只能管理一个团队，误操作会报错 | 明确的错误消息提示使用 TeamDelete |
| 权限绕过 | TeamCreate 在 auto-mode 分类器白名单中 | 工具本身只写配置，不执行危险操作 |

### 6.2 边界情况

1. **空团队名**: 输入验证会拒绝 (`team_name.trim().length === 0`)
2. **团队名已存在**: 自动生成新名称（`generateWordSlug()`），不报错
3. **已在团队中**: 抛出错误，要求先删除现有团队
4. **非交互式会话**: 功能可用，但 teammate 执行会回退到 in-process 模式

### 6.3 改进建议

#### 6.3.1 短期改进

1. **团队名规范化**: 当前 `sanitizeName()` 只替换非字母数字字符，可能导致冲突（如 "my-team" 和 "my_team" 都变成 "my-team"）
   - 建议: 添加重复检测和自动后缀

2. **错误信息优化**: 当用户已在团队中时的错误消息可以更友好，提供直接删除的选项

3. **团队配置验证**: 写入前可以增加 schema 验证，防止磁盘损坏导致解析失败

#### 6.3.2 中期改进

1. **团队模板**: 支持预设团队结构（如 "research-team", "dev-team" 预配置不同角色）

2. **团队元数据扩展**: 当前 `description` 字段未被充分利用，可以添加:
   - 团队目标/范围
   - 预期完成时间
   - 关联的项目/仓库

3. **并发创建保护**: 当前依赖文件系统原子操作，可以增加分布式锁机制

#### 6.3.3 长期架构考虑

1. **团队生命周期管理**: 当前清理依赖 session 结束，可以考虑:
   - 空闲超时自动清理
   - 持久化团队（跨 session）
   - 团队归档/历史记录

2. **团队间通信**: 当前设计是星型（leader-hub），可以考虑:
   - 点对点消息（teammate-to-teammate）
   - 多团队协调

3. **可观测性**: 团队创建和运行状态可以暴露更多指标:
   - 团队存活时间
   - 消息吞吐量
   - 任务完成率

### 6.4 测试建议

当前未发现针对 TeamCreateTool 的单元测试。建议添加:

1. **单元测试**:
   - 输入验证边界
   - 团队名生成/去重逻辑
   - 文件系统操作（mock）

2. **集成测试**:
   - 完整团队创建流程
   - 与 TeamDeleteTool 的交互
   - 会话清理验证

3. **E2E 测试**:
   - 多 teammate 协作场景
   - 异常退出恢复

---

## 7. 相关文档链接

- 提示词文档: `src/tools/TeamCreateTool/prompt.ts`
- 团队辅助函数: `src/utils/swarm/teamHelpers.ts`
- Agent ID 系统: `src/utils/agentId.ts`
- 任务管理: `src/utils/tasks.ts`
- Teammate 执行器: `src/utils/swarm/inProcessRunner.ts`
- Backend 注册表: `src/utils/swarm/backends/registry.ts`
