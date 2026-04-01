# src/commands/branch/branch.ts 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`branch.ts` 是 Claude Code CLI 中 `/branch` 命令的**核心实现文件**，负责从当前对话的任意时间点创建一个独立的会话分支（Fork）。该文件包含 296 行代码，实现了会话状态的完整克隆、自动命名、持久化写入以及分支后的无缝切换。

### 1.2 核心使用场景

| 场景 | 描述 |
|------|------|
| **并行探索** | 用户想基于当前对话尝试不同的解决路径，而不影响主会话 |
| **实验性修改** | 在分支中进行风险较高的操作，保留原会话作为回退点 |
| **多任务处理** | 从同一起点分叉出多个独立会话处理不同任务 |
| **会话恢复** | 通过 `claude -r {originalSessionId}` 可在分支后返回原会话 |

### 1.3 文件职责边界
- **不负责**命令注册（由 `index.ts` 处理）
- **不负责**UI 渲染（返回 `null`，通过 `onDone` 输出文本）
- **专注**于：转录文件读取 → 消息过滤与重写 → 新会话文件写入 → 切换会话

---

## 2. 功能点目的

### 2.1 会话状态克隆
复制当前会话的所有主对话消息历史，保留原始元数据（时间戳、gitBranch 等），同时建立 `forkedFrom` 溯源链。

### 2.2 内容替换记录继承
继承原会话的 `content-replacement` 记录。这是**负载关键的设计**：
> "Without them in the fork JSONL, `claude -r {forkId}` reconstructs state with an empty replacements Map → previously-replaced results are classified as FROZEN and sent as full content (prompt cache miss + permanent overage)."

### 2.3 自动命名与去重
基于第一条用户消息自动生成会话标题，自动添加 `"(Branch)"` 后缀，并通过 `getUniqueForkName()` 处理命名冲突。

### 2.4 无缝切换
分支创建后立即通过 `context.resume()` 切换到新会话，同时提示用户如何返回原会话。

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 分支会话条目类型
```typescript
type TranscriptEntry = TranscriptMessage & {
  forkedFrom?: {
    sessionId: string      // 原始会话ID
    messageUuid: UUID      // 原始消息UUID
  }
}
```

#### 3.1.2 函数签名
| 函数 | 可见性 | 职责 |
|------|--------|------|
| `deriveFirstPrompt()` | `export` | 从第一条用户消息提取单标题 |
| `createFork()` | `private` | 核心分支创建逻辑 |
| `getUniqueForkName()` | `private` | 生成唯一分支名称 |
| `call()` | `export` | 命令入口，实现 `LocalJSXCommandCall` |

### 3.2 关键流程详解

#### 3.2.1 `deriveFirstPrompt()` — 标题提取（行 38-54）
```typescript
export function deriveFirstPrompt(
  firstUserMessage: Extract<SerializedMessage, { type: 'user' }> | undefined,
): string {
  const content = firstUserMessage?.message?.content
  if (!content) return 'Branched conversation'
  const raw =
    typeof content === 'string'
      ? content
      : content.find(
          (block): block is { type: 'text'; text: string } =>
            block.type === 'text',
        )?.text
  if (!raw) return 'Branched conversation'
  return (
    raw.replace(/\s+/g, ' ').trim().slice(0, 100) || 'Branched conversation'
  )
}
```
**设计意图**：
- 处理多行首条消息（如粘贴的代码栈），将空白折叠为单空格
- 限制 100 字符，避免过长的标题破坏 `/status` 和 `/resume` 的显示
- 支持 Anthropic SDK 的数组内容块格式（`content block`）

#### 3.2.2 `createFork()` — 核心分支逻辑（行 61-173）

**步骤 1：生成新会话 ID 并准备路径**
```typescript
const forkSessionId = randomUUID() as UUID
const originalSessionId = getSessionId()
const projectDir = getProjectDir(getOriginalCwd())
const forkSessionPath = getTranscriptPathForSession(forkSessionId)
const currentTranscriptPath = getTranscriptPath()
```

**步骤 2：读取并解析当前转录文件**
```typescript
let transcriptContent: Buffer
try {
  transcriptContent = await readFile(currentTranscriptPath)
} catch {
  throw new Error('No conversation to branch')
}

if (transcriptContent.length === 0) {
  throw new Error('No conversation to branch')
}

const entries = parseJSONL<Entry>(transcriptContent)
```

**步骤 3：过滤主对话条目**
```typescript
const mainConversationEntries = entries.filter(
  (entry): entry is TranscriptMessage =>
    isTranscriptMessage(entry) && !entry.isSidechain,
)
```
- 排除 `sidechain`（子代理对话）
- 排除非消息类型的元数据条目

**步骤 4：提取内容替换记录**
```typescript
const contentReplacementRecords = entries
  .filter(
    (entry): entry is ContentReplacementEntry =>
      entry.type === 'content-replacement' &&
      entry.sessionId === originalSessionId,
  )
  .flatMap(entry => entry.replacements)
```

**步骤 5：构建分支条目并重建 parentUuid 链**
```typescript
let parentUuid: UUID | null = null
const lines: string[] = []
const serializedMessages: SerializedMessage[] = []

for (const entry of mainConversationEntries) {
  const forkedEntry: TranscriptEntry = {
    ...entry,
    sessionId: forkSessionId,
    parentUuid,
    isSidechain: false,
    forkedFrom: {
      sessionId: originalSessionId,
      messageUuid: entry.uuid,
    },
  }

  const serialized: SerializedMessage = {
    ...entry,
    sessionId: forkSessionId,
  }

  serializedMessages.push(serialized)
  lines.push(jsonStringify(forkedEntry))
  if (entry.type !== 'progress') {
    parentUuid = entry.uuid
  }
}
```
**关键细节**：
- `progress` 消息不参与 parentUuid 链（`entry.type !== 'progress'`）
- `SerializedMessage` 不携带 `parentUuid` 和 `isSidechain`，用于 `LogOption.messages`
- `TranscriptEntry` 携带 `forkedFrom` 溯源信息，写入 JSONL

**步骤 6：追加 content-replacement 记录并写入文件**
```typescript
if (contentReplacementRecords.length > 0) {
  const forkedReplacementEntry: ContentReplacementEntry = {
    type: 'content-replacement',
    sessionId: forkSessionId,
    replacements: contentReplacementRecords,
  }
  lines.push(jsonStringify(forkedReplacementEntry))
}

await writeFile(forkSessionPath, lines.join('\n') + '\n', {
  encoding: 'utf8',
  mode: 0o600,
})
```
- 文件权限 `0o600`：仅用户可读写
- 末尾保留换行符，符合 JSONL 规范

#### 3.2.3 `getUniqueForkName()` — 唯一名称生成（行 179-220）
```typescript
async function getUniqueForkName(baseName: string): Promise<string> {
  const candidateName = `${baseName} (Branch)`
  const existingWithExactName = await searchSessionsByCustomTitle(
    candidateName,
    { exact: true },
  )
  if (existingWithExactName.length === 0) {
    return candidateName
  }

  const existingForks = await searchSessionsByCustomTitle(`${baseName} (Branch`)
  const usedNumbers = new Set<number>([1])
  const forkNumberPattern = new RegExp(
    `^${escapeRegExp(baseName)} \\(Branch(?: (\\d+))?\\)$`,
  )

  for (const session of existingForks) {
    const match = session.customTitle?.match(forkNumberPattern)
    if (match) {
      if (match[1]) {
        usedNumbers.add(parseInt(match[1], 10))
      } else {
        usedNumbers.add(1)
      }
    }
  }

  let nextNumber = 2
  while (usedNumbers.has(nextNumber)) {
    nextNumber++
  }
  return `${baseName} (Branch ${nextNumber})`
}
```
**算法分析**：
- 时间复杂度：O(s)，s 为匹配前缀的会话数
- 先精确匹配，失败后再前缀搜索
- 使用 `escapeRegExp` 防止基础名称中的特殊字符破坏正则

#### 3.2.4 `call()` — 命令入口（行 222-296）
```typescript
export async function call(
  onDone: LocalJSXCommandOnDone,
  context: LocalJSXCommandContext,
  args: string,
): Promise<React.ReactNode> {
  const customTitle = args?.trim() || undefined
  const originalSessionId = getSessionId()

  try {
    const {
      sessionId,
      title,
      forkPath,
      serializedMessages,
      contentReplacementRecords,
    } = await createFork(customTitle)

    const now = new Date()
    const firstPrompt = deriveFirstPrompt(
      serializedMessages.find(m => m.type === 'user'),
    )

    const baseName = title ?? firstPrompt
    const effectiveTitle = await getUniqueForkName(baseName)
    await saveCustomTitle(sessionId, effectiveTitle, forkPath)

    logEvent('tengu_conversation_forked', {
      message_count: serializedMessages.length,
      has_custom_title: !!title,
    })

    const forkLog: LogOption = {
      date: now.toISOString().split('T')[0]!,
      messages: serializedMessages,
      fullPath: forkPath,
      value: now.getTime(),
      created: now,
      modified: now,
      firstPrompt,
      messageCount: serializedMessages.length,
      isSidechain: false,
      sessionId,
      customTitle: effectiveTitle,
      contentReplacements: contentReplacementRecords,
    }

    const titleInfo = title ? ` "${title}"` : ''
    const resumeHint = `\nTo resume the original: claude -r ${originalSessionId}`
    const successMessage = `Branched conversation${titleInfo}. You are now in the branch.${resumeHint}`

    if (context.resume) {
      await context.resume(sessionId, forkLog, 'fork')
      onDone(successMessage, { display: 'system' })
    } else {
      onDone(
        `Branched conversation${titleInfo}. Resume with: /resume ${sessionId}`,
      )
    }

    return null
  } catch (error) {
    const message =
      error instanceof Error ? error.message : 'Unknown error occurred'
    onDone(`Failed to branch conversation: ${message}`)
    return null
  }
}
```
**关键行为**：
- `forkLog` 的 `created` 和 `modified` 都设为当前时间，而非继承原始消息的时间戳
- `messageCount` 使用 `serializedMessages.length`（包含所有消息类型），而非 `countVisibleMessages`
- `context.resume` 的 `entrypoint` 为 `'fork'`，REPL 据此执行 `copyPlanForFork()` 而非 `copyPlanForResume()`
- 无 `context.resume` 时的降级路径：仅输出 `/resume {sessionId}` 提示

---

## 4. 关键代码路径与文件引用

### 4.1 内部调用链
```
call()
├── createFork()
│   ├── getSessionId()              [bootstrap/state.ts]
│   ├── getProjectDir()             [utils/sessionStorage.ts]
│   ├── getTranscriptPath()         [utils/sessionStorage.ts]
│   ├── getTranscriptPathForSession [utils/sessionStorage.ts]
│   ├── readFile()                  [node:fs/promises]
│   ├── parseJSONL()                [utils/json.ts]
│   ├── isTranscriptMessage()       [utils/sessionStorage.ts]
│   └── jsonStringify()             [utils/slowOperations.ts]
│
├── deriveFirstPrompt()
├── getUniqueForkName()
│   ├── searchSessionsByCustomTitle [utils/sessionStorage.ts]
│   └── escapeRegExp()              [utils/stringUtils.ts]
│
├── saveCustomTitle()               [utils/sessionStorage.ts]
├── logEvent()                      [services/analytics/index.ts]
└── context.resume()                [screens/REPL.tsx]
```

### 4.2 相关文件完整列表
```
src/
├── commands/branch/branch.ts          # 本文件
├── commands/branch/index.ts           # 命令注册入口
├── utils/sessionStorage.ts            # 会话持久化、标题搜索与保存
├── types/logs.ts                      # Entry, LogOption, ContentReplacementEntry
├── types/command.ts                   # LocalJSXCommandCall, ResumeEntrypoint
├── utils/json.ts                      # parseJSONL
├── utils/slowOperations.ts            # jsonStringify（带性能监控）
├── utils/stringUtils.ts               # escapeRegExp
├── bootstrap/state.ts                 # getSessionId, getOriginalCwd
├── services/analytics/index.ts        # logEvent
└── screens/REPL.tsx                   # context.resume 实现
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖模块
```typescript
// 标准库
import { randomUUID, type UUID } from 'crypto'
import { mkdir, readFile, writeFile } from 'fs/promises'

// 内部模块
import { getOriginalCwd, getSessionId } from '../../bootstrap/state.js'
import type { LocalJSXCommandContext } from '../../commands.js'
import { logEvent } from '../../services/analytics/index.js'
import type { LocalJSXCommandOnDone } from '../../types/command.js'
import type {
  ContentReplacementEntry,
  Entry,
  LogOption,
  SerializedMessage,
  TranscriptMessage,
} from '../../types/logs.js'
import { parseJSONL } from '../../utils/json.js'
import {
  getProjectDir,
  getTranscriptPath,
  getTranscriptPathForSession,
  isTranscriptMessage,
  saveCustomTitle,
  searchSessionsByCustomTitle,
} from '../../utils/sessionStorage.js'
import { jsonStringify } from '../../utils/slowOperations.js'
import { escapeRegExp } from '../../utils/stringUtils.js'
```

### 5.2 与 REPL 的交互
`context.resume` 在 `src/screens/REPL.tsx:1735` 中定义：
```typescript
const resume = useCallback(async (sessionId: UUID, log: LogOption, entrypoint: ResumeEntrypoint) => {
  // 1. deserializeMessages(log.messages) — 清理未解析的 tool_use
  // 2. 匹配 coordinator/normal 模式
  // 3. 执行 SessionEnd hooks
  // 4. 处理 SessionStart hooks
  // 5. entrypoint === 'fork' 时调用 copyPlanForFork()
  // 6. 恢复 file history 和 attribution
  // 7. switchSession(sessionId) + 重置状态
  // 8. 设置 messages 状态
}, [])
```

### 5.3 与 Analytics 的交互
```typescript
logEvent('tengu_conversation_forked', {
  message_count: serializedMessages.length,
  has_custom_title: !!title,
})
```
- 事件名：`tengu_conversation_forked`
- 元数据：消息数量、是否有自定义标题
- 通过 `services/analytics/index.ts` 的队列机制发送

---

## 6. 风险、边界与改进建议

### 6.1 已知风险与边界情况

#### 6.1.1 空会话处理
代码在三个层级进行防御：
1. `readFile` 失败 → `"No conversation to branch"`
2. `transcriptContent.length === 0` → `"No conversation to branch"`
3. `mainConversationEntries.length === 0` → `"No messages to branch"`

#### 6.1.2 内容替换记录的 UUID 一致性
`contentReplacementRecord` 内部引用的通常是 `messageUuid` 和 `toolUseId`，这些在分支后保持不变（消息内容被完整复制）。`sessionId` 被更新为新分支 ID，确保 `loadTranscriptFile` 的 keyed lookup 能正确匹配。

#### 6.1.3 并发命名冲突
`getUniqueForkName()` 基于文件系统状态做非原子检查。两个几乎同时创建的同名分支存在极小概率冲突。由于 UUID 不同，功能不受影响，仅标题可能重复。

#### 6.1.4 大型会话性能
- 当前实现全量读取 JSONL 到内存
- `parseJSONL` 使用 Bun 的 `JSONL.parseChunk` 优化，但仍需解析所有行
- 对于数 GB 的会话文件（极端情况），存在 OOM 风险
- 项目内已有 `MAX_TRANSCRIPT_READ_BYTES = 50MB` 的阈值，但 `branch.ts` 未使用该限制

### 6.2 改进建议

#### 6.2.1 添加大文件保护
```typescript
const stats = await stat(currentTranscriptPath)
if (stats.size > MAX_TRANSCRIPT_READ_BYTES) {
  throw new Error(
    `Conversation too large to branch (${formatFileSize(stats.size)}). ` +
    `Consider using /compact first.`
  )
}
```

#### 6.2.2 原子文件写入
当前直接写入目标路径，若进程崩溃可能留下不完整文件：
```typescript
const tempPath = `${forkSessionPath}.tmp.${Date.now()}`
await writeFile(tempPath, content, { mode: 0o600 })
await rename(tempPath, forkSessionPath)
```

#### 6.2.3 增强 forkedFrom 元数据
建议添加分支时间戳和分支原因（若用户通过 `/branch <reason>` 提供）：
```typescript
forkedFrom: {
  sessionId: originalSessionId,
  messageUuid: entry.uuid,
  forkedAt: new Date().toISOString(),
}
```

#### 6.2.4 测试覆盖
当前未发现针对 `branch.ts` 的单元测试。建议覆盖：
- 正常分支创建与文件内容验证
- 空会话/无消息的错误处理
- `deriveFirstPrompt` 的各种输入（字符串、数组、空、多行）
- `getUniqueForkName` 的命名冲突递增逻辑
- `content-replacement` 记录的继承与 `sessionId` 重写

### 6.3 代码质量评估

| 维度 | 评分 | 说明 |
|------|------|------|
| 可读性 | ⭐⭐⭐⭐⭐ | 函数命名清晰，注释详尽 |
| 类型安全 | ⭐⭐⭐⭐⭐ | TypeScript 类型守卫使用规范 |
| 错误处理 | ⭐⭐⭐⭐☆ | 基础 try/catch，可细化错误类型 |
| 测试覆盖 | ⭐⭐☆☆☆ | 无专门单元测试 |
| 性能优化 | ⭐⭐⭐☆☆ | 全量读取，无流式处理 |
| 设计完整性 | ⭐⭐⭐⭐⭐ | `forkedFrom` 溯源、`content-replacement` 继承设计精良 |

---

*文档研究范围：src/commands/branch/branch.ts 及其直接调用依赖*
