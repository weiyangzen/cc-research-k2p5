# HighlightedThinkingText.tsx 研究文档

> 文件路径：`/home/sansha/Github/claude-code-instructkr/src/components/messages/HighlightedThinkingText.tsx`
> 组件类型：React/TypeScript 函数组件（Ink 终端 UI）
> 编译特征：经 React Compiler 编译（产物含 `_c` 缓存数组）

---

## 场景与职责

`HighlightedThinkingText` 是 Claude Code 终端 UI 中负责渲染**用户提示消息文本**的专用展示组件。它的核心职责是在 `UserPromptMessage.tsx` 的调用下，将用户输入的纯文本以两种视觉形态之一输出到终端：

1. **Brief 布局**（紧凑聊天风格）：当 `useBriefLayout` 为 `true` 时，组件模拟现代聊天应用的消息气泡样式，左侧缩进 2 格，顶部显示 "You" 标签与可选时间戳，下方直接输出文本。
2. **标准布局**（指针列表风格）：默认模式下，文本前带一个 `figures.pointer`（通常为 `▸` 或 `>`）指针符号，并根据全局功能开关对文本中的 "ultrathink" 关键字进行**逐字符彩虹色高亮**。

该组件同时承担**状态感知渲染**的职责：
- 感知消息是否处于**队列中**（`useQueuedMessage` 的 `isQueued`），队列中的消息会以 `subtle`（暗淡）色显示，降低视觉权重。
- 感知消息是否被**消息操作导航选中**（`MessageActionsSelectedContext`），选中时指针使用 `suggestion` 色，未选中时使用 `subtle` 色。

---

## 功能点目的

### 1. Ultrathink 彩虹高亮（彩蛋/功能提示）

Claude Code 支持一种名为 "ultrathink" 的扩展思考模式。当用户在提示中显式包含该关键词时，系统会触发更深度的推理流程。`HighlightedThinkingText` 的彩虹高亮有两个产品目的：
- **视觉反馈**：让用户在发送前立即确认自己的输入被系统识别为特殊触发词。
- **品牌趣味性**：通过彩虹色（ROYGBIV）逐字符着色，赋予命令行界面一种活泼的彩蛋体验。

该高亮受双重门控保护：
- **编译时门控**：`feature('ULTRATHINK')`（Bun bundle 构建标志），确保外部构建不会包含相关代码。
- **运行时门控**：GrowthBook flag `tengu_turtle_carbon`，用于灰度发布或紧急关闭。

### 2. Brief 布局（KAIROS/KAIROS_BRIEF 特性）

Brief 布局是 Claude Code 为支持 "KAIROS" 模式而引入的紧凑消息流视图。其设计目标是将传统的 "指针列表" 转换为更像 Slack/iMessage 的连续对话流，减少垂直空间占用并提升可读性。`HighlightedThinkingText` 在此布局下：
- 移除指针符号。
- 增加左侧缩进（`paddingLeft={2}`）。
- 添加 "You" 身份标签与动态时间戳。
- 背景色由父级 `UserPromptMessage` 的 `Box` 控制，本组件不再渲染背景。

### 3. 队列状态视觉降级

当消息被 `QueuedMessageProvider` 包裹时（例如用户输入正在排队等待处理），`isQueued` 为 `true`。此时组件将文本和标签颜色统一降级为 `subtle`，避免用户将未处理消息与已确认消息混淆。

---

## 具体技术实现（关键流程/数据结构/协议/命令）

### Props 接口

```ts
type Props = {
  text: string;               // 要渲染的文本（已由父级截断处理）
  useBriefLayout?: boolean;   // 是否使用紧凑聊天布局
  timestamp?: string;         // ISO 时间戳，仅在 brief 布局下显示
};
```

### 关键流程 1：Brief 布局分支（早期返回）

```tsx
if (useBriefLayout) {
  const ts = timestamp ? formatBriefTimestamp(timestamp) : "";
  return (
    <Box flexDirection="column" paddingLeft={2}>
      <Box flexDirection="row">
        <Text color={isQueued ? "subtle" : "briefLabelYou"}>You</Text>
        {ts ? <Text dimColor={true}> {ts}</Text> : null}
      </Box>
      <Text color={isQueued ? "subtle" : "text"}>{text}</Text>
    </Box>
  );
}
```

- **时间戳格式化**：调用 `formatBriefTimestamp`，该函数根据消息时间与当前时间的差距，按三个梯度输出：
  - 同一天：仅显示时间（如 `1:30 PM` 或 `13:30`，取决于 POSIX locale）。
  - 6 天内：显示 "星期几, 时间"。
  - 更旧：显示 "星期几, 月 日, 时间"。
  - 内部通过 `LC_ALL > LC_TIME > LANG` 的优先级读取环境变量，并手动将 POSIX 格式（`en_GB.UTF-8`）转换为 BCP 47（`en-GB`），以解决 Bun/V8 在 macOS 上忽略 POSIX locale 的问题。

### 关键流程 2：标准布局 + Ultrathink 触发器检测

```tsx
const triggers = isUltrathinkEnabled() ? findThinkingTriggerPositions(text) : [];
```

- `isUltrathinkEnabled()` 先检查 `feature('ULTRATHINK')`，若未启用直接短路返回 `false`，避免不必要的 GrowthBook 查询。
- `findThinkingTriggerPositions(text)` 使用正则 `/\bultrathink\b/gi` 进行全局不区分大小写匹配，返回每个匹配项的 `{ word, start, end }` 数组。
- **正则状态隔离**：源码注释特别指出，每次调用都创建新的 `/g` 字面量，而不是共享实例。这是因为 `hasUltrathinkKeyword` 也使用同一正则的 `.test()`，而 `.test()` 会修改 `lastIndex`，若共享实例会导致 `matchAll` 在不同渲染间泄漏状态。

### 关键流程 3：文本分段与彩虹着色

当 `triggers.length > 0` 时，组件将文本拆分为 "普通文本段" 和 "彩虹高亮段"：

```tsx
const parts: React.ReactNode[] = [];
let cursor = 0;
for (const t of triggers) {
  if (t.start > cursor) {
    parts.push(<Text key={`plain-${cursor}`} color="text">{text.slice(cursor, t.start)}</Text>);
  }
  for (let i = t.start; i < t.end; i++) {
    parts.push(<Text key={`rb-${i}`} color={getRainbowColor(i - t.start)}>{text[i]}</Text>);
  }
  cursor = t.end;
}
if (cursor < text.length) {
  parts.push(<Text key={`plain-${cursor}`} color="text">{text.slice(cursor)}</Text>);
}
```

- **分段策略**：采用双指针（`cursor`）遍历，将非触发文本和触发文本交替放入 `parts` 数组。
- **逐字符渲染**：对于触发词中的每一个字符，单独创建一个 `<Text>` 节点，并传入 `getRainbowColor(i - t.start)` 获取颜色。
- **颜色轮询**：`getRainbowColor` 内部维护两个颜色数组：
  - `RAINBOW_COLORS`：`['rainbow_red', 'rainbow_orange', 'rainbow_yellow', 'rainbow_green', 'rainbow_blue', 'rainbow_indigo', 'rainbow_violet']`
  - `RAINBOW_SHIMMER_COLORS`：对应带 `_shimmer` 后缀的变体（当前组件未使用 shimmer 模式）
  - 通过 `charIndex % colors.length` 循环取色，实现彩虹波浪效果。

### 关键流程 4：最终组装

```tsx
return (
  <Text>
    <Text color={pointerColor}>{figures.pointer} </Text>
    {parts}
  </Text>
);
```

- 指针符号与文本处于同一个 `<Text>` 父节点下，确保 Ink 的 Yoga 布局引擎将它们视为同一行内元素。
- `pointerColor` 根据 `isSelected` 在 `suggestion` 和 `subtle` 之间切换。

---

## 关键代码路径与文件引用

### 直接依赖文件

| 文件路径 | 作用 |
|---------|------|
| `src/components/messages/HighlightedThinkingText.tsx` | **本组件**：文本渲染、彩虹高亮、brief 布局。 |
| `src/components/messages/UserPromptMessage.tsx` | **唯一调用方**：负责截断超长文本、计算 `useBriefLayout`、传递 `timestamp` 和 `displayText`。 |
| `src/context/QueuedMessageContext.tsx` | 提供 `useQueuedMessage` Hook，返回 `{ isQueued, isFirst, paddingWidth }`。 |
| `src/components/messageActions.tsx` | 导出 `MessageActionsSelectedContext`（布尔值）和 `useSelectedMessageBg` 等消息操作导航基础设施。 |
| `src/utils/thinking.ts` | 提供 `isUltrathinkEnabled()`、`findThinkingTriggerPositions()`、`getRainbowColor()`。 |
| `src/utils/formatBriefTimestamp.ts` | 提供 `formatBriefTimestamp()`，处理 POSIX locale 到 BCP 47 的转换。 |
| `src/ink.ts` | Ink 包装层，导出 `Box`、`Text` 等经过主题系统封装的组件。 |

### 间接依赖与门控系统

| 文件路径 | 作用 |
|---------|------|
| `src/services/analytics/growthbook.ts` | `getFeatureValue_CACHED_MAY_BE_STALE('tengu_turtle_carbon', true)` 提供运行时功能开关。 |
| `bun:bundle` | 构建时 `feature('ULTRATHINK')` 和 `feature('KAIROS')` 的来源。 |
| `src/bootstrap/state.ts` | `getKairosActive()`、`getUserMsgOptIn()` 用于计算 brief 布局的启用条件。 |
| `src/state/AppState.ts` | `useAppState` 提供 `isBriefOnly` 和 `viewingAgentTaskId`。 |
| `src/utils/envUtils.ts` | `isEnvTruthy(process.env.CLAUDE_CODE_BRIEF)` 读取环境变量。 |

### 调用链（Brief 布局）

```
REPL.tsx (或类似根组件)
  └── UserPromptMessage
        └── 计算 useBriefLayout（涉及 feature/KAIROS/AppState/GrowthBook/env）
        └── 计算 displayText（10k 字符截断）
        └── HighlightedThinkingText (useBriefLayout=true)
              └── formatBriefTimestamp
              └── useQueuedMessage
```

### 调用链（标准布局 + Ultrathink）

```
REPL.tsx
  └── UserPromptMessage
        └── HighlightedThinkingText (useBriefLayout=false)
              └── isUltrathinkEnabled() → feature + GrowthBook
              └── findThinkingTriggerPositions → /\bultrathink\b/gi
              └── getRainbowColor → Theme 颜色数组
              └── MessageActionsSelectedContext
```

---

## 依赖与外部交互

### 1. React Context 依赖

- **`QueuedMessageContext`**：
  - 消费方式：`useQueuedMessage()?.isQueued ?? false`
  - 若组件不在 `QueuedMessageProvider` 树内，返回 `undefined`，通过空值合并运算符默认视为 `false`。
  - 该 Context 的值在 `QueuedMessageProvider` 中通过 `React.useMemo` 缓存，依赖 `[isFirst, padding]`。

- **`MessageActionsSelectedContext`**：
  - 消费方式：`useContext(MessageActionsSelectedContext)`
  - 这是一个简单的布尔 Context，由消息操作导航系统在用户上下移动光标时重新渲染对应消息节点来切换。

### 2. Ink / 主题系统依赖

- **`Box` 与 `Text`**：均来自 `src/ink.ts`，实际对应 `ThemedBox` 和 `ThemedText`。它们将字符串颜色名（如 `"text"`、`"suggestion"`、`"rainbow_red"`）解析为当前主题下的 ANSI 颜色序列。
- **`figures.pointer`**：来自 `figures` npm 包，根据平台返回合适的 Unicode 符号（跨平台终端兼容性）。

### 3. 功能开关（Feature Flags）

- **`feature('ULTRATHINK')`**：Bun 构建时宏/标志，决定 `isUltrathinkEnabled()` 的代码是否被包含在最终 bundle 中。外部构建（如公开发布）可能完全剔除该分支。
- **`tengu_turtle_carbon`**：GrowthBook 运行时标志，允许在不重新构建的情况下开启/关闭 ultrathink 高亮。
- **`feature('KAIROS')` / `feature('KAIROS_BRIEF')`**：控制 brief 布局相关的 Hook 订阅和计算逻辑是否被包含。

### 4. 时间格式化与 Locale

- `formatBriefTimestamp` 不依赖任何第三方库，纯使用 JavaScript 原生 `Date` API。
- 它主动处理 POSIX locale 环境变量，是因为 Bun/V8 在 macOS 上对 `toLocaleString(undefined)` 的实现不遵循 POSIX 标准，导致 `LC_TIME` 等变量被忽略。

---

## 风险、边界与改进建议

### 风险 1：逐字符 `<Text>` 节点的渲染性能

**问题**：当用户输入包含多个 "ultrathink" 时，每个触发词的每个字符都会生成独立的 `<Text>` React 节点。例如输入 `"ultrathink ultrathink ultrathink"` 会产生 33 个 `<Text>` 叶子节点，加上普通文本段。

**影响**：
- Ink 的 Yoga 布局引擎需要为每个 `<Text>` 计算布局，在快速滚动或频繁重渲染（如消息操作导航选中的高亮切换）时可能增加帧时间。
- 虽然 `UserPromptMessage` 已对超过 10,000 字符的文本进行截断，但短文本的高频重渲染仍可能构成压力。

**建议**：
- 考虑将同一触发词内的连续同色字符合并为单个 `<Text>` 节点（当前已经是按字符拆分，但颜色是循环的，无法简单合并整个词；不过可以按颜色段合并，例如每 7 个字符一组）。
- 或者，如果 Ink 的 `Text` 支持 ANSI 转义序列内联，可以直接在字符串中插入 ANSI 颜色码，仅使用一个 `<Text>` 节点包裹整个文本。

### 风险 2：`findThinkingTriggerPositions` 的正则状态泄漏

**问题**：源码注释已指出该风险。虽然当前实现通过每次创建新正则字面量来规避，但这是一个容易在后续重构中被忽视的陷阱。若未来开发者将正则提取为模块级常量以"优化"性能，会立即引入 `lastIndex` 状态泄漏 Bug。

**建议**：
- 在 `thinking.ts` 中为 `findThinkingTriggerPositions` 添加显式的单元测试，覆盖 "先调用 `hasUltrathinkKeyword` 再调用 `findThinkingTriggerPositions`" 的场景。
- 或改用 `String.prototype.match()` 配合非全局正则，再手动计算索引，彻底消除 `lastIndex` 问题。

### 风险 3：Brief 布局下的 Ultrathink 高亮缺失

**问题**：当前代码中，Brief 布局分支（`if (useBriefLayout)`）是一个早期返回，**完全没有调用** `findThinkingTriggerPositions` 和彩虹高亮逻辑。这意味着在 KAIROS brief 模式下，用户输入 "ultrathink" 不会看到彩虹效果。

**影响**：
- 产品功能不一致：同一关键词在不同布局下视觉反馈不同。
- 用户可能误以为 brief 模式下 ultrathink 未生效。

**建议**：
- 若产品设计要求 brief 布局也支持 ultrathink 高亮，应将高亮逻辑提取为独立函数，在 brief 分支内对 `<Text color={...}>{text}</Text>` 的文本进行同样的分段着色。
- 若 brief 布局故意不显示彩虹效果，应在代码中添加注释说明该设计决策。

### 风险 4：`formatBriefTimestamp` 的 `NaN` 处理与空字符串

**问题**：当 `timestamp` 为无效 ISO 字符串时，`formatBriefTimestamp` 返回空字符串 `''`。在组件中这会导致 `ts ? <Text ...>` 不渲染时间戳，但 "You" 标签仍然显示。这在视觉上是可以接受的，但可能掩盖数据源问题。

**建议**：
- 考虑在开发模式下对无效时间戳输出警告或 fallback 文本（如 `"[invalid date]"`），以便在测试或调试时更快发现问题。

### 风险 5：React Compiler 编译产物的可维护性

**问题**：当前仓库中的 `.tsx` 文件似乎经过了 React Compiler（React 19 Compiler）的预编译，产物中充斥着手动缓存逻辑（`_c` 数组）。虽然这提升了运行时性能，但增加了代码阅读难度，且若未来需要手动修改编译产物，极易破坏缓存一致性。

**建议**：
- 确保构建流程是单向的（源码 → 编译产物），并且源码（未编译的 `.tsx`）始终作为 truth source 保存在仓库中。
- 若当前仓库中同时存在源码和编译产物，应明确哪一份是 truth source，避免在编译产物上直接做 Bug 修复。

### 改进建议：统一颜色降级逻辑

当前 brief 布局中，`isQueued` 分别作用于 "You" 标签和正文文本：

```tsx
<Text color={isQueued ? "subtle" : "briefLabelYou"}>You</Text>
<Text color={isQueued ? "subtle" : "text"}>{text}</Text>
```

可以提取一个 `const textColor = isQueued ? "subtle" : "text"` 变量，减少重复三元表达式，提升可读性。同理，标准布局中的 `pointerColor` 已经做了很好的提取，brief 布局可以借鉴。

### 改进建议：Key 的稳定性

彩虹高亮段的 key 使用 `rb-${i}`，其中 `i` 是文本在整个字符串中的绝对索引。这在同一触发词内是稳定的，但如果文本在重渲染时长度变化（虽然 `UserPromptMessage` 的 `displayText` 已用 `useMemo` 稳定），key 可能会发生偏移。由于当前 `parts` 数组是在每次渲染时全新构建的，key 的主要作用是帮助 React diff 同一渲染结果中的兄弟节点，因此现有方案足够。但如果未来支持文本编辑（如消息操作中的 Edit 功能导致文本实时变化），建议将 key 与触发词的 `start` 偏移结合，例如 `rb-${t.start}-${i - t.start}`。
