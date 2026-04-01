# Research: src/commands/stickers

## 场景与职责

`stickers` 命令是 Claude Code CLI 中的一个本地命令（local command），其核心职责是为用户提供一个便捷的入口，用于订购 Claude Code 官方贴纸（Stickers）。该命令通过打开系统默认浏览器访问指定的贴纸订购页面，实现品牌推广与用户互动的功能。

该命令属于"非关键业务"命令，主要用途包括：
- 品牌宣传：引导用户获取 Claude Code 实体周边
- 用户互动：作为彩蛋/趣味功能增强用户粘性
- 社区建设：通过实体贴纸促进用户与产品的情感连接

## 功能点目的

### 1. 核心功能
- **打开浏览器访问贴纸页面**：调用系统浏览器打开 `https://www.stickermule.com/claudecode`
- **跨平台支持**：支持 Windows、macOS、Linux 三大主流平台
- **失败回退**：当浏览器打开失败时，向用户显示完整的 URL 以便手动访问

### 2. 命令属性
| 属性 | 值 | 说明 |
|------|-----|------|
| type | 'local' | 本地执行命令，不经过模型处理 |
| name | 'stickers' | 命令名称 |
| description | 'Order Claude Code stickers' | 命令描述 |
| supportsNonInteractive | false | 不支持非交互式会话 |
| isHidden | undefined (默认false) | 在帮助和自动补全中可见 |

### 3. 安全与可用性分类
- **REMOTE_SAFE_COMMANDS**: 该命令被标记为远程模式安全命令（见 `src/commands.ts:635`），可在 `--remote` 模式下使用
- **非敏感命令**: 不涉及用户数据、文件系统操作或敏感信息

## 具体技术实现

### 关键流程

```
用户输入 /stickers
    ↓
命令解析器匹配到 stickers 命令
    ↓
调用 stickers.ts 中的 call() 函数
    ↓
定义目标 URL: https://www.stickermule.com/claudecode
    ↓
调用 openBrowser(url) 打开系统浏览器
    ↓
返回 LocalCommandResult 给前端显示
```

### 数据结构

#### LocalCommandResult (返回类型)
```typescript
type LocalCommandResult =
  | { type: 'text'; value: string }
  | { type: 'compact'; compactionResult: CompactionResult; displayText?: string }
  | { type: 'skip' }
```

`stickers` 命令使用第一种变体：`{ type: 'text'; value: string }`

#### Command 类型定义
```typescript
type LocalCommand = {
  type: 'local'
  supportsNonInteractive: boolean
  load: () => Promise<LocalCommandModule>
}
```

### 协议与接口

#### 1. 命令注册协议
命令通过 `index.ts` 导出符合 `Command` 类型的对象：

```typescript
const stickers = {
  type: 'local',
  name: 'stickers',
  description: 'Order Claude Code stickers',
  supportsNonInteractive: false,
  load: () => import('./stickers.js'),  // 懒加载
} satisfies Command
```

#### 2. 浏览器打开协议
`openBrowser(url: string): Promise<boolean>` 函数实现跨平台浏览器调用：

| 平台 | 实现方式 |
|------|----------|
| Windows | `rundll32 url,OpenURL <url>` 或 `%BROWSER%` 环境变量 |
| macOS | `open <url>` 或 `$BROWSER` 环境变量 |
| Linux | `xdg-open <url>` 或 `$BROWSER` 环境变量 |

#### 3. URL 验证协议
`validateUrl(url: string)` 函数执行以下验证：
- URL 格式合法性（通过 `new URL()` 构造函数）
- 协议白名单：仅允许 `http:` 和 `https:`

### 关键代码路径

#### 文件 1: src/commands/stickers/index.ts
```typescript
import type { Command } from '../../commands.js'

const stickers = {
  type: 'local',
  name: 'stickers',
  description: 'Order Claude Code stickers',
  supportsNonInteractive: false,
  load: () => import('./stickers.js'),
} satisfies Command

export default stickers
```

**职责**: 命令元数据定义与懒加载配置

#### 文件 2: src/commands/stickers/stickers.ts
```typescript
import type { LocalCommandResult } from '../../types/command.js'
import { openBrowser } from '../../utils/browser.js'

export async function call(): Promise<LocalCommandResult> {
  const url = 'https://www.stickermule.com/claudecode'
  const success = await openBrowser(url)

  if (success) {
    return { type: 'text', value: 'Opening sticker page in browser…' }
  } else {
    return {
      type: 'text',
      value: `Failed to open browser. Visit: ${url}`,
    }
  }
}
```

**职责**: 命令执行逻辑实现

#### 文件 3: src/utils/browser.ts (依赖)
```typescript
export async function openBrowser(url: string): Promise<boolean> {
  try {
    validateUrl(url)
    const browserEnv = process.env.BROWSER
    const platform = process.platform

    if (platform === 'win32') {
      if (browserEnv) {
        const { code } = await execFileNoThrow(browserEnv, [`"${url}"`])
        return code === 0
      }
      const { code } = await execFileNoThrow('rundll32', ['url,OpenURL', url])
      return code === 0
    } else {
      const command = browserEnv || (platform === 'darwin' ? 'open' : 'xdg-open')
      const { code } = await execFileNoThrow(command, [url])
      return code === 0
    }
  } catch (_) {
    return false
  }
}
```

**职责**: 跨平台浏览器调用实现

#### 文件 4: src/commands.ts (调用方)
命令在全局命令表中注册：
```typescript
import stickers from './commands/stickers/index.js'
// ...
const COMMANDS = memoize((): Command[] => [
  // ...
  stickers,
  // ...
])
```

并被标记为远程安全命令：
```typescript
export const REMOTE_SAFE_COMMANDS: Set<Command> = new Set([
  // ...
  stickers,
  // ...
])
```

## 依赖与外部交互

### 内部依赖

| 依赖文件 | 用途 |
|----------|------|
| `src/types/command.ts` | `LocalCommandResult` 类型定义 |
| `src/utils/browser.ts` | `openBrowser()` 浏览器打开功能 |
| `src/commands.ts` | 命令注册与全局命令表管理 |

### 外部依赖

| 依赖 | 类型 | 说明 |
|------|------|------|
| `https://www.stickermule.com/claudecode` | 外部 URL | 贴纸订购页面，硬编码在代码中 |
| `process.env.BROWSER` | 环境变量 | 可选，用于自定义浏览器路径 |
| `process.platform` | Node.js API | 检测操作系统平台 |

### 依赖模块详细分析

#### browser.ts 模块
- **功能**: 提供 `openPath()` 和 `openBrowser()` 两个核心函数
- **安全特性**: URL 协议白名单验证（仅 http/https）
- **错误处理**: 所有异常捕获后返回 `false`，不向上抛出
- **底层实现**: 基于 `execa` 库的 `execFileNoThrow()` 函数

#### execFileNoThrow.ts 模块
- **功能**: 封装子进程执行，提供永不抛错的 Promise 接口
- **超时设置**: 默认 10 分钟超时
- **跨平台**: 使用 `execa` 处理 Windows bat/cmd 兼容性

## 风险、边界与改进建议

### 当前风险

#### 1. 外部 URL 硬编码风险
**问题**: URL `https://www.stickermule.com/claudecode` 硬编码在代码中，若该链接失效或域名变更，功能将中断。

**影响**: 低（非核心功能）

**建议**: 
- 考虑将 URL 配置化，或添加域名可用性检测
- 添加重定向跟踪，处理 301/302 情况

#### 2. 浏览器打开失败无详细诊断
**问题**: `openBrowser()` 失败时仅返回 `false`，不区分失败原因（URL 无效、命令不存在、权限不足等）。

**影响**: 低

**建议**: 
- 返回更详细的错误码，帮助用户排查问题
- 记录调试日志到 `logForDebugging()`

#### 3. URL 验证与打开分离
**问题**: `stickers.ts` 中的 URL 是硬编码的合法 URL，但 `openBrowser()` 仍会执行验证，存在轻微冗余。

**影响**: 极低

### 边界情况

#### 1. 平台兼容性边界
- **Windows**: 依赖 `rundll32 url.dll,OpenURL`，在某些精简版 Windows 上可能不存在
- **Linux**: 依赖 `xdg-open`，在无桌面环境的 headless 服务器上会失败
- **WSL**: 可能无法正确打开 Windows 宿主浏览器

#### 2. 环境变量边界
- `BROWSER` 环境变量若设置为无效路径，将导致打开失败
- 环境变量值若包含恶意命令，可能引发安全问题（但 `execa` 的数组参数模式已防止注入）

#### 3. 网络边界
- 命令本身不检测网络连通性
- 浏览器打开成功不代表页面可访问

### 改进建议

#### 1. 功能增强
```typescript
// 建议：添加 URL 预检功能
async function checkUrlAccessible(url: string): Promise<boolean> {
  try {
    const response = await fetch(url, { method: 'HEAD', signal: AbortSignal.timeout(5000) })
    return response.ok
  } catch {
    return false
  }
}
```

#### 2. 错误信息优化
```typescript
// 当前实现
return { type: 'text', value: `Failed to open browser. Visit: ${url}` }

// 建议：根据失败原因提供不同提示
if (platform === 'linux' && !await commandExists('xdg-open')) {
  return { type: 'text', value: 'xdg-open not found. Please install xdg-utils or visit: ${url}' }
}
```

#### 3. 配置化 URL
```typescript
// 建议：从配置或环境变量读取 URL
const STICKER_URL = process.env.CLAUDE_STICKER_URL || 'https://www.stickermule.com/claudecode'
```

#### 4. 遥测与监控
- 添加成功/失败率指标收集
- 记录平台分布数据，优化跨平台支持

#### 5. 测试覆盖
当前未发现针对 `stickers` 命令的单元测试或集成测试。建议添加：
- `openBrowser()` 的 mock 测试
- 各平台命令行调用的参数验证测试
- URL 验证边界测试（非法协议、畸形 URL 等）

### 相关文件清单

| 文件路径 | 类型 | 说明 |
|----------|------|------|
| `src/commands/stickers/index.ts` | 实现 | 命令元数据定义 |
| `src/commands/stickers/stickers.ts` | 实现 | 命令执行逻辑 |
| `src/utils/browser.ts` | 依赖 | 浏览器打开工具 |
| `src/utils/execFileNoThrow.ts` | 依赖 | 子进程执行封装 |
| `src/types/command.ts` | 类型 | 命令类型定义 |
| `src/commands.ts` | 调用方 | 全局命令注册表 |

---

*研究完成时间: 2026-03-31*
*研究范围: src/commands/stickers 及其直接依赖*
