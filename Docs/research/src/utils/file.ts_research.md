# file.ts 研究文档

## 场景与职责

`file.ts` 是 Claude Code 的文件系统工具箱，提供跨平台、带缓存、带编码/换行符检测、带安全抽象的通用文件操作函数。它是 `FileEditTool`、配置读写、路径提示、导出路径解析等众多功能的基础依赖。模块设计强调：
- **同步与异步变体并存**：热路径（如 tool 调用）使用 sync，后台任务使用 async。
- **缓存与性能**：通过 `fileReadCache.ts` 避免重复 I/O。
- **原子写入**：`writeFileSyncAndFlush_DEPRECATED` 采用写临时文件 + `renameSync` 的原子替换策略，并保留原文件权限和符号链接。
- **跨平台路径处理**：Windows 大小写不敏感比较、WSL Desktop 路径解析等。

## 功能点目的

### 1. 文件存在性与元数据

- **`pathExists(path)`**: 异步 `stat` 封装，任何错误返回 `false`。
- **`readFileSafe(filepath)`**: 安全读取，失败时 `logError` 并返回 `null`。
- **`getFileModificationTime(filePath)` / `getFileModificationTimeAsync(filePath)`**: 返回 `Math.floor(mtimeMs)`，消除亚毫秒精度差异导致的误报（IDE 文件监视器 touch 文件场景）。

### 2. 编码与换行符处理

- **`detectFileEncoding(filePath)`**: 读取前 4096 字节检测 BOM（`utf16le`、`utf8-with-BOM`），默认 `utf8`。空文件强制 `utf8`（修复 emoji/CJK 写入空文件时的损坏问题）。
- **`detectLineEndings(filePath, encoding)`**: 读取前 4096 字节统计 `\r\n` 与 `\n` 数量，多数者胜，默认 `LF`。
- **`writeTextContent(filePath, content, encoding, endings)`**: 写入时按检测到的换行符风格转换内容（先将现有 `\r\n` 归一化为 `\n`，再按需转回 `\r\n`）。
- **`convertLeadingTabsToSpaces(content)`**: 将每行开头的 tab 替换为两个空格，对无 tab 内容做短路跳过。

### 3. 路径工具

- **`getAbsoluteAndRelativePaths(path)`**: 结合 `expandPath` 和 `relative(getCwd(), ...)` 提供双视角路径。
- **`getDisplayPath(filePath)`**: 优先显示相对路径（若在当前工作目录内），其次显示 `~` 缩写（home 目录内），最后回退绝对路径。
- **`findSimilarFile(filePath)`**: 当文件不存在时，在同目录下查找同名不同扩展名的文件，用于 tool 调用的拼写/扩展名纠错提示。
- **`suggestPathUnderCwd(requestedPath)`**: 检测"漏掉 repo 文件夹"的绝对路径模式。例如用户请求 `/Users/zeeg/src/foobar` 而 cwd 是 `/Users/zeeg/src/currentRepo`，若 `currentRepo/foobar` 存在则返回修正路径。
- **`normalizePathForComparison(filePath)` / `pathsEqual(path1, path2)`**: Windows 下转反斜杠并小写化，实现大小写不敏感比较。

### 4. 行号前缀

- **`isCompactLinePrefixEnabled()`**: 通过 GrowthBook `tengu_compact_line_prefix_killswitch` 控制。默认启用紧凑格式（`N\t`），关闭时使用传统格式（`     N→`）。
- **`addLineNumbers({ content, startLine })`**: 为内容添加 `cat -n` 风格行号。
- **`stripLineNumberPrefix(line)`**: 逆向操作，支持 `→` 和 `\t` 两种前缀。

### 5. 目录与文件大小检查

- **`isDirEmpty(dirPath)`**: 封装 `getFsImplementation().isDirEmptySync`，ENOENT 视为空，其他错误视为非空。
- **`isFileWithinReadSizeLimit(filePath, maxSizeBytes)`**: 默认限制 0.25MB（`MAX_OUTPUT_SIZE`），用于工具侧的文件大小预检。

### 6. 缓存读取

- **`readFileSyncCached(filePath)`**: 首选读取方式，底层使用 `fileReadCache.ts` 单例，按 `mtimeMs` 自动失效，上限 1000 条目 LRU 驱逐。

### 7. 原子文件写入 (`writeFileSyncAndFlush_DEPRECATED`)

- **符号链接透写**：先 `readlinkSync` 检测 symlink，若存在则解析目标并写入目标，同时保留 symlink 本身。
- **临时文件写入**：`targetPath.tmp.${process.pid}.${Date.now()}`。
- **权限保留**：对已有文件 `statSync` 获取 `mode`，写入临时文件后 `chmodSync` 复制权限；新文件支持通过 `options.mode` 设置初始权限。
- **原子替换**：`renameSync(tempPath, targetPath)`。
- **失败回退**：原子写入失败时记录 `tengu_atomic_write_error` 事件，清理临时文件，回退到非原子 `writeFileSync`。

### 8. 桌面路径解析 (`getDesktopPath`)

- macOS: `~/Desktop`
- Windows (WSL): 尝试 `USERPROFILE` -> `/mnt/c/.../Desktop`，若失败则扫描 `/mnt/c/Users/*/Desktop`。
- Linux/其他: `~/Desktop`，不存在则回退 `~`。

## 具体技术实现

### `writeFileSyncAndFlush_DEPRECATED` 流程

```ts
// 1. 解析 symlink
try {
  const linkTarget = fs.readlinkSync(filePath)
  targetPath = isAbsolute(linkTarget) ? linkTarget : resolve(dirname(filePath), linkTarget)
} catch { /* 非 symlink */ }

// 2. 获取现有文件权限
try {
  targetMode = fs.statSync(targetPath).mode
  targetExists = true
} catch (e) {
  if (!isENOENT(e)) throw e
  if (options.mode !== undefined) targetMode = options.mode
}

// 3. 原子写入
try {
  fsWriteFileSync(tempPath, content, { encoding, flush: true, mode: ... })
  if (targetExists && targetMode !== undefined) chmodSync(tempPath, targetMode)
  fs.renameSync(tempPath, targetPath)
} catch (atomicError) {
  // log + 清理 temp + 非原子回退
}
```

### `suggestPathUnderCwd` 算法

```ts
const cwdParentPrefix = cwdParent === sep ? sep : cwdParent + sep
if (!resolvedPath.startsWith(cwdParentPrefix) ||
    resolvedPath.startsWith(cwd + sep) ||
    resolvedPath === cwd) {
  return undefined
}
const relFromParent = relative(cwdParent, resolvedPath)
const correctedPath = join(cwd, relFromParent)
try { await stat(correctedPath); return correctedPath } catch { return undefined }
```

## 关键代码路径与文件引用

- **本文件**: `src/utils/file.ts`
- **文件读取（轻量分支）**: `src/utils/fileRead.ts` (`detectEncodingForResolvedPath`, `detectLineEndingsForString`, `readFileSyncWithMetadata`, `readFileSync`)
- **文件读取缓存**: `src/utils/fileReadCache.ts` (`fileReadCache`)
- **FS 抽象**: `src/utils/fsOperations.ts` (`getFsImplementation`, `safeResolvePath`)
- **路径扩展**: `src/utils/path.js` (`expandPath`)
- **平台检测**: `src/utils/platform.js` (`getPlatform`)
- **错误工具**: `src/utils/errors.js` (`isENOENT`, `isFsInaccessible`)
- **调试日志**: `src/utils/debug.js` (`logForDebugging`)
- **日志错误**: `src/utils/log.js` (`logError`)
- **GrowthBook**: `src/services/analytics/growthbook.js` (`getFeatureValue_CACHED_MAY_BE_STALE`)
- **Analytics**: `src/services/analytics/index.js` (`logEvent`)
- **CWD**: `src/utils/cwd.js` (`getCwd`)
- **主要调用方**:
  - `src/utils/status.tsx`
  - `src/utils/desktopDeepLink.ts`
  - `src/utils/markdownConfigLoader.ts`
  - `src/utils/claudemd.ts`
  - `src/utils/collapseReadSearch.ts`
  - `src/utils/contextSuggestions.ts`
  - `src/utils/attachments.ts`
  - `src/utils/config.ts`
  - `src/utils/fileReadCache.ts`
  - `src/utils/hooks.ts`
  - `src/utils/gitDiff.ts`
  - `src/utils/githubRepoPathMapping.ts`
  - `src/utils/heapDumpService.ts`
  - `src/utils/queryHelpers.ts`
  - `src/utils/fileHistory.ts`
  - `src/utils/diff.ts`
  - `src/utils/logoV2Utils.ts`

## 依赖与外部交互

- **Node 内置**: `fs` (`chmodSync`, `writeFileSync`), `fs/promises` (`realpath`, `stat`), `os` (`homedir`), `path`
- **内部模块**: 如上所列
- **环境变量**: 无直接依赖

## 风险、边界与改进建议

1. **`writeFileSyncAndFlush_DEPRECATED` 的同步阻塞**
   - 函数名已标记 deprecated，但仍是大量配置/工具写入的底层实现。同步 flush 在写入大文件或慢磁盘时会阻塞事件循环。建议：加速迁移到 `fs.promises.writeFile` + async flush，并在工具层提供 async 写入接口。

2. **原子写入的 Windows 兼容性**
   - 注释指出 Windows 下 `renameSync` 会覆盖目标文件，但跨卷移动仍会失败。若临时文件与目标文件不在同一卷（如 `/tmp` 与项目目录），原子性保证失效。建议：将临时文件创建在目标文件同目录下（当前已实现），但需确保该目录可写。

3. **`findSimilarFile` 的返回值仅含文件名**
   - 返回 `firstMatch.name` 而非完整路径，调用方需要自行拼接。若调用方未正确处理，可能导致路径解析错误。建议：返回完整相对路径或同时返回 basename 和 dirname。

4. **`suggestPathUnderCwd` 的误修正风险**
   - 当 `cwdParent` 是根目录（`/`）时，前缀匹配极为宽松，任何以 `/` 开头的绝对路径都可能被尝试修正。虽然最终会通过 `stat` 验证，但在存在大量同名子目录时可能给出意外建议。建议：增加路径相似度评分（如 Levenshtein 距离），优先推荐最接近的路径。

5. **`fileReadCache` 的循环依赖风险**
   - `fileReadCache.ts` 导入了 `file.ts` 的 `detectFileEncoding`，而 `file.ts` 又使用 `fileReadCache`。当前通过 `fileRead.ts` 的独立拆分已缓解，但 `detectFileEncoding` 仍位于 `file.ts` 中。建议：将编码检测完全下沉到 `fileRead.ts`，彻底切断循环。

6. **`getDesktopPath` 在 WSL 中的扫描开销**
   - WSL fallback 会扫描 `/mnt/c/Users` 下所有目录。在用户数众多的共享机器上可能产生数十到数百次 `existsSync` 调用。建议：缓存结果或优先使用 `wslpath`/`cmd.exe` 查询注册表。

7. **行号前缀的国际化假设**
   - `addLineNumbers` 和 `stripLineNumberPrefix` 假设内容以 `\n` 分隔。若传入字符串使用 `\r\n` 且未预先归一化，行号计算可能偏移。建议：在 `addLineNumbers` 入口统一做 `\r\n` -> `\n` 转换。
