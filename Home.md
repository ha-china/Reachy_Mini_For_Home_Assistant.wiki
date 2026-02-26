# Reachy Mini for Home Assistant

Deep integration of Reachy Mini robot with Home Assistant.

## Features

- 🎤 Voice Assistant - Wake word detection, STT/TTS via Home Assistant
- 👀 Face Tracking - YOLO-based face detection
- ✋ Gesture Detection - 10+ hand gestures with robot responses
- 😊 35 Emotions - Rich emotional expressions
- 🔊 Multi-Room Audio - Sendspin support

## Installation

```bash
git lfs install
git clone https://github.com/ha-china/Reachy_Mini_For_Home_Assistant.git
cd Reachy_Mini_For_Home_Assistant
source /venvs/apps_venv/bin/activate
pip install . --force
```

## Requirements

- Reachy Mini robot with ReSpeaker XVF3800 microphone
- Home Assistant 2024.1 or later
- ESPHome integration enabled

## Wake Words

Okay Nabu (default), Hey Jarvis, Alexa, Hey Luna, Stop

## Home Assistant Integration

Connects via ESPHome protocol on port 6053. Auto-discovered via mDNS.

## Wiki Pages

- [[Troubleshooting|Troubleshooting]] - Common issues and solutions

---

*Reachy Mini Voice Assistant v0.9.9*
