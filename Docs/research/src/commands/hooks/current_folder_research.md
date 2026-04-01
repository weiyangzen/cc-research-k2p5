# src/commands/hooks 深度研究文档

## 1. 场景与职责

### 1.1 定位
`src/commands/hooks` 是 Claude Code CLI 的 **Hook 配置浏览器命令** 实现，提供交互式 UI 用于查看（只读）用户配置的各种生命周期钩子（Hooks）。该命令通过 `/hooks` 斜杠命令触发。

### 1.2 核心职责
- **Hook 配置可视化**：以层级菜单形式展示所有配置的钩子（按事件类型 → Matcher → 具体 Hook 组织）
- **多源聚合展示**：整合来自用户设置、项目设置、本地设置、插件、会话 Hook 等多个来源的配置
- **策略合规显示**：根据企业策略（managed settings）动态显示/限制 Hook 信息
- **只读浏览**：提供 Hook 详情查看，但编辑需通过修改 settings.json 或使用自然语言请求 Claude 协助

### 1.3 使用场景
1. 用户输入 `/hooks` 命令查看当前所有配置的 Hook
2. 企业管理员通过 `allowManagedHooksOnly` 策略限制用户只能查看托管 Hook
3. 开发者调试 Hook 执行问题，需要确认 Hook 配置来源和内容
4. 插件开发者验证插件 Hook 是否正确注册

---

## 2. 功能点目的

### 2.1 命令入口 (`index.ts`)
| 属性 | 值 | 说明 |
|------|-----|------|
| `type` | `local-jsx` | 本地 JSX 交互式命令 |
| `name` | `hooks` | 命令名称 |
| `description` | `View hook configurations for tool events` | 命令描述 |
| `immediate` | `true` | 立即执行，不进入队列 |
| `load` | 动态导入 `hooks.js` | 懒加载实现 |

### 2.2 主控制器 (`hooks.tsx`)
- **分析事件**：`tengu_hooks_command`（通过 `logEvent` 上报）
- **核心逻辑**：
  1. 获取应用状态中的工具权限上下文
  2. 收集所有可用工具名称（内置工具 + MCP 工具）
  3. 渲染 `HooksConfigMenu` 组件，传递工具名称列表和退出回调

### 2.3 菜单组件层级
```
HooksConfigMenu (主容器)
├── SelectEventMode (选择事件类型)
│   └── 显示所有 HookEvent 及其配置数量
├── SelectMatcherMode (选择 Matcher)
│   └── 显示特定事件下的所有 Matcher
├── SelectHookMode (选择具体 Hook)
│   └── 显示特定 Matcher 下的所有 Hook 配置
└── ViewHookMode (查看 Hook 详情)
    └── 显示单个 Hook 的完整配置信息
```

### 2.4 支持的事件类型 (HookEvent)
共 27 种事件类型（定义于 `src/entrypoints/sdk/coreTypes.ts`）：

| 类别 | 事件名称 | 触发时机 |
|------|----------|----------|
| 工具执行 | `PreToolUse` | 工具执行前 |
| 工具执行 | `PostToolUse` | 工具执行后 |
| 工具执行 | `PostToolUseFailure` | 工具执行失败 |
| 工具执行 | `PermissionDenied` | 自动模式拒绝工具调用 |
| 工具执行 | `PermissionRequest` | 权限对话框显示 |
| 会话生命周期 | `SessionStart` | 会话开始 |
| 会话生命周期 | `SessionEnd` | 会话结束 |
| 会话生命周期 | `Stop` | Claude 结束响应前 |
| 会话生命周期 | `StopFailure` | 因 API 错误结束回合 |
| 子代理 | `SubagentStart` | 子代理启动 |
| 子代理 | `SubagentStop` | 子代理结束 |
| 压缩 | `PreCompact` | 对话压缩前 |
| 压缩 | `PostCompact` | 对话压缩后 |
| 通知 | `Notification` | 发送通知时 |
| 用户输入 | `UserPromptSubmit` | 用户提交提示 |
| 任务 | `TaskCreated` | 任务创建 |
| 任务 | `TaskCompleted` | 任务完成 |
| 队友 | `TeammateIdle` | 队友即将空闲 |
| MCP | `Elicitation` | MCP 请求用户输入 |
| MCP | `ElicitationResult` | 用户响应 MCP 请求 |
| 配置 | `ConfigChange` | 配置文件变更 |
| 工作区 | `WorktreeCreate` | 创建工作树 |
| 工作区 | `WorktreeRemove` | 移除工作树 |
| 文件监控 | `CwdChanged` | 工作目录变更 |
| 文件监控 | `FileChanged` | 监控文件变更 |
| 指令加载 | `InstructionsLoaded` | 指令文件加载 |
| 设置 | `Setup` | 仓库设置/维护 |

---

## 3. 具体技术实现

### 3.1 数据模型

#### 3.1.1 Hook 配置结构
```typescript
// src/schemas/hooks.ts
interface HookCommand {
  type: 'command' | 'prompt' | 'agent' | 'http'
  // command: shell 命令
  // prompt: LLM 提示词
  // agent: 代理验证器
  // http: HTTP 端点
}

interface HookMatcher {
  matcher?: string      // 匹配模式（如工具名、通知类型等）
  hooks: HookCommand[]  // 该匹配器下的钩子列表
}

type HooksSettings = Partial<Record<HookEvent, HookMatcher[]>>
```

#### 3.1.2 单个 Hook 配置 (`IndividualHookConfig`)
```typescript
// src/utils/hooks/hooksSettings.ts
interface IndividualHookConfig {
  event: HookEvent           // 所属事件
  config: HookCommand        // 具体配置
  matcher?: string           // 匹配器值
  source: HookSource         // 来源类型
  pluginName?: string        // 插件名称（如果是插件 Hook）
}

type HookSource = 
  | 'userSettings'      // ~/.claude/settings.json
  | 'projectSettings'   // .claude/settings.json
  | 'localSettings'     // .claude/settings.local.json
  | 'policySettings'    // managed-settings.json
  | 'pluginHook'        // 插件 Hook
  | 'sessionHook'       // 会话级 Hook（内存中）
  | 'builtinHook'       // 内置 Hook（内部注册）
```

### 3.2 状态管理模式

#### 3.2.1 ModeState 状态机
```typescript
type ModeState = 
  | { mode: 'select-event' }
  | { mode: 'select-matcher'; event: HookEvent }
  | { mode: 'select-hook'; event: HookEvent; matcher: string }
  | { mode: 'view-hook'; event: HookEvent; hook: IndividualHookConfig }
```

状态转换流程：
```
select-event → select-matcher → select-hook → view-hook
     ↑              ↑              ↑
     └──────────────┴──────────────┘ (Esc 返回上一级)
```

#### 3.2.2 键盘绑定
| 模式 | 按键 | 动作 |
|------|------|------|
| select-event | `Esc` | 退出菜单 |
| select-matcher | `Esc` | 返回 select-event |
| select-hook | `Esc` | 返回 select-matcher（如果支持）或 select-event |
| view-hook | `Esc` | 返回 select-hook |

### 3.3 数据流

#### 3.3.1 Hook 数据聚合流程
```
┌─────────────────────────────────────────────────────────────┐
│ HooksConfigMenu                                             │
├─────────────────────────────────────────────────────────────┤
│ 1. 获取 toolNames (内置工具 + MCP 工具)                      │
│ 2. 调用 groupHooksByEventAndMatcher(appState, toolNames)    │
│ 3. 获取 hooksByEventAndMatcher (按事件和匹配器分组)          │
│ 4. 计算 sortedMatchersForSelectedEvent                      │
│ 5. 计算 hooksForSelectedMatcher                             │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│ groupHooksByEventAndMatcher (hooksConfigManager.ts)         │
├─────────────────────────────────────────────────────────────┤
│ 1. 初始化空的分组结构（所有 HookEvent 作为键）               │
│ 2. 调用 getAllHooks(appState) 获取所有来源的 Hook           │
│ 3. 遍历每个 Hook，按 event 和 matcher 分组                   │
│ 4. 获取 getRegisteredHooks() 注册的内置/插件 Hook           │
│ 5. 合并到分组结构中                                          │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│ getAllHooks (hooksSettings.ts)                              │
├─────────────────────────────────────────────────────────────┤
│ 1. 检查 allowManagedHooksOnly 策略                          │
│ 2. 如未限制，遍历 user/project/local 设置源                  │
│ 3. 去重（相同文件路径只处理一次）                            │
│ 4. 提取每个源的 hooks 配置                                   │
│ 5. 获取 sessionHooks（内存中的会话级 Hook）                  │
│ 6. 返回合并的 IndividualHookConfig 数组                      │
└─────────────────────────────────────────────────────────────┘
```

### 3.4 策略与安全

#### 3.4.1 企业策略控制
```typescript
// 策略检查逻辑（hooksConfigSnapshot.ts）
function getHooksFromAllowedSources(): HooksSettings {
  const policySettings = getSettingsForSource('policySettings')
  
  // 1. 托管设置禁用所有 Hook → 返回空
  if (policySettings?.disableAllHooks === true) {
    return {}
  }
  
  // 2. 仅允许托管 Hook → 只返回托管设置的 Hook
  if (policySettings?.allowManagedHooksOnly === true) {
    return policySettings.hooks ?? {}
  }
  
  // 3. 严格插件定制策略 → 只返回托管设置的 Hook
  if (isRestrictedToPluginOnly('hooks')) {
    return policySettings?.hooks ?? {}
  }
  
  // 4. 用户设置禁用所有 Hook → 只返回托管 Hook
  if (mergedSettings.disableAllHooks === true) {
    return policySettings?.hooks ?? {}
  }
  
  // 5. 默认情况 → 合并所有来源的 Hook
  return mergedSettings.hooks ?? {}
}
```

#### 3.4.2 UI 策略提示
- `disabledByPolicy`: 当 `policySettings.disableAllHooks === true` 时显示
- `restrictedByPolicy`: 当 `policySettings.allowManagedHooksOnly === true` 时显示

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件结构
```
src/commands/hooks/
├── index.ts              # 命令定义和懒加载入口
└── hooks.tsx             # 命令实现，渲染 HooksConfigMenu

src/components/hooks/
├── HooksConfigMenu.tsx   # 主菜单容器，管理状态机
├── SelectEventMode.tsx   # 事件选择视图
├── SelectMatcherMode.tsx # Matcher 选择视图
├── SelectHookMode.tsx    # Hook 选择视图
├── ViewHookMode.tsx      # Hook 详情视图
└── PromptDialog.tsx      # Prompt 类型 Hook 的对话框

src/utils/hooks/
├── hooksConfigManager.ts    # Hook 配置管理（分组、排序、元数据）
├── hooksSettings.ts         # Hook 设置工具（获取、比较、显示）
├── hooksConfigSnapshot.ts   # Hook 配置快照（策略过滤）
├── sessionHooks.ts          # 会话级 Hook 管理
└── hookEvents.ts            # Hook 执行事件系统

src/schemas/hooks.ts         # Hook Zod Schema 定义
src/types/hooks.ts           # Hook TypeScript 类型定义
src/utils/hooks.ts           # Hook 执行引擎（核心实现）
```

### 4.2 关键函数路径

#### 4.2.1 命令执行路径
```
用户输入 /hooks
    ↓
commands.ts 路由到 hooks 命令
    ↓
index.ts 懒加载 hooks.js
    ↓
hooks.tsx:call()
    ├── logEvent('tengu_hooks_command')  // 分析上报
    ├── getAppState() 获取应用状态
    ├── getTools() 获取工具列表
    └── 渲染 <HooksConfigMenu />
```

#### 4.2.2 数据聚合路径
```
HooksConfigMenu 渲染
    ↓
groupHooksByEventAndMatcher(appState, toolNames)
    ├── getAllHooks(appState)  // 获取所有 Hook
    │   ├── 遍历 ['userSettings', 'projectSettings', 'localSettings']
    │   ├── getSettingsForSource(source)  // 获取每个源的设置
    │   └── getSessionHooks(appState, sessionId)  // 获取会话 Hook
    │
    └── getRegisteredHooks()  // 获取注册的内置/插件 Hook
        └── bootstrap/state.ts 中的注册表
```

#### 4.2.3 事件元数据获取
```
getHookEventMetadata(toolNames)  // memoized 函数
    ├── PreToolUse/PostToolUse/PostToolUseFailure/PermissionDenied
    │   └── matcherMetadata: { fieldToMatch: 'tool_name', values: toolNames }
    ├── Notification
    │   └── matcherMetadata: { fieldToMatch: 'notification_type', values: [...] }
    ├── SessionStart
    │   └── matcherMetadata: { fieldToMatch: 'source', values: ['startup', 'resume', ...] }
    └── ... (其他事件)
```

### 4.3 缓存机制
- **`getHookEventMetadata`**: 使用 `lodash-es/memoize` 缓存，键为排序后的 toolNames 字符串
- **settings cache**: 通过 `resetSettingsCache()` 在配置更新时失效

---

## 5. 依赖与外部交互

### 5.1 直接依赖

| 依赖模块 | 用途 |
|----------|------|
| `react` | UI 组件框架 |
| `src/components/design-system/Dialog` | 对话框组件 |
| `src/components/CustomSelect/select` | 选择列表组件 |
| `src/ink.js` | 终端渲染库（Box, Text, Link） |
| `src/keybindings/useKeybinding` | 键盘绑定处理 |
| `src/state/AppState` | 应用状态管理 |
| `src/hooks/useSettingsChange` | 设置变更监听 |

### 5.2 服务依赖

| 服务 | 用途 |
|------|------|
| `src/services/analytics/index.ts` | 分析事件上报 (`logEvent`) |
| `src/tools.ts` | 获取可用工具列表 (`getTools`) |
| `src/utils/settings/settings.ts` | 设置文件读写 |
| `src/utils/hooks/hooksConfigManager.ts` | Hook 配置聚合逻辑 |
| `src/bootstrap/state.ts` | 获取 sessionId、注册表等 |

### 5.3 配置依赖

| 配置项 | 文件/来源 | 用途 |
|--------|-----------|------|
| `hooks` | ~/.claude/settings.json | 用户级 Hook 配置 |
| `hooks` | .claude/settings.json | 项目级 Hook 配置 |
| `hooks` | .claude/settings.local.json | 本地 Hook 配置 |
| `hooks` | managed-settings.json | 企业托管 Hook 配置 |
| `disableAllHooks` | 上述文件 | 禁用所有 Hook |
| `allowManagedHooksOnly` | managed-settings.json | 仅允许托管 Hook |

### 5.4 跨模块交互图
```
┌─────────────────────────────────────────────────────────────────────┐
│                        src/commands/hooks                           │
├─────────────────────────────────────────────────────────────────────┤
│  hooks.tsx                                                          │
│    ├──► src/components/hooks/HooksConfigMenu.tsx                    │
│    ├──► src/services/analytics (logEvent)                           │
│    └──► src/tools.ts (getTools)                                     │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    src/components/hooks                             │
├─────────────────────────────────────────────────────────────────────┤
│  HooksConfigMenu.tsx                                                │
│    ├──► src/utils/hooks/hooksConfigManager.ts                       │
│    │      ├──► src/utils/hooks/hooksSettings.ts (getAllHooks)       │
│    │      └──► src/bootstrap/state.ts (getRegisteredHooks)          │
│    ├──► src/utils/settings/settings.ts                              │
│    ├──► src/hooks/useSettingsChange.ts                              │
│    └──► src/state/AppState.ts                                       │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    src/utils/hooks                                  │
├─────────────────────────────────────────────────────────────────────┤
│  hooksSettings.ts                                                   │
│    ├──► src/utils/settings/settings.ts (getSettingsForSource)       │
│    ├──► src/utils/settings/constants.ts (SOURCES)                   │
│    └──► src/bootstrap/state.ts (getSessionId)                       │
│                                                                     │
│  hooksConfigSnapshot.ts                                             │
│    ├──► src/utils/settings/pluginOnlyPolicy.ts                      │
│    └──► src/utils/settings/settingsCache.ts                         │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 策略绕过风险
- **风险**: `allowManagedHooksOnly` 策略仅在 UI 层过滤显示，实际 Hook 执行在 `hooks.ts` 中有独立的策略检查
- **缓解**: 实际执行时的检查在 `hooksConfigSnapshot.ts` 的 `getHooksFromAllowedSources()` 中实现

#### 6.1.2 文件路径去重问题
- **代码**: `getAllHooks` 中使用 `resolve(filePath)` 去重
- **风险**: 如果同一文件通过不同路径引用（如符号链接），可能无法正确去重

#### 6.1.3 MCP 工具名动态变化
- **风险**: `toolNames` 包含 MCP 工具，这些工具可能在会话期间动态变化
- **影响**: `getHookEventMetadata` 的缓存可能基于过时的工具列表

### 6.2 边界情况

#### 6.2.1 空状态处理
| 场景 | 处理方式 |
|------|----------|
| 无 Hook 配置 | SelectEventMode 显示 "0 hooks configured" |
| 事件下无 Matcher | SelectMatcherMode 显示 "No hooks configured" |
| Matcher 下无 Hook | SelectHookMode 显示 "No hooks configured" |
| Hook 被策略禁用 | 显示禁用提示，告知用户如何启用 |

#### 6.2.2 并发与性能
- **大数据量**: 如果 Hook 配置极多（>1000），分组和排序操作可能阻塞主线程
- **React Compiler**: 组件使用 React Compiler 自动优化，但复杂的选择逻辑仍可能重渲染

#### 6.2.3 插件 Hook 显示
- **限制**: 插件 Hook 仅显示插件名称，不显示具体文件路径（有 TODO 注释）
- **代码**: `hookSourceDescriptionDisplayString` 中硬编码为 `~/.claude/plugins/*/hooks/hooks.json`

### 6.3 改进建议

#### 6.3.1 功能增强
1. **Hook 搜索/过滤**: 当前只能层级浏览，建议添加搜索功能
2. **Hook 启用/禁用**: 提供开关快速启用/禁用单个 Hook（不删除配置）
3. **Hook 执行历史**: 显示最近执行的 Hook 及其结果
4. **Hook 性能统计**: 显示 Hook 执行时间、成功率等

#### 6.3.2 代码优化
1. **虚拟列表**: 如果 Hook 数量很大，使用虚拟列表优化渲染性能
2. **增量更新**: 当前每次打开菜单都重新计算分组，可考虑缓存
3. **错误边界**: 添加 Error Boundary 防止配置解析错误导致整个菜单崩溃

#### 6.3.3 安全增强
1. **Hook 签名验证**: 对托管设置的 Hook 进行签名验证
2. **Hook 沙箱**: 敏感 Hook 在受限环境中执行
3. **审计日志**: 记录 Hook 配置的查看和修改操作

#### 6.3.4 可访问性
1. **键盘导航优化**: 当前仅支持 Esc 返回，建议添加更多快捷键
2. **屏幕阅读器**: 增强 ARIA 标签支持
3. **高对比度模式**: 适配终端高对比度主题

### 6.4 测试建议

当前未发现针对 `/hooks` 命令的专门测试文件。建议添加：

1. **单元测试**: 测试 `groupHooksByEventAndMatcher`、`getAllHooks` 等纯函数
2. **集成测试**: 测试命令从入口到渲染的完整流程
3. **策略测试**: 测试各种策略组合下的显示行为
4. **性能测试**: 测试大量 Hook 配置下的响应时间

---

## 附录：关键类型定义速查

### HookEvent (27 种)
```typescript
'PreToolUse' | 'PostToolUse' | 'PostToolUseFailure' | 'PermissionDenied' |
'Notification' | 'UserPromptSubmit' | 'SessionStart' | 'SessionEnd' |
'Stop' | 'StopFailure' | 'SubagentStart' | 'SubagentStop' |
'PreCompact' | 'PostCompact' | 'PermissionRequest' | 'Setup' |
'TeammateIdle' | 'TaskCreated' | 'TaskCompleted' | 'Elicitation' |
'ElicitationResult' | 'ConfigChange' | 'WorktreeCreate' | 'WorktreeRemove' |
'InstructionsLoaded' | 'CwdChanged' | 'FileChanged'
```

### HookSource (7 种)
```typescript
'userSettings' | 'projectSettings' | 'localSettings' | 'policySettings' |
'pluginHook' | 'sessionHook' | 'builtinHook'
```

### HookCommand Type (4 种)
```typescript
{ type: 'command', command: string, shell?: 'bash' | 'powershell', ... }
{ type: 'prompt', prompt: string, model?: string, ... }
{ type: 'agent', prompt: string, model?: string, ... }
{ type: 'http', url: string, headers?: Record<string, string>, ... }
```

---

*文档生成时间: 2026-03-31*
*研究范围: src/commands/hooks 及其直接依赖*
