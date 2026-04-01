# Research: src/commands/diff/diff.tsx

## 场景与职责

`diff.tsx` 是 Claude Code 中 `/diff` 命令的实现入口文件。该命令属于 `local-jsx` 类型的命令，用于在终端用户界面(TUI)中显示代码差异视图。它允许用户查看两类差异：

1. **当前工作区的未提交变更** (git diff HEAD) - 显示工作目录相对于 HEAD 的修改
2. **每轮对话的变更** (per-turn diffs) - 显示每个用户-助手对话轮次中产生的文件修改

该命令通过懒加载方式加载 `DiffDialog` 组件，只有在用户实际调用 `/diff` 时才加载相关依赖，优化启动性能。

## 功能点目的

### 核心功能
- **差异展示**: 提供一个交互式界面展示代码差异，支持文件列表视图和详细差异视图
- **双源数据**: 同时支持查看 Git 工作区状态和对话历史中的文件变更
- **懒加载**: 使用动态导入 `import()` 延迟加载 `DiffDialog` 组件，减少初始加载时间

### 交互设计
- 用户输入 `/diff` 触发命令
- 显示可导航的文件列表
- 支持查看单个文件的详细 diff
- 可在"当前工作区变更"和"各轮对话变更"之间切换

## 具体技术实现

### 关键流程

```
用户输入 /diff
    ↓
命令系统解析并调用 call 函数
    ↓
动态导入 DiffDialog 组件
    ↓
渲染 React 组件到 Ink TUI
    ↓
用户交互 (键盘导航)
    ↓
onDone 回调关闭对话框
```

### 数据结构

#### LocalJSXCommandCall 类型定义
```typescript
export type LocalJSXCommandCall = (
  onDone: LocalJSXCommandOnDone,
  context: ToolUseContext & LocalJSXCommandContext,
  args: string,
) => Promise<React.ReactNode>
```

#### 函数签名
```typescript
export const call: LocalJSXCommandCall = async (onDone, context) => {
  const { DiffDialog } = await import('../../components/diff/DiffDialog.js')
  return <DiffDialog messages={context.messages} onDone={onDone} />
}
```

### 关键参数

| 参数 | 类型 | 说明 |
|------|------|------|
| `onDone` | `LocalJSXCommandOnDone` | 命令完成回调，用于关闭对话框并返回结果 |
| `context` | `LocalJSXCommandContext` | 包含 messages、options、各种回调函数等上下文 |
| `context.messages` | `Message[]` | 对话历史消息，用于提取每轮的文件变更 |

### 依赖导入

```typescript
import * as React from 'react'
import type { LocalJSXCommandCall } from '../../types/command.js'
```

## 关键代码路径与文件引用

### 当前文件
- `/home/sansha/Github/claude-code-instructkr/src/commands/diff/diff.tsx` - 命令入口实现

### 直接依赖
- `/home/sansha/Github/claude-code-instructkr/src/components/diff/DiffDialog.tsx` - 差异对话框主组件
  - 实现文件列表和详细视图的渲染
  - 处理键盘导航和状态管理
  - 使用 `useDiffData()` 获取 Git 差异数据
  - 使用 `useTurnDiffs()` 提取对话轮次的文件变更

### 类型定义
- `/home/sansha/Github/claude-code-instructkr/src/types/command.ts` - 命令类型定义
  - `LocalJSXCommandCall` - JSX 命令调用签名
  - `LocalJSXCommandOnDone` - 完成回调类型
  - `LocalJSXCommandContext` - 命令上下文类型

### 命令注册
- `/home/sansha/Github/claude-code-instructkr/src/commands/diff/index.ts` - 命令配置导出
- `/home/sansha/Github/claude-code-instructkr/src/commands.ts` - 全局命令注册表（第19行导入，第274行加入命令列表）

### 相关组件
- `/home/sansha/Github/claude-code-instructkr/src/components/diff/DiffFileList.tsx` - 文件列表组件
- `/home/sansha/Github/claude-code-instructkr/src/components/diff/DiffDetailView.tsx` - 差异详情组件
- `/home/sansha/Github/claude-code-instructkr/src/hooks/useDiffData.ts` - Git 差异数据 Hook
- `/home/sansha/Github/claude-code-instructkr/src/hooks/useTurnDiffs.ts` - 对话轮次差异 Hook

### 快捷键绑定
- `/home/sansha/Github/claude-code-instructkr/src/keybindings/defaultBindings.ts` (第296-308行)
  - `escape`: `diff:dismiss`
  - `left`: `diff:previousSource`
  - `right`: `diff:nextSource`
  - `up`: `diff:previousFile`
  - `down`: `diff:nextFile`
  - `enter`: `diff:viewDetails`

## 依赖与外部交互

### 运行时依赖
- `react` - React 库，用于 JSX 渲染
- `ink` - React 渲染到终端的库（通过 DiffDialog 间接使用）

### 内部模块依赖
| 模块 | 用途 |
|------|------|
| `../../types/command.js` | 类型定义 |
| `../../components/diff/DiffDialog.js` | 主 UI 组件 |

### Git 相关依赖（通过 DiffDialog 间接）
- `../../utils/gitDiff.js` - Git 差异获取和解析
  - `fetchGitDiff()` - 获取 Git 差异统计
  - `fetchGitDiffHunks()` - 获取差异 hunk 数据

### 数据流
```
Git 工作区 → gitDiff.ts → useDiffData() → DiffDialog → diff.tsx
对话历史 → useTurnDiffs() → DiffDialog → diff.tsx
```

## 风险、边界与改进建议

### 风险点

1. **懒加载失败**: 动态导入 `DiffDialog` 可能因文件缺失或构建问题失败
   - 缓解: 确保构建流程正确，有错误边界处理

2. **Git 命令超时**: 在大型仓库中，Git 命令可能超时（5秒限制）
   - 见 `gitDiff.ts` 中的 `GIT_TIMEOUT_MS = 5000`

3. **内存占用**: 大型 diff 文件（>1MB）会被跳过，但多个中等文件仍可能占用大量内存
   - 见 `MAX_DIFF_SIZE_BYTES = 1_000_000`

### 边界情况

1. **非 Git 仓库**: `useDiffData` 会返回空数据，界面显示 "Working tree is clean"
2. **合并/变基状态**: 在 merge/rebase/cherry-pick 期间禁用 diff 计算
3. **文件数量过多**: 超过 50 个文件时只显示前 50 个
4. **无变更**: 工作区干净时显示空状态提示

### 改进建议

1. **错误处理增强**: 当前实现没有显式的错误边界，建议添加 try-catch 处理导入失败
   ```typescript
   try {
     const { DiffDialog } = await import('../../components/diff/DiffDialog.js')
     return <DiffDialog messages={context.messages} onDone={onDone} />
   } catch (error) {
     onDone(`Failed to load diff dialog: ${error}`, { display: 'system' })
   }
   ```

2. **支持命令参数**: 当前 `args` 参数被忽略，可考虑支持：
   - `/diff <filename>` - 直接查看特定文件
   - `/diff --staged` - 查看暂存区变更

3. **性能优化**: 对于超大型仓库，考虑：
   - 分页加载文件列表
   - 虚拟滚动显示大文件
   - 后台预加载差异数据

4. **可访问性**: 添加屏幕阅读器支持，为差异视图提供语义化标记

### 测试建议

- 单元测试：验证懒加载行为
- 集成测试：验证与 Git 的交互
- E2E 测试：验证键盘导航和视图切换
