# mcpInstructionsDelta.ts 深度研究文档

## 场景与职责

`mcpInstructionsDelta.ts` 是 MCP (Model Context Protocol) 服务器指令管理模块，负责处理 MCP 服务器指令的增量更新机制。核心职责：

1. **指令增量计算**: 检测 MCP 服务器连接状态变化，计算需要添加/移除的指令
2. **客户端指令注入**: 支持客户端注入额外指令到特定 MCP 服务器
3. **功能开关控制**: 通过 GrowthBook 特性标志和环境变量控制功能启用

该模块解决了 MCP 服务器指令在对话中的持久化问题，避免每次对话都重新构建完整的系统提示词。

## 功能点目的

### 1. 指令增量机制 (`getMcpInstructionsDelta`)

传统方式：每次对话都重新构建 `DANGEROUS_uncachedSystemPromptSection`，导致：
- 缓存失效 (cache bust)
- 延迟连接的服务器无法正确注入指令

增量方式：通过持久化的 `mcp_instructions_delta` attachment 类型：
- 仅传输变化的部分 (新增/移除的服务器)
- 支持状态重建 (stateless-scan reconstruction)

### 2. 客户端指令 (`ClientSideInstruction`)

允许客户端为第一方服务器 (如 claude-in-chrome) 注入额外上下文：
```typescript
export type ClientSideInstruction = {
  serverName: string;    // 目标服务器名称
  block: string;         // 指令内容块
};
```

### 3. 功能开关 (`isMcpInstructionsDeltaEnabled`)

优先级 (从高到低)：
1. `CLAUDE_CODE_MCP_INSTR_DELTA=true/false` (环境变量)
2. `USER_TYPE === 'ant'` (内部用户)
3. GrowthBook `tengu_basalt_3kr` 特性标志

## 具体技术实现

### 核心算法

#### 指令差异计算

```typescript
export function getMcpInstructionsDelta(
  mcpClients: MCPServerConnection[],
  messages: Message[],
  clientSideInstructions: ClientSideInstruction[],
): McpInstructionsDelta | null {
  // 1. 从历史消息重建已宣布的服务器集合
  const announced = new Set<string>();
  for (const msg of messages) {
    if (msg.type === 'attachment' && 
        msg.attachment.type === 'mcp_instructions_delta') {
      for (const n of msg.attachment.addedNames) announced.add(n);
      for (const n of msg.attachment.removedNames) announced.delete(n);
    }
  }

  // 2. 获取当前已连接且有指令的服务器
  const connected = mcpClients.filter(c => c.type === 'connected');
  const blocks = new Map<string, string>();
  
  // 3. 合并服务器端指令和客户端指令
  for (const c of connected) {
    if (c.instructions) blocks.set(c.name, `## ${c.name}\n${c.instructions}`);
  }
  for (const ci of clientSideInstructions) {
    if (connectedNames.has(ci.serverName)) {
      // 追加客户端指令到现有块
      const existing = blocks.get(ci.serverName);
      blocks.set(ci.serverName, existing ? `${existing}\n\n${ci.block}` : ...);
    }
  }

  // 4. 计算差异
  const added = [...blocks].filter(([name]) => !announced.has(name));
  const removed = [...announced].filter(name => !connectedNames.has(name));

  return added.length === 0 && removed.length === 0 ? null : { addedNames, addedBlocks, removedNames };
}
```

### 关键数据结构

```typescript
export type McpInstructionsDelta = {
  addedNames: string[];      // 新增服务器名称列表
  addedBlocks: string[];     // 对应的指令块 ("## {name}\n{instructions}")
  removedNames: string[];    // 移除的服务器名称列表
};
```

### 不变性保证

- **指令不可变**: 连接生命周期内 `InitializeResult.instructions` 不会改变
- **差异基于名称**: 只需比较服务器名称，无需比较内容
- **客户端指令稳定**: 会话期间客户端指令门控保持稳定

## 依赖与外部交互

### 导入依赖

| 模块 | 用途 |
|------|------|
| `src/services/analytics/growthbook` | 特性标志读取 |
| `src/services/analytics/index` | 遥测事件上报 |
| `src/services/mcp/types` | MCP 服务器连接类型定义 |
| `src/types/message` | Message 类型定义 |
| `src/utils/envUtils` | 环境变量工具 |

### 调用方

- `src/constants/prompts.ts` - 系统提示词构建
- `src/services/api/claude.ts` - API 调用处理
- `src/utils/attachments.ts` - Attachment 处理

### 遥测事件

- `tengu_mcp_instructions_pool_change`: 指令池变化诊断
  - `addedCount`: 新增服务器数
  - `removedCount`: 移除服务器数
  - `priorAnnouncedCount`: 之前已宣布数
  - `clientSideCount`: 客户端指令数
  - `messagesLength`: 消息总数
  - `attachmentCount`: attachment 总数
  - `midCount`: MCP 指令 delta attachment 数

## 风险、边界与改进建议

### 已知风险

1. **模型切换影响**
   - `/model` 命令可切换模型，可能改变客户端指令门控
   - 与 `deferred_tools_delta` 类似，历史视为不可变，不进行追溯性撤销

2. **扫描失败风险**
   - 注释提到 "same scan-fails-in-prod bug" (参考 `tengu_deferred_tools_pool_change`)
   - 依赖消息历史重建状态，如果消息损坏可能丢失指令

3. **指令顺序**
   - 服务器名称按字母排序 (`added.sort((a, b) => a.name.localeCompare(b.name))`)
   - 确保确定性输出，便于测试和缓存

### 边界情况

1. **空指令处理**
   - 服务器无 `instructions` 字段时不生成块
   - 客户端指令仅对当前连接的服务器生效

2. **重复连接**
   - 同一服务器多次连接/断开，通过 `announced` 集合正确跟踪

3. **会话恢复**
   - 依赖 `mcp_instructions_delta` attachment 持久化到 transcript
   - 恢复时从历史消息重建 `announced` 状态

### 改进建议

1. **指令版本控制**
   - 当前仅跟踪名称，不跟踪内容版本
   - 如果服务器指令更新，可能需要机制触发重新宣布

2. **大小限制**
   - 大量 MCP 服务器时，指令块可能很大
   - 可考虑压缩或分页机制

3. **调试增强**
   - 当前仅通过遥测事件诊断
   - 可考虑添加用户可见的 MCP 指令状态查看功能

4. **与 deferred_tools_delta 统一**
   - 注释提到两者有相同的 "scan-fails-in-prod bug"
   - 可考虑抽象通用的增量 attachment 模式

### 相关文件

- `src/services/mcp/types.ts` - MCP 类型定义
- `src/utils/attachments.ts` - Attachment 类型和序列化
- `src/constants/prompts.ts` - 系统提示词组装
