# extraUsage.ts 研究文档

## 场景与职责

`extraUsage.ts` 是 Claude Code 计费策略中的一个小型判定模块，用于确定当前请求是否应按"额外使用（extra usage / overage）"计费。它主要服务于 Fast Mode 等高级功能的计费逻辑：当用户启用了 Fast Mode 或使用了 1M 上下文模型时，需要判断是否触发额外使用计费规则，以便在 UI 和 API 层面做出正确的计费提示与限制。

## 功能点目的

1. **额外使用计费判定 (`isBilledAsExtraUsage`)**
   - 输入参数：`model`（当前模型字符串）、`isFastMode`（是否开启 Fast Mode）、`isOpus1mMerged`（是否处于 Opus 1M 合并模式）。
   - 判定规则：
     1. 非 Claude.ai 订阅者（`!isClaudeAISubscriber()`）直接返回 `false`。
     2. 若开启了 Fast Mode，直接返回 `true`（Fast Mode 属于额外使用）。
     3. 若 `model` 为空或不支持 1M 上下文（`!has1mContext(model)`），返回 `false`。
     4. 对模型名做规范化：小写、去除 `[1m]` 后缀、trim。
     5. 判断是否为 Opus 4.6 或 Sonnet 4.6。
     6. 若模型是 Opus 4.6 且当前处于 `isOpus1mMerged` 模式，返回 `false`（合并模式下 Opus 1M 不计为额外使用）。
     7. 否则，Opus 4.6 或 Sonnet 4.6 均返回 `true`。

## 具体技术实现

### 核心函数

```ts
export function isBilledAsExtraUsage(
  model: string | null,
  isFastMode: boolean,
  isOpus1mMerged: boolean,
): boolean {
  if (!isClaudeAISubscriber()) return false
  if (isFastMode) return true
  if (model === null || !has1mContext(model)) return false

  const m = model.toLowerCase().replace(/\[1m\]$/, '').trim()
  const isOpus46 = m === 'opus' || m.includes('opus-4-6')
  const isSonnet46 = m === 'sonnet' || m.includes('sonnet-4-6')

  if (isOpus46 && isOpus1mMerged) return false

  return isOpus46 || isSonnet46
}
```

### 模型名规范化细节

- 仅去除末尾的 `[1m]`（大小写不敏感），保留其余部分。
- `m === 'opus'` 和 `m === 'sonnet'` 用于匹配用户可能输入的别名（在 `model.ts` 中这些别名会解析为默认 Opus/Sonnet 模型，而当前默认即为 4.6）。

## 关键代码路径与文件引用

- **本文件**: `src/utils/extraUsage.ts`
- **订阅状态判定**: `src/utils/auth.js` (`isClaudeAISubscriber`)
- **1M 上下文判定**: `src/utils/context.js` (`has1mContext`)
- **调用方**: 目前无其他模块直接导入 `extraUsage.ts`（grep 未找到），推测由 Fast Mode 相关模块或 API 请求构造层直接引用。

## 依赖与外部交互

- **内部模块**: `src/utils/auth.js`, `src/utils/context.js`
- **第三方库**: 无
- **Node 内置**: 无

## 风险、边界与改进建议

1. **硬编码模型版本字符串**
   - `opus-4-6` 和 `sonnet-4-6` 是硬编码的，未来模型升级（如 4.7）时需要同步修改。建议：与 `src/utils/model/model.ts` 中的模型字符串常量复用，避免分散维护。

2. **别名匹配的逻辑耦合**
   - `m === 'opus'` 和 `m === 'sonnet'` 依赖于当前默认模型恰好是 4.6。若未来默认模型变为 4.7 但别名仍解析到 4.7，此处的计费判定会错误地继续按 4.6 规则处理。建议：在模型解析后使用规范模型 ID（canonical name）进行判定，而非原始别名字符串。

3. **无单元测试覆盖迹象**
   - 模块逻辑简单但涉及计费敏感规则，目前未找到对应测试文件。建议：增加边界测试，覆盖 `null` 模型、`[1m]` 后缀、大小写混合、`isOpus1mMerged` 与 Fast Mode 的组合场景。

4. **扩展性受限**
   - 当前仅支持 Opus 4.6 和 Sonnet 4.6 的判定。若未来更多模型支持 1M 上下文并纳入额外使用计费，需要扩展函数签名或内部逻辑。建议：将模型-计费规则抽取为一张配置表（如 `EXTRA_USAGE_MODELS`），提高可维护性。
