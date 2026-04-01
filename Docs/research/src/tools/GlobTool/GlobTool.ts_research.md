# GlobTool.ts 研究文档

## 场景与职责

`GlobTool.ts` 是 Claude Code 中负责**按文件名模式快速查找文件**的核心工具实现。它向模型暴露一个名为 `Glob` 的工具，允许通过 glob 模式（如 `**/*.ts`、`src/**/*.js`）在指定目录下匹配文件路径。该工具属于**只读搜索类工具**，与 `GrepTool`（按内容搜索）形成互补，共同构成代码库探索的基础设施。

在系统架构中，`GlobTool` 被注册到全局工具池（`src/tools.ts`），在 `hasEmbeddedSearchTools()` 返回 false 时可用。当 Ant 原生构建启用嵌入式搜索工具（bfs/ugrep）时，`GlobTool` 会被隐藏，因为 shell 中的 `find` 命令已被别名到同等功能。该工具还被多个 Agent 的 prompt 引用（如 `planAgent.ts`、`exploreAgent.ts`），作为代码库探索的推荐手段之一。

## 功能点目的

1. **glob 模式文件匹配**：支持 `**/*.js`、`src/**/*.ts` 等标准 glob 语法，帮助模型快速定位文件。
2. **结果截断与保护**：默认最多返回 100 个文件（可通过 `globLimits.maxResults` 覆盖），超出时标记 `truncated: true`，防止上下文爆炸。
3. **路径权限校验**：在调用前验证输入路径是否存在、是否为目录，并检查文件系统权限规则（allow/deny/ask）。
4. **UNC 路径安全防御**：显式跳过以 `\\` 或 `//` 开头的 UNC 路径，防止 NTLM 凭证泄漏或网络资源意外访问。
5. **结果相对化以节省 Token**：将绝对路径转换为相对于 `cwd` 的相对路径返回，降低模型输入长度。
6. **并发安全声明**：标记为 `isConcurrencySafe: true`，允许调度器并行执行多个 Glob 调用。

## 具体技术实现

### 关键流程

#### 1. 工具定义与 Schema
```ts
const inputSchema = lazySchema(() =>
  z.strictObject({
    pattern: z.string().describe('The glob pattern to match files against'),
    path: z.string().optional().describe('The directory to search in...'),
  })
)
```
- 使用 `lazySchema` 延迟构造 Zod schema，避免模块加载时即实例化带来的循环依赖或性能开销。
- `outputSchema` 定义了 `durationMs`、`numFiles`、`filenames`、`truncated` 四个字段。

#### 2. 路径解析与输入校验 (`validateInput`)
- 若用户提供了 `path`，则通过 `expandPath(path)` 展开为绝对路径。
- **UNC 安全闸**：若绝对路径以 `\\` 或 `//` 开头，直接返回 `{ result: true }`，跳过任何文件系统 `stat` 操作。
- 否则调用 `fs.stat(absolutePath)` 校验目录存在性；若 `ENOENT`，则通过 `suggestPathUnderCwd` 尝试给出“是否指当前工作目录下同名路径”的友好提示。
- 若路径存在但非目录，返回 `errorCode: 2` 的校验失败。

#### 3. 权限检查 (`checkPermissions`)
- 委托 `checkReadPermissionForTool(GlobTool, input, appState.toolPermissionContext)` 执行统一的文件系统读权限判定。
- 同时实现了 `preparePermissionMatcher`，将用户输入的 `pattern` 与权限规则中的通配符模式通过 `matchWildcardPattern` 进行匹配，支持如 `Glob(*.config.*)` 这类规则。

#### 4. 核心调用 (`call`)
```ts
const limit = globLimits?.maxResults ?? 100
const { files, truncated } = await glob(
  input.pattern,
  GlobTool.getPath(input),
  { limit, offset: 0 },
  abortController.signal,
  appState.toolPermissionContext,
)
const filenames = files.map(toRelativePath)
```
- `GlobTool.getPath(input)` 逻辑：`path ? expandPath(path) : getCwd()`。
- 调用 `src/utils/glob.ts` 中的 `glob()` 函数，底层使用 **ripgrep** (`rg --files --glob <pattern> --sort=modified`) 实现遍历。
- 结果通过 `toRelativePath` 相对化：若文件在 `cwd` 下则返回相对路径，否则保留绝对路径。

#### 5. 结果序列化 (`mapToolResultToToolResultBlockParam`)
- 若 `filenames.length === 0`，返回 `"No files found"`。
- 否则返回 `filenames.join('\n')`，并在 `truncated` 为 true 时追加提示语 `"(Results are truncated...)"`。
- `extractSearchText` 将文件名数组拼接为换行字符串，用于 transcript 搜索索引。

### 数据结构

| 名称 | 类型 | 说明 |
|------|------|------|
| `InputSchema` | `z.strictObject` | `{ pattern: string, path?: string }` |
| `OutputSchema` | `z.object` | `{ durationMs, numFiles, filenames: string[], truncated: boolean }` |
| `Output` | `z.infer<OutputSchema>` | 工具实际返回的数据结构 |
| `ToolUseContext.globLimits` | `{ maxResults?: number }` | 来自上下文的调用级上限 |

### 协议与命令

- 底层命令由 `src/utils/glob.ts` 组装，核心参数：
  - `rg --files`：仅列出文件，不搜索内容。
  - `--glob <pattern>`：按 glob 过滤。
  - `--sort=modified`：按修改时间排序（最旧在前，与 GrepTool 的“按 mtime 降序”不同，Glob 的排序方向由 ripgrep 默认决定，代码中未做二次排序）。
  - `--no-ignore` / `--hidden`：默认忽略 `.gitignore` 并包含隐藏文件，可通过环境变量 `CLAUDE_CODE_GLOB_NO_IGNORE` 和 `CLAUDE_CODE_GLOB_HIDDEN` 关闭。
  - 追加 `--glob !<ignorePattern>` 排除权限系统定义的读忽略模式。
  - 追加插件缓存排除规则（`getGlobExclusionsForPluginCache`）。

## 关键代码路径与文件引用

| 路径 | 作用 |
|------|------|
| `src/tools/GlobTool/GlobTool.ts` | 本文件，工具主实现 |
| `src/Tool.ts` | `buildTool`、`ToolDef`、`ToolUseContext`、`ValidationResult` 定义 |
| `src/tools.ts` | 全局工具注册池，`getAllBaseTools()` 中条件引入 `GlobTool` |
| `src/utils/glob.ts` | `glob()` 函数，组装 ripgrep 参数并执行搜索 |
| `src/utils/ripgrep.ts` | `ripGrep()`、`RipgrepTimeoutError`，封装子进程调用与超时/重试逻辑 |
| `src/utils/permissions/filesystem.ts` | `checkReadPermissionForTool`、`getFileReadIgnorePatterns`、`normalizePatternsToPath` |
| `src/utils/permissions/shellRuleMatching.ts` | `matchWildcardPattern`，权限规则通配符匹配 |
| `src/utils/path.ts` | `expandPath`、`toRelativePath` |
| `src/utils/file.ts` | `FILE_NOT_FOUND_CWD_NOTE`、`suggestPathUnderCwd` |
| `src/utils/cwd.ts` | `getCwd`（支持 AsyncLocalStorage 覆盖） |
| `src/utils/fsOperations.ts` | `getFsImplementation`，抽象文件系统操作 |
| `src/utils/lazySchema.ts` | `lazySchema`，延迟 schema 构造 |
| `src/components/permissions/PermissionRequest.tsx` | 将 `GlobTool` 映射到 `FilesystemPermissionRequest` UI |
| `src/utils/sessionFileAccessHooks.ts` | PostToolUse hook 中解析 `GlobTool` 输入，追踪 session memory 访问 |

## 依赖与外部交互

### 上游调用方
- **模型 / API 层**：通过 tool_use 调用 `Glob`，输入由模型生成。
- **REPLTool**（`src/tools/REPLTool/primitiveTools.ts`）：在 REPL 环境中将 `GlobTool` 作为原始工具暴露给内部 VM。
- **权限请求 UI**：`PermissionRequest.tsx` 将 `GlobTool` 归类为文件系统工具，统一使用 `FilesystemPermissionRequest` 组件渲染权限弹窗。
- **Session File Access Hooks**：`sessionFileAccessHooks.ts` 解析 `GlobTool` 输入，检测是否访问 `session_memory` 或 `session_transcript`，用于遥测。

### 下游被调用方
- `src/utils/glob.ts`：核心搜索实现。
- `src/utils/ripgrep.ts`：子进程执行层，处理超时、EAGAIN 单线程重试、部分结果返回等容错逻辑。
- `src/utils/permissions/filesystem.ts`：统一读权限判定。

### 环境变量
- `CLAUDE_CODE_GLOB_NO_IGNORE`：默认 `"true"`，控制是否传递 `--no-ignore`。
- `CLAUDE_CODE_GLOB_HIDDEN`：默认 `"true"`，控制是否传递 `--hidden`。
- `CLAUDE_CODE_GLOB_TIMEOUT_SECONDS`：可覆盖 ripgrep 超时时间（默认 WSL 60s，其他 20s）。

## 风险、边界与改进建议

### 风险

1. **ripgrep 超时导致误判为无结果**
   - 若仓库极大或磁盘极慢，`rg` 可能超时。`ripGrep()` 在超时会抛出 `RipgrepTimeoutError`，但 `GlobTool.ts` 的 `call` 方法未显式捕获该异常，异常将向上传播并可能被模型解读为“搜索失败”而非“结果未完整返回”。
   - **建议**：在 `call` 中捕获 `RipgrepTimeoutError`，将其转换为带部分结果的友好输出，或在 `mapToolResultToToolResultBlockParam` 中统一处理。

2. **排序方向与 GrepTool 不一致**
   - `GlobTool` 依赖 `rg --sort=modified`（ripgrep 默认 oldest first），而 `GrepTool` 在拿到结果后会按 `mtimeMs` 降序（最新在前）二次排序。两者行为不一致，可能导致模型对“最近修改文件”的预期产生偏差。
   - **建议**：在 `GlobTool.call` 中对 `files` 按 `mtimeMs` 降序重排，与 `GrepTool` 保持一致。

3. **truncated 标记仅基于 limit，不基于字节数**
   - `maxResultSizeChars: 100_000` 在 `GlobTool` 上声明，但实际截断逻辑由 `globLimits.maxResults ?? 100` 控制。若 100 个文件路径总长度远超 100K，工具结果仍可能在更上层（如 `toolResultStorage.ts`）被二次截断或持久化到磁盘，模型可能收到不一致的截断提示。
   - **建议**：在 `call` 中同时估算结果字符数，当接近 `maxResultSizeChars` 时提前截断并标记 truncated。

4. **UNC 路径跳过 stat 但允许通过权限检查**
   - `validateInput` 对 UNC 路径返回 `{ result: true }`，但 `checkPermissions` 仍可能基于规则允许/拒绝。若权限上下文配置宽松，UNC 路径可能最终进入 `call` 阶段，而 `glob()` 中的 `expandPath` 和 `isAbsolute` 逻辑对 UNC 路径的处理是否安全需进一步审计。
   - **建议**：在 `getPath` 或 `call` 入口处增加显式 UNC 路径拦截，与 `validateInput` 形成防御纵深。

### 边界

- **无递归深度控制**：glob 模式本身由 ripgrep 解析，代码层未限制搜索深度，完全依赖 `rg` 的实现和文件系统性能。
- **无文件类型过滤**： unlike `GrepTool` 支持 `--type`，`GlobTool` 不支持按文件类型过滤，复杂场景下模型需自行在结果中筛选。
- **Offset 固定为 0**：`call` 中硬编码 `offset: 0`，模型无法通过分页获取 100 条以后的结果，只能缩小 pattern 或 path。

### 改进建议

1. **统一搜索工具排序**：与 `GrepTool` 对齐，按修改时间降序返回文件列表。
2. **支持 offset 分页**：将 `offset` 暴露为可选输入参数，或至少在上层支持通过多次调用获取后续结果。
3. **增强超时容错**：在 `call` 中显式捕获 `RipgrepTimeoutError`，返回 `"搜索超时，仅返回部分结果"` 的提示。
4. **结果体积预截断**：在 `call` 中累加 `filenames` 字符数，接近 `maxResultSizeChars` 时提前截断，避免上层二次处理。
5. **支持文件类型过滤**：若需求频繁，可考虑在 `inputSchema` 中增加 `type` 字段，映射到 `rg --type`（虽然 `rg --files --type` 的行为与 `--glob` 并用时需谨慎测试）。
