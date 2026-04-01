# Research: src/utils/diagLogs.ts

## 场景与职责

该模块提供诊断日志记录能力，用于在容器或受限环境中向 `session-ingress` 上报运行状态（如启动、MCP 连接、设置同步等事件）。**关键约束：不得记录任何 PII**（文件路径、项目名、仓库名、prompt 内容等均禁止传入）。日志通过环境变量指定的文件路径以 NDJSON（Newline Delimited JSON）形式追加写入。

## 功能点目的

1. **同步写入诊断日志 (`logForDiagnosticsNoPII`)**
   - 读取 `CLAUDE_CODE_DIAGNOSTICS_FILE` 环境变量作为目标日志文件。
   - 构造包含 `timestamp`、`level`、`event`、`data` 的 JSON 行并追加。
   - 若目录不存在，自动创建目录后重试；若仍失败则静默丢弃（避免日志故障影响主流程）。
   - 使用 `getFsImplementation()` 获取文件系统实现，便于测试时注入 mock。

2. **异步函数诊断耗时包装器 (`withDiagnosticsTiming`)**
   - 在执行前后分别记录 `{event}_started` 和 `{event}_completed`（或 `{event}_failed`）。
   - 自动计算并记录 `duration_ms`。
   - 支持可选的 `getData` 回调，从执行结果中提取额外字段写入完成日志。
   - 异常时记录 `error` 级别日志并重新抛出原异常，不吞没错误。

## 具体技术实现

- **同步 IO**：`logForDiagnosticsNoPII` 使用 `fs.appendFileSync`，因为调用方可能处于同步上下文（如初始化阶段）。
- **JSON 序列化**：通过 `jsonStringify`（来自 `slowOperations.js`）包装，带有慢操作检测。
- **容错写入逻辑**：
  ```ts
  try {
    fs.appendFileSync(logFile, line)
  } catch {
    try {
      fs.mkdirSync(dirname(logFile))
      fs.appendFileSync(logFile, line)
    } catch {
      // 静默失败
    }
  }
  ```
- **类型安全**：`DiagnosticLogLevel` 限定为 `'debug' | 'info' | 'warn' | 'error'`；`DiagnosticLogEntry` 结构化类型约束日志格式。

## 关键代码路径与文件引用

- 当前文件：`src/utils/diagLogs.ts`
- 被调用方（广泛分布于初始化、桥接、CLI、API、设置同步、插件、MCP 等模块）：
  - `src/entrypoints/init.ts`
  - `src/main.tsx`
  - `src/bridge/bridgeMain.ts` / `src/bridge/replBridge.ts` / `src/bridge/remoteBridgeCore.ts`
  - `src/services/api/sessionIngress.ts` / `src/services/api/claude.ts`
  - `src/services/settingsSync/index.ts`
  - `src/hooks/useManagePlugins.ts`
  - `src/cli/structuredIO.ts` / `src/cli/remoteIO.ts` / `src/cli/print.ts`
  - `src/cli/transports/*`
  - `src/utils/config.ts` / `src/utils/sessionStart.ts` / `src/utils/sessionActivity.ts`
  - `src/utils/settings/settings.ts` / `src/utils/settings/mdm/settings.ts`
  - 以及大量其他 utils 和 services
- 依赖：
  - `src/utils/fsOperations.js` → `getFsImplementation`
  - `src/utils/slowOperations.js` → `jsonStringify`

## 依赖与外部交互

| 依赖 | 说明 |
|------|------|
| `process.env.CLAUDE_CODE_DIAGNOSTICS_FILE` | 日志文件路径，未设置时跳过记录 |
| `getFsImplementation()` | 抽象文件系统，测试可替换为内存 FS |
| `jsonStringify` | 带慢操作检测的 JSON 序列化 |

## 风险、边界与改进建议

- **风险**：注释强调“MUST NOT be called with any PII”，但依赖人工审查保证；若调用方误传敏感数据，将直接写入持久化日志文件。
- **边界**：同步文件追加在日志量极大时可能成为性能瓶颈（虽然当前用于稀疏事件）。
- **边界**：`withDiagnosticsTiming` 在异常时仅记录 `duration_ms`，不记录异常详情（设计如此，防止泄露敏感错误信息）。
- **改进建议**：
  1. 增加运行时 PII 扫描 heuristic（如检测常见路径模式、email、token 格式），在检测到潜在 PII 时截断或告警。
  2. 考虑引入日志缓冲 + 批量 flush，减少高频事件下的同步 IO 开销。
  3. 为 `logForDiagnosticsNoPII` 增加返回值（如 `boolean` 表示是否写入成功），便于调用方在关键诊断路径上感知失败。
