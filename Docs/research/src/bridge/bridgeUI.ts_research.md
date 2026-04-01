# bridgeUI.ts 研究文档

## 场景与职责

`bridgeUI.ts` 是 `claude remote-control` 独立模式的**终端 UI 渲染引擎**。基于 `chalk` 和原始 ANSI 转义序列，在终端底部维护一组"状态行"，实时展示桥接连接状态、仓库信息、QR 码、多会话列表、工具活动摘要等。面向非 React 的 CLI 环境，直接操作 `process.stdout`。

## 功能点目的

1. **`createBridgeLogger`**：工厂函数，返回符合 `BridgeLogger` 接口的对象，供 `bridgeMain.ts` 驱动 UI 更新。
2. **Banner 打印（`printBanner`）**：启动时打印环境 ID、版本、沙箱状态、生成模式等 verbose 信息，并启动连接 spinner。
3. **会话生命周期日志**：`logSessionStart`、`logSessionComplete`、`logSessionFailed` 在 verbose 模式下记录会话事件。
4. **状态行管理**：`updateIdleStatus`、`setAttached`、`updateReconnectingStatus`、`updateFailedStatus` 切换并渲染不同连接状态。
5. **多会话显示**：`updateSessionCount`、`addSession`、`removeSession`、`setSessionTitle`、`updateSessionActivity` 维护 `sessionDisplayInfo` Map，以项目符号列表展示多个活跃会话。
6. **QR 码切换（`toggleQr`）**：按空格键切换 QR 码显示/隐藏。
7. **工具活动缓存（`updateSessionStatus`）**：缓存最近 `tool_start` 活动，在单会话模式下显示为第二状态行。
8. **ANSI 光标操作**：通过 `\x1b[N A` 和 `\x1b[J` 实现状态行原地刷新，避免终端滚动。

## 具体技术实现

### 状态行渲染架构（L95-131）

```typescript
function countVisualLines(text: string): number {
  const cols = process.stdout.columns || 80
  let count = 0
  for (const logical of text.split('\n')) {
    if (logical.length === 0) { count++; continue }
    const width = stringWidth(logical)
    count += Math.max(1, Math.ceil(width / cols))
  }
  if (text.endsWith('\n')) count--
  return count
}
```

- `countVisualLines` 计算文本在考虑终端宽度和换行后的实际占用行数。`stringWidth` 正确剥离 ANSI 序列（含 OSC 8 超链接）。
- `clearStatusLines` 将光标上移 `statusLineCount` 行，擦除到屏幕末尾，为重新渲染做准备。
- `printLog` 打印永久日志时先 `clearStatusLines`，写入日志，下次 `renderStatusLine` 恢复状态行。

### 状态机

内部维护 `currentState: StatusState`：
- `'idle'`：显示 "Ready"
- `'attached'`：已连接会话
- `'titled'`：单会话模式下，收到第一条用户消息后显示会话标题
- `'reconnecting'`：重连中，由 `updateReconnectingStatus` 单独处理，不经过 `renderStatusLine`
- `'failed'`：失败，由 `updateFailedStatus` 单独处理，不经过 `renderStatusLine`

`renderStatusLine` 在 `reconnecting`/`failed` 时直接返回（L189-193），防止 `toggleQr` 等调用意外清除 spinner 或错误信息。

### 多会话渲染（L232-264）

- `sessionMax > 1` 时：主状态行 + 容量提示行 + 每个会话的项目符号行（OSC 8 超链接标题 + 可选活动摘要）。
- `sessionMax === 1` 时：显示模式提示行。
- worktree 模式下隐藏分支名（L220-222），因为每个会话有自己的分支，显示全局分支会误导用户。

### QR 码生成（L37-40, L140-149）

使用 `qrcode` 库的 `toString` 生成 UTF-8 小型 QR 码。`QR_OPTIONS`：`type: 'utf8'`, `errorCorrectionLevel: 'L'`, `small: true`。QR 码在 `renderStatusLine` 中作为主状态行之前的块输出，使用 `chalk.dim` 降低视觉干扰。

### Spinner 动画（L152-185）

使用 `BRIDGE_SPINNER_FRAMES` 帧数组，150ms 间隔。首次 `updateIdleStatus` 或 `setAttached` 时停止 spinner。

### Ant-Only 调试日志路径（L224-228）

仅对 `USER_TYPE=ant` 显示调试日志文件路径，便于内部问题排查。

## 关键代码路径与文件引用

- **本文件**：`src/bridge/bridgeUI.ts`（530 行）
- **唯一调用方**：`src/bridge/bridgeMain.ts`（`createBridgeLogger`）
- **依赖工具**：`src/bridge/bridgeStatusUtil.js`（URL 构建、状态推导、格式化、shimmer、OSC 8）、`src/bridge/types.js`（`BridgeConfig`、`BridgeLogger`、`SessionActivity`、`SpawnMode`）、`src/constants/figures.js`（indicator 和 spinner 帧）、`src/ink/stringWidth.js`（`stringWidth`）、`src/utils/debug.js`（`logForDebugging`）、`chalk`、`qrcode`

## 依赖与外部交互

- **终端尺寸**：直接读取 `process.stdout.columns` 进行换行计算。若终端尺寸在运行期间变化，已渲染的状态行可能暂时错位，但下次 `renderStatusLine` 会基于新尺寸重新计算。
- **标准输出**：默认写入 `process.stdout.write`，可通过参数注入自定义 `write` 函数（便于测试）。
- **全局宏**：使用 `MACRO.VERSION` 显示版本号（L302）。

## 风险、边界与改进建议

1. **终端尺寸变化竞态**：`countVisualLines` 在渲染时读取 `process.stdout.columns`，但如果在两次渲染之间调整终端大小，上一次渲染的 `statusLineCount` 基于旧宽度计算。`clearStatusLines` 使用固定行数上移，若旧宽度行数与新宽度不一致，可能导致光标定位错误，留下残影或清除过多内容。当前未监听 `SIGWINCH`。
2. **`renderStatusLine` 在 reconnecting/failed 状态下的短路**：这些状态下直接返回，保护了 UI 一致性，但会话标题等更新会被静默丢弃。如果状态长时间停留在 reconnecting，用户可能错过重要状态更新。
3. **QR 码异步生成**：`regenerateQr` 是异步的，URL 变化后、QR 码生成完成前，状态行可能短暂显示旧 QR 码或空块。通常很快（<100ms），影响很小。
4. **多会话活动刷新时序**：`updateSessionCount` 和 `setSpawnModeDisplay` 不触发渲染，依赖外部 ticker 在下一个 tick 调用 `renderStatusLine`。如果 ticker 停止，UI 将永远显示旧计数。
5. **`MACRO.VERSION` 隐式全局依赖**：直接引用全局变量，单元测试中需要额外 mock。
6. **改进建议**：监听 `SIGWINCH` 或 `process.stdout.on('resize')` 强制触发 `refreshDisplay()`；为 reconnecting/failed 状态下的更新增加待处理队列，状态恢复后一次性应用；将 `MACRO.VERSION` 通过参数注入，降低隐式耦合。
