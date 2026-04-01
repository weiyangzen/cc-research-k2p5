# client.ts 深度研究文档

## 场景与职责

`client.ts` 是 Claude Code 与 Anthropic API 交互的核心客户端工厂模块。它负责根据配置创建并配置不同类型的 Anthropic SDK 客户端实例，支持多种部署模式：

1. **直接 API 访问**（First Party）：使用 Anthropic 官方 API
2. **AWS Bedrock**：通过 AWS Bedrock 托管服务访问 Claude
3. **Azure Foundry**：通过 Microsoft Azure AI Foundry 访问
4. **Vertex AI**：通过 Google Cloud Vertex AI 访问

该模块是 API 调用的入口点，所有与 Claude 模型的交互都需要通过 `getAnthropicClient()` 获取的客户端实例进行。

## 功能点目的

### 1. 多平台客户端创建

根据环境变量配置自动选择并创建对应平台的客户端：

| 环境变量 | 平台 | 说明 |
|---------|------|------|
| `CLAUDE_CODE_USE_BEDROCK` | AWS Bedrock | 使用 AWS 凭证访问 |
| `CLAUDE_CODE_USE_FOUNDRY` | Azure Foundry | 支持 API Key 或 Azure AD 认证 |
| `CLAUDE_CODE_USE_VERTEX` | Vertex AI | 使用 GCP 凭证访问 |
| 无（默认） | 直接 API | 使用 ANTHROPIC_API_KEY 或 OAuth |

### 2. 认证管理

- **OAuth 支持**：`isClaudeAISubscriber()` 判断是否为订阅用户，使用 OAuth token
- **API Key 支持**：从环境变量或 apiKeyHelper 获取
- **AWS 凭证**：支持自动刷新和 Bearer Token 认证
- **Azure AD**：使用 `DefaultAzureCredential` 支持多种认证方式
- **GCP 凭证**：通过 `google-auth-library` 管理

### 3. 请求头管理

自动注入关键请求头：
- `x-app`: 'cli' - 标识 CLI 应用
- `User-Agent`: 自定义 User-Agent
- `X-Claude-Code-Session-Id`: 会话追踪
- `x-claude-remote-container-id`: 远程容器标识
- `x-claude-remote-session-id`: 远程会话标识
- `x-client-app`: SDK 消费者标识
- `x-anthropic-additional-protection`: 额外保护（可选）
- `x-client-request-id`: 客户端请求 ID（用于超时关联）

### 4. 自定义请求头支持

通过 `ANTHROPIC_CUSTOM_HEADERS` 环境变量支持自定义请求头，格式为 curl 风格（`Name: Value`），支持多行。

## 具体技术实现

### 核心函数：`getAnthropicClient`

```typescript
export async function getAnthropicClient({
  apiKey,
  maxRetries,
  model,
  fetchOverride,
  source,
}: {
  apiKey?: string
  maxRetries: number
  model?: string
  fetchOverride?: ClientOptions['fetch']
  source?: string
}): Promise<Anthropic>
```

**执行流程：**
1. 构建默认请求头（包含会话信息、User-Agent 等）
2. 检查并刷新 OAuth token（如需要）
3. 配置 API Key 头（非订阅用户）
4. 根据环境变量选择客户端类型
5. 返回配置好的客户端实例

### AWS Bedrock 客户端创建

```typescript
if (isEnvTruthy(process.env.CLAUDE_CODE_USE_BEDROCK)) {
  const { AnthropicBedrock } = await import('@anthropic-ai/bedrock-sdk')
  const awsRegion = ... // 支持模型特定的区域覆盖
  const bedrockArgs = {
    ...ARGS,
    awsRegion,
    // 支持 skipAuth 和 Bearer Token 认证
  }
  return new AnthropicBedrock(bedrockArgs) as unknown as Anthropic
}
```

**关键特性：**
- 支持 `ANTHROPIC_SMALL_FAST_MODEL_AWS_REGION` 为特定模型指定区域
- 支持 `AWS_BEARER_TOKEN_BEDROCK` Bearer Token 认证
- 支持 `CLAUDE_CODE_SKIP_BEDROCK_AUTH` 跳过认证（测试/代理场景）

### Azure Foundry 客户端创建

```typescript
if (isEnvTruthy(process.env.CLAUDE_CODE_USE_FOUNDRY)) {
  const { AnthropicFoundry } = await import('@anthropic-ai/foundry-sdk')
  // 优先使用 ANTHROPIC_FOUNDRY_API_KEY
  // 否则使用 DefaultAzureCredential
  const azureADTokenProvider = ...
  return new AnthropicFoundry(foundryArgs) as unknown as Anthropic
}
```

**认证优先级：**
1. `ANTHROPIC_FOUNDRY_API_KEY` - API Key 认证
2. `CLAUDE_CODE_SKIP_FOUNDRY_AUTH` - 跳过认证（测试/代理）
3. `DefaultAzureCredential` - Azure AD 认证（支持环境变量、托管身份、Azure CLI 等）

### Vertex AI 客户端创建

```typescript
if (isEnvTruthy(process.env.CLAUDE_CODE_USE_VERTEX)) {
  const [{ AnthropicVertex }, { GoogleAuth }] = await Promise.all([
    import('@anthropic-ai/vertex-sdk'),
    import('google-auth-library'),
  ])
  // 支持项目 ID 回退，避免元数据服务器 12 秒超时
  const googleAuth = new GoogleAuth({
    scopes: ['https://www.googleapis.com/auth/cloud-platform'],
    // 仅在无其他配置时使用 ANTHROPIC_VERTEX_PROJECT_ID
  })
  return new AnthropicVertex(vertexArgs) as unknown as Anthropic
}
```

**项目 ID 发现优先级（与 google-auth-library 一致）：**
1. 环境变量（`GCLOUD_PROJECT`, `GOOGLE_CLOUD_PROJECT` 等）
2. 凭证文件（服务账号 JSON、ADC 文件）
3. gcloud 配置
4. `ANTHROPIC_VERTEX_PROJECT_ID`（最后回退）

### 直接 API 客户端创建

```typescript
const clientConfig: ConstructorParameters<typeof Anthropic>[0] = {
  apiKey: isClaudeAISubscriber() ? null : apiKey || getAnthropicApiKey(),
  authToken: isClaudeAISubscriber()
    ? getClaudeAIOAuthTokens()?.accessToken
    : undefined,
  // 支持 staging OAuth 的 baseURL 覆盖
  ...(process.env.USER_TYPE === 'ant' && isEnvTruthy(process.env.USE_STAGING_OAUTH)
    ? { baseURL: getOauthConfig().BASE_API_URL }
    : {}),
  ...ARGS,
}
return new Anthropic(clientConfig)
```

### 自定义 Fetch 包装器：`buildFetch`

```typescript
function buildFetch(
  fetchOverride: ClientOptions['fetch'],
  source: string | undefined,
): ClientOptions['fetch']
```

**功能：**
- 仅在第一方 API 且使用官方 base URL 时注入 `x-client-request-id`
- 记录 API 请求路径和请求 ID 用于调试
- 支持请求源追踪（`source` 参数）

### 调试日志记录器：`createStderrLogger`

当 `isDebugToStdErr()` 返回 true 时，创建将 SDK 日志输出到 stderr 的记录器：
- `[Anthropic SDK ERROR]`
- `[Anthropic SDK WARN]`
- `[Anthropic SDK INFO]`
- `[Anthropic SDK DEBUG]`

## 关键代码路径与文件引用

### 依赖文件

| 文件 | 用途 |
|------|------|
| `src/utils/auth.js` | OAuth token 管理、API Key 获取、AWS/GCP 凭证刷新 |
| `src/utils/http.js` | User-Agent 生成 |
| `src/utils/model/model.js` | 模型配置（如 `getSmallFastModel()`） |
| `src/utils/model/providers.js` | API 提供商检测 |
| `src/utils/proxy.js` | 代理配置 |
| `src/bootstrap/state.js` | 会话状态（`getSessionId()`, `getIsNonInteractiveSession()`） |
| `src/constants/oauth.js` | OAuth 配置（`getOauthConfig()`） |
| `src/utils/debug.js` | 调试日志（`isDebugToStdErr()`, `logForDebugging()`） |
| `src/utils/envUtils.js` | 环境变量工具（`isEnvTruthy()`, `getAWSRegion()`, `getVertexRegionForModel()`） |

### 被调用方

| 文件 | 调用方式 |
|------|---------|
| `src/services/api/claude.ts` | `import { CLIENT_REQUEST_ID_HEADER, getAnthropicClient } from './client.js'` |
| `src/services/oauth/auth-code-listener.ts` | `import { getAnthropicClient } from '../api/client.js'` |
| `src/services/oauth/index.ts` | `import { getAnthropicClient } from '../api/client.js'` |
| `src/services/mcp/claudeai.ts` | `import { getAnthropicClient } from '../api/client.js'` |
| `src/services/mcp/useManageMCPConnections.ts` | `import { getAnthropicClient } from '../api/client.js'` |

## 依赖与外部交互

### 外部依赖包

| 包名 | 用途 |
|------|------|
| `@anthropic-ai/sdk` | Anthropic 官方 SDK |
| `@anthropic-ai/bedrock-sdk` | AWS Bedrock SDK |
| `@anthropic-ai/foundry-sdk` | Azure Foundry SDK |
| `@anthropic-ai/vertex-sdk` | Vertex AI SDK |
| `@azure/identity` | Azure AD 认证 |
| `google-auth-library` | GCP 认证 |

### 环境变量依赖

**认证相关：**
- `ANTHROPIC_API_KEY` - 直接 API 认证
- `ANTHROPIC_AUTH_TOKEN` - Bearer token 认证
- `AWS_BEARER_TOKEN_BEDROCK` - Bedrock Bearer 认证
- `ANTHROPIC_FOUNDRY_API_KEY` - Foundry API Key
- `ANTHROPIC_FOUNDRY_RESOURCE` / `ANTHROPIC_FOUNDRY_BASE_URL` - Foundry 配置
- `ANTHROPIC_VERTEX_PROJECT_ID` - Vertex 项目 ID

**平台选择：**
- `CLAUDE_CODE_USE_BEDROCK`
- `CLAUDE_CODE_USE_FOUNDRY`
- `CLAUDE_CODE_USE_VERTEX`

**配置：**
- `ANTHROPIC_SMALL_FAST_MODEL_AWS_REGION` - Bedrock 特定模型区域
- `VERTEX_REGION_*` - 各模型 Vertex 区域
- `CLOUD_ML_REGION` - Vertex 默认区域
- `AWS_REGION` / `AWS_DEFAULT_REGION` - AWS 区域
- `ANTHROPIC_BASE_URL` - API base URL
- `API_TIMEOUT_MS` - 请求超时
- `CLAUDE_CODE_ADDITIONAL_PROTECTION` - 额外保护头
- `ANTHROPIC_CUSTOM_HEADERS` - 自定义请求头
- `CLAUDE_CODE_SKIP_BEDROCK_AUTH` / `CLAUDE_CODE_SKIP_FOUNDRY_AUTH` / `CLAUDE_CODE_SKIP_VERTEX_AUTH` - 跳过认证

**运行时：**
- `CLAUDE_CODE_CONTAINER_ID`
- `CLAUDE_CODE_REMOTE_SESSION_ID`
- `CLAUDE_AGENT_SDK_CLIENT_APP`
- `USER_TYPE` - 'ant' 或 'external'
- `USE_STAGING_OAUTH`

## 风险、边界与改进建议

### 已知风险

1. **类型安全**：返回类型使用 `as unknown as Anthropic` 强制转换，因为 Bedrock/Foundry/Vertex SDK 不完全兼容标准 Anthropic SDK 类型
2. **GoogleAuth 缓存**：TODO 注释指出每次调用都创建新的 `GoogleAuth` 实例，可能导致重复认证流程
3. **项目 ID 回退风险**：当使用 `ANTHROPIC_VERTEX_PROJECT_ID` 作为最后回退时，如果认证项目与 API 目标项目不一致，可能导致计费/审计问题

### 边界情况

1. **元数据服务器超时**：在 GCP 外部运行时，google-auth-library 可能尝试访问 GCE 元数据服务器导致 12 秒超时。代码通过检查环境变量和凭证文件路径来避免此问题
2. **并发认证刷新**：OAuth token 刷新在 `checkAndRefreshOAuthTokenIfNeeded()` 中处理，但需要确保并发调用不会导致重复刷新
3. **自定义请求头解析**：使用简单的字符串分割而非正则，避免回溯问题，但可能无法处理所有边缘情况

### 改进建议

1. **GoogleAuth 缓存**：实现 `GoogleAuth` 实例缓存，同时妥善处理凭证刷新和环境变量变化
2. **请求头验证**：添加自定义请求头格式验证，提供更清晰的错误信息
3. **认证失败降级**：在 OAuth token 失效时，考虑自动降级到 API Key（如果可用）
4. **区域配置统一**：当前各平台区域配置分散在不同环境变量，可考虑统一配置格式
5. **健康检查**：添加客户端创建后的连接健康检查，提前发现认证/配置问题
6. **指标收集**：添加客户端创建成功率、认证刷新频率等指标
