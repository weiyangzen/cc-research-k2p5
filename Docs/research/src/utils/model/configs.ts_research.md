# configs.ts 深度研究文档

## 场景与职责

本模块是 Claude Code 的**模型配置中心**，定义了所有支持的 Claude 模型在各 API 提供商（firstParty、Bedrock、Vertex、Foundry）下的具体模型 ID 映射。它是模型系统的"单一事实来源"，确保跨平台模型引用的一致性。

**核心职责：**
- 定义每个模型在各提供商的完整模型 ID
- 提供类型安全的模型配置访问
- 支持模型别名到实际模型 ID 的解析
- 为新模型发布提供标准化的添加流程（通过 `@[MODEL LAUNCH]` 标记）

## 功能点目的

### 1. 多提供商模型 ID 映射

Claude Code 支持四种 API 提供商，每个模型在不同提供商下有不同格式的 ID：

| 提供商 | ID 格式示例 |
|-------|------------|
| firstParty | `claude-opus-4-6` |
| bedrock | `us.anthropic.claude-opus-4-6-v1` |
| vertex | `claude-opus-4-6` |
| foundry | `claude-opus-4-6` |

### 2. 类型安全

通过 TypeScript 的 `satisfies` 关键字确保配置类型正确：
- `ModelConfig`: 每个配置必须包含所有提供商的映射
- `ModelKey`: 从 `ALL_MODEL_CONFIGS` 派生的联合类型
- `CanonicalModelId`: 所有 firstParty 模型 ID 的联合类型

### 3. 运行时模型列表

提供 `CANONICAL_MODEL_IDS` 数组和 `CANONICAL_ID_TO_KEY` 映射，用于：
- 设置中的 `modelOverrides` 验证
- 测试完整性检查
- 模型字符串解析

## 具体技术实现

### 配置结构

```typescript
export type ModelConfig = Record<APIProvider, ModelName>

export const CLAUDE_OPUS_4_6_CONFIG = {
  firstParty: 'claude-opus-4-6',
  bedrock: 'us.anthropic.claude-opus-4-6-v1',
  vertex: 'claude-opus-4-6',
  foundry: 'claude-opus-4-6',
} as const satisfies ModelConfig
```

### 支持的模型

| 模型键 | 版本 | firstParty ID |
|-------|------|--------------|
| haiku35 | Claude 3.5 Haiku | `claude-3-5-haiku-20241022` |
| haiku45 | Claude Haiku 4.5 | `claude-haiku-4-5-20251001` |
| sonnet35 | Claude 3.5 Sonnet v2 | `claude-3-5-sonnet-20241022` |
| sonnet37 | Claude 3.7 Sonnet | `claude-3-7-sonnet-20250219` |
| sonnet40 | Claude Sonnet 4 | `claude-sonnet-4-20250514` |
| sonnet45 | Claude Sonnet 4.5 | `claude-sonnet-4-5-20250929` |
| sonnet46 | Claude Sonnet 4.6 | `claude-sonnet-4-6` |
| opus40 | Claude Opus 4 | `claude-opus-4-20250514` |
| opus41 | Claude Opus 4.1 | `claude-opus-4-1-20250805` |
| opus45 | Claude Opus 4.5 | `claude-opus-4-5-20251101` |
| opus46 | Claude Opus 4.6 | `claude-opus-4-6` |

### 运行时派生类型

```typescript
// 行 101
export type ModelKey = keyof typeof ALL_MODEL_CONFIGS
// 结果: 'haiku35' | 'haiku45' | 'sonnet35' | ... | 'opus46'

// 行 104-106
export type CanonicalModelId = (typeof ALL_MODEL_CONFIGS)[ModelKey]['firstParty']
// 结果: 'claude-3-5-haiku-20241022' | 'claude-haiku-4-5-20251001' | ...

// 行 108-110
export const CANONICAL_MODEL_IDS = Object.values(ALL_MODEL_CONFIGS).map(
  c => c.firstParty,
) as [CanonicalModelId, ...CanonicalModelId[]]

// 行 113-118
export const CANONICAL_ID_TO_KEY: Record<CanonicalModelId, ModelKey> =
  Object.fromEntries(
    (Object.entries(ALL_MODEL_CONFIGS) as [ModelKey, ModelConfig][]).map(
      ([key, cfg]) => [cfg.firstParty, key],
    ),
  ) as Record<CanonicalModelId, ModelKey>
```

## 关键代码路径与文件引用

### 依赖文件

| 文件路径 | 依赖内容 |
|---------|---------|
| `src/utils/model/providers.ts` | `APIProvider` 类型定义 |
| `src/utils/model/model.ts` | `ModelName` 类型定义 |

### 被调用方

| 文件路径 | 使用场景 |
|---------|---------|
| `src/utils/model/modelStrings.ts` | 获取当前提供商的模型字符串映射 |
| `src/utils/model/modelCost.ts` | 计算模型成本时查找配置 |
| `src/utils/model/bedrock.ts` | 匹配 Bedrock inference profiles |
| `src/utils/model/validateModel.ts` | 3P 回退建议 |

### 引用模式

```typescript
// modelStrings.ts 中的使用示例
import { ALL_MODEL_CONFIGS, CANONICAL_ID_TO_KEY, type ModelKey } from './configs.js'

function getBuiltinModelStrings(provider: APIProvider): ModelStrings {
  const out = {} as ModelStrings
  for (const key of MODEL_KEYS) {
    out[key] = ALL_MODEL_CONFIGS[key][provider]
  }
  return out
}
```

## 依赖与外部交互

### 新模型发布流程

文件中标记了 `@[MODEL LAUNCH]` 注释，指示添加新模型的步骤：

1. **添加配置常量**（行 6-7 注释）:
   ```typescript
   export const CLAUDE_X_Y_CONFIG = {
     firstParty: 'claude-x-y-date',
     bedrock: 'us.anthropic.claude-x-y-date-v1:0',
     vertex: 'claude-x-y@date',
     foundry: 'claude-x-y',
   } as const satisfies ModelConfig
   ```

2. **注册到 ALL_MODEL_CONFIGS**（行 86 注释）:
   ```typescript
   export const ALL_MODEL_CONFIGS = {
     // ... existing configs
     newModel: CLAUDE_X_Y_CONFIG,
   }
   ```

3. **更新其他文件**（通过 `@[MODEL LAUNCH]` 标记追踪）:
   - `model.ts`: 添加 canonical name 映射、display name、marketing name
   - `modelCost.ts`: 添加定价信息
   - `modelOptions.ts`: 添加模型选项
   - `context.ts`: 更新 1M 支持检查
   - `validateModel.ts`: 更新 3P 回退建议

## 风险、边界与改进建议

### 风险点

1. **ID 格式不一致**: Bedrock 的模型 ID 格式与其他提供商差异较大（含区域前缀和版本后缀），容易出错

2. **硬编码版本号**: 日期后缀（如 `20250219`）硬编码在配置中，模型更新时需要修改多处

3. **类型推导复杂性**: `as const satisfies` 组合使用虽然提供类型安全，但增加了理解难度

### 边界情况

| 场景 | 处理 |
|-----|------|
| 未知的 ModelKey | TypeScript 编译时错误 |
| 配置缺少某个提供商 | `satisfies ModelConfig` 会报错 |
| 重复的 firstParty ID | 运行时 `CANONICAL_ID_TO_KEY` 会被覆盖 |

### 改进建议

1. **自动化验证**: 添加 CI 检查确保所有 `@[MODEL LAUNCH]` 标记的文件都已更新

2. **配置生成脚本**: 考虑从单一 YAML/JSON 源生成 TypeScript 配置，减少手动错误

3. **文档增强**: 为每个模型添加发布日期、能力特性、推荐使用场景等元数据

4. **废弃模型处理**: 当前废弃模型（如 claude-3-opus）的配置仍保留，考虑添加 `deprecated` 标记

5. **Bedrock 区域支持**: Bedrock 支持跨区域推理（us/eu/apac/global），当前配置只包含默认区域，考虑扩展
