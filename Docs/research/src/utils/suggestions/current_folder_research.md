# 研究文档：src/utils/suggestions

> 研究范围：代码、脚本、配置、测试及必要实现上下文  
> 目标目录：`src/utils/suggestions`（5 个 TypeScript 模块）  
> 研究时间：2026-04-01

---

## 1. 场景与职责

`src/utils/suggestions` 是 Claude Code 终端 UI 的**输入补全与建议引擎**的核心子集，负责在用户键入时提供多种类型的实时建议（typeahead）。它服务于 `PromptInput` 组件及其配套的 `useTypeahead` Hook，覆盖以下交互场景：

- **Slash Command 建议**：用户输入 `/` 或 mid-input `/command` 时，按优先级展示可用命令（内置命令、用户自定义 skill、MCP skill、workflow 等）。
- **目录/路径补全**：在 `@` 提及文件路径或 `/add-dir` 等命令参数中，提供本地文件系统的目录或文件补全。
- **Shell 历史幽灵补全**：在 bash 模式下，根据用户历史记录提供行内 ghost text 补全。
- **Skill 使用频率排序**：记录用户调用 skill 的频率与最近使用时间，用于命令建议的个性化排序（最近常用置顶）。
- **Slack 频道建议**：当用户输入 `#channel` 且连接了 Slack MCP server 时，通过 MCP 查询并补全频道名，同时在输入文本中高亮已确认的频道名。

这些模块不直接渲染 UI，而是产出统一的 `SuggestionItem[]` 数据结构，由 `useTypeahead` 消费并注入到 `PromptInputFooterSuggestions` 组件中。

---

## 2. 功能点目的

### 2.1 commandSuggestions.ts
- **目的**：生成、匹配、应用 slash command 建议；检测输入中的 `/command` 模式用于高亮；支持 mid-input slash command 的 ghost text。
- **关键行为**：
  - 使用 `fuse.js` 做模糊搜索，按 commandName > partKey/alias > description 的权重排序。
  - 空查询（仅 `/`）时按“最近使用 → 内置 → 用户 → 项目 → policy → 其他”分组展示。
  - 对隐藏命令（`isHidden`）做特殊处理：如果用户精确输入隐藏命令名，会将其前置到 Fuse 结果中，保证精确匹配胜出。
  - 支持 alias 前缀匹配，并在 UI 中展示匹配到的 alias。

### 2.2 directoryCompletion.ts
- **目的**：为 `@~/path`、`@./path`、`/add-dir path` 等场景提供本地文件系统补全。
- **关键行为**：
  - 使用 `lru-cache` 缓存目录扫描结果（500 条目，5 分钟 TTL），减少重复 `readdir` 调用。
  - 提供仅目录（`getDirectoryCompletions`）和文件+目录（`getPathCompletions`）两种模式。
  - 解析部分路径时处理 `~` 展开、平台分隔符兼容（`/` 与 `sep`）。

### 2.3 shellHistoryCompletion.ts
- **目的**：在 bash 模式下，根据本地 shell 历史提供行内 ghost text（类似 zsh 的自动建议）。
- **关键行为**：
  - 缓存最近 50 条唯一的历史命令（过滤掉 `!` 前缀），60 秒 TTL。
  - 要求输入必须是目标命令的**前缀**（包括空格敏感匹配，如 `ls ` 可匹配 `ls -lah`，但 `ls  ` 不可匹配）。
  - 提供 `prependToShellHistoryCache` 供 REPL 在新命令提交时热更新缓存。

### 2.4 skillUsageTracking.ts
- **目的**：为 skill 建议列表提供基于使用频率+ recency 的排序分数。
- **关键行为**：
  - 使用全局配置（`saveGlobalConfig`）持久化 `skillUsage` 对象，记录每个 skill 的 `usageCount` 和 `lastUsedAt`。
  - 60 秒进程级 debounce，避免高频调用导致反复写盘。
  - 分数算法：指数衰减，7 天半衰期，最低保留 10% 分数，防止旧 skill 完全沉底。

### 2.5 slackChannelSuggestions.ts
- **目的**：为 Slack MCP 用户提供 `#channel-name` 的实时补全与文本高亮。
- **关键行为**：
  - 通过 MCP `slack_search_channels` tool 查询频道（limit=20，5 秒超时）。
  - 解析返回的 markdown 文本，提取 `Name: #channel` 行中的频道名。
  - 使用 Plain `Map` 做查询缓存，并支持前缀复用（`findReusableCacheEntry`），减少逐键击的 MCP 请求。
  - 维护一个全局 `knownChannels` Set，用于在 `PromptInput` 中精确高亮已确认的频道名（避免把任意 `#word` 都高亮）。

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### SuggestionItem（跨模块统一输出）
定义于 `src/components/PromptInput/PromptInputFooterSuggestions.tsx`：

```ts
export type SuggestionItem = {
  id: string
  displayText: string
  tag?: string
  description?: string
  metadata?: unknown
  color?: keyof Theme
}
```

`metadata` 在不同建议类型中承载不同信息：
- **command**：完整的 `Command` 对象。
- **directory/file**：`{ type: 'directory' | 'file' }`。
- **slack-channel**：无特殊 metadata，仅 `displayText: '#channel'`。

#### CommandSearchItem（commandSuggestions 内部 Fuse 索引项）

```ts
type CommandSearchItem = {
  descriptionKey: string[]
  partKey: string[] | undefined
  commandName: string
  command: Command
  aliasKey: string[] | undefined
}
```

Fuse 配置：
- `threshold: 0.3`（较严格）
- `location: 0`（优先前缀匹配）
- 权重：`commandName=3`, `partKey/alias=2`, `description=0.5`

#### 缓存结构

| 模块 | 缓存类型 | 容量/TTL | 用途 |
|------|---------|---------|------|
| `directoryCompletion.ts` | `LRUCache<string, DirectoryEntry[]>` | 500 / 5min | 目录扫描结果 |
| `directoryCompletion.ts` | `LRUCache<string, PathEntry[]>` | 500 / 5min | 文件+目录扫描结果 |
| `shellHistoryCompletion.ts` | 模块级变量 `shellHistoryCache: string[] \| null` | 60s TTL | 历史命令列表 |
| `slackChannelSuggestions.ts` | `Map<string, string[]>` | 50 条目（FIFO 淘汰） | MCP 查询结果 |
| `commandSuggestions.ts` | `fuseCache: { commands, fuse }` | 以 `commands` 数组引用为 key | Fuse 索引 |

### 3.2 关键流程

#### 命令建议生成流程（`generateCommandSuggestions`）

1. **输入校验**：必须以 `/` 开头，且不能已有参数（`hasCommandArgs` 为 false）。
2. **空查询分支**：
   - 提取 `recentlyUsed`（Top 5 按 `getSkillUsageScore` 排序的 prompt 命令）。
   - 剩余命令按 source/type 分组并字母排序。
3. **非空查询分支**：
   - 检查是否有精确匹配的隐藏命令，有则记录待前置。
   - 调用 `fuse.search(query)` 获取模糊匹配结果。
   - **二次排序**：精确名匹配 > 精确 alias 匹配 > 前缀名匹配 > 前缀 alias 匹配 > Fuse score > usage score。
   - 如有隐藏命令精确匹配且未在 Fuse 结果中，则前置到结果列表。

#### 目录补全流程（`getPathCompletions`）

1. `parsePartialPath(partialPath, basePath)` 解析出 `directory` 和 `prefix`。
2. `scanDirectoryForPaths(directory, includeHidden)` 读取目录（带 LRU 缓存）。
3. 按 `prefix` 做大小写不敏感的前缀过滤，取前 `maxResults`（默认 10）。
4. 构造相对路径的 `displayText`：目录追加 `/`，文件不追加。

#### Slack 频道建议流程（`getSlackChannelSuggestions`）

1. `mcpQueryFor(searchToken)` 截断尾部不完整 segment（hyphen/underscore 之后），因为 Slack search 要求 whole-word。
2. 查缓存 `cache.get(mcpQuery)` → 查可复用前缀缓存 `findReusableCacheEntry` → 查 inflight 请求去重。
3. 若需发请求，调用 `fetchChannels`（MCP `slack_search_channels`，5 秒超时）。
4. 解析结果，更新 `knownChannels` Set 与版本号，触发 `subscribeKnownChannels` 信号，使 `PromptInput` 重新计算高亮。
5. 本地按 `searchToken` 前缀过滤，排序后取前 10 条。

### 3.3 协议与接口

#### MCP 调用（Slack）

```ts
await slackClient.client.callTool(
  {
    name: 'slack_search_channels',
    arguments: {
      query,
      limit: 20,
      channel_types: 'public_channel,private_channel',
    },
  },
  undefined,
  { timeout: 5000 },
)
```

返回内容被包装在 JSON envelope `{"results":"..."}` 中，需先 `unwrapResults` 再 `parseChannels`。

#### 全局配置读写（Skill Usage）

```ts
saveGlobalConfig(current => ({
  ...current,
  skillUsage: {
    ...current.skillUsage,
    [skillName]: {
      usageCount: (existing?.usageCount ?? 0) + 1,
      lastUsedAt: now,
    },
  },
}))
```

---

## 4. 关键代码路径与文件引用

### 4.1 本目录文件

| 文件 | 核心导出 | 行数 |
|------|---------|------|
| `commandSuggestions.ts` | `generateCommandSuggestions`, `applyCommandSuggestion`, `getBestCommandMatch`, `findMidInputSlashCommand`, `findSlashCommandPositions` | ~567 |
| `directoryCompletion.ts` | `getDirectoryCompletions`, `getPathCompletions`, `scanDirectory`, `parsePartialPath`, `isPathLikeToken` | ~263 |
| `shellHistoryCompletion.ts` | `getShellHistoryCompletion`, `clearShellHistoryCache`, `prependToShellHistoryCache` | ~119 |
| `skillUsageTracking.ts` | `recordSkillUsage`, `getSkillUsageScore` | ~55 |
| `slackChannelSuggestions.ts` | `getSlackChannelSuggestions`, `findSlackChannelPositions`, `hasSlackMcpServer`, `clearSlackChannelCache` | ~209 |

### 4.2 主要调用方

| 调用方文件 | 调用的 suggestions 功能 | 作用 |
|-----------|------------------------|------|
| `src/hooks/useTypeahead.tsx` | 全部五种模块 | 统一的 typeahead 逻辑中枢，按输入模式分发建议请求 |
| `src/components/PromptInput/PromptInput.tsx` | `findSlashCommandPositions`, `findSlackChannelPositions`, `hasSlackMcpServer`, `subscribeKnownChannels`, `getKnownChannelsVersion` | 文本高亮（slash command、slack channel） |
| `src/screens/REPL.tsx` | `prependToShellHistoryCache` | 用户提交 bash 命令后更新历史缓存 |
| `src/tools/SkillTool/SkillTool.ts` | `recordSkillUsage` | SkillTool 调用成功后记录使用 |
| `src/utils/processUserInput/processSlashCommand.tsx` | `recordSkillUsage` | 用户直接输入 slash command 后记录使用 |
| `src/components/permissions/rules/AddWorkspaceDirectory.tsx` | `getDirectoryCompletions` | `/add-dir` 对话框中的目录路径补全 |

### 4.3 关键依赖文件

| 依赖文件 | 被用于 | 说明 |
|---------|--------|------|
| `src/commands.ts` | `commandSuggestions.ts` | `Command` 类型、`getCommandName`、`findCommand`、`hasCommand`、`formatDescriptionWithSource` |
| `src/components/PromptInput/PromptInputFooterSuggestions.tsx` | 全部建议模块 | `SuggestionItem`、`SuggestionType` 类型定义 |
| `src/history.ts` | `shellHistoryCompletion.ts` | `getHistory()` 读取终端历史 |
| `src/utils/config.ts` | `skillUsageTracking.ts` | `getGlobalConfig`、`saveGlobalConfig` |
| `src/services/mcp/types.ts` | `slackChannelSuggestions.ts` | `MCPServerConnection` 类型 |
| `src/utils/fsOperations.ts` | `directoryCompletion.ts` | `getFsImplementation()` 获取文件系统抽象 |
| `src/utils/path.ts` | `directoryCompletion.ts` | `expandPath` 展开 `~` 等路径 |

---

## 5. 依赖与外部交互

### 5.1 第三方库

- **`fuse.js`**（`commandSuggestions.ts`）：模糊搜索库，用于命令名的非前缀匹配和描述搜索。
- **`lru-cache`**（`directoryCompletion.ts`）：LRU 缓存实现，用于目录扫描结果缓存。
- **`zod`**（`slackChannelSuggestions.ts`）：用于 lazy 解析 Slack MCP 返回的 JSON envelope。

### 5.2 外部系统/服务

- **文件系统**：`directoryCompletion.ts` 通过 `getFsImplementation().readdir()` 读取目录，通过 `expandPath` 处理用户主目录展开。
- **全局配置持久化**：`skillUsageTracking.ts` 通过 `saveGlobalConfig` 将使用记录写入用户级配置文件（磁盘 I/O）。
- **MCP Server（Slack）**：`slackChannelSuggestions.ts` 在运行时动态查找名称包含 `slack` 的已连接 MCP client，并调用其 `callTool` 方法。
- **终端历史**：`shellHistoryCompletion.ts` 通过 `getHistory()` 读取应用内部维护的历史记录（过滤 `!` 开头的 bash 命令）。

### 5.3 状态共享模式

- `slackChannelSuggestions.ts` 使用模块级全局状态（`knownChannels`, `knownChannelsVersion`, `createSignal`）实现跨组件的频道确认状态同步。`PromptInput.tsx` 通过 `useSyncExternalStore(subscribeKnownChannels, getKnownChannelsVersion)` 订阅变化，从而在高亮计算中反映最新确认的频道。

---

## 6. 风险、边界与改进建议

### 6.1 已知风险与边界

#### 6.1.1 Fuse 缓存的引用稳定性假设
`commandSuggestions.ts` 的 `fuseCache` 以 `commands` 数组的**引用相等性**作为缓存 key：

```ts
if (fuseCache?.commands === commands) {
  return fuseCache.fuse
}
```

这依赖于调用方（`REPL.tsx` 中的 `useMergedCommands` + `useMemo`）保证 `commands` 引用稳定。如果上游 memoization 被破坏，Fuse 索引会在每次 keystroke 时重建，导致明显的输入卡顿（尤其在 skill 数量多时）。

#### 6.1.2 隐藏命令的 stale Fuse 问题
代码注释明确提到：
> "The Fuse index filters isHidden at build time... a command that is hidden when Fuse first builds stays invisible to Fuse for the whole session."

如果命令的 `isHidden` 状态在会话中途翻转（如 OAuth 过期、GrowthBook kill-switch），Fuse 缓存可能仍包含或遗漏该命令。当前通过 `hiddenExact` 前置逻辑做了部分补偿，但如果 `isHidden` 从 `true→false` 且 Fuse 缓存中已存在同名可见命令，仍可能出现重复 ID 或排序异常。

#### 6.1.3 Slack MCP 的竞态与缓存淘汰
`slackChannelSuggestions.ts` 使用 `inflightQuery` + `inflightPromise` 进行简单的 inflight 去重，但没有 `AbortController` 取消过期请求。如果用户快速输入导致多个不同 query 的并发请求，后到的响应可能覆盖缓存，但由于缓存 key 是各自的 `mcpQuery`，实际影响有限。更需注意的是缓存使用 FIFO 淘汰（`cache.size > 50` 时删除第一个 key），在频道极多的工作区可能较快失效。

#### 6.1.4 目录缓存无失效机制
`directoryCompletion.ts` 的 LRU 缓存仅依赖 5 分钟 TTL，没有文件系统变更监听。如果用户在缓存有效期内创建/删除目录，补全结果会过时。`clearDirectoryCache`/`clearPathCache` 虽暴露给外部，但当前调用方（`useTypeahead`、`AddWorkspaceDirectory`）并未在文件系统变更时主动清空缓存。

#### 6.1.5 Skill 使用记录的写盘 debounce
`skillUsageTracking.ts` 的 60 秒 debounce 是**进程级**的（`lastWriteBySkill` Map）。如果进程在 60 秒内崩溃，该 skill 的使用记录将丢失。对于高频 CLI 使用场景，这可能造成使用统计轻微偏低。

### 6.2 改进建议

#### 6.2.1 为 Fuse 缓存增加版本号或校验机制
建议在上游 `commands` 对象中维护一个轻量版本号（如 `commandsGeneration`），替代引用相等性检查，使缓存失效更可控，避免上游 memoization 变更带来的隐式 bug。

#### 6.2.2 目录缓存引入显式失效点
在以下场景主动调用 `clearPathCache`：
- 用户通过 `/add-dir` 或其他命令修改了工作区目录结构后；
- 检测到 `git` 操作（如 checkout、pull）可能大规模变更文件树时；
- 提供用户可触发的刷新快捷键（如 `ctrl+r` 在建议面板打开时）。

#### 6.2.3 Slack 频道缓存升级为 LRU
当前 `Map` + FIFO 淘汰无法保留最近常用的前缀查询。可替换为与 `directoryCompletion.ts` 一致的 `lru-cache`，并设置合理的 TTL（如 10 分钟），减少 MCP 调用次数。

#### 6.2.4 为 shellHistoryCompletion 增加更智能的匹配
当前仅支持前缀匹配（且空格敏感）。可考虑引入与 bash `history` 类似的子串匹配或模糊匹配，提升 ghost text 的命中率，但需注意避免与 bash 原生行为冲突。

#### 6.2.5 将 skillUsageTracking 的写盘改为批量/异步
当前 `saveGlobalConfig` 是同步写盘（含文件锁）。可考虑：
- 将 skill usage 累积到内存，在进程退出或达到更大阈值（如 5 分钟 / 10 条记录）时批量异步写入；
- 或将其从全局配置中分离到独立的轻量 JSON 文件，减少锁竞争。

#### 6.2.6 增加单元测试覆盖
当前目录下无直接对应的 `.test.ts` 文件。建议为以下高价值逻辑补充测试：
- `generateCommandSuggestions` 的排序规则（精确匹配、alias、前缀、Fuse score、usage score 的复合排序）。
- `parsePartialPath` 对 `~`、`./`、`../`、平台分隔符的解析。
- `getShellHistoryCompletion` 的空格敏感前缀匹配行为。
- `mcpQueryFor` 和 `parseChannels` 对 Slack MCP 返回格式的解析。

---

*文档结束*
