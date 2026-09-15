# Glossary — Foundation Models

Source: `FoundationModels` framework, iOS 26.0+

Canonical terminology used across this skill. Prefer these definitions when writing instructions or tools for agents.

| Term | Definition |
|------|------------|
| **Use case** | A `SystemLanguageModel.UseCase` such as `.general` or `.contentTagging` that selects behavior for a task class. |
| **Context window** | The maximum combined input and output tokens a model can process for the session request, including accumulated transcript state. |
| **Generable** | A macro-driven type whose structure constrains model output tokens for guided decoding. |
| **Guided generation** | Output shaped by `@Generable` / `@Guide` so the runtime enforces structure instead of parsing free-form text. |
| **Guardrails** | `SystemLanguageModel.Guardrails` safety configuration; current values include `.default` and `.permissiveContentTransformations`. |
| **LoRA** | Low-rank adaptation; optional fine-tuning/adapters shipped or applied outside this skill’s Swift API scope—see Apple docs for adapter availability. |
| **Session transcript** | Ordered history of user/model/tool messages the `LanguageModelSession` retains for stateful turns. |
| **Token** | Atomic unit of model context; prompts and completions consume tokens toward the session budget. |
| **Tool** | A `Tool` protocol implementation the model can invoke for real-time or local data, with `@Generable` arguments and `async throws` execution. |
| **Transcript** | See **Session transcript**. |

## OS 27 Terms

OS 27 APIs require iOS 27.0, macOS 27.0, visionOS 27.0, or watchOS 27.0 unless noted. Guard them with `@available` or `#available` when supporting older releases.

| Term | Definition |
|------|------------|
| **ContextOptions** | Options that affect prompt construction, including schema inclusion and reasoning level. |
| **Custom language model provider** | A `LanguageModel` plus `LanguageModelExecutor` implementation that lets a non-system model run through `LanguageModelSession`. |
| **Dynamic instructions** | Instructions and tools expressed as `DynamicInstructions`, reevaluated from session state. |
| **Dynamic profile** | A `LanguageModelSession.DynamicProfile` composition that can apply dynamic instructions, model settings, tool policy, history transforms, and lifecycle hooks. |
| **Image reference** | A generated `ImageReference` that points back to a labeled prompt image and resolves through the session transcript. |
| **PCC** | Private Cloud Compute; represented in FoundationModels by `PrivateCloudComputeLanguageModel`. |
| **Reasoning level** | `ContextOptions.ReasoningLevel`; OS 27 control for reasoning effort separate from response token sampling. |
| **Session property** | Typed session-scoped state stored in `SessionPropertyValues` and read through `LanguageModelSession.SessionProperty`. |
| **Tool calling mode** | `GenerationOptions.ToolCallingMode`; policy for allowed, required, or disallowed tool calls. |
