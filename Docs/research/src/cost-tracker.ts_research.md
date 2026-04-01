# src/cost-tracker.ts 研究文档

## 场景与职责

`src/cost-tracker.ts` 是 Claude Code 的成本跟踪与计费核心模块，负责：

1. **成本计算与累计**：基于模型使用统计计算 USD 成本并累加
2. **会话成本持久化**：保存和恢复会话成本状态
3. **成本格式化显示**：生成用户可见的成本摘要
4. **模型使用统计**：按模型聚合输入/输出/缓存令牌使用量
5. **Advisor 成本跟踪**：支持 Advisor 工具调用的成本计算

该模块是商业计费的核心，直接影响用户可见的成本展示和内部成本分析。

## 功能点目的

### 1. 成本状态管理

**目的**：管理会话期间的成本累计和持久化。

**核心状态**：
```typescript
type StoredCostState = {
  totalCostUSD: number
  totalAPIDuration: number
  totalAPIDurationWithoutRetries: number
  totalToolDuration: number
  totalLinesAdded: number
  totalLinesRemoved: number
  lastDuration: number | undefined
  modelUsage: { [modelName: string]: ModelUsage } | undefined
}
```

**持久化流程**：
```
saveCurrentSessionCosts()
├── getTotalCostUSD() → 当前总成本
├── getTotalAPIDuration() → API 调用总耗时
├── getTotalAPIDurationWithoutRetries() → 不含重试的 API 耗时
├── getTotalToolDuration() → 工具执行总耗时
├── getTotalDuration() → 会话总耗时
├── getTotalLinesAdded/Removed() → 代码变更行数
├── getTotalInput/Output/CacheTokens() → 令牌使用量
├── getTotalWebSearchRequests() → 网页搜索请求数
├── fpsMetrics → 帧率指标
├── getModelUsage() → 各模型使用详情
└── saveCurrentProjectConfig() → 写入项目配置
```

### 2. 会话成本恢复

**目的**：在恢复会话时还原之前的成本状态。

**恢复逻辑**：
```typescript
export function restoreCostStateForSession(sessionId: string): boolean {
  const data = getStoredSessionCosts(sessionId)
  if (!data) return false
  setCostStateForRestore(data)  // 写入 bootstrap/state.ts
  return true
}
```

**匹配条件**：`projectConfig.lastSessionId === sessionId`

### 3. 成本计算

**目的**：将 API 使用统计转换为 USD 成本。

**计算流程**：
```typescript
export function addToTotalSessionCost(cost: number, usage: Usage, model: string): number {
  // 1. 更新模型使用统计
  const modelUsage = addToTotalModelUsage(cost, usage, model)
  
  // 2. 累加到总成本状态
  addToTotalCostState(cost, modelUsage, model)
  
  // 3. 更新 OpenTelemetry 计数器
  getCostCounter()?.add(cost, attrs)
  getTokenCounter()?.add(usage.input_tokens, { ...attrs, type: 'input' })
  // ... 其他令牌类型
  
  // 4. 处理 Advisor 使用（递归调用）
  for (const advisorUsage of getAdvisorUsage(usage)) {
    const advisorCost = calculateUSDCost(advisorUsage.model, advisorUsage)
    totalCost += addToTotalSessionCost(advisorCost, advisorUsage, advisorUsage.model)
  }
  
  return totalCost
}
```

### 4. 成本格式化

**目的**：生成用户友好的成本显示文本。

**格式化规则**：
```typescript
function formatCost(cost: number, maxDecimalPlaces: number = 4): string {
  return `$${cost > 0.5 ? round(cost, 100).toFixed(2) : cost.toFixed(maxDecimalPlaces)}`
}
```

**显示内容**：
- 总成本（高精度小数或两位小数）
- API 总耗时
- 会话总耗时（wall time）
- 代码变更统计（添加/删除行数）
- 各模型详细使用统计

### 5. 模型使用聚合

**目的**：按模型短名称聚合使用统计。

**聚合逻辑**：
```typescript
const usageByShortName: { [shortName: string]: ModelUsage } = {}
for (const [model, usage] of Object.entries(modelUsageMap)) {
  const shortName = getCanonicalName(model)  // 规范化模型名称
  if (!usageByShortName[shortName]) {
    usageByShortName[shortName] = { /* 初始化为零 */ }
  }
  // 累加各项统计
  usageByShortName[shortName].inputTokens += usage.inputTokens
  // ... 其他字段
}
```

## 具体技术实现

### 成本计算细节

```typescript
function tokensToUSDCost(modelCosts: ModelCosts, usage: Usage): number {
  return (
    (usage.input_tokens / 1_000_000) * modelCosts.inputTokens +
    (usage.output_tokens / 1_000_000) * modelCosts.outputTokens +
    ((usage.cache_read_input_tokens ?? 0) / 1_000_000) * modelCosts.promptCacheReadTokens +
    ((usage.cache_creation_input_tokens ?? 0) / 1_000_000) * modelCosts.promptCacheWriteTokens +
    (usage.server_tool_use?.web_search_requests ?? 0) * modelCosts.webSearchRequests
  )
}
```

**定价参数**（来自 `src/utils/modelCost.ts`）：
- Sonnet 模型：$3/Mtok 输入，$15/Mtok 输出
- Opus 4/4.1：$15/Mtok 输入，$75/Mtok 输出
- Opus 4.5：$5/Mtok 输入，$25/Mtok 输出
- Haiku 3.5：$0.8/Mtok 输入，$4/Mtok 输出
- 缓存读取：$0.3/Mtok（Sonnet）
- 缓存写入：$3.75/Mtok（Sonnet）

### Advisor 成本处理

```typescript
// 从 usage 中提取 advisor 使用统计
for (const advisorUsage of getAdvisorUsage(usage)) {
  const advisorCost = calculateUSDCost(advisorUsage.model, advisorUsage)
  
  // 记录 analytics 事件
  logEvent('tengu_advisor_tool_token_usage', {
    advisor_model: advisorUsage.model,
    input_tokens: advisorUsage.input_tokens,
    // ...
  })
  
  // 递归累加（支持嵌套 advisor）
  totalCost += addToTotalSessionCost(advisorCost, advisorUsage, advisorUsage.model)
}
```

### Fast Mode 处理

```typescript
const attrs = isFastModeEnabled() && usage.speed === 'fast'
  ? { model, speed: 'fast' }
  : { model }

// Opus 4.6 Fast Mode 使用不同定价
if (shortName === firstPartyNameToCanonical(CLAUDE_OPUS_4_6_CONFIG.firstParty)) {
  const isFastMode = usage.speed === 'fast'
  return getOpus46CostTier(isFastMode)  // $30/$150 per Mtok
}
```

## 关键代码路径与文件引用

### 核心依赖

| 文件 | 用途 |
|------|------|
| `src/bootstrap/state.ts` | 成本状态读写、计数器获取 |
| `src/utils/modelCost.ts` | `calculateUSDCost`, `getModelCosts` |
| `src/utils/context.ts` | `getContextWindowForModel` |
| `src/utils/config.ts` | `getCurrentProjectConfig`, `saveCurrentProjectConfig` |
| `src/utils/format.ts` | `formatDuration`, `formatNumber` |
| `src/utils/fastMode.ts` | `isFastModeEnabled` |
| `src/utils/fpsTracker.ts` | `FpsMetrics` 类型 |
| `src/utils/advisor.ts` | `getAdvisorUsage` |
| `src/services/analytics/index.ts` | `logEvent` |

### 调用关系

```
API 响应处理
    └── addToTotalSessionCost(cost, usage, model)
        ├── addToTotalModelUsage() → 更新模型统计
        ├── addToTotalCostState() → 写入 state.ts
        ├── 更新 OpenTelemetry 计数器
        └── 递归处理 Advisor 使用

会话恢复
    └── restoreCostStateForSession(sessionId)
        ├── getStoredSessionCosts() → 从 config 读取
        └── setCostStateForRestore() → 写入 state.ts

成本显示 (/cost 命令)
    └── formatTotalCost()
        ├── formatCost() → 格式化金额
        └── formatModelUsage() → 格式化各模型统计

会话切换/退出
    └── saveCurrentSessionCosts(fpsMetrics)
        └── saveCurrentProjectConfig() → 持久化
```

## 依赖与外部交互

### OpenTelemetry 集成

```typescript
// 成本计数器
getCostCounter()?.add(cost, attrs)

// 令牌计数器（按类型）
getTokenCounter()?.add(usage.input_tokens, { ...attrs, type: 'input' })
getTokenCounter()?.add(usage.output_tokens, { ...attrs, type: 'output' })
getTokenCounter()?.add(usage.cache_read_input_tokens ?? 0, { ...attrs, type: 'cacheRead' })
getTokenCounter()?.add(usage.cache_creation_input_tokens ?? 0, { ...attrs, type: 'cacheCreation' })
```

### Analytics 事件

```typescript
logEvent('tengu_advisor_tool_token_usage', {
  advisor_model: advisorUsage.model,
  input_tokens: advisorUsage.input_tokens,
  output_tokens: advisorUsage.output_tokens,
  cache_read_input_tokens: advisorUsage.cache_read_input_tokens ?? 0,
  cache_creation_input_tokens: advisorUsage.cache_creation_input_tokens ?? 0,
  cost_usd_micros: Math.round(advisorCost * 1_000_000),
})
```

### 项目配置持久化

```typescript
saveCurrentProjectConfig(current => ({
  ...current,
  lastCost: getTotalCostUSD(),
  lastAPIDuration: getTotalAPIDuration(),
  lastModelUsage: Object.fromEntries(
    Object.entries(getModelUsage()).map(([model, usage]) => [
      model,
      {
        inputTokens: usage.inputTokens,
        outputTokens: usage.outputTokens,
        // ... 其他字段
      },
    ]),
  ),
  lastSessionId: getSessionId(),
}))
```

## 风险、边界与改进建议

### 风险点

1. **精度损失**
   - 成本计算涉及浮点数运算，累计可能产生精度误差
   - 使用 `Math.round(advisorCost * 1_000_000)` 转换为微美元时可能丢失精度

2. **递归深度**
   - Advisor 成本处理使用递归，理论上可能产生栈溢出
   - 实际场景中 Advisor 嵌套层级通常很浅

3. **状态同步**
   - 成本状态分散在 `bootstrap/state.ts` 和项目配置中
   - 会话恢复时需要确保两者一致性

4. **未知模型成本**
   - 新模型可能无定价信息，使用默认模型定价
   - `hasUnknownModelCost` 标志用于提示用户成本可能不准确

### 边界情况

1. **零使用场景**：所有统计为零时，格式化显示默认值
2. **多模型会话**：按短名称聚合，不同版本同系列模型合并统计
3. **会话 ID 不匹配**：`getStoredSessionCosts` 返回 undefined，成本从零开始
4. **Fast Mode 切换**：Opus 4.6 支持动态定价切换，按每次调用的 `speed` 字段计费
5. **Advisor 零使用**：`getAdvisorUsage` 返回空数组，无递归开销

### 改进建议

1. **精度改进**
   - 使用整数微美元进行内部计算，避免浮点误差
   - 仅在显示时转换为美元

2. **性能优化**
   - `formatModelUsage` 每次调用都重新聚合，可考虑缓存
   - 大型会话的模型使用统计可能很多，需要上限控制

3. **可观测性**
   - 添加成本异常检测（如单次调用成本突增）
   - 提供成本预测功能（基于当前使用趋势）

4. **测试覆盖**
   - 添加多模型成本累计的单元测试
   - 测试 Advisor 递归成本计算
   - 测试 Fast Mode 定价切换

5. **用户体验**
   - 成本超过阈值时添加警告
   - 提供按时间段的成本分析
   - 支持导出详细成本报告
