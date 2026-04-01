# Research: src/utils/processUserInput

## 概述

`src/utils/processUserInput` 目录是 Claude Code 中处理用户输入的核心模块，负责将用户的各种输入（文本、命令、图片等）转换为内部消息格式，并决定是否需要触发 LLM 查询。该模块是用户交互层与核心对话引擎之间的关键桥梁。

---

## 1. 场景与职责

### 1.1 核心场景

该模块处理以下主要用户输入场景：

| 场景 | 描述 | 模式 |
|------|------|------|
| **普通文本提示** | 用户输入的自然语言问题或指令 | `prompt` |
| **Bash 命令** | 以 `!` 开头的 shell 命令执行 | `bash` |
| **斜杠命令** | 以 `/` 开头的内置命令或技能调用 | `prompt` (带 `/` 前缀) |
| **图片粘贴** | 用户粘贴的图片内容 | `prompt` |
| **桥接输入** | 来自远程控制/移动端的输入 | `prompt` (带特殊标记) |
| **任务通知** | 系统生成的任务完成通知 | `task-notification` |

### 1.2 主要职责

1. **输入解析与路由**：识别输入类型（bash、slash command、plain text）并路由到相应处理器
2. **图片处理**：调整大小、压缩和转换粘贴的图片以符合 API 限制
3. **附件提取**：从输入中提取 @提及文件、MCP 资源、Agent 提及等
4. **命令执行**：处理本地命令、forked 子代理命令和 prompt 类型命令
5. **Hook 执行**：在适当时候触发 UserPromptSubmit hooks
6. **消息构建**：创建标准化的消息对象供后续查询使用

---

## 2. 功能点目的

### 2.1 processUserInput.ts

**主入口函数** `processUserInput()`

- **目的**：协调整个输入处理流程
- **关键功能**：
  - 立即显示用户输入（通过 `setUserInputOnProcessing`）
  - 调用 `processUserInputBase()` 执行核心处理
  - 执行 UserPromptSubmit hooks 并处理阻塞性错误
  - 收集 hook 返回的额外上下文

**核心处理函数** `processUserInputBase()`

- **输入规范化**：处理字符串或 ContentBlockParam[] 输入，支持多模态（文本+图片）
- **图片处理流程**：
  - 调整图片大小以符合 API 限制（最大 5MB base64）
  - 收集图片元数据（尺寸、源路径）用于坐标映射
  - 存储图片到磁盘供后续引用
- **Ultraplan 关键词检测**：检测 "ultraplan" 关键词并路由到 `/ultraplan` 命令
- **附件提取**：调用 `getAttachmentMessages()` 提取各种附件
- **路由决策**：根据模式路由到 bash、slash command 或普通文本处理

### 2.2 processBashCommand.tsx

**Bash 命令处理器**

- **目的**：执行以 `!` 开头的 shell 命令
- **Shell 选择逻辑**：
  - 检查 `isPowerShellToolEnabled()` 和 `resolveDefaultShell()`
  - 支持 PowerShell（Windows）和 Bash（Unix/通过 Git Bash）
- **执行流程**：
  1. 创建用户消息包装 bash 输入
  2. 显示 `BashModeProgress` UI 组件
  3. 调用 `BashTool.call()` 或 `PowerShellTool.call()` 执行命令
  4. 使用 `processToolResultBlock()` 格式化输出
  5. 返回包含 stdout/stderr 的结果消息
- **安全考虑**：`dangerouslyDisableSandbox: true` 用于用户发起的命令

### 2.3 processSlashCommand.tsx

**斜杠命令处理器**

- **目的**：处理所有 `/command` 类型的输入
- **命令类型支持**：

| 类型 | 处理方式 | 示例 |
|------|----------|------|
| `local-jsx` | 渲染 React 组件，支持 onDone 回调 | `/config`, `/doctor` |
| `local` | 同步执行，返回文本结果 | `/theme`, `/model` |
| `prompt` | 加载技能内容，触发 LLM 查询 | `/commit`, `/review` |

- **Forked 命令执行** (`executeForkedSlashCommand`)：
  - 用于 `context: 'fork'` 的命令
  - 在子代理中执行，支持后台运行（Kairos 模式）
  - 等待 MCP 服务器就绪（轮询机制）
  - 后台完成时通过队列重新注入结果

- **Prompt 命令执行** (`getMessagesForPromptSlashCommand`)：
  - 加载技能内容（SKILL.md）
  - 注册技能 hooks
  - 记录技能调用历史
  - 提取技能中的附件（@-mentions）
  - 返回带权限和模型覆盖的消息

### 2.4 processTextPrompt.ts

**普通文本提示处理器**

- **目的**：处理非命令类型的用户输入
- **功能**：
  - 生成唯一的 prompt ID 用于追踪
  - 启动交互 span 用于性能监控
  - 记录用户提示事件（分析）
  - 检测负面关键词和继续关键词
  - 支持图片内容块（多模态输入）
  - 返回标准化用户消息

---

## 3. 具体技术实现

### 3.1 关键流程

```
用户输入
    ↓
[processUserInput]
    ↓
[processUserInputBase]
    ├── 图片处理 (maybeResizeAndDownsampleImageBlock)
    ├── Ultraplan 关键词检测
    ├── 附件提取 (getAttachmentMessages)
    └── 路由决策
        ├── mode === 'bash' → [processBashCommand]
        │   ├── Shell 选择 (Bash/PowerShell)
        │   ├── BashTool/PowerShellTool 执行
        │   └── 结果格式化
        ├── startsWith('/') → [processSlashCommand]
        │   ├── 命令查找与验证
        │   ├── local-jsx: 渲染组件
        │   ├── local: 同步执行
        │   └── prompt: 加载技能/forked 执行
        └── 默认 → [processTextPrompt]
            └── 创建标准用户消息
    ↓
[Hook 执行]
    ├── 执行 UserPromptSubmit hooks
    ├── 处理阻塞错误
    └── 收集额外上下文
    ↓
返回消息数组 + shouldQuery 标志
```

### 3.2 关键数据结构

**ProcessUserInputBaseResult**
```typescript
{
  messages: (UserMessage | AssistantMessage | AttachmentMessage | SystemMessage | ProgressMessage)[]
  shouldQuery: boolean        // 是否触发 LLM 查询
  allowedTools?: string[]     // 技能授予的额外工具权限
  model?: string              // 模型覆盖
  effort?: EffortValue        // 努力程度设置
  resultText?: string         // 非交互模式输出
  nextInput?: string          // 下一个输入（用于命令链）
  submitNextInput?: boolean   // 是否自动提交下一个输入
}
```

**ProcessUserInputContext**
```typescript
// 扩展自 ToolUseContext + LocalJSXCommandContext
{
  // 应用状态访问
  getAppState: () => AppState
  setAppState: (updater: (prev: AppState) => AppState) => void
  
  // 工具相关
  options: ToolUseContextOptions
  
  // 消息和提示
  messages: Message[]
  requestPrompt: (request: PromptRequest) => Promise<PromptResponse>
}
```

**QueuedCommand**（队列命令结构）
```typescript
{
  value: string | ContentBlockParam[]
  mode: PromptInputMode
  priority?: QueuePriority
  uuid?: UUID
  pastedContents?: Record<number, PastedContent>
  preExpansionValue?: string        // 用于 ultraplan 检测
  skipSlashCommands?: boolean       // 桥接输入标记
  bridgeOrigin?: boolean            // 桥接安全命令标记
  isMeta?: boolean                  // 系统生成消息标记
  origin?: MessageOrigin            // 消息来源
  workload?: string                 // 工作负载标签
  agentId?: AgentId                 // 目标代理
}
```

### 3.3 图片处理协议

**尺寸限制**（来自 `src/constants/apiLimits.js`）：
- 最大 base64 大小：5MB
- 最大宽度：8192px
- 最大高度：8192px
- 目标原始大小：约 3.75MB

**压缩策略**（`maybeResizeAndDownsampleImageBuffer`）：
1. 检查原始尺寸和大小是否符合要求
2. 尝试 PNG 压缩（保留透明度）
3. 尝试 JPEG 压缩（质量 80/60/40/20）
4. 必要时调整尺寸（保持宽高比）
5. 极端情况：缩小到 1000px 宽 + JPEG 质量 20

**元数据收集**：
- 原始尺寸 vs 显示尺寸
- 缩放因子计算（用于坐标映射）
- 源路径记录

### 3.4 Hook 执行协议

**UserPromptSubmit Hook 流程**：
1. 遍历所有注册的 hooks
2. 执行每个 hook 并收集结果
3. 处理结果类型：
   - `blockingError`: 返回系统错误消息，阻止查询
   - `preventContinuation`: 停止处理但保留原始提示
   - `additionalContexts`: 添加额外上下文附件
   - `message`: 添加 hook 结果消息

**Hook 输出截断**：
- 最大输出长度：10,000 字符
- 超长内容自动截断并添加提示

### 3.5 命令类型处理

**Local-JSX 命令生命周期**：
```typescript
// 1. 加载模块
const mod = await command.load()

// 2. 调用命令，传入 onDone 回调和上下文
const jsx = await mod.call(onDone, context, args)

// 3. 渲染 JSX（如果返回）
setToolJSX({ jsx, shouldHidePromptInput: true, isLocalJSXCommand: true })

// 4. onDone 被调用时解析结果
onDone = (result, options) => {
  // options.display: 'skip' | 'system' | undefined
  // options.shouldQuery: boolean
  // options.nextInput: string
  // options.submitNextInput: boolean
}
```

**Forked 命令生命周期**（Kairos 模式）：
```typescript
// 1. 创建后台 abort controller
const bgAbortController = createAbortController()

// 2. 捕获当前工作负载
const spawnTimeWorkload = getWorkload()

// 3. 等待 MCP 服务器就绪（轮询）
while (Date.now() < deadline) {
  if (!mcp.clients.some(c => c.type === 'pending')) break
  await sleep(MCP_SETTLE_POLL_MS)
}

// 4. 启动后台子代理
void runAgent({ ... }).then(messages => {
  // 5. 完成后重新入队结果
  enqueuePendingNotification({
    value: `<scheduled-task-result>...</scheduled-task-result>`,
    mode: 'prompt',
    isMeta: true,
    skipSlashCommands: true,
    workload: spawnTimeWorkload
  })
})
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `processUserInput.ts` | 主入口和协调 | `processUserInput()`, `ProcessUserInputContext`, `ProcessUserInputBaseResult` |
| `processBashCommand.tsx` | Bash 命令执行 | `processBashCommand()` |
| `processSlashCommand.tsx` | 斜杠命令处理 | `processSlashCommand()`, `processPromptSlashCommand()`, `looksLikeCommand()` |
| `processTextPrompt.ts` | 普通文本处理 | `processTextPrompt()` |

### 4.2 依赖文件

**直接依赖**（被调用）：
- `src/utils/attachments.ts` - `getAttachmentMessages()`, `createAttachmentMessage()`
- `src/utils/messages.ts` - `createUserMessage()`, `createSystemMessage()`, `prepareUserContent()`
- `src/utils/imageResizer.ts` - `maybeResizeAndDownsampleImageBlock()`, `createImageMetadataText()`
- `src/utils/imageStore.ts` - `storeImages()`
- `src/utils/slashCommandParsing.ts` - `parseSlashCommand()`
- `src/utils/ultraplan/keyword.ts` - `hasUltraplanKeyword()`, `replaceUltraplanKeyword()`
- `src/utils/hooks.ts` - `executeUserPromptSubmitHooks()`, `getUserPromptSubmitHookBlockingMessage()`
- `src/utils/handlePromptSubmit.ts` - 调用 `processUserInput()` 的主入口

**被依赖**（调用方）：
- `src/utils/handlePromptSubmit.ts` - `executeUserInput()` 调用 `processUserInput()`
- `src/QueryEngine.ts` - SDK 模式下的查询引擎
- `src/screens/REPL.tsx` - 交互式 REPL 界面
- `src/hooks/useReplBridge.tsx` - 桥接输入处理

### 4.3 关键代码片段

**Ultraplan 关键词路由**（processUserInput.ts:467-493）：
```typescript
if (
  feature('ULTRAPLAN') &&
  mode === 'prompt' &&
  !context.options.isNonInteractiveSession &&
  inputString !== null &&
  !effectiveSkipSlash &&
  !inputString.startsWith('/') &&
  !context.getAppState().ultraplanSessionUrl &&
  !context.getAppState().ultraplanLaunching &&
  hasUltraplanKeyword(preExpansionInput ?? inputString)
) {
  logEvent('tengu_ultraplan_keyword', {})
  const rewritten = replaceUltraplanKeyword(inputString).trim()
  const { processSlashCommand } = await import('./processSlashCommand.js')
  const slashResult = await processSlashCommand(
    `/ultraplan ${rewritten}`,
    precedingInputBlocks,
    imageContentBlocks,
    [],
    context,
    setToolJSX,
    uuid,
    isAlreadyProcessing,
    canUseTool,
  )
  return addImageMetadataMessage(slashResult, imageMetadataTexts)
}
```

**桥接安全命令处理**（processUserInput.ts:428-453）：
```typescript
let effectiveSkipSlash = skipSlashCommands
if (bridgeOrigin && inputString !== null && inputString.startsWith('/')) {
  const parsed = parseSlashCommand(inputString)
  const cmd = parsed
    ? findCommand(parsed.commandName, context.options.commands)
    : undefined
  if (cmd) {
    if (isBridgeSafeCommand(cmd)) {
      effectiveSkipSlash = false
    } else {
      const msg = `/${getCommandName(cmd)} isn't available over Remote Control.`
      return {
        messages: [
          createUserMessage({ content: inputString, uuid }),
          createCommandInputMessage(
            `<local-command-stdout>${msg}</local-command-stdout>`,
          ),
        ],
        shouldQuery: false,
        resultText: msg,
      }
    }
  }
}
```

**图片元数据消息添加**（processUserInput.ts:592-605）：
```typescript
function addImageMetadataMessage(
  result: ProcessUserInputBaseResult,
  imageMetadataTexts: string[],
): ProcessUserInputBaseResult {
  if (imageMetadataTexts.length > 0) {
    result.messages.push(
      createUserMessage({
        content: imageMetadataTexts.map(text => ({ type: 'text', text })),
        isMeta: true,
      }),
    )
  }
  return result
}
```

---

## 5. 依赖与外部交互

### 5.1 模块依赖图

```
processUserInput/
├── processUserInput.ts
│   ├── ← attachments.ts (getAttachmentMessages)
│   ├── ← messages.ts (createUserMessage, prepareUserContent)
│   ├── ← imageResizer.ts (maybeResizeAndDownsampleImageBlock)
│   ├── ← imageStore.ts (storeImages)
│   ├── ← slashCommandParsing.ts (parseSlashCommand)
│   ├── ← ultraplan/keyword.ts (hasUltraplanKeyword)
│   ├── ← hooks.ts (executeUserPromptSubmitHooks)
│   ├── → processBashCommand.tsx (动态导入)
│   └── → processSlashCommand.tsx (动态导入)
│
├── processBashCommand.tsx
│   ├── ← BashTool.ts (BashTool.call)
│   ├── ← PowerShellTool.ts (PowerShellTool.call - 动态 require)
│   ├── ← messages.ts (createUserMessage, createSyntheticUserCaveatMessage)
│   └── ← toolResultStorage.ts (processToolResultBlock)
│
├── processSlashCommand.tsx
│   ├── ← commands.ts (findCommand, getCommand, hasCommand)
│   ├── ← forkedAgent.ts (prepareForkedCommandContext, extractResultText)
│   ├── ← AgentTool/ (runAgent)
│   ├── ← messages.ts (各种消息创建函数)
│   ├── ← compact/compact.ts (buildPostCompactMessages)
│   └── ← hooks/registerSkillHooks.ts (registerSkillHooks)
│
└── processTextPrompt.ts
    ├── ← messages.ts (createUserMessage)
    ├── ← telemetry/events.ts (logOTelEvent)
    └── ← userPromptKeywords.ts (matchesNegativeKeyword, matchesKeepGoingKeyword)
```

### 5.2 外部系统交互

| 系统 | 交互方式 | 用途 |
|------|----------|------|
| **Analytics** | `logEvent()` | 追踪命令使用、错误、功能采用 |
| **Telemetry (OTel)** | `logOTelEvent()` | 用户提示事件、会话追踪 |
| **MCP 服务器** | `context.options.mcpClients` | 等待 MCP 就绪、工具可用性 |
| **Image Processor** | `getImageProcessor()` (sharp) | 图片调整大小和压缩 |
| **Sub-agent Runner** | `runAgent()` | Forked 命令执行 |
| **Hook System** | `executeUserPromptSubmitHooks()` | 用户自定义钩子执行 |
| **Message Queue** | `enqueuePendingNotification()` | 后台任务结果重新入队 |

### 5.3 配置与特性标志

使用的特性标志（`feature()`）：
- `ULTRAPLAN` - 启用 ultraplan 关键词检测和路由
- `KAIROS` - 启用后台 forked 命令执行（助理模式）
- `COORDINATOR_MODE` - 协调器模式下的技能摘要

环境变量依赖：
- `CLAUDE_CODE_COORDINATOR_MODE` - 协调器模式检测
- `CLAUDE_CODE_DISABLE_ATTACHMENTS` - 禁用附件提取
- `CLAUDE_CODE_SIMPLE` - 简化模式（跳过附件）

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 高风险

1. **Hook 阻塞错误处理**
   - 位置：`processUserInput.ts:193-209`
   - 风险：hook 返回的 `blockingError` 会完全擦除原始用户输入，仅显示系统错误消息
   - 缓解：用户可以通过重新输入来重试

2. **图片处理失败**
   - 位置：`imageResizer.ts`
   - 风险：大图片或格式不支持的图片可能导致处理失败，抛出 `ImageResizeError`
   - 缓解：有 fallback 逻辑允许原始图片通过（如果在大小限制内）

3. **MCP 服务器就绪等待**
   - 位置：`processSlashCommand.tsx:141-146`
   - 风险：MCP 服务器在 10 秒内未就绪会导致后台任务使用陈旧的工具列表
   - 缓解：超时后继续执行，只是可能缺少 MCP 工具

#### 中风险

4. **PowerShell 动态加载**
   - 位置：`processBashCommand.tsx:76-80`
   - 风险：使用 `require()` 动态加载 PowerShellTool，可能在某些打包场景下失败
   - 缓解：有 fallback 到 BashTool 的逻辑

5. **Forked 命令错误处理**
   - 位置：`processSlashCommand.tsx:134-174`
   - 风险：后台执行的 `void` 调用中发生的错误可能未被正确处理
   - 缓解：有 `.catch()` 处理错误并记录日志

6. **附件提取超时**
   - 位置：`attachments.ts:766-768`
   - 风险：附件提取有 1 秒超时，可能导致部分附件丢失
   - 缓解：超时后返回已获取的附件，不会阻塞整个流程

### 6.2 边界条件

| 边界条件 | 行为 |
|----------|------|
| 空输入 | `handlePromptSubmit` 中提前返回，不处理 |
| 仅包含空白字符 | 同上 |
| 图片粘贴但无文本 | 创建仅包含图片内容的消息 |
| 超大图片（>5MB base64） | 尝试压缩，失败则抛出错误 |
| 未知斜杠命令 | 如果看起来像文件路径，转为普通文本；否则返回 "Unknown skill" |
| MCP 命令 `(MCP)` | 特殊解析，标记 `isMcp: true` |
| 桥接来源的斜杠命令 | 仅允许 `isBridgeSafeCommand()` 返回 true 的命令 |
| 用户不可调用命令 | 返回提示消息，告知用户只能由 Claude 调用 |

### 6.3 改进建议

#### 架构改进

1. **统一错误处理**
   - 当前：各处理器有自己的错误处理逻辑，不一致
   - 建议：引入统一的错误处理中间件，标准化错误消息格式

2. **图片处理优化**
   - 当前：同步处理所有图片，可能阻塞输入响应
   - 建议：考虑使用 Worker 线程或流式处理大图片

3. **Hook 执行隔离**
   - 当前：hook 执行在主线程，可能阻塞
   - 建议：将 hook 执行移到独立的异步上下文，设置更严格的超时

#### 代码质量

4. **类型安全**
   - 当前：部分 `any` 类型使用（如 `toolUseResult?: unknown`）
   - 建议：强化类型定义，减少 `unknown` 和 `any` 的使用

5. **测试覆盖**
   - 当前：未找到专门的单元测试文件
   - 建议：添加针对各处理器的单元测试，特别是边界条件

6. **文档完善**
   - 当前：部分复杂逻辑缺少详细注释
   - 建议：为关键决策点（如 ultraplan 路由、桥接安全命令）添加更多注释

#### 性能优化

7. **动态导入优化**
   - 当前：`processBashCommand` 和 `processSlashCommand` 使用动态导入
   - 建议：考虑预加载常用路径，减少首次命令执行的延迟

8. **附件提取缓存**
   - 当前：每次输入都重新提取所有附件
   - 建议：对不频繁变化的附件（如 IDE 选择）引入缓存机制

#### 可观测性

9. **性能指标**
   - 当前：有基本的 `queryCheckpoint` 调用
   - 建议：添加更细粒度的性能指标，如图片处理时间、hook 执行时间

10. **错误追踪**
    - 当前：错误通过 `logError` 记录
    - 建议：添加结构化错误报告，包含更多上下文信息

---

## 附录：相关文件清单

### 核心文件
- `src/utils/processUserInput/processUserInput.ts` (605 lines)
- `src/utils/processUserInput/processBashCommand.tsx` (140 lines)
- `src/utils/processUserInput/processSlashCommand.tsx` (922 lines)
- `src/utils/processUserInput/processTextPrompt.ts` (100 lines)

### 直接依赖
- `src/utils/handlePromptSubmit.ts` - 主要调用方
- `src/utils/attachments.ts` - 附件提取
- `src/utils/messages.ts` - 消息创建
- `src/utils/imageResizer.ts` - 图片处理
- `src/utils/slashCommandParsing.ts` - 斜杠命令解析
- `src/utils/ultraplan/keyword.ts` - 关键词检测
- `src/utils/hooks.ts` - Hook 执行
- `src/utils/userPromptKeywords.ts` - 用户提示关键词

### 类型定义
- `src/types/textInputTypes.ts` - QueuedCommand, PromptInputMode
- `src/types/message.ts` - 各种消息类型
- `src/types/command.ts` - Command 类型定义
- `src/types/permissions.ts` - PermissionMode

### 调用方
- `src/utils/handlePromptSubmit.ts` - REPL 输入处理
- `src/QueryEngine.ts` - SDK 查询引擎
- `src/screens/REPL.tsx` - 交互式界面
- `src/hooks/useReplBridge.tsx` - 桥接输入
- `src/utils/hooks/execPromptHook.ts` - Hook 执行器
- `src/utils/hooks/execAgentHook.ts` - Agent Hook 执行器
