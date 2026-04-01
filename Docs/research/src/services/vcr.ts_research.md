# vcr.ts 研究文档

## 场景与职责

`vcr.ts` 是 Claude Code 的测试夹具（VCR - Video Cassette Recorder）管理模块，实现 API 调用的录制与回放功能。该模块的核心职责：

1. **测试隔离**：在测试环境中拦截 API 调用，避免真实网络请求
2. **确定性测试**：通过录制真实响应，确保测试的可重复性和稳定性
3. **成本节约**：避免测试过程中产生实际的 API 调用费用
4. **CI/CD 支持**：在 CI 环境中使用预录制的夹具，无需配置真实凭证

该模块主要服务于 Anthropic API 调用的测试场景，包括：
- 主对话循环的 API 响应
- Token 计数请求
- 流式响应的录制与回放

## 功能点目的

### 1. VCR 控制 (`shouldUseVCR`)
决定是否启用 VCR 模式：
- 测试环境（`NODE_ENV === 'test'`）自动启用
- Ant 内部用户可通过 `FORCE_VCR=1` 强制启用
- 生产环境默认禁用

### 2. 通用夹具管理 (`withFixture`)
通用的夹具缓存机制，支持任意数据类型：
- 基于输入内容的 SHA1 哈希生成文件名
- 自动创建目录结构
- CI 环境下缺失夹具时抛出错误（防止意外的真实调用）
- 支持 `VCR_RECORD=1` 模式录制新夹具

### 3. 对话消息录制 (`withVCR`)
专门用于 Anthropic API 对话的录制与回放：
- 过滤元消息（isMeta）
- 消息内容脱水（dehydrate）处理：替换路径、UUID、时间戳等变量
- 成本追踪：回放时累加 Token 成本到会话统计
- 消息水合（hydrate）处理：恢复变量为运行时值

### 4. 流式响应录制 (`withStreamingVCR`)
适配流式 API 的录制机制：
- 使用生成器（generator）模式
- 先缓冲完整响应，再逐条 yield
- 支持从缓存直接 yield 或实时录制

### 5. Token 计数录制 (`withTokenCountVCR`)
专门用于 Token 计数 API 的录制：
- 额外的脱水处理：替换 UUID、时间戳、CWD slug
- 使用 `token-count` 作为夹具前缀

## 具体技术实现

### 关键数据结构

```typescript
// 夹具文件命名模式
const filename = join(
  process.env.CLAUDE_CODE_TEST_FIXTURES_ROOT ?? getCwd(),
  `fixtures/${fixtureName}-${hash}.json`,
)

// 脱水替换模式
const DEHYDRATE_PATTERNS = {
  num_files: 'num_files="[NUM]"',
  duration_ms: 'duration_ms="[DURATION]"',
  cost_usd: 'cost_usd="[COST]"',
  configHome: '[CONFIG_HOME]',
  cwd: '[CWD]',
}
```

### 关键流程

#### 通用夹具管理流程
```
withFixture<T>(input, fixtureName, f)
├── 检查 shouldUseVCR()
├── 计算输入的 SHA1 哈希（前 12 位）
├── 构造夹具文件路径
├── 尝试读取缓存：
│   ├── 成功: 解析并返回缓存数据
│   └── 失败 (ENOENT): 继续执行
├── CI 检查：
│   └── 如果是 CI 且非录制模式 → 抛出错误
├── 执行原始函数 f()
├── 创建目录并写入夹具文件
└── 返回结果
```

#### 对话消息录制流程
```
withVCR(messages, f)
├── 检查 shouldUseVCR()
├── 过滤并标准化消息（移除 isMeta）
├── 消息内容脱水：
│   ├── 替换文本内容中的变量
│   ├── 递归处理 tool_use input
│   └── 保持 image 块不变
├── 构造基于消息内容的文件名
├── 尝试读取缓存：
│   ├── 成功: 
│   │   ├── 累加缓存消息的成本
│   │   └── 水合消息后返回
│   └── 失败: 继续执行
├── 执行原始函数获取新响应
├── 脱水响应并写入夹具
└── 返回响应
```

#### 脱水处理详细流程
```
dehydrateValue(s)
├── 非字符串直接返回
├── 替换统计字段（num_files, duration_ms, cost_usd）
├── 替换路径：
│   ├── configHome → [CONFIG_HOME]
│   ├── cwd → [CWD]
│   └── Windows 特殊处理（正向斜杠、JSON 转义）
├── 替换命令列表
├── 特殊处理 "Files modified by user"
└── 规范化路径分隔符（反斜杠 → 斜杠）
```

#### 水合处理流程
```
hydrateValue(s)
├── 非字符串直接返回
├── [NUM] → '1'
├── [DURATION] → '100'
├── [CONFIG_HOME] → getClaudeConfigHomeDir()
└── [CWD] → getCwd()
```

### 消息映射处理

```typescript
// 消息内容递归映射
function mapMessages(messages, f)
├── 遍历每条消息
├── 字符串内容: 直接应用 f
└── 数组内容: 
    ├── tool_result: 递归处理 content
    ├── text: 应用 f 到 text
    ├── tool_use: 递归处理 input 对象
    └── image: 保持不变

// 对象深度映射
function mapValuesDeep(obj, f)
├── 数组: 递归映射每个元素
├── 纯对象: 递归映射每个值
└── 其他: 应用 f
```

## 关键代码路径与文件引用

### 核心导出函数

| 函数 | 路径 | 用途 |
|------|------|------|
| `withVCR` | line 88-161 | 对话消息录制/回放 |
| `withStreamingVCR` | line 349-380 | 流式响应录制/回放 |
| `withTokenCountVCR` | line 382-406 | Token 计数录制/回放 |
| `withFixture` | line 39-86 | 通用夹具管理 |

### 内部辅助函数

| 函数 | 路径 | 用途 |
|------|------|------|
| `shouldUseVCR` | line 23-33 | VCR 启用判断 |
| `dehydrateValue` | line 291-336 | 内容脱水（变量替换） |
| `hydrateValue` | line 338-347 | 内容水合（变量恢复） |
| `mapMessages` | line 175-219 | 消息内容递归映射 |
| `mapValuesDeep` | line 221-236 | 对象深度映射 |
| `mapAssistantMessage` | line 238-276 | Assistant 消息特殊处理 |
| `addCachedCostToTotalSessionCost` | line 163-173 | 回放成本累加 |

### 依赖文件

| 文件 | 用途 |
|------|------|
| `src/types/message.ts` | AssistantMessage、UserMessage、StreamEvent 等类型 |
| `src/utils/cwd.ts` | getCwd() |
| `src/utils/env.ts` | env.isCI |
| `src/utils/envUtils.ts` | getClaudeConfigHomeDir()、isEnvTruthy() |
| `src/utils/errors.ts` | getErrnoCode() |
| `src/utils/messages.ts` | normalizeMessagesForAPI() |
| `src/utils/slowOperations.ts` | jsonParse、jsonStringify |
| `src/cost-tracker.ts` | addToTotalSessionCost() |
| `src/utils/modelCost.ts` | calculateUSDCost() |

### 调用方

| 文件 | 用途 |
|------|------|
| `src/services/api/claude.ts` | queryModelWithoutStreaming、queryModelWithStreaming 使用 withStreamingVCR |
| `src/services/tokenEstimation.ts` | countMessagesTokensWithAPI 使用 withTokenCountVCR |

## 依赖与外部交互

### 文件系统交互

```typescript
// 夹具存储路径
join(
  process.env.CLAUDE_CODE_TEST_FIXTURES_ROOT ?? getCwd(),
  `fixtures/${fixtureName}-${hash}.json`
)
```

- 使用 `fs/promises` 的 `mkdir`、`readFile`、`writeFile`
- 自动创建目录（`recursive: true`）
- UTF-8 编码

### 加密模块

- `crypto.createHash('sha1')` - 生成输入内容的哈希
- `crypto.randomUUID()` - 生成唯一消息 ID（水合时）

### 环境变量

| 变量 | 用途 |
|------|------|
| `NODE_ENV` | 检测测试环境 |
| `USER_TYPE` | Ant 内部用户检测 |
| `FORCE_VCR` | 强制启用 VCR |
| `CI` | CI 环境检测 |
| `VCR_RECORD` | 录制模式开关 |
| `CLAUDE_CODE_TEST_FIXTURES_ROOT` | 夹具根目录覆盖 |

## 风险、边界与改进建议

### 已知风险

1. **夹具文件膨胀**
   - 长期使用会产生大量夹具文件
   - 需要定期清理未使用的夹具
   - 建议：添加夹具文件年龄检查和自动清理

2. **敏感信息泄露**
   - 脱水处理可能遗漏某些敏感字段
   - 夹具文件可能包含用户代码片段
   - 建议：添加敏感信息扫描和脱敏处理

3. **Windows 路径处理复杂性**
   - 脱水逻辑中有大量 Windows 特殊处理代码（line 310-331）
   - 包括正向斜杠变体、JSON 转义变体
   - 风险：路径替换不完整导致夹具不匹配

4. **成本累加准确性**
   - 回放时的成本累加基于录制时的模型价格
   - 模型价格变动后，成本统计会不准确
   - 建议：在夹具中存储价格信息或时间戳

### 边界条件

1. **消息 UUID 处理**
   - 脱水时保留原始 UUID 用于哈希计算
   - 水合时生成新的 randomUUID() 确保全局唯一
   - 原因：sessionStorage.ts 按 UUID 去重消息

2. **空消息数组**
   - Token 计数时需要插入虚拟消息 `'foo'`
   - 确保 API 能接受请求并返回工具 Token 计数

3. **流式响应中断**
   - withStreamingVCR 需要完整缓冲流式响应
   - 大响应可能导致内存问题
   - 当前实现：先缓冲到数组，再 yield

4. **CI 环境严格模式**
   - CI 环境下缺失夹具会抛出错误
   - 防止意外的真实 API 调用产生费用
   - 需要显式设置 `VCR_RECORD=1` 录制新夹具

### 改进建议

1. **夹具版本控制**
   - 在夹具文件中添加 schema 版本字段
   - 支持夹具格式升级和迁移
   - 当前：无版本信息，格式变更可能导致解析失败

2. **选择性录制**
   - 支持按测试用例/场景选择性启用 VCR
   - 当前：全局开关，不够灵活

3. **夹具压缩**
   - 大响应夹具可以压缩存储
   - 减少磁盘占用和 Git 仓库大小

4. **并发安全**
   - 当前实现无并发控制
   - 并行测试可能产生竞态条件（文件读写）
   - 建议：添加文件锁或按测试进程隔离存储

5. **更智能的脱水**
   - 使用 AST 解析替换变量，而非正则替换
   - 减少误替换和遗漏
   - 当前：正则替换可能不够精确

6. **夹具验证**
   - 添加夹具文件完整性校验（checksum）
   - 检测文件损坏或手动编辑错误

7. **过期检测**
   - 模型响应格式可能随时间变化
   - 添加夹具年龄警告，提示重新录制
