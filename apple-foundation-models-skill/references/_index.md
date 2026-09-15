# References Index — Apple Foundation Models Skill

Load the smallest applicable set. For code that creates or calls a session, include the model/session reference plus error handling and concurrency. Load OS 27 references only when the deployment target supports them or the request asks for that API surface.

## Core Framework — OS 26+

| File | One-line description |
|---|---|
| `system-language-model.md` | `SystemLanguageModel`: availability states, `.default`, `.contentTagging`, device requirements |
| `session-lifecycle.md` | `LanguageModelSession` init, instructions, transcript, `isResponding`, synchronous `prewarm()` |
| `transcripts.md` | Transcript entries, history mutation, attachments, reasoning, metadata, persistence, evaluation bridge |
| `guided-generation.md` | `@Generable`, `@Guide`, nested types, enums, `DynamicGenerationSchema`, `includeSchemaInPrompt` |
| `tool-calling.md` | `Tool` protocol, tool calling mode, required-tool exit conditions, orchestration handoffs |
| `generation-options.md` | `GenerationOptions`, `SamplingMode` (`.greedy`, `.random`), `temperature`, `maximumResponseTokens` |
| `streaming.md` | `streamResponse`, `ResponseStream`, `PartiallyGenerated`, incremental SwiftUI updates |
| `error-handling.md` | `GenerationError` cases: `.exceededContextWindowSize`, `.unsupportedLanguageOrLocale`, recovery |
| `concurrency.md` | `@MainActor`, `actor`, `Task`, `.task` modifier, isolation invariants |
| `performance.md` | `prewarm(promptPrefix:)`, context sizing, token counts, usage, KV caching, Instruments |
| `prompting-techniques.md` | On-device prompt design: clarity, roles, few-shot examples, reasoning fields, code-side branching |

## OS 27+

| File | One-line description |
|---|---|
| `prompt-attachments.md` | Image attachments, labels, `ImageReference`, transcript resolution |
| `dynamic-profiles.md` | Dynamic profiles, lifecycle hooks, baton-pass, phone-a-friend |
| `session-properties.md` | `SessionPropertyKey`, `SessionPropertyValues`, `SessionPropertyEntry()` |
| `private-cloud-compute.md` | `PrivateCloudComputeLanguageModel`, entitlement, quota, PCC errors |
| `custom-language-model-provider.md` | `LanguageModel`, capabilities, executors, generation channel events |
| `os-27-api-changes.md` | Complete grouped OS 27 delta, migrations, renamed members, and changed guidance |

## Supporting

| File | One-line description |
|---|---|
| `glossary.md` | Canonical definitions: token, transcript, adapter, guided generation, guardrails, LoRA |
| `symbol-index.md` | Maintenance-only catalog of every Foundation Models documentation path; do not load for normal tasks |
