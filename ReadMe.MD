# Raspberry Pi 5 — Offline Facial Recognition Access Control

An edge-computing access-control prototype built around a Raspberry Pi 5. The system captures a face, compares it against a locally trained set of known users and provides physical feedback through GPIO LEDs and an I²C OLED display.

The intended deployment is offline on the Pi, with the application configured to start automatically through systemd.

## Hardware

- Raspberry Pi 5 (8 GB configuration documented)
- Raspberry Pi Camera Module V2
- 0.96-inch SSD1306 I²C OLED display
- Red and green LEDs with 220 Ω resistors
- FPC camera cable, breadboard and jumper wires
- Optional tactile push button

## System behaviour

1. Capture face images for a user with `image_capture.py`.
2. Run `training.py` to update the known-face encodings.
3. Start `main.py` to run the recognition loop.
4. On recognition, communicate the result through the OLED and status LEDs.
5. Install the supplied systemd unit to start the service on boot.

The project separates capture, training and runtime recognition into individual scripts.

## Software stack

- Python
- OpenCV
- `face_recognition` / dlib
- NumPy
- Pillow
- Adafruit CircuitPython SSD1306
- Raspberry Pi OS (Bookworm 64-bit recommended)
- systemd for service management

## Setup

Install system packages:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y build-essential cmake libopenblas-dev liblapack-dev \
  libx11-dev libgtk-3-dev libboost-python-dev libboost-thread-dev \
  libjpeg-dev libtiff-dev libpng-dev libavcodec-dev libavformat-dev \
  libswscale-dev python3-dev python3-pip
```

Install Python dependencies:

```bash
pip3 install numpy opencv-python face_recognition imutils \
  adafruit-circuitpython-ssd1306 pillow
```

Enable I²C and camera support using:

```bash
sudo raspi-config
```

Enable I²C under Interface Options, verify camera support for the installed Raspberry Pi OS version, then reboot.

## Run

For a manual test:

```bash
python3 image_capture.py
python3 training.py
python3 main.py
```

To register the service for startup:

```bash
sudo cp facial_recognition.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable facial_recognition.service
sudo systemctl start facial_recognition.service
```

Check service status:

```bash
sudo systemctl status facial_recognition.service
```

## Repository structure

```text
.
├── main.py
├── image_capture.py
├── training.py
├── delete_user.py
├── display_monitor.py
├── facial_recognition.service
└── display_monitor.service
```

## Engineering considerations

- **Edge execution:** recognition is intended to run on the Raspberry Pi rather than depend on a cloud inference API.
- **Physical feedback:** LEDs and the OLED provide a local user interface for access decisions.
- **Lifecycle management:** systemd units support unattended startup and service supervision.
- **Enrollment workflow:** capture and training are separate from the runtime recognition process.

## Limitations and deployment safety

This is an educational access-control prototype, not a certified security product. Face recognition can produce false accepts and false rejects. A real deployment needs measured accuracy under the target lighting/camera conditions, secure enrollment and deletion, encrypted storage, liveness protection, audit controls, a fallback access method and a physical safety review. Do not rely on it as the sole protection for high-security spaces.
