# SedEditPermissionRequest.tsx 深度研究文档

> 研究对象：`src/components/permissions/SedEditPermissionRequest/SedEditPermissionRequest.tsx`  
> 研究范围：代码、调用链、被调用链、配置、相关脚本、必要实现上下文  
> 执行器：kimi (k2p5)  
> 生成时间：2026-04-01

---

## 1. 场景与职责

`SedEditPermissionRequest` 是一个 React 权限请求组件，专门用于将模型发出的 **简单 `sed -i` 原地替换命令** 从“Bash 命令审批”降级为“文件编辑审批”。

在常规流程中，任何 `Bash` 工具调用都会走 `BashPermissionRequest`，向用户展示命令原文并询问是否执行。但当命令是类似：

```bash
sed -i 's/old/new/g' src/utils/foo.ts
```

这种典型的单文件文本替换时，继续展示“Bash command”会让用户难以直观评估风险。`SedEditPermissionRequest` 的职责就是：

1. **拦截**此类命令（在 `BashPermissionRequest` 层通过 `parseSedEditCommand` 识别）。
2. **读取**目标文件当前内容。
3. **本地模拟** `sed` 替换逻辑，计算出替换后的新内容。
4. **渲染**为 `FileEditToolDiff` 差异视图，让用户像审批 `FileEditTool` 一样审批变更。
5. **审批通过后**，不真正执行 `sed` 命令，而是将预计算结果通过内部字段 `_simulatedSedEdit` 注入 `BashTool` 输入，由 `BashTool.call` 直接写盘，确保“所见即所得”。

---

## 2. 功能点目的

| 功能点 | 目的 |
|--------|------|
| **sed 命令识别** | 在权限层提前识别 `sed -i 's/.../.../...' file` 模式，避免用通用 Bash 对话框吓退用户。 |
| **本地内容预读** | 通过 `getFsImplementation().readFile()` 异步读取目标文件，为 diff 提供 `oldContent`。 |
| **本地替换模拟** | 调用 `applySedSubstitution()` 用 JS `RegExp` 模拟 sed 替换，生成 `newContent`。 |
| **差异可视化** | 将整文件 old → new 的变更包装成 `FileEdit` 数组，交给 `FileEditToolDiff` 渲染结构化 diff。 |
| **无变更兜底** | 若文件不存在或模式未匹配，渲染友好的提示文本（而非崩溃或空 diff）。 |
| **安全写盘** | 用户确认后，通过 `_simulatedSedEdit` 内部协议绕过 shell 执行，直接写文件，消除 shell 转义、沙箱、环境差异带来的不确定性。 |

---

## 3. 具体技术实现

### 3.1 组件分层结构

```
PermissionRequest.tsx
    └── BashPermissionRequest.tsx
            └── 若 parseSedEditCommand(command) 命中
                    └── SedEditPermissionRequest
                            ├── 异步读取文件 → contentPromise
                            └── Suspense → SedEditPermissionRequestInner
                                    ├── use(contentPromise) 解出 oldContent
                                    ├── applySedSubstitution(oldContent, sedInfo) → newContent
                                    ├── 构造 edits（整文件替换单条 FileEdit）
                                    └── 渲染 FilePermissionDialog
                                            └── content = <FileEditToolDiff ... />
```

### 3.2 关键数据结构

#### `SedEditInfo`（定义于 `src/tools/BashTool/sedEditParser.ts`）

```ts
export type SedEditInfo = {
  filePath: string      // 被编辑文件路径
  pattern: string       // sed 搜索模式（正则）
  replacement: string   // 替换字符串
  flags: string         // 替换标志（g, i, m 等）
  extendedRegex: boolean // 是否使用 -E / -r
}
```

#### `SedEditPermissionRequestProps`

```ts
type SedEditPermissionRequestProps = PermissionRequestProps & {
  sedInfo: SedEditInfo;
};
```

#### `FileReadResult`（组件内部）

```ts
type FileReadResult = {
  oldContent: string;
  fileExists: boolean;
};
```

### 3.3 核心流程详解

#### 步骤 A：文件读取（外层组件 `SedEditPermissionRequest`）

```tsx
const contentPromise = (async () => {
  const encoding = detectEncodingForResolvedPath(filePath);
  const raw = await getFsImplementation().readFile(filePath, { encoding });
  return { oldContent: raw.replaceAll("\r\n", "\n"), fileExists: true };
})().catch(e => {
  if (!isENOENT(e)) throw e;
  return { oldContent: "", fileExists: false };
});
```

- 使用 `detectEncodingForResolvedPath` 自动检测文件编码。
- 将 `\r\n` 统一归一化为 `\n`，保证后续 diff 一致性。
- 若文件不存在（`ENOENT`），返回空字符串并标记 `fileExists: false`。

#### 步骤 B：替换计算（内层组件 `SedEditPermissionRequestInner`）

```tsx
const newContent = applySedSubstitution(oldContent, sedInfo);
```

`applySedSubstitution` 的实现要点：

1. **标志转换**：将 sed 的 `g`/`i`/`m`/`M` 映射为 JS `RegExp` 的 `g`/`i`/`m`。
2. **BRE → ERE 转换**（若 `extendedRegex === false`）：
   - sed BRE 中 `\+`、 `\?`、 `\|`、 `\(`、 `\)` 是元字符；
   - JS RegExp 中这些字符需要**去反斜杠**才表示元字符；
   - 实现使用占位符（null-byte sentinel）做五阶段替换，避免循环替换冲突。
3. **replacement 转换**：
   - `\/` → `/`
   - `\&` → 临时占位符 → 再转回字面量 `&`
   - `&` → `$$&`（JS `String.prototype.replace` 的匹配引用语法）
4. **执行替换**：`content.replace(new RegExp(jsPattern, regexFlags), jsReplacement)`
5. **容错**：若正则构造失败，返回原始内容，避免崩溃。

#### 步骤 C：Diff 构造

```tsx
const edits = oldContent === newContent
  ? []
  : [{
      old_string: oldContent,
      new_string: newContent,
      replace_all: false
    }];
```

- 由于 sed 替换通常是整文件级别的正则替换，组件将**整文件内容**作为 `old_string`，将替换后的**整文件内容**作为 `new_string`。
- `replace_all: false` 是因为这里只模拟单次 sed 表达式的一次应用（虽然表达式内部可能带 `g` 标志做全局替换，但对 `FileEditToolDiff` 而言仍是一条 edit）。

#### 步骤 D：无变更提示

```tsx
const noChangesMessage = !fileExists
  ? "File does not exist"
  : "Pattern did not match any content";
```

- `edits.length > 0` 时渲染 `<FileEditToolDiff file_path={filePath} edits={edits} />`
- 否则渲染 `<Text dimColor>{noChangesMessage}</Text>`

#### 步骤 E：输入转换与审批回调（`_simulatedSedEdit` 协议）

```tsx
const parseInput = (input) => {
  const parsed = BashTool.inputSchema.parse(input);
  return {
    ...parsed,
    _simulatedSedEdit: { filePath, newContent }
  };
};
```

- `parseInput` 被传给 `FilePermissionDialog`，后者在 `onChange` 时调用它。
- 该函数先对原始输入做 Zod 校验（`BashTool.inputSchema.parse`），再注入内部字段 `_simulatedSedEdit`。
- 最终 `toolUseConfirm.onAllow` 收到的是带 `_simulatedSedEdit` 的输入对象。

### 3.4 `_simulatedSedEdit` 消费链

#### 消费方 1：`BashTool.call()`（`src/tools/BashTool/BashTool.tsx`）

```tsx
async call(input: BashToolInput, ...) {
  if (input._simulatedSedEdit) {
    return applySedEdit(input._simulatedSedEdit, toolUseContext, parentMessage);
  }
  // ... 正常走 shell 执行
}
```

`applySedEdit` 直接写盘：
- `expandPath(filePath)` 解析绝对路径
- 读取原内容（用于 VS Code 通知）
- `fileHistoryTrackEdit` 记录历史（支持 undo）
- `writeTextContent` 按检测到的换行符和编码写回
- `notifyVscodeFileUpdated` 通知 IDE
- 更新 `readFileState` 时间戳，防止后续 stale write
- 返回 `{ data: { stdout: '', stderr: '', interrupted: false } }`（与 sed 成功时无输出一致）

#### 消费方 2：`toolExecution.ts` 的防御性剥离

```ts
// Defense-in-depth: strip _simulatedSedEdit from model-provided Bash input.
if (tool.name === BASH_TOOL_NAME && '_simulatedSedEdit' in processedInput) {
  const { _simulatedSedEdit: _, ...rest } = processedInput;
  processedInput = rest;
}
```

- 即使模型试图在输入中塞入 `_simulatedSedEdit`，也会在 `checkPermissionsAndCallTool` 中被剥离。
- 该字段**只允许**由 `SedEditPermissionRequest` 在用户审批后注入。

#### 消费方 3：Schema 层面隐藏

```ts
const fullInputSchema = z.strictObject({
  command: z.string(),
  timeout: ...,
  description: ...,
  run_in_background: ...,
  dangerouslyDisableSandbox: ...,
  _simulatedSedEdit: z.object({ filePath: z.string(), newContent: z.string() })
    .optional()
    .describe('Internal: pre-computed sed edit result from preview')
});

const inputSchema = lazySchema(() =>
  fullInputSchema().omit({ _simulatedSedEdit: true })
);
```

- 模型面对的 `inputSchema` 永远看不到 `_simulatedSedEdit`。
- 内部类型 `BashToolInput` 使用 `fullInputSchema` 以包含该字段。

#### 消费方 4：Telemetry 过滤

```ts
// src/services/analytics/metadata.ts
const entries = Object.entries(value)
  .filter(([k]) => !k.startsWith('_'))
```

- 所有以 `_` 开头的内部键（包括 `_simulatedSedEdit`）在写入 telemetry 时都会被过滤，防止泄漏。

#### 消费方 5：Analytics 文件扩展名提取

```ts
// src/services/tools/toolExecution.ts
fileExtension = getFileExtensionsFromBashCommand(
  bashInput.command,
  bashInput._simulatedSedEdit?.filePath,
);
```

- 当记录 `tengu_tool_use_success` 时，如果 bash 命令本身是 `sed` 且通过模拟编辑执行，会从 `_simulatedSedEdit.filePath` 提取文件扩展名用于分析。

---

## 4. 关键代码路径与文件引用

### 4.1 直接相关文件

| 文件路径 | 角色 |
|----------|------|
| `src/components/permissions/SedEditPermissionRequest/SedEditPermissionRequest.tsx` | **研究目标**。负责读取文件、模拟 sed、渲染 diff、注入 `_simulatedSedEdit`。 |
| `src/components/permissions/BashPermissionRequest/BashPermissionRequest.tsx` | **直接调用方**。通过 `parseSedEditCommand` 识别 sed 命令，命中时渲染 `SedEditPermissionRequest`。 |
| `src/tools/BashTool/sedEditParser.ts` | **核心依赖**。提供 `parseSedEditCommand`、`applySedSubstitution`、`SedEditInfo` 类型。 |
| `src/tools/BashTool/BashTool.tsx` | **最终消费方**。`call()` 中检测 `_simulatedSedEdit` 并走 `applySedEdit` 直接写盘。 |
| `src/components/FileEditToolDiff.tsx` | **Diff 渲染依赖**。接收 `file_path` + `edits`，渲染结构化 diff。 |
| `src/components/permissions/FilePermissionDialog/FilePermissionDialog.tsx` | **UI 壳层依赖**。提供文件操作类权限对话框的通用布局、选项、IDE diff 支持。 |
| `src/components/permissions/FilePermissionDialog/useFilePermissionDialog.ts` | **状态管理依赖**。处理选项生成、反馈输入、onChange 回调、快捷键。 |
| `src/components/permissions/PermissionRequest.tsx` | **基座/路由**。`permissionComponentForTool` 将 `BashTool` 映射到 `BashPermissionRequest`。 |

### 4.2 间接相关文件

| 文件路径 | 角色 |
|----------|------|
| `src/services/tools/toolExecution.ts` | 在 `checkPermissionsAndCallTool` 中防御性剥离模型提供的 `_simulatedSedEdit`；在成功日志中提取 `fileExtension`。 |
| `src/services/analytics/metadata.ts` | Telemetry 序列化时过滤 `_` 前缀键；提供 `getFileExtensionsFromBashCommand`。 |
| `src/utils/promptShellExecution.ts` | 注释中提及 `_simulatedSedEdit` 是 BashTool 独有而 PowerShellTool 没有的字段。 |

### 4.3 调用链时序

```
1. 模型输出 tool_use (Bash)
   ↓
2. PermissionRequest.tsx → permissionComponentForTool(BashTool) → BashPermissionRequest
   ↓
3. BashPermissionRequest.tsx
   ├── BashTool.inputSchema.parse(input) → { command, description }
   └── parseSedEditCommand(command) → SedEditInfo | null
       ↓ 若命中
4. SedEditPermissionRequest.tsx
   ├── 异步 readFile(filePath) → contentPromise
   └── Suspense → SedEditPermissionRequestInner
       ├── use(contentPromise) → oldContent
       ├── applySedSubstitution(oldContent, sedInfo) → newContent
       ├── 构造 edits / noChangesMessage
       └── parseInput = input => ({ ...parsed, _simulatedSedEdit: { filePath, newContent } })
           ↓
5. FilePermissionDialog (带 FileEditToolDiff 作为 content)
   ↓ 用户点击 Yes
6. toolUseConfirm.onAllow(updatedInputWith_simulatedSedEdit, ...)
   ↓
7. toolExecution.ts → runToolUse → checkPermissionsAndCallTool
   ├── 剥离模型提供的 _simulatedSedEdit（防御）
   └── 调用 BashTool.call(updatedInput)
       ↓
8. BashTool.call()
   ├── 检测到 input._simulatedSedEdit
   └── applySedEdit({ filePath, newContent }, toolUseContext)
       ├── writeTextContent
       └── 返回成功结果
```

---
## 5. 依赖与外部交互

### 5.1 运行时依赖

| 依赖 | 用途 |
|------|------|
| `react` (`Suspense`, `use`) | 外层组件发起异步读取，内层组件通过 `use(promise)` 解包。 |
| `path` (`basename`, `relative`) | 生成对话框标题中的相对路径和文件名。 |
| `src/utils/cwd.js` (`getCwd`) | 计算相对于工作目录的文件路径。 |
| `src/utils/errors.js` (`isENOENT`) | 判断文件读取失败是否为“文件不存在”。 |
| `src/utils/fileRead.js` (`detectEncodingForResolvedPath`) | 检测文件编码。 |
| `src/utils/fsOperations.js` (`getFsImplementation`) | 获取文件系统实现（可 mock，用于测试或不同环境）。 |
| `src/ink.js` (`Text`) | Ink 终端 UI 组件。 |
| `src/tools/BashTool/BashTool.js` (`BashTool`) | 用于 `inputSchema.parse` 和构造带 `_simulatedSedEdit` 的输入。 |
| `src/tools/BashTool/sedEditParser.js` (`applySedSubstitution`, `SedEditInfo`) | sed 替换模拟引擎。 |
| `src/components/permissions/FilePermissionDialog/FilePermissionDialog.js` | 通用文件权限对话框壳。 |
| `src/components/permissions/PermissionRequest.js` (`PermissionRequestProps`) | 基础 props 类型。 |
| `src/components/FileEditToolDiff.js` | Diff 渲染组件。 |

### 5.2 外部交互接口

- **文件系统**：通过 `getFsImplementation().readFile()` 读取目标文件。
- **权限系统**：通过 `FilePermissionDialog` 间接调用 `toolUseConfirm.onAllow/onReject`。
- **工具执行层**：通过 `_simulatedSedEdit` 协议与 `BashTool.call()` 交互。
- **Telemetry**：`FilePermissionDialog` 内部通过 `usePermissionRequestLogging` 记录权限事件；`_simulatedSedEdit` 被 telemetry 序列化器过滤。

---

## 6. 风险、边界与改进建议

### 6.1 安全风险

| 风险点 | 现状 | 建议 |
|--------|------|------|
| **模型伪造 `_simulatedSedEdit`** | Schema 已隐藏该字段；`toolExecution.ts` 额外做防御性剥离；双重保护。 | 保持现状。可考虑在 `validateInput` 中也显式拒绝含该字段的输入，形成三重保护。 |
| **sed 解析器被绕过** | 解析器仅支持极简单的 `sed -i 's/.../.../...' file` 模式。复杂命令会回退到普通 BashPermissionRequest。 | 这是预期行为——宁可漏识别也不误识别。 |
| **BRE/ERE 转换错误导致预览与实际不一致** | `applySedSubstitution` 做了大量手工转义转换，但 sed 与 JS RegExp 语义并不完全等价（如 `\n` 在 sed replacement 中是换行，在 JS 中是 `$\n` 引用）。 | 增加单元测试覆盖常见 BRE/ERE 边界；在转换失败时回退到真正执行 sed（目前正则构造失败仅返回原内容）。 |

### 6.2 功能边界

| 边界 | 说明 |
|------|------|
| **仅支持 `/` 分隔符** | `sedEditParser.ts` 中 `substMatch = expression.match(/^s\//)` 硬编码了 `/`。用户使用 `#`、`|` 等其他分隔符时无法识别。 |
| **仅支持单表达式** | 多个 `-e` 或复合 sed 脚本直接返回 `null`。 |
| **仅支持单文件** | 多个 file path 参数返回 `null`。 |
| **不支持 `y`（ transliterate ）** | 只识别 `s/` 开头的替换表达式。 |
| **不支持 macOS `-i ''` 空后缀的精确边界** | 解析器对 `-i` 后接空字符串或 `.bak` 做了处理，但某些边缘写法（如 `-i.bak` 与 `-i .bak` 混用）可能误判。 |
| **整文件作为 `old_string`** | 为了适配 `FileEditToolDiff`，组件将整文件内容塞进单条 `FileEdit`。`FileEditToolDiff` 为此专门做了 fast path（`CHUNK_SIZE` 阈值跳过扫描）。 |

### 6.3 代码质量与可维护性

| 问题 | 说明 | 建议 |
|------|------|------|
| **无单元测试** | 仓库中未找到针对 `sedEditParser.ts` 或 `SedEditPermissionRequest.tsx` 的测试文件。 | 为 `parseSedEditCommand` 和 `applySedSubstitution` 增加单元测试，覆盖 BRE/ERE、各种 flag、失败回退场景。 |
| **React Compiler 产物可读性差** | 文件是 React Compiler 编译后的产物（含 `_c` 缓存数组），原始 TSX 源码未在仓库中直接提供（或已被覆盖）。 | 若需要修改，应找到原始 TSX 源文件（`SedEditPermissionRequest.tsx` 本身就是编译产物，但源码可能来自构建流程）。注意：当前文件内容已经是编译后代码，直接修改需谨慎维护缓存数组索引。 |
| **硬编码的 `replace_all: false`** | 虽然 sed 内部可能带 `g` 标志，但对 `FileEditToolDiff` 来说只呈现一条 edit。 | 当前行为正确，因为 `FileEditToolDiff` 的 `replace_all` 控制的是“同一段 old_string 在文件中出现多次时是否全部替换”，而这里 old_string 是整文件，所以 `false` 合理。 |
| **换行归一化** | `raw.replaceAll("\r\n", "\n")` 在读取时做了归一化，但 `writeTextContent` 会根据 `detectLineEndings` 写回原换行风格。 | 逻辑自洽，但需确保 `applySedSubstitution` 的 `\n` 处理与 sed 行为一致（sed 在 Unix 下也是 `\n`）。 |

### 6.4 改进建议（按优先级）

1. **增加测试覆盖**（高优先级）
   - `sedEditParser.ts` 的解析和替换逻辑是核心算法，缺乏测试意味着任何重构都极易引入回归。
   - 建议测试矩阵：BRE 元字符、ERE 元字符、`g`/`i`/`m` flag、失败回退、各种 `-i` 后缀写法。

2. **支持更多 sed 分隔符**（中优先级）
   - 允许 `s#...#...#...` 或 `s|...|...|...` 等常见写法，提升识别率。

3. **原始源码与编译产物分离**（中优先级）
   - 当前文件似乎是 React Compiler 输出，直接维护成本高。应确保 CI/build 流程负责编译，仓库中保留可读源码。

4. **增强 BRE/ERE 转换的容错**（低优先级）
   - 当 `applySedSubstitution` 无法构造有效正则时，当前仅返回原内容。可考虑在日志中记录 `tengu_sed_simulation_failed` 事件，便于监控识别率。

---

## 7. 附录：关键代码片段索引

### 7.1 `SedEditPermissionRequest.tsx` 核心逻辑

- **文件读取与错误处理**：行 42–78（`contentPromise` 构造）
- **替换计算**：行 107–115（`applySedSubstitution`）
- **Diff 构造**：行 117–144（`edits` 与 `noChangesMessage`）
- **`_simulatedSedEdit` 注入**：行 154–172（`parseInput`）
- **Dialog 渲染**：行 211–228（`<FilePermissionDialog ... />`）

### 7.2 `sedEditParser.ts` 核心逻辑

- **`SedEditInfo` 类型**：行 23–34
- **`parseSedEditCommand`**：行 49–238
- **`applySedSubstitution`**：行 244–322

### 7.3 `BashTool.tsx` 核心逻辑

- **`fullInputSchema` 定义 `_simulatedSedEdit`**：行 227–247
- **`inputSchema` 隐藏 `_simulatedSedEdit`**：行 249–259
- **`call()` 中消费 `_simulatedSedEdit`**：行 624–629
- **`applySedEdit()` 直接写盘**：行 360–419

### 7.4 `toolExecution.ts` 防御逻辑

- **剥离 `_simulatedSedEdit`**：行 756–773
- **Analytics 文件扩展名提取**：行 1322–1328
