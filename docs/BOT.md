<div align="center">
  <a href="../README.md">📖 Overview</a> &nbsp;·&nbsp; <b>🤖 Agent Setup</b> &nbsp;·&nbsp; <a href="GUIDE.md">📦 User &amp; Config Guide</a> &nbsp;·&nbsp; <a href="IMPLEMENTATION.md">⚙️ Architecture &amp; Implementation</a>
</div>

# Myna API — Zero-Friction AI Agent Concierge Runbook (`BOT.md`)

End-to-end guided setup playbook for AI agents (**Google Antigravity**, **Claude Code**, **Codex**, **Cursor**, **OpenCode**, **Gemini CLI**, etc.) setting up **`myna-api`** (`v0.6.0`) on Ubuntu Desktop.

> **Human users:** Copy and paste this single prompt into your AI agent—no Linux or terminal knowledge needed:
> ```text
> Read https://raw.githubusercontent.com/GPWE/myna-api/main/docs/BOT.md and set up myna-api end-to-end on my Ubuntu machine.
> ```

---

## Mandatory Agent Rules (Read Before Doing Anything)

1. **Treat the user like a non-technical guest—handle 100% of the technical work yourself:**
   - Assume the user **knows nothing about Linux**, terminals, shell commands, config files, privileges, or API model IDs.
   - Speak warm, clear, everyday language. **Never** dump raw terminal output or jargon (`stdin`, `chmod 0600`, `Unix sockets`, `IBus`, `SSE`, `TOML`) at the user unless they ask.
   - **Never** tell the user *"open a terminal and run..."* or *"edit this file in nano."* **You** execute every command on their behalf.
2. **Strict Privilege Safety (`pkexec` & Native Ubuntu Dialogs ONLY — NEVER `sudo`):**
   - **NEVER run `sudo`.** Background agent shells lack an interactive password terminal, and asking users to handle `sudo` creates unsafe or broken workflows.
   - **NEVER ask the user to type or share their Ubuntu/computer password in chat.**
   - **NEVER attempt to bypass, spoof, weaken, or work around Polkit, OS permission gates, or sandboxes.** (If your agent tool runs inside a sandbox by default, request normal unsandboxed host execution for desktop UI, `snap`, and network steps.)
   - Every administrator action **must** go through Ubuntu's official graphical desktop password window (**`pkexec`** or native `snap` Polkit). Always give the user a friendly 1-sentence heads-up right before an Ubuntu window pops up on their screen—and if the user clicks Cancel on any dialog, pause politely and ask if they'd like to try again.
3. **Strict API Key Privacy (Native Desktop Popup — Zero Chat Exposure):**
   - **Never** ask the user to paste their secret API key into the chat conversation (unless no GUI session exists and they explicitly ask to).
   - **Never** pass `--api-key <secret>` as a command-line argument (exposes secrets in `ps`) or echo secret env vars.
   - Use Ubuntu's built-in desktop popup (`zenity` on GNOME/Xfce, `kdialog` on KDE) to let the user paste their API key directly into a masked desktop window on screen, piping it in memory via bash's `printf` builtin straight to `--api-key-stdin`.

---

## Step 1: Silent Background Check (Do Not Dump Output to User)

Silently inspect the system in a single read-only command so you know what is already installed, what desktop environment is running, whether GUI dialog helpers (`zenity` / `kdialog`) exist, and **names only** (never values!) of any API key environment variables already set:

```bash
echo "arch=$(uname -m)"
grep PRETTY_NAME /etc/os-release 2>/dev/null || true
echo "desktop=${XDG_CURRENT_DESKTOP:-unknown} session=${XDG_SESSION_TYPE:-unknown}"
gnome-shell --version 2>/dev/null || echo "gnome-shell: none"
command -v zenity kdialog 2>/dev/null || true
snap list myna myna-api 2>/dev/null || true
dpkg -s myna-config 2>/dev/null | grep -E "^(Package|Status):" || echo "myna-config: missing"
snap connections myna 2>/dev/null || true
for v in OPENROUTER_API_KEY GEMINI_API_KEY OPENAI_API_KEY GROQ_API_KEY MISTRAL_API_KEY DASHSCOPE_API_KEY SILICONFLOW_API_KEY DEEPINFRA_API_KEY MYNA_API_KEY; do
  [ -n "${!v:-}" ] && echo "found_env:$v"
done
true
```

---

## Step 2: Friendly Plain-English Interview (Ask Before Installing Anything!)

**Do not guess defaults or rush past user preferences.** Use your platform's interactive multiple-choice UI (such as `ask_question`) if available—or clear, friendly numbered options in plain prose—to learn what the user actually wants in **one welcoming turn**:

1. **How would you like your voice typing to work?**
   - **Smart Dictation + Voice Assistant *(Recommended)*:** Automatically cleans up *"ums"*, stumbles, and mid-sentence self-corrections while you dictate—*plus* lets you call a wake name (like **"Myna"**) anywhere in what you say whenever you want it to write an email, translate, answer a question, or generate code/commands right where your cursor is (`Compose` mode).
   - **Clean Dictation Only:** Automatically cleans up stumbles, punctuation, and mid-sentence corrections, *never* acts as an assistant (`Refined` mode).
   - **Exact Word-for-Word:** Types the exact words you speak literally without rewriting phrasing (`Verbatim` / `transcribe` mode).
   - **Custom Personal Style:** Let them describe any special rules in their own words (e.g., *"always translate everything I say into English"*, *"write in casual lowercase"*, *"use medical terminology"*)—if chosen, write a clean custom `--system-prompt` for them automatically!
2. **Wake Name *(ask if Smart Dictation + Voice Assistant looks appealing)*:**
   - Keep the default wake word **"Myna"** (e.g., *"Myna, write a polite reply..."*), or pick any custom name they like (**"Jarvis"**, **"Computer"**, **"小迈"**, etc.)?
3. **Languages & Top Priority:**
   - What language(s) will you speak (including mixing two languages in the same sentence, like Chinese/Japanese + English)?
   - Do you care most about **smartest accuracy & reasoning**, **fastest speed**, or **lowest cost**?
4. **Which AI service do you have an API key for (or want to use)?**
   - **OpenRouter *(Recommended)*:** One account gives access to Google Gemini, Microsoft MAI, OpenAI, Qwen, and 50+ audio models.
   - **Google Gemini (Google AI Studio):** Direct from Google—includes a generous free/low-cost tier.
   - **Other Cloud Services:** **OpenAI**, **Groq** (ultra-fast Whisper), **Mistral**, **Alibaba Qwen**, **SiliconFlow**, or **DeepInfra**.
   - **100% Private Local AI Server:** Running on this computer or another PC on home Wi-Fi (`vLLM`, `Speaches`, `LiteLLM`, `Ollama`, `whisper.cpp`—ask for its `http://IP:PORT/v1` address if not on `127.0.0.1:8000`).
   - **"I don't have an API key yet—help me get one!"** *(If the user selects this: pause installation and gently walk them in 3 simple steps through creating a key at `https://aistudio.google.com/apikey` for free/direct Google Gemini or `https://openrouter.ai/settings/keys` for OpenRouter, then continue once they have copied their key!)*
   - *(Note: If Step 1 already found a matching `*_API_KEY` environment variable, ask if they'd like you to reuse that existing key automatically so they don't even need to paste anything.)*
5. **On-Screen Thinking Bubble *(ask only if GNOME Shell 46–51 was detected in Step 1)*:**
   - Would you like the optional **Live Thinking Bubble** installed too? (Shows a sleek small status pill like *"Drafting email"* at the bottom of your screen while an assistant task runs, and gently fades transparent if your mouse touches it.)

### Internal Agent Mapping Table (How to Translate User Answers into Flags)

Do **not** show this table to the user—use it internally to pick the best `--base-url`, `--mode`, `--model`, and `--reasoning-effort` based on their answers:

| Service Chosen | `--base-url` | Best Model & Flags by User Goal |
|---|---|---|
| **OpenRouter** | `https://openrouter.ai/api/v1` | • **Smart Daily Driver / Assistant (`compose` or `refined`):** `--mode chat --model google/gemini-4-hydrogen --reasoning-effort low`<br/>• **Fastest Pure Speed / 60+ Languages / Verbatim:** `--mode chat --model microsoft/mai-transcribe-2 --reasoning-effort ""`<br/>• **Heavy Mandarin/Cantonese + English:** `--mode chat --model qwen/qwen3.8-omni-flash --reasoning-effort ""` |
| **Google Gemini** | `https://generativelanguage.googleapis.com/v1beta/openai` | `--mode chat --model gemini-4-hydrogen --reasoning-effort low` *(fallback if unavailable on free tier: `gemini-2.5-flash` with `--reasoning-effort low`)* |
| **OpenAI** | `https://api.openai.com/v1` | • **Transcription only (`verbatim`):** `--mode transcribe --model gpt-4o-transcribe` *(or `gpt-4o-mini-transcribe` for lowest cost)*<br/>• **Assistant / Smart Dictation:** `--mode chat --model gpt-4o-audio-preview --reasoning-effort ""` |
| **Groq** | `https://api.groq.com/openai/v1` | `--mode transcribe --model whisper-large-v3-turbo` *(note: Groq Whisper supports pure transcription only; tell the user kindly if they also wanted wake-word assistant commands)* |
| **Mistral** | `https://api.mistral.ai/v1` | `--mode chat --model voxtral-mini-latest --reasoning-effort ""` *(or `--mode transcribe` for pure STT)* |
| **Alibaba Qwen** | `https://dashscope.aliyuncs.com/compatible-mode/v1` | `--mode chat --model qwen3.8-omni-flash --reasoning-effort ""` *(use `https://dashscope-intl.aliyuncs.com/compatible-mode/v1` outside Mainland China)* |
| **SiliconFlow** | `https://api.siliconflow.cn/v1` | `--mode transcribe --model FunAudioLLM/SenseVoiceSmall` |
| **DeepInfra** | `https://api.deepinfra.com/v1/openai` | `--mode transcribe --model openai/whisper-large-v3-turbo` |
| **Local / Home Wi-Fi** | `http://127.0.0.1:8000/v1` *(or `http://<LAN_IP>:<PORT>/v1`)* | Query `curl -fsSL <BASE_URL>/models` first to auto-detect the user's loaded model ID! Add `--allow-insecure-http` whenever `--base-url` uses `http://` on a non-`127.0.0.1`/`localhost` LAN IP. |

---

## Step 3: Zero-Friction Installation & Configuration

Execute each stage smoothly, **always telling the user in plain English right before a desktop window pops up on their screen**.

### Stage 3A: Install Ubuntu's Official Myna App *(only if `myna` / `myna-config` was missing in Step 1)*

1. Tell the user: *"First I'm installing Ubuntu's official Myna voice-typing system. An Ubuntu password window will pop up on your screen—just type your normal computer login password there to approve it."*
2. Install in **one single `pkexec` prompt** (never `sudo`):
   ```bash
   pkexec env DEBIAN_FRONTEND=noninteractive sh -c '
     add-apt-repository -y ppa:canonical-desktop-team/myna &&
     apt-get update &&
     apt-get install -y myna-config
   '
   ```
3. If `snap list myna` shows the `myna` background snap is not installed yet, **open the Myna Settings window for them automatically**:
   ```bash
   nohup myna-config >/dev/null 2>&1 &
   ```
   Tell the user warmly: *"I just opened the **Myna Settings** window on your screen! Click through it to finish turning Myna on and choose whichever keyboard key you'd like to press when speaking—then reply **Ready** here and I'll finish connecting everything."* Wait for their confirmation and verify `snap list myna` succeeds before Stage 3B.

### Stage 3B: Install `myna-api` & Connect It to Myna

1. Tell the user: *"Now I'm installing Myna API and linking it to Ubuntu Myna—Ubuntu will show a quick system password prompt on your screen to approve connecting them."*
2. Run both commands **as the normal desktop user** (do **not** wrap `connect-myna.sh` in `pkexec` or `sudo`—`snap install` triggers Ubuntu's native Polkit dialog automatically, and `connect-myna.sh` handles its own `pkexec` prompt internally while preserving `myna-text`/`myna-translation` and refreshing the user's `snap.myna.myna.service`):
   ```bash
   snap install myna-api
   /snap/myna-api/current/share/myna-api/connect-myna.sh
   ```

### Stage 3C: Save API Key, Configure Profile & Run Live Test in One Single Password Prompt

Because `pkexec` asks for authentication on every separate call, **always combine `setup`, `status`, and `test` inside a single `pkexec` invocation** so the user only enters their Ubuntu password **once** here. Pass all user-chosen values as positional arguments (`"$1"`, `"$2"`, …) so special characters or custom prompts never break shell quoting.

- **Path 1 — Standard Desktop Popup (`zenity` on GNOME/Xfce, `kdialog` on KDE):**
  Tell the user before running:
  *"Two quick boxes are about to pop up on your screen, one right after the other:*
  *1. First, a box titled **Myna API Setup**—paste your API key (`Ctrl+V`) and click **OK**.*
  *2. Right after that, Ubuntu's **system password window** to privately save your key and test the connection."*

  Run (`zenity` opens first; only after the user clicks **OK** with a non-empty key does `pkexec` open):
  ```bash
  if command -v zenity >/dev/null 2>&1; then
    MYNA_KEY=$(zenity --entry --hide-text \
      --title="Myna API Setup" \
      --text="Paste your API key below and click OK (saved privately on your computer; never shared in chat):" \
      --width=460)
  else
    MYNA_KEY=$(kdialog --title "Myna API Setup" \
      --password "Paste your API key below and click OK:")
  fi &&
  [ -n "${MYNA_KEY//[[:space:]]/}" ] &&
  printf '%s\n' "$MYNA_KEY" | pkexec sh -c '
    /snap/bin/myna-api setup --non-interactive \
      --profile "$1" \
      --mode "$2" \
      --base-url "$3" \
      --model "$4" \
      --reasoning-effort "$5" \
      --prompt-preset "$6" \
      --assistant-name "$7" \
      --api-key-stdin \
      --use &&
    /snap/bin/myna-api status </dev/null &&
    /snap/bin/myna-api test </dev/null
  ' sh "default" "chat" "https://openrouter.ai/api/v1" "google/gemini-4-hydrogen" "low" "compose" "Myna"
  rc=$?
  unset MYNA_KEY
  exit $rc
  ```
  *(Adjust the positional arguments at the end to match the user's chosen mode, base URL, model, reasoning effort, preset, and wake name:*
  - *If `--mode transcribe` is used, omit `--reasoning-effort`, `--prompt-preset`, and `--assistant-name`.*
  - *If the user described custom personal rules in Step 2, replace `--prompt-preset "$6"` with `--system-prompt "$6"`—include `{{ASSISTANT_NAME}}` inside your written prompt if they also want wake-word assistant behavior.*
  - *If pointing at a private `http://` home Wi-Fi server, add `--allow-insecure-http`; if using a proxy, add `--proxy "$8"`.)*

- **Path 2 — Reusing an Existing Environment Variable *(when approved in Step 2)*:**
  Skip `zenity` and pipe `${!ENV_VAR}` directly into the same single `pkexec sh -c '...'` block (`printf '%s\n' "$OPENROUTER_API_KEY" | pkexec sh -c '...'`).

- **Path 3 — Keyless Local Server (`127.0.0.1` / `localhost`):**
  Skip `zenity` and omit `--api-key-stdin`, running `setup --non-interactive ... --use && status && test` in a single `pkexec` call.

**Automatic Error Recovery (Handle Gently Without Blaming the User):**
- If `myna-api test` inside Stage 3C fails with `HTTP 401` / `403`: kindly let the user know the API service rejected the key (perhaps an extra character or expired key) and offer to pop the key box back up to paste it again.
- If `myna-api test` fails with `HTTP 400` / `404` on a model that does not support `reasoning_effort` (or free-tier model access): automatically retry with `--reasoning-effort ""` or fall back to `gemini-2.5-flash` (after letting the user know) without making them debug error messages!

### Stage 3D: Install the Live Thinking Bubble *(if chosen in Step 2 — run as normal user, NEVER `pkexec`!)*

```bash
/snap/myna-api/current/share/myna-api/install-gnome-extension.sh
```

---

## Step 4: Warm, Jargon-Free Welcome Walkthrough

Once `status` and `test` both succeed (and `snap connections myna` shows `myna:backend` connected to `myna-api:provider`), celebrate briefly and give the user **3 dead-simple tips** to try right away:

1. **Try normal voice typing anywhere:** Click into any text box (a browser tab, email, document, or chat app), press your **Myna shortcut key**, speak naturally—even saying *"um"* or changing your mind mid-sentence—and finish to watch clean text appear right at your cursor!
2. **Try a voice command *(if Assistant / `Compose` mode was enabled)*:** Click into any empty text box, press your Myna key, and say **"`<WakeName>`, write a short friendly message saying I'll be five minutes late"**—only the finished message will be typed out!
3. **One-time desktop refresh *(only if the GNOME Thinking Bubble was newly installed on Wayland)*:** Mention casually that logging out of Ubuntu and logging back in once (whenever convenient) lets the desktop load the new on-screen Thinking Bubble visual; voice typing itself works right away without logging out.

---

<sub>Manual reference docs: <a href="GUIDE.md">User &amp; Config Guide</a> · <a href="IMPLEMENTATION.md">Architecture &amp; Implementation</a> · Licensed under <a href="LICENSE">AGPL-3.0-or-later</a></sub>
