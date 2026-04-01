# emptyUsage.ts 深度研究文档

## 场景与职责

`emptyUsage.ts` 是一个极简的常量定义模块，其核心目的是：

1. **打破循环依赖**：将 `EMPTY_USAGE` 常量从 `logging.ts` 中提取出来，避免 `bridge/replBridge.ts` 导入时 transitively 引入大量依赖
2. **提供零初始化用量对象**：为 API 调用提供默认的、零值的用量统计对象

该模块的设计体现了对模块边界和依赖管理的精细控制。

## 功能点目的

### 1. 循环依赖打破

原始问题（根据注释）：
```
logging.ts → api/errors.ts → utils/messages.ts → BashTool.tsx → the world
```

通过将 `EMPTY_USAGE` 提取到独立模块，`bridge/replBridge.ts` 可以直接导入而不触发整个依赖链。

### 2. 零值用量常量

提供标准化的零值用量对象，用于：
- API 调用前的初始状态
- 错误情况下的默认值
- 类型安全的空值表示

## 具体技术实现

### 类型定义

```typescript
import type { NonNullableUsage } from '../../entrypoints/sdk/sdkUtilityTypes.js'
```

`NonNullableUsage` 定义了完整的用量统计结构，所有字段都是非可选的。

### 常量定义

```typescript
export const EMPTY_USAGE: Readonly<NonNullableUsage> = {
  input_tokens: 0,
  cache_creation_input_tokens: 0,
  cache_read_input_tokens: 0,
  output_tokens: 0,
  server_tool_use: { web_search_requests: 0, web_fetch_requests: 0 },
  service_tier: 'standard',
  cache_creation: {
    ephemeral_1h_input_tokens: 0,
    ephemeral_5m_input_tokens: 0,
  },
  inference_geo: '',
  iterations: [],
  speed: 'standard',
}
```

**字段说明：**

| 字段 | 类型 | 说明 |
|------|------|------|
| `input_tokens` | `number` | 输入 token 数量 |
| `cache_creation_input_tokens` | `number` | 创建缓存的输入 token |
| `cache_read_input_tokens` | `number` | 读取缓存的输入 token |
| `output_tokens` | `number` | 输出 token 数量 |
| `server_tool_use` | `object` | 服务器端工具使用统计 |
| `service_tier` | `string` | 服务层级（如 'standard', 'fast'） |
| `cache_creation` | `object` | 缓存创建的详细统计 |
| `inference_geo` | `string` | 推理地理区域 |
| `iterations` | `array` | 迭代统计（用于多轮推理） |
| `speed` | `string` | 速度模式 |

### 不可变性

使用 `Readonly<T>` 类型修饰符确保常量不会被意外修改：

```typescript
export const EMPTY_USAGE: Readonly<NonNullableUsage>
```

这意味着任何尝试修改 `EMPTY_USAGE` 的操作都会在编译时报错。

## 关键代码路径与文件引用

### 依赖文件

| 文件 | 用途 |
|------|------|
| `src/entrypoints/sdk/sdkUtilityTypes.js` | `NonNullableUsage` 类型定义 |

### 被调用方

| 文件 | 导入方式 |
|------|---------|
| `src/services/api/logging.ts` | `import { EMPTY_USAGE } from './emptyUsage.js'` |

在 `logging.ts` 中：
```typescript
import { EMPTY_USAGE } from './emptyUsage.js'
export { EMPTY_USAGE }
```

通过重新导出，`logging.ts` 的消费者可以继续从 `logging.ts` 导入 `EMPTY_USAGE`，而只有需要打破循环依赖的模块（如 `bridge/replBridge.ts`）才需要直接从 `emptyUsage.ts` 导入。

## 依赖与外部交互

### 外部依赖

该模块仅依赖 TypeScript 类型系统，无运行时依赖。

### 类型依赖

```typescript
import type { NonNullableUsage } from '../../entrypoints/sdk/sdkUtilityTypes.js'
```

注意使用 `import type` 确保类型在编译时被擦除，不产生运行时依赖。

## 风险、边界与改进建议

### 已知风险

1. **类型同步**：如果 `NonNullableUsage` 类型定义发生变化，`EMPTY_USAGE` 需要同步更新，否则会导致类型错误
2. **过度拆分**：虽然解决了循环依赖，但过度细分的模块可能增加项目复杂度

### 边界情况

1. **深拷贝需求**：虽然 `EMPTY_USAGE` 是 `Readonly` 的，但如果其字段包含对象（如 `server_tool_use`），这些嵌套对象在 JavaScript 运行时仍可被修改。消费者需要自行深拷贝如果需要可变副本

```typescript
// 安全的深拷贝方式
const mutableUsage = JSON.parse(JSON.stringify(EMPTY_USAGE))
```

### 改进建议

1. **冻结对象**：使用 `Object.freeze` 在运行时层面也确保不可变性：

```typescript
export const EMPTY_USAGE: Readonly<NonNullableUsage> = Object.freeze({
  // ... 字段
  server_tool_use: Object.freeze({
    web_search_requests: 0,
    web_fetch_requests: 0,
  }),
  cache_creation: Object.freeze({
    ephemeral_1h_input_tokens: 0,
    ephemeral_5m_input_tokens: 0,
  }),
  iterations: Object.freeze([]),
})
```

2. **工厂函数**：提供一个创建可变副本的工厂函数：

```typescript
export function createEmptyUsage(): NonNullableUsage {
  return {
    input_tokens: 0,
    cache_creation_input_tokens: 0,
    cache_read_input_tokens: 0,
    output_tokens: 0,
    server_tool_use: { web_search_requests: 0, web_fetch_requests: 0 },
    service_tier: 'standard',
    cache_creation: {
      ephemeral_1h_input_tokens: 0,
      ephemeral_5m_input_tokens: 0,
    },
    inference_geo: '',
    iterations: [],
    speed: 'standard',
  }
}
```

3. **文档化依赖关系**：在代码注释中更详细地说明循环依赖的具体路径，帮助维护者理解该模块存在的必要性

4. **类型守卫**：添加类型守卫函数帮助消费者判断用量对象是否为空：

```typescript
export function isEmptyUsage(usage: NonNullableUsage): boolean {
  return usage.input_tokens === 0 && 
         usage.output_tokens === 0 && 
         usage.cache_read_input_tokens === 0 &&
         usage.cache_creation_input_tokens === 0
}
```

### 架构启示

该模块展示了处理循环依赖的一种模式：

1. **识别循环**：`A → B → C → A`
2. **提取共享**：将 `A` 中导致循环的部分提取到 `D`
3. **重新路由**：让 `B` 从 `D` 导入，打破 `A → B → C → A` 循环

这种模式在大型 TypeScript 项目中很常见，特别是在涉及工具函数、常量定义和类型定义的场景中。
