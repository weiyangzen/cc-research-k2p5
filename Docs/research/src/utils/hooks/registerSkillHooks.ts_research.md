# registerSkillHooks.ts 研究文档

## 场景与职责

`registerSkillHooks.ts` 专门用于将 Skill 前置元数据中的 Hooks 注册为会话级 Hooks。与 `registerFrontmatterHooks` 相比，它额外支持 `once: true` 的一次性 Hook 功能，并在成功执行后自动移除。

**核心职责：**
1. 解析 Skill 前置元数据中的 Hooks 配置
2. 支持一次性 Hook（`once: true`）
3. 在 Hook 成功执行后自动移除
4. 设置 `CLAUDE_PLUGIN_ROOT` 环境变量上下文

**典型使用场景：**
- Skill 定义中包含的一次性初始化 Hook
- Skill 特定的前置/后置处理
- 需要在 Skill 执行期间临时生效的 Hooks

## 功能点目的

### Skill Hook 配置示例

```yaml
---
name: my-skill
hooks:
  SessionStart:
    - hooks:
        - type: command
          command: echo "Skill initialized"
          once: true  # 只执行一次
  PreToolUse:
    - matcher: Bash
      hooks:
        - type: prompt
          prompt: Validate bash command
---
```

### 与 registerFrontmatterHooks 的区别

| 特性 | registerSkillHooks | registerFrontmatterHooks |
|------|-------------------|-------------------------|
| 支持 `once: true` | ✅ | ❌ |
| 自动移除成功 Hook | ✅ | ❌ |
| 设置 `CLAUDE_PLUGIN_ROOT` | ✅ | ❌ |
| Agent Stop 转换 | ❌ | ✅ |
| 用途 | Skill 专用 | 通用（Agent/Skill） |

## 具体技术实现

### 函数签名

```typescript
export function registerSkillHooks(
  setAppState: (updater: (prev: AppState) => AppState) => void,
  sessionId: string,           // 当前会话 ID
  hooks: HooksSettings,        // Skill 前置元数据中的 Hooks
  skillName: string,           // Skill 名称（用于日志）
  skillRoot?: string,          // Skill 根目录（用于 CLAUDE_PLUGIN_ROOT）
): void
```

### 执行流程

```typescript
export function registerSkillHooks(...): void {
  let registeredCount = 0

  // 1. 遍历所有 Hook 事件
  for (const eventName of HOOK_EVENTS) {
    const matchers = hooks[eventName]
    if (!matchers) continue

    // 2. 遍历所有 Matcher
    for (const matcher of matchers) {
      for (const hook of matcher.hooks) {
        // 3. 处理一次性 Hook
        const onHookSuccess = hook.once
          ? () => {
              logForDebugging(
                `Removing one-shot hook for event ${eventName} in skill '${skillName}'`,
              )
              removeSessionHook(setAppState, sessionId, eventName, hook)
            }
          : undefined

        // 4. 注册 Hook
        addSessionHook(
          setAppState,
          sessionId,
          eventName,
          matcher.matcher || '',
          hook,
          onHookSuccess,
          skillRoot,
        )
        registeredCount++
      }
    }
  }

  // 5. 记录日志
  if (registeredCount > 0) {
    logForDebugging(`Registered ${registeredCount} hooks from skill '${skillName}'`)
  }
}
```

### 一次性 Hook 机制

```typescript
const onHookSuccess = hook.once
  ? () => {
      logForDebugging(`Removing one-shot hook for event ${eventName} in skill '${skillName}'`)
      removeSessionHook(setAppState, sessionId, eventName, hook)
    }
  : undefined
```

**工作原理：**
1. 如果 `hook.once === true`，创建成功回调
2. 在 `addSessionHook` 中注册此回调
3. Hook 成功执行后，调用 `removeSessionHook` 移除
4. 确保一次性 Hook 不会重复执行

### CLAUDE_PLUGIN_ROOT 设置

```typescript
addSessionHook(
  setAppState,
  sessionId,
  eventName,
  matcher.matcher || '',
  hook,
  onHookSuccess,
  skillRoot,  // 传递给 addSessionHook
)
```

`skillRoot` 会被存储在会话状态中，用于设置 `CLAUDE_PLUGIN_ROOT` 环境变量，让 Hook 脚本知道 Skill 的位置。

## 关键代码路径与文件引用

### 依赖关系

**导入依赖：**
- `src/entrypoints/agentSdkTypes.js` - `HOOK_EVENTS`
- `src/state/AppState.js` - `AppState`
- `../debug.js` - `logForDebugging`
- `../settings/types.js` - `HooksSettings`
- `./sessionHooks.js` - `addSessionHook`, `removeSessionHook`

**被调用方：**
- `src/skills/loadSkill.ts` - Skill 加载时调用
- `src/skills/invokeSkill.ts` - Skill 调用时调用

### 调用示例

```typescript
// loadSkill.ts
registerSkillHooks(
  setAppState,
  sessionId,
  skillDefinition.frontmatter?.hooks ?? {},
  skillDefinition.name,
  skillDefinition.rootPath,  // 设置 CLAUDE_PLUGIN_ROOT
)
```

## 依赖与外部交互

### 与会话 Hooks 的交互

通过 `addSessionHook` 和 `removeSessionHook` 管理 Hooks：

```typescript
addSessionHook(setAppState, sessionId, eventName, matcher, hook, onHookSuccess, skillRoot)
```

**存储结构：**
```typescript
// SessionStore
{
  hooks: {
    [event in HookEvent]?: SessionHookMatcher[]
  }
}

// SessionHookMatcher
{
  matcher: string
  skillRoot?: string  // Skill Hooks 特有
  hooks: Array<{
    hook: HookCommand | FunctionHook
    onHookSuccess?: OnHookSuccess  // 一次性 Hook 使用
  }>
}
```

### 与 Skill 生命周期的交互

```typescript
// Skill 加载
registerSkillHooks(setAppState, sessionId, hooks, skillName, skillRoot)

// Skill 执行期间，Hooks 生效

// 会话结束（或 Skill 卸载）
clearSessionHooks(setAppState, sessionId)
```

### 与环境变量的交互

`skillRoot` 用于设置 `CLAUDE_PLUGIN_ROOT`：

```typescript
// 在 Hook 执行时
const env = {
  ...process.env,
  CLAUDE_PLUGIN_ROOT: skillRoot,  // Skill 可以引用自己的文件
}
```

## 风险、边界与改进建议

### 已知风险

1. **一次性 Hook 识别**
   - 使用 `isHookEqual` 比较 Hook 进行移除
   - 如果 Hook 包含函数类型，比较可能不准确

2. **回调泄漏**
   - `onHookSuccess` 回调被存储在会话状态中
   - 如果会话未正确清理，可能内存泄漏

3. **并发移除**
   - 如果同一 Hook 同时成功执行多次
   - `removeSessionHook` 可能被调用多次

4. **无事务保证**
   - Hook 执行成功和移除之间没有事务
   - 如果移除失败，Hook 可能被执行多次

### 边界情况

1. **空 Skill Root**
   - `skillRoot` 是可选的
   - 如果未提供，`CLAUDE_PLUGIN_ROOT` 不会被设置

2. **无效 once 值**
   - `hook.once` 可能是任何真值
   - 只有严格 `true` 被视为一次性

3. **Hook 执行失败**
   - 如果 Hook 执行失败，`onHookSuccess` 不会被调用
   - 一次性 Hook 会保留，下次可能再次执行

4. **重复注册**
   - 如果同一 Skill 被多次加载
   - Hooks 会被重复注册

### 改进建议

1. **添加 Hook 去重**
   ```typescript
   export function registerSkillHooks(...): void {
     // 检查是否已注册
     const existingHooks = getSessionHooks(appState, sessionId)
     // ...
   }
   ```

2. **支持执行次数限制**
   ```typescript
   // 扩展 Hook 配置
   type HookCommand = {
     // ...
     maxExecutions?: number  // 最多执行次数
   }
   
   const executionCount = new Map<string, number>()
   const onHookSuccess = () => {
     const count = (executionCount.get(hookId) || 0) + 1
     executionCount.set(hookId, count)
     if (hook.maxExecutions && count >= hook.maxExecutions) {
       removeSessionHook(setAppState, sessionId, eventName, hook)
     }
   }
   ```

3. **添加失败回调**
   ```typescript
   addSessionHook(
     setAppState,
     sessionId,
     eventName,
     matcher,
     hook,
     onHookSuccess,
     skillRoot,
     onHookFailure,  // 新增失败回调
   )
   ```

4. **支持 Hook 优先级**
   ```typescript
   // 前置元数据支持优先级
   hooks:
     PreToolUse:
       - hooks:
           - type: prompt
             prompt: "High priority check"
             priority: 1  # 数字越小优先级越高
   ```

5. **改进错误处理**
   ```typescript
   const onHookSuccess = hook.once
     ? () => {
         try {
           removeSessionHook(setAppState, sessionId, eventName, hook)
         } catch (error) {
           logForDebugging(`Failed to remove one-shot hook: ${error}`)
         }
       }
     : undefined
   ```

6. **支持条件执行**
   ```typescript
   hooks:
     PreToolUse:
       - matcher: Bash
         if: "${tool_input.command} =~ ^git"  # 条件表达式
         hooks:
           - type: prompt
             prompt: "Git command detected"
   ```

7. **添加注册审计**
   ```typescript
   const registrationLog: Array<{
     timestamp: number
     skillName: string
     eventName: string
     hookType: string
   }> = []
   
   export function getSkillHookRegistrationLog() {
     return registrationLog
   }
   ```
