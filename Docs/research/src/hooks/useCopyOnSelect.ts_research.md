# useCopyOnSelect.ts 深度研究文档

## 场景与职责

`useCopyOnSelect` 是一个终端用户体验增强 Hook，实现类似 iTerm2 的"选中即复制"功能。当用户在终端中完成选择（鼠标释放或多击选择）时，自动将选中的文本复制到剪贴板。

主要职责：
1. 监听 Ink 选择状态的变化
2. 在选择完成（`isDragging=false` 且有选择内容）时自动复制
3. 防止重复复制（使用 `copiedRef` 标记）
4. 支持可选的复制回调（用于显示提示）

`useSelectionBgColor` 是配套 Hook，负责将主题的选择背景色同步到 Ink 的 StylePool。

## 功能点目的

### 1. 选中即复制
- 模仿 iTerm2 的经典功能
- 解决终端中 `cmd+c` 无法复制的问题（因为鼠标追踪禁用了原生选择）

### 2. 智能触发检测
- **拖拽选择**: 鼠标按下并拖动后释放（`isDragging` 从 true 变为 false）
- **多击选择**: 双击选词、三击选行（多击期间 `isDragging=true`，完成后为 false）
- 使用 `copiedRef` 防止同一选择触发多次复制

### 3. 配置支持
- 通过全局配置 `copyOnSelect` 控制开关
- 默认启用（macOS 用户期望的行为）

### 4. 主题同步
- `useSelectionBgColor` 将主题的选择背景色应用到 Ink
- 支持主题切换时实时更新

## 具体技术实现

### 关键流程

```
选择复制流程:
│
├─► useEffect 设置订阅
│   └─► selection.subscribe(callback)
│
├─► 选择状态变化回调:
│   │
│   ├─► 获取当前选择状态
│   │   ├─ selection.getState()
│   │   └─ selection.hasSelection()
│   │
│   ├─► 如果 isDragging=true:
│   │   └─► copiedRef.current = false  // 重置标记，准备新复制
│   │   └─► 返回（等待拖拽完成）
│   │
│   ├─► 如果没有选择内容:
│   │   └─► copiedRef.current = false  // 重置标记
│   │   └─► 返回
│   │
│   ├─► 如果 copiedRef.current=true:
│   │   └─► 返回（已复制过，防止重复）
│   │
│   ├─► 检查配置:
│   │   └─ getGlobalConfig().copyOnSelect ?? true
│   │
│   ├─► 执行复制:
│   │   └─ text = selection.copySelectionNoClear()
│   │
│   ├─► 如果 text 为空或仅空白:
│   │   └─► copiedRef.current = true  // 标记为已处理
│   │   └─► 返回（不调用回调）
│   │
│   └─► 复制成功:
│       ├─ copiedRef.current = true
│       └─ onCopiedRef.current?.(text)  // 调用回调（如显示提示）
│
└─► Cleanup: 取消订阅

主题同步流程 (useSelectionBgColor):
│
├─► useTheme() 获取当前主题
│
└─► useEffect 设置选择背景色:
    └─► selection.setSelectionBgColor(getTheme(themeName).selectionBg)
```

### 核心数据结构

```typescript
// useCopyOnSelect 参数
interface UseCopyOnSelectParams {
  selection: Selection      // Ink 选择对象
  isActive: boolean         // 是否激活
  onCopied?: (text: string) => void  // 可选回调
}

// Selection 类型（来自 Ink）
type Selection = {
  subscribe(callback: () => void): () => void  // 订阅变化
  getState(): SelectionState | null            // 获取状态
  hasSelection(): boolean                      // 是否有选择
  copySelectionNoClear(): string               // 复制（不清除选择）
  setSelectionBgColor(color: string): void     // 设置背景色
}

interface SelectionState {
  isDragging: boolean      // 是否正在拖拽
  // ... 其他选择状态
}
```

### 关键代码路径

1. **useCopyOnSelect**（lines 26-83）
   ```typescript
   export function useCopyOnSelect(
     selection: Selection,
     isActive: boolean,
     onCopied?: (text: string) => void,
   ): void {
     const copiedRef = useRef(false)
     const onCopiedRef = useRef(onCopied)
     onCopiedRef.current = onCopied
     
     useEffect(() => {
       if (!isActive) return
       
       const unsubscribe = selection.subscribe(() => {
         const sel = selection.getState()
         const has = selection.hasSelection()
         
         // 拖拽中 - 重置标记
         if (sel?.isDragging) {
           copiedRef.current = false
           return
         }
         
         // 无选择 - 重置标记
         if (!has) {
           copiedRef.current = false
           return
         }
         
         // 已复制过 - 跳过
         if (copiedRef.current) return
         
         // 检查配置
         const enabled = getGlobalConfig().copyOnSelect ?? true
         if (!enabled) return
         
         // 执行复制
         const text = selection.copySelectionNoClear()
         if (!text || !text.trim()) {
           copiedRef.current = true
           return
         }
         
         copiedRef.current = true
         onCopiedRef.current?.(text)
       })
       
       return unsubscribe
     }, [isActive, selection])
   }
   ```

2. **useSelectionBgColor**（lines 93-98）
   ```typescript
   export function useSelectionBgColor(selection: Selection): void {
     const [themeName] = useTheme()
     useEffect(() => {
       selection.setSelectionBgColor(getTheme(themeName).selectionBg)
     }, [selection, themeName])
   }
   ```

## 依赖与外部交互

### 直接依赖模块

| 模块 | 用途 |
|------|------|
| `ThemeProvider.js` | 获取当前主题名称 |
| `use-selection.js` | Ink 选择 Hook 类型定义 |
| `config.ts` | 全局配置（`getGlobalConfig`） |
| `theme.ts` | 主题解析（`getTheme`） |

### Ink 选择系统

```typescript
// Ink 选择对象（来自 ink/hooks/use-selection.js）
interface InkSelection {
  // 订阅选择变化
  subscribe(callback: () => void): () => void
  
  // 获取当前状态
  getState(): { isDragging: boolean; start: Position; end: Position } | null
  
  // 检查是否有选择
  hasSelection(): boolean
  
  // 复制选择内容（不清除选择）
  copySelectionNoClear(): string
  
  // 设置选择背景色
  setSelectionBgColor(color: string): void
}
```

### 调用方

- `src/ink/selection.ts` - Ink 选择系统（提供 selection 对象）
- `src/components/ScrollKeybindingHandler.tsx` - 滚动快捷键处理器

## 风险、边界与改进建议

### 已知风险

1. **平台差异**
   - 该功能主要针对 macOS 设计（iTerm2 风格）
   - Windows/Linux 用户可能不习惯此行为

2. **剪贴板权限**
   - 某些环境可能限制剪贴板访问
   - 没有错误处理机制

3. **大文本复制**
   - 选择大量文本时会全部复制到剪贴板
   - 可能导致性能问题或剪贴板溢出

### 边界情况

1. **快速连续选择**
   - 如果用户快速选择不同区域，`copiedRef` 正确重置
   - 每次新的拖拽都会重置标记

2. **空白内容选择**
   - 多击空白行会选择换行符
   - `!text.trim()` 检查防止复制纯空白内容

3. **配置热更新**
   - `getGlobalConfig().copyOnSelect` 在每次回调时读取
   - 配置变化立即生效，无需重新订阅

4. **onCopied 引用稳定性**
   - 使用 `onCopiedRef` 存储回调引用
   - 避免 effect 因回调引用变化而重新订阅

5. **alt-screen 限制**
   - 注释说明只在 alt-screen 模式下工作
   - 非 alt-screen 模式下原生终端处理选择

### 改进建议

1. **添加错误处理**
   ```typescript
   try {
     const text = selection.copySelectionNoClear()
     // ...
   } catch (error) {
     logForDebugging('Copy on select failed:', error)
   }
   ```

2. **大小限制**
   ```typescript
   const MAX_COPY_SIZE = 100000  // 100KB
   const text = selection.copySelectionNoClear()
   if (text.length > MAX_COPY_SIZE) {
     logForDebugging('Selection too large, skipping auto-copy')
     copiedRef.current = true
     return
   }
   ```

3. **平台检测**
   ```typescript
   // 非 macOS 默认禁用
   const defaultEnabled = process.platform === 'darwin'
   const enabled = getGlobalConfig().copyOnSelect ?? defaultEnabled
   ```

4. **复制反馈配置**
   ```typescript
   // 允许配置是否显示复制提示
   const showToast = getGlobalConfig().copyOnSelectToast ?? true
   if (showToast) {
     onCopiedRef.current?.(text)
   }
   ```

5. **多格式支持**
   ```typescript
   // 如果选择包含富文本，尝试复制多种格式
   if (selection.copySelectionHTML) {
     const html = selection.copySelectionHTML()
     // 写入剪贴板时同时提供 text 和 html
   }
   ```

6. **分析跟踪**
   ```typescript
   // 记录复制事件用于分析
   logEvent('tengu_copy_on_select', {
     textLength: text.length,
     hasNewlines: text.includes('\n')
   })
   ```
