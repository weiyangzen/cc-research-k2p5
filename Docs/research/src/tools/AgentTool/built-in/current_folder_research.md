# 研究文档：src/tools/AgentTool/built-in

## 1. 场景与职责

### 1.1 模块定位

`src/tools/AgentTool/built-in` 目录包含 Claude Code 的内置子代理（Subagent）定义。这些内置代理是 AgentTool 的核心组成部分，用于将复杂任务委托给专门的子代理处理，实现任务并行化、专业化分工和上下文隔离。

### 1.2 核心职责

- **任务专业化**：每个内置代理针对特定场景优化（探索代码库、制定计划、验证实现等）
- **上下文管理**：支持只读探索、工作区隔离、远程执行等多种上下文模式
- **工具权限控制**：通过允许/禁止工具列表精确控制代理能力范围
- **生命周期管理**：支持同步/异步执行、后台运行、任务恢复等模式

### 1.3 使用场景

| 场景 | 适用代理 | 说明 |
|------|---------|------|
| 代码库探索 | Explore | 快速搜索文件、理解代码结构 |
| 架构规划 | Plan | 制定实现方案、识别关键文件 |
| 通用研究 | general-purpose | 复杂多步骤任务、代码搜索 |
| 实现验证 | verification | 验证代码修改正确性 |
| Claude Code 使用帮助 | claude-code-guide | 回答产品相关问题 |
| 状态栏配置 | statusline-setup | 配置自定义状态栏 |

---

## 2. 功能点目的

### 2.1 内置代理类型

#### 2.1.1 Explore Agent (`exploreAgent.ts`)

**目的**：提供快速、只读的代码库探索能力

**关键特性**：
- **只读模式**：明确禁止文件修改操作（Write、Edit、NotebookEdit）
- **最小查询限制**：`EXPLORE_AGENT_MIN_QUERIES = 3`，确保充分探索
- **模型选择**：外部用户使用 `haiku`（速度快），Ant 内部用户继承主代理模型
- **CLAUDE.md 省略**：`omitClaudeMd: true`，节省 token（每周节省 5-15 Gtok）

**工具集**：
```typescript
disallowedTools: [AGENT_TOOL_NAME, EXIT_PLAN_MODE_TOOL_NAME, FILE_EDIT_TOOL_NAME, 
                  FILE_WRITE_TOOL_NAME, NOTEBOOK_EDIT_TOOL_NAME]
```

#### 2.1.2 Plan Agent (`planAgent.ts`)

**目的**：作为软件架构师，设计实现方案

**关键特性**：
- **只读规划**：禁止实际文件修改，专注于分析和设计
- **结构化输出**：要求输出关键文件列表（3-5 个）
- **继承 Explore 工具集**：`tools: EXPLORE_AGENT.tools`
- **模型继承**：使用 `model: 'inherit'` 保持与父代理一致

**输出格式要求**：
```
### Critical Files for Implementation
- path/to/file1.ts
- path/to/file2.ts
- path/to/file3.ts
```

#### 2.1.3 General-Purpose Agent (`generalPurposeAgent.ts`)

**目的**：通用型代理，处理复杂研究和多步骤任务

**关键特性**：
- **完整工具访问**：`tools: ['*']`，允许所有工具
- **默认模型**：使用 `getDefaultSubagentModel()` 动态确定
- **共享前缀**：所有代理通用的系统提示前缀

**系统提示结构**：
```typescript
const SHARED_PREFIX = `You are an agent for Claude Code...`
const SHARED_GUIDELINES = `Your strengths: ... Guidelines: ...`
```

#### 2.1.4 Verification Agent (`verificationAgent.ts`)

**目的**：验证实现工作的正确性，主动发现问题

**关键特性**：
- **对抗性测试**：不仅确认功能正常，还要尝试破坏实现
- **红色标识**：`color: 'red'` 表示验证的严肃性
- **后台运行**：`background: true`，不阻塞主流程
- **严格输出格式**：要求 `VERDICT: PASS/FAIL/PARTIAL`

**验证策略**：
- 前端变更：启动开发服务器 → 浏览器自动化测试 → 资源检查
- 后端/API：curl 端点 → 验证响应形状 → 错误处理测试
- CLI/脚本：代表性输入测试 → 边界条件 → 帮助输出验证
- Bug 修复：复现原 bug → 验证修复 → 回归测试

#### 2.1.5 Claude Code Guide Agent (`claudeCodeGuideAgent.ts`)

**目的**：帮助用户理解和使用 Claude Code、Claude Agent SDK 和 Claude API

**关键特性**：
- **三领域专业知识**：Claude Code CLI、Agent SDK、Claude API
- **动态文档获取**：通过 `WEB_FETCH_TOOL_NAME` 获取官方文档
- **上下文感知**：注入用户的自定义技能、代理、MCP 服务器配置
- **权限模式**：`permissionMode: 'dontAsk'`，无需用户确认

**文档源**：
- Claude Code 文档：`https://code.claude.com/docs/en/claude_code_docs_map.md`
- Agent SDK/API 文档：`https://platform.claude.com/llms.txt`

#### 2.1.6 Statusline Setup Agent (`statuslineSetup.ts`)

**目的**：配置用户的 Claude Code 状态栏

**关键特性**：
- **PS1 转换**：从 shell 配置文件提取 PS1 并转换为状态栏命令
- **转义序列映射**：`\u` → `$(whoami)`, `\h` → `$(hostname -s)` 等
- **JSON 输入处理**：接收详细的会话信息 JSON
- **模型指定**：使用 `sonnet` 模型处理配置任务

### 2.2 功能开关控制

内置代理的可用性由 `builtInAgents.ts` 中的功能开关控制：

```typescript
export function areExplorePlanAgentsEnabled(): boolean {
  if (feature('BUILTIN_EXPLORE_PLAN_AGENTS')) {
    return getFeatureValue_CACHED_MAY_BE_STALE('tengu_amber_stoat', true)
  }
  return false
}
```

**代理启用条件**：
| 代理 | 启用条件 |
|------|---------|
| GENERAL_PURPOSE_AGENT | 始终启用 |
| STATUSLINE_SETUP_AGENT | 始终启用 |
| EXPLORE_AGENT | `areExplorePlanAgentsEnabled()` |
| PLAN_AGENT | `areExplorePlanAgentsEnabled()` |
| CLAUDE_CODE_GUIDE_AGENT | 非 SDK 入口点 |
| VERIFICATION_AGENT | `feature('VERIFICATION_AGENT')` && GrowthBook flag |

---

## 3. 具体技术实现

### 3.1 数据结构

#### 3.1.1 BuiltInAgentDefinition 类型

```typescript
export type BuiltInAgentDefinition = BaseAgentDefinition & {
  source: 'built-in'
  baseDir: 'built-in'
  callback?: () => void
  getSystemPrompt: (params: {
    toolUseContext: Pick<ToolUseContext, 'options'>
  }) => string
}
```

#### 3.1.2 代理定义核心字段

| 字段 | 类型 | 说明 |
|------|------|------|
| `agentType` | string | 代理类型标识符 |
| `whenToUse` | string | 使用场景描述（用于 Agent 工具提示） |
| `tools` | string[] | 允许的工具列表，`['*']` 表示全部 |
| `disallowedTools` | string[] | 明确禁止的工具 |
| `model` | string | 模型选择：'sonnet' \| 'opus' \| 'haiku' \| 'inherit' |
| `permissionMode` | PermissionMode | 权限模式：'dontAsk' \| 'acceptEdits' \| 'plan' \| 'bubble' |
| `omitClaudeMd` | boolean | 是否省略 CLAUDE.md 上下文（节省 token） |
| `background` | boolean | 是否强制后台运行 |
| `color` | AgentColorName | UI 显示颜色 |

### 3.2 关键流程

#### 3.2.1 代理选择流程（AgentTool.tsx）

```
1. 解析输入参数（description, prompt, subagent_type, model, run_in_background）
2. 检查多代理团队参数（name, team_name）
3. 解析 effectiveType：
   - subagent_type 显式设置 → 使用该类型
   - subagent_type 省略且 fork 启用 → undefined（fork 路径）
   - subagent_type 省略且 fork 禁用 → 'general-purpose'
4. 根据 effectiveType 选择代理定义
5. 检查 MCP 服务器要求
6. 解析模型（getAgentModel）
7. 决定执行模式（同步/异步/后台）
8. 调用 runAgent 执行
```

#### 3.2.2 工具解析流程（agentToolUtils.ts）

```typescript
export function resolveAgentTools(
  agentDefinition: Pick<AgentDefinition, 'tools' | 'disallowedTools' | 'source' | 'permissionMode'>,
  availableTools: Tools,
  isAsync = false,
  isMainThread = false
): ResolvedAgentTools
```

**流程**：
1. 根据代理类型（内置/自定义）和异步状态过滤可用工具
2. 应用 `disallowedTools` 黑名单
3. 解析 `tools` 字段（支持 `['*']` 通配符）
4. 处理 Agent 工具的 `allowedAgentTypes` 元数据
5. 返回解析后的工具列表和元数据

#### 3.2.3 代理执行流程（runAgent.ts）

```
1. 生成/复用 agentId
2. 设置 transcript 子目录（如有）
3. 注册 Perfetto 追踪
4. 处理上下文消息（forkContextMessages）
5. 获取/构建系统提示（getAgentSystemPrompt）
6. 初始化代理特定的 MCP 服务器
7. 预加载技能（skills）
8. 构建 ToolUseContext
9. 记录初始消息到 sidechain transcript
10. 执行 query 循环
11. 清理资源（MCP、hooks、缓存、任务等）
```

### 3.3 协议与命令

#### 3.3.1 Fork 子代理协议（forkSubagent.ts）

**Fork 代理定义**：
```typescript
export const FORK_AGENT = {
  agentType: FORK_SUBAGENT_TYPE,  // 'fork'
  tools: ['*'],
  maxTurns: 200,
  model: 'inherit',
  permissionMode: 'bubble',  // 权限提示冒泡到父终端
  source: 'built-in',
  baseDir: 'built-in',
  getSystemPrompt: () => '',  // 使用父代理的系统提示
}
```

**Fork 消息构建**（`buildForkedMessages`）：
1. 克隆完整的父 assistant 消息（保留所有 tool_use 块）
2. 为每个 tool_use 构建占位符 tool_result
3. 追加 per-child 指令文本块
4. 结果：`[assistant(all_tool_uses), user(placeholder_results..., directive)]`

**防递归机制**（`isInForkChild`）：
- 检查消息历史是否包含 `<FORK_BOILERPLATE_TAG>`
- Fork 子代理保留 Agent 工具但拒绝 fork 尝试

#### 3.3.2 系统提示构建协议

**动态系统提示**（BuiltInAgentDefinition）：
```typescript
getSystemPrompt({ toolUseContext }): string
```

**Claude Code Guide Agent 的动态构建**：
1. 基础提示（getClaudeCodeGuideBasePrompt）
2. 反馈指南（getFeedbackGuideline - 3P 服务检测）
3. 上下文段（自定义技能、自定义代理、MCP 服务器、插件命令、用户设置）

### 3.4 关键常量

```typescript
// constants.ts
export const AGENT_TOOL_NAME = 'Agent'
export const LEGACY_AGENT_TOOL_NAME = 'Task'  // 向后兼容
export const VERIFICATION_AGENT_TYPE = 'verification'

// 一次性内置代理（不通过 SendMessage 继续）
export const ONE_SHOT_BUILTIN_AGENT_TYPES = new Set(['Explore', 'Plan'])
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件关系图

```
src/tools/AgentTool/
├── built-in/                    # 内置代理定义
│   ├── claudeCodeGuideAgent.ts  # Claude Code 使用指南代理
│   ├── exploreAgent.ts          # 代码探索代理
│   ├── generalPurposeAgent.ts   # 通用代理
│   ├── planAgent.ts             # 架构规划代理
│   ├── statuslineSetup.ts       # 状态栏配置代理
│   └── verificationAgent.ts     # 验证代理
├── builtInAgents.ts             # 内置代理注册和开关控制
├── constants.ts                 # 常量定义
├── forkSubagent.ts              # Fork 子代理实现
├── loadAgentsDir.ts             # 代理定义类型和加载逻辑
├── runAgent.ts                  # 代理执行引擎
├── agentToolUtils.ts            # 代理工具解析和生命周期
├── AgentTool.tsx                # Agent 工具主实现
├── prompt.ts                    # Agent 工具提示生成
└── UI.tsx                       # UI 渲染组件
```

### 4.2 关键代码路径

#### 4.2.1 代理加载路径

```
getBuiltInAgents() [builtInAgents.ts]
  ├── GENERAL_PURPOSE_AGENT [generalPurposeAgent.ts]
  ├── STATUSLINE_SETUP_AGENT [statuslineSetup.ts]
  ├── EXPLORE_AGENT [exploreAgent.ts] (条件启用)
  ├── PLAN_AGENT [planAgent.ts] (条件启用)
  ├── CLAUDE_CODE_GUIDE_AGENT [claudeCodeGuideAgent.ts] (非 SDK)
  └── VERIFICATION_AGENT [verificationAgent.ts] (feature flag)
```

#### 4.2.2 代理执行路径

```
AgentTool.call() [AgentTool.tsx:239]
  ├── 解析参数和选择代理
  ├── runAgent() [runAgent.ts:248]
  │   ├── initializeAgentMcpServers() [runAgent.ts:95]
  │   ├── getAgentSystemPrompt() [runAgent.ts:906]
  │   │   └── agentDefinition.getSystemPrompt({ toolUseContext })
  │   ├── createSubagentContext() [utils/forkedAgent.ts]
  │   └── query() [query.ts] - 主推理循环
  └── runAsyncAgentLifecycle() [agentToolUtils.ts:508] (异步)
```

#### 4.2.3 工具解析路径

```
resolveAgentTools() [agentToolUtils.ts:122]
  ├── filterToolsForAgent() [agentToolUtils.ts:70]
  │   ├── ALL_AGENT_DISALLOWED_TOOLS [constants/tools.ts:36]
  │   ├── CUSTOM_AGENT_DISALLOWED_TOOLS [constants/tools.ts:48]
  │   └── ASYNC_AGENT_ALLOWED_TOOLS [constants/tools.ts:55]
  └── permissionRuleValueFromString() [utils/permissions/permissionRuleParser.ts]
```

### 4.3 重要引用点

| 引用方 | 被引用 | 用途 |
|--------|--------|------|
| `builtInAgents.ts` | 所有内置代理 | 注册代理到系统 |
| `AgentTool.tsx` | `GENERAL_PURPOSE_AGENT` | 默认代理回退 |
| `resumeAgent.ts` | `GENERAL_PURPOSE_AGENT`, `FORK_AGENT` | 恢复代理时类型解析 |
| `constants/prompts.ts` | `EXPLORE_AGENT`, `areExplorePlanAgentsEnabled()` | 系统提示中的代理引用 |
| `UI.tsx` | `GENERAL_PURPOSE_AGENT` | UI 默认处理 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

#### 5.1.1 核心模块

| 模块 | 用途 |
|------|------|
| `src/Tool.ts` | Tool 类型定义、toolMatchesName |
| `src/tools.ts` | assembleToolPool |
| `src/query.ts` | 主推理循环 |
| `src/state/AppState.ts` | 应用状态管理 |
| `src/constants/tools.ts` | 工具名称常量、禁止工具列表 |

#### 5.1.2 工具集成

```typescript
// 被内置代理引用的工具
import { BASH_TOOL_NAME } from 'src/tools/BashTool/toolName.js'
import { FILE_READ_TOOL_NAME } from 'src/tools/FileReadTool/prompt.js'
import { FILE_EDIT_TOOL_NAME } from 'src/tools/FileEditTool/constants.js'
import { FILE_WRITE_TOOL_NAME } from 'src/tools/FileWriteTool/prompt.js'
import { GLOB_TOOL_NAME } from 'src/tools/GlobTool/prompt.js'
import { GREP_TOOL_NAME } from 'src/tools/GrepTool/prompt.js'
import { WEB_FETCH_TOOL_NAME } from 'src/tools/WebFetchTool/prompt.js'
import { WEB_SEARCH_TOOL_NAME } from 'src/tools/WebSearchTool/prompt.js'
import { SEND_MESSAGE_TOOL_NAME } from 'src/tools/SendMessageTool/constants.js'
```

#### 5.1.3 工具函数

| 工具函数 | 来源 | 用途 |
|---------|------|------|
| `hasEmbeddedSearchTools()` | `src/utils/embeddedTools.js` | 检测 Ant 原生构建 |
| `isUsing3PServices()` | `src/utils/auth.js` | 检测第三方服务 |
| `getSettings_DEPRECATED()` | `src/utils/settings/settings.js` | 获取用户设置 |
| `getAgentModel()` | `src/utils/model/agent.js` | 解析代理模型 |

### 5.2 外部交互

#### 5.2.1 MCP 服务器

内置代理可通过 `mcpServers` 字段指定所需的 MCP 服务器：

```typescript
// loadAgentsDir.ts
export type AgentMcpServerSpec =
  | string  // 引用现有服务器名称
  | { [name: string]: McpServerConfig }  // 内联定义
```

#### 5.2.2 功能开关（GrowthBook）

| Flag | 用途 |
|------|------|
| `BUILTIN_EXPLORE_PLAN_AGENTS` | 控制 Explore/Plan 代理功能 |
| `tengu_amber_stoat` | Explore/Plan 代理 A/B 测试 |
| `VERIFICATION_AGENT` | 验证代理功能开关 |
| `tengu_hive_evidence` | 验证代理灰度发布 |
| `FORK_SUBAGENT` | Fork 子代理实验 |
| `COORDINATOR_MODE` | 协调器模式 |

### 5.3 环境变量依赖

| 变量 | 用途 |
|------|------|
| `CLAUDE_CODE_SIMPLE` | 简化模式（仅内置代理） |
| `CLAUDE_AGENT_SDK_DISABLE_BUILTIN_AGENTS` | SDK 禁用内置代理 |
| `CLAUDE_CODE_COORDINATOR_MODE` | 协调器模式 |
| `CLAUDE_CODE_ENTRYPOINT` | 入口点检测（sdk-ts/sdk-py/sdk-cli） |
| `USER_TYPE` | 用户类型（ant/external） |
| `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS` | 禁用后台任务 |
| `CLAUDE_AUTO_BACKGROUND_TASKS` | 自动后台任务 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 递归调用风险

**问题**：Agent 工具理论上可以无限递归调用子代理

**现有防护**：
- 非 Ant 用户：`ALL_AGENT_DISALLOWED_TOOLS` 包含 `AGENT_TOOL_NAME`
- Fork 路径：`isInForkChild()` 检测防止 fork 子代理再次 fork
- 协调器模式：独立的代理管理逻辑

**风险点**：
- Ant 内部用户可能遇到深层递归
- 自定义代理可能意外启用递归

#### 6.1.2 工具权限绕过

**问题**：`filterToolsForAgent` 的 `isMainThread` 参数可跳过工具过滤

**代码位置**：`agentToolUtils.ts:137-147`

```typescript
const filteredAvailableTools = isMainThread
  ? availableTools
  : filterToolsForAgent({...})
```

**风险**：错误设置 `isMainThread=true` 可能允许代理访问危险工具

#### 6.1.3 异步代理工具限制

**问题**：异步代理的工具集受限（`ASYNC_AGENT_ALLOWED_TOOLS`）

**影响**：某些任务无法在后台完成，需要前台执行

#### 6.1.4 系统提示缓存失效

**问题**：Fork 代理依赖 `toolUseContext.renderedSystemPrompt` 保持缓存一致性

**风险**：如果 GrowthBook 状态在父代理回合开始和 fork 生成之间变化，缓存可能失效

### 6.2 边界条件

#### 6.2.1 代理类型未找到

**处理**：`AgentTool.tsx:346-354`

```typescript
const found = agents.find(agent => agent.agentType === effectiveType)
if (!found) {
  // 检查是否被权限规则拒绝
  const agentExistsButDenied = allAgents.find(agent => agent.agentType === effectiveType)
  if (agentExistsButDenied) {
    throw new Error(`Agent type '${effectiveType}' has been denied by permission rule...`)
  }
  throw new Error(`Agent type '${effectiveType}' not found. Available agents: ...`)
}
```

#### 6.2.2 MCP 服务器未就绪

**处理**：`AgentTool.tsx:371-410`

- 等待最多 30 秒让 pending 的 MCP 服务器连接
- 如果必需的 MCP 服务器失败，提前退出等待
- 最终检查工具可用性，提供清晰的错误信息

#### 6.2.3 工作区隔离清理

**边界**：`AgentTool.tsx:643-685`

- Hook-based 工作区：始终保留
- 无变更的工作区：自动清理
- 有变更的工作区：保留并返回路径信息

### 6.3 改进建议

#### 6.3.1 代码组织

**建议 1**：统一内置代理的模型解析逻辑

当前 Explore 和 Plan 代理的模型处理不一致：
- Explore: `model: process.env.USER_TYPE === 'ant' ? 'inherit' : 'haiku'`
- Plan: `model: 'inherit'`

建议统一使用 `getAgentModel()` 进行模型解析。

**建议 2**：提取共享的系统提示片段

Explore 和 Plan 代理有大量重复的只读模式警告文本，可以提取为共享常量。

#### 6.3.2 可观测性

**建议 3**：增强代理执行追踪

当前仅在 Perfetto 启用时注册代理，建议：
- 添加结构化日志记录代理生命周期事件
- 记录代理工具使用统计
- 提供代理执行热力图

**建议 4**：改进验证代理的报告格式

当前验证代理的输出是自由文本，建议：
- 定义结构化输出模式（JSON）
- 包含测试覆盖率指标
- 提供可操作的修复建议

#### 6.3.3 安全性

**建议 5**：强化递归防护

- 添加递归深度限制（不仅是 fork 检测）
- 实施代理调用配额（每会话最大代理数）
- 添加循环调用检测（A 调用 B，B 调用 A）

**建议 6**：审计工具权限覆盖

审查所有 `isMainThread` 参数的使用，确保：
- 有明确的注释说明为什么可以跳过过滤
- 在代码审查中特别关注这些路径

#### 6.3.4 性能优化

**建议 7**：优化 Explore/Plan 代理的 token 使用

当前 `omitClaudeMd: true` 节省了大量 token，但还可以：
- 延迟加载大型上下文（如 MCP 工具列表）
- 使用更紧凑的工具描述格式
- 实施动态上下文压缩

**建议 8**：代理预热

对于高频使用的代理（如 Explore），考虑：
- 预生成系统提示缓存
- 保持 warm 的代理进程池
- 共享常用查询结果

#### 6.3.5 开发者体验

**建议 9**：改进代理调试

- 添加 `--debug-agent=<agentType>` 标志
- 提供代理执行的可视化时间线
- 允许导出代理对话记录

**建议 10**：自定义代理模板

基于内置代理提供模板：
```bash
# 从 Explore 模板创建自定义代理
claude agent create --template explore my-explorer
```

### 6.4 技术债务

| 位置 | 问题 | 优先级 |
|------|------|--------|
| `claudeCodeGuideAgent.ts:173` | `getSettings_DEPRECATED()` 使用已弃用函数 | 低 |
| `exploreAgent.ts:78` | 模型选择硬编码环境变量检查 | 中 |
| `verificationAgent.ts:150` | `criticalSystemReminder_EXPERIMENTAL` 实验性功能 | 中 |
| `loadAgentsDir.ts:94-97` | isolation 类型的运行时环境检查 | 低 |

---

## 7. 附录

### 7.1 内置代理对比表

| 特性 | Explore | Plan | General-Purpose | Verification | Claude Code Guide | Statusline Setup |
|------|---------|------|-----------------|--------------|-------------------|------------------|
| **主要用途** | 代码探索 | 架构规划 | 通用任务 | 验证实现 | 产品帮助 | 状态栏配置 |
| **只读** | 是 | 是 | 否 | 是（验证时） | 否 | 否 |
| **模型** | haiku/inherit | inherit | 默认 | inherit | haiku | sonnet |
| **权限模式** | - | - | - | - | dontAsk | - |
| **后台运行** | 可选 | 可选 | 可选 | 强制 | 可选 | 可选 |
| **omitClaudeMd** | 是 | 是 | 否 | 否 | 否 | 否 |
| **颜色** | - | - | - | red | - | orange |
| **一次性** | 是 | 是 | 否 | 否 | 否 | 否 |

### 7.2 工具权限矩阵

| 代理类型 | Agent 工具 | Edit/Write | Bash | MCP 工具 |
|----------|-----------|------------|------|----------|
| Explore | ❌ | ❌ | ✅（只读） | ✅ |
| Plan | ❌ | ❌ | ✅（只读） | ✅ |
| General-Purpose | ✅（Ant  only） | ✅ | ✅ | ✅ |
| Verification | ❌ | ❌ | ✅ | ✅ |
| Claude Code Guide | ✅ | ✅ | ✅ | ✅ |
| Statusline Setup | ✅ | ✅ | ✅ | ✅ |

### 7.3 相关文档链接

- 代理定义加载：`src/tools/AgentTool/loadAgentsDir.ts`
- 工具常量定义：`src/constants/tools.ts`
- 权限模式：`src/utils/permissions/PermissionMode.ts`
- 模型解析：`src/utils/model/agent.ts`
- Fork 子代理：`src/tools/AgentTool/forkSubagent.ts`
