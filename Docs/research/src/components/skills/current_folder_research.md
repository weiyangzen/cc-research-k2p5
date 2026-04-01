# Skills 组件深度研究文档

## 1. 场景与职责

### 1.1 定位与目标

`src/components/skills` 目录是 Claude Code CLI 的 **Skills 系统 UI 层** 的核心组件，负责：

1. **技能展示与浏览**：提供一个交互式菜单界面，让用户可以查看所有可用的技能（skills）
2. **技能来源可视化**：区分并展示来自不同来源的技能（项目设置、用户设置、策略设置、插件、MCP等）
3. **技能元信息显示**：展示技能的 token 估算、来源路径、插件名称等元信息

### 1.2 使用场景

| 场景 | 描述 |
|------|------|
| 用户执行 `/skills` 命令 | 打开技能菜单，浏览所有可用技能 |
| 技能发现 | 帮助用户了解当前环境中可用的自定义技能 |
| 技能调试 | 开发者查看技能加载状态和来源信息 |

### 1.3 架构位置

```
用户输入 /skills
    ↓
commands/skills/skills.tsx (命令入口)
    ↓
components/skills/SkillsMenu.tsx (UI 组件)
    ↓
展示从 commands.ts 获取的 Command[] 列表
```

---

## 2. 功能点目的

### 2.1 SkillsMenu 组件核心功能

**文件**: `src/components/skills/SkillsMenu.tsx`

#### 2.1.1 技能分组展示

将技能按来源分组展示，优先级顺序：
1. `projectSettings` - 项目级技能 (`.claude/skills/`)
2. `userSettings` - 用户级技能 (`~/.claude/skills/`)
3. `policySettings` - 策略级技能 (托管配置)
4. `plugin` - 插件提供的技能
5. `mcp` - MCP 服务器提供的技能

#### 2.1.2 技能元信息展示

每个技能显示以下信息：
- **名称**：技能的调用名称
- **Token 估算**：基于 frontmatter（name, description, whenToUse）的预估 token 数
- **插件来源**：如果是插件技能，显示插件名称

#### 2.1.3 空状态处理

当没有可用技能时，显示引导信息：
```
Create skills in .claude/skills/ or ~/.claude/skills/
```

### 2.2 技能来源与路径解析

**依赖**: `src/skills/loadSkillsDir.ts`

```typescript
// 获取不同来源的技能路径
getSkillsPath('projectSettings', 'skills') → '.claude/skills'
getSkillsPath('userSettings', 'skills') → '~/.claude/skills'
getSkillsPath('policySettings', 'skills') → '<managed>/.claude/skills'
```

---

## 3. 具体技术实现

### 3.1 关键数据结构

#### 3.1.1 SkillCommand 类型

```typescript
// SkillsMenu.tsx 中定义
 type SkillCommand = CommandBase & PromptCommand;

// 关键字段
interface PromptCommand {
  type: 'prompt';
  name: string;
  description: string;
  source: SettingSource | 'plugin' | 'mcp' | 'bundled';
  loadedFrom: 'skills' | 'commands_DEPRECATED' | 'plugin' | 'mcp' | 'bundled';
  contentLength: number;
  whenToUse?: string;
  allowedTools?: string[];
  model?: string;
  effort?: EffortValue;
  paths?: string[];  // 条件技能的路径模式
  hooks?: HooksSettings;
  skillRoot?: string;
  getPromptForCommand(args: string, context: ToolUseContext): Promise<ContentBlockParam[]>;
}
```

#### 3.1.2 技能来源类型

```typescript
type SkillSource = SettingSource | 'plugin' | 'mcp';
// SettingSource = 'policySettings' | 'userSettings' | 'projectSettings' | 'localSettings' | 'flagSettings'
```

### 3.2 关键流程

#### 3.2.1 技能加载流程

```
1. getCommands(cwd)                    // commands.ts
   ├── getSkillDirCommands(cwd)       // loadSkillsDir.ts - 文件系统技能
   │   ├── loadSkillsFromSkillsDir()  // /skills/ 目录
   │   └── loadSkillsFromCommandsDir()// /commands/ 目录（遗留）
   ├── getPluginSkills()              // loadPluginCommands.ts
   ├── getBundledSkills()             // bundledSkills.ts
   └── COMMANDS()                     // 内置命令

2. 过滤技能命令
   └── 筛选 type === 'prompt' 且 loadedFrom 匹配的技能

3. SkillsMenu 渲染
   └── 按 source 分组展示
```

#### 3.2.2 技能分组算法

```typescript
// SkillsMenu.tsx 中的分组逻辑
const groups = {
  policySettings: [],
  userSettings: [],
  projectSettings: [],
  localSettings: [],
  flagSettings: [],
  plugin: [],
  mcp: []
};

for (const skill of skills) {
  const source = skill.source as SkillSource;
  if (source in groups) {
    groups[source].push(skill);
  }
}

// 每组内按名称排序
for (const group of Object.values(groups)) {
  group.sort((a, b) => getCommandName(a).localeCompare(getCommandName(b)));
}
```

### 3.3 Token 估算算法

**文件**: `src/skills/loadSkillsDir.ts` (第100-105行)

```typescript
export function estimateSkillFrontmatterTokens(skill: Command): number {
  const frontmatterText = [skill.name, skill.description, skill.whenToUse]
    .filter(Boolean)
    .join(' ');
  return roughTokenCountEstimation(frontmatterText);
}
```

**说明**：
- 仅估算 frontmatter 相关字段（name, description, whenToUse）
- 不加载完整技能内容，因为完整内容仅在调用时加载
- 使用 `roughTokenCountEstimation` 进行快速估算

### 3.4 技能文件加载协议

#### 3.4.1 /skills/ 目录格式（推荐）

```
.claude/skills/
├── skill-name-1/
│   └── SKILL.md          # 技能定义文件
├── skill-name-2/
│   └── SKILL.md
└── ...
```

**加载规则**：
- 仅支持目录格式：`skill-name/SKILL.md`
- 不支持单文件格式
- 目录名即为技能名

#### 3.4.2 /commands/ 目录格式（遗留）

```
.claude/commands/
├── command-name.md       # 单文件格式
└── skill-name/
    └── SKILL.md          # 目录格式
```

**命名空间支持**：
- 子目录会转换为命名空间前缀
- 例如：`commands/git/commit.md` → 技能名 `git:commit`

### 3.5 Frontmatter 解析

**文件**: `src/utils/frontmatterParser.ts`

```typescript
interface FrontmatterData {
  name?: string;                    // 显示名称
  description?: string;             // 技能描述
  when_to_use?: string;             // 使用场景
  allowed-tools?: string | string[];// 允许的工具
  model?: string;                   // 模型覆盖
  effort?: string;                  // 努力级别
  context?: 'inline' | 'fork';      // 执行上下文
  agent?: string;                   // 代理类型（fork 模式）
  paths?: string | string[];        // 条件路径模式
  'user-invocable'?: string;        // 用户是否可调用
  'argument-hint'?: string;         // 参数提示
  version?: string;                 // 版本
  shell?: string;                   // 执行 shell
  hooks?: HooksSettings;            // 钩子设置
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件清单

| 文件路径 | 职责 | 行数 |
|---------|------|------|
| `src/components/skills/SkillsMenu.tsx` | UI 组件，技能列表展示 | ~237 |
| `src/commands/skills/skills.tsx` | `/skills` 命令入口 | ~8 |
| `src/skills/loadSkillsDir.ts` | 技能目录加载核心逻辑 | ~1086 |
| `src/skills/bundledSkills.ts` | 捆绑技能注册与管理 | ~220 |
| `src/skills/bundled/index.ts` | 捆绑技能初始化入口 | ~79 |
| `src/skills/mcpSkillBuilders.ts` | MCP 技能构建器注册 | ~44 |

### 4.2 依赖文件清单

| 文件路径 | 被依赖方用途 |
|---------|-------------|
| `src/commands.ts` | 命令注册与获取 |
| `src/types/command.ts` | Command 类型定义 |
| `src/utils/frontmatterParser.ts` | Frontmatter 解析 |
| `src/utils/markdownConfigLoader.ts` | Markdown 文件加载 |
| `src/utils/skills/skillChangeDetector.ts` | 技能变更监听 |
| `src/hooks/useSkillsChange.ts` | 技能变更 React Hook |
| `src/tools/SkillTool/SkillTool.ts` | 技能执行工具 |
| `src/tools/SkillTool/prompt.ts` | 技能工具提示词 |

### 4.3 关键代码片段

#### 4.3.1 技能过滤条件

```typescript
// SkillsMenu.tsx 第234-236行
function _temp(cmd) {
  return cmd.type === "prompt" && 
    (cmd.loadedFrom === "skills" || 
     cmd.loadedFrom === "commands_DEPRECATED" || 
     cmd.loadedFrom === "plugin" || 
     cmd.loadedFrom === "mcp");
}
```

#### 4.3.2 技能渲染

```typescript
// SkillsMenu.tsx 第225-229行
function _temp3(skill_0) {
  const estimatedTokens = estimateSkillFrontmatterTokens(skill_0);
  const tokenDisplay = `~${formatTokens(estimatedTokens)}`;
  const pluginName = skill_0.source === "plugin" 
    ? skill_0.pluginInfo?.pluginManifest.name 
    : undefined;
  return <Box key={`${skill_0.name}-${skill_0.source}`}>
    <Text>{getCommandName(skill_0)}</Text>
    <Text dimColor={true}>
      {pluginName ? ` · ${pluginName}` : ""} · {tokenDisplay} description tokens
    </Text>
  </Box>;
}
```

#### 4.3.3 MCP 技能来源显示

```typescript
// SkillsMenu.tsx 第33-45行
function getSourceSubtitle(source: SkillSource, skills: SkillCommand[]): string | undefined {
  if (source === 'mcp') {
    const servers = [...new Set(skills.map(s => {
      const idx = s.name.indexOf(':');
      return idx > 0 ? s.name.slice(0, idx) : null;
    }).filter((n): n is string => n != null))];
    return servers.length > 0 ? servers.join(', ') : undefined;
  }
  // ... 其他来源处理
}
```

---

## 5. 依赖与外部交互

### 5.1 上游依赖（调用方）

```
src/commands/skills/skills.tsx
    └── 调用 SkillsMenu 组件

src/commands.ts
    └── getCommands() 提供 Command[] 列表
    └── getSkillToolCommands() 技能工具使用的命令列表
```

### 5.2 下游依赖（被调用方）

```
skills/SkillsMenu.tsx
    ├── src/commands.ts (Command 类型和 getCommandName)
    ├── src/skills/loadSkillsDir.ts (getSkillsPath, estimateSkillFrontmatterTokens)
    ├── src/utils/file.ts (getDisplayPath)
    ├── src/utils/format.ts (formatTokens)
    ├── src/utils/settings/constants.ts (getSettingSourceName, SettingSource)
    ├── src/utils/stringUtils.ts (plural)
    └── src/components/design-system/Dialog.tsx (Dialog 组件)
```

### 5.3 横向交互

| 模块 | 交互方式 | 用途 |
|------|---------|------|
| `skillChangeDetector.ts` | 订阅-发布模式 | 监听技能文件变更 |
| `useSkillsChange.ts` | React Hook | 在 UI 中响应技能变更 |
| `SkillTool.ts` | 工具调用 | 执行技能 |
| `bundled/index.ts` | 注册表模式 | 注册捆绑技能 |

### 5.4 配置依赖

```typescript
// 技能路径配置（来自 loadSkillsDir.ts）
getSkillsPath('userSettings', 'skills')   → ~/.claude/skills
getSkillsPath('projectSettings', 'skills') → .claude/skills
getSkillsPath('policySettings', 'skills')  → <managed>/.claude/skills
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 技能命名冲突

**风险**：不同来源的同名技能可能导致覆盖或混淆

**当前处理**：
- 去重逻辑基于文件路径的 `realpath` 解析（处理符号链接）
- 优先级：managed > user > project > additional > legacy

**代码位置**：`src/skills/loadSkillsDir.ts` 第725-763行

#### 6.1.2 条件技能激活延迟

**风险**：带有 `paths` frontmatter 的条件技能需要文件操作触发，可能延迟激活

**代码位置**：`src/skills/loadSkillsDir.ts` 第997-1058行

#### 6.1.3 MCP 技能安全风险

**风险**：MCP 技能是远程且不受信任的，不应执行内联 shell 命令

**处理**：
```typescript
// loadSkillsDir.ts 第371-396行
if (loadedFrom !== 'mcp') {
  finalContent = await executeShellCommandsInPrompt(...);
}
```

### 6.2 边界情况

| 边界情况 | 处理方式 |
|---------|---------|
| 空技能列表 | 显示引导信息，提示创建技能目录 |
| 大量技能（100+） | 按来源分组，组内按名称排序 |
| Token 估算溢出 | 使用 roughTokenCountEstimation，快速估算 |
| 插件技能显示 | 显示插件名称和来源 |
| MCP 技能显示 | 提取服务器名称列表显示 |

### 6.3 改进建议

#### 6.3.1 性能优化

1. **虚拟滚动**：当技能数量超过 50 个时，考虑使用虚拟滚动优化渲染性能
2. **增量加载**：技能变更时只重新加载变更的部分，而非全部
3. **缓存优化**：Token 估算结果可以缓存，避免重复计算

#### 6.3.2 功能增强

1. **技能搜索**：添加搜索框，支持按名称/描述过滤技能
2. **技能预览**：悬停时显示技能的详细描述和使用示例
3. **快捷调用**：在技能列表中直接提供调用按钮
4. **技能状态指示**：显示技能是否已启用、是否有更新等状态

#### 6.3.3 可维护性改进

1. **类型安全**：SkillsMenu 组件使用了 React Compiler 的 `_c` 函数，代码可读性较差，建议添加更多注释
2. **测试覆盖**：当前没有看到针对 SkillsMenu 的单元测试，建议补充
3. **文档完善**：技能的 frontmatter 字段文档可以更加详细

#### 6.3.4 架构建议

1. **状态管理**：考虑将技能状态提升到全局状态管理，避免多组件间的状态同步问题
2. **错误边界**：为技能加载失败添加更友好的错误提示
3. **懒加载**：对于大量技能，考虑分页或懒加载策略

### 6.4 相关 Issue 模式

根据代码中的注释，以下问题模式需要注意：

1. **Bun FSWatcher 死锁**（`skillChangeDetector.ts` 第52-62行）
   - 使用 `usePolling: true` 作为 workaround
   - 等待上游修复后可移除

2. **符号链接循环**（`markdownConfigLoader.ts`）
   - 使用 device+inode 检测循环
   - Windows 系统使用 realpath 回退

3. **大型 inode 精度丢失**（`markdownConfigLoader.ts` 第465-472行）
   - 使用 `bigint: true` 处理 ExFAT 等文件系统的大 inode

---

## 7. 附录

### 7.1 技能系统完整架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                         用户交互层                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐   │
│  │ /skills 命令  │  │ SkillTool   │  │ 自动建议/自动完成      │   │
│  │ (SkillsMenu) │  │ (技能执行)   │  │ (Slash Command Tool) │   │
│  └──────┬───────┘  └──────┬───────┘  └──────────┬───────────┘   │
└─────────┼─────────────────┼─────────────────────┼───────────────┘
          │                 │                     │
          ▼                 ▼                     ▼
┌─────────────────────────────────────────────────────────────────┐
│                         命令管理层                                │
│                      (src/commands.ts)                           │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  getCommands() → 合并所有来源的命令                        │   │
│  │  ├── 内置命令 (COMMANDS)                                  │   │
│  │  ├── 捆绑技能 (bundledSkills)                             │   │
│  │  ├── 目录技能 (skillDirCommands)                          │   │
│  │  ├── 插件技能 (pluginSkills)                              │   │
│  │  └── 动态技能 (dynamicSkills)                             │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────────────────┐
│                         技能加载层                                │
│                   (src/skills/loadSkillsDir.ts)                  │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌────────────┐ │
│  │ /skills/   │ │ /commands/ │ │  插件      │ │  MCP      │ │
│  │ 目录加载   │ │ 目录加载   │ │ 技能加载   │ │ 技能加载   │ │
│  └─────────────┘ └─────────────┘ └─────────────┘ └────────────┘ │
└─────────────────────────────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────────────────┐
│                         文件系统层                                │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌────────────┐ │
│  │ ~/.claude/ │ │ .claude/   │ │ <managed>/ │ │ --add-dir │ │
│  │ skills/    │ │ skills/    │ │ .claude/   │ │ 路径       │ │
│  └─────────────┘ └─────────────┘ └─────────────┘ └────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

### 7.2 技能生命周期

```
1. 发现阶段
   └── loadSkillsFromSkillsDir() / loadSkillsFromCommandsDir()
       └── 扫描目录 → 读取 SKILL.md → 解析 frontmatter

2. 创建阶段
   └── createSkillCommand()
       └── 构建 Command 对象 → 设置 getPromptForCommand

3. 注册阶段
   └── getCommands() 合并到命令列表

4. 展示阶段
   └── SkillsMenu 按来源分组渲染

5. 调用阶段
   └── SkillTool 执行技能
       ├── inline: 展开到当前对话
       └── fork: 创建子代理执行

6. 变更监听
   └── skillChangeDetector 监听文件变更
       └── 触发缓存清除和重新加载
```

### 7.3 术语表

| 术语 | 定义 |
|------|------|
| Skill | 可复用的提示词模板，通常以 SKILL.md 文件定义 |
| Bundled Skill | 随 CLI 捆绑发布的内置技能 |
| Plugin Skill | 通过插件系统加载的技能 |
| MCP Skill | 通过 Model Context Protocol 加载的技能 |
| Conditional Skill | 带有 paths 条件，只在操作匹配文件时激活的技能 |
| Dynamic Skill | 在会话中动态发现的技能（如嵌套目录中的技能） |
| Frontmatter | Markdown 文件头部的 YAML 元数据块 |
