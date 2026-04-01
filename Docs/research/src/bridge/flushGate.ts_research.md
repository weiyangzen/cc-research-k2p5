# flushGate.ts 研究文档

## 场景与职责

`flushGate.ts` 实现桥接会话初始消息刷新期间的**写操作闸门（Flush Gate）**。当桥接会话建立后，历史消息需通过一次性 HTTP POST（或 WebSocket 批量写入）"刷新"到服务器。若刷新期间新消息直接写入传输层，可能与历史消息交错到达服务器，导致消息顺序混乱。`FlushGate` 通过将刷新期间的新消息暂存到队列中，待刷新结束后再统一 drain，保证消息顺序正确性。被 `replBridge.ts`（v1）和 `remoteBridgeCore.ts`（v2 env-less）共同使用，是确保消息一致性的关键同步原语。

## 功能点目的

1. **`start()`**：标记刷新开始，此后 `enqueue()` 将消息排队而不是直接发送。
2. **`end()`**：结束刷新，返回队列中所有暂存消息，由调用方负责发送。此后 `enqueue()` 返回 `false`。
3. **`enqueue(...items)`**：若刷新进行中，将消息加入队列并返回 `true`；否则返回 `false`。
4. **`drop()`**：永久丢弃队列中所有消息，并关闭 gate。用于传输层彻底关闭、会话结束等场景。
5. **`deactivate()`**：清除 active 标志但不丢弃队列。用于传输层替换——新传输层建立后会重新 `start()` 并 drain 旧队列。

## 具体技术实现

### 类定义与状态（L16-26）

```typescript
export class FlushGate<T> {
  private _active = false
  private _pending: T[] = []

  get active(): boolean { return this._active }
  get pendingCount(): number { return this._pending.length }
  // ...
}
```

使用泛型 `T`，可同时用于 `Message` 类型或其他需要 gate 控制的类型。提供 `active` 和 `pendingCount` 只读 getter。

### 核心方法（L29-70）

| 方法 | active 后 | pending 后 | 场景 |
|------|-----------|------------|------|
| `start()` | `true` | 不变 | 开始批量刷新历史消息 |
| `end()` | `false` | 清空并返回 | 刷新完成，drain live 消息 |
| `enqueue()` | 不变 | 若 active 则追加 | 刷新期间收到新消息 |
| `drop()` | `false` | 清空，返回数量 | 传输关闭/会话结束，放弃未发送消息 |
| `deactivate()` | `false` | 不变 | 传输替换，保留 pending |

### 在 replBridge.ts 中的使用模式

```typescript
const flushGate = new FlushGate<Message>()
flushGate.start()           // 1. 建立新会话/传输时启动
// ... 批量写入历史消息 ...
const msgs = flushGate.end() // 2. 历史写完后 drain live 消息
for (const m of msgs) transport.write(m)

// 3. 正常运行期间
if (flushGate.enqueue(...filtered)) {
  // 被 gate 吸收
} else {
  transport.write(...filtered) // gate 未激活，直接发送
}

// 4. 传输替换时
flushGate.deactivate() // 保留 pending，新 transport 负责 drain
```

### 在 remoteBridgeCore.ts 中的使用

v2 在 `rebuildTransport`（401 恢复或 proactive JWT 刷新）时：
- 重建前 `flushGate.start()`
- 重建成功后 `const msgs = flushGate.end()`，然后 drain
- 重建失败时 `flushGate.drop()`（在 `finally` 中调用）

## 关键代码路径与文件引用

- **本文件**：`src/bridge/flushGate.ts`（71 行）
- **调用方**：`src/bridge/replBridge.ts`（`new FlushGate<Message>()`，会话创建、传输替换、消息写入路径）、`src/bridge/remoteBridgeCore.ts`（`new FlushGate<Message>()`，v2 传输重建和消息写入路径）
- **无外部依赖**：不导入任何项目内部文件或第三方库。

## 依赖与外部交互

- **纯内部数据结构**：仅依赖数组和布尔值。
- **与传输层的隐式契约**：`FlushGate` 本身不调用 `transport.write()`，只负责暂存和释放。调用方必须在 `end()` 后主动 drain 队列。
- **泛型解耦**：通过泛型 `T`，不耦合到具体 `Message` 或 `SDKMessage` 类型。

## 风险、边界与改进建议

1. **`end()` 后调用方必须 drain**：`FlushGate` 只返回 pending 数组，不自动发送。若调用方忘记遍历返回数组并写入 transport，消息会滞留在内存中但永远不会到达服务器。
2. **`drop()` 的消息永久丢失**：`drop()` 清空队列且只返回数量。在 `remoteBridgeCore.ts` 的 `rebuildTransport` 失败路径中，用户在该时间段内发送的 live 消息会永久丢失，无重试或补偿机制。
3. **`deactivate()` 语义微妙**：`deactivate()` 和 `end()` 的区别仅在于是否返回 pending。若调用方误用 `deactivate()` 代替 `drop()`，可能导致旧消息在新传输建立后与新消息一起被发送，造成重复；反之误用 `drop()` 代替 `deactivate()` 会导致消息丢失。
4. **无容量上限**：`_pending` 数组没有长度上限。若 gate 长时间 active（如 handshake 卡住）且大量新消息涌入，内存会无界增长，极端情况下可能导致 OOM。
5. **线程安全**：`FlushGate` 无同步机制。在 JS 单线程事件循环中通常安全，但若调用方在 async/await 间隙中并发修改（如一个回调 `start()`，另一个 `end()`），可能出现竞态。
6. **改进建议**：为 `drop()` 增加可选的 `onDrop?(items: T[]): void` 回调，允许记录或补偿被丢弃消息；为 `_pending` 增加容量上限（如 10,000），防止内存无界增长；将 `deactivate()` 重命名为更明确的 `pauseAndKeepPending()`；增加 `drain(writeFn)` 方法，将发送职责合并到类内部，降低调用方遗漏 drain 的风险。
