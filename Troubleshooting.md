# Troubleshooting

> [!WARNING]
> **This wiki is AI-generated and AI-maintained.**
> **本 Wiki 由 AI 生成并维护。**

---

## English

### LFS model files are invalid

Error: `The model is not a valid Flatbuffer buffer`

Fix:

```bash
git lfs install
git clone https://github.com/ha-china/Reachy_Mini_For_Home_Assistant.git
cd Reachy_Mini_For_Home_Assistant
git lfs pull
```

### Wake word does not trigger

- Increase `agc_max_gain` to 30-40 dB
- Reduce background noise
- Check `microphone_volume > 0`

### Audio startup fails (OpenAL fallback / no mic input)

Symptoms:

- Logs contain `Could not open device` or `gstopenalsrc`
- No microphone samples, wake word cannot trigger

Checks:

- Ensure `~/.asoundrc` routing exists and is valid
- Restart app after daemon is healthy
- Confirm `backend_ready` and mic-related entities update

### No audio output

- Check `speaker_volume > 0`
- Verify TTS is configured in Home Assistant

### High CPU usage (vision)

- Keep `face_tracking_enabled` OFF by default
- Keep `gesture_detection_enabled` OFF by default
- Enable only one vision function at a time
- Use `camera_disabled` when camera is unnecessary

### TTS format differences across HA providers

- Different providers return different audio formats
- Current release uses stable URL/file playback path
- Streaming TTS remains deferred in current scope

### Cannot connect to Home Assistant

- Verify robot and HA are on the same network
- Verify port `6053` is reachable
- Try manual add via ESPHome integration

### Face tracking not working

- Improve lighting
- Check `face_detected` state
- Verify camera stream on port `8081`

### App crashes on startup

- Check PyTorch version: `python -c "import torch; print(torch.__version__)"`
- CPU compatibility target is `2.5.1`

### Idle antenna jitter/noise

- Design behavior: antenna torque is disabled in `IDLE`
- If state looks wrong after hot restart, do one sleep/wake cycle

---

## 中文

### LFS 模型文件无效

错误：`The model is not a valid Flatbuffer buffer`

修复：

```bash
git lfs install
git clone https://github.com/ha-china/Reachy_Mini_For_Home_Assistant.git
cd Reachy_Mini_For_Home_Assistant
git lfs pull
```

### 唤醒词无响应

- 将 `agc_max_gain` 提高到 30-40 dB
- 降低环境噪声
- 检查 `microphone_volume > 0`

### 音频启动失败（OpenAL 回退/无麦克风输入）

现象：

- 日志出现 `Could not open device` 或 `gstopenalsrc`
- 没有麦克风采样，唤醒词无法触发

检查：

- 确认 `~/.asoundrc` 路由存在且正确
- daemon 健康后重启应用
- 确认 `backend_ready` 和麦克风相关实体会刷新

### 没有音频输出

- 检查 `speaker_volume > 0`
- 确认 Home Assistant 已配置 TTS

### 视觉导致 CPU 占用高

- 默认关闭 `face_tracking_enabled`
- 默认关闭 `gesture_detection_enabled`
- 一次只开启一个视觉功能
- 不需要摄像头时打开 `camera_disabled`

### HA TTS 格式不一致

- 不同提供方返回的音频格式可能不同
- 当前版本使用稳定 URL/文件播放路径
- 流式 TTS 在当前范围内暂缓

### 无法连接 Home Assistant

- 确认机器人与 HA 在同一网络
- 确认端口 `6053` 可达
- 尝试在 ESPHome 集成中手动添加

### 人脸跟踪无效

- 提升环境光照
- 检查 `face_detected` 状态
- 确认 `8081` 摄像头流可访问

### 启动崩溃

- 检查 PyTorch 版本：`python -c "import torch; print(torch.__version__)"`
- CPU 兼容目标版本为 `2.5.1`

### Idle 天线抖动/噪音

- 设计行为：`IDLE` 下关闭天线扭矩
- 热重启后状态异常时，执行一次睡眠/唤醒重同步
