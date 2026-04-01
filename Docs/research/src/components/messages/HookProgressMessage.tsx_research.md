# HookProgressMessage.tsx 研究文档

> 文件路径：`/home/sansha/Github/claude-code-instructkr/src/components/messages/HookProgressMessage.tsx`  
> 技术栈：React + TypeScript，Ink 终端 UI 库，React Compiler（编译后产物含 `_c` 缓存数组）

---

## 1. 场景与职责

`HookProgressMessage` 是一个纯展示型 React 组件，专门负责在终端 UI（Ink）中渲染**钩子（Hook）执行进度**的瞬态提示。它服务于 Claude Code 的 Hook 系统——当外部或内部 Hook 在特定生命周期事件（如 `PreToolUse`、`PostToolUse`、`SessionStart` 等）触发时，该组件向用户反馈“有多少个 Hook 正在运行”以及“是否已全部完成”。

### 1.1 核心使用场景

- **工具调用前（PreToolUse）**：在 `AssistantToolUseMessage.tsx` 中，当模型发起一个 `tool_use` 块且该工具关联的 `PreToolUse` Hook 尚未执行完毕时，显示进度提示。
- **工具结果后（PostToolUse）**：在 `UserToolSuccessMessage.tsx` 中，当工具已成功返回结果，但 `PostToolUse` Hook 仍在异步处理（如后处理、日志记录、权限复核）时，在结果消息底部追加进度提示。
- **其他 Hook 事件**：理论上支持所有 `HookEvent` 类型（如 `SessionStart`、`Stop`、`SubagentStop` 等），但当前代码对 `PreToolUse`/`PostToolUse` 做了特殊分支处理。

### 1.2 与 transcript 模式的关系

在 transcript 模式（`screen === 'transcript'`，即用户按 `Ctrl+O` 查看完整历史）下，消息树一旦渲染便**不会再重新触发 re-render**。如果此时显示动态的 `"Running…"`，该文本会永远卡在屏幕上。因此组件对 `PreToolUse`/`PostToolUse` 在 transcript 模式下做了降级：改为显示静态摘要（如 `"1 PreToolUse hook ran"`），而在正常交互模式下则直接返回 `null`（把动态进度交给工具自身的 `renderToolUseProgressMessage` 去展示）。

---

## 2. 功能点目的

### 2.1 进度可见性（Visibility of Progress）

Hook 执行可能是秒级甚至分钟级的异步操作（例如外部 HTTP Hook、本地脚本 Hook）。若没有任何 UI 反馈，用户会误以为系统卡死。`HookProgressMessage` 通过轻量的一行文本（`Running PreToolUse hook…`）填补这一空白。

### 2.2 避免重复/冗余渲染

- **无进度时不渲染**：当 `inProgressHookCount === 0` 时直接返回 `null`。
- **已完成时不渲染**：当 `resolvedHookCount === inProgressHookCount`（所有已启动的 Hook 都已结束）时返回 `null`。
- **正常模式下 Pre/Post 不渲染**：因为工具自身的进度 UI（如 Bash 的命令执行动画、FileEdit 的 diff 预览）已经提供了更丰富的反馈，Hook 的泛型进度提示会被隐藏，防止信息重叠。

### 2.3 单复数适配

组件内部根据 `inProgressHookCount` 的值动态选择名词：
- `1` → `" hook"` / `" hook…"`
- `>1` → `" hooks"` / `" hooks…"`

### 2.4 视觉一致性

所有输出都包裹在 `<MessageResponse>` 中，确保前缀统一为 `⎿ `，且使用 `dimColor={true}` 的灰色文本，避免抢夺用户对主内容（工具结果、模型回复）的注意力。

---

## 3. 具体技术实现

### 3.1 Props 接口

```tsx
type Props = {
  hookEvent: HookEvent;
  lookups: ReturnType<typeof buildMessageLookups>;
  toolUseID: string;
  verbose: boolean;        // 当前未在组件内消费，仅透传兼容
  isTranscriptMode?: boolean;
};
```

- `hookEvent`：要监听的 Hook 事件类型。
- `lookups`：由 `buildMessageLookups()` 预计算的查找表，包含 `inProgressHookCounts` 和 `resolvedHookCounts`。
- `toolUseID`：当前关联的 `tool_use_id`，用于在嵌套 Map 中索引。

### 3.2 核心渲染逻辑（三段式守卫）

组件采用三层提前返回（early return）策略：

1. **第一层：无进行中 Hook**
   ```tsx
   const inProgressHookCount = lookups.inProgressHookCounts.get(toolUseID)?.get(hookEvent) ?? 0;
   if (inProgressHookCount === 0) return null;
   ```
   若该 `(toolUseID, hookEvent)` 组合没有任何进行中的 Hook，直接不渲染。

2. **第二层：PreToolUse / PostToolUse 特殊处理**
   ```tsx
   if (hookEvent === 'PreToolUse' || hookEvent === 'PostToolUse') {
     if (isTranscriptMode) {
       // 渲染静态摘要："N PreToolUse hooks ran"
       return <MessageResponse>...</MessageResponse>;
     }
     return null; // 正常模式交给工具自身进度
   }
   ```

3. **第三层：全部已解决**
   ```tsx
   const resolvedHookCount = lookups.resolvedHookCounts.get(toolUseID)?.get(hookEvent) ?? 0;
   if (resolvedHookCount === inProgressHookCount) return null;
   ```
   若所有已知的进行中 Hook 都已完成，则隐藏提示。

4. **最终渲染**
   显示 `"Running {hookEvent} hook…"` 或 `"Running {hookEvent} hooks…"`。

### 3.3 底层数据结构：`buildMessageLookups`

`lookups` 的生成逻辑位于 `src/utils/messages.ts` 的 `buildMessageLookups()` 函数中。与 Hook 进度相关的两个字段类型为：

```ts
export type MessageLookups = {
  inProgressHookCounts: Map<string, Map<HookEvent, number>>;
  resolvedHookCounts:   Map<string, Map<HookEvent, number>>;
  // ...
};
```

#### 3.3.1 `inProgressHookCounts` 的构建

在 `buildMessageLookups` 中，遍历所有 `normalizedMessages`：

```ts
for (const msg of normalizedMessages) {
  if (msg.type === 'progress') {
    const toolUseID = msg.parentToolUseID;
    // ...
    if (msg.data.type === 'hook_progress') {
      const hookEvent = msg.data.hookEvent;
      let byHookEvent = inProgressHookCounts.get(toolUseID);
      if (!byHookEvent) {
        byHookEvent = new Map();
        inProgressHookCounts.set(toolUseID, byHookEvent);
      }
      byHookEvent.set(hookEvent, (byHookEvent.get(hookEvent) ?? 0) + 1);
    }
  }
}
```

- **来源**：`progress` 类型的消息，且 `data.type === 'hook_progress'`。
- `parentToolUseID` 作为外层 Map 的 key，`hookEvent` 作为内层 Map 的 key。
- **计数方式**：简单累加，每个 `hook_progress` 进度消息贡献 +1。这意味着如果同一个 Hook 多次发送进度更新，计数会**大于实际 Hook 数量**。但在当前协议中，`hook_progress` 通常每个 Hook 只发一条（启动时），因此该计数可近似视为“启动了多少个 Hook”。

#### 3.3.2 `resolvedHookCounts` 的构建

遍历 `normalizedMessages` 中的 `isHookAttachmentMessage(msg)`（即 Hook 执行完成后产生的 attachment 消息，如 `hook_success`、`hook_additional_context` 等）：

```ts
if (isHookAttachmentMessage(msg)) {
  const toolUseID = msg.attachment.toolUseID;
  const hookEvent = msg.attachment.hookEvent;
  const hookName = (msg.attachment as HookAttachmentWithName).hookName;
  if (hookName !== undefined) {
    let byHookEvent = resolvedHookNames.get(toolUseID);
    if (!byHookEvent) { /* init Map */ }
    let names = byHookEvent.get(hookEvent);
    if (!names) { names = new Set(); byHookEvent.set(hookEvent, names); }
    names.add(hookName);
  }
}
```

- **去重逻辑**：按 `hookName` 去重（使用 `Set<string>`）。
- **原因**：单个 Hook 可能产生多条 attachment 消息（例如一条 `hook_success` 加一条 `hook_additional_context`），但它们在逻辑上只代表“一个 Hook 已完成”。
- **最终转换**：遍历结束后，将 `Set` 的 `size` 写入 `resolvedHookCounts`。

### 3.4 与静态渲染协议的交互

`src/components/Messages.tsx` 中的 `shouldRenderStatically()` 函数决定了某条消息是否应被标记为“静态”（即不再接受后续更新）。该函数显式检查了 `PostToolUse` Hook 的未解决状态：

```ts
// Check if there are any unresolved PostToolUse hooks for this tool use
// If so, keep the message transient so the HookProgressMessage can update
if (hasUnresolvedHooksFromLookup(toolUseID, 'PostToolUse', lookups)) {
  return false;
}
```

而 `hasUnresolvedHooksFromLookup`（同样位于 `src/utils/messages.ts`）的实现正是对比 `inProgressHookCounts` 与 `resolvedHookCounts`：

```ts
export function hasUnresolvedHooksFromLookup(
  toolUseID: string,
  hookEvent: HookEvent,
  lookups: MessageLookups,
): boolean {
  const inProgressCount = lookups.inProgressHookCounts.get(toolUseID)?.get(hookEvent) ?? 0;
  const resolvedCount   = lookups.resolvedHookCounts.get(toolUseID)?.get(hookEvent) ?? 0;
  return inProgressCount > resolvedCount;
}
```

这意味着 `HookProgressMessage` 的显示/隐藏不仅由自身决定，还**反向影响了消息树的静态化策略**：只要 `PostToolUse` Hook 未结束，对应的消息行就必须保持 transient，以便 Ink 在每一帧重新渲染并更新进度文本。

### 3.5 React Compiler 缓存

该文件为 React Compiler 编译后的产物。虽然源码写法简洁，但编译产物中会出现 `_c` 缓存数组（如 `const $ = _c(8)`），用于自动记忆化 props 和局部变量，减少不必要的 re-render。由于 `HookProgressMessage` 本身是无状态纯函数，且所有计算都是 O(1) 的 Map 查找，编译器主要优化的是 JSX 节点的对象引用稳定性。

---

## 4. 关键代码路径与文件引用

### 4.1 本文件

- `/home/sansha/Github/claude-code-instructkr/src/components/messages/HookProgressMessage.tsx`

### 4.2 直接调用方

| 文件 | 调用位置 | 传入的 `hookEvent` | 备注 |
|------|----------|-------------------|------|
| `src/components/messages/AssistantToolUseMessage.tsx` | `renderToolUseProgressMessage()` 内部 | `"PreToolUse"` | 包裹在 `<SentryErrorBoundary>` 中，与工具自身进度消息并列渲染 |
| `src/components/messages/UserToolResultMessage/UserToolSuccessMessage.tsx` | 组件返回的 JSX 底部 | `"PostToolUse"` | 包裹在 `<SentryErrorBoundary>` 中，位于工具结果内容之后 |

### 4.3 数据与类型依赖

| 文件 | 提供的符号 | 作用 |
|------|-----------|------|
| `src/utils/messages.ts` | `buildMessageLookups`, `MessageLookups`, `hasUnresolvedHooksFromLookup` | 预计算 Hook 计数、判断是否有未解决 Hook |
| `src/entrypoints/sdk/coreSchemas.ts` | `HOOK_EVENTS`（运行时数组） | 定义所有合法的 Hook 事件字符串 |
| `src/entrypoints/sdk/coreTypes.ts` | `HookEvent`（类型） | TypeScript 联合类型，由 `HOOK_EVENTS` 推导 |
| `src/types/hooks.ts` | `HookProgress` | 定义 `hook_progress` 数据结构 |
| `src/components/MessageResponse.tsx` | `MessageResponse` | 统一消息前缀渲染（`⎿ `） |
| `src/components/SentryErrorBoundary.tsx` | `SentryErrorBoundary` | 错误边界，防止 Hook 渲染异常导致整棵树崩溃 |
| `src/ink.js` | `Box`, `Text` | Ink 的终端布局与文本组件 |

### 4.4 间接影响路径

- `src/components/Messages.tsx` → `shouldRenderStatically()` → `hasUnresolvedHooksFromLookup(toolUseID, 'PostToolUse', lookups)`  
  该路径决定了消息是否保持 transient，从而间接控制 `HookProgressMessage` 是否有机会更新。

---

## 5. 依赖与外部交互

### 5.1 对 `lookups` 的强依赖

`HookProgressMessage` 不订阅任何全局状态（如 Redux、Zustand、React Context），也不发起任何副作用（`useEffect`）。它完全依赖父组件传入的 `lookups` 对象。`lookups` 由 `Messages.tsx` 的 `useMemo` 在每次 `normalizedMessages` 变化时重新计算，因此：

- **数据流是单向的**：消息数组更新 → `buildMessageLookups` 重新执行 → `lookups` 引用变化 → 父组件 re-render → `HookProgressMessage` re-render。
- **无本地缓存**：由于 `lookups` 已经是预计算的 O(1) 结构，组件内部不需要额外的 `useMemo`。

### 5.2 与 Ink 渲染引擎的交互

Ink 在终端中使用 Yoga 布局引擎。`HookProgressMessage` 返回的 JSX 结构非常简单：

```tsx
<MessageResponse>
  <Box flexDirection="row">
    <Text dimColor={true}>Running </Text>
    <Text dimColor={true} bold={true}>{hookEvent}</Text>
    <Text dimColor={true}>{noun}</Text>
  </Box>
</MessageResponse>
```

- `flexDirection="row"` 确保三段文本在同一行显示。
- `dimColor={true}` 使用终端的“暗淡色”（通常是灰色），符合进度提示的次要信息定位。
- `MessageResponse` 内部通过 `NoSelect` 组件固定前缀 `⎿ `，并通过 `Ratchet` 组件（当 `height` 未定义时）实现离屏锁定，防止滚动时闪烁。

### 5.3 与 Sentry 错误边界的交互

调用方（`AssistantToolUseMessage` 和 `UserToolSuccessMessage`）都用 `<SentryErrorBoundary>` 包裹了 `HookProgressMessage`。这是因为：

- Hook 名称或事件数据可能来自外部插件/用户配置，存在不可预期性。
- 如果 `lookups` 的 Map 结构在未来被意外修改（如并发写入），可能抛出异常。
- 错误边界确保即使进度提示崩溃，工具调用主体 UI 仍然可见。

---

## 6. 风险、边界与改进建议

### 6.1 计数精度风险：`inProgressHookCounts` 可能高估

**问题**：`inProgressHookCounts` 对每条 `hook_progress` 消息都 +1。如果后端或 Hook 实现错误地发送了多条 `hook_progress`（例如重试、心跳、或批量更新），计数会大于实际运行的 Hook 数量，导致 `"Running X hooks…"` 永远显示（因为 `resolvedHookCounts` 按唯一 `hookName` 计数，可能无法追上）。

**缓解**：当前代码在 `buildMessageLookups` 中未对 `inProgressHookCounts` 做去重。由于 `hook_progress` 消息通常只发一次，该风险较低，但在高并发或网络抖动场景下可能成为 bug。

**建议**：考虑像 `resolvedHookCounts` 一样，在 `inProgressHookCounts` 中也按 `hookName` 去重，或引入一个明确的“Hook 开始”与“Hook 结束”消息协议。

### 6.2 `PreToolUse`/`PostToolUse` 在正常模式下完全隐藏

**问题**：当前逻辑对这两个事件在正常模式下返回 `null`，意味着用户看不到任何 Hook 进度。如果某个 `PreToolUse` Hook 执行时间很长（例如等待用户通过外部系统审批），而工具自身又没有进度 UI，用户会面临“空白等待”。

**建议**：
- 引入一个超时降级机制：如果 Hook 执行超过 N 秒，即使正常模式也显示一个轻量提示。
- 或者允许工具在 `renderToolUseProgressMessage` 中显式决定是否让 Hook 进度透显。

### 6.3 `verbose` prop 的未使用

组件签名包含 `verbose: boolean`，但源码中从未读取该值。这可能是一个历史遗留或未来扩展的占位符。

**建议**：如果确实不需要，应从 Props 中移除以减少混淆；如果计划用于“在 verbose 模式下显示更详细的 Hook 信息（如 Hook 名称、耗时）”，则应尽快实现或添加 TODO 注释。

### 6.4 Transcript 模式下的静态摘要语义

当前 transcript 模式显示 `"N PreToolUse hooks ran"`，使用的是过去时 `ran`。但如果 Hook 实际上**正在运行**（用户打开 transcript 时刚好有 Hook 在进行中），过去时会造成语义偏差。由于 transcript 消息一旦静态化就不会再更新，这个文本会永远停留在 `ran`，无论 Hook 最终是成功还是失败。

**建议**：
- 在 transcript 序列化时，将 Hook 的最终状态（成功/失败/取消）一并写入，静态摘要可改为 `"N PreToolUse hooks ran (success)"` 或类似形式。
- 或者，在 transcript 模式下完全省略 Hook 进度摘要，因为历史记录更关注工具调用和结果，而非瞬态的 Hook 执行过程。

### 6.5 对 `lookups` 引用稳定性的隐式假设

`HookProgressMessage` 通过 `lookups.inProgressHookCounts.get(toolUseID)?.get(hookEvent)` 直接读取。如果未来有人将 `lookups` 从 `useMemo` 改为普通对象（或浅拷贝），会导致不必要的 re-render。

**建议**：在 `Messages.tsx` 的 `useMemo` 注释中明确说明 `lookups` 的引用稳定性对下游组件（包括 `HookProgressMessage`）的 memoization 至关重要。

### 6.6 扩展性：其他 HookEvent 的展示

当前代码对 `PreToolUse`/`PostToolUse` 做了特殊处理，但对 `SessionStart`、`Stop`、`SubagentStop` 等事件走的是通用路径（`"Running SessionStart hook…"`）。这些事件在终端 UI 中的出现频率和视觉优先级尚不明确。

**建议**：
- 收集实际运行数据，评估是否需要为 `Stop` 或 `SubagentStop` 设计更具体的文案（如 `"Stopping subagent…"` 而非 `"Running SubagentStop hook…"`）。
- 考虑将文案映射表抽离为配置，便于本地化或插件覆盖。

---

*文档生成时间：2026-04-01*  
*基于源码 commit 范围内的最新实现*
