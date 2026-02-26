# Reachy Mini for Home Assistant

Deep integration of Reachy Mini robot with Home Assistant, providing voice assistant, face tracking, gesture detection, and more.

## Features

- 🎤 **Voice Assistant** - Wake word detection with "Okay Nabu", STT/TTS via Home Assistant
- 👀 **Face Tracking** - YOLO-based face detection with head/body following
- ✋ **Gesture Detection** - Recognizes 10+ hand gestures with robot responses
- 😊 **35 Emotions** - Rich emotional expressions
- 🔊 **Multi-Room Audio** - Sendspin support for synchronized playback
- 📍 **DOA Tracking** - Turns toward sound source on wake word

## Quick Start

### Installation

```bash
git lfs install
git clone https://github.com/ha-china/Reachy_Mini_For_Home_Assistant.git
cd Reachy_Mini_For_Home_Assistant
pip install . --force
```

### Requirements

- Reachy Mini robot with ReSpeaker XVF3800 microphone
- Home Assistant 2024.1 or later
- ESPHome integration enabled

## Wiki Pages

- [[Installation Guide|Installation]] - Detailed installation instructions
- [[User Manual|User-Manual]] - Complete feature documentation
- [[Configuration|Configuration]] - Configuration options
- [[Troubleshooting|Troubleshooting]] - Common issues and solutions

## Supported Wake Words

| Wake Word | Description |
|-----------|-------------|
| Okay Nabu | Default wake word |
| Hey Jarvis | Alternative |
| Alexa | Alternative |
| Hey Luna | Alternative |
| Stop | Stop conversation |

## Home Assistant Integration

The robot connects via ESPHome protocol on port 6053. Home Assistant will auto-discover the device via mDNS.

## Links

- [GitHub Repository](https://github.com/ha-china/Reachy_Mini_For_Home_Assistant)
- [3D Visualization Card](https://github.com/Desmond-Dong/ha-reachy-mini)

---

*Reachy Mini Voice Assistant v0.9.9*