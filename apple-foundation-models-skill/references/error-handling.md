# Error Handling — GenerationError and Recovery

Source: `FoundationModels` framework, iOS 26.0+


## Core Concept

Interacting with a language model involves availability, context, safety, tool, and provider failures. Put each `respond` call and each `ResponseStream` iteration in `do/catch`. Use `LanguageModelSession.GenerationError` only for OS 26 compatibility; OS 27 separates model, provider, session, parsing, and tool errors.




## Pre-Session: Availability Gate

Before even creating a `LanguageModelSession`, you must verify that the model is available. Failing to do so will result in runtime errors if the device is unsupported, Apple Intelligence is disabled, or the model is still downloading.

```swift
import FoundationModels
import SwiftUI

// 1. Always check availability first
switch SystemLanguageModel.default.availability {
case .available:
    // Safe to proceed
    break
case .unavailable(let reason):
    // Map .unavailable(reason) to ContentUnavailableView
    switch reason {
    case .appleIntelligenceNotEnabled:
        print("Prompt user to enable Apple Intelligence in Settings")
    case .deviceNotEligible:
        print("Device lacks required hardware (e.g., A17 Pro/M1+)")
    case .modelNotReady:
        print("Model is downloading or initializing")
    @unknown default:
        print("Unknown unavailability reason")
    }
}
```


## Catching `GenerationError`

When interacting with an active session, you must handle specific generation failures. The most critical of these is context overflow.

```swift
do {
    let response = try await session.respond(to: userInput)
    // Handle successful response
} catch LanguageModelSession.GenerationError.exceededContextWindowSize {
    // See Context Overflow Recovery below
} catch LanguageModelSession.GenerationError.unsupportedLanguageOrLocale {
    // See Language Support below
} catch {
    // Handle generic or tool-execution errors
    print("Generation failed: \(error.localizedDescription)")
}
```

### 1. Context Overflow (`.exceededContextWindowSize`)

**The Rule**: Apple's on-device model documentation specifies a combined 4,096-token context window. Read `SystemLanguageModel.contextSize` in control flow; PCC exposes an async throwing `contextSize`.

For OS 26 `.exceededContextWindowSize`, create a fresh session and seed only the context still needed. On OS 27, `.contextSizeExceeded` includes the measured `tokenCount` and `contextSize`; trim or replace the mutable transcript while the session is idle and retry, or create a new session.

```swift
// Strategy: Transparently start a new session (loses conversation history)
func handleOverflow() {
    // Re-initialize with the exact same developer instructions
    self.session = LanguageModelSession {
        "You are a helpful assistant. Reply concisely."
    }
    
    // Note: To preserve context across resets, you would need to manually 
    // summarize the old session.transcript and inject it into the new 
    // session's instructions. (Advanced pattern)
}
```

### 2. Language Support (`.unsupportedLanguageOrLocale`)

The framework supports a specific, growing set of languages (e.g., English plus 14 others as of iOS 26.0). If the user's prompt or the requested generation language is unsupported, this error is thrown.

**Prevention**: Always check `SystemLanguageModel.default.supportedLanguages` at runtime instead of hardcoding a list or waiting for the error to be thrown. 

```swift
let supported = SystemLanguageModel.default.supportedLanguages
guard supported.contains(Locale.current.language) else {
    // Show language-not-supported message
    return
}
```


## Tool Calling Errors

If your session is configured with `Tool` instances, the `Tool.call(arguments:)` method might throw an error (e.g., network failure when fetching weather).

**The Invariant**: `Tool.call(arguments:)` is `async throws`. You must propagate errors out of this function; never silence them with optional-try.

When a tool throws, the session throws `LanguageModelSession.ToolCallError`, which exposes the tool and `underlyingError`. Catch it at the session call site. Return a short failure value from the tool only when the model should receive and reason about that failure as ordinary tool output.

```swift
struct NetworkDataTool: Tool {
    // ...
    func call(arguments: Args) async throws -> String {
        // DO NOT do this:
        // BAD: Silencing errors here would hide tool failures from the model.
        
        // DO this:
        let data = try await fetch(arguments.query) // Propagates error up
        return data
    }
}
```


## OS 27 Updates

OS 27 APIs require iOS 27.0, macOS 27.0, visionOS 27.0, or watchOS 27.0 unless noted. Guard them with `@available` or `#available` when supporting older releases.

Sources:
- https://developer.apple.com/documentation/foundationmodels/languagemodelerror
- https://developer.apple.com/documentation/foundationmodels/transcripterrorhandlingpolicy
- https://developer.apple.com/documentation/foundationmodels/privatecloudcomputelanguagemodel/error

- `LanguageModelError` is the OS 27 model-error family.
- `LanguageModelSession.GenerationError` is deprecated in iOS 27; keep it only in iOS 26 compatibility examples.
- `LanguageModelSession.Error` owns `.concurrentRequests` and `.transcriptMutationWhileResponding`.
- `SystemLanguageModel.Error` owns `.assetsUnavailable`.
- `TranscriptErrorHandlingPolicy.revertTranscript` reverts transcript mutations from the most recent failed request.
- `TranscriptErrorHandlingPolicy.preserveTranscript` retains the current transcript, including any partial entry.
- PCC adds `PrivateCloudComputeLanguageModel.Error.networkFailure`, `.quotaLimitReached`, and `.serviceUnavailable`.
- `GeneratedContent.ParsingError` replaces the deprecated decoding failure and preserves the raw content.
- `LanguageModelError.refusal` carries a typed context with `explanation` and `explanationStream`; present that model-provided explanation instead of inventing a refusal reason.
- Every `LanguageModelError` context includes `metadata`; `contextSizeExceeded` also includes `tokenCount` and `contextSize`, and `rateLimited` may include `resetDate`.

```swift
import FoundationModels

@available(iOS 27.0, macOS 27.0, visionOS 27.0, watchOS 27.0, *)
func mapGenerationError(_ error: any Error) -> String {
    switch error {
    case LanguageModelError.contextSizeExceeded(let context):
        return "Context \(context.tokenCount) exceeds limit \(context.contextSize)."
    case LanguageModelError.rateLimited(let context):
        return "Rate limited until \(String(describing: context.resetDate))."
    case LanguageModelError.refusal:
        return "The model refused this request."
    case LanguageModelError.guardrailViolation:
        return "The request or response triggered safety guardrails."
    case LanguageModelError.unsupportedCapability:
        return "The selected model does not support the requested capability."
    case LanguageModelError.unsupportedGenerationGuide:
        return "The selected model does not support this generation guide."
    case LanguageModelError.unsupportedLanguageOrLocale:
        return "The selected model does not support this language or locale."
    case LanguageModelError.unsupportedTranscriptContent:
        return "The selected model cannot process part of this transcript."
    case LanguageModelError.timeout:
        return "The model request timed out."
    case LanguageModelSession.Error.concurrentRequests:
        return "Wait for the active request before starting another."
    case LanguageModelSession.Error.transcriptMutationWhileResponding:
        return "Mutate the transcript only while the session is idle."
    case SystemLanguageModel.Error.assetsUnavailable:
        return "The on-device model assets are unavailable."
    case PrivateCloudComputeLanguageModel.Error.quotaLimitReached(let context):
        return "Private Cloud Compute quota reached until \(String(describing: context.resetDate))."
    case PrivateCloudComputeLanguageModel.Error.networkFailure:
        return "Private Cloud Compute network failure."
    case PrivateCloudComputeLanguageModel.Error.serviceUnavailable:
        return "Private Cloud Compute service unavailable."
    default:
        return error.localizedDescription
    }
}
```
