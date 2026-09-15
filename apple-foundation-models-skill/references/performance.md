
# Performance & Memory Management

Source: `FoundationModels` framework, iOS 26.0+


## Measurement Boundary

Do not hardcode model size, memory footprint, or latency targets. Measure the actual device, OS, model variant, prompt, transcript, and tool path with the Foundation Models instrument. It reports request latency, prompt/model output, tool activity, token usage, and cache behavior.


## Latency & Prewarming

Prewarming loads the resources required by a session before a request. It reduces avoidable cold-start work but does not provide a fixed latency guarantee.

### Using `prewarm()` Correctly

**The Invariant**: Call `session.prewarm()` during idle time, such as in `.onAppear` or a `.task` modifier. Do **not** call it immediately before `respond()`.

```swift
import SwiftUI
import FoundationModels

struct MagicComposeView: View {
    @State private var session = LanguageModelSession()
    @State private var text = ""
    
    var body: some View {
        VStack {
            TextField("Draft your message...", text: $text)
            Button("Rewrite") {
                Task {
                    // DO NOT call prewarm() here. It provides zero benefit 
                    // if generation immediately follows.
                    await rewriteText() 
                }
            }
        }
        .task {
            // DO THIS: Prewarm during idle time when the view loads
            session.prewarm()
        }
    }
    
    private func rewriteText() async { /* ... */ }
}
```


## The 4 096 Token Budget

Every session operates under a strict, unyielding combined context window of **4 096 tokens** (input prompt + system instructions + tool schemas + transcript history + generated output). 

If you exceed this limit, the framework throws `LanguageModelSession.GenerationError.exceededContextWindowSize`.

### Token Optimization Strategies

1.  **Keep Instructions Concise**: Do not write overly verbose personas. The instructions are sent with every single prompt in the transcript.
2.  **Rely on `@Generable` for Structure**: Do not waste tokens explaining JSON structures or formatting rules in plain text. Put structural intent directly into your `@Generable` Swift types and use `@Guide`. The framework encodes these natively and efficiently.
3.  **Use `includeSchemaInPrompt: false`**: If you must explain the structure manually within the instructions closure, set `includeSchemaInPrompt: false` when calling `respond` to prevent the framework from duplicating the schema overhead.
4.  **Limit Tools**: Every `Tool` you provide adds its description and `Arguments` schema to the context window. Only inject tools that are strictly necessary for the current task.
5.  **Restart Sessions Proactively**: If building a long-running chat UI, monitor the conversation length and proactively summarize the transcript to start a fresh `LanguageModelSession` before hitting the overflow error.


## OS 27 Updates

OS 27 APIs require iOS 27.0, macOS 27.0, visionOS 27.0, or watchOS 27.0 unless noted. Guard them with `@available` or `#available` when supporting older releases.

Sources:
- https://developer.apple.com/documentation/foundationmodels/systemlanguagemodel
- https://developer.apple.com/documentation/foundationmodels/privatecloudcomputelanguagemodel
- https://developer.apple.com/documentation/foundationmodels/languagemodelsession
- Apple WWDC 2026 session: Build agentic app experiences with the Foundation Models framework

- Use `SystemLanguageModel.contextSize` and `try await PrivateCloudComputeLanguageModel.contextSize`; do not copy a context size into control flow.
- Use `SystemLanguageModel.tokenCount(for:)` to budget prompts, instructions, tools, schemas, and transcript entries before generation.
- `LanguageModelSession.usage` and response/stream `usage` expose input, cached input, output, reasoning token counts, and metadata.
- Private Cloud Compute may have a different context size from the on-device model.
- For custom providers, send usage events through `LanguageModelExecutorGenerationChannel` when underlying token counters are available.
- Transcript rewrites can invalidate KV cache. Appending preserves cache best; removing entries, changing tools, or changing instructions may increase first-token latency.
- Use the Foundation Models Instrument in Xcode and eval sets to measure transcript-engineering changes; do not assume a trim/summarize strategy improves accuracy or latency.

```swift
import FoundationModels

@available(iOS 27.0, macOS 27.0, visionOS 27.0, watchOS 27.0, *)
actor BudgetGate {
    private let model = SystemLanguageModel.default

    init?() {
        guard case .available = model.availability else { return nil }
    }

    func canFit(prompt: Prompt, reservedOutputTokens: Int) async throws -> Bool {
        let inputTokens = try await model.tokenCount(for: prompt)
        return inputTokens + reservedOutputTokens <= model.contextSize
    }
}
```
