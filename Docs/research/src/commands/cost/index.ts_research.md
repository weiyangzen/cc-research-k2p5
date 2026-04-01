# index.ts 研究文档

## 场景与职责

`index.ts` 是 `/cost` 命令的入口模块，采用**元数据与实现分离**的设计模式。该模块仅暴露命令的元数据（metadata）和懒加载配置，实际实现延迟到 `cost.ts` 中，以优化启动性能。

核心职责：
1. **命令注册**：定义 `/cost` 命令的元数据（名称、描述、类型等）
2. **懒加载配置**：通过 `load` 函数延迟加载实际实现，减少启动时间
3. **可见性控制**：根据用户身份（订阅者/Ant 内部人员）动态控制命令是否隐藏
4. **非交互模式支持**：标记命令支持非交互式会话（如 CI/CD 环境）

## 功能点目的

### 1. 启动性能优化（懒加载）

```typescript
load: () => import('./cost.js')
```

通过动态导入（dynamic import），`cost.ts` 及其依赖树（包括 `cost-tracker.ts`、`claudeAiLimits.ts` 等）只有在用户实际调用 `/cost` 命令时才会加载，避免启动时的不必要开销。

### 2. 智能可见性控制

| 场景 | isHidden | 说明 |
|-----|---------|------|
| Ant 内部人员 | `false` | 始终可见，即使他们是订阅者 |
| Claude.ai 订阅者 | `true` | 隐藏，避免显示成本数字造成用户焦虑 |
| 其他用户 | `false` | 可见，显示实际成本 |

### 3. 命令类型定义

- **类型**: `local` - 本地执行的命令，不发送给模型
- **支持非交互模式**: `supportsNonInteractive: true` - 可在 `--print` 等非交互场景使用

## 具体技术实现

### 关键流程

```
系统启动
    ↓
加载 commands.ts
    ↓
导入 cost/index.ts（仅元数据，不加载 cost.ts）
    ↓
用户输入 /cost
    ↓
调用 load() → 动态导入 ./cost.js
    ↓
执行 cost.ts 中的 call() 函数
```

### 数据结构

**Command 类型**（来自 `src/types/command.ts` 行 205-206）：
```typescript
export type Command = CommandBase &
  (PromptCommand | LocalCommand | LocalJSXCommand)
```

**LocalCommand 类型**（来自 `src/types/command.ts` 行 74-78）：
```typescript
type LocalCommand = {
  type: 'local'
  supportsNonInteractive: boolean
  load: () => Promise<LocalCommandModule>
}
```

**LocalCommandModule 类型**：
```typescript
export type LocalCommandModule = {
  call: LocalCommandCall
}
```

### 元数据字段详解

| 字段 | 值 | 说明 |
|-----|---|------|
| `type` | `'local'` | 本地命令类型 |
| `name` | `'cost'` | 命令名称（用户输入 `/cost`） |
| `description` | `'Show the total cost...'` | 帮助文本中显示的描述 |
| `isHidden` | getter 动态计算 | 控制命令在帮助/自动补全中的可见性 |
| `supportsNonInteractive` | `true` | 支持非交互式会话 |
| `load` | `() => import('./cost.js')` | 懒加载函数 |

### isHidden 计算逻辑

```typescript
get isHidden() {
  // Ant 内部人员始终可见（即使订阅者也显示成本明细）
  if (process.env.USER_TYPE === 'ant') {
    return false
  }
  // 订阅者隐藏成本命令（避免显示成本数字）
  return isClaudeAISubscriber()
}
```

## 关键代码路径与文件引用

### 本文件关键代码

**文件**: `src/commands/cost/index.ts` (23 行)

```typescript
// 行 1-7: 模块注释和导入
/**
 * Cost command - minimal metadata only.
 * Implementation is lazy-loaded from cost.ts to reduce startup time.
 */

// 行 8-22: 命令定义
const cost = {
  type: 'local',
  name: 'cost',
  description: 'Show the total cost and duration of the current session',
  get isHidden() {
    if (process.env.USER_TYPE === 'ant') {
      return false
    }
    return isClaudeAISubscriber()
  },
  supportsNonInteractive: true,
  load: () => import('./cost.js'),
} satisfies Command

export default cost
```

### 上游调用路径

```
src/commands/cost/index.ts
    ↓ (被导入)
src/commands.ts (行 18: import cost from './commands/cost/index.js')
    ↓ (添加到 COMMANDS 列表)
src/commands.ts 行 273: cost,
    ↓ (被过滤/查询)
getCommands() / getSkillToolCommands() 等函数
    ↓
REPL 自动补全、帮助系统、命令调度
```

### 下游依赖路径

```
index.ts
    ├─→ src/types/command.ts (Command 类型定义)
    ├─→ src/utils/auth.ts (isClaudeAISubscriber)
    └─→ ./cost.ts (通过 load() 动态导入)
            └─→ 完整的成本追踪依赖树
```

### 相关安全集合

`cost` 命令被包含在以下安全集合中（来自 `src/commands.ts`）：

1. **REMOTE_SAFE_COMMANDS**（行 619-637）：
   - 可在 `--remote` 模式下安全使用的命令
   - 仅影响本地 TUI 状态，不依赖本地文件系统

2. **BRIDGE_SAFE_COMMANDS**（行 651-660）：
   - 可通过 Remote Control bridge（移动/网页客户端）安全执行的命令
   - `cost` 命令输出纯文本，可流式传输到移动客户端

## 依赖与外部交互

### 静态依赖（编译时）

| 模块 | 路径 | 用途 |
|-----|------|------|
| Command type | `src/types/command.ts` | 类型定义和验证 |
| auth utils | `src/utils/auth.ts` | `isClaudeAISubscriber()` 函数 |

### 动态依赖（运行时）

| 模块 | 路径 | 触发时机 |
|-----|------|---------|
| cost implementation | `./cost.ts` | 用户执行 `/cost` 命令时 |

### 环境变量依赖

| 变量 | 用途 |
|-----|------|
| `USER_TYPE` | 当值为 `'ant'` 时，命令始终可见 |

### 与 commands.ts 的交互

在 `src/commands.ts` 中：
- 行 18：静态导入 `cost` 命令
- 行 273：将 `cost` 添加到 `COMMANDS` 数组
- 行 619-637：`cost` 属于 `REMOTE_SAFE_COMMANDS`
- 行 651-660：`cost` 属于 `BRIDGE_SAFE_COMMANDS`

### 懒加载机制详解

```typescript
// 定义时：load 是一个返回 Promise 的函数
load: () => import('./cost.js')

// 调用时：命令调度系统执行
const module = await cost.load()
const result = await module.call(args, context)
```

这种设计确保：
1. **启动快**：不加载 `cost.ts` 及其依赖
2. **内存省**：未使用的命令不占用内存
3. **按需加载**：首次调用时才加载实现

## 风险、边界与改进建议

### 潜在风险

1. **循环依赖风险（已缓解）**
   - `index.ts` 导入 `auth.ts`，`auth.ts` 可能间接依赖命令系统
   - 当前设计通过最小化 `index.ts` 的依赖来避免循环
   - 风险等级：低

2. **懒加载失败处理**
   - 如果 `cost.ts` 文件损坏或缺失，`load()` 会抛出错误
   - 当前没有错误边界处理，可能导致命令调度系统崩溃
   - 建议：在命令调度层添加 try-catch

3. **环境变量依赖**
   - `USER_TYPE` 和 `isClaudeAISubscriber()` 都依赖运行时环境
   - 在测试环境中可能需要 mock

### 边界情况

| 场景 | 行为 |
|-----|------|
| `isClaudeAISubscriber()` 抛出异常 | `isHidden` getter 可能失败，导致命令不可见 |
| `USER_TYPE` 变化（运行时） | 由于 getter 是动态的，会实时响应变化 |
| `load()` 被多次调用 | 每次都会重新导入模块（无缓存），但通常命令只执行一次 |
| 非交互模式 | `supportsNonInteractive: true` 确保命令可用 |

### 改进建议

1. **添加错误边界**
   ```typescript
   load: async () => {
     try {
       return await import('./cost.js')
     } catch (error) {
       return {
         call: async () => ({
           type: 'text',
           value: 'Error: Failed to load cost command. Please check your installation.'
         })
       }
     }
   }
   ```

2. **缓存优化**
   ```typescript
   // 当前：每次调用 load() 都重新导入
   // 建议：缓存模块引用
   let cachedModule: LocalCommandModule | null = null
   load: async () => {
     if (!cachedModule) {
       cachedModule = await import('./cost.js')
     }
     return cachedModule
   }
   ```

3. **类型安全增强**
   ```typescript
   // 当前使用 satisfies Command
   // 可以考虑使用更严格的类型检查
   const cost: LocalCommand & CommandBase = { ... }
   ```

4. **测试覆盖**
   - 未发现针对 `index.ts` 的单元测试
   - 建议测试：
     - `isHidden` 在各种用户类型下的返回值
     - `load()` 函数正确返回模块
     - `supportsNonInteractive` 属性存在

5. **文档完善**
   - 模块顶部的注释可以扩展，包括：
     - 命令的使用场景
     - 懒加载的设计理由
     - 与其他成本相关模块的关系

6. **可见性逻辑优化**
   ```typescript
   // 当前：简单的 if-else
   // 建议：使用更明确的策略模式
   const visibilityStrategies = {
     ant: () => false, // 始终可见
     subscriber: () => true, // 隐藏
     default: () => false // 可见
   }
   ```

### 架构思考

`index.ts` + `cost.ts` 的分离模式是 Claude Code 命令系统的标准设计：

| 优点 | 说明 |
|-----|------|
| 启动性能 | 元数据轻量，实现按需加载 |
| 关注点分离 | 元数据与业务逻辑解耦 |
| 可测试性 | 可以单独测试元数据和实现 |
| 类型安全 | `satisfies Command` 确保类型正确 |

这种模式适用于所有本地命令，可作为新命令开发的模板。
