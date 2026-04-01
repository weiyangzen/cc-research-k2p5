# OffscreenFreeze.tsx 研究文档

## 场景与职责

`OffscreenFreeze.tsx` 是 Claude Code CLI 的性能优化组件，用于解决终端 UI 中滚动内容的渲染性能问题。该组件在以下场景中使用：

1. **消息列表渲染**：在 `Messages.tsx`、`MessageRow.tsx` 等消息组件中包裹动态内容
2. **终端输出**：在 `ShellProgressMessage.tsx` 中包裹可能频繁更新的输出
3. **Logo 动画**：在 `LogoV2.tsx` 和 `CondensedLogo.tsx` 中控制动画渲染
4. **队友视图**：在 `TeammateViewHeader.tsx` 中优化头部渲染

该组件的核心职责包括：
- 检测子元素是否在终端视口内可见
- 当内容滚动到视口外（scrollback）时冻结渲染
- 通过 React 元素引用缓存避免不必要的重渲染
- 在虚拟列表环境中禁用冻结行为

## 功能点目的

### 1. 性能优化
- **问题**：终端中滚动出去的内容（如带有 spinner、计时器的内容）如果继续更新，会导致 `log-update.ts` 触发完整的终端重置
- **解决方案**：当内容滚动到视口外时，返回缓存的 React 元素引用，React reconciler 会跳过该子树的重新渲染

### 2. 视口检测
- 使用 `useTerminalViewport` hook 检测元素是否在终端视口内
- 考虑滚动容器的 `scrollTop` 偏移量
- 处理虚拟列表环境的特殊情况

### 3. 智能冻结
- 仅在非虚拟列表环境中启用冻结（虚拟列表内部有独立的滚动管理）
- 内容重新进入视口时自动恢复实时更新
- 使用单槽缓存，简单高效

## 具体技术实现

### 关键数据结构

```typescript
// Props 定义
export type Props = {
  children: React.ReactNode;  // 需要冻结控制的子元素
};

// 内部实现
const inVirtualList = useContext(InVirtualListContext);  // 是否在虚拟列表中
const [ref, { isVisible }] = useTerminalViewport();      // 视口检测
const cached = useRef(children);                         // 单槽缓存
```

### 核心冻结逻辑

```typescript
export function OffscreenFreeze({ children }: Props): React.ReactNode {
  // React Compiler: 读取 cached.current 是冻结机制的核心
  // 如果 memoizing 这个组件会 defeat 目的，所以使用 'use no memo'
  'use no memo';

  const inVirtualList = useContext(InVirtualListContext);
  const [ref, { isVisible }] = useTerminalViewport();
  const cached = useRef(children);

  // 虚拟列表没有终端 scrollback —— ScrollBox 在视口内裁剪
  // 在那里冻结也会阻止点击展开，因为 useTerminalViewport 的可见性计算
  // 可能与 ScrollBox 的虚拟滚动位置不一致
  if (isVisible || inVirtualList) {
    cached.current = children;  // 更新缓存
  }

  // 当不可见时，返回缓存的元素引用
  // React reconciler 在元素引用相同时会 bail out，产生 zero diff
  return <Box ref={ref}>{cached.current}</Box>;
}
```

### 冻结机制详解

#### 1. 缓存更新时机
```typescript
if (isVisible || inVirtualList) {
  cached.current = children;
}
```
- **可见时**：更新缓存，确保缓存内容是最新的
- **虚拟列表中**：始终更新缓存，因为虚拟列表有自己的渲染优化
- **不可见时**：不更新缓存，保持上次可见时的内容

#### 2. React Reconciler 优化
- 当 `cached.current` 返回相同的 ReactElement 引用时
- React 的 reconciler 会认为没有变化，跳过该子树的重新渲染
- 结果是 `log-update.ts` 不会收到更新，避免终端重置

#### 3. 'use no memo' 指令
- 明确告诉 React Compiler 不要 memoize 这个组件
- 因为冻结机制依赖于在每次渲染时读取 `cached.current`
- Memoization 会阻止这种读取，破坏冻结功能

### useTerminalViewport Hook

该 hook 是冻结机制的基础，其实现位于 `src/ink/hooks/use-terminal-viewport.ts`：

```typescript
export function useTerminalViewport(): [
  ref: (element: DOMElement | null) => void,
  entry: ViewportEntry,
] {
  const terminalSize = useContext(TerminalSizeContext);
  const elementRef = useRef<DOMElement | null>(null);
  const entryRef = useRef<ViewportEntry>({ isVisible: true });

  useLayoutEffect(() => {
    const element = elementRef.current;
    if (!element?.yogaNode || !terminalSize) return;

    // 计算元素在终端中的绝对位置
    let absoluteTop = element.yogaNode.getComputedTop();
    let parent: DOMElement | undefined = element.parentNode;
    while (parent) {
      if (parent.yogaNode) {
        absoluteTop += parent.yogaNode.getComputedTop();
      }
      if (parent.scrollTop) absoluteTop -= parent.scrollTop;
      parent = parent.parentNode;
    }

    // 判断是否在视口内
    const bottom = absoluteTop + height;
    const visible = bottom > viewportY && absoluteTop < viewportBottom;
    
    if (visible !== entryRef.current.isVisible) {
      entryRef.current = { isVisible: visible };
    }
  });

  return [setElement, entryRef.current];
}
```

### InVirtualListContext

位于 `src/components/messageActions.tsx`：

```typescript
export const InVirtualListContext = React.createContext(false);
```

用于标识组件是否在虚拟列表环境中渲染，虚拟列表有自己的滚动管理机制。

## 关键代码路径与文件引用

### 组件入口
- **文件**: `src/components/OffscreenFreeze.tsx`
- **导出**: `OffscreenFreeze` 组件

### 调用方
```
src/components/OffscreenFreeze.tsx 的使用位置：
├── src/components/Messages.tsx              # 消息列表
├── src/components/MessageRow.tsx            # 消息行
├── src/components/Message.tsx               # 消息组件
├── src/components/shell/ShellProgressMessage.tsx  # Shell 进度消息
├── src/components/TeammateViewHeader.tsx    # 队友视图头部
├── src/components/LogoV2/CondensedLogo.tsx  # 紧凑 Logo
└── src/components/LogoV2/LogoV2.tsx         # 主 Logo
```

### 依赖文件
```
src/components/OffscreenFreeze.tsx
├── src/ink/hooks/use-terminal-viewport.ts   # 视口检测 hook
├── src/ink.js                               # Ink UI 组件
└── src/components/messageActions.tsx        # InVirtualListContext
```

## 依赖与外部交互

### React 依赖
- `useContext`: 读取 `InVirtualListContext`
- `useRef`: 缓存 React 元素
- `'use no memo'`: 禁用 React Compiler 的 memoization

### Ink 依赖
- `Box`: 容器组件，接收 ref 用于位置计算
- Yoga layout: 用于计算元素在终端中的位置

### 上下文依赖
- `InVirtualListContext`: 判断是否在虚拟列表中
- `TerminalSizeContext` (在 useTerminalViewport 中): 获取终端尺寸

## 风险、边界与改进建议

### 风险点

1. **'use no memo' 依赖**
   - 使用了 React Compiler 的实验性功能
   - 如果 Compiler 行为变化，冻结机制可能失效
   - 需要持续跟踪 React Compiler 的发展

2. **视口检测精度**
   - `useTerminalViewport` 使用 Yoga 布局计算位置
   - 如果布局计算有延迟或不准确，可能导致过早/过晚冻结
   - 注释提到 "useTerminalViewport's visibility calc can disagree with the ScrollBox's virtual scroll position"

3. **单槽缓存限制**
   - 只缓存最后一次可见的内容
   - 如果内容在不可见期间发生重要变化，重新可见时会有短暂的内容跳跃

4. **虚拟列表检测**
   - 依赖 `InVirtualListContext` 的值
   - 如果上下文提供者有 bug，可能导致错误的冻结行为

### 边界情况

1. **内容刚好在边界**
   - 当内容部分可见时，视口检测需要精确处理
   - `useTerminalViewport` 考虑了 `cursorRestoreScroll` 偏移

2. **快速滚动**
   - 快速滚动时，冻结/解冻的切换可能频繁发生
   - 但由于使用 ref 而非 state，不会触发额外的 React 渲染

3. **嵌套使用**
   - 组件可以嵌套使用，但内层的冻结可能被外层覆盖
   - 需要确保在正确的层级使用

4. **空子元素**
   - 如果 `children` 为 null 或 undefined，缓存和渲染都能正常处理

### 改进建议

1. **添加调试模式**
   ```typescript
   // 在开发模式下显示冻结状态边框
   {process.env.NODE_ENV === 'development' && !isVisible && (
     <Box borderStyle="single" borderColor="red">frozen</Box>
   )}
   ```

2. **优化缓存策略**
   - 考虑添加时间戳，避免长时间缓存过旧内容
   - 或者在缓存超过一定大小时清空

3. **增强类型安全**
   ```typescript
   // 使用更严格的 children 类型
   export type Props = {
     children: React.ReactElement;  // 而非 ReactNode
   };
   ```

4. **文档和注释**
   - 组件的 JSDoc 注释已经很详细
   - 可以考虑添加使用示例

5. **性能监控**
   - 添加可选的分析事件，跟踪冻结触发的频率
   - 帮助识别哪些组件从冻结中受益最多

6. **单元测试**
   - 测试冻结/解冻的触发条件
   - 测试虚拟列表环境下的行为
   - 测试缓存机制的正确性

7. **考虑替代方案**
   - 当前方案依赖于 React 内部行为（reconciler bail out）
   - 如果 React 行为变化，可能需要改用 `React.memo` 或 `useMemo` 实现类似效果
