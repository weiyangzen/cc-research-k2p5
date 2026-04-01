# src/services/analytics 深度研究文档

## 1. 场景与职责

### 1.1 模块定位

`src/services/analytics` 是 Claude Code CLI 的**核心分析服务模块**，负责全链路的事件追踪、遥测数据收集和实验配置管理。该模块作为整个应用的"数据神经系统"，在以下场景中发挥关键作用：

- **产品分析**：收集用户交互事件（工具使用、API 调用、功能触发等）
- **系统监控**：追踪错误、性能指标和系统健康状态
- **实验平台**：通过 GrowthBook 实现 A/B 测试和动态配置
- **隐私合规**：根据用户隐私设置控制数据收集范围

### 1.2 设计原则

该模块遵循以下关键设计原则：

1. **零依赖启动**：`index.ts` 明确声明"NO dependencies to avoid import cycles"，事件在 sink 附加前会被队列缓存
2. **隐私优先**：所有数据收集受 `privacyLevel.ts` 控制，支持 `no-telemetry` 和 `essential-traffic` 模式
3. **双后端架构**：同时支持 Datadog（运维监控）和 First-Party（产品分析）两个数据后端
4. **类型安全**：使用 `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` 标记类型防止敏感数据泄露

### 1.3 在应用生命周期中的位置

```
main.tsx (入口)
  ├── setupBackend() 
  │     ├── initializeGrowthBook()     # 初始化实验平台
  │     └── initializeAnalyticsGates() # 初始化分析开关
  ├── setup()
  │     ├── initSinks()                # 附加分析 sink
  │     └── logEvent('tengu_started')  # 首事件
  └── gracefulShutdown()
        ├── shutdown1PEventLogging()   # 刷新1P事件
        └── shutdownDatadog()          # 刷新Datadog日志
```

---

## 2. 功能点目的

### 2.1 核心功能矩阵

| 功能模块 | 文件 | 主要职责 |
|---------|------|---------|
| 公共 API | `index.ts` | 提供 `logEvent`/`logEventAsync` 供全应用调用 |
| 配置管理 | `config.ts` | 判断分析是否启用（环境、隐私设置、第三方云） |
| Datadog 集成 | `datadog.ts` | 批量发送日志到 Datadog，支持事件白名单 |
| 1P 事件日志 | `firstPartyEventLogger.ts` | OpenTelemetry 基础的内部事件收集 |
| 事件导出器 | `firstPartyEventLoggingExporter.ts` | 将事件批量导出到 `/api/event_logging/batch` |
| 实验平台 | `growthbook.ts` | GrowthBook 客户端管理、特性开关、动态配置 |
| 元数据构建 | `metadata.ts` | 构建统一的事件元数据结构 |
| Sink 实现 | `sink.ts` | 整合 Datadog 和 1P 的路由逻辑 |
| Kill Switch | `sinkKillswitch.ts` | 按 sink 级别的紧急熔断机制 |

### 2.2 事件类型体系

模块追踪的事件分为以下几类：

**系统生命周期事件**
- `tengu_started` - 进程启动
- `tengu_exit` - 进程退出
- `tengu_init` - 初始化完成

**API 交互事件**
- `tengu_api_success` / `tengu_api_error` - API 调用结果
- `tengu_query_error` - 查询错误
- `tengu_model_fallback_triggered` - 模型降级

**工具使用事件**
- `tengu_tool_use_success` / `tengu_tool_use_error` - 工具执行
- `tengu_tool_use_granted_in_prompt_*` - 权限授予
- `chrome_bridge_tool_call_*` - Chrome 桥接工具调用

**用户交互事件**
- `tengu_voice_toggled` / `tengu_voice_recording_started` - 语音功能
- `tengu_brief_mode_enabled` / `tengu_brief_send` - Brief 模式
- `tengu_cancel` - 取消操作

**OAuth 事件**
- `tengu_oauth_success` / `tengu_oauth_error` - 认证结果
- `tengu_oauth_token_refresh_*` - Token 刷新流程

**团队同步事件**
- `tengu_team_mem_sync_*` - 团队内存同步

---

## 3. 具体技术实现

### 3.1 事件收集流程

```
调用方 (如 BashTool.tsx)
    │
    ▼
logEvent(eventName, metadata)
    │
    ├──► 无 sink? ──► 加入 eventQueue ──► 等待 attachAnalyticsSink()
    │
    ▼
sink.logEvent() (sink.ts)
    │
    ├──► shouldSampleEvent()? ──► 采样检查 (GrowthBook 配置)
    │
    ├──► shouldTrackDatadog()? ──► trackDatadogEvent()
    │                                 ├──► 白名单检查 (DATADOG_ALLOWED_EVENTS)
    │                                 ├──► 元数据丰富 (getEventMetadata)
    │                                 ├──► 数据脱敏 (stripProtoFields)
    │                                 └──► 批量发送 (axios POST)
    │
    └──► logEventTo1P()
          ├──► OpenTelemetry Logger.emit()
          └──► BatchLogRecordProcessor ──► FirstPartyEventLoggingExporter
                ├──► 转换为 ClaudeCodeInternalEvent 格式
                ├──► 磁盘持久化失败事件
                ├──► 指数退避重试
                └──► POST /api/event_logging/batch
```

### 3.2 关键数据结构

#### 3.2.1 事件元数据 (EventMetadata)

```typescript
// metadata.ts
export type EventMetadata = {
  model: string                    // 当前使用的模型
  sessionId: string               // 会话唯一标识
  userType: string                // 'ant' | 'external'
  betas?: string                  // 启用的 beta 功能列表
  envContext: EnvContext          // 环境上下文（平台、版本等）
  entrypoint?: string             // 入口点类型
  isInteractive: string           // 是否交互式会话
  clientType: string              // 客户端类型
  processMetrics?: ProcessMetrics // 进程指标
  agentId?: string                // Swarm agent 标识
  parentSessionId?: string        // 父会话 ID
  agentType?: 'teammate' | 'subagent' | 'standalone'
  teamName?: string               // 团队名称
  subscriptionType?: string       // 订阅层级
  rh?: string                     // 仓库远程哈希
  kairosActive?: true             // KAIROS 助手模式
  skillMode?: 'discovery' | 'coach' | 'discovery_and_coach'
  observerMode?: 'backseat' | 'skillcoach' | 'both'
}
```

#### 3.2.2 环境上下文 (EnvContext)

```typescript
export type EnvContext = {
  platform: string           // 分析用平台（归一化）
  platformRaw: string        // 原始平台标识
  arch: string               // CPU 架构
  nodeVersion: string        // Node.js 版本
  terminal: string | null    // 终端类型
  packageManagers: string    // 包管理器列表
  runtimes: string           // 运行时列表
  isRunningWithBun: boolean
  isCi: boolean
  isClaubbit: boolean        // 内部测试环境
  isClaudeCodeRemote: boolean
  isLocalAgentMode: boolean
  isConductor: boolean
  isGithubAction: boolean
  isClaudeCodeAction: boolean
  isClaudeAiAuth: boolean
  version: string            // 完整版本号
  versionBase?: string       // 基础版本（如 2.0.36-dev）
  buildTime: string
  deploymentEnvironment: string
  // ... GitHub Actions、WSL、Linux 发行版等扩展字段
}
```

#### 3.2.3 1P 事件协议 (ClaudeCodeInternalEvent)

基于 Protocol Buffers 生成的 TypeScript 类型，关键字段：

```typescript
export interface ClaudeCodeInternalEvent {
  event_name?: string
  client_timestamp?: Date
  model?: string
  session_id?: string
  user_type?: string
  env?: EnvironmentMetadata      // 嵌套环境元数据
  auth?: PublicApiAuth           // 认证信息（UUID）
  additional_metadata?: string   // Base64 编码的 JSON
  device_id?: string
  email?: string
  agent_id?: string
  parent_session_id?: string
  team_name?: string
  skill_name?: string           // _PROTO_skill_name 提升
  plugin_name?: string          // _PROTO_plugin_name 提升
  marketplace_name?: string     // _PROTO_marketplace_name 提升
}
```

### 3.3 GrowthBook 实验平台实现

#### 3.3.1 架构设计

```
┌─────────────────────────────────────────────────────────────┐
│                    GrowthBook Client                         │
├─────────────────────────────────────────────────────────────┤
│  remoteEval: true  (服务器端预计算特性值)                      │
│  cacheKeyAttributes: ['id', 'organizationUUID']             │
├─────────────────────────────────────────────────────────────┤
│  特性值获取优先级：                                           │
│  1. CLAUDE_INTERNAL_FC_OVERRIDES (环境变量覆盖，ant-only)      │
│  2. growthBookOverrides (配置覆盖，ant-only)                   │
│  3. remoteEvalFeatureValues (内存缓存)                        │
│  4. cachedGrowthBookFeatures (磁盘缓存)                       │
│  5. 默认值                                                    │
└─────────────────────────────────────────────────────────────┘
```

#### 3.3.2 关键 API

```typescript
// 阻塞式获取（等待初始化完成）
getFeatureValue_DEPRECATED<T>(feature: string, defaultValue: T): Promise<T>

// 非阻塞式获取（可能返回缓存值）
getFeatureValue_CACHED_MAY_BE_STALE<T>(feature: string, defaultValue: T): T

// 动态配置获取
getDynamicConfig_CACHED_MAY_BE_STALE<T>(configName: string, defaultValue: T): T

// 刷新监听
onGrowthBookRefresh(listener: () => void): () => void

// 认证变更后刷新
refreshGrowthBookAfterAuthChange(): void
```

#### 3.3.3 刷新机制

- **初始化刷新**：`initializeGrowthBook()` 触发，5秒超时
- **定期刷新**：每6小时（外部用户）或20分钟（ant）
- **认证变更刷新**：登录/登出时销毁并重建客户端

### 3.4 1P 事件导出器实现细节

#### 3.4.1 可靠性机制

```typescript
class FirstPartyEventLoggingExporter {
  // 批量配置
  maxBatchSize: 200          // 单批最大事件数
  scheduledDelayMillis: 10000 // 定时刷新间隔
  maxQueueSize: 8192         // 队列上限
  
  // 重试策略
  maxAttempts: 8             // 最大重试次数
  baseBackoffDelayMs: 500     // 初始退避延迟
  maxBackoffDelayMs: 30000   // 最大退避延迟
  
  // 持久化
  failedEventsFile: `${CLAUDE_CONFIG_DIR}/telemetry/1p_failed_events.{sessionId}.{batchUuid}.json`
}
```

#### 3.4.2 失败处理流程

```
发送失败
    │
    ├──► 写入磁盘 (JSON Lines 格式)
    │
    ├──► 调度退避重试 (指数退避: 500ms, 2s, 4.5s, 8s...)
    │
    └──► 进程启动时自动重试历史批次

重试成功
    └──► 删除对应磁盘文件

达到最大重试次数
    └──► 丢弃事件，重置计数器
```

#### 3.4.3 认证回退策略

```
首次请求（带认证）
    │
    ├──► 401 错误 ──► 重试（无认证）
    │
    └──► 其他错误 ──► 进入退避重试
```

### 3.5 PII 保护机制

#### 3.5.1 类型级保护

```typescript
// index.ts
export type AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS = never
export type AnalyticsMetadata_I_VERIFIED_THIS_IS_PII_TAGGED = never

// 使用示例
logEvent('tengu_tool_use_success', {
  toolName: sanitizeToolNameForAnalytics(toolName),
  // 错误示例：直接传入字符串会产生类型错误
  // filePath: '/home/user/secret.txt' // ❌ Type 'string' is not assignable to type 'never'
})
```

#### 3.5.2 工具名脱敏

```typescript
// metadata.ts
export function sanitizeToolNameForAnalytics(toolName: string) {
  if (toolName.startsWith('mcp__')) {
    return 'mcp_tool'  // MCP 工具名包含用户配置信息，需脱敏
  }
  return toolName      // 内置工具名是安全的
}
```

#### 3.5.3 _PROTO_ 字段机制

```typescript
// 标记为 PII 但需发送到特权列的数据
logEvent('tengu_skill_used', {
  '_PROTO_skill_name': skillName,  // 发送到 BQ 的 skill_name 列
  'duration_ms': 1234
})

// sink.ts 中处理
const metadataForDatadog = stripProtoFields(metadata)  // Datadog 接收不到
const metadataFor1P = metadata  // 1P 接收完整数据，exporter 提升 _PROTO_ 字段
```

### 3.6 采样机制

```typescript
// firstPartyEventLogger.ts
export type EventSamplingConfig = {
  [eventName: string]: { sample_rate: number }  // 0-1 之间
}

function shouldSampleEvent(eventName: string): number | null {
  const config = getEventSamplingConfig()  // 从 GrowthBook 获取
  const eventConfig = config[eventName]
  
  if (!eventConfig) return null  // 未配置，100% 采样
  if (sampleRate >= 1) return null  // 全量，无需标记
  if (sampleRate <= 0) return 0     // 全部丢弃
  
  return Math.random() < sampleRate ? sampleRate : 0
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 初始化路径

```
main.tsx
  ├── import { initializeGrowthBook } from './services/analytics/growthbook.js'
  ├── import { initializeAnalyticsGates } from 'src/services/analytics/sink.js'
  ├── import { isAnalyticsDisabled } from 'src/services/analytics/config.js'
  │
  ├── setupBackend()
  │     ├── initializeGrowthBook()      # growthbook.ts:622
  │     │     ├── getGrowthBookClient() # growthbook.ts:490
  │     │     │     ├── isGrowthBookEnabled()
  │     │     │     ├── getUserAttributes()  # 构建用户属性
  │     │     │     └── new GrowthBook({ remoteEval: true })
  │     │     └── client.init({ timeout: 5000 })
  │     │
  │     └── initializeAnalyticsGates()  # sink.ts:96
  │           └── checkStatsigFeatureGate_CACHED_MAY_BE_STALE('tengu_log_datadog_events')
  │
  └── setup()
        ├── initSinks()                 # utils/sinks.ts:13
        │     ├── initializeErrorLogSink()
        │     └── initializeAnalyticsSink()  # sink.ts:109
        │           └── attachAnalyticsSink({ logEvent, logEventAsync })  # index.ts:95
        │
        └── logEvent('tengu_started')   # 首个分析事件
```

### 4.2 事件发送路径

```
调用方 (如 BashTool.tsx:logEvent('tengu_tool_use_success'))
    │
    ▼
index.ts:133 logEvent()
    ├──► sink === null? ──► eventQueue.push() ──► 等待 drain
    │
    ▼
sink.ts:48 logEventImpl()
    ├──► shouldSampleEvent() ──► 采样检查
    │
    ├──► shouldTrackDatadog()? 
    │     └──► stripProtoFields(metadata)
    │     └──► trackDatadogEvent()  # datadog.ts:160
    │           ├──► DATADOG_ALLOWED_EVENTS.has(eventName)?
    │           ├──► getEventMetadata()  # metadata.ts:693
    │           ├──► 数据归一化（model、version、toolName）
    │           └──► logBatch.push() ──► scheduleFlush()
    │
    └──► logEventTo1P()  # firstPartyEventLogger.ts:216
          └──► firstPartyEventLogger.emit()
                └──► BatchLogRecordProcessor
                      └──► FirstPartyEventLoggingExporter.export()
                            ├──► transformLogsToEvents()  # 转换为 protobuf 格式
                            ├──► sendEventsInBatches()
                            └──► POST /api/event_logging/batch
```

### 4.3 关闭路径

```
gracefulShutdown()  # gracefulShutdown.ts:391
    │
    ├──► logEvent('tengu_cache_eviction_hint')  # 最后的事件
    │
    └──► Promise.race([
    │       Promise.all([
    │         shutdown1PEventLogging(),  # firstPartyEventLogger.ts:116
    │         shutdownDatadog()           # datadog.ts:151
    │       ]),
    │       sleep(500)  # 最多等待500ms
    │     ])
    │
    ├──► shutdown1PEventLogging()
    │     └──► firstPartyEventLoggerProvider.shutdown()
    │           └──► BatchLogRecordProcessor.shutdown()
    │                 └──► exporter.forceFlush()
    │
    └──► shutdownDatadog()
          ├──► clearTimeout(flushTimer)
          └──► flushLogs()  # 发送剩余批次
```

### 4.4 核心文件清单

| 文件 | 行数 | 核心职责 |
|-----|------|---------|
| `index.ts` | 173 | 公共 API、事件队列、Sink 接口 |
| `config.ts` | 38 | 分析启用/禁用判断 |
| `datadog.ts` | 307 | Datadog 日志批量发送 |
| `firstPartyEventLogger.ts` | 449 | 1P 事件日志初始化、采样、GrowthBook 实验记录 |
| `firstPartyEventLoggingExporter.ts` | 806 | OTel 导出器实现、重试逻辑、磁盘持久化 |
| `growthbook.ts` | 1155 | GrowthBook 客户端、特性开关、动态配置 |
| `metadata.ts` | 973 | 事件元数据构建、PII 脱敏、工具输入序列化 |
| `sink.ts` | 114 | Sink 实现、事件路由、门控检查 |
| `sinkKillswitch.ts` | 25 | 按 Sink 的熔断开关 |

---

## 5. 依赖与外部交互

### 5.1 外部依赖

```
@growthbook/growthbook     # 实验平台客户端
@opentelemetry/api-logs    # OTel 日志 API
@opentelemetry/sdk-logs    # OTel 日志 SDK
@opentelemetry/resources   # OTel 资源定义
@opentelemetry/semantic-conventions  # OTel 语义约定
axios                      # HTTP 客户端
lodash-es/memoize          # 缓存
```

### 5.2 内部依赖关系

```
analytics/
├── index.ts
│   ├── 被引用: 100+ 文件（几乎所有功能模块）
│   └── 依赖: 无（设计为无依赖以避免循环）
│
├── config.ts
│   ├── 依赖: utils/envUtils.ts, utils/privacyLevel.ts
│   └── 被引用: datadog.ts, firstPartyEventLogger.ts, main.tsx
│
├── datadog.ts
│   ├── 依赖: axios, lodash-es/memoize
│   ├── 依赖: utils/config.ts (getOrCreateUserID)
│   ├── 依赖: utils/model/model.ts (getCanonicalName)
│   ├── 依赖: utils/model/providers.ts (getAPIProvider)
│   ├── 依赖: utils/modelCost.ts (MODEL_COSTS)
│   ├── 依赖: config.ts (isAnalyticsDisabled)
│   └── 依赖: metadata.ts (getEventMetadata)
│
├── firstPartyEventLogger.ts
│   ├── 依赖: @opentelemetry/*
│   ├── 依赖: utils/config.ts, utils/debug.ts, utils/log.ts
│   ├── 依赖: utils/platform.ts (getPlatform, getWslVersion)
│   ├── 依赖: utils/slowOperations.ts (jsonStringify)
│   ├── 依赖: utils/startupProfiler.ts (profileCheckpoint)
│   ├── 依赖: utils/user.ts (getCoreUserData)
│   ├── 依赖: config.ts (isAnalyticsDisabled)
│   ├── 依赖: firstPartyEventLoggingExporter.ts
│   ├── 依赖: growthbook.ts (getDynamicConfig_CACHED_MAY_BE_STALE)
│   ├── 依赖: metadata.ts (getEventMetadata)
│   └── 依赖: sinkKillswitch.ts (isSinkKilled)
│
├── firstPartyEventLoggingExporter.ts
│   ├── 依赖: @opentelemetry/*
│   ├── 依赖: axios
│   ├── 依赖: bootstrap/state.ts (getSessionId, getIsNonInteractiveSession)
│   ├── 依赖: types/generated/events_mono/* (protobuf 类型)
│   ├── 依赖: utils/auth.ts (getClaudeAIOAuthTokens, hasProfileScope)
│   ├── 依赖: utils/config.ts (checkHasTrustDialogAccepted)
│   ├── 依赖: utils/envUtils.ts (getClaudeConfigHomeDir)
│   ├── 依赖: utils/http.ts (getAuthHeaders)
│   ├── 依赖: utils/json.ts (readJSONLFile)
│   ├── 依赖: services/oauth/client.ts (isOAuthTokenExpired)
│   ├── 依赖: index.ts (stripProtoFields)
│   └── 依赖: metadata.ts (to1PEventFormat)
│
├── growthbook.ts
│   ├── 依赖: @growthbook/growthbook
│   ├── 依赖: lodash-es (isEqual, memoize)
│   ├── 依赖: bootstrap/state.ts (getIsNonInteractiveSession, getSessionTrustAccepted)
│   ├── 依赖: constants/keys.ts (getGrowthBookClientKey)
│   ├── 依赖: utils/config.ts (getGlobalConfig, saveGlobalConfig)
│   ├── 依赖: utils/debug.ts (logForDebugging)
│   ├── 依赖: utils/errors.ts (toError)
│   ├── 依赖: utils/http.ts (getAuthHeaders)
│   ├── 依赖: utils/log.ts (logError)
│   ├── 依赖: utils/signal.ts (createSignal)
│   ├── 依赖: utils/slowOperations.ts (jsonStringify)
│   ├── 依赖: utils/user.ts (getUserForGrowthBook, GitHubActionsMetadata)
│   └── 依赖: firstPartyEventLogger.ts (is1PEventLoggingEnabled, logGrowthBookExperimentTo1P)
│
├── metadata.ts
│   ├── 依赖: path (extname)
│   ├── 依赖: lodash-es/memoize
│   ├── 依赖: bootstrap/state.ts (getSessionId, getIsInteractive, etc.)
│   ├── 依赖: utils/env.ts, utils/envDynamic.ts
│   ├── 依赖: utils/betas.ts (getModelBetas)
│   ├── 依赖: utils/model/model.ts (getMainLoopModel)
│   ├── 依赖: utils/auth.ts (isClaudeAISubscriber, getSubscriptionType)
│   ├── 依赖: utils/git.ts (getRepoRemoteHash)
│   ├── 依赖: utils/platform.ts (getWslVersion, getLinuxDistroInfo, detectVcs)
│   ├── 依赖: utils/agentContext.ts (getAgentContext)
│   ├── 依赖: utils/teammate.ts (getAgentId, getParentSessionId, etc.)
│   ├── 依赖: types/generated/events_mono/* (protobuf 类型)
│   └── 依赖: bun:bundle (feature)
│
├── sink.ts
│   ├── 依赖: datadog.ts (trackDatadogEvent)
│   ├── 依赖: firstPartyEventLogger.ts (logEventTo1P, shouldSampleEvent)
│   ├── 依赖: growthbook.ts (checkStatsigFeatureGate_CACHED_MAY_BE_STALE)
│   ├── 依赖: index.ts (attachAnalyticsSink, stripProtoFields)
│   └── 依赖: sinkKillswitch.ts (isSinkKilled)
│
└── sinkKillswitch.ts
    └── 依赖: growthbook.ts (getDynamicConfig_CACHED_MAY_BE_STALE)
```

### 5.3 调用方统计

通过代码搜索统计，analytics 模块被以下模块广泛引用：

**高频调用模块（>10 次 logEvent）**
- `src/main.tsx` - 生命周期事件
- `src/query.ts` - API 查询事件
- `src/setup.ts` - 启动事件
- `src/bridge/*.ts` - 桥接相关事件
- `src/hooks/*.tsx` - 用户交互事件
- `src/tools/*Tool.tsx` - 工具使用事件
- `src/services/api/*.ts` - API 错误/成功事件
- `src/services/mcp/*.ts` - MCP 相关事件
- `src/utils/*.ts` - 各种工具函数

**GrowthBook 使用方**
- `src/main.tsx` - 特性开关检查
- `src/utils/model/antModels.ts` - 模型选择
- `src/utils/permissions/*.ts` - 权限门控
- `src/services/compact/*.ts` - 压缩配置
- `src/hooks/useMainLoopModel.ts` - 模型切换

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 启动时序风险

**风险描述**：`logEvent` 在 `attachAnalyticsSink()` 前被调用时，事件会被缓存到内存队列。如果进程在 sink 附加前崩溃，这些事件将丢失。

**代码位置**：`index.ts:139-142`

```typescript
if (sink === null) {
  eventQueue.push({ eventName, metadata, async: false })
  return  // 事件仅保存在内存中
}
```

**缓解措施**：`setup.ts:371` 中 `initSinks()` 在 `logEvent('tengu_started')` 之前调用。

#### 6.1.2 GrowthBook 初始化阻塞

**风险描述**：`initializeGrowthBook()` 会阻塞最多 5 秒等待网络响应，可能拖慢启动。

**代码位置**：`growthbook.ts:555`

```typescript
const initialized = thisClient.init({ timeout: 5000 })
```

**缓解措施**：使用 `getFeatureValue_CACHED_MAY_BE_STALE` 替代阻塞调用。

#### 6.1.3 磁盘空间风险

**风险描述**：失败事件持久化到 `~/.claude/telemetry/`，如果网络长期不可用，可能积累大量文件。

**代码位置**：`firstPartyEventLoggingExporter.ts:148-153`

```typescript
private getCurrentBatchFilePath(): string {
  return path.join(
    getStorageDir(),
    `${FILE_PREFIX}${getSessionId()}.${BATCH_UUID}.json`,
  )
}
```

**缓解措施**：最大重试次数为 8 次，之后丢弃事件。

#### 6.1.4 PII 泄露风险

**风险描述**：`AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` 类型标记依赖开发者自觉使用，无法强制阻止敏感数据传入。

**代码位置**：`metadata.ts:57`

```typescript
export type AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS = never
// 仅通过类型提示，运行时不检查
```

### 6.2 边界条件

| 边界条件 | 行为 |
|---------|------|
| `NODE_ENV=test` | 完全禁用分析 |
| `DISABLE_TELEMETRY=1` | 禁用遥测和反馈调查 |
| `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` | 禁用所有非必要流量 |
| `CLAUDE_CODE_USE_BEDROCK/VERTEX/FOUNDRY=1` | 禁用分析（第三方云）|
| 无网络连接 | 事件持久化到磁盘，指数退避重试 |
| OAuth Token 过期 | 1P 事件以无认证方式发送 |
| Trust Dialog 未接受 | 跳过需要 auth 的操作 |
| 事件队列满 (8192) | OTel SDK 自动丢弃最旧事件 |

### 6.3 改进建议

#### 6.3.1 增加启动时事件持久化

**建议**：在 `attachAnalyticsSink` 前的事件也持久化到磁盘，防止启动崩溃导致事件丢失。

```typescript
// 建议修改 index.ts
if (sink === null) {
  eventQueue.push({ eventName, metadata, async: false })
  // 可选：紧急持久化关键事件
  if (isCriticalEvent(eventName)) {
    void persistEventToDisk({ eventName, metadata })
  }
  return
}
```

#### 6.3.2 优化 GrowthBook 初始化

**建议**：将 `initializeGrowthBook` 改为完全非阻塞，使用磁盘缓存 + 后台刷新模式。

```typescript
// 建议：默认使用缓存，后台静默刷新
export async function initializeGrowthBookNonBlocking(): Promise<void> {
  // 立即使用磁盘缓存
  loadCachedFeatures()
  // 后台刷新
  void refreshFeaturesInBackground()
}
```

#### 6.3.3 增加遥测健康检查

**建议**：添加自监控指标，跟踪事件丢失率、导出延迟等指标。

```typescript
// 建议新增
export type AnalyticsHealth = {
  queuedEvents: number
  pendingExports: number
  failedBatches: number
  lastExportLatencyMs: number
  datadogFlushQueueSize: number
}
```

#### 6.3.4 统一 PII 检查

**建议**：在运行时增加敏感数据检测（如路径模式、代码片段特征）。

```typescript
// 建议新增到 metadata.ts
function detectPotentialPII(value: unknown): string[] {
  const warnings: string[] = []
  const str = String(value)
  // 检测绝对路径
  if (/^\/[\w\/]+/.test(str) || /^[A-Z]:\\/.test(str)) {
    warnings.push('potential file path detected')
  }
  // 检测代码片段
  if (/function\s+\w+|const\s+\w+\s*=/.test(str)) {
    warnings.push('potential code snippet detected')
  }
  return warnings
}
```

#### 6.3.5 优化磁盘清理

**建议**：定期清理过期的失败事件文件。

```typescript
// 建议新增到 firstPartyEventLoggingExporter.ts
private async cleanupStaleFiles(maxAgeMs: number = 7 * 24 * 60 * 60 * 1000): Promise<void> {
  const files = await readdir(getStorageDir())
  const now = Date.now()
  for (const file of files) {
    const stat = await stat(path.join(getStorageDir(), file))
    if (now - stat.mtimeMs > maxAgeMs) {
      await unlink(path.join(getStorageDir(), file))
    }
  }
}
```

#### 6.3.6 增加测试覆盖

**现状**：该模块目前**没有单元测试文件**（`src/services/analytics/__tests__/*` 不存在）。

**建议**：为以下关键路径添加测试：
- `shouldSampleEvent` 采样逻辑
- `FirstPartyEventLoggingExporter` 重试逻辑
- `stripProtoFields` PII 剥离
- `to1PEventFormat` 格式转换
- GrowthBook 客户端生命周期

---

## 附录：关键配置项

| 环境变量 | 作用 |
|---------|------|
| `DISABLE_TELEMETRY` | 禁用遥测 |
| `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` | 禁用所有非必要网络流量 |
| `CLAUDE_CODE_USE_BEDROCK/VERTEX/FOUNDRY` | 使用第三方云服务（禁用1P分析）|
| `CLAUDE_INTERNAL_FC_OVERRIDES` | GrowthBook 特性覆盖（ant-only）|
| `CLAUDE_CODE_GB_BASE_URL` | GrowthBook API 基础 URL |
| `CLAUDE_CODE_DATADOG_FLUSH_INTERVAL_MS` | Datadog 刷新间隔（测试用）|
| `OTEL_LOGS_EXPORT_INTERVAL` | OTel 日志导出间隔 |
| `OTEL_LOG_TOOL_DETAILS` | 启用工具详情日志 |
| `USER_TYPE=ant` | 启用调试日志和内部功能 |

---

*文档生成时间: 2026-04-01*
*研究范围: src/services/analytics/*
*模型: k2p5*
