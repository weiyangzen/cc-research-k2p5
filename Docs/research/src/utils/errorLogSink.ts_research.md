# errorLogSink.ts 研究文档

## 场景与职责

`errorLogSink.ts` 是 Claude Code 的错误日志后端实现模块，负责在应用启动时初始化并将运行时错误持久化到本地磁盘。它与 `log.ts` 解耦，专门处理"重"依赖（文件 I/O、axios 错误解析、JSONL 格式化等），而 `log.ts` 保持轻量，仅做事件队列和内存缓存。该模块只在 `USER_TYPE === 'ant'` 时实际落盘，外部用户仅通过 `log.ts` 获得内存级错误记录。

## 功能点目的

1. **初始化错误日志后端 (`initializeErrorLogSink`)**
   - 在应用启动序列中早于 `initializeAnalyticsSink()` 调用。
   - 幂等设计：多次调用为 no-op。
   - 将 `logError` / `logMCPError` / `logMCPDebug` 的实现注册到 `log.ts` 的 `ErrorLogSink` 接口，并 drain 启动前已排队的错误事件。

2. **JSONL 缓冲写入 (`createJsonlWriter` / `getLogWriter`)**
   - 基于 `bufferedWriter.ts` 构建，缓冲区间隔 1s、最大 50 条或无限字节触发 flush。
   - 按日志文件路径缓存 writer，避免重复创建。
   - 使用同步 `appendFileSync` 写入（因调用方可能是同步上下文），首次写入时若目录不存在则自动 `mkdirSync`。

3. **错误路径管理 (`getErrorsPath` / `getMCPLogsPath`)**
   - 依赖 `CACHE_PATHS`（`cachePaths.ts`），按项目目录（基于 cwd 的 sanitize hash）隔离日志。
   - 文件名格式为 ISO 日期替换 `:` 和 `.` 为 `-`，后缀 `.jsonl`。

4. **Axios 错误增强 (`logErrorImpl`)**
   - 若错误为 axios error，提取 `config.url`、`response.status`、服务端返回的 `message`/`error.message`。
   -  enrich 后的上下文字符串与 stack/message 一并写入 debug log 和 errors JSONL。

5. **MCP 日志分离 (`logMCPErrorImpl` / `logMCPDebugImpl`)**
   - 为每个 MCP server 单独维护一份 JSONL（`mcp-logs-<serverName>/DATE.jsonl`）。
   - 与通用错误日志分离，便于 server 级问题定位。

## 具体技术实现

### 关键数据结构

```ts
type JsonlWriter = {
  write: (obj: object) => void
  flush: () => void
  dispose: () => void
}

type ErrorLogSink = {
  logError: (error: Error) => void
  logMCPError: (serverName: string, error: unknown) => void
  logMCPDebug: (serverName: string, message: string) => void
  getErrorsPath: () => string
  getMCPLogsPath: (serverName: string) => string
}
```

### 关键流程

1. **初始化流程**
   ```
   setup() / subcommand entry
     -> initSinks() (sinks.ts)
       -> initializeErrorLogSink()
         -> attachErrorLogSink({ logErrorImpl, logMCPErrorImpl, logMCPDebugImpl, ... })
           -> 若 errorQueue 非空，立即 drain 到 sink
   ```

2. **错误写入流程**
   ```
   logError(err) (log.ts)
     -> errorLogSink?.logError(err) (errorLogSink.ts)
       -> logForDebugging(...) // 先写 debug log
       -> appendToLog(getErrorsPath(), { error: context + stack })
          -> 仅当 USER_TYPE === 'ant'
          -> getLogWriter(path).write({ timestamp, error, cwd, userType, sessionId, version })
   ```

3. **缓冲 flush 策略**
   - `bufferedWriter.ts` 在 `maxBufferSize >= 50` 或 `maxBufferBytes >= Infinity` 时通过 `setImmediate` 做 deferred flush，避免同步 I/O 阻塞渲染/输入主循环。
   - 定时器兜底 1s flush；进程退出时 `registerCleanup` 调用 `dispose()` 确保落盘。

## 关键代码路径与文件引用

- **本文件**: `src/utils/errorLogSink.ts`
- **调用入口**: `src/utils/sinks.ts` (`initSinks`)
- **事件队列与接口**: `src/utils/log.ts` (`attachErrorLogSink`, `logError`, `logMCPError`, `logMCPDebug`)
- **缓冲 writer**: `src/utils/bufferedWriter.ts` (`createBufferedWriter`)
- **缓存路径**: `src/utils/cachePaths.ts` (`CACHE_PATHS`)
- **FS 抽象**: `src/utils/fsOperations.ts` (`getFsImplementation`)
- **会话状态**: `src/bootstrap/state.js` (`getSessionId`)
- **调试日志**: `src/utils/debug.js` (`logForDebugging`)
- **清理注册**: `src/utils/cleanupRegistry.js` (`registerCleanup`)
- **JSON 序列化**: `src/utils/slowOperations.js` (`jsonStringify`)

## 依赖与外部交互

- **Node 内置**: `path` (dirname, join)
- **第三方库**: `axios`（错误类型检测）
- **内部模块**: 如上关键代码路径所列
- **环境变量**: `process.env.USER_TYPE`（决定实际落盘权限）
- **运行时宏**: `MACRO.VERSION`

## 风险、边界与改进建议

1. **同步 I/O 在异步路径中的隐患**
   - `appendFileSync`/`mkdirSync` 在 writer 的 `writeFn` 中同步执行。虽然 bufferedWriter 通过 deferred flush 将其移出用户代码路径，但在高错误率场景下仍可能阻塞事件循环。建议：评估是否可改为异步写入，或在 worker thread 中落盘。

2. **目录不存在时的 catch-all 处理**
   - `getLogWriter` 中对 `appendFileSync` 的 catch 块直接假设错误原因是目录缺失，然后 `mkdirSync` 并重试。若错误由权限（EACCES）或磁盘满引起，重试仍会失败，可能抛出未捕获异常。建议：细化 errno 判断，仅对 ENOENT 做目录创建。

3. **ant-only 落盘逻辑的硬编码**
   - `appendToLog` 中 `process.env.USER_TYPE !== 'ant'` 直接 return。若未来需要为其他用户类型开启错误收集，需改动多处。建议：提取为配置函数或 feature flag。

4. **MCP 日志无大小/轮转限制**
   - MCP 日志按天拆分，但单日文件无限增长。长时间运行或高频 MCP 调用可能导致单文件过大。建议：增加按大小轮转或保留 N 天的清理策略。

5. **测试接口暴露**
   - `_flushLogWritersForTesting` 和 `_clearLogWritersForTesting` 为内部测试用，若被生产代码误用可能导致日志丢失。建议：在构建时 strip 或加 `/* @internal */` 文档标记。
