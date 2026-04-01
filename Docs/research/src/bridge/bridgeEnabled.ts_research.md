# bridgeEnabled.ts 研究文档

## 场景与职责

`bridgeEnabled.ts` 是 Claude Code CLI 中 Remote Control（远程控制）功能的特性开关和权限校验中心模块。它负责在运行时判断当前用户是否有权使用 Remote Control 功能，并提供详细的禁用原因诊断信息。

该模块位于 Bridge 架构的准入控制层，是用户能否使用 `/remote-control` 命令或 `claude remote-control` 命令的第一道闸门。

## 功能点目的

### 1. 基础功能开关
- **`isBridgeEnabled()`**: 非阻塞检查 Remote Control 是否启用（用于 UI 渲染等高频场景）
- **`isBridgeEnabledBlocking()`**: 阻塞检查，支持 GrowthBook 缓存未命中时的服务端获取（用于权限门控）

### 2. 禁用原因诊断
- **`getBridgeDisabledReason()`**: 返回用户友好的禁用原因说明，或 null 表示已启用
  - 需要 claude.ai 订阅
  - 需要完整 scope 登录令牌（排除 setup-token 和 env var token）
  - 需要组织信息
  - 功能未对账户启用

### 3. V2 功能开关
- **`isEnvLessBridgeEnabled()`**: 检查是否启用无环境变量（v2）REPL bridge 路径
- **`isCseShimEnabled()`**: 控制 `cse_*` → `session_*` 客户端 ID 转换 shim

### 4. 版本兼容性检查
- **`checkBridgeMinVersion()`**: 检查当前 CLI 版本是否满足 v1（env-based）Remote Control 的最低版本要求

### 5. 自动连接默认配置
- **`getCcrAutoConnectDefault()`**: 获取 `remoteControlAtStartup` 的默认值（基于 CCR_AUTO_CONNECT 构建标志和 GrowthBook gate）

### 6. 镜像模式开关
- **`isCcrMirrorEnabled()`**: 检查是否启用 CCR 镜像模式（每个本地会话生成一个出站 Remote Control 会话）

## 具体技术实现

### 关键数据结构

```typescript
// 无显式接口，关键函数签名：

function isBridgeEnabled(): boolean
function isBridgeEnabledBlocking(): Promise<boolean>
function getBridgeDisabledReason(): Promise<string | null>
function isEnvLessBridgeEnabled(): boolean
function isCseShimEnabled(): boolean
function checkBridgeMinVersion(): string | null  // 返回错误消息或 null
function getCcrAutoConnectDefault(): boolean
function isCcrMirrorEnabled(): boolean
```

### 检查逻辑流程

#### `isBridgeEnabled()` 检查链
```
1. 检查 feature('BRIDGE_MODE') 构建标志
   └─ 未启用 → 返回 false
2. 检查 isClaudeAISubscriber()
   └─ 不是订阅者 → 返回 false
3. 检查 GrowthBook flag 'tengu_ccr_bridge'
   └─ 未启用 → 返回 false
4. 返回 true
```

#### `getBridgeDisabledReason()` 诊断链
```
1. 检查 feature('BRIDGE_MODE')
   └─ 未启用 → 返回 "Remote Control is not available in this build."
2. 检查 isClaudeAISubscriber()
   └─ 不是 → 返回 "Remote Control requires a claude.ai subscription..."
3. 检查 hasProfileScope()
   └─ 没有 → 返回 "Remote Control requires a full-scope login token..."
4. 检查 organizationUuid
   └─ 没有 → 返回 "Unable to determine your organization..."
5. 检查 GrowthBook gate 'tengu_ccr_bridge'
   └─ 未启用 → 返回 "Remote Control is not yet enabled for your account."
6. 返回 null（已启用）
```

### 代码实现细节

#### 正三元模式（Positive Ternary Pattern）
```typescript
// 正确：使用正三元模式，确保构建时消除字符串字面量
return feature('BRIDGE_MODE')
  ? isClaudeAISubscriber() && getFeatureValue_CACHED_MAY_BE_STALE('tengu_ccr_bridge', false)
  : false

// 错误：负模式不会消除字符串字面量
if (!feature('BRIDGE_MODE')) return false
```

#### 循环依赖避免
```typescript
// 使用命名空间导入避免循环依赖
// bridgeEnabled → auth → config → bridgeEnabled
import * as authModule from '../utils/auth.js'

// 通过 try/catch 包装调用，处理预配置阶段的异常
function isClaudeAISubscriber(): boolean {
  try {
    return authModule.isClaudeAISubscriber()
  } catch {
    return false
  }
}
```

#### 动态配置获取
```typescript
export function checkBridgeMinVersion(): string | null {
  if (feature('BRIDGE_MODE')) {
    const config = getDynamicConfig_CACHED_MAY_BE_STALE<{
      minVersion: string
    }>('tengu_bridge_min_version', { minVersion: '0.0.0' })
    if (config.minVersion && lt(MACRO.VERSION, config.minVersion)) {
      return `Your version of Claude Code (${MACRO.VERSION}) is too old...`
    }
  }
  return null
}
```

## 关键代码路径与文件引用

### 核心实现
- `/home/sansha/Github/claude-code-instructkr/src/bridge/bridgeEnabled.ts` (202 行)

### 依赖模块
- `/home/sansha/Github/claude-code-instructkr/src/services/analytics/growthbook.js` - GrowthBook 功能开关和配置
- `/home/sansha/Github/claude-code-instructkr/src/utils/auth.js` - 认证状态检查（命名空间导入避免循环）
- `/home/sansha/Github/claude-code-instructkr/src/utils/envUtils.js` - `isEnvTruthy` 环境变量检查
- `/home/sansha/Github/claude-code-instructkr/src/utils/semver.js` - 版本比较 `lt`

### 调用方
| 文件 | 使用函数 | 用途 |
|------|----------|------|
| `/home/sansha/Github/claude-code-instructkr/src/commands/bridge/index.ts` | `isBridgeEnabledBlocking` | Bridge 命令入口权限检查 |
| `/home/sansha/Github/claude-code-instructkr/src/commands/bridge/bridge.tsx` | `getBridgeDisabledReason`, `checkBridgeMinVersion`, `isEnvLessBridgeEnabled` | `/remote-control` 命令前置检查 |
| `/home/sansha/Github/claude-code-instructkr/src/components/Settings/Config.tsx` | `isBridgeEnabled` | 设置界面显示控制 |
| `/home/sansha/Github/claude-code-instructkr/src/components/RemoteCallout.tsx` | `isBridgeEnabled` | Remote Callout 显示控制 |
| `/home/sansha/Github/claude-code-instructkr/src/components/PromptInput/PromptInputFooter.tsx` | `isBridgeEnabled` | 输入框底部 Remote Control 状态 |
| `/home/sansha/Github/claude-code-instructkr/src/bridge/initReplBridge.ts` | `isBridgeEnabled`, `isEnvLessBridgeEnabled`, `isCseShimEnabled`, `checkBridgeMinVersion` | REPL Bridge 初始化 |
| `/home/sansha/Github/claude-code-instructkr/src/cli/print.ts` | `isBridgeEnabled` | CLI 打印输出控制 |
| `/home/sansha/Github/claude-code-instructkr/src/services/remoteManagedSettings/syncCacheState.ts` | `isBridgeEnabledBlocking` | 远程设置同步 |
| `/home/sansha/Github/claude-code-instructkr/src/entrypoints/cli.tsx` | `getCcrAutoConnectDefault` | CLI 启动自动连接 |
| `/home/sansha/Github/claude-code-instructkr/src/main.tsx` | `isBridgeEnabled` | 主程序功能开关 |

## 依赖与外部交互

### 外部依赖
| 依赖 | 用途 |
|------|------|
| `bun:bundle` | `feature()` 构建时标志检查 |
| `../services/analytics/growthbook.js` | GrowthBook 功能开关和动态配置 |
| `../utils/auth.js` | 认证状态检查（命名空间导入） |
| `../utils/envUtils.js` | 环境变量检查 |
| `../utils/semver.js` | 版本比较 |

### GrowthBook Flags
| Flag | 用途 |
|------|------|
| `tengu_ccr_bridge` | Remote Control 主功能开关 |
| `tengu_bridge_repl_v2` | 无环境变量（v2）bridge 路径开关 |
| `tengu_bridge_repl_v2_cse_shim_enabled` | CSE ID 转换 shim 开关 |
| `tengu_bridge_min_version` | v1 路径最低版本要求 |
| `tengu_cobalt_harbor` | 自动连接默认配置 |
| `tengu_ccr_mirror` | CCR 镜像模式开关 |

### 构建标志
| 标志 | 用途 |
|------|------|
| `BRIDGE_MODE` | 是否编译 Remote Control 功能 |
| `CCR_AUTO_CONNECT` | 是否支持自动连接（ant-only） |
| `CCR_MIRROR` | 是否编译镜像模式（ant-only） |
| `MACRO.VERSION` | 当前 CLI 版本（编译时注入） |

### 环境变量
| 变量名 | 用途 |
|--------|------|
| `CLAUDE_CODE_CCR_MIRROR` | 镜像模式本地 opt-in |

## 风险、边界与改进建议

### 已知风险

1. **循环依赖风险**
   - 使用 `import * as authModule` 避免直接导入导致的循环依赖
   - `authModule.foo` 是实时绑定，确保调用时 auth.js 已完全加载
   - 但这也导致类型安全降低（无法使用具体类型）

2. **预配置阶段调用**
   - `main.tsx:5698` 在 Commander 程序定义时调用 `isBridgeEnabled()`，此时 `enableConfigs()` 尚未运行
   - `isClaudeAISubscriber()` → `getGlobalConfig()` 会抛出 "Config accessed before allowed"
   - 使用 try/catch 返回 false 作为降级处理

3. **GrowthBook 缓存延迟**
   - `getFeatureValue_CACHED_MAY_BE_STALE` 可能返回过期值
   - `checkGate_CACHED_OR_BLOCKING` 在缓存未命中时会阻塞等待服务端响应（最多 ~5s）

4. **Scope 检查限制**
   - `hasProfileScope()` 检查基于 OAuth token 的 scope
   - setup-token 和 `CLAUDE_CODE_OAUTH_TOKEN` env var 不包含 profile scope
   - 用户可能困惑为什么已登录仍无法使用 Remote Control

### 边界情况

1. **未登录状态**
   - 所有检查函数在预配置阶段捕获异常返回 false，避免崩溃

2. **组织信息缺失**
   - OAuth 账户信息来自 `/api/oauth/profile`，需要 `user:profile` scope
   - 旧登录或 limited scope token 可能导致 organizationUuid 为空

3. **版本检查默认通过**
   - `checkBridgeMinVersion` 在 GrowthBook 未加载时默认返回 '0.0.0'，检查通过
   - 这是安全降级（允许使用而非阻止）

4. **V2 路径限制**
   - `isEnvLessBridgeEnabled` 不控制整体 bridge 可用性，只控制 v1/v2 实现选择
   - Assistant 模式（KAIROS）强制使用 v1 路径（perpetual mode）

### 改进建议

1. **增强诊断信息**
   ```typescript
   // 建议：返回结构化诊断信息
   interface BridgeEligibility {
     enabled: boolean
     reason?: string
     checks: {
       buildFlag: boolean
       subscription: boolean
       scope: boolean
       organization: boolean
       growthbook: boolean
     }
   }
   export async function getBridgeEligibility(): Promise<BridgeEligibility>
   ```

2. **缓存优化**
   ```typescript
   // 建议：添加短暂内存缓存避免重复检查
   let cachedEligibility: { result: boolean; timestamp: number } | null = null
   const CACHE_TTL_MS = 5000
   ```

3. **异步初始化等待**
   ```typescript
   // 建议：添加配置就绪等待机制
   export async function waitForBridgeEnabled(): Promise<boolean> {
     await waitForConfigInit()
     return isBridgeEnabled()
   }
   ```

4. **Scope 缺失提示优化**
   ```typescript
   // 建议：在错误消息中提供重新登录命令
   if (!hasProfileScope()) {
     return `Remote Control requires profile scope. Current token lacks it.\n` +
            `Run \`claude auth login\` to obtain a full-scope token.`
   }
   ```

5. **版本检查增强**
   ```typescript
   // 建议：区分 v1/v2 版本要求
   export function checkBridgeMinVersion(variant: 'v1' | 'v2'): string | null
   ```

6. **遥测增强**
   ```typescript
   // 建议：记录检查失败原因用于分析
   logEvent('tengu_bridge_eligibility_check', {
     enabled: false,
     failed_check: 'subscription', // 'build' | 'subscription' | 'scope' | 'org' | 'growthbook'
   })
   ```

### 测试要点
- 各检查条件独立失败时的行为
- 预配置阶段调用不抛出异常
- GrowthBook 缓存未命中时的阻塞行为
- 不同 scope token 的处理
- 版本比较边界（等于最低版本、低于最低版本）
- 构建标志为 false 时的快速返回
