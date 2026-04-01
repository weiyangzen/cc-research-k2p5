# src/commands/reset-limits/index.js 研究文档

## 场景与职责

### 命令定位

`reset-limits` 是 Claude Code CLI 中的一个**内部专用（Internal-Only）**命令，仅对 Anthropic 员工（`USER_TYPE === 'ant'`）可见和可用。该命令的核心职责是**重置速率限制模拟状态**，让开发和测试人员能够快速清除 `/mock-limits` 命令设置的模拟速率限制，恢复正常的 API 限制检测行为。

### 使用场景

1. **开发测试**：开发者在测试速率限制相关功能时，使用 `/mock-limits` 设置各种模拟场景（如达到会话限制、周限制等），测试完成后使用 `/reset-limits` 清除模拟状态
2. **演示准备**：在进行产品演示前，确保速率限制状态处于干净的初始状态
3. **调试恢复**：当模拟状态导致异常行为时，快速恢复正常状态

### 核心功能

`reset-limits` 命令的主要功能是清除由 `/mock-limits` 命令设置的所有模拟速率限制状态，包括：

- 清除模拟的 HTTP 响应头（mock headers）
- 重置超出限制的记录（exceeded limits）
- 清除模拟的订阅类型（subscription type）
- 清除快速模式速率限制状态（fast mode rate limit）
- 清除无头 429 错误消息（headerless 429 message）
- 恢复真实的 API 速率限制检测行为

### 与相关命令的关系

| 命令 | 功能 | 与 reset-limits 的关系 |
|------|------|----------------------|
| `/mock-limits` | 设置模拟速率限制场景 | `reset-limits` 清除 `/mock-limits` 设置的状态 |
| `/rate-limit-options` | 显示速率限制达到时的选项菜单 | 依赖相同的底层服务 |

---

## 功能点目的

### 1. 清除模拟速率限制状态

当开发者使用 `/mock-limits` 命令设置模拟场景后，系统会在内存中维护一套模拟的速率限制状态，包括 HTTP 响应头、超出限制的记录等。`reset-limits` 的目的是彻底清除这些状态，让系统恢复到使用真实 API 响应的状态。

### 2. 支持交互式和非交互式模式

命令提供两个导出：
- `resetLimits`：用于交互式会话（TUI 模式）
- `resetLimitsNonInteractive`：用于非交互式会话（如 `-p` 参数执行的脚本）

### 3. 内部命令隔离

作为内部命令，`reset-limits`：
- 仅在 `USER_TYPE === 'ant'` 时可用
- 在帮助文档和命令提示中隐藏（`isHidden: true`）
- 不对外部用户暴露

---

## 具体技术实现

### 文件结构

```
src/commands/reset-limits/
└── index.js          # 命令定义和导出（4行代码的 stub 实现）
```

### 命令定义

**文件**: `src/commands/reset-limits/index.js`

```javascript
const stub = { isEnabled: () => false, isHidden: true, name: 'stub' };
export default stub;
export const resetLimits = stub;
export const resetLimitsNonInteractive = stub;
```

### 关键观察：Stub 实现

当前 `reset-limits` 的实现是一个 **stub（存根）**，其 `isEnabled()` 始终返回 `false`。这意味着：

1. **命令实际上不可用**：虽然命令被注册到系统中，但用户无法执行它
2. **功能被禁用**：可能由于以下原因：
   - 功能尚未完成开发
   - 功能被临时禁用
   - 功能被其他方式替代（如 `/mock-limits clear`）

### 预期的完整实现

根据项目中其他类似命令的模式，`reset-limits` 应该：

1. **类型**: `'local'` - 本地执行命令，不需要调用 AI 模型
2. **加载方式**: 使用 `load()` 函数延迟加载实现
3. **核心逻辑**: 调用 `clearMockHeaders()` 函数清除模拟状态

参考实现结构（基于 `mock-limits` 命令的实现模式）：

```typescript
// src/commands/reset-limits/index.ts
import type { Command } from '../../types/command.js'

const resetLimits: Command = {
  type: 'local',
  name: 'reset-limits',
  description: 'Reset mock rate limits to normal state',
  isEnabled: () => process.env.USER_TYPE === 'ant',
  isHidden: true,
  supportsNonInteractive: true,
  load: () => import('./reset-limits.js'),
}

export default resetLimits
export const resetLimitsNonInteractive = resetLimits
```

```typescript
// src/commands/reset-limits/reset-limits.ts
import { clearMockHeaders } from '../../services/mockRateLimits.js'
import type { LocalCommandModule } from '../../types/command.js'

export const call: LocalCommandModule['call'] = async () => {
  clearMockHeaders()
  return { type: 'text', value: 'Mock rate limits have been reset.' }
}
```

---

## 关键代码路径与文件引用

### 命令注册流程

```
src/commands/reset-limits/index.js
    ↓ 导出 stub 命令
src/commands.ts
    ↓ 导入并注册到 INTERNAL_ONLY_COMMANDS
    ↓ 仅在 USER_TYPE === 'ant' 时暴露给用户
用户界面
```

### 关键文件详解

#### 1. `src/commands/reset-limits/index.js`
- **作用**: 命令入口点
- **内容**: 导出 stub 对象
- **问题**: 当前实现为占位符，功能未实际启用

#### 2. `src/commands.ts` (第 143-146 行, 第 241-242 行)
- **作用**: 命令注册中心
- **关键逻辑**:
  - 导入 `resetLimits` 和 `resetLimitsNonInteractive`
  - 添加到 `INTERNAL_ONLY_COMMANDS` 数组
  - 仅在 `USER_TYPE === 'ant'` 时向用户暴露

```typescript
// 第 143-146 行
import {
  resetLimits,
  resetLimitsNonInteractive,
} from './commands/reset-limits/index.js'

// 第 241-242 行 (INTERNAL_ONLY_COMMANDS 数组)
resetLimits,
resetLimitsNonInteractive,
```

#### 3. `src/services/mockRateLimits.ts`
- **作用**: 模拟速率限制的核心服务
- **关键函数**: `clearMockHeaders()` (第 678-687 行)
- **功能**: 清除所有模拟状态，包括 headers、exceeded limits、subscription type 等

```typescript
export function clearMockHeaders(): void {
  mockHeaders = {}
  exceededLimits = []
  mockSubscriptionType = null
  mockFastModeRateLimitDurationMs = null
  mockFastModeRateLimitExpiresAt = null
  mockHeaderless429Message = null
  setMockBillingAccessOverride(null)
  mockEnabled = false
}
```

#### 4. `src/services/rateLimitMessages.ts` (第 340 行)
- **作用**: 速率限制错误消息生成
- **关键代码**:

```typescript
if (process.env.USER_TYPE === 'ant') {
  return `You've hit your ${limit}${resetMessage}. If you have feedback about this limit, post in ${FEEDBACK_CHANNEL_ANT}. You can reset your limits with /reset-limits`
}
```

这表明在错误消息中，Ant 员工被提示可以使用 `/reset-limits` 命令，但实际上由于 stub 实现，该命令无法执行。

---

## 依赖与外部交互

### 模块依赖图

```
src/commands/reset-limits/index.js
  └── 无直接依赖（纯 stub 实现）

实际重置功能依赖：
/mock-limits (设置模拟状态)
    ↓ 调用 src/services/mockRateLimits.ts 中的函数
    ↓ 设置 mockHeaders, exceededLimits 等

/reset-limits (应该清除模拟状态)
    ↓ 应该调用 clearMockHeaders()
    ↓ 清除所有模拟状态
```

### 依赖的服务

| 服务 | 文件路径 | 用途 |
|------|----------|------|
| `clearMockHeaders` | `src/services/mockRateLimits.ts` | 清除所有模拟状态 |
| `mockRateLimits` | `src/services/mockRateLimits.ts` | 管理模拟速率限制状态 |
| `rateLimitMocking` | `src/services/rateLimitMocking.ts` | 处理速率限制头部的模拟 |
| `claudeAiLimits` | `src/services/claudeAiLimits.ts` | 实际的速率限制检测逻辑 |

### 环境变量依赖

| 变量 | 用途 |
|------|------|
| `USER_TYPE` | 必须为 `'ant'` 才能启用该命令 |

---

## 风险、边界与改进建议

### 当前风险

1. **功能不完整**: 命令被宣传可用（在错误消息中提示），但实际上是 stub 实现
2. **用户体验不一致**: Ant 员工看到提示可以使用 `/reset-limits`，但执行时命令不可用
3. **测试流程中断**: 开发者可能需要手动重启 Claude Code 来清除 mock 状态

### 边界情况

1. **并发访问**: 如果多个会话同时操作 mock 状态，可能存在竞态条件
2. **持久化状态**: mock 状态存储在内存中，重启应用会自动清除
3. **非交互式模式**: `resetLimitsNonInteractive` 也是 stub，非交互式场景下同样不可用

### 改进建议

#### 1. 完成命令实现

将 `src/commands/reset-limits/index.js` 从 stub 改为实际实现：

```javascript
// src/commands/reset-limits/index.js
import { clearMockHeaders } from '../../services/mockRateLimits.js'

const resetLimits = {
  type: 'local',
  name: 'reset-limits',
  description: 'Reset mock rate limits to normal state',
  isEnabled: () => process.env.USER_TYPE === 'ant',
  isHidden: true, // 内部命令，不在帮助中显示
  supportsNonInteractive: true,
  load: () => import('./reset-limits.js'),
}

export default resetLimits
export const resetLimitsNonInteractive = resetLimits
```

#### 2. 创建实际的命令实现文件

创建 `src/commands/reset-limits/reset-limits.ts`：

```typescript
import { clearMockHeaders } from '../../services/mockRateLimits.js'
import type { LocalCommandModule } from '../../types/command.js'

export const call: LocalCommandModule['call'] = async () => {
  clearMockHeaders()
  return { 
    type: 'text', 
    value: '✓ Mock rate limits have been reset. Real API limits will now be used.' 
  }
}
```

#### 3. 更新错误消息引用

在 `src/services/rateLimitMessages.ts` 中，确保错误消息中的提示与实际命令可用性一致。

#### 4. 添加测试覆盖

当前没有针对 `reset-limits` 的测试。建议添加：

```typescript
// src/commands/reset-limits/__tests__/reset-limits.test.ts
import { clearMockHeaders, setMockRateLimitScenario } from '../../../services/mockRateLimits.js'

describe('reset-limits command', () => {
  beforeEach(() => {
    // 设置一个 mock 场景
    setMockRateLimitScenario('session-limit-reached')
  })

  afterEach(() => {
    clearMockHeaders()
  })

  it('should clear mock headers when executed', async () => {
    // 验证 mock 状态已设置
    expect(isMockActive()).toBe(true)
    
    // 执行 reset-limits
    const result = await resetLimitsCommand.call()
    
    // 验证 mock 状态已清除
    expect(isMockActive()).toBe(false)
    expect(result.type).toBe('text')
    expect(result.value).toContain('reset')
  })
})
```

### 替代方案

由于 `reset-limits` 当前不可用，Ant 员工可以使用以下替代方法清除 mock 状态：

1. **使用 `/mock-limits clear`**: 这也会调用 `clearMockHeaders()`
2. **重启 Claude Code**: mock 状态存储在内存中，重启后会自动清除

### 总结

`reset-limits` 命令是一个设计用于 Anthropic 内部员工的工具，目的是快速清除速率限制模拟状态。然而，当前实现仅为 stub，功能未实际启用。建议要么完成实现，要么从用户界面中移除对该命令的引用，以避免混淆。

从代码结构来看，完成该命令的实现工作量较小，主要是：
1. 将 `index.js` 改为 TypeScript 并实现命令结构
2. 创建 `reset-limits.ts` 实现文件，调用 `clearMockHeaders()`
3. 添加简单的测试覆盖

这将改善 Anthropic 内部员工的开发体验，使其能够更方便地管理速率限制模拟状态。
