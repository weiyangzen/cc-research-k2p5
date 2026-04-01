# transportUtils.ts 深度研究文档

## 文件信息
- **路径**: `src/cli/transports/transportUtils.ts`
- **大小**: 1,767 bytes (约45行)
- **所属模块**: CLI Transports (Transport 工厂)

---

## 一、场景与职责

### 1.1 核心定位
`transportUtils.ts` 是 Claude Code CLI 的 **Transport 层工厂模块**，负责根据环境变量和 URL 协议选择并实例化合适的传输层实现。它是应用层与具体传输实现之间的抽象层，屏蔽了底层通信细节。

### 1.2 主要使用场景

| 场景 | 说明 |
|------|------|
| **CCR v2 模式** | `CLAUDE_CODE_USE_CCR_V2` 启用时，使用 SSETransport (SSE 读取 + HTTP POST 写入) |
| **Hybrid 模式** | `CLAUDE_CODE_POST_FOR_SESSION_INGRESS_V2` 启用时，使用 HybridTransport (WebSocket 读取 + HTTP POST 写入) |
| **传统 WebSocket** | 默认模式，使用 WebSocketTransport (WebSocket 双向) |
| **协议降级** | WebSocket URL (wss://) 自动转换为 HTTPS 用于 SSE |

### 1.3 架构位置

```
┌─────────────────────────────────────────────────────────────┐
│                     Application Layer                        │
│         (remoteIO.ts, replBridge, agentSdkBridge)           │
└─────────────────────────────────────────────────────────────┘
                              │
                              │ getTransportForUrl()
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                   transportUtils.ts                          │
│              (Transport 工厂/路由层)                          │
└─────────────────────────────────────────────────────────────┘
                              │
            ┌─────────────────┼─────────────────┐
            ▼                 ▼                 ▼
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│   SSETransport  │  │ HybridTransport │  │ WebSocketTransport│
│  (CCR v2 协议)   │  │ (混合模式 v2)    │  │  (传统 v1 协议)  │
└─────────────────┘  └─────────────────┘  └─────────────────┘
```

---

## 二、功能点目的

### 2.1 Transport 选择策略

函数 `getTransportForUrl()` 实现了基于优先级和环境变量的 Transport 选择逻辑：

```
优先级顺序 (高 → 低):
1. CLAUDE_CODE_USE_CCR_V2=1 → SSETransport
2. URL protocol = ws/wss AND CLAUDE_CODE_POST_FOR_SESSION_INGRESS_V2=1 → HybridTransport  
3. URL protocol = ws/wss → WebSocketTransport
4. 其他协议 → 抛出错误
```

### 2.2 URL 协议转换

当使用 SSETransport 时，需要将 WebSocket URL 转换为 HTTP URL：

| 原始协议 | 目标协议 | 用途 |
|----------|----------|------|
| `wss:` | `https:` | SSE 流读取 |
| `ws:` | `http:` | SSE 流读取 |

### 2.3 SSE URL 构造

从基础 session URL 构造 SSE 流 URL：

```
输入: https://host/v1/code/sessions/{id}
输出: https://host/v1/code/sessions/{id}/worker/events/stream
```

---

## 三、具体技术实现

### 3.1 函数签名

```typescript
export function getTransportForUrl(
  url: URL,                                    // 基础 session URL
  headers: Record<string, string> = {},        // 初始 headers
  sessionId?: string,                          // 会话 ID（用于日志）
  refreshHeaders?: () => Record<string, string>, // Header 刷新回调
): Transport
```

### 3.2 核心实现逻辑

```typescript
export function getTransportForUrl(
  url: URL,
  headers: Record<string, string> = {},
  sessionId?: string,
  refreshHeaders?: () => Record<string, string>,
): Transport {
  // 优先级 1: CCR v2 (SSE + HTTP POST)
  if (isEnvTruthy(process.env.CLAUDE_CODE_USE_CCR_V2)) {
    const sseUrl = new URL(url.href)
    // 协议转换: wss → https, ws → http
    if (sseUrl.protocol === 'wss:') {
      sseUrl.protocol = 'https:'
    } else if (sseUrl.protocol === 'ws:') {
      sseUrl.protocol = 'http:'
    }
    // 构造 SSE 流路径
    sseUrl.pathname = sseUrl.pathname.replace(/\/$/, '') + '/worker/events/stream'
    return new SSETransport(sseUrl, headers, sessionId, refreshHeaders)
  }

  // 优先级 2/3: WebSocket 协议
  if (url.protocol === 'ws:' || url.protocol === 'wss:') {
    // 优先级 2: Hybrid (WS + POST)
    if (isEnvTruthy(process.env.CLAUDE_CODE_POST_FOR_SESSION_INGRESS_V2)) {
      return new HybridTransport(url, headers, sessionId, refreshHeaders)
    }
    // 优先级 3: 纯 WebSocket
    return new WebSocketTransport(url, headers, sessionId, refreshHeaders)
  }
  
  // 不支持非 WebSocket 协议（CCR v2 除外）
  throw new Error(`Unsupported protocol: ${url.protocol}`)
}
```

### 3.3 环境变量检查

```typescript
import { isEnvTruthy } from '../../utils/envUtils.js'

// 检查逻辑: '1', 'true', 'yes', 'on' 均视为启用
function isEnvTruthy(envVar: string | boolean | undefined): boolean {
  if (!envVar) return false
  if (typeof envVar === 'boolean') return envVar
  const normalizedValue = envVar.toLowerCase().trim()
  return ['1', 'true', 'yes', 'on'].includes(normalizedValue)
}
```

---

## 四、关键代码路径与文件引用

### 4.1 内部依赖

```typescript
import { URL } from 'url'
import { isEnvTruthy } from '../../utils/envUtils.js'
import { HybridTransport } from './HybridTransport.js'
import { SSETransport } from './SSETransport.js'
import type { Transport } from './Transport.js'
import { WebSocketTransport } from './WebSocketTransport.js'
```

### 4.2 依赖关系图

```
transportUtils.ts
    ├── URL (Node.js built-in)
    ├── isEnvTruthy ← utils/envUtils.ts
    ├── HybridTransport ← HybridTransport.ts
    ├── SSETransport ← SSETransport.ts
    ├── Transport (type) ← Transport.ts
    └── WebSocketTransport ← WebSocketTransport.ts
```

### 4.3 相关文件

| 文件 | 关系 | 说明 |
|------|------|------|
| `SSETransport.ts` | 强依赖 | CCR v2 协议实现 (SSE + POST) |
| `HybridTransport.ts` | 强依赖 | 混合模式实现 (WS + POST) |
| `WebSocketTransport.ts` | 强依赖 | 传统 WebSocket 实现 |
| `Transport.ts` | 类型依赖 | Transport 接口定义 |
| `envUtils.ts` | 工具依赖 | 环境变量解析 |
| `ccrClient.ts` | 关联 | 使用 SSETransport |

### 4.4 调用链

#### 4.4.1 典型调用链
```
main.tsx / remoteIO.ts / replBridge.ts
    └── getTransportForUrl(url, headers, sessionId, refreshHeaders)
        ├── CCR v2 模式 → new SSETransport(sseUrl, ...)
        ├── Hybrid 模式 → new HybridTransport(url, ...)
        └── WebSocket 模式 → new WebSocketTransport(url, ...)
```

#### 4.4.2 配置传播
```
getTransportForUrl(url, headers, sessionId, refreshHeaders)
    │
    ├──► SSETransport(sseUrl, headers, sessionId, refreshHeaders)
    │
    ├──► HybridTransport(url, headers, sessionId, refreshHeaders)
    │
    └──► WebSocketTransport(url, headers, sessionId, refreshHeaders)
```

---

## 五、依赖与外部交互

### 5.1 环境变量

| 变量 | 取值 | 效果 |
|------|------|------|
| `CLAUDE_CODE_USE_CCR_V2` | `1`, `true`, `yes`, `on` | 启用 SSETransport (CCR v2) |
| `CLAUDE_CODE_POST_FOR_SESSION_INGRESS_V2` | `1`, `true`, `yes`, `on` | 启用 HybridTransport |

### 5.2 URL 协议支持

| 输入协议 | CCR v2 输出 | Hybrid/WS 输出 | 说明 |
|----------|-------------|----------------|------|
| `wss://` | `https://` | `wss://` | 安全连接 |
| `ws://` | `http://` | `ws://` | 非安全连接 |
| `https://` | `https://` | 不支持 | CCR v2 直接支持 |
| `http://` | `http://` | 不支持 | CCR v2 直接支持 |
| 其他 | 抛出错误 | 抛出错误 | 不支持的协议 |

### 5.3 Transport 接口

```typescript
// Transport.ts (推断)
interface Transport {
  connect(): Promise<void>
  close(): void
  write(message: StdoutMessage): Promise<void>
  isConnectedStatus(): boolean
  isClosedStatus(): boolean
  setOnData(callback: (data: string) => void): void
  setOnClose(callback: (closeCode?: number) => void): void
  // ... 其他方法
}
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 环境变量冲突
- **风险**: `CLAUDE_CODE_USE_CCR_V2` 和 `CLAUDE_CODE_POST_FOR_SESSION_INGRESS_V2` 同时设置时，CCR v2 优先
- **影响**: 预期 Hybrid 模式但实际使用 SSETransport
- **缓解**: 文档明确优先级，或添加警告日志

#### 6.1.2 URL 协议假设
- **风险**: 非 ws/wss/http/https 协议直接抛出错误
- **影响**: 调用方需要捕获异常
- **代码**:
```typescript
if (url.protocol !== 'http:' && url.protocol !== 'https:') {
  throw new Error(`CCRClient: Expected http(s) URL, got ${url.protocol}`)
}
```

#### 6.1.3 SSE URL 构造硬编码
- **风险**: `/worker/events/stream` 路径硬编码
- **影响**: 服务端路径变更需要客户端同步修改
- **缓解**: 考虑配置化或从服务端发现

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| URL 以 `/` 结尾 | 通过 `replace(/\/$/, '')` 处理，正确拼接路径 |
| headers 为空对象 | 使用默认值 `{}`，不影响 Transport 创建 |
| sessionId 未提供 | `undefined` 透传，Transport 内部处理 |
| refreshHeaders 未提供 | `undefined` 透传，Transport 内部处理 |
| 同时设置两个环境变量 | CCR v2 优先（代码顺序决定）|

### 6.3 改进建议

#### 6.3.1 配置验证增强
```typescript
// 建议添加：环境变量冲突警告
if (isEnvTruthy(process.env.CLAUDE_CODE_USE_CCR_V2) &&
    isEnvTruthy(process.env.CLAUDE_CODE_POST_FOR_SESSION_INGRESS_V2)) {
  logForDebugging('Both CCR v2 flags set, using SSETransport', { level: 'warn' })
}
```

#### 6.3.2 支持更多协议
- 考虑支持 `http://` 和 `https://` 直接作为输入（CCR v2 模式）
- 当前仅支持从 ws/wss 转换

#### 6.3.3 路径配置化
```typescript
// 建议：从环境变量读取路径模板
const ssePath = process.env.CLAUDE_CODE_SSE_PATH ?? '/worker/events/stream'
```

#### 6.3.4 返回类型细化
```typescript
// 建议：返回具体类型而非通用 Transport
export function getTransportForUrl(...): SSETransport | HybridTransport | WebSocketTransport
```

### 6.4 测试建议

| 测试场景 | 验证点 |
|----------|--------|
| CCR v2 启用 | 返回 SSETransport 实例 |
| Hybrid 启用 | 返回 HybridTransport 实例 |
| 默认模式 | 返回 WebSocketTransport 实例 |
| wss → https 转换 | SSE URL 协议正确转换 |
| 路径拼接 | 带/不带斜杠的 URL 都能正确处理 |
| 不支持协议 | 抛出预期错误 |
| 环境变量大小写 | `TRUE`, `True`, `true` 都能识别 |

---

## 七、总结

`transportUtils.ts` 是一个简洁但关键的工厂模块，通过环境变量驱动的策略模式，实现了三种传输层的动态选择。其设计遵循了以下原则：

1. **单一职责**: 仅负责 Transport 实例化，不涉及具体通信逻辑
2. **开闭原则**: 新增 Transport 类型只需修改此文件，不影响调用方
3. **向后兼容**: 默认 WebSocket 行为，新功能通过 opt-in 环境变量启用
4. **协议透明**: 调用方无需关心底层使用 SSE、WebSocket 还是混合模式

虽然代码量小（45行），但它是 Claude Code CLI 通信架构的关键枢纽，支撑着 CCR v1/v2 协议的平滑迁移和 A/B 测试。
