# PromptSuggestion 服务研究文档

## 1. 场景与职责

PromptSuggestion 服务是 Claude Code 的**智能提示建议系统**，核心职责是在用户与 AI 助手的对话过程中，预测并展示用户可能想要输入的下一个提示词。该系统通过 fork 一个独立的 agent 来分析对话上下文，生成与用户意图高度匹配的提示建议。

### 1.1 核心使用场景

- **CLI TUI 模式**: 在交互式终端中，当助手完成回复后，在输入框显示幽灵文本(ghost text)形式的提示建议
- **SDK 模式**: 为 SDK 消费者提供 `prompt_suggestion` 消息类型，支持程序化消费
- **推测执行(Speculation)**: 当用户可能接受建议时，提前执行建议内容以节省时间

### 1.2 服务边界

- 仅在有足够对话历史(至少2轮助手回复)后激活
- 在特定条件下被抑制(权限请求、elicitation、plan 模式、速率限制等)
- 对 swarm teammate 禁用(仅 leader 显示建议)
- 非交互式会话(print 模式、piped input、SDK)默认禁用

---

## 2. 功能点目的

### 2.1 提示建议生成 (promptSuggestion.ts)

| 功能点 | 目的 | 触发时机 |
|--------|------|----------|
| `shouldEnablePromptSuggestion()` | 判断是否启用提示建议功能 | 应用启动时初始化 AppState |
| `executePromptSuggestion()` | 主执行入口，协调建议生成流程 | 每轮对话结束后(stop hooks) |
| `tryGenerateSuggestion()` | 尝试生成建议，包含完整的前置检查 | 被 CLI 和 SDK 路径共享调用 |
| `generateSuggestion()` | 实际调用 forked agent 生成建议 | 通过 `runForkedAgent()` |
| `shouldFilterSuggestion()` | 过滤低质量或不合规的建议 | 生成后、展示前 |

### 2.2 推测执行 (speculation.ts)

| 功能点 | 目的 | 触发时机 |
|--------|------|----------|
| `isSpeculationEnabled()` | 判断是否启用推测执行(仅 ant 用户) | 建议生成后 |
| `startSpeculation()` | 启动推测执行，在后台预执行建议 | 建议生成且符合条件时 |
| `acceptSpeculation()` | 用户接受建议，将推测结果注入对话 | 用户按 Tab/Enter 接受建议 |
| `abortSpeculation()` | 中止推测执行(用户开始输入) | 用户输入任意字符时 |
| `handleSpeculationAccept()` | 处理推测接受后的消息注入和状态清理 | `acceptSpeculation()` 的包装 |

### 2.3 React Hook 集成 (usePromptSuggestion.ts)

| 功能点 | 目的 |
|--------|------|
| `usePromptSuggestion()` | 为 PromptInput 组件提供建议状态管理 |
| `markShown()` | 标记建议已展示，用于埋点计时 |
| `markAccepted()` | 标记建议被接受(Tab 键) |
| `logOutcomeAtSubmission()` | 记录建议接受/忽略的结果 |

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 建议生成流程

```
┌─────────────────────────────────────────────────────────────────┐
│  对话结束 → handleStopHooks()                                    │
│    └── executePromptSuggestion(context)                         │
│          └── tryGenerateSuggestion()                            │
│                ├── 前置检查(对话轮数、错误状态、缓存状态)        │
│                ├── getSuggestionSuppressReason() [AppState 检查] │
│                └── generateSuggestion()                         │
│                      └── runForkedAgent()                       │
│                            ├── 复用主循环的 CacheSafeParams     │
│                            ├── 注入 SUGGESTION_PROMPT 系统提示  │
│                            └── 返回建议文本                     │
│                └── shouldFilterSuggestion() [质量过滤]          │
└─────────────────────────────────────────────────────────────────┘
```

#### 3.1.2 推测执行流程

```
┌─────────────────────────────────────────────────────────────────┐
│  建议生成成功 → startSpeculation()                               │
│    ├── 创建 overlay 目录(隔离文件写入)                          │
│    ├── runForkedAgent() 预执行建议                              │
│    │     ├── canUseTool 回调控制工具权限                        │
│    │     │     ├── 写工具(Edit/Write/NotebookEdit) → 检查权限   │
│    │     │     ├── 安全只读工具 → 允许，路径重定向到 overlay    │
│    │     │     ├── Bash → 只读命令允许，其他中止                │
│    │     │     └── 其他工具 → 中止推测                          │
│    │     └── onMessage 回调跟踪消息和工具使用                   │
│    └── 达到边界条件时中止(完成/需要权限/错误)                   │
│                                                                  │
│  用户接受 → acceptSpeculation()                                  │
│    ├── 复制 overlay 文件到主工作区                              │
│    ├── 注入推测的消息到对话历史                                 │
│    └── 计算并记录节省时间                                       │
└─────────────────────────────────────────────────────────────────┘
```

#### 3.1.3 用户交互流程

```
┌─────────────────────────────────────────────────────────────────┐
│  PromptInput 组件                                               │
│    ├── usePromptSuggestion() 订阅建议状态                       │
│    ├── 空输入时显示建议为 placeholder/ghost text                │
│    ├── Tab / RightArrow → markAccepted() + 填充输入            │
│    ├── Enter(空输入) → 自动接受建议作为输入                     │
│    └── 任意输入 → abortPromptSuggestion() + abortSpeculation()  │
│                                                                  │
│  提交时 → logOutcomeAtSubmission()                              │
│    ├── 记录接受方式(Tab/Enter)                                  │
│    ├── 记录响应时间                                             │
│    └── 记录相似度(用户输入 vs 建议)                             │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 关键数据结构

#### 3.2.1 AppState 中的建议状态

```typescript
// src/state/AppStateStore.ts
promptSuggestion: {
  text: string | null           // 建议文本
  promptId: 'user_intent' | 'stated_intent' | null
  shownAt: number               // 首次展示时间戳(用于计时)
  acceptedAt: number            // 接受时间戳
  generationRequestId: string | null  // 关联的 API 请求 ID
}

speculation: SpeculationState    // 推测执行状态
speculationSessionTimeSavedMs: number  // 本会话累计节省时间
```

#### 3.2.2 SpeculationState 类型

```typescript
// src/state/AppStateStore.ts
type SpeculationState =
  | { status: 'idle' }
  | {
      status: 'active'
      id: string                    // 推测会话 ID
      abort: () => void             // 中止回调
      startTime: number
      messagesRef: { current: Message[] }      // 可变消息引用
      writtenPathsRef: { current: Set<string> } // 已写入文件路径
      boundary: CompletionBoundary | null       // 完成边界
      suggestionLength: number
      toolUseCount: number
      isPipelined: boolean          // 是否是流水线推测
      contextRef: { current: REPLHookContext }
      pipelinedSuggestion?: {       // 流水线生成的下一个建议
        text: string
        promptId: 'user_intent' | 'stated_intent'
        generationRequestId: string | null
      } | null
    }
```

#### 3.2.3 CompletionBoundary 类型

```typescript
// src/state/AppStateStore.ts
type CompletionBoundary =
  | { type: 'complete'; completedAt: number; outputTokens: number }
  | { type: 'bash'; command: string; completedAt: number }
  | { type: 'edit'; toolName: string; filePath: string; completedAt: number }
  | { type: 'denied_tool'; toolName: string; detail: string; completedAt: number }
```

### 3.3 系统提示词 (SUGGESTION_PROMPT)

```typescript
// src/services/PromptSuggestion/promptSuggestion.ts:258-287
const SUGGESTION_PROMPT = `[SUGGESTION MODE: Suggest what the user might naturally type next into Claude Code.]

FIRST: Look at the user's recent messages and original request.

Your job is to predict what THEY would type - not what you think they should do.

THE TEST: Would they think "I was just about to type that"?

EXAMPLES:
User asked "fix the bug and run tests", bug is fixed → "run the tests"
After code written → "try it out"
Claude offers options → suggest the one the user would likely pick, based on conversation
Claude asks to continue → "yes" or "go ahead"
Task complete, obvious follow-up → "commit this" or "push it"
After error or misunderstanding → silence (let them assess/correct)

Be specific: "run the tests" beats "continue".

NEVER SUGGEST:
- Evaluative ("looks good", "thanks")
- Questions ("what about...?")
- Claude-voice ("Let me...", "I'll...", "Here's...")
- New ideas they didn't ask about
- Multiple sentences

Stay silent if the next step isn't obvious from what they said.

Format: 2-12 words, match the user's style. Or nothing.

Reply with ONLY the suggestion, no quotes or explanation.`
```

### 3.4 建议过滤规则

```typescript
// src/services/PromptSuggestion/promptSuggestion.ts:354-456
const filters: Array<[string, () => boolean]> = [
  ['done', () => lower === 'done'],
  ['meta_text', () => /* 元文本如 "nothing found" */],
  ['meta_wrapped', () => /* 括号包裹的元文本 */],
  ['error_message', () => /* API 错误信息 */],
  ['prefixed_label', () => /^\w+:\s/.test(suggestion)],  // 带前缀如 "User:"
  ['too_few_words', () => wordCount < 2 && !allowedSingleWord],
  ['too_many_words', () => wordCount > 12],
  ['too_long', () => suggestion.length >= 100],
  ['multiple_sentences', () => /[.!?]\s+[A-Z]/.test(suggestion)],
  ['has_formatting', () => /[\n*]|\*\*/.test(suggestion)],
  ['evaluative', () => /* 评价性词汇 */],
  ['claude_voice', () => /* Claude 口吻如 "Let me" */],
]
```

### 3.5 缓存优化策略

PromptSuggestion 服务高度依赖 **Prompt Cache** 机制来降低延迟和成本：

1. **CacheSafeParams**: 通过 `createCacheSafeParams()` 从主循环上下文提取缓存关键参数
   - `systemPrompt`: 系统提示
   - `userContext`: 用户上下文
   - `systemContext`: 系统上下文  
   - `toolUseContext`: 工具使用上下文(含 tools、model、thinkingConfig)
   - `forkContextMessages`: 对话历史

2. **缓存键敏感参数**: 以下参数必须保持与主循环一致，否则会导致缓存未命中
   - 不要覆盖 `tools`、`thinking` 设置
   - 不要设置 `maxOutputTokens`(会改变 `budget_tokens`)
   - 参考 PR #18143: 设置 `effort:'low'` 导致缓存命中率从 92.7% 降至 61%

3. **安全覆盖参数**:
   - `abortController`: 客户端控制，不发送到 API
   - `skipTranscript`: 客户端行为
   - `skipCacheWrite`: 控制 `cache_control` 标记
   - `canUseTool`: 客户端权限检查

---

## 4. 关键代码路径与文件引用

### 4.1 核心实现文件

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `src/services/PromptSuggestion/promptSuggestion.ts` | 建议生成主逻辑 | `executePromptSuggestion`, `tryGenerateSuggestion`, `generateSuggestion`, `shouldFilterSuggestion` |
| `src/services/PromptSuggestion/speculation.ts` | 推测执行实现 | `startSpeculation`, `acceptSpeculation`, `abortSpeculation`, `handleSpeculationAccept` |
| `src/hooks/usePromptSuggestion.ts` | React Hook 封装 | `usePromptSuggestion` |

### 4.2 调用方文件

| 文件 | 调用点 | 用途 |
|------|--------|------|
| `src/query/stopHooks.ts:139` | `executePromptSuggestion(stopHookContext)` | 主循环 stop hooks 触发建议生成 |
| `src/cli/print.ts:2300` | `tryGenerateSuggestion(..., 'sdk')` | SDK 模式推送建议 |
| `src/components/PromptInput/PromptInput.tsx:866` | `abortPromptSuggestion()` | 用户输入时中止 |
| `src/components/PromptInput/PromptInput.tsx:867` | `abortSpeculation(setAppState)` | 用户输入时中止推测 |
| `src/hooks/useTypeahead.tsx:1297-1320` | 读取 `promptSuggestion` 状态 | Tab/RightArrow 接受建议 |
| `src/tasks/LocalShellTask/LocalShellTask.tsx:4` | `abortSpeculation` import | 任务启动时中止推测 |
| `src/tasks/LocalAgentTask/LocalAgentTask.tsx:3` | `abortSpeculation` import | Agent 任务启动时中止推测 |

### 4.3 状态定义文件

| 文件 | 定义内容 |
|------|----------|
| `src/state/AppStateStore.ts:385-391` | `promptSuggestion` 状态类型 |
| `src/state/AppStateStore.ts:58-78` | `SpeculationState` 类型 |
| `src/state/AppStateStore.ts:41-51` | `CompletionBoundary` 类型 |
| `src/state/AppStateStore.ts:52-56` | `SpeculationResult` 类型 |
| `src/utils/settings/types.ts:728-734` | `promptSuggestionEnabled` 设置项 |

### 4.4 SDK Schema 定义

| 文件 | 定义内容 |
|------|----------|
| `src/entrypoints/sdk/coreSchemas.ts:1795-1805` | `SDKPromptSuggestionMessageSchema` |
| `src/entrypoints/sdk/controlSchemas.ts:69` | `promptSuggestions` 控制参数 |

---

## 5. 依赖与外部交互

### 5.1 上游依赖 (被调用)

| 模块 | 用途 |
|------|------|
| `src/utils/forkedAgent.ts` | `runForkedAgent()` - 执行 fork 的 agent 查询 |
| `src/utils/forkedAgent.ts` | `createCacheSafeParams()` - 创建缓存安全参数 |
| `src/utils/forkedAgent.ts` | `saveCacheSafeParams()` / `getLastCacheSafeParams()` - 参数传递 |
| `src/utils/messages.ts` | `createUserMessage()`, `getLastAssistantMessage()` |
| `src/services/analytics/index.ts` | `logEvent()` - 埋点上报 |
| `src/services/analytics/growthbook.ts` | `getFeatureValue_CACHED_MAY_BE_STALE()` - 功能开关 |
| `src/utils/permissions/filesystem.ts` | `getClaudeTempDir()` - 获取临时目录 |

### 5.2 下游调用方

| 模块 | 用途 |
|------|------|
| `src/query/stopHooks.ts` | 主循环集成 |
| `src/cli/print.ts` | SDK 模式集成 |
| `src/components/PromptInput/PromptInput.tsx` | UI 集成 |
| `src/hooks/useTypeahead.tsx` | 键盘交互集成 |
| `src/hooks/usePromptSuggestion.ts` | React 状态管理 |
| `src/screens/REPL.tsx` | 推测接受处理 |

### 5.3 配置项

| 配置 | 位置 | 说明 |
|------|------|------|
| `CLAUDE_CODE_ENABLE_PROMPT_SUGGESTION` | 环境变量 | 强制启用/禁用建议功能 |
| `promptSuggestionEnabled` | settings.json | 用户设置，默认 true |
| `tengu_chomp_inflection` | GrowthBook | 功能开关 |
| `speculationEnabled` | global config | 推测执行开关(仅 ant) |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 缓存失效风险
- **风险**: 修改 forked agent 的参数可能导致 prompt cache 命中率骤降
- **案例**: PR #18143 尝试设置 `effort:'low'` 导致缓存命中率从 92.7% 降至 61%，成本增加 45 倍
- **缓解**: 严格遵循 `CacheSafeParams` 注释，不覆盖敏感参数

#### 6.1.2 推测执行边界条件
- **文件写入隔离**: 推测执行使用 overlay 文件系统隔离写入，但路径逃逸或符号链接可能导致意外写入
- **权限检查**: 推测执行中的工具权限检查与主循环不完全一致，可能导致行为差异
- **Bash 命令**: 只读 Bash 命令检测依赖 `checkReadOnlyConstraints()`，可能存在误判

#### 6.1.3 竞态条件
- **建议生成 vs 用户输入**: 用户快速输入时可能与新建议生成竞态
- **推测接受 vs 新消息**: 用户接受建议时，新消息到达可能导致状态不一致

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| 对话轮数 < 2 | 不生成建议(需要足够上下文) |
| 最后一条助手消息是错误 | 抑制建议生成 |
| 父请求缓存未命中(tokens > 10k) | 抑制建议生成(避免重复成本) |
| 待处理权限请求 | 抑制建议生成 |
| Plan 模式 | 抑制建议生成 |
| Swarm Teammate | 抑制建议生成(仅 leader 显示) |
| 用户输入非空 | 隐藏建议但不立即清除状态 |
| 推测执行中用户输入 | 中止推测，清除状态 |

### 6.3 改进建议

#### 6.3.1 可观测性增强
- 当前埋点主要关注接受率，建议增加：
  - 建议生成延迟分布(P50/P99)
  - 缓存命中率监控
  - 推测执行边界类型分布(complete/bash/edit/denied_tool)
  - 推测执行实际节省时间 vs 预估时间

#### 6.3.2 推测执行优化
- **流水线推测**: 当前已实现 `generatePipelinedSuggestion()`，但仅在 speculation 完成后触发，可考虑在推测执行进行时并行生成
- **部分接受**: 当前推测执行是原子性的，可考虑支持部分接受(如只接受前 N 个工具调用)

#### 6.3.3 建议质量提升
- **A/B 测试框架**: 当前 `PromptVariant` 只有 `'user_intent'`，可扩展为多版本提示词测试
- **用户反馈循环**: 当前仅记录接受/忽略，可增加显式反馈机制(如 👍/👎)

#### 6.3.4 架构改进
- **服务化拆分**: 当前建议生成与主循环紧耦合，可考虑拆分为独立服务
- **模型选择**: 当前使用与主循环相同模型，可考虑使用轻量级模型降低成本

### 6.4 测试建议

当前代码库中未发现针对 PromptSuggestion 的单元测试。建议增加：

1. **建议过滤规则测试**: 验证各种边界输入的过滤行为
2. **推测执行状态机测试**: 验证 idle/active 状态转换
3. **缓存参数一致性测试**: 验证 `CacheSafeParams` 不包含敏感字段
4. **集成测试**: 验证端到端建议生成流程

---

## 附录: 关键代码片段

### A.1 建议生成入口

```typescript
// src/query/stopHooks.ts:136-140
if (!isBareMode()) {
  // Inline env check for dead code elimination in external builds
  if (!isEnvDefinedFalsy(process.env.CLAUDE_CODE_ENABLE_PROMPT_SUGGESTION)) {
    void executePromptSuggestion(stopHookContext)
  }
}
```

### A.2 推测执行工具权限控制

```typescript
// src/services/PromptSuggestion/speculation.ts:461-632
canUseTool: async (tool, input) => {
  const isWriteTool = WRITE_TOOLS.has(tool.name)
  const isSafeReadOnlyTool = SAFE_READ_ONLY_TOOLS.has(tool.name)
  
  // 写工具权限检查
  if (isWriteTool) {
    const canAutoAcceptEdits = /* 权限模式检查 */
    if (!canAutoAcceptEdits) {
      // 中止推测，记录边界
      abortController.abort()
      return denySpeculation('Speculation paused: file edit requires permission', ...)
    }
  }
  
  // 路径重写到 overlay
  if (isWriteTool || isSafeReadOnlyTool) {
    // Copy-on-write 逻辑
  }
  
  // Bash 命令检查
  if (tool.name === 'Bash') {
    // 只读检查
  }
}
```

### A.3 AppState 初始化

```typescript
// src/state/AppStateStore.ts:540
promptSuggestionEnabled: shouldEnablePromptSuggestion()

// src/state/AppStateStore.ts:551-557
promptSuggestion: {
  text: null,
  promptId: null,
  shownAt: 0,
  acceptedAt: 0,
  generationRequestId: null,
}
```
