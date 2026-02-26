# User Manual

## Voice Assistant

### Wake Word Detection
Say "Okay Nabu" to activate the voice assistant. The robot processes wake words locally, no cloud required.

**Supported Wake Words:**
| Wake Word | Description |
|-----------|-------------|
| Okay Nabu | Default, recommended |
| Hey Jarvis | Alternative |
| Alexa | Alternative |
| Hey Luna | Alternative |
| Stop | End conversation |

### Conversation Modes
- **Single-turn**: Say wake word, then speak your request
- **Continuous**: Enable "Continuous Conversation" switch to keep talking without repeating wake word

### Speech Processing
- **STT (Speech-to-Text)**: Uses Home Assistant's configured STT engine
- **TTS (Text-to-Speech)**: Uses Home Assistant's configured TTS engine

## Face Tracking

YOLO-based face detection with intelligent following behavior:
- Head follows detected face
- Body follows head when turned far
- Adaptive frame rate: 15fps active, 2fps idle

## Gesture Detection

Detected gestures and robot responses:

| Gesture | Response |
|---------|----------|
| like (thumbs up) | Cheerful emotion |
| dislike (thumbs down) | Sad emotion |
| ok | Nod animation |
| peace | Enthusiastic emotion |
| stop | Stop speaking |
| call | Start listening |
| palm | Pause motion |
| fist | Rage emotion |
| one/two/three/four | Send HA event |

## Emotion Responses

The robot can play 35 different emotions:

**Basic Emotions:**
Happy, Sad, Angry, Fear, Surprise, Disgust

**Extended Emotions:**
Laughing, Loving, Proud, Grateful, Enthusiastic, Curious, Amazed, Shy, Confused, Thoughtful, Anxious, Scared, Frustrated, Irritated, Furious, Contempt, Bored, Tired, Exhausted, Lonely, Downcast, Resigned, Uncertain, Uncomfortable

## Audio Features

| Feature | Range | Description |
|---------|-------|-------------|
| Speaker Volume | 0-100% | Output volume |
| Microphone Volume | 0-100% | Mic gain |
| AGC Max Gain | 0-40dB | Auto gain control |
| Noise Suppression | 0-100% | Noise reduction |

## DOA (Direction of Arrival)

- Detects sound source direction
- Robot turns toward sound on wake word
- Can be enabled/disabled via switch

## Sleep Mode

### Enter Sleep
- Press "Go to Sleep" button in Home Assistant
- Robot relaxes motors, stops camera, pauses voice detection

### Wake Up
- Press "Wake Up" button in Home Assistant
- Or say the wake word
- Robot resumes all functions

## Home Assistant Entities

See [[Configuration|Configuration]] for complete entity list.

## Camera

Live MJPEG stream available on port 8081.

## 3D Visualization

Install the custom Lovelace card from [ha-reachy-mini](https://github.com/Desmond-Dong/ha-reachy-mini) for real-time 3D robot visualization.
