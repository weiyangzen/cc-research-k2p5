# brief.ts 研究文档

## 场景与职责

`/brief` 命令是 Claude Code 的 **Brief 模式切换工具**，用于开启或关闭 "brief-only" 模式。在 Brief 模式下，Claude 必须通过 `SendUserMessage` 工具向用户发送消息，而不是在普通文本中回复。

该命令主要服务于：
- 需要更简洁交互模式的用户
- Kairos（助手模式）用户，该模式依赖 Brief 工具进行通信
- 希望控制输出格式的用户

## 功能点目的

### 1. 切换 Brief 模式状态
- 切换 `isBriefOnly` 应用状态
- 控制 `SendUserMessage` 工具的可用性
- 更新 `userMsgOptIn` 状态以激活工具

### 2. 权限检查
- 检查用户是否有权使用 Brief 功能（通过 `isBriefEntitled()`）
- 关闭 Brief 模式总是允许的（避免用户被卡在无法关闭的状态）

### 3. 系统提示注入
- 切换时向模型注入系统提醒
- 告知模型 Brief 模式的状态变化和使用要求

### 4. 分析追踪
- 记录 `tengu_brief_mode_toggled` 事件
- 追踪切换来源（slash_command）和结果

## 具体技术实现

### 关键流程

```
用户输入 /brief
    ↓
检查 Brief 配置（enable_slash_command）
    ↓
获取当前 Brief 状态（context.getAppState().isBriefOnly）
    ↓
计算新状态（toggle）
    ↓
如果是开启模式 → 检查权限（isBriefEntitled()）
    ↓
更新 userMsgOptIn 状态（setUserMsgOptIn()）
    ↓
更新 AppState（isBriefOnly）
    ↓
记录分析事件
    ↓
构建系统提醒消息（metaMessages）
    ↓
调用 onDone 完成命令
```

### 数据结构

**BriefConfig 类型**：
```typescript
const briefConfigSchema = lazySchema(() =>
  z.object({
    enable_slash_command: z.boolean(),
  }),
)
type BriefConfig = z.infer<ReturnType<typeof briefConfigSchema>>

const DEFAULT_BRIEF_CONFIG: BriefConfig = {
  enable_slash_command: false,
}
```

**命令类型定义**（来自 `types/command.ts`）：
```typescript
type LocalJSXCommand = {
  type: 'local-jsx'
  load: () => Promise<LocalJSXCommandModule>
}

type LocalJSXCommandCall = (
  onDone: LocalJSXCommandOnDone,
  context: ToolUseContext & LocalJSXCommandContext,
  args: string,
) => Promise<React.ReactNode>
```

### 配置获取逻辑

```typescript
function getBriefConfig(): BriefConfig {
  const raw = getFeatureValue_CACHED_MAY_BE_STALE<unknown>(
    'tengu_kairos_brief_config',
    DEFAULT_BRIEF_CONFIG,
  )
  const parsed = briefConfigSchema().safeParse(raw)
  return parsed.success ? parsed.data : DEFAULT_BRIEF_CONFIG
}
```

### 启用检查

```typescript
isEnabled: () => {
  if (feature('KAIROS') || feature('KAIROS_BRIEF')) {
    return getBriefConfig().enable_slash_command
  }
  return false
}
```

### 关键依赖函数

| 函数 | 来源 | 用途 |
|------|------|------|
| `getKairosActive()` | `bootstrap/state.ts` | 检查 Kairos 模式是否激活 |
| `setUserMsgOptIn()` | `bootstrap/state.ts` | 设置用户消息选择加入状态 |
| `getFeatureValue_CACHED_MAY_BE_STALE()` | `services/analytics/growthbook.ts` | 获取功能开关配置 |
| `isBriefEntitled()` | `tools/BriefTool/BriefTool.ts` | 检查 Brief 功能权限 |
| `logEvent()` | `services/analytics/index.ts` | 记录分析事件 |
| `BRIEF_TOOL_NAME` | `tools/BriefTool/prompt.ts` | Brief 工具名称常量 |

## 关键代码路径与文件引用

### 核心文件
- `src/commands/brief.ts` - 命令实现
- `src/tools/BriefTool/BriefTool.ts` - Brief 工具定义和权限检查
- `src/tools/BriefTool/prompt.ts` - Brief 工具提示和常量
- `src/bootstrap/state.ts` - 全局状态管理
- `src/services/analytics/growthbook.ts` - GrowthBook 功能开关

### 命令注册
在 `src/commands.ts` 中条件导入：
```typescript
const briefCommand =
  feature('KAIROS') || feature('KAIROS_BRIEF')
    ? require('./commands/brief.js').default
    : null
// ...
const COMMANDS = memoize((): Command[] => [
  // ...
  ...(briefCommand ? [briefCommand] : []),
  // ...
])
```

### Brief 工具激活流程

1. **权限检查**（`BriefTool.ts`）：
```typescript
export function isBriefEntitled(): boolean {
  return feature('KAIROS') || feature('KAIROS_BRIEF')
    ? getKairosActive() ||
        isEnvTruthy(process.env.CLAUDE_CODE_BRIEF) ||
        getFeatureValue_CACHED_WITH_REFRESH('tengu_kairos_brief', false, KAIROS_BRIEF_REFRESH_MS)
    : false
}

export function isBriefEnabled(): boolean {
  return feature('KAIROS') || feature('KAIROS_BRIEF')
    ? (getKairosActive() || getUserMsgOptIn()) && isBriefEntitled()
    : false
}
```

2. **工具启用**（`BriefTool.ts`）：
```typescript
export const BriefTool = buildTool({
  name: BRIEF_TOOL_NAME,  // 'SendUserMessage'
  // ...
  isEnabled() {
    return isBriefEnabled()
  },
  // ...
})
```

## 依赖与外部交互

### 外部依赖

1. **GrowthBook 功能开关**
   - `tengu_kairos_brief_config` - 控制 slash 命令是否启用
   - `tengu_kairos_brief` - 控制 Brief 功能权限（5分钟 TTL）
   - `KAIROS` / `KAIROS_BRIEF` 构建时特性

2. **Brief 工具系统**
   - 工具可用性由 `isBriefEnabled()` 控制
   - 工具列表变化会触发提示缓存失效

3. **分析系统**
   - 记录 `tengu_brief_mode_toggled` 事件
   - 包含 `enabled`, `gated`, `source` 字段

### 状态交互

```typescript
// 读取当前状态
const current = context.getAppState().isBriefOnly

// 更新 opt-in 状态（影响工具可用性）
setUserMsgOptIn(newState)

// 更新应用状态
context.setAppState(prev => {
  if (prev.isBriefOnly === newState) return prev
  return { ...prev, isBriefOnly: newState }
})
```

### 系统提醒注入

```typescript
const metaMessages = getKairosActive()
  ? undefined
  : [
      `<system-reminder>\n${
        newState
          ? `Brief mode is now enabled. Use the ${BRIEF_TOOL_NAME} tool for all user-facing output...`
          : `Brief mode is now disabled. The ${BRIEF_TOOL_NAME} tool is no longer available...`
      }\n</system-reminder>`,
    ]
```

## 风险、边界与改进建议

### 已知风险

1. **提示缓存失效**
   - 切换 Brief 模式会改变工具列表，导致提示缓存失效
   - 这是有意的设计，但可能影响性能

2. **模型惯性问题**
   - 切换后模型可能仍按旧模式输出
   - 通过系统提醒缓解，但仍可能出现问题

3. **权限检查竞态**
   - `tengu_kairos_brief` 有 5 分钟 TTL
   - 用户可能在权限被撤销后仍能短暂使用

### 边界情况

| 场景 | 处理行为 |
|------|----------|
| Kairos 模式激活 | 跳过系统提醒（工具始终在列表中） |
| 无权开启 Brief | 返回错误，记录 gated 事件 |
| 关闭 Brief | 总是允许，无论权限 |
| 重复切换 | 使用 immer 风格比较，避免不必要更新 |
| 配置解析失败 | 回退到 DEFAULT_BRIEF_CONFIG |

### 改进建议

1. **平滑过渡**
   - 当前切换是瞬时的，可考虑添加过渡状态
   - 提示用户切换已生效，指导下一步操作

2. **更好的模型引导**
   - 系统提醒可能不够强，可考虑添加更明确的指令
   - 在切换后的第一轮对话中增加引导

3. **持久化用户偏好**
   - 当前状态是临时的，会话结束即失效
   - 可考虑保存到用户设置中

4. **可视化指示器**
   - 在 UI 中显示当前 Brief 模式状态
   - 帮助用户了解当前交互模式

5. **批量切换 API**
   - 当前仅支持 toggle，可考虑添加显式的 on/off 参数
   - 便于脚本化和自动化场景

### 测试要点

- 功能开关开启/关闭时的命令可见性
- 权限检查（entitled vs not entitled）
- Kairos 模式下的特殊处理
- 状态切换的正确性
- 系统提醒的生成
- 分析事件记录
- 工具列表更新

### 相关功能

- **Kairos 模式**：Brief 是 Kairos 的核心组件
- **SendUserMessage 工具**：Brief 模式的主要输出通道
- **Proactive 消息**：Brief 工具支持 proactive 状态标记
