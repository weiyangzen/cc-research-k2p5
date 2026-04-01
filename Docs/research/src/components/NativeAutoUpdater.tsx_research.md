# NativeAutoUpdater.tsx 研究文档

## 场景与职责

`NativeAutoUpdater.tsx` 是 Claude Code CLI 的原生自动更新组件，负责在后台检查和安装原生二进制文件的更新。该组件在以下场景中使用：

1. **应用启动时**：自动检查是否有新版本可用
2. **定期后台检查**：每 30 分钟检查一次更新
3. **用户手动触发更新**：通过 `/status` 或相关命令

该组件的核心职责包括：
- 自动检查原生二进制文件的更新
- 下载并安装最新版本
- 显示更新状态（检查中、成功、失败）
- 处理并发更新请求（锁机制）
- 支持版本回退和最大版本限制

## 功能点目的

### 1. 自动更新检查
- 应用启动时自动执行一次更新检查
- 每 30 分钟执行一次定期检查
- 支持通过 `isUpdating` 状态防止并发检查

### 2. 版本管理
- 检查当前版本与最新版本
- 支持服务器端最大版本限制（紧急回退机制）
- 支持用户设置的最低版本限制

### 3. 状态显示
- 显示当前检查状态（"Checking for updates"）
- 显示更新成功消息（"✓ Update installed · Restart to update"）
- 显示更新失败消息（"✗ Auto-update failed · Try /status"）
- 支持 verbose 模式显示详细版本信息

### 4. 错误处理和分类
- 将错误分类为：timeout、checksum_mismatch、not_found、permission_denied、disk_full、npm_error、network_error
- 记录详细的错误分析事件

## 具体技术实现

### 关键数据结构

```typescript
// Props 定义
export type Props = {
  isUpdating: boolean;                       // 当前是否正在更新
  onChangeIsUpdating: (isUpdating: boolean) => void;  // 更新状态回调
  onAutoUpdaterResult: (result: AutoUpdaterResult) => void;  // 结果回调
  autoUpdaterResult: AutoUpdaterResult | null;  // 更新结果
  showSuccessMessage: boolean;               // 是否显示成功消息
  verbose: boolean;                          // 是否显示详细信息
};

// 自动更新结果
export type AutoUpdaterResult = {
  version: string | null;
  status: InstallStatus;  // 'success' | 'no_permissions' | 'install_failed' | 'in_progress'
  notifications?: string[];
};

// 组件内部状态
const [versions, setVersions] = useState<{
  current?: string | null;
  latest?: string | null;
}>();
const [maxVersionIssue, setMaxVersionIssue] = useState<string | null>(null);
```

### 关键流程

#### 1. 更新检查流程
```typescript
const checkForUpdates = React.useCallback(async () => {
  // 1. 防止并发检查
  if (isUpdatingRef.current) return;
  
  // 2. 环境检查（跳过测试/开发环境）
  if ("production" === 'test' || "production" === 'development') return;
  
  // 3. 检查是否禁用自动更新
  if (isAutoUpdaterDisabled()) return;
  
  // 4. 设置更新状态
  onChangeIsUpdating(true);
  const startTime = Date.now();
  
  // 5. 记录分析事件
  logEvent('tengu_native_auto_updater_start', {});
  
  try {
    // 6. 检查最大版本限制
    const maxVersion = await getMaxVersion();
    if (maxVersion && gt(MACRO.VERSION, maxVersion)) {
      setMaxVersionIssue(msg ?? 'affects your version');
    }
    
    // 7. 执行安装
    const result = await installLatest(channel);
    
    // 8. 处理锁竞争
    if (result.lockFailed) {
      logEvent('tengu_native_auto_updater_lock_contention', { latency_ms: latencyMs });
      return;
    }
    
    // 9. 更新版本信息
    setVersions({ current: currentVersion, latest: result.latestVersion });
    
    // 10. 处理结果
    if (result.wasUpdated) {
      logEvent('tengu_native_auto_updater_success', { latency_ms: latencyMs });
      onAutoUpdaterResult({ version: result.latestVersion, status: 'success' });
    } else {
      logEvent('tengu_native_auto_updater_up_to_date', { latency_ms: latencyMs });
    }
  } catch (error) {
    // 11. 错误处理和分类
    const errorType = getErrorType(errorMessage);
    logEvent('tengu_native_auto_updater_fail', { latency_ms: latencyMs, error_timeout: ..., ... });
    onAutoUpdaterResult({ version: null, status: 'install_failed' });
  } finally {
    onChangeIsUpdating(false);
  }
}, [onAutoUpdaterResult, channel]);
```

#### 2. 错误分类逻辑
```typescript
function getErrorType(errorMessage: string): string {
  if (errorMessage.includes('timeout')) return 'timeout';
  if (errorMessage.includes('Checksum mismatch')) return 'checksum_mismatch';
  if (errorMessage.includes('ENOENT') || errorMessage.includes('not found')) return 'not_found';
  if (errorMessage.includes('EACCES') || errorMessage.includes('permission')) return 'permission_denied';
  if (errorMessage.includes('ENOSPC')) return 'disk_full';
  if (errorMessage.includes('npm')) return 'npm_error';
  if (errorMessage.includes('network') || errorMessage.includes('ECONNREFUSED') || errorMessage.includes('ENOTFOUND')) {
    return 'network_error';
  }
  return 'unknown';
}
```

#### 3. 渲染条件判断
```typescript
// 显示组件的条件：
// 1. 有最大版本警告，或
// 2. 有更新结果需要显示，或
// 3. 正在检查且有版本信息可显示
const shouldRender = !!maxVersionIssue || hasUpdateResult || (isUpdating && hasVersionInfo);
```

### 依赖工具函数

| 函数 | 来源 | 用途 |
|------|------|------|
| `getMaxVersion` | `src/utils/autoUpdater.ts` | 获取服务器端最大版本限制 |
| `getMaxVersionMessage` | `src/utils/autoUpdater.ts` | 获取最大版本限制说明消息 |
| `installLatest` | `src/utils/nativeInstaller/index.ts` | 执行原生安装器更新 |
| `isAutoUpdaterDisabled` | `src/utils/config.ts` | 检查是否禁用自动更新 |
| `useUpdateNotification` | `src/hooks/useUpdateNotification.ts` | 管理更新通知状态 |
| `useInterval` | `usehooks-ts` | 定期执行更新检查 |

## 关键代码路径与文件引用

### 组件入口
- **文件**: `src/components/NativeAutoUpdater.tsx`
- **导出**: `NativeAutoUpdater` 组件

### 调用方
- `src/components/AutoUpdater.tsx`: 包装组件，管理更新状态
- `src/components/AutoUpdaterWrapper.tsx`: 更高层包装，条件渲染

### 依赖文件
```
src/components/NativeAutoUpdater.tsx
├── src/utils/autoUpdater.ts              # 自动更新工具函数
├── src/utils/nativeInstaller/index.ts    # 原生安装器 API
├── src/utils/nativeInstaller/installer.ts # 安装器实现
├── src/utils/config.ts                   # 配置检查
├── src/hooks/useUpdateNotification.ts    # 更新通知 hook
├── src/services/analytics/index.ts       # 分析事件
└── usehooks-ts                           # useInterval hook
```

### 原生安装器核心流程
```
installLatest (index.ts)
└── installLatestImpl (installer.ts)
    └── updateLatest (installer.ts)
        ├── getMaxVersion (autoUpdater.ts)
        ├── getLatestVersion (download.ts)
        ├── performVersionUpdate (installer.ts)
        │   ├── downloadVersion (download.ts)
        │   ├── installVersion (installer.ts)
        │   └── updateSymlink (installer.ts)
        └── logEvent (analytics)
```

## 依赖与外部交互

### React 依赖
- `useState`: 管理 versions 和 maxVersionIssue 状态
- `useRef`: 跟踪 isUpdatingRef 以处理并发
- `useCallback`: 缓存 checkForUpdates 函数
- `useEffect`: 初始检查触发

### 外部 Hooks
- `useInterval(checkForUpdates, 30 * 60 * 1000)`: 每 30 分钟检查一次
- `useUpdateNotification`: 管理更新通知的 semver 比较

### 分析事件
- `tengu_native_auto_updater_start`: 开始检查
- `tengu_native_auto_updater_success`: 更新成功
- `tengu_native_auto_updater_up_to_date`: 已是最新
- `tengu_native_auto_updater_fail`: 更新失败（带错误类型）
- `tengu_native_auto_updater_lock_contention`: 锁竞争

### 全局常量
- `MACRO.VERSION`: 当前版本号
- `MACRO.PACKAGE_URL`: 包 URL

## 风险、边界与改进建议

### 风险点

1. **并发检查问题**
   - 使用 `isUpdatingRef` 防止并发，但组件 remount 时会丢失状态
   - 注释提到："NativeAutoUpdater remounts whenever the prompt suggestions overlay toggles"
   - 安装器层面有 `inFlightInstall` 单飞保护，但 UI 层面仍可能显示多个检查状态

2. **锁竞争处理**
   - 当 `result.lockFailed` 为 true 时，只是静默返回，用户可能不知道发生了什么
   - 锁持有者 PID 信息未传递给 UI 显示

3. **版本比较陷阱**
   - 使用 `gt(MACRO.VERSION, maxVersion)` 比较，但版本格式可能包含构建元数据
   - 注释提到 SemVer 规范中构建元数据被忽略，但实际比较逻辑需要验证

4. **环境检测硬编码**
   - `"production" === 'test'` 和 `"production" === 'development'` 是编译时常量
   - 这种检测方式依赖于构建工具的死代码消除

### 边界情况

1. **最大版本限制**
   - 当服务器设置 maxVersion 且当前版本超过时，显示警告横幅
   - 但仅在 `"external" === 'ant'` 时显示回退命令提示（条件永假）

2. **网络错误处理**
   - 网络错误被分类并记录，但用户只看到通用的 "Try /status" 提示
   - 没有重试机制或指数退避

3. **测试环境跳过**
   - 在测试环境中完全跳过更新检查，这可能导致测试覆盖不足

### 改进建议

1. **增强并发控制**
   - 考虑使用全局状态管理（如 AppState）来跟踪更新状态
   - 或者使用更持久的状态存储（如 localStorage）

2. **改进错误提示**
   - 根据错误类型显示更具体的用户提示
   - 例如权限错误时提示如何修复权限

3. **添加重试机制**
   - 对网络错误添加自动重试（带指数退避）
   - 允许用户手动触发重试

4. **优化版本显示**
   - 在 verbose 模式下显示更详细的版本信息
   - 包括发布日期、变更日志链接等

5. **代码简化**
   - `getErrorType` 函数可以使用正则表达式映射来简化
   - 错误分类和日志记录逻辑可以提取为独立模块

6. **修复条件渲染**
   - `"external" === 'ant'` 条件永远不会为真，应该使用 `process.env.USER_TYPE === 'ant'`
   - 或者移除该代码块

7. **增强测试覆盖**
   - 添加模拟更新服务器的集成测试
   - 测试各种错误场景（网络、权限、磁盘空间等）
