# User Manual

## Voice Assistant

**Wake Words:** Okay Nabu (default), Hey Jarvis, Alexa, Hey Luna

**Stop Word:** Stop

**Continuous Conversation:** Enable via switch in Home Assistant to keep talking without repeating wake word.

## Face Tracking

- YOLO-based face detection
- Head follows detected face
- Body follows head when turned far
- Adaptive frame rate: 15fps active, 2fps idle

## Gesture Detection

| Gesture | Response |
|---------|----------|
| like | Cheerful emotion |
| dislike | Sad emotion |
| ok | Nod animation |
| peace | Enthusiastic emotion |
| stop | Stop speaking |
| call | Start listening |
| palm | Pause motion |
| fist | Rage emotion |

## Audio Controls

| Feature | Range |
|---------|-------|
| Speaker Volume | 0-100% |
| Microphone Volume | 0-100% |
| AGC Max Gain | 0-40dB |
| Noise Suppression | 0-100% |

## Sleep Mode

- **Sleep:** Press "Go to Sleep" button - robot relaxes motors, pauses voice detection
- **Wake:** Press "Wake Up" button or say wake word

## Ports

- ESPHome: 6053
- Camera (MJPEG): 8081

## 3D Visualization

Install Lovelace card from [ha-reachy-mini](https://github.com/Desmond-Dong/ha-reachy-mini)