# hooksConfigSnapshot.ts 研究文档

## 场景与职责

`hooksConfigSnapshot.ts` 管理 Hook 配置的快照机制。它在应用启动时捕获一次配置快照，并在配置变化时更新快照，确保 Hook 执行使用一致的配置视图，同时支持 `allowManagedHooksOnly` 等安全策略。

**核心职责：**
1. 在应用启动时捕获 Hook 配置快照
2. 支持配置更新时刷新快照
3. 实施 `allowManagedHooksOnly` 和 `disableAllHooks` 策略
4. 提供配置访问的统一入口

**典型使用场景：**
- 应用启动时初始化 Hook 配置
- 用户通过 `/hooks` 命令修改配置后刷新
- 企业环境限制只能使用托管 Hook

## 功能点目的

### 模块级状态

```typescript
let initialHooksConfig: HooksSettings | null = null
```

### 主要功能函数

| 函数 | 目的 |
|------|------|
| `captureHooksConfigSnapshot` | 捕获当前配置快照 |
| `updateHooksConfigSnapshot` | 更新配置快照（刷新设置缓存） |
| `getHooksConfigFromSnapshot` | 获取当前快照（懒加载） |
| `resetHooksConfigSnapshot` | 重置快照（测试用） |
| `shouldAllowManagedHooksOnly` | 检查是否只允许托管 Hook |
| `shouldDisableAllHooksIncludingManaged` | 检查是否禁用所有 Hook |

## 具体技术实现

### 配置来源过滤

```typescript
function getHooksFromAllowedSources(): HooksSettings {
  const policySettings = settingsModule.getSettingsForSource('policySettings')

  // 1. 如果托管设置禁用所有 Hook，返回空
  if (policySettings?.disableAllHooks === true) {
    return {}
  }

  // 2. 如果只允许托管 Hook，仅返回托管 Hooks
  if (policySettings?.allowManagedHooksOnly === true) {
    return policySettings.hooks ?? {}
  }

  // 3. 检查 strictPluginOnlyCustomization 策略
  if (isRestrictedToPluginOnly('hooks')) {
    return policySettings?.hooks ?? {}
  }

  const mergedSettings = settingsModule.getSettings_DEPRECATED()

  // 4. 如果非托管设置禁用所有 Hook，仍返回托管 Hooks
  if (mergedSettings.disableAllHooks === true) {
    return policySettings?.hooks ?? {}
  }

  // 5. 默认返回所有 Hooks（向后兼容）
  return mergedSettings.hooks ?? {}
}
```

### 策略检查

**只允许托管 Hook：**
```typescript
export function shouldAllowManagedHooksOnly(): boolean {
  const policySettings = settingsModule.getSettingsForSource('policySettings')
  if (policySettings?.allowManagedHooksOnly === true) {
    return true
  }
  // 如果非托管设置禁用所有 Hook，但托管设置未禁用
  // 则视为只允许托管 Hook
  if (
    settingsModule.getSettings_DEPRECATED().disableAllHooks === true &&
    policySettings?.disableAllHooks !== true
  ) {
    return true
  }
  return false
}
```

**禁用所有 Hook（包括托管）：**
```typescript
export function shouldDisableAllHooksIncludingManaged(): boolean {
  return (
    settingsModule.getSettingsForSource('policySettings')?.disableAllHooks === true
  )
}
```

### 快照捕获

```typescript
export function captureHooksConfigSnapshot(): void {
  initialHooksConfig = getHooksFromAllowedSources()
}
```

### 快照更新

```typescript
export function updateHooksConfigSnapshot(): void {
  // 重置会话缓存以确保从磁盘读取最新设置
  // 防止外部编辑 settings.json 后 /hooks 命令使用过期的缓存
  resetSettingsCache()
  initialHooksConfig = getHooksFromAllowedSources()
}
```

**关键点：**
- 调用 `resetSettingsCache()` 清除设置缓存
- 确保读取的是最新的磁盘配置

### 快照获取

```typescript
export function getHooksConfigFromSnapshot(): HooksSettings | null {
  if (initialHooksConfig === null) {
    captureHooksConfigSnapshot()
  }
  return initialHooksConfig
}
```

**懒加载模式：**
- 首次调用时自动捕获快照
- 后续调用返回缓存的快照

### 快照重置

```typescript
export function resetHooksConfigSnapshot(): void {
  initialHooksConfig = null
  resetSdkInitState()
}
```

**用途：**
- 测试清理
- 重置 SDK 初始化状态防止测试污染

## 关键代码路径与文件引用

### 依赖关系

**导入依赖：**
- `../../bootstrap/state.js` - `resetSdkInitState`
- `../settings/pluginOnlyPolicy.js` - `isRestrictedToPluginOnly`
- `../settings/settings.js` - `getSettingsForSource`, `getSettings_DEPRECATED`
- `../settings/settingsCache.js` - `resetSettingsCache`
- `../settings/types.js` - `HooksSettings`

**被调用方：**
- `src/utils/hooks/fileChangedWatcher.ts` - `getHooksConfigFromSnapshot`
- `src/utils/hooks.ts` - `hasInstructionsLoadedHook` 等
- `src/main.tsx` - 应用启动时调用 `captureHooksConfigSnapshot`

### 配置来源优先级

```
policySettings (最高优先级)
  ↓
userSettings / projectSettings / localSettings
  ↓
pluginHooks (最低优先级)
```

策略覆盖：
- `disableAllHooks: true`（policySettings）→ 禁用所有 Hook
- `allowManagedHooksOnly: true` → 仅允许 policySettings 中的 Hook
- `disableAllHooks: true`（非 policySettings）→ 仅允许 policySettings 中的 Hook

## 依赖与外部交互

### 与设置系统的交互

```typescript
const policySettings = settingsModule.getSettingsForSource('policySettings')
const mergedSettings = settingsModule.getSettings_DEPRECATED()
```

- `getSettingsForSource('policySettings')` - 获取托管/策略设置
- `getSettings_DEPRECATED()` - 获取合并后的所有设置

### 与设置缓存的交互

```typescript
resetSettingsCache()
```

在更新快照前清除缓存，确保读取最新配置。

### 与插件策略的交互

```typescript
if (isRestrictedToPluginOnly('hooks')) {
  return policySettings?.hooks ?? {}
}
```

`strictPluginOnlyCustomization` 策略限制只能使用插件/托管 Hook。

### 与 SDK 状态的交互

```typescript
resetSdkInitState()
```

重置 SDK 初始化状态，防止测试间的状态污染。

## 风险、边界与改进建议

### 已知风险

1. **缓存不一致**
   - 快照在应用启动时捕获，之后可能过时
   - 虽然 `updateHooksConfigSnapshot` 可以刷新，但依赖调用者正确使用

2. **循环依赖风险**
   - 使用动态导入 `import * as settingsModule` 避免静态循环依赖
   - 但动态导入可能导致类型检查问题

3. **策略复杂性**
   - `shouldAllowManagedHooksOnly` 的逻辑较复杂
   - 多个条件组合可能导致意外行为

4. **全局状态**
   - `initialHooksConfig` 是模块级全局状态
   - 在多线程/多进程环境中可能有问题

### 边界情况

1. **空配置**
   - 如果没有配置任何 Hook，返回 `{}`
   - 调用者需要处理空对象

2. **配置加载失败**
   - 如果设置文件损坏，可能抛出异常
   - 当前没有 try-catch 保护

3. **并发更新**
   - 如果多个地方同时调用 `updateHooksConfigSnapshot`
   - 可能导致竞态条件

4. **策略冲突**
   - `disableAllHooks` 和 `allowManagedHooksOnly` 同时设置
   - 当前 `disableAllHooks` 优先

### 改进建议

1. **添加配置验证**
   ```typescript
   export function captureHooksConfigSnapshot(): void {
     try {
       initialHooksConfig = getHooksFromAllowedSources()
     } catch (error) {
       logError(error)
       initialHooksConfig = {}
     }
   }
   ```

2. **实现原子更新**
   ```typescript
   let updatePromise: Promise<void> | null = null
   
   export async function updateHooksConfigSnapshot(): Promise<void> {
     if (updatePromise) return updatePromise
     
     updatePromise = (async () => {
       resetSettingsCache()
       initialHooksConfig = getHooksFromAllowedSources()
     })()
     
     await updatePromise
     updatePromise = null
   }
   ```

3. **添加变更通知**
   ```typescript
   const listeners = new Set<() => void>()
   
   export function onHooksConfigChange(listener: () => void): () => void {
     listeners.add(listener)
     return () => listeners.delete(listener)
   }
   
   export function updateHooksConfigSnapshot(): void {
     // ...
     listeners.forEach(l => l())
   }
   ```

4. **改进策略文档**
   ```typescript
   /**
    * 策略优先级（从高到低）：
    * 1. policySettings.disableAllHooks → 禁用所有 Hook
    * 2. policySettings.allowManagedHooksOnly → 仅托管 Hook
    * 3. strictPluginOnlyCustomization → 仅插件/托管 Hook
    * 4. 其他设置.disableAllHooks → 仅托管 Hook
    * 5. 默认 → 所有 Hook
    */
   ```

5. **添加配置快照版本**
   ```typescript
   let snapshotVersion = 0
   
   export function getHooksConfigFromSnapshot(): HooksSettings | null {
     // ...
   }
   
   export function getSnapshotVersion(): number {
     return snapshotVersion
   }
   ```

6. **支持配置热重载**
   ```typescript
   export function watchHooksConfig(): () => void {
     const watcher = fs.watch(getSettingsFilePath(), () => {
       updateHooksConfigSnapshot()
     })
     return () => watcher.close()
   }
   ```

7. **添加配置诊断**
   ```typescript
   export function getHooksConfigDiagnostics(): {
     source: string
     hookCount: number
     disabled: boolean
   }[] {
     // 返回各来源的配置统计
   }
   ```
