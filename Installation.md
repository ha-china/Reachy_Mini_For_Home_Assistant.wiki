# Installation

## Requirements

- Reachy Mini robot with ReSpeaker XVF3800 microphone
- Home Assistant 2024.1 or later
- ESPHome integration enabled

## Install

```bash
source /venvs/apps_venv/bin/activate
pip install git+https://github.com/ha-china/Reachy_Mini_For_Home_Assistant.git
```

中国用户：
```bash
pip install git+https://ghproxy.net/https://github.com/ha-china/Reachy_Mini_For_Home_Assistant.git -i https://pypi.tuna.tsinghua.edu.cn/simple
```

## Connect to Home Assistant

Auto-discovered via mDNS, or manually add: Settings → Devices & Services → ESPHome → robot IP:6053
