# 研究报告：claudeCodeGuideAgent.ts

## 1. 场景与职责

`claudeCodeGuideAgent.ts` 定义了 **Claude Code 指南代理**（`claude-code-guide`），是一个内置的问答型子代理（built-in subagent）。它的核心职责是回答用户关于以下三大领域的问题：

1. **Claude Code CLI 工具**：安装、配置、hooks、skills、MCP 服务器、IDE 集成、快捷键、设置等。
2. **Claude Agent SDK**：基于 Claude Code 技术构建自定义 AI 代理的框架（Node.js/TypeScript 和 Python）。
3. **Claude API（原 Anthropic API）**：直接调用 Claude API 进行模型交互、tool use、集成等。

该代理不执行代码修改，只提供基于官方文档的准确指导。它是只读型知识代理，被主代理通过 `Agent` 工具调用。

## 2. 功能点目的

### 2.1 文档驱动的问答代理
- 通过 `WebFetch` 拉取官方文档索引（`claude_code_docs_map.md` 和 `llms.txt`），再按需抓取具体页面。
- 当文档未覆盖时，回退到 `WebSearch`。
- 同时支持读取本地项目文件（`CLAUDE.md`、`.claude/` 目录）以提供上下文相关的建议。

### 2.2 动态系统提示构建
- `getSystemPrompt` 不是静态字符串，而是根据当前用户的工具上下文（`toolUseContext`）动态生成。
- 注入的内容包括：自定义 skills、自定义 agents、已配置的 MCP 服务器、插件 skills、用户的 `settings.json`。

### 2.3 第三方服务适配
- 针对 Bedrock/Vertex/Foundry 等第三方服务用户（由 `isUsing3PServices()` 判断），禁用 `/feedback` 命令指引，改用 `MACRO.ISSUES_EXPLAINER` 宏。

### 2.4 搜索工具适配
- 针对 Ant 原生构建（`hasEmbeddedSearchTools()` 为 true），`Glob`/`Grep` 工具被移除，`find`/`grep` 通过 `Bash` 工具别名化。系统提示会相应调整指引，避免引用不存在的工具。

## 3. 具体技术实现

### 3.1 核心数据结构

```typescript
export const CLAUDE_CODE_GUIDE_AGENT: BuiltInAgentDefinition = {
  agentType: 'claude-code-guide',
  whenToUse: 'Use this agent when the user asks questions...',
  tools: hasEmbeddedSearchTools()
    ? [BASH_TOOL_NAME, FILE_READ_TOOL_NAME, WEB_FETCH_TOOL_NAME, WEB_SEARCH_TOOL_NAME]
    : [GLOB_TOOL_NAME, GREP_TOOL_NAME, FILE_READ_TOOL_NAME, WEB_FETCH_TOOL_NAME, WEB_SEARCH_TOOL_NAME],
  source: 'built-in',
  baseDir: 'built-in',
  model: 'haiku',
  permissionMode: 'dontAsk',
  getSystemPrompt({ toolUseContext }) { ... }
}
```

- **`model: 'haiku'`**：使用轻量级模型，因为任务以检索和回答为主，不需要复杂推理。
- **`permissionMode: 'dontAsk'`**：该代理不需要用户确认即可执行工具调用（只读工具）。

### 3.2 动态提示构建流程

`getSystemPrompt` 执行以下步骤：

1. **收集自定义 skills**：从 `toolUseContext.options.commands` 中过滤 `type === 'prompt'` 的命令，生成列表。
2. **收集自定义 agents**：从 `toolUseContext.options.agentDefinitions.activeAgents` 中过滤非内置代理。
3. **收集 MCP 服务器**：从 `toolUseContext.options.mcpClients` 提取已配置服务器名称。
4. **收集插件 skills**：过滤 `source === 'plugin'` 的 prompt 命令。
5. **收集用户设置**：调用 `getSettings_DEPRECATED()` 获取 `settings.json` 内容，以 JSON 格式注入。
6. **合并反馈指引**：根据 `isUsing3PServices()` 选择不同的反馈渠道说明。
7. **拼接最终提示**：如果有任何上下文信息，追加到基础提示之后；否则仅返回基础提示。

### 3.3 文档来源常量

```typescript
const CLAUDE_CODE_DOCS_MAP_URL = 'https://code.claude.com/docs/en/claude_code_docs_map.md'
const CDP_DOCS_MAP_URL = 'https://platform.claude.com/llms.txt'
```

这两个 URL 被硬编码在系统提示中，指导代理在回答不同领域问题时优先 fetch 对应的文档索引。

## 4. 关键代码路径与文件引用

| 路径 | 作用 |
|------|------|
| `src/tools/AgentTool/built-in/claudeCodeGuideAgent.ts` | 本文件，定义指南代理 |
| `src/tools/AgentTool/builtInAgents.ts` | 注册内置代理，`getBuiltInAgents()` 在非 SDK 入口点将其加入代理列表 |
| `src/tools/AgentTool/loadAgentsDir.ts` | 定义 `BuiltInAgentDefinition` 类型和代理加载逻辑 |
| `src/tools/AgentTool/AgentTool.tsx` | 主代理工具，负责根据 `subagent_type` 路由并调用本代理 |
| `src/tools/AgentTool/runAgent.ts` | 执行代理的运行时引擎，调用 `getSystemPrompt` 并启动 query 循环 |
| `src/utils/embeddedTools.ts` | `hasEmbeddedSearchTools()` 判断当前构建是否内嵌搜索工具 |
| `src/utils/auth.ts` | `isUsing3PServices()` 判断是否使用第三方服务 |
| `src/utils/settings/settings.ts` | `getSettings_DEPRECATED()` 读取用户设置 |
| `src/utils/slowOperations.ts` | `jsonStringify` 用于格式化设置 JSON |
| `src/constants/prompts.ts` | `MACRO.ISSUES_EXPLAINER` 的定义处（构建时宏） |

## 5. 依赖与外部交互

### 5.1 导入依赖

```typescript
import { BASH_TOOL_NAME } from 'src/tools/BashTool/toolName.js'
import { FILE_READ_TOOL_NAME } from 'src/tools/FileReadTool/prompt.js'
import { GLOB_TOOL_NAME } from 'src/tools/GlobTool/prompt.js'
import { GREP_TOOL_NAME } from 'src/tools/GrepTool/prompt.js'
import { SEND_MESSAGE_TOOL_NAME } from 'src/tools/SendMessageTool/constants.js'
import { WEB_FETCH_TOOL_NAME } from 'src/tools/WebFetchTool/prompt.js'
import { WEB_SEARCH_TOOL_NAME } from 'src/tools/WebSearchTool/prompt.js'
import { isUsing3PServices } from 'src/utils/auth.js'
import { hasEmbeddedSearchTools } from 'src/utils/embeddedTools.js'
import { getSettings_DEPRECATED } from 'src/utils/settings/settings.js'
import { jsonStringify } from '../../../utils/slowOperations.js'
import type { AgentDefinition, BuiltInAgentDefinition } from '../loadAgentsDir.js'
```

### 5.2 运行时交互

- **AgentTool.tsx** → 解析用户输入的 `subagent_type: 'claude-code-guide'` → 查找本代理定义 → 调用 `runAgent()`。
- **runAgent.ts** → 调用 `getSystemPrompt({ toolUseContext })` 生成系统提示 → 注入到 `query()` 中作为子对话的系统提示。
- **query.ts** → 子代理使用 `haiku` 模型与 Anthropic API 交互，可调用 `WebFetch`、`WebSearch`、`Read`、`Glob`/`Grep` 或 `Bash`。

### 5.3 配置与开关

- `CLAUDE_CODE_ENTRYPOINT` 环境变量：若为 `sdk-ts`/`sdk-py`/`sdk-cli`，则该代理不会被加载（`isNonSdkEntrypoint` 判断）。
- `EMBEDDED_SEARCH_TOOLS` 环境变量：决定工具列表是否包含 `Glob`/`Grep`。

## 6. 风险、边界与改进建议

### 6.1 风险 1：MACRO 未定义
**问题**：代码中使用了 `MACRO.ISSUES_EXPLAINER`，但 `MACRO` 是构建时注入的全局变量，在类型系统中未定义。
```typescript
return `- When you cannot find an answer or the feature doesn't exist, direct the user to ${MACRO.ISSUES_EXPLAINER}`
```
**影响**：可能导致 TypeScript 编译错误（如果未声明全局类型）。
**建议**：补充全局类型声明 `declare const MACRO: { ISSUES_EXPLAINER: string }`，或改用导入的常量。

### 6.2 风险 2：settings.json 可能包含敏感信息
**问题**：`getSettings_DEPRECATED()` 读取的 `settings.json` 可能包含 API key、私有 MCP 配置等敏感信息，直接注入到系统提示中。
**影响**：如果子代理的日志或错误回显被持久化，可能导致敏感信息泄露。
**建议**：对注入的设置内容进行过滤，排除已知敏感字段（如 `apiKey`、`authToken`）。

### 6.3 风险 3：文档 URL 硬编码
**问题**：`CLAUDE_CODE_DOCS_MAP_URL` 和 `CDP_DOCS_MAP_URL` 是硬编码的 HTTPS URL。
**影响**：如果文档域名变更或网络不可达，代理将无法获取最新文档，只能回退到 `WebSearch`。
**建议**：考虑通过配置或环境变量覆盖文档 URL，或增加本地缓存/镜像机制。

### 6.4 边界：模型能力限制
- `haiku` 模型虽然快，但在处理复杂的多步骤文档检索和交叉引用时可能不如 `sonnet` 准确。
- 该代理没有 `maxTurns` 限制，如果用户问题极其模糊，可能导致较长的对话轮次。

### 6.5 改进建议
1. **增加缓存层**：对 fetch 的文档索引增加短期内存缓存，避免相同会话中重复下载。
2. **敏感信息脱敏**：在注入 `settings.json` 前，递归扫描并替换敏感值。
3. **模型降级保护**：当 `haiku` 连续出现低置信度回答时，可考虑自动升级至 `sonnet`（需要产品层面决策）。
4. **类型安全**：将 `MACRO` 的使用改为经过类型检查的导入，避免隐式全局依赖。
