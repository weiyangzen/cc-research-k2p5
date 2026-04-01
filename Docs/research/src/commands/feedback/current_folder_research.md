# 研究文档：src/commands/feedback

## 1. 场景与职责

`src/commands/feedback` 是 Claude Code CLI 中负责**用户反馈与 Bug 报告收集**的 slash command 实现目录。用户通过输入 `/feedback [描述]` 或 `/bug [描述]` 触发该命令，进入一个交互式 TUI 流程，最终将会话上下文、环境信息、错误日志等打包提交到 Anthropic 后端，并可选择自动生成 GitHub issue 草稿。

该命令属于 **local-jsx 类型命令**，意味着它在终端内渲染 React/Ink 组件，而非直接生成文本回复。它在整个命令体系中被标记为：
- **REMOTE_SAFE_COMMANDS** 成员：在 `--remote` 远程控制模式下仍可用；
- 非 **BRIDGE_SAFE_COMMANDS** 成员：在移动/桥接客户端上被阻止（因为渲染 Ink UI）。

> 注意：本目录研究的范围是 `/feedback` **命令本身**及其直接依赖。代码库中另有一套独立的 **FeedbackSurvey** 满意度调查系统（`src/components/FeedbackSurvey/`），虽然名称相近且共享部分基础设施（如 `redactSensitiveInfo`、transcript 分享），但它是被动弹出的 survey，不是 slash command。下文会在"依赖与外部交互"章节说明两者的边界。

---

## 2. 功能点目的

### 2.1 命令入口 (`src/commands/feedback/index.ts`)
- **注册命令**：导出符合 `Command` 类型的对象，名称为 `feedback`，别名为 `bug`。
- **懒加载**：通过 `load: () => import('./feedback.js')` 延迟加载实际实现，减少启动开销。
- **启用门控 (`isEnabled`)**：在以下场景**禁用**该命令：
  - 使用第三方云服务（Bedrock / Vertex / Foundry）；
  - 环境变量 `DISABLE_FEEDBACK_COMMAND` 或 `DISABLE_BUG_COMMAND` 为真；
  - 处于 `essential-traffic-only` 隐私模式；
  - `USER_TYPE === 'ant'`（内部构建时剔除）；
  - 组织策略禁止 `allow_product_feedback`（ZDR / HIPAA 等合规场景）。

### 2.2 命令实现 (`src/commands/feedback/feedback.tsx`)
- **导出 `call` 函数**：符合 `LocalJSXCommandCall` 签名，接收 `onDone`、`context`、`args`。
- **导出 `renderFeedbackComponent`**：供外部（理论上）复用，用于渲染 `Feedback` 组件并传入 `abortSignal`、当前会话 `messages`、用户输入的初始描述等。

### 2.3 核心交互组件 (`src/components/Feedback.tsx`)
这是反馈流程的真正实现，包含四个步骤的状态机：

| 步骤 | 用户交互 | 目的 |
|------|----------|------|
| `userInput` | 多行文本输入 | 让用户描述问题 |
| `consent` | 确认页（Enter 同意，Esc 取消） | 明示数据收集范围：描述、环境信息、Git 元数据、当前会话 transcript |
| `submitting` | 只读 spinner | 向后端发送报告 |
| `done` | 成功/失败提示 | 显示 Feedback ID；按 Enter 可打开浏览器预填 GitHub issue |

#### 2.3.1 数据收集范围
提交 payload（`FeedbackData`）包含：
- `latestAssistantMessageId`：最后一次 assistant 消息的 requestId；
- `message_count`：当前会话消息数；
- `description`：用户输入的描述；
- `platform` / `terminal` / `version`：运行环境；
- `gitRepo`：是否在 Git 仓库中；
- `transcript`：经 `normalizeMessagesForAPI` 处理后的当前会话消息；
- `subagentTranscripts`：子代理（subagent / teammate）的会话记录；
- `rawTranscriptJsonl`：本地原始 JSONL 会话文件（大小上限 50MB，超限跳过）；
- `errors`：内存中的错误日志（经脱敏）；
- `lastApiRequest`：最后一次 API 请求信息。

#### 2.3.2 敏感信息脱敏 (`redactSensitiveInfo`)
在 `src/components/Feedback.tsx` 中实现，覆盖：
- Anthropic API keys (`sk-ant...`)
- AWS keys (`AKIA...`, `AWS...`)
- GCP keys (`AIza...`)
- GCP service accounts
- `x-api-key` / `authorization` / `bearer` 头部
- AWS/GCP/通用环境变量中的密钥值

该函数不仅用于反馈提交前的数据清洗，也被 `src/components/FeedbackSurvey/submitTranscriptShare.ts` 复用。

#### 2.3.3 GitHub Issue 自动生成
- 使用 `queryHaiku`（调用 Haiku 模型）基于用户描述生成一个技术性的 GitHub issue 标题（80 字符以内）。
- 若生成失败或标题包含 API 错误前缀，则回退到 `createFallbackTitle`（截取首行或生成 "Bug Report"）。
- 使用 `createGitHubIssueUrl` 构造带预填内容的 URL，受 **7250 字符**的 GitHub URL 长度限制，必要时对错误日志进行截断和编码安全处理。

---

## 3. 具体技术实现

### 3.1 关键流程

```
用户输入 /feedback [描述]
        │
        ▼
commands.ts 路由到 feedback command
        │
        ▼
feedback/index.ts 检查 isEnabled()
        │
        ▼
feedback.tsx::call() ──► renderFeedbackComponent()
        │
        ▼
Feedback.tsx 渲染 Ink Dialog
        │
   ┌────┴────┐
   ▼         ▼
userInput  consent
   │         │
   └────┬────┘
        ▼
   submitReport()
        │
   ┌────┴────┐
   ▼         ▼
success   failure
   │         │
   ▼         ▼
  done    保留输入，显示错误，可重试
   │
   ▼
可选：Enter 打开浏览器 GitHub issue URL
```

### 3.2 数据结构

**命令定义 (`Command` 类型)**
```ts
{
  type: 'local-jsx',
  name: 'feedback',
  aliases: ['bug'],
  description: 'Submit feedback about Claude Code',
  argumentHint: '[report]',
  isEnabled: () => boolean,
  load: () => Promise<{ call: LocalJSXCommandCall }>
}
```

**反馈数据 (`FeedbackData`)**
```ts
type FeedbackData = {
  latestAssistantMessageId: string | null;
  message_count: number;
  datetime: string;
  description: string;
  platform: string;
  gitRepo: boolean;
  version: string | null;
  transcript: Message[];
  subagentTranscripts?: { [agentId: string]: Message[] };
  rawTranscriptJsonl?: string;
  // 实际提交时还附加 terminal, errors, lastApiRequest
}
```

### 3.3 网络协议

**提交端点**
- URL: `POST https://api.anthropic.com/api/claude_cli_feedback`
- Headers: `Content-Type: application/json`, `User-Agent`, OAuth/API Key 认证头
- Timeout: 30 秒
- Body: `{ content: <jsonStringify(FeedbackData)> }`
- 成功响应：`{ feedback_id: string }`

**特殊错误处理**
- `403` + `permission_error` + 包含 "Custom data retention settings"：返回 `{ isZdrOrg: true }`，UI 提示"Feedback collection is not available for organizations with custom data retention policies"。
- 取消/中断：通过 `AbortSignal` 传递，不记录错误。

---

## 4. 关键代码路径与文件引用

### 4.1 本目录文件
| 文件 | 职责 |
|------|------|
| `src/commands/feedback/index.ts` | 命令注册、启用门控、懒加载入口 |
| `src/commands/feedback/feedback.tsx` | `call` 实现、`renderFeedbackComponent` 包装器 |

### 4.2 直接依赖的核心文件
| 文件 | 职责 |
|------|------|
| `src/components/Feedback.tsx` | 真正的 TUI 交互组件、状态机、数据收集、提交逻辑、GitHub URL 生成 |
| `src/commands.ts` | 命令总线，将 `feedback` 注入 `COMMANDS` 列表和 `REMOTE_SAFE_COMMANDS` |
| `src/types/command.ts` | `Command`、`LocalJSXCommandCall`、`LocalJSXCommandContext` 等类型定义 |
| `src/services/policyLimits/index.ts` | `isPolicyAllowed('allow_product_feedback')` 组织策略检查 |
| `src/utils/envUtils.ts` | `isEnvTruthy` 环境变量解析 |
| `src/utils/privacyLevel.ts` | `isEssentialTrafficOnly` 隐私级别判断 |
| `src/utils/sessionStorage.ts` | `getTranscriptPath`、`loadAllSubagentTranscriptsFromDisk`、`extractTeammateTranscriptsFromTasks`、`MAX_TRANSCRIPT_READ_BYTES` |
| `src/utils/messages.ts` | `getLastAssistantMessage`、`normalizeMessagesForAPI` |
| `src/utils/auth.ts` | `checkAndRefreshOAuthTokenIfNeeded` |
| `src/utils/http.ts` | `getAuthHeaders`、`getUserAgent` |
| `src/utils/git.ts` | `getIsGit`、`getGitState` |
| `src/utils/log.ts` | `getInMemoryErrors`、`logError` |
| `src/services/api/claude.ts` | `queryHaiku` 用于生成 issue 标题 |
| `src/services/api/errors.ts` | `startsWithApiErrorPrefix` |
| `src/services/analytics/index.ts` | `logEvent` 用于埋点 (`tengu_bug_report_submitted` 等) |
| `src/services/analytics/firstPartyEventLogger.ts` | `logEventTo1P` 用于 BQ 1P 事件 |

### 4.3 相关但边界清晰的系统
| 文件/目录 | 说明 |
|-----------|------|
| `src/components/FeedbackSurvey/` | 独立的满意度调查系统（session survey / memory survey / post-compact survey），与 `/feedback` 命令不是同一入口，但共享 `redactSensitiveInfo` 和 `submitTranscriptShare` |
| `src/components/FeedbackSurvey/submitTranscriptShare.ts` | 分享 transcript 到 `api/claude_code_shared_session_transcripts`，被 survey 系统调用 |

---

## 5. 依赖与外部交互

### 5.1 上游调用方
- **`src/commands.ts`**：唯一将 `feedback` 命令注册到全局命令列表的地方。用户通过 REPL 输入 `/feedback` 或 `/bug` 时，由命令解析器路由到此处。
- **（间接）REPL / TUI 层**：`local-jsx` 命令的通用执行器会调用 `load()` 获取模块，再调用 `call()`，传入 `ToolUseContext` + `LocalJSXCommandContext`。

### 5.2 下游被调用方
- **`src/components/Feedback.tsx`**：命令层唯一的渲染目标，所有业务逻辑下沉到该组件。
- **Anthropic API**：
  - `POST /api/claude_cli_feedback` —— 提交反馈报告；
  - `queryHaiku` 内部调用 Anthropic API —— 生成 GitHub issue 标题。
- **本地文件系统**：
  - 读取 `~/.claude.json`（通过 `getGlobalConfig` 间接，但反馈命令本身不直接读写配置）；
  - 读取会话 transcript JSONL（`getTranscriptPath`）和子代理 transcript 文件。
- **Git 子进程**：`getGitState`、`getIsGit` 会执行 `git` 命令获取分支、commit hash、remote URL、dirty 状态。

### 5.3 与 FeedbackSurvey 系统的关系
- **共享**：
  - `redactSensitiveInfo`（`src/components/Feedback.tsx` 导出，被 `submitTranscriptShare.ts` 导入）；
  - transcript 收集基础设施（`sessionStorage.ts` 中的函数）；
  - 组织策略检查（`isPolicyAllowed('allow_product_feedback')`）。
- **不共享**：
  - `/feedback` 命令不走 `useFeedbackSurvey`、`useSurveyState`、`FeedbackSurveyView` 等 survey 组件；
  - `/feedback` 提交到 `/api/claude_cli_feedback`，而 survey 的 transcript 分享提交到 `/api/claude_code_shared_session_transcripts`。

---

## 6. 风险、边界与改进建议

### 6.1 风险与边界

1. **隐私与合规边界**
   - 反馈提交包含**完整会话 transcript**（含用户可能粘贴的敏感代码、路径、token）。虽然做了 `redactSensitiveInfo`，但正则脱敏是启发式的，无法保证 100% 覆盖。
   - ZDR（Zero Data Retention）/ HIPAA 组织会被后端 403 拒绝，但 UI 层也做了二次检查（`isPolicyAllowed`）。若策略缓存过期或网络异常导致检查失败，存在误提交风险（虽然后端会最终拦截）。

2. **文件大小与 OOM 边界**
   - `MAX_TRANSCRIPT_READ_BYTES = 50MB`。若原始 JSONL 超过 50MB，`rawTranscriptJsonl` 字段会被跳过，但 `normalizeMessagesForAPI(messages)` 仍在内存中处理消息数组。对于超长会话，内存占用仍可能较高。
   - `jsonStringify` 被用于序列化整个 payload，若消息极多，可能产生巨大的临时字符串。

3. **网络超时与用户体验**
   - 提交超时为 30 秒。在网络差或后端慢时，用户会长时间卡在 `submitting` 状态，且没有进度指示或取消提示（虽然 `AbortSignal` 理论上支持中断，但 UI 未显式引导）。

4. **GitHub URL 长度截断的精确性**
   - `GITHUB_URL_LIMIT = 7250` 是实验值。若 GitHub 实际限制变化，可能导致 URL 被截断或打开失败。
   - 截断逻辑对 `%XX` 编码序列做了保护，但仍存在极端情况下截断到不合法 URL 的风险。

5. **内部构建剔除**
   - `USER_TYPE === 'ant'` 时命令被禁用。这意味着内部测试人员无法通过 `/feedback` 提交问题，可能依赖其他渠道（如内部 issue tracker），但代码中未提供替代入口。

6. **无单元测试覆盖**
   - 搜索整个仓库，未找到针对 `src/commands/feedback/` 或 `src/components/Feedback.tsx` 的 `*.test.ts(x)` 文件。`redactSensitiveInfo` 这类安全关键函数缺乏自动化回归测试。

### 6.2 改进建议

1. **增强脱敏测试**
   - 为 `redactSensitiveInfo` 添加独立单元测试，覆盖 API key、Bearer token、环境变量、边界字符等场景，防止未来正则改动导致漏脱敏。

2. **分块/流式提交大 transcript**
   - 对于消息量极大的会话，考虑在 `normalizeMessagesForAPI` 后增加长度检查，若序列化后超过某个阈值（如 5MB），仅提交最近 N 条消息或摘要，避免一次性产生超大 JSON 字符串。

3. **优化 submitting 状态的可中断性**
   - 在 `submitting` UI 中增加提示文案（如 "Press Esc to cancel"），并确保 `Dialog` 的 `onCancel` 在该状态下能正确触发 `abortSignal.abort()`。

4. **统一 FeedbackSurvey 与 /feedback 的 transcript 分享入口**
   - 当前 `/feedback` 命令提交到 `claude_cli_feedback`，而 survey 的 transcript 分享走 `claude_code_shared_session_transcripts`。若产品目标一致，可考虑让 `/feedback` 命令在提交后也提供"分享 transcript"的复选框，统一用户体验。

5. **增加命令测试桩**
   - 为 `feedback.tsx` 的 `call` 函数和 `Feedback` 组件的核心状态转换（`userInput` → `consent` → `submitting` → `done`）添加组件级或集成级测试，使用 Ink 的测试渲染器模拟输入和提交。

6. **GitHub URL 长度硬编码的文档化**
   - 在 `GITHUB_URL_LIMIT` 旁补充注释，说明 7250 的测试方法（浏览器、GitHub 服务端实际行为），便于后续维护者验证。
