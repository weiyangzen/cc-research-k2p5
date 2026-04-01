# effort.tsx 深度研究文档

## 场景与职责

`effort.tsx` 是 Claude Code CLI 中 `/effort` 命令的核心实现文件，负责提供用户界面来控制模型的"努力程度"（effort level）。该命令允许用户在交互式会话中动态调整模型生成响应时的思考深度和工作量。

**主要职责：**
1. 提供 `/effort` 斜杠命令的交互式实现
2. 支持设置、查看和清除 effort level（low/medium/high/max/auto）
3. 处理环境变量 `CLAUDE_CODE_EFFORT_LEVEL` 的优先级覆盖逻辑
4. 将用户设置持久化到用户配置文件
5. 通过 React 组件管理命令执行状态

## 功能点目的

### 1. Effort Level 控制

| Level | 描述 | 适用场景 |
|-------|------|----------|
| `low` | 快速、直接的实现 | 简单任务、快速原型 |
| `medium` | 平衡的方法，标准测试 | 一般开发任务 |
| `high` | 全面的实现，广泛测试 | 复杂功能、关键代码 |
| `max` | 最大能力，最深推理（仅 Opus 4.6） | 极其复杂的任务 |
| `auto` | 使用模型默认值 | 让系统自动决定 |

### 2. 环境变量覆盖机制
环境变量 `CLAUDE_CODE_EFFORT_LEVEL` 具有最高优先级，用于临时覆盖用户设置。当环境变量存在时：
- 如果环境值与用户设置冲突，系统会提示用户
- 如果环境值与要设置的值相同，则静默处理

### 3. 持久化策略
- `low`, `medium`, `high`：持久化到 `settings.json`
- `max`：仅对内部用户（ant）持久化，外部用户仅会话有效
- `auto`/`unset`：清除持久化设置

## 具体技术实现

### 关键数据结构

```typescript
// EffortCommandResult - 命令执行结果
type EffortCommandResult = {
  message: string;                    // 用户可见的消息
  effortUpdate?: {
    value: EffortValue | undefined;   // 可选的状态更新值
  };
};

// EffortValue 类型定义（来自 effort.ts）
type EffortValue = EffortLevel | number;
type EffortLevel = 'low' | 'medium' | 'high' | 'max';
```

### 核心函数流程

#### 1. `call()` - 命令入口
```typescript
export async function call(
  onDone: LocalJSXCommandOnDone, 
  _context: unknown, 
  args?: string
): Promise<React.ReactNode>
```

流程：
1. 参数标准化（trim，转小写）
2. 处理帮助参数（`help`, `-h`, `--help`）
3. 无参数或 `current`/`status` → 渲染 `ShowCurrentEffort` 组件
4. 有参数 → 执行 `executeEffort()` → 渲染 `ApplyEffortAndClose` 组件

#### 2. `executeEffort()` - 执行逻辑分发
```typescript
function executeEffort(args: string): EffortCommandResult
```

- `auto`/`unset` → 调用 `unsetEffortLevel()`
- 其他值 → 验证是否为有效 level → 调用 `setEffortValue()`

#### 3. `setEffortValue()` - 设置 Effort Level
核心逻辑：
1. 转换为可持久化格式（`toPersistableEffort()`）
2. 更新用户设置（`updateSettingsForSource('userSettings', ...)`）
3. 记录分析事件（`logEvent('tengu_effort_command', ...)`）
4. 检查环境变量覆盖冲突
5. 返回结果消息

#### 4. `unsetEffortLevel()` - 清除设置
- 将 `effortLevel` 设为 `undefined`
- 清除持久化配置
- 处理环境变量覆盖提示

#### 5. `showCurrentEffort()` - 显示当前状态
- 检查环境变量覆盖
- 解析有效值（优先级：环境变量 > AppState > 模型默认值）
- 返回格式化状态消息

### React 组件

#### `ShowCurrentEffort` 组件
- 使用 `useAppState` 获取当前 `effortValue`
- 使用 `useMainLoopModel` 获取当前模型
- 调用 `showCurrentEffort()` 生成消息
- 立即调用 `onDone(message)` 完成命令

#### `ApplyEffortAndClose` 组件
- 接收 `result`（包含 `effortUpdate` 和 `message`）
- 使用 `useSetAppState()` 获取状态更新函数
- 使用 `useEffect` 在挂载时：
  1. 如果有 `effortUpdate`，更新 AppState 中的 `effortValue`
  2. 调用 `onDone(message)` 完成命令

### 关键工具函数依赖

| 函数 | 来源 | 用途 |
|------|------|------|
| `toPersistableEffort()` | `effort.ts` | 过滤可持久化的 effort 值 |
| `getEffortEnvOverride()` | `effort.ts` | 读取环境变量覆盖 |
| `getDisplayedEffortLevel()` | `effort.ts` | 获取显示用的 effort level |
| `getEffortValueDescription()` | `effort.ts` | 获取 effort 值描述 |
| `isEffortLevel()` | `effort.ts` | 验证字符串是否为有效 level |
| `updateSettingsForSource()` | `settings/settings.ts` | 更新用户设置文件 |
| `useAppState()` | `AppState.tsx` | React hook 读取状态 |
| `useSetAppState()` | `AppState.tsx` | React hook 更新状态 |
| `useMainLoopModel()` | `useMainLoopModel.ts` | 获取当前模型 |
| `logEvent()` | `analytics/index.ts` | 记录分析事件 |

## 关键代码路径与文件引用

### 文件依赖图
```
effort.tsx
├── React (react/compiler-runtime)
├── useMainLoopModel (../../hooks/useMainLoopModel.js)
├── analytics (../../services/analytics/index.js)
├── AppState (../../state/AppState.js)
├── command types (../../types/command.js)
├── effort utils (../../utils/effort.js)
│   ├── EffortValue, EffortLevel types
│   ├── toPersistableEffort()
│   ├── getEffortEnvOverride()
│   ├── getDisplayedEffortLevel()
│   ├── getEffortValueDescription()
│   └── isEffortLevel()
└── settings (../../utils/settings/settings.js)
    └── updateSettingsForSource()
```

### 配置持久化路径
```
用户配置目录/
└── settings.json  (包含 effortLevel 字段)
```

### 环境变量
- `CLAUDE_CODE_EFFORT_LEVEL` - 覆盖 effort level（`low`, `medium`, `high`, `max`, `auto`, `unset`）

## 依赖与外部交互

### 1. 状态管理
- **AppState**: 通过 `useAppState` 和 `useSetAppState` 读写 `effortValue`
- **Settings**: 通过 `updateSettingsForSource('userSettings', ...)` 持久化配置

### 2. 模型集成
- **useMainLoopModel**: 获取当前使用的模型名称，用于：
  - 显示当前 effort level
  - 确定模型是否支持特定 effort level

### 3. 分析追踪
- **Analytics**: 通过 `logEvent('tengu_effort_command', { effort })` 记录用户操作

### 4. 命令系统
- 实现 `LocalJSXCommandCall` 接口
- 返回 `React.ReactNode` 组件
- 通过 `onDone` 回调完成命令执行

## 风险、边界与改进建议

### 已知风险

1. **环境变量优先级冲突**
   - 当 `CLAUDE_CODE_EFFORT_LEVEL` 存在时，用户通过 `/effort` 设置的值可能被静默覆盖
   - 代码已添加警告提示，但用户可能忽略

2. **max effort 限制**
   - `max` effort 仅对 Opus 4.6 模型有效
   - 非内部用户设置 `max` 时会被降级为 `high`
   - 需要确保用户了解此限制

3. **持久化边界**
   - 数值型 effort 值（内部使用）不会被持久化
   - `max` 对非内部用户仅会话有效
   - 可能导致用户期望与实际行为不符

### 边界情况

| 场景 | 行为 |
|------|------|
| 无效参数 | 返回错误消息，列出有效选项 |
| 空参数 | 显示当前 effort 状态 |
| 环境变量=auto/unset | 返回 undefined，不发送 effort 参数到 API |
| 设置文件写入失败 | 返回错误消息，不更新状态 |
| 模型不支持 effort | 通过 `modelSupportsEffort()` 检查，但此处假设调用方已处理 |

### 改进建议

1. **增强用户反馈**
   - 在状态栏显示当前 effort level（已实现于 `getEffortSuffix()`）
   - 当 effort 被环境变量覆盖时，添加更明显的视觉提示

2. **配置验证**
   - 在设置 effort 前验证当前模型是否支持该 level
   - 提前警告用户 `max` 需要 Opus 4.6

3. **文档改进**
   - 在帮助文本中明确说明环境变量的优先级
   - 添加 effort level 对 Token 消耗和响应时间的影响说明

4. **代码结构**
   - 考虑将 `executeEffort` 逻辑提取到单独的 service 文件，便于测试
   - React 组件使用了编译器优化（`_c`），确保编译器版本兼容性

5. **测试覆盖**
   - 需要测试环境变量覆盖的各种组合
   - 测试不同用户类型（ant/external）的持久化行为差异
   - 测试设置文件写入失败时的错误处理
