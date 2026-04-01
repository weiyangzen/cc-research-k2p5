# contextWindowUpgradeCheck.ts 深度研究文档

## 场景与职责

本模块负责**向用户提示可用的上下文窗口升级选项**。当用户当前使用的模型支持更大的上下文窗口（1M tokens）且用户有访问权限时，系统会主动提示用户可以通过简单的命令切换到更大上下文版本。

**核心职责：**
- 检测当前模型是否可升级到 1M 上下文版本
- 生成针对不同场景的升级提示消息
- 提供升级选项的元数据（别名、显示名称、倍数）

## 功能点目的

### 1. 升级检测

根据当前用户指定的模型设置，检查是否存在可用的 1M 上下文升级：
- 当前使用 `opus` → 检查 `checkOpus1mAccess()`，提供 `opus[1m]` 升级
- 当前使用 `sonnet` → 检查 `checkSonnet1mAccess()`，提供 `sonnet[1m]` 升级

### 2. 场景化提示

支持两种提示场景：
- `warning`: 简洁的命令格式，用于警告/提示区域（如 `/model opus[1m]`）
- `tip`: 友好的提示消息，用于教育用户（如 "Tip: You have access to Opus 1M with 5x more context"）

### 3. 升级倍数计算

1M 上下文相对于默认 200K 上下文的倍数为 **5x**，这是提示中强调的核心价值点。

## 具体技术实现

### 核心数据结构

```typescript
// 行 9-13
function getAvailableUpgrade(): {
  alias: string      // 模型别名，如 'opus[1m]'、'sonnet[1m]'
  name: string       // 显示名称，如 'Opus 1M'、'Sonnet 1M'
  multiplier: number // 上下文倍数，固定为 5
} | null
```

### 升级检测逻辑

```typescript
// 行 14-30
function getAvailableUpgrade() {
  const currentModelSetting = getUserSpecifiedModelSetting()
  
  if (currentModelSetting === 'opus' && checkOpus1mAccess()) {
    return {
      alias: 'opus[1m]',
      name: 'Opus 1M',
      multiplier: 5,
    }
  } else if (currentModelSetting === 'sonnet' && checkSonnet1mAccess()) {
    return {
      alias: 'sonnet[1m]',
      name: 'Sonnet 1M',
      multiplier: 5,
    }
  }
  
  return null
}
```

### 消息生成逻辑

```typescript
// 行 35-47
export function getUpgradeMessage(context: 'warning' | 'tip'): string | null {
  const upgrade = getAvailableUpgrade()
  if (!upgrade) return null

  switch (context) {
    case 'warning':
      return `/model ${upgrade.alias}`  // "/model opus[1m]"
    case 'tip':
      return `Tip: You have access to ${upgrade.name} with ${upgrade.multiplier}x more context`
    default:
      return null
  }
}
```

## 关键代码路径与文件引用

### 依赖文件

| 文件路径 | 依赖内容 |
|---------|---------|
| `src/utils/model/check1mAccess.ts` | `checkOpus1mAccess()`, `checkSonnet1mAccess()` - 1M 访问权限检查 |
| `src/utils/model/model.ts` | `getUserSpecifiedModelSetting()` - 获取用户当前模型设置 |

### 被调用方

| 文件路径 | 使用场景 |
|---------|---------|
| `src/utils/context.ts` | 在 `getContextWindowForModel()` 中用于生成升级提示 |
| UI 组件（如状态栏、警告提示） | 显示上下文窗口升级建议 |

### 调用链示例

```
UI 组件需要显示升级提示
    ↓
getUpgradeMessage('tip')
    ↓
getAvailableUpgrade()
    ├── getUserSpecifiedModelSetting() → 获取 'opus' 或 'sonnet'
    ├── checkOpus1mAccess() / checkSonnet1mAccess()
    │       └── isExtraUsageEnabled() [如果是订阅者]
    └── 返回 { alias, name, multiplier }
```

## 依赖与外部交互

### 用户设置依赖

模块依赖 `getUserSpecifiedModelSetting()` 返回的值，该函数按以下优先级解析：
1. 会话期间覆盖（`/model` 命令）
2. 启动时覆盖（`--model` 标志）
3. `ANTHROPIC_MODEL` 环境变量
4. 用户保存的设置

这意味着：
- 如果用户明确指定了具体模型（如 `claude-opus-4-6`）而非别名，升级检测会失败
- 只有使用 `opus` 或 `sonnet` 别名时才会触发升级提示

## 风险、边界与改进建议

### 风险点

1. **别名依赖**: 升级检测仅当用户使用 `opus` 或 `sonnet` 别名时才工作。如果用户直接指定完整模型 ID（如 `claude-opus-4-6`），即使 1M 可用也不会提示升级。

2. **权限检查延迟**: `checkOpus1mAccess()` 依赖缓存的配额状态，可能存在延迟。

3. **提示频率控制缺失**: 当前实现没有限制提示频率，可能导致用户被频繁打扰。

### 边界情况

| 场景 | 行为 |
|-----|------|
| 用户已在使用 `opus[1m]` | `getAvailableUpgrade()` 返回 null（当前模型不是 `opus`） |
| 用户在使用 `haiku` | 不支持 1M，返回 null |
| 用户在使用 `best` 别名 | 解析为 `opus`，但 `getUserSpecifiedModelSetting()` 返回 `best`，不匹配 |
| 用户无 1M 权限 | 权限检查返回 false，返回 null |
| 全局 1M 被禁用 | `check*1mAccess()` 返回 false，返回 null |

### 改进建议

1. **支持更多别名**: 考虑支持 `best` 等其他会解析为 opus/sonnet 的别名

2. **显式模型 ID 支持**: 即使用户指定了完整模型 ID（如 `claude-opus-4-6`），也应该检测是否可以升级到 1M 版本

3. **提示频率控制**: 添加计数器或时间戳，避免频繁提示同一用户

4. **上下文感知提示**: 仅在用户接近当前上下文限制时才提示升级，而非始终显示

5. **新模型支持**: `@[MODEL LAUNCH]` 标记提示需要为新模型添加 1M 支持检查分支

```typescript
// 建议的新模型支持模式
// @[MODEL LAUNCH]: Add a branch for the new model if it supports a 1M context upgrade path.
if (currentModelSetting === 'newmodel' && checkNewModel1mAccess()) {
  return {
    alias: 'newmodel[1m]',
    name: 'New Model 1M',
    multiplier: 5,
  }
}
```
