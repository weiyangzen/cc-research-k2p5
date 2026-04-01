# prompt.ts 研究文档

## 场景与职责

`prompt.ts` 是 Buddy 系统的**提示词生成模块**，负责为 AI 模型生成关于虚拟伙伴的上下文描述，以及管理伙伴介绍的附件消息。

**主要使用场景：**
1. **系统提示增强**：在系统提示中插入伙伴描述，让 AI 知道伙伴的存在和角色
2. **对话上下文**：作为附件消息注入到对话历史中，帮助 AI 理解用户与伙伴的互动
3. **去重管理**：确保同一伙伴的介绍不会在对话中重复出现

## 功能点目的

### 1. 伙伴介绍文本生成
生成一段 Markdown 格式的系统提示，描述：
- 伙伴的外观（物种）
- 伙伴的名字
- 伙伴的位置（坐在输入框旁边）
- AI 与伙伴的关系（AI 不是伙伴，伙伴是独立的观察者）
- 用户直接与伙伴互动时的处理规则

### 2. 附件消息管理
- 检查对话历史中是否已存在相同伙伴的介绍
- 避免重复附加介绍消息
- 返回格式化的附件对象数组

## 具体技术实现

### `companionIntroText()` 函数

```typescript
export function companionIntroText(name: string, species: string): string {
  return `# Companion

A small ${species} named ${name} sits beside the user's input box and occasionally comments in a speech bubble. You're not ${name} — it's a separate watcher.

When the user addresses ${name} directly (by name), its bubble will answer. Your job in that moment is to stay out of the way: respond in ONE line or less, or just answer any part of the message meant for you. Don't explain that you're not ${name} — they know. Don't narrate what ${name} might say — the bubble handles that.`
}
```

**设计要点：**
1. **角色分离**：明确告知 AI 它不是伙伴，伙伴是独立的实体
2. **互动规则**：当用户直接称呼伙伴名字时，AI 应该简短回应或只回应消息中针对自己的部分
3. **不重复说明**：AI 不需要解释自己不是伙伴，因为用户已经知道
4. **不预测伙伴反应**：伙伴的对话由气泡系统（`CompanionSprite`）独立处理

### `getCompanionIntroAttachment()` 函数

```typescript
export function getCompanionIntroAttachment(
  messages: Message[] | undefined,
): Attachment[] {
  if (!feature('BUDDY')) return []
  const companion = getCompanion()
  if (!companion || getGlobalConfig().companionMuted) return []

  // Skip if already announced for this companion.
  for (const msg of messages ?? []) {
    if (msg.type !== 'attachment') continue
    if (msg.attachment.type !== 'companion_intro') continue
    if (msg.attachment.name === companion.name) return []
  }

  return [
    {
      type: 'companion_intro',
      name: companion.name,
      species: companion.species,
    },
  ]
}
```

**去重逻辑：**
1. 遍历所有历史消息
2. 跳过非附件消息
3. 跳过非 `companion_intro` 类型的附件
4. 如果找到同名伙伴的介绍，返回空数组
5. 否则返回新的附件对象

**附件结构：**
```typescript
{
  type: 'companion_intro',
  name: string,      // 伙伴名字
  species: string,   // 伙伴物种
}
```

## 关键代码路径与文件引用

### 导入依赖

```typescript
import { feature } from 'bun:bundle'
import type { Message } from '../types/message.js'
import type { Attachment } from '../utils/attachments.js'
import { getGlobalConfig } from '../utils/config.js'
import { getCompanion } from './companion.js'
```

### 被调用方

| 文件 | 使用方式 |
|------|----------|
| `src/utils/messages.ts` | `companionIntroText()` 用于生成系统提示内容；处理 `companion_intro` 附件类型 |
| `src/utils/attachments.ts` | `getCompanionIntroAttachment()` 用于收集附件 |

### 调用链

```
src/utils/attachments.ts
  └── getCompanionIntroAttachment()
        └── 返回 Attachment[]
              └── 被 messages.ts 处理
                    └── 调用 companionIntroText()
                          └── 生成系统提示
```

## 依赖与外部交互

### 特性开关

```typescript
if (!feature('BUDDY')) return []
```
所有功能都受 `BUDDY` 特性开关控制，如果关闭则返回空结果。

### 配置检查

```typescript
const companion = getCompanion()
if (!companion || getGlobalConfig().companionMuted) return []
```
- 检查伙伴是否存在（用户可能尚未创建伙伴）
- 检查伙伴是否被静音（用户可能选择隐藏伙伴）

### 消息类型定义

```typescript
// 来自 ../types/message.js
interface Message {
  type: 'attachment' | 'user' | 'assistant' | ...
  attachment?: {
    type: string
    name?: string
    species?: string
  }
}

// 来自 ../utils/attachments.js
interface Attachment {
  type: 'companion_intro' | ...
  name: string
  species: string
}
```

## 风险、边界与改进建议

### 已知风险

1. **硬编码提示词**
   - 提示词内容硬编码在函数中，不支持国际化
   - 修改提示词需要重新部署

2. **去重依赖名字**
   - 去重逻辑仅比较 `name` 字段
   - 如果用户更改伙伴名字，会再次触发介绍
   - 如果两个伙伴恰好同名（概率低），会跳过第二个

### 边界情况

1. **空消息历史**
   - `messages` 参数可能为 `undefined`，通过 `?? []` 处理

2. **消息类型变化**
   - 如果 `Message` 类型定义变化，需要同步更新检查逻辑

3. **附件类型扩展**
   - 当前只处理 `companion_intro` 类型，未来可能扩展其他伙伴相关附件

### 改进建议

1. **国际化支持**
   - 将提示词提取到语言包中
   - 根据用户语言设置选择对应版本

2. **动态提示词**
   - 支持通过配置自定义提示词模板
   - 允许高级用户修改 AI 对伙伴的认知

3. **去重优化**
   - 使用伙伴 ID（如果添加）而非名字进行去重
   - 添加时间戳检查，允许在长时间后重新介绍

4. **功能扩展**
   - 添加伙伴状态附件（如心情、饥饿度等）
   - 支持伙伴成长/进化时的特殊介绍

5. **测试覆盖**
   - 添加单元测试验证去重逻辑
   - 测试各种边界情况（空消息、重复消息等）
