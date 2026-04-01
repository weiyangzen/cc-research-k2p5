# bedrock.ts 研究文档

## 场景与职责

`bedrock.ts` 是 Claude Code 对 AWS Bedrock 服务的集成模块，负责：

1. **Bedrock 推理配置文件管理**：获取和缓存可用的推理配置文件列表
2. **Bedrock 客户端创建**：创建配置正确的 Bedrock 和 BedrockRuntime 客户端
3. **跨区域推理支持**：处理跨区域推理前缀（如 `us.`、`eu.`、`apac.`、`global`）
4. **模型 ID 解析**：从 ARN 中提取模型 ID，处理各种 Bedrock 特定的标识符格式
5. **IAM 认证集成**：支持 AWS 凭证刷新和无认证模式

## 功能点目的

### 1. 推理配置文件获取
- `getBedrockInferenceProfiles()`: 获取用户账户可用的 Bedrock 推理配置文件
  - 使用 AWS SDK 的 `ListInferenceProfilesCommand`
  - 过滤 Anthropic 模型
  - 使用 `lodash-es/memoize` 缓存结果

### 2. 客户端创建
- `createBedrockClient()`: 创建 Bedrock 控制平面客户端
- `createBedrockRuntimeClient()`: 创建 Bedrock Runtime 客户端（用于实际推理）
  - 支持代理配置
  - 支持无认证模式（用于测试）
  - 支持自定义端点（`ANTHROPIC_BEDROCK_BASE_URL`）

### 3. 推理配置文件解析
- `getInferenceProfileBackingModel()`: 获取推理配置文件背后的实际模型
  - 用于成本计算
  - 提取 ARN 中的模型名称

### 4. 跨区域推理支持
- `getBedrockRegionPrefix()`: 从模型 ID 提取区域前缀
- `applyBedrockRegionPrefix()`: 应用区域前缀到模型 ID
- `extractModelIdFromArn()`: 从 ARN 提取模型/推理配置文件 ID

### 5. 基础模型检测
- `isFoundationModel()`: 检查模型 ID 是否为基础模型格式

## 具体技术实现

### 推理配置文件获取流程

```typescript
export const getBedrockInferenceProfiles = memoize(async function (): Promise<string[]> {
  const [client, { ListInferenceProfilesCommand }] = await Promise.all([
    createBedrockClient(),
    import('@aws-sdk/client-bedrock'),
  ])
  
  // 分页获取所有配置文件
  do {
    const command = new ListInferenceProfilesCommand({
      ...(nextToken && { nextToken }),
      typeEquals: 'SYSTEM_DEFINED',  // 仅获取系统定义的推理配置文件
    })
    const response = await client.send(command)
    // ...
  } while (nextToken)
  
  // 过滤 Anthropic 模型并返回 inferenceProfileId 列表
  return allProfiles
    .filter(profile => profile.inferenceProfileId?.includes('anthropic'))
    .map(profile => profile.inferenceProfileId)
    .filter(Boolean) as string[]
})
```

### 客户端配置

```typescript
async function createBedrockClient() {
  const region = getAWSRegion()  // 从环境变量获取，默认 us-east-1
  const skipAuth = isEnvTruthy(process.env.CLAUDE_CODE_SKIP_BEDROCK_AUTH)
  
  const clientConfig = {
    region,
    ...(process.env.ANTHROPIC_BEDROCK_BASE_URL && {
      endpoint: process.env.ANTHROPIC_BEDROCK_BASE_URL,
    }),
    ...(await getAWSClientProxyConfig()),
    ...(skipAuth && {
      // 无认证模式配置：强制 HTTP/1.1，使用 NoAuthSigner
      requestHandler: new NodeHttpHandler(),
      httpAuthSchemes: [{
        schemeId: 'smithy.api#noAuth',
        identityProvider: () => async () => ({}),
        signer: new NoAuthSigner(),
      }],
      httpAuthSchemeProvider: () => [{ schemeId: 'smithy.api#noAuth' }],
    }),
  }
  
  // 添加 AWS 凭证（如果不是无认证模式且不使用 Bearer Token）
  if (!skipAuth && !process.env.AWS_BEARER_TOKEN_BEDROCK) {
    const cachedCredentials = await refreshAndGetAwsCredentials()
    if (cachedCredentials) {
      clientConfig.credentials = {
        accessKeyId: cachedCredentials.accessKeyId,
        secretAccessKey: cachedCredentials.secretAccessKey,
        sessionToken: cachedCredentials.sessionToken,
      }
    }
  }
  
  return new BedrockClient(clientConfig)
}
```

### 跨区域推理前缀处理

```typescript
const BEDROCK_REGION_PREFIXES = ['us', 'eu', 'apac', 'global'] as const

export function getBedrockRegionPrefix(modelId: string): BedrockRegionPrefix | undefined {
  // 先从 ARN 提取有效的模型 ID
  const effectiveModelId = extractModelIdFromArn(modelId)
  
  // 检查是否以 {prefix}.anthropic. 开头
  for (const prefix of BEDROCK_REGION_PREFIXES) {
    if (effectiveModelId.startsWith(`${prefix}.anthropic.`)) {
      return prefix
    }
  }
  return undefined
}

export function applyBedrockRegionPrefix(modelId: string, prefix: BedrockRegionPrefix): string {
  // 如果已有不同前缀，替换它
  const existingPrefix = getBedrockRegionPrefix(modelId)
  if (existingPrefix) {
    return modelId.replace(`${existingPrefix}.`, `${prefix}.`)
  }
  
  // 如果是基础模型（anthropic.*），添加前缀
  if (isFoundationModel(modelId)) {
    return `${prefix}.${modelId}`
  }
  
  // 非 Bedrock 模型格式，原样返回
  return modelId
}
```

## 关键代码路径与文件引用

### 导出函数
| 函数 | 行号 | 用途 |
|------|------|------|
| `getBedrockInferenceProfiles` | 7-41 | 获取推理配置文件列表 |
| `findFirstMatch` | 43-48 | 在配置文件中查找匹配项 |
| `createBedrockRuntimeClient` | 96-139 | 创建 Runtime 客户端 |
| `getInferenceProfileBackingModel` | 141-176 | 获取配置文件背后的模型 |
| `isFoundationModel` | 178-183 | 检测基础模型 |
| `extractModelIdFromArn` | 199-208 | 从 ARN 提取模型 ID |
| `getBedrockRegionPrefix` | 222-235 | 提取区域前缀 |
| `applyBedrockRegionPrefix` | 248-265 | 应用区域前缀 |

### 依赖导入
| 导入 | 来源 | 用途 |
|------|------|------|
| `memoize` | `lodash-es/memoize.js` | 缓存推理配置文件列表 |
| `refreshAndGetAwsCredentials` | `../auth.js` | AWS 凭证刷新 |
| `getAWSRegion`, `isEnvTruthy` | `../envUtils.js` | 获取 AWS 区域 |
| `logError` | `../log.js` | 错误日志 |
| `getAWSClientProxyConfig` | `../proxy.js` | 代理配置 |

### 调用方
- `src/utils/model/modelStrings.ts` - 获取 Bedrock 模型字符串
- `src/utils/model/agent.ts` - 处理跨区域前缀继承
- `src/services/api/client.ts` - 创建 Bedrock 客户端

## 依赖与外部交互

### 与 AWS SDK 的交互
- `@aws-sdk/client-bedrock`: 控制平面操作（ListInferenceProfiles、GetInferenceProfile）
- `@aws-sdk/client-bedrock-runtime`: 运行时操作（InvokeModel、Converse）
- `@smithy/node-http-handler`: HTTP 处理程序
- `@smithy/core`: 认证相关

### 与认证系统的交互
- `refreshAndGetAwsCredentials()`: 获取 AWS 凭证
- `AWS_BEARER_TOKEN_BEDROCK`: Bearer Token 认证模式
- `CLAUDE_CODE_SKIP_BEDROCK_AUTH`: 无认证模式（测试用）

### 环境变量
| 变量 | 用途 |
|------|------|
| `AWS_REGION` / `AWS_DEFAULT_REGION` | AWS 区域 |
| `ANTHROPIC_BEDROCK_BASE_URL` | 自定义 Bedrock 端点 |
| `CLAUDE_CODE_SKIP_BEDROCK_AUTH` | 跳过认证（测试） |
| `AWS_BEARER_TOKEN_BEDROCK` | Bearer Token 认证 |

## 风险、边界与改进建议

### 风险点

1. **凭证刷新失败**
   - `refreshAndGetAwsCredentials` 可能失败
   - 当前实现会抛出错误，可能导致整个客户端创建失败
   - 建议添加降级处理

2. **推理配置文件缓存**
   - 使用 `memoize` 永久缓存
   - 如果用户 AWS 配置变更，需要重启 Claude Code 才能生效
   - 建议添加缓存过期机制

3. **跨区域前缀冲突**
   - `applyBedrockRegionPrefix` 会替换现有前缀
   - 如果用户显式选择了特定区域，可能被意外覆盖

4. **ARN 解析脆弱性**
   - `extractModelIdFromArn` 使用简单的字符串操作
   - 如果 AWS 变更 ARN 格式，可能导致解析失败

### 边界情况

1. **无可用推理配置文件**
   - 返回空数组
   - 调用方（modelStrings.ts）会回退到硬编码配置

2. **代理配置**
   - `getAWSClientProxyConfig()` 返回的代理配置可能为 undefined
   - 客户端配置使用 spread 操作符处理

3. **无认证模式**
   - 强制使用 HTTP/1.1（代理服务器可能不支持 HTTP/2）
   - 使用 `NoAuthSigner` 跳过签名

### 改进建议

1. **添加缓存过期**
   ```typescript
   // 使用带 TTL 的 memoize
   export const getBedrockInferenceProfiles = memoizeWithTTL(async function() {
     // ...
   }, 5 * 60 * 1000)  // 5 分钟缓存
   ```

2. **增强 ARN 解析**
   ```typescript
   // 使用正则表达式验证 ARN 格式
   const ARN_REGEX = /^arn:aws:bedrock:[a-z0-9-]+:\d+:(foundation-model|inference-profile)\/(.+)$/
   ```

3. **添加重试逻辑**
   ```typescript
   // 对 AWS API 调用添加指数退避重试
   const MAX_RETRIES = 3
   for (let i = 0; i < MAX_RETRIES; i++) {
     try {
       return await client.send(command)
     } catch (e) {
       if (i === MAX_RETRIES - 1) throw e
       await sleep(Math.pow(2, i) * 1000)
     }
   }
   ```

4. **改进错误处理**
   - 区分 AWS 凭证错误、网络错误、权限错误
   - 提供更友好的错误消息

5. **支持更多区域前缀**
   - 当前仅支持 `us`、`eu`、`apac`、`global`
   - AWS 可能添加新区域，需要动态获取
