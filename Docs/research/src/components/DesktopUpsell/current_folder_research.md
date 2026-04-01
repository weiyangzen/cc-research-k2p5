# DesktopUpsell 组件研究文档

> 研究范围：`src/components/DesktopUpsell/` 及其直接调用方、被调用方、配置、分析、状态管理依赖。  
> 生成时间：2026-03-31

---

## 1. 场景与职责

`src/components/DesktopUpsell/` 目录下仅包含一个文件：`DesktopUpsellStartup.tsx`。该模块是 **Claude Code CLI 的桌面版应用 upsell 入口**，职责是在终端 REPL 启动时向用户展示一个模态弹窗，引导其将当前会话迁移到 **Claude Code Desktop**（图形界面桌面客户端）。

核心场景：
- **启动时推广**：用户在支持的平台上启动 `claude` 命令后，REPL 会在渲染流程中判断是否需要弹出该 upsell 对话框。
- **会话转移**：用户选择 "Open in Claude Code Desktop" 后，组件将当前终端会话无缝转移到桌面应用并优雅退出 CLI。
- **频次与持久化控制**：通过本地全局配置记录展示次数（最多 3 次）和用户是否选择 "Don't ask again"，避免过度打扰。
- **远程配置开关**：通过 GrowthBook 动态配置 `tengu_desktop_upsell` 控制弹窗和快捷提示的启用状态，支持线上灰度或关闭。

---

## 2. 功能点目的

| 功能点 | 目的 |
|--------|------|
| **Startup Dialog (`enable_startup_dialog`)** | 在 REPL 挂载时弹出 PermissionDialog 样式的选择框，提供 "Try Desktop / Not now / Never" 三个选项。 |
| **Shortcut Tip (`enable_shortcut_tip`)** | 在 CLI 的旋转提示（spinner tip）中偶尔展示 `Continue your session in Claude Code Desktop with /desktop`，起到软性引导作用。 |
| **平台白名单** | 仅对 `darwin`（macOS）和 `win32` + `x64`（Windows 64 位）生效，Linux 及 Windows arm 不在推广范围。 |
| **频次熔断** | `desktopUpsellSeenCount` 计数器上限为 3，超过后不再显示；`desktopUpsellDismissed` 布尔值用于永久关闭。 |
| **分析埋点** | 弹窗展示时上报 `tengu_desktop_upsell_shown` 事件，携带当前展示次数 `seen_count`。 |

---

## 3. 具体技术实现

### 3.1 类型与默认值

```ts
// src/components/DesktopUpsell/DesktopUpsellStartup.tsx (source inferred from sourcemap)
type DesktopUpsellConfig = {
  enable_shortcut_tip: boolean;
  enable_startup_dialog: boolean;
};
const DESKTOP_UPSELL_DEFAULT: DesktopUpsellConfig = {
  enable_shortcut_tip: false,
  enable_startup_dialog: false,
};
```

配置通过 GrowthBook 的 **非阻塞缓存读取 API** `getDynamicConfig_CACHED_MAY_BE_STALE('tengu_desktop_upsell', ...)` 获取，意味着启动时可能读取到磁盘缓存值，不会阻塞网络请求。

### 3.2 显示判定逻辑

```ts
export function shouldShowDesktopUpsellStartup(): boolean {
  if (!isSupportedPlatform()) return false;
  if (!getDesktopUpsellConfig().enable_startup_dialog) return false;
  const config = getGlobalConfig();
  if (config.desktopUpsellDismissed) return false;
  if ((config.desktopUpsellSeenCount ?? 0) >= 3) return false;
  return true;
}
```

判定顺序：平台 → 远程开关 → 用户永久关闭 → 展示次数上限。

### 3.3 组件状态机

`DesktopUpsellStartup` 是一个受控组件，接收 `onDone` 回调：

```ts
type Props = { onDone: () => void };
```

内部状态：
- `showHandoff: boolean` —— 用户点击 "Try" 后，将渲染 `<DesktopHandoff onDone={onDone} />` 替代当前弹窗，进入实际的桌面应用切换流程。

用户选择处理：
| 选项 value | 行为 |
|------------|------|
| `try` | `setShowHandoff(true)` → 渲染 `DesktopHandoff` |
| `never` | `saveGlobalConfig(prev => ({ ...prev, desktopUpsellDismissed: true }))` → `onDone()` |
| `not-now` | 直接 `onDone()` |

### 3.4 副作用（mount 时计数与埋点）

```ts
useEffect(() => {
  const newCount = (getGlobalConfig().desktopUpsellSeenCount ?? 0) + 1;
  saveGlobalConfig(prev => {
    if ((prev.desktopUpsellSeenCount ?? 0) >= newCount) return prev;
    return { ...prev, desktopUpsellSeenCount: newCount };
  });
  logEvent('tengu_desktop_upsell_shown', { seen_count: newCount });
}, []);
```

注意：计数器在每次组件挂载时递增，且通过防御性比较避免并发写导致的重复累加。

### 3.5 UI 结构

组件使用 `PermissionDialog` 作为容器，`Select` 作为选项列表：

```tsx
<PermissionDialog title="Try Claude Code Desktop">
  <Box flexDirection="column" paddingX={2} paddingY={1}>
    <Text>Same Claude Code with visual diffs, live app preview, parallel sessions, and more.</Text>
    <Select
      options={[
        { label: 'Open in Claude Code Desktop', value: 'try' },
        { label: 'Not now', value: 'not-now' },
        { label: "Don't ask again", value: 'never' },
      ]}
      onChange={handleSelect}
      onCancel={() => handleSelect('not-now')}
    />
  </Box>
</PermissionDialog>
```

---

## 4. 关键代码路径与文件引用

### 4.1 本目录文件

| 文件 | 说明 |
|------|------|
| `src/components/DesktopUpsell/DesktopUpsellStartup.tsx` | 唯一源文件，导出 `DesktopUpsellStartup`、`shouldShowDesktopUpsellStartup`、`getDesktopUpsellConfig`。 |

### 4.2 调用方（上游）

| 文件 | 引用方式 | 说明 |
|------|----------|------|
| `src/screens/REPL.tsx` | `import { DesktopUpsellStartup, shouldShowDesktopUpsellStartup } from 'src/components/DesktopUpsell/DesktopUpsellStartup.js'` | REPL 主屏幕在 mount 时通过 `shouldShowDesktopUpsellStartup()` 初始化本地状态 `showDesktopUpsellStartup`，条件渲染该组件。 |
| `src/services/tips/tipRegistry.ts` | `import { getDesktopUpsellConfig } from '../../components/DesktopUpsell/DesktopUpsellStartup.js'` | 在 `desktop-shortcut` tip 的 `isRelevant` 中读取 `enable_shortcut_tip` 开关。 |

### 4.3 被调用方（下游）

| 文件 | 说明 |
|------|------|
| `src/components/DesktopHandoff.tsx` | 用户选择 `try` 后渲染该组件，负责检测桌面应用安装状态、版本校验、flush 会话存储、打开 deep link，最终优雅关闭 CLI。 |
| `src/components/permissions/PermissionDialog.tsx` | 提供带边框标题的模态容器，复用权限请求的视觉风格。 |
| `src/components/CustomSelect/select.tsx` | 提供终端内的选项列表与键盘导航。 |

### 4.4 相关命令入口

| 文件 | 说明 |
|------|------|
| `src/commands/desktop/desktop.tsx` | `/desktop` 命令的实现，直接渲染 `DesktopHandoff` 组件，供用户主动触发会话转移。 |

---

## 5. 依赖与外部交互

### 5.1 运行时依赖

| 模块 | 导入符号 | 作用 |
|------|----------|------|
| `../../ink.js` | `Box`, `Text` | Ink 终端 UI 组件 |
| `../../services/analytics/growthbook.js` | `getDynamicConfig_CACHED_MAY_BE_STALE` | 读取远程配置开关 |
| `../../services/analytics/index.js` | `logEvent` | 埋点上报 |
| `../../utils/config.js` | `getGlobalConfig`, `saveGlobalConfig` | 读取/写入用户本地全局配置 |
| `../CustomSelect/select.js` | `Select` | 选项选择器 |
| `../DesktopHandoff.js` | `DesktopHandoff` | 桌面切换执行器 |
| `../permissions/PermissionDialog.js` | `PermissionDialog` | 弹窗容器 |

### 5.2 配置字段

在 `src/utils/config.ts` 的 `GlobalConfig` 类型中定义：

```ts
desktopUpsellSeenCount?: number;   // 总展示次数（上限 3）
desktopUpsellDismissed?: boolean;  // 用户是否选择 "Don't ask again"
```

### 5.3 GrowthBook Feature Key

- `tengu_desktop_upsell` —— 返回 `DesktopUpsellConfig` 对象，控制 `enable_shortcut_tip` 与 `enable_startup_dialog`。

### 5.4 分析事件

- `tengu_desktop_upsell_shown` —— 每次弹窗展示时触发，metadata 包含 `seen_count: number`。

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

1. **编译后代码可读性差**  
   当前 `DesktopUpsellStartup.tsx` 已被 React Compiler（`react/compiler-runtime`）编译输出覆盖，源码中充斥 `_c`、`$[n]`、`_temp` 等缓存逻辑，人工维护与调试成本高。若需修改，应找到原始 TSX 源码或在编译前编辑。

2. **平台判断硬编码**  
   `isSupportedPlatform()` 直接写死 `process.platform === 'darwin' || process.platform === 'win32' && process.arch === 'x64'`。若未来支持 Windows ARM 或 Linux 桌面版，需要同步修改此处以及 `DesktopHandoff.tsx`、tipRegistry 中的多处平台判断，容易遗漏。

3. **缓存配置可能滞后**  
   使用 `getDynamicConfig_CACHED_MAY_BE_STALE` 读取 GrowthBook 配置，意味着如果服务端紧急关闭该弹窗，已启动的本地进程不会感知，直到下次启动或周期性刷新生效。

4. **无独立测试覆盖**  
   仓库中未找到针对 `DesktopUpsellStartup` 或其判定函数的单元测试或集成测试文件。`shouldShowDesktopUpsellStartup` 涉及平台、配置、远程开关的多重组合，缺乏自动化回归保障。

5. **全局配置写竞争**  
   `saveGlobalConfig` 内部虽有文件锁，但 `desktopUpsellSeenCount` 的递增逻辑在组件 mount 时执行，若用户快速重启多个 CLI 实例，理论上存在计数器跳变或覆盖风险（尽管有防御性 `>= newCount` 校验）。

### 6.2 边界情况

- **非交互式会话**：`REPL.tsx` 中 `shouldShowDesktopUpsellStartup()` 在初始化本地状态时调用，非交互式会话（如 `claude -p`）通常不会进入 REPL 渲染路径，因此不会触发弹窗。
- **已安装桌面版但未达版本要求**：该边界由 `DesktopHandoff.tsx` 处理（`version-too-old` 状态），`DesktopUpsellStartup` 本身不做版本检查。
- **用户选择 "Not now" 后立刻重启 CLI**：由于 `seenCount` 已递增，重启后若次数已达 3 次则不再显示，即使上次只是 "Not now"。

### 6.3 改进建议

1. **统一平台能力抽象**  
   将 `isSupportedPlatform()` 以及 `DesktopHandoff` 中的平台判断收敛到一个共享的 `src/utils/desktopPlatform.ts` 模块，避免分散硬编码。

2. **补充单元测试**  
   为 `shouldShowDesktopUpsellStartup` 和 `getDesktopUpsellConfig` 增加测试，覆盖以下矩阵：
   - 平台（darwin / win32-x64 / linux / win32-arm）
   - GrowthBook 开关（true / false / 缺失）
   - `desktopUpsellDismissed`（true / false）
   - `desktopUpsellSeenCount`（0 / 2 / 3 / 4）

3. **考虑使用阻塞式配置读取**  
   若该弹窗对用户体验或业务指标至关重要，可在启动路径中将 `tengu_desktop_upsell` 纳入预取配置（如 `startupPrefetchedAt` 机制），降低缓存滞后带来的灰度不一致。

4. **源码与编译产物分离**  
   若仓库采用编译后文件直接覆盖源码的构建方式，建议在 `AGENTS.md` 或相关文档中明确标注哪些文件是编译输出，避免后续研究者误改产物。

5. **埋点补充**  
   当前仅上报 `shown` 事件，建议补充：
   - `tengu_desktop_upsell_selected`（携带 `selection: 'try' | 'not-now' | 'never'`）
   - 以便更精确地计算转化率和用户反感度。
