# Kai Voice: product scope and design summary

**Build from [SPEC.md](SPEC.md), not from this overview.**

Status: reviewed design only. Nothing here enables recording or export. Target: one English speech model for v1, two capture modes, no inference server to operate.

## Product contract

- **Dictate:** hold a global hotkey, speak, release, insert into the same editable target. Preserve existing Handy behavior and options; don't paste if focus changed or the target is unknown or secure. Offer an explicit Copy action instead. No calls to Ollama, llama.cpp server, or an external cleanup model.
- **Interview:** one Start/Stop control, confirmation that participants agreed, and a persistent recording indicator. Record, transcribe and review locally. Preserve fillers, repeated words, restarts and uncertainty; never summarize or rewrite. Provide segment replay and mark uncertain/inaudible spans. No claim that automatic transcription is flawless. Export the reviewed transcript, not raw audio, to one private Notion page.
- English only for Kai Voice v1; Mandarin and Singlish are roadmap, not new defaults. A microphone-only first build is useful for in-room interviews. A headset masks the remote side: Zoom/Meet/Teams interviews are **not supported end to end** until system-audio capture is validated. No diarization or word-timing promises.

## Fork and runtime

Keep the existing MIT Handy fork. Work with the current hotkey and recorder, not a second app fork. Relevant code: `src-tauri/src/actions.rs`, `src-tauri/src/managers/transcription.rs`, `src-tauri/src/audio_toolkit/text.rs`, and `src-tauri/Cargo.toml` (existing `handy-recorder` and `transcribe-cpp` with a native Metal backend on Apple Silicon). Keep microphone ownership explicit: while an interview owns it, block the dictation hotkey with a clear cue. Preserve the existing dictation settings and language options outside the English v1 pilot. Review Meetily's recorder modules for ideas on separate mic/system tracks and device recovery; verify license per file/commit and preserve attribution if borrowing code. Do not fork Meetily or OpenWhispr wholesale.

Add a small Interview Session Manager and a raw ASR interface. Branch before vocabulary replacement, normalization, filler removal, translations and LLM cleanup; tests must prove those calls are unreachable. If a new engine is needed, use native Core ML through an app-owned Swift bridge (or app-managed local child with lifecycle bound to app and no open port). Verify model checksum and pin distribution revision; download from the app once, then work offline. Do not hide a manually managed server behind setup instructions.

## Recording, review, and models

Store numbered audio chunks locally with atomic finalize and a versioned journal, durable chunk/manifest flush, explicit Stop and interrupted-session recovery. Test device unplug, sleep, permission denial, disk-full, force quit, and restart. Report actual recovered audio loss; SIGKILL is not a power-loss test. For the remote-interview slice, prototype both sides on end-user hardware with consent, headphones, device changes, and echo/duplicate capture; consider ScreenCaptureKit or Core Audio taps only after platform checks. Do not merge the feature as ready for remote interviews if either voice is lost. Keep audio local, with visible retention/delete controls and no content in logs or crash reports.

Use **one English model in the first Kai Voice build**: [Cohere Transcribe 2.0 FP16 Core ML](https://huggingface.co/FluidInference/cohere-transcribe-2.0-coreml), for both hotkey dictation and interview transcripts. Build the native app integration, then test both workflows together on a 32 GB M5 Mac before deciding whether to change models. Use English and verbatim engine options for interviews; verify actual output, since bypassing cleanup alone cannot restore words the model omitted. Compare with hand-checked audio containing names, numbers, negatives, fillers, false starts, English accents, noise, interruptions, long pauses, and overlaps. Measure critical-word errors, gaps and duplicates at chunk boundaries, hotkey-to-text p50/p95, long-audio runtime, memory pressure and thermals. Test with network off. Keep the upstream Handy backends intact but do not bundle or auto-download a second model for Kai Voice. If Cohere misses the agreed thresholds, then benchmark Parakeet or Nano and decide whether to switch; no automatic fallback or second model. No FP8, custom quant, or Colab run for v1. Use consented or synthetic test audio, not private interviews on a cloud runtime.

## Notion: verification before real data

- Dedicated internal connection, private destination verified by the user, Keychain token, no reuse of another integration's token, no token/transcript in logs. Notion sync is optionally enabled; each export requires the exact reviewed revision, including any edits, and the pinned destination. Queue the exact approved immutable bytes and hash. If pending content is edited, stop that pending export and get fresh approval.
- Stable recording UUID maps to one page. Use one local writer and durable operations for create and chunk append. Deterministic section/chunk markers and a final verified revision marker allow read-back after interruptions. Mark complete only when every expected chunk, hash and destination matches. A timeout is **not** proof of failure: if a page or chunk could have been written and reconciliation is inconclusive, hold rather than auto-create/append again. Page already exported is editable in Notion; local deletion doesn't silently delete it there.
- Handle long transcripts, rate limits, offline state, revoked credentials, audience checks and interrupted updates. Test on synthetic transcripts in a private test destination, including accepted-but-response-lost create/append, edits while queued, partial exports and restore/retry. Only transcript content and minimal metadata cross the network; never audio or keyboard dictation.

## Go / hold

**GO:** small English-only, offline Cohere prototype on an isolated branch: integrate one engine, then test dictation, recoverable mic recording and full raw transcript review end to end. No rush or release deadline. Check focus/secure-input behavior, long segment stitching, no outbound transcript/audio, and recovery before rollout. 
**HOLD:** making it the daily dictation app, remote-interview support, live Notion sync, a second bundled model, and Colab spend until their respective tests pass. Separate flags and release artifacts, no default/main changes during the spike. Retain previous signed build where relevant; use versioned recovery/migration rather than assuming old builds understand new journals.
