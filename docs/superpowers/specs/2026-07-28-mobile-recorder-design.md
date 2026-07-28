# Meetily Mobile Recorder — Design Spec

Date: 2026-07-28
Status: Draft, pending user review

## Purpose

Ship a standalone, in-person meeting recorder for iOS and Android. This is
**not** a port of the desktop app's core capability (dual mic+system-audio
capture of virtual meetings) — mobile OSes provide no API for a third-party
app to capture another app's audio in the background (iOS has none; Android's
`AudioPlaybackCapture` requires per-session consent and many apps opt out).
The mobile app instead targets phone-on-the-table recording of physical,
in-person meetings: mic-only capture, on-device transcription, and
cloud-LLM summarization via the same provider abstractions the desktop app
already uses.

## Scope

**In scope (v1):**
- iOS and Android, built from day one via Tauri Mobile on the existing
  `frontend/src-tauri` crate.
- Mic-only recording that survives the phone being locked or backgrounded.
- Optional live transcript (off by default); default behavior is
  record-then-transcribe after Stop.
- Meeting summarization via the existing provider clients: Claude, Groq,
  OpenRouter, and custom-OpenAI-compatible endpoint (the last of which
  already lets a user point at a self-hosted Ollama on their LAN).
- Fully standalone data: mobile app owns its own local SQLite database, no
  connection to the desktop app's data.

**Explicitly out of scope (v1), noted rather than silently decided:**
- Any sync between mobile and desktop meeting libraries.
- PRO licensing/gating — the `licensing` table and entitlement flow are not
  ported. Mobile v1 ships ungated. Revisit if PRO needs to extend to mobile.
- System/virtual-meeting audio capture on mobile (not feasible on either
  platform for a third-party background app; see Purpose).

## Architecture

Extends the existing `frontend/src-tauri` crate with mobile targets, mirroring
the current `[target.'cfg(target_os = "...")']` pattern already used for
macOS/Windows/Linux, rather than starting a new crate or codebase.

```mermaid
graph TD
    subgraph "Shared (unchanged)"
        DB[sqlx + SQLite: meetings/transcripts/summary_processes]
        WE[whisper_engine: whisper-rs, ARM/Metal-portable]
        SUM[summary engine + Claude/Groq/OpenRouter/custom-OpenAI clients]
        UI[Next.js static export: meeting list, transcript view, settings]
    end
    subgraph "New: mobile audio module"
        MIC[cpal mic-only capture, no ducking/mixer]
        REC[RecordingSaver: incremental WAV flush]
    end
    subgraph "New: native plugins"
        IOSBG[iOS plugin: AVAudioSession background mode]
        ANDBG[Android plugin: foreground Service + notification]
    end
    subgraph "New: mobile UI"
        RECSCREEN[Record screen: big button, live-transcript toggle, timer]
        PERM[Permission-priming screens]
    end
    MIC --> REC --> DB
    IOSBG --> MIC
    ANDBG --> MIC
    WE --> DB
    SUM --> DB
    RECSCREEN --> MIC
    UI --> DB
```

**New components:**
- Mobile audio module: `cpal` mic-only capture (no `ProfessionalAudioMixer`
  ducking — there is no second stream to duck against), no
  `ffmpeg-sidecar`/ScreenCaptureKit/WASAPI/ALSA dependencies.
- Two thin native plugins for background survival: an iOS plugin enabling
  `AVAudioSession` background audio mode, an Android plugin running a
  foreground `Service` with a persistent notification.
- Mobile-specific UI: a Record screen (large record button, live-transcript
  toggle, timer) and permission-priming screens.

**Reused as-is:** `whisper_engine`, the full summary/LLM-client stack
(`ollama`/`anthropic`/`groq`/`openai`/`openrouter` modules — plain HTTP
clients, platform-agnostic), the `sqlx` + SQLite data layer and schema, and
the shared Next.js screens (meeting list, transcript view, settings). The
existing `output: 'export'` static build is exactly what Tauri Mobile's
webview needs — no frontend build-mode change required.

**Dropped for the mobile build:** tray (`tray.rs`), the desktop
single-instance guard, the desktop notification plugin, the desktop
onboarding flow, and the `licensing` table/PRO gating.

## Data flow

**Recording:**
1. Tap Record → mic-permission check → native plugin starts (iOS:
   `AVAudioSession` background-audio category; Android: foreground `Service`
   + persistent notification) → `cpal` input stream opens → PCM flushed
   **incrementally** to WAV on disk (continuous flush, not buffered to RAM
   and written only at Stop). If live-transcript is enabled, VAD-gated chunks
   also stream through `whisper_engine`, emitting the same Tauri
   transcript-update events the desktop app already uses.
2. Tap Stop → native plugin releases the audio session/service, WAV is
   finalized, a `meetings` row is created. If live mode was off (the
   default), transcription now runs as a **foreground** job over the full
   WAV, shown as a "Transcribing…" progress screen. This is deliberately
   foreground rather than an iOS `BGProcessingTask`, since that background
   task's execution window is too short for a full-meeting batch
   transcription.
3. Summary generation reuses `summary/service.rs` and the existing
   `summary_processes` status state machine unmodified — same retry
   semantics as desktop.

## Error handling

- **Process killed mid-recording** (Android low-memory kill, iOS
  backgrounding not behaving as expected): because WAV is flushed
  incrementally, a kill only truncates the tail. On next launch, the app
  detects an orphaned "recording" DB row (no matching Stop event) and offers
  to finalize/transcribe the partial file.
- **Permission denied**: blocking screen with a Settings deep-link; no
  partial recording state is created.
- **Transcription failure** (missing/corrupt model, OOM on a low-end
  device): keep the source audio, surface a retry action, never delete the
  recording on failure.
- **LLM summary failure**: handled by the existing `summary_processes`
  status/retry state machine, unmodified.
- **Low storage**: warn before starting a new recording, since long meetings
  produce large WAV files on constrained phone storage.

## Testing / verification

- Unit tests (Rust): incremental WAV-flush correctness, orphaned-recording
  detection/recovery on relaunch, reuse of existing `audio::vad` test
  patterns for the live path.
- Regression check: all new code gated behind
  `cfg(target_os = "ios"/"android")`; confirm existing desktop
  `cargo check`/test suite is unaffected.
- Device QA (required — simulators cannot exercise real mic/background
  lifecycle): real iOS + Android hardware, covering screen-locked recording,
  an incoming phone call interrupting mid-recording, and OS force-kill
  (e.g. Android's "kill background process" dev option), confirming the
  partial-recovery flow surfaces a usable truncated meeting.
- Model footprint check: confirm the default bundled/downloaded model
  (tiny/tiny.en or base, quantized) transcribes a real ~30–60 minute
  recording in acceptable time without thermal throttling on a mid-tier
  device — manual timed test.
- Store-review checklist: mic background-use justification copy (iOS) and
  the `FOREGROUND_SERVICE_MICROPHONE` declaration (Android 14+) satisfy
  platform review requirements before submission.

## Open items for a follow-up phase (not v1)

- Mobile ↔ desktop meeting sync, if demand emerges — would need an
  account/auth layer this design deliberately avoids for v1.
- PRO licensing story for mobile, if the product decides to extend it.
