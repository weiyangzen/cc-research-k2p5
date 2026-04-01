# execSyncWrapper.ts 研究文档

## 场景与职责

`execSyncWrapper.ts` 是对 Node.js 原生 `child_process.execSync` 的薄封装，增加了 `slowLogging` 慢操作标记，用于在性能分析中识别同步阻塞点。与 `execFileNoThrowPortable.ts` 不同，该模块**不依赖 `execa`**，直接使用 Node 内置 API，并且**会抛出异常**（非零退出码、命令不存在等都会抛）。它被标记为 `@deprecated`，推荐调用方迁移到异步替代方案。

## 功能点目的

1. **带慢操作日志的 `execSync` 封装 (`execSync_DEPRECATED`)**
   - 提供与 `child_process.execSync` 几乎一致的签名，支持 `ExecSyncOptions` 透传。
   - 通过 `slowLogging` 记录命令前 100 个字符，便于在 `--debug` 或性能 trace 中定位同步阻塞。
   - 返回 `Buffer` 或 `string`，取决于调用方是否传入 `encoding` 选项。

## 具体技术实现

### 重载签名

```ts
export function execSync_DEPRECATED(command: string): Buffer
export function execSync_DEPRECATED(
  command: string,
  options: ExecSyncOptionsWithStringEncoding,
): string
export function execSync_DEPRECATED(
  command: string,
  options: ExecSyncOptionsWithBufferEncoding,
): Buffer
export function execSync_DEPRECATED(
  command: string,
  options?: ExecSyncOptions,
): Buffer | string
```

### 实现

```ts
export function execSync_DEPRECATED(
  command: string,
  options?: ExecSyncOptions,
): Buffer | string {
  using _ = slowLogging`execSync: ${command.slice(0, 100)}`
  return nodeExecSync(command, options)
}
```

- `using _` 利用 TypeScript 5.2+ 的 `using` 声明，在函数退出时自动调用 `slowLogging` 返回的 disposable，记录耗时。

## 关键代码路径与文件引用

- **本文件**: `src/utils/execSyncWrapper.ts`
- **Node 内置**: `child_process` (`execSync`, `ExecSyncOptions` 相关类型)
- **慢操作日志**: `src/utils/slowOperations.js` (`slowLogging`)
- **调用方**:
  - `src/utils/which.ts`
  - `src/utils/execSyncWrapper.ts`（无自引用，grep 结果中的 `Docs/research/...` 为研究文档）
  - `src/utils/windowsPaths.ts`
  - `src/utils/promptEditor.ts`

## 依赖与外部交互

- **Node 内置**: `child_process`
- **内部模块**: `src/utils/slowOperations.js`
- **第三方库**: 无

## 风险、边界与改进建议

1. **同步阻塞与异常抛出**
   - `nodeExecSync` 会完全阻塞事件循环直到子进程退出，且对非零退出码直接抛 `Error`。这在交互式 CLI 中会导致明显的 UI 卡顿。建议：所有调用方应尽快迁移到 `execa` + `reject: false` 的异步模式。

2. **调用方数量少但分散**
   - 当前仅 `which.ts`、`windowsPaths.ts`、`promptEditor.ts` 等少数模块使用。建议：优先迁移这些模块，随后删除本文件，避免与 `execFileNoThrowPortable.ts` 的功能重叠。

3. **无跨平台增强**
   - 直接使用 `child_process.execSync`，在 Windows 上需要调用方自行处理 shell 转义和 `.cmd` 兼容性。建议：迁移时统一使用 `execa`，自动获得 Windows 兼容层。

4. **`slowLogging` 的切片长度**
   - 仅记录前 100 字符，对于长命令可能丢失关键参数。建议：异步接口中已使用 200 字符，可同步对齐或完全移除该文件。
