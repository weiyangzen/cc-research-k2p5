# voiceKeyterms.ts 研究文档

## 场景与职责

`voiceKeyterms.ts` 是 Claude Code 语音输入功能的辅助模块，负责为语音识别（STT - Speech-to-Text）引擎提供领域特定的关键词提示。该模块通过向 STT 服务提供关键术语列表，提高技术术语、项目特定词汇的识别准确率。

核心职责：
1. **术语收集**：收集编程和技术领域的专业术语
2. **上下文感知**：结合当前项目信息（项目名、Git 分支、最近文件）生成个性化术语
3. **术语格式化**：将标识符拆分为可识别的单词片段
4. **数量限制**：确保术语数量在 STT 服务限制范围内

该模块被 `useVoice.ts` 调用，在建立语音流连接前异步获取关键术语列表。

## 功能点目的

### 1. 全局关键术语 (GLOBAL_KEYTERMS)
硬编码的编程领域常用术语列表，包含 Deepgram STT 引擎容易识别错误的词汇：

- **编程术语**：MCP、symlink、grep、regex、localhost、codebase
- **技术栈**：TypeScript、JSON、OAuth、webhook、gRPC
- **开发概念**：dotfiles、subagent、worktree

> 注意："Claude" 和 "Anthropic" 已由服务器端作为基础术语提供，无需重复添加。

### 2. 标识符拆分 (`splitIdentifier`)
将代码标识符（camelCase、PascalCase、kebab-case、snake_case）拆分为可识别的单词：

```typescript
// 示例转换
"feat/voice-keyterms" → ["feat", "voice", "keyterms"]
"getUserProfile" → ["get", "User", "Profile"]
"file_reader.ts" → ["file", "reader"]
```

过滤规则：
- 丢弃 2 个字符及以下的片段（避免噪声）
- 丢弃超过 20 个字符的片段（避免异常值）

### 3. 动态术语收集 (`getVoiceKeyterms`)
结合运行时上下文生成个性化术语列表：

**项目根目录名**：
- 直接使用项目文件夹名作为术语
- 用户可能说 "claude CLI internal" 这样的完整短语

**Git 分支名**：
- 使用 `getBranch()` 获取当前分支
- 拆分标识符提取关键词

**最近文件**：
- 从最近访问的文件名提取词汇
- 仅扫描足够填充剩余槽位的文件

### 4. 数量限制
- 最大术语数：50（`MAX_KEYTERMS`）
- 使用 Set 去重
- 按添加顺序切片返回

## 具体技术实现

### 关键数据结构

```typescript
// 全局关键术语（硬编码）
const GLOBAL_KEYTERMS: readonly string[] = [
  'MCP', 'symlink', 'grep', 'regex', 'localhost',
  'codebase', 'TypeScript', 'JSON', 'OAuth', 'webhook',
  'gRPC', 'dotfiles', 'subagent', 'worktree',
]

// 术语数量上限
const MAX_KEYTERMS = 50
```

### 关键流程

#### 标识符拆分流程
```
splitIdentifier(name)
├── 在大小写边界插入空格：
│   /([a-z])([A-Z])/g → '$1 $2'
│   示例: "camelCase" → "camel Case"
├── 按分隔符分割：
│   /[-_./\s]+/
│   示例: "feat/voice-keyterms" → ["feat", "voice", "keyterms"]
├── 修剪空白
├── 过滤长度 > 2 且 <= 20 的片段
└── 返回单词数组
```

#### 文件名词汇提取
```
fileNameWords(filePath)
├── 提取文件名（basename）
├── 移除扩展名：/\.[^.]+$/
├── 调用 splitIdentifier()
└── 返回单词数组
```

#### 动态术语生成流程
```
getVoiceKeyterms(recentFiles?)
├── 初始化 Set，添加 GLOBAL_KEYTERMS
├── 添加项目根目录名：
│   ├── 调用 getProjectRoot()
│   ├── 提取 basename
│   └── 添加到 Set（如果长度 3-50）
├── 添加 Git 分支词汇：
│   ├── 调用 getBranch()
│   ├── 调用 splitIdentifier(branch)
│   └── 逐个添加到 Set
├── 添加最近文件词汇：
│   ├── 遍历 recentFiles
│   ├── 检查 Set 大小是否 >= MAX_KEYTERMS
│   ├── 调用 fileNameWords(filePath)
│   └── 逐个添加到 Set
└── 返回 [...terms].slice(0, MAX_KEYTERMS)
```

## 关键代码路径与文件引用

### 核心导出函数

| 函数 | 路径 | 用途 |
|------|------|------|
| `getVoiceKeyterms` | line 63-106 | 获取语音关键术语列表 |
| `splitIdentifier` | line 40-46 | 拆分标识符为单词 |

### 内部辅助函数

| 函数 | 路径 | 用途 |
|------|------|------|
| `fileNameWords` | line 48-51 | 从文件路径提取词汇 |

### 依赖文件

| 文件 | 用途 |
|------|------|
| `src/bootstrap/state.ts` | getProjectRoot() |
| `src/utils/git.ts` | getBranch() |

### 调用方

| 文件 | 用途 |
|------|------|
| `src/hooks/useVoice.ts` | 在 connectVoiceStream 前调用 getVoiceKeyterms() |

## 依赖与外部交互

### 外部调用

1. **getProjectRoot()**
   - 来源：`src/bootstrap/state.ts`
   - 用途：获取项目根目录路径
   - 异常处理：可能抛出（未初始化时），捕获并忽略

2. **getBranch()**
   - 来源：`src/utils/git.ts`
   - 用途：获取当前 Git 分支名
   - 异常处理：可能失败（非 Git 仓库），捕获并忽略

3. **basename()**
   - 来源：Node.js `path` 模块
   - 用途：提取路径的最后一部分

### 输入参数

```typescript
// recentFiles 参数
recentFiles?: ReadonlySet<string>

// 使用示例
const keyterms = await getVoiceKeyterms(new Set([
  'src/services/voiceKeyterms.ts',
  'src/hooks/useVoice.ts',
  'package.json'
]))
```

### 输出格式

```typescript
// 返回字符串数组
string[]

// 示例输出
[
  'MCP', 'symlink', 'grep', 'regex', 'localhost',
  'codebase', 'TypeScript', 'JSON', 'OAuth',
  'claude-code',  // 项目名
  'feat', 'voice', 'keyterms',  // 分支词汇
  'services', 'hooks', 'package'  // 文件词汇
]
```

## 风险、边界与改进建议

### 已知风险

1. **术语列表膨胀**
   - 大项目可能有大量文件，遍历所有文件性能差
   - 当前限制 MAX_KEYTERMS = 50，但遍历逻辑仍可能处理大量文件
   - 建议：在遍历前对 recentFiles 进行采样

2. **敏感信息泄露**
   - 项目名、分支名、文件名可能包含敏感信息
   - 这些术语会发送到 STT 服务（Deepgram）
   - 风险较低，因为只是词汇提示，不含完整内容

3. **Git 分支获取失败**
   - 非 Git 仓库或 Git 命令失败时无分支术语
   - 异常被捕获并静默忽略，可能导致术语列表不完整

4. **项目根目录未初始化**
   - 早期调用时 `getProjectRoot()` 可能抛出
   - 异常被捕获并忽略，无重试机制

5. **术语重复**
   - 使用 Set 去重，但不同来源可能有语义重复
   - 示例："voice"（分支）和 "voiceKeyterms"（文件）拆分后都产生 "voice"
   - Set 能处理完全相同的字符串，但无法处理语义重复

### 边界条件

1. **空项目名**
   - 项目根目录 basename 长度 <= 2 时丢弃
   - 防止添加无意义的短名称（如 "a"、"go"）

2. **超长项目名**
   - 项目名长度 > 50 时丢弃
   - 防止异常长的文件夹名占用术语槽位

3. **空 recentFiles**
   - 参数可选，未提供时跳过文件词汇收集
   - 仅返回全局术语 + 项目名 + 分支词汇

4. **Set 大小检查**
   - 每次添加前检查 `terms.size >= MAX_KEYTERMS`
   - 达到上限后立即停止遍历
   - 确保返回数组长度不超过 50

5. **标识符拆分限制**
   - 丢弃 <= 2 字符的片段（如 "is"、"to"、"a"）
   - 丢弃 > 20 字符的片段（防止异常值）

### 改进建议

1. **术语优先级**
   - 当前实现按添加顺序切片，无优先级概念
   - 建议：按来源设置优先级（项目名 > 分支 > 文件 > 全局）
   - 确保最重要的术语不被截断

2. **术语频率加权**
   - 统计 recentFiles 中词汇出现频率
   - 高频词汇优先保留
   - 当前：先遍历的文件词汇优先

3. **敏感信息过滤**
   - 添加敏感词汇列表（如 "password"、"secret"、"token"）
   - 过滤可能包含敏感信息的文件名
   - 或对整个术语列表进行脱敏处理

4. **缓存机制**
   - 术语列表在会话期间相对稳定
   - 可以缓存结果，避免重复计算
   - 监听文件/分支变化使缓存失效

5. **多语言支持**
   - 当前主要针对英语 STT
   - 非英语项目可能需要不同的术语策略
   - 根据设置语言调整术语收集逻辑

6. **用户自定义术语**
   - 允许用户在设置中添加自定义关键术语
   - 覆盖或补充自动收集的术语

7. **术语效果反馈**
   - 收集术语对识别准确率的提升数据
   - 用于优化 GLOBAL_KEYTERMS 列表
   - 移除不常用或效果差的术语

8. **智能标识符拆分**
   - 使用字典或机器学习改进拆分质量
   - 当前基于规则的拆分可能产生无意义片段
   - 示例："XMLHttpRequest" → ["XML", "Http", "Request"]（理想）vs ["XMLHttpRequest"]（当前可能）
