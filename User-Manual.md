# User Manual / 用户手册

> [!WARNING]
> **This wiki is AI-generated and AI-maintained.**
> **本 Wiki 由 AI 生成并维护。**

---

## English

### Runtime defaults (v1.0.0)

- `sendspin_enabled = false`
- `face_tracking_enabled = false`
- `gesture_detection_enabled = false`
- `idle_motion_enabled = false`
- `face_confidence_threshold = 0.5`

### Voice assistant

- Wake words: `Okay Nabu`, `Hey Jarvis`, `Alexa`, `Hey Luna`
- Stop word: `Stop`
- Continuous conversation switch: `continuous_conversation`
- STT/TTS provided by Home Assistant pipeline
- Streaming TTS is deferred; stable playback path is used

### Motion and behavior

- Pose control: `head_x/y/z`, `head_roll/pitch/yaw`, `body_yaw`, `antenna_left/right`
- Gaze target: `look_at_x/y/z`
- DOA turn-to-sound: `doa_tracking_enabled`
- Idle behavior supports breathing + look-around cycles
- Antenna torque is disabled in `IDLE` and restored when leaving `IDLE`

### Vision

- Single-face priority tracking (YOLO)
- Face confidence threshold: `face_confidence_threshold`
- `face_tracking_enabled` OFF unloads face model
- `gesture_detection_enabled` OFF unloads gesture model
- Gesture entities: `gesture_detected`, `gesture_confidence`

Gesture reference:

![Reachy Gesture Reference](https://raw.githubusercontent.com/wiki/ha-china/Reachy_Mini_For_Home_Assistant/gestures.png)

Supported gestures (18):

- `call`, `dislike`, `fist`, `four`, `like`, `mute`, `ok`, `one`, `palm`
- `peace`, `peace_inverted`, `rock`, `stop`, `stop_inverted`
- `three`, `three2`, `two_up`, `two_up_inverted`

### Audio and Sendspin

- `speaker_volume`, `microphone_volume`
- `agc_enabled`, `agc_max_gain`, `noise_suppression`
- `echo_cancellation_converged`
- `sendspin_enabled` (default OFF)

### Sleep and service control

- Buttons: `wake_up`, `go_to_sleep`
- Status: `sleep_mode`, `services_suspended`
- `mute` suspends only voice services
- `camera_disabled` suspends camera processing

### Diagnostics

- Robot diagnostics: daemon/backend/sdk/network/error
- System diagnostics: CPU/memory/disk/uptime/process usage

### Ports

- ESPHome API: `6053`
- Camera MJPEG: `8081`

### 3D visualization card

- `https://github.com/ha-china/ha-reachy-mini-card`

### Full entity list (implemented)

#### Phase 1

`daemon_state`, `backend_ready`, `speaker_volume`, `mute`, `camera_disabled`, `idle_motion_enabled`, `sendspin_enabled`, `face_tracking_enabled`, `gesture_detection_enabled`, `face_confidence_threshold`

#### Phase 2

`motors_enabled`, `wake_up`, `go_to_sleep`, `sleep_mode`, `services_suspended`

#### Phase 3

`head_x`, `head_y`, `head_z`, `head_roll`, `head_pitch`, `head_yaw`, `body_yaw`, `antenna_left`, `antenna_right`

#### Phase 4

`look_at_x`, `look_at_y`, `look_at_z`

#### Phase 5

`doa_angle`, `speech_detected`, `doa_tracking_enabled`

#### Phase 6

`control_loop_frequency`, `sdk_version`, `robot_name`, `wireless_version`, `simulation_mode`, `wlan_ip`, `error_message`

#### Phase 7

`imu_accel_x`, `imu_accel_y`, `imu_accel_z`, `imu_gyro_x`, `imu_gyro_y`, `imu_gyro_z`, `imu_temperature`

#### Phase 8

`emotion`

#### Phase 9

`microphone_volume`

#### Phase 10

`camera`

#### Phase 12

`agc_enabled`, `agc_max_gain`, `noise_suppression`, `echo_cancellation_converged`

#### Phase 21

`continuous_conversation`

#### Phase 22

`gesture_detected`, `gesture_confidence`

#### Phase 23

`face_detected`

#### Phase 24

`sys_cpu_percent`, `sys_cpu_temperature`, `sys_memory_percent`, `sys_memory_used`, `sys_disk_percent`, `sys_disk_free`, `sys_uptime`, `sys_process_cpu`, `sys_process_memory`

Entity count note: Wireless full set is 64 entities (including IMU).

---

## 中文

### 运行时默认值（v1.0.0）

- `sendspin_enabled = false`
- `face_tracking_enabled = false`
- `gesture_detection_enabled = false`
- `idle_motion_enabled = false`
- `face_confidence_threshold = 0.5`

### 语音助手

- 唤醒词：`Okay Nabu`、`Hey Jarvis`、`Alexa`、`Hey Luna`
- 停止词：`Stop`
- 连续对话开关：`continuous_conversation`
- STT/TTS 由 Home Assistant 语音管线提供
- 流式 TTS 当前暂缓，默认走稳定播放路径

### 运动与行为

- 姿态控制：`head_x/y/z`、`head_roll/pitch/yaw`、`body_yaw`、`antenna_left/right`
- 注视目标：`look_at_x/y/z`
- DOA 声源转向：`doa_tracking_enabled`
- Idle 支持呼吸 + 随机看向循环
- 天线在 `IDLE` 下关闭扭矩，离开 `IDLE` 自动恢复

### 视觉能力

- YOLO 单人脸优先策略
- 人脸阈值：`face_confidence_threshold`
- `face_tracking_enabled` 关闭时卸载人脸模型
- `gesture_detection_enabled` 关闭时卸载手势模型
- 手势实体：`gesture_detected`、`gesture_confidence`

手势参考图：

![Reachy Gesture Reference](https://raw.githubusercontent.com/wiki/ha-china/Reachy_Mini_For_Home_Assistant/gestures.png)

支持手势（18 类）：

- `call`, `dislike`, `fist`, `four`, `like`, `mute`, `ok`, `one`, `palm`
- `peace`, `peace_inverted`, `rock`, `stop`, `stop_inverted`
- `three`, `three2`, `two_up`, `two_up_inverted`

### 音频与 Sendspin

- `speaker_volume`、`microphone_volume`
- `agc_enabled`、`agc_max_gain`、`noise_suppression`
- `echo_cancellation_converged`
- `sendspin_enabled`（默认关闭）

### 睡眠与服务控制

- 按钮：`wake_up`、`go_to_sleep`
- 状态：`sleep_mode`、`services_suspended`
- `mute` 仅暂停语音服务
- `camera_disabled` 挂起摄像头处理

### 诊断

- 机器人诊断：daemon/backend/sdk/network/error
- 系统诊断：CPU/内存/磁盘/运行时长/进程占用

### 端口

- ESPHome API: `6053`
- Camera MJPEG: `8081`

### 3D 可视化卡片

- `https://github.com/ha-china/ha-reachy-mini-card`

### 完整实体清单

#### Phase 1

`daemon_state`, `backend_ready`, `speaker_volume`, `mute`, `camera_disabled`, `idle_motion_enabled`, `sendspin_enabled`, `face_tracking_enabled`, `gesture_detection_enabled`, `face_confidence_threshold`

#### Phase 2

`motors_enabled`, `wake_up`, `go_to_sleep`, `sleep_mode`, `services_suspended`

#### Phase 3

`head_x`, `head_y`, `head_z`, `head_roll`, `head_pitch`, `head_yaw`, `body_yaw`, `antenna_left`, `antenna_right`

#### Phase 4

`look_at_x`, `look_at_y`, `look_at_z`

#### Phase 5

`doa_angle`, `speech_detected`, `doa_tracking_enabled`

#### Phase 6

`control_loop_frequency`, `sdk_version`, `robot_name`, `wireless_version`, `simulation_mode`, `wlan_ip`, `error_message`

#### Phase 7

`imu_accel_x`, `imu_accel_y`, `imu_accel_z`, `imu_gyro_x`, `imu_gyro_y`, `imu_gyro_z`, `imu_temperature`

#### Phase 8

`emotion`

#### Phase 9

`microphone_volume`

#### Phase 10

`camera`

#### Phase 12

`agc_enabled`, `agc_max_gain`, `noise_suppression`, `echo_cancellation_converged`

#### Phase 21

`continuous_conversation`

#### Phase 22

`gesture_detected`, `gesture_confidence`

#### Phase 23

`face_detected`

#### Phase 24

`sys_cpu_percent`, `sys_cpu_temperature`, `sys_memory_percent`, `sys_memory_used`, `sys_disk_percent`, `sys_disk_free`, `sys_uptime`, `sys_process_cpu`, `sys_process_memory`

实体数量说明：Wireless 全量为 64 个实体（包含 IMU）。
