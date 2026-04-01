# voiceStreamSTT.ts 研究文档

## 场景与职责

`voiceStreamSTT.ts` 是 Claude Code 的语音流语音识别客户端模块，负责与 Anthropic 的 `voice_stream` WebSocket 端点通信，实现实时语音转文字功能。该模块是 push-to-talk（按住说话）语音输入功能的核心组件。

核心职责：
1. **WebSocket 连接管理**：建立和维护与 STT 服务的 WebSocket 连接
2. **音频流传输**：将录制的音频数据实时发送到服务器
3. **转录结果处理**：接收并处理服务器返回的转录文本和端点标记
4. **连接生命周期管理**：处理连接建立、保活、关闭和错误恢复
5. **Nova 3 模型支持**：支持 Deepgram Nova 3 STT 引擎的新特性

该模块被 `useVoice.ts` React Hook 调用，在音频录制开始后建立连接并传输数据。

## 功能点目的

### 1. WebSocket 连接建立 (`connectVoiceStream`)
建立与 Anthropic voice_stream 端点的 WebSocket 连接：
- OAuth 认证（Bearer Token）
- 查询参数配置（编码、采样率、语言等）
- 代理和 TLS 配置支持
- Bun 运行时特殊处理

### 2. 音频数据传输
支持两种音频传输模式：

**实时流传输**：
- 录制过程中实时发送音频块
- 使用 Buffer 复制避免内存共享问题
- 连接就绪前缓冲音频数据

**批量发送（Finalize）**：
- 录制结束后发送 CloseStream 消息
- 等待服务器返回最终转录结果
- 支持静默丢弃重连（silent-drop replay）

### 3. 转录结果处理
处理服务器返回的多种消息类型：

**TranscriptText**：
- 中间结果（isFinal=false）：实时预览
- 最终结果（isFinal=true）：确认转录
- 自动检测新语音段（非 Nova 3）

**TranscriptEndpoint**：
- 标记语音段结束
- 触发最终转录提交
- 加速 finalize 完成（~300ms vs ~3-5s）

**TranscriptError**：
- STT 引擎错误处理
- 区分致命错误（4xx）和可重试错误

### 4. 连接保活机制
防止空闲连接被服务器关闭：
- 初始 KeepAlive 消息（连接后立即发送）
- 周期性 KeepAlive（每 8 秒）
- 音频硬件初始化期间保持连接活跃

### 5. Finalize 超时管理
多种触发条件确保 finalize 及时完成：

| 触发源 | 超时 | 说明 |
|--------|------|------|
| post_closestream_endpoint | ~300ms | 收到 TranscriptEndpoint 后 |
| no_data_timeout | 1.5s | CloseStream 后无数据 |
| safety_timeout | 5s | 最后保障 |
| ws_close | 可变 | WebSocket 关闭事件 |

### 6. Nova 3 特殊处理
Deepgram Nova 3 模型的兼容性处理：
- 通过 GrowthBook 功能标志 `tengu_cobalt_frost` 控制
- 禁用自动分段（Nova 3 只在最终刷新时端点）
- 累积性中间结果处理

## 具体技术实现

### 关键常量

```typescript
// WebSocket 路径
const VOICE_STREAM_PATH = '/api/ws/speech_to_text/voice_stream'

// 保活间隔
const KEEPALIVE_INTERVAL_MS = 8_000

// Finalize 超时配置
export const FINALIZE_TIMEOUTS_MS = {
  safety: 5_000,    // 最后保障超时
  noData: 1_500,    // 无数据超时
}

// 控制消息
const KEEPALIVE_MSG = '{"type":"KeepAlive"}'
const CLOSE_STREAM_MSG = '{"type":"CloseStream"}'
```

### 关键数据结构

```typescript
// 连接对象接口
interface VoiceStreamConnection {
  send: (audioChunk: Buffer) => void
  finalize: () => Promise<FinalizeSource>
  close: () => void
  isConnected: () => boolean
}

// 回调接口
interface VoiceStreamCallbacks {
  onTranscript: (text: string, isFinal: boolean) => void
  onError: (error: string, opts?: { fatal?: boolean }) => void
  onClose: () => void
  onReady: (connection: VoiceStreamConnection) => void
}

// 服务器消息类型
type VoiceStreamMessage =
  | { type: 'TranscriptText'; data: string }
  | { type: 'TranscriptEndpoint' }
  | { type: 'TranscriptError'; error_code?: string; description?: string }
  | { type: 'error'; message?: string }
```

### 关键流程

#### 连接建立流程
```
connectVoiceStream(callbacks, options)
├── 检查 OAuth 令牌可用性
├── 刷新 OAuth 令牌（如需要）
├── 构造 WebSocket URL：
│   ├── 基础 URL：api.anthropic.com（避免 claude.ai 的 CF 挑战）
│   ├── 路径：/api/ws/speech_to_text/voice_stream
│   └── 查询参数：
│       ├── encoding=linear16
│       ├── sample_rate=16000
│       ├── channels=1
│       ├── endpointing_ms=300
│       ├── utterance_end_ms=1000
│       ├── language（用户设置）
│       ├── use_conversation_engine=true（Nova 3）
│       ├── stt_provider=deepgram-nova3（Nova 3）
│       └── keyterms[]（语音关键术语）
├── 构造 WebSocket 选项（代理、TLS、User-Agent）
├── 创建 WebSocket 连接
├── 设置事件处理器
└── 返回连接对象
```

#### WebSocket 事件处理
```
ws.on('open')
├── 设置 connected = true
├── 发送初始 KeepAlive
├── 启动周期性 KeepAlive 定时器
└── 调用 callbacks.onReady(connection)

ws.on('message', raw)
├── 解析 JSON 消息
├── 根据 type 分发：
│   ├── TranscriptText:
│   │   ├── 取消 noData 定时器（如已 finalized）
│   │   ├── 检测新语音段（非 Nova 3）
│   │   ├── 更新 lastTranscriptText
│   │   └── 调用 onTranscript(text, false)
│   ├── TranscriptEndpoint:
│   │   ├── 提交 lastTranscriptText 作为最终结果
│   │   ├── 清空 lastTranscriptText
│   │   └── 如已 finalized，解析 finalize 为 post_closestream_endpoint
│   ├── TranscriptError:
│   │   └── 调用 onError(description)
│   └── error:
│       └── 调用 onError(message)

ws.on('close', code, reason)
├── 清理 keepalive 定时器
├── 提升未报告的中间结果为最终结果
├── 解析 finalize 为 ws_close
├── 非预期关闭时调用 onError
└── 调用 onClose()

ws.on('unexpected-response', req, res)
├── 处理非 101 状态码
├── 区分 Bun Windows 的误报（101 状态）
├── 4xx 错误标记为 fatal
└── 调用 onError(status, { fatal })

ws.on('error', err)
├── 记录错误日志
└── 调用 onError(message)
```

#### Finalize 流程
```
connection.finalize()
├── 检查是否已 finalizing/finalized
├── 返回 Promise<FinalizeSource>
├── 启动定时器：
│   ├── safetyTimer: 5s → resolveFinalize('safety_timeout')
│   └── noDataTimer: 1.5s → resolveFinalize('no_data_timeout')
├── 设置 resolveFinalize 回调：
│   ├── 清理定时器
│   ├── 提升未报告的中间结果
│   └── resolve(source)
├── 检查 WebSocket 是否已关闭
├── defer CloseStream 发送（setTimeout 0）
└── 设置 finalized = true
```

#### Send 流程
```
connection.send(audioChunk)
├── 检查 WebSocket 状态为 OPEN
├── 检查非 finalized 状态
├── Buffer.from(audioChunk) 复制缓冲区
└── ws.send(复制的缓冲区)
```

### Nova 3 特殊处理

```typescript
// 通过 GrowthBook 功能标志启用
const isNova3 = getFeatureValue_CACHED_MAY_BE_STALE(
  'tengu_cobalt_frost',
  false,
)

// Nova 3 特性
if (isNova3) {
  params.set('use_conversation_engine', 'true')
  params.set('stt_provider', 'deepgram-nova3')
}

// 消息处理中的 Nova 3 适配
if (!isNova3 && lastTranscriptText) {
  // 非 Nova 3：检测新语音段并自动最终化
  const prev = lastTranscriptText.trimStart()
  const next = transcript.trimStart()
  if (!next.startsWith(prev) && !prev.startsWith(next)) {
    // 新段检测，自动最终化上一段
    callbacks.onTranscript(lastTranscriptText, true)
  }
}
// Nova 3：禁用自动分段，只在 TranscriptEndpoint 时最终化
```

## 关键代码路径与文件引用

### 核心导出函数

| 函数/常量 | 路径 | 用途 |
|-----------|------|------|
| `connectVoiceStream` | line 111-544 | 建立 WebSocket 连接 |
| `isVoiceStreamAvailable` | line 98-107 | 检查语音流是否可用 |
| `FINALIZE_TIMEOUTS_MS` | line 44-47 | Finalize 超时配置 |

### 类型导出

| 类型 | 路径 | 用途 |
|------|------|------|
| `VoiceStreamCallbacks` | line 51-56 | 回调函数接口 |
| `VoiceStreamConnection` | line 67-72 | 连接对象接口 |
| `FinalizeSource` | line 60-66 | Finalize 结果类型 |

### 依赖文件

| 文件 | 用途 |
|------|------|
| `src/constants/oauth.ts` | getOauthConfig |
| `src/utils/auth.ts` | checkAndRefreshOAuthTokenIfNeeded、getClaudeAIOAuthTokens、isAnthropicAuthEnabled |
| `src/utils/debug.ts` | logForDebugging |
| `src/utils/http.ts` | getUserAgent |
| `src/utils/log.ts` | logError |
| `src/utils/mtls.ts` | getWebSocketTLSOptions |
| `src/utils/proxy.ts` | getWebSocketProxyAgent、getWebSocketProxyUrl |
| `src/utils/slowOperations.ts` | jsonParse、jsonStringify |
| `src/services/analytics/growthbook.ts` | getFeatureValue_CACHED_MAY_BE_STALE |

### 调用方

| 文件 | 用途 |
|------|------|
| `src/hooks/useVoice.ts` | 主要调用方，实现语音输入 React Hook |

## 依赖与外部交互

### 外部服务

1. **Anthropic voice_stream API**
   - 端点：`wss://api.anthropic.com/api/ws/speech_to_text/voice_stream`
   - 协议：WebSocket
   - 认证：OAuth Bearer Token
   - 底层 STT：Deepgram（Nova 2/Nova 3）

2. **Deepgram STT**
   - 通过 Anthropic 的 conversation-engine 代理
   - 支持关键词提示（keyterms）
   - 支持多语言识别

### WebSocket 库

- **ws**：Node.js 标准 WebSocket 客户端
- **Bun 内置 WebSocket**：Bun 运行时使用原生实现
- 特殊处理：Bun 的 ws shim 某些事件实现不完整

### 环境变量

| 变量 | 用途 |
|------|------|
| `VOICE_STREAM_BASE_URL` | 覆盖 WebSocket 基础 URL |
| `CLAUDE_CODE_USE_VERTEX` | 不使用（voice_stream 仅 OAuth） |
| `CLAUDE_CODE_USE_BEDROCK` | 不使用（voice_stream 仅 OAuth） |

### OAuth 集成

```typescript
// 认证流程
await checkAndRefreshOAuthTokenIfNeeded()
const tokens = getClaudeAIOAuthTokens()
const headers = {
  Authorization: `Bearer ${tokens.accessToken}`,
  'User-Agent': getUserAgent(),
  'x-app': 'cli',
}
```

## 风险、边界与改进建议

### 已知风险

1. **静默丢弃（Silent Drop）**
   - 约 1% 的会话会遇到 CE pod 接受音频但返回零转录的问题
   - 缓解措施：`useVoice.ts` 中的 `silentDropRetriedRef` 重放机制
   - 检测条件：`finalizeSource === 'no_data_timeout' && hadAudioSignal && wsConnected`

2. **Bun WebSocket 兼容性**
   - Bun 的 ws shim 某些事件（如 `unexpected-response`）实现不完整
   - Windows 上可能误报 101 状态为 unexpected-response
   - 代码中有特殊处理（line 516-521）

3. **Cloudflare 挑战**
   - claude.ai 域名使用 TLS 指纹识别，非浏览器客户端可能被阻止
   - 缓解：使用 api.anthropic.com 域名（相同服务，不同 CF 配置）

4. **快速重连冲突**
   - conversation-engine 代理可能拒绝快速重连（同 pod 冲突）
   - 缓解：`useVoice.ts` 中的 250ms 退避重试

5. **内存泄漏风险**
   - 音频 Buffer 复制（`Buffer.from(audioChunk)`）
   - 每个音频块都复制，高频录制时内存压力大
   - 缓解：32KB/s × 60s ≈ 2MB 上限（有界）

### 边界条件

1. **连接状态竞争**
   - `finalized` 标志防止 CloseStream 后发送音频
   - `finalizing` 标志防止重复 finalize
   - `resolveFinalize` 回调确保单一解析

2. **音频缓冲与连接时序**
   - 连接建立前录制的音频需要缓冲
   - `onReady` 回调触发后刷新缓冲
   - 分片发送：32KB 切片减少 WebSocket 帧数

3. **多语言支持限制**
   - 语言代码必须是服务器允许列表的子集
   - 不支持的语言回退到英语（'en'）
   - 发送不支持的语言会导致 1008 错误

4. **Finalize 竞态**
   - TranscriptEndpoint 可能在 CloseStream 发送前到达
   - 使用 `finalized`（而非 `finalizing`）作为门控
   - 确保延迟发送 CloseStream 不会过早解析

5. **错误处理层次**
   - `finalizing` 期间抑制 onError（避免重复错误）
   - `upgradeRejected` 标志防止关闭事件重复报告
   - `attemptGenRef` 机制过滤过期会话的错误

### 改进建议

1. **自适应超时**
   - 当前固定超时（1.5s/5s）
   - 可根据网络状况和历史数据自适应调整
   - 提高慢网络下的成功率

2. **连接池**
   - 当前每次录制新建连接
   - 可维护连接池减少握手延迟
   - 需要处理连接空闲超时

3. **音频压缩**
   - 当前发送原始 PCM（16kHz/16-bit）
   - 可添加 Opus 压缩减少带宽
   - 需要服务器支持

4. **更智能的重试**
   - 当前固定 250ms 退避
   - 可实现指数退避和抖动
   - 区分可重试错误（5xx）和致命错误（4xx）

5. **实时监控**
   - 添加连接质量指标（延迟、丢包）
   - 上报静默丢弃率
   - 用于优化 STT 服务配置

6. **本地 STT 降级**
   - 网络不可用时降级到本地 Whisper 等
   - 需要额外依赖和模型下载

7. **批量音频优化**
   - 当前 32KB 切片是经验值
   - 可基于 RTT 和带宽动态调整
   - 平衡延迟和吞吐量

8. **连接预热**
   - 语音功能启用时预先建立连接
   - 减少首次录制的连接延迟
   - 需要处理连接空闲超时
