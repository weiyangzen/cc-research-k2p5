# Research Document: src/services/api/claude.ts

## Executive Summary

This file (`src/services/api/claude.ts`) is the **core API communication layer** for Claude Code. It provides the primary interface for streaming and non-streaming requests to Anthropic's Claude API, handling authentication, retries, prompt caching, tool execution, and comprehensive error handling. With ~3400 lines of code, it is one of the most critical and complex modules in the entire codebase.

---

## 1. 场景与职责

### 1.1 Primary Responsibilities

| Responsibility | Description |
|---------------|-------------|
| **API Request Orchestration** | Manages the complete lifecycle of API calls from request construction to response handling |
| **Streaming Response Handling** | Processes Server-Sent Events (SSE) streams from the Anthropic API, yielding messages incrementally |
| **Non-Streaming Fallback** | Automatically falls back to non-streaming mode when streaming fails (404s, timeouts, etc.) |
| **Prompt Caching** | Implements sophisticated cache breakpoint placement and cache editing for performance optimization |
| **Tool Schema Management** | Builds and filters tool schemas, including deferred tool loading for MCP tools |
| **Retry Logic Integration** | Works with `withRetry.ts` to handle transient failures, 529 overloads, and auth errors |
| **Beta Feature Management** | Dynamically adds/removes beta headers based on feature flags and model capabilities |
| **Error Classification** | Converts API errors into user-friendly messages with recovery suggestions |
| **Usage Tracking** | Accumulates token usage and cost calculations across streaming chunks |

### 1.2 Usage Context

The module is invoked from multiple high-level contexts:

- **Main REPL Loop** (`src/query.ts`): Primary conversation interface
- **Subagent Execution** (`src/tools/AgentTool/`): Forked agent contexts
- **Compaction Operations** (`src/services/compact/`): Context summarization
- **Side Queries** (`src/utils/sideQuery.ts`): Background classification tasks
- **SDK Entry Point** (`src/entrypoints/sdk/`): External programmatic access

---

## 2. 功能点目的

### 2.1 Core Functions

#### `queryModelWithStreaming()` / `queryModelWithoutStreaming()`

**Purpose**: Primary entry points for API queries.

```typescript
export async function* queryModelWithStreaming({
  messages,
  systemPrompt,
  thinkingConfig,
  tools,
  signal,
  options,
}): AsyncGenerator<StreamEvent | AssistantMessage | SystemAPIErrorMessage, void>
```

**Key Behaviors**:
- Wraps the internal `queryModel()` generator with VCR (Video Cassette Recorder) for request/response recording
- Yields streaming events for real-time UI updates
- Returns assistant messages as they complete

#### `queryModel()` (Internal Generator)

**Purpose**: Core implementation (~1700 lines) handling the complete API interaction.

**Phases**:
1. **Pre-flight Checks**: Off-switch validation, quota checks
2. **Request Construction**: Beta header assembly, tool schema building, message normalization
3. **Streaming Execution**: SSE consumption with stall detection and idle timeout watchdog
4. **Fallback Handling**: Non-streaming retry on streaming failures
5. **Post-processing**: Usage tracking, cost calculation, cache break detection

#### `queryHaiku()` / `queryWithModel()`

**Purpose**: Simplified interfaces for specific use cases.

- `queryHaiku()`: Fast classification/summarization tasks using the small fast model
- `queryWithModel()`: Direct model queries with full infrastructure (auth, betas, headers)

### 2.2 Supporting Functions

| Function | Purpose |
|----------|---------|
| `getExtraBodyParams()` | Parses `CLAUDE_CODE_EXTRA_BODY` env var and merges beta headers |
| `getPromptCachingEnabled()` | Determines if prompt caching should be used based on model and env |
| `getCacheControl()` | Builds cache control blocks with scope and TTL |
| `addCacheBreakpoints()` | Places cache markers on messages; handles cached microcompact edits |
| `buildSystemPromptBlocks()` | Constructs system prompt with optional caching |
| `userMessageToMessageParam()` / `assistantMessageToMessageParam()` | Converts internal message types to API format |
| `stripExcessMediaItems()` | Removes oldest media when >100 items (API limit) |
| `executeNonStreamingRequest()` | Fallback request handler with retry logic |
| `adjustParamsForNonStreaming()` | Caps max_tokens and adjusts thinking budget for non-streaming |
| `getMaxOutputTokensForModel()` | Determines output token limit with slot-reservation cap |
| `updateUsage()` / `accumulateUsage()` | Aggregates token usage from streaming chunks |
| `cleanupStream()` | Releases stream resources to prevent memory leaks |

---

## 3. 具体技术实现

### 3.1 Request Construction Pipeline

```
┌─────────────────────────────────────────────────────────────────┐
│  Phase 1: Beta Header Assembly                                    │
│  - getMergedBetas() for model-specific betas                     │
│  - Advisor beta if enabled                                       │
│  - Tool search beta if deferred tools present                    │
│  - Prompt caching scope beta for global cache                    │
│  - Sticky-on latches (AFK mode, fast mode, cache editing)        │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│  Phase 2: Tool Schema Building                                    │
│  - Filter tools based on tool search mode                        │
│  - Add defer_loading for deferred tools                          │
│  - Build schemas via toolToAPISchema()                           │
│  - Append advisor tool schema if enabled                         │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│  Phase 3: Message Normalization                                   │
│  - normalizeMessagesForAPI()                                     │
│  - Strip tool-reference blocks if tool search disabled           │
│  - ensureToolResultPairing() for orphaned tool_uses              │
│  - stripAdvisorBlocks() if advisor beta missing                  │
│  - stripExcessMediaItems() for API limits                        │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│  Phase 4: System Prompt Construction                              │
│  - getAttributionHeader() for fingerprinting                     │
│  - getCLISyspromptPrefix() for CLI metadata                      │
│  - Advisor instructions if enabled                               │
│  - Chrome tool search instructions if needed                     │
│  - buildSystemPromptBlocks() with cache control                  │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│  Phase 5: Parameter Assembly (paramsFromContext)                  │
│  - Dynamic 1M context beta injection                             │
│  - Bedrock-specific beta handling                                │
│  - Effort parameter configuration                                │
│  - Task budget configuration                                     │
│  - Thinking configuration (adaptive vs budget)                   │
│  - Fast mode speed parameter                                     │
│  - addCacheBreakpoints() for final message preparation           │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 Streaming Event Processing

The streaming loop handles these event types from the Anthropic API:

| Event Type | Handler Action |
|------------|----------------|
| `message_start` | Captures initial message metadata, usage, TTFT calculation |
| `content_block_start` | Initializes content block accumulator based on type (text, tool_use, thinking, etc.) |
| `content_block_delta` | Appends delta to appropriate block (text_delta, input_json_delta, thinking_delta, signature_delta) |
| `content_block_stop` | Finalizes block, normalizes content, yields AssistantMessage |
| `message_delta` | Updates usage, stop_reason, cost; handles max_tokens errors |
| `message_stop` | No-op (end marker) |

### 3.3 Key Data Structures

#### Options Interface

```typescript
export type Options = {
  getToolPermissionContext: () => Promise<ToolPermissionContext>
  model: string
  toolChoice?: BetaToolChoiceTool | BetaToolChoiceAuto
  isNonInteractiveSession: boolean
  extraToolSchemas?: BetaToolUnion[]
  maxOutputTokensOverride?: number
  fallbackModel?: string
  onStreamingFallback?: () => void
  querySource: QuerySource
  agents: AgentDefinition[]
  allowedAgentTypes?: string[]
  hasAppendSystemPrompt: boolean
  fetchOverride?: ClientOptions['fetch']
  enablePromptCaching?: boolean
  skipCacheWrite?: boolean
  temperatureOverride?: number
  effortValue?: EffortValue
  mcpTools: Tools
  hasPendingMcpServers?: boolean
  queryTracking?: QueryChainTracking
  agentId?: AgentId
  outputFormat?: BetaJSONOutputFormat
  fastMode?: boolean
  advisorModel?: string
  addNotification?: (notif: Notification) => void
  taskBudget?: { total: number; remaining?: number }
}
```

#### Cache Editing Types (Cached Microcompact)

```typescript
type CachedMCEditsBlock = {
  type: 'cache_edits'
  edits: { type: 'delete'; cache_reference: string }[]
}

type CachedMCPinnedEdits = {
  userMessageIndex: number
  block: CachedMCEditsBlock
}
```

### 3.4 Retry and Fallback Mechanisms

#### Streaming to Non-Streaming Fallback

Triggered by:
- Stream idle timeout (90s default, watchdog-based)
- Streaming stalls (30s threshold between chunks)
- 404 errors during stream creation
- General streaming errors (when not disabled via feature flag)

```typescript
// Fallback flow
if (streamingError) {
  didFallBackToNonStreaming = true
  const result = yield* executeNonStreamingRequest(
    clientOptions,
    retryOptions,
    paramsFromContext,
    onAttempt,
    captureRequest,
    originatingRequestId
  )
  // Yield result as AssistantMessage
}
```

#### Model Fallback (529 Overload)

When 3 consecutive 529 errors occur with Opus models:
1. `withRetry.ts` throws `FallbackTriggeredError`
2. `query.ts` catches and switches to `fallbackModel`
3. Retries entire request with new model
4. Strips thinking signatures if switching to unprotected model

### 3.5 Prompt Caching Implementation

#### Cache Breakpoint Placement

```typescript
// Exactly one message-level cache_control marker per request
const markerIndex = skipCacheWrite ? messages.length - 2 : messages.length - 1
```

- **Normal mode**: Marker on last message (encourages cache writes)
- **Skip cache write mode**: Marker on second-to-last message (fire-and-forget forks)

#### Cache Editing (Cached Microcompact)

When `CACHED_MICROCOMPACT` feature is enabled:

1. **Consumption**: `consumePendingCacheEdits()` retrieves pending deletions
2. **Pinning**: Previously pinned edits re-inserted at original positions
3. **New Edits**: Inserted into last user message
4. **Deduplication**: Prevents duplicate cache_reference deletions
5. **cache_reference**: Added to tool_result blocks before last cache_control

---

## 4. 关键代码路径与文件引用

### 4.1 Call Graph

```
┌─────────────────────────────────────────────────────────────────────┐
│                           CALLERS                                    │
├─────────────────────────────────────────────────────────────────────┤
│  src/query.ts                │ Main REPL loop                        │
│  src/query/deps.ts           │ Dependency injection for tests        │
│  src/services/compact/       │ Context compaction/summarization      │
│  src/tools/AgentTool/        │ Subagent execution                    │
│  src/utils/hooks/            │ Hook execution                        │
│  src/utils/sideQuery.ts      │ Background queries                    │
│  src/components/agents/      │ Agent generation                      │
│  src/services/awaySummary.ts │ Away session summaries                │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│                    src/services/api/claude.ts                        │
│  ├─ queryModelWithStreaming()                                       │
│  ├─ queryModelWithoutStreaming()                                    │
│  ├─ queryHaiku()                                                    │
│  └─ queryWithModel()                                                │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│                         DEPENDENCIES                                 │
├─────────────────────────────────────────────────────────────────────┤
│  @anthropic-ai/sdk           │ Anthropic SDK (BetaMessageStream)     │
│  src/services/api/client.ts  │ getAnthropicClient()                  │
│  src/services/api/withRetry.ts│ Retry wrapper with backoff           │
│  src/services/api/errors.ts  │ Error classification                  │
│  src/services/api/logging.ts │ Analytics logging                     │
│  src/services/api/promptCacheBreakDetection.ts │ Cache break tracking│
│  src/utils/betas.ts          │ Beta header management                │
│  src/utils/context.ts        │ Model context limits                  │
│  src/utils/model/model.ts    │ Model resolution                      │
│  src/utils/messages.ts       │ Message normalization                 │
│  src/utils/api.ts            │ API utilities                         │
│  src/Tool.ts                 │ Tool type definitions                 │
└─────────────────────────────────────────────────────────────────────┘
```

### 4.2 Critical Import Paths

```typescript
// SDK Types
import type { BetaMessageStreamParams, BetaContentBlock, ... } from '@anthropic-ai/sdk/resources/beta/messages/messages.mjs'
import type { Stream } from '@anthropic-ai/sdk/streaming.mjs'

// Internal API Layer
import { getAnthropicClient, CLIENT_REQUEST_ID_HEADER } from './client.js'
import { withRetry, CannotRetryError, FallbackTriggeredError } from './withRetry.js'
import { getAssistantMessageFromError, API_ERROR_MESSAGE_PREFIX } from './errors.js'
import { logAPIQuery, logAPIError, logAPISuccessAndDuration, EMPTY_USAGE } from './logging.js'
import { recordPromptState, checkResponseForCacheBreak, CACHE_TTL_1HOUR_MS } from './promptCacheBreakDetection.js'

// Feature Flags
import { feature } from 'bun:bundle'

// State Management
import { getSessionId, setLastMainRequestId, ... } from 'src/bootstrap/state.js'

// Model/Context Utilities
import { getModelMaxOutputTokens, getSonnet1mExpTreatmentEnabled, CAPPED_DEFAULT_MAX_TOKENS } from 'src/utils/context.js'
import { getDefaultSonnetModel, getSmallFastModel, normalizeModelStringForAPI } from 'src/utils/model/model.js'
import { getMergedBetas, getToolSearchBetaHeader, shouldIncludeFirstPartyOnlyBetas } from 'src/utils/betas.js'
```

---

## 5. 依赖与外部交互

### 5.1 External Dependencies

| Package | Usage |
|---------|-------|
| `@anthropic-ai/sdk` | Core SDK for API communication |
| `@anthropic-ai/bedrock-sdk` | AWS Bedrock provider (conditional import) |
| `@anthropic-ai/vertex-sdk` | Google Vertex AI provider (conditional import) |
| `@anthropic-ai/foundry-sdk` | Azure Foundry provider (conditional import) |
| `bun:bundle` | Feature flag system via `feature()` |

### 5.2 Environment Variables

| Variable | Purpose |
|----------|---------|
| `CLAUDE_CODE_EXTRA_BODY` | JSON override for API request body |
| `CLAUDE_CODE_EXTRA_METADATA` | Additional metadata for API requests |
| `CLAUDE_CODE_MAX_OUTPUT_TOKENS` | Override max output tokens |
| `DISABLE_PROMPT_CACHING` | Globally disable prompt caching |
| `DISABLE_PROMPT_CACHING_HAIKU` | Disable caching for Haiku model |
| `DISABLE_PROMPT_CACHING_SONNET` | Disable caching for Sonnet model |
| `DISABLE_PROMPT_CACHING_OPUS` | Disable caching for Opus model |
| `ENABLE_PROMPT_CACHING_1H_BEDROCK` | Enable 1h TTL for Bedrock |
| `CLAUDE_CODE_DISABLE_THINKING` | Disable thinking feature |
| `CLAUDE_CODE_DISABLE_ADAPTIVE_THINKING` | Force budget-based thinking |
| `CLAUDE_ENABLE_STREAM_WATCHDOG` | Enable stream idle timeout |
| `CLAUDE_STREAM_IDLE_TIMEOUT_MS` | Custom idle timeout duration |
| `CLAUDE_CODE_DISABLE_NONSTREAMING_FALLBACK` | Disable streaming→non-streaming fallback |
| `API_TIMEOUT_MS` | Request timeout override |

### 5.3 Beta Headers Used

| Header | Feature | Condition |
|--------|---------|-----------|
| `prompt-caching-2025-01-01` | Prompt caching | Always for supported models |
| `context-1m-2025-01-01` | 1M context window | Sonnet 1M experiment |
| `advanced-tool-use-2025-03-05` | Tool search (1P) | Tool search enabled |
| `tool-search-tool-2025-03-05` | Tool search (Vertex/Bedrock) | Tool search enabled |
| `fast-mode-2025-01-01` | Fast mode | Fast mode active |
| `afk-mode-2025-03-01` | Auto mode | Auto mode active |
| `cache-editing-2025-03-01` | Cached microcompact | Feature enabled |
| `structured-outputs-2025-03-01` | JSON output format | Structured output requested |
| `advisor-2025-03-01` | Advisor tool | Advisor enabled |
| `task-budgets-2026-03-13` | Task budgets | Task budget specified |

---

## 6. 风险、边界与改进建议

### 6.1 Known Risks

#### Risk 1: Stream Resource Leaks

**Issue**: Native TLS/socket buffers in Response objects can leak if not explicitly released.

**Mitigation**: 
- `releaseStreamResources()` function cancels stream and response body
- Called in `finally` block and at generator exit
- Added telemetry to verify cleanup (`tengu_stream_loop_exited_after_watchdog`)

#### Risk 2: Double Tool Execution on Fallback

**Issue**: Streaming fallback can cause tools to execute twice if partial stream already started tool execution.

**Mitigation**:
- `CLAUDE_CODE_DISABLE_NONSTREAMING_FALLBACK` env var to disable fallback
- `tengu_disable_streaming_to_non_streaming_fallback` feature flag
- Streaming tool executor discard/recreation on fallback

#### Risk 3: Cache Breaks from Dynamic Headers

**Issue**: Mid-session toggles of AFK mode, fast mode, or cache editing change beta headers, busting prompt cache.

**Mitigation**:
- Sticky-on latches in bootstrap state (`setAfkModeHeaderLatched`, etc.)
- Headers remain stable once first sent
- Cache break detection tracks header changes

#### Risk 4: 529 Overload Cascade

**Issue**: Retries during capacity overloads amplify gateway pressure.

**Mitigation**:
- `FOREGROUND_529_RETRY_SOURCES` whitelist
- Background queries (classifiers, suggestions) bail immediately
- Exponential backoff with jitter
- Model fallback after 3 consecutive 529s

#### Risk 5: Tool Use/Result Mismatch

**Issue**: Orphaned tool_use blocks without matching tool_result cause API 400 errors.

**Mitigation**:
- `ensureToolResultPairing()` normalizes message history
- Synthetic tool_result injection for orphaned tool_uses
- Telemetry logging for root cause analysis

### 6.2 Edge Cases Handled

| Edge Case | Handling |
|-----------|----------|
| Empty stream (no events) | Falls back to non-streaming |
| Stream with message_start but no content | Falls back to non-streaming |
| User abort during streaming | Throws `APIUserAbortError`, cleanup in finally |
| SDK timeout (not user abort) | Converts to `APIConnectionTimeoutError` |
| 404 on streaming endpoint | Falls back to non-streaming |
| 401/403 auth errors | Clears caches, retries with fresh client |
| Max tokens context overflow | Adjusts max_tokens for retry |
| Prompt too long | Yields error message for reactive compact handling |
| Image/PDF size errors | Yields error with recovery suggestions |
| Model context window exceeded | Treated as max_output_tokens for recovery |

### 6.3 Improvement Opportunities

#### 1. Reduce Module Size

**Current**: ~3400 lines

**Suggestion**: Split into submodules:
- `claude/requestBuilder.ts` - Request construction
- `claude/streamHandler.ts` - Streaming event processing
- `claude/cacheManager.ts` - Prompt caching logic
- `claude/fallbackHandler.ts` - Non-streaming fallback

#### 2. Improve Testability

**Current**: Heavy use of closure-captured state in generators

**Suggestion**: 
- Extract pure functions for message transformation
- Make retry logic more composable
- Add explicit state machine for streaming phases

#### 3. Enhanced Observability

**Current**: Event-based logging with `logEvent()`

**Suggestion**:
- Add OpenTelemetry spans for each phase
- Structured logging for cache hit/miss ratios
- Per-tool latency tracking

#### 4. Cache Warmup Strategy

**Current**: Reactive cache break detection

**Suggestion**:
- Proactive cache warming for predictable context changes
- Predictive TTL management based on user patterns

#### 5. Streaming Resilience

**Current**: 90s idle timeout, 30s stall detection

**Suggestion**:
- Adaptive timeouts based on model and context size
- Chunk-size based health checks
- Partial response preservation for very long generations

### 6.4 Configuration Recommendations

For high-reliability deployments:

```bash
# Disable problematic fallbacks
export CLAUDE_CODE_DISABLE_NONSTREAMING_FALLBACK=true

# Extended timeouts for large contexts
export CLAUDE_STREAM_IDLE_TIMEOUT_MS=180000
export API_TIMEOUT_MS=900000

# Stable caching behavior
export DISABLE_PROMPT_CACHING=false

# Debug logging for cache analysis
export CLAUDE_CODE_DEBUG=true
```

---

## 7. Appendix: Key Constants

```typescript
// Non-streaming token cap
export const MAX_NON_STREAMING_TOKENS = 64_000

// Default max retries
const DEFAULT_MAX_RETRIES = 10

// 529 retry limit before model fallback
const MAX_529_RETRIES = 3

// Retry backoff base
export const BASE_DELAY_MS = 500

// Cache TTL thresholds
export const CACHE_TTL_5MIN_MS = 5 * 60 * 1000
export const CACHE_TTL_1HOUR_MS = 60 * 60 * 1000

// Stream watchdog defaults
const STREAM_IDLE_TIMEOUT_MS = 90_000
const STALL_THRESHOLD_MS = 30_000

// Fast mode cooldown
const DEFAULT_FAST_MODE_FALLBACK_HOLD_MS = 30 * 60 * 1000
const MIN_COOLDOWN_MS = 10 * 60 * 1000
```

---

## 8. Related Files Reference

| File | Relationship |
|------|--------------|
| `src/services/api/client.ts` | Anthropic client factory with provider routing |
| `src/services/api/withRetry.ts` | Retry logic with backoff and error classification |
| `src/services/api/errors.ts` | Error message generation and classification |
| `src/services/api/logging.ts` | Analytics event logging |
| `src/services/api/promptCacheBreakDetection.ts` | Cache break detection and diagnostics |
| `src/query.ts` | Primary caller - main query loop |
| `src/query/deps.ts` | Dependency injection for testing |
| `src/utils/betas.ts` | Beta header management |
| `src/utils/context.ts` | Model context limits |
| `src/utils/messages.ts` | Message normalization utilities |
