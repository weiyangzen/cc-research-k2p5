# src/commands/branch 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`branch` 命令是 Claude Code CLI 的**会话分支管理**功能，允许用户从当前对话的任意时间点创建一个独立的会话分支（Fork）。这类似于 Git 中的分支概念，但应用于 AI 对话会话的上下文管理。

### 1.2 核心使用场景

| 场景 | 描述 |
|------|------|
| **并行探索** | 用户想基于当前对话尝试不同的解决路径，而不影响主会话 |
| **实验性修改** | 在分支中进行风险较高的操作，保留原会话作为回退点 |
| **多任务处理** | 从同一起点分叉出多个独立会话处理不同任务 |
| **团队协作** | 创建分支后分享给团队成员进行并行审查或修改 |

### 1.3 命令别名与特性开关

```typescript
// src/commands/branch/index.ts
aliases: feature('FORK_SUBAGENT') ? [] : ['fork']
```

- 当 `FORK_SUBAGENT` 特性启用时，`fork` 别名被移除（避免与 Agent Fork 功能冲突）
- 默认情况下，`/branch` 和 `/fork` 是等价的命令

---

## 2. 功能点目的

### 2.1 主要功能

1. **会话状态克隆**
   - 复制当前会话的所有消息历史（包括元数据）
   - 保留原始时间戳、Git 分支信息、会话配置
   - 建立 `forkedFrom` 溯源链，记录分支来源

2. **内容替换记录继承**
   - 继承原会话的 `content-replacement` 记录
   - 确保分支会话恢复时能正确重建工具结果替换状态
   - 避免提示缓存未命中（cache miss）和永久超额（permanent overage）

3. **自动命名与去重**
   - 基于第一条用户消息自动生成会话标题
   - 自动添加 "(Branch)" 后缀标识分支会话
   - 处理命名冲突：自动递增编号（"(Branch 2)", "(Branch 3)"...）

4. **无缝切换**
   - 分支创建后立即切换到新会话
   - 提供返回原会话的提示（`claude -r {originalSessionId}`）

### 2.2 数据完整性保证

```typescript
// 关键设计：保留原始元数据，仅更新必要字段
const forkedEntry: TranscriptEntry = {
  ...entry,                    // 保留所有原始字段
  sessionId: forkSessionId,    // 新会话ID
  parentUuid,                  // 重建父子链
  isSidechain: false,
  forkedFrom: {                // 溯源信息
    sessionId: originalSessionId,
    messageUuid: entry.uuid,
  },
}
```

---

## 3. 具体技术实现

### 3.1 核心数据结构

#### 3.1.1 分支会话条目类型
```typescript
// src/commands/branch/branch.ts
type TranscriptEntry = TranscriptMessage & {
  forkedFrom?: {
    sessionId: string      // 原始会话ID
    messageUuid: UUID      // 原始消息UUID
  }
}
```

#### 3.1.2 内容替换记录
```typescript
// src/types/logs.ts
export type ContentReplacementEntry = {
  type: 'content-replacement'
  sessionId: UUID
  agentId?: AgentId        // 子代理ID（如适用）
  replacements: ContentReplacementRecord[]
}
```

#### 3.1.3 日志选项（用于恢复）
```typescript
// src/types/logs.ts
export type LogOption = {
  date: string
  messages: SerializedMessage[]
  fullPath?: string
  value: number
  created: Date
  modified: Date
  firstPrompt: string
  messageCount: number
  isSidechain: boolean
  sessionId?: string
  customTitle?: string
  contentReplacements?: ContentReplacementRecord[]  // 关键字段
  // ... 其他元数据
}
```

### 3.2 关键流程

#### 3.2.1 分支创建流程

```
┌─────────────────────────────────────────────────────────────┐
│  User executes /branch [optional_name]                       │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  call() - 主入口函数                                         │
│  • 解析可选的自定义标题参数                                   │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  createFork() - 核心分支逻辑                                 │
│  1. 生成新 sessionId (randomUUID)                            │
│  2. 读取当前转录文件 (getTranscriptPath)                     │
│  3. 解析 JSONL 条目 (parseJSONL)                             │
│  4. 过滤主对话条目（排除 sidechain）                         │
│  5. 提取 content-replacement 记录                            │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  构建分支条目                                                │
│  • 遍历主对话条目                                            │
│  • 为每个条目添加 forkedFrom 溯源                            │
│  • 更新 sessionId 和 parentUuid                              │
│  • 序列化为 SerializedMessage                                │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  写入分支会话文件                                            │
│  • 创建项目目录（如不存在）                                   │
│  • 写入所有消息条目                                          │
│  • 追加 content-replacement 记录（如有）                     │
│  • 文件权限：0o600（用户读写）                               │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  getUniqueForkName() - 生成唯一标题                          │
│  • 搜索现有会话标题（searchSessionsByCustomTitle）           │
│  • 处理命名冲突，递增编号                                    │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  保存自定义标题并恢复                                        │
│  • saveCustomTitle() - 持久化标题                            │
│  • context.resume() - 切换到新会话                           │
│  • logEvent() - 记录分析事件                                 │
└─────────────────────────────────────────────────────────────┘
```

#### 3.2.2 第一条提示提取流程

```typescript
// src/commands/branch/branch.ts
export function deriveFirstPrompt(
  firstUserMessage: Extract<SerializedMessage, { type: 'user' }> | undefined,
): string {
  const content = firstUserMessage?.message?.content
  if (!content) return 'Branched conversation'
  
  // 处理字符串内容或文本块数组
  const raw =
    typeof content === 'string'
      ? content
      : content.find(
          (block): block is { type: 'text'; text: string } =>
            block.type === 'text',
        )?.text
  
  if (!raw) return 'Branched conversation'
  
  // 折叠空白字符，限制长度
  return (
    raw.replace(/\s+/g, ' ').trim().slice(0, 100) || 'Branched conversation'
  )
}
```

#### 3.2.3 唯一名称生成算法

```typescript
// src/commands/branch/branch.ts
async function getUniqueForkName(baseName: string): Promise<string> {
  const candidateName = `${baseName} (Branch)`
  
  // 1. 检查精确匹配
  const existingWithExactName = await searchSessionsByCustomTitle(
    candidateName,
    { exact: true },
  )
  
  if (existingWithExactName.length === 0) {
    return candidateName
  }
  
  // 2. 搜索所有相似标题
  const existingForks = await searchSessionsByCustomTitle(`${baseName} (Branch`)
  
  // 3. 提取已使用的编号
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
  
  // 4. 找到下一个可用编号
  let nextNumber = 2
  while (usedNumbers.has(nextNumber)) {
    nextNumber++
  }
  
  return `${baseName} (Branch ${nextNumber})`
}
```

### 3.3 关键文件引用

| 文件路径 | 职责 |
|---------|------|
| `src/commands/branch/index.ts` | 命令注册与元数据定义 |
| `src/commands/branch/branch.ts` | 核心分支逻辑实现（296行） |
| `src/utils/sessionStorage.ts` | 会话持久化、标题搜索与保存 |
| `src/types/logs.ts` | 日志类型定义（Entry, LogOption, ContentReplacementEntry） |
| `src/utils/json.ts` | JSONL 解析（parseJSONL） |
| `src/utils/slowOperations.ts` | 带性能监控的 JSON 序列化 |
| `src/utils/stringUtils.ts` | 正则转义工具（escapeRegExp） |
| `src/bootstrap/state.ts` | 会话状态管理（getSessionId, getOriginalCwd） |

---

## 4. 关键代码路径与文件引用

### 4.1 命令注册入口

```typescript
// src/commands/branch/index.ts
import { feature } from 'bun:bundle'
import type { Command } from '../../commands.js'

const branch = {
  type: 'local-jsx',
  name: 'branch',
  aliases: feature('FORK_SUBAGENT') ? [] : ['fork'],
  description: 'Create a branch of the current conversation at this point',
  argumentHint: '[name]',
  load: () => import('./branch.js'),
} satisfies Command

export default branch
```

### 4.2 主调用函数

```typescript
// src/commands/branch/branch.ts (lines 222-296)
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

    // 构建 LogOption 用于恢复
    const now = new Date()
    const firstPrompt = deriveFirstPrompt(
      serializedMessages.find(m => m.type === 'user'),
    )

    // 生成唯一标题并保存
    const baseName = title ?? firstPrompt
    const effectiveTitle = await getUniqueForkName(baseName)
    await saveCustomTitle(sessionId, effectiveTitle, forkPath)

    // 记录分析事件
    logEvent('tengu_conversation_forked', {
      message_count: serializedMessages.length,
      has_custom_title: !!title,
    })

    // 构建 forkLog 并恢复会话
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

    const resumeHint = `\nTo resume the original: claude -r ${originalSessionId}`
    const successMessage = `Branched conversation${titleInfo}. You are now in the branch.${resumeHint}`

    if (context.resume) {
      await context.resume(sessionId, forkLog, 'fork')
      onDone(successMessage, { display: 'system' })
    } else {
      onDone(`Branched conversation${titleInfo}. Resume with: /resume ${sessionId}`)
    }

    return null
  } catch (error) {
    const message = error instanceof Error ? error.message : 'Unknown error occurred'
    onDone(`Failed to branch conversation: ${message}`)
    return null
  }
}
```

### 4.3 核心 Fork 创建逻辑

```typescript
// src/commands/branch/branch.ts (lines 61-173)
async function createFork(customTitle?: string): Promise<{
  sessionId: UUID
  title: string | undefined
  forkPath: string
  serializedMessages: SerializedMessage[]
  contentReplacementRecords: ContentReplacementEntry['replacements']
}> {
  const forkSessionId = randomUUID() as UUID
  const originalSessionId = getSessionId()
  const projectDir = getProjectDir(getOriginalCwd())
  const forkSessionPath = getTranscriptPathForSession(forkSessionId)
  const currentTranscriptPath = getTranscriptPath()

  // 确保项目目录存在
  await mkdir(projectDir, { recursive: true, mode: 0o700 })

  // 读取当前转录文件
  let transcriptContent: Buffer
  try {
    transcriptContent = await readFile(currentTranscriptPath)
  } catch {
    throw new Error('No conversation to branch')
  }

  // 解析所有条目
  const entries = parseJSONL<Entry>(transcriptContent)

  // 过滤主对话条目（排除 sidechain）
  const mainConversationEntries = entries.filter(
    (entry): entry is TranscriptMessage =>
      isTranscriptMessage(entry) && !entry.isSidechain,
  )

  // 提取内容替换记录（关键：确保分支会话能正确恢复工具结果状态）
  const contentReplacementRecords = entries
    .filter(
      (entry): entry is ContentReplacementEntry =>
        entry.type === 'content-replacement' &&
        entry.sessionId === originalSessionId,
    )
    .flatMap(entry => entry.replacements)

  // 构建分支条目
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

  // 追加 content-replacement 记录
  if (contentReplacementRecords.length > 0) {
    const forkedReplacementEntry: ContentReplacementEntry = {
      type: 'content-replacement',
      sessionId: forkSessionId,
      replacements: contentReplacementRecords,
    }
    lines.push(jsonStringify(forkedReplacementEntry))
  }

  // 写入分支会话文件
  await writeFile(forkSessionPath, lines.join('\n') + '\n', {
    encoding: 'utf8',
    mode: 0o600,
  })

  return {
    sessionId: forkSessionId,
    title: customTitle,
    forkPath: forkSessionPath,
    serializedMessages,
    contentReplacementRecords,
  }
}
```

---

## 5. 依赖与外部交互

### 5.1 直接依赖模块

```typescript
// 标准库
import { randomUUID, type UUID } from 'crypto'
import { mkdir, readFile, writeFile } from 'fs/promises'

// 内部工具模块
import { getOriginalCwd, getSessionId } from '../../bootstrap/state.js'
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

// 类型定义
import type { LocalJSXCommandContext } from '../../commands.js'
import type { LocalJSXCommandOnDone } from '../../types/command.js'
import type {
  ContentReplacementEntry,
  Entry,
  LogOption,
  SerializedMessage,
  TranscriptMessage,
} from '../../types/logs.js'
```

### 5.2 关键外部交互

#### 5.2.1 与 SessionStorage 的交互

| 函数 | 来源 | 用途 |
|------|------|------|
| `getTranscriptPath()` | `sessionStorage.ts` | 获取当前会话的转录文件路径 |
| `getTranscriptPathForSession(id)` | `sessionStorage.ts` | 获取指定会话的转录文件路径 |
| `getProjectDir(cwd)` | `sessionStorage.ts` | 获取项目目录路径 |
| `isTranscriptMessage(entry)` | `sessionStorage.ts` | 类型守卫：检查条目是否为转录消息 |
| `saveCustomTitle(id, title, path)` | `sessionStorage.ts` | 保存会话自定义标题 |
| `searchSessionsByCustomTitle(query, opts)` | `sessionStorage.ts` | 搜索会话标题（用于去重） |

#### 5.2.2 与命令系统的交互

```typescript
// 通过 LocalJSXCommandContext 获取
interface LocalJSXCommandContext {
  // ... 其他字段
  resume?: (
    sessionId: UUID,
    log: LogOption,
    entrypoint: ResumeEntrypoint,  // 'fork' 标识分支入口
  ) => Promise<void>
}
```

`context.resume()` 由 REPL 提供，负责：
1. 切换活动会话 ID（`switchSession`）
2. 重置会话文件指针
3. 加载分支会话的消息历史到内存
4. 更新 UI 状态

#### 5.2.3 与分析系统的交互

```typescript
import { logEvent } from '../../services/analytics/index.js'

// 分支创建成功后记录事件
logEvent('tengu_conversation_forked', {
  message_count: serializedMessages.length,
  has_custom_title: !!title,
})
```

### 5.3 依赖关系图

```
src/commands/branch/branch.ts
├── crypto (randomUUID, UUID)
├── fs/promises (mkdir, readFile, writeFile)
│
├── ../../bootstrap/state.ts
│   ├── getOriginalCwd()
│   └── getSessionId()
│
├── ../../commands.ts (类型: LocalJSXCommandContext)
│
├── ../../types/command.ts (类型: LocalJSXCommandOnDone, ResumeEntrypoint)
│
├── ../../types/logs.ts (类型: ContentReplacementEntry, Entry, LogOption, ...)
│
├── ../../services/analytics/index.ts
│   └── logEvent()
│
├── ../../utils/json.ts
│   └── parseJSONL<T>()
│
├── ../../utils/sessionStorage.ts
│   ├── getProjectDir()
│   ├── getTranscriptPath()
│   ├── getTranscriptPathForSession()
│   ├── isTranscriptMessage()
│   ├── saveCustomTitle()
│   └── searchSessionsByCustomTitle()
│
├── ../../utils/slowOperations.ts
│   └── jsonStringify()
│
└── ../../utils/stringUtils.ts
    └── escapeRegExp()
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险与边界情况

#### 6.1.1 空会话处理
```typescript
// 边界：无对话可分支
try {
  transcriptContent = await readFile(currentTranscriptPath)
} catch {
  throw new Error('No conversation to branch')
}

if (transcriptContent.length === 0) {
  throw new Error('No conversation to branch')
}

if (mainConversationEntries.length === 0) {
  throw new Error('No messages to branch')
}
```

#### 6.1.2 内容替换记录继承风险
**问题**：如果原会话的 `content-replacement` 记录包含特定于原会话的 UUID 引用，直接复制到新会话可能导致状态不一致。

**当前实现**：
- 仅复制 `replacements` 数组内容
- 更新 `sessionId` 为新分支会话 ID
- 依赖 `loadTranscriptFile` 的 keyed lookup 机制匹配

#### 6.1.3 并发命名冲突
**问题**：两个同时创建的分支可能获得相同的名称（基于相同的第一条提示）。

**缓解措施**：
- `getUniqueForkName()` 使用基于文件系统的搜索
- 实际冲突概率较低（UUID 生成是独立的）
- 最坏情况下用户可手动重命名

#### 6.1.4 大型会话性能
**问题**：对于包含数千条消息的会话，读取和解析整个 JSONL 文件可能耗时。

**当前状态**：
- 使用 `parseJSONL`（Bun.JSONL.parseChunk 优化）
- 无流式处理，全量读取
- 潜在的性能瓶颈（未测试超大会话）

### 6.2 改进建议

#### 6.2.1 性能优化
```typescript
// 建议：添加大型会话警告或流式处理
const MAX_TRANSCRIPT_SIZE_MB = 50
const stats = await stat(currentTranscriptPath)
if (stats.size > MAX_TRANSCRIPT_SIZE_MB * 1024 * 1024) {
  // 显示警告或启用流式复制模式
}
```

#### 6.2.2 增强溯源信息
```typescript
// 建议：在分支条目中添加更多元数据
interface ForkMetadata {
  forkedFrom: {
    sessionId: string
    messageUuid: string
    messageIndex: number  // 添加：分支点的消息索引
    timestamp: string     // 添加：分支时间
  }
  forkReason?: string     // 添加：用户提供的分支原因
}
```

#### 6.2.3 分支关系可视化
**建议**：在 `/status` 或新命令 `/branches` 中显示会话的分支树结构：
```
Session: abc-123
├── Branch: "Fix bug" (Branch)
│   └── Branch: "Fix bug (Branch 2)"
└── Branch: "Try alternative" (Branch 3)
```

#### 6.2.4 原子性保证
**当前问题**：如果分支创建过程中进程崩溃，可能留下不完整的新会话文件。

**建议**：
```typescript
// 使用临时文件 + 原子重命名
const tempPath = `${forkSessionPath}.tmp.${Date.now()}`
await writeFile(tempPath, content, { mode: 0o600 })
await rename(tempPath, forkSessionPath)  // 原子操作
```

#### 6.2.5 测试覆盖
**当前状态**：未发现针对 `branch` 命令的单元测试。

**建议测试场景**：
1. 正常分支创建
2. 空会话分支（应报错）
3. 命名冲突处理
4. 内容替换记录继承
5. 并发分支创建
6. 大型会话分支性能

### 6.3 相关 CLI 标志

| 标志 | 描述 | 与 Branch 的关系 |
|------|------|-----------------|
| `--fork-session` | 恢复会话时创建分支 | 使用相同的底层机制 |
| `--session-id <id>` | 指定自定义会话 ID | 可与 `--fork-session` 联用 |
| `-r, --resume [value]` | 恢复会话 | 分支后可使用此命令返回原会话 |

### 6.4 代码质量评估

| 维度 | 评分 | 说明 |
|------|------|------|
| 可读性 | ⭐⭐⭐⭐⭐ | 清晰的函数命名，详尽的注释 |
| 类型安全 | ⭐⭐⭐⭐⭐ | 完整的 TypeScript 类型定义 |
| 错误处理 | ⭐⭐⭐⭐☆ | 基本的错误捕获，可更细化 |
| 测试覆盖 | ⭐⭐☆☆☆ | 未发现专门测试 |
| 性能优化 | ⭐⭐⭐☆☆ | 无流式处理，大文件可能有问题 |
| 文档完善 | ⭐⭐⭐⭐⭐ | JSDoc 注释详尽 |

---

## 7. 附录

### 7.1 相关文件完整列表

```
src/
├── commands/
│   ├── branch/
│   │   ├── index.ts          # 命令注册
│   │   └── branch.ts         # 核心实现
│   ├── resume/
│   │   ├── index.ts          # 恢复命令（调用方之一）
│   │   └── resume.tsx        # 恢复实现
│   └── ...
├── utils/
│   ├── sessionStorage.ts     # 会话持久化（关键依赖）
│   ├── sessionRestore.ts     # 会话恢复（含 fork 处理）
│   ├── json.ts               # JSONL 解析
│   ├── slowOperations.ts     # 性能监控序列化
│   └── stringUtils.ts        # 字符串工具
├── types/
│   ├── logs.ts               # 日志类型定义
│   └── command.ts            # 命令类型定义
├── bootstrap/
│   └── state.ts              # 全局状态管理
└── services/
    └── analytics/
        └── index.ts          # 分析事件
```

### 7.2 关键算法复杂度

| 操作 | 复杂度 | 说明 |
|------|--------|------|
| 解析 JSONL | O(n) | n = 文件行数 |
| 过滤主对话 | O(n) | 单次遍历 |
| 构建分支条目 | O(m) | m = 主对话消息数 |
| 搜索重复标题 | O(s) | s = 现有会话数 |
| 总体 | O(n + s) | 主要受文件大小和会话数量影响 |

---

*文档生成时间：2026-03-31*
*研究范围：src/commands/branch 及其直接依赖*
