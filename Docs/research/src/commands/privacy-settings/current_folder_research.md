# 研究文档：src/commands/privacy-settings

## 1. 场景与职责

`src/commands/privacy-settings` 是 Claude Code CLI 中负责用户隐私设置交互的本地 JSX 命令（`local-jsx`）。它的核心职责是：

- **提供用户可触达的隐私设置入口**：用户通过输入 `/privacy-settings`（或从命令建议中选择）打开一个 TUI 弹窗，查看并修改与 Claude 数据使用相关的隐私偏好。
- **桥接 Grove 政策同意流程**：对于尚未接受新版 Consumer Terms 和 Privacy Policy 的用户，该命令会降级显示 `GroveDialog`，引导用户完成条款接受和 opt-in/opt-out 选择。
- **反馈状态变更**：在用户修改 "Help improve Claude"（即 `grove_enabled`）开关后，向用户回显当前状态，并记录分析事件。

该命令仅在用户是 **claude.ai 的 Consumer 订阅者**（Pro/Max）时启用；非订阅者或 API Key 用户不会看到此命令，调用时也会收到 fallback 文本提示。

---

## 2. 功能点目的

### 2.1 命令注册与可见性控制
- 命令名：`privacy-settings`
- 类型：`local-jsx`（渲染 React/Ink 组件的本地命令）
- 启用条件：`isConsumerSubscriber()` 返回 true（即 claude.ai OAuth + consumer 订阅类型）
- 描述：`View and update your privacy settings`

### 2.2 双模式 UI 呈现
根据用户是否已经接受过 Grove 条款，命令会呈现两种 UI：

| 用户状态 | 渲染组件 | 功能 |
|---------|---------|------|
| `grove_enabled === null`（未做选择） | `GroveDialog` | 强制/半强制展示条款更新，要求用户选择 opt-in 或 opt-out |
| `grove_enabled !== null`（已做选择） | `PrivacySettingsDialog` | 展示当前 `grove_enabled` 状态，允许用户通过 Enter/Tab/Space 切换开关 |

### 2.3 非交互式模式兼容
虽然 `privacy-settings` 本身是交互式 TUI 命令，但同一套 Grove 逻辑在非交互式入口（`src/cli/print.ts`）中通过 `checkGroveForNonInteractive()` 被复用，用于在 headless/CI 场景下检查用户是否必须接受条款，否则可能输出警告或退出进程。

---

## 3. 具体技术实现

### 3.1 文件结构

```
src/commands/privacy-settings/
├── index.ts              # 命令定义（Command 对象）
└── privacy-settings.tsx  # 命令实现（call 函数 + JSX 渲染逻辑）
```

### 3.2 命令定义（index.ts）

```ts
const privacySettings = {
  type: 'local-jsx',
  name: 'privacy-settings',
  description: 'View and update your privacy settings',
  isEnabled: () => isConsumerSubscriber(),
  load: () => import('./privacy-settings.js'),
} satisfies Command
```

- `isEnabled` 动态判断，确保命令只对 consumer 订阅者可见。
- `load` 使用懒加载，避免启动时引入 React 组件依赖。

### 3.3 命令实现（privacy-settings.tsx）

#### 入口函数签名
```ts
export async function call(
  onDone: LocalJSXCommandOnDone,
): Promise<React.ReactNode | null>
```

#### 核心流程

1. **资格检查**
   ```ts
   const qualified = await isQualifiedForGrove();
   if (!qualified) {
     onDone(FALLBACK_MESSAGE);
     return null;
   }
   ```
   `FALLBACK_MESSAGE` 指向网页版隐私设置：`https://claude.ai/settings/data-privacy-controls`。

2. **并行拉取设置与配置**
   ```ts
   const [settingsResult, configResult] = await Promise.all([
     getGroveSettings(),
     getGroveNoticeConfig(),
   ]);
   ```
   - `getGroveSettings()` → 用户账户级别的 `AccountSettings`（`grove_enabled`, `grove_notice_viewed_at`）
   - `getGroveNoticeConfig()` → Statsig/服务端下发的 `GroveConfig`（`grove_enabled`, `domain_excluded`, `notice_is_grace_period`, `notice_reminder_frequency`）

3. **API 失败兜底**
   如果 `settingsResult.success === false`，直接 `onDone(FALLBACK_MESSAGE)` 并返回 `null`，不渲染任何弹窗。

4. **分支渲染**
   - **已选择过** (`settings.grove_enabled !== null`)：渲染 `<PrivacySettingsDialog>`，传入当前 `settings` 和 `config?.domain_excluded`。
   - **未选择过**：渲染 `<GroveDialog showIfAlreadyViewed={true} location={'settings'} onDone={onDoneWithDecision} />`。

5. **状态变更回调 (`onDoneWithSettingsCheck`)**
   - 重新拉取 `getGroveSettings()` 获取最新值。
   - 向用户输出：`"Help improve Claude" set to <true|false>.`
   - 如果状态发生切换，记录分析事件：
     ```ts
     logEvent('tengu_grove_policy_toggled', {
       state: updatedSettings.grove_enabled,
       location: 'settings',
     });
     ```

### 3.4 关键数据结构

#### AccountSettings（用户账户设置）
```ts
export type AccountSettings = {
  grove_enabled: boolean | null   // null = 尚未选择
  grove_notice_viewed_at: string | null
}
```

#### GroveConfig（服务端配置）
```ts
export type GroveConfig = {
  grove_enabled: boolean
  domain_excluded: boolean
  notice_is_grace_period: boolean
  notice_reminder_frequency: number | null
}
```

#### ApiResult（统一结果包装）
```ts
export type ApiResult<T> =
  | { success: true; data: T }
  | { success: false }
```

### 3.5 GroveDialog 与 PrivacySettingsDialog 组件

位于 `src/components/grove/Grove.tsx`。

#### GroveDialog
- 用途：首次/强制展示条款更新。
- 决策类型：`GroveDecision = 'accept_opt_in' | 'accept_opt_out' | 'defer' | 'escape' | 'skip_rendering'`
- 行为：
  - 用户选择 `accept_opt_in` → 调用 `updateGroveSettings(true)`
  - 用户选择 `accept_opt_out` → 调用 `updateGroveSettings(false)`
  - Grace period 内可选择 `defer`（稍后处理）
  - Grace period 结束后按 `Esc` 触发 `escape`
- 分析事件：`tengu_grove_policy_viewed`, `tengu_grove_policy_submitted`, `tengu_grove_policy_dismissed`, `tengu_grove_policy_escaped`

#### PrivacySettingsDialog
- 用途：已接受条款后的日常设置管理。
- 本地状态：`const [groveEnabled, setGroveEnabled] = useState(settings.grove_enabled)`
- 输入处理：通过 `useInput` 监听 `Enter/Tab/Space`，切换 `groveEnabled` 并调用 `updateGroveSettings(newValue)`。
- 特殊逻辑：如果 `domainExcluded === true`，显示为 `false (for emails with your domain)` 且不可交互切换。
- 分析事件：`tengu_grove_privacy_settings_viewed`

### 3.6 API 层（src/services/api/grove.ts）

| 函数 | HTTP 方法 | 端点 | 说明 |
|------|----------|------|------|
| `getGroveSettings` | GET | `/api/oauth/account/settings` | 获取用户账户设置，memoized |
| `updateGroveSettings` | PATCH | `/api/oauth/account/settings` | 更新 `grove_enabled`，成功后清除 `getGroveSettings` 缓存 |
| `getGroveNoticeConfig` | GET | `/api/claude_code_grove` | 获取 Statsig/服务端 Grove 配置，memoized，timeout 3s |
| `markGroveNoticeViewed` | POST | `/api/oauth/account/grove_notice_viewed` | 标记用户已查看通知，成功后清除缓存 |
| `isQualifiedForGrove` | — | — | 基于 `globalConfig.groveConfigCache` 的缓存优先非阻塞判断 |
| `calculateShouldShowGrove` | — | — | 纯函数，计算是否应展示 GroveDialog |
| `checkGroveForNonInteractive` | — | — | 非交互式入口的条款检查，失败时可能 `gracefulShutdown(1)` |

所有 API 调用均通过 `withOAuth401Retry` 包装，遇到 401 时尝试刷新 OAuth token 后重试一次。

### 3.7 缓存与失效策略

- `getGroveSettings` 和 `getGroveNoticeConfig` 均使用 `lodash-es/memoize` 进行会话级缓存。
- `isQualifiedForGrove` 使用 `globalConfig.groveConfigCache`（按 `accountUuid` 索引，24 小时 TTL）。
- **缓存失效触发点**：
  - `updateGroveSettings()` 成功后 → `getGroveSettings.cache.clear()`
  - `markGroveNoticeViewed()` 成功后 → `getGroveSettings.cache.clear()`
  - `getGroveSettings()` 网络失败时 → 主动 `cache.clear()` 避免失败被锁定整个会话
  - `logout` 命令执行时 → `getGroveNoticeConfig.cache.clear()` + `getGroveSettings.cache.clear()`

### 3.8 隐私级别兼容

`src/utils/privacyLevel.ts` 定义了 `isEssentialTrafficOnly()`：
- 当 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 环境变量存在时，所有 Grove API 调用直接返回 `{ success: false }`，跳过网络请求。
- 这是为了在用户要求最小网络流量时，完全禁用 Grove 相关的非必要通信。

---

## 4. 关键代码路径与文件引用

### 4.1 命令注册路径
```
src/commands/privacy-settings/index.ts
  → imported by src/commands.ts (L130, L333)
  → registered in COMMANDS() array
  → exposed via getCommands(cwd)
```

### 4.2 交互式执行路径（用户输入 /privacy-settings）
```
src/screens/REPL.tsx
  → onSubmit / handlePromptSubmit
  → src/utils/processUserInput/processSlashCommand.tsx (case 'local-jsx')
  → matchingCommand.load() → privacy-settings.js
  → mod.call(onDone, context, args)
  → src/commands/privacy-settings/privacy-settings.tsx::call()
```

对于 `immediate` 命令（`privacy-settings` 未标记 `immediate`，走正常排队路径），上述流程在排队后由 queue processor 触发。

### 4.3 启动时 Grove 检查路径
```
src/interactiveHelpers.tsx::showSetupScreens()
  → if (await isQualifiedForGrove())
  → dynamic import('src/components/grove/Grove.js')
  → render <GroveDialog showIfAlreadyViewed={false} location={...} />
```

### 4.4 非交互式 Grove 检查路径
```
src/cli/print.ts::runHeadless()
  → if (await isQualifiedForGrove())
  → await checkGroveForNonInteractive()
```

### 4.5 登出缓存清理路径
```
src/commands/logout/logout.tsx::clearAuthRelatedCaches()
  → getGroveNoticeConfig.cache?.clear()
  → getGroveSettings.cache?.clear()
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 模块 | 用途 |
|------|------|
| `src/types/command.ts` | `Command`, `LocalJSXCommandOnDone`, `LocalJSXCommandCall` 类型定义 |
| `src/utils/auth.ts` | `isConsumerSubscriber()` — 命令可见性控制 |
| `src/services/api/grove.ts` | Grove API 封装（设置读写、资格判断） |
| `src/components/grove/Grove.tsx` | `GroveDialog`, `PrivacySettingsDialog` UI 组件 |
| `src/services/analytics/index.ts` | `logEvent` — 分析事件上报 |
| `src/utils/config.ts` | `GlobalConfig.groveConfigCache` — 资格缓存持久化 |
| `src/utils/privacyLevel.ts` | `isEssentialTrafficOnly()` — 隐私级别兼容 |
| `src/utils/http.ts` | `withOAuth401Retry`, `getAuthHeaders` — API 请求基础设施 |
| `src/constants/oauth.ts` | `getOauthConfig().BASE_API_URL` — API 基础地址 |

### 5.2 外部依赖

- **Anthropic OAuth API**：
  - `GET /api/oauth/account/settings`
  - `PATCH /api/oauth/account/settings`
  - `POST /api/oauth/account/grove_notice_viewed`
  - `GET /api/claude_code_grove`
- **分析后端**：通过 `logEvent` 异步上报到 Datadog / 1P event logging。

### 5.3 运行时环境变量影响

| 环境变量 | 影响 |
|---------|------|
| `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` | 禁用所有 Grove API 调用，命令调用时回退到 fallback message |
| `DISABLE_TELEMETRY` | 分析事件仍被调用，但 sink 可能丢弃（取决于 analytics 初始化） |
| `CLAUDE_CODE_OAUTH_TOKEN` / OAuth 相关 | 决定 `isConsumerSubscriber()` 和 API 认证是否可用 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

1. **API 失败导致功能完全不可用**
   - `privacy-settings.tsx` 在 `settingsResult.success === false` 时直接 fallback 到网页链接，用户无法在 CLI 内修改设置。
   - 由于 `getGroveSettings` 是 memoized 的，如果首次请求失败，缓存会被清除（见 `grove.ts:81`），但后续重试仍可能失败。

2. **状态竞争（Race Condition）**
   - `PrivacySettingsDialog` 在 `useInput` 中异步调用 `updateGroveSettings`，如果用户快速连按切换键，可能产生并发 PATCH 请求。
   - 当前实现没有 debounce 或请求去重。

3. **domain_excluded 的交互限制不够显式**
   - 当 `domainExcluded === true` 时，UI 显示 `false (for emails with your domain)` 但仅禁用键盘交互；视觉上没有明确提示“不可更改”。

4. **缓存 TTL 与政策变更的延迟**
   - `isQualifiedForGrove` 依赖 `groveConfigCache`（24 小时 TTL）。如果服务端在 24 小时内关闭某用户的 Grove 资格，CLI 可能仍认为其 qualified。

5. **非交互式模式的强制退出**
   - `checkGroveForNonInteractive` 在 grace period 结束后会调用 `gracefulShutdown(1)` 强制退出进程。这在自动化/CI 场景中可能导致意外中断。

### 6.2 边界情况

- **用户从未登录过 claude.ai**：`isConsumerSubscriber()` 返回 false，命令不可见；`isQualifiedForGrove()` 也返回 false。
- **OAuth token 过期**：API 调用触发 `withOAuth401Retry`，尝试刷新 token 后重试一次；若刷新失败则返回 `{ success: false }`。
- **用户已接受条款但随后服务端重置**：`grove_enabled` 被服务端设为 null 时，下次调用 `/privacy-settings` 会重新展示 `GroveDialog`。
- **Fullscreen 模式**：`REPL.tsx` 中所有 `local-jsx` 命令（包括 privacy-settings）在 fullscreen 环境下以居中 modal 形式渲染。

### 6.3 改进建议

1. **增加请求去重/防抖**
   - 在 `PrivacySettingsDialog` 的 `useInput` 处理函数中，为 `updateGroveSettings` 增加简单的 inflight 锁或 300ms debounce，避免快速按键导致并发更新。

2. **优化 API 失败时的用户体验**
   - 当前 fallback 仅给出一个网页链接。可考虑在失败时仍渲染一个只读弹窗，显示本地缓存的最后已知状态，并附带“重试”选项。

3. **缩短 groveConfigCache TTL 或增加显式刷新机制**
   - 24 小时 TTL 对于政策 rollout 来说偏长。可考虑在每次启动时后台刷新缓存，而非仅在前台判断时刷新。

4. **为 domain_excluded 增加更明确的 UI 提示**
   - 在 `PrivacySettingsDialog` 中，当 `domainExcluded` 为 true 时，可添加一个说明性文本或禁用样式的 checkbox，而非仅通过颜色区分。

5. **补充单元测试**
   - 当前未找到针对 `privacy-settings` 或 `grove.ts` 的测试文件。建议补充：
     - `privacy-settings.tsx::call()` 的分支覆盖测试（qualified/unqualified、API 成功/失败、已选择/未选择）
     - `calculateShouldShowGrove` 的纯函数单元测试
     - `isQualifiedForGrove` 的缓存逻辑测试

6. **统一 fallback message 来源**
   - `FALLBACK_MESSAGE` 在 `privacy-settings.tsx` 中是硬编码的。如果网页 URL 发生变更，需要修改代码。可考虑将其提取到配置常量中。
