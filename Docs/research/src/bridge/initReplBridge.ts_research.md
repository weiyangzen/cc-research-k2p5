# initReplBridge.ts 研究文档

## 场景与职责

`initReplBridge.ts` 是 REPL（交互式命令行）场景下 Remote Control（桥接）功能的**入口包装器**。它的核心职责是：

1. **读取启动态（bootstrap state）**：包括当前工作目录、会话 ID、Git 上下文、OAuth 登录态、会话标题等。
2. **执行前置门控与校验**：桥接功能开关、OAuth 令牌有效性、组织策略（`allow_remote_control`）、最低版本要求。
3. **推导会话标题**：按优先级 `initialName` → `/rename` 存储的标题 → 历史消息内容 → 自动生成 slug。
4. **路由到具体实现**：根据 GrowthBook 开关决定走 **v1 环境基于（env-based）** 路径（`initBridgeCore` in `replBridge.ts`）还是 **v2 无环境（env-less）** 路径（`initEnvLessBridgeCore` in `remoteBridgeCore.ts`）。

该文件被刻意从 `replBridge.ts` 中拆分出来，原因是 `sessionStorage` 的导入会**传递性拉入整个 slash 命令 + React 组件树**（约 1300 个模块）。`daemonBridge.ts` 等 SDK 侧调用方只需导入无启动态依赖的 `replBridge.ts` 核心，从而避免 Agent SDK bundle 膨胀。

---

## 功能点目的

### 1. 桥接初始化入口 `initReplBridge(options?)`
返回 `Promise<ReplBridgeHandle | null>`。`null` 表示任一前置条件失败（门控未通过、OAuth 缺失、策略拒绝、版本过低等）。

### 2. OAuth 令牌健康检查
- **交叉进程退避（cross-process backoff）**：若全局配置记录某 `expiresAt` 的死亡令牌已连续失败 ≥3 次，则直接静默跳过，避免对服务端刷 401。
- **主动刷新**：在建立连接前调用 `checkAndRefreshOAuthTokenIfNeeded()`，减少 ~9% 的注册 401。
- **死亡令牌拦截**：刷新后仍过期 → 持久化到全局配置并返回 `failed` 状态，提示用户 `/login`。

### 3. 标题推导策略
| 优先级 | 来源 | 说明 |
|--------|------|------|
| 1 | `initialName` | `/remote-control <name>` 显式指定 |
| 2 | `getCurrentSessionTitle(sessionId)` | 用户通过 `/rename` 设置 |
| 3 | `initialMessages` 中最后一条有效用户消息 | 过滤 meta、tool result、compact summary、非 human origin、synthetic message |
| 4 | `generateShortWordSlug()` | 随机词组 slug，如 `remote-control-graceful-unicorn` |

`onUserMessage` 回调会在第 1 条和第 3 条用户消息时触发 `generateSessionTitle`（Haiku 模型生成），实现标题随对话深化自动升级。

### 4. v1 / v2 路由
- **v2（env-less）**：当 `isEnvLessBridgeEnabled() && !perpetual` 时，调用 `remoteBridgeCore.ts` 的 `initEnvLessBridgeCore`。跳过 Environments API 的 register/poll/ack/heartbeat 层，直接通过 `POST /v1/code/sessions` + `POST /bridge` 获取 worker JWT 并连接。
- **v1（env-based）**：默认路径，调用 `replBridge.ts` 的 `initBridgeCore`，需要 `environmentId`、轮询工作分派、心跳等完整生命周期。

---

## 具体技术实现

### 关键类型
```ts
export type InitBridgeOptions = {
  onInboundMessage?: (msg: SDKMessage) => void | Promise<void>
  onPermissionResponse?: (response: SDKControlResponse) => void
  onInterrupt?: () => void
  onSetModel?: (model: string | undefined) => void
  onSetMaxThinkingTokens?: (maxTokens: number | null) => void
  onSetPermissionMode?: (mode: PermissionMode) => { ok: true } | { ok: false; error: string }
  onStateChange?: (state: BridgeState, detail?: string) => void
  initialMessages?: Message[]
  initialName?: string
  getMessages?: () => Message[]
  previouslyFlushedUUIDs?: Set<string>
  perpetual?: boolean
  outboundOnly?: boolean
  tags?: string[]
}
```

### 核心流程（伪代码）
```
setCseShimGate(isCseShimEnabled)
if !await isBridgeEnabledBlocking() -> skip
if !getBridgeAccessToken() -> failed('/login')
await waitForPolicyLimitsToLoad()
if !isPolicyAllowed('allow_remote_control') -> failed('disabled by policy')

if !getBridgeTokenOverride():
  检查 cross-process dead token backoff
  await checkAndRefreshOAuthTokenIfNeeded()
  若仍过期 -> 持久化 dead token 并 failed('/login')

baseUrl = getBridgeBaseUrl()
orgUUID = await getOrganizationUUID()
title = deriveTitle(...) 或 generateShortWordSlug()

if isEnvLessBridgeEnabled() && !perpetual:
  检查 env-less 最低版本
  return initEnvLessBridgeCore({...})
else:
  检查 v1 最低版本
  gitCtx = { branch, gitRepoUrl }
  workerType = assistant mode ? 'claude_code_assistant' : 'claude_code'
  return initBridgeCore({...})
```

### `deriveTitle` 实现
- 先用 `stripDisplayTagsAllowEmpty` 去掉 `<ide_opened_file>` 等显示标签。
- 取第一句（`/^.*?[.!?]\s/`）。
- 折叠空白字符为单个空格。
- 截断至 50 字符，超出用 `…`（`\u2026`）。

### `onUserMessage` 的计数与生成防护
- 使用闭包变量 `userMessageCount`、`lastBridgeSessionId`、`genSeq`。
- 若 v1 发生 env-lost 导致 session 重建（`bridgeSessionId` 变化），计数器重置为 0，让新 session 重新获得 count-1 / count-3 推导机会。
- `genSeq` 用于丢弃过期的 Haiku 生成结果：若 count-1 的生成在 count-3 之后才 resolve，则因 `gen !== genSeq` 被忽略。

---

## 关键代码路径与文件引用

| 路径 | 关系 | 说明 |
|------|------|------|
| `src/bridge/initReplBridge.ts` | **本文件** | 入口包装器 |
| `src/bridge/replBridge.ts` | 被调用 | `initBridgeCore` + `BridgeState` + `ReplBridgeHandle` |
| `src/bridge/remoteBridgeCore.ts` | 被调用（动态 import） | `initEnvLessBridgeCore` |
| `src/hooks/useReplBridge.tsx` | 调用方 | React Hook，自动启停桥接，转发消息 |
| `src/cli/print.ts` | 调用方 | SDK `-p` 模式，通过 `query.enableRemoteControl` 动态导入 |
| `src/bridge/bridgeEnabled.ts` | 依赖 | `isBridgeEnabledBlocking`、`isEnvLessBridgeEnabled`、`checkBridgeMinVersion` |
| `src/bridge/bridgeConfig.ts` | 依赖 | `getBridgeAccessToken`、`getBridgeBaseUrl`、`getBridgeTokenOverride` |
| `src/bridge/createSession.ts` | 依赖 | `createBridgeSession`、`archiveBridgeSession`、`updateBridgeSessionTitle` |
| `src/bridge/pollConfig.ts` | 依赖 | `getPollIntervalConfig`（仅 v1 路径传入） |
| `src/bridge/envLessBridgeConfig.ts` | 依赖 | `checkEnvLessBridgeMinVersion` |
| `src/utils/auth.ts` | 依赖 | `checkAndRefreshOAuthTokenIfNeeded`、`getClaudeAIOAuthTokens`、`handleOAuth401Error` |
| `src/utils/config.ts` | 依赖 | `getGlobalConfig`、`saveGlobalConfig`（dead token backoff） |
| `src/utils/sessionStorage.ts` | 依赖 | `getCurrentSessionTitle` |
| `src/utils/sessionTitle.ts` | 依赖 | `extractConversationText`、`generateSessionTitle` |
| `src/services/policyLimits/index.js` | 依赖 | `isPolicyAllowed`、`waitForPolicyLimitsToLoad` |
| `src/services/oauth/client.js` | 依赖 | `getOrganizationUUID` |
| `src/services/analytics/growthbook.js` | 依赖 | `getFeatureValue_CACHED_WITH_REFRESH`（`tengu_bridge_initial_history_cap`） |

---

## 依赖与外部交互

### HTTP / API 交互
- **OAuth 刷新**：通过 `checkAndRefreshOAuthTokenIfNeeded` 与 keychain / auth server 交互。
- **v1 路径**：后续由 `replBridge.ts` 负责 `POST /v1/environments/bridge`、`POST /v1/sessions`、轮询 `/work` 等。
- **v2 路径**：后续由 `remoteBridgeCore.ts` 负责 `POST /v1/code/sessions`、`POST /v1/code/sessions/{id}/bridge`。

### 配置与门控
- `tengu_ccr_bridge`：桥接总开关（GrowthBook）。
- `tengu_bridge_repl_v2`：v2 env-less 路径开关。
- `tengu_bridge_min_version`：v1 最低版本。
- `tengu_bridge_repl_v2_config.min_version`：v2 最低版本。
- `tengu_bridge_initial_history_cap`：初始历史消息上限（默认 200）。

### 持久化状态
- `bridgeOauthDeadExpiresAt` / `bridgeOauthDeadFailCount`：写入全局配置（`saveGlobalConfig`），实现跨进程死亡令牌退避。

---

## 风险、边界与改进建议

### 风险
1. **sessionStorage 传递性膨胀**：虽然本文件已从 `replBridge.ts` 拆分，但 `initReplBridge` 本身仍被 `useReplBridge.tsx` 动态导入。若动态导入失败或 tree-shaking 边界被打破，仍可能把命令树带入 bundle。
2. **cross-process backoff 的竞态**：多个进程同时发现 dead token 时，可能各自写入全局配置，导致 `failCount` 被覆盖而非单调递增（虽然上限 3 次，影响有限）。
3. **v2 与 perpetual 的互斥**：当前 `perpetual`（KAIROS assistant 模式）强制回退到 v1，意味着 assistant 用户无法享受 v2 的简化架构。注释明确说明“尚未实现”。
4. **标题推导的 race**：`generateSessionTitle` 是 fire-and-forget，若用户在生成期间 `/rename`，`getCurrentSessionTitle` 检查可防止覆盖，但极端情况下仍可能因闭包延迟产生闪烁。

### 边界
- `getBridgeTokenOverride()`（`CLAUDE_BRIDGE_OAUTH_TOKEN`）存在时，**完全跳过** keychain 刷新与死亡令牌检查，保证本地开发不受生产 auth 状态干扰。
- `initialMessages` 为空数组时，不传 `getMessages`（如 `print.ts`），count-3 推导回退到单条消息文本。
- `outboundOnly` 为 true 时（CCR mirror 模式），只发事件不收控制消息，v1/v2 均支持。

### 改进建议
1. **统一 perpetual 支持**：将 `bridge-pointer.json` 的续存逻辑下沉到 `remoteBridgeCore.ts`，解除 v2 的 perpetual 限制。
2. **原子化 dead token 计数**：使用文件锁或 append-only 日志替代简单的 JSON 覆盖，减少多进程竞态。
3. **标题推导缓存**：对 `generateSessionTitle` 增加基于消息内容的 memoization，避免相同首条消息重复调用模型。
4. **更细粒度的失败分类**：当前 `onStateChange('failed', detail)` 的 detail 是字符串，消费方（`useReplBridge.tsx`）需做字符串匹配。可改为结构化错误码枚举。
