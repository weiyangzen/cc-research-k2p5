# src/memdir 目录研究文档

## 1. 场景与职责

`src/memdir` 是 Claude Code 的**持久化记忆系统核心模块**，负责管理基于文件的记忆存储、检索和提示构建。该模块实现了以下核心场景：

### 1.1 核心场景

| 场景 | 描述 |
|------|------|
| **Auto Memory（自动记忆）** | 每个项目独立的记忆空间，存储在 `~/.claude/projects/<project>/memory/`，用于持久化用户偏好、项目上下文等 |
| **Team Memory（团队记忆）** | 共享团队记忆空间，位于 `<autoMemPath>/team/`，支持跨用户/会话同步 |
| **Agent Memory（代理记忆）** | 特定 Agent 的私有记忆，支持 user/project/local 三种作用域 |
| **记忆提取（Extract Memories）** | 后台 Agent 自动从会话中提取持久化记忆 |
| **相关记忆检索（Relevant Memories）** | 根据用户查询动态检索最相关的记忆文件 |

### 1.2 架构定位

```
┌─────────────────────────────────────────────────────────────────┐
│                         调用方层                                 │
├─────────────────────────────────────────────────────────────────┤
│  QueryEngine.ts    │  系统提示注入入口                           │
│  prompts.ts        │  systemPromptSection('memory') 缓存         │
│  attachments.ts    │  相关记忆动态附加到消息                     │
│  extractMemories.ts│  后台记忆提取 Agent                         │
│  agentMemory.ts    │  Agent 私有记忆                             │
│  filesystem.ts     │  文件系统权限检查                           │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      src/memdir 核心层                          │
├─────────────────────────────────────────────────────────────────┤
│  memdir.ts         │  主入口：loadMemoryPrompt, buildMemoryPrompt│
│  paths.ts          │  路径解析：getAutoMemPath, isAutoMemoryEnabled│
│  memoryTypes.ts    │  记忆类型定义与提示模板                     │
│  memoryScan.ts     │  记忆文件扫描与清单格式化                   │
│  findRelevantMemories.ts │  相关性检索（基于 Sonnet sideQuery）  │
│  memoryAge.ts      │  记忆新鲜度计算与提示                       │
│  teamMemPaths.ts   │  团队记忆路径与安全验证                     │
│  teamMemPrompts.ts │  团队记忆组合提示构建                       │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      依赖工具层                                  │
├─────────────────────────────────────────────────────────────────┤
│  frontmatterParser.ts │ YAML Frontmatter 解析                   │
│  readFileInRange.ts   │ 高效文件读取（支持大文件流式）           │
│  sideQuery.ts         │ 轻量级 API 查询封装                      │
│  fsOperations.ts      │ 文件系统抽象                             │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 记忆类型系统（memoryTypes.ts）

定义四种记忆类型，形成**封闭式分类体系**：

| 类型 | 用途 | 保存时机 | 使用方式 |
|------|------|----------|----------|
| `user` | 用户角色、目标、知识背景 | 了解用户任何细节时 | 个性化回答，调整协作方式 |
| `feedback` | 用户给出的行为指导（该做/不该做） | 用户纠正或确认时 | 避免重复犯错，保持有效做法 |
| `project` | 项目工作、目标、事件上下文 | 了解谁在做什么、为什么、截止何时 | 理解请求背景，预测协调问题 |
| `reference` | 外部系统指针 | 了解外部资源及其用途时 | 需要时知道去哪里查找 |

**关键设计原则**：
- 不保存可从当前项目状态推导的信息（代码模式、架构、文件结构、Git 历史）
- 不保存调试解决方案（修复已在代码中）
- 不保存 CLAUDE.md 中已记录的内容
- 不保存临时任务细节

### 2.2 路径管理（paths.ts）

**路径解析优先级**（从高到低）：
1. `CLAUDE_COWORK_MEMORY_PATH_OVERRIDE` 环境变量（完整路径覆盖，Cowork 使用）
2. `autoMemoryDirectory` settings.json 配置（支持 `~/` 展开）
3. `<memoryBase>/projects/<sanitized-git-root>/memory/`（默认）

**启用状态检查优先级**：
1. `CLAUDE_CODE_DISABLE_AUTO_MEMORY` 环境变量（`1/true` 关闭，`0/false` 开启）
2. `CLAUDE_CODE_SIMPLE`（`--bare` 模式关闭）
3. `CLAUDE_CODE_REMOTE` 模式且无 `CLAUDE_CODE_REMOTE_MEMORY_DIR`
4. `autoMemoryEnabled` settings.json 设置
5. 默认：启用

### 2.3 记忆检索（findRelevantMemories.ts）

**流程**：
1. 扫描记忆目录所有 `.md` 文件（排除 `MEMORY.md`）
2. 读取前 30 行的 frontmatter
3. 使用 Sonnet 模型通过 `sideQuery` 选择最相关的最多 5 个文件
4. 返回文件路径 + 修改时间

**选择提示策略**：
- 系统提示要求模型只选择"确定有用"的记忆
- 支持 `recentTools` 过滤：避免返回正在使用的工具的参考文档
- 支持 `alreadySurfaced` 去重：避免重复选择已展示的记忆

### 2.4 记忆新鲜度（memoryAge.ts）

- `memoryAgeDays(mtimeMs)`: 计算天数（0=今天，1=昨天，2+=更早）
- `memoryAge(mtimeMs)`: 人类可读字符串（"today"/"yesterday"/"X days ago"）
- `memoryFreshnessText(mtimeMs)`: 超过 1 天的陈旧警告文本
- `memoryFreshnessNote(mtimeMs)`: 包装在 `<system-reminder>` 标签中的提示

### 2.5 团队记忆安全（teamMemPaths.ts）

**路径遍历防护**：
- `sanitizePathKey()`: 拒绝 null 字节、URL 编码遍历、Unicode 规范化攻击、反斜杠、绝对路径
- `realpathDeepestExisting()`: 解析最深存在祖先的符号链接
- `validateTeamMemWritePath()`: 双重检查（字符串级 + 符号链接解析）

**错误类型**：
- `PathTraversalError`: 路径遍历或注入尝试

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### MemoryHeader（memoryScan.ts）
```typescript
type MemoryHeader = {
  filename: string      // 相对路径
  filePath: string      // 绝对路径
  mtimeMs: number       // 修改时间戳
  description: string | null  // frontmatter 描述
  type: MemoryType | undefined // 记忆类型
}
```

#### Frontmatter 格式（memoryTypes.ts）
```yaml
---
name: {{memory name}}
description: {{one-line description — used to decide relevance in future conversations, so be specific}}
type: {{user, feedback, project, reference}}
---

{{memory content — for feedback/project types, structure as: rule/fact, then **Why:** and **How to apply:** lines}}
```

### 3.2 关键流程

#### 3.2.1 系统提示加载流程（loadMemoryPrompt）

```
loadMemoryPrompt()
├── 检查 isAutoMemoryEnabled()
│   └── 禁用 → 记录 tengu_memdir_disabled 事件 → 返回 null
├── KAIROS 模式检查
│   └── 启用 → buildAssistantDailyLogPrompt()（追加日志模式）
├── TEAMMEM 功能检查
│   └── 启用 + isTeamMemoryEnabled()
│       ├── ensureMemoryDirExists(teamDir)
│       ├── 记录 tengu_memdir_loaded 事件（auto + team）
│       └── buildCombinedMemoryPrompt()
└── 标准模式
    ├── ensureMemoryDirExists(autoDir)
    ├── 记录 tengu_memdir_loaded 事件
    └── buildMemoryLines().join('\n')
```

#### 3.2.2 记忆文件扫描流程（scanMemoryFiles）

```
scanMemoryFiles(memoryDir, signal)
├── readdir(memoryDir, { recursive: true })
├── 过滤 .md 文件（排除 MEMORY.md）
├── Promise.allSettled 并行读取前 30 行
│   └── readFileInRange(filePath, 0, FRONTMATTER_MAX_LINES)
├── parseFrontmatter() 提取 frontmatter
├── 过滤成功结果
├── 按 mtimeMs 降序排序
└── 截取前 MAX_MEMORY_FILES (200) 个
```

#### 3.2.3 相关性选择流程（selectRelevantMemories）

```
selectRelevantMemories(query, memories, signal, recentTools)
├── formatMemoryManifest(memories) → 文本清单
├── 构建用户提示：Query + Available memories + [Recently used tools]
├── sideQuery({
│     model: getDefaultSonnetModel(),
│     system: SELECT_MEMORIES_SYSTEM_PROMPT,
│     output_format: { type: 'json_schema', schema: { selected_memories: string[] } }
│   })
├── 解析 JSON 响应
├── 过滤有效文件名
└── 记录 MEMORY_SHAPE_TELEMETRY 事件（如启用）
```

### 3.3 提示构建协议

#### MEMORY.md 截断规则（memdir.ts）

```typescript
const MAX_ENTRYPOINT_LINES = 200
const MAX_ENTRYPOINT_BYTES = 25_000  // ~125 chars/line

// 截断策略：
// 1. 先按行截断（自然边界）
// 2. 再按字节截断（在最后一个换行符处截断，避免 mid-line）
// 3. 追加警告说明截断原因
```

#### 记忆提示结构（buildMemoryLines）

```
# {displayName}

You have a persistent, file-based memory system at `{memoryDir}`. {DIR_EXISTS_GUIDANCE}

[构建记忆系统的目的说明]

## Types of memory
[四种记忆类型的详细说明，包括 when_to_save/how_to_use/examples]

## What NOT to save in memory
[排除项列表]

## How to save memories
[两步保存流程：写文件 + 更新 MEMORY.md 索引]

## When to access memories
[访问时机 + MEMORY_DRIFT_CAVEAT]

## Before recommending from memory
[验证要求：检查文件存在、grep 函数/标志]

## Memory and other forms of persistence
[与 Plan/Task 的区别]

## Searching past context
[可选：搜索记忆目录和会话日志的命令]
```

### 3.4 命令与工具集成

#### 搜索命令（buildSearchingPastContextSection）

```typescript
// 嵌入式搜索工具或 REPL 模式
const memSearch = `grep -rn "<search term>" ${autoMemDir} --include="*.md"`
const transcriptSearch = `grep -rn "<search term>" ${projectDir}/ --include="*.jsonl"`

// 标准模式（有 Grep 工具）
const memSearch = `${GREP_TOOL_NAME} with pattern="<search term>" path="${autoMemDir}" glob="*.md"`
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件清单

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `memdir.ts` | 主入口，提示构建 | `loadMemoryPrompt`, `buildMemoryPrompt`, `buildMemoryLines`, `truncateEntrypointContent`, `ensureMemoryDirExists` |
| `paths.ts` | 路径解析与启用检查 | `getAutoMemPath`, `isAutoMemoryEnabled`, `isAutoMemPath`, `getAutoMemDailyLogPath` |
| `memoryTypes.ts` | 类型定义与提示模板 | `MEMORY_TYPES`, `TYPES_SECTION_INDIVIDUAL`, `TYPES_SECTION_COMBINED`, `MEMORY_FRONTMATTER_EXAMPLE` |
| `memoryScan.ts` | 文件扫描与清单 | `scanMemoryFiles`, `formatMemoryManifest`, `MemoryHeader` |
| `findRelevantMemories.ts` | 相关性检索 | `findRelevantMemories`, `RelevantMemory` |
| `memoryAge.ts` | 新鲜度计算 | `memoryAgeDays`, `memoryAge`, `memoryFreshnessText`, `memoryFreshnessNote` |
| `teamMemPaths.ts` | 团队记忆路径与安全 | `getTeamMemPath`, `isTeamMemoryEnabled`, `validateTeamMemWritePath`, `PathTraversalError` |
| `teamMemPrompts.ts` | 团队记忆提示 | `buildCombinedMemoryPrompt` |

### 4.2 关键调用链

#### 系统提示注入链
```
src/constants/prompts.ts:systemPromptSection('memory', () => loadMemoryPrompt())
└── src/memdir/memdir.ts:loadMemoryPrompt()
    ├── src/memdir/paths.ts:isAutoMemoryEnabled()
    ├── src/memdir/paths.ts:getAutoMemPath()
    └── src/memdir/teamMemPrompts.ts:buildCombinedMemoryPrompt() [TEAMMEM]
```

#### 相关记忆附加链
```
src/utils/attachments.ts:maybeAttachRelevantMemories()
└── src/memdir/findRelevantMemories.ts:findRelevantMemories()
    ├── src/memdir/memoryScan.ts:scanMemoryFiles()
    │   └── src/utils/readFileInRange.ts:readFileInRange()
    └── src/utils/sideQuery.ts:sideQuery()
```

#### 记忆提取链
```
src/services/extractMemories/extractMemories.ts:extractMemories()
└── src/memdir/memoryScan.ts:scanMemoryFiles() + formatMemoryManifest()
```

#### 文件权限检查链
```
src/utils/permissions/filesystem.ts
└── src/memdir/paths.ts:isAutoMemPath()
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 依赖模块 | 用途 |
|----------|------|
| `src/utils/fsOperations.ts` | 文件系统抽象（`getFsImplementation`） |
| `src/utils/frontmatterParser.ts` | YAML frontmatter 解析 |
| `src/utils/readFileInRange.ts` | 高效文件读取（带 mtime 返回） |
| `src/utils/sideQuery.ts` | 轻量级 API 查询（用于相关性选择） |
| `src/utils/settings/settings.ts` | 设置读取（`getInitialSettings`, `getSettingsForSource`） |
| `src/services/analytics/growthbook.ts` | 功能开关（`getFeatureValue_CACHED_MAY_BE_STALE`, `feature()`） |
| `src/services/analytics/index.ts` | 事件上报（`logEvent`） |
| `src/bootstrap/state.ts` | 状态获取（`getProjectRoot`, `getOriginalCwd`, `getKairosActive`） |
| `src/utils/git.ts` | Git 根目录查找（`findCanonicalGitRoot`） |
| `src/utils/path.ts` | 路径清理（`sanitizePath`） |
| `src/utils/envUtils.ts` | 环境变量工具（`isEnvTruthy`, `getClaudeConfigHomeDir`） |

### 5.2 功能开关（GrowthBook）

| 开关 | 用途 | 所在文件 |
|------|------|----------|
| `TEAMMEM` | 团队记忆功能 | `memdir.ts`, `teamMemPaths.ts`, `teamMemPrompts.ts` |
| `KAIROS` | 助手模式（每日日志） | `memdir.ts` |
| `tengu_herring_clock` | 团队记忆启用 | `teamMemPaths.ts:isTeamMemoryEnabled()` |
| `tengu_passport_quail` | 记忆提取功能 | `paths.ts:isExtractModeActive()` |
| `tengu_slate_thimble` | 非交互会话提取 | `paths.ts:isExtractModeActive()` |
| `tengu_coral_fern` | "搜索过去上下文" 提示节 | `memdir.ts:buildSearchingPastContextSection()` |
| `tengu_moth_copse` | 跳过 MEMORY.md 索引注入 | `memdir.ts:loadMemoryPrompt()`, `claudemd.ts:filterInjectedMemoryFiles()` |
| `MEMORY_SHAPE_TELEMETRY` | 记忆召回形状遥测 | `findRelevantMemories.ts` |

### 5.3 环境变量

| 变量 | 用途 | 所在文件 |
|------|------|----------|
| `CLAUDE_CODE_DISABLE_AUTO_MEMORY` | 禁用自动记忆 | `paths.ts` |
| `CLAUDE_CODE_SIMPLE` | `--bare` 模式 | `paths.ts` |
| `CLAUDE_CODE_REMOTE` | 远程模式 | `paths.ts` |
| `CLAUDE_CODE_REMOTE_MEMORY_DIR` | 远程记忆目录 | `paths.ts`, `agentMemory.ts` |
| `CLAUDE_COWORK_MEMORY_PATH_OVERRIDE` | Cowork 路径覆盖 | `paths.ts` |
| `CLAUDE_COWORK_MEMORY_EXTRA_GUIDELINES` | Cowork 额外指导 | `memdir.ts`, `agentMemory.ts` |
| `CLAUDE_CONFIG_DIR` | 配置目录覆盖 | `paths.ts`（间接） |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全风险

| 风险 | 位置 | 缓解措施 |
|------|------|----------|
| 路径遍历攻击 | `paths.ts`, `teamMemPaths.ts` | 多层级验证：isAbsolute、长度检查、normalize、NFC 规范化 |
| 符号链接逃逸 | `teamMemPaths.ts` | `realpathDeepestExisting()` 解析最深存在祖先 |
| URL 编码遍历 | `teamMemPaths.ts:sanitizePathKey()` | `decodeURIComponent` 后检查 `..` 和 `/` |
| Unicode 规范化攻击 | `teamMemPaths.ts:sanitizePathKey()` | NFKC 规范化后检查危险字符 |
| 空字节注入 | `teamMemPaths.ts` | 显式检查 `\0` 字符 |

#### 6.1.2 性能风险

| 风险 | 位置 | 影响 |
|------|------|------|
| 记忆目录文件过多 | `memoryScan.ts:MAX_MEMORY_FILES = 200` | 只取最新 200 个，但扫描全部目录 |
| 大 frontmatter | `memoryScan.ts:FRONTMATTER_MAX_LINES = 30` | 限制读取行数 |
| 相关性查询延迟 | `findRelevantMemories.ts` | 每次查询需调用 Sonnet sideQuery |
| 路径计算缓存 | `paths.ts:getAutoMemPath` | 使用 lodash memoize，以 projectRoot 为 key |

#### 6.1.3 一致性风险

| 风险 | 描述 |
|------|------|
| 记忆陈旧 | 记忆内容可能过时，已添加 `memoryFreshnessText` 提示 |
| 并发写入 | 无显式锁机制，依赖文件系统原子性 |
| 缓存失效 | `getAutoMemPath` 缓存仅在 projectRoot 变化时失效 |

### 6.2 边界条件

#### 6.2.1 路径边界

```typescript
// paths.ts:validateMemoryPath
// 拒绝：
// - 相对路径 (!isAbsolute)
// - 根/近根路径 (length < 3)
// - Windows 驱动器根 (C:)
// - UNC 路径 (\\server\share)
// - 空字节 (\0)
// - 危险的 ~ 展开 (~/, ~\, ~/, ~\.)
```

#### 6.2.2 文件边界

```typescript
// memoryScan.ts
const MAX_MEMORY_FILES = 200        // 最大处理文件数
const FRONTMATTER_MAX_LINES = 30    // frontmatter 最大行数

// memdir.ts
const MAX_ENTRYPOINT_LINES = 200    // MEMORY.md 最大行数
const MAX_ENTRYPOINT_BYTES = 25_000 // MEMORY.md 最大字节数
```

#### 6.2.3 检索边界

```typescript
// findRelevantMemories.ts
// - 最多返回 5 个相关记忆
// - 过滤已展示记忆（alreadySurfaced）
// - 过滤最近使用的工具相关记忆（recentTools）
```

### 6.3 改进建议

#### 6.3.1 性能优化

1. **增量扫描**：当前每次扫描整个目录，可添加文件系统监视（fs.watch）实现增量更新
2. **索引缓存**：为 frontmatter 建立内存索引，避免重复读取
3. **相关性缓存**：缓存查询结果，相似查询直接返回

#### 6.3.2 可靠性增强

1. **写入冲突检测**：添加文件锁或乐观并发控制（ETag 机制）
2. **记忆验证**：定期验证记忆引用的文件/函数是否仍然存在
3. **自动清理**：基于年龄/相关性的自动归档机制

#### 6.3.3 可观测性

1. **记忆命中率**：追踪记忆被实际引用的频率
2. **陈旧记忆告警**：长期未验证的记忆主动提示
3. **提取质量评估**：提取记忆的用户确认率追踪

#### 6.3.4 功能扩展

1. **记忆版本化**：保留记忆修改历史
2. **跨项目记忆**：支持全局用户级记忆
3. **记忆分享**：显式的记忆导入/导出机制

---

## 附录：文件引用索引

### 内部引用（src/memdir 内部）

```
memdir.ts
  ← paths.ts (getAutoMemPath, isAutoMemoryEnabled)
  ← memoryTypes.ts (TYPES_SECTION_INDIVIDUAL, etc.)
  ← teamMemPaths.ts [TEAMMEM] (getTeamMemPath, isTeamMemoryEnabled)
  ← teamMemPrompts.ts [TEAMMEM] (buildCombinedMemoryPrompt)

memoryScan.ts
  ← memoryTypes.ts (MemoryType, parseMemoryType)
  ← utils/frontmatterParser.ts (parseFrontmatter)
  ← utils/readFileInRange.ts (readFileInRange)

findRelevantMemories.ts
  ← memoryScan.ts (scanMemoryFiles, formatMemoryManifest)
  ← utils/sideQuery.ts (sideQuery)

teamMemPrompts.ts
  ← memdir.ts (buildSearchingPastContextSection, DIRS_EXIST_GUIDANCE)
  ← memoryTypes.ts (TYPES_SECTION_COMBINED, etc.)
  ← paths.ts (getAutoMemPath)
  ← teamMemPaths.ts (getTeamMemPath)

teamMemPaths.ts
  ← paths.ts (getAutoMemPath, isAutoMemoryEnabled)
```

### 外部引用（调用方）

```
src/constants/prompts.ts
  ← memdir.ts (loadMemoryPrompt)

src/QueryEngine.ts
  ← memdir.ts (loadMemoryPrompt)
  ← paths.ts (hasAutoMemPathOverride)

src/utils/attachments.ts
  ← findRelevantMemories.ts (findRelevantMemories)
  ← paths.ts (getAutoMemPath)

src/services/extractMemories/extractMemories.ts
  ← memoryScan.ts (scanMemoryFiles, formatMemoryManifest)
  ← memdir.ts (ENTRYPOINT_NAME)
  ← paths.ts (getAutoMemPath, isAutoMemoryEnabled, isAutoMemPath)
  ← teamMemPaths.ts [TEAMMEM]

src/tools/AgentTool/agentMemory.ts
  ← memdir.ts (buildMemoryPrompt, ensureMemoryDirExists)
  ← paths.ts (getMemoryBaseDir)

src/utils/memoryFileDetection.ts
  ← paths.ts (getAutoMemPath, isAutoMemoryEnabled, isAutoMemPath, getMemoryBaseDir)
  ← teamMemPaths.ts [TEAMMEM] (isTeamMemFile)

src/utils/teamMemoryOps.ts
  ← teamMemPaths.ts (isTeamMemFile)

src/utils/permissions/filesystem.ts
  ← paths.ts (isAutoMemPath, hasAutoMemPathOverride)
  ← agentMemory.ts (isAgentMemoryPath)
```
