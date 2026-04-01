# modelSupportOverrides.ts 深度研究文档

## 场景与职责

本模块负责**为第三方（3P）提供商的自定义模型启用能力覆盖**。当用户使用 Bedrock、Vertex 或 Foundry 等第三方提供商，并通过环境变量指定了非标准的默认模型时，本模块允许用户同时声明该模型支持的能力（如 effort、thinking、adaptive_thinking 等），以覆盖系统的自动检测逻辑。

**核心职责：**
- 检测 3P 提供商的自定义模型配置
- 根据环境变量声明覆盖模型能力检测
- 支持 effort、thinking、adaptive_thinking、interleaved_thinking 等能力

## 功能点目的

### 1. 3P 提供商能力不确定性

第三方提供商的模型能力支持情况：
- 可能滞后于 firstParty API
- 可能有自定义模型（如通过 Bedrock Custom Model Import）
- 系统无法自动检测能力支持情况

### 2. 能力声明机制

用户可以通过环境变量显式声明模型支持的能力：
- `ANTHROPIC_DEFAULT_OPUS_MODEL_SUPPORTED_CAPABILITIES`
- `ANTHROPIC_DEFAULT_SONNET_MODEL_SUPPORTED_CAPABILITIES`
- `ANTHROPIC_DEFAULT_HAIKU_MODEL_SUPPORTED_CAPABILITIES`

### 3. 能力类型

支持覆盖的能力：
- `effort`: 努力程度控制
- `max_effort`: 最大努力程度
- `thinking`: 思考模式
- `adaptive_thinking`: 自适应思考
- `interleaved_thinking`: 交错思考

## 具体技术实现

### 能力类型定义

```typescript
// 行 4-10
export type ModelCapabilityOverride =
  | 'effort'
  | 'max_effort'
  | 'thinking'
  | 'adaptive_thinking'
  | 'interleaved_thinking'
```

### 环境变量配置

```typescript
// 行 11-24
const TIERS = [
  {
    modelEnvVar: 'ANTHROPIC_DEFAULT_OPUS_MODEL',
    capabilitiesEnvVar: 'ANTHROPIC_DEFAULT_OPUS_MODEL_SUPPORTED_CAPABILITIES',
  },
  {
    modelEnvVar: 'ANTHROPIC_DEFAULT_SONNET_MODEL',
    capabilitiesEnvVar: 'ANTHROPIC_DEFAULT_SONNET_MODEL_SUPPORTED_CAPABILITIES',
  },
  {
    modelEnvVar: 'ANTHROPIC_DEFAULT_HAIKU_MODEL',
    capabilitiesEnvVar: 'ANTHROPIC_DEFAULT_HAIKU_MODEL_SUPPORTED_CAPABILITIES',
  },
] as const
```

### 能力覆盖检测

```typescript
// 行 30-50
export const get3PModelCapabilityOverride = memoize(
  (model: string, capability: ModelCapabilityOverride): boolean | undefined => {
    // firstParty 提供商不使用此覆盖机制
    if (getAPIProvider() === 'firstParty') {
      return undefined
    }

    const m = model.toLowerCase()
    
    for (const tier of TIERS) {
      const pinned = process.env[tier.modelEnvVar]
      const capabilities = process.env[tier.capabilitiesEnvVar]
      
      if (!pinned || capabilities === undefined) continue
      if (m !== pinned.toLowerCase()) continue
      
      // 解析逗号分隔的能力列表
      return capabilities
        .toLowerCase()
        .split(',')
        .map(s => s.trim())
        .includes(capability)
    }
    
    return undefined
  },
  (model, capability) => `${model.toLowerCase()}:${capability}`,  // 缓存键
)
```

## 关键代码路径与文件引用

### 依赖文件

| 文件路径 | 依赖内容 |
|---------|---------|
| `src/utils/model/providers.ts` | `getAPIProvider()` - 获取当前 API 提供商 |
| `lodash-es/memoize.js` | `memoize()` - 缓存函数结果 |

### 被调用方

| 文件路径 | 使用场景 |
|---------|---------|
| 能力检测模块（如 thinking、effort 相关代码） | 检查模型是否支持特定能力 |

### 使用示例

```typescript
// 假设用户设置了以下环境变量：
// ANTHROPIC_DEFAULT_OPUS_MODEL=us.anthropic.claude-opus-4-6-v1
// ANTHROPIC_DEFAULT_OPUS_MODEL_SUPPORTED_CAPABILITIES=thinking,adaptive_thinking

// 代码中检测能力
const supportsThinking = get3PModelCapabilityOverride(
  'us.anthropic.claude-opus-4-6-v1',
  'thinking'
)
// 返回: true

const supportsEffort = get3PModelCapabilityOverride(
  'us.anthropic.claude-opus-4-6-v1',
  'effort'
)
// 返回: false（未在列表中声明）
```

## 依赖与外部交互

### 环境变量

| 变量 | 用途 |
|-----|------|
| `ANTHROPIC_DEFAULT_OPUS_MODEL` | 指定自定义 Opus 模型 |
| `ANTHROPIC_DEFAULT_OPUS_MODEL_SUPPORTED_CAPABILITIES` | 声明 Opus 模型支持的能力 |
| `ANTHROPIC_DEFAULT_SONNET_MODEL` | 指定自定义 Sonnet 模型 |
| `ANTHROPIC_DEFAULT_SONNET_MODEL_SUPPORTED_CAPABILITIES` | 声明 Sonnet 模型支持的能力 |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL` | 指定自定义 Haiku 模型 |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL_SUPPORTED_CAPABILITIES` | 声明 Haiku 模型支持的能力 |

### 能力声明格式

逗号分隔的能力列表，不区分大小写：
```bash
export ANTHROPIC_DEFAULT_OPUS_MODEL_SUPPORTED_CAPABILITIES="thinking,adaptive_thinking,effort"
```

### 返回值语义

| 返回值 | 含义 |
|-------|------|
| `true` | 模型显式支持该能力 |
| `false` | 模型不匹配或未声明该能力 |
| `undefined` | firstParty 提供商，不使用覆盖机制 |

## 风险、边界与改进建议

### 风险点

1. **能力声明与实际情况不符**: 用户可能错误声明能力，导致 API 调用失败

2. **缓存不刷新**: 使用 `memoize` 缓存结果，环境变量变化后需要重启应用

3. **仅支持精确匹配**: 模型 ID 必须完全匹配环境变量设置的值，不支持子串匹配

4. **无验证机制**: 未验证声明的能力是否有效（如拼写错误）

### 边界情况

| 场景 | 行为 |
|-----|------|
| firstParty 提供商 | 返回 `undefined`，忽略覆盖 |
| 环境变量未设置 | 返回 `false`（不匹配任何配置） |
| 模型 ID 大小写不匹配 | 转为小写后比较，正常工作 |
| 能力列表包含空格 | `trim()` 处理，正常工作 |
| 能力拼写错误 | 视为不支持该能力 |
| 空能力列表 | 所有能力返回 `false` |

### 改进建议

1. **能力验证**: 验证声明的能力是否在有效集合中

```typescript
const VALID_CAPABILITIES: ModelCapabilityOverride[] = [
  'effort', 'max_effort', 'thinking', 'adaptive_thinking', 'interleaved_thinking'
]

// 在解析时验证并警告无效能力
```

2. **通配符支持**: 支持 `*` 表示支持所有能力

```bash
export ANTHROPIC_DEFAULT_OPUS_MODEL_SUPPORTED_CAPABILITIES="*"
```

3. **否定声明**: 支持 `!` 前缀表示明确不支持某能力

```bash
export ANTHROPIC_DEFAULT_OPUS_MODEL_SUPPORTED_CAPABILITIES="thinking,!max_effort"
```

4. **动态刷新**: 提供 API 清除缓存，支持运行时更新配置

```typescript
export function clear3PModelCapabilityCache(): void {
  get3PModelCapabilityOverride.cache.clear()
}
```

5. **文档和示例**: 提供详细的配置示例和常见 3P 提供商的能力映射

6. **自动检测回退**: 当覆盖未设置时，尝试基于模型 ID 模式自动推断能力

```typescript
// 基于模型 ID 模式推断
if (model.includes('claude-3-7') || model.includes('claude-sonnet-4')) {
  return capability === 'thinking' || capability === 'adaptive_thinking'
}
```
