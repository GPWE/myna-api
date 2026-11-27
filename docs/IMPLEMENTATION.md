<div align="center">
  <a href="../README.md">📖 Overview</a> &nbsp;·&nbsp; <a href="BOT.md">🤖 Agent Setup</a> &nbsp;·&nbsp; <a href="GUIDE.md">📦 User &amp; Config Guide</a> &nbsp;·&nbsp; <b>⚙️ Architecture &amp; Implementation</b>
</div>

# Myna API — Architecture & Implementation Deep-Dive

Engineering overview of `myna-api` `v0.6.0`: live speech-gated chunked MP3 streaming, post-EOF deadline scheduling, zero-polling GNOME Shell `inotify` HUD IPC, progressive `CommitBuffer` emission, CJK normalization, and security boundaries.

---

## 1. End-to-End `v0.6.0` Live Streaming Pipeline

```mermaid
flowchart LR
    Myna["Ubuntu Myna<br/>(Record / Send · 16 kHz PCM16)"] -->|"Unix Socket (myna.sock)<br/>WS & IE115 Dialects"| Gate["PcmFramer & Silent-Tap Gate<br/>(peak < 160 & rms < 45 -> 0 net)"]
    Gate -->|"t = 0s Record Start"| Prewarm["HttpClientPool.prewarm()<br/>(DNS + TCP + TLS 1.3 ALPN)"]
    Gate -->|">= 0.4s Speech"| Lame["LameStreamEncoder<br/>(libmp3lame · 64 kbps MP3)"]
    Lame -->|"~3.2 KB / 0.4s<br/>Transfer-Encoding: chunked"| Pool["CloudSttClient<br/>(HTTP/1.1 60s Keep-Alive<br/>+ _UploadEofClock)"]
    Prewarm -.->|"Warm Socket"| Pool
    Pool -->|"SSE /chat/completions<br/>or /audio/transcriptions"| Upstream["Cloud or Local Model<br/>(Gemini 4 Hydrogen / MAI-2 / vLLM)"]
    Upstream -->|"delta.reasoning / <think>"| HudExt["ReasoningHeadlineExtractor<br/>-> atomic hud/status.json"]
    HudExt -->|"inotify + D-Bus State"| Gnome["GNOME Shell 46–51 HUD<br/>(#2f2f2f Pill Overlay)"]
    Upstream -->|"delta.content"| Prog["CJK Normalizer +<br/>_ProgressiveEmitter"]
    Prog -->|"Word-Aligned Chunks"| Cursor["Myna CommitBuffer<br/>-> Active Window Cursor"]
```

---

## 2. Live Chunked MP3 Upload, `HTTP 411` Fallback & `_UploadEofClock`

Traditional cloud dictation backends wait until the user **sends / finishes** the recording before encoding and uploading audio—making post-send wait time grow linearly with utterance length. `myna-api` `v0.6.0` (`src/myna_api/adapter.py`, `src/myna_api/audio_encode.py`, `src/myna_api/client.py`) overlaps encoding and upload with human speech:

1. **Zero-Traffic Silent-Tap Filter & `t = 0` TLS Pre-Warm:**
   - On the first audio frame (`t = 0`), `ApiSttAdapter` fires a background `prewarm()` task so DNS resolution, TCP handshake, and TLS 1.3 ALPN complete while the user begins speaking.
   - Simultaneously, incremental S16LE statistics (`peak` and `sum_sq`) accumulate in $O(1)$ memory. If recording is started and stopped silently with `peak < 160` and `rms < 45.0`, the session completes in `< 1 ms` with `TranscriptionDone(text="")` and **zero upstream HTTP requests**.
2. **Speech-Gated `64 kbps` LAME Streaming (`0.4s` Cadence):**
   - Once `>= 0.4s` of non-silent speech is buffered, `LameStreamEncoder` (`ctypes` bindings over `libmp3lame.so.0`) encodes incremental `64 kbps` mono CBR MP3 slices (~`3.2 KB` every `0.4s`) and feeds an async `Transfer-Encoding: chunked` request body (`input_audio.data` base64-streamed in `chat` mode, or `multipart/form-data` `file=audio.mp3` in `transcribe` mode).
   - For a 15-second sentence, ~**98% of the audio bytes are already across the network** before **Send** is triggered; ending the recording flushes only the final `< 0.4s` MP3 tail and `0\r\n\r\n` chunk terminator.
3. **Why `HTTP/1.1` `60s` Keep-Alive Is Default (`http2 = false`):**
   - Several CDN edges advertise HTTP/2 ALPN with a `64 KiB` initial stream `WINDOW_UPDATE` budget that can stall chunked uploads on high-RTT cross-ocean links. `myna-api` defaults to `HTTP/1.1` with `60.0s` keep-alive pooling (with opt-in `http2 = true`), transparently replays accumulated MP3 chunks once if an idle keep-alive socket was closed by an upstream load balancer, and automatically falls back to buffered `Content-Length` upload on `HTTP 411 Length Required`.
4. **Post-EOF Deadline Scheduling (`_UploadEofClock`) & Socket Recycling:**
   - If `first_token_timeout` (`15.0s`) were armed when the `POST` headers went out at `t = 0.4s`, speaking for a 25-second dictation would time out mid-sentence!
   - Instead, `_UploadEofClock` parks the response reader with `asyncio.timeout_at(None)` while the user is still speaking and dynamically reschedules `first_token_timeout`, `stream_stall_timeout`, and the hard duration cap at the exact monotonic instant `mark_eof()` fires on **Send** (recording EOF).
   - SSE keepalive comments (such as `: OPENROUTER PROCESSING`) and empty role-only deltas are ignored so `first_token_timeout` strictly bounds the **first real reasoning or visible text token**. After `data: [DONE]`, `_consume_chat_sse_stream` drains up to `4 KiB` / `10 ms` of trailing chunk-end bytes so `httpcore` cleanly recycles the keep-alive socket.

---

## 3. GNOME Shell 46–51 Reasoning HUD & Zero-Polling `inotify` IPC

When using reasoning-capable models (`google/gemini-4-hydrogen` at `low` effort, Gemini 3.5/2.5 Flash, DeepSeek/Qwen `<think>` streams), `myna-api` turns post-send thinking latency into live visual feedback:

- **$O(1)$ Streaming Headline Extractor (`src/myna_api/hud_status.py`):** `ReasoningHeadlineExtractor` implements a 9-state CommonMark left/right-flanking delimiter machine (`<= 120` buffered chars) across `delta.reasoning`, `delta.reasoning_content`, `delta.reasoning_details`, and inline `<think>`/`<thought>` blocks—handling chunk splits mid-`**` without phase-inverting on math expressions like `2 ** 10`, and deduplicating OpenRouter summary vs. raw reasoning mirrors.
- **Resolver-Safe Atomic `hud/status.json` Placement:** Headlines write atomically (`0644` temp file + `os.replace`) to `/var/snap/myna-api/common/hud/status.json` (or `$XDG_RUNTIME_DIR/myna-api/hud-status.json`), intentionally **outside** `$SNAP_COMMON/share/provider/` so Canonical Myna's 2-second `Resolver` directory scan is never disturbed. Non-reasoning utterances perform **zero disk writes**.
- **Pixel-Locked Compositor Pill (`gnome-extension/myna-api-hud@myna-api/extension.js`, `logic.js`):**
  - Tracks Myna's `com.canonical.Myna.Dictation` D-Bus `State` (`finalizing` / `transcribing`) alongside an ancestor-stepping `Gio.FileMonitor` (`inotify`, zero timers/polling).
  - Locks an `St.BoxLayout` (`background-color: #2f2f2f; border-radius: 999px;`, with automatic High-Contrast theme switching) to `com.canonical.Myna.Hud`'s exact window frame rectangle, dynamically sizing labels (`11pt`, `10pt`, or `9.5pt`) by CJK-aware visual width units.
  - Ramps the overlay to full opacity *before* suppressing `hudActor.opacity = 0` (preventing compositor background bleed-through) and fades smoothly to `20%` opacity (`51/255`) whenever the pointer hovers over the pill.

---

## 4. `chat` vs `transcribe` Protocol Matrix & Progressive Emission

`myna-api` supports both Myna's internal `myna.core` WebSocket transport and the OpenAI-Realtime-compatible IE115 wire dialect (`src/myna/core/wire_ie115.py`), translating sessions into either upstream protocol:

| Capability | `mode = "chat"` (`/chat/completions`) | `mode = "transcribe"` (`/audio/transcriptions`) |
|---|---|---|
| **HTTP Request Body** | JSON (`stream: true`, `user.content`: `[text_part, input_audio]`) streamed via chunked base64, with automatic non-SSE JSON fallback | `multipart/form-data` (`file=audio.mp3`, or `audio.wav` when `audio_format = "wav"`), streamed chunked |
| **`system_prompt`** | Sent as `{"role": "system", ...}` when non-empty (`Refined`, `Compose`, `Verbatim`, or `Custom`); omitted when `""` | **Ignored** |
| **`reasoning_effort`** | Omitted when `""`; forwards `none`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max` | **Ignored** |
| **`Capabilities.keywords`** | `False` (`SessionConfig.keywords` ignored) | `True` (joined into multipart `prompt`, or `context_bias` fields for Mistral Voxtral) |
| **`SessionConfig.language`** | Neutral `user.content` framing (`Process this audio according to your system instructions...` or `Transcribe this audio...`) | Normalized to 2-letter ISO-639-1 form field `language` (`nb`/`nn` -> `no`, `fil` -> `tl`, `jv` -> `jw`) |
| **Progressive `CommitBuffer`** | `_ProgressiveEmitter` flushes word-aligned `TranscriptionFinal` + `TranscriptionProgress` chunks mid-stream | Single `TranscriptionDone` on response completion |
| **CJK Normalizer** | Enabled (with 1-char trailing punctuation lookahead during streaming) | Enabled |
| **Live Reasoning HUD** | Publishes `**Bold Headlines**` to `hud/status.json` | Inactive (zero disk writes) |

---

## 5. Deterministic CJK Spacing & Punctuation Normalizer

Multimodal audio LLMs frequently insert spurious ASCII spaces or ASCII commas between Chinese/Japanese syllables when transcribing speech. `normalize_cjk_spacing()` (`src/myna_api/client.py`) repairs these deterministically on both progressive chunks and final transcripts:

- Collapses horizontal `[ \t]+` strictly between **Hanzi** (CJK Unified Ideographs + Extensions A–I), **Hiragana**, **Katakana**, and **Bopomofo** characters.
- Normalizes CJK-flanked ASCII `,;:?!` into fullwidth `，；：？！` and strips stray spaces adjacent to fullwidth CJK punctuation.
- **Intentionally excludes Korean Hangul (`U+AC00–U+D7AF`)** so natural Korean word spacing is preserved untouched.
- Preserves English/numeric spacing, code identifiers (`stream_upload`, `true`), timestamps (`10:30`), URLs, and `\n` paragraph breaks.

---

## 6. Security, Confinement & Privacy Design

- **Strictly In-Memory Dictation Audio:** Live microphone PCM/MP3 frames never touch disk; upstream responses are capped at `1 MiB` (`32 MiB` upload cap), and SSE JSON parse errors on `2xx` streams never echo raw payload text into logs.
- **Audio-Bomb-Safe Multi-Format Decoding (`src/myna_api/audio_samples.py`):** `myna-api test` and `test-audio import` decode `WAV`, `FLAC`, `MP3`, `OGG`, `Opus`, and `AIFF` in memory via `libsndfile.so.1` `sf_open_virtual` in fixed `32,768`-frame chunks—ignoring untrusted container header frame counts (`SF_COUNT_MAX`) and enforcing `max_audio_seconds` + `64 MiB` ceilings mid-decode.
- **Symlink-Hardened `0600` Atomic Persistence (`src/myna_api/config.py`):** Config and sample writes use `O_CREAT | O_EXCL | O_WRONLY | O_NOFOLLOW` (`0600`) inside mode-`0700` directories, preserving existing file ownership (`fchown`) when `myna-api setup` runs under `pkexec`, followed by `fsync` + `os.replace`.
- **Comprehensive Secret Scrubbing (`src/myna_api/privacy.py`):** Suppresses `httpx`/`httpcore` `INFO` URL logging and scrubs all profile keys, `[provider_keys]`, `MYNA_API_KEY`, and URL userinfo credentials from every CLI, TUI, and daemon error path.
- **Clean Unidirectional Licensing Boundary:** Upstream Canonical Myna protocol modules under `src/myna/` retain original copyright headers and have zero imports from `myna_api` (enforced via AST inspection in `tests/test_packaging.py`; see [`NOTICE`](NOTICE) and [`LICENSE`](LICENSE)).

---

## 7. Source Archive Layout & Local Development

Core Python source code is distributed in [**`myna-api_0.6.0_source.zip`**](https://github.com/GPWE/myna-api/releases/latest), alongside the plain-text GNOME extension, packaging manifest, and helper scripts bundled inside every installed Snap at `/snap/myna-api/current/share/myna-api/`:

```text
myna-api-0.6.0/
├── src/myna/                       # Vendored Canonical Myna wire/session transport
├── src/myna_api/                   # Cloud STT client, LAME encoder, TUI, HUD publisher, CLI
└── LICENSE                         # GNU AGPL v3.0 or later
```

Type-check and lint the extracted `src/` tree locally:

```bash
unzip myna-api_0.6.0_source.zip
cd myna-api-0.6.0

python3 -m venv .venv
.venv/bin/pip install httpx[http2] numpy tomli-w websockets ruff mypy
PYTHONPATH=src .venv/bin/ruff check src
PYTHONPATH=src .venv/bin/mypy --strict src
```

---

<sub>Licensed under <a href="LICENSE">AGPL-3.0-or-later</a> · See <a href="NOTICE">NOTICE</a> for upstream Canonical Myna attribution.</sub>
