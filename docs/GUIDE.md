<div align="center">
  <a href="../README.md">📖 Overview</a> &nbsp;·&nbsp; <a href="BOT.md">🤖 Agent Setup</a> &nbsp;·&nbsp; <b>📦 User &amp; Config Guide</b> &nbsp;·&nbsp; <a href="IMPLEMENTATION.md">⚙️ Architecture &amp; Implementation</a>
</div>

# Myna API — User, Provider & Configuration Guide

Complete installation, provider setup, `config.toml` reference, CLI cheatsheet, and Snap build manual for `myna-api` (`v0.6.0`).

---

## 1. Installation (`x86` & `ARM`)

`myna-api` connects directly to [Ubuntu Myna](https://github.com/canonical/myna) via the `inference-provider` content interface while preserving any non-speech Myna backends (`myna-text`, `myna-translation`, `gemma4`, or custom local LLM providers).

> **🤖 Automated AI Agent Setup:** Using an AI coding agent (Claude Code, Antigravity, Codex, Cursor, OpenCode)? Point it at [**`docs/BOT.md`**](BOT.md) (`Read https://raw.githubusercontent.com/GPWE/myna-api/main/docs/BOT.md and set up myna-api end-to-end on my Ubuntu machine.`) to automate installation, configuration, and verification.

### Option A — Canonical Snap Store (Automatic Updates)

1. Install on 64-bit `x86` (Intel/AMD) or `ARM` desktops:

```bash
sudo snap install myna-api
```

2. Connect `myna:backend` to `myna-api:provider` (automatically rolls back on error):

```bash
/snap/myna-api/current/share/myna-api/connect-myna.sh
```

3. Configure your provider, model, and API key in the split-pane TUI:

```bash
sudo myna-api setup
```

### Option B — Unrestricted GitHub Release `.snap` (Full `/home` Audio Browsing in TUI)

Standard Snap Store strict confinement blocks elevated (`sudo`) processes from browsing user `/home` folders directly inside the setup TUI's `[Browse Audio Files...]` dialog. For unrestricted local audio file browsing inside `myna-api setup`, download the pre-built `.snap` matching your machine from [**GitHub Releases (`latest`)**](https://github.com/GPWE/myna-api/releases/latest):

- **64-bit Intel & AMD PCs / laptops (`x86`):** `myna-api_0.6.0_x86.snap`
- **64-bit ARM devices (`ARM`):** `myna-api_0.6.0_ARM.snap`
- **Core Python Source Archive (`AGPL-3.0-or-later`):** `myna-api_0.6.0_source.zip`

1. Install the downloaded `x86` (or `ARM`) package:

```bash
sudo snap install --dangerous ./myna-api_0.6.0_x86.snap
```

2. Connect to Ubuntu Myna:

```bash
/snap/myna-api/current/share/myna-api/connect-myna.sh
```

3. Launch the setup TUI:

```bash
sudo myna-api setup
```

### Optional Companion GNOME Shell 46–51 Reasoning HUD

Install the zero-polling `myna-api-hud@myna-api` GNOME Shell extension as your **normal desktop user** (do not run with `sudo`):

```bash
/snap/myna-api/current/share/myna-api/install-gnome-extension.sh
```

To remove cleanly at any time:

```bash
/snap/myna-api/current/share/myna-api/install-gnome-extension.sh --uninstall
```

*(On Wayland sessions where GNOME Shell has not yet loaded a newly installed extension, log out and back in once so GNOME Shell discovers `~/.local/share/gnome-shell/extensions/myna-api-hud@myna-api`.)*

---

## 2. Recommended Models & One-Line CLI Setup

Configure profiles interactively with `sudo myna-api setup`, or non-interactively from a terminal by piping your API key over `stdin` (so secrets never appear in shell history or `ps` output):

### Daily-Driver Smart Dictation + Compose (`google/gemini-4-hydrogen`, Low Effort)

```bash
printf '%s\n' "$OPENROUTER_API_KEY" | sudo myna-api setup \
  --profile gemini-hydrogen \
  --mode chat \
  --base-url https://openrouter.ai/api/v1 \
  --model google/gemini-4-hydrogen \
  --reasoning-effort low \
  --prompt-preset refined \
  --api-key-stdin \
  --use
```

### Ultra-Fast Multilingual Verbatim STT (`microsoft/mai-transcribe-2`)

Reuses the OpenRouter key already saved in `[provider_keys]`:

```bash
sudo myna-api setup \
  --non-interactive \
  --profile mai-transcribe-2 \
  --mode chat \
  --base-url https://openrouter.ai/api/v1 \
  --model microsoft/mai-transcribe-2 \
  --prompt-preset verbatim
```

Switch between profiles at any time with zero daemon restart:

```bash
sudo myna-api use mai-transcribe-2
```

```bash
sudo myna-api use gemini-hydrogen
```

---

## 3. Supported Providers At-a-Glance

Save an API key once per provider in `[provider_keys]` and reuse it automatically across any number of profiles:

| Provider Preset | Keychain Slot | Base URL | Modes | Highlights & Provider-Specific Support |
|---|---|---|---|---|
| **OpenRouter** | `openrouter` | `https://openrouter.ai/api/v1` | `chat`, `transcribe` | `?output_modalities=all` audio discovery; `:nitro`, `:floor`, and `:free` routing suffixes; reasoning deduplication. |
| **Google Gemini** | `gemini` | `https://generativelanguage.googleapis.com/v1beta/openai` | `chat` | Direct OpenAI-compatible multimodal chat endpoint; automatic `models/` prefix normalization. |
| **OpenAI** | `openai` | `https://api.openai.com/v1` | `transcribe`, `chat` | Supports `gpt-4o-mini-transcribe`, `gpt-4o-transcribe`, `whisper-1`, and `gpt-4o-audio-preview`. |
| **Groq** | `groq` | `https://api.groq.com/openai/v1` | `transcribe` | High-throughput `whisper-large-v3-turbo` / `whisper-large-v3` multipart transcription. |
| **Mistral (Voxtral)** | `mistral` | `https://api.mistral.ai/v1` | `transcribe`, `chat` | Forwards Myna custom vocabulary automatically via `context_bias` in `transcribe` mode; supports Voxtral chat. |
| **SiliconFlow** | `siliconflow` | `https://api.siliconflow.cn/v1` | `transcribe`, `chat` | SenseVoice / FunASR / TeleSpeech endpoints plus multimodal audio chat models. |
| **Alibaba Qwen (DashScope)** | `qwen` | `https://dashscope.aliyuncs.com/compatible-mode/v1` | `chat` | Recognizes regional `dashscope-intl` / `dashscope-us` hosts; `*asr*` models (`qwen3-asr-flash`) omit chat presets or forward custom hotword glossaries. |
| **DeepInfra** | `deepinfra` | `https://api.deepinfra.com/v1/openai` | `transcribe`, `chat` | Open-weight Whisper & multimodal audio endpoints. |
| **Local Server** | `local` | `http://127.0.0.1:8000/v1` | `transcribe`, `chat` | Keyless loopback support (`127.0.0.1`, `::1`, `localhost`) for **vLLM**, **Speaches**, **LiteLLM**, **Ollama**, and **whisper.cpp**. |
| **Custom Endpoint** | `host[:port]` | Any `https://...` *(or `http://...` with `allow_insecure_http = true`)* | `chat`, `transcribe` | Automatic `/models` fallback when custom routers omit modality metadata. |

---

## 4. Prompt Presets & Wake-Name `Compose` Mode

In `mode = "chat"`, `myna-api` ships three built-in system prompt presets (configurable per profile on **Tab 4 (`4. System Prompt`)** of `myna-api setup` or via `--prompt-preset`):

1. **`Refined` (Default):** Cleans spoken fillers (`"uh"`, `"um"`), false starts, and mid-sentence self-corrections (`"Thursday — actually no wait, Friday"`) while keeping your natural wording and tone intact.
2. **`Compose` (Wake-Name-Gated Voice-to-Action):** Transcribes normally like `Refined` by default, and executes inline cursor commands **only** when you genuinely invoke your configured `assistant_name` (default `"Myna"`, at the start, middle, or end of speech—e.g. `"Myna, give me a bash one-liner to..."` or `"Myna, translate into Japanese: ..."`). Customize the wake name globally (`"Jarvis"`, `"小迈"`, etc.) in the TUI or via `--assistant-name`.
3. **`Verbatim`:** Strict literal speech-to-text with natural punctuation and capitalization—never rephrases or answers spoken questions.
4. **`Custom`:** Author multi-line prompts or ASR hotword glossaries in `$VISUAL` / `$EDITOR` (or the Snap's bundled `nano`) inside an isolated `0700` temporary directory; `{{ASSISTANT_NAME}}` expands dynamically to `assistant_name`.

---

## 5. `config.toml` Reference

An annotated template is bundled inside every installed Snap at `/snap/myna-api/current/usr/share/doc/myna-api/config.example.toml`. Under the Snap daemon, live configuration is stored at `/var/snap/myna-api/common/config.toml` (`0600`); standalone virtualenv runs use `${XDG_CONFIG_HOME:-~/.config}/myna-api/config.toml`. Changes take effect **immediately on the next utterance** with zero daemon restart.

### Global Fields & Shared Keychain

| Key | Default | Description |
|---|---|---|
| `active_profile` | `"default"` | Active `[profiles.<name>]` entry used by live dictation |
| `assistant_name` | `"Myna"` | Wake name substituted into `{{ASSISTANT_NAME}}` for **Compose** and custom prompts |
| `first_token_timeout` | `15.0` | Seconds after upload EOF allowed to receive headers + the **first real reasoning or text token** |
| `stream_stall_timeout` | `10.0` | Maximum idle gap in seconds between arriving SSE reasoning/text tokens |
| `stream_delivery` | `"progressive"` | `"progressive"` (word-aligned progressive cursor chunks) or `"single"` (emit once at `[DONE]`) |
| `audio_format` | `"mp3"` | `"mp3"` (`64 kbps` mono LAME CBR upload, ~4x smaller) or `"wav"` (uncompressed 16 kHz PCM16) |
| `stream_upload` | `true` | Stream chunked MP3 live while recording speech before **Send** (`Transfer-Encoding: chunked`; auto-falls back on `HTTP 411`) |
| `http2` | `false` | `false` uses `HTTP/1.1` `60s` keep-alive (avoids `h2` `64 KiB` upload `WINDOW_UPDATE` stalls on cross-ocean links); set `true` to opt into HTTP/2 |
| `no_speech_tag` | `"<NO_SPEECH>"` | Sentinel mapped cleanly to empty `TranscriptionDone(text="")` in `chat` mode |
| `proxy` | `""` | Optional `http://`, `https://`, `socks5://`, or `socks5h://` proxy URL |
| `max_audio_seconds` | `300.0` | Maximum utterance duration buffered in memory (`<= 600.0`) |
| `[provider_keys]` | `{}` | Shared API keys indexed by preset ID (`openrouter`, `gemini`, `openai`, …) or `host[:port]`; precedence is `profile.api_key` > `provider_keys[slot]` > `MYNA_API_KEY` |

### Per-Profile Fields (`[profiles.<name>]`)

| Key | Default | Description |
|---|---|---|
| `mode` | `"chat"` | `"chat"` (`/chat/completions` SSE) or `"transcribe"` (`/audio/transcriptions` multipart) |
| `base_url` | `"https://openrouter.ai/api/v1"` | OpenAI-compatible API root (`https://` required on non-loopback hosts unless `allow_insecure_http = true`) |
| `api_key` | `""` | Optional per-profile key override; leave `""` to inherit `[provider_keys]` or `MYNA_API_KEY` |
| `model` | `"google/gemini-3.5-flash-lite"` | Upstream model ID (supports `:nitro`, `:floor`, `:free` on OpenRouter `chat` profiles) |
| `system_prompt` | `Refined` preset | System instructions in `chat` mode (`""` omits the `system` role message; ignored in `transcribe` mode) |
| `reasoning_effort` | `""` | `""` omits the field; supports `"none"`, `"minimal"`, `"low"`, `"medium"`, `"high"`, `"xhigh"`, `"max"` |
| `temperature` | unset | Optional sampling float in `[0.0, 2.0]` (omitted from JSON when unset) |
| `allow_insecure_http` | `false` | Permits cleartext `http://` to non-loopback LAN/VPN inference servers when explicitly enabled |
| `extra_body` | `{}` | Arbitrary TOML subtable merged into `/chat/completions` JSON (e.g. `[profiles.x.extra_body.provider]`) |

---

## 6. CLI Reference (`myna-api`)

*(Prefix commands with `sudo myna-api ...` when managing the confined Snap daemon, or run `myna-api ...` directly in a local virtualenv.)*

Launch the interactive 2-level split-pane `curses` setup TUI:

```bash
sudo myna-api setup
```

Update a profile's prompt preset (`refined`, `compose`, or `verbatim`) and wake name non-interactively:

```bash
sudo myna-api setup --profile gemini-hydrogen --non-interactive --prompt-preset compose --assistant-name Jarvis
```

Atomically switch the active profile (hot-reloaded immediately, zero daemon restart):

```bash
sudo myna-api use gemini-hydrogen
```

Inspect daemon socket health, shared provider keys, and last live call latency stages:

```bash
sudo myna-api status
```

List configured profiles concisely:

```bash
sudo myna-api list
```

Edit `config.toml` safely in `$VISUAL` / `$EDITOR` (or bundled `nano`) with atomic validation:

```bash
sudo myna-api edit
```

Import, list, or remove test audio clips (`WAV`, `FLAC`, `MP3`, `OGG`, `Opus`, `AIFF` via `libsndfile`):

```bash
cat ~/voice-sample.flac | sudo myna-api test-audio import sample1
```

```bash
sudo myna-api test-audio list
```

```bash
sudo myna-api test-audio remove sample1
```

Run live chunked MP3 connectivity & latency tests (`--no-stream-upload` for buffered upload):

```bash
sudo myna-api test
```

```bash
sudo myna-api test --profile mai-transcribe-2 --audio sample1
```

```bash
cat ~/voice-sample.wav | sudo myna-api test --audio -
```

---

## 7. Inspecting Source & Bundled Snap Assets

The core Python source archive (`myna-api_0.6.0_source.zip`, containing `src/` and `LICENSE`) is attached to [**GitHub Releases (`latest`)**](https://github.com/GPWE/myna-api/releases/latest), and every installed Snap also bundles the plain-text helper scripts, GNOME Shell extension, `pyproject.toml`, and `snapcraft.yaml` directly on disk under `/snap/myna-api/current/share/myna-api/`:

```bash
unzip myna-api_0.6.0_source.zip && ls -la myna-api-0.6.0/src/myna_api/
```

Inspect the bundled Snap packaging, helper scripts, and GNOME HUD extension on an installed host:

```bash
ls -la /snap/myna-api/current/share/myna-api/
```

---

<sub>Licensed under <a href="LICENSE">AGPL-3.0-or-later</a> · See <a href="NOTICE">NOTICE</a> for upstream Canonical Myna attribution.</sub>
