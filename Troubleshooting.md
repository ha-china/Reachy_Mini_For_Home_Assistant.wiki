# Troubleshooting

> [!WARNING]
> **本 Wiki 页面由 AI 生成/维护（AI-generated）。**
> 排障前请确认你使用的版本与本页描述一致。

## LFS files not downloaded (model files invalid)

**Error:** `The model is not a valid Flatbuffer buffer`

**Fix:** Clone with LFS, don't use `pip install git+...`
```bash
git lfs install
git clone https://github.com/ha-china/Reachy_Mini_For_Home_Assistant.git
cd Reachy_Mini_For_Home_Assistant
git lfs pull
```

## Not responding to wake word

- Increase AGC Max Gain (try 30-40dB)
- Reduce background noise
- Check Microphone Volume > 0

## Audio startup failed (OpenAL fallback / no mic input)

Symptoms:

- Logs contain `Could not open device` or `gstopenalsrc`
- Wake word never triggers because microphone capture is unavailable

Checks:

- Ensure Reachy audio routing (`~/.asoundrc`) is present and valid
- Restart app after robot daemon is healthy
- Verify `backend_ready` and microphone entities update normally

## No audio output

- Check Speaker Volume > 0
- Verify TTS configured in Home Assistant

## Gesture/face causes high load

- Keep `face_tracking_enabled` and `gesture_detection_enabled` OFF by default
- Enable one at a time for testing
- Use `camera_disabled` switch when camera processing is unnecessary

## TTS format diversity from Home Assistant

- Different HA TTS providers may return different audio formats
- Current project default is stable URL/file playback path
- Streaming TTS path is intentionally postponed in current release

## Can't connect to Home Assistant

- Verify same network
- Check port 6053 accessible
- Try manual setup: Settings → Devices & Services → ESPHome

## Face tracking not working

- Ensure adequate lighting
- Check Face Detected binary sensor
- Verify camera stream on port 8081

## App crashes on startup

- Check PyTorch version: `python -c "import torch; print(torch.__version__)"`
- Should be 2.5.1 for CPU compatibility

## Head position not centered after restart

Fixed in latest version. Update package.

## Idle antenna jitter/noise

- Current behavior disables antenna torque in `IDLE`
- If behavior seems wrong after hot-restart, sleep/wake once to re-sync state
