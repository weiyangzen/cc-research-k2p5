# index.ts 研究文档

## 场景与职责

`index.ts` 是 `/color` 斜杠命令的入口模块，采用**延迟加载（lazy-loading）**模式定义命令元数据。该模块本身不包含实际实现逻辑，仅作为命令注册和发现的接口，将实际实现推迟到命令被调用时才加载。

这种设计模式在 Claude Code 中被广泛采用，目的是：
- **减少启动时间**：避免在应用启动时加载所有命令的实现代码
- **优化内存使用**：仅加载用户实际使用的命令
- **改善代码组织**：将命令元数据与实现分离

## 功能点目的

### 1. 命令元数据定义
定义 `/color` 命令的基本信息：
- **名称**：`color`
- **描述**：`Set the prompt bar color for this session`
- **类型**：`local-jsx`（本地JSX命令，直接操作UI状态）
- **参数提示**：`<color|default>`

### 2. 延迟加载配置
通过 `load` 属性指定实际实现的动态导入路径：
```typescript
load: () => import('./color.js')
```

### 3. 立即执行标记
设置 `immediate: true`，表示该命令无需等待停止点（stop point），可以立即执行并绕过命令队列。

## 具体技术实现

### 类型约束

使用 TypeScript 的 `satisfies` 关键字确保命令对象符合 `Command` 类型：

```typescript
const color = {
  type: 'local-jsx',
  name: 'color',
  description: 'Set the prompt bar color for this session',
  immediate: true,
  argumentHint: '<color|default>',
  load: () => import('./color.js'),
} satisfies Command
```

### 延迟加载机制

```
命令注册阶段 (commands.ts)
        ↓
导入 index.ts (仅元数据，无实现代码)
        ↓
用户输入 /color
        ↓
命令调度器调用 cmd.load()
        ↓
动态导入 ./color.js (实际实现)
        ↓
执行 color.ts 中的 call 函数
```

### 关键代码路径

**模块导出**（行 16）：
```typescript
export default color
```

**类型导入**（行 5）：
```typescript
import type { Command } from '../../commands.js'
```

## 依赖与外部交互

### 直接依赖模块

| 模块路径 | 用途 |
|---------|------|
| `../../commands.js` | `Command` 类型定义 |

### 依赖关系图

```
index.ts
└── commands.ts (Command type)
    └── types/command.ts (Command 详细类型定义)
```

### 外部交互

1. **命令注册**：被 `commands.ts` 导入并注册到全局命令列表
2. **动态导入**：在命令执行时动态加载 `./color.js` 模块
3. **类型系统**：通过 `satisfies Command` 确保类型安全

## 风险、边界与改进建议

### 已知风险

1. **循环依赖风险**
   - `index.ts` 导入 `../../commands.js` 获取 `Command` 类型
   - `commands.ts` 又导入 `./commands/color/index.js` 注册命令
   - 虽然 TypeScript 类型导入在编译后消失，但仍需注意潜在的运行时循环依赖

2. **动态导入失败**
   - 如果 `./color.js` 文件损坏或缺失，延迟加载会失败
   - 错误只在用户实际调用命令时才会暴露

3. **类型漂移风险**
   - `Command` 类型在 `types/command.ts` 中定义
   - 如果该类型发生变化（如新增必填字段），所有命令的 `index.ts` 都需要更新

### 边界情况

1. **模块热重载**：在开发环境下，如果 `color.ts` 被修改，动态导入会获取最新版本
2. **多次调用**：同一个会话中多次调用 `/color` 只会加载一次模块（ESM 模块缓存）
3. **导入路径**：使用相对路径 `./color.js`（带 `.js` 扩展名），符合 ESM 规范

### 改进建议

1. **添加加载错误处理**
   ```typescript
   load: async () => {
     try {
       return await import('./color.js')
     } catch (error) {
       throw new Error(`Failed to load color command: ${error.message}`)
     }
   }
   ```

2. **添加预加载支持**
   ```typescript
   // 在空闲时预加载常用命令
   export const preload = () => import('./color.js')
   ```

3. **类型导出**
   ```typescript
   // 导出命令特定类型供其他模块使用
   export type ColorCommand = typeof color
   ```

4. **元数据扩展**
   ```typescript
   // 可考虑添加更多元数据
   {
     category: 'appearance',
     examples: ['/color red', '/color default'],
     relatedCommands: ['rename', 'theme'],
   }
   ```

### 代码风格一致性

该模块遵循 Claude Code 的命令模块标准结构：
- 文件头部注释说明模块用途
- 类型导入使用 `import type`
- 使用 `satisfies` 进行类型约束（而非类型断言 `as`）
- 默认导出命令对象

所有新命令应遵循相同的模式，确保代码库的一致性和可维护性。
