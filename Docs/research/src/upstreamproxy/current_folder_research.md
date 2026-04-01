# src/upstreamproxy 深度研究文档

## 1. 场景与职责

### 1.1 部署场景

`src/upstreamproxy` 模块专为 **CCR (Claude Code Remote)** 会话容器环境设计，解决企业级部署场景中的网络代理和凭证注入需求：

| 场景 | 说明 |
|------|------|
| **CCR 容器环境** | 当 `CLAUDE_CODE_REMOTE` 环境变量为真值时激活 |
| **企业代理出口** | 容器位于受限网络，需通过上游代理访问外部服务 |
| **凭证注入** | 代理服务器 MITM TLS 并注入组织配置凭证（如 DD-API-KEY）|
| **多运行时支持** | 同时支持 Bun 和 Node.js 运行时 |

### 1.2 核心职责

1. **安全凭证管理**：从 `/run/ccr/session_token` 读取会话令牌，初始化后立删除文件
2. **进程保护**：调用 `prctl(PR_SET_DUMPABLE, 0)` 阻止同 UID ptrace 攻击
3. **CA 证书管理**：下载上游代理 CA 证书并与系统证书捆绑
4. **本地 CONNECT 中继**：启动 TCP 监听，将 HTTP CONNECT 请求通过 WebSocket 隧道转发到上游代理
5. **子进程环境注入**：为所有子进程（Bash/MCP/LSP/hooks）配置代理环境变量

### 1.3 设计原则

> **Fail-open（故障开放）**：任何步骤出错都记录警告并禁用代理，绝不影响正常会话功能。

---

## 2. 功能点目的

### 2.1 功能总览

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           CCR 容器环境                                       │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────────────┐  │
│  │  Session Token  │───▶│  upstreamproxy  │───▶│  Local CONNECT Relay    │  │
│  │  /run/ccr/...   │    │   (本模块)       │    │  127.0.0.1:<ephemeral>  │  │
│  └─────────────────┘    └─────────────────┘    └─────────────────────────┘  │
│           │                      │                        │                 │
│           ▼                      ▼                        ▼                 │
│    ┌──────────────┐    ┌─────────────────┐    ┌─────────────────────────┐   │
│    │ prctl 保护   │    │  CA Bundle 下载  │    │  WebSocket 隧道          │   │
│    │ 防 ptrace    │    │  /v1/code/...   │    │  到 CCR 上游代理端点      │   │
│    └──────────────┘    └─────────────────┘    └─────────────────────────┘   │
│                                                                              │
│  子进程环境变量注入: HTTPS_PROXY, SSL_CERT_FILE, NODE_EXTRA_CA_CERTS, etc.    │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 2.2 各功能点详细说明

#### 2.2.1 会话令牌管理 (`SESSION_TOKEN_PATH`)

- **路径**: `/run/ccr/session_token`
- **目的**: 承载 CCR 会话的身份凭证
- **安全机制**: 中继启动成功后立即 `unlink()` 删除，令牌仅存于堆内存
- **重试支持**: 仅在 `listen()` 成功后删除，确保 CA 下载或监听失败时可由 supervisor 重试

#### 2.2.2 进程防转储保护 (`setNonDumpable`)

- **机制**: Linux `prctl(PR_SET_DUMPABLE, 0)`
- **目的**: 防止 prompt-injected 的 `gdb -p $PPID` 从堆内存窃取令牌
- **平台限制**: 仅 Linux + Bun 环境有效，其他平台静默跳过

#### 2.2.3 CA 证书捆绑 (`downloadCaBundle`)

- **API 端点**: `GET /v1/code/upstreamproxy/ca-cert`
- **输出路径**: `~/.ccr/ca-bundle.crt`
- **内容**: 系统 CA 证书 + CCR 上游代理 CA 证书拼接
- **用途**: 使 curl/gh/python 等工具信任 MITM 代理

#### 2.2.4 CONNECT-over-WebSocket 中继 (`relay.ts`)

- **监听地址**: `127.0.0.1:<ephemeral_port>`
- **协议转换**: HTTP CONNECT → WebSocket 二进制帧 → 上游代理
- **Protobuf 封装**: 数据通过 `UpstreamProxyChunk { bytes data = 1; }` 封装
- **心跳机制**: 30 秒间隔发送空 chunk 保活（低于 sidecar 50s 超时）

#### 2.2.5 子进程代理环境注入

通过 `subprocessEnv()` 为以下子进程类型注入代理变量：
- Bash Shell 执行
- MCP (Model Context Protocol) 服务器
- LSP (Language Server Protocol) 服务器
- Shell Hooks

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 模块状态 (`UpstreamProxyState`)

```typescript
// src/upstreamproxy/upstreamproxy.ts:65-70
type UpstreamProxyState = {
  enabled: boolean    // 是否启用
  port?: number       // 本地中继监听端口
  caBundlePath?: string  // CA 证书捆绑文件路径
}

let state: UpstreamProxyState = { enabled: false }
```

#### 3.1.2 连接状态 (`ConnState`)

```typescript
// src/upstreamproxy/relay.ts:110-127
type ConnState = {
  ws?: WebSocketLike           // WebSocket 连接实例
  connectBuf: Buffer           // CONNECT 请求头累积缓冲区
  pinger?: ReturnType<typeof setInterval>  // 心跳定时器
  pending: Buffer[]            // WS 握手前到达的数据缓冲
  wsOpen: boolean              // WS 是否已就绪
  established: boolean         // 是否已发送 200 Connection Established
  closed: boolean              // 连接是否已关闭（防重复关闭）
}
```

#### 3.1.3 中继返回类型

```typescript
// src/upstreamproxy/relay.ts:105-108
export type UpstreamProxyRelay = {
  port: number      // 实际监听的端口号
  stop: () => void  // 停止中继的清理函数
}
```

### 3.2 关键流程

#### 3.2.1 初始化流程 (`initUpstreamProxy`)

```
开始
  │
  ▼
检查 CLAUDE_CODE_REMOTE ──否──▶ 返回 {enabled: false}
  │是
  ▼
检查 CCR_UPSTREAM_PROXY_ENABLED ──否──▶ 返回 {enabled: false}
  │是
  ▼
检查 CLAUDE_CODE_REMOTE_SESSION_ID ──否──▶ 记录警告，返回
  │是
  ▼
读取 /run/ccr/session_token ──失败──▶ 返回 {enabled: false}
  │成功
  ▼
调用 prctl(PR_SET_DUMPABLE, 0) ──失败──▶ 记录警告，继续
  │
  ▼
下载 CA 证书 ──失败──▶ 返回 {enabled: false}
  │成功
  ▼
启动本地中继 (startUpstreamProxyRelay)
  │
  ▼
注册清理函数 (relay.stop)
  │
  ▼
更新状态 {enabled: true, port, caBundlePath}
  │
  ▼
删除 session_token 文件
  │
  ▼
返回状态
```

#### 3.2.2 CONNECT 请求处理流程

```
客户端 TCP 连接
      │
      ▼
┌─────────────────────────────────────────────────────────────┐
│ Phase 1: CONNECT 请求解析                                    │
│  - 累积数据直到找到 \r\n\r\n                                  │
│  - 8KB 限制防止恶意客户端                                     │
│  - 解析 CONNECT host:port HTTP/1.x                           │
│  - 非 CONNECT 方法返回 405                                    │
└─────────────────────────────────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────────────────────────────┐
│ Phase 2: WebSocket 隧道建立                                  │
│  - 打开到 /v1/code/upstreamproxy/ws 的 WebSocket            │
│  - 发送首帧: CONNECT 行 + Proxy-Authorization                │
│  - 使用 Basic Auth: base64(sessionId:token)                  │
└─────────────────────────────────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────────────────────────────┐
│ Phase 3: 双向数据转发                                        │
│  - 客户端数据 → encodeChunk → WebSocket.send                │
│  - WebSocket.onmessage → decodeChunk → 客户端               │
│  - 分块传输: 最大 512KB/帧 (Envoy 缓冲区限制)                 │
│  - 心跳: 30s 空 chunk 保活                                   │
└─────────────────────────────────────────────────────────────┘
```

#### 3.2.3 Protobuf 编解码 (`encodeChunk` / `decodeChunk`)

手动实现的 Protobuf 编码，避免依赖 `protobufjs`：

```typescript
// message UpstreamProxyChunk { bytes data = 1; }
// Wire format: tag(0x0a) + varint(length) + bytes

function encodeChunk(data: Uint8Array): Uint8Array {
  const len = data.length
  // Varint 编码长度
  const varint: number[] = []
  let n = len
  while (n > 0x7f) {
    varint.push((n & 0x7f) | 0x80)
    n >>>= 7
  }
  varint.push(n)
  
  const out = new Uint8Array(1 + varint.length + len)
  out[0] = 0x0a  // tag: (1 << 3) | 2 = 10 = 0x0a
  out.set(varint, 1)
  out.set(data, 1 + varint.length)
  return out
}
```

### 3.3 双运行时支持

#### 3.3.1 Bun 运行时 (`startBunRelay`)

```typescript
Bun.listen<BunState>({
  hostname: '127.0.0.1',
  port: 0,  // 随机分配
  socket: {
    open(sock) { /* 初始化状态 */ },
    data(sock, data) { /* 处理数据 */ },
    drain(sock) { /* 刷新写缓冲区 */ },
    close(sock) { /* 清理 */ },
    error(sock, err) { /* 错误处理 */ },
  },
})
```

**关键处理**: Bun 的 `sock.write()` 可能部分写入，需要手动维护 `writeBuf` 队列和 `drain` 回调。

#### 3.3.2 Node 运行时 (`startNodeRelay`)

```typescript
const server = createServer(sock => {
  const st = newConnState()
  states.set(sock, st)
  
  sock.on('data', data => handleData(...))
  sock.on('close', () => cleanupConn(...))
  sock.on('error', err => { ... })
})
```

**关键差异**: Node 的 `sock.write()` 内部缓冲，无需手动处理部分写入。

### 3.4 NO_PROXY 列表

预定义的免代理目标（第 37-63 行）：

```typescript
const NO_PROXY_LIST = [
  // 本地回环
  'localhost', '127.0.0.1', '::1',
  // RFC1918 私有地址
  '169.254.0.0/16', '10.0.0.0/8', '172.16.0.0/12', '192.168.0.0/16',
  // Anthropic API（MITM 会破坏非 Bun 运行时）
  'anthropic.com', '.anthropic.com', '*.anthropic.com',
  // GitHub
  'github.com', 'api.github.com', '*.github.com', '*.githubusercontent.com',
  // 包管理器
  'registry.npmjs.org', 'pypi.org', 'files.pythonhosted.org',
  'index.crates.io', 'proxy.golang.org',
].join(',')
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 行数 | 职责 |
|------|------|------|
| `src/upstreamproxy/upstreamproxy.ts` | 285 | 初始化、CA 下载、环境变量配置 |
| `src/upstreamproxy/relay.ts` | 455 | CONNECT-over-WebSocket 中继实现 |

### 4.2 调用方（入口点）

```
src/entrypoints/init.ts:167-183
    │
    ▼
src/upstreamproxy/upstreamproxy.ts:initUpstreamProxy()
    │
    ├──▶ src/upstreamproxy/relay.ts:startUpstreamProxyRelay()
    │
    └──▶ src/utils/subprocessEnv.ts:registerUpstreamProxyEnvFn()
```

### 4.3 被调用方（子进程环境注入）

```
src/utils/subprocessEnv.ts:subprocessEnv()
    │
    ├──▶ src/utils/Shell.ts:exec() - Bash 命令执行
    ├──▶ src/services/mcp/client.ts - MCP 服务器
    ├──▶ src/services/lsp/LSPClient.ts - LSP 服务器
    ├──▶ src/utils/hooks.ts - Shell Hooks
    └──▶ src/utils/bash/ShellSnapshot.ts - Shell 快照
```

### 4.4 关键函数调用链

#### 4.4.1 初始化链

```typescript
// src/entrypoints/init.ts
if (isEnvTruthy(process.env.CLAUDE_CODE_REMOTE)) {
  const { initUpstreamProxy, getUpstreamProxyEnv } = await import(
    '../upstreamproxy/upstreamproxy.js'
  )
  const { registerUpstreamProxyEnvFn } = await import(
    '../utils/subprocessEnv.js'
  )
  registerUpstreamProxyEnvFn(getUpstreamProxyEnv)
  await initUpstreamProxy()
}
```

#### 4.4.2 中继启动链

```typescript
// src/upstreamproxy/upstreamproxy.ts:132-136
const wsUrl = baseUrl.replace(/^http/, 'ws') + '/v1/code/upstreamproxy/ws'
const relay = await startUpstreamProxyRelay({ wsUrl, sessionId, token })
registerCleanup(async () => relay.stop())
state = { enabled: true, port: relay.port, caBundlePath }
```

#### 4.4.3 环境变量注入链

```typescript
// src/utils/subprocessEnv.ts:79-84
export function subprocessEnv(): NodeJS.ProcessEnv {
  const proxyEnv = _getUpstreamProxyEnv?.() ?? {}
  // ... 合并到子进程环境
}

// src/utils/Shell.ts:316-328
const childProcess = spawn(spawnBinary, shellArgs, {
  env: {
    ...subprocessEnv(),
    SHELL: shellType === 'bash' ? binShell : undefined,
    // ...
  },
  // ...
})
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 模块 | 用途 |
|------|------|
| `src/utils/cleanupRegistry.ts` | 注册中继停止清理函数 |
| `src/utils/debug.ts` | 调试日志 (`logForDebugging`) |
| `src/utils/envUtils.ts` | 环境变量检查 (`isEnvTruthy`) |
| `src/utils/errors.ts` | 错误处理 (`isENOENT`) |
| `src/utils/subprocessEnv.ts` | 子进程环境变量注入 |
| `src/utils/proxy.ts` | WebSocket 代理配置 |
| `src/utils/mtls.ts` | WebSocket TLS 选项 |

### 5.2 外部依赖

| 依赖 | 用途 |
|------|------|
| `ws` (Node) | WebSocket 客户端实现 |
| `node:net` | TCP 服务器 (`createServer`) |
| `bun:ffi` | Linux `prctl` 系统调用 |

### 5.3 外部 API 交互

| 端点 | 方法 | 用途 |
|------|------|------|
| `/v1/code/upstreamproxy/ca-cert` | GET | 下载上游代理 CA 证书 |
| `/v1/code/upstreamproxy/ws` | WebSocket | CONNECT 隧道端点 |

### 5.4 环境变量

#### 5.4.1 输入变量

| 变量 | 说明 |
|------|------|
| `CLAUDE_CODE_REMOTE` | CCR 环境标识，必须为真值才启用 |
| `CCR_UPSTREAM_PROXY_ENABLED` | 功能开关，由服务器端 GrowthBook 注入 |
| `CLAUDE_CODE_REMOTE_SESSION_ID` | 会话 ID，用于 Basic Auth |
| `ANTHROPIC_BASE_URL` | API 基础 URL，用于构造 WebSocket URL |

#### 5.4.2 输出变量（子进程环境）

| 变量 | 说明 |
|------|------|
| `HTTPS_PROXY` / `https_proxy` | 本地中继地址 `http://127.0.0.1:<port>` |
| `NO_PROXY` / `no_proxy` | 免代理列表 |
| `SSL_CERT_FILE` | CA 证书捆绑文件路径 |
| `NODE_EXTRA_CA_CERTS` | Node.js 额外 CA 证书 |
| `REQUESTS_CA_BUNDLE` | Python requests 库 CA 证书 |
| `CURL_CA_BUNDLE` | curl CA 证书 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全风险

| 风险 | 等级 | 说明 |
|------|------|------|
| 令牌内存泄露 | 中 | 令牌仅存于堆内存，但 `gdb -p $PPID` 仍可能读取，`prctl` 提供有限保护 |
| MITM 证书信任 | 低 | 用户需信任 CCR 提供的 CA 证书，但这是设计需求 |
| WebSocket 认证 | 低 | 使用 Bearer Token 和 Basic Auth 双层认证 |

#### 6.1.2 稳定性风险

| 风险 | 等级 | 说明 |
|------|------|------|
| CA 下载超时 | 低 | 5 秒超时，失败时禁用代理 |
| WebSocket 连接失败 | 低 | 任何错误都 fail-open，不影响主流程 |
| 端口冲突 | 极低 | 使用 ephemeral 端口（`port: 0`），由 OS 分配 |

### 6.2 边界情况

#### 6.2.1 已处理的边界

1. **CONNECT 请求分片**: `connectBuf` 累积直到找到 `\r\n\r\n`，8KB 限制防恶意请求
2. **WS 握手期间数据**: `pending` 缓冲区存储 WS 就绪前到达的数据
3. **部分写入**: Bun 运行时维护 `writeBuf` 队列和 `drain` 回调
4. **连接关闭竞争**: `closed` 标志防止重复关闭
5. **子 CLI 进程**: 继承父进程的 `HTTPS_PROXY` + `SSL_CERT_FILE` 变量

#### 6.2.2 未处理的边界

1. **超大分块**: 超过 512KB 的数据会分帧发送，但未测试极端场景
2. **网络分区**: WebSocket 断开后不会自动重连，需重启 CLI
3. **并发连接**: 未限制并发 CONNECT 连接数

### 6.3 改进建议

#### 6.3.1 高优先级

1. **连接池健康检查**
   - 当前: 仅 30s 心跳保活
   - 建议: 添加应用层健康检查，检测隧道可用性

2. **指标与可观测性**
   - 当前: 仅 debug 日志
   - 建议: 添加中继流量、连接数、错误率等指标

3. **优雅重连**
   - 当前: WebSocket 断开即终止
   - 建议: 实现指数退避重连机制

#### 6.3.2 中优先级

4. **并发连接限制**
   - 当前: 无限制
   - 建议: 添加 `maxConnections` 配置防止资源耗尽

5. **请求日志**
   - 当前: 仅错误日志
   - 建议: 可选的 CONNECT 目标日志（需脱敏）

6. **配置热更新**
   - 当前: 初始化后不可变更
   - 建议: 支持 CA 证书轮换

#### 6.3.3 低优先级

7. **IPv6 支持**
   - 当前: 仅 `127.0.0.1`
   - 建议: 支持 `::1` 双栈绑定

8. **HTTP/2 CONNECT**
   - 当前: HTTP/1.1 CONNECT
   - 建议: 评估 HTTP/2 Extended CONNECT 性能收益

### 6.4 测试建议

```typescript
// 建议添加的测试场景
1. Bun vs Node 运行时兼容性测试
2. 大文件传输 (>10MB) 稳定性测试
3. 网络分区恢复测试
4. 并发连接压力测试
5. CA 证书过期处理测试
6. 内存泄露检测 (长时间运行)
```

---

## 附录：文件引用索引

### A.1 本模块文件

- `src/upstreamproxy/upstreamproxy.ts` - 主模块
- `src/upstreamproxy/relay.ts` - 中继实现

### A.2 直接依赖文件

- `src/utils/cleanupRegistry.ts` - 清理注册表
- `src/utils/debug.ts` - 调试日志
- `src/utils/envUtils.ts` - 环境工具
- `src/utils/errors.ts` - 错误处理
- `src/utils/subprocessEnv.ts` - 子进程环境
- `src/utils/proxy.ts` - 代理工具
- `src/utils/mtls.ts` - mTLS 配置

### A.3 调用方文件

- `src/entrypoints/init.ts` - 初始化入口
- `src/utils/Shell.ts` - Bash 执行
- `src/services/mcp/client.ts` - MCP 客户端
- `src/services/lsp/LSPClient.ts` - LSP 客户端
- `src/utils/hooks.ts` - Hooks 执行
- `src/utils/bash/ShellSnapshot.ts` - Shell 快照

---

*文档生成时间: 2026-04-01*  
*研究范围: src/upstreamproxy 目录及其直接依赖*
