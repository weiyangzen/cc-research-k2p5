# sessionRunner.ts 研究文档

## 场景与职责

`sessionRunner.ts` 是 **Remote Control 桥接模式中的子进程孵化器（session spawner）**。在多会话桥接（`bridgeMain.ts`）中，当桥接主循环从服务器轮询到新的工作项（work item）时，需要在本机启动一个独立的 Claude Code CLI 子进程来实际执行该会话。`sessionRunner.ts` 负责：

1. 根据平台差异构造正确的子进程启动参数（处理编译二进制 vs npm install 的 node 运行时差异）。
2. 配置子进程环境变量，使其以 SDK stream-json 模式运行，并接入正确的 session ingress 端点。
3. 桥接子进程的标准输入输出（stdin/stdout/stderr），解析 NDJSON 协议流，提取活动状态、权限请求、首条用户消息等事件。
4. 管理子进程生命周期（SIGTERM / SIGKILL）、token 刷新、调试日志与 transcript 记录。

该文件是 `bridgeMain.ts` 与底层操作系统之间的关键粘合层。

## 功能点目的

1. **`createSessionSpawner(deps)`**：工厂函数，返回一个 `SessionSpawner` 对象，其 `spawn(opts, dir)` 方法负责实际创建子进程。
2. **调试与 transcript 文件管理**：根据 `--debug-file`、verbose 模式或 `USER_TYPE=ant` 自动生成日志路径；若指定了 debug file，还会在同目录生成 NDJSON transcript。
3. **NDJSON stdout 解析**：通过 `readline` 逐行解析子进程 stdout，提取：
   - `tool_start` / `text` / `result` / `error` 等活动状态（供 UI 状态行显示）
   - `control_request`（`can_use_tool` 子类型）权限请求（转发给服务器）
   - 首条真实用户消息（用于自动生成会话标题）
4. **stderr 环形缓冲区**：保留最近 10 行 stderr，用于会话失败时的诊断。
5. **token 热更新**：通过 stdin 向子进程发送 `update_environment_variables` 消息，实现运行时会话 access token 的刷新。
6. **跨平台进程终止**：Windows 下 `child.kill()` 不支持信号名，需做平台分支处理。

## 具体技术实现

### 关键流程

#### spawn() 构建流程

```
1. 确定 debugFile 路径（基于 deps.debugFile / verbose / ant 用户）
2. 确定 transcriptPath（若 debugFile 存在，则同目录生成 bridge-transcript-{safeId}.jsonl）
3. 构造子进程 CLI 参数：
   --print --sdk-url <url> --session-id <id> --input-format stream-json --output-format stream-json --replay-user-messages
   [--verbose] [--debug-file <path>] [--permission-mode <mode>]
4. 构造环境变量：
   - 移除 CLAUDE_CODE_OAUTH_TOKEN（强制子进程使用 session access token）
   - 设置 CLAUDE_CODE_ENVIRONMENT_KIND=bridge
   - 可选强制沙盒 CLAUDE_CODE_FORCE_SANDBOX=1
   - 设置 CLAUDE_CODE_SESSION_ACCESS_TOKEN=opts.accessToken
   - 设置 CLAUDE_CODE_POST_FOR_SESSION_INGRESS_V2=1（v1 无害）
   - 若 useCcrV2：设置 CLAUDE_CODE_USE_CCR_V2=1 和 CLAUDE_CODE_WORKER_EPOCH
5. spawn child_process with stdio=['pipe','pipe','pipe']
6. 绑定 stdout readline -> NDJSON 解析 -> 活动提取 / 权限请求 / 首条消息检测
7. 绑定 stderr readline -> 环形缓冲区 / verbose 转发
8. 绑定 child.on('close') -> 解析退出状态 -> resolve done Promise
9. 返回 SessionHandle
```

#### 活动提取（`extractActivities`）

对每一行 NDJSON 进行解析，根据 `type` 字段分发：

- **`assistant`**：遍历 `message.content` 数组。
  - `tool_use` → `tool_start` 活动，使用 `toolSummary()` 生成人类可读摘要（如 "Editing src/foo.ts"）。
  - `text` → `text` 活动，截取前 80 字符作为摘要。
- **`result`**：
  - `subtype === 'success'` → `result` 活动 "Session completed"
  - 其他 subtype → `error` 活动，取 `errors[0]` 或默认错误文本。

活动存储在长度为 `MAX_ACTIVITIES = 10` 的环形缓冲区中，`currentActivity` 始终指向最新一条。

#### 首条用户消息检测（`extractUserMessageText`）

在解析到 `type === 'user'` 的消息时：
- 跳过 `parent_tool_use_id != null`（工具结果包装消息）
- 跳过 `isSynthetic` 和 `isReplay`
- 提取第一个 `text` 类型的 content block，trim 后若非空则触发 `opts.onFirstUserMessage(text)`

#### Token 刷新（`updateAccessToken`）

```ts
handle.writeStdin(
  jsonStringify({
    type: 'update_environment_variables',
    variables: { CLAUDE_CODE_SESSION_ACCESS_TOKEN: token },
  }) + '\n',
)
```

子进程的 `StructuredIO` 会处理该消息并直接更新 `process.env`，使得子进程内部的 `getSessionIngressAuthToken()` 在下次调用时获取新 token。

### 数据结构

- `SessionSpawnerDeps`：孵化器依赖，包含 `execPath`、`scriptArgs`、`env`、`verbose`、`sandbox`、`debugFile`、`permissionMode`、`onDebug`、`onActivity?`、`onPermissionRequest?`。
- `PermissionRequest`：子进程发出的权限请求结构，`type: 'control_request'`，`request.subtype: 'can_use_tool'`。
- `SessionHandle`：返回给调用方的会话句柄，包含 `sessionId`、`done` Promise、`activities` 环形缓冲区、`currentActivity`、`accessToken`、`lastStderr`、`kill()`、`forceKill()`、`writeStdin()`、`updateAccessToken()`。
- `SessionSpawnOpts`：单次 spawn 选项，包含 `sessionId`、`sdkUrl`、`accessToken`、`useCcrV2?`、`workerEpoch?`、`onFirstUserMessage?`。

### 协议与命令

- **子进程协议**：Claude Code CLI 的 SDK stream-json 模式，通过 stdin 接收控制消息，通过 stdout 输出 NDJSON 事件。
- **控制消息**：`update_environment_variables`（StructuredIO 协议）。
- **信号**：SIGTERM（优雅终止）、SIGKILL（强制终止），Windows 下退化为默认 `child.kill()`。

## 关键代码路径与文件引用

| 路径 | 作用 |
|------|------|
| `src/bridge/sessionRunner.ts` | 本文件：SessionSpawner 工厂与实现 |
| `src/bridge/bridgeMain.ts:37` | `import { createSessionSpawner, safeFilenameId }` |
| `src/bridge/bridgeMain.ts:1060-1190` | 调用 `spawner.spawn()`，处理 worktree、状态更新、超时、token 刷新调度 |
| `src/bridge/bridgeMain.ts:1125-1140` | 镜像 `sessionRunner.ts` 的 debug file 路径计算逻辑 |
| `src/bridge/types.ts` | `SessionHandle`、`SessionSpawner`、`SessionSpawnOpts`、`SessionActivity` 类型定义 |
| `src/utils/worktree.ts` | `bridgeMain.ts` 调用以创建/移除 git worktree |
| `src/utils/slowOperations.ts` | `jsonParse`、`jsonStringify`（防阻塞包装） |
| `src/bridge/debugUtils.ts` | `debugTruncate`（日志截断） |

## 依赖与外部交互

### 上游调用方
- `bridgeMain.ts`：唯一主要调用方。在 `onWorkReceived` 中创建 `SessionSpawner`，并在每次收到工作项时调用 `spawn()`。

### 下游被调用方
- Node.js `child_process.spawn`：创建子进程。
- `readline.createInterface`：逐行读取 stdout/stderr。
- `fs.createWriteStream`：写入 transcript 文件。
- `jsonParse` / `jsonStringify`（`src/utils/slowOperations.ts`）：NDJSON 序列化/反序列化。

### 配置/环境变量
- `CLAUDE_CODE_OAUTH_TOKEN`：显式设为 `undefined`，防止子进程使用桥接主进程的 OAuth token。
- `CLAUDE_CODE_SESSION_ACCESS_TOKEN`：子进程用于 session ingress 认证的 JWT。
- `CLAUDE_CODE_ENVIRONMENT_KIND=bridge`：标识运行环境为桥接模式。
- `CLAUDE_CODE_FORCE_SANDBOX=1`：若 `deps.sandbox` 为 true 则注入。
- `CLAUDE_CODE_POST_FOR_SESSION_INGRESS_V2=1`：v1 传输层使用 POST 写入（对 v2 无害）。
- `CLAUDE_CODE_USE_CCR_V2=1` + `CLAUDE_CODE_WORKER_EPOCH`：v2 传输层选择器。
- `USER_TYPE=ant`：自动启用 debug 日志的判定条件之一。

## 风险、边界与改进建议

### 风险

1. **子进程参数注入**：`sessionId`、`sdkUrl` 等直接拼接到 `args` 数组中。虽然 Node.js `spawn` 的数组参数形式会自动处理 shell 转义，但若未来改为字符串拼接或引入用户可控输入，可能存在命令注入风险。当前实现是安全的。
2. **transcript 文件句柄泄漏**：`transcriptStream` 在 `child.on('close')` 中调用 `.end()` 并置空，但在 `spawn error` 路径（`child.on('error')`）中未显式关闭 transcript。虽然进程异常退出时通常也会触发 `close` 事件，但极端情况下可能短暂泄漏。
3. **Windows 信号语义弱化**：Windows 下 `kill()` 不带信号参数，意味着 `kill()` 和 `forceKill()` 在 Windows 上行为可能相同（均为强制终止），无法保证 SIGTERM 的优雅性。
4. **NDJSON 解析错误静默吞掉**：`extractActivities` 和首条消息检测路径各自独立 `try/catch jsonParse`。若某行 stdout 不是合法 JSON，该行会被完全忽略，verbose 模式下也不会单独提示解析失败（仅通过 `debugTruncate` 打印原始行）。
5. **`lastStderr` 无时间戳**：stderr 环形缓冲区仅保留文本行，没有时间戳或顺序标识，在并发多会话场景下难以关联具体时间点。

### 边界

- **MAX_ACTIVITIES = 10**：活动缓冲区很小，仅用于 UI 状态行的最近活动展示，不能作为完整审计日志。
- **MAX_STDERR_LINES = 10**：同理，仅用于失败时的快速诊断。
- **`--replay-user-messages` 依赖**：首条用户消息检测依赖于子进程以 `--replay-user-messages` 模式运行，否则不会收到历史用户消息。
- **权限请求仅处理 `can_use_tool`**：`control_request` 的 `interrupt` 子类型由子进程内部处理（`print.ts`），桥接层不转发。

### 改进建议

1. **统一 transcript 关闭路径**：在 `child.on('error')` 中显式关闭 `transcriptStream`，确保所有异常路径都释放文件句柄。
2. **增加 Windows 优雅终止支持**：调研 `tree-kill` 或 `taskkill /PID` 等方案，在 Windows 上实现更接近 SIGTERM 的行为。
3. **结构化 stderr 输出**：考虑将 stderr 行包装为带时间戳和 PID 的对象，提升多会话并发场景下的可调试性。
4. **暴露 `jsonParse` 失败日志**：在 NDJSON 解析失败时增加一条 `onDebug` 日志（级别 `warn`），帮助排查子进程输出异常。
5. **考虑将 `extractActivities` 逻辑抽离为独立 parser**：当前 `sessionRunner.ts` 超过 550 行，且混合了进程管理、IO 解析、活动提取。将 NDJSON 解析和活动提取抽离为 `sessionEventParser.ts` 可提升可测试性和可维护性。
6. **增加单元测试**：`extractActivities` 已作为 `_extractActivitiesForTesting` 导出，但项目中未找到对应测试文件。建议补充覆盖各种消息类型的解析行为。
