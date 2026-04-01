# execFileNoThrow.ts 研究文档

## 场景与职责

`execFileNoThrow.ts` 是 Claude Code 中子进程调用的核心封装层，基于 `execa` 提供跨平台（尤其是 Windows 的 `.bat`/`.cmd` 兼容）的异步命令执行能力。其关键设计原则是**永不抛出**（never throws）：无论命令返回非零退出码、超时、被信号终止，都会 resolve 为一个包含 `stdout`/`stderr`/`code`/`error?` 的结构化对象。这使得调用方可以统一通过 `code === 0` 判断成功，而无需处理异常控制流。

## 功能点目的

1. **高层便捷封装 (`execFileNoThrow`)**
   - 默认超时 10 分钟，`preserveOutputOnError: true`，`useCwd: true`。
   - `useCwd` 选项用于打破初始化阶段的循环依赖：`getCwd()` -> `PersistentShell` -> `logEvent()` -> `execFileNoThrow`。

2. **底层灵活封装 (`execFileNoThrowWithCwd`)**
   - 允许调用方显式指定 `cwd`、`env`、`shell`、`stdin`、`input`、`maxBuffer`、`abortSignal`。
   - 使用 `execa(file, args, { reject: false, ... })` 确保非零退出码不会抛异常。
   - 对 `execa` 结果做后处理：
     - `failed === true` 且 `preserveOutputOnError === true`：返回 `stdout`、`stderr`、`code` 和提取的错误消息。
     - `failed === true` 且 `preserveOutputOnError === false`：返回空输出和 `code`。
     - `failed === false`：返回 `stdout`、`stderr`、`code: 0`。
   - 若 `execa` 自身抛异常（如二进制不存在），catch 后 `logError` 并返回 `code: 1`。

3. **错误消息提取 (`getErrorMessage`)**
   - 优先级：`result.shortMessage`（execa 人类可读摘要，含信号信息）> `result.signal` > 字符串化的 `errorCode`。

4. **向后兼容导出 (`execSyncWithDefaults_DEPRECATED`)**
   - 从 `execFileNoThrowPortable.ts` 重新导出，供仍需同步调用的旧代码使用。

## 具体技术实现

### 类型签名

```ts
type ExecFileOptions = {
  abortSignal?: AbortSignal
  timeout?: number
  preserveOutputOnError?: boolean
  useCwd?: boolean
  env?: NodeJS.ProcessEnv
  stdin?: 'ignore' | 'inherit' | 'pipe'
  input?: string
}

export function execFileNoThrow(
  file: string,
  args: string[],
  options?: ExecFileOptions,
): Promise<{ stdout: string; stderr: string; code: number; error?: string }>
```

### 默认选项合并

```ts
export function execFileNoThrow(
  file, args,
  options = {
    timeout: 10 * SECONDS_IN_MINUTE * MS_IN_SECOND, // 600_000 ms
    preserveOutputOnError: true,
    useCwd: true,
  },
) { ... }
```

### `execFileNoThrowWithCwd` 的 Promise 包装

- 整个 `execa(...)` 调用被包裹在 `new Promise(resolve => { ... })` 中。
- `.then`/`.catch` 回调中均使用 `void resolve(...)` 确保不会抛到外层。
- 这种写法在 TypeScript 中略显冗余（`execa` with `reject: false` 已经返回 `Promise<Result>`），但提供了额外的 catch 保险。

## 关键代码路径与文件引用

- **本文件**: `src/utils/execFileNoThrow.ts`
- **CWD 获取**: `src/utils/cwd.js` (`getCwd`)
- **日志**: `src/utils/log.js` (`logError`)
- **同步封装**: `src/utils/execFileNoThrowPortable.ts` (`execSyncWithDefaults_DEPRECATED`)
- **主要调用方**:
  - `src/utils/git.ts`（大量 Git 命令）
  - `src/utils/ghPrStatus.ts`
  - `src/utils/worktree.ts`
  - `src/utils/genericProcessUtils.ts`
  - `src/utils/fullscreen.ts`
  - `src/utils/localInstaller.ts`
  - `src/utils/desktopDeepLink.ts`
  - `src/utils/imagePaste.ts`
  - `src/utils/envDynamic.ts`
  - `src/utils/doctorDiagnostic.ts`
  - `src/utils/getWorktreePaths.ts`
  - `src/utils/appleTerminalBackup.ts`
  - `src/utils/completionCache.ts`
  - `src/utils/gitDiff.ts`
  - `src/utils/ripgrep.ts`
  - `src/utils/exampleCommands.ts`（本批次同目录文件）
  - `src/utils/pdf.ts`
  - `src/utils/screenshotClipboard.ts`
  - `src/utils/commitAttribution.ts`
  - `src/utils/browser.ts`
  - `src/utils/autoUpdater.ts`
  - `src/utils/ide.ts`
  - `src/utils/teleport.tsx`
  - `src/utils/auth.ts`
  - `src/utils/tmuxSocket.ts`

## 依赖与外部交互

- **第三方库**: `execa`（核心子进程封装）
- **Node 内置**: 无直接导入
- **内部模块**: `src/utils/cwd.js`, `src/utils/log.js`, `src/utils/execFileNoThrowPortable.ts`

## 风险、边界与改进建议

1. **超大 stdout/stderr 的内存风险**
   - `execa` 默认将完整输出缓冲在内存中。某些命令（如 `git log --all --name-only` 在巨型仓库中）可能产生数百 MB 输出，导致进程 OOM。建议：为已知大输出调用方提供 `maxBuffer` 限制，或支持流式输出接口。

2. **`reject: false` 下 execa 仍可能抛异常**
   - 若 `file` 不存在（ENOENT）或权限不足（EACCES），`execa` 在启动阶段就会抛异常。当前 catch 块仅返回 `{ stdout: '', stderr: '', code: 1 }`，调用方无法区分"命令不存在"与"命令执行失败"。建议：在返回对象中增加 `error` 字段的语义化分类（如 `spawn_failed`）。

3. **超时与 `abortSignal` 的交互**
   - `execa` 内部同时支持 `timeout` 和 `signal`。若调用方同时传入两者，需确保行为符合预期（signal 触发时 execa 会 kill 进程并设置 `signal` 字段）。当前无额外封装，行为直接透传。建议：文档化两者优先级。

4. **同步废弃导出的循环依赖风险**
   - `execFileNoThrow.ts` 导出 `execSyncWithDefaults_DEPRECATED`，而该文件又导入 `execFileNoThrow.ts`（`execFileNoThrowPortable.ts` 实际无此导入，但命名上易混淆）。当前无实际循环，但需留意未来重构。

5. **`getErrorMessage` 的类型转换**
   - `result as unknown as ExecaResultWithError` 是不安全的类型断言。若 `execa` 升级后内部字段更名，此处会在运行时静默失败。建议：使用 `execa` 暴露的正式类型或更保守的属性访问。
