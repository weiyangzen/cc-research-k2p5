# 研究文档：src/utils/messages.ts

> 研究范围：代码、脚本、配置、测试及必要实现上下文  
> 目标文件：src/utils/messages.ts  
> 文件规模：~5,512 行，TypeScript  
> 研究日期：2026-04-01

---

## 1. 场景与职责

`src/utils/messages.ts` 是 Claude Code 核心消息基础设施的“中央工厂与整形车间”。它处于 **数据层（内部消息状态）** 与 **API 层（Anthropic SDK / Bedrock）** 以及 **UI 层（Ink/React 终端渲染）** 的交汇点，承担以下职责：

1. **消息构造（Factory）**：为对话中的各种角色（user、assistant、system、progress）提供统一的构造函数，确保消息对象具备符合下游消费方要求的结构、UUID、时间戳与元数据。
2. **消息规范化（Normalization）**：在每次调用 API 前执行 `normalizeMessagesForAPI`，将内部富状态消息列表（含 virtual、attachment、progress、system 等类型）转换为 API 可接受的纯 `user | assistant` 序列。
3. **UI 预处理（Presentation Prep）**：提供 `normalizeMessages`、`reorderMessagesInUI`、`buildMessageLookups` 等函数，为 React/Ink 组件提供 O(1) 查询能力，避免渲染时的 O(n²) 扫描。
4. **流式事件处理（Streaming Adapter）**：`handleMessageFromStream` 将 API 返回的 SSE/流式事件增量映射为内部消息更新，管理 `streamingToolUses`、`streamingThinking`、`streamingText` 等过渡状态。
5. **Prompt 工程修复（Prompt Surgery）**：文件中包含大量针对模型行为缺陷的 prompt 级补丁，例如 tool-reference  sibling 重定位、system-reminder smoosh、thinking 孤儿块过滤、tool_use/tool_result 配对修复等。
6. **附件序列化（Attachment Mapping）**：`normalizeAttachmentForAPI` 将几十种附件类型（文件、PDF、诊断信息、计划模式、MCP 资源、队友消息等）转换为模型可见的 `UserMessage` 序列。

简言之，任何消息在“产生 → 存储 → 渲染 → 发往 API”的完整生命周期中，几乎都会经过此文件的某条代码路径。

---

## 2. 功能点目的

### 2.1 消息构造家族

| 函数 | 目的 |
|------|------|
| `createUserMessage` | 构造用户消息；支持字符串或 `ContentBlockParam[]`；携带 `isMeta`、`isVirtual`、`origin`、`toolUseResult`、`mcpMeta` 等元数据。 |
| `createAssistantMessage` / `createAssistantAPIErrorMessage` | 构造助手消息或 API 错误占位消息；模型字段固定为 `SYNTHETIC_MODEL`（`<synthetic>`）。 |
| `createProgressMessage` | 为工具执行进度构造 `ProgressMessage`，绑定 `toolUseID` / `parentToolUseID`。 |
| `createSystemMessage` 及系列 `createSystem*Message` | 构造各种系统子类型消息（api_error、compact_boundary、bridge_status、away_summary 等）。 |
| `createSyntheticUserCaveatMessage` | 为本地命令（slash command）生成免责声明，防止模型误将命令输出当作用户请求响应。 |

### 2.2 API 前置规范化

| 函数 | 目的 |
|------|------|
| `normalizeMessagesForAPI(messages, tools)` | **核心热路径**。过滤 virtual / progress / system（除 local_command 外），合并相邻同角色消息，将 attachment 展开为 user 消息，修复 tool 输入格式，注入 snip 标签，验证图片尺寸，最后输出干净的 API 消息列表。 |
| `reorderAttachmentsForAPI` | 将 attachment 消息向上冒泡，直到遇到 assistant 消息或 tool_result，保证附件在 prompt 中出现在正确的语义位置。 |
| `mergeUserMessages` / `mergeAssistantMessages` | 合并相邻同角色消息；处理文本接缝（`joinTextAtSeam`）避免 `"2 + 23 + 3"` 式的拼接错误。 |
| `hoistToolResults` | 确保 `tool_result` 块在 user message 的 `content[]` 中排在最前，满足 API 的时序约束。 |

### 2.3 UI 渲染辅助

| 函数 | 目的 |
|------|------|
| `normalizeMessages` | 将多内容块的 assistant/user 消息拆分为“每消息单块”的 NormalizedMessage，用于逐块渲染（如工具调用卡片、文本段落）。 |
| `reorderMessagesInUI` | 在 UI 层面将 tool_result、pre/post hook attachment 重新聚合到对应的 tool_use 周围，形成完整的“工具调用组”。 |
| `buildMessageLookups` | 预计算多维度索引（`siblingToolUseIDs`、`progressMessagesByToolUseID`、`toolResultByToolUseID`、`resolvedToolUseIDs` 等），将渲染时的关系查询从 O(n²) 降到 O(1)。 |
| `getMessagesAfterCompactBoundary` | 从最后一次 compact boundary 处切片，用于“仅发送近期上下文”或 UI 滚动回溯。 |

### 2.4 流式事件适配

| 函数 | 目的 |
|------|------|
| `handleMessageFromStream` | 处理 `stream_event` / `stream_request_start` / 完整消息；更新 spinner 模式、追加流式文本/JSON delta、捕获 thinking 块完成状态。 |
| `normalizeContentFromAPI` | 对 API 返回的 content block 做后处理：递归解析字符串化的 tool input JSON、过滤空文本、透传 beta block（`mcp_tool_use`、`server_tool_use` 等）。 |

### 2.5 防御性修复与配对检查

| 函数 | 目的 |
|------|------|
| `ensureToolResultPairing` | 检查并修复 `tool_use` ↔ `tool_result` 的配对错误；可插入 `SYNTHETIC_TOOL_RESULT_PLACEHOLDER` 或删除孤儿块；在 HFI 严格模式下会抛出异常以防止污染训练数据。 |
| `filterOrphanedThinkingOnlyMessages` | 删除因 resume/compaction 导致的仅含 thinking 块且无法合并的孤儿 assistant 消息，避免 API 400（thinking blocks cannot be modified）。 |
| `filterWhitespaceOnlyAssistantMessages` | 删除仅含空白文本的 assistant 消息，避免 API 拒绝非空白文本约束。 |
| `stripSignatureBlocks` | 在凭证切换（如 `/login`）后删除 thinking / connector_text 块，因为其签名与旧 API key 绑定。 |
| `stripAdvisorBlocks` | 当 advisor beta 未启用时，删除 advisor 相关块，防止 API 拒绝。 |

### 2.6 附件映射（Attachment → UserMessage）

`normalizeAttachmentForAPI` 是一个超大型 switch，覆盖 40+ 种附件类型，包括但不限于：
- **文件类**：`directory`、`file`（text/image/notebook/pdf）、`pdf_reference`、`compact_file_reference`、`selected_lines_in_ide`
- **上下文类**：`relevant_memories`、`nested_memory`、`invoked_skills`、`skill_listing`、`skill_discovery`
- **工作流类**：`plan_mode`、`plan_mode_reentry`、`plan_mode_exit`、`auto_mode`、`auto_mode_exit`、`verify_plan_reminder`
- **任务/队友类**：`task_status`、`teammate_mailbox`、`team_context`
- **Hook 类**：`hook_success`、`hook_additional_context`、`hook_blocking_error`、`hook_stopped_continuation`
- **系统类**：`diagnostics`、`output_style`、`compaction_reminder`、`context_efficiency`、`date_change`、`ultrathink_effort`
- **MCP 类**：`mcp_resource`、`mcp_instructions_delta`
- **其他**：`queued_command`、`companion_intro`、`agent_mention`、`deferred_tools_delta`、`agent_listing_delta`

对于每种类型，函数生成一个或多个 `UserMessage`，通常包裹在 `<system-reminder>` 中（`wrapMessagesInSystemReminder`），并标记 `isMeta: true`。

---

## 3. 具体技术实现（关键流程 / 数据结构 / 协议 / 命令）

### 3.1 核心数据结构（从代码推断）

> 注：`src/types/message.js` 在当前文件系统中缺失，但全库大量导入。以下类型结构完全基于 `messages.ts` 中的读写访问推断得出。

```typescript
// 消息联合类型
type Message =
  | AssistantMessage
  | UserMessage
  | SystemMessage
  | ProgressMessage
  | AttachmentMessage

// AssistantMessage（API 返回或本地合成）
type AssistantMessage = {
  type: 'assistant'
  uuid: UUID
  timestamp: string
  message: {
    id: string
    model: string
    role: 'assistant'
    type: 'message'
    stop_reason: string | null
    stop_sequence: string
    usage: Usage
    content: BetaContentBlock[]
    context_management: null
  }
  requestId?: string
  isApiErrorMessage?: boolean
  apiError?: string
  error?: SDKAssistantMessageError
  errorDetails?: string
  isVirtual?: true
  isMeta?: boolean
  advisorModel?: string
  research?: unknown
}

// UserMessage（用户输入、tool result、系统提示注入）
type UserMessage = {
  type: 'user'
  uuid: UUID
  timestamp: string
  message: {
    role: 'user'
    content: string | ContentBlockParam[]
  }
  isMeta?: true
  isVisibleInTranscriptOnly?: true
  isVirtual?: true
  isCompactSummary?: true
  toolUseResult?: unknown
  mcpMeta?: { _meta?: Record<string, unknown>; structuredContent?: Record<string, unknown> }
  imagePasteIds?: number[]
  sourceToolAssistantUUID?: UUID
  permissionMode?: PermissionMode
  origin?: MessageOrigin
  summarizeMetadata?: { ... }
}

// NormalizedMessage：单内容块消息，用于 UI 逐块渲染
type NormalizedAssistantMessage<T = BetaContentBlock> = AssistantMessage & {
  message: { content: [T] }
}
type NormalizedUserMessage = UserMessage & {
  message: { content: [ContentBlockParam] }
}
type NormalizedMessage = NormalizedAssistantMessage | NormalizedUserMessage | ProgressMessage | AttachmentMessage | SystemMessage
```

### 3.2 `normalizeMessagesForAPI` 的流水线（核心热路径）

该函数在每次 API 请求前被调用（约 20 处调用点），执行以下阶段：

```
输入: Message[] + Tools[]
│
├─ 1. reorderAttachmentsForAPI
│     附件向上冒泡到 assistant 或 tool_result 前
│
├─ 2. 过滤 isVirtual 消息
│     virtual 消息仅用于 REPL 内部展示，不可发往 API
│
├─ 3. 构建 stripTargets 映射
│     针对 PDF/图片/请求过大的合成 API 错误，回溯删除对应 meta user 消息中的 document/image 块
│
├─ 4. 遍历并转换每条消息
│   ├─ system + subtype=local_command → createUserMessage → 合并到相邻 user
│   ├─ user → stripToolReference / stripUnavailableToolReferences → 删除过大媒体块 → 合并相邻 user
│   │         → 可选注入 TOOL_REFERENCE_TURN_BOUNDARY（防止模型 emit stop sequence）
│   ├─ assistant → normalizeToolInputForAPI（按 tool 校正输入）→ 合并同 message.id 的 assistant
│   └─ attachment → normalizeAttachmentForAPI → 合并到相邻 user
│
├─ 5. relocateToolReferenceSiblings（feature-gated: tengu_toolref_defer_j8m）
│     将含 tool_reference 的 user 消息上的文本 sibling 迁移到下一个无 tool_reference 的 user 消息
│
├─ 6. filterOrphanedThinkingOnlyMessages
│     删除无法合并的 thinking-only 孤儿块
│
├─ 7. filterTrailingThinkingFromLastAssistant
│     API 不允许 assistant 消息以 thinking 结尾
│
├─ 8. filterWhitespaceOnlyAssistantMessages
│     删除纯空白 assistant 消息，并合并可能产生的相邻 user
│
├─ 9. ensureNonEmptyAssistantContent
│     为非末尾的 assistant 消息插入 NO_CONTENT_MESSAGE 占位
│
├─ 10. smooshSystemReminderSiblings（feature-gated: tengu_chair_sermon）
│      将 <system-reminder> 前缀的文本 sibling 折叠进最后一个 tool_result.content
│
├─ 11. sanitizeErrorToolResultContent
│      删除 is_error=true 的 tool_result 中的非 text 块（API 约束）
│
├─ 12. appendMessageTagToUserMessage（feature-gated: HISTORY_SNIP + 非 test 环境）
│      在 user 消息末尾文本块追加 `[id:xxxxxx]`，供 snip 工具引用
│
└─ 13. validateImagesForAPI
      最终校验所有图片尺寸在 API 限制内
```

### 3.3 `buildMessageLookups` 的索引策略

为避免 `Messages.tsx` 在渲染每条消息时反复扫描全量数组，该函数在渲染前执行 **单次 O(n) 遍历**，构建以下索引：

- `siblingToolUseIDs: Map<string, Set<string>>` — 同一 API 响应中并发的 tool use ID 集合
- `progressMessagesByToolUseID: Map<string, ProgressMessage[]>` — 按 tool use ID 聚合的进度消息
- `inProgressHookCounts / resolvedHookCounts` — 用于判断 PreToolUse / PostToolUse hook 是否全部完成
- `toolResultByToolUseID: Map<string, NormalizedMessage>` — tool_use_id → 包含其 tool_result 的 user 消息
- `toolUseByToolUseID: Map<string, ToolUseBlockParam>` — tool_use_id → tool use 块本身
- `resolvedToolUseIDs / erroredToolUseIDs` — 快速判断工具调用是否已完成或报错

### 3.4 `ensureToolResultPairing` 的修复逻辑

该函数在 `claude.ts` 中于 `normalizeMessagesForAPI` 之后执行，处理以下异常：

1. **Forward 修复**：assistant 中的 `tool_use` 在下一个 user 消息中无对应 `tool_result` → 插入 `SYNTHETIC_TOOL_RESULT_PLACEHOLDER`（标记 `is_error: true`）。
2. **Reverse 修复**：user 消息中的 `tool_result` 引用了一个不存在的 `tool_use_id` → 删除该孤儿块。
3. **跨消息去重**：维护 `allSeenToolUseIds` 集合，防止不同 assistant 消息（不同 `message.id`）中出现重复的 tool use ID。
4. **Server tool use 孤儿**：删除无对应 `*_tool_result` 的 `server_tool_use` / `mcp_tool_use`。
5. **严格模式**：当 `getStrictToolResultPairing()` 为 true（HFI 训练数据收集）时，任何不匹配直接抛错，避免合成数据污染训练集。

### 3.5 流式处理状态机

`handleMessageFromStream` 通过事件类型驱动 spinner 模式转换：

- `message_start` → `requesting`
- `content_block_start` + `text` → `responding`
- `content_block_start` + `thinking` → `thinking`
- `content_block_start` + `tool_use` → `tool-input`
- `content_block_delta` + `input_json_delta` → 追加到 `unparsedToolInput`
- `message_stop` → `tool-use`（清空 streamingToolUses）

---

## 4. 关键代码路径与文件引用

### 4.1 直接调用方（高频 / 核心）

| 文件 | 调用内容 | 场景 |
|------|----------|------|
| `src/services/api/claude.ts:1266` | `normalizeMessagesForAPI(messages, filteredTools)` | 每次 API 请求前的最终消息整形 |
| `src/query.ts:855` / `1396` | `normalizeMessagesForAPI(...)` | 流式工具结果产出后的局部规范化 |
| `src/services/compact/compact.ts:1293` | `normalizeMessagesForAPI(...)` | 自动/手动 compact 后的上下文切片 |
| `src/utils/processUserInput/processUserInput.ts` | `createUserMessage`, `createSystemMessage` | 用户输入提交时的消息构造 |
| `src/components/Messages.tsx:521` | `buildMessageLookups(normalizedMessages, messagesToShow)` | REPL 主消息列表渲染 |
| `src/components/Messages.tsx:31` | `normalizeMessages`, `reorderMessagesInUI` | 消息列表标准化与 UI 重排 |
| `src/QueryEngine.ts:62` | `countToolCalls`, `SYNTHETIC_MESSAGES` | 查询引擎中的工具调用计数与合成消息检测 |
| `src/components/FeedbackSurvey/submitTranscriptShare.ts:37` | `normalizeMessagesForAPI(messages)` | 分享/反馈提交前的 transcript 清洗 |
| `src/components/agents/generateAgent.ts:150` | `normalizeMessagesForAPI(messagesWithContext)` | Agent 工具构造子代理上下文 |

### 4.2 下游被调用方 / 依赖

| 文件 | 关系 | 说明 |
|------|------|------|
| `src/types/message.js` | **类型定义（缺失）** | 全库导入的 `Message`、`AssistantMessage` 等类型定义；当前文件系统不存在，推测为构建生成或被忽略的源文件 |
| `src/utils/attachments.ts` | 被 `normalizeAttachmentForAPI` 反向依赖 | `Attachment` 联合类型与 `createAttachmentMessage` 定义于此 |
| `src/utils/api.ts` | 导入 `normalizeToolInput`, `normalizeToolInputForAPI` | 在 `normalizeMessagesForAPI` 中校正 tool input |
| `src/utils/toolSearch.ts` | 导入 `isToolReferenceBlock`, `isToolSearchEnabledOptimistic` | 控制 tool_reference 与 caller 字段的剥离逻辑 |
| `src/services/analytics/growthbook.js` | 导入 `checkStatsigFeatureGate_CACHED_MAY_BE_STALE` | 大量 feature gate 的条件分支 |
| `src/services/compact/snipCompact.js` | **延迟 require** | `HISTORY_SNIP` 相关功能，通过 `require()` 避免循环依赖 |
| `src/utils/teammateMailbox.js` | **延迟 require** | `teammate_mailbox` 附件格式化，通过 `getTeammateMailbox()` 延迟加载 |
| `@anthropic-ai/sdk` | 外部 SDK | `BetaContentBlock`、`ContentBlockParam`、`ToolUseBlock` 等 API 类型 |

### 4.3 配置与 Feature Flag 交互

`messages.ts` 中使用了大量 feature flag 控制行为分支，关键 flag 包括：

- `HISTORY_SNIP` → 控制 `[id:]` 标签注入、snip nudge 文本、smoosh 行为
- `tengu_chair_sermon` → 控制 `ensureSystemReminderWrap` 与 `smooshSystemReminderSiblings`
- `tengu_toolref_defer_j8m` → 控制 `relocateToolReferenceSiblings`
- `tengu_amber_prism` → 控制 `withMemoryCorrectionHint`
- `CONNECTOR_TEXT` / `BASH_CLASSIFIER` / `EXPERIMENTAL_SKILL_SEARCH` / `KAIROS` 等 → 控制附件映射、内容过滤、渲染分支

### 4.4 测试覆盖情况

经检索，项目中 **不存在** 针对 `messages.ts` 的单元测试文件（无 `*.test.ts`、`*.spec.ts`、`__tests__/*messages*`）。该文件的逻辑主要通过以下方式间接验证：
- VCR（录像回放）集成测试
- SDK 兼容性测试（`src/remote/sdkMessageAdapter.ts` 及相关 harness）
- 手动 QA 与 A/B 实验（代码注释中频繁引用实验 ID，如 `sai-20260310-161901`）

---

## 5. 依赖与外部交互

### 5.1 运行时依赖

- **Bun 运行时**：使用 `bun:bundle` 的 `feature()` 进行编译期死代码消除（DCE）；`.js` 扩展名的 TypeScript 导入也表明项目基于 Bun 构建。
- **Anthropic SDK**：直接使用 `@anthropic-ai/sdk/resources/beta/messages/messages.mjs` 的类型定义，确保内部消息结构与 API schema 对齐。
- **Node.js 标准库**：`crypto`（`randomUUID`）、`fs/promises`（间接通过附件处理）。

### 5.2 内部模块依赖网络

`messages.ts` 的导入列表超过 50 个，涵盖：
- **工具层**：`src/tools/*`（BashTool、FileEditTool、FileWriteTool、AgentTool 等）— 用于附件映射时构造合成 tool use / tool result
- **分析层**：`src/services/analytics/*` — 事件上报（`logEvent`）与 feature flag
- **类型层**：`src/types/message.js`（缺失）、`src/types/permissions.js`、`src/types/textInputTypes.js`
- **UI 常量**：`src/constants/messages.js`、`src/constants/xml.js`、`src/constants/outputStyles.js`
- **辅助工具**：`src/utils/format.js`、`src/utils/json.js`、`src/utils/log.js`、`src/utils/debug.js` 等

### 5.3 循环依赖处理

文件中显式使用了两处延迟 `require()` 来打破循环依赖：
1. `getTeammateMailbox()`（第 166 行）：`teammateMailbox -> teammate -> ... -> messages`
2. `isSnipRuntimeEnabled()` 的 `require('../services/compact/snipCompact.js')`（第 2352 行及多处）

---

## 6. 风险、边界与改进建议

### 6.1 结构性风险

1. **缺失的核心类型定义文件**  
   `src/types/message.js` 被全库广泛导入，但在当前文件系统中完全缺失。这意味着：
   - 新开发者或静态分析工具无法直接查看 `Message` 联合类型的权威定义；
   - 项目可能依赖构建时代码生成（codegen）或存在被 `.gitignore` 忽略的源文件；
   - 若构建流程中断，整个类型系统将崩溃。
   **建议**：确认该文件的生成来源，将其纳入版本控制或至少在 `AGENTS.md` 中记录构建前置条件。

2. **单文件职责过重（~5,512 行）**  
   `messages.ts` 同时承担工厂、规范化器、流式适配器、附件映射器、prompt 外科医生等多重角色。随着功能迭代，文件长度持续增长，导致：
   - 代码审查困难；
   - 合并冲突概率高；
   - 测试隔离性差。
   **建议**：按职责拆分为 `messageFactory.ts`、`messageNormalizer.ts`、`messageLookups.ts`、`attachmentMapper.ts`、`streamMessageHandler.ts` 等子模块。

3. **无单元测试覆盖**  
   复杂的规范化流水线（尤其是 `normalizeMessagesForAPI` 和 `ensureToolResultPairing`）极度依赖集成测试与 VCR fixture。边界条件（如 feature flag 组合、resume 后的孤儿块）很难被全面覆盖。
   **建议**：为核心纯函数（`mergeUserMessages`、`filterOrphanedThinkingOnlyMessages`、`ensureToolResultPairing`、`buildMessageLookups`）补充单元测试，使用内存中的 mock message 数据即可。

### 6.2 运行时风险与边界

4. **Feature Flag 组合爆炸**  
   `normalizeMessagesForAPI` 中嵌套了多个 feature-gated 的多 pass 处理（`relocateToolReferenceSiblings` → `filterOrphanedThinkingOnlyMessages` → `filterTrailingThinkingFromLastAssistant` → `smooshSystemReminderSiblings` → `sanitizeErrorToolResultContent`）。不同 flag 的开关组合会产生难以预料的交互。代码注释中也承认：
   > *"These multi-pass normalizations are inherently fragile — each pass can create conditions a prior pass was meant to handle."*
   **建议**：考虑将多 pass 合并为一个统一的“消息状态机”，或至少为每个 flag 组合建立 fixture 测试矩阵。

5. **`ensureToolResultPairing` 的严格模式与训练数据污染**  
   在 HFI（Human Feedback Integration）严格模式下，任何 tool_use/tool_result 不匹配都会直接抛错。虽然这保护了训练数据，但也意味着一个边缘的 resume bug 可能导致整个会话崩溃而非优雅降级。
   **建议**：在严格模式下增加更细粒度的诊断日志，帮助快速定位不匹配的来源（是 compaction、streaming 中断还是远程会话恢复）。

6. **延迟 `require()` 的类型安全与 Tree Shaking 问题**  
   多处使用 `require()` 绕过循环依赖，虽然有效，但会削弱 TypeScript 的静态类型检查（需要显式 `as typeof import(...)` 断言），并可能对某些 bundler 的 tree shaking 造成干扰。
   **建议**：评估是否可以通过重构依赖方向（例如引入事件总线或更细粒度的接口层）来消除循环依赖，从而移除延迟 `require()`。

### 6.3 性能与可维护性改进建议

7. **减少 `normalizeMessagesForAPI` 的调用次数**  
   该函数当前有约 20 处调用点，其中部分调用（如 analytics、feedback sharing）仅需要消息的只读快照，无需执行完整的 tool input 规范化与图片校验。
   **建议**：提供一个轻量级只读 variant（如 `sanitizeMessagesForDisplay`），将 API-only 的校验逻辑分离。

8. **统一附件映射的 DSL**  
   `normalizeAttachmentForAPI` 是一个巨型 switch，每种附件类型的映射逻辑散落在数百行代码中。新增附件类型需要修改此文件，违背开闭原则。
   **建议**：引入注册表模式（Registry），让每种附件类型在独立模块中注册自己的 `AttachmentMapper`，主文件仅负责调度。

9. **增强 `buildMessageLookups` 的缓存策略**  当前 `Messages.tsx` 在每次渲染时重新调用 `buildMessageLookups`。对于长会话（数千条消息），虽然单次 O(n) 尚可接受，但高频渲染仍可能累积开销。
   **建议**：在 React 组件层使用 `useMemo` 缓存 lookups（代码显示已经使用），并考虑在消息状态管理层（如 Zustand/Redux）中预计算并缓存 lookups，避免重复遍历。

---

## 附录：关键常量速查

| 常量 | 值 | 用途 |
|------|-----|------|
| `SYNTHETIC_MODEL` | `'<synthetic>'` | 本地合成 assistant 消息的 model 字段 |
| `NO_CONTENT_MESSAGE` | `'(no content)'` | 空消息占位符 |
| `INTERRUPT_MESSAGE` | `'[Request interrupted by user]'` | 用户中断 |
| `CANCEL_MESSAGE` | `"The user doesn't want to take this action right now..."` | 工具取消 |
| `REJECT_MESSAGE` | 类似 CANCEL，但针对 tool use 拒绝 | 工具拒绝 |
| `SYNTHETIC_TOOL_RESULT_PLACEHOLDER` | `'[Tool result missing due to internal error]'` | 配对修复时的占位内容 |
| `TOOL_REFERENCE_TURN_BOUNDARY` | `'Tool loaded.'` | tool_reference 后的 turn boundary 注入 |
| `MEMORY_CORRECTION_HINT` | 长文本 | 自动记忆拒绝后的提示追加 |

---

*文档结束*
