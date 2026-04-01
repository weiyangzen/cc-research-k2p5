# Release Notes Command 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`release-notes` 命令是 Claude Code CLI 的内置本地命令，用于向用户展示产品更新日志（changelog）。该命令具有以下核心职责：

1. **版本更新感知**：在应用启动时检测是否有新版本发布，并向用户展示更新内容
2. **用户主动查询**：允许用户通过 `/release-notes` 命令随时查看更新日志
3. **桥接安全支持**：支持通过 Remote Control Bridge（移动端/网页端）执行
4. **离线缓存支持**：支持离线环境下展示缓存的更新日志

### 1.2 使用场景

| 场景 | 触发方式 | 行为 |
|------|----------|------|
| 启动时自动检测 | `setup.ts` 调用 `checkForReleaseNotes()` | 异步获取更新日志，如有新版本则在 Logo 界面展示 |
| 用户主动查询 | `/release-notes` 命令 | 立即展示所有版本更新日志 |
| 桥接远程执行 | 移动端/网页端发送命令 | 通过 `BRIDGE_SAFE_COMMANDS` 白名单允许执行 |
| 离线环境 | 无网络连接时 | 展示本地缓存的更新日志 |

### 1.3 架构位置

```
┌─────────────────────────────────────────────────────────────┐
│                         用户界面层                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │ LogoV2.tsx   │  │ /release-notes│  │  Remote Bridge   │  │
│  │ (启动展示)    │  │   命令执行     │  │   (移动端)        │  │
│  └──────┬───────┘  └──────┬───────┘  └────────┬─────────┘  │
└─────────┼─────────────────┼───────────────────┼────────────┘
          │                 │                   │
          └─────────────────┼───────────────────┘
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                      核心逻辑层                               │
│              src/utils/releaseNotes.ts                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │  网络获取     │  │  缓存管理     │  │   版本解析        │  │
│  │fetchAndStore │  │getStored/    │  │  parseChangelog  │  │
│  │  Changelog() │  │  save        │  │                  │  │
│  └──────────────┘  └──────────────┘  └──────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                      数据存储层                               │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  文件系统: ~/.claude/cache/changelog.md               │  │
│  │  内存缓存: changelogMemoryCache (运行时)              │  │
│  │  配置记录: lastReleaseNotesSeen, changelogLastFetched │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 核心功能模块

#### 2.1.1 启动时版本检测 (`checkForReleaseNotes`)
- **目的**：在用户启动应用时，检测自上次查看以来是否有新版本发布
- **触发位置**：`src/setup.ts:387`
- **返回值**：`{ hasReleaseNotes: boolean; releaseNotes: string[] }`
- **特殊处理**：
  - Ant 内部构建使用 `MACRO.VERSION_CHANGELOG`（构建时注入）
  - 外部用户使用 GitHub 上的公开 changelog

#### 2.1.2 主动查询命令 (`/release-notes`)
- **目的**：用户可随时查看完整更新日志
- **实现文件**：`src/commands/release-notes/release-notes.ts`
- **特点**：
  - 支持非交互式模式 (`supportsNonInteractive: true`)
  - 500ms 超时机制，优先展示最新内容
  - 失败时回退到缓存内容
  - 无缓存时展示 GitHub 链接

#### 2.1.3 缓存管理
- **目的**：支持离线查看，减少网络依赖
- **存储位置**：`~/.claude/cache/changelog.md`
- **内存缓存**：`changelogMemoryCache` 变量
- **迁移逻辑**：从旧版 config 存储迁移到文件存储 (`migrateChangelogFromConfig`)

### 2.2 用户类型差异化处理

```typescript
// Ant 内部构建 (USER_TYPE === 'ant')
if (process.env.USER_TYPE === 'ant') {
  const changelog = MACRO.VERSION_CHANGELOG  // 构建时注入
  // 直接使用内部 commit 记录
}

// 外部用户
const cachedChangelog = await getStoredChangelog()  // 从 GitHub 获取
```

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 命令执行流程

```typescript
// src/commands/release-notes/release-notes.ts
export async function call(): Promise<LocalCommandResult> {
  // 1. 尝试获取最新 changelog（500ms 超时）
  let freshNotes: Array<[string, string[]]> = []
  try {
    const timeoutPromise = new Promise<void>((_, reject) => {
      setTimeout(rej => rej(new Error('Timeout')), 500, reject)
    })
    await Promise.race([fetchAndStoreChangelog(), timeoutPromise])
    freshNotes = getAllReleaseNotes(await getStoredChangelog())
  } catch {
    // 获取失败或超时，使用缓存
  }

  // 2. 优先使用新获取的内容
  if (freshNotes.length > 0) {
    return { type: 'text', value: formatReleaseNotes(freshNotes) }
  }

  // 3. 回退到缓存
  const cachedNotes = getAllReleaseNotes(await getStoredChangelog())
  if (cachedNotes.length > 0) {
    return { type: 'text', value: formatReleaseNotes(cachedNotes) }
  }

  // 4. 无可用内容，展示链接
  return {
    type: 'text',
    value: `See the full changelog at: ${CHANGELOG_URL}`,
  }
}
```

#### 3.1.2 启动时检测流程

```typescript
// src/setup.ts:386-393
if (!isBareMode()) {
  const { hasReleaseNotes } = await checkForReleaseNotes(
    getGlobalConfig().lastReleaseNotesSeen,
  )
  if (hasReleaseNotes) {
    await getRecentActivity()  // 预加载活动数据
  }
}
```

#### 3.1.3 Changelog 获取与存储流程

```typescript
// src/utils/releaseNotes.ts:82-119
export async function fetchAndStoreChangelog(): Promise<void> {
  // 1. 检查非交互式模式
  if (getIsNonInteractiveSession()) return
  
  // 2. 检查隐私设置（仅允许必要流量）
  if (isEssentialTrafficOnly()) return
  
  // 3. 从 GitHub 获取
  const response = await axios.get(RAW_CHANGELOG_URL)
  
  // 4. 内容未变化则跳过写入
  if (response.data === changelogMemoryCache) return
  
  // 5. 写入缓存文件
  await writeFile(cachePath, changelogContent, { encoding: 'utf-8' })
  changelogMemoryCache = changelogContent
  
  // 6. 更新配置时间戳
  saveGlobalConfig(current => ({
    ...current,
    changelogLastFetched: Date.now(),
  }))
}
```

### 3.2 数据结构

#### 3.2.1 配置类型定义

```typescript
// src/utils/config.ts:201-206
interface GlobalConfig {
  // 上次查看 release notes 的版本
  lastReleaseNotesSeen?: string
  // 上次获取 changelog 的时间戳
  changelogLastFetched?: number
  // @deprecated 已迁移到文件存储
  cachedChangelog?: string
}
```

#### 3.2.2 Changelog 解析结果

```typescript
// src/utils/releaseNotes.ts:156-196
export function parseChangelog(content: string): Record<string, string[]> {
  // 返回格式: { "1.2.3": ["feature 1", "bugfix 2", ...], ... }
  const releaseNotes: Record<string, string[]> = {}
  
  // 按 ## 标题分割（版本号）
  const sections = content.split(/^## /gm).slice(1)
  
  for (const section of sections) {
    const lines = section.trim().split('\n')
    const version = lines[0].split(' - ')[0]?.trim()  // 提取版本号
    
    // 提取 bullet points (- 开头的行)
    const notes = lines
      .slice(1)
      .filter(line => line.trim().startsWith('- '))
      .map(line => line.trim().substring(2).trim())
    
    releaseNotes[version] = notes
  }
  
  return releaseNotes
}
```

#### 3.2.3 命令返回类型

```typescript
// src/types/command.ts:16-23
type LocalCommandResult =
  | { type: 'text'; value: string }
  | { type: 'compact'; compactionResult: CompactionResult; displayText?: string }
  | { type: 'skip' }
```

### 3.3 协议与接口

#### 3.3.1 网络协议

| 配置项 | 值 |
|--------|-----|
| Changelog URL (Web) | `https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md` |
| Raw Changelog URL | `https://raw.githubusercontent.com/anthropics/claude-code/refs/heads/main/CHANGELOG.md` |
| HTTP 客户端 | axios |
| 超时设置 | 500ms (命令执行时) |

#### 3.3.2 文件系统协议

| 项目 | 路径 |
|------|------|
| 缓存文件 | `~/.claude/cache/changelog.md` |
| 获取函数 | `getClaudeConfigHomeDir()` |

### 3.4 命令配置

```typescript
// src/commands/release-notes/index.ts
const releaseNotes: Command = {
  description: 'View release notes',
  name: 'release-notes',
  type: 'local',
  supportsNonInteractive: true,  // 支持非交互式模式
  load: () => import('./release-notes.js'),  // 懒加载
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件路径 | 职责 | 关键导出 |
|----------|------|----------|
| `src/commands/release-notes/index.ts` | 命令定义与配置 | `releaseNotes` 命令对象 |
| `src/commands/release-notes/release-notes.ts` | 命令执行逻辑 | `call()` 函数 |
| `src/utils/releaseNotes.ts` | 核心工具函数 | `fetchAndStoreChangelog`, `getAllReleaseNotes`, `checkForReleaseNotes`, `parseChangelog` |
| `src/utils/logoV2Utils.ts` | Logo 界面工具 | `getRecentReleaseNotesSync`, `formatReleaseNoteForDisplay` |
| `src/components/LogoV2/feedConfigs.tsx` | Feed 配置 | `createWhatsNewFeed()` |
| `src/components/LogoV2/LogoV2.tsx` | Logo 组件 | 启动时展示 release notes |

### 4.2 调用关系图

```
src/commands/release-notes/index.ts
    │
    ▼
src/commands/release-notes/release-notes.ts ─────┐
    │                                            │
    ▼                                            │
src/utils/releaseNotes.ts ◄──────────────────────┤
    │                                            │
    ├──► fetchAndStoreChangelog() ──► axios.get(RAW_CHANGELOG_URL)
    │
    ├──► getStoredChangelog() ──► ~/.claude/cache/changelog.md
    │
    ├──► getAllReleaseNotes() ──► parseChangelog()
    │
    ├──► checkForReleaseNotes() ──► getRecentReleaseNotes()
    │
    └──► checkForReleaseNotesSync() (同步版本)

src/setup.ts ──► checkForReleaseNotes() ──► getRecentActivity()

src/components/LogoV2/LogoV2.tsx
    │
    ├──► checkForReleaseNotesSync() ──► 检测是否有新版本
    │
    ├──► getRecentReleaseNotesSync() ──► 获取最近更新
    │
    └──► createWhatsNewFeed() ──► 渲染 Feed

src/utils/logoV2Utils.ts
    │
    ├──► getRecentReleaseNotesSync()
    │
    └──► formatReleaseNoteForDisplay()

src/commands.ts
    │
    ├──► import releaseNotes from './commands/release-notes/index.js'
    │
    └──► BRIDGE_SAFE_COMMANDS.add(releaseNotes)  // 桥接安全
```

### 4.3 配置迁移路径

```
// 旧版本 (config 存储)
GlobalConfig.cachedChangelog: string

// 新版本 (文件存储)
~/.claude/cache/changelog.md

// 迁移函数
migrateChangelogFromConfig(): void
  ├──► 读取 config.cachedChangelog
  ├──► 写入 ~/.claude/cache/changelog.md
  └──► 删除 config.cachedChangelog
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 模块 | 用途 |
|------|------|
| `src/utils/config.ts` | 读写 `lastReleaseNotesSeen`, `changelogLastFetched` |
| `src/utils/envUtils.ts` | `getClaudeConfigHomeDir()` 获取配置目录 |
| `src/utils/privacyLevel.ts` | `isEssentialTrafficOnly()` 隐私检查 |
| `src/utils/semver.ts` | `gt()`, `coerce()` 版本比较 |
| `src/utils/format.ts` | `truncate()` 文本截断 |
| `src/utils/log.ts` | `logError()` 错误日志 |
| `src/utils/errors.ts` | `toError()` 错误处理 |
| `src/bootstrap/state.ts` | `getIsNonInteractiveSession()` |

### 5.2 外部依赖

| 包名 | 用途 |
|------|------|
| `axios` | HTTP 请求获取 changelog |
| `semver` | 版本号解析与比较 |
| `fs/promises` | 文件读写操作 |

### 5.3 环境变量依赖

| 变量 | 用途 |
|------|------|
| `USER_TYPE` | 区分 Ant 内部构建 (`'ant'`) 和外部用户 |
| `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` | 禁用非必要网络流量 |
| `DISABLE_TELEMETRY` | 禁用遥测（也影响 release notes 获取） |
| `MACRO.VERSION` | 当前应用版本 |
| `MACRO.VERSION_CHANGELOG` | Ant 构建时注入的 changelog |

### 5.4 桥接安全集成

```typescript
// src/commands.ts:651-660
export const BRIDGE_SAFE_COMMANDS: Set<Command> = new Set(
  [
    compact,
    clear,
    cost,
    summary,
    releaseNotes,  // <-- 允许移动端执行
    files,
  ].filter((c): c is Command => c !== null),
)
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 网络超时风险
- **问题**：`fetchAndStoreChangelog()` 在命令执行时有 500ms 硬编码超时
- **影响**：网络缓慢时可能频繁回退到缓存
- **代码位置**：`src/commands/release-notes/release-notes.ts:24-26`

#### 6.1.2 隐私模式下的静默失败
- **问题**：`isEssentialTrafficOnly()` 为 true 时，函数直接返回，无用户提示
- **影响**：用户可能困惑为何看不到更新日志
- **代码位置**：`src/utils/releaseNotes.ts:88-91`

#### 6.1.3 版本解析容错性
- **问题**：`parseChangelog()` 使用简单的字符串分割，对格式变化敏感
- **影响**：CHANGELOG.md 格式变更可能导致解析失败
- **缓解**：有 try-catch 包裹，失败时返回空对象

#### 6.1.4 缓存污染风险
- **问题**：内存缓存 `changelogMemoryCache` 无过期机制
- **影响**：长时间运行的进程可能展示过时的缓存内容

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| 首次启动（无缓存） | 展示 GitHub 链接 |
| 网络完全不可用 | 展示缓存内容或链接 |
| 隐私模式开启 | 跳过网络获取，使用缓存 |
| 非交互式模式 | 跳过网络获取 |
| Ant 构建 | 使用 `MACRO.VERSION_CHANGELOG`，不依赖网络 |
| 版本号解析失败 | 返回空数组（通过 try-catch） |
| Changelog 格式异常 | 返回空对象（通过 try-catch） |

### 6.3 改进建议

#### 6.3.1 可配置的超时时间
```typescript
// 建议：允许通过环境变量配置超时
const FETCH_TIMEOUT = parseInt(process.env.CLAUDE_CODE_CHANGELOG_TIMEOUT || '500', 10)
```

#### 6.3.2 隐私模式提示
```typescript
// 建议：在隐私模式下给用户明确提示
if (isEssentialTrafficOnly()) {
  return { 
    type: 'text', 
    value: 'Release notes fetching disabled in essential-traffic mode. ' +
           `See ${CHANGELOG_URL} for updates.` 
  }
}
```

#### 6.3.3 缓存过期机制
```typescript
// 建议：添加缓存过期检查
const CACHE_MAX_AGE_MS = 24 * 60 * 60 * 1000 // 24小时
const isCacheStale = (lastFetched: number) => 
  Date.now() - lastFetched > CACHE_MAX_AGE_MS
```

#### 6.3.4 错误详情展示
```typescript
// 建议：在调试模式下展示详细错误
} catch (error) {
  if (isDebugMode()) {
    return { 
      type: 'text', 
      value: `Failed to fetch release notes: ${errorMessage(error)}` 
    }
  }
  // 回退到缓存...
}
```

#### 6.3.5 增量更新支持
当前实现每次获取完整的 CHANGELOG.md（约 100KB+），建议：
- 使用 ETag 或 If-Modified-Since 实现条件请求
- 或使用 GitHub API 获取特定版本范围的 release notes

### 6.4 测试建议

当前代码库中未发现针对 release-notes 的单元测试。建议添加：

1. **解析器测试**：测试各种 changelog 格式
2. **缓存逻辑测试**：测试缓存命中/未命中/过期场景
3. **网络失败测试**：测试超时和错误处理
4. **版本比较测试**：测试 semver 比较逻辑

---

## 附录：关键代码片段

### A.1 命令格式化输出

```typescript
// src/commands/release-notes/release-notes.ts:9-17
function formatReleaseNotes(notes: Array<[string, string[]]>): string {
  return notes
    .map(([version, notes]) => {
      const header = `Version ${version}:`
      const bulletPoints = notes.map(note => `· ${note}`).join('\n')
      return `${header}\n${bulletPoints}`
    })
    .join('\n\n')
}
```

### A.2 版本过滤逻辑

```typescript
// src/utils/releaseNotes.ts:207-240
export function getRecentReleaseNotes(
  currentVersion: string,
  previousVersion: string | null | undefined,
  changelogContent: string = getStoredChangelogFromMemory(),
): string[] {
  const releaseNotes = parseChangelog(changelogContent)
  
  // 使用 semver coerce 处理带 SHA 的版本号
  const baseCurrentVersion = coerce(currentVersion)
  const basePreviousVersion = previousVersion ? coerce(previousVersion) : null
  
  if (!basePreviousVersion || gt(baseCurrentVersion.version, basePreviousVersion.version)) {
    return Object.entries(releaseNotes)
      .filter(([version]) => gt(version, basePreviousVersion.version))
      .sort(([a], [b]) => (gt(a, b) ? -1 : 1))  // 最新版本优先
      .flatMap(([_, notes]) => notes)
      .slice(0, MAX_RELEASE_NOTES_SHOWN)  // 最多展示 5 条
  }
  
  return []
}
```

### A.3 内存缓存模式

```typescript
// src/utils/releaseNotes.ts:41-48
let changelogMemoryCache: string | null = null

/** @internal exported for tests */
export function _resetChangelogCacheForTesting(): void {
  changelogMemoryCache = null
}

// 同步读取（用于 React 渲染路径）
export function getStoredChangelogFromMemory(): string {
  return changelogMemoryCache ?? ''
}
```

---

*文档生成时间：2026-03-31*
*研究范围：src/commands/release-notes/*, src/utils/releaseNotes.ts, 及相关依赖
