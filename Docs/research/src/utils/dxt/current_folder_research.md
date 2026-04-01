# DXT 模块研究文档

## 1. 场景与职责

### 1.1 模块定位

`src/utils/dxt` 是 Claude Code CLI 中负责 **DXT/MCPB (MCP Bundle)** 文件格式处理的核心工具模块。DXT 是 Anthropic 定义的插件/扩展包格式，用于打包和分发 MCP (Model Context Protocol) 服务器配置及相关资源。

### 1.2 核心职责

| 职责领域 | 说明 |
|---------|------|
| **Manifest 验证** | 解析和验证 DXT 包的 `manifest.json` 文件，确保符合 `@anthropic-ai/mcpb` 定义的 Schema |
| **ZIP 安全解压** | 提供带安全限制的 ZIP 文件解压功能，防止 Zip Bomb 攻击和路径遍历攻击 |
| **扩展 ID 生成** | 根据作者名和扩展名生成标准化的扩展标识符 |
| **Unix 权限保留** | 解析 ZIP 文件的 central directory 以保留可执行文件权限 |

### 1.3 使用场景

1. **插件安装流程**: 当用户安装包含 MCPB 文件的插件时，系统需要解压并验证 DXT 包
2. **官方市场 GCS 镜像**: 从 GCS 下载官方插件市场的 ZIP 包并解压
3. **插件 ZIP 缓存**: 在 headless 模式下管理插件的 ZIP 缓存和提取
4. **本地 MCPB 文件加载**: 处理用户本地路径或远程 URL 引用的 `.mcpb`/`.dxt` 文件

---

## 2. 功能点目的

### 2.1 helpers.ts - Manifest 处理助手

#### `validateManifest()`
- **目的**: 使用 Zod Schema 验证 DXT manifest 的结构合法性
- **关键设计**: 采用懒加载 (`lazy-import`) 策略导入 `@anthropic-ai/mcpb`，避免在启动时加载约 700KB 的 bound closures（该包使用 zod v3，每个 schema 实例创建 24 个 .bind(this) closures，共约 300 个实例）
- **错误处理**: 将 Zod 的扁平化错误转换为人类可读的字符串消息

#### `parseAndValidateManifestFromText()` / `parseAndValidateManifestFromBytes()`
- **目的**: 提供从文本字符串或二进制数据解析 manifest 的便捷接口
- **依赖**: 使用 `jsonParse` (来自 `slowOperations.js`) 进行 JSON 解析

#### `generateExtensionId()`
- **目的**: 生成与后端一致的扩展 ID，格式为 `[prefix.]sanitizedAuthor.sanitizedName`
- **算法**: 
  - 转换为小写
  - 空格替换为连字符
  - 移除非 `[a-z0-9-_.]` 字符
  - 合并连续连字符
  - 去除首尾连字符
- **前缀**: 支持 `local.unpacked` 和 `local.dxt` 两种前缀

### 2.2 zip.ts - ZIP 安全处理

#### `unzipFile()` - 核心解压函数
- **目的**: 安全地解压 ZIP 文件，防止多种攻击向量
- **实现**: 使用 `fflate` 库的 `unzipSync`，但采用懒加载避免启动时分配 ~196KB 的查找表
- **安全限制**:
  | 限制项 | 值 | 目的 |
  |-------|-----|------|
  | `MAX_FILE_SIZE` | 512MB | 防止单个文件过大导致内存耗尽 |
  | `MAX_TOTAL_SIZE` | 1024MB | 限制解压后总大小 |
  | `MAX_FILE_COUNT` | 100,000 | 防止文件数量过多 |
  | `MAX_COMPRESSION_RATIO` | 50:1 | 检测 Zip Bomb 攻击 |
  | `MIN_COMPRESSION_RATIO` | 0.5:1 | 检测已压缩的恶意内容 |

#### `isPathSafe()` / `validateZipFile()`
- **目的**: 路径安全验证，防止路径遍历攻击
- **检查项**:
  - 使用 `containsPathTraversal()` 检测 `../` 或 `..\` 模式
  - 拒绝绝对路径（只允许相对路径）
  - 规范化路径中的 `.` 段

#### `parseZipModes()` - Unix 权限解析
- **目的**: 从 ZIP 的 central directory 解析 Unix 文件权限
- **背景**: `fflate` 的 `unzipSync` 只返回 `Record<string, Uint8Array>`，不暴露 external file attributes，导致可执行位丢失
- **实现**: 手动解析 ZIP 文件格式（PKZIP APPNOTE.TXT §4.3.12/§4.3.16）:
  1. 查找 End of Central Directory 记录（signature `0x06054b50`）
  2. 遍历 Central Directory 条目（signature `0x02014b50`）
  3. 检查 `versionMadeBy` 高字节为 3（Unix）
  4. 从 `externalAttr` 高 16 位提取 `st_mode`
- **限制**: 不处理 ZIP64（返回 `{}`），适用于市场 ZIP（约 3.5MB）和 MCPB bundles

#### `readAndUnzipFile()`
- **目的**: 从磁盘读取 ZIP 文件并解压的便捷接口
- **错误处理**: 区分 `ENOENT`（文件不存在）和其他错误，前者直接抛出，后者包装为友好错误消息

---

## 3. 具体技术实现

### 3.1 关键数据结构

```typescript
// ZIP 验证状态跟踪器
interface ZipValidationState {
  fileCount: number           // 当前文件计数
  totalUncompressedSize: number  // 累计解压大小
  compressedSize: number      // 压缩包大小（用于计算压缩比）
  errors: string[]           // 错误收集
}

// 文件验证结果
interface FileValidationResult {
  isValid: boolean
  error?: string
}

// ZIP 文件元数据（来自 fflate filter）
interface ZipFileMetadata {
  name: string
  originalSize?: number
}
```

### 3.2 关键流程

#### 3.2.1 ZIP 解压安全流程

```
unzipFile(zipData: Buffer)
  ├── 懒加载 fflate 库
  ├── 初始化 ZipValidationState
  ├── unzipSync(zipData, { filter: validateZipFile })
  │   ├── 对每个文件调用 validateZipFile()
  │   │   ├── 检查文件数量限制
  │   │   ├── 检查路径安全（路径遍历、绝对路径）
  │   │   ├── 检查单个文件大小
  │   │   ├── 累加总大小并检查限制
  │   │   └── 检查压缩比（Zip Bomb 检测）
  │   └── 任一检查失败则抛出错误
  └── 返回 Record<string, Uint8Array>
```

#### 3.2.2 ZIP 权限解析流程

```
parseZipModes(data: Uint8Array)
  ├── 创建 Buffer 视图（零拷贝）
  ├── 查找 EOCD 记录（从后向前扫描）
  │   └── signature: 0x06054b50
  ├── 读取条目数和 central directory 偏移
  ├── 遍历每个 central directory 条目
  │   ├── 检查 signature: 0x02014b50
  │   ├── 读取 versionMadeBy（高字节 = host OS）
  │   ├── 读取 externalAttr
  │   └── 如果 host OS == 3 (Unix)
  │       └── 提取 (externalAttr >>> 16) & 0xffff 作为 mode
  └── 返回 Record<string, number>（文件名 → 权限）
```

#### 3.2.3 Manifest 验证流程

```
validateManifest(manifestJson: unknown)
  ├── 懒加载 @anthropic-ai/mcpb
  ├── McpbManifestSchema.safeParse(manifestJson)
  ├── 如果失败，将 ZodError 扁平化
  │   ├── 收集 fieldErrors（字段级错误）
  │   ├── 收集 formErrors（表单级错误）
  │   └── 格式化为 "field: error message" 字符串
  └── 返回解析后的 McpbManifest 或抛出错误
```

### 3.3 安全机制详解

#### 3.3.1 Zip Bomb 检测

压缩比计算公式：
```typescript
const currentRatio = state.totalUncompressedSize / state.compressedSize
```

- 超过 50:1 视为可疑（可能是 Zip Bomb）
- 低于 0.5:1 也可能是问题（已压缩内容被再次压缩）

#### 3.3.2 路径遍历防护

使用正则表达式检测：
```typescript
/(?:^|[\\/])\.\.(?:[\\/]|$)/
```

匹配模式：
- `../` 或 `..\` 在任何位置
- 以 `..` 结尾的路径

同时检查：
- 规范化后的绝对路径（`isAbsolute()`）

---

## 4. 关键代码路径与文件引用

### 4.1 内部文件引用

| 文件 | 被引用位置 | 用途 |
|-----|-----------|------|
| `src/utils/dxt/helpers.ts` | `src/utils/plugins/mcpbHandler.ts:11` | Manifest 解析验证 |
| `src/utils/dxt/zip.ts` | `src/utils/plugins/mcpbHandler.ts:12` | MCPB 文件解压 |
| `src/utils/dxt/zip.ts` | `src/utils/plugins/officialMarketplaceGcs.ts:18` | GCS ZIP 解压 |
| `src/utils/dxt/zip.ts` | `src/utils/plugins/zipCache.ts:46` | 插件 ZIP 缓存解压 |

### 4.2 依赖的上游模块

| 模块 | 用途 |
|-----|------|
| `src/utils/errors.js` | `errorMessage()`, `isENOENT()`, `getErrnoCode()` |
| `src/utils/slowOperations.js` | `jsonParse()` |
| `src/utils/path.js` | `containsPathTraversal()` |
| `src/utils/fsOperations.js` | `getFsImplementation()` |
| `src/utils/debug.js` | `logForDebugging()` |

### 4.3 下游调用方

#### mcpbHandler.ts
- `parseAndValidateManifestFromBytes()`: 解析缓存的 manifest
- `unzipFile()`: 解压 MCPB 文件
- `parseZipModes()`: 恢复可执行权限

#### officialMarketplaceGcs.ts
- `unzipFile()`: 解压从 GCS 下载的市场 ZIP
- `parseZipModes()`: 恢复 hooks/scripts 的执行权限

#### zipCache.ts
- `unzipFile()`: 解压插件 ZIP 到会话缓存
- `parseZipModes()`: 恢复文件权限

---

## 5. 依赖与外部交互

### 5.1 外部依赖包

| 包名 | 用途 | 版本特性 |
|-----|------|---------|
| `@anthropic-ai/mcpb` | DXT Manifest Schema 定义和验证 | 使用 zod v3，懒加载避免启动开销 |
| `fflate` | ZIP 压缩/解压 | 纯 JavaScript，高性能，但启动时分配 ~196KB 查找表 |

### 5.2 懒加载策略

两个外部包都采用动态导入 (`await import()`) 实现懒加载：

```typescript
// helpers.ts - 避免 700KB bound closures
const { McpbManifestSchema } = await import('@anthropic-ai/mcpb')

// zip.ts - 避免 196KB lookup tables
const { unzipSync } = await import('fflate')
```

**收益**: 对于不接触 `.dxt`/`.mcpb` 文件的会话，启动内存占用显著降低。

### 5.3 与 MCP 生态的集成

- **MCPB 文件格式**: `.mcpb` 和 `.dxt` 扩展名都被支持（历史兼容性）
- **Schema 来源**: 所有 DXT manifest 类型定义来自 `@anthropic-ai/mcpb`
- **配置生成**: 通过 `getMcpConfigForManifest()` 从 manifest 生成 MCP 服务器配置

---

## 6. 风险、边界与改进建议

### 6.1 已知风险

#### 6.1.1 ZIP64 不支持
- **风险**: `parseZipModes()` 在遇到 ZIP64 格式时返回空对象 `{}`
- **影响**: 大于 4GB 或超过 65535 个条目的 ZIP 文件无法保留权限
- **缓解**: 市场 ZIP 约 3.5MB，MCPB bundles 通常很小，实际影响有限

#### 6.1.2 压缩比检测的时序问题
- **风险**: 压缩比检查在每次文件处理后计算，可能在检测到之前已解压部分数据
- **缓解**: `unzipSync` 是同步操作，且限制在 filter 回调中抛出错误可立即停止

#### 6.1.3 符号链接处理
- **风险**: ZIP 格式支持符号链接，当前实现未明确处理
- **潜在问题**: 恶意 ZIP 可能通过符号链接指向系统敏感文件

### 6.2 边界条件

| 边界条件 | 当前行为 |
|---------|---------|
| 空 ZIP 文件 | fflate 抛出错误，被捕获并包装 |
| 损坏的 ZIP | fflate 返回数字错误码，被分类为 'zip_parse' |
| 全空文件路径 | 被 `isPathSafe()` 拒绝 |
| 仅包含目录条目的 ZIP | 正常处理，目录条目被过滤 |
| 非 Unix 创建的 ZIP | `parseZipModes()` 返回空对象（预期行为） |

### 6.3 改进建议

#### 6.3.1 增强符号链接安全
```typescript
// 建议：在 validateZipFile 中检测符号链接
if (file.isSymlink) {  // 如果 fflate 支持
  throw new Error('Symbolic links in ZIP are not allowed')
}
```

#### 6.3.2 可配置的 ZIP 限制
当前限制是硬编码的常量，建议：
- 允许通过环境变量覆盖限制
- 针对不同使用场景（市场下载 vs 用户本地文件）使用不同限制

#### 6.3.3 改进错误分类
当前错误消息是字符串，建议：
- 使用结构化错误类型，便于调用方区分处理
- 添加错误码枚举（如 `ZipErrorCode.FILE_TOO_LARGE`）

#### 6.3.4 流式解压支持
对于大 ZIP 文件，当前 `unzipSync` 会：
- 一次性加载整个文件到内存
- 一次性解压所有内容

建议未来支持流式解压，适用于：
- 超大 MCPB bundles
- 内存受限环境

#### 6.3.5 缓存懒加载结果
当前每次调用都重新动态导入：
```typescript
// 当前：每次调用都重新导入
const { unzipSync } = await import('fflate')

// 建议：模块级缓存
let fflateCache: typeof import('fflate') | undefined
async function getFflate() {
  return fflateCache ??= await import('fflate')
}
```

### 6.4 测试建议

当前未发现针对 dxt 模块的单元测试文件。建议添加：

1. **Zip Bomb 测试**: 创建高压缩比测试文件，验证检测机制
2. **路径遍历测试**: 测试各种 `../` 变体
3. **权限解析测试**: 创建包含已知权限的 ZIP，验证解析准确性
4. **Manifest 验证测试**: 测试各种有效/无效的 manifest 结构
5. **边界条件测试**: 空 ZIP、损坏 ZIP、超大文件等

---

## 7. 附录

### 7.1 文件清单

```
src/utils/dxt/
├── helpers.ts    # Manifest 验证和扩展 ID 生成 (88 行)
└── zip.ts        # ZIP 安全解压和权限解析 (226 行)
```

### 7.2 关键类型定义来源

- `McpbManifest`: `@anthropic-ai/mcpb`
- `McpbUserConfigurationOption`: `@anthropic-ai/mcpb`
- `McpServerConfig`: `../../services/mcp/types.js`

### 7.3 相关文档

- PKZIP APPNOTE.TXT: ZIP 文件格式规范
- MCP (Model Context Protocol): Anthropic 的模型上下文协议规范
