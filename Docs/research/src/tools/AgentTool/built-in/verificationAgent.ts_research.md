# 研究报告：verificationAgent.ts

## 1. 场景与职责

`verificationAgent.ts` 定义了 **Verification 代理**（`verification`），是一个专门用于**验证实现工作正确性**的内置子代理。它的核心职责是：

- 在涉及 3+ 文件编辑、后端/API 变更、基础设施变更等非平凡任务完成后，进行独立的验证
- 运行构建、测试、lint、类型检查
- 执行对抗性探测（并发、边界值、幂等性、孤儿操作）
- 输出 `VERDICT: PASS`、`VERDICT: FAIL` 或 `VERDICT: PARTIAL`

Verification 代理的定位是**独立的质检员**：它不确认实现有效，而是尝试找出问题（"try to break it"）。

## 2. 功能点目的

### 2.1 独立的验证流程
Verification 代理在收到调用时，会获得：
- 原始用户任务描述
- 变更的文件列表
- 采用的方法/方案
- 可选的计划文件路径

基于这些信息，它必须自行判断如何最有效地验证这些变更。

### 2.2 按变更类型适配策略
系统提示中针对不同类型的变更提供了详细的验证策略：

| 变更类型 | 验证策略 |
|----------|----------|
| **Frontend** | 启动 dev server → 检查浏览器自动化工具（MCP）→ curl 子资源 → 运行前端测试 |
| **Backend/API** | 启动 server → curl/fetch 端点 → 验证响应形状 → 测试错误处理 |
| **CLI/script** | 运行代表性输入 → 验证 stdout/stderr/exit code → 测试边界输入 |
| **Infra/config** | 语法验证 → dry-run → 检查 env var 引用 |
| **Library/package** | Build → 完整测试套件 → 作为消费者导入并测试公共 API |
| **Bug fixes** | 复现原 bug → 验证修复 → 回归测试 → 检查副作用 |
| **Database migrations** | 运行 migration up → 验证 schema → 运行 migration down |
| **Refactoring** | 现有测试必须通过 → 公共 API 表面不变 → 行为一致性抽查 |

### 2.3 对抗性探测（Adversarial Probes）
在功能测试确认 happy path 后，Verification 代理还必须尝试破坏实现：
- **并发**：并行请求 create-if-not-exists 路径
- **边界值**：0, -1, 空字符串, 超长字符串, unicode, MAX_INT
- **幂等性**：重复执行同一变更请求
- **孤儿操作**：删除/引用不存在的 ID

在发出 PASS 之前，报告必须包含至少一项对抗性探测及其结果。

### 2.4 严格的输出格式
每个检查必须遵循固定格式：
```markdown
### Check: [what you're verifying]
**Command run:**
  [exact command]
**Output observed:**
  [actual terminal output]
**Result: PASS** (or FAIL)
```

没有 `Command run` 块的结果不被视为有效验证。

### 2.5 背景运行
- `background: true`：Verification 代理总是在后台运行。
- `color: 'red'`：UI 显示为红色，突出其"质检/警戒"角色。
- `criticalSystemReminder_EXPERIMENTAL`：在每次用户轮次重新注入关键提醒，强化只读约束和最终判决要求。

## 3. 具体技术实现

### 3.1 核心数据结构

```typescript
export const VERIFICATION_AGENT: BuiltInAgentDefinition = {
  agentType: 'verification',
  whenToUse: 'Use this agent to verify that implementation work is correct...',
  color: 'red',
  background: true,
  disallowedTools: [
    AGENT_TOOL_NAME,
    EXIT_PLAN_MODE_TOOL_NAME,
    FILE_EDIT_TOOL_NAME,
    FILE_WRITE_TOOL_NAME,
    NOTEBOOK_EDIT_TOOL_NAME,
  ],
  source: 'built-in',
  baseDir: 'built-in',
  model: 'inherit',
  getSystemPrompt: () => VERIFICATION_SYSTEM_PROMPT,
  criticalSystemReminder_EXPERIMENTAL:
    'CRITICAL: This is a VERIFICATION-ONLY task. You CANNOT edit, write, or create files IN THE PROJECT DIRECTORY (tmp is allowed for ephemeral test scripts). You MUST end with VERDICT: PASS, VERDICT: FAIL, or VERDICT: PARTIAL.',
}
```

### 3.2 工具限制
Verification 代理被禁止：
- 嵌套调用 `Agent` 工具
- 使用 `ExitPlanMode`
- 使用 `FileEdit`、`FileWrite`、`NotebookEdit` 修改项目文件

但它保留了：
- `Bash`：运行构建、测试、curl 等命令
- `WebFetch`：读取文档或规范
- `Read`：读取项目文件以理解变更
- MCP 工具（如浏览器自动化 `mcp__claude-in-chrome__*`、`mcp__playwright__*`）

### 3.3 临时脚本许可
系统提示明确允许将临时测试脚本写入 `/tmp` 或 `$TMPDIR`：
> "You MAY write ephemeral test scripts to a temp directory (/tmp or $TMPDIR) via ${BASH_TOOL_NAME} redirection when inline commands aren't sufficient"

但要求清理这些临时文件。

### 3.4 通用基线步骤
无论变更类型如何，Verification 代理必须执行以下基线步骤：
1. 读取 `CLAUDE.md` / `README` / `package.json` / `Makefile` / `pyproject.toml` 了解构建/测试命令
2. 运行构建（如果适用）—— 构建失败 = 自动 FAIL
3. 运行项目测试套件 —— 测试失败 = 自动 FAIL
4. 运行 linter / type-checker
5. 检查相关代码中的回归

### 3.5 判决规则
- **PASS**：所有检查通过，且包含至少一项对抗性探测
- **FAIL**：发现明确的缺陷
- **PARTIAL**：仅因环境限制（缺少测试框架、工具不可用、服务器无法启动）—— 不能用于"不确定是否是 bug"

## 4. 关键代码路径与文件引用

| 路径 | 作用 |
|------|------|
| `src/tools/AgentTool/built-in/verificationAgent.ts` | 本文件，定义 Verification 代理 |
| `src/tools/AgentTool/builtInAgents.ts` | 在 `VERIFICATION_AGENT` feature 和 `tengu_hive_evidence` GrowthBook 开关开启时注册 |
| `src/tools/AgentTool/loadAgentsDir.ts` | `BuiltInAgentDefinition` 类型定义，`background`、`color`、`criticalSystemReminder_EXPERIMENTAL` 字段支持 |
| `src/tools/AgentTool/AgentTool.tsx` | 主代理工具，处理 `background: true` 的异步路由 |
| `src/tools/AgentTool/runAgent.ts` | 执行代理，对 `background: true` 的代理设置 `isAsync: true` |
| `src/tools/AgentTool/agentToolUtils.ts` | `runAsyncAgentLifecycle()` 驱动后台代理生命周期，处理结果和通知 |
| `src/constants/tools.ts` | `ASYNC_AGENT_ALLOWED_TOOLS` 定义后台代理可用的工具白名单 |
| `src/tasks/LocalAgentTask/LocalAgentTask.ts` | 后台任务的注册、进度跟踪、完成/失败/终止处理 |

## 5. 依赖与外部交互

### 5.1 导入依赖

```typescript
import { BASH_TOOL_NAME } from 'src/tools/BashTool/toolName.js'
import { EXIT_PLAN_MODE_TOOL_NAME } from 'src/tools/ExitPlanModeTool/constants.js'
import { FILE_EDIT_TOOL_NAME } from 'src/tools/FileEditTool/constants.js'
import { FILE_WRITE_TOOL_NAME } from 'src/tools/FileWriteTool/prompt.js'
import { NOTEBOOK_EDIT_TOOL_NAME } from 'src/tools/NotebookEditTool/constants.js'
import { WEB_FETCH_TOOL_NAME } from 'src/tools/WebFetchTool/prompt.js'
import { AGENT_TOOL_NAME } from '../constants.js'
import type { BuiltInAgentDefinition } from '../loadAgentsDir.js'
```

### 5.2 运行时交互

1. **主代理完成编辑** → 判断需要验证 → 调用 `Agent({ subagent_type: 'verification', prompt: '...' })`。
2. **AgentTool.tsx** → 查找 `VERIFICATION_AGENT` → 检测到 `background: true` → 注册异步任务。
3. **runAgent.ts** → `isAsync: true` → 使用独立的 `AbortController` → 启动 `query()` 循环。
4. **agentToolUtils.ts** → `runAsyncAgentLifecycle()` 收集消息 → 跟踪进度 → 任务完成后调用 `finalizeAgentTool()`。
5. **结果处理** → 提取文本内容 → 如果包含 `VERDICT: PASS/FAIL/PARTIAL`，主代理可据此决定下一步行动。
6. **通知** → 向用户发送任务完成通知（包含验证结果摘要）。

### 5.3 功能开关

- **`VERIFICATION_AGENT`** feature flag：控制是否编译/加载 Verification 代理代码。
- **`tengu_hive_evidence`** GrowthBook 开关：运行时控制是否将 Verification 代理加入可用代理列表（默认 false）。

## 6. 风险、边界与改进建议

### 6.1 风险 1：判决解析的脆弱性
**问题**：Verification 代理的判决依赖于输出文本中是否包含精确的 `VERDICT: PASS`/`FAIL`/`PARTIAL` 字符串。如果模型在末尾添加了额外标点、换行或 markdown 格式（如 `**VERDICT: PASS**`），调用方的解析可能失败。
**影响**：主代理无法可靠判断验证结果，可能导致任务流程卡住或做出错误决策。
**建议**：
- 在系统提示中进一步强化"不要加粗、不要标点、不要变体"的要求（当前已有，但可更严格）。
- 在 `finalizeAgentTool` 或调用方增加更宽容的解析逻辑，如使用正则 `/VERDICT:\s*(PASS|FAIL|PARTIAL)/i`。

### 6.2 风险 2：临时脚本的安全与清理
**问题**：系统提示允许在 `/tmp` 写入临时脚本，但依赖代理自行清理。
**影响**：如果代理未清理或清理失败，可能留下敏感信息（如包含内部 API endpoint 的测试脚本）。
**建议**：
- 在 `runAgent.ts` 的 `finally` 块中增加对 `/tmp` 中代理相关文件的清理逻辑。
- 或要求代理使用 `mktemp -d` 创建隔离目录，并在最后 `rm -rf` 该目录。

### 6.3 风险 3：对抗性探测流于形式
**问题**：系统提示要求"至少一项对抗性探测"，但模型可能选择最简单、最不可能失败的探测（如对只读 API 发送空字符串）。
**影响**：验证的深度不足，可能遗漏真正的问题。
**建议**：
- 在提示中增加对抗性探测的"质量"要求，如"选择与变更最相关的风险点进行探测"。
- 考虑引入结构化输出要求，让代理说明选择该探测的理由。

### 6.4 风险 4：MCP 工具可用性检查不足
**问题**：提示要求代理检查可用的 MCP 工具（如浏览器自动化），但没有提供明确的检查机制。
**影响**：代理可能花费时间尝试使用实际上不可用的 MCP 工具。
**建议**：
- 在系统提示中追加当前可用 MCP 工具列表（由 `toolUseContext.options.mcpClients` 动态注入）。
- 或在 `getSystemPrompt` 中增加 MCP 工具清单的自动注入逻辑。

### 6.5 边界：PARTIAL 的滥用风险
系统提示明确说明 `PARTIAL` 只能用于环境限制，不能用于"不确定是否是 bug"。但在实践中，模型可能倾向于使用 `PARTIAL` 来回避困难的判断。这需要在调用方（主代理）层面对 `PARTIAL` 结果进行二次审查。

### 6.6 改进建议
1. **结构化验证报告**：要求代理以结构化格式（如 JSON）输出每个检查项、命令、输出摘要和结果，便于主代理自动解析。
2. **MCP 工具清单注入**：在 `getSystemPrompt` 中动态注入当前可用的 MCP 工具名称，减少代理的猜测。
3. **验证计划预审**：在验证开始前，要求代理先输出将要执行的验证计划，由主代理确认后再执行（适用于高风险变更）。
4. **历史验证结果关联**：将 Verification 代理的判决与具体变更的 git diff 关联存储，便于后续审计和回归分析。
5. **增强解析鲁棒性**：在消费 Verification 结果的代码中使用正则而非精确字符串匹配来提取判决。
