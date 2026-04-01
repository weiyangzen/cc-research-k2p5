# Research: src/commands/context/context-noninteractive.ts

## 场景与职责

`src/commands/context/context-noninteractive.ts` 是 `/context` 命令的**非交互式实现**，同时还是 **SDK `get_context_usage` 控制请求的共享数据源**。它面向两类场景：

1. **Headless / `--print` 模式**：用户通过 CLI 的 `--print` 运行 `/context` 时，输出纯 Markdown 表格。
2. **SDK 控制请求**：`src/cli/print.ts` 导入并调用 `collectContextData()`，为外部 SDK 提供结构化的上下文占用数据（非 UI 字符串）。

因此，该文件具有**双重身份**：既是本地命令实现（`call` 函数），也是跨模块复用的数据收集 API（`collectContextData` 函数）。

## 功能点目的

1. **`collectContextData()` — 共享数据收集**
   - 与 `context.tsx` 一样，先对消息做 `getMessagesAfterCompactBoundary` + `projectView`（若 `CONTEXT_COLLAPSE` 开启）+ `microcompactMessages` 三重预处理，确保 token 计数与真实 API 请求对齐。
   - 调用 `analyzeContextUsage` 生成 `ContextData`。
   - 注释明确说明其设计意图：*“Mirrors query.ts's pre-API transforms so the token count reflects what the model actually sees.”*
2. **`call()` — 非交互式命令入口**
   - 复用 `collectContextData()`，将结果交给 `formatContextAsMarkdownTable()`，生成 Markdown 表格文本，包装为 `{ type: 'text', value: string }` 返回。
3. **`formatContextAsMarkdownTable()` — 纯文本格式化**
   - 将 `ContextData` 中的分类、模型信息、MCP 工具、系统工具（ant-only）、记忆文件、技能、消息拆解（ant-only）等逐行格式化为 Markdown 表格或列表。
   - 同样支持 `CONTEXT_COLLAPSE` 状态摘要（collapsed spans、staged spans、error/idle 统计）。

## 具体技术实现

### 类型与签名

```ts
type CollectContextDataInput = {
  messages: Message[]
  getAppState: () => AppState
  options: {
    mainLoopModel: string
    tools: Tools
    agentDefinitions: AgentDefinitionsResult
    customSystemPrompt?: string
    appendSystemPrompt?: string
  }
}

export async function collectContextData(
  context: CollectContextDataInput,
): Promise<ContextData>

export async function call(
  _args: string,
  context: ToolUseContext,
): Promise<{ type: 'text'; value: string }>
```

- `call` 的签名符合 `LocalCommandCall`（定义于 `src/types/command.ts`）。
- `collectContextData` 的输入类型是 `CollectContextDataInput`，但 `src/cli/print.ts` 实际传入的是一个 `ToolUseContext` 兼容对象（因为 `ToolUseContext` 包含 `messages`、`getAppState`、`options` 等字段）。

### 数据流

```
ToolUseContext (来自 headless 执行器或 SDK)
    ↓
collectContextData()
    ├── getMessagesAfterCompactBoundary(messages)
    ├── projectView() [CONTEXT_COLLAPSE 动态 require]
    ├── microcompactMessages(apiView)
    ├── getAppState() → appState.toolPermissionContext
    └── analyzeContextUsage(
          compactedMessages,
          mainLoopModel,
          async () => appState.toolPermissionContext,
          tools,
          agentDefinitions,
          undefined,           // terminalWidth（非交互式不需要）
          { options: { customSystemPrompt, appendSystemPrompt } } as Pick<ToolUseContext, 'options'>,
          undefined,           // mainThreadAgentDefinition
          apiView,             // original messages
        )
    ↓
ContextData
    ↓
formatContextAsMarkdownTable(data)
    ↓
{ type: 'text', value: markdown }
```

### Ant-only 门控

多处使用 `process.env.USER_TYPE === 'ant'` 控制是否输出内部调试信息：

- `System Tools` 详细表格
- `System Prompt Sections` 详细表格
- `Message Breakdown`（tool calls、results、attachments、assistant/user messages 拆分）
- `Deferred builtin tools` 列表

这些在普通用户构建中会被完全跳过，减少输出噪音。

### Context Collapse 状态摘要

当 `feature('CONTEXT_COLLAPSE')` 开启且 `isContextCollapseEnabled()` 返回 true 时，输出头部会追加一行：

```markdown
**Context strategy:** collapse (X spans summarized, Y staged)
```

并可能追加错误统计或空闲警告。该逻辑与 `context.tsx` / `ContextVisualization.tsx` 中的 `CollapseStatus` 组件保持文案一致。

## 关键代码路径与文件引用

| 路径 | 作用 |
|------|------|
| `src/commands/context/index.ts` | 注册 `contextNonInteractive` 命令，懒加载指向本文件。 |
| `src/cli/print.ts` | 导入 `collectContextData` 用于 SDK `get_context_usage` 控制请求。 |
| `src/utils/analyzeContext.ts` | 核心分析器，返回 `ContextData`。 |
| `src/services/compact/microCompact.ts` | `microcompactMessages()` 实现。 |
| `src/utils/messages.ts` | `getMessagesAfterCompactBoundary()`。 |
| `src/utils/format.ts` | `formatTokens()` — 将原始 token 数格式化为紧凑可读字符串（如 `12.3k`）。 |
| `src/utils/settings/constants.ts` | `getSourceDisplayName()` — 将 `SettingSource` 映射为 `User`/`Project`/`Local` 等显示名。 |
| `src/utils/stringUtils.ts` | `plural()` — 用于 collapse 摘要中的单复数（span/spans、spawn/spawns）。 |
| `src/services/contextCollapse/index.js` | 动态引入 `getStats` / `isContextCollapseEnabled`（feature-gated）。 |
| `src/services/contextCollapse/operations.js` | 动态引入 `projectView`（feature-gated）。 |

## 依赖与外部交互

- **上游输入**
  - `ToolUseContext`：由 headless 执行器（`src/cli/print.ts` 的 `runHeadless`）或 REPL 的本地命令调度器传入。
  - `feature('CONTEXT_COLLAPSE')`：Bun bundle 特性开关。
  - `process.env.USER_TYPE`：运行时环境变量，决定 ant-only 输出。
- **下游输出**
  - `call()` 返回 `LocalCommandResult`（`{ type: 'text', value: ... }`），最终写入 stdout。
  - `collectContextData()` 返回 `ContextData`，被 `src/cli/print.ts` 消费后可能序列化为 JSON 返回给 SDK。
- **无直接网络/磁盘 I/O**：所有文件系统或网络访问均下沉到 `analyzeContextUsage` 及其子调用（如 token 计数 API、读取 CLAUDE.md 等）。

## 风险、边界与改进建议

### 风险

1. **`collectContextData` 作为公共 API 的稳定性**
   - `src/cli/print.ts` 直接导入 `collectContextData`。若本文件修改其签名（如新增必填字段、重命名类型），会导致 SDK 控制请求崩溃。该函数目前无显式接口约束，仅靠 TypeScript 类型隐式兼容。
2. **`ToolUseContext` 的类型擦除与强制转换**
   - 代码中将 `{ options: { customSystemPrompt, appendSystemPrompt } }` 强制 `as Pick<ToolUseContext, 'options'>`，注释说明 `analyzeContextUsage` 实际只读取这两个字段，但签名声明了完整的 `Pick<ToolUseContext, 'options'>`。这种类型体操增加了维护成本，且可能在 `ToolUseContext['options']` 扩展后产生运行时/编译时错配。
3. **与 `context.tsx` 的代码重复**
   - `collectContextData` 中的预处理逻辑（`getMessagesAfterCompactBoundary` → `projectView` → `microcompactMessages`）与 `context.tsx` 的 `toApiView` 几乎一致。任何对 query.ts 预处理管道的调整都需要同时修改两处，容易遗漏。
4. **动态 `require` 的路径漂移**
   - `require('../../services/contextCollapse/...')` 使用相对路径字符串。若目录结构重构（如 services 迁移到 packages），编译器无法捕获这些字符串错误。

### 边界

- **终端宽度固定为 `undefined`**：非交互式场景没有真实终端宽度，`analyzeContextUsage` 的网格计算会回退到默认列数（通常 10 列）。由于最终输出是 Markdown 表格而非网格，网格数据实际上被丢弃，仅表格部分被使用。
- **不支持颜色/ANSI**：`call()` 返回纯 Markdown 文本，所有颜色信息（`ContextData.categories[].color`）被忽略。若未来需要在 rich terminal 下输出带色文本，需要额外格式化层。

### 改进建议

1. **将 `collectContextData` 提升为正式公共 API**
   - 建议将其迁移到 `src/utils/collectContextData.ts` 或类似位置，并导出稳定的类型接口。`context.tsx`、`context-noninteractive.ts`、`src/cli/print.ts` 均引用该单一来源，消除重复并明确契约。
2. **统一 `toApiView` 预处理函数**
   - 将 `toApiView` 逻辑（含 `CONTEXT_COLLAPSE` 动态 require）下沉为共享工具函数，供 query.ts、context.tsx、context-noninteractive.ts 共同调用，确保“模型实际看到的内容”在三处严格一致。
3. **为 `collectContextData` 增加单元测试**
   - 当前仓库中未找到针对本文件或 `collectContextData` 的测试。建议添加 mock 测试：
     - 验证 `feature('CONTEXT_COLLAPSE')` 开关是否正确控制 `projectView` 的调用。
     - 验证 `formatContextAsMarkdownTable` 在 `process.env.USER_TYPE !== 'ant'` 时不会输出 ant-only 章节。
     - 验证返回的 Markdown 包含预期的分类行（System prompt、Messages、Free space 等）。
4. **减少 `as Pick<ToolUseContext, 'options'>` 强制转换**
   - 可修改 `analyzeContextUsage` 的签名，将 `toolUseContext` 参数拆分为更细粒度的可选对象（如 `{ customSystemPrompt?: string; appendSystemPrompt?: string }`），从而消除调用方的类型断言。
