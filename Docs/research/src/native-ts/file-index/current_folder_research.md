# 研究文档：src/native-ts/file-index

> 研究范围：代码、脚本、配置、测试及必要实现上下文  
> 目标对象：`src/native-ts/file-index/index.ts` 及其上下游调用链  
> 文档日期：2026-03-31

---

## 1. 场景与职责

`src/native-ts/file-index` 是 `vendor/file-index-src`（基于 Rust + NAPI 的 nucleo 模糊搜索模块）的**纯 TypeScript 移植版**。它属于 `src/native-ts` 三大零外部运行时依赖的算法模块之一（另两个为 `color-diff` 语法高亮/`yoga-layout` Flexbox 引擎）。

**核心职责**：为 Claude Code 的交互式输入提供**高性能的本地文件路径模糊搜索索引**。具体包括：
- 接收并去重大量文件路径（典型场景 27 万+ 条）。
- 在毫秒级时间内响应用户的模糊查询（如 `@src/hooks` 或 Quick Open 的 `ctrl+shift+p`）。
- 以 nucleo/fzf-v2 风格的评分规则对结果排序，使最相关文件排在最前。
- 通过时间片分块（chunked yield）避免大索引构建阻塞主线程事件循环。

**设计目标**：移除原生 Rust NAPI 依赖，实现跨平台（包括 Windows CI、WSL、嵌入式 bun 构建）的纯 JS/TS 可移植性，同时保持与旧 Rust 模块一致的 API 和评分行为。

---

## 2. 功能点目的

| 功能点 | 目的 | 对应 API |
|--------|------|----------|
| **索引构建** | 将文件路径列表转换为可搜索的内部结构（小写缓存、字符位图、长度数组） | `loadFromFileList()` / `loadFromFileListAsync()` |
| **模糊搜索** | 根据用户输入返回前 N 个最匹配的文件路径 | `search(query, limit)` |
| **空查询兜底** | 用户未输入时返回顶层目录/文件片段，提供即时反馈 | `computeTopLevelEntries()` |
| **异步分块** | 大列表（>10k）构建时定期 `yieldToEventLoop`，保证 UI 不卡顿 | `buildAsync()` + `CHUNK_MS` |
| **渐进查询** | 异步构建过程中，已处理的前缀即可被搜索，实现“边建边搜” | `readyCount` 机制 |

---

## 3. 具体技术实现

### 3.1 关键数据结构

```ts
export class FileIndex {
  private paths: string[] = []           // 原始路径（保留大小写）
  private lowerPaths: string[] = []      // 小写路径（大小写不敏感搜索用）
  private charBits: Int32Array = new Int32Array(0)   // 每路径的 a-z 位图
  private pathLens: Uint16Array = new Uint16Array(0) // 每路径长度
  private topLevelCache: SearchResult[] | null = null
  private readyCount = 0                 // 异步构建中已就绪的路径数
}
```

- **`charBits`**：26 位位图，每个 bit 代表路径中是否出现对应小写字母（`a=bit0`, `b=bit1`, ..., `z=bit25`）。搜索时若 `(charBits[i] & needleBitmap) !== needleBitmap`，可立即排除该路径。
- **`posBuf`**：全局复用的 `Int32Array(MAX_QUERY_LEN)`，记录 needle 每个字符在 haystack 中的匹配位置，避免搜索时重复分配。

### 3.2 搜索算法流程（`search` 方法）

1. **Smart Case 判定**：
   - 查询全小写 → 大小写不敏感（使用 `lowerPaths`）。
   - 查询含大写 → 大小写敏感（使用原始 `paths`）。

2. **Needle 位图构建**：遍历查询字符，计算 `needleBitmap`（仅对 `a-z` 有效）。

3. **线性扫描 + 多级剪枝**：
   - **O(1) 位图剪枝**：`charBits[i] & needleBitmap !== needleBitmap` 则跳过。
   - **Fused `indexOf` 扫描**：利用引擎级 SIMD 加速的 `indexOf` 找到每个字符的最早匹配位置，同时计算：
     - `consecBonus`：连续字符奖励（`BONUS_CONSECUTIVE = 4`）。
     - `gapPenalty`：间隔惩罚（`PENALTY_GAP_START = 3` + `PENALTY_GAP_EXTENSION = 1` 每字符）。
   - **Gap-bound 剪枝**：若当前 top-K 阈值已知，且 `scoreCeiling + consecBonus - gapPenalty <= threshold`，则跳过边界评分。
   - **边界/驼峰评分**：`scoreBonusAt()` 检查匹配位置前的字符，对以下情况加分：
     - 路径起始（`BONUS_FIRST_CHAR = 8`）
     - 分隔符后 `/ \ - _ . space`（`BONUS_BOUNDARY = 8`）
     - 小写后接大写（camelCase， `BONUS_CAMEL = 6`）
   - **长度归一化**：`+ max(0, 32 - (hLen >> 2))`，短路径获得轻微优势。

4. **Top-K 维护**：
   - 维护一个按 `fuzzScore` 升序的数组 `topK`（大小不超过 `limit`）。
   - 填满后通过二分插入 + `shift()` 更新，均摊 O(log limit) 每命中项。

5. **最终分数映射**：
   - `positionScore = i / matchCount`（0.0 为最佳）。
   - 若路径包含 `"test"`，则 `finalScore = min(positionScore * 1.05, 1.0)`，轻微降低测试文件排名。

### 3.3 异步分块构建（`loadFromFileListAsync`）

```ts
const CHUNK_MS = 4
```

- **两阶段分块**：
  1. **去重阶段**：遍历 `fileList`，每 256 项检查一次耗时，超 4ms 则 `yieldToEventLoop()`。
  2. **索引阶段**：调用 `resetArrays()` 后，逐路径执行 `indexPath()`（生成小写+位图），同样每 256 项检查耗时。
- **渐进查询标记**：
  - 第一个分块完成后调用 `markQueryable()`，外部可立即对 `readyCount` 前缀发起搜索。
  - 全部完成后再次 `markQueryable()` 并更新 `readyCount = paths.length`。

### 3.4 评分常量（nucleo/fzf-v2 近似）

| 常量 | 值 | 含义 |
|------|-----|------|
| `SCORE_MATCH` | 16 | 每个匹配字符基础分 |
| `BONUS_BOUNDARY` | 8 | 边界匹配奖励 |
| `BONUS_CAMEL` | 6 | 驼峰边界奖励 |
| `BONUS_CONSECUTIVE` | 4 | 连续字符奖励 |
| `BONUS_FIRST_CHAR` | 8 | 首字符匹配奖励 |
| `PENALTY_GAP_START` | 3 | 间隔起始惩罚 |
| `PENALTY_GAP_EXTENSION` | 1 | 间隔每字符额外惩罚 |

> 注意：内部 `fuzzScore` 越高越好；对外返回的 `score` 已归一化为 `0.0~1.0`（越低越好），与 nucleo 语义一致。

---

## 4. 关键代码路径与文件引用

### 4.1 模块自身

| 文件 | 行数 | 说明 |
|------|------|------|
| `src/native-ts/file-index/index.ts` | 370 | 唯一实现文件，导出 `FileIndex`、`SearchResult`、`yieldToEventLoop`、`CHUNK_MS` |

### 4.2 上游调用方（谁使用 file-index）

```
src/native-ts/file-index/index.ts
    │
    ├──► src/hooks/fileSuggestions.ts
    │       ├── getFileIndex() → new FileIndex()
    │       ├── getPathsForSuggestions() → index.loadFromFileListAsync()
    │       ├── findMatchingFiles() → fileIndex.search()
    │       └── getDirectoryNamesAsync() → 复用 CHUNK_MS / yieldToEventLoop
    │
    ├──► src/hooks/useTypeahead.tsx
    │       └── onIndexBuildComplete (signal) → 索引完成后重搜以升级 partial → full
    │
    ├──► src/components/QuickOpenDialog.tsx
    │       └── generateFileSuggestions(q, true) → Quick Open 弹窗
    │
    ├──► src/hooks/unifiedSuggestions.ts
    │       └── generateFileSuggestions() → 与 agent/MCP 建议统一排序
    │
    └──► src/commands/clear/caches.ts
            └── clearFileSuggestionCaches() → 重置 fileIndex 单例与所有签名缓存
```

### 4.3 下游被调用方（fileSuggestions 依赖链）

`src/hooks/fileSuggestions.ts` 作为 `FileIndex` 的主要包装层，其依赖如下：

| 依赖模块 | 用途 |
|----------|------|
| `src/utils/ripgrep.ts` | 非 git 仓库时回退到 `rg --files` 获取文件列表 |
| `src/utils/git.ts` | `findGitRoot()` / `gitExe()` 检测仓库并执行 `git ls-files` |
| `src/utils/markdownConfigLoader.ts` | `CLAUDE_CONFIG_DIRECTORIES` / `loadMarkdownFilesForSubdir()` 加载 `.claude/` 下的配置 markdown 文件 |
| `src/utils/settings/settings.ts` | `getInitialSettings()` 读取 `respectGitignore` 配置 |
| `src/utils/signal.ts` | `createSignal()` 实现 `indexBuildComplete` 事件 |
| `src/utils/hooks.ts` | `executeFileSuggestionCommand()` 支持用户自定义文件建议命令 |
| `ignore` (npm) | 解析 `.ignore` / `.rgignore` 过滤规则 |

---

## 5. 依赖与外部交互

### 5.1 运行时依赖

`src/native-ts/file-index/index.ts` **零外部运行时依赖**，仅使用：
- TypeScript 内置类型
- 引擎原生 API：`performance.now()`、`setImmediate`
- 标准 TypedArray：`Int32Array`、`Uint16Array`

### 5.2 与 fileSuggestions 的交互契约

| 契约项 | 说明 |
|--------|------|
| **去重** | `loadFromFileList` 内部使用 `Set<string>` 去重并过滤空字符串 |
| **渐进查询** | `readyCount` 字段（虽未导出类型，但被 `search()` 内部读取）使外部可在异步构建期间获得部分结果 |
| **缓存签名** | `fileSuggestions.ts` 维护 `loadedTrackedSignature` 和 `loadedMergedSignature`，避免相同路径列表重复重建索引 |
| **事件通知** | `indexBuildComplete` Signal 在索引构建完成后触发，`useTypeahead.tsx` 订阅该信号以刷新建议列表 |

### 5.3 与 Quick Open / Typeahead 的交互

- **Quick Open** (`ctrl+shift+p`)：直接调用 `generateFileSuggestions(query, showOnEmpty=true)`，结果经 `highlightMatch` 高亮后展示，并异步读取选中文件前 20 行作为预览。
- **Typeahead @ 提及**：`useTypeahead.tsx` 在检测到 `@` 或路径字符时，通过 `generateUnifiedSuggestions()` 间接调用 `generateFileSuggestions()`，50ms debounce 后更新下拉建议。

---

## 6. 风险、边界与改进建议

### 6.1 已知边界与限制

| 边界 | 影响 | 代码位置 |
|------|------|----------|
| **最大查询长度 64** | 超长查询被静默截断，可能导致匹配行为与预期不符 | `MAX_QUERY_LEN = 64` |
| **位图仅覆盖 a-z** | 非 ASCII 字符（中文、带重音符号、数字）无法通过位图预过滤排除，所有含这些字符的路径都需进入 `indexOf` 扫描 | `charBits` 构建逻辑 |
| **无增量更新** | 文件增删改需重建整个索引；虽然 `fileSuggestions` 有签名缓存可跳过未变化列表，但变化时仍需全量重算位图和小写缓存 | `buildIndex()` |
| **主线程执行** | 搜索算法虽经剪枝优化，但仍在主线程运行；极端大仓库（>30万文件）+ 宽泛查询（如单字母 `a`）时可能产生 10ms+ 的同步阻塞 | `search()` |
| **Test 惩罚硬编码** | `"test"` 子串惩罚是写死的，无法通过配置关闭或自定义 | `path.includes('test')` |
| **无单元测试覆盖** | 仓库中未找到直接测试 `file-index` 或 `fileSuggestions` 的测试文件，算法回归风险较高 | 全局搜索 `.test.ts`/`.spec.ts` |

### 6.2 潜在风险

1. **readyCount 竞态**：`buildAsync` 在 `await yieldToEventLoop()` 之前更新 `readyCount`，但 `search()` 与构建循环共享同一线程，实际竞态窗口极小；若未来迁移至 Worker，需显式同步。
2. **签名哈希碰撞**：`pathListSignature()` 使用 FNV-1a 变体并采样每 500 个路径，中间文件重命名可能恰好落在采样间隙，导致缓存未失效（注释已承认此权衡，5s 刷新 floor 最终会覆盖）。
3. **ripgrep 回退超时**：非 git 仓库时依赖 `ripGrep()`，WSL 下默认 60s 超时，大仓库可能触发 `RipgrepTimeoutError`。

### 6.3 改进建议

| 优先级 | 建议 | 预期收益 |
|--------|------|----------|
| **高** | 添加 `file-index` 核心算法的单元测试（位图过滤、评分边界、top-K 排序、空查询、smart case） | 防止回归，支持未来重构 |
| **高** | 将 `search()` 迁移至 Web Worker 或 Node Worker Threads | 彻底消除大索引搜索对主线程的阻塞 |
| **中** | 扩展位图至数字或常见非 ASCII 字符范围，或引入二级过滤器 | 提升含数字/中文路径的搜索效率 |
| **中** | 支持增量索引更新（`addPaths` / `removePaths` API） | 避免文件小变更时的全量重建 |
| **低** | 将 `"test"` 惩罚规则外化为配置项或启发式策略 | 提升不同项目（如测试框架仓库）的搜索体验 |
| **低** | 对 `computeTopLevelEntries` 的结果也应用模糊评分，而非仅按长度+字母序 | 空查询时的建议相关性更高 |

---

## 7. 附录：调用链速查

### 7.1 文件建议完整调用链

```
用户输入 @foo
    │
    ▼
src/hooks/useTypeahead.tsx
    ├── startBackgroundCacheRefresh() ──► src/hooks/fileSuggestions.ts
    │       ├── getFilesUsingGit() ──► git ls-files (优先)
    │       ├── getProjectFiles() ──► ripGrep() (回退)
    │       ├── getClaudeConfigFiles() ──► .claude/ markdown
    │       └── getPathsForSuggestions()
    │               └── fileIndex.loadFromFileListAsync(allPaths)
    │
    ├── generateUnifiedSuggestions() ──► src/hooks/unifiedSuggestions.ts
    │       └── generateFileSuggestions("foo")
    │               └── findMatchingFiles(fileIndex, "foo")
    │                       └── fileIndex.search("foo", 15)
    │
    └── onIndexBuildComplete → 重搜以升级 partial → full
```

### 7.2 Quick Open 调用链

```
Ctrl+Shift+P
    │
    ▼
src/components/QuickOpenDialog.tsx
    └── generateFileSuggestions(query, true)
            └── src/hooks/fileSuggestions.ts → FileIndex.search()
```
