# 研究文档：src/commands/rename

## 1. 场景与职责

`src/commands/rename` 实现了 Claude Code 的 `/rename` 斜杠命令，用于让用户显式地重命名当前会话。该命令属于 **local-jsx** 类型命令，执行后立即生效（`immediate: true`），不需要等待模型停止点。

### 核心职责
- **用户显式重命名**：允许用户通过 `/rename <name>` 给当前会话指定一个自定义名称。
- **AI 自动生成名称**：当用户不提供名称时（`/rename`），基于当前对话上下文调用 Haiku 模型生成一个 2-4 词的 kebab-case 名称。
- **多端状态同步**：将会话名称持久化到本地 JSONL 转录文件，并在 REPL Bridge（远程控制/Claude.ai 网页端）连接活跃时，同步更新云端会话标题。
- **Agent 名称同步**：同时更新 `standaloneAgentContext.name`，影响 prompt bar 等 UI 区域的显示名称。

### 使用场景
- 用户在 `--resume` 列表中希望看到可识别的会话标题，而非默认的 "Fix login button on mobile" 等自动推导标题。
- 用户通过 `/remote-control` 开启 Bridge 后，在 claude.ai/code 的会话列表中显示自定义标题。
- 与 `initReplBridge.ts` 中的自动标题推导形成互补：`/rename` 提供的是**显式标题**，优先级高于自动推导的标题。

---

## 2. 功能点目的

### 2.1 命令元数据（`src/commands/rename/index.ts`）

```typescript
const rename = {
  type: 'local-jsx',
  name: 'rename',
  description: 'Rename the current conversation',
  immediate: true,
  argumentHint: '[name]',
  load: () => import('./rename.js'),
} satisfies Command
```

- `type: 'local-jsx'`：命令在本地执行，通过 JSX/React UI 框架渲染结果（虽然本命令实际只返回文本结果）。
- `immediate: true`：绕过命令队列，用户输入后立即执行，无需等待模型回合结束。
- `argumentHint: '[name]'`：在自动补全中提示可选参数。

### 2.2 主执行逻辑（`src/commands/rename/rename.ts`）

`call` 函数签名：
```typescript
export async function call(
  onDone: LocalJSXCommandOnDone,
  context: ToolUseContext & LocalJSXCommandContext,
  args: string,
): Promise<null>
```

执行流程：
1. **Teammate 拦截**：如果当前会话是一个 swarm teammate（`isTeammate()` 返回 true），则拒绝重命名，提示 "Teammate names are set by the team leader"。
2. **名称来源决策**：
   - 若 `args` 为空或仅空白，调用 `generateSessionName()` 自动生成。
   - 否则使用用户输入的 `args.trim()` 作为新名称。
3. **持久化 custom title**：调用 `saveCustomTitle(sessionId, newName, fullPath)` 将 `{"type":"custom-title", "customTitle": "...", "sessionId": "..."}` 写入当前会话的 JSONL 转录文件。
4. **Bridge 标题同步（best-effort）**：如果 `context.getAppState().replBridgeSessionId` 存在，动态导入 `../../bridge/createSession.js` 并调用 `updateBridgeSessionTitle()`，通过 PATCH `/v1/sessions/{id}` 更新云端标题。错误被静默吞掉（`.catch(() => {})`）。
5. **Agent 名称同步**：调用 `saveAgentName(sessionId, newName, fullPath)` 写入 `{"type":"agent-name", ...}` 到 JSONL，并更新 `AppState.standaloneAgentContext.name`。
6. **回调完成**：调用 `onDone(\`Session renamed to: \${newName}\`, { display: 'system' })` 在 UI 中显示系统消息。

### 2.3 AI 名称生成（`src/commands/rename/generateSessionName.ts`）

```typescript
export async function generateSessionName(
  messages: Message[],
  signal: AbortSignal,
): Promise<string | null>
```

- 输入：当前会话在 compact boundary 之后的消息数组（由 `getMessagesAfterCompactBoundary` 提供）。
- 预处理：`extractConversationText(messages)` 过滤出用户/助手的非 meta、非非人类来源消息，拼接为文本，并截取最后 1000 字符。
- 模型调用：通过 `queryHaiku()` 向 Haiku 模型发送请求，system prompt 要求生成 "short kebab-case name (2-4 words)"。
- 输出格式：强制 JSON Schema，`{ "name": string }`。
- 容错：若对话为空、Haiku 返回不可解析内容、或网络/超时/限流错误，均返回 `null`，主逻辑会回退到提示用户手动输入。
- 日志策略：错误使用 `logForDebugging` 而非 `logError`，因为该函数在 `initReplBridge.ts` 中每第 3 条桥接消息会被自动调用，高频错误不应污染错误日志文件。

---

## 3. 具体技术实现

### 3.1 关键流程

```
用户输入 /rename [name]
        │
        ▼
┌─────────────────┐
│  isTeammate()   │ ──Yes──► 拒绝，onDone 返回
└─────────────────┘
        │ No
        ▼
┌─────────────────┐
│ args 是否为空？  │
└─────────────────┘
   Yes │              No │
      ▼                ▼
┌──────────────┐   ┌─────────────┐
│generateSession│   │ newName=args│
│    Name()     │   │   .trim()   │
└──────────────┘   └─────────────┘
        │                │
        └────────┬───────┘
                 ▼
        ┌─────────────────┐
        │ saveCustomTitle │ ──► 写入 JSONL (type: custom-title)
        └─────────────────┘
                 │
        ┌─────────────────┐
        │ replBridgeSessionId?
        └─────────────────┘
           Yes │         No │
              ▼            │
        ┌─────────────────┐│
        │updateBridgeSession││
        │     Title()      ││ (fire-and-forget)
        └─────────────────┘│
                 │         │
                 ▼         │
        ┌─────────────────┐
        │  saveAgentName  │ ──► 写入 JSONL (type: agent-name)
        └─────────────────┘
                 │
        ┌─────────────────┐
        │ setAppState()   │ ──► standaloneAgentContext.name = newName
        └─────────────────┘
                 │
                 ▼
        onDone("Session renamed to: ...")
```

### 3.2 关键数据结构

#### 3.2.1 命令类型定义（`src/types/command.ts`）

`rename` 属于 `LocalJSXCommand`，其 `call` 签名：
```typescript
export type LocalJSXCommandCall = (
  onDone: LocalJSXCommandOnDone,
  context: ToolUseContext & LocalJSXCommandContext,
  args: string,
) => Promise<React.ReactNode>
```

`onDone` 回调支持配置：
```typescript
export type LocalJSXCommandOnDone = (
  result?: string,
  options?: {
    display?: CommandResultDisplay  // 'skip' | 'system' | 'user'
    shouldQuery?: boolean
    metaMessages?: string[]
    nextInput?: string
    submitNextInput?: boolean
  },
) => void
```

#### 3.2.2 AppState 中的相关字段（`src/state/AppStateStore.ts`）

```typescript
replBridgeSessionId: string | undefined   // CCR 云端会话 ID
standaloneAgentContext?: {
  name?: string
  color?: string
}
```

#### 3.2.3 转录文件中的元数据条目（`src/utils/sessionStorage.ts`）

```typescript
// custom-title 条目
{ type: 'custom-title', customTitle: string, sessionId: UUID }

// agent-name 条目
{ type: 'agent-name', agentName: string, sessionId: UUID }
```

这些条目以 JSON Lines 格式追加到 `~/.claude/projects/<sanitized_cwd>/<sessionId>.jsonl`。

### 3.3 协议与 API

#### 3.3.1 Bridge 会话标题更新协议

`src/bridge/createSession.ts` 中的 `updateBridgeSessionTitle`：
- **HTTP 方法**：`PATCH /v1/sessions/{compatId}`
- **请求体**：`{ title: string }`
- **认证**：OAuth access token（优先使用 `CLAUDE_BRIDGE_OAUTH_TOKEN` 覆盖值）。
- **Org 头**：`x-organization-uuid`
- **Beta 头**：`anthropic-beta: ccr-byoc-2025-07-29`
- **Session ID 兼容处理**：调用 `toCompatSessionId(sessionId)` 将 `cse_*` 或 `session_*` ID 转换为网关兼容格式。
- **超时**：10 秒
- **错误处理**：完全静默，所有错误仅通过 `logForDebugging` 记录，不抛异常。

#### 3.3.2 Haiku 名称生成协议

`src/services/api/claude.ts` 中的 `queryHaiku`：
- 使用 `getSmallFastModel()` 获取模型（通常为 Haiku）。
- `thinkingConfig: { type: 'disabled' }`
- `outputFormat` 为 JSON Schema，强制模型返回结构化 JSON。
- 通过 `withVCR` 包装，支持 VCR 录制/回放（测试用途）。

---

## 4. 关键代码路径与文件引用

### 4.1 本目录文件

| 文件 | 职责 |
|------|------|
| `src/commands/rename/index.ts` | 命令注册表条目，声明命令元数据（`type: 'local-jsx'`, `immediate: true`） |
| `src/commands/rename/rename.ts` | 主执行逻辑：`call` 函数，处理参数、持久化、Bridge 同步、Agent 名称更新 |
| `src/commands/rename/generateSessionName.ts` | AI 自动生成 kebab-case 会话名称，基于 Haiku 模型 |

### 4.2 直接调用方

| 文件 | 调用方式 | 说明 |
|------|----------|------|
| `src/commands.ts` | `import rename from './commands/rename/index.js'` | 将 `rename` 注册进内置命令列表 `COMMANDS()` |

### 4.3 被调用方（依赖下游）

| 文件 | 被调用的符号 | 作用 |
|------|--------------|------|
| `src/bootstrap/state.ts` | `getSessionId()` | 获取当前会话 UUID |
| `src/utils/sessionStorage.ts` | `getTranscriptPath()`, `saveCustomTitle()`, `saveAgentName()` | 转录路径解析与元数据持久化 |
| `src/utils/messages.ts` | `getMessagesAfterCompactBoundary()` | 获取 compact boundary 之后的消息，作为 AI 生成标题的上下文 |
| `src/utils/sessionTitle.ts` | `extractConversationText()` | 将消息数组扁平化为纯文本 |
| `src/utils/teammate.ts` | `isTeammate()` | 判断当前是否为 swarm teammate |
| `src/bridge/bridgeConfig.ts` | `getBridgeBaseUrlOverride()`, `getBridgeTokenOverride()` | 获取 Bridge 的 ant-only 开发覆盖配置 |
| `src/bridge/createSession.ts` | `updateBridgeSessionTitle()` (动态导入) | 同步更新 CCR 云端会话标题 |
| `src/services/api/claude.ts` | `queryHaiku()` | 调用 Haiku 模型生成名称 |
| `src/utils/debug.ts` | `logForDebugging()` | 调试日志记录 |
| `src/utils/errors.ts` | `errorMessage()` | 错误对象转字符串 |
| `src/utils/json.ts` | `safeParseJSON()` | 安全解析 JSON |
| `src/utils/messages.ts` | `extractTextContent()` | 从消息内容块中提取文本 |
| `src/utils/systemPromptType.ts` | `asSystemPrompt()` | 将字符串数组标记为 SystemPrompt 品牌类型 |

### 4.4 相关调用方（读取 custom-title / agent-name）

| 文件 | 读取的符号 | 作用 |
|------|------------|------|
| `src/bridge/initReplBridge.ts` | `getCurrentSessionTitle()` | Bridge 初始化时读取 `/rename` 设置的标题，作为云端会话初始标题 |
| `src/utils/standaloneAgent.ts` | `appState.standaloneAgentContext?.name` | 获取独立 agent 显示名称 |
| `src/screens/REPL.tsx` | `saveCustomTitle`, `saveAgentName` (间接通过命令系统) | UI 层消费重命名结果 |
| `src/components/Settings/Status.tsx` | `getCurrentSessionTitle` | 状态显示 |
| `src/components/StatusLine.tsx` | `getCurrentSessionTitle` | 状态栏显示 |

---

## 5. 依赖与外部交互

### 5.1 运行时依赖

1. **本地文件系统**：通过 `sessionStorage.ts` 的 `appendEntryToFile` 同步写入 JSONL 转录文件（`fs.appendFileSync`）。若目录不存在则自动 `mkdirSync`。
2. **Anthropic API（Haiku）**：`generateSessionName.ts` 调用 `queryHaiku`，产生一次额外的模型调用。该调用在自动重命名场景下是必需的。
3. **CCR Bridge API**：当用户启用了 `/remote-control`（`replBridgeSessionId` 存在）时，会发起一次 PATCH 请求到 `BASE_API_URL/v1/sessions/{id}`。
4. **AppState（Zustand Store）**：`rename.ts` 通过 `context.setAppState` 更新 `standaloneAgentContext.name`，触发 React 组件重渲染。
5. **并发会话注册表**：`saveAgentName` 内部调用 `updateSessionName()`（来自 `concurrentSessions.ts`），更新 `~/.claude/sessions/{pid}.json` 中的 `name` 字段，供 `claude ps` 等命令展示。

### 5.2 配置与环境变量

- `CLAUDE_BRIDGE_OAUTH_TOKEN` / `CLAUDE_BRIDGE_BASE_URL`：ant-only 开发覆盖，影响 Bridge 标题同步的目标和认证（`bridgeConfig.ts`）。
- `USER_TYPE === 'ant'`：控制覆盖配置是否生效。
- `getOauthConfig().BASE_API_URL`：生产环境的 Bridge API 基础 URL。

### 5.3 导入关系图（简化）

```
src/commands/rename/index.ts
    └── src/commands/rename/rename.ts
            ├── src/bootstrap/state.ts (getSessionId)
            ├── src/bridge/bridgeConfig.ts (getBridgeBaseUrlOverride, getBridgeTokenOverride)
            ├── src/Tool.ts (ToolUseContext 类型)
            ├── src/types/command.ts (LocalJSXCommandContext, LocalJSXCommandOnDone)
            ├── src/utils/messages.ts (getMessagesAfterCompactBoundary)
            ├── src/utils/sessionStorage.ts (getTranscriptPath, saveCustomTitle, saveAgentName)
            ├── src/utils/teammate.ts (isTeammate)
            └── src/commands/rename/generateSessionName.ts
                    ├── src/services/api/claude.ts (queryHaiku)
                    ├── src/types/message.ts (Message)
                    ├── src/utils/debug.ts (logForDebugging)
                    ├── src/utils/errors.ts (errorMessage)
                    ├── src/utils/json.ts (safeParseJSON)
                    ├── src/utils/messages.ts (extractTextContent)
                    ├── src/utils/sessionTitle.ts (extractConversationText)
                    └── src/utils/systemPromptType.ts (asSystemPrompt)
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 Teammate 重命名被硬拦截
`isTeammate()` 同时检查 `AsyncLocalStorage`（in-process teammate）和 `dynamicTeamContext`（tmux teammate）。如果未来出现第三种 teammate 运行模式（如独立进程但通过其他 IPC 机制），此处可能漏判。不过目前 teammate 体系只有这两种，风险可控。

#### 6.1.2 Bridge 标题同步的静默失败
`updateBridgeSessionTitle` 的错误被完全吞掉（`.catch(() => {})`）。这意味着用户重命名后，如果 Bridge 网络故障或 OAuth 过期，本地显示已更新但 claude.ai 上仍显示旧标题，且用户不会收到任何提示。虽然这是 "best-effort" 设计，但缺乏反馈可能导致用户困惑。

#### 6.1.3 自动生成的名称质量依赖 Haiku
`generateSessionName` 在对话为空时返回 `null`，这是合理的。但如果对话非常短（例如只有一条 "hi"），Haiku 仍可能生成一个意义不大的名称（如 "greeting-exchange"）。此外，Haiku 调用失败率在网络不稳定时上升，导致自动重命名频繁回退到手动提示。

#### 6.1.4 同步文件写入的异常处理
`appendEntryToFile` 使用 `fs.appendFileSync` 同步写入。虽然它在 `catch` 中做了 `mkdirSync` 重试，但如果磁盘满、权限被拒绝或文件系统只读，重命名操作会静默失败（`saveCustomTitle` 和 `saveAgentName` 没有将 `appendEntryToFile` 的异常向上传播）。

#### 6.1.5 `getMessagesAfterCompactBoundary` 与 `HISTORY_SNIP` 的交互
当 `feature('HISTORY_SNIP')` 开启时，`getMessagesAfterCompactBoundary` 会进一步调用 `projectSnippedView`，这可能导致用于生成标题的消息上下文被截断，生成的名称无法反映完整对话主题。

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| `/rename`（无参数）且对话为空 | `generateSessionName` 返回 `null`，提示 "Could not generate a name: no conversation context yet. Usage: /rename <name>" |
| `/rename`（无参数）且 Haiku 超时 | 同样返回 `null`，提示用户手动输入 |
| `/rename   `（仅空白） | 视为空参数，走自动生成逻辑 |
| 当前为 teammate | 立即拒绝，提示由 team leader 设置名称 |
| Bridge 未连接 | 仅本地持久化，不发起网络请求 |
| Bridge 连接中但 `replBridgeSessionId` 为 falsy | 同上 |
| 名称包含前后空格 | `args.trim()` 处理，不会保留 |

### 6.3 改进建议

1. **增强 Bridge 同步反馈**：
   - 可考虑在 `updateBridgeSessionTitle` 失败时向用户显示一条低调的警告（如 `onDone` 的 message 追加 "(remote title sync failed)"），或至少在高频失败时记录到 `logError` 以便运维发现。

2. **为自动生成添加本地回退**：
   - 当 Haiku 不可用时，可基于 `extractConversationText` 的前几个词做一个简单的本地 kebab-case 转换（如取前 3 个非停用词），减少对用户手动输入的依赖。

3. **统一标题生成入口**：
   - 代码库中存在两个 Haiku 标题生成器：`src/utils/sessionTitle.ts` 的 `generateSessionTitle`（sentence-case，3-7 词，供 Bridge 自动推导使用）和 `src/commands/rename/generateSessionName.ts`（kebab-case，2-4 词）。
   - 虽然注释中说明了 backwards compat，但长期维护两个独立的 prompt + schema 容易漂移。建议将 `generateSessionName.ts` 重构为 `sessionTitle.ts` 的一个变体调用（传入 prompt 变体和输出格式）。

4. **添加单元测试覆盖**：
   - 当前 `src/commands/rename` 目录下没有任何 `.test.ts` 文件。
   - 建议至少覆盖：
     - `isTeammate() === true` 时的拒绝行为。
     - 空参数时 `generateSessionName` 的 mock 调用与 `null` 回退。
     - 非空参数时的 `saveCustomTitle` + `saveAgentName` + `setAppState` 调用断言。
     - `replBridgeSessionId` 存在时 `updateBridgeSessionTitle` 的动态导入与调用断言。

5. **考虑并发重命名的竞态**：
   - 如果用户在极短时间内连续执行两次 `/rename`，`saveCustomTitle` 和 `saveAgentName` 都使用同步 `appendFileSync`，顺序由 Node 事件循环保证，但 `setAppState` 的更新可能存在闭包竞态（读取旧 state）。虽然实际场景中几乎不可能触发，但使用函数式 `setAppState(prev => ...)` 已经缓解了大部分风险。

---

*文档生成时间：2026-03-31*  
*研究范围：src/commands/rename 及其直接上下文依赖（调用方、被调用方、配置、测试、脚本）*
