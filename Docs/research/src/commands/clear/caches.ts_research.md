# caches.ts 深度研究文档

## 场景与职责

`caches.ts` 是 Claude Code CLI 中负责**会话级缓存清理**的核心模块。该模块在以下关键场景被调用：

1. **用户执行 `/clear` 命令** - 清除对话历史时同步清理相关缓存
2. **会话恢复 (`--resume`/`--continue`)** - 确保恢复后的会话拥有全新的缓存状态
3. **启动时 (`main.tsx`)** - 为新的会话周期准备干净的状态

该模块的设计哲学是**最小化启动依赖** - 由于它被 `main.tsx` 在启动时直接导入，因此必须保持导入依赖最小化，避免循环依赖和启动性能问题。

## 功能点目的

### 核心功能：clearSessionCaches

该函数是整个模块的唯一导出，负责清理以下类别的缓存：

| 缓存类别 | 清理目标 | 目的 |
|---------|---------|------|
| 上下文缓存 | `getUserContext`, `getSystemContext`, `getGitStatus`, `getSessionStartDate` | 确保上下文信息重新计算 |
| 文件建议缓存 | `clearFileSuggestionCaches` | 刷新 @ 提及文件建议 |
| 命令缓存 | `clearCommandsCache` | 重新加载命令和技能 |
| Prompt 缓存 | `resetPromptCacheBreakDetection`, `setSystemPromptInjection` | 重置缓存破坏检测和注入 |
| 内存文件缓存 | `resetGetMemoryFilesCache` | 以 `session_start` 原因重置 |
| 会话入口 | `clearAllSessions` | 清理会话级别的 UUID 映射 |
| 权限回调 | `clearAllPendingCallbacks` | 清理待处理的权限回调 |
| Tungsten 工具 | `clearSessionsWithTungstenUsage` | 清理 Tungsten 会话追踪 (ant-only) |
| 归属缓存 | `clearAttributionCaches` | 清理提交归属相关缓存 |
| 仓库检测 | `clearRepositoryCaches` | 重新检测仓库类型 |
| Bash 前缀 | `clearCommandPrefixCaches` | 清理 Haiku 提取的命令前缀 |
| Dump 状态 | `clearAllDumpState` | 清理 prompt dump 状态 |
| 调用技能 | `clearInvokedSkills` | 清理已调用技能缓存 |
| Git 目录 | `clearResolveGitDirCache` | 重新解析 Git 目录 |
| 动态技能 | `clearDynamicSkills` | 重新加载动态技能 |
| LSP 诊断 | `resetAllLSPDiagnosticState` | 重置 LSP 诊断状态 |
| Magic Docs | `clearTrackedMagicDocs` | 清理 Magic Docs 追踪 |
| 会话环境变量 | `clearSessionEnvVars` | 清理会话级环境变量 |
| WebFetch | `clearWebFetchCache` | 清理 URL 缓存 (动态导入) |
| ToolSearch | `clearToolSearchDescriptionCache` | 清理工具描述缓存 (动态导入) |
| Agent 定义 | `clearAgentDefinitionsCache` | 清理 Agent 定义缓存 (动态导入) |
| SkillTool | `clearPromptCache` | 清理技能提示缓存 (动态导入) |

### 背景任务保护机制

`clearSessionCaches` 接受一个 `preservedAgentIds` 参数（`ReadonlySet<string>`），用于保护后台任务的 per-agent 状态：

- 当存在被保护的 Agent ID 时，以下状态**不会被清理**：
  - `resetPromptCacheBreakDetection` - 保持后台任务的缓存破坏检测
  - `clearAllPendingCallbacks` - 保持后台任务的待处理回调
  - `clearAllDumpState` - 保持后台任务的 dump 状态
  - `clearInvokedSkills(preservedAgentIds)` - 选择性清理，仅清理非保护 Agent 的技能

## 具体技术实现

### 函数签名

```typescript
export function clearSessionCaches(
  preservedAgentIds: ReadonlySet<string> = new Set(),
): void
```

### 关键实现细节

1. **条件清理逻辑**：
   ```typescript
   const hasPreserved = preservedAgentIds.size > 0
   if (!hasPreserved) resetPromptCacheBreakDetection()
   ```

2. **内存文件缓存特殊处理**：
   ```typescript
   // 以 'session_start' 原因重置，而非 'compact'
   resetGetMemoryFilesCache('session_start')
   ```
   这是因为 `/clear` 和 `--resume` 不是压缩事件，需要正确触发 `InstructionsLoaded` hook。

3. **动态导入模式**：
   ```typescript
   if (feature('COMMIT_ATTRIBUTION')) {
     void import('../../utils/attributionHooks.js').then(
       ({ clearAttributionCaches }) => clearAttributionCaches(),
     )
   }
   ```
   使用动态导入配合 `feature()` 检查，实现死代码消除（Dead Code Elimination）。

4. **Ant-Only 功能**：
   ```typescript
   if (process.env.USER_TYPE === 'ant') {
     void import('../../tools/TungstenTool/TungstenTool.js').then(...)
   }
   ```

### 依赖导入分析

```typescript
// 核心状态管理
import { clearInvokedSkills, setLastEmittedDate } from '../../bootstrap/state.js'

// 命令系统
import { clearCommandsCache } from '../../commands.js'

// 常量
import { getSessionStartDate } from '../../constants/common.js'

// 上下文
import { getGitStatus, getSystemContext, getUserContext, setSystemPromptInjection } from '../../context.js'

// 各种工具和服务
import { clearFileSuggestionCaches } from '../../hooks/fileSuggestions.js'
import { clearAllPendingCallbacks } from '../../hooks/useSwarmPermissionPoller.js'
import { clearAllDumpState } from '../../services/api/dumpPrompts.js'
import { resetPromptCacheBreakDetection } from '../../services/api/promptCacheBreakDetection.js'
import { clearAllSessions } from '../../services/api/sessionIngress.js'
import { runPostCompactCleanup } from '../../services/compact/postCompactCleanup.js'
import { resetAllLSPDiagnosticState } from '../../services/lsp/LSPDiagnosticRegistry.js'
import { clearTrackedMagicDocs } from '../../services/MagicDocs/magicDocs.js'
import { clearDynamicSkills } from '../../skills/loadSkillsDir.js'
import { resetSentSkillNames } from '../../utils/attachments.js'
import { clearCommandPrefixCaches } from '../../utils/bash/commands.js'
import { resetGetMemoryFilesCache } from '../../utils/claudemd.js'
import { clearRepositoryCaches } from '../../utils/detectRepository.js'
import { clearResolveGitDirCache } from '../../utils/git/gitFilesystem.js'
import { clearStoredImagePaths } from '../../utils/imageStore.js'
import { clearSessionEnvVars } from '../../utils/sessionEnvVars.js'
```

## 关键代码路径与文件引用

### 调用路径

```
main.tsx (startup)
  └── clearSessionCaches()

/clear command
  └── clearConversation()
      └── clearSessionCaches(preservedAgentIds)

--resume / --continue
  └── Session resume flow
      └── clearSessionCaches()
```

### 相关文件

| 文件路径 | 关系 | 说明 |
|---------|------|------|
| `src/main.tsx` | 调用方 | 启动时调用 |
| `src/commands/clear/conversation.ts` | 调用方 | `/clear` 命令实现 |
| `src/bootstrap/state.ts` | 被调用 | 全局状态管理 |
| `src/commands.ts` | 被调用 | 命令缓存清理 |
| `src/context.ts` | 被调用 | 上下文缓存清理 |
| `src/hooks/fileSuggestions.ts` | 被调用 | 文件建议缓存 |
| `src/services/compact/postCompactCleanup.ts` | 被调用 | 压缩后清理 |
| `src/skills/loadSkillsDir.ts` | 被调用 | 动态技能清理 |
| `src/utils/claudemd.ts` | 被调用 | 内存文件缓存 |

## 依赖与外部交互

### 运行时依赖

1. **Bun Bundle 特性检测**：
   - `feature('COMMIT_ATTRIBUTION')` - 控制归属功能相关代码的加载

2. **环境变量**：
   - `USER_TYPE === 'ant'` - 控制内部功能的启用

### 模块加载策略

该模块采用**分层导入策略**：

1. **静态导入**：核心依赖在模块顶部静态导入
2. **动态导入**：可选/条件功能使用动态导入，实现：
   - 死代码消除（DCE）
   - 减少启动时间
   - 避免不必要的模块加载

## 风险、边界与改进建议

### 已知风险

1. **启动时导入风险**：
   - 由于 `main.tsx` 直接导入此模块，任何导入错误都会导致启动失败
   - 需要严格控制循环依赖

2. **后台任务状态一致性**：
   - `preservedAgentIds` 机制依赖于调用方正确识别需要保护的任务
   - 错误地排除 Agent ID 可能导致后台任务状态丢失

3. **动态导入失败**：
   - 动态导入的模块如果加载失败，错误可能被忽略（`void import()`）
   - 某些功能可能因此静默失效

### 边界情况

1. **空 preservedAgentIds**：
   - 默认空 Set，执行完整清理

2. **大量后台任务**：
   - 需要遍历所有任务来确定 preservedAgentIds，可能影响性能

3. **并发清理**：
   - 模块无内置并发保护，依赖调用方保证串行调用

### 改进建议

1. **添加清理日志**：
   ```typescript
   // 建议添加调试日志
   logForDebugging('Clearing session caches', { preservedCount: preservedAgentIds.size })
   ```

2. **性能优化**：
   - 考虑将非关键缓存清理延迟到空闲时执行
   - 使用 `requestIdleCallback` 或类似机制

3. **错误处理增强**：
   - 为动态导入添加错误处理
   ```typescript
   void import('...').then(...).catch(err => logError(err))
   ```

4. **测试覆盖**：
   - 添加针对 `preservedAgentIds` 的单元测试
   - 验证各缓存清理函数被正确调用

5. **文档化依赖关系**：
   - 维护缓存依赖图，避免遗漏清理
   - 新添加全局缓存时应同步更新此模块
