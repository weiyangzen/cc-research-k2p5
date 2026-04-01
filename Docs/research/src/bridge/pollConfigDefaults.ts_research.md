# pollConfigDefaults.ts 研究文档

## 场景与职责

`pollConfigDefaults.ts` 是桥接轮询间隔配置的**默认值与类型定义文件**。它被设计为 `pollConfig.ts` 的“轻量级兄弟模块”——只包含纯常量和 TypeScript 类型，**不引入任何外部依赖**（尤其是 `growthbook.ts`、`zod` 或 `config.ts` 等重型模块）。

核心使用场景：
1. **`daemonBridge.ts` / Agent SDK**：SDK 侧调用方只需要一组静态的轮询默认值（如 60 秒心跳），不需要实时 GrowthBook 调参能力，直接导入本文件即可避免拉入庞大的依赖链。
2. **`pollConfig.ts`**：作为运行时 GrowthBook 配置的 fallback，当远程配置缺失或校验失败时回退到本文件的常量。
3. **`bridgeMain.ts` / `replBridge.ts`**：在需要硬编码基准值或类型约束时引用。

---

## 功能点目的

### 1. 提供 `PollIntervalConfig` 类型
定义桥接轮询配置的结构化类型，包含 8 个字段：
- `poll_interval_ms_not_at_capacity`
- `poll_interval_ms_at_capacity`
- `non_exclusive_heartbeat_interval_ms`
- `multisession_poll_interval_ms_not_at_capacity`
- `multisession_poll_interval_ms_partial_capacity`
- `multisession_poll_interval_ms_at_capacity`
- `reclaim_older_than_ms`
- `session_keepalive_interval_v2_ms`

### 2. 提供 `DEFAULT_POLL_CONFIG` 常量
所有字段的**生产级默认值**，作为 GrowthBook 配置缺失、 malformed 或校验失败时的安全网。

### 3. 解耦依赖链
通过将默认值从 `pollConfig.ts` 中剥离，切断以下传递依赖：
```
growthbook.ts → config.ts → file.ts → sessionStorage.ts → commands.ts (+ React tree)
```
这使得 Agent SDK bundle 可以仅导入本文件，而不会被 REPL 的命令树和 React 组件树膨胀。

---

## 具体技术实现

### 常量定义
```ts
const POLL_INTERVAL_MS_NOT_AT_CAPACITY = 2000
const POLL_INTERVAL_MS_AT_CAPACITY = 600_000
const MULTISESSION_POLL_INTERVAL_MS_NOT_AT_CAPACITY = POLL_INTERVAL_MS_NOT_AT_CAPACITY
const MULTISESSION_POLL_INTERVAL_MS_PARTIAL_CAPACITY = POLL_INTERVAL_MS_NOT_AT_CAPACITY
const MULTISESSION_POLL_INTERVAL_MS_AT_CAPACITY = POLL_INTERVAL_MS_AT_CAPACITY
```

### 类型与导出对象
```ts
export type PollIntervalConfig = {
  poll_interval_ms_not_at_capacity: number
  poll_interval_ms_at_capacity: number
  non_exclusive_heartbeat_interval_ms: number
  multisession_poll_interval_ms_not_at_capacity: number
  multisession_poll_interval_ms_partial_capacity: number
  multisession_poll_interval_ms_at_capacity: number
  reclaim_older_than_ms: number
  session_keepalive_interval_v2_ms: number
}

export const DEFAULT_POLL_CONFIG: PollIntervalConfig = {
  poll_interval_ms_not_at_capacity: POLL_INTERVAL_MS_NOT_AT_CAPACITY,        // 2s
  poll_interval_ms_at_capacity: POLL_INTERVAL_MS_AT_CAPACITY,                // 10min
  non_exclusive_heartbeat_interval_ms: 0,                                    // 默认禁用
  multisession_poll_interval_ms_not_at_capacity: MULTISESSION_POLL_INTERVAL_MS_NOT_AT_CAPACITY,
  multisession_poll_interval_ms_partial_capacity: MULTISESSION_POLL_INTERVAL_MS_PARTIAL_CAPACITY,
  multisession_poll_interval_ms_at_capacity: MULTISESSION_POLL_INTERVAL_MS_AT_CAPACITY,
  reclaim_older_than_ms: 5000,                                               // 5s
  session_keepalive_interval_v2_ms: 120_000,                                 // 2min
}
```

### 各字段的语义与服务器侧约束

#### `poll_interval_ms_not_at_capacity = 2000ms`
- **场景**：transport 未连接或当前会话数低于 `maxSessions`。
- **影响**：决定用户可见的“connecting…”延迟，以及服务端重新分派工作后客户端的恢复速度。

#### `poll_interval_ms_at_capacity = 600_000ms`（10 分钟）
- **场景**：transport 已连接且处于 at-capacity 状态。
- **服务器侧约束**：
  - `BRIDGE_LAST_POLL_TTL = 4h`（Redis key 过期时间 → 环境自动归档）
  - `max_poll_stale_seconds = 24h`（会话创建健康门控，当前已禁用）
- **设计 rationale**：10 分钟在 Redis TTL 上有 24× 余量，同时能在服务端主动 token-rotation 重新分派后的一轮周期内被感知到。

#### `non_exclusive_heartbeat_interval_ms = 0`
- **语义**：`0` 表示禁用；`>0` 表示 at-capacity 时以该间隔发送心跳。
- **历史背景**：旧字段 `heartbeat_interval_ms` 是“either-or”语义（心跳开启时抑制 poll）。新字段 `non_exclusive` 表示心跳与 poll **并行**运行。
- **服务器 TTL**：300 秒。若启用，建议值应 ≤60 秒以保持 5× 余量。

#### `multisession_*` 字段
- **默认值**：与单会话完全一致。
- **目的**：`bridgeMain.ts` 的多会话 spawn 模式（`--spawn`、`--capacity`）可独立调参，但现有 GrowthBook 配置若缺少这些字段，行为不会突变。

#### `reclaim_older_than_ms = 5000`
- **用途**：`/poll` 查询参数， reclaim 未被确认的（unacknowledged）工作项，只要它们比该值更旧。
- **对齐**：与服务器端 `DEFAULT_RECLAIM_OLDER_THAN_MS`（`work_service.py:24`）一致。
- **价值**：在 JWT 过期导致前一次 `ack` 失败时，客户端仍能在下一轮 poll 中重新认领该工作项。

#### `session_keepalive_interval_v2_ms = 120_000`
- **用途**：向 session-ingress 推送静默 `{type:'keep_alive'}` 帧，防止上游代理因空闲而 GC 掉远程控制会话。
- **v2 限定**：仅桥接 v2 客户端读取；pre-v2 客户端读旧 key，新客户端忽略旧 key。

---

## 关键代码路径与文件引用

| 路径 | 关系 | 说明 |
|------|------|------|
| `src/bridge/pollConfigDefaults.ts` | **本文件** | 默认值 + 类型定义 |
| `src/bridge/pollConfig.ts` | 调用方 | 导入 `DEFAULT_POLL_CONFIG` 作为 fallback，并复用 `PollIntervalConfig` 类型 |
| `src/bridge/bridgeMain.ts` | 调用方（间接） | 通过 `getPollIntervalConfig()` 获取运行时配置，其 fallback 指向本文件常量 |
| `src/bridge/replBridge.ts` | 调用方（间接） | v1 `initBridgeCore` 接收 `getPollIntervalConfig` 回调，默认值来自本文件 |
| `src/bridge/initReplBridge.ts` | 调用方（间接） | 将 `getPollIntervalConfig` 注入 `initBridgeCore` |
| `src/cli/remoteIO.ts` | 调用方 | 直接导入 `DEFAULT_POLL_CONFIG` 用于 SDK / daemon 路径的静态心跳配置 |

---

## 依赖与外部交互

### 零外部依赖
本文件**没有任何 `import`**（除 JSDoc 类型引用外）。这是其被刻意提取出来的根本原因：
- 不依赖 `zod`（校验在 `pollConfig.ts` 中完成）。
- 不依赖 `growthbook.ts`（远程读取在 `pollConfig.ts` 中完成）。
- 不依赖 `config.ts`、`file.ts`、`sessionStorage.ts`、`commands.ts` 等 REPL 重型模块。

### 与 `pollConfig.ts` 的协作关系
```
pollConfigDefaults.ts  <-- 纯常量/类型（零依赖）
      ↑
pollConfig.ts  <-- GrowthBook + Zod 校验（重依赖）
      ↑
bridgeMain.ts / replBridge.ts / initReplBridge.ts
```

---

## 风险、边界与改进建议

### 风险
1. **常量与注释的漂移**：
   - 文件中有大量 JSDoc 注释引用了服务器端约束（如 `BRIDGE_LAST_POLL_TTL = 4h`、`work_service.py:24`）。若服务端调整这些值而客户端未同步更新注释，可能导致后续开发者基于过时假设做决策。
   - 缓解：在 CI 或代码审查清单中增加“服务端约束变更时同步更新 `pollConfigDefaults.ts` 注释”的检查项。

2. **`session_keepalive_interval_v2_ms` 的 key 分裂**：
   - 注释提到 pre-v2 客户端读旧 key，新客户端读 `_v2` key。若 GrowthBook 中旧 key 与新 key 的值不一致，可能导致不同版本客户端行为分叉，增加调试难度。

3. **`non_exclusive_heartbeat_interval_ms = 0` 的默认禁用**：
   - 虽然注释说明 60 秒是推荐值，但默认 `0` 意味着新部署或回退到默认值时，at-capacity 场景下没有心跳保护，仅依赖 10 分钟一次的 poll。若某次 poll 因网络原因丢失，Redis TTL 4 小时内不会触发归档，但服务端某些更短的健康检查可能误判客户端死亡。

### 边界
- **仅用于 v1 / bridgeMain / remoteIO**：`remoteBridgeCore.ts`（v2 env-less）**不直接使用** `DEFAULT_POLL_CONFIG`。v2 的心跳参数来自 `envLessBridgeConfig.ts` 的 `tengu_bridge_repl_v2_config`。
- **数值单位统一为毫秒**：所有字段名均带 `_ms` 后缀，避免秒/毫秒混淆。
- **默认值不可变**：`DEFAULT_POLL_CONFIG` 是 `const` 对象，但 TypeScript 不保证运行时常量性。调用方若意外修改它，会影响所有后续使用者。当前代码中未做 `Object.freeze`。

### 改进建议
1. **`Object.freeze(DEFAULT_POLL_CONFIG)`**：防止运行时意外 mutation。
2. **增加单元测试**：验证 `DEFAULT_POLL_CONFIG` 的每个字段都满足 `pollConfig.ts` 中 Zod schema 的约束（如 `poll_interval_ms_at_capacity === 0 || >= 100`）。这样当有人修改默认值时，测试能立即捕获 schema 违规。
3. **将服务端约束引用改为代码注释 + 文档链接**：当前注释中引用 `work_service.py:24` 等内部文件路径，对外部贡献者不友好。可补充 GitHub / internal wiki 链接。
4. **考虑将 `non_exclusive_heartbeat_interval_ms` 默认值设为 60_000**：在 at-capacity 时提供基础心跳保护，与服务器 300 秒 TTL 保持 5× 余量。若担心变更影响，可先在 GrowthBook 中灰度验证。
