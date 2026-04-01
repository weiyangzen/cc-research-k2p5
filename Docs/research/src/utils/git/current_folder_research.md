# src/utils/git/ 目录深度研究

## 1. 场景与职责

`src/utils/git/` 目录包含三个核心模块，为 Claude Code CLI 提供**无子进程依赖的 Git 状态读取能力**和 **Git 忽略文件管理能力**。

### 1.1 核心定位

| 模块 | 核心职责 | 设计目标 |
|------|----------|----------|
| `gitConfigParser.ts` | 轻量级 `.git/config` 文件解析器 | 避免调用 `git config` 子进程，直接读取解析配置文件 |
| `gitFilesystem.ts` | 基于文件系统的 Git 状态读取 | 零子进程开销的 HEAD、分支、Remote URL、SHA 读取 |
| `gitignore.ts` | Git 忽略文件管理 | 检查路径是否被 gitignore，管理全局 gitignore |

### 1.2 解决的问题

1. **性能优化**：传统 Git 操作需要频繁调用 `git` 子进程（每个命令约 50-100ms），通过直接读取 `.git/` 目录下的文件，将常用操作降至毫秒级
2. **缓存一致性**：`GitFileWatcher` 使用 `fs.watchFile` 监听关键文件变更，实现分支/SHA/Remote URL 的内存缓存
3. **Worktree/Submodule 支持**：正确处理 Git worktree 和子模块的特殊 `.git` 文件结构
4. **安全边界**：对所有从 `.git/` 读取的引用名称进行安全校验，防止路径遍历和命令注入

### 1.3 与主模块 git.ts 的关系

```
src/utils/git.ts (主模块，对外暴露 API)
    ├── 导入 gitFilesystem.ts 的缓存读取函数
    ├── 导入 gitConfigParser.ts 解析配置
    └── 组合文件系统读取 + 子进程命令执行

src/utils/git/ (底层实现)
    ├── gitFilesystem.ts (文件系统级 Git 读取)
    ├── gitConfigParser.ts (配置解析)
    └── gitignore.ts (忽略规则管理)
```

---

## 2. 功能点目的

### 2.1 gitConfigParser.ts

**目的**：直接解析 `.git/config` 文件，获取特定配置值。

**关键功能**：
- `parseGitConfigValue(gitDir, section, subsection, key)`: 异步读取并解析配置值
- `parseConfigString(config, section, subsection, key)`: 内存字符串解析（用于测试）

**解析规范**（已对照 Git 源码验证）：
- Section 名称：大小写不敏感，允许字母数字和连字符
- Subsection 名称（引号内）：大小写敏感，支持 `\\` 和 `\"` 转义
- Key 名称：大小写不敏感，允许字母数字和连字符
- Value：支持可选引号、行内注释（`#` 或 `;`）、反斜杠转义

### 2.2 gitFilesystem.ts

**目的**：完全避免子进程调用，通过文件系统读取 Git 状态。

**关键功能**：

| 功能 | 函数 | 说明 |
|------|------|------|
| Git 目录解析 | `resolveGitDir(startPath?)` | 处理普通仓库、worktree、submodule |
| HEAD 读取 | `readGitHead(gitDir)` | 解析 `ref: refs/heads/branch` 或裸 SHA |
| 引用解析 | `resolveRef(gitDir, ref)` | 支持 loose refs 和 packed-refs |
| 缓存读取 | `getCachedBranch/Head/RemoteUrl/DefaultBranch()` | 带文件监听的缓存版本 |
| Worktree 支持 | `getCommonDir(gitDir)` | 读取 worktree 的共享目录 |
| 安全校验 | `isSafeRefName(name)` / `isValidGitSha(s)` | 防止路径遍历和命令注入 |

**GitFileWatcher 缓存机制**：
- 监听文件：`.git/HEAD`、`.git/config`、`.git/refs/heads/<current-branch>`
- 监听间隔：1000ms（测试环境 10ms）
- 缓存失效：任一监听文件变更时标记 dirty，下次 `get()` 时重新计算

### 2.3 gitignore.ts

**目的**：管理 Git 忽略规则，检查文件是否被忽略。

**关键功能**：
- `isPathGitignored(filePath, cwd)`: 使用 `git check-ignore` 检查路径是否被忽略
- `addFileGlobRuleToGitignore(filename, cwd)`: 将模式添加到全局 gitignore（`~/.config/git/ignore`）
- `getGlobalGitignorePath()`: 获取全局 gitignore 路径

**使用场景**：
- 技能加载时跳过被 gitignore 的目录（如 `node_modules/.claude/skills`）
- LSP 结果过滤，排除 gitignore 文件
- 自动将 `.claude/settings.local.json` 加入 gitignore

---

## 3. 具体技术实现

### 3.1 Git 配置解析器实现

**解析流程**（`parseConfigString`）：

```
1. 按行分割配置文本
2. 遍历每一行：
   - 跳过空行和注释行（以 # 或 ; 开头）
   - 检测 Section Header：[section] 或 [section "subsection"]
   - 使用 matchesSectionHeader() 匹配目标 section/subsection
3. 在匹配的 section 内，解析 key = value 行
4. 返回第一个匹配的 key 的值
```

**Section Header 匹配逻辑**（`matchesSectionHeader`）：
```typescript
// Section 匹配：大小写不敏感
const foundSection = line.slice(1, i).toLowerCase()
if (foundSection !== sectionLower) return false

// Subsection 匹配：大小写敏感，处理转义
while (i < line.length && line[i] !== '"') {
  if (line[i] === '\\' && i + 1 < line.length) {
    const next = line[i + 1]!
    if (next === '\\' || next === '"') {
      foundSubsection += next  // 保留转义字符
      i += 2
      continue
    }
    // Git 对其他转义序列静默丢弃反斜杠
    foundSubsection += next
    i += 2
    continue
  }
  foundSubsection += line[i]
  i++
}
```

**Value 解析逻辑**（`parseValue`）：
- 支持双引号字符串（`"value"`）
- 行内注释：`key = value # comment` 中 `# comment` 被忽略
- 转义序列：支持 `\n`, `\t`, `\b`, `\"`, `\\`
- 非引号值：自动去除尾部空白

### 3.2 Git 文件系统读取实现

#### 3.2.1 Git 目录解析（`resolveGitDir`）

```
输入: startPath (可选，默认使用 getCwd())
输出: .git 目录的绝对路径，或 null

流程:
1. 调用 findGitRoot(cwd) 向上遍历找到包含 .git 的目录
2. 检查 .git 是文件还是目录：
   - 文件：读取内容，解析 `gitdir: <path>`，返回解析后的绝对路径（worktree/submodule）
   - 目录：直接返回路径（普通仓库）
3. 结果缓存到 resolveGitDirCache（按 cwd 缓存）
```

#### 3.2.2 HEAD 解析（`readGitHead`）

```
输入: gitDir
输出: { type: 'branch', name: string } | { type: 'detached', sha: string } | null

流程:
1. 读取 .git/HEAD 文件内容
2. 如果以 "ref:" 开头：
   - 提取引用路径
   - 如果是 refs/heads/<branch>：返回 branch 类型
   - 其他 symref：解析到 SHA，返回 detached 类型
3. 否则：验证为有效 SHA（40/64 位十六进制），返回 detached 类型
4. 所有引用名称经过 isSafeRefName() 校验
```

#### 3.2.3 引用解析（`resolveRef`）

```
输入: gitDir, ref (如 "refs/heads/main")
输出: SHA 字符串，或 null

流程:
1. 尝试读取 loose ref 文件：<gitDir>/<ref>
   - 内容以 "ref:" 开头：递归解析目标引用
   - 否则：验证为有效 SHA 并返回
2. 如果 loose ref 不存在，读取 packed-refs 文件
   - 跳过 # 开头（注释）和 ^ 开头（peeled）的行
   - 查找 "<sha> <refname>" 格式的匹配行
3. Worktree 支持：如果当前 gitDir 没有，尝试 commonDir
```

#### 3.2.4 GitFileWatcher 实现

**核心数据结构**：
```typescript
type CacheEntry<T> = {
  value: T
  dirty: boolean
  compute: () => Promise<T>
}

class GitFileWatcher {
  private gitDir: string | null = null
  private commonDir: string | null = null
  private watchedPaths: string[] = []
  private branchRefPath: string | null = null
  private cache = new Map<string, CacheEntry<unknown>>()
}
```

**启动流程**（`start()`）：
1. 解析 gitDir 和 commonDir（worktree 支持）
2. 监听 `.git/HEAD` 和 `.git/config`
3. 调用 `watchCurrentBranchRef()` 监听当前分支的 ref 文件
4. 注册清理回调（`registerCleanup`）

**分支切换处理**（`onHeadChanged`）：
1. 标记所有缓存为 dirty
2. 等待滚动空闲（`waitForScrollIdle`）避免事件竞争
3. 更新分支 ref 监听（停止旧分支，开始新分支）

**缓存读取**（`get(key, compute)`）：
1. 确保 watcher 已启动
2. 如果 entry 存在且非 dirty，返回缓存值
3. 清除 dirty 标志（在计算前，避免竞争）
4. 执行异步计算
5. 如果计算期间无新变更，更新缓存值

### 3.3 Gitignore 管理实现

#### 3.3.1 路径忽略检查（`isPathGitignored`）

```
输入: filePath, cwd
输出: boolean（true = 被忽略）

流程:
1. 执行 git check-ignore <filePath>
2. 返回码：
   - 0: 至少一个路径被忽略 → 返回 true
   - 1: 没有路径被忽略 → 返回 false
   - 128: 不在 git 仓库中 → 返回 false（fail open）
```

**特点**：
- 自动处理嵌套 `.gitignore`、`.git/info/exclude`、全局 gitignore
- 批量处理：LSPTool 中每批 50 个路径，超时 5 秒

#### 3.3.2 全局 Gitignore 管理

```
函数: addFileGlobRuleToGitignore(filename, cwd)

流程:
1. 检查当前目录是否在 git 仓库中
2. 构造 glob 模式：**/<filename>
3. 使用 isPathGitignored 检查是否已被忽略
4. 如果未忽略：
   - 获取全局 gitignore 路径：~/.config/git/ignore
   - 创建目录（如果不存在）
   - 追加模式到文件（避免重复）
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件结构

```
src/utils/git/
├── gitConfigParser.ts      # 277 行 - Git 配置解析
├── gitFilesystem.ts        # 699 行 - 文件系统级 Git 读取
└── gitignore.ts            # 99 行 - Gitignore 管理
```

### 4.2 关键函数引用

#### gitConfigParser.ts

| 函数 | 行号 | 导出 | 用途 |
|------|------|------|------|
| `parseGitConfigValue` | 18-30 | 是 | 主入口：读取并解析 .git/config |
| `parseConfigString` | 36-73 | 是 | 测试用：解析内存中的配置字符串 |
| `parseKeyValue` | 78-108 | 否 | 解析 key = value 行 |
| `parseValue` | 114-184 | 否 | 解析值（处理引号、转义、注释） |
| `matchesSectionHeader` | 198-268 | 否 | 匹配 section header |
| `isKeyChar` | 270-277 | 否 | 判断字符是否为合法的 key 字符 |

#### gitFilesystem.ts

| 函数/类 | 行号 | 导出 | 用途 |
|---------|------|------|------|
| `resolveGitDir` | 40-76 | 是 | 解析 .git 目录路径 |
| `clearResolveGitDirCache` | 31-33 | 是 | 清除 git 目录缓存（测试/清除命令用） |
| `isSafeRefName` | 98-119 | 是 | 校验引用名称安全 |
| `isValidGitSha` | 129-131 | 是 | 校验 SHA 格式 |
| `readGitHead` | 149-183 | 是 | 读取 HEAD 文件 |
| `resolveRef` | 203-219 | 是 | 解析引用到 SHA |
| `getCommonDir` | 273-280 | 是 | 获取 worktree 共享目录 |
| `readRawSymref` | 287-309 | 是 | 读取符号引用 |
| `GitFileWatcher` (class) | 333-496 | 否 | 文件监听缓存类 |
| `getCachedBranch` | 568-570 | 是 | 获取缓存的分支名 |
| `getCachedHead` | 572-574 | 是 | 获取缓存的 HEAD SHA |
| `getCachedRemoteUrl` | 576-578 | 是 | 获取缓存的 Remote URL |
| `getCachedDefaultBranch` | 580-582 | 是 | 获取缓存的默认分支 |
| `getHeadForDir` | 593-606 | 是 | 获取指定目录的 HEAD（非缓存） |
| `readWorktreeHeadSha` | 619-640 | 是 | 读取 worktree 的 HEAD SHA |
| `getRemoteUrlForDir` | 645-660 | 是 | 获取指定目录的 Remote URL |
| `isShallowClone` | 667-679 | 是 | 检查是否为浅克隆 |
| `getWorktreeCountFromFs` | 686-699 | 是 | 统计 worktree 数量 |

#### gitignore.ts

| 函数 | 行号 | 导出 | 用途 |
|------|------|------|------|
| `isPathGitignored` | 23-37 | 是 | 检查路径是否被 gitignore |
| `getGlobalGitignorePath` | 43-45 | 是 | 获取全局 gitignore 路径 |
| `addFileGlobRuleToGitignore` | 53-99 | 是 | 添加规则到全局 gitignore |

### 4.3 调用方分布

#### gitFilesystem.ts 调用方

```
src/utils/git.ts (主模块)
  ├── getCachedBranch/Head/RemoteUrl/DefaultBranch
  ├── resolveGitDir
  └── getWorktreeCountFromFs → getWorktreeCount

src/utils/worktree.ts
  ├── parseGitConfigValue (从 gitConfigParser)
  ├── getCommonDir
  ├── readWorktreeHeadSha
  └── resolveRef

src/utils/githubRepoPathMapping.ts
  └── getRemoteUrlForDir

src/utils/commitAttribution.ts
  ├── getRemoteUrlForDir
  └── resolveGitDir

src/utils/deepLink/banner.ts
  └── getCommonDir

src/utils/plugins/pluginVersioning.ts
  └── getHeadForDir

src/utils/plugins/installedPluginsManager.ts
  └── getHeadForDir

src/commands/clear/caches.ts
  └── clearResolveGitDirCache
```

#### gitignore.ts 调用方

```
src/skills/loadSkillsDir.ts
  └── isPathGitignored (检查技能目录是否被 gitignore)

src/utils/settings/settings.ts
  └── addFileGlobRuleToGitignore (自动将 local settings 加入 gitignore)

src/tools/LSPTool/LSPTool.ts
  └── 内部使用 git check-ignore 过滤 LSP 结果
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
gitConfigParser.ts
  └── node:fs/promises (readFile)
  └── node:path (join)

gitFilesystem.ts
  ├── node:fs (unwatchFile, watchFile)
  ├── node:fs/promises (readdir, readFile, stat)
  ├── node:path (join, resolve)
  ├── ../../bootstrap/state.js (waitForScrollIdle)
  ├── ../cleanupRegistry.js (registerCleanup)
  ├── ../cwd.js (getCwd)
  ├── ../git.js (findGitRoot)
  └── ./gitConfigParser.js (parseGitConfigValue)

gitignore.ts
  ├── node:fs/promises (appendFile, mkdir, readFile, writeFile)
  ├── node:os (homedir)
  ├── node:path (dirname, join)
  ├── ../cwd.js (getCwd)
  ├── ../errors.js (getErrnoCode)
  ├── ../execFileNoThrow.js (execFileNoThrowWithCwd)
  ├── ../git.js (dirIsInGitRepo)
  └── ../log.js (logError)
```

### 5.2 与主模块 git.ts 的交互

```
git.ts (926 行，主对外接口)
  ├── 导入 gitFilesystem.ts 的缓存函数
  │   └── getCachedBranch, getCachedHead, getCachedRemoteUrl, getCachedDefaultBranch
  │   └── getWorktreeCountFromFs → 包装为 getWorktreeCount
  │   └── isShallowCloneFs → 包装为 isShallowClone
  │   └── resolveGitDir → 包装为 getGitDir
  ├── 组合文件系统读取 + 子进程命令
  │   └── 如 getGithubRepo() 使用 getCachedRemoteUrl() + parseGitRemote()
  │   └── getGitState() 组合多个缓存读取 + 子进程命令
  └── 提供高级 Git 操作（stash、diff、status 等，使用子进程）
```

### 5.3 循环依赖避免

**gitSettings.ts 的存在原因**：
```typescript
// gitSettings.ts 注释说明：
// This lives outside git.ts because git.ts is in the vscode extension's
// dep graph and must stay free of settings.ts, which transitively pulls
// @opentelemetry/api + undici (forbidden in vscode). It's also a cycle:
// settings.ts → git/gitignore.ts → git.ts, so git.ts → settings.ts loops.
```

依赖关系：
- `settings.ts` → `git/gitignore.ts` → `git.ts`（主模块）
- 如果 `git.ts` → `settings.ts`，形成循环依赖
- 解决方案：创建 `gitSettings.ts`，由需要设置感知的代码导入

---

## 6. 风险、边界与改进建议

### 6.1 安全风险

#### 6.1.1 引用名称注入防护

**风险**：`.git/HEAD` 和 ref 文件是明文文件，攻击者可能写入恶意内容。

**防护措施**（`isSafeRefName`）：
```typescript
export function isSafeRefName(name: string): boolean {
  if (!name || name.startsWith('-') || name.startsWith('/')) return false
  if (name.includes('..')) return false
  if (name.split('/').some(c => c === '.' || c === '')) return false
  if (!/^[a-zA-Z0-9/._+@-]+$/.test(name)) return false
  return true
}
```

- 拒绝以 `-` 开头（防止参数注入）
- 拒绝 `..`（防止路径遍历）
- 拒绝 `.` 和空路径组件
- 仅允许白名单字符（拒绝 shell 元字符、空格、换行等）

#### 6.1.2 SHA 格式验证

```typescript
export function isValidGitSha(s: string): boolean {
  return /^[0-9a-f]{40}$/.test(s) || /^[0-9a-f]{64}$/.test(s)
}
```

- 仅接受 40 位（SHA-1）或 64 位（SHA-256）十六进制字符串
- 拒绝缩写 SHA（Git 不会将缩写写入 HEAD/ref 文件）

#### 6.1.3 Worktree 安全验证

在 `findCanonicalGitRoot` 中，验证 worktree 结构防止攻击：
```typescript
// 验证 worktreeGitDir 是 <commonDir>/worktrees/ 的直接子目录
if (resolve(dirname(worktreeGitDir)) !== join(commonDir, 'worktrees')) {
  return gitRoot
}
// 验证 gitdir 文件指回原始 gitRoot
const backlink = realpathSync(readFileSync(join(worktreeGitDir, 'gitdir'), 'utf-8').trim())
if (backlink !== join(realpathSync(gitRoot), '.git')) {
  return gitRoot
}
```

### 6.2 边界情况

#### 6.2.1 新分支（无提交）

```typescript
// gitFilesystem.ts:422-426
// The ref file may not exist yet (new branch before first commit).
// watchFile works on nonexistent files — it fires when the file appears.
```

`watchFile` 可以监听不存在的文件，当文件创建时会触发回调。

#### 6.2.2 浅克隆检测

```typescript
// Per git's shallow.c, mere existence of the file means shallow.
export async function isShallowClone(): Promise<boolean> {
  const commonDir = (await getCommonDir(gitDir)) ?? gitDir
  try {
    await stat(join(commonDir, 'shallow'))
    return true
  } catch {
    return false
  }
}
```

仅需检查 `<commonDir>/shallow` 文件是否存在。

#### 6.2.3 不在 Git 仓库中

所有函数都设计为 **fail open**：
- `resolveGitDir` → null
- `readGitHead` → null
- `isPathGitignored` → false（exit code 128 视为未忽略）

### 6.3 性能考虑

#### 6.3.1 缓存策略

| 缓存类型 | 实现 | 失效时机 |
|----------|------|----------|
| resolveGitDirCache | Map<cwd, gitDir> | `clearResolveGitDirCache()` 调用 |
| GitFileWatcher | fs.watchFile + Map<key, CacheEntry> | 监听文件变更时标记 dirty |
| findGitRoot | memoizeWithLRU (max 50) | 超出 LRU 限制 |
| resolveCanonicalRoot | memoizeWithLRU (max 50) | 超出 LRU 限制 |

#### 6.3.2 监听开销

- 监听间隔：1000ms（生产环境）/ 10ms（测试环境）
- 监听文件数：通常 3 个（HEAD、config、当前分支 ref）
- 分支切换时：停止旧分支监听，开始新分支监听

### 6.4 改进建议

#### 6.4.1 潜在问题

1. **竞态条件处理**：
   ```typescript
   // GitFileWatcher.get() 中的处理
   if (existing) {
     existing.dirty = false  // 在计算前清除
   }
   const value = await compute()
   // 如果计算期间文件变更，dirty 会被重新设置
   ```
   当前实现正确，但需要确保 `invalidate()` 调用在异步操作期间能正确设置 dirty。

2. **packed-refs 更新**：
   - 当前不监听 packed-refs 文件变更
   - 如果 refs 被 pack/unpack，缓存可能过期
   - 建议：在 `resolveRef` 失败时主动使相关缓存失效

3. **大规模仓库**：
   - `getWorktreeCountFromFs` 读取整个 worktrees 目录
   - 如果有大量 worktree，可能影响性能
   - 建议：添加缓存或限制读取数量

#### 6.4.2 功能扩展

1. **更多配置读取**：
   - 当前 `gitConfigParser` 仅支持单值读取
   - 可考虑支持多值（如 `remote.*.url`）
   - 支持 `include` 和 `includeIf` 指令

2. **Git 属性支持**：
   - 添加 `.gitattributes` 解析器
   - 用于判断文件是否为二进制、diff 驱动等

3. **索引读取**：
   - 直接读取 `.git/index` 获取暂存区状态
   - 避免 `git status` 子进程调用

#### 6.4.3 测试覆盖

建议添加以下测试：
- 各种畸形 `.git/config` 文件解析
- Worktree 和 submodule 场景
- 并发分支切换的缓存一致性
- 大文件 packed-refs 解析性能
- 安全边界测试（路径遍历、命令注入）

---

## 7. 总结

`src/utils/git/` 目录实现了 Claude Code CLI 的**高性能 Git 状态读取基础设施**，核心设计原则：

1. **零子进程**：通过直接读取 `.git/` 目录文件，将常用操作降至毫秒级
2. **智能缓存**：`GitFileWatcher` 监听文件变更，平衡性能和一致性
3. **Worktree 完整支持**：正确处理 worktree、submodule 的特殊结构
4. **安全第一**：对所有外部输入进行严格校验，防止路径遍历和命令注入
5. **Fail Open**：不在 Git 仓库中时优雅降级，不影响其他功能

这三个模块是整个 CLI Git 功能的基石，被 20+ 个模块依赖，包括技能系统、设置同步、插件管理、LSP 工具等关键功能。
