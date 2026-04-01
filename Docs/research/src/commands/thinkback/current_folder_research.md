# Thinkback 命令模块研究文档

## 1. 场景与职责

### 1.1 功能定位

`thinkback` 是 Claude Code 的一个**年度回顾功能命令**，为用户提供个性化的 2025 年度代码使用回顾。该功能通过以下方式工作：

1. **插件依赖模式**：核心功能实现在外部插件（`thinkback` plugin）中，主命令仅负责插件的安装、启用和协调
2. **动画播放**：生成并播放 ASCII 动画展示用户的年度代码使用数据
3. **技能调用**：通过 Skill 工具调用外部插件进行内容编辑、修复和重新生成

### 1.2 用户场景

- 用户运行 `/think-back` 命令触发年度回顾流程
- 首次使用：自动安装 thinkback 插件和相关市场源
- 已生成过动画：提供播放、编辑、修复、重新生成等选项
- 动画播放完成后自动在浏览器中打开 HTML 版本供下载

### 1.3 命令结构

该功能由两个协同工作的命令组成：

| 命令 | 类型 | 可见性 | 职责 |
|------|------|--------|------|
| `/think-back` | `local-jsx` | 公开 | 主入口，管理插件安装/启用，提供交互菜单 |
| `/thinkback-play` | `local` | 隐藏 | 仅播放动画，由 thinkback skill 在生成完成后调用 |

---

## 2. 功能点目的

### 2.1 核心功能点

#### 2.1.1 插件自动管理（ThinkbackInstaller 组件）

**目的**：确保 thinkback 插件及其依赖的市场源已正确安装和启用

**流程**：
1. 检查市场源是否已注册（`loadKnownMarketplacesConfig`）
2. 检查插件是否已安装（`isPluginInstalled`）
3. 按需安装市场源（`addMarketplaceSource`）
4. 按需安装插件（`installSelectedPlugins`）
5. 按需启用已禁用插件（`enablePluginOp`）

#### 2.1.2 交互式菜单（ThinkbackMenu 组件）

**目的**：根据动画生成状态提供不同的用户选项

**状态分支**：
- **未生成过**：显示 "Let's go!" 选项，引导用户生成动画
- **已生成过**：提供四个选项：
  - Play animation - 播放动画
  - Edit content - 编辑内容（调用 Skill 工具）
  - Fix errors - 修复错误（调用 Skill 工具）
  - Regenerate - 重新生成（调用 Skill 工具）

#### 2.1.3 动画播放（playAnimation 函数）

**目的**：在终端中播放 ASCII 动画，并在完成后打开浏览器

**关键步骤**：
1. 验证必要文件存在（`year_in_review.js`, `player.js`）
2. 进入终端备用屏幕（`enterAlternateScreen`）
3. 使用 `execa` 启动 Node.js 子进程运行播放器
4. 退出备用屏幕（`exitAlternateScreen`）
5. 在浏览器中打开 HTML 文件（`year_in_review.html`）

#### 2.1.4 Skill 调用（ThinkbackFlow 组件）

**目的**：将编辑/修复/重新生成操作委托给 thinkback skill

**Prompt 模板**：
- `EDIT_PROMPT`: 调用 skill 的 `mode=edit`
- `FIX_PROMPT`: 调用 skill 的 `mode=fix`
- `REGENERATE_PROMPT`: 调用 skill 的 `mode=regenerate`

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 命令初始化流程

```
用户输入 /think-back
    ↓
加载命令定义（index.ts）
    ↓
检查特性开关（tengu_thinkback）
    ↓
动态加载 thinkback.tsx 模块
    ↓
渲染 ThinkbackFlow 组件
    ↓
执行插件安装/启用检查（ThinkbackInstaller）
    ↓
检查动画生成状态（pathExists(year_in_review.js)）
    ↓
显示对应菜单（ThinkbackMenu）
```

#### 3.1.2 插件安装流程

```
ThinkbackInstaller
    ↓
loadKnownMarketplacesConfig() - 加载已知市场配置
    ↓
isPluginInstalled(pluginId) - 检查插件安装状态
    ↓
[市场未安装] → addMarketplaceSource() - 添加市场源
    ↓
[插件未安装] → installSelectedPlugins([pluginId]) - 安装插件
    ↓
[插件已禁用] → enablePluginOp(pluginId) - 启用插件
    ↓
清除所有缓存（clearAllCaches）
    ↓
触发 onReady 回调
```

#### 3.1.3 动画播放流程

```
用户选择 "Play animation"
    ↓
playAnimation(skillDir)
    ↓
验证 year_in_review.js 存在
    ↓
验证 player.js 存在
    ↓
获取 Ink 实例（instances.get(process.stdout)）
    ↓
enterAlternateScreen() - 进入备用屏幕
    ↓
execa('node', [playerPath], { stdio: 'inherit', cwd: skillDir })
    ↓
动画播放完成（或用户中断）
    ↓
exitAlternateScreen() - 退出备用屏幕
    ↓
检查并打开 year_in_review.html（浏览器）
```

### 3.2 数据结构

#### 3.2.1 命令定义结构

```typescript
// src/commands/thinkback/index.ts
const thinkback = {
  type: 'local-jsx',           // 命令类型：本地 JSX 组件
  name: 'think-back',          // 命令名称（用户输入）
  description: 'Your 2025 Claude Code Year in Review',
  isEnabled: () => checkStatsigFeatureGate_CACHED_MAY_BE_STALE('tengu_thinkback'),
  load: () => import('./thinkback.js'),  // 懒加载
} satisfies Command
```

#### 3.2.2 安装状态类型

```typescript
// src/commands/thinkback/thinkback.tsx
type InstallState = 
  | { phase: 'checking' }
  | { phase: 'installing-marketplace' }
  | { phase: 'installing-plugin' }
  | { phase: 'enabling-plugin' }
  | { phase: 'ready' }
  | { phase: 'error'; message: string }
```

#### 3.2.3 菜单动作类型

```typescript
type MenuAction = 'play' | 'edit' | 'fix' | 'regenerate'
type GenerativeAction = Exclude<MenuAction, 'play'>
```

### 3.3 关键协议与接口

#### 3.3.1 插件标识符格式

```typescript
// 插件 ID 格式: thinkback@{marketplace}
function getPluginId(): string {
  return `thinkback@${getMarketplaceName()}`
}

// 市场名称根据用户类型变化
function getMarketplaceName(): string {
  return process.env.USER_TYPE === 'ant' 
    ? 'claude-code-marketplace'      // 内部市场
    : 'claude-plugins-official'      // 官方市场
}
```

#### 3.3.2 Skill 调用协议

```typescript
// 通过 Skill 工具调用 thinkback skill 的不同模式
const EDIT_PROMPT = 'Use the Skill tool to invoke the "thinkback" skill with mode=edit to modify my existing Claude Code year in review animation...'

const FIX_PROMPT = 'Use the Skill tool to invoke the "thinkback" skill with mode=fix to fix validation or rendering errors...'

const REGENERATE_PROMPT = 'Use the Skill tool to invoke the "thinkback" skill with mode=regenerate to create a completely new Claude Code year in review animation...'
```

#### 3.3.3 动画播放结果

```typescript
interface AnimationResult {
  success: boolean
  message: string
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件路径 | 职责 | 关键导出 |
|----------|------|----------|
| `src/commands/thinkback/index.ts` | 命令定义与注册 | `thinkback` 命令定义 |
| `src/commands/thinkback/thinkback.tsx` | 主实现（UI 组件 + 逻辑） | `call()`, `playAnimation()` |
| `src/commands/thinkback-play/index.ts` | 播放命令定义 | `thinkbackPlay` 命令定义 |
| `src/commands/thinkback-play/thinkback-play.ts` | 播放命令实现 | `call()` |

### 4.2 依赖文件

| 文件路径 | 用途 |
|----------|------|
| `src/commands.ts` | 命令注册中心，导入 thinkback 和 thinkbackPlay |
| `src/services/analytics/growthbook.ts` | 特性开关检查（`checkStatsigFeatureGate_CACHED_MAY_BE_STALE`） |
| `src/utils/plugins/marketplaceManager.ts` | 市场源管理（`addMarketplaceSource`, `refreshMarketplace`） |
| `src/utils/plugins/installedPluginsManager.ts` | 插件安装状态（`isPluginInstalled`, `loadInstalledPluginsV2`） |
| `src/utils/plugins/pluginLoader.ts` | 插件加载（`loadAllPlugins`） |
| `src/utils/plugins/pluginStartupCheck.ts` | 插件安装（`installSelectedPlugins`） |
| `src/services/plugins/pluginOperations.ts` | 插件操作（`enablePluginOp`） |
| `src/utils/plugins/cacheUtils.ts` | 缓存管理（`clearAllCaches`） |
| `src/utils/plugins/officialMarketplace.ts` | 官方市场常量 |
| `src/ink/instances.ts` | Ink 终端实例管理 |
| `src/types/command.ts` | 命令类型定义 |

### 4.3 关键函数调用链

#### 4.3.1 获取 Skill 目录

```
getThinkbackSkillDir()
  └── loadAllPlugins()
      └── 遍历 enabled 插件列表
      └── 匹配 thinkback 插件
      └── join(thinkbackPlugin.path, 'skills', 'thinkback')
```

#### 4.3.2 播放动画

```
playAnimation(skillDir)
  ├── readFile(dataPath)      // year_in_review.js
  ├── readFile(playerPath)    // player.js
  ├── instances.get(process.stdout)  // 获取 Ink 实例
  ├── inkInstance.enterAlternateScreen()
  ├── execa('node', [playerPath], { stdio: 'inherit', cwd: skillDir })
  ├── inkInstance.exitAlternateScreen()
  └── execFileNoThrow(openCmd, [htmlPath])  // 打开浏览器
```

---

## 5. 依赖与外部交互

### 5.1 外部依赖

#### 5.1.1 NPM 依赖

| 包名 | 用途 |
|------|------|
| `execa` | 执行子进程（播放动画、打开浏览器） |
| `react` | UI 组件渲染（Ink 基于 React） |

#### 5.1.2 外部插件依赖

| 插件 | 来源 | 用途 |
|------|------|------|
| `thinkback` | `anthropics/claude-plugins-official` 或 `anthropics/claude-code-marketplace` | 年度回顾动画生成和播放逻辑 |

### 5.2 文件系统交互

| 路径 | 用途 |
|------|------|
| `{skillDir}/year_in_review.js` | 动画数据文件 |
| `{skillDir}/player.js` | 动画播放器脚本 |
| `{skillDir}/year_in_review.html` | HTML 版本，用于浏览器展示 |
| `~/.claude/plugins/known_marketplaces.json` | 市场源配置 |
| `~/.claude/plugins/installed_plugins.json` | 已安装插件记录 |

### 5.3 环境变量依赖

| 变量 | 用途 |
|------|------|
| `USER_TYPE` | 区分内部（'ant'）和外部用户，决定使用哪个市场源 |
| `tengu_thinkback` (特性开关) | 控制功能是否启用 |

### 5.4 终端交互

| 交互 | 实现 |
|------|------|
| 全屏动画播放 | Ink `enterAlternateScreen` / `exitAlternateScreen` |
| 菜单选择 | `Select` 组件（`src/components/CustomSelect/select.js`） |
| 加载状态 | `Spinner` 组件（`src/components/Spinner.js`） |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 插件依赖风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| 插件不可用 | thinkback 插件未在市场源中发布 | 特性开关控制，错误时提示用户手动安装 |
| 安装失败 | 网络问题导致插件下载失败 | 错误处理，提示运行 `/plugin` 手动安装 |
| 版本不兼容 | 插件版本与 CLI 版本不匹配 | 通过市场源管理版本 |

#### 6.1.2 文件系统风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| 文件缺失 | `year_in_review.js` 或 `player.js` 不存在 | 前置检查，友好错误提示 |
| 权限问题 | 无法读取插件文件 | 错误捕获，返回可读错误信息 |

#### 6.1.3 终端交互风险

| 风险 | 描述 | 缓解措施 |
|------|------|----------|
| 备用屏幕未退出 | 动画中断后备用屏幕未正确退出 | `finally` 块确保 `exitAlternateScreen` 被调用 |
| 无终端实例 | 无法获取 Ink 实例 | 错误检查，返回失败信息 |

### 6.2 边界条件

#### 6.2.1 用户类型边界

```typescript
// 内部用户 vs 外部用户使用不同市场源
const INTERNAL_MARKETPLACE_NAME = 'claude-code-marketplace'
const INTERNAL_MARKETPLACE_REPO = 'anthropics/claude-code-marketplace'
const OFFICIAL_MARKETPLACE_REPO = 'anthropics/claude-plugins-official'
```

#### 6.2.2 特性开关边界

```typescript
// 命令仅在特性开关启用时可见
isEnabled: () => checkStatsigFeatureGate_CACHED_MAY_BE_STALE('tengu_thinkback')
```

#### 6.2.3 非交互模式边界

```typescript
// thinkback-play 命令不支持非交互模式
supportsNonInteractive: false  // thinkback-play
// think-back 作为 local-jsx 命令天然不支持非交互模式
```

### 6.3 改进建议

#### 6.3.1 错误处理增强

```typescript
// 当前：简单的错误提示
// 建议：添加重试机制、更详细的故障排除指南
```

#### 6.3.2 缓存优化

```typescript
// 当前：每次调用都重新检查插件状态
// 建议：在会话期间缓存插件检查结果，减少磁盘 I/O
```

#### 6.3.3 测试覆盖

| 测试类型 | 建议 |
|----------|------|
| 单元测试 | 为 `playAnimation` 添加 mock 测试 |
| 集成测试 | 测试插件安装流程的完整路径 |
| E2E 测试 | 验证动画播放和浏览器打开功能 |

#### 6.3.4 代码结构优化

1. **分离关注点**：将插件安装逻辑从 UI 组件中提取到独立的服务模块
2. **类型安全**：为 Skill 调用模式（edit/fix/regenerate）添加更严格的类型定义
3. **配置化**：将 Prompt 模板外部化，便于非代码修改

#### 6.3.5 用户体验改进

1. **进度指示**：在插件安装期间提供更详细的进度反馈
2. **取消支持**：允许用户在插件安装过程中取消操作
3. **离线模式**：检测离线状态，提供缓存版本播放选项

---

## 7. 附录

### 7.1 命令注册位置

```typescript
// src/commands.ts (行 124-125)
import thinkback from './commands/thinkback/index.js'
import thinkbackPlay from './commands/thinkback-play/index.js'

// src/commands.ts (行 329-330，在 COMMANDS 数组中)
thinkback,
thinkbackPlay,
```

### 7.2 相关 Skill 调用

```typescript
// thinkback skill 的调用模式
mode: 'edit'        // 修改现有动画
mode: 'fix'         // 修复验证或渲染错误
mode: 'regenerate'  // 重新生成动画
```

### 7.3 文件结构

```
src/commands/thinkback/
├── index.ts        # 命令定义
└── thinkback.tsx   # 主实现（554 行）

src/commands/thinkback-play/
├── index.ts        # 播放命令定义
└── thinkback-play.ts  # 播放命令实现（43 行）
```
