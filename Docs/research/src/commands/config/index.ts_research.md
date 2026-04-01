# 研究文档：src/commands/config/index.ts

## 场景与职责

`src/commands/config/index.ts` 是 `/config`（别名 `/settings`）斜杠命令的**入口清单（command manifest）**。它不承担任何 UI 渲染或业务逻辑，而是向命令注册系统声明：
- 命令名称、别名、类型、描述；
- 命令实现文件的懒加载路径；
- 该命令在命令总表中的身份标识。

用户（或模型）在 REPL 中输入 `/config` 或 `/settings` 时，命令调度层首先读取的就是本文件导出的对象，随后按 `type: 'local-jsx'` 的协议去异步加载真正的 JSX 实现（`./config.js`）。

## 功能点目的

1. **命令注册**：将 `config` 注册为内置命令（builtin），使其出现在自动补全、帮助列表与斜杠命令解析器中。
2. **别名支持**：通过 `aliases: ['settings']` 让老用户或习惯不同叫法的用户都能唤起同一功能。
3. **懒加载隔离**：利用 `load: () => import('./config.js')` 把 Settings 相关的大量 React / Ink 组件依赖推迟到真正执行时才加载，降低启动时模块解析开销。
4. **类型安全**：使用 `satisfies Command` 让 TypeScript 在编译期校验字段完整性与类型正确性，同时保留对象字面量的窄类型推断。

## 具体技术实现

### 数据结构

```ts
const config = {
  aliases: ['settings'],
  type: 'local-jsx',
  name: 'config',
  description: 'Open config panel',
  load: () => import('./config.js'),
} satisfies Command
```

字段说明：
- `type: 'local-jsx'` — 表明该命令会在本地终端渲染 React/JSX UI（Ink 组件树），而非向模型发送 prompt（`prompt` 类型）或仅返回文本（`local` 类型）。
- `load` — 返回 `Promise<LocalJSXCommandModule>`，模块需导出 `call: LocalJSXCommandCall`。
- `name / description / aliases` — 标准命令元数据，供 `src/commands.ts` 中的 `getCommands()`、`builtInCommandNames()`、`findCommand()` 等使用。

### 关键流程

1. **启动阶段**：`src/commands.ts` 顶层 `import config from './commands/config/index.js'`，将本对象加入 `COMMANDS()` 数组。
2. **命令发现**：`getCommands(cwd)` 被调用时，把 `config` 与其他内置命令、skill、plugin、workflow 命令合并，经 `meetsAvailabilityRequirement` 与 `isCommandEnabled` 过滤后返回。
3. **执行阶段**：用户在 REPL 输入 `/config` 后，`src/utils/processUserInput/processSlashCommand.tsx` 中的 `getMessagesForSlashCommand` 匹配到该命令，进入 `case 'local-jsx'` 分支：
   - 调用 `command.load()` 动态导入 `./config.js`；
   - 解包 `mod.call(onDone, context, args)`；
   - `call` 返回 React 节点树，由 `setToolJSX` 注入到 TUI 渲染层；
   - 用户关闭面板后，`onDone` 被回调，命令生命周期结束。

## 关键代码路径与文件引用

| 文件 | 作用 |
|------|------|
| `src/commands/config/index.ts` | **本文件**：命令清单。 |
| `src/commands/config/config.tsx` | JSX 实现，导出 `call` 函数，渲染 `<Settings defaultTab="Config" />`。 |
| `src/commands.ts` | 命令总表，导入并注册 `config`；提供 `COMMANDS()`、`getCommands()`。 |
| `src/types/command.ts` | 定义 `Command`、`LocalJSXCommand`、`LocalJSXCommandModule`、`LocalJSXCommandCall` 等类型。 |
| `src/utils/processUserInput/processSlashCommand.tsx` | 斜杠命令执行器，处理 `local-jsx` 类型的加载、渲染、回调生命周期。 |
| `src/components/Settings/Settings.tsx` | `Settings` 组件实现，管理 Tab 切换、Esc 键委托、尺寸计算。 |
| `src/components/Settings/Config.tsx` | Config Tab 的详细实现，包含数十项可交互配置项。 |

## 依赖与外部交互

### 上游依赖（调用方）
- `src/commands.ts`：静态导入本清单对象。
- `src/utils/processUserInput/processSlashCommand.tsx`：运行时通过 `command.load()` 调用懒加载函数。

### 下游依赖（被调用方）
- `./config.js`（编译产物，源文件为 `./config.tsx`）：提供 `LocalJSXCommandModule` 接口的实现。

### 无外部 IO
- 本文件不直接访问文件系统、网络、环境变量或持久化存储；所有配置读写均下沉到 `config.tsx` 及其子组件中完成。

## 风险、边界与改进建议

### 风险
1. **编译产物路径耦合**：`load` 硬编码为 `./config.js`，而源码是 `.tsx`。构建流程必须保证 `.tsx` 被正确编译为同目录 `.js`，否则运行时动态导入会抛 `Module not found`。项目使用 Bun bundle，该约定在现有构建链中成立，但手动重命名源文件时容易遗漏。
2. **循环导入潜在风险**：`src/commands.ts` 大量静态导入各命令的 `index.ts`，若某命令实现层反向静态导入 `src/commands.ts` 会导致循环依赖。虽然本文件仅导出常量对象，风险较低，但 `config.tsx` 通过 `../../commands.js` 引入了类型导入，需保持为 `type` only 导入以避免运行时循环。

### 边界
- 本文件**不包含**任何命令可用性开关（`isEnabled`）或权限门控（`availability`），因此 `config` 对所有用户默认可见。
- 由于 `type` 是 `'local-jsx'`，该命令在远程桥接（bridge）模式下会被 `isBridgeSafeCommand` 判定为不安全，无法从移动端/web 端直接触发（符合预期，因为 Ink UI 无法在远程客户端渲染）。

### 改进建议
1. **统一懒加载扩展名管理**：可考虑在构建时通过宏或代码生成把 `load` 路径与源文件扩展名解耦，减少人为维护成本。
2. **补充 `isEnabled` 门控（可选）**：若未来需要按平台/授权隐藏配置面板，可直接在本对象增加 `isEnabled: () => boolean` 字段，无需修改执行器。
3. **测试覆盖**：目前未发现针对 `config` 命令清单的单元测试。建议增加最小化测试，验证 `config` 对象满足 `Command` 类型且 `load()` 能成功解析模块。
