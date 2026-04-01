# rate-limit-options 命令研究文档

## 1. 场景与职责

`rate-limit-options` 是一个**内部使用的本地 JSX 命令**，当用户达到 Claude AI 的速率限制时，提供一个交互式菜单让用户选择后续操作。

### 核心场景
- **触发时机**: 当用户的 API 请求因速率限制被拒绝（429 错误）时，系统会引导用户执行 `/rate-limit-options` 命令
- **用户群体**: 仅限 Claude AI 订阅用户（Pro/Max/Team/Enterprise）
- **命令特性**: 
  - `isHidden: true` - 不在帮助文档或自动补全中显示
  - `type: 'local-jsx'` - 本地渲染的 React 组件
  - 通过 `isEnabled()` 检查确保只有 Claude AI 订阅者才能使用

### 职责边界
- 不负责检测速率限制（由 `claudeAiLimits.ts` 处理）
- 不负责显示警告通知（由 `useRateLimitWarningNotification.tsx` 处理）
- 专注于**提供选项菜单**并**路由到相应的子命令**

---

## 2. 功能点目的

### 2.1 主功能：速率限制选项菜单

当用户触发 `/rate-limit-options` 时，系统显示一个对话框，提供以下选项：

| 选项 | 条件 | 行为 |
|------|------|------|
| **Stop and wait for limit to reset** | 始终显示 | 取消操作，等待限制重置 |
| **Request extra usage** / **Add funds to continue with extra usage** / **Switch to extra usage** | 用户有 billing 权限且 overage 可用时 | 调用 `/extra-usage` 命令 |
| **Upgrade your plan** | 非 Max 20x 用户、非 Team/Enterprise、upgrade 命令启用时 | 调用 `/upgrade` 命令 |

### 2.2 动态选项逻辑

选项的显示顺序和内容由以下因素决定：

1. **订阅类型** (`subscriptionType`): max/pro/team/enterprise
2. **速率限制等级** (`rateLimitTier`): 如 `default_claude_max_20x`
3. **Overage 状态** (`overageStatus`): allowed/rejected/allowed_warning
4. **Overage 禁用原因** (`overageDisabledReason`): out_of_credits, org_level_disabled 等
5. **Billing 权限** (`hasClaudeAiBillingAccess`): 是否有权限管理账单
6. **Feature Flag** (`tengu_jade_anvil_4`): 控制选项排序（buyFirst 实验）

### 2.3 团队/企业用户特殊处理

- 如果用户是 Team/Enterprise 成员且没有 billing 权限：
  - 显示 "Request more" 或 "Request extra usage" 而非 "Add funds"
  - 如果组织 spending cap 已耗尽且需要向管理员请求，则隐藏 extra-usage 选项

---

## 3. 具体技术实现

### 3.1 文件结构

```
src/commands/rate-limit-options/
├── index.ts                    # 命令定义和元数据
└── rate-limit-options.tsx      # React 组件实现
```

### 3.2 命令定义 (`index.ts`)

```typescript
const rateLimitOptions = {
  type: 'local-jsx',
  name: 'rate-limit-options',
  description: 'Show options when rate limit is reached',
  isEnabled: () => {
    if (!isClaudeAISubscriber()) {
      return false
    }
    return true
  },
  isHidden: true, // Hidden from help - only used internally
  load: () => import('./rate-limit-options.js'),
} satisfies Command
```

### 3.3 核心组件 (`rate-limit-options.tsx`)

#### 类型定义
```typescript
type RateLimitOptionsMenuOptionType = 'upgrade' | 'extra-usage' | 'cancel'

type RateLimitOptionsMenuProps = {
  onDone: (result?: string, options?: { display?: CommandResultDisplay }) => void
  context: ToolUseContext & LocalJSXCommandContext
}
```

#### 状态与数据流

1. **获取限制状态**: 使用 `useClaudeAiLimits()` hook 获取当前限制状态
2. **获取用户信息**: 
   - `getSubscriptionType()` - 订阅类型
   - `getRateLimitTier()` - 速率限制等级
   - `getOauthAccountInfo()` - 账户信息（含 `hasExtraUsageEnabled`）
3. **Feature Flag**: `getFeatureValue_CACHED_MAY_BE_STALE("tengu_jade_anvil_4", false)` 控制选项排序

#### 选项构建逻辑

```typescript
// 伪代码表示核心逻辑
const actionOptions = []

// 1. 添加 extra-usage 选项（如果启用且符合条件）
if (extraUsage.isEnabled()) {
  const hasBillingAccess = hasClaudeAiBillingAccess()
  const needsToRequestFromAdmin = isTeamOrEnterprise && !hasBillingAccess
  const isOrgSpendCapDepleted = /* 检查 overage 禁用原因 */
  
  if (!(needsToRequestFromAdmin && isOrgSpendCapDepleted)) {
    const label = needsToRequestFromAdmin 
      ? (isOverageState ? "Request more" : "Request extra usage")
      : (hasExtraUsageEnabled ? "Add funds to continue with extra usage" : "Switch to extra usage")
    actionOptions.push({ label, value: "extra-usage" })
  }
}

// 2. 添加 upgrade 选项（如果不是 Max 20x 且不是 Team/Enterprise）
if (!isMax20x && !isTeamOrEnterprise && upgrade.isEnabled()) {
  actionOptions.push({ label: "Upgrade your plan", value: "upgrade" })
}

// 3. 添加 cancel 选项
const cancelOption = { label: "Stop and wait for limit to reset", value: "cancel" }

// 4. 根据 feature flag 决定排序
const options = buyFirst 
  ? [...actionOptions, cancelOption]  // 购买选项优先
  : [cancelOption, ...actionOptions]  // 取消选项优先（默认）
```

#### 事件处理

```typescript
const handleSelect = (value: RateLimitOptionsMenuOptionType) => {
  if (value === 'upgrade') {
    logEvent('tengu_rate_limit_options_menu_select_upgrade', {})
    upgradeCall(onDone, context).then(jsx => {
      if (jsx) setSubCommandJSX(jsx)
    })
  } else if (value === 'extra-usage') {
    logEvent('tengu_rate_limit_options_menu_select_extra_usage', {})
    extraUsageCall(onDone, context).then(jsx => {
      if (jsx) setSubCommandJSX(jsx)
    })
  } else if (value === 'cancel') {
    handleCancel()
  }
}
```

### 3.4 子命令调用机制

命令通过动态导入调用子命令：

```typescript
import { call as extraUsageCall } from '../extra-usage/extra-usage.js'
import { call as upgradeCall } from '../upgrade/upgrade.js'

// 调用时返回 JSX 组件，由子命令渲染
upgradeCall(onDone, context).then(jsx => {
  if (jsx) {
    setSubCommandJSX(jsx)  // 渲染子命令 UI
  }
})
```

### 3.5 渲染输出

使用 `Dialog` 和 `Select` 组件渲染交互式菜单：

```typescript
<Dialog 
  title="What do you want to do?" 
  onCancel={handleCancel} 
  color="suggestion"
>
  <Select 
    options={options} 
    onChange={handleSelect} 
    visibleOptionCount={options.length} 
  />
</Dialog>
```

---

## 4. 关键代码路径与文件引用

### 4.1 调用入口

| 文件 | 函数/代码 | 说明 |
|------|----------|------|
| `src/screens/REPL.tsx` | `handleOpenRateLimitOptions` | 用户点击消息中的速率限制提示时触发 |
| `src/screens/REPL.tsx` | `onSubmitRef.current('/rate-limit-options', ...)` | 实际触发命令执行 |

### 4.2 命令注册

| 文件 | 代码 | 说明 |
|------|------|------|
| `src/commands.ts` | `import rateLimitOptions from './commands/rate-limit-options/index.js'` | 导入命令 |
| `src/commands.ts` | `rateLimitOptions,` | 添加到 COMMANDS 数组 |

### 4.3 依赖服务

| 文件 | 导出/函数 | 用途 |
|------|----------|------|
| `src/services/claudeAiLimits.ts` | `ClaudeAILimits` 类型, `currentLimits` | 速率限制状态定义和存储 |
| `src/services/claudeAiLimitsHook.ts` | `useClaudeAiLimits()` | React hook 获取限制状态 |
| `src/services/rateLimitMessages.ts` | `getRateLimitWarning()`, `getUsingOverageText()` | 生成警告消息 |
| `src/utils/auth.ts` | `isClaudeAISubscriber()`, `getSubscriptionType()`, `getRateLimitTier()`, `getOauthAccountInfo()` | 用户认证和订阅信息 |
| `src/utils/billing.ts` | `hasClaudeAiBillingAccess()` | 检查 billing 权限 |
| `src/services/analytics/growthbook.ts` | `getFeatureValue_CACHED_MAY_BE_STALE()` | Feature flag 检查 |

### 4.4 子命令依赖

| 文件 | 导出 | 用途 |
|------|------|------|
| `src/commands/extra-usage/index.ts` | `extraUsage` 命令定义 | 配置额外使用额度 |
| `src/commands/extra-usage/extra-usage.tsx` | `call()` 函数 | 执行 extra-usage 逻辑 |
| `src/commands/upgrade/index.ts` | `upgrade` 命令定义 | 升级订阅计划 |
| `src/commands/upgrade/upgrade.tsx` | `call()` 函数 | 执行 upgrade 逻辑 |

### 4.5 消息传播路径

```
Rate Limit 触发
    ↓
REPL.tsx: handleOpenRateLimitOptions()
    ↓
/rate-limit-options 命令执行
    ↓
rate-limit-options.tsx: RateLimitOptionsMenu 渲染
    ↓
用户选择选项
    ↓
调用 upgradeCall() 或 extraUsageCall()
    ↓
子命令渲染其 UI（如 Login 组件）
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 类型 | 说明 |
|------|------|------|
| `react` | 运行时 | React 组件渲染 |
| `src/components/CustomSelect/select.js` | UI 组件 | Select 下拉选择组件 |
| `src/components/design-system/Dialog.js` | UI 组件 | Dialog 对话框组件 |

### 5.2 内部服务依赖

```
rate-limit-options
├── commands.js (类型定义)
├── types/command.js (LocalJSXCommandOnDone, CommandResultDisplay)
├── Tool.js (ToolUseContext)
├── services/analytics/index.js (logEvent)
├── services/analytics/growthbook.js (getFeatureValue_CACHED_MAY_BE_STALE)
├── services/claudeAiLimitsHook.js (useClaudeAiLimits)
├── utils/auth.js (getOauthAccountInfo, getRateLimitTier, getSubscriptionType, isClaudeAISubscriber)
└── utils/billing.js (hasClaudeAiBillingAccess)
```

### 5.3 子命令交互

```
rate-limit-options
├── extra-usage (同级命令)
│   ├── extra-usage.tsx (call 函数)
│   └── login/login.tsx (Login 组件)
└── upgrade (同级命令)
    ├── upgrade.tsx (call 函数)
    └── login/login.tsx (Login 组件)
```

### 5.4 事件追踪

命令记录以下分析事件：

| 事件名 | 触发条件 |
|--------|----------|
| `tengu_rate_limit_options_menu_select_upgrade` | 用户选择 "Upgrade your plan" |
| `tengu_rate_limit_options_menu_select_extra_usage` | 用户选择 extra-usage 相关选项 |
| `tengu_rate_limit_options_menu_cancel` | 用户选择 "Stop and wait" 或取消 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 子命令渲染失败
- **问题**: 如果 `upgradeCall` 或 `extraUsageCall` 返回 `null`（如用户已在最高计划），UI 不会给出反馈
- **代码位置**: `rate-limit-options.tsx:156-168`
- **缓解**: 子命令内部通过 `onDone` 回调返回消息

#### 风险 2: Feature Flag 缓存过期
- **问题**: 使用 `getFeatureValue_CACHED_MAY_BE_STALE` 获取 `buyFirst` 标志，可能返回过期值
- **影响**: 选项排序可能不符合预期
- **缓解**: 该 flag 用于实验，非关键功能

#### 风险 3: 团队用户无 billing 权限时的体验
- **问题**: 当 Team/Enterprise 用户无 billing 权限且 spending cap 耗尽时，extra-usage 选项被完全隐藏
- **影响**: 用户看不到任何升级选项，只能等待
- **代码位置**: `rate-limit-options.tsx:61-62`

#### 风险 4: 并发状态更新
- **问题**: `claudeAiLimits` 状态通过全局 `statusListeners` 更新，可能存在竞态条件
- **缓解**: React 的批处理机制通常能正确处理

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| 用户已是 Max 20x | 不显示 upgrade 选项 |
| 用户是 Team/Enterprise | 不显示 upgrade 选项（需联系管理员） |
| overageStatus = 'rejected' 且 org 信用耗尽 | 隐藏 extra-usage 选项 |
| 非 Claude AI 订阅者 | 命令被禁用（`isEnabled()` 返回 false） |
| 远程模式 | 通过 `useRateLimitWarningNotification` 单独处理通知 |

### 6.3 改进建议

#### 建议 1: 添加空状态处理
```typescript
// 当 actionOptions 为空时，显示提示信息
if (actionOptions.length === 0) {
  return (
    <Dialog title="Rate limit reached" onCancel={handleCancel}>
      <Text>Your organization has reached its spending limit. Please contact your administrator.</Text>
    </Dialog>
  )
}
```

#### 建议 2: 使用非过期的 Feature Flag API
考虑使用 `getFeatureValue_DEPRECATED` 或等待初始化完成，确保 `buyFirst` 值是最新的。

#### 建议 3: 统一子命令错误处理
当前子命令错误处理分散在各处，建议统一错误边界：
```typescript
try {
  const jsx = await upgradeCall(onDone, context)
  if (jsx) setSubCommandJSX(jsx)
} catch (error) {
  logEvent('tengu_rate_limit_options_subcommand_error', { error: error.message })
  onDone('Failed to open upgrade options. Please try again.')
}
```

#### 建议 4: 添加加载状态
子命令加载可能需要时间（涉及网络请求），建议添加加载指示器：
```typescript
const [isLoading, setIsLoading] = useState(false)

const handleSelect = async (value) => {
  setIsLoading(true)
  try {
    // ... 处理逻辑
  } finally {
    setIsLoading(false)
  }
}
```

#### 建议 5: 国际化支持
当前所有文本都是硬编码的英文，建议添加 i18n 支持以便本地化。

### 6.4 测试建议

| 测试场景 | 验证点 |
|----------|--------|
| Pro 用户达到 session limit | 显示 upgrade 和 extra-usage 选项 |
| Max 20x 用户达到 limit | 只显示 extra-usage 选项 |
| Team 用户无 billing 权限 | 显示 "Request extra usage" |
| Team 用户 spending cap 耗尽 | 隐藏 extra-usage 选项 |
| 取消操作 | 正确调用 `onDone(undefined, { display: 'skip' })` |
| 子命令返回 null | UI 不崩溃，能正确处理 |

---

## 附录：相关代码引用

### A.1 命令注册（`src/commands.ts`）
```typescript
// Line 184
import rateLimitOptions from './commands/rate-limit-options/index.js'

// Line 316
rateLimitOptions,
```

### A.2 REPL 调用点（`src/screens/REPL.tsx`）
```typescript
// Line 3615-3621
const handleOpenRateLimitOptions = useCallback(() => {
  void onSubmitRef.current('/rate-limit-options', {
    setCursorOffset: () => {},
    clearBuffer: () => {},
    resetHistory: () => {}
  })
}, [])
```

### A.3 Messages 组件传递（`src/components/Messages.tsx`）
```typescript
// Line 225
onOpenRateLimitOptions?: () => void

// Line 624
onOpenRateLimitOptions={onOpenRateLimitOptions}
```

### A.4 MessageRow 传递（`src/components/MessageRow.tsx`）
```typescript
// Line 32
onOpenRateLimitOptions?: () => void

// Line 232-233
onOpenRateLimitOptions={onOpenRateLimitOptions}
```
