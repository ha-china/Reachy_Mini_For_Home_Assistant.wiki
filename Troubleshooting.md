# Troubleshooting

## Installation Issues

### LFS files not downloaded (pointer files instead of model files)

**Symptom:** Error message "The model is not a valid Flatbuffer buffer"

**Solution:** 
```bash
git lfs install
git lfs pull
```

Or clone with LFS:
```bash
git clone https://github.com/ha-china/Reachy_Mini_For_Home_Assistant.git
cd Reachy_Mini_For_Home_Assistant
git lfs pull
pip install . --force
```

**Note:** `pip install git+...` does NOT download LFS files automatically.

## Voice Assistant Issues

### Not responding to wake word

| Check | Solution |
|-------|----------|
| AGC too low | Increase AGC Max Gain (try 30-40dB) |
| Background noise | Reduce noise, or increase Noise Suppression |
| Microphone volume | Check Microphone Volume is not 0 |
| Wake word model | Verify .tflite files are valid (not pointer files) |

### No audio output

| Check | Solution |
|-------|----------|
| Speaker Volume | Verify Speaker Volume > 0 |
| TTS engine | Check TTS is configured in Home Assistant |
| Audio backend | Verify GStreamer is working |

### Connection Issues

| Problem | Solution |
|---------|----------|
| Can't connect to HA | Verify same network, check port 6053 |
| Not auto-discovered | Check mDNS is working, try manual setup |
| Connection drops | Check WiFi signal strength |

## Vision Issues

### Face tracking not working

| Check | Solution |
|-------|----------|
| Lighting | Ensure adequate lighting |
| Face visible | Check Face Detected binary sensor |
| Camera | Verify camera stream on port 8081 |
| Models | Verify .onnx and .pt files are valid |

### Gesture detection not working

| Check | Solution |
|-------|----------|
| Lighting | Good lighting required |
| Hand visible | Face camera directly, show hand clearly |
| Confidence | Check Gesture Confidence sensor |

## Motor Issues

### Motors not responding

| Check | Solution |
|-------|----------|
| Motors Enabled | Check Motors Enabled switch is ON |
| Sleep mode | Robot may be in sleep mode |
| Motor controller | Verify motor controller version >= 1.5.5 |

### Robot moves erratically

| Check | Solution |
|-------|----------|
| DOA tracking | May be reacting to noise, disable if needed |
| Face tracking | Multiple faces can cause confusion |

## Performance Issues

### High CPU/Memory usage

| Check | Solution |
|-------|----------|
| Frame rate | Reduce camera frame rate if needed |
| Models | Larger models use more resources |
| Background apps | Close unnecessary applications |

### App crashes

| Check | Solution |
|-------|----------|
| Logs | Check journalctl for errors |
| Memory | Check Memory Percent sensor |
| Dependencies | Verify all dependencies installed |

## Getting Help

1. Check the logs: `journalctl -u reachy-mini -f`
2. Check Home Assistant logs
3. Open an issue on [GitHub](https://github.com/ha-china/Reachy_Mini_For_Home_Assistant/issues)
