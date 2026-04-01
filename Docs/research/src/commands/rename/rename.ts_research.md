# rename.ts 研究文档

## 场景与职责

`rename.ts` 是 `/rename` 命令的核心实现模块，负责处理用户重命名会话的请求。它支持两种模式：
1. **手动命名**：用户直接提供新名称
2. **AI 自动生成**：基于对话内容智能生成名称

**使用场景：**
- 用户执行 `/rename <name>` 手动设置会话名称
- 用户执行 `/rename` 不带参数，触发 AI 自动生成
- 需要同步更新本地存储和远程 Bridge 会话标题

## 功能点目的

1. **权限检查**
   - 阻止 Swarm Teammate 重命名（名称由 Team Leader 设置）
   - 通过 `isTeammate()` 检查当前会话身份

2. **名称获取**
   - 优先使用用户提供的参数
   - 无参数时调用 `generateSessionName` 自动生成
   - 自动生成失败时提示用户使用手动模式

3. **持久化存储**
   - 调用 `saveCustomTitle` 保存自定义标题到会话存储
   - 调用 `saveAgentName` 保存代理名称用于提示栏显示
   - 更新 AppState 中的 `standaloneAgentContext.name`

4. **Bridge 同步**
   - 检测 Bridge 会话连接状态
   - 异步调用 `updateBridgeSessionTitle` 同步到 claude.ai/code
   - 最佳努力策略，失败不影响本地重命名

## 具体技术实现

### 关键流程

```
用户输入 /rename [name]
    ↓
检查是否为 Teammate（阻止重命名）
    ↓
判断是否有用户提供名称
    ├─ 有：直接使用
    └─ 无：调用 generateSessionName 生成
        ↓
        生成失败 → 提示手动输入
        生成成功 → 继续
    ↓
获取 sessionId 和 transcriptPath
    ↓
并行执行：
    ├─ saveCustomTitle（持久化标题）
    ├─ saveAgentName（代理名称）
    ├─ updateBridgeSessionTitle（Bridge 同步）
    └─ setAppState（更新内存状态）
    ↓
调用 onDone 显示结果
```

### 核心数据结构

```typescript
// 函数签名
export async function call(
  onDone: LocalJSXCommandOnDone,
  context: ToolUseContext & LocalJSXCommandContext,
  args: string,
): Promise<null>

// Bridge 同步配置
{
  baseUrl: getBridgeBaseUrlOverride(),      // 可选的 Base URL 覆盖
  getAccessToken: tokenOverride ? () => tokenOverride : undefined,  // Token 获取
}
```

### Bridge 同步实现细节

```typescript
// 条件检查：仅在存在 Bridge 会话 ID 时同步
const bridgeSessionId = appState.replBridgeSessionId
if (bridgeSessionId) {
  const tokenOverride = getBridgeTokenOverride()
  // 动态导入避免循环依赖
  void import('../../bridge/createSession.js').then(
    ({ updateBridgeSessionTitle }) =>
      updateBridgeSessionTitle(bridgeSessionId, newName, {
        baseUrl: getBridgeBaseUrlOverride(),
        getAccessToken: tokenOverride ? () => tokenOverride : undefined,
      }).catch(() => {}),  // 错误静默处理
  )
}
```

## 关键代码路径与文件引用

### 内部依赖

| 文件路径 | 用途 |
|---------|------|
| `src/bootstrap/state.ts` | `getSessionId` - 获取当前会话 ID |
| `src/bridge/bridgeConfig.ts` | `getBridgeBaseUrlOverride`, `getBridgeTokenOverride` - Bridge 配置 |
| `src/bridge/createSession.ts` | `updateBridgeSessionTitle` - 更新 Bridge 会话标题 |
| `src/Tool.ts` | `ToolUseContext` 类型定义 |
| `src/types/command.ts` | `LocalJSXCommandContext`, `LocalJSXCommandOnDone` 类型 |
| `src/utils/messages.ts` | `getMessagesAfterCompactBoundary` - 获取最近消息 |
| `src/utils/sessionStorage.ts` | `getTranscriptPath`, `saveAgentName`, `saveCustomTitle` - 会话存储 |
| `src/utils/teammate.ts` | `isTeammate` - 检查是否为 Teammate |
| `src/commands/rename/generateSessionName.ts` | `generateSessionName` - AI 生成名称 |

### 调用方

| 文件路径 | 调用方式 |
|---------|---------|
| `src/commands/rename/index.ts` | 懒加载此模块的 `call` 函数 |

## 依赖与外部交互

### 外部 API 依赖

- **Bridge API (claude.ai/code)**:
  - `updateBridgeSessionTitle` - PATCH /v1/sessions/{id}
  - 用于同步会话标题到云端
  - 最佳努力策略，错误静默处理

### 存储交互

| 存储类型 | 操作 | 用途 |
|---------|------|------|
| 本地 JSONL | `saveCustomTitle` | 持久化会话标题 |
| 本地 JSONL | `saveAgentName` | 代理名称显示 |
| AppState | `setAppState` | 内存状态更新 |
| Bridge API | `updateBridgeSessionTitle` | 云端同步 |

### 错误处理策略

1. **Teammate 阻止**
   ```typescript
   if (isTeammate()) {
     onDone('Cannot rename: This session is a swarm teammate...', { display: 'system' })
     return null
   }
   ```

2. **自动生成失败**
   ```typescript
   if (!generated) {
     onDone('Could not generate a name: no conversation context yet. Usage: /rename <name>', 
            { display: 'system' })
     return null
   }
   ```

3. **Bridge 同步失败**
   - 使用 `.catch(() => {})` 静默处理
   - 本地重命名已成功，云端同步为附加功能

## 风险、边界与改进建议

### 已知风险

1. **Bridge 同步竞态条件**
   - 动态导入和 API 调用是异步的
   - 如果用户在同步完成前退出，可能导致云端标题不一致

2. **Token 过期**
   - Bridge Token 可能在中途过期
   - 当前实现无刷新机制

3. **长名称处理**
   - 无显式的名称长度限制
   - 过长名称可能影响 UI 显示

### 边界情况

| 场景 | 处理行为 |
|------|---------|
| 用户为 Teammate | 拒绝重命名，提示由 Team Leader 设置 |
| 自动生成无对话上下文 | 提示使用手动输入模式 |
| Bridge 未连接 | 仅执行本地重命名，跳过同步 |
| Token 无效/过期 | 同步失败，本地重命名成功 |
| 名称为空字符串 | 视为无参数，触发自动生成 |
| 名称仅包含空白字符 | `trim()` 后处理 |

### 改进建议

1. **名称验证**
   - 添加长度限制（如 50 字符）
   - 添加非法字符过滤
   - 添加重复名称检测

2. **Bridge 同步增强**
   - 添加同步状态反馈
   - 实现失败重试机制
   - 添加显式的同步/不同步选项

3. **历史记录**
   - 记录重命名历史
   - 支持撤销重命名

4. **并发控制**
   - 添加重命名操作锁
   - 防止并发重命名导致的状态不一致

5. **可观测性**
   - 添加重命名操作指标
   - 记录自动生成 vs 手动输入比例
   - 跟踪 Bridge 同步成功率
