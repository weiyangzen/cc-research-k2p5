# src/commands/memory 目录研究文档

## 场景与职责

`src/commands/memory` 目录实现了 Claude Code 的 `/memory` 斜杠命令，为用户提供交互式界面来查看和管理 Claude 的记忆文件（Memory Files）。该命令是用户与 Claude 记忆系统交互的主要入口点。

### 核心职责

1. **记忆文件编辑器入口**：提供交互式 UI 让用户选择并编辑各类记忆文件
2. **记忆文件发现**：展示所有可用的记忆文件，包括用户级、项目级、自动记忆等
3. **记忆设置管理**：允许用户切换自动记忆（auto-memory）和自动梦境（auto-dream）功能
4. **文件夹快捷访问**：提供快速打开自动记忆文件夹、团队记忆文件夹和代理记忆文件夹的入口

### 使用场景

- 用户运行 `/memory` 命令查看所有可用的记忆文件
- 用户需要编辑 `~/.claude/CLAUDE.md`（用户级记忆）
- 用户需要编辑 `./CLAUDE.md` 或 `.claude/CLAUDE.md`（项目级记忆）
- 用户需要管理自动记忆目录（`~/.claude/projects/<project>/memory/`）
- 用户切换自动记忆或自动梦境功能的启用状态

---

## 功能点目的

### 1. 记忆文件选择器（MemoryFileSelector）

**目的**：展示所有可用的记忆文件供用户选择编辑

**包含的记忆类型**：
- **User memory** (`~/.claude/CLAUDE.md`)：用户级全局记忆
- **Project memory** (`./CLAUDE.md`, `.claude/CLAUDE.md`)：项目级记忆
- **Local memory** (`CLAUDE.local.md`)：本地私有项目记忆
- **Auto-memory folder**：自动记忆目录入口
- **Team memory folder**：团队记忆目录入口（TEAMMEM 功能开启时）
- **Agent memory folders**：各代理类型的记忆目录

### 2. 记忆文件编辑器集成

**目的**：调用系统编辑器打开选中的记忆文件

**支持的编辑器**：
- 通过 `$VISUAL` 或 `$EDITOR` 环境变量配置
- 自动检测 GUI 编辑器（VS Code、Sublime Text 等）并添加等待标志
- 支持终端编辑器（vim、nano 等）

### 3. 自动记忆设置切换

**目的**：允许用户启用/禁用自动记忆功能

**功能**：
- 切换 `autoMemoryEnabled` 设置
- 记录分析事件 `tengu_auto_memory_toggled`
- 影响记忆提取和保存行为

### 4. 自动梦境设置切换

**目的**：允许用户启用/禁用自动梦境（记忆整理）功能

**功能**：
- 切换 `autoDreamEnabled` 设置
- 记录分析事件 `tengu_auto_dream_toggled`
- 显示上次运行时间或运行状态

---

## 具体技术实现

### 关键流程

#### 1. 命令加载流程

```typescript
// src/commands/memory/index.ts
const memory: Command = {
  type: 'local-jsx',
  name: 'memory',
  description: 'Edit Claude memory files',
  load: () => import('./memory.js'),
}
```

命令类型为 `local-jsx`，表示使用 React/JSX 实现的本地命令，通过懒加载方式导入实现。

#### 2. 命令执行流程

```typescript
// src/commands/memory/memory.tsx
export const call: LocalJSXCommandCall = async onDone => {
  // 清除缓存并预加载记忆文件
  clearMemoryFileCaches();
  await getMemoryFiles();
  return <MemoryCommand onDone={onDone} />;
};
```

执行流程：
1. 清除记忆文件缓存 (`clearMemoryFileCaches`)
2. 预加载记忆文件列表 (`getMemoryFiles`) - 避免 Suspense fallback 闪烁
3. 渲染 `MemoryCommand` 组件

#### 3. 记忆文件选择流程

```typescript
// MemoryCommand 组件核心逻辑
function MemoryCommand({ onDone }) {
  const handleSelectMemoryFile = async (memoryPath: string) => {
    // 1. 确保目录存在
    await mkdir(getClaudeConfigHomeDir(), { recursive: true });
    
    // 2. 创建文件（如果不存在）
    try {
      await writeFile(memoryPath, '', { encoding: 'utf8', flag: 'wx' });
    } catch (e) {
      if (getErrnoCode(e) !== 'EEXIST') throw e;
    }
    
    // 3. 在编辑器中打开文件
    await editFileInEditor(memoryPath);
    
    // 4. 通知完成
    onDone(`Opened memory file at ${getRelativeMemoryPath(memoryPath)}`, {
      display: 'system'
    });
  };
  
  // 渲染选择器 UI
  return (
    <Dialog title="Memory" onCancel={handleCancel} color="remember">
      <MemoryFileSelector onSelect={handleSelectMemoryFile} onCancel={handleCancel} />
    </Dialog>
  );
}
```

#### 4. 编辑器集成流程

```typescript
// src/utils/promptEditor.ts
export function editFileInEditor(filePath: string): EditorResult {
  const editor = getExternalEditor();
  
  // 判断是否为 GUI 编辑器
  const useAlternateScreen = !isGuiEditor(editor);
  
  if (useAlternateScreen) {
    // 终端编辑器：进入备用屏幕模式
    inkInstance.enterAlternateScreen();
  } else {
    // GUI 编辑器：暂停 Ink 渲染
    inkInstance.pause();
    inkInstance.suspendStdin();
  }
  
  try {
    // 执行编辑器命令
    execSync_DEPRECATED(`${editorCommand} "${filePath}"`, { stdio: 'inherit' });
    // 读取编辑后的内容
    return { content: fs.readFileSync(filePath, { encoding: 'utf-8' }) };
  } finally {
    // 恢复 Ink 状态
    if (useAlternateScreen) {
      inkInstance.exitAlternateScreen();
    } else {
      inkInstance.resumeStdin();
      inkInstance.resume();
    }
  }
}
```

### 数据结构

#### 1. 命令类型定义

```typescript
// src/types/command.ts
export type LocalJSXCommandCall = (
  onDone: LocalJSXCommandOnDone,
  context: ToolUseContext & LocalJSXCommandContext,
  args: string,
) => Promise<React.ReactNode>

export type LocalJSXCommandOnDone = (
  result?: string,
  options?: {
    display?: CommandResultDisplay  // 'skip' | 'system' | 'user'
    shouldQuery?: boolean
    metaMessages?: string[]
    nextInput?: string
    submitNextInput?: boolean
  },
) => void
```

#### 2. 记忆文件信息类型

```typescript
// src/utils/claudemd.ts
export type MemoryFileInfo = {
  path: string
  type: MemoryType  // 'User' | 'Project' | 'Local' | 'Managed' | 'AutoMem' | 'TeamMem'
  content: string
  parent?: string        // 包含此文件的父文件路径
  globs?: string[]       // 条件规则的文件路径匹配模式
  contentDiffersFromDisk?: boolean  // 内容是否与磁盘不同（经过转换后）
  rawContent?: string    // 原始磁盘内容
}
```

#### 3. 扩展记忆文件信息（UI 使用）

```typescript
// src/components/memory/MemoryFileSelector.tsx
interface ExtendedMemoryFileInfo extends MemoryFileInfo {
  isNested?: boolean
  exists: boolean
}
```

### 关键算法

#### 1. 记忆文件路径解析

```typescript
// src/components/memory/MemoryUpdateNotification.tsx
export function getRelativeMemoryPath(path: string): string {
  const homeDir = homedir();
  const cwd = getCwd();
  
  // 计算相对于 home 和 cwd 的路径
  const relativeToHome = path.startsWith(homeDir) ? '~' + path.slice(homeDir.length) : null;
  const relativeToCwd = path.startsWith(cwd) ? './' + relative(cwd, path) : null;
  
  // 返回较短的路径
  if (relativeToHome && relativeToCwd) {
    return relativeToHome.length <= relativeToCwd.length ? relativeToHome : relativeToCwd;
  }
  return relativeToHome || relativeToCwd || path;
}
```

#### 2. 记忆文件发现与聚合

```typescript
// src/components/memory/MemoryFileSelector.tsx 核心逻辑
const existingMemoryFiles = use(getMemoryFiles());
const userMemoryPath = join(getClaudeConfigHomeDir(), "CLAUDE.md");
const projectMemoryPath = join(getOriginalCwd(), "CLAUDE.md");

// 合并现有文件和占位文件
const allMemoryFiles = [
  ...existingMemoryFiles.filter(f => f.type !== "AutoMem" && f.type !== "TeamMem"),
  ...(hasUserMemory ? [] : [{ path: userMemoryPath, type: "User", content: "", exists: false }]),
  ...(hasProjectMemory ? [] : [{ path: projectMemoryPath, type: "Project", content: "", exists: false }]),
];
```

---

## 关键代码路径与文件引用

### 核心文件

| 文件路径 | 职责 |
|---------|------|
| `src/commands/memory/index.ts` | 命令定义和懒加载入口 |
| `src/commands/memory/memory.tsx` | 命令实现，包含 MemoryCommand 组件 |
| `src/components/memory/MemoryFileSelector.tsx` | 记忆文件选择器 UI 组件 |
| `src/components/memory/MemoryUpdateNotification.tsx` | 记忆更新通知组件和路径格式化 |

### 依赖文件

| 文件路径 | 职责 |
|---------|------|
| `src/commands.ts` | 命令注册表，导入 memory 命令 |
| `src/utils/claudemd.ts` | 记忆文件加载、解析和管理核心逻辑 |
| `src/utils/promptEditor.ts` | 外部编辑器集成 |
| `src/utils/envUtils.ts` | `getClaudeConfigHomeDir()` 等环境工具 |
| `src/utils/errors.ts` | 错误处理工具，`getErrnoCode()` |
| `src/utils/log.ts` | 日志记录，`logError()` |
| `src/memdir/paths.ts` | 自动记忆路径管理，`getAutoMemPath()`, `isAutoMemoryEnabled()` |
| `src/memdir/memdir.ts` | 记忆目录管理和提示构建 |
| `src/tools/AgentTool/agentMemory.ts` | 代理记忆目录管理 |
| `src/components/design-system/Dialog.tsx` | 对话框 UI 组件 |
| `src/components/CustomSelect/index.ts` | 选择器组件导出 |
| `src/types/command.ts` | 命令类型定义 |

### 调用关系图

```
src/commands/memory/index.ts
    ↓ (懒加载)
src/commands/memory/memory.tsx
    ├── MemoryCommand 组件
    │   ├── handleSelectMemoryFile()
    │   │   ├── mkdir() - 确保目录存在
    │   │   ├── writeFile() - 创建新文件
    │   │   └── editFileInEditor() - 打开编辑器
    │   │       └── src/utils/promptEditor.ts
    │   └── Dialog 组件
    │       └── src/components/design-system/Dialog.tsx
    └── MemoryFileSelector 组件
        ├── src/components/memory/MemoryFileSelector.tsx
        │   ├── getMemoryFiles() - 获取记忆文件列表
        │   │   └── src/utils/claudemd.ts
        │   ├── Select 组件 - 文件选择
        │   │   └── src/components/CustomSelect/
        │   ├── 自动记忆开关逻辑
        │   │   ├── isAutoMemoryEnabled()
        │   │   │   └── src/memdir/paths.ts
        │   │   └── updateSettingsForSource()
        │   └── 自动梦境开关逻辑
        │       ├── isAutoDreamEnabled()
        │       └── readLastConsolidatedAt()
        └── MemoryUpdateNotification
            └── getRelativeMemoryPath()
                └── src/components/memory/MemoryUpdateNotification.tsx
```

---

## 依赖与外部交互

### 1. 文件系统交互

```typescript
import { mkdir, writeFile } from 'fs/promises';
```

- 创建配置目录（如果不存在）
- 创建新的记忆文件（使用 `wx` 标志避免覆盖现有文件）

### 2. 环境变量依赖

| 环境变量 | 用途 |
|---------|------|
| `VISUAL` | 首选编辑器 |
| `EDITOR` | 备用编辑器 |
| `CLAUDE_CONFIG_DIR` | 配置目录覆盖 |
| `CLAUDE_CODE_DISABLE_AUTO_MEMORY` | 禁用自动记忆 |
| `CLAUDE_CODE_SIMPLE` / `--bare` | 简化模式 |
| `CLAUDE_CODE_REMOTE_MEMORY_DIR` | 远程记忆目录 |
| `CLAUDE_COWORK_MEMORY_PATH_OVERRIDE` | Cowork 记忆路径覆盖 |

### 3. 设置系统交互

```typescript
import { updateSettingsForSource } from '../../utils/settings/settings.js';
```

- 更新 `autoMemoryEnabled` 设置
- 更新 `autoDreamEnabled` 设置

### 4. 分析系统交互

```typescript
import { logEvent } from '../../services/analytics/index.js';
```

记录的事件：
- `tengu_auto_memory_toggled` - 自动记忆开关切换
- `tengu_auto_dream_toggled` - 自动梦境开关切换

### 5. Ink 终端 UI 交互

```typescript
import { Box, Link, Text } from '../../ink.js';
```

- 使用 Ink 进行终端 UI 渲染
- 与 React Suspense 配合处理异步数据加载

### 6. 快捷键绑定

```typescript
import { useKeybinding } from '../../keybindings/useKeybinding.js';
import { useExitOnCtrlCDWithKeybindings } from '../../hooks/useExitOnCtrlCDWithKeybindings.js';
```

- `confirm:no` - 取消（Esc/n）
- `confirm:yes` - 确认（Enter）
- `select:next` / `select:previous` - 切换焦点

---

## 风险、边界与改进建议

### 风险点

#### 1. 文件权限问题

**风险**：在创建或编辑记忆文件时可能遇到权限错误（EACCES）

**当前处理**：
```typescript
// 权限错误被记录但不阻止流程
try {
  await writeFile(memoryPath, '', { encoding: 'utf8', flag: 'wx' });
} catch (e: unknown) {
  if (getErrnoCode(e) !== 'EEXIST') {
    throw e;  // 非已存在错误则抛出
  }
}
```

**建议**：增加更友好的权限错误提示，指导用户如何修复权限问题。

#### 2. 编辑器未配置

**风险**：如果 `$VISUAL` 和 `$EDITOR` 都未设置，`editFileInEditor` 返回 `{ content: null }`

**当前处理**：显示提示信息告知用户如何设置编辑器环境变量

**建议**：提供内置的简易编辑器作为 fallback。

#### 3. 并发编辑冲突

**风险**：多个 Claude 实例同时编辑同一记忆文件可能导致冲突

**当前状态**：无文件锁定机制

**建议**：考虑添加文件锁定或冲突检测机制。

#### 4. 路径遍历安全

**风险**：恶意构造的路径可能导致目录遍历

**当前防护**：
- `validateMemoryPath()` 函数在 `src/memdir/paths.ts` 中检查路径安全性
- 拒绝相对路径、根目录、UNC 路径等危险路径

### 边界条件

#### 1. 记忆文件数量上限

- `MAX_ENTRYPOINT_LINES = 200`（`src/memdir/memdir.ts`）
- `MAX_ENTRYPOINT_BYTES = 25_000`
- 超过限制时自动截断并添加警告

#### 2. 包含深度限制

- `MAX_INCLUDE_DEPTH = 5`（`src/utils/claudemd.ts`）
- 防止 `@include` 循环引用导致无限递归

#### 3. 记忆文件大小限制

- `MAX_MEMORY_CHARACTER_COUNT = 40000`（`src/utils/claudemd.ts`）
- 超大文件会被标记并在 UI 中提示

### 改进建议

#### 1. 增强错误处理

```typescript
// 建议：增加更详细的错误分类和处理
enum MemoryEditError {
  PERMISSION_DENIED = 'PERMISSION_DENIED',
  FILE_LOCKED = 'FILE_LOCKED',
  EDITOR_NOT_FOUND = 'EDITOR_NOT_FOUND',
  DISK_FULL = 'DISK_FULL',
}

function handleEditError(error: unknown): string {
  const code = getErrnoCode(error);
  switch (code) {
    case 'EACCES':
      return `Permission denied. Run: chmod 644 <file> or check directory permissions.`;
    case 'ENOSPC':
      return `Disk full. Free up space and try again.`;
    // ...
  }
}
```

#### 2. 添加文件变更检测

```typescript
// 建议：检测文件是否被其他进程修改
interface MemoryFileState {
  path: string;
  mtime: number;
  size: number;
  hash: string;
}

async function detectExternalChanges(file: MemoryFileState): Promise<boolean> {
  const current = await getFileState(file.path);
  return current.mtime !== file.mtime || current.hash !== file.hash;
}
```

#### 3. 支持记忆文件预览

当前流程：选择 → 打开编辑器
建议增加：选择 → 预览内容 → 确认编辑 → 打开编辑器

#### 4. 批量操作支持

当前仅支持单文件编辑，建议增加：
- 批量删除记忆文件
- 批量移动/重命名
- 记忆文件搜索和过滤

#### 5. 记忆文件模板

为新创建的记忆文件提供模板：
```markdown
---
name: 
description: 
type: user|feedback|project|reference
---

```

#### 6. 集成记忆验证

在保存时验证记忆文件格式：
- 检查 frontmatter 完整性
- 验证 type 字段值
- 检查内容长度

---

## 附录：相关配置和设置

### 设置项

| 设置项 | 类型 | 描述 |
|-------|------|------|
| `autoMemoryEnabled` | boolean | 是否启用自动记忆功能 |
| `autoDreamEnabled` | boolean | 是否启用自动梦境（记忆整理）功能 |
| `autoMemoryDirectory` | string | 自定义自动记忆目录路径 |

### 文件路径约定

| 类型 | 路径模式 |
|-----|---------|
| User memory | `~/.claude/CLAUDE.md` |
| Project memory | `<cwd>/CLAUDE.md` 或 `<cwd>/.claude/CLAUDE.md` |
| Local memory | `<cwd>/CLAUDE.local.md` |
| Auto memory | `~/.claude/projects/<sanitized-path>/memory/MEMORY.md` |
| Team memory | `~/.claude/projects/<sanitized-path>/memory/team/MEMORY.md` |
| Agent memory (user) | `~/.claude/agent-memory/<agent-type>/MEMORY.md` |
| Agent memory (project) | `<cwd>/.claude/agent-memory/<agent-type>/MEMORY.md` |
