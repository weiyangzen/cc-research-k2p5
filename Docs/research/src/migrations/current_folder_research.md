# src/migrations 目录研究文档

## 1. 场景与职责

### 1.1 目录定位

`src/migrations` 是 Claude Code CLI 的数据迁移模块，负责在应用启动时执行各种配置和数据的迁移操作。这些迁移确保用户设置在版本升级过程中保持一致性和向后兼容性。

### 1.2 核心职责

- **配置迁移**：将旧版配置字段迁移到新版结构
- **模型别名迁移**：处理 Claude 模型版本升级时的用户设置迁移
- **权限设置迁移**：将权限相关配置从全局配置迁移到 settings.json
- **MCP 服务器配置迁移**：将 MCP 服务器审批字段从项目配置迁移到本地设置
- **功能标志迁移**：处理功能开关和实验性配置的迁移

### 1.3 执行时机

所有迁移函数在 `main.tsx` 的 `runMigrations()` 函数中被调用，执行时机为：
- Commander 的 `preAction` hook 中
- 在 `init()` 初始化完成后
- 在 `startDeferredPrefetches()` 之前

```typescript
// main.tsx:323-352
const CURRENT_MIGRATION_VERSION = 11;
function runMigrations(): void {
  if (getGlobalConfig().migrationVersion !== CURRENT_MIGRATION_VERSION) {
    migrateAutoUpdatesToSettings();
    migrateBypassPermissionsAcceptedToSettings();
    migrateEnableAllProjectMcpServersToSettings();
    resetProToOpusDefault();
    migrateSonnet1mToSonnet45();
    migrateLegacyOpusToCurrent();
    migrateSonnet45ToSonnet46();
    migrateOpusToOpus1m();
    migrateReplBridgeEnabledToRemoteControlAtStartup();
    if (feature('TRANSCRIPT_CLASSIFIER')) {
      resetAutoModeOptInForDefaultOffer();
    }
    if ("external" === 'ant') {
      migrateFennecToOpus();
    }
    saveGlobalConfig(prev => prev.migrationVersion === CURRENT_MIGRATION_VERSION ? prev : {
      ...prev,
      migrationVersion: CURRENT_MIGRATION_VERSION
    });
  }
  // Async migration - fire and forget
  migrateChangelogFromConfig().catch(() => {});
}
```

---

## 2. 功能点目的

### 2.1 迁移文件清单

| 文件 | 功能目的 | 目标用户 |
|------|----------|----------|
| `migrateAutoUpdatesToSettings.ts` | 将 autoUpdates 偏好设置迁移到 settings.json 的环境变量 | 所有用户 |
| `migrateBypassPermissionsAcceptedToSettings.ts` | 将 bypassPermissionsModeAccepted 迁移到 settings.json | 所有用户 |
| `migrateEnableAllProjectMcpServersToSettings.ts` | 将 MCP 服务器审批字段从项目配置迁移到本地设置 | 所有用户 |
| `migrateFennecToOpus.ts` | 将 fennec 模型别名迁移到 Opus 4.6 别名 | Ant 内部用户 |
| `migrateLegacyOpusToCurrent.ts` | 将 Opus 4.0/4.1 迁移到当前 Opus 版本 | 第一方用户 |
| `migrateOpusToOpus1m.ts` | 将 Opus 迁移到 Opus[1m]（符合条件的用户） | Max/Team Premium |
| `migrateReplBridgeEnabledToRemoteControlAtStartup.ts` | 将 replBridgeEnabled 重命名为 remoteControlAtStartup | 所有用户 |
| `migrateSonnet1mToSonnet45.ts` | 将 sonnet[1m] 迁移到明确的 sonnet-4-5-20250929[1m] | 所有用户 |
| `migrateSonnet45ToSonnet46.ts` | 将 Sonnet 4.5 迁移到 Sonnet 4.6 | Pro/Max/Team Premium |
| `resetAutoModeOptInForDefaultOffer.ts` | 重置 auto mode opt-in 对话框 | 特定 Ant 用户 |
| `resetProToOpusDefault.ts` | 将 Pro 用户的默认模型重置为 Opus | Pro 用户 |

### 2.2 各迁移详细说明

#### 2.2.1 migrateAutoUpdatesToSettings

**目的**：将全局配置中的 `autoUpdates` 字段迁移到用户设置的 `DISABLE_AUTOUPDATER` 环境变量。

**触发条件**：
- `globalConfig.autoUpdates === false`
- `globalConfig.autoUpdatesProtectedForNative !== true`（排除原生保护性禁用）

**迁移逻辑**：
1. 读取用户设置（userSettings）
2. 设置 `env.DISABLE_AUTOUPDATER = '1'`
3. 立即设置 `process.env.DISABLE_AUTOUPDATER = '1'`
4. 从全局配置中移除 `autoUpdates` 和 `autoUpdatesProtectedForNative`

#### 2.2.2 migrateBypassPermissionsAcceptedToSettings

**目的**：将 `bypassPermissionsModeAccepted` 从全局配置迁移到 settings.json 的 `skipDangerousModePermissionPrompt`。

**触发条件**：`globalConfig.bypassPermissionsModeAccepted` 存在

**安全考虑**：
- 检查 `hasSkipDangerousModePermissionPrompt()` 避免重复设置
- 仅迁移到 `userSettings` 源

#### 2.2.3 migrateEnableAllProjectMcpServersToSettings

**目的**：将 MCP 服务器审批相关字段从项目配置迁移到本地设置。

**迁移字段**：
- `enableAllProjectMcpServers`
- `enabledMcpjsonServers`
- `disabledMcpjsonServers`

**合并策略**：
- 对于数组字段，使用 `Set` 去重合并
- 避免覆盖已存在的设置

#### 2.2.4 migrateFennecToOpus

**目的**：将内部 fennec 模型别名迁移到公开的 Opus 4.6 别名。

**映射规则**：
| 旧别名 | 新别名 | 附加设置 |
|--------|--------|----------|
| `fennec-latest[1m]` | `opus[1m]` | - |
| `fennec-latest` | `opus` | - |
| `fennec-fast-latest` | `opus[1m]` | `fastMode: true` |
| `opus-4-5-fast` | `opus[1m]` | `fastMode: true` |

**限制**：仅对 `USER_TYPE === 'ant'` 执行

#### 2.2.5 migrateLegacyOpusToCurrent

**目的**：将明确的 Opus 4.0/4.1 模型字符串迁移到 `opus` 别名。

**触发条件**：
- `getAPIProvider() === 'firstParty'`
- `isLegacyModelRemapEnabled()` 返回 true
- 当前模型为 `claude-opus-4-20250514`、`claude-opus-4-1-20250805`、`claude-opus-4-0` 或 `claude-opus-4-1`

**副作用**：
- 设置 `legacyOpusMigrationTimestamp` 用于通知系统

#### 2.2.6 migrateOpusToOpus1m

**目的**：将 `opus` 别名迁移到 `opus[1m]`（针对符合条件的用户）。

**触发条件**：
- `isOpus1mMergeEnabled()` 返回 true
- 当前模型恰好为 `opus`

**特殊处理**：
- 如果迁移后的模型与默认模型相同，则设置为 `undefined`（使用默认）
- Pro 订阅者被排除（保留单独的 Opus 和 Opus 1M 选项）

#### 2.2.7 migrateReplBridgeEnabledToRemoteControlAtStartup

**目的**：将配置键 `replBridgeEnabled` 重命名为 `remoteControlAtStartup`。

**特点**：
- 完全在 `saveGlobalConfig` 回调中完成
- 使用类型断言访问已移除的字段
- 幂等：仅在旧键存在且新键不存在时执行

#### 2.2.8 migrateSonnet1mToSonnet45

**目的**：将 `sonnet[1m]` 迁移到明确的 `sonnet-4-5-20250929[1m]`。

**背景**：
- Sonnet 4.6 1M 向不同用户群体提供
- 需要将现有的 `sonnet[1m]` 用户固定到 Sonnet 4.5 1M

**额外处理**：
- 同时迁移内存中的 `mainLoopModelOverride`
- 设置 `sonnet1m45MigrationComplete` 标志

#### 2.2.9 migrateSonnet45ToSonnet46

**目的**：将 Pro/Max/Team Premium 用户的 Sonnet 4.5 迁移到 Sonnet 4.6。

**触发条件**：
- `getAPIProvider() === 'firstParty'`
- 用户为 Pro、Max 或 Team Premium 订阅者
- 当前模型为 Sonnet 4.5 变体

**通知机制**：
- 对于非新用户（`numStartups > 1`），设置 `sonnet45To46MigrationTimestamp`
- 由 `useModelMigrationNotifications` hook 显示一次性通知

#### 2.2.10 resetAutoModeOptInForDefaultOffer

**目的**：为接受旧版 AutoModeOptInDialog 但默认模式不是 auto 的用户重置 `skipAutoPermissionPrompt`。

**触发条件**：
- `TRANSCRIPT_CLASSIFIER` 功能开启
- `hasResetAutoModeOptInForDefaultOffer` 未设置
- `getAutoModeEnabledState() === 'enabled'`
- 用户已设置 `skipAutoPermissionPrompt` 但默认模式不是 `auto`

#### 2.2.11 resetProToOpusDefault

**目的**：将 Pro 用户的默认模型重置为 Opus。

**触发条件**：
- `opusProMigrationComplete` 未设置
- `apiProvider === 'firstParty'`
- `isProSubscriber()` 返回 true

**行为**：
- 如果用户没有自定义模型设置，设置 `opusProMigrationTimestamp`
- 仅标记迁移完成，不实际修改模型设置

---

## 3. 具体技术实现

### 3.1 迁移执行框架

#### 3.1.1 版本控制机制

```typescript
const CURRENT_MIGRATION_VERSION = 11;
```

- 每次添加同步迁移时递增
- 存储在 `GlobalConfig.migrationVersion`
- 版本匹配时跳过所有同步迁移

#### 3.1.2 幂等性保证

各迁移通过以下方式保证幂等性：

1. **前置条件检查**：
   ```typescript
   if (globalConfig.autoUpdates !== false) return;
   ```

2. **完成标志**：
   ```typescript
   if (config.sonnet1m45MigrationComplete) return;
   ```

3. **读写同一源**：
   ```typescript
   // 读取和写入都使用 userSettings，避免重复迁移
   const settings = getSettingsForSource('userSettings');
   updateSettingsForSource('userSettings', { ... });
   ```

### 3.2 核心数据结构

#### 3.2.1 GlobalConfig 相关字段

```typescript
type GlobalConfig = {
  // 迁移版本
  migrationVersion?: number;
  
  // 各迁移的完成标志
  sonnet1m45MigrationComplete?: boolean;
  opusProMigrationComplete?: boolean;
  hasResetAutoModeOptInForDefaultOffer?: boolean;
  
  // 通知时间戳
  legacyOpusMigrationTimestamp?: number;
  sonnet45To46MigrationTimestamp?: number;
  opusProMigrationTimestamp?: number;
  
  // 待迁移的字段
  autoUpdates?: boolean;
  autoUpdatesProtectedForNative?: boolean;
  bypassPermissionsModeAccepted?: boolean;
  replBridgeEnabled?: boolean; // 已移除，但可能存在于旧配置
};
```

#### 3.2.2 SettingsJson 相关字段

```typescript
type SettingsJson = {
  // 环境变量
  env?: { [key: string]: string };
  
  // 权限设置
  skipDangerousModePermissionPrompt?: boolean;
  skipAutoPermissionPrompt?: boolean;
  
  // MCP 服务器
  enableAllProjectMcpServers?: boolean;
  enabledMcpjsonServers?: string[];
  disabledMcpjsonServers?: string[];
  
  // 模型设置
  model?: string;
  fastMode?: boolean;
};
```

### 3.3 关键流程

#### 3.3.1 标准迁移流程

```
1. 检查前置条件（版本、标志、用户类型）
2. 读取源配置（getGlobalConfig / getSettingsForSource）
3. 检查是否需要迁移
4. 执行迁移（updateSettingsForSource / saveGlobalConfig）
5. 记录分析事件（logEvent）
6. 设置完成标志（可选）
```

#### 3.3.2 错误处理

所有迁移都遵循"失败不阻断"原则：

```typescript
try {
  // 迁移逻辑
} catch (error) {
  logError(new Error(`Failed to migrate xxx: ${error}`));
  logEvent('tengu_migrate_xxx_error', { has_error: true });
  // 不抛出，允许其他迁移继续
}
```

### 3.4 通知机制

模型迁移支持启动时通知：

```typescript
// useModelMigrationNotifications.tsx
const MIGRATIONS: ((c: GlobalConfig) => Notification | undefined)[] = [
  c => {
    if (!recent(c.sonnet45To46MigrationTimestamp)) return;
    return {
      key: 'sonnet-46-update',
      text: 'Model updated to Sonnet 4.6',
      color: 'suggestion',
      priority: 'high',
      timeoutMs: 3000
    };
  },
  // ...
];

function recent(ts: number | undefined): boolean {
  return ts !== undefined && Date.now() - ts < 3000;
}
```

---

## 4. 关键代码路径与文件引用

### 4.1 调用链

```
main.tsx:main()
  └─> main.tsx:run()
        └─> commander preAction hook
              └─> main.tsx:runMigrations()
                    ├─> migrateAutoUpdatesToSettings()
                    ├─> migrateBypassPermissionsAcceptedToSettings()
                    ├─> migrateEnableAllProjectMcpServersToSettings()
                    ├─> resetProToOpusDefault()
                    ├─> migrateSonnet1mToSonnet45()
                    ├─> migrateLegacyOpusToCurrent()
                    ├─> migrateSonnet45ToSonnet46()
                    ├─> migrateOpusToOpus1m()
                    ├─> migrateReplBridgeEnabledToRemoteControlAtStartup()
                    ├─> resetAutoModeOptInForDefaultOffer() (条件)
                    ├─> migrateFennecToOpus() (条件)
                    └─> migrateChangelogFromConfig() (异步)
```

### 4.2 核心依赖文件

| 文件 | 用途 |
|------|------|
| `src/utils/config.ts` | `getGlobalConfig`, `saveGlobalConfig`, `getCurrentProjectConfig`, `saveCurrentProjectConfig` |
| `src/utils/settings/settings.ts` | `getSettingsForSource`, `updateSettingsForSource`, `getSettings_DEPRECATED` |
| `src/services/analytics/index.ts` | `logEvent`, `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` |
| `src/utils/model/model.ts` | `isOpus1mMergeEnabled`, `parseUserSpecifiedModel`, `getDefaultMainLoopModelSetting`, `isLegacyModelRemapEnabled` |
| `src/utils/model/providers.ts` | `getAPIProvider` |
| `src/utils/auth.ts` | `isProSubscriber`, `isMaxSubscriber`, `isTeamPremiumSubscriber` |
| `src/utils/permissions/permissionSetup.ts` | `getAutoModeEnabledState` |
| `src/utils/releaseNotes.ts` | `migrateChangelogFromConfig` |
| `src/hooks/notifs/useModelMigrationNotifications.tsx` | 模型迁移通知 |

### 4.3 配置文件路径

| 配置类型 | 路径 |
|----------|------|
| Global Config | `~/.claude.json` |
| User Settings | `~/.claude/settings.json` |
| Project Settings | `.claude/settings.json` (相对于项目根目录) |
| Local Settings | `.claude/settings.local.json` |

---

## 5. 依赖与外部交互

### 5.1 上游依赖（调用方）

- **`src/main.tsx`**：唯一的直接调用方，在 `runMigrations()` 中调用所有迁移函数

### 5.2 下游依赖（被调用方）

#### 5.2.1 配置系统

```typescript
// src/utils/config.ts
export function getGlobalConfig(): GlobalConfig;
export function saveGlobalConfig(updater: (current: GlobalConfig) => GlobalConfig): void;
export function getCurrentProjectConfig(): ProjectConfig;
export function saveCurrentProjectConfig(updater: (current: ProjectConfig) => ProjectConfig): void;
```

#### 5.2.2 设置系统

```typescript
// src/utils/settings/settings.ts
export function getSettingsForSource(source: SettingSource): SettingsJson | null;
export function updateSettingsForSource(
  source: EditableSettingSource, 
  settings: SettingsJson
): { error: Error | null };
```

#### 5.2.3 分析系统

```typescript
// src/services/analytics/index.ts
export function logEvent(
  eventName: string,
  metadata: { [key: string]: boolean | number | undefined }
): void;
```

#### 5.2.4 模型系统

```typescript
// src/utils/model/model.ts
export function isOpus1mMergeEnabled(): boolean;
export function parseUserSpecifiedModel(modelInput: ModelName | ModelAlias): ModelName;
export function getDefaultMainLoopModelSetting(): ModelName | ModelAlias;
export function isLegacyModelRemapEnabled(): boolean;
```

#### 5.2.5 认证系统

```typescript
// src/utils/auth.ts
export function isProSubscriber(): boolean;
export function isMaxSubscriber(): boolean;
export function isTeamPremiumSubscriber(): boolean;
export function getAPIProvider(): 'firstParty' | 'bedrock' | 'vertex' | 'foundry';
```

### 5.3 外部系统交互

| 系统 | 交互方式 | 用途 |
|------|----------|------|
| 文件系统 | 通过 `src/utils/config.ts` 和 `src/utils/settings/settings.ts` | 读写配置文件 |
| 分析后端 | 通过 `logEvent` | 记录迁移事件用于监控 |
| 功能标志 | 通过 `feature()` 和 `isOpus1mMergeEnabled()` 等 | 控制迁移触发条件 |

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 竞态条件

**风险**：`saveGlobalConfig` 使用文件锁，但多个 Claude 实例同时启动时仍可能出现竞态。

**缓解措施**：
- 使用 `lockfile.lockSync` 进行文件锁定
- 写入前重新读取配置，检查 `wouldLoseAuthState`
- 备份机制：写入前创建备份文件

#### 6.1.2 配置损坏

**风险**：写入过程中进程崩溃可能导致配置文件损坏。

**缓解措施**：
- `saveConfigWithLock` 中的原子写入模式
- 损坏检测和自动恢复（`ConfigParseError` 处理）
- 备份文件保留（最多5个）

#### 6.1.3 迁移失败累积

**风险**：某个迁移持续失败可能导致后续迁移被跳过。

**缓解措施**：
- 每个迁移独立的 try-catch
- 异步迁移（`migrateChangelogFromConfig`）失败不影响主流程

### 6.2 边界情况

#### 6.2.1 部分迁移状态

- 用户可能在迁移过程中中断应用
- 完成标志和实际迁移状态可能不一致
- **处理**：所有迁移都检查源状态，不依赖完成标志

#### 6.2.2 多设备同步

- 用户使用云同步（如 Dropbox）同步 `~/.claude.json`
- 不同设备上的配置可能冲突
- **处理**：每次启动都检查并执行必要迁移

#### 6.2.3 降级后升级

- 用户降级到旧版本后再升级
- 旧版本可能重新添加已迁移的字段
- **处理**：迁移逻辑检查字段存在性，而非仅依赖完成标志

### 6.3 改进建议

#### 6.3.1 迁移框架化

当前迁移是独立的函数调用，建议抽象为统一的迁移框架：

```typescript
interface Migration {
  id: string;
  version: number;
  check: () => boolean;
  migrate: () => void;
  rollback?: () => void;
}

const migrations: Migration[] = [
  // 注册迁移
];
```

#### 6.3.2 迁移日志增强

当前仅记录成功/失败事件，建议增加：
- 迁移前后状态快照（用于调试）
- 迁移耗时统计
- 迁移影响的用户数统计

#### 6.3.3 测试覆盖

建议增加：
- 各迁移的单元测试（模拟不同配置状态）
- 迁移顺序的集成测试
- 降级-升级场景的端到端测试

#### 6.3.4 文档化

- 在 `GlobalConfig` 类型中为每个字段添加 JSDoc，说明迁移状态
- 维护迁移历史文档（CHANGELOG 风格）

### 6.4 相关 TODO

代码中发现的待办事项：

1. **main.tsx:323** - `@[MODEL LAUNCH]: Consider any migrations you may need for model strings. See migrateSonnet1mToSonnet45.ts for an example.`

2. **migrateFennecToOpus.ts** - Fennec 别名迁移仅针对 Ant 用户，未来可能需要移除

3. **resetAutoModeOptInForDefaultOffer.ts** - 功能标志 `TRANSCRIPT_CLASSIFIER` 稳定后可简化

---

## 附录：文件引用索引

### 本目录文件

```
src/migrations/
├── migrateAutoUpdatesToSettings.ts
├── migrateBypassPermissionsAcceptedToSettings.ts
├── migrateEnableAllProjectMcpServersToSettings.ts
├── migrateFennecToOpus.ts
├── migrateLegacyOpusToCurrent.ts
├── migrateOpusToOpus1m.ts
├── migrateReplBridgeEnabledToRemoteControlAtStartup.ts
├── migrateSonnet1mToSonnet45.ts
├── migrateSonnet45ToSonnet46.ts
├── resetAutoModeOptInForDefaultOffer.ts
└── resetProToOpusDefault.ts
```

### 外部依赖文件

```
src/
├── main.tsx
├── hooks/notifs/useModelMigrationNotifications.tsx
├── services/analytics/index.ts
└── utils/
    ├── auth.ts
    ├── config.ts
    ├── log.ts
    ├── model/
    │   ├── model.ts
    │   └── providers.ts
    ├── permissions/permissionSetup.ts
    ├── releaseNotes.ts
    └── settings/
        └── settings.ts
```
