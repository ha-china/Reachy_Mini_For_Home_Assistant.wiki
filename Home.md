# Reachy Mini for Home Assistant Wiki (v1.0.0)

> [!WARNING]
> **This wiki is AI-generated and AI-maintained.**
> **本 Wiki 由 AI 生成并维护。**
> Please verify behavior after upgrades.
> 升级版本后请复核关键行为。

---

## English

Reachy Mini + Home Assistant integration based on ESPHome Voice Satellite.

### What this project provides

- Local wake-word pipeline + Home Assistant STT/TTS orchestration
- Robot motion control (head/body/antennas), `look_at`, DOA turn-to-sound
- Vision pipeline with switchable face tracking and gesture detection
- Emotion selector and interaction animations
- Sendspin multi-room playback integration (default OFF, persistent)
- Runtime controls for sleep/wake, mute, camera suspend, and diagnostics

### Current scope and performance policy

- Face tracking is single-face priority (no multi-person switching policy)
- Streaming TTS is intentionally deferred; stable playback path is used
- Default performance-first switches are OFF and persisted:
  - `sendspin_enabled`
  - `face_tracking_enabled`
  - `gesture_detection_enabled`
  - `idle_motion_enabled`

### Read next

- [[Installation|Installation]]
- [[User-Manual|User Manual]]
- [[Troubleshooting|Troubleshooting]]

### Ports

- ESPHome API: `6053`
- Camera MJPEG: `8081`

---

## 中文

本项目将 Reachy Mini 深度接入 Home Assistant（基于 ESPHome Voice Satellite）。

### 项目能力

- 本地唤醒词 + HA STT/TTS 语音链路
- 机器人运动控制（头/身体/天线）、`look_at`、DOA 声源转向
- 可开关视觉能力：人脸跟踪与手势检测
- 情绪选择器与语音交互动作反馈
- Sendspin 多房间音频接入（默认关闭，支持持久化）
- 运行时控制：睡眠/唤醒、静音、摄像头挂起、系统诊断

### 当前范围与性能策略

- 人脸跟踪为单人脸优先，不做多人切换策略
- 流式 TTS 当前暂缓，优先使用稳定播放路径
- 为保证性能，以下开关默认关闭并持久化：
  - `sendspin_enabled`
  - `face_tracking_enabled`
  - `gesture_detection_enabled`
  - `idle_motion_enabled`

### 建议阅读顺序

- [[Installation|Installation]]
- [[User-Manual|User Manual]]
- [[Troubleshooting|Troubleshooting]]

### 端口

- ESPHome API: `6053`
- Camera MJPEG: `8081`
