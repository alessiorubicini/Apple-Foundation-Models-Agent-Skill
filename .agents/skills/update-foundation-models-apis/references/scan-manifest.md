# Foundation Models documentation scan manifest

Use with apple-doc-mcp after selecting `doc://com.apple.documentation/documentation/FoundationModels`.

---

## Module root

- **Seed:** `documentation/FoundationModels`
- **Release notes:** `documentation/Updates/FoundationModels`

---

## High-priority symbol paths (always re-verify)

- `/documentation/foundationmodels/systemlanguagemodel`
- `/documentation/foundationmodels/languagemodelsession`
- `/documentation/foundationmodels/generable`
- `/documentation/foundationmodels/tool`
- `/documentation/foundationmodels/generationoptions`
- `/documentation/foundationmodels/contextoptions`
- `/documentation/foundationmodels/transcript`
- `/documentation/foundationmodels/languagemodelerror`
- `/documentation/foundationmodels/languagemodel`
- `/documentation/foundationmodels/languagemodelcapabilities`
- `/documentation/foundationmodels/languagemodelexecutor`
- `/documentation/foundationmodels/languagemodelexecutorgenerationrequest`
- `/documentation/foundationmodels/languagemodelexecutorgenerationchannel`
- `/documentation/foundationmodels/privatecloudcomputelanguagemodel`
- `/documentation/foundationmodels/dynamicinstructions`
- `/documentation/foundationmodels/languagemodelsession/dynamicprofile`
- `/documentation/foundationmodels/languagemodelsession/generationerror`
- `/documentation/foundationmodels/languagemodelsession/toolcallerror`

---

## Release notes & technotes

- `/documentation/Updates/FoundationModels`
- `/documentation/Technotes/tn3193-managing-the-on-device-foundation-model-s-context-window`

---

## Root categories to reconcile

- Essentials
- Sessions and prompts
- Session transcripts
- Prompt attachments
- Dynamic profiles
- Structured output
- Tools
- System language model
- Private Cloud Compute
- Custom language model provider
- Custom session properties
- Safety
- Performance and evaluation

---

## WWDC media (transcripts optional)

- `/videos/play/wwdc2025/286` — Meet the Foundation Models framework
- `/videos/play/wwdc2025/301` — (related; verify catalog)
- `/videos/play/wwdc2025/259` — Code-along Foundation Models

---

## Version bump protocol

When Apple ships a new OS/Xcode release:

1. Re-run full BFS crawl.
2. Diff `introducedAt` / `deprecated` flags inside JSON metadata.
3. Update the matching OS delta reference.
4. Update `SKILL.md` availability language only from retrieved Apple metadata.
5. Perform the required second category/closure pass before delivery.
