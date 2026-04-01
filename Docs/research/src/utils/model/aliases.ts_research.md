# aliases.ts 研究文档

## 场景与职责

`aliases.ts` 是 Claude Code 模型系统的核心类型定义文件，负责：

1. **定义标准模型别名常量**：如 `sonnet`、`opus`、`haiku` 等用户友好的模型简称
2. **提供类型安全**：通过 TypeScript 的 `const` 断言和类型推导，确保模型别名在编译期可检查
3. **模型别名验证**：提供运行时检查函数，验证字符串是否为有效的模型别名
4. **区分模型家族别名**：区分基础别名（如 `opus`）和带修饰符的别名（如 `opus[1m]`）

## 功能点目的

### 1. 标准模型别名定义
定义了用户可以在配置中使用的所有模型别名：
- `sonnet` - Sonnet 系列默认模型
- `opus` - Opus 系列默认模型
- `haiku` - Haiku 系列默认模型
- `best` - 最佳可用模型（当前映射到 Opus）
- `sonnet[1m]` - 1M 上下文窗口的 Sonnet
- `opus[1m]` - 1M 上下文窗口的 Opus
- `opusplan` - 计划模式下使用 Opus，其他情况使用 Sonnet

### 2. 类型导出
- `ModelAlias`: 类型别名，表示所有有效模型别名的联合类型
- 通过 `(typeof MODEL_ALIASES)[number]` 实现类型与常量的同步

### 3. 运行时验证
- `isModelAlias()`: 检查字符串是否为有效的模型别名
- `isModelFamilyAlias()`: 检查字符串是否为模型家族别名（仅 `sonnet`、`opus`、`haiku`）

### 4. 模型家族别名
`MODEL_FAMILY_ALIASES` 定义了可作为通配符使用的别名：
- 当 allowlist 中包含 `opus` 时，允许所有 Opus 系列模型
- 与具体版本（如 `claude-opus-4-5-20251101`）形成层级关系

## 具体技术实现

### 类型定义模式

```typescript
// 使用 const 断言创建只读数组
export const MODEL_ALIASES = [
  'sonnet',
  'opus',
  'haiku',
  'best',
  'sonnet[1m]',
  'opus[1m]',
  'opusplan',
] as const

// 从数组推导联合类型
export type ModelAlias = (typeof MODEL_ALIASES)[number]
```

### 验证函数实现

```typescript
export function isModelAlias(modelInput: string): modelInput is ModelAlias {
  return MODEL_ALIASES.includes(modelInput as ModelAlias)
}
```

使用 TypeScript 的类型谓词（type predicate）`modelInput is ModelAlias`，在返回 `true` 时收窄类型。

### 模型家族别名实现

```typescript
export const MODEL_FAMILY_ALIASES = ['sonnet', 'opus', 'haiku'] as const

export function isModelFamilyAlias(model: string): boolean {
  return (MODEL_FAMILY_ALIASES as readonly string[]).includes(model)
}
```

## 关键代码路径与文件引用

### 导出内容
| 导出 | 类型 | 行号 | 说明 |
|------|------|------|------|
| `MODEL_ALIASES` | 常量数组 | 1-9 | 所有标准模型别名 |
| `ModelAlias` | 类型 | 10 | 模型别名联合类型 |
| `isModelAlias` | 函数 | 12-14 | 验证是否为模型别名 |
| `MODEL_FAMILY_ALIASES` | 常量数组 | 21 | 模型家族别名 |
| `isModelFamilyAlias` | 函数 | 23-25 | 验证是否为家族别名 |

### 依赖导入
无外部依赖，纯类型定义文件。

### 调用方（通过 Grep 发现）
- `src/utils/model/agent.ts` - 子代理模型选择
- `src/utils/model/model.ts` - 主模型解析逻辑
- `src/utils/model/modelAllowlist.ts` - 模型 allowlist 验证
- `src/utils/model/modelOptions.ts` - 模型选项生成
- `src/utils/model/validateModel.ts` - 模型验证
- `src/utils/context.ts` - 上下文窗口计算
- `src/commands/model/model.tsx` - /model 命令实现
- `src/components/ModelPicker.tsx` - 模型选择器 UI
- `src/hooks/useMainLoopModel.ts` - 主循环模型 Hook

## 依赖与外部交互

### 作为基础依赖
此文件是模型系统的最基础层，被几乎所有模型相关模块依赖：

1. **model.ts**: 使用 `isModelAlias` 判断输入是否为别名
2. **modelAllowlist.ts**: 使用 `isModelFamilyAlias` 处理 allowlist 通配符逻辑
3. **agent.ts**: 使用 `MODEL_ALIASES` 定义代理可用的模型选项

### 设计模式
- **单一职责**: 仅负责别名常量和类型定义
- **不可变性**: 使用 `as const` 确保常量不被修改
- **类型安全**: 运行时验证与编译时类型同步

## 风险、边界与改进建议

### 风险点

1. **别名扩展需要多处更新**
   - 添加新别名需要修改此文件
   - 同时需要在 `model.ts` 的 `parseUserSpecifiedModel` 中添加解析逻辑
   - 需要在 `modelOptions.ts` 中添加选项定义
   - 需要在 `configs.ts` 中添加模型配置

2. **`[1m]` 后缀的特殊处理**
   - `[1m]` 作为后缀在多处被特殊处理（如 `context.ts` 的 `has1mContext`）
   - 不在 `MODEL_ALIASES` 中定义所有可能的 `[1m]` 组合

3. **模型家族别名的模糊性**
   - `opus` 可以指代 `opus-4-0`、`opus-4-1`、`opus-4-5`、`opus-4-6` 等多个版本
   - 用户可能期望使用最新版本，但系统可能解析为其他版本

### 边界情况

1. **大小写敏感**
   - `isModelAlias` 使用严格相等比较，大小写敏感
   - 但 `model.ts` 中的 `parseUserSpecifiedModel` 会先将输入转为小写

2. **空字符串和 null**
   - `isModelAlias('')` 返回 `false`
   - 函数参数类型为 `string`，不接受 `null` 或 `undefined`

### 改进建议

1. **自动生成家族别名**
   ```typescript
   // 可以从 MODEL_ALIASES 自动推导
   export const MODEL_FAMILY_ALIASES = MODEL_ALIASES.filter(
     a => !a.includes('[') && !a.includes('plan')
   )
   ```

2. **添加别名元数据**
   ```typescript
   export const MODEL_ALIAS_METADATA = {
     sonnet: { family: 'sonnet', has1mVariant: true, isPlanVariant: false },
     opusplan: { family: 'opus', has1mVariant: false, isPlanVariant: true },
     // ...
   } as const
   ```

3. **考虑国际化**
   - 当前别名均为英文小写
   - 如果未来支持多语言界面，可能需要别名本地化映射

4. **版本化别名**
   - 考虑添加版本化别名如 `sonnet-4-6`、`opus-4-5`
   - 让用户可以更精确地指定模型版本
