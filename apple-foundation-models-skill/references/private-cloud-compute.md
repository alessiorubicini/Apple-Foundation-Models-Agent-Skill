# Private Cloud Compute — OS 27

OS 27 APIs require iOS 27.0, macOS 27.0, visionOS 27.0, or watchOS 27.0 unless noted. Guard them with `@available` or `#available` when supporting older releases.

Sources:
- https://developer.apple.com/documentation/foundationmodels/privatecloudcomputelanguagemodel
- https://developer.apple.com/documentation/foundationmodels/privatecloudcomputelanguagemodel/quotausage-swift.struct
- https://developer.apple.com/documentation/foundationmodels/privatecloudcomputelanguagemodel/quotausage-swift.struct/limitincreasesuggestion-swift.property
- https://developer.apple.com/documentation/foundationmodels/privatecloudcomputelanguagemodel/quotausage-swift.struct/limitincreasesuggestion-swift.struct
- https://developer.apple.com/documentation/foundationmodels/privatecloudcomputelanguagemodel/error
- https://developer.apple.com/documentation/foundationmodels/languagemodel
- https://developer.apple.com/documentation/foundationmodels/languagemodelsession
- https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.developer.private-cloud-compute

## API Surface

- `PrivateCloudComputeLanguageModel` is a `LanguageModel` implementation backed by Private Cloud Compute.
- `availability` returns `.available` or `.unavailable(_:)`.
- `isAvailable` is a convenience Boolean.
- `quotaUsage` exposes current usage state, limit status, reset date, and optional limit-increase suggestion.
- `QuotaUsage.status` is `.belowLimit(_:)` or `.limitReached(_)`; the below-limit payload exposes `isApproachingLimit`.
- `PrivateCloudComputeLanguageModel.QuotaUsage.isLimitReached` is a Boolean indicating whether the usage limit has been reached.
- `PrivateCloudComputeLanguageModel.QuotaUsage.limitIncreaseSuggestion` is an optional `LimitIncreaseSuggestion` the user can act on to increase quota.
- `PrivateCloudComputeLanguageModel.QuotaUsage.LimitIncreaseSuggestion.show()` presents Apple's limit-increase flow to the user.
- `contextSize` is async throwing and returns the model's supported token context size.
- `supportedLanguages` and `supportsLocale(_:)` mirror language support checks for the PCC model.
- `PrivateCloudComputeLanguageModel.Error` includes `.networkFailure(_:)`, `.quotaLimitReached(_:)`, and `.serviceUnavailable(_:)`.
- Apps need the `com.apple.developer.private-cloud-compute` entitlement to use PCC.

## Quota Inspection

Inspect `model.quotaUsage` before starting expensive PCC requests. Treat quota inspection as a product-state check, not as request recovery after work has already been submitted.

```swift
import Foundation
import FoundationModels

@available(iOS 27.0, macOS 27.0, visionOS 27.0, watchOS 27.0, *)
struct PCCQuotaState {
    let isLimitReached: Bool
    let isApproachingLimit: Bool
    let resetDate: Date?
    let limitIncreaseSuggestion: PrivateCloudComputeLanguageModel.QuotaUsage.LimitIncreaseSuggestion?
}

@available(iOS 27.0, macOS 27.0, visionOS 27.0, watchOS 27.0, *)
func inspectPCCQuota(for model: PrivateCloudComputeLanguageModel) -> PCCQuotaState {
    let quota = model.quotaUsage
    let isApproachingLimit = if case .belowLimit(let state) = quota.status {
        state.isApproachingLimit
    } else {
        false
    }

    return PCCQuotaState(
        isLimitReached: quota.isLimitReached,
        isApproachingLimit: isApproachingLimit,
        resetDate: quota.resetDate,
        limitIncreaseSuggestion: quota.limitIncreaseSuggestion
    )
}
```

Present `limitIncreaseSuggestion.show()` only in direct response to a user action, such as tapping an "Increase Limit" button. Do not invoke it automatically from an actor, background task, retry loop, or error handler.

## Example

```swift
import Foundation
import FoundationModels

@available(iOS 27.0, macOS 27.0, visionOS 27.0, watchOS 27.0, *)
actor CloudSummarizer {
    enum Error: Swift.Error {
        case quotaLimitReached(resetDate: Date?)
        case serviceUnavailable
        case contextSizeExceeded
    }

    private let model: PrivateCloudComputeLanguageModel
    private let session: LanguageModelSession

    init?() {
        let model = PrivateCloudComputeLanguageModel()
        guard case .available = model.availability else { return nil }
        self.model = model
        self.session = LanguageModelSession(model: model) {
            "Summarize documents with citations to supplied text only."
        }
    }

    func summarize(_ text: String) async throws -> String {
        let quota = model.quotaUsage
        if quota.isLimitReached {
            throw Error.quotaLimitReached(resetDate: quota.resetDate)
        }

        _ = try await model.contextSize

        do {
            let response = try await session.respond(
                to: Prompt(text),
                contextOptions: ContextOptions(reasoningLevel: .moderate),
                metadata: ["feature": "cloud-summary"]
            )
            return response.content
        } catch PrivateCloudComputeLanguageModel.Error.serviceUnavailable {
            throw Error.serviceUnavailable
        } catch LanguageModelError.contextSizeExceeded {
            throw Error.contextSizeExceeded
        }
    }
}
```

## Availability Handling

```swift
import FoundationModels

@available(iOS 27.0, macOS 27.0, visionOS 27.0, watchOS 27.0, *)
func pccReadiness() -> String {
    let model = PrivateCloudComputeLanguageModel()

    switch model.availability {
    case .available:
        return "ready"
    case .unavailable(.deviceNotEligible):
        return "device-not-eligible"
    case .unavailable(.systemNotReady):
        return "system-not-ready"
    case .unavailable:
        return "unavailable"
    }
}
```

## Correctness Rules

- Gate on `PrivateCloudComputeLanguageModel().availability` before creating a PCC-backed `LanguageModelSession`.
- Check `quotaUsage.isLimitReached` before expensive requests and surface `limitIncreaseSuggestion.show()` only as a user-initiated UI action.
- Use `try await model.contextSize`; do not assume the on-device 4096-token context window for PCC.
- Keep prompt data minimal and user-controlled data separated from instructions even when using PCC.
- Catch PCC errors separately from `LanguageModelError` when distinguishing network/service/quota failures matters.
- Do not document server implementation details beyond the public FoundationModels PCC surface.
