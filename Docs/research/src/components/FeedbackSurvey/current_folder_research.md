# `src/components/FeedbackSurvey` 代码研究

本研究只基于仓库中的代码、配置实现、测试缺口与必要运行时上下文完成，未把 README、`docs/`、`Docs/` 或其他 Markdown 文档作为研究对象。

## 场景与职责

`src/components/FeedbackSurvey` 是 REPL 主输入区上的一组“轻量问卷与转录分享”能力，不是单个组件。它负责在合适的会话时机，把用户对当前会话、memory 使用效果、session compaction 后体验的反馈，映射为一组直接复用主输入框的数字键问卷。

当前目录只有 9 个实现文件，没有同目录测试、脚本或文档型辅助文件：

- [`FeedbackSurvey.tsx`](/home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/FeedbackSurvey.tsx)
- [`FeedbackSurveyView.tsx`](/home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/FeedbackSurveyView.tsx)
- [`TranscriptSharePrompt.tsx`](/home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/TranscriptSharePrompt.tsx)
- [`submitTranscriptShare.ts`](/home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/submitTranscriptShare.ts)
- [`useDebouncedDigitInput.ts`](/home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useDebouncedDigitInput.ts)
- [`useFeedbackSurvey.tsx`](/home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useFeedbackSurvey.tsx)
- [`useMemorySurvey.tsx`](/home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useMemorySurvey.tsx)
- [`usePostCompactSurvey.tsx`](/home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/usePostCompactSurvey.tsx)
- [`useSurveyState.tsx`](/home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useSurveyState.tsx)

职责可分为 4 层：

- 展示层：`FeedbackSurvey.tsx` 负责根据状态切换主问卷、感谢态、转录分享提示、提交中、已提交等 UI。[状态分支]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/FeedbackSurvey.tsx#L32 )
- 输入层：`FeedbackSurveyView.tsx`、`TranscriptSharePrompt.tsx`、`useDebouncedDigitInput.ts` 负责把主输入框中的数字键映射成问卷响应，并做 400ms 去抖，避免用户键入普通数字文本时误提交。[数字映射]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/FeedbackSurveyView.tsx#L12 )、[`DEFAULT_DEBOUNCE_MS`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useDebouncedDigitInput.ts#L8 )
- 状态机层：`useSurveyState.tsx` 把多类 survey 统一成 `closed/open/thanks/transcript_prompt/submitting/submitted` 六态状态机，并统一 appearance id、感谢态自动关闭、转录提交流程。[状态类型与回调协议]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useSurveyState.tsx#L5 )
- 触发层：`useFeedbackSurvey.tsx`、`useMemorySurvey.tsx`、`usePostCompactSurvey.tsx` 决定“什么时候出现哪种问卷”，并接入动态配置、GrowthBook/Statsig 缓存、全局配置、策略限制、埋点与网络提交流程。

它在 REPL 中不是独立页面，而是 prompt 输入区域的上方提示块。REPL 的渲染优先级是：

- 先显示自动运行 `/issue` 通知。
- 若 `postCompactSurvey` 打开，则优先显示压缩后问卷。
- 否则若 `memorySurvey` 打开，则显示 memory 问卷。
- 否则显示普通 session feedback survey。
- frustration transcript prompt 单独叠加在后面。

对应渲染入口在 [`src/screens/REPL.tsx#L4894`](/home/sansha/Github/claude-code-instructkr/src/screens/REPL.tsx#L4894)。

## 功能点目的

### 1. Session 级满意度问卷

`useFeedbackSurvey.tsx` 是默认问卷触发器，目标是让系统在“足够长、足够活跃、命中概率、且策略允许”的会话里偶发性地询问本轮会话体验，而不是每个回合都打扰用户。默认参数包括：

- 首次显示至少等待 10 分钟。[`minTimeBeforeFeedbackMs`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useFeedbackSurvey.tsx#L31 )
- 首次显示前至少有 5 个用户回合。[`minUserTurnsBeforeFeedback`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useFeedbackSurvey.tsx#L34 )
- 同一会话内再次出现至少间隔 1 小时和 10 个用户回合。[`minTimeBetweenFeedbackMs`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useFeedbackSurvey.tsx#L32 )、[`minUserTurnsBetweenFeedback`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useFeedbackSurvey.tsx#L35 )
- 默认概率仅 0.5%。[`probability`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useFeedbackSurvey.tsx#L38 )

### 2. Transcript 分享追问

用户在 session survey 或 memory survey 中给出 `bad` / `good` 后，系统可以进一步询问是否允许分享 transcript 给 Anthropic 进行改进分析。这个能力的目的不是一般性反馈，而是把本次会话的结构化 transcript、子 agent transcript、原始 JSONL transcript 作为问题定位样本上送。UI 在 [`TranscriptSharePrompt.tsx#L20`](/home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/TranscriptSharePrompt.tsx#L20)，提交逻辑在 [`submitTranscriptShare.ts#L29`](/home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/submitTranscriptShare.ts#L29)。

### 3. 感谢态上的后续反馈入口

`FeedbackSurveyThanks` 在 `good` 且外部传入 `onRequestFeedback` 时，会在感谢态追加 “Press [1]” 的 follow-up，让用户直接进入 `/feedback` 命令补充长文本反馈。[`showFollowUp`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/FeedbackSurvey.tsx#L119 )、[`feedbackCommand`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/FeedbackSurvey.tsx#L155 )

REPL 中这个回调最终会调用 `/feedback`。[`handleSurveyRequestFeedback`]( /home/sansha/Github/claude-code-instructkr/src/screens/REPL.tsx#L3596 )

### 4. Memory 使用效果问卷

`useMemorySurvey.tsx` 的目标不是评价整个会话，而是专门评价 Claude 是否“正确使用了 memory”。触发条件更具体：

- feature gate `tengu_dunwich_bell` 开启。[`MEMORY_SURVEY_GATE`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useMemorySurvey.tsx#L19 )、[`getFeatureValue_CACHED_MAY_BE_STALE`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useMemorySurvey.tsx#L168 )
- auto-memory 功能开启。[`isAutoMemoryEnabled()`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useMemorySurvey.tsx#L172 )
- 最近 assistant 文本显式提到了 `memory/memories`。[`MEMORY_WORD_RE`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useMemorySurvey.tsx#L23 )、[`extractTextContent`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useMemorySurvey.tsx#L187 )
- 本会话里确实发生过 Claude-managed memory file 读取。[`hasMemoryFileRead`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useMemorySurvey.tsx#L24 )

### 5. Session compaction 后问卷

`usePostCompactSurvey.tsx` 的目的是在会话发生 compact boundary 后，不立刻打断，而是等用户或 assistant 在该 boundary 之后继续产生真实消息，再以 20% 概率询问 “压缩后的体验如何”。它面向的是 compact 机制本身，而不是 Claude 输出质量本身。[`hasMessageAfterBoundary`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/usePostCompactSurvey.tsx#L17 )、[`SURVEY_PROBABILITY`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/usePostCompactSurvey.tsx#L15 )

### 6. 与主输入框共用输入通道

这个目录所有 survey 都不弹独立 modal，而是借用 REPL 当前 `inputValue`。如果用户正在输入普通文本而不是合法问卷数字，survey 会直接隐藏，避免把 `1.`、`2)` 等普通文本开头误判成问卷答案。[普通问卷隐藏逻辑]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/FeedbackSurvey.tsx#L88 )、[`SkillImprovementSurvey` 的同类复用]( /home/sansha/Github/claude-code-instructkr/src/components/SkillImprovementSurvey.tsx#L30 )

## 具体技术实现（关键流程/数据结构/协议/命令）

### 1. 统一状态机

`useSurveyState.tsx` 是整个目录的核心复用点。它抽象了统一状态机：

- `closed`
- `open`
- `thanks`
- `transcript_prompt`
- `submitting`
- `submitted`

定义见 [`useSurveyState.tsx#L5`](/home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useSurveyState.tsx#L5)。

关键状态流转如下：

1. `open()` 仅在 `closed` 时生效，并生成新的 `appearanceId`。[`open`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useSurveyState.tsx#L43 )
2. `handleSelect()` 先记录 `lastResponse` 并调用 `onSelect()` 埋点。
3. 若选择 `dismissed`，直接关闭。
4. 若 `shouldShowTranscriptPrompt(selected)` 为真，则进入 `transcript_prompt`。
5. 否则进入 `thanks`，并在 `hideThanksAfterMs` 后关闭。
6. 若 transcript 选择 `yes`，进入 `submitting`，等待异步 `onTranscriptSelect()`。
7. 成功则 `submitted`，失败或异常则回落到 `thanks`。

这意味着不同 survey 变体并不自己维护 UI 状态，只负责告诉状态机：

- 什么时候打开。
- 如何埋点。
- 是否应该继续追问 transcript。
- transcript 选项到底做什么。

### 2. 数字输入协议

主问卷的输入协议定义在 [`FeedbackSurveyView.tsx#L12`](/home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/FeedbackSurveyView.tsx#L12)：

- `1 => bad`
- `2 => fine`
- `3 => good`
- `0 => dismissed`

转录分享提示的输入协议定义在 [`TranscriptSharePrompt.tsx#L12`](/home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/TranscriptSharePrompt.tsx#L12)：

- `1 => yes`
- `2 => no`
- `3 => dont_ask_again`

真正的输入侦听由 `useDebouncedDigitInput()` 完成：

- 读取主输入框 `inputValue` 的最后一个字符。
- 用 `normalizeFullWidthDigits()` 归一化全角数字。[`normalizeFullWidthDigits`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useDebouncedDigitInput.ts#L55 )
- 命中合法数字后等待 400ms。
- 若期间未被新的输入打断，则把该数字从输入框裁掉，并执行对应回调。[`trimmed`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useDebouncedDigitInput.ts#L57 )

这个设计的关键点是“去抖后再提交”，专门规避 `"1. first item"`、`"2 things"` 这种用户正常输入数字文本时的误触发。

### 3. Session survey 的触发链

普通问卷触发链路如下：

1. REPL 计算 `hasActivePrompt`，只要权限确认、ask question、sandbox permission、elicitation 等队列里有任何活动项，就禁止 survey 打开。[`hasActivePrompt`]( /home/sansha/Github/claude-code-instructkr/src/screens/REPL.tsx#L1687 )
2. REPL 调用 `useFeedbackSurvey(messages, isLoading, submitCount, 'session', hasActivePrompt)`。[`REPL.tsx#L1690`]( /home/sansha/Github/claude-code-instructkr/src/screens/REPL.tsx#L1690 )
3. `useFeedbackSurvey` 读取三份动态配置：
   - `tengu_feedback_survey_config`
   - `tengu_bad_survey_transcript_ask_config`
   - `tengu_good_survey_transcript_ask_config`

   对应代码在 [`useFeedbackSurvey.tsx#L58`](/home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useFeedbackSurvey.tsx#L58)。
4. `shouldOpen` 会依次检查：
   - 只能在 `closed`
   - 不能 `isLoading`
   - 不能有活动 prompt
   - 需要模型命中 allowlist
   - 环境变量 `CLAUDE_CODE_DISABLE_FEEDBACK_SURVEY` 不能关闭它
   - `isFeedbackSurveyDisabled()` 不能返回真
   - 组织策略 `allow_product_feedback` 必须允许
   - 需要满足 session 内时间间隔和 turn 间隔
   - 需要通过概率判定
   - 需要满足全局跨 session 节流

   这一整段逻辑在 [`useFeedbackSurvey.tsx#L209`](/home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useFeedbackSurvey.tsx#L209)。
5. 概率并不是每次 render 重掷，而是“每个符合条件的 submitCount 只掷一次”，用 `probabilityPassedRef` 和 `lastEligibleSubmitCountRef` 防止随着 render 次数增加变成近似必现。[`probabilityPassedRef`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useFeedbackSurvey.tsx#L72 )、[`useFeedbackSurvey.tsx#L263`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useFeedbackSurvey.tsx#L263 )
6. survey 真正出现时会写入本地 session 状态，也会持久化全局 `feedbackSurveyState.lastShownTime`，用于跨 session 节流。[`updateLastShownTime`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useFeedbackSurvey.tsx#L74 )、[`GlobalConfig.feedbackSurveyState`]( /home/sansha/Github/claude-code-instructkr/src/utils/config.ts#L273 )

### 4. Transcript 分享的网络提交流程

`submitTranscriptShare()` 的完整流程如下：

1. 调 `normalizeMessagesForAPI(messages)` 把当前会话消息转成 API transcript，并过滤虚拟消息。[`submitTranscriptShare.ts#L37`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/submitTranscriptShare.ts#L37 )、[`normalizeMessagesForAPI`]( /home/sansha/Github/claude-code-instructkr/src/utils/messages.ts#L1989 )
2. 从 progress 消息里提取 `agentId`，再按 agentId 从磁盘加载子 agent transcript。[`extractAgentIdsFromMessages`]( /home/sansha/Github/claude-code-instructkr/src/utils/sessionStorage.ts#L4244 )、[`loadSubagentTranscripts`]( /home/sansha/Github/claude-code-instructkr/src/utils/sessionStorage.ts#L4297 )
3. 读取当前 session 的原始 JSONL transcript，但如果文件大于 50MB 则跳过，避免 OOM。[`getTranscriptPath`]( /home/sansha/Github/claude-code-instructkr/src/utils/sessionStorage.ts#L202 )、[`MAX_TRANSCRIPT_READ_BYTES`]( /home/sansha/Github/claude-code-instructkr/src/utils/sessionStorage.ts#L227 )
4. 组装 payload：
   - `trigger`
   - `version`
   - `platform`
   - `transcript`
   - `subagentTranscripts`
   - `rawTranscriptJsonl`

   定义见 [`submitTranscriptShare.ts#L60`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/submitTranscriptShare.ts#L60 )。
5. 用 `redactSensitiveInfo(jsonStringify(data))` 做敏感信息脱敏。`redactSensitiveInfo()` 复用的是完整 `/feedback` 报告组件中的同一套正则脱敏逻辑。[`submitTranscriptShare.ts#L72`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/submitTranscriptShare.ts#L72 )、[`Feedback.tsx#L70`]( /home/sansha/Github/claude-code-instructkr/src/components/Feedback.tsx#L70 )
6. 刷新 OAuth token，读取 auth headers，向 `https://api.anthropic.com/api/claude_code_shared_session_transcripts` 发起 POST，请求超时为 30 秒。[`submitTranscriptShare.ts#L74`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/submitTranscriptShare.ts#L74 )、[`submitTranscriptShare.ts#L87`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/submitTranscriptShare.ts#L87 )
7. 200/201 视为成功，返回 `transcript_id`；其他情况返回失败。[`submitTranscriptShare.ts#L96`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/submitTranscriptShare.ts#L96 )

### 5. Memory survey 的识别逻辑

`useMemorySurvey.tsx` 不是简单看 assistant 是否提到“memory”。它要求“提到了 memory”并且“本会话真的读过 Claude-managed memory file”。后者通过遍历 assistant `tool_use` block，匹配 `FILE_READ_TOOL_NAME`，再用 `isAutoManagedMemoryFile(file_path)` 判断是否属于自动 memory、team memory、session memory/transcript 或 agent memory。[`hasMemoryFileRead`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useMemorySurvey.tsx#L24 )、[`isAutoManagedMemoryFile`]( /home/sansha/Github/claude-code-instructkr/src/utils/memoryFileDetection.ts#L133 )

为了避免每次 render 都 O(n) 扫描 messages，它做了两层缓存：

- `seenAssistantUuids`：同一条 assistant message 只评估一次。
- `memoryReadSeen`：一旦会话里观察到 memory read，以后就不再重复全量扫描。

实现见 [`useMemorySurvey.tsx#L57`](/home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useMemorySurvey.tsx#L57)。

### 6. Post-compact survey 的延后触发

`usePostCompactSurvey.tsx` 通过 `isCompactBoundaryMessage()` 收集当前消息流中的 compact boundary uuid 集合。它并不会在 compact boundary 一出现就开问卷，而是：

1. 记录“最近一个新 boundary”到 `pendingCompactBoundaryUuid`。
2. 等待该 boundary 之后出现真正的 user/assistant 消息。
3. 再按 20% 概率打开问卷。

这样做的目的，是避免在 compact 刚发生时直接打断流式输出或工具调用。边界检测在 [`usePostCompactSurvey.tsx#L95`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/usePostCompactSurvey.tsx#L95)，boundary 类型定义在 [`messages.ts#L4608`]( /home/sansha/Github/claude-code-instructkr/src/utils/messages.ts#L4608)。

### 7. 命令与埋点

这个目录直接连接了 3 类外部命令/协议：

- `/feedback`：感谢态 follow-up 入口在 external build 中指向 `/feedback`。[`FeedbackSurvey.tsx#L155`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/FeedbackSurvey.tsx#L155 )
- `/issue`：REPL 对 `bad` 且未显示 transcript prompt 的回答可自动触发 `/issue`。[`REPL.tsx#L1694`]( /home/sansha/Github/claude-code-instructkr/src/screens/REPL.tsx#L1694 )
- OTEL + analytics：普通 survey、memory survey、post-compact survey 都同时写事件埋点与 `feedback_survey` OTel 事件。[`useFeedbackSurvey.tsx#L94`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useFeedbackSurvey.tsx#L94 )、[`useMemorySurvey.tsx#L65`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useMemorySurvey.tsx#L65 )、[`usePostCompactSurvey.tsx#L178`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/usePostCompactSurvey.tsx#L178 )

## 关键代码路径与文件引用

- 主渲染入口：[`src/screens/REPL.tsx#L1687`]( /home/sansha/Github/claude-code-instructkr/src/screens/REPL.tsx#L1687 ) 计算 `hasActivePrompt`；[`src/screens/REPL.tsx#L1690`]( /home/sansha/Github/claude-code-instructkr/src/screens/REPL.tsx#L1690 ) 挂载 `useFeedbackSurvey`、`usePostCompactSurvey`、`useMemorySurvey`。
- Survey 渲染优先级：[`src/screens/REPL.tsx#L4894`]( /home/sansha/Github/claude-code-instructkr/src/screens/REPL.tsx#L4894 )。
- 感谢态后续 `/feedback` 入口：[`src/screens/REPL.tsx#L3596`]( /home/sansha/Github/claude-code-instructkr/src/screens/REPL.tsx#L3596 )。
- 普通问卷组件：[`src/components/FeedbackSurvey/FeedbackSurvey.tsx#L20`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/FeedbackSurvey.tsx#L20 )。
- 感谢态和 follow-up：[`src/components/FeedbackSurvey/FeedbackSurvey.tsx#L111`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/FeedbackSurvey.tsx#L111 )。
- 主问卷数字映射与默认文案：[`src/components/FeedbackSurvey/FeedbackSurveyView.tsx#L12`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/FeedbackSurveyView.tsx#L12 )。
- Transcript prompt 数字映射与 learn-more 链接：[`src/components/FeedbackSurvey/TranscriptSharePrompt.tsx#L12`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/TranscriptSharePrompt.tsx#L12 )、[`src/components/FeedbackSurvey/TranscriptSharePrompt.tsx#L58`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/TranscriptSharePrompt.tsx#L58 )。
- 通用输入去抖：[`src/components/FeedbackSurvey/useDebouncedDigitInput.ts#L18`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useDebouncedDigitInput.ts#L18 )。
- 通用 survey 状态机：[`src/components/FeedbackSurvey/useSurveyState.tsx#L14`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useSurveyState.tsx#L14 )。
- Session survey 触发器：[`src/components/FeedbackSurvey/useFeedbackSurvey.tsx#L43`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useFeedbackSurvey.tsx#L43 )。
- Memory survey 触发器：[`src/components/FeedbackSurvey/useMemorySurvey.tsx#L47`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useMemorySurvey.tsx#L47 )。
- Post-compact survey 触发器：[`src/components/FeedbackSurvey/usePostCompactSurvey.tsx#L32`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/usePostCompactSurvey.tsx#L32 )。
- Transcript 提交器：[`src/components/FeedbackSurvey/submitTranscriptShare.ts#L29`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/submitTranscriptShare.ts#L29 )。
- 动态配置 hook：[`src/hooks/useDynamicConfig.ts#L8`]( /home/sansha/Github/claude-code-instructkr/src/hooks/useDynamicConfig.ts#L8 )。
- survey 禁用条件：[`src/services/analytics/config.ts#L36`]( /home/sansha/Github/claude-code-instructkr/src/services/analytics/config.ts#L36 )。
- 策略限制：[`src/services/policyLimits/index.ts#L510`]( /home/sansha/Github/claude-code-instructkr/src/services/policyLimits/index.ts#L510 )。
- 全局配置持久化字段：[`src/utils/config.ts#L273`]( /home/sansha/Github/claude-code-instructkr/src/utils/config.ts#L273 )、[`src/utils/config.ts#L278`]( /home/sansha/Github/claude-code-instructkr/src/utils/config.ts#L278 )。
- 最后 assistant 消息与 compact boundary 判定：[`src/utils/messages.ts#L331`]( /home/sansha/Github/claude-code-instructkr/src/utils/messages.ts#L331 )、[`src/utils/messages.ts#L4608`]( /home/sansha/Github/claude-code-instructkr/src/utils/messages.ts#L4608 )。
- transcript 路径、大小上限、子 agent transcript 加载：[`src/utils/sessionStorage.ts#L202`]( /home/sansha/Github/claude-code-instructkr/src/utils/sessionStorage.ts#L202 )、[`src/utils/sessionStorage.ts#L227`]( /home/sansha/Github/claude-code-instructkr/src/utils/sessionStorage.ts#L227 )、[`src/utils/sessionStorage.ts#L4244`]( /home/sansha/Github/claude-code-instructkr/src/utils/sessionStorage.ts#L4244 )、[`src/utils/sessionStorage.ts#L4297`]( /home/sansha/Github/claude-code-instructkr/src/utils/sessionStorage.ts#L4297 )。
- auto-memory 开关：[`src/memdir/paths.ts#L30`]( /home/sansha/Github/claude-code-instructkr/src/memdir/paths.ts#L30 )。
- session memory compaction 开关：[`src/services/compact/sessionMemoryCompact.ts#L403`]( /home/sansha/Github/claude-code-instructkr/src/services/compact/sessionMemoryCompact.ts#L403 )。
- `/feedback` 命令是否启用：[`src/commands/feedback/index.ts#L6`]( /home/sansha/Github/claude-code-instructkr/src/commands/feedback/index.ts#L6 )。
- `/feedback` 完整报告与脱敏/子 agent transcript 合并逻辑：[`src/components/Feedback.tsx#L70`]( /home/sansha/Github/claude-code-instructkr/src/components/Feedback.tsx#L70 )、[`src/components/Feedback.tsx#L200`]( /home/sansha/Github/claude-code-instructkr/src/components/Feedback.tsx#L200 )。
- 同类复用方：[`src/hooks/useSkillImprovementSurvey.ts#L21`]( /home/sansha/Github/claude-code-instructkr/src/hooks/useSkillImprovementSurvey.ts#L21 )、[`src/components/SkillImprovementSurvey.tsx#L17`]( /home/sansha/Github/claude-code-instructkr/src/components/SkillImprovementSurvey.tsx#L17 )。

## 依赖与外部交互

### 1. REPL 上下文依赖

这个目录不自己持有输入框，只消费 REPL 的：

- `messages`
- `isLoading`
- `submitCount`
- `inputValue`
- `setInputValue`
- `hasActivePrompt`

因此它和 REPL 的耦合很强，尤其耦合在“什么时候可以安全打断用户输入”。入口见 [`REPL.tsx#L1690`]( /home/sansha/Github/claude-code-instructkr/src/screens/REPL.tsx#L1690 ) 与 [`REPL.tsx#L4896`]( /home/sansha/Github/claude-code-instructkr/src/screens/REPL.tsx#L4896 )。

### 2. 配置与实验依赖

- 普通 session survey 依赖 `useDynamicConfig()` 异步拉取动态配置，首次 render 先用默认值。[`useDynamicConfig.ts#L8`]( /home/sansha/Github/claude-code-instructkr/src/hooks/useDynamicConfig.ts#L8 )
- memory survey 依赖 `getFeatureValue_CACHED_MAY_BE_STALE()` 读取 GrowthBook 缓存。[`growthbook.ts#L734`]( /home/sansha/Github/claude-code-instructkr/src/services/analytics/growthbook.ts#L734 )
- post-compact survey 依赖 `checkStatsigFeatureGate_CACHED_MAY_BE_STALE()` 读取 gate。[`growthbook.ts#L804`]( /home/sansha/Github/claude-code-instructkr/src/services/analytics/growthbook.ts#L804 )
- 全局节流和“别再问我”都写入 `GlobalConfig`。[`config.ts#L273`]( /home/sansha/Github/claude-code-instructkr/src/utils/config.ts#L273 )、[`config.ts#L278`]( /home/sansha/Github/claude-code-instructkr/src/utils/config.ts#L278 )

### 3. 策略、隐私与提供方边界

- survey UI 会被 `isFeedbackSurveyDisabled()` 抑制，它只在 `test` 或 telemetry disabled 时关闭，不会因为 Bedrock/Vertex/Foundry 自动关闭。[`analytics/config.ts#L36`]( /home/sansha/Github/claude-code-instructkr/src/services/analytics/config.ts#L36 )
- 但 `/feedback` 命令本身在 Bedrock/Vertex/Foundry、essential-traffic-only、policy deny 等场景下会禁用。[`commands/feedback/index.ts#L12`]( /home/sansha/Github/claude-code-instructkr/src/commands/feedback/index.ts#L12 )
- `allow_product_feedback` 在 essential-traffic-only 且 restriction cache miss 时是 fail-closed，这会直接影响 survey 是否出现与 transcript prompt 是否出现。[`policyLimits/index.ts#L502`]( /home/sansha/Github/claude-code-instructkr/src/services/policyLimits/index.ts#L502 )

### 4. 存储与网络交互

- 读取会话 transcript 文件与子 agent transcript 文件来自 `sessionStorage`。
- 上送 transcript 依赖 OAuth token、auth headers、axios POST。
- 上送前会做统一的敏感信息脱敏。

这些交互集中在 [`submitTranscriptShare.ts`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/submitTranscriptShare.ts )。

### 5. 目录外复用关系

`FeedbackSurvey` 这一套“数字键问卷 + 主输入框隐藏策略”不只服务本目录：

- `useSkillImprovementSurvey.ts` 复用了 `FeedbackSurveyResponse` 类型，把“应用建议”映射到 `good`，把“dismiss”映射到 `dismissed`。[`useSkillImprovementSurvey.ts#L53`]( /home/sansha/Github/claude-code-instructkr/src/hooks/useSkillImprovementSurvey.ts#L53 )
- `SkillImprovementSurvey.tsx` 直接复用了 `FeedbackSurveyView` 的 `isValidResponseInput()` 作为隐藏条件。[`SkillImprovementSurvey.tsx#L7`]( /home/sansha/Github/claude-code-instructkr/src/components/SkillImprovementSurvey.tsx#L7 )

### 6. 测试与脚本现状

- `src/components/FeedbackSurvey` 目录下未发现 `test/spec` 文件。
- 同目录未发现辅助脚本。
- 仓库根目录向下 2 层范围内也未发现 `package.json`、`tsconfig*.json`、`vitest.config.*`、`jest.config.*`、`bunfig.toml` 等本地执行清单。

因此本次研究是静态代码链路研究，而不是“跑测后结论”。

## 风险、边界与改进建议

### 1. 缺少直接测试覆盖

当前目录没有专属测试，涉及的逻辑却跨越：

- prompt 输入去抖
- session 节流
- GrowthBook/Statsig gate
- 全局配置持久化
- transcript 文件读取与网络提交

建议至少补 3 组测试：

- `useDebouncedDigitInput` 的去抖、裁剪、全角数字处理。
- `useFeedbackSurvey` 的节流/概率/策略门控。
- `submitTranscriptShare` 的 50MB 大文件跳过、auth 失败、成功/失败返回值。

### 2. 全角数字支持存在前后不一致

`useDebouncedDigitInput()` 会把全角数字归一化；但 `FeedbackSurvey.tsx` 在渲染前就用原始 `inputValue` 做合法性判断，不合法就直接 `return null`。[`FeedbackSurvey.tsx#L73`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/FeedbackSurvey.tsx#L73 )、[`FeedbackSurvey.tsx#L88`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/FeedbackSurvey.tsx#L88 )

结果是：

- 感谢态 follow-up 因为不走这层隐藏判断，理论上能接受全角 `１`。
- 主问卷和 transcript prompt 可能在全角数字输入时先隐藏组件，导致归一化逻辑根本拿不到执行机会。

建议把“显示层的合法输入判断”也统一接入 `normalizeFullWidthDigits()`，不要只在去抖 hook 内做归一化。

### 3. Transcript prompt 的默认概率为 0

`tengu_bad_survey_transcript_ask_config` 和 `tengu_good_survey_transcript_ask_config` 的默认值都是 `{ probability: 0 }`。[`useFeedbackSurvey.tsx#L40`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useFeedbackSurvey.tsx#L40 )

这意味着如果动态配置尚未加载完成，早期命中的 session survey 即使用户给出 `bad/good` 也不会继续追问 transcript。这个行为未必是 bug，但会让“初次几轮”与“配置已加载后的几轮”表现不一致。

建议明确二选一：

- 要么接受这个冷启动保守策略，并在注释中写清。
- 要么改成缓存值优先而不是 0 优先，减少首轮丢失。

### 4. Memory survey 的 transcript prompt 在当前 external build 实际被禁用

`useMemorySurvey.tsx` 的 `shouldShowTranscriptPrompt()` 里硬编码了：

- `if ("external" !== 'ant') return false`

见 [`useMemorySurvey.tsx#L89`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/useMemorySurvey.tsx#L89 )。

在当前 checkout 中这会恒为真，因此 external build 下 memory survey 永远不会继续追问 transcript，哪怕用户给的是 `bad/good`。这和普通 session survey 的能力边界不一致。

建议把这个行为明确记录成产品策略，或者把 ant-only 条件移动到 REPL 挂载层，避免逻辑散落在 hook 内部。

### 5. `submitTranscriptShare()` 与完整 `/feedback` 报告的子 agent 收集策略不一致

`submitTranscriptShare()` 只通过 `extractAgentIdsFromMessages()` + `loadSubagentTranscripts()` 从磁盘收集子 agent transcript。[`submitTranscriptShare.ts#L39`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/submitTranscriptShare.ts#L39 )

而完整 `/feedback` 提交还会额外把 AppState 中的 in-process teammate transcript 合并进来。[`Feedback.tsx#L200`]( /home/sansha/Github/claude-code-instructkr/src/components/Feedback.tsx#L200 )、[`sessionStorage.ts#L4271`]( /home/sansha/Github/claude-code-instructkr/src/utils/sessionStorage.ts#L4271 )

这意味着 survey 路径上报的上下文，可能比 `/feedback` 路径少一部分“内存态的 teammate transcript”。

建议统一两条提交链的 transcript 组装逻辑，至少抽公共 helper，避免两边长期漂移。

### 6. 大 transcript 会被静默降级

原始 JSONL transcript 一旦超过 50MB，就只记录 warning 并跳过 `rawTranscriptJsonl`，但用户侧没有任何可见提示。[`submitTranscriptShare.ts#L47`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/submitTranscriptShare.ts#L47 )

这在工程上合理，但对问题定位有边界：

- 仍会上送结构化 transcript。
- 但丢失原始 JSONL 细节。

建议至少在 debug 日志之外加一个埋点字段，区分“提交成功但 raw transcript 被省略”的情况。

### 7. Post-compact gate 只在 mount 时读取一次

`usePostCompactSurvey.tsx` 用 `useEffect(..., [enabled])` 在挂载时把 `gateEnabled` 读进 state，后续不会因为远端实验刷新而重新读取。[`usePostCompactSurvey.tsx#L78`]( /home/sansha/Github/claude-code-instructkr/src/components/FeedbackSurvey/usePostCompactSurvey.tsx#L78 )

这和 `useFeedbackSurvey` 通过 `useDynamicConfig()` 持续拿配置更新的模式不一致。

建议若产品期望“实验刷新即时生效”，则把 post-compact survey 也改成可跟随缓存刷新的读取方式；如果不需要，即应在注释中明确“会话期静态 gate”是有意为之。

### 8. Survey 通过“直接隐藏”避免误触，但也会造成 UI 闪烁和感知消失

当前策略是用户一旦输入非合法数字，survey 直接 `return null`。这确实避免误提交，但也带来两个体验边界：

- survey 会在用户打字时立刻消失，再在输入清空后重新出现。
- 用户可能不知道 survey 只是“暂时隐藏”，而误以为问卷已经过期。

建议保留“禁止消费数字”的同时，不一定要完全隐藏 UI；也可以只隐藏选项高亮、保留 dim 状态文案，减少感知跳变。

### 9. 当前 checkout 表现为编译后 UI 产物，类型源存在研究边界

这些 `.tsx` 文件头部已经带有 `react/compiler-runtime`、memo cache 和内联 source map，说明当前仓库快照更接近“可读编译产物”。例如多个文件源码映射里引用 `./utils.js` 类型，但当前目录里并没有对应源文件落地。

这不影响运行态链路研究，但会影响两件事：

- 类型定义无法在本目录内闭环核对。
- 行号对应的是当前产物文件，而不一定是原始上游手写源码。

建议后续如果要做重构或补测，优先回到未编译源码或补齐缺失类型源。

### 10. ant-only frustration survey 在当前 checkout 只剩引用，不在目录中落地

REPL 里存在 ant-only 条件导入 `src/components/FeedbackSurvey/useFrustrationDetection.js` 的代码；当前 external checkout 中该文件并不在目录列表里，fallback 直接返回关闭态 stub。[`REPL.tsx#L104`]( /home/sansha/Github/claude-code-instructkr/src/screens/REPL.tsx#L104 )

这说明 `FeedbackSurvey` 在产品设计上还有一个“frustration -> transcript share”的分支，但当前仓库切片里看不到实现本体。研究普通 session/memory/post-compact 分支没有问题，但如果后续要做完整闭环改动，需要先确认 ant 分支源码位置。
