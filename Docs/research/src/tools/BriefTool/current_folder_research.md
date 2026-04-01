# BriefTool（SendUserMessage）研究文档

> 研究范围：`src/tools/BriefTool/` 及其直接调用方、被调用方、配置、状态、渲染、系统提示等实现上下文。  
> 研究时间：2026-04-01  
> 执行器：kimi (k2p5)

---

## 1. 场景与职责

### 1.1 产品定位
`BriefTool`（对外工具名 `SendUserMessage`，曾用名 `Brief`）是 Claude Code 在 **KAIROS（Assistant Mode）** 与 **KAIROS_BRIEF（独立 Brief/Chat 视图）** 功能下的核心通信工具。它的职责是：

- **作为模型面向用户的主要可见输出通道**：在 Brief/Chat 模式下，模型在工具调用之外输出的普通文本会被 UI 过滤隐藏，只有经过 `SendUserMessage` 发送的内容才会被用户看到。
- **承载结构化消息**：支持 Markdown 渲染，支持附带本地文件/图片（`attachments`）。
- **区分消息意图**：通过 `status: 'normal' | 'proactive'` 标记消息是被动回复还是主动推送（如后台任务完成、阻塞提醒）。

### 1.2 与相关概念的边界

| 概念 | 说明 |
|------|------|
| `BriefTool` / `SendUserMessage` | 工具本身，模型显式调用后产生一条用户可见消息。 |
| `isBriefOnly`（AppState） | UI 显示模式开关。为 `true` 时只显示 `SendUserMessage` 的输出、用户输入和系统消息；为 `false` 时回到传统 transcript 视图。 |
| `isBriefEnabled()` | 运行时工具可用性判断。决定模型是否能在工具列表中看到 `SendUserMessage`，以及系统提示是否注入 Brief 使用说明。 |
| `isBriefEntitled()` | 用户资格/ entitlement 判断。结合编译时 feature flag、GrowthBook 动态门控和 dev env bypass。 |

### 1.3 激活入口
用户可通过以下方式进入 Brief/Chat 模式：
1. `--brief` CLI 启动参数
2. `CLAUDE_CODE_BRIEF=1` 环境变量（dev/testing bypass）
3. `defaultView: 'chat'` 设置项（持久化偏好）
4. `/brief` 斜杠命令（会话内切换）
5. `/config` 面板的 "What you see by default" 下拉框
6. `--tools` / SDK `tools` 选项显式包含 `SendUserMessage`

---

## 2. 功能点目的

### 2.1 工具定义（`BriefTool.ts`）
- **名称**：`SendUserMessage`（别名 `Brief` 用于向后兼容）
- **Schema**：
  - 输入：`{ message: string, attachments?: string[], status: 'normal' | 'proactive' }`
  - 输出：`{ message: string, attachments?: ResolvedAttachment[], sentAt?: string }`
- **特性标记**：`isReadOnly() = true`、`isConcurrencySafe() = true`
- **最大结果长度**：`100_000` 字符

### 2.2 附件处理（`attachments.ts`）
- **验证**：在 `validateInput` 阶段检查附件路径是否存在、是否为普通文件、是否有权限访问。
- **解析**：在 `call` 阶段 `stat` 文件获取 `size`，通过 `IMAGE_EXTENSION_REGEX` 判断 `isImage`。
- **上传（可选）**：若编译时启用了 `BRIDGE_MODE` 且 `replBridgeEnabled` 或 `CLAUDE_CODE_BRIEF_UPLOAD` 环境变量为真，则通过 `upload.ts` 将附件上传到 Anthropic private API，返回 `file_uuid` 供 Web 端预览。

### 2.3 UI 渲染（`UI.tsx`）
`renderToolResultMessage` 根据当前视图模式渲染三种不同的输出样式：

1. **Transcript 模式**（`isTranscriptMode = true`，即 `ctrl+o`）：保留 ⏺ 标记，与普通工具结果区分。
2. **Brief-Only 模式**（`isBriefOnly = true`）：显示 "Claude" 标签 + 时间戳（`formatBriefTimestamp`），左侧 2 列缩进，与用户 "You" 标签对称。
3. **Default 模式**：无工具 chrome，直接渲染 Markdown + 附件列表，与 AssistantTextMessage 的间距保持一致。

附件列表渲染格式示例：
```
› [image] screenshot.png (245KB)
› [file] debug.log (12KB)
```

### 2.4 系统提示注入（`prompt.ts`）
`BRIEF_PROACTIVE_SECTION` 向模型说明：
- 所有用户真正会读的内容必须通过 `SendUserMessage` 发送；工具调用之外的文本默认不可见。
- 需要长时工作时：先 ack → 再工作 → 最后通过 `SendUserMessage` 发结果。
- 消息要简洁、用第二人称、包含关键决策/文件路径/PR 号。

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 输入/输出 Schema（`BriefTool.ts`）
```typescript
const inputSchema = lazySchema(() =>
  z.strictObject({
    message: z.string().describe('The message for the user. Supports markdown formatting.'),
    attachments: z.array(z.string()).optional().describe('Optional file paths...'),
    status: z.enum(['normal', 'proactive']).describe("Use 'proactive' when you're surfacing something..."),
  }),
)

const outputSchema = lazySchema(() =>
  z.object({
    message: z.string(),
    attachments: z.array(z.object({
      path: z.string(),
      size: z.number(),
      isImage: z.boolean(),
      file_uuid: z.string().optional(),
    })).optional(),
    sentAt: z.string().optional(),
  }),
)
```

> `attachments` 在 output schema 中保持 `optional`，因为恢复旧会话时可能缺少该字段，避免 UI renderer 崩溃。

#### 3.1.2 ResolvedAttachment（`attachments.ts`）
```typescript
export type ResolvedAttachment = {
  path: string      // 绝对路径
  size: number      // 字节数
  isImage: boolean  // 由 IMAGE_EXTENSION_REGEX 判定
  file_uuid?: string // 上传成功后返回的 UUID
}
```

### 3.2 核心流程

#### 3.2.1 工具调用流程
```
模型调用 SendUserMessage
  ↓
validateInput({ attachments })
  → validateAttachmentPaths(rawPaths)
    → expandPath() 解析绝对路径
    → fs/stat 检查存在性、文件类型、权限
  ↓
call({ message, attachments, status }, context)
  → 记录 analytics: tengu_brief_send
  → 若无附件：直接返回 { message, sentAt }
  → 若有附件：resolveAttachments(rawPaths, { replBridgeEnabled, signal })
    → 串行 stat 获取 size + isImage
    → 若 feature('BRIDGE_MODE') 且应上传：并行 uploadBriefAttachment()
    → 返回 ResolvedAttachment[]
```

#### 3.2.2 附件上传流程（`upload.ts`）
```
uploadBriefAttachment(fullPath, size, { replBridgeEnabled, signal })
  → 大小检查（> 30MB 则跳过）
  → 获取 OAuth token（getBridgeAccessToken）
  → 读取文件内容（fs/promises readFile）
  → 构造 multipart/form-data 请求体（手动 boundary）
  → axios.post(`${baseUrl}/api/oauth/file_upload`, body, { headers, timeout: 30s, signal })
  → 解析响应：z.object({ file_uuid: z.string() })
  → 成功返回 file_uuid；任何失败都返回 undefined（优雅降级）
```

**MIME 白名单**（仅影响后端路由分发）：
- `.png` → `image/png`
- `.jpg/.jpeg` → `image/jpeg`
- `.gif` → `image/gif`
- `.webp` → `image/webp`
- 其他 → `application/octet-stream`

### 3.3 协议与命令

#### 3.3.1 编译时门控（`bun:bundle`）
整个 BriefTool 的代码被 `feature('KAIROS') || feature('KAIROS_BRIEF')` 编译时门控包裹。外部构建（external build）中若两个 flag 均为 `false`，Bun 的 Dead Code Elimination（DCE）会将整个模块及所有依赖字符串从产物中移除。

#### 3.3.2 运行时门控（GrowthBook）
```typescript
export function isBriefEntitled(): boolean {
  return feature('KAIROS') || feature('KAIROS_BRIEF')
    ? getKairosActive() ||
        isEnvTruthy(process.env.CLAUDE_CODE_BRIEF) ||
        getFeatureValue_CACHED_WITH_REFRESH('tengu_kairos_brief', false, KAIROS_BRIEF_REFRESH_MS)
    : false
}

export function isBriefEnabled(): boolean {
  return feature('KAIROS') || feature('KAIROS_BRIEF')
    ? (getKairosActive() || getUserMsgOptIn()) && isBriefEntitled()
    : false
}
```
- `tengu_kairos_brief` 是 GrowthBook feature gate，缓存 5 分钟（`KAIROS_BRIEF_REFRESH_MS = 5 * 60 * 1000`）。
- `getKairosActive()` 为 `true` 时（Assistant Mode）跳过用户 opt-in，因为系统提示已强制要求使用 `SendUserMessage`。
- `getUserMsgOptIn()` 为 `true` 时表示用户通过上述 6 种入口之一显式激活了 Brief 模式。

#### 3.3.3 消息过滤协议（UI 层）
`src/components/Messages.tsx` 定义了两条过滤规则：

1. **`filterForBriefTool(messages, briefToolNames)`**（Brief-Only 视图）
   - 保留：系统消息（除 `api_metrics`）、Brief `tool_use` 块、对应的 `tool_result`、真实用户输入（非 meta）、`queued_command` 附件（`commandMode === 'prompt'`）。
   - 丢弃：所有 assistant 普通文本、非 Brief 的工具调用。

2. **`dropTextInBriefTurns(messages, briefToolNames)`**（Default/Transcript 视图）
   - 按 "turn"（以非 meta 用户消息为界）扫描。
   - 若某 turn 中模型调用了 Brief，则丢弃该 turn 中所有 assistant 纯文本块，只保留 Brief 工具调用及其结果。
   - 若模型忘记调用 Brief，则文本仍然显示，避免用户看到空白。

---

## 4. 关键代码路径与文件引用

### 4.1 BriefTool 自身实现

| 文件 | 职责 |
|------|------|
| `src/tools/BriefTool/BriefTool.ts` | 工具定义、entitlement/enablement 判断、`buildTool` 包装。 |
| `src/tools/BriefTool/prompt.ts` | 工具名常量、DESCRIPTION、BRIEF_TOOL_PROMPT、BRIEF_PROACTIVE_SECTION。 |
| `src/tools/BriefTool/attachments.ts` | 附件路径验证、附件解析（本地 stat + 可选上传）。 |
| `src/tools/BriefTool/upload.ts` | 附件上传到 `/api/oauth/file_upload`，返回 `file_uuid`。 |
| `src/tools/BriefTool/UI.tsx` | `renderToolUseMessage`、`renderToolResultMessage`、`AttachmentList`。 |

### 4.2 调用方（上游）

| 文件 | 调用点 | 说明 |
|------|--------|------|
| `src/tools.ts` | `getAllBaseTools()` | 将 `BriefTool` 注册进全局工具池。 |
| `src/main.tsx` | `maybeActivateBrief()` (L4622) | 处理 `--brief`、env、defaultView 等激活路径。 |
| `src/main.tsx` | L1728-1742 | `--tools` / SDK 显式包含 `SendUserMessage` 时 opt-in。 |
| `src/commands/brief.ts` | `/brief` 斜杠命令 | 切换 `isBriefOnly` 状态，同步 `setUserMsgOptIn()`。 |
| `src/components/Settings/Config.tsx` | `defaultView` picker | 用户选择 `chat` 时同步 `setUserMsgOptIn(true)`。 |
| `src/constants/prompts.ts` | `getBriefSection()` (L843) | 系统提示动态注入 Brief 使用说明。 |
| `src/components/Messages.tsx` | `filterForBriefTool` / `dropTextInBriefTurns` | 消息过滤逻辑。 |
| `src/components/Spinner.tsx` | `SpinnerWithVerb` → `BriefSpinner` | Brief 模式下的简化加载动画。 |
| `src/components/messages/UserPromptMessage.tsx` | `useBriefLayout` | 用户消息在 Brief 模式下的标签布局。 |
| `src/utils/permissions/permissionRuleParser.ts` | `LEGACY_TOOL_NAME_ALIASES` | `Brief` → `SendUserMessage` 别名映射。 |
| `src/utils/conversationRecovery.ts` | 反序列化 | 旧会话中 `Brief` 工具名的兼容处理。 |
| `src/tools/ToolSearchTool/prompt.ts` | `isDeferredTool()` | `SendUserMessage` 被标记为 **不延迟加载**（always available）。 |

### 4.3 被调用方（下游）

| 文件/模块 | 用途 |
|-----------|------|
| `src/Tool.ts` | `buildTool`、`ValidationResult`、`ToolDef` 基类。 |
| `src/bootstrap/state.ts` | `getKairosActive`、`getUserMsgOptIn`、`setUserMsgOptIn`。 |
| `src/services/analytics/growthbook.js` | `getFeatureValue_CACHED_WITH_REFRESH`、`getFeatureValue_CACHED_MAY_BE_STALE`。 |
| `src/services/analytics/index.js` | `logEvent`（`tengu_brief_send`、`tengu_brief_mode_toggled` 等）。 |
| `src/bridge/bridgeConfig.ts` | `getBridgeAccessToken`、`getBridgeBaseUrlOverride`。 |
| `src/constants/oauth.js` | `getOauthConfig().BASE_API_URL`。 |
| `src/utils/imagePaste.ts` | `IMAGE_EXTENSION_REGEX`（判定图片附件）。 |
| `src/utils/formatBriefTimestamp.ts` | 时间戳格式化（Brief-Only 视图）。 |
| `src/utils/file.ts` | `getDisplayPath`（附件列表显示路径）。 |
| `src/utils/format.ts` | `formatFileSize`（附件大小显示）。 |
| `src/utils/path.ts` | `expandPath`（解析相对路径为绝对路径）。 |
| `src/utils/envUtils.ts` | `isEnvTruthy`。 |
| `src/utils/lazySchema.ts` | 延迟初始化 zod schema。 |
| `src/utils/stringUtils.ts` | `plural`。 |
| `src/components/Markdown.js` | Markdown 渲染。 |
| `src/ink.js` | `Box`、`Text`（Ink 组件）。 |

---

## 5. 依赖与外部交互

### 5.1 编译时依赖
- **`bun:bundle` 的 `feature()`**：决定整个 BriefTool 模块是否被打包进产物。外部构建中通常为 `false`，模块被 DCE 完全移除。
- **`process.env.USER_TYPE === 'ant'`**：部分条件分支（如 dev override）仅在 ant 构建中存在。

### 5.2 运行时外部服务
- **GrowthBook**：`tengu_kairos_brief`（布尔 kill-switch）、`tengu_kairos_brief_config`（含 `enable_slash_command` 配置）。
- **Anthropic Private API**：附件上传端点 `/api/oauth/file_upload`，需要 OAuth Bearer Token。
- **OAuth/Keychain**：`getClaudeAIOAuthTokens()` 获取 access token；`CLAUDE_BRIDGE_OAUTH_TOKEN` / `CLAUDE_BRIDGE_BASE_URL` 为 ant-only dev override。

### 5.3 状态耦合
- `AppState.isBriefOnly`：控制 UI 是否进入 Brief-Only 视图。
- `bootstrap/state.ts` 中的 `userMsgOptIn`：控制工具是否对模型可见。
- `bootstrap/state.ts` 中的 `kairosActive`：Assistant Mode 激活时强制启用 Brief 行为。

### 5.4 跨模块字符串隔离
为避免外部构建中泄漏 `SendUserMessage` 等工具名字符串，大量调用方使用 **条件 `require()`** 而非静态 `import`：
```typescript
const BRIEF_TOOL_NAME = feature('KAIROS') || feature('KAIROS_BRIEF')
  ? require('../tools/BriefTool/prompt.js').BRIEF_TOOL_NAME
  : null
```
这种设计在 `Messages.tsx`、`Spinner.tsx`、`UserPromptMessage.tsx`、`prompts.ts`、`attachments.ts`、`conversationRecovery.ts`、`permissionRuleParser.ts`、`ToolSearchTool/prompt.ts` 中广泛存在。

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 TOCTOU（Time-of-Check to Time-of-Use）
`validateInput` 阶段会 `stat` 附件确认存在，但 `call` 阶段再次 `stat` 时文件可能已被删除或修改。代码注释已明确说明这一点（`attachments.ts:74-75`），并选择让错误向上抛出，使模型感知到失败。这是有意的设计，但用户可能在极少数情况下看到未处理的异常信息。

#### 6.1.2 上传失败静默降级
`upload.ts` 中任何失败（无 token、网络错误、4xx/5xx、响应格式异常）都返回 `undefined`，不会向用户或模型报告。虽然本地终端仍能显示附件路径，但 Web 端预览会缺失。对于大文件（>30MB）同样静默跳过，用户可能误以为附件已同步到 Web。

#### 6.1.3 编译时/运行时门控的复杂交互
`isBriefEnabled()` 和 `isBriefEntitled()` 的逻辑涉及编译时 `feature()`、环境变量 `CLAUDE_CODE_BRIEF`、GrowthBook 动态值、`getKairosActive()`、`getUserMsgOptIn()` 五个变量。多处代码（如 `Spinner.tsx`、`UserPromptMessage.tsx`）为避免字符串泄漏而 **内联复制**了该逻辑，导致维护时容易遗漏一致性更新。

#### 6.1.4 无单元/集成测试覆盖
搜索整个仓库未发现针对 `BriefTool`、`attachments.ts`、`upload.ts` 的 `*.test.ts` 或 `*.spec.ts` 文件。上传逻辑、附件验证、消息过滤等关键路径均依赖手动测试和 E2E。

### 6.2 边界行为

| 边界场景 | 行为 |
|----------|------|
| 恢复旧会话（resume） | 旧会话中 `Brief` 工具名通过 `LEGACY_BRIEF_TOOL_NAME` 别名兼容；`output.attachments` 和 `sentAt` 为可选，避免 schema 不匹配崩溃。 |
| 模型忘记调用 `SendUserMessage` | `dropTextInBriefTurns` 仅在检测到该 turn 确实调用了 Brief 时才丢弃文本；否则文本保留，防止用户看到空白。 |
| `isBriefOnly=true` 但模型未调用 Brief | 用户将只看到系统消息和自己的输入，看不到模型回复（这是产品预期行为，用于倒逼模型使用工具）。 |
| 切换 `/brief` 中会话 | 通过注入 `<system-reminder>` 明确告知模型工具可用性变化，避免模型惯性继续输出纯文本。 |
| GB kill-switch 关闭 | `isBriefEnabled()` 在下次 5 分钟刷新后返回 `false`，工具从模型视野中移除；但 `isBriefOnly` 可能仍卡在 `true`，`ctrl+o`（transcript）和 `useGlobalKeybindings.tsx` 中做了逃生舱处理。 |

### 6.3 改进建议

1. **增加测试覆盖**
   - 为 `validateAttachmentPaths` 和 `resolveAttachments` 编写单元测试，覆盖正常路径、ENOENT、EACCES、TOCTOU 场景。
   - 为 `uploadBriefAttachment` 编写 mock 测试，验证 multipart 构造、超时、错误降级行为。
   - 为 `filterForBriefTool` 和 `dropTextInBriefTurns` 编写消息过滤的单元测试。

2. **统一门控逻辑，消除内联复制**
   - 考虑提供一个轻量级的 `isBriefEnabledLite()` 或 `useBriefEnabled()` hook，仅返回布尔值而不引入工具名字符串依赖，供 `Spinner.tsx`、`UserPromptMessage.tsx` 等 UI 组件使用，避免多处内联复制 `getKairosActive() || getUserMsgOptIn() && (...)` 的复杂表达式。

3. **上传失败的可观测性**
   - 当前 `upload.ts` 的 `debug()` 日志仅写入 dev debug sink。建议在上传失败时向模型返回一个带警告的 `tool_result`（如 `Message delivered, but 1 attachment could not be uploaded for web preview`），或在 UI 附件列表旁显示一个警告标记，提升用户感知。

4. **MIME 类型扩展**
   - 当前白名单仅包含 5 种图片格式。若产品需要支持 SVG、BMP、PDF 等格式的 Web 预览，需同步扩展 `MIME_BY_EXT` 并确认后端 `upload_generic_file` / `upload_pdf_file_wrapped` 路由的兼容性。

5. **附件大小限制的模型侧提示**
   - 30MB 上传限制目前仅在 `upload.ts` 中静默跳过。可在 `BRIEF_TOOL_PROMPT` 或系统提示中补充 "attachments larger than 30MB will be shown locally but not uploaded for web preview"，让模型在发送大文件前有预期。

---

## 附录：快速索引

- 工具定义：`src/tools/BriefTool/BriefTool.ts`
- 附件验证/解析：`src/tools/BriefTool/attachments.ts`
- 附件上传：`src/tools/BriefTool/upload.ts`
- UI 渲染：`src/tools/BriefTool/UI.tsx`
- 系统提示片段：`src/tools/BriefTool/prompt.ts`
- 激活入口：`src/main.tsx:4622` (`maybeActivateBrief`)
- 斜杠命令：`src/commands/brief.ts`
- 消息过滤：`src/components/Messages.tsx:93` (`filterForBriefTool`), `L169` (`dropTextInBriefTurns`)
- 配置面板：`src/components/Settings/Config.tsx:723` (`defaultView` picker)
- 工具池注册：`src/tools.ts:238`
- 延迟加载白名单：`src/tools/ToolSearchTool/prompt.ts:88`
