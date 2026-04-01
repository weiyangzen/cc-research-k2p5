# ComputerUseApproval 组件研究文档

## 1. 场景与职责

### 1.1 功能定位

`ComputerUseApproval` 是 Claude Code CLI 中用于 **Computer Use (Chicago MCP)** 功能的权限审批 UI 组件。它是用户与 Computer Use 系统交互的关键入口，负责：

1. **macOS 系统权限检查与引导** - 当 Accessibility 或 Screen Recording 权限未授予时，引导用户前往系统设置
2. **应用控制权限审批** - 展示 Claude 请求控制的应用列表，允许用户选择性地授权
3. **会话级权限管理** - 管理当前会话中允许控制的应用集合及特殊权限标志（剪贴板、系统快捷键等）

### 1.2 使用场景

- **首次使用 Computer Use**：检查并引导用户授予 macOS 系统级权限
- **每次工具调用前**：当模型尝试控制新应用时，展示权限请求对话框
- **会话恢复**：跨会话保持已授权的应用列表（但不持久化存储）

### 1.3 与整体架构的关系

```
┌─────────────────────────────────────────────────────────────────┐
│                     Claude Code CLI                              │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────────┐    ┌─────────────────────────────────────┐ │
│  │  @ant/computer- │    │  src/utils/computerUse/             │ │
│  │  use-mcp        │◄──►│  - wrapper.tsx (调用方)             │ │
│  │  (外部包)       │    │  - hostAdapter.ts                   │ │
│  └─────────────────┘    │  - executor.ts                      │ │
│           ▲             └─────────────────────────────────────┘ │
│           │                          │                          │
│           │ onPermissionRequest      │ setToolJSX               │
│           │                          ▼                          │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  src/components/permissions/ComputerUseApproval/         │   │
│  │  - ComputerUseApproval.tsx (本组件)                      │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 功能点目的

### 2.1 双面板设计

组件采用**条件渲染**策略，根据 `request.tccState` 存在与否决定显示内容：

| 面板 | 触发条件 | 目的 |
|------|----------|------|
| `ComputerUseTccPanel` | `tccState` 存在且权限缺失 | 处理 macOS TCC (Transparency, Consent, and Control) 权限问题 |
| `ComputerUseAppListPanel` | `tccState` 不存在或权限已授予 | 处理应用级别的控制权限审批 |

### 2.2 TCC 权限面板 (`ComputerUseTccPanel`)

**目的**：解决 macOS 系统级权限门槛

**功能**：
- 检测 Accessibility 权限状态
- 检测 Screen Recording 权限状态
- 提供快捷打开系统设置的选项
- 支持"重试"流程

**交互选项**：
- `open_accessibility` - 打开系统设置 → 辅助功能
- `open_screen_recording` - 打开系统设置 → 屏幕录制
- `retry` - 重新检查权限状态

### 2.3 应用列表面板 (`ComputerUseAppListPanel`)

**目的**：实现细粒度的应用控制权限管理

**功能**：
- 展示请求控制的应用列表（含已安装/未安装状态）
- 标记已授权的应用（避免重复询问）
- **Sentinel 警告**：对高风险应用（Shell、文件系统、系统设置）显示警告
- 管理特殊权限标志（剪贴板读写、系统快捷键）
- 显示将被隐藏的其他应用数量

**交互选项**：
- `allow_all` - 允许控制所有选中的应用（当前会话有效）
- `deny` - 拒绝并告知 Claude 如何改进

---

## 3. 具体技术实现

### 3.1 核心数据结构

#### 3.1.1 组件 Props

```typescript
type ComputerUseApprovalProps = {
  request: CuPermissionRequest;    // 来自 @ant/computer-use-mcp 的权限请求
  onDone: (response: CuPermissionResponse) => void;  // 完成回调
};
```

#### 3.1.2 请求数据结构 (`CuPermissionRequest`)

```typescript
interface CuPermissionRequest {
  // TCC 状态（可选，仅在权限缺失时存在）
  tccState?: {
    accessibility: boolean;      // 辅助功能权限状态
    screenRecording: boolean;    // 屏幕录制权限状态
  };
  
  // 应用列表
  apps: Array<{
    requestedName: string;       // 请求的应用名称
    resolved?: {                 // 解析后的应用信息（已安装时存在）
      bundleId: string;
      displayName: string;
    };
    alreadyGranted: boolean;     // 是否已在当前会话授权
  }>;
  
  // 特殊权限标志请求
  requestedFlags: {
    clipboardRead: boolean;
    clipboardWrite: boolean;
    systemKeyCombos: boolean;
  };
  
  // 将被隐藏的其他应用
  willHide?: Array<{ displayName: string; bundleId: string }>;
  
  // 请求原因（模型提供的说明）
  reason?: string;
}
```

#### 3.1.3 响应数据结构 (`CuPermissionResponse`)

```typescript
interface CuPermissionResponse {
  granted: Array<{
    bundleId: string;
    displayName: string;
    grantedAt: number;  // 时间戳
  }>;
  denied: Array<{
    bundleId: string;
    reason: 'user_denied' | 'not_installed';
  }>;
  flags: {
    clipboardRead: boolean;
    clipboardWrite: boolean;
    systemKeyCombos: boolean;
  };
}

// 默认拒绝响应
const DENY_ALL_RESPONSE: CuPermissionResponse = {
  granted: [],
  denied: [],
  flags: DEFAULT_GRANT_FLAGS  // 全部 false
};
```

### 3.2 关键流程

#### 3.2.1 权限检查与渲染分流

```
ComputerUseApproval(request, onDone)
    │
    ▼
request.tccState 存在?
    │
    ├── 是 ──► ComputerUseTccPanel ──► 系统设置引导
    │
    └── 否 ──► ComputerUseAppListPanel ──► 应用授权界面
```

#### 3.2.2 TCC 面板交互流程

```
用户选择选项
    │
    ├── "Open System Settings → Accessibility"
    │   └── execFileNoThrow("open", ["x-apple.systempreferences:..."])
    │
    ├── "Open System Settings → Screen Recording"
    │   └── execFileNoThrow("open", ["x-apple.systempreferences:..."])
    │
    └── "Try again"
        └── onDone(DENY_ALL_RESPONSE)  // 重新检查
```

#### 3.2.3 应用列表面板交互流程

```
初始化
    │
    ▼
checked = new Set(未授权但已安装的应用 bundleId)
    │
    ▼
渲染应用列表
    │
    ├── 已安装 + 未授权 ──► 可选中（默认选中）
    ├── 已安装 + 已授权 ──► 显示 "(already granted)"
    └── 未安装 ──► 显示 "(not installed)"
    │
    ▼
用户选择 "Allow for this session" / "Deny"
    │
    ▼
构建响应
    ├── granted: 选中的已安装应用
    ├── denied: 未选中的应用（标记原因）
    └── flags: 根据 requestedFlagKeys 设置
```

### 3.3 Sentinel 警告机制

针对高风险应用类型显示警告提示：

```typescript
const SENTINEL_WARNING: Record<NonNullable<ReturnType<typeof getSentinelCategory>>, string> = {
  shell: 'equivalent to shell access',           // 终端类应用
  filesystem: 'can read/write any file',         // 文件管理器
  system_settings: 'can change system settings'  // 系统设置
};

// 通过 getSentinelCategory(bundleId) 检测应用类型
// 在应用名称下方显示警告图标和说明
```

### 3.4 状态管理

组件本身**无持久化状态**，所有状态通过回调传递：

| 状态类型 | 管理方式 | 说明 |
|----------|----------|------|
| 选中的应用 | `useState(() => new Set(...))` | 初始化时计算，不持久化 |
| 权限标志 | 从 `request.requestedFlags` 派生 | 只读，响应时回传 |
| TCC 状态 | 从 `request.tccState` 读取 | 只读，由外部包检测 |

---

## 4. 关键代码路径与文件引用

### 4.1 组件文件

| 文件路径 | 说明 |
|----------|------|
| `src/components/permissions/ComputerUseApproval/ComputerUseApproval.tsx` | 主组件实现（441行） |

### 4.2 调用方文件

| 文件路径 | 职责 |
|----------|------|
| `src/utils/computerUse/wrapper.tsx` | 包装器，通过 `runPermissionDialog` 调用组件 |
| `src/utils/computerUse/hostAdapter.ts` | 提供 `onPermissionRequest` 回调 |

### 4.3 依赖文件

| 文件路径 | 用途 |
|----------|------|
| `src/components/CustomSelect/select.tsx` | 选择器组件 (`Select`) |
| `src/components/design-system/Dialog.tsx` | 对话框容器 (`Dialog`) |
| `src/utils/execFileNoThrow.ts` | 执行 `open` 命令打开系统设置 |
| `src/utils/stringUtils.ts` | `plural()` 函数用于数量显示 |

### 4.4 外部依赖

| 包名 | 用途 |
|------|------|
| `@ant/computer-use-mcp/sentinelApps` | `getSentinelCategory()` 检测应用风险等级 |
| `@ant/computer-use-mcp/types` | 类型定义 (`CuPermissionRequest`, `CuPermissionResponse`, `DEFAULT_GRANT_FLAGS`) |
| `figures` | 终端图标（✓, ✗, ○, ●, ⚠） |
| `react` | React 运行时（含 Compiler 优化） |

### 4.5 关键代码片段

#### 4.5.1 主入口 - 双面板分发

```typescript
// ComputerUseApproval.tsx:30-46
export function ComputerUseApproval(t0) {
  const $ = _c(3);
  const { request, onDone } = t0;
  let t1;
  if ($[0] !== onDone || $[1] !== request) {
    t1 = request.tccState 
      ? <ComputerUseTccPanel tccState={request.tccState} onDone={() => onDone(DENY_ALL_RESPONSE)} />
      : <ComputerUseAppListPanel request={request} onDone={onDone} />;
    // ... memoization
  }
  return t1;
}
```

#### 4.5.2 TCC 面板 - 系统设置打开

```typescript
// ComputerUseApproval.tsx:106-127
const onChange = (value: TccOption) => {
  switch (value) {
    case "open_accessibility":
      execFileNoThrow("open", ["x-apple.systempreferences:com.apple.preference.security?Privacy_Accessibility"], {
        useCwd: false
      });
      return;
    case "open_screen_recording":
      execFileNoThrow("open", ["x-apple.systempreferences:com.apple.preference.security?Privacy_ScreenCapture"], {
        useCwd: false
      });
      return;
    case "retry":
      onDone();
      return;
  }
};
```

#### 4.5.3 应用列表 - 响应构建

```typescript
// ComputerUseApproval.tsx:282-303
const respond = (allow: boolean) => {
  if (!allow) {
    onDone(DENY_ALL_RESPONSE);
    return;
  }
  const now = Date.now();
  const granted = request.apps.flatMap(a => 
    a.resolved && checked.has(a.resolved.bundleId) 
      ? [{ bundleId: a.resolved.bundleId, displayName: a.resolved.displayName, grantedAt: now }]
      : []
  );
  const denied = request.apps
    .filter(a => !a.resolved || !checked.has(a.resolved.bundleId))
    .map(a => ({ bundleId: a.resolved?.bundleId ?? a.requestedName, reason: a.resolved ? "user_denied" : "not_installed" }));
  const flags = { ...DEFAULT_GRANT_FLAGS, ...Object.fromEntries(requestedFlagKeys.map(k => [k, true])) };
  onDone({ granted, denied, flags });
};
```

#### 4.5.4 包装器调用 - 对话框渲染

```typescript
// src/utils/computerUse/wrapper.tsx:296-335
async function runPermissionDialog(req: CuPermissionRequest): Promise<CuPermissionResponse> {
  const context = tuc();
  const setToolJSX = context.setToolJSX;
  if (!setToolJSX) {
    return { granted: [], denied: [], flags: DEFAULT_GRANT_FLAGS };
  }
  try {
    return await new Promise<CuPermissionResponse>((resolve, reject) => {
      const signal = context.abortController.signal;
      if (signal.aborted) {
        reject(new Error('Computer Use permission dialog aborted'));
        return;
      }
      const onAbort = (): void => {
        signal.removeEventListener('abort', onAbort);
        reject(new Error('Computer Use permission dialog aborted'));
      };
      signal.addEventListener('abort', onAbort);
      setToolJSX({
        jsx: React.createElement(ComputerUseApproval, {
          request: req,
          onDone: (resp: CuPermissionResponse) => {
            signal.removeEventListener('abort', onAbort);
            resolve(resp);
          }
        }),
        shouldHidePromptInput: true
      });
    });
  } finally {
    setToolJSX(null);
  }
}
```

---

## 5. 依赖与外部交互

### 5.1 上游依赖（调用方）

```
@ant/computer-use-mcp
    │
    ├── bindSessionContext() ──► 创建会话上下文
    │       │
    │       └── onPermissionRequest: (req) => runPermissionDialog(req)
    │               │
    │               └── ComputerUseApproval ──► 用户交互
    │                       │
    │                       └── onDone(response) ──► 返回给包
    │
    └── CuPermissionRequest / CuPermissionResponse 类型定义
```

### 5.2 下游依赖（被调用方）

| 被调用方 | 调用方式 | 用途 |
|----------|----------|------|
| `execFileNoThrow` | 直接导入 | 打开 macOS 系统设置 |
| `Select` (CustomSelect) | 组件导入 | 选项选择 UI |
| `Dialog` (design-system) | 组件导入 | 对话框容器 |
| `getSentinelCategory` | `@ant/computer-use-mcp/sentinelApps` | 应用风险检测 |

### 5.3 AppState 集成

通过 `wrapper.tsx` 中的 `buildSessionContext()` 与全局状态交互：

```typescript
// 读取状态
getAllowedApps: () => tuc().getAppState().computerUseMcpState?.allowedApps ?? []
getGrantFlags: () => tuc().getAppState().computerUseMcpState?.grantFlags ?? DEFAULT_GRANT_FLAGS

// 写入状态
onAllowedAppsChanged: (apps, flags) => tuc().setAppState(prev => {
  // 更新 computerUseMcpState
})
```

AppState 中的相关类型定义（`src/state/AppStateStore.ts:259-299`）：

```typescript
computerUseMcpState?: {
  allowedApps?: readonly { bundleId: string; displayName: string; grantedAt: number }[]
  grantFlags?: { clipboardRead: boolean; clipboardWrite: boolean; systemKeyCombos: boolean }
  lastScreenshotDims?: { /* ... */ }
  hiddenDuringTurn?: ReadonlySet<string>
  selectedDisplayId?: number
  displayPinnedByModel?: boolean
  displayResolvedForApps?: string
}
```

### 5.4 锁机制交互

Computer Use 使用文件锁确保单会话独占：

```typescript
// src/utils/computerUse/computerUseLock.ts
export async function checkComputerUseLock(): Promise<CheckResult>
export async function tryAcquireComputerUseLock(): Promise<AcquireResult>
export async function releaseComputerUseLock(): Promise<boolean>
```

锁状态影响权限对话框的显示（通过 `wrapper.tsx` 中的 `checkCuLock` 和 `acquireCuLock`）。

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 安全风险

| 风险点 | 说明 | 缓解措施 |
|--------|------|----------|
| **Sentinel 应用警告** | 终端/文件管理器类应用控制等同于 Shell/文件系统访问 | 显示明确警告，用户需知情同意 |
| **剪贴板权限** | `clipboardRead`/`clipboardWrite` 可访问敏感数据 | 作为独立标志，非默认授予 |
| **系统快捷键** | `systemKeyCombos` 可触发全局快捷键 | 同上 |
| **会话级授权** | 授权不持久化，重启后需重新授权 | 设计决策（安全优先） |

#### 6.1.2 技术风险

| 风险点 | 说明 | 影响 |
|--------|------|------|
| **TCC 权限延迟** | 用户授予权限后，macOS 可能需要重启 Claude Code | 已在 UI 中提示 |
| **PID 复用** | 锁文件检查依赖 PID，极端情况下可能误判 | 已记录，概率极低 |
| **终端检测失败** | `getTerminalBundleId()` 可能返回 null | 降级到 sentinel host，功能仍可用 |

### 6.2 边界情况

#### 6.2.1 输入边界

```typescript
// 空应用列表
request.apps = []  // 正常处理，显示 "Allow for this session (0 apps)"

// 所有应用未安装
request.apps.every(a => !a.resolved)  // 显示全部 "(not installed)"

// 所有应用已授权
request.apps.every(a => a.alreadyGranted)  // 显示全部 "(already granted)"

// 大量应用
request.apps.length > 20  // UI 可能溢出，但未做截断处理
```

#### 6.2.2 交互边界

- **用户取消（Esc）**：触发 `onCancel` → `respond(false)` → `DENY_ALL_RESPONSE`
- **AbortSignal 触发**：对话框关闭，Promise reject
- **非交互模式**：`setToolJSX` 不存在时返回默认拒绝响应

### 6.3 改进建议

#### 6.3.1 功能增强

1. **持久化授权**
   - 当前：会话级授权，重启失效
   - 建议：提供可选的持久化（存储到 settings），减少重复授权

2. **批量操作优化**
   - 当前：全选/全否只能通过 "Allow for this session" / "Deny" 实现
   - 建议：添加 "全选"/"全不选" 快捷操作

3. **应用搜索/筛选**
   - 当前：长列表需要滚动
   - 建议：添加搜索框，支持按名称筛选

4. **授权历史**
   - 当前：无法查看已授权的应用历史
   - 建议：添加历史记录或最近授权应用列表

#### 6.3.2 代码质量

1. **类型定义分散**
   - 当前：`CuPermissionRequest`/`CuPermissionResponse` 类型来自外部包
   - 建议：在组件目录添加类型文档或重新导出

2. **测试覆盖**
   - 当前：无直接测试文件
   - 建议：添加单元测试，覆盖各种边界情况

3. **国际化**
   - 当前：所有文本硬编码为英文
   - 建议：添加 i18n 支持

#### 6.3.3 性能优化

1. **Memoization 过度**
   - 当前：React Compiler 生成的 memo 代码非常冗长
   - 建议：评估是否需要手动优化，或升级到更高效的编译器版本

2. **应用列表渲染**
   - 当前：每次渲染都重新计算 `checked` Set
   - 建议：对于长列表，考虑虚拟滚动

### 6.4 监控与调试

建议添加的指标：

```typescript
// 权限请求统计
logEvent('computer_use_permission_request', {
  appCount: request.apps.length,
  hasTccIssue: !!request.tccState,
  result: 'granted' | 'denied' | 'partial'
});

// Sentinel 应用触发统计
logEvent('computer_use_sentinel_warning_shown', {
  category: 'shell' | 'filesystem' | 'system_settings',
  appBundleId: string
});
```

---

## 7. 附录

### 7.1 相关文档链接

- `@ant/computer-use-mcp` 包文档（外部）
- `src/utils/computerUse/COORDINATES.md`（坐标系说明，如存在）

### 7.2 变更历史

| 日期 | 变更 | 作者 |
|------|------|------|
| 2024-XX | 初始实现 | - |
| 2024-XX | 添加 TCC 面板 | - |
| 2024-XX | 添加 Sentinel 警告 | - |

### 7.3 术语表

| 术语 | 说明 |
|------|------|
| **Computer Use** | Claude 控制用户计算机的功能代号 |
| **Chicago** | Computer Use 的内部项目代号 |
| **MCP** | Model Context Protocol |
| **TCC** | Transparency, Consent, and Control (macOS 隐私框架) |
| **Sentinel** | 高风险应用检测机制 |
| **Bundle ID** | macOS 应用唯一标识符（如 `com.apple.Terminal`） |
