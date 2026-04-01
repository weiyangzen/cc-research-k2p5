# projectOnboardingState.ts 研究文档

## 场景与职责

`projectOnboardingState.ts` 是 Claude Code 项目引导状态管理模块，负责管理新项目首次使用时的用户引导流程。该模块跟踪用户是否完成了项目初始化步骤，包括工作区设置和 CLAUDE.md 文件创建。

**核心职责：**
- 定义项目引导的步骤结构（Step）
- 检测当前项目状态（是否为空目录、是否存在 CLAUDE.md）
- 管理引导完成状态的持久化存储
- 控制引导流程的显示逻辑（最多显示4次）

## 功能点目的

### 1. 引导步骤定义
模块定义了两个核心引导步骤：

| 步骤 key | 描述 | 启用条件 | 完成条件 |
|---------|------|---------|---------|
| `workspace` | 要求用户创建新应用或克隆仓库 | 工作区目录为空 | 始终为 false（需用户手动完成） |
| `claudemd` | 运行 /init 创建 CLAUDE.md | 工作区非空 | 检测到 CLAUDE.md 文件存在 |

### 2. 状态持久化
使用 `ProjectConfig` 中的两个字段：
- `hasCompletedProjectOnboarding`: 布尔值，标记引导是否完成
- `projectOnboardingSeenCount`: 数字，记录引导显示次数（上限4次）

### 3. 显示控制逻辑
`shouldShowProjectOnboarding` 函数控制引导是否显示：
- 已完成引导 → 不显示
- 已显示4次 → 不显示
- Demo 模式 → 不显示
- 所有可完成步骤已完成 → 不显示

## 具体技术实现

### 关键数据结构

```typescript
export type Step = {
  key: string           // 步骤标识
  text: string          // 显示文本
  isComplete: boolean   // 是否已完成
  isCompletable: boolean // 是否可自动完成
  isEnabled: boolean    // 是否启用（基于前置条件）
}
```

### 核心流程

1. **步骤状态检测** (`getSteps`):
   ```typescript
   const hasClaudeMd = getFsImplementation().existsSync(
     join(getCwd(), 'CLAUDE.md')
   )
   const isWorkspaceDirEmpty = isDirEmpty(getCwd())
   ```
   使用文件系统操作检测 CLAUDE.md 是否存在，以及工作区是否为空。

2. **完成状态检查** (`isProjectOnboardingComplete`):
   - 过滤出所有 `isCompletable && isEnabled` 的步骤
   - 检查是否所有步骤的 `isComplete` 为 true

3. **状态标记** (`maybeMarkProjectOnboardingComplete`):
   - 使用缓存短路：如果 `hasCompletedProjectOnboarding` 已为 true，直接返回
   - 避免在 REPL 每次提交提示时都进行文件系统检查

4. **显示判断** (`shouldShowProjectOnboarding`):
   - 使用 `memoize` 缓存结果，避免重复计算
   - 同样使用缓存短路优化

## 关键代码路径与文件引用

### 导出函数
| 函数名 | 用途 | 调用方 |
|-------|------|-------|
| `getSteps()` | 获取当前引导步骤状态 | `isProjectOnboardingComplete`, `REPL.tsx` |
| `isProjectOnboardingComplete()` | 检查引导是否完成 | `maybeMarkProjectOnboardingComplete` |
| `maybeMarkProjectOnboardingComplete()` | 标记引导完成 | `REPL.tsx` (每次提交提示时调用) |
| `shouldShowProjectOnboarding()` | 判断是否显示引导 | `LogoV2.tsx`, `terminalSetup.tsx` |
| `incrementProjectOnboardingSeenCount()` | 增加显示计数 | `REPL.tsx` |

### 依赖文件
- `src/utils/config.ts`: `getCurrentProjectConfig`, `saveCurrentProjectConfig`
- `src/utils/cwd.ts`: `getCwd`
- `src/utils/file.ts`: `isDirEmpty`
- `src/utils/fsOperations.ts`: `getFsImplementation`

### 调用方文件
- `src/screens/REPL.tsx`: 主 REPL 界面，控制引导显示和状态更新
- `src/commands/terminalSetup/terminalSetup.tsx`: 终端设置命令
- `src/commands/init.ts`: /init 命令实现
- `src/components/LogoV2/feedConfigs.tsx`: Logo 配置
- `src/components/LogoV2/LogoV2.tsx`: Logo 组件

## 依赖与外部交互

### 配置系统交互
通过 `config.ts` 读写项目配置：
- 读取：`getCurrentProjectConfig()` 获取当前项目配置
- 写入：`saveCurrentProjectConfig()` 更新配置，使用函数式更新模式

### 文件系统交互
- 使用 `getFsImplementation()` 获取文件系统实现（支持抽象/模拟）
- 检测 `CLAUDE.md` 文件是否存在
- 检测工作区目录是否为空

### 与 REPL 的集成
REPL.tsx 在以下时机调用：
1. 首次渲染时检查 `shouldShowProjectOnboarding()`
2. 每次用户提交提示后调用 `maybeMarkProjectOnboardingComplete()`
3. 显示引导后调用 `incrementProjectOnboardingSeenCount()`

## 风险、边界与改进建议

### 潜在风险

1. **缓存一致性风险**
   - `shouldShowProjectOnboarding` 使用 `memoize` 缓存，进程生命周期内只计算一次
   - 如果 CLAUDE.md 在运行时被删除，缓存不会刷新
   - 风险等级：低（引导显示非关键功能）

2. **文件系统竞争条件**
   - `isDirEmpty` 和 `existsSync` 是同步调用，可能在大型目录上阻塞
   - 但工作区目录通常较小，影响有限

3. **配置写入失败**
   - `saveCurrentProjectConfig` 可能因磁盘满或权限问题失败
   - 当前实现无错误处理，失败静默

### 边界情况

1. **空工作区 + 无 CLAUDE.md**
   - 只显示 `workspace` 步骤
   - `claudemd` 步骤被禁用（`isEnabled: false`）

2. **非空工作区 + 有 CLAUDE.md**
   - `workspace` 被禁用
   - `claudemd` 显示为已完成
   - 引导被视为完成

3. **Demo 模式**
   - `process.env.IS_DEMO` 设置时，引导永远不显示

### 改进建议

1. **添加缓存失效机制**
   ```typescript
   // 建议：在文件变更时清除缓存
   export function invalidateOnboardingCache() {
     shouldShowProjectOnboarding.cache.clear?.()
   }
   ```

2. **错误处理增强**
   ```typescript
   // 建议：在 maybeMarkProjectOnboardingComplete 中添加 try-catch
   try {
     saveCurrentProjectConfig(...)
   } catch (error) {
     logError(error)
   }
   ```

3. **性能优化**
   - `isDirEmpty` 每次调用都扫描目录，对于大型目录可能较慢
   - 考虑添加目录大小缓存或异步检测

4. **可扩展性**
   - 当前步骤硬编码，未来可考虑从配置加载
   - 支持插件注册自定义引导步骤

### 测试建议

1. 单元测试应覆盖：
   - 各种目录状态组合（空/非空 × 有/无 CLAUDE.md）
   - 显示次数上限逻辑
   - 缓存行为验证

2. 集成测试应覆盖：
   - 与 REPL 的完整交互流程
   - 配置持久化验证
