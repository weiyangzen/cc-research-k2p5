# src/utils/secureStorage 深度研究文档

## 1. 场景与职责

### 1.1 核心定位
`secureStorage` 是 Claude Code CLI 的**统一安全凭证存储层**，负责敏感数据（OAuth Token、API Key、Plugin Secrets、Trusted Device Token 等）的持久化存储。其设计目标是在不同操作系统上提供一致的安全存储抽象，优先使用系统级安全机制（macOS Keychain），降级时使用文件级权限保护。

### 1.2 业务场景

| 场景 | 说明 |
|------|------|
| **用户登录凭证存储** | OAuth Token、API Key 的持久化，支持 Claude AI 和第三方认证 |
| **MCP Server OAuth** | 存储 MCP Server 的 OAuth 令牌（`mcpOAuth` 命名空间） |
| **Plugin 敏感配置** | Plugin 用户配置的敏感字段（`pluginSecrets` 命名空间） |
| **Trusted Device** | Bridge 远程控制场景下的设备信任令牌 |
| **跨平台兼容** | macOS 使用 Keychain，Linux/其他平台使用明文文件（0600 权限） |

### 1.3 架构层级

```
┌─────────────────────────────────────────────────────────────┐
│                     调用方 (Callers)                        │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────┐   │
│  │   auth.ts   │ │  mcp/auth   │ │ pluginOptionsStorage│   │
│  │ trustedDevice│ │ mcpbHandler │ │   logout.tsx        │   │
│  └──────┬──────┘ └──────┬──────┘ └──────────┬──────────┘   │
└─────────┼───────────────┼───────────────────┼──────────────┘
          │               │                   │
          └───────────────┼───────────────────┘
                          ▼
┌─────────────────────────────────────────────────────────────┐
│              getSecureStorage() 工厂函数                     │
│         (src/utils/secureStorage/index.ts)                  │
│                    平台检测 + 存储组合                        │
└─────────────────────────┬───────────────────────────────────┘
                          ▼
┌─────────────────────────────────────────────────────────────┐
│              createFallbackStorage() 包装层                  │
│        (src/utils/secureStorage/fallbackStorage.ts)         │
│              Primary (Keychain) + Secondary (Plaintext)     │
└─────────────────────────┬───────────────────────────────────┘
                          ▼
┌─────────────────────────────────────────────────────────────┐
│              具体存储实现 (Storage Implementations)          │
│  ┌─────────────────────┐    ┌─────────────────────────────┐ │
│  │ macOsKeychainStorage│    │    plainTextStorage         │ │
│  │  (macOS Keychain)   │    │  (.credentials.json 0600)   │ │
│  └─────────────────────┘    └─────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 核心功能模块

| 模块 | 文件 | 功能目的 |
|------|------|----------|
| **存储工厂** | `index.ts` | 根据平台返回合适的存储实现，macOS 使用 Keychain+明文降级，其他平台使用明文 |
| **降级存储** | `fallbackStorage.ts` | 包装两层存储，优先使用主存储，失败时降级到备用存储，支持数据迁移 |
| **macOS Keychain** | `macOsKeychainStorage.ts` | 使用 `security` CLI 与 macOS Keychain 交互，支持 sync/async 读取、TTL 缓存 |
| **Keychain 助手** | `macOsKeychainHelpers.ts` | 服务名生成、缓存管理、预取支持，避免循环依赖和重量级导入 |
| **预取优化** | `keychainPrefetch.ts` | 启动时并行预取 Keychain 数据，减少 ~65ms 启动延迟 |
| **明文存储** | `plainTextStorage.ts` | 非 macOS 平台的降级方案，使用 `.credentials.json` (权限 0600) |

### 2.2 存储数据 Schema (SecureStorageData)

基于代码分析，`SecureStorageData` 是一个开放的对象结构，主要包含以下命名空间：

```typescript
interface SecureStorageData {
  // OAuth Token 存储 (Claude AI 认证)
  oauth?: OAuthTokens;
  
  // MCP Server OAuth 令牌
  mcpOAuth?: {
    [serverKey: string]: {
      serverName: string;
      serverUrl: string;
      accessToken: string;
      expiresAt: number;
      stepUpScope?: string;
      discoveryState?: {
        authorizationServerUrl: string;
        resourceMetadataUrl: string;
      };
    };
  };
  
  // MCP OAuth 客户端配置
  mcpOAuthClientConfig?: {
    [serverUrlHash: string]: OAuthClientInformation;
  };
  
  // Plugin 敏感配置
  pluginSecrets?: {
    [pluginId: string]: Record<string, string>;
    // 或复合键: `${pluginId}/${serverName}`
  };
  
  // 可信设备令牌 (Bridge 远程控制)
  trustedDeviceToken?: string;
  
  // 旧版 API Key (已废弃，但需兼容)
  // 存储在独立的 Keychain 条目中（无 -credentials 后缀）
}
```

### 2.3 服务名生成策略 (macOS)

```
服务名格式: "Claude Code{OAUTH_FILE_SUFFIX}{-credentials}{dirHash}"

- 基础名: "Claude Code"
- OAUTH_FILE_SUFFIX: 从 oauth 配置获取（如 "-staging"）
- CREDENTIALS_SERVICE_SUFFIX: "-credentials"（OAuth 数据）
- dirHash: 非默认配置目录时的 SHA256 前 8 位

示例:
- 默认目录: "Claude Code-credentials"
- 自定义目录: "Claude Code-credentials-a1b2c3d4"
```

---

## 3. 具体技术实现

### 3.1 存储接口定义

```typescript
// SecureStorage 接口（所有存储实现必须满足）
interface SecureStorage {
  name: string;
  read(): SecureStorageData | null;           // 同步读取
  readAsync(): Promise<SecureStorageData | null>; // 异步读取
  update(data: SecureStorageData): {           // 更新/写入
    success: boolean;
    warning?: string;
  };
  delete(): boolean;                           // 删除所有数据
}
```

### 3.2 macOS Keychain 存储实现

#### 3.2.1 读取流程 (`read()`)

```
1. 检查 TTL 缓存 (30s)
   └─ 缓存命中 → 直接返回
   
2. 执行 sync 子进程:
   security find-generic-password -a "{username}" -w -s "{serviceName}"
   
3. 解析 JSON 结果
   
4. 更新缓存时间戳
   
5. 错误处理 (Stale-while-error):
   └─ 如果读取失败但有旧缓存 → 返回旧数据并记录警告
```

#### 3.2.2 写入流程 (`update()`)

```
1. 清除缓存 (clearKeychainCache)

2. JSON 序列化数据

3. 转换为 Hex 编码 (避免转义问题)

4. 检查命令长度:
   ├─ ≤ 4032 字节: 使用 stdin 模式 (security -i)
   │              输入: add-generic-password -U -a "user" -s "service" -X "hexData"
   │              优点: 进程监控工具只能看到 "security -i"
   │
   └─ > 4032 字节: 使用 argv 模式
                  命令: security add-generic-password -U -a user -s service -X hexData
                  原因: 避免 4096 字节 stdin 缓冲区溢出 (INC-3028)

5. 成功后更新缓存
```

#### 3.2.3 安全考虑

| 问题 | 解决方案 |
|------|----------|
| 进程监控泄露凭证 | 优先使用 `security -i` stdin 模式 |
| stdin 缓冲区溢出 (4096B) | 大 payload 自动降级到 argv 模式 |
| 凭证在进程列表暴露 | Hex 编码增加逆向难度 |
| 并发写入冲突 | 30s TTL + generation 计数器 |

### 3.3 降级存储策略 (Fallback Storage)

```
读取策略:
  primary.read() → 成功? → 返回
                    失败? → secondary.read() → 返回

写入策略:
  1. 记录 primary 写入前的状态
  2. 尝试 primary.update()
     ├─ 成功:
     │   └─ 如果之前是 null（首次迁移）→ 删除 secondary 数据
     │      （支持 Docker 容器与宿主机共享 .claude 目录场景）
     │
     └─ 失败:
        └─ 尝试 secondary.update()
           ├─ 成功:
           │   └─ 如果 primary 之前有旧数据 → 删除 primary 旧数据
           │      （避免旧数据 shadow 新写入的数据，防止 /login 循环 #30337）
           └─ 失败: 返回失败

删除策略:
  同时删除 primary 和 secondary，任一成功即返回成功
```

### 3.4 启动预取优化 (Keychain Prefetch)

#### 3.4.1 问题背景

在 macOS 上，`isRemoteManagedSettingsEligible()` 原本会**串行**读取两个 Keychain 条目：
- "Claude Code-credentials" (OAuth tokens) — ~32ms
- "Claude Code" (legacy API key) — ~33ms
- **总计: ~65ms 阻塞启动**

#### 3.4.2 解决方案

```
main.tsx 启动流程:

1. 顶层副作用 (第 17-20 行):
   import { startKeychainPrefetch } from './utils/secureStorage/keychainPrefetch.js';
   startKeychainPrefetch();  // 立即触发，非阻塞

2. startKeychainPrefetch():
   ├─ 检查: 非 macOS / 已预取 / bare 模式 → 直接返回
   ├─ 并行启动两个异步子进程:
   │   spawnSecurity(oauthServiceName)     // execFile, 非阻塞
   │   spawnSecurity(legacyServiceName)    // execFile, 非阻塞
   └─ Promise.all 收集结果，写入缓存

3. preAction 阶段 (第 17 行 import):
   await ensureKeychainPrefetchCompleted();  // 等待预取完成
   // 此时子进程已在 main.tsx 的 ~65ms 导入期间完成

4. 后续同步读取:
   read() / getApiKeyFromConfigOrMacOSKeychain() 直接命中缓存
```

#### 3.4.3 预取状态管理

```typescript
// keychainPrefetch.ts
let legacyApiKeyPrefetch: { stdout: string | null } | null = null
let prefetchPromise: Promise<void> | null = null

// 超时处理: 10s 超时后不写入缓存，让同步读取自行重试
```

### 3.5 缓存机制详解

#### 3.5.1 缓存状态结构 (`macOsKeychainHelpers.ts`)

```typescript
export const KEYCHAIN_CACHE_TTL_MS = 30_000  // 30秒 TTL

export const keychainCacheState = {
  // 数据缓存
  cache: { 
    data: SecureStorageData | null; 
    cachedAt: number  // 0 表示无效
  },
  
  // 代际计数器（防并发写入冲突）
  generation: number,
  
  // 去重正在进行的异步读取
  readInFlight: Promise<SecureStorageData | null> | null
}
```

#### 3.5.2 缓存一致性策略

| 场景 | 处理 |
|------|------|
| 读取时 TTL 未过期 | 直接返回缓存数据 |
| 读取时 TTL 过期 | 触发子进程读取，同时标记 readInFlight |
| 并发读取（TTL 过期） | 复用 readInFlight Promise，避免重复 spawn |
| 写入前 | 清除缓存 (clearKeychainCache) |
| 写入后 | 更新缓存为新数据 |
| 异步读取期间被写入 | generation 不匹配，丢弃旧读取结果 |

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件清单

| 文件 | 行数 | 职责 |
|------|------|------|
| `src/utils/secureStorage/index.ts` | 17 | 存储工厂，平台检测 |
| `src/utils/secureStorage/fallbackStorage.ts` | 70 | 降级存储包装器 |
| `src/utils/secureStorage/macOsKeychainStorage.ts` | 231 | macOS Keychain 实现 |
| `src/utils/secureStorage/macOsKeychainHelpers.ts` | 111 | 助手函数、缓存管理 |
| `src/utils/secureStorage/keychainPrefetch.ts` | 116 | 启动预取优化 |
| `src/utils/secureStorage/plainTextStorage.ts` | 84 | 明文文件存储实现 |

### 4.2 关键调用链路

#### 链路 1: 登录凭证读取
```
getAnthropicApiKeyWithSource() [auth.ts:226]
  └─> getApiKeyFromConfigOrMacOSKeychain() [auth.ts:339]
       └─> getSecureStorage().read() [index.ts:9]
            └─> macOsKeychainStorage.read() [macOsKeychainStorage.ts:28]
                 ├─> 检查 keychainCacheState.cache [macOsKeychainHelpers.ts:82]
                 └─> execSyncWithDefaults_DEPRECATED("security find-generic-password...")
```

#### 链路 2: MCP OAuth 令牌存储
```
storeMcpOAuthTokens() [mcp/auth.ts:1479]
  └─> getSecureStorage().read() / update() [auth.ts:1516]
       └─> fallbackStorage.update() [fallbackStorage.ts:27]
            ├─> macOsKeychainStorage.update() [macOsKeychainStorage.ts:97]
            │    ├─> clearKeychainCache() [macOsKeychainHelpers.ts:87]
            │    ├─> execaSync('security', ['-i']...) 或 argv 模式
            │    └─> 更新 keychainCacheState.cache
            └─> （失败时）plainTextStorage.update()
```

#### 链路 3: Plugin 敏感配置加载
```
loadPluginOptions() [pluginOptionsStorage.ts:56]
  └─> getSecureStorage().read()?.pluginSecrets?.[pluginId] [line:68-69]
       └─> 命中 keychainCacheState.cache（如有）
       
// 注意: 此函数使用 lodash memoize，每插件每会话只读取一次
```

#### 链路 4: 启动预取
```
main.tsx:20
  └─> startKeychainPrefetch() [keychainPrefetch.ts:69]
       ├─> spawnSecurity(oauthServiceName) [line:75]
       │    └─> execFile('security', [...]) [line:47-62]
       ├─> spawnSecurity(legacyServiceName) [line:78]
       └─> Promise.all([...]).then(primeKeychainCacheFromPrefetch)
            └─> keychainCacheState.cache = {data, cachedAt: Date.now()}

main.tsx (preAction)
  └─> ensureKeychainPrefetchCompleted() [keychainPrefetch.ts:96]
       └─> await prefetchPromise
```

#### 链路 5: 登出清理
```
performLogout() [logout.tsx:16]
  └─> getSecureStorage().delete() [line:27-28]
       └─> fallbackStorage.delete() [fallbackStorage.ts:63]
            ├─> macOsKeychainStorage.delete()
            │    └─> execSyncWithDefaults_DEPRECATED("security delete-generic-password...")
            └─> plainTextStorage.delete()
                 └─> fs.unlinkSync('.credentials.json')
```

### 4.3 Keychain 锁定检测

```
isMacOsKeychainLocked() [macOsKeychainStorage.ts:211]
  └─> execaSync('security', ['show-keychain-info'])
       └─> exitCode === 36 ? locked : not locked

调用方:
  AssistantTextMessage.tsx:32
    └─> InvalidApiKeyMessage()
         └─> isKeychainLocked ? 显示 "Run: security unlock-keychain" : 无
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 依赖模块 | 用途 |
|----------|------|
| `src/utils/envUtils.ts` | `getClaudeConfigHomeDir()`, `isBareMode()` |
| `src/utils/execFileNoThrow.ts` | `execFileNoThrow`,同步执行外部命令 |
| `src/utils/execFileNoThrowPortable.ts` | `execSyncWithDefaults_DEPRECATED` |
| `src/utils/slowOperations.ts` | `jsonParse`, `jsonStringify` |
| `src/utils/debug.ts` | `logForDebugging` |
| `src/constants/oauth.ts` | `getOauthConfig()` |

### 5.2 外部系统交互

| 系统 | 交互方式 | 命令/路径 |
|------|----------|-----------|
| **macOS Keychain** | `security` CLI | `find-generic-password`, `add-generic-password`, `delete-generic-password`, `show-keychain-info` |
| **文件系统** | Node.js fs | `~/.claude/.credentials.json` (非 macOS) |

### 5.3 调用方模块

| 模块 | 用途 |
|------|------|
| `src/utils/auth.ts` | API Key、OAuth Token 读写 |
| `src/bridge/trustedDevice.ts` | Trusted Device Token 读写 |
| `src/services/mcp/auth.ts` | MCP OAuth 令牌管理 |
| `src/utils/plugins/mcpbHandler.ts` | MCP Server 用户配置（敏感字段） |
| `src/utils/plugins/pluginOptionsStorage.ts` | Plugin 选项（敏感字段） |
| `src/commands/logout/logout.tsx` | 登出时清除所有凭证 |
| `src/components/messages/AssistantTextMessage.tsx` | 检测 Keychain 锁定状态 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: macOS Keychain 锁定导致认证失败
- **表现**: SSH 会话中 Keychain 未自动解锁，读取返回 null
- **缓解**: `isMacOsKeychainLocked()` 检测并提示用户运行 `security unlock-keychain`
- **代码**: `AssistantTextMessage.tsx:32-40`

#### 风险 2: 大凭证数据溢出 stdin 缓冲区
- **根因**: `security -i` 使用 4096 字节 fgets() 缓冲区
- **影响**: 命令截断导致凭证损坏或写入失败
- **缓解**: 自动检测 payload 大小，大数据使用 argv 模式
- **代码**: `macOsKeychainStorage.ts:107-146`

#### 风险 3: 并发读取导致的事件循环阻塞
- **表现**: 50+ MCP connectors 同时认证时，每个都触发 sync spawn
- **影响**: 5.5s 事件循环停滞 (go/ccshare/adamj-20260326-212235)
- **缓解**: 30s TTL 缓存 + `readInFlight` 去重
- **代码**: `macOsKeychainHelpers.ts:69-85`

#### 风险 4: 降级存储的数据不一致
- **场景**: Primary (Keychain) 写入失败，写入 Secondary (明文)，但 Primary 有旧数据
- **缓解**: fallbackStorage 检测到成功写入 secondary 后删除 primary 旧数据
- **代码**: `fallbackStorage.ts:43-58`

#### 风险 5: 跨进程缓存不一致
- **场景**: 两个 Claude Code 实例同时运行，一个刷新 token，另一个使用缓存
- **缓解**: 30s TTL 限制陈旧时间；OAuth token 有效期以小时计，风险可控
- **代码**: `macOsKeychainHelpers.ts:56-68`

### 6.2 边界条件

| 边界 | 处理 |
|------|------|
| 非 macOS 平台 | 使用 plainTextStorage，文件权限 0600 |
| Bare 模式 | 禁用 Keychain 预取，避免不必要的系统交互 |
| CI/测试环境 | 优先使用环境变量，跳过 Keychain |
| 自定义配置目录 | 服务名添加目录哈希后缀，隔离不同实例 |
| Keychain 条目不存在 | exit 44 (entry not found) 视为有效 "no key" 结果 |
| 超时 | 10s 预取超时，让同步路径重试 |

### 6.3 改进建议

#### 建议 1: 添加 Linux libsecret 支持
```typescript
// index.ts 当前:
// TODO: add libsecret support for Linux

// 建议实现:
if (process.platform === 'linux') {
  return createFallbackStorage(linuxLibsecretStorage, plainTextStorage);
}
```

#### 建议 2: 凭证加密增强
- **当前**: 明文存储在 Keychain 或 `.credentials.json`
- **建议**: 添加应用级加密层，使用设备唯一密钥派生

#### 建议 3: 缓存指标监控
- **当前**: 仅有 debug 日志
- **建议**: 添加缓存命中率、读取延迟等指标，用于性能分析

#### 建议 4: 原子写入支持
- **当前**: 写入失败可能导致数据部分更新
- **建议**: 使用临时文件 + rename 模式保证原子性（明文存储）

#### 建议 5: 凭证过期自动清理
- **当前**: 过期凭证需显式登出清理
- **建议**: 定期扫描 `mcpOAuth` 中过期 token 并清理

#### 建议 6: 类型定义文件补全
- **当前**: `types.ts` 文件缺失，类型定义分散在引用处
- **建议**: 创建 `src/utils/secureStorage/types.ts` 集中定义接口

---

## 7. 附录

### 7.1 相关 Issue 引用

| Issue | 描述 | 相关代码 |
|-------|------|----------|
| #1414 | Docker 容器与宿主机共享 .claude 目录 | `fallbackStorage.ts:36-39` |
| #30337 | 凭证数据溢出导致 /login 循环 | `macOsKeychainStorage.ts:16-24` |
| INC-3028 | 进程监控泄露凭证 | `macOsKeychainStorage.ts:111-117` |
| H1 #3617646 | 敏感配置写入明文文件 | `mcpbHandler.ts:180-183` |

### 7.2 性能基准

| 操作 | 耗时 | 备注 |
|------|------|------|
| `security find-generic-password` | ~32-33ms | 单次 sync spawn |
| `security add-generic-password` | ~30-50ms | 取决于数据大小 |
| 启动预取（并行 2 次） | ~35ms | 与 main.tsx 导入并行 |
| 缓存命中读取 | <1ms | 内存访问 |
| 50+ 并发读取（无缓存） | 5.5s+ | 需缓存优化 |

### 7.3 调试命令

```bash
# 查看 Keychain 条目
security find-generic-password -a "$(whoami)" -s "Claude Code-credentials" -w

# 手动解锁 Keychain
security unlock-keychain

# 查看 Keychain 状态
security show-keychain-info

# 删除 Keychain 条目
security delete-generic-password -a "$(whoami)" -s "Claude Code-credentials"
```
