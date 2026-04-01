# modifiers.ts 深度研究文档

## 场景与职责

`modifiers.ts` 是 Claude Code 中用于**检测 macOS 修饰键（Modifier Keys）状态**的轻量级工具模块。它提供了在运行时检测用户是否按下了特定修饰键（如 Shift、Command、Control、Option）的能力。

### 核心职责
1. **修饰键状态检测**：同步检测特定修饰键是否被按下
2. **模块预加载**：提供预加载机制减少首次调用延迟
3. **跨平台兼容**：非 macOS 平台安全降级返回 false

### 使用场景
- 快捷键组合检测
- 鼠标/键盘事件修饰键状态判断
- 特殊交互模式触发（如 Shift+点击）

---

## 功能点目的

### 1. 修饰键类型定义

支持四种标准 macOS 修饰键：
- `shift` - Shift 键
- `command` - Command (⌘) 键
- `control` - Control 键
- `option` - Option (⌥) 键

### 2. 预加载机制

```typescript
let prewarmed = false

export function prewarmModifiers(): void {
  if (prewarmed || process.platform !== 'darwin') {
    return
  }
  prewarmed = true
  try {
    const { prewarm } = require('modifiers-napi') as { prewarm: () => void }
    prewarm()
  } catch {
    // Ignore errors during prewarm
  }
}
```

**目的**：提前加载原生模块，避免首次调用时的延迟。

### 3. 同步状态检测

```typescript
export function isModifierPressed(modifier: ModifierKey): boolean {
  if (process.platform !== 'darwin') {
    return false
  }
  const { isModifierPressed: nativeIsModifierPressed } =
    require('modifiers-napi') as { isModifierPressed: (m: string) => boolean }
  return nativeIsModifierPressed(modifier)
}
```

**特点**：
- 动态 `require` 避免在模块加载时初始化原生模块
- 非 macOS 平台直接返回 `false`
- 同步调用，立即返回结果

---

## 具体技术实现

### 原生模块集成

```typescript
// 动态加载避免顶层依赖
const { isModifierPressed } = require('modifiers-napi')
```

**设计决策**：
- 使用 `require` 而非 `import`：条件加载，非 macOS 平台不加载
- 禁用 ESLint 规则：`@typescript-eslint/no-require-imports`

### 跨平台处理

```typescript
if (process.platform !== 'darwin') {
  return false  // 非 macOS 直接返回 false
}
```

**平台检测**：
- `darwin` - macOS
- `win32` - Windows
- `linux` - Linux

---

## 关键代码路径与文件引用

### 内部依赖

| 导入 | 说明 |
|-----|------|
| `modifiers-napi` | 原生 Node.js 模块，提供底层修饰键检测 |

### 外部调用方

| 调用方 | 用途 |
|-------|------|
| `src/hooks/useTextInput.ts` | 文本输入时的修饰键检测 |

---

## 依赖与外部交互

### 运行时依赖

1. **modifiers-napi**：原生 Node.js 扩展模块
   - 提供 `prewarm()` 和 `isModifierPressed()` 函数
   - 仅在 macOS 平台可用

### 平台限制

| 平台 | 行为 |
|-----|------|
| macOS (`darwin`) | 正常调用原生模块 |
| Windows (`win32`) | 返回 `false` |
| Linux (`linux`) | 返回 `false` |

---

## 风险、边界与改进建议

### 已知风险

1. **原生模块依赖**
   - 依赖 `modifiers-napi` 原生模块
   - 如果模块未安装或加载失败，功能将不可用
   - 当前实现静默捕获错误，可能导致调试困难

2. **仅支持 macOS**
   - Windows 和 Linux 用户无法使用此功能
   - 跨平台应用需要考虑替代方案

3. **同步调用限制**
   - 原生调用是同步的，可能阻塞事件循环
   - 虽然检测很快，但在高频调用场景需要注意

### 边界条件

| 场景 | 处理 |
|------|------|
| 非 macOS 平台 | 直接返回 `false` |
| 原生模块加载失败 | 静默忽略（prewarm）/ 抛出异常（isModifierPressed） |
| 无效修饰键名称 | 依赖原生模块处理 |

### 改进建议

1. **错误处理增强**
   ```typescript
   // 建议添加错误日志
   try {
     const { prewarm } = require('modifiers-napi')
     prewarm()
   } catch (error) {
     logForDebugging(`Failed to prewarm modifiers: ${error}`)
   }
   ```

2. **跨平台抽象**
   - 为 Windows/Linux 提供替代实现
   - 使用条件编译或可选依赖

3. **异步支持**
   - 考虑提供异步 API 避免阻塞
   - 适用于高频检测场景

4. **类型安全**
   - 为 `modifiers-napi` 添加 TypeScript 类型定义
   - 当前使用内联类型断言

### 维护注意事项

1. **原生模块版本**：确保 `modifiers-napi` 版本兼容性
2. **Apple Silicon**：验证在 ARM64 架构上的正常工作
3. **macOS 版本**：测试不同 macOS 版本的兼容性
