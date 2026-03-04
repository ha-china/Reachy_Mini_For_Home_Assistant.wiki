# Reachy Mini for Home Assistant (v1.0.0)

> [!WARNING]
> **本 Wiki 页面由 AI 生成/维护（AI-generated）。**
> 已按当前项目代码对齐，但请在升级版本后复核关键行为。

本项目将 Reachy Mini 深度集成到 Home Assistant（ESPHome Voice Satellite）。

## 快速导航

- [[Installation|Installation]] - 安装和连接步骤
- [[User-Manual|User Manual]] - 功能说明和使用建议
- [[Troubleshooting|Troubleshooting]] - 常见问题处理

## 核心能力

- 🎤 语音助手：本地唤醒词 + HA STT/TTS
- 🤖 运动控制：头部/身体/天线姿态、Look At、DOA 声源转向
- 👀 视觉：YOLO 单人脸跟踪（可开关）、人脸状态传感
- ✋ 手势：HaGRID ONNX 手势检测（可开关）+ 置信度上报
- 😊 情绪动作：丰富情绪选择器，支持语音交互时动作反馈
- 🔊 Sendspin：多房间音频接收（默认关闭，可持久化）
- 🧰 系统运维：睡眠/唤醒、静音、摄像头禁用、诊断传感器

## 当前设计说明

- 视觉跟踪范围：当前为单人脸跟踪优先，不做多人切换策略。
- TTS 路径：当前以稳定性为优先，使用现有 URL/文件播放路径；流式 TTS 方案暂缓。
- 性能默认值：`sendspin`、`face_tracking`、`gesture_detection`、`idle_motion` 默认关闭并持久化。

## 连接信息

- ESPHome: `6053`
- Camera MJPEG: `8081`

---

Reachy Mini + Home Assistant Wiki (maintained for current project behavior)
