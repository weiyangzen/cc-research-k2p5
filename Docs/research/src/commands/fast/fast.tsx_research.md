# fast.tsx 研究文档

## 文件基本信息
- **路径**: `src/commands/fast/fast.tsx`
- **大小**: 约 33,931 bytes (编译后)
- **类型**: React/TSX 组件 (Local JSX Command)
- **职责**: 提供 Fast Mode（高速模式）的交互式开关界面

---

## 1. 场景与职责

### 1.1 业务场景
Fast Mode 是 Claude Code 提供的一种**高速推理模式**，专用于 Opus 4.6 模型。该模式以更高的价格提供更快的响应速度，适用于需要快速迭代的开发场景。

### 1.2 核心职责
1. **交互式开关界面**: 提供 TUI 对话框让用户启用/禁用 Fast Mode
2. **快捷命令支持**: 支持 `/fast on` 和 `/fast off` 直接切换
3. **模型自动切换**: 当启用 Fast Mode 时，自动切换到支持的模型 (Opus 4.6)
4. **状态管理**: 管理 Fast Mode 的启用状态、冷却状态、不可用原因
5. **价格显示**: 显示 Fast Mode 的定价信息 ($30/$150 per Mtok)

### 1.3 用户流程
```
用户输入 /fast
    ↓
检查 Fast Mode 是否启用 (isFastModeEnabled)
    ↓
预取组织级 Fast Mode 状态 (prefetchFastModeStatus)
    ↓
如果有参数 (on/off) → 直接切换 → 返回文本结果
    ↓
无参数 → 渲染 FastModePicker 对话框
    ↓
用户通过 Tab 切换、Enter 确认、Esc 取消
    ↓
应用设置变更 → 记录分析事件 → 返回结果消息
```

---

## 2. 功能点目的

### 2.1 FastModePicker 组件

**目的**: 提供可视化的 Fast Mode 开关界面

**关键功能**:
- 显示当前 Fast Mode 状态 (ON/OFF)
- 显示定价信息
- 显示冷却状态（如果处于冷却期）
- 显示不可用原因（如果组织禁用）
- 提供操作指引 (Tab 切换 · Enter 确认 · Esc 取消)

**UI 结构**:
```tsx
<Dialog
  title={<FastIcon cooldown={isCooldown} /> + "Fast mode (research preview)"}
  subtitle="High-speed mode for Opus 4.6..."
  color="fastMode"
>
  {/* 状态显示区域 */}
  <Box>
    <Text bold>Fast mode</Text>
    <Text color={enableFastMode ? "fastMode" : undefined}>
      {enableFastMode ? "ON " : "OFF"}
    </Text>
    <Text dimColor>{pricing}</Text>
  </Box>
  
  {/* 冷却状态警告 */}
  {isCooldown && <Text color="warning">...</Text>}
  
  {/* 文档链接 */}
  <Link url="https://code.claude.com/docs/en/fast-mode">...</Link>
</Dialog>
```

### 2.2 applyFastMode 函数

**目的**: 应用 Fast Mode 设置变更

**逻辑**:
```typescript
function applyFastMode(enable: boolean, setAppState): void {
  // 1. 清除冷却状态
  clearFastModeCooldown();
  
  // 2. 更新用户设置
  updateSettingsForSource('userSettings', { fastMode: enable });
  
  // 3. 更新应用状态
  if (enable) {
    // 如果当前模型不支持 Fast Mode，自动切换
    if (!isFastModeSupportedByModel(prev.mainLoopModel)) {
      return { mainLoopModel: getFastModeModel(), fastMode: true }
    }
  } else {
    return { fastMode: false }
  }
}
```

### 2.3 handleFastModeShortcut 函数

**目的**: 处理 `/fast on` 和 `/fast off` 快捷命令

**特点**:
- 无需显示 UI，直接执行切换
- 返回文本结果用于显示
- 记录分析事件 (source: 'shortcut')

### 2.4 call 函数 (命令入口)

**目的**: Local JSX Command 的标准入口

**逻辑分支**:
1. 如果 Fast Mode 功能未启用 → 返回 null
2. 预取组织级状态
3. 解析参数 (on/off)
4. 有参数 → 调用 handleFastModeShortcut
5. 无参数 → 返回 FastModePicker 组件

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### Fast Mode 运行时状态
```typescript
// 来自 utils/fastMode.ts
type FastModeRuntimeState =
  | { status: 'active' }
  | { status: 'cooldown'; resetAt: number; reason: CooldownReason }

type CooldownReason = 'rate_limit' | 'overloaded'
```

#### 组织级状态
```typescript
type FastModeOrgStatus =
  | { status: 'pending' }
  | { status: 'enabled' }
  | { status: 'disabled'; reason: FastModeDisabledReason }

type FastModeDisabledReason = 
  | 'free'           // 免费账户
  | 'preference'     // 组织偏好设置禁用
  | 'extra_usage_disabled'  // 额外使用未启用
  | 'network_error'  // 网络错误
  | 'unknown'
```

### 3.2 关键流程

#### 冷却机制处理
```typescript
const runtimeState = getFastModeRuntimeState();
const isCooldown = runtimeState.status === "cooldown";

// 在 UI 中显示冷却状态
{isCooldown && runtimeState.status === "cooldown" && (
  <Text color="warning">
    {runtimeState.reason === "overloaded" 
      ? "Fast mode overloaded and is temporarily unavailable"
      : "You've hit your fast limit"}
    {" · resets in "}
    {formatDuration(runtimeState.resetAt - Date.now())}
  </Text>
)}
```

#### 键盘绑定处理
```typescript
const keybindings = {
  "confirm:yes": handleConfirm,      // Enter
  "confirm:nextField": handleToggle, // Tab
  "confirm:next": handleToggle,
  "confirm:previous": handleToggle,
  "confirm:cycleMode": handleToggle,
  "confirm:toggle": handleToggle,
};

useKeybindings(keybindings, { context: "Confirmation" });
```

### 3.3 模型切换逻辑

当启用 Fast Mode 时，如果当前模型不支持，自动切换到 Opus 4.6:

```typescript
const needsModelSwitch = !isFastModeSupportedByModel(prev.mainLoopModel);
return {
  ...prev,
  ...(needsModelSwitch ? {
    mainLoopModel: getFastModeModel(),        // 'opus' 或 'opus[1m]'
    mainLoopModelForSession: null
  } : {}),
  fastMode: true
};
```

### 3.4 定价显示

```typescript
// 获取 Fast Mode 定价 ($30/$150 per Mtok)
const pricing = formatModelPricing(getOpus46CostTier(true));
// 结果: "$30/$150 per Mtok"
```

---

## 4. 关键代码路径与文件引用

### 4.1 直接依赖

| 导入路径 | 用途 |
|---------|------|
| `../../commands.js` | CommandResultDisplay, LocalJSXCommandContext 类型 |
| `../../components/design-system/Dialog.js` | Dialog 组件 |
| `../../components/FastIcon.js` | FastIcon 图标组件 |
| `../../ink.js` | Box, Link, Text 组件 |
| `../../keybindings/useKeybinding.js` | useKeybindings hook |
| `../../services/analytics/index.js` | logEvent 分析日志 |
| `../../state/AppState.js` | useAppState, useSetAppState |
| `../../types/command.js` | LocalJSXCommandOnDone 类型 |
| `../../utils/fastMode.js` | Fast Mode 核心工具函数 |
| `../../utils/format.js` | formatDuration 格式化 |
| `../../utils/modelCost.js` | formatModelPricing, getOpus46CostTier |
| `../../utils/settings/settings.js` | updateSettingsForSource |

### 4.2 核心依赖详解

#### fastMode.ts (utils)
```typescript
// 状态检查
isFastModeEnabled(): boolean
isFastModeAvailable(): boolean
getFastModeUnavailableReason(): string | null
isFastModeSupportedByModel(modelSetting): boolean

// 运行时状态
getFastModeRuntimeState(): FastModeRuntimeState
clearFastModeCooldown(): void

// 模型相关
getFastModeModel(): string  // 'opus' 或 'opus[1m]'
FAST_MODE_MODEL_DISPLAY: 'Opus 4.6'

// 组织状态预取
prefetchFastModeStatus(): Promise<void>
```

#### AppState.tsx (state)
```typescript
// Hook 用于订阅状态
useAppState(selector): T
useSetAppState(): setState function

// Fast Mode 在 AppState 中的类型
fastMode?: boolean
mainLoopModel: ModelSetting
mainLoopModelForSession: ModelSetting | null
```

---

## 5. 依赖与外部交互

### 5.1 命令系统交互

**命令定义** (`src/commands/fast/index.ts`):
```typescript
const fast = {
  type: 'local-jsx',
  name: 'fast',
  description: 'Toggle fast mode (Opus 4.6 only)',
  availability: ['claude-ai', 'console'],  // 仅对 1P 用户可用
  isEnabled: () => isFastModeEnabled(),
  isHidden: () => !isFastModeEnabled(),
  argumentHint: '[on|off]',
  immediate: () => shouldInferenceConfigCommandBeImmediate(),
  load: () => import('./fast.js'),
} satisfies Command
```

**注册位置** (`src/commands.ts`):
```typescript
import fast from './commands/fast/index.js'
// ...
const COMMANDS = memoize((): Command[] => [
  // ...
  fast,
  // ...
])
```

### 5.2 设置系统交互

**设置键值**:
```typescript
// settings.json
{
  "fastMode": true,  // 用户启用 Fast Mode
  "fastModePerSessionOptIn": false  // 是否每次会话都需要确认
}
```

**更新设置**:
```typescript
updateSettingsForSource('userSettings', {
  fastMode: enable ? true : undefined  // undefined 表示删除该键
});
```

### 5.3 分析系统交互

**记录事件**:
```typescript
// 打开选择器时
logEvent('tengu_fast_mode_picker_shown', {
  unavailable_reason: unavailableReason ?? ''
});

// 切换 Fast Mode 时
logEvent('tengu_fast_mode_toggled', {
  enabled: enableFastMode,
  source: 'picker' | 'shortcut'
});
```

### 5.4 API 交互

**组织状态检查** (utils/fastMode.ts):
```typescript
// 调用内部 API 检查组织是否启用 Fast Mode
const endpoint = `${getOauthConfig().BASE_API_URL}/api/claude_code_penguin_mode`;
const response = await axios.get<FastModeResponse>(endpoint, { headers });
// response: { enabled: boolean, disabled_reason: FastModeDisabledReason | null }
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 风险 1: 网络检查失败
- **问题**: 组织状态检查可能因企业代理阻止而失败
- **缓解**: 提供 `CLAUDE_CODE_SKIP_FAST_MODE_NETWORK_ERRORS` 环境变量绕过
- **代码位置**: `utils/fastMode.ts:128`

#### 风险 2: 模型切换意外
- **问题**: 启用 Fast Mode 时自动切换模型可能让用户困惑
- **当前处理**: UI 显示 `model set to Opus 4.6` 提示

#### 风险 3: 冷却期用户体验
- **问题**: 冷却期内用户无法使用 Fast Mode，但界面仍显示开关
- **当前处理**: 显示冷却原因和重置时间

### 6.2 边界情况

| 场景 | 行为 |
|-----|------|
| Fast Mode 被组织禁用 | 显示禁用原因，允许关闭但不允许开启 |
| 处于冷却期 | 显示冷却状态和重置倒计时 |
| 当前模型不支持 | 自动切换模型并提示用户 |
| 网络错误 | 使用缓存状态或默认禁用 |
| 非 1P 用户 (Bedrock/Vertex) | 命令不可用 (availability 过滤) |
| SDK 模式 | 需要显式设置才能使用 |

### 6.3 改进建议

#### 建议 1: 增强冷却期提示
```typescript
// 当前仅显示文本，建议增加视觉区分
// 可考虑在 FastIcon 上增加动画或颜色变化
```

#### 建议 2: 模型切换确认
```typescript
// 当需要切换模型时，增加确认步骤
// 避免用户意外从当前模型切换
```

#### 建议 3: 离线模式支持
```typescript
// 增强离线状态下的降级处理
// 提供明确的离线使用指导
```

#### 建议 4: 测试覆盖
- 单元测试: 测试所有状态转换逻辑
- 集成测试: 测试与设置系统的集成
- E2E 测试: 测试完整用户流程

### 6.4 代码质量观察

#### 优点
1. **类型安全**: 使用 TypeScript 严格类型检查
2. **React Compiler**: 使用 React Compiler 优化渲染性能 (`_c` 缓存)
3. **键盘可访问**: 完整的键盘操作支持
4. **分析埋点**: 关键操作都有分析事件

#### 可改进点
1. **组件复杂度**: FastModePicker 组件逻辑较复杂，可考虑拆分
2. **硬编码字符串**: 部分提示文本硬编码，建议国际化
3. **错误处理**: 部分异步操作错误处理可更完善

---

## 7. 相关文件索引

### 核心文件
- `src/commands/fast/fast.tsx` - 本文件
- `src/commands/fast/index.ts` - 命令定义

### 依赖文件
- `src/utils/fastMode.ts` - Fast Mode 核心逻辑
- `src/utils/modelCost.ts` - 模型定价
- `src/utils/format.ts` - 格式化工具
- `src/utils/settings/settings.ts` - 设置管理
- `src/utils/immediateCommand.ts` - 即时命令判断

### 类型定义
- `src/types/command.ts` - 命令类型
- `src/state/AppStateStore.ts` - 应用状态类型
- `src/state/AppState.tsx` - 状态管理 Hook

### UI 组件
- `src/components/FastIcon.tsx` - Fast Mode 图标
- `src/components/design-system/Dialog.tsx` - 对话框组件
- `src/ink.ts` - Ink UI 组件

### 命令系统
- `src/commands.ts` - 命令注册中心
