# 研究文档: src/plugins/bundled

## 目录

1. [场景与职责](#场景与职责)
2. [功能点目的](#功能点目的)
3. [具体技术实现](#具体技术实现)
4. [关键代码路径与文件引用](#关键代码路径与文件引用)
5. [依赖与外部交互](#依赖与外部交互)
6. [风险、边界与改进建议](#风险边界与改进建议)

---

## 场景与职责

### 定位与目标

`src/plugins/bundled` 是 Claude Code CLI 的**内置插件初始化模块**，负责注册和管理随 CLI 一起发布的内置插件（built-in plugins）。这些插件与 CLI 代码一起打包，用户可以通过 `/plugin` UI 界面显式启用或禁用它们。

### 与 bundled skills 的区别

项目中有两个相似但不同的概念：

| 特性 | `src/plugins/bundled` (内置插件) | `src/skills/bundled` (捆绑技能) |
|------|----------------------------------|--------------------------------|
| 用户可切换 | ✅ 是，通过 `/plugin` UI | ❌ 否，自动启用 |
| 配置复杂度 | 支持 skills + hooks + MCP servers | 仅支持 skills |
| 启用逻辑 | 用户显式控制 | 自动启用或基于条件 |
| 典型用途 | 复杂功能需要用户同意 | 简单功能直接可用 |
| 示例 | (当前无注册) | `/batch`, `/verify`, `/simplify` |

### 当前状态

**重要**: 截至研究时，`src/plugins/bundled/index.ts` 是一个**空实现的脚手架**，尚未注册任何实际的内置插件。代码注释表明这是为未来迁移某些 bundled skills 到用户可切换的内置插件而预留的基础设施。

---

## 功能点目的

### 核心功能

1. **内置插件注册入口**: 提供 `initBuiltinPlugins()` 函数作为 CLI 启动时注册内置插件的统一入口
2. **用户可控开关**: 内置插件出现在 `/plugin` UI 中，用户可以显式启用/禁用
3. **设置持久化**: 用户的启用/禁用选择持久化到 `settings.json` 的 `enabledPlugins` 字段
4. **多组件支持**: 内置插件可以提供 skills、hooks 和 MCP servers

### 使用场景

```typescript
// 未来使用示例（当前未实现）
// 在 initBuiltinPlugins() 中注册一个内置插件
import { registerBuiltinPlugin } from '../builtinPlugins.js'

export function initBuiltinPlugins(): void {
  registerBuiltinPlugin({
    name: 'my-builtin-feature',
    description: 'A user-toggleable built-in feature',
    version: '1.0.0',
    defaultEnabled: true,
    skills: [...],
    hooks: {...},
    mcpServers: {...}
  })
}
```

---

## 具体技术实现

### 关键流程

#### 1. 启动初始化流程

```
src/main.tsx:1924
    │
    ▼
initBuiltinPlugins() ──→ src/plugins/bundled/index.ts
    │
    │ (当前为空实现，未来会调用 registerBuiltinPlugin)
    │
    ▼
registerBuiltinPlugin() ──→ src/plugins/builtinPlugins.ts
    │
    ▼
BUILTIN_PLUGINS: Map<string, BuiltinPluginDefinition>
```

#### 2. 插件加载流程

```
src/utils/plugins/pluginLoader.ts:loadAllPlugins()
    │
    ├── 1. 加载市场插件 (marketplaceLoader)
    ├── 2. 加载会话插件 (loadSessionOnlyPlugins)
    └── 3. 加载内置插件 (getBuiltinPlugins) ← 从这里获取
            │
            ▼
        src/plugins/builtinPlugins.ts:getBuiltinPlugins()
            │
            ├── 读取用户设置 (getSettings_DEPRECATED)
            ├── 检查 isAvailable() 条件
            ├── 确定启用状态 (user > default > true)
            └── 返回 { enabled: LoadedPlugin[], disabled: LoadedPlugin[] }
```

#### 3. 技能命令整合流程

```
src/commands.ts:getCommands()
    │
    ├── 内置插件技能 ──→ getBuiltinPluginSkillCommands()
    │                       │
    │                       ▼
    │                   src/plugins/builtinPlugins.ts
    │                       - 只返回 enabled 插件的技能
    │                       - 转换为 Command 对象
    │
    ├── 捆绑技能 ─────→ getBundledSkills()
    └── 插件技能 ─────→ getPluginSkills()
```

### 数据结构

#### BuiltinPluginDefinition (内置插件定义)

```typescript
// src/types/plugin.ts:18-35
export type BuiltinPluginDefinition = {
  /** 插件名称 (用于 {name}@builtin 标识符) */
  name: string
  /** 在 /plugin UI 中显示的描述 */
  description: string
  /** 可选版本字符串 */
  version?: string
  /** 此插件提供的技能 */
  skills?: BundledSkillDefinition[]
  /** 此插件提供的 hooks */
  hooks?: HooksSettings
  /** 此插件提供的 MCP servers */
  mcpServers?: Record<string, McpServerConfig>
  /** 插件是否可用 (基于系统能力) */
  isAvailable?: () => boolean
  /** 默认启用状态 (用户设置前的默认值) */
  defaultEnabled?: boolean
}
```

#### LoadedPlugin (加载后的插件)

```typescript
// src/types/plugin.ts:48-70
export type LoadedPlugin = {
  name: string
  manifest: PluginManifest
  path: string
  source: string
  repository: string
  enabled?: boolean
  isBuiltin?: boolean  // ← 内置插件标记
  sha?: string
  commandsPath?: string
  agentsPath?: string
  skillsPath?: string
  hooksConfig?: HooksSettings
  mcpServers?: Record<string, McpServerConfig>
  // ...
}
```

### 插件 ID 格式

内置插件使用特殊的 ID 格式来与市场插件区分：

```typescript
// src/plugins/builtinPlugins.ts:23
export const BUILTIN_MARKETPLACE_NAME = 'builtin'

// 插件 ID 格式: {name}@builtin
// 示例: "my-feature@builtin"

// 检测函数
export function isBuiltinPluginId(pluginId: string): boolean {
  return pluginId.endsWith(`@${BUILTIN_MARKETPLACE_NAME}`)
}
```

### 启用状态决策逻辑

```typescript
// src/plugins/builtinPlugins.ts:71-76
const userSetting = settings?.enabledPlugins?.[pluginId]
const isEnabled =
  userSetting !== undefined
    ? userSetting === true
    : (definition.defaultEnabled ?? true)
```

优先级：**用户设置 > 插件默认值 > true**

---

## 关键代码路径与文件引用

### 核心文件

| 文件 | 职责 | 关键导出 |
|------|------|----------|
| `src/plugins/bundled/index.ts` | 内置插件初始化入口 | `initBuiltinPlugins()` |
| `src/plugins/builtinPlugins.ts` | 内置插件注册表管理 | `registerBuiltinPlugin()`, `getBuiltinPlugins()`, `getBuiltinPluginSkillCommands()`, `isBuiltinPluginId()` |
| `src/types/plugin.ts` | 类型定义 | `BuiltinPluginDefinition`, `LoadedPlugin`, `PluginError` |

### 调用方文件

| 文件 | 调用内容 | 用途 |
|------|----------|------|
| `src/main.tsx:93,1924` | `initBuiltinPlugins()` | CLI 启动时初始化 |
| `src/commands.ts:162,377` | `getBuiltinPluginSkillCommands()` | 获取内置插件技能命令 |
| `src/utils/plugins/pluginLoader.ts:52,3172` | `getBuiltinPlugins()` | 加载所有插件时合并内置插件 |
| `src/services/plugins/pluginOperations.ts:16,582` | `isBuiltinPluginId()` | 启用/禁用操作时检测内置插件 |
| `src/commands/plugin/ManagePlugins.tsx:20,216` | `getBuiltinPluginDefinition()` | UI 显示内置插件详情 |
| `src/utils/telemetry/pluginTelemetry.ts:33,77` | `BUILTIN_MARKETPLACE_NAME` | 遥测分类 |

### 相关 bundled skills 文件

| 文件 | 说明 |
|------|------|
| `src/skills/bundled/index.ts` | bundled skills 初始化入口 (对比参考) |
| `src/skills/bundledSkills.ts` | bundled skills 注册表 |
| `src/skills/bundled/batch.ts` | 批量处理 skill (可能未来迁移为内置插件) |
| `src/skills/bundled/claudeInChrome.ts` | Chrome 自动化 skill |

---

## 依赖与外部交互

### 依赖模块

```
src/plugins/bundled/index.ts
    └── (无直接依赖，纯脚手架)

src/plugins/builtinPlugins.ts
    ├── src/commands.ts (类型: Command)
    ├── src/skills/bundledSkills.ts (类型: BundledSkillDefinition)
    ├── src/types/plugin.ts (类型: BuiltinPluginDefinition, LoadedPlugin)
    └── src/utils/settings/settings.ts (函数: getSettings_DEPRECATED)
```

### 设置系统集成

内置插件的启用状态存储在 `settings.json` 中：

```json
{
  "enabledPlugins": {
    "my-feature@builtin": true,
    "another-feature@builtin": false
  }
}
```

相关代码：
- `src/utils/settings/types.ts:559-567` - `enabledPlugins` schema 定义
- `src/services/plugins/pluginOperations.ts:582-603` - 内置插件启用/禁用逻辑

### UI 集成

`/plugin` 命令 UI 通过以下方式与内置插件交互：

1. **列表显示**: `loadAllPlugins()` 返回的插件列表包含内置插件
2. **详情显示**: `getBuiltinPluginDefinition()` 获取内置插件的 skills/hooks/MCP 信息
3. **启用/禁用**: `enablePluginOp()` / `disablePluginOp()` 特殊处理内置插件

代码位置：
- `src/commands/plugin/ManagePlugins.tsx:210-233` - 内置插件组件加载逻辑

### 遥测集成

```typescript
// src/utils/telemetry/pluginTelemetry.ts:77
if (marketplace === BUILTIN_MARKETPLACE_NAME) return 'default-bundle'
```

内置插件在遥测中被分类为 `'default-bundle'` 作用域。

---

## 风险、边界与改进建议

### 当前风险

#### 1. 空实现风险

**问题**: `initBuiltinPlugins()` 当前为空实现，没有注册任何内置插件。

**影响**: 基础设施已就绪但未实际使用，可能导致：
- 代码维护者不清楚此功能的存在目的
- 未来迁移 bundled skills 时缺乏参考示例

**缓解**: 代码已预留详细注释说明用途，并指向 `src/skills/bundled/` 作为参考。

#### 2. 命名混淆风险

**问题**: `bundled` 一词在代码库中有两个含义：
- `src/plugins/bundled/` - 内置插件初始化
- `src/skills/bundled/` - 捆绑技能
- `Command.source: 'bundled'` - 用于内置插件技能（见下方注释）

```typescript
// src/plugins/builtinPlugins.ts:145-149
// 'bundled' not 'builtin' — 'builtin' in Command.source means hardcoded
// slash commands (/help, /clear). Using 'bundled' keeps these skills in
// the Skill tool's listing, analytics name logging, and prompt-truncation
// exemption.
```

#### 3. 设置迁移风险

**问题**: 如果未来将 bundled skills 迁移为内置插件，需要考虑：
- 用户已习惯的自动启用行为可能改变
- 需要迁移逻辑或保持向后兼容

### 边界情况

#### 1. 可用性检查

内置插件可以通过 `isAvailable()` 函数控制是否显示：

```typescript
{
  name: 'platform-specific-feature',
  isAvailable: () => process.platform === 'darwin',
  // ...
}
```

不可用的插件会被完全隐藏（不出现在 `/plugin` UI 中）。

#### 2. 默认启用状态

```typescript
{
  name: 'optional-feature',
  defaultEnabled: false,  // 默认禁用，用户需手动启用
  // ...
}
```

#### 3. 本地代理模式

```typescript
// src/main.tsx:1923-1926
if (process.env.CLAUDE_CODE_ENTRYPOINT !== 'local-agent') {
  initBuiltinPlugins();
  initBundledSkills();
}
```

本地代理模式下跳过内置插件和捆绑技能初始化。

### 改进建议

#### 1. 添加示例插件

建议添加一个示例内置插件作为参考实现：

```typescript
// src/plugins/bundled/index.ts
export function initBuiltinPlugins(): void {
  // 示例：一个简单的内置插件
  registerBuiltinPlugin({
    name: 'example-builtin',
    description: 'Example built-in plugin for reference',
    version: '1.0.0',
    defaultEnabled: false,
    skills: [],
  })
}
```

#### 2. 自动发现机制

当前需要手动在 `initBuiltinPlugins()` 中注册。未来可考虑：
- 基于文件系统的自动发现（如 `src/plugins/bundled/*.ts`）
- 装饰器模式标记内置插件

#### 3. 文档完善

- 添加开发文档说明何时应该使用内置插件 vs bundled skills
- 提供从 bundled skill 迁移到内置插件的指南

#### 4. 测试覆盖

当前未发现针对内置插件系统的单元测试。建议添加：
- `registerBuiltinPlugin()` 的测试
- `getBuiltinPlugins()` 的启用/禁用逻辑测试
- `isBuiltinPluginId()` 的边界情况测试

### 相关 TODO 注释

```typescript
// src/plugins/bundled/index.ts:21-22
// No built-in plugins registered yet — this is the scaffolding for
// migrating bundled skills that should be user-toggleable.
```

---

## 总结

`src/plugins/bundled` 是一个**已就绪但未启用**的基础设施模块，旨在支持用户可切换的内置插件。当前系统处于脚手架状态，等待未来将某些 bundled skills 迁移至此系统。

关键要点：
1. 与 `src/skills/bundled` 的区别在于用户可控性
2. 插件 ID 格式为 `{name}@builtin`
3. 启用状态存储在 `settings.json` 的 `enabledPlugins` 中
4. 完整集成到 `/plugin` UI 和遥测系统
5. 当前无实际注册的内置插件
