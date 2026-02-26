# Installation

## Prerequisites

- Reachy Mini robot with ReSpeaker XVF3800 microphone
- Home Assistant 2024.1 or later
- ESPHome integration enabled in Home Assistant

## Steps

```bash
# 1. Install and initialize Git LFS
git lfs install

# 2. Clone repository (LFS files download automatically)
git clone https://github.com/ha-china/Reachy_Mini_For_Home_Assistant.git
cd Reachy_Mini_For_Home_Assistant

# 3. Activate virtual environment
source /venvs/apps_venv/bin/activate

# 4. Install package
pip install . --force
```

## Connect to Home Assistant

1. Home Assistant will auto-discover Reachy Mini via mDNS
2. Or manually add: Settings → Devices & Services → Add Integration → ESPHome → Enter robot IP:6053

---

**Note:** `pip install git+...` does NOT download LFS files. Always clone first.