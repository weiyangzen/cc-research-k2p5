# bridgeStatusUtil.ts 研究文档

## 场景与职责

`bridgeStatusUtil.ts` 是 Remote Control 桥接层的**状态展示工具箱**。负责状态标签与颜色推导、连接 URL 构建、终端 shimmer 动画计算、工具活动摘要缩写、时间戳格式化、OSC 8 终端超链接包装等。该模块将"状态计算"与"状态渲染"解耦——`bridgeStatusUtil.ts` 只做计算，而 `bridgeUI.ts`（chalk 终端渲染）和 React 组件（`BridgeDialog.tsx`、`Spinner.tsx`、`PromptInputFooter.tsx`）负责实际 UI 呈现。同一套状态逻辑同时服务于 standalone CLI 模式、REPL Ink 模式及 Web 组件模式。

## 功能点目的

1. **状态标签推导（`getBridgeStatus`）**：根据错误、连接、会话活跃、重连状态推导出状态标签和语义颜色。
2. **URL 构建（`buildBridgeConnectUrl`、`buildBridgeSessionUrl`）**：构造浏览器可打开的桥接连接 URL 和会话 URL，支持自定义 ingress URL。
3. **Shimmer 动画计算（`computeGlimmerIndex`、`computeShimmerSegments`）**：为终端状态文本计算反向扫过的 shimmer 高亮效果，支持多字节字符、emoji 和 CJK。
4. **工具活动摘要（`abbreviateActivity`）**：将工具活动摘要截断到 30 字符宽度。
5. **时间戳与时长格式化（`timestamp`、`formatDuration`）**：提供 `HH:MM:SS` 时间戳和人类可读时长。
6. **OSC 8 终端超链接（`wrapWithOsc8Link`）**：将文本包装为终端可点击超链接，零视觉宽度。
7. **状态机常量**：导出 `StatusState`、`TOOL_DISPLAY_EXPIRY_MS`、`SHIMMER_INTERVAL_MS`。

## 具体技术实现

### 状态标签推导（L124-141）

优先级：`error > reconnecting > sessionActive/connected > idle`
- `error` → `{ label: 'Remote Control failed', color: 'error' }`
- `reconnecting` → `{ label: 'Remote Control reconnecting', color: 'warning' }`
- `sessionActive || connected` → `{ label: 'Remote Control active', color: 'success' }`
- 默认 → `{ label: 'Remote Control connecting…', color: 'warning' }`

返回的 `color` 是语义标签字符串，由渲染层映射为具体颜色。React 组件 `BridgeDialog.tsx`、`PromptInputFooter.tsx` 均使用此函数。

### URL 构建（L39-58）

- `buildBridgeConnectUrl`：`${getClaudeAiBaseUrl(undefined, ingressUrl)}/code?bridge=${environmentId}`
- `buildBridgeSessionUrl`：`${getRemoteSessionUrl(sessionId, ingressUrl)}?bridge=${environmentId}`
- `getClaudeAiBaseUrl` 和 `getRemoteSessionUrl` 来自 `src/constants/product.js`，处理 staging/production 差异及 `cse_` → `session_` 前缀转换。

### Shimmer 动画计算（L61-111）

**`computeGlimmerIndex`**：`cycleLength = messageWidth + 20`，在文本前后各留 10 字符空白期，形成"进入-扫过-离开"周期。返回 shimmer 中心的视觉列位置。

**`computeShimmerSegments`**：
- 使用 `getGraphemeSegmenter()` 进行 Unicode grapheme 级分割，确保 emoji 和组合字符不被错误切分。
- 使用 `stringWidth` 计算每个 grapheme 的视觉宽度（CJK 为 2，ASCII 为 1），在视觉列位置正确分割。
- 返回 `{ before, shimmer, after }`，渲染层分别应用颜色/高亮。

### 时间戳与时长（L23-31）

`timestamp()` 手动拼接 `HH:MM:SS`，避免 `toLocaleTimeString` 受系统 locale 影响。`formatDuration` 和 `truncateToWidth` 从 `src/utils/format.js` 重新导出。

### OSC 8 超链接（L161-163）

格式：`\x1b]8;;URL\x07TEXT\x1b]8;;\x07`。`stringWidth`（通过 `strip-ansi`）能正确剥离这些序列，`bridgeUI.ts` 中的 `countVisualLines` 计算保持准确。

## 关键代码路径与文件引用

- **本文件**：`src/bridge/bridgeStatusUtil.ts`（163 行）
- **调用方**：
  - `src/bridge/bridgeUI.ts`：主要调用方
  - `src/bridge/bridgeMain.ts`：`formatDuration`
  - `src/components/BridgeDialog.tsx`：`buildActiveFooterText`、`buildIdleFooterText`、`FAILED_FOOTER_TEXT`、`getBridgeStatus`
  - `src/components/Spinner.tsx`：`computeGlimmerIndex`、`computeShimmerSegments`、`SHIMMER_INTERVAL_MS`
  - `src/components/PromptInput/PromptInputFooter.tsx`：`getBridgeStatus`
  - `src/hooks/useReplBridge.tsx`：`buildBridgeConnectUrl`
  - `src/cli/print.ts`：`buildBridgeConnectUrl`
- **依赖工具**：`src/constants/product.js`（`getClaudeAiBaseUrl`、`getRemoteSessionUrl`）、`src/ink/stringWidth.js`（`stringWidth`）、`src/utils/format.js`（`formatDuration`、`truncateToWidth`）、`src/utils/intl.js`（`getGraphemeSegmenter`）

## 依赖与外部交互

- **纯计算模块**：无网络/文件系统依赖。
- **国际化**：`timestamp` 使用 24 小时制固定格式；`getGraphemeSegmenter` 使用 `Intl.Segmenter` 或降级方案。

## 风险、边界与改进建议

1. **`getBridgeStatus` 的输入耦合**：接收四个分散输入，但 `bridgeUI.ts` 和 React 组件维护着略有不同的状态机。`bridgeUI.ts` 使用 `StatusState`（含 `'titled'`），而 `getBridgeStatus` 无法表达 `titled`，导致该状态逻辑分散在调用方。
2. **`computeShimmerSegments` 的性能**：对于极长文本（1000+ 字符），grapheme 级扫描是 O(n) 的。虽然状态文本通常很短，但理论上存在性能边界。
3. **`stringWidth` 的准确性边界**：基于 East Asian Width 规则，对于某些新 Unicode 字符或终端特定的宽度处理（如 Nerd Font 图标），可能与实际终端行为存在偏差，导致 shimmer 分割位置略微偏移。
4. **`buildBridgeConnectUrl` 的隐式全局依赖**：`ingressUrl` 未提供时，`getClaudeAiBaseUrl(undefined, undefined)` 依赖全局配置，单元测试中可能需要 mock 全局模块。
5. **改进建议**：让 `getBridgeStatus` 直接接受 `StatusState` 类型，统一状态推导逻辑；为超长文本添加 shimmer fast path；将 `getClaudeAiBaseUrl` 的依赖通过参数注入，消除隐式耦合。
