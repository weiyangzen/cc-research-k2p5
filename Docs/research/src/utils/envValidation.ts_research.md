# Research: src/utils/envValidation.ts

## 场景与职责

该模块提供对环境变量中“有界整数值”的验证与规范化能力。许多 Claude Code 的内部行为允许通过环境变量微调（如输出长度限制、并发数、超时时间等），但为了避免用户设置极端值导致性能或稳定性问题，需要对输入值进行解析、下限校验和上限截断。模块将验证结果结构化返回，便于调用方同时获取“有效值”和“状态说明”。

## 功能点目的

1. **有界整数环境变量验证 (`validateBoundedIntEnvVar`)**
   - 输入：变量名、原始字符串值、默认值、上限值。
   - 输出：`EnvVarValidationResult`，包含：
     - `effective`：最终生效的数值。
     - `status`：`'valid'`（有效）/`'capped'`（被截断到上限）/`'invalid'`（解析失败，使用默认值）。
     - `message`（可选）：人类可读的状态说明。
   - 行为：
     - 未设置值 → 返回默认值，`status: 'valid'`。
     - 解析为 `NaN` 或 `<= 0` → 返回默认值，`status: 'invalid'`，并记录调试日志。
     - 超过上限 → 返回上限值，`status: 'capped'`，并记录调试日志。
     - 其他情况 → 返回解析值，`status: 'valid'`。

## 具体技术实现

- **日志记录**：对 `invalid` 和 `capped` 两种情况调用 `logForDebugging`，帮助排查用户配置问题。
- **类型安全**：`EnvVarValidationResult` 为结构化类型，调用方可根据 `status` 决定是否在 UI 中展示警告。
- **零副作用（除日志外）**：不修改全局状态，纯函数式输入输出。

## 关键代码路径与文件引用

- 当前文件：`src/utils/envValidation.ts`
- 被调用方：
  - `src/screens/Doctor.tsx`
  - `src/services/api/claude.ts`
  - `src/utils/task/outputFormatting.ts`
  - `src/utils/shell/outputLimits.ts`
- 依赖：
  - `src/utils/debug.js` → `logForDebugging`

## 依赖与外部交互

| 依赖 | 说明 |
|------|------|
| `logForDebugging` | 对异常/截断情况进行调试日志记录 |
| 无外部网络/文件交互 | 纯计算逻辑 |

## 风险、边界与改进建议

- **风险**：当前仅支持整数验证，若未来需要浮点数或有界字符串枚举，需新建函数或扩展本模块。
- **边界**：`<= 0` 被视为 invalid，这对某些理论上允许 0 的配置（如完全关闭某功能）不够灵活。
- **边界**：调试日志仅写入内部调试文件，不会向用户展示；调用方若未处理 `status !== 'valid'` 的情况，用户可能不知道自己的环境变量被截断或忽略。
- **改进建议**：
  1. 增加可选的 `lowerLimit` 参数（当前隐式为 1），使调用方能自定义合法下限（包括 0）。
  2. 增加 `validateBoundedFloatEnvVar` 或 `validateEnumEnvVar`，覆盖更多环境变量类型。
  3. 在 `Doctor` 屏幕或设置界面中统一展示被截断/忽略的环境变量，提升配置透明度。
