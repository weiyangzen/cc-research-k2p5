# 研究文档: src/commands/output-style

## 场景与职责

### 命令定位
`output-style` 是一个**已弃用 (Deprecated)** 的本地 JSX 命令，用于告知用户该功能已迁移至 `/config` 命令。该命令在命令列表中被隐藏 (`isHidden: true`)，仅作为向后兼容的占位符存在。

### 历史背景
- **原始功能**: 早期版本允许用户通过 `/output-style` 命令直接修改输出风格
- **迁移原因**: 输出风格配置被整合到统一的 `/config` 配置界面中
- **当前状态**: 命令保留但仅返回弃用提示，引导用户使用新入口

### 业务价值
1. **向后兼容**: 避免老用户因命令消失而产生困惑
2. **用户引导**: 明确告知功能迁移路径
3. **配置集中化**: 所有配置项统一通过 `/config` 管理

---

## 功能点目的

### 核心功能
| 功能 | 说明 |
|------|------|
| 弃用提示 | 当用户执行 `/output-style` 时，显示迁移提示信息 |
| 引导至 /config | 告知用户通过 `/config` 或设置文件修改输出风格 |

### 输出风格系统概述
虽然命令本身已弃用，但"输出风格 (Output Style)"作为系统功能仍然存在，主要包括：

1. **内置风格**:
   - `default`: 默认风格，高效完成编码任务
   - `Explanatory`: 解释性风格，提供教育性见解
   - `Learning`: 学习风格，通过实践帮助用户学习

2. **自定义风格来源**:
   - 项目级: `.claude/output-styles/*.md`
   - 用户级: `~/.claude/output-styles/*.md`
   - 插件级: 通过插件 manifest 声明的 `outputStyles`/`outputStylesPaths`

3. **风格配置存储**:
   - 设置键: `outputStyle` (字符串类型)
   - 存储位置: `~/.claude/settings.json` 或项目 `.claude/settings.json`

---

## 具体技术实现

### 1. 命令定义结构

```typescript
// src/commands/output-style/index.ts
const outputStyle = {
  type: 'local-jsx',           // 本地 JSX 命令类型
  name: 'output-style',        // 命令名称
  description: 'Deprecated: use /config to change output style',
  isHidden: true,              // 隐藏于命令列表
  load: () => import('./output-style.js'),  // 懒加载实现
} satisfies Command
```

### 2. 命令执行逻辑

```typescript
// src/commands/output-style/output-style.tsx
export async function call(onDone: LocalJSXCommandOnDone): Promise<undefined> {
  onDone(
    '/output-style has been deprecated. Use /config to change your output style, or set it in your settings file. Changes take effect on the next session.',
    { display: 'system' }
  );
}
```

**关键特性**:
- 使用 `LocalJSXCommandOnDone` 回调返回结果
- `display: 'system'` 表示以系统消息形式展示
- 无实际业务逻辑，纯提示功能

### 3. 输出风格核心数据结构

```typescript
// src/constants/outputStyles.ts
export type OutputStyleConfig = {
  name: string;                    // 风格名称
  description: string;             // 描述
  prompt: string;                  // 系统提示词内容
  source: SettingSource | 'built-in' | 'plugin';
  keepCodingInstructions?: boolean; // 是否保留编码指令
  forceForPlugin?: boolean;        // 插件是否强制应用此风格
}
```

### 4. 风格加载流程

```
getAllOutputStyles(cwd)
  ├── OUTPUT_STYLE_CONFIG (内置风格)
  ├── getOutputStyleDirStyles(cwd) (目录加载)
  │     └── loadMarkdownFilesForSubdir('output-styles', cwd)
  │           ├── managedSettings (策略设置)
  │           ├── userSettings (用户设置)
  │           └── projectSettings (项目设置)
  └── loadPluginOutputStyles() (插件风格)
        └── 遍历启用的插件
              ├── plugin.outputStylesPath
              └── plugin.outputStylesPaths[]
```

### 5. 风格优先级 (低到高)
1. `built-in` (内置)
2. `plugin` (插件)
3. `userSettings` (用户设置)
4. `projectSettings` (项目设置)
5. `policySettings` (策略/托管设置)

### 6. 应用于系统提示词

```typescript
// src/constants/prompts.ts
async function buildSystemPrompt(...): Promise<string> {
  const outputStyleConfig = await getOutputStyleConfig();
  
  // 输出风格段落
  systemPromptSection('output_style', () =>
    getOutputStyleSection(outputStyleConfig),
  );
  
  // 根据 keepCodingInstructions 决定是否包含编码指令
  outputStyleConfig === null || outputStyleConfig.keepCodingInstructions === true
    ? getSimpleDoingTasksSection()
    : null;
}
```

---

## 关键代码路径与文件引用

### 命令实现文件
| 文件 | 职责 |
|------|------|
| `src/commands/output-style/index.ts` | 命令定义与元数据 |
| `src/commands/output-style/output-style.tsx` | 命令执行逻辑 |

### 注册位置
```typescript
// src/commands.ts (Line 177, 291)
import outputStyle from './commands/output-style/index.js'
// ...
const COMMANDS = memoize((): Command[] => [
  // ...
  outputStyle,
  // ...
])
```

### 输出风格核心模块
| 文件 | 职责 |
|------|------|
| `src/constants/outputStyles.ts` | 内置风格定义、风格合并逻辑、配置获取 |
| `src/outputStyles/loadOutputStylesDir.ts` | 从 `.claude/output-styles` 目录加载风格 |
| `src/utils/plugins/loadPluginOutputStyles.ts` | 从插件加载风格 |
| `src/components/OutputStylePicker.tsx` | 风格选择 UI 组件 |
| `src/components/Settings/Config.tsx` | 配置界面中的风格设置 |

### 风格应用位置
| 文件 | 职责 |
|------|------|
| `src/constants/prompts.ts` | 将输出风格注入系统提示词 |
| `src/utils/promptCategory.ts` | 根据风格确定查询来源分类 |
| `src/utils/messages/systemInit.ts` | 在 SDK init 消息中报告当前风格 |
| `src/utils/attachments.ts` | 输出风格附件处理 |
| `src/utils/messages.ts` | 输出风格消息渲染 |

### 设置定义
```typescript
// src/utils/settings/types.ts (Line 639-642)
outputStyle: z
  .string()
  .optional()
  .describe('Controls the output style for assistant responses'),
```

### 配置类型定义
```typescript
// src/utils/config.ts (Line 181)
export type OutputStyle = string
```

---

## 依赖与外部交互

### 依赖模块

```
src/commands/output-style/
├── index.ts
│   └── ../../commands.js (Command 类型)
└── output-style.tsx
    └── ../../types/command.js (LocalJSXCommandOnDone 类型)
```

### 被依赖方 (输出风格系统)

```
src/commands/output-style (被弃用命令)
    ↑
src/commands.ts (命令注册)
    ↑
src/constants/outputStyles.ts (核心定义)
    ↑
├── src/outputStyles/loadOutputStylesDir.ts (目录加载)
│   └── src/utils/markdownConfigLoader.ts (Markdown 加载)
├── src/utils/plugins/loadPluginOutputStyles.ts (插件加载)
│   └── src/utils/plugins/pluginLoader.ts (插件系统)
└── src/utils/settings/settings.ts (设置读取)
```

### 跨模块交互

| 调用方 | 被调用方 | 目的 |
|--------|----------|------|
| `src/constants/prompts.ts` | `getOutputStyleConfig()` | 获取当前风格配置注入提示词 |
| `src/components/Settings/Config.tsx` | `OutputStylePicker` | 渲染风格选择器 |
| `src/utils/promptCategory.ts` | `getSettings_DEPRECATED()` | 确定查询来源分类 |
| `src/services/compact/microCompact.ts` | `querySource` 匹配 | 根据风格调整压缩策略 |
| `src/services/api/withRetry.ts` | `QuerySource` 集合 | 确定重试策略 |

### 缓存管理
```typescript
// src/utils/plugins/cacheUtils.ts
import { clearAllOutputStylesCache } from '../../constants/outputStyles.js'

// 在插件缓存清理时联动清理输出风格缓存
```

---

## 风险、边界与改进建议

### 当前风险

1. **弃用命令残留**
   - 风险: 长期保留无用代码增加维护负担
   - 现状: 命令仅返回提示，无实际功能
   - 建议: 考虑在主要版本更新中彻底移除

2. **设置分散风险**
   - 风险: `outputStyle` 设置分散在多个文件读取
   - 文件: `outputStyles.ts`, `promptCategory.ts`, `systemInit.ts`, `attachments.ts`
   - 建议: 统一通过 `getOutputStyleConfig()` 获取

3. **缓存一致性**
   - 风险: 风格配置变更后需重启会话生效
   - 代码: `Changes take effect on the next session`
   - 缓解: 提示明确告知用户需重启

### 边界情况

1. **风格名称冲突**
   - 高优先级设置会覆盖低优先级同名风格
   - 插件风格命名空间: `{pluginName}:{styleName}`

2. **强制风格 (forceForPlugin)**
   - 多个插件强制风格时，仅第一个生效
   - 日志警告: `Multiple plugins have forced output styles`

3. **空风格处理**
   - `default` 风格返回 `null`，不添加额外提示词
   - 自定义风格不存在时回退到 `null`

### 改进建议

1. **代码清理**
   ```typescript
   // 建议: 添加版本标记，计划移除
   /**
    * @deprecated Since vX.Y.Z. Will be removed in vX.Y+1.Z. Use /config instead.
    */
   ```

2. **统一配置读取**
   - 将所有直接读取 `settings?.outputStyle` 的代码改为调用 `getOutputStyleConfig()`
   - 确保强制风格逻辑被正确处理

3. **热更新支持**
   - 考虑支持输出风格热更新，无需重启会话
   - 需要清理 `getAllOutputStyles` 的 memoize 缓存

4. **文档完善**
   - 添加自定义输出风格的开发文档
   - 说明 frontmatter 支持的字段: `name`, `description`, `keep-coding-instructions`

5. **测试覆盖**
   - 当前无直接测试文件
   - 建议添加:
     - 风格优先级测试
     - 插件风格加载测试
     - 强制风格冲突测试

---

## 附录: 相关配置示例

### 自定义风格文件示例
```markdown
---
name: "Concise"
description: "Minimal, code-focused responses"
keep-coding-instructions: true
---

Provide extremely concise responses. Focus only on code changes.
Minimize explanations unless explicitly asked.
```

### 插件 manifest 风格声明
```json
{
  "name": "my-plugin",
  "outputStyles": "./custom-styles",
  "outputStylesPaths": ["./extra-styles", "./single-style.md"]
}
```

### 设置文件配置
```json
{
  "outputStyle": "Explanatory"
}
```
