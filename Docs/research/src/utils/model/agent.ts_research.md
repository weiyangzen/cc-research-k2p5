# agent.ts 研究文档

## 场景与职责

`agent.ts` 负责管理 Claude Code 中子代理（subagent）的模型选择逻辑。当用户创建子代理（Agent）时，需要确定该子代理使用哪个 AI 模型。这个模块处理：

1. **子代理模型继承机制**：子代理可以继承父线程的模型，也可以独立配置
2. **Bedrock 跨区域推理前缀继承**：确保子代理使用与父模型相同的区域配置
3. **工具指定模型处理**：支持工具调用时指定特定模型
4. **模型别名匹配**：处理 `opus`、`sonnet`、`haiku` 等别名与父模型的匹配

## 功能点目的

### 1. 默认子代理模型
- `getDefaultSubagentModel()`: 返回 `'inherit'`，表示默认继承父线程模型

### 2. 代理模型解析
- `getAgentModel()`: 核心函数，根据多种输入确定子代理应使用的实际模型
  - 优先检查 `CLAUDE_CODE_SUBAGENT_MODEL` 环境变量
  - 处理工具指定的模型（`toolSpecifiedModel`）
  - 处理 `inherit` 继承逻辑
  - 处理 Bedrock 跨区域前缀继承

### 3. 模型别名匹配
- `aliasMatchesParentTier()`: 检查别名是否与父模型属于同一级别
  - 例如：父模型是 `claude-opus-4-6`，子代理配置 `opus` 别名时，直接继承父模型而非解析为默认 Opus
  - 防止意外的模型降级（如 Vertex 用户使用 Opus 4.6，子代理不应降级到 3P 默认版本）

### 4. 显示功能
- `getAgentModelDisplay()`: 生成用户友好的模型显示名称
- `getAgentModelOptions()`: 返回可供选择的模型选项列表

## 具体技术实现

### 关键流程：getAgentModel

```
输入: agentModel, parentModel, toolSpecifiedModel?, permissionMode?

1. 检查 CLAUDE_CODE_SUBAGENT_MODEL 环境变量 → 直接返回
2. 提取父模型的 Bedrock 区域前缀（如 eu., us.）
3. 定义 applyParentRegionPrefix 辅助函数：
   - 仅对 Bedrock 且父模型有区域前缀时生效
   - 如果原始模型已带区域前缀，保留原样（防止数据驻留违规）
4. 如果提供了 toolSpecifiedModel:
   - 检查是否与父模型同级 → 返回 parentModel
   - 否则解析并应用区域前缀
5. 处理 agentModel 为 'inherit' 的情况:
   - 调用 getRuntimeMainLoopModel() 进行运行时解析
6. 检查别名匹配 → 返回 parentModel
7. 解析用户指定模型并应用区域前缀
```

### 数据结构

```typescript
// 代理模型选项
export type AgentModelAlias = 'sonnet' | 'opus' | 'haiku' | 'best' | 'sonnet[1m]' | 'opus[1m]' | 'opusplan' | 'inherit'

export type AgentModelOption = {
  value: AgentModelAlias
  label: string
  description: string
}
```

### Bedrock 区域前缀处理

```typescript
// 提取父模型区域前缀
const parentRegionPrefix = getBedrockRegionPrefix(parentModel)

// 应用到子代理模型
if (parentRegionPrefix && getAPIProvider() === 'bedrock') {
  if (getBedrockRegionPrefix(originalSpec)) return resolvedModel
  return applyBedrockRegionPrefix(resolvedModel, parentRegionPrefix)
}
```

## 关键代码路径与文件引用

### 导出函数
| 函数 | 行号 | 用途 |
|------|------|------|
| `getDefaultSubagentModel` | 25-27 | 获取默认子代理模型 |
| `getAgentModel` | 37-95 | 核心模型解析函数 |
| `getAgentModelDisplay` | 124-129 | 显示名称生成 |
| `getAgentModelOptions` | 134-157 | 模型选项列表 |

### 依赖导入
| 导入 | 来源 | 用途 |
|------|------|------|
| `PermissionMode` | `../permissions/PermissionMode.js` | 权限模式类型 |
| `capitalize` | `../stringUtils.js` | 字符串首字母大写 |
| `MODEL_ALIASES` | `./aliases.js` | 模型别名常量 |
| `applyBedrockRegionPrefix`, `getBedrockRegionPrefix` | `./bedrock.js` | Bedrock 区域前缀处理 |
| `getCanonicalName`, `getRuntimeMainLoopModel`, `parseUserSpecifiedModel` | `./model.js` | 模型解析核心函数 |
| `getAPIProvider` | `./providers.js` | 获取 API 提供商 |

### 调用方（通过 Grep 发现）
- `src/tools/AgentTool/AgentTool.tsx` - 创建子代理时调用
- `src/tools/AgentTool/runAgent.ts` - 运行子代理时调用
- `src/tools/shared/spawnMultiAgent.ts` - 多代理并行执行
- `src/components/agents/generateAgent.ts` - 生成代理配置
- `src/components/agents/ModelSelector.tsx` - 代理模型选择器 UI

## 依赖与外部交互

### 与 bedrock.ts 的交互
- 使用 `getBedrockRegionPrefix()` 提取区域前缀
- 使用 `applyBedrockRegionPrefix()` 应用区域前缀到模型 ID
- 确保 IAM 权限与跨区域推理配置一致

### 与 model.ts 的交互
- 使用 `parseUserSpecifiedModel()` 解析用户输入的模型别名
- 使用 `getRuntimeMainLoopModel()` 处理运行时模型选择
- 使用 `getCanonicalName()` 获取模型的规范名称

### 与 providers.ts 的交互
- 使用 `getAPIProvider()` 检测当前是否为 Bedrock 环境

### 环境变量依赖
- `CLAUDE_CODE_SUBAGENT_MODEL`: 强制指定子代理模型

## 风险、边界与改进建议

### 风险点

1. **区域前缀冲突**
   - 如果用户显式指定了带区域前缀的模型，代码会保留用户选择
   - 风险：用户可能无意中选择与父模型不同的区域，导致 IAM 权限问题

2. **模型降级风险**
   - `aliasMatchesParentTier` 防止了意外的模型降级
   - 但仅处理 `opus`、`sonnet`、`haiku` 三个基础别名，不处理 `[1m]` 变体

3. **环境变量覆盖**
   - `CLAUDE_CODE_SUBAGENT_MODEL` 可以覆盖所有其他逻辑
   - 可能导致与预期不符的行为

### 边界情况

1. **非 Bedrock 环境**
   - 在非 Bedrock 环境下，区域前缀逻辑被跳过
   
2. **工具指定模型与父模型同级**
   - 直接返回父模型，避免不必要的模型切换

3. **`inherit` 模式**
   - 需要运行时解析，支持 `opusplan` 等复杂逻辑

### 改进建议

1. **增强日志记录**
   - 当前模型选择过程缺乏详细的调试日志
   - 建议添加 `logForDebugging` 调用追踪决策过程

2. **配置验证**
   - 可以添加对 `CLAUDE_CODE_SUBAGENT_MODEL` 环境变量的有效性验证

3. **文档完善**
   - 区域前缀继承逻辑较为复杂，建议添加更多内联注释说明 IAM 权限关联

4. **测试覆盖**
   - 未发现专门的测试文件
   - 建议添加单元测试覆盖各种模型组合场景
