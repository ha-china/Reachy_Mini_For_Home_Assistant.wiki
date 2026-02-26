# Installation Guide

## Prerequisites

### Hardware
- Reachy Mini robot with ReSpeaker XVF3800 microphone
- WiFi network connection

### Software
- Home Assistant 2024.1 or later
- ESPHome integration enabled in Home Assistant
- Git LFS installed

## Installation Steps

### Step 1: Install Git LFS

```bash
# Ubuntu/Debian
sudo apt install git-lfs

# macOS
brew install git-lfs

# Windows
# Download from https://git-lfs.github.com/
```

Initialize Git LFS:

```bash
git lfs install
```

### Step 2: Clone the Repository

```bash
git clone https://github.com/ha-china/Reachy_Mini_For_Home_Assistant.git
cd Reachy_Mini_For_Home_Assistant
```

Git LFS will automatically download the model files (.tflite, .onnx, .pt, .flac).

### Step 3: Activate Virtual Environment

```bash
source /venvs/apps_venv/bin/activate
```

### Step 4: Install the Package

```bash
pip install . --force
```

Or install directly from GitHub (requires manual LFS file download):

```bash
source /venvs/apps_venv/bin/activate
pip install git+https://github.com/ha-china/Reachy_Mini_For_Home_Assistant.git --force
```

**Note:** `pip install git+...` does NOT download LFS files automatically. You must clone and install locally.

### Step 5: Start the App

The app will automatically:
- Start ESPHome server on port 6053
- Load wake word models
- Register with mDNS for auto-discovery
- Connect to Sendspin server if available

### Step 6: Connect to Home Assistant

**Automatic (Recommended):**
Home Assistant will auto-discover Reachy Mini via mDNS.

**Manual:**
1. Go to Settings → Devices & Services
2. Click "Add Integration"
3. Select "ESPHome"
4. Enter the robot's IP address and port 6053

## Dependencies

The package requires:
- `reachy-mini>=1.3.0`
- `reachy-mini-motor-controller>=1.5.5`
- `pymicro-wakeword>=2.0.0`
- `pyopen-wakeword>=1.0.0`
- `aioesphomeapi>=43.10.1`
- `opencv-python>=4.12.0`
- `ultralytics`
- `torch>=2.1`
- And more...

All dependencies are automatically installed via pip.

## Next Steps

- [[User Manual|User-Manual]] - Learn about all features
- [[Configuration|Configuration]] - Configure wake words and options
