# managedEnv.ts 研究文档

## 场景与职责

`managedEnv.ts` 是 Claude Code 的环境变量管理核心模块，负责安全地应用来自各种配置源（settings.json、CLI flags、托管策略等）的环境变量。其设计目标是：

1. **安全分层**：在信任建立前只应用"安全"的环境变量，防止恶意项目配置窃取数据或重定向流量
2. **来源隔离**：区分用户设置、项目设置、策略设置等不同来源的优先级和信任级别
3. **主机保护**：当 Claude Desktop 等主机管理推理路由时，防止用户设置覆盖主机的提供商配置

该模块在应用启动时（`init.ts`）和信任对话框确认后被调用，是安全模型的关键组成部分。

## 功能点目的

### 1. 两阶段环境变量应用

| 阶段 | 函数 | 调用时机 | 应用范围 |
|------|------|----------|----------|
| 安全阶段 | `applySafeConfigEnvironmentVariables()` | 启动时（信任前） | 仅安全变量（SAFE_ENV_VARS）+ 可信来源 |
| 完整阶段 | `applyConfigEnvironmentVariables()` | 信任确认后 | 所有变量（除主机保护变量外） |

### 2. 环境变量过滤链

```
filterSettingsEnv(env)
  ├─ withoutSSHTunnelVars(env)        # 保护 SSH 隧道认证变量
  ├─ withoutHostManagedProviderVars(env)  # 主机管理模式下保护提供商变量
  └─ withoutCcdSpawnEnvKeys(env)      # CCD 模式下保护启动时环境变量
```

### 3. 可信来源白名单

```typescript
const TRUSTED_SETTING_SOURCES = [
  'userSettings',    // ~/.claude/settings.json
  'flagSettings',    // --settings CLI flag
  'policySettings',  // 企业托管策略
] as const
```

**注意**：`projectSettings` 和 `localSettings` 被排除，因为它们位于项目目录内，可能被恶意提交。

## 具体技术实现

### SSH 隧道保护（withoutSSHTunnelVars）

当 `ANTHROPIC_UNIX_SOCKET` 存在时（表示通过 SSH 隧道连接），剥离以下变量：
- `ANTHROPIC_UNIX_SOCKET`
- `ANTHROPIC_BASE_URL`
- `ANTHROPIC_API_KEY`
- `ANTHROPIC_AUTH_TOKEN`
- `CLAUDE_CODE_OAUTH_TOKEN`

**目的**：防止远程 `~/.claude/settings.env` 覆盖本地代理配置。

### 主机管理模式保护（withoutHostManagedProviderVars）

当 `CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST` 为真时，过滤所有提供商相关变量：
- 提供商选择（BEDROCK、VERTEX、FOUNDRY）
- 端点配置（BASE_URL、PROJECT_ID）
- 认证信息（API_KEY、AUTH_TOKEN、OAUTH_TOKEN）
- 模型默认值

**目的**：防止用户的 `~/.claude/settings.json` 覆盖 Claude Desktop 等主机的路由配置。

### CCD 启动环境保护（withoutCcdSpawnEnvKeys）

在 Claude Code Desktop (CCD) 模式下：
1. 首次调用时捕获 `process.env` 的所有键（`ccdSpawnEnvKeys`）
2. 后续设置来源的环境变量如果键在 `ccdSpawnEnvKeys` 中，则被过滤

**目的**：保护主机的操作变量（如 `OTEL_LOGS_EXPORTER`）不被覆盖，防止破坏 stdio JSON-RPC 传输。

### 应用顺序

```typescript
// 1. 全局配置（~/.claude.json）
Object.assign(process.env, filterSettingsEnv(getGlobalConfig().env))

// 2. 可信来源（policySettings 最后，优先级最高）
for (source of TRUSTED_SETTING_SOURCES) {
  if (source !== 'policySettings') {
    Object.assign(process.env, filterSettingsEnv(getSettingsForSource(source)?.env))
  }
}

// 3. 计算远程托管设置资格（依赖前面的环境变量）
isRemoteManagedSettingsEligible()

// 4. 策略设置（最高优先级）
Object.assign(process.env, filterSettingsEnv(getSettingsForSource('policySettings')?.env))

// 5. 合并设置中的安全变量（projectSettings 等）
const settingsEnv = filterSettingsEnv(getSettings_DEPRECATED()?.env)
for ([key, value] of Object.entries(settingsEnv)) {
  if (SAFE_ENV_VARS.has(key.toUpperCase())) {
    process.env[key] = value
  }
}
```

## 关键代码路径与文件引用

### 核心实现
- `src/utils/managedEnv.ts` - 主要实现（199行）
- `src/utils/managedEnvConstants.ts` - 安全变量白名单和提供商变量定义

### 调用方
- `src/entrypoints/init.ts:74` - 启动时调用 `applySafeConfigEnvironmentVariables()`
- `src/entrypoints/init.ts:269` - 远程设置加载后调用 `applyConfigEnvironmentVariables()`
- `src/main.tsx:1965, 2573, 2593` - 信任确认后调用
- `src/interactiveHelpers.tsx:184` - 交互式帮助
- `src/state/onChangeAppState.ts:165` - 应用状态变化时

### 依赖模块
- `src/utils/managedEnvConstants.ts` - `SAFE_ENV_VARS`、`isProviderManagedEnvVar`
- `src/utils/settings/settings.ts` - `getSettings_DEPRECATED()`、`getSettingsForSource()`
- `src/utils/settings/constants.ts` - `isSettingSourceEnabled()`
- `src/utils/envUtils.ts` - `isEnvTruthy()`
- `src/utils/config.ts` - `getGlobalConfig()`
- `src/services/remoteManagedSettings/syncCache.ts` - `isRemoteManagedSettingsEligible()`
- `src/utils/caCerts.ts` - `clearCACertsCache()`
- `src/utils/mtls.ts` - `clearMTLSCache()`
- `src/utils/proxy.ts` - `clearProxyCache()`、`configureGlobalAgents()`

## 依赖与外部交互

### 配置系统交互

```
managedEnv.ts
  ├─ 读取: settings/settings.ts (获取各来源配置)
  ├─ 读取: config.ts (获取全局配置)
  ├─ 读取: settings/constants.ts (检查来源是否启用)
  ├─ 调用: remoteManagedSettings/syncCache.ts (计算资格)
  └─ 触发: caCerts.ts, mtls.ts, proxy.ts (清除缓存、重新配置)
```

### 安全模型位置

```
启动流程 (init.ts)
  ├─ enableConfigs()           # 启用配置系统
  ├─ applySafeConfigEnvironmentVariables()  # ← 安全阶段
  ├─ applyExtraCACertsFromConfig()          # 应用 CA 证书
  ├─ ...其他初始化...
  └─ 信任确认后
       └─ applyConfigEnvironmentVariables() # ← 完整阶段
```

## 风险、边界与改进建议

### 风险点

1. **TOCTOU 风险**：
   - `ccdSpawnEnvKeys` 在首次调用时捕获，如果此时环境被篡改，后续过滤可能失效
   - 建议：在模块加载时立即捕获，而不是延迟到首次调用

2. **大小写敏感问题**：
   - Windows 环境变量不区分大小写，但代码使用 `key.toUpperCase()` 匹配
   - 如果用户设置 `anthropic_api_key`（小写），可能绕过检查

3. **优先级混淆**：
   - 代码注释明确说明 "policySettings values are guaranteed to survive unchanged"
   - 但 `withoutHostManagedProviderVars` 会过滤所有来源的提供商变量

4. **缓存失效**：
   - `applyConfigEnvironmentVariables` 会清除 CA 证书、mTLS、代理缓存
   - 但如果在连接建立后调用，已有连接不会受影响

### 边界情况

1. **空环境对象**：`filterSettingsEnv(undefined)` 返回 `{}`，不会崩溃
2. **循环依赖**：`getSettingsForSource('policySettings')` 可能触发远程设置加载，依赖网络
3. **并发调用**：`memoize` 包装的 `init()` 确保只执行一次，但环境变量应用是同步的

### 改进建议

1. **强化大小写处理**：
   ```typescript
   // 在 Windows 上使用大小写不敏感的 Set
   const SAFE_ENV_VARS = process.platform === 'win32' 
     ? new CaseInsensitiveSet([...])
     : new Set([...])
   ```

2. **添加审计日志**：
   - 记录哪些环境变量被应用、被过滤
   - 帮助用户调试配置问题

3. **分离读取和应用**：
   - 当前直接修改 `process.env`，难以测试和回滚
   - 建议返回要应用的变更，由调用方决定何时应用

4. **支持环境变量撤销**：
   - 当前只能添加/覆盖，不能删除
   - 考虑支持 `VAR=`（空值）表示删除变量

5. **文档和错误提示**：
   - 当变量被过滤时，向用户显示原因
   - 例如："ANTHROPIC_API_KEY 被忽略，因为当前处于主机管理模式"
