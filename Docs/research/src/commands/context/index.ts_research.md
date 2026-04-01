# Research: src/commands/context/index.ts

## 场景与职责

`src/commands/context/index.ts` 是 `/context` 斜杠命令的**注册入口与分发器**。它根据当前会话是否为交互式（interactive vs non-interactive），暴露两个互斥的 `Command` 对象：

- `context`：供交互式 TUI 使用，类型为 `local-jsx`，加载 `context.tsx` 以渲染带颜色的上下文占用可视化界面。
- `contextNonInteractive`：供非交互式/ headless / `--print` 模式使用，类型为 `local`，加载 `context-noninteractive.ts` 以输出纯文本 Markdown 表格。

该文件本身**不包含业务逻辑**，只负责命令元数据声明、懒加载路由、以及基于会话状态的可见性/可用性门控。

## 功能点目的

1. **双形态命令注册**
   - 同一个命令名 `context` 在不同运行模式下呈现不同实现，避免在 headless 场景中加载 React/Ink 依赖。
2. **懒加载（Lazy Loading）**
   - `load: () => import('./context.js')` / `import('./context-noninteractive.js')` 确保未使用的实现不会进入运行时内存，符合 CLI 对启动速度的敏感要求。
3. **会话类型门控**
   - `isEnabled` 与 `isHidden` 均基于 `getIsNonInteractiveSession()`（来自 `src/bootstrap/state.js`），保证两种实现不会同时出现在命令列表中。

## 具体技术实现

### 数据结构

```ts
export const context: Command = {
  name: 'context',
  description: 'Visualize current context usage as a colored grid',
  isEnabled: () => !getIsNonInteractiveSession(),
  type: 'local-jsx',
  load: () => import('./context.js'),
}

export const contextNonInteractive: Command = {
  type: 'local',
  name: 'context',
  supportsNonInteractive: true,
  description: 'Show current context usage',
  get isHidden() { return !getIsNonInteractiveSession() },
  isEnabled() { return getIsNonInteractiveSession() },
  load: () => import('./context-noninteractive.js'),
}
```

- `Command` 类型定义在 `src/types/command.ts`，由 `src/commands.ts` 统一消费。
- `supportsNonInteractive: true` 标记该命令可在无 TTY 的场景下安全执行。

### 关键流程

1. 启动时 `src/commands.ts` 静态导入本文件：
   ```ts
   import { context, contextNonInteractive } from './commands/context/index.js'
   ```
2. `COMMANDS()` memoized 数组将两者加入内置命令列表（行 271–272）。
3. REPL 或 headless 执行器通过 `getCommands(cwd)` 获取命令列表时，`isCommandEnabled()` 过滤掉与当前会话类型不匹配的那个。
4. 用户输入 `/context` 后，执行器调用对应 `Command.load()`，动态导入实际实现模块。

## 关键代码路径与文件引用

| 路径 | 作用 |
|------|------|
| `src/commands.ts` | 导入并注册 `context` / `contextNonInteractive`；`COMMANDS()` 数组包含两者。 |
| `src/types/command.ts` | 定义 `Command`、`LocalCommand`、`LocalJSXCommand` 等类型。 |
| `src/bootstrap/state.js` | 提供 `getIsNonInteractiveSession()` 全局状态读取。 |
| `src/commands/context/context.tsx` | 交互式实现，被 `context.load()` 指向。 |
| `src/commands/context/context-noninteractive.ts` | 非交互式实现，被 `contextNonInteractive.load()` 指向。 |

## 依赖与外部交互

- **上游依赖**
  - `../../bootstrap/state.js`：读取会话交互状态。
  - `../../commands.js`：仅引入 `Command` 类型（type-only import）。
- **下游消费者**
  - `src/commands.ts`：唯一消费者，负责命令注册与分发。
- **无外部 I/O**：本文件不直接访问文件系统、网络或环境变量（除通过 `getIsNonInteractiveSession()` 间接读取状态外）。

## 风险、边界与改进建议

### 风险

1. **命名冲突**
   - 两个 `Command` 对象共享同一个 `name: 'context'`。`src/commands.ts` 的 `findCommand` 按名称查找时，两者都会匹配，但 `isEnabled()` 过滤保证了运行时只暴露一个。若过滤逻辑被绕过，可能导致命令调度歧义。
2. **懒加载路径硬编码**
   - `load: () => import('./context.js')` 假设构建产物与源文件同名。若打包工具（如 Bun bundler）更改输出文件名或扩展名，动态导入会失败。

### 边界

- 本文件**不做任何 token 计算或上下文分析**，也不处理 React 渲染。所有重逻辑下沉到 `context.tsx` 与 `context-noninteractive.ts`。
- `isHidden` 使用 getter 而非布尔值，确保在会话状态变化时（如从交互式切换到 remote 模式）能动态反映，但 `getCommands()` 已每次重新评估 `isEnabled`，getter 的额外动态性收益有限。

### 改进建议

1. **统一 load 路径类型安全**
   当前 `load` 返回 `Promise<LocalJSXCommandModule>` 或 `Promise<LocalCommandModule>`，但 `Command` 联合类型未在类型层面区分。可考虑在 `Command` 类型中加入泛型约束，使得 `load()` 的返回类型与 `type: 'local-jsx' | 'local'` 联动。
2. **减少重复元数据**
   `description` 在两个对象中分别维护。若未来需要国际化或统一文案，可抽离为共享常量。
3. **测试覆盖**
   仓库中未找到针对本文件的单元测试。建议添加轻量测试：模拟 `getIsNonInteractiveSession()` 的返回值，断言 `isEnabled()` / `isHidden` 的布尔结果，以及 `load()` 指向的正确模块路径。
