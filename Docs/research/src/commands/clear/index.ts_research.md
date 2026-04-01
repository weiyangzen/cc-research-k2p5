# index.ts 深度研究文档

## 场景与职责

`index.ts` 是 `/clear` 命令的**注册入口和元数据定义模块**。它遵循 Claude Code 的**延迟加载架构模式**，将命令的元数据与实现分离：

- **元数据（本文件）**：命令名称、描述、别名等轻量级信息，启动时加载
- **实现（clear.ts）**：实际的命令逻辑，用户调用时才动态加载

这种分离确保：
1. 启动性能：不加载重型依赖
2. 内存效率：实现代码按需加载
3. 快速发现：命令注册表快速构建

## 功能点目的

### 核心功能：命令元数据定义

定义 `/clear` 命令的以下属性：

| 属性 | 值 | 说明 |
|-----|---|------|
| `type` | `'local'` | 本地执行命令（非 prompt 类型） |
| `name` | `'clear'` | 主命令名称 |
| `description` | `'Clear conversation history and free up context'` | 用户可见描述 |
| `aliases` | `['reset', 'new']` | 命令别名 |
| `supportsNonInteractive` | `false` | 不支持非交互模式 |
| `load` | `() => import('./clear.js')` | 延迟加载实现 |

### 别名设计

提供三个等效命令：
- `/clear` - 主要命令
- `/reset` - 强调"重置"语义
- `/new` - 强调"新建会话"语义

## 具体技术实现

### 代码结构

```typescript
/**
 * Clear command - minimal metadata only.
 * Implementation is lazy-loaded from clear.ts to reduce startup time.
 * Utility functions:
 * - clearSessionCaches: import from './clear/caches.js'
 * - clearConversation: import from './clear/conversation.js'
 */
import type { Command } from '../../commands.js'

const clear = {
  type: 'local',
  name: 'clear',
  description: 'Clear conversation history and free up context',
  aliases: ['reset', 'new'],
  supportsNonInteractive: false, // Should just create a new session
  load: () => import('./clear.js'),
} satisfies Command

export default clear
```

### 类型系统

使用 `satisfies Command` 确保类型安全：
- 验证对象符合 `Command` 接口
- 同时保留字面量类型推断

### 延迟加载机制

```typescript
load: () => import('./clear.js')
```

- 返回一个 Promise，解析为包含 `call` 函数的模块
- 实际加载路径：`./clear.js` → `clear.ts`
- 加载时机：用户实际输入 `/clear` 命令时

### 工具函数导出说明

代码注释中提到的两个工具函数：

```typescript
// clearSessionCaches: import from './clear/caches.js'
// clearConversation: import from './clear/conversation.js'
```

这些函数可以被其他模块直接导入使用，无需通过命令系统：
- `clearSessionCaches` - 用于会话恢复、压缩后清理等场景
- `clearConversation` - 用于程序化触发清理

## 关键代码路径与文件引用

### 模块关系图

```
src/commands.ts (命令注册中心)
    │
    ├── import clear from './commands/clear/index.js'
    │
    └── COMMANDS = memoize(() => [
            ...
            clear,  // 行265
            ...
        ])

src/commands/clear/index.ts (本文件)
    │
    ├── type: 'local'
    ├── name: 'clear'
    ├── aliases: ['reset', 'new']
    └── load: () => import('./clear.js')
                              │
                              ▼
src/commands/clear/clear.ts (实现包装)
    │
    └── import { clearConversation } from './conversation.js'
                              │
                              ▼
src/commands/clear/conversation.ts (核心实现)
    │
    └── import { clearSessionCaches } from './caches.js'
                              │
                              ▼
src/commands/clear/caches.ts (缓存清理)
```

### 命令解析路径

```
用户输入 /clear (或 /reset, /new)
    │
    ▼
REPL 输入解析
    │
    ▼
findCommand() in commands.ts
    │
    ▼
匹配 clear 命令 (name 或 aliases)
    │
    ▼
检查 cmd.type === 'local'
    │
    ▼
执行 cmd.load() → 动态导入
    │
    ▼
调用 loadedModule.call(args, context)
```

### 远程安全命令

在 `src/commands.ts` 中，`clear` 被标记为远程安全命令：

```typescript
export const REMOTE_SAFE_COMMANDS: Set<Command> = new Set([
  session,
  exit,
  clear,  // <-- 本命令
  help,
  theme,
  // ...
])
```

这意味着在 `--remote` 模式下，`/clear` 命令仍然可用。

### Bridge 安全命令

```typescript
export const BRIDGE_SAFE_COMMANDS: Set<Command> = new Set([
  compact,
  clear,  // <-- 本命令
  cost,
  summary,
  releaseNotes,
  files,
])
```

在 Remote Control bridge（移动/网页客户端）中，`/clear` 也是允许执行的命令。

## 依赖与外部交互

### 直接依赖

| 模块 | 类型 | 用途 |
|-----|------|------|
| `../../commands.js` | 类型 | `Command` 类型定义 |

### 无运行时依赖

本模块**不导入任何运行时模块**，仅有类型导入（`import type`），确保：
- 零运行时开销
- 无循环依赖风险
- 最小化启动影响

### 被依赖关系

| 模块 | 关系 | 说明 |
|-----|------|------|
| `src/commands.ts` | 导入 | 注册到命令列表 |
| `src/main.tsx` | 间接 | 通过命令系统使用 |
| `src/screens/REPL.tsx` | 间接 | 命令执行入口 |

## 风险、边界与改进建议

### 风险分析

1. **别名冲突**：
   - `reset` 和 `new` 作为别名，如果未来添加同名命令会产生冲突
   - 当前通过命令注册顺序解决（先注册优先）

2. **非交互模式限制**：
   - `supportsNonInteractive: false` 意味着在 CI/脚本环境中无法使用
   - 这是有意为之，因为非交互模式下应该直接创建新会话而非清理

3. **延迟加载失败**：
   - 如果 `clear.ts` 文件损坏或缺失，动态导入将失败
   - 错误会在用户调用命令时才暴露，而非启动时

### 边界情况

1. **快速连续调用**：
   - 如果用户快速多次输入 `/clear`，每次都会触发新的动态导入
   - 依赖实现层的并发保护

2. **别名调用**：
   - `/reset` 和 `/new` 完全等效于 `/clear`
   - 在帮助文档和自动补全中应明确说明

3. **远程模式**：
   - 在 `--remote` 模式下可用，但仅影响本地 TUI 状态
   - 不会清除远程服务器的对话历史

### 改进建议

1. **添加命令分类标签**：
   ```typescript
   const clear = {
     type: 'local',
     name: 'clear',
     category: 'session',  // 建议添加分类
     description: '...',
     // ...
   } satisfies Command
   ```

2. **增强帮助信息**：
   ```typescript
   const clear = {
     // ...
     helpText: `Clear the current conversation and start fresh.
   
   Aliases: /reset, /new
   
   This will:
   - Clear all messages from the current session
   - Reset the session context
   - Preserve any running background tasks
   - Generate a new session ID`,
   } satisfies Command
   ```

3. **添加使用统计**：
   ```typescript
   // 在 load 函数中添加分析
   load: () => {
     logEvent('command_load', { command: 'clear' })
     return import('./clear.js')
   }
   ```

4. **考虑添加确认提示**（可选）：
   - 对于长会话，添加 `/clear --force` 或确认提示
   - 防止意外清除重要对话

5. **类型安全增强**：
   ```typescript
   // 使用更具体的类型
   import type { LocalCommand } from '../../types/command.js'
   
   const clear: LocalCommand = { ... }
   ```

### 架构价值

本模块虽然代码量极小（19 行），但体现了 Claude Code 的核心架构原则：

1. **元数据/实现分离**：启动时只加载元数据
2. **延迟加载**：实现按需加载，优化启动性能
3. **类型安全**：TypeScript `satisfies` 确保接口兼容
4. **单一职责**：仅负责命令注册，无业务逻辑
5. **零依赖**：纯类型导入，无运行时依赖
