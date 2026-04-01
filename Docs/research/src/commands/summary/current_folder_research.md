# 研究文档：src/commands/summary

## 1. 场景与职责

### 1.1 目标对象定位
`src/commands/summary/index.js` 是 Claude Code 命令体系中的一个 **停用占位符（stub）**。它当前仅导出一个最小化的对象：

```js
export default { isEnabled: () => false, isHidden: true, name: 'stub' };
```

该文件在命令总线（`src/commands.ts`）中被注册为 `/summary` 命令的入口，但由于 `isEnabled` 恒为 `false`，它 **对用户不可见、不可调用**。

### 1.2 历史与意图
通过 `git log -p` 追溯，该文件在仓库的 baseline commit `4b9d30f` 中作为全新文件引入，自诞生起就是 stub，没有完整实现历史。然而，代码库中多处残留了 `/summary` 命令的设计意图：

- `src/services/SessionMemory/sessionMemory.ts:385` 明确注释：
  > "Manually trigger session memory extraction, bypassing threshold checks. **Used by the /summary command.**"

- `src/utils/permissions/filesystem.ts:267` 定义了 session memory 的持久化路径：
  > `Path format: {projectDir}/{sessionId}/session-memory/summary.md`

- `src/types/logs.ts:55-59` 定义了 `SummaryMessage` 类型，用于在会话存储中记录摘要。

综上，`/summary` 命令的原始职责是：**允许用户手动触发一次 Session Memory 提取**，将当前对话的关键信息写入 `summary.md`，而不等待自动阈值触发。这与 `/compact`（压缩上下文）是互补功能：
- `/compact`：压缩消息历史，减少 token 消耗。
- `/summary`：仅更新 session memory 文件，不修改消息历史。

### 1.3 在命令体系中的位置
- 被导入到 `src/commands.ts`，加入 `INTERNAL_ONLY_COMMANDS` 数组（仅内部/ant 构建可见）。
- 被硬编码进 `BRIDGE_SAFE_COMMANDS` 集合（允许从 mobile/web bridge 调用）。
- 由于 `isEnabled() => false`，`getCommands()` 在过滤阶段会将其剔除，因此不会出现在 REPL 自动补全、帮助系统或 SkillTool 的技能索引中。

---

## 2. 功能点目的

### 2.1 用户侧目的
为用户提供一种 **按需生成会话摘要** 的手段：
1. 在对话进行到关键节点时，手动固化当前状态到 `summary.md`。
2. 为后续的 `/compact` 或自动 compaction 提供更丰富的 session memory 输入。
3. 在长时间会话中，避免等待自动提取阈值（默认 10k token init + 5k token update）才生成记忆。

### 2.2 系统侧目的
1. **与 Session Memory 子系统联动**：手动触发 `manuallyExtractSessionMemory()`，复用已有的 forked agent 提取管道。
2. **与 Bridge/Mobile 兼容**：被标记为 `BRIDGE_SAFE_COMMANDS`，意味着设计意图上支持从远程客户端（iOS/web）发起摘要请求。
3. **与 Away Summary 区分**：`awaySummary.ts` 是在终端失焦 5 分钟后向用户展示"while you were away"卡片；`/summary` 则是将会话状态持久化到文件。

---

## 3. 具体技术实现

### 3.1 目标文件本身
**文件**：`src/commands/summary/index.js`

```js
export default { isEnabled: () => false, isHidden: true, name: 'stub' };
```

该对象仅包含 `CommandBase` 的三个字段：
- `name: 'stub'` —— 内部标识名（非用户可见名）。
- `isEnabled: () => false` —— 命令开关，恒关闭。
- `isHidden: true` —— 从帮助和自动补全中隐藏。

**缺失的关键字段**：
- `type`：未声明（应为 `'local'`）。
- `description`：未声明。
- `load`：未声明（local 命令必须提供懒加载函数）。
- `supportsNonInteractive`：未声明。

因此，该对象在 TypeScript 类型层面 **不完全满足 `Command` 联合类型**，但在运行时被强制当作 `Command` 使用（通过 `as` 或宽松的导入）。

### 3.2 命令注册与过滤流程

#### 3.2.1 导入与聚合
`src/commands.ts:142`：
```ts
import summary from './commands/summary/index.js'
```

`src/commands.ts:245`：
```ts
export const INTERNAL_ONLY_COMMANDS = [
  // ...
  summary,
  // ...
].filter(Boolean)
```

`src/commands.ts:343-345`：
```ts
...(process.env.USER_TYPE === 'ant' && !process.env.IS_DEMO
  ? INTERNAL_ONLY_COMMANDS
  : []),
```

`src/commands.ts:651-660`：
```ts
export const BRIDGE_SAFE_COMMANDS: Set<Command> = new Set(
  [
    compact,
    clear,
    cost,
    summary, // Summarize conversation
    releaseNotes,
    files,
  ].filter((c): c is Command => c !== null),
)
```

#### 3.2.2 可用性过滤
`src/commands.ts:476-517` 的 `getCommands()` 函数：
```ts
const baseCommands = allCommands.filter(
  _ => meetsAvailabilityRequirement(_) && isCommandEnabled(_),
);
```

其中 `isCommandEnabled()`（定义于 `src/types/command.ts:214-216`）默认返回 `true`，但如果 `isEnabled` 存在则调用它：
```ts
export function isCommandEnabled(cmd: CommandBase): boolean {
  return cmd.isEnabled?.() ?? true
}
```

由于 `summary.isEnabled()` 返回 `false`，它 **永远不会** 出现在 `getCommands()` 返回的列表中。

#### 3.2.3 命令查找与执行
当用户在 REPL 输入 `/summary` 时，流程如下：
1. `src/utils/processUserInput/processSlashCommand.tsx:309` 的 `processSlashCommand()` 解析输入。
2. `src/utils/processUserInput/processSlashCommand.tsx:333` 调用 `hasCommand(commandName, context.options.commands)`。
3. `hasCommand()` 在 `context.options.commands` 中查找。由于 `summary` 已被 `getCommands()` 过滤，**查找失败**。
4. 流程回退到普通用户提示（`shouldQuery: true`），即 `/summary` 会被当作普通文本发送给模型。

### 3.3 原本应调用的核心服务：Session Memory

#### 3.3.1 自动提取管道
**文件**：`src/services/SessionMemory/sessionMemory.ts`

该模块在 `initSessionMemory()` 中注册了一个 `postSamplingHook`（`extractSessionMemory`）。每次主线程 REPL 采样完成后，如果满足阈值条件，就会：
1. 调用 `setupSessionMemoryFile()` 创建/读取 `{projectDir}/{sessionId}/session-memory/summary.md`。
2. 调用 `buildSessionMemoryUpdatePrompt()` 构造提取 prompt。
3. 通过 `runForkedAgent()` 启动隔离子代理，子代理仅被允许使用 `FileEditTool` 编辑该 memory 文件。
4. 提取完成后更新 `lastSummarizedMessageId`。

#### 3.3.2 手动提取接口（为 /summary 预留）
**文件**：`src/services/SessionMemory/sessionMemory.ts:377-453`

```ts
export async function manuallyExtractSessionMemory(
  messages: Message[],
  toolUseContext: ToolUseContext,
): Promise<ManualExtractionResult> {
  // ...
}
```

该函数与自动提取逻辑几乎一致，但 **跳过阈值检查**（`shouldExtractMemory`），直接执行提取。注释明确说明 "Used by the /summary command"。

返回类型：
```ts
export type ManualExtractionResult = {
  success: boolean
  memoryPath?: string
  error?: string
}
```

#### 3.3.3 Session Memory 配置与工具函数
**文件**：`src/services/SessionMemory/sessionMemoryUtils.ts`

关键导出：
- `getSessionMemoryContent()`：读取 `summary.md` 内容。
- `waitForSessionMemoryExtraction()`：等待后台提取完成（15s 超时 / 1min 过期阈值）。
- `getLastSummarizedMessageId()` / `setLastSummarizedMessageId()`：跟踪已摘要的消息边界。
- `DEFAULT_SESSION_MEMORY_CONFIG`：
  - `minimumMessageTokensToInit: 10000`
  - `minimumTokensBetweenUpdate: 5000`
  - `toolCallsBetweenUpdates: 3`

#### 3.3.4 Prompt 与模板
**文件**：`src/services/SessionMemory/prompts.ts`

- `DEFAULT_SESSION_MEMORY_TEMPLATE`：定义了 9 个标准章节（Session Title、Current State、Task specification、Files and Functions、Workflow、Errors & Corrections、Codebase and System Documentation、Learnings、Key results、Worklog）。
- `buildSessionMemoryUpdatePrompt()`：加载自定义 prompt（`~/.claude/session-memory/prompt.md`）或默认 prompt，并注入当前笔记内容和路径变量。
- `truncateSessionMemoryForCompact()`：在 compaction 时截断超长的 section，防止 session memory 占用过多 post-compact token 预算。

### 3.4 相关命令：/compact 如何利用 session memory
**文件**：`src/commands/compact/compact.ts` 和 `src/services/compact/sessionMemoryCompact.ts`

`/compact` 命令的执行流程：
1. 如果没有自定义指令，先调用 `trySessionMemoryCompaction(messages, context.agentId)`。
2. `trySessionMemoryCompaction()`（`sessionMemoryCompact.ts:514`）检查 feature flag `tengu_session_memory` 和 `tengu_sm_compact`。
3. 如果 session memory 文件存在且非空，则基于 `lastSummarizedMessageId` 计算需要保留的消息，生成 `CompactionResult`。
4. 将截断后的 session memory 内容注入到 compact boundary 后的 summary message 中。

这意味着 `/summary` 手动提取的 session memory 会直接提升下一次 `/compact` 的质量。

### 3.5 数据结构

#### 3.5.1 Command 类型（相关部分）
**文件**：`src/types/command.ts`

```ts
export type Command = CommandBase & (PromptCommand | LocalCommand | LocalJSXCommand)

type LocalCommand = {
  type: 'local'
  supportsNonInteractive: boolean
  load: () => Promise<LocalCommandModule>
}

export type LocalCommandModule = {
  call: LocalCommandCall
}

export type LocalCommandCall = (
  args: string,
  context: LocalJSXCommandContext,
) => Promise<LocalCommandResult>

export type LocalCommandResult =
  | { type: 'text'; value: string }
  | { type: 'compact'; compactionResult: CompactionResult; displayText?: string }
  | { type: 'skip' }
```

#### 3.5.2 SummaryMessage 类型
**文件**：`src/types/logs.ts:55-59`

```ts
export type SummaryMessage = {
  type: 'summary'
  leafUuid: UUID
  summary: string
}
```

该类型用于会话日志存储，与 `session-memory/summary.md` 是不同层面的概念（前者是会话存储元数据，后者是用户可读的 markdown 摘要文件）。

---

## 4. 关键代码路径与文件引用

### 4.1 目标目录与文件
| 路径 | 作用 |
|------|------|
| `src/commands/summary/index.js` | **被研究对象**。当前为 stub，导出禁用状态的命令对象。 |

### 4.2 命令注册与路由
| 路径 | 作用 |
|------|------|
| `src/commands.ts:142` | 导入 `summary` 命令。 |
| `src/commands.ts:245` | 将 `summary` 加入 `INTERNAL_ONLY_COMMANDS`。 |
| `src/commands.ts:651-660` | 将 `summary` 加入 `BRIDGE_SAFE_COMMANDS`。 |
| `src/commands.ts:476-517` | `getCommands()` 通过 `isCommandEnabled()` 过滤掉 `summary`。 |
| `src/utils/processUserInput/processSlashCommand.tsx:309` | 处理 slash command 的总入口。 |
| `src/utils/processUserInput/processSlashCommand.tsx:525-777` | `getMessagesForSlashCommand()`，按 `command.type` 分发到 local/prompt/local-jsx 执行逻辑。 |

### 4.3 Session Memory 核心实现
| 路径 | 作用 |
|------|------|
| `src/services/SessionMemory/sessionMemory.ts` | 自动提取 hook 与手动提取函数 `manuallyExtractSessionMemory()`。 |
| `src/services/SessionMemory/sessionMemoryUtils.ts` | 配置、状态管理、文件读取、等待逻辑。 |
| `src/services/SessionMemory/prompts.ts` | 模板加载、prompt 构建、section 截断。 |
| `src/utils/permissions/filesystem.ts:261-271` | `getSessionMemoryDir()` 和 `getSessionMemoryPath()`，返回 `summary.md` 路径。 |

### 4.4 Compaction 与 Summary 的联动
| 路径 | 作用 |
|------|------|
| `src/commands/compact/compact.ts` | `/compact` 命令实现，优先尝试 session memory compaction。 |
| `src/services/compact/sessionMemoryCompact.ts` | `trySessionMemoryCompaction()`，读取 `summary.md` 并生成 compaction 结果。 |
| `src/services/compact/compact.ts` | 传统 compaction 服务（LLM 调用生成摘要）。 |

### 4.5 其他相关摘要功能
| 路径 | 作用 |
|------|------|
| `src/services/awaySummary.ts` | 终端失焦后生成"while you were away"卡片摘要。 |
| `src/hooks/useAwaySummary.ts` | React hook，监听终端焦点状态，触发 away summary。 |
| `src/utils/sessionStorage.ts:1158` | 处理 `SummaryMessage` 类型的持久化写入。 |

---

## 5. 依赖与外部交互

### 5.1 上游依赖（调用方）
1. **命令总线**：`src/commands.ts` 导入并注册 `summary`。
2. **Bridge 安全列表**：`BRIDGE_SAFE_COMMANDS` 静态引用 `summary`。
3. **REPL / processSlashCommand**：理论上用户通过 `/summary` 调用，但由于命令被过滤，实际上不会走到执行分支。

### 5.2 下游依赖（被调用方 / 相关服务）
如果 `/summary` 被启用，它应当调用的服务：
1. **`manuallyExtractSessionMemory()`**（`src/services/SessionMemory/sessionMemory.ts`）
   - 调用 `setupSessionMemoryFile()` 读写文件系统。
   - 调用 `runForkedAgent()` 启动子代理。
   - 依赖 `FileEditTool` 作为唯一允许的工具。
2. **`getSessionMemoryContent()`**（`src/services/SessionMemory/sessionMemoryUtils.ts`）
   - 读取已生成的 `summary.md`。
3. **Analytics**：`logEvent('tengu_session_memory_manual_extraction')`。

### 5.3 外部系统交互
1. **文件系统**：session memory 写入 `~/.claude/projects/{sanitized-cwd}/{sessionId}/session-memory/summary.md`。
2. **LLM API**：`runForkedAgent()` 内部会发起一次模型调用，让子代理根据对话历史更新 markdown 文件。
3. **Feature Flags**：
   - `tengu_session_memory`：控制 session memory 功能总开关。
   - `tengu_sm_compact`：控制是否允许基于 session memory 的 compaction。
   - `AWAY_SUMMARY`（bundle feature）：控制 away summary 功能。
4. **GrowthBook 远程配置**：`tengu_sm_config` 控制提取阈值（`minimumMessageTokensToInit`、`minimumTokensBetweenUpdate`、`toolCallsBetweenUpdates`）。

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 类型安全漏洞
`summary` stub 对象缺少 `type`、`description`、`load` 等 `Command` 联合类型必需的字段，却被强制放入 `BRIDGE_SAFE_COMMANDS: Set<Command>` 和 `INTERNAL_ONLY_COMMANDS: Command[]` 中。虽然 `.filter((c): c is Command => c !== null)` 进行了非空断言，但并未验证字段完整性。如果未来某处代码假设 `BRIDGE_SAFE_COMMANDS` 中的命令都是完整可执行的 `local` 命令，可能在运行时访问 `cmd.load()` 时抛出 `TypeError`。

#### 6.1.2 死代码与注释漂移
`manuallyExtractSessionMemory()` 函数明确标注 "Used by the /summary command"，但实际上没有任何调用方。这种注释与代码实际状态的不一致会导致维护者误解功能可用性。

#### 6.1.3 BRIDGE_SAFE_COMMANDS 的无效成员
由于 `summary` 永远不会出现在 `getCommands()` 返回的列表中，`isBridgeSafeCommand()` 在检查 `BRIDGE_SAFE_COMMANDS.has(cmd)` 时，永远不会对 `summary` 返回 `true`（因为传入的 `cmd` 对象实例与静态导入的 `summary` 不是同一个引用，且 `summary` 本身不会被注册到命令列表）。这使得 `BRIDGE_SAFE_COMMANDS` 中对 `summary` 的声明成为 **无实际效果的文档注释**。

> 注：实际上 `BRIDGE_SAFE_COMMANDS` 存储的是对象引用，而 `isBridgeSafeCommand()` 接收的是从 `getCommands()` 中查找出的命令对象。如果 `summary` 被过滤，则不会有任何命令实例与 `BRIDGE_SAFE_COMMANDS` 中的 `summary` 引用匹配。

#### 6.1.4 用户输入 `/summary` 的意外行为
由于 `hasCommand('summary', commands)` 返回 `false`，用户输入 `/summary` 会被当作普通文本提示发送给模型。模型可能会尝试解释这个输入，而不是执行预期的本地命令，造成用户体验不一致。

### 6.2 边界情况

1. **Session Memory 未启用**：即使 `/summary` 被实现，如果 `tengu_session_memory` feature flag 关闭，`manuallyExtractSessionMemory()` 仍可能尝试执行（该函数内部没有 gate 检查），导致不必要的 forked agent 调用和 API 消耗。实现时应在命令入口层或函数内部增加 gate 检查。

2. **空消息历史**：`manuallyExtractSessionMemory()` 已处理 `messages.length === 0` 的情况，返回 `{ success: false, error: 'No messages to summarize' }`。

3. **并发提取**：如果用户手动触发 `/summary` 时，后台自动提取正在进行中，`manuallyExtractSessionMemory()` 不会等待后台提取完成（与 `trySessionMemoryCompaction` 不同，后者会调用 `waitForSessionMemoryExtraction()`）。这可能导致两个 forked agent 同时编辑 `summary.md`，产生竞态条件。应在手动提取前调用 `waitForSessionMemoryExtraction()`。

4. **非交互式模式**：如果命令被实现为 `local` 类型，需要考虑 `supportsNonInteractive` 字段。在 CI/脚本模式下，Ink UI 不可用，但 session memory 提取是纯后台 forked agent，理论上支持非交互式执行。

### 6.3 改进建议

#### 6.3.1 短期：清理或实现
**选项 A - 彻底移除**：
如果产品决策是永久下线 `/summary` 命令，应：
1. 删除 `src/commands/summary/index.js` 及其目录。
2. 从 `src/commands.ts` 中移除 `summary` 导入和 `INTERNAL_ONLY_COMMANDS`、`BRIDGE_SAFE_COMMANDS` 中的引用。
3. 删除或更新 `manuallyExtractSessionMemory()` 的注释，移除 "Used by the /summary command" 的误导性说明。

**选项 B - 最小实现**：
如果希望恢复该功能，可将 `src/commands/summary/index.js` 替换为标准的 local 命令结构：

```ts
import type { Command } from '../../commands.js'
import { manuallyExtractSessionMemory } from '../../services/SessionMemory/sessionMemory.js'
import type { LocalCommandCall } from '../../types/command.js'

const call: LocalCommandCall = async (args, context) => {
  const result = await manuallyExtractSessionMemory(
    context.messages,
    context,
  )
  if (!result.success) {
    return { type: 'text', value: `Failed to generate summary: ${result.error}` }
  }
  return {
    type: 'text',
    value: `Session summary updated.`,
  }
}

const summary: Command = {
  type: 'local',
  name: 'summary',
  description: 'Manually update the session memory summary',
  supportsNonInteractive: true,
  load: async () => ({ call }),
}

export default summary
```

同时需要：
- 在 `manuallyExtractSessionMemory()` 开头增加 `waitForSessionMemoryExtraction()` 以避免竞态。
- 增加 feature flag gate（`isSessionMemoryGateEnabled()`）以尊重远程配置。

#### 6.3.2 中期：统一命令状态管理
建议建立命令生命周期规范：
- `isEnabled: () => false` 的 stub 不应被加入任何静态安全列表（如 `BRIDGE_SAFE_COMMANDS`）。
- 对于计划下线但保留占位符的命令，应使用显式的 `deprecated` 或 `removed` 标记，而不是通过 `isHidden + isEnabled` 隐式表达。

#### 6.3.3 长期：Session Memory 与 Compact 的 UX 整合
当前用户有两个相关但不同的概念：
- `/compact`：压缩历史，可选自定义指令。
- `/summary`：更新 session memory（如果恢复）。

可以考虑在 `/compact` 成功后自动触发一次 session memory 更新（如果自定义指令为空且 SM-compact 未命中），从而消除用户对 `/summary` 的显式需求。或者，在 `/summary` 的输出中明确告知用户"摘要已更新，可在下次 /compact 时使用"。

---

*文档生成时间：2026-03-31*  
*研究范围：代码、配置、测试及必要实现上下文（不含 README/markdown 文档本身）*
