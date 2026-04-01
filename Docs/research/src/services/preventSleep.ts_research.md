# preventSleep.ts 深度研究文档

## 场景与职责

`preventSleep.ts` 是 Claude Code CLI 的**系统睡眠阻止服务**，专为 macOS 设计。在长时间运行的 AI 任务（如代码生成、批量文件处理）期间，该服务防止 Mac 进入睡眠状态，确保任务不会被中断。

### 核心场景

1. **API 请求期间**：长时间等待 AI 响应时保持系统 awake
2. **工具执行期间**：执行耗时工具（如构建、测试）时防止睡眠
3. **多任务并发**：支持多个并发任务，引用计数管理
4. **进程异常退出保护**：即使 Node 进程被 SIGKILL 杀死，也能自动清理

### 职责边界

- **仅支持 macOS**：其他平台为无操作 (no-op)
- 仅阻止空闲睡眠，不阻止显示器睡眠
- 不负责实际的任务执行，仅管理睡眠状态
- 不处理系统级别的电源管理策略

---

## 功能点目的

### 1. 引用计数管理

**目的**：支持多个并发任务独立管理睡眠阻止状态。

**机制**：
```typescript
let refCount = 0

function startPreventSleep() {
  refCount++
  if (refCount === 1) {
    // 第一个任务启动时开始阻止睡眠
    spawnCaffeinate()
    startRestartInterval()
  }
}

function stopPreventSleep() {
  if (refCount > 0) refCount--
  if (refCount === 0) {
    // 最后一个任务结束时停止阻止睡眠
    stopRestartInterval()
    killCaffeinate()
  }
}
```

### 2. 自动重启机制

**目的**：防止 `caffeinate` 进程因超时退出导致睡眠阻止失效。

**参数**：
- 超时时间：`300` 秒（5 分钟）
- 重启间隔：`240` 秒（4 分钟）
- 缓冲时间：`60` 秒

**设计理由**：
- 超时机制提供"自愈"能力
- 如果 Node 进程被 SIGKILL 杀死，caffeinate 会自动退出
- 定期重启确保睡眠阻止持续有效

### 3. 进程生命周期管理

**目的**：确保 `caffeinate` 进程正确启动和清理。

**特性**：
- 使用 `stdio: 'ignore'` 忽略输出
- 调用 `unref()` 不让子进程保持 Node 进程运行
- 注册清理钩子，在退出时强制停止
- 使用 `SIGKILL` 立即终止（避免 SIGTERM 延迟）

---

## 具体技术实现

### 关键流程

#### 启动睡眠阻止

```
startPreventSleep()
    ├── refCount++
    ├── 如果是第一个引用
    │     ├── spawnCaffeinate()
    │     │     ├── 检查平台是否为 darwin
    │     │     ├── 检查是否已运行
    │     │     ├── 注册清理钩子（首次）
    │     │     ├── spawn('caffeinate', ['-i', '-t', '300'])
    │     │     ├── unref() 子进程
    │     │     └── 注册错误/退出处理
    │     └── startRestartInterval()
    │           ├── 检查平台
    │           ├── 设置 4 分钟间隔
    │           └── unref() 定时器
    └── 返回
```

#### 停止睡眠阻止

```
stopPreventSleep()
    ├── refCount--（如果 > 0）
    ├── 如果 refCount === 0
    │     ├── stopRestartInterval()
    │     └── killCaffeinate()
    │           ├── 如果进程存在
    │           ├── SIGKILL 终止
    │           └── 清空引用
    └── 返回
```

### 数据结构

```typescript
// 超时时间（秒）- caffeinate 自动退出时间
const CAFFEINATE_TIMEOUT_SECONDS = 300  // 5 分钟

// 重启间隔（毫秒）- 在超时前重启
const RESTART_INTERVAL_MS = 4 * 60 * 1000  // 4 分钟

// 模块状态
let caffeinateProcess: ChildProcess | null = null
let restartInterval: ReturnType<typeof setInterval> | null = null
let refCount = 0
let cleanupRegistered = false
```

### Caffeinate 参数

```typescript
spawn('caffeinate', ['-i', '-t', String(CAFFEINATE_TIMEOUT_SECONDS)], {
  stdio: 'ignore',
})
```

| 参数 | 说明 |
|------|------|
| `-i` | 创建空闲睡眠阻止断言（显示器仍可睡眠） |
| `-t 300` | 300 秒后自动退出 |

### 平台检查

```typescript
if (process.platform !== 'darwin') {
  return  // 非 macOS 平台直接返回
}
```

---

## 关键代码路径与文件引用

### 核心文件

| 文件路径 | 职责 |
|----------|------|
| `src/services/preventSleep.ts` | 睡眠阻止服务实现 |

### 调用方文件

| 文件路径 | 用途 |
|----------|------|
| `src/screens/REPL.tsx` | 查询开始时启动，结束时停止 |

### 依赖文件

| 文件路径 | 用途 |
|----------|------|
| `src/utils/cleanupRegistry.ts` | `registerCleanup` 注册退出清理 |
| `src/utils/debug.ts` | `logForDebugging` 调试日志 |

### 调用链

```
REPL.tsx: 开始查询
    ↓
startPreventSleep()
    ├── refCount: 0 → 1
    ├── spawnCaffeinate()
    │     └── spawn('caffeinate', ['-i', '-t', '300'])
    └── startRestartInterval()
          └── setInterval(240000ms)

... 查询进行中 ...

REPL.tsx: 查询结束
    ↓
stopPreventSleep()
    ├── refCount: 1 → 0
    ├── stopRestartInterval()
    └── killCaffeinate()
          └── process.kill('SIGKILL')
```

---

## 依赖与外部交互

### Node.js 内置模块

| 模块 | 用途 |
|------|------|
| `child_process` | `spawn` 启动 caffeinate 进程 |

### 外部系统命令

| 命令 | 用途 | 平台 |
|------|------|------|
| `caffeinate` | macOS 内置命令，阻止系统睡眠 | macOS |

### 清理注册

```typescript
import { registerCleanup } from '../utils/cleanupRegistry.js'

if (!cleanupRegistered) {
  cleanupRegistered = true
  registerCleanup(async () => {
    forceStopPreventSleep()
  })
}
```

---

## 风险、边界与改进建议

### 已知风险

1. **caffeinate 不可用**
   - 某些 macOS 配置可能禁用或移除 caffeinate
   - 当前实现静默失败，用户可能不知情

2. **长时间任务**
   - 极长时间任务（>5 分钟）依赖自动重启机制
   - 如果重启失败，系统可能进入睡眠

3. **权限问题**
   - caffeinate 通常不需要特殊权限
   - 但在某些企业环境中可能被限制

4. **电池消耗**
   - 阻止睡眠会增加电池消耗
   - 笔记本用户可能希望在电池模式下禁用

### 边界情况

| 场景 | 行为 |
|------|------|
| 非 macOS 平台 | 所有函数立即返回，无操作 |
| caffeinate 启动失败 | 静默失败，`caffeinateProcess` 设为 `null` |
| Node 进程 SIGKILL | caffeinate 在 5 分钟后自动退出 |
| 重复调用 start | 引用计数增加，不启动新进程 |
| 重复调用 stop | 引用计数减少，不会低于 0 |
| 引用计数未归零退出 | 清理钩子调用 `forceStopPreventSleep()` |

### 改进建议

1. **电源感知**
   - 检测电源状态（电池/插电）
   - 电池模式下可选择不阻止睡眠
   - 添加配置选项 `preventSleepOnBattery`

2. **失败通知**
   - caffeinate 启动失败时通知用户
   - 提供备选方案（如系统偏好设置）

3. **超时配置**
   - 允许用户配置超时时间
   - 根据任务类型动态调整

4. **跨平台支持**
   - Windows：使用 `SetThreadExecutionState` API
   - Linux：使用 `systemd-inhibit` 或 `xautolock`

5. **健康检查**
   - 定期检查 caffeinate 进程状态
   - 自动重启失败的进程

6. **使用统计**
   - 记录睡眠阻止时长
   - 分析任务持续时间分布

7. **用户控制**
   - 添加 `/sleep` 命令手动控制
   - 允许用户覆盖自动行为

### 测试要点

- macOS 平台上的正常启动/停止
- 引用计数正确性
- 非 macOS 平台的无操作行为
- 进程异常退出后的自动清理
- 定时重启机制
- 并发任务场景
- 清理钩子调用

### 系统影响

- **CPU**：极低，仅启动外部进程
- **内存**：极低，仅维护几个变量
- **电池**：阻止睡眠会增加功耗，但通常可接受
- **稳定性**：高，使用系统标准工具
