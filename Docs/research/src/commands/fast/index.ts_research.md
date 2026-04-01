# index.ts 研究文档

## 文件基本信息
- **路径**: `src/commands/fast/index.ts`
- **大小**: 约 693 bytes
- **类型**: TypeScript 模块
- **职责**: Fast 命令的声明和配置

---

## 1. 场景与职责

### 1.1 业务场景
本文件是 Claude Code 命令系统的**命令定义文件**，负责声明 `/fast` 命令的元数据和加载方式。它是命令注册系统的入口点，将 Fast Mode 功能暴露给用户。

### 1.2 核心职责
1. **命令元数据声明**: 定义命令名称、描述、可用性等属性
2. **懒加载配置**: 指定命令实现文件的动态导入路径
3. **功能开关**: 通过 `isEnabled` 和 `isHidden` 控制命令的可见性
4. **权限控制**: 通过 `availability` 限制命令的使用范围

---

## 2. 功能点目的

### 2.1 命令配置对象

```typescript
const fast = {
  type: 'local-jsx',           // 命令类型: 本地 JSX 组件
  name: 'fast',                // 命令名称: /fast
  description: 'Toggle fast mode (Opus 4.6 only)',  // 帮助文本
  availability: ['claude-ai', 'console'],  // 可用性限制
  isEnabled: () => isFastModeEnabled(),    // 动态启用检查
  isHidden: () => !isFastModeEnabled(),    // 动态隐藏检查
  argumentHint: '[on|off]',    // 参数提示
  immediate: () => shouldInferenceConfigCommandBeImmediate(),  // 即时执行
  load: () => import('./fast.js'),  // 懒加载实现
} satisfies Command
```

### 2.2 配置项详解

| 属性 | 类型 | 说明 |
|-----|------|------|
| `type` | `'local-jsx'` | 命令类型为本地 JSX 组件，会渲染 TUI 界面 |
| `name` | `string` | 命令名称，用户输入 `/fast` 触发 |
| `description` | `string` (getter) | 动态描述，显示模型名称 (Opus 4.6) |
| `availability` | `CommandAvailability[]` | 限制命令仅对 1P 用户可用 |
| `isEnabled` | `() => boolean` | 功能开关检查 |
| `isHidden` | `boolean` (getter) | 是否从帮助/补全中隐藏 |
| `argumentHint` | `string` | 参数提示文本 `[on\|off]` |
| `immediate` | `boolean` (getter) | 是否在查询运行时立即执行 |
| `load` | `() => Promise` | 懒加载命令实现 |

---

## 3. 具体技术实现

### 3.1 动态描述

```typescript
get description() {
  return `Toggle fast mode (${FAST_MODE_MODEL_DISPLAY} only)`
  // 结果: "Toggle fast mode (Opus 4.6 only)"
}
```

使用 getter 确保描述始终反映当前的模型显示名称。

### 3.2 功能开关

```typescript
isEnabled: () => isFastModeEnabled()
```

检查 `CLAUDE_CODE_DISABLE_FAST_MODE` 环境变量:
- 如果设置 → 返回 `false`，命令不可用
- 如果未设置 → 返回 `true`，命令可用

### 3.3 可见性控制

```typescript
get isHidden() {
  return !isFastModeEnabled()
}
```

当 Fast Mode 被禁用时:
- 命令从帮助文档中隐藏
- 命令从自动补全中隐藏
- 但用户仍可通过 `/fast` 调用（会返回 null）

### 3.4 即时执行

```typescript
get immediate() {
  return shouldInferenceConfigCommandBeImmediate()
}
```

控制命令执行时机:
- `true`: 在查询运行时立即执行（无需等待当前回合结束）
- `false`: 排队等待当前回合结束后执行

判断逻辑:
- 内部用户 (`USER_TYPE=ant`): 始终即时
- 外部用户: 依赖 GrowthBook 功能开关 `tengu_immediate_model_command`

### 3.5 懒加载

```typescript
load: () => import('./fast.js')
```

命令实现采用动态导入:
- 减少初始启动时间
- 仅在用户首次调用时加载
- 返回包含 `call` 函数的模块

---

## 4. 关键代码路径与文件引用

### 4.1 直接依赖

```typescript
import type { Command } from '../../commands.js'
import {
  FAST_MODE_MODEL_DISPLAY,
  isFastModeEnabled,
} from '../../utils/fastMode.js'
import { shouldInferenceConfigCommandBeImmediate } from '../../utils/immediateCommand.js'
```

### 4.2 依赖文件详解

#### commands.js
- 提供 `Command` 类型定义
- 命令注册中心 (`src/commands.ts`)
- 包含命令类型: `prompt`, `local`, `local-jsx`

#### utils/fastMode.ts
```typescript
FAST_MODE_MODEL_DISPLAY = 'Opus 4.6'  // 模型显示名称
isFastModeEnabled(): boolean          // 检查功能是否启用
```

#### utils/immediateCommand.ts
```typescript
shouldInferenceConfigCommandBeImmediate(): boolean
// 用于 /model, /fast, /effort 等推理配置命令
```

---

## 5. 依赖与外部交互

### 5.1 命令注册流程

```
src/commands.ts
    ↓
import fast from './commands/fast/index.js'
    ↓
const COMMANDS = memoize((): Command[] => [
    // ...
    fast,
    // ...
])
    ↓
export async function getCommands(cwd: string): Promise<Command[]>
    ↓
过滤: meetsAvailabilityRequirement(cmd) && isCommandEnabled(cmd)
    ↓
用户输入 /fast
    ↓
调用 cmd.load() → import('./fast.js')
    ↓
执行 module.call(onDone, context, args)
```

### 5.2 可用性检查

```typescript
// src/commands.ts
export function meetsAvailabilityRequirement(cmd: Command): boolean {
  if (!cmd.availability) return true
  for (const a of cmd.availability) {
    switch (a) {
      case 'claude-ai':
        if (isClaudeAISubscriber()) return true
        break
      case 'console':
        // 直接 API Key 用户，非 3P，非自定义 base URL
        if (!isClaudeAISubscriber() && !isUsing3PServices() && isFirstPartyAnthropicBaseUrl())
          return true
        break
    }
  }
  return false
}
```

**结果**: Fast 命令仅对以下用户可用:
- Claude.ai OAuth 订阅用户 (Pro/Max/Team/Enterprise)
- 直接使用 Anthropic API Key 的用户 (api.anthropic.com)

**排除**:
- Bedrock/Vertex/Foundry 用户
- 使用自定义 base URL 的网关用户

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 循环依赖
- **问题**: 如果 `commands.js` 和 `fastMode.js` 相互依赖可能导致循环
- **当前状态**: 未发现循环依赖问题

#### 风险 2: 懒加载失败
- **问题**: `load()` 动态导入可能失败
- **缓解**: 命令系统有错误处理机制

### 6.2 边界情况

| 场景 | 行为 |
|-----|------|
| `CLAUDE_CODE_DISABLE_FAST_MODE=1` | `isEnabled=false`, `isHidden=true`，命令不可用且隐藏 |
| 非 1P 用户 | `meetsAvailabilityRequirement=false`，命令不可见 |
| 动态导入失败 | 命令系统捕获错误，显示友好提示 |
| 同时满足多个 availability | 任一匹配即显示 |

### 6.3 改进建议

#### 建议 1: 增加别名支持
```typescript
const fast = {
  // ...
  aliases: ['speed', 'penguin'],  // 增加快捷别名
}
```

#### 建议 2: 版本标记
```typescript
const fast = {
  // ...
  version: '1.0.0',  // 用于未来迁移
}
```

#### 建议 3: 更细粒度的权限控制
```typescript
const fast = {
  // ...
  availability: ['claude-ai', 'console'],
  // 可考虑增加 plan tier 限制
}
```

### 6.4 代码质量观察

#### 优点
1. **类型安全**: 使用 `satisfies Command` 确保类型正确
2. **动态配置**: 使用 getter 支持动态值
3. **懒加载**: 减少启动开销
4. **功能开关**: 便于灰度发布

#### 可改进点
1. **硬编码**: 模型名称硬编码，建议从配置读取
2. **测试**: 缺少单元测试验证命令配置

---

## 7. 相关文件索引

### 核心文件
- `src/commands/fast/index.ts` - 本文件（命令定义）
- `src/commands/fast/fast.tsx` - 命令实现

### 依赖文件
- `src/commands.ts` - 命令注册中心
- `src/types/command.ts` - 命令类型定义
- `src/utils/fastMode.ts` - Fast Mode 工具函数
- `src/utils/immediateCommand.ts` - 即时命令判断

### 类型定义
- `Command` (src/types/command.ts) - 命令接口
- `CommandAvailability` - 可用性类型
- `LocalJSXCommand` - Local JSX 命令类型
