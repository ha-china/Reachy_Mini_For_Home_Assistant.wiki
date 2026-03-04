# Installation

> [!WARNING]
> **This wiki is AI-generated and AI-maintained.**
> **本 Wiki 由 AI 生成并维护。**

---

## English

### Prerequisites

- Reachy Mini (Wireless or Lite)
- Home Assistant `2024.1+`
- ESPHome integration enabled in Home Assistant

### Option A: App Store install (recommended)

1. Install `reachy_mini_home_assistant` from Reachy Mini App Store
2. Start the app and wait until ESPHome server startup is logged
3. Add in Home Assistant (auto discovery or manual)

### Option B: Source install (advanced)

```bash
git lfs install
git clone https://github.com/ha-china/Reachy_Mini_For_Home_Assistant.git
cd Reachy_Mini_For_Home_Assistant
git lfs pull
```

Avoid relying only on `pip install git+...` for first install; model files can be incomplete if LFS is not pulled.

### Connect to Home Assistant

Auto discovery:

- Home Assistant discovers ESPHome device via mDNS

Manual:

1. `Settings -> Devices & Services`
2. `Add Integration`
3. Select `ESPHome`
4. Enter `robot_ip:6053`

### Ports

- ESPHome API: `6053`
- Camera MJPEG: `8081`

### First boot validation

- `daemon_state` is valid
- `backend_ready` is `on`
- `camera` entity can return snapshots
- wake word can trigger a voice run

---

## 中文

### 前置条件

- Reachy Mini（Wireless 或 Lite）
- Home Assistant `2024.1+`
- HA 已启用 ESPHome 集成

### 方案 A：应用商店安装（推荐）

1. 在 Reachy Mini 应用商店（App Store）安装 `reachy_mini_home_assistant`
2. 启动应用并等待日志显示 ESPHome 服务启动完成
3. 在 Home Assistant 中自动发现或手动添加设备

### 方案 B：源码安装（高级）

```bash
git lfs install
git clone https://github.com/ha-china/Reachy_Mini_For_Home_Assistant.git
cd Reachy_Mini_For_Home_Assistant
git lfs pull
```

不建议首次安装只依赖 `pip install git+...`，未拉取 LFS 时模型文件可能不完整。

### 连接 Home Assistant

自动发现：

- HA 通过 mDNS 自动发现 ESPHome 设备

手动添加：

1. `设置 -> 设备与服务`
2. `添加集成`
3. 选择 `ESPHome`
4. 输入 `robot_ip:6053`

### 端口

- ESPHome API: `6053`
- Camera MJPEG: `8081`

### 首次启动检查

- `daemon_state` 状态正常
- `backend_ready` 为 `on`
- `camera` 实体能获取快照
- 唤醒词可触发语音流程
