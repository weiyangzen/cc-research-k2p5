# managedEnvConstants.ts 研究文档

## 场景与职责

`managedEnvConstants.ts` 是 `managedEnv.ts` 的配套常量模块，定义了环境变量安全策略的核心数据结构。它是 Claude Code 安全模型的"策略声明中心"，明确划分了：

1. **提供商管理变量**：控制推理路由（提供商选择、端点、认证、模型）
2. **安全变量白名单**：可在信任建立前应用的低风险变量
3. **危险 Shell 设置**：可能执行任意代码的设置项

该模块是安全审计的关键文件，任何对环境变量安全策略的修改都应在此集中定义。

## 功能点目的

### 1. 提供商管理变量（PROVIDER_MANAGED_ENV_VARS）

当 `CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST` 设置时，这些变量被过滤，防止用户配置覆盖主机路由决策。

**分类说明**：

| 类别 | 变量示例 | 目的 |
|------|----------|------|
| 提供商选择 | `CLAUDE_CODE_USE_BEDROCK`, `USE_VERTEX`, `USE_FOUNDRY` | 选择推理提供商 |
| 端点配置 | `ANTHROPIC_BASE_URL`, `BEDROCK_BASE_URL`, `VERTEX_BASE_URL` | API 端点覆盖 |
| 项目/资源 | `ANTHROPIC_VERTEX_PROJECT_ID`, `FOUNDRY_RESOURCE` | 云资源标识 |
| 区域路由 | `CLOUD_ML_REGION`, `VERTEX_REGION_CLAUDE_*` | 模型区域选择 |
| 认证 | `ANTHROPIC_API_KEY`, `AWS_BEARER_TOKEN_BEDROCK` | 各种认证令牌 |
| 模型默认 | `ANTHROPIC_MODEL`, `DEFAULT_*_MODEL` | 默认模型选择 |

### 2. 前缀匹配（PROVIDER_MANAGED_ENV_PREFIXES）

```typescript
const PROVIDER_MANAGED_ENV_PREFIXES = [
  'VERTEX_REGION_CLAUDE_',  // 每模型 Vertex 区域覆盖
]
```

**设计原因**：新模型发布时，只需添加新的 `VERTEX_REGION_CLAUDE_<MODEL>` 变量，无需修改代码。

### 3. 危险 Shell 设置（DANGEROUS_SHELL_SETTINGS）

```typescript
export const DANGEROUS_SHELL_SETTINGS = [
  'apiKeyHelper',      // 执行命令获取 API key
  'awsAuthRefresh',    // AWS 认证刷新命令
  'awsCredentialExport', // AWS 凭证导出
  'gcpAuthRefresh',    // GCP 认证刷新
  'otelHeadersHelper', // OTEL 头获取命令
  'statusLine',        // 状态栏命令
] as const
```

**注意**：这些设置项不在本模块中处理，而是在设置解析时进行安全检查。

### 4. 安全环境变量白名单（SAFE_ENV_VARS）

可在信任建立前应用的 90+ 个变量，包括：

**模型配置**：
- `ANTHROPIC_MODEL` - 默认模型
- `ANTHROPIC_DEFAULT_*_MODEL` - 各系列默认模型
- `CLAUDE_CODE_SUBAGENT_MODEL` - Sub-agent 模型

**功能开关**：
- `CLAUDE_CODE_USE_BEDROCK/VERTEX/FOUNDRY` - 提供商选择
- `CLAUDE_CODE_SKIP_*_AUTH` - 跳过认证
- `DISABLE_TELEMETRY`, `DISABLE_AUTOUPDATER` - 禁用功能

**Bash 工具限制**：
- `BASH_DEFAULT_TIMEOUT_MS`
- `BASH_MAX_TIMEOUT_MS`
- `BASH_MAX_OUTPUT_LENGTH`

**MCP 配置**：
- `MCP_TIMEOUT`, `MCP_TOOL_TIMEOUT`
- `MAX_MCP_OUTPUT_TOKENS`

**OTEL 配置**（部分）：
- `OTEL_EXPORTER_OTLP_HEADERS` - 安全（仅头信息）
- `OTEL_RESOURCE_ATTRIBUTES`
- 注意：`OTEL_EXPORTER_OTLP_ENDPOINT` 是危险的（可重定向遥测）

**AWS/GCP 配置**：
- `AWS_PROFILE`, `AWS_REGION`, `AWS_DEFAULT_REGION`
- 注意：`AWS_ACCESS_KEY_ID` 等凭证不在白名单中

## 具体技术实现

### 提供商变量检测

```typescript
export function isProviderManagedEnvVar(key: string): boolean {
  const upper = key.toUpperCase()
  return (
    PROVIDER_MANAGED_ENV_VARS.has(upper) ||
    PROVIDER_MANAGED_ENV_PREFIXES.some(p => upper.startsWith(p))
  )
}
```

**关键设计**：
- 统一转换为大写比较（环境变量大小写不敏感）
- 前缀匹配支持动态模型变量

### 安全变量分类原则

根据代码注释，以下类型的变量被视为**危险**（不在 SAFE_ENV_VARS 中）：

```
=== 重定向到攻击者控制的服务器 ===
- ANTHROPIC_BASE_URL, BEDROCK_BASE_URL, FOUNDRY_BASE_URL, VERTEX_BASE_URL
- HTTP_PROXY, HTTPS_PROXY, NO_PROXY
- OTEL_EXPORTER_OTLP_ENDPOINT, LOGS_ENDPOINT, METRICS_ENDPOINT

=== 信任攻击者控制的服务器 ===
- NODE_TLS_REJECT_UNAUTHORIZED
- NODE_EXTRA_CA_CERTS

=== 切换到攻击者控制的项目 ===
- ANTHROPIC_FOUNDRY_RESOURCE
- ANTHROPIC_API_KEY, ANTHROPIC_AUTH_TOKEN
- AWS_BEARER_TOKEN_BEDROCK
```

## 关键代码路径与文件引用

### 核心定义
- `src/utils/managedEnvConstants.ts` - 常量定义（191行）

### 主要消费者
- `src/utils/managedEnv.ts` - 环境变量应用逻辑
- `src/utils/managedEnv.ts:54` - `isProviderManagedEnvVar()` 调用
- `src/utils/managedEnv.ts:174` - `SAFE_ENV_VARS.has()` 检查

### 其他引用
- `src/components/ManagedSettingsSecurityDialog/utils.ts` - 安全对话框
- `src/commands/security-review.ts` - 安全审查命令

## 依赖与外部交互

### 无外部依赖

本模块是纯常量定义，不导入任何其他模块：
```typescript
// 文件开头无任何 import
```

### 导出内容

```typescript
export { isProviderManagedEnvVar }
export { DANGEROUS_SHELL_SETTINGS }
export { SAFE_ENV_VARS }
```

## 风险、边界与改进建议

### 风险点

1. **白名单维护负担**：
   - 90+ 个变量需要手动维护
   - 新功能添加时容易遗漏
   - 建议：添加自动化测试，检查新环境变量是否已分类

2. **前缀匹配性能**：
   - `isProviderManagedEnvVar` 每次调用都遍历前缀数组
   - 虽然数组很小（目前只有1个前缀），但可能被频繁调用
   - 建议：使用 Trie 树或编译时优化

3. **模型发布流程依赖**：
   - 注释 `@[MODEL LAUNCH]` 提醒开发者新模型需要检查
   - 但依赖人工检查，可能遗漏
   - 建议：将 VERTEX_REGION 前缀匹配自动化，新模型自动支持

4. **大小写一致性**：
   - 代码统一使用大写，但用户可能设置小写变量名
   - Windows 上环境变量不区分大小写，可能导致绕过

### 边界情况

1. **空值处理**：`SAFE_ENV_VARS.has(undefined)` 返回 `false`，安全
2. **特殊字符**：变量名中包含 `=` 或空格的非法情况未处理
3. **Unicode**：环境变量名通常限制为 ASCII，但未显式验证

### 改进建议

1. **自动化分类检查**：
   ```typescript
   // 在测试中添加
   test('all env vars are classified', () => {
     const allVars = extractEnvVarsFromCodebase()
     const classified = [...SAFE_ENV_VARS, ...PROVIDER_MANAGED_ENV_VARS]
     const unclassified = allVars.filter(v => !classified.includes(v))
     expect(unclassified).toBe([])
   })
   ```

2. **分层安全模型**：
   - 当前只有"安全"和"危险"两类
   - 建议增加"需要确认"类别，首次使用时提示用户

3. **文档生成**：
   - 从代码自动生成环境变量文档
   - 包括每个变量的用途、安全级别、示例值

4. **运行时验证**：
   - 对于关键变量（如 BASE_URL），验证格式是否合法
   - 防止 `ANTHROPIC_BASE_URL=evil.com` 这样的明显恶意值

5. **模型变量自动生成**：
   ```typescript
   // 从模型定义自动生成 VERTEX_REGION 变量
   const MODELS = ['CLAUDE_3_5_SONNET', 'CLAUDE_3_7_SONNET', ...]
   const VERTEX_REGION_VARS = new Set(
     MODELS.map(m => `VERTEX_REGION_${m}`)
   )
   ```

6. **安全审计日志**：
   - 记录哪些变量被过滤、为什么被过滤
   - 帮助用户理解配置不生效的原因
