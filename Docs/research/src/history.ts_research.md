# src/history.ts 研究文档

## 场景与职责

`src/history.ts` 是 Claude Code CLI 的提示历史管理模块，负责：

1. **历史记录持久化**：将用户输入保存到磁盘（JSONL 格式）
2. **历史记录读取**：支持反向迭代读取历史条目
3. **粘贴内容管理**：处理大文本粘贴的引用和存储
4. **历史去重与过滤**：当前项目优先、会话隔离、去重显示
5. **撤销支持**：支持删除最后添加的历史条目

该模块是用户交互体验的核心，支持 Up 箭头历史回溯和 Ctrl+R 搜索功能。

## 功能点目的

### 1. 历史条目结构

**目的**：定义历史数据的存储格式。

**核心类型**：
```typescript
// 存储格式（磁盘）
type LogEntry = {
  display: string           // 显示文本
  pastedContents: Record<number, StoredPastedContent>  // 粘贴内容引用
  timestamp: number         // 时间戳
  project: string          // 项目路径
  sessionId?: string       // 会话 ID
}

// 粘贴内容存储格式
type StoredPastedContent = {
  id: number
  type: 'text' | 'image'
  content?: string         // 小内容内联存储
  contentHash?: string     // 大内容哈希引用
  mediaType?: string
  filename?: string
}

// 外部接口格式（内存）
export interface HistoryEntry {
  display: string
  pastedContents: Record<number, PastedContent>
}
```

### 2. 历史写入流程

**目的**：将用户输入异步写入历史文件。

**写入流程**：
```
addToHistory(command)
├── CLAUDE_CODE_SKIP_PROMPT_HISTORY 检查
├── 首次使用注册 cleanup
└── addToPromptHistory(command)
    ├── 序列化粘贴内容（小内容内联，大内容存哈希）
    ├── storePastedText(hash, content)  // 异步存储大内容
    ├── 构建 LogEntry
    ├── 加入 pendingEntries 缓冲区
    └── flushPromptHistory(0)  // 触发异步刷盘
```

**缓冲策略**：
- 使用 `pendingEntries` 数组缓冲待写入条目
- 异步批量写入减少磁盘 I/O
- 进程退出时强制刷盘

### 3. 历史读取流程

**目的**：支持多种历史读取模式。

**读取模式**：

| 函数 | 用途 | 特点 |
|------|------|------|
| `makeHistoryReader()` | 通用读取 | 最新优先，全量返回 |
| `getHistory()` | Up 箭头历史 | 当前会话优先，项目过滤 |
| `getTimestampedHistory()` | Ctrl+R 搜索 | 去重，懒加载粘贴内容 |

**读取流程**：
```
makeHistoryReader()
└── makeLogEntryReader()
    ├── 倒序遍历 pendingEntries（未刷盘的内存缓冲）
    └── 反向读取 history.jsonl 文件
        └── 逐行解析 JSON
            ├── 过滤当前会话的 skippedTimestamps
            └── 反序列化为 LogEntry
```

### 4. 粘贴内容管理

**目的**：高效处理大文本粘贴，避免历史文件膨胀。

**存储策略**：
- 小内容（≤1024 字符）：直接内联存储在 `content` 字段
- 大内容（>1024 字符）：计算 SHA256 哈希，存储哈希引用

**引用格式**：
```typescript
// 文本粘贴
`[Pasted text #${id} +${numLines} lines]`

// 图片粘贴
`[Image #${id}]`
```

**解析与展开**：
```typescript
export function expandPastedTextRefs(
  input: string,
  pastedContents: Record<number, PastedContent>
): string {
  // 解析所有 [Pasted text #N] 引用
  const refs = parseReferences(input)
  // 倒序替换，避免偏移问题
  for (let i = refs.length - 1; i >= 0; i--) {
    // 替换为实际内容
  }
  return expanded
}
```

### 5. 文件锁机制

**目的**：防止多进程并发写入导致文件损坏。

**实现**：
```typescript
import { lock } from './utils/lockfile.js'

async function immediateFlushHistory(): Promise<void> {
  const release = await lock(historyPath, {
    stale: 10000,
    retries: { retries: 3, minTimeout: 50 },
  })
  try {
    await appendFile(historyPath, jsonLines.join(''), { mode: 0o600 })
  } finally {
    await release()
  }
}
```

### 6. 历史撤销

**目的**：支持自动恢复中断时撤销历史条目。

**实现机制**：
```typescript
export function removeLastFromHistory(): void {
  if (!lastAddedEntry) return
  const entry = lastAddedEntry
  lastAddedEntry = null

  // 快速路径：条目仍在内存缓冲
  const idx = pendingEntries.lastIndexOf(entry)
  if (idx !== -1) {
    pendingEntries.splice(idx, 1)
  } else {
    // 慢速路径：条目已刷盘，加入跳过集合
    skippedTimestamps.add(entry.timestamp)
  }
}
```

## 具体技术实现

### 历史文件路径

```typescript
const historyPath = join(getClaudeConfigHomeDir(), 'history.jsonl')
// ~/.claude/history.jsonl
```

### 反向行读取

```typescript
async function* makeLogEntryReader(): AsyncGenerator<LogEntry> {
  // 1. 先产生内存缓冲中的条目（最新）
  for (let i = pendingEntries.length - 1; i >= 0; i--) {
    yield pendingEntries[i]!
  }

  // 2. 反向读取文件
  for await (const line of readLinesReverse(historyPath)) {
    yield deserializeLogEntry(line)
  }
}
```

### 项目过滤与去重

```typescript
export async function* getTimestampedHistory(): AsyncGenerator<TimestampedHistoryEntry> {
  const currentProject = getProjectRoot()
  const seen = new Set<string>()

  for await (const entry of makeLogEntryReader()) {
    if (entry.project !== currentProject) continue
    if (seen.has(entry.display)) continue
    seen.add(entry.display)

    yield {
      display: entry.display,
      timestamp: entry.timestamp,
      resolve: () => logEntryToHistoryEntry(entry),  // 懒加载
    }

    if (seen.size >= MAX_HISTORY_ITEMS) return  // 最多 100 条
  }
}
```

### 会话优先排序

```typescript
export async function* getHistory(): AsyncGenerator<HistoryEntry> {
  const currentSession = getSessionId()
  const otherSessionEntries: LogEntry[] = []

  for await (const entry of makeLogEntryReader()) {
    if (entry.project !== currentProject) continue

    if (entry.sessionId === currentSession) {
      yield await logEntryToHistoryEntry(entry)  // 当前会话立即产生
    } else {
      otherSessionEntries.push(entry)  // 其他会话暂存
    }

    if (yielded + otherSessionEntries.length >= MAX_HISTORY_ITEMS) break
  }

  // 产生其他会话条目
  for (const entry of otherSessionEntries) {
    yield await logEntryToHistoryEntry(entry)
  }
}
```

## 关键代码路径与文件引用

### 核心依赖

| 文件 | 用途 |
|------|------|
| `src/bootstrap/state.ts` | `getProjectRoot`, `getSessionId` |
| `src/utils/config.ts` | `HistoryEntry`, `PastedContent` 类型 |
| `src/utils/pasteStore.ts` | `hashPastedText`, `storePastedText`, `retrievePastedText` |
| `src/utils/lockfile.ts` | `lock` 文件锁 |
| `src/utils/fsOperations.ts` | `readLinesReverse` |
| `src/utils/cleanupRegistry.ts` | `registerCleanup` |
| `src/utils/envUtils.ts` | `getClaudeConfigHomeDir`, `isEnvTruthy` |
| `src/utils/slowOperations.ts` | `jsonParse`, `jsonStringify` |
| `src/utils/errors.ts` | `getErrnoCode` |
| `src/utils/debug.ts` | `logForDebugging` |
| `src/utils/sleep.ts` | `sleep` |

### 调用关系

```
用户输入提交
    └── addToHistory(entry)
        ├── 序列化粘贴内容
        │   ├── 小内容 → 内联
        │   └── 大内容 → hashPastedText() + storePastedText()
        └── flushPromptHistory()
            └── immediateFlushHistory()
                ├── lock() → 获取文件锁
                ├── appendFile() → 追加写入
                └── release() → 释放锁

Up 箭头 / Ctrl+R
    ├── getHistory() → Up 箭头历史
    │   └── makeHistoryReader()
    │       └── makeLogEntryReader()
    │           ├── pendingEntries（内存）
    │           └── readLinesReverse()（磁盘）
    └── getTimestampedHistory() → Ctrl+R 搜索
        └── 同上，但去重+懒加载

粘贴内容展开
    └── expandPastedTextRefs(input, pastedContents)
        ├── parseReferences(input) → 提取引用
        └── retrievePastedText(hash) → 大内容检索
```

## 依赖与外部交互

### 粘贴存储系统

```typescript
// src/utils/pasteStore.ts
export function hashPastedText(content: string): string {
  return createHash('sha256').update(content).digest('hex').slice(0, 16)
}

export async function storePastedText(hash: string, content: string): Promise<void> {
  const pastePath = join(getPasteStoreDir(), `${hash}.txt`)
  await writeFile(pastePath, content, { encoding: 'utf8', mode: 0o600 })
}

export async function retrievePastedText(hash: string): Promise<string | null> {
  return readFile(getPastePath(hash), { encoding: 'utf8' })
}
```

### 清理注册

```typescript
registerCleanup(async () => {
  // 等待进行中的刷盘
  if (currentFlushPromise) {
    await currentFlushPromise
  }
  // 最终刷盘
  if (pendingEntries.length > 0) {
    await immediateFlushHistory()
  }
})
```

## 风险、边界与改进建议

### 风险点

1. **文件锁竞争**
   - 多进程并发时，锁等待可能影响响应性
   - 锁超时 10 秒，重试 3 次，极端情况下可能丢失历史

2. **粘贴存储膨胀**
   - `paste-cache` 目录无自动清理机制
   - 长期使用的用户可能积累大量过期粘贴文件

3. **历史文件无限增长**
   - `history.jsonl` 只追加不清理
   - 长期使用的用户文件可能达数百 MB

4. **JSON 解析失败**
   - 损坏的历史行被静默跳过
   - 用户无感知数据丢失

5. **内存缓冲丢失**
   - 进程崩溃时，`pendingEntries` 中未刷盘的条目丢失

### 边界情况

1. **空历史文件**：`readLinesReverse` 返回空迭代器
2. **损坏的 JSON 行**：`deserializeLogEntry` 失败时跳过该行
3. **权限错误**：`EACCES` 时静默失败，不阻止主流程
4. **并发会话**：不同会话的历史条目通过 `sessionId` 区分排序
5. **项目切换**：`getHistory()` 只返回当前项目的历史
6. **快速重复提交**：`getTimestampedHistory()` 去重只保留最新

### 改进建议

1. **历史文件维护**
   - 添加定期压缩/归档机制
   - 限制文件大小，自动清理旧条目
   - 添加历史导出/导入功能

2. **粘贴存储管理**
   - 定期清理未引用的粘贴文件
   - 添加粘贴内容 TTL（如 30 天）
   - 提供手动清理命令

3. **可靠性增强**
   - 写入前校验 JSON 完整性
   - 添加写入失败重试和告警
   - 定期备份历史文件

4. **性能优化**
   - 为大型历史文件添加索引
   - 缓存最近读取的条目
   - 优化 `readLinesReverse` 的缓冲区大小

5. **用户体验**
   - 添加历史搜索功能（全文检索）
   - 支持历史条目收藏/固定
   - 提供历史统计信息（条目数、时间范围）

6. **测试覆盖**
   - 添加并发写入测试
   - 测试文件损坏恢复
   - 测试大粘贴内容处理
