# break-cache 命令研究文档

## 1. 场景与职责

### 1.1 命令定位

`break-cache` 是 Claude Code 的**内部专用命令（Internal-only command）**，位于 `src/commands/break-cache/index.js`。该命令属于 `INTERNAL_ONLY_COMMANDS` 列表，仅在 `USER_TYPE === 'ant'` 且非演示模式（`!IS_DEMO`）下可用。

### 1.2 核心职责

`break-cache` 当前是一个**存根命令（stub command）**，其实现为：

```javascript
export default { isEnabled: () => false, isHidden: true, name: 'stub' };
```

该命令被设计为**禁用状态**（`isEnabled: () => false`）且**隐藏**（`isHidden: true`），表明它：

1. **占位符角色**：保留命令名称空间，为未来功能扩展预留位置
2. **开发/调试用途**：与其他内部存根命令（如 `good-claude`, `teleport`, `mock-limits`, `ant-trace`, `ctx_viz` 等）类似，用于 Anthropic 内部开发和测试
3. **缓存管理相关**：从命名推断，该命令旨在提供手动打破/清除内部缓存的能力

### 1.3 与其他存根命令的对比

| 命令 | 状态 | 用途推断 |
|------|------|----------|
| `break-cache` | 禁用/隐藏 | 手动清除内部缓存（本研究对象） |
| `good-claude` | 禁用/隐藏 | 内部反馈机制 |
| `teleport` | 禁用/隐藏 | 会话跳转/恢复 |
| `mock-limits` | 禁用/隐藏 | 限制模拟测试 |
| `ant-trace` | 禁用/隐藏 | 内部追踪调试 |
| `ctx_viz` | 禁用/隐藏 | 上下文可视化 |

所有上述命令均采用完全相同的存根实现：
```javascript
export default { isEnabled: () => false, isHidden: true, name: 'stub' };
```

### 1.4 命名语义与功能定位

`break-cache` 命令名称暗示其设计目标：

- **break**: 打破、中断当前状态
- **cache**: 指代 Claude Code 内部多层缓存系统

该命令的命名与代码库中 `promptCacheBreakDetection.ts` 模块使用的 "cache break" 概念一致，指的是**提示缓存（prompt cache）在服务器端的失效/重置**现象。这与普通的 "clear cache"（本地缓存清除）有本质区别：

| 概念 | 含义 | 相关模块 |
|------|------|----------|
| Cache Break | 服务器端提示缓存失效，导致 cache read tokens 下降 | `promptCacheBreakDetection.ts` |
| Clear Cache | 本地内存中的缓存数据清除 | `caches.ts`, `cacheUtils.ts` |

---

## 2. 功能点目的

### 2.1 潜在功能范围

基于代码库中现有的缓存清除机制，`break-cache` 可能涉及以下缓存层：

| 缓存层级 | 清除函数 | 用途 |
|----------|----------|------|
| 命令记忆化缓存 | `clearCommandMemoizationCaches()` | 清除 `loadAllCommands` 等 lodash memoize 缓存 |
| 插件命令缓存 | `clearPluginCommandCache()` | 清除插件命令加载缓存 |
| 插件技能缓存 | `clearPluginSkillsCache()` | 清除插件技能加载缓存 |
| 技能目录缓存 | `clearSkillCaches()` | 清除技能文件扫描缓存 |
| 会话缓存 | `clearSessionCaches()` | 清除用户/系统上下文、Git 状态等 |
| 完整命令缓存 | `clearCommandsCache()` | 聚合上述所有命令相关缓存 |
| 提示缓存检测状态 | `resetPromptCacheBreakDetection()` | 重置服务器端缓存失效检测状态 |

### 2.2 与现有缓存清除机制的关系

代码库中已存在多种缓存清除触发机制：

1. **自动清除**：技能文件变更时通过 `skillChangeDetector` 自动触发
2. **会话恢复**：`clearSessionCaches()` 在 `--resume`/`--continue` 时调用
3. **手动清除**：`/clear` 命令调用 `clearSessionCaches()`
4. **插件重载**：`/reload-plugins` 调用 `clearAllCaches()`
5. **紧凑操作**：`notifyCompaction()` 在 compact 后重置缓存基线

`break-cache` 的设计意图可能是提供**更细粒度或更强制性的缓存清除能力**，特别是针对服务器端提示缓存的监控和调试。

---

## 3. 具体技术实现

### 3.1 当前实现

**文件路径**: `src/commands/break-cache/index.js`

```javascript
export default { isEnabled: () => false, isHidden: true, name: 'stub' };
```

**类型定义**: 符合 `Command` 类型中的 `CommandBase` 接口（来自 `src/types/command.ts`）

```typescript
type CommandBase = {
  availability?: CommandAvailability[]
  description: string  // 当前缺失，但作为 stub 不需要
  isEnabled?: () => boolean  // () => false
  isHidden?: boolean  // true
  name: string  // 'stub'
  // ... 其他可选属性
}
```

### 3.2 命令注册流程

1. **导入**: `src/commands.ts` 第 32 行
   ```typescript
   import breakCache from './commands/break-cache/index.js'
   ```

2. **内部命令列表**: `src/commands.ts` 第 225-254 行
   ```typescript
   export const INTERNAL_ONLY_COMMANDS = [
     backfillSessions,
     breakCache,  // 此处注册
     bughunter,
     // ...
   ].filter(Boolean)
   ```

3. **条件暴露**: 仅在 `USER_TYPE === 'ant'` 时加入命令列表
   ```typescript
   ...(process.env.USER_TYPE === 'ant' && !process.env.IS_DEMO
     ? INTERNAL_ONLY_COMMANDS
     : []),
   ```

### 3.3 相关缓存系统架构

#### 3.3.1 命令缓存层次结构

```
getCommands(cwd)
  └── loadAllCommands(cwd) [memoized]
        ├── getSkills(cwd)
        │     ├── getSkillDirCommands(cwd) [memoized]
        │     ├── getPluginSkills() [memoized]
        │     ├── getBundledSkills()
        │     └── getBuiltinPluginSkillCommands()
        ├── getPluginCommands() [memoized]
        ├── getWorkflowCommands(cwd)
        └── COMMANDS() [builtin commands]
```

#### 3.3.2 缓存清除函数调用链

```
clearCommandsCache() [commands.ts:534-539]
  ├── clearCommandMemoizationCaches()
  │     ├── loadAllCommands.cache?.clear?.()
  │     ├── getSkillToolCommands.cache?.clear?.()
  │     ├── getSlashCommandToolSkills.cache?.clear?.()
  │     └── clearSkillIndexCache?.()
  ├── clearPluginCommandCache()
  ├── clearPluginSkillsCache()
  └── clearSkillCaches()
        ├── getSkillDirCommands.cache?.clear?.()
        ├── loadMarkdownFilesForSubdir.cache?.clear?.()
        ├── conditionalSkills.clear()
        └── activatedConditionalSkillNames.clear()
```

#### 3.3.3 提示缓存失效检测架构

```
recordPromptState(snapshot) [pre-call]
  └── 记录系统提示词、工具模式、模型等哈希值
      └── 检测变更并存储 pendingChanges

checkResponseForCacheBreak() [post-call]
  └── 比较 cacheReadTokens 变化
      └── 若检测到缓存失效，使用 pendingChanges 解释原因
          └── 记录 tengu_prompt_cache_break 事件

辅助函数：
- notifyCacheDeletion() - 标记缓存删除操作（microcompact）
- notifyCompaction() - 重置缓存基线（compact 后）
- resetPromptCacheBreakDetection() - 完全重置检测状态
- cleanupAgentTracking() - 清理指定 agent 的跟踪状态
```

---

## 4. 关键代码路径与文件引用

### 4.1 命令定义文件

| 文件 | 行号 | 说明 |
|------|------|------|
| `src/commands/break-cache/index.js` | 1 | 命令存根实现 |

### 4.2 命令注册文件

| 文件 | 行号 | 说明 |
|------|------|------|
| `src/commands.ts` | 32 | 导入 breakCache |
| `src/commands.ts` | 227 | INTERNAL_ONLY_COMMANDS 列表 |
| `src/commands.ts` | 343-345 | 条件暴露逻辑 |

### 4.3 缓存系统相关文件

| 文件 | 关键函数/类 | 说明 |
|------|-------------|------|
| `src/commands.ts` | `clearCommandsCache()`, `clearCommandMemoizationCaches()` | 命令缓存清除 |
| `src/skills/loadSkillsDir.ts` | `clearSkillCaches()`, `getSkillDirCommands` | 技能缓存管理 |
| `src/utils/plugins/loadPluginCommands.ts` | `clearPluginCommandCache()`, `clearPluginSkillsCache()` | 插件命令缓存 |
| `src/utils/plugins/cacheUtils.ts` | `clearAllCaches()`, `clearAllPluginCaches()` | 聚合缓存清除 |
| `src/commands/clear/caches.ts` | `clearSessionCaches()` | 会话级缓存清除 |
| `src/utils/skills/skillChangeDetector.ts` | `skillChangeDetector` | 文件变更监听与缓存清除 |
| `src/hooks/useSkillsChange.ts` | `useSkillsChange()` | React hook 中的缓存清除 |

### 4.4 提示缓存失效检测相关文件

| 文件 | 关键函数/类 | 说明 |
|------|-------------|------|
| `src/services/api/promptCacheBreakDetection.ts` | `recordPromptState()`, `checkResponseForCacheBreak()` | 核心检测逻辑 |
| `src/services/api/promptCacheBreakDetection.ts` | `notifyCacheDeletion()`, `notifyCompaction()` | 通知函数 |
| `src/services/api/promptCacheBreakDetection.ts` | `resetPromptCacheBreakDetection()` | 重置检测状态 |
| `src/services/compact/compact.ts` | `notifyCompaction()` 调用 | 紧凑操作后重置 |
| `src/services/compact/microCompact.ts` | `notifyCacheDeletion()` 调用 | 缓存删除通知 |
| `src/services/compact/autoCompact.ts` | `notifyCompaction()` 调用 | 自动紧凑后重置 |
| `src/commands/compact/compact.ts` | `notifyCompaction()` 调用 | 紧凑命令中重置 |
| `src/commands/clear/caches.ts` | `resetPromptCacheBreakDetection()` 调用 | 清除会话时重置 |

### 4.5 类型定义文件

| 文件 | 说明 |
|------|------|
| `src/types/command.ts` | `Command`, `CommandBase` 类型定义 |

---

## 5. 依赖与外部交互

### 5.1 直接依赖

`break-cache/index.js` 作为存根，**无直接依赖**。

### 5.2 间接依赖（若功能扩展）

若未来实现完整功能，可能依赖：

```javascript
// 来自 commands.ts
import { clearCommandsCache, clearCommandMemoizationCaches } from '../../commands.js';

// 来自 skill loader
import { clearSkillCaches } from '../../skills/loadSkillsDir.js';

// 来自 plugin utils
import { clearPluginCommandCache, clearPluginSkillsCache } from '../../utils/plugins/loadPluginCommands.js';
import { clearAllCaches } from '../../utils/plugins/cacheUtils.js';

// 来自 clear command
import { clearSessionCaches } from '../clear/caches.js';

// 来自 prompt cache break detection
import { resetPromptCacheBreakDetection } from '../../services/api/promptCacheBreakDetection.js';
```

### 5.3 被依赖分析

当前 `break-cache` 被以下模块引用：

| 模块 | 用途 |
|------|------|
| `src/commands.ts` | 导入并注册到 INTERNAL_ONLY_COMMANDS |

### 5.4 运行时环境依赖

- **USER_TYPE=ant**: 仅在内部 Anthropic 构建中暴露
- **IS_DEMO 未设置**: 演示模式下隐藏

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

| 风险项 | 严重程度 | 说明 |
|--------|----------|------|
| 功能缺失 | 低 | 存根实现无实际功能，但已禁用隐藏，不影响用户 |
| 命名空间占用 | 低 | 占用 `break-cache` 命令名，阻止其他用途 |
| 代码维护 | 低 | 空实现需维护，但成本极低 |

### 6.2 边界情况

1. **权限边界**: 即使启用，也仅对 `USER_TYPE === 'ant'` 用户可见
2. **缓存一致性**: 若未来实现，需考虑与自动缓存清除机制的竞态条件
3. **性能影响**: 强制清除所有缓存可能导致下次命令加载延迟
4. **提示缓存检测状态**: 重置 `promptCacheBreakDetection` 状态可能影响缓存失效分析的连续性

### 6.3 改进建议

#### 6.3.1 短期（文档/清理）

1. **添加 JSDoc 注释**: 说明命令用途和禁用原因
   ```javascript
   /**
    * Internal stub for cache-breaking functionality.
    * Reserved for future manual cache invalidation capabilities.
    * Currently disabled - cache clearing is handled automatically
    * via skillChangeDetector and /clear command.
    * @internal
    */
   ```

2. **统一存根格式**: 与其他存根命令保持一致的导出格式

#### 6.3.2 中期（功能实现）

若需启用该命令，建议实现以下功能：

```javascript
// 建议实现结构
export default {
  type: 'local',
  name: 'break-cache',
  description: 'Manually clear internal caches and reset prompt cache tracking',
  isHidden: true,  // 保持隐藏
  isEnabled: () => process.env.USER_TYPE === 'ant',
  supportsNonInteractive: true,
  
  async load() {
    return {
      async call(args, context) {
        const scope = args.trim() || 'all';
        
        switch (scope) {
          case 'commands':
            clearCommandMemoizationCaches();
            break;
          case 'skills':
            clearSkillCaches();
            break;
          case 'plugins':
            clearPluginCommandCache();
            clearPluginSkillsCache();
            break;
          case 'session':
            clearSessionCaches();
            break;
          case 'prompt-cache-tracking':
            resetPromptCacheBreakDetection();
            break;
          case 'all':
          default:
            clearCommandsCache();
            clearSessionCaches();
            resetPromptCacheBreakDetection();
            break;
        }
        
        return { type: 'text', value: `Cache cleared: ${scope}` };
      }
    };
  }
};
```

#### 6.3.3 长期（架构优化）

1. **缓存清除策略统一**: 考虑将分散在各处的缓存清除逻辑统一到 `cacheUtils.ts`
2. **可观测性**: 添加缓存清除事件日志，便于调试
3. **细粒度控制**: 支持按缓存类型、作用域精确清除
4. **提示缓存调试增强**: 添加手动触发缓存失效分析的功能

### 6.4 测试建议

若实现完整功能，需添加：

1. **单元测试**: 验证各缓存清除函数被正确调用
2. **集成测试**: 验证缓存清除后命令重新加载正确
3. **性能测试**: 验证大规模缓存清除不会导致事件循环阻塞
4. **提示缓存检测测试**: 验证 `resetPromptCacheBreakDetection` 后检测状态正确重置

---

## 7. 附录：相关代码片段

### 7.1 内部命令完整列表

```typescript
// src/commands.ts:225-254
export const INTERNAL_ONLY_COMMANDS = [
  backfillSessions,
  breakCache,
  bughunter,
  commit,
  commitPushPr,
  ctx_viz,
  goodClaude,
  issue,
  initVerifiers,
  ...(forceSnip ? [forceSnip] : []),
  mockLimits,
  bridgeKick,
  version,
  ...(ultraplan ? [ultraplan] : []),
  ...(subscribePr ? [subscribePr] : []),
  resetLimits,
  resetLimitsNonInteractive,
  onboarding,
  share,
  summary,
  teleport,
  antTrace,
  perfIssue,
  env,
  oauthRefresh,
  debugToolCall,
  agentsPlatform,
  autofixPr,
].filter(Boolean)
```

### 7.2 缓存清除完整实现

```typescript
// src/commands.ts:519-539
export function clearCommandMemoizationCaches(): void {
  loadAllCommands.cache?.clear?.()
  getSkillToolCommands.cache?.clear?.()
  getSlashCommandToolSkills.cache?.clear?.()
  clearSkillIndexCache?.()
}

export function clearCommandsCache(): void {
  clearCommandMemoizationCaches()
  clearPluginCommandCache()
  clearPluginSkillsCache()
  clearSkillCaches()
}
```

### 7.3 提示缓存失效检测核心逻辑

```typescript
// src/services/api/promptCacheBreakDetection.ts:247-430
export function recordPromptState(snapshot: PromptStateSnapshot): void {
  // 记录系统提示词、工具模式、模型等哈希值
  // 检测变更并存储 pendingChanges
}

// src/services/api/promptCacheBreakDetection.ts:437-666
export async function checkResponseForCacheBreak(
  querySource: QuerySource,
  cacheReadTokens: number,
  cacheCreationTokens: number,
  messages: Message[],
  agentId?: AgentId,
  requestId?: string | null,
): Promise<void> {
  // 比较 cacheReadTokens 变化
  // 若检测到缓存失效，使用 pendingChanges 解释原因
  // 记录 tengu_prompt_cache_break 事件
}

// src/services/api/promptCacheBreakDetection.ts:704-706
export function resetPromptCacheBreakDetection(): void {
  previousStateBySource.clear()
}
```

### 7.4 会话缓存清除实现

```typescript
// src/commands/clear/caches.ts:47-144
export function clearSessionCaches(
  preservedAgentIds: ReadonlySet<string> = new Set(),
): void {
  const hasPreserved = preservedAgentIds.size > 0
  // Clear context caches
  getUserContext.cache.clear?.()
  getSystemContext.cache.clear?.()
  getGitStatus.cache.clear?.()
  getSessionStartDate.cache.clear?.()
  
  // Clear commands/skills cache
  clearCommandsCache()
  
  // Clear prompt cache break detection state
  if (!hasPreserved) resetPromptCacheBreakDetection()
  
  // ... 其他缓存清除操作
}
```

### 7.5 HelpV2 组件中的内部命令处理

```typescript
// src/components/HelpV2/HelpV2.tsx:55-78
let antOnlyCommands;
let builtinCommands;
// ...
antOnlyCommands = []; // 当前始终为空数组
builtinCommands = commands.filter(cmd => builtinNames.has(cmd.name) && !cmd.isHidden);
// ...
// 第114行：ant-only 标签页当前被条件 `if (false && antOnlyCommands.length > 0)` 禁用
```

---

*文档生成时间: 2026-04-01*  
*研究范围: src/commands/break-cache 及其上下文依赖（调用方、被调用方、配置、测试、脚本、文档）*  
*执行器: kimi | 模型: k2p5*
