# src/tools 目录深度研究文档

> 研究范围：Claude Code CLI 工具系统核心实现
> 研究时间：2026-04-01
> 执行器：kimi (k2p5)

---

## 一、场景与职责

### 1.1 整体定位

`src/tools` 目录是 Claude Code CLI 的**工具系统核心**，负责实现所有可供 AI Agent 调用的工具。这些工具是 Claude 与外部环境（文件系统、Shell、网络、子代理等）交互的唯一通道，构成了整个系统的"手脚"。

### 1.2 核心职责

| 职责领域 | 说明 |
|---------|------|
| **工具定义与注册** | 定义每个工具的输入/输出 Schema、权限模型、渲染逻辑 |
| **工具执行** | 实际执行工具调用，处理进度反馈、错误处理、结果格式化 |
| **权限控制** | 集成权限系统，支持 allow/deny/ask 三种决策模式 |
| **UI 渲染** | 提供工具使用消息、结果、进度、错误等的 React/Ink 渲染 |
| **子代理管理** | AgentTool 支持同步/异步子代理的创建、执行、生命周期管理 |
| **MCP 集成** | 支持 Model Context Protocol 工具的动态加载与调用 |

### 1.3 使用场景

1. **文件操作**：读取、编辑、创建文件（FileReadTool, FileEditTool, FileWriteTool）
2. **代码搜索**：使用 ripgrep 进行内容搜索（GrepTool）
3. **文件查找**：使用 glob 模式匹配文件（GlobTool）
4. **Shell 执行**：执行 Bash/PowerShell 命令（BashTool, PowerShellTool）
5. **子代理委派**：将任务委派给专门的子代理（AgentTool）
6. **网络请求**：获取网页内容（WebFetchTool, WebSearchTool）
7. **任务管理**：创建、更新、跟踪任务（TaskCreateTool, TaskUpdateTool 等）
8. **计划模式**：进入/退出计划模式（EnterPlanModeTool, ExitPlanModeV2Tool）

---

## 二、功能点目的

### 2.1 工具类型分类

```
src/tools/
├── 文件操作类
│   ├── FileReadTool/          # 读取文件、图片、PDF、Notebook
│   ├── FileEditTool/          # 基于字符串替换的文件编辑
│   ├── FileWriteTool/         # 文件创建/覆盖
│   └── NotebookEditTool/      # Jupyter Notebook 编辑
├── 搜索类
│   ├── GlobTool/              # 文件名模式匹配
│   └── GrepTool/              # 内容搜索（基于 ripgrep）
├── Shell 类
│   ├── BashTool/              # Bash 命令执行
│   └── PowerShellTool/        # PowerShell 命令执行
├── 代理类
│   └── AgentTool/             # 子代理创建与管理
├── 网络类
│   ├── WebFetchTool/          # URL 内容获取
│   └── WebSearchTool/         # 网络搜索
├── 任务类
│   ├── TaskCreateTool/        # 创建任务
│   ├── TaskUpdateTool/        # 更新任务
│   ├── TaskGetTool/           # 获取任务详情
│   ├── TaskListTool/          # 列出任务
│   ├── TaskStopTool/          # 停止任务
│   └── TaskOutputTool/        # 获取任务输出
├── 计划模式类
│   ├── EnterPlanModeTool/     # 进入计划模式
│   ├── ExitPlanModeTool/      # 退出计划模式
│   ├── EnterWorktreeTool/     # 进入 Git worktree
│   └── ExitWorktreeTool/      # 退出 Git worktree
├── MCP 类
│   ├── MCPTool/               # MCP 工具调用
│   ├── ListMcpResourcesTool/  # 列出 MCP 资源
│   └── ReadMcpResourceTool/   # 读取 MCP 资源
├── 其他
│   ├── TodoWriteTool/         # 待办事项写入
│   ├── AskUserQuestionTool/   # 向用户提问
│   ├── SkillTool/             # 技能执行
│   ├── ConfigTool/            # 配置管理
│   ├── LSPTool/               # LSP 集成
│   ├── BriefTool/             # 会话摘要
│   └── ToolSearchTool/        # 工具搜索（延迟加载）
└── shared/                    # 共享工具逻辑
    ├── gitOperationTracking.ts # Git 操作追踪
    └── spawnMultiAgent.ts      # 多代理创建
```

### 2.2 核心功能点详解

#### 2.2.1 工具基础架构（Tool.ts）

**目的**：定义工具的标准接口和通用行为

**关键设计**：
- `Tool<Input, Output, Progress>` 泛型接口：类型安全的工具定义
- `buildTool()` 工厂函数：提供合理的默认值，简化工具定义
- 工具别名支持：支持工具重命名后的向后兼容
- 延迟加载 Schema：使用 `lazySchema` 避免启动时加载所有 Schema

#### 2.2.2 工具注册与发现（tools.ts）

**目的**：管理所有可用工具的注册、过滤和组装

**关键功能**：
- `getAllBaseTools()`：获取所有基础工具（受 feature flag 控制）
- `getTools()`：根据权限上下文过滤工具
- `assembleToolPool()`：组合内置工具和 MCP 工具
- 支持工具预设（Tool Presets）：如 `--tools=default`

#### 2.2.3 文件操作工具

**FileReadTool**：
- 支持文本、图片、PDF、Jupyter Notebook
- 自动处理大文件（分页读取）
- 文件内容去重（避免重复读取相同内容）
- 图片自动压缩和尺寸调整
- PDF 页面提取为图片

**FileEditTool**：
- 基于字符串替换的编辑（old_string → new_string）
- 支持 `replace_all` 批量替换
- 文件修改时间戳检查（防止脏写）
- 必须先读取再编辑的安全约束
- 自动生成 diff patch

**FileWriteTool**：
- 文件创建和覆盖
- 自动创建父目录
- 编码和换行符检测与保留

#### 2.2.4 Shell 执行工具（BashTool）

**核心功能**：
- 命令执行超时控制
- 后台任务支持（`run_in_background`）
- 自动后台化（长时间运行的命令）
- 沙箱模式支持（隔离执行）
- 进度流式反馈
- 大输出自动持久化到磁盘

**安全特性**：
- 破坏性命令警告（rm, git reset 等）
- 只读模式验证
- 路径验证（防止访问工作目录外文件）
- sed 编辑命令解析与验证

#### 2.2.5 搜索工具

**GrepTool**：
- 基于 ripgrep 的高性能搜索
- 支持多种输出模式：content、files_with_matches、count
- 支持上下文行（-B/-A/-C）
- 分页支持（head_limit/offset）
- 自动排除 VCS 目录

**GlobTool**：
- 文件名模式匹配
- 结果数量限制（默认 100）
- 与工作目录相对路径转换

#### 2.2.6 子代理工具（AgentTool）

**核心功能**：
- 同步/异步子代理创建
- 内置代理类型（general-purpose、explore、plan、verification 等）
- 自定义代理定义加载（从 `.claude/agents/`）
- Worktree 隔离（Git 工作树隔离）
- 远程代理（CCR 环境）
- 代理间消息传递（SendMessageTool）

**生命周期管理**：
- 前台任务注册（可转为后台）
- 进度跟踪与通知
- 自动摘要生成
- 工作目录清理

#### 2.2.7 MCP 工具集成

**MCPTool**：
- 动态 MCP 工具创建（在 `mcpClient.ts` 中覆盖实际实现）
- 支持多种传输类型：stdio、sse、http、ws
- 权限透传（passthrough）模式

---

## 三、具体技术实现

### 3.1 工具定义模式

每个工具遵循统一模式：

```typescript
// 1. Schema 定义（延迟加载）
const inputSchema = lazySchema(() => z.strictObject({
  param: z.string().describe('参数说明'),
}));

const outputSchema = lazySchema(() => z.object({
  result: z.string(),
}));

// 2. 工具构建
export const XxxTool = buildTool({
  name: 'tool_name',
  searchHint: '工具搜索关键词',
  maxResultSizeChars: 100_000,  // 结果大小限制
  strict: true,  // 严格模式
  
  // Schema
  get inputSchema() { return inputSchema(); },
  get outputSchema() { return outputSchema(); },
  
  // 元数据
  async description() { return '工具描述'; },
  async prompt() { return '详细 Prompt 说明'; },
  userFacingName() { return '显示名称'; },
  
  // 行为控制
  isConcurrencySafe() { return true; },  // 是否可并发
  isReadOnly() { return true; },         // 是否只读
  isDestructive() { return false; },     // 是否破坏性操作
  
  // 权限
  async checkPermissions(input, context) {
    return { behavior: 'allow', updatedInput: input };
  },
  
  // 输入验证
  async validateInput(input) {
    return { result: true };
  },
  
  // 执行
  async call(input, context, canUseTool, parentMessage, onProgress) {
    // 执行逻辑
    return { data: result };
  },
  
  // 结果映射到 API 格式
  mapToolResultToToolResultBlockParam(result, toolUseID) {
    return { tool_use_id: toolUseID, type: 'tool_result', content: result };
  },
  
  // UI 渲染（可选）
  renderToolUseMessage(input, options) { return <Component />; },
  renderToolResultMessage(result, progress, options) { return <Component />; },
} satisfies ToolDef<InputSchema, Output>);
```

### 3.2 权限系统集成

权限检查流程：

```
tool.checkPermissions()
  → 检查 permissionContext
    → alwaysAllowRules 匹配 → allow
    → alwaysDenyRules 匹配 → deny
    → alwaysAskRules 匹配 → ask
  → 工具特定权限逻辑
  → 返回 PermissionResult
```

权限决策类型：
- `allow`：允许执行
- `deny`：拒绝执行
- `ask`：询问用户
- `passthrough`：透传给其他系统（如 MCP）

### 3.3 工具执行流程（toolExecution.ts）

```
runToolUse()
  → findToolByName()           # 查找工具
  → validateInput()            # Zod Schema 验证
  → tool.validateInput?.()     # 工具特定验证
  → runPreToolUseHooks()       # 前置 Hook 执行
  → resolvePermissionDecision() # 权限决策
  → tool.call()                # 实际执行
  → runPostToolUseHooks()      # 后置 Hook 执行
  → mapToolResultToToolResultBlockParam()  # 结果格式化
```

### 3.4 Bash 工具执行架构

BashTool 使用异步生成器实现流式输出：

```typescript
async function* runShellCommand({ input, abortController, ... }): AsyncGenerator<Progress, ExecResult> {
  // 1. 启动命令
  const shellCommand = await exec(command, signal, 'bash', options);
  
  // 2. 流式消费输出
  while (!done) {
    const progress = await waitForProgress();
    yield progress;  // 向 UI 发送进度
  }
  
  // 3. 返回最终结果
  return result;
}
```

### 3.5 子代理执行架构

AgentTool 支持多种执行模式：

**同步模式**：
```
call()
  → runAgent()                 # 创建 Agent 执行器
  → agentIterator.next()       # 迭代获取消息
  → onProgress()               # 发送进度
  → finalizeAgentTool()        # 完成处理
```

**异步模式**：
```
call()
  → registerAsyncAgent()       # 注册后台任务
  → runAsyncAgentLifecycle()   # 启动生命周期
  → return async_launched      # 立即返回
```

**Fork 模式**（实验性）：
```
call()
  → buildForkedMessages()      # 构建 Fork 消息
  → runAgent({ useExactTools: true })  # 使用父代理的精确工具集
  → 共享 Prompt Cache
```

### 3.6 关键数据结构

#### ToolUseContext
工具执行上下文，包含：
- `options`：工具配置（commands、tools、model 等）
- `abortController`：取消信号
- `readFileState`：文件读取状态缓存
- `getAppState/setAppState`：应用状态访问
- `messages`：当前会话消息
- `toolDecisions`：工具决策记录

#### ToolResult<T>
工具执行结果：
```typescript
type ToolResult<T> = {
  data: T;                                    // 实际结果数据
  newMessages?: Message[];                    // 附加消息
  contextModifier?: (ctx) => ctx;             // 上下文修改器
  mcpMeta?: { _meta?, structuredContent? };   // MCP 元数据
};
```

#### PermissionResult
权限决策结果：
```typescript
type PermissionResult = {
  behavior: 'allow' | 'deny' | 'ask' | 'passthrough';
  updatedInput?: Input;           // 更新后的输入
  message?: string;               // 决策说明
  decisionReason?: {              // 决策原因
    type: 'rule' | 'hook' | 'mode' | ...;
    rule?: PermissionRule;
    hookName?: string;
  };
};
```

---

## 四、关键代码路径与文件引用

### 4.1 核心类型定义

| 文件 | 说明 |
|------|------|
| `src/Tool.ts` | Tool 类型定义、buildTool 工厂函数 |
| `src/types/tools.ts` | 工具进度类型定义 |
| `src/types/permissions.ts` | 权限相关类型 |

### 4.2 工具注册与发现

| 文件 | 说明 |
|------|------|
| `src/tools.ts` | 工具注册、过滤、组装 |
| `src/constants/tools.ts` | 工具名称常量、工具白名单/黑名单 |

### 4.3 工具执行引擎

| 文件 | 说明 |
|------|------|
| `src/services/tools/toolExecution.ts` | 工具执行主逻辑 |
| `src/services/tools/toolHooks.ts` | 工具 Hook 系统 |
| `src/services/tools/toolOrchestration.ts` | 工具编排 |
| `src/services/tools/StreamingToolExecutor.ts` | 流式执行器 |

### 4.4 权限系统

| 文件 | 说明 |
|------|------|
| `src/utils/permissions/permissions.ts` | 权限检查核心 |
| `src/utils/permissions/filesystem.ts` | 文件系统权限 |
| `src/utils/permissions/PermissionResult.ts` | 权限结果类型 |
| `src/hooks/toolPermission/` | 权限 Hook 处理 |

### 4.5 各工具实现

| 文件 | 说明 |
|------|------|
| `src/tools/BashTool/BashTool.tsx` | Bash 工具实现 |
| `src/tools/FileReadTool/FileReadTool.ts` | 文件读取实现 |
| `src/tools/FileEditTool/FileEditTool.ts` | 文件编辑实现 |
| `src/tools/GrepTool/GrepTool.ts` | 搜索工具实现 |
| `src/tools/GlobTool/GlobTool.ts` | Glob 工具实现 |
| `src/tools/AgentTool/AgentTool.tsx` | 子代理工具实现 |
| `src/tools/AgentTool/runAgent.ts` | 代理运行逻辑 |
| `src/tools/WebFetchTool/WebFetchTool.ts` | 网页获取实现 |

### 4.6 共享工具逻辑

| 文件 | 说明 |
|------|------|
| `src/tools/shared/gitOperationTracking.ts` | Git 操作追踪 |
| `src/tools/shared/spawnMultiAgent.ts` | 多代理创建 |
| `src/tools/utils.ts` | 工具通用工具函数 |

### 4.7 UI 渲染

每个工具目录下通常包含：
- `UI.tsx`：工具使用消息、结果、进度渲染
- `prompt.ts`：工具 Prompt 和描述

---

## 五、依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 |
|------|------|
| `zod/v4` | Schema 定义与验证 |
| `@anthropic-ai/sdk` | Anthropic API 类型 |
| `ripgrep` | GrepTool 底层实现 |
| `fs/promises` | 文件系统操作 |
| `bun:bundle` | Feature flag（编译时剔除） |

### 5.2 内部依赖

```
tools/
├── 依赖 services/
│   ├── api/           # API 调用
│   ├── mcp/           # MCP 客户端
│   ├── lsp/           # LSP 管理器
│   ├── analytics/     # 分析日志
│   └── tools/         # 工具执行服务
├── 依赖 utils/
│   ├── permissions/   # 权限系统
│   ├── bash/          # Bash 解析
│   ├── hooks/         # Hook 系统
│   └── ...
├── 依赖 types/
│   └── message.ts     # 消息类型
└── 依赖 state/
    └── AppState.ts    # 应用状态
```

### 5.3 调用方

| 调用方 | 用途 |
|--------|------|
| `QueryEngine.ts` | LLM 查询引擎，触发工具调用 |
| `src/bridge/` | IDE 桥接，转发工具请求 |
| `src/commands/` | 斜杠命令，可能触发工具 |
| `AgentTool` | 子代理递归调用工具 |
| `MCPTool` | MCP 工具代理调用 |

### 5.4 被调用方

| 被调用方 | 用途 |
|----------|------|
| `src/utils/Shell.ts` | BashTool 执行 Shell 命令 |
| `src/utils/ripgrep.ts` | GrepTool 调用 ripgrep |
| `src/utils/glob.ts` | GlobTool 执行 glob 匹配 |
| `src/services/mcp/client.ts` | MCP 工具调用 |
| `src/services/lsp/manager.ts` | LSP 文件变更通知 |

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全风险

| 风险 | 说明 | 缓解措施 |
|------|------|----------|
| 命令注入 | BashTool 执行用户提供的命令 | 沙箱模式、破坏性命令警告、只读模式 |
| 路径遍历 | 文件工具可能访问工作目录外文件 | 路径验证、权限规则 |
| 敏感信息泄露 | 工具输出可能包含密钥 | 自动分类器检测、用户确认 |
| UNC 路径泄露 | Windows UNC 路径可能触发 NTLM 认证 | 跳过 UNC 路径的文件系统操作 |

#### 6.1.2 性能风险

| 风险 | 说明 | 缓解措施 |
|------|------|----------|
| 大文件读取 | 读取超大文件导致内存溢出 | 文件大小限制、分页读取 |
| 无限输出 | `/dev/zero` 等设备文件 | 设备路径黑名单 |
| 工具结果过大 | 工具输出超过上下文限制 | 结果持久化到磁盘 |
| 并发执行 | 大量并发工具调用 | 并发安全标记、队列控制 |

#### 6.1.3 可靠性风险

| 风险 | 说明 | 缓解措施 |
|------|------|----------|
| 脏写 | 文件在读取后被修改 | 时间戳检查、内容比对 |
| 重复编辑 | 相同编辑多次应用 | 输入等价性检查 |
| 子代理失控 | 子代理无限循环或挂起 | 超时控制、取消信号 |
| MCP 服务不可用 | MCP 服务器连接失败 | 连接状态检查、优雅降级 |

### 6.2 边界条件

#### 6.2.1 文件操作边界

- **最大文件大小**：FileEditTool 限制 1GB
- **最大 Token 数**：FileReadTool 可配置（默认 40K tokens）
- **行号偏移**：支持 offset/limit 分页
- **编码支持**：UTF-8、UTF-16LE，自动检测

#### 6.2.2 Shell 执行边界

- **超时**：默认 30 秒，可配置到 10 分钟
- **输出限制**：大输出自动持久化（>30KB）
- **后台任务**：支持显式和自动后台化
- **沙箱**：可选的隔离执行环境

#### 6.2.3 搜索边界

- **结果限制**：GlobTool 默认 100 文件
- **行数限制**：GrepTool content 模式默认 250 行
- **上下文行**：支持 -B/-A/-C 上下文

### 6.3 改进建议

#### 6.3.1 架构层面

1. **工具版本管理**
   - 当前：工具 Schema 变更可能导致兼容性问题
   - 建议：引入工具版本号，支持多版本共存

2. **工具依赖图**
   - 当前：工具间依赖关系隐式（如 FileEditTool 依赖 FileReadTool 先执行）
   - 建议：显式声明工具依赖，自动排序执行

3. **结果缓存**
   - 当前：FileReadTool 有简单的内容去重
   - 建议：通用工具结果缓存，避免重复执行相同调用

#### 6.3.2 安全层面

1. **更细粒度的权限**
   - 当前：工具级权限控制
   - 建议：参数级权限（如 BashTool 可限制特定命令）

2. **审计日志**
   - 当前：分析事件日志
   - 建议：完整的工具调用审计日志，支持回溯

3. **敏感数据检测**
   - 当前：基本的密钥检测
   - 建议：集成更完善的 secret scanning

#### 6.3.3 性能层面

1. **并行执行优化**
   - 当前：标记 `isConcurrencySafe` 的工具可并行
   - 建议：智能依赖分析，自动确定可并行任务

2. **增量更新**
   - 当前：文件编辑是全量替换
   - 建议：支持增量补丁，减少内存占用

3. **流式结果**
   - 当前：部分工具支持进度流式
   - 建议：统一流式结果接口，支持所有长耗时工具

#### 6.3.4 可观测性

1. **工具使用分析**
   - 当前：基础的分析事件
   - 建议：工具成功率、延迟分布、错误分类统计

2. **调试支持**
   - 当前：日志和错误消息
   - 建议：工具调用链追踪、性能剖析

---

## 七、附录

### 7.1 工具名称常量速查

```typescript
// 文件操作
const FILE_READ_TOOL_NAME = 'Read'
const FILE_EDIT_TOOL_NAME = 'Edit'
const FILE_WRITE_TOOL_NAME = 'Write'
const NOTEBOOK_EDIT_TOOL_NAME = 'NotebookEdit'

// Shell
const BASH_TOOL_NAME = 'Bash'
const POWERSHELL_TOOL_NAME = 'PowerShell'

// 搜索
const GLOB_TOOL_NAME = 'Glob'
const GREP_TOOL_NAME = 'Grep'

// 网络
const WEB_FETCH_TOOL_NAME = 'WebFetch'
const WEB_SEARCH_TOOL_NAME = 'WebSearch'

// 代理
const AGENT_TOOL_NAME = 'Agent'

// 任务
const TASK_CREATE_TOOL_NAME = 'TaskCreate'
const TASK_UPDATE_TOOL_NAME = 'TaskUpdate'
const TASK_STOP_TOOL_NAME = 'TaskStop'

// 计划模式
const ENTER_PLAN_MODE_TOOL_NAME = 'EnterPlanMode'
const EXIT_PLAN_MODE_V2_TOOL_NAME = 'ExitPlanModeV2'
```

### 7.2 Feature Flag 控制

| Flag | 控制的功能 |
|------|-----------|
| `PROACTIVE` / `KAIROS` | SleepTool、自动后台化 |
| `AGENT_TRIGGERS` | Cron 工具（创建/删除/列表） |
| `AGENT_TRIGGERS_REMOTE` | RemoteTriggerTool |
| `MONITOR_TOOL` | MonitorTool |
| `COORDINATOR_MODE` | 协调器模式 |
| `WORKFLOW_SCRIPTS` | WorkflowTool |
| `CONTEXT_COLLAPSE` | CtxInspectTool |
| `WEB_BROWSER_TOOL` | WebBrowserTool |
| `HISTORY_SNIP` | SnipTool |

### 7.3 工具白名单/黑名单

```typescript
// 所有代理都不允许使用的工具
ALL_AGENT_DISALLOWED_TOOLS = [
  'TaskOutput', 'ExitPlanModeV2', 'EnterPlanMode',
  'Agent', 'AskUserQuestion', 'TaskStop', 'Workflow'
]

// 异步代理允许使用的工具
ASYNC_AGENT_ALLOWED_TOOLS = [
  'Read', 'WebSearch', 'TodoWrite', 'Grep', 'WebFetch',
  'Glob', 'Bash', 'Edit', 'Write', 'NotebookEdit',
  'Skill', 'SyntheticOutput', 'ToolSearch'
]

// 协调器模式允许的工具
COORDINATOR_MODE_ALLOWED_TOOLS = [
  'Agent', 'TaskStop', 'SendMessage', 'SyntheticOutput'
]
```

---

*文档结束*
