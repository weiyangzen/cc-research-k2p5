# 研究文档: src/commands/copy/copy.tsx

## 场景与职责

`copy.tsx` 实现了 `/copy` 命令的核心功能，允许用户将 Claude 的最近回复内容复制到剪贴板。这是 Claude Code CLI 中一个高频使用的交互式命令，主要用于：

1. **快速复制助手回复** - 用户可以通过 `/copy` 或 `/copy N` 复制最近第 N 条助手消息
2. **选择性复制代码块** - 当回复包含代码块时，提供交互式选择器让用户选择复制完整回复或特定代码块
3. **持久化偏好设置** - 支持 "Always copy full response" 选项，跳过选择器直接复制完整内容
4. **文件备份** - 将内容同时写入临时文件作为剪贴板操作的可靠后备

该命令属于 `local-jsx` 类型命令，使用 React/Ink 渲染交互式 TUI 界面。

## 功能点目的

### 1. 消息收集与解析 (`collectRecentAssistantTexts`)
- 从消息历史中提取最近的助手文本内容（最多回溯 `MAX_LOOKBACK=20` 条）
- 跳过仅包含工具调用的消息和 API 错误消息
- 返回按时间倒序排列的文本数组（索引 0 = 最新）

### 2. 代码块提取 (`extractCodeBlocks`)
- 使用 `marked` 库解析 Markdown 内容
- 提取所有代码块（```language\ncode```）
- 过滤掉 prompt XML 标签后解析

### 3. 交互式选择器 (`CopyPicker` 组件)
- 当检测到代码块且用户未设置 `copyFullResponse` 偏好时显示
- 提供三个选项类别：
  - "Full response" - 复制完整回复内容
  - 代码块列表 - 每个代码块显示第一行预览和语言/行数信息
  - "Always copy full response" - 设置持久化偏好

### 4. 剪贴板操作 (`setClipboard` + `copyOrWriteToFile`)
- 多路径剪贴板写入策略：
  - **Native**: macOS 使用 `pbcopy`，Linux 使用 `wl-copy`/`xclip`/`xsel`，Windows 使用 `clip`
  - **tmux-buffer**: 在 tmux 会话中使用 `tmux load-buffer -w`
  - **OSC 52**: 作为后备方案，通过终端 OSC 序列写入
- 同时写入临时文件（`~/.claude/response.md` 或 `copy.{ext}`）作为可靠后备

### 5. 键盘快捷键
- `Enter` - 复制选中内容
- `w` - 将选中内容写入文件（不经过剪贴板）
- `Esc` - 取消操作

## 具体技术实现

### 关键数据结构

```typescript
// 代码块结构
type CodeBlock = {
  code: string;
  lang: string | undefined;
};

// 选择器属性
type PickerProps = {
  fullText: string;
  codeBlocks: CodeBlock[];
  messageAge: number;
  onDone: (result?: string, options?: { display?: CommandResultDisplay }) => void;
};

// 选择值类型
type PickerSelection = number | 'full' | 'always';
```

### 核心流程

1. **命令入口** (`call` 函数):
   ```typescript
   export const call: LocalJSXCommandCall = async (onDone, context, args) => {
     // 1. 收集最近助手文本
     const texts = collectRecentAssistantTexts(context.messages);
     
     // 2. 解析参数 N（可选）
     const age = parseAgeArg(args, texts.length);
     
     // 3. 提取代码块
     const text = texts[age]!;
     const codeBlocks = extractCodeBlocks(text);
     
     // 4. 决策：直接复制或显示选择器
     if (codeBlocks.length === 0 || config.copyFullResponse) {
       // 直接复制
       const result = await copyOrWriteToFile(text, RESPONSE_FILENAME);
       onDone(result);
       return null;
     }
     
     // 5. 返回 React 组件渲染选择器
     return <CopyPicker ... />;
   };
   ```

2. **代码块提取流程**:
   - 使用 `marked.lexer()` 将 Markdown 解析为 token 数组
   - 过滤 `type === 'code'` 的 token
   - 提取 `text`（代码内容）和 `lang`（语言标识）

3. **文件扩展名处理** (`fileExtension`):
   - 安全处理语言标识（正则替换非字母数字字符）
   - 防止路径遍历攻击（如 ```../../etc/passwd）
   - 默认返回 `.txt`，排除 `plaintext`

4. **剪贴板写入策略** (`setClipboard` in `osc.ts`):
   - 本地（非 SSH）：优先使用原生工具（pbcopy/wl-copy/xclip/clip）
   - tmux 环境：使用 `tmux load-buffer -w` 并配合 DCS passthrough
   - 其他：使用 OSC 52 序列

### 依赖模块

| 模块 | 用途 |
|------|------|
| `marked` | Markdown 解析提取代码块 |
| `fs/promises` | 临时文件写入 |
| `os.tmpdir()` | 获取系统临时目录 |
| `react` + `ink` | TUI 组件渲染 |
| `../../components/CustomSelect/select` | 选择器组件 |
| `../../ink/termio/osc` | 剪贴板 OSC 序列 |
| `../../utils/config` | 全局配置读写 |
| `../../utils/messages` | 消息内容提取 |
| `../../services/analytics` | 事件埋点 |

## 关键代码路径与文件引用

### 主要代码路径

```
src/commands/copy/copy.tsx (371 lines)
├── src/commands/copy/index.ts (懒加载入口)
├── src/commands.ts (命令注册)
├── src/types/command.ts (类型定义)
├── src/components/CustomSelect/select.tsx (选择器组件)
├── src/components/design-system/Pane.tsx (容器组件)
├── src/components/design-system/Byline.tsx (分隔符组件)
├── src/components/design-system/KeyboardShortcutHint.tsx (快捷键提示)
├── src/ink/termio/osc.ts (剪贴板 OSC 实现)
├── src/ink/stringWidth.ts (字符串宽度计算)
├── src/utils/config.ts (配置管理)
├── src/utils/messages.ts (消息处理工具)
└── src/utils/stringUtils.ts (字符串工具)
```

### 配置键

- `copyFullResponse: boolean` - 是否始终复制完整回复（跳过选择器）
- 配置通过 `getGlobalConfig()` 读取，`saveGlobalConfig()` 写入

### 埋点事件

- `tengu_copy` - 复制操作事件，包含：
  - `block_count`: 代码块数量
  - `selected_block`: 选中的代码块索引（可选）
  - `always`: 是否使用"始终复制"选项
  - `message_age`: 消息回溯深度
  - `write_shortcut`: 是否使用 w 快捷键写入文件

## 依赖与外部交互

### 外部系统依赖

1. **终端模拟器**: 
   - OSC 52 剪贴板集成需要终端支持
   - iTerm2 默认禁用 OSC 52，使用原生 pbcopy 作为后备

2. **系统剪贴板工具**:
   - macOS: `pbcopy`
   - Linux: `wl-copy` (Wayland) / `xclip` / `xsel` (X11)
   - Windows: `clip.exe`

3. **tmux**:
   - 检测 `$TMUX` 环境变量
   - 需要 `allow-passthrough on` 配置以支持 DCS 透传

4. **文件系统**:
   - 临时目录写入权限（`os.tmpdir()/claude/`）

### 内部模块交互

```
copy.tsx
├── 读取 ← GlobalConfig (copyFullResponse)
├── 写入 → GlobalConfig (设置 always 偏好)
├── 调用 → setClipboard() [osc.ts]
├── 调用 → logEvent() [analytics/index.ts]
└── 渲染 → Select, Pane, Byline, KeyboardShortcutHint [components]
```

## 风险、边界与改进建议

### 已知风险

1. **剪贴板可靠性**:
   - OSC 52 依赖终端支持，iTerm2 默认禁用
   - SSH 会话中无法使用原生剪贴板工具
   - **缓解**: 同时写入临时文件作为后备

2. **路径遍历**:
   - 代码块语言标识可能被恶意构造（如 ```../../etc/passwd）
   - **缓解**: `fileExtension()` 函数使用正则 `/[^a-zA-Z0-9]/g` 清理语言标识

3. **大内容处理**:
   - 超大回复可能导致剪贴板操作延迟
   - 临时文件写入可能失败（磁盘空间不足）
   - **缓解**: 剪贴板操作有错误捕获，失败时仍返回剪贴板结果

4. **配置竞态**:
   - `saveGlobalConfig` 可能与其他进程并发写入
   - **缓解**: 使用文件锁机制（`saveConfigWithLock`）

### 边界情况

| 场景 | 行为 |
|------|------|
| 无助手消息 | 返回 "No assistant message to copy" |
| 参数 N 超出范围 | 返回 "Only X assistant messages available" |
| 无效参数 | 返回用法提示 |
| 无代码块 | 直接复制完整回复，不显示选择器 |
| 剪贴板失败但文件成功 | 返回 "Copied to clipboard... Also written to..." |
| 两者都失败 | 返回 "Failed to write file: ..." |

### 改进建议

1. **性能优化**:
   - 考虑对超大消息（>100KB）进行截断提示
   - 剪贴板操作可添加超时控制

2. **用户体验**:
   - 添加复制成功/失败的视觉反馈（如 Toast 通知）
   - 支持复制特定行号范围的代码块

3. **可访问性**:
   - 为非交互式环境（如 CI）提供纯文本输出模式
   - 当前 `supportsNonInteractive` 未显式实现

4. **安全性**:
   - 考虑对临时文件设置更严格的权限（当前使用默认 umask）
   - 定期清理旧临时文件（当前无清理逻辑）

5. **代码质量**:
   - `CopyPicker` 组件使用了 React Compiler 缓存（`$` 数组），可读性较差
   - 建议添加单元测试覆盖各种剪贴板路径
