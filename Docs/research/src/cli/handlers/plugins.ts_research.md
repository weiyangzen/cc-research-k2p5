# 研究文档: src/cli/handlers/plugins.ts

## 场景与职责

`plugins.ts` 是 Claude Code CLI 的**插件与 marketplace 子命令处理器模块**，负责处理所有与插件管理相关的 CLI 命令。该模块从 `main.tsx` 中提取出来，采用**懒加载（lazy loading）**策略，仅在执行 `claude plugin *` 或 `claude plugin marketplace *` 命令时动态导入。

### 核心职责
1. **插件验证** (`plugin validate`) - 验证插件 manifest 和内容文件
2. **插件列表** (`plugin list`) - 显示已安装和可用的插件
3. **插件安装/卸载** (`plugin install/uninstall`) - 管理插件生命周期
4. **插件启用/禁用** (`plugin enable/disable`) - 控制插件激活状态
5. **插件更新** (`plugin update`) - 更新插件到最新版本
6. **Marketplace 管理** (`marketplace add/list/remove/update`) - 管理插件市场源

### 架构定位
```
CLI 命令入口 (main.tsx)
    ↓
Commander 路由
    ↓
plugins.ts 处理器 (懒加载)
    ↓
services/plugins/pluginCliCommands.ts (核心 CLI 包装器)
    ↓
services/plugins/pluginOperations.ts (纯库函数，无 CLI 副作用)
    ↓
utils/plugins/* (底层工具函数)
```

---

## 功能点目的

### 1. 插件验证 (pluginValidateHandler)
**目的**: 为插件开发者提供 CI/CLI 验证工具，在发布前捕获 manifest 和内容的错误。

**验证范围**:
- `plugin.json` manifest 结构验证（Zod schema）
- `marketplace.json` 市场配置验证
- 内容文件验证（skills、agents、commands 的 YAML frontmatter）
- `hooks.json` hooks 配置验证
- 路径遍历安全检查（防止 `..` 攻击）

**关键特性**:
- 自动检测 manifest 类型（文件路径或目录）
- 区分 errors（阻止加载）和 warnings（建议修复）
- 对 `.claude-plugin` 目录内的插件自动验证内容文件

### 2. 插件列表 (pluginListHandler)
**目的**: 提供已安装插件的完整视图，包括加载状态、错误、MCP 服务器信息。

**输出模式**:
- **人类可读**: 格式化表格，带状态图标（✓/✗/⚠）
- **JSON 模式** (`--json`): 结构化数据，供脚本消费
- **可用插件** (`--available`): 从 marketplace 获取可安装插件

**特殊处理**:
- Session-only 插件（`--plugin-dir` 指定的内联插件）
- 加载错误追踪（每个插件的独立错误信息）
- MCP 服务器信息懒加载

### 3. Marketplace 管理
**add**: 添加新的 marketplace 源（GitHub、Git URL、本地目录等）
**list**: 显示配置的 marketplace 及其源类型
**remove**: 移除 marketplace 配置
**update**: 刷新 marketplace 数据（git pull 或重新下载）

**支持的源类型**:
- `github`: GitHub 仓库（如 `owner/repo`）
- `git`: 任意 Git URL
- `url`: HTTP(S) URL 指向 marketplace.json
- `directory`: 本地目录
- `file`: 本地文件

### 4. 插件生命周期管理
**安装** (`pluginInstallHandler`):
- 支持 `user`/`project`/`local` 三种作用域
- 自动解析插件标识符（`name` 或 `name@marketplace`）
- 遥测记录（PII 标记的插件名/市场名）

**卸载** (`pluginUninstallHandler`):
- 支持 `--keep-data` 保留插件数据目录
- 作用域验证

**启用/禁用** (`pluginEnableHandler`/`pluginDisableHandler`):
- 支持 `--all` 批量禁用
- 自动作用域检测（未指定时找最具体的作用域）
- `--cowork` 标志用于协作模式

**更新** (`pluginUpdateHandler`):
- 支持 `user`/`project`/`local`/`managed` 作用域
- 非原地更新（下载新版本，保留旧版本直到重启）

---

## 具体技术实现

### 关键流程

#### 插件验证流程
```typescript
pluginValidateHandler(manifestPath, options)
  ↓
validateManifest(filePath)  // 自动检测类型
  ↓
├─ 如果是目录: 尝试 .claude-plugin/marketplace.json → plugin.json
├─ validatePluginManifest() 或 validateMarketplaceManifest()
│   ├─ 读取文件（处理 ENOENT/EISDIR）
│   ├─ JSON 解析
│   ├─ 路径遍历检查（checkPathTraversal）
│   ├─ Zod schema 验证（.strict() 模式）
│   └─ 额外警告（kebab-case、版本、描述、作者）
↓
如果是 plugin manifest 且在 .claude-plugin 目录:
  validatePluginContents(pluginDir)
    ├─ 扫描 skills/、agents/、commands/ 目录
    ├─ 验证每个 .md 文件的 YAML frontmatter
    └─ 验证 hooks/hooks.json
```

#### 插件列表流程
```typescript
pluginListHandler(options)
  ↓
loadInstalledPluginsV2()  // 获取安装元数据
loadAllPlugins()          // 加载所有插件（启用+禁用）
  ↓
分离 inline 插件（source.endsWith('@inline')）
  ↓
if (options.json):
  构建结构化数据（id, version, scope, enabled, mcpServers, errors）
  if (options.available):
    从 marketplace 加载可用插件
else:
  格式化人类可读输出（带图标和颜色）
```

#### Marketplace 添加流程
```typescript
marketplaceAddHandler(source, options)
  ↓
parseMarketplaceInput(source)  // 解析 owner/repo、URL、路径等
  ↓
验证 scope（user/project/local）
  ↓
处理 --sparse 选项（仅 GitHub/Git 支持）
  ↓
addMarketplaceSource()  // 克隆/下载 marketplace
  ↓
saveMarketplaceToSettings()  // 写入 settings
  ↓
clearAllCaches()  // 清除缓存
```

### 数据结构

#### ValidationResult
```typescript
type ValidationResult = {
  success: boolean
  errors: ValidationError[]    // 阻止加载的错误
  warnings: ValidationWarning[] // 建议修复的警告
  filePath: string
  fileType: 'plugin' | 'marketplace' | 'skill' | 'agent' | 'command' | 'hooks'
}
```

#### 插件列表 JSON 输出结构
```typescript
{
  id: string                    // "plugin@marketplace"
  version: string
  scope: string                 // "user" | "project" | "local" | "managed" | "session"
  enabled: boolean
  installPath: string
  installedAt?: string
  lastUpdated?: string
  projectPath?: string          // project/local scope 时有
  mcpServers?: Record<string, unknown>
  errors?: string[]
}
```

### 协议与命令

#### 作用域系统
- **user**: 全局用户设置（~/.claude/settings.json）
- **project**: 项目级设置（.claude/settings.json，共享给团队）
- **local**: 本地覆盖（.claude/settings.json.local，不共享）
- **managed**: 远程管理设置（企业/组织策略）
- **session**: 仅当前会话（--plugin-dir）

#### 插件标识符格式
```
name@marketplace    // 完整格式（如 "my-plugin@official"）
name                // 简写（在所有 marketplace 中搜索）
```

---

## 关键代码路径与文件引用

### 本文件导出的处理器
| 处理器 | 对应 CLI 命令 | 行号 |
|--------|--------------|------|
| `pluginValidateHandler` | `claude plugin validate` | 101-154 |
| `pluginListHandler` | `claude plugin list` | 157-444 |
| `marketplaceAddHandler` | `claude marketplace add` | 447-524 |
| `marketplaceListHandler` | `claude marketplace list` | 527-592 |
| `marketplaceRemoveHandler` | `claude marketplace remove` | 595-613 |
| `marketplaceUpdateHandler` | `claude marketplace update` | 616-665 |
| `pluginInstallHandler` | `claude plugin install` | 668-701 |
| `pluginUninstallHandler` | `claude plugin uninstall` | 704-737 |
| `pluginEnableHandler` | `claude plugin enable` | 740-779 |
| `pluginDisableHandler` | `claude plugin disable` | 782-843 |
| `pluginUpdateHandler` | `claude plugin update` | 846-878 |

### 核心依赖文件

#### 直接调用的服务层
| 文件 | 用途 |
|------|------|
| `src/services/plugins/pluginCliCommands.ts` | CLI 包装器（installPlugin, uninstallPlugin 等） |
| `src/utils/plugins/validatePlugin.ts` | Manifest 和内容验证 |
| `src/utils/plugins/installedPluginsManager.ts` | 安装元数据管理 |
| `src/utils/plugins/marketplaceManager.ts` | Marketplace 配置管理 |
| `src/utils/plugins/pluginLoader.ts` | 插件加载 |
| `src/utils/plugins/marketplaceHelpers.ts` | Marketplace 辅助函数 |
| `src/utils/plugins/pluginIdentifier.ts` | 插件标识符解析 |
| `src/utils/plugins/mcpPluginIntegration.ts` | MCP 服务器加载 |

#### 工具函数
| 文件 | 用途 |
|------|------|
| `src/cli/exit.ts` | CLI 退出辅助（cliOk, cliError） |
| `src/utils/errors.ts` | 错误处理 |
| `src/utils/log.ts` | 日志记录 |
| `src/utils/plugins/cacheUtils.ts` | 缓存管理 |

### 调用方
- `src/main.tsx`: 通过 Commander 路由注册所有处理器

---

## 依赖与外部交互

### 外部系统交互

#### 文件系统
- `~/.claude/plugins/installed_plugins.json` - 插件安装元数据（V2 格式）
- `~/.claude/plugins/known_marketplaces.json` - Marketplace 配置
- `~/.claude/plugins/marketplaces/` - Marketplace 缓存目录
- `.claude/settings.json` - 项目级插件启用状态
- `~/.claude/settings.json` - 用户级插件启用状态

#### Git 操作（通过 marketplaceManager.ts）
- `git clone` - 克隆 GitHub/Git 源的 marketplace
- `git pull` - 更新 marketplace
- `git sparse-checkout` - 稀疏克隆（--sparse 选项）

#### 网络请求
- HTTP(S) 下载 marketplace.json（URL 源）
- GitHub API（隐式通过 git 操作）

### 内部模块依赖图
```
plugins.ts
├── services/plugins/pluginCliCommands.ts
│   └── services/plugins/pluginOperations.ts
│       ├── utils/plugins/installedPluginsManager.ts
│       ├── utils/plugins/marketplaceManager.ts
│       └── utils/plugins/pluginInstallationHelpers.ts
├── utils/plugins/validatePlugin.ts
│   └── utils/plugins/schemas.ts (Zod schemas)
├── utils/plugins/installedPluginsManager.ts
├── utils/plugins/marketplaceManager.ts
├── utils/plugins/marketplaceHelpers.ts
├── utils/plugins/pluginIdentifier.ts
├── utils/plugins/pluginLoader.ts
├── utils/plugins/mcpPluginIntegration.ts
├── utils/plugins/cacheUtils.ts
├── services/analytics/index.ts (遥测)
├── cli/exit.ts
└── bootstrap/state.ts (cowork 模式)
```

---

## 风险、边界与改进建议

### 已知风险

#### 1. 路径遍历安全
- **风险**: 恶意插件 manifest 可能包含 `..` 路径组件
- **缓解**: `validatePlugin.ts` 中的 `checkPathTraversal()` 在 schema 验证前检查所有路径字段
- **边界**: 仅验证 manifest 中显式声明的路径，动态生成路径需调用方自行检查

#### 2. 作用域混淆
- **风险**: `project` 作用域设置共享给团队，`local` 作用域仅本地生效，用户可能混淆
- **缓解**: 错误消息明确提示作用域不匹配（如 "installed at user scope, not project"）
- **边界**: 卸载时若插件在 project scope 启用，提示用户使用 `--scope local` 禁用

#### 3. 缓存一致性
- **风险**: 多进程/多会话同时修改插件状态可能导致数据竞争
- **缓解**: V2 格式的 installed_plugins.json 使用原子写操作；session 状态与磁盘状态分离
- **边界**: 后台更新插件时，运行中的会话继续使用旧版本直到重启

#### 4. 遥测隐私
- **风险**: 插件名/市场名可能包含敏感信息
- **缓解**: 使用 `_PROTO_*` 前缀标记 PII，路由到受限访问的 BigQuery 列
- **代码**: `logEvent('tengu_plugin_install_command', { _PROTO_plugin_name: name, ... })`

### 边界条件

#### 1. Session-only 插件
- `--plugin-dir` 指定的插件不在 installed_plugins.json 中追踪
- 显示为 `scope: 'session'`，重启后消失
- 加载错误追踪使用特殊 source 格式（`inline[N]` 或 `name@inline`）

#### 2. 已下架插件（Delisted）
- Marketplace 中不再存在的插件仍可能在 installed_plugins.json 中有记录
- `plugin list` 仍显示，但标记为不可用
- `detectAndUninstallDelistedPlugins()`（在 useManagePlugins 中）自动卸载

#### 3. 多作用域安装
- 同一插件可在多个作用域安装（如 user + project）
- 启用状态按作用域优先级合并：local > project > user
- 卸载仅影响指定作用域，其他作用域的安装保留

### 改进建议

#### 1. 验证性能优化
- **现状**: `validatePluginContents()` 顺序读取所有内容文件
- **建议**: 并行读取（`Promise.all`）加速验证
- **影响**: 大型插件（100+ skills）验证时间从秒级降至毫秒级

#### 2. 错误上下文增强
- **现状**: 某些错误仅显示简单消息
- **建议**: 添加结构化错误代码（如 `PLUGIN_E_RESOLUTION_FAILED`），便于脚本处理
- **实现**: 在 `ValidationResult` 中添加 `code` 字段

#### 3. 增量更新支持
- **现状**: `marketplace update` 总是全量 pull/clone
- **建议**: 对 Git 源支持 `--depth 1` 的增量 fetch（已部分实现）
- **扩展**: 对 URL 源支持 ETag/If-None-Match 条件请求

#### 4. 插件依赖验证
- **现状**: 验证仅检查单个插件的结构
- **建议**: 添加跨插件依赖检查（如插件 A 依赖插件 B 的 command）
- **实现**: 在 `validatePluginContents()` 后加载所有已安装插件进行交叉验证

#### 5. 测试覆盖率
- **现状**: 处理器逻辑与 CLI 输出紧密耦合，单元测试困难
- **建议**: 将格式化逻辑提取为纯函数（输入数据结构 → 输出字符串），便于测试
- **优先级**: `pluginListHandler` 的人类可读输出格式最需要测试

### 监控与可观测性

#### 关键指标
- `tengu_plugin_*_command` - 命令调用频率
- `tengu_plugin_command_failed` - 失败率监控
- `tengu_marketplace_added/removed/updated` - Marketplace 变更

#### 调试日志
- 设置 `CLAUDE_CODE_DEBUG=1` 查看详细日志
- 关键日志标签: `loadInstalledPluginsV2`, `addMarketplaceSource`, `validateManifest`
