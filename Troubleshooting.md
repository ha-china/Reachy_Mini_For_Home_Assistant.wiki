# Troubleshooting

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

## No audio output

- Check Speaker Volume > 0
- Verify TTS configured in Home Assistant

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