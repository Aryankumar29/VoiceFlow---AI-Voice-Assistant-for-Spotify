# 🎙️ VoiceFlow — AI Voice Assistant for Spotify

A custom-built, self-hosted voice assistant that controls Spotify playback using natural voice commands. Think of it as your own mini Alexa — powered by OpenAI Whisper, Porcupine wake word detection, and the Spotify Web API.

![Python](https://img.shields.io/badge/Python-3.11+-blue?logo=python)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi)
![Whisper](https://img.shields.io/badge/Whisper-large--v3-orange)
![Spotify](https://img.shields.io/badge/Spotify-Web%20API-1DB954?logo=spotify)
![License](https://img.shields.io/badge/License-MIT-green)

## ✨ Features

- **Wake Word Activation** — Say "Computer" (or custom wake word) to activate
- **Multilingual Support** — Handles English and Hindi/Hinglish song names
- **Spotify Control** — Play any song/artist, pause, resume, volume up/down
- **Self-Hosted** — Runs on your own VPS, no third-party cloud STT dependency
- **Low Latency** — Client-server architecture optimized for real-time response

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                   LAPTOP (Client)                        │
│                                                          │
│  [Microphone] → [Porcupine Wake Word] → "Computer"      │
│       ↓                                                  │
│  [pyttsx3] → "Yes, Aryan"                               │
│       ↓                                                  │
│  [PyAudio] → Records 10s command → command.wav           │
│       ↓                                                  │
│  [HTTP POST] ──────────────────────────────┐             │
└────────────────────────────────────────────┼─────────────┘
                                             │
                                             ▼
┌─────────────────────────────────────────────────────────┐
│                    VPS (Server)                           │
│                                                          │
│  [Faster-Whisper] → "play kesariya"                      │
│       ↓                                                  │
│  [Intent Parser] → {action: PLAY, query: "kesariya"}     │
│       ↓                                                  │
│  [Spotify Web API] → Plays 'Kesariya' by Arijit Singh   │
│       ↓                                                  │
│  [JSON Response] ──────────────────────────┐             │
└────────────────────────────────────────────┼─────────────┘
                                             │
                                             ▼
┌─────────────────────────────────────────────────────────┐
│  [pyttsx3] → "Playing Kesariya by Arijit Singh"         │
└─────────────────────────────────────────────────────────┘
```

## 📋 Prerequisites

- **Spotify Premium** account
- **Spotify Developer App** ([developer.spotify.com](https://developer.spotify.com/dashboard))
- **Picovoice Account** (free) ([console.picovoice.ai](https://console.picovoice.ai/))
- **VPS** with 4GB+ RAM running Ubuntu (for server)
- **Windows Laptop** with microphone (for client)

## 🚀 Quick Start

### 1. Clone the repo

```bash
git clone https://github.com/YOUR_USERNAME/voiceflow.git
cd voiceflow
```

### 2. Set up the server (VPS)

```bash
cd server
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Configure credentials
cp .env.example .env
# Edit .env with your Spotify credentials

# First run (do this locally to complete OAuth):
python main.py
# Copy the generated .spotify_cache to your VPS

# On VPS — run in background:
nohup python main.py > server.log 2>&1 &
```

### 3. Set up the client (Windows Laptop)

```bash
cd client
pip install -r requirements.txt

# Configure credentials
cp .env.example .env
# Edit .env with your Picovoice key and VPS IP

# Run
python main.py
```

### 4. Use it!

1. Say **"Computer"** → hear **"Yes, Aryan"**
2. Say **"Play Kesariya"** → Spotify starts playing
3. Say **"Computer"** → **"Pause"** → music stops

## 🎤 Supported Commands

| Action | English | Hindi/Hinglish |
|--------|---------|----------------|
| **Play** | "play \<song/artist\>" | "baja", "bajao", "chalao", "sunao" |
| **Pause** | "pause", "stop" | "ruko", "rok do", "band karo" |
| **Resume** | "resume", "continue" | "chalu karo", "fir se chala" |
| **Volume Up** | "volume up", "louder" | "awaz badha", "volume badha" |
| **Volume Down** | "volume down", "softer" | "awaz kam", "volume kam", "dhime" |

## 📁 Project Structure

```
voiceflow/
├── server/
│   ├── main.py              # FastAPI server (STT + parser + Spotify)
│   ├── requirements.txt
│   ├── .env.example          # Template for credentials
│   └── .spotify_cache        # OAuth token (auto-generated, git-ignored)
├── client/
│   ├── main.py              # Wake word + audio capture + TTS
│   ├── requirements.txt
│   └── .env.example          # Template for credentials
├── tests/
│   ├── test_spotify.py      # Spotify connection test
│   ├── test_pipeline.py     # Full pipeline debug test
│   ├── list_devices.py      # Audio device lister
│   └── mic_test.py          # Microphone recording test
├── docs/
│   └── Apple_Assistant_Documentation.pdf
├── .gitignore
├── LICENSE
└── README.md
```

## ⚙️ Configuration

### Server (`server/.env`)

| Variable | Description |
|----------|-------------|
| `SPOTIFY_CLIENT_ID` | Spotify app Client ID |
| `SPOTIFY_CLIENT_SECRET` | Spotify app Client Secret |
| `SPOTIFY_REDIRECT_URI` | `http://127.0.0.1:8888/callback` |
| `WHISPER_MODEL` | `medium` (default) or `large-v3`, `base.en`, etc. |

### Client (`client/.env`)

| Variable | Description |
|----------|-------------|
| `PICOVOICE_ACCESS_KEY` | Free key from console.picovoice.ai |
| `SERVER_URL` | `http://YOUR_VPS_IP:8000` |
| `WAKE_WORD_KEYWORD` | `computer` or path to custom `.ppn` file |
| `USER_NAME` | Name spoken in acknowledgment (default: Aryan) |

## 🔧 Whisper Model Selection

| Model | RAM | Speed (CPU) | Multilingual | Best For |
|-------|-----|-------------|-------------|----------|
| `tiny.en` | ~0.5 GB | ~0.5s | No | Ultra-fast, English only |
| `base.en` | ~1 GB | ~1s | No | Fast, English only |
| `small` | ~2 GB | ~2-3s | Yes | Budget VPS |
| `medium` | ~3 GB | ~5-8s | Yes | **Recommended (4GB VPS)** |
| `large-v3` | ~5 GB | ~8-15s | Yes | Best accuracy (8GB+ VPS) |

## 🐛 Troubleshooting

| Problem | Solution |
|---------|----------|
| No audio captured | Run `tests/list_devices.py`, update `DEVICE_INDEX` |
| Hindi script in transcript | Add `language="en"` to `whisper_model.transcribe()` |
| "No active device" | Open Spotify on phone/laptop/browser |
| Server timeout | Switch to `medium` model or increase client timeout |
| OAuth error on VPS | Run auth locally first, copy `.spotify_cache` to VPS |

## 🚧 Future Improvements

- [ ] Custom "Apple" wake word via Picovoice training
- [ ] Voice Activity Detection (auto-stop recording on silence)
- [ ] Additional commands: skip, shuffle, play playlist, "what's playing?"
- [ ] WebSocket streaming for lower latency
- [ ] GPU acceleration for Whisper inference
- [ ] LLM-powered intent parsing (Claude Haiku) for smarter song matching
- [ ] systemd service for auto-restart on VPS
- [ ] API key authentication + HTTPS

## 🛠️ Tech Stack

- **Wake Word**: Porcupine (Picovoice)
- **Audio Capture**: PyAudio + PvRecorder
- **Speech-to-Text**: OpenAI Whisper (faster-whisper)
- **API Framework**: FastAPI + Uvicorn
- **Music Control**: Spotify Web API (Spotipy)
- **TTS**: pyttsx3 (offline)

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

**Built with ❤️ by Aryan | February 2026**
