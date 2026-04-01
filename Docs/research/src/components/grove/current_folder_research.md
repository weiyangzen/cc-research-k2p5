# 研究文档：src/components/grove

> 研究范围：代码、脚本、配置、测试及必要实现上下文  
> 研究对象：`src/components/grove` 目录及其所有上下游依赖  
> 执行器：kimi | 模型：k2p5

---

## 1. 场景与职责

`src/components/grove` 是 Claude Code 中负责**隐私政策与服务条款更新通知（代号 Grove）**的 UI 组件目录。该目录仅包含一个文件 `Grove.tsx`，但它在整个产品的**合规入口**中扮演关键角色。

### 1.1 业务背景
Grove 是 Anthropic 面向**消费者订阅用户（consumer subscriber）**推出的一项功能，用于：
- 通知用户《Consumer Terms》和《Privacy Policy》的更新（生效日为 **2025-10-08**，硬编码于多处）。
- 让用户明确选择是否开启 **"Help improve Claude"**（即允许将聊天和编程会话数据用于训练和改进 Anthropic AI 模型）。
- 管理数据保留期限：开启后保留期从 30 天延长至 5 年；关闭则保持 30 天。

### 1.2 职责边界
该目录内的组件只负责**渲染交互式 Dialog**，具体包括：
- `GroveDialog`：面向尚未接受条款或需要重新提醒的用户，展示政策更新内容并提供 opt-in/opt-out 选择。
- `PrivacySettingsDialog`：面向已接受条款的用户，在 `/privacy-settings` 命令中提供一个轻量化的开关界面。

所有网络请求、资格判定、缓存策略、非交互式（headless）处理逻辑均下沉到 `src/services/api/grove.ts`。

---

## 2. 功能点目的

### 2.1 GroveDialog
**目的**：在以下三种 location 中拦截用户流程，强制或可选地展示政策更新弹窗：
- `onboarding`：新用户首次 onboarding 流程结束后展示。
- `policy_update_modal`：已 onboarding 用户在启动时展示（如果政策更新且用户尚未做出选择）。
- `settings`：用户主动执行 `/privacy-settings` 命令时展示（仅当用户尚未接受条款）。

**用户决策类型（`GroveDecision`）**：
| 决策值 | 含义 |
|--------|------|
| `accept_opt_in` | 接受条款，并开启 "Help improve Claude" |
| `accept_opt_out` | 接受条款，但关闭 "Help improve Claude" |
| `defer` | 暂不决定（仅在 grace period 内可用） |
| `escape` | 按 Esc 退出（post-grace period 行为） |
| `skip_rendering` | 内部状态，表示无需展示 dialog |

### 2.2 PrivacySettingsDialog
**目的**：为已接受条款的用户提供一个随时可访问的隐私设置开关。支持：
- 实时 toggle `grove_enabled` 状态。
- 处理 `domain_excluded` 场景（企业域名邮箱用户被组织策略强制排除，无法自行开启）。

### 2.3 非交互式兼容
在 `claude -p`（headless/print 模式）下，没有 React 树，因此不渲染任何组件。取而代之的是 `src/services/api/grove.ts` 中的 `checkGroveForNonInteractive()`：
- **Grace period**：向 stderr 打印提示信息，继续执行。
- **Post-grace period**：向 stderr 打印 `[ACTION REQUIRED]` 错误信息，并调用 `gracefulShutdown(1)` **强制退出进程**。

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 AccountSettings（用户账户设置）
```ts
// src/services/api/grove.ts
export type AccountSettings = {
  grove_enabled: boolean | null        // null = 尚未做出选择
  grove_notice_viewed_at: string | null // ISO 时间戳
}
```

#### 3.1.2 GroveConfig（服务端通知配置）
```ts
// src/services/api/grove.ts
export type GroveConfig = {
  grove_enabled: boolean               // 该用户是否被启用 Grove 功能
  domain_excluded: boolean             // 是否因组织域名被强制排除
  notice_is_grace_period: boolean      // 当前是否处于宽限期
  notice_reminder_frequency: number | null // 提醒频率（天）
}
```

#### 3.1.3 ApiResult（失败安全包装）
```ts
export type ApiResult<T> =
  | { success: true; data: T }
  | { success: false }
```
所有 Grove API 均采用此包装，**网络失败时返回 `success: false`，上层逻辑选择隐藏 dialog 而非报错**。

### 3.2 核心流程

#### 流程 A：交互式启动时是否展示 GroveDialog
```
showSetupScreens (interactiveHelpers.tsx)
  └─> isQualifiedForGrove()
        ├─> isConsumerSubscriber() ? 是
        ├─> 有 accountId ? 是
        └─> 读取 groveConfigCache（磁盘缓存，24h TTL）
              ├─ 无缓存 → 后台触发 fetchAndStoreGroveConfig，返回 false（本次不展示）
              ├─ 缓存过期 → 返回旧值，后台刷新
              └─ 缓存新鲜 → 返回 grove_enabled
  └─> 若 qualified === true，动态 import GroveDialog 并渲染
        └─> useEffect 内并发调用：
              getGroveSettings() + getGroveNoticeConfig()
            然后 calculateShouldShowGrove(...)
            若 shouldShow === false → onDone('skip_rendering')
            若 shouldShow === true  → markGroveNoticeViewed() + 展示 Dialog
```

#### 流程 B：calculateShouldShowGrove 判定逻辑
```ts
export function calculateShouldShowGrove(
  settingsResult: ApiResult<AccountSettings>,
  configResult: ApiResult<GroveConfig>,
  showIfAlreadyViewed: boolean,
): boolean {
  // 1. API 任一失败 → 不展示（fail-safe）
  // 2. 用户已做出选择（grove_enabled !== null）→ 不展示
  // 3. showIfAlreadyViewed === true → 展示（用于 /privacy-settings 主动进入）
  // 4. 非 grace period → 必须展示
  // 5. grace period 内：按 reminderFrequency 计算是否已到提醒日；从未查看过也展示
}
```

#### 流程 C：用户做出选择后的处理（GroveDialog）
```
用户选择 accept_opt_in / accept_opt_out / defer / escape
  └─> onChange(value)
        ├─> accept_opt_in  → updateGroveSettings(true)  +  analytics
        ├─> accept_opt_out → updateGroveSettings(false) +  analytics
        ├─> defer          → 仅 analytics（grace period 内可延后）
        └─> escape         → 仅 analytics（post-grace period 按 Esc）
  └─> onDone(value) 返回给调用方
```

#### 流程 D：非交互式 headless 检查
```
runHeadless (src/cli/print.ts)
  └─> if (await isQualifiedForGrove()) {
        await checkGroveForNonInteractive()
      }
        └─> calculateShouldShowGrove(..., false)
              ├─> shouldShow === true && grace period
                    → writeToStderr(提示信息) + markGroveNoticeViewed()
              └─> shouldShow === true && post-grace period
                    → writeToStderr([ACTION REQUIRED]...) + gracefulShutdown(1)
```

### 3.3 缓存与性能策略

| 缓存层级 | 实现 | 有效期 | 失效时机 |
|----------|------|--------|----------|
| **会话级 memoize** | `lodash-es/memoize` 包裹 `getGroveSettings` 和 `getGroveNoticeConfig` | 整个 Node 进程生命周期 | `updateGroveSettings()`、`markGroveNoticeViewed()`、API 失败时主动 `cache.clear()` |
| **磁盘缓存** | `GlobalConfig.groveConfigCache[accountId]` | 24 小时（`GROVE_CACHE_EXPIRATION_MS`） | `fetchAndStoreGroveConfig()` 检测到值变化时写入；logout 时不清除（但会清除 memoize 缓存） |
| **资格判定缓存** | `isQualifiedForGrove()` 内部读取磁盘缓存 | 同上 | 同上 |

### 3.4 隐私级别兼容
在 `src/utils/privacyLevel.ts` 中定义了三级隐私策略：
- `essential-traffic`：所有非必要网络请求被禁用。
- `no-telemetry`：仅禁用遥测。
- `default`：全部启用。

Grove 的所有 API 请求（`getGroveSettings`、`getGroveNoticeConfig`）在入口处均检查 `isEssentialTrafficOnly()`，若为 true 则直接返回 `{ success: false }`，**确保在严格隐私模式下不会发出任何 Grove 相关网络流量**。

### 3.5 React Compiler 编译产物
`Grove.tsx` 文件已被 React Compiler（`react/compiler-runtime`）编译，源码中充斥着手动 memo cache 模式：
```js
const $ = _c(34);
if ($[0] !== location || $[1] !== onDone || $[2] !== showIfAlreadyViewed) {
  // 重新计算 effect callback
}
```
这意味着该文件是**构建产物级别的编译后代码**，直接修改可读性极差，且任何手工改动都可能在下次构建时被覆盖。日常维护应修改其 TypeScript 源文件（仓库中似乎直接以编译后文件提交，或构建流程将其覆盖）。

---

## 4. 关键代码路径与文件引用

### 4.1 本目录文件
| 文件 | 说明 |
|------|------|
| `src/components/grove/Grove.tsx` | 唯一文件，导出 `GroveDialog` 和 `PrivacySettingsDialog`（React Compiler 编译后产物） |

### 4.2 上游调用方（谁在使用 Grove 组件）
| 文件 | 调用点 | 说明 |
|------|--------|------|
| `src/interactiveHelpers.tsx` | `showSetupScreens()` | 在 onboarding 或 policy_update_modal 阶段动态 import `GroveDialog` |
| `src/commands/privacy-settings/privacy-settings.tsx` | `call()` | `/privacy-settings` 命令入口，根据用户状态决定渲染 `PrivacySettingsDialog` 或 `GroveDialog` |
| `src/cli/print.ts` | `runHeadless()` | 非交互式模式下调用 `isQualifiedForGrove()` 和 `checkGroveForNonInteractive()`，不渲染 UI |

### 4.3 下游依赖（Grove 调用了谁）
| 文件 | 被调用的函数/类型 | 说明 |
|------|-------------------|------|
| `src/services/api/grove.ts` | `getGroveSettings`, `getGroveNoticeConfig`, `updateGroveSettings`, `markGroveNoticeViewed`, `isQualifiedForGrove`, `calculateShouldShowGrove`, `AccountSettings`, `GroveConfig`, `GroveDecision` | 核心 API 与业务逻辑层 |
| `src/services/analytics/index.js` | `logEvent` | 埋点： viewed / submitted / dismissed / escaped / toggled / exited |
| `src/ink.js` | `Box`, `Link`, `Text`, `useInput` | Ink（终端 React 渲染库）基础组件 |
| `src/components/CustomSelect/index.js` | `Select` | 选项选择器组件 |
| `src/components/design-system/Dialog.js` | `Dialog` | 弹窗容器组件 |
| `src/components/design-system/Byline.js` | `Byline` | 底部提示栏 |
| `src/components/design-system/KeyboardShortcutHint.js` | `KeyboardShortcutHint` | 快捷键提示 |

### 4.4 配置与状态相关文件
| 文件 | 关联点 | 说明 |
|------|--------|------|
| `src/utils/config.ts` | `GlobalConfig.groveConfigCache` | 磁盘缓存结构定义与读写 |
| `src/utils/privacyLevel.ts` | `isEssentialTrafficOnly()` | 隐私级别控制，决定是否跳过 Grove 网络请求 |
| `src/utils/auth.js` | `isConsumerSubscriber()`, `getOauthAccountInfo()` | 用户身份判定 |
| `src/constants/oauth.js` | `getOauthConfig().BASE_API_URL` | API 基础地址 |

### 4.5 缓存清理相关文件
| 文件 | 关联点 | 说明 |
|------|--------|------|
| `src/commands/logout/logout.tsx` | `clearAuthRelatedCaches()` | logout 时清除 `getGroveNoticeConfig.cache` 和 `getGroveSettings.cache` |

---

## 5. 依赖与外部交互

### 5.1 外部 API 端点
Grove 模块通过 OAuth 认证向 Anthropic 后端发起以下请求（均使用 `axios` + `withOAuth401Retry`）：

| 端点 | 方法 | 用途 | 超时 |
|------|------|------|------|
| `/api/oauth/account/settings` | `GET` | 获取用户 Grove 设置 | 默认 |
| `/api/oauth/account/settings` | `PATCH` | 更新 `grove_enabled` | 默认 |
| `/api/oauth/account/grove_notice_viewed` | `POST` | 标记用户已查看通知 | 默认 |
| `/api/claude_code_grove` | `GET` | 获取服务端 Grove 通知配置（Statsig/GrowthBook 驱动） | **3000ms**（短超时，慢则跳过） |

### 5.2 网络层依赖
- `axios`：HTTP 客户端。
- `src/utils/http.js`：`getAuthHeaders`, `getUserAgent`, `withOAuth401Retry` —— 提供统一的 OAuth 401 重试机制。
- `src/utils/userAgent.js`：`getClaudeCodeUserAgent` —— 构造请求 User-Agent。

### 5.3 埋点事件清单
Grove 生命周期内会触发以下 analytics 事件：
- `tengu_grove_policy_viewed` — Dialog 被展示
- `tengu_grove_policy_submitted` — 用户确认选择（state: true/false）
- `tengu_grove_policy_dismissed` — 用户选择 defer
- `tengu_grove_policy_escaped` — 用户按 Esc 退出
- `tengu_grove_policy_exited` — 在 `interactiveHelpers.tsx` 中检测到 `escape` 决策后进程退出
- `tengu_grove_policy_toggled` — 在 `/privacy-settings` 中用户改变了开关状态
- `tengu_grove_print_viewed` — headless 模式下打印了提示信息
- `tengu_grove_privacy_settings_viewed` — `PrivacySettingsDialog` 被展示

### 5.4 第三方库
- `react`（含 `useEffect`, `useState`）
- `react/compiler-runtime`（`_c` 函数）
- `lodash-es/memoize`（API 层缓存）
- `axios`（网络请求）

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### R1：硬编码政策生效日期
代码中多处硬编码了 `"October 8, 2025"`：
- `src/components/grove/Grove.tsx` 的 `GracePeriodContentBody` 和 `PostGracePeriodContentBody`。
- `src/services/api/grove.ts` 的 `checkGroveForNonInteractive()` 的 stderr 提示文本。

**影响**：若政策日期需要调整，必须同时修改编译后产物和 API 层字符串，容易遗漏且构建产物难以维护。

#### R2：React Compiler 编译产物直接入仓
`Grove.tsx` 是 React Compiler 的编译输出，包含 400+ 行手动 memo cache 代码，人类可读性极差。若仓库直接维护该文件而非源文件，后续 UI 调整成本极高。

#### R3：非交互式模式下 post-grace period 强制退出
`checkGroveForNonInteractive()` 在 grace period 结束后会调用 `gracefulShutdown(1)`，这意味着：
- 所有使用 `claude -p` 的 CI/CD 流水线在用户未接受条款时会**直接失败**。
- 没有提供 `--force` 或环境变量绕过机制（除 `isEssentialTrafficOnly()` 间接跳过外）。

#### R4：冷启动资格判定返回 false 导致跳过
`isQualifiedForGrove()` 在无磁盘缓存时返回 `false` 并后台获取，这意味着**全新安装或缓存被清除后的第一次会话永远不会展示 Grove dialog**，合规提醒被延迟到下一次启动。

#### R5：API 失败时静默跳过
`calculateShouldShowGrove` 在任一 API 失败时返回 `false`（隐藏 dialog）。虽然这是 fail-safe 设计，但在服务端不稳定时可能导致大量用户永远看不到政策更新通知。

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| 用户不是 consumer subscriber | `isQualifiedForGrove()` 返回 false，全程不展示 |
| 用户未登录（无 OAuth token） | `getAuthHeaders()` 失败，API 返回 `success: false`，不展示 |
| 组织策略强制 `domain_excluded=true` | `PrivacySettingsDialog` 显示 `"false (for emails with your domain)"`，不可 toggle；`GroveDialog` 仅提供 `accept_opt_out` 选项 |
| `showIfAlreadyViewed=true`（/privacy-settings） | 即使用户已查看过，只要 `grove_enabled === null` 仍会展示 `GroveDialog` |
| 隐私级别为 `essential-traffic` | 所有 Grove API 直接返回失败，不展示、不请求、不阻塞 |
| 并发调用 `getGroveSettings` | `memoize` 保证同一进程内只发一次请求 |

### 6.3 改进建议

#### S1：将政策日期配置化
建议将 `"October 8, 2025"` 提取到 `src/constants/grove.ts` 或从服务端配置（`/api/claude_code_grove`）下发，避免硬编码分散在 UI 和 headless 提示中。

#### S2：明确源文件与编译产物的维护边界
若 `Grove.tsx` 确为 React Compiler 编译产物，应：
- 在仓库中保留原始 `.tsx` 源文件；或
- 在构建流水线中自动重新生成，避免人工直接修改编译后代码。

#### S3：为 headless 模式增加更柔和的降级策略
当前 post-grace period 直接 `gracefulShutdown(1)` 过于强硬。可考虑：
- 增加环境变量（如 `CLAUDE_CODE_SKIP_GROVE_HEADLESS=1`）供自动化场景显式绕过；或
- 将错误级别从 fatal 改为 warning，并允许通过 stderr 输出后继续执行（需产品决策）。

#### S4：增强 API 失败时的重试与告警
当前 API 失败后仅 `logError` 并隐藏 dialog。可考虑：
- 在 `calculateShouldShowGrove` 返回 false  due to API failure 时，向 stderr 打印一条低侵入性的提示（headless 模式）或在 footer 展示一个可忽略的警告（interactive 模式）。
- 增加服务端监控告警，确保 API 高可用。

#### S5：缓存预热策略优化
`isQualifiedForGrove()` 的冷启动 false 行为是设计上的非阻塞策略，但可通过在 `main.tsx` 启动早期（如 settings download 阶段）并行预热 `fetchAndStoreGroveConfig`，提高下一次启动的命中率。

#### S6：补充自动化测试
目前未找到任何针对 Grove 的单元测试或集成测试。建议至少覆盖：
- `calculateShouldShowGrove` 的各分支逻辑（已选择、grace period、reminder frequency、API 失败）。
- `isQualifiedForGrove` 的缓存命中/过期/冷启动逻辑。
- `checkGroveForNonInteractive` 的 grace period / post-grace period 分支。

---

*文档生成时间：2026-03-31*  
*基于仓库 HEAD 代码快照*
