# sessionIdCompat.ts 研究文档

## 场景与职责

`sessionIdCompat.ts` 是 CCR v2 兼容层中的**会话 ID 标签转换工具集**。在 Anthropic 的后端架构中，同一会话存在两种标签形态：

- **`cse_*`**（infra 层标签）：CCR v2 的 worker 端点、环境管理器、工作队列使用。
- **`session_*`**（compat 层标签）：v1 面向客户端的 API（如 `/v1/sessions/{id}`、`/v1/sessions/{id}/archive`）以及 claude.ai 前端路由使用。

两者共享相同的 UUID 主体，仅前缀不同。本文件提供双向转换函数，确保桥接代码在调用不同层级的 API 时传递正确的标签格式，避免因标签不匹配导致的 404 "Session not found" 错误。

该文件被独立出来的原因（而非合并到 `workSecret.ts`）是：**`sessionHandle.ts` 和 `replBridgeTransport.ts` 等 bridge.mjs 入口点需要从 `workSecret.ts` 导入功能，但不能连带拉入这些 retag 函数及其对 `bridgeEnabled.ts → growthbook.ts → config.ts` 的静态依赖链**——后者被 `scripts/build-agent-sdk.sh` 禁止进入 sdk.mjs bundle。

## 功能点目的

1. **`toCompatSessionId(id)`**：将 `cse_*` 转换为 `session_*`，用于调用 v1 兼容 API（创建会话、归档会话、获取会话标题、生成前端 URL）。
2. **`toInfraSessionId(id)`**：将 `session_*` 转换为 `cse_*`，用于调用 infra 层 API（如 `POST /v1/environments/{id}/bridge/reconnect`）。
3. **`setCseShimGate(gate)`**：注入 GrowthBook kill switch，控制转换是否生效。默认情况下 shim 处于激活状态（与 `isCseShimEnabled()` 的默认值一致）。

## 具体技术实现

### 关键流程

#### 转换逻辑

```ts
// cse_abc123 -> session_abc123
toCompatSessionId('cse_abc123') // => 'session_abc123'

// session_abc123 -> cse_abc123
toInfraSessionId('session_abc123') // => 'cse_abc123'
```

两个函数均遵循：
1. 检查 ID 是否以源前缀开头；若不是，直接原样返回（no-op）。
2. 检查 kill switch：若 `_isCseShimEnabled` 被注册且返回 `false`，则跳过转换（no-op）。
3. 替换前缀，保留 UUID 主体。

#### Kill Switch 注入

```ts
let _isCseShimEnabled: (() => boolean) | undefined

export function setCseShimGate(gate: () => boolean): void {
  _isCseShimEnabled = gate
}
```

- 仅在已导入 `bridgeEnabled.ts` 的桥接初始化代码中调用（如 `initReplBridge.ts`）。
- SDK / daemon 路径不调用此函数，因此 `_isCseShimEnabled` 保持 `undefined`，shim 默认生效（与 `isCseShimEnabled()` 的默认返回值 `true` 一致）。

### 数据结构

- `_isCseShimEnabled`：模块级闭包变量，存储可选的 gate 函数。
- 无复杂数据结构，纯字符串操作。

### 协议与命令

- 不涉及网络协议或命令。
- 转换规则与后端 `compat/convert.go:27`（TagSession 校验）和 `container_manager.go:129`（工作队列使用 `cse_*`）保持一致。

## 关键代码路径与文件引用

| 路径 | 作用 |
|------|------|
| `src/bridge/sessionIdCompat.ts` | 本文件：转换函数与 gate 注入 |
| `src/bridge/initReplBridge.ts:72` | `import { setCseShimGate }` |
| `src/bridge/initReplBridge.ts:132` | `setCseShimGate(isCseShimEnabled)` — 在 REPL 桥初始化时注入 gate |
| `src/bridge/replBridge.ts:31` | `import { toCompatSessionId, toInfraSessionId }` — 用于会话创建、 reconnect、标题获取 |
| `src/bridge/replBridgeHandle.ts:3` | `import { toCompatSessionId }` — `getSelfBridgeCompatId()` |
| `src/bridge/bridgeMain.ts:36` | `import { toCompatSessionId, toInfraSessionId }` — 多会话桥接中的会话管理与 reconnect |
| `src/bridge/createSession.ts:5` | `import { toCompatSessionId }` — 创建桥接会话时转换 ID |
| `src/bridge/remoteBridgeCore.ts:38` | `import { toCompatSessionId }` — env-less 路径的会话 URL 生成 |
| `src/constants/product.ts:62-72` | 懒加载 `toCompatSessionId` 以生成远程会话 URL，避免模块加载时引入循环依赖 |
| `src/bridge/bridgeEnabled.ts:141-148` | `isCseShimEnabled()` — GrowthBook gate `tengu_bridge_repl_v2_cse_shim_enabled` |

## 依赖与外部交互

### 上游调用方
- `replBridge.ts`：v1 桥接核心，用于 `createBridgeSession`、归档、reconnect、标题获取。
- `bridgeMain.ts`：多会话桥接主循环，用于会话创建、reconnect、向 UI 报告 compat ID。
- `remoteBridgeCore.ts`：env-less v2 桥接，用于生成前端可访问的会话 URL。
- `replBridgeHandle.ts`：暴露 `getSelfBridgeCompatId()` 供外部工具查询当前桥接会话的 compat ID。
- `createSession.ts`：创建桥接会话前转换 ID。
- `constants/product.ts`：懒加载生成 `getRemoteSessionUrl()`。

### 下游被调用方
- `bridgeEnabled.ts`（间接）：`setCseShimGate` 接收的 gate 函数通常来自 `isCseShimEnabled`。

### 配置/环境变量
- 无直接环境变量依赖。
- 行为受 GrowthBook flag `tengu_bridge_repl_v2_cse_shim_enabled` 控制（通过 `setCseShimGate` 注入）。

## 风险、边界与改进建议

### 风险

1. **Kill switch 注入遗漏**：若某条代码路径（如新的桥接入口）使用了 `toCompatSessionId` 但未调用 `setCseShimGate`，shim 仍会默认生效。这通常是安全的（因为默认行为就是启用），但一旦服务器侧完成迁移、需要关闭 shim 时，未注入 gate 的路径将无法响应开关变化。
2. **前缀硬编码**：函数仅识别 `cse_` 和 `session_` 前缀。若未来引入新的标签前缀（如 `env_`），需要修改本文件。
3. **无 UUID 格式校验**：转换函数不对后缀进行 UUID 有效性校验，恶意构造的 `cse_` 前缀字符串也会被转换。不过由于调用方通常从服务器获取 ID，该风险较低。

### 边界

- **staging 环境**：注释提到 ID 可能形如 `{tag}_staging_{body}`。当前实现使用 `id.slice('cse_'.length)` 或 `id.slice('session_'.length)`，对于 `cse_staging_xxx` 会保留 `staging_xxx` 主体。这与 `workSecret.ts` 中的 `sameSessionId()`（按最后一个下划线分割取 body）在逻辑上是一致的，因为 `cse_staging_xxx` 转 `session_staging_xxx` 后，UUID 比较仍由 `sameSessionId` 处理。
- **no-op 行为**：对非目标前缀的 ID 直接返回原值，确保在 v1-only 场景或已转换的 ID 上重复调用是幂等的。

### 改进建议

1. **提取前缀常量为配置**：将 `'cse_'` 和 `'session_'` 提取为模块级常量，便于未来扩展。
2. **增加单元测试**：虽然转换逻辑简单，但 `sameSessionId` 和 `toCompatSessionId`/`toInfraSessionId` 的交互行为（尤其是 staging 形式）值得有明确的测试覆盖。
3. **考虑 deprecation 路径**：一旦服务器和前端完全支持 `cse_*`，应计划删除本文件及相关 shim 逻辑，减少技术债务。可在代码中添加 TODO 注释，注明预计移除版本。
4. **统一 gate 注入机制**：当前 `setCseShimGate` 是手动注入。若未来有更多类似的 kill switch，可考虑统一的 feature-flag 注入容器，避免每个文件都提供独立的 `setXxxGate` 函数。
