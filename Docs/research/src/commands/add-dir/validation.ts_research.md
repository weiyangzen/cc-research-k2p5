# 研究文档: src/commands/add-dir/validation.ts

## 场景与职责

`validation.ts` 是 `/add-dir` 命令的验证逻辑模块，负责验证用户提供的目录路径是否有效、安全且符合添加条件。它将验证逻辑与 UI 渲染分离，使验证可以在命令行和交互式 UI 两种场景下复用。

**核心职责：**
1. 验证目录路径是否存在且可访问
2. 验证路径是否为目录（而非文件）
3. 检查目录是否已在工作目录范围内（避免重复添加）
4. 生成用户友好的错误消息

**使用场景：**
- 命令行直接调用 `/add-dir <path>` 时的前置验证
- 交互式表单中用户输入路径时的实时验证
- 其他需要验证目录添加条件的场景

## 功能点目的

### 1. 目录验证函数 (`validateDirectoryForWorkspace`)

核心验证函数，执行多阶段验证：

```typescript
export async function validateDirectoryForWorkspace(
  directoryPath: string,
  permissionContext: ToolPermissionContext,
): Promise<AddDirectoryResult>
```

**验证阶段：**

| 阶段 | 检查内容 | 失败返回 |
|-----|---------|---------|
| 1. 空路径检查 | `directoryPath` 是否为空 | `emptyPath` |
| 2. 路径解析 | 使用 `expandPath` + `resolve` 获取绝对路径 | - |
| 3. 存在性检查 | 路径是否存在且为目录 | `pathNotFound` / `notADirectory` |
| 4. 重复检查 | 路径是否已在现有工作目录内 | `alreadyInWorkingDirectory` |
| 5. 成功 | 所有检查通过 | `success` |

### 2. 错误消息生成 (`addDirHelpMessage`)

根据验证结果生成用户友好的错误消息：

```typescript
export function addDirHelpMessage(result: AddDirectoryResult): string
```

**消息类型：**

| 结果类型 | 消息内容 |
|---------|---------|
| `emptyPath` | "Please provide a directory path." |
| `pathNotFound` | "Path {absolutePath} was not found." |
| `notADirectory` | "{directoryPath} is not a directory. Did you mean to add the parent directory {parentDir}?" |
| `alreadyInWorkingDirectory` | "{directoryPath} is already accessible within the existing working directory {workingDir}." |
| `success` | "Added {absolutePath} as a working directory." |

## 具体技术实现

### 验证结果类型定义

```typescript
export type AddDirectoryResult =
  | { resultType: 'success'; absolutePath: string }
  | { resultType: 'emptyPath' }
  | { resultType: 'pathNotFound' | 'notADirectory'; directoryPath: string; absolutePath: string }
  | { resultType: 'alreadyInWorkingDirectory'; directoryPath: string; workingDir: string }
```

使用 discriminated union（可辨识联合类型）：
- `resultType` 作为 discriminant 字段
- 允许 TypeScript 编译器进行类型收窄
- 调用方可通过 `switch` 语句安全处理不同结果

### 路径处理流程

```typescript
// 行 43
const absolutePath = resolve(expandPath(directoryPath))
```

**处理步骤：**
1. `expandPath(directoryPath)`: 展开 `~` 等简写，处理相对路径
2. `resolve(...)`: 转换为绝对路径，规范化 `.` 和 `..`

**关键注释解读：**
> resolve() strips the trailing slash expandPath can leave on absolute inputs, so /foo and /foo/ map to the same storage key (CC-33).

这表明：
- `resolve()` 会去除尾部斜杠
- 确保 `/foo` 和 `/foo/` 被视为同一目录
- 关联 Issue: CC-33

### 文件系统检查

```typescript
// 行 46-73
try {
  const stats = await stat(absolutePath)
  if (!stats.isDirectory()) {
    return { resultType: 'notADirectory', directoryPath, absolutePath }
  }
} catch (e: unknown) {
  const code = getErrnoCode(e)
  if (code === 'ENOENT' || code === 'ENOTDIR' || code === 'EACCES' || code === 'EPERM') {
    return { resultType: 'pathNotFound', directoryPath, absolutePath }
  }
  throw e
}
```

**错误处理策略：**
- `ENOENT`: 路径不存在
- `ENOTDIR`: 路径存在但不是目录（中间组件是文件）
- `EACCES`/`EPERM`: 权限不足（注释强调必须捕获，避免启动崩溃）

**安全注释：**
> EACCES/EPERM in particular must not crash startup when a settings-configured additional directory is inaccessible.

这表明验证函数可能在启动时被调用（检查设置中配置的目录），必须优雅处理权限错误。

### 重复添加检测

```typescript
// 行 76-87
const currentWorkingDirs = allWorkingDirectories(permissionContext)

for (const workingDir of currentWorkingDirs) {
  if (pathInWorkingPath(absolutePath, workingDir)) {
    return {
      resultType: 'alreadyInWorkingDirectory',
      directoryPath,
      workingDir,
    }
  }
}
```

**检测逻辑：**
1. 获取所有当前工作目录（原始目录 + 已添加的附加目录）
2. 检查待添加路径是否已位于任一工作目录内
3. 使用 `pathInWorkingPath` 进行路径包含检查

**注意：** 这是子目录检查，不是完全相等检查。如果用户尝试添加 `/project/src` 而 `/project` 已是工作目录，会触发此错误。

## 依赖与外部交互

### 直接依赖模块

| 模块路径 | 用途 |
|---------|------|
| `chalk` | 错误消息中的高亮显示 |
| `fs/promises` | 异步文件系统操作 (`stat`) |
| `path` | 路径处理 (`dirname`, `resolve`) |
| `../../Tool.js` | `ToolPermissionContext` 类型 |
| `../../utils/errors.js` | `getErrnoCode` 错误码提取 |
| `../../utils/path.js` | `expandPath` 路径展开 |
| `../../utils/permissions/filesystem.js` | `allWorkingDirectories`, `pathInWorkingPath` |

### 依赖关系图

```
validation.ts
├── chalk (终端着色)
├── fs/promises (文件系统)
├── path (路径处理)
├── Tool.ts (权限上下文类型)
└── utils/
    ├── errors.ts (错误码提取)
    ├── path.ts (路径展开)
    └── permissions/
        └── filesystem.ts (工作目录工具函数)
```

### 关键依赖详解

#### `expandPath` (from `../../utils/path.js`)

功能：展开路径中的简写和环境变量
- `~` → 用户主目录
- 相对路径 → 基于当前工作目录的绝对路径
- POSIX 风格 Windows 路径 → Windows 格式

#### `allWorkingDirectories` (from `../../utils/permissions/filesystem.js`)

功能：获取所有当前工作目录
```typescript
function allWorkingDirectories(context: ToolPermissionContext): Set<string>
```

返回集合包含：
- 原始工作目录 (`getOriginalCwd()`)
- 所有已添加的附加目录（来自 `context.additionalWorkingDirectories`）

#### `pathInWorkingPath` (from `../../utils/permissions/filesystem.js`)

功能：检查路径是否位于工作目录内
```typescript
function pathInWorkingPath(path: string, workingPath: string): boolean
```

处理逻辑：
1. 展开两个路径为绝对路径
2. 处理 macOS 符号链接（`/private/var` → `/var`, `/private/tmp` → `/tmp`）
3. 大小写不敏感比较（防止 macOS/Windows 上的大小写绕过）
4. 计算相对路径，检查是否包含路径遍历

## 风险、边界与改进建议

### 已知风险

1. **TOCTOU (Time-of-Check-Time-of-Use) 风险**
   - 验证时目录存在，但实际操作时可能已被删除或修改
   - 缓解：验证通过后尽快执行操作，错误处理覆盖运行时异常

2. **符号链接解析**
   - 当前实现使用 `resolve` 而非 `realpath`，不解析符号链接
   - 可能导致同一目录通过不同路径被多次添加
   - 示例：`/project` 和 `/home/user/project`（如果后者是前者的符号链接）

3. **大小写敏感性问题**
   - `pathInWorkingPath` 内部进行大小写规范化
   - 但 `allWorkingDirectories` 返回的集合可能包含不同大小写形式
   - 在大小写不敏感文件系统上可能导致重复

### 边界情况

1. **空字符串路径**
   - 显式检查 `if (!directoryPath)`
   - 返回 `emptyPath` 结果

2. **相对路径**
   - 通过 `expandPath` 自动解析为绝对路径
   - 基于当前工作目录

3. **包含遍历的路径**
   - `resolve` 会规范化 `..` 和 `.`
   - 最终路径总是绝对路径

4. **权限不足**
   - 捕获 `EACCES` 和 `EPERM`
   - 返回 `pathNotFound` 而非抛出错误

5. **非目录文件**
   - 检测并提供有用的建议（父目录路径）

### 改进建议

1. **符号链接解析**
   ```typescript
   // 建议：使用 realpath 解析符号链接
   import { realpath } from 'fs/promises';
   
   const absolutePath = await realpath(resolve(expandPath(directoryPath)));
   ```
   注意：这会改变行为，需要评估对现有用户的影响

2. **更精确的错误区分**
   - 当前 `EACCES`/`EPERM` 都映射到 `pathNotFound`
   - 建议区分"不存在"和"无权限"：
   ```typescript
   if (code === 'EACCES' || code === 'EPERM') {
     return { resultType: 'permissionDenied', directoryPath, absolutePath };
   }
   ```

3. **路径规范化增强**
   - 统一处理尾部斜杠
   - 统一处理大小写（在大小写不敏感文件系统上）

4. **异步迭代优化**
   - 当前使用 `for...of` 顺序检查
   - 对于大量工作目录，可考虑并行检查：
   ```typescript
   const checks = await Promise.all(
     [...currentWorkingDirs].map(async workingDir => ({
       workingDir,
       isInside: await pathInWorkingPath(absolutePath, workingDir)
     }))
   );
   ```

5. **缓存考虑**
   - `allWorkingDirectories` 和 `pathInWorkingPath` 可能被频繁调用
   - 评估是否需要缓存结果（注意：目录状态可能变化）

### 测试建议

1. **单元测试覆盖：**
   - 各种路径格式（相对、绝对、带 `~`、带符号链接）
   - 错误条件（不存在、非目录、无权限）
   - 边界条件（空字符串、仅空白字符、根目录）

2. **集成测试：**
   - 验证与权限系统的集成
   - 验证与沙箱系统的协调

3. **平台特定测试：**
   - Windows 路径格式
   - macOS 符号链接处理
   - 大小写敏感/不敏感文件系统行为
