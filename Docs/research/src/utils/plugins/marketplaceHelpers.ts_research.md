# marketplaceHelpers.ts 深度研究文档

## 文件元数据
- **路径**: `src/utils/plugins/marketplaceHelpers.ts`
- **大小**: 18,217 bytes
- **核心职责**: 市场源（Marketplace Source）的策略验证、格式化和错误处理工具集

---

## 一、场景与职责

### 1.1 功能定位
本模块是 Claude Code **插件市场策略层**的核心工具集，负责：
1. **策略验证**: 检查市场源是否符合企业策略（白名单/黑名单）
2. **源格式化**: 将市场源格式化为用户可读的显示字符串
3. **失败处理**: 格式化市场加载失败信息
4. **空状态检测**: 诊断市场不可用的原因
5. **安全验证**: 防止路径遍历和主机模式匹配攻击

### 1.2 业务场景
- **企业策略**: 组织通过白名单/黑名单限制可用市场源
- **市场浏览**: 用户浏览市场时显示源信息和策略限制
- **错误处理**: 市场加载失败时向用户展示友好错误
- **安全审计**: 验证市场源合法性，防止恶意源

---

## 二、功能点目的

### 2.1 策略控制机制

#### 2.1.1 黑名单（Blocklist）
- **优先级**: 最高（优先于白名单检查）
- **匹配规则**: 支持精确匹配和跨源类型匹配（github ↔ git）
- **通配符**: 无 ref/path 约束时匹配所有版本

#### 2.1.2 白名单（Allowlist - strictKnownMarketplaces）
- **匹配方式**: 
  - 精确源匹配（`source`, `github`, `git`, `url` 等）
  - 主机模式匹配（`hostPattern`: 正则匹配主机名）
  - 路径模式匹配（`pathPattern`: 正则匹配文件路径）
- **空列表**: 表示允许所有源

### 2.2 源类型支持
支持 9 种市场源类型：
| 类型 | 说明 | 策略匹配字段 |
|------|------|--------------|
| `github` | GitHub 简写（owner/repo） | `repo`, `ref`, `path` |
| `git` | Git URL（SSH/HTTPS） | `url`, `ref`, `path` |
| `url` | HTTP(S) URL | `url` |
| `npm` | NPM 包 | `package` |
| `file` | 本地文件 | `path` |
| `directory` | 本地目录 | `path` |
| `hostPattern` | 主机正则模式 | `hostPattern` |
| `pathPattern` | 路径正则模式 | `pathPattern` |
| `settings` | 内联设置 | `name`, `plugins` |

### 2.3 失败处理策略
- **优雅降级**: 单个市场失败不影响其他市场
- **错误分类**: 区分警告（部分失败）和错误（全部失败）
- **用户提示**: 提供可操作的错误信息

---

## 三、具体技术实现

### 3.1 核心数据类型

#### 3.1.1 市场源联合类型
```typescript
type MarketplaceSource =
  | { source: 'github'; repo: string; ref?: string; path?: string }
  | { source: 'git'; url: string; ref?: string; path?: string }
  | { source: 'url'; url: string }
  | { source: 'npm'; package: string }
  | { source: 'file'; path: string }
  | { source: 'directory'; path: string }
  | { source: 'hostPattern'; hostPattern: string }
  | { source: 'pathPattern'; pathPattern: string }
  | { source: 'settings'; name: string; plugins: unknown[] }
```

#### 3.1.2 空市场原因类型
```typescript
export type EmptyMarketplaceReason =
  | 'git-not-installed'           // Git 未安装
  | 'all-blocked-by-policy'       // 策略阻止所有市场
  | 'policy-restricts-sources'    // 策略限制源但无匹配
  | 'all-marketplaces-failed'     // 所有市场加载失败
  | 'no-marketplaces-configured'  // 未配置市场
  | 'all-plugins-installed'       // 所有插件已安装
```

### 3.2 关键流程

#### 3.2.1 策略验证流程（`isSourceAllowedByPolicy`）
```
isSourceAllowedByPolicy(source)
  └── isSourceInBlocklist(source) → 在黑名单中？
      └── 是 → 返回 false
      └── 否 → 继续
  └── getStrictKnownMarketplaces() → 获取白名单
      └── null → 返回 true（无限制）
      └── 有值 → 遍历白名单
          ├── hostPattern → doesSourceMatchHostPattern
          ├── pathPattern → doesSourceMatchPathPattern
          └── 其他 → areSourcesEqual
      └── 任一匹配 → 返回 true
      └── 无匹配 → 返回 false
```

#### 3.2.2 黑名单匹配流程（`isSourceInBlocklist`）
```
isSourceInBlocklist(source)
  └── getBlockedMarketplaces() → 获取黑名单
      └── null → 返回 false
      └── 遍历黑名单
          └── areSourcesEquivalentForBlocklist(source, blocked)
              ├── 同类型 → 字段精确匹配
              ├── git vs github → 提取 GitHub repo 比较
              └── github vs git → 同上
      └── 任一匹配 → 返回 true
```

#### 3.2.3 市场加载流程（`loadMarketplacesWithGracefulDegradation`）
```
loadMarketplacesWithGracefulDegradation(config)
  └── 遍历 config 中的每个市场
      ├── isSourceAllowedByPolicy(marketplaceConfig.source)
      │   └── 被阻止 → 跳过
      └── getMarketplace(name)
          ├── 成功 → 加入 marketplaces
          └── 失败 → 加入 failures，记录错误
  └── 返回 { marketplaces, failures }
```

### 3.3 关键函数实现

#### 3.3.1 `areSourcesEqual` - 源相等性判断
```typescript
function areSourcesEqual(a: MarketplaceSource, b: MarketplaceSource): boolean
```
- 首先比较 `source` 类型
- 根据类型比较相关字段
- 对 `settings` 类型使用 `isEqual` 深度比较 `plugins`

#### 3.3.2 `areSourcesEquivalentForBlocklist` - 黑名单等价性
```typescript
function areSourcesEquivalentForBlocklist(
  source: MarketplaceSource,
  blocked: MarketplaceSource,
): boolean
```
- 支持 github ↔ git 跨类型匹配
- 处理 ref/path 约束：
  - 黑名单无约束 → 通配（匹配所有）
  - 黑名单有约束 → 必须精确匹配

#### 3.3.3 `extractHostFromSource` - 主机提取
```typescript
export function extractHostFromSource(source: MarketplaceSource): string | null
```
- **github**: 固定返回 `'github.com'`
- **git**: 支持 SSH（`git@host:path`）和 HTTPS 格式
- **url**: 使用 `URL` 解析主机名
- **其他**: 返回 null

#### 3.3.4 `detectEmptyMarketplaceReason` - 空状态诊断
```typescript
export async function detectEmptyMarketplaceReason({
  configuredMarketplaceCount,
  failedMarketplaceCount,
}): Promise<EmptyMarketplaceReason>
```
诊断优先级：
1. Git 可用性检查
2. 策略限制检查（全部阻止/限制源）
3. 配置状态检查（未配置）
4. 加载失败检查（全部失败）
5. 默认：所有插件已安装

### 3.4 安全机制

#### 3.4.1 路径遍历防护
- `validatePathWithinPlugin`（在其他模块中使用类似逻辑）
- 路径规范化后检查相对路径

#### 3.4.2 正则注入防护
```typescript
function doesSourceMatchHostPattern(source, pattern): boolean {
  try {
    const regex = new RegExp(pattern.hostPattern)
    return regex.test(host)
  } catch {
    // 无效正则 → 记录错误，返回 false
    logError(new Error(`Invalid hostPattern regex: ${pattern.hostPattern}`))
    return false
  }
}
```

---

## 四、关键代码路径与文件引用

### 4.1 入口点
| 函数 | 导出类型 | 调用方 |
|------|----------|--------|
| `formatFailureDetails` | sync | `src/utils/plugins/pluginLoader.ts` |
| `getMarketplaceSourceDisplay` | sync | `src/commands/plugin/ManageMarketplaces.tsx` |
| `createPluginId` | sync | 多处使用 |
| `loadMarketplacesWithGracefulDegradation` | async | `src/commands/plugin/DiscoverPlugins.tsx`, `src/commands/plugin/BrowseMarketplace.tsx` |
| `formatMarketplaceLoadingErrors` | sync | `src/commands/plugin/DiscoverPlugins.tsx` |
| `getStrictKnownMarketplaces` | sync | `src/utils/plugins/pluginLoader.ts`, `src/utils/plugins/loadPluginHooks.ts` |
| `getBlockedMarketplaces` | sync | `src/utils/plugins/pluginLoader.ts` |
| `getPluginTrustMessage` | sync | `src/commands/plugin/PluginTrustWarning.tsx` |
| `getHostPatternsFromAllowlist` | sync | `src/utils/plugins/pluginPolicy.ts` |
| `isSourceInBlocklist` | sync | `src/utils/plugins/pluginLoader.ts` |
| `isSourceAllowedByPolicy` | sync | `src/utils/plugins/pluginLoader.ts`, `src/utils/plugins/marketplaceManager.ts` |
| `formatSourceForDisplay` | sync | `src/utils/plugins/pluginLoader.ts` |
| `detectEmptyMarketplaceReason` | async | `src/commands/plugin/DiscoverPlugins.tsx` |

### 4.2 关键依赖
```typescript
// 核心依赖
import isEqual from 'lodash-es/isEqual.js'
import { getSettingsForSource } from '../settings/settings.js'
import { plural } from '../stringUtils.js'
import { checkGitAvailable } from './gitAvailability.js'
import { getMarketplace } from './marketplaceManager.js'

// 类型定义
import type { KnownMarketplace, MarketplaceSource } from './schemas.js'
```

### 4.3 文件引用关系
```
marketplaceHelpers.ts
  ├── ../settings/settings.js      # getSettingsForSource
  ├── ../stringUtils.js            # plural
  ├── ./gitAvailability.js         # checkGitAvailable
  ├── ./marketplaceManager.js      # getMarketplace
  ├── ./schemas.js                 # MarketplaceSource, KnownMarketplace
  └── ../errors.js, ../log.js      # 错误处理
```

---

## 五、依赖与外部交互

### 5.1 上游依赖（被调用）
| 模块 | 用途 |
|------|------|
| `settings/settings.ts` | 读取策略设置（白名单/黑名单/信任消息） |
| `stringUtils.ts` | 单复数格式化 |
| `gitAvailability.ts` | 检查 Git 可用性 |
| `marketplaceManager.ts` | 获取市场数据 |
| `schemas.ts` | 类型定义 |

### 5.2 下游消费者（调用方）
| 模块 | 用途 |
|------|------|
| `pluginLoader.ts` | 策略验证、错误格式化、源格式化 |
| `marketplaceManager.ts` | 策略验证 |
| `DiscoverPlugins.tsx` | 市场加载、空状态诊断 |
| `BrowseMarketplace.tsx` | 市场加载 |
| `ManageMarketplaces.tsx` | 源显示格式化 |
| `PluginTrustWarning.tsx` | 获取信任消息 |
| `pluginPolicy.ts` | 获取主机模式列表 |

### 5.3 策略设置交互
```typescript
// policySettings 结构
{
  strictKnownMarketplaces: MarketplaceSource[] | undefined,  // 白名单
  blockedMarketplaces: MarketplaceSource[] | undefined,      // 黑名单
  pluginTrustMessage: string | undefined,                    // 自定义信任消息
  enabledPlugins: Record<string, boolean> | undefined        // 启用插件
}
```

---

## 六、风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 正则注入风险
- **位置**: `hostPattern` 和 `pathPattern` 使用用户提供的正则
- **缓解**: `try-catch` 包裹 `new RegExp()`，无效正则记录错误并返回 false
- **风险**: 复杂正则可能导致 ReDoS（正则拒绝服务）

#### 6.1.2 主机提取局限
- **问题**: `extractHostFromSource` 仅支持 github、git、url 类型
- **影响**: npm、file、directory 等类型无法使用 hostPattern 匹配
- **设计**: 符合预期，这些类型确实没有主机概念

#### 6.1.3 跨类型匹配复杂性
- **问题**: github ↔ git 等价性判断逻辑复杂
- **风险**: 边缘情况可能判断错误
- **测试**: 需要充分的测试覆盖各种 URL 格式

### 6.2 边界情况

| 场景 | 处理方式 |
|------|----------|
| 黑名单为空 | `isSourceInBlocklist` 返回 false |
| 白名单为空数组 | `isSourceAllowedByPolicy` 返回 false（阻止所有） |
| 白名单为 null | `isSourceAllowedByPolicy` 返回 true（允许所有） |
| 无效 hostPattern 正则 | 记录错误，返回 false（不匹配） |
| 无效 pathPattern 正则 | 记录错误，返回 false（不匹配） |
| Git 未安装 | `detectEmptyMarketplaceReason` 返回 'git-not-installed' |
| 所有市场失败 | 区分错误类型（警告 vs 错误） |

### 6.3 改进建议

#### 6.3.1 安全增强
1. **ReDoS 防护**: 限制 hostPattern/pathPattern 正则复杂度
2. **URL 规范化**: 统一处理 URL 变体（如尾部斜杠、大小写）
3. **审计日志**: 记录策略匹配决策，便于安全审计

#### 6.3.2 功能扩展
1. **通配符支持**: 支持简单的通配符模式（如 `*.github.com`）
2. **策略继承**: 支持组织层级策略继承
3. **动态策略**: 支持基于时间、用户组的动态策略
4. **策略预览**: 提供策略效果预览工具

#### 6.3.3 性能优化
1. **缓存策略结果**: 缓存源的策略验证结果
2. **预编译正则**: 预编译 hostPattern/pathPattern 正则
3. **并行市场加载**: 市场加载可进一步优化并行度

#### 6.3.4 可观测性
1. **策略命中统计**: 记录策略匹配频率
2. **错误分类**: 细化错误类型，便于监控
3. **调试模式**: 详细日志记录策略决策过程

#### 6.3.5 用户体验
1. **策略说明**: 向用户解释为什么某个源被阻止
2. **一键申请**: 被阻止时提供申请加入白名单的入口
3. **策略可视化**: UI 展示当前生效的策略规则

### 6.4 技术债务
1. **硬编码主机**: `'github.com'` 应提取为常量
2. **类型断言**: 多处使用 `as typeof a` 类型断言，可优化类型设计
3. **重复代码**: `blockedConstraintMatches` 与 `areSourcesEqual` 有重复逻辑
4. **字符串拼接**: 错误消息字符串拼接可模板化

---

## 七、附录

### 7.1 策略配置示例

#### 白名单配置
```json
{
  "policySettings": {
    "strictKnownMarketplaces": [
      { "source": "github", "repo": "anthropics/claude-code-marketplace" },
      { "source": "hostPattern", "hostPattern": "^github\\.com$" },
      { "source": "pathPattern", "pathPattern": "^/opt/company-plugins/" }
    ]
  }
}
```

#### 黑名单配置
```json
{
  "policySettings": {
    "blockedMarketplaces": [
      { "source": "github", "repo": "untrusted/vendor" },
      { "source": "url", "url": "https://untrusted.example.com/marketplace.json" }
    ]
  }
}
```

### 7.2 源匹配示例

| 源 | 黑名单 | 匹配结果 | 说明 |
|----|--------|----------|------|
| `github:anthropics/claude-code` | `github:anthropics/claude-code` | ✗ 阻止 | 精确匹配 |
| `git:git@github.com:anthropics/claude-code.git` | `github:anthropics/claude-code` | ✗ 阻止 | 跨类型匹配 |
| `github:anthropics/claude-code@main` | `github:anthropics/claude-code` | ✗ 阻止 | 无 ref 约束通配 |
| `github:anthropics/claude-code@dev` | `github:anthropics/claude-code@main` | ✓ 允许 | ref 不匹配 |
| `url:https://trusted.com/market.json` | `hostPattern:^trusted\\.com$` | ✓ 允许 | 白名单匹配 |

### 7.3 空状态诊断流程
```
┌─────────────────┐
│ Git 已安装？    │──否──→ 'git-not-installed'
└───────┬─────────┘
        │是
        ▼
┌─────────────────┐
│ 白名单为空数组？│──是──→ 'all-blocked-by-policy'
└───────┬─────────┘
        │否
        ▼
┌─────────────────┐
│ 白名单限制且    │──是──→ 'policy-restricts-sources'
│ 无配置市场？    │
└───────┬─────────┘
        │否
        ▼
┌─────────────────┐
│ 未配置市场？    │──是──→ 'no-marketplaces-configured'
└───────┬─────────┘
        │否
        ▼
┌─────────────────┐
│ 所有市场失败？  │──是──→ 'all-marketplaces-failed'
└───────┬─────────┘
        │否
        ▼
   'all-plugins-installed'
```
