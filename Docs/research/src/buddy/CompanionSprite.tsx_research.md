# CompanionSprite.tsx 研究文档

## 场景与职责

`CompanionSprite.tsx` 是 Claude Code 的 **Buddy 系统** 的核心 UI 组件，负责在终端界面中渲染一个 ASCII 艺术风格的虚拟伙伴（Companion）。该伙伴以精灵形式显示在输入框旁边，具有动画效果、对话气泡和交互反馈。

**主要使用场景：**
1. **日常陪伴**：在 REPL 界面显示一个持续存在的 ASCII 精灵
2. **交互反馈**：当用户与伙伴互动（如 `/buddy pet`）时显示爱心动画
3. **对话展示**：通过气泡展示伙伴的简短评论（`companionReaction`）
4. **终端适配**：根据终端宽度自动切换完整精灵/简化表情模式

## 功能点目的

### 1. 精灵渲染系统
- **完整精灵模式**（终端宽度 ≥ 100 列）：显示 5 行 ASCII 艺术精灵 + 名字
- **简化模式**（终端宽度 < 100 列）：仅显示单行表情符号 + 名字/对话
- **动画系统**：基于 500ms tick 的 idle 动画序列，包含眨眼、小动作

### 2. 对话气泡系统
- **SpeechBubble 组件**：带圆角边框的文本气泡，支持自动换行
- **显示时长**：默认显示 20 个 tick（约 10 秒）
- **淡出效果**：最后 6 个 tick 开始淡出（约 3 秒）
- **位置适配**：全屏模式下浮动显示，非全屏模式下内联显示

### 3. 宠物互动系统
- **爱心动画**：`/buddy pet` 命令触发 2.5 秒的飘浮爱心效果
- **兴奋状态**：宠物互动期间精灵进入快速动画循环

### 4. 布局协调
- **`companionReservedColumns`**：计算精灵占用的列数，通知输入框调整宽度
- **响应式布局**：根据终端尺寸、全屏状态、对话状态动态调整

## 具体技术实现

### 关键常量与配置

```typescript
const TICK_MS = 500;                    // 动画帧率
const BUBBLE_SHOW = 20;                 // 气泡显示 tick 数 (~10s)
const FADE_WINDOW = 6;                  // 淡出窗口 tick 数 (~3s)
const PET_BURST_MS = 2500;              // 宠物动画持续时间
const MIN_COLS_FOR_FULL_SPRITE = 100;   // 完整精灵模式最小列数
const SPRITE_BODY_WIDTH = 12;           // 精灵主体宽度
const BUBBLE_WIDTH = 36;                // 气泡宽度（含尾巴）
```

### Idle 动画序列

```typescript
const IDLE_SEQUENCE = [0, 0, 0, 0, 1, 0, 0, 0, -1, 0, 0, 2, 0, 0, 0];
// 0 = 静止帧, 1/2 = 小动作帧, -1 = 眨眼（在帧 0 上替换眼睛为 '-'）
```

### 核心组件

#### `CompanionSprite()`
主渲染组件，职责：
1. 订阅 AppState 获取 `companionReaction`、`companionPetAt`、`footerSelection`
2. 管理本地 tick 状态（500ms 间隔）
3. 根据终端宽度决定渲染模式
4. 处理宠物动画的时间同步

**状态管理：**
```typescript
const [tick, setTick] = useState(0);                    // 动画 tick
const lastSpokeTick = useRef(0);                        // 上次对话 tick
const [{ petStartTick, forPetAt }, setPetStart] = useState(...);  // 宠物动画同步
```

**渲染逻辑分支：**
1. `feature('BUDDY')` 关闭 → 返回 null
2. `companionMuted` 或没有 companion → 返回 null
3. `columns < MIN_COLS_FOR_FULL_SPRITE` → 简化模式（单行表情）
4. `reaction` 存在且非全屏 → 内联气泡模式
5. `isFullscreenActive()` → 仅精灵主体（气泡由 `CompanionFloatingBubble` 处理）

#### `CompanionFloatingBubble()`
全屏模式下的浮动气泡组件：
- 挂载在 `FullscreenLayout` 的 `bottomFloat` 插槽
- 独立于精灵主体，避免被 `overflowY: hidden` 裁剪
- 自主管理 tick 计数实现淡出效果

#### `SpeechBubble()`
气泡 UI 组件：
- 支持两种尾巴样式：`"right"`（右侧尾巴）、`"down"`（下方尾巴）
- 自动文本换行（最大宽度 30 字符）
- 支持淡出状态样式

### 关键工具函数

#### `companionReservedColumns(terminalColumns, speaking)`
计算精灵占用的水平空间：
```typescript
if (!feature('BUDDY')) return 0;
if (!companion || companionMuted) return 0;
if (terminalColumns < MIN_COLS_FOR_FULL_SPRITE) return 0;
// 计算：精灵宽度 + 内边距 + 气泡宽度（如正在对话且非全屏）
return spriteColWidth(nameWidth) + SPRITE_PADDING_X + bubble;
```

#### `spriteColWidth(nameWidth)`
计算精灵列宽，取精灵主体宽度和名字宽度的最大值。

## 关键代码路径与文件引用

### 导入依赖
```typescript
import { feature } from 'bun:bundle';                                    // 特性开关
import { useTerminalSize } from '../hooks/useTerminalSize.js';           // 终端尺寸
import { useAppState, useSetAppState } from '../state/AppState.js';      // 全局状态
import { getGlobalConfig } from '../utils/config.js';                    // 配置读取
import { isFullscreenActive } from '../utils/fullscreen.js';             // 全屏检测
import { getCompanion } from './companion.js';                           // 伙伴数据
import { renderFace, renderSprite, spriteFrameCount } from './sprites.js'; // 精灵渲染
import { RARITY_COLORS } from './types.js';                              // 稀有度颜色
```

### 被调用方

| 文件 | 使用方式 |
|------|----------|
| `src/screens/REPL.tsx` | 导入 `CompanionSprite`、`CompanionFloatingBubble`、`MIN_COLS_FOR_FULL_SPRITE`；根据 `companionVisible`、`companionNarrow` 条件渲染 |
| `src/components/PromptInput/PromptInput.tsx` | 导入 `companionReservedColumns`；计算输入框可用宽度 |

### 状态依赖

```typescript
// 从 AppState 订阅
const reaction = useAppState(s => s.companionReaction);      // 当前对话内容
const petAt = useAppState(s => s.companionPetAt);            // 上次宠物时间戳
const focused = useAppState(s => s.footerSelection === 'companion');  // 是否聚焦
```

## 依赖与外部交互

### 依赖模块

| 模块 | 用途 |
|------|------|
| `bun:bundle` | 特性开关 `feature('BUDDY')` |
| `figures` | 爱心符号 `figures.heart` |
| `react` | React 组件基础 |
| `../hooks/useTerminalSize.js` | 获取终端尺寸 |
| `../ink/stringWidth.js` | 计算字符串显示宽度 |
| `../ink.js` | `Box`、`Text` 组件 |
| `../state/AppState.js` | 全局状态管理 |
| `../utils/config.js` | 读取 `companionMuted` 配置 |
| `../utils/fullscreen.js` | 检测全屏模式 |
| `../utils/theme.js` | `Theme` 类型定义 |
| `./companion.js` | 获取 `Companion` 对象 |
| `./sprites.js` | 渲染精灵 ASCII 艺术 |
| `./types.js` | `RARITY_COLORS` 等常量 |

### 配置依赖

```typescript
// 从 getGlobalConfig() 读取
interface GlobalConfig {
  companion?: StoredCompanion;    // 伙伴灵魂数据（名字、性格）
  companionMuted?: boolean;       // 是否静音（隐藏精灵）
}
```

### AppState 交互

```typescript
// 读取的状态
companionReaction?: string;       // 当前显示的反应文本
companionPetAt?: number;          // 上次宠物时间戳（ms）
footerSelection: FooterItem | null;  // 当前聚焦的 footer 项目

// 通过 setAppState 清除对话
setAppState(prev => ({
  ...prev,
  companionReaction: undefined
}));
```

## 风险、边界与改进建议

### 已知风险

1. **React Compiler 产物复杂性**
   - 文件经过 React Compiler 编译，包含大量 `_c`（cache）调用和临时变量
   - 手动修改困难，需要重新编译或理解编译器输出模式

2. **时间同步问题**
   - `petStartTick` 使用同步渲染期间的状态更新（非 useEffect）
   - 注释说明这是为了避免跳过第 0 帧，但模式较为特殊

3. **硬编码尺寸**
   - 精灵宽度、气泡宽度等常量硬编码，修改需要同步调整多处

### 边界情况

1. **终端宽度动态变化**
   - 从完整模式切换到简化模式时，布局会突然变化
   - 气泡可能因宽度不足被截断

2. **对话状态竞争**
   - 新对话可能覆盖正在显示的对话
   - `lastSpokeTick` 使用 ref 而非 state，可能在快速切换时不同步

3. **全屏/非全屏切换**
   - 气泡从浮动切换到内联时位置变化较大
   - `CompanionFloatingBubble` 和 `CompanionSprite` 各自管理 tick，可能不同步

### 改进建议

1. **代码结构**
   - 将 React Compiler 产物与源码分离，保留原始 TypeScript 源码
   - 提取硬编码尺寸为可配置的主题变量

2. **动画系统**
   - 考虑使用 requestAnimationFrame 替代固定 500ms tick，更流畅
   - 添加精灵状态机（idle/speaking/petted）使逻辑更清晰

3. **无障碍**
   - 为精灵添加屏幕阅读器支持（aria-label 描述当前状态）
   - 考虑高对比度模式下的颜色适配

4. **性能**
   - `companionReservedColumns` 在每次渲染时调用，可缓存结果
   - 考虑使用 `React.memo` 减少不必要的重渲染

5. **未实现功能**
   - `fireCompanionObserver` 在 REPL.tsx 中被调用但未定义，需要实现 observer 模块
   - 考虑添加更多交互命令（如 `/buddy feed`、`/buddy play`）
