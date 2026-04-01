# 研究文档：src/commands/thinkback-play/

## 1. 场景与职责

### 1.1 功能定位

`thinkback-play` 是一个**隐藏的本地命令**，专门用于播放 Claude Code 的年度回顾动画（Year in Review）。该命令不直接面向用户，而是由 thinkback skill 在动画生成完成后自动调用。

### 1.2 使用场景

| 场景 | 说明 |
|------|------|
| 动画播放 | 用户运行 `/think-back` 生成年度回顾动画后，skill 调用此命令播放动画 |
| 独立触发 | 已生成动画的用户可以直接运行 `/thinkback-play` 重新播放 |
| 非交互模式 | **不支持**非交互模式（`supportsNonInteractive: false`） |

### 1.3 命令属性

```typescript
{
  type: 'local',           // 本地命令类型
  name: 'thinkback-play',  // 命令名称
  description: 'Play the thinkback animation',
  isEnabled: () => checkStatsigFeatureGate_CACHED_MAY_BE_STALE('tengu_thinkback'),  // 特性开关
  isHidden: true,          // 隐藏命令，不在帮助/自动补全中显示
  supportsNonInteractive: false,  // 不支持非交互模式
}
```

---

## 2. 功能点目的

### 2.1 核心功能

1. **插件安装验证**：检查 thinkback 插件是否已安装
2. **技能目录定位**：从插件安装元数据中提取技能目录路径
3. **动画播放**：调用 `playAnimation` 函数播放 ASCII 动画
4. **结果返回**：返回播放结果（成功/失败消息）

### 2.2 与 `/think-back` 命令的区别

| 特性 | `/think-back` | `/thinkback-play` |
|------|---------------|-------------------|
| 类型 | `local-jsx` | `local` |
| 可见性 | 用户可见 | 隐藏 |
| 功能 | 安装插件、生成动画、播放动画 | 仅播放动画 |
| 交互 | 完整 UI 流程（安装器 + 菜单） | 直接执行 |
| 调用方式 | 用户直接输入 | 由 skill 调用或用户直接输入 |

---

## 3. 具体技术实现

### 3.1 文件结构

```
src/commands/thinkback-play/
├── index.ts            # 命令定义与导出（17 行）
└── thinkback-play.ts   # 命令实现（43 行）
```

### 3.2 关键流程

#### 3.2.1 命令入口（index.ts）

```typescript
const thinkbackPlay = {
  type: 'local',
  name: 'thinkback-play',
  description: 'Play the thinkback animation',
  isEnabled: () => checkStatsigFeatureGate_CACHED_MAY_BE_STALE('tengu_thinkback'),
  isHidden: true,
  supportsNonInteractive: false,
  load: () => import('./thinkback-play.js'),
} satisfies Command
```

**特性开关**：`tengu_thinkback` 通过 GrowthBook/Statsig 控制功能可用性。

#### 3.2.2 播放逻辑（thinkback-play.ts）

```typescript
export async function call(): Promise<LocalCommandResult> {
  // 1. 获取已安装插件数据（V2 格式）
  const v2Data = loadInstalledPluginsV2()
  const pluginId = getPluginId()  // "thinkback@claude-plugins-official" 或 "thinkback@claude-code-marketplace"
  const installations = v2Data.plugins[pluginId]

  // 2. 验证插件安装状态
  if (!installations || installations.length === 0) {
    return {
      type: 'text',
      value: 'Thinkback plugin not installed. Run /think-back first to install it.',
    }
  }

  // 3. 获取安装路径
  const firstInstall = installations[0]
  if (!firstInstall?.installPath) {
    return {
      type: 'text',
      value: 'Thinkback plugin installation path not found.',
    }
  }

  // 4. 构造技能目录路径并播放
  const skillDir = join(firstInstall.installPath, 'skills', SKILL_NAME)
  const result = await playAnimation(skillDir)
  return { type: 'text', value: result.message }
}
```

### 3.3 数据结构

#### 3.3.1 插件标识符

```typescript
const INTERNAL_MARKETPLACE_NAME = 'claude-code-marketplace'  // 内部/Ant 用户
const SKILL_NAME = 'thinkback'

function getPluginId(): string {
  const marketplaceName =
    process.env.USER_TYPE === 'ant'
      ? INTERNAL_MARKETPLACE_NAME
      : OFFICIAL_MARKETPLACE_NAME  // 'claude-plugins-official'
  return `thinkback@${marketplaceName}`
}
```

#### 3.3.2 返回类型

```typescript
type LocalCommandResult =
  | { type: 'text'; value: string }
  | { type: 'compact'; compactionResult: CompactionResult; displayText?: string }
  | { type: 'skip' }
```

### 3.4 依赖模块

| 模块 | 路径 | 用途 |
|------|------|------|
| `loadInstalledPluginsV2` | `../../utils/plugins/installedPluginsManager.js` | 读取已安装插件元数据（V2 格式） |
| `OFFICIAL_MARKETPLACE_NAME` | `../../utils/plugins/officialMarketplace.js` | 官方市场名称常量 |
| `playAnimation` | `../thinkback/thinkback.js` | 实际播放动画的函数 |

---

## 4. 关键代码路径与文件引用

### 4.1 调用链

```
用户输入 /thinkback-play
    ↓
[src/commands.ts] 命令路由
    ↓
[src/commands/thinkback-play/index.ts] thinkbackPlay.load()
    ↓
[src/commands/thinkback-play/thinkback-play.ts] call()
    ↓
1. [src/utils/plugins/installedPluginsManager.ts] loadInstalledPluginsV2()
    ↓
2. [src/commands/thinkback/thinkback.tsx] playAnimation(skillDir)
    ↓
   - 读取 year_in_review.js（动画数据）
   - 读取 player.js（播放器脚本）
   - 执行 node player.js（子进程）
   - 打开 year_in_review.html（浏览器）
```

### 4.2 核心文件引用

| 文件 | 角色 | 关键导出 |
|------|------|----------|
| `src/commands/thinkback-play/index.ts` | 命令定义 | `thinkbackPlay` 命令配置 |
| `src/commands/thinkback-play/thinkback-play.ts` | 播放实现 | `call(): Promise<LocalCommandResult>` |
| `src/commands/thinkback/thinkback.tsx` | 动画播放核心 | `playAnimation(skillDir)` |
| `src/utils/plugins/installedPluginsManager.ts` | 插件状态管理 | `loadInstalledPluginsV2()` |
| `src/utils/plugins/officialMarketplace.ts` | 市场常量 | `OFFICIAL_MARKETPLACE_NAME` |
| `src/services/analytics/growthbook.ts` | 特性开关 | `checkStatsigFeatureGate_CACHED_MAY_BE_STALE()` |

### 4.3 技能文件结构（运行时依赖）

```
{installPath}/
└── skills/
    └── thinkback/
        ├── year_in_review.js   # 动画数据（由 skill 生成）
        ├── player.js           # ASCII 播放器脚本
        └── year_in_review.html # HTML 版本（用于浏览器打开）
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖

```typescript
// 命令框架
import type { Command } from '../../commands.js'
import type { LocalCommandResult } from '../../commands.js'

// 特性开关
import { checkStatsigFeatureGate_CACHED_MAY_BE_STALE } from '../../services/analytics/growthbook.js'

// 插件管理
import { loadInstalledPluginsV2 } from '../../utils/plugins/installedPluginsManager.js'
import { OFFICIAL_MARKETPLACE_NAME } from '../../utils/plugins/officialMarketplace.js'

// 动画播放（来自 thinkback 命令模块）
import { playAnimation } from '../thinkback/thinkback.js'
```

### 5.2 外部依赖（通过 thinkback 模块）

| 依赖 | 用途 |
|------|------|
| `execa` | 执行播放器子进程 |
| `fs/promises` | 读取动画数据文件 |
| `ink` | 终端实例管理（进入/退出备用屏幕） |

### 5.3 环境变量

| 变量 | 用途 |
|------|------|
| `USER_TYPE` | 判断使用内部市场还是官方市场（`ant` vs `external`） |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 插件未安装错误处理

```typescript
if (!installations || installations.length === 0) {
  return {
    type: 'text',
    value: 'Thinkback plugin not installed. Run /think-back first to install it.',
  }
}
```

**风险**：如果用户从未运行过 `/think-back`，会收到友好的错误提示。但如果插件安装损坏（`installPath` 为空），错误信息不够具体。

#### 6.1.2 多安装项处理

代码只使用 `installations[0]`（第一个安装项），忽略其他作用域的安装：

```typescript
const firstInstall = installations[0]
```

**风险**：如果插件在多个作用域安装（如 user + project），可能使用非预期的版本。

#### 6.1.3 硬编码技能名称

```typescript
const SKILL_NAME = 'thinkback'
```

**风险**：如果插件内部技能目录结构变更，需要同步修改此处。

### 6.2 边界情况

| 场景 | 行为 |
|------|------|
| 插件已安装但未启用 | 返回错误（需通过 `/think-back` 启用） |
| 动画数据文件缺失 | `playAnimation` 内部处理，返回 "No animation found" |
| 播放器脚本缺失 | `playAnimation` 内部处理，返回 "Player script not found" |
| 终端实例不可用 | `playAnimation` 返回 "Failed to access terminal instance" |
| 用户中断播放（Ctrl+C） | 捕获异常，正常退出备用屏幕 |

### 6.3 改进建议

#### 6.3.1 支持非交互模式

当前 `supportsNonInteractive: false` 限制了在 CI/CD 或脚本中使用。可以考虑：

```typescript
// 添加非交互支持
supportsNonInteractive: true,
// 在非交互模式下直接播放，无需终端 UI
```

#### 6.3.2 安装项选择逻辑

改进多安装项处理，优先选择当前项目作用域：

```typescript
import { isInstallationRelevantToCurrentProject } from '../../utils/plugins/installedPluginsManager.js'

const relevantInstall = installations.find(isInstallationRelevantToCurrentProject) 
  ?? installations[0]  // 回退到第一个
```

#### 6.3.3 动画缓存检查

添加预播放检查，避免执行不存在的动画：

```typescript
import { pathExists } from '../../utils/file.js'

const dataPath = join(skillDir, 'year_in_review.js')
if (!(await pathExists(dataPath))) {
  return {
    type: 'text',
    value: 'Animation data not found. Run /think-back to generate first.',
  }
}
```

#### 6.3.4 错误码标准化

当前错误信息是字符串，建议增加错误码便于程序处理：

```typescript
return {
  type: 'text',
  value: JSON.stringify({
    error: 'PLUGIN_NOT_INSTALLED',
    message: 'Thinkback plugin not installed.',
    suggestion: 'Run /think-back first to install it.',
  }),
}
```

#### 6.3.5 单元测试覆盖

当前无直接测试，建议添加：

```typescript
// 测试场景：
// 1. 插件未安装 → 返回错误
// 2. 安装路径缺失 → 返回错误
// 3. 正常播放 → 调用 playAnimation
// 4. playAnimation 失败 → 返回错误消息
```

### 6.4 相关 Issue/PR 参考

- 该命令与 `/think-back` 命令紧密耦合，修改时需同步考虑
- 插件 V2 格式迁移已完成（`installed_plugins.json`）
- GrowthBook 特性开关替代了原有的 Statsig 实现

---

## 7. 总结

`thinkback-play` 是一个简洁的隐藏命令，职责单一：**在已安装 thinkback 插件的前提下播放年度回顾动画**。它通过读取插件安装元数据定位技能目录，然后委托 `thinkback.tsx` 中的 `playAnimation` 函数完成实际播放。

命令设计遵循了关注点分离原则：
- `thinkback-play`：负责插件状态检查和路径解析
- `thinkback/playAnimation`：负责实际的动画播放逻辑

这种分离使得 skill 可以在生成完成后直接调用播放功能，而无需重复实现插件检查逻辑。
