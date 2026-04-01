# AssistantRedactedThinkingMessage.tsx 研究文档

## 场景与职责

`AssistantRedactedThinkingMessage` 是 Claude Code 中用于渲染**脱敏思考（Redacted Thinking）**消息的极简组件。当 Claude 的思考内容被标记为敏感或需要脱敏处理时，API 会返回 `redacted_thinking` 类型的内容块，该组件负责以简洁的方式向用户示意思考过程正在进行或已完成，但不展示具体思考内容。

该组件的核心职责：
1. 提供思考过程的视觉反馈（✻ Thinking…）
2. 保持界面简洁，不暴露敏感思考内容
3. 支持可选的边距控制，适应不同消息布局

## 功能点目的

### 1. 脱敏思考指示
当 Claude 的思考被脱敏时，用户仍然需要知道 Claude 正在进行思考过程。组件显示：
- 视觉符号：`✻`（Teardrop Asterisk，来自 constants/figures.ts）
- 文本标签："Thinking…"
- 样式：暗淡颜色（`dimColor`）+ 斜体（`italic`）

### 2. 布局适配
通过 `addMargin` 属性控制顶部边距：
- `true`: 添加 1 行顶部边距（`marginTop={1}`）
- `false`（默认）: 无边距（`marginTop={0}`）

## 具体技术实现

### 关键数据结构

```typescript
// 组件 Props
type Props = {
  addMargin: boolean;  // 是否添加顶部边距
}
```

### 渲染逻辑

```typescript
export function AssistantRedactedThinkingMessage({
  addMargin = false,
}: Props): React.ReactNode {
  return (
    <Box marginTop={addMargin ? 1 : 0}>
      <Text dimColor italic>
        ✻ Thinking…
      </Text>
    </Box>
  )
}
```

### React Compiler 优化

组件经过 React Compiler 编译，使用 `_c(3)` 创建 3 个缓存槽位：
- `$[0]`: 缓存 `Text` 组件（静态内容，永不改变）
- `$[1]`: 缓存 `addMargin` 计算后的边距值
- `$[2]`: 缓存最终的 `Box` 组件

编译后的代码通过 `Symbol.for("react.memo_cache_sentinel")` 检测未初始化状态，实现零成本重渲染。

## 关键代码路径与文件引用

### 直接依赖

| 文件 | 用途 |
|------|------|
| `src/ink.js` | `Box`, `Text` 等 Ink 渲染组件 |
| `src/constants/figures.ts` | `TEARDROP_ASTERISK` (✻) 符号定义 |

### 相关组件对比

| 组件 | 用途 | 复杂度 |
|------|------|--------|
| `AssistantRedactedThinkingMessage` | 脱敏思考指示 | 极简 |
| `AssistantThinkingMessage` | 完整思考内容展示 | 中等 |
| `AdvisorMessage` | Advisor 审查结果 | 复杂 |

## 依赖与外部交互

### 外部输入
- `addMargin`: 布尔值，控制顶部边距

### 输出渲染
- 返回 Ink `Box` 包裹的 `Text` 组件
- 样式属性：
  - `dimColor={true}`: 使用暗淡颜色（通常为灰色）
  - `italic={true}`: 斜体显示

## 风险、边界与改进建议

### 已知风险

1. **符号兼容性**
   - `✻`（Teardrop Asterisk, U+273B）在某些终端字体中可能显示为方框或替代符号
   - 项目通过 `constants/figures.ts` 集中管理特殊字符，但终端兼容性仍需考虑

2. **国际化缺失**
   - "Thinking…" 文本硬编码为英文
   - 如需多语言支持，需要引入国际化框架

### 边界情况

1. **快速连续渲染**: 由于组件极简，即使频繁重渲染也几乎无性能影响
2. **终端宽度**: 文本固定为 "✻ Thinking…"（约 12 字符），在极窄终端中仍可显示

### 改进建议

1. **可配置符号**: 考虑允许通过 props 传入自定义思考指示符号
2. **动画支持**: 可考虑添加简单的闪烁动画增强视觉反馈（需评估与 Ink 的兼容性）
3. **无障碍性**: 添加 `aria-label` 或等效机制，确保屏幕阅读器用户了解思考状态
4. **类型优化**: Props 类型可扩展为接受 `React.HTMLAttributes` 以便传递额外样式

### 代码健康度评估

| 维度 | 评分 | 说明 |
|------|------|------|
| 简洁性 | ⭐⭐⭐⭐⭐ | 极简实现，职责单一 |
| 可维护性 | ⭐⭐⭐⭐⭐ | 无复杂逻辑，易于理解 |
| 可测试性 | ⭐⭐⭐⭐⭐ | 纯展示组件，易于快照测试 |
| 可扩展性 | ⭐⭐⭐ | 功能固定，扩展点有限 |
