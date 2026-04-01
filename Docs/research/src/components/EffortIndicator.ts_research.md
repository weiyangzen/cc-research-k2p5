# EffortIndicator.ts 研究文档

## 场景与职责

`EffortIndicator.ts` 是 Claude Code CLI 中用于处理 effort 级别显示的工具模块。它提供了将 effort 级别转换为可视化符号的功能，以及构建 effort 变更通知文本的工具函数。

### 核心职责
1. **符号映射**：将 effort 级别（low/medium/high/max）映射为对应的 Unicode 符号
2. **通知文本构建**：生成 effort 变更时的通知文本，如 "◐ medium · /effort"
3. **模型兼容性检查**：确保只在支持 effort 的模型上显示相关 UI

## 功能点目的

### 1. Effort 符号系统
使用 Unicode 几何符号直观表示 effort 级别：
- **Low (○)**：空心圆，表示低 effort
- **Medium (◐)**：左半填充圆，表示中等 effort
- **High (●)**：实心圆，表示高 effort
- **Max (◉)**：靶心符号，表示最大 effort（仅 Opus 4.6 支持）

### 2. 通知文本生成
当用户通过 `/effort` 命令更改 effort 级别时，生成友好的通知文本，帮助用户确认当前设置。

## 具体技术实现

### 关键数据结构

```typescript
// 来自 constants/figures.js
const EFFORT_LOW = '○'      // \u25cb
const EFFORT_MEDIUM = '◐'   // \u25d0
const EFFORT_HIGH = '●'     // \u25cf
const EFFORT_MAX = '◉'      // \u25c9
```

### 核心函数实现

#### effortLevelToSymbol
```typescript
export function effortLevelToSymbol(level: EffortLevel): string {
  switch (level) {
    case 'low':
      return EFFORT_LOW
    case 'medium':
      return EFFORT_MEDIUM
    case 'high':
      return EFFORT_HIGH
    case 'max':
      return EFFORT_MAX
    default:
      // 防御性处理：如果未知值从远程配置传入，渲染 high 符号
      return EFFORT_HIGH
  }
}
```

#### getEffortNotificationText
```typescript
export function getEffortNotificationText(
  effortValue: EffortValue | undefined,
  model: string,
): string | undefined {
  if (!modelSupportsEffort(model)) return undefined
  const level = getDisplayedEffortLevel(model, effortValue)
  return `${effortLevelToSymbol(level)} ${level} · /effort`
}
```

## 关键代码路径与文件引用

### 内部依赖
- `src/constants/figures.js`：符号常量定义
  - `EFFORT_LOW`
  - `EFFORT_MEDIUM`
  - `EFFORT_HIGH`
  - `EFFORT_MAX`

### 类型定义依赖
- `src/utils/effort.ts`：EffortLevel 和 EffortValue 类型定义
  - `type EffortLevel = 'low' | 'medium' | 'high' | 'max'`
  - `type EffortValue = EffortLevel | number`
  - `getDisplayedEffortLevel`：获取实际显示的 effort 级别
  - `modelSupportsEffort`：检查模型是否支持 effort

### 调用方
- `src/components/EffortCallout.tsx`：在 effort 提示对话框中使用
- 其他需要显示 effort 符号的组件

## 依赖与外部交互

### Effort 系统交互
该模块是 effort 系统的展示层，与以下功能紧密配合：
1. **模型能力检测**：通过 `modelSupportsEffort` 确保只在支持的模型上显示
2. **级别解析**：通过 `getDisplayedEffortLevel` 获取最终显示的级别（考虑环境变量、用户设置等）

### 符号系统
所有符号定义集中在 `src/constants/figures.js`，便于统一管理和主题适配。

## 风险、边界与改进建议

### 潜在风险

1. **Unicode 兼容性**：某些终端可能不支持这些 Unicode 符号，显示为方框或问号
2. **远程配置风险**：注释中提到 level 可能来自远程配置（GrowthBook），防御性处理已存在但需保持警惕

### 边界情况

1. **未知 effort 级别**：当传入未知的 effort 级别时，默认返回 high 符号
2. **不支持 effort 的模型**：返回 undefined，调用方需要处理这种情况

### 改进建议

1. **终端兼容性检测**：可以添加终端 Unicode 支持检测，在不支持时回退到 ASCII 字符
2. **主题适配**：当前符号颜色由调用方控制，可以考虑将颜色映射也纳入此模块
3. **测试覆盖**：建议增加单元测试，特别是防御性分支的测试
4. **文档完善**：可以添加 JSDoc 注释说明每个符号的视觉含义

### 代码质量

1. **简洁性**：模块非常简洁，职责单一，符合工具函数的设计原则
2. **防御性编程**：对未知值的防御性处理体现了良好的工程实践
3. **类型安全**：完整的 TypeScript 类型定义，无显式 any
