# cost.ts 研究文档

## 场景与职责

`cost.ts` 是 `/cost` 命令的实际实现模块，负责向用户展示当前 Claude Code 会话的成本和时长信息。该模块采用懒加载（lazy-load）设计，由 `index.ts` 中的 `load()` 函数动态导入，以减少启动时间。

核心职责：
1. **成本信息展示**：调用 `formatTotalCost()` 格式化并显示当前会话的总成本、API 耗时、代码变更统计等
2. **订阅者状态感知**：根据用户是否为 Claude.ai 订阅者（Claude.ai subscriber）调整显示内容
3. **超额使用提示**：检测用户是否正在使用超额额度（overage），并显示相应提示
4. **内部人员调试**：为 Ant 内部人员（`USER_TYPE=ant`）提供额外的成本明细

## 功能点目的

### 1. 订阅者与非订阅者差异化显示

| 用户类型 | 显示行为 |
|---------|---------|
| Claude.ai 订阅者 | 显示订阅状态提示，隐藏具体成本数字（保护用户体验） |
| 非订阅者/API 用户 | 直接显示 `formatTotalCost()` 返回的完整成本信息 |
| Ant 内部人员 | 在订阅者基础上额外显示成本明细（调试用） |

### 2. 超额使用状态提示

当 `currentLimits.isUsingOverage` 为 `true` 时，提示用户正在使用超额额度（overages）来驱动 Claude Code 使用，并说明系统会在订阅额度重置时自动切换回来。

### 3. 本地命令调用接口

实现 `LocalCommandCall` 类型接口，返回 `LocalCommandResult` 对象（`{ type: 'text', value: string }`），符合 Claude Code 的命令执行框架规范。

## 具体技术实现

### 关键流程

```
用户执行 /cost 命令
    ↓
index.ts 中的 load() 动态导入 cost.ts
    ↓
执行 call() 函数
    ↓
检查 isClaudeAISubscriber()
    ├─ 是订阅者 → 构建订阅状态提示消息
    │   ├─ 检查 currentLimits.isUsingOverage
    │   │   ├─ true  → "使用超额额度..."
    │   │   └─ false → "使用订阅额度..."
    │   └─ USER_TYPE === 'ant' ? 追加成本明细
    └─ 非订阅者 → 直接返回 formatTotalCost()
    ↓
返回 LocalCommandResult
```

### 数据结构

**LocalCommandResult**（来自 `src/types/command.ts`）：
```typescript
type LocalCommandResult =
  | { type: 'text'; value: string }
  | { type: 'compact'; compactionResult: CompactionResult; displayText?: string }
  | { type: 'skip' }
```

**ClaudeAILimits**（来自 `src/services/claudeAiLimits.ts`）：
```typescript
type ClaudeAILimits = {
  status: 'allowed' | 'allowed_warning' | 'rejected'
  unifiedRateLimitFallbackAvailable: boolean
  resetsAt?: number
  rateLimitType?: RateLimitType
  utilization?: number
  overageStatus?: QuotaStatus
  overageResetsAt?: number
  overageDisabledReason?: OverageDisabledReason
  isUsingOverage?: boolean
  surpassedThreshold?: number
}
```

### 依赖导入说明

| 导入 | 来源 | 用途 |
|-----|------|------|
| `formatTotalCost` | `../../cost-tracker.js` | 格式化成本信息为可读字符串 |
| `currentLimits` | `../../services/claudeAiLimits.js` | 获取当前 Claude.ai 限额状态 |
| `LocalCommandCall` | `../../types/command.js` | 类型定义 |
| `isClaudeAISubscriber` | `../../utils/auth.js` | 检查是否为 Claude.ai 订阅者 |

## 关键代码路径与文件引用

### 本文件关键代码

**文件**: `src/commands/cost/cost.ts` (24 行)

```typescript
// 行 6-24: 主调用函数
export const call: LocalCommandCall = async () => {
  if (isClaudeAISubscriber()) {
    // 订阅者逻辑：显示状态提示，Ant 内部人员额外显示成本
    let value: string
    if (currentLimits.isUsingOverage) {
      value = 'You are currently using your overages...'
    } else {
      value = 'You are currently using your subscription...'
    }
    if (process.env.USER_TYPE === 'ant') {
      value += `\n\n[ANT-ONLY] Showing cost anyway:\n ${formatTotalCost()}`
    }
    return { type: 'text', value }
  }
  // 非订阅者：直接显示成本
  return { type: 'text', value: formatTotalCost() }
}
```

### 上游调用路径

```
src/commands/cost/index.ts (load() 动态导入)
    ↓
src/commands.ts (cost 命令注册到 COMMANDS 列表)
    ↓
src/Tool.tsx 或命令调度系统
    ↓
用户输入 /cost
```

### 下游依赖路径

```
cost.ts
    ├─→ src/cost-tracker.ts
    │       ├─→ src/bootstrap/state.js (成本状态管理)
    │       ├─→ src/utils/format.js (时长/数字格式化)
    │       └─→ src/utils/model/model.js (模型名称规范化)
    ├─→ src/services/claudeAiLimits.ts
    │       ├─→ API 响应头解析 (anthropic-ratelimit-* headers)
    │       └─→ 超额使用状态计算
    └─→ src/utils/auth.ts
            └─→ OAuth token 作用域检查
```

## 依赖与外部交互

### 运行时依赖

| 模块 | 路径 | 说明 |
|-----|------|------|
| cost-tracker | `src/cost-tracker.ts` | 成本追踪核心，提供 `formatTotalCost()` |
| claudeAiLimits | `src/services/claudeAiLimits.ts` | 限额状态服务，导出 `currentLimits` |
| command types | `src/types/command.ts` | 类型定义 |
| auth utils | `src/utils/auth.ts` | 认证工具，提供 `isClaudeAISubscriber()` |

### 环境变量依赖

| 变量 | 用途 |
|-----|------|
| `USER_TYPE` | 当值为 `'ant'` 时，为内部人员显示额外成本信息 |

### 与 cost-tracker 的交互

`formatTotalCost()` 返回的字符串包含以下信息（参见 `src/cost-tracker.ts` 行 228-244）：
- 总成本（美元）
- API 总耗时
- 墙上时钟总耗时
- 代码变更统计（添加/删除行数）
- 各模型的使用详情（输入/输出/缓存 token 数）

### 与 claudeAiLimits 的交互

`currentLimits.isUsingOverage` 表示用户是否正在使用超额额度。该状态由 API 响应头计算得出：
- 当标准限额状态为 `rejected` 且超额限额状态为 `allowed` 或 `allowed_warning` 时，`isUsingOverage = true`

## 风险、边界与改进建议

### 潜在风险

1. **信息泄露风险（已缓解）**
   - 对于 Claude.ai 订阅者，成本数字被隐藏以避免焦虑
   - Ant 内部人员的成本显示通过 `USER_TYPE` 环境变量控制，不会泄露给普通用户

2. **依赖模块加载失败**
   - 由于采用动态导入，如果 `cost-tracker` 或 `claudeAiLimits` 模块加载失败，命令将不可用
   - 建议：添加错误边界处理，返回友好的错误消息

3. **状态同步延迟**
   - `currentLimits` 是全局可变状态，可能存在短暂的同步延迟
   - 超额使用状态可能滞后于实际 API 响应

### 边界情况

| 场景 | 行为 |
|-----|------|
| 非订阅者无 API Key | `formatTotalCost()` 返回零值成本 |
| 刚启动无使用记录 | 显示全零统计 |
| `currentLimits` 未初始化 | `isUsingOverage` 默认为 `false` |
| `USER_TYPE` 未设置 | 不显示 Ant 专用信息 |

### 改进建议

1. **错误处理增强**
   ```typescript
   // 建议添加 try-catch 包装
   export const call: LocalCommandCall = async () => {
     try {
       // 现有逻辑
     } catch (error) {
       return { 
         type: 'text', 
         value: 'Failed to retrieve cost information. Please try again.' 
       }
     }
   }
   ```

2. **缓存优化**
   - `formatTotalCost()` 每次调用都重新计算所有统计信息
   - 对于高频调用场景，可考虑添加短期缓存

3. **国际化支持**
   - 当前提示消息为硬编码英文
   - 建议：使用 i18n 框架支持多语言

4. **测试覆盖**
   - 未发现针对 `cost.ts` 的单元测试
   - 建议添加测试覆盖：
     - 订阅者/非订阅者分支
     - 超额使用状态检测
     - Ant 内部人员显示逻辑

5. **类型安全**
   - `currentLimits` 使用导出变量而非函数，可能存在类型收窄问题
   - 建议：使用 getter 函数封装访问
