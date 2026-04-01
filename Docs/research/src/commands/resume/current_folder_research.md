# src/commands/resume 深度研究文档

## 1. 场景与职责

### 1.1 功能定位
`/resume` 命令是 Claude Code CLI 的核心会话管理功能，允许用户恢复之前的对话会话。该命令提供两种主要使用方式：

1. **交互式选择器**: 无参数调用时显示 TUI 选择器，用户可从列表中选择会话
2. **直接恢复**: 通过会话 ID 或自定义标题精确恢复特定会话

### 1.2 使用场景

| 场景 | 说明 |
|------|------|
| 日常恢复 | 用户中断工作后重新进入项目，恢复之前的对话上下文 |
| 跨项目恢复 | 从当前目录恢复其他项目的会话（需要 cd 到对应目录） |
| 同仓库工作树恢复 | 在同一 Git 仓库的不同工作树间恢复会话 |
| 分支恢复 | 恢复特定 Git 分支关联的会话 |
| 标签搜索 | 通过 `/tag` 命令标记的会话可通过标签快速定位 |

### 1.3 命令别名
- 主命令: `/resume`
- 别名: `/continue`

---

## 2. 功能点目的

### 2.1 核心功能

#### 2.1.1 会话列表展示
- **渐进式加载**: 优先加载 Lite 元数据（仅文件 stat + 头尾 64KB），快速展示会话列表
- **会话分组**: 按 sessionId 分组显示会话分支（fork/rewind 产生的多条记录）
- **元数据展示**: 显示自定义标题、标签、Git 分支、PR 关联、修改时间等

#### 2.1.2 搜索与过滤
- **实时搜索**: 支持按标题、标签、分支名、PR 信息实时过滤
- **Agentic 搜索**: 使用 Claude 模型进行语义搜索（当前代码中已禁用 `isAgenticSearchEnabled = false`）
- **标签过滤**: 通过 `TagTabs` 组件按标签分类浏览

#### 2.1.3 跨项目恢复处理
- **同仓库工作树**: 可直接恢复，无需切换目录
- **不同项目**: 生成 `cd <path> && claude --resume <sessionId>` 命令并复制到剪贴板

#### 2.1.4 精确恢复
支持三种精确恢复方式：
1. **UUID 匹配**: 直接指定会话 ID
2. **自定义标题精确匹配**: 通过 `/rename` 设置的标题
3. **直接文件查找**: 绕过 enriched logs，直接读取 JSONL 文件

### 2.2 数据完整性保障

#### 2.2.1 会话链重建
- 基于 `parentUuid` 构建对话链
- 处理并行工具结果恢复（`recoverOrphanedParallelToolResults`）
- 处理 Snip 删除的消息（`applySnipRemovals`）

#### 2.2.2 压缩边界处理
- 跳过压缩前的历史消息（>5MB 文件启用预压缩跳过）
- 保留压缩边界后的元数据（`scanPreBoundaryMetadata`）
- 处理保留段（preserved segment）的重新链接

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 LogOption（会话元数据）
```typescript
type LogOption = {
  date: string
  messages: SerializedMessage[]  // 完整消息或空数组（lite 模式）
  fullPath?: string              // JSONL 文件路径
  value: number                  // 排序索引
  created: Date
  modified: Date
  firstPrompt: string            // 首个用户消息摘要
  messageCount: number           // 可见消息数
  isSidechain: boolean           // 是否子代理会话
  isLite?: boolean               // 是否为 lite 模式
  sessionId?: string             // 会话 ID（lite 模式使用）
  customTitle?: string           // 自定义标题
  tag?: string                   // 标签
  gitBranch?: string             // Git 分支
  projectPath?: string           // 项目路径
  prNumber?: number              // PR 编号
  contentReplacements?: ContentReplacementRecord[]  // 内容替换记录
  // ... 其他元数据
}
```

#### 3.1.2 ResumeEntrypoint（恢复入口点）
```typescript
type ResumeEntrypoint =
  | 'cli_flag'                   // --resume CLI 参数
  | 'slash_command_picker'       // /resume 交互式选择器
  | 'slash_command_session_id'   // /resume <session_id>
  | 'slash_command_title'        // /resume <custom_title>
  | 'fork'                       // --fork-session
```

### 3.2 关键流程

#### 3.2.1 命令入口流程
```
index.ts (Command 定义)
    ↓
resume.tsx:call() (LocalJSXCommandCall)
    ├── 无参数 → ResumeCommand 组件
    │   └── LogSelector 交互式选择
    ├── UUID 参数 → 直接恢复
    ├── 标题参数 → searchSessionsByCustomTitle
    └── 未找到 → ResumeError 组件
```

#### 3.2.2 会话加载流程
```
loadSameRepoMessageLogs(worktreePaths)
    ↓
loadSameRepoMessageLogsProgressive()
    ├── 读取项目目录下的 .jsonl 文件
    ├── 提取 Lite 元数据（stat + head/tail 64KB）
    └── enrichLogs() 填充元数据
        ├── extractFirstPromptFromHead() 提取首条消息
    └── 返回 LogOption[]
```

#### 3.2.3 完整会话加载（选择后）
```
loadFullLog(log: LogOption)
    ↓
loadTranscriptFile(filePath)
    ├── 大文件优化 (>5MB):
    │   ├── readTranscriptForLoad() 流式读取
    │   ├── 跳过 attribution-snapshot 行
    │   └── 在 compact_boundary 处截断
    ├── walkChainBeforeParse() 预过滤死分支
    ├── parseJSONL() 解析消息
    ├── buildConversationChain() 构建对话链
    │   └── recoverOrphanedParallelToolResults()
    └── 返回完整 LogOption
```

#### 3.2.4 跨项目检查
```
checkCrossProjectResume(log, showAllProjects, worktreePaths)
    ├── showAllProjects=false → { isCrossProject: false }
    ├── 当前目录匹配 → { isCrossProject: false }
    ├── 同仓库工作树检查
    │   └── isSameRepoWorktree=true → 直接恢复
    └── 不同项目 → 生成 cd + resume 命令
```

### 3.3 核心算法

#### 3.3.1 会话链构建（buildConversationChain）
```typescript
export function buildConversationChain(
  messages: Map<UUID, TranscriptMessage>,
  leafMessage: TranscriptMessage,
): TranscriptMessage[] {
  const transcript: TranscriptMessage[] = []
  const seen = new Set<UUID>()
  let currentMsg: TranscriptMessage | undefined = leafMessage
  
  while (currentMsg) {
    if (seen.has(currentMsg.uuid)) {
      // 循环检测，返回部分链
      break
    }
    seen.add(currentMsg.uuid)
    transcript.push(currentMsg)
    currentMsg = currentMsg.parentUuid
      ? messages.get(currentMsg.parentUuid)
      : undefined
  }
  
  transcript.reverse()
  return recoverOrphanedParallelToolResults(messages, transcript, seen)
}
```

#### 3.3.2 预解析链过滤（walkChainBeforeParse）
针对大文件（>5MB）的优化：
1. 字节级扫描识别 `{"parentUuid":` 开头的消息行
2. 建立 uuid → slot 映射
3. 从最后一个非 sidechain 消息反向遍历 parentUuid
4. 仅保留链上消息 + 元数据行
5. 减少 80-93% 的解析开销（实测数据）

#### 3.3.3 Lite 元数据提取
```typescript
// 仅读取头尾 64KB
const { head, tail } = await readHeadAndTail(filePath, fileSize, buf)

// 从头提取 firstPrompt
const firstPrompt = extractFirstPromptFromHead(head)

// 从尾提取自定义标题、标签等
const customTitle = extractLastJsonStringField(tail, 'customTitle')
const tag = extractLastJsonStringField(tail, 'tag')
```

### 3.4 存储协议

#### 3.4.1 JSONL 条目类型
| 类型 | 用途 |
|------|------|
| `user`/`assistant`/`attachment`/`system` | 对话消息 |
| `summary` | 会话摘要 |
| `custom-title` | 用户自定义标题 |
| `ai-title` | AI 生成的标题（不覆盖用户标题） |
| `tag` | 会话标签 |
| `agent-name`/`agent-color`/`agent-setting` | 代理配置 |
| `mode` | coordinator/normal 模式 |
| `worktree-state` | 工作树状态 |
| `pr-link` | PR 关联信息 |
| `content-replacement` | 内容替换记录 |
| `marble-origami-commit` | 上下文压缩提交点 |
| `marble-origami-snapshot` | 压缩状态快照 |
| `file-history-snapshot` | 文件历史快照 |
| `attribution-snapshot` | 代码归属快照 |

#### 3.4.2 文件路径结构
```
~/.claude/projects/
├── {sanitized-project-path}/
│   ├── {sessionId}.jsonl           # 主会话文件
│   ├── {sessionId}/
│   │   ├── subagents/
│   │   │   └── agent-{agentId}.jsonl   # 子代理会话
│   │   └── remote-agents/
│   │       └── remote-agent-{taskId}.meta.json
│   └── ...
└── ...
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件 | 职责 |
|------|------|
| `src/commands/resume/index.ts` | 命令定义、懒加载配置 |
| `src/commands/resume/resume.tsx` | 主实现：ResumeCommand 组件、call 函数、filterResumableSessions |
| `src/screens/ResumeConversation.tsx` | CLI --resume 入口的完整恢复流程 |
| `src/components/LogSelector.tsx` | 会话列表选择器 UI |
| `src/components/ResumeTask.tsx` | Teleport 远程会话恢复 UI |

### 4.2 依赖工具文件

| 文件 | 职责 |
|------|------|
| `src/utils/sessionStorage.ts` | 会话存储核心：加载、保存、查询、链构建 |
| `src/utils/sessionStoragePortable.ts` | 可移植存储工具：路径解析、JSONL 读取、预解析过滤 |
| `src/utils/sessionRestore.ts` | 会话状态恢复：代理设置、工作树、元数据 |
| `src/utils/crossProjectResume.ts` | 跨项目恢复检查 |
| `src/utils/agenticSessionSearch.ts` | Agentic 语义搜索（当前禁用） |
| `src/utils/getWorktreePaths.ts` | Git 工作树路径获取 |
| `src/utils/conversationRecovery.ts` | 对话恢复工具：loadConversationForResume |
| `src/utils/uuid.ts` | UUID 验证 |

### 4.3 关键代码引用

#### 4.3.1 命令定义
```typescript
// src/commands/resume/index.ts
const resume: Command = {
  type: 'local-jsx',
  name: 'resume',
  description: 'Resume a previous conversation',
  aliases: ['continue'],
  argumentHint: '[conversation id or search term]',
  load: () => import('./resume.js'),
}
```

#### 4.3.2 可恢复会话过滤
```typescript
// src/commands/resume/resume.tsx:191
export function filterResumableSessions(
  logs: LogOption[],
  currentSessionId: string,
): LogOption[] {
  return logs.filter(
    l => !l.isSidechain && getSessionIdFromLog(l) !== currentSessionId,
  )
}
```

#### 4.3.3 跨项目检查
```typescript
// src/utils/crossProjectResume.ts:30
export function checkCrossProjectResume(
  log: LogOption,
  showAllProjects: boolean,
  worktreePaths: string[],
): CrossProjectResumeResult {
  const currentCwd = getOriginalCwd()
  if (!showAllProjects || !log.projectPath || log.projectPath === currentCwd) {
    return { isCrossProject: false }
  }
  // 同仓库工作树检查...
}
```

#### 4.3.4 会话链构建
```typescript
// src/utils/sessionStorage.ts:2069
export function buildConversationChain(
  messages: Map<UUID, TranscriptMessage>,
  leafMessage: TranscriptMessage,
): TranscriptMessage[] {
  // 反向遍历 parentUuid 构建链
}
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```
src/commands/resume/
├── index.ts
│   └── 依赖: ../../commands.js (Command 类型)
│
├── resume.tsx
│   ├── ../../bootstrap/state.js (getOriginalCwd, getSessionId)
│   ├── ../../commands.js (CommandResultDisplay, ResumeEntrypoint)
│   ├── ../../components/LogSelector.js
│   ├── ../../components/MessageResponse.js
│   ├── ../../components/Spinner.js
│   ├── ../../context/modalContext.js (useIsInsideModal)
│   ├── ../../hooks/useTerminalSize.js
│   ├── ../../ink/termio/osc.js (setClipboard)
│   ├── ../../ink.js (Box, Text)
│   ├── ../../types/command.js (LocalJSXCommandCall)
│   ├── ../../types/logs.js (LogOption)
│   ├── ../../utils/agenticSessionSearch.js
│   ├── ../../utils/crossProjectResume.js
│   ├── ../../utils/getWorktreePaths.js
│   ├── ../../utils/log.js (logError)
│   └── ../../utils/sessionStorage.js (核心依赖)
│       ├── loadAllProjectsMessageLogs
│       ├── loadSameRepoMessageLogs
│       ├── loadFullLog
│       ├── getLastSessionLog
│       ├── getSessionIdFromLog
│       ├── isCustomTitleEnabled
│       ├── isLiteLog
│       └── searchSessionsByCustomTitle
└── resume.tsx 还依赖:
    └── ../../utils/uuid.js (validateUuid)
```

### 5.2 外部交互

| 交互对象 | 用途 |
|----------|------|
| 文件系统 | 读取 `~/.claude/projects/` 下的 JSONL 会话文件 |
| Git | `git worktree list --porcelain` 获取工作树路径 |
| 剪贴板 | `setClipboard()` 复制跨项目恢复命令 |
| Analytics | `logEvent('tengu_session_resumed', {...})` 恢复事件追踪 |

### 5.3 配置依赖

| 配置/环境变量 | 影响 |
|---------------|------|
| `CLAUDE_CONFIG_DIR` | 会话存储根目录 |
| `USER_TYPE=ant` | 启用同仓库工作树检测 |
| `CLAUDE_CODE_DISABLE_PRECOMPACT_SKIP` | 禁用大文件预压缩跳过优化 |
| `TEST_ENABLE_SESSION_PERSISTENCE` | 测试模式启用会话持久化 |
| `CLAUDE_CODE_SKIP_PROMPT_HISTORY` | 跳过会话历史记录 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 大文件性能风险
- **风险**: 会话文件可能增长至数 GB（inc-3930 案例）
- **缓解**: 
  - 50MB 读取上限 (`MAX_TRANSCRIPT_READ_BYTES`)
  - 5MB 以上启用预压缩跳过 (`SKIP_PRECOMPACT_THRESHOLD`)
  - Lite 模式仅读取头尾 64KB

#### 6.1.2 会话链循环
- **风险**: 损坏的 JSONL 可能导致 parentUuid 循环
- **缓解**: `buildConversationChain` 中的 `seen` Set 检测循环

#### 6.1.3 跨项目恢复命令注入
- **风险**: `projectPath` 包含特殊字符可能导致 shell 注入
- **缓解**: 使用 `quote()` 函数（`src/utils/bash/shellQuote.js`）转义路径

#### 6.1.4 缓存不一致
- **风险**: `getSessionMessages` memoization 可能在压缩后返回过期 UUID
- **缓解**: `clearSessionMessagesCache()` 在压缩后调用

### 6.2 边界情况

| 边界情况 | 处理行为 |
|----------|----------|
| 空会话文件 | 过滤掉，不显示在列表中 |
| 仅有元数据无消息 | `extractFirstPrompt` 返回 "No prompt" |
| 损坏的 JSONL | `parseJSONL` 跳过损坏行，记录错误 |
| 工作树已删除 | `restoreWorktreeForResume` 捕获 ENOENT，覆盖缓存为 null |
| 会话 ID 冲突 | 按修改时间排序，保留最新 |
| 并行工具结果 | `recoverOrphanedParallelToolResults` 恢复孤儿消息 |
| Sidechain 会话 | `filterResumableSessions` 过滤掉 isSidechain=true |

### 6.3 改进建议

#### 6.3.1 性能优化
1. **索引机制**: 当前每次都需要扫描目录，可考虑维护会话索引文件
2. **增量加载**: 已实现渐进式加载，但可进一步优化大文件的首屏时间
3. **并行加载**: `loadAllProjectsMessageLogs` 已并行加载各项目，但单项目内可进一步优化

#### 6.3.2 功能增强
1. **搜索增强**: Agentic 搜索当前禁用，可考虑重新启用或实现本地模糊搜索
2. **会话预览**: `SessionPreview` 组件已实现，但可扩展显示更多上下文
3. **批量操作**: 支持多选删除、批量标签等

#### 6.3.3 可靠性改进
1. **校验和**: 为会话文件添加校验和，检测损坏
2. **备份机制**: 关键会话自动备份
3. **恢复确认**: 大会话恢复前显示确认提示

#### 6.3.4 代码质量
1. **类型安全**: `ResumeEntrypoint` 等类型可进一步细化
2. **错误处理**: 部分异步错误仅记录日志，可向用户展示更友好的错误信息
3. **测试覆盖**: 复杂的链构建逻辑需要更多单元测试

### 6.4 技术债务

1. **React Compiler**: 代码已使用 React Compiler 编译（`"react/compiler-runtime"`），但部分缓存逻辑复杂
2. **特性开关**: 多处使用 `feature('COORDINATOR_MODE')` 等运行时特性检查，增加代码复杂度
3. **遗留兼容**: 需处理旧版本 JSONL 格式（如 progress 条目）

---

## 7. 附录

### 7.1 相关命令

| 命令 | 关系 |
|------|------|
| `/tag` | 为会话添加标签，便于 /resume 中过滤 |
| `/rename` | 设置自定义标题，/resume 中可搜索 |
| `/branch` | 会话关联分支，/resume 中可过滤 |
| `/clear` | 创建新会话，旧会话可在 /resume 中恢复 |
| `/session` | 会话管理，与 /resume 共享存储 |

### 7.2 版本演进

- **早期**: 简单 JSON 数组存储
- **中期**: 改为 JSONL 追加写入，支持增量恢复
- **近期**: 引入 Lite 模式、预压缩跳过、并行工具恢复
- **当前**: 支持工作树、PR 关联、上下文压缩、内容替换

### 7.3 监控指标

代码中埋点的关键事件：
- `tengu_session_resumed` - 会话恢复成功/失败
- `tengu_session_forked_branches_fetched` - 分支会话统计
- `tengu_resume_consistency_delta` - 恢复一致性检查
- `tengu_worktree_detection` - 工作树检测
- `tengu_relink_walk_broken` - 保留段链接失败
