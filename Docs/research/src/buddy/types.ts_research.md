# types.ts 研究文档

## 场景与职责

`types.ts` 是 Buddy 系统的**类型定义和常量模块**，集中定义了所有与虚拟伙伴相关的类型、常量和辅助类型。它是整个 Buddy 系统的基础，被其他所有模块依赖。

**主要使用场景：**
1. **类型定义**：为伙伴数据（骨骼、灵魂、稀有度等）提供 TypeScript 类型
2. **常量导出**：导出物种、眼睛、帽子、属性名等常量数组
3. **稀有度系统**：定义稀有度级别、权重、颜色和星级表示

## 功能点目的

### 1. 稀有度系统
定义 5 级稀有度体系，影响伙伴的外观生成和属性下限：
- **common**（普通）：最基础的外观
- **uncommon**（罕见）：略微特殊
- **rare**（稀有）：明显不同
- **epic**（史诗）：非常罕见
- **legendary**（传说）：极其罕见

### 2. 物种定义
定义 18 种可选的伙伴物种，每种都有独特的 ASCII 艺术风格。

### 3. 外观定制
- **眼睛**：6 种不同的眼睛符号
- **帽子**：8 种可叠加的装饰帽子
- **闪光**：1% 概率获得的特殊视觉效果

### 4. 属性系统
定义 5 项 RPG 风格的属性，用于描述伙伴的性格特点：
- DEBUGGING（调试能力）
- PATIENCE（耐心）
- CHAOS（混乱度）
- WISDOM（智慧）
- SNARK（讽刺度）

### 5. 数据模型
定义伙伴数据的三个层次：
- **CompanionBones**：确定性生成的外观属性
- **CompanionSoul**：AI 生成的名字和性格
- **Companion**：完整的伙伴对象（骨骼 + 灵魂）
- **StoredCompanion**：实际持久化的数据（仅灵魂）

## 具体技术实现

### 稀有度定义

```typescript
export const RARITIES = [
  'common',
  'uncommon', 
  'rare',
  'epic',
  'legendary',
] as const
export type Rarity = (typeof RARITIES)[number]
```

使用 `as const` 创建只读元组，并通过索引访问派生联合类型。

### 物种定义（特殊编码）

```typescript
const c = String.fromCharCode

export const duck = c(0x64,0x75,0x63,0x6b) as 'duck'
export const goose = c(0x67, 0x6f, 0x6f, 0x73, 0x65) as 'goose'
// ... 其他物种
```

**特殊编码原因：**
- 注释说明有一个物种名称与模型代号冲突
- 构建输出检查（`excluded-strings.txt`）会扫描构建产物
- 使用 `String.fromCharCode` 在运行时构造字符串，避免字面量出现在 bundle 中
- `as` 类型断言仅在类型层面生效，运行时已被擦除

### 物种列表

```typescript
export const SPECIES = [
  duck, goose, blob, cat, dragon, octopus, owl, penguin,
  turtle, snail, ghost, axolotl, capybara, cactus, robot,
  rabbit, mushroom, chonk,
] as const
export type Species = (typeof SPECIES)[number]
```

### 眼睛选项

```typescript
export const EYES = ['·', '✦', '×', '◉', '@', '°'] as const
export type Eye = (typeof EYES)[number]
```

所有眼睛符号都是单宽度 Unicode 字符，确保 ASCII 艺术对齐。

### 帽子选项

```typescript
export const HATS = [
  'none',
  'crown',
  'tophat',
  'propeller',
  'halo',
  'wizard',
  'beanie',
  'tinyduck',
] as const
export type Hat = (typeof HATS)[number]
```

### 属性名

```typescript
export const STAT_NAMES = [
  'DEBUGGING',
  'PATIENCE',
  'CHAOS',
  'WISDOM',
  'SNARK',
] as const
export type StatName = (typeof STAT_NAMES)[number]
```

### 数据模型

#### CompanionBones（骨骼）
```typescript
export type CompanionBones = {
  rarity: Rarity
  species: Species
  eye: Eye
  hat: Hat
  shiny: boolean
  stats: Record<StatName, number>
}
```
**特点：** 完全由用户 ID 哈希确定性生成，不持久化存储。

#### CompanionSoul（灵魂）
```typescript
export type CompanionSoul = {
  name: string
  personality: string
}
```
**特点：** 由 AI 生成，持久化存储在配置中。

#### Companion（完整伙伴）
```typescript
export type Companion = CompanionBones &
  CompanionSoul & {
    hatchedAt: number  // 时间戳（ms）
  }
```

#### StoredCompanion（存储格式）
```typescript
export type StoredCompanion = CompanionSoul & { hatchedAt: number }
```
**设计原因：** 骨骼在读取时重新生成，防止用户通过编辑配置伪造稀有度。

### 稀有度权重

```typescript
export const RARITY_WEIGHTS = {
  common: 60,
  uncommon: 25,
  rare: 10,
  epic: 4,
  legendary: 1,
} as const satisfies Record<Rarity, number>
```

使用 `satisfies` 确保对象包含所有 `Rarity` 键，同时保持字面量类型推断。

### 稀有度星级

```typescript
export const RARITY_STARS = {
  common: '★',
  uncommon: '★★',
  rare: '★★★',
  epic: '★★★★',
  legendary: '★★★★★',
} as const satisfies Record<Rarity, string>
```

### 稀有度颜色

```typescript
export const RARITY_COLORS = {
  common: 'inactive',
  uncommon: 'success',
  rare: 'permission',
  epic: 'autoAccept',
  legendary: 'warning',
} as const satisfies Record<Rarity, keyof import('../utils/theme.js').Theme>
```

颜色值引用主题系统的颜色名，确保与 UI 主题一致。

## 关键代码路径与文件引用

### 导出内容

| 导出 | 类型 | 用途 |
|------|------|------|
| `RARITIES` | 常量数组 | 稀有度级别列表 |
| `Rarity` | 类型 | 稀有度联合类型 |
| `SPECIES` | 常量数组 | 物种列表 |
| `Species` | 类型 | 物种联合类型 |
| `EYES` | 常量数组 | 眼睛选项列表 |
| `Eye` | 类型 | 眼睛联合类型 |
| `HATS` | 常量数组 | 帽子选项列表 |
| `Hat` | 类型 | 帽子联合类型 |
| `STAT_NAMES` | 常量数组 | 属性名列表 |
| `StatName` | 类型 | 属性名联合类型 |
| `CompanionBones` | 接口 | 骨骼数据类型 |
| `CompanionSoul` | 接口 | 灵魂数据类型 |
| `Companion` | 接口 | 完整伙伴类型 |
| `StoredCompanion` | 接口 | 存储格式类型 |
| `RARITY_WEIGHTS` | 常量对象 | 稀有度生成权重 |
| `RARITY_STARS` | 常量对象 | 稀有度星级表示 |
| `RARITY_COLORS` | 常量对象 | 稀有度主题颜色 |

### 被调用方

| 文件 | 使用内容 |
|------|----------|
| `src/buddy/companion.ts` | 几乎所有类型和常量 |
| `src/buddy/sprites.ts` | `Species` 类型和物种常量 |
| `src/buddy/CompanionSprite.tsx` | `RARITY_COLORS` |
| `src/buddy/prompt.ts` | （可能通过 companion.ts 间接使用） |

### 导入示例

```typescript
// companion.ts
import {
  type Companion,
  type CompanionBones,
  EYES,
  HATS,
  RARITIES,
  RARITY_WEIGHTS,
  type Rarity,
  SPECIES,
  STAT_NAMES,
  type StatName,
} from './types.js'

// sprites.ts
import type { CompanionBones, Eye, Hat, Species } from './types.js'
import {
  axolotl, blob, cactus, capybara, cat, chonk, dragon, duck,
  ghost, goose, mushroom, octopus, owl, penguin, rabbit, robot,
  snail, turtle,
} from './types.js'
```

## 依赖与外部交互

### 外部依赖

```typescript
import('../utils/theme.js').Theme  // 仅在 RARITY_COLORS 的类型注解中使用
```

### 无运行时依赖

`types.ts` 是纯类型/常量模块，没有运行时依赖（除了类型导入）。

## 风险、边界与改进建议

### 已知风险

1. **物种编码复杂性**
   - 使用 `String.fromCharCode` 构造物种名称增加了代码复杂性
   - 调试时难以直接看到物种名称
   - 如果编码错误可能导致运行时错误

2. **类型导入耦合**
   - `RARITY_COLORS` 的类型注解依赖 `../utils/theme.js`
   - 虽然只在类型层面，但仍增加了模块耦合

3. **常量扩展性**
   - 添加新物种需要修改此文件并同步更新 `sprites.ts`
   - 添加新眼睛/帽子需要确保与现有 ASCII 艺术兼容

### 边界情况

1. **类型安全**
   - `as const` 和 `satisfies` 提供了良好的类型安全
   - 但 `String.fromCharCode` 的返回值是 `string`，需要 `as` 断言

2. **国际化**
   - 属性名（DEBUGGING 等）是英文硬编码
   - 如果未来需要本地化，需要额外处理

3. **主题依赖**
   - `RARITY_COLORS` 的颜色名必须与 `Theme` 类型保持一致
   - 如果主题颜色重命名，需要同步更新

### 改进建议

1. **物种编码**
   - 考虑添加注释说明每个物种的编码值
   - 或者添加一个反向映射用于调试

```typescript
// 调试辅助
export const SPECIES_DEBUG: Record<Species, string> = {
  [duck]: 'duck',
  [goose]: 'goose',
  // ...
}
```

2. **类型生成**
   - 考虑使用代码生成工具从配置文件生成类型
   - 便于非程序员修改物种/眼睛/帽子选项

3. **验证函数**
   - 添加运行时验证函数，确保字符串是有效的 Species/Eye/Hat

```typescript
export function isValidSpecies(s: string): s is Species {
  return SPECIES.includes(s as Species)
}
```

4. **文档生成**
   - 从类型定义自动生成文档（如物种列表、稀有度说明）

5. **主题解耦**
   - 考虑将 `RARITY_COLORS` 移到主题模块，减少循环依赖风险

6. **扩展性**
   - 考虑为物种添加元数据（如描述、栖息地、食物偏好）
   - 支持未来可能的伙伴养成系统
