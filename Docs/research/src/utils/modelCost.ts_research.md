# modelCost.ts 深度研究文档

## 场景与职责

`modelCost.ts` 是 Claude Code 中负责**模型成本计算与定价管理**的核心工具模块。它定义了不同 Claude 模型的定价策略，并提供 API 调用成本的计算、格式化和查询功能。

### 核心职责
1. **定价策略定义**：维护各 Claude 模型的输入/输出/缓存定价
2. **成本计算**：根据 token 使用量计算 USD 成本
3. **定价格式化**：生成用户友好的定价显示字符串
4. **未知模型处理**：处理未定义模型的成本回退逻辑

### 使用场景
- API 调用成本追踪与计费
- 用户界面显示模型定价信息
- 成本分析与优化决策
- 未知模型成本的容错处理

---

## 功能点目的

### 1. 定价层级定义

定义了多个标准化的定价层级，便于新模型快速接入：

| 定价层级 | 输入 ($/Mtok) | 输出 ($/Mtok) | 适用模型 |
|---------|--------------|--------------|---------|
| `COST_TIER_3_15` | $3 | $15 | Sonnet 系列 (3.5, 3.7, 4.x) |
| `COST_TIER_15_75` | $15 | $75 | Opus 4, Opus 4.1 |
| `COST_TIER_5_25` | $5 | $25 | Opus 4.5, Opus 4.6 (标准模式) |
| `COST_TIER_30_150` | $30 | $150 | Opus 4.6 (Fast 模式) |
| `COST_HAIKU_35` | $0.8 | $4 | Haiku 3.5 |
| `COST_HAIKU_45` | $1 | $5 | Haiku 4.5 |

### 2. 缓存定价

每个定价层级都包含缓存读写定价：
- **缓存写入**：通常为输入价格的 1.25 倍
- **缓存读取**：通常为输入价格的 0.1 倍

### 3. Web 搜索定价

固定为 $0.01/请求（$10/1000 请求）

### 4. Fast 模式动态定价

Opus 4.6 支持 Fast 模式，根据 `usage.speed` 字段动态切换定价层级：
- `speed === 'fast'` → `COST_TIER_30_150`
- 否则 → `COST_TIER_5_25`

---

## 具体技术实现

### 数据结构

```typescript
// 成本结构定义
export type ModelCosts = {
  inputTokens: number           // 每百万输入 token 价格
  outputTokens: number          // 每百万输出 token 价格
  promptCacheWriteTokens: number // 缓存写入价格
  promptCacheReadTokens: number  // 缓存读取价格
  webSearchRequests: number      // 搜索请求价格
}

// 模型成本映射表
export const MODEL_COSTS: Record<ModelShortName, ModelCosts>
```

### 核心算法

#### 1. Token 转 USD 成本计算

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

#### 2. 模型成本查找逻辑

```typescript
export function getModelCosts(model: string, usage: Usage): ModelCosts {
  const shortName = getCanonicalName(model)
  
  // Opus 4.6 Fast 模式特殊处理
  if (shortName === firstPartyNameToCanonical(CLAUDE_OPUS_4_6_CONFIG.firstParty)) {
    const isFastMode = usage.speed === 'fast'
    return getOpus46CostTier(isFastMode)
  }
  
  const costs = MODEL_COSTS[shortName]
  if (!costs) {
    trackUnknownModelCost(model, shortName)  // 追踪未知模型
    return MODEL_COSTS[getCanonicalName(getDefaultMainLoopModelSetting())] ?? 
           DEFAULT_UNKNOWN_MODEL_COST
  }
  return costs
}
```

#### 3. 定价字符串格式化

```typescript
export function formatModelPricing(costs: ModelCosts): string {
  return `${formatPrice(costs.inputTokens)}/${formatPrice(costs.outputTokens)} per Mtok`
}
// 输出示例: "$3/$15 per Mtok" 或 "$0.80/$4 per Mtok"
```

### 模型成本映射表构建

使用 `firstPartyNameToCanonical()` 将模型配置中的 `firstParty` 名称转换为规范名称作为键：

```typescript
export const MODEL_COSTS: Record<ModelShortName, ModelCosts> = {
  [firstPartyNameToCanonical(CLAUDE_3_5_HAIKU_CONFIG.firstParty)]: COST_HAIKU_35,
  [firstPartyNameToCanonical(CLAUDE_SONNET_4_6_CONFIG.firstParty)]: COST_TIER_3_15,
  // ... 其他模型
}
```

---

## 关键代码路径与文件引用

### 内部依赖

| 导入路径 | 用途 |
|---------|------|
| `@anthropic-ai/sdk/resources/beta/messages/messages.mjs` | `BetaUsage` 类型定义 |
| `src/services/analytics/index.js` | 事件日志记录 (`logEvent`) |
| `../bootstrap/state.js` | 设置未知模型成本标志 (`setHasUnknownModelCost`) |
| `./fastMode.js` | Fast 模式状态检查 (`isFastModeEnabled`) |
| `./model/configs.js` | 模型配置常量 |
| `./model/model.js` | 模型名称规范化函数 |

### 外部调用方

| 调用方文件 | 用途 |
|-----------|------|
| `src/services/vcr.ts` | 成本追踪 |
| `src/cost-tracker.ts` | 成本统计 |
| `src/services/api/claude.ts` | API 调用成本计算 |
| `src/services/analytics/datadog.ts` | 指标上报 |
| `src/commands/fast/fast.tsx` | Fast 模式相关成本 |
| `src/utils/model/model.ts` | 模型定价显示 |
| `src/utils/model/modelOptions.ts` | 模型选项成本 |
| `src/utils/permissions/permissions.ts` | 权限相关成本 |

---

## 依赖与外部交互

### 运行时依赖

1. **Anthropic SDK**：`BetaUsage` 类型定义 API 使用量结构
2. **Analytics 服务**：未知模型成本事件追踪
3. **Bootstrap State**：全局状态管理（未知模型标志）
4. **Fast Mode 模块**：Fast 模式启用状态检查

### 环境变量

| 变量名 | 影响 |
|-------|------|
| `CLAUDE_CODE_DISABLE_FAST_MODE` | 禁用 Fast 模式，影响 Opus 4.6 定价 |

### 配置依赖

- 模型配置 (`./model/configs.js`)：定义各模型的 `firstParty` 名称
- 模型工具函数 (`./model/model.js`)：名称规范化与默认模型获取

---

## 风险、边界与改进建议

### 已知风险

1. **未知模型回退逻辑**
   - 当遇到未定义的模型时，回退到默认模型成本或 `COST_TIER_5_25`
   - 可能导致成本估算不准确
   - 通过 `trackUnknownModelCost()` 进行监控

2. **Fast 模式定价复杂性**
   - Opus 4.6 的定价依赖于 `usage.speed` 字段
   - 如果 API 响应中该字段缺失，将使用标准定价

3. **硬编码定价**
   - 所有定价硬编码在源码中
   - 模型价格调整需要代码变更和重新部署

### 边界条件

| 场景 | 处理逻辑 |
|------|---------|
| 模型名称未找到 | 记录事件，回退到默认模型成本 |
| 使用量字段缺失 | 使用 `?? 0` 提供默认值 |
| 缓存 token 未定义 | 按 0 计算 |
| Web 搜索请求未定义 | 按 0 计算 |

### 改进建议

1. **动态定价获取**
   - 从远程 API 获取最新定价，减少硬编码
   - 本地缓存定价数据，支持离线使用

2. **更精确的未知模型检测**
   - 基于模型名称模式匹配推测定价层级
   - 添加更多模型变体支持

3. **成本预估功能**
   - 添加基于输入 token 数的成本预估接口
   - 支持批量查询成本计算

4. **定价变更通知**
   - 当检测到定价与本地缓存不一致时通知用户
   - 支持定价变更历史追踪

### 维护注意事项

1. **新模型启动检查清单**（代码中已有注释 `@[MODEL LAUNCH]`）：
   - 在 `MODEL_COSTS` 中添加新模型定价条目
   - 从 https://platform.claude.com/docs/en/about-claude/pricing 获取定价
   - 更新 `scripts/excluded-strings.txt` 避免泄露模型代号

2. **测试覆盖**：
   - 确保测试覆盖所有定价层级的计算
   - 验证未知模型回退逻辑
   - 测试 Fast 模式切换场景
