# ExportDialog.tsx 研究文档

## 场景与职责

`ExportDialog.tsx` 是 Claude Code CLI 中用于导出对话内容的 React 组件。它提供了一个对话框界面，允许用户将当前对话导出到剪贴板或保存为文件。

### 核心职责
1. **导出方式选择**：提供剪贴板和文件两种导出方式
2. **文件名编辑**：允许用户自定义导出文件名
3. **文件写入**：将对话内容写入到指定文件
4. **剪贴板操作**：将对话内容复制到系统剪贴板

## 功能点目的

### 1. 导出方式选择
用户可以选择以下导出方式：
- **Copy to clipboard**：复制到系统剪贴板，便于快速粘贴分享
- **Save to file**：保存到当前目录的文件，便于长期保存

### 2. 文件名处理
- 自动添加 `.txt` 扩展名
- 如果用户输入了其他扩展名，会替换为 `.txt`
- 默认文件名由调用方提供

### 3. 键盘交互
- **Enter**：确认保存（在文件名输入模式下）
- **Esc**：取消/返回上一级
- 支持自定义快捷键配置

## 具体技术实现

### 关键数据结构

```typescript
type ExportDialogProps = {
  content: string;           // 要导出的对话内容
  defaultFilename: string;   // 默认文件名
  onDone: (result: {
    success: boolean;
    message: string;
  }) => void;
};

type ExportOption = 'clipboard' | 'file';
```

### 核心流程

1. **选项选择处理**：
   ```typescript
   const handleSelectOption = async (value: string): Promise<void> => {
     if (value === 'clipboard') {
       const raw = await setClipboard(content);
       if (raw) process.stdout.write(raw);
       onDone({ success: true, message: 'Conversation copied to clipboard' });
     } else if (value === 'file') {
       setSelectedOption('file');
       setShowFilenameInput(true);
     }
   };
   ```

2. **文件名处理**：
   ```typescript
   const handleFilenameSubmit = () => {
     const finalFilename = filename.endsWith('.txt') 
       ? filename 
       : filename.replace(/\.[^.]+$/, '') + '.txt';
     const filepath = join(getCwd(), finalFilename);
     // ... 文件写入逻辑
   };
   ```

3. **文件写入**：
   ```typescript
   writeFileSync_DEPRECATED(filepath, content, {
     encoding: 'utf-8',
     flush: true
   });
   ```

4. **取消处理**：
   ```typescript
   const handleCancel = useCallback(() => {
     if (showFilenameInput) {
       handleGoBack();  // 返回选项选择
     } else {
       onDone({ success: false, message: 'Export cancelled' });
     }
   }, [showFilenameInput, handleGoBack, onDone]);
   ```

### 状态管理

```typescript
const [, setSelectedOption] = useState<ExportOption | null>(null);
const [filename, setFilename] = useState<string>(defaultFilename);
const [cursorOffset, setCursorOffset] = useState<number>(defaultFilename.length);
const [showFilenameInput, setShowFilenameInput] = useState(false);
```

## 关键代码路径与文件引用

### 内部依赖
- `src/components/CustomSelect/select.tsx`：选项选择器
- `src/components/design-system/Dialog.tsx`：对话框容器
- `src/components/ConfigurableShortcutHint.tsx`：可配置快捷键提示
- `src/components/TextInput.tsx`：文本输入组件
- `src/components/design-system/Byline.tsx`：底部提示栏
- `src/components/design-system/KeyboardShortcutHint.tsx`：键盘快捷键提示

### 工具函数依赖
- `src/hooks/useTerminalSize.ts`：获取终端尺寸
- `src/ink/termio/osc.ts`：剪贴板操作
  - `setClipboard`
- `src/utils/cwd.ts`：获取当前工作目录
  - `getCwd`
- `src/utils/slowOperations.ts`：文件操作
  - `writeFileSync_DEPRECATED`

### 类型依赖
- `src/hooks/useExitOnCtrlCDWithKeybindings.ts`：ExitState 类型

## 依赖与外部交互

### 剪贴板系统
通过 `setClipboard` 函数与系统剪贴板交互，使用 OSC 52 序列在支持的终端中设置剪贴板内容。

### 文件系统
使用 `writeFileSync_DEPRECATED` 将内容写入文件。虽然标记为 DEPRECATED，但仍在广泛使用。

### 键盘绑定系统
通过 `useKeybinding` hook 集成键盘绑定系统，支持用户自定义快捷键。

## 风险、边界与改进建议

### 潜在风险

1. **文件名冲突**：如果文件已存在，会直接覆盖，没有确认提示
2. **路径遍历**：虽然使用 `getCwd()` 限制在当前目录，但用户输入 `../file` 可能绕过
3. **剪贴板失败**：某些终端不支持 OSC 52，剪贴板操作会静默失败
4. **大文件处理**：大对话内容可能导致剪贴板或文件写入失败

### 边界情况

1. **空文件名**：用户可能提交空文件名，需要处理
2. **特殊字符**：文件名中的特殊字符可能导致文件系统错误
3. **磁盘空间不足**：文件写入可能因磁盘空间不足而失败
4. **权限问题**：当前目录可能没有写入权限

### 改进建议

1. **文件存在检查**：在写入前检查文件是否存在，提供覆盖确认
2. **路径验证**：严格验证文件名，防止路径遍历攻击
3. **进度指示**：大文件导出时显示进度条
4. **格式选项**：支持多种导出格式（Markdown、JSON、纯文本）
5. **编码选择**：允许用户选择文件编码
6. **预览功能**：导出前提供内容预览
7. **错误恢复**：提供更详细的错误信息和恢复建议

### 代码质量

1. **类型安全**：完整的 TypeScript 类型定义
2. **用户体验**：良好的键盘导航支持
3. **状态管理**：清晰的状态转换逻辑
4. **可访问性**：需要考虑屏幕阅读器支持

### 注意事项

1. **DEPRECATED 函数**：`writeFileSync_DEPRECATED` 应该被替换为新的文件操作 API
2. **同步写入**：使用同步文件写入可能阻塞 UI，考虑改为异步
3. **测试覆盖**：需要增加单元测试，特别是边界情况
