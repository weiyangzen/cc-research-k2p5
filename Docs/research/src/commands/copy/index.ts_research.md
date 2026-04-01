# 研究文档: src/commands/copy/index.ts

## 场景与职责

`index.ts` 是 `/copy` 命令的入口文件，采用**懒加载（lazy-loading）**模式实现。这是 Claude Code CLI 命令系统的标准模式，用于：

1. **减少启动时间** - 命令实现代码在首次调用时才加载，避免启动时加载所有命令
2. **模块化组织** - 将命令元数据与实现分离，元数据用于命令注册和自动补全
3. **类型安全** - 使用 TypeScript 的 `satisfies` 关键字确保命令定义符合 `Command` 接口

该文件是命令系统的**声明点**，而 `copy.tsx` 是**实现点**。

## 功能点目的

### 1. 命令元数据声明

定义命令的基本信息，用于：
- 命令注册表 (`src/commands.ts`) 导入并注册命令
- 帮助系统显示命令描述
- 自动补全系统提供命令提示

### 2. 懒加载实现

通过 `load` 函数延迟加载实际实现：
```typescript
load: () => import('./copy.js')
```

这意味着：
- 启动时只加载 `index.ts`（15 行代码）
- 用户首次输入 `/copy` 时才动态导入 `copy.js`（编译后的 `copy.tsx`）
- 对启动性能至关重要，尤其是命令数量众多时

## 具体技术实现

### 代码结构

```typescript
import type { Command } from '../../commands.js'

const copy = {
  type: 'local-jsx',           // 命令类型：本地 JSX 命令
  name: 'copy',                // 命令名称（用户输入 /copy）
  description:                 // 命令描述（帮助文本）
    "Copy Claude's last response to clipboard (or /copy N for the Nth-latest)",
  load: () => import('./copy.js'),  // 懒加载实现
} satisfies Command

export default copy
```

### 类型系统

使用 `satisfies Command` 而非 `: Command` 类型注解：
- **类型推断保留**：保留对象字面量的具体类型信息
- **兼容性检查**：确保对象符合 `Command` 接口
- **更好的 IDE 支持**：可以推断出更精确的类型

### 命令类型说明

`type: 'local-jsx'` 表示：
- **local**: 在本地执行，不涉及 API 调用
- **jsx**: 返回 React 元素进行交互式渲染
- 对应实现文件必须导出 `call: LocalJSXCommandCall` 函数
- 与 `type: 'local'`（返回文本）和 `type: 'prompt'`（发送给模型）相区别

## 关键代码路径与文件引用

### 导入依赖

```
src/commands/copy/index.ts
└── src/commands.ts (Command 类型定义)
    └── src/types/command.ts (基础类型)
```

### 被引用路径

```
src/commands.ts
├── import copy from './commands/copy/index.js'
├── 添加到 COMMANDS() 数组
└── 添加到 REMOTE_SAFE_COMMANDS 集合（远程模式可用）
```

### 懒加载目标

```
load: () => import('./copy.js')
    └── src/commands/copy/copy.tsx (编译后变为 copy.js)
        └── 导出 { call: LocalJSXCommandCall }
```

## 依赖与外部交互

### 模块依赖图

```
index.ts
├── 类型依赖 → ../../commands.ts (Command 类型)
└── 运行时依赖 → ./copy.js (动态导入，首次调用时加载)
```

### 命令系统集成

```
src/commands.ts
├── 导入所有命令 index.ts (构建时)
├── 调用 load() 获取实现 (运行时，按需)
└── 通过 call() 执行命令
```

## 风险、边界与改进建议

### 已知风险

1. **动态导入失败**:
   - 如果 `copy.js` 文件损坏或缺失，首次调用 `/copy` 时会抛出错误
   - **缓解**: 命令系统有错误边界处理，但用户体验会受影响

2. **类型与运行时不同步**:
   - `Command` 类型变更后，`index.ts` 可能仍通过类型检查但实际运行失败
   - **缓解**: 集成测试覆盖命令调用路径

### 边界情况

| 场景 | 行为 |
|------|------|
| 重复导入 | Node.js 模块缓存确保 `copy.js` 只执行一次 |
| 并发调用 | 动态导入返回 Promise，并发调用共享同一加载过程 |
| 加载超时 | 无显式超时控制，依赖 Node.js 默认行为 |

### 改进建议

1. **错误处理**:
   ```typescript
   // 当前
   load: () => import('./copy.js')
   
   // 建议：添加错误处理
   load: () => import('./copy.js').catch(err => {
     throw new CommandLoadError('copy', err)
   })
   ```

2. **预加载提示**:
   - 对于高频命令，可考虑在空闲时预加载
   - 但 `/copy` 是按需命令，预加载收益有限

3. **类型导出**:
   - 可考虑导出命令特定的参数类型供外部使用
   - 当前参数解析在 `copy.tsx` 内部完成

4. **元数据扩展**:
   - 可考虑添加 `argumentHint` 字段显示参数提示
   - 当前描述已包含用法说明

### 与其他命令的对比

| 命令 | 类型 | 懒加载 |
|------|------|--------|
| `/copy` | local-jsx | 是 |
| `/help` | local-jsx | 是 |
| `/exit` | local-jsx | 是 |
| `/cost` | local | 是 |
| `/compact` | prompt | 否（部分） |

`index.ts` 模式是 Claude Code CLI 命令系统的标准实践，所有非关键命令都应遵循此模式以优化启动性能。
