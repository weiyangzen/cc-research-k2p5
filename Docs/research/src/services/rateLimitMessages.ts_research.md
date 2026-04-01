# rateLimitMessages.ts 深度研究文档

## 场景与职责

`rateLimitMessages.ts` 是 Claude Code CLI 的**速率限制消息生成中心**，负责根据配额状态生成用户友好的限流提示消息。该模块是限流系统的"呈现层"，将技术性的配额状态转换为用户可理解的文本提示。

### 核心场景

1. **限流错误提示**：配额耗尽时显示清晰的错误消息
2. **早期预警提示**：配额即将耗尽时显示警告
3. **超额使用通知**：切换到超额使用模式时通知用户
4. **升级引导**：提示用户如何升级或获取更多配额

### 职责边界

- 仅生成消息文本，不处理 UI 渲染
- 不决定何时显示消息（由调用方决定）
- 不处理配额状态的计算或更新
- 支持多订阅类型的差异化消息

---

## 功能点目的

### 1. 统一消息前缀

**目的**：便于 UI 组件识别限流相关消息。

```typescript
export const RATE_LIMIT_ERROR_PREFIXES = [
  "You've hit your",           // 已达限制
  "You've used",               // 已使用百分比
  "You're now using extra usage", // 正在使用超额
  "You're close to",           // 接近限制
  "You're out of extra usage", // 超额耗尽
] as const
```

### 2. 消息生成主入口

**`getRateLimitMessage`**：根据配额状态生成适当的消息

**决策流程**：
```
getRateLimitMessage(limits, model)
    ├── 是否正在使用超额？
    │     ├── 超额警告 → 返回警告消息
    │     └── 否则 → 返回 null
    ├── 状态为 rejected？
    │     └── 返回错误消息
    ├── 状态为 allowed_warning？
    │     ├── 使用率 < 70%？→ 返回 null（过滤误报）
    │     ├── Team/Enterprise 用户且超额已启用？→ 返回 null
    │     └── 返回早期预警消息
    └── 返回 null
```

### 3. 差异化消息策略

**订阅类型感知**：
- **Consumer（Pro/Max）**：提示 `/upgrade` 升级
- **Team/Enterprise**：提示 `/extra-usage` 申请超额
- **无超额权限**：不显示升级提示

**模型特定消息**：
- Opus 限制：显示 "Opus limit"
- Sonnet 限制：根据订阅类型显示 "Sonnet limit" 或 "weekly limit"

### 4. 时间格式化

**重置时间显示**：
- 使用 `formatResetTime()` 格式化时间
- 显示相对时间（如 "in 2 hours"）
- 支持完整和简短格式

---

## 具体技术实现

### 关键流程

#### 错误消息生成

```
getLimitReachedText(limits, model)
    ├── 订阅和超额都已耗尽？
    │     ├── 计算最早重置时间
    │     ├── 超额禁用原因 = out_of_credits？
    │     │     └── "You're out of extra usage"
    │     └── 否则 → "You've hit your limit"
    ├── Opus 限制？
    │     └── "You've hit your Opus limit"
    ├── Sonnet 限制？
    │     └── 根据订阅类型显示
    ├── 周限制？
    │     └── "You've hit your weekly limit"
    ├── 会话限制？
    │     └── "You've hit your session limit"
    └── 默认 → "You've hit your usage limit"
```

#### 早期预警消息生成

```
getEarlyWarningText(limits)
    ├── 根据 rateLimitType 确定限制名称
    │     ├── seven_day → "weekly limit"
    │     ├── five_hour → "session limit"
    │     ├── seven_day_opus → "Opus limit"
    │     ├── seven_day_sonnet → "Sonnet limit"
    │     └── overage → "extra usage"
    ├── 计算使用率百分比
    ├── 格式化重置时间
    ├── 获取升级提示文本 (getWarningUpsellText)
    └── 组合消息："You've used X% of your Y · resets Z · [升级提示]"
```

#### 升级提示生成

```
getWarningUpsellText(rateLimitType)
    ├── 会话限制 (five_hour)
    │     ├── Team/Enterprise + 无超额 + 允许超额配置？
    │     │     └── "/extra-usage to request more"
    │     └── Pro/Max？
    │           └── "/upgrade to keep using Claude Code"
    ├── 超额警告 (overage)
    │     └── Team/Enterprise + 无超额 + 允许超额配置？
    │           └── "/extra-usage to request more"
    └── 默认 → null
```

### 数据结构

```typescript
export type RateLimitMessage = {
  message: string
  severity: 'error' | 'warning'
}

// 消息生成函数签名
export function getRateLimitMessage(
  limits: ClaudeAILimits,
  model: string,
): RateLimitMessage | null

export function getRateLimitErrorMessage(
  limits: ClaudeAILimits,
  model: string,
): string | null

export function getRateLimitWarning(
  limits: ClaudeAILimits,
  model: string,
): string | null

export function getUsingOverageText(limits: ClaudeAILimits): string
```

### 内部员工增强

```typescript
function formatLimitReachedText(limit: string, resetMessage: string, _model: string): string {
  if (process.env.USER_TYPE === 'ant') {
    return `You've hit your ${limit}${resetMessage}. If you have feedback about this limit, post in #briarpatch-cc. You can reset your limits with /reset-limits`
  }
  return `You've hit your ${limit}${resetMessage}`
}
```

---

## 关键代码路径与文件引用

### 核心文件

| 文件路径 | 职责 |
|----------|------|
| `src/services/rateLimitMessages.ts` | 限流消息生成 |
| `src/services/claudeAiLimits.ts` | 配额状态类型定义 |

### 调用方文件

| 文件路径 | 用途 |
|----------|------|
| `src/services/claudeAiLimits.ts` | 重新导出消息函数 |
| `src/services/api/errors.ts` | 处理 API 错误时获取错误消息 |
| `src/components/Settings/Usage.tsx` | 设置页面显示使用信息 |
| `src/components/messages/AssistantTextMessage.tsx` | 渲染限流消息 |

### 依赖文件

| 文件路径 | 用途 |
|----------|------|
| `src/utils/auth.ts` | `getSubscriptionType`, `getOauthAccountInfo`, `isOverageProvisioningAllowed` |
| `src/utils/billing.ts` | `hasClaudeAiBillingAccess` |
| `src/utils/format.ts` | `formatResetTime` |
| `src/services/claudeAiLimits.ts` | `ClaudeAILimits` 类型 |

### 调用链

```
配额状态变更
    ↓
claudeAiLimits.ts: emitStatusChange()
    ↓
UI 组件获取新状态
    ↓
getRateLimitMessage(limits, model)
    ├── getLimitReachedText() [如 rejected]
    │     └── formatLimitReachedText()
    ├── getEarlyWarningText() [如 allowed_warning]
    │     └── getWarningUpsellText()
    └── getUsingOverageText() [如使用超额]
    ↓
返回 RateLimitMessage 或 null
    ↓
UI 组件渲染消息
```

---

## 依赖与外部交互

### 内部依赖

```typescript
import {
  getOauthAccountInfo,
  getSubscriptionType,
  isOverageProvisioningAllowed,
} from '../utils/auth.js'
import { hasClaudeAiBillingAccess } from '../utils/billing.js'
import { formatResetTime } from '../utils/format.js'
import type { ClaudeAILimits } from './claudeAiLimits.js'
```

### 订阅类型影响

| 订阅类型 | 会话限制提示 | 周限制提示 |
|----------|--------------|------------|
| `pro` | `/upgrade` | 无提示 |
| `max` | `/upgrade` | 无提示 |
| `team` | `/extra-usage`（如未启用） | 无提示 |
| `enterprise` | `/extra-usage`（如未启用） | 无提示 |

### 使用率阈值

```typescript
const WARNING_THRESHOLD = 0.7  // 70%
```

**用途**：过滤 API 可能发送的误报早期预警（如周重置后的低使用率警告）。

---

## 风险、边界与改进建议

### 已知风险

1. **消息重复**
   - 相同配额状态可能多次生成相同消息
   - 由调用方负责去重

2. **翻译缺失**
   - 当前所有消息为英文
   - 非英语用户可能理解困难

3. **订阅类型检测延迟**
   - 依赖 `getSubscriptionType()` 等函数
   - 如用户信息未加载完成，可能显示错误提示

4. **时间格式化依赖**
   - 依赖 `formatResetTime()` 的实现
   - 时区处理可能不符合用户预期

### 边界情况

| 场景 | 行为 |
|------|------|
| 使用率低于 70% 的警告 | 返回 `null`，不显示警告 |
| Team/Enterprise 已启用超额 | 不显示会话限制警告（无缝切换） |
| 无重置时间信息 | 消息中省略重置时间部分 |
| 内部员工 | 显示额外的反馈渠道和 `/reset-limits` 提示 |
| 未知的 rateLimitType | 使用默认 "usage limit" |

### 改进建议

1. **国际化支持**
   - 添加多语言消息支持
   - 根据用户设置选择语言

2. **消息模板化**
   - 使用模板引擎生成消息
   - 支持用户自定义消息格式

3. **更智能的提示**
   - 基于历史使用模式预测配额耗尽时间
   - 提前更长时间警告高使用率用户

4. **A/B 测试支持**
   - 支持不同消息变体的测试
   - 分析哪种提示更有效

5. **富文本支持**
   - 支持 Markdown 格式
   - 添加链接到帮助文档

6. **上下文感知**
   - 根据当前任务类型调整消息
   - 如正在执行关键操作，提供更紧急的提示

7. **消息历史**
   - 记录已显示的消息
   - 避免重复显示相同内容

### 测试要点

- 各种配额状态下的消息生成
- 不同订阅类型的差异化消息
- 使用率阈值边界（69% vs 70%）
- 时间格式化（有无重置时间）
- 内部员工消息增强
- 超额使用场景
- 消息前缀匹配正确性

### 分析指标

建议添加以下分析事件：
- 限流消息显示次数
- 用户点击升级/超额申请的比例
- 不同消息类型的效果对比
