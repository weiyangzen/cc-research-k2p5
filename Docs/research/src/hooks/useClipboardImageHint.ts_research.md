# useClipboardImageHint.ts 深度研究文档

## 场景与职责

`useClipboardImageHint` 是一个用户体验增强 Hook，负责在终端重新获得焦点且剪贴板中包含图像时，向用户显示粘贴提示。这解决了终端应用中用户可能不知道剪贴板有图像可粘贴的问题。

主要职责：
1. 监听终端焦点变化
2. 检测剪贴板中是否包含图像（macOS 专用）
3. 在适当时机显示粘贴提示通知
4. 防止提示过于频繁（冷却机制）

## 功能点目的

### 1. 焦点感知提示
- 只在终端**重新获得焦点**时检测（避免持续轮询）
- 使用 `lastFocusedRef` 追踪焦点状态变化

### 2. 智能冷却机制
- 30 秒冷却期防止提示过于频繁
- 8 秒通知超时后自动消失

### 3. 防抖处理
- 1 秒防抖延迟处理快速连续焦点变化
- 使用 `setTimeout` 和 `checkTimeoutRef` 管理

### 4. 平台限制
- 当前仅支持 macOS（`process.platform !== 'darwin'` 时返回 false）
- 使用 AppleScript 或原生 NSPasteboard API 检测图像

## 具体技术实现

### 关键流程

```
焦点变化处理流程:
│
├─► useEffect 监听 isFocused 变化
│   │
│   ├─► 如果 !enabled（图像粘贴未启用）→ 返回
│   │
│   ├─► 如果 !isFocused（失去焦点）→ 更新 ref，返回
│   │
│   ├─► 如果 wasFocused（已经是焦点状态）→ 返回
│   │   // 只在从非焦点变为焦点时触发
│   │
│   └─► 清除之前的待处理检查（如果有）
│
├─► 设置 1 秒防抖定时器
│   └─► 定时器回调:
│       │
│       ├─► 检查冷却期（30 秒）
│       │   └─ 如果距离上次提示 < 30 秒 → 返回
│       │
│       ├─► 异步检测剪贴板图像
│       │   └─ hasImageInClipboard()
│       │       ├─ 尝试原生 NSPasteboard API（如果启用）
│       │       └─ 回退到 AppleScript
│       │
│       └─► 如果有图像:
│           ├─ 更新 lastHintTimeRef
│           └─ 显示通知:
│               "Image in clipboard · Ctrl+V to paste"
│
└─► Cleanup: 组件卸载时清除定时器
```

### 核心数据结构

```typescript
// Hook 参数
interface UseClipboardImageHintParams {
  isFocused: boolean   // 终端是否获得焦点
  enabled: boolean     // 图像粘贴是否启用
}

// 常量配置
const NOTIFICATION_KEY = 'clipboard-image-hint'
const FOCUS_CHECK_DEBOUNCE_MS = 1000    // 防抖延迟
const HINT_COOLDOWN_MS = 30000          // 提示冷却期

// 内部 refs
const lastFocusedRef = useRef(isFocused)      // 上次焦点状态
const lastHintTimeRef = useRef(0)             // 上次提示时间戳
const checkTimeoutRef = useRef<NodeJS.Timeout | null>(null)  // 防抖定时器
```

### 关键代码路径

1. **Hook 入口**（lines 19-27）
   ```typescript
   export function useClipboardImageHint(
     isFocused: boolean,
     enabled: boolean,
   ): void {
     const { addNotification } = useNotifications()
     const lastFocusedRef = useRef(isFocused)
     const lastHintTimeRef = useRef(0)
     const checkTimeoutRef = useRef<NodeJS.Timeout | null>(null)
     // ...
   }
   ```

2. **Effect 主体**（lines 28-76）
   ```typescript
   useEffect(() => {
     // 检测焦点变化
     const wasFocused = lastFocusedRef.current
     lastFocusedRef.current = isFocused
     
     // 只在焦点获得时触发，且必须启用
     if (!enabled || !isFocused || wasFocused) return
     
     // 清除之前的待处理检查
     if (checkTimeoutRef.current) {
       clearTimeout(checkTimeoutRef.current)
     }
     
     // 设置防抖定时器
     checkTimeoutRef.current = setTimeout(
       async (checkTimeoutRef, lastHintTimeRef, addNotification) => {
         checkTimeoutRef.current = null
         
         // 冷却检查
         const now = Date.now()
         if (now - lastHintTimeRef.current < HINT_COOLDOWN_MS) return
         
         // 检测剪贴板图像
         if (await hasImageInClipboard()) {
           lastHintTimeRef.current = now
           addNotification({
             key: NOTIFICATION_KEY,
             text: `Image in clipboard · ${getShortcutDisplay('chat:imagePaste', 'Chat', 'ctrl+v')} to paste`,
             priority: 'immediate',
             timeoutMs: 8000,
           })
         }
       },
       FOCUS_CHECK_DEBOUNCE_MS,
       checkTimeoutRef,
       lastHintTimeRef,
       addNotification,
     )
     
     // Cleanup
     return () => {
       if (checkTimeoutRef.current) {
         clearTimeout(checkTimeoutRef.current)
         checkTimeoutRef.current = null
       }
     }
   }, [isFocused, enabled, addNotification])
   ```

3. **剪贴板图像检测**（来自 imagePaste.ts，lines 96-122）
   ```typescript
   export async function hasImageInClipboard(): Promise<boolean> {
     if (process.platform !== 'darwin') {
       return false  // 仅 macOS 支持
     }
     
     // 尝试原生 API
     if (feature('NATIVE_CLIPBOARD_IMAGE') && 
         getFeatureValue_CACHED_MAY_BE_STALE('tengu_collage_kaleidoscope', true)) {
       try {
         const { getNativeModule } = await import('image-processor-napi')
         const hasImage = getNativeModule()?.hasClipboardImage
         if (hasImage) return hasImage()
       } catch (e) {
         logError(e as Error)
       }
     }
     
     // 回退到 AppleScript
     const result = await execFileNoThrowWithCwd('osascript', [
       '-e', 'the clipboard as «class PNGf»'
     ])
     return result.code === 0
   }
   ```

## 依赖与外部交互

### 直接依赖模块

| 模块 | 用途 |
|------|------|
| `useNotifications` | 通知系统（显示粘贴提示） |
| `shortcutFormat.ts` | 获取快捷键显示文本（`getShortcutDisplay`） |
| `imagePaste.ts` | 剪贴板图像检测（`hasImageInClipboard`） |

### 依赖函数详解

```typescript
// src/utils/imagePaste.ts
hasImageInClipboard(): Promise<boolean>
// 检测剪贴板是否包含图像
// - macOS: 使用 NSPasteboard API 或 AppleScript
// - 其他平台: 返回 false

// src/keybindings/shortcutFormat.ts
getShortcutDisplay(action: string, context: string, fallback: string): string
// 获取快捷键的显示文本
// 例如: "ctrl+v" → "Ctrl+V"
```

### 调用方

- `src/components/TextInput.tsx` - 文本输入组件
- `src/components/VimTextInput.tsx` - Vim 文本输入组件

## 风险、边界与改进建议

### 已知风险

1. **平台限制**
   - 仅支持 macOS，Linux/Windows 用户无法使用此功能
   - 需要检测其他平台的剪贴板 API

2. **AppleScript 性能**
   - 回退到 AppleScript 的路径较慢（~1.5s）
   - 虽然使用防抖，但仍可能影响用户体验

3. **隐私考虑**
   - 每次焦点变化都检测剪贴板内容
   - 可能暴露敏感信息（虽然只检测是否有图像，不读取内容）

### 边界情况

1. **快速焦点切换**
   - 1 秒防抖处理快速焦点变化
   - 但如果用户在防抖期间粘贴图像，提示可能不必要地显示

2. **持续有图像**
   - 如果用户剪贴板长期有图像，每次获得焦点都会触发检测
   - 30 秒冷却期缓解此问题

3. **通知重叠**
   - 使用固定的 `NOTIFICATION_KEY`，新通知会替换旧通知
   - 这符合预期行为（避免堆叠重复提示）

4. **组件卸载**
   - Cleanup 函数清除定时器，防止内存泄漏
   - 但正在进行的 `hasImageInClipboard()` 调用无法取消

### 改进建议

1. **跨平台支持**
   ```typescript
   // Linux 支持（使用 xclip 或 wl-paste）
   if (process.platform === 'linux') {
     const result = await execFileNoThrowWithCwd('xclip', [
       '-selection', 'clipboard', '-t', 'TARGETS', '-o'
     ])
     return result.stdout.includes('image/')
   }
   
   // Windows 支持（使用 PowerShell）
   if (process.platform === 'win32') {
     // 使用 Get-Clipboard 检测图像
   }
   ```

2. **配置化参数**
   ```typescript
   // 允许用户自定义冷却期和防抖时间
   const {
     clipboardHintCooldownMs = 30000,
     clipboardHintDebounceMs = 1000
   } = getConfig()
   ```

3. **智能提示**
   ```typescript
   // 检测用户是否最近粘贴过图像，如果是则延长冷却期
   const lastPasteTime = getLastImagePasteTime()
   if (now - lastPasteTime < 60000) {
     // 用户知道如何粘贴，跳过提示
     return
   }
   ```

4. **可禁用**
   ```typescript
   // 添加配置选项完全禁用此功能
   if (getConfig().disableClipboardImageHint) return
   ```

5. **性能优化**
   ```typescript
   // 使用 Page Visibility API 替代焦点检测
   // 只在页面真正可见时检测
   document.addEventListener('visibilitychange', () => {
     if (document.visibilityState === 'visible') {
       checkClipboard()
     }
   })
   ```

6. **错误处理增强**
   ```typescript
   try {
     if (await hasImageInClipboard()) {
       // ...
     }
   } catch (error) {
     // 静默失败，不打扰用户
     logForDebugging('Clipboard check failed', error)
   }
   ```
