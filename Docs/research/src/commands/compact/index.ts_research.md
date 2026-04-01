# Research: src/commands/compact/index.ts

## 场景与职责

本文件是 `/compact` 命令的注册入口，遵循 Claude Code 的命令模块化架构模式。它将压缩功能暴露给用户，同时控制命令的可用性和加载行为。

**核心职责：**
1. **命令注册**：定义 `/compact` 命令的元数据（名称、描述、类型）
2. **可用性控制**：通过 `isEnabled` 函数控制命令是否对用户可见
3. **懒加载实现**：使用 `load()` 函数延迟加载实际实现，优化启动性能
4. **非交互式支持**：声明命令支持非交互式会话执行

---

## 功能点目的

### 1. 命令元数据定义

```typescript
const compact = {
  type: 'local',           // 本地执行命令（非 prompt 类型）
  name: 'compact',         // 命令名称，用户输入 /compact 触发
  description: '...',      // 帮助文本，显示在 /help 中
  isEnabled: () => ...,    // 动态可用性检查
  supportsNonInteractive: true,  // SDK/CI 环境支持
  argumentHint: '<optional custom summarization instructions>',  // 参数提示
  load: () => import('./compact.js'),  // 懒加载实现
} satisfies Command
```

### 2. 可用性控制 (isEnabled)

```typescript
isEnabled: () => !isEnvTruthy(process.env.DISABLE_COMPACT)
```

- 通过 `DISABLE_COMPACT` 环境变量控制命令是否可用
- 返回 `false` 时，命令从 `/help` 和自动补全中隐藏
- 不影响已加载的命令（运行时检查）

### 3. 懒加载优化

```typescript
load: () => import('./compact.js')
```

- 实际实现代码在 `compact.ts` 中
- 仅在用户首次调用 `/compact` 时加载
- 减少初始启动时间和内存占用

### 4. 非交互式会话支持

```typescript
supportsNonInteractive: true
```

- 允许在 `--non-interactive` 模式下使用
- 支持 SDK 和 CI/CD 集成场景
- 与 `compact.ts` 中的实现保持一致

---

## 具体技术实现

### 类型约束

使用 TypeScript `satisfies` 关键字确保命令对象符合 `Command` 类型：

```typescript
import type { Command } from '../../commands.js'

const compact = { ... } satisfies Command
```

这提供：
- 编译时类型检查
- 智能提示和自动补全
- 重构安全性

### 环境变量工具

```typescript
import { isEnvTruthy } from '../../utils/envUtils.js'
```

`isEnvTruthy` 函数处理多种真值表示：
- `'1'`, `'true'`, `'yes'`（大小写不敏感）→ `true`
- 未设置、空字符串、其他值 → `false`

### 模块导出

```typescript
export default compact
```

默认导出供 `src/commands.ts` 导入：

```typescript
import compact from './commands/compact/index.js'
```

---

## 关键代码路径与文件引用

### 依赖关系

```
src/commands/compact/index.ts
├── 导入类型: src/commands.ts (Command 类型)
├── 导入工具: src/utils/envUtils.ts (isEnvTruthy)
└── 延迟加载: src/commands/compact/compact.ts (实际实现)
```

### 被依赖关系

```
src/commands.ts
├── 导入: src/commands/compact/index.ts
├── 注册到: COMMANDS 数组
└── 包含在: BRIDGE_SAFE_COMMANDS (移动端支持)
```

### 相关文件

| 文件 | 关系 | 说明 |
|------|------|------|
| `src/commands/compact/compact.ts` | 延迟加载目标 | 实际命令实现 (~1700 行) |
| `src/commands.ts` | 导入方 | 命令注册中心 |
| `src/types/command.ts` | 类型定义 | Command 类型接口 |
| `src/utils/envUtils.ts` | 工具依赖 | 环境变量解析 |

---

## 依赖与外部交互

### 类型系统依赖

```typescript
import type { Command } from '../../commands.js'
```

`Command` 类型定义（来自 `src/types/command.ts`）：

```typescript
type LocalCommand = {
  type: 'local'
  supportsNonInteractive: boolean
  load: () => Promise<LocalCommandModule>
}

type CommandBase = {
  name: string
  description: string
  isEnabled?: () => boolean
  argumentHint?: string
  // ... 其他字段
}

type Command = CommandBase & (PromptCommand | LocalCommand | LocalJSXCommand)
```

### 环境交互

| 环境变量 | 来源 | 用途 |
|----------|------|------|
| `DISABLE_COMPACT` | 用户/系统 | 禁用 compact 命令 |

### 运行时交互

命令加载后，通过 `load()` 返回的模块调用：

```typescript
// LocalCommandModule 接口
interface LocalCommandModule {
  call: LocalCommandCall  // (args, context) => Promise<LocalCommandResult>
}
```

---

## 风险、边界与改进建议

### 风险分析

1. **环境变量检查时机**
   - `isEnabled()` 在命令列表生成时调用
   - 如果运行时修改 `process.env.DISABLE_COMPACT`，已缓存的命令列表不会更新
   - 实际影响小：命令列表通常重新生成（每次 `/help` 或补全）

2. **懒加载失败处理**
   - `import('./compact.js')` 失败会抛出异常
   - 异常由调用方（命令执行框架）捕获
   - 用户看到通用错误消息，无特定恢复指导

3. **类型安全边界**
   - `satisfies Command` 确保结构兼容，但不验证运行时行为
   - `load()` 返回的模块实际结构在编译时不检查

### 边界条件

| 场景 | 行为 |
|------|------|
| `DISABLE_COMPACT=1` | 命令隐藏，用户无法调用 |
| `DISABLE_COMPACT=true` | 同上（isEnvTruthy 处理） |
| 快速连续调用 | 每次调用重新加载模块（无缓存） |
| 模块加载失败 | 抛出异常，命令执行中断 |

### 改进建议

1. **增强可用性控制**
   ```typescript
   // 建议：添加更细粒度的控制
   isEnabled: () => {
     if (isEnvTruthy(process.env.DISABLE_COMPACT)) return false
     if (isEnvTruthy(process.env.FORCE_ENABLE_COMPACT)) return true
     // 可添加：检查当前会话状态
     return true
   }
   ```

2. **加载错误处理**
   ```typescript
   // 建议：在 index.ts 添加加载包装
   load: async () => {
     try {
       return await import('./compact.js')
     } catch (error) {
       throw new Error(
         `Failed to load compact command: ${error.message}. ` +
         `Try restarting Claude Code.`
       )
     }
   }
   ```

3. **添加版本/兼容性标记**
   ```typescript
   const compact = {
     // ... 现有字段
     version: '1.0.0',
     minClaudeCodeVersion: '1.2.0',
   } satisfies Command
   ```

4. **文档内联**
   - 在 `argumentHint` 中添加更多示例
   - 考虑添加 `examples` 字段（如果 Command 类型支持）

### 架构一致性

本文件遵循 Claude Code 命令模块的标准模式：

```
src/commands/<name>/
├── index.ts      # 命令注册（本文件）
└── compact.ts    # 实现（延迟加载）
```

与其他命令对比：

| 命令 | 类型 | 懒加载 | 非交互式支持 |
|------|------|--------|--------------|
| `compact` | local | ✅ | ✅ |
| `clear` | local | ✅ | ✅ |
| `cost` | local | ✅ | ✅ |
| `commit` | local | ❌（直接导出） | ✅ |

保持此模式确保：
- 一致的开发者体验
- 统一的性能优化
- 可预测的错误处理
