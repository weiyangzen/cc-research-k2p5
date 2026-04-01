# bridge-kick.ts 研究文档

## 场景与职责

`/bridge-kick` 是一个 **Ant-only 的内部调试命令**，用于手动注入 Bridge（远程控制连接）故障状态，以测试和验证 Bridge 的恢复路径。这是 Claude Code 内部测试基础设施的重要组成部分。

该命令主要服务于：
- 开发和测试 Bridge 连接的恢复机制
- 模拟生产环境中的故障场景（基于 BigQuery 数据分析的真实故障模式）
- 验证 poll、register、heartbeat 等关键操作的错误处理

**重要限制**：仅在 `USER_TYPE === 'ant'` 且 Remote Control 连接已建立时可用。

## 功能点目的

### 1. 模拟 WebSocket 关闭
- `close <code>` - 触发指定代码的 WebSocket 关闭事件
- 用于测试 ws_closed → reconnectEnvironmentWithSession 的升级路径
- 常见代码：1002（协议错误）、1006（异常关闭）

### 2. 模拟 Poll 故障
- `poll <status> [type]` - 下一次 poll 抛出 BridgeFatalError
- `poll transient` - 下一次 poll 抛出 axios 风格的瞬态错误（5xx/网络）
- 用于测试 poll 404 not_found_error（生产环境 147K 会话/周的故障）

### 3. 模拟 Register 故障
- `register fail [N]` - 下一次 N 次 register 瞬态失败
- `register fatal` - 下一次 register 403（终端错误）
- 用于测试 doReconnect 中的 register 重试逻辑

### 4. 模拟 Session Reconnect 故障
- `reconnect-session fail` - 下一次 POST /bridge/reconnect 失败
- 用于测试 Strategy 1 失败后的 Strategy 2 降级

### 5. 模拟 Heartbeat 故障
- `heartbeat <status>` - 下一次 heartbeat 失败
- 用于测试 onHeartbeatFatal → work-state teardown 路径

### 6. 强制重连和状态查询
- `reconnect` - 直接调用 reconnectEnvironmentWithSession()
- `status` - 打印当前 Bridge 状态

## 具体技术实现

### 关键流程

```
用户输入 /bridge-kick <subcommand>
    ↓
获取 BridgeDebugHandle（通过 getBridgeDebugHandle()）
    ↓
检查 handle 是否存在（Remote Control 是否连接）
    ↓
解析子命令和参数
    ↓
分支处理：
  - close → 调用 fireClose(code)
  - poll → 调用 injectFault() + wakePollLoop()
  - register → 调用 injectFault()
  - reconnect-session → 调用 injectFault()
  - heartbeat → 调用 injectFault()
  - reconnect → 调用 forceReconnect()
  - status → 调用 describe()
```

### 数据结构

**BridgeFault 类型**（来自 `bridge/bridgeDebug.ts`）：
```typescript
type BridgeFault = {
  method: 'pollForWork' | 'registerBridgeEnvironment' | 'reconnectSession' | 'heartbeatWork'
  kind: 'fatal' | 'transient'
  status: number
  errorType?: string
  count: number  // 剩余注入次数
}
```

**BridgeDebugHandle 接口**：
```typescript
export type BridgeDebugHandle = {
  fireClose: (code: number) => void
  forceReconnect: () => void
  injectFault: (fault: BridgeFault) => void
  wakePollLoop: () => void
  describe: () => string
}
```

### 故障注入机制

故障注入通过 `wrapApiForFaultInjection()` 函数实现：

```typescript
export function wrapApiForFaultInjection(api: BridgeApiClient): BridgeApiClient {
  function consume(method: BridgeFault['method']): BridgeFault | null {
    // 从 faultQueue 中查找并消费匹配的故障
  }

  return {
    ...api,
    async pollForWork(envId, secret, signal, reclaimMs) {
      const f = consume('pollForWork')
      if (f) throwFault(f, 'Poll')
      return api.pollForWork(envId, secret, signal, reclaimMs)
    },
    // ... 其他方法类似
  }
}
```

### 关键依赖函数

| 函数 | 来源 | 用途 |
|------|------|------|
| `getBridgeDebugHandle()` | `bridge/bridgeDebug.ts` | 获取调试句柄 |
| `injectBridgeFault()` | `bridge/bridgeDebug.ts` | 注入故障到队列 |
| `wrapApiForFaultInjection()` | `bridge/bridgeDebug.ts` | 包装 API 客户端 |
| `BridgeFatalError` | `bridge/bridgeApi.ts` | 致命错误类型 |

## 关键代码路径与文件引用

### 核心文件
- `src/commands/bridge-kick.ts` - 命令实现
- `src/bridge/bridgeDebug.ts` - Bridge 调试基础设施
- `src/bridge/bridgeApi.ts` - Bridge API 客户端和错误类型
- `src/bridge/types.ts` - Bridge 类型定义

### 命令注册
在 `src/commands.ts` 中导入并归类为 INTERNAL_ONLY_COMMANDS：
```typescript
import bridgeKick from './commands/bridge-kick.js'
// ...
export const INTERNAL_ONLY_COMMANDS = [
  // ...
  bridgeKick,
  // ...
]
```

### 调试句柄注册
在 Bridge 初始化时（`initBridgeCore`）注册句柄：
```typescript
import { registerBridgeDebugHandle } from './bridgeDebug.js'
// ...
registerBridgeDebugHandle({
  fireClose: (code) => transport.close(code),
  forceReconnect: () => doReconnect(),
  injectFault: (fault) => injectBridgeFault(fault),
  wakePollLoop: () => wakePollLoop(),
  describe: () => `env=${envId}, session=${sessionId}`
})
```

## 依赖与外部交互

### 外部依赖

1. **Remote Control 连接**
   - 必须已建立 Remote Control 连接才能使用
   - 通过 `getBridgeDebugHandle()` 返回 null 检查

2. **Bridge 核心模块**
   - 依赖 Bridge 初始化时注册的调试句柄
   - 模块级状态存储（`debugHandle`, `faultQueue`）

3. **USER_TYPE 限制**
   - 仅在 `USER_TYPE === 'ant'` 时启用
   - 外部构建中该命令被排除

### 故障队列管理

```typescript
// 模块级故障队列
const faultQueue: BridgeFault[] = []

// 注入故障
export function injectBridgeFault(fault: BridgeFault): void {
  faultQueue.push(fault)
  logForDebugging(`[bridge:debug] Queued fault: ${fault.method}...`)
}

// 消费故障（在包装的方法中调用）
function consume(method: BridgeFault['method']): BridgeFault | null {
  const idx = faultQueue.findIndex(f => f.method === method)
  if (idx === -1) return null
  const fault = faultQueue[idx]!
  fault.count--
  if (fault.count <= 0) faultQueue.splice(idx, 1)
  return fault
}
```

## 风险、边界与改进建议

### 已知风险

1. **生产环境暴露风险**
   - 虽然命令被标记为 `INTERNAL_ONLY_COMMANDS`，但需要确保外部构建正确排除
   - `isEnabled: () => process.env.USER_TYPE === 'ant'` 提供了运行时保护

2. **故障注入的副作用**
   - 故障注入会影响实际的 Bridge 连接状态
   - 不当使用可能导致 Remote Control 会话中断

3. **状态同步问题**
   - `faultQueue` 是模块级状态，在 Bridge 重新初始化时会被清空
   - 长时间运行的故障可能被意外清除

### 边界情况

| 场景 | 处理行为 |
|------|----------|
| Remote Control 未连接 | 返回错误提示 |
| 无效的状态码 | 返回使用说明 |
| 故障计数耗尽 | 自动从队列移除 |
| Bridge 重新初始化 | 调试句柄被清空（通过 `clearBridgeDebugHandle()`） |
| 多次注入同类型故障 | 按 FIFO 顺序消费 |

### 改进建议

1. **故障组合序列**
   - 当前支持手动构建复合故障序列，但可考虑添加预定义的常见故障链
   - 例如：ws_closed → register 失败 → teardown 的完整路径

2. **时间控制**
   - 当前故障在下次调用时立即触发
   - 可考虑添加延迟触发或定时触发功能

3. **更好的状态可视化**
   - `describe()` 当前只返回基本信息
   - 可扩展显示当前故障队列、连接状态等

4. **自动化测试集成**
   - 当前主要依赖手动测试
   - 可考虑添加脚本化接口用于自动化测试

5. **故障记录和回放**
   - 记录实际生产故障并支持回放
   - 有助于复现和调试罕见问题

### 测试要点

- 每种故障类型的注入和触发
- 故障计数递减和消费逻辑
- Bridge 重新初始化后的状态清理
- 多故障队列的 FIFO 行为
- 与 Bridge 恢复机制的集成

### 相关生产故障数据

根据代码注释（BQ 2026-03-12, 7-day window）：
- `poll 404 not_found_error` - 147K 会话/周
- `ws_closed 1002/1006` - 22K 会话/周
- `register` 瞬态失败 - 残留问题

这些数据驱动了故障注入功能的设计重点。
