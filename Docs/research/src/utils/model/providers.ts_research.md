# providers.ts 深度研究文档

## 场景与职责

本模块是 Claude Code **API 提供商检测的核心模块**，负责识别当前使用的 API 提供商类型（firstParty、Bedrock、Vertex、Foundry）以及判断是否为官方 Anthropic API 端点。这是整个模型系统和 API 客户端的基础依赖，决定了后续所有提供商特定的逻辑分支。

**核心职责：**
- 检测当前使用的 API 提供商类型
- 判断是否为 first-party Anthropic API 端点
- 为分析系统提供提供商信息

## 功能点目的

### 1. 多提供商支持

Claude Code 支持四种 API 提供商：

| 提供商 | 环境变量 | 说明 |
|-------|---------|------|
| firstParty | 默认 | Anthropic 官方 API (api.anthropic.com) |
| bedrock | `CLAUDE_CODE_USE_BEDROCK` | AWS Bedrock |
| vertex | `CLAUDE_CODE_USE_VERTEX` | Google Cloud Vertex AI |
| foundry | `CLAUDE_CODE_USE_FOUNDRY` | Azure AI Foundry |

### 2. 提供商优先级

环境变量检查顺序（优先级从高到低）：
1. `CLAUDE_CODE_USE_BEDROCK`
2. `CLAUDE_CODE_USE_VERTEX`
3. `CLAUDE_CODE_USE_FOUNDRY`
4. 默认 → `firstParty`

### 3. First-Party 端点验证

判断 `ANTHROPIC_BASE_URL` 是否指向官方 Anthropic API：
- 未设置 → 视为 firstParty（使用默认 API）
- `api.anthropic.com` → firstParty
- `api-staging.anthropic.com` → firstParty（仅 ant 用户）
- 其他 → 非 firstParty

## 具体技术实现

### 提供商类型定义

```typescript
// 行 4
export type APIProvider = 'firstParty' | 'bedrock' | 'vertex' | 'foundry'
```

### 提供商检测

```typescript
// 行 6-14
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

### First-Party 端点验证

```typescript
// 行 25-40
export function isFirstPartyAnthropicBaseUrl(): boolean {
  const baseUrl = process.env.ANTHROPIC_BASE_URL
  
  if (!baseUrl) {
    return true  // 未设置，使用默认 API
  }
  
  try {
    const host = new URL(baseUrl).host
    const allowedHosts = ['api.anthropic.com']
    
    if (process.env.USER_TYPE === 'ant') {
      allowedHosts.push('api-staging.anthropic.com')
    }
    
    return allowedHosts.includes(host)
  } catch {
    return false  // URL 解析失败
  }
}
```

### 分析系统适配器

```typescript
// 行 16-18
export function getAPIProviderForStatsig(): AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS {
  return getAPIProvider() as AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS
}
```

## 关键代码路径与文件引用

### 依赖文件

| 文件路径 | 依赖内容 |
|---------|---------|
| `src/utils/envUtils.ts` | `isEnvTruthy()` - 环境变量布尔值解析 |

### 被调用方

| 文件路径 | 使用场景 |
|---------|---------|
| `src/utils/model/model.ts` | 默认模型选择、遗留模型重映射 |
| `src/utils/model/modelStrings.ts` | 模型字符串初始化 |
| `src/utils/model/modelOptions.ts` | 模型选项构建 |
| `src/utils/model/bedrock.ts` | Bedrock 特定逻辑 |
| `src/utils/model/modelCapabilities.ts` | 能力获取资格检查 |
| `src/utils/model/modelSupportOverrides.ts` | 3P 能力覆盖检查 |
| `src/utils/model/validateModel.ts` | 3P 回退建议 |
| `src/utils/model/deprecation.ts` | 退役日期获取 |
| `src/utils/auth.ts` | Anthropic 认证启用检查 |
| `src/services/api/client.ts` | API 客户端配置 |
| 分析系统 | 提供商统计 |

## 依赖与外部交互

### 环境变量

| 变量 | 用途 |
|-----|------|
| `CLAUDE_CODE_USE_BEDROCK` | 启用 AWS Bedrock 提供商 |
| `CLAUDE_CODE_USE_VERTEX` | 启用 Google Cloud Vertex AI 提供商 |
| `CLAUDE_CODE_USE_FOUNDRY` | 启用 Azure AI Foundry 提供商 |
| `ANTHROPIC_BASE_URL` | 自定义 API 基础 URL |
| `USER_TYPE` | 用户类型（`ant` 为内部用户） |

### 环境变量值处理

使用 `isEnvTruthy()` 解析环境变量：
- `"true"`, `"1"`, `"yes"` → `true`
- `"false"`, `"0"`, `"no"`, 未设置 → `false`
- 其他值 → 根据具体实现（通常视为 `false`）

### 使用模式

```typescript
// 条件分支模式
if (getAPIProvider() === 'bedrock') {
  // Bedrock 特定逻辑
} else if (getAPIProvider() === 'vertex') {
  // Vertex 特定逻辑
}

// 3P 检测模式
const is3P = getAPIProvider() !== 'firstParty'

// firstParty 验证模式
if (getAPIProvider() === 'firstParty' && isFirstPartyAnthropicBaseUrl()) {
  // 确定是官方 Anthropic API
}
```

## 风险、边界与改进建议

### 风险点

1. **环境变量冲突**: 同时设置多个提供商环境变量时，优先级顺序可能不符合用户预期

2. **大小写敏感**: 环境变量值检查使用 `isEnvTruthy`，但变量名本身大小写敏感

3. **URL 解析失败**: `isFirstPartyAnthropicBaseUrl` 在 URL 无效时返回 `false`，可能导致误判

4. **Staging 环境限制**: `api-staging.anthropic.com` 仅对 `USER_TYPE=ant` 用户开放，外部用户无法使用

### 边界情况

| 场景 | 行为 |
|-----|------|
| 所有提供商变量都设置 | 按优先级返回第一个匹配的（Bedrock > Vertex > Foundry > firstParty） |
| 变量值为空字符串 | `isEnvTruthy('')` → `false`，视为未设置 |
| `ANTHROPIC_BASE_URL` 包含路径 | 使用 `URL.host` 提取主机名，忽略路径 |
| `ANTHROPIC_BASE_URL` 无效 | `isFirstPartyAnthropicBaseUrl()` 返回 `false` |
| 非 ant 用户使用 staging | `isFirstPartyAnthropicBaseUrl()` 返回 `false` |

### 改进建议

1. **互斥验证**: 检测多个提供商变量同时设置时发出警告

```typescript
export function getAPIProvider(): APIProvider {
  const bedrock = isEnvTruthy(process.env.CLAUDE_CODE_USE_BEDROCK)
  const vertex = isEnvTruthy(process.env.CLAUDE_CODE_USE_VERTEX)
  const foundry = isEnvTruthy(process.env.CLAUDE_CODE_USE_FOUNDRY)
  
  const enabled = [bedrock, vertex, foundry].filter(Boolean).length
  if (enabled > 1) {
    logWarning('Multiple API provider flags set. Using priority: Bedrock > Vertex > Foundry > firstParty')
  }
  
  // ... 原有逻辑
}
```

2. **配置验证**: 提供 CLI 命令验证提供商配置是否正确

3. **动态切换**: 支持运行时切换提供商（当前需要重启应用）

4. **端口支持**: `isFirstPartyAnthropicBaseUrl` 当前只检查 host，如果需要支持非标准端口，应包含端口检查

5. **文档增强**: 明确说明环境变量优先级和互斥性

6. **类型安全**: 考虑使用更严格的类型检查，避免字符串字面量错误

```typescript
// 使用 const assertion 增强类型安全
const API_PROVIDERS = ['firstParty', 'bedrock', 'vertex', 'foundry'] as const
type APIProvider = typeof API_PROVIDERS[number]
```
