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
source /venvs/apps_venv/bin/activate
pip install git+https://github.com/ha-china/Reachy_Mini_For_Home_Assistant.git
```

中国用户：
```bash
pip install git+https://ghproxy.net/https://github.com/ha-china/Reachy_Mini_For_Home_Assistant.git -i https://pypi.tuna.tsinghua.edu.cn/simple
```

## Requirements

- Reachy Mini robot with ReSpeaker XVF3800 microphone
- Home Assistant 2024.1 or later
- ESPHome integration enabled

## Wake Words

Okay Nabu (default), Hey Jarvis, Alexa, Hey Luna, Stop

## Connect to Home Assistant

Auto-discovered via mDNS, or manually add ESPHome integration with robot IP:6053

## Wiki Pages

- [[Troubleshooting|Troubleshooting]] - Common issues

---

*Reachy Mini Voice Assistant v0.9.9*