# check1mAccess.ts 深度研究文档

## 场景与职责

本模块负责**控制用户对 1M 上下文窗口功能的访问权限**。Claude Code 为特定模型（Opus 4.6 和 Sonnet 4.x）提供 1M token 的扩展上下文能力，但并非所有用户都能无限制使用此功能。该模块基于用户订阅类型和账户配额状态，实施精细化的访问控制策略。

**核心职责：**
- 判断当前用户是否有权使用 Opus 1M 上下文
- 判断当前用户是否有权使用 Sonnet 1M 上下文
- 区分 Claude.ai 订阅者与非订阅者（API/PAYG）的不同权限逻辑
- 集成配额限制系统，处理额外使用额度（extra usage）的启用状态

## 功能点目的

### 1. 订阅者与非订阅者权限区分

| 用户类型 | 权限逻辑 |
|---------|---------|
| Claude.ai 订阅者 | 需要检查 `extra usage` 是否启用，受配额限制 |
| 非订阅者（API/PAYG）| 直接允许访问，不受配额限制 |

### 2. Extra Usage 状态检查

订阅者的 1M 访问权限取决于 `cachedExtraUsageDisabledReason` 配置值：
- `undefined`: 缓存未初始化，保守处理为**未启用**
- `null`: 无禁用原因，额外使用已**启用**
- `'out_of_credits'`: 额度耗尽，但仍视为**已启用**（只是暂时不可用）
- 其他原因（如未配置、组织禁用等）：**未启用**

### 3. 全局禁用开关

通过 `CLAUDE_CODE_DISABLE_1M_CONTEXT` 环境变量可全局禁用 1M 功能（用于 HIPAA 合规等场景）。

## 具体技术实现

### 关键数据结构

```typescript
// 来自 claudeAiLimits.ts 的禁用原因类型
export type OverageDisabledReason =
  | 'overage_not_provisioned'      // 未配置超额使用
  | 'org_level_disabled'           // 组织级别禁用
  | 'org_level_disabled_until'     // 组织临时禁用
  | 'out_of_credits'               // 额度耗尽（但仍视为已配置）
  | 'seat_tier_level_disabled'     // 席位层级禁用
  | 'member_level_disabled'        // 成员级别禁用
  | 'seat_tier_zero_credit_limit'  // 零信用额度
  | 'group_zero_credit_limit'      // 组零信用额度
  | 'member_zero_credit_limit'     // 成员零信用额度
  | 'org_service_level_disabled'   // 组织服务禁用
  | 'org_service_zero_credit_limit'// 组织服务零额度
  | 'no_limits_configured'         // 未配置限制
  | 'unknown'                      // 未知原因
```

### 核心函数流程

#### `isExtraUsageEnabled()`

```
获取 cachedExtraUsageDisabledReason
    ↓
undefined? → 返回 false（保守策略）
    ↓
null? → 返回 true（完全启用）
    ↓
'out_of_credits'? → 返回 true（已配置但耗尽）
    ↓
其他原因 → 返回 false（未配置或禁用）
```

#### `checkOpus1mAccess()` / `checkSonnet1mAccess()`

```
检查全局禁用开关 (is1mContextDisabled)
    ↓ 如果被禁用 → 返回 false
检查用户类型
    ↓ Claude.ai 订阅者
        检查 isExtraUsageEnabled()
            true → 返回 true
            false → 返回 false
    ↓ 非订阅者
        直接返回 true
```

### 代码实现

```typescript
// 行 46-72
export function checkOpus1mAccess(): boolean {
  if (is1mContextDisabled()) {
    return false
  }

  if (isClaudeAISubscriber()) {
    // 订阅者需要 extra usage 启用
    return isExtraUsageEnabled()
  }

  // 非订阅者（API/PAYG）直接允许
  return true
}
```

## 关键代码路径与文件引用

### 依赖文件

| 文件路径 | 依赖内容 |
|---------|---------|
| `src/services/claudeAiLimits.ts` | `OverageDisabledReason` 类型定义 |
| `src/utils/auth.ts` | `isClaudeAISubscriber()` - 判断是否为订阅者 |
| `src/utils/config.ts` | `getGlobalConfig()` - 获取全局配置（含 cachedExtraUsageDisabledReason） |
| `src/utils/context.ts` | `is1mContextDisabled()` - 全局禁用检查 |

### 被调用方

| 文件路径 | 使用场景 |
|---------|---------|
| `src/utils/model/contextWindowUpgradeCheck.ts` | 获取可用升级选项时检查 1M 访问权限 |
| `src/utils/model/modelOptions.ts` | 构建模型选择器选项时决定是否显示 1M 选项 |

## 依赖与外部交互

### 配置依赖

模块依赖 `GlobalConfig.cachedExtraUsageDisabledReason` 字段，该字段由 `claudeAiLimits.ts` 在 API 响应头中解析并缓存：

```typescript
// 来自 claudeAiLimits.ts (行 441-452)
function cacheExtraUsageDisabledReason(headers: globalThis.Headers): void {
  const reason = headers.get('anthropic-ratelimit-unified-overage-disabled-reason') ?? null
  const cached = getGlobalConfig().cachedExtraUsageDisabledReason
  if (cached !== reason) {
    saveGlobalConfig(current => ({
      ...current,
      cachedExtraUsageDisabledReason: reason,
    }))
  }
}
```

### 环境变量

- `CLAUDE_CODE_DISABLE_1M_CONTEXT`: 全局禁用 1M 上下文

## 风险、边界与改进建议

### 风险点

1. **缓存失效风险**: `cachedExtraUsageDisabledReason` 可能过期，如果用户刚购买了额外额度但缓存未更新，会被错误地拒绝访问

2. **保守策略副作用**: 当 `reason === undefined`（缓存未初始化）时返回 `false`，可能导致新用户或缓存清除后的用户暂时无法看到 1M 选项

3. **订阅类型检测延迟**: `isClaudeAISubscriber()` 依赖 OAuth 令牌信息，在令牌刷新或配置加载期间可能出现误判

### 边界情况

| 场景 | 行为 |
|-----|------|
| 用户刚完成订阅但缓存未更新 | 暂时无法使用 1M，需等待 API 调用更新缓存 |
| 额度耗尽 (`out_of_credits`) | 视为已启用（返回 true），但 API 调用会因配额不足被拒绝 |
| 非订阅者使用 3P 提供商 | 直接允许，但 3P 提供商可能本身不支持 1M |
| 全局禁用开启 | 所有检查返回 false，无论订阅状态 |

### 改进建议

1. **主动刷新机制**: 在 `/model` 命令或模型选择器打开时，主动触发配额检查以刷新缓存

2. **缓存 TTL**: 为 `cachedExtraUsageDisabledReason` 添加时间戳，超过一定时间自动重新获取

3. **用户提示优化**: 当因 `out_of_credits` 而无法使用时，向用户展示清晰的充值引导

4. **测试覆盖**: 增加单元测试覆盖各种 `OverageDisabledReason` 组合场景
