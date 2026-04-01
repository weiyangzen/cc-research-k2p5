# index.ts 研究文档

## 场景与职责

`index.ts` 是 `/chrome` 命令的入口文件，遵循 Claude Code 的命令注册模式。它定义了命令的元数据（名称、描述、可用性、类型等），并负责懒加载实际命令实现。

### 核心职责
1. **命令注册**：向 Claude Code 命令系统注册 `/chrome` 命令
2. **元数据定义**：定义命令的名称、描述、可用性范围
3. **懒加载**：通过动态导入延迟加载 `chrome.tsx` 的实现
4. **会话类型过滤**：确保仅在交互式会话中可用

---

## 功能点目的

### 1. 命令元数据定义
```typescript
const command: Command = {
  name: 'chrome',
  description: 'Claude in Chrome (Beta) settings',
  availability: ['claude-ai'],
  isEnabled: () => !getIsNonInteractiveSession(),
  type: 'local-jsx',
  load: () => import('./chrome.js'),
}
```

#### 关键属性说明

| 属性 | 值 | 说明 |
|-----|---|------|
| `name` | `'chrome'` | 命令名称，用户输入 `/chrome` 触发 |
| `description` | `'Claude in Chrome (Beta) settings'` | 命令描述，显示在帮助和自动补全中 |
| `availability` | `['claude-ai']` | 仅对 claude.ai 订阅者可用 |
| `isEnabled` | `() => !getIsNonInteractiveSession()` | 仅在交互式会话中启用 |
| `type` | `'local-jsx'` | 命令类型，表示返回 React 组件 |
| `load` | `() => import('./chrome.js')` | 懒加载函数 |

### 2. 可用性控制
- **`availability: ['claude-ai']`**: 限制只有 claude.ai 的订阅者才能看到和使用此命令
- 这是 Claude Code 的授权模型的一部分，与 `isEnabled` 分离：
  - `availability`: 谁可以使用（静态授权要求）
  - `isEnabled`: 是否当前启用（动态状态检查）

### 3. 会话类型过滤
```typescript
isEnabled: () => !getIsNonInteractiveSession()
```
- 非交互式会话（如 SDK、CI）中禁用此命令
- 因为该命令需要 TUI 交互（React/Ink 组件）

---

## 具体技术实现

### 懒加载模式
```typescript
load: () => import('./chrome.js')
```

**工作原理**：
1. 命令系统使用 `type: 'local-jsx'` 识别这是一个本地 JSX 命令
2. 当用户输入 `/chrome` 时，命令系统调用 `load()` 函数
3. `load()` 动态导入 `./chrome.js`，返回包含 `call` 函数的模块
4. 命令系统调用 `module.call(onDone, context, args)` 执行命令

**优势**：
- 减少启动时间：只有在实际使用时才加载代码
- 降低内存占用：不活跃的命令不会占用内存

### 模块导出
```typescript
export default command
```

使用默认导出，符合 Claude Code 命令系统的约定。

---

## 关键代码路径与文件引用

### 当前文件
- **路径**: `src/commands/chrome/index.ts`
- **角色**: 命令入口/注册文件

### 依赖文件

#### 直接依赖
| 导入路径 | 用途 |
|---------|------|
| `../../bootstrap/state.js` | `getIsNonInteractiveSession` 函数 |
| `../../commands.js` | `Command` 类型定义 |

#### 懒加载目标
| 路径 | 说明 |
|-----|------|
| `./chrome.js` | 实际命令实现（编译后的 `chrome.tsx`）|

### 上游依赖（被调用方）
| 文件 | 调用方式 |
|-----|---------|
| `src/commands.ts` | `import chrome from './commands/chrome/index.js'` |

在 `commands.ts` 中的注册：
```typescript
import chrome from './commands/chrome/index.js'
// ...
const COMMANDS = memoize((): Command[] => [
  // ...
  chrome,
  // ...
])
```

---

## 依赖与外部交互

### 类型系统
依赖 `Command` 类型来自 `src/types/command.ts`（通过 `src/commands.ts` 重新导出）：

```typescript
export type LocalJSXCommand = {
  type: 'local-jsx'
  load: () => Promise<LocalJSXCommandModule>
}

type CommandBase = {
  availability?: CommandAvailability[]
  description: string
  isEnabled?: () => boolean
  name: string
  // ...
}

export type Command = CommandBase & (PromptCommand | LocalCommand | LocalJSXCommand)
```

### 命令类型对比

| 类型 | 用途 | 示例 |
|-----|------|------|
| `prompt` | 扩展为文本提示发送给模型 | `/commit`, `/review` |
| `local` | 执行本地操作，返回文本结果 | `/clear`, `/exit` |
| `local-jsx` | 渲染 Ink/React UI | `/chrome`, `/config`, `/theme` |

---

## 风险、边界与改进建议

### 已知风险

#### 1. 编译依赖
- **风险**: `load()` 函数导入的是 `./chrome.js`（编译后文件），而非 `./chrome.tsx`
- **潜在问题**: 如果编译流程出现问题，`chrome.js` 可能不存在或过期
- **缓解**: 构建系统确保编译顺序正确

#### 2. 硬编码字符串
- **风险**: 命令描述 `'Claude in Chrome (Beta) settings'` 是硬编码的英文文本
- **潜在问题**: 不支持国际化
- **缓解**: Claude Code 目前主要为英文界面

### 边界情况

#### 1. 非交互式会话
- 在 `--print` 模式、SDK 使用、CI 环境中，命令被禁用
- 用户会看到命令不存在或不可用的提示

#### 2. 授权边界
- 即使命令在代码中存在，非 claude.ai 订阅者也不会看到此命令
- 这是通过 `meetsAvailabilityRequirement()` 函数在 `commands.ts` 中过滤的

### 改进建议

#### 1. 添加别名支持
当前命令没有别名，可以考虑添加：
```typescript
const command: Command = {
  name: 'chrome',
  aliases: ['browser', 'cfc'],  // Claude for Chrome 缩写
  // ...
}
```

#### 2. 动态描述
描述可以基于环境动态生成：
```typescript
description: getIsNonInteractiveSession() 
  ? 'Claude in Chrome (Beta) settings [unavailable in non-interactive mode]'
  : 'Claude in Chrome (Beta) settings'
```

#### 3. 增强 isEnabled 检查
当前仅检查会话类型，可以添加更多检查：
```typescript
isEnabled: () => {
  if (getIsNonInteractiveSession()) return false;
  if (env.isWslEnvironment()) {
    // 在 WSL 中仍然显示命令，但内部显示警告
    return true;
  }
  return true;
}
```

#### 4. 类型安全增强
可以显式声明导入的模块类型：
```typescript
import type { LocalJSXCommandModule } from './chrome.js'

load: (): Promise<LocalJSXCommandModule> => import('./chrome.js'),
```

### 代码简洁性

当前实现非常简洁，符合 Claude Code 命令系统的标准模式。主要优点：
1. **单一职责**：只负责命令注册和元数据
2. **懒加载**：不加载未使用的代码
3. **类型安全**：使用 TypeScript 类型定义

### 与相关文件的对比

与其他命令入口文件对比（如 `src/commands/config/index.ts`）：
```typescript
// config/index.ts
const command: Command = {
  name: 'config',
  description: 'Configure Claude Code settings',
  availability: ['claude-ai'],
  isEnabled: () => !getIsNonInteractiveSession(),
  type: 'local-jsx',
  load: () => import('./config.js'),
}
```

`chrome/index.ts` 遵循完全相同的模式，这是 Claude Code 命令系统的标准设计。
