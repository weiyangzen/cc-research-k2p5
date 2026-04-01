# 研究报告：exploreAgent.ts

## 1. 场景与职责

`exploreAgent.ts` 定义了 **Explore 代理**（`Explore`），是一个专门用于**快速、只读地探索代码库**的内置子代理。它的核心职责包括：

- 根据文件模式快速查找文件（如 `src/components/**/*.tsx`）
- 使用正则搜索代码内容（如查找 API 端点、关键字）
- 回答关于代码库结构的问题（如 "API 端点是如何工作的？"）

Explore 代理被设计为**一次性（one-shot）**代理：主代理调用它后，它返回报告即结束，主代理不会再通过 `SendMessage` 继续对话。这为了节省 token（`ONE_SHOT_BUILTIN_AGENT_TYPES` 包含 `'Explore'`）。

## 2. 功能点目的

### 2.1 只读探索
Explore 代理被严格限制为只读模式。系统提示中明确禁止：
- 创建、修改、删除文件
- 使用重定向操作符（`>`, `>>`, `|`）写入文件
- 运行任何改变系统状态的命令（`mkdir`, `touch`, `rm`, `cp`, `mv`, `git add`, `git commit`, `npm install` 等）

### 2.2 快速响应
- 默认使用 `haiku` 模型（外部用户）或继承主代理模型（`ant` 内部用户，`USER_TYPE === 'ant'` 时 `model: 'inherit'`）。
- 系统提示明确要求代理尽可能并行使用工具（"spawn multiple parallel tool calls"），以提高搜索效率。

### 2.3 精简上下文
- `omitClaudeMd: true`：不将 `CLAUDE.md` 的提交/PR/lint 规则注入到该代理的上下文中。因为 Explore 代理不修改文件，这些规则是冗余的，可节省大量 token（注释称每周可节省 5-15 Gtok）。

### 2.4 工具限制
- 禁止访问文件编辑工具（`FileEdit`、`FileWrite`、`NotebookEdit`）。
- 禁止访问 `Agent` 工具（防止递归嵌套）。
- 禁止访问 `ExitPlanMode` 工具。

## 3. 具体技术实现

### 3.1 核心数据结构

```typescript
export const EXPLORE_AGENT: BuiltInAgentDefinition = {
  agentType: 'Explore',
  whenToUse: 'Fast agent specialized for exploring codebases...',
  disallowedTools: [
    AGENT_TOOL_NAME,
    EXIT_PLAN_MODE_TOOL_NAME,
    FILE_EDIT_TOOL_NAME,
    FILE_WRITE_TOOL_NAME,
    NOTEBOOK_EDIT_TOOL_NAME,
  ],
  source: 'built-in',
  baseDir: 'built-in',
  model: process.env.USER_TYPE === 'ant' ? 'inherit' : 'haiku',
  omitClaudeMd: true,
  getSystemPrompt: () => getExploreSystemPrompt(),
}
```

- **`EXPLORE_AGENT_MIN_QUERIES = 3`**：在 `AgentTool.tsx` 或相关调用方中，可能用于判断是否需要启动 Explore 代理的阈值（虽然本文件只导出常量，实际消费在调用方）。

### 3.2 动态提示生成

`getExploreSystemPrompt()` 根据 `hasEmbeddedSearchTools()` 动态调整搜索指引：

```typescript
const embedded = hasEmbeddedSearchTools()
const globGuidance = embedded
  ? `- Use \`find\` via ${BASH_TOOL_NAME} for broad file pattern matching`
  : `- Use ${GLOB_TOOL_NAME} for broad file pattern matching`
const grepGuidance = embedded
  ? `- Use \`grep\` via ${BASH_TOOL_NAME} for searching file contents with regex`
  : `- Use ${GREP_TOOL_NAME} for searching file contents with regex`
```

提示内容强调：
1. **Read-Only 约束**：大写加粗的禁止条款。
2. **工具使用策略**：`Glob`/`Grep` vs `find`/`grep` + `Bash`。
3. **并行化**：鼓励同时发起多个 grep/read 调用。
4. **结果直接返回**：不要尝试创建文件来保存结果。

### 3.3 工具解析流程

在 `agentToolUtils.ts` 的 `resolveAgentTools()` 中：
- Explore 是内置代理（`isBuiltIn: true`），因此不会受到 `CUSTOM_AGENT_DISALLOWED_TOOLS` 的限制。
- 但它显式声明了 `disallowedTools`，这些工具会在 `resolveAgentTools` 中被过滤掉。
- 由于 `tools` 字段未显式定义，根据 `BuiltInAgentDefinition` 的默认值和 `resolveAgentTools` 的逻辑，相当于 `['*']`（允许所有未被禁止的工具）。

## 4. 关键代码路径与文件引用

| 路径 | 作用 |
|------|------|
| `src/tools/AgentTool/built-in/exploreAgent.ts` | 本文件，定义 Explore 代理 |
| `src/tools/AgentTool/builtInAgents.ts` | 在 `areExplorePlanAgentsEnabled()` 返回 true 时注册 Explore 代理 |
| `src/tools/AgentTool/constants.ts` | `ONE_SHOT_BUILTIN_AGENT_TYPES` 包含 `'Explore'`，跳过结果尾部的 SendMessage 提示 |
| `src/tools/AgentTool/loadAgentsDir.ts` | `BuiltInAgentDefinition` 类型定义，`omitClaudeMd` 字段说明 |
| `src/tools/AgentTool/runAgent.ts` | 执行代理，根据 `omitClaudeMd` 和 `agentType === 'Explore'` 精简上下文 |
| `src/tools/AgentTool/agentToolUtils.ts` | `resolveAgentTools()` 处理 `disallowedTools` 和工具过滤 |
| `src/utils/embeddedTools.ts` | `hasEmbeddedSearchTools()` 判断搜索工具形态 |
| `src/constants/tools.ts` | `ALL_AGENT_DISALLOWED_TOOLS`、`ASYNC_AGENT_ALLOWED_TOOLS` 等工具白名单/黑名单 |

## 5. 依赖与外部交互

### 5.1 导入依赖

```typescript
import { BASH_TOOL_NAME } from 'src/tools/BashTool/toolName.js'
import { EXIT_PLAN_MODE_TOOL_NAME } from 'src/tools/ExitPlanModeTool/constants.js'
import { FILE_EDIT_TOOL_NAME } from 'src/tools/FileEditTool/constants.js'
import { FILE_READ_TOOL_NAME } from 'src/tools/FileReadTool/prompt.js'
import { FILE_WRITE_TOOL_NAME } from 'src/tools/FileWriteTool/prompt.js'
import { GLOB_TOOL_NAME } from 'src/tools/GlobTool/prompt.js'
import { GREP_TOOL_NAME } from 'src/tools/GrepTool/prompt.js'
import { NOTEBOOK_EDIT_TOOL_NAME } from 'src/tools/NotebookEditTool/constants.js'
import { hasEmbeddedSearchTools } from 'src/utils/embeddedTools.js'
import { AGENT_TOOL_NAME } from '../constants.js'
import type { BuiltInAgentDefinition } from '../loadAgentsDir.js'
```

### 5.2 运行时交互

1. **用户请求** → 主代理判断需要代码库探索 → 调用 `Agent({ subagent_type: 'Explore', prompt: '...' })`。
2. **AgentTool.tsx** → 查找 `EXPLORE_AGENT` → 由于 `background: true` 未设置且 `run_in_background` 未指定，默认以**同步**方式运行（除非被 fork 实验强制异步）。
3. **runAgent.ts** → 调用 `getSystemPrompt()` → 生成只读探索提示 → 启动 `query()` 循环。
4. **子代理** → 使用 `Glob`/`Grep`/`Read`/`Bash` 搜索代码 → 返回文本报告。
5. **finalizeAgentTool** → 提取最后一条 assistant 消息作为结果返回给主代理。

### 5.3 功能开关

- **`BUILTIN_EXPLORE_PLAN_AGENTS`** feature flag：控制是否加载 Explore/Plan 代理。
- **`tengu_amber_stoat`** GrowthBook 开关：第三方服务（Bedrock/Vertex）默认保持启用，A/B 测试治疗组可能设为 false。
- **`tengu_slim_subagent_claudemd`** GrowthBook 开关：控制是否省略 `CLAUDE.md`（默认 true）。

## 6. 风险、边界与改进建议

### 6.1 风险 1：模型继承的不确定性（ant 用户）
**问题**：`ant` 内部用户 `model: 'inherit'` 意味着 Explore 代理可能继承 `opus` 或 `sonnet` 等昂贵模型。
**影响**：虽然 Explore 被设计为快速代理，但继承大模型可能导致不必要的成本增加。
**建议**：考虑为 Explore 设置模型上限，或在 `getAgentModel()` 中针对 Explore 类型做特殊处理。

### 6.2 风险 2：只读约束依赖提示工程
**问题**：Explore 的只读限制完全通过系统提示中的文本禁令实现，没有底层工具层面的硬拦截（除了显式 disallow 的编辑工具）。
**影响**：如果模型忽略提示，仍可能通过 `Bash` 工具执行 `echo > file` 等写操作。
**建议**：在 `BashTool` 的执行层增加只读模式钩子，或在该代理运行时临时提升 Bash 命令的审查级别。

### 6.3 风险 3：`EXPLORE_AGENT_MIN_QUERIES` 的语义不明确
**问题**：常量 `EXPLORE_AGENT_MIN_QUERIES = 3` 在本文件中导出，但本文件未消费它。
**影响**：如果调用方未正确使用该阈值，可能导致 Explore 代理被过度调用或调用不足。
**建议**：在该常量旁添加 JSDoc 注释，明确说明其预期消费方和语义（如"当搜索预计需要至少 3 次查询时启用 Explore 代理"）。

### 6.4 边界：无 `maxTurns` 限制
Explore 代理没有设置 `maxTurns`，在极端复杂或模糊的探索任务中可能持续运行较长时间。虽然同步模式受主代理超时限制，但如果是被 fork 实验强制异步，则可能在后台运行更久。

### 6.5 改进建议
1. **增加探索深度参数化**：目前 `whenToUse` 中提到了 `quick`/`medium`/`very thorough`，但这只是文本建议，没有代码层面的强制执行。可考虑解析 prompt 中的 thoroughness 关键字并设置 `maxTurns`。
2. **结果结构化**：Explore 代理目前返回纯文本报告。可考虑要求它返回带文件引用的结构化 JSON，方便主代理进一步解析。
3. **缓存搜索结果**：在子代理内部实现文件读取缓存，避免同一文件被多次 `Read`。
