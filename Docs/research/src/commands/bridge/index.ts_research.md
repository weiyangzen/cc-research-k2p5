# 研究文档: src/commands/bridge/index.ts

## 场景与职责

`index.ts` 是 `/remote-control` 命令的入口文件，负责定义命令元数据和懒加载配置。它遵循 Claude Code CLI 的命令注册模式，将命令定义与实现分离。

**主要职责：**
1. **命令元数据定义**：定义命令名称、别名、描述、参数提示等
2. **功能开关控制**：基于 `BRIDGE_MODE` 特性标志和桥接启用状态控制命令可见性
3. **懒加载配置**：延迟加载实际的命令实现（`bridge.tsx`）以优化启动性能
4. **命令注册**：导出符合 `Command` 类型的命令对象供 `commands.ts` 使用

**使用场景：**
- CLI 启动时注册所有可用命令
- 用户在命令行输入 `/remote-control` 或 `/rc`
- 帮助系统显示可用命令列表
- 命令自动补全功能

---

## 功能点目的

### 1. 命令定义对象

**目的**：提供符合 `Command` 接口的标准化命令定义。

**关键属性：**
- `type: 'local-jsx'` - 命令类型为本地 JSX 组件
- `name: 'remote-control'` - 主命令名称
- `aliases: ['rc']` - 命令别名，用户可使用 `/rc` 快捷输入
- `description` - 命令描述，显示在帮助中
- `argumentHint: '[name]'` - 参数提示，表示可选的会话名称

### 2. 动态启用控制

**目的**：根据运行时条件动态控制命令的可用性和可见性。

**控制逻辑：**
- `isEnabled()` - 决定命令是否可用（基于 `BRIDGE_MODE` 标志和桥接启用状态）
- `isHidden` - 决定命令是否在帮助/补全中隐藏（与 `isEnabled` 同步）
- `immediate: true` - 命令立即执行，不等待停止点

### 3. 懒加载实现

**目的**：延迟加载重型依赖，优化 CLI 启动性能。

**机制：**
```typescript
load: () => import('./bridge.js')
```
- 使用动态 `import()` 在命令首次调用时加载 `bridge.tsx`
- 避免启动时加载不必要的代码

---

## 具体技术实现

### 关键流程

#### 1. 命令注册流程

```
CLI 启动
    ↓
commands.ts 导入命令
    ↓
feature('BRIDGE_MODE') 检查
    ├── false → bridge = null
    └── true → require('./commands/bridge/index.js')
                ↓
        创建命令对象
                ↓
        添加到 COMMANDS 数组
                ↓
        用户输入 /remote-control
                ↓
        调用 load() 动态导入 bridge.js
                ↓
        执行 bridge.tsx 中的 call() 函数
```

#### 2. 启用状态检查流程

```
调用 isEnabled()
    ↓
检查 feature('BRIDGE_MODE')
    ├── false → 返回 false（命令不可用）
    └── true → 调用 isBridgeEnabled()
                    ↓
            检查 isClaudeAISubscriber()
            检查 GrowthBook flag 'tengu_ccr_bridge'
                    ↓
            返回最终启用状态
```

### 数据结构

#### 命令对象结构

```typescript
const bridge = {
  type: 'local-jsx',           // 命令类型
  name: 'remote-control',      // 命令名称
  aliases: ['rc'],             // 别名数组
  description: 'Connect this terminal for remote-control sessions',
  argumentHint: '[name]',      // 参数提示
  isEnabled: () => boolean,    // 启用检查函数
  get isHidden() {             // 可见性控制（getter）
    return !isEnabled()
  },
  immediate: true,             // 立即执行标志
  load: () => Promise<LocalJSXCommandModule>, // 懒加载函数
} satisfies Command
```

#### Command 类型定义（来自 src/types/command.ts）

```typescript
type LocalJSXCommand = {
  type: 'local-jsx'
  load: () => Promise<LocalJSXCommandModule>
}

type CommandBase = {
  availability?: CommandAvailability[]
  description: string
  isEnabled?: () => boolean
  isHidden?: boolean
  name: string
  aliases?: string[]
  argumentHint?: string
  immediate?: boolean
  // ... 其他属性
}

type Command = CommandBase & (PromptCommand | LocalCommand | LocalJSXCommand)
```

### 协议与命令

#### 特性标志

```typescript
feature('BRIDGE_MODE')  // 编译时特性标志，控制桥接功能是否包含在构建中
```

#### 运行时检查

```typescript
isBridgeEnabled()  // 运行时检查，考虑用户订阅状态和 GrowthBook 配置
```

---

## 关键代码路径与文件引用

### 核心文件依赖

| 文件路径 | 用途 |
|---------|------|
| `src/bridge/bridgeEnabled.ts` | `isBridgeEnabled()` 函数 |
| `src/commands.ts` | 命令注册和加载 |
| `src/types/command.ts` | `Command` 类型定义 |

### 关键代码片段

#### 命令定义 (行 12-24)

```typescript
const bridge = {
  type: 'local-jsx',
  name: 'remote-control',
  aliases: ['rc'],
  description: 'Connect this terminal for remote-control sessions',
  argumentHint: '[name]',
  isEnabled,
  get isHidden() {
    return !isEnabled()
  },
  immediate: true,
  load: () => import('./bridge.js'),
} satisfies Command
```

#### 启用检查 (行 5-10)

```typescript
function isEnabled(): boolean {
  if (!feature('BRIDGE_MODE')) {
    return false
  }
  return isBridgeEnabled()
}
```

#### 命令加载（在 commands.ts 中）

```typescript
// commands.ts 行 73-75
const bridge = feature('BRIDGE_MODE')
  ? require('./commands/bridge/index.js').default
  : null

// commands.ts 行 326
...(bridge ? [bridge] : []),
```

---

## 依赖与外部交互

### 外部依赖

1. **bun:bundle**：
   - `feature()` 函数用于编译时特性标志检查

2. **bridgeEnabled 模块**：
   - `isBridgeEnabled()` 运行时功能开关检查

### 内部模块交互

```
index.ts
    ├── 导入 ──▶ bridgeEnabled.ts (isBridgeEnabled)
    ├── 导出 ──▶ commands.ts (命令对象)
    └── 懒加载 ──▶ bridge.tsx (实际实现)
```

### 构建时行为

```
外部构建（BRIDGE_MODE=false）：
    - feature('BRIDGE_MODE') 返回 false
    - isEnabled() 始终返回 false
    - 命令不包含在构建中
    - bridge.tsx 代码被摇树优化移除

内部构建（BRIDGE_MODE=true）：
    - feature('BRIDGE_MODE') 返回 true
    - isEnabled() 运行时检查订阅状态
    - 命令包含在构建中
    - 仅对符合条件的用户可见
```

---

## 风险、边界与改进建议

### 已知风险

1. **特性标志与运行时检查分离**：
   - `feature('BRIDGE_MODE')` 是编译时常量
   - `isBridgeEnabled()` 是运行时检查
   - 两者不一致可能导致命令显示但功能不可用

2. **懒加载失败**：
   - `import('./bridge.js')` 可能失败（文件缺失、语法错误等）
   - 当前没有错误处理机制
   - 失败会导致命令无法执行且无用户反馈

3. **循环依赖风险**：
   - `bridgeEnabled.ts` 可能依赖其他模块
   - 需要确保不会在模块加载时产生循环依赖

### 边界情况

1. **命令别名冲突**：
   - `/rc` 别名可能与其他命令冲突
   - 当前由 `commands.ts` 中的命令解析逻辑处理

2. **非交互式模式**：
   - `immediate: true` 确保命令立即执行
   - 适用于 TUI 环境，但在纯 CLI 模式下行为可能不同

3. **热重载**：
   - 开发模式下代码热重载时，懒加载可能加载旧版本
   - 需要重启 CLI 才能获取最新代码

### 改进建议

1. **错误处理增强**：
   ```typescript
   // 建议：添加加载错误处理
   load: async () => {
     try {
       return await import('./bridge.js')
     } catch (error) {
       logError('Failed to load remote-control command:', error)
       throw new Error('Remote Control command is temporarily unavailable')
     }
   }
   ```

2. **类型安全增强**：
   ```typescript
   // 建议：显式返回类型
   const bridge: Command = { ... }
   export default bridge
   ```

3. **日志记录**：
   - 添加调试日志记录命令启用状态
   - 便于排查用户报告的问题

4. **文档完善**：
   - 添加 JSDoc 注释说明命令用途
   - 说明 `immediate: true` 的影响

5. **测试覆盖**：
   - 建议添加单元测试：
     - `isEnabled()` 在 `BRIDGE_MODE=false` 时返回 false
     - `isEnabled()` 在 `BRIDGE_MODE=true` 且桥接启用时返回 true
     - `isHidden` getter 与 `isEnabled` 同步
     - 懒加载正确返回模块

6. **性能优化**：
   - 考虑预加载策略，在用户可能使用时提前加载
   - 例如：检测到用户输入 `/r` 时预加载

```typescript
// 预加载示例
let preloadPromise: Promise<typeof import('./bridge.js')> | null = null

export function preloadBridge(): void {
  if (!preloadPromise && isEnabled()) {
    preloadPromise = import('./bridge.js')
  }
}

load: () => preloadPromise ?? import('./bridge.js')
```
