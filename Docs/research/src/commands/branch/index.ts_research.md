# src/commands/branch/index.ts 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`index.ts` 是 `/branch` 命令的**注册入口文件**，职责单一但处于整个命令系统的关键路径上。它将 `branch` 命令以声明式元数据的形式注册到 Claude Code CLI 的全局命令表中，并控制命令的可见性（通过特性开关）和别名行为。

### 1.2 核心职责
| 职责 | 说明 |
|------|------|
| **命令注册** | 将 `branch` 注册为内置 `local-jsx` 类型命令 |
| **别名管理** | 条件性地提供 `fork` 别名 |
| **懒加载绑定** | 通过 `load: () => import('./branch.js')` 延迟加载实现模块 |
| **特性开关集成** | 与 `FORK_SUBAGENT` 实验互斥，避免命令冲突 |

### 1.3 文件规模
- 仅 **14 行代码**，但每一句话都连接着庞大的底层基础设施
- 使用 TypeScript `satisfies Command` 进行结构约束，而非显式类型注解

---

## 2. 功能点目的

### 2.1 命令元数据声明
该文件不实现任何业务逻辑，而是向命令调度系统提供一份"契约"：
- **名称**：用户输入 `/branch` 时匹配
- **类型**：`local-jsx`，表示命令在本地执行，可访问 React/Ink 上下文
- **描述**：出现在帮助文档和自动补全中
- **参数提示**：`[name]`，告诉用户可提供一个可选的分支名称

### 2.2 懒加载优化
```typescript
load: () => import('./branch.js')
```
这是整个 CLI 启动性能优化的关键设计之一。`branch.ts` 及其所有依赖（`sessionStorage.ts`、`json.ts`、`slowOperations.ts` 等）在命令被实际调用前**不会进入内存**，从而显著降低启动时的模块解析和初始化开销。

### 2.3 别名与特性开关的互斥设计
```typescript
aliases: feature('FORK_SUBAGENT') ? [] : ['fork']
```
当 `FORK_SUBAGENT` 特性启用时：
- `src/commands/fork/index.ts` 会作为一个独立的命令被加载（见 `src/commands.ts:113-117`）
- 若 `branch` 仍保留 `fork` 别名，则两个命令会在命令表中冲突
- 因此通过特性开关动态移除别名，实现**命令命名空间的干净隔离**

---

## 3. 具体技术实现

### 3.1 源码全文
```typescript
import { feature } from 'bun:bundle'
import type { Command } from '../../commands.js'

const branch = {
  type: 'local-jsx',
  name: 'branch',
  // 'fork' alias only when /fork doesn't exist as its own command
  aliases: feature('FORK_SUBAGENT') ? [] : ['fork'],
  description: 'Create a branch of the current conversation at this point',
  argumentHint: '[name]',
  load: () => import('./branch.js'),
} satisfies Command

export default branch
```

### 3.2 `satisfies Command` 的语义
使用 `satisfies` 而非 `: Command` 有两个好处：
1. **保留字面量类型推断**：TypeScript 仍能推断 `type: 'local-jsx'` 是字面量，而非宽泛的 `string`
2. **编译时结构校验**：确保对象满足 `Command` 接口的所有必填字段

### 3.3 `feature('FORK_SUBAGENT')` 机制
`feature` 函数来自 `bun:bundle`，这是 Bun 构建系统的**编译时特性标志**（compile-time feature flag）。

**工作原理**：
- 在构建阶段，Bun 的 bundler 会评估 `feature('FORK_SUBAGENT')`
- 如果该特性关闭，整个三元表达式会被**死码消除（dead code elimination）**为 `['fork']`
- 如果该特性开启，则消除为 `[]`
- 这意味着不同的构建产物中，`aliases` 的值在编译期就已确定，运行时零开销

**与运行时节流标志的区别**：
- `feature()` 是**构建时**决策，产物中不存在分支逻辑
- `isCommandEnabled()` 或 `isForkSubagentEnabled()` 是**运行时**决策，基于环境变量、GrowthBook 配置等动态评估

### 3.4 `load` 函数的类型约束
在 `src/types/command.ts` 中，`LocalJSXCommand` 定义了 `load` 的签名：
```typescript
type LocalJSXCommand = {
  type: 'local-jsx'
  load: () => Promise<LocalJSXCommandModule>
}

type LocalJSXCommandModule = {
  call: LocalJSXCommandCall
}
```

因此 `load: () => import('./branch.js')` 必须返回一个解析为 `{ call: LocalJSXCommandCall }` 的 Promise。`branch.ts` 中的 `export async function call(...)` 正好满足此契约。

### 3.5 命令注册流程

```
index.ts (本文件)
    │
    ▼
export default branch ──► src/commands.ts (行 133)
    │
    ▼
import branch from './commands/branch/index.js'
    │
    ▼
COMMANDS() 数组（行 258-346）
    │
    ▼
loadAllCommands(cwd) ──► getCommands(cwd)
    │
    ▼
REPL / 命令解析器使用
```

在 `src/commands.ts:133` 中：
```typescript
import branch from './commands/branch/index.js'
```

然后在 `COMMANDS()` memoized 函数中（行 262）：
```typescript
const COMMANDS = memoize((): Command[] => [
  addDir,
  advisor,
  agents,
  branch,      // <-- 在这里
  btw,
  // ...
])
```

### 3.6 命令查找与执行路径
当用户在 REPL 中输入 `/branch my-fix` 时：

1. **解析阶段**：`src/utils/processUserInput.ts` 识别前导 `/`，提取命令名 `branch` 和参数 `my-fix`
2. **查找阶段**：`findCommand('branch', commands)` 在 `src/commands.ts:688` 遍历命令列表，匹配 `cmd.name === 'branch'` 或 `cmd.aliases?.includes('branch')`
3. **加载阶段**：由于 `branch.type === 'local-jsx'`，调度器调用 `command.load()` 动态导入 `branch.ts`
4. **执行阶段**：获取 `call` 函数并传入 `(onDone, context, args)`

---

## 4. 关键代码路径与文件引用

### 4.1 直接引用关系
```
src/commands/branch/index.ts
├── bun:bundle
│   └── feature()                    # 编译时特性标志
├── ../../commands.js
│   └── type { Command }             # 命令类型定义
└── ./branch.js
    └── call()                       # 懒加载的实际实现
```

### 4.2 上游消费方
| 文件 | 引用方式 | 职责 |
|------|----------|------|
| `src/commands.ts:133` | `import branch from './commands/branch/index.js'` | 将 branch 加入内置命令列表 |
| `src/commands.ts:262` | `branch` 放入 `COMMANDS()` 数组 | 命令枚举和查找 |
| `src/screens/REPL.tsx` | 通过 `getCommands()` 获取 | 渲染命令补全、执行命令 |
| `src/utils/processUserInput.ts` | 解析 `/branch` 输入 | 提取命令名和参数 |

### 4.3 相关文件完整列表
```
src/
├── commands/branch/index.ts           # 本文件
├── commands/branch/branch.ts          # 懒加载目标模块
├── commands.ts                        # 命令注册中心
├── types/command.ts                   # Command / LocalJSXCommand 类型定义
├── commands/fork/index.ts             # FORK_SUBAGENT 开启时的独立 fork 命令
├── tools/AgentTool/forkSubagent.ts    # FORK_SUBAGENT 的底层实现
├── screens/REPL.tsx                   # 命令调度与执行
└── utils/processUserInput.ts          # 用户输入解析
```

---

## 5. 依赖与外部交互

### 5.1 导入分析
```typescript
import { feature } from 'bun:bundle'
import type { Command } from '../../commands.js'
```

**`bun:bundle`**：
- 这不是 npm 包，而是 Bun 运行时的内置模块
- 仅在构建/打包上下文中可用
- 提供 `feature()`、`macro()` 等编译时元编程能力
- 在测试环境或 Node 环境中直接运行可能会报错（取决于项目的模块解析配置）

**`../../commands.js`**：
- 项目的命令注册中心
- 导出 `Command` 联合类型（`PromptCommand | LocalCommand | LocalJSXCommand`）
- 同时导出 `getCommands()`、`findCommand()`、`hasCommand()` 等运行时工具函数

### 5.2 与 `fork` 命令的命名空间关系

当 `FORK_SUBAGENT` 启用时：

```typescript
// src/commands.ts:113-117
const forkCmd = feature('FORK_SUBAGENT')
  ? (
      require('./commands/fork/index.js') as typeof import('./commands/fork/index.js')
    ).default
  : null
```

然后在 `COMMANDS()` 中（行 321）：
```typescript
...(forkCmd ? [forkCmd] : []),
```

此时命令表中有：
- `branch`（名称：`branch`，别名：`[]`）
- `fork`（名称：`fork`，独立命令）

当 `FORK_SUBAGENT` 关闭时：
- `branch`（名称：`branch`，别名：`['fork']`）
- 无独立的 `fork` 命令

这种设计确保了：
1. 用户始终可以通过 `/branch` 创建分支
2. `/fork` 要么作为 `/branch` 的别名存在，要么作为独立的高级功能存在
3. 永远不会同时出现两个不同的 `/fork` 命令

### 5.3 与命令可用性系统的交互
`index.ts` 没有声明 `availability` 或 `isEnabled`，因此：
- `meetsAvailabilityRequirement()` 返回 `true`（`src/commands.ts:417`）
- `isCommandEnabled()` 返回 `true`（默认行为，`src/types/command.ts:214`）
- `branch` 对所有用户可见，不受 auth/provider 限制

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 编译时特性标志的测试困难
由于 `feature('FORK_SUBAGENT')` 在构建时求值，单元测试难以覆盖两种分支：
- 测试运行的是已构建的代码，无法动态切换 `feature()` 的返回值
- 要测试 `aliases: []` 的情况，需要单独构建一个启用 `FORK_SUBAGENT` 的测试产物

**缓解措施**：
- 项目通过集成测试或 E2E 测试覆盖不同构建产物
- `src/tools/AgentTool/forkSubagent.ts` 中的 `isForkSubagentEnabled()` 提供运行时等效检查，可用于逻辑测试

#### 6.1.2 循环导入风险
`index.ts` 导入 `../../commands.js`，而 `commands.ts` 又导入 `index.ts`（行 133）。这看起来像是循环依赖，但实际上：
- `index.ts` 只导入 `Command` **类型**（`import type`）
- TypeScript 的类型导入在编译后会被擦除
- 运行时 `index.ts` 的 JS 产物不依赖 `commands.js`
- 因此不存在运行时循环依赖

#### 6.1.3 懒加载失败处理
如果 `./branch.js` 文件损坏或被删除，`load()` 会在用户调用 `/branch` 时抛出动态导入错误。该错误由 REPL 的命令执行框架捕获，但用户体验是运行时崩溃而非启动时失败。

### 6.2 改进建议

#### 6.2.1 添加 `isEnabled` 动态门控
虽然 `branch` 是基础功能，但可以考虑添加一个基于会话状态的动态启用检查：
```typescript
const branch = {
  type: 'local-jsx',
  name: 'branch',
  aliases: feature('FORK_SUBAGENT') ? [] : ['fork'],
  description: 'Create a branch of the current conversation at this point',
  argumentHint: '[name]',
  load: () => import('./branch.js'),
  // 可选：在远程模式下禁用（branch 涉及本地文件系统操作）
  // isEnabled: () => !getIsRemoteMode(),
} satisfies Command
```

#### 6.2.2 增强 JSDoc
当前文件注释只有一行：
```typescript
// 'fork' alias only when /fork doesn't exist as its own command
```
建议添加模块级 JSDoc，说明特性开关的依赖关系：
```typescript
/**
 * Register the /branch slash command.
 *
 * The 'fork' alias is removed when the FORK_SUBAGENT experiment is active,
 * because that experiment registers a standalone /fork command.
 *
 * @see src/commands/fork/index.ts
 * @see src/tools/AgentTool/forkSubagent.ts
 */
```

#### 6.2.3 考虑 `userFacingName`
如果未来需要在 UI 中显示与 `name` 不同的文本（例如本地化），可以添加：
```typescript
userFacingName: () => 'Branch',
```

### 6.3 代码质量评估

| 维度 | 评分 | 说明 |
|------|------|------|
| 简洁性 | ⭐⭐⭐⭐⭐ | 14 行完成所有注册职责 |
| 类型安全 | ⭐⭐⭐⭐⭐ | `satisfies Command` 使用得当 |
| 可维护性 | ⭐⭐⭐⭐☆ | 注释偏少，特性开关逻辑需外部知识 |
| 性能 | ⭐⭐⭐⭐⭐ | 零运行时开销，懒加载设计优良 |
| 测试友好性 | ⭐⭐⭐☆☆ | 编译时特性标志难以单元测试 |

---

*文档研究范围：src/commands/branch/index.ts 及其在命令系统中的注册上下文*
