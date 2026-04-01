# PlanApprovalMessage.tsx 研究文档

> 文件路径：`/home/sansha/Github/claude-code-instructkr/src/components/messages/PlanApprovalMessage.tsx`  
> 研究日期：2026-04-01  
> 组件类型：React (Ink) 终端 UI 组件，经 React Compiler 编译输出

---

## 场景与职责

`PlanApprovalMessage.tsx` 是 Claude Code 多智能体（Agent Swarm）终端界面中的**计划审批消息渲染器**。在 Swarm 模式下，工作智能体（worker）在执行高权限操作前必须进入 "Plan Mode"：生成一份结构化计划文件，并通过邮箱系统向团队领导（leader）发送审批请求。该组件的职责是将这些**JSON 结构化的邮箱消息**转换为带有视觉语义（颜色、边框、图标）的终端 UI 元素，使用户能够直观地区分：

1. **计划审批请求**（worker → leader）：展示计划内容与文件路径。
2. **计划审批响应**（leader → worker）：展示批准或通过反馈。

此外，该文件还承担了一个**横向聚合职责**：`formatTeammateMessageContent` 作为 teammate 邮箱消息的通用格式化入口，将计划审批、关闭请求、任务分配、空闲通知、终止通知等多种消息类型统一折叠为单行摘要文本，供附件列表或消息预览使用。

---

## 功能点目的

### 1. 计划审批请求渲染 (`PlanApprovalRequestDisplay`)
- **目的**：当检测到 `type: 'plan_approval_request'` 的消息时，以 `planMode` 主题色（通常为紫/蓝色系）的圆角边框卡片形式展示。
- **展示内容**：
  - 标题：`Plan Approval Request from {request.from}`
  - 计划正文：`request.planContent`，通过 `<Markdown>` 组件渲染，支持 Markdown 语法、代码块高亮、表格等。
  - 元数据：`Plan file: {request.planFilePath}`，以 `dimColor` 弱化显示。

### 2. 计划审批响应渲染 (`PlanApprovalResponseDisplay`)
- **目的**：当检测到 `type: 'plan_approval_response'` 的消息时，根据 `approved` 布尔值渲染两种视觉状态：
  - **Approved**：`success` 绿色边框，标题带 `✓`，提示 "You can now proceed with implementation. Your plan mode restrictions have been lifted."
  - **Rejected**：`error` 红色边框，标题带 `✗`，若存在 `feedback` 则以虚线边框区域展示反馈文本，并提示用户修订计划后重新调用 `ExitPlanMode`。

### 3. 消息类型探测与分发 (`tryRenderPlanApprovalMessage`)
- **目的**：为调用方提供一个**零副作用的尝试渲染入口**。接收原始消息字符串 `content` 和发送者显示名 `senderName`。
- **行为**：
  - 先调用 `isPlanApprovalRequest(content)` 探测；命中则返回 `<PlanApprovalRequestDisplay />`。
  - 再调用 `isPlanApprovalResponse(content)` 探测；命中则返回 `<PlanApprovalResponseDisplay />`。
  - 均不命中则返回 `null`，让调用方继续尝试其他消息类型（如 Shutdown、TaskAssignment）。

### 4. 摘要生成 (`getPlanApprovalSummary`)
- **目的**：为需要纯文本摘要的场景（如附件列表、消息预览）提供紧凑描述。
- **输出示例**：
  - 请求：`[Plan Approval Request from alice]`
  - 批准：`[Plan Approved] You can now proceed with implementation`
  - 拒绝：`[Plan Rejected] Please add more test cases`

### 5. 空闲通知摘要 (`getIdleNotificationSummary`)
- **目的**：处理 `idle_notification` 类型消息的单行摘要，展示智能体空闲原因、已完成任务状态、以及最近一条 DM 摘要。
- **输出示例**：`Agent idle · Task T-42 resolved · Last DM: Fixed the bug`

### 6. 通用 teammate 内容格式化 (`formatTeammateMessageContent`)
- **目的**：作为 teammate 消息内容的**最终 fallback 格式化器**，按优先级尝试提取结构化摘要：
  1. Plan Approval Summary
  2. Shutdown Message Summary（来自 `ShutdownMessage.js`）
  3. Idle Notification Summary
  4. Task Assignment Summary（来自 `TaskAssignmentMessage.js`）
  5. `teammate_terminated` JSON 的 `message` 字段
  6. 若均不匹配，直接返回原始 `content`

---

## 具体技术实现

### 消息协议与数据结构

计划审批消息的类型定义和校验逻辑位于 `src/utils/teammateMailbox.ts`，采用 **Zod lazy schema** 实现运行时校验：

```ts
// PlanApprovalRequestMessageSchema (teammateMailbox.ts:684)
z.object({
  type: z.literal('plan_approval_request'),
  from: z.string(),
  timestamp: z.string(),
  planFilePath: z.string(),
  planContent: z.string(),
  requestId: z.string(),
})

// PlanApprovalResponseMessageSchema (teammateMailbox.ts:702)
z.object({
  type: z.literal('plan_approval_response'),
  requestId: z.string(),
  approved: z.boolean(),
  feedback: z.string().optional(),
  timestamp: z.string(),
  permissionMode: PermissionModeSchema().optional(),
})
```

解析函数 `isPlanApprovalRequest` / `isPlanApprovalResponse` 的实现模式为：
1. `try { jsonParse(messageText) } catch { return null }` — 先尝试 JSON 解析。
2. 将解析结果传入对应的 Zod `safeParse()`。
3. 仅当 `result.success` 为真时返回强类型对象，否则返回 `null`。

这种设计确保了**非 JSON 内容或格式不符的 JSON 不会抛出异常**，调用方可以安全地链式尝试多种消息类型。

### UI 渲染技术细节

组件基于 [Ink](https://github.com/vadimdemedes/ink) 构建，使用 `Box` 进行布局，`Text` 进行文本样式控制：

| 元素 | 组件/属性 | 说明 |
|------|-----------|------|
| 外容器 | `<Box flexDirection="column" marginY={1}>` | 垂直排列，上下留 1 行间距 |
| 边框卡片 | `<Box borderStyle="round" borderColor="...">` | `round` 为圆角边框；颜色根据语义切换 |
| 请求色 | `borderColor="planMode"` / `color="planMode"` | 对应计划模式主题色 |
| 批准色 | `borderColor="success"` / `color="success"` | 绿色系 |
| 拒绝色 | `borderColor="error"` / `color="error"` | 红色系 |
| 内容区 | `borderStyle="dashed"` + `borderLeft={false} borderRight={false}` | 仅保留上下虚线，形成内容分隔带 |
| Markdown | `<Markdown>{request.planContent}</Markdown>` | 支持完整 Markdown 渲染管线 |

**关于 Markdown 渲染**：`Markdown` 组件（`src/components/Markdown.tsx`）内部基于 `marked` 的 `lexer` 实现，具备以下特性：
- **Token 缓存**：模块级 LRU 缓存（上限 500 条），以内容 hash 为键，避免虚拟滚动时重复解析。
- **快速路径**：若内容中不含 Markdown 语法标记（通过正则 `MD_SYNTAX_RE` 判断），跳过 `marked.lexer`，直接构造单段 paragraph token。
- **语法高亮**：通过 `Suspense` + `use(getCliHighlightPromise())` 异步加载 CLI 高亮器；若用户关闭高亮则直接渲染 ANSI。
- **XML 标签剥离**：在 lex 前调用 `stripPromptXMLTags`，防止内部 XML 标签干扰 Markdown 解析。

### React Compiler 编译痕迹

源码中未显式使用 `useMemo` 或 `memo`，但编译后的产物（如 `UserTeammateMessage.tsx` 的编译输出）显示项目启用了 **React Compiler**。`PlanApprovalMessage.tsx` 源码目前仍以手写 JSX 为主，但同项目其他文件已出现 `_c(N)` 缓存数组模式。可以推断该文件若被重新编译，也会生成类似的自动 memoization 代码。

### `formatTeammateMessageContent` 的级联逻辑

该函数是一个**硬编码的优先级链**：

```
planSummary → shutdownSummary → idleNotification → taskAssignmentSummary
→ teammate_terminated → raw content
```

每一步都通过对应的 `isXxx(content)` 或 `getXxxSummary(content)` 进行探测。这种设计的好处是**集中管理 teammate 消息的文本化策略**；坏处是任何新增消息类型都需要修改此文件，形成隐式依赖。

---

## 关键代码路径与文件引用

### 直接调用方

1. **`src/components/messages/UserTeammateMessage.tsx`**
   - 在 `parseTeammateMessages()` 解析 XML 标签（`<teammate-message teammate_id="...">...</teammate-message>`）后，对每个消息内容依次尝试：
     - `tryRenderPlanApprovalMessage(msg.content, displayName)`
     - `tryRenderShutdownMessage(msg.content)`
     - `tryRenderTaskAssignmentMessage(msg.content)`
   - 若命中则直接返回对应 React 元素，跳过默认的纯文本渲染。

2. **`src/components/messages/AttachmentMessage.tsx`**
   - 处理 `attachment.type === 'teammate_mailbox'` 时，对 `visibleMessages` 遍历：
     - 先过滤掉 `idle_notification`、`teammate_terminated`、`shutdown_approved`。
     - 再调用 `tryRenderPlanApprovalMessage(msg_0.text, msg_0.from)`。
     - 对于未命中的消息，调用 `formatTeammateMessageContent(msg_0.text)` 获取摘要文本，再交给 `TeammateMessageContent` 渲染。

### 上游依赖

| 导入符号 | 来源文件 | 作用 |
|----------|----------|------|
| `Markdown` | `src/components/Markdown.tsx` | 渲染计划内容的 Markdown |
| `Box`, `Text` | `src/ink.js` | Ink UI 基础组件 |
| `jsonParse` | `src/utils/slowOperations.ts` | 带慢操作监控的 `JSON.parse` |
| `isPlanApprovalRequest`, `isPlanApprovalResponse`, `isIdleNotification` 等 | `src/utils/teammateMailbox.ts` | 消息类型解析与类型定义 |
| `getShutdownMessageSummary` | `./ShutdownMessage.tsx` | 关闭消息摘要 |
| `getTaskAssignmentSummary` | `./TaskAssignmentMessage.tsx` | 任务分配摘要 |

### 下游影响

- 若 `tryRenderPlanApprovalMessage` 返回非 null，则调用方**完全接管该消息的渲染**，不再显示发送者前缀（如 `@alice>`）和默认的文本气泡。这意味着计划审批消息在视觉上与普通 teammate 消息是**互斥的、独立的卡片**。
- `formatTeammateMessageContent` 的返回值直接影响 `AttachmentMessage.tsx` 中普通 teammate 消息的显示文本，错误地修改该函数会导致附件列表中的摘要失真。

---

## 依赖与外部交互

### 运行时依赖

- **Ink (`src/ink.js`)**：提供终端渲染能力。`Box` 的 `borderStyle`、`borderColor`、`paddingX`、`paddingY`、`marginY` 等属性均为 Ink 的 flexbox 布局系统的一部分。
- **`marked`（间接）**：通过 `Markdown` 组件引入，用于解析 `planContent`。
- **Zod（间接）**：通过 `teammateMailbox.ts` 引入，用于运行时消息结构校验。

### 数据流交互

1. **Worker 发送请求**：某 worker 智能体调用工具或代码逻辑，构造 `PlanApprovalRequestMessage`，通过 `writeToMailbox()` 写入 leader 的 inbox 文件（`~/.claude/teams/{team}/inboxes/{leader}.json`）。
2. **Leader 读取并渲染**：leader 进程的 UI 层读取 inbox，将消息内容传入 `tryRenderPlanApprovalMessage`，渲染为请求卡片。
3. **Leader 发送响应**：leader 在 UI 或代码中批准/拒绝，构造 `PlanApprovalResponseMessage`，写回 worker 的 inbox。
4. **Worker 读取响应**：worker 进程的 UI 层通过同一组件渲染响应卡片，并解除 plan mode 限制。

### 环境开关

- `isAgentSwarmsEnabled()`：在 `AttachmentMessage.tsx` 中控制 `teammate_mailbox` 附件是否被处理。若 Swarm 功能关闭，整个邮箱附件渲染路径不会进入，`PlanApprovalMessage` 也不会被调用。

---

## 风险、边界与改进建议

### 风险

1. **`formatTeammateMessageContent` 的聚合膨胀风险**  
   该函数目前耦合了 5 种消息类型的处理逻辑（Plan、Shutdown、Idle、TaskAssignment、Terminated）。随着 Swarm 功能扩展，每新增一种结构化消息都需要修改此文件，极易导致：
   - 循环依赖（若新消息类型的摘要函数需要反向导入此文件）。
   - 优先级冲突（后添加的类型可能被前面的类型误拦截，或反之）。

2. **`senderName` 与 `response.from` 的潜在不一致**  
   `PlanApprovalResponseDisplay` 接收 `senderName` prop 用于显示 "Approved/Rejected by {senderName}"，但 `PlanApprovalResponseMessage` 本身也包含 `from` 字段。调用方 `AttachmentMessage.tsx` 传入的是 `msg_0.from`，而 `UserTeammateMessage.tsx` 传入的是 `displayName`（对 `leader` 有特殊处理）。虽然当前两者通常一致，但接口设计留下了**数据源二义性**。

3. **Markdown 渲染的性能边界**  
   `planContent` 可能包含大段文本（如多文件修改计划）。`Markdown` 组件虽有 token 缓存，但首次渲染仍需 `marked.lexer` + `formatToken` + 可能的语法高亮异步加载。若计划内容超过数千行，可能在低端终端造成可感知的渲染延迟。

4. **Zod Schema 的懒加载与错误吞没**  
   `teammateMailbox.ts` 使用 `lazySchema` 包裹 Zod schema。虽然这避免了模块加载时的循环依赖，但 `isPlanApprovalRequest` 内部的 `try-catch` 会**静默吞掉所有解析错误**（包括 schema 本身的异常），导致调试困难。

### 边界情况

- **非 JSON 内容**：`tryRenderPlanApprovalMessage` 对纯文本内容返回 `null`，调用方会正常降级到默认文本渲染。
- **JSON 但类型不匹配**：同样返回 `null`，不会误拦截其他 JSON 消息（如 `task_completed`）。
- **Rejected 但无 feedback**：`response.feedback` 为 optional，UI 中通过条件渲染 `{response.feedback && (...)}` 处理，不会显示空反馈框。
- **Idle Notification 的 `completedTaskId` 与 `summary` 同时缺失**：`getIdleNotificationSummary` 会退化为仅输出 `Agent idle`。

### 改进建议

1. **将 `formatTeammateMessageContent` 重构为注册表模式**  
   建议引入一个 `TeammateMessageFormatterRegistry`，允许各消息类型模块（如 `ShutdownMessage.tsx`、`TaskAssignmentMessage.tsx`）自行注册摘要提取器。`PlanApprovalMessage.tsx` 只注册自己的 Plan Approval 处理器，从而消除中心化的修改点。

2. **统一 `senderName` 来源**  
   建议移除 `PlanApprovalResponseDisplay` 的 `senderName` prop，改为直接使用 `response.from`。若需要显示名映射（如 `leader` 特殊处理），应在消息构造阶段或 `teammateMailbox.ts` 的解析层完成，而非在 UI 渲染层传入。

3. **在请求卡片中展示 `requestId`**  
   当前 `PlanApprovalRequestDisplay` 未展示 `requestId`。在调试多智能体并发请求时，将 `requestId` 以 `dimColor` 形式附在卡片角落（如右下角）可显著提升可观测性。

4. **将 `getIdleNotificationSummary` 迁移至更合适的位置**  
   该函数与 Plan Approval 无直接语义关联，当前放在 `PlanApprovalMessage.tsx` 中属于**文件职责漂移**。建议将其移至 `teammateMailbox.ts`（作为 `IdleNotificationMessage` 的伴生工具函数）或新建 `IdleNotificationMessage.tsx`。

5. **为 `planContent` 增加长度截断或折叠机制**  
   若 `planContent` 超过一定阈值（如 100 行），可在 `PlanApprovalRequestDisplay` 中仅渲染前 N 行，并提供 "展开" 提示（类似项目中已有的 `CtrlOToExpand` 模式），避免大计划阻塞终端视图。

6. **增强解析错误的可观测性**  
   建议在 `isPlanApprovalRequest` / `isPlanApprovalResponse` 的 `catch` 块中，对**明显是计划审批消息但 schema 校验失败**的情况（如 `parsed.type === 'plan_approval_request'` 但缺少字段）输出 `logForDebugging` 或 `console.warn`，以便在 schema 演进时快速定位兼容性问题。
