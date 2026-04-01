# advisor.ts 研究文档

## 场景与职责

`/advisor` 命令是 Claude Code 的 **Advisor 模型配置工具**，用于让用户配置和使用 Advisor（顾问）功能。Advisor 是一个由更强模型（如 Opus 4.6）驱动的审查工具，可以在主任务执行前提供建议和指导。

该命令主要服务于：
- 需要在工作前获取模型建议的用户
- 希望在完成任务后获得审查反馈的用户
- 需要切换或禁用 Advisor 模型的场景

## 功能点目的

### 1. 查询当前 Advisor 状态
当用户输入 `/advisor` 无参数时，显示当前 Advisor 配置状态：
- 未设置时：提示如何启用
- 已设置但当前模型不支持时：显示 inactive 状态
- 已设置且支持时：显示当前 Advisor 模型

### 2. 禁用 Advisor
支持 `/advisor unset` 或 `/advisor off` 来禁用 Advisor，清除 `advisorModel` 设置。

### 3. 设置 Advisor 模型
支持设置特定模型作为 Advisor（如 `/advisor opus`），系统会：
- 验证模型有效性
- 检查模型是否支持 Advisor 功能
- 更新应用状态和持久化设置

## 具体技术实现

### 关键流程

```
用户输入 /advisor [args]
    ↓
解析参数（trim + lowercase）
    ↓
分支处理：
  - 无参数 → 查询状态
  - unset/off → 禁用 Advisor
  - 模型名 → 设置 Advisor
    ↓
设置流程：
  1. 标准化模型字符串（移除 [1m]/[2m] 后缀）
  2. 解析用户指定模型（支持别名如 opus/sonnet/haiku）
  3. 异步验证模型（通过 API 调用验证）
  4. 检查是否为有效的 Advisor 模型
  5. 更新 AppState 和持久化设置
```

### 数据结构

**Advisor 配置类型**（来自 `utils/advisor.ts`）：
```typescript
type AdvisorConfig = {
  enabled?: boolean
  canUserConfigure?: boolean
  baseModel?: string
  advisorModel?: string
}
```

**命令返回类型**（`LocalCommandResult`）：
```typescript
type LocalCommandResult =
  | { type: 'text'; value: string }
  | { type: 'compact'; compactionResult: CompactionResult; displayText?: string }
  | { type: 'skip' }
```

### 关键依赖函数

| 函数 | 来源 | 用途 |
|------|------|------|
| `canUserConfigureAdvisor()` | `utils/advisor.ts` | 检查用户是否有权限配置 Advisor |
| `isValidAdvisorModel()` | `utils/advisor.ts` | 验证模型是否可作为 Advisor |
| `modelSupportsAdvisor()` | `utils/advisor.ts` | 检查当前主循环模型是否支持 Advisor |
| `parseUserSpecifiedModel()` | `utils/model/model.ts` | 解析用户输入的模型别名 |
| `normalizeModelStringForAPI()` | `utils/model/model.ts` | 标准化模型字符串（移除 [1m] 等后缀） |
| `validateModel()` | `utils/model/validateModel.ts` | 通过 API 调用验证模型有效性 |
| `updateSettingsForSource()` | `utils/settings/settings.ts` | 持久化用户设置 |

### 支持的 Advisor 模型

根据 `utils/advisor.ts`：
- `claude-opus-4-6` 系列
- `claude-sonnet-4-6` 系列
- 内部用户（`USER_TYPE === 'ant'`）可使用任意模型

## 关键代码路径与文件引用

### 核心文件
- `src/commands/advisor.ts` - 命令实现
- `src/utils/advisor.ts` - Advisor 功能核心工具函数
- `src/utils/model/model.ts` - 模型解析和标准化
- `src/utils/model/validateModel.ts` - 模型验证
- `src/utils/settings/settings.ts` - 设置持久化

### 命令注册
在 `src/commands.ts` 中导入并注册：
```typescript
import advisor from './commands/advisor.js'
// ...
const COMMANDS = memoize((): Command[] => [
  // ...
  advisor,
  // ...
])
```

### 类型定义
- `src/types/command.ts` - `Command`, `LocalCommandCall`, `LocalCommandResult` 类型

## 依赖与外部交互

### 外部依赖

1. **GrowthBook 功能开关**
   - `tengu_sage_compass` - 控制 Advisor 功能是否启用
   - 通过 `isAdvisorEnabled()` 和 `canUserConfigureAdvisor()` 检查

2. **模型验证服务**
   - 通过 `sideQuery()` 发起实际 API 调用来验证模型
   - 缓存有效模型避免重复验证

3. **设置系统**
   - 使用 `updateSettingsForSource('userSettings', ...)` 持久化配置
   - 设置文件位置：`~/.claude/settings.json`

### 与 AppState 的交互

```typescript
// 读取当前 Advisor 模型
const current = context.getAppState().advisorModel

// 更新 Advisor 模型
context.setAppState(s => {
  if (s.advisorModel === normalizedModel) return s
  return { ...s, advisorModel: normalizedModel }
})
```

## 风险、边界与改进建议

### 已知风险

1. **模型验证延迟**
   - `validateModel()` 是异步 API 调用，可能因网络问题延迟
   - 已缓存有效模型，但首次验证仍有延迟

2. **Advisor 与主模型兼容性**
   - 即使设置了 Advisor，如果主循环模型不支持 Advisor 功能，Advisor 不会生效
   - 用户可能困惑为什么 Advisor 显示 "inactive"

3. **权限检查时机**
   - `isEnabled` 和 `isHidden` 都依赖 `canUserConfigureAdvisor()`
   - 如果 GrowthBook 配置加载延迟，命令可能暂时不可见

### 边界情况

| 场景 | 处理行为 |
|------|----------|
| 空参数 | 返回当前状态 |
| 无效模型名 | 返回验证错误信息 |
| 模型不支持 Advisor | 返回特定错误提示 |
| 当前模型不支持 Advisor | 设置成功但提示需要切换模型 |
| 重复设置相同模型 | 跳过状态更新（使用 immer 风格） |

### 改进建议

1. **缓存验证结果**
   - 当前仅缓存有效模型，可考虑缓存无效模型避免重复验证

2. **更好的错误提示**
   - 当模型不支持 Advisor 时，可列出支持的模型列表

3. **自动模型切换建议**
   - 当用户设置 Advisor 但当前模型不支持时，可提示切换到支持 Advisor 的模型

4. **配置验证前置**
   - 在命令启用检查中增加更细致的权限验证，避免用户看到命令但无法使用

### 测试要点

- 模型验证成功/失败路径
- 各种边界参数处理（空字符串、大小写混合、带 [1m] 后缀）
- 权限检查（功能开关开启/关闭）
- 设置持久化验证
- 与 AppState 的同步
