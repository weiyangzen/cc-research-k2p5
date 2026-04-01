# src/utils/telemetry 目录深度研究文档

## 1. 场景与职责

### 1.1 整体定位
`src/utils/telemetry` 是 Claude Code 的**遥测与可观测性核心模块**，负责：
- **OpenTelemetry (OTel) 集成**：指标(Metrics)、日志(Logs)、链路追踪(Traces)的采集与导出
- **BigQuery 内部指标上报**：Anthropic 内部使用的产品分析数据
- **Perfetto 性能追踪**：Chrome Trace Event 格式的性能分析（Ant 内部使用）
- **Session Tracing**：用户交互会话的详细链路追踪（Beta 功能）
- **插件/技能遥测**：插件生命周期、技能加载的埋点上报

### 1.2 使用场景
| 场景 | 说明 |
|------|------|
| **3P 客户遥测** | 企业用户配置 OTLP Endpoint，将指标导出到自有可观测平台 |
| **内部产品分析** | API 客户、C4E/Team 用户的指标上报到 BigQuery |
| **性能调试** | 开发者使用 Perfetto 追踪 API 调用、工具执行耗时 |
| **详细链路追踪** | Beta Tracing 提供完整的请求-响应上下文 |

---

## 2. 功能点目的

### 2.1 instrumentation.ts - OTel 基础设施
**核心职责**：初始化 OpenTelemetry SDK，配置 exporters 和 providers

**关键功能**：
- **多协议导出支持**：OTLP (grpc/http-json/http-protobuf)、Prometheus、Console
- **动态懒加载**：gRPC 模块按需加载，减少启动开销 (~700KB)
- **环境变量适配**：支持 `ANT_OTEL_*` 前缀（内部用户）和标准 `OTEL_*` 变量
- **Beta Tracing 独立链路**：`ENABLE_BETA_TRACING_DETAILED=1` 时启用独立导出端点

### 2.2 events.ts - 事件日志
**核心职责**：结构化事件上报（非指标类业务事件）

**关键功能**：
- `logOTelEvent()`：通用事件上报接口
- 用户提示词脱敏：`redactIfDisabled()` 根据 `OTEL_LOG_USER_PROMPTS` 控制
- 事件序列号：保证同一会话内事件顺序
- 与 1P 事件系统解耦：独立的事件 logger

### 2.3 sessionTracing.ts - 会话链路追踪
**核心职责**：用户交互级别的分布式追踪

**Span 类型**：
| Span | 说明 | 生命周期 |
|------|------|----------|
| `interaction` | 用户一次完整交互（输入→响应） | REPL 输入处理开始/结束 |
| `llm_request` | LLM API 调用 | API 请求开始/响应完成 |
| `tool` | 工具调用（含权限等待） | 工具选择→执行完成 |
| `tool.blocked_on_user` | 等待用户授权 | 权限请求→用户决策 |
| `tool.execution` | 工具实际执行 | 钩子处理→执行完成 |
| `hook` | 插件钩子执行（Beta） | 钩子触发→完成 |

### 2.4 perfettoTracing.ts - 性能追踪（Ant-Only）
**核心职责**：Chrome Trace Event 格式的高精度性能数据

**追踪维度**：
- API 调用：TTFT、TTLT、Token 用量、缓存命中率
- 工具执行：耗时、成功/失败状态
- 用户输入等待：决策来源、耗时
- Agent 层级：父子关系、进程/线程映射

**数据管理**：
- 最大事件数限制：100,000（防内存溢出）
- 定期写入：支持 `CLAUDE_CODE_PERFETTO_WRITE_INTERVAL_S` 配置
- 过期 Span 清理：30 分钟 TTL

### 2.5 betaSessionTracing.ts - 详细追踪（Beta）
**核心职责**：增强型追踪，包含敏感内容（需显式启用）

**数据内容**：
- System Prompt：仅当哈希变化时上报完整内容
- 工具定义：哈希去重，避免重复上报
- new_context：增量消息追踪，只上报新增内容
- 模型输出：文本输出（所有用户）、思考输出（Ant-Only）

**可见性控制**：
| 内容 | 外部用户 | Ant 用户 |
|------|----------|----------|
| System prompts | ✅ | ✅ |
| Model output | ✅ | ✅ |
| Thinking output | ❌ | ✅ |
| Tools | ✅ | ✅ |

### 2.6 bigqueryExporter.ts - 内部指标导出
**核心职责**：将指标导出到 Anthropic BigQuery（API 客户、C4E/Team 用户）

**数据转换**：
- OTEL ResourceMetrics → InternalMetricsPayload
- 强制 DELTA 聚合（避免影响 CC Productivity Dashboard）
- 用户类型识别：`claude_ai` vs `api`

### 2.7 pluginTelemetry.ts - 插件遥测
**核心职责**：插件生命周期和调用的隐私安全遥测

**隐私设计（Twin-Column 模式）**：
- `_PROTO_*` 列：原始值（PII 标记，受限访问）
- `*_redacted` 列：脱敏值（第三方插件显示为 `third-party`）
- `plugin_id_hash`：SHA256 哈希，用于聚合分析而不暴露名称

### 2.8 skillLoadedEvent.ts - 技能加载事件
**核心职责**：会话启动时上报可用技能列表

---

## 3. 具体技术实现

### 3.1 OTel 初始化流程

```typescript
// entrypoints/init.ts
initializeTelemetryAfterTrust() {
  if (isEligibleForRemoteManagedSettings()) {
    // 等待远程配置加载完成
    waitForRemoteManagedSettingsToLoad()
      .then(() => doInitializeTelemetry())
  } else {
    doInitializeTelemetry()
  }
}

async function setMeterState() {
  const { initializeTelemetry } = await import('../utils/telemetry/instrumentation.js')
  const meter = await initializeTelemetry()
  setMeter(meter, createAttributedCounter)
}
```

**关键代码路径**：
1. `init.ts:247` - `initializeTelemetryAfterTrust()` 信任对话框后调用
2. `instrumentation.ts:421` - `initializeTelemetry()` 主初始化函数
3. `instrumentation.ts:87` - `bootstrapTelemetry()` 环境变量预处理
4. `state.ts:948` - `setMeter()` 保存 meter 到全局状态

### 3.2 Session Tracing 上下文管理

```typescript
// sessionTracing.ts
const interactionContext = new AsyncLocalStorage<SpanContext | undefined>()
const toolContext = new AsyncLocalStorage<SpanContext | undefined>()
const activeSpans = new Map<string, WeakRef<SpanContext>>()
const strongSpans = new Map<string, SpanContext>()
```

**设计要点**：
- `AsyncLocalStorage`：保持异步上下文中的当前 Span
- `WeakRef`：允许 GC 回收已结束的 Span，防止内存泄漏
- `strongSpans`：为不在 ALS 中的 Span（如 LLM 请求）提供强引用
- 清理间隔：60 秒检查一次过期 Span（30 分钟 TTL）

### 3.3 Perfetto 事件结构

```typescript
// perfettoTracing.ts
export type TraceEvent = {
  name: string        // 事件名称
  cat: string         // 类别（api/tool/user_input/interaction）
  ph: TraceEventPhase // 阶段（B/E/X/i/C）
  ts: number          // 时间戳（微秒，相对 trace 开始）
  pid: number         // 进程 ID（Agent 映射）
  tid: number         // 线程 ID（Agent 名称哈希）
  dur?: number        // 持续时间（X 事件）
  args?: Record<string, unknown> // 附加数据
}
```

**Agent 映射策略**：
- 主会话：pid=1
- 子 Agent：递增分配 pid（`getProcessIdForAgent()`）
- tid：`djb2Hash(agentName)` 确保同一 Agent 在同一线程

### 3.4 Beta Tracing 内容去重

```typescript
// betaSessionTracing.ts
const seenHashes = new Set<string>()
const lastReportedMessageHash = new Map<string, string>()

function hashSystemPrompt(systemPrompt: string): string {
  return `sp_${shortHash(systemPrompt)}` // sp_ + SHA256 前 12 位
}

// 仅当哈希未见过时才上报完整内容
if (!seenHashes.has(promptHash)) {
  seenHashes.add(promptHash)
  logOTelEvent('system_prompt', { system_prompt: truncatedPrompt, ... })
}
```

### 3.5 BigQuery 导出协议

```typescript
// bigqueryExporter.ts
interface InternalMetricsPayload {
  resource_attributes: Record<string, string>
  metrics: Metric[]
}

interface Metric {
  name: string
  description?: string
  unit?: string
  data_points: DataPoint[]
}

interface DataPoint {
  attributes: Record<string, string>
  value: number
  timestamp: string // ISO 8601
}
```

**端点**：`https://api.anthropic.com/api/claude_code/metrics`

### 3.6 关键环境变量

| 变量 | 说明 | 默认值 |
|------|------|--------|
| `CLAUDE_CODE_ENABLE_TELEMETRY` | 启用 3P OTLP 导出 | - |
| `OTEL_METRICS_EXPORTER` | 指标导出器（otlp/prometheus/console） | - |
| `OTEL_LOGS_EXPORTER` | 日志导出器 | - |
| `OTEL_TRACES_EXPORTER` | 链路导出器 | - |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | OTLP 端点 | - |
| `OTEL_EXPORTER_OTLP_PROTOCOL` | 协议（grpc/http/json/protobuf） | http/protobuf |
| `ENABLE_BETA_TRACING_DETAILED` | 启用详细追踪 | - |
| `BETA_TRACING_ENDPOINT` | Beta 追踪独立端点 | - |
| `CLAUDE_CODE_PERFETTO_TRACE` | 启用 Perfetto 追踪 | - |
| `OTEL_LOG_USER_PROMPTS` | 记录用户提示词原文 | - |
| `OTEL_LOG_TOOL_CONTENT` | 记录工具输入/输出内容 | - |

---

## 4. 关键代码路径与文件引用

### 4.1 初始化调用链
```
main.tsx
  └─> init.ts:initializeTelemetryAfterTrust()
        ├─> [等待远程配置] 
        └─> instrumentation.ts:initializeTelemetry()
              ├─> bootstrapTelemetry()          // 环境变量处理
              ├─> initializePerfettoTracing()   // Perfetto 初始化
              ├─> getOtlpReaders()              // 指标 exporters
              ├─> getOtlpLogExporters()         // 日志 exporters
              ├─> getOtlpTraceExporters()       // 链路 exporters（增强遥测）
              └─> initializeBetaTracing()       // Beta 追踪独立链路
```

### 4.2 交互追踪调用链
```
processTextPrompt.ts:processTextPrompt()
  └─> sessionTracing.ts:startInteractionSpan(userPrompt)
        ├─> perfettoTracing.ts:startInteractionPerfettoSpan()
        └─> [创建 OTel Span，设置 ALS 上下文]

REPL.tsx
  └─> endInteractionSpan()  // 交互结束时调用
```

### 4.3 LLM 请求追踪调用链
```
claude.ts:queryModel()
  ├─> sessionTracing.ts:startLLMRequestSpan(model, newContext, messagesForAPI)
  │     ├─> perfettoTracing.ts:startLLMRequestPerfettoSpan()
  │     └─> [创建 Span，记录到 activeSpans/strongSpans]
  │
  ├─> [API 请求执行...]
  │
  └─> logging.ts:logAPISuccessAndDuration()
        └─> sessionTracing.ts:endLLMRequestSpan(llmSpan, metadata)
              ├─> perfettoTracing.ts:endLLMRequestPerfettoSpan()
              └─> [结束 Span，清理引用]
```

### 4.4 工具执行追踪调用链
```
toolExecution.ts:executeTool()
  ├─> sessionTracing.ts:startToolSpan(toolName, attributes, toolInput)
  ├─> [权限检查]
  ├─> sessionTracing.ts:startToolBlockedOnUserSpan()  // 如需用户确认
  ├─> sessionTracing.ts:endToolBlockedOnUserSpan()    // 用户决策后
  ├─> sessionTracing.ts:startToolExecutionSpan()      // 实际执行
  ├─> [工具执行...]
  └─> sessionTracing.ts:endToolSpan(result, tokens)
        └─> perfettoTracing.ts:endToolPerfettoSpan()
```

### 4.5 事件上报调用链
```
[各业务模块]
  ├─> events.ts:logOTelEvent(eventName, metadata)
  │     ├─> [获取 eventLogger from state]
  │     ├─> [构建属性：时间戳、序列号、prompt.id、workspace.host_paths]
  │     └─> eventLogger.emit()
  │
  ├─> betaSessionTracing.ts  // Beta 追踪内部事件
  │     ├─> logOTelEvent('system_prompt', ...)
  │     └─> logOTelEvent('tool', ...)
  │
  └─> [Feedback Survey 等模块]
        └─> logOTelEvent('feedback_survey', ...)
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 依赖模块 | 用途 |
|----------|------|
| `bootstrap/state.ts` | 全局状态管理（meter、logger、tracer providers） |
| `utils/telemetryAttributes.ts` | 构建通用遥测属性（user.id、session.id、org.id 等） |
| `utils/auth.ts` | 获取用户订阅类型、OAuth 信息 |
| `utils/envUtils.ts` | 环境变量解析 |
| `utils/debug.ts` | 调试日志 |
| `services/analytics/*` | 1P 事件系统交互 |

### 5.2 外部依赖（OpenTelemetry）

```typescript
// instrumentation.ts 导入
@opentelemetry/api              // OTel API（trace、metrics、context）
@opentelemetry/api-logs          // Logs API
@opentelemetry/sdk-metrics       // Metrics SDK
@opentelemetry/sdk-logs          // Logs SDK
@opentelemetry/sdk-trace-base    // Tracing SDK
@opentelemetry/resources         // Resource 检测
@opentelemetry/semantic-conventions  // 标准属性名

// 条件导入（懒加载）
@opentelemetry/exporter-metrics-otlp-grpc
@opentelemetry/exporter-metrics-otlp-http
@opentelemetry/exporter-metrics-otlp-proto
@opentelemetry/exporter-logs-otlp-grpc
@opentelemetry/exporter-logs-otlp-http
@opentelemetry/exporter-logs-otlp-proto
@opentelemetry/exporter-trace-otlp-grpc
@opentelemetry/exporter-trace-otlp-http
@opentelemetry/exporter-trace-otlp-proto
@opentelemetry/exporter-prometheus
```

### 5.3 配置依赖

| 配置来源 | 说明 |
|----------|------|
| 环境变量 | `OTEL_*`、`CLAUDE_CODE_*`、`ANT_OTEL_*` |
| 远程托管配置 | `remoteManagedSettings` 中的遥测配置 |
| GrowthBook | `enhanced_telemetry_beta`、`tengu_trace_lantern` 等开关 |
| 组织策略 | `checkMetricsEnabled()` 检查组织级禁用 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 内存泄漏风险
**问题**：`activeSpans` Map 可能积累未结束的 Span
**缓解**：
- 30 分钟 TTL 清理机制（`ensureCleanupInterval()`）
- `WeakRef` 允许 GC 回收已结束的 Span
- 进程退出时强制清理

#### 6.1.2 敏感数据泄露风险
**问题**：Beta Tracing 可能记录 system prompt、用户输入
**缓解**：
- 需要显式启用 `ENABLE_BETA_TRACING_DETAILED=1`
- 外部用户默认禁用 thinking output
- 内容截断（60KB Honeycomb 限制）
- 哈希去重减少重复上报

#### 6.1.3 导出超时阻塞退出
**问题**：OTel 导出可能阻塞进程退出
**缓解**：
- `telemetryTimeout()` 包装所有关闭操作
- 默认 2 秒超时（`CLAUDE_CODE_OTEL_SHUTDOWN_TIMEOUT_MS`）
- 并行执行 flush + shutdown，避免瀑布延迟

#### 6.1.4 高基数指标风险
**问题**：metrics 维度过多可能导致存储/查询问题
**缓解**：
- 默认包含 session.id，但可通过 `OTEL_METRICS_INCLUDE_SESSION_ID=0` 禁用
- 文件系统路径仅记录在事件（Events）中，不在指标（Metrics）中

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| 测试环境 (`NODE_ENV=test`) | 事件自动丢弃（`events.ts:38`） |
| 无 Event Logger | 仅警告一次，不阻塞业务 |
| 并行 LLM 请求 | 必须传入 span 引用，避免响应错配 |
| 进程异常退出 | `process.on('exit')` 同步写入 Perfetto 追踪 |
| 远程配置加载失败 | 使用本地配置继续初始化 |

### 6.3 改进建议

#### 6.3.1 短期优化
1. **Span 生命周期监控**：添加 metrics 统计 `activeSpans` 大小，及时发现泄漏
2. **导出失败重试**：当前 BigQuery 导出失败仅记录日志，建议增加指数退避重试
3. **配置热更新**：支持远程配置变更后动态调整采样率

#### 6.3.2 中期改进
1. **统一采样策略**：当前 metrics/logs/traces 各自独立控制，建议统一采样决策
2. **性能优化**：`getTelemetryAttributes()` 每次调用都重新计算，可添加缓存
3. **错误分类细化**：`classifyToolError` 可扩展更多错误类型

#### 6.3.3 长期架构
1. **遥测插件化**：将不同 exporter 抽象为插件，支持动态加载
2. **边缘聚合**：长会话场景下本地预聚合指标，减少网络请求
3. **A/B 测试集成**：遥测数据与 GrowthBook 实验关联，支持实验效果分析

### 6.4 测试建议

当前目录缺乏单元测试，建议补充：
- `sessionTracing.ts`：Span 生命周期、并行请求处理
- `perfettoTracing.ts`：事件上限截断、过期清理
- `betaSessionTracing.ts`：哈希去重逻辑、内容截断
- `bigqueryExporter.ts`：数据格式转换、错误处理

---

## 附录：文件清单

| 文件 | 行数 | 职责 |
|------|------|------|
| `instrumentation.ts` | 825 | OTel SDK 初始化、exporters 配置 |
| `sessionTracing.ts` | 927 | 会话链路追踪 Span 管理 |
| `perfettoTracing.ts` | 1118 | Chrome Trace 性能追踪 |
| `betaSessionTracing.ts` | 491 | 详细追踪（Beta） |
| `bigqueryExporter.ts` | 252 | BigQuery 指标导出 |
| `events.ts` | 75 | 事件日志上报 |
| `pluginTelemetry.ts` | 289 | 插件遥测工具函数 |
| `skillLoadedEvent.ts` | 39 | 技能加载事件 |
| `logger.ts` | 26 | OTel 诊断日志适配 |

---

*文档生成时间：2026-04-01*
*研究范围：src/utils/telemetry 目录及其直接依赖*
