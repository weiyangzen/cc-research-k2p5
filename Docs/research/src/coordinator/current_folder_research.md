# Coordinator Mode 深度研究文档

## 1. 场景与职责

### 1.1 核心定位
Coordinator Mode（协调器模式）是 Claude Code 的一种特殊运行模式，它将主会话转变为一个**任务编排中心（Orchestrator）**，负责协调多个 Worker 子代理并行执行任务。该模式与 Fork Subagent 实验互斥，Coordinator 拥有独立的任务委托模型。

### 1.2 启用场景
- 通过环境变量 `CLAUDE_CODE_COORDINATOR_MODE=1` 显式启用
- 需要配合功能开关 `COORDINATOR_MODE`（通过 `feature('COORDINATOR_MODE')` 控制）
- 在 SIMPLE 模式下（`CLAUDE_CODE_SIMPLE=1`），Coordinator 仍然可用，但 Worker 工具受限

### 1.3 主要职责
1. **任务编排**：将用户请求分解为可并行执行的子任务，分派给 Worker 代理
2. **Worker 生命周期管理**：通过 AgentTool 启动 Worker、通过 TaskStopTool 停止 Worker、通过 SendMessageTool 继续 Worker 对话
3. **结果聚合**：接收 Worker 返回的 `<task-notification>` 消息，向用户综合汇报结果
4. **模式一致性维护**：在会话恢复时确保 Coordinator 模式与会话记录的模式匹配

---

## 2. 功能点目的

### 2.1 核心功能模块

| 功能点 | 目的 | 关键文件 |
|--------|------|----------|
| 模式检测与切换 | 动态检测当前是否处于 Coordinator 模式，支持会话恢复时的模式匹配 | `coordinatorMode.ts` |
| Worker 上下文注入 | 向 Worker 传递可用工具列表、MCP 服务器信息、Scratchpad 目录 | `coordinatorMode.ts` |
| Coordinator 系统提示 | 提供专门的系统提示，指导 Coordinator 如何编写 Worker Prompt、管理并发 | `coordinatorMode.ts` |
| 工具过滤 | 限制 Coordinator 只能使用编排相关工具（Agent/TaskStop/SendMessage/SyntheticOutput） | `toolPool.ts`, `constants/tools.ts` |
| 会话模式持久化 | 将会话模式（coordinator/normal）保存到会话记录，支持恢复 | `sessionStorage.ts`, `sessionRestore.ts` |

### 2.2 Coordinator 与 Worker 的工具权限差异

**Coordinator 允许的工具**（`COORDINATOR_MODE_ALLOWED_TOOLS`）：
- `Agent` - 启动新 Worker
- `TaskStop` - 停止运行中的 Worker
- `SendMessage` - 向已有 Worker 发送消息
- `SyntheticOutput` - 结构化输出

**Worker 允许的工具**（`ASYNC_AGENT_ALLOWED_TOOLS`）：
- 文件操作：Read, Edit, Write, NotebookEdit
- 搜索：Grep, Glob, WebSearch
- Shell：Bash, PowerShell
- 其他：TodoWrite, Skill, Enter/Exit Worktree, ToolSearch

**Worker 禁止的工具**（`ALL_AGENT_DISALLOWED_TOOLS`）：
- TaskOutput, ExitPlanMode, EnterPlanMode, AskUserQuestion, TaskStop, WorkflowTool
- AgentTool（除非用户是 ant，支持嵌套代理）

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 Coordinator 模式检测流程

```typescript
// coordinatorMode.ts:36-41
export function isCoordinatorMode(): boolean {
  if (feature('COORDINATOR_MODE')) {
    return isEnvTruthy(process.env.CLAUDE_CODE_COORDINATOR_MODE)
  }
  return false
}
```

检测逻辑：
1. 首先检查功能开关 `COORDINATOR_MODE` 是否启用（编译时/构建时决定）
2. 再检查运行时环境变量 `CLAUDE_CODE_COORDINATOR_MODE`

#### 3.1.2 会话恢复时的模式匹配流程

```typescript
// coordinatorMode.ts:49-78
export function matchSessionMode(
  sessionMode: 'coordinator' | 'normal' | undefined,
): string | undefined {
  if (!sessionMode) return undefined
  
  const currentIsCoordinator = isCoordinatorMode()
  const sessionIsCoordinator = sessionMode === 'coordinator'
  
  if (currentIsCoordinator === sessionIsCoordinator) {
    return undefined  // 模式一致，无需切换
  }
  
  // 翻转环境变量以匹配会话模式
  if (sessionIsCoordinator) {
    process.env.CLAUDE_CODE_COORDINATOR_MODE = '1'
  } else {
    delete process.env.CLAUDE_CODE_COORDINATOR_MODE
  }
  
  logEvent('tengu_coordinator_mode_switched', { to: sessionMode })
  
  return sessionIsCoordinator 
    ? 'Entered coordinator mode to match resumed session.'
    : 'Exited coordinator mode to match resumed session.'
}
```

调用点：
- `ResumeConversation.tsx:199` - 交互式会话恢复
- `sessionRestore.ts:429` - CLI `--resume`/`--continue` 路径

#### 3.1.3 Worker 上下文注入流程

```typescript
// coordinatorMode.ts:80-109
export function getCoordinatorUserContext(
  mcpClients: ReadonlyArray<{ name: string }>,
  scratchpadDir?: string,
): { [k: string]: string } {
  if (!isCoordinatorMode()) return {}
  
  // 根据 SIMPLE 模式决定 Worker 可用工具
  const workerTools = isEnvTruthy(process.env.CLAUDE_CODE_SIMPLE)
    ? [BASH_TOOL_NAME, FILE_READ_TOOL_NAME, FILE_EDIT_TOOL_NAME]
    : Array.from(ASYNC_AGENT_ALLOWED_TOOLS)
        .filter(name => !INTERNAL_WORKER_TOOLS.has(name))
  
  let content = `Workers spawned via the ${AGENT_TOOL_NAME} tool have access to these tools: ${workerTools}`
  
  if (mcpClients.length > 0) {
    content += `\n\nWorkers also have access to MCP tools from connected MCP servers: ${serverNames}`
  }
  
  if (scratchpadDir && isScratchpadGateEnabled()) {
    content += `\n\nScratchpad directory: ${scratchpadDir}\nWorkers can read and write here without permission prompts...`
  }
  
  return { workerToolsContext: content }
}
```

调用链：
1. `QueryEngine.ts:304-308` - SDK/Headless 路径注入
2. `REPL.tsx:115-119` - 交互式路径注入（通过 `getCoordinatorUserContext`）

#### 3.1.4 工具过滤流程

```typescript
// toolPool.ts:35-41
export function applyCoordinatorToolFilter(tools: Tools): Tools {
  return tools.filter(
    t =>
      COORDINATOR_MODE_ALLOWED_TOOLS.has(t.name) ||
      isPrActivitySubscriptionTool(t.name),
  )
}
```

调用链：
1. `mergeAndFilterTools()` - 工具池合并时应用过滤
2. `getTools()` in `tools.ts:280-297` - SIMPLE 模式下额外添加 Coordinator 工具

### 3.2 关键数据结构

#### 3.2.1 Coordinator 模式相关常量

```typescript
// constants/tools.ts:107-112
export const COORDINATOR_MODE_ALLOWED_TOOLS = new Set([
  AGENT_TOOL_NAME,      // "Agent" - 启动 Worker
  TASK_STOP_TOOL_NAME,  // "TaskStop" - 停止 Worker
  SEND_MESSAGE_TOOL_NAME, // "SendMessage" - 继续 Worker
  SYNTHETIC_OUTPUT_TOOL_NAME, // "SyntheticOutput" - 结构化输出
])
```

#### 3.2.2 Worker 内部工具（对 Worker 不可见）

```typescript
// coordinatorMode.ts:29-34
const INTERNAL_WORKER_TOOLS = new Set([
  TEAM_CREATE_TOOL_NAME,
  TEAM_DELETE_TOOL_NAME,
  SEND_MESSAGE_TOOL_NAME,
  SYNTHETIC_OUTPUT_TOOL_NAME,
])
```

#### 3.2.3 会话模式持久化格式

```typescript
// 存储在会话元数据中
interface SessionMetadata {
  mode?: 'coordinator' | 'normal'
  // ... 其他字段
}
```

读写位置：
- 写入：`sessionStorage.ts:saveMode()` - `ResumeConversation.tsx:244`, `conversation.ts:237`
- 读取：`loadConversationForResume()` 返回的 `ResumeLoadResult.mode`

### 3.3 协议与交互格式

#### 3.3.1 Worker 结果通知格式（XML）

Coordinator 接收的 Worker 结果使用特定的 XML 格式：

```xml
<task-notification>
  <task-id>{agentId}</task-id>
  <status>completed|failed|killed</status>
  <summary>{human-readable status summary}</summary>
  <result>{agent's final text response}</result>
  <usage>
    <total_tokens>N</total_tokens>
    <tool_uses>N</tool_uses>
    <duration_ms>N</duration_ms>
  </usage>
</task-notification>
```

解析位置：Coordinator 系统提示中说明（`coordinatorMode.ts:147-165`），实际解析在 `messages.ts` 和 `AgentTool.tsx` 中处理。

#### 3.3.2 Coordinator 系统提示结构

```
## 1. Your Role
- 帮助用户实现目标
- 指导 Worker 进行研究、实现和验证
- 综合结果并与用户沟通
- 直接回答无需工具的问题

## 2. Your Tools
- Agent - 启动新 Worker
- SendMessage - 继续已有 Worker
- TaskStop - 停止 Worker
- subscribe_pr_activity / unsubscribe_pr_activity - GitHub PR 事件订阅

## 3. Workers
- subagent_type: 'worker'
- Worker 拥有标准工具、MCP 工具和项目 Skills

## 4. Task Workflow
| Phase | Who | Purpose |
|-------|-----|---------|
| Research | Workers (parallel) | 调查代码库 |
| Synthesis | Coordinator | 理解问题，制定实现规范 |
| Implementation | Workers | 按规范执行修改 |
| Verification | Workers | 验证修改正确性 |

## 5. Writing Worker Prompts
- 必须自包含，Worker 无法看到 Coordinator 的对话
- 必须综合研究发现，提供具体文件路径和行号
- 选择 Continue vs Spawn：高上下文重叠用 Continue，低重叠用 Spawn
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心实现文件

| 文件路径 | 职责 | 关键导出 |
|----------|------|----------|
| `src/coordinator/coordinatorMode.ts` | Coordinator 模式核心逻辑 | `isCoordinatorMode()`, `matchSessionMode()`, `getCoordinatorUserContext()`, `getCoordinatorSystemPrompt()` |
| `src/constants/tools.ts` | 工具权限常量定义 | `COORDINATOR_MODE_ALLOWED_TOOLS`, `ASYNC_AGENT_ALLOWED_TOOLS`, `ALL_AGENT_DISALLOWED_TOOLS` |
| `src/utils/toolPool.ts` | 工具池过滤逻辑 | `applyCoordinatorToolFilter()`, `mergeAndFilterTools()` |
| `src/utils/systemPrompt.ts` | 系统提示构建 | `buildEffectiveSystemPrompt()` -  Coordinator 模式分支 |

### 4.2 调用方文件

| 文件路径 | 调用内容 | 场景 |
|----------|----------|------|
| `src/QueryEngine.ts:112-118` | 条件导入 `getCoordinatorUserContext` | SDK/Headless 路径构建用户上下文 |
| `src/QueryEngine.ts:304-308` | 调用 `getCoordinatorUserContext()` | 注入 Worker 工具上下文 |
| `src/screens/REPL.tsx:115-119` | 条件导入 `getCoordinatorUserContext` | 交互式路径构建用户上下文 |
| `src/screens/ResumeConversation.tsx:197-244` | 导入并调用 `matchSessionMode()`, `isCoordinatorMode()`, `saveMode()` | 会话恢复时模式匹配 |
| `src/main.tsx:76` | 条件导入 `coordinatorModeModule` | CLI 启动路径 |
| `src/tools.ts:120-122` | 条件导入 `coordinatorModeModule` | 工具池组装 |
| `src/tools/AgentTool/AgentTool.tsx:9,223,553` | 导入并调用 `isCoordinatorMode()` | Agent 工具执行逻辑 |
| `src/tools/AgentTool/forkSubagent.ts:9,34` | 导入并调用 `isCoordinatorMode()` | Fork Subagent 与 Coordinator 互斥检查 |
| `src/tools/AgentTool/resumeAgent.ts:4,251` | 导入并调用 `isCoordinatorMode()` | 恢复 Agent 时启用摘要 |
| `src/tools/AgentTool/builtInAgents.ts:35-43` | 条件导入 `getCoordinatorAgents` | Coordinator 模式下的内置代理 |
| `src/utils/systemPrompt.ts:62-75` | 条件导入 `getCoordinatorSystemPrompt` | 构建 Coordinator 系统提示 |
| `src/utils/sessionRestore.ts:244,429,515` | 调用 Coordinator 模式相关函数 | 会话恢复处理 |
| `src/commands/clear/conversation.ts:230-238` | 调用 `isCoordinatorMode()`, `saveMode()` | /clear 命令后保存模式 |
| `src/components/PromptInput/PromptInputFooterLeftSide.tsx:6,276` | 条件导入并调用 `isCoordinatorMode()` | UI 显示 Coordinator 状态 |

### 4.3 关键代码片段

#### Coordinator 系统提示注入点
```typescript
// src/utils/systemPrompt.ts:59-75
if (
  feature('COORDINATOR_MODE') &&
  isEnvTruthy(process.env.CLAUDE_CODE_COORDINATOR_MODE) &&
  !mainThreadAgentDefinition
) {
  const { getCoordinatorSystemPrompt } =
    require('../coordinator/coordinatorMode.js')
  return asSystemPrompt([
    getCoordinatorSystemPrompt(),
    ...(appendSystemPrompt ? [appendSystemPrompt] : []),
  ])
}
```

#### AgentTool 中的 Coordinator 检测
```typescript
// src/tools/AgentTool/AgentTool.tsx:251-252,553-567
const model = isCoordinatorMode() ? undefined : modelParam
// ...
const isCoordinator = feature('COORDINATOR_MODE') 
  ? isEnvTruthy(process.env.CLAUDE_CODE_COORDINATOR_MODE) 
  : false
const shouldRunAsync = (
  run_in_background === true || 
  selectedAgent.background === true || 
  isCoordinator ||  // Coordinator 模式下强制异步
  forceAsync || 
  assistantForceAsync || 
  (proactiveModule?.isProactiveActive() ?? false)
) && !isBackgroundTasksDisabled
```

#### Fork Subagent 与 Coordinator 互斥
```typescript
// src/tools/AgentTool/forkSubagent.ts:32-38
export function isForkSubagentEnabled(): boolean {
  if (feature('FORK_SUBAGENT')) {
    if (isCoordinatorMode()) return false  // 互斥
    if (getIsNonInteractiveSession()) return false
    return true
  }
  return false
}
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
coordinatorMode.ts
├── constants/tools.ts          # ASYNC_AGENT_ALLOWED_TOOLS, COORDINATOR_MODE_ALLOWED_TOOLS
├── constants/xml.ts            # FORK_BOILERPLATE_TAG (通过间接引用)
├── services/analytics/         # logEvent, GrowthBook 检查
├── tools/AgentTool/constants.ts # AGENT_TOOL_NAME
├── tools/BashTool/toolName.ts  # BASH_TOOL_NAME
├── tools/FileEditTool/constants.ts # FILE_EDIT_TOOL_NAME
├── tools/FileReadTool/prompt.ts # FILE_READ_TOOL_NAME
├── tools/SendMessageTool/constants.ts # SEND_MESSAGE_TOOL_NAME
├── tools/SyntheticOutputTool/  # SYNTHETIC_OUTPUT_TOOL_NAME
├── tools/TaskStopTool/prompt.ts # TASK_STOP_TOOL_NAME
├── tools/TeamCreateTool/constants.ts # TEAM_CREATE_TOOL_NAME
├── tools/TeamDeleteTool/constants.ts # TEAM_DELETE_TOOL_NAME
└── utils/envUtils.ts           # isEnvTruthy
```

### 5.2 外部交互

| 交互方 | 交互方式 | 目的 |
|--------|----------|------|
| GrowthBook | `checkStatsigFeatureGate_CACHED_MAY_BE_STALE('tengu_scratch')` | Scratchpad 功能开关检查 |
| 会话存储 | `saveMode()` / 会话元数据 | 模式持久化 |
| Worker 代理 | AgentTool / SendMessageTool / TaskStopTool | Worker 生命周期管理 |
| MCP 服务器 | 通过 `mcpClients` 参数传递 | Worker 可用 MCP 工具信息 |

### 5.3 循环依赖处理

Coordinator 模块通过**惰性导入（Lazy Require）**避免循环依赖：

```typescript
// 模式 1：函数内惰性导入
if (feature('COORDINATOR_MODE')) {
  const { getCoordinatorSystemPrompt } =
    require('../coordinator/coordinatorMode.js')
  // ...
}

// 模式 2：条件常量导入
const coordinatorModeModule = feature('COORDINATOR_MODE')
  ? (require('./coordinator/coordinatorMode.js') as typeof import('./coordinator/coordinatorMode.js'))
  : null
// 使用时：coordinatorModeModule?.isCoordinatorMode()
```

涉及循环依赖风险的路径：
- `coordinatorMode.ts` → `constants/tools.ts` → 各 Tool 定义 → `AgentTool` → `coordinatorMode.ts`
- `systemPrompt.ts` → `coordinatorMode.ts` → `utils/envUtils.ts`（安全）

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 模式切换竞态条件
**风险**：`matchSessionMode` 直接修改 `process.env.CLAUDE_CODE_COORDINATOR_MODE`，在多线程/异步场景下可能导致竞态。

**缓解**：目前仅在会话恢复时调用一次，且会话恢复是串行流程。

#### 6.1.2 工具过滤不一致
**风险**：`isCoordinatorMode()` 在运行时动态检查环境变量，而工具过滤在多个位置（`toolPool.ts`, `tools.ts`, `AgentTool.tsx`）进行，可能因检查时机不同导致不一致。

**代码示例**：
```typescript
// tools.ts:280-297 - SIMPLE 模式下的 Coordinator 工具添加
if (
  feature('COORDINATOR_MODE') &&
  coordinatorModeModule?.isCoordinatorMode()
) {
  simpleTools.push(AgentTool, TaskStopTool, getSendMessageTool())
}
```

#### 6.1.3 Fork Subagent 与 Coordinator 互斥但未完全隔离
**风险**：`isForkSubagentEnabled()` 返回 false 当 Coordinator 启用，但代码中仍有 `FORK_AGENT` 定义，理论上存在误用可能。

### 6.2 边界条件

| 边界条件 | 行为 | 代码位置 |
|----------|------|----------|
| `COORDINATOR_MODE` 功能开关关闭 | `isCoordinatorMode()` 始终返回 false | `coordinatorMode.ts:37` |
| 会话无模式记录 | `matchSessionMode()` 返回 undefined，不切换 | `coordinatorMode.ts:53-54` |
| SIMPLE 模式 + Coordinator | Worker 仅获得 Bash/Read/Edit 工具 | `coordinatorMode.ts:88-95` |
| MCP 服务器未连接 | Worker 上下文不显示 MCP 信息 | `coordinatorMode.ts:99-102` |
| Scratchpad 未启用 | Worker 上下文不显示 Scratchpad 目录 | `coordinatorMode.ts:104-106` |
| 非交互式会话 | Fork Subagent 禁用，但 Coordinator 仍可用 | `forkSubagent.ts:35` |

### 6.3 改进建议

#### 6.3.1 统一模式状态管理
当前状态分散在：
- `process.env.CLAUDE_CODE_COORDINATOR_MODE`（运行时）
- 会话元数据 `mode` 字段（持久化）
- `feature('COORDINATOR_MODE')`（编译时）

建议：引入单一状态源（如 `AppState.coordinatorMode`），环境变量作为初始化来源。

#### 6.3.2 增强类型安全
当前多处使用字符串字面量 `'coordinator' | 'normal'`，建议：
```typescript
export type SessionMode = 'coordinator' | 'normal'
```

#### 6.3.3 Worker 工具权限细化
当前 Worker 工具权限是静态集合，建议支持：
- 按 Worker 类型动态调整工具权限
- 用户自定义 Worker 工具白名单

#### 6.3.4 Coordinator 与 Fork Subagent 的潜在统一
两者都实现了"父代理委托子代理"的模型，但实现方式不同：
- Coordinator：显式编排，工具受限
- Fork：隐式分叉，继承完整上下文

建议：评估是否可以统一为"编排策略"配置，而非互斥模式。

#### 6.3.5 会话恢复模式切换的副作用
当前 `matchSessionMode` 修改环境变量后，不会自动刷新 Agent 定义（`builtInAgents.ts` 中的 `getCoordinatorAgents()` 缓存）。

建议：在模式切换后自动触发 Agent 定义刷新，或添加显式刷新机制。

---

## 7. 附录：相关文件索引

### 7.1 核心文件
- `/home/sansha/Github/claude-code-instructkr/src/coordinator/coordinatorMode.ts` - Coordinator 模式主实现（369 行）

### 7.2 常量定义
- `/home/sansha/Github/claude-code-instructkr/src/constants/tools.ts` - 工具权限常量

### 7.3 工具集成
- `/home/sansha/Github/claude-code-instructkr/src/tools.ts` - 工具池组装
- `/home/sansha/Github/claude-code-instructkr/src/utils/toolPool.ts` - 工具过滤逻辑
- `/home/sansha/Github/claude-code-instructkr/src/tools/AgentTool/AgentTool.tsx` - Agent 工具实现
- `/home/sansha/Github/claude-code-instructkr/src/tools/AgentTool/forkSubagent.ts` - Fork Subagent（与 Coordinator 互斥）
- `/home/sansha/Github/claude-code-instructkr/src/tools/AgentTool/resumeAgent.ts` - Agent 恢复逻辑
- `/home/sansha/Github/claude-code-instructkr/src/tools/AgentTool/builtInAgents.ts` - 内置 Agent 定义

### 7.4 系统提示
- `/home/sansha/Github/claude-code-instructkr/src/utils/systemPrompt.ts` - 系统提示构建

### 7.5 会话管理
- `/home/sansha/Github/claude-code-instructkr/src/utils/sessionRestore.ts` - 会话恢复逻辑
- `/home/sansha/Github/claude-code-instructkr/src/utils/sessionStorage.ts` - 会话存储（含 `saveMode`）
- `/home/sansha/Github/claude-code-instructkr/src/screens/ResumeConversation.tsx` - 交互式会话恢复 UI

### 7.6 命令处理
- `/home/sansha/Github/claude-code-instructkr/src/commands/clear/conversation.ts` - /clear 命令（保存模式）

### 7.7 UI 组件
- `/home/sansha/Github/claude-code-instructkr/src/components/PromptInput/PromptInputFooterLeftSide.tsx` - 底部状态栏（显示 Coordinator 状态）

### 7.8 主入口
- `/home/sansha/Github/claude-code-instructkr/src/main.tsx` - CLI 主入口
- `/home/sansha/Github/claude-code-instructkr/src/QueryEngine.ts` - SDK/Headless 查询引擎
- `/home/sansha/Github/claude-code-instructkr/src/screens/REPL.tsx` - 交互式 REPL
