# CHitragupt-local-ai-assistant
a private AI voice assistant that runs fully on your own laptop. It speaks Hindi and English, searches the web, manages Google Calendar and opens apps, and none of your data leaves your computer.
<div align="center">

<img src="docs/screenshots/logo.png" alt="Chitragupt logo" width="110">

# Chitragupt

**A private AI voice assistant that runs fully on your own laptop.**

It speaks Hindi, English and Hinglish, searches the web, manages Google Calendar and opens apps,
and your conversations, files and voice never leave your computer.

![Python](https://img.shields.io/badge/Python-3.11%E2%80%933.13-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-backend-009688?logo=fastapi&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-local%20AI-000000?logo=ollama&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow)

<img src="docs/screenshots/hero.gif" alt="Chitragupt answering a question by voice, with the golden sphere glowing" width="820">

</div>

---

## Why I built it

Most AI assistants send everything you say to a company's servers. I wanted an assistant
like the big ones, but **private**: the AI model, the speech recognition and the voice all
run on my own laptop. The only time Chitragupt uses the internet is when it searches the web
or talks to Google Calendar, and only when I turn those switches on.

The name comes from **Chitragupt**, the keeper of records in Hindu mythology, which felt right
for an assistant that remembers your plans and finds your files.

## What it can do

| | Feature | What it means |
|---|---|---|
| 🎙️ | **Talk naturally** | Speak in English, Hindi or Hinglish. Whisper listens, Kokoro answers in a natural voice. |
| 👋 | **Wake word** | Say your own wake phrase (in any language) and ask a question hands-free. Off by default. |
| 🌐 | **Private web search** | Searches through your own SearXNG and gives a short answer with sources. |
| 📅 | **Google Calendar** | Add, change, repeat and delete events in plain words, like *"kal shaam 5 baje gym add karo"*. A confirm card appears before **every** change (a red one for deleting). |
| 🚀 | **Open and close apps** | *"Chrome kholo"*, *"open WhatsApp"*, *"close calculator"*. Finds any app in your Start menu. |
| 📁 | **Find your files** | Searches Desktop, Documents, Downloads and Pictures. Read-only, and it always asks before opening a file. |
| 📚 | **Your own knowledge base** | Drop PDFs, Word, Excel, PowerPoint and more into a folder and ask questions about them. Web is blocked while it reads your files. |
| 🖼️ | **Understands pictures** | Attach, drag or paste a photo and ask about it. |
| 🧮 | **Exact maths** | A built-in calculator gives exact answers instantly, without guessing. |
| 🧠 | **Remembers you** | Remembers facts you tell it, and learns how *you* pronounce words. |
| 🎨 | **Looks good** | An animated 3D sphere that reacts to its voice, 6 colour themes and 5 sphere shapes. |
| ⚙️ | **Your settings** | Personality, skills, voice, brain model, wake phrases and more, all in a Settings screen. |
| 💬 | **Saved chats** | Chats are saved on your disk. Copy, reply to, share as PDF/text, or delete them. |

## Screenshots

<table>
<tr>
<td><img src="docs/screenshots/main-window.png" alt="Chitragupt introducing itself in Hindi"><br><sub>Chitragupt introducing itself in Hindi</sub></td>
<td><img src="docs/screenshots/file-search.png" alt="File search results"><br><sub>Finding files and folders on your laptop</sub></td>
</tr>
<tr>
<td><img src="docs/screenshots/hindi-chat.png" alt="Hinglish chat"><br><sub>Talking in Hinglish and remembering things</sub></td>
<td><img src="docs/screenshots/settings.png" alt="Settings screen"><br><sub>Settings: voice, hearing, brain and wake words</sub></td>
</tr>
<tr>
<td colspan="2"><img src="docs/screenshots/themes.png" alt="Six colour themes and sphere shapes"><br><sub>6 colour themes and 5 sphere shapes</sub></td>
</tr></table>

## Privacy first

- **Runs on your laptop.** The AI brain (Ollama), hearing (Whisper) and voice (Kokoro) all run locally.
- **Internet only when you allow it.** The 🌐 Web and 📅 Calendar switches are the only parts that go online.
- **No telemetry.** Tracking is turned off in every tool that has it. No fonts or scripts are loaded from the internet.
- **Your data stays in your folder.** Chats, memory and settings are plain files on your own disk.
- **Safe by design.** Files are read-only, the app launcher can only open and close apps (it can't click or type inside them), and calendar changes always need your click.
- **Listens only to localhost.** The app answers only on `127.0.0.1`, so other devices on your Wi-Fi can't reach it.

## How it works

```
   You (voice or text)
          │
          ▼
 ┌──────────────────────┐        ┌─────────────────────────────┐
 │  Chitragupt window   │◄──────►│  server.py (FastAPI)        │
 │  (HTML / JS, sphere) │        │  understands what you want  │
 └──────────────────────┘        └──────┬──────────────────────┘
                                        │
     ┌──────────────┬──────────────┬────┴─────────┬──────────────┬─────────────┐
     ▼              ▼              ▼              ▼              ▼             ▼
  Ollama        Whisper        Kokoro TTS     SearXNG       Google Calendar  App launcher
  (Gemma 4)     (hearing)      (voice)        (web search)  tool (MCP)       (Windows MCP)
  local         local          local          only web use  only calendar    local
```

1. You speak or type. Whisper turns your voice into text on your own graphics card.
2. The brain (Gemma 4 through Ollama) works out what you want: a chat, a search, a calendar change, an app, a file.
3. Simple things (opening an app, maths) are done instantly without the brain.
4. The answer streams back, and Kokoro reads it aloud while the sphere glows with the voice.

## What you need

| | Minimum | What I use |
|---|---|---|
| **OS** | Windows 10 or 11 | Windows 11 |
| **RAM** | 16 GB | 16 GB |
| **Graphics card** | NVIDIA with 6 GB VRAM (it also runs on CPU, just slower) | RTX 4050, 6 GB |
| **Free disk space** | About 25 GB | |
| **Internet** | Only for setup, web search and calendar | |

## Setup

> These steps are for Windows. Run the commands in **PowerShell**.

### 1. Install the tools

```powershell
winget install Ollama.Ollama
winget install astral-sh.uv
winget install OpenJS.NodeJS.LTS
winget install Docker.DockerDesktop
winget install Google.Chrome
```

Restart your laptop after Docker Desktop installs.

### 2. Download the AI brain

```powershell
ollama pull gemma4:e4b
```

### 3. Get the code

```powershell
git clone https://github.com/<your-username>/chitragupt.git
cd chitragupt
```

### 4. Download the voice and hearing (one time)

Double-click these files in the folder:

- **`Get Voice.cmd`** downloads the Kokoro voice (about 120 MB) and checks the files are genuine.
- **`Get GPU Hearing.cmd`** downloads the Python packages and NVIDIA libraries Whisper needs (about 1 GB).
- **`Get Knowledge.cmd`** *(optional)* downloads a small model for smarter search in your own documents.

### 5. Set up private web search (SearXNG)

```powershell
mkdir $HOME\searxng
docker run -d --name searxng --restart unless-stopped `
  -p 127.0.0.1:8080:8080 -v "$HOME\searxng:/etc/searxng" searxng/searxng
```

Then open `%USERPROFILE%\searxng\settings.yml`, find `formats:` under `search:` and add `json`:

```yaml
search:
  formats:
    - html
    - json
```

Restart it with `docker restart searxng`.

### 6. Connect Google Calendar (optional)

1. In [Google Cloud Console](https://console.cloud.google.com/), create a project and enable the **Google Calendar API**.
2. Create an **OAuth client ID** of type **Desktop app** and download the JSON file.
3. Save it as `%USERPROFILE%\assistant-secrets\gcp-oauth.keys.json`.
4. Sign in once:

   ```powershell
   $env:GOOGLE_OAUTH_CREDENTIALS="$HOME\assistant-secrets\gcp-oauth.keys.json"
   $env:GOOGLE_CALENDAR_MCP_TOKEN_PATH="$HOME\assistant-secrets\tokens.json"
   npx.cmd -y @cocal/google-calendar-mcp@2.8.1 auth
   ```

5. Tip: press **Publish app** on the OAuth consent screen, or Google will ask you to sign in again every 7 days.

> ⚠️ Never upload the `assistant-secrets` folder anywhere. It holds your Google keys.

### 7. Start Chitragupt

- Double-click **`Make Shortcut.cmd`** once. It puts a **Chitragupt** icon on your Desktop and Start menu.
- Click the icon to start everything. Click the ⏻ button in the app (or **`Stop Chitragupt.cmd`**) to stop it all.

## Try saying

- *"What's the weather in Delhi today?"* (turn on 🌐 Web)
- *"Kal subah 7 baje yoga add karo, har din"* (turn on 📅 Calendar)
- *"Chrome kholo"* or *"close calculator"*
- *"Find my resume"*
- *"45 guna 12 kitna hota hai?"*
- *"Remember that my favourite colour is blue"*

## Project files

| File | What it does |
|---|---|
| `server.py` | The backend: talks to the brain, tools, voice and hearing |
| `hinglish.py` | Helps the voice read Hinglish (Hindi in English letters) correctly |
| `knowledge.py` | Reads your documents for the knowledge base |
| `web/` | The app window: `index.html`, `style.css`, `app.js`, `orb.js` (the sphere) |
| `Start Chitragupt.cmd` / `Stop Chitragupt.cmd` | Start and stop everything in one click |
| `test_phrasing.py` | Tests that the assistant understands many ways of saying things |

## What I learned

- Running AI models on a small 6 GB graphics card, and sharing it between the brain and speech recognition.
- Speech-to-text and text-to-speech, including making an English voice read Hinglish properly.
- Connecting an AI to real tools (calendar, apps, files) **safely**, with confirm steps and read-only rules.
- Designing for privacy from the very first step.
- Building a full app step by step, testing every version and fixing real bugs.

## Ideas for later

- Daily backup of chats and memory
- Google Tasks support
- An installer so setup takes one click

## Credits

Chitragupt stands on these great open-source projects. Thank you to everyone who builds them.

| Project | Used for | License |
|---|---|---|
| [Ollama](https://github.com/ollama/ollama) | Running the AI model locally | MIT |
| [Gemma 4](https://ai.google.dev/gemma) by Google | The brain | Apache 2.0 |
| [EmbeddingGemma](https://ai.google.dev/gemma) by Google | Knowledge-base search | Gemma Terms of Use |
| [faster-whisper](https://github.com/SYSTRAN/faster-whisper) / [Whisper](https://github.com/openai/whisper) | Hearing (speech to text) | MIT |
| [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) | Voice | Apache 2.0 |
| [kokoro-onnx](https://github.com/thewh1teagle/kokoro-onnx) | Running Kokoro on the laptop | MIT |
| [SearXNG](https://github.com/searxng/searxng) | Private web search | AGPL-3.0 |
| [google-calendar-mcp](https://github.com/nspady/google-calendar-mcp) | Google Calendar tool | MIT |
| [mcpo](https://github.com/open-webui/mcpo) | Connecting tools to the app | MIT |
| [Windows-MCP](https://github.com/CursorTouch/Windows-MCP) | App launcher | MIT |
| [FastAPI](https://github.com/fastapi/fastapi), [Uvicorn](https://github.com/encode/uvicorn), [HTTPX](https://github.com/encode/httpx) | Backend server | MIT / BSD-3 |
| [uv](https://github.com/astral-sh/uv) | Running Python and installing packages | MIT / Apache 2.0 |
| [pypdf](https://github.com/py-pdf/pypdf), [python-docx](https://github.com/python-openxml/python-docx), [python-pptx](https://github.com/scanny/python-pptx), [openpyxl](https://foss.heptapod.net/openpyxl/openpyxl), [olefile](https://github.com/decalage2/olefile), [Pillow](https://github.com/python-pillow/Pillow) | Reading documents and pictures | BSD / MIT / HPND |
| [Eczar font](https://github.com/rosettatype/eczar) | The चित्रgupt name tag | SIL Open Font License |

NVIDIA cuBLAS and cuDNN are downloaded separately during setup under NVIDIA's own license; they are not part of this repository.

This project was built with help from Claude, an AI assistant by Anthropic, which wrote much of the code while I designed, tested and directed every feature.

## License

The code in this repository is released under the [MIT License](LICENSE). The tools and models listed above keep their own licenses.
