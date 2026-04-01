# ModelPicker.tsx 研究文档

## 场景与职责

`ModelPicker.tsx` 是 Claude Code CLI 的模型选择组件，负责提供一个交互式的模型选择界面。该组件在以下场景中使用：

1. **用户执行 `/model` 命令**：打开交互式模型选择器
2. **配置向导**：Assistant 安装向导中的模型选择步骤
3. **设置界面**：`/config` 命令中的模型配置

该组件的核心职责包括：
- 展示可用的 Claude 模型列表（根据用户订阅类型动态变化）
- 支持模型选择并持久化到用户设置
- 支持 effort 级别（low/medium/high/max）的选择和切换
- 与 Fast Mode 功能集成，显示相关提示
- 提供键盘导航和快捷键支持

## 功能点目的

### 1. 模型选择功能
- 展示基于用户订阅类型的模型选项（Max/Team Premium 用户看到 Opus 作为默认，其他用户看到 Sonnet）
- 支持 1M 上下文窗口的模型变体（带 `[1m]` 后缀）
- 支持自定义模型选项（通过环境变量配置）
- 保留当前使用的模型在选项列表中（即使不在标准选项中）

### 2. Effort 级别控制
- 支持四个 effort 级别：low、medium、high、max
- 仅特定模型支持 effort 参数（Claude 4.6 系列的 Opus 和 Sonnet）
- 仅 Opus 4.6 支持 max effort 级别
- 使用左右箭头键调整 effort 级别

### 3. Fast Mode 集成
- 检测 Fast Mode 是否启用和可用
- 在切换模型时自动处理 Fast Mode 状态
- 显示 Fast Mode 相关提示信息

### 4. 设置持久化
- 支持将选择的模型和 effort 级别保存到用户设置
- 支持跳过设置写入（用于 Assistant 安装向导）

## 具体技术实现

### 关键数据结构

```typescript
// Props 定义
export type Props = {
  initial: string | null;                    // 初始模型值
  sessionModel?: ModelSetting;               // 会话级模型覆盖
  onSelect: (model: string | null, effort: EffortLevel | undefined) => void;
  onCancel?: () => void;
  isStandaloneCommand?: boolean;             // 是否作为独立命令运行
  showFastModeNotice?: boolean;              // 是否显示 Fast Mode 提示
  headerText?: string;                       // 自定义头部文本
  skipSettingsWrite?: boolean;               // 跳过设置写入
};

// 内部状态
const NO_PREFERENCE = '__NO_PREFERENCE__';   // 表示使用默认模型的特殊值
```

### 关键流程

#### 1. 模型选项构建流程
```typescript
// 1. 获取基础模型选项（根据 Fast Mode 状态）
const modelOptions = getModelOptions(isFastMode);

// 2. 如果初始模型不在选项中，添加为自定义选项
const optionsWithInitial = initial !== null && !modelOptions.some(...)
  ? [...modelOptions, { value: initial, label: modelDisplayString(initial), description: "Current model" }]
  : modelOptions;

// 3. 转换选项格式，将 null 映射为 NO_PREFERENCE
const selectOptions = optionsWithInitial.map(opt => ({
  ...opt,
  value: opt.value === null ? NO_PREFERENCE : opt.value
}));
```

#### 2. Effort 级别处理流程
```typescript
// 获取当前聚焦模型的 effort 支持情况
const focusedSupportsEffort = focusedModel ? modelSupportsEffort(focusedModel) : false;
const focusedSupportsMax = focusedModel ? modelSupportsMaxEffort(focusedModel) : false;

// 获取默认 effort 级别
const focusedDefaultEffort = getDefaultEffortLevelForOption(focusedValue);

// 处理 effort 级别切换（带循环）
function cycleEffortLevel(current: EffortLevel, direction: 'left' | 'right', includeMax: boolean): EffortLevel {
  const levels: EffortLevel[] = includeMax ? ['low', 'medium', 'high', 'max'] : ['low', 'medium', 'high'];
  const idx = levels.indexOf(current);
  const currentIndex = idx !== -1 ? idx : levels.indexOf('high');
  if (direction === 'right') {
    return levels[(currentIndex + 1) % levels.length]!;
  } else {
    return levels[(currentIndex - 1 + levels.length) % levels.length]!;
  }
}
```

#### 3. 选择处理流程
```typescript
const handleSelect = (value) => {
  // 1. 记录分析事件
  logEvent("tengu_model_command_menu_effort", { effort });

  // 2. 持久化 effort 级别（除非 skipSettingsWrite）
  if (!skipSettingsWrite) {
    const effortLevel = resolvePickerEffortPersistence(...);
    const persistable = toPersistableEffort(effortLevel);
    if (persistable !== undefined) {
      updateSettingsForSource("userSettings", { effortLevel: persistable });
    }
    setAppState(prev => ({ ...prev, effortValue: effortLevel }));
  }

  // 3. 解析选择的模型
  const selectedModel = resolveOptionModel(value);
  const selectedEffort = hasToggledEffort && selectedModel && modelSupportsEffort(selectedModel) 
    ? effort 
    : undefined;

  // 4. 调用 onSelect 回调
  onSelect(value === NO_PREFERENCE ? null : value, selectedEffort);
};
```

### 依赖工具函数

| 函数 | 来源 | 用途 |
|------|------|------|
| `getModelOptions` | `src/utils/model/modelOptions.ts` | 获取基于用户类型的模型选项列表 |
| `modelSupportsEffort` | `src/utils/effort.ts` | 检查模型是否支持 effort 参数 |
| `modelSupportsMaxEffort` | `src/utils/effort.ts` | 检查模型是否支持 max effort |
| `getDefaultEffortForModel` | `src/utils/effort.ts` | 获取模型的默认 effort 级别 |
| `resolvePickerEffortPersistence` | `src/utils/effort.ts` | 决定是否持久化 effort 选择 |
| `parseUserSpecifiedModel` | `src/utils/model/model.ts` | 解析用户指定的模型（处理别名） |
| `isFastModeEnabled` / `isFastModeAvailable` | `src/utils/fastMode.ts` | Fast Mode 状态检查 |

## 关键代码路径与文件引用

### 组件入口
- **文件**: `src/components/ModelPicker.tsx`
- **导出**: `ModelPicker` 组件, `Props` 类型

### 调用方
- `src/commands/model/model.tsx`: `/model` 命令实现，使用 `ModelPickerWrapper` 包装组件
- `src/components/Settings/Config.tsx`: 配置界面中的模型选择

### 依赖文件
```
src/components/ModelPicker.tsx
├── src/utils/model/model.ts          # 模型解析和默认模型获取
├── src/utils/model/modelOptions.ts   # 模型选项生成
├── src/utils/effort.ts               # Effort 级别处理
├── src/utils/fastMode.ts             # Fast Mode 状态检查
├── src/utils/settings/settings.ts    # 设置读写
├── src/state/AppState.ts             # 应用状态管理
├── src/keybindings/useKeybinding.ts  # 键盘绑定
├── src/components/CustomSelect/index.tsx  # 选择器 UI
├── src/components/EffortIndicator.tsx     # Effort 指示器
└── src/services/analytics/index.ts   # 分析事件
```

### 键盘快捷键
- `←` / `→`: 调整 effort 级别（在支持 effort 的模型上）
- `Enter`: 确认选择
- `Esc`: 取消选择

## 依赖与外部交互

### React 依赖
- `useState`: 管理组件本地状态（focusedValue, effort, hasToggledEffort）
- `useCallback`: 缓存事件处理函数
- `useMemo`: 缓存计算值（modelOptions, selectOptions 等）
- React Compiler 缓存 (`$` 数组): 用于优化渲染性能

### 状态管理
- `useAppState`: 读取全局应用状态（isFastMode, effortValue）
- `useSetAppState`: 更新全局应用状态

### 键盘绑定
- `useKeybindings`: 注册 effort 调整快捷键
- `useExitOnCtrlCDWithKeybindings`: 处理 Ctrl+C/D 退出

### 分析事件
- `tengu_model_command_menu_effort`: 记录 effort 选择
- `tengu_model_command_menu`: 记录模型选择（在调用方中）

## 风险、边界与改进建议

### 风险点

1. **模型选项缓存问题**
   - `getModelOptions` 的结果在 Fast Mode 状态变化时可能过时
   - 组件依赖 `isFastMode` 状态重新计算选项，但缓存逻辑复杂

2. **Effort 级别降级逻辑**
   - 当用户从支持 max effort 的模型切换到不支持的模型时，effort 会自动降级为 high
   - 这种降级可能在用户不知情的情况下发生

3. **设置持久化边界**
   - `skipSettingsWrite` 属性用于 Assistant 安装向导，确保模型选择不会泄漏到全局设置
   - 如果该属性使用不当，可能导致设置污染

4. **React Compiler 缓存**
   - 组件使用 React Compiler 生成的缓存数组 (`$`)
   - 缓存依赖项较多，维护复杂度高

### 边界情况

1. **初始模型不在选项中**
   - 组件会自动将当前模型添加到选项列表
   - 显示为 "Current model" 描述

2. **模型别名解析**
   - `resolveOptionModel` 函数处理 `NO_PREFERENCE` 和实际模型值
   - 别名（如 'opus', 'sonnet'）会被解析为实际模型 ID

3. **Effort 级别回退**
   - 如果当前 effort 是 'max' 但新模型不支持，会降级为 'high'
   - `displayEffort` 变量处理这种降级显示

### 改进建议

1. **简化缓存逻辑**
   - 考虑使用 React 标准 hooks 替代 Compiler 生成的缓存，提高可维护性
   - 或者添加更清晰的注释说明缓存数组的用途

2. **提取 Effort 逻辑**
   - 将 effort 相关的状态管理和逻辑提取到自定义 hook 中
   - 减少主组件的复杂度

3. **增强类型安全**
   - `resolveOptionModel` 返回 `string | undefined`，但后续使用处缺乏空值检查
   - 建议添加更严格的类型约束

4. **优化模型选项生成**
   - `getModelOptions` 函数较长，包含大量条件分支
   - 考虑按用户类型拆分为独立的选项生成函数

5. **改进键盘导航**
   - 当前 effort 调整仅在聚焦时可用，考虑添加全局快捷键支持
   - 添加 effort 级别的视觉反馈，帮助用户理解当前设置
