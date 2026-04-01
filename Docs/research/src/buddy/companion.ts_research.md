# companion.ts 研究文档

## 场景与职责

`companion.ts` 是 Buddy 系统的**核心数据层**，负责根据用户 ID 确定性生成虚拟伙伴的属性（骨骼），并管理伙伴数据的读取和缓存。

**主要使用场景：**
1. **伙伴生成**：基于用户 ID 哈希生成确定性的伙伴属性（物种、眼睛、帽子、稀有度等）
2. **数据读取**：从全局配置中读取存储的伙伴灵魂数据，与实时生成的骨骼合并
3. **缓存优化**：缓存确定性生成结果，避免频繁重新计算

**设计哲学：**
- **骨骼（Bones）**：由用户 ID 哈希确定性生成的属性，不持久化存储
- **灵魂（Soul）**：由 AI 生成的名字和性格描述，持久化存储在配置中
- **分离原因**：防止用户通过编辑配置文件伪造稀有度，同时允许物种重命名不破坏已有伙伴

## 功能点目的

### 1. 确定性随机生成
- 使用 Mulberry32 PRNG 算法，基于用户 ID 哈希生成伪随机数
- 确保同一用户始终获得相同的伙伴外观
- 支持使用自定义种子生成（用于测试或特殊场景）

### 2. 稀有度系统
- 5 级稀有度：common、uncommon、rare、epic、legendary
- 加权随机选择，legendary 概率最低（1/100）
- 稀有度影响属性下限和帽子获取概率

### 3. 属性生成
- **物种**：18 种可选（鸭子、鹅、猫、龙等）
- **眼睛**：6 种符号（·、✦、×、◉、@、°）
- **帽子**：8 种（none、crown、tophat、propeller、halo、wizard、beanie、tinyduck）
- **闪光**：1% 概率获得 shiny 属性
- **属性值**：5 项属性（DEBUGGING、PATIENCE、CHAOS、WISDOM、SNARK），稀有度越高下限越高

### 4. 用户身份识别
- 优先使用 OAuth 账户 UUID
- 回退到本地 userID
- 最终回退到 'anon'

## 具体技术实现

### PRNG 算法：Mulberry32

```typescript
function mulberry32(seed: number): () => number {
  let a = seed >>> 0
  return function () {
    a |= 0
    a = (a + 0x6d2b79f5) | 0
    let t = Math.imul(a ^ (a >>> 15), 1 | a)
    t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296
  }
}
```

**特点：**
- 极小的代码体积（适合 bundle）
- 良好的随机性分布
- 32 位整数运算，跨平台一致

### 字符串哈希

```typescript
function hashString(s: string): number {
  if (typeof Bun !== 'undefined') {
    return Number(BigInt(Bun.hash(s)) & 0xffffffffn)
  }
  // FNV-1a fallback for non-Bun environments
  let h = 2166136261
  for (let i = 0; i < s.length; i++) {
    h ^= s.charCodeAt(i)
    h = Math.imul(h, 16777619)
  }
  return h >>> 0
}
```

**优化：**
- Bun 环境下使用原生 `Bun.hash()`（更快）
- 非 Bun 环境使用 FNV-1a 算法（兼容性）

### 稀有度权重

```typescript
const RARITY_WEIGHTS = {
  common: 60,      // 60%
  uncommon: 25,    // 25%
  rare: 10,        // 10%
  epic: 4,         // 4%
  legendary: 1,    // 1%
}
```

### 属性下限表

```typescript
const RARITY_FLOOR: Record<Rarity, number> = {
  common: 5,
  uncommon: 15,
  rare: 25,
  epic: 35,
  legendary: 50,
}
```

### 属性生成算法

```typescript
function rollStats(rng, rarity): Record<StatName, number> {
  const floor = RARITY_FLOOR[rarity]
  const peak = pick(rng, STAT_NAMES)    // 一项高峰属性
  let dump = pick(rng, STAT_NAMES)      // 一项低谷属性
  while (dump === peak) dump = pick(rng, STAT_NAMES)

  const stats = {} as Record<StatName, number>
  for (const name of STAT_NAMES) {
    if (name === peak) {
      stats[name] = Math.min(100, floor + 50 + Math.floor(rng() * 30))
    } else if (name === dump) {
      stats[name] = Math.max(1, floor - 10 + Math.floor(rng() * 15))
    } else {
      stats[name] = floor + Math.floor(rng() * 40)
    }
  }
  return stats
}
```

**设计：**
- 每项属性值范围 1-100
- 稀有度决定基础下限
- 一项属性显著高于其他（peak）
- 一项属性显著低于其他（dump）
- 其余属性在基础范围内随机

### 缓存机制

```typescript
let rollCache: { key: string; value: Roll } | undefined

export function roll(userId: string): Roll {
  const key = userId + SALT
  if (rollCache?.key === key) return rollCache.value
  const value = rollFrom(mulberry32(hashString(key)))
  rollCache = { key, value }
  return value
}
```

**优化点：**
- 单元素缓存（足够，因为同一进程通常只有一个用户）
- 使用 `SALT` 防止与其他使用相同哈希算法的功能冲突

## 关键代码路径与文件引用

### 导出函数

| 函数 | 用途 |
|------|------|
| `roll(userId)` | 基于用户 ID 生成伙伴骨骼（带缓存） |
| `rollWithSeed(seed)` | 基于自定义种子生成（用于测试） |
| `companionUserId()` | 获取当前用户标识 |
| `getCompanion()` | 获取完整伙伴对象（骨骼 + 灵魂） |

### 类型定义

```typescript
export type Roll = {
  bones: CompanionBones
  inspirationSeed: number  // 用于 AI 生成灵魂时的随机种子
}
```

### 导入依赖

```typescript
import { getGlobalConfig } from '../utils/config.js'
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
```

### 被调用方

| 文件 | 使用方式 |
|------|----------|
| `src/buddy/CompanionSprite.tsx` | `getCompanion()` 获取伙伴数据用于渲染 |
| `src/buddy/prompt.ts` | `getCompanion()` 获取伙伴信息生成提示词 |
| `src/buddy/useBuddyNotification.tsx` | （可能通过其他模块间接使用） |

## 依赖与外部交互

### 配置交互

```typescript
// 读取
const stored = getGlobalConfig().companion  // StoredCompanion | undefined
const userId = companionUserId()            // 从 config.oauthAccount 或 config.userID 获取

// 配置结构
interface GlobalConfig {
  oauthAccount?: { accountUuid: string }
  userID?: string
  companion?: StoredCompanion  // 仅包含灵魂数据
}
```

### 数据合并逻辑

```typescript
export function getCompanion(): Companion | undefined {
  const stored = getGlobalConfig().companion
  if (!stored) return undefined
  const { bones } = roll(companionUserId())
  // 骨骼覆盖存储的数据，防止用户伪造
  return { ...stored, ...bones }
}
```

**安全考虑：**
- 骨骼数据始终从用户 ID 重新生成
- 即使用户编辑配置文件中的稀有度字段，也会被覆盖
- 只有名字和性格（灵魂）可以被持久化修改

## 风险、边界与改进建议

### 已知风险

1. **缓存失效**
   - `rollCache` 是进程级单例，在长时间运行的进程中如果用户切换账户，缓存不会自动失效
   - 当前实现依赖 `key` 比较，理论上可以处理切换，但需要验证

2. **哈希冲突**
   - Mulberry32 是 32 位 PRNG，理论上存在哈希冲突可能
   - 但对于非加密用途（伙伴生成）是可接受的

3. **Bun 依赖**
   - `hashString` 优先使用 `Bun.hash()`，在非 Bun 环境回退到 FNV-1a
   - 两种算法产生的种子不同，可能导致不同环境生成不同伙伴

### 边界情况

1. **匿名用户**
   - 当 `oauthAccount` 和 `userID` 都缺失时，使用 `'anon'`
   - 所有匿名用户共享相同的伙伴（基于 `'anon' + SALT` 哈希）

2. **帽子获取概率**
   - common 稀有度强制 `hat: 'none'`
   - 其他稀有度从 8 种帽子中随机选择

3. **闪光概率**
   - 所有稀有度都有 1% 概率获得 `shiny: true`
   - 与稀有度独立计算

### 改进建议

1. **测试支持**
   - 添加 `resetRollCache()` 函数用于测试隔离
   - 支持通过环境变量覆盖种子

2. **算法优化**
   - 考虑使用 Web Crypto API 替代自定义 PRNG（如果性能允许）
   - 添加种子版本控制，以便未来升级算法时保持向后兼容

3. **功能扩展**
   - 支持用户重新生成伙伴（`reroll`）功能
   - 添加更多属性维度或交互属性

4. **类型安全**
   - `rollStats` 使用类型断言 `as Record<StatName, number>`，可以考虑使用更安全的构建方式

5. **文档**
   - 添加生成算法的详细文档，便于社区实现相同算法（如移动端同步）
