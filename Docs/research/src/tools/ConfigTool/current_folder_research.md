# ConfigTool 深度研究文档

## 1. 场景与职责

### 1.1 核心定位
ConfigTool 是 Claude Code CLI 的**配置管理工具**，提供统一的接口用于读取和修改用户配置。它作为 Agent 可调用的工具（Tool），允许 AI 助手在对话过程中动态调整应用设置。

### 1.2 使用场景
- **主题切换**：用户要求更改 UI 主题（dark/light/daltonized 等）
- **模型选择**：切换当前使用的 AI 模型（Sonnet/Opus/Haiku 等）
- **权限模式**：调整默认权限模式（default/plan/acceptEdits/dontAsk/auto）
- **编辑器模式**：切换编辑器键位绑定（normal/vim）
- **功能开关**：启用/禁用语音模式、自动压缩、任务追踪等功能
- **通知配置**：设置首选通知渠道（iTerm2、Kitty、系统通知等）

### 1.3 访问控制
- **读取操作**：自动允许（auto-allow），无需用户确认
- **写入操作**：需要用户确认（ask），显示具体变更内容
- **仅限 Ant 内部**：当前仅在 `USER_TYPE === 'ant'` 时注册到工具列表

---

## 2. 功能点目的

### 2.1 支持的配置项

| 配置项 | 类型 | 存储位置 | 说明 |
|--------|------|----------|------|
| `theme` | string | Global | UI 主题（dark/light/daltonized/ansi） |
| `editorMode` | string | Global | 编辑器键位模式（normal/vim） |
| `verbose` | boolean | Global | 详细调试输出 |
| `preferredNotifChannel` | string | Global | 首选通知渠道 |
| `autoCompactEnabled` | boolean | Global | 上下文满时自动压缩 |
| `autoMemoryEnabled` | boolean | Settings | 启用自动记忆 |
| `autoDreamEnabled` | boolean | Settings | 后台记忆整合 |
| `fileCheckpointingEnabled` | boolean | Global | 文件检查点（代码回退） |
| `showTurnDuration` | boolean | Global | 显示响应耗时 |
| `terminalProgressBarEnabled` | boolean | Global | OSC 9;4 进度指示器 |
| `todoFeatureEnabled` | boolean | Global | 任务追踪功能 |
| `model` | string | Settings | 覆盖默认模型 |
| `alwaysThinkingEnabled` | boolean | Settings | 启用扩展思考 |
| `permissions.defaultMode` | string | Settings | 默认权限模式 |
| `language` | string | Settings | 响应语言偏好 |
| `teammateMode` | string | Global | 队友生成模式 |
| `voiceEnabled` | boolean | Settings | 语音听写（功能开关） |
| `remoteControlAtStartup` | boolean | Global | 启动时启用远程控制 |
| `taskCompleteNotifEnabled` | boolean | Global | 任务完成推送通知 |
| `inputNeededNotifEnabled` | boolean | Global | 需要输入时推送通知 |
| `agentPushNotifEnabled` | boolean | Global | Agent 主动推送通知 |

### 2.2 功能特性

#### 2.2.1 双存储系统
- **Global Config**：存储在 `~/.claude.json`，用户级全局配置
- **Project Settings**：存储在 `.claude/settings.json`，项目级配置

#### 2.2.2 动态 Prompt 生成
根据当前功能开关（GrowthBook）动态生成工具描述，例如：
- VOICE_MODE 开启时才显示 voiceEnabled 配置项
- TRANSCRIPT_CLASSIFIER 开启时才显示 auto 权限模式

#### 2.2.3 实时同步机制
- 修改配置后自动同步到 AppState，UI 立即响应
- 支持设置变更检测（changeDetector），触发配置变更钩子

---

## 3. 具体技术实现

### 3.1 关键流程

#### 3.1.1 GET 操作流程
```
1. 检查 setting 是否受支持（isSupported）
2. 获取配置元数据（source, path, formatOnRead）
3. 根据 source 从对应存储读取值
   - global: getGlobalConfig()
   - settings: getInitialSettings()
4. 如有 formatOnRead，格式化值
5. 返回 { success: true, operation: 'get', setting, value }
```

#### 3.1.2 SET 操作流程
```
1. 检查 setting 是否受支持
2. 特殊处理 remoteControlAtStartup = "default"
3. 类型强制转换（boolean 类型的 string 转 boolean）
4. 检查选项有效性（getOptionsForSetting）
5. 异步验证（validateOnWrite，如模型 API 检查）
6. 语音模式预检（权限、依赖、麦克风）
7. 写入存储
   - global: saveGlobalConfig()
   - settings: updateSettingsForSource()
8. 同步到 AppState（如有 appStateKey）
9. 触发变更通知（voiceEnabled 变更时）
10. 记录分析事件
11. 返回 { success: true, operation: 'set', setting, previousValue, newValue }
```

### 3.2 数据结构

#### 3.2.1 输入 Schema
```typescript
{
  setting: string,  // 配置项键名
  value?: string | boolean | number  // 新值（省略表示读取）
}
```

#### 3.2.2 输出 Schema
```typescript
{
  success: boolean,
  operation?: 'get' | 'set',
  setting?: string,
  value?: unknown,        // GET 时返回
  previousValue?: unknown, // SET 时返回
  newValue?: unknown,      // SET 时返回
  error?: string
}
```

#### 3.2.3 SettingConfig 元数据
```typescript
type SettingConfig = {
  source: 'global' | 'settings'  // 存储位置
  type: 'boolean' | 'string'     // 值类型
  description: string            // 描述
  path?: string[]               // 嵌套路径
  options?: readonly string[]   // 固定选项
  getOptions?: () => string[]   // 动态选项
  appStateKey?: SyncableAppStateKey  // AppState 同步键
  validateOnWrite?: (v: unknown) => Promise<{ valid: boolean; error?: string }>
  formatOnRead?: (v: unknown) => unknown
}
```

### 3.3 协议与命令

#### 3.3.1 工具定义协议
遵循 `ToolDef<InputSchema, Output>` 接口：
- `name`: 'Config'
- `searchHint`: 'get or set Claude Code settings (theme, model)'
- `shouldDefer`: true（需要 ToolSearch 加载）
- `isConcurrencySafe`: true（支持并发）
- `isReadOnly`: 根据 input.value 判断

#### 3.3.2 权限检查协议
```typescript
checkPermissions(input) {
  if (input.value === undefined) {
    return { behavior: 'allow', updatedInput: input }  // 读取自动允许
  }
  return { behavior: 'ask', message: `Set ${setting} to ${value}` }  // 写入需确认
}
```

#### 3.3.3 结果映射协议
```typescript
mapToolResultToToolResultBlockParam(content, toolUseID) {
  if (content.success) {
    if (content.operation === 'get') {
      return { tool_use_id, type: 'tool_result', content: `${setting} = ${value}` }
    }
    return { tool_use_id, type: 'tool_result', content: `Set ${setting} to ${newValue}` }
  }
  return { tool_use_id, type: 'tool_result', content: `Error: ${error}`, is_error: true }
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件

| 文件路径 | 职责 |
|----------|------|
| `src/tools/ConfigTool/ConfigTool.ts` | 主实现，包含工具定义和调用逻辑 |
| `src/tools/ConfigTool/supportedSettings.ts` | 支持的配置项注册表和元数据 |
| `src/tools/ConfigTool/prompt.ts` | Prompt 生成，动态构建工具描述 |
| `src/tools/ConfigTool/UI.tsx` | UI 渲染（工具使用/结果/拒绝消息） |
| `src/tools/ConfigTool/constants.ts` | 工具名称常量 |

### 4.2 依赖文件

| 文件路径 | 职责 |
|----------|------|
| `src/Tool.ts` | Tool 基础类型定义和 buildTool 工厂函数 |
| `src/tools.ts` | 工具注册（仅在 ant 模式下包含 ConfigTool） |
| `src/utils/config.ts` | GlobalConfig 读写（~/.claude.json） |
| `src/utils/settings/settings.ts` | Settings 读写（.claude/settings.json） |
| `src/utils/settings/types.ts` | SettingsJson Schema 定义 |
| `src/utils/settings/changeDetector.ts` | 设置变更检测和通知 |
| `src/utils/configConstants.ts` | 配置常量（EDITOR_MODES, NOTIFICATION_CHANNELS 等） |
| `src/utils/theme.ts` | 主题定义和 ThemeSetting 类型 |
| `src/utils/model/modelOptions.ts` | 模型选项生成 |
| `src/utils/model/validateModel.ts` | 模型验证逻辑 |
| `src/voice/voiceModeEnabled.ts` | 语音模式功能开关检查 |

### 4.3 关键代码片段

#### 4.3.1 工具定义（ConfigTool.ts:67-434）
```typescript
export const ConfigTool = buildTool({
  name: CONFIG_TOOL_NAME,
  searchHint: 'get or set Claude Code settings (theme, model)',
  maxResultSizeChars: 100_000,
  // ... 方法实现
})
```

#### 4.3.2 配置注册表（supportedSettings.ts:29-186）
```typescript
export const SUPPORTED_SETTINGS: Record<string, SettingConfig> = {
  theme: { source: 'global', type: 'string', description: '...', options: THEME_SETTINGS },
  model: { source: 'settings', type: 'string', appStateKey: 'mainLoopModel', validateOnWrite: validateModel },
  // ... 其他配置项
}
```

#### 4.3.3 值读取（ConfigTool.ts:436-453）
```typescript
function getValue(source: 'global' | 'settings', path: string[]): unknown {
  if (source === 'global') {
    const config = getGlobalConfig()
    return config[path[0] as keyof GlobalConfig]
  }
  const settings = getInitialSettings()
  // 嵌套路径遍历
  let current: unknown = settings
  for (const key of path) {
    if (current && typeof current === 'object' && key in current) {
      current = (current as Record<string, unknown>)[key]
    } else {
      return undefined
    }
  }
  return current
}
```

#### 4.3.4 嵌套对象构建（ConfigTool.ts:455-467）
```typescript
function buildNestedObject(path: string[], value: unknown): Record<string, unknown> {
  if (path.length === 0) return {}
  const key = path[0]!
  if (path.length === 1) return { [key]: value }
  return { [key]: buildNestedObject(path.slice(1), value) }
}
```

---

## 5. 依赖与外部交互

### 5.1 内部依赖图

```
ConfigTool
├── supportedSettings.ts
│   ├── configConstants.ts (EDITOR_MODES, NOTIFICATION_CHANNELS, TEAMMATE_MODES)
│   ├── theme.ts (THEME_NAMES, THEME_SETTINGS)
│   ├── model/modelOptions.ts (getModelOptions)
│   └── model/validateModel.ts (validateModel)
├── prompt.ts
│   └── supportedSettings.ts (SUPPORTED_SETTINGS, getOptionsForSetting)
├── UI.tsx
│   ├── components/MessageResponse.js
│   └── ink.js (Text)
├── Tool.ts (buildTool, ToolDef)
├── utils/config.ts (getGlobalConfig, saveGlobalConfig, getRemoteControlAtStartup)
├── utils/settings/settings.ts (getInitialSettings, updateSettingsForSource)
├── utils/settings/changeDetector.ts (settingsChangeDetector.notifyChange)
└── voice/voiceModeEnabled.ts (isVoiceGrowthBookEnabled, isVoiceModeEnabled)
```

### 5.2 外部服务交互

#### 5.2.1 模型验证
当设置 `model` 时，调用 `validateModel()` 进行 API 验证：
- 检查模型是否在允许列表（availableModels）
- 通过 `sideQuery` 发起实际 API 调用验证模型可用性
- 缓存验证结果避免重复调用

#### 5.2.2 语音模式检查
当启用 `voiceEnabled` 时，进行多层级检查：
1. GrowthBook 功能开关（isVoiceGrowthBookEnabled）
2. 认证状态（isAnthropicAuthEnabled）
3. 录音可用性（checkRecordingAvailability）
4. 语音流可用性（isVoiceStreamAvailable）
5. 依赖检查（checkVoiceDependencies）
6. 麦克风权限（requestMicrophonePermission）

#### 5.2.3 分析事件
配置变更时记录事件：
```typescript
logEvent('tengu_config_tool_changed', { setting, value: String(finalValue) })
```

### 5.3 存储交互

| 存储类型 | 文件位置 | 读写函数 |
|----------|----------|----------|
| Global Config | `~/.claude.json` | `getGlobalConfig()`, `saveGlobalConfig()` |
| User Settings | `~/.claude/settings.json` | `updateSettingsForSource('userSettings', ...)` |
| Project Settings | `.claude/settings.json` | `updateSettingsForSource('projectSettings', ...)` |
| Local Settings | `.claude/settings.local.json` | `updateSettingsForSource('localSettings', ...)` |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 功能开关泄漏
- **风险**：VOICE_MODE 关闭时，voiceEnabled 相关字符串可能通过 prompt 泄漏
- **缓解**：prompt.ts 和 ConfigTool.ts 都检查 `isVoiceGrowthBookEnabled()`

#### 6.1.2 配置写入竞争
- **风险**：多进程同时写入 ~/.claude.json 可能导致配置丢失
- **缓解**：`saveGlobalConfig` 使用文件锁（lockfile）和写后验证

#### 6.1.3 模型验证延迟
- **风险**：模型验证需要实际 API 调用，可能阻塞工具调用
- **缓解**：缓存验证结果，支持异步验证错误处理

#### 6.1.4 嵌套路径处理
- **风险**：permissions.defaultMode 等嵌套配置的路径解析可能出错
- **缓解**：使用 `buildNestedObject` 递归构建嵌套对象，使用 `getPath` 统一处理路径

### 6.2 边界情况

#### 6.2.1 特殊值处理
- `"default"` 值：对于 `remoteControlAtStartup`，设置为 `"default"` 会删除配置键，使用平台感知默认值
- `null` 值：模型配置中 `null` 表示使用默认值，formatOnRead 将其显示为 `"default"`

#### 6.2.2 类型强制
- Boolean 类型配置接受字符串 `"true"`/`"false"`，自动转换为布尔值
- 非布尔值会被拒绝并返回错误

#### 6.2.3 选项验证
- 固定选项（options）和动态选项（getOptions）都会验证输入值
- 无效值返回错误，列出可用选项

### 6.3 改进建议

#### 6.3.1 配置迁移支持
- 当前：无自动迁移机制，新增配置项使用默认值
- 建议：添加配置版本号，支持配置结构升级时自动迁移

#### 6.3.2 批量配置更新
- 当前：每次只能更新一个配置项
- 建议：支持批量更新，减少多次工具调用开销

#### 6.3.3 配置回滚
- 当前：仅返回 previousValue，无自动回滚机制
- 建议：添加配置历史记录，支持回滚到之前的状态

#### 6.3.4 配置验证增强
- 当前：依赖 Schema 验证和自定义 validateOnWrite
- 建议：添加配置依赖检查（如 voiceEnabled 需要远程控制）

#### 6.3.5 文档生成
- 当前：Prompt 动态生成描述
- 建议：生成完整的配置文档页面，包含示例和最佳实践

#### 6.3.6 测试覆盖
- 当前：无专门的 ConfigTool 测试文件
- 建议：添加单元测试，覆盖 GET/SET 操作、错误处理、边界情况

### 6.4 架构建议

#### 6.4.1 配置分层优化
当前配置分散在 GlobalConfig 和 SettingsJson 两个大类型中，建议：
- 统一配置命名空间，减少心智负担
- 明确区分用户偏好（preferences）和项目配置（project config）

#### 6.4.2 实时同步改进
当前 AppState 同步是手动配置的（appStateKey），建议：
- 自动推导 AppState 映射关系
- 支持配置变更订阅模式，减少耦合

#### 6.4.3 权限细化
当前只有读取/写入两种权限级别，建议：
- 支持配置项级别的权限控制
- 允许管理员锁定特定配置项
