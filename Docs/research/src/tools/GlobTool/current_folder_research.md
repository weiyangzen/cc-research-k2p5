# GlobTool 深度研究文档

> 研究范围：`src/tools/GlobTool` 及其直接调用链、依赖实现、权限与渲染上下文。  
> 执行时间：2026-04-01  
> 执行器：kimi (k2p5)

---

## 一、场景与职责

GlobTool 是 Claude Code 内置的**只读文件搜索工具**，职责是：
- 根据用户提供的 glob 模式（如 `**/*.ts`、`src/**/*.js`）快速匹配文件路径；
- 返回按修改时间排序的文件列表；
- 作为 Agent 进行代码库探索时的"目录扫描"入口，常与 GrepTool 配合使用；
- 在 UI 上被归类为 **Search** 操作（`userFacingName: 'Search'`）。

它在整个工具生态中的定位：
- **注册入口**：`src/tools.ts` 通过 `getAllBaseTools()` 将其注入全局工具池；
- **权限体系**：走 `FileRead` 权限规则（`checkReadPermissionForTool`），属于只读工具；
- **微压缩（microcompact）**：被纳入 `COMPACTABLE_TOOLS`，其 tool_result 会在上下文过长时被自动清理或缓存编辑；
- **异步 Agent 可用**：列在 `ASYNC_AGENT_ALLOWED_TOOLS` 中，子代理可直接调用。

---

## 二、功能点目的

| 功能点 | 目的 |
|--------|------|
| `pattern` 匹配 | 支持标准 glob 语法（含 `**` 递归），利用 ripgrep 高性能遍历 |
| `path` 可选指定搜索目录 | 默认使用当前工作目录（`getCwd()`），可显式覆盖 |
| 结果截断（truncated） | 防止大仓库返回数万文件撑爆上下文，默认限制 100 条 |
| 路径相对化 | 将绝对路径转为相对于 `cwd` 的路径，节省 token |
| 权限检查 | 防止读取工作目录外或敏感路径（UNC、Windows 可疑路径、.git 等） |
| 忽略模式集成 | 自动排除用户设置的 Read deny 规则对应的文件/目录 |
| 插件缓存排除 | 自动排除孤儿插件版本目录（`getGlobExclusionsForPluginCache`） |

---

## 三、具体技术实现

### 3.1 目录结构与文件

```
src/tools/GlobTool/
├── GlobTool.ts    # 核心 ToolDef 定义（schema、call、权限、验证）
├── UI.tsx         # React 渲染：tool use / error / summary 消息
└── prompt.ts      # 工具名称常量与 prompt 描述文本
```

### 3.2 输入输出 Schema

**输入**（`src/tools/GlobTool/GlobTool.ts:26-36`）：
```ts
z.strictObject({
  pattern: z.string().describe('The glob pattern to match files against'),
  path: z.string().optional().describe(
    'The directory to search in. If not specified, the current working directory will be used.'
  ),
})
```

**输出**（`src/tools/GlobTool/GlobTool.ts:39-52`）：
```ts
z.object({
  durationMs: z.number().describe('Time taken to execute the search in milliseconds'),
  numFiles: z.number().describe('Total number of files found'),
  filenames: z.array(z.string()).describe('Array of file paths that match the pattern'),
  truncated: z.boolean().describe('Whether results were truncated (limited to 100 files)'),
})
```

### 3.3 核心调用流程

#### Step 1 — 构建 Tool 对象
通过 `buildTool({ ... } satisfies ToolDef<InputSchema, Output>)` 构造（`src/Tool.ts:783-792`）。GlobTool 显式覆盖了以下默认行为：
- `isConcurrencySafe: () => true` — 可与其他工具并行执行；
- `isReadOnly: () => true` — 不修改文件系统；
- `isSearchOrReadCommand: () => ({ isSearch: true, isRead: false })` — UI 折叠为搜索类型；
- `maxResultSizeChars: 100_000` — 结果持久化阈值。

#### Step 2 — 输入验证（`validateInput`）
逻辑位于 `GlobTool.ts:94-134`：
1. 若提供了 `path`，调用 `expandPath(path)` 转为绝对路径；
2. **SECURITY**：对 UNC 路径（`\\` 或 `//` 开头）直接跳过 `fs.stat`，避免 NTLM 凭证泄漏；
3. 调用 `fs.stat(absolutePath)` 验证目录存在；若不存在，通过 `suggestPathUnderCwd` 给出"是否指当前工作目录下同名路径"的友好提示；
4. 若路径存在但不是目录，返回错误码 2。

#### Step 3 — 权限检查（`checkPermissions`）
逻辑位于 `GlobTool.ts:135-142`，委托给：
```ts
checkReadPermissionForTool(GlobTool, input, appState.toolPermissionContext)
```
该函数在 `src/utils/permissions/filesystem.ts:1030-1194` 中实现，检查链如下：
1. 防御性拦截 UNC 路径；
2. 防御性拦截可疑 Windows 路径模式（ADS、8.3 短名、长路径前缀等）；
3. 检查 Read deny 规则；
4. 检查 Read ask 规则；
5. 若用户已授予 Edit 权限，则隐式允许 Read；
6. 检查路径是否在允许的工作目录内；
7. 检查是否为内部可读路径（session-memory、plans、tool-results 等）；
8. 检查 Read allow 规则；
9. 默认 ask。

#### Step 4 — 执行搜索（`call`）
逻辑位于 `GlobTool.ts:154-176`：

```ts
const limit = globLimits?.maxResults ?? 100
const { files, truncated } = await glob(
  input.pattern,
  GlobTool.getPath(input),   // expandPath(path) 或 getCwd()
  { limit, offset: 0 },
  abortController.signal,
  appState.toolPermissionContext,
)
```

`glob()` 实现在 `src/utils/glob.ts:66-130`，其内部流程：
1. **提取基础目录**：若 `pattern` 是绝对路径，调用 `extractGlobBaseDirectory(pattern)` 将绝对路径拆分为 `baseDir` + `relativePattern`，因为 ripgrep 的 `--glob` 只接受相对模式；
2. **收集忽略模式**：从 `toolPermissionContext` 读取 Read deny 规则，通过 `normalizePatternsToPath` 转为相对于搜索目录的 glob 排除模式；
3. **组装 ripgrep 参数**：
   - `rg --files --glob <pattern> --sort=modified`
   - `--no-ignore`（默认，可通过 `CLAUDE_CODE_GLOB_NO_IGNORE=false` 关闭）
   - `--hidden`（默认，可通过 `CLAUDE_CODE_GLOB_HIDDEN=false` 关闭）
   - 多个 `--glob !<ignorePattern>` 排除 deny 规则文件
   - 多个 `--glob <pluginCacheExclusion>` 排除孤儿插件目录
4. **调用 `ripGrep(args, searchDir, abortSignal)`**：
   - 底层在 `src/utils/ripgrep.ts:345-463`；
   - 支持 system / builtin / embedded 三种 ripgrep 来源；
   - 默认超时：WSL 60s，其他 20s（可通过 `CLAUDE_CODE_GLOB_TIMEOUT_SECONDS` 覆盖）；
   - 对 EAGAIN 错误会自动以单线程模式（`-j 1`）重试一次；
   - 超时且无结果时抛出 `RipgrepTimeoutError`；
   - 返回相对路径数组；
5. **路径处理**：将 ripgrep 返回的相对路径转为绝对路径，再调用 `toRelativePath` 转为相对于 `cwd` 的路径以节省 token；
6. **截断判断**：若结果数超过 `offset + limit`，设置 `truncated = true`。

#### Step 5 — 结果序列化（`mapToolResultToToolResultBlockParam`）
逻辑位于 `GlobTool.ts:177-197`：
- 若 `filenames.length === 0`，返回 `"No files found"`；
- 否则返回 `filenames.join('\n')`，若被截断则追加提示：
  > "(Results are truncated. Consider using a more specific path or pattern.)"

### 3.4 UI 渲染

`src/tools/GlobTool/UI.tsx` 提供：
- `userFacingName()` → `"Search"`
- `renderToolUseMessage({ pattern, path })` → 显示 `pattern: "xxx", path: "xxx"`
- `renderToolUseErrorMessage(result, { verbose })` → 对包含 `FILE_NOT_FOUND_CWD_NOTE` 的错误显示简化的 "File not found" 或 "Error searching files"
- `renderToolResultMessage` **直接复用 GrepTool 的实现**（`UI.tsx:53`：`export const renderToolResultMessage = GrepTool.renderToolResultMessage`），因此 Glob 结果在 UI 上的展示风格与 Grep 完全一致。
- `getToolUseSummary(input)` → 截断后的 `pattern` 字符串，用于紧凑视图。

---

## 四、关键代码路径与文件引用

| 功能 | 文件 | 行号范围 |
|------|------|----------|
| Tool 定义与构建器 | `src/Tool.ts` | 362-792 |
| GlobTool 主实现 | `src/tools/GlobTool/GlobTool.ts` | 1-198 |
| GlobTool UI | `src/tools/GlobTool/UI.tsx` | 1-63 |
| 名称/描述常量 | `src/tools/GlobTool/prompt.ts` | 1-7 |
| glob 执行引擎 | `src/utils/glob.ts` | 1-130 |
| ripgrep 封装 | `src/utils/ripgrep.ts` | 1-679 |
| 读取权限检查 | `src/utils/permissions/filesystem.ts` | 1030-1194 |
| 通配符规则匹配 | `src/utils/permissions/shellRuleMatching.ts` | 90-154 |
| 路径展开/相对化 | `src/utils/path.ts` | 32-99 |
| 文件不存在建议 | `src/utils/file.ts` | 213-267 |
| 文件系统抽象 | `src/utils/fsOperations.ts` | 1-770 |
| 当前工作目录 | `src/utils/cwd.ts` | 1-32 |
| GrepTool（UI 复用源） | `src/tools/GrepTool/GrepTool.ts` | 160-577 |
| 全局工具注册 | `src/tools.ts` | 1-389 |
| 异步 Agent 允许列表 | `src/constants/tools.ts` | 55-71 |
| 微压缩可压缩工具 | `src/services/compact/microCompact.ts` | 41-50 |
| Bridge 活动追踪 | `src/bridge/sessionRunner.ts` | 70-89 |

---

## 五、依赖与外部交互

### 5.1 运行时依赖

1. **ripgrep (rg)**
   - 三种供应模式：system（用户系统 PATH）、builtin（vendored 二进制）、embedded（Bun 内置，通过 `argv0='rg'` 自调度）。
   - macOS 下首次使用会尝试对 builtin 二进制做 ad-hoc codesign 并移除 quarantine xattr。

2. **Zod v4**
   - 输入/输出 schema 定义与运行时校验。

3. **React (Ink)**
   - `UI.tsx` 使用 React 节点渲染终端 UI。

4. **`ignore` npm 包**
   - 在 `src/utils/permissions/filesystem.ts` 中用于将 permission deny 规则转换为文件排除逻辑。

### 5.2 上游调用方

- **`src/tools.ts`**：`getAllBaseTools()` 将 GlobTool 注入工具池。注意：若 `hasEmbeddedSearchTools()` 返回 true（Ant 原生构建中 bun 已内嵌 bfs/ugrep），则 GlobTool 与 GrepTool 会被省略，因为 shell 中的 find/grep 已被别名到这些更快工具。
- **`src/constants/tools.ts`**：`ASYNC_AGENT_ALLOWED_TOOLS` 包含 `GLOB_TOOL_NAME`，允许子代理调用。
- **`src/services/compact/microCompact.ts`**：`COMPACTABLE_TOOLS` 包含 `GLOB_TOOL_NAME`，其 tool_result 会被纳入微压缩/缓存编辑策略。
- **`src/bridge/sessionRunner.ts`**：Bridge 将 Glob/GlobTool 映射为活动摘要中的 "Searching"。

### 5.3 下游被调用方

- **`src/utils/glob.ts`**：`glob()` 是 GlobTool 唯一的实际搜索执行者。
- **`src/utils/ripgrep.ts`**：`ripGrep()` 被 `glob()` 调用。
- **`src/utils/permissions/filesystem.ts`**：`checkReadPermissionForTool()` 被 GlobTool 的 `checkPermissions` 调用。
- **`src/tools/GrepTool/GrepTool.ts`**：`renderToolResultMessage` 被 GlobTool UI 直接复用。

---

## 六、风险、边界与改进建议

### 6.1 已知边界与风险

1. **结果硬截断在 100 条**
   - `globLimits?.maxResults ?? 100` 的默认值对超大仓库（如 20 万文件的 monorepo）非常保守。模型若未注意到 `truncated` 标志，可能误以为已穷尽文件列表。
   - **缓解**：`mapToolResultToToolResultBlockParam` 会在截断时追加文字提示，但模型仍可能忽略。

2. **ripgrep 超时与失败**
   - WSL 默认 60s、其他平台 20s。在极深目录或网络文件系统上可能超时。
   - 超时且无结果时抛出 `RipgrepTimeoutError`，会中断当前 agent turn；若部分结果已产出，则返回部分结果（最后一行被丢弃以防不完整）。

3. **权限检查的"隐式 Edit→Read"**
   - `checkReadPermissionForTool` 第 5 步：若用户授予了 Edit 权限，则自动允许 Read。这在安全设计上是合理的，但用户可能未意识到 Edit 规则会"顺带"开放 Glob。

4. **UNC 路径的防御性跳过**
   - `validateInput` 和 `checkReadPermissionForTool` 均对 UNC 路径做短路处理。`validateInput` 中直接 `return { result: true }`，将 UNC 路径的验证推迟到权限检查阶段。这不会导致漏洞，但逻辑上略显分散。

5. **无原生测试覆盖**
   - 在仓库中未找到专门针对 `GlobTool` 或 `src/utils/glob.ts` 的单元测试文件（`*.test.ts`）。相关行为可能由集成测试或 GrepTool 的测试间接覆盖。

6. **路径相对化的歧义**
   - `toRelativePath` 对位于 `cwd` 外部的路径保留绝对路径。若模型在后续调用中将这些绝对路径传给其他工具（如 Read），可能触发权限 ask（因为 Read 工具也做工作目录检查）。

7. **环境变量行为不一致风险**
   - `CLAUDE_CODE_GLOB_NO_IGNORE` 默认 `true`（不尊重 `.gitignore`），而 `CLAUDE_CODE_GLOB_HIDDEN` 默认 `true`（包含隐藏文件）。这与用户直觉可能相反，但 prompt 中未明确告知模型这些默认值。

### 6.2 改进建议

1. **增加分页/offset 支持到输入 schema**
   - 当前 `offset` 在 `call` 中硬编码为 `0`。若 schema 暴露 `offset` 参数，模型可在截断后自动翻页，避免遗漏文件。

2. **提升默认 limit 或做动态调整**
   - 可根据仓库文件总数（利用 `countFilesRoundedRg` 的缓存计数）动态建议更合适的 limit，或在截断提示中明确告知"共找到 N 个文件，仅展示前 100 个"。

3. **补充单元测试**
   - 建议为 `src/utils/glob.ts` 的 `extractGlobBaseDirectory` 和 `glob()` 增加测试，覆盖：
     - 绝对路径 pattern 的 baseDir 提取；
     - Windows 驱动器根路径（`C:/*.txt`）；
     - 权限 deny 规则转换为 `--glob !` 参数的正确性；
     - 截断逻辑（`limit + offset`）。

4. **统一 UNC 路径处理**
   - 可考虑在 `expandPath` 或 `getPath` 层统一拦截 UNC 路径并抛出更明确的验证错误，而不是在 `validateInput` 中静默通过。

5. **在 prompt/description 中补充默认值说明**
   - 在 `prompt.ts` 的描述文本中增加一句："By default, hidden files are included and .gitignore is ignored." 帮助模型更好地理解搜索范围。

6. **考虑与 GrepTool 的代码复用进一步抽象**
   - GlobTool 与 GrepTool 在 `validateInput`、`checkPermissions`、`preparePermissionMatcher`、`renderToolResultMessage` 上高度相似。可提取一个 `BaseSearchTool` 或高阶工厂减少重复。

---

*文档结束*
