# apiQueryHookHelper.ts 研究文档

## 场景与职责

`apiQueryHookHelper.ts` 是一个通用的 API 查询 Hook 辅助模块，用于创建基于 LLM API 调用的 Hook。它提供了一个工厂函数 `createApiQueryHook`，允许开发者以声明式的方式定义需要在模型采样后执行的辅助查询。

**核心职责：**
1. 提供标准化的 API 查询 Hook 创建接口
2. 管理 Hook 执行条件判断（`shouldRun`）
3. 构建消息列表并调用模型 API
4. 解析响应并记录结果
5. 支持工具使用和系统提示词自定义

**典型使用场景：**
- 技能改进检测（`skillImprovement.ts`）
- 后采样分析（`postSamplingHooks.ts`）
- 任何需要在主对话流程外进行辅助 LLM 查询的场景

## 功能点目的

### 1. ApiQueryHookContext 类型

```typescript
export type ApiQueryHookContext = REPLHookContext & {
  queryMessageCount?: number  // 查询消息数量（由实现设置）
}
```

继承自 `REPLHookContext`，提供完整的对话上下文访问。

### 2. ApiQueryHookConfig 配置接口

```typescript
export type ApiQueryHookConfig<TResult> = {
  name: QuerySource                    // 查询来源标识（用于分析）
  shouldRun: (context) => Promise<boolean>  // 执行条件判断
  buildMessages: (context) => Message[]     // 构建消息列表
  systemPrompt?: string                // 可选系统提示词覆盖
  useTools?: boolean                   // 是否使用工具（默认true）
  parseResponse: (content, context) => TResult  // 响应解析
  logResult: (result, context) => void  // 结果记录
  getModel: (context) => string        // 获取模型ID（延迟加载）
}
```

### 3. ApiQueryResult 结果类型

```typescript
export type ApiQueryResult<TResult> =
  | { type: 'success'; queryName: string; result: TResult; messageId: string; model: string; uuid: string }
  | { type: 'error'; queryName: string; error: Error; uuid: string }
```

## 具体技术实现

### createApiQueryHook 工厂函数

```typescript
export function createApiQueryHook<TResult>(config: ApiQueryHookConfig<TResult>) {
  return async (context: ApiQueryHookContext): Promise<void> => {
    try {
      // 1. 条件判断
      const shouldRun = await config.shouldRun(context)
      if (!shouldRun) return

      const uuid = randomUUID()

      // 2. 构建消息
      const messages = config.buildMessages(context)
      context.queryMessageCount = messages.length

      // 3. 准备系统提示词
      const systemPrompt = config.systemPrompt
        ? asSystemPrompt([config.systemPrompt])
        : context.systemPrompt

      // 4. 准备工具
      const useTools = config.useTools ?? true
      const tools = useTools ? context.toolUseContext.options.tools : []

      // 5. 获取模型（延迟加载）
      const model = config.getModel(context)

      // 6. 调用 API
      const response = await queryModelWithoutStreaming({
        messages,
        systemPrompt,
        thinkingConfig: { type: 'disabled' },
        tools,
        signal: createAbortController().signal,
        options: {
          getToolPermissionContext: async () => {
            const appState = context.toolUseContext.getAppState()
            return appState.toolPermissionContext
          },
          model,
          toolChoice: undefined,
          isNonInteractiveSession: context.toolUseContext.options.isNonInteractiveSession,
          hasAppendSystemPrompt: !!context.toolUseContext.options.appendSystemPrompt,
          temperatureOverride: 0,
          agents: context.toolUseContext.options.agentDefinitions.activeAgents,
          querySource: config.name,
          mcpTools: [],
          agentId: context.toolUseContext.agentId,
        },
      })

      // 7. 解析响应
      const content = extractTextContent(response.message.content).trim()
      const result = config.parseResponse(content, context)
      config.logResult({ type: 'success', queryName: config.name, result, ... }, context)
    } catch (error) {
      config.logResult({ type: 'error', queryName: config.name, error, uuid }, context)
    }
  }
}
```

**关键流程：**
1. **条件检查** - 异步判断是否应该执行此 Hook
2. **消息构建** - 调用者自定义构建发送给模型的消息
3. **系统提示词** - 支持覆盖默认系统提示词
4. **工具配置** - 可选择是否传递工具给模型
5. **模型选择** - 通过 `getModel` 延迟加载模型配置
6. **API 调用** - 使用 `queryModelWithoutStreaming` 进行非流式查询
7. **响应处理** - 解析响应并记录结果

## 关键代码路径与文件引用

### 依赖关系

**导入依赖：**
- `crypto` - `randomUUID()`
- `../../constants/querySource.js` - QuerySource 类型
- `../../services/api/claude.js` - `queryModelWithoutStreaming`
- `../../types/message.js` - Message 类型
- `../../utils/abortController.js` - `createAbortController`
- `../../utils/log.js` - `logError`
- `../errors.js` - `toError`
- `../messages.js` - `extractTextContent`
- `../systemPromptType.js` - `asSystemPrompt`
- `./postSamplingHooks.js` - `REPLHookContext`

**被调用方：**
- `src/utils/hooks/skillImprovement.ts` - 创建技能改进检测 Hook

### 使用示例（来自 skillImprovement.ts）

```typescript
const config: ApiQueryHookConfig<SkillUpdate[]> = {
  name: 'skill_improvement',
  
  async shouldRun(context) {
    if (context.querySource !== 'repl_main_thread') return false
    if (!findProjectSkill()) return false
    const userCount = count(context.messages, m => m.type === 'user')
    if (userCount - lastAnalyzedCount < TURN_BATCH_SIZE) return false
    lastAnalyzedCount = userCount
    return true
  },

  buildMessages(context) {
    const newMessages = context.messages.slice(lastAnalyzedIndex)
    lastAnalyzedIndex = context.messages.length
    return [createUserMessage({ content: `...` })]
  },

  systemPrompt: 'You detect user preferences...',
  useTools: false,

  parseResponse(content) {
    const updatesStr = extractTag(content, 'updates')
    return updatesStr ? jsonParse(updatesStr) as SkillUpdate[] : []
  },

  logResult(result, context) {
    if (result.type === 'success' && result.result.length > 0) {
      logEvent('tengu_skill_improvement_detected', {...})
      context.toolUseContext.setAppState(prev => ({...}))
    }
  },

  getModel: getSmallFastModel,
}

return createApiQueryHook(config)
```

## 依赖与外部交互

### 与 Claude API 的交互

通过 `queryModelWithoutStreaming` 调用 Claude API：
- 使用非流式模式（适合后台任务）
- 支持工具调用（可选）
- 温度设置为 0（确定性输出）
- 禁用思考模式（`thinkingConfig: { type: 'disabled' }`）

### 与权限系统的交互

```typescript
getToolPermissionContext: async () => {
  const appState = context.toolUseContext.getAppState()
  return appState.toolPermissionContext
}
```

确保 API 调用遵守当前的权限上下文。

### 与应用状态的交互

通过 `context.toolUseContext.setAppState` 可以更新应用状态，例如记录检测结果。

## 风险、边界与改进建议

### 已知风险

1. **AbortSignal 管理**
   - 每次调用创建新的 `AbortController`，但信号可能不会被正确清理
   - 如果 Hook 执行时间过长，可能导致资源泄漏

2. **错误处理过于简单**
   - 仅通过 `logError` 记录错误，没有更细粒度的错误分类
   - 调用者无法区分网络错误、API 错误和解析错误

3. **无超时控制**
   - 依赖 `queryModelWithoutStreaming` 的内部超时
   - 没有为整个 Hook 执行设置超时

### 边界情况

1. **shouldRun 异常**
   - 如果 `shouldRun` 抛出异常，会被 catch 块捕获并记录为错误
   - 但不会通知调用者 Hook 实际未执行

2. **空消息列表**
   - 如果 `buildMessages` 返回空数组，API 调用可能失败
   - 没有前置验证

3. **模型加载失败**
   - `getModel` 可能返回无效模型 ID
   - 依赖下游 API 调用处理错误

### 改进建议

1. **添加超时控制**
   ```typescript
   const timeoutMs = config.timeoutMs ?? 30000
   const abortController = createAbortController()
   const timeoutId = setTimeout(() => abortController.abort(), timeoutMs)
   // ... API 调用后 clearTimeout(timeoutId)
   ```

2. **增强错误分类**
   ```typescript
   export type ApiQueryErrorType = 
     | 'shouldRun_failed' 
     | 'buildMessages_failed'
     | 'api_call_failed'
     | 'parse_failed'
   
   export type ApiQueryError = {
     type: ApiQueryErrorType
     originalError: Error
     uuid: string
   }
   ```

3. **添加前置验证**
   ```typescript
   const messages = config.buildMessages(context)
   if (messages.length === 0) {
     logResult({ type: 'error', error: new Error('Empty message list'), uuid }, context)
     return
   }
   ```

4. **支持流式响应**
   - 对于长响应，考虑支持流式模式
   - 可以通过回调函数逐步处理响应

5. **添加指标收集**
   - 执行时间
   - 成功率
   - 模型使用分布
