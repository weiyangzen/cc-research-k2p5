# antModels.ts 研究文档

## 场景与职责

`antModels.ts` 是 Anthropic 内部（Ant-only）的模型配置系统，负责：

1. **内部模型覆盖配置**：允许通过 GrowthBook feature flag 动态配置内部专用模型
2. **Ant 专属模型定义**：定义仅在 Anthropic 内部使用的模型配置
3. **模型别名解析**：支持通过别名或模型名称匹配内部模型
4. **模型切换提示配置**：支持配置模型切换时的提示信息

该模块通过 `USER_TYPE` 环境变量限制仅 Anthropic 内部员工可用，外部构建会自动剔除相关代码（通过 Bun 的 dead code elimination）。

## 功能点目的

### 1. 内部模型配置获取
- `getAntModelOverrideConfig()`: 从 GrowthBook 获取内部模型覆盖配置
  - 仅当 `USER_TYPE === 'ant'` 时生效
  - 返回 `null` 表示无覆盖配置

### 2. 内部模型列表获取
- `getAntModels()`: 获取所有可用的内部模型列表
  - 用于填充内部用户的模型选择器

### 3. 内部模型解析
- `resolveAntModel()`: 根据模型字符串解析对应的内部模型配置
  - 支持通过别名匹配
  - 支持通过模型名称子串匹配（不区分大小写）

### 4. 类型定义
- `AntModel`: 内部模型的完整配置类型
- `AntModelSwitchCalloutConfig`: 模型切换提示配置
- `AntModelOverrideConfig`: 覆盖配置的完整类型

## 具体技术实现

### 类型定义

```typescript
export type AntModel = {
  alias: string           // 模型别名，如 "capybara"
  model: string           // 实际模型 ID
  label: string           // 显示标签
  description?: string    // 描述信息
  defaultEffortValue?: number
  defaultEffortLevel?: EffortLevel
  contextWindow?: number  // 上下文窗口大小
  defaultMaxTokens?: number
  upperMaxTokensLimit?: number
  alwaysOnThinking?: boolean  // 是否强制启用思考模式
}

export type AntModelOverrideConfig = {
  defaultModel?: string
  defaultModelEffortLevel?: EffortLevel
  defaultSystemPromptSuffix?: string
  antModels?: AntModel[]
  switchCallout?: AntModelSwitchCalloutConfig
}
```

### 配置获取流程

```typescript
export function getAntModelOverrideConfig(): AntModelOverrideConfig | null {
  // 安全校验：仅内部用户可访问
  if (process.env.USER_TYPE !== 'ant') {
    return null
  }
  // 从 GrowthBook 获取配置
  return getFeatureValue_CACHED_MAY_BE_STALE<AntModelOverrideConfig | null>(
    'tengu_ant_model_override',
    null,
  )
}
```

### 模型解析逻辑

```typescript
export function resolveAntModel(model: string | undefined): AntModel | undefined {
  if (process.env.USER_TYPE !== 'ant') {
    return undefined
  }
  if (model === undefined) {
    return undefined
  }
  const lower = model.toLowerCase()
  return getAntModels().find(
    m => m.alias === model || lower.includes(m.model.toLowerCase())
  )
}
```

解析策略：
1. 精确匹配别名
2. 模型名称子串匹配（不区分大小写）

## 关键代码路径与文件引用

### 导出内容
| 导出 | 类型 | 行号 | 说明 |
|------|------|------|------|
| `AntModel` | 类型 | 4-16 | 内部模型配置类型 |
| `AntModelSwitchCalloutConfig` | 类型 | 18-22 | 模型切换提示配置 |
| `AntModelOverrideConfig` | 类型 | 24-30 | 覆盖配置类型 |
| `getAntModelOverrideConfig` | 函数 | 34-42 | 获取覆盖配置 |
| `getAntModels` | 函数 | 44-49 | 获取内部模型列表 |
| `resolveAntModel` | 函数 | 51-64 | 解析内部模型 |

### 依赖导入
| 导入 | 来源 | 用途 |
|------|------|------|
| `getFeatureValue_CACHED_MAY_BE_STALE` | `src/services/analytics/growthbook.js` | 从 GrowthBook 获取 feature flag |
| `EffortLevel` | `../effort.js` | 努力级别类型 |

### 调用方
- `src/utils/model/model.ts` - 主模型解析，处理内部模型
- `src/utils/model/modelOptions.ts` - 生成内部用户的模型选项
- `src/utils/context.ts` - 获取内部模型的上下文窗口配置

### 代码中的特殊标记
```typescript
// @[MODEL LAUNCH]: Update tengu_ant_model_override with new ant-only models
// @[MODEL LAUNCH]: Add the codename to scripts/excluded-strings.txt to prevent it from leaking to external builds.
```

这些标记指示在发布新模型时需要：
1. 更新 GrowthBook 配置
2. 将代号添加到排除字符串列表，防止泄露到外部构建

## 依赖与外部交互

### 与 GrowthBook 的交互
- 使用 `getFeatureValue_CACHED_MAY_BE_STALE` 获取 feature flag
- 配置键名为 `tengu_ant_model_override`
- 缓存机制可能导致配置不是最新的

### 与 model.ts 的交互
在 `model.ts` 中的使用：
```typescript
if (process.env.USER_TYPE === 'ant') {
  const antModel = resolveAntModel(model)
  if (antModel) {
    return antModel.model + suffix
  }
  // ...
}
```

### 与 context.ts 的交互
在 `context.ts` 中的使用：
```typescript
if (process.env.USER_TYPE === 'ant') {
  const antModel = resolveAntModel(model.toLowerCase())
  if (antModel?.contextWindow) {
    return antModel.contextWindow
  }
}
```

## 风险、边界与改进建议

### 风险点

1. **代码泄露风险**
   - 内部模型代号可能通过字符串常量泄露到外部构建
   - 依赖 Bun 的 dead code elimination 和 `scripts/excluded-strings.txt`
   - 风险：如果构建工具变化，可能导致内部信息泄露

2. **缓存不一致**
   - 使用 `CACHED_MAY_BE_STALE` 后缀明确表示配置可能过期
   - 用户可能需要重启才能获取最新配置

3. **USER_TYPE 伪造**
   - 仅通过环境变量判断用户类型
   - 理论上用户可能设置 `USER_TYPE=ant` 尝试访问内部功能
   - 但 API 调用会失败，因为内部模型对非内部用户不可用

### 边界情况

1. **空配置处理**
   - `getAntModels()` 在非 ant 环境返回空数组
   - `resolveAntModel()` 在未找到匹配时返回 `undefined`

2. **大小写敏感**
   - 别名匹配是大小写敏感的
   - 模型名称匹配是大小写不敏感的

3. **部分匹配**
   - 模型名称使用 `includes` 进行子串匹配
   - 可能导致意外的匹配（如 `model: "abc"` 匹配到 `"xyzabc123"`）

### 改进建议

1. **增强安全性**
   ```typescript
   // 添加额外的验证层
   function verifyInternalAccess(): boolean {
     return process.env.USER_TYPE === 'ant' && 
            process.env.ANTHROPIC_INTERNAL_TOKEN !== undefined
   }
   ```

2. **改进匹配逻辑**
   ```typescript
   // 使用更精确的匹配，避免子串匹配的问题
   return getAntModels().find(
     m => m.alias === model || 
          m.model.toLowerCase() === lower ||
          lower.startsWith(m.model.toLowerCase())
   )
   ```

3. **添加日志记录**
   - 记录内部模型解析过程，便于调试
   - 记录 GrowthBook 配置获取失败的情况

4. **配置验证**
   ```typescript
   // 添加 Zod schema 验证 GrowthBook 返回的配置
   const AntModelSchema = z.object({
     alias: z.string(),
     model: z.string(),
     label: z.string(),
     // ...
   })
   ```

5. **文档化发布流程**
   - 将 `@[MODEL LAUNCH]` 标记的说明整理成正式文档
   - 建立新模型发布的 checklist
