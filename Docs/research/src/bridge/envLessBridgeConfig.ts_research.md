# envLessBridgeConfig.ts 研究文档

## 场景与职责

`envLessBridgeConfig.ts` 管理 **env-less（v2）Remote Control 桥接的远程配置**。"env-less" 指绕过传统 Environments API 轮询/分派层，直接通过 CCR v2 的 `/worker/*` 端点与会话通信的桥接模式。该模块从 GrowthBook 读取配置，提供重试策略、心跳参数、JWT 刷新策略、连接超时、版本下限检查等运行时参数。与 `bridgeEnabled.ts` 中的 `isEnvLessBridgeEnabled()` 配合控制 v2 桥接的启用与行为。设计强调**防御性配置**：所有远程读取的值都经过 Zod schema 校验，越界值被拒绝并回退到安全默认值。

## 功能点目的

1. **`EnvLessBridgeConfig` 类型**：声明 v2 桥接所需的全部运行时参数。
2. **`DEFAULT_ENV_LESS_BRIDGE_CONFIG`**：提供安全审查后的默认参数，作为远程配置读取/校验失败时的回退。
3. **`envLessBridgeConfigSchema`**：Zod schema，对每个字段设置类型、范围和默认值。
4. **`getEnvLessBridgeConfig`**：从 GrowthBook 读取 `tengu_bridge_repl_v2_config`，解析并返回配置。
5. **`checkEnvLessBridgeMinVersion`**：检查当前 CLI 版本是否满足 v2 最低版本要求。
6. **`shouldShowAppUpgradeMessage`**：控制是否提示用户升级 claude.ai app，用于 v2 提前 rollout。

## 具体技术实现

### 配置结构与默认值（L7-58）

| 字段 | 默认值 | 用途 |
|------|--------|------|
| `init_retry_max_attempts` | 3 | 初始化阶段最大重试次数 |
| `init_retry_base_delay_ms` | 500 | 重试初始退避 |
| `init_retry_jitter_fraction` | 0.25 | 重试抖动比例 |
| `init_retry_max_delay_ms` | 4000 | 重试延迟上限 |
| `http_timeout_ms` | 10_000 | POST 超时 |
| `uuid_dedup_buffer_size` | 2000 | `BoundedUUIDSet` 大小 |
| `heartbeat_interval_ms` | 20_000 | 心跳间隔（服务器 TTL 60s，3x 余量） |
| `heartbeat_jitter_fraction` | 0.1 | 心跳抖动比例，分散集群负载 |
| `token_refresh_buffer_ms` | 300_000 | JWT 过期前 5 分钟主动刷新 |
| `teardown_archive_timeout_ms` | 1500 | 拆卸阶段 archive 超时（低于 gracefulShutdown 2s 上限） |
| `connect_timeout_ms` | 15_000 | transport.connect() 后 onConnect 等待超时 |
| `min_version` | '0.0.0' | v2 最低 CLI 版本 |
| `should_show_app_upgrade_message` | false | 是否提示升级 app |

### Zod Schema 校验（L62-117）

每个字段都有 `.min()` / `.max()` 边界：
- `token_refresh_buffer_ms` 的 `.max(1_800_000)`（30 分钟）是语义保护：防止运维误将"刷新前缓冲"配置为"刷新延迟"，导致 `expires_in - buffer` 变成不合理的短延迟。
- `teardown_archive_timeout_ms` 的 `.max(2000)` 与 `gracefulShutdown` 的 2s 清理竞速对齐：更高值会被 `forceExit` 强制终止，无实际意义。
- `min_version` 使用 `.refine()` 调用 `lt(v, '0.0.0')` 验证 semver 有效性——`lt` 在非法输入时抛出异常，`try/catch` 可作为有效性检查。

### 配置读取（L130-137）

使用 `getFeatureValue_DEPRECATED<unknown>()` 读取配置。`/remote-control` 在 GrowthBook 初始化之后运行，此时阻塞调用会立即返回内存中的最新值。`_DEPRECATED` 后缀警告不要在启动路径使用，但此处不是启动路径，因此安全。若 GrowthBook 返回的配置有任何字段越界，整个对象被拒绝，回退到完整默认值（而非部分修正），与 `pollConfig.ts` 采用相同的 defense-in-depth 策略。

### 版本检查（L147-153）

v2 桥接有独立的版本下限（`tengu_bridge_repl_v2_config.min_version`），与 v1 的 `tengu_bridge_min_version` 分开管理。这允许在 v2 出现特定 bug 时强制升级 v2 用户，而不影响 v1 用户。

## 关键代码路径与文件引用

- **本文件**：`src/bridge/envLessBridgeConfig.ts`（165 行）
- **调用方**：`src/bridge/remoteBridgeCore.ts`（`getEnvLessBridgeConfig`、`EnvLessBridgeConfig`）、`src/bridge/initReplBridge.ts`（`checkEnvLessBridgeMinVersion`）、`src/hooks/useReplBridge.tsx`（`checkEnvLessBridgeMinVersion`）、`src/commands/bridge/bridge.tsx`（`checkEnvLessBridgeMinVersion`）
- **依赖工具**：`src/services/analytics/growthbook.js`（`getFeatureValue_DEPRECATED`）、`src/utils/lazySchema.js`（`lazySchema`）、`src/utils/semver.js`（`lt`）、`src/bridge/bridgeEnabled.js`（`isEnvLessBridgeEnabled`）

## 依赖与外部交互

- **GrowthBook**：通过 `getFeatureValue_DEPRECATED` 读取 `tengu_bridge_repl_v2_config`。
- **全局宏**：`MACRO.VERSION` 用于版本比较。

## 风险、边界与改进建议

1. **全对象回退的保守性**：单个字段越界会导致整个配置对象被拒绝并回退到默认值。例如 `uuid_dedup_buffer_size` 配置为 49（低于 `.min(100)`）会导致心跳间隔、超时等其他字段也回退到默认值，可能引发意想不到的行为变化。
2. **`getFeatureValue_DEPRECATED` 的命名误导**：函数名带 `_DEPRECATED`，但实际上这是该模块的推荐用法（GrowthBook 已初始化）。命名可能让新开发者困惑。
3. **`min_version` 的 semver 校验副作用**：`lt(v, '0.0.0')` 被用作 semver 有效性检查，但 `lt` 的主要语义是"小于"，将其用于有效性检查是一种 hack，可读性较差。若未来 `lt` 对非法输入返回 `false` 而非抛出异常，校验会失效。
4. **`shouldShowAppUpgradeMessage` 的耦合**：该标志与 v2 桥接配置绑定，但"app 升级提示"本质上是产品 rollout 决策，与超时、心跳等技术参数属于不同维度。若未来需要在 v1 中也显示该提示，当前设计会限制灵活性。
5. **硬编码边界值缺乏集中文档**：schema 中的 `.min()`、`.max()`、`.default()` 值虽然代码自解释，但没有集中文档说明为什么选这些值（如为什么 `heartbeat_interval_ms` 上限是 30_000）。
6. **改进建议**：考虑将 Zod schema 改为字段级 `.default()` 配合 `.catch()`，使单个字段越界时只回退该字段；为 `min_version` 引入显式的 `isValidSemver` 辅助函数；将 `shouldShowAppUpgradeMessage` 拆分为独立的 GrowthBook 标志；在注释中为边界值添加设计依据引用。
