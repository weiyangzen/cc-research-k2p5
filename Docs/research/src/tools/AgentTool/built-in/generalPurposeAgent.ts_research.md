# 研究报告：generalPurposeAgent.ts

## 1. 场景与职责

`generalPurposeAgent.ts` 定义了 **通用目的代理**（`general-purpose`），是 Claude Code 中最基础、最通用的内置子代理。它的职责是：

- 研究复杂问题并执行多步骤任务
- 在代码库中搜索关键字或文件（当主代理不确定能否在几次尝试内找到正确匹配时）
- 执行需要跨多个文件分析的系统架构调查

通用目的代理是**默认子代理**：当用户调用 `Agent` 工具且未指定 `subagent_type` 时（在非 fork 模式下），系统会回退到该代理。

## 2. 功能点目的

### 2.1 默认回退代理
在 `AgentTool.tsx` 中，当 `subagent_type` 未提供且 fork 实验关闭时：
```typescript
const effectiveType = subagent_type ?? (isForkSubagentEnabled() ? undefined : GENERAL_PURPOSE_AGENT.agentType);
```
此时主代理会直接路由到 `general-purpose` 代理。它是所有内置代理中覆盖范围最广的。

### 2.2 全工具访问
- `tools: ['*']`：允许使用所有可用工具（只要未被全局代理黑名单拦截）。
- 这意味着通用代理可以读、写、编辑文件，也可以调用其他工具（如 Bash、WebSearch 等），但不允许嵌套调用 `Agent` 工具（由 `ALL_AGENT_DISALLOWED_TOOLS` 控制，对非 ant 用户生效）。

### 2.3 精简但完整的系统提示
系统提示由两部分组成：
1. **`SHARED_PREFIX`**：声明代理身份和基本行为准则（完成任务，不过度设计也不半途而废）。
2. **`SHARED_GUIDELINES`**：提供搜索、分析、文件操作的最佳实践指导。

提示明确要求：
- 搜索时从广到窄
- 尽量编辑现有文件而非创建新文件
- 不要主动创建文档文件（`*.md`、README）除非明确要求

### 2.4 模型继承
- `model` 字段被**故意省略**。
- 在 `runAgent.ts` 中，`getAgentModel()` 会调用 `getDefaultSubagentModel()`，后者返回 `'inherit'`。
- 因此通用代理默认继承主代理的模型，确保能力与主线程一致。

## 3. 具体技术实现

### 3.1 核心数据结构

```typescript
export const GENERAL_PURPOSE_AGENT: BuiltInAgentDefinition = {
  agentType: 'general-purpose',
  whenToUse: 'General-purpose agent for researching complex questions...',
  tools: ['*'],
  source: 'built-in',
  baseDir: 'built-in',
  // model is intentionally omitted - uses getDefaultSubagentModel().
  getSystemPrompt: getGeneralPurposeSystemPrompt,
}
```

这是所有内置代理中定义最简洁的一个，体现了其"通用"定位。

### 3.2 系统提示生成

```typescript
const SHARED_PREFIX = `You are an agent for Claude Code, Anthropic's official CLI for Claude. Given the user's message, you should use the tools available to complete the task. Complete the task fully—don't gold-plate, but don't leave it half-done.`

const SHARED_GUIDELINES = `Your strengths:
- Searching for code, configurations, and patterns across large codebases
- Analyzing multiple files to understand system architecture
- Investigating complex questions that require exploring many files
- Performing multi-step research tasks

Guidelines:
- For file searches: search broadly when you don't know where something lives. Use Read when you know the specific file path.
- For analysis: Start broad and narrow down. Use multiple search strategies if the first doesn't yield results.
- Be thorough: Check multiple locations, consider different naming conventions, look for related files.
- NEVER create files unless they're absolutely necessary for achieving your goal. ALWAYS prefer editing an existing file to creating a new one.
- NEVER proactively create documentation files (*.md) or README files. Only create documentation files if explicitly requested.`

function getGeneralPurposeSystemPrompt(): string {
  return `${SHARED_PREFIX} When you complete the task, respond with a concise report covering what was done and any key findings — the caller will relay this to the user, so it only needs the essentials.

${SHARED_GUIDELINES}`
}
```

注意文件中的注释：
> "Note: absolute-path + emoji guidance is appended by enhanceSystemPromptWithEnvDetails."

这意味着最终系统提示还会被 `enhanceSystemPromptWithEnvDetails()` 函数追加环境相关的补充信息（如绝对路径指引、emoji 使用规范等）。

### 3.3 工具解析流程

在 `agentToolUtils.ts` 中：
- `tools: ['*']` 被解析为 `hasWildcard: true`。
- `resolveAgentTools()` 返回所有经过 `filterToolsForAgent()` 过滤后的可用工具。
- 对于内置代理，`filterToolsForAgent()` 会移除 `ALL_AGENT_DISALLOWED_TOOLS` 中的工具（如 `TaskOutput`、`ExitPlanMode`、`EnterPlanMode`、`AskUserQuestion`、`TaskStop`、`AgentTool`（非 ant 用户）等）。

## 4. 关键代码路径与文件引用

| 路径 | 作用 |
|------|------|
| `src/tools/AgentTool/built-in/generalPurposeAgent.ts` | 本文件，定义通用代理 |
| `src/tools/AgentTool/builtInAgents.ts` | `getBuiltInAgents()` 始终将通用代理加入列表（第一个） |
| `src/tools/AgentTool/AgentTool.tsx` | 默认路由到通用代理；导入 `GENERAL_PURPOSE_AGENT` 作为回退 |
| `src/tools/AgentTool/loadAgentsDir.ts` | `BuiltInAgentDefinition` 类型定义 |
| `src/tools/AgentTool/runAgent.ts` | 执行代理，`getAgentModel()` 处理省略的 model 字段 |
| `src/tools/AgentTool/agentToolUtils.ts` | `resolveAgentTools()` 处理 `tools: ['*']` |
| `src/constants/tools.ts` | 定义 `ALL_AGENT_DISALLOWED_TOOLS` 等全局代理工具黑名单 |
| `src/constants/prompts.ts` | `enhanceSystemPromptWithEnvDetails()` 定义，负责追加环境信息 |
| `src/utils/model/agent.ts` | `getDefaultSubagentModel()` 返回 `'inherit'` |

## 5. 依赖与外部交互

### 5.1 导入依赖

```typescript
import type { BuiltInAgentDefinition } from '../loadAgentsDir.js'
```

这是所有内置代理中导入最少的一个，仅依赖类型定义。

### 5.2 运行时交互

1. **用户请求** → 主代理调用 `Agent({ prompt: '...' })`（未指定 `subagent_type`）。
2. **AgentTool.tsx** → `effectiveType = GENERAL_PURPOSE_AGENT.agentType`。
3. **AgentTool.tsx** → 查找 `GENERAL_PURPOSE_AGENT` → 构建系统提示和消息 → 调用 `runAgent()`。
4. **runAgent.ts** → `getAgentModel(undefined, parentModel, undefined, permissionMode)` → 返回 `'inherit'` → 使用主代理模型。
5. **子代理** → 使用过滤后的工具池执行任务 → 返回结果给主代理。

### 5.3 配置与开关

- 通用代理**不受** `areExplorePlanAgentsEnabled()` 等功能开关影响，始终可用（除非通过 `CLAUDE_AGENT_SDK_DISABLE_BUILTIN_AGENTS` 禁用所有内置代理）。
- 在 coordinator mode 下，所有内置代理都会被 coordinator agents 替代。

## 6. 风险、边界与改进建议

### 6.1 风险 1：过度使用导致成本上升
**问题**：作为默认代理，通用代理被调用的频率最高。它继承主代理模型（可能是 `opus` 或 `sonnet`），且 `tools: ['*']` 赋予其广泛的工具访问权限。
**影响**：如果主代理频繁将简单任务下放给通用代理，可能导致 API 调用成本和延迟显著增加。
**建议**：
- 在 `whenToUse` 中进一步强化"当主代理不确定能否在几次尝试内找到匹配时才使用"的语义。
- 考虑为通用代理设置默认 `maxTurns`，防止在复杂任务中无限循环。

### 6.2 风险 2：文件修改权限过宽
**问题**：通用代理拥有 `FileEdit`、`FileWrite` 等写工具权限，且没有 `permissionMode` 覆盖（使用父代理的权限模式）。
**影响**：如果父代理处于 `acceptEdits` 或 `bypassPermissions` 模式，通用代理可以在没有额外确认的情况下修改文件。
**建议**：评估是否需要为通用代理设置更保守的默认 `permissionMode`（如 `auto`），或要求显式声明需要写权限的任务使用专门的编辑代理。

### 6.3 边界：无 `omitClaudeMd`
与 Explore/Plan 代理不同，通用代理**没有**设置 `omitClaudeMd: true`。这意味着它始终接收完整的 `CLAUDE.md` 上下文。对于纯研究任务，这可能导致不必要的 token 消耗。

### 6.4 改进建议
1. **增加任务分类前缀**：要求主代理在 prompt 中标注任务类型（`research` vs `edit`），通用代理可根据类型调整策略。
2. **默认 maxTurns**：设置合理的默认轮次上限（如 15-20 轮），避免代理在复杂任务中失控。
3. **结果格式规范**：目前只要求"concise report"，可考虑增加结构化输出要求（如必须列出访问过的关键文件），方便主代理验证和引用。
4. **工具范围细分**：考虑将 `tools: ['*']` 改为更明确的工具列表，避免通用代理意外使用不适合其定位的工具（如 `WorkflowTool`）。
