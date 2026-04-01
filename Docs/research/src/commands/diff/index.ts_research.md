# Research: src/commands/diff/index.ts

## 场景与职责

`index.ts` 是 `/diff` 命令的配置定义文件，负责导出命令的元数据配置。它是 Claude Code 命令系统的标准入口文件模式，将命令的声明式配置与实现分离。

该文件遵循项目的命令注册约定，通过导出默认的 `Command` 对象来注册 `/diff` 命令到全局命令系统。

## 功能点目的

### 核心功能
- **命令注册**: 定义 `/diff` 命令的基本元数据（名称、描述、类型）
- **懒加载配置**: 指定命令实现的动态加载路径
- **类型安全**: 使用 TypeScript 的 `satisfies` 关键字确保配置符合 `Command` 类型

### 配置项说明
| 属性 | 值 | 说明 |
|------|-----|------|
| `type` | `'local-jsx'` | 命令类型，表示这是一个本地 JSX 渲染的命令 |
| `name` | `'diff'` | 命令名称，用户输入 `/diff` 触发 |
| `description` | `'View uncommitted changes and per-turn diffs'` | 命令描述，显示在帮助中 |
| `load` | `() => import('./diff.js')` | 懒加载函数，指向编译后的 JS 文件 |

## 具体技术实现

### 代码结构

```typescript
import type { Command } from '../../commands.js'

export default {
  type: 'local-jsx',
  name: 'diff',
  description: 'View uncommitted changes and per-turn diffs',
  load: () => import('./diff.js'),
} satisfies Command
```

### 关键技术点

1. **`satisfies Command`**: TypeScript 4.9+ 特性，确保配置对象符合 `Command` 类型，同时保留具体类型信息

2. **动态导入**: `load` 函数返回 `Promise<LocalJSXCommandModule>`，实现按需加载
   - 实际加载的是编译后的 `./diff.js`（而非 `.tsx`）
   - 这是因为在运行时 TypeScript 已被编译为 JavaScript

3. **默认导出**: 使用 `export default` 便于命令注册系统统一导入

## 关键代码路径与文件引用

### 当前文件
- `/home/sansha/Github/claude-code-instructkr/src/commands/diff/index.ts` - 命令配置定义

### 类型定义
- `/home/sansha/Github/claude-code-instructkr/src/commands.ts` - 主命令模块
  - 定义 `Command` 联合类型
  - 包含 `LocalJSXCommand` 类型定义
  - 第19行导入本命令: `import diff from './commands/diff/index.js'`
  - 第274行加入命令列表: `diff`

### 实现文件
- `/home/sansha/Github/claude-code-instructkr/src/commands/diff/diff.tsx` - 命令实际实现
  - 导出 `call` 函数作为命令入口
  - 编译后生成 `diff.js` 供 `load` 函数动态导入

### 命令类型定义（commands.ts）
```typescript
type LocalJSXCommand = {
  type: 'local-jsx'
  load: () => Promise<LocalJSXCommandModule>
}

type LocalJSXCommandModule = {
  call: LocalJSXCommandCall
}
```

## 依赖与外部交互

### 导入依赖
| 模块 | 用途 |
|------|------|
| `../../commands.js` | `Command` 类型定义 |

### 被依赖
| 模块 | 用途 |
|------|------|
| `../../commands.ts` | 命令注册系统导入并注册此命令 |

### 命令注册流程
```
index.ts (配置) → commands.ts (注册) → REPL/命令解析器 (调用)
                    ↓
              用户输入 /diff
                    ↓
              load() 动态导入 diff.js
                    ↓
              执行 call() 函数
```

## 风险、边界与改进建议

### 风险点

1. **编译依赖**: `load` 函数引用 `./diff.js`，依赖构建系统正确编译 `.tsx` 文件
   - 如果构建失败或文件路径错误，动态导入将失败
   - 缓解: 确保构建流程和路径配置正确

2. **类型与运行时分离**: 配置在编译时验证，但实际加载在运行时
   - 如果 `diff.tsx` 的导出不符合预期，运行时才会暴露问题
   - 缓解: 集成测试覆盖命令完整调用链路

### 边界情况

1. **命令名称冲突**: 如果其他命令也命名为 `'diff'，后注册的会覆盖前者
   - 命令系统使用名称作为唯一标识

2. **懒加载延迟**: 首次调用 `/diff` 时需要加载模块，可能有短暂延迟
   - 对于大型组件，可考虑预加载策略

### 改进建议

1. **添加别名支持**: 可考虑添加常用别名如 `d` 或 `changes`
   ```typescript
   export default {
     type: 'local-jsx',
     name: 'diff',
     aliases: ['d', 'changes'],  // 添加别名
     description: '...',
     load: () => import('./diff.js'),
   } satisfies Command
   ```

2. **添加启用条件**: 如果某些环境不需要 diff 功能，可添加条件启用
   ```typescript
   export default {
     type: 'local-jsx',
     name: 'diff',
     description: '...',
     isEnabled: () => !process.env.DISABLE_DIFF_COMMAND,
     load: () => import('./diff.js'),
   } satisfies Command
   ```

3. **添加参数提示**: 如果未来支持参数，可添加参数提示
   ```typescript
   export default {
     type: 'local-jsx',
     name: 'diff',
     description: '...',
     argumentHint: '[filename]',
     load: () => import('./diff.js'),
   } satisfies Command
   ```

4. **版本信息**: 对于可能演进的命令，可添加版本标记
   ```typescript
   export default {
     type: 'local-jsx',
     name: 'diff',
     description: '...',
     version: '1.0.0',
     load: () => import('./diff.js'),
   } satisfies Command
   ```

### 代码规范

当前实现简洁清晰，符合项目命令定义的标准模式。建议保持这种简单风格，复杂逻辑放在 `diff.tsx` 的实现中。
