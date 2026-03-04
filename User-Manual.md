# User Manual / 用户手册

> [!WARNING]
> **本 Wiki 页面由 AI 生成/维护（AI-generated）。**
> 已根据当前仓库实现整理，若你修改了分支代码，请同步更新此文档。

## 1) Runtime Defaults (v1.0.0)

以下开关默认关闭，并会持久化到偏好设置：

- `sendspin_enabled = false`
- `face_tracking_enabled = false`
- `gesture_detection_enabled = false`
- `idle_motion_enabled = false`
- `face_confidence_threshold = 0.5`

这套默认值用于降低设备负载，优先保证语音主链路稳定。

## 2) Voice Assistant

- 唤醒词（本地）：`Okay Nabu`（默认）、`Hey Jarvis`、`Alexa`、`Hey Luna`
- 停止词：`Stop`
- 连续对话：`continuous_conversation` 开关控制
- STT/TTS：由 Home Assistant 的语音引擎提供

### TTS 说明

- 当前使用稳定播放路径（URL/文件播放）。
- 流式 TTS 方案当前暂缓，不作为默认功能。

## 3) Motion and Robot Behavior

- 姿态控制：`head_x/y/z`、`head_roll/pitch/yaw`、`body_yaw`、`antenna_left/right`
- 注视控制：`look_at_x/y/z`
- 运动状态：支持 listening/thinking/speaking/idle 动作逻辑
- Idle 行为：支持呼吸与随机看向（受 `idle_motion_enabled` 控制）
- 天线行为优化：在 `IDLE` 下关闭天线扭矩，离开 `IDLE` 自动恢复，降低静止抖动/噪音

## 4) Vision

### Face Tracking

- YOLO 单人脸优先跟踪
- 头部跟随人脸，必要时身体跟随头部
- 支持 `face_confidence_threshold` 调整阈值
- `face_tracking_enabled` 关闭时释放模型，减小负载

### Gesture Detection

- HaGRID ONNX 模型（CPU）
- `gesture_detection_enabled` 开关控制，关闭时卸载模型
- 输出实体：`gesture_detected`、`gesture_confidence`

Gesture reference image / 手势参考图：

![Reachy Gesture Reference](https://raw.githubusercontent.com/ha-china/Reachy_Mini_For_Home_Assistant/main/reference/gestures.png)

支持手势（18 类）：

- `call`
- `dislike`
- `fist`
- `four`
- `like`
- `mute`
- `ok`
- `one`
- `palm`
- `peace`
- `peace_inverted`
- `rock`
- `stop`
- `stop_inverted`
- `three`
- `three2`
- `two_up`
- `two_up_inverted`

## 5) Audio and Sendspin

- 扬声器音量：`speaker_volume` (0-100)
- 麦克风音量：`microphone_volume` (0-100)
- AGC：`agc_enabled` + `agc_max_gain` (0-40dB)
- 噪声抑制：`noise_suppression` (0-100)
- 回声状态：`echo_cancellation_converged`
- Sendspin：`sendspin_enabled` 开关控制，语音对话期间自动 duck/pause

## 6) Sleep / Mute / Camera Suspend

- `go_to_sleep` / `wake_up`：控制休眠与唤醒
- `sleep_mode`：当前休眠状态
- `services_suspended`：非 ESPHome 服务是否挂起
- `mute`：只暂停语音服务（不暂停运动和摄像头）
- `camera_disabled`：挂起摄像头处理，降低算力占用

## 7) Diagnostics

- 系统诊断：CPU、内存、磁盘、Uptime、进程资源
- 机器人诊断：`daemon_state`、`backend_ready`、`sdk_version`、`error_message`

## 8) HA 端口

- ESPHome API: `6053`
- Camera MJPEG: `8081`

## 9) 3D Visualization Card / 3D 可视化卡片

- 可选安装 / Optional: [ha-reachy-mini-card](https://github.com/ha-china/ha-reachy-mini-card)

## 10) Full Entity List (All Implemented Functions)

### Phase 1: Basic and Runtime Controls

| Name | Object ID | Type |
|---|---|---|
| Daemon State | `daemon_state` | text_sensor |
| Backend Ready | `backend_ready` | binary_sensor |
| Speaker Volume | `speaker_volume` | number |
| Mute | `mute` | switch |
| Disable Camera | `camera_disabled` | switch |
| Idle Motion | `idle_motion_enabled` | switch |
| Sendspin | `sendspin_enabled` | switch |
| Face Tracking | `face_tracking_enabled` | switch |
| Gesture Detection | `gesture_detection_enabled` | switch |
| Face Confidence | `face_confidence_threshold` | number |

### Phase 2: Motor and Sleep

| Name | Object ID | Type |
|---|---|---|
| Motors Enabled | `motors_enabled` | switch |
| Wake Up | `wake_up` | button |
| Go to Sleep | `go_to_sleep` | button |
| Sleep Mode | `sleep_mode` | binary_sensor |
| Services Suspended | `services_suspended` | binary_sensor |

### Phase 3: Pose Control

| Name | Object ID | Type |
|---|---|---|
| Head X Position | `head_x` | number |
| Head Y Position | `head_y` | number |
| Head Z Position | `head_z` | number |
| Head Roll | `head_roll` | number |
| Head Pitch | `head_pitch` | number |
| Head Yaw | `head_yaw` | number |
| Body Yaw | `body_yaw` | number |
| Antenna(L) | `antenna_left` | number |
| Antenna(R) | `antenna_right` | number |

### Phase 4: Look At

| Name | Object ID | Type |
|---|---|---|
| Look At X | `look_at_x` | number |
| Look At Y | `look_at_y` | number |
| Look At Z | `look_at_z` | number |

### Phase 5: DOA

| Name | Object ID | Type |
|---|---|---|
| DOA Angle | `doa_angle` | sensor |
| Speech Detected | `speech_detected` | binary_sensor |
| DOA Sound Tracking | `doa_tracking_enabled` | switch |

### Phase 6: Robot Diagnostics

| Name | Object ID | Type |
|---|---|---|
| Control Loop Frequency | `control_loop_frequency` | sensor |
| SDK Version | `sdk_version` | text_sensor |
| Robot Name | `robot_name` | text_sensor |
| Wireless Version | `wireless_version` | binary_sensor |
| Simulation Mode | `simulation_mode` | binary_sensor |
| WLAN IP | `wlan_ip` | text_sensor |
| Error Message | `error_message` | text_sensor |

### Phase 7: IMU (Wireless)

| Name | Object ID | Type |
|---|---|---|
| IMU Accel X | `imu_accel_x` | sensor |
| IMU Accel Y | `imu_accel_y` | sensor |
| IMU Accel Z | `imu_accel_z` | sensor |
| IMU Gyro X | `imu_gyro_x` | sensor |
| IMU Gyro Y | `imu_gyro_y` | sensor |
| IMU Gyro Z | `imu_gyro_z` | sensor |
| IMU Temperature | `imu_temperature` | sensor |

### Phase 8: Emotion

| Name | Object ID | Type |
|---|---|---|
| Emotion | `emotion` | select |

### Phase 9: Microphone

| Name | Object ID | Type |
|---|---|---|
| Microphone Volume | `microphone_volume` | number |

### Phase 10: Camera

| Name | Object ID | Type |
|---|---|---|
| Camera | `camera` | camera |

### Phase 12: Audio Processing

| Name | Object ID | Type |
|---|---|---|
| AGC Enabled | `agc_enabled` | switch |
| AGC Max Gain | `agc_max_gain` | number |
| Noise Suppression | `noise_suppression` | number |
| Echo Cancellation Converged | `echo_cancellation_converged` | binary_sensor |

### Phase 21: Conversation

| Name | Object ID | Type |
|---|---|---|
| Continuous Conversation | `continuous_conversation` | switch |

### Phase 22: Gesture

| Name | Object ID | Type |
|---|---|---|
| Gesture Detected | `gesture_detected` | text_sensor |
| Gesture Confidence | `gesture_confidence` | sensor |

### Phase 23: Face Presence

| Name | Object ID | Type |
|---|---|---|
| Face Detected | `face_detected` | binary_sensor |

### Phase 24: System Diagnostics

| Name | Object ID | Type |
|---|---|---|
| System CPU Usage | `sys_cpu_percent` | sensor |
| CPU Temperature | `sys_cpu_temperature` | sensor |
| System Memory Usage | `sys_memory_percent` | sensor |
| System Memory Used | `sys_memory_used` | sensor |
| System Disk Usage | `sys_disk_percent` | sensor |
| System Disk Free | `sys_disk_free` | sensor |
| System Uptime | `sys_uptime` | sensor |
| App CPU Usage | `sys_process_cpu` | sensor |
| App Memory Usage | `sys_process_memory` | sensor |

### Count Notes

- Wireless full set: 64 entities（含 IMU）
- Lite/simulation: IMU 实体可能不可用
