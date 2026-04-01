# deprecation.ts 深度研究文档

## 场景与职责

本模块负责**管理模型废弃（deprecation）信息和退役日期提示**。随着 Claude 模型不断迭代更新，旧版本模型会被逐步退役，本模块提供统一的废弃检测和警告生成能力，帮助用户及时迁移到新版本。

**核心职责：**
- 维护各模型在各 API 提供商的退役日期
- 检测给定模型 ID 是否已废弃
- 生成用户友好的废弃警告消息
- 支持按提供商差异化退役时间（不同提供商退役日期可能不同）

## 功能点目的

### 1. 废弃模型追踪

定义哪些模型已废弃及其退役时间表：
- **Claude 3 Opus**: 2026年1月退役
- **Claude 3.7 Sonnet**: 2026年2-5月退役（不同提供商）
- **Claude 3.5 Haiku**: 2026年2月退役（仅 firstParty）

### 2. 提供商差异化

同一模型在不同 API 提供商可能有不同的退役日期：
- firstParty（Anthropic 官方 API）
- bedrock（AWS Bedrock）
- vertex（Google Cloud Vertex AI）
- foundry（Azure AI Foundry）

### 3. 渐进式提示

通过警告消息提醒用户：
- 明确告知模型将退役的日期
- 建议切换到新版本
- 避免突然中断用户工作流

## 具体技术实现

### 数据结构

```typescript
// 行 9-19
 type DeprecatedModelInfo = {
  isDeprecated: true
  modelName: string
  retirementDate: string
}

type NotDeprecatedInfo = {
  isDeprecated: false
}

type DeprecationInfo = DeprecatedModelInfo | NotDeprecatedInfo

// 行 21-26
type DeprecationEntry = {
  modelName: string                    // 人类可读的模型名称
  retirementDates: Record<APIProvider, string | null>  // 各提供商的退役日期，null 表示未废弃
}
```

### 废弃模型注册表

```typescript
// 行 33-61
const DEPRECATED_MODELS: Record<string, DeprecationEntry> = {
  'claude-3-opus': {
    modelName: 'Claude 3 Opus',
    retirementDates: {
      firstParty: 'January 5, 2026',
      bedrock: 'January 15, 2026',
      vertex: 'January 5, 2026',
      foundry: 'January 5, 2026',
    },
  },
  'claude-3-7-sonnet': {
    modelName: 'Claude 3.7 Sonnet',
    retirementDates: {
      firstParty: 'February 19, 2026',
      bedrock: 'April 28, 2026',
      vertex: 'May 11, 2026',
      foundry: 'February 19, 2026',
    },
  },
  'claude-3-5-haiku': {
    modelName: 'Claude 3.5 Haiku',
    retirementDates: {
      firstParty: 'February 19, 2026',
      bedrock: null,      // Bedrock 未废弃
      vertex: null,       // Vertex 未废弃
      foundry: null,      // Foundry 未废弃
    },
  },
}
```

### 检测算法

```typescript
// 行 66-83
function getDeprecatedModelInfo(modelId: string): DeprecationInfo {
  const lowercaseModelId = modelId.toLowerCase()
  const provider = getAPIProvider()

  for (const [key, value] of Object.entries(DEPRECATED_MODELS)) {
    const retirementDate = value.retirementDates[provider]
    // 匹配模型 ID 子串且不区分大小写
    if (!lowercaseModelId.includes(key) || !retirementDate) {
      continue
    }
    return {
      isDeprecated: true,
      modelName: value.modelName,
      retirementDate,
    }
  }

  return { isDeprecated: false }
}
```

### 警告消息生成

```typescript
// 行 88-101
export function getModelDeprecationWarning(modelId: string | null): string | null {
  if (!modelId) return null

  const info = getDeprecatedModelInfo(modelId)
  if (!info.isDeprecated) return null

  return `⚠ ${info.modelName} will be retired on ${info.retirementDate}. Consider switching to a newer model.`
}
```

## 关键代码路径与文件引用

### 依赖文件

| 文件路径 | 依赖内容 |
|---------|---------|
| `src/utils/model/providers.ts` | `getAPIProvider()` - 获取当前 API 提供商 |

### 被调用方

| 文件路径 | 使用场景 |
|---------|---------|
| UI 组件（模型选择器、设置页面） | 显示模型废弃警告 |
| 启动流程 | 检查当前默认模型是否即将废弃 |
| `/model` 命令处理 | 用户切换模型时提示 |

## 依赖与外部交互

### 提供商检测

模块依赖 `getAPIProvider()` 确定当前使用的 API 提供商，该函数检查环境变量：

```typescript
// providers.ts
export function getAPIProvider(): APIProvider {
  return isEnvTruthy(process.env.CLAUDE_CODE_USE_BEDROCK)
    ? 'bedrock'
    : isEnvTruthy(process.env.CLAUDE_CODE_USE_VERTEX)
      ? 'vertex'
      : isEnvTruthy(process.env.CLAUDE_CODE_USE_FOUNDRY)
        ? 'foundry'
        : 'firstParty'
}
```

### 模型 ID 匹配策略

使用子串匹配（`includes`）而非精确匹配，允许：
- 匹配带日期后缀的完整模型 ID（如 `claude-3-7-sonnet-20250219`）
- 匹配 Bedrock 格式的模型 ID（如 `us.anthropic.claude-3-7-sonnet-20250219-v1:0`）
- 不区分大小写匹配

## 风险、边界与改进建议

### 风险点

1. **日期格式不一致**: 退役日期使用人类可读的字符串格式（如 "January 5, 2026"），无法进行日期计算或排序

2. **子串匹配歧义**: `claude-3-opus` 会同时匹配 `claude-3-opus` 和 `claude-3-opus-4`，虽然当前没有冲突，但未来可能出现问题

3. **时区问题**: 退役日期没有指定时区，不同地区用户看到的"退役日期"可能有歧义

4. **静态配置**: 退役日期硬编码在代码中，需要发版更新，无法动态调整

### 边界情况

| 场景 | 行为 |
|-----|------|
| 模型 ID 为 null | 返回 null（无警告） |
| 当前提供商未设置退役日期 | 视为未废弃（返回 `isDeprecated: false`） |
| 模型 ID 包含多个废弃模型子串 | 匹配第一个（遍历顺序依赖对象键序） |
| 模型 ID 大小写混合 | 转为小写后匹配，正常工作 |
| 自定义模型 ID | 不匹配任何已知模式，视为未废弃 |

### 改进建议

1. **日期标准化**: 使用 ISO 8601 日期格式（如 `2026-01-05`），支持日期计算和本地化显示

2. **精确匹配增强**: 考虑添加版本边界检查，避免 `claude-3-opus` 错误匹配 `claude-3-opus-4`

3. **动态配置**: 考虑从远程配置或 API 获取退役日期，支持紧急调整

4. **退役倒计时**: 添加距离退役还有多少天的计算，提供更有紧迫感的提示

5. **自动迁移建议**: 不仅提示"Consider switching"，还可以明确建议切换到哪个具体模型

6. **批量检测**: 当前是单模型检测，考虑添加项目级别的批量检测功能

```typescript
// 建议的增强：自动迁移建议
export function getMigrationRecommendation(modelId: string): string | null {
  const deprecated = getDeprecatedModelInfo(modelId)
  if (!deprecated.isDeprecated) return null
  
  // 根据模型家族推荐替代
  if (modelId.includes('opus')) return 'opus (Opus 4.6)'
  if (modelId.includes('sonnet')) return 'sonnet (Sonnet 4.6)'
  if (modelId.includes('haiku')) return 'haiku (Haiku 4.5)'
  return null
}
```
