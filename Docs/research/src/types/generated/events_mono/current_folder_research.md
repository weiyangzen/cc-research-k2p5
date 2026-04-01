# 研究文档：src/types/generated/events_mono

> 研究范围：`src/types/generated/events_mono` 目录及其直接代码上下文（调用方、被调用方、配置、脚本）。
> 执行器：kimi | 模型：k2p5

---

## 场景与职责

### 目录定位

`src/types/generated/events_mono` 是 Claude Code 内部**第一方事件日志系统（1P Event Logging）**的**Protobuf 生成类型根目录**。该目录下的所有 `.ts` 文件均由 `protoc-gen-ts_proto` 从 monorepo 的 protobuf schema 自动生成，作为客户端代码与后端 BigQuery/Statsig 数据管道之间的**结构契约（structural contract）**。

### 核心职责

1. **事件结构契约**：为 Claude Code 内部事件（`ClaudeCodeInternalEvent`）和 GrowthBook 实验事件（`GrowthbookExperimentEvent`）提供不可变的类型定义。
2. **序列化/反序列化支持**：每个消息类型附带 `fromJSON`、`toJSON`、`create`、`fromPartial` 四个标准方法，供上游 exporter 将运行时对象转换为发往 `/api/event_logging/batch` 的 JSON 载荷。
3. **认证上下文标准化**：通过 `PublicApiAuth` 统一事件中的用户/组织标识字段，确保服务端注入逻辑与客户端透传逻辑一致。
4. **跨系统数据对齐**：注释中明确指向 `claude-cli-internal/src/services/statsig.ts` 和 BigQuery 表 `proj-product-data-nhme.raw_statsig_internal_tools.events`，说明该 schema 是 Statsig、1P API、BQ 三方的共同数据源。

### 使用场景矩阵

| 场景 | 涉及文件 | 说明 |
|------|----------|------|
| 内部遥测事件上报 | `claude_code_internal_event.ts` | 工具调用、API 请求、会话生命周期等事件 |
| A/B 实验曝光追踪 | `growthbook_experiment_event.ts` | GrowthBook 实验分配事件写入 1P 管道 |
| 认证审计与分群 | `auth.ts` | OAuth 账户/组织 UUID 随事件透传 |
| 环境元数据对齐 | `claude_code_internal_event.ts` 中的 `EnvironmentMetadata` | 40+ 维度的客户端环境快照 |

---

## 功能点目的

### 1. ClaudeCodeInternalEvent — 内部事件主结构

**文件**：`claude_code/v1/claude_code_internal_event.ts`（865 行）

**设计目的**：
- 统一 Claude Code CLI 产生的所有内部事件的字段命名、类型和序列化行为。
- 兼容 Statsig 的历史 schema（注释：`This schema matches the structure in claude-cli-internal/src/services/statsig.ts`）。
- 支持多入口场景：CLI 主进程、GitHub Actions、Slack 集成、Remote/Conductor、Swarm Agent、Local Agent 等。

**顶层关键字段**（共 30+ 个）：

| 字段 | 类型 | 业务含义 |
|------|------|----------|
| `event_name` | `string` | 事件名，如 `tengu_api_success`、`tengu_tool_use_success` |
| `client_timestamp` | `Date` | 客户端产生时间 |
| `server_timestamp` | `Date` | API 端点自动注入 |
| `event_id` | `string` | API 端点自动生成的唯一标识 |
| `session_id` | `string` | 当前会话 ID |
| `model` | `string` | 使用的模型名称 |
| `env` | `EnvironmentMetadata` | 环境上下文（见下文） |
| `auth` | `PublicApiAuth` | 认证上下文 |
| `process` | `string` | Base64 编码的进程指标 JSON |
| `additional_metadata` | `string` | Base64 编码的事件专属附加元数据 JSON |
| `device_id` | `string` | 设备/用户标识 |
| `email` | `string` | 用户邮箱 |
| `swe_bench_run_id` / `instance_id` / `task_id` | `string` | SWE-bench 评测追踪 |
| `agent_id` / `parent_session_id` / `agent_type` | `string` | Swarm/Subagent 身份 |
| `team_name` | `string` | 团队名称 |
| `skill_name` / `plugin_name` / `marketplace_name` | `string` | 技能/插件/市场名称（PII-tagged，来自 `_PROTO_*` 键） |
| `slack` | `SlackContext` | Claude-in-Slack 专属上下文 |

**子结构 1：EnvironmentMetadata**

包含 40+ 个字段，覆盖以下维度：
- **平台与运行时**：`platform`, `platform_raw`, `arch`, `node_version`, `terminal`, `package_managers`, `runtimes`, `is_running_with_bun`
- **部署与 CI**：`is_ci`, `is_github_action`, `is_claude_code_action`, `deployment_environment`, `build_time`, `version`, `version_base`
- **GitHub Actions 专属**：`github_event_name`, `github_actions_runner_environment`, `github_actions_runner_os`, `github_action_ref`, `github_actions_metadata`（嵌套 `GitHubActionsMetadata`）
- **远程与容器**：`is_claude_code_remote`, `remote_environment_type`, `claude_code_container_id`, `claude_code_remote_session_id`, `is_conductor`, `is_local_agent_mode`
- **Linux 细节**：`wsl_version`, `linux_distro_id`, `linux_distro_version`, `linux_kernel`
- **其他**：`vcs`, `tags`, `coworker_type`（feature-gated）

**子结构 2：GitHubActionsMetadata**
- `actor_id`, `repository_id`, `repository_owner_id`

**子结构 3：SlackContext**
- `slack_team_id`, `is_enterprise_install`, `trigger`, `creation_method`

### 2. PublicApiAuth — 认证上下文

**文件**：`common/v1/auth.ts`（100 行）

**设计目的**：
- 在事件 schema 中标准化认证信息的注入点。
- 注释明确说明：`PublicApiAuth contains authentication context automatically injected by the API`。

**字段**：
- `account_id`: `number` — **服务端自动注入**，客户端有意不填充（见 `metadata.ts:775` 注释：`account_id is intentionally omitted — only UUID fields are populated client-side`）。
- `account_uuid`: `string` — 客户端从 OAuth 信息中提取。
- `organization_uuid`: `string` — 客户端从 OAuth 信息中提取。

### 3. GrowthbookExperimentEvent — 实验曝光事件

**文件**：`growthbook/v1/growthbook_experiment_event.ts`（223 行）

**设计目的**：
- 将 GrowthBook SDK 的实验分配结果以结构化事件形式回写到 1P 事件管道，支持 BigQuery 与 GrowthBook 官方文档中的 `experiment_id` / `variation_id` 列映射（注释引用 https://docs.growthbook.io/guide/bigquery）。

**关键字段**：

| 字段 | 类型 | 映射说明 |
|------|------|----------|
| `event_id` | `string` | 去重键 |
| `timestamp` | `Date` | 对应 GrowthBook `timestamp` 列 |
| `experiment_id` | `string` | 实验追踪键 |
| `variation_id` | `number` | `0`=对照组，`1+`=变体 |
| `environment` | `string` | 实验环境（当前硬编码为 `production`） |
| `user_attributes` | `string` | 分配时刻的用户属性 JSON |
| `experiment_metadata` | `string` | 实验元数据 JSON |
| `device_id` / `session_id` / `anonymous_id` | `string` | 用户标识 |
| `auth` | `PublicApiAuth` | 认证上下文 |
| `event_metadata_vars` | `string` | 由 `internal-tools-common event_logging` 库自动填充 |

---

## 具体技术实现（关键流程/数据结构/协议/命令）

### 代码生成机制

所有文件头部均包含统一生成标记：

```typescript
// Code generated by protoc-gen-ts_proto. DO NOT EDIT.
// versions:
//   protoc-gen-ts_proto  v2.6.1
//   protoc               unknown
// source: events_mono/claude_code/v1/claude_code_internal_event.proto
```

**生成命令**（来自 `metadata.ts:819` 注释）：
```bash
bun run generate:proto
```

**Protobuf 源文件位置**（monorepo 内，非本仓库）：
- `event_schemas/.../claude_code/v1/claude_code_internal_event.proto`
- `event_schemas/.../growthbook/v1/growthbook_experiment_event.proto`
- `event_schemas/.../common/v1/auth.proto`

> 本仓库不持有 `.proto` 源文件，仅持有生成后的 TypeScript 产物。

### 生成的运行时 API

每个消息类型导出同名常量对象，实现 `MessageFns<T>` 接口：

```typescript
interface MessageFns<T> {
  fromJSON(object: any): T
  toJSON(message: T): unknown
  create<I extends Exact<DeepPartial<T>, I>>(base?: I): T
  fromPartial<I extends Exact<DeepPartial<T>, I>>(object: I): T
}
```

**使用模式**（在 `firstPartyEventLoggingExporter.ts` 中）：

```typescript
// 1. 构造消息（利用 fromPartial 的宽松类型）
const event = ClaudeCodeInternalEvent.fromPartial({
  event_name: 'tengu_api_success',
  client_timestamp: new Date(),
  env: { platform: 'darwin', ... },
})

// 2. 序列化为 JSON（实际发往 API 的 payload）
const json = ClaudeCodeInternalEvent.toJSON(event)
```

### 时间戳序列化协议

`claude_code_internal_event.ts` 和 `growthbook_experiment_event.ts` 均内联了以下时间戳处理逻辑：

```typescript
function fromJsonTimestamp(o: any): Date {
  if (o instanceof globalThis.Date) {
    return o
  } else if (typeof o === 'string') {
    return new globalThis.Date(o)
  } else {
    return fromTimestamp(Timestamp.fromJSON(o))
  }
}
```

**反序列化**：支持 `Date` 实例、ISO 8601 字符串、protobuf `Timestamp` 对象（`{seconds, nanos}`）。
**序列化**（`toJSON` 中）：`Date` 对象调用 `.toISOString()` 输出字符串。

### 从运行时数据到 API Payload 的完整流程

#### 步骤 1：元数据收集（`metadata.ts`）

`getEventMetadata()` 异步收集 `EventMetadata`（camelCase 内部类型），包含 `envContext`、`processMetrics` 等。

#### 步骤 2：格式转换（`metadata.ts` 中的 `to1PEventFormat`）

将内部类型转换为 proto 兼容的 snake_case 结构：

```typescript
const env: EnvironmentMetadata = {
  platform: envContext.platform,
  platform_raw: envContext.platformRaw,
  // ... 40+ 字段逐一映射
}
```

**关键设计决策**（`metadata.ts:812-819` 注释）：
> "env is typed as the proto-generated EnvironmentMetadata so that adding a field here that the proto doesn't define is a compile error. The generated toJSON() serializer silently drops unknown keys — a hand-written parallel type previously let #11318, #13924, #19448, and coworker_type all ship fields that never reached BQ."

这意味着 `events_mono` 下的生成类型不仅是文档，更是**编译时闸门**。

#### 步骤 3：事件发射（`firstPartyEventLogger.ts`）

- `logEventTo1P()` → 调用 OTel Logger (`com.anthropic.claude_code.events`) 发射 `LogRecord`
- `logGrowthBookExperimentTo1P()` → 同样发射，但 `attributes.event_type = 'GrowthbookExperimentEvent'`

#### 步骤 4：批量导出（`firstPartyEventLoggingExporter.ts`）

`BatchLogRecordProcessor` 按 `scheduledDelayMillis`（默认 10s）或 `maxExportBatchSize`（默认 200）触发 `export()`。

在 `transformLogsToEvents()` 中：

1. 过滤 `instrumentationScope.name === 'com.anthropic.claude_code.events'`
2. 若 `attributes.event_type === 'GrowthbookExperimentEvent'`，调用 `GrowthbookExperimentEvent.toJSON(...)`
3. 否则提取 `core_metadata`、`user_metadata`、`event_metadata`，调用 `to1PEventFormat()`，再调用 `ClaudeCodeInternalEvent.toJSON(...)`
4. **PII 字段处理**：从 `formatted.additional` 中解构 `_PROTO_skill_name`、`_PROTO_plugin_name`、`_PROTO_marketplace_name`，提升到 proto 顶层字段；剩余 `additional` 经 `stripProtoFields()` 防御性清理后作为 `additional_metadata`（Base64 编码）写入。

#### 步骤 5：网络发送

```typescript
axios.post('https://api.anthropic.com/api/event_logging/batch', {
  events: [
    { event_type: 'ClaudeCodeInternalEvent', event_data: /* toJSON 结果 */ },
    { event_type: 'GrowthbookExperimentEvent', event_data: /* toJSON 结果 */ },
  ]
})
```

### 失败重试与持久化

`FirstPartyEventLoggingExporter` 实现了磁盘持久化：
- 失败事件以 JSON Lines 格式写入 `~/.claude/telemetry/1p_failed_events.{sessionId}.{batchUuid}.json`
- 启动时自动重试历史批次
- 二次退避（quadratic backoff）：`delay = min(base * attempts², maxBackoff)`
- 最大尝试次数：8 次

### 初始化时序

在 `src/entrypoints/init.ts:94-105`：

```typescript
void Promise.all([
  import('../services/analytics/firstPartyEventLogger.js'),
  import('../services/analytics/growthbook.js'),
]).then(([fp, gb]) => {
  fp.initialize1PEventLogging()
  gb.onGrowthBookRefresh(() => {
    void fp.reinitialize1PEventLoggingIfConfigChanged()
  })
})
```

在 `src/utils/sinks.ts:15`：

```typescript
initializeAnalyticsSink() // 来自 sink.ts，将事件路由到 Datadog + 1P
```

---

## 关键代码路径与文件引用

### 目录结构

```
src/types/generated/events_mono/
├── claude_code/
│   └── v1/
│       └── claude_code_internal_event.ts   (865 lines)
├── common/
│   └── v1/
│       └── auth.ts                         (100 lines)
└── growthbook/
    └── v1/
        └── growthbook_experiment_event.ts  (223 lines)
```

### 引用关系图

```
┌─────────────────────────────────────────────────────────────────────┐
│                         调用方（上游）                               │
├─────────────────────────────────────────────────────────────────────┤
│ src/services/analytics/firstPartyEventLoggingExporter.ts            │
│   ├── import { ClaudeCodeInternalEvent } from .../claude_code/...   │
│   ├── import { GrowthbookExperimentEvent } from .../growthbook/...  │
│   └── 调用 .toJSON() 序列化后发往 /api/event_logging/batch          │
├─────────────────────────────────────────────────────────────────────┤
│ src/services/analytics/metadata.ts                                  │
│   ├── import type { EnvironmentMetadata } from .../claude_code/...  │
│   ├── import type { PublicApiAuth } from .../common/...             │
│   └── to1PEventFormat() 将运行时数据映射为 proto 结构               │
├─────────────────────────────────────────────────────────────────────┤
│ src/services/analytics/firstPartyEventLogger.ts                     │
│   └── 初始化 LoggerProvider，触发 exporter 工作流                   │
├─────────────────────────────────────────────────────────────────────┤
│ src/services/analytics/sink.ts                                      │
│   └── 将 logEvent() 路由到 1P（经 firstPartyEventLogger）           │
├─────────────────────────────────────────────────────────────────────┤
│ src/entrypoints/init.ts                                             │
│   └── 动态导入并 initialize1PEventLogging()                         │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    src/types/generated/events_mono/*                │
│                    （本研究目录 — 类型契约与序列化器）               │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                         被调用方（下游）                             │
├─────────────────────────────────────────────────────────────────────┤
│ Anthropic API: POST /api/event_logging/batch                        │
│ BigQuery: proj-product-data-nhme.raw_statsig_internal_tools.events  │
│ GrowthBook: 实验数据对接                                            │
└─────────────────────────────────────────────────────────────────────┘
```

### 精确行号引用

| 目标文件 | 引用文件 | 引用行号 | 用途 |
|----------|----------|----------|------|
| `claude_code_internal_event.ts` | `firstPartyEventLoggingExporter.ts` | 16 | 运行时导入 `ClaudeCodeInternalEvent` |
| `claude_code_internal_event.ts` | `metadata.ts` | 33 | 类型导入 `EnvironmentMetadata` |
| `auth.ts` | `metadata.ts` | 34 | 类型导入 `PublicApiAuth` |
| `auth.ts` | `firstPartyEventLoggingExporter.ts` | （间接通过 metadata） | 认证对象序列化 |
| `growthbook_experiment_event.ts` | `firstPartyEventLoggingExporter.ts` | 17 | 运行时导入 `GrowthbookExperimentEvent` |
| `claude_code_internal_event.ts` | `firstPartyEventLoggingExporter.ts` | 692, 729 | `ClaudeCodeInternalEvent.toJSON(...)` 调用 |
| `growthbook_experiment_event.ts` | `firstPartyEventLoggingExporter.ts` | 652 | `GrowthbookExperimentEvent.toJSON(...)` 调用 |
| `metadata.ts` | `metadata.ts` | 820 | `EnvironmentMetadata` 编译时闸门 |

---

## 依赖与外部交互

### 内部依赖

| 依赖模块 | 关系 | 说明 |
|----------|------|------|
| `src/services/analytics/metadata.ts` | 强依赖 | 将运行时 `EventMetadata` 转换为 proto 兼容结构 |
| `src/services/analytics/firstPartyEventLoggingExporter.ts` | 强依赖 | 唯一实际调用 `toJSON()` 的模块 |
| `src/services/analytics/firstPartyEventLogger.ts` | 间接依赖 | 初始化 exporter 和 OTel pipeline |
| `src/services/analytics/sink.ts` | 间接依赖 | 事件路由入口 |
| `src/types/generated/google/protobuf/timestamp.ts` | 被依赖 | 时间戳类型的生成实现 |
| `src/utils/user.ts` | 被依赖 | 提供 `CoreUserData`，在 `to1PEventFormat` 中映射为 `auth` 和 `github_actions_metadata` |
| `src/entrypoints/init.ts` | 被依赖 | 动态导入并初始化 1P 事件日志系统 |

### 外部 API 交互

**目标端点**：
- 生产环境：`https://api.anthropic.com/api/event_logging/batch`
- Staging：`https://api-staging.anthropic.com/api/event_logging/batch`（当 `ANTHROPIC_BASE_URL` 为 staging 时自动切换）

**请求协议**：HTTP POST，Content-Type: `application/json`

**Payload 结构**：
```typescript
type FirstPartyEventLoggingPayload = {
  events: Array<{
    event_type: 'ClaudeCodeInternalEvent' | 'GrowthbookExperimentEvent'
    event_data: unknown  // 即 protobuf toJSON() 的输出
  }>
}
```

**BigQuery 目标**：
- `proj-product-data-nhme.raw_statsig_internal_tools.events`

### Protobuf 编译依赖

- **生成器**：`protoc-gen-ts_proto` v2.6.1
- **源文件位置**：Monorepo 中的 `event_schemas/...` 路径（具体路径见 `metadata.ts:818` 注释 `go/cc-logging`）
- **生成命令**：`bun run generate:proto`
- **维护约束**：手动修改生成文件会在下次执行 `generate:proto` 时被覆盖

---

## 风险、边界与改进建议

### 当前风险

#### 1. 代码生成与手动修改的冲突风险
- **风险等级：高**
- 所有文件均为自动生成，但仓库中并无 CI 校验步骤确保 `.ts` 与 `.proto` 同步。
- 历史教训（`metadata.ts:815-819` 注释）：手写并行类型曾导致 `#11318, #13924, #19448, and coworker_type` 等字段无法到达 BigQuery。改用 proto 生成类型后，这一问题在编译期被捕获，但如果有人绕过类型检查直接修改生成文件，风险会重新暴露。

#### 2. `toJSON()` 静默丢弃未知键
- **风险等级：中高**
- 生成代码的 `toJSON()` 方法对未定义字段不做任何报错，直接忽略。这意味着如果 `metadata.ts` 的 `to1PEventFormat` 意外映射了一个拼写错误的字段，开发者可能在生产环境丢失数据数周后才通过 BQ 审计发现。
- 当前的缓解措施：将 `env` 显式标注为 `EnvironmentMetadata` 类型，利用 TypeScript 编译器拦截未知字段。

#### 3. `additional_metadata` 与 `process` 的类型安全薄弱
- **风险等级：中**
- 这两个字段在 proto 中定义为 `string`，但实际内容是 Base64 编码的 JSON。proto 层面无法对 JSON 结构进行约束，错误的数据结构只能在服务端解码时暴露。
- 当前 `metadata.ts:961` 中的实现：`Buffer.from(jsonStringify(processMetrics)).toString('base64')`

#### 4. 字段膨胀与维护成本
- **风险等级：中**
- `EnvironmentMetadata` 已膨胀至 40+ 个字段，且仍在增长（如近期新增的 `coworker_type`、`linux_distro_id`、`vcs` 等）。
- 每次新增字段需要跨 monorepo 协调：更新 proto → 重新生成 → 更新 `metadata.ts` 映射 → 部署。任何一步遗漏都会导致数据丢失。

#### 5. 认证字段的权限边界
- **风险等级：中低**
- `PublicApiAuth.account_id` 是 `number` 类型，但客户端**有意不填充**（`metadata.ts:775`）。如果未来有开发者误填充该字段，可能与服务器注入逻辑冲突。

### 边界情况

#### 1. 时间戳兼容性边界
- `fromJsonTimestamp` 支持三种输入：`Date` 实例、ISO 字符串、`{seconds, nanos}` 对象。
- 边界：非法字符串（如非 ISO 格式）会传递给 `new Date()`，产生 `Invalid Date`，但 `toJSON()` 会调用 `.toISOString()` 从而抛出运行时异常。

#### 2. 可选字段与空值
- 所有 proto 字段在 TypeScript 中均为可选（`?: type | undefined`）。
- `toJSON()` 对 `undefined` 值的处理：直接跳过，不写入 JSON 键。这减少了 payload 体积，但也意味着 BQ 中该字段为 `NULL`。
- 空字符串的处理：由于默认值是 `''`，如果调用方未显式设置，字段可能以空字符串形式被序列化（取决于 `fromPartial` 的输入）。

#### 3. 数组字段（`tags`）
- `tags` 在 `EnvironmentMetadata` 中是 `string[]`，但在内部 `EnvContext` 中是逗号分隔的字符串。`metadata.ts:856-860` 负责 split 和 trim。如果上游传入包含空 token 的字符串，filter(Boolean) 会将其移除。

#### 4. 失败事件磁盘持久化
- 失败事件以 JSON Lines 写入 `~/.claude/telemetry/`。
- 边界：如果磁盘满或权限不足，`appendEventsToFile` 会 catch 错误并调用 `logError`，事件将**永久丢失**（无二次降级路径）。

### 改进建议

#### 1. 建立生成产物校验机制
- 在 CI 中增加 `bun run generate:proto` 后的 `git diff --exit-code` 检查，确保提交中的生成文件与 proto 定义一致。
- 或在生成文件中注入 proto 文件的 hash，在构建时校验。

#### 2. 为 `additional_metadata` 和 `process` 增加运行时 schema 验证
- 引入轻量级验证（如 Zod）对序列化前的 JSON 结构进行校验，防止非法结构被 Base64 编码后发送。

#### 3. 拆分 `EnvironmentMetadata`
- 随着字段持续增长，建议按主题拆分为嵌套子消息（如 `PlatformMetadata`、`GitHubActionsMetadata`、`RemoteMetadata`），降低单消息的认知负荷和变更冲突概率。

#### 4. 增加序列化 round-trip 测试
- 当前仓库中未找到针对 `events_mono` 生成类型的单元测试。
- 建议添加测试：构造典型事件 → `toJSON()` → `fromJSON()` → 断言字段一致性。

#### 5. 改进失败事件的降级策略
- 当磁盘写入也失败时，考虑在内存中保留最近 N 条失败事件的摘要，或在下次成功导出时附带一个 `dropped_events_count` 诊断字段，以便在服务端观测数据丢失。

#### 6. 文档化字段语义
- 在 protobuf 源文件中为每个字段添加更详细的注释（尤其是 `additional_metadata` 中预期的键），使生成代码的 JSDoc 更完整，降低新开发者的理解成本。

---

## 附录：核心类型签名速查

### ClaudeCodeInternalEvent
```typescript
export interface ClaudeCodeInternalEvent {
  event_name?: string
  client_timestamp?: Date
  model?: string
  session_id?: string
  user_type?: string
  betas?: string
  env?: EnvironmentMetadata
  entrypoint?: string
  agent_sdk_version?: string
  is_interactive?: boolean
  client_type?: string
  process?: string
  additional_metadata?: string
  auth?: PublicApiAuth
  server_timestamp?: Date
  event_id?: string
  device_id?: string
  swe_bench_run_id?: string
  swe_bench_instance_id?: string
  swe_bench_task_id?: string
  email?: string
  agent_id?: string
  parent_session_id?: string
  agent_type?: string
  slack?: SlackContext
  team_name?: string
  skill_name?: string
  plugin_name?: string
  marketplace_name?: string
}
```

### GrowthbookExperimentEvent
```typescript
export interface GrowthbookExperimentEvent {
  event_id?: string
  timestamp?: Date
  experiment_id?: string
  variation_id?: number
  environment?: string
  user_attributes?: string
  experiment_metadata?: string
  device_id?: string
  auth?: PublicApiAuth
  session_id?: string
  anonymous_id?: string
  event_metadata_vars?: string
}
```

### PublicApiAuth
```typescript
export interface PublicApiAuth {
  account_id?: number
  organization_uuid?: string
  account_uuid?: string
}
```
