# AdvisorMessage.tsx 研究文档

## 场景与职责

`AdvisorMessage` 是 Claude Code 中用于渲染**Advisor（顾问）**相关消息的专用组件。Advisor 是一种服务器端工具（server_tool_use），用于在对话过程中提供额外的审查和建议功能。

该组件负责：
1. 渲染 Advisor 工具调用状态（进行中、已完成、出错）
2. 显示 Advisor 的审查结果（成功、错误、脱敏结果）
3. 在详细模式下展示 Advisor 的完整反馈内容

## 功能点目的

### 1. 服务器工具调用状态展示
当 `block.type === "server_tool_use"` 时，组件渲染 Advisor 工具调用的实时状态：
- 显示 "Advising" 标签和使用的模型名称
- 展示工具输入参数（JSON 序列化后）
- 通过 `ToolUseLoader` 显示加载/完成/错误状态

### 2. 审查结果展示
根据 `block.content.type` 渲染不同类型的结果：
- `advisor_tool_result_error`: 显示 Advisor 不可用及错误代码
- `advisor_result`: 显示审查完成状态，verbose 模式下展示完整文本
- `advisor_redacted_result`: 显示脱敏的审查完成状态

### 3. 模型信息展示
通过 `renderModelName` 函数将内部模型 ID 转换为人类可读的名称（如 "Opus 4.6"、"Sonnet 4.6"）。

## 具体技术实现

### 关键数据结构

```typescript
// 组件 Props
type Props = {
  block: AdvisorBlock;              // Advisor 消息块
  addMargin: boolean;               // 是否添加顶部边距
  resolvedToolUseIDs: Set<string>;  // 已解析的工具 ID 集合
  erroredToolUseIDs: Set<string>;   // 出错的工具 ID 集合
  shouldAnimate: boolean;           // 是否显示动画
  verbose: boolean;                 // 详细模式
  advisorModel?: string;            // Advisor 使用的模型
}

// AdvisorBlock 类型（来自 advisor.js）
type AdvisorBlock = {
  type: "server_tool_use" | "advisor_result" | "advisor_tool_result_error" | "advisor_redacted_result";
  id: string;
  input?: Record<string, unknown>;
  content: {
    type: string;
    text?: string;
    error_code?: string;
  };
}
```

### 关键流程

1. **工具调用状态判断**
   ```typescript
   const isResolved = resolvedToolUseIDs.has(block.id);
   const isError = erroredToolUseIDs.has(block.id);
   ```

2. **输入参数序列化**
   ```typescript
   const input = block.input && Object.keys(block.input).length > 0 
     ? jsonStringify(block.input) 
     : null;
   ```
   使用 `jsonStringify`（来自 slowOperations.ts）进行带性能监控的 JSON 序列化。

3. **条件渲染逻辑**
   - 工具调用中：显示 `ToolUseLoader` + "Advising" + 模型名 + 输入参数
   - 结果展示：根据 content type 选择对应渲染方式

### React Compiler 优化

组件使用 React Compiler（通过 `_c` 函数）进行自动记忆化：
- 使用 `$` 数组缓存中间计算结果
- 通过 `Symbol.for("react.memo_cache_sentinel")` 检测未初始化状态
- 细粒度的依赖追踪（如 `block.input`、`resolvedToolUseIDs` 等）

## 关键代码路径与文件引用

### 直接依赖

| 文件 | 用途 |
|------|------|
| `src/utils/advisor.js` | `AdvisorBlock` 类型定义和 `isAdvisorBlock` 守卫 |
| `src/utils/model/model.js` | `renderModelName` 模型名称渲染 |
| `src/utils/slowOperations.js` | `jsonStringify` 带性能监控的 JSON 序列化 |
| `src/components/ToolUseLoader.tsx` | 工具加载状态指示器 |
| `src/components/MessageResponse.tsx` | 消息响应容器组件 |
| `src/components/CtrlOToExpand.tsx` | "Ctrl+O 展开"提示组件 |
| `src/ink.js` | `Box`, `Text` 等 Ink 渲染组件 |

### 调用关系

```
AdvisorMessage
├── ToolUseLoader (渲染加载状态)
├── MessageResponse (包装结果内容)
├── CtrlOToExpand (verbose 模式下的展开提示)
└── renderModelName (模型名称格式化)
```

## 依赖与外部交互

### 外部输入
- `AdvisorBlock`: 来自消息系统的 Advisor 数据块
- `resolvedToolUseIDs`/`erroredToolUseIDs`: 来自 `buildMessageLookups` 的查找表
- `advisorModel`: 来自会话状态或配置

### 输出渲染
- 返回 React 元素树，使用 Ink 组件渲染到终端
- 颜色方案：`dimColor` 用于次要信息，`error` 用于错误状态

## 风险、边界与改进建议

### 已知风险

1. **React Compiler 依赖**
   - 代码经过 React Compiler 转换，手动修改原始 TSX 后需要重新编译
   - 缓存数组索引（`$[0]`, `$[1]` 等）与编译器生成代码强耦合

2. **模型名称硬编码风险**
   - `renderModelName` 依赖 model.ts 中的模型映射表
   - 新增模型时需要同步更新映射

3. **输入参数序列化性能**
   - 大型输入对象可能导致 `jsonStringify` 变慢
   - 已在 slowOperations.ts 中添加性能监控

### 边界情况

1. **空输入处理**: 当 `block.input` 为空对象时，不显示输入参数
2. **模型名缺失**: 当 `advisorModel` 未提供时，仅显示 "Advising"
3. **错误状态优先级**: 错误状态优先于未解析状态显示

### 改进建议

1. **类型安全**: 考虑将 AdvisorBlock 的联合类型拆分为独立接口，提高类型推断精度
2. **性能优化**: 对于频繁更新的工具调用状态，可考虑使用更细粒度的记忆化策略
3. **可访问性**: 为加载状态添加屏幕阅读器友好的文本描述
4. **测试覆盖**: 建议添加单元测试覆盖所有 content type 的渲染路径
