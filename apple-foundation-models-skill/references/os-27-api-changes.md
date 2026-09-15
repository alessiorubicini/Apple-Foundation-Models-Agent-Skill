# OS 27 API Changes

Source of truth: Apple Developer Documentation retrieved through `apple-doc-mcp-server` 1.9.6 on 2026-09-15.

Use this file to identify an OS 27 migration surface, then load the topic reference that owns the implementation guidance. The maintenance-only `symbol-index.md` contains every traversed documentation path.

## Framework-Wide Changes

- `LanguageModel` generalizes `LanguageModelSession` beyond the on-device system model. Implementations provide `capabilities`, an `Executor`, and `executorConfiguration`.
- `PrivateCloudComputeLanguageModel` supplies Apple's server model; it has its own availability, context-size, locale, quota, and error APIs.
- `Attachment<ImageAttachmentContent>` adds image input. `ImageReference` allows guided output and tools to refer to labeled transcript images.
- `DynamicInstructions`, `LanguageModelSession.Profile`, and `LanguageModelSession.DynamicProfile` make instructions, tools, model choice, generation options, and history transforms request-dependent.
- `SessionPropertyValues`, `@SessionPropertyEntry`, and `@SessionProperty` provide typed state shared by dynamic instructions, profiles, modifiers, and tools.
- `ContextOptions` separates prompt construction from sampling. It owns `includeSchemaInPrompt` and `ReasoningLevel` (`light`, `moderate`, `deep`, `custom(_:)`).
- `GenerationOptions.ToolCallingMode` adds `allowed`, `required`, and `disallowed`. Both sampling and tool-calling modes expose a `kind` value for inspection.
- Session response and stream overloads accept `contextOptions` and request `metadata`. Responses, stream snapshots, and sessions expose token `usage`.

## Dynamic Composition

- Builder support: `DynamicInstructionsBuilder`, `DynamicInstructionsForEach`, `AnyDynamicInstructions`, `ConditionalDynamicInstructions`, `TupleDynamicInstructions`, and `EmptyDynamicInstructions`.
- Profile support: `Profile`, `DynamicProfile`, `DynamicProfileBuilder`, `DynamicProfileModifier`, `DynamicProfileModifierContent`, `AnyDynamicProfile`, `ConditionalDynamicProfile`, and `ModifiedDynamicProfile`.
- Value modifiers: `model(_:)`, `temperature(_:)`, `samplingMode(_:)`, `maximumResponseTokens(_:)`, `reasoningLevel(_:)`, `toolCallingMode(_:)`, `historyTransform(_:)`, and `transcriptErrorHandlingPolicy(_:)`.
- Lifecycle modifiers: `onActivate`, `onDeactivate`, `onPrompt`, `onReasoning`, `onResponse`, `onToolCall`, and `onToolOutput`.
- Direct `respond` options override subprofile modifiers; the nearest subprofile modifier overrides an outer dynamic-profile default. Lifecycle callbacks accumulate instead of overriding one another.

## Transcript and Session Surface

- `Transcript.history` and `Transcript.HistoryView` expose conversational entries without the leading instructions entry. `SessionPropertyValues.history` exposes the same shared history inside dynamic components.
- `Transcript.Entry.reasoning`, `Transcript.Reasoning`, and its segments, signature, and metadata represent model reasoning separately from the response.
- Image payloads use `Transcript.Attachment`, `Transcript.ImageAttachment`, `Transcript.AttachmentSegment`, and `Transcript.Segment.attachment`.
- Prompt, response, reasoning, and tool-call structures add metadata-aware initializers or properties. `Transcript.Prompt` also carries `ContextOptions`.
- `Transcript.structuredTranscript` bridges to the `Evaluations` framework's `StructuredTranscript`.
- `LanguageModelSession.Error` adds `concurrentRequests` and `transcriptMutationWhileResponding`.
- `TranscriptErrorHandlingPolicy` adds `revertTranscript` and `preserveTranscript`.

## Models, Errors, and Usage

- `SystemLanguageModel.variant` reports a `Variant`; current documented cases are `core3` and `coreAdvanced3`, with `displayName` for user-facing presentation.
- `SystemLanguageModel.Error.assetsUnavailable` replaces the corresponding deprecated generation error.
- `LanguageModelError` separates model failures into `contextSizeExceeded`, `guardrailViolation`, `rateLimited`, `refusal`, `timeout`, `unsupportedCapability`, `unsupportedGenerationGuide`, `unsupportedLanguageOrLocale`, and `unsupportedTranscriptContent`. Each case carries a typed context value; refusal provides an explanation response and stream.
- `LanguageModelSession.Usage` reports input total/cached tokens, output total/reasoning tokens, aggregate total, and model-defined metadata. `Response.usage` and `ResponseStream.Snapshot.usage` provide per-result values; snapshots also expose `transcriptEntries`.
- `PrivateCloudComputeLanguageModel.QuotaUsage.Status` distinguishes `belowLimit` and `limitReached`; the below-limit payload reports `isApproachingLimit`. Quota state also exposes `resetDate`, `isLimitReached`, and an optional `LimitIncreaseSuggestion.show()` flow.

## Guided Generation Changes

- `@Generable(name:description:representNilExplicitlyInGeneratedContent:)` adds an explicit schema name.
- `GenerationSchema.name` exposes the schema name.
- `GeneratedContent.ParsingError` owns raw generated content, an underlying error, and a debug description.
- `Transcript.StructuredSegment.init(id:source:content:)` and `source` are deprecated in OS 27; use `init(id:schemaName:content:)` and `schemaName`.

## Deprecated OS 26 Generation Errors

`LanguageModelSession.GenerationError` is deprecated in OS 27. Use these replacements:

| Deprecated case | Replacement |
|---|---|
| `assetsUnavailable` | `SystemLanguageModel.Error.assetsUnavailable` |
| `concurrentRequests` | `LanguageModelSession.Error.concurrentRequests` |
| `decodingFailure` | `GeneratedContent.ParsingError` |
| `exceededContextWindowSize` | `LanguageModelError.contextSizeExceeded` |
| `guardrailViolation` | `LanguageModelError.guardrailViolation` |
| `rateLimited` | `LanguageModelError.rateLimited` |
| `refusal` | `LanguageModelError.refusal` |
| `unsupportedGuide` | `LanguageModelError.unsupportedGenerationGuide` |
| `unsupportedLanguageOrLocale` | `LanguageModelError.unsupportedLanguageOrLocale` |

## Documented Usage Changes

- Re-test and, when necessary, version prompts when the system model changes with an OS update. Apple's prompt-versioning guide uses newest-to-oldest availability checks and recommends retaining evaluation fixtures for earlier output.
- Trim or replace `session.transcript` after `contextSizeExceeded` and retry, or create a new session. A full transcript is not permanently unrecoverable on the current API.
- Tool failures surface as `LanguageModelSession.ToolCallError` with the tool and underlying error. Returning a short failure string is the alternative when the model should reason about the failed operation.
- Prefer stateless `historyTransform(_:)` when each profile needs a filtered view. Mutate shared `history` only for deliberate global compaction or summarization.
- Use the Foundation Models instrument to inspect latency, prompt/model output, tools, and token/cache usage; verify optimization with measurements.

## Primary Apple Pages

- https://developer.apple.com/documentation/updates/foundationmodels
- https://developer.apple.com/documentation/foundationmodels
- https://developer.apple.com/documentation/foundationmodels/languagemodelsession
- https://developer.apple.com/documentation/foundationmodels/languagemodelerror
- https://developer.apple.com/documentation/foundationmodels/transcript
- https://developer.apple.com/documentation/foundationmodels/composing-dynamic-sessions-with-instructions-and-profiles
- https://developer.apple.com/documentation/foundationmodels/analyzing-images-with-multimodal-prompting
- https://developer.apple.com/documentation/foundationmodels/adding-server-side-intelligence-with-private-cloud-compute
- https://developer.apple.com/documentation/foundationmodels/running-a-core-ai-model-in-a-foundation-models-session

