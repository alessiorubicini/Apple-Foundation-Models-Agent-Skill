# Transcripts — Inspection, Mutation, Persistence, and Feedback

Source: `FoundationModels` framework, OS 26+; OS 27 additions are marked below.

Sources:
- https://developer.apple.com/documentation/foundationmodels/transcript
- https://developer.apple.com/documentation/foundationmodels/inspecting-session-transcripts-and-reporting-model-feedback
- https://developer.apple.com/documentation/foundationmodels/optimizing-key-value-caching-in-language-model-sessions

## Mental Model

`Transcript` is the ordered, mutable, `Codable`, `Sendable` record of a session. Its entries are `instructions`, `prompt`, `response`, `toolCalls`, and `toolOutput`; OS 27 adds `reasoning`. Entry segments are text, structured content, or — in OS 27 — attachments.

Use the full `session.transcript` when instructions matter. Use OS 27 `Transcript.history` or `@SessionProperty(\.history)` for the conversational entries after the leading instructions entry.

## OS 27 Additions

- `Transcript.HistoryView`: mutable history-only view.
- `Transcript.Reasoning`: ordered segments plus optional opaque signature and metadata.
- `Transcript.Attachment.image`, `ImageAttachment`, and `AttachmentSegment`: transcript representation of image input.
- Metadata-aware prompt, response, reasoning, and tool-call initializers.
- `Transcript.Prompt.contextOptions` and schema-backed `ResponseFormat.Kind.schema`.
- `structuredTranscript`: typed `Evaluations.StructuredTranscript` projection for evaluation workflows.
- `Transcript.StructuredSegment.schemaName`; replace deprecated `source` and `init(id:source:content:)`.

## Context Recovery

On OS 27, mutate the transcript only while `session.isResponding == false`. After `LanguageModelError.contextSizeExceeded`, retain the entries needed for continuity and replace the transcript before retrying:

```swift
import FoundationModels

@available(iOS 27.0, macOS 27.0, visionOS 27.0, watchOS 27.0, *)
func compact(_ session: LanguageModelSession) {
    precondition(!session.isResponding)
    let transcript = session.transcript
    var kept = Array(transcript.suffix(8))
    if transcript.count > kept.count,
       let first = transcript.first,
       case .instructions = first {
        kept.insert(first, at: 0)
    }
    session.transcript = Transcript(entries: kept)
}
```

For a profile-local, nonmutating view, use `historyTransform(_:)`; it changes only the entries sent for that profile's request. Shared-history mutation affects every profile and can invalidate reusable key-value cache state.

## Error Policy

- `.revertTranscript`: restore the state immediately before the failed request.
- `.preserveTranscript`: retain the current state, which may include partially generated entries.

Set a policy explicitly when partial output or tool-call history matters. Never mutate the transcript concurrently with generation; OS 27 reports `LanguageModelSession.Error.transcriptMutationWhileResponding`.

## Persistence and Evaluation

Encode a transcript to reproduce model behavior across model versions or restore a session with `LanguageModelSession(model:tools:transcript:)`. Treat persisted transcripts as user data because they contain prompts, responses, tool inputs/outputs, and attachments.

Use `session.logFeedbackAttachment(sentiment:issues:desiredOutput:)` or its typed/text overloads to create the attachment Apple documents for model feedback. Use `transcript.structuredTranscript` only when integrating the `Evaluations` framework; it is not a replacement for the ordered runtime transcript.

## Inspection Pattern

Switch exhaustively over `Transcript.Entry`, including OS 27 reasoning, and use `@unknown default` only where the enum's resilience requires it. Prefer entry/segment metadata for tracing; do not parse debug descriptions as application data.
