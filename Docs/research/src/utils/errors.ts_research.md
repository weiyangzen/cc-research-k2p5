# errors.ts 研究文档

## 场景与职责

`errors.ts` 是 Claude Code 的全局错误类型与错误工具函数库。它集中定义了业务级异常类（如 `ClaudeError`、`ShellError`、`ConfigParseError`）以及跨模块复用的错误判定/转换工具（如 `isAbortError`、`toError`、`classifyAxiosError`、`isFsInaccessible`）。该模块被大量上游模块引用，是错误处理策略的单一可信来源。

## 功能点目的

1. **业务异常类定义**
   - `ClaudeError`: 基类异常，自动将 `constructor.name` 设为 `this.name`。
   - `MalformedCommandError`: 命令解析失败标记。
   - `AbortError`: 用户/系统取消操作，与 DOM `AbortError` 及 Anthropic SDK 的 `APIUserAbortError` 区分兼容。
   - `ConfigParseError`: 配置文件解析失败，携带 `filePath` 和 fallback `defaultConfig`。
   - `ShellError`: 子进程执行失败，携带 `stdout`/`stderr`/`code`/`interrupted`。
   - `TeleportOperationError`: teleport 操作失败，区分内部 message 与展示用 `formattedMessage`。
   - `TelemetrySafeError_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS`: 显式声明可安全上报遥测的错误，强制开发者通过冗长类名做人工 PII 审查。

2. **Abort 错误统一判定 (`isAbortError`)**
   - 覆盖自定义 `AbortError`、SDK `APIUserAbortError`、DOM `AbortError`（通过 `e.name === 'AbortError'`）。
   - 注释特别指出：SDK 类在 minified build 中 `constructor.name` 会被 mangled，因此必须用 `instanceof` 而非字符串匹配。

3. **错误实用函数**
   - `toError`: 将 `unknown` 安全转为 `Error`。
   - `errorMessage`: 提取可读的字符串消息。
   - `getErrnoCode` / `isENOENT` / `getErrnoPath`: 替代 `(e as NodeJS.ErrnoException).code` 的类型不安全写法。
   - `shortErrorStack`: 截断 stack trace 顶部 N 帧，减少向模型传递 tool_result 时的 token 浪费。
   - `isFsInaccessible`: 统一覆盖 `ENOENT`/`EACCES`/`EPERM`/`ENOTDIR`/`ELOOP`，用于 fs 操作 catch 块后的预期失败判定。

4. **Axios 错误分类 (`classifyAxiosError`)**
   - 将 axios 错误归纳为 `auth` (401/403)、`timeout` (ECONNABORTED)、`network` (ECONNREFUSED/ENOTFOUND)、`http` (其他)、`other` (非 axios)。
   - 通过检查 `e.isAxiosError` 标记（与 `axios.isAxiosError` 等价）保持模块对 axios 的弱依赖（仅运行时类型检查，不导入类型）。

## 具体技术实现

### 关键类型

```ts
export type AxiosErrorKind =
  | 'auth'
  | 'timeout'
  | 'network'
  | 'http'
  | 'other'

export function classifyAxiosError(e: unknown): {
  kind: AxiosErrorKind
  status?: number
  message: string
}
```

### `isAbortError` 实现细节

```ts
export function isAbortError(e: unknown): boolean {
  return (
    e instanceof AbortError ||
    e instanceof APIUserAbortError ||
    (e instanceof Error && e.name === 'AbortError')
  )
}
```

- 第三项用于捕获 `AbortController.abort()` 产生的 DOMException。

### `shortErrorStack` 算法

1. 若非 `Error` 实例，直接 `String(e)`。
2. 按 `\n` 拆分 `stack`；首行为 header（`Name: message`）。
3. 过滤出以 `at ` 开头的 frame 行。
4. 若 frame 数超过 `maxFrames`（默认 5），截断并重新拼接。

## 关键代码路径与文件引用

- **本文件**: `src/utils/errors.ts`
- **主要调用方**（通过 grep 统计，调用极为广泛）:
  - `src/utils/log.ts` (`toError`)
  - `src/utils/Shell.ts` (`isAbortError`, `ShellError`)
  - `src/services/api/claude.ts` (`isAbortError`, `TelemetrySafeError`)
  - `src/services/api/withRetry.ts` (`classifyAxiosError`)
  - `src/services/api/logging.ts` (`isAbortError`)
  - `src/utils/fsOperations.ts` (`getErrnoCode`)
  - `src/utils/file.ts` (`isENOENT`, `isFsInaccessible`)
  - `src/utils/config.ts` (`ConfigParseError`, `getErrnoCode`)
  - `src/utils/toolErrors.ts` (`toError`, `errorMessage`)
  - `src/utils/teammateMailbox.ts` (`isAbortError`)
  - `src/utils/concurrentSessions.ts` (`isAbortError`)
  - `src/utils/teleport.tsx` (`TeleportOperationError`)
  - `src/utils/auth.ts` (`errorMessage`)
  - 以及 `src/utils/statsCache.ts`, `src/utils/localInstaller.ts`, `src/utils/promptShellExecution.ts`, `src/utils/cronTasks.ts`, `src/utils/authFileDescriptor.ts`, `src/utils/worktree.ts`, `src/utils/sessionEnvironment.ts`, `src/utils/claudeDesktop.ts`, `src/utils/shellConfig.ts`, `src/utils/imageResizer.ts`, `src/utils/readEditContext.ts`, `src/utils/markdownConfigLoader.ts`, `src/utils/completionCache.ts`, `src/utils/hooks.ts`, `src/utils/pasteStore.ts`, `src/utils/heapDumpService.ts`, `src/utils/analyzeContext.ts`, `src/utils/fileHistory.ts`, `src/utils/mcpWebSocketTransport.ts`, `src/utils/cronTasksLock.ts`, `src/utils/queryHelpers.ts`, `src/utils/autoUpdater.ts`, `src/utils/stats.ts`, `src/utils/claudemd.ts`, `src/utils/ide.ts`, `src/utils/sessionIngressAuth.ts`, `src/utils/attachments.ts`, `src/utils/sessionStorage.ts`, `src/utils/tmuxSocket.ts`, `src/utils/plans.ts`, `src/utils/releaseNotes.ts`, `src/utils/tasks.ts`, `src/utils/mcpOutputStorage.ts`, `src/utils/toolResultStorage.ts` 等。

## 依赖与外部交互

- **第三方库**: `@anthropic-ai/sdk`（仅导入 `APIUserAbortError`）
- **Node 内置**: 无直接导入，但依赖 `Error`、`NodeJS.ErrnoException` 类型
- **内部模块**: 无（纯叶子模块，避免循环依赖）

## 风险、边界与改进建议

1. **`classifyAxiosError` 的弱耦合假设**
   - 代码通过 `'isAxiosError' in e` 判断，而非导入 axios。若 axios 未来更改标记属性名，分类会全部落入 `other`。建议：增加单元测试覆盖，或保留对 axios 版本的兼容性断言。

2. **`isFsInaccessible` 的语义边界**
   - 目前包含 `ELOOP`（循环 symlink），但在某些场景下循环 symlink 可能并非"不可访问"而是"路径异常"。建议：文档化各 errno 的纳入理由，或拆分为更细粒度的 predicate。

3. **`TelemetrySafeError` 的类名依赖人工审查**
   - 类名长度虽起到提醒作用，但无法通过静态分析保证消息确实不含 PII。建议：引入自动化扫描（如正则匹配路径/URL/代码片段）作为 CI 门禁。

4. **`shortErrorStack` 对非 V8 stack 的兼容性**
   - 假设 stack 格式为 `Name: message\n    at frame1`。在 SpiderMonkey 或不同 Node 版本中 frame 前缀可能不同。建议：增加对 `"@"` 前缀（Firefox 风格）的兼容，或至少文档化仅支持 V8/Bun 格式。

5. **循环依赖风险**
   - 虽然 `errors.ts` 本身无内部依赖，但几乎所有模块都依赖它。若未来某异常类需要引用业务类型（如 `Message`），极易引入循环依赖。建议：保持该模块为纯工具库，业务异常可拆分为 `errors/business.ts`。
