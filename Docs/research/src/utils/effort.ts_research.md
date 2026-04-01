# Research: src/utils/effort.ts

## 场景与职责

该模块管理 Claude Code 的“effort level”功能，即控制模型推理深度的参数（`low` / `medium` / `high` / `max`，以及内部 ant-only 的数字值）。它负责：
- 判断当前模型是否支持 effort 参数；
- 解析用户输入、环境变量、设置文件中的 effort 值；
- 决定最终发送到 API 的 effort 值；
- 控制 effort 值的持久化策略；
- 提供用户界面的 effort 描述文本。

## 功能点目的

1. **模型 effort 支持判定 (`modelSupportsEffort`)**
   - 可通过 `CLAUDE_CODE_ALWAYS_ENABLE_EFFORT` 强制开启。
   - 支持第三方模型覆盖（`get3PModelCapabilityOverride`）。
   - 明确支持 `opus-4-6`、`sonnet-4-6`；明确排除含 `haiku`、`sonnet`、`opus` 的旧模型（除 4-6 外）。
   - 未知模型字符串在一方 API（`firstParty`）下默认开启，第三方默认关闭。

2. **模型 max effort 支持判定 (`modelSupportsMaxEffort`)**
   - `max` 仅限 `opus-4-6` 及内部 ant 模型；其他模型返回 `false`。

3. **effort 值解析 (`parseEffortValue`)**
   - 支持字符串 level（`low`/`medium`/`high`/`max`）和整数数字。
   - 数字值仅限 ant 内部使用。

4. **持久化过滤 (`toPersistableEffort`)**
   - 仅 `low`/`medium`/`high` 可持久化到设置文件。
   - `max` 仅 ant 用户可持久化；外部用户为会话级。
   - 数字值不持久化。

5. **初始设置读取 (`getInitialEffortSetting`)**
   - 从 `getInitialSettings().effortLevel` 读取并经过 `toPersistableEffort` 过滤。

6. **ModelPicker 持久化决策 (`resolvePickerEffortPersistence`)**
   - 若用户曾在 picker 中显式切换过 effort，或选择的 effort 与模型默认值不同，则持久化；否则返回 `undefined`，使未来模型默认变更能自动生效。

7. **环境变量覆盖 (`getEffortEnvOverride`)**
   - `CLAUDE_CODE_EFFORT_LEVEL` 可设为具体值；设为 `unset` 或 `auto` 时返回 `null`（表示不发送 effort 参数）。

8. **最终 API effort 解析 (`resolveAppliedEffort`)**
   - 优先级：`env` → `appState` → `model default`。
   - 若解析为 `max` 但模型不支持，自动降级为 `high`。

9. **显示级 effort (`getDisplayedEffortLevel` / `getEffortSuffix`)**
   - 基于 `resolveAppliedEffort`，未设置时回退为 `high`（与 API 行为一致）。
   - `getEffortSuffix` 生成 ` with {level} effort` 后缀，供 Logo/Spinner 显示。

10. **数值 effort 转换 (`convertEffortValueToLevel`)**
    - ant 用户：≤50→low，≤85→medium，≤100→high，>100→max。
    - 外部用户：数字值回退 `high`。

11. **模型默认 effort (`getDefaultEffortForModel`)**
    - ant 用户：优先读取 `antModels.ts` 中的模型配置；默认返回 `undefined`（即 API 的 `high`）。
    - 外部用户：`opus-4-6` 对 Pro/Max/Team 在功能开关开启时默认 `medium`；`ultrathink` 开启且模型支持 effort 时也默认 `medium`。

12. **Opus 默认 effort 配置 (`getOpusDefaultEffortConfig`)**
    - 通过 GrowthBook feature flag `tengu_grey_step2` 控制是否向用户展示“Opus 推荐 medium effort”的提示文案。

## 具体技术实现

- **模型字符串匹配**：大量使用 `model.toLowerCase().includes(...)` 进行模型识别。
- **订阅状态判断**：`isProSubscriber()`、`isMaxSubscriber()`、`isTeamSubscriber()` 决定默认 effort。
- **功能开关**：`isUltrathinkEnabled()`、`getFeatureValue_CACHED_MAY_BE_STALE('tengu_grey_step2', ...)`。
- **注释标记**：多处使用 `// @[MODEL LAUNCH]: ...` 注释提醒模型发布负责人同步更新 allowlist。

## 关键代码路径与文件引用

- 当前文件：`src/utils/effort.ts`
- 被调用方（广泛分布）：
  - `src/main.tsx`
  - `src/screens/REPL.tsx`
  - `src/components/ModelPicker.tsx`
  - `src/components/EffortCallout.tsx` / `src/components/EffortIndicator.ts`
  - `src/components/LogoV2/CondensedLogo.tsx` / `src/components/LogoV2/LogoV2.tsx`
  - `src/components/PromptInput/PromptInput.tsx`
  - `src/components/Spinner.tsx`
  - `src/commands/effort/effort.tsx` / `src/commands/effort/index.ts`
  - `src/commands/model/model.tsx`
  - `src/services/api/claude.ts` / `src/services/api/logging.ts`
  - `src/state/AppStateStore.ts`
  - `src/utils/handlePromptSubmit.ts`
  - `src/utils/model/antModels.ts`
  - 大量其他组件和工具
- 依赖：
  - `src/entrypoints/sdk/runtimeTypes.js` → `EffortLevel`
  - `src/services/analytics/growthbook.js` → `getFeatureValue_CACHED_MAY_BE_STALE`
  - `src/utils/auth.js` → 订阅状态判断
  - `src/utils/envUtils.js` → `isEnvTruthy`
  - `src/utils/model/modelSupportOverrides.js` → `get3PModelCapabilityOverride`
  - `src/utils/model/providers.js` → `getAPIProvider`
  - `src/utils/settings/settings.js` → `getInitialSettings`
  - `src/utils/thinking.js` → `isUltrathinkEnabled`

## 依赖与外部交互

| 依赖 | 说明 |
|------|------|
| `process.env.CLAUDE_CODE_EFFORT_LEVEL` | 环境变量覆盖 |
| `process.env.CLAUDE_CODE_ALWAYS_ENABLE_EFFORT` | 强制开启 effort |
| `process.env.USER_TYPE` | ant-only 数字 effort 与 max 持久化 |
| GrowthBook | `tengu_grey_step2` 功能开关 |
| `antModels.ts` | ant 内部模型默认 effort 配置 |

## 风险、边界与改进建议

- **风险**：模型识别基于字符串包含匹配，若未来出现命名冲突（如某第三方模型名恰好包含 `opus-4-6` 子串），会导致误判。
- **边界**：`max` 的降级逻辑（`max`→`high`）在 `resolveAppliedEffort` 中硬编码，若未来更多模型支持 `max`，需同步更新 `modelSupportsMaxEffort`。
- **边界**：`getDefaultEffortForModel` 对外部用户的默认逻辑与模型发布策略强耦合，注释已明确提醒需通知 DRI 和 research。
- **改进建议**：
  1. 将模型 effort 支持表从字符串包含匹配改为精确前缀/正则匹配表，提高可维护性和准确性。
  2. 将 `getDefaultEffortForModel` 中的订阅类型判断与 feature flag 逻辑抽离到独立配置对象，降低模型发布时的修改风险。
  3. 增加 effort 值变更的 telemetry 事件，便于分析用户实际使用情况。
