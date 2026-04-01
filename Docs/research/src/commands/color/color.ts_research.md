# color.ts 研究文档

## 场景与职责

`color.ts` 是 `/color` 斜杠命令的核心实现模块，负责为 Claude Code 会话设置自定义提示栏颜色。该功能允许用户个性化其会话界面，通过为提示栏（prompt bar）设置不同颜色来区分多个会话窗口。

主要使用场景：
- 用户在多会话环境下区分不同项目或任务的会话窗口
- 用户个性化界面外观偏好
- 与 `/rename` 命令配合，为会话设置名称和颜色组合标识

**重要限制**：该命令仅对独立会话（standalone session）有效，团队成员（teammate）会话的颜色由团队领导者统一分配，无法自行设置。

## 功能点目的

### 1. 颜色设置与重置
- **设置颜色**：接受预定义颜色名称，将其应用到当前会话的提示栏
- **重置颜色**：支持通过 `default`、`reset`、`none`、`gray`、`grey` 等别名将颜色恢复为默认状态

### 2. 持久化存储
- 颜色设置会写入会话的 JSONL 转录文件（transcript），确保跨会话恢复时颜色偏好得以保留
- 使用 `agent-color` 类型的条目存储在转录文件中

### 3. 即时生效
- 通过 React 状态管理（`setAppState`）实现颜色的即时UI更新，无需重启会话

### 4.  teammate 保护
- 检测当前会话是否为 swarm teammate，如果是则拒绝颜色设置请求并给出明确提示

## 具体技术实现

### 关键流程

```
用户输入 /color <color>
        ↓
检查是否为 teammate (isTeammate())
        ↓
    是 → 返回错误提示，结束
    否 → 继续
        ↓
检查参数是否为空
        ↓
    空 → 显示可用颜色列表
    有值 → 继续
        ↓
检查是否为重置别名 (RESET_ALIASES)
        ↓
    是 → 保存 'default' 到存储，清除 AppState 颜色，返回成功
    否 → 继续
        ↓
验证颜色是否在 AGENT_COLORS 允许列表中
        ↓
    无效 → 返回错误提示
    有效 → 保存颜色到存储，更新 AppState，返回成功
```

### 核心数据结构

```typescript
// 颜色名称类型定义（来自 agentColorManager.ts）
type AgentColorName = 'red' | 'blue' | 'green' | 'yellow' | 'purple' | 'orange' | 'pink' | 'cyan'

// 可用颜色列表
const AGENT_COLORS: readonly AgentColorName[] = [
  'red', 'blue', 'green', 'yellow', 'purple', 'orange', 'pink', 'cyan'
]

// 重置别名定义
const RESET_ALIASES = ['default', 'reset', 'none', 'gray', 'grey'] as const

// AppState 中的独立代理上下文
standaloneAgentContext?: {
  name: string
  color?: AgentColorName
}
```

### 关键代码路径

**颜色验证与处理**（行 42-73）：
```typescript
const colorArg = args.trim().toLowerCase()

// 处理重置
if (RESET_ALIASES.includes(colorArg as (typeof RESET_ALIASES)[number])) {
  // ... 重置逻辑
}

// 验证颜色有效性
if (!AGENT_COLORS.includes(colorArg as AgentColorName)) {
  // ... 返回错误
}
```

**状态更新**（行 82-89）：
```typescript
context.setAppState(prev => ({
  ...prev,
  standaloneAgentContext: {
    ...prev.standaloneAgentContext,
    name: prev.standaloneAgentContext?.name ?? '',
    color: colorArg as AgentColorName,
  },
}))
```

**持久化存储**（行 75-79）：
```typescript
const sessionId = getSessionId() as UUID
const fullPath = getTranscriptPath()
await saveAgentColor(sessionId, colorArg, fullPath)
```

## 依赖与外部交互

### 直接依赖模块

| 模块路径 | 用途 |
|---------|------|
| `crypto` (UUID) | 类型定义，Session ID 类型 |
| `../../bootstrap/state.js` | `getSessionId()` 获取当前会话ID |
| `../../Tool.js` | `ToolUseContext` 类型定义 |
| `../../tools/AgentTool/agentColorManager.js` | `AGENT_COLORS` 颜色列表，`AgentColorName` 类型 |
| `../../types/command.js` | `LocalJSXCommandContext`, `LocalJSXCommandOnDone` 类型 |
| `../../utils/sessionStorage.js` | `getTranscriptPath()`, `saveAgentColor()` 持久化函数 |
| `../../utils/teammate.js` | `isTeammate()`  teammate 检测 |

### 依赖关系图

```
color.ts
├── bootstrap/state.ts (getSessionId)
├── Tool.ts (ToolUseContext)
├── tools/AgentTool/agentColorManager.ts (AGENT_COLORS, AgentColorName)
├── types/command.ts (LocalJSXCommandContext, LocalJSXCommandOnDone)
├── utils/sessionStorage.ts (getTranscriptPath, saveAgentColor)
└── utils/teammate.ts (isTeammate)
```

### 外部交互

1. **文件系统交互**：通过 `saveAgentColor` 将颜色设置追加到会话的 JSONL 转录文件
2. **状态管理交互**：通过 `context.setAppState` 更新 React 应用状态，实现UI即时更新
3. **转录路径获取**：通过 `getTranscriptPath()` 获取当前会话的存储路径

## 风险、边界与改进建议

### 已知风险

1. ** teammate 检测绕过风险**
   - 当前通过 `isTeammate()` 函数检测，依赖 `dynamicTeamContext` 和 `AsyncLocalStorage`
   - 如果 teammate 上下文设置有延迟，可能存在短暂窗口期允许 teammate 设置颜色

2. **颜色名称大小写敏感**
   - 虽然代码使用 `toLowerCase()` 处理输入，但颜色验证严格匹配 `AGENT_COLORS` 中的 lowercase 值
   - 如果 `AGENT_COLORS` 未来包含大写，验证会失败

3. **持久化失败无回滚**
   - 如果 `saveAgentColor` 成功但 `setAppState` 失败，会出现状态不一致
   - 实际代码中 `saveAgentColor` 是异步的，但错误处理仅在调用方有 try-catch 时有效

### 边界情况

1. **空参数处理**：显示可用颜色列表，友好引导用户
2. **无效颜色输入**：返回明确的错误消息，列出所有可用选项
3. **重置操作**：使用 `'default'` 作为哨兵值（而非空字符串），确保 truthiness 检查能正确持久化重置状态
4. **会话恢复**：颜色设置存储在转录文件中，`--resume` 时会通过 `restoreSessionMetadata` 恢复

### 改进建议

1. **增加颜色预览功能**
   ```typescript
   // 可在显示可用颜色时添加颜色预览
   const colorPreview = AGENT_COLORS.map(c => `${c} (■)`).join(', ')
   ```

2. **支持十六进制颜色**
   - 当前仅支持预定义颜色，可考虑扩展支持任意十六进制颜色值
   - 需要更新 `AgentColorName` 类型和主题系统

3. **改进 teammate 提示**
   - 当前提示为英文，可考虑国际化支持
   - 可添加 teammate 当前被分配的颜色信息显示

4. **事务性状态更新**
   - 考虑将 `saveAgentColor` 和 `setAppState` 包装在统一的事务中
   - 确保持久化和内存状态的一致性

5. **颜色冲突检测**
   - 在 swarm 环境中，可检测 teammate 之间是否使用了相同颜色
   - 提供颜色建议以避免混淆

### 测试建议

1. 测试 teammate 环境下的拒绝行为
2. 测试各种重置别名（default, reset, none, gray, grey）
3. 测试无效颜色输入的错误处理
4. 测试会话恢复后颜色是否正确还原
5. 测试并发颜色设置（快速连续调用）
