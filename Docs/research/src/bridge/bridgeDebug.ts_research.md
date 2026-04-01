# bridgeDebug.ts 研究文档

## 场景与职责

`bridgeDebug.ts` 是 Claude Code CLI 中 Remote Control 功能的内部调试和故障注入模块。该模块仅在 `USER_TYPE=ant`（Anthropic 内部开发者）环境下启用，用于手动测试 Bridge 的各种恢复路径和故障场景。

该模块提供了故障注入框架，允许开发者通过 `/bridge-kick` 命令模拟各种故障情况（如 poll 404、WebSocket 关闭、注册失败等），验证 Bridge 的容错和恢复机制是否按预期工作。

## 功能点目的

### 1. 故障注入框架
定义故障类型和注入机制，支持模拟以下故障：
- **Fatal 错误**: 通过 `BridgeFatalError` 抛出，触发致命错误处理流程（如环境重建）
- **Transient 错误**: 模拟 axios 风格的网络/5xx 错误，触发重试/退避逻辑

### 2. 调试句柄管理
提供模块级状态管理，允许 `/bridge-kick` 命令与 `initBridgeCore` 内部状态交互：
- **`registerBridgeDebugHandle`**: 注册调试句柄
- **`clearBridgeDebugHandle`**: 清理调试句柄和故障队列
- **`getBridgeDebugHandle`**: 获取当前调试句柄

### 3. API 客户端包装
`wrapApiForFaultInjection`: 包装真实的 `BridgeApiClient`，在调用前检查并注入故障

### 4. 故障队列管理
- **`injectBridgeFault`**: 向故障队列添加故障
- **`consume`**: 消费匹配方法的故障（内部使用）
- **`throwFault`**: 根据故障类型抛出相应错误（内部使用）

## 具体技术实现

### 关键数据结构

```typescript
// 故障定义
interface BridgeFault {
  method: 'pollForWork' | 'registerBridgeEnvironment' | 'reconnectSession' | 'heartbeatWork'
  kind: 'fatal' | 'transient'
  status: number
  errorType?: string
  count: number  // 剩余注入次数，消费时递减
}

// 调试句柄接口
interface BridgeDebugHandle {
  fireClose: (code: number) => void           // 触发 transport 永久关闭
  forceReconnect: () => void                  // 强制重连
  injectFault: (fault: BridgeFault) => void   // 注入故障
  wakePollLoop: () => void                    // 唤醒 poll 循环
  describe: () => string                      // 获取调试信息描述
}
```

### 模块级状态

```typescript
let debugHandle: BridgeDebugHandle | null = null
const faultQueue: BridgeFault[] = []
```

### 故障注入流程

```
1. /bridge-kick 命令调用 injectBridgeFault() 将故障加入队列
2. 被包装的 API 方法被调用时，先执行 consume(method)
3. 如果找到匹配的故障：
   a. count--，如果 count <= 0 从队列移除
   b. 调用 throwFault(fault, context)
   c. fatal → 抛出 BridgeFatalError
   d. transient → 抛出普通 Error（模拟 axios 拒绝）
4. 如果没有匹配故障，调用真实 API 方法
```

### 包装器实现

```typescript
export function wrapApiForFaultInjection(api: BridgeApiClient): BridgeApiClient {
  function consume(method: BridgeFault['method']): BridgeFault | null {
    const idx = faultQueue.findIndex(f => f.method === method)
    if (idx === -1) return null
    const fault = faultQueue[idx]!
    fault.count--
    if (fault.count <= 0) faultQueue.splice(idx, 1)
    return fault
  }

  function throwFault(fault: BridgeFault, context: string): never {
    logForDebugging(`[bridge:debug] Injecting ${fault.kind} fault...`)
    if (fault.kind === 'fatal') {
      throw new BridgeFatalError(`[injected] ${context} ${fault.status}`, fault.status, fault.errorType)
    }
    throw new Error(`[injected transient] ${context} ${fault.status}`)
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

## 关键代码路径与文件引用

### 核心实现
- `/home/sansha/Github/claude-code-instructkr/src/bridge/bridgeDebug.ts` (135 行)

### 依赖模块
- `/home/sansha/Github/claude-code-instructkr/src/utils/debug.ts` - `logForDebugging` 用于调试日志
- `/home/sansha/Github/claude-code-instructkr/src/bridge/bridgeApi.ts` - `BridgeFatalError` 类
- `/home/sansha/Github/claude-code-instructkr/src/bridge/types.ts` - `BridgeApiClient` 类型

### 调用方
| 文件 | 使用内容 | 用途 |
|------|----------|------|
| `/home/sansha/Github/claude-code-instructkr/src/bridge/replBridge.ts` | `wrapApiForFaultInjection`, `registerBridgeDebugHandle`, `clearBridgeDebugHandle` | REPL 桥接核心，在 ant 环境下包装 API 客户端 |
| `/home/sansha/Github/claude-code-instructkr/src/commands/bridge-kick.ts` | `getBridgeDebugHandle`, `injectBridgeFault` (通过 handle) | `/bridge-kick` 命令实现 |

### 被调用方（依赖）
- `../utils/debug.js` - 调试日志
- `./bridgeApi.js` - BridgeFatalError
- `./types.js` - BridgeApiClient 类型

## 依赖与外部交互

### 外部依赖
| 依赖 | 用途 |
|------|------|
| `../utils/debug.js` | 调试日志输出 |
| `./bridgeApi.js` | BridgeFatalError 错误类 |
| `./types.js` | BridgeApiClient 类型定义 |

### 环境变量
| 变量名 | 用途 |
|--------|------|
| `USER_TYPE` | 必须为 'ant' 才能启用故障注入功能 |

### 交互流程

```
/bridge-kick 命令
      ↓
getBridgeDebugHandle() → 获取 debugHandle
      ↓
debugHandle.injectFault(fault) → 添加到 faultQueue
      ↓
REPL Bridge 调用 API
      ↓
wrapApiForFaultInjection(api) → 检查 faultQueue
      ↓
匹配故障 → throwFault → BridgeFatalError / Error
      ↓
Bridge 恢复逻辑处理错误
```

## 风险、边界与改进建议

### 已知风险

1. **模块级状态污染**
   - `debugHandle` 和 `faultQueue` 是模块级变量，在长时间运行的进程中可能累积状态
   - `clearBridgeDebugHandle` 仅在 teardown 时调用，如果 Bridge 异常退出可能留下脏状态

2. **零成本抽象限制**
   - 虽然注释说明 "Zero cost in external builds"，但 `wrapApiForFaultInjection` 的调用检查（`process.env.USER_TYPE === 'ant'`）在运行时执行
   - 考虑使用构建时条件编译彻底消除外部构建中的代码

3. **故障类型限制**
   - 当前仅支持 4 种 API 方法的故障注入（pollForWork, registerBridgeEnvironment, reconnectSession, heartbeatWork）
   - 其他方法如 `acknowledgeWork`, `stopWork`, `archiveSession` 等不支持故障注入

4. **并发安全性**
   - `faultQueue` 是简单数组，如果多个故障同时被消费（虽然不太可能），可能存在竞态条件

### 边界情况

1. **非 ant 环境**
   - 外部构建中 `wrapApiForFaultInjection` 不会被调用，或调用时直接返回原始 API 客户端
   - `/bridge-kick` 命令的 `isEnabled` 返回 false，命令不可用

2. **故障计数耗尽**
   - 当 `fault.count` 减至 0 时，故障从队列中移除
   - 后续调用将正常执行，不再注入故障

3. **Transport 未就绪**
   - `fireClose` 在 transport 未就绪时会记录警告日志而不执行操作

### 改进建议

1. **扩展故障注入覆盖**
   ```typescript
   // 建议：支持更多 API 方法
   type BridgeFaultMethod = 
     | 'pollForWork' 
     | 'registerBridgeEnvironment' 
     | 'reconnectSession' 
     | 'heartbeatWork'
     | 'acknowledgeWork'
     | 'stopWork'
     | 'deregisterEnvironment'
     | 'archiveSession'
     | 'sendPermissionResponseEvent'
   ```

2. **添加时间延迟故障**
   ```typescript
   // 建议：支持延迟响应而非立即失败
   interface BridgeFault {
     // ... existing fields
     delayMs?: number  // 延迟后成功或失败
   }
   ```

3. **概率性故障**
   ```typescript
   // 建议：支持随机故障注入
   interface BridgeFault {
     // ... existing fields
     probability?: number  // 0-1 之间的概率
   }
   ```

4. **状态持久化**
   ```typescript
   // 建议：支持从文件加载故障配置，便于自动化测试
   export function loadFaultsFromFile(path: string): void
   ```

5. **增强调试信息**
   ```typescript
   // 建议：describe() 返回更详细的结构化信息
   interface BridgeDebugInfo {
     environmentId: string
     sessionId: string
     state: BridgeState
     faultQueueLength: number
     lastActivity: number
   }
   ```

6. **并发安全**
   ```typescript
   // 建议：使用队列锁或原子操作
   let isConsuming = false
   function consume(method: string): BridgeFault | null {
     if (isConsuming) return null
     isConsuming = true
     try {
       // ... consume logic
     } finally {
       isConsuming = false
     }
   }
   ```

### 测试要点
- 故障注入后正确触发 BridgeFatalError
- Transient 错误触发重试逻辑
- 故障计数递减和移除逻辑
- 非 ant 环境下功能禁用
- 故障队列在 teardown 时的清理
- 多个故障同时排队时的处理顺序
