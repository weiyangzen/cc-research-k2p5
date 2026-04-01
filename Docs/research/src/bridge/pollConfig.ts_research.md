# pollConfig.ts 研究文档

## 场景与职责

`pollConfig.ts` 负责从 **GrowthBook** 获取桥接轮询间隔配置，并通过 **Zod schema** 进行校验，最后返回类型安全的 `PollIntervalConfig`。它是 `bridgeMain.ts`（独立桥接守护进程）和 `replBridge.ts`（v1 env-based REPL 桥接）共享的配置源，使运维团队能够通过单一 GrowthBook flag（`tengu_bridge_poll_interval_config`）对全量客户端的轮询频率进行实时调整。

该文件的存在意义在于：
- **集中化调参**：单点控制所有桥接实现的心跳与轮询节奏。
- **防御性校验**：防止 GrowthBook 配置中的“手滑”值（如把毫秒误填成 10）导致客户端对服务端发起 tight-loop 请求。
- **热更新**：使用 5 分钟缓存刷新窗口，配置变更可在不重启客户端的情况下逐步生效。

---

## 功能点目的

### 1. `getPollIntervalConfig()`
唯一导出的公共函数。行为：
1. 调用 `getFeatureValue_CACHED_WITH_REFRESH('tengu_bridge_poll_interval_config', DEFAULT_POLL_CONFIG, 5 * 60 * 1000)` 从 GrowthBook 读取原始 JSON。
2. 用 `pollIntervalConfigSchema().safeParse(raw)` 进行校验。
3. 若校验通过，返回解析后的对象；否则回退到 `DEFAULT_POLL_CONFIG`。

### 2. Schema 设计（防御性深度）
与 `pollConfigDefaults.ts` 不同，本文件在默认值之上增加了**运行时校验层**：
- **`.min(100)`**：所有 `poll_interval_ms_not_at_capacity` 及多会话对应字段必须 ≥100ms，防止 fat-finger。
- **`zeroOrAtLeast100` 自定义 refine**：`at_capacity` 相关字段允许为 `0`（表示禁用），或必须 ≥100ms。拒绝 1–99 之间的值，避免单位混淆（运维可能误以为是秒而输入 10）。
- **对象级 `.refine()`（两条）**：
  - 单会话 at-capacity 存活机制要求 `non_exclusive_heartbeat_interval_ms > 0` **或** `poll_interval_ms_at_capacity > 0`。
  - 多会话 at-capacity 存活机制要求 `non_exclusive_heartbeat_interval_ms > 0` **或** `multisession_poll_interval_ms_at_capacity > 0`。
  - 目的：防止运维同时把心跳和轮询都设为 0，导致 at-capacity 时没有任何 sleep，以 HTTP RTT 速度 tight-loop `/poll`。

---

## 具体技术实现

### 依赖导入
```ts
import { z } from 'zod/v4'
import { getFeatureValue_CACHED_WITH_REFRESH } from '../services/analytics/growthbook.js'
import { lazySchema } from '../utils/lazySchema.js'
import { DEFAULT_POLL_CONFIG, type PollIntervalConfig } from './pollConfigDefaults.js'
```

> `lazySchema` 的作用：延迟构造 Zod schema 对象，避免在模块加载时就实例化复杂的校验器，对启动性能有微优化。

### Schema 细节
```ts
const zeroOrAtLeast100 = { message: 'must be 0 (disabled) or ≥100ms' }

const pollIntervalConfigSchema = lazySchema(() =>
  z.object({
    poll_interval_ms_not_at_capacity: z.number().int().min(100),
    poll_interval_ms_at_capacity: z.number().int().refine(v => v === 0 || v >= 100, zeroOrAtLeast100),
    non_exclusive_heartbeat_interval_ms: z.number().int().min(0).default(0),
    multisession_poll_interval_ms_not_at_capacity: z.number().int().min(100).default(DEFAULT_POLL_CONFIG.multisession_poll_interval_ms_not_at_capacity),
    multisession_poll_interval_ms_partial_capacity: z.number().int().min(100).default(DEFAULT_POLL_CONFIG.multisession_poll_interval_ms_partial_capacity),
    multisession_poll_interval_ms_at_capacity: z.number().int().refine(v => v === 0 || v >= 100, zeroOrAtLeast100).default(DEFAULT_POLL_CONFIG.multisession_poll_interval_ms_at_capacity),
    reclaim_older_than_ms: z.number().int().min(1).default(5000),
    session_keepalive_interval_v2_ms: z.number().int().min(0).default(120_000),
  })
  .refine(cfg => cfg.non_exclusive_heartbeat_interval_ms > 0 || cfg.poll_interval_ms_at_capacity > 0, {
    message: 'at-capacity liveness requires non_exclusive_heartbeat_interval_ms > 0 or poll_interval_ms_at_capacity > 0',
  })
  .refine(cfg => cfg.non_exclusive_heartbeat_interval_ms > 0 || cfg.multisession_poll_interval_ms_at_capacity > 0, {
    message: 'at-capacity liveness requires non_exclusive_heartbeat_interval_ms > 0 or multisession_poll_interval_ms_at_capacity > 0',
  })
)
```

### 默认值来源
所有 `.default(...)` 均指向 `DEFAULT_POLL_CONFIG` 的对应字段，确保：
- GrowthBook 返回的 JSON 若缺少某些字段，不会导致整个对象解析失败。
- 但**若提供了字段却违反 refine/min**，则 `safeParse` 返回 `success: false`，整体回退到 `DEFAULT_POLL_CONFIG`（而不是部分信任）。

### 缓存策略
`getFeatureValue_CACHED_WITH_REFRESH` 的签名：
```ts
getFeatureValue_CACHED_WITH_REFRESH<T>(key, defaultValue, refreshWindowMs)
```
- 首次调用可能阻塞（从磁盘缓存或网络读取）。
- 5 分钟（300 秒）刷新窗口意味着：若上次读取在 5 分钟内，直接返回内存缓存；超出则后台刷新并返回旧值（非阻塞）。
- 实际行为取决于 `growthbook.ts` 的实现细节，但接口语义是“缓存优先 + 定期刷新”。

---

## 关键代码路径与文件引用

| 路径 | 关系 | 说明 |
|------|------|------|
| `src/bridge/pollConfig.ts` | **本文件** | GrowthBook 配置读取 + Zod 校验 |
| `src/bridge/pollConfigDefaults.ts` | 依赖 | `DEFAULT_POLL_CONFIG` 常量与 `PollIntervalConfig` 类型定义 |
| `src/bridge/bridgeMain.ts` | 调用方 | `runBridgeLoop` 中读取轮询配置管理多会话心跳 |
| `src/bridge/replBridge.ts` | 调用方（间接） | v1 `initBridgeCore` 通过 `getPollIntervalConfig` 注入的回调使用 |
| `src/bridge/initReplBridge.ts` | 调用方（间接） | 将 `getPollIntervalConfig` 作为参数传给 `initBridgeCore` |
| `src/services/analytics/growthbook.js` | 依赖 | `getFeatureValue_CACHED_WITH_REFRESH` |
| `src/utils/lazySchema.js` | 依赖 | `lazySchema` 延迟构造器 |

---

## 依赖与外部交互

### GrowthBook Flag
- **Key**: `tengu_bridge_poll_interval_config`
- **类型**: JSON 对象（结构同 `PollIntervalConfig`）
- **默认值**: `DEFAULT_POLL_CONFIG`
- **刷新窗口**: 5 分钟

### 与 `pollConfigDefaults.ts` 的关系
`pollConfigDefaults.ts` 只包含常量和类型，**不依赖 GrowthBook、Zod 或任何重型模块**。这使得 `daemonBridge.ts`（Agent SDK 侧）可以直接导入默认值，而无需拉入 `growthbook.ts → config.ts → file.ts → sessionStorage.ts → commands.ts` 的庞大依赖链。

### 校验失败时的行为
```ts
const parsed = pollIntervalConfigSchema().safeParse(raw)
return parsed.success ? parsed.data : DEFAULT_POLL_CONFIG
```
- **静默回退**：不会抛异常，也不会向用户弹窗报错。
- **日志**：Zod 的 `safeParse` 错误不会自动打印，若需要诊断，需在 GrowthBook 后台或客户端 debug 日志中排查。

---

## 风险、边界与改进建议

### 风险
1. **静默回退导致配置不生效**：
   - 若运维在 GrowthBook 中填错一个字段（如 `poll_interval_ms_at_capacity: 50`），整个配置会被丢弃并回退到默认值。由于没有任何显式告警，运维可能误以为新配置已生效。
   - 建议：在 `getPollIntervalConfig` 中增加 `!parsed.success` 时的 `logForDebugging` 输出，把 Zod 错误摘要写入调试日志。

2. **`reclaim_older_than_ms` 的 `.min(1)` 过于宽松**：
   - 1ms 的 reclaim 窗口在语义上无意义，且可能对服务端 DB 造成压力。虽然服务端有自己的约束（`work_service.py:24` 默认 5000ms），但客户端 schema 未与服务器约束对齐。

3. **`session_keepalive_interval_v2_ms` 的语义变化**：
   - 注释说明这是“bridge-only gate”，pre-v2 客户端读旧 key，新客户端忽略旧 key。若 GrowthBook 中同时存在新旧 key，可能产生混淆。

4. **缓存窗口与紧急降级的冲突**：
   - 5 分钟缓存意味着若运维发现配置导致客户端 tight-loop，修改 GrowthBook 后，已运行的客户端仍可能继续错误行为最多 5 分钟。
   - 缓解：GrowthBook 支持 force-refresh 机制，但客户端代码未显式暴露刷新入口。

### 边界
- **仅用于 v1 / bridgeMain**：`remoteBridgeCore.ts`（v2 env-less）**不直接使用** `getPollIntervalConfig`。v2 的心跳间隔来自 `envLessBridgeConfig.ts` 的 `tengu_bridge_repl_v2_config`。
- **Zod v4**：项目使用 `zod/v4`，与 v3 在部分 API（如 `.pipe`、`.transform` 的返回值推断）上有差异，但本文件只用到基础 API，兼容性良好。
- **非阻塞读取**：`getFeatureValue_CACHED_WITH_REFRESH` 在缓存命中时是同步返回的；若缓存未命中，可能触发异步网络请求，但函数签名是同步的（内部可能阻塞在磁盘 IO）。

### 改进建议
1. **增加配置解析失败日志**：
   ```ts
   if (!parsed.success) {
     logForDebugging(`[bridge:poll] Invalid poll config from GrowthBook: ${parsed.error.message}`)
   }
   ```
2. **将 `reclaim_older_than_ms` 下限提高到 1000ms**：与服务器默认值 5000ms 更接近，减少极端配置风险。
3. **暴露强制刷新 API**：在 `/config` 或调试命令中增加“刷新 GrowthBook 缓存”的入口，便于紧急配置回滚。
4. **Schema 版本化**：在 GrowthBook JSON 中增加 `version` 字段，客户端可据此判断配置格式兼容性，避免新旧客户端共用同一 flag 时的 schema 冲突。
