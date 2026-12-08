# Kai Voice v1: Implementation Spec for the Kai-0501/Handy fork

**Status:** design document only. Nothing here has been built, compiled or tested, and no numbers are measured. Every latency, memory or WER figure below is a **gate** (a target that must be met), not a result.

**Labels used throughout**

| Label | Meaning |
|---|---|
| **[EXISTING `path:line`]** | A symbol from the source excerpts you provided. Only the signature is known; the body is not. |
| **[PROPOSED]** | A new file, type, command or API defined by this spec. |
| **[MODIFY `path:line`]** | A proposed edit at an existing anchor. |
| **[SPIKE-Sn]** | An integration assumption that must be confirmed by a time-boxed spike before the dependent slice lands. See Appendix A. |

**Fixed v1 scope (not up for debate in this doc)**
- English only.
- One model: Cohere Transcribe 2.0, FP16, Core ML. It serves both dictation and interview.
- No custom quantization, no Ollama, no HTTP daemon.
- Native Swift runner for inference.
- Local dictation with same-target insertion safety.
- One-click verbatim interview with an optional headset remote-participant track. The remote track requires explicit consent and a native availability gate.
- Notion sync is transcript-only, happens only after user approval, and never sends audio.
- Mandarin and Singlish are deferred.

---

## 1. Tree and exact insertion points

### 1.1 Existing anchors this spec relies on

| Anchor | What we rely on (from signature or comment only) |
|---|---|
| `src-tauri/src/actions.rs:109-110` | Trait method declarations `start` / `stop(&self, app, binding_id, shortcut_str)`. The trait name is not in the excerpt. |
| `src-tauri/src/actions.rs:445`, `:622` | `start` / `stop` of the dictation action impl. The struct name is not in the excerpt (**SPIKE-S7**). |
| `src-tauri/src/actions.rs:122` | `strip_invisible_chars` |
| `src-tauri/src/actions.rs:150` | `is_blank_transcription` |
| `src-tauri/src/actions.rs:154` | `complete_unless_cancelled` (cancellation pattern) |
| `src-tauri/src/actions.rs:174` | `should_use_streaming_overlay(style, is_streaming)` |
| `src-tauri/src/actions.rs:178` | `post_process_transcription(settings, transcription)` (LLM post-processing) |
| `src-tauri/src/actions.rs:53` | `emit_transcription_complete` |
| `src-tauri/Cargo.toml:57,64` | Microphone capture is owned by `handy-recorder = "0.1"` |
| `src-tauri/src/managers/audio.rs:746`, `:771` | `apply_mute` / `remove_mute` (system output mute during dictation) |
| `src-tauri/src/managers/audio.rs:579` | `resolve_microphone_device` |
| `src-tauri/src/managers/audio.rs:897` | `stop_microphone_stream` |
| `src-tauri/src/managers/audio.rs:1013` | `try_start_recording` |
| `src-tauri/src/managers/audio.rs:1182` | `cancel_generation` |
| `src-tauri/src/managers/audio.rs:1191` | `was_cancelled_since` |
| `src-tauri/src/managers/audio.rs:1195` | `stop_recording(binding_id, cancel_generation) -> Option<Vec<f32>>` |
| `src-tauri/src/managers/audio.rs:327` | `create_detector` (public VAD constructor; signature details not in excerpt) |
| `src-tauri/src/managers/transcription.rs:244` | Comment: the transcribe-cpp engine "owns the worker process". This is the precedent for out-of-process inference. |
| `src-tauri/src/managers/transcription.rs:430` | `try_start_loading -> Option<LoadingGuard>` (RAII-guard precedent) |
| `src-tauri/src/managers/transcription.rs:458` | `request_unload` |
| `src-tauri/src/managers/transcription.rs:687` | `initiate_model_load` |
| `src-tauri/src/managers/transcription.rs:912` | `cancel_transcription` |
| `src-tauri/src/lib.rs:192` | `initialize_core_logic(app_handle)` |
| `src-tauri/src/lib.rs:437` | `run_headless_transcription` (a second process that may touch app data) |
| `src-tauri/src/lib.rs:810` | `specta_builder.invoke_handler()`. Commands are registered through tauri-specta. |
| `src-tauri/src/lib.rs:1136` | `.invoke_handler(invoke_handler)` |
| `src-tauri/src/commands/mod.rs:15` | `cancel_operation(app)` |
| `src-tauri/src/commands/mod.rs:42` | `get_app_settings -> AppSettings` |
| `src-tauri/src/commands/mod.rs:126` | `open_singlish_vocabulary_file`. Untouched by v1. |
| `src-tauri/src/commands/mod.rs:153` | `initialize_enigo`. The existing paste/input path uses enigo; its paste routine is not in the excerpt (**SPIKE-S6**). |
| `src-tauri/Cargo.toml:154-156` | A macOS x86_64 build exists (Metal off). Kai Voice is gated off there. |
| `src-tauri/tauri.conf.json:26` | `"bundle": {` |

### 1.2 Proposed tree

```
kai-voice-runner/                              [PROPOSED] SwiftPM package, swift-tools-version 5.10
  Package.swift                                  products: executable "kai-voice-runner"; platforms: .macOS(.v14)
  Sources/KaiVoiceRunner/
    main.swift                                   role dispatch: `infer` | `capture` | `bench` | `selftest`
    IO/StdioGuard.swift                          dup stdout to private fd, then dup2(2,1) so stray print() cannot corrupt framing
    IO/Frame.swift                               framing codec (§2.3)
    IO/Messages.swift                            Codable message enums (§2.4)
    Infer/CohereCoreMLEngine.swift               pinned FluidAudio adapter               [SPIKE-S1, S2]
    Infer/CancelToken.swift
    Capture/MeetingAudioCapture.swift              ScreenCaptureKit selected-target audio; scoped process tap only after spike [SPIKE-S4]
    Capture/AggregateDevice.swift                aggregate of mic sub-device + tap, drift compensation [SPIKE-S4]
    Capture/Timeline.swift                       16 kHz sample-index timeline, gap fill (§3.4)
    Capture/Resampler.swift                      AVAudioConverter to 16 kHz mono f32
    Capture/OutputRouteProbe.swift               headset heuristic (§3.2)
  Tests/KaiVoiceRunnerTests/
    FrameTests.swift  MessagesTests.swift  TimelineTests.swift  CancelTests.swift  StdioGuardTests.swift

src-tauri/src/kai_voice/                       [PROPOSED]
  mod.rs                    KaiVoice root state, init(app), shutdown()
  protocol.rs               framing + message enums (mirror of Messages.swift)
  runner.rs                 RunnerSupervisor: spawn, handshake, request map, cancel, restart
  model_store.rs            manifest, download, verify, atomic install, resolution
  model_manifest.json       pinned manifest compiled in with include_str!   [SPIKE-S1 fills values]
  arbiter.rs                CaptureArbiter + RAII guards
  dictation.rs              Kai dictation path (called from actions.rs)
  focus.rs                  FocusTarget snapshot / compare (macOS AX + NSWorkspace)
  interview/
    mod.rs  session.rs(state machine)  capture_client.rs  chunk_writer.rs
    windower.rs  stitch.rs  recovery.rs
  db/
    mod.rs                  connection, pragmas, migrations
    migrations/0001_init.sql
  notion/
    mod.rs  token.rs(Keychain)  client.rs  render.rs  plan.rs  reconcile.rs  worker.rs  writer_lock.rs
  commands.rs               #[tauri::command] #[specta::specta] fns (§4)
  events.rs                 event DTOs (§4)
src-tauri/binaries/kai-voice-runner-aarch64-apple-darwin   [PROPOSED] build artifact, gitignored
src-tauri/binaries/kai-voice-runner-x86_64-apple-darwin    [PROPOSED] stub that exits 69 (§2.6)
src-tauri/tests/kai_runner_ipc.rs                           [PROPOSED] integration tests, #[ignore] unless KAI_RUNNER_BIN set
scripts/kai-voice/build-runner.sh                           [PROPOSED]
scripts/kai-voice/verify-bundle.sh                          [PROPOSED]
scripts/kai-voice/parity_reference.py                       [PROPOSED] dev-only reference transcription, never shipped
src/<frontend>/kai-voice/…                                  [PROPOSED] frontend layout not in excerpt [SPIKE-S7]
docs/kai-voice/SPEC.md                                      this document
```

### 1.3 Edits at existing anchors

| # | Where | Edit |
|---|---|---|
| E1 | [MODIFY `lib.rs:192`] `initialize_core_logic` | After existing managers are created: `kai_voice::init(app_handle)`. This opens the DB, runs migrations, runs interview crash recovery (§3.6), starts the Notion worker (§5.6), and does **not** spawn the runner (lazy). Gate: `cfg!(all(target_os="macos", target_arch="aarch64"))` and setting `kai_voice_enabled`. |
| E2 | [MODIFY `lib.rs:810`] specta builder | Add the `kai_voice::commands::*` set to the builder's command list. Event registration depends on whether the builder uses `collect_events` (**SPIKE-S7**). |
| E3 | [MODIFY `actions.rs:445`] dictation `start` | (a) Before anything else, call `CaptureArbiter::try_acquire_dictation()`. If an interview owns capture, emit `kai-voice:dictation-state {Blocked{InterviewActive}}` and return. This applies to **all engines**, because `apply_mute` (`audio.rs:746`) would silence the interview's system-audio tap. (b) If `kai_dictation_engine == CoreMlCohere`: take the `FocusTarget` snapshot (§4.3). If it is secure, release the arbiter and return Blocked. Send `Warm` to the runner and skip `initiate_model_load` (`transcription.rs:687`). The exact location of the transcribe-cpp load trigger inside `start` is **SPIKE-S7**. |
| E4 | [MODIFY `actions.rs:622`] dictation `stop` | After samples are obtained via `stop_recording` (`audio.rs:1195`), branch: Kai engine → `kai_voice::dictation::finish(app, samples, cancel_generation, focus_snapshot)`. Otherwise the existing path is unchanged. Release the arbiter guard on all exits (RAII drop). |
| E5 | [MODIFY `commands/mod.rs:15`] `cancel_operation` | Also call `kai_voice::cancel_active_dictation()`. This sends `Cancel{req_id}` (§2.5). Interviews are **not** cancelled by this global cancel; they have their own stop/discard. |
| E6 | Settings struct `AppSettings` (file not in excerpt) | Add `kai_voice_enabled: bool` (default false), `kai_dictation_engine: KaiDictationEngine {Existing, CoreMlCohere}`, `kai_runner_keep_warm_secs: u32` (default 300), `kai_audio_retention: AudioRetention {DeleteOnReady, Keep7Days, KeepUntilDeleted}` (default KeepUntilDeleted). **SPIKE-S7** locates the struct and its migration/defaults pattern. |
| E7 | [MODIFY `tauri.conf.json:26`] `bundle` | Add `"externalBin": ["binaries/kai-voice-runner"]`. Add usage strings via the macOS Info.plist mechanism the repo already uses (not in excerpt; **SPIKE-S8**): `NSAudioCaptureUsageDescription`. `NSMicrophoneUsageDescription` presumably exists already. |
| E8 | `Cargo.toml` | Proposed new deps, each subject to "already present?" check: `rusqlite` (bundled), `keyring` (apple-native), `reqwest` (rustls), `sha2`, `uuid` (v7), `objc2-app-kit` + `accessibility-sys` or equivalent for AX (**SPIKE-S6**). |

---

## 2. Runner boundary: app-owned IPC (decision)

### 2.1 Decision

The app spawns `kai-voice-runner` as a child process with **anonymous stdio pipes**. This is chosen over a C ABI static library for these reasons:
- **Crash isolation.** A Core ML or ANE fault, or an audio HAL fault, cannot take down the Tauri process or lose interview state.
- **Precedent.** It matches the existing out-of-process worker pattern (`transcription.rs:244`).
- **No Swift runtime in the Rust link.** This avoids linker and rpath work in the Cargo build.
- **Small attack surface.** Pipes have no filesystem or network endpoint, so no third process can connect.

There are two **separate runner processes** from the same binary:
- `infer`: one per app. It serves dictation and interview, never concurrently.
- `capture`: only during an interview. It is separate so that an inference crash or restart never interrupts audio capture.

**Contingency, not implemented:** if **SPIKE-S3** shows TCC does not attribute mic or system-audio permission from the child helper to the app, the capture role moves to a C ABI static library. That would be a separate design change. Inference stays out-of-process.

### 2.2 Spawn

```
argv:  <Contents/MacOS>/kai-voice-runner --role infer|capture --protocol 1 --log-level info
env:   env_clear(); then PATH=/usr/bin:/bin, TMPDIR=<app cache>/kai-runner-tmp, KAI_PARENT_PID=<pid>
cwd:   <app data>/kai-voice (no user-writable code paths)
stdio: stdin=piped, stdout=piped, stderr=piped (line-forwarded to `log` target "kai_runner")
```
- The path is resolved as `std::env::current_exe()?.parent()/kai-voice-runner`. There is no `tauri-plugin-shell`, so the webview has zero ability to spawn it.
- `tokio::process::Command::kill_on_drop(true)`.
- **Release builds only** [PROPOSED, **SPIKE-S8**]: before spawn, check that the runner's designated requirement matches the app's Team ID (`SecStaticCodeCreateWithPath` + `SecStaticCodeCheckValidity`). On failure, refuse with `RunnerSignatureInvalid`.
- **Orphan prevention** in the runner:
  - EOF on stdin causes immediate exit 0.
  - A 1 Hz check of `getppid() != KAI_PARENT_PID` causes exit 0.

### 2.3 Framing

Little-endian. One reader thread and one serialized writer on each side.

```
offset size  field
0      4     len     u32  bytes following this field; 4 ≤ len ≤ 8_388_608 (8 MiB)
4      2     proto   u16  = 1
6      1     kind    u8   0x01 JSON control | 0x02 INFER_PCM | 0x03 CAPTURE_PCM
7      1     flags   u8   reserved, must be 0
8      len-4 payload
```

**INFER_PCM payload (Rust → infer):**
```
0  8  req_id       u64
8  4  sample_rate  u32  must be 16000
12 4  n_samples    u32  n_samples*4 == payload_len-16 ; n_samples ≤ 16000*W_MAX_S
16 …  f32le mono samples in [-1,1]; NaN/Inf → runner replies Error{BadAudio}
```

**CAPTURE_PCM payload (capture → Rust):**
```
0  1  track         u8   0=mic 1=remote
1  1  pflags        u8   bit0 DISCONTINUITY_BEFORE, bit1 SILENCE_FILL (synthetic zeros), others 0
2  2  reserved      u16  0
4  8  seq           u64  per-track, starts 0, +1 per frame
12 8  start_sample  u64  index on the 16 kHz session timeline (§3.4)
20 8  host_time_ns  u64  mach_absolute_time of first device frame, converted via mach_timebase_info
28 4  n_samples     u32
32 …  f32le
```

**Fatal framing errors** cause both sides to close the pipes. The runner exits 65; Rust kills the child and marks it `ProtocolError`. The triggers are:
- `len` out of bounds
- `proto != 1`
- unknown `kind`
- `flags != 0`
- JSON that fails to decode
- PCM size mismatch

There is no resynchronization; the process is restarted instead.

**JSON:** UTF-8, an object with `"type"` as the tag plus `"v": 1`. Unknown `type` is fatal (v1 has no forward compatibility). Runner and app are built from the same commit. `Hello.runner_build` is compared with the app's build SHA: a mismatch is logged as a warning, and a protocol mismatch is fatal.

### 2.4 Messages (v1)

```rust
// src-tauri/src/kai_voice/protocol.rs  [PROPOSED]
#[derive(Serialize, Deserialize)] #[serde(tag = "type", rename_all = "snake_case")]
pub enum ToRunner {
    HelloAck { v: u16, role: Role },
    // infer role
    LoadModel { v: u16, req_id: u64, compiled_dir: String, package_sha256: String,
                compute_units: ComputeUnits /* cpu_and_ne | all | cpu_only */ },
    Warm { v: u16 },                                 // load if not loaded; no reply other than ModelLoaded/Error
    Transcribe { v: u16, req_id: u64, purpose: Purpose /* dictation | interview */,
                 language: Lang /* "en" only */, max_new_tokens: u32 },
                                                     // MUST be followed by exactly one INFER_PCM with same req_id
    Cancel { v: u16, req_id: u64 },
    Unload { v: u16 },
    // capture role
    StartCapture { v: u16, session_id: String, mic_device_name: Option<String>,
                   target: Option<MeetingTarget>, frame_ms: u32 /* 100 */ },
    StopCapture { v: u16 },
    // both
    Ping { v: u16, nonce: u64 },
    Shutdown { v: u16 },
}

#[serde(tag = "type", rename_all = "snake_case")]
pub enum FromRunner {
    Hello { v: u16, role: Role, protocol: u16, runner_build: String, os_version: String,
            arch: String, caps: Caps /* coreml, ane_present, process_tap_api */ },
    ModelLoaded { v: u16, req_id: Option<u64>, load_ms: u64, compiled_cache_hit: bool,
                  compute_units: ComputeUnits },
    Result { v: u16, req_id: u64, status: JobStatus /* ok | cancelled */,
             text: String, words: Option<Vec<WordTs>> /* only if model emits timestamps [SPIKE-S1] */,
             audio_ms: u64, encode_ms: u64, decode_ms: u64, tokens: u32 },
    CaptureStarted { v: u16, mic: TrackFormat, remote: Option<TrackFormat>,
                     host_time_t0_ns: u64, device_rate_hz: f64 },
    DeviceChanged { v: u16, track: Track, reason: String },
    CaptureStopped { v: u16, final_sample: u64 },
    Error { v: u16, req_id: Option<u64>, code: ErrCode, message: String, fatal: bool },
    Pong { v: u16, nonce: u64 },
}
// ErrCode: bad_request, bad_audio, model_missing, model_hash_mismatch, model_load_failed,
//          inference_failed, permission_denied_mic, permission_denied_system_audio,
//          tap_unavailable, aggregate_failed, device_lost, internal
```
`Messages.swift` mirrors these as `enum ToRunner: Codable` and `enum FromRunner: Codable`. A test generates golden JSON from Rust and decodes it in Swift (§6, slice 1).

### 2.5 Timing, cancellation, exit

| Item | Value |
|---|---|
| `Hello` must arrive after spawn | ≤ 5 s, else kill and `RunnerStartTimeout` |
| `LoadModel` timeout | 180 s on first load (Core ML compile), 30 s with a cached `.mlmodelc` (**SPIKE-S2** may revise; any revision recorded here) |
| Job watchdog | `max(10 s, 3 × audio_ms)` without `Result` → SIGKILL and restart; job → `Failed(Timeout)` |
| Cancel | Runner sets `CancelToken`; the decoder loop checks it between supported decode boundaries; if FluidAudio does not expose cancellation, the Rust supervisor ignores the stale result and applies the hard timeout. Reply `Result{status: cancelled}`. Target ack ≤ encoder latency + one step. Hard limit 2 s → SIGKILL and respawn (cold load cost accepted). |
| Cancel before `INFER_PCM` arrives | Runner drops the PCM when it arrives and replies `cancelled`. |
| Liveness | `Ping` every 5 s while idle-but-loaded; no `Pong` within 3 s → kill. Inference runs on its own thread, so ping and cancel are serviced during decode. |
| Shutdown | `Shutdown`, close stdin, wait 1 s, SIGTERM, wait 1 s, SIGKILL. |
| Keep-warm | `Unload` after `kai_runner_keep_warm_secs` idle; process exit after a further 60 s idle. |
| Restart policy (infer) | backoff 1 s / 2 s / 4 s; > 3 crashes in 10 min → `KaiVoiceStatus.runner = Disabled(CrashLoop)` until next app launch or manual retry |
| Restart policy (capture) | one automatic restart within 2 s, with a gap recorded (§3.4); a second failure → session `Paused{reason}` |

Exit codes (sysexits):

| Code | Meaning |
|---|---|
| 0 | normal, or parent gone |
| 64 | usage |
| 65 | protocol/framing |
| 69 | unsupported platform (x86_64 stub, OS too old) |
| 70 | internal |
| 75 | model load failed (temporary) |
| 77 | permission denied |
| 78 | configuration |

A signal death is logged with the signal number. Rust maps each code to `RunnerExit` in `KaiVoiceStatus`.

### 2.6 Build and bundle commands

```sh
# scripts/kai-voice/build-runner.sh  [PROPOSED]
set -euo pipefail
swift build --package-path kai-voice-runner -c release --arch arm64 --product kai-voice-runner
install -m 0755 kai-voice-runner/.build/arm64-apple-macosx/release/kai-voice-runner \
  src-tauri/binaries/kai-voice-runner-aarch64-apple-darwin
# x86_64 builds of the app still need a file for externalBin; ship a stub that prints Hello{caps.coreml=false} and exits 69
swift build --package-path kai-voice-runner -c release --arch x86_64 --product kai-voice-runner -Xswiftc -DKAI_STUB
install -m 0755 kai-voice-runner/.build/x86_64-apple-macosx/release/kai-voice-runner \
  src-tauri/binaries/kai-voice-runner-x86_64-apple-darwin
```
Hook: run it from Tauri `build.beforeBuildCommand` (existing value not in excerpt; chain it) or invoke it explicitly in CI before `tauri build`.

### 2.7 Signing and deployment checks

- **Entitlements** for the runner (hardened runtime): `com.apple.security.device.audio-input`. No JIT, no `disable-library-validation`. Whether Tauri's bundler signs `externalBin` with the app identity and the app's entitlements file is **SPIKE-S8**. If it does not, `verify-bundle.sh` fails and a post-bundle `codesign` step is added before notarization.

```sh
# scripts/kai-voice/verify-bundle.sh <path/to/App.app>   [PROPOSED] — every line must exit 0
APP="$1"; R="$APP/Contents/MacOS/kai-voice-runner"
test -x "$R"
lipo -archs "$R" | grep -qx arm64
codesign --verify --strict --verbose=2 "$R"
codesign --verify --deep --strict --verbose=2 "$APP"
codesign -d --entitlements - --xml "$R" | plutil -extract com.apple.security.device.audio-input raw - | grep -qx true
codesign -dv "$R" 2>&1 | grep -q 'flags=0x10000(runtime)'
[ "$(codesign -dv "$R" 2>&1 | grep TeamIdentifier)" = "$(codesign -dv "$APP" 2>&1 | grep TeamIdentifier)" ]
/usr/libexec/PlistBuddy -c 'Print :NSAudioCaptureUsageDescription' "$APP/Contents/Info.plist"
/usr/libexec/PlistBuddy -c 'Print :NSMicrophoneUsageDescription'  "$APP/Contents/Info.plist"
spctl -a -vv -t exec "$APP"
xcrun stapler validate "$APP"
"$R" selftest --protocol-only      # prints Hello JSON, exits 0; no model needed
```

### 2.8 Model resolution and verified installation

The only backend is FluidAudio's Cohere 2.0 using SwiftPM (see pinned commits in Reviewer Gates). The Swift adapter creates `CoherePipeline` using the pinned release's `.transcribe2` path and passes English + `.verbatim` to the interview decode API. Do not independently implement log-mel, tokenizer, or KV decode in the first slice. Confirm exact public initializer, local-directory loader, and cancellation boundaries in M0. If the public API cannot cancel a prediction, the Rust parent discards stale results and owns restart/timeout; do not claim per-token cancellation inside FluidAudio.

Build a source manifest containing model revision, relative paths, byte lengths and SHA-256 per file. Fetch only the pinned compiled encoder/decoder and required assets from that snapshot, into `models/.staging/<uuid>`. Use resume only if the server provides the same strong validator and range responses; hash the completed files from byte zero. Validate every file against the manifest, reject symlinks/path escapes, then fsync and atomically rename the directory to `models/packages/<manifest_sha>` and update the active pointer using atomic rename. At launch verify manifest and installed assets before use (M0 to set hashing/startup budget). Keep the last verified directory until the new one loads successfully. Model loading is offline and never performed by the webview. Hugging Face download can be initiated only from an explicit install action after showing size. No Colab and no second model. 35 seconds is the published upper model window; cap interview windows below it while testing dense-speech truncation.

## 3. Capture

### 3.1 Ownership

```rust
// arbiter.rs [PROPOSED]
pub enum CaptureOwner { None, Dictation { binding_id: String, since_ms: u64 }, Interview { session_id: Uuid } }
pub struct CaptureArbiter(Mutex<CaptureOwner>);
impl CaptureArbiter {
  pub fn try_acquire_dictation(&self, binding_id:&str) -> Result<DictationGuard, Busy>;
  pub fn try_acquire_interview(&self, id: Uuid, audio:&AudioManager) -> Result<InterviewGuard, Busy>;
}  // guards release on Drop (same RAII style as LoadingGuard, transcription.rs:430)
```

| Mode | Mic owner | System audio | Rules |
|---|---|---|---|
| Dictation (any engine) | `handy-recorder` via `AudioManager` (`audio.rs:1013` / `:1195`) | not captured | Rejected while an interview is active |
| Interview | `capture` runner, via native microphone capture / selected-target audio | `capture` runner | Rejected while dictation is active. Kai Voice never calls `apply_mute`. Suspend/release the idle Handy microphone stream and mute state before taking interview ownership; restore its prior configuration at exit. Confirm both transitions in the spike. |

### 3.2 Permissions, scope and availability

The arm64 build can expose microphone-only mode after its TCC permission is granted. Do not create a tap during automatic startup checks. For the optional headset mode, the user must explicitly choose the meeting app/window and attest all participants agreed. The capture runner uses a selected-target allowlist, never a global tap. Check scoped ScreenCaptureKit audio first (Apple's sample is linked below); if a process tap is used instead, pin and revalidate selected process identity and reject broadening on PID/route change. Capture no screen/video frames to storage. If isolation or helper TCC attribution fails on the signed build, disable remote mode and show why; no global audio fallback. A permission screen is not proof that either channel has valid samples. Show in-app and tray recording indicators before the first audio callback; on missing indicator or revoked permission, stop the relevant capture.

### 3.3 Interview state machine

```
Idle ─check─▶ Preflight ─ok─▶ AwaitingConsent ─start(consent)─▶ Starting
Starting ─CaptureStarted─▶ Recording        Starting ─Error/5s timeout─▶ Failed(reason) ─▶ Idle
Recording ─DeviceChanged(remote)─▶ Degraded{remote_lost} ─rebuild ok─▶ Recording
Recording/Degraded ─capture crash─▶ Restarting ─ok(≤2s)─▶ Recording (gap row) | ─fail─▶ Paused{reason}
Paused ─resume─▶ Starting      Paused ─stop─▶ Stopping
Recording/Degraded ─stop─▶ Stopping ─CaptureStopped + chunks flushed─▶ Finalizing ─all windows done─▶ Ready
any ─discard(confirm)─▶ Discarded (audio + segments deleted, row kept with state='discarded')
app crash during Recording/Stopping/Finalizing ─next launch─▶ Interrupted ─recover─▶ Finalizing ─▶ Ready
```
The `sessions.state` column persists `recording | stopping | finalizing | ready | interrupted | paused | discarded | failed`. Transient states (`Preflight`, `Starting`, `Restarting`, `Degraded`) live in memory only.

### 3.4 Timeline, buffers and crash recovery

Use a monotonic host clock shared by capture roles, anchored once per interview. Map each timestamp to a 16 kHz integer sample offset: round((host_ns - session_host_t0_ns) * 16000 / 1e9). Compute in wide integers. Per track, resample through a persistent converter, preserving channel identity. Reference timestamps before reset; handle route/device rate changes as explicit gap events. Data already delivered is never shifted backwards. Small overlaps are cropped by sample position; measurable gaps are journaled, never silently represented as valid audio. After a child restart compute offsets relative to the original session t0; do not add elapsed session time to last sample again. Drift over 100 ms in an hour is a proposed fail threshold to validate with shared markers at start and end, not a guarantee.

Audio callbacks enqueue bounded per-track data only; no disk/network calls on the callback. Emit frames up to 100 ms; overflow creates a gap and raises degraded state. The writer seals five-second chunks: write same-directory `.partial` with frame count, track ID, start sample and hash; fsync; rename; sync directory; only then commit the SQLite row. Recovery validates existing rows and may adopt only contiguous complete matching chunks; quarantine partial/orphan/malformed files. Show interrupted status and let the user choose recovery vs discard. Keep original audio locally for review by default until explicit delete (configurable retention is opt-in). No use of a transcription result as proof that raw audio was safely saved.

### 3.5 Transcription windows

Keep the two tracks independent and merge their segment lists by timestamp; display track labels rather than pretending to identify individual speakers. Start with pause-aligned windows around 20 s, hard-limit at or below 30 s, with 2 s context overlap at forced cuts and none across a gap. Store immutable raw result and audio spans from every window. Use token agreement to propose a boundary only when unique and high confidence; leave ambiguous repetitions intact and flag for replay rather than silently dropping words. Do not fabricate word timings. Store explicit state for truncated or failed decode and retain the original audio for retry. Use one bounded inference queue; recording must continue independently if the inference helper dies.

## 4. Tauri command and event contract

Register typed commands via the existing Specta builder, return discriminated errors, and avoid passing filesystem paths, auth secrets, or uninterpreted HTML in the webview API.

| Command | Typed payload → result |
|---|---|
| `kai_status` | {} → {platform, model, capture, queuedSync} |
| `kai_model_install` | {manifestId, acceptedBytes} → {installId} |
| `kai_interview_start` | {mode: mic/meeting, selectedTargetId?, consentVersion, partiesInformed} → {sessionId, startedAtMs} |
| `kai_interview_stop` | {sessionId} → {state: finalizing} |
| `kai_interview_get` | {sessionId} → {session, segments, gaps, revision} |
| `kai_interview_edit` | {sessionId, segmentId, expectedRevision, newText} → {revision}; mismatch is a conflict, raw ASR stays immutable |
| `kai_interview_recover` | {sessionId, action: finalize/discard} → {state} |
| `kai_sync_preview` | {sessionId, revision} → {previewHash, privateDestinationName, title, renderedText} |
| `kai_sync_approve` | {sessionId, revision, previewHash} → {jobId}; stale hashes do not enqueue |
| `kai_sync_withdraw` | {jobId} → {state, alreadyWritten} |

Emit app-scoped `kai:model-progress`, `kai:interview-state`, `kai:transcript-changed`, `kai:sync-state` with IDs and state only. Webview re-queries authorized data. Commands check feature state, validate the session/revision, and serialize transitions. Token entry must use a native/private credential path; no tokens in events or API requests from the webview.

### 4.3 Same-target and secure-focus behavior

```rust
// focus.rs [PROPOSED] — in-process, uses the app's existing Accessibility trust (enigo path)  [SPIKE-S6]
pub struct FocusTarget { pid: i32, bundle_id: Option<String>, element: Option<AxElementRef /*CFRetain'd*/>,
                         role: Option<String>, subrole: Option<String>, secure: bool, taken_at_ms: u64 }
pub enum InsertDecision { Insert, Hold(HoldReason) }
pub enum HoldReason { TargetChanged, SecureField, SecureInputActive, NoAccessibility, OwnWindow, TargetGone }
```

- **Snapshot at press:**
  - `NSWorkspace.frontmostApplication` supplies pid and bundle ID.
  - `AXUIElementCreateApplication(pid)` → `kAXFocusedUIElementAttribute` supplies the element, its role and its subrole.
  - `secure = subrole == "AXSecureTextField" || IsSecureEventInputEnabled()`.
- **Block at press** if `secure` is true (`Blocked{SecureField}`, nothing is recorded) or if the frontmost app is this app (`OwnWindow`).
- **Re-check immediately before insertion.** Insert only if all of these hold:
  - same pid
  - focused element `CFEqual` to the snapshot element
  - not secure now
  - `IsSecureEventInputEnabled()` false
  - process alive

  Otherwise → `Hold(reason)`.
- **If AX is unavailable**, or the snapshot element was `None` (some apps return no focused element) → `Hold(NoAccessibility)`. There is no pid-only fallback in v1.
- **On `Hold`:**
  - Text stays in memory and is shown in the overlay with "Insert here" and "Copy".
  - "Insert here" re-snapshots and rechecks secure state and own-window, but not same-target.
  - "Copy" writes to the clipboard only on that explicit click.
  - Held text is discarded after 120 s or on the next dictation. It is never auto-copied and never persisted beyond what `emit_transcription_complete` already does.
- **Clipboard-based paste:** if the existing paste routine uses the clipboard (**SPIKE-S6**), the Kai path requires it to restore prior clipboard contents. If it cannot, Kai uses enigo text typing instead.

---

## 5. SQLite and Notion

### 5.1 Database location and DDL

The database is separate from any existing app DB: `<app_data>/kai-voice/kai_voice.sqlite3`, mode 0600. The headless CLI (`lib.rs:437`) never opens it.

```sql
-- db/migrations/0001_init.sql  [PROPOSED]
PRAGMA journal_mode = WAL;  PRAGMA synchronous = FULL;  PRAGMA fullfsync = ON;  PRAGMA foreign_keys = ON;

CREATE TABLE schema_migrations (version INTEGER PRIMARY KEY, applied_at_ms INTEGER NOT NULL);

CREATE TABLE model_verifications (
  package_sha256 TEXT PRIMARY KEY, verified_at_ms INTEGER NOT NULL,
  files_fingerprint TEXT NOT NULL            -- sha256 over (path,size,mtime) list
);

CREATE TABLE sessions (
  id TEXT PRIMARY KEY,                       -- UUIDv7
  title TEXT NOT NULL CHECK (length(title) BETWEEN 1 AND 200),
  state TEXT NOT NULL CHECK (state IN ('recording','stopping','paused','finalizing','ready',
                                       'interrupted','discarded','failed')),
  language TEXT NOT NULL DEFAULT 'en' CHECK (language = 'en'),
  include_remote INTEGER NOT NULL CHECK (include_remote IN (0,1)),
  model_package_sha256 TEXT NOT NULL,
  runner_build TEXT NOT NULL,
  created_at_ms INTEGER NOT NULL, started_at_ms INTEGER, ended_at_ms INTEGER,
  host_time_t0_ns INTEGER, clock_warning INTEGER NOT NULL DEFAULT 0,
  audio_deleted_at_ms INTEGER,
  first_viewed_at_ms INTEGER
);

CREATE TABLE consents (
  id INTEGER PRIMARY KEY,
  session_id TEXT NOT NULL REFERENCES sessions(id) ON DELETE CASCADE,
  kind TEXT NOT NULL CHECK (kind IN ('recording','remote_track','notion_sync')),
  text_version TEXT NOT NULL, text_sha256 TEXT NOT NULL,
  scope_sha256 TEXT,                         -- for notion_sync: approved preview_sha256
  granted_at_ms INTEGER NOT NULL, withdrawn_at_ms INTEGER
);

CREATE TABLE tracks (
  session_id TEXT NOT NULL REFERENCES sessions(id) ON DELETE CASCADE,
  track TEXT NOT NULL CHECK (track IN ('mic','remote')),
  device_name TEXT, device_rate_hz REAL, resampler_latency_samples INTEGER,
  PRIMARY KEY (session_id, track)
);

CREATE TABLE audio_chunks (
  session_id TEXT NOT NULL, track TEXT NOT NULL,
  seq INTEGER NOT NULL CHECK (seq >= 0),
  start_sample INTEGER NOT NULL, n_samples INTEGER NOT NULL CHECK (n_samples > 0),
  sha256 TEXT NOT NULL, rel_path TEXT NOT NULL,
  PRIMARY KEY (session_id, track, seq),
  FOREIGN KEY (session_id, track) REFERENCES tracks(session_id, track) ON DELETE CASCADE
);

CREATE TABLE gaps (
  session_id TEXT NOT NULL, track TEXT NOT NULL,
  start_sample INTEGER NOT NULL, n_samples INTEGER NOT NULL,
  reason TEXT NOT NULL CHECK (reason IN ('discontinuity','capture_restart','device_lost','paused')),
  PRIMARY KEY (session_id, track, start_sample)
);

CREATE TABLE windows (
  session_id TEXT NOT NULL, track TEXT NOT NULL, idx INTEGER NOT NULL,
  start_sample INTEGER NOT NULL, end_sample INTEGER NOT NULL CHECK (end_sample > start_sample),
  cut_kind TEXT NOT NULL CHECK (cut_kind IN ('silence','hard','gap','final')),
  state TEXT NOT NULL CHECK (state IN ('pending','running','done','skipped','failed')),
  attempts INTEGER NOT NULL DEFAULT 0, last_error TEXT,
  PRIMARY KEY (session_id, track, idx)
);

CREATE TABLE segments (
  id INTEGER PRIMARY KEY,
  session_id TEXT NOT NULL REFERENCES sessions(id) ON DELETE CASCADE,
  track TEXT NOT NULL, window_idx INTEGER NOT NULL,
  start_sample INTEGER NOT NULL, end_sample INTEGER NOT NULL,
  model_text TEXT NOT NULL,                  -- immutable verbatim output
  text TEXT NOT NULL,                        -- current (== model_text unless edited)
  revision INTEGER NOT NULL DEFAULT 1, edited INTEGER NOT NULL DEFAULT 0,
  stitch_uncertain INTEGER NOT NULL DEFAULT 0,
  segment_key TEXT NOT NULL,                 -- 'seg:'||session_id||':'||track||':'||start_sample
  model_package_sha256 TEXT NOT NULL,
  UNIQUE (session_id, track, window_idx), UNIQUE (segment_key)
);
CREATE INDEX segments_order ON segments(session_id, start_sample, track);

-- Notion ---------------------------------------------------------------------------
CREATE TABLE notion_connection (
  id INTEGER PRIMARY KEY CHECK (id = 1),
  bot_id TEXT NOT NULL, workspace_name TEXT,
  data_source_id TEXT NOT NULL,
  token_state TEXT NOT NULL CHECK (token_state IN ('valid','revoked','missing')),
  connected_at_ms INTEGER NOT NULL
);   -- token itself lives ONLY in Keychain

CREATE TABLE sync_jobs (
  id TEXT PRIMARY KEY,
  session_id TEXT NOT NULL REFERENCES sessions(id),
  approved_preview_sha256 TEXT NOT NULL,
  destination_id TEXT NOT NULL,
  approved_payload BLOB NOT NULL,
  page_id TEXT,                              -- learned from create or reconcile
  state TEXT NOT NULL CHECK (state IN ('queued','running','rate_limited','needs_reapproval',
         'conflict','blocked','done','failed','withdrawn')),
  blocked_reason TEXT, conflict_json TEXT,
  created_at_ms INTEGER NOT NULL, updated_at_ms INTEGER NOT NULL
);
CREATE UNIQUE INDEX one_active_job_per_session ON sync_jobs(session_id)
  WHERE state IN ('queued','running','rate_limited');

CREATE TABLE sync_blocks (                    -- mapping local segment/marker → Notion block
  job_id TEXT NOT NULL REFERENCES sync_jobs(id),
  block_key TEXT NOT NULL,                   -- 'marker' | 'heading' | segment_key
  ordinal INTEGER NOT NULL,
  notion_block_id TEXT,                      -- NULL until confirmed
  synced_sha256 TEXT,                        -- sha of rendered plain text we last wrote/confirmed
  remote_state TEXT NOT NULL DEFAULT 'unknown'
     CHECK (remote_state IN ('unknown','present','edited','deleted')),
  PRIMARY KEY (job_id, block_key)
);

CREATE TABLE sync_ops (                       -- write-ahead log of remote writes
  id INTEGER PRIMARY KEY,
  job_id TEXT NOT NULL REFERENCES sync_jobs(id),
  kind TEXT NOT NULL CHECK (kind IN ('create_page','append_children','commit_marker')),
  block_keys_json TEXT NOT NULL,             -- ordered keys covered by this op
  request_sha256 TEXT NOT NULL,
  state TEXT NOT NULL CHECK (state IN ('planned','in_flight','ambiguous','done','rejected','failed')),
  http_status INTEGER, notion_request_id TEXT,
  started_at_ms INTEGER, finished_at_ms INTEGER
);

CREATE TABLE notion_page_binding (
  session_id TEXT PRIMARY KEY REFERENCES sessions(id), page_id TEXT NOT NULL UNIQUE,
  destination_id TEXT NOT NULL
);
```

### 5.2 Notion target and immutable approval

Use one user-selected private **Notion data source**, shared only with the dedicated internal integration, with properties Title and immutable Recording ID (exact UUID text match). Record both data-source ID and workspace/connection identity, check again before each outbound write, and confirm the destination audience explicitly; API success does not tell you all collaborators. Pin Notion-Version against an integration test. Store the token in the macOS Keychain, never SQLite or logs. No audio, audio names, local device metadata, or dictation leaves the device.

Review the exact title, ordered transcript bytes and destination before approve. Serialize a stable versioned payload, immutable thereafter, and hash it together with the destination/identity. Store it durably with the approval, not merely a hash of mutable rows. A text edit or revoked approval invalidates unsent operations. Initial release is one export per recording. Edits after successful export are local-only; no automatically updating, archiving, restoring or deleting remote blocks. Only one unfinished operation per job; do not start another job if its previous create is ambiguous, including across reinstall/reconnect where the UUID is recoverable.

### 5.3 Journal and reconciliation

Serialize on one process-held OS advisory lock for the app-data directory (not a stealable timed lease). Use SQLite for durable write intent. Disable generic retries on mutation calls. Before a create/append, persist request hash, operation kind/ordinal range, state `in_flight`, and commit; after crash convert `in_flight` to `ambiguous`. A 2xx earns a read-back check, not an assumption; confirmed throttle may honor Retry-After with bounded attempts, but timeout/transport error/interrupt/ambiguous 5xx must never auto-resend. Revocation stops new requests; any canceled in-flight write remains ambiguous.

1. **Create:** look up exact UUID via paginated data-source query. Exactly one row with the correct destination and marker can be adopted; zero after a lost response is inconclusive and requires review, not another POST. Multiple rows: conflict and no further writes. The first create is allowed only while the durable journal proves no create was previously sent for this UUID.
2. **Append:** split into Notion-supported payload sizes, including at most 100 children and 2,000 characters per rich-text object; use conservative byte limits and preserve UTF-8 exactly. Use a distinct key carrying recording UUID, revision and ordinal for every rendered piece, plus its content hash. Before continuing, page through all blocks and verify ordered keys plus reconstructed bytes. If the full attempted batch matches once, acknowledge it. If only part appears, order changed, a marker is missing, or visible bytes disagree, hold for review; do not re-append a guessed suffix.
3. **Finish:** after full ordered read-back, append a completion marker through the same journal and reconcile it. Only report exported when destination, full content hash, expected ordinal set and completion marker all verify. Do not overwrite foreign or user-edited blocks. Document how to recover a held job without weakening these invariants.

Tests: lost create with hidden/late page never resends; one exact row adopts and two hold; lost append with hidden/partial/edited/reordered batch never resends; two competing local processes produce at most one writer; record launch after process kill resumes reconciliation; revocation, multibyte content and full round trip verify.

## 6. Commit-sized slices with tests and gates

Hardware for every gate: Apple silicon, 32 GB, macOS ≥ the process-tap minimum. The exact chip and OS build are recorded in `docs/kai-voice/results/<slice>.md`. A gate fails if any listed condition fails. Spikes S1–S10 must be closed before the slice that depends on them merges.

### Slice 1: Protocol and runner skeleton (fake engine)
- **Scope:** `protocol.rs`, `runner.rs`, the Swift `IO/*`, `main.swift` roles, and a `FakeEngine` that echoes `"n=<samples>"` with configurable delay. No model.
- **Tests:**
  - Rust:
    - `kai_voice::protocol::tests::{frame_roundtrip_json, frame_roundtrip_infer_pcm, frame_roundtrip_capture_pcm, rejects_oversize_len, rejects_unknown_kind, rejects_nonzero_flags, rejects_pcm_len_mismatch}`
    - `kai_voice::protocol::tests::golden_json_matches_fixtures` (writes `tests/fixtures/kai_protocol_v1/*.json`)
  - Swift:
    - `FrameTests.testRoundTrip`, `FrameTests.testRejectsOversize`, `MessagesTests.testDecodesRustGoldens`
    - `StdioGuardTests.testPrintGoesToStderr`
    - `CancelTests.testCancelBetweenSteps`
  - Integration (`src-tauri/tests/kai_runner_ipc.rs`, needs `KAI_RUNNER_BIN`):
    - `hello_within_5s`, `protocol_mismatch_exits_65`
    - `cancel_ack_under_200ms_fake_engine`, `hung_job_is_killed_by_watchdog`
    - `stdin_eof_exits_0`, `parent_death_exits_0`, `crash_loop_disables_after_3`
- **Commands:**
  ```
  swift test --package-path kai-voice-runner
  scripts/kai-voice/build-runner.sh
  KAI_RUNNER_BIN=$PWD/src-tauri/binaries/kai-voice-runner-aarch64-apple-darwin \
    cargo test --manifest-path src-tauri/Cargo.toml --test kai_runner_ipc -- --include-ignored
  cargo test --manifest-path src-tauri/Cargo.toml kai_voice::protocol
  ```
- **Gate:** all pass; `cancel_ack_under_200ms_fake_engine` passes 50/50 runs; zero leaked runner processes after the suite (`pgrep -f kai-voice-runner` empty).

### Slice 2: Model store and Core ML inference (closes S1, S2)
- **Scope:** `model_store.rs`, the manifest, `CohereCoreMLEngine`, the FluidAudio adapter, and the `bench`/`selftest` subcommands. No UI beyond the status command.
- **Tests:**
  - `kai_voice::model_store::tests::{rejects_zip_slip, rejects_symlink_entry, rejects_unlisted_file, hash_mismatch_aborts_and_keeps_previous, crash_between_rename_and_pointer_recovers, current_json_outside_root_rejected, free_space_precheck}`
  - Swift `EngineTests.testRejectsNonCanonicalModelDir`
- **Benchmark and parity:**
  ```
  kai-voice-runner bench --model-dir <compiled> --wav-list eval/en50.txt --json out/bench.json
  python3 -I scripts/kai-voice/parity_reference.py --wav-list eval/en50.txt --out out/ref.json   # dev box only
  ```
  `eval/en50.txt` lists 50 English clips from an openly licensed set (license recorded).
- **Gate:**
  - WER(Core ML) − WER(reference implementation) ≤ 0.5 absolute on en50
  - warm RTF ≤ 0.15
  - first load (compile) ≤ 180 s; cached load ≤ 30 s
  - runner peak `phys_footprint` ≤ 8 GiB (budget; any revision justified in the results file)
  - `memory_pressure` never reports "critical" during the run

### Slice 3: Kai dictation with same-target safety (closes S5, S6, S7)
- **Scope:** `arbiter.rs`, `focus.rs`, `dictation.rs`, edits E3–E6, settings UI toggle.
- **Tests:**
  - `kai_voice::focus::tests::{same_pid_same_element_inserts, different_pid_holds, different_element_holds, secure_subrole_blocks_at_press, secure_input_active_holds_at_insert, no_ax_holds, own_window_blocks}`. These use a `FocusProbe` trait with a fake.
  - `kai_voice::arbiter::tests::{dictation_rejected_during_interview, interview_rejected_during_dictation, guard_drop_releases}`
  - `kai_voice::dictation::tests::{cancel_generation_drops_result, blank_not_inserted, long_dictation_windows_and_stitches, post_processing_never_called}`
  - `kai_voice::stitch::tests::*` (shared with slice 5)
- **Manual matrix** (results file, each row pass/fail):
  - TextEdit; Safari textarea
  - Terminal with Secure Keyboard Entry on → Blocked
  - Safari password field → Blocked
  - switch app mid-dictation → Held
  - close target window → Held(TargetGone)
  - app's own settings window → Blocked
- **Commands:** `cargo test --manifest-path src-tauri/Cargo.toml kai_voice::` plus the manual run.
- **Gate:** all tests pass; 0 insertions into secure or changed targets across 20 attempts per matrix row; warm 10 s stop-to-insert ≤ 1.5 s (median of 20).

### Slice 4: Interview capture, persistence and recovery (closes S3, S4, S10)
- **Scope:** Swift `Capture/*`, `capture_client.rs`, `chunk_writer.rs`, `session.rs`, `recovery.rs`, DB migration 0001 (interview tables), availability and consent commands.
- **Tests:**
  - Swift `TimelineTests.{testContiguousCounter, testGapInsertsSilenceFill, testOverlapDropsSamples, testTwoTracksSameDomain}`
  - Rust:
    - `kai_voice::interview::chunk_writer::tests::{rename_then_row_invariant, tmp_files_deleted_on_recovery, orphan_contiguous_files_adopted, noncontiguous_orphan_not_adopted}`
    - `kai_voice::interview::session::tests::{start_requires_consent_v1, remote_requires_ack_and_gate, illegal_transitions_rejected}`
    - `kai_voice::db::tests::migrations_apply_on_empty_and_are_idempotent`
- **Manual and fault tests** (results file):
  - `kill -9` the app at 10 random points during a 10-min recording → recovered audio ≥ recorded − 5.1 s per track
  - `kill -9` the capture runner → session continues with one gap row ≤ 3 s
  - unplug headset → `Degraded{remote_lost}`, mic continues
  - deny system-audio permission → remote unavailable, mic-only works
- **Gate:**
  - 60-min recording: mic/remote drift alarm not triggered
  - chunk file count × 5 s within 1 chunk of wall duration
  - app CPU (excluding the infer runner) ≤ 10 % of one core average
  - all fault tests pass

### Slice 5: Windowing, live transcription and transcript UI
- **Scope:** `windower.rs`, `stitch.rs`, infer queue integration, segment events, transcript view and edit command.
- **Tests:**
  - `kai_voice::interview::windower::tests::{cuts_at_silence_midpoint, hard_cut_at_wmax_with_overlap, gap_forces_cut, all_silence_window_skipped, final_flush_below_wmin}`
  - `kai_voice::stitch::tests::{dedupes_k_ge_3, no_match_flags_uncertain, timestamp_midpoint_rule}`
  - `kai_voice::interview::session::tests::{segments_idempotent_on_rerun, edit_requires_expected_revision, model_text_immutable}`
  - Integration `interview_end_to_end_with_wav_fixture` feeds a two-track WAV through a fake capture runner.
- **Gate:**
  - on a scripted 30-min two-person headset session, WER per track within 1.0 absolute of the slice-2 en50 baseline (tracks scored separately against a hand transcript)
  - live lag p95 ≤ `W_MAX_S` + 5 s
  - finalization after stop ≤ 60 s
  - ≤ 1 % of hard-cut boundaries show duplicated or dropped words in manual review

### Slice 6: Notion sync (closes S9)
- **Scope:** migration additions (Notion tables), `notion/*`, sync commands and preview/approval UI.
- **Tests:** use all the lost-response, concurrency, review and revocation cases in §5.3 against an in-process mock. No real transcripts in integration testing.
- **Manual gate:** sync a 30-minute synthetic transcript to a private test data source, inject torn writes and remote edits, then revoke. Zero duplicates or silent overwrites; any inconclusive write holds for review.

### Slice 7: Bundling, signing, rollout flag
- **Scope:** E7, `verify-bundle.sh`, CI job, runner signature check at spawn (**S8**), feature flag UI, docs.
- **Tests:**
  - `kai_voice::runner::tests::refuses_unsigned_runner_in_release` (cfg-gated with a fixture)
  - CI runs `scripts/kai-voice/verify-bundle.sh` on the notarized artifact
- **Gate:**
  - every line of `verify-bundle.sh` exits 0
  - a fresh macOS user account installs the notarized build, receives the mic and system-audio prompts **attributed to the app** (screenshot in the results file), installs the model, and completes one dictation and one 5-min interview + Notion sync
  - an x86_64 build launches with Kai Voice hidden

---

## 7. Non-goals and rollout

**Non-goals (v1):**
- **Languages:** Mandarin, Singlish or code-switching. `open_singlish_vocabulary_file` (`commands/mod.rs:126`) is not wired into Kai.
- **Models and serving:** any second model, quantization, palettization, Ollama, local HTTP servers or a remote ASR API.
- **Post-processing:** LLM post-processing in Kai mode, and live streaming preview for Kai dictation.
- **Audio scope:**
  - speaker diarization inside the remote track; per-app tap selection (only an explicitly selected meeting target is eligible)
  - echo cancellation, or speaker-mode (no-headset) interviews with a remote track
  - automatic meeting detection or auto-start
- **Platforms:** Windows, Linux, Intel Mac; Kai in the headless CLI (`lib.rs:437`).
- **Notion:**
  - OAuth public integration, plain-page destinations, two-way sync (pulling Notion edits into local)
  - block moves or positional inserts, and automatic deletion of anything in Notion
  - uploading audio anywhere
- **Telemetry:** no telemetry or crash upload of any kind.

**Rollout:**
1. **Internal (slices 1–5).** `kai_voice_enabled` is hidden behind a debug-build or settings-file flag. The model is installed manually.
2. **Fork pre-release (after slice 6).** An "Experimental: Kai Voice" toggle is off by default. The model downloads only on opt-in, with a size shown beforehand. Release notes list the gates and the measured numbers from the results files.
3. **Default-visible (after slice 7).** Still opt-in per feature: the dictation engine selector, the interview button and the Notion connect flow are separate opt-ins.
4. **Kill switch.** Turning the toggle off shuts down runners and hides UI, leaving data intact. A "Remove Kai Voice data" action deletes `<app_data>/kai-voice/` after confirmation and deletes the Keychain item.
5. **Exit criteria for any stage:** zero known unsafe-insert or duplicate-Notion-write bugs open; crash-loop disable rate < 1 % of runner launches in dogfood logs, reviewed manually.

---

## Appendix A: Spike register (each ≤ 2 days, written result required)

| ID | Question | Blocks |
|---|---|---|
| S1 | Cohere Transcribe 2.0 FP16 Core ML artifact source and license for redistribution. I/O signature (encoder/decoder split, KV cache, max window). Are features in-graph or computed in Swift? Tokenizer format. English forcing. Timestamp availability. Does it emit disfluencies verbatim? | 2, 5 |
| S2 | Compute units (`cpuAndNeuralEngine` vs `all`) for latency and memory; compile time and cache behavior across OS updates; encoder call duration (sets the cancel bound). | 2 |
| S3 | TCC attribution of mic and system-audio access when the helper is a child of the signed app; usage string lookup from the parent Info.plist. Fallback: C ABI capture library. | 4 |
| S4 | Meeting-target capture and separate mic: minimum OS, selected-app isolation, stream identification, host clock alignment, Bluetooth HFP and device changes. | 4 |
| S5 | `stop_recording` output rate and channels; VAD API behind `create_detector`; how the mic device is stored in settings (name vs UID). | 3, 4, 5 |
| S6 | Existing paste routine (clipboard vs typing, restore behavior); AX crate already present or needed. | 3 |
| S7 | Struct names behind `actions.rs:445/622`; location of the transcribe-cpp load trigger; `AppSettings` file and migration pattern; tauri-specta event registration; side effects of `emit_transcription_complete`; frontend layout and package manager. | 3 |
| S8 | Does Tauri's bundler sign `externalBin` with app identity and entitlements; Info.plist extension mechanism in this repo; release-time signature check API. | 7 |
| S9 | Current Notion-Version header; append limits; positional insert support; 429 semantics guarantee "not applied"; `in_trash` vs `archived` field names. | 6 |
| S10 | Is there any preflight for system-audio TCC status on the signed build; no recording preflight until consent? | 4 |

## Appendix B: `KaiError.code` values

```
platform_unsupported, feature_disabled, model_not_installed, model_corrupt, model_install_in_progress,
insufficient_disk, runner_unavailable, runner_crash_loop, runner_signature_invalid,
capture_busy, consent_required, consent_version_unknown, remote_unavailable,
permission_denied_mic, permission_denied_system_audio, session_not_found, illegal_state,
revision_conflict, title_mismatch, notion_not_connected, notion_auth_revoked, notion_access_revoked,
notion_page_gone, sync_needs_reapproval, sync_conflict, preview_stale, invalid_argument
```

---

## Reviewer gates before implementation

1. **Validate the exact model first.** [FluidAudio PR #1234](https://github.com/FluidInference/FluidAudio/pull/1234) merged full `.transcribe2` support and exposes `transcriptMode: .verbatim` in Swift. Use Swift merge commit `5ce731476a5e815c42635ea79e58bf37642fcb5c` and Hub FP16 revision `04c840970e5e87a8060baddc36eb0162292df168` reported in that PR. Resolve expected per-file byte lengths and hashes before writing the app's manifest. A mismatched release or model is an M0 blocker, not a silent model swap. Native word alignment remains separate ([#1237](https://github.com/FluidInference/FluidAudio/issues/1237)). The [Core ML model card](https://huggingface.co/FluidInference/cohere-transcribe-2.0-coreml) reports 35-second input windows; design a test just below, at, and beyond the actual limit. Don't infer word timestamps from segment time.
2. **Slots and state are not the same as test evidence.** Cold/warm startup, latency, drift and accuracy targets below are release criteria, not measured results. Before code approval, M0 must demonstrate two back-to-back inputs with state reset and offline model load, plus a negative test for incompatible model versions. Check the complete package after signing, not just `swift run`.
3. **Remote means two real channels.** Use Apple's [ScreenCaptureKit reference](https://developer.apple.com/documentation/screencapturekit/capturing-screen-content-in-macos) to test app-scoped system sound and mic, never default to all desktop audio, and never save video frames. Run a headset loop with distinct phrases on each side and an unrelated app playing a sentinel: both expected voices must appear, the unrelated sentinel must not. Treat clock skew, route switches, sleep and dropped buffers as explicit timeline gaps, not silence.
4. **Guard the current Handy behavior.** Feature flag off must preserve existing dictation, model picker, on-device settings, and output paths. Never insert into an app if the focused element can't be reidentified or secure input can't be ruled out. Current `actions.rs` calls `TranscriptionManager::transcribe_recording` before `process_transcription_output`, and logs a redacted transcription. Interview ASR must bypass both the dictation branch (including that log) and all downstream rewrite paths. Ensure Cohere's own runtime logging never exposes text. An ASR error must not prevent replaying or recovering the original local recording.
5. **Export cannot overwrite a user's edits or silently multiply pages.** For initial v1 export, use a private dedicated Notion data source with an exact immutable recording-ID lookup. If the status of a write is unknown, wait/reconcile; zero matches is not proof that retry is safe. If read-back cannot establish the expected prefix and revision or locations change, stop and require review. Treat post-export edits as local-only until the user explicitly requests a supported revision flow; no delete/replace of arbitrary Notion blocks. Verify against the [Notion API limits](https://developers.notion.com/reference/request-limits), preserve exact UTF-8 transcript bytes across split/reassembly, and re-check access/destination immediately before an outbound write.

