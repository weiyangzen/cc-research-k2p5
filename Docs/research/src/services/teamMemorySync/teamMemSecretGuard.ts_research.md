# src/services/teamMemorySync/teamMemSecretGuard.ts 研究文档

## 场景与职责

`teamMemSecretGuard.ts` 是 Team Memory 功能的**写入前安全守门人**。它的唯一职责是：在模型通过 `FileWriteTool` 或 `FileEditTool` 向团队记忆目录写入内容之前，拦截包含敏感凭证（Secrets）的内容，防止这些凭证被同步到所有仓库协作者。

该文件处于工具层与同步层之间的**边界位置**：
- 它本身不执行文件系统写入。
- 它也不直接触发同步推送。
- 它仅作为**校验函数**被调用，返回错误信息或 `null`（通过）。

### 核心场景

1. **模型写入团队记忆文件时拦截 Secrets**：当 Claude 尝试通过 `FileWriteTool` 创建或覆盖团队记忆目录内的文件时，先调用 `checkTeamMemSecrets` 检查内容安全性。
2. **模型编辑团队记忆文件时拦截 Secrets**：当 Claude 尝试通过 `FileEditTool` 修改团队记忆目录内的文件时，对 `new_string` 进行同样的安全检查。
3. **功能开关控制**：当 `TEAMMEM` build flag 关闭时，该函数完全无操作（返回 `null`），避免在不需要团队记忆功能的构建中引入额外依赖。

---

## 功能点目的

### 2.1 `checkTeamMemSecrets` — 写入前 Secret 检查入口

```typescript
export function checkTeamMemSecrets(
  filePath: string,
  content: string,
): string | null
```

**参数**：
- `filePath`：目标文件的绝对路径。
- `content`：待写入的文件内容（对于 `FileEditTool` 是 `new_string`）。

**返回值**：
- `null`：检查通过，允许写入。
- `string`：检查失败，返回人类可读的错误信息，工具层应拒绝此次操作。

**目的**：在**内容落盘之前**建立最后一道防线。即使 `secretScanner.ts` 在同步推送时也会扫描，这里的拦截更靠前——它阻止 Secrets 被写入本地磁盘，从而避免任何后续同步的可能性。

### 2.2 功能开关隔离

函数内部使用 `feature('TEAMMEM')` 进行硬开关控制：

```typescript
if (feature('TEAMMEM')) {
  // 实际检查逻辑
}
return null
```

**目的**：
- 当构建不包含 `TEAMMEM` 功能时，该模块在运行时不产生任何副作用。
- 调用方（`FileWriteTool`、`FileEditTool`）可以**无条件导入并调用**，无需自行判断功能开关状态。

### 2.3 动态 require 避免循环依赖

函数内部使用 `require` 而非顶层 `import`：

```typescript
const { isTeamMemPath } =
  require('../../memdir/teamMemPaths.js') as typeof import('../../memdir/teamMemPaths.js')
const { scanForSecrets } =
  require('./secretScanner.js') as typeof import('./secretScanner.js')
```

**目的**：
- `teamMemPaths.js` 和 `secretScanner.js` 可能在模块加载顺序上存在复杂依赖。
- 动态 `require` 将实际模块加载延迟到 `feature('TEAMMEM')` 为真且被调用时，避免在功能关闭的构建中因静态导入引发意外的模块初始化或循环依赖错误。
- 注释中明确说明 `secretScanner` 的敏感前缀（`ANT_KEY_PFX`）是运行时组装的，动态 `require` 与此设计哲学一致。

---

## 具体技术实现

### 3.1 检查流程

```
checkTeamMemSecrets(filePath, content)
    │
    ▼
feature('TEAMMEM')? ──No──► return null
    │ Yes
    ▼
动态 require 加载依赖模块
    │
    ▼
isTeamMemPath(filePath)? ──No──► return null
    │ Yes
    ▼
scanForSecrets(content)
    │
    ├──► 无匹配 ──► return null
    │
    └──► 有匹配 ──► 组装错误信息字符串并返回
```

### 3.2 错误信息格式

当检测到 Secrets 时，返回的错误信息包含：
- 检测到的 Secret 类型标签列表（如 `"GitHub PAT, AWS Access Token"`）。
- 明确的操作阻止说明。
- 用户引导：提示移除敏感内容后重试。

示例：
```
Content contains potential secrets (GitHub PAT) and cannot be written to team memory. Team memory is shared with all repository collaborators. Remove the sensitive content and try again.
```

**安全设计**：错误信息中**只包含规则标签**，绝不包含匹配到的 Secret 值本身，防止在工具返回结果或日志中二次泄露。

### 3.3 与同步层扫描的关系

| 层级 | 文件 | 触发时机 | 作用 |
|------|------|----------|------|
| **工具层拦截** | `teamMemSecretGuard.ts` | `FileWriteTool` / `FileEditTool` 的 `validateInput` 阶段 | **阻止 Secrets 写入磁盘** |
| **同步层拦截** | `index.ts` 中的 `readLocalTeamMemory` | `pushTeamMemory` 读取本地文件时 | **阻止 Secrets 上传服务器** |

两者形成**纵深防御**：
- 工具层拦截面向模型生成的内容，是主防线。
- 同步层扫描面向磁盘上已有的文件（可能由用户手动编辑、外部工具写入或绕过工具层），是备用防线。

---

## 关键代码路径与文件引用

### 4.1 调用方路径

#### 4.1.1 FileWriteTool

**文件**：`src/tools/FileWriteTool/FileWriteTool.ts`  
**位置**：`validateInput` 方法，第 153-160 行

```typescript
const secretError = checkTeamMemSecrets(fullFilePath, content)
if (secretError) {
  return { result: false, message: secretError, errorCode: 0 }
}
```

这是文件创建/覆盖前的第一道检查。若失败，`errorCode: 0` 被返回，上层会将错误信息展示给用户。

#### 4.1.2 FileEditTool

**文件**：`src/tools/FileEditTool/FileEditTool.ts`  
**位置**：`validateInput` 方法，第 143-147 行

```typescript
const secretError = checkTeamMemSecrets(fullFilePath, new_string)
if (secretError) {
  return { result: false, message: secretError, errorCode: 0 }
}
```

与 `FileWriteTool` 逻辑完全一致，只是检查对象是编辑后的新字符串 `new_string` 而非完整 `content`。

### 4.2 被调用方路径

#### 4.2.1 路径判断

**文件**：`src/memdir/teamMemPaths.ts`  
**函数**：`isTeamMemPath(filePath: string): boolean`

该函数使用 `path.resolve()` 将路径转为绝对路径后，检查是否以 `getTeamMemPath()` 返回的团队记忆目录为前缀。这是第一道快速过滤：如果文件不在团队记忆目录内，直接放行。

#### 4.2.2 Secret 扫描

**文件**：`src/services/teamMemorySync/secretScanner.ts`  
**函数**：`scanForSecrets(content: string): SecretMatch[]`

使用 28+ 条 gitleaks 规则对内容进行正则匹配。返回的 `SecretMatch` 数组仅包含 `ruleId` 和 `label`，不含匹配到的实际文本。

---

## 依赖与外部交互

### 5.1 内部依赖

| 模块 | 符号 | 用途 |
|------|------|------|
| `bun:bundle` | `feature` | 编译期/运行期功能开关检查 |
| `../../memdir/teamMemPaths.js` | `isTeamMemPath` | 判断目标路径是否属于团队记忆目录 |
| `./secretScanner.js` | `scanForSecrets` | 对内容进行 Secret 正则扫描 |

### 5.2 外部依赖

无。该文件不依赖任何 npm 包。

### 5.3 交互关系图

```
┌─────────────────────┐     ┌─────────────────────┐
│  FileWriteTool.ts   │     │  FileEditTool.ts    │
│  (validateInput)    │     │  (validateInput)    │
└──────────┬──────────┘     └──────────┬──────────┘
           │                           │
           └───────────┬───────────────┘
                       ▼
        ┌──────────────────────────────┐
        │ teamMemSecretGuard.ts        │
        │  checkTeamMemSecrets()       │
        └──────────┬───────────────────┘
                   │
      ┌────────────┴────────────┐
      ▼                         ▼
┌──────────────┐      ┌─────────────────┐
│ teamMemPaths │      │  secretScanner  │
│ isTeamMemPath│      │ scanForSecrets  │
└──────────────┘      └─────────────────┘
```

---

## 风险、边界与改进建议

### 6.1 风险

| 风险 | 说明 | 现有防护 |
|------|------|----------|
| 动态 require 失败 | 若 `teamMemPaths.js` 或 `secretScanner.js` 被重命名/移动，`require` 会抛出异常 | 仅在 `feature('TEAMMEM')` 为真时执行，且模块路径相对固定 |
| 仅检查完整内容/新字符串 | `FileEditTool` 只检查 `new_string`，不检查编辑后文件的完整内容。若 `new_string` 本身无 Secret，但与其他未改动部分组合后形成 Secret，可能漏检 | 概率极低，且同步层仍有完整文件扫描作为后备 |
| 规则误报导致写入受阻 | 高置信度规则已尽量降低误报，但无法完全避免 | 用户收到明确错误提示后可手动调整内容 |

### 6.2 边界情况

1. **非团队记忆文件**：`isTeamMemPath` 返回 `false` 时立即返回 `null`，不影响普通文件写入。
2. **功能开关关闭**：`feature('TEAMMEM')` 为 `false` 时（如测试环境、特定构建），函数恒返回 `null`。
3. **空内容**：`content === ''` 时，`scanForSecrets` 返回空数组，正常通过。
4. **多个 Secret 类型**：`matches.map(m => m.label).join(', ')` 会将所有检测到的标签用逗号连接展示。

### 6.3 改进建议

1. **统一错误码**
   - 当前 `FileWriteTool` 和 `FileEditTool` 都使用 `errorCode: 0` 表示 Secret 检查失败。建议定义一个具名常量（如 `SECRET_CHECK_ERROR_CODE = 0`），提高可读性并避免与其他校验码冲突。

2. **支持 redact 建议**
   - 当前仅返回阻止错误。可考虑在错误信息中附加建议："You can use the redactSecrets function to automatically replace detected secrets with [REDACTED]." 帮助用户快速修复。

3. **扫描完整编辑后文件内容**
   - 对于 `FileEditTool`，理论上可以模拟完整文件内容（`file.replace(old_string, new_string)`）后再扫描，以捕获跨边界组合形成的 Secret。但这会增加 `validateInput` 的复杂度，需权衡性能与收益。

4. **提取为通用 Hook**
   - 当前逻辑硬编码在两个工具的 `validateInput` 中。如果未来更多工具（如批量导入、NotebookEditTool）需要写入团队记忆目录，可能会遗漏此检查。可考虑在工具权限框架中增加一个通用的 "pre-write memory guard" hook。
