# PermissionMode.ts 研究文档

## 场景与职责

`PermissionMode.ts` 是 Claude Code 权限系统的核心模块，负责定义和管理不同的权限模式（Permission Mode）。权限模式决定了 Claude 在执行工具调用时的行为方式，从完全手动确认到自动执行不等。

该模块主要服务于以下场景：
- **模式切换 UI**：为 Shift+Tab 模式切换提供显示配置（标题、图标、颜色）
- **外部通信**：将内部权限模式映射为外部可理解的格式（如 SDK 通信）
- **模式验证**：验证模式字符串的有效性，处理从 CLI 参数或设置文件加载的模式
- **特性开关集成**：根据 `TRANSCRIPT_CLASSIFIER` 特性开关条件启用 `auto` 模式

## 功能点目的

### 1. 权限模式类型定义

模块定义了以下权限模式：

| 模式 | 用途 | 外部映射 | 显示特性 |
|------|------|----------|----------|
| `default` | 默认模式，需要用户确认 | `default` | 无图标，普通文本 |
| `plan` | 计划模式，暂停执行等待计划 | `plan` | ⏸ 暂停图标，planMode 颜色 |
| `acceptEdits` | 自动接受编辑操作 | `acceptEdits` | ⏵⏵ 图标，autoAccept 颜色 |
| `bypassPermissions` | 完全绕过权限检查 | `bypassPermissions` | ⏵⏵ 图标，error 颜色 |
| `dontAsk` | 不询问模式 | `dontAsk` | ⏵⏵ 图标，error 颜色 |
| `auto` | 自动模式（ANT-ONLY，特性开关控制） | `default` | ⏵⏵ 图标，warning 颜色 |

### 2. 模式配置系统

`PERMISSION_MODE_CONFIG` 为每个模式提供统一的配置：
- `title`: 完整显示标题
- `shortTitle`: 简短标题（用于紧凑显示）
- `symbol`: 图标符号
- `color`: 颜色主题键
- `external`: 外部模式名称（用于 SDK 通信）

### 3. 外部模式兼容性

`isExternalPermissionMode` 类型守卫确保外部用户（非 `ant` 用户类型）无法使用 `auto` 和 `bubble` 模式，这是安全隔离的重要机制。

## 具体技术实现

### 关键数据结构

```typescript
type ModeColorKey = 'text' | 'planMode' | 'permission' | 'autoAccept' | 'error' | 'warning'

type PermissionModeConfig = {
  title: string
  shortTitle: string
  symbol: string
  color: ModeColorKey
  external: ExternalPermissionMode
}
```

### 懒加载 Schema

```typescript
export const permissionModeSchema = lazySchema(() => z.enum(PERMISSION_MODES))
export const externalPermissionModeSchema = lazySchema(() =>
  z.enum(EXTERNAL_PERMISSION_MODES),
)
```

使用 `lazySchema` 延迟加载 Zod schema，避免循环依赖问题。

### 模式转换函数

```typescript
// 从字符串解析模式，无效时回退到 'default'
export function permissionModeFromString(str: string): PermissionMode

// 转换为外部模式（auto → default）
export function toExternalPermissionMode(mode: PermissionMode): ExternalPermissionMode

// 获取模式显示配置
export function permissionModeTitle(mode: PermissionMode): string
export function permissionModeShortTitle(mode: PermissionMode): string
export function permissionModeSymbol(mode: PermissionMode): string
export function getModeColor(mode: PermissionMode): ModeColorKey
```

## 关键代码路径与文件引用

### 类型来源
- `src/types/permissions.ts`: 权限模式类型的权威定义（为打破循环依赖而提取）
- `src/constants/figures.ts`: `PAUSE_ICON` 常量定义

### 主要调用方

| 调用方 | 用途 |
|--------|------|
| `src/utils/permissions/permissionSetup.ts` | `permissionModeFromString`, `toExternalPermissionMode` |
| `src/utils/permissions/PermissionUpdateSchema.ts` | `externalPermissionModeSchema` |
| `src/utils/permissions/permissions.ts` | `permissionModeTitle` |
| `src/components/PermissionModeSelector.tsx` | `permissionModeShortTitle`, `permissionModeSymbol`, `getModeColor` |
| `src/components/PermissionPrompt.tsx` | `permissionModeTitle` |

### 依赖关系

```
PermissionMode.ts
├── src/types/permissions.ts (类型定义)
├── src/constants/figures.ts (PAUSE_ICON)
└── src/utils/lazySchema.ts (懒加载 schema 工具)
```

## 依赖与外部交互

### 特性开关

模块使用 `bun:bundle` 的 `feature()` 函数检查 `TRANSCRIPT_CLASSIFIER` 特性：

```typescript
...(feature('TRANSCRIPT_CLASSIFIER')
  ? {
      auto: {
        title: 'Auto mode',
        shortTitle: 'Auto',
        symbol: '⏵⏵',
        color: 'warning' as ModeColorKey,
        external: 'default' as ExternalPermissionMode,
      },
    }
  : {}),
```

### 用户类型检查

`isExternalPermissionMode` 检查 `process.env.USER_TYPE` 以确定是否允许 `auto` 模式：

```typescript
if (process.env.USER_TYPE !== 'ant') {
  return true  // 外部用户，auto 被排除
}
return mode !== 'auto' && mode !== 'bubble'
```

## 风险、边界与改进建议

### 已知风险

1. **硬编码颜色键**：`ModeColorKey` 是硬编码的字符串字面量，与主题系统耦合，如果主题系统添加新颜色需要同步更新

2. **auto 模式条件复杂**：`auto` 模式的可用性取决于多个因素：
   - `TRANSCRIPT_CLASSIFIER` 特性开关
   - `USER_TYPE === 'ant'`
   - GrowthBook gate 配置
   - 模型支持（`modelSupportsAutoMode`）
   这些检查分散在不同模块，可能导致不一致

3. **外部模式映射的潜在混淆**：`auto` 映射到 `external: 'default'` 可能在 SDK 通信中造成语义混淆

### 边界情况

1. **无效模式字符串**：`permissionModeFromString` 对无效输入回退到 `'default'`，这可能隐藏配置错误

2. **部分配置**：`getModeConfig` 使用 `PERMISSION_MODE_CONFIG[mode] ?? PERMISSION_MODE_CONFIG.default!`，确保总有回退

3. **空值处理**：`isDefaultMode` 处理 `undefined` 输入：`mode === 'default' || mode === undefined`

### 改进建议

1. **集中模式可用性检查**：将分散在各处的 `auto` 模式可用性检查（特性开关、用户类型、GrowthBook、模型支持）集中到本模块

2. **模式验证增强**：考虑在 `permissionModeFromString` 中添加日志警告，当发生回退时通知用户

3. **类型安全改进**：考虑使用更严格的类型来区分内部和外部模式，而非运行时检查

4. **配置外部化**：将 `PERMISSION_MODE_CONFIG` 移到配置文件中，便于非代码调整

5. **文档完善**：添加 JSDoc 说明每种模式的具体行为差异，特别是 `acceptEdits` 和 `auto` 的区别
