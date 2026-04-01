# src/outputStyles 目录研究文档

## 概述

`src/outputStyles` 目录是 Claude Code CLI 中负责**输出样式（Output Style）**加载与管理的核心模块。输出样式是一种可配置的提示词（prompt）机制，允许用户通过预定义的样式来改变 Claude 的响应风格和行为模式。

---

## 场景与职责

### 核心职责

1. **项目级输出样式加载**：从项目目录中的 `.claude/output-styles/` 加载自定义输出样式
2. **用户级输出样式加载**：从用户主目录 `~/.claude/output-styles/` 加载个人输出样式
3. **样式合并与优先级处理**：处理多个来源的样式，按优先级合并
4. **缓存管理**：提供样式缓存的清除机制

### 使用场景

- **开发团队共享样式**：项目可以通过 `.claude/output-styles/*.md` 定义团队统一的输出风格
- **个人偏好设置**：用户可以在 `~/.claude/output-styles/` 中定义个人偏好的输出风格
- **插件扩展**：插件可以通过 `output-styles/` 目录提供额外的输出样式

---

## 功能点目的

### 1. 输出样式定义

输出样式是通过 Markdown 文件定义的，每个文件包含：

- **Frontmatter 元数据**：
  - `name`: 样式显示名称
  - `description`: 样式描述
  - `keep-coding-instructions`: 是否保留编码指令（布尔值或字符串）
  - `force-for-plugin`: （仅插件样式）启用插件时是否强制应用此样式

- **内容主体**：作为系统提示词（system prompt）附加到 Claude 的指令中

### 2. 样式优先级

样式按以下优先级从低到高排列（高优先级覆盖低优先级）：

1. 内置样式（built-in）：`default`, `Explanatory`, `Learning`
2. 插件样式（plugin）：来自启用的插件
3. 用户设置样式（userSettings）：`~/.claude/output-styles/`
4. 项目设置样式（projectSettings）：项目 `.claude/output-styles/`
5. 托管策略样式（policySettings）：企业管理的设置

### 3. 内置输出样式

位于 `src/constants/outputStyles.ts`：

| 样式名称 | 描述 | 特点 |
|---------|------|------|
| `default` | 默认样式 | 无额外提示词，标准 Claude 行为 |
| `Explanatory` | 解释性样式 | 提供教育性见解，解释实现选择 |
| `Learning` | 学习样式 | 暂停并请求用户编写小段代码进行实践 |

---

## 具体技术实现

### 数据结构

```typescript
// src/constants/outputStyles.ts
export type OutputStyleConfig = {
  name: string                    // 样式名称
  description: string             // 样式描述
  prompt: string                  // 提示词内容
  source: SettingSource | 'built-in' | 'plugin'  // 来源
  keepCodingInstructions?: boolean // 是否保留编码指令
  forceForPlugin?: boolean        // 插件是否强制启用（仅插件样式）
}

export type OutputStyles = {
  readonly [K in OutputStyle]: OutputStyleConfig | null
}
```

### 关键流程

#### 1. 加载项目/用户输出样式

**文件**：`src/outputStyles/loadOutputStylesDir.ts`

```typescript
export const getOutputStyleDirStyles = memoize(
  async (cwd: string): Promise<OutputStyleConfig[]> => {
    // 1. 使用 markdownConfigLoader 加载所有 markdown 文件
    const markdownFiles = await loadMarkdownFilesForSubdir('output-styles', cwd)
    
    // 2. 解析每个文件的 frontmatter 和内容
    const styles = markdownFiles.map(({ filePath, frontmatter, content, source }) => {
      const styleName = basename(filePath).replace(/\.md$/, '')
      return {
        name: frontmatter['name'] || styleName,
        description: extractDescription(frontmatter, content),
        prompt: content.trim(),
        source,  // 'userSettings' | 'projectSettings' | 'policySettings'
        keepCodingInstructions: parseBoolean(frontmatter['keep-coding-instructions'])
      }
    })
    
    return styles
  }
)
```

**目录遍历逻辑**：
- 从当前工作目录向上遍历到 git 根目录或 home 目录
- 收集所有 `.claude/output-styles/` 目录
- 同时加载 `~/.claude/output-styles/`（用户级）
- 去重：基于文件 inode 检测重复文件（处理符号链接情况）

#### 2. 加载插件输出样式

**文件**：`src/utils/plugins/loadPluginOutputStyles.ts`

```typescript
export const loadPluginOutputStyles = memoize(async (): Promise<OutputStyleConfig[]> => {
  // 1. 获取所有启用的插件
  const { enabled, errors } = await loadAllPluginsCacheOnly()
  
  // 2. 遍历每个插件的 output-styles 目录
  for (const plugin of enabled) {
    // 加载默认 output-styles/ 目录
    if (plugin.outputStylesPath) {
      const styles = await loadOutputStylesFromDirectory(
        plugin.outputStylesPath, 
        plugin.name, 
        loadedPaths
      )
    }
    
    // 加载 manifest 中指定的额外路径
    if (plugin.outputStylesPaths) {
      for (const stylePath of plugin.outputStylesPaths) {
        // 支持目录或单个 .md 文件
      }
    }
  }
  
  // 3. 插件样式名称使用命名空间：{pluginName}:{styleName}
  const name = `${pluginName}:${baseStyleName}`
})
```

#### 3. 合并所有样式

**文件**：`src/constants/outputStyles.ts`

```typescript
export const getAllOutputStyles = memoize(async function getAllOutputStyles(
  cwd: string,
): Promise<{ [styleName: string]: OutputStyleConfig | null }> {
  const customStyles = await getOutputStyleDirStyles(cwd)
  const pluginStyles = await loadPluginOutputStyles()
  
  // 从内置样式开始
  const allStyles = { ...OUTPUT_STYLE_CONFIG }
  
  // 按优先级顺序添加：plugin → user → project → managed
  const styleGroups = [pluginStyles, userStyles, projectStyles, managedStyles]
  for (const styles of styleGroups) {
    for (const style of styles) {
      allStyles[style.name] = style
    }
  }
  
  return allStyles
})
```

#### 4. 获取当前生效样式

**文件**：`src/constants/outputStyles.ts`

```typescript
export async function getOutputStyleConfig(): Promise<OutputStyleConfig | null> {
  const allStyles = await getAllOutputStyles(getCwd())
  
  // 1. 检查是否有插件强制样式（forceForPlugin）
  const forcedStyles = Object.values(allStyles).filter(
    style => style?.source === 'plugin' && style?.forceForPlugin === true
  )
  if (forcedStyles.length > 0) {
    return forcedStyles[0]  // 多个时只取第一个，记录警告日志
  }
  
  // 2. 从用户设置获取选中的样式
  const settings = getSettings_DEPRECATED()
  const outputStyle = settings?.outputStyle || DEFAULT_OUTPUT_STYLE_NAME
  
  return allStyles[outputStyle] ?? null
}
```

#### 5. 应用到系统提示词

**文件**：`src/constants/prompts.ts`

```typescript
function getOutputStyleSection(
  outputStyleConfig: OutputStyleConfig | null,
): string | null {
  if (outputStyleConfig === null) return null
  
  return `# Output Style: ${outputStyleConfig.name}
${outputStyleConfig.prompt}`
}
```

输出样式提示词被注入到系统提示词的动态边界之后，确保样式指令能够覆盖默认行为。

### 缓存机制

```typescript
// src/outputStyles/loadOutputStylesDir.ts
export function clearOutputStyleCaches(): void {
  getOutputStyleDirStyles.cache?.clear?.()
  loadMarkdownFilesForSubdir.cache?.clear?.()
  clearPluginOutputStyleCache()
}

// src/constants/outputStyles.ts
export function clearAllOutputStylesCache(): void {
  getAllOutputStyles.cache?.clear?.()
}
```

缓存清除时机：
- 插件重新加载时 (`/reload-plugins`)
- 设置变更时
- 缓存工具函数被调用时

---

## 关键代码路径与文件引用

### 核心文件

| 文件路径 | 职责 |
|---------|------|
| `src/outputStyles/loadOutputStylesDir.ts` | 加载项目和用户目录的输出样式 |
| `src/constants/outputStyles.ts` | 内置样式定义、样式合并逻辑、获取当前样式 |
| `src/utils/plugins/loadPluginOutputStyles.ts` | 加载插件提供的输出样式 |

### 依赖文件

| 文件路径 | 用途 |
|---------|------|
| `src/utils/markdownConfigLoader.ts` | 通用的 Markdown 配置加载器（frontmatter 解析、目录遍历） |
| `src/utils/frontmatterParser.ts` | YAML frontmatter 解析 |
| `src/utils/plugins/pluginLoader.ts` | 插件加载，检测 `output-styles/` 目录 |
| `src/utils/plugins/schemas.ts` | 插件 manifest schema（包含 `outputStyles` 字段） |
| `src/types/plugin.ts` | `LoadedPlugin` 类型定义（`outputStylesPath`, `outputStylesPaths`） |
| `src/constants/prompts.ts` | 将输出样式注入系统提示词 |

### 消费方

| 文件路径 | 用途 |
|---------|------|
| `src/components/OutputStylePicker.tsx` | UI 组件：输出样式选择器 |
| `src/commands/output-style/index.ts` | `/output-style` 命令（已弃用） |
| `src/utils/promptCategory.ts` | 分析输出样式用于分析归类 |
| `src/utils/plugins/cacheUtils.ts` | 缓存清除时调用 |
| `src/utils/messages.ts` | 消息处理（引用 `OUTPUT_STYLE_CONFIG`） |

---

## 依赖与外部交互

### 上游依赖（输入）

1. **文件系统**：
   - `~/.claude/output-styles/*.md` - 用户级样式
   - `{project}/.claude/output-styles/*.md` - 项目级样式
   - `{plugin}/output-styles/*.md` - 插件样式

2. **配置系统**：
   - `settings.outputStyle` - 用户选择的当前样式名称
   - `enabledPlugins` - 启用的插件列表（影响插件样式加载）

3. **插件系统**：
   - `loadAllPluginsCacheOnly()` - 获取启用的插件
   - `LoadedPlugin.outputStylesPath` - 插件默认样式目录
   - `LoadedPlugin.outputStylesPaths` - 插件额外样式路径

### 下游消费（输出）

1. **提示词系统**：
   - `getOutputStyleConfig()` → `src/constants/prompts.ts` → 系统提示词

2. **UI 组件**：
   - `OutputStylePicker` 组件使用 `getAllOutputStyles()` 列出可选样式

3. **分析系统**：
   - `getQuerySourceForREPL()` 使用输出样式信息进行分析归类

---

## 风险、边界与改进建议

### 已知风险

1. **命名冲突**：
   - 不同来源的样式如果名称相同，高优先级会覆盖低优先级
   - 插件样式使用 `{pluginName}:{styleName}` 命名空间避免冲突
   - 用户/项目样式没有命名空间，可能意外覆盖

2. **缓存一致性**：
   - 样式文件修改后需要手动清除缓存或重启才能生效
   - `loadMarkdownFilesForSubdir` 使用 memoize，缓存键为 `subdir:cwd`

3. **强制样式竞争**：
   - 多个插件设置 `forceForPlugin: true` 时，只取第一个，其他被忽略
   - 仅记录 debug 日志，用户可能不知道有冲突

4. **文件解析失败**：
   - 单个文件解析失败会记录错误并跳过，不影响其他样式加载
   - 但用户可能不知道自己的样式文件有问题

### 边界情况

1. **空目录**：目录存在但没有 `.md` 文件时，返回空数组
2. **无效 frontmatter**：YAML 解析失败时尝试自动修复（引号问题字符），仍失败则跳过该文件
3. **符号链接**：通过 inode 检测去重，避免同一文件通过不同路径被多次加载
4. **Git worktree**：特殊处理 worktree 场景，确保能正确找到主仓库的 `.claude/` 配置

### 改进建议

1. **热重载支持**：
   - 添加文件监视器，样式文件修改时自动清除缓存
   - 或提供 `/reload-output-styles` 命令

2. **冲突提示**：
   - 当检测到同名样式覆盖时，在 UI 中显示警告
   - 特别是用户样式覆盖项目样式时，可能不是预期行为

3. **样式验证**：
   - 添加 schema 验证输出样式 frontmatter
   - 在加载时提供更详细的错误信息

4. **性能优化**：
   - 当前每次调用 `getAllOutputStyles()` 都会合并所有来源
   - 考虑为合并结果也添加缓存层

5. **文档改进**：
   - 在样式选择器 UI 中显示样式的来源（内置/插件/用户/项目）
   - 帮助用户理解为什么某些样式存在

---

## 附录：样式文件示例

```markdown
---
name: "Concise"
description: "Claude provides brief, to-the-point responses"
keep-coding-instructions: true
---

You are a concise coding assistant. Provide brief, direct answers without unnecessary explanations. Focus on code and actionable solutions.
```

```markdown
---
name: "Detailed"
description: "Claude provides comprehensive explanations"
keep-coding-instructions: false
force-for-plugin: true  # 仅插件样式支持
---

You are a thorough coding assistant. Provide detailed explanations, include context about why certain approaches are taken, and offer alternatives when appropriate.
```
