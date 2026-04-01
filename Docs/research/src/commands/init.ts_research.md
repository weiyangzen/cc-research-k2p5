# init.ts 研究文档

## 场景与职责

`/init` 是 Claude Code 的 **项目初始化命令**，用于帮助用户设置 CLAUDE.md 文件、技能和 hooks。这是用户开始使用 Claude Code 时的主要入口点，为项目提供个性化的配置和指导。

该命令主要服务于：
- 首次在项目中使用 Claude Code 的用户
- 需要创建或更新项目文档的团队
- 希望配置自动化工作流（hooks）和可复用能力（skills）的用户

## 功能点目的

### 1. CLAUDE.md 文件创建
- 分析代码库结构和工作流程
- 创建简洁、有针对性的 CLAUDE.md
- 支持项目级和个人级（CLAUDE.local.md）配置

### 2. 技能（Skills）设置
- 创建可复用的技能文件
- 支持项目特定的工作流封装
- 提供技能模板和最佳实践

### 3. Hooks 配置
- 设置工具事件触发的自动化命令
- 支持 PostToolUse、PreToolUse、Stop 等事件
- 实现格式化、lint 等自动化任务

### 4. 项目分析
- 自动检测项目类型和配置
- 识别构建、测试、lint 命令
- 发现现有的 AI 工具配置（Cursor、Copilot 等）

## 具体技术实现

### 关键流程

```
用户输入 /init
    ↓
检查功能开关（NEW_INIT）
    ↓
标记项目 onboarding 完成
    ↓
返回对应的提示（OLD_INIT_PROMPT 或 NEW_INIT_PROMPT）
    ↓
模型执行多阶段流程：

旧流程（OLD_INIT）：
  - 分析代码库
  - 创建/改进 CLAUDE.md

新流程（NEW_INIT，8 个阶段）：
  Phase 1: 询问设置范围（CLAUDE.md 类型、skills/hooks）
  Phase 2: 探索代码库
  Phase 3: 填补信息缺口（AskUserQuestion）
  Phase 4: 写入 CLAUDE.md
  Phase 5: 写入 CLAUDE.local.md（如选择）
  Phase 6: 创建技能（如选择）
  Phase 7: 创建 hooks（如选择）
  Phase 8: 总结和后续建议
```

### 数据结构

**命令定义**：
```typescript
const command = {
  type: 'prompt',
  name: 'init',
  get description() {
    return feature('NEW_INIT') &&
      (process.env.USER_TYPE === 'ant' ||
        isEnvTruthy(process.env.CLAUDE_CODE_NEW_INIT))
      ? 'Initialize new CLAUDE.md file(s) and optional skills/hooks...'
      : 'Initialize a new CLAUDE.md file with codebase documentation'
  },
  contentLength: 0, // 动态内容
  progressMessage: 'analyzing your codebase',
  source: 'builtin',
  async getPromptForCommand() {
    maybeMarkProjectOnboardingComplete()
    return [{
      type: 'text',
      text: feature('NEW_INIT') && ... ? NEW_INIT_PROMPT : OLD_INIT_PROMPT,
    }]
  },
} satisfies Command
```

### 新旧流程对比

| 特性 | OLD_INIT | NEW_INIT |
|------|----------|----------|
| 阶段数 | 单阶段 | 8 阶段 |
| CLAUDE.local.md | 不支持 | 支持 |
| Skills | 不支持 | 支持 |
| Hooks | 不支持 | 支持 |
| 交互性 | 低 | 高（多轮问答）|
| 项目分析 | 基础 | 深度 |
| 个性化 | 低 | 高 |

### 新流程详细设计

**Phase 1: 询问设置范围**
- 选择 CLAUDE.md 类型：项目级、个人级、或两者
- 选择是否设置 skills 和 hooks

**Phase 2: 探索代码库**
- 启动子代理扫描代码库
- 读取关键文件：manifest、README、CI 配置等
- 检测：构建命令、语言框架、项目结构、代码风格规则等

**Phase 3: 填补信息缺口**
- 使用 AskUserQuestion 收集代码无法回答的信息
- 询问：非明显的命令、PR 规范、环境变量等
- 合成提案并获取用户确认

**Phase 4-5: 写入 CLAUDE.md/CLAUDE.local.md**
- 遵循 "每行必须通过测试：删除这行会导致 Claude 犯错吗？"
- 排除：文件结构列表、标准约定、通用建议
- 包含：非标准命令、与默认不同的风格规则、环境设置等

**Phase 6: 创建技能**
- 从 Phase 3 的队列消费技能偏好
- 创建 `.claude/skills/<skill-name>/SKILL.md`
- 支持 `disable-model-invocation: true` 用于有副作用的工作流

**Phase 7: 创建 hooks**
- 消费 Phase 3 的 hook 偏好
- 支持事件：PostToolUse、PreToolUse、Stop 等
- 目标文件：`.claude/settings.json`（团队）或 `.claude/settings.local.json`（个人）

**Phase 8: 总结**
- 回顾创建的文件
- 提供优化建议列表
- 推荐相关插件

### 关键依赖

| 依赖 | 来源 | 用途 |
|------|------|------|
| `feature()` | `bun:bundle` | 功能开关检查 |
| `maybeMarkProjectOnboardingComplete()` | `projectOnboardingState.js` | 标记 onboarding 完成 |
| `isEnvTruthy()` | `utils/envUtils.ts` | 环境变量检查 |

## 关键代码路径与文件引用

### 核心文件
- `src/commands/init.ts` - 命令实现
- `src/projectOnboardingState.js` - Onboarding 状态管理

### 类型定义
- `src/types/command.ts` - `PromptCommand` 类型

### 命令注册
在 `src/commands.ts` 中注册：
```typescript
import init from './commands/init.js'
// ...
const COMMANDS = memoize((): Command[] => [
  // ...
  init,
  // ...
])
```

### 功能开关
```typescript
// 新流程启用条件
feature('NEW_INIT') && 
(process.env.USER_TYPE === 'ant' || 
 isEnvTruthy(process.env.CLAUDE_CODE_NEW_INIT))
```

## 依赖与外部交互

### 外部依赖

1. **功能开关系统**
   - `NEW_INIT` - 控制新流程启用
   - 内部用户或环境变量启用

2. **Onboarding 系统**
   - `maybeMarkProjectOnboardingComplete()` 标记完成状态
   - 用于首次使用引导和遥测

3. **文件系统**
   - 读取项目文件进行分析
   - 写入 `.claude/` 目录下的配置文件

4. **子代理系统**
   - Phase 2 使用子代理进行代码库探索
   - 并行读取多个文件

5. **AskUserQuestion 工具**
   - 多轮交互收集用户偏好
   - 预览功能显示提案

### 提示内容结构

**OLD_INIT_PROMPT**（约 20 行）：
- 简单的 CLAUDE.md 创建指令
- 基本的注意事项

**NEW_INIT_PROMPT**（约 220 行）：
- 详细的 8 阶段流程说明
- 每个阶段的具体指令
- 文件模板和示例
- 最佳实践指导

### 输出文件位置

- **项目 CLAUDE.md**: `<project-root>/CLAUDE.md`
- **个人 CLAUDE.local.md**: `<project-root>/CLAUDE.local.md`
- **技能**: `.claude/skills/<skill-name>/SKILL.md`
- **Hooks**: `.claude/settings.json` 或 `.claude/settings.local.json`

## 风险、边界与改进建议

### 已知风险

1. **提示长度**
   - NEW_INIT_PROMPT 约 220 行，可能超出某些上下文限制
   - 但内容长度是动态的（`contentLength: 0`）

2. **功能开关复杂性**
   - 新流程启用条件较复杂
   - 用户可能困惑为什么看到不同版本

3. **文件覆盖风险**
   - 创建文件时可能覆盖现有配置
   - 提示中要求先读取现有文件，但仍需谨慎

4. **子代理成本**
   - Phase 2 使用子代理探索代码库
   - 可能产生额外的 API 调用成本

### 边界情况

| 场景 | 处理行为 |
|------|----------|
| 已存在 CLAUDE.md | 提示改进而非覆盖 |
| 非交互式会话 | 可能无法使用 AskUserQuestion |
| 复杂多模块项目 | 建议创建多个子目录 CLAUDE.md |
| Git worktrees | 特殊处理 CLAUDE.local.md 位置 |
| 用户拒绝提案 | 提供 per-item-drop 选项 |

### 改进建议

1. **渐进式披露**
   - 对于简单项目，简化流程
   - 根据项目复杂度动态调整阶段

2. **模板市场**
   - 提供常见项目类型的预构建模板
   - 社区贡献模板

3. **验证机制**
   - 创建后验证 CLAUDE.md 的有效性
   - 提供测试命令

4. **版本控制集成**
   - 自动添加 `.claude/` 到 `.gitignore`
   - 提供提交建议

5. **迁移工具**
   - 从旧版 CLAUDE.md 迁移到新版格式
   - 检测并提示过时的配置

6. **可视化配置**
   - 提供交互式配置界面
   - 减少纯文本提示的复杂性

### 测试要点

- 功能开关的正确评估
- 新旧流程的正确切换
- 提示内容的正确生成
- Onboarding 状态的正确更新
- 多平台兼容性（macOS、Windows、Linux）

### 相关功能

- **`/init-verifiers`** - 类似的初始化流程，专注于验证器技能
- **`/skills`** - 技能管理命令
- **`/hooks`** - Hooks 管理命令
- **Settings 系统** - 配置持久化

### 代码特点

- **条件提示**：根据功能开关返回不同提示
- **纯文本驱动**：所有逻辑在提示中描述
- **高度交互**：新流程依赖大量用户输入
- **最佳实践文档**：提示本身就是详细的指南

### 架构意义

`/init` 命令体现了 Claude Code 的设计理念：
- **最小化核心**：功能通过提示而非硬编码实现
- **用户中心**：高度可配置，适应不同工作流程
- **渐进增强**：从简单到复杂的平滑过渡
