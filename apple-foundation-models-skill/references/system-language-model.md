# SystemLanguageModel

Source: `FoundationModels` framework, iOS 26.0+  
WWDC25: [Meet the Foundation Models framework](https://developer.apple.com/videos/play/wwdc2025/286/)


## Access Points

```swift
import FoundationModels

// General-purpose text generation (default)
let model = SystemLanguageModel.default

// Specialized adapter: content tagging & entity extraction
let tagger = SystemLanguageModel(useCase: .contentTagging)
```

`SystemLanguageModel.default` powers all general text tasks (Q&A, summarization, content generation, game dialog). The `.contentTagging` adapter is fine-tuned for topic extraction, entity detection, and classification — its output is structurally different from the default model.


## Availability

Always check availability before creating a session. The model may be unavailable for hardware, settings, or readiness reasons.

```swift
switch SystemLanguageModel.default.availability {
case .available:
    // Proceed to create LanguageModelSession
case .unavailable(let reason):
    switch reason {
    case .appleIntelligenceNotEnabled:
        // Deep-link to Settings > Apple Intelligence
    case .deviceNotEligible:
        // Device does not support Apple Intelligence
    case .modelNotReady:
        // Model downloading or initializing — retry after delay
    @unknown default:
        // Future-proof: show generic unavailable UI
    }
}
```

**Rule**: Gate session creation and generation UI on `.available`; map unavailable reasons to an app state.


## Supported Languages

The model supports a growing set of languages. As of the 2025 update: English plus 14 additional languages (see Apple ML Research blog). Always check `SystemLanguageModel.default.supportedLanguages` at runtime — do not hardcode the list.

```swift
let supported = SystemLanguageModel.default.supportedLanguages
guard supported.contains(Locale.current.language) else {
    // Show language-not-supported message
    return
}
```


## Use Cases

| Use case | Best for |
|---|---|
| `.default` | Free-form generation, Q&A, summarization, creative content, dialog |
| `.contentTagging` | Topic tagging, entity extraction, classification, semantic labeling |

Do not use `.contentTagging` for free-form generation — it produces structured, terse outputs optimized for extraction, not prose.


## What the Model Is NOT For

Apple explicitly warns against these use cases:
- Code generation (use Xcode intelligence or server models)
- Complex mathematical reasoning
- Authoritative world-knowledge retrieval (model is not a web search)
- Real-time data (use `Tool` calling to inject live data)


## OS 27 Updates

OS 27 APIs require iOS 27.0, macOS 27.0, visionOS 27.0, or watchOS 27.0 unless noted. Guard them with `@available` or `#available` when supporting older releases.

Sources:
- https://developer.apple.com/documentation/foundationmodels/systemlanguagemodel
- https://developer.apple.com/documentation/foundationmodels/languagemodel
- https://developer.apple.com/documentation/foundationmodels/languagemodelcapabilities

- Configure specialized behavior with `SystemLanguageModel(useCase:guardrails:)`.
- `SystemLanguageModel.Guardrails` exposes `.default` and `.permissiveContentTransformations`.
- `contextSize` is public; use it instead of hardcoding `4096`.
- `tokenCount(for:)` is available for prompts, instructions, tools, schemas, and transcript entries on iOS 26.4+.
- In iOS 27, `SystemLanguageModel` conforms to `LanguageModel` and gains that protocol's `capabilities` and executor integration.
- `SystemLanguageModel.Error.assetsUnavailable(_:)` replaces the deprecated `LanguageModelSession.GenerationError.assetsUnavailable`.
- `variant` reports the active `SystemLanguageModel.Variant`. Current documented variants are `.core3` and `.coreAdvanced3`; use `displayName` only for user-facing presentation.
- The system model changes with OS updates. Re-run prompt evaluations and version prompts by OS availability when output changes materially.

```swift
import FoundationModels

@available(iOS 27.0, macOS 27.0, visionOS 27.0, watchOS 27.0, *)
actor TokenBudgetChecker {
    private let model = SystemLanguageModel.default

    init?() {
        guard case .available = model.availability else { return nil }
    }

    func accepts(_ prompt: Prompt) async throws -> Bool {
        let tokens = try await model.tokenCount(for: prompt)
        return tokens < model.contextSize
    }
}
```
