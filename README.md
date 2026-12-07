# JARVIS

![JARVIS logo](./logo.png)

A desktop AI assistant with a chat interface, voice input and speech, and quick actions for everyday tasks.

## Features

- Chat with an AI assistant and hear replies spoken aloud through local Piper TTS. Jarvis keeps one voice model loaded and streams generated audio directly to sounddevice.
- Use your microphone for speech input.
- Open supported Windows apps, search the web, or find and play videos on YouTube.
- Ask for current weather by city.
- Generate files from a description and save them to your Desktop or a requested location.
- Change your name and speech rate.
- Choose Saqib's API or Pollinations for chat and file generation.
- Save and reopen named conversations; Jarvis names each chat from its first message.
- Use a configurable wake word while Jarvis is minimized. Say “Jarvis, find this” to capture the desktop and start a Google Lens search. Wake listening is on by default and can be turned off in **Settings**.
- Hear “Hello, I'm Jarvis. All systems operational.” when the app starts.
- Use keyboard shortcuts: `Ctrl+Enter` to send, `Ctrl+J` to toggle the microphone, and `Ctrl+L` to clear the chat. The default global microphone hotkey is `Ctrl+Alt+J`.

## Download

On the GitHub project page:

1. Select **Code**.
2. Select **Download ZIP**.
3. Extract the ZIP file to a folder on your computer.

Alternatively, clone the repository with Git:

```powershell
git clone https://github.com/<YOUR-USERNAME>/<REPOSITORY>.git
cd <REPOSITORY>
```

Replace `<YOUR-USERNAME>` and `<REPOSITORY>` with the GitHub account and repository name.

## Run from source (Windows)

Install Python and GitHub's downloaded source files, then open PowerShell in the extracted project folder. Create a virtual environment, install the dependencies, and start the app:

```powershell
py -3.13 -m venv .venv-piper
.\.venv-piper\Scripts\python.exe -m pip install --upgrade pip
.\.venv-piper\Scripts\python.exe -m pip install -r requirements.txt
.\.venv-piper\Scripts\python.exe jarvis.py
```

Use Python 3.13 for Piper's ONNX runtime. If the Python launcher is not available, create the environment with the Python 3.13 executable:

```powershell
python3.13 -m venv .venv-piper
```

Then run the remaining commands above. Keep the project files together, including `jarvis.py`, `logo.ico`, and `requirements.txt`.

## Configure the AI

Chat and file generation default to [Saqib's Free AI API](https://saqib-free-ai-api.vercel.app/), which accepts a JSON `text` field and returns a `response`. In **Settings**, choose **Pollinations** to use its OpenAI-compatible chat endpoint instead; enter a Pollinations API key and model. See the [Pollinations API documentation](https://gen.pollinations.ai/docs) for key and model details.

For reverse image and web search, add a SerpApi key in **Settings**. For audio or video search, add both SerpApi and Gemini keys. The Settings links open the provider key pages. These credentials are saved locally in `%APPDATA%\MiniJarvis\settings.json` on Windows; do not share the file.

## How to use

- Type a question or request in the message box and press **Enter** or select the send button.
- Say “Jarvis” followed by a request, or say the wake word and then your request within eight seconds. “Jarvis, find this” captures the screen for a visual search. The microphone button and `Ctrl+J` still start one-shot voice input; the default global shortcut is `Ctrl+Alt+J`.
- Try requests such as:
  - `What is the weather in Tokyo?`
  - `Search for beginner Python tutorials`
  - `Play jazz piano on YouTube`
  - `Open Calculator`
  - `Create a Python script named hello.py`
- Select **Attach** to choose media; the composer changes to **Search** and shows which provider will receive the file.
- Use **Settings** to select the chat provider, change your name and speech rate, add media-search keys, or configure the wake word.

Wake-word and voice recognition require microphone access and an internet connection; detected speech is sent to Google's speech-recognition service. Piper speech generation runs locally. The Piper voice model is downloaded once on first launch and cached in `%APPDATA%\MiniJarvis\piper-voices`; after that, speech output works offline. Chat and file generation use the provider selected in Settings. Screen and image searches upload the captured or selected image to SerpApi; weather lookups use Open-Meteo. Web searches and YouTube actions open in your browser. Opening desktop applications is supported on Windows.

## Product review and implementation plan

### Available now

- Weather requests return a visual card with the location, condition icon, temperature, feels-like temperature, humidity, wind, and Open-Meteo attribution. Ask `What is the weather in Tokyo?`.
- The interface uses a dark, neutral palette and can be resized within its desktop minimum size. Conversations and titles are saved locally in `%APPDATA%\MiniJarvis\conversations.json` on Windows.
- The desktop UI is a workspace layout with a minimal navigation rail, recent named conversations, a prominent animated assistant core, a welcome panel, and a separate composer.
- Chat and file generation can use either Saqib's API or Pollinations, selected in Settings. Pollinations requires the user's API key and model.
- Chat understands Hindi/Urdu written in Roman script and Hinglish code-switching, and follows the user's language and script when replying. Common Hinglish weather and web-search phrasing is also recognized by the quick actions.
- The original animated Jarvis core is restored and cached locally after its first download. A custom HUD ring moves with the real ready, listening, working, and error states; the listening state adds a restrained audio pulse.
- Piper TTS loads the selected voice into memory and reuses it. Ryan (`en_US-ryan-medium`) is the default English voice; Fasih (`ur_PK-fasih-medium`) is available for Urdu in Settings. Each response is synthesized locally in audio chunks and played through `sounddevice`; no per-response audio files are written. Voice models are downloaded once to the local application data folder when first selected. See the [Piper voice licensing guide](https://github.com/OHF-Voice/piper1-gpl/blob/main/docs/COMMERCIAL_USE.md) for voice-specific license details.
- Conversations can be deleted from the recent conversation list with the adjacent × control. Message cards resize and wrap to the available window width, and common Markdown emphasis markers are removed from assistant replies so literal `**` characters are not shown.
- Wake-word listening can continue while the window is minimized. It recognizes detected speech phrases through Google's speech-recognition service. Saying the wake word with a screen-search request captures all connected displays and sends the temporary image to SerpApi for Google Lens; the screenshot file is removed after the search finishes.
- Add an image, audio, or video file from the message composer and choose **Search**. Images use Google Lens visual matches. Audio and video are analyzed by Gemini, then their summaries become Google web searches. The results show the provider path and links.

For media search, add a [SerpApi key](https://serpapi.com/manage-api-key) for Google Lens and web results, and a [Gemini API key](https://aistudio.google.com/apikey) for audio/video analysis. Image uploads are prepared as JPEGs under SerpApi's 500 KB limit. Media files are limited to 100 MB. Jarvis asks Gemini to delete its temporary media upload after analysis; Google's Files API otherwise retains uploaded files for up to 48 hours. SerpApi's image reference expires after 10 minutes. See [SerpApi Image API](https://serpapi.com/image-api), [SerpApi Google Lens upload](https://serpapi.com/google-lens-upload-an-image), and [Gemini Files API](https://ai.google.dev/gemini-api/docs/files).

Audio and video search finds related pages from Gemini's transcript or content summary. It does not currently perform audio fingerprint identification or reverse-search video keyframes, so results may be related rather than exact matches. Selecting **Search** sends the selected file to the listed provider or providers; remove the attachment to cancel before sending.

### Prioritized next steps

1. **Make the interface responsive across devices.** Replace the single-machine Tkinter UI with a responsive web client (or a web UI hosted locally for desktop, with an optional authenticated hosted mode). Define shared spacing, type, colors, keyboard focus, loading, empty, error, and offline states. Add conversation search and management, message actions, attachment previews, and mobile layouts. Keep the desktop controls available through a desktop shell.
2. **Add trustworthy multi-step task runs.** Introduce a task planner that turns a request into visible steps, validates inputs, runs supported tools one at a time, and reports what completed or failed. Require confirmation before sending, deleting, purchasing, or changing system settings. Add cancellation, timeouts, retries for safe reads, and a run history. Never execute model-generated shell or Python directly; expose narrow allowlisted actions.
3. **Improve media search matching.** Add exact audio fingerprint identification, optional video keyframe reverse search, result deduplication, confidence cues, and stronger content safety. The first version uses Gemini analysis plus web search for audio/video, which finds related pages rather than guaranteeing an exact source match.
4. **Strengthen privacy and reliability.** Store secrets in Windows Credential Manager (and OS keychains on other platforms), not plain settings JSON. Keep uploads in temporary storage, delete them after processing by default, encrypt any persisted task history, and make retention controls visible. Add API timeouts, rate limits, bounded file sizes/durations, MIME sniffing, malware scanning for hosted uploads, structured logs with secrets and personal content redacted, and a clear provider outage state.
5. **Make answers easier to verify.** Add citations for web-derived answers, timestamps/time zones for live data, uncertainty labels, and a source/details view. Use Open-Meteo attribution and show the observation/update time. Let users correct ambiguous locations before fetching weather.

### External services, access, and infrastructure

The weather card uses the public Open-Meteo endpoints without a key. Image and web search use SerpApi and require a SerpApi key. Google Lens image uploads must be JPG, PNG, or WebP and are limited to 500 KB; Jarvis compresses the selected image before upload. Audio/video analysis uses Gemini and requires a Gemini API key plus the `google-genai` package. Gemini's Files API supports uploaded audio and video; Jarvis deletes the temporary file after analysis when the provider accepts the delete request. These providers can incur usage charges and receive the selected media. The desktop UI displays that disclosure before search starts. Internet access is required. No hosted backend, cloud storage, or FFmpeg is used by this implementation.

### Product and architecture risks to address

- The current desktop app is Windows-first; the older `JARVIS/web` page is not the interface launched by the main `jarvis.py` entry point. Cross-device support requires choosing and shipping one maintained client architecture.
- The current assistant can start only one request at a time. Media search shows stage progress, but other long tasks still need a visible plan, cancellation, and safe recovery.
- The legacy `JARVIS/Backend/Automation.py` path describes executing generated code. Do not expose that path to users until it is replaced with constrained actions, isolated execution, and explicit approval for consequential operations.
- Settings currently include an API key in a local JSON file. Move secrets to the operating system's credential store and add a key deletion/rotation flow.
- Weather requests currently use the first geocoding match. Ask the user to choose when a city name is ambiguous, and display the timezone and update time.

## Troubleshooting

- **AI requests do not work:** Check your internet connection and the availability of [Saqib's Free AI API](https://saqib-free-ai-api.vercel.app/).
- **`No module named speech_recognition`:** Use the Python 3.13 virtual environment: `\.venv-piper\Scripts\python.exe -m pip install -r requirements.txt`, then `\.venv-piper\Scripts\python.exe jarvis.py`. Running plain `python jarvis.py` may use a different Python installation.
- **Voice input does not work:** Check that a microphone is connected, allow microphone access in Windows privacy settings, and verify that the correct input device is selected.
- **No speech output:** Allow the first launch to download the Piper voice model, check your Windows audio output, and confirm that Piper and sounddevice installed in the same Python environment as Jarvis.
- **A desktop app does not open:** Desktop application launching is Windows-only; some applications may not be installed or available through the Start Menu.
- **A file already exists:** JARVIS does not overwrite existing files. Choose a different filename or move the existing file first.

## Build a Windows executable

Run `build_exe.bat` from the project folder. It creates or reuses the Python 3.13 `.venv-piper` environment, installs PyInstaller and the app dependencies into that environment, and builds `dist\jarvis.exe` using `jarvis.spec`. The spec explicitly bundles Piper, ONNX Runtime, sounddevice's PortAudio library, and `logo.ico` for the EXE and window icon. The selected Piper voice model is still downloaded to `%APPDATA%\MiniJarvis\piper-voices` on first use, so that first run needs internet access.

Do not build with a system `python` that does not have the Jarvis dependencies installed. The build script selects `.venv-piper\Scripts\python.exe` to prevent PyInstaller from creating an executable without Piper.

## Requirements

- Windows for desktop application launching and the documented shortcuts.
- Python installed and available from PowerShell as `py` or `python`.
- An internet connection for AI, speech recognition, weather, and web actions.
- Internet access to reach Saqib's Free AI API for chat and file generation.

Python dependencies are listed in [`requirements.txt`](./requirements.txt).
