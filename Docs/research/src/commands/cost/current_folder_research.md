# src/commands/cost 深度研究文档

## 目录
1. [场景与职责](#场景与职责)
2. [功能点目的](#功能点目的)
3. [具体技术实现](#具体技术实现)
4. [关键代码路径与文件引用](#关键代码路径与文件引用)
5. [依赖与外部交互](#依赖与外部交互)
6. [风险、边界与改进建议](#风险边界与改进建议)

---

## 场景与职责

### 定位
`src/commands/cost` 是 Claude Code CLI 的一个**本地命令（Local Command）**，用于向用户展示当前会话的累计成本、API 耗时、代码变更统计等关键指标。

### 核心职责
1. **成本展示**：显示当前会话的总成本（USD）、API 耗时、代码变更行数
2. **模型使用统计**：按模型分组展示输入/输出 token、缓存读写、网络搜索请求数
3. **订阅者状态感知**：针对 Claude.ai 订阅者隐藏成本显示（内部员工除外）
4. **Overage 状态提示**：当用户使用超额额度时提供相应提示

### 使用场景
- 用户在 REPL 中输入 `/cost` 命令查看当前会话开销
- 非交互式模式（`-p` 参数）下通过 `/cost` 获取成本摘要
- 远程模式（`--remote`）和桥接模式（Bridge）下安全地展示成本信息

---

## 功能点目的

### 1. 成本透明度
为用户提供实时的成本可见性，帮助用户：
- 监控 API 使用成本
- 了解不同模型的费用分布
- 追踪代码变更规模与成本的关系

### 2. 订阅者体验优化
- **非订阅者**：显示完整成本信息（因为他们按量付费）
- **订阅者**：隐藏成本显示（已包含在订阅费中），但内部员工（`USER_TYPE=ant`）仍可查看详细成本分析

### 3. 会话恢复支持
通过 `saveCurrentSessionCosts()` 和 `restoreCostStateForSession()` 支持会话恢复时的成本状态保持。

### 4. 懒加载优化
命令实现采用**懒加载（Lazy Loading）**模式，将实际实现代码分离到 `cost.ts`，减少启动时间。

---

## 具体技术实现

### 架构设计

```
┌─────────────────────────────────────────────────────────────────┐
│                     src/commands/cost/                          │
├─────────────────────────────────────────────────────────────────┤
│  index.ts  (命令定义 + 元数据)                                    │
│     │                                                           │
│     │  load: () => import('./cost.js')  ← 懒加载                │
│     ▼                                                           │
│  cost.ts   (实际实现)                                             │
│     │                                                           │
│     ├──► formatTotalCost()  ← src/cost-tracker.ts               │
│     ├──► isClaudeAISubscriber() ← src/utils/auth.ts             │
│     └──► currentLimits ← src/services/claudeAiLimits.ts         │
└─────────────────────────────────────────────────────────────────┘
```

### 关键数据结构

#### 1. Command 定义（index.ts）
```typescript
const cost = {
  type: 'local',                    // 本地命令类型
  name: 'cost',
  description: 'Show the total cost and duration of the current session',
  get isHidden() {                  // 动态可见性控制
    if (process.env.USER_TYPE === 'ant') return false;
    return isClaudeAISubscriber();
  },
  supportsNonInteractive: true,     // 支持非交互式模式
  load: () => import('./cost.js'),  // 懒加载实现
} satisfies Command
```

#### 2. LocalCommandCall 签名（types/command.ts）
```typescript
export type LocalCommandCall = (
  args: string,                    // 命令参数（/cost 无参数）
  context: LocalJSXCommandContext, // 命令上下文
) => Promise<LocalCommandResult>
```

#### 3. LocalCommandResult 返回格式
```typescript
type LocalCommandResult = 
  | { type: 'text'; value: string }
  | { type: 'compact'; compactionResult: CompactionResult; displayText?: string }
  | { type: 'skip' }
```

### 核心算法与流程

#### 成本计算流程

```
API 响应 → addToTotalSessionCost() → 更新 State → formatTotalCost() → 用户展示
                │
                ├──► 计算 USD 成本 (calculateUSDCost)
                ├──► 累加 Token 计数
                ├──► 更新模型使用统计 (modelUsage)
                └──► OpenTelemetry 指标上报
```

#### 命令执行流程

```
用户输入 /cost
    │
    ▼
REPL 解析命令
    │
    ▼
调用 cost.load() → 动态导入 cost.ts
    │
    ▼
执行 call() 函数
    │
    ├──► 检查 isClaudeAISubscriber()
    │       ├── 是订阅者 → 显示订阅状态提示
    │       │   └── USER_TYPE === 'ant' → 追加成本详情
    │       └── 非订阅者 → 显示完整成本
    │
    └──► 返回 { type: 'text', value: ... }
```

### 关键代码实现

#### cost.ts 核心逻辑
```typescript
export const call: LocalCommandCall = async () => {
  if (isClaudeAISubscriber()) {
    let value: string

    if (currentLimits.isUsingOverage) {
      value = 'You are currently using your overages...'
    } else {
      value = 'You are currently using your subscription...'
    }

    if (process.env.USER_TYPE === 'ant') {
      value += `\n\n[ANT-ONLY] Showing cost anyway:\n ${formatTotalCost()}`
    }
    return { type: 'text', value }
  }
  return { type: 'text', value: formatTotalCost() }
}
```

#### formatTotalCost() 输出格式（cost-tracker.ts）
```
Total cost:            $0.0234
Total duration (API):  12s
Total duration (wall): 45s
Total code changes:    15 lines added, 3 lines removed
Usage by model:
         claude-sonnet-4-20250514:  1,234 input, 567 output, 0 cache read, 0 cache write ($0.0234)
```

---

## 关键代码路径与文件引用

### 1. 命令定义与注册

| 文件 | 职责 | 关键代码 |
|------|------|----------|
| `src/commands/cost/index.ts` | 命令元数据定义 | `const cost = { type: 'local', name: 'cost', ... }` |
| `src/commands/cost/cost.ts` | 命令实现 | `export const call: LocalCommandCall = async () => {...}` |
| `src/commands.ts` | 命令注册 | `import cost from './commands/cost/index.js'`<br>`COMMANDS = [..., cost, ...]` |

### 2. 成本计算与状态管理

| 文件 | 职责 | 关键函数/变量 |
|------|------|--------------|
| `src/cost-tracker.ts` | 成本追踪核心 | `formatTotalCost()`, `addToTotalSessionCost()`, `getTotalCostUSD()` |
| `src/bootstrap/state.ts` | 全局状态管理 | `totalCostUSD`, `modelUsage`, `addToTotalCostState()`, `getTotalCostUSD()` |
| `src/costHook.ts` | 进程退出时保存成本 | `useCostSummary()`, `saveCurrentSessionCosts()` |

### 3. 订阅者状态检测

| 文件 | 职责 | 关键函数 |
|------|------|----------|
| `src/utils/auth.ts` | 认证与订阅状态 | `isClaudeAISubscriber()` |
| `src/services/claudeAiLimits.ts` | Claude.ai 限额状态 | `currentLimits`, `isUsingOverage` |

### 4. 命令类型定义

| 文件 | 职责 | 关键类型 |
|------|------|----------|
| `src/types/command.ts` | 命令类型系统 | `LocalCommandCall`, `LocalCommandResult`, `Command` |

### 5. 调用方（Callers）

| 文件 | 调用方式 | 用途 |
|------|----------|------|
| `src/screens/REPL.tsx` | 命令解析执行 | 处理用户输入的 `/cost` 命令 |
| `src/utils/messages/mappers.ts` | 输出转换 | `localCommandOutputToSDKAssistantMessage()` 处理成本命令输出 |
| `src/entrypoints/sdk/coreSchemas.ts` | 文档说明 | 引用 `/cost` 作为 local command 示例 |

### 6. 安全与可见性控制

| 文件 | 配置项 | 说明 |
|------|--------|------|
| `src/commands.ts` | `REMOTE_SAFE_COMMANDS` | 包含 `cost`，允许远程模式使用 |
| `src/commands.ts` | `BRIDGE_SAFE_COMMANDS` | 包含 `cost`，允许桥接模式使用 |

---

## 依赖与外部交互

### 直接依赖（import 链）

```
src/commands/cost/cost.ts
├── src/cost-tracker.ts
│   ├── src/bootstrap/state.ts (全局状态)
│   ├── src/utils/format.ts (格式化工具)
│   ├── src/utils/model/model.ts (模型名称规范化)
│   └── src/utils/modelCost.ts (成本计算)
├── src/services/claudeAiLimits.ts (限额状态)
│   └── src/utils/auth.ts (认证状态)
└── src/types/command.ts (类型定义)
```

### 外部交互

#### 1. 环境变量依赖
| 变量 | 用途 | 来源 |
|------|------|------|
| `USER_TYPE` | 判断是否为内部员工（`ant`） | 运行时环境 |
| `process.env.*` | 通过 `isClaudeAISubscriber()` 判断订阅状态 | 认证系统 |

#### 2. 全局状态依赖（src/bootstrap/state.ts）
```typescript
State {
  totalCostUSD: number              // 累计成本
  totalAPIDuration: number         // API 总耗时
  totalDuration: number            // 会话总耗时
  totalLinesAdded: number          // 新增行数
  totalLinesRemoved: number        // 删除行数
  modelUsage: { [model: string]: ModelUsage }  // 各模型使用统计
}
```

#### 3. 配置持久化
- **保存**：`saveCurrentSessionCosts()` → `saveCurrentProjectConfig()` → `.claude/project.json`
- **恢复**：`restoreCostStateForSession()` → `getStoredSessionCosts()` → `setCostStateForRestore()`

### 依赖注入模式

命令采用**懒加载（Lazy Loading）**模式：
```typescript
// index.ts 只暴露元数据
load: () => import('./cost.js')  // 实际实现延迟加载

// 调用时动态导入
const module = await cost.load()
const result = await module.call(args, context)
```

---

## 风险、边界与改进建议

### 已知风险

#### 1. 状态同步风险
- **风险**：`currentLimits` 是模块级可变状态，可能在并发场景下出现竞态条件
- **代码位置**：`src/services/claudeAiLimits.ts:139`
- **缓解**：状态更新通过 `emitStatusChange()` 集中管理，有监听器模式

#### 2. 精度丢失风险
- **风险**：成本计算使用 `number` 类型，在极高精度场景可能有浮点误差
- **代码位置**：`src/cost-tracker.ts:177-178`
- **现状**：采用 `toFixed(4)` 和 `round()` 控制精度

#### 3. 环境变量依赖
- **风险**：`USER_TYPE` 判断硬编码为 `'ant'`，不利于扩展
- **代码位置**：`src/commands/cost/index.ts:14`, `src/commands/cost/cost.ts:18`

### 边界情况

#### 1. 成本未知模型
```typescript
// cost-tracker.ts:231-233
hasUnknownModelCost()
  ? ' (costs may be inaccurate due to usage of unknown models)'
  : ''
```
当使用未定价模型时，会附加警告信息。

#### 2. 零成本会话
- 正常处理，显示 `$0.0000`

#### 3. 会话恢复边界
- 仅当 `projectConfig.lastSessionId === sessionId` 时才恢复成本状态
- 防止错误地恢复其他会话的成本数据

### 改进建议

#### 1. 可观测性增强
```typescript
// 建议：添加成本命令调用指标
logEvent('tengu_cost_command_invoked', {
  isSubscriber: isClaudeAISubscriber(),
  isUsingOverage: currentLimits.isUsingOverage,
  totalCostUSD: getTotalCostUSD(),
})
```

#### 2. 配置化阈值提示
当前代码在 `isUsingOverage` 时显示固定提示，建议支持：
- 可配置的阈值警告
- 分级提示（如成本超过 $1/$5/$10 时不同提示）

#### 3. 输出格式选项
当前仅支持文本输出，建议支持：
- JSON 格式（便于脚本解析）：`/cost --json`
- CSV 格式（便于数据导出）：`/cost --csv`

#### 4. 历史对比
建议增加与历史会话的成本对比功能：
```typescript
// 潜在功能
/compare-cost  // 与上周同期对比
/cost --trend  // 显示成本趋势
```

#### 5. 测试覆盖
**当前状态**：未发现专门针对 `src/commands/cost` 的单元测试。

建议添加：
```typescript
// __tests__/commands/cost.test.ts
describe('/cost command', () => {
  it('should show cost for non-subscribers', async () => {
    // 模拟非订阅者状态
    // 验证返回包含成本信息
  })
  
  it('should hide cost for subscribers', async () => {
    // 模拟订阅者状态
    // 验证返回订阅提示而非成本
  })
  
  it('should show cost for ant users even if subscriber', async () => {
    process.env.USER_TYPE = 'ant'
    // 验证返回包含 [ANT-ONLY] 标记
  })
})
```

### 架构改进建议

#### 1. 命令与实现解耦
当前 `cost.ts` 直接依赖全局状态，建议：
```typescript
// 建议：通过 context 注入依赖
export const call: LocalCommandCall = async (args, context) => {
  const { costTracker, authService } = context.services
  // 使用注入的服务而非直接导入
}
```

#### 2. 响应式成本更新
当前成本展示是拉取模式（用户主动输入 `/cost`），建议增加：
- 成本阈值推送通知（当成本超过设定值时主动提醒）
- 状态栏实时成本显示（已在 `StatusLine.tsx` 中部分实现）

---

## 附录：文件清单

### 核心文件
| 路径 | 行数 | 说明 |
|------|------|------|
| `src/commands/cost/index.ts` | 23 | 命令定义与元数据 |
| `src/commands/cost/cost.ts` | 24 | 命令实现 |

### 依赖文件
| 路径 | 行数 | 说明 |
|------|------|------|
| `src/cost-tracker.ts` | 323 | 成本追踪核心逻辑 |
| `src/bootstrap/state.ts` | 1000+ | 全局状态管理 |
| `src/services/claudeAiLimits.ts` | 515 | Claude.ai 限额管理 |
| `src/utils/auth.ts` | 1000+ | 认证与授权工具 |
| `src/types/command.ts` | 216 | 命令类型定义 |
| `src/costHook.ts` | 22 | 成本保存 Hook |

### 调用方文件
| 路径 | 说明 |
|------|------|
| `src/commands.ts` | 命令注册与集合 |
| `src/screens/REPL.tsx` | REPL 主界面 |
| `src/utils/messages/mappers.ts` | 消息转换工具 |

---

*文档生成时间：2026-03-31*  
*研究范围：src/commands/cost 及其直接依赖链*  
*模型：k2p5*
