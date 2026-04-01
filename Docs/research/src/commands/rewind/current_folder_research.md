# 研究文档：src/commands/rewind

> 研究范围：代码、脚本、配置、测试及必要实现上下文。不包含 README / docs / Docs / markdown 等文档内容。
> 研究时间：2026-03-31

---

## 1. 场景与职责

`src/commands/rewind` 是 Claude Code 的内置本地命令（`type: 'local'`），别名 `checkpoint`。它的唯一职责是：**在交互式 REPL 会话中打开“消息选择器（Message Selector）”UI，让用户能够将代码和/或对话回退到之前的某个用户消息节点。**

该命令本身不直接执行任何恢复逻辑；它仅作为**触发器**，将控制权交给 REPL 层渲染的 `MessageSelector` 组件。因此：
- 它只在交互式 TUI 中有意义（`supportsNonInteractive: false`）。
- 在非交互式环境（如 SDK、print 模式、子代理）中，`context.openMessageSelector` 通常为 `undefined`，命令调用后无实际效果。
- 命令返回 `{ type: 'skip' }`，表示不追加任何新消息到对话流。

---

## 2. 功能点目的

rewind 命令支撑的核心用户价值是**“时间旅行”**：

1. **对话回退（Conversation Rewind）**
   - 将 `messages` 数组截断到选定消息之前，丢弃后续所有对话内容。
   - 自动把被恢复消息的文本重新填入输入框（支持普通 prompt、bash 输入、slash 命令）。
   - 恢复该消息附带的粘贴图片。
   - 重置 `conversationId`、microcompact 状态、context collapse 状态，并恢复当时的 `permissionMode`。

2. **代码回退（Code Rewind）**
   - 依赖 File History（文件检查点）子系统，将工作区中被追踪的文件恢复到选定消息时刻的磁盘状态。
   - 支持新建文件的删除、已有文件的覆盖恢复、权限保留。

3. **部分总结（Partial Compact / Summarize）**
   - 提供 `summarize from here` 和 `summarize up to here`（后者为 ant-only）选项。
   - 调用 `partialCompactConversation` 将某段历史替换为紧凑摘要，而不是简单丢弃。

4. **零确认快速恢复（Lossless Auto-Restore）**
   - 当用户按 Esc 中断请求后，如果后续没有产生任何有意义的助手回复或文件变更，系统会自动直接恢复到最后一条用户消息，跳过 MessageSelector 确认步骤。

---

## 3. 具体技术实现

### 3.1 命令入口（极简代理模式）

**文件**：`src/commands/rewind/index.ts` / `src/commands/rewind/rewind.ts`

```ts
// index.ts
const rewind = {
  description: `Restore the code and/or conversation to a previous point`,
  name: 'rewind',
  aliases: ['checkpoint'],
  type: 'local',
  supportsNonInteractive: false,
  load: () => import('./rewind.js'),
} satisfies Command

// rewind.ts
export async function call(_args: string, context: ToolUseContext): Promise<LocalCommandResult> {
  if (context.openMessageSelector) {
    context.openMessageSelector()
  }
  return { type: 'skip' }
}
```

- `openMessageSelector` 是 `ToolUseContext` 上的一个可选回调（`src/Tool.ts:237`）。
- 在 REPL 中由 `REPL.tsx:2465` 提供实现：`() => setIsMessageSelectorVisible(true)`。
- 在子代理/非交互式环境中（如 `src/utils/forkedAgent.ts:442`）该字段为 `undefined`。

### 3.2 MessageSelector 组件

**文件**：`src/components/MessageSelector.tsx`（~831 行）

该组件是 rewind 的**实际执行面**。核心状态机：

1. **列表态**：展示所有可选的用户消息（`selectableUserMessagesFilter` 过滤），最多可见 7 条。每条消息旁显示文件变更摘要（若 File History 启用）。
2. **确认态**：选中某条消息后，进入二次确认，提供以下选项：
   - `both`：恢复代码 + 对话
   - `conversation`：仅恢复对话
   - `code`：仅恢复代码
   - `summarize` / `summarize_up_to`：部分总结
   - `nevermind`：取消

**关键过滤逻辑**（`selectableUserMessagesFilter`）：
- 只保留 `type === 'user'` 的消息。
- 排除工具结果消息、合成消息（synthetic）、meta 消息、仅可见于转录的消息。
- 排除包含本地命令输出、bash 输出、任务通知、tick、队友消息等特殊标签的消息。

**Diff Stats 计算**：
- 列表态使用 `computeDiffStatsBetweenMessages`，扫描两消息之间的 `FileEditTool` / `FileWriteTool` 结果，统计变更文件数、插入行数、删除行数。
- 确认态使用 `fileHistoryGetDiffStats`，基于实际备份快照计算真实磁盘差异。

### 3.3 对话恢复流程

**文件**：`src/screens/REPL.tsx`（~3700 行附近）

```ts
const rewindConversationTo = useCallback((message: UserMessage) => {
  const prev = messagesRef.current
  const messageIndex = prev.lastIndexOf(message)
  if (messageIndex === -1) return
  setMessages(prev.slice(0, messageIndex))
  setConversationId(randomUUID())
  resetMicrocompactState()
  if (feature('CONTEXT_COLLAPSE')) {
    require('../services/contextCollapse/index.js').resetContextCollapse()
  }
  setAppState(prev => ({
    ...prev,
    toolPermissionContext: message.permissionMode
      ? { ...prev.toolPermissionContext, mode: message.permissionMode }
      : prev.toolPermissionContext,
    promptSuggestion: { text: null, promptId: null, shownAt: 0, acceptedAt: 0, generationRequestId: null }
  }))
}, [setMessages, setAppState])
```

**输入框回填**（`restoreMessageSync`）：
- 调用 `textForResubmit(msg)`（`src/utils/messages.ts:2873`）提取消息文本。
- 若消息包含 `<bash-input>` 标签，恢复为 bash 模式；若包含 `<command-name>` 标签，恢复为 prompt 模式并填充命令文本；否则恢复为普通 prompt 文本。
- 若消息包含图片块，重建 `pastedContents` 状态。

**异步包装**（`handleRestoreMessage`）：
- 使用 `setImmediate` 延迟执行 `restoreMessageSync`，确保 UI 先渲染完中断提示，避免残留动画帧。

### 3.4 代码恢复流程（File History）

**文件**：`src/utils/fileHistory.ts`（~1100 行）

#### 3.4.1 启用条件

```ts
export function fileHistoryEnabled(): boolean {
  if (getIsNonInteractiveSession()) {
    return fileHistoryEnabledSdk() // 需要 CLAUDE_CODE_ENABLE_SDK_FILE_CHECKPOINTING
  }
  return (
    getGlobalConfig().fileCheckpointingEnabled !== false &&
    !isEnvTruthy(process.env.CLAUDE_CODE_DISABLE_FILE_CHECKPOINTING)
  )
}
```

#### 3.4.2 快照数据结构

```ts
export type FileHistoryState = {
  snapshots: FileHistorySnapshot[]
  trackedFiles: Set<string>
  snapshotSequence: number
}

export type FileHistorySnapshot = {
  messageId: UUID
  trackedFileBackups: Record<string, FileHistoryBackup>
  timestamp: Date
}

export type FileHistoryBackup = {
  backupFileName: string | null  // null 表示文件在该快照时刻不存在
  version: number
  backupTime: Date
}
```

- 最大保留 100 个快照（`MAX_SNAPSHOTS = 100`）。
- 备份文件存储路径：`{CLAUDE_CONFIG_HOME}/file-history/{sessionId}/{sha256(filePath)[:16]}@v{version}`。

#### 3.4.3 快照生命周期

1. **追踪编辑前状态**（`fileHistoryTrackEdit`）
   - 在 `FileEditTool` / `FileWriteTool` 实际修改文件**之前**调用。
   - 若该文件在当前最新快照中尚无备份，则异步创建 `v1` 备份（通过 `copyFile` 保留原内容）。

2. **创建快照**（`fileHistoryMakeSnapshot`）
   - 每轮用户消息提交后调用（由 REPL 或 query 层触发）。
   - 遍历所有 `trackedFiles`，通过 `stat` + `checkOriginFileChanged` 判断是否需要创建新版本备份。
   - 若文件自上次备份后未变更，则复用旧备份引用。
   - 新快照追加到 `snapshots` 数组，溢出时丢弃最旧快照。

3. **回退快照**（`fileHistoryRewind`）
   - 根据 `messageId` 找到对应快照。
   - 遍历 `trackedFiles`，对每个文件：
     - 若快照中备份为 `null` 且文件当前存在 → `unlink` 删除。
     - 若快照中备份存在且与当前磁盘内容不同 → `copyFile` 从备份恢复，并 `chmod` 恢复权限。
   - 返回实际发生变更的文件列表。

#### 3.4.4 持久化与恢复

- `recordFileHistorySnapshot`（`src/utils/sessionStorage.ts:1476`）将每个快照写入会话 JSONL（`type: 'file-history-snapshot'`）。
- `--resume` 时，`copyFileHistoryForResume`（`src/utils/fileHistory.ts:922`）通过硬链接（`link`）将旧会话的备份文件迁移到当前会话目录，避免复制大文件。

### 3.5 零确认快速恢复（Esc 中断后的自动恢复）

**文件**：`src/screens/REPL.tsx:3769`

```ts
edit: async msg => {
  const rawIdx = findRawIndex(msg.uuid)
  const raw = rawIdx >= 0 ? messages[rawIdx] : undefined
  if (!raw || !selectableUserMessagesFilter(raw)) return
  const noFileChanges = !(await fileHistoryHasAnyChanges(fileHistory, raw.uuid))
  const onlySynthetic = messagesAfterAreOnlySynthetic(messages, rawIdx)
  if (noFileChanges && onlySynthetic) {
    onCancel()
    void handleRestoreMessage(raw)
  } else {
    setMessageSelectorPreselect(raw)
    setIsMessageSelectorVisible(true)
  }
}
```

- 这是 Message Actions（`MESSAGE_ACTIONS` feature）中的“编辑消息”功能，与 rewind 共享同一套恢复逻辑。
- 当后续消息全是合成消息（中断、取消、进度等）且没有文件变更时，直接恢复，不弹确认框。

### 3.6 键绑定

**文件**：`src/keybindings/defaultBindings.ts`（246-266 行）、`src/keybindings/schema.ts`

`MessageSelector` 上下文专属键位：
- `↑/k/ctrl+p`：`messageSelector:up`
- `↓/j/ctrl+n`：`messageSelector:down`
- `ctrl+↑/shift+↑/meta+↑/shift+k`：`messageSelector:top`
- `ctrl+↓/shift+↓/meta+↓/shift+j`：`messageSelector:bottom`
- `Enter`：`messageSelector:select`
- `Esc`：在确认态返回列表态，在列表态关闭选择器（通过 `confirm:no`）

---

## 4. 关键代码路径与文件引用

### 4.1 命令定义与入口

| 文件 | 职责 |
|------|------|
| `src/commands/rewind/index.ts` | 命令元数据注册（`name: 'rewind'`, `aliases: ['checkpoint']`） |
| `src/commands/rewind/rewind.ts` | 命令执行体，调用 `context.openMessageSelector()` |
| `src/commands.ts` | 全局命令列表导入（`import rewind from './commands/rewind/index.js'`） |
| `src/types/command.ts` | `LocalCommandResult` 类型定义（含 `{ type: 'skip' }`） |

### 4.2 REPL 集成

| 文件 | 职责 |
|------|------|
| `src/screens/REPL.tsx` | 提供 `openMessageSelector` 回调、管理 `isMessageSelectorVisible` 状态、实现 `rewindConversationTo` / `restoreMessageSync` / `handleRestoreMessage`、渲染 `MessageSelector` |
| `src/Tool.ts` | `ToolUseContext` 类型，声明 `openMessageSelector?: () => void` |

### 4.3 UI 组件

| 文件 | 职责 |
|------|------|
| `src/components/MessageSelector.tsx` | 消息选择器 UI、确认选项渲染、diff stats 展示、键绑定消费 |
| `src/components/CustomSelect/select.js` | `Select` 组件，被 MessageSelector 用于选项列表 |

### 4.4 File History 子系统

| 文件 | 职责 |
|------|------|
| `src/utils/fileHistory.ts` | 快照创建、备份管理、代码回退、diff stats 计算、resume 迁移 |
| `src/utils/sessionStorage.ts` | 将 `file-history-snapshot` 条目持久化到会话 JSONL |
| `src/types/logs.ts` | `FileHistorySnapshotMessage` 等日志类型定义 |

### 4.5 消息工具

| 文件 | 职责 |
|------|------|
| `src/utils/messages.ts` | `textForResubmit`、`selectableUserMessagesFilter`、`messagesAfterAreOnlySynthetic`、`createUserMessage` 等 |

### 4.6 键绑定配置

| 文件 | 职责 |
|------|------|
| `src/keybindings/defaultBindings.ts` | `MessageSelector` 上下文默认键位 |
| `src/keybindings/schema.ts` | `KEYBINDING_CONTEXTS` / `KEYBINDING_ACTIONS` 枚举，含 `MessageSelector` 相关定义 |

---

## 5. 依赖与外部交互

### 5.1 上游调用方

- **用户输入**：用户在 REPL 输入 `/rewind` 或 `/checkpoint`。
- **模型调用**：模型通过 `REPLTool` 或本地命令解析器触发 `rewind` 命令。
- **键绑定/快捷操作**：`ctrl+o` 打开 transcript 后，Message Actions 中的 `edit` 操作可间接触发同一恢复逻辑。
- **自动恢复**：用户按 `Esc` 中断流式响应后，若满足无损条件，REPL 自动调用 `handleRestoreMessage`。

### 5.2 下游被调用方

- **`MessageSelector` 组件**：由 `REPL.tsx` 条件渲染。
- **`fileHistoryRewind`**：由 `MessageSelector` 的 `onRestoreCode` 回调调用。
- **`partialCompactConversation`**：由 `MessageSelector` 的 `onSummarize` 回调调用（`src/screens/REPL.tsx:4943`）。
- **`onCancel`（REPL）**：作为 `onPreRestore` 传入 `MessageSelector`，在确认恢复前取消当前正在进行的请求。

### 5.3 环境变量与配置

| 名称 | 作用 |
|------|------|
| `CLAUDE_CODE_DISABLE_FILE_CHECKPOINTING` | 强制禁用 File History |
| `CLAUDE_CODE_ENABLE_SDK_FILE_CHECKPOINTING` | 在 SDK/非交互式模式下启用 File History |
| `getGlobalConfig().fileCheckpointingEnabled` | 用户全局配置开关（默认 `true`） |

### 5.4 文件系统交互

- **备份目录**：`~/.claude/file-history/{sessionId}/`（或 `getClaudeConfigHomeDir()` 下的等价路径）。
- **会话日志**：`~/.claude/projects/{sanitizedCwd}/{sessionId}.jsonl`，其中包含 `file-history-snapshot` 条目。
- **恢复操作**：使用 `fs/promises` 的 `copyFile`、`unlink`、`chmod`、`mkdir`。

### 5.5 分析/遥测

File History 和 Message Selector 均埋有 analytics 事件：
- `tengu_message_selector_opened`
- `tengu_message_selector_selected`
- `tengu_message_selector_restore_option_selected`
- `tengu_message_selector_cancelled`
- `tengu_conversation_rewind`
- `tengu_file_history_track_edit_success` / `_failed`
- `tengu_file_history_snapshot_success` / `_failed`
- `tengu_file_history_rewind_success` / `_failed`
- `tengu_file_history_backup_file_created` / `_failed`

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

1. **非交互式环境无效果**
   - `rewind.ts` 在 `openMessageSelector === undefined` 时静默无操作。若模型在子代理或非交互式会话中调用 `/rewind`，用户不会收到任何反馈，可能导致“命令已执行但无事发生”的困惑。

2. **File History 备份竞争条件**
   - `fileHistoryTrackEdit` 和 `fileHistoryMakeSnapshot` 都通过 `updateFileHistoryState` 读取/写入状态，但异步 IO（`copyFile`、`stat`）发生在 updater 回调之外。虽然代码通过二次检查（re-check tracked）缓解了大部分竞争，但在高并发工具调用场景下仍可能存在边缘竞争。

3. **备份文件空间占用**
   - 备份使用完整文件复制（`copyFile`），对大文件（如二进制、日志）会无差别备份。目前无文件大小上限或排除模式，可能导致磁盘空间快速膨胀。

4. **快照上限硬截断**
   - `MAX_SNAPSHOTS = 100`，超出后直接 `slice(-MAX_SNAPSHOTS)`。对于超长会话，用户无法回退到 100 轮之前的消息，且该行为无用户提示。

5. **恢复后 context collapse 状态丢失**
   - `rewindConversationTo` 会调用 `resetContextCollapse()`，丢弃所有已归档的上下文折叠提交。这在技术上是安全的（避免引用已截断消息的 UUID），但意味着回退后之前的压缩历史完全不可见。

6. **手动编辑和 bash 修改不可恢复**
   - `MessageSelector` UI 中明确提示：`Rewinding does not affect files edited manually or via bash.` 这是设计上的限制，但用户可能忽略该警告。

### 6.2 边界行为

- **空消息处理**：MessageSelector 列表中会显示 `(empty message)`、`((empty message))` 等占位文本，但空消息本身是可选择的。
- **当前提示作为虚拟选项**：列表末尾始终追加一个 `uuid = currentUUID` 的虚拟空消息，代表“当前输入框状态”，允许用户回退到最新一轮之前。
- **图片恢复**：仅恢复通过粘贴进入输入框的图片（`imagePasteIds`），不恢复通过其他方式（如 MCP 资源）引入的附件。
- **权限模式恢复**：仅当消息的 `permissionMode` 字段存在且与当前模式不同时才恢复。该字段由 `createUserMessage` 支持，但并非所有消息都会记录。

### 6.3 改进建议

1. **非交互式调用时返回明确错误**
   - 在 `rewind.ts` 中，当 `openMessageSelector` 不可用时，返回 `{ type: 'text', value: 'Rewind is only available in interactive mode.' }` 而非静默 skip，提升可观测性。

2. **增加 File History 排除配置**
   - 允许用户或项目级配置排除特定路径模式（如 `*.log`、`node_modules/`），减少不必要的备份开销。

3. **快照上限可配置或提示**
   - 将 `MAX_SNAPSHOTS` 暴露为配置项，或在接近上限时通过 UI/通知提示用户“较早的检查点已失效”。

4. **统一测试覆盖**
   - 当前未找到针对 `rewind` 命令、`MessageSelector` 组件或 `fileHistoryRewind` 的专属单元测试。建议补充：
     - `rewind.ts` 在 `openMessageSelector` 存在/缺失时的行为测试。
     - `fileHistory.ts` 中 `applySnapshot`、`checkOriginFileChanged`、`fileHistoryGetDiffStats` 的集成测试（使用临时目录）。
     - `selectableUserMessagesFilter` 和 `messagesAfterAreOnlySynthetic` 的边界用例测试。

5. **考虑增量/差异备份替代完整复制**
   - 对于频繁编辑的大文件，当前每次变更都复制完整文件。未来可考虑基于 `diff` 的增量备份，显著降低磁盘占用。

6. **Bridge / Remote 模式支持评估**
   - `rewind` 目前不在 `BRIDGE_SAFE_COMMANDS` 或 `REMOTE_SAFE_COMMANDS` 中。若未来希望移动端用户也能使用回退功能，需要评估 `MessageSelector` 在远程控制场景下的渲染可行性（`local-jsx` 命令在 bridge 中被默认阻止）。

---

*文档结束*
