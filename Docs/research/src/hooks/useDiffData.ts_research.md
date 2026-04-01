# useDiffData.ts 深度研究文档

## 场景与职责

`useDiffData` 是一个数据获取 Hook，负责获取当前 Git 仓库的 diff 信息。它用于支持 `/diff` 命令和相关 UI 组件，显示工作目录相对于 HEAD 的变更。

主要职责：
1. 在组件挂载时异步获取 Git diff 数据
2. 同时获取统计信息和代码片段（hunks）
3. 处理大文件和大量文件的限制
4. 标记二进制文件、大文件和截断文件

## 功能点目的

### 1. 双数据源获取
- 同时获取 diff 统计（`fetchGitDiff`）和代码片段（`fetchGitDiffHunks`）
- 使用 `Promise.all` 并行执行，减少等待时间

### 2. 文件分类标记
- **二进制文件**: 通过 `isBinary` 标记
- **大文件**: 超过 1MB 的文件（无 hunks 且非二进制）
- **截断文件**: 超过 400 行的文件
- **未跟踪文件**: 新创建但未暂存的文件

### 3. 性能保护
- 最多处理 50 个文件（`MAX_FILES`）
- 跳过超过 1MB 的文件（`MAX_DIFF_SIZE_BYTES`）
- 每文件最多 400 行（`MAX_LINES_PER_FILE`）

### 4. 取消支持
- 使用 `cancelled` 标记处理组件卸载
- 防止在已卸载组件上调用 `setState`

## 具体技术实现

### 关键流程

```
Diff 数据获取流程:
│
├─► useEffect 在挂载时触发:
│   └─► cancelled = false
│
├─► loadDiffData() 异步执行:
│   │
│   ├─► 并行获取:
│   │   ├─ fetchGitDiff() → 统计信息
│   │   └─ fetchGitDiffHunks() → 代码片段
│   │
│   └─► 如果未取消:
│       ├─ setDiffResult(statsResult)
│       ├─ setHunks(hunksResult)
│       └─ setLoading(false)
│
├─► Cleanup: cancelled = true
│
└─► useMemo 计算最终数据:
    │
    ├─► 如果没有 diffResult:
    │   └─ 返回 { stats: null, files: [], hunks: new Map(), loading }
    │
    └─► 构建 DiffFile 数组:
        ├─ 遍历 perFileStats
        ├─ 获取对应 hunks
        ├─ 检测大文件（!isBinary && !isUntracked && !fileHunks）
        ├─ 检测截断（totalLines > MAX_LINES_PER_FILE）
        ├─ 构建 DiffFile 对象
        └─ 按路径排序
```

### 核心数据结构

```typescript
// Hook 返回类型
interface DiffData {
  stats: GitDiffStats | null
  files: DiffFile[]
  hunks: Map<string, StructuredPatchHunk[]>
  loading: boolean
}

// 文件 diff 信息
interface DiffFile {
  path: string
  linesAdded: number
  linesRemoved: number
  isBinary: boolean
  isLargeFile: boolean
  isTruncated: boolean
  isNewFile?: boolean
  isUntracked?: boolean
}

// Git 统计
interface GitDiffStats {
  filesCount: number
  linesAdded: number
  linesRemoved: number
}

// 代码片段（来自 'diff' 库）
interface StructuredPatchHunk {
  oldStart: number
  oldLines: number
  newStart: number
  newLines: number
  lines: string[]
}

// 常量限制
const MAX_LINES_PER_FILE = 400
```

### 关键代码路径

1. **Hook 实现**（lines 34-110）
   ```typescript
   export function useDiffData(): DiffData {
     const [diffResult, setDiffResult] = useState<GitDiffResult | null>(null)
     const [hunks, setHunks] = useState<Map<string, StructuredPatchHunk[]>>(new Map())
     const [loading, setLoading] = useState(true)
     
     // 数据获取 effect
     useEffect(() => {
       let cancelled = false
       
       async function loadDiffData() {
         try {
           const [statsResult, hunksResult] = await Promise.all([
             fetchGitDiff(),
             fetchGitDiffHunks(),
           ])
           
           if (!cancelled) {
             setDiffResult(statsResult)
             setHunks(hunksResult)
             setLoading(false)
           }
         } catch (_error) {
           if (!cancelled) {
             setDiffResult(null)
             setHunks(new Map())
             setLoading(false)
           }
         }
       }
       
       void loadDiffData()
       return () => { cancelled = true }
     }, [])
     
     // 计算最终数据
     return useMemo(() => {
       if (!diffResult) {
         return { stats: null, files: [], hunks: new Map(), loading }
       }
       
       const { stats, perFileStats } = diffResult
       const files: DiffFile[] = []
       
       for (const [path, fileStats] of perFileStats) {
         const fileHunks = hunks.get(path)
         const isUntracked = fileStats.isUntracked ?? false
         const isLargeFile = !fileStats.isBinary && !isUntracked && !fileHunks
         const totalLines = fileStats.added + fileStats.removed
         const isTruncated = !isLargeFile && !fileStats.isBinary && totalLines > MAX_LINES_PER_FILE
         
         files.push({
           path,
           linesAdded: fileStats.added,
           linesRemoved: fileStats.removed,
           isBinary: fileStats.isBinary,
           isLargeFile,
           isTruncated,
           isUntracked,
         })
       }
       
       files.sort((a, b) => a.path.localeCompare(b.path))
       return { stats, files, hunks, loading: false }
     }, [diffResult, hunks, loading])
   }
   ```

2. **数据获取**（lines 42-72）
   - 使用 `Promise.all` 并行获取统计和 hunks
   - 错误处理：设置空状态
   - 取消处理：检查 `cancelled` 标记

3. **文件分类**（lines 83-104）
   ```typescript
   // 大文件检测
   const isLargeFile = !fileStats.isBinary && !isUntracked && !fileHunks
   
   // 截断检测
   const totalLines = fileStats.added + fileStats.removed
   const isTruncated = !isLargeFile && !fileStats.isBinary && totalLines > MAX_LINES_PER_FILE
   ```

## 依赖与外部交互

### 直接依赖模块

| 模块 | 用途 |
|------|------|
| `diff` | `StructuredPatchHunk` 类型 |
| `gitDiff.ts` | `fetchGitDiff`, `fetchGitDiffHunks` 函数 |

### GitDiff 函数详解

```typescript
// src/utils/gitDiff.ts

// 获取 diff 统计
fetchGitDiff(): Promise<GitDiffResult | null>
// - 使用 git diff --numstat 获取统计
// - 包含未跟踪文件（git ls-files --others）
// - 返回 null 如果不是 git 仓库或在 transient git 状态

// 获取代码片段
fetchGitDiffHunks(): Promise<Map<string, StructuredPatchHunk[]>>
// - 使用 git diff HEAD 获取完整 diff
// - 解析为每文件的 hunks
// - 应用大小限制

interface GitDiffResult {
  stats: GitDiffStats
  perFileStats: Map<string, PerFileStats>
  hunks: Map<string, StructuredPatchHunk[]>
}

interface PerFileStats {
  added: number
  removed: number
  isBinary: boolean
  isUntracked?: boolean
}
```

### 调用方

- `src/components/diff/DiffFileList.tsx` - Diff 文件列表组件
- `src/components/diff/DiffDialog.tsx` - Diff 对话框组件

## 风险、边界与改进建议

### 已知风险

1. **重复获取**
   - 只在挂载时获取一次
   - 如果用户在会话期间修改文件，diff 数据会过时

2. **大仓库性能**
   - 即使有大小限制，大仓库的 git diff 仍可能很慢
   - 没有进度指示

3. **内存使用**
   - hunks 存储在 Map 中，大 diff 可能占用大量内存
   - 没有缓存或 LRU 机制

### 边界情况

1. **非 Git 仓库**
   - `fetchGitDiff()` 返回 null
   - Hook 返回空状态（stats: null, files: []）

2. **Transient Git 状态**
   - 合并、变基等操作期间返回 null
   - 避免显示不完整的变更

3. **空 diff**
   - 如果没有变更，`perFileStats` 为空
   - 返回空文件列表

4. **大量文件**
   - 超过 50 个文件时，`perFileStats` 只包含前 50 个
   - `fetchGitDiffHunks()` 同样限制为 50 个文件

5. **超大文件**
   - 超过 1MB 的文件被跳过（不在 hunks Map 中）
   - 标记为 `isLargeFile: true`

### 改进建议

1. **刷新机制**
   ```typescript
   // 添加手动刷新功能
   return { ..., refresh: () => void loadDiffData() }
   ```

2. **轮询更新**
   ```typescript
   // 定期刷新 diff 数据
   useEffect(() => {
     const interval = setInterval(loadDiffData, 30000)
     return () => clearInterval(interval)
   }, [])
   ```

3. **增量更新**
   ```typescript
   // 只获取变化的文件
   const changedFiles = await getChangedFiles()
   for (const file of changedFiles) {
     const hunk = await fetchSingleFileDiff(file)
     // 更新单个文件
   }
   ```

4. **虚拟化支持**
   ```typescript
   // 对大文件列表使用虚拟化
   const visibleFiles = useMemo(() => 
     files.slice(visibleRange.start, visibleRange.end),
     [files, visibleRange]
   )
   ```

5. **缓存层**
   ```typescript
   // 添加简单的内存缓存
   const cacheKey = `${repoPath}@${headCommit}`
   const cached = diffCache.get(cacheKey)
   if (cached) return cached
   ```

6. **错误恢复**
   ```typescript
   // 添加重试机制
   const loadDiffData = async (retries = 3) => {
     try {
       // ...
     } catch (error) {
       if (retries > 0) {
         await delay(1000)
         return loadDiffData(retries - 1)
       }
       throw error
     }
   }
   ```

7. **分析跟踪**
   ```typescript
   // 记录 diff 加载性能
   const startTime = Date.now()
   const [statsResult, hunksResult] = await Promise.all([...])
   logEvent('tengu_diff_loaded', {
     fileCount: files.length,
     durationMs: Date.now() - startTime
   })
   ```

8. **支持自定义 base**
   ```typescript
   // 允许 diff 对比其他分支
   export function useDiffData(baseRef?: string): DiffData {
     // 使用 git diff ${baseRef} 替代 git diff HEAD
   }
   ```
