# 研究文档: src/commands/add-dir/index.ts

## 场景与职责

`index.ts` 是 `/add-dir` 命令的入口定义文件，遵循 Claude Code CLI 的命令注册模式。它定义了命令的元数据和懒加载配置，使得命令系统能够按需加载实际实现。

**核心职责：**
1. 定义命令的元数据（名称、描述、参数提示）
2. 配置命令类型为 `local-jsx`（本地 JSX 命令）
3. 设置懒加载机制，避免启动时加载不必要的代码

## 功能点目的

### 命令定义对象

```typescript
const addDir = {
  type: 'local-jsx',
  name: 'add-dir',
  description: 'Add a new working directory',
  argumentHint: '<path>',
  load: () => import('./add-dir.js'),
} satisfies Command
```

**字段说明：**

| 字段 | 值 | 说明 |
|-----|---|------|
| `type` | `'local-jsx'` | 命令类型，表示这是一个本地执行的 JSX 渲染命令 |
| `name` | `'add-dir'` | 命令标识符，用户通过 `/add-dir` 调用 |
| `description` | `'Add a new working directory'` | 命令描述，显示在帮助信息中 |
| `argumentHint` | `'<path>'` | 参数提示，指示用户需要提供路径参数 |
| `load` | `() => import('./add-dir.js')` | 懒加载函数，按需加载实际实现 |

### 类型安全

使用 `satisfies Command` 确保命令对象符合 `Command` 接口定义：
- 提供编译时类型检查
- 不修改对象类型，保持类型推断

## 具体技术实现

### 懒加载机制

```typescript
load: () => import('./add-dir.js')
```

**工作原理：**
1. 命令注册时仅执行 `index.ts`，不加载 `add-dir.tsx`
2. 当用户实际调用 `/add-dir` 时，命令系统调用 `load()` 函数
3. 动态导入触发 `add-dir.js`（编译后的 `add-dir.tsx`）的加载和执行

**性能优势：**
- 减少启动时的代码加载量
- 未使用的命令不会占用内存

### 模块导入路径

注意导入路径使用 `.js` 扩展名：
```typescript
import type { Command } from '../../commands.js'
load: () => import('./add-dir.js')
```

这是 TypeScript/Node.js ESM 模块系统的要求：
- 源代码中使用 `.js` 扩展名
- TypeScript 编译器解析为对应的 `.ts` 或 `.tsx` 文件
- 运行时加载编译后的 `.js` 文件

## 依赖与外部交互

### 直接依赖

| 模块 | 用途 |
|-----|------|
| `../../commands.js` | `Command` 类型定义 |

### 隐式依赖

通过 `load` 函数间接依赖：
- `./add-dir.js` (编译自 `add-dir.tsx`)
  - 包含命令的实际实现
  - 包含 React/JSX 组件

### 命令系统集成

```
命令系统 (commands.ts)
    ↓ 注册命令
index.ts (命令定义)
    ↓ 懒加载
add-dir.tsx (命令实现)
```

## 风险、边界与改进建议

### 风险分析

1. **加载路径错误**
   - 风险：如果 `load` 函数中的路径错误，命令调用时会抛出模块未找到错误
   - 缓解：路径 `./add-dir.js` 与 `index.ts` 在同一目录，相对路径稳定

2. **循环依赖**
   - 风险：`add-dir.tsx` 可能意外导入 `index.ts` 或其依赖
   - 缓解：`index.ts` 仅导入类型定义，不导入运行时值

### 边界情况

1. **模块加载失败**
   - 如果 `add-dir.tsx` 编译失败或文件缺失，`load()` 会抛出错误
   - 错误处理由命令系统的调用方负责

2. **多次调用**
   - `load()` 可能被调用多次（如用户多次执行命令）
   - ES 模块的导入缓存确保实际代码只执行一次

### 改进建议

1. **预加载优化**
   - 当前实现：完全懒加载
   - 建议：考虑在空闲时预加载常用命令，平衡启动速度和响应延迟

2. **加载错误处理**
   - 当前实现：依赖命令系统的全局错误处理
   - 建议：可在 `load` 函数中添加特定错误处理：
   ```typescript
   load: async () => {
     try {
       return await import('./add-dir.js');
     } catch (error) {
       throw new Error(`Failed to load add-dir command: ${error.message}`);
     }
   }
   ```

3. **类型导出**
   - 当前实现：仅默认导出命令对象
   - 建议：如有需要，可导出命令特定的类型定义供其他模块使用

### 代码规范

该文件遵循 Claude Code CLI 的命令定义规范：
- 命令目录结构：`src/commands/{command-name}/`
- 入口文件：`index.ts`
- 实现文件：`{command-name}.tsx` (JSX 命令) 或 `{command-name}.ts` (普通命令)
- 使用 `satisfies` 进行类型约束
