# exportRenderer.tsx 研究文档

## 场景与职责

`exportRenderer.tsx` 负责将 Claude Code 的会话消息（`Message[]`）离线渲染为 ANSI 字符串或纯文本，用于导出功能（如 `/copy`、会话转储、文件导出）。它利用与交互式 UI 相同的 React 组件（`Messages`、`AppStateProvider`、`KeybindingProvider`）进行渲染，但通过 `staticRender.tsx` 的 `renderToAnsiString` 在 headless 环境下输出，确保导出内容与用户屏幕上看到的一致。

核心创新点在于**分块流式渲染**（`streamRenderedMessages`）：将整个会话按 `chunkSize`（默认 40 条归一化消息）切分成多个独立渲染批次，避免一次性渲染超长会话时 Yoga 布局树和 Ink 屏幕缓冲区占用过多内存。实测在 538 条消息的会话中可降低约 55% 的 RSS 峰值。

## 功能点目的

1. **静态 Keybinding Provider (`StaticKeybindingProvider`)**
   - 为 headless 渲染提供最小化的 `KeybindingProvider`。
   - 去除了依赖 `useInput` 的 `ChordInterceptor`，避免在无 stdin 的 headless 环境中挂起。
   - 使用空的 ref 和 no-op 函数填充 provider 所需的上下文值。

2. **分块流式渲染 (`streamRenderedMessages`)**
   - 将消息列表按 `chunkSize` 切分为多个范围 `[offset, offset + chunkSize)`。
   - 每个 chunk 独立调用 `renderToAnsiString`，渲染后通过 `sink` 回调输出（如写入 stdout 或追加到文件）。
   - `Messages.renderRange` 保证跨 chunk 边界的 tool-call 分组和折叠逻辑仍然正确。
   - 通过 `stripAnsi(ansi).trim() === ''` 检测到空内容时提前终止循环。
   - 支持 `onProgress` 回调，用于导出进度条。

3. **纯文本导出 (`renderMessagesToPlainText`)**
   - 基于 `streamRenderedMessages`，对每个 chunk 调用 `stripAnsi` 去除 ANSI 转义码，再拼接为完整字符串。

4. **归一化消息上界估算 (`normalizedUpperBound`)**
   - 计算每个 `Message` 在 `normalizeMessages` 后可能产生的最大 `NormalizedMessage` 数量。
   - 字符串内容为 1 块，数组内容按数组长度计算，其他类型（如 `AttachmentMessage`）为 1。
   - 该上界用于确定流式循环的 `ceiling`，确保即使 `collapse` 操作减少了总数，循环也能覆盖全部消息。

## 具体技术实现

### 关键类型与函数

```tsx
export async function streamRenderedMessages(
  messages: Message[],
  tools: Tools,
  sink: (ansiChunk: string) => void | Promise<void>,
  {
    columns,
    verbose = false,
    chunkSize = 40,
    onProgress,
  }: {
    columns?: number
    verbose?: boolean
    chunkSize?: number
    onProgress?: (rendered: number) => void
  } = {},
): Promise<void>
```

### 渲染 chunk 的 JSX

```tsx
const renderChunk = (range: readonly [number, number]) =>
  renderToAnsiString(
    <AppStateProvider>
      <StaticKeybindingProvider>
        <Messages
          messages={messages}
          tools={tools}
          commands={[]}
          verbose={verbose}
          toolJSX={null}
          toolUseConfirmQueue={[]}
          inProgressToolUseIDs={new Set()}
          isMessageSelectorVisible={false}
          conversationId="export"
          screen="prompt"
          streamingToolUses={[]}
          showAllInTranscript={true}
          isLoading={false}
          renderRange={range}
        />
      </StaticKeybindingProvider>
    </AppStateProvider>,
    columns,
  )
```

### ceiling 计算

```ts
let ceiling = chunkSize
for (const m of messages) ceiling += normalizedUpperBound(m)
```

- `collapse` 只会减少归一化消息数，不会增加，因此 `ceiling` 一定足够大，循环最终会到达空切片并 break。

## 关键代码路径与文件引用

- **本文件**: `src/utils/exportRenderer.tsx`
- **静态渲染引擎**: `src/utils/staticRender.tsx` (`renderToAnsiString`, `renderToString`)
  - `staticRender.tsx` 进一步依赖 `src/ink.js` (`render`, `useApp`)
- **消息组件**: `src/components/Messages.js` (`Messages`)
- **应用状态上下文**: `src/state/AppState.js` (`AppStateProvider`)
- **快捷键上下文**: `src/keybindings/KeybindingContext.js` (`KeybindingProvider`)
- **用户快捷键加载**: `src/keybindings/loadUserBindings.js` (`loadKeybindingsSyncWithWarnings`)
- **快捷键类型**: `src/keybindings/types.js` (`KeybindingContextName`)
- **工具类型**: `src/Tool.js` (`Tools`)
- **消息类型**: `src/types/message.js` (`Message`)
- **调用方**:
  - `src/commands/export/` 相关导出命令
  - `src/commands/context/context.tsx`
  - `src/commands/plan/plan.tsx`

## 依赖与外部交互

- **第三方库**: `react`, `strip-ansi`
- **内部模块**: 如上所列
- **Node 内置**: `stream`（`PassThrough`，在 `staticRender.tsx` 中使用）

## 风险、边界与改进建议

1. **`renderRange` 的隐式契约**
   - `exportRenderer.tsx` 假设 `Messages` 组件支持 `renderRange` 且能正确处理跨 chunk 的 tool-call 配对。若 `Messages` 内部实现变更（如 `buildMessageLookups` 的索引方式改变），可能导致 chunk 边界处渲染异常。建议：增加集成测试，验证多 chunk 渲染与单 chunk 渲染的输出一致性。

2. **空内容检测的提前终止**
   - `stripAnsi(ansi).trim() === ''` 作为终止条件，在某些情况下可能过于激进（如消息仅包含 ANSI 颜色码而无可见字符）。建议：增加更精确的内容检测，或基于 `renderRange` 的实际归一化长度来判断终止。

3. **内存与性能权衡**
   - 虽然分块渲染降低了峰值 RSS，但每个 chunk 都需要重新构建完整的 React 树和 Yoga 布局，CPU 开销有所增加。建议：为超短会话（如消息数 < chunkSize）提供 bypass 路径，直接单 chunk 渲染。

4. **`StaticKeybindingProvider` 的维护成本**
   - 它是对 `KeybindingProvider` 的最小化模拟，若 `KeybindingProvider` 的 props 签名变更，此处需要同步更新。建议：考虑在 `KeybindingProvider` 内部支持一个 `staticMode` prop，避免重复维护模拟实现。

5. **`renderToAnsiString` 的 DEC 同步标记处理**
   - `staticRender.tsx` 中的 `extractFirstFrame` 依赖 `\x1B[?2026h` / `\x1B[?2026l` 标记。若 Ink 版本升级后改变了非 TTY 输出格式，提取逻辑可能失效。建议：将 `SYNC_START`/`SYNC_END` 标记抽取为配置常量，并增加 Ink 版本兼容性测试。
