# Research: src/utils/autoRunIssue.tsx

## 场景与职责

`src/utils/autoRunIssue.tsx` 是 Claude Code 中用于**自动触发反馈收集命令（`/issue` 或 `/good-claude`）**的 UI 与逻辑模块。当用户在反馈调查中给出特定评价（好/坏）时，系统可自动弹出通知并执行对应的反馈命令。该模块包含：

1. **React 组件 `AutoRunIssueNotification`**：在终端 UI 中显示一个不可交互的通知条，告知用户即将自动运行反馈捕获，并允许按 `Esc` 取消。
2. **决策函数 `shouldAutoRunIssue`**：判断是否应自动执行（当前实现对所有情况返回 `false`，即功能已关闭）。
3. **命令映射 `getAutoRunCommand`**：根据原因返回 `/issue` 或 `/good-claude`（后者仅在 ant 构建中存在）。
4. **文案函数 `getAutoRunIssueReasonText`**：将机器原因转换为人类可读文本。

## 功能点目的

### 1. `AutoRunIssueNotification` 组件
一个基于 `ink`（React for terminals）的轻量通知组件：
- **自动执行**：通过 `useEffect` 在组件挂载时立即调用 `onRun()`，并使用 `hasRunRef` 保证仅执行一次。
- **取消机制**：通过 `useKeybinding('confirm:no', onCancel)` 绑定 `Esc` 键，用户可随时取消。
- **UI 结构**：
  - 第一行：粗体显示 `"Running feedback capture..."`
  - 第二行：暗淡色显示 `"Press Esc anytime"`（带 `KeyboardShortcutHint`）
  - 第三行：显示触发原因（`reason` prop）

### 2. `shouldAutoRunIssue(reason: AutoRunIssueReason): boolean`
决定是否自动运行反馈命令。
- 当前代码中 `"external" !== 'ant'` 恒为 `true`，因此无论 `reason` 为何值，函数始终返回 `false`。
- 这意味着该功能在 **external（公开发布）版本中已完全禁用**。
- 保留的 `switch` 结构暗示在 ant 内部构建中可能曾经或计划针对 `feedback_survey_bad` / `feedback_survey_good` 做差异化开关。

### 3. `getAutoRunCommand(reason: AutoRunIssueReason): string`
返回应自动执行的命令：
- 若构建为 ant 且原因为 `feedback_survey_good` → 返回 `/good-claude`
- 其他情况 → 返回 `/issue`

同样受 `"external" === 'ant'` 的编译时条件控制，外部版本永远走 `/issue` 分支。

### 4. `getAutoRunIssueReasonText(reason: AutoRunIssueReason): string`
将枚举值映射为用户可读的说明文本：
- `feedback_survey_bad` → `"You responded \"Bad\" to the feedback survey"`
- `feedback_survey_good` → `"You responded \"Good\" to the feedback survey"`

## 具体技术实现

### React Compiler 优化后的代码结构
源文件已被 React Compiler（`react/compiler-runtime`）转换，使用 `_c(8)` 创建 8 个 memo slot：
- `$[0]`：`useKeybinding` 的 options 对象（常量缓存）。
- `$[1-3]`：`useEffect` 的 callback 和 deps（依赖 `onRun`）。
- `$[4-5]`：两个静态 JSX 子树的常量缓存（标题行和 Esc 提示行）。
- `$[6-7]`：包含 `reason` 的动态 JSX 容器。

这种编译后代码虽然对人类阅读不友好，但保证了组件在频繁重渲染时的性能。

### 关键渲染逻辑
```tsx
<Box flexDirection="column" marginTop={1}>
  <Box><Text bold>Running feedback capture...</Text></Box>
  <Box><Text dimColor>Press <KeyboardShortcutHint shortcut="Esc" action="cancel" /> anytime</Text></Box>
  <Box><Text dimColor>Reason: {reason}</Text></Box>
</Box>
```

### 类型定义
```ts
export type AutoRunIssueReason = 'feedback_survey_bad' | 'feedback_survey_good'
```

## 关键代码路径与文件引用

| 功能 | 代码位置 | 依赖 |
|------|---------|------|
| 通知组件 | `AutoRunIssueNotification` L17-76 | `react`, `react/compiler-runtime`, `src/ink.js` (`Box`, `Text`), `src/components/design-system/KeyboardShortcutHint.js`, `src/keybindings/useKeybinding.js` |
| 自动运行判断 | `shouldAutoRunIssue` L82-95 | 无外部依赖 |
| 命令映射 | `getAutoRunCommand` L101-107 | 无外部依赖 |
| 原因文案 | `getAutoRunIssueReasonText` L112-121 | 无外部依赖 |

### 调用方
- `src/screens/REPL.tsx`：
  - 在 REPL 主屏幕的渲染逻辑中，根据某些状态条件（如反馈调查结果）决定是否渲染 `<AutoRunIssueNotification />`。
  - 通过 `shouldAutoRunIssue()` 做前置判断（虽然当前永远为 false，但代码路径保留）。
  - 若渲染，传入 `onRun`（执行 `/issue` 或 `/good-claude`）、`onCancel`（关闭通知）、`reason`（显示文本）。

### 相关命令实现
- `src/commands/issue/`：实现 `/issue` 命令，用于收集用户负面反馈。
- `src/commands/good-claude/`：实现 `/good-claude` 命令，用于收集正面反馈（ant 构建专属）。

## 依赖与外部交互

### 上游依赖
- **`react` / `react/compiler-runtime`**：组件已被 React Compiler 转换，依赖编译器运行时进行 memoization。
- **`src/ink.js`**：提供终端 UI 原语 `Box` 和 `Text`。
- **`src/components/design-system/KeyboardShortcutHint.js`**：渲染带样式的键盘快捷键提示。
- **`src/keybindings/useKeybinding.js`**：绑定全局/上下文键盘事件。

### 下游调用方
- **`src/screens/REPL.tsx`**：REPL 主屏幕，负责在合适的时机挂载/卸载通知组件。

## 风险、边界与改进建议

### 风险与边界
1. **功能已死代码化（Dead Code）**：`shouldAutoRunIssue` 在所有路径上返回 `false`，导致 `AutoRunIssueNotification` 组件在 external 版本中永远不会被渲染。这部分代码增加了维护负担，且 React Compiler 转换后的代码可读性较差，未来修改成本高。
2. **硬编码的构建类型判断**：`"external" !== 'ant'` 和 `"external" === 'ant'` 是字符串字面量的编译时比较，在 external 构建中会被打包工具（如 Bun）常量折叠为 `true`/`false`。这种写法虽然能实现构建差异，但不够显式，容易让新开发者困惑。
3. **`useEffect` 的竞态风险**：`useEffect` 在挂载时立即执行 `onRun()`，若组件在 `onRun` 触发前就被快速卸载（例如用户极快地按了 Esc），`hasRunRef` 会阻止执行，但 `onCancel` 和 `onRun` 的时序取决于 React 的调度，理论上存在极短窗口的竞态。
4. **缺少无障碍与超时机制**：通知仅通过视觉文本和键盘快捷键交互，没有语音/屏幕阅读器提示，也没有自动超时消失的逻辑。用户必须主动按 Esc 或等待命令执行完毕。
5. **Source map 污染**：文件末尾包含一个巨大的 Base64 inline source map（`//# sourceMappingURL=data:application/json...`），这是 React Compiler 的输出产物。虽然不影响运行时，但增加了文件体积和阅读噪音。

### 改进建议
- **清理或显式标记死代码**：如果该功能在可预见的未来都不会在 external 版本中启用，建议：
  - 方案 A：直接移除 `AutoRunIssueNotification` 和 `shouldAutoRunIssue` 的引用，保留命令实现即可。
  - 方案 B：使用更清晰的编译时宏（如 `import.meta.env.ANT_BUILD` 或 `process.env.USER_TYPE === 'ant'`）替代字符串字面量比较，并添加注释说明功能开关状态。
- **增加命令执行前的倒计时缓冲**：在自动执行前增加 3 秒倒计时（如 `"Running /issue in 3s... Press Esc to cancel"`），给用户更多反应时间，减少误触发。
- **分离编译产物与源码**：React Compiler 的 inline source map 应在构建流程中剥离到独立 `.map` 文件，或仅在开发构建中保留，减小生产包体积。
- **统一反馈入口**：`/issue` 和 `/good-claude` 是两个独立的命令，未来可考虑合并为统一的 `/feedback <sentiment>`，简化命令体系和本模块的映射逻辑。
