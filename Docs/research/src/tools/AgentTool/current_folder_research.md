# AgentTool 深度研究文档

## 1. 场景与职责

### 1.1 核心定位
AgentTool 是 Claude Code 中用于**派生子代理(subagent)**的核心工具，允许主代理将复杂任务委托给专门的子代理执行。它是实现多代理协作、任务并行化和职责分离的基础架构组件。

### 1.2 主要使用场景

| 场景 | 说明 |
|------|------|
| **任务委托** | 将复杂多步骤任务交给专门的子代理处理 |
| **并行执行** | 同时启动多个子代理处理独立任务 |
| **专业化分工** | 使用特定类型的代理(如 Explore、Plan、Verification) |
| **后台执行** | 启动长时间运行的后台代理任务 |
| **Fork 子代理** | 继承父代理完整上下文的轻量级子进程 |
| **团队协作** | 在 Agent Swarms 模式下创建 teammate |

### 1.3 架构位置
```
主代理 (Main Thread)
    │
    ├──► AgentTool.call() ──► 子代理选择/创建
    │                           │
    │   ┌───────────────────────┼───────────────────────┐
    │   │                       │                       │
    ▼   ▼                       ▼                       ▼
同步子代理              异步(后台)子代理         Teammate 创建
(runAgent)            (runAsyncAgentLifecycle)   (spawnTeammate)
    │                       │                       │
    ▼                       ▼                       ▼
阻塞式执行              非阻塞+通知机制          独立进程(tmux/iTerm2)
```

---

## 2. 功能点目的

### 2.1 核心功能模块

#### 2.1.1 代理类型选择与加载 (`loadAgentsDir.ts`)
- **目的**: 从多个来源加载代理定义并解析配置
- **来源优先级**: built-in > plugin > userSettings > projectSettings > flagSettings > policySettings
- **关键能力**:
  - 支持 Markdown 和 JSON 格式的代理定义
  - 解析 frontmatter 配置(tools, model, permissionMode, memory, hooks 等)
  - MCP 服务器配置验证
  - 代理记忆(Agent Memory)作用域管理(user/project/local)

#### 2.1.2 内置代理 (`built-in/`)
| 代理类型 | 文件 | 用途 | 特殊配置 |
|---------|------|------|---------|
| general-purpose | `generalPurposeAgent.ts` | 通用目的代理，默认选择 | tools: ['*'] |
| Explore | `exploreAgent.ts` | 代码库探索，只读搜索 | 禁止编辑工具，omitClaudeMd |
| Plan | `planAgent.ts` | 软件架构规划 | 禁止编辑工具，omitClaudeMd |
| claude-code-guide | `claudeCodeGuideAgent.ts` | Claude Code 使用指南 | model: 'haiku' |
| statusline-setup | `statuslineSetup.ts` | 状态栏配置 | tools: ['Read', 'Edit'] |
| verification | `verificationAgent.ts` | 实现验证 | background: true, color: 'red' |

#### 2.1.3 Fork 子代理 (`forkSubagent.ts`)
- **目的**: 提供轻量级子进程，继承父代理完整上下文
- **关键特性**:
  - 共享父代理的系统提示词和工具定义(实现 prompt cache 命中)
  - 通过 `buildForkedMessages()` 构建子代理消息前缀
  - 递归 fork 防护(禁止在 fork 子代理内再次 fork)
  - Worktree 隔离支持

#### 2.1.4 代理执行引擎 (`runAgent.ts`)
- **目的**: 实际驱动子代理的执行循环
- **核心职责**:
  - 初始化代理特定的 MCP 服务器
  - 构建代理系统提示词
  - 执行 `query()` 循环处理消息流
  - 记录 sidechain transcript 用于恢复
  - 资源清理(MCP 连接、hooks、缓存状态等)

#### 2.1.5 生命周期管理 (`agentToolUtils.ts`)
- **工具过滤**: `filterToolsForAgent()` - 根据代理类型过滤可用工具
- **工具解析**: `resolveAgentTools()` - 解析通配符和权限规则
- **结果最终化**: `finalizeAgentTool()` - 统计 token/工具使用/耗时
- **异步生命周期**: `runAsyncAgentLifecycle()` - 后台代理完整生命周期
- **交接分类**: `classifyHandoffIfNeeded()` - 自动模式下的安全审查

#### 2.1.6 代理记忆管理 (`agentMemory.ts`, `agentMemorySnapshot.ts`)
- **作用域**: user(~/.claude/) / project(.claude/) / local(.claude/agent-memory-local/)
- **功能**: 持久化代理学习的内容，跨会话保持记忆
- **快照机制**: 项目级记忆快照的初始化和更新

#### 2.1.7 UI 渲染 (`UI.tsx`)
- **进度展示**: 实时显示子代理执行进度
- **消息分组**: 将连续的搜索/读取操作折叠为摘要
- **结果展示**: 同步/异步/远程代理的不同结果渲染
- **分组展示**: 多个代理并行执行时的统一展示

---

## 3. 具体技术实现

### 3.1 输入输出 Schema

```typescript
// 基础输入 (所有模式)
{
  description: string;           // 任务描述(3-5词)
  prompt: string;                // 具体任务指令
  subagent_type?: string;        // 代理类型(可选，省略则使用 fork 或 general-purpose)
  model?: 'sonnet' | 'opus' | 'haiku';  // 模型覆盖
  run_in_background?: boolean;   // 后台运行
}

// 多代理参数 (KAIROS feature)
{
  name?: string;                 // 代理名称(SendMessage 路由用)
  team_name?: string;            // 团队名称
  mode?: PermissionMode;         // 权限模式
  isolation?: 'worktree' | 'remote';  // 隔离模式
  cwd?: string;                  // 工作目录覆盖
}
```

### 3.2 核心执行流程

#### 3.2.1 同步代理执行流程
```
AgentTool.call()
    │
    ├──► 解析输入参数
    ├──► 检查权限(MCP 要求、权限规则)
    ├──► 选择代理定义(内置/自定义/fork)
    ├──► 构建系统提示词
    ├──► 创建 worktree(如需要)
    │
    ├──► runAgent() ──► 初始化 MCP/技能/hooks
    │       │
    │       └──► query() 循环
    │               │
    │               ├──► 流式接收消息
    │               ├──► 记录 sidechain transcript
    │               └──► yield 消息给父代理
    │
    ├──► finalizeAgentTool() ──► 统计结果
    └──► 清理 worktree(如无变更)
```

#### 3.2.2 异步代理执行流程
```
AgentTool.call()
    │
    ├──► registerAsyncAgent() ──► 注册后台任务
    ├──► runWithAgentContext() ──► 设置代理上下文
    │
    └──► runAsyncAgentLifecycle() (fire-and-forget)
            │
            ├──► runAgent() 循环执行
            ├──► 进度更新(updateAsyncAgentProgress)
            ├──► 完成时 enqueueAgentNotification
            └──► 清理资源
```

#### 3.2.3 Fork 子代理特殊流程
```
AgentTool.call() with isForkPath
    │
    ├──► 检查递归 fork 防护
    ├──► 使用 FORK_AGENT 定义
    ├──► buildForkedMessages()
    │       ├──► 克隆父代理完整 assistant message
    │       ├──► 为每个 tool_use 创建 placeholder tool_result
    │       └──► 追加子代理指令文本
    │
    ├──► 继承父代理 systemPrompt (cache-identical)
    ├──► 继承父代理 tools (useExactTools: true)
    └──► 强制异步执行(forceAsync)
```

### 3.3 关键数据结构

#### 3.3.1 AgentDefinition (代理定义)
```typescript
type BaseAgentDefinition = {
  agentType: string;             // 代理类型标识
  whenToUse: string;             // 使用时机描述
  tools?: string[];              // 允许的工具列表
  disallowedTools?: string[];    // 禁止的工具列表
  model?: string;                // 模型选择
  permissionMode?: PermissionMode;  // 权限模式
  maxTurns?: number;             // 最大轮数限制
  memory?: AgentMemoryScope;     // 记忆作用域
  background?: boolean;          // 是否后台运行
  isolation?: 'worktree' | 'remote';  // 隔离模式
  hooks?: HooksSettings;         // 生命周期 hooks
  mcpServers?: AgentMcpServerSpec[];  // MCP 服务器
  omitClaudeMd?: boolean;        // 是否省略 CLAUDE.md
  getSystemPrompt: () => string; // 系统提示词生成
}
```

#### 3.3.2 AgentToolResult (执行结果)
```typescript
type AgentToolResult = {
  agentId: string;
  agentType?: string;
  content: TextBlock[];          // 文本内容
  totalToolUseCount: number;     // 工具使用次数
  totalDurationMs: number;       // 执行耗时
  totalTokens: number;           // Token 消耗
  usage: UsageStats;             // 详细用量统计
}
```

### 3.4 工具过滤机制

```typescript
// 所有代理禁止的工具
ALL_AGENT_DISALLOWED_TOOLS = new Set([
  'Task', 'Agent',              // 禁止嵌套代理(特殊情况除外)
  'Brief',                      // 禁止 Brief 模式
  'Tungsten',                   // 禁止 Tungsten
])

// 自定义代理额外禁止的工具
CUSTOM_AGENT_DISALLOWED_TOOLS = new Set([
  'ExitPlanMode',               // 自定义代理不能退出计划模式
  'ScheduleCron',               // 禁止定时任务
  'RemoteTrigger',              // 禁止远程触发
])

// 异步代理允许的工具(白名单)
ASYNC_AGENT_ALLOWED_TOOLS = new Set([
  'Bash', 'Read', 'Glob', 'Grep',  // 基础工具
  'FileWrite', 'FileEdit',         // 文件操作
  'WebSearch', 'WebFetch',         // Web 工具
  // ... 等
])
```

### 3.5 权限控制

#### 3.5.1 代理级别的权限模式
- **bubble**: 权限提示冒泡到父终端
- **dontAsk**: 自动批准工具调用
- **plan**: 需要计划审批
- **acceptEdits**: 自动接受编辑操作

#### 3.5.2 工具选择过滤
```typescript
// Agent(x,y) 语法支持限制子代理可使用的代理类型
Agent(agent_type="worker, researcher")
// 解析为 allowedAgentTypes = ['worker', 'researcher']
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件结构
```
src/tools/AgentTool/
├── AgentTool.tsx           # 主工具实现(1400+行)
├── UI.tsx                  # UI 渲染组件(870+行)
├── runAgent.ts             # 代理执行引擎(970+行)
├── agentToolUtils.ts       # 工具函数(690+行)
├── loadAgentsDir.ts        # 代理加载(750+行)
├── prompt.ts               # 提示词生成(290+行)
├── resumeAgent.ts          # 代理恢复(265+行)
├── forkSubagent.ts         # Fork 子代理(210+行)
├── builtInAgents.ts        # 内置代理注册(72行)
├── constants.ts            # 常量定义(12行)
├── agentColorManager.ts    # 代理颜色管理(66行)
├── agentDisplay.ts         # 显示工具(104行)
├── agentMemory.ts          # 记忆管理(177行)
├── agentMemorySnapshot.ts  # 记忆快照(197行)
└── built-in/               # 内置代理定义
    ├── generalPurposeAgent.ts
    ├── exploreAgent.ts
    ├── planAgent.ts
    ├── claudeCodeGuideAgent.ts
    ├── statuslineSetup.ts
    └── verificationAgent.ts
```

### 4.2 关键调用链

#### 4.2.1 代理创建调用链
```
AgentTool.call() [AgentTool.tsx:239]
    ├──► spawnTeammate() [spawnMultiAgent.ts:72] (如果是 teammate 模式)
    ├──► runAgent() [runAgent.ts:248] (同步模式)
    └──► runAsyncAgentLifecycle() [agentToolUtils.ts:508] (异步模式)
```

#### 4.2.2 代理加载调用链
```
getAgentDefinitionsWithOverrides() [loadAgentsDir.ts:296]
    ├──► getBuiltInAgents() [builtInAgents.ts:22]
    ├──► loadPluginAgents() [loadPluginAgents.ts]
    ├──► loadMarkdownFilesForSubdir() [markdownConfigLoader.ts]
    └──► parseAgentFromMarkdown() [loadAgentsDir.ts:541]
```

#### 4.2.3 工具过滤调用链
```
filterToolsForAgent() [agentToolUtils.ts:70]
    ├──► ALL_AGENT_DISALLOWED_TOOLS 检查
    ├──► CUSTOM_AGENT_DISALLOWED_TOOLS 检查
    └──► ASYNC_AGENT_ALLOWED_TOOLS 检查(异步模式)

resolveAgentTools() [agentToolUtils.ts:122]
    ├──► filterToolsForAgent() 预过滤
    ├──► 解析 tools 通配符('*')
    └──► 解析 Agent(x,y) 语法
```

### 4.3 状态管理

#### 4.3.1 本地代理任务状态 (LocalAgentTask)
```typescript
// src/tasks/LocalAgentTask/LocalAgentTask.tsx
interface LocalAgentTaskState {
  type: 'local_agent';
  agentId: string;
  status: 'running' | 'completed' | 'killed' | 'failed';
  isBackgrounded: boolean;
  retain: boolean;              // UI 是否持有此任务
  messages?: Message[];         // 消息记录
  progress?: AgentProgress;     // 进度统计
  pendingMessages: string[];    // SendMessage 队列
}
```

#### 4.3.2 代理注册
```typescript
// 注册异步代理
registerAsyncAgent() [LocalAgentTask.tsx]
    └──► 创建任务状态 ──► AppState.tasks[taskId]

// 注册前台代理(可后台化)
registerAgentForeground() [LocalAgentTask.tsx]
    └──► 支持 autoBackgroundMs 自动后台化
```

---

## 5. 依赖与外部交互

### 5.1 核心依赖模块

| 模块 | 用途 | 关键交互点 |
|------|------|-----------|
| `src/Tool.ts` | 工具基类定义 | ToolUseContext, ToolDef |
| `src/tools.ts` | 工具池组装 | assembleToolPool() |
| `src/query.ts` | API 查询循环 | query() 驱动代理执行 |
| `src/tasks/LocalAgentTask/` | 任务状态管理 | 注册/更新/完成任务 |
| `src/utils/sessionStorage.ts` | 会话持久化 | 代理元数据、transcript |
| `src/utils/worktree.ts` | Git worktree 管理 | createAgentWorktree() |
| `src/services/mcp/` | MCP 服务器 | 代理特定 MCP 初始化 |

### 5.2 外部系统集成

#### 5.2.1 MCP 服务器
```typescript
// initializeAgentMcpServers() [runAgent.ts:95]
// 支持两种配置方式:
// 1. 引用现有服务器: mcpServers: ["slack", "github"]
// 2. 内联定义: mcpServers: [{ "my-server": { command: "..." } }]
```

#### 5.2.2 Git Worktree 隔离
```typescript
// createAgentWorktree() [worktree.ts]
// 1. 创建临时 worktree
// 2. 代理在隔离目录执行
// 3. 完成后检测变更
// 4. 无变更则清理，有变更则保留并返回路径
```

#### 5.2.3 Tmux/iTerm2 多代理
```typescript
// spawnTeammate() [spawnMultiAgent.ts]
// - TmuxBackend: tmux split-window/kill-pane
// - ITermBackend: it2 cmd (iTerm2 原生集成)
// - InProcessBackend: 同进程 AsyncLocalStorage
```

### 5.3 配置与环境变量

| 环境变量 | 作用 |
|---------|------|
| `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS` | 禁用后台任务 |
| `CLAUDE_AUTO_BACKGROUND_TASKS` | 启用自动后台化(120s) |
| `CLAUDE_CODE_COORDINATOR_MODE` | 协调器模式(影响代理行为) |
| `CLAUDE_CODE_SIMPLE` | 简单模式(仅内置代理) |
| `CLAUDE_AGENT_SDK_DISABLE_BUILTIN_AGENTS` | SDK 模式禁用内置代理 |
| `CLAUDE_CODE_REMOTE_MEMORY_DIR` | 远程记忆目录 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 递归 Fork 风险
- **风险**: Fork 子代理理论上可以无限递归创建子代理
- **防护**: `isInForkChild()` 检测历史消息中的 fork 标记
- **代码**: `forkSubagent.ts:78-89`

#### 6.1.2 资源泄漏风险
- **风险**: 后台代理异常退出时资源未清理
- **防护**: `runAsyncAgentLifecycle()` 的 finally 块清理
- **注意**: MCP 服务器清理是异步的，可能失败

#### 6.1.3 权限提升风险
- **风险**: 子代理可能继承父代理的敏感权限
- **防护**: 
  - 工具白名单过滤
  - 权限模式隔离(bubble/dontAsk/plan)
  - `shouldAvoidPermissionPrompts` 标志

#### 6.1.4 Prompt Cache 失效
- **风险**: Fork 子代理的 cache-identical 假设可能被破坏
- **场景**: GrowthBook 配置在父代理启动后变化
- **缓解**: 使用 `toolUseContext.renderedSystemPrompt` 缓存父代理的系统提示词

### 6.2 边界条件

#### 6.2.1 并发限制
- 无显式并发限制，但受限于:
  - API 速率限制
  - 系统资源(内存、文件描述符)
  - Tmux/iTerm2 面板数量限制

#### 6.2.2 消息大小限制
- `maxResultSizeChars: 100_000` (AgentTool 定义)
- 超大结果会被截断

#### 6.2.3 嵌套深度
- 无显式深度限制
- 但异步子代理的 `setAppState` 是 no-op，防止状态混乱

### 6.3 改进建议

#### 6.3.1 架构层面
1. **代理生命周期可视化**: 当前代理状态分散在多个地方(AppState.tasks, teamFile, sidechain)，建议统一查询接口
2. **资源配额管理**: 添加代理级别的 token/时间/工具使用配额
3. **代理间通信**: 当前仅支持 SendMessage 单向通信，建议添加请求-响应模式

#### 6.3.2 代码层面
1. **类型安全**: `InternalOutput` 类型使用复杂，建议简化输出类型层级
2. **错误处理**: 部分异步错误仅记录日志，建议更严格的错误传播
3. **测试覆盖**: Fork 子代理和 Worktree 隔离的测试覆盖不足

#### 6.3.3 性能优化
1. **Prompt Cache**: 探索更多 cache sharing 机会(如相似代理间)
2. **Transcript 存储**: 高频写入可能影响性能，考虑批量写入
3. **工具过滤**: 每次调用都重新过滤工具，可缓存结果

#### 6.3.4 安全加固
1. **沙箱隔离**: Worktree 隔离可进一步增强(如只读挂载)
2. **网络隔离**: 子代理的网络访问控制
3. **审计日志**: 代理操作的完整审计追踪

---

## 附录: 关键常量

```typescript
// constants.ts
AGENT_TOOL_NAME = 'Agent'           // 工具名称
LEGACY_AGENT_TOOL_NAME = 'Task'     // 旧名称(兼容)
VERIFICATION_AGENT_TYPE = 'verification'

// 一次性内置代理(不显示 agentId/SendMessage 提示)
ONE_SHOT_BUILTIN_AGENT_TYPES = new Set(['Explore', 'Plan'])

// 进度显示阈值
PROGRESS_THRESHOLD_MS = 2000        // 2秒后显示后台提示

// 自动后台化时间
AUTO_BACKGROUND_MS = 120_000        // 2分钟
```

---

*文档生成时间: 2026-04-01*
*研究范围: src/tools/AgentTool/ 及其直接依赖*
