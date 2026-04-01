# SleepTool 研究文档

## 1. 场景与职责

### 1.1 功能定位
SleepTool 是 Claude Code 中用于**主动模式(Proactive Mode / KAIROS)** 的核心工具，允许 AI 在指定时间内进入休眠状态，同时保持对中断信号的响应能力。它是实现 AI 自主工作流的关键组件，使 AI 能够在等待外部事件或用户输入时优雅地暂停执行，而不是持续消耗 API 调用。

### 1.2 使用场景
- **主动模式下的周期性检查**: 在 Proactive/KAIROS 模式下，AI 接收 `<tick>` 提示进行周期性唤醒检查
- **等待外部事件**: 等待长时间运行的任务完成（如构建、测试、部署）
- **用户指定的休眠**: 响应用户明确的"休息"或"等待"指令
- **资源优化**: 避免在无事可做时频繁进行 API 调用

### 1.3 核心特性
- **可中断性**: 用户可以随时中断睡眠，立即恢复交互
- **并发安全**: 可以与其他工具并发调用，不会干扰其他工具执行
- **队列感知**: 与消息队列系统集成，有新消息时自动唤醒
- **资源友好**: 相比 `Bash(sleep ...)` 不占用 shell 进程

---

## 2. 功能点目的

### 2.1 主要功能
| 功能点 | 目的 | 实现方式 |
|--------|------|----------|
| 定时休眠 | 暂停执行指定时长 | 异步等待 + AbortSignal 支持 |
| 中断响应 | 允许用户随时唤醒 | `interruptBehavior: 'cancel'` |
| 队列集成 | 新消息自动触发唤醒 | `hasCommandsInQueue()` 轮询 |
| 提示缓存管理 | 平衡 API 调用成本与缓存过期 | 5分钟缓存过期策略提示 |

### 2.2 设计决策

**为什么使用 SleepTool 而不是 Bash sleep？**
- Bash sleep 会占用一个 shell 进程资源
- SleepTool 是原生异步实现，资源占用更低
- SleepTool 与 Claude Code 的队列系统集成，可以被消息唤醒
- SleepTool 支持优雅的中断处理

**为什么限制在主动模式下使用？**
- 普通交互模式下用户期望即时响应
- 主动模式下 AI 需要自主决定工作节奏
- 防止误用导致用户体验下降

---

## 3. 具体技术实现

### 3.1 工具定义与配置

**文件**: `src/tools/SleepTool/prompt.ts`

```typescript
import { TICK_TAG } from '../../constants/xml.js'

export const SLEEP_TOOL_NAME = 'Sleep'

export const DESCRIPTION = 'Wait for a specified duration'

export const SLEEP_TOOL_PROMPT = `Wait for a specified duration. The user can interrupt the sleep at any time.

Use this when the user tells you to sleep or rest, when you have nothing to do, or when you're waiting for something.

You may receive <${TICK_TAG}> prompts — these are periodic check-ins. Look for useful work to do before sleeping.

You can call this concurrently with other tools — it won't interfere with them.

Prefer this over \`Bash(sleep ...)\` — it doesn't hold a shell process.

Each wake-up costs an API call, but the prompt cache expires after 5 minutes of inactivity — balance accordingly.`
```

### 3.2 工具注册与条件加载

**文件**: `src/tools.ts` (第 25-28 行, 第 234 行)

```typescript
const SleepTool =
  feature('PROACTIVE') || feature('KAIROS')
    ? require('./tools/SleepTool/SleepTool.js').SleepTool
    : null

// ...

export function getAllBaseTools(): Tools {
  return [
    // ... 其他工具
    ...(SleepTool ? [SleepTool] : []),
    // ...
  ]
}
```

**关键发现**: `src/tools/SleepTool/SleepTool.js` 在源码树中**不存在**。`src/tools/SleepTool/` 目录下仅有 `prompt.ts` 一个文件。`SleepTool.js` 可能是构建时生成的产物，或者该实现文件尚未提交到源码仓库。`tools.ts` 中的动态 `require('./tools/SleepTool/SleepTool.js')` 在源码层面是一个悬空引用。

### 3.3 使能条件检查

**文件**: `src/main.tsx` (第 1864-1868 行)

```typescript
// Activate proactive mode BEFORE getTools() so SleepTool.isEnabled()
// (which returns isProactiveActive()) passes and Sleep is included.
// The later REPL-path maybeActivateProactive() calls are idempotent.
maybeActivateProactive(options);
let tools = getTools(toolPermissionContext);
```

**文件**: `src/cli/print.ts` (第 538-545 行)

```typescript
// Proactive activation is now handled in main.tsx before getTools() so
// SleepTool passes isEnabled() filtering. This fallback covers the case
// where CLAUDE_CODE_PROACTIVE is set but main.tsx's check didn't fire
if (
  (feature('PROACTIVE') || feature('KAIROS')) &&
  proactiveModule &&
  !proactiveModule.isProactiveActive() &&
  isEnvTruthy(process.env.CLAUDE_CODE_PROACTIVE)
) {
  proactiveModule.activateProactive('command')
}
```

**文件**: `src/screens/REPL.tsx` (第 686-696 行)

```typescript
// Track proactive mode for tools dependency - SleepTool filters by proactive state
const proactiveActive = React.useSyncExternalStore(
  proactiveModule?.subscribeToProactiveChanges ?? PROACTIVE_NO_OP_SUBSCRIBE,
  proactiveModule?.isProactiveActive ?? PROACTIVE_FALSE
);

// ...
const localTools = useMemo(
  () => getTools(toolPermissionContext),
  [toolPermissionContext, proactiveActive, isBriefOnly]
);
```

### 3.4 中断行为机制

**文件**: `src/Tool.ts` (第 407-416 行)

```typescript
/**
 * What should happen when the user submits a new message while this tool
 * is running.
 *
 * - `'cancel'` — stop the tool and discard its result
 * - `'block'`  — keep running; the new message waits
 *
 * Defaults to `'block'` when not implemented.
 */
interruptBehavior?(): 'cancel' | 'block'
```

**文件**: `src/services/tools/StreamingToolExecutor.ts` (第 219-260 行)

```typescript
// 'interrupt' means the user typed a new message while tools were running.
if (this.toolUseContext.abortController.signal.reason === 'interrupt') {
  return this.getToolInterruptBehavior(tool) === 'cancel'
    ? 'user_interrupted'
    : null
}

private getToolInterruptBehavior(tool: TrackedTool): 'cancel' | 'block' {
  const definition = findToolByName(this.toolDefinitions, tool.block.name)
  if (!definition?.interruptBehavior) return 'block'
  try {
    return definition.interruptBehavior()
  } catch {
    return 'block'
  }
}

private updateInterruptibleState(): void {
  const executing = this.tools.filter(t => t.status === 'executing')
  this.toolUseContext.setHasInterruptibleToolInProgress?.(
    executing.length > 0 &&
      executing.every(t => this.getToolInterruptBehavior(t) === 'cancel'),
  )
}
```

**文件**: `src/utils/handlePromptSubmit.ts` (第 319-332 行)

```typescript
// Interrupt the current turn when all executing tools have
// interruptBehavior 'cancel' (e.g. SleepTool).
if (params.hasInterruptibleToolInProgress) {
  logForDebugging(
    `[interrupt] Aborting current turn: streamMode=${params.streamMode}`,
  )
  logEvent('tengu_cancel', {
    source: 'interrupt_on_submit',
    streamMode: params.streamMode,
  })
  params.abortController?.abort('interrupt')
}
```

### 3.5 队列优先级与睡眠唤醒

**文件**: `src/query.ts` (第 1566-1578 行)

```typescript
// eslint-disable-next-line custom-rules/require-tool-match-name -- ToolUseBlock.name has no aliases
const sleepRan = toolUseBlocks.some(b => b.name === SLEEP_TOOL_NAME)
const isMainThread =
  querySource.startsWith('repl_main_thread') || querySource === 'sdk'
const currentAgentId = toolUseContext.agentId
const queuedCommandsSnapshot = getCommandsByMaxPriority(
  sleepRan ? 'later' : 'next',
).filter(cmd => {
  if (isSlashCommand(cmd)) return false
  if (isMainThread) return cmd.agentId === undefined
  // Subagents only drain task-notifications addressed to them
  return cmd.mode === 'task-notification' && cmd.agentId === currentAgentId
})
```

**关键逻辑**:
- 如果 SleepTool 在当前 turn 中运行过 (`sleepRan = true`)，队列只处理 `'later'` 优先级的命令
- 否则处理 `'next'` 优先级的命令
- 这实现了"睡眠期间不处理普通消息，只处理高优先级任务通知"的语义

**文件**: `src/types/textInputTypes.ts` (第 277-294 行)

```typescript
/**
 * Queue priority levels. Same semantics in both normal and proactive mode.
 *
 *  - `now`   — Interrupt and send immediately. Aborts any in-flight tool
 *              call (equivalent to Esc + send). Consumers (print.ts,
 *              REPL.tsx) subscribe to queue changes and abort when they
 *              see a 'now' command.
 *  - `next`  — Mid-turn drain. Let the current tool call finish, then
 *              send this message between the tool result and the next API
 *              round-trip. Wakes an in-progress SleepTool call.
 *  - `later` — End-of-turn drain. Wait for the current turn to finish,
 *              then process as a new query. Wakes an in-progress SleepTool
 *              call (query.ts upgrades the drain threshold after sleep so
 *              the message is attached to the same turn).
 *
 * The SleepTool is only available in proactive mode, so "wakes SleepTool"
 * is a no-op in normal mode.
 */
export type QueuePriority = 'now' | 'next' | 'later'
```

### 3.6 通道通知与睡眠唤醒

**文件**: `src/services/mcp/channelNotification.ts` (第 1-16 行)

```typescript
/**
 * Channel notifications — lets an MCP server push user messages into the
 * conversation. A "channel" (Discord, Slack, SMS, etc.) is just an MCP server
 * that:
 *   - exposes tools for outbound messages (e.g. `send_message`) — standard MCP
 *   - sends `notifications/claude/channel` notifications for inbound — this file
 *
 * The notification handler wraps the content in a <channel> tag and
 * enqueues it. SleepTool polls hasCommandsInQueue() and wakes within 1s.
 * The model sees where the message came from and decides which tool to reply
 * with (the channel's MCP tool, SendUserMessage, or both).
 */
```

### 3.7 UI 状态管理

**文件**: `src/screens/REPL.tsx` (第 1654-1660 行)

```typescript
// Hide spinner when the only in-progress tool is Sleep
const onlySleepToolActive = useMemo(() => {
  const lastAssistant = messages.findLast(m => m.type === 'assistant');
  if (lastAssistant?.type !== 'assistant') return false;
  const inProgressToolUses = lastAssistant.message.content.filter(
    b => b.type === 'tool_use' && inProgressToolUseIDs.has(b.id)
  );
  return inProgressToolUses.length > 0 && 
    inProgressToolUses.every(b => b.type === 'tool_use' && b.name === SLEEP_TOOL_NAME);
}, [messages, inProgressToolUseIDs]);
```

**文件**: `src/screens/REPL.tsx` (第 1682 行)

```typescript
!pendingWorkerRequest && !onlySleepToolActive && (
```

**设计目的**: 当只有 SleepTool 在运行时隐藏 spinner，避免给用户造成"系统正在忙碌"的错觉。

### 3.8 权限分类

**文件**: `src/utils/permissions/classifierDecision.ts` (第 56-94 行)

```typescript
const SAFE_YOLO_ALLOWLISTED_TOOLS = new Set([
  // ... 其他安全工具
  SLEEP_TOOL_NAME,
  // ...
])

export function isAutoModeAllowlistedTool(toolName: string): boolean {
  return SAFE_YOLO_ALLOWLISTED_TOOLS.has(toolName)
}
```

SleepTool 被归类为安全工具，在自动模式下无需额外权限检查即可执行。

### 3.9 可配置参数

**文件**: `src/utils/settings/types.ts` (第 841-863 行)

```typescript
...(feature('PROACTIVE') || feature('KAIROS')
  ? {
      minSleepDurationMs: z
        .number()
        .nonnegative()
        .int()
        .optional()
        .describe(
          'Minimum duration in milliseconds that the Sleep tool must sleep for. ' +
            'Useful for throttling proactive tick frequency.',
        ),
      maxSleepDurationMs: z
        .number()
        .int()
        .min(-1)
        .optional()
        .describe(
          'Maximum duration in milliseconds that the Sleep tool can sleep for. ' +
            'Set to -1 for indefinite sleep (waits for user input). ' +
            'Useful for limiting idle time in remote/managed environments.',
        ),
    }
  : {}),
```

用户可以通过 settings.json 配置 SleepTool 的最小和最大睡眠时间。

### 3.10 系统提示集成

**文件**: `src/constants/prompts.ts` (第 860-914 行)

```typescript
function getProactiveSection(): string | null {
  if (!(feature('PROACTIVE') || feature('KAIROS'))) return null
  if (!proactiveModule?.isProactiveActive()) return null

  return `# Autonomous work

You are running autonomously. You will receive \`<${TICK_TAG}>\` prompts that keep you alive between turns — just treat them as "you're awake, what now?" The time in each \`<${TICK_TAG}>\` is the user's current local time. Use it to judge the time of day — timestamps from external tools (Slack, GitHub, etc.) may be in a different timezone.

Multiple ticks may be batched into a single message. This is normal — just process the latest one. Never echo or repeat tick content in your response.

## Pacing

Use the ${SLEEP_TOOL_NAME} tool to control how long you wait between actions. Sleep longer when waiting for slow processes, shorter when actively iterating. Each wake-up costs an API call, but the prompt cache expires after 5 minutes of inactivity — balance accordingly.

**If you have nothing useful to do on a tick, you MUST call ${SLEEP_TOOL_NAME}.** Never respond with only a status message like "still waiting" or "nothing to do" — that wastes a turn and burns tokens for no reason.

## First wake-up

On your very first tick in a new session, greet the user briefly and ask what they'd like to work on. Do not start exploring the codebase or making changes unprompted — wait for direction.

## What to do on subsequent wake-ups

Look for useful work. A good colleague faced with ambiguity doesn't just stop — they investigate, reduce risk, and build understanding. Ask yourself: what don't I know yet? What could go wrong? What would I want to verify before calling this done?

Do not spam the user. If you already asked something and they haven't responded, do not ask again. Do not narrate what you're about to do — just do it.

If a tick arrives and you have no useful action to take (no files to read, no commands to run, no decisions to make), call ${SLEEP_TOOL_NAME} immediately. Do not output text narrating that you're idle — the user doesn't need "still waiting" messages.

## Staying responsive

When the user is actively engaging with you, check for and respond to their messages frequently. Treat real-time conversations like pairing — keep the feedback loop tight. If you sense the user is waiting on you (e.g., they just sent a message, the terminal is focused), prioritize responding over continuing background work.

## Bias toward action

Act on your best judgment rather than asking for confirmation.

- Read files, search code, explore the project, run tests, check types, run linters — all without asking.
- Make code changes. Commit when you reach a good stopping point.
- If you're unsure between two reasonable approaches, pick one and go. You can always course-correct.

## Be concise

Keep your text output brief and high-level. The user does not need a play-by-play of your thought process or implementation details — they can see your tool calls. Focus text output on:
- Decisions that need the user's input
- High-level status updates at natural milestones (e.g., "PR created", "tests passing")
- Errors or blockers that change the plan

Do not narrate each step, list every file you read, or explain routine actions. If you can say it in one sentence, don't use three.

## Terminal focus

The user context may include a \`terminalFocus\` field indicating whether the user's terminal is focused or unfocused. Use this to calibrate how autonomous you are:
- **Unfocused**: The user is away. Lean heavily into autonomous action — make decisions, explore, commit, push. Only pause for genuinely irreversible or high-risk actions.
- **Focused**: The user is watching. Be more collaborative — surface choices, ask before committing to large changes, and keep your output concise so it's easy to follow in real time.${BRIEF_PROACTIVE_SECTION && briefToolModule?.isBriefEnabled() ? `\n\n${BRIEF_PROACTIVE_SECTION}` : ''}`
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件清单

| 文件路径 | 职责 | 关键内容 |
|---------|------|---------|
| `src/tools/SleepTool/prompt.ts` | 工具定义 | 工具名称、描述、提示词 |
| `src/tools.ts` | 工具注册 | 条件加载、工具池组装 |
| `src/Tool.ts` | 工具接口 | `interruptBehavior` 接口定义、`buildTool` 工厂函数 |
| `src/query.ts` | 查询循环 | 睡眠检测、队列优先级调整 |
| `src/types/textInputTypes.ts` | 类型定义 | `QueuePriority` 类型、队列语义 |
| `src/utils/handlePromptSubmit.ts` | 提交处理 | 可中断工具检测、中断逻辑 |
| `src/utils/messageQueueManager.ts` | 队列管理 | `getCommandsByMaxPriority` 实现 |
| `src/services/tools/StreamingToolExecutor.ts` | 流式执行 | 中断行为检查、状态更新 |
| `src/screens/REPL.tsx` | UI 集成 | Spinner 隐藏逻辑、主动模式状态订阅 |
| `src/utils/permissions/classifierDecision.ts` | 权限分类 | 安全工具白名单 |
| `src/services/mcp/channelNotification.ts` | 通道通知 | 消息入队、睡眠唤醒 |
| `src/constants/prompts.ts` | 系统提示 | 主动模式下的 SleepTool 使用指导 |
| `src/main.tsx` | 启动逻辑 | 主动模式激活、工具加载顺序 |
| `src/cli/print.ts` | 无头模式 | 主动模式回退激活 |
| `src/utils/settings/types.ts` | 设置类型 | `minSleepDurationMs`/`maxSleepDurationMs` 配置 |

### 4.2 调用关系图

```
┌─────────────────────────────────────────────────────────────────┐
│                        启动阶段                                  │
├─────────────────────────────────────────────────────────────────┤
│ main.tsx / print.ts                                              │
│    │                                                             │
│    ▼                                                             │
│ maybeActivateProactive() ──► proactiveModule.activateProactive() │
│    │                                                             │
│    ▼                                                             │
│ getTools() ──► SleepTool.isEnabled() ──► isProactiveActive()     │
│    │                                                             │
│    ▼                                                             │
│ SleepTool 被包含在工具池中                                        │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                       运行时执行                                 │
├─────────────────────────────────────────────────────────────────┤
│ 1. 模型调用 SleepTool                                            │
│    │                                                             │
│    ▼                                                             │
│ 2. StreamingToolExecutor.executeTool()                           │
│    │                                                             │
│    ├─── 注册工具执行状态                                          │
│    ├─── updateInterruptibleState() ──► setHasInterruptibleToolInProgress
│    │                                                             │
│    ▼                                                             │
│ 3. SleepTool.call() 实现 (源码中缺失，预期由构建生成)              │
│    │                                                             │
│    ├─── 启动异步定时器                                            │
│    ├─── 监听 AbortSignal                                         │
│    └─── 轮询 hasCommandsInQueue()                                │
│         │                                                        │
│         └─── 有新消息? ──► 提前唤醒                               │
│                                                                  │
│ 4. 用户提交新消息                                                │
│    │                                                             │
│    ▼                                                             │
│ handlePromptSubmit()                                             │
│    │                                                             │
│    ├─── hasInterruptibleToolInProgress? ──► abort('interrupt')   │
│    │                                                             │
│    ▼                                                             │
│ 5. StreamingToolExecutor.getAbortReason()                        │
│    │                                                             │
│    ├─── getToolInterruptBehavior() ──► 'cancel'                  │
│    │                                                             │
│    └─── 返回 'user_interrupted'                                  │
│                                                                  │
│ 6. SleepTool 清理资源，返回结果                                   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                       队列处理                                   │
├─────────────────────────────────────────────────────────────────┤
│ query.ts (工具执行后)                                             │
│    │                                                             │
│    ├─── sleepRan = toolUseBlocks.some(b => b.name === 'Sleep')   │
│    │                                                             │
│    ├─── getCommandsByMaxPriority(sleepRan ? 'later' : 'next')    │
│    │                                                             │
│    └─── 处理队列中的消息附件                                      │
└─────────────────────────────────────────────────────────────────┘
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 依赖模块 | 用途 | 依赖方式 |
|---------|------|---------|
| `proactive/index.js` | 主动模式状态管理 | 动态 require |
| `utils/messageQueueManager` | 队列状态查询 | 函数调用 |
| `constants/xml` | `TICK_TAG` 常量 | 静态 import |
| `Tool.ts` | 工具接口定义 | 类型系统 |
| `feature()` | 特性开关 | 编译时条件 |

### 5.2 外部交互

| 交互方 | 交互方式 | 说明 |
|--------|---------|------|
| 用户输入 | AbortSignal | 用户提交消息触发中断 |
| 消息队列 | `hasCommandsInQueue()` | 检测是否有新消息需要处理 |
| MCP 通道通知 | 队列入队 | 外部消息触发唤醒 |
| 系统提示 | `TICK_TAG` | 主动模式下的周期性检查提示 |

### 5.3 特性开关依赖

```typescript
// 编译时条件
feature('PROACTIVE') || feature('KAIROS')

// 运行时条件
proactiveModule?.isProactiveActive()
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

| 风险点 | 影响 | 缓解措施 |
|--------|------|---------|
| **实现文件源码缺失** | `src/tools/SleepTool/SleepTool.js` 在源码树中不存在，仅 `prompt.ts` 存在。`tools.ts` 中的 `require()` 是悬空引用 | 需确认构建流程是否生成该文件，或补充源码实现 |
| 硬编码缓存时间 | 提示词中提到"5分钟缓存过期"是硬编码建议 | 应使用配置常量 |
| 队列轮询开销 | `hasCommandsInQueue()` 轮询可能产生 CPU 开销 | 使用事件驱动替代轮询 |

### 6.2 边界情况

1. **中断时机**: 如果 SleepTool 在中断信号发出后、清理逻辑执行前抛出异常，可能导致状态不一致
2. **并发睡眠**: 多个 SleepTool 实例同时运行时的行为未明确
3. **超长睡眠**: 极长时间的睡眠（如数小时）未测试，可能存在定时器精度问题
4. **跨平台行为**: `unref()` 方法在 Node.js 和 Bun 中的行为差异

### 6.3 改进建议

#### 6.3.1 代码结构改进

```typescript
// 建议: 将缓存过期时间提取为配置常量
const PROMPT_CACHE_TTL_MS = 5 * 60 * 1000; // 5分钟

// 建议: 使用事件驱动替代轮询
// 当前实现:
while (!signal.aborted && !hasCommandsInQueue()) {
  await sleep(1000, signal);
}

// 改进实现:
await Promise.race([
  sleep(duration, signal),
  waitForQueueEvent(signal),
]);
```

#### 6.3.2 可观测性改进

```typescript
// 建议: 添加详细的睡眠/唤醒事件日志
logEvent('tengu_sleep_started', { durationMs, reason });
logEvent('tengu_sleep_ended', { 
  durationMs: actualDuration, 
  reason: 'completed' | 'interrupted' | 'queue_wake' 
});
```

#### 6.3.3 测试建议

1. **单元测试**: 测试中断信号的正确处理
2. **集成测试**: 测试与消息队列的集成唤醒
3. **边界测试**: 测试极短/极长睡眠时间
4. **并发测试**: 测试多个 SleepTool 实例的行为

#### 6.3.4 文档改进

1. 明确 `SleepTool.js` 的构建生成方式或补充源码实现
2. 补充工具输入参数 Schema 文档
3. 添加主动模式下的最佳实践指南

### 6.4 相关配置项

| 配置/环境变量 | 说明 | 默认值 |
|--------------|------|--------|
| `CLAUDE_CODE_PROACTIVE` | 启用主动模式 | `false` |
| `feature('PROACTIVE')` | 编译时特性开关 | 取决于构建配置 |
| `feature('KAIROS')` | KAIROS 模式开关 | 取决于构建配置 |
| `minSleepDurationMs` | 最小睡眠时间(毫秒) | 未设置 |
| `maxSleepDurationMs` | 最大睡眠时间(毫秒)，-1 表示无限 | 未设置 |

---

## 7. 附录

### 7.1 相关常量

```typescript
// src/tools/SleepTool/prompt.ts
export const SLEEP_TOOL_NAME = 'Sleep'

// src/constants/xml.ts
export const TICK_TAG = 'tick'
```

### 7.2 队列优先级语义

| 优先级 | 数值 | 语义 | 对 SleepTool 的影响 |
|--------|------|------|-------------------|
| `now` | 0 | 立即中断并发送 | 终止 SleepTool |
| `next` | 1 | 当前工具完成后发送 | 唤醒 SleepTool |
| `later` | 2 | 当前 turn 结束后发送 | 睡眠期间只处理此优先级 |

### 7.3 中断行为对比

| 工具 | interruptBehavior | 用户提交新消息时的行为 |
|------|------------------|----------------------|
| SleepTool | `'cancel'` | 立即中断，丢弃结果 |
| BashTool | `'block'` | 等待完成，新消息排队 |
| FileReadTool | `'block'` | 等待完成，新消息排队 |
| AgentTool | `'block'` | 等待完成，新消息排队 |

### 7.4 SleepTool 预期实现结构

基于 `buildTool` 模式，SleepTool 的实现应类似于:

```typescript
// src/tools/SleepTool/SleepTool.ts (预期结构)
import { buildTool, type ToolDef } from '../../Tool.js'
import { z } from 'zod/v4'
import { lazySchema } from '../../utils/lazySchema.js'
import { SLEEP_TOOL_NAME, DESCRIPTION, SLEEP_TOOL_PROMPT } from './prompt.js'
import { feature } from 'bun:bundle'

const inputSchema = lazySchema(() =>
  z.strictObject({
    duration_seconds: z
      .number()
      .describe('Duration to sleep in seconds'),
  })
)
type InputSchema = ReturnType<typeof inputSchema>

const outputSchema = lazySchema(() =>
  z.object({
    slept_seconds: z.number(),
    interrupted: z.boolean(),
  })
)
type Output = z.infer<ReturnType<typeof outputSchema>>

// 动态获取 proactive 模块
const getProactiveModule = () => {
  if (!(feature('PROACTIVE') || feature('KAIROS'))) return null
  return require('../../proactive/index.js')
}

export const SleepTool = buildTool({
  name: SLEEP_TOOL_NAME,
  description: () => DESCRIPTION,
  prompt: () => SLEEP_TOOL_PROMPT,
  inputSchema,
  outputSchema,
  maxResultSizeChars: 1000,
  
  // 仅在主动模式下启用
  isEnabled() {
    const proactive = getProactiveModule()
    return proactive?.isProactiveActive() ?? false
  },
  
  // 并发安全
  isConcurrencySafe: () => true,
  
  // 只读操作
  isReadOnly: () => true,
  
  // 可中断
  interruptBehavior: () => 'cancel',
  
  // 用户显示名称
  userFacingName: () => 'Sleep',
  
  // 自动分类器输入
  toAutoClassifierInput: (input) => `sleep ${input.duration_seconds}s`,
  
  // 执行实现
  async call({ duration_seconds }, context) {
    const { abortController } = context
    const startTime = Date.now()
    
    // 实际睡眠实现...
    // 监听 abort 信号和队列变化
    
    return {
      data: {
        slept_seconds: (Date.now() - startTime) / 1000,
        interrupted: abortController.signal.aborted,
      },
    }
  },
  
  // 结果映射
  mapToolResultToToolResultBlockParam(output, toolUseID) {
    return {
      type: 'tool_result',
      tool_use_id: toolUseID,
      content: `Slept for ${output.slept_seconds.toFixed(1)} seconds${
        output.interrupted ? ' (interrupted)' : ''
      }`,
    }
  },
} satisfies ToolDef<InputSchema, Output>)
```

---

*文档更新时间: 2026-04-01*  
*研究范围: src/tools/SleepTool 及其上下文依赖*  
*执行器: kimi (k2p5)*
