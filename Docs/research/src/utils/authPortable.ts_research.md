# Research: src/utils/authPortable.ts

## 场景与职责

`src/utils/authPortable.ts` 是一个轻量级的认证辅助模块，专门承载**不依赖大量内部模块**的通用认证工具函数。它的设计目的是被 `src/utils/auth.ts` 以及 UI 组件（如 Onboarding、Settings）共享，同时避免引入过重的依赖链（例如完整的 config 系统或 OAuth 客户端）。

当前模块仅包含两个导出函数：
1. 从 macOS Keychain 安全删除已保存的 API key。
2. 对 API key 进行标准化处理，以便在配置文件中做尾部匹配。

## 功能点目的

### 1. `maybeRemoveApiKeyFromMacOSKeychainThrows(): Promise<void>`
在 macOS 平台上，调用 `security delete-generic-password` 删除与当前用户 (`$USER`) 和 service name 关联的 generic password 条目。
- 仅对 `darwin` 平台生效，其他平台直接 no-op。
- 使用 `execa` 以 `shell: true` 执行命令。
- 若删除失败（exit code ≠ 0），抛出 `"Failed to delete keychain entry"`。
- service name 来自 `getMacOsKeychainStorageServiceName()`，该函数会根据 `CLAUDE_CONFIG_DIR` 是否自定义生成带 hash 后缀的唯一名称，确保多配置目录隔离。

### 2. `normalizeApiKeyForConfig(apiKey: string): string`
将 API key 截取**最后 20 个字符**，用于在 `~/.claude.json` 的 `customApiKeyResponses.approved` / `rejected` 列表中进行去重和匹配。
- 选择尾部 20 位是因为 Anthropic API key 的前缀通常是公开的格式标识（如 `sk-ant-api03-`），尾部才是唯一性较高的部分。
- 该标准化逻辑与 `auth.ts` 中的 `isCustomApiKeyApproved()`、`saveApiKey()` 保持一致。

## 具体技术实现

### Keychain 删除命令构造
```ts
const storageServiceName = getMacOsKeychainStorageServiceName()
const result = await execa(
  `security delete-generic-password -a $USER -s "${storageServiceName}"`,
  { shell: true, reject: false },
)
```
- `-a $USER`：指定 account 为当前用户。
- `-s "${storageServiceName}"`：指定 service name。
- `reject: false`：即使 keychain 中不存在该条目（exit code 44），也视为可接受的结果；但当前实现对所有非零 exit code 统一抛错，未区分 "not found"。

### API Key 标准化
```ts
export function normalizeApiKeyForConfig(apiKey: string): string {
  return apiKey.slice(-20)
}
```
- 时间复杂度 O(1)（字符串切片）。
- 无外部依赖，纯字符串操作。

## 关键代码路径与文件引用

| 功能 | 代码位置 | 依赖 |
|------|---------|------|
| Keychain 删除 | `maybeRemoveApiKeyFromMacOSKeychainThrows` L4-15 | `execa`, `src/utils/secureStorage/macOsKeychainHelpers.ts` (`getMacOsKeychainStorageServiceName`) |
| Key 标准化 | `normalizeApiKeyForConfig` L17-19 | 无外部依赖 |

### 调用方
- `src/utils/auth.ts`：
  - `saveApiKey()` 调用 `maybeRemoveApiKeyFromMacOSKeychain()`（内部包裹了本函数的 try-catch 版本）。
  - `removeApiKey()` 同样调用该函数。
  - `getAnthropicApiKeyWithSource()` 和 `isCustomApiKeyApproved()` 调用 `normalizeApiKeyForConfig()`。
- `src/components/Onboarding.tsx`：调用 `normalizeApiKeyForConfig()` 检查用户输入的 API key 是否已被批准。
- `src/components/Settings/Config.tsx`：调用 `maybeRemoveApiKeyFromMacOSKeychainThrows()` 在移除 API key 时清理 keychain。
- `src/interactiveHelpers.tsx`：调用 `normalizeApiKeyForConfig()`。

## 依赖与外部交互

### 上游依赖
- **`src/utils/secureStorage/macOsKeychainHelpers.ts`**：提供 `getMacOsKeychainStorageServiceName()`。该文件被设计为**零重量级依赖**（不引入 `execa` 等重型包），专门供 keychain 预取和轻量辅助使用。
- **`execa`**：用于执行 `security` 命令。

### 外部系统交互
- **macOS `security` CLI**：通过子进程调用 `security delete-generic-password` 操作系统 keychain。

## 风险、边界与改进建议

### 风险与边界
1. **未区分 "not found" 与真正删除失败**：`security delete-generic-password` 在条目不存在时返回 exit code 44，但当前实现对所有非零 exit code 统一抛错。这可能导致上层调用方误认为是删除失败，实际上只是 keychain 中原本就没有该条目。
2. **`shell: true` 的注入风险**：虽然 `storageServiceName` 来自受控的内部函数（基于固定前缀 + 配置目录 hash），且 `$USER` 来自环境变量，但 `shell: true` 始终存在潜在的命令注入风险。如果 `getMacOsKeychainStorageServiceName()` 的返回值在未来被外部输入污染，可能构成安全漏洞。
3. **跨平台 noop 的隐式假设**：非 macOS 平台直接返回，调用方需自行确保在 Linux/Windows 上有对应的回退逻辑（如清理配置文件）。当前所有调用方（`auth.ts`、`Config.tsx`）都已处理，但模块本身未显式暴露平台信息。
4. **normalize 长度固定为 20 的假设**：若 Anthropic API key 的格式在未来变长或变短，固定截取 20 位可能导致碰撞率上升或匹配失败。目前 20 位对现有 key 格式足够，但缺乏文档化说明。

### 改进建议
- **细化 exit code 处理**：对 `security delete-generic-password` 的 exit code 44（not found）做显式处理，返回 success 而非抛错，减少误报。
- **消除 `shell: true`**：将命令拆分为参数数组 `['security', 'delete-generic-password', '-a', process.env.USER || '', '-s', storageServiceName]`，通过 `execa` 的数组形式执行，彻底消除 shell 注入风险。
- **文档化 normalize 策略**：在 `normalizeApiKeyForConfig` 附近增加注释，说明为何选择尾部 20 位，以及如果 API key 格式变化应如何调整。
- **考虑提取为通用 keychain 工具**：如果未来需要支持更多 keychain 操作（如更新、查找），可将本模块扩展为 `macOsKeychainOperations.ts`，与 `macOsKeychainHelpers.ts` 和 `macOsKeychainStorage.ts` 形成更清晰的层次结构。
