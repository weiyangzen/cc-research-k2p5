# src/commands.ts 研究文档

## 场景与职责

`src/commands.ts` 是 Claude Code CLI 的命令注册中心与调度枢纽，负责：

1. **命令聚合与注册**：整合所有内置命令、技能（skills）、插件命令、工作流命令
2. **命令发现与加载**：动态加载技能目录命令、插件命令、工作流命令
3. **命令过滤与权限控制**：基于用户认证状态（claude-ai/console）过滤可用命令
4. **命令查询与查找**：提供命令查找、存在性检查、描述格式化等功能
5. **远程/桥接模式支持**：定义远程安全命令集和桥接安全命令集

该文件是 CLI 的核心路由层，连接用户输入与具体命令实现。

## 功能点目的

### 1. 命令导入与聚合

**目的**：集中导入所有内置命令模块，构建命令全集。

**实现特点**：
- 使用条件导入（`feature()` 标志控制）实现代码分割
- 内部命令（INTERNAL_ONLY_COMMANDS）仅对 ant 用户开放
- 惰性加载重型模块（如 `insights.js`）避免启动开销

```typescript
// 条件导入示例
const proactive = feature('PROACTIVE') || feature('KAIROS')
  ? require('./commands/proactive.js').default
  : null
```

### 2. 命令可用性过滤

**目的**：根据用户认证类型控制命令可见性。

**可用性类型**：
- `'claude-ai'`：claude.ai OAuth 订阅用户
- `'console'`：直接 API 密钥用户（api.anthropic.com）

**实现逻辑**：
```typescript
export function meetsAvailabilityRequirement(cmd: Command): boolean {
  if (!cmd.availability) return true
  for (const a of cmd.availability) {
    switch (a) {
      case 'claude-ai':
        if (isClaudeAISubscriber()) return true
        break
      case 'console':
        if (!isClaudeAISubscriber() && !isUsing3PServices() && isFirstPartyAnthropicBaseUrl())
          return true
        break
    }
  }
  return false
}
```

### 3. 技能与命令加载

**目的**：异步加载各类命令源（技能、插件、工作流）。

**加载优先级**：
1. 捆绑技能（bundled skills）- 同步加载
2. 内置插件技能（builtin plugin skills）
3. 技能目录命令（skillDirCommands）
4. 工作流命令（workflowCommands）
5. 插件命令（pluginCommands）
6. 插件技能（pluginSkills）
7. 内置命令（COMMANDS）

### 4. 动态技能插入

**目的**：在运行时插入文件操作触发的动态技能。

**实现机制**：
- 检查动态技能与基础命令的重复
- 将动态技能插入到插件技能之后、内置命令之前
- 保持命令列表的语义分组

### 5. 远程模式支持

**目的**：在远程模式（--remote）下限制可用命令，确保安全。

**REMOTE_SAFE_COMMANDS**：
- `session`：显示远程会话二维码/URL
- `exit`：退出 TUI
- `clear`：清屏
- `help`：显示帮助
- `theme`/`color`：主题/颜色设置
- `cost`/`usage`：成本/使用信息显示
- `copy`/`btw`：复制/快速笔记
- `plan`/`keybindings`：计划模式/键位管理

### 6. 桥接模式支持

**目的**：控制哪些命令可从移动/网页客户端通过 Remote Control 桥接执行。

**安全策略**：
- `'local-jsx'` 类型命令默认阻止（渲染 Ink UI）
- `'prompt'` 类型命令默认允许（展开为文本）
- `'local'` 类型命令需显式加入 BRIDGE_SAFE_COMMANDS

## 具体技术实现

### 命令类型系统

```typescript
// 来自 src/types/command.ts
export type Command = CommandBase &
  (PromptCommand | LocalCommand | LocalJSXCommand)

type PromptCommand = {
  type: 'prompt'
  progressMessage: string
  contentLength: number
  getPromptForCommand(args: string, context: ToolUseContext): Promise<ContentBlockParam[]>
}

type LocalCommand = {
  type: 'local'
  supportsNonInteractive: boolean
  load: () => Promise<LocalCommandModule>
}

type LocalJSXCommand = {
  type: 'local-jsx'
  load: () => Promise<LocalJSXCommandModule>
}
```

### 命令缓存策略

**memoize 缓存层级**：
1. `COMMANDS()` - 内置命令列表（配置依赖）
2. `loadAllCommands(cwd)` - 所有命令源聚合（磁盘 I/O 依赖）
3. `getSkillToolCommands(cwd)` - 模型可调用的技能命令
4. `getSlashCommandToolSkills(cwd)` - Slash 命令技能

**缓存清除**：
```typescript
export function clearCommandMemoizationCaches(): void {
  loadAllCommands.cache?.clear?.()
  getSkillToolCommands.cache?.clear?.()
  getSlashCommandToolSkills.cache?.clear?.()
  clearSkillIndexCache?.()
}
```

### 命令查找算法

```typescript
export function findCommand(
  commandName: string,
  commands: Command[],
): Command | undefined {
  return commands.find(
    _ =>
      _.name === commandName ||
      getCommandName(_) === commandName ||
      _.aliases?.includes(commandName),
  )
}
```

支持：
- 精确名称匹配
- 用户可见名称匹配（`userFacingName`）
- 别名匹配（`aliases`）

## 关键代码路径与文件引用

### 核心依赖

| 文件 | 用途 |
|------|------|
| `src/types/command.ts` | Command 类型定义 |
| `src/skills/loadSkillsDir.ts` | 技能目录加载 |
| `src/skills/bundledSkills.ts` | 捆绑技能获取 |
| `src/plugins/builtinPlugins.ts` | 内置插件命令 |
| `src/utils/plugins/loadPluginCommands.ts` | 插件命令加载 |
| `src/utils/auth.ts` | 认证状态检查 |
| `src/utils/model/providers.ts` | 提供商检测 |

### 条件导入的命令模块

```
src/commands/
├── add-dir/, autofix-pr/, backfill-sessions/, btw/, good-claude/
├── issue/, feedback/, clear/, color/, commit.js, copy/, desktop/
├── commit-push-pr.js, compact/, config/, context/, cost/, diff/
├── ctx_viz/, doctor/, memory/, help/, ide/, init.js, init-verifiers.js
├── keybindings/, login/, logout/, install-github-app/, install-slack-app/
├── break-cache/, mcp/, mobile/, onboarding/, pr_comments/, release-notes/
├── rename/, resume/, review.js, session/, share/, skills/, status/
├── tasks/, teleport/, security-review.js, bughunter/, terminalSetup/
├── usage/, theme/, vim/, thinkback/, thinkback-play/, permissions/
├── plan/, fast/, passes/, privacy-settings/, hooks/, files/, branch/
├── agents/, plugin/, reload-plugins/, rewind/, heapdump/, mock-limits/
├── bridge-kick.js, version.js, summary/, reset-limits/, ant-trace/
├── perf-issue/, sandbox-toggle/, chrome/, stickers/, advisor.js
├── env/, exit/, export/, model/, tag/, output-style/, remote-env/
├── upgrade/, extra-usage/, rate-limit-options/, statusline.js, effort/
└── stats/, oauth-refresh/, debug-tool-call/
```

## 依赖与外部交互

### 运行时依赖

- **bun:bundle**: `feature()` 函数用于功能标志检查
- **lodash-es/memoize**: 命令列表缓存
- **@anthropic-ai/sdk**: 类型定义（间接）

### 状态交互

```typescript
// 从 bootstrap/state.ts 读取
import { getSessionId } from './bootstrap/state.js'

// 从 utils/auth.ts 读取认证状态
import { isUsing3PServices, isClaudeAISubscriber } from './utils/auth.js'
import { isFirstPartyAnthropicBaseUrl } from './utils/model/providers.js'
```

### 技能系统交互

```typescript
import {
  getSkillDirCommands,
  clearSkillCaches,
  getDynamicSkills,
} from './skills/loadSkillsDir.js'
import { getBundledSkills } from './skills/bundledSkills.js'
import { getBuiltinPluginSkillCommands } from './plugins/builtinPlugins.js'
```

## 风险、边界与改进建议

### 风险点

1. **缓存不一致风险**
   - `loadAllCommands` 缓存基于 `cwd`，但认证状态变化不会自动使缓存失效
   - 动态技能添加后需要手动调用 `clearCommandMemoizationCaches()`

2. **循环依赖风险**
   - 命令模块可能通过 `ToolUseContext` 反向依赖 commands.ts
   - 技能加载器与命令系统存在双向依赖

3. **内存泄漏风险**
   - `memoize` 缓存无上限，长期运行的 CLI 会话可能累积大量缓存条目
   - `getSkillToolCommands` 和 `getSlashCommandToolSkills` 各有一层缓存

4. **功能标志扩散**
   - 大量条件导入依赖 `feature()` 检查，增加代码复杂度
   - 功能标志状态变化需要重启才能生效

### 边界情况

1. **空命令列表**：所有命令源返回空数组时，系统仍能正常工作
2. **重复命令**：动态技能与现有命令同名时，去重逻辑确保不重复添加
3. **认证状态变化**：`meetsAvailabilityRequirement` 不缓存，支持运行时变化
4. **远程模式**：`filterCommandsForRemoteMode` 预过滤防止本地命令短暂可见

### 改进建议

1. **缓存优化**
   - 为 `loadAllCommands` 添加 LRU 限制，防止无界增长
   - 考虑使用 WeakMap 存储实例级缓存

2. **类型安全**
   - `INTERNAL_ONLY_COMMANDS` 使用 `.filter(Boolean)` 可能导致类型收窄不够精确
   - 建议添加显式类型断言

3. **错误处理**
   - `getSkills()` 中各命令源加载失败时仅记录日志，可能导致静默失败
   - 建议添加降级策略或用户通知机制

4. **性能优化**
   - `getCommands()` 每次调用都重新过滤整个命令列表
   - 考虑为过滤结果添加短期缓存（需处理动态技能插入）

5. **代码组织**
   - 命令导入列表过长（150+ 行），建议按功能分组或自动生成
   - 条件导入逻辑重复，可抽象为辅助函数
