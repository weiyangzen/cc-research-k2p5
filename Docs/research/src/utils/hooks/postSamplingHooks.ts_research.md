# postSamplingHooks.ts 研究文档

## 场景与职责

`postSamplingHooks.ts` 实现了后采样 Hook（Post-Sampling Hook）机制。这类 Hook 在模型采样完成后执行，用于分析对话内容、检测用户偏好、触发辅助功能等。与配置驱动的 Hook 不同，后采样 Hook 是程序化注册的，不暴露给用户配置。

**核心职责：**
1. 定义后采样 Hook 的上下文类型
2. 提供 Hook 注册接口
3. 执行所有注册的后采样 Hook
4. 确保 Hook 错误不会阻塞主流程

**典型使用场景：**
- 技能改进检测（分析用户反馈，建议更新 Skill 定义）
- 对话质量分析
- 用户行为分析
- 自动标记或分类对话

## 功能点目的

### 1. REPLHookContext 类型

```typescript
export type REPLHookContext = {
  messages: Message[]                    // 完整消息历史
  systemPrompt: SystemPrompt             // 系统提示词
  userContext: { [k: string]: string }   // 用户上下文
  systemContext: { [k: string]: string } // 系统上下文
  toolUseContext: ToolUseContext         // 工具使用上下文
  querySource?: QuerySource              // 查询来源
}
```

**用途：**
- 为后采样 Hook 提供完整的对话上下文
- 被 `ApiQueryHookContext` 继承扩展

### 2. PostSamplingHook 类型

```typescript
export type PostSamplingHook = (context: REPLHookContext) => Promise<void> | void
```

**特点：**
- 可以是同步或异步函数
- 返回 void（不直接参与主流程）
- 错误被捕获和记录，不阻塞主流程

### 3. 主要功能函数

| 函数 | 目的 |
|------|------|
| `registerPostSamplingHook` | 注册后采样 Hook |
| `clearPostSamplingHooks` | 清空所有 Hook（测试用） |
| `executePostSamplingHooks` | 执行所有注册的 Hook |

## 具体技术实现

### 内部注册表

```typescript
// 内部注册表，不暴露给外部
const postSamplingHooks: PostSamplingHook[] = []
```

**设计选择：**
- 使用简单数组而非 Map/Set
- 不需要去重（由调用者控制）
- 顺序执行（注册顺序）

### Hook 注册

```typescript
export function registerPostSamplingHook(hook: PostSamplingHook): void {
  postSamplingHooks.push(hook)
}
```

**特点：**
- 简单追加到数组
- 无去重检查（调用者负责避免重复）
- 注册顺序决定执行顺序

### Hook 执行

```typescript
export async function executePostSamplingHooks(
  messages: Message[],
  systemPrompt: SystemPrompt,
  userContext: { [k: string]: string },
  systemContext: { [k: string]: string },
  toolUseContext: ToolUseContext,
  querySource?: QuerySource,
): Promise<void> {
  const context: REPLHookContext = {
    messages,
    systemPrompt,
    userContext,
    systemContext,
    toolUseContext,
    querySource,
  }

  for (const hook of postSamplingHooks) {
    try {
      await hook(context)
    } catch (error) {
      // 记录但不失败
      logError(toError(error))
    }
  }
}
```

**关键流程：**
1. 构建上下文对象
2. 顺序执行每个 Hook
3. 捕获并记录错误，继续执行下一个

## 关键代码路径与文件引用

### 依赖关系

**导入依赖：**
- `../../constants/querySource.js` - `QuerySource`
- `../../Tool.js` - `ToolUseContext`
- `../../types/message.js` - `Message`
- `../errors.js` - `toError`
- `../log.js` - `logError`
- `../systemPromptType.js` - `SystemPrompt`

**被调用方：**
- `src/utils/hooks/skillImprovement.ts` - 注册技能改进检测 Hook
- `src/utils/hooks/apiQueryHookHelper.ts` - 使用 `REPLHookContext`
- `src/query.ts` 或类似的主查询循环 - 调用 `executePostSamplingHooks`

### 使用示例（来自 skillImprovement.ts）

```typescript
import { registerPostSamplingHook } from './postSamplingHooks.js'

export function initSkillImprovement(): void {
  if (feature('SKILL_IMPROVEMENT') && getFeatureValue(...)) {
    registerPostSamplingHook(createApiQueryHook({
      name: 'skill_improvement',
      shouldRun(context) {
        // 每 5 条用户消息分析一次
        const userCount = count(context.messages, m => m.type === 'user')
        return userCount % 5 === 0
      },
      buildMessages(context) {
        // 构建分析提示词
        return [createUserMessage({ content: '...' })]
      },
      parseResponse(content) {
        // 解析建议的更新
        return extractTag(content, 'updates')
      },
      logResult(result, context) {
        // 记录到应用状态
        if (result.type === 'success') {
          context.toolUseContext.setAppState(prev => ({
            ...prev,
            skillImprovement: { suggestion: result.result }
          }))
        }
      },
      getModel: getSmallFastModel,
    }))
  }
}
```

## 依赖与外部交互

### 与主查询循环的交互

后采样 Hook 在主查询循环的采样完成后执行：

```typescript
// 伪代码示意
async function mainQueryLoop() {
  // ... 准备消息和上下文
  
  const response = await queryModel({...})
  
  // 采样完成后执行后采样 Hook
  await executePostSamplingHooks(
    messages,
    systemPrompt,
    userContext,
    systemContext,
    toolUseContext,
    querySource,
  )
  
  // ... 继续处理响应
}
```

### 与应用状态的交互

后采样 Hook 可以通过 `toolUseContext.setAppState` 更新应用状态：

```typescript
context.toolUseContext.setAppState(prev => ({
  ...prev,
  skillImprovement: { suggestion: updates }
}))
```

### 与 API 查询的交互

通常后采样 Hook 使用 `createApiQueryHook` 创建：
- 非流式 API 调用
- 使用小快模型
- 分析对话内容并提取信息

## 风险、边界与改进建议

### 已知风险

1. **性能影响**
   - 后采样 Hook 在主流程中同步执行
   - 如果 Hook 耗时较长，会延迟响应显示

2. **无超时控制**
   - 当前没有为 Hook 执行设置超时
   - 如果 Hook 挂起，会阻塞主流程

3. **错误隐藏**
   - 错误被捕获并记录，调用者无法感知
   - 可能导致静默失败

4. **无并发控制**
   - 多个 Hook 顺序执行
   - 如果 Hook 之间没有依赖，可以并行执行

### 边界情况

1. **空 Hook 列表**
   - 如果没有注册 Hook，`executePostSamplingHooks` 立即返回
   - 这是预期的优化行为

2. **Hook 抛出异常**
   - 异常被捕获，记录错误，继续执行下一个 Hook
   - 不会通知调用者

3. **Hook 修改上下文**
   - Hook 可以修改传入的 `context` 对象
   - 可能影响后续 Hook 的执行

4. **递归注册**
   - 如果 Hook 内部调用 `registerPostSamplingHook`
   - 新 Hook 不会在当前执行周期中运行

### 改进建议

1. **添加超时控制**
   ```typescript
   export async function executePostSamplingHooks(...): Promise<void> {
     for (const hook of postSamplingHooks) {
       try {
         const timeoutMs = 30000
         await Promise.race([
           hook(context),
           new Promise((_, reject) => 
             setTimeout(() => reject(new Error('Hook timeout')), timeoutMs)
           )
         ])
       } catch (error) {
         logError(toError(error))
       }
     }
   }
   ```

2. **支持并行执行**
   ```typescript
   export async function executePostSamplingHooks(...): Promise<void> {
     const results = await Promise.allSettled(
       postSamplingHooks.map(hook => hook(context))
     )
     results.forEach((result, index) => {
       if (result.status === 'rejected') {
         logError(new Error(`Hook ${index} failed: ${result.reason}`))
       }
     })
   }
   ```

3. **添加 Hook 标识**
   ```typescript
   export function registerPostSamplingHook(
     name: string,
     hook: PostSamplingHook
   ): () => void {
     const namedHook = Object.assign(hook, { name })
     postSamplingHooks.push(namedHook)
     return () => {
       const index = postSamplingHooks.indexOf(namedHook)
       if (index > -1) postSamplingHooks.splice(index, 1)
     }
   }
   ```

4. **添加执行统计**
   ```typescript
   const stats = new Map<string, { count: number; totalTime: number }>()
   
   export async function executePostSamplingHooks(...): Promise<void> {
     for (const hook of postSamplingHooks) {
       const start = Date.now()
       try {
         await hook(context)
       } catch (error) {
         logError(toError(error))
       }
       const duration = Date.now() - start
       const name = hook.name || 'anonymous'
       const stat = stats.get(name) || { count: 0, totalTime: 0 }
       stat.count++
       stat.totalTime += duration
       stats.set(name, stat)
     }
   }
   ```

5. **支持条件执行**
   ```typescript
   export type PostSamplingHook = {
     predicate?: (context: REPLHookContext) => boolean
     handler: (context: REPLHookContext) => Promise<void> | void
   }
   
   export async function executePostSamplingHooks(...): Promise<void> {
     for (const hook of postSamplingHooks) {
       if (hook.predicate && !hook.predicate(context)) continue
       // ...
     }
   }
   ```

6. **添加前置/后置钩子**
   ```typescript
   export async function executePostSamplingHooks(...): Promise<void> {
     const preHooks = postSamplingHooks.filter(h => h.type === 'pre')
     const postHooks = postSamplingHooks.filter(h => h.type === 'post')
     
     for (const hook of preHooks) await hook.handler(context)
     // ... 主逻辑
     for (const hook of postHooks) await hook.handler(context)
   }
   ```
