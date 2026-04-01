# 深度研究文档：src/commands/model

## 1. 场景与职责

### 1.1 定位与目标

`src/commands/model` 目录实现了 Claude Code 的 **模型切换命令 (`/model`)**，这是用户与 AI 模型交互的核心入口。该命令允许用户：

1. **交互式选择模型** - 通过 TUI (Terminal User Interface) 模型选择器浏览和选择可用模型
2. **命令行直接设置** - 通过 `/model [modelName]` 快速切换模型
3. **查看当前模型** - 显示当前正在使用的模型信息

### 1.2 使用场景

| 场景 | 示例命令 | 说明 |
|------|----------|------|
| 打开模型选择器 | `/model` | 显示交互式模型列表 |
| 直接设置模型 | `/model sonnet` | 切换到 Sonnet 模型 |
| 使用别名 | `/model opus` | 解析为默认 Opus 模型 |
| 1M 上下文 | `/model sonnet[1m]` | 使用 1M 上下文窗口 |
| 查看当前 | `/model --info` | 显示当前模型信息 |
| 恢复默认 | `/model default` | 清除自定义设置 |

### 1.3 用户分层

模型选择器根据用户类型展示不同选项：
- **Ant (内部员工)**: 访问所有内部模型配置
- **Max/Team Premium**: Opus 作为默认，显示 Sonnet 作为替代
- **Pro/Team Standard/Enterprise**: Sonnet 作为默认，Opus 作为升级选项
- **PAYG (按量付费)**: 基于 API 提供商显示不同选项

---

## 2. 功能点目的

### 2.1 核心功能模块

```
┌─────────────────────────────────────────────────────────────────┐
│                        /model 命令架构                           │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │  index.ts    │  │  model.tsx   │  │   ModelPicker.tsx    │  │
│  │  (命令定义)   │  │  (命令实现)   │  │    (UI 组件)          │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
│         │                 │                    │               │
│         ▼                 ▼                    ▼               │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │              模型工具链 (src/utils/model/)                 │ │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐ │ │
│  │  │ model.ts │ │aliases.ts│ │validate  │ │modelOptions  │ │ │
│  │  │(核心逻辑) │ │(别名定义) │ │Model.ts  │ │.ts          │ │ │
│  │  └──────────┘ └──────────┘ └──────────┘ └──────────────┘ │ │
│  └──────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 功能点详细说明

#### 2.2.1 模型别名系统

**文件**: `src/utils/model/aliases.ts`

```typescript
export const MODEL_ALIASES = [
  'sonnet',      // 默认 Sonnet 模型 (当前为 Sonnet 4.6)
  'opus',        // 默认 Opus 模型 (当前为 Opus 4.6)
  'haiku',       // 默认 Haiku 模型 (当前为 Haiku 4.5)
  'best',        // 最佳可用模型 (当前为 Opus 4.6)
  'sonnet[1m]',  // Sonnet 1M 上下文
  'opus[1m]',    // Opus 1M 上下文
  'opusplan',    // Plan 模式使用 Opus，其他使用 Sonnet
] as const
```

别名解析流程：
1. 用户输入 `sonnet` → 解析为 `getDefaultSonnetModel()` → `claude-sonnet-4-6-20250514`
2. 支持 `[1m]` 后缀自动附加到解析后的模型

#### 2.2.2 模型验证机制

**文件**: `src/utils/model/validateModel.ts`

验证流程：
1. **空值检查** - 拒绝空字符串
2. **Allowlist 检查** - 检查模型是否在 `availableModels` 允许列表中
3. **别名检查** - 已知别名直接通过
4. **环境变量检查** - 检查是否匹配 `ANTHROPIC_CUSTOM_MODEL_OPTION`
5. **缓存检查** - 已验证模型直接返回
6. **API 验证** - 通过 `sideQuery` 发送测试请求验证模型有效性

#### 2.2.3 模型选项生成

**文件**: `src/utils/model/modelOptions.ts`

根据用户类型生成不同的模型选项列表：

```typescript
// Max/Team Premium 用户选项
[
  { value: null, label: 'Default', description: 'Opus 4.6 · Most capable...' },
  { value: 'opus[1m]', label: 'Opus (1M context)', ... },
  { value: 'sonnet', label: 'Sonnet', ... },
  { value: 'sonnet[1m]', label: 'Sonnet (1M context)', ... },
  { value: 'haiku', label: 'Haiku', ... },
]
```

#### 2.2.4 Fast Mode 集成

**文件**: `src/utils/fastMode.ts`

Fast Mode 特性：
- **支持模型**: 仅 Opus 4.6 支持 Fast Mode
- **状态管理**: `active` | `cooldown` | `off`
- **冷却机制**: 触发速率限制后进入冷却期
- **组织策略**: 通过 API 检查组织是否启用 Fast Mode

---

## 3. 具体技术实现

### 3.1 命令入口 (index.ts)

```typescript
export default {
  type: 'local-jsx',           // 本地 JSX 命令类型
  name: 'model',
  description: 'Set the AI model for Claude Code...',
  argumentHint: '[model]',     // 参数提示
  immediate: boolean,          // 是否立即执行（不等待当前查询完成）
  load: () => import('./model.js'),  // 懒加载实现
} satisfies Command
```

**immediate 逻辑**: 
- Ant 用户始终立即执行
- 外部用户通过 GrowthBook 特性标志 `tengu_immediate_model_command` 控制

### 3.2 命令实现 (model.tsx)

#### 3.2.1 主调用流程

```typescript
export const call: LocalJSXCommandCall = async (onDone, _context, args) => {
  args = args?.trim() || ''
  
  if (COMMON_INFO_ARGS.includes(args)) {
    // /model --info: 显示当前模型
    return <ShowModelAndClose onDone={onDone} />
  }
  
  if (COMMON_HELP_ARGS.includes(args)) {
    // /model --help: 显示帮助
    onDone('Run /model to open...', { display: 'system' })
    return
  }
  
  if (args) {
    // /model [modelName]: 直接设置模型
    return <SetModelAndClose args={args} onDone={onDone} />
  }
  
  // /model: 打开交互式选择器
  return <ModelPickerWrapper onDone={onDone} />
}
```

#### 3.2.2 模型设置流程 (SetModelAndClose)

```
┌─────────────────┐
│  接收用户输入    │
└────────┬────────┘
         ▼
┌─────────────────┐     ┌─────────────────┐
│ 检查 allowlist  │────▶│ 拒绝：模型不可用 │
│ isModelAllowed  │     └─────────────────┘
└────────┬────────┘
         ▼
┌─────────────────┐     ┌─────────────────┐
│ 检查 1M 访问权限 │────▶│ 拒绝：需要额外权限│
│ checkOpus1mAccess│     └─────────────────┘
└────────┬────────┘
         ▼
┌─────────────────┐
│  检查已知别名    │
│ isKnownAlias()  │
└────────┬────────┘
         │ 否
         ▼
┌─────────────────┐     ┌─────────────────┐
│  API 验证模型   │────▶│ 拒绝：模型不存在 │
│ validateModel() │     └─────────────────┘
└────────┬────────┘
         │ 是
         ▼
┌─────────────────┐
│  更新 AppState  │
│ mainLoopModel   │
│ effortValue     │
└────────┬────────┘
         ▼
┌─────────────────┐
│  显示结果消息    │
│ 包含 Fast Mode  │
│ 和计费信息      │
└─────────────────┘
```

#### 3.2.3 关键代码片段

**模型设置与状态更新**:
```typescript
function setModel(modelValue: string | null): void {
  setAppState(prev => ({
    ...prev,
    mainLoopModel: modelValue,
    mainLoopModelForSession: null  // 清除会话覆盖
  }))
  
  let message = `Set model to ${chalk.bold(renderModelLabel(modelValue))}`
  
  // Fast Mode 处理
  if (isFastModeEnabled()) {
    clearFastModeCooldown()
    if (!isFastModeSupportedByModel(modelValue) && isFastMode) {
      setAppState(prev => ({ ...prev, fastMode: false }))
      message += ` · Fast mode OFF`
    } else if (isFastModeSupportedByModel(modelValue) && isFastMode) {
      message += ` · Fast mode ON`
    }
  }
  
  // 计费信息
  if (isBilledAsExtraUsage(modelValue, wasFastModeToggledOn, isOpus1mMergeEnabled())) {
    message += ` · Billed as extra usage`
  }
  
  onDone(message)
}
```

### 3.3 模型选择器组件 (ModelPicker.tsx)

#### 3.3.1 组件 Props

```typescript
type Props = {
  initial: string | null                    // 初始选中值
  sessionModel?: ModelSetting               // 会话级模型覆盖
  onSelect: (model: string | null, effort: EffortLevel | undefined) => void
  onCancel?: () => void
  isStandaloneCommand?: boolean             // 是否作为独立命令运行
  showFastModeNotice?: boolean              // 是否显示 Fast Mode 提示
  headerText?: string                       // 自定义头部文本
  skipSettingsWrite?: boolean               // 跳过写入设置（用于向导）
}
```

#### 3.3.2 Effort 级别控制

模型选择器集成 Effort 级别调整：

```typescript
// Effort 级别循环
cycleEffortLevel(current: EffortLevel, direction: 'left' | 'right', includeMax: boolean): EffortLevel {
  const levels: EffortLevel[] = includeMax 
    ? ['low', 'medium', 'high', 'max'] 
    : ['low', 'medium', 'high']
  // ... 循环逻辑
}
```

**键盘快捷键**:
- `←/→` 调整 Effort 级别
- `Enter` 确认选择
- `Esc` 取消

### 3.4 模型解析核心 (model.ts)

#### 3.4.1 模型选择优先级

```typescript
// 优先级从高到低：
1. Model override during session (from /model command)
2. Model override at startup (from --model flag)
3. ANTHROPIC_MODEL environment variable
4. Settings (from user's saved settings)
5. Built-in default
```

#### 3.4.2 默认模型逻辑

```typescript
export function getDefaultMainLoopModelSetting(): ModelName | ModelAlias {
  // Ant 用户：使用 flag config 中的 defaultModel，或 Opus 1M
  if (process.env.USER_TYPE === 'ant') {
    return getAntModelOverrideConfig()?.defaultModel ?? getDefaultOpusModel() + '[1m]'
  }
  
  // Max 用户：Opus
  if (isMaxSubscriber()) {
    return getDefaultOpusModel() + (isOpus1mMergeEnabled() ? '[1m]' : '')
  }
  
  // Team Premium：Opus
  if (isTeamPremiumSubscriber()) {
    return getDefaultOpusModel() + (isOpus1mMergeEnabled() ? '[1m]' : '')
  }
  
  // 其他用户：Sonnet
  return getDefaultSonnetModel()
}
```

#### 3.4.3 模型名称解析

```typescript
export function parseUserSpecifiedModel(modelInput: ModelName | ModelAlias): ModelName {
  const normalizedModel = modelInput.trim().toLowerCase()
  const has1mTag = has1mContext(normalizedModel)
  const modelString = has1mTag 
    ? normalizedModel.replace(/\[1m]$/i, '').trim() 
    : normalizedModel
  
  // 别名解析
  if (isModelAlias(modelString)) {
    switch (modelString) {
      case 'opusplan': return getDefaultSonnetModel() + (has1mTag ? '[1m]' : '')
      case 'sonnet': return getDefaultSonnetModel() + (has1mTag ? '[1m]' : '')
      case 'haiku': return getDefaultHaikuModel() + (has1mTag ? '[1m]' : '')
      case 'opus': return getDefaultOpusModel() + (has1mTag ? '[1m]' : '')
      case 'best': return getBestModel()
    }
  }
  
  // ... 其他解析逻辑
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件结构

```
src/commands/model/
├── index.ts          # 命令定义和元数据
└── model.tsx         # 命令实现和 React 组件

src/utils/model/
├── model.ts          # 核心模型逻辑、解析、默认设置
├── aliases.ts        # 模型别名定义
├── modelOptions.ts   # 模型选项生成
├── validateModel.ts  # 模型验证
├── modelAllowlist.ts # 模型访问控制
├── check1mAccess.ts  # 1M 上下文访问检查
├── modelStrings.ts   # 模型字符串常量
├── providers.ts      # API 提供商检测
└── agent.ts          # Agent 模型配置

src/components/
├── ModelPicker.tsx   # 模型选择器 UI 组件
└── PromptInput/
    └── inputModes.ts # 输入模式（含模型指示器）

src/state/
├── AppState.tsx      # React 状态管理
├── AppStateStore.ts  # 应用状态定义
└── store.ts          # 状态存储实现

src/hooks/
└── useMainLoopModel.ts  # 主循环模型 Hook
```

### 4.2 关键数据流

```
用户输入 /model sonnet
        │
        ▼
┌───────────────────┐
│  commands.ts      │
│  路由到 model 命令 │
└─────────┬─────────┘
          ▼
┌───────────────────┐
│  model/index.ts   │
│  懒加载 model.tsx  │
└─────────┬─────────┘
          ▼
┌───────────────────┐
│  model.tsx:call() │
│  解析参数路由      │
└─────────┬─────────┘
          ▼
┌───────────────────┐
│ SetModelAndClose  │
│ 组件执行设置      │
└─────────┬─────────┘
          ▼
┌───────────────────┐
│ validateModel()   │
│ 验证模型有效性    │
└─────────┬─────────┘
          ▼
┌───────────────────┐
│ setAppState()     │
│ 更新 mainLoopModel│
│ 清除会话覆盖      │
└─────────┬─────────┘
          ▼
┌───────────────────┐
│ useMainLoopModel  │
│ Hook 触发重渲染   │
│ 后续 API 调用使用  │
│ 新模型            │
└───────────────────┘
```

### 4.3 状态管理

**AppState 相关字段**:
```typescript
interface AppState {
  mainLoopModel: ModelSetting           // 当前主循环模型
  mainLoopModelForSession: ModelSetting // 会话级覆盖（Plan 模式）
  effortValue: EffortValue | undefined  // Effort 级别
  fastMode: boolean                     // Fast Mode 状态
}
```

**Bootstrap State**:
```typescript
interface State {
  mainLoopModelOverride: ModelSetting | undefined  // CLI --model 覆盖
  initialMainLoopModel: ModelSetting               // 初始模型
}
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

| 模块 | 文件 | 用途 |
|------|------|------|
| Command 类型 | `src/types/command.ts` | 命令接口定义 |
| AppState | `src/state/AppState.tsx` | React 状态管理 |
| ModelPicker | `src/components/ModelPicker.tsx` | UI 组件 |
| 模型工具 | `src/utils/model/*.ts` | 模型逻辑 |
| Fast Mode | `src/utils/fastMode.ts` | Fast Mode 状态 |
| Effort | `src/utils/effort.ts` | Effort 级别管理 |
| 额外计费 | `src/utils/extraUsage.ts` | 额外使用计费检测 |
| 立即执行 | `src/utils/immediateCommand.ts` | 命令立即执行判断 |
| 分析 | `src/services/analytics/index.ts` | 事件上报 |

### 5.2 外部依赖

| 依赖 | 用途 |
|------|------|
| `chalk` | 终端颜色输出 |
| `react` | UI 组件渲染 |
| `@anthropic-ai/sdk` | API 错误类型 (NotFoundError, APIError 等) |

### 5.3 服务交互

```
┌─────────────────────────────────────────────────────────────┐
│                      外部服务交互                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐     │
│  │  Analytics  │    │  GrowthBook │    │ Anthropic   │     │
│  │  事件上报    │    │  特性开关    │    │   API       │     │
│  │             │    │             │    │             │     │
│  │ tengu_model │    │ tengu_immed │    │ model       │     │
│  │ _command_*  │    │ iate_model_ │    │ validation  │     │
│  │             │    │ command     │    │             │     │
│  └─────────────┘    └─────────────┘    └─────────────┘     │
│                                                             │
│  ┌─────────────┐    ┌─────────────┐                         │
│  │   Settings  │    │   Global    │                         │
│  │   用户设置   │    │   Config    │                         │
│  │             │    │             │                         │
│  │ model       │    │ penguinMode │                         │
│  │ effortLevel │    │ OrgEnabled  │                         │
│  └─────────────┘    └─────────────┘                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5.4 事件上报

上报事件列表：
- `tengu_model_command_menu` - 菜单操作 (action, from_model, to_model)
- `tengu_model_command_menu_effort` - Effort 级别选择
- `tengu_model_command_inline` - 直接命令行设置
- `tengu_model_command_inline_help` - 帮助请求

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 模型验证风险

**风险**: `validateModel.ts` 中的 API 验证会发送实际请求，可能产生费用。

**缓解措施**:
- 使用 `max_tokens: 1` 最小化成本
- 缓存已验证模型 (`validModelCache`)
- 优先检查 allowlist 和别名

**代码**:
```typescript
// 最小化成本的验证请求
await sideQuery({
  model: normalizedModel,
  max_tokens: 1,      // 最小 token
  maxRetries: 0,      // 不重试
  querySource: 'model_validation',
  messages: [{ role: 'user', content: [{ type: 'text', text: 'Hi' }] }],
})
```

#### 6.1.2 并发修改风险

**风险**: 模型切换与正在进行的查询可能产生竞态条件。

**缓解措施**:
- `immediate` 标志控制命令是否立即执行
- Ant 用户默认立即执行
- 外部用户通过特性标志控制

#### 6.1.3 模型字符串硬编码

**风险**: 模型名称和版本分散在多个文件中，新模型发布时需要多处更新。

**标记**: 代码中使用 `@[MODEL LAUNCH]` 标记需要更新的位置。

**需要更新的文件**:
- `src/utils/model/model.ts` - 默认模型、显示名称
- `src/utils/model/modelOptions.ts` - 选项列表
- `src/utils/model/validateModel.ts` - 回退建议
- `src/utils/effort.ts` - Effort 支持
- `src/utils/fastMode.ts` - Fast Mode 支持
- `src/utils/extraUsage.ts` - 额外计费检测

### 6.2 边界情况

#### 6.2.1 模型 Allowlist

当 `settings.availableModels` 设置时：
- 空数组：阻止所有用户指定模型
- 家族别名 (`opus`, `sonnet`, `haiku`)：允许整个家族
- 版本前缀 (`opus-4-5`)：允许该版本的任何构建
- 完整 ID：精确匹配

#### 6.2.2 1M 上下文访问控制

```typescript
// check1mAccess.ts
export function checkOpus1mAccess(): boolean {
  if (is1mContextDisabled()) return false
  
  if (isClaudeAISubscriber()) {
    // 订阅者需要启用额外使用计费
    return isExtraUsageEnabled()
  }
  
  // 非订阅者（API/PAYG）有访问权限
  return true
}
```

#### 6.2.3 会话级模型覆盖

Plan 模式可以设置 `mainLoopModelForSession`，这会覆盖 `mainLoopModel` 但不会被持久化。

### 6.3 改进建议

#### 6.3.1 模型配置集中化

**现状**: 模型相关配置分散在 10+ 文件中。

**建议**: 创建 `src/utils/model/config.ts` 集中管理模型元数据：

```typescript
// 建议的新结构
export const MODEL_CONFIG: Record<ModelFamily, ModelConfig> = {
  opus: {
    currentVersion: '4-6',
    supportsEffort: true,
    supportsMaxEffort: true,
    supportsFastMode: true,
    supports1M: true,
    // ...
  },
  // ...
}
```

#### 6.3.2 验证缓存持久化

**现状**: 模型验证缓存在内存中，进程重启后失效。

**建议**: 将验证缓存持久化到 `globalConfig`，减少重复验证。

#### 6.3.3 模型切换确认

**现状**: 模型切换立即生效，无确认步骤。

**建议**: 对于从高级模型（Opus）切换到低级模型（Haiku）的操作，添加确认提示。

#### 6.3.4 测试覆盖

**现状**: 未发现针对 `/model` 命令的单元测试。

**建议**: 添加测试覆盖：
- 别名解析测试
- 模型验证测试
- Allowlist 逻辑测试
- Fast Mode 交互测试

#### 6.3.5 远程模式限制

**现状**: `/model` 命令在远程模式（--remote）下被阻止，因为它渲染 Ink UI。

**建议**: 为非交互式远程会话提供文本版模型切换命令。

### 6.4 技术债务

| 问题 | 位置 | 严重程度 |
|------|------|----------|
| `MODEL_ALIASES` 包含 `[1m]` 变体，但解析逻辑重复 | `aliases.ts`, `model.ts` | 低 |
| `parseUserSpecifiedModel` 函数过长（>100 行） | `model.ts` | 中 |
| `getModelOptionsBase` 函数复杂度高 | `modelOptions.ts` | 中 |
| 模型显示名称硬编码 | `model.ts` | 低 |
| 缺少输入消毒（虽然内部使用） | `model.tsx` | 低 |

---

## 7. 附录

### 7.1 相关配置项

**环境变量**:
- `ANTHROPIC_MODEL` - 默认模型
- `ANTHROPIC_DEFAULT_OPUS_MODEL` - 自定义 Opus 模型
- `ANTHROPIC_DEFAULT_SONNET_MODEL` - 自定义 Sonnet 模型
- `ANTHROPIC_DEFAULT_HAIKU_MODEL` - 自定义 Haiku 模型
- `ANTHROPIC_CUSTOM_MODEL_OPTION` - 自定义模型选项
- `ANTHROPIC_SMALL_FAST_MODEL` - 小型快速模型
- `CLAUDE_CODE_DISABLE_FAST_MODE` - 禁用 Fast Mode
- `CLAUDE_CODE_DISABLE_LEGACY_MODEL_REMAP` - 禁用旧模型重映射

**设置项**:
- `model` - 用户首选模型
- `availableModels` - 允许模型列表
- `fastMode` - Fast Mode 启用状态
- `effortLevel` - 默认 Effort 级别

### 7.2 模型家族映射

| 别名 | 解析结果 (1P) | 说明 |
|------|---------------|------|
| `sonnet` | `claude-sonnet-4-6-20250514` | 当前默认 Sonnet |
| `opus` | `claude-opus-4-6-20250801` | 当前默认 Opus |
| `haiku` | `claude-haiku-4-5-20251101` | 当前默认 Haiku |
| `best` | `claude-opus-4-6-20250801` | 最佳可用模型 |
| `opusplan` | `claude-sonnet-4-6-20250514` | Plan 模式特殊处理 |

### 7.3 文件引用索引

**入口文件**:
- `src/commands/model/index.ts` - 命令定义
- `src/commands/model/model.tsx` - 命令实现

**核心工具**:
- `src/utils/model/model.ts` - 主要模型逻辑
- `src/utils/model/aliases.ts` - 别名定义
- `src/utils/model/modelOptions.ts` - 选项生成
- `src/utils/model/validateModel.ts` - 验证逻辑
- `src/utils/model/modelAllowlist.ts` - 访问控制
- `src/utils/model/check1mAccess.ts` - 1M 访问检查

**UI 组件**:
- `src/components/ModelPicker.tsx` - 模型选择器

**状态管理**:
- `src/state/AppStateStore.ts` - 状态定义
- `src/hooks/useMainLoopModel.ts` - 模型 Hook

**集成**:
- `src/utils/fastMode.ts` - Fast Mode
- `src/utils/effort.ts` - Effort 级别
- `src/utils/extraUsage.ts` - 额外计费
- `src/commands.ts` - 命令注册
