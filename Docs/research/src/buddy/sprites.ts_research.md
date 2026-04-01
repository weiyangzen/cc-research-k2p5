# sprites.ts 研究文档

## 场景与职责

`sprites.ts` 是 Buddy 系统的**精灵渲染引擎**，负责管理和渲染所有伙伴物种的 ASCII 艺术图形。它定义了 18 种不同物种的精灵外观，并提供渲染函数将骨骼数据（眼睛、帽子等）应用到精灵模板上。

**主要使用场景：**
1. **完整精灵渲染**：为 `CompanionSprite` 组件提供 5 行 ASCII 艺术图形
2. **表情符号渲染**：为窄终端模式提供单行表情表示
3. **动画支持**：每个物种有 3 帧动画，用于 idle 动画循环
4. **帽子渲染**：在精灵顶部叠加帽子装饰

## 功能点目的

### 1. 物种定义
定义 18 种不同的伙伴物种，每种都有独特的 ASCII 艺术风格：
- **动物类**：duck、goose、cat、octopus、owl、penguin、turtle、snail、axolotl、capybara、rabbit
- **幻想类**：dragon、ghost、chonk
- **植物/其他**：blob、cactus、mushroom
- **机械类**：robot

### 2. 多帧动画
每个物种定义 3 帧动画：
- **Frame 0**：默认姿势
- **Frame 1**：小动作变化（如尾巴摆动）
- **Frame 2**：更大动作或特效（如烟雾、飞行）

### 3. 眼睛替换
使用占位符 `{E}` 标记眼睛位置，渲染时替换为具体的眼睛符号。

### 4. 帽子系统
8 种可叠加的帽子，在精灵顶部显示（如果第 0 行为空）。

### 5. 表情符号
为窄终端模式提供单行表情表示，每个物种有独特的表情风格。

## 具体技术实现

### 精灵数据结构

```typescript
const BODIES: Record<Species, string[][]> = {
  [duck]: [
    // Frame 0
    [
      '            ',  // Line 0: 帽子槽位（必须为空或仅空格）
      '    __      ',  // Line 1
      '  <({E} )___  ', // Line 2: {E} 是眼睛占位符
      '   (  ._>   ',  // Line 3
      '    `--´    ',  // Line 4
    ],
    // Frame 1...
    // Frame 2...
  ],
  // ... 其他物种
}
```

**尺寸规范：**
- 每帧 5 行
- 每行 12 个字符（`{E}` 替换后变为 1 字符）
- Line 0 为帽子槽位，必须为空或仅空格（Frame 2 可用于特效）

### 帽子定义

```typescript
const HAT_LINES: Record<Hat, string> = {
  none: '',
  crown: '   \\^^^/    ',
  tophat: '   [___]    ',
  propeller: '    -+-     ',
  halo: '   (   )    ',
  wizard: '    /^\\     ',
  beanie: '   (___)    ',
  tinyduck: '    ,>      ',
}
```

### 渲染函数

#### `renderSprite(bones, frame)`

```typescript
export function renderSprite(bones: CompanionBones, frame = 0): string[] {
  const frames = BODIES[bones.species]
  const body = frames[frame % frames.length]!.map(line =>
    line.replaceAll('{E}', bones.eye),
  )
  const lines = [...body]
  
  // 帽子渲染（仅当第 0 行为空时）
  if (bones.hat !== 'none' && !lines[0]!.trim()) {
    lines[0] = HAT_LINES[bones.hat]
  }
  
  // 优化：如果所有帧的第 0 行都为空，删除该行节省空间
  if (!lines[0]!.trim() && frames.every(f => !f[0]!.trim())) {
    lines.shift()
  }
  
  return lines
}
```

**渲染流程：**
1. 获取指定物种的动画帧
2. 循环替换所有 `{E}` 为实际眼睛符号
3. 如果需要且第 0 行为空，添加帽子
4. 如果第 0 行始终为空，删除该行（节省垂直空间）

#### `spriteFrameCount(species)`

```typescript
export function spriteFrameCount(species: Species): number {
  return BODIES[species].length
}
```

返回物种的动画帧数（当前所有物种都是 3 帧）。

#### `renderFace(bones)`

```typescript
export function renderFace(bones: CompanionBones): string {
  const eye: Eye = bones.eye
  switch (bones.species) {
    case duck:
    case goose:
      return `(${eye}>`
    case blob:
      return `(${eye}${eye})`
    case cat:
      return `=${eye}ω${eye}=`
    // ... 其他物种
  }
}
```

为窄终端模式生成单行表情符号。

## 关键代码路径与文件引用

### 导入依赖

```typescript
import type { CompanionBones, Eye, Hat, Species } from './types.js'
import {
  axolotl, blob, cactus, capybara, cat, chonk, dragon, duck,
  ghost, goose, mushroom, octopus, owl, penguin, rabbit, robot,
  snail, turtle,
} from './types.js'
```

### 被调用方

| 文件 | 使用方式 |
|------|----------|
| `src/buddy/CompanionSprite.tsx` | `renderSprite()` 渲染完整精灵，`renderFace()` 渲染表情，`spriteFrameCount()` 获取帧数 |

### 调用链

```
CompanionSprite.tsx
  ├── renderSprite(companion, spriteFrame)  // 完整精灵
  ├── renderFace(companion)                 // 窄终端表情
  └── spriteFrameCount(companion.species)   // 获取动画帧数
```

## 依赖与外部交互

### 类型依赖

```typescript
// 来自 ./types.js
interface CompanionBones {
  species: Species   // 物种类型
  eye: Eye          // 眼睛符号
  hat: Hat          // 帽子类型
}

type Species = 'duck' | 'goose' | 'cat' | ...  // 18 种物种
type Eye = '·' | '✦' | '×' | '◉' | '@' | '°'  // 6 种眼睛
type Hat = 'none' | 'crown' | 'tophat' | ...   // 8 种帽子
```

### 物种常量

物种使用从 `types.js` 导入的常量而非字符串字面量：

```typescript
// types.js 中
export const duck = c(0x64,0x75,0x63,0x6b) as 'duck'

// sprites.js 中使用
import { duck } from './types.js'
[duck]: [ /* 精灵数据 */ ]
```

**原因：** 注释提到有一个物种名称与模型代号冲突，使用 `String.fromCharCode` 构造可以避免在构建输出中出现字面量。

## 风险、边界与改进建议

### 已知风险

1. **硬编码 ASCII 艺术**
   - 所有精灵图形硬编码在源码中，添加新物种需要修改代码
   - 修改现有精灵需要小心保持 12x5 的尺寸约束

2. **眼睛替换简单**
   - 使用简单的 `replaceAll('{E}', eye)`，如果眼睛符号宽度不为 1 可能破坏对齐
   - 当前所有眼睛符号都是单宽度字符（`·✦×◉@°`）

3. **帽子位置限制**
   - 帽子只能放在第 0 行，且要求第 0 行为空
   - 某些物种的 Frame 2 使用第 0 行做特效，此时无法显示帽子

### 边界情况

1. **无效物种**
   - 如果传入未定义的物种，`BODIES[species]` 会返回 `undefined`
   - 调用方（`CompanionSprite`）需要确保物种有效

2. **帧索引越界**
   - `frame % frames.length` 确保索引在范围内
   - 负数帧可能产生意外结果（虽然实际不会传入）

3. **帽子与特效冲突**
   - 如 dragon 的 Frame 2 在第 0 行显示 `~`（烟雾），此时帽子不会显示
   - 这是设计上的权衡

### 改进建议

1. **数据驱动**
   - 将精灵数据提取到 JSON 文件，支持热加载
   - 允许用户自定义精灵（如果开放此功能）

2. **动态尺寸**
   - 当前硬编码 12x5，可以考虑支持可变尺寸
   - 需要同步修改 `CompanionSprite.tsx` 的布局计算

3. **更多动画帧**
   - 当前 3 帧限制动画丰富度
   - 可以扩展到 4-6 帧实现更流畅的动画

4. **眼睛样式扩展**
   - 支持双眼不同样式（如眨眼时一只眼睁一只眼闭）
   - 支持动态眼睛（如跟随鼠标）

5. **帽子位置优化**
   - 支持多位置帽子（如侧面、后面）
   - 支持帽子与特效共存（如帽子显示在烟雾上方）

6. **测试覆盖**
   - 添加测试验证所有物种都有 3 帧
   - 验证眼睛替换后每行长度仍为 12
   - 验证帽子不会破坏精灵对齐

### 物种设计亮点

| 物种 | 特色设计 |
|------|----------|
| dragon | Frame 2 在第 0 行显示 `~` 烟雾效果 |
| penguin | Frame 2 在第 4 行显示 `~ ~` 脚蹼效果 |
| snail | 眼睛位置在左侧，与其他物种不同 |
| ghost | 使用 `/` 和 `\` 创建幽灵轮廓 |
| axolotl | 使用 `}~{` 创建鳃效果 |
| cactus | 手臂位置随帧变化 |
| robot | Frame 2 显示 `*` 天线信号 |
| mushroom | Frame 2 有孢子飘落效果 `. o` |
