# diagnosticTracking.ts 深度研究文档

## 场景与职责

`diagnosticTracking.ts` 是 Claude Code CLI 的**IDE 诊断信息跟踪服务**，负责与 IDE 的语言服务协议（LSP）集成，跟踪文件编辑过程中产生的诊断信息（错误、警告等）。该服务帮助 Claude 了解代码变更引入的新问题，从而提供更准确的代码建议。

### 核心场景

1. **基线捕获**：在文件编辑前捕获当前诊断状态作为比较基线
2. **增量诊断**：识别编辑后新产生的诊断信息
3. **双文件跟踪**：同时跟踪原始文件 (`file://`) 和 Claude 生成的右侧文件 (`_claude_fs_right:`)
4. **IDE 集成**：通过 MCP（Model Context Protocol）与 IDE 通信

### 职责边界

- 仅跟踪诊断信息，不执行实际的代码分析
- 依赖 IDE 的 LSP 服务获取诊断数据
- 不处理诊断的自动修复
- 不负责文件内容的读写

---

## 功能点目的

### 1. 诊断基线管理 (`beforeFileEdited`)

**目的**：在 Claude 编辑文件前记录当前诊断状态，用于后续比较。

**流程**：
1. 确保文件在 IDE 中已打开
2. 调用 IDE 的 `getDiagnostics` 方法
3. 规范化文件路径（处理协议前缀和大小写）
4. 存储诊断基线和处理时间戳

### 2. 新诊断检测 (`getNewDiagnostics`)

**目的**：识别编辑操作引入的新诊断问题。

**核心逻辑**：
```
获取所有诊断
    ↓
筛选有基线的文件
    ↓
区分 file:// 和 _claude_fs_right: 协议
    ↓
对比右侧文件诊断变化
    ↓
过滤出基线中不存在的诊断
    ↓
更新基线为当前状态
    ↓
返回新诊断列表
```

### 3. 双文件协议处理

**支持的文件协议**：
- `file://`：标准文件系统路径
- `_claude_fs_right:`：Claude 生成的右侧文件（diff 视图）
- `_claude_fs_left:`：左侧原始文件（较少使用）

**智能选择逻辑**：
- 如果右侧文件诊断发生变化，优先使用右侧文件
- 否则使用标准文件诊断

---

## 具体技术实现

### 关键流程

#### 初始化流程

```
handleQueryStart(clients)
    ├── 检查是否已初始化
    ├── 查找连接的 IDE 客户端
    ├── initialize(mcpClient)
    │     └── 存储 MCP 客户端引用
    └── 或 reset()（已初始化时）
```

#### 基线捕获流程

```
beforeFileEdited(filePath)
    ├── 检查初始化状态和 MCP 连接
    ├── callIdeRpc('getDiagnostics', { uri: `file://${filePath}` })
    ├── parseDiagnosticResult(result)
    ├── normalizeFileUri() - 规范化路径
    ├── 验证路径匹配
    ├── baseline.set(normalizedPath, diagnostics)
    └── lastProcessedTimestamps.set(normalizedPath, timestamp)
```

#### 新诊断获取流程

```
getNewDiagnostics()
    ├── 检查初始化状态和 MCP 连接
    ├── callIdeRpc('getDiagnostics', {}) - 获取所有诊断
    ├── 按协议分离诊断
    │     ├── file:// 协议
    │     └── _claude_fs_right: 协议
    ├── 遍历有基线的文件
    │     ├── 确定使用哪个文件源
    │     ├── 对比诊断数组
    │     ├── 过滤出新诊断
    │     └── 更新基线
    └── 返回 DiagnosticFile[]
```

### 数据结构

#### 诊断类型定义

```typescript
export interface Diagnostic {
  message: string
  severity: 'Error' | 'Warning' | 'Info' | 'Hint'
  range: {
    start: { line: number; character: number }
    end: { line: number; character: number }
  }
  source?: string    // 诊断来源（如 'eslint'）
  code?: string      // 错误代码
}

export interface DiagnosticFile {
  uri: string
  diagnostics: Diagnostic[]
}
```

#### 服务状态

```typescript
class DiagnosticTrackingService {
  private static instance: DiagnosticTrackingService | undefined
  private baseline: Map<string, Diagnostic[]> = new Map()
  private initialized = false
  private mcpClient: MCPServerConnection | undefined
  private lastProcessedTimestamps: Map<string, number> = new Map()
  private rightFileDiagnosticsState: Map<string, Diagnostic[]> = new Map()
}
```

### 路径规范化

```typescript
private normalizeFileUri(fileUri: string): string {
  // 1. 移除协议前缀
  const protocolPrefixes = [
    'file://',
    '_claude_fs_right:',
    '_claude_fs_left:',
  ]
  
  // 2. 使用平台感知的路径规范化
  // 处理 Windows 大小写不敏感和路径分隔符
  return normalizePathForComparison(normalized)
}
```

### 诊断比较算法

```typescript
private areDiagnosticsEqual(a: Diagnostic, b: Diagnostic): boolean {
  return (
    a.message === b.message &&
    a.severity === b.severity &&
    a.source === b.source &&
    a.code === b.code &&
    a.range.start.line === b.range.start.line &&
    a.range.start.character === b.range.start.character &&
    a.range.end.line === b.range.end.line &&
    a.range.end.character === b.range.end.character
  )
}

private areDiagnosticArraysEqual(a: Diagnostic[], b: Diagnostic[]): boolean {
  if (a.length !== b.length) return false
  // 双向检查确保完全相等
  return (
    a.every(diagA => b.some(diagB => this.areDiagnosticsEqual(diagA, diagB))) &&
    b.every(diagB => a.some(diagA => this.areDiagnosticsEqual(diagA, diagB)))
  )
}
```

---

## 关键代码路径与文件引用

### 核心文件

| 文件路径 | 职责 |
|----------|------|
| `src/services/diagnosticTracking.ts` | 诊断跟踪服务实现 |
| `src/services/mcp/client.ts` | MCP 客户端，`callIdeRpc` |
| `src/services/mcp/types.ts` | MCP 类型定义 |

### 调用方文件

| 文件路径 | 用途 |
|----------|------|
| `src/screens/REPL.tsx` | 查询开始时初始化/重置诊断跟踪 |
| `src/utils/messages.ts` | 获取新诊断并格式化为消息 |
| `src/utils/attachments.ts` | 附件处理中的诊断集成 |
| `src/components/DiagnosticsDisplay.tsx` | 诊断信息 UI 显示 |
| `src/tools/FileWriteTool/FileWriteTool.ts` | 文件写入前捕获基线 |
| `src/tools/FileEditTool/FileEditTool.ts` | 文件编辑前捕获基线 |

### 依赖文件

| 文件路径 | 用途 |
|----------|------|
| `src/services/mcp/client.ts` | `callIdeRpc` 调用 IDE 方法 |
| `src/services/mcp/types.ts` | `MCPServerConnection` 类型 |
| `src/utils/errors.ts` | `ClaudeError` 错误基类 |
| `src/utils/file.ts` | `normalizePathForComparison`, `pathsEqual` |
| `src/utils/ide.ts` | `getConnectedIdeClient` |
| `src/utils/slowOperations.ts` | `jsonParse` |
| `src/utils/log.ts` | `logError` |
| `figures` | 终端符号（✗、⚠、ℹ、★） |

### 调用链

```
文件编辑操作
    ↓
FileWriteTool / FileEditTool
    ↓
beforeFileEdited(filePath)
    ↓
MCP → IDE LSP
    ↓
基线存储

查询完成/需要诊断
    ↓
getNewDiagnostics()
    ↓
MCP → IDE LSP
    ↓
对比基线
    ↓
返回新诊断
    ↓
formatDiagnosticsSummary() (格式化显示)
```

---

## 依赖与外部交互

### 外部依赖

| 依赖 | 类型 | 说明 |
|------|------|------|
| `figures` | npm | 终端图形符号 |

### MCP/IDE 交互

**调用的 IDE RPC 方法**：

| 方法 | 参数 | 返回值 |
|------|------|--------|
| `openFile` | `{ filePath, preview, startText, endText, selectToEndOfLine, makeFrontmost }` | void |
| `getDiagnostics` | `{ uri?: string }` | `DiagnosticFile[]` |

**MCP 响应格式**：
```typescript
// callIdeRpc 返回格式
result = [
  { type: 'text', text: '{"uri": "...", "diagnostics": [...]}' }
]
```

### 单例模式

```typescript
export const diagnosticTracker = DiagnosticTrackingService.getInstance()

// 使用方式
diagnosticTracker.initialize(client)
diagnosticTracker.beforeFileEdited(path)
const newDiagnostics = await diagnosticTracker.getNewDiagnostics()
```

---

## 风险、边界与改进建议

### 已知风险

1. **MCP 客户端缓存问题**
   - 代码中有 TODO 注释：`// TODO: Do not cache the connected mcpClient since it can change.`
   - MCP 连接可能在会话期间断开或重连
   - 当前实现可能使用过期的客户端引用

2. **IDE 不支持诊断**
   - 某些 IDE 或文件类型可能不支持诊断
   - 当前实现静默失败（try-catch 空处理）
   - 可能导致诊断信息缺失而用户不知情

3. **路径不匹配**
   - 文件路径规范化可能因平台差异失败
   - 已添加路径验证和错误日志

4. **性能问题**
   - 每次获取诊断都进行全量 RPC 调用
   - 大型项目中诊断数量可能很大

### 边界情况

| 场景 | 行为 |
|------|------|
| IDE 未连接 | 返回空数组，静默失败 |
| 文件无诊断 | 存储空数组作为基线 |
| 诊断文件路径不匹配 | 记录错误，跳过处理 |
| 右侧文件诊断首次出现 | 使用右侧文件诊断 |
| 右侧文件诊断未变化 | 使用标准文件诊断 |
| 格式化输出超过 4000 字符 | 截断并添加 "…[truncated]" |

### 改进建议

1. **MCP 客户端动态更新**
   - 实现客户端引用自动更新机制
   - 监听 MCP 连接状态变化

2. **增量更新优化**
   - 支持 IDE 推送诊断变更（而非轮询）
   - 减少不必要的 RPC 调用

3. **诊断持久化**
   - 缓存诊断结果到本地存储
   - IDE 重启后快速恢复

4. **更丰富的诊断信息**
   - 添加诊断修复建议（Code Actions）
   - 集成快速修复功能

5. **多 IDE 支持增强**
   - 标准化不同 IDE 的诊断格式
   - 处理 IDE 特定的诊断类型

6. **性能优化**
   - 诊断结果分页或流式返回
   - 大型项目支持诊断过滤

### 测试要点

- 不同 IDE 的诊断格式兼容性
- 文件路径规范化（Windows/Linux/macOS）
- 双文件协议切换逻辑
- MCP 连接断开/重连场景
- 大量诊断的性能表现
- 诊断数组相等性比较边界情况
