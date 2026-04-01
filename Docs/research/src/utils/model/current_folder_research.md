# 研究文档：src/utils/model 目录

> 研究范围：代码、脚本、配置、测试及必要实现上下文
> 执行器：kimi (k2p5)
> 研究日期：2026-04-01

---

## 1. 场景与职责

### 1.1 目录定位

`src/utils/model` 是 Claude Code CLI 的**模型管理核心模块**，负责处理所有与 AI 模型相关的配置、解析、验证、选择和成本计算。该模块是连接用户输入（模型别名、配置）与底层 API 调用的关键桥梁。

### 1.2 核心职责

| 职责域 | 说明 |
|--------|------|
| **模型配置管理** | 定义不同提供商（1P/Bedrock/Vertex/Foundry）的模型 ID 映射 |
| **模型别名解析** | 将用户友好的别名（如 `sonnet`, `opus[1m]`）解析为实际模型 ID |
| **模型选择逻辑** | 根据用户订阅类型、权限模式、环境变量等决定默认模型 |
| **模型验证** | 通过实际 API 调用验证模型可用性 |
| **成本计算** | 基于模型和 token 使用量计算 USD 成本 |
| **模型能力查询** | 从 API 获取模型能力（上下文窗口、最大输出 token 等） |
| **Bedrock 集成** | 处理 AWS Bedrock 特有的推理配置文件和区域前缀 |
| **模型弃用管理** | 跟踪已弃用模型的退役日期并显示警告 |
| **Agent 模型管理** | 处理子代理（subagent）的模型继承和选择逻辑 |

### 1.3 使用场景

1. **用户切换模型** (`/model` 命令) → 解析别名、验证模型、更新配置
2. **启动时模型初始化** → 确定默认模型、加载模型字符串、检查 1M 上下文权限
3. **API 调用前** → 获取实际模型 ID、应用 Bedrock 区域前缀、计算成本
4. **子代理创建** → 继承父代理模型或应用特定模型配置
5. **成本追踪** → 根据模型和 token 使用计算 USD 成本
6. **模型弃用警告** → 检查模型是否即将退役并提示用户

---

## 2. 功能点目的

### 2.1 模型配置定义 (`configs.ts`)

**目的**：集中定义所有支持的 Claude 模型在不同提供商处的模型 ID。

**关键配置**：
- 支持 11 个模型版本：haiku35/45, sonnet35/37/40/45/46, opus40/41/45/46
- 4 个提供商：firstParty, bedrock, vertex, foundry
- 每个模型有唯一的 firstParty ID 作为 canonical 标识

**设计决策**：
```typescript
// 使用 satisfies 确保类型安全同时保留字面量类型
export const CLAUDE_OPUS_4_6_CONFIG = {
  firstParty: 'claude-opus-4-6',
  bedrock: 'us.anthropic.claude-opus-4-6-v1',
  vertex: 'claude-opus-4-6',
  foundry: 'claude-opus-4-6',
} as const satisfies ModelConfig
```

### 2.2 模型字符串管理 (`modelStrings.ts`)

**目的**：运行时获取当前提供商的模型字符串，支持 Bedrock 推理配置文件的动态发现。

**关键流程**：
1. 非 Bedrock 提供商：直接使用内置配置
2. Bedrock 提供商：异步获取用户的推理配置文件列表，匹配最适合的模型 ID
3. 应用用户自定义的 `modelOverrides`（来自 settings.json）

**特殊处理**：
- 使用 `sequential` 包装器确保并发安全
- 支持 `resolveOverriddenModel` 将自定义 ID（如 Bedrock ARN）解析回 canonical ID

### 2.3 模型选择与解析 (`model.ts`)

**目的**：确定当前会话应使用的模型，处理复杂的优先级逻辑。

**选择优先级**（从高到低）：
1. 会话期间的模型覆盖 (`/model` 命令)
2. 启动时的 `--model` 标志
3. `ANTHROPIC_MODEL` 环境变量
4. 用户保存的设置
5. 内置默认值（基于订阅类型）

**默认模型策略**：
| 用户类型 | 默认模型 |
|----------|----------|
| Ant (内部) | 来自 flag 配置或 Opus 1M |
| Max / Team Premium | Opus 4.6 (可能带 [1m] 后缀) |
| Pro / Team Standard / Enterprise / PAYG | Sonnet 4.6 |

**别名解析** (`parseUserSpecifiedModel`)：
- 支持别名：`sonnet`, `opus`, `haiku`, `best`, `opusplan`, `[1m]` 后缀变体
- `opusplan` 特殊逻辑：plan 模式使用 Opus，其他模式使用 Sonnet
- 遗留模型重映射：Opus 4.0/4.1 → 4.6（firstParty 且启用重映射时）

### 2.4 模型别名系统 (`aliases.ts`)

**目的**：定义用户可使用的模型别名及其类型安全。

**别名列表**：
```typescript
export const MODEL_ALIASES = [
  'sonnet', 'opus', 'haiku', 'best',
  'sonnet[1m]', 'opus[1m]', 'opusplan'
] as const
```

**家族别名**：`sonnet`, `opus`, `haiku` 作为通配符，匹配该家族的任何版本。

### 2.5 模型验证 (`validateModel.ts`)

**目的**：在实际使用前验证模型是否可用。

**验证流程**：
1. 检查 `availableModels` 允许列表
2. 检查是否为已知别名
3. 检查缓存
4. 执行实际 API 调用（`sideQuery` 带 `max_tokens: 1`）
5. 处理各种错误类型（404 模型不存在、认证错误、网络错误）

**3P 回退建议**：当模型不可用时，建议回退到旧版本（如 Opus 4.6 → 4.1）

### 2.6 模型选项生成 (`modelOptions.ts`)

**目的**：为 `/model` 选择器生成可用的模型选项列表。

**分层选项策略**：
- **Ant 用户**：从 `tengu_ant_model_override` flag 配置动态生成
- **Max/Team Premium**：默认 Opus，可选 Sonnet/Haiku/1M 变体
- **Pro/Team Standard**：默认 Sonnet，可选 Opus/1M 变体
- **PAYG 1P**：默认 Sonnet，可选 1M/Opus/Haiku
- **PAYG 3P**：考虑自定义环境变量配置的模型

### 2.7 模型允许列表 (`modelAllowlist.ts`)

**目的**：根据 `settings.json` 中的 `availableModels` 限制可用模型。

**匹配层级**：
1. 直接匹配（完整模型 ID 或别名）
2. 家族别名匹配（如 `opus` 匹配所有 opus 模型）— 除非有更具体的条目
3. 版本前缀匹配（如 `opus-4-5` 匹配 `claude-opus-4-5-20251101`）

**特殊规则**：当允许列表同时包含家族别名和具体版本时，家族通配符被忽略，仅允许具体版本。

### 2.8 Bedrock 集成 (`bedrock.ts`)

**目的**：处理 AWS Bedrock 特有的模型 ID 格式和推理配置文件。

**关键功能**：
- **推理配置文件发现**：`getBedrockInferenceProfiles` 调用 AWS API 获取可用的系统定义推理配置文件
- **区域前缀处理**：支持 `us.`, `eu.`, `apac.`, `global.` 跨区域推理前缀
- **ARN 解析**：从完整 ARN 提取模型/配置文件 ID
- **区域继承**：子代理继承父代理的区域前缀，确保 IAM 权限一致性

**客户端创建**：
- `createBedrockClient`：用于管理 API（列出推理配置文件）
- `createBedrockRuntimeClient`：用于运行时推理调用
- 支持代理配置、跳过认证（用于测试）、AWS 凭证刷新

### 2.9 1M 上下文访问控制 (`check1mAccess.ts`)

**目的**：控制用户对 1M 上下文窗口模型的访问权限。

**访问规则**：
- 非订阅者（API/PAYG）：始终允许
- 订阅者：需要 `extraUsage` 启用（基于 `cachedExtraUsageDisabledReason`）
- 可通过 `CLAUDE_CODE_DISABLE_1M_CONTEXT` 环境变量全局禁用

### 2.10 模型能力查询 (`modelCapabilities.ts`)

**目的**：从 Anthropic API 获取模型的最新能力信息。

**流程**：
1. 仅对 Ant 用户且 firstParty 提供商启用
2. 调用 `anthropic.models.list()` 获取模型列表
3. 缓存到 `~/.claude/cache/model-capabilities.json`
4. 用于 `getContextWindowForModel` 获取准确的上下文窗口大小

### 2.11 模型弃用管理 (`deprecation.ts`)

**目的**：跟踪已弃用模型的退役日期并向用户显示警告。

**当前弃用模型**：
- Claude 3 Opus：2026-01-05 退役
- Claude 3.7 Sonnet：2026-02-19 (1P) / 2026-04-28 (Bedrock) 退役
- Claude 3.5 Haiku：2026-02-19 退役 (仅 1P)

### 2.12 Agent 模型管理 (`agent.ts`)

**目的**：处理子代理的模型选择和继承逻辑。

**关键逻辑**：
- `inherit`：继承父代理模型（默认）
- 工具指定模型：优先使用工具 frontmatter 中的 `model` 字段
- 区域前缀继承：Bedrock 子代理继承父代理的区域前缀
- 家族匹配优化：如果子代理别名与父模型家族匹配，直接使用父模型（避免版本降级）

### 2.13 3P 模型能力覆盖 (`modelSupportOverrides.ts`)

**目的**：允许 3P 用户通过环境变量覆盖模型的能力检测。

**环境变量**：
- `ANTHROPIC_DEFAULT_OPUS_MODEL_SUPPORTED_CAPABILITIES`
- `ANTHROPIC_DEFAULT_SONNET_MODEL_SUPPORTED_CAPABILITIES`
- `ANTHROPIC_DEFAULT_HAIKU_MODEL_SUPPORTED_CAPABILITIES`

**支持覆盖的能力**：`effort`, `max_effort`, `thinking`, `adaptive_thinking`, `interleaved_thinking`

### 2.14 上下文窗口升级检查 (`contextWindowUpgradeCheck.ts`)

**目的**：提示用户可升级到 1M 上下文窗口的模型。

**触发条件**：
- 当前模型为 `opus` 且用户有 Opus 1M 访问权限 → 提示 `opus[1m]`
- 当前模型为 `sonnet` 且用户有 Sonnet 1M 访问权限 → 提示 `sonnet[1m]`

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### ModelConfig (configs.ts)
```typescript
export type ModelConfig = Record<APIProvider, ModelName>
// 每个模型在各提供商处的完整 ID 映射
```

#### ModelStrings (modelStrings.ts)
```typescript
export type ModelStrings = Record<ModelKey, string>
// 运行时从 ModelConfig 提取的当前提供商模型字符串
```

#### ModelCapability (modelCapabilities.ts)
```typescript
type ModelCapability = {
  id: string
  max_input_tokens?: number
  max_tokens?: number
}
```

#### AntModel (antModels.ts)
```typescript
type AntModel = {
  alias: string
  model: string
  label: string
  description?: string
  defaultEffortValue?: number
  defaultEffortLevel?: EffortLevel
  contextWindow?: number
  defaultMaxTokens?: number
  upperMaxTokensLimit?: number
  alwaysOnThinking?: boolean
}
```

### 3.2 关键流程

#### 模型选择流程
```
getMainLoopModel()
  └─ getUserSpecifiedModelSetting()
     ├─ getMainLoopModelOverride() (会话覆盖)
     ├─ process.env.ANTHROPIC_MODEL
     └─ settings.model
  └─ parseUserSpecifiedModel(model)
     ├─ 处理 [1m] 后缀
     ├─ 解析别名 → 实际模型 ID
     ├─ 处理遗留模型重映射
     └─ Ant 内部模型解析
  └─ getDefaultMainLoopModel() (无用户指定时)
     └─ getDefaultMainLoopModelSetting()
        ├─ Ant: flag 配置或 Opus 1M
        ├─ Max/Team Premium: Opus (+ [1m] 如果启用)
        └─ 其他: Sonnet
```

#### Bedrock 模型字符串初始化流程
```
getModelStrings()
  └─ initModelStrings()
     ├─ 非 Bedrock: 使用内置配置
     └─ Bedrock: void updateBedrockModelStrings() (后台异步)
        └─ getBedrockInferenceProfiles()
           └─ AWS ListInferenceProfiles API
        └─ 匹配推理配置文件到模型
        └─ setModelStringsState()
```

#### 模型验证流程
```
validateModel(model)
  ├─ 检查 allowlist
  ├─ 检查已知别名
  ├─ 检查缓存
  └─ sideQuery({ model, max_tokens: 1 })
     └─ 实际 API 调用
  └─ handleValidationError()
     ├─ NotFoundError → 模型不存在
     ├─ AuthenticationError → 认证失败
     └─ 其他 API 错误
```

#### Agent 模型解析流程
```
getAgentModel(agentModel, parentModel, toolSpecifiedModel, permissionMode)
  ├─ 优先使用 CLAUDE_CODE_SUBAGENT_MODEL 环境变量
  ├─ 优先使用 toolSpecifiedModel
  │  └─ aliasMatchesParentTier() → 匹配则使用 parentModel
  ├─ agentModel === 'inherit'
  │  └─ getRuntimeMainLoopModel() (处理 opusplan 等)
  └─ 解析别名并应用 Bedrock 区域前缀
```

### 3.3 关键算法

#### 规范化名称提取 (`firstPartyNameToCanonical`)
```typescript
// 从完整模型 ID 提取短名称
// 例如: "claude-3-7-sonnet-20250219" → "claude-3-7-sonnet"
// 按特定顺序匹配（更具体的版本优先）
function firstPartyNameToCanonical(name: ModelName): ModelShortName {
  name = name.toLowerCase()
  // 顺序很重要：先检查 4-6，再检查 4
  if (name.includes('claude-opus-4-6')) return 'claude-opus-4-6'
  if (name.includes('claude-opus-4-5')) return 'claude-opus-4-5'
  if (name.includes('claude-opus-4')) return 'claude-opus-4'
  // ... 更多模式
}
```

#### 成本计算 (`calculateUSDCost`)
```typescript
// 基于 token 使用量和模型定价计算 USD 成本
function calculateUSDCost(resolvedModel: string, usage: Usage): number {
  const modelCosts = getModelCosts(resolvedModel, usage)
  return (
    (usage.input_tokens / 1_000_000) * modelCosts.inputTokens +
    (usage.output_tokens / 1_000_000) * modelCosts.outputTokens +
    (cache_read / 1_000_000) * modelCosts.promptCacheReadTokens +
    (cache_creation / 1_000_000) * modelCosts.promptCacheWriteTokens +
    (web_search_requests) * modelCosts.webSearchRequests
  )
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件清单

| 文件 | 行数 | 核心职责 |
|------|------|----------|
| `model.ts` | 618 | 模型选择、解析、渲染、别名处理 |
| `modelOptions.ts` | 540 | 模型选项生成、用户分层选项策略 |
| `configs.ts` | 118 | 模型配置定义、提供商映射 |
| `modelStrings.ts` | 166 | 运行时模型字符串获取、Bedrock 动态发现 |
| `bedrock.ts` | 265 | Bedrock 客户端、推理配置文件、区域前缀 |
| `modelAllowlist.ts` | 170 | 模型允许列表验证、分层匹配逻辑 |
| `validateModel.ts` | 159 | 模型验证、API 调用测试、错误处理 |
| `agent.ts` | 157 | 子代理模型选择、继承逻辑 |
| `modelCapabilities.ts` | 118 | 模型能力查询、缓存管理 |
| `modelCost.ts` (父目录) | 231 | 成本计算、定价配置 |
| `context.ts` (父目录) | 221 | 上下文窗口计算、1M 检测 |
| `aliases.ts` | 25 | 别名类型定义、家族别名 |
| `deprecation.ts` | 101 | 弃用模型跟踪、警告生成 |
| `check1mAccess.ts` | 72 | 1M 上下文访问控制 |
| `providers.ts` | 40 | 提供商检测、基础 URL 检查 |
| `antModels.ts` | 64 | Ant 内部模型配置 |
| `modelSupportOverrides.ts` | 50 | 3P 模型能力覆盖 |
| `contextWindowUpgradeCheck.ts` | 47 | 上下文窗口升级提示 |

### 4.2 关键导出函数

#### model.ts
- `getMainLoopModel()` - 获取当前主循环模型
- `getUserSpecifiedModelSetting()` - 获取用户指定的模型设置
- `parseUserSpecifiedModel()` - 解析用户输入的模型别名
- `getDefaultMainLoopModel()` / `getDefaultMainLoopModelSetting()` - 获取默认模型
- `getCanonicalName()` / `firstPartyNameToCanonical()` - 获取规范化模型名称
- `renderModelName()` / `renderModelSetting()` - 渲染模型显示名称
- `getRuntimeMainLoopModel()` - 根据运行时上下文获取模型
- `resolveSkillModelOverride()` - 解析技能模型覆盖
- `isOpus1mMergeEnabled()` - 检查 Opus 1M 合并是否启用
- `normalizeModelStringForAPI()` - 规范化模型字符串用于 API 调用

#### modelStrings.ts
- `getModelStrings()` - 获取当前模型字符串映射
- `ensureModelStringsInitialized()` - 确保模型字符串已初始化
- `resolveOverriddenModel()` - 解析被覆盖的模型 ID

#### providers.ts
- `getAPIProvider()` - 获取当前 API 提供商
- `isFirstPartyAnthropicBaseUrl()` - 检查是否为第一方 Anthropic URL

#### bedrock.ts
- `getBedrockInferenceProfiles()` - 获取 Bedrock 推理配置文件
- `createBedrockClient()` / `createBedrockRuntimeClient()` - 创建 Bedrock 客户端
- `getBedrockRegionPrefix()` / `applyBedrockRegionPrefix()` - 区域前缀处理
- `extractModelIdFromArn()` - 从 ARN 提取模型 ID

### 4.3 调用方关键路径

| 调用方 | 使用的模型功能 | 用途 |
|--------|---------------|------|
| `QueryEngine.ts` | `getMainLoopModel`, `parseUserSpecifiedModel` | 主查询循环模型选择 |
| `services/api/claude.ts` | `getDefaultOpusModel`, `getDefaultSonnetModel`, `getSmallFastModel` | API 调用模型选择 |
| `commands/model/model.tsx` | `MODEL_ALIASES`, `validateModel`, `isModelAllowed` | `/model` 命令实现 |
| `components/ModelPicker.tsx` | `getModelOptions`, `parseUserSpecifiedModel` | 模型选择器 UI |
| `tools/AgentTool/runAgent.ts` | `getAgentModel` | 子代理模型选择 |
| `cost-tracker.ts` | `getCanonicalName` | 成本追踪 |
| `main.tsx` | `ensureModelStringsInitialized`, `refreshModelCapabilities` | 应用启动初始化 |
| `utils/context.ts` | `getModelCapability` | 上下文窗口计算 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
model/
├── 依赖父目录 utils/
│   ├── auth.ts (getSubscriptionType, isMaxSubscriber, etc.)
│   ├── context.ts (has1mContext, modelSupports1M)
│   ├── envUtils.ts (isEnvTruthy, getAWSRegion)
│   ├── settings/settings.ts (getSettings_DEPRECATED)
│   ├── modelCost.ts (formatModelPricing, getOpus46CostTier)
│   └── ... (其他工具函数)
├── 依赖 services/
│   ├── api/client.ts (getAnthropicClient)
│   ├── analytics/growthbook.ts (getFeatureValue_CACHED_MAY_BE_STALE)
│   └── oauth/* (订阅类型检测)
└── 依赖 bootstrap/state.ts (全局状态管理)
```

### 5.2 外部依赖

| 包 | 用途 |
|----|------|
| `@anthropic-ai/sdk` | API 错误类型、模型列表 API |
| `@aws-sdk/client-bedrock` | Bedrock 客户端、推理配置文件 API |
| `@aws-sdk/client-bedrock-runtime` | Bedrock 运行时客户端 |
| `lodash-es/memoize` | 缓存机制 |
| `zod/v4` | 模型能力数据校验 |

### 5.3 环境变量依赖

**模型选择**：
- `ANTHROPIC_MODEL` - 默认模型
- `ANTHROPIC_DEFAULT_OPUS_MODEL` - 默认 Opus 模型
- `ANTHROPIC_DEFAULT_SONNET_MODEL` - 默认 Sonnet 模型
- `ANTHROPIC_DEFAULT_HAIKU_MODEL` - 默认 Haiku 模型
- `ANTHROPIC_SMALL_FAST_MODEL` - 小型快速模型
- `CLAUDE_CODE_SUBAGENT_MODEL` - 子代理模型覆盖

**提供商选择**：
- `CLAUDE_CODE_USE_BEDROCK` - 使用 Bedrock
- `CLAUDE_CODE_USE_VERTEX` - 使用 Vertex
- `CLAUDE_CODE_USE_FOUNDRY` - 使用 Foundry
- `ANTHROPIC_BASE_URL` - API 基础 URL

**功能开关**：
- `CLAUDE_CODE_DISABLE_1M_CONTEXT` - 禁用 1M 上下文
- `CLAUDE_CODE_DISABLE_LEGACY_MODEL_REMAP` - 禁用遗留模型重映射
- `USER_TYPE=ant` - 内部用户模式

**Bedrock 配置**：
- `AWS_REGION` / `AWS_DEFAULT_REGION` - AWS 区域
- `ANTHROPIC_BEDROCK_BASE_URL` - Bedrock 端点
- `CLAUDE_CODE_SKIP_BEDROCK_AUTH` - 跳过 Bedrock 认证
- `AWS_BEARER_TOKEN_BEDROCK` - Bedrock Bearer Token

### 5.4 配置文件交互

**settings.json**：
- `model` - 用户选择的模型
- `modelOverrides` - 模型 ID 覆盖（如 Bedrock ARN）
- `availableModels` - 可用模型允许列表

**全局配置缓存** (`~/.claude/config.json`)：
- `cachedExtraUsageDisabledReason` - 额外使用权限缓存
- `clientDataCache` - 客户端数据缓存（如 `coral_reef_sonnet`）

**模型能力缓存** (`~/.claude/cache/model-capabilities.json`)：
- 从 API 获取的模型能力列表
- 包含 `max_input_tokens`, `max_tokens`

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1：模型版本硬编码
**描述**：模型 ID 和版本在代码中多处硬编码，新模型发布需要修改多个文件。
**影响**：高 - 容易遗漏更新点，导致不一致行为。
**缓解**：代码中有 `@[MODEL LAUNCH]` 标记提示更新点。

#### 风险 2：Bedrock 推理配置文件获取失败
**描述**：`getBedrockInferenceProfiles` 依赖 AWS API 调用，可能因网络或权限失败。
**影响**：中 - 失败时回退到硬编码配置，可能使用次优模型。
**代码位置**：`modelStrings.ts:33-44`

#### 风险 3：模型验证的 API 调用开销
**描述**：`validateModel` 执行实际 API 调用验证模型，在高频场景可能造成性能问题。
**影响**：低 - 有缓存机制，但缓存是内存级的，重启后失效。
**代码位置**：`validateModel.ts:15`

#### 风险 4：1M 上下文权限的竞态条件
**描述**：`isExtraUsageEnabled` 依赖全局配置缓存，可能在配置刷新期间返回过时结果。
**影响**：低 - 保守策略（无缓存时返回 false）。
**代码位置**：`check1mAccess.ts:11-43`

#### 风险 5：模型别名解析的歧义
**描述**：`opusplan` 等特殊别名有复杂的运行时解析逻辑，可能导致意外行为。
**影响**：中 - 用户可能不理解 `opusplan` 在不同模式下的行为差异。
**代码位置**：`model.ts:152-166`

### 6.2 边界情况

#### 边界 1：自定义模型 ID 的大小写处理
- 用户输入保留原始大小写（用于 Azure Foundry 等区分大小写的部署）
- 内部比较使用小写
- `[1m]` 后缀处理不区分大小写

#### 边界 2：Bedrock 区域前缀与完整 ARN
- 支持 `eu.anthropic.claude-opus-4-6-v1` 格式
- 支持完整 ARN 格式
- 子代理继承区域前缀时保留用户显式指定的前缀

#### 边界 3：模型允许列表的空值处理
- `availableModels: undefined` - 允许所有模型
- `availableModels: []` - 阻止所有用户指定模型
- 家族别名与具体版本共存时的优先级

#### 边界 4：Ant 内部模型的隔离
- 所有 Ant 内部模型功能检查 `USER_TYPE === 'ant'`
- 模型代号通过 `scripts/excluded-strings.txt` 防止泄露到外部构建
- 使用 `process.env.USER_TYPE === 'ant'` 条件使 Bun 能在死代码消除中移除

### 6.3 改进建议

#### 建议 1：统一模型配置来源
**现状**：模型配置分散在 `configs.ts`、`modelCost.ts`、`context.ts` 等多个文件。
**建议**：创建统一的模型注册表，包含 ID、定价、能力、弃用状态等所有元数据。
**收益**：简化新模型发布流程，减少遗漏更新点。

#### 建议 2：改进模型验证缓存
**现状**：验证缓存是内存级的 `Map`，进程重启后失效。
**建议**：使用持久化缓存（如 `model-capabilities.json` 同级），设置合理的 TTL。
**收益**：减少重复的验证 API 调用，提升启动性能。

#### 建议 3：Bedrock 推理配置文件预加载
**现状**：Bedrock 模型字符串在首次访问时异步加载，期间使用硬编码默认值。
**建议**：在应用启动时并行预加载，或提供明确的加载状态。
**收益**：避免在加载期间使用不正确的模型 ID。

#### 建议 4：模型别名文档化
**现状**：别名解析逻辑复杂，分散在多个函数中。
**建议**：创建别名解析流程图，并在 `/model` 帮助中显示别名解析结果。
**收益**：提升用户体验，减少模型选择困惑。

#### 建议 5：统一成本计算
**现状**：成本计算在 `modelCost.ts`，但部分逻辑（如 Opus 4.6 fast mode）分散在其他文件。
**建议**：将所有成本相关逻辑集中到 `modelCost.ts`，通过统一的接口查询。
**收益**：简化成本追踪，便于添加新的定价模型。

#### 建议 6：增强模型能力缓存的容错
**现状**：`modelCapabilities.ts` 在 API 调用失败时静默忽略。
**建议**：添加指数退避重试，并在长时间失败后显示警告。
**收益**：提高可靠性，及时通知用户能力数据可能过时。

#### 建议 7：类型安全的模型 ID
**现状**：模型 ID 多为 `string` 类型，容易传递错误值。
**建议**：使用 branded types 区分 canonical ID、provider-specific ID、alias 等不同类型。
**收益**：编译时捕获类型错误，提高代码健壮性。

---

## 7. 附录

### 7.1 模型版本时间线

| 版本 | 类型 | 状态 |
|------|------|------|
| Claude 3 Opus | 旧版 | 已弃用 (2026-01-05 退役) |
| Claude 3.5 Haiku | 旧版 | 已弃用 (2026-02-19 退役) |
| Claude 3.7 Sonnet | 旧版 | 已弃用 (2026-02-19 退役) |
| Claude 3.5 Sonnet | 旧版 | 维护中 |
| Opus 4.0 / 4.1 | 旧版 | 已重映射到 4.6 (1P) |
| Sonnet 4.0 | 旧版 | 维护中 |
| Haiku 4.5 | 当前 | 活跃 |
| Sonnet 4.5 | 当前 | 活跃 |
| Sonnet 4.6 | 当前 | 活跃，推荐 |
| Opus 4.5 | 当前 | 活跃 |
| Opus 4.6 | 当前 | 活跃，最高能力 |

### 7.2 提供商模型 ID 格式示例

| 模型 | firstParty | Bedrock | Vertex | Foundry |
|------|------------|---------|--------|---------|
| Opus 4.6 | `claude-opus-4-6` | `us.anthropic.claude-opus-4-6-v1` | `claude-opus-4-6` | `claude-opus-4-6` |
| Sonnet 4.6 | `claude-sonnet-4-6` | `us.anthropic.claude-sonnet-4-6` | `claude-sonnet-4-6` | `claude-sonnet-4-6` |
| Sonnet 3.7 | `claude-3-7-sonnet-20250219` | `us.anthropic.claude-3-7-sonnet-20250219-v1:0` | `claude-3-7-sonnet@20250219` | `claude-3-7-sonnet` |

### 7.3 文件依赖图

```
model.ts (核心)
├── providers.ts
├── aliases.ts
├── modelStrings.ts
│   ├── configs.ts
│   └── bedrock.ts
├── modelAllowlist.ts
│   └── aliases.ts
├── check1mAccess.ts
├── antModels.ts (Ant 专用)
└── 父目录: auth.ts, context.ts, modelCost.ts

modelOptions.ts (UI)
├── model.ts
├── modelStrings.ts
├── check1mAccess.ts
├── modelAllowlist.ts
└── 父目录: auth.ts, modelCost.ts

validateModel.ts
├── aliases.ts
├── modelAllowlist.ts
├── modelStrings.ts
└── 父目录: sideQuery.ts

agent.ts
├── aliases.ts
├── model.ts
├── bedrock.ts
└── providers.ts

bedrock.ts
└── 父目录: auth.ts, envUtils.ts, proxy.ts
```

---

*文档结束*
