# effort/index.ts 深度研究文档

## 场景与职责

`index.ts` 是 `/effort` 命令的入口配置文件，遵循 Claude Code CLI 的命令注册模式。它定义了命令的元数据、类型和行为属性，将命令实现与命令系统解耦。

**核心职责：**
1. 定义 `/effort` 命令的元数据（名称、描述、参数提示）
2. 指定命令类型为 `local-jsx`（交互式 React 组件命令）
3. 配置命令的即时执行属性（immediate）
4. 提供懒加载入口指向实际实现

## 功能点目的

### 命令元数据定义

| 属性 | 值 | 说明 |
|------|-----|------|
| `type` | `'local-jsx'` | 命令类型：本地 JSX 交互式命令 |
| `name` | `'effort'` | 命令名称，用户输入 `/effort` 触发 |
| `description` | `'Set effort level for model usage'` | 命令描述，显示在帮助和自动补全中 |
| `argumentHint` | `'[low\|medium\|high\|max\|auto]'` | 参数提示，显示在命令后 |
| `immediate` | 动态计算 | 是否立即执行（不等待当前查询完成） |

### 即时执行控制

`immediate` 属性决定命令执行时机：
- `true`: 命令在当前查询运行时立即执行（用于模型配置类命令）
- `false`: 命令排队等待当前查询完成后执行

该值通过 `shouldInferenceConfigCommandBeImmediate()` 动态计算，支持：
- 内部用户（ant）始终启用
- 外部用户通过 GrowthBook 特性标志控制

### 懒加载机制

```typescript
load: () => import('./effort.js')
```

- 使用动态导入延迟加载 `effort.tsx` 的实现
- 减少启动时的模块加载开销
- 仅在用户实际调用 `/effort` 时加载相关代码

## 具体技术实现

### 代码结构

```typescript
import type { Command } from '../../commands.js'
import { shouldInferenceConfigCommandBeImmediate } from '../../utils/immediateCommand.js'

export default {
  type: 'local-jsx',
  name: 'effort',
  description: 'Set effort level for model usage',
  argumentHint: '[low|medium|high|max|auto]',
  get immediate() {
    return shouldInferenceConfigCommandBeImmediate()
  },
  load: () => import('./effort.js'),
} satisfies Command
```

### 类型安全

使用 `satisfies Command` 确保配置对象符合 `Command` 类型定义：
- 在编译时验证所有必需属性
- 保持类型推断，允许后续扩展
- 与命令系统的其他命令保持一致

### immediate 计算逻辑

```typescript
get immediate() {
  return shouldInferenceConfigCommandBeImmediate()
}
```

使用 getter 而非静态值，确保每次访问时重新计算：
- 支持特性标志的动态变化
- 适应运行时环境变化（如用户登录状态改变）

`shouldInferenceConfigCommandBeImmediate()` 的实现逻辑：
```typescript
export function shouldInferenceConfigCommandBeImmediate(): boolean {
  return (
    process.env.USER_TYPE === 'ant' ||
    getFeatureValue_CACHED_MAY_BE_STALE('tengu_immediate_model_command', false)
  )
}
```

## 关键代码路径与文件引用

### 依赖关系

```
index.ts
├── Command type (../../commands.js)
└── shouldInferenceConfigCommandBeImmediate (../../utils/immediateCommand.js)
    └── getFeatureValue_CACHED_MAY_BE_STALE (../services/analytics/growthbook.js)
```

### 被引用关系

```
commands.ts
└── effort (./commands/effort/index.js)
    └── 加入 COMMANDS 数组
```

### 命令注册流程

1. `commands.ts` 导入 `effort` 命令配置
2. `getCommands()` 将命令加入可用命令列表
3. 用户输入 `/effort` 时，REPL 查找命令配置
4. 根据 `type: 'local-jsx'` 调用 `load()` 动态导入实现
5. 执行 `effort.tsx` 中的 `call()` 函数

## 依赖与外部交互

### 1. 命令系统 (commands.ts)
- 导入 `Command` 类型定义
- 命令配置通过 `satisfies Command` 进行类型检查
- 被 `commands.ts` 导入并加入命令列表

### 2. 即时执行控制 (immediateCommand.ts)
- 导入 `shouldInferenceConfigCommandBeImmediate()`
- 与 `/model`、`/fast` 等推理配置命令共享相同的即时执行逻辑
- 通过 GrowthBook 特性标志控制外部用户行为

### 3. 懒加载系统
- 使用 ES 动态导入 (`import()`) 实现代码分割
- 实际实现文件 `effort.tsx` 编译输出为 `effort.js`
- 符合 CLI 的命令懒加载模式

## 风险、边界与改进建议

### 已知风险

1. **动态导入路径**
   - 路径 `./effort.js` 是编译后的文件名
   - 如果构建配置改变导致输出文件名变化，懒加载会失败
   - 需要确保 TypeScript 编译配置稳定

2. **immediate 动态计算**
   - 每次访问 `immediate` 都重新计算
   - 虽然计算成本低，但在大量命令扫描时可能有轻微性能影响
   - 考虑是否需要缓存机制

### 边界情况

| 场景 | 行为 |
|------|------|
| 模块加载失败 | 动态导入失败会抛出错误，由命令系统捕获处理 |
| 类型不匹配 | 编译时 `satisfies Command` 会报错 |
| 缺少属性 | TypeScript 编译错误 |

### 改进建议

1. **路径常量化**
   ```typescript
   const EFFORT_MODULE_PATH = './effort.js'
   load: () => import(EFFORT_MODULE_PATH)
   ```
   便于统一管理和修改

2. **文档注释**
   添加 JSDoc 说明命令用途和参数：
   ```typescript
   /**
    * /effort command - Control model effort level
    * @see effort.tsx for implementation
    */
   export default { ... }
   ```

3. **特性标志监控**
   考虑添加日志记录 `immediate` 值的计算结果，便于调试：
   ```typescript
   get immediate() {
     const value = shouldInferenceConfigCommandBeImmediate()
     logForDebugging(`effort command immediate: ${value}`)
     return value
   }
   ```

4. **命令分组**
   考虑添加 `category` 或 `group` 元数据，将 `/effort`、`/model`、`/fast` 等推理配置命令分组，便于帮助系统组织展示

5. **别名支持**
   考虑添加常用别名：
   ```typescript
   aliases: ['e'],  // /e 作为 /effort 的快捷方式
   ```

### 测试建议

1. **类型测试**：确保配置对象符合 `Command` 类型
2. **懒加载测试**：验证 `load()` 正确返回模块
3. **immediate 计算测试**：测试不同用户类型和特性标志组合下的行为
