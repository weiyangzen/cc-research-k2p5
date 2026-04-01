# modelStrings.ts 深度研究文档

## 场景与职责

本模块负责**管理模型 ID 字符串的获取和解析**。由于 Claude Code 支持多个 API 提供商（firstParty、Bedrock、Vertex、Foundry），每个模型在不同提供商下有不同格式的 ID，本模块提供统一的接口来获取当前提供商下的正确模型 ID，并支持用户通过 `modelOverrides` 设置覆盖默认模型 ID。

**核心职责：**
- 根据当前 API 提供商获取模型 ID 字符串映射
- 支持 Bedrock inference profiles 的动态获取
- 应用用户设置的 `modelOverrides`
- 将覆盖的模型 ID（如 Bedrock ARN）解析回标准模型 ID

## 功能点目的

### 1. 多提供商模型 ID 映射

不同提供商使用不同格式的模型 ID：

| 提供商 | Opus 4.6 示例 |
|-------|--------------|
| firstParty | `claude-opus-4-6` |
| bedrock | `us.anthropic.claude-opus-4-6-v1` |
| vertex | `claude-opus-4-6` |
| foundry | `claude-opus-4-6` |

### 2. Bedrock Inference Profiles

Bedrock 支持跨区域推理 profiles（如 `us.anthropic.*`、`eu.anthropic.*`），模块在启动时异步获取用户可用的 profiles，并匹配到对应模型。

### 3. 用户模型覆盖

用户可以通过 `settings.json` 的 `modelOverrides` 字段覆盖默认模型 ID：
```json
{
  "modelOverrides": {
    "claude-opus-4-6": "arn:aws:bedrock:us-west-2:123:inference-profile/custom-opus"
  }
}
```

### 4. 反向解析

将覆盖后的模型 ID（如 Bedrock ARN）解析回标准模型 ID，用于：
- 成本计算
- 能力检测
- 显示名称生成

## 具体技术实现

### 数据结构

```typescript
// 行 21
export type ModelStrings = Record<ModelKey, string>
// 结果: { haiku35: '...', sonnet46: '...', opus46: '...', ... }
```

### 内置模型字符串获取

```typescript
// 行 25-31
function getBuiltinModelStrings(provider: APIProvider): ModelStrings {
  const out = {} as ModelStrings
  for (const key of MODEL_KEYS) {
    out[key] = ALL_MODEL_CONFIGS[key][provider]
  }
  return out
}
```

### Bedrock Inference Profiles 获取

```typescript
// 行 33-55
async function getBedrockModelStrings(): Promise<ModelStrings> {
  const fallback = getBuiltinModelStrings('bedrock')
  let profiles: string[] | undefined
  
  try {
    profiles = await getBedrockInferenceProfiles()
  } catch (error) {
    logError(error as Error)
    return fallback
  }
  
  if (!profiles?.length) return fallback

  const out = {} as ModelStrings
  for (const key of MODEL_KEYS) {
    const needle = ALL_MODEL_CONFIGS[key].firstParty  // 使用 firstParty ID 作为匹配模式
    out[key] = findFirstMatch(profiles, needle) || fallback[key]
  }
  return out
}
```

### 应用用户覆盖

```typescript
// 行 63-76
function applyModelOverrides(ms: ModelStrings): ModelStrings {
  const overrides = getInitialSettings().modelOverrides
  if (!overrides) return ms

  const out = { ...ms }
  for (const [canonicalId, override] of Object.entries(overrides)) {
    const key = CANONICAL_ID_TO_KEY[canonicalId as CanonicalModelId]
    if (key && override) {
      out[key] = override
    }
  }
  return out
}
```

### 反向解析覆盖的模型 ID

```typescript
// 行 84-100
export function resolveOverriddenModel(modelId: string): string {
  let overrides: Record<string, string> | undefined
  try {
    overrides = getInitialSettings().modelOverrides
  } catch {
    return modelId
  }
  if (!overrides) return modelId

  for (const [canonicalId, override] of Object.entries(overrides)) {
    if (override === modelId) {
      return canonicalId  // 返回标准模型 ID
    }
  }
  return modelId
}
```

### 初始化流程

```typescript
// 行 118-134
function initModelStrings(): void {
  const ms = getModelStringsState()
  if (ms !== null) return  // 已初始化

  // 非 Bedrock 提供商：同步初始化
  if (getAPIProvider() !== 'bedrock') {
    setModelStringsState(getBuiltinModelStrings(getAPIProvider()))
    return
  }

  // Bedrock：后台异步更新，不阻塞
  void updateBedrockModelStrings()
}

// 行 102-116
const updateBedrockModelStrings = sequential(async () => {
  if (getModelStringsState() !== null) return  // 已初始化
  try {
    const ms = await getBedrockModelStrings()
    setModelStringsState(ms)
  } catch (error) {
    logError(error as Error)
  }
})
```

### 公共接口

```typescript
// 行 136-145
export function getModelStrings(): ModelStrings {
  const ms = getModelStringsState()
  if (ms === null) {
    initModelStrings()
    // Bedrock 路径：在 profile 获取完成前使用内置默认值 + 覆盖
    return applyModelOverrides(getBuiltinModelStrings(getAPIProvider()))
  }
  return applyModelOverrides(ms)
}

// 行 152-166
export async function ensureModelStringsInitialized(): Promise<void> {
  const ms = getModelStringsState()
  if (ms !== null) return

  if (getAPIProvider() !== 'bedrock') {
    setModelStringsState(getBuiltinModelStrings(getAPIProvider()))
    return
  }

  await updateBedrockModelStrings()  // 等待 Bedrock profile 获取完成
}
```

## 关键代码路径与文件引用

### 依赖文件

| 文件路径 | 依赖内容 |
|---------|---------|
| `src/bootstrap/state.ts` | `getModelStringsState()`, `setModelStringsState()` - 全局状态管理 |
| `src/utils/model/configs.ts` | `ALL_MODEL_CONFIGS`, `CANONICAL_ID_TO_KEY`, `ModelKey` |
| `src/utils/model/providers.ts` | `getAPIProvider()` |
| `src/utils/model/bedrock.ts` | `getBedrockInferenceProfiles()`, `findFirstMatch()` |
| `src/utils/settings/settings.ts` | `getInitialSettings()` |
| `src/utils/sequential.ts` | `sequential()` - 防止并发执行 |
| `src/utils/log.ts` | `logError()` |

### 被调用方

| 文件路径 | 使用场景 |
|---------|---------|
| `src/utils/model/model.ts` | 获取模型字符串用于显示和解析 |
| `src/utils/model/modelOptions.ts` | 构建模型选项 |
| `src/utils/model/validateModel.ts` | 获取 3P 回退建议 |
| `src/services/api/client.ts` | 构建 API 请求 |
| `src/utils/auth.ts` | 获取模型信息用于分析 |

## 依赖与外部交互

### Bedrock Inference Profiles

模块调用 `getBedrockInferenceProfiles()` 获取用户 AWS 账户中可用的 inference profiles：

```typescript
// bedrock.ts
export const getBedrockInferenceProfiles = memoize(async function (): Promise<string[]> {
  const [client, { ListInferenceProfilesCommand }] = await Promise.all([
    createBedrockClient(),
    import('@aws-sdk/client-bedrock'),
  ])
  // ... 获取 SYSTEM_DEFINED 类型的 profiles
})
```

### 设置结构

`modelOverrides` 在 `settings.json` 中的格式：

```json
{
  "modelOverrides": {
    "claude-opus-4-6": "arn:aws:bedrock:us-west-2:123456789012:inference-profile/us.anthropic.claude-opus-4-6-v1",
    "claude-sonnet-4-6": "eu.anthropic.claude-sonnet-4-6-v1"
  }
}
```

键是标准 firstParty 模型 ID，值是覆盖后的模型 ID（通常是 Bedrock ARN 或区域特定的模型 ID）。

### 初始化时序

| 提供商 | 初始化方式 | 阻塞性 |
|-------|-----------|-------|
| firstParty | 同步 | 不阻塞 |
| Vertex | 同步 | 不阻塞 |
| Foundry | 同步 | 不阻塞 |
| Bedrock | 异步（后台） | 不阻塞（`getModelStrings()` 返回默认值） |

## 风险、边界与改进建议

### 风险点

1. **Bedrock 初始化竞态**: `getModelStrings()` 在 Bedrock profile 获取完成前返回默认值，可能导致短暂的不一致

2. **覆盖验证缺失**: `modelOverrides` 中的值未经验证，用户可能输入无效的模型 ID

3. **ARN 解析复杂性**: Bedrock ARN 格式复杂，反向解析可能失败

4. **缓存过期**: `getBedrockInferenceProfiles` 使用 memoize，会话期间不会刷新，如果用户 AWS 配置变化可能过期

### 边界情况

| 场景 | 行为 |
|-----|------|
| Bedrock profile 获取失败 | 使用内置默认值 |
| 无匹配的 inference profile | 使用内置默认值 |
| `modelOverrides` 包含无效键 | 忽略该覆盖 |
| `modelOverrides` 值为空字符串 | 忽略该覆盖 |
| 设置未加载时调用 `resolveOverriddenModel` | 返回原始 modelId |

### 改进建议

1. **验证覆盖值**: 在应用 `modelOverrides` 前验证模型 ID 格式

```typescript
function validateModelOverride(modelId: string): boolean {
  // 验证 firstParty 格式
  if (/^claude-/.test(modelId)) return true
  // 验证 Bedrock ARN 格式
  if (/^arn:aws:bedrock:/.test(modelId)) return true
  // 验证 Bedrock 模型 ID 格式
  if (/^(us|eu|apac|global)\.anthropic\./.test(modelId)) return true
  return false
}
```

2. **刷新机制**: 提供手动刷新 Bedrock profiles 的命令或 API

3. **初始化完成通知**: 当 Bedrock profiles 获取完成后通知调用方

4. **覆盖冲突检测**: 检测多个 canonical ID 映射到同一覆盖值的情况

5. **文档增强**: 提供详细的 `modelOverrides` 配置示例和常见用例
