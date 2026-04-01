# Research: src/utils/doctorContextWarnings.ts

## 场景与职责

该模块为 `/doctor` 命令（Doctor 屏幕）提供上下文相关的警告检测。它扫描当前会话中可能导致模型上下文膨胀或权限配置失效的因素，并向用户展示可操作的警告信息。检测项涵盖 CLAUDE.md 文件体积、Agent 描述 token 数、MCP 工具 token 数，以及不可达的权限规则。

## 功能点目的

1. **CLAUDE.md 大文件检测 (`checkClaudeMdFiles`)**
   - 调用 `getMemoryFiles` 与 `getLargeMemoryFiles`，筛选出单文件超过 `MAX_MEMORY_CHARACTER_COUNT`（40,000 字符）的 CLAUDE.md。
   - 返回 `claudemd_files` 类型警告，包含文件路径与字符数详情。

2. **Agent 描述 token 检测 (`checkAgentDescriptions`)**
   - 计算所有非内置 agent 的 `agentType + whenToUse` 描述的估算 token 数。
   - 阈值 `AGENT_DESCRIPTIONS_THRESHOLD`（15,000 tokens）。
   - 超出时列出 token 最高的前 5 个 agent，并提示剩余数量。

3. **MCP 工具 token 检测 (`checkMcpTools`)**
   - 过滤 `tools` 中 `isMcp === true` 的工具。
   - 调用 `countMcpToolTokens`（来自 `analyzeContext.js`）按当前模型精确计算 token。
   - 阈值 `MCP_TOOLS_THRESHOLD`（25,000 tokens）。
   - 按 server 分组汇总（工具名格式为 `mcp__servername__toolname`）。
   - 若 `countMcpToolTokens` 失败，回退到基于字符数的粗略估算。

4. **不可达权限规则检测 (`checkUnreachableRules`)**
   - 获取 `ToolPermissionContext`，结合 sandbox 自动允许配置，调用 `detectUnreachableRules`。
   - 将结果格式化为带原因和修复建议的详情列表。

5. **综合检查入口 (`checkContextWarnings`)**
   - 使用 `Promise.all` 并行执行四项检查。
   - 返回 `ContextWarnings` 对象，包含四个可空的警告项。

## 具体技术实现

- **Token 估算**：Agent 描述使用 `roughTokenCountEstimation`（简单字符/4 heuristic）；MCP 工具优先使用模型相关的 `countMcpToolTokens`，失败时回退到同样 heuristic。
- **阈值常量**：
  - `MAX_MEMORY_CHARACTER_COUNT` 来自 `claudemd.js`
  - `AGENT_DESCRIPTIONS_THRESHOLD` 来自 `statusNoticeHelpers.js`
  - `MCP_TOOLS_THRESHOLD` 本地定义为 25,000
- **分组聚合**：MCP 工具通过 `split('__')[1]` 提取 server 名称，使用 `Map<string, {count, tokens}>` 聚合。
- **错误降级**：MCP token 计数失败时不中断，而是回退到字符估算，保证 doctor 命令的稳定性。

## 关键代码路径与文件引用

- 当前文件：`src/utils/doctorContextWarnings.ts`
- 被调用方：
  - `src/screens/Doctor.tsx`（Doctor 屏幕渲染警告列表）
  - `src/commands/doctor/doctor.tsx`（`/doctor` 命令）
- 依赖：
  - `src/services/tokenEstimation.js` → `roughTokenCountEstimation`
  - `src/Tool.js` → `Tool`, `ToolPermissionContext`
  - `src/tools/AgentTool/loadAgentsDir.js` → `AgentDefinitionsResult`
  - `src/utils/analyzeContext.js` → `countMcpToolTokens`
  - `src/utils/claudemd.js` → `getMemoryFiles`, `getLargeMemoryFiles`, `MAX_MEMORY_CHARACTER_COUNT`
  - `src/utils/model/model.js` → `getMainLoopModel`
  - `src/utils/permissions/permissionRuleParser.js` → `permissionRuleValueToString`
  - `src/utils/permissions/shadowedRuleDetection.js` → `detectUnreachableRules`
  - `src/utils/sandbox/sandbox-adapter.js` → `SandboxManager`
  - `src/utils/statusNoticeHelpers.js` → `AGENT_DESCRIPTIONS_THRESHOLD`, `getAgentDescriptionsTotalTokens`
  - `src/utils/stringUtils.js` → `plural`

## 依赖与外部交互

| 依赖 | 说明 |
|------|------|
| `analyzeContext.js` | MCP token 精确计数 |
| `claudemd.js` | 内存文件读取与大小过滤 |
| `sandbox-adapter.js` | sandbox 状态判断 |
| `statusNoticeHelpers.js` | Agent token 阈值与计算 |

## 风险、边界与改进建议

- **风险**：MCP 工具可能在 doctor 命令执行时尚未完全连接，导致 `mcpTools.length === 0` 而漏报。注释中已明确说明此限制。
- **边界**：`countMcpToolTokens` 依赖当前主循环模型，若模型切换后 token 计算方式不同，doctor 显示的结果可能滞后。
- **边界**：Agent 描述 token 估算使用简单 heuristic，与实际模型 tokenizer 存在偏差。
- **改进建议**：
  1. 为 MCP 工具增加“连接中”状态的提示，避免用户因未连接而误以为无 MCP 工具。
  2. 将 doctor 的上下文警告与状态栏的实时通知共享同一数据源，减少重复计算和阈值不一致。
  3. 对不可达规则检测增加“一键修复”建议的格式化输出，提升可操作性。
