# createMovedToPluginCommand.ts 研究文档

## 场景与职责

`createMovedToPluginCommand` 是一个 **命令工厂函数**，用于创建"已迁移到插件"类型的命令。当某个功能从 Claude Code 核心迁移到插件系统时，使用这个工厂函数创建一个占位命令，引导用户安装和使用插件。

该工厂主要服务于：
- 功能从核心迁移到插件时的平滑过渡
- 为内部用户（ant）和外部用户提供不同的体验
- 在插件市场私有化期间提供临时提示

## 功能点目的

### 1. 迁移引导
- 告知用户该功能已迁移到插件
- 提供插件安装指令
- 说明新命令的使用方式

### 2. 差异化体验
- **内部用户（ant）**：显示插件安装说明和 README 链接
- **外部用户**：在插件市场私有化期间显示临时提示

### 3. 市场私有化支持
- 在插件市场公开前提供临时提示
- 市场公开后可移除临时逻辑

## 具体技术实现

### 关键流程

```
调用 createMovedToPluginCommand(options)
    ↓
返回 Command 对象
    ↓
用户执行命令时：
    ↓
检查 USER_TYPE
    ↓
ant 用户 → 显示插件安装说明
外部用户 → 显示临时提示（或私有化提示）
```

### 数据结构

**Options 类型**：
```typescript
type Options = {
  name: string                    // 命令名称
  description: string             // 命令描述
  progressMessage: string         // 进度消息
  pluginName: string              // 插件名称
  pluginCommand: string           // 插件中的命令名称
  getPromptWhileMarketplaceIsPrivate: (  // 市场私有化期间的提示
    args: string,
    context: ToolUseContext,
  ) => Promise<ContentBlockParam[]>
}
```

**返回的 Command 类型**：
```typescript
return {
  type: 'prompt',
  name,
  description,
  progressMessage,
  contentLength: 0,  // 动态内容
  userFacingName() {
    return name
  },
  source: 'builtin',
  async getPromptForCommand(args, context) {
    if (process.env.USER_TYPE === 'ant') {
      return [{
        type: 'text',
        text: `This command has been moved to a plugin...`
      }]
    }
    return getPromptWhileMarketplaceIsPrivate(args, context)
  },
}
```

### 使用示例

```typescript
// 创建迁移命令
const myMigratedCommand = createMovedToPluginCommand({
  name: 'my-feature',
  description: 'My feature that moved to a plugin',
  progressMessage: 'loading my feature',
  pluginName: 'my-plugin',
  pluginCommand: 'my-feature',
  getPromptWhileMarketplaceIsPrivate: async (args, context) => {
    return [{
      type: 'text',
      text: 'This feature will be available soon via plugins.'
    }]
  },
})
```

### 关键依赖

| 依赖 | 来源 | 用途 |
|------|------|------|
| `ContentBlockParam` | `@anthropic-ai/sdk` | 提示内容类型 |
| `ToolUseContext` | `../Tool.js` | 工具使用上下文 |
| `Command` | `../commands.js` | 命令类型 |

## 关键代码路径与文件引用

### 核心文件
- `src/commands/createMovedToPluginCommand.ts` - 工厂函数实现

### 类型定义
- `src/commands.ts` - `Command` 类型定义
- `src/Tool.ts` - `ToolUseContext` 类型

### 使用场景
该工厂函数在需要迁移命令到插件时使用，例如：
```typescript
// 在 commands.ts 或相关文件中
import { createMovedToPluginCommand } from './createMovedToPluginCommand.js'

export const someMigratedCommand = createMovedToPluginCommand({
  name: 'some-feature',
  description: 'Some feature',
  progressMessage: 'loading',
  pluginName: 'some-plugin',
  pluginCommand: 'some-feature',
  getPromptWhileMarketplaceIsPrivate: async () => [{
    type: 'text',
    text: 'Coming soon...'
  }],
})
```

## 依赖与外部交互

### 外部依赖

1. **Anthropic SDK**
   - 使用 `ContentBlockParam` 类型
   - 用于构建提示内容

2. **环境变量**
   - `USER_TYPE` - 区分内部和外部用户

3. **插件系统**
   - 引用插件名称和命令
   - 链接到插件 README

### 用户类型差异

```typescript
if (process.env.USER_TYPE === 'ant') {
  return [{
    type: 'text',
    text: `This command has been moved to a plugin. Tell the user:

1. To install the plugin, run:
   claude plugin install ${pluginName}@claude-code-marketplace

2. After installation, use /${pluginName}:${pluginCommand} to run this command

3. For more information, see: https://github.com/anthropics/claude-code-marketplace/blob/main/${pluginName}/README.md

Do not attempt to run the command. Simply inform the user about the plugin installation.`,
  }]
}

return getPromptWhileMarketplaceIsPrivate(args, context)
```

## 风险、边界与改进建议

### 已知风险

1. **临时代码长期化**
   - `getPromptWhileMarketplaceIsPrivate` 是临时设计
   - 市场公开后应及时清理

2. **插件市场依赖**
   - 硬编码了 GitHub 仓库链接
   - 如果市场结构变化需要更新

3. **用户体验断裂**
   - 命令迁移可能导致用户困惑
   - 需要清晰的迁移指导

### 边界情况

| 场景 | 处理行为 |
|------|----------|
| USER_TYPE 未设置 | 视为外部用户 |
| 市场已公开 | 应移除临时提示逻辑 |
| 插件不存在 | 依赖用户报告问题 |

### 改进建议

1. **市场公开后清理**
   - 添加 TODO 注释标记清理点
   - 市场公开后移除外部分支

2. **插件验证**
   - 添加插件存在性检查
   - 提供更准确的安装指导

3. **迁移时间线**
   - 显示功能迁移的时间信息
   - 提供过渡期支持

4. **自动安装选项**
   - 提供一键安装插件的选项
   - 简化用户操作

5. **向后兼容**
   - 考虑在插件安装后自动转发命令
   - 减少用户学习成本

### 测试要点

- 内部用户看到的提示内容
- 外部用户看到的提示内容
- 参数传递的正确性
- 返回类型的正确性

### 代码特点

- **简单工厂模式**：纯函数，无副作用
- **条件渲染**：基于 USER_TYPE 的差异化内容
- **临时设计**：预期在市场公开后简化

### 相关功能

- **插件系统** - 命令迁移的目标
- **插件市场** - 插件分发渠道
- **命令注册** - 在 commands.ts 中注册生成的命令
