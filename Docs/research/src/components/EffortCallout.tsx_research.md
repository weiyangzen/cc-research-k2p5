# EffortCallout.tsx 研究文档

## 场景与职责

`EffortCallout.tsx` 是 Claude Code CLI 中用于向用户展示 Effort（努力程度）设置提示的 React 组件。该组件主要面向使用 Opus 4.6 模型的用户，在用户启动时弹出一个对话框，推荐用户选择合适的 effort 级别（low/medium/high）。

### 核心职责
1. **用户引导**：向用户解释 effort 级别的概念，并推荐 medium effort 作为 Opus 4.6 的默认设置
2. **配置持久化**：将用户的选择保存到全局配置中
3. **用户分层展示**：根据用户的订阅类型（Pro/Max/Team）决定是否显示提示
4. **自动关闭**：30秒后自动关闭对话框

## 功能点目的

### 1. Effort 级别选择器
提供三个 effort 级别选项：
- **Medium (recommended)**：平衡速度和智能，推荐用于大多数任务
- **High**：全面的实现，包含广泛的测试和文档
- **Low**：快速、直接的实现，开销最小

### 2. 用户分层逻辑
根据订阅类型和配置决定是否显示提示：
- **Pro 用户**：如果已经看过 v1 版本（effortCalloutDismissed），则不再显示 v2
- **Max/Team 用户**：当 `tengu_grey_step2` 配置启用时显示
- **新用户**（numStartups <= 1）：自动标记为已关闭，不显示提示
- **其他用户**（免费层、API key 用户）：不在目标范围内

### 3. 配置持久化
- 使用 `saveGlobalConfig` 保存 `effortCalloutV2Dismissed` 状态
- 通过 `updateSettingsForSource` 保存用户选择的 effort 级别

## 具体技术实现

### 关键数据结构

```typescript
type EffortCalloutSelection = EffortLevel | undefined | 'dismiss';

type Props = {
  model: string;
  onDone: (selection: EffortCalloutSelection) => void;
};
```

### 核心流程

1. **初始化**：
   - 获取默认 effort 配置（`getOpusDefaultEffortConfig`）
   - 计算当前模型的默认 effort 级别

2. **自动关闭机制**：
   ```typescript
   const AUTO_DISMISS_MS = 30_000;
   useEffect(() => {
     const timeoutId = setTimeout(handleCancel, AUTO_DISMISS_MS);
     return () => clearTimeout(timeoutId);
   }, [handleCancel]);
   ```

3. **用户选择处理**：
   ```typescript
   const handleSelect = useCallback((value: EffortLevel) => {
     const effortLevel = value === defaultLevel ? undefined : value;
     updateSettingsForSource("userSettings", {
       effortLevel: toPersistableEffort(effortLevel)
     });
     onDoneRef.current(value);
   }, [defaultLevel]);
   ```

4. **显示判断逻辑**（`shouldShowEffortCallout`）：
   - 仅对 Opus 4.6 模型显示
   - 检查 `effortCalloutV2Dismissed` 配置
   - 根据订阅类型和配置决定是否显示

### 子组件

1. **EffortIndicatorSymbol**：渲染 effort 级别的符号（○/◐/●）
2. **EffortOptionLabel**：渲染选项标签，包含符号和文本描述

## 关键代码路径与文件引用

### 内部依赖
- `src/components/CustomSelect/select.tsx`：选择器组件
- `src/components/permissions/PermissionDialog.tsx`：权限对话框容器
- `src/components/EffortIndicator.ts`：effort 符号映射

### 工具函数依赖
- `src/utils/effort.ts`：effort 级别相关工具函数
  - `convertEffortValueToLevel`：转换 effort 值到级别
  - `getDefaultEffortForModel`：获取模型的默认 effort
  - `getOpusDefaultEffortConfig`：获取 Opus 默认 effort 配置
  - `toPersistableEffort`：转换为可持久化的 effort 值
- `src/utils/auth.ts`：用户订阅类型检测
  - `isMaxSubscriber`
  - `isProSubscriber`
  - `isTeamSubscriber`
- `src/utils/config.ts`：配置读写
  - `getGlobalConfig`
  - `saveGlobalConfig`
- `src/utils/model/model.ts`：模型解析
  - `parseUserSpecifiedModel`
- `src/utils/settings/settings.ts`：设置更新
  - `updateSettingsForSource`

### 样式依赖
- `src/ink.js`：Ink 渲染器的 Box 和 Text 组件

## 依赖与外部交互

### 配置系统交互
- 读取 `numStartups`：判断新用户
- 读取 `effortCalloutDismissed`：判断 v1 是否已关闭
- 读取 `effortCalloutV2Dismissed`：判断 v2 是否已关闭
- 写入 `effortCalloutV2Dismissed`：标记为已关闭

### GrowthBook 配置
- `tengu_grey_step2`：控制 Max/Team 用户是否看到提示
  - `enabled`：是否启用
  - `dialogTitle`：对话框标题
  - `dialogDescription`：对话框描述

### 订阅服务交互
通过 `src/utils/auth.ts` 检测用户订阅类型，决定提示的显示策略。

## 风险、边界与改进建议

### 潜在风险

1. **配置漂移**：`shouldShowEffortCallout` 函数在多处调用，需要确保判断逻辑一致
2. **用户体验**：30秒自动关闭可能过短，用户可能来不及阅读说明
3. **订阅类型误判**：如果订阅检测失败，可能导致提示显示给错误的用户群体

### 边界情况

1. **模型字符串匹配**：仅检查 `opus-4-6`，未来新模型需要更新
2. **新用户判断**：`numStartups <= 1` 的判断可能在某些场景下不准确
3. **配置并发**：如果用户在多个会话中同时操作，可能导致配置覆盖

### 改进建议

1. **增加动画提示**：在自动关闭前提供视觉倒计时提示
2. **A/B 测试支持**：当前配置支持 GrowthBook，可以考虑增加更多变体测试
3. **本地化支持**：当前文本硬编码，未来需要支持多语言
4. **可访问性**：增加键盘导航和屏幕阅读器支持
5. **测试覆盖**：建议增加单元测试覆盖 `shouldShowEffortCallout` 的各种场景

### 代码质量

1. **React Compiler**：代码使用了 React Compiler 优化（`_c` 函数），需要注意缓存依赖的正确性
2. **类型安全**：Props 和状态类型定义清晰，但部分回调函数使用了 `useRef` 模式，需要注意闭包问题
