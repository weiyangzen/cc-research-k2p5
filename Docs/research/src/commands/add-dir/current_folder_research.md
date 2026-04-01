# src/commands/add-dir 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`add-dir` 是 Claude Code CLI 的一个核心内置命令，用于**动态添加工作目录到当前会话的权限上下文中**。该命令解决的核心问题是：

- **多目录工作场景**：用户需要在多个不相关的目录之间工作（如 monorepo 的不同子包、跨项目引用）
- **权限边界扩展**：默认情况下，Claude Code 只能访问启动时的当前工作目录（cwd），通过 `/add-dir` 可以显式扩展可访问的文件系统范围
- **会话级与持久化配置**：支持仅对当前会话生效，或保存到本地设置供后续会话使用

### 1.2 使用场景

| 场景 | 示例 |
|------|------|
| Monorepo 开发 | `/add-dir ~/projects/monorepo/packages/shared` |
| 跨项目引用 | `/add-dir ~/projects/common-lib` |
| 临时访问 | `/add-dir /tmp/experiment`（仅当前会话） |
| 持久化配置 | 通过交互式 UI 选择 "Yes, and remember this directory" |

### 1.3 命令定义

```typescript
// src/commands/add-dir/index.ts
const addDir = {
  type: 'local-jsx',           // 本地 JSX 命令类型
  name: 'add-dir',
  description: 'Add a new working directory',
  argumentHint: '<path>',      // 参数提示
  load: () => import('./add-dir.js'),  // 懒加载
} satisfies Command
```

命令在 `src/commands.ts` 中注册为全局可用命令（第 259 行）。

---

## 2. 功能点目的

### 2.1 核心功能

1. **目录验证**：验证用户提供的目录路径是否存在、是否为目录、是否已在工作目录中
2. **权限更新**：将新目录添加到 `ToolPermissionContext.additionalWorkingDirectories`
3. **沙箱同步**：更新沙箱配置，使 Bash 等工具可以访问新目录
4. **持久化选项**：支持保存到 `localSettings` 供后续会话使用
5. **交互式 UI**：提供路径输入、自动补全、确认对话框的完整交互流程

### 2.2 功能边界

| 功能 | 支持 | 说明 |
|------|------|------|
| 绝对路径 | ✓ | `/home/user/projects` |
| 相对路径 | ✓ | `./subdir`, `../parent` |
| 家目录简写 | ✓ | `~/projects` |
| 路径自动补全 | ✓ | Tab 键触发 |
| 符号链接 | ✓ | 会被解析为真实路径 |
| 重复添加检测 | ✓ | 已在工作目录中的路径会提示 |
| 嵌套目录检测 | ✓ | 子目录会提示已在父目录中 |

### 2.3 与其他功能的关系

```
/add-dir
├── 权限系统
│   ├── ToolPermissionContext.additionalWorkingDirectories
│   ├── PermissionUpdate (type: 'addDirectories')
│   └── applyPermissionUpdate / persistPermissionUpdate
├── 沙箱系统
│   ├── SandboxManager.refreshConfig()
│   └── getAdditionalDirectoriesForClaudeMd()
├── CLAUDE.md 加载
│   └── 额外目录中的 CLAUDE.md 可被加载
├── Skill 加载
│   └── --bare 模式下从额外目录加载 skills
├── 插件系统
│   └── addDirPluginSettings.ts 读取额外目录的插件配置
└── CLI 启动参数
    └── --add-dir <directories...>
```

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 命令执行流程

```
用户输入 /add-dir [path]
    │
    ▼
┌─────────────────────────────────────┐
│ 1. 解析参数                          │
│    - 无参数: 显示交互式输入表单        │
│    - 有参数: 验证路径                  │
└─────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────┐
│ 2. 目录验证 (validation.ts)          │
│    - 路径展开 (expandPath)           │
│    - 文件系统检查 (stat)              │
│    - 重复检测 (pathInWorkingPath)     │
└─────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────┐
│ 3. 显示确认对话框                     │
│    - AddWorkspaceDirectory 组件      │
│    - 选择: 仅会话 / 记住此目录        │
└─────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────┐
│ 4. 应用权限更新                       │
│    - applyPermissionUpdate()         │
│    - 更新 toolPermissionContext      │
└─────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────┐
│ 5. 沙箱配置刷新                       │
│    - setAdditionalDirectoriesForClaudeMd()
│    - SandboxManager.refreshConfig()  │
└─────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────┐
│ 6. 持久化 (可选)                      │
│    - persistPermissionUpdate()       │
│    - 保存到 localSettings            │
└─────────────────────────────────────┘
```

#### 3.1.2 目录验证逻辑

```typescript
// src/commands/add-dir/validation.ts
export async function validateDirectoryForWorkspace(
  directoryPath: string,
  permissionContext: ToolPermissionContext,
): Promise<AddDirectoryResult> {
  // 1. 空路径检查
  if (!directoryPath) return { resultType: 'emptyPath' }

  // 2. 路径展开和解析
  const absolutePath = resolve(expandPath(directoryPath))

  // 3. 文件系统检查
  try {
    const stats = await stat(absolutePath)
    if (!stats.isDirectory()) {
      return { resultType: 'notADirectory', directoryPath, absolutePath }
    }
  } catch (e) {
    // ENOENT, ENOTDIR, EACCES, EPERM 都视为 "not found"
    return { resultType: 'pathNotFound', directoryPath, absolutePath }
  }

  // 4. 检查是否已在工作目录中
  const currentWorkingDirs = allWorkingDirectories(permissionContext)
  for (const workingDir of currentWorkingDirs) {
    if (pathInWorkingPath(absolutePath, workingDir)) {
      return { resultType: 'alreadyInWorkingDirectory', directoryPath, workingDir }
    }
  }

  return { resultType: 'success', absolutePath }
}
```

### 3.2 数据结构

#### 3.2.1 验证结果类型

```typescript
// src/commands/add-dir/validation.ts
export type AddDirectoryResult =
  | { resultType: 'success'; absolutePath: string }
  | { resultType: 'emptyPath' }
  | { resultType: 'pathNotFound' | 'notADirectory'; directoryPath: string; absolutePath: string }
  | { resultType: 'alreadyInWorkingDirectory'; directoryPath: string; workingDir: string }
```

#### 3.2.2 权限更新类型

```typescript
// src/types/permissions.ts
export type PermissionUpdate =
  | { type: 'addDirectories'; destination: PermissionUpdateDestination; directories: string[] }
  | { type: 'removeDirectories'; destination: PermissionUpdateDestination; directories: string[] }
  | // ... 其他类型

export type PermissionUpdateDestination = 
  | 'userSettings' 
  | 'projectSettings' 
  | 'localSettings' 
  | 'session' 
  | 'cliArg'
```

#### 3.2.3 工作目录存储

```typescript
// src/types/permissions.ts
export type AdditionalWorkingDirectory = {
  path: string
  source: WorkingDirectorySource  // 'userSettings' | 'projectSettings' | 'localSettings' | 'cliArg' | 'command' | 'session'
}

export type ToolPermissionContext = {
  mode: PermissionMode
  additionalWorkingDirectories: ReadonlyMap<string, AdditionalWorkingDirectory>
  alwaysAllowRules: ToolPermissionRulesBySource
  alwaysDenyRules: ToolPermissionRulesBySource
  alwaysAskRules: ToolPermissionRulesBySource
  isBypassPermissionsModeAvailable: boolean
  // ...
}
```

### 3.3 关键协议

#### 3.3.1 权限更新应用协议

```typescript
// src/utils/permissions/PermissionUpdate.ts
export function applyPermissionUpdate(
  context: ToolPermissionContext,
  update: PermissionUpdate,
): ToolPermissionContext {
  switch (update.type) {
    case 'addDirectories': {
      const newAdditionalDirs = new Map(context.additionalWorkingDirectories)
      for (const directory of update.directories) {
        newAdditionalDirs.set(directory, {
          path: directory,
          source: update.destination,
        })
      }
      return {
        ...context,
        additionalWorkingDirectories: newAdditionalDirs,
      }
    }
    // ...
  }
}
```

#### 3.3.2 持久化协议

```typescript
// src/utils/permissions/PermissionUpdate.ts
export function persistPermissionUpdate(update: PermissionUpdate): void {
  if (!supportsPersistence(update.destination)) return

  switch (update.type) {
    case 'addDirectories': {
      const existingSettings = getSettingsForSource(update.destination)
      const existingDirs = existingSettings?.permissions?.additionalDirectories || []
      
      // 去重后添加
      const dirsToAdd = update.directories.filter(dir => !existingDirs.includes(dir))
      if (dirsToAdd.length > 0) {
        const updatedDirs = [...existingDirs, ...dirsToAdd]
        updateSettingsForSource(update.destination, {
          permissions: { additionalDirectories: updatedDirs }
        })
      }
      break
    }
    // ...
  }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心实现文件

| 文件 | 职责 |
|------|------|
| `src/commands/add-dir/index.ts` | 命令定义和元数据 |
| `src/commands/add-dir/add-dir.tsx` | 主命令逻辑，处理参数和调用流程 |
| `src/commands/add-dir/validation.ts` | 目录验证逻辑和错误消息生成 |
| `src/components/permissions/rules/AddWorkspaceDirectory.tsx` | 交互式 UI 组件（输入、选择、确认） |

### 4.2 依赖文件

| 文件 | 依赖关系 |
|------|----------|
| `src/commands.ts` | 注册命令到全局命令列表 |
| `src/utils/permissions/PermissionUpdate.ts` | 应用和持久化权限更新 |
| `src/utils/permissions/filesystem.ts` | 路径检查和工作目录工具函数 |
| `src/utils/permissions/PermissionUpdateSchema.ts` | 权限更新类型定义 |
| `src/types/permissions.ts` | 核心权限类型定义 |
| `src/bootstrap/state.ts` | 全局状态管理（additionalDirectoriesForClaudeMd） |
| `src/utils/sandbox/sandbox-adapter.ts` | 沙箱配置刷新 |
| `src/utils/suggestions/directoryCompletion.ts` | 目录路径自动补全 |

### 4.3 调用方文件

| 文件 | 调用场景 |
|------|----------|
| `src/main.tsx` | CLI 启动时处理 `--add-dir` 参数 |
| `src/utils/permissions/permissionSetup.ts` | 初始化时加载额外的目录 |
| `src/components/permissions/rules/WorkspaceTab.tsx` | 权限设置页面添加目录 |
| `src/tools/BashTool/pathValidation.ts` | 路径验证失败时建议添加目录 |
| `src/tools/PowerShellTool/pathValidation.ts` | 路径验证失败时建议添加目录 |
| `src/utils/permissions/filesystem.ts` | 权限检查失败时生成建议 |

### 4.4 关键代码片段

#### 4.4.1 主命令入口

```typescript
// src/commands/add-dir/add-dir.tsx
export async function call(
  onDone: LocalJSXCommandOnDone,
  context: LocalJSXCommandContext,
  args?: string,
): Promise<React.ReactNode> {
  const directoryPath = (args ?? '').trim()
  const appState = context.getAppState()

  // 无参数：显示交互式输入表单
  if (!directoryPath) {
    return <AddWorkspaceDirectory 
      permissionContext={appState.toolPermissionContext} 
      onAddDirectory={handleAddDirectory} 
      onCancel={() => onDone('Did not add a working directory.')} 
    />
  }

  // 有参数：验证后显示确认对话框
  const result = await validateDirectoryForWorkspace(directoryPath, appState.toolPermissionContext)
  if (result.resultType !== 'success') {
    return <AddDirError message={addDirHelpMessage(result)} args={args ?? ''} onDone={() => onDone(message)} />
  }
  
  return <AddWorkspaceDirectory 
    directoryPath={result.absolutePath}  // 预填充路径
    permissionContext={appState.toolPermissionContext}
    onAddDirectory={handleAddDirectory}
    onCancel={() => onDone(`Did not add ${chalk.bold(result.absolutePath)} as a working directory.`)}
  />
}
```

#### 4.4.2 处理添加目录

```typescript
// src/commands/add-dir/add-dir.tsx
const handleAddDirectory = async (path: string, remember = false) => {
  const destination: PermissionUpdateDestination = remember ? 'localSettings' : 'session'
  const permissionUpdate = {
    type: 'addDirectories' as const,
    directories: [path],
    destination
  }

  // 1. 应用到会话上下文
  const latestAppState = context.getAppState()
  const updatedContext = applyPermissionUpdate(latestAppState.toolPermissionContext, permissionUpdate)
  context.setAppState(prev => ({ ...prev, toolPermissionContext: updatedContext }))

  // 2. 更新沙箱配置
  const currentDirs = getAdditionalDirectoriesForClaudeMd()
  if (!currentDirs.includes(path)) {
    setAdditionalDirectoriesForClaudeMd([...currentDirs, path])
  }
  SandboxManager.refreshConfig()

  // 3. 持久化（如果用户选择记住）
  if (remember) {
    try {
      persistPermissionUpdate(permissionUpdate)
      message = `Added ${chalk.bold(path)} as a working directory and saved to local settings`
    } catch (error) {
      message = `Added ${chalk.bold(path)} as a working directory. Failed to save to local settings: ...`
    }
  } else {
    message = `Added ${chalk.bold(path)} as a working directory for this session`
  }
  
  onDone(messageWithHint)
}
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖图

```
src/commands/add-dir/
├── add-dir.tsx
│   ├── ../../bootstrap/state.ts (getAdditionalDirectoriesForClaudeMd, setAdditionalDirectoriesForClaudeMd)
│   ├── ../../commands.ts (LocalJSXCommandContext)
│   ├── ../../utils/permissions/PermissionUpdate.ts (applyPermissionUpdate, persistPermissionUpdate)
│   ├── ../../utils/permissions/PermissionUpdateSchema.ts (PermissionUpdateDestination)
│   ├── ../../utils/sandbox/sandbox-adapter.ts (SandboxManager)
│   └── ./validation.ts (validateDirectoryForWorkspace, addDirHelpMessage)
│
├── validation.ts
│   ├── ../../utils/permissions/filesystem.ts (allWorkingDirectories, pathInWorkingPath)
│   ├── ../../utils/path.ts (expandPath)
│   └── ../../utils/errors.ts (getErrnoCode)
│
└── index.ts
    └── ../../commands.ts (Command type)
```

### 5.2 外部系统交互

| 系统 | 交互方式 | 说明 |
|------|----------|------|
| 文件系统 | `fs/promises.stat` | 验证目录存在性和类型 |
| 沙箱运行时 | `SandboxManager.refreshConfig()` | 同步沙箱可访问目录 |
| 设置系统 | `updateSettingsForSource()` | 持久化到 localSettings |
| 权限上下文 | `applyPermissionUpdate()` | 更新内存中的权限状态 |
| 全局状态 | `setAdditionalDirectoriesForClaudeMd()` | 更新 bootstrap state |

### 5.3 配置关联

```typescript
// 设置文件中的相关配置 (.claude/settings.local.json)
{
  "permissions": {
    "additionalDirectories": [
      "/home/user/projects/shared",
      "/tmp/workspace"
    ]
  }
}
```

### 5.4 环境变量关联

| 环境变量 | 用途 |
|----------|------|
| `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD` | 控制是否从额外目录加载 CLAUDE.md |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| 路径遍历 | 恶意构造的路径可能尝试访问受限区域 | 使用 `expandPath` 和 `resolve` 规范化路径 |
| 符号链接绕过 | 符号链接可能指向受保护目录 | 路径检查前解析符号链接 |
| 竞态条件 | 验证和使用之间目录可能被替换 | 沙箱层提供额外的安全检查 |

#### 6.1.2 功能边界

| 边界情况 | 行为 |
|----------|------|
| 添加不存在的目录 | 显示 "Path not found" 错误 |
| 添加文件而非目录 | 提示 "Did you mean to add the parent directory?" |
| 添加已在工作目录中的路径 | 提示 "already accessible within the existing working directory" |
| 添加子目录（父目录已在工作区） | 提示已在父目录中，无需重复添加 |
| 权限不足（EACCES/EPERM） | 视为 "not found"，不崩溃 |

### 6.2 潜在问题

#### 6.2.1 代码层面

1. **重复刷新沙箱配置**
   - 每次添加目录都会调用 `SandboxManager.refreshConfig()`，在批量添加时可能有性能开销
   - 建议：考虑批量更新接口

2. **错误处理不一致**
   - 持久化失败时只显示警告，不阻止会话级添加
   - 这可能是预期行为，但需要明确文档化

3. **路径规范化差异**
   - `resolve()` 会去除尾部斜杠，但某些文件系统可能依赖精确路径匹配
   - 代码注释提到 CC-33 问题已处理，但仍需注意边缘情况

#### 6.2.2 架构层面

1. **全局状态耦合**
   - 依赖 `bootstrap/state.ts` 中的全局状态 `additionalDirectoriesForClaudeMd`
   - 这使得单元测试需要重置全局状态

2. **沙箱与应用层状态同步**
   - 沙箱配置通过 `getAdditionalDirectoriesForClaudeMd()` 读取，与应用层 `ToolPermissionContext` 是两套系统
   - 需要确保两者始终同步

### 6.3 改进建议

#### 6.3.1 短期改进

1. **添加批量添加支持**
```typescript
// 支持 /add-dir path1 path2 path3
const directories = args.split(/\s+/).filter(Boolean)
```

2. **添加目录移除功能**
   - 目前只有 `/add-dir`，建议配套 `/remove-dir` 或 `/permissions` 中支持移除

3. **改进错误消息**
   - 当前错误消息较为简单，可以添加更多上下文（如建议的替代路径）

#### 6.3.2 中期改进

1. **统一状态管理**
   - 考虑将 `additionalDirectoriesForClaudeMd` 合并到 `ToolPermissionContext` 中
   - 使用单一数据源原则减少同步问题

2. **支持通配符/模式匹配**
   - 允许添加符合特定模式的目录，如 `/add-dir ~/projects/*`

3. **添加目录验证缓存**
   - 对于大型目录树，缓存验证结果以提高性能

#### 6.3.3 长期改进

1. **工作区配置文件**
   - 支持 `.claude/workspace.json` 定义多目录工作区
   - 类似 VS Code 的 workspace 概念

2. **目录权限细分**
   - 支持为不同目录设置不同的权限级别（只读、读写、执行等）

3. **可视化工作区管理**
   - 在 TUI 中提供工作区浏览器，显示所有已添加的目录及其权限

### 6.4 测试建议

当前未发现针对 `add-dir` 的专门单元测试。建议添加：

1. **验证逻辑测试**
   - 各种路径格式的处理
   - 错误情况的返回码
   - 边界情况（空路径、根目录等）

2. **集成测试**
   - 完整的添加流程
   - 沙箱配置同步验证
   - 持久化到设置文件

3. **UI 测试**
   - 交互式表单的键盘导航
   - 自动补全功能
   - 取消操作处理

---

## 7. 附录

### 7.1 相关 Issue/PR 引用

- CC-33: 路径尾部斜杠处理
- CC-34: `sessionId` 和 `sessionProjectDir` 原子切换
- #30067: `sandbox.filesystem.*` 路径语义修复
- #34044: 沙箱依赖缺失警告

### 7.2 调试技巧

```bash
# 查看当前额外目录
claude -d
# 在 REPL 中检查 state
> /debug  # 查看 toolPermissionContext.additionalWorkingDirectories

# 启动时添加目录
claude --add-dir /path/to/dir1 --add-dir /path/to/dir2

# 检查设置文件
cat .claude/settings.local.json | jq '.permissions.additionalDirectories'
```

### 7.3 代码统计

| 文件 | 行数 | 复杂度 |
|------|------|--------|
| `add-dir.tsx` | ~126 | 中等（包含 React 组件） |
| `validation.ts` | ~110 | 低（纯函数） |
| `index.ts` | ~11 | 低（配置） |
| `AddWorkspaceDirectory.tsx` | ~340 | 高（交互式 UI） |

---

*文档生成时间: 2026-03-31*
*研究范围: src/commands/add-dir 及其直接依赖*
