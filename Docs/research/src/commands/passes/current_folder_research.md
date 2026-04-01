# 研究文档：src/commands/passes 目录

## 1. 场景与职责

### 1.1 功能定位
`src/commands/passes` 目录实现了 **Claude Code Guest Passes（访客通行证）** 功能，这是一个用户推荐奖励系统，允许符合条件的用户分享免费的 Claude Code 使用权限给朋友，并可能获得额外的使用额度奖励。

### 1.2 使用场景
- **目标用户**：Claude.ai 的 Max 订阅用户（`isClaudeAISubscriber() && getSubscriptionType() === 'max'`）
- **功能入口**：用户通过 `/passes` 命令访问访客通行证界面
- **核心场景**：
  1. 用户查看剩余的访客通行证数量
  2. 复制推荐链接分享给朋友
  3. 系统追踪推荐链接的兑换状态
  4. 根据活动规则奖励推荐人额外使用额度

### 1.3 命令可见性控制
该命令采用动态可见性策略：
- 仅对符合条件的 Max 订阅用户显示
- 依赖缓存的资格检查结果（`checkCachedPassesEligibility()`）
- 命令描述会根据是否有推荐奖励动态变化

---

## 2. 功能点目的

### 2.1 核心功能模块

| 功能模块 | 目的 | 关键文件 |
|---------|------|---------|
| 资格检查 | 验证用户是否有权限使用访客通行证功能 | `src/services/api/referral.ts` |
| 数据获取 | 从后端 API 获取推荐链接和兑换状态 | `src/services/api/referral.ts` |
| UI 展示 | 以 ASCII 艺术票券形式展示通行证状态 | `src/components/Passes/Passes.tsx` |
| 链接复制 | 支持一键复制推荐链接到剪贴板 | `src/components/Passes/Passes.tsx` |
| Upsell 提示 | 在 Logo 区域显示推广提示 | `src/components/LogoV2/GuestPassesUpsell.tsx` |
| 访问追踪 | 记录用户访问行为，控制提示频率 | `src/commands/passes/passes.tsx` |

### 2.2 数据结构

#### PassStatus（通行证状态）
```typescript
type PassStatus = {
  passNumber: number;    // 通行证序号（1-3）
  isAvailable: boolean;  // 是否可用（未被兑换）
};
```

#### 缓存结构（GlobalConfig）
```typescript
passesEligibilityCache?: Record<string, ReferralEligibilityResponse & { timestamp: number }>
passesUpsellSeenCount?: number      // Upsell 展示次数计数
hasVisitedPasses?: boolean          // 是否访问过 /passes
passesLastSeenRemaining?: number    // 上次看到的剩余通行证数量
```

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 命令注册与加载流程

```
src/commands/passes/index.ts
    ↓ 定义 Command 配置对象
    ↓ 类型: 'local-jsx'
    ↓ 懒加载: load: () => import('./passes.js')
    ↓ 动态描述: 根据 getCachedReferrerReward() 返回不同描述
    ↓ 动态可见性: isHidden 基于 checkCachedPassesEligibility()
```

#### 3.1.2 资格检查流程

```
src/services/api/referral.ts:shouldCheckForPasses()
    ↓ 检查条件:
        - 有 organizationUuid
        - 是 Claude.ai 订阅用户 (isClaudeAISubscriber())
        - 订阅类型为 Max (getSubscriptionType() === 'max')
    ↓ 检查缓存状态 (checkCachedPassesEligibility())
        - 无缓存 → needsRefresh: true, hasCache: false
        - 缓存过期 (>24小时) → needsRefresh: true, hasCache: true
        - 缓存有效 → 直接返回缓存结果
```

#### 3.1.3 数据获取流程

```
getCachedOrFetchPassesEligibility() [非阻塞式]
    ↓ 冷启动（无缓存）
        → 触发后台获取 (fetchAndStorePassesEligibility)
        → 立即返回 null（命令本次会话不可用）
    ↓ 缓存过期
        → 返回过期缓存数据
        → 后台刷新缓存
    ↓ 缓存有效
        → 直接返回缓存数据

fetchReferralEligibility(campaign = 'claude_code_guest_pass')
    ↓ 调用 API: GET /api/oauth/organizations/{orgUUID}/referral/eligibility
    ↓ 返回: ReferralEligibilityResponse
        - eligible: boolean
        - referral_code_details: { referral_link, campaign }
        - referrer_reward: { amount_minor_units, currency }
        - remaining_passes: number

fetchReferralRedemptions(campaign)
    ↓ 调用 API: GET /api/oauth/organizations/{orgUUID}/referral/redemptions
    ↓ 返回: ReferralRedemptionsResponse
        - redemptions: Array<{redeemed_at, redeemed_by}>
        - limit: number (最大可兑换数，默认3)
```

#### 3.1.4 UI 渲染流程

```
src/commands/passes/passes.tsx:call()
    ↓ 标记访问状态 (hasVisitedPasses = true)
    ↓ 记录分析事件 (tengu_guest_passes_visited)
    ↓ 渲染 Passes 组件

src/components/Passes/Passes.tsx
    ↓ 加载状态: "Loading guest pass information…"
    ↓ 获取资格数据 (getCachedOrFetchPassesEligibility)
    ↓ 获取兑换数据 (fetchReferralRedemptions)
    ↓ 构建 PassStatus 数组
    ↓ 渲染 ASCII 票券艺术
        - 可用: ┌──────────┐ / ) CC ✻ ┊ ( / └──────────┘
        - 已兑换: 灰色带斜线划掉效果
    ↓ 显示推荐链接（可点击复制）
    ↓ 显示活动说明和条款链接
```

#### 3.1.5 用户交互流程

```
用户按 Enter
    ↓ 复制推荐链接到剪贴板 (setClipboard)
    ↓ 记录分析事件 (tengu_guest_passes_link_copied)
    ↓ 显示成功消息
    ↓ 调用 onDone 关闭组件

用户按 Esc
    ↓ 调用 handleCancel
    ↓ 显示 "Guest passes dialog dismissed"
    ↓ 调用 onDone 关闭组件
```

### 3.2 关键数据结构

#### 3.2.1 API 类型定义

```typescript
// ReferralCampaign - 活动类型
 type ReferralCampaign = 'claude_code_guest_pass' | string;

// ReferralEligibilityResponse - 资格检查响应
interface ReferralEligibilityResponse {
  eligible: boolean;
  referral_code_details?: {
    referral_link: string;
    campaign: string;
  };
  referrer_reward?: ReferrerRewardInfo;
  remaining_passes?: number;
}

// ReferrerRewardInfo - 推荐人奖励信息
interface ReferrerRewardInfo {
  amount_minor_units: number;  // 金额（最小货币单位，如美分）
  currency: string;            // 货币代码（USD, EUR等）
}

// ReferralRedemptionsResponse - 兑换记录响应
interface ReferralRedemptionsResponse {
  redemptions: Array<{
    redeemed_at: string;
    redeemed_by: string;
  }>;
  limit: number;
}
```

#### 3.2.2 缓存策略

```typescript
// 缓存过期时间: 24小时
const CACHE_EXPIRATION_MS = 24 * 60 * 60 * 1000;

// 缓存键: organizationUuid
// 缓存值: ReferralEligibilityResponse + timestamp

// 防重复请求机制
let fetchInProgress: Promise<ReferralEligibilityResponse | null> | null = null;
```

### 3.3 协议与 API

#### 3.3.1 后端 API 端点

| 端点 | 方法 | 用途 | 超时 |
|-----|------|------|------|
| `/api/oauth/organizations/{orgUUID}/referral/eligibility` | GET | 检查用户资格 | 5秒 |
| `/api/oauth/organizations/{orgUUID}/referral/redemptions` | GET | 获取兑换记录 | 10秒 |

#### 3.3.2 请求头

```typescript
{
  Authorization: `Bearer ${accessToken}`,
  'Content-Type': 'application/json',
  'anthropic-version': '2023-06-01',
  'x-organization-uuid': orgUUID,
}
```

#### 3.3.3 查询参数

```typescript
{
  campaign: 'claude_code_guest_pass'  // 活动标识
}
```

### 3.4 命令配置

```typescript
// src/commands/passes/index.ts
export default {
  type: 'local-jsx',
  name: 'passes',
  description: 动态计算,
  isHidden: 基于资格缓存,
  load: () => import('./passes.js'),
} satisfies Command
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件清单

| 文件路径 | 职责 | 关键导出 |
|---------|------|---------|
| `src/commands/passes/index.ts` | 命令注册配置 | Command 配置对象 |
| `src/commands/passes/passes.tsx` | 命令入口实现 | `call()` 函数 |
| `src/components/Passes/Passes.tsx` | UI 组件 | `Passes` React 组件 |
| `src/services/api/referral.ts` | API 服务 | 资格检查、数据获取函数 |
| `src/components/LogoV2/GuestPassesUpsell.tsx` | Upsell 组件 | `GuestPassesUpsell`, `useShowGuestPassesUpsell` |
| `src/utils/config.ts` | 配置管理 | `GlobalConfig` 类型定义 |
| `src/utils/auth.ts` | 认证工具 | `isClaudeAISubscriber`, `getSubscriptionType` |

### 4.2 调用关系图

```
┌─────────────────────────────────────────────────────────────────┐
│                        用户交互层                                │
│  ┌─────────────────┐  ┌─────────────────────────────────────┐  │
│  │ /passes 命令    │  │ Logo V2 Upsell                      │  │
│  │ (commands/passes)│  │ (LogoV2/GuestPassesUpsell.tsx)      │  │
│  └────────┬────────┘  └──────────────────┬──────────────────┘  │
└───────────┼──────────────────────────────┼─────────────────────┘
            │                              │
            ▼                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                        命令执行层                                │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ passes.tsx:call()                                       │    │
│  │ - 记录访问状态 (hasVisitedPasses)                       │    │
│  │ - 记录分析事件 (tengu_guest_passes_visited)             │    │
│  │ - 渲染 Passes 组件                                      │    │
│  └────────────────────────┬────────────────────────────────┘    │
└───────────────────────────┼─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                        UI 组件层                                 │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ Passes.tsx                                              │    │
│  │ - 加载状态管理                                          │    │
│  │ - 调用 API 获取数据                                     │    │
│  │ - 渲染 ASCII 票券                                       │    │
│  │ - 处理用户输入 (Enter/Esc)                              │    │
│  └────────────────────────┬────────────────────────────────┘    │
└───────────────────────────┼─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                        API 服务层                                │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ referral.ts                                             │    │
│  │ - fetchReferralEligibility()                            │    │
│  │ - fetchReferralRedemptions()                            │    │
│  │ - getCachedOrFetchPassesEligibility()                   │    │
│  │ - fetchAndStorePassesEligibility()                      │    │
│  │ - checkCachedPassesEligibility()                        │    │
│  │ - getCachedReferrerReward()                             │    │
│  │ - getCachedRemainingPasses()                            │    │
│  │ - formatCreditAmount()                                  │    │
│  └────────────────────────┬────────────────────────────────┘    │
└───────────────────────────┼─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                        基础设施层                                │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │ config.ts   │  │ auth.ts     │  │ teleport/api.ts         │  │
│  │ (全局配置)   │  │ (认证状态)   │  │ (API 请求工具)          │  │
│  └─────────────┘  └─────────────┘  └─────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### 4.3 启动预取

```typescript
// src/main.tsx
import { prefetchPassesEligibility } from './services/api/referral.js';

// 在应用启动时预取资格数据
void prefetchPassesEligibility();
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

#### 5.1.1 核心工具

| 依赖模块 | 用途 | 关键函数/类型 |
|---------|------|--------------|
| `src/utils/config.ts` | 全局配置读写 | `getGlobalConfig`, `saveGlobalConfig`, `GlobalConfig` |
| `src/utils/auth.ts` | 认证状态检查 | `isClaudeAISubscriber`, `getSubscriptionType`, `getOauthAccountInfo` |
| `src/utils/teleport/api.ts` | API 请求准备 | `prepareApiRequest`, `getOAuthHeaders` |
| `src/utils/privacyLevel.ts` | 隐私级别检查 | `isEssentialTrafficOnly` |
| `src/services/analytics/index.ts` | 分析事件记录 | `logEvent` |
| `src/ink/termio/osc.ts` | 剪贴板操作 | `setClipboard` |

#### 5.1.2 UI 依赖

| 依赖模块 | 用途 |
|---------|------|
| `src/ink.js` | Ink React 组件 (Box, Text, Link, useInput) |
| `src/components/design-system/Pane.tsx` | 面板容器组件 |
| `src/hooks/useExitOnCtrlCDWithKeybindings.ts` | Ctrl+C/D 退出处理 |
| `src/keybindings/useKeybinding.ts` | 键盘绑定 |

### 5.2 外部依赖

#### 5.2.1 后端 API

- **基础 URL**: `getOauthConfig().BASE_API_URL`
- **认证方式**: OAuth Bearer Token
- **组织标识**: `x-organization-uuid` 请求头

#### 5.2.2 分析事件

| 事件名 | 触发时机 | 参数 |
|-------|---------|------|
| `tengu_guest_passes_visited` | 访问 /passes 命令 | `is_first_visit: boolean` |
| `tengu_guest_passes_link_copied` | 复制推荐链接 | 无 |
| `tengu_guest_passes_upsell_shown` | 显示 Upsell | `seen_count: number` |

### 5.3 配置项

```typescript
// GlobalConfig 中的相关配置
interface GlobalConfig {
  // 资格缓存（按组织ID）
  passesEligibilityCache?: Record<string, ReferralEligibilityResponse & { timestamp: number }>;
  
  // Upsell 展示次数
  passesUpsellSeenCount?: number;
  
  // 是否访问过 /passes
  hasVisitedPasses?: boolean;
  
  // 上次看到的剩余通行证数
  passesLastSeenRemaining?: number;
}
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 缓存一致性问题

**风险描述**: 
- 资格缓存 24 小时过期，期间用户订阅状态变化可能导致命令可见性不一致
- 冷启动时无缓存，命令首次不可用，需等待后台获取完成

**缓解措施**:
- 后台自动刷新机制（`fetchAndStorePassesEligibility`）
- 缓存过期时返回过期数据并后台刷新

#### 6.1.2 API 依赖风险

**风险描述**:
- 后端 API 超时（5秒/10秒）可能导致用户体验下降
- 网络故障时无法获取最新兑换状态

**缓解措施**:
- 非阻塞式数据获取（返回缓存或 null）
- 错误降级处理（显示 "Guest passes are not currently available"）

#### 6.1.3 隐私合规风险

**风险描述**:
- 用户启用 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 时，预取请求应被跳过

**缓解措施**:
- `prefetchPassesEligibility()` 中检查 `isEssentialTrafficOnly()`

### 6.2 边界情况

| 边界情况 | 处理逻辑 |
|---------|---------|
| 无 organizationUuid | 直接返回不合格（`shouldCheckForPasses`） |
| 非 Max 订阅用户 | 命令隐藏（`isHidden: true`） |
| 缓存未命中 | 触发后台获取，当前返回 null |
| API 请求失败 | 记录错误，显示不可用状态 |
| 用户已访问过 /passes | Upsell 不再显示（`hasVisitedPasses` 检查） |
| Upsell 已显示 3 次 | 不再显示（`passesUpsellSeenCount >= 3`） |
| 通行证数量增加 | 重置 Upsell 计数器（`resetIfPassesRefreshed`） |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **合并 API 请求**: 当前需要两次 API 调用（eligibility + redemptions），可考虑后端合并为单次请求
2. **缓存预热**: 在用户登录后立即预取资格数据，减少冷启动延迟

#### 6.3.2 用户体验

1. **加载状态优化**: 当前显示简单文本，可考虑添加加载动画
2. **错误重试**: 添加手动刷新按钮，允许用户在失败时重试
3. **实时更新**: 考虑 WebSocket 或轮询机制，实时更新兑换状态

#### 6.3.3 代码质量

1. **类型定义集中化**: `ReferralCampaign` 等类型分散在多处，建议集中到 `src/services/oauth/types.js`
2. **测试覆盖**: 添加单元测试覆盖资格检查逻辑和缓存策略
3. **文档完善**: 补充 API 契约文档（请求/响应格式、错误码）

#### 6.3.4 可观测性

1. **更多分析事件**: 
   - `tengu_guest_passes_eligibility_fetch_failed` - 资格获取失败
   - `tengu_guest_passes_redemptions_fetch_failed` - 兑换记录获取失败
   - `tengu_guest_passes_cache_hit/miss` - 缓存命中率

2. **性能指标**: 
   - API 响应时间监控
   - 缓存命中率统计

### 6.4 安全考虑

1. **推荐链接安全**: 确保推荐链接不可预测，防止暴力破解
2. **数据验证**: 后端应验证兑换请求的合法性，防止重复兑换
3. **隐私保护**: 推荐人/被推荐人信息在分析事件中应脱敏处理

---

## 附录：文件引用速查

### 核心实现
- `src/commands/passes/index.ts` - 命令注册
- `src/commands/passes/passes.tsx` - 命令入口
- `src/components/Passes/Passes.tsx` - UI 组件
- `src/services/api/referral.ts` - API 服务

### 相关组件
- `src/components/LogoV2/GuestPassesUpsell.tsx` - Upsell 组件
- `src/services/tips/tipRegistry.ts` - 提示注册表（guest-passes tip）

### 基础设施
- `src/utils/config.ts` - 配置管理
- `src/utils/auth.ts` - 认证工具
- `src/utils/teleport/api.ts` - API 工具
- `src/utils/privacyLevel.ts` - 隐私级别
- `src/services/analytics/index.ts` - 分析服务

### 启动入口
- `src/main.tsx` - 应用启动（预取资格数据）
- `src/commands.ts` - 命令汇总（导入 passes 命令）
