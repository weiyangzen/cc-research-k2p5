# bridgePointer.ts 研究文档

## 场景与职责

`bridgePointer.ts` 实现 Remote Control 会话的**崩溃恢复指针**。桥接会话创建后立即将标识信息写入本地磁盘；会话期间通过重写文件更新 mtime 来刷新；干净关闭时清除。若进程异常终止（崩溃、`kill -9`、终端关闭），指针文件保留。下次启动时 `claude remote-control --continue` 可检测并恢复会话。该机制对提升用户体验至关重要，允许用户在意外断开后无缝恢复之前的 Remote Control 会话。

## 功能点目的

1. **`writeBridgePointer`**：将 `sessionId`、`environmentId`、`source` 写入本地 JSON 文件。重写相同内容也会更新 mtime，起到刷新 TTL 的作用。
2. **`readBridgePointer`**：读取指针文件，校验 schema，检查 mtime 是否超过 4 小时（TTL）。返回指针数据及年龄，或 null（不存在、损坏、过期）。
3. **`readBridgePointerAcrossWorktrees`**：支持 `--continue` 跨 git worktree 查找指针。因为 `EnterWorktreeTool` 可能将工作目录切换到 worktree，而用户可能在原始目录执行 `--continue`。
4. **`clearBridgePointer`**：在干净关闭或恢复失败时删除指针文件。

## 具体技术实现

### 文件路径（L52-54）

```typescript
export function getBridgePointerPath(dir: string): string {
  return join(getProjectsDir(), sanitizePath(dir), 'bridge-pointer.json')
}
```

- 存储在 `~/.claude/projects/{sanitized_dir}/bridge-pointer.json`。
- `sanitizePath` 处理大小写和分隔符差异（尤其 Windows），确保路径一致性。
- 按工作目录隔离，避免不同仓库并发桥接互相覆盖。

### Schema（L42-48）

使用 `lazySchema` 延迟初始化 Zod schema，避免模块加载时立即编译：
```typescript
z.object({
  sessionId: z.string(),
  environmentId: z.string(),
  source: z.enum(['standalone', 'repl']),
})
```

### 写入逻辑（L62-74）

- 最佳 effort 设计：崩溃恢复文件本身绝不能导致崩溃。所有错误被捕获并记录为 warn 日志。
- mtime 刷新：即使内容不变，`writeFile` 也会更新 mtime，从而刷新 TTL 时钟。

### 读取逻辑（L83-113）

- **TOCTOU 安全**：不先 `exists` 再 `read`，直接 `stat` + `readFile`。
- **mtime 作为 staleness 锚点**：不依赖文件内嵌时间戳，因为重写相同内容即可刷新 TTL。
- **自动清理**：损坏或过期指针会被自动删除，避免反复提示恢复已被服务器 GC 的会话。
- `BRIDGE_POINTER_TTL_MS = 4 * 60 * 60 * 1000`（4 小时），与后端 `BRIDGE_LAST_POLL_TTL` 对齐。

### 跨 worktree 查找（L129-184）

- **Fast path**：先检查当前目录 `dir`。命中则直接返回，避免 `git worktree list` 调用。
- **Fanout**：未命中时调用 `getWorktreePathsPortable(dir)`（5 秒超时，非 git 仓库返回 `[]`）。
- **上限保护**：`MAX_WORKTREE_FANOUT = 50`。超过时跳过 fanout，防止 pathological setups。
- **并行读取**：`Promise.all` 对所有候选 worktree 并行调用 `readBridgePointer`，延迟约等于最慢的一次 stat。
- **去重**：`sanitizePath` 规范化后去重，避免重复 stat。
- ** freshest 选择**：返回 `ageMs` 最小的指针，并附带找到它的目录 `dir`，以便调用方在恢复失败时清除正确文件。

## 关键代码路径与文件引用

- **本文件**：`src/bridge/bridgePointer.ts`（210 行）
- **调用方**：
  - `src/bridge/bridgeMain.ts`：standalone 模式，会话创建后写入，关闭/恢复时清除，`--continue` 时读取
  - `src/bridge/replBridge.ts`：REPL 模式，动态导入使用 `writeBridgePointer`/`clearBridgePointer`
  - `src/tools/EnterWorktreeTool/`：间接关联，worktree 切换影响指针存储目录
- **依赖工具**：`src/utils/debug.js`（`logForDebugging`）、`src/utils/errors.js`（`isENOENT`）、`src/utils/getWorktreePathsPortable.js`（`getWorktreePathsPortable`）、`src/utils/lazySchema.js`（`lazySchema`）、`src/utils/sessionStoragePortable.js`（`getProjectsDir`、`sanitizePath`）、`src/utils/slowOperations.js`（`jsonParse`、`jsonStringify`）

## 依赖与外部交互

- **本地文件系统**：通过 `fs/promises` 读写 `bridge-pointer.json`。
- **Git worktree**：通过 `getWorktreePathsPortable` 执行 `git worktree list`（带超时和错误降级）。
- **后端 TTL 语义**：4 小时 TTL 与服务器端 `BRIDGE_LAST_POLL_TTL` 对齐。

## 风险、边界与改进建议

1. **mtime 刷新可靠性**：如果进程在 4 小时内完全没有触发任何需要重写指针的事件，指针可能过期，即使桥接实际上一直在正常运行。当前设计假设桥接会定期调用 `writeBridgePointer` 刷新。
2. **`getWorktreePathsPortable` 的 5 秒超时**：在 `--continue` fast path 未命中时，这 5 秒会阻塞恢复提示。对于大型 monorepo 或慢速文件系统，可能造成明显卡顿。
3. **`MAX_WORKTREE_FANOUT = 50` 的硬编码**：对于使用大量 worktree 的工作流，这个上限可能过于保守，导致恢复失败。
4. **竞态条件**：如果用户在桥接正在写入指针时 `kill -9`，文件可能处于半写状态。`readBridgePointer` 的 `safeJsonParse` 会返回 `null`，Zod 解析失败，最终清除文件——合理降级，但用户失去了恢复机会。
5. **多实例覆盖**：同一目录下只能有一个指针。如果用户在同一目录启动第二个桥接实例，第二个会覆盖第一个的指针。第一个实例崩溃后，用户只能恢复到第二个会话。这是按目录隔离而非按进程隔离的设计取舍。
6. **改进建议**：引入 PID 文件或进程锁，检测同一目录是否已有活跃桥接，避免覆盖；将 `MAX_WORKTREE_FANOUT` 配置化；在 schema 解析失败时将损坏内容备份到 `.bridge-pointer.json.bak`，便于排查。
