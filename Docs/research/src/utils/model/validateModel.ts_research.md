# validateModel.ts 深度研究文档

## 场景与职责

本模块负责**验证用户指定的模型是否有效**。通过执行实际的 API 调用来确认模型是否存在且可访问，同时提供友好的错误消息和 3P 提供商的回退建议。这是模型切换流程的关键安全门，防止用户因输入无效模型而遇到难以理解的 API 错误。

**核心职责：**
- 验证模型名称是否有效（通过实际 API 调用）
- 检查模型是否在 allowlist 中
- 识别已知别名和自定义模型
- 提供详细的错误消息和回退建议
- 缓存验证结果避免重复调用

## 功能点目的

### 1. 模型有效性验证

用户可能输入：
- 无效的模型 ID
- 当前提供商不支持的模型
- 已废弃的模型
- 拼写错误的别名

### 2. Allowlist 前置检查

在发起 API 调用前，先检查模型是否在 `availableModels` allowlist 中，避免不必要的网络请求。

### 3. 已知别名识别

预定义的别名（如 `opus`、`sonnet`、`haiku`）无需验证，直接视为有效。

### 4. 3P 提供商回退建议

当 3P 提供商（Bedrock/Vertex/Foundry）不支持用户请求的模型时，建议可用的替代模型：
- Opus 4.6 不可用 → 建议 Opus 4.1
- Sonnet 4.6 不可用 → 建议 Sonnet 4.5
- Sonnet 4.5 不可用 → 建议 Sonnet 4.0

### 5. 验证结果缓存

缓存有效模型，避免对同一模型的重复验证调用。

## 具体技术实现

### 验证主函数

```typescript
// 行 20-82
export async function validateModel(
  model: string,
): Promise<{ valid: boolean; error?: string }> {
  const normalizedModel = model.trim()

  // 1. 空检查
  if (!normalizedModel) {
    return { valid: false, error: 'Model name cannot be empty' }
  }

  // 2. Allowlist 检查
  if (!isModelAllowed(normalizedModel)) {
    return {
      valid: false,
      error: `Model '${normalizedModel}' is not in the list of available models`,
    }
  }

  // 3. 已知别名检查
  const lowerModel = normalizedModel.toLowerCase()
  if ((MODEL_ALIASES as readonly string[]).includes(lowerModel)) {
    return { valid: true }
  }

  // 4. 自定义模型检查
  if (normalizedModel === process.env.ANTHROPIC_CUSTOM_MODEL_OPTION) {
    return { valid: true }
  }

  // 5. 缓存检查
  if (validModelCache.has(normalizedModel)) {
    return { valid: true }
  }

  // 6. 实际 API 验证
  try {
    await sideQuery({
      model: normalizedModel,
      max_tokens: 1,
      maxRetries: 0,
      querySource: 'model_validation',
      messages: [{ role: 'user', content: [{ type: 'text', text: 'Hi', cache_control: { type: 'ephemeral' } }] }],
    })

    validModelCache.set(normalizedModel, true)
    return { valid: true }
  } catch (error) {
    return handleValidationError(error, normalizedModel)
  }
}
```

### 错误处理

```typescript
// 行 84-138
function handleValidationError(
  error: unknown,
  modelName: string,
): { valid: boolean; error: string } {
  // 404 - 模型不存在
  if (error instanceof NotFoundError) {
    const fallback = get3PFallbackSuggestion(modelName)
    const suggestion = fallback ? `. Try '${fallback}' instead` : ''
    return {
      valid: false,
      error: `Model '${modelName}' not found${suggestion}`,
    }
  }

  // 认证错误
  if (error instanceof AuthenticationError) {
    return {
      valid: false,
      error: 'Authentication failed. Please check your API credentials.',
    }
  }

  // 连接错误
  if (error instanceof APIConnectionError) {
    return {
      valid: false,
      error: 'Network error. Please check your internet connection.',
    }
  }

  // 其他 API 错误
  if (error instanceof APIError) {
    // 检查错误体中的模型特定错误
    const errorBody = error.error as unknown
    if (
      errorBody &&
      typeof errorBody === 'object' &&
      'type' in errorBody &&
      errorBody.type === 'not_found_error' &&
      'message' in errorBody &&
      typeof errorBody.message === 'string' &&
      errorBody.message.includes('model:')
    ) {
      return { valid: false, error: `Model '${modelName}' not found` }
    }

    return { valid: false, error: `API error: ${error.message}` }
  }

  // 未知错误
  const errorMessage = error instanceof Error ? error.message : String(error)
  return {
    valid: false,
    error: `Unable to validate model: ${errorMessage}`,
  }
}
```

### 3P 回退建议

```typescript
// 行 144-159
function get3PFallbackSuggestion(model: string): string | undefined {
  if (getAPIProvider() === 'firstParty') {
    return undefined  // firstParty 不需要回退建议
  }
  
  const lowerModel = model.toLowerCase()
  
  if (lowerModel.includes('opus-4-6') || lowerModel.includes('opus_4_6')) {
    return getModelStrings().opus41
  }
  if (lowerModel.includes('sonnet-4-6') || lowerModel.includes('sonnet_4_6')) {
    return getModelStrings().sonnet45
  }
  if (lowerModel.includes('sonnet-4-5') || lowerModel.includes('sonnet_4_5')) {
    return getModelStrings().sonnet40
  }
  return undefined
}
```

## 关键代码路径与文件引用

### 依赖文件

| 文件路径 | 依赖内容 |
|---------|---------|
| `src/utils/model/aliases.ts` | `MODEL_ALIASES` - 已知别名列表 |
| `src/utils/model/modelAllowlist.ts` | `isModelAllowed()` - Allowlist 检查 |
| `src/utils/model/providers.ts` | `getAPIProvider()` - 提供商检测 |
| `src/utils/model/modelStrings.ts` | `getModelStrings()` - 获取回退模型 ID |
| `src/utils/sideQuery.ts` | `sideQuery()` - 验证 API 调用 |
| `@anthropic-ai/sdk` | `NotFoundError`, `APIError`, `APIConnectionError`, `AuthenticationError` |

### 被调用方

| 文件路径 | 使用场景 |
|---------|---------|
| `/model` 命令处理 | 用户切换模型时验证 |
| 设置保存流程 | 保存模型设置前验证 |
| 启动流程 | 验证 `--model` 参数 |

## 依赖与外部交互

### API 验证调用

使用 `sideQuery` 执行最小化的 API 调用：
- 模型：用户指定的模型
- `max_tokens`: 1（最小化成本）
- `maxRetries`: 0（快速失败）
- `querySource`: `'model_validation'`（用于分析追踪）
- 消息：简单的 "Hi" 提示

### 缓存机制

```typescript
// 行 15
const validModelCache = new Map<string, boolean>()
```

- 仅缓存有效模型（避免缓存无效结果，因为配置可能变化）
- 内存缓存，会话期间有效
- 键：规范化后的模型名称

### 错误类型映射

| SDK 错误类型 | 用户消息 |
|-------------|---------|
| `NotFoundError` | "Model 'xxx' not found" + 回退建议 |
| `AuthenticationError` | "Authentication failed..." |
| `APIConnectionError` | "Network error..." |
| 其他 `APIError` | "API error: {message}" |
| 非 SDK 错误 | "Unable to validate model: {message}" |

## 风险、边界与改进建议

### 风险点

1. **API 调用成本**: 每次验证都需要实际的 API 调用，产生 token 成本（虽然很小）

2. **网络依赖**: 离线环境下无法验证模型，但用户可能仍想使用已知的有效模型

3. **缓存局限性**: 仅缓存有效模型，无效模型每次都会重新调用 API

4. **3P 回退不完整**: 回退建议链可能不完整，某些模型版本没有回退选项

5. **自定义模型绕过**: `ANTHROPIC_CUSTOM_MODEL_OPTION` 直接视为有效，未经验证

### 边界情况

| 场景 | 行为 |
|-----|------|
| 空字符串 | 返回 "Model name cannot be empty" |
| 仅空白字符 | `trim()` 后为空，同上 |
| 大小写混合 | 转为小写后检查别名，保留原始大小写进行 API 调用 |
| 网络超时 | 返回 "Network error..." |
| API 返回 429 | 返回 "API error: Rate limit exceeded" |
| 模型在 allowlist 中但 API 无效 | Allowlist 检查通过，API 验证失败 |

### 改进建议

1. **离线模式支持**: 允许离线时使用已知别名，跳过 API 验证

```typescript
export async function validateModel(model: string, options?: { offline?: boolean }): Promise<...> {
  if (options?.offline && isKnownAlias(model)) {
    return { valid: true }
  }
  // ... 原有逻辑
}
```

2. **持久化缓存**: 将验证结果持久化到磁盘，减少重复验证

3. **批量验证**: 支持一次验证多个模型，减少 API 调用次数

4. **回退建议增强**: 基于当前提供商动态生成回退建议

```typescript
function getFallbackSuggestion(model: string, provider: APIProvider): string | undefined {
  const suggestions = {
    bedrock: {
      'claude-opus-4-6': 'claude-opus-4-1',
      'claude-sonnet-4-6': 'claude-sonnet-4-5',
    },
    vertex: {
      // Vertex 特定的回退链
    },
    // ...
  }
  return suggestions[provider]?.[model]
}
```

5. **验证超时**: 添加验证调用的超时控制，避免长时间等待

6. **异步预热**: 在应用启动时异步预热常用模型的验证缓存

7. **模型弃用检查**: 在验证时同时检查模型是否已废弃，提前警告用户
