# clear.ts 深度研究文档

## 场景与职责

`clear.ts` 是 `/clear` 命令的**实际执行入口**。这是一个极简的包装模块，遵循 Claude Code 的**延迟加载（Lazy Loading）架构模式**：

- `index.ts` 仅暴露命令元数据，保持启动时轻量
- `clear.ts` 包含实际的命令执行逻辑，仅在用户实际调用 `/clear` 时动态加载

这种分离确保：
1. 启动时不加载重型依赖（如 `conversation.ts` 及其依赖链）
2. 命令注册和发现快速完成
3. 运行时内存使用优化

## 功能点目的

### 单一职责：调用 clearConversation

该模块只有一个导出函数 `call`，其职责是：
1. 接收命令调用上下文
2. 委托给 `clearConversation` 执行实际的清理逻辑
3. 返回空结果（`{ type: 'text', value: '' }`）

## 具体技术实现

### 代码结构

```typescript
import type { LocalCommandCall } from '../../types/command.js'
import { clearConversation } from './conversation.js'

export const call: LocalCommandCall = async (_, context) => {
  await clearConversation(context)
  return { type: 'text', value: '' }
}
```

### 类型定义

- `LocalCommandCall`: 来自 `src/types/command.ts`，定义本地命令的标准调用签名：
  ```typescript
  export type LocalCommandCall = (
    args: string,
    context: LocalJSXCommandContext,
  ) => Promise<LocalCommandResult>
  ```

### 返回值设计

返回 `{ type: 'text', value: '' }` 表示：
- 命令成功执行
- 无需向用户显示额外输出（`clearConversation` 内部已处理消息清理）
- 符合 `LocalCommandResult` 类型规范

## 关键代码路径与文件引用

### 模块关系图

```
src/commands/clear/index.ts (命令注册)
    │
    └── load: () => import('./clear.js')  <-- 延迟加载点
                              │
                              ▼
src/commands/clear/clear.ts (本文件)
    │
    └── import { clearConversation } from './conversation.js'
                              │
                              ▼
src/commands/clear/conversation.ts (核心实现)
    │
    └── import { clearSessionCaches } from './caches.js'
                              │
                              ▼
src/commands/clear/caches.ts (缓存清理)
```

### 调用链

```
用户输入 /clear
    │
    ▼
REPL 解析命令
    │
    ▼
匹配到 clear 命令 (index.ts)
    │
    ▼
执行 load() → 动态导入 clear.ts
    │
    ▼
call() 函数执行
    │
    ▼
clearConversation(context) → 完整清理流程
```

## 依赖与外部交互

### 直接依赖

| 模块 | 类型 | 用途 |
|-----|------|------|
| `../../types/command.js` | 类型 | `LocalCommandCall` 类型定义 |
| `./conversation.js` | 实现 | 核心清理逻辑 |

### 间接依赖（通过 conversation.ts）

- `../../bootstrap/state.js` - 会话状态管理
- `../../state/AppState.js` - 应用状态类型
- `../../utils/sessionStorage.js` - 会话存储操作
- `../../utils/hooks.js` - SessionEnd/SessionStart hooks
- 以及更多...

## 风险、边界与改进建议

### 风险分析

1. **极简设计风险**：
   - 当前实现过于简单，无错误处理
   - 如果 `clearConversation` 抛出异常，将直接冒泡到调用方

2. **类型安全**：
   - 使用 `LocalCommandCall` 类型确保接口一致性
   - 但运行时参数 `_`（args）被忽略，可能隐藏调用问题

### 边界情况

1. **空参数调用**：
   - `/clear` 命令不接受参数，args 被忽略是预期行为

2. **并发调用**：
   - 如果用户快速多次触发 `/clear`，可能产生竞态条件
   - 依赖 `clearConversation` 的内部保护机制

### 改进建议

1. **添加基础错误处理**：
   ```typescript
   export const call: LocalCommandCall = async (_, context) => {
     try {
       await clearConversation(context)
       return { type: 'text', value: '' }
     } catch (error) {
       logError(error)
       return { 
         type: 'text', 
         value: 'Failed to clear conversation. Please try again.' 
       }
     }
   }
   ```

2. **添加调试日志**：
   ```typescript
   logForDebugging('/clear command invoked')
   ```

3. **参数验证**（未来扩展）：
   - 如果未来支持 `/clear --force` 等选项，需要在此解析 args

4. **返回值语义化**：
   - 当前返回空字符串，可考虑返回更明确的系统消息
   - 例如：`{ type: 'text', value: 'Conversation cleared successfully' }`

### 架构价值

尽管代码量极小（7 行），此模块体现了重要的架构原则：

1. **关注点分离**：元数据与实现分离
2. **延迟加载**：重型逻辑按需加载
3. **类型安全**：TypeScript 类型确保接口一致性
4. **可测试性**：单一职责便于单元测试
