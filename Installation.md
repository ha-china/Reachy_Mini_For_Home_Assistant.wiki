# Installation

> [!WARNING]
> **本 Wiki 页面由 AI 生成/维护（AI-generated）。**
> 安装参数请以当前发布版本和实际环境为准。

## Prerequisites

- Reachy Mini (Wireless/Lite)
- Home Assistant `2024.1+`
- HA 已启用 ESPHome Integration

## Recommended Install (App Store)

1. 在 Reachy Mini 应用商店安装 `reachy_mini_home_assistant`
2. 启动应用，等待日志显示 ESPHome 服务已启动
3. 在 HA 中添加/自动发现设备

## Source Install (Advanced)

建议使用源码克隆安装，确保模型文件完整：

```bash
git lfs install
git clone https://github.com/ha-china/Reachy_Mini_For_Home_Assistant.git
cd Reachy_Mini_For_Home_Assistant
git lfs pull
```

> 不建议只用 `pip install git+...` 作为唯一安装方式（可能导致 LFS 模型不完整）。

## Connect to Home Assistant

### Auto Discovery (Recommended)

- 通过 mDNS 自动发现 ESPHome 设备

### Manual

1. HA `Settings -> Devices & Services`
2. `Add Integration`
3. 选择 `ESPHome`
4. 输入 `robot_ip:6053`

## Network Ports

- ESPHome API: `6053`
- Camera MJPEG: `8081`

## First Boot Checklist

- `daemon_state` 正常
- `backend_ready` 为 `on`
- 能看到 `camera` 实体快照/流
- 语音唤醒词可触发
