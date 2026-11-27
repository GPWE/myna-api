> [!IMPORTANT]
> **Project Archived (November 2026):** `myna-api` has been archived and is no longer maintained. Following Canonical's unnotified delisting of this independent community snap and suspension of its publisher account, development on top of Project Myna and the Snap Store has been discontinued in favor of building a standalone, distribution-agnostic Linux voice engine from the ground up with zero Canonical or Snap Store dependencies. Pre-built `.snap` packages and the `AGPL-3.0-or-later` source archive (`myna-api_0.6.0_source.zip`) remain available on [GitHub Releases](https://github.com/GPWE/myna-api/releases/latest).

<div align="center">
  <b>📖 Overview</b> &nbsp;·&nbsp; <a href="docs/BOT.md">🤖 Agent Setup</a> &nbsp;·&nbsp; <a href="docs/GUIDE.md">📦 User &amp; Config Guide</a> &nbsp;·&nbsp; <a href="docs/IMPLEMENTATION.md">⚙️ Architecture &amp; Implementation</a> &nbsp;·&nbsp; <a href="#showcase-films">🎬 Showcase Films</a>
</div>

<br />

<div align="center">
  <img src="docs/assets/icon.png" width="128" height="128" alt="Myna API Icon" />
  <h1>Myna API</h1>
  <p><b>Zero-local-GPU native LLM audio &amp; cloud/LAN speech-to-text, wake-name voice actions, and a live GNOME Reasoning HUD for <a href="https://github.com/canonical/myna">Ubuntu Myna</a>.</b></p>

  <p>
    <a href="https://snapcraft.io/myna-api">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://snapcraft.io/en/light/install.svg" />
        <source media="(prefers-color-scheme: light)" srcset="https://snapcraft.io/en/dark/install.svg" />
        <img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" height="54" />
      </picture>
    </a>
  </p>

  <p>
    <a href="https://github.com/GPWE/myna-api/releases/latest"><img src="https://img.shields.io/badge/GitHub%20Release-unrestricted%20.snap%20%2B%20source-f59e0b?logo=github" alt="Unrestricted .snap &amp; Source Release" /></a>
    <img src="https://img.shields.io/badge/arch-x86%20%7C%20ARM-blue" alt="Architectures: x86 | ARM" />
    <img src="https://img.shields.io/badge/GNOME%20Shell-46–51-4a86cf?logo=gnome&amp;logoColor=white" alt="GNOME Shell 46–51" />
    <a href="docs/LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0--or--later-34d399" alt="License: AGPL-3.0-or-later" /></a>
  </p>
</div>

<div align="center">
  <img src="docs/assets/showcase.svg" width="100%" alt="Myna API Live Dictation, Compose &amp; Reasoning HUD Showcase" />
</div>

<p align="center">
  <sub><b>Speak naturally, send instantly:</b> <code>myna-api</code> streams incremental <code>64 kbps</code> MP3 chunks live while you talk (~98% pre-uploaded before you hit <b>Send</b>), feeds speech directly into native multimodal audio LLMs or fast ASR endpoints, surfaces live reasoning headlines in GNOME Shell, and types progressive text straight into your active window.</sub>
</p>

---

## 10-Second Quick Start

**🤖 Automated AI Agent Setup** *(1-click copy & paste into Claude Code, Antigravity, Codex, Cursor, or OpenCode)*:

```text
Read https://raw.githubusercontent.com/GPWE/myna-api/main/docs/BOT.md and set up myna-api end-to-end on my Ubuntu machine.
```

**Manual Terminal Setup** *(once [Ubuntu Myna](https://github.com/canonical/myna) is installed via `ppa:canonical-desktop-team/myna`)*:

1. Install from the Canonical Snap Store (`x86` & `ARM`):

```bash
sudo snap install myna-api
```

2. Connect `myna:backend` to `myna-api:provider` (preserves non-speech Myna providers):

```bash
/snap/myna-api/current/share/myna-api/connect-myna.sh
```

3. Launch the interactive setup TUI to pick a provider and save your API key:

```bash
sudo myna-api setup
```

4. *(Optional)* Install the GNOME Shell 46–51 Reasoning HUD overlay (`--uninstall` to remove):

```bash
/snap/myna-api/current/share/myna-api/install-gnome-extension.sh
```

| Channel | Packages & Downloads | Best For |
|---|---|---|
| **Canonical Snap Store** | `sudo snap install myna-api` ([snapcraft.io/myna-api](https://snapcraft.io/myna-api)) | Automatic background updates on **x86** & **ARM** Ubuntu desktops. *(Standard strict confinement restricts the elevated `setup` TUI from browsing `/home` test clips; live dictation works identically.)* |
| **GitHub Releases (`v0.6.0`)** | [**`myna-api_0.6.0_x86.snap`**](https://github.com/GPWE/myna-api/releases/latest) *(64-bit Intel & AMD PCs / laptops)*<br />[**`myna-api_0.6.0_ARM.snap`**](https://github.com/GPWE/myna-api/releases/latest) *(64-bit ARM devices)*<br />[**`myna-api_0.6.0_source.zip`**](https://github.com/GPWE/myna-api/releases/latest) *(AGPLv3 `src/` + `LICENSE` archive)* | Unrestricted local `/home` audio file browsing inside `myna-api setup`'s **Test & Compare** bench (`sudo snap install --dangerous ./myna-api_0.6.0_x86.snap`). |

---

## Showcase Films

**Product Launch Film** · <sub>Zero-GPU Ubuntu dictation, wake-name <code>Compose</code> voice actions, and live GNOME Reasoning HUD · <a href="https://www.youtube.com/watch?v=-3yIYndz93c">4K on YouTube ↗</a></sub>

https://github.com/user-attachments/assets/81623f87-66ee-4d26-9c6a-17e46edb7b89

**Engineering Deep-Dive** · <sub>70 years of ASR, single-pass Omni-Audio tokens, live <code>Transfer-Encoding: chunked</code> MP3, and <code>_UploadEofClock</code> · <a href="https://www.youtube.com/watch?v=gB7P7jUASSA">4K on YouTube ↗</a></sub>

https://github.com/user-attachments/assets/0115fb1b-97b5-4801-b00b-8ae44dfcda56

---

## Why Single-Pass Native LLM Audio

Almost every existing "AI dictation" tool chains **two separate models in series**:
1. **Hop 1 (Blind Acoustic ASR):** A traditional speech-to-text model (`Whisper`, `Parakeet`, `FunASR`) converts audio into flat text without conversational or semantic reasoning—discarding your **vocal prosody, intonation, pauses, and hesitation cues**, while routinely mis-hearing technical identifiers (`kubectl`, `inotify`, `vLLM`) and mangling mid-sentence CJK–English code-switching.
2. **Hop 2 (Text-Only LLM Cleanup):** A second text LLM receives only that degraded transcript to guess self-corrections or parse instructions—paying a **second network round-trip and a second time-to-first-token (TTFT) penalty** on top of waiting for the full audio file upload.

In **`mode = "chat"`**, `myna-api` bypasses intermediate ASR entirely and streams `64 kbps` MP3 chunks **live while you are still speaking** (`Transfer-Encoding: chunked`) **directly into native multimodal audio LLMs** (`input_audio` tokens over `/v1/chat/completions`—such as `google/gemini-4-hydrogen`, Gemini Flash/Pro, `qwen/qwen3.8-omni-flash`, `mistral/voxtral`, and `gpt-4o-audio`) in a **single forward pass**, while also supporting **`mode = "transcribe"`** (`/v1/audio/transcriptions`) for dedicated high-speed ASR endpoints.

| Architecture | Local GPU / VRAM | Post-Send Latency | Stumbles & Self-Corrections | Multilingual Code-Switching | Inline Voice Commands (`Compose`) |
|---|---|---|---|---|---|
| **On-Device ASR (`myna-whisper` / `parakeet`)** | High without discrete GPU | Scales with local hardware | Literal transcript (unless paired with separate text tagger) | Constrained by local model footprint | Dictation only |
| **Two-Hop Cascade (`ASR → Text LLM`)** | Low (cloud) or heavy (local) | Slow (Full upload + ASR pass + 2nd LLM TTFT) | Text-only guesswork (vocal tone & pauses lost in Hop 1) | Brittle when Hop 1 mis-hears mixed-language phonemes | Requires second LLM round-trip |
| **`myna-api` (`mode = "chat"`, Native LLM Audio)** | **0% GPU / minimal RAM** | **~300–400 ms** (single pass + ~98% pre-uploaded live) | **Native acoustic perception** of hesitation, tone & mid-sentence edits | **Single-pass native multilingual & CJK–English** | **Context- & prosody-aware wake-name gating (`"Myna, …"`)** |
| **`myna-api` (`mode = "transcribe"`, Dedicated ASR)** | **0% GPU / minimal RAM** | **~250–350 ms** (~98% pre-uploaded live) | Exact verbatim speech-to-text + custom vocabulary / `context_bias` | 60+ languages (`MAI-Transcribe-2`, `Whisper`, `Voxtral`) | Disabled (strict transcription) |

Because one multimodal model hears your actual voice, timing, and delivery firsthand—plugged straight into Ubuntu Myna's native Wayland pipeline—four capabilities work seamlessly right at your live cursor:

- **Acoustic Self-Correction & Disfluency Cleanup (`Refined` preset):** Hesitations, false starts, and mid-sentence edits (*"Let's ship Tuesday—actually wait, make it Thursday at 15:00"*) resolve cleanly in one streaming pass into **`Let's ship Thursday at 15:00.`**
- **Unforced Multilingual & CJK–English Code-Switching:** Switch fluidly across languages mid-thought without triggering unwanted translation or broken spacing around English technical terms (backed by `myna-api`'s deterministic CJK spacing & punctuation normalizer).
- **Context-Aware Wake-Name Cursor Actions (`Compose` preset):** Dictate normally all day; invoke your configurable wake name (`"Myna"`—at the **start, middle, or end** of speech) and the model uses full-utterance grammar and vocal delivery to separate genuine instructions (*"Myna, give me an ffmpeg command to trim the first 5 seconds without re-encoding"*) from casual mentions (*"I tested Myna on Ubuntu"*), typing **only** the finished shell command, code snippet, translation, or rewrite into your focused window.
- **Native Wayland IBus & Strict Confinement (No `wtype` / `ydotool` Hacks):** Rides Canonical Myna's `inference-provider` Unix socket + PipeWire + IBus `CommitBuffer` across **Ubuntu GNOME (Wayland, 24.04+)**, **Kubuntu KDE Plasma 6 (Wayland, 26.04+)**, and **Xubuntu (X11)**—with **zero microphone permissions** inside `myna-api` and optional live thinking headlines on **GNOME Shell 46–51**.

---

## Recommended Daily-Driver Models

After benchmarking across providers, these two models deliver the strongest real-world balance of **sub-400 ms first-token speed** and **transcription intelligence**:

| Model | Mode & Tuning | Why It Shines |
|---|---|---|
| **`google/gemini-4-hydrogen`** | `mode = "chat"` · `reasoning_effort = "low"` *(OpenRouter or Google Gemini)* | **Smart Daily Driver:** Cleans spoken fillers and mid-sentence self-corrections (`Refined` preset), executes inline cursor tasks when addressed by wake name (`"Myna, …"` in `Compose` preset), and powers live **GNOME Reasoning HUD** headlines. |
| **`microsoft/mai-transcribe-2`** | `mode = "chat"` *(OpenRouter)* or `mode = "transcribe"` | **Pure Speed & Multilingual ASR:** ~290 ms first-token latency across 60+ languages and mixed CJK–English technical speech with deterministic CJK boundary normalization. |

---

## Interactive Setup TUI & Latency Bench

Configure **9 built-in cloud & LAN providers** (OpenRouter, Google Gemini, OpenAI, Groq, Mistral Voxtral, SiliconFlow, Alibaba Qwen DashScope, DeepInfra, and local/LAN vLLM / Speaches / LiteLLM) with a shared keychain, live `/models` search, instant `0600` auto-save, and side-by-side `live-mp3` benchmarking:

<div align="center">
  <p><img src="docs/assets/tui-setup.svg" width="100%" alt="Myna API Interactive Setup TUI — Live Model Discovery" /></p>
  <p><img src="docs/assets/tui-bench.svg" width="100%" alt="Myna API Interactive Setup TUI — Side-by-Side Live MP3 Latency Bench" /></p>
</div>

- **🤖 [Automated AI Agent Setup (`docs/BOT.md`)](docs/BOT.md)** — Zero-terminal concierge runbook for AI agents: plain-English discovery interview, native Ubuntu desktop API-key & `pkexec` dialogs (no `sudo`), and automatic live verification.
- **📦 [User & Config Guide (`docs/GUIDE.md`)](docs/GUIDE.md)** — Copy-paste CLI setup one-liners, all 9+ provider presets, wake-name `Compose` customization, complete `config.toml` reference, CLI cheatsheet, and source/bundle inspection.
- **⚙️ [Architecture & Implementation (`docs/IMPLEMENTATION.md`)](docs/IMPLEMENTATION.md)** — `v0.6.0` live `Transfer-Encoding: chunked` LAME MP3 pipeline diagram, `_UploadEofClock` deadline math, GNOME `inotify` HUD IPC, `chat` vs `transcribe` wire behavior, CJK normalizer, and privacy/security design.

---

## Credits

`myna-api` was built from the ground up (`v0.1` → `v0.6.0`) through a close human–AI engineering partnership focused on making voice input on Linux feel instantaneous, intelligent, and zero-overhead on local hardware:

- **Product Vision, UX Direction & Live Desktop Testing — [@GPWE](https://github.com/GPWE):** Conceived `myna-api`, defined the real-world sub-400 ms latency and UX bar on Ubuntu GNOME desktops, tested every release live against Canonical Myna (`Record` → `Send`, wake-name `Compose`, and GNOME HUD workflows), and operated **Google Flow** across every shot, edit, soundtrack, and iteration of the showcase films.
- **Lead Architecture, Core Engineering & Creative Direction — Gemini 4 Carbon (in Google Antigravity):** Designed the end-to-end `myna-api` system architecture (`v0.1` → `v0.6.0`)—speech-gated `64 kbps` LAME MP3 `Transfer-Encoding: chunked` streaming, `_UploadEofClock` post-EOF deadline scheduling, `O(1)` CommonMark reasoning headline extraction, deterministic CJK spacing normalization, and zero-polling GNOME Shell 46–51 `inotify` HUD IPC—and directed the showcase film storyboards, prompts, audio mixes, and release documentation.
- **Autonomous Engineering, Red-Team & Post-Production Crew — Gemini 4 Carbon Sub-Agent Team:** Over 30 specialized **Gemini 4 Carbon** sub-agents worked across dedicated roles: feature & TUI builders, 10-provider API researchers, multi-arch (`x86` & `ARM`) Snap Store packagers, animated SVG showcase designers, adversarial security/concurrency/protocol red-team saboteurs, clean-room code-craft verifiers, and the OpenMP frame-stitching & Google Colab / ROCm `SeedVR2-7B` `4K` GPU upscaling engineers.
- **Generative Image, Video & Music Models — Nano Banana 2.1, Gemini Omni 1.2 Flash & Lyria 3.5:** App icon, thumbnails, and 16:9 historical & architecture reference plates generated with Google DeepMind's **Nano Banana 2.1**; product and engineering deep-dive video clips with native synchronized audio generated with Google DeepMind's **Gemini Omni 1.2 Flash** in **Google Flow**; original instrumental scores (*Silicon & Daylight* and *Silicon Architecture*) composed with **Lyria 3.5** in **Google Flow**.
- **Upstream Ecosystem & Open-Source Foundations:** Built as a drop-in provider for [Canonical Ubuntu Myna](https://github.com/canonical/myna) over its native Unix socket protocol (see [`NOTICE`](docs/NOTICE)), powered under the hood by `libmp3lame`, `libsndfile`, `httpx`, and GNOME Shell, for everyone building and working on the Linux desktop.

---

## License

Licensed under the **GNU Affero General Public License v3.0 or later** (`AGPL-3.0-or-later`) — see [`LICENSE`](docs/LICENSE), [`NOTICE`](docs/NOTICE), and the full source archive (`myna-api_0.6.0_source.zip`) on [GitHub Releases](https://github.com/GPWE/myna-api/releases/latest) (also bundled inside every Snap at `/snap/myna-api/current/share/myna-api/`).

> **Disclaimer:** `myna-api` is an independent, community-maintained open-source backend and is **not** affiliated with, endorsed by, or sponsored by Canonical Ltd., OpenAI, Microsoft, or OpenRouter, Inc.
