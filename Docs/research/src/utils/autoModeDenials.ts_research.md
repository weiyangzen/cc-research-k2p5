# Research: src/utils/autoModeDenials.ts

## 场景与职责

`src/utils/autoModeDenials.ts` 是 Claude Code **自动模式（auto-mode）权限拒绝记录器**。当系统的 transcript classifier（实验性功能，由 `TRANSCRIPT_CLASSIFIER` feature flag 控制）以 "auto-mode" 分类器拒绝某个工具使用时，该模块负责将拒绝事件记录到内存中，供后续的权限规则 UI 展示和回顾。

它是连接权限决策系统（`useCanUseTool.ts`）与权限管理界面（`RecentDenialsTab.tsx`）的数据桥梁。

## 功能点目的

### 1. `recordAutoModeDenial(denial: AutoModeDenial): void`
将一次自动模式拒绝事件追加到内存数组 `DENIALS` 的头部。
- 受 `feature('TRANSCRIPT_CLASSIFIER')` 保护；若 feature flag 关闭，直接 no-op。
- 使用数组展开 `...DENIALS.slice(0, MAX_DENIALS - 1)` 实现最多保留最近 20 条记录。
- 数组被声明为 `readonly AutoModeDenial[]`，每次写入都会生成新数组引用，符合不可变数据模式。

### 2. `getAutoModeDenials(): readonly AutoModeDenial[]`
返回当前内存中所有的自动模式拒绝记录。
- 返回 `readonly` 数组，防止调用方意外修改内部状态。

### 数据结构
```ts
export type AutoModeDenial = {
  toolName: string      // 被拒绝的工具名
  display: string       // 人类可读的命令描述（如 bash 命令字符串）
  reason: string        // 拒绝原因
  timestamp: number     // Unix 时间戳（毫秒）
}
```

## 具体技术实现

### 状态管理
```ts
let DENIALS: readonly AutoModeDenial[] = []
const MAX_DENIALS = 20
```
- 纯模块级变量，无 React state、无持久化存储。
- 进程重启后数据丢失，符合“最近操作回顾”的临时性需求。

### 写入逻辑
```ts
export function recordAutoModeDenial(denial: AutoModeDenial): void {
  if (!feature('TRANSCRIPT_CLASSIFIER')) return
  DENIALS = [denial, ...DENIALS.slice(0, MAX_DENIALS - 1)]
}
```
- 时间复杂度 O(n)，其中 n = `MAX_DENIALS`（20），可视为常数时间。
- 新记录插入头部，旧记录从尾部淘汰。

## 关键代码路径与文件引用

| 功能 | 代码位置 | 依赖 |
|------|---------|------|
| 记录拒绝 | `recordAutoModeDenial` L19-22 | `bun:bundle` (`feature`) |
| 读取拒绝 | `getAutoModeDenials` L24-26 | 无外部依赖 |

### 调用方
- `src/hooks/useCanUseTool.tsx`：
  - 当 `hasPermissionsToUseTool()` 返回 `behavior === 'deny'` 且决策来源为 `classifier: 'auto-mode'` 时，调用 `recordAutoModeDenial()` 记录事件（L77-80）。
- `src/components/permissions/rules/RecentDenialsTab.tsx`：
  - 在组件挂载时调用 `getAutoModeDenials()` 获取历史记录并渲染为可回顾/可批准的列表（L45）。
- `src/components/permissions/rules/PermissionRuleList.tsx`：
  - 通过 `RecentDenialsTab` 的 `onStateChange` 回调间接消费拒绝数据，用于批量生成权限规则。

## 依赖与外部交互

### 上游依赖
- **`bun:bundle` 的 `feature()`**：用于在运行时判断 `TRANSCRIPT_CLASSIFIER` 是否启用。这是 Anthropic 内部使用的特性开关系统。

### 下游调用方
- **`useCanUseTool.tsx`**：权限决策 hook，在工具使用被自动模式拒绝时触发记录。
- **`RecentDenialsTab.tsx`**：权限规则界面的子标签页，展示最近 20 条自动拒绝记录，允许用户一键批准或重试。

## 风险、边界与改进建议

### 风险与边界
1. **无持久化，进程重启即丢失**：`DENIALS` 是纯内存变量，若用户重启 Claude Code，之前的自动拒绝历史将不可恢复。对于需要长期回顾权限策略的用户，这可能造成信息丢失。
2. **无去重机制**：如果同一命令在短时间内被连续拒绝多次（例如模型在循环中反复尝试），`DENIALS` 会记录多条完全相同的记录，迅速占满 20 条上限，导致更早的有用记录被挤出。
3. **feature flag 与调用方不完全一致**：`recordAutoModeDenial` 内部检查了 `feature('TRANSCRIPT_CLASSIFIER')`，但调用方 `useCanUseTool.tsx` 在调用前也做了相同的检查（L77 的条件中已包含）。这构成了冗余保护，虽无害，但增加了代码维护的复杂度。
4. **时间戳精度与来源**：`timestamp` 由调用方（`useCanUseTool.tsx`）传入，模块本身不校验其有效性或来源。若调用方传入错误的时间戳，记录将不准确。
5. **无清理/重置接口**：模块仅提供 `record` 和 `get`，没有 `clear` 或 `reset` 方法。当前 UI 似乎也缺乏“清空历史”的功能，用户无法手动管理该列表。

### 改进建议
- **增加去重或聚合逻辑**：在写入前检查最近 N 条记录，若 `(toolName, display, reason)` 完全相同且时间间隔在 1 分钟内，则跳过追加或更新原有记录的 timestamp。
- **持久化到会话存储**：将 `DENIALS` 定期同步到 `sessionStorage` 或 `AppState`，实现跨进程/跨会话的拒绝历史保留。
- **暴露 `clearAutoModeDenials()`**：允许 UI 提供“清空历史”按钮，提升用户控制权。
- **统一 feature flag 检查**：将 `feature('TRANSCRIPT_CLASSIFIER')` 的检查完全下沉到本模块或完全上提到调用方，避免双重检查。
- **增加记录上限配置**：`MAX_DENIALS = 20` 是硬编码的，可考虑通过 settings 或 feature flag 动态调整，以适应不同用户的工作负载。
