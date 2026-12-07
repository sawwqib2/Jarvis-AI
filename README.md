# 🤖 JARVIS

![JARVIS Logo](./logo.png)

### Your Personal AI Assistant

JARVIS is a Windows desktop AI assistant built with Python. It combines AI conversations, voice interaction, speech recognition, desktop automation, and useful everyday tools in one application.

Talk to JARVIS, give it commands, automate tasks, and get things done.

---

## ✨ Features

- **AI Conversations** — Chat with an AI assistant and hear responses spoken aloud.
- **Natural Voice** — Microphone input with speech recognition and spoken replies.
- **Piper TTS** — Local text-to-speech using a persistent voice model, with audio streamed through `sounddevice`.
- **Windows Automation** — Open supported Windows applications using voice or text commands.
- **Web Search** — Search the web directly from JARVIS.
- **YouTube Integration** — Find and play YouTube videos.
- **Weather** — Get current weather information for any city.
- **File Generation** — Generate files from descriptions and save them to your Desktop or a custom location.
- **Multiple AI Providers** — Choose between Saqib's API and Pollinations AI.
- **Chat History** — Save and reopen named conversations. JARVIS automatically names chats based on their first message.
- **Wake Word Detection** — Use a configurable wake word while JARVIS is minimized.
- **Google Lens** — Say "Jarvis, find this" to capture your desktop and start a Google Lens search.
- **Custom Settings** — Change your name, speech rate, and other preferences.
- **Startup Greeting** — Hear "Hello, I'm Jarvis. All systems operational." when the application starts.

## 🎙️ Voice Commands

JARVIS supports wake-word activation while minimized.

Example:

```text
Jarvis, find this
```

JARVIS captures the desktop and starts a Google Lens search.

Wake listening is enabled by default. You can disable it anytime from **Settings**.

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl + Enter` | Send message |
| `Ctrl + J` | Toggle microphone |
| `Ctrl + L` | Clear chat |
| `Ctrl + Alt + J` | Global microphone hotkey |

The global microphone shortcut works outside the application window.

---

## 📥 Download

### Option 1: Download ZIP

1. Open the [JARVIS GitHub Repository](https://github.com/sawwqib2/Jarvis-AI).
2. Click the **Code** button.
3. Select **Download ZIP**.
4. Extract the downloaded ZIP file.
5. Follow the installation instructions below.

### Option 2: Clone with Git

```powershell
git clone https://github.com/sawwqib2s/Jarvis-AI.git
cd Jarvis-AI
```

---

## ⚙️ Installation (Windows)

### Requirements

- Windows 10 or Windows 11
- Python 3.13
- Microphone (for voice input)
- Internet connection
- API key from a supported AI provider

### 1. Create a virtual environment

```powershell
py -3.13 -m venv .venv
.venv/Scripts/Activate

```

### 2. Install dependencies

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 3. Launch JARVIS

```powershell
python jarvis.py
```
### 4. Turn Into Exe
```
python -m PyInstaller --noconfirm --clean --onefile --windowed --name JARVIS --icon=logo.ico --collect-all piper --collect-all sounddevice jarvis.py
```
---

## 🔑 API Configuration

JARVIS supports two AI providers:

- Saqib's API
- Pollinations AI

You can select your preferred provider in the application settings.

### Pollinations AI API Key

To use Pollinations AI, you need your own API key.

**How to get your API key:**

1. Visit [Pollinations AI](https://pollinations.ai/).
2. Sign in to your account.
3. Open the [API Keys Dashboard](https://enter.pollinations.ai/keys).
4. Create a new **Secret Key**.
5. Configure its permissions, budget, and expiration.
6. Copy your API key and add it to JARVIS.

Your secret key starts with `sk_`.

**Important:**
- Keep your API key private.
- Never share your key publicly.
- Never commit your API key to GitHub.
- API usage may consume your available balance depending on the selected models and key budget.

Official documentation: [Pollinations API Docs](https://gen.pollinations.ai/docs).

---

## 🛠️ Built With

- Python
- Piper TTS
- Speech Recognition
- SoundDevice
- AI APIs
- Windows Automation

---

## 🔒 Privacy & Security

- Piper TTS runs locally on your computer.
- AI requests are sent to the provider selected in your settings.
- API keys should be kept private.
- Voice and API functionality may require an internet connection depending on the service.

---

## 👨‍💻 Developer

**Saqib**

- GitHub: [@sawwqibcodes](https://github.com/sawwqibcodes)
- Telegram: [@sawwqibcodes](https://t.me/sawwqibcodes)

---

## ⭐ Support

If you find JARVIS useful, consider giving this repository a ⭐ on GitHub.

Your support helps motivate more open-source projects!

---

<p align="center">
  JARVIS — Your command. Its intelligence. 🤖
</p>
