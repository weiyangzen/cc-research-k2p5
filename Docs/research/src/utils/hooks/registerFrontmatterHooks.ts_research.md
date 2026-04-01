# registerFrontmatterHooks.ts 研究文档

## 场景与职责

`registerFrontmatterHooks.ts` 提供了将 Agent 或 Skill 的前置元数据（frontmatter）中的 Hooks 注册为会话级 Hooks 的功能。这些 Hooks 在会话/Agent 期间有效，在会话/Agent 结束时自动清理。

**核心职责：**
1. 解析前置元数据中的 Hooks 配置
2. 将 Hooks 注册为会话级 Hooks
3. 自动转换 Agent 的 Stop Hook 为 SubagentStop
4. 支持会话级别的 Hook 隔离

**典型使用场景：**
- Agent 定义中包含的 Hooks（如验证 Hook）
- Skill 定义中包含的 Hooks（如前置/后置处理）
- 临时性、会话级别的 Hook 注册

## 功能点目的

### 前置元数据 Hooks 格式

```yaml
---
hooks:
  PreToolUse:
    - matcher: Bash
      hooks:
        - type: prompt
          prompt: Check if this bash command is safe: $ARGUMENTS
  Stop:
    - hooks:
        - type: agent
          prompt: Verify that all tasks are completed
---
```

### 主要功能函数

| 函数 | 目的 |
|------|------|
| `registerFrontmatterHooks` | 将前置元数据 Hooks 注册为会话 Hooks |

## 具体技术实现

### 函数签名

```typescript
export function registerFrontmatterHooks(
  setAppState: (updater: (prev: AppState) => AppState) => void,
  sessionId: string,                    // 会话/Agent ID
  hooks: HooksSettings,                 // 前置元数据中的 Hooks
  sourceName: string,                   // 来源名称（用于日志）
  isAgent: boolean = false,             // 是否为 Agent（转换 Stop → SubagentStop）
): void
```

### 执行流程

```typescript
export function registerFrontmatterHooks(...): void {
  // 1. 检查空配置
  if (!hooks || Object.keys(hooks).length === 0) {
    return
  }

  let hookCount = 0

  // 2. 遍历所有 Hook 事件
  for (const event of HOOK_EVENTS) {
    const matchers = hooks[event]
    if (!matchers || matchers.length === 0) {
      continue
    }

    // 3. Agent 特殊处理：Stop → SubagentStop
    let targetEvent: HookEvent = event
    if (isAgent && event === 'Stop') {
      targetEvent = 'SubagentStop'
      logForDebugging(
        `Converting Stop hook to SubagentStop for ${sourceName} (subagents trigger SubagentStop)`,
      )
    }

    // 4. 遍历所有 Matcher
    for (const matcherConfig of matchers) {
      const matcher = matcherConfig.matcher ?? ''
      const hooksArray = matcherConfig.hooks

      if (!hooksArray || hooksArray.length === 0) {
        continue
      }

      // 5. 注册每个 Hook
      for (const hook of hooksArray) {
        addSessionHook(setAppState, sessionId, targetEvent, matcher, hook)
        hookCount++
      }
    }
  }

  // 6. 记录日志
  if (hookCount > 0) {
    logForDebugging(
      `Registered ${hookCount} frontmatter hook(s) from ${sourceName} for session ${sessionId}`,
    )
  }
}
```

### Agent Stop Hook 转换

```typescript
if (isAgent && event === 'Stop') {
  targetEvent = 'SubagentStop'
}
```

**原因：**
- 子 Agent 完成时触发的是 `SubagentStop` 事件
- 不是主会话的 `Stop` 事件
- 转换确保 Agent 定义的 Hook 在正确时机执行

## 关键代码路径与文件引用

### 依赖关系

**导入依赖：**
- `src/entrypoints/agentSdkTypes.js` - `HOOK_EVENTS`, `HookEvent`
- `src/state/AppState.js` - `AppState`
- `../debug.js` - `logForDebugging`
- `../settings/types.js` - `HooksSettings`
- `./sessionHooks.js` - `addSessionHook`

**被调用方：**
- `src/agents/runAgent.ts` - Agent 启动时注册前置元数据 Hooks
- `src/skills/loadSkill.ts` - Skill 加载时注册前置元数据 Hooks

### 调用示例

**Agent 场景：**
```typescript
// runAgent.ts
registerFrontmatterHooks(
  setAppState,
  agentId,
  agentDefinition.frontmatter?.hooks ?? {},
  `agent '${agentDefinition.name}'`,
  true,  // isAgent = true，转换 Stop → SubagentStop
)
```

**Skill 场景：**
```typescript
// loadSkill.ts
registerFrontmatterHooks(
  setAppState,
  sessionId,
  skillDefinition.frontmatter?.hooks ?? {},
  `skill '${skillDefinition.name}'`,
  false,  // isAgent = false，不转换
)
```

## 依赖与外部交互

### 与会话 Hooks 的交互

通过 `addSessionHook` 注册到会话状态：

```typescript
addSessionHook(setAppState, sessionId, targetEvent, matcher, hook)
```

**特点：**
- 使用 `sessionId` 隔离不同会话/Agent 的 Hooks
- 存储在 `appState.sessionHooks` Map 中
- 会话结束时通过 `clearSessionHooks` 清理

### 与 Agent 生命周期的交互

```typescript
// Agent 启动
registerFrontmatterHooks(setAppState, agentId, hooks, name, true)

// Agent 结束
clearSessionHooks(setAppState, agentId)
```

### 与前置元数据解析的交互

前置元数据通常由 `frontmatter` 库解析：

```typescript
import { parse } from 'front-matter'

const { attributes } = parse(skillFileContent)
const hooks = attributes.hooks as HooksSettings
```

## 风险、边界与改进建议

### 已知风险

1. **Hook 冲突**
   - 多个 Agent/Skill 可能注册相同事件的 Hook
   - 可能导致重复执行或意外行为

2. **Stop Hook 转换遗漏**
   - 只转换 `Stop` 事件，不转换其他相关事件
   - 如 `StopFailure` 没有对应的 `SubagentStopFailure`

3. **无验证**
   - 不验证前置元数据中的 Hooks 格式
   - 无效配置可能在执行时才暴露

4. **日志泄露**
   - 日志中包含 `sessionId` 和 Hook 数量
   - 可能泄露敏感信息

### 边界情况

1. **空 Hooks**
   - 如果 `hooks` 为空对象，函数立即返回
   - 不产生日志

2. **无效事件名**
   - 如果前置元数据包含无效的事件名
   - `HOOK_EVENTS` 遍历会跳过（假设使用正确的类型）

3. **空 Matcher**
   - `matcher` 默认为空字符串
   - 适用于所有情况（如果事件支持 Matcher）

4. **重复注册**
   - 如果多次调用（如 Agent 重启）
   - 会重复添加相同的 Hooks

### 改进建议

1. **添加配置验证**
   ```typescript
   import { HooksSchema } from '../settings/types.js'
   
   export function registerFrontmatterHooks(...): void {
     const result = HooksSchema().safeParse(hooks)
     if (!result.success) {
       logForDebugging(`Invalid hooks config in ${sourceName}: ${result.error}`)
       return
     }
     // ...
   }
   ```

2. **防止重复注册**
   ```typescript
   export function registerFrontmatterHooks(...): void {
     // 先清理该会话已有的 frontmatter hooks
     clearFrontmatterHooks(setAppState, sessionId)
     // ...
   }
   ```

3. **支持更多事件转换**
   ```typescript
   const AGENT_EVENT_MAP: Partial<Record<HookEvent, HookEvent>> = {
     Stop: 'SubagentStop',
     SessionStart: 'SubagentStart',
     // ...
   }
   
   if (isAgent && event in AGENT_EVENT_MAP) {
     targetEvent = AGENT_EVENT_MAP[event]!
   }
   ```

4. **添加 Hook 来源标记**
   ```typescript
   for (const hook of hooksArray) {
     const hookWithSource = {
       ...hook,
       _source: sourceName,  // 添加来源标记
     }
     addSessionHook(setAppState, sessionId, targetEvent, matcher, hookWithSource)
   }
   ```

5. **支持 Hook 覆盖策略**
   ```typescript
   export type RegistrationStrategy = 'append' | 'replace' | 'merge'
   
   export function registerFrontmatterHooks(
     setAppState,
     sessionId,
     hooks,
     sourceName,
     isAgent = false,
     strategy: RegistrationStrategy = 'append',
   ): void {
     // 根据策略决定如何处理已有 Hooks
   }
   ```

6. **改进日志安全**
   ```typescript
   // 使用哈希或短 ID 代替完整 sessionId
   const shortId = sessionId.slice(0, 8)
   logForDebugging(`Registered ${hookCount} hook(s) from ${sourceName} for session ${shortId}`)
   ```

7. **支持条件注册**
   ```typescript
   // 前置元数据支持条件
   hooks:
     Stop:
       - if: "Bash(git *)"  # 只在 git 命令后执行
         hooks:
           - type: prompt
             prompt: "Verify git operation"
   ```
