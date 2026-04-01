# src/commands/effort 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`/effort` 命令是 Claude Code CLI 中用于控制模型推理强度（effort level）的配置命令。它允许用户动态调整模型在完成任务时的思考深度和推理强度，平衡响应质量与速度/成本。

### 1.2 使用场景
- **开发调试**：使用 `low` 级别快速获得简单任务的响应
- **日常编码**：使用 `medium` 级别平衡质量和速度
- **复杂重构**：使用 `high` 级别获得全面的实现和测试
- **深度分析**：使用 `max` 级别（仅限 Opus 4.6）获得最深度的推理能力

### 1.3 命令接口
```
/effort [low|medium|high|max|auto]
/effort current|status  # 显示当前 effort 级别
/effort help|-h|--help  # 显示帮助
```

---

## 2. 功能点目的

### 2.1 Effort Level 定义
| 级别 | 描述 | 适用场景 |
|------|------|----------|
| `low` | 快速、直接的实现，最小开销 | 简单查询、快速修复 |
| `medium` | 平衡的方法，标准实现和测试 | 日常开发任务 |
| `high` | 全面的实现，包含广泛测试和文档 | 复杂重构、关键功能 |
| `max` | 最大能力，最深度的推理（仅 Opus 4.6） | 深度分析、研究任务 |
| `auto` | 使用模型默认值 | 让系统决定 |

### 2.2 核心设计目标
1. **动态调整**：用户可在会话中随时切换 effort 级别
2. **持久化**：用户设置会保存到 `settings.json`（除 `max` 外，见下文）
3. **环境变量覆盖**：支持通过 `CLAUDE_CODE_EFFORT_LEVEL` 环境变量强制设置
4. **模型适配**：自动检测模型是否支持 effort 参数
5. **权限区分**：内部员工（ant）可使用数值 effort 和持久化 `max`

### 2.3 特殊限制
- `max` effort 仅支持 Opus 4.6 模型
- 非内部用户无法持久化 `max` 设置（会话级 only）
- 数值 effort（如 `50`）仅内部员工可用

---

## 3. 具体技术实现

### 3.1 核心数据结构

#### 3.1.1 EffortValue 类型
```typescript
// src/utils/effort.ts
export const EFFORT_LEVELS = ['low', 'medium', 'high', 'max'] as const
export type EffortLevel = typeof EFFORT_LEVELS[number]
export type EffortValue = EffortLevel | number  // number 仅 ant 可用
```

#### 3.1.2 设置 Schema
```typescript
// src/utils/settings/types.ts
effortLevel: z.enum(
  process.env.USER_TYPE === 'ant' 
    ? ['low', 'medium', 'high', 'max'] 
    : ['low', 'medium', 'high']
).optional()
```

#### 3.1.3 AppState 状态
```typescript
// src/state/AppStateStore.ts
export type AppState = {
  // ...
  effortValue?: EffortValue
  // ...
}
```

### 3.2 关键流程

#### 3.2.1 Effort 解析优先级（从高到低）
```
1. CLAUDE_CODE_EFFORT_LEVEL 环境变量
2. AppState.effortValue（用户通过 /effort 设置）
3. 模型默认值（getDefaultEffortForModel）
4. undefined（不发送 effort 参数，API 默认 high）
```

代码实现：`src/utils/effort.ts:152-167`
```typescript
export function resolveAppliedEffort(
  model: string,
  appStateEffortValue: EffortValue | undefined,
): EffortValue | undefined {
  const envOverride = getEffortEnvOverride()
  if (envOverride === null) {
    return undefined
  }
  const resolved =
    envOverride ?? appStateEffortValue ?? getDefaultEffortForModel(model)
  // API 拒绝非 Opus-4.6 模型的 'max' — 降级到 'high'
  if (resolved === 'max' && !modelSupportsMaxEffort(model)) {
    return 'high'
  }
  return resolved
}
```

#### 3.2.2 /effort 命令执行流程

**文件**: `src/commands/effort/effort.tsx`

1. **命令入口** (`call` 函数)
   - 解析参数，处理 help/current/status
   - 调用 `executeEffort` 执行实际逻辑
   - 返回 React 组件更新 AppState

2. **设置 Effort** (`setEffortValue` 函数)
   - 调用 `toPersistableEffort` 决定是否可以持久化
   - 调用 `updateSettingsForSource` 保存到用户设置
   - 发送 analytics 事件 `tengu_effort_command`
   - 检查环境变量覆盖并给出警告

3. **显示当前 Effort** (`showCurrentEffort` 函数)
   - 检查环境变量覆盖
   - 调用 `getDisplayedEffortLevel` 获取实际生效级别
   - 返回格式化消息

4. **取消设置** (`unsetEffortLevel` 函数)
   - 将 `effortLevel` 设为 `undefined`
   - 发送 analytics 事件

5. **状态更新** (`ApplyEffortAndClose` 组件)
   - 使用 `useSetAppState` 更新全局状态
   - 触发 `onDone` 回调完成命令

### 3.3 API 集成

#### 3.3.1 Effort 参数传递
**文件**: `src/services/api/claude.ts:440-466`

```typescript
function configureEffortParams(
  effortValue: EffortValue | undefined,
  outputConfig: BetaOutputConfig,
  extraBodyParams: Record<string, unknown>,
  betas: string[],
  model: string,
): void {
  if (!modelSupportsEffort(model) || 'effort' in outputConfig) {
    return
  }

  if (effortValue === undefined) {
    betas.push(EFFORT_BETA_HEADER)  // 'effort-2025-11-24'
  } else if (typeof effortValue === 'string') {
    outputConfig.effort = effortValue
    betas.push(EFFORT_BETA_HEADER)
  } else if (process.env.USER_TYPE === 'ant') {
    // 数值 effort - 仅 ant 可用（使用 anthropic_internal）
    const existingInternal =
      (extraBodyParams.anthropic_internal as Record<string, unknown>) || {}
    extraBodyParams.anthropic_internal = {
      ...existingInternal,
      effort_override: effortValue,
    }
  }
}
```

#### 3.3.2 Beta Header
```typescript
// src/constants/betas.ts
export const EFFORT_BETA_HEADER = 'effort-2025-11-24'
```

### 3.4 持久化逻辑

#### 3.4.1 可持久化判断
**文件**: `src/utils/effort.ts:95-105`

```typescript
export function toPersistableEffort(
  value: EffortValue | undefined,
): EffortLevel | undefined {
  if (value === 'low' || value === 'medium' || value === 'high') {
    return value
  }
  if (value === 'max' && process.env.USER_TYPE === 'ant') {
    return value  // 仅 ant 可持久化 max
  }
  return undefined  // 数值 effort 和外部用户的 max 不持久化
}
```

#### 3.4.2 设置保存
**文件**: `src/utils/settings/settings.ts:416-524`

使用 `updateSettingsForSource('userSettings', { effortLevel: persistable })` 保存到 `~/.claude/settings.json`。

### 3.5 模型支持检测

#### 3.5.1 Effort 支持检测
**文件**: `src/utils/effort.ts:23-49`

```typescript
export function modelSupportsEffort(model: string): boolean {
  const m = model.toLowerCase()
  if (isEnvTruthy(process.env.CLAUDE_CODE_ALWAYS_ENABLE_EFFORT)) {
    return true
  }
  const supported3P = get3PModelCapabilityOverride(model, 'effort')
  if (supported3P !== undefined) {
    return supported3P
  }
  // Claude 4 子集支持
  if (m.includes('opus-4-6') || m.includes('sonnet-4-6')) {
    return true
  }
  // 排除旧版模型
  if (m.includes('haiku') || m.includes('sonnet') || m.includes('opus')) {
    return false
  }
  // 1P 默认 true，3P 默认 false
  return getAPIProvider() === 'firstParty'
}
```

#### 3.5.2 Max Effort 支持检测
**文件**: `src/utils/effort.ts:53-65`

```typescript
export function modelSupportsMaxEffort(model: string): boolean {
  const supported3P = get3PModelCapabilityOverride(model, 'max_effort')
  if (supported3P !== undefined) {
    return supported3P
  }
  if (model.toLowerCase().includes('opus-4-6')) {
    return true
  }
  if (process.env.USER_TYPE === 'ant' && resolveAntModel(model)) {
    return true
  }
  return false
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件路径 | 职责 |
|----------|------|
| `src/commands/effort/index.ts` | 命令注册配置，定义命令元数据 |
| `src/commands/effort/effort.tsx` | 命令实现，包含执行逻辑和 React 组件 |
| `src/utils/effort.ts` | Effort 工具函数，包含解析、验证、默认值逻辑 |
| `src/utils/settings/settings.ts` | 设置持久化接口 |
| `src/utils/settings/types.ts` | Settings JSON Schema |

### 4.2 依赖文件

| 文件路径 | 职责 |
|----------|------|
| `src/state/AppStateStore.ts` | 全局状态定义，包含 `effortValue` |
| `src/services/api/claude.ts` | API 调用，effort 参数传递 |
| `src/constants/betas.ts` | Effort beta header 定义 |
| `src/constants/figures.ts` | Effort 级别符号定义 |
| `src/utils/immediateCommand.ts` | 命令立即执行判断 |
| `src/components/EffortIndicator.ts` | Effort 变更通知 UI |

### 4.3 代码调用链

```
用户输入 /effort high
    ↓
src/commands/effort/index.ts (命令路由)
    ↓
src/commands/effort/effort.tsx::call()
    ↓
src/commands/effort/effort.tsx::executeEffort()
    ↓
src/commands/effort/effort.tsx::setEffortValue()
    ├── src/utils/effort.ts::toPersistableEffort() - 判断可持久化性
    ├── src/utils/settings/settings.ts::updateSettingsForSource() - 持久化
    └── src/services/analytics/index.ts::logEvent() - 埋点
    ↓
src/commands/effort/effort.tsx::ApplyEffortAndClose (React 组件)
    ↓
src/state/AppStateStore.ts::useSetAppState() - 更新全局状态
    ↓
后续 API 调用
    ↓
src/services/api/claude.ts::configureEffortParams()
    ├── src/utils/effort.ts::resolveAppliedEffort() - 解析最终值
    └── 添加到 API 请求参数
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

#### 5.1.1 状态管理
- **AppState**: `src/state/AppStateStore.ts`
  - `effortValue` 字段存储当前会话的 effort 值
  - 通过 `useAppState`/`useSetAppState` 钩子访问

#### 5.1.2 设置系统
- **Settings**: `src/utils/settings/settings.ts`
  - `updateSettingsForSource('userSettings', ...)` 保存用户设置
  - `getInitialSettings()` 读取初始设置
  - 设置文件路径：`~/.claude/settings.json`

#### 5.1.3 模型系统
- **Model**: `src/utils/model/model.ts`, `src/hooks/useMainLoopModel.ts`
  - 获取当前模型名称
  - 检测模型对 effort 的支持

#### 5.1.4 API 服务
- **Claude API**: `src/services/api/claude.ts`
  - `configureEffortParams()` 将 effort 值转换为 API 参数
  - 使用 `EFFORT_BETA_HEADER` beta 头

### 5.2 外部交互

#### 5.2.1 环境变量
| 变量名 | 用途 |
|--------|------|
| `CLAUDE_CODE_EFFORT_LEVEL` | 强制设置 effort 级别，优先级最高 |
| `CLAUDE_CODE_ALWAYS_ENABLE_EFFORT` | 强制启用 effort 支持 |
| `USER_TYPE` | 判断是否为内部员工（ant） |

#### 5.2.2 Analytics 事件
- **事件名**: `tengu_effort_command`
- **触发时机**: 用户设置或取消 effort 时
- **参数**: `{ effort: string }`

#### 5.2.3 API 协议
- **Beta Header**: `effort-2025-11-24`
- **请求参数**: `output_config.effort` (string: 'low'|'medium'|'high'|'max')
- **内部参数**: `anthropic_internal.effort_override` (number, ant-only)

### 5.3 配置覆盖优先级

```
高优先级
    │
    ├── CLAUDE_CODE_EFFORT_LEVEL 环境变量
    │       ├── 'unset'/'auto' → 不设置 effort
    │       └── 其他值 → 强制使用该值
    │
    ├── AppState.effortValue（用户通过 /effort 设置）
    │
    ├── 模型默认值（getDefaultEffortForModel）
    │       ├── Opus 4.6 + Pro/Max/Team → 'medium'
    │       ├── ultrathink 启用 → 'medium'
    │       └── 其他 → undefined
    │
    └── undefined → 不发送 effort 参数（API 默认 high）
低优先级
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 环境变量覆盖混淆
**问题**: 当 `CLAUDE_CODE_EFFORT_LEVEL` 设置时，用户通过 `/effort` 设置的值会被覆盖，但 UI 可能显示不一致。

**代码处理**: `src/commands/effort/effort.tsx:35-51`
```typescript
const envOverride = getEffortEnvOverride();
if (envOverride !== undefined && envOverride !== effortValue) {
  const envRaw = process.env.CLAUDE_CODE_EFFORT_LEVEL;
  // 返回警告消息告知用户环境变量正在覆盖
}
```

#### 6.1.2 Max Effort 降级
**问题**: 非 Opus 4.6 模型使用 `max` 会被 API 拒绝。

**代码处理**: `src/utils/effort.ts:163-165`
```typescript
if (resolved === 'max' && !modelSupportsMaxEffort(model)) {
  return 'high'
}
```

#### 6.1.3 数值 Effort 泄露风险
**问题**: 数值 effort 是内部功能，如果配置错误可能泄露到外部。

**防护措施**:
- `toPersistableEffort` 过滤数值 effort
- Schema 仅允许字符串值
- 数值 effort 仅在 `USER_TYPE === 'ant'` 时处理

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| 模型不支持 effort | 不发送 effort 参数，不显示 effort 指示器 |
| 设置无效的 effort 值 | 返回错误消息，列出有效选项 |
| 环境变量设为 `unset` | 视为 null，清除 effort 设置 |
| 非 ant 用户设置 `max` | 会话级生效，不持久化 |
| 切换模型 | effort 设置保持，但显示值会根据新模型重新计算 |

### 6.3 改进建议

#### 6.3.1 增强环境变量提示
当前仅在设置 effort 时提示环境变量覆盖，建议：
- 在状态栏 effort 指示器上添加环境变量覆盖的视觉提示
- 在 `/effort current` 输出中明确标注环境变量来源

#### 6.3.2 模型切换时 Effort 适配
当前切换模型后 effort 值保持不变，但某些 effort 级别可能不适用于新模型：
- 考虑在模型切换时自动降级不兼容的 effort 级别
- 或提供视觉警告提示用户当前 effort 设置与新模型不兼容

#### 6.3.3 项目级 Effort 默认
当前 effort 设置是全局的，建议支持：
- 项目级 effort 默认设置（`.claude/settings.json`）
- 根据项目类型自动推荐 effort 级别

#### 6.3.4 Effort 历史记录
建议添加：
- 会话中 effort 变更历史
- 不同 effort 级别下的 token 消耗统计

#### 6.3.5 测试覆盖
当前未发现针对 effort 命令的单元测试，建议添加：
- `src/commands/effort/effort.tsx` 的单元测试
- `src/utils/effort.ts` 工具函数的测试
- 集成测试验证 effort 参数正确传递到 API

### 6.4 相关配置项

```typescript
// 环境变量
CLAUDE_CODE_EFFORT_LEVEL=low|medium|high|max|auto|unset
CLAUDE_CODE_ALWAYS_ENABLE_EFFORT=true|false

// 设置文件 (settings.json)
{
  "effortLevel": "low" | "medium" | "high" | "max"  // max 仅 ant 可持久化
}
```

---

## 7. 附录

### 7.1 文件变更历史追踪
- 新增模型支持时需要更新 `modelSupportsEffort` 和 `modelSupportsMaxEffort`
- 代码注释中标记 `@[MODEL LAUNCH]` 的位置需要在新模型发布时检查

### 7.2 相关文档
- API Beta Header: `effort-2025-11-24`
- Effort 符号: `○` (low), `◐` (medium), `●` (high), `◉` (max)
