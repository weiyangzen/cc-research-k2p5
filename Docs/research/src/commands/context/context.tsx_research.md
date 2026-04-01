# Research: src/commands/context/context.tsx

## 场景与职责

`src/commands/context/context.tsx` 是 `/context` 斜杠命令的**交互式实现**。当用户在 TUI（Ink/React 终端界面）中输入 `/context` 时，该模块被懒加载并执行，最终渲染出一个带 ANSI 颜色的上下文占用可视化面板。其核心目标是：

- **对齐 query.ts 的预处理逻辑**：在展示 token 占用前，先应用与真实 API 请求相同的消息变换（compact boundary、context collapse、microcompact），让用户看到“模型实际看到”的上下文，而非原始 REPL 历史。
- **提供可视化反馈**：通过 `ContextVisualization` 组件生成彩色网格图、分类占比、以及操作建议（suggestions）。

## 功能点目的

1. **`toApiView(messages)` — 预处理对齐**
   - 调用 `getMessagesAfterCompactBoundary` 剔除已被 compact 的消息。
   - 若 `CONTEXT_COLLAPSE` feature flag 开启，动态引入 `services/contextCollapse/operations.js` 的 `projectView()`，进一步折叠已总结的上下文区间。
2. **`microcompactMessages(apiView)` — 微压缩**
   - 对 API 视图再做一次 microcompact（基于时间或缓存编辑策略清除旧 tool result），得到更精确的待发送消息集。
3. **`analyzeContextUsage(...)` — Token 分析**
   - 调用核心分析函数，计算系统提示、工具定义、MCP 工具、自定义 agent、记忆文件、技能、消息体等各类别的 token 占用。
4. **`renderToAnsiString(...)` — 静态渲染输出**
   - 由于 Ink 的 `<Static>` 不支持同一棵树中存在多个实例，这里采用“渲染到字符串再交给 `onDone`”的 workaround，将 React 组件转成 ANSI 字符串后作为普通文本结果返回给 REPL。

## 具体技术实现

### 关键函数签名

```ts
export async function call(
  onDone: LocalJSXCommandOnDone,
  context: LocalJSXCommandContext,
): Promise<React.ReactNode>
```

- 符合 `LocalJSXCommandCall` 类型（定义于 `src/types/command.ts`）。
- 返回值固定为 `null`，实际输出通过 `onDone(output)` 回传。

### 数据流

```
messages (REPL 历史)
    ↓
toApiView()
    ├── getMessagesAfterCompactBoundary()
    └── projectView()  [CONTEXT_COLLAPSE 动态 require]
    ↓
apiView
    ↓
microcompactMessages(apiView)
    ↓
compactedMessages
    ↓
analyzeContextUsage(
      compactedMessages,
      mainLoopModel,
      async () => appState.toolPermissionContext,
      tools,
      appState.agentDefinitions,
      terminalWidth,          // process.stdout.columns || 80
      context,                // 完整 ToolUseContext（含 customSystemPrompt 等）
      undefined,              // mainThreadAgentDefinition
      apiView,                // original messages 用于 API usage 提取
    )
    ↓
ContextData
    ↓
<ContextVisualization data={data} />
    ↓
renderToAnsiString(...)
    ↓
onDone(output) → REPL 显示
```

### 动态特性

- **Context Collapse 门控**
  ```ts
  if (feature('CONTEXT_COLLAPSE')) {
    const { projectView } = require('../../services/contextCollapse/operations.js')
    view = projectView(view)
  }
  ```
  使用 `require` 而非顶层 `import`，确保外部构建（external build）在 DCE 阶段能完全剔除 `contextCollapse` 相关代码。

- **终端宽度适配**
  ```ts
  const terminalWidth = process.stdout.columns || 80
  ```
  该值传入 `analyzeContextUsage`，用于决定可视化网格的列数（窄屏 5 列，正常屏 10/20 列）。

## 关键代码路径与文件引用

| 路径 | 作用 |
|------|------|
| `src/commands/context/index.ts` | 懒加载入口，指向本文件。 |
| `src/commands.ts` | 命令注册与 `LocalJSXCommandContext` 类型导出。 |
| `src/components/ContextVisualization.tsx` | React 组件，接收 `ContextData` 渲染彩色网格与分类详情。 |
| `src/utils/staticRender.tsx` | 提供 `renderToAnsiString`，将 Ink/React 树渲染为 ANSI 字符串。 |
| `src/utils/analyzeContext.ts` | 核心分析器，产出 `ContextData`（~1380 行，含 token 计数、网格计算）。 |
| `src/services/compact/microCompact.ts` | `microcompactMessages()` 实现，含 time-based 与 cached microcompact 双路径。 |
| `src/utils/messages.ts` | `getMessagesAfterCompactBoundary()` 与消息规范化工具。 |
| `src/services/contextCollapse/operations.js` | `projectView()` 动态引入，用于上下文折叠（feature-gated）。 |
| `src/utils/contextSuggestions.ts` | 被 `ContextVisualization` 引用，生成操作建议（如“上下文即将满，请 /compact”）。 |

## 依赖与外部交互

- **上游输入**
  - `context.messages`：当前会话完整消息历史。
  - `context.options.mainLoopModel`：当前主循环模型名称。
  - `context.getAppState()`：获取 `AppState`，主要读取 `agentDefinitions`。
  - `feature('CONTEXT_COLLAPSE')` / `feature('CACHED_MICROCOMPACT')`：Bun bundle 级别的特性开关。
- **下游输出**
  - 通过 `onDone(output)` 向 REPL 输出 ANSI 字符串，无网络或磁盘 I/O。
- **外部库**
  - `react` / `ink`：UI 渲染（通过 `ContextVisualization` 间接依赖）。

## 风险、边界与改进建议

### 风险

1. **`renderToAnsiString` 的健壮性**
   - 该 workaround 依赖 `PassThrough` 流捕获 Ink 的非 TTY 输出，并提取第一帧（`extractFirstFrame`）。若 Ink 升级后输出帧格式变化，可能导致重复或截断。
2. **动态 `require` 的类型安全**
   - `require('../../services/contextCollapse/operations.js')` 使用 `as typeof import(...)` 做类型断言，若源文件路径或导出名变更，编译期无法捕获。
3. **与 query.ts 的同步漂移**
   - 注释明确说明本文件“mirrors query.ts's pre-API transforms”。若 query.ts 新增前置变换（如新的消息过滤或注入逻辑），而本文件未同步，会导致 `/context` 显示的 token 数与真实 API 请求不一致。

### 边界

- **非 headless 专用**：`context.tsx` 仅在交互式会话中可用（由 `index.ts` 的 `isEnabled` 保证）。
- **Ant-only 数据被渲染但可能隐藏**：`analyzeContextUsage` 返回的 `systemTools`、`systemPromptSections`、`messageBreakdown` 等字段在 `ContextVisualization` 中被 `process.env.USER_TYPE === 'ant'` 或硬编码的 `false` 条件控制显示，普通用户看不到详细拆解。

### 改进建议

1. **抽离 `toApiView` 为共享工具函数**
   - `toApiView` 的逻辑与 `context-noninteractive.ts` 中的 `collectContextData` 前半段几乎一致。可将其下沉到 `src/utils/contextView.ts`，保证 query.ts、context.tsx、context-noninteractive.ts 三处使用同一预处理管道，避免漂移。
2. **为 `renderToAnsiString` 增加快照测试**
   - 由于该路径是 Ink 静态渲染的关键 workaround，建议用已知 `ContextData` 做快照测试，捕获 Ink 或 `ContextVisualization` 变更带来的意外输出变化。
3. **减少 `analyzeContextUsage` 的参数复杂度**
   - 当前签名有 8 个参数，且最后几个常传 `undefined`。可考虑改为传入一个 options 对象，提升可读性并减少调用方出错概率。
