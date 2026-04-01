# Claude Code `src/` 目录深度研究文档

## 1. 场景与职责

### 1.1 项目定位

Claude Code 是 Anthropic 推出的 AI 驱动 CLI 开发工具，允许用户通过自然语言与 Claude 交互，执行软件工程任务如代码编辑、命令执行、代码库搜索和工作流协调。本项目是一个 TypeScript 源码快照，用于教育和防御性安全研究。

### 1.2 核心场景

| 场景 | 描述 |
|------|------|
| **交互式开发** | 通过 REPL 界面与 AI 对话，执行文件操作、代码搜索、Shell 命令 |
| **Agent 编排** | 支持多 Agent 协作（Agent Swarms），子 Agent 可并行执行任务 |
| **IDE 集成** | 通过 Bridge 系统与 VS Code、JetBrains 等 IDE 双向通信 |
| **远程会话** | 支持远程控制模式（remote-control/bridge），Web 端查看会话 |
| **MCP 扩展** | 支持 Model Context Protocol，连接外部 MCP 服务器 |
| **插件系统** | 可加载内置和第三方插件扩展功能 |
| **技能系统** | 可复用的工作流定义，通过 SkillTool 执行 |

### 1.3 目录职责概览

```
src/
├── main.tsx              # CLI 入口，Commander.js 解析 + React/Ink 渲染初始化
├── commands.ts           # 斜杠命令注册中心
├── tools.ts              # 工具注册中心
├── Tool.ts               # 工具类型定义和核心接口
├── QueryEngine.ts        # LLM 查询引擎（~46K 行）
├── context.ts            # 系统/用户上下文收集
├── Task.ts               # 任务类型定义
├── query.ts              # 查询执行流程
├── commands/             # ~50 个斜杠命令实现
├── tools/                # ~40 个 Agent 工具实现
├── components/           # ~140 个 Ink UI 组件
├── hooks/                # React Hooks（权限、工具使用等）
├── services/             # 外部服务集成（API、MCP、LSP、OAuth 等）
├── state/                # 应用状态管理
├── bridge/               # IDE 和远程控制桥接
├── types/                # TypeScript 类型定义
├── utils/                # 工具函数（~290 个文件）
└── entrypoints/          # 初始化逻辑和 SDK 类型
```

---

## 2. 功能点目的

### 2.1 核心功能模块

#### 2.1.1 工具系统 (Tool System)

工具是 Claude Code 可执行操作的原子单元，每个工具定义了：
- **输入 Schema**: Zod 验证的 JSON Schema
- **权限模型**: 允许/拒绝/询问决策逻辑
- **执行逻辑**: 实际的操作实现

**核心工具分类**:

| 类别 | 工具 | 用途 |
|------|------|------|
| **文件操作** | FileReadTool, FileWriteTool, FileEditTool, GlobTool, GrepTool | 文件读写、搜索 |
| **Shell 执行** | BashTool, PowerShellTool | 命令行执行 |
| **Agent 管理** | AgentTool, TeamCreateTool, TeamDeleteTool, SendMessageTool | 子 Agent 生命周期 |
| **任务管理** | TaskCreateTool, TaskUpdateTool, TaskListTool, TaskStopTool | 后台任务 |
| **MCP 集成** | MCPTool, ListMcpResourcesTool, ReadMcpResourceTool | 外部 MCP 服务器 |
| **开发工作流** | EnterPlanModeTool, ExitPlanModeTool, TodoWriteTool | 规划模式 |
| **网络** | WebFetchTool, WebSearchTool | 网络请求 |
| **代码智能** | LSPTool | 语言服务器协议 |

#### 2.1.2 命令系统 (Command System)

用户通过 `/` 前缀调用的斜杠命令，分为三类：

1. **PromptCommand**: 生成提示内容发送给模型
2. **LocalCommand**: 本地 JavaScript 执行
3. **LocalJSXCommand**: 本地执行并渲染 React/Ink UI

**关键命令**:
- `/commit`: Git 提交
- `/review`: 代码审查
- `/compact`: 上下文压缩
- `/mcp`: MCP 服务器管理
- `/config`: 设置管理
- `/doctor`: 环境诊断
- `/memory`: 持久化内存
- `/skills`: 技能管理
- `/tasks`: 任务管理

#### 2.1.3 查询引擎 (QueryEngine)

核心 LLM 交互组件，职责包括：
- 流式响应处理
- 工具调用循环
- Thinking 模式支持
- 重试逻辑
- Token 计数和成本跟踪

#### 2.1.4 权限系统 (Permission System)

多层次的权限控制：

| 权限模式 | 描述 |
|----------|------|
| `default` | 默认模式，根据规则决定 |
| `auto` | 自动模式（TRANSCRIPT_CLASSIFIER 特性）|
| `plan` | 规划模式，需要用户批准 |
| `bypassPermissions` | 绕过权限检查 |
| `acceptEdits` | 自动接受编辑操作 |

**权限决策流程**:
1. 检查权限模式
2. 匹配 alwaysAllow/alwaysDeny/alwaysAsk 规则
3. 执行权限钩子（Hooks）
4. 分类器自动审批（Bash Classifier）
5. 用户交互式确认

#### 2.1.5 Bridge 系统 (IDE/远程控制)

双向通信层连接 IDE 扩展和 Claude Code CLI：

| 组件 | 职责 |
|------|------|
| `bridgeMain.ts` | Bridge 主循环 |
| `bridgeMessaging.ts` | 消息协议 |
| `bridgePermissionCallbacks.ts` | 权限回调 |
| `replBridge.ts` | REPL 会话桥接 |
| `jwtUtils.ts` | JWT 认证 |
| `sessionRunner.ts` | 会话执行管理 |

#### 2.1.6 MCP 系统集成

Model Context Protocol 客户端实现：

**传输类型**:
- `stdio`: 标准输入输出
- `sse`: Server-Sent Events
- `http`: HTTP 请求
- `ws`: WebSocket
- `sse-ide`/`ws-ide`: IDE 扩展专用

**连接状态**:
- `connected`: 已连接
- `failed`: 连接失败
- `needs-auth`: 需要认证
- `pending`: 连接中
- `disabled`: 已禁用

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 启动流程 (main.tsx)

```typescript
// 1. 并行预取优化（启动性能关键）
startMdmRawRead()        // MDM 设置读取
startKeychainPrefetch()  // 钥匙串预取

// 2. 配置初始化
applyConfigEnvironmentVariables()
initializeGrowthBook()

// 3. 命令解析 (Commander.js)
// 4. 状态恢复/新建
// 5. REPL 启动或单次查询执行
```

**启动优化策略**:
- 并行预取 MDM 设置、钥匙串、API 预连接
- 延迟加载重模块（OpenTelemetry、gRPC、分析）
- 特性标志死代码消除（`bun:bundle` feature）

#### 3.1.2 查询执行流程 (query.ts)

```typescript
// 1. 构建查询配置
buildQueryConfig()

// 2. 消息预处理
normalizeMessagesForAPI()
prependUserContext()
appendSystemContext()

// 3. API 调用流
stream = await claudeAPI.createMessageStream(params)

// 4. 流处理循环
for await (const event of stream) {
  // 处理文本增量
  // 处理工具调用
  // 处理停止原因
}

// 5. 工具执行
runTools() -> StreamingToolExecutor

// 6. 钩子执行
executePostSamplingHooks()
executeStopFailureHooks()
```

#### 3.1.3 工具执行流程

```typescript
// 1. 权限检查
permissionResult = await checkPermission(tool, input)

// 2. 权限决策分支
if (permissionResult.behavior === 'allow') {
  // 直接执行
} else if (permissionResult.behavior === 'ask') {
  // 显示权限对话框，等待用户
} else if (permissionResult.behavior === 'deny') {
  // 返回拒绝消息
}

// 3. 工具执行
result = await tool.execute(input, toolUseContext)

// 4. 结果处理
// - 存储工具结果
// - 触发钩子
// - 更新状态
```

#### 3.1.4 Agent 创建流程

```typescript
// 1. Agent 定义加载
loadAgentsDir() -> AgentDefinition[]

// 2. Agent 类型选择
// - 内置 Agent（claudeCodeGuide, explore, plan 等）
// - 自定义 Agent（用户定义）

// 3. 上下文创建
createSubagentContext() -> ToolUseContext

// 4. 执行模式选择
// - 同步：直接执行，阻塞等待结果
// - 异步：创建任务，后台运行
// - 进程中队友：特殊任务类型

// 5. QueryEngine 实例化
new QueryEngine(config)

// 6. 执行循环
engine.submitMessage(message) -> AsyncGenerator<Message>
```

### 3.2 关键数据结构

#### 3.2.1 AppState (应用状态)

```typescript
type AppState = DeepImmutable<{
  settings: SettingsJson           // 用户设置
  verbose: boolean                 // 详细模式
  mainLoopModel: ModelSetting      // 主循环模型
  toolPermissionContext: ToolPermissionContext  // 权限上下文
  tasks: { [taskId: string]: TaskState }  // 任务状态
  mcp: {
    clients: MCPServerConnection[] // MCP 客户端
    tools: Tool[]                  // MCP 提供的工具
    commands: Command[]            // MCP 提供的命令
    resources: Record<string, ServerResource[]>
  }
  plugins: {
    enabled: LoadedPlugin[]
    disabled: LoadedPlugin[]
    commands: Command[]
    errors: PluginError[]
  }
  // ... 其他状态
}>
```

#### 3.2.2 Tool 接口

```typescript
type Tool = {
  name: string                     // 工具名称
  description: string              // 工具描述
  inputJSONSchema: object          // 输入 JSON Schema
  isReadOnly: boolean              // 是否只读
  isEnabled: () => boolean         // 是否启用
  needsPermissions: boolean        // 是否需要权限
  permissions: (input, context) => PermissionResult
  execute: (input, context) => Promise<ToolResult>
  // 可选方法
  inputsEquivalent?: (a, b) => boolean
  renderToolUseMessage?: (input) => string
  renderToolResultMessage?: (result) => ReactNode
}
```

#### 3.2.3 Message 类型

```typescript
type Message =
  | UserMessage           // 用户消息
  | AssistantMessage      // 助手消息
  | SystemMessage         // 系统消息
  | ToolUseSummaryMessage // 工具使用摘要
  | CompactBoundaryMessage // 压缩边界
  | TombstoneMessage      // 墓碑消息（已删除）
  | AttachmentMessage     // 附件消息
  | ProgressMessage       // 进度消息

// 核心字段
interface BaseMessage {
  uuid: string
  type: string
  content: ContentBlockParam[]
  createdAt: number
  isMeta?: boolean
}
```

#### 3.2.4 TaskState 类型

```typescript
type TaskState =
  | LocalShellTaskState      // 本地 Shell 任务
  | LocalAgentTaskState      // 本地 Agent 任务
  | RemoteAgentTaskState     // 远程 Agent 任务
  | InProcessTeammateTaskState // 进程中队友
  | LocalWorkflowTaskState   // 本地工作流
  | MonitorMcpTaskState      // MCP 监控
  | DreamTaskState           // Dream 任务

type TaskStatus = 'pending' | 'running' | 'completed' | 'failed' | 'killed'
```

### 3.3 协议与接口

#### 3.3.1 MCP 协议集成

**配置 Schema**:
```typescript
McpServerConfig =
  | McpStdioServerConfig      // { command, args, env }
  | McpSSEServerConfig        // { url, headers, oauth }
  | McpHTTPServerConfig       // { url, headers }
  | McpWebSocketServerConfig  // { url, headers }
  | McpSdkServerConfig        // { name }
```

**工具调用流程**:
1. MCP 服务器发现（`client.listTools()`）
2. 工具名称规范化（处理命名冲突）
3. 调用转发（`client.callTool()`）
4. 结果转换和返回

#### 3.3.2 Bridge 通信协议

**消息类型**:
```typescript
BridgeMessage =
  | { type: 'prompt'; text: string }
  | { type: 'tool_use'; toolName: string; input: object }
  | { type: 'tool_result'; result: object }
  | { type: 'permission_request'; ... }
  | { type: 'status_update'; ... }
```

**会话管理**:
- 心跳机制（heartbeat）
- JWT 认证刷新
- 会话超时处理
- 工作目录隔离（worktree）

#### 3.3.3 权限决策协议

```typescript
PermissionResult =
  | { behavior: 'allow'; updatedInput?: object; ... }
  | { behavior: 'deny'; message: string; decisionReason: ... }
  | { behavior: 'ask'; message: string; suggestions?: ... }
  | { behavior: 'passthrough'; ... }

PermissionDecisionReason =
  | { type: 'rule'; rule: PermissionRule }
  | { type: 'mode'; mode: PermissionMode }
  | { type: 'hook'; hookName: string; ... }
  | { type: 'classifier'; classifier: string; reason: string }
  | { type: 'safetyCheck'; reason: string; classifierApprovable: boolean }
```

### 3.4 命令与配置

#### 3.4.1 特性标志 (Feature Flags)

使用 `bun:bundle` 实现构建时死代码消除：

```typescript
const feature = (name: string) => boolean  // 编译时内联

// 使用示例
const SleepTool = feature('PROACTIVE') 
  ? require('./SleepTool.js').SleepTool 
  : null
```

**主要特性标志**:
- `PROACTIVE`: 主动模式
- `KAIROS`: 助手模式
- `BRIDGE_MODE`: 桥接模式
- `DAEMON`: 守护进程
- `VOICE_MODE`: 语音模式
- `AGENT_TRIGGERS`: Agent 触发器
- `COORDINATOR_MODE`: 协调器模式
- `TRANSCRIPT_CLASSIFIER`: 自动模式分类器

#### 3.4.2 设置系统

**设置来源优先级**（从高到低）：
1. CLI 参数 (`--permission-mode`)
2. 环境变量
3. 本地设置 (`.claude/settings.json`)
4. 项目设置 (`CLAUDE.md`)
5. 用户设置 (`~/.claude/settings.json`)
6. 托管设置（MDM）
7. 默认值

---

## 4. 关键代码路径与文件引用

### 4.1 启动入口

| 文件 | 职责 | 关键函数 |
|------|------|----------|
| `src/entrypoints/cli.tsx` | CLI 快速路径入口 | `main()` |
| `src/main.tsx` | 完整 CLI 初始化 | 命令解析、状态初始化 |
| `src/entrypoints/init.ts` | 初始化逻辑 | `init()`, `initializeTelemetryAfterTrust()` |

### 4.2 核心引擎

| 文件 | 职责 | 关键类/函数 |
|------|------|-------------|
| `src/QueryEngine.ts` | LLM 查询生命周期管理 | `QueryEngine` 类 |
| `src/query.ts` | 查询执行流程 | `query()` 生成器函数 |
| `src/services/api/claude.ts` | Anthropic API 客户端 | `createMessageStream()` |
| `src/services/tools/StreamingToolExecutor.ts` | 流式工具执行 | `StreamingToolExecutor` |
| `src/services/tools/toolOrchestration.ts` | 工具编排 | `runTools()` |

### 4.3 工具实现

| 文件 | 工具 | 关键函数 |
|------|------|----------|
| `src/tools/AgentTool/AgentTool.ts` | Agent 工具 | `execute()`, `runAgent()` |
| `src/tools/BashTool/BashTool.ts` | Bash 工具 | `execute()`, 权限检查 |
| `src/tools/FileReadTool/FileReadTool.ts` | 文件读取 | `execute()`, 图像处理 |
| `src/tools/FileEditTool/FileEditTool.ts` | 文件编辑 | `execute()`, diff 生成 |
| `src/tools/MCPTool/MCPTool.ts` | MCP 工具 | `execute()`, 服务器调用 |
| `src/tools/SkillTool/SkillTool.ts` | 技能工具 | `execute()`, 技能加载 |

### 4.4 权限系统

| 文件 | 职责 | 关键函数 |
|------|------|----------|
| `src/hooks/toolPermission/PermissionContext.ts` | 权限上下文创建 | `createPermissionContext()` |
| `src/hooks/toolPermission/handlers/interactiveHandler.ts` | 交互式权限处理 | 用户对话框 |
| `src/utils/permissions/permissions.ts` | 权限检查逻辑 | `checkPermission()` |
| `src/utils/permissions/PermissionResult.ts` | 权限结果类型 | 决策类型定义 |
| `src/types/permissions.ts` | 权限类型定义 | 类型、常量 |

### 4.5 状态管理

| 文件 | 职责 | 关键类/函数 |
|------|------|-------------|
| `src/state/AppStateStore.ts` | 应用状态定义 | `AppState`, `getDefaultAppState()` |
| `src/state/store.ts` | 状态存储 | `createStore()` |
| `src/state/onChangeAppState.ts` | 状态变更监听 | `onChangeAppState()` |

### 4.6 Bridge 系统

| 文件 | 职责 | 关键函数 |
|------|------|----------|
| `src/bridge/bridgeMain.ts` | Bridge 主循环 | `runBridgeLoop()` |
| `src/bridge/replBridge.ts` | REPL Bridge | `initReplBridge()` |
| `src/bridge/bridgeApi.ts` | Bridge API 客户端 | `createBridgeApiClient()` |
| `src/bridge/sessionRunner.ts` | 会话运行器 | `createSessionSpawner()` |

### 4.7 MCP 系统

| 文件 | 职责 | 关键函数 |
|------|------|----------|
| `src/services/mcp/client.ts` | MCP 客户端管理 | `connectMCPServer()` |
| `src/services/mcp/types.ts` | MCP 类型定义 | 配置 Schema |
| `src/services/mcp/config.ts` | MCP 配置解析 | `parseMcpConfig()` |

### 4.8 任务系统

| 文件 | 职责 | 关键函数 |
|------|------|----------|
| `src/Task.ts` | 任务类型定义 | `generateTaskId()`, `createTaskStateBase()` |
| `src/tasks/types.ts` | 任务状态联合类型 | `TaskState` |
| `src/tasks/LocalMainSessionTask.ts` | 本地主会话任务 | 任务执行逻辑 |

---

## 5. 依赖与外部交互

### 5.1 核心依赖

| 类别 | 依赖 | 用途 |
|------|------|------|
| **运行时** | Bun | JavaScript 运行时 |
| **UI** | React + Ink | 终端 UI 渲染 |
| **CLI** | Commander.js | 命令行解析 |
| **API** | @anthropic-ai/sdk | Anthropic API 客户端 |
| **协议** | @modelcontextprotocol/sdk | MCP 协议实现 |
| **验证** | Zod v4 | Schema 验证 |
| **搜索** | ripgrep | 代码搜索 |

### 5.2 外部服务

| 服务 | 用途 | 相关文件 |
|------|------|----------|
| **Anthropic API** | LLM 推理 | `src/services/api/claude.ts` |
| **Claude.ai OAuth** | 用户认证 | `src/services/oauth/` |
| **GrowthBook** | 特性标志 | `src/services/analytics/growthbook.js` |
| **MCP Servers** | 外部工具扩展 | `src/services/mcp/` |
| **LSP Servers** | 代码智能 | `src/services/lsp/` |

### 5.3 内部模块依赖图

```
main.tsx
├── commands.ts (命令注册)
├── tools.ts (工具注册)
├── QueryEngine.ts (查询引擎)
├── context.ts (上下文)
├── state/ (状态管理)
├── bridge/ (IDE/远程)
├── services/
│   ├── api/ (API 客户端)
│   ├── mcp/ (MCP 集成)
│   ├── lsp/ (LSP 集成)
│   └── analytics/ (分析)
├── hooks/ (React Hooks)
├── components/ (UI 组件)
└── utils/ (工具函数)
```

### 5.4 循环依赖处理

项目使用以下策略处理循环依赖：
1. **类型提取**: 将类型定义移到 `src/types/` 目录
2. **延迟加载**: 使用 `require()` 动态导入
3. **接口分离**: 定义最小接口而非完整类型

示例：
```typescript
// 延迟加载打破循环依赖
const getTeamCreateTool = () =>
  require('./TeamCreateTool/TeamCreateTool.js').TeamCreateTool
```

---

## 6. 风险、边界与改进建议

### 6.1 潜在风险

#### 6.1.1 安全风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| **Shell 注入** | BashTool 执行用户提供的命令 | 权限系统、命令语义分析、沙箱模式 |
| **路径遍历** | 文件操作可能访问敏感路径 | 工作目录验证、权限规则 |
| **敏感文件泄露** | 可能读取 `.env`, `.ssh` 等 | 敏感文件检测、分类器审批 |
| **MCP 服务器安全** | 外部 MCP 服务器可能恶意 | 服务器签名验证、权限隔离 |

#### 6.1.2 稳定性风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| **无限循环** | Agent 可能陷入工具调用循环 | 最大轮数限制、Token 预算 |
| **内存泄漏** | 长会话消息积累 | 自动压缩（compact）、历史裁剪（snip）|
| **API 限流** | 高频调用触发限流 | 重试逻辑、指数退避 |
| **状态不一致** | 并发修改 AppState | 不可变更新模式 |

#### 6.1.3 性能风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| **启动慢** | 大量模块初始化 | 并行预取、延迟加载 |
| **大文件处理** | 读取大文件阻塞 | 流式处理、大小限制 |
| **Token 溢出** | 上下文超过模型限制 | 自动压缩、Token 估算 |

### 6.2 边界条件

#### 6.2.1 工具使用边界

```typescript
// 最大工具调用次数
MAX_TOOL_CALLS_PER_TURN = 200

// Token 预算限制
DEFAULT_MAX_TOKENS = 8192
CAPPED_DEFAULT_MAX_TOKENS = 4096
ESCALATED_MAX_TOKENS = 20000

// 文件操作限制
MAX_FILE_SIZE = 10MB  // 图像文件
MAX_STATUS_CHARS = 2000  // Git 状态
```

#### 6.2.2 Agent 边界

```typescript
// Agent 禁止使用的工具
ALL_AGENT_DISALLOWED_TOOLS = [
  TASK_OUTPUT_TOOL_NAME,      // 防止递归
  EXIT_PLAN_MODE_V2_TOOL_NAME, // 主线程抽象
  ENTER_PLAN_MODE_TOOL_NAME,
  ASK_USER_QUESTION_TOOL_NAME, // 需要 UI
  TASK_STOP_TOOL_NAME,         // 需要主线程状态
]

// 异步 Agent 允许的工具（受限集）
ASYNC_AGENT_ALLOWED_TOOLS = [
  FILE_READ_TOOL_NAME,
  WEB_SEARCH_TOOL_NAME,
  BASH_TOOL_NAME,
  // ... 等
]
```

#### 6.2.3 权限边界

```typescript
// 权限模式转换限制
// - bypassPermissions 需要显式用户确认
// - auto 模式需要 TRANSCRIPT_CLASSIFIER 特性
// - plan 模式会保存原始模式以便恢复

// 分类器可审批的安全检查
classifierApprovable: boolean  // 敏感文件路径可审批
// Windows 路径绕过、跨机器桥接消息不可审批
```

### 6.3 改进建议

#### 6.3.1 架构层面

1. **模块化拆分**
   - `QueryEngine.ts` (~46K 行) 过于庞大，可按功能拆分为：
     - 流处理模块
     - 工具调用编排模块
     - 上下文管理模块
     - 重试/错误处理模块

2. **状态管理优化**
   - 当前 AppState 包含过多字段
   - 建议按域拆分：权限状态、任务状态、MCP 状态、插件状态

3. **测试覆盖**
   - 核心流程（query.ts, QueryEngine.ts）需要更多单元测试
   - 权限决策逻辑需要边界条件测试

#### 6.3.2 性能优化

1. **启动时间**
   - 进一步优化模块加载顺序
   - 考虑使用 Bun 的预编译功能

2. **内存使用**
   - 大文件处理使用流式传输
   - 消息历史按需加载

3. **API 效率**
   - 批量工具调用减少往返
   - 智能提示缓存策略

#### 6.3.3 安全加固

1. **沙箱增强**
   - 默认启用沙箱模式
   - 更细粒度的文件系统隔离

2. **审计日志**
   - 完整的工具调用审计
   - 权限决策追踪

3. **MCP 安全**
   - MCP 服务器行为监控
   - 异常检测和自动断开

#### 6.3.4 可维护性

1. **文档完善**
   - 核心流程的架构文档
   - 工具开发指南

2. **类型安全**
   - 减少 `any` 使用
   - 完善边缘情况类型

3. **错误处理**
   - 统一错误码体系
   - 用户友好的错误消息

---

## 7. 附录

### 7.1 文件规模统计

| 类别 | 数量 |
|------|------|
| TypeScript 文件 | ~1,884 |
| JavaScript 文件 | ~18 |
| 工具实现 | ~40 |
| 命令实现 | ~50 |
| UI 组件 | ~140 |
| 工具函数 | ~290 |

### 7.2 关键常量

```typescript
// 文件路径
CLAUDE_CONFIG_DIR = ~/.claude
CLAUDE_SETTINGS_FILE = ~/.claude/settings.json
CLAUDE_MEMORY_DIR = ~/.claude/memory

// 会话存储
SESSION_LOGS_DIR = ~/.claude/logs
TASK_OUTPUT_DIR = ~/.claude/task_outputs

// 超时设置
DEFAULT_TIMEOUT_MS = 60000
BRIDGE_SESSION_TIMEOUT_MS = 3600000
```

### 7.3 术语表

| 术语 | 解释 |
|------|------|
| **Agent** | AI 代理，可执行工具调用的独立工作单元 |
| **MCP** | Model Context Protocol，模型上下文协议 |
| **LSP** | Language Server Protocol，语言服务器协议 |
| **Bridge** | 连接 IDE 和 CLI 的通信桥 |
| **Compact** | 上下文压缩，减少 Token 使用 |
| **Snip** | 历史裁剪，删除旧消息 |
| **Hook** | 事件钩子，允许外部代码介入 |
| **Skill** | 可复用的工作流定义 |
| **Teammate** | 进程中 Agent，与主 Agent 并行工作 |
| **Worktree** | Git 工作树，用于 Agent 隔离 |

---

*文档生成时间: 2026-03-31*
*研究范围: src/ 目录下的 TypeScript/JavaScript 源码*
