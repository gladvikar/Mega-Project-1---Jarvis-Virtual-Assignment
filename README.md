# Mega-Project-1---Jarvis-Virtual-Assignment

# Jarvis Virtual Assistant

A Python-based voice-activated virtual assistant inspired by Jarvis that listens for the wake word `"Jarvis"`, executes voice commands, plays music, reads news headlines, and answers general questions using OpenAI.

## Project Description

The program continuously listens through the microphone with ambient noise adjustment. When it detects the wake word **`Jarvis`**, it replies `"Yes"` and listens for your next voice command.

Supported voice commands:

- 🌐 **Open Websites** — `"open google"`, `"open facebook"`, `"open youtube"`, `"open linkedin"`
- 🎵 **Play Music** — `"play <song>"` (opens the matching link from `musicLibrary.py`)
- 📰 **Read News** — say `"news"` to fetch and read article headlines aloud
- 🤖 **AI Responses** — any other command is sent to OpenAI (`gpt-3.5-turbo`) and spoken back

## Project Files

- `main.py` — Main assistant loop, speech recognition, text-to-speech, and command handler
- `musicLibrary.py` — Dictionary mapping song names to URLs
- `client.py` — Standalone OpenAI client test file

## Libraries Used

- `speech_recognition` — Wake word and command recognition (via Google Speech Recognition)
- `gTTS` & `pygame` — Text-to-speech generation (`temp.mp3`) and playback
- `pyttsx3` — Alternate offline text-to-speech engine (`speak_old`)
- `webbrowser` — Opening websites and music links
- `requests` — Fetching news headlines as JSON
- `openai` — Generating short assistant replies with `gpt-3.5-turbo`
- `os` & `time` — Removing temporary audio files and adding response delay

## How to Run

1. Make sure Python 3 and a working microphone are available.
2. Install the required packages:

```bash
pip install SpeechRecognition pyttsx3 requests openai gTTS pygame PyAudio
```

3. Add your own **OpenAI API key** in `aiProcess()` and your **News API key/URL** in `newsapi` / `requests.get(...)` (do not commit real keys to GitHub).
4. Run the assistant:

```bash
python main.py
```

## Example Flow

```text
🎤 Adjusting noise...
🎧 Say 'Jarvis'...
Heard: Jarvis
🎧 Listening for command...
Command: open youtube
```

## Concepts Used

- Speech-to-text and text-to-speech integration
- REST API requests and JSON parsing
- OpenAI Chat Completions API
- Functions, conditionals, and infinite loops (`while True`)
- Exception handling (`UnknownValueError`, `WaitTimeoutError`, `Exception`)
- Module imports (`musicLibrary`) and file cleanup (`os.remove`)
