# useChromeExtensionNotification.tsx 深度研究文档

## 场景与职责

`useChromeExtensionNotification` 是一个启动通知 Hook，负责在 Claude Code 启动时检查并提示用户关于 "Claude in Chrome" 浏览器扩展的状态。该功能允许 Claude Code 与 Chrome 浏览器扩展通信，实现浏览器自动化操作。

主要职责：
1. 检测 Chrome 扩展是否已安装
2. 验证用户的订阅状态（Claude.ai 订阅者才能使用）
3. 根据启动参数（`--chrome` / `--no-chrome`）显示相应提示
4. 在 Homespace 环境中跳过扩展检测

## 功能点目的

### 1. 订阅验证
- Claude in Chrome 功能仅对 Claude.ai 订阅者开放
- 非订阅者会收到错误提示，引导订阅

### 2. 扩展安装检测
- 异步检测 Chrome 扩展是否已安装
- 未安装时显示安装指引
- 在 Homespace 环境中跳过检测（避免不必要的提示）

### 3. 启动参数处理
- `--chrome`: 强制启用 Claude in Chrome
- `--no-chrome`: 强制禁用
- 无参数: 默认启用，显示提示

### 4. 通知生命周期管理
- 使用 `useStartupNotification` 确保只显示一次
- 支持不同优先级的通知（immediate/low）
- 可配置超时时间

## 具体技术实现

### 关键流程

```
启动通知流程:
│
├─► 检查是否应该启用 Claude in Chrome:
│   └─ shouldEnableClaudeInChrome(chromeFlag)
│      ├─ --chrome → true
│      ├─ --no-chrome → false
│      └─ 无参数 → 默认配置
│
├─► 如果未启用，返回 null（不显示通知）
│
├─► 检查订阅状态:
│   └─ isClaudeAISubscriber()
│      ├─ 外部用户（external）且非订阅者 → 显示订阅错误
│      └─ 内部用户（ant）→ 跳过订阅检查
│
├─► 异步检查扩展安装状态:
│   └─ isChromeExtensionInstalled()
│      ├─ 已安装 → 继续后续检查
│      └─ 未安装且非 Homespace → 显示安装提示
│
└─► 根据 chromeFlag 状态显示相应提示:
    ├─ undefined（默认启用）→ 显示 "Claude in Chrome enabled"
    └─ 其他 → 不显示额外提示
```

### 核心数据结构

```typescript
// 启动通知返回类型
interface Notification {
  key: string;                    // 通知唯一标识
  text?: string;                  // 纯文本内容
  jsx?: React.ReactNode;          // JSX 内容（优先于 text）
  priority: 'immediate' | 'low';  // 优先级
  timeoutMs?: number;             // 超时时间（毫秒）
}

// Chrome Flag 类型
function getChromeFlag(): boolean | undefined {
  if (process.argv.includes('--chrome')) {
    return true
  }
  if (process.argv.includes('--no-chrome')) {
    return false
  }
  return undefined
}
```

### 关键代码路径

1. **Hook 入口**（lines 16-18）
   ```typescript
   export function useChromeExtensionNotification() {
     useStartupNotification(_temp)
   }
   ```
   使用 `useStartupNotification` 包装异步检查函数

2. **异步检查函数**（lines 19-49）
   ```typescript
   async function _temp(): Promise<Notification | null> {
     const chromeFlag = getChromeFlag()
     if (!shouldEnableClaudeInChrome(chromeFlag)) {
       return null
     }
     
     // 订阅检查（硬编码 external !== 'ant'）
     if (true && !isClaudeAISubscriber()) {
       return {
         key: "chrome-requires-subscription",
         jsx: <Text color="error">Claude in Chrome requires a claude.ai subscription</Text>,
         priority: "immediate",
         timeoutMs: 5000
       }
     }
     
     const installed = await isChromeExtensionInstalled()
     if (!installed && !isRunningOnHomespace()) {
       return {
         key: "chrome-extension-not-detected",
         jsx: <Text color="warning">Chrome extension not detected · https://claude.ai/chrome to install</Text>,
         priority: "immediate",
         timeoutMs: 3000
       }
     }
     
     if (chromeFlag === undefined) {
       return {
         key: "claude-in-chrome-default-enabled",
         text: "Claude in Chrome enabled · /chrome",
         priority: "low"
       }
     }
     
     return null
   }
   ```

3. **启动参数解析**（lines 7-15）
   - 检查 `process.argv` 中的 `--chrome` 和 `--no-chrome` 参数
   - 返回 `boolean | undefined`

## 依赖与外部交互

### 直接依赖模块

| 模块 | 用途 |
|------|------|
| `useStartupNotification.ts` | 启动通知基础 Hook（确保只执行一次） |
| `auth.ts` | 订阅状态检查（`isClaudeAISubscriber`） |
| `setup.ts` | Chrome 扩展检测和启用判断 |
| `envUtils.ts` | 环境检测（`isRunningOnHomespace`） |
| `ink.js` | Text 组件用于样式化通知 |

### 依赖函数详解

```typescript
// src/utils/auth.ts
isClaudeAISubscriber(): boolean
// 检查当前用户是否是 Claude.ai 订阅者

// src/utils/claudeInChrome/setup.ts
shouldEnableClaudeInChrome(chromeFlag?: boolean): boolean
// 根据 flag 和配置决定是否启用

isChromeExtensionInstalled(): Promise<boolean>
// 异步检测 Chrome 扩展是否安装

// src/utils/envUtils.ts
isRunningOnHomespace(): boolean
// 检测是否在 Homespace 环境运行
```

### 调用方

- `src/screens/REPL.tsx` - 主 REPL 界面，在启动时调用此 hook

## 风险、边界与改进建议

### 已知风险

1. **硬编码的用户类型检查**
   ```typescript
   if (true && !isClaudeAISubscriber())
   ```
   代码中硬编码了 `true`，原意可能是 `"external" !== 'ant'`，但这会导致所有用户都经过订阅检查

2. **异步检测延迟**
   - `isChromeExtensionInstalled()` 是异步的，可能在通知显示前有明显延迟
   - 没有加载状态指示

3. **扩展检测可靠性**
   - Chrome 扩展检测依赖于特定的通信机制，可能在某些环境下不可靠
   - 没有重试机制

### 边界情况

1. **Homespace 环境**
   - 在 Homespace 中跳过扩展检测，但订阅检查仍然执行
   - 这可能导致 Homespace 用户看到订阅错误但看不到扩展提示

2. **无参数启动**
   - 当 `chromeFlag === undefined` 时显示 "enabled" 提示
   - 但此时扩展可能并未安装，提示可能误导用户

3. **重复提示**
   - 虽然 `useStartupNotification` 确保每会话只显示一次
   - 但用户可能在多个会话中反复看到相同的提示

### 改进建议

1. **修复硬编码检查**
   ```typescript
   // 建议改为配置或环境变量
   const USER_TYPE = process.env.USER_TYPE || 'external'
   if (USER_TYPE !== 'ant' && !isClaudeAISubscriber())
   ```

2. **添加加载状态**
   ```typescript
   // 在检测期间显示加载提示
   { key: 'chrome-checking', text: 'Checking Chrome extension...', priority: 'low' }
   ```

3. **持久化用户选择**
   - 记录用户是否已看到扩展提示
   - 避免每次启动都显示相同的提示

4. **更智能的提示策略**
   ```typescript
   // 只在扩展状态变化时提示
   const lastKnownState = getConfig().chromeExtensionInstalled
   const currentState = await isChromeExtensionInstalled()
   if (lastKnownState !== currentState) {
     // 显示状态变化提示
   }
   ```

5. **错误处理增强**
   - 当前代码没有处理 `isChromeExtensionInstalled()` 可能的异常
   - 建议添加 try-catch 并显示友好的错误提示

6. **配置化提示内容**
   - 将提示文本提取到配置文件中
   - 便于本地化和其他客户端定制
