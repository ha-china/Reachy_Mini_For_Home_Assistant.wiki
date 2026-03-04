# Troubleshooting

> [!WARNING]
> **This wiki is AI-generated and AI-maintained. / 本 Wiki 由 AI 生成并维护。**
> Confirm your running version first. 排障前请先确认版本。

## Quick guide / 快速说明

- EN: This page covers practical fixes for current v1.0.0 behavior.
- 中文：本页针对 v1.0.0 当前行为给出实用排障步骤。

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

中文建议：

- 提高 AGC Max Gain（建议 30-40dB）
- 降低环境噪声
- 检查麦克风音量是否大于 0

## Audio startup failed (OpenAL fallback / no mic input)

Symptoms:

- Logs contain `Could not open device` or `gstopenalsrc`
- Wake word never triggers because microphone capture is unavailable

Checks:

- Ensure Reachy audio routing (`~/.asoundrc`) is present and valid
- Restart app after robot daemon is healthy
- Verify `backend_ready` and microphone entities update normally

中文检查项：

- 确认 `~/.asoundrc` 存在且内容正确
- 在 daemon 健康后重启应用
- 确认 `backend_ready` 与麦克风相关实体在刷新

## No audio output

- Check Speaker Volume > 0
- Verify TTS configured in Home Assistant

中文建议：

- 检查扬声器音量是否大于 0
- 确认 Home Assistant 已配置可用 TTS 引擎

## Gesture/face causes high load

- Keep `face_tracking_enabled` and `gesture_detection_enabled` OFF by default
- Enable one at a time for testing
- Use `camera_disabled` switch when camera processing is unnecessary

中文建议：

- 默认关闭 `face_tracking_enabled` 和 `gesture_detection_enabled`
- 一次只打开一个功能进行测试
- 不需要视觉时开启 `camera_disabled`

## TTS format diversity from Home Assistant

- Different HA TTS providers may return different audio formats
- Current project default is stable URL/file playback path
- Streaming TTS path is intentionally postponed in current release

中文说明：

- 不同 HA TTS 提供方会返回不同音频格式
- 当前默认使用稳定的 URL/文件播放路径
- 流式 TTS 在当前版本中暂缓

## Can't connect to Home Assistant

- Verify same network
- Check port 6053 accessible
- Try manual setup: Settings → Devices & Services → ESPHome

中文建议：

- 确认机器人与 HA 在同一网络
- 确认 6053 端口可达
- 手动添加 ESPHome 集成重试

## Face tracking not working

- Ensure adequate lighting
- Check Face Detected binary sensor
- Verify camera stream on port 8081

中文建议：

- 提升环境光照
- 检查 `face_detected` 二进制传感器
- 验证 `8081` 摄像头流是否可访问

## App crashes on startup

- Check PyTorch version: `python -c "import torch; print(torch.__version__)"`
- Should be 2.5.1 for CPU compatibility

中文建议：

- 检查 PyTorch 版本
- CPU 兼容性建议使用 2.5.1

## Head position not centered after restart

Fixed in latest version. Update package.

中文：该问题已在新版本修复，建议更新后重试。

## Idle antenna jitter/noise

- Current behavior disables antenna torque in `IDLE`
- If behavior seems wrong after hot-restart, sleep/wake once to re-sync state

中文说明：

- 当前设计为 `IDLE` 时关闭天线扭矩
- 热重启后若状态异常，可执行一次睡眠/唤醒重同步
