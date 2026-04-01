# 研究文档：src/services/api

> 研究范围：代码、脚本、配置、测试及必要实现上下文  
> 研究对象：`src/services/api` 目录下的全部 21 个 TypeScript 模块  
> 产出时间：2026-04-01

---

## 一、场景与职责

`src/services/api` 是 Claude Code 与 Anthropic API（及第三方托管端点）之间的**唯一网络网关层**。它承担了从原始 HTTP 连接、认证、重试、流式解析到错误转换、遥测上报、缓存诊断等全链路职责。可以把该目录拆成三大职能域：

1. **核心对话引擎（LLM API 调用）**
   - 负责构造 Messages API 请求（streaming / non-streaming）。
   - 处理 prompt caching、beta headers、tool schemas、thinking、fast mode、advisor 等高级特性。
   - 实现自定义重试、模型 fallback、流式空闲看门狗、非流式降级。

2. **平台能力客户端（OAuth / Files / Session / Billing）**
   - 与 Anthropic 后端 OAuth 服务交互：获取利用率、配额、推荐计划、Grove 隐私设置、管理员请求等。
   - Files API：上传/下载用户附件（BYOC / Cloud 模式）。
   - Session Ingress：将本地会话日志持久化到远程，实现 teleport（会话迁移）。

3. **可观测性与调试**
   - API 成功/失败的事件日志（Statsig / OTLP）。
   - Prompt cache break detection：追踪 server-side cache key 变化，定位缓存失效根因。
   - Dump prompts：ant 用户调试命令 `/issue` 时导出完整请求体。

---

## 二、功能点目的

| 文件 | 功能目的 | 关键暴露符号 |
|------|----------|--------------|
| `client.ts` | 根据环境变量创建 Anthropic SDK 实例（1P / Bedrock / Foundry / Vertex），注入认证头、代理、自定义 header、请求 ID。 | `getAnthropicClient`, `CLIENT_REQUEST_ID_HEADER` |
| `claude.ts` | **最核心的 LLM 调用层**。提供 `queryModelWithStreaming`、`queryModelWithoutStreaming`、`queryHaiku`、`queryWithModel`、`verifyApiKey`。 | `queryModel*`, `queryHaiku`, `getExtraBodyParams`, `buildSystemPromptBlocks`, `addCacheBreakpoints` |
| `withRetry.ts` | 包装 API 调用，实现指数退避重试、529 Overloaded 特殊处理、Fast Mode 冷却、Persistent Retry（unattended 模式）、模型 fallback。 | `withRetry`, `CannotRetryError`, `FallbackTriggeredError`, `getRetryDelay` |
| `errors.ts` | 将 SDK / 网关返回的原始错误转换为面向用户的 `AssistantMessage`（含错误分类），并支持 `/mock-limits` 等内部测试路径。 | `getAssistantMessageFromError`, `classifyAPIError`, `isPromptTooLongMessage` |
| `errorUtils.ts` | 提取底层 SSL/TLS 错误、清理 CloudFlare HTML 错误页、格式化连接错误。 | `formatAPIError`, `getSSLErrorHint`, `extractConnectionErrorDetails` |
| `logging.ts` | 在 API 请求成功或失败时向 Statsig 和 OTLP 输出结构化事件；检测 AI Gateway（LiteLLM、Helicone 等）。 | `logAPIQuery`, `logAPIError`, `logAPISuccessAndDuration` |
| `filesApi.ts` | 对接 Anthropic Public Files API（beta），实现文件上传、下载、列表、并发控制。 | `downloadSessionFiles`, `uploadSessionFiles`, `listFilesCreatedAfter`, `parseFileSpecs` |
| `sessionIngress.ts` | 通过 JWT/OAuth 将会话日志追加到远程 Session Ingress；支持 teleport 时拉取历史事件（含 CCR v2 Sessions API）。 | `appendSessionLog`, `getSessionLogs`, `getTeleportEvents` |
| `dumpPrompts.ts` | 为 ant 用户拦截 fetch，把每次 API 请求的系统提示、工具定义、消息、响应写入 `~/.claude/dump-prompts/{sessionId}.jsonl`。 | `createDumpPromptsFetch`, `getDumpPromptsPath` |
| `promptCacheBreakDetection.ts` | 两阶段检测：调用前记录 prompt/tool/beta 状态哈希；调用后对比 `cache_read_input_tokens` 下降幅度，定位缓存失效原因。 | `recordPromptState`, `checkResponseForCacheBreak`, `notifyCompaction` |
| `bootstrap.ts` | 启动时向后端 `/api/claude_cli/bootstrap` 拉取客户端数据缓存和额外模型选项，持久化到 global config。 | `fetchBootstrapData` |
| `usage.ts` | 获取当前订阅用户的利用率（rate limit、extra usage）。 | `fetchUtilization` |
| `firstTokenDate.ts` | 登录后缓存用户首次使用 Claude Code 的日期。 | `fetchAndStoreClaudeCodeFirstTokenDate` |
| `adminRequests.ts` | 为 Team/Enterprise 用户创建管理员审批请求（限额提升 / 座位升级）。 | `createAdminRequest`, `getMyAdminRequests` |
| `grove.ts` | 获取/更新 Grove（消费者条款更新通知）设置，控制弹窗展示逻辑。 | `getGroveSettings`, `updateGroveSettings`, `isQualifiedForGrove` |
| `referral.ts` | 推荐计划（Guest Pass）资格查询与缓存。 | `fetchReferralEligibility`, `getCachedOrFetchPassesEligibility` |
| `overageCreditGrant.ts` | 查询超额信用授予资格，按 org 磁盘缓存。 | `fetchOverageCreditGrant`, `getCachedOverageCreditGrant` |
| `metricsOptOut.ts` | 查询组织是否开启指标日志（BigQuery 导出开关）。 | `checkMetricsEnabled` |
| `ultrareviewQuota.ts` | 查询 ultrareview 配额。 | `fetchUltrareviewQuota` |
| `emptyUsage.ts` | 提供零初始化的 usage 常量，避免循环依赖。 | `EMPTY_USAGE` |

---

## 三、具体技术实现

### 3.1 多提供商 SDK 初始化（client.ts）

`getAnthropicClient` 根据环境变量决定实例化哪个 SDK：

- **1P（默认）**：`new Anthropic({ apiKey, authToken, baseURL, ... })`
- **Bedrock**：`new AnthropicBedrock({ awsRegion, awsAccessKey, awsSecretKey, awsSessionToken, skipAuth, ... })`
- **Foundry (Azure)**：`new AnthropicFoundry({ azureADTokenProvider, ... })`
- **Vertex (GCP)**：`new AnthropicVertex({ region, googleAuth, ... })`

关键实现细节：
- 每次调用前执行 `checkAndRefreshOAuthTokenIfNeeded()`。
- 通过 `buildFetch()` 包装全局 `fetch`，仅在 1P 且 `isFirstPartyAnthropicBaseUrl()` 时注入 `x-client-request-id`（UUIDv4），用于超时后的服务端日志关联。
- 支持 `ANTHROPIC_CUSTOM_HEADERS`（按行分割 `Name: Value` 格式）和 `CLAUDE_CODE_ADDITIONAL_PROTECTION` 头。

### 3.2 主对话循环（claude.ts）

`queryModel` 是一个异步生成器，核心流程如下：

1. **前置检查**：
   - 非订阅者 + Opus 模型时，检查 GrowthBook off-switch（`tengu-off-switch`）。
   - 计算 `previousRequestId`（从消息数组最后一个 assistant message 提取），用于服务端缓存关联分析。

2. **Beta & Tool 组装**：
   - `getMergedBetas` 获取模型级 + 场景级 beta headers。
   - 若启用 advisor，追加 `ADVISOR_BETA_HEADER` 和 `advisor_20260301` 工具。
   - Tool Search：动态计算 deferred tools，过滤 `TOOL_SEARCH_TOOL_NAME`；对 Bedrock 需将 tool search header 放入 `extraBodyParams`。
   - Cached Microcompact：条件满足时消费 `consumePendingCacheEdits()` 并读取 pinned edits。

3. **消息规范化**：
   - `normalizeMessagesForAPI` → 修复 tool_use/tool_result 配对（`ensureToolResultPairing`）。
   - 若未启用 tool search，剥除 `tool_reference` / `caller` 字段。
   - `stripExcessMediaItems`：若媒体项（image/document）超过 `API_MAX_MEDIA_PER_REQUEST`（100），从最旧消息开始静默丢弃。

4. **Prompt Cache 控制**：
   - `buildSystemPromptBlocks` 将 system prompt 拆分为 `TextBlockParam[]`，按块注入 `cache_control`。
   - `addCacheBreakpoints` 在**最后一条消息**（或 `skipCacheWrite` 时的倒数第二条）注入 `cache_control: { type: 'ephemeral', ttl?: '1h', scope?: 'global' }`。
   - 1h TTL 通过 `should1hCacheTTL` 判定：用户需为 ant 或订阅者且未使用 overage，且 `querySource` 匹配 GrowthBook allowlist。

5. **流式请求与解析**：
   - 使用 `anthropic.beta.messages.create({ ...params, stream: true }).withResponse()` 获取原始 `Stream<BetaRawMessageStreamEvent>` 和底层 `Response`。
   - 手动解析 SSE 事件：`message_start` → `content_block_start` → `content_block_delta` → `content_block_stop` → `message_delta` → `message_stop`。
   - 对 `input_json_delta` 做字符串累加（避免 SDK 的 `partialParse` O(n²) 开销）。
   - 每个 `content_block_stop` 立即 yield 一个 `AssistantMessage`，实现真正的逐块流式输出。

6. **流式空闲看门狗（Stream Idle Watchdog）**：
   - 环境变量 `CLAUDE_ENABLE_STREAM_WATCHDOG` 开启后，若 `STREAM_IDLE_TIMEOUT_MS`（默认 90s）内无 chunk，主动 `releaseStreamResources()` 并抛出错误，触发非流式 fallback。
   - 同时检测 stall：相邻 chunk 间隔超过 30s 时记录 `tengu_streaming_stall` 事件。

7. **非流式降级（Non-streaming Fallback）**：
   - 当流式因超时、404、空响应、看门狗中断等原因失败时，默认进入 `executeNonStreamingRequest`。
   - 非流式请求有独立的 `MAX_NON_STREAMING_TOKENS = 64_000` 上限，且 `adjustParamsForNonStreaming` 会同步压缩 thinking budget。
   - 可通过 `CLAUDE_CODE_DISABLE_NONSTREAMING_FALLBACK` 或 GrowthBook `tengu_disable_streaming_to_non_streaming_fallback` 关闭。

8. **成功/失败日志**：
   - 成功时调用 `logAPISuccessAndDuration`，向 Statsig 输出 `tengu_api_success`，向 OTLP 输出 `api_request`。
   - 失败时调用 `logAPIError`，输出 `tengu_api_error` 和 OTLP `api_error`。
   - 若存在 `llmSpan`，调用 `endLLMRequestSpan` 完成分布式追踪。

### 3.3 重试与弹性（withRetry.ts）

`withRetry` 是一个生成器包装器，返回 `AsyncGenerator<SystemAPIErrorMessage, T>`。

- **重试策略**：默认最多 10 次（`DEFAULT_MAX_RETRIES`），指数退避 + 25% jitter，基础延迟 500ms。
- **529 Overloaded**：
  - 仅对 `FOREGROUND_529_RETRY_SOURCES`（主线程、agent、compact、hook 等）重试；后台任务（summary、title、suggestion）立即丢弃，避免级联放大。
  - 连续 3 次 529 后，若配置了 `fallbackModel`，抛出 `FallbackTriggeredError`，由 `query.ts` 切换模型重试。
- **Fast Mode 处理**：
  - 若 429/529 的 `Retry-After` < 20s，保持 fast mode 等待重试；否则触发 cooldown（默认 30min）。
  - 若 API 返回 `"Fast mode is not enabled"`，永久关闭 fast mode。
- **Persistent Retry（unattended 模式）**：
  - 当 `CLAUDE_CODE_UNATTENDED_RETRY` 开启且错误为 429/529 时，进入无限重试。
  - 长等待拆分为 30s chunk，期间 yield `SystemAPIErrorMessage` 作为心跳，防止远程容器因 idle 被杀死。
- **认证错误刷新**：401 / OAuth token revoked / Bedrock / Vertex 凭证过期时，清缓存并重新 `getClient()`。
- **最大 token 溢出**：解析 400 错误中的 `input length and \`max_tokens\` exceed context limit`，自动下调 `max_tokens` 后重试。

### 3.4 错误转换（errors.ts）

`getAssistantMessageFromError` 是一个巨大的 switch/case 工厂，将原始异常映射为结构化 `AssistantMessage`：

- **429 Rate Limit**：读取 `anthropic-ratelimit-unified-*` 新头，调用 `getRateLimitErrorMessage` 生成按 tier/overage 定制的提示；若存在 silent fallback（如 Opus→Sonnet），返回 `NO_RESPONSE_REQUESTED`。
- **Prompt Too Long**：提取 token 数放入 `errorDetails`，供 reactive compact 计算 gap。
- **Media Size**：PDF 页数超限、图片大小超限、多图尺寸超限，分别给出可恢复提示。
- **Auth**：x-api-key / OAuth revoked / org disabled / CCR JWT 失效等场景给出不同文案。
- **Tool 并发**：`tool_use` 与 `tool_result` 不匹配时，向 Statsig 发送 `tengu_tool_use_tool_result_mismatch_error`。

### 3.5 Prompt Cache Break Detection（promptCacheBreakDetection.ts）

两阶段设计：

1. **Phase 1 - `recordPromptState`**：在每次 API 调用前，对以下字段做哈希（Bun.hash 或 djb2）：
   - system prompt（含/不含 cache_control 两份哈希）
   - tool schemas（aggregate + per-tool）
   - model、fastMode、globalCacheStrategy、betas、autoMode、overage、cachedMC、effort、extraBodyParams
   - 记录变更明细（added/removed tools、char delta、beta diff 等）。

2. **Phase 2 - `checkResponseForCacheBreak`**：调用后比较 `cache_read_input_tokens`：
   - 若下降 >5% 且绝对值 > 2000 tokens，则判定为 cache break。
   - 结合 `pendingChanges` 和距上次 assistant message 的时间 gap（5min / 1h TTL）生成原因说明。
   - 向 Statsig 发送 `tengu_prompt_cache_break`；为 ant 用户写入 diff 文件到临时目录。

内存保护：`previousStateBySource` 最多保留 10 个 tracking key，防止子代理无限增长。

### 3.6 Files API（filesApi.ts）

- **下载**：`downloadFile` 使用 axios + `responseType: 'arraybuffer'`，对 5xx/网络错误做 3 次指数退避；401/403/404 立即失败。
- **上传**：`uploadFile` 手动构造 multipart/form-data（Buffer 拼接），限制单文件 500MB；同样 3 次退避。
- **并发**：`parallelWithLimit` 实现自定义 worker pool（默认并发 5）。
- **路径安全**：`buildDownloadPath` 使用 `path.normalize` 并拒绝 `..` 开头的遍历路径。

### 3.7 Session Ingress（sessionIngress.ts）

- **追加日志**：`appendSessionLog` 使用 `Last-Uuid` 头实现乐观并发控制；遇到 409 时，从响应头 `x-last-uuid` 或重新拉取全量日志来 adopt 服务端状态，然后重试。
- **Teleport 拉取**：`getTeleportEvents` 调用 CCR v2 Sessions API `/v1/code/sessions/{id}/teleport-events`，支持 cursor 分页（默认 1000/页，最多 100 页防护）。

---

## 四、关键代码路径与文件引用

### 4.1 主查询链路（用户输入 → 模型响应）

```
src/query.ts
  └── queryModelWithStreaming / queryModelWithoutStreaming
        └── src/services/api/claude.ts
              ├── getAnthropicClient()          → src/services/api/client.ts
              ├── withRetry()                   → src/services/api/withRetry.ts
              ├── getAssistantMessageFromError() → src/services/api/errors.ts
              ├── logAPIQuery / logAPIError / logAPISuccessAndDuration
              │                                 → src/services/api/logging.ts
              ├── recordPromptState / checkResponseForCacheBreak
              │                                 → src/services/api/promptCacheBreakDetection.ts
              └── createDumpPromptsFetch()      → src/services/api/dumpPrompts.ts (ant only)
```

### 4.2 启动初始化链路

```
src/main.tsx
  ├── fetchBootstrapData()          → src/services/api/bootstrap.ts
  ├── downloadSessionFiles()        → src/services/api/filesApi.ts
  ├── prefetchPassesEligibility()   → src/services/api/referral.ts
  └── checkGroveForNonInteractive() → src/services/api/grove.ts
```

### 4.3 会话持久化/迁移链路

```
src/utils/sessionStorage.ts
  └── sessionIngress.appendSessionLog / getSessionLogs
        → src/services/api/sessionIngress.ts

src/utils/teleport.tsx
  └── getTeleportEvents / getSessionLogsViaOAuth
        → src/services/api/sessionIngress.ts
```

### 4.4 辅助查询链路（Haiku / Side Question / Hooks / Agents）

```
src/utils/shell/prefix.ts          → queryHaiku()
src/utils/sessionTitle.ts          → queryHaiku()
src/utils/sideQuery.ts             → getAPIMetadata(), getAnthropicClient()
src/utils/hooks/apiQueryHookHelper.ts → queryModelWithoutStreaming()
src/tools/WebSearchTool/WebSearchTool.ts → queryModelWithStreaming()
src/components/agents/generateAgent.ts   → queryModelWithoutStreaming()
```

### 4.5 计费/配额/设置链路

```
src/commands/extra-usage/extra-usage-core.ts → adminRequests + usage + overageCreditGrant
src/components/Settings/Usage.tsx            → fetchUtilization()
src/components/LogoV2/OverageCreditUpsell.tsx → overageCreditGrant
src/utils/telemetry/bigqueryExporter.ts      → checkMetricsEnabled()
src/commands/review/reviewRemote.ts          → ultrareviewQuota + usage
```

---

## 五、依赖与外部交互

### 5.1 外部 SDK / 库

| 依赖 | 用途 |
|------|------|
| `@anthropic-ai/sdk` | 1P API 调用、类型定义、错误类（`APIError`, `APIConnectionTimeoutError`, `APIUserAbortError`） |
| `@anthropic-ai/bedrock-sdk` | Bedrock 提供商 |
| `@anthropic-ai/foundry-sdk` | Azure Foundry 提供商 |
| `@anthropic-ai/vertex-sdk` | GCP Vertex 提供商 |
| `@azure/identity` | Azure AD DefaultAzureCredential（Foundry 无 API key 时） |
| `google-auth-library` | Vertex GCP 认证 |
| `axios` | 非 SDK 路径的 REST 调用（bootstrap、files、session ingress、OAuth 端点等） |
| `lodash-es/memoize.js` | `getGroveSettings` / `getGroveNoticeConfig` 的会话级缓存 |
| `diff` | `promptCacheBreakDetection.ts` 生成 diff 文件 |

### 5.2 环境变量（关键子集）

| 变量 | 影响模块 | 作用 |
|------|----------|------|
| `ANTHROPIC_API_KEY` | `client.ts`, `errors.ts` | 1P API Key 认证 |
| `CLAUDE_CODE_USE_BEDROCK` | `client.ts` | 切换 Bedrock 提供商 |
| `CLAUDE_CODE_USE_FOUNDRY` | `client.ts` | 切换 Foundry 提供商 |
| `CLAUDE_CODE_USE_VERTEX` | `client.ts` | 切换 Vertex 提供商 |
| `ANTHROPIC_BASE_URL` | `client.ts`, `logging.ts` | 自定义 API 基地址 |
| `ANTHROPIC_CUSTOM_HEADERS` | `client.ts` | 注入自定义 HTTP 头 |
| `CLAUDE_CODE_EXTRA_BODY` | `claude.ts` | 向 API body 注入额外 JSON |
| `CLAUDE_CODE_EXTRA_METADATA` | `claude.ts` | 向 `metadata.user_id` 注入额外字段 |
| `CLAUDE_CODE_MAX_OUTPUT_TOKENS` | `claude.ts` | 覆盖默认 max_tokens |
| `CLAUDE_CODE_DISABLE_NONSTREAMING_FALLBACK` | `claude.ts` | 关闭流式→非流式降级 |
| `CLAUDE_ENABLE_STREAM_WATCHDOG` | `claude.ts` | 开启流式空闲看门狗 |
| `CLAUDE_CODE_UNATTENDED_RETRY` | `withRetry.ts` | 开启持久重试模式 |
| `CLAUDE_CODE_MAX_RETRIES` | `withRetry.ts` | 覆盖默认重试次数 |
| `DISABLE_PROMPT_CACHING*` | `claude.ts` | 关闭特定模型的 prompt caching |
| `ENABLE_PROMPT_CACHING_1H_BEDROCK` | `claude.ts` | Bedrock 用户开启 1h TTL |
| `API_TIMEOUT_MS` | `client.ts`, `claude.ts` | 请求超时 |

### 5.3 内部依赖（被调用方）

- `src/utils/auth.ts`：OAuth token 获取/刷新、订阅状态判断、`isClaudeAISubscriber()`。
- `src/utils/config.ts`：`getGlobalConfig` / `saveGlobalConfig`，用于缓存 bootstrap、Grove、referral、overage grant 等数据。
- `src/utils/betas.ts`：beta header 合并逻辑。
- `src/utils/messages.ts`：消息规范化、错误消息构造。
- `src/services/analytics/index.ts`：`logEvent`（Statsig）。
- `src/services/analytics/growthbook.ts`：功能开关与动态配置（off-switch、tool search、fast mode 等）。
- `src/services/compact/microCompact.ts` / `cachedMicrocompact.ts`：cache edits 消费与 pinned edits。
- `src/bootstrap/state.ts`：session 级 latch 状态（afk mode、fast mode、cache editing、thinking clear）。

---

## 六、风险、边界与改进建议

### 6.1 已识别的风险与边界

1. **流式空闲看门狗的竞态条件**
   - `streamIdleTimer` 在 `for await` 循环内通过 `resetStreamIdleTimer()` 重置，但如果在 `await generator.next()`（即 `withRetry` 的 yield 阶段）卡住，看门狗不会触发，因为计时器重置发生在拿到 chunk 之后。真正的“连接已建立但后续无数据”场景已被覆盖，但“连接半开”极端情况仍可能漏检。

2. **Prompt Cache Break Detection 的误报**
   - 虽然已排除 `defer_loading` tools 和 compaction/cache deletion，但 server-side routing 变化、模型内部 A/B 测试、或 KV cache 逐出仍可能导致 `cache_read_tokens` 下降，被标记为 break。注释中已说明 ~90% 的 "no client changes" break 属于 server-side，但事件仍会上报，可能增加噪音。

3. **非流式 fallback 与工具执行重复**
   - 在流式过程中若模型已触发 `tool_use`，fallback 到 non-streaming 后可能再次返回相同的 `tool_use`，导致工具被重复执行。已有 `CLAUDE_CODE_DISABLE_NONSTREAMING_FALLBACK` 开关和 GrowthBook kill switch，但默认仍开放 fallback。

4. **Files API 的 multipart 手动拼接**
   - `filesApi.ts` 使用 `Buffer.concat` 手动构造 multipart body，边界字符串使用 `randomUUID()`，虽碰撞概率极低，但缺少对文件名中引号的转义处理（`filename="${filename}"`），若文件名含 `"` 可能破坏格式。

5. **Session Ingress 的 409 恢复依赖服务端 `x-last-uuid`**
   - 若服务端未返回 `x-last-uuid` 且重新拉取全量日志也失败（空返回或网络中断），则直接放弃持久化，导致该会话日志丢失。

6. **Vertex GoogleAuth 实例未缓存**
   - `client.ts` 中每次 `getAnthropicClient()` 都新建 `GoogleAuth`，注释明确提到 TODO 需要缓存，但尚未实现。在高并发短请求场景下可能造成重复的 metadata server 查询（12s 超时风险已通过 `ANTHROPIC_VERTEX_PROJECT_ID` fallback 缓解）。

7. **`errors.ts` 的字符串匹配脆弱性**
   - 大量错误分支依赖 `error.message.includes('...')`，如 `"Fast mode is not enabled"`、`"prompt is too long"`、 `"image exceeds"` 等。API 文案微调即可导致分支失效，已有 TODO 希望替换为专用 response header。

### 6.2 改进建议

1. **统一错误码匹配机制**
   - 建议在后端推动标准化 `x-error-code` / `x-error-type` response header，逐步替换 `errors.ts` 和 `withRetry.ts` 中的字符串匹配，降低因 API 文案变更导致的回归风险。

2. **将 Files API multipart 构造迁移到标准库**
   - 使用 `form-data` 或 Node.js 原生 `FormData` + `Blob`（Node 18+）替代手动 Buffer 拼接，消除引号/换行符等边界格式风险。

3. **缓存 Vertex `GoogleAuth` 实例**
   - 按 `projectId + credentialsPath` 做 key，缓存 `GoogleAuth` 及其 `AuthClient`，减少重复认证开销。需设计失效策略（监听 `GOOGLE_APPLICATION_CREDENTIALS` 变化或定时刷新）。

4. **细化 Stream Watchdog 的覆盖范围**
   - 考虑在 `anthropic.beta.messages.create(...).withResponse()` 的 await 阶段也设置一个更短的 TTFB watchdog（如 30s），与 chunk-level watchdog 形成双层防护。

5. **Prompt Cache Break Detection 增加 server-side 白名单**
   - 当所有 client-side flags 为 false 且时间 gap < 5min 时，可直接归类为 `server_side_eviction` 而不写入 diff 文件，减少 ant 调试噪音和磁盘 I/O。

6. **提取 `claude.ts` 中的巨型函数**
   - `queryModel` 超过 1800 行，`paramsFromContext` 超过 200 行，职责过多（参数组装、流式解析、fallback、日志、资源清理）。建议将流式消费循环、非流式 fallback、参数构建分别提取为独立函数或策略类，提升可测试性和可读性。

7. **补充单元测试**
   - `src/services/api` 目录下目前**没有任何测试文件**。建议优先为以下高价值、高风险的纯函数补充测试：
     - `addCacheBreakpoints`（多种 skipCacheWrite / cachedMC 组合）
     - `adjustParamsForNonStreaming`
     - `getRetryDelay` / `parseMaxTokensContextOverflowError`
     - `formatAPIError` / `getAssistantMessageFromError` 的各分支
     - `recordPromptState` / `checkResponseForCacheBreak`

---

*文档结束*
