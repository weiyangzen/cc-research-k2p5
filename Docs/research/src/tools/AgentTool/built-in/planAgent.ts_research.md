# 研究报告：planAgent.ts

## 1. 场景与职责

`planAgent.ts` 定义了 **Plan 代理**（`Plan`），是一个专门用于**软件架构设计和实现计划制定**的内置子代理。它的核心职责是：

- 深入探索代码库，理解现有架构和模式
- 基于给定需求设计实现方案
- 输出分步骤的实施策略、依赖分析和关键文件清单

Plan 代理与 Explore 代理类似，都是**只读型**代理，但 Plan 更侧重于**设计决策和架构规划**，而非单纯的信息检索。

## 2. 功能点目的

### 2.1 只读规划
Plan 代理被严格限制为只读模式，系统提示中的禁止条款与 Explore 代理完全一致：
- 禁止创建、修改、删除文件
- 禁止运行任何改变系统状态的命令
- 禁止重定向写入

### 2.2 架构设计输出
Plan 代理的输出必须包含：
1. 需求理解
2. 代码库探索（阅读提供的文件、搜索模式、追踪代码路径）
3. 解决方案设计（考虑权衡和架构决策）
4. 详细的实施计划（步骤、依赖、顺序、潜在挑战）
5. **关键文件清单**：列出 3-5 个对实施最关键的文件

### 2.3 继承 Explore 的工具配置
```typescript
tools: EXPLORE_AGENT.tools,
```
Plan 代理直接复用 Explore 代理的 `tools` 字段。由于 Explore 的 `tools` 未显式定义（相当于 `['*']` 减去 `disallowedTools`），Plan 也拥有相同的工具访问范围：
- 允许：`Read`、`Glob`/`Grep`（或 `Bash` 中的 `find`/`grep`）、`Bash`（只读操作）
- 禁止：`Agent`、`ExitPlanMode`、`FileEdit`、`FileWrite`、`NotebookEdit`

### 2.4 精简上下文
- `omitClaudeMd: true`：与 Explore 代理一样，省略 `CLAUDE.md` 的提交/PR/lint 规则，节省 token。
- `model: 'inherit'`：继承主代理模型，因为规划任务通常需要较强的推理能力。

## 3. 具体技术实现

### 3.1 核心数据结构

```typescript
export const PLAN_AGENT: BuiltInAgentDefinition = {
  agentType: 'Plan',
  whenToUse: 'Software architect agent for designing implementation plans...',
  disallowedTools: [
    AGENT_TOOL_NAME,
    EXIT_PLAN_MODE_TOOL_NAME,
    FILE_EDIT_TOOL_NAME,
    FILE_WRITE_TOOL_NAME,
    NOTEBOOK_EDIT_TOOL_NAME,
  ],
  source: 'built-in',
  tools: EXPLORE_AGENT.tools,
  baseDir: 'built-in',
  model: 'inherit',
  omitClaudeMd: true,
  getSystemPrompt: () => getPlanV2SystemPrompt(),
}
```

### 3.2 动态提示生成

`getPlanV2SystemPrompt()` 根据 `hasEmbeddedSearchTools()` 动态调整搜索工具引用：

```typescript
const searchToolsHint = hasEmbeddedSearchTools()
  ? `\`find\`, \`grep\`, and ${FILE_READ_TOOL_NAME}`
  : `${GLOB_TOOL_NAME}, ${GREP_TOOL_NAME}, and ${FILE_READ_TOOL_NAME}`
```

提示内容结构：
1. **角色声明**：软件架构师和规划专家
2. **只读禁令**：与 Explore 相同的 `=== CRITICAL: READ-ONLY MODE ===` 段落
3. **四步流程**：
   - Understand Requirements
   - Explore Thoroughly
   - Design Solution
   - Detail the Plan
4. **Required Output**：明确要求以 "Critical Files for Implementation" 清单结尾
5. **Bash 限制**：只允许 `ls`, `git status`, `git log`, `git diff`, `find`, `grep`, `cat`, `head`, `tail`

### 3.3 一次性代理优化

在 `src/tools/AgentTool/constants.ts` 中：
```typescript
export const ONE_SHOT_BUILTIN_AGENT_TYPES: ReadonlySet<string> = new Set([
  'Explore',
  'Plan',
])
```

这意味着 Plan 代理完成后，结果返回给主代理时不会附带 `agentId` 和 "你可以通过 SendMessage 继续对话" 的提示，节省约 135 字符 × 调用次数的 token。

### 3.4 上下文精简（runAgent.ts 层）

在 `runAgent.ts` 中，对 Explore 和 Plan 代理有额外的上下文优化：
```typescript
const { gitStatus: _omittedGitStatus, ...systemContextNoGit } = baseSystemContext
const resolvedSystemContext =
  agentDefinition.agentType === 'Explore' ||
  agentDefinition.agentType === 'Plan'
    ? systemContextNoGit
    : baseSystemContext
```

这移除了启动时可能高达 40KB 的 `gitStatus` 信息。理由是：Explore/Plan 如果需要 git 信息，可以自己运行 `git status` 获取最新数据，而不是依赖可能过时的启动上下文。

## 4. 关键代码路径与文件引用

| 路径 | 作用 |
|------|------|
| `src/tools/AgentTool/built-in/planAgent.ts` | 本文件，定义 Plan 代理 |
| `src/tools/AgentTool/built-in/exploreAgent.ts` | 被导入以复用 `EXPLORE_AGENT.tools` |
| `src/tools/AgentTool/builtInAgents.ts` | 在 `areExplorePlanAgentsEnabled()` 返回 true 时注册 Plan 代理 |
| `src/tools/AgentTool/constants.ts` | `ONE_SHOT_BUILTIN_AGENT_TYPES` 包含 `'Plan'` |
| `src/tools/AgentTool/loadAgentsDir.ts` | `BuiltInAgentDefinition` 类型定义 |
| `src/tools/AgentTool/runAgent.ts` | 执行代理，对 Plan 省略 `gitStatus`，对 `omitClaudeMd` 做处理 |
| `src/tools/AgentTool/agentToolUtils.ts` | `resolveAgentTools()` 处理 `disallowedTools` |
| `src/utils/embeddedTools.ts` | `hasEmbeddedSearchTools()` 判断搜索工具形态 |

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
import { EXPLORE_AGENT } from './exploreAgent.js'
```

### 5.2 运行时交互

1. **用户请求** → 主代理判断需要制定实施计划 → 调用 `Agent({ subagent_type: 'Plan', prompt: '...' })`。
2. **AgentTool.tsx** → 查找 `PLAN_AGENT` → 构建系统提示和消息 → 调用 `runAgent()`。
3. **runAgent.ts** → 移除 `gitStatus`、省略 `CLAUDE.md` → 启动 `query()` 循环。
4. **子代理** → 探索代码库 → 返回带 "Critical Files for Implementation" 的文本计划。
5. **finalizeAgentTool** → 提取结果返回主代理（无 SendMessage 尾部提示）。

### 5.3 功能开关

- **`BUILTIN_EXPLORE_PLAN_AGENTS`** feature flag：控制是否加载 Plan 代理。
- **`tengu_amber_stoat`** GrowthBook 开关：第三方服务默认 true，A/B 测试可能 false。
- **`tengu_slim_subagent_claudemd`** GrowthBook 开关：控制 `omitClaudeMd`（默认 true）。

## 6. 风险、边界与改进建议

### 6.1 风险 1：计划与实施脱节
**问题**：Plan 代理只负责输出计划，不执行实施。如果主代理未严格按照计划执行，或计划中的关键文件清单不准确或不完善，可能导致实施偏差。
**影响**：用户可能获得一个看起来合理但无法落地的计划。
**建议**：
- 在 Plan 代理的 `whenToUse` 中强调"计划应基于现有代码模式，避免引入不兼容的架构"。
- 考虑增加一个后置验证步骤，让主代理在接收计划后确认关键文件是否存在。

### 6.2 风险 2：只读约束的绕过可能性
**问题**：与 Explore 代理相同，Plan 代理的只读限制主要依赖系统提示，底层没有对 `Bash` 工具做硬拦截。
**影响**：模型可能忽略提示，通过 `Bash` 执行写操作。
**建议**：在 `BashTool` 中为只读代理增加命令审计或沙箱模式。

### 6.3 风险 3：`tools: EXPLORE_AGENT.tools` 的隐式耦合
**问题**：Plan 代理直接引用 `EXPLORE_AGENT.tools`。如果未来 Explore 代理的工具列表被修改（如增加或移除某个工具），Plan 代理会无条件继承该变更，可能不符合其定位。
**影响**：隐式耦合增加了维护难度和意外行为风险。
**建议**：显式定义 Plan 代理自己的 `tools` 列表，即使当前与 Explore 相同。这样可以提高代码可读性和可维护性。

### 6.4 边界：无 `maxTurns` 限制
Plan 代理没有设置 `maxTurns`，在大型代码库的复杂规划任务中可能消耗较多轮次和 token。

### 6.5 改进建议
1. **解耦工具配置**：将 `tools: EXPLORE_AGENT.tools` 改为显式工具列表。
2. **增加计划模板**：在系统提示中要求 Plan 代理以更结构化的格式输出（如 Markdown 表格形式的步骤分解）。
3. **设置默认 maxTurns**：为 Plan 代理设置合理的轮次上限（如 20 轮），防止过度探索。
4. **计划可执行性评分**：要求 Plan 代理在输出末尾增加一个"可执行性信心评分"（1-5），帮助主代理判断是否需要重新规划。
