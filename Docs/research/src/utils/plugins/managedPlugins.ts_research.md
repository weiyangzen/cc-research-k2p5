# managedPlugins.ts 深度研究文档

## 文件元数据
- **路径**: `src/utils/plugins/managedPlugins.ts`
- **大小**: 877 bytes
- **核心职责**: 获取由组织策略（远程管理设置）锁定的插件名称集合

---

## 一、场景与职责

### 1.1 功能定位
本模块是 Claude Code **企业策略管理**的辅助工具，负责：
1. 读取远程管理设置（`policySettings.enabledPlugins`）
2. 识别被组织策略锁定的插件名称
3. 区分策略管理的插件（布尔值）和旧版格式（owner/repo 数组）

### 1.2 业务场景
- **企业部署**: 组织通过远程管理强制启用/禁用特定插件
- **策略合规**: 确保用户无法修改策略锁定的插件状态
- **UI 展示**: 在插件管理界面标识策略管理的插件

---

## 二、功能点目的

### 2.1 策略插件识别
从 `policySettings.enabledPlugins` 中提取策略管理的插件：
- **有效格式**: `pluginName@marketplaceName: boolean`（布尔值）
- **无效格式**: `owner/repo` 字符串数组（旧版，不保护）
- **返回值**: 插件名称集合（不含市场和布尔值）

### 2.2 保护范围
策略管理的插件：
- **UI 锁定**: 用户无法通过界面启用/禁用
- **CLI 保护**: 命令行操作受限
- **配置持久**: 即使用户手动修改配置，策略设置优先

---

## 三、具体技术实现

### 3.1 核心函数

#### 3.1.1 `getManagedPluginNames`
```typescript
export function getManagedPluginNames(): Set<string> | null
```

**实现逻辑**:
```typescript
export function getManagedPluginNames(): Set<string> | null {
  const enabledPlugins = getSettingsForSource('policySettings')?.enabledPlugins
  if (!enabledPlugins) {
    return null  // 无策略设置，返回 null
  }
  
  const names = new Set<string>()
  for (const [pluginId, value] of Object.entries(enabledPlugins)) {
    // 仅保护 plugin@marketplace 布尔值格式
    // 旧版 owner/repo 数组格式不保护
    if (typeof value !== 'boolean' || !pluginId.includes('@')) {
      continue
    }
    const name = pluginId.split('@')[0]
    if (name) {
      names.add(name)
    }
  }
  
  return names.size > 0 ? names : null
}
```

**返回值说明**:
| 返回值 | 含义 |
|--------|------|
| `null` | 无策略设置，或策略未声明插件条目 |
| `Set<string>` | 策略管理的插件名称集合 |
| 空 `Set` | 策略存在但无有效插件条目，返回 `null` |

### 3.2 输入格式解析

#### 3.2.1 有效输入示例
```typescript
// policySettings.enabledPlugins
{
  "typescript@claude-code-marketplace": true,   // ✓ 有效，加入集合
  "python@claude-code-marketplace": false,      // ✓ 有效，加入集合（禁用也是管理）
  "rust@anthropic-marketplace": true            // ✓ 有效，加入集合
}
// 返回: Set {"typescript", "python", "rust"}
```

#### 3.2.2 无效输入示例
```typescript
// policySettings.enabledPlugins
{
  "anthropics/claude-code-plugins": ["plugin1", "plugin2"],  // ✗ 旧版数组格式，跳过
  "custom-plugin": true,                                      // ✗ 无 @，跳过
  "invalid@": true                                            // ✗ @ 后为空，name 为空字符串
}
// 返回: null（无有效条目）
```

---

## 四、关键代码路径与文件引用

### 4.1 入口点
| 函数 | 导出类型 | 调用方 |
|------|----------|--------|
| `getManagedPluginNames` | sync | `src/utils/plugins/pluginLoader.ts`, `src/utils/plugins/pluginInstallationHelpers.ts`, `src/services/plugins/pluginCliCommands.ts`, `src/main.tsx` |

### 4.2 关键依赖
```typescript
import { getSettingsForSource } from '../settings/settings.js'
```

### 4.3 文件引用关系
```
managedPlugins.ts
  └── ../settings/settings.js  # getSettingsForSource
```

---

## 五、依赖与外部交互

### 5.1 上游依赖（被调用）
| 模块 | 用途 |
|------|------|
| `settings/settings.ts` | 读取策略设置（policySettings） |

### 5.2 下游消费者（调用方）
| 模块 | 用途 |
|------|------|
| `pluginLoader.ts` | 加载插件时检查策略锁定状态 |
| `pluginInstallationHelpers.ts` | 安装/卸载插件时检查策略限制 |
| `pluginCliCommands.ts` | CLI 命令中检查策略限制 |
| `main.tsx` | 主流程中检查策略设置 |

### 5.3 设置交互
```typescript
// 设置层级结构
settings
└── policySettings (远程管理设置)
    └── enabledPlugins: Record<string, boolean | string[]>
        ├── "plugin@marketplace": boolean  // 新版格式，受保护
        └── "owner/repo": string[]          // 旧版格式，不受保护
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 格式识别局限
- **问题**: 仅识别 `plugin@marketplace: boolean` 格式
- **风险**: 其他等价格式（如字符串 "true"/"false"）被忽略
- **缓解**: 文档明确格式要求，远程管理系统统一生成

#### 6.1.2 名称提取简化
- **问题**: 仅提取 `@` 前的部分作为名称
- **风险**: 复杂插件 ID（如 `@scope/plugin@marketplace`）处理不正确
- **现状**: 当前插件命名规范不支持 scope，风险较低

### 6.2 边界情况

| 场景 | 处理方式 |
|------|----------|
| 无 policySettings | 返回 null |
| enabledPlugins 为空对象 | 返回 null |
| 值为非布尔值 | 跳过 |
| pluginId 不含 @ | 跳过 |
| @ 前为空字符串 | 不加入集合 |
| 所有条目都无效 | 返回 null（非空 Set） |

### 6.3 改进建议

#### 6.3.1 功能增强
1. **范围支持**: 支持 npm scope 格式的插件名（`@scope/name@marketplace`）
2. **版本锁定**: 支持策略锁定特定版本
3. **策略来源**: 返回策略来源信息（哪个组织/管理员设置）
4. **审计日志**: 记录策略变更历史

#### 6.3.2 健壮性
1. **格式验证**: 使用 Zod Schema 验证 enabledPlugins 格式
2. **错误报告**: 返回无效条目列表，便于调试
3. **向后兼容**: 明确处理旧版数组格式的迁移路径

#### 6.3.3 性能
1. **结果缓存**: 策略设置不频繁变更，可缓存结果
2. **惰性加载**: 仅在需要时读取策略设置

### 6.4 代码质量

#### 6.4.1 当前实现特点
- **简洁**: 仅 27 行代码，职责单一
- **防御性**: 多处空值检查
- **明确**: 注释清晰说明保护范围

#### 6.4.2 潜在改进
1. **常量提取**: `'policySettings'` 和 `'@'` 可提取为常量
2. **类型安全**: 返回值 `Set<string> | null` 可改为 `Set<string>`（空 Set 表示无管理）
3. **文档**: JSDoc 可补充示例和异常说明

---

## 七、附录

### 7.1 调用示例
```typescript
// 检查插件是否受策略管理
const managedNames = getManagedPluginNames()
if (managedNames?.has('typescript')) {
  // typescript 插件受策略管理，禁止用户修改
  showLockIcon()
  disableToggle()
}
```

### 7.2 策略设置完整示例
```json
{
  "policySettings": {
    "enabledPlugins": {
      "typescript@claude-code-marketplace": true,
      "python@claude-code-marketplace": true,
      "rust@claude-code-marketplace": false
    },
    "strictKnownMarketplaces": [
      { "source": "github", "repo": "anthropics/claude-code-marketplace" }
    ],
    "blockedMarketplaces": []
  }
}
```

### 7.3 与其他模块的协作
```
┌─────────────────────┐
│  Remote Management  │
│  (Admin Console)    │
└──────────┬──────────┘
           │ writes
           ▼
┌─────────────────────┐
│  policySettings     │
│  (settings.json)    │
└──────────┬──────────┘
           │ reads
           ▼
┌─────────────────────┐
│  getManagedPluginNames()  │
│  (managedPlugins.ts)│
└──────────┬──────────┘
           │ returns Set<string> | null
           ▼
┌─────────────────────┐
│  pluginLoader.ts    │
│  pluginInstallationHelpers.ts │
│  pluginCliCommands.ts│
└─────────────────────┘
```
