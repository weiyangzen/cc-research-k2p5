# Research: src/utils/authFileDescriptor.ts

## 场景与职责

`src/utils/authFileDescriptor.ts` 是 **Claude Code Remote (CCR)** 场景下的凭证注入适配层。CCR 的 Go 语言 env-manager 在启动 Node 进程时，通过 `cmd.ExtraFiles` 将 OAuth token 和 API key 以**文件描述符 (File Descriptor, FD)** 的形式传递给子进程。由于 pipe FD 无法跨越 `tmux`、shell 边界或 `exec` 调用被子孙进程继承，本模块同时实现了**磁盘回退机制**：在首次成功从 FD 读取后，将 token 写入 CCR 容器内的固定路径，供后续子进程读取。

该模块是 CCR 安全模型的重要组成部分：通过 FD 传递可以避免在进程环境变量中直接暴露敏感 token，降低在 `/proc/*/environ` 或容器快照中泄露的风险。

## 功能点目的

### 1. `getOAuthTokenFromFileDescriptor(): string | null`
读取 CCR 注入的 OAuth token。
- 环境变量：`CLAUDE_CODE_OAUTH_TOKEN_FILE_DESCRIPTOR`
- 回退文件：`/home/claude/.claude/remote/.oauth_token`

### 2. `getApiKeyFromFileDescriptor(): string | null`
读取 CCR 注入的 API key。
- 环境变量：`CLAUDE_CODE_API_KEY_FILE_DESCRIPTOR`
- 回退文件：`/home/claude/.claude/remote/.api_key`

### 3. `maybePersistTokenForSubprocesses(path, token, tokenName)`
在 CCR 环境中（`CLAUDE_CODE_REMOTE` 为 truthy），将成功读取的 token 以 `0o600` 权限写入固定目录，目录权限为 `0o700`。该操作是“尽力而为 (best-effort)”，失败仅记录 debug log，不抛异常。

### 4. `readTokenFromWellKnownFile(path, tokenName): string | null`
从磁盘回退路径读取 token。对 `ENOENT` 保持静默（预期行为，因为非 CCR 环境不存在该路径），其他错误（如 `EACCES`）记录 debug log。

### 5. `getCredentialFromFd(options): string | null`
内部的统一读取逻辑，定义了**优先级顺序**：
1. **全局内存缓存**（`bootstrap/state.ts` 中的 `oauthTokenFromFd` / `apiKeyFromFd`）。
2. **文件描述符**：通过 `/dev/fd/${fd}`（macOS/FreeBSD）或 `/proc/self/fd/${fd}`（Linux）读取。
3. **磁盘回退文件**：当 FD 环境变量不存在或读取失败时尝试。

## 具体技术实现

### 关键流程：统一凭证读取
```ts
function getCredentialFromFd({ envVar, wellKnownPath, label, getCached, setCached })
```

```
getCredentialFromFd
  ├─ 检查 bootstrap/state 中的缓存 (getCached)
  │    └─ 若已缓存（包括 null），直接返回
  ├─ 读取 process.env[envVar]
  │    ├─ 不存在 → 尝试 wellKnownPath (readTokenFromWellKnownFile)
  │    └─ 存在 → 解析为整数 fd
  ├─ 通过平台特定路径读取 FD
  │    ├─ darwin/freebsd: /dev/fd/${fd}
  │    └─ linux: /proc/self/fd/${fd}
  ├─ 读取成功 → setCached(token) + maybePersistTokenForSubprocesses
  └─ 读取失败 → 尝试 wellKnownPath → setCached(result)
```

### 平台差异处理
```ts
const fdPath =
  process.platform === 'darwin' || process.platform === 'freebsd'
    ? `/dev/fd/${fd}`
    : `/proc/self/fd/${fd}`
```
- `/proc/self/fd` 是 Linux 的符号链接目录，读取它会得到 pipe 的另一端内容。
- `/dev/fd` 是 BSD/macOS 的等价物。

### 权限控制
```ts
mkdirSync(CCR_TOKEN_DIR, { recursive: true, mode: 0o700 })
writeFileSync(path, token, { encoding: 'utf8', mode: 0o600 })
```
- 目录仅所有者可读写执行（`0o700`）。
- 文件仅所有者可读写（`0o600`）。

### 缓存机制
缓存存储在 `src/bootstrap/state.ts` 中：
```ts
// bootstrap/state.ts
oauthTokenFromFd: string | null | undefined
apiKeyFromFd: string | null | undefined
```
`undefined` 表示“尚未尝试读取”，`null` 表示“已尝试但无有效凭证”。这种区分避免了重复尝试已失败的读取路径。

## 关键代码路径与文件引用

| 功能 | 代码位置 | 依赖 |
|------|---------|------|
| OAuth FD 读取 | `getOAuthTokenFromFileDescriptor` L173-181 | `src/bootstrap/state.ts` (`getOauthTokenFromFd`, `setOauthTokenFromFd`) |
| API Key FD 读取 | `getApiKeyFromFileDescriptor` L188-196 | `src/bootstrap/state.ts` (`getApiKeyFromFd`, `setApiKeyFromFd`) |
| 统一读取逻辑 | `getCredentialFromFd` L97-166 | `src/utils/fsOperations.ts` (`getFsImplementation`), `src/utils/errors.ts` (`errorMessage`, `isENOENT`) |
| 持久化到磁盘 | `maybePersistTokenForSubprocesses` L30-50 | `src/utils/envUtils.ts` (`isEnvTruthy`), `src/utils/debug.ts` (`logForDebugging`), `src/utils/errors.ts` (`errorMessage`) |
| 磁盘回退读取 | `readTokenFromWellKnownFile` L57-82 | `src/utils/fsOperations.ts` (`getFsImplementation`) |

### 调用方
- `src/utils/auth.ts`：
  - `getAuthTokenSource()` 调用 `getOAuthTokenFromFileDescriptor()`
  - `getAnthropicApiKeyWithSource()` 调用 `getApiKeyFromFileDescriptor()`
  - `getClaudeAIOAuthTokens()` 调用 `getOAuthTokenFromFileDescriptor()`
  - `getClaudeAIOAuthTokensAsync()` 调用 `getOAuthTokenFromFileDescriptor()`

**注意**：本模块没有任何外部直接调用方，所有消费均通过 `auth.ts` 间接进行。

## 依赖与外部交互

### 上游依赖
- **`src/bootstrap/state.ts`**：提供 FD 读取结果的进程级缓存（getter/setter）。这是该模块唯一的“状态ful”依赖。
- **`src/utils/fsOperations.ts`**：通过 `getFsImplementation()` 获取文件系统操作实现。在测试或特殊环境中可被 mock。
- **`src/utils/envUtils.ts`**：`isEnvTruthy()` 用于判断 `CLAUDE_CODE_REMOTE`。
- **`src/utils/debug.ts`**：`logForDebugging()` 记录诊断日志。
- **`src/utils/errors.ts`**：`errorMessage()` 和 `isENOENT()` 用于错误处理与分类。

### 外部系统交互
- **Go env-manager (CCR)**：通过 `cmd.ExtraFiles` 传入 pipe FD，并在环境变量中告知 FD 编号。
- **Linux `/proc` 文件系统**：`/proc/self/fd/${fd}` 是读取 FD 内容的核心依赖。
- **macOS `/dev/fd`**：BSD 系平台的等价路径。

## 风险、边界与改进建议

### 风险与边界
1. **FD 读取是一次性的**：pipe FD 在首次读取后会被耗尽（drained）。如果某个调用方在 `getCredentialFromFd` 之前自行读取了 FD，后续调用将获得空内容。当前依赖 `bootstrap/state.ts` 的缓存来避免重复读取，但无法防御外部代码的误操作。
2. **环境变量与 FD 不同步**：子进程可能继承 `CLAUDE_CODE_OAUTH_TOKEN_FILE_DESCRIPTOR` 环境变量，但未继承实际的 FD（例如通过 `tmux` 或 `ssh` 再启动）。此时 `readFileSync` 会抛出 `ENXIO`，代码已正确处理并回退到磁盘文件，但这是一个隐晦的容错路径。
3. **磁盘回退的安全降级**：虽然 FD 传递的设计初衷是避免 token 落盘，但 `maybePersistTokenForSubprocesses` 为了子进程可用性还是将 token 写入了磁盘。这构成了安全模型的降级——容器内的任何进程（以 `claude` 用户运行）都可以读取 `/home/claude/.claude/remote/.oauth_token`。
4. **无 Windows 支持**：代码中仅处理了 `darwin`、`freebsd` 和默认 Linux 路径，未考虑 Windows 的 FD 传递机制（Windows 无 `/proc/self/fd` 概念，CCR 目前似乎也不支持 Windows）。
5. **同步 FS 调用的 lint 豁免**：模块中多次使用 `// eslint-disable-next-line custom-rules/no-sync-fs` 来豁免同步文件操作。虽然注释说明了这是“one-shot startup write/read”，但在高并发启动场景下仍可能阻塞事件循环。

### 改进建议
- **FD 读取原子化保护**：考虑在读取 FD 前使用 `fcntl(F_SETLK)` 或类似机制锁定 FD，防止多线程/多进程同时读取导致竞争（虽然 Node 单线程，但子进程可能并行）。
- **磁盘回退的 TTL 清理**：为持久化到磁盘的 token 文件增加过期时间（如写入 mtime，超过 24 小时自动删除），减少 token 长期落盘的风险。
- **更细粒度的平台检测**：将平台判断提取为可测试的辅助函数，并为未来可能的 Windows WSL/Container 场景预留扩展点。
- **缓存与 FD 分离**：当前缓存与 `bootstrap/state.ts` 紧耦合。可考虑将缓存逻辑内聚到本模块，减少跨模块状态依赖，提升可测试性。
