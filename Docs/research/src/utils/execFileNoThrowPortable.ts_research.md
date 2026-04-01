# execFileNoThrowPortable.ts 研究文档

## 场景与职责

`execFileNoThrowPortable.ts` 提供一层同步子进程执行封装，基于 `execa` 的 `execaSync` 实现。它是 `execFileNoThrow.ts` 中 `execSyncWithDefaults_DEPRECATED` 的实际定义位置，用于兼容仍需阻塞式执行的历史代码路径。模块注释明确将其标记为 **@deprecated**，推荐使用 `execa` 的异步接口替代，因为同步调用会阻塞事件循环并造成性能问题。

## 功能点目的

1. **同步命令执行 (`execSyncWithDefaults_DEPRECATED`)**
   - 基于 `execaSync(command, { shell: true, reject: false, ... })` 执行 shell 命令。
   - 默认超时 10 分钟，`stdio` 为 `['ignore', 'pipe', 'pipe']`。
   - 支持三种调用签名以兼容旧代码：
     - `(command)`
     - `(command, options)`
     - `(command, abortSignal, timeout?)`
   - 返回命令的 `stdout.trim()` 或 `null`（无输出或执行失败时）。
   - 若 `abortSignal` 已 aborted，先调用 `throwIfAborted()` 抛出。

2. **慢操作日志标记 (`slowLogging`)**
   - 使用 `slowLogging` 模板标签记录执行命令的前 200 个字符，便于性能分析时识别同步阻塞点。

## 具体技术实现

### 签名重载与参数归一化

```ts
export function execSyncWithDefaults_DEPRECATED(
  command: string,
  optionsOrAbortSignal?: ExecSyncOptions | AbortSignal,
  timeout = 10 * SECONDS_IN_MINUTE * MS_IN_SECOND,
): string | null {
  let options: ExecSyncOptions
  if (optionsOrAbortSignal === undefined) {
    options = {}
  } else if (optionsOrAbortSignal instanceof AbortSignal) {
    options = { abortSignal: optionsOrAbortSignal, timeout }
  } else {
    options = optionsOrAbortSignal
  }
  // ...
}
```

### 核心执行逻辑

```ts
using _ = slowLogging`exec: ${command.slice(0, 200)}`
try {
  const result = execaSync(command, {
    env: process.env,
    maxBuffer: 1_000_000,
    timeout: finalTimeout,
    cwd: getCwd(),
    stdio,
    shell: true,
    reject: false,
    input,
  })
  if (!result.stdout) return null
  return result.stdout.trim() || null
} catch {
  return null
}
```

- `reject: false` 保证非零退出码不会抛异常；但 `execaSync` 在进程无法启动时仍可能抛异常，因此外层有 `try/catch`。
- `getCwd()` 来自 `src/utils/cwd.js`。

## 关键代码路径与文件引用

- **本文件**: `src/utils/execFileNoThrowPortable.ts`
- **CWD 获取**: `src/utils/cwd.js` (`getCwd`)
- **慢操作日志**: `src/utils/slowOperations.js` (`slowLogging`)
- **重新导出位置**: `src/utils/execFileNoThrow.ts` (`export { execSyncWithDefaults_DEPRECATED } from './execFileNoThrowPortable.js'`)
- **调用方**:
  - `src/utils/execFileNoThrow.ts`（重新导出）
  - `src/utils/which.ts`
  - `src/utils/windowsPaths.ts`
  - `src/utils/promptEditor.ts`
  - `src/utils/auth.ts`（通过 `execFileNoThrow.ts` 的重新导出）

## 依赖与外部交互

- **第三方库**: `execa`（`execaSync`）
- **Node 内置**: 无直接导入
- **内部模块**: `src/utils/cwd.js`, `src/utils/slowOperations.js`

## 风险、边界与改进建议

1. **同步调用阻塞事件循环**
   - 模块注释已明确指出这是主要风险。任何耗时超过几毫秒的命令都会冻结 UI。建议：全面审计调用方，逐步迁移到 `execFileNoThrow` 或 `execa` 异步接口。

2. **`catch { return null }` 的静默失败**
   - 无论是命令不存在、权限不足还是信号终止，调用方都仅收到 `null`，无法区分失败原因。这在调试时非常痛苦。建议：至少增加 debug log 记录失败详情。

3. **`maxBuffer: 1_000_000` 的硬编码**
   - 约 1MB 的缓冲上限对某些命令（如大型 `git diff`）可能不足，导致输出被截断。建议：允许调用方通过 `options` 覆盖 `maxBuffer`。

4. **废弃接口的长期存在**
   - 标记为 `@deprecated` 但仍有多个模块依赖。建议：制定迁移计划，在 linter 中增加规则禁止新增调用，并设置移除时间表。

5. **AbortSignal 的同步抛出行为**
   - `abortSignal?.throwIfAborted()` 在已取消时同步抛出 DOMException，与异步接口中返回 `{ code, error }` 的风格不一致。建议：在同步接口中统一返回 `null` 而非抛出，以减少调用方的异常处理分支。
