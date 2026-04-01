# src/commands/onboarding 目录研究报告

## 1. 场景与职责

### 1.1 目录定位

`src/commands/onboarding` 目录是 Claude Code CLI 的**用户引导命令模块**，负责处理新用户的首次使用引导流程。该目录在命令系统中作为一个内部命令（internal-only command）存在，主要用于 Anthropic 内部测试和开发环境。

### 1.2 核心职责

- **用户首次启动引导**：管理新用户的初始化设置流程（主题选择、OAuth 认证、安全提示等）
- **项目级引导**：引导用户在项目中创建 CLAUDE.md 文件、设置技能（skills）和钩子（hooks）
- **终端设置**：为不同终端配置快捷键（如 Shift+Enter 换行）
- **IDE 集成引导**：协助用户安装和配置 IDE 扩展（VS Code、JetBrains 等）
- **Chrome 扩展引导**：引导用户安装 Claude in Chrome 扩展

### 1.3 引导流程类型

| 引导类型 | 触发时机 | 主要功能 |
|---------|---------|---------|
| **Global Onboarding** | 首次启动 CLI | 主题选择、OAuth/API Key、安全提示、终端设置 |
| **Project Onboarding** | 进入新项目目录 | 创建 CLAUDE.md、设置技能/钩子 |
| **IDE Onboarding** | 检测到 IDE 环境 | IDE 扩展安装提示 |
| **Chrome Onboarding** | 首次使用 `/chrome` | Chrome 扩展安装引导 |

---

## 2. 功能点目的

### 2.1 当前目录文件分析

```
src/commands/onboarding/
└── index.js          # 引导命令入口（当前为 stub 实现）
```

**当前状态**：`index.js` 是一个**存根（stub）实现**，返回一个始终禁用的命令配置：

```javascript
export default { isEnabled: () => false, isHidden: true, name: 'stub' };
```

这表明 `/onboarding` 命令目前处于**禁用状态**，实际引导逻辑分散在其他模块中。

### 2.2 实际引导功能分布

由于 `onboarding/index.js` 是 stub，实际引导功能分布在以下模块：

| 功能模块 | 文件路径 | 职责 |
|---------|---------|------|
| **Global Onboarding UI** | `src/components/Onboarding.tsx` | 首次启动的交互式引导界面 |
| **Project Onboarding State** | `src/projectOnboardingState.ts` | 项目级引导状态管理 |
| **Terminal Setup** | `src/commands/terminalSetup/terminalSetup.tsx` | 终端快捷键配置 |
| **IDE Onboarding** | `src/components/IdeOnboardingDialog.tsx` | IDE 扩展引导 |
| **Chrome Onboarding** | `src/components/ClaudeInChromeOnboarding.tsx` | Chrome 扩展引导 |
| **Init Command** | `src/commands/init.ts` | `/init` 命令实现项目引导 |

### 2.3 各功能点详细说明

#### 2.3.1 Global Onboarding (`src/components/Onboarding.tsx`)

**引导步骤流程**：

1. **Preflight Step** (`preflight`): 环境预检（OAuth 启用时）
2. **Theme Selection** (`theme`): 主题选择（明暗模式）
3. **API Key Approval** (`api-key`): 自定义 API Key 审批（如存在）
4. **OAuth Flow** (`oauth`): Claude.ai OAuth 认证流程
5. **Security Notes** (`security`): 安全提示（AI 可能犯错、提示注入风险）
6. **Terminal Setup** (`terminal-setup`): 终端快捷键配置（条件触发）

**关键代码**：
```typescript
type StepId = 'preflight' | 'theme' | 'oauth' | 'api-key' | 'security' | 'terminal-setup';

// 步骤动态组装
const steps: OnboardingStep[] = [];
if (oauthEnabled) steps.push({ id: 'preflight', component: preflightStep });
steps.push({ id: 'theme', component: themeStep });
// ... 根据条件添加其他步骤
```

#### 2.3.2 Project Onboarding (`src/projectOnboardingState.ts`)

**引导步骤定义**：

```typescript
export type Step = {
  key: string;
  text: string;
  isComplete: boolean;
  isCompletable: boolean;
  isEnabled: boolean;
};

// 两个核心步骤
const steps = [
  {
    key: 'workspace',
    text: 'Ask Claude to create a new app or clone a repository',
    isComplete: false,
    isCompletable: true,
    isEnabled: isWorkspaceDirEmpty,  // 仅在空目录启用
  },
  {
    key: 'claudemd',
    text: 'Run /init to create a CLAUDE.md file with instructions for Claude',
    isComplete: hasClaudeMd,  // 已存在 CLAUDE.md 则标记完成
    isCompletable: true,
    isEnabled: !isWorkspaceDirEmpty,  // 非空目录启用
  },
];
```

**状态管理**：
- `hasCompletedProjectOnboarding`: 是否完成项目引导
- `projectOnboardingSeenCount`: 引导显示次数计数器（最多显示 4 次）
- `shouldShowProjectOnboarding()`: 基于 memoize 的显示决策函数

#### 2.3.3 Terminal Setup (`src/commands/terminalSetup/terminalSetup.tsx`)

**支持的终端类型**：

| 终端 | 配置内容 | 状态追踪字段 |
|-----|---------|-------------|
| Apple Terminal | Option 作为 Meta 键、视觉提示音 | `optionAsMetaKeyInstalled` |
| VS Code | Shift+Enter 发送 Escape+Return | `shiftEnterKeyBindingInstalled` |
| Cursor | Shift+Enter 发送 Escape+Return | `shiftEnterKeyBindingInstalled` |
| Windsurf | Shift+Enter 发送 Escape+Return | `shiftEnterKeyBindingInstalled` |
| Alacritty | Shift+Return 绑定 | `shiftEnterKeyBindingInstalled` |
| Zed | Shift+Enter 终端发送文本 | `shiftEnterKeyBindingInstalled` |

**原生支持 CSI u 协议的终端**（无需配置）：
- Ghostty
- Kitty
- iTerm2
- WezTerm
- Warp

#### 2.3.4 Init Command (`src/commands/init.ts`)

`/init` 命令是项目引导的核心，采用**分阶段提示工程**设计：

**Phase 1**: 询问用户需要设置的内容（CLAUDE.md 类型、技能/钩子选择）
**Phase 2**: 启动子代理探索代码库（读取 manifest、README、CI 配置等）
**Phase 3**: 通过 AskUserQuestion 收集代码无法获取的信息
**Phase 4-7**: 根据用户选择创建 CLAUDE.md、技能、钩子
**Phase 8**: 总结并提供后续优化建议

**特性开关**：
```typescript
const useNewInit = feature('NEW_INIT') && 
  (process.env.USER_TYPE === 'ant' || isEnvTruthy(process.env.CLAUDE_CODE_NEW_INIT));
```

---

## 3. 具体技术实现

### 3.1 数据结构

#### 3.1.1 全局配置类型 (`src/utils/config.ts`)

```typescript
export type GlobalConfig = {
  theme: ThemeSetting;
  hasCompletedOnboarding?: boolean;
  lastOnboardingVersion?: string;
  
  // IDE 引导状态
  hasIdeOnboardingBeenShown?: Record<string, boolean>;
  ideHintShownCount?: number;
  hasIdeAutoConnectDialogBeenShown?: boolean;
  
  // 终端设置状态
  shiftEnterKeyBindingInstalled?: boolean;
  optionAsMetaKeyInstalled?: boolean;
  
  // Chrome 引导状态
  hasCompletedClaudeInChromeOnboarding?: boolean;
  
  // ... 其他配置
};
```

#### 3.1.2 项目配置类型 (`src/utils/config.ts`)

```typescript
export type ProjectConfig = {
  hasCompletedProjectOnboarding?: boolean;
  projectOnboardingSeenCount: number;
  hasClaudeMdExternalIncludesApproved?: boolean;
  hasClaudeMdExternalIncludesWarningShown?: boolean;
  // ... 其他配置
};
```

#### 3.1.3 命令类型定义 (`src/types/command.ts`)

```typescript
export type CommandBase = {
  availability?: CommandAvailability[];
  description: string;
  isEnabled?: () => boolean;
  isHidden?: boolean;
  name: string;
  aliases?: string[];
  // ... 其他字段
};

export type Command = CommandBase &
  (PromptCommand | LocalCommand | LocalJSXCommand);
```

### 3.2 关键流程

#### 3.2.1 引导启动流程 (`src/interactiveHelpers.tsx`)

```typescript
export async function showSetupScreens(
  root: Root,
  permissionMode: PermissionMode,
  allowDangerouslySkipPermissions: boolean,
  commands?: Command[],
  claudeInChrome?: boolean,
  devChannels?: ChannelEntry[]
): Promise<boolean> {
  // 1. 检查是否需要显示全局引导
  if (!config.theme || !config.hasCompletedOnboarding) {
    const { Onboarding } = await import('./components/Onboarding.js');
    await showSetupDialog(root, done => 
      <Onboarding onDone={() => {
        completeOnboarding();
        void done();
      }} />
    );
  }
  
  // 2. 显示信任对话框（Trust Dialog）
  if (!checkHasTrustDialogAccepted()) {
    const { TrustDialog } = await import('./components/TrustDialog/TrustDialog.js');
    await showSetupDialog(root, done => 
      <TrustDialog commands={commands} onDone={done} />
    );
  }
  
  // 3. 其他引导对话框（MCP、CLAUDE.md 外部包含等）
  // ...
  
  // 4. Chrome 引导（如启用）
  if (claudeInChrome && !getGlobalConfig().hasCompletedClaudeInChromeOnboarding) {
    const { ClaudeInChromeOnboarding } = await import('./components/ClaudeInChromeOnboarding.js');
    await showSetupDialog(root, done => <ClaudeInChromeOnboarding onDone={done} />);
  }
}
```

#### 3.2.2 项目引导完成检测 (`src/projectOnboardingState.ts`)

```typescript
export function isProjectOnboardingComplete(): boolean {
  return getSteps()
    .filter(({ isCompletable, isEnabled }) => isCompletable && isEnabled)
    .every(({ isComplete }) => isComplete);
}

export function maybeMarkProjectOnboardingComplete(): void {
  // 短路检查：已缓存完成状态
  if (getCurrentProjectConfig().hasCompletedProjectOnboarding) {
    return;
  }
  
  if (isProjectOnboardingComplete()) {
    saveCurrentProjectConfig(current => ({
      ...current,
      hasCompletedProjectOnboarding: true,
    }));
  }
}
```

#### 3.2.3 终端设置流程 (`src/commands/terminalSetup/terminalSetup.tsx`)

```typescript
export async function setupTerminal(theme: ThemeName): Promise<string> {
  let result = '';
  switch (env.terminal) {
    case 'Apple_Terminal':
      result = await enableOptionAsMetaForTerminal(theme);
      break;
    case 'vscode':
      result = await installBindingsForVSCodeTerminal('VSCode', theme);
      break;
    // ... 其他终端
  }
  
  // 保存配置状态
  saveGlobalConfig(current => {
    if (['vscode', 'cursor', 'windsurf', 'alacritty', 'zed'].includes(env.terminal ?? '')) {
      return { ...current, shiftEnterKeyBindingInstalled: true };
    } else if (env.terminal === 'Apple_Terminal') {
      return { ...current, optionAsMetaKeyInstalled: true };
    }
    return current;
  });
  
  maybeMarkProjectOnboardingComplete();
  return result;
}
```

### 3.3 协议与接口

#### 3.3.1 终端检测协议

终端类型通过环境变量检测：

```typescript
// src/utils/env.ts
export const env = {
  terminal: process.env.TERM_PROGRAM || process.env.TERMINAL_EMULATOR || null,
  // ...
};
```

常见终端标识映射：
| 环境变量值 | 终端类型 |
|-----------|---------|
| `Apple_Terminal` | Terminal.app |
| `vscode` | VS Code 集成终端 |
| `cursor` | Cursor IDE 终端 |
| `iTerm.app` | iTerm2 |
| `ghostty` | Ghostty |

#### 3.3.2 VS Code Keybinding 配置格式

```typescript
type VSCodeKeybinding = {
  key: string;           // 如 "shift+enter"
  command: string;       // 如 "workbench.action.terminal.sendSequence"
  args: { text: string }; // 如 "\u001b\r" (Escape + Return)
  when: string;          // 如 "terminalFocus"
};
```

---

## 4. 关键代码路径与文件引用

### 4.1 核心文件依赖图

```
src/commands/onboarding/index.js (stub)
    ↑
src/commands.ts ─────────────────────────┐
    │                                    │
    ├── INTERNAL_ONLY_COMMANDS           │
    │   └── onboarding (line 243)        │
    │                                    │
    └── COMMANDS()                       │
        └── (不包含 onboarding)          │
                                         │
src/interactiveHelpers.tsx ◄─────────────┘
    ├── showSetupScreens()
    │   ├── Onboarding.tsx (全局引导)
    │   ├── TrustDialog (信任对话框)
    │   └── ClaudeInChromeOnboarding.tsx
    │
    └── completeOnboarding()
        └── saveGlobalConfig({ hasCompletedOnboarding: true })

src/projectOnboardingState.ts
    ├── getSteps()
    ├── isProjectOnboardingComplete()
    ├── maybeMarkProjectOnboardingComplete()
    ├── shouldShowProjectOnboarding()
    └── incrementProjectOnboardingSeenCount()

src/components/LogoV2/LogoV2.tsx
    ├── shouldShowProjectOnboarding()
    ├── getSteps()
    ├── incrementProjectOnboardingSeenCount()
    └── createProjectOnboardingFeed()

src/commands/init.ts
    └── maybeMarkProjectOnboardingComplete()

src/commands/terminalSetup/terminalSetup.tsx
    ├── shouldOfferTerminalSetup()
    ├── setupTerminal()
    └── maybeMarkProjectOnboardingComplete()

src/screens/REPL.tsx
    └── maybeMarkProjectOnboardingComplete() (用户发送消息时)
```

### 4.2 关键代码位置索引

| 功能 | 文件 | 行号/区域 |
|-----|------|----------|
| Onboarding 组件 | `src/components/Onboarding.tsx` | 1-244 |
| IDE Onboarding Dialog | `src/components/IdeOnboardingDialog.tsx` | 1-167 |
| Chrome Onboarding | `src/components/ClaudeInChromeOnboarding.tsx` | 1-121 |
| Project Onboarding State | `src/projectOnboardingState.ts` | 1-83 |
| Terminal Setup | `src/commands/terminalSetup/terminalSetup.tsx` | 1-531 |
| Init Command | `src/commands/init.ts` | 1-256 |
| showSetupScreens | `src/interactiveHelpers.tsx` | 104-298 |
| completeOnboarding | `src/interactiveHelpers.tsx` | 32-38 |
| LogoV2 组件 | `src/components/LogoV2/LogoV2.tsx` | 1-543 |
| Feed Configs | `src/components/LogoV2/feedConfigs.tsx` | 1-92 |
| Global Config 类型 | `src/utils/config.ts` | 183-400+ |
| Project Config 类型 | `src/utils/config.ts` | 76-136 |
| Command 类型 | `src/types/command.ts` | 1-216 |

---

## 5. 依赖与外部交互

### 5.1 内部依赖

#### 5.1.1 核心依赖模块

| 模块 | 用途 |
|-----|------|
| `src/utils/config.ts` | 全局/项目配置读写 |
| `src/bootstrap/state.ts` | 应用状态管理 |
| `src/ink.ts` | 终端 UI 渲染（Ink 库封装） |
| `src/keybindings/useKeybinding.ts` | 键盘快捷键处理 |
| `src/services/analytics/index.ts` | 分析事件上报 |

#### 5.1.2 配置存储位置

```typescript
// 全局配置
~/.claude/config.json

// 项目配置
<project-root>/.claude/config.json
```

### 5.2 外部交互

#### 5.2.1 终端系统集成

| 终端 | 配置文件路径 | 修改方式 |
|-----|-------------|---------|
| Apple Terminal | `~/Library/Preferences/com.apple.Terminal.plist` | `defaults` + `PlistBuddy` |
| VS Code | `~/Library/Application Support/Code/User/keybindings.json` | JSON 文件读写 |
| Cursor | `~/Library/Application Support/Cursor/User/keybindings.json` | JSON 文件读写 |
| Alacritty | `~/.config/alacritty/alacritty.toml` | TOML 文件追加 |
| Zed | `~/.config/zed/keymap.json` | JSON 文件读写 |

#### 5.2.2 OAuth 认证

```typescript
// OAuth 配置来源
import { getOauthConfig } from './constants/oauth.js';

// OAuth 令牌管理
import { getClaudeAIOAuthTokens } from './utils/auth.js';
```

#### 5.2.3 分析事件

```typescript
// 引导相关事件
'tengu_began_setup'           // 开始设置
'tengu_onboarding_step'       // 进入某一步骤
'tengu_claude_in_chrome_onboarding_shown'  // Chrome 引导显示
```

---

## 6. 风险、边界与改进建议

### 6.1 当前风险

#### 6.1.1 Stub 实现风险

**问题**：`src/commands/onboarding/index.js` 是一个始终禁用的 stub，但仍在 `INTERNAL_ONLY_COMMANDS` 中被引用。

**影响**：
- 代码维护者可能误以为存在可用的 `/onboarding` 命令
- 实际引导逻辑分散在多个文件中，增加了理解成本

**建议**：
- 添加 JSDoc 注释说明 stub 原因
- 或考虑完全移除该文件，将引用改为显式的 null

#### 6.1.2 状态管理分散

**问题**：引导状态分散在 `GlobalConfig` 和 `ProjectConfig` 中，缺乏统一的状态机。

**影响**：
- 新增引导类型时需要修改多处配置类型定义
- 引导完成逻辑（`maybeMarkProjectOnboardingComplete`）在多个文件中被调用，可能导致竞态条件

#### 6.1.3 终端检测依赖环境变量

**问题**：终端类型检测依赖 `TERM_PROGRAM` 等环境变量，在某些环境（如远程 SSH、容器）中可能不准确。

**代码**：
```typescript
// src/utils/env.ts
terminal: process.env.TERM_PROGRAM || process.env.TERMINAL_EMULATOR || null
```

**影响**：
- 终端设置可能在不支持的终端上被错误地提供
- 或反之，支持的终端被误判为不支持

### 6.2 边界情况

#### 6.2.1 项目引导显示次数限制

```typescript
// src/projectOnboardingState.ts
export const shouldShowProjectOnboarding = memoize((): boolean => {
  if (
    projectConfig.hasCompletedProjectOnboarding ||
    projectConfig.projectOnboardingSeenCount >= 4 ||  // 最多 4 次
    process.env.IS_DEMO
  ) {
    return false;
  }
  return !isProjectOnboardingComplete();
});
```

**边界**：当用户反复启动 CLI 但不完成引导时，第 5 次及以后将不再显示引导。

#### 6.2.2 VS Code Remote SSH 检测

```typescript
function isVSCodeRemoteSSH(): boolean {
  const askpassMain = process.env.VSCODE_GIT_ASKPASS_MAIN ?? '';
  const path = process.env.PATH ?? '';
  return askpassMain.includes('.vscode-server') || 
         path.includes('.vscode-server') ||
         // ... 其他检测
}
```

**边界**：如果环境变量被修改或清理，检测可能失效，导致在远程会话中错误地尝试修改本地配置。

#### 6.2.3 配置迁移

**问题**：配置字段随版本演进，存在多个 deprecated 字段。

**示例**：
```typescript
// @deprecated Use settings.apiKeyHelper instead.
apiKeyHelper?: string

// @deprecated Use settings.env instead.
env: { [key: string]: string }
```

### 6.3 改进建议

#### 6.3.1 架构层面

1. **统一引导状态机**
   - 建议创建 `src/onboarding/stateMachine.ts`，统一管理所有引导状态
   - 定义清晰的引导类型优先级和互斥规则

2. **模块化引导步骤**
   - 将 `Onboarding.tsx` 中的硬编码步骤改为可插拔的 step provider 模式
   - 便于新增引导步骤（如未来可能的企业版引导）

3. **配置版本控制**
   - 为配置添加 schema 版本号，便于自动迁移
   - 使用 Zod 等库进行配置验证

#### 6.3.2 代码层面

1. **完善 Stub 注释**

```javascript
// src/commands/onboarding/index.js
/**
 * @fileoverview Stub implementation for /onboarding command.
 * 
 * The actual onboarding logic is distributed across:
 * - src/components/Onboarding.tsx (global onboarding UI)
 * - src/projectOnboardingState.ts (project onboarding state)
 * - src/interactiveHelpers.tsx#showSetupScreens (orchestration)
 * 
 * This command is kept as internal-only for potential future use.
 * @see https://github.com/anthropic/claude-code/issues/XXX
 */
export default { isEnabled: () => false, isHidden: true, name: 'stub' };
```

2. **增强终端检测鲁棒性**

```typescript
// 建议增加更多检测维度
function detectTerminal(): TerminalType {
  // 1. 环境变量检测
  const envTerm = process.env.TERM_PROGRAM;
  
  // 2. 进程树检测（父进程名）
  const parentProcess = getParentProcessName();
  
  // 3. 特定功能检测（如 CSI u 支持探测）
  const supportsCSIu = probeCSIuSupport();
  
  // 综合判断
  return resolveTerminalType({ envTerm, parentProcess, supportsCSIu });
}
```

3. **引导完成回调标准化**

```typescript
// 建议统一引导完成通知接口
interface OnboardingCompletionListener {
  onGlobalOnboardingComplete(): void;
  onProjectOnboardingComplete(): void;
  onIdeOnboardingComplete(ideType: IdeType): void;
}

// 替代当前分散的 maybeMarkProjectOnboardingComplete() 调用
```

#### 6.3.3 测试层面

1. **引导流程 E2E 测试**
   - 模拟首次启动场景，验证完整引导流程
   - 测试中断和恢复场景

2. **配置迁移测试**
   - 验证旧版本配置能正确迁移到新版本
   - 测试损坏配置的恢复机制

3. **终端兼容性矩阵**
   - 建立支持的终端版本矩阵
   - 自动化测试关键终端的配置修改

---

## 7. 附录

### 7.1 相关文档链接

- [Ink - React for CLIs](https://github.com/vadimdemedes/ink)
- [VS Code Keybindings](https://code.visualstudio.com/docs/getstarted/keybindings)
- [Alacritty Configuration](https://alacritty.org/config-alacritty.html)

### 7.2 术语表

| 术语 | 解释 |
|-----|------|
| **CSI u** | Control Sequence Introducer - 一种终端键盘协议，支持更丰富的按键编码 |
| **Stub** | 占位实现，通常用于预留接口位置 |
| **OAuth** | Open Authorization - 开放授权协议，用于第三方登录 |
| **CLAUDE.md** | 项目级 AI 指令文件，类似 Cursor 的 .cursorrules |
| **Skill** | Claude Code 的可复用工作流，可通过 `/skill-name` 调用 |
| **Hook** | 工具事件钩子，在特定工具操作前后自动执行 |

---

*研究完成时间：2026-03-31*
*研究范围：src/commands/onboarding 及其相关依赖*
