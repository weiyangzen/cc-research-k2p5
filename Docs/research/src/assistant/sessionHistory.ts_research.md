# 研究报告：`src/assistant/sessionHistory.ts`

> 研究范围：以 `src/assistant/sessionHistory.ts` 为核心，覆盖其直接调用方、被调用方、相关配置、类型定义、UI 集成及运行时上下文。不包含 README / docs / Docs 等文档目录的主动研究。
> 
> 研究时间：2026-04-01

---

## 1. 场景与职责

`sessionHistory.ts` 是 **Claude Code CLI** 中用于读取远程 Session 历史事件的底层 HTTP 分页客户端。它服务于 `claude assistant <sessionId>`（内部代号 KAIROS）的 **viewer-only 模式**：用户可以在本地终端以“只读观众”身份查看正在远程运行的 CCR（Claude Code Remote）会话历史。

在该场景下：
- 远程会话由云端 Worker 实际执行（WebSocket 实时推送新消息）。
- 本地 REPL 需要能够**向上滚动加载更早的历史消息**（类似聊天软件的“上拉加载更多”）。
- `sessionHistory.ts` 负责通过 **Anthropic Sessions API** 按页拉取事件，并提供给上层 React Hook `useAssistantHistory` 做无限滚动与视口锚定。

**核心职责**：
1. 为指定 `sessionId` 构造带 OAuth 认证的 API 请求上下文。
2. 以分页方式（cursor-based）从 `/v1/sessions/{sessionId}/events` 拉取事件。
3. 将原始 API 响应转换为内部类型 `HistoryPage`，供消费层统一处理。

---

## 2. 功能点目的

| 功能点 | 目的 |
|--------|------|
| `HISTORY_PAGE_SIZE` | 固定每页 100 条事件，平衡请求次数与单次响应体积。 |
| `createHistoryAuthCtx(sessionId)` | 一次性准备认证信息（accessToken、orgUUID、baseUrl、headers），避免每页请求重复读取 keychain / 计算 headers。 |
| `fetchLatestEvents(ctx, limit)` | 获取**最新一页**事件（`anchor_to_latest=true`），用于组件挂载时的初始填充。 |
| `fetchOlderEvents(ctx, beforeId, limit)` | 基于上一页最旧事件的 `firstId` 作为 `before_id` 游标，获取**更旧一页**事件，用于无限滚动。 |
| `fetchPage` (内部) | 统一封装 axios GET、15 秒超时、全状态码放行（`validateStatus: () => true`）、错误降级（catch → null）。 |

**设计意图**：
- 将“认证准备”与“数据拉取”解耦：`createHistoryAuthCtx` 是异步的（需要读取 OAuth token），而 `fetchLatestEvents` / `fetchOlderEvents` 可同步复用该上下文多次发请求。
- 失败静默：任何网络或 HTTP 非 200 响应都返回 `null`，由上层（`useAssistantHistory`）决定如何向用户展示重试或失败占位。

---

## 3. 具体技术实现

### 3.1 关键数据结构

```ts
// src/assistant/sessionHistory.ts
export type HistoryPage = {
  /** 页内按时间正序排列的事件数组 */
  events: SDKMessage[]
  /** 本页最旧事件的 ID，可作为下一页 before_id 游标 */
  firstId: string | null
  /** 是否还有更旧的事件 */
  hasMore: boolean
}

type SessionEventsResponse = {
  data: SDKMessage[]
  has_more: boolean
  first_id: string | null
  last_id: string | null
}

export type HistoryAuthCtx = {
  baseUrl: string
  headers: Record<string, string>
}
```

- `SDKMessage` 来自 `src/entrypoints/agentSdkTypes.js`（实际定义在 `src/entrypoints/sdk/coreTypes.generated.ts`），是 CCR 后端与 CLI 之间的标准消息格式，包含 `assistant` / `user` / `system` / `stream_event` / `result` 等多种 `type`。

### 3.2 认证与请求头

`createHistoryAuthCtx` 调用链：
1. `prepareApiRequest()`（`src/utils/teleport/api.ts`）
   - 从 `getClaudeAIOAuthTokens()` 获取 `accessToken`。
   - 异步获取 `orgUUID`（`getOrganizationUUID`，`src/services/oauth/client.js`）。
   - 若未登录或获取失败则抛出明确错误（要求用户 `/login`）。
2. `getOauthConfig().BASE_API_URL`（`src/constants/oauth.ts`）
   - 根据环境变量决定指向 prod / staging / local / custom-oauth 的 API 基地址。
3. 组装 Headers：
   - `Authorization: Bearer {accessToken}`
   - `Content-Type: application/json`
   - `anthropic-version: 2023-06-01`
   - `anthropic-beta: ccr-byoc-2025-07-29`
   - `x-organization-uuid: {orgUUID}`

### 3.3 分页协议

API Endpoint：`GET {BASE_API_URL}/v1/sessions/{sessionId}/events`

| 调用函数 | Query 参数 | 语义 |
|----------|------------|------|
| `fetchLatestEvents` | `limit`, `anchor_to_latest=true` | 返回时间轴上**最后 `limit` 条**事件，正序排列。`has_more=true` 表示还有更旧事件。 |
| `fetchOlderEvents` | `limit`, `before_id={beforeId}` | 返回严格早于 `beforeId` 的 `limit` 条事件，正序排列。 |

**注意**：
- 返回的 `data` 在页内是** chronological order**（由旧到新）。
- `first_id` 是本页最旧事件的 ID，因此作为“下一页更旧”的游标。
- `last_id` 当前未被消费层使用。

### 3.4 上层消费：useAssistantHistory（无限滚动与视口锚定）

`src/hooks/useAssistantHistory.ts` 是唯一调用 `sessionHistory.ts` 导出函数的生产代码。

#### 3.4.1 生命周期

1. **Mount 初始加载**：
   - `useEffect` 在 `enabled`（即 `config.viewerOnly === true`）时触发。
   - 调用 `createHistoryAuthCtx(config.sessionId)` 创建 `ctxRef`。
   - 调用 `fetchLatestEvents(ctx)` 获取最新一页。
   - 设置 `fillBudgetRef.current = MAX_FILL_PAGES`（10），触发“填充视口”链式加载。
   - 通过 `prepend(page, true)` 将消息插入到 `messages` 数组头部。

2. **用户上滚触发加载更旧**：
   - REPL 将 `maybeLoadOlder` 注册到 `ScrollKeybindingHandler` 的 `onScroll` 合成事件。
   - 当 `scrollTop < PREFETCH_THRESHOLD_ROWS`（40 行）且不在加载中时，调用 `loadOlder()`。
   - `loadOlder` 使用当前 `cursorRef.current`（即上一页的 `firstId`）调用 `fetchOlderEvents`。
   - 成功则 `prepend(page, false)`；失败则在头部插入失败占位文案，保留 cursor 以便下次重试。

3. **Scroll-Anchor（视口锚定）**：
   - 在 `prepend` 非初始调用时，先快照当前 `ScrollBoxHandle.getFreshScrollHeight()` 和本次 prepend 的消息数。
   - `setMessages` 完成后，`useLayoutEffect` 读取新的 `getFreshScrollHeight()`，计算高度差 `delta`。
   - 若用户未处于 sticky bottom，则执行 `scrollBy(delta)`，使用户视线保持在原来的消息位置。
   - 同时调用 `onPrepend?.(count, delta)`，通知 `useUnseenDivider` 调整“N new messages”分隔线索引与 Y 坐标。

4. **Fill-Viewport 链式加载**：
   - `useEffect` 在每次渲染后检查：若 `contentH <= viewH`（内容未撑满视口）且还有预算，则自动再调用 `loadOlder()`。
   - 预算 `MAX_FILL_PAGES = 10` 防止所有事件都被过滤成不可见消息时陷入死循环。

#### 3.4.2 消息转换

```ts
function pageToMessages(page: HistoryPage): Message[] {
  const out: Message[] = []
  for (const ev of page.events) {
    const c = convertSDKMessage(ev, {
      convertUserTextMessages: true,
      convertToolResults: true,
    })
    if (c.type === 'message') out.push(c.message)
  }
  return out
}
```

- `convertSDKMessage`（`src/remote/sdkMessageAdapter.ts`）将 `SDKMessage` 转为内部 `Message`。
- 在 viewer-only 模式下，需要把用户文本消息和 tool_result 都渲染出来（因为本地 REPL 没有自己创建这些消息）。
- 过滤掉 `stream_event`、`ignored` 类型，只保留可渲染的 `message`。

#### 3.4.3 Sentinel（占位消息）

使用稳定的 `randomUUID()` 作为 sentinel UUID，在消息列表头部显示三种状态之一：
- `"start of session"`（无更多历史）
- `"loading older messages…"`（正在加载）
- `"failed to load older messages — scroll up to retry"`（加载失败）

通过 `uuid` 比对实现 O(1) 替换，避免虚拟列表将其识别为新增/删除项。

---

## 4. 关键代码路径与文件引用

### 4.1 目标文件
- `src/assistant/sessionHistory.ts`（87 行）

### 4.2 直接调用方
- `src/hooks/useAssistantHistory.ts`（250 行）—— 唯一生产调用方。

### 4.3 间接调用方 / 集成点
- `src/screens/REPL.tsx`
  - 导入 `useAssistantHistory`。
  - 在 `feature('KAIROS')` 分支下启用。
  - 将 `maybeLoadOlder` 与 `ScrollKeybindingHandler` 的 `onScroll` 合成。
  - 将 `scrollRef`（`ScrollBoxHandle`）和 `setMessages` 传入 hook。
  - 通过 `useUnseenDivider` 的 `shiftDivider` 处理 prepend 后的分隔线偏移。

### 4.4 被调用方 / 依赖
- `src/utils/teleport/api.ts`
  - `prepareApiRequest()`：获取 accessToken + orgUUID。
  - `getOAuthHeaders(accessToken)`：组装标准 OAuth headers。
- `src/constants/oauth.ts`
  - `getOauthConfig().BASE_API_URL`：决定 API 基地址（prod/staging/local/custom）。
- `src/entrypoints/agentSdkTypes.ts`（→ `src/entrypoints/sdk/coreTypes.generated.ts`）
  - 提供 `SDKMessage` 类型。
- `src/utils/debug.ts`
  - `logForDebugging`：用于输出调试日志（ant 内部或 `--debug` 模式下可见）。
- `src/remote/sdkMessageAdapter.ts`
  - `convertSDKMessage`：将远程 SDK 消息格式转为本地 REPL 消息格式。
- `src/ink/components/ScrollBox.tsx`
  - 提供 `ScrollBoxHandle` 类型及 `getFreshScrollHeight`、`scrollBy`、`getViewportHeight` 等 imperative API。

### 4.5 调用关系图（简化）

```
REPL.tsx
  └── useAssistantHistory({ config, setMessages, scrollRef, onPrepend })
        ├── createHistoryAuthCtx(sessionId)
        │     └── prepareApiRequest() ──> getClaudeAIOAuthTokens()
        │     └── getOauthConfig().BASE_API_URL
        │     └── getOAuthHeaders()
        ├── fetchLatestEvents(ctx) ─────> axios GET /v1/sessions/{id}/events?anchor_to_latest=true
        ├── fetchOlderEvents(ctx, beforeId) -> axios GET /v1/sessions/{id}/events?before_id=...
        └── pageToMessages(page)
              └── convertSDKMessage(ev, { convertUserTextMessages: true, convertToolResults: true })
```

---

## 5. 依赖与外部交互

### 5.1 运行时依赖
- **axios**：发起 HTTP GET 请求。`sessionHistory.ts` 直接使用 axios，而非项目内更常见的 `axiosGetWithRetry`（后者在 `src/utils/teleport/api.ts` 中定义，用于其他 teleport 请求）。
- **OAuth Token**：依赖用户已完成 Claude.ai OAuth 登录（`getClaudeAIOAuthTokens`）。若未登录，`prepareApiRequest` 会抛出错误，但 `useAssistantHistory` 在 `createHistoryAuthCtx` 上加了 `.catch(() => null)`，因此不会崩溃，只是静默不加载历史。

### 5.2 网络协议
- **Endpoint**：`GET /v1/sessions/{sessionId}/events`
- **Timeout**：15 秒（`timeout: 15000`）。
- **状态码处理**：`validateStatus: () => true` 表示 axios 不会因非 2xx 抛出；代码手动检查 `resp.status !== 200` 后返回 `null`。
- **Beta Header**：`anthropic-beta: ccr-byoc-2025-07-29`，标识这是 CCR BYOC（Bring Your Own Computer）相关调用。

### 5.3 与 REPL 渲染层的交互
- `useAssistantHistory` 通过 `setMessages` 修改 REPL 的 `messages` 状态。
- 通过 `scrollRef`（`ScrollBoxHandle`）直接操作 Ink 的滚动视口，实现 prepend 后的位置保持。
- 通过 `onPrepend` 回调与 `useUnseenDivider`（`src/components/FullscreenLayout.tsx`）协同，维护“N new messages”分隔线位置。

### 5.4 特性开关
- `feature('KAIROS')`：编译期常量。若构建时关闭该特性，`useAssistantHistory` 及其整个 `sessionHistory.ts` 模块会在外部构建中被死代码消除（tree-shaken）。
- `config.viewerOnly`：运行时开关。只有 `viewerOnly === true` 的远程会话才会启用历史加载；普通 `--remote` 模式（非 viewer-only）不会调用该模块。

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险点 | 说明 | 影响 |
|--------|------|------|
| **无重试机制** | `fetchPage` 直接使用 axios 且没有指数退避重试。网络瞬断或 5xx 会直接返回 `null`，用户需手动滚动再次触发。 | 在弱网环境下用户体验较差。 |
| **无测试覆盖** | 项目内未找到针对 `sessionHistory.ts` 或 `useAssistantHistory.ts` 的单元测试 / 集成测试文件。 | 重构或升级 axios/类型时容易引入回归。 |
| **OAuth 失败静默** | `createHistoryAuthCtx` 在 `useAssistantHistory` 中被 `.catch(() => null)` 吞掉。若用户未登录，viewer 模式挂载后没有任何历史加载，也没有错误提示。 | 用户可能困惑为何看不到历史。 |
| **cursor 竞态** | `loadOlder` 使用 `inflightRef` 防止并发，但若 `fetchOlderEvents` 失败，cursor 被保留；下次滚动会重试。这是预期行为，但快速连续滚动仍可能因 `inflightRef` 跳过请求。 | 低，属于正常防抖。 |
| **fill-viewport 死循环预算** | `MAX_FILL_PAGES = 10` 限制了链式加载次数。若某页 100 条事件全部被过滤（例如全是 `stream_event`），10 页后停止，可能仍未填满视口。 | 极端情况下用户看到空白或仅 sentinel。 |
| **scrollRef 依赖稳定** | `useAssistantHistory` 的 `useLayoutEffect` 无 deps，每次渲染都运行；虽然内部有 `anchorRef === null` 短路，但 React Compiler 已对该文件 bail out。 | 对性能影响极小，但不符合现代 React 最佳实践。 |

### 6.2 边界条件

1. **空会话**：API 返回 `data: []`、`has_more: false`。`pageToMessages` 返回空数组，`prepend` 会插入 `"start of session"` sentinel。
2. **恰好 100 条且 `has_more: false`**：cursor 被设为 `null`，后续滚动不再触发加载。
3. **API 返回非 200（401/403/404/5xx）**：`fetchPage` 返回 `null`，`useAssistantHistory` 在 `loadOlder` 失败分支将 sentinel 替换为 `"failed to load…"`。
4. **用户快速滚动到顶**：`maybeLoadOlder` 在 `scrollTop < 40` 时触发；若内容极短，`scrollTop` 可能始终为 0，每次微小滚动都会尝试触发，但 `inflightRef` 会阻止重复请求。
5. **组件卸载**：`useEffect` 返回的 cleanup 设置 `cancelled = true`，避免 unmount 后 `setMessages` 被调用。

### 6.3 改进建议

1. **引入重试机制**
   - 建议复用 `src/utils/teleport/api.ts` 中已有的 `axiosGetWithRetry`（支持 4 次指数退避重试），替换 `fetchPage` 中的裸 `axios.get`，以提升弱网鲁棒性。

2. **增加测试覆盖**
   - 对 `sessionHistory.ts`：mock `axios` 与 `prepareApiRequest`，测试 `fetchLatestEvents` / `fetchOlderEvents` 的正常返回、非 200 降级、网络错误降级。
   - 对 `useAssistantHistory.ts`：使用 React Testing Library 或自定义 Ink test renderer，测试 mount 加载、scroll 触发加载、prepend 后的 scroll anchor 计算、fill-viewport 链式停止逻辑。

3. **OAuth 失败显式提示**
   - 在 `useAssistantHistory` 的 mount effect 中，若 `createHistoryAuthCtx` 返回 `null`，可向 `messages` 中插入一条 `SystemInformationalMessage`（warning 级别），提示用户需要 `/login` 才能查看远程历史。

4. **统一错误处理与遥测**
   - 当前仅通过 `logForDebugging` 输出 HTTP 状态码。建议在 `fetchPage` 中对 401/403/404/5xx 分别打点到内部错误日志或遥测，便于监控 Sessions API 可用性。

5. **API 响应校验**
   - 当前仅做 `Array.isArray(resp.data.data)` 防御。可考虑引入轻量 Zod schema（项目已有 `lazySchema` / `zod/v4` 依赖）对 `SessionEventsResponse` 做运行时校验，防止后端字段变更导致下游 `convertSDKMessage` 处理异常数据。

6. **代码注释补充**
   - `fetchPage` 的 `validateStatus: () => true` 行为对不熟悉 axios 的开发者较隐晦，建议增加内联注释说明“手动处理状态码，避免 axios 在 4xx/5xx 时抛出”。

---

## 附录：相关文件清单

| 文件路径 | 作用 |
|----------|------|
| `src/assistant/sessionHistory.ts` | 本研究目标：历史事件分页拉取。 |
| `src/hooks/useAssistantHistory.ts` | 唯一生产调用方：无限滚动、视口锚定、消息转换。 |
| `src/screens/REPL.tsx` | 集成 `useAssistantHistory`，提供 `scrollRef` 与 `setMessages`。 |
| `src/remote/RemoteSessionManager.ts` | 定义 `RemoteSessionConfig`（含 `viewerOnly` 标志）。 |
| `src/remote/sdkMessageAdapter.ts` | `convertSDKMessage`：SDK 消息 ↔ 本地消息适配器。 |
| `src/utils/teleport/api.ts` | `prepareApiRequest`、`getOAuthHeaders`、其他 teleport API 工具。 |
| `src/constants/oauth.ts` | `getOauthConfig`：API 基地址与 OAuth 配置。 |
| `src/entrypoints/agentSdkTypes.ts` | 导出 `SDKMessage` 等 SDK 公共类型。 |
| `src/entrypoints/sdk/coreTypes.generated.ts` | `SDKMessage` 的实际生成类型定义。 |
| `src/utils/debug.ts` | `logForDebugging`：调试日志输出。 |
| `src/ink/components/ScrollBox.tsx` | `ScrollBoxHandle` 及滚动 imperative API。 |
| `src/components/FullscreenLayout.tsx` | `useUnseenDivider`：新消息分隔线与 pill 逻辑。 |
