# Messages.tsx 深度研究文档

## 1. 场景与职责

### 1.1 组件定位
`Messages.tsx` 是 Claude Code CLI 应用的核心消息渲染组件，负责：
- 渲染完整的对话消息列表（用户输入、助手回复、工具调用结果等）
- 管理消息的分组、折叠、虚拟化渲染
- 支持全屏模式和转录模式（transcript mode）的差异化展示
- 处理流式消息、思考块、工具调用等复杂交互状态

### 1.2 使用场景
| 场景 | 描述 |
|------|------|
| 主 REPL 界面 | 在 `REPL.tsx` 中作为主要消息展示区域 |
| 全屏模式 | 配合 `FullscreenLayout.tsx` 使用虚拟滚动 |
| 转录模式 (Ctrl+O) | 显示完整历史消息，支持搜索高亮 |
| 子代理视图 | 隐藏 logo，显示特定子集消息 |
| 导出/渲染 | 支持分块渲染用于导出功能 |

### 1.3 核心职责边界
- **不负责**：消息状态管理（由父组件/REPL 管理）
- **不负责**：用户输入处理（由 `PromptInput` 处理）
- **负责**：消息的视觉呈现、分组折叠、虚拟化优化

---

## 2. 功能点目的

### 2.1 消息处理流水线

```
原始消息 (Message[])
    ↓
normalizeMessages() - 将多内容块消息拆分为单内容块
    ↓
reorderMessagesInUI() - 调整工具调用和结果的顺序
    ↓
applyGrouping() - 将同类型工具调用分组
    ↓
collapseReadSearchGroups() - 折叠连续的读/搜索操作
    ↓
collapseHookSummaries() - 折叠钩子摘要
    ↓
collapseBackgroundBashNotifications() - 折叠后台 Bash 通知
    ↓
collapseTeammateShutdowns() - 折叠队友关闭消息
    ↓
renderableMessages - 最终渲染的消息列表
```

### 2.2 主要功能模块

#### 2.2.1 Brief 模式过滤 (`filterForBriefTool` / `dropTextInBriefTurns`)
- **目的**：在 Brief-only 模式下仅显示 Brief 工具输出和用户输入
- **触发条件**：`isBriefOnly=true` 且非转录模式
- **行为**：过滤掉助手文本，保留 Brief 工具调用和结果

#### 2.2.2 消息截断 (`computeSliceStart`)
- **目的**：防止非虚拟化模式下内存爆炸
- **阈值**：`MAX_MESSAGES_WITHOUT_VIRTUALIZATION = 200`
- **策略**：使用 UUID 锚点而非计数切片，避免滚动位置抖动

#### 2.2.3 虚拟滚动 (`VirtualMessageList`)
- **目的**：处理大规模消息列表（27k+ 消息）的性能优化
- **机制**：仅渲染视口 + 缓冲区内的消息
- **依赖**：`useVirtualScroll` hook

#### 2.2.4 消息操作 (`messageActions`)
- **功能**：支持键盘导航（↑↓）、展开/折叠、复制、编辑
- **上下文**：`MessageActionsSelectedContext`, `InVirtualListContext`

#### 2.2.5 搜索高亮
- **文本提取**：`extractSearchText` - 缓存降维后的搜索文本
- **位置扫描**：`scanElement` - DOM 级别的匹配位置计算
- **高亮渲染**：通过 `setPositions` 传递给父组件

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 消息类型层级
```typescript
// 基础消息类型（来自 types/message.js）
type Message = 
  | AssistantMessage 
  | UserMessage 
  | SystemMessage 
  | AttachmentMessage 
  | ProgressMessage
  | TombstoneMessage;

// 规范化后的消息（单内容块）
type NormalizedMessage = 
  | NormalizedAssistantMessage 
  | NormalizedUserMessage 
  | AttachmentMessage 
  | SystemMessage 
  | ProgressMessage;

// 可渲染消息（包含分组和折叠类型）
type RenderableMessage = 
  | NormalizedMessage
  | GroupedToolUseMessage
  | CollapsedReadSearchGroup;
```

#### 3.1.2 消息查找表 (MessageLookups)
```typescript
type MessageLookups = {
  siblingToolUseIDs: Map<string, Set<string>>     // 同消息内的工具调用 ID
  progressMessagesByToolUseID: Map<string, ProgressMessage[]>
  inProgressHookCounts: Map<string, Map<HookEvent, number>>
  resolvedHookCounts: Map<string, Map<HookEvent, number>>
  toolResultByToolUseID: Map<string, NormalizedMessage>
  toolUseByToolUseID: Map<string, ToolUseBlockParam>
  normalizedMessageCount: number
  resolvedToolUseIDs: Set<string>
  erroredToolUseIDs: Set<string>
}
```

#### 3.1.3 Props 接口
```typescript
type Props = {
  messages: Message[];                    // 原始消息数组
  tools: Tools;                           // 可用工具列表
  commands: Command[];                    // 可用命令列表
  verbose: boolean;                       // 详细模式
  toolJSX: { jsx: ReactNode; shouldHidePromptInput: boolean; } | null;
  toolUseConfirmQueue: ToolUseConfirm[];  // 待确认的工具调用
  inProgressToolUseIDs: Set<string>;      // 进行中的工具调用
  isMessageSelectorVisible: boolean;
  conversationId: string;
  screen: Screen;                         // 'main' | 'transcript'
  streamingToolUses: StreamingToolUse[];
  showAllInTranscript?: boolean;
  agentDefinitions?: AgentDefinitionsResult;
  onOpenRateLimitOptions?: () => void;
  hideLogo?: boolean;
  isLoading: boolean;
  hidePastThinking?: boolean;             // 转录模式隐藏历史思考
  streamingThinking?: StreamingThinking | null;
  streamingText?: string | null;          // 流式文本预览
  isBriefOnly?: boolean;
  unseenDivider?: UnseenDivider;          // 全屏模式新消息分隔线
  scrollRef?: RefObject<ScrollBoxHandle | null>;
  trackStickyPrompt?: boolean;
  jumpRef?: RefObject<JumpHandle | null>;
  onSearchMatchesChange?: (count: number, current: number) => void;
  scanElement?: (el: DOMElement) => MatchPosition[];
  setPositions?: (state: { positions: MatchPosition[]; rowOffset: number; currentIdx: number } | null) => void;
  disableRenderCap?: boolean;
  cursor?: MessageActionsState | null;
  setCursor?: (cursor: MessageActionsState | null) => void;
  cursorNavRef?: React.Ref<MessageActionsNav>;
  renderRange?: readonly [start: number, end: number];
}
```

### 3.2 关键流程

#### 3.2.1 消息规范化流程 (`normalizeMessages`)
```typescript
// 位于 utils/messages.ts
export function normalizeMessages(messages: Message[]): NormalizedMessage[] {
  let isNewChain = false;
  return messages.flatMap(message => {
    switch (message.type) {
      case 'assistant': {
        isNewChain = isNewChain || message.message.content.length > 1;
        return message.message.content.map((_, index) => ({
          type: 'assistant' as const,
          timestamp: message.timestamp,
          message: { ...message.message, content: [_] },
          uuid: isNewChain ? deriveUUID(message.uuid, index) : message.uuid,
          // ... 其他字段
        }));
      }
      case 'user': {
        // 类似处理，支持字符串或数组内容
      }
      // ... 其他类型直接返回
    }
  });
}
```

**关键点**：
- 将多内容块消息拆分为单内容块消息
- 使用 `deriveUUID` 生成确定性 UUID 避免 React key 抖动
- 保持消息顺序和关联性

#### 3.2.2 消息重排序流程 (`reorderMessagesInUI`)
```typescript
// 将工具结果消息移动到对应工具调用之后
// 原始顺序: tool_use -> pre_hooks -> tool_result -> post_hooks
// UI 顺序:  tool_use -> pre_hooks -> tool_result -> post_hooks
// （但物理位置上确保 tool_result 紧跟 tool_use）
```

#### 3.2.3 工具调用分组 (`applyGrouping`)
```typescript
// 将同消息 ID 和同工具名的工具调用分组
// 例如：一次 API 响应中的多个 Read 调用合并为一个 GroupedToolUseMessage
const groupedMessage: GroupedToolUseMessage = {
  type: 'grouped_tool_use',
  toolName: info.toolName,
  messages: group,           // 原始工具调用消息数组
  results: results,          // 对应的工具结果
  displayMessage: firstMsg,  // 用于显示的代表消息
  uuid: `grouped-${firstMsg.uuid}`,
  timestamp: firstMsg.timestamp,
  messageId: info.messageId,
};
```

#### 3.2.4 读/搜索折叠 (`collapseReadSearchGroups`)
```typescript
// 将连续的搜索/读取操作折叠为单个摘要消息
// 支持的折叠类型：
// - Grep/Glob 搜索
// - Read 文件读取
// - Bash 搜索/读取命令
// - MCP 工具调用
// - 内存文件操作

const result: CollapsedReadSearchGroup = {
  type: 'collapsed_read_search',
  searchCount: number;      // 搜索操作数
  readCount: number;        // 读取文件数
  listCount: number;        // 目录列表数
  memorySearchCount: number;
  memoryReadCount: number;
  memoryWriteCount: number;
  readFilePaths: string[];
  searchArgs: string[];
  messages: CollapsibleMessage[];
  displayMessage: firstMsg;
  uuid: `collapsed-${firstMsg.uuid}`;
  // ... 其他统计字段
};
```

### 3.3 虚拟滚动实现

#### 3.3.1 核心参数
```typescript
const DEFAULT_ESTIMATE = 3;        // 未测量项的默认高度估计
const OVERSCAN_ROWS = 80;          // 视口外缓冲区行数
const COLD_START_COUNT = 30;       // 冷启动时渲染的尾部消息数
const SCROLL_QUANTUM = 40;         // 滚动量化步长（减少重渲染）
const PESSIMISTIC_HEIGHT = 1;      // 未测量项的最小高度假设
const MAX_MOUNTED_ITEMS = 300;     // 最大挂载项数限制
const SLIDE_STEP = 25;             // 快速滚动时每帧新增项数
```

#### 3.3.2 高度缓存策略
```typescript
// 使用 Map 缓存已测量项的高度
const heightCache = useRef(new Map<string, number>());

// 列宽变化时的缩放策略（而非清空）
const ratio = prevColumns.current / columns;
for (const [k, h] of heightCache.current) {
  heightCache.current.set(k, Math.max(1, Math.round(h * ratio)));
}
```

#### 3.3.3 范围计算逻辑
```typescript
// 1. 粘性滚动（在底部）：从尾部向前遍历直到覆盖视口+缓冲区
if (isSticky) {
  const budget = viewportH + OVERSCAN_ROWS;
  start = n;
  while (start > 0 && totalHeight - offsets[start - 1]! < budget) {
    start--;
  }
  end = n;
}
// 2. 非粘性滚动：基于 scrollTop 二分查找起始位置
else {
  // 二分查找确定 start
  // 累积真实高度确定 end
  // 快速滚动时限制每帧新增项数（SLIDE_STEP）
}
```

### 3.4 搜索实现

#### 3.4.1 文本提取与缓存
```typescript
const searchTextCache = useRef(new WeakMap<RenderableMessage, string>());

const extractSearchText = useCallback((msg: RenderableMessage): string => {
  const cached = searchTextCache.current.get(msg);
  if (cached !== undefined) return cached;
  
  let text = renderableSearchText(msg);
  // 工具结果优先使用工具特定的 extractSearchText
  if (msg.type === 'user' && msg.toolUseResult) {
    const tool = findToolByName(tools, toolUseName);
    const extracted = tool?.extractSearchText?.(msg.toolUseResult);
    if (extracted !== undefined) text = extracted;
  }
  
  const lowered = text.toLowerCase();
  searchTextCache.current.set(msg, lowered);
  return lowered;
}, [tools]);
```

#### 3.4.2 匹配定位流程
```typescript
// 两阶段跳转 + 搜索引擎
// 1. 引擎阶段：在 extractSearchText 结果中查找匹配（快速）
// 2. 扫描阶段：DOM 渲染后扫描精确位置（准确）

function jump(i: number, wantLast: boolean): void {
  // 设置扫描请求
  scanRequestRef.current = { idx: i, wantLast, tries: 0 };
  // 滚动到目标索引
  scrollToIndex(i);
  // 触发 seek effect
  bumpSeek();
}

// seek effect 在渲染后执行
useEffect(() => {
  // 获取渲染后的元素
  const el = getItemElement(idx);
  // 扫描精确匹配位置
  const positions = scanElement?.(el) ?? [];
  // 高亮第一个/最后一个匹配
  highlight(wantLast ? positions.length - 1 : 0);
}, [seekGen]);
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件依赖图

```
Messages.tsx
├── MessageRow.tsx          # 单行消息渲染
│   ├── Message.tsx         # 消息内容分发
│   │   ├── AssistantTextMessage.tsx
│   │   ├── AssistantToolUseMessage.tsx
│   │   ├── AssistantThinkingMessage.tsx
│   │   ├── UserTextMessage.tsx
│   │   ├── UserToolResultMessage/
│   │   ├── AttachmentMessage.tsx
│   │   └── ...
│   └── MessageTimestamp.tsx
├── VirtualMessageList.tsx  # 虚拟滚动列表
│   └── useVirtualScroll.ts # 虚拟滚动逻辑
├── LogoV2/LogoV2.tsx       # Logo 头部
├── StatusNotices.tsx       # 状态通知
└── Divider.tsx             # 分隔线

工具函数:
├── utils/messages.ts       # 消息处理核心
│   ├── normalizeMessages()
│   ├── reorderMessagesInUI()
│   ├── buildMessageLookups()
│   └── ...
├── utils/groupToolUses.ts  # 工具调用分组
├── utils/collapseReadSearch.ts    # 读/搜索折叠
├── utils/collapseHookSummaries.ts # 钩子摘要折叠
├── utils/collapseBackgroundBashNotifications.ts
├── utils/collapseTeammateShutdowns.ts
├── utils/transcriptSearch.ts      # 搜索文本提取
└── utils/shouldShowUserMessage.ts # 消息过滤

类型定义:
└── types/message.js        # 消息类型定义（编译后）
    ├── Message
    ├── NormalizedMessage
    ├── RenderableMessage
    ├── GroupedToolUseMessage
    └── CollapsedReadSearchGroup
```

### 4.2 关键函数调用链

#### 4.2.1 渲染流程
```
MessagesImpl (Messages.tsx)
  ↓ useMemo
normalizeMessages() → reorderMessagesInUI() → applyGrouping() → 
collapseReadSearchGroups() → collapseHookSummaries() → 
collapseBackgroundBashNotifications() → collapseTeammateShutdowns()
  ↓
buildMessageLookups()
  ↓
renderableMessages (slice)
  ↓
renderMessageRow() (flatMap)
  ↓
<MessageRow />
  ↓
<Message /> (switch by message.type)
  ↓
具体消息组件 (AssistantTextMessage, UserToolResultMessage, etc.)
```

#### 4.2.2 虚拟滚动流程
```
VirtualMessageList
  ↓
useVirtualScroll(scrollRef, keys, columns)
  ↓
useSyncExternalStore(subscribe, getSnapshot)  // 监听滚动
  ↓
计算 range [start, end) 基于:
  - scrollTop + pendingDelta
  - offsets[] (累积高度)
  - isSticky (是否粘性底部)
  ↓
渲染:
  <Box height={topSpacer} />
  messages.slice(start, end).map(...)
  <Box height={bottomSpacer} />
  ↓
useLayoutEffect 测量高度并更新 heightCache
```

#### 4.2.3 搜索流程
```
用户输入 /
  ↓
jumpRef.current.setSearchQuery(query)
  ↓
引擎匹配:
  for each message:
    text = extractSearchText(message)  // 缓存的降维文本
    count = indexOf 循环计数
    if count > 0: matches.push(idx), prefixSum.push(total)
  ↓
找到最近消息 (基于 scrollTop)
  ↓
jump(matches[ptr], wantLast=true)
  ↓
滚动到消息 + 触发扫描 effect
  ↓
scanElement(el) → MatchPosition[]
  ↓
highlight(ord) → setPositions({ positions, rowOffset, currentIdx })
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

| 依赖 | 用途 |
|------|------|
| `react` / `react/compiler-runtime` | React 核心 + 编译器优化 |
| `bun:bundle` | 功能标志检测 (`feature()`) |
| `chalk` | 终端颜色输出 |
| `crypto` (UUID) | 消息唯一标识 |

### 5.2 内部模块依赖

#### 5.2.1 直接依赖（import）
```typescript
// 核心类型
import type { Message, NormalizedMessage, RenderableMessage, ... } from '../types/message.js';
import type { Tools } from '../Tool.js';
import type { Command } from '../commands.js';
import type { Screen } from '../screens/REPL.js';

// 工具函数
import { normalizeMessages, reorderMessagesInUI, buildMessageLookups, ... } from '../utils/messages.js';
import { applyGrouping } from '../utils/groupToolUses.js';
import { collapseReadSearchGroups } from '../utils/collapseReadSearch.js';
import { collapseHookSummaries } from '../utils/collapseHookSummaries.js';
import { collapseBackgroundBashNotifications } from '../utils/collapseBackgroundBashNotifications.js';
import { collapseTeammateShutdowns } from '../utils/collapseTeammateShutdowns.js';
import { renderableSearchText } from '../utils/transcriptSearch.js';

// 子组件
import { MessageRow } from './MessageRow.js';
import { VirtualMessageList } from './VirtualMessageList.js';
import { LogoV2 } from './LogoV2/LogoV2.js';
import { StatusNotices } from './StatusNotices.js';
import { Divider } from './design-system/Divider.js';

// Hooks
import { useTerminalSize } from '../hooks/useTerminalSize.js';
import { useTerminalNotification } from '../ink/useTerminalNotification.js';
import { useShortcutDisplay } from '../keybindings/useShortcutDisplay.js';

// Ink 组件（终端 UI 框架）
import { Box, Text } from '../ink.js';
import type { ScrollBoxHandle } from '../ink/components/ScrollBox.js';
```

#### 5.2.2 上下文交互
```typescript
// 提供的上下文
<MessageActionsSelectedContext.Provider>  // 消息选中状态
<InVirtualListContext.Provider>           // 虚拟列表标识

// 消费的上下文（通过子组件）
ScrollChromeContext  // 粘性提示设置（通过 VirtualMessageList/StickyTracker）
```

### 5.3 父组件交互

#### 5.3.1 REPL.tsx 中的使用
```typescript
// REPL.tsx 中的 Messages 使用示例
<Messages
  messages={messages}
  tools={effectiveTools}
  commands={commands}
  verbose={isVerbose}
  toolJSX={toolJSX}
  toolUseConfirmQueue={toolUseConfirmQueue}
  inProgressToolUseIDs={inProgressToolUseIDs}
  isMessageSelectorVisible={isMessageSelectorVisible}
  conversationId={sessionId}
  screen={screen}
  streamingToolUses={streamingToolUses}
  showAllInTranscript={showAllInTranscript}
  agentDefinitions={agentDefinitions}
  onOpenRateLimitOptions={handleOpenRateLimitOptions}
  hideLogo={hideLogo}
  isLoading={isLoading}
  hidePastThinking={hidePastThinking}
  streamingThinking={streamingThinking}
  streamingText={streamingText}
  isBriefOnly={isBriefOnly}
  unseenDivider={unseenDivider}
  scrollRef={scrollRef}
  trackStickyPrompt={true}
  jumpRef={jumpRef}
  onSearchMatchesChange={setSearchMatches}
  scanElement={scanElement}
  setPositions={setPositions}
  cursor={cursor}
  setCursor={setCursor}
  cursorNavRef={cursorNavRef}
/>
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 性能风险
| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| 大消息列表内存爆炸 | 27k+ 消息时，非虚拟化模式 ~250KB/消息 | 虚拟滚动默认启用；非虚拟化有 200 条上限 |
| 快速滚动卡顿 | PageUp 连按导致大量消息同时挂载 | SLIDE_STEP 限制每帧新增项数；useDeferredValue 时间切片 |
| 搜索索引耗时 | 大会话首次搜索需要遍历所有消息 | warmSearchIndex 预热线程；WeakMap 缓存 |
| 列宽变化重排 | 终端 resize 导致所有消息重新测量 | 高度缓存缩放策略（非清空） |

#### 6.1.2 正确性风险
| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| UUID 锚点失效 | 折叠重组导致锚点消息消失 | computeSliceStart 回退到索引 |
| 幽灵匹配 | 搜索索引与渲染文本不一致 | 工具实现 `extractSearchText`；drift-catcher 测试 |
| 流式消息 key 抖动 | 随机 UUID 导致 React remount | deriveUUID 使用确定性 UUID |
| 粘性提示漂移 | 终端 resize 后粘性提示位置错误 | 基于 Yoga 计算位置的 StickyTracker |

#### 6.1.3 边界情况
- **空消息列表**：Logo 正常显示，无消息区域
- **单条超长消息**：虚拟滚动处理，测量准确高度
- **流式消息中断**：`streamingToolUses` 清理，避免残留
- **消息快速追加**：`keysRef` 增量更新，避免 O(n) 重建

### 6.2 代码复杂度热点

#### 6.2.1 高风险区域
1. **`computeSliceStart` 函数**（行 315-340）
   - UUID 锚点逻辑复杂，涉及多种回退情况
   - 建议：添加更多单元测试覆盖边界情况

2. **`useVirtualScroll` hook**（~721 行）
   - 滚动逻辑复杂，涉及多种优化策略
   - 建议：拆分为更小的子 hook（useHeightCache, useRangeComputation）

3. **`shouldRenderStatically` 函数**（行 779-833）
   - 决定消息是否静态渲染的逻辑复杂
   - 建议：简化条件，添加决策流程图注释

#### 6.2.2 技术债务
- `filterForBriefTool` 和 `dropTextInBriefTurns` 有重复的类型定义
- 多处使用 `as` 类型断言（特别是 `toolUseResult` 相关）
- 条件导入（`feature()` 检查）分散在多处，难以追踪

### 6.3 改进建议

#### 6.3.1 短期改进
1. **添加单元测试**
   - `computeSliceStart` 的锚点逻辑
   - `filterForBriefTool` 的过滤规则
   - `shouldRenderStatically` 的渲染决策

2. **性能监控**
   - 添加 render 时间追踪
   - 监控 `heightCache` 命中率
   - 追踪虚拟滚动范围计算耗时

3. **代码清理**
   - 统一 Brief 模式相关的类型定义
   - 提取重复的 `briefToolNames` 计算逻辑

#### 6.3.2 中期改进
1. **虚拟滚动优化**
   - 考虑使用 `react-window` 或类似库替换自定义实现
   - 实现预估高度自适应（基于历史数据）

2. **搜索优化**
   - Web Worker  offload 搜索索引构建
   - 增量索引更新（仅处理新增消息）

3. **类型安全**
   - 为 `toolUseResult` 添加更精确的类型
   - 减少 `as` 类型断言的使用

#### 6.3.3 长期改进
1. **架构重构**
   - 考虑将消息处理流水线提取为独立的 `MessagePipeline` 类
   - 实现消息处理的插件化（分组、折叠策略可配置）

2. **可观测性**
   - 添加消息处理各阶段的耗时指标
   - 实现消息渲染的性能剖析工具

---

## 7. 附录

### 7.1 配置与环境变量

| 变量 | 影响 |
|------|------|
| `CLAUDE_CODE_DISABLE_VIRTUAL_SCROLL` | 禁用虚拟滚动（调试用） |
| `feature('PROACTIVE')` / `feature('KAIROS')` | 启用 proactive 模式相关功能 |
| `feature('KAIROS_BRIEF')` | 启用 Brief 工具 |
| `feature('TEAMMEM')` | 启用团队内存功能 |
| `feature('HISTORY_SNIP')` | 启用历史片段功能 |
| `feature('CONNECTOR_TEXT')` | 启用连接器文本块 |

### 7.2 关键常量

```typescript
const MAX_MESSAGES_TO_SHOW_IN_TRANSCRIPT_MODE = 30;  // 转录模式默认显示
const MAX_MESSAGES_WITHOUT_VIRTUALIZATION = 200;     // 非虚拟化上限
const MESSAGE_CAP_STEP = 50;                         // 切片步长
const DEFAULT_ESTIMATE = 3;                          // 默认高度估计
const OVERSCAN_ROWS = 80;                            // 缓冲区行数
const SCROLL_QUANTUM = 40;                           // 滚动量化步长
const MAX_MOUNTED_ITEMS = 300;                       // 最大挂载项数
const SLIDE_STEP = 25;                               // 快速滚动步长
```

### 7.3 调试技巧

```typescript
// 启用调试日志
import { logForDebugging } from '../utils/debug.js';

// 关键位置已插入调试日志：
// - VirtualMessageList: 搜索索引、跳转、高亮
// - useVirtualScroll: 范围计算、高度测量
// - Messages: 消息处理流水线
```

---

*文档生成时间: 2026-04-01*
*研究范围: src/components/Messages.tsx 及其直接依赖*
*代码版本: 基于当前工作目录 HEAD*
