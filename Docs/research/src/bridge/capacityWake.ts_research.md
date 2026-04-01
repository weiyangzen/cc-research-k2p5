# capacityWake.ts 研究文档

## 场景与职责

`capacityWake.ts` 是 Remote Control 桥接轮询循环中的**容量唤醒原语**。在 `replBridge.ts` 和 `bridgeMain.ts` 的轮询逻辑中，当桥接达到最大并发会话容量（at capacity）时，需要进入睡眠状态等待容量释放；但睡眠必须能被两种信号提前唤醒：(a) 外层循环的 abort 信号（shutdown），或 (b) 容量释放信号（会话完成 / 传输丢失）。该模块将此前在 `replBridge.ts` 和 `bridgeMain.ts` 中**逐字节重复**的唤醒逻辑提取为可复用的纯工具模块，消除了代码重复并统一了行为语义。

## 功能点目的

1. **`createCapacityWake`**：工厂函数，接收外层 `AbortSignal`，返回一个 `CapacityWake` 控制器。
2. **`signal()`**：创建一个"合并信号"（merged signal），当外层信号或容量唤醒信号任一触发时，该合并信号会 abort。用于包装 `sleep` 调用，使其能提前被唤醒。
3. **`wake()`**：手动触发容量唤醒，中止当前的 at-capacity 睡眠，并立即重新武装一个新的内部 `AbortController`，为下一次睡眠做准备。

## 具体技术实现

### 核心数据结构

```typescript
export type CapacitySignal = { signal: AbortSignal; cleanup: () => void }

export type CapacityWake = {
  signal(): CapacitySignal
  wake(): void
}
```

- `CapacitySignal` 封装了合并后的 `AbortSignal` 和一个 `cleanup` 函数。`cleanup` 必须在睡眠正常结束时调用，以移除事件监听器，避免内存泄漏。
- `CapacityWake` 是模块对外暴露的接口，包含获取信号和触发唤醒两个操作。

### 工厂函数实现（L28-56）

```typescript
export function createCapacityWake(outerSignal: AbortSignal): CapacityWake {
  let wakeController = new AbortController()

  function wake(): void {
    wakeController.abort()
    wakeController = new AbortController()
  }

  function signal(): CapacitySignal {
    const merged = new AbortController()
    const abort = (): void => merged.abort()
    if (outerSignal.aborted || wakeController.signal.aborted) {
      merged.abort()
      return { signal: merged.signal, cleanup: () => {} }
    }
    outerSignal.addEventListener('abort', abort, { once: true })
    const capSig = wakeController.signal
    capSig.addEventListener('abort', abort, { once: true })
    return {
      signal: merged.signal,
      cleanup: () => {
        outerSignal.removeEventListener('abort', abort)
        capSig.removeEventListener('abort', abort)
      },
    }
  }

  return { signal, wake }
}
```

### 关键行为分析

1. **wake() 的重新武装**：`wake()` 不仅 abort 当前的 `wakeController`，还立即创建一个新的 `AbortController`。这是关键设计——如果调用方在 `wake()` 之后、下一次 `signal()` 之前有新的会话结束，`wake()` 的调用会被"吸收"到新的 controller 中，不会丢失。
2. **signal() 的短路**：如果 `outerSignal` 或 `wakeController.signal` 在调用 `signal()` 时已经处于 aborted 状态，`merged` 会立即 abort，并返回一个 no-op 的 cleanup 函数。这避免了在已终止状态下添加无用的事件监听器。
3. **cleanup 的必要性**：`cleanup` 移除了 `outerSignal` 和 `capSig` 上的 `abort` 监听器。如果调用方在睡眠正常结束（未 abort）时忘记调用 `cleanup`，会导致每次 at-capacity 睡眠都泄漏两个事件监听器。在长时间运行的桥接进程中，这可能累积成显著的内存泄漏。
4. **once: true 的双重保护**：监听器使用了 `{ once: true }`，这意味着即使 `cleanup` 未被调用，监听器也最多触发一次后自动移除。但这只在信号确实 abort 时生效；如果睡眠正常结束，监听器不会触发，`once: true` 无法帮助移除它们——此时 `cleanup` 是唯一的清理路径。

### 使用模式（以 bridgeMain.ts 为例）

```typescript
const capacityWake = createCapacityWake(loopSignal)
// ... 在 at-capacity 睡眠时 ...
const cap = capacityWake.signal()
try {
  await sleep(pollIntervalMs, cap.signal)
} finally {
  cap.cleanup()
}
// ... 当任意会话结束时 ...
capacityWake.wake()
```

- `sleep` 函数（通常来自 `src/utils/sleep.js`）接受一个 `AbortSignal`，当信号 abort 时提前返回。
- `finally` 块确保无论睡眠是正常结束还是被 abort，`cleanup` 都会被调用。

## 关键代码路径与文件引用

- **本文件**：`src/bridge/capacityWake.ts`（56 行）
- **调用方**：
  - `src/bridge/replBridge.ts`（L569-571）：`createCapacityWake(pollController.signal)`，用于 `startWorkPollLoop` 的 at-capacity 睡眠
  - `src/bridge/bridgeMain.ts`（L194）：`createCapacityWake(loopSignal)`，用于 standalone bridge 的主轮询循环
- **无外部依赖**：该模块不导入任何项目内部文件，仅使用浏览器/Node.js 内置的 `AbortController` 和 `AbortSignal`。

## 依赖与外部交互

- **纯内置 API**：仅依赖全局 `AbortController`，不依赖任何第三方库或项目内部模块。
- **与 sleep 工具的隐式契约**：调用方通常将 `CapacitySignal.signal` 传递给一个支持 `AbortSignal` 的 `sleep` 函数。如果 `sleep` 实现不处理 `AbortSignal`（如使用 `setTimeout` 而不监听 `abort`），则 `capacityWake` 的提前唤醒机制将失效。

## 风险、边界与改进建议

1. **cleanup 遗漏的内存泄漏风险**：虽然模块设计上要求调用方在 `finally` 中调用 `cleanup`，但这是一个**约定而非强制**。如果某个调用方（现在或未来）忘记调用 `cleanup`，且 at-capacity 睡眠频繁发生（如容量紧张、快速进出），未移除的监听器会累积。虽然 `outerSignal` 通常是长生命周期的，`capSig` 在每次 `wake()` 后会被替换，但旧的 `capSig` 对象及其监听器在 GC 前仍会占用内存。
2. **竞态条件：wake() 与 signal() 的时序**：考虑以下时序：
   - T1: 线程 A 调用 `signal()`，获取 `capSig1`，添加监听器。
   - T2: 线程 B 调用 `wake()`，`capSig1` abort，`wakeController` 被替换为 `capSig2`。
   - T3: 线程 A 的 `sleep` 被 `capSig1` 的 abort 唤醒，调用 `cleanup()` 移除监听器（成功）。
   
   这个时序是安全的。更危险的时序是：
   - T1: 线程 B 调用 `wake()`，替换为 `capSig2`。
   - T2: 线程 A 调用 `signal()`，获取 `capSig2`。
   - T3: 线程 B 再次调用 `wake()`，`capSig2` abort。
   
   这也是安全的，因为 `signal()` 返回的是当前 `wakeController` 的快照引用。
3. **outerSignal 已 abort 时的行为**：如果 `outerSignal` 已经 abort，`signal()` 返回的 `merged.signal` 也是 aborted 状态，但 `cleanup` 是 no-op。调用方若将 `merged.signal` 传给 `sleep`，`sleep` 应立即返回（或已经返回），不会进入睡眠。这是正确的行为。
4. **改进建议**：
   - 考虑将 `cleanup` 的调用封装进一个辅助函数（如 `sleepWithCapacityWake(capacityWake, ms)`），将监听器清理与睡眠逻辑绑定，减少调用方遗漏 `cleanup` 的风险。
   - 考虑使用 `AbortSignal.any()`（Node.js 20+ 实验性 API）替代手动合并，简化代码并减少监听器管理负担。但需注意项目支持的 Node.js 版本下限。
   - 增加一个 `WeakRef` 或调试计数器来监控未清理的监听器数量（仅在 debug 模式下），帮助发现调用方的 cleanup 遗漏。
