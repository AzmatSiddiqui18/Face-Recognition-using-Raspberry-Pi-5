<div align="center">

# Raspberry Pi 5 · Offline Face Recognition

**Edge-based access-control prototype with local recognition and physical feedback.**

[![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)](https://python.org/) [![OpenCV](https://img.shields.io/badge/OpenCV-Computer_Vision-5C3EE8?logo=opencv&logoColor=white)](https://opencv.org/) [![Platform](https://img.shields.io/badge/Platform-Raspberry_Pi_5-C51A4A?logo=raspberrypi&logoColor=white)](https://www.raspberrypi.com/)

<img src="https://skillicons.dev/icons?i=python,opencv,linux,raspberrypi" alt="Python, OpenCV, Linux and Raspberry Pi" />

</div>

## Hardware

- Raspberry Pi 5 (8 GB configuration)
- Raspberry Pi Camera Module V2
- SSD1306 I²C OLED display
- Red/green LEDs with 220 Ω resistors
- Breadboard, jumper wires and camera cable

## System flow

![Raspberry Pi face-recognition system flow](./screenshots/system-flow.svg)

## Workflow

1. Capture enrollment images with **image_capture.py**.
2. Generate/update known-face encodings with **training.py**.
3. Run **main.py** for local recognition.
4. Show recognition status on the OLED and GPIO LEDs.
5. Use systemd units for startup on boot.

## Setup

~~~bash
sudo apt update
sudo apt install -y build-essential cmake libopenblas-dev liblapack-dev \
  libx11-dev libgtk-3-dev libjpeg-dev libtiff-dev libpng-dev \
  libavcodec-dev libavformat-dev libswscale-dev python3-dev python3-pip
~~~

Install Python packages:

~~~bash
pip3 install numpy opencv-python face_recognition imutils \
  adafruit-circuitpython-ssd1306 pillow
~~~

Enable I²C and camera support with **sudo raspi-config**, then reboot.

## Run

~~~bash
python3 image_capture.py
python3 training.py
python3 main.py
~~~

## Start on boot

~~~bash
sudo cp facial_recognition.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now facial_recognition.service
sudo systemctl status facial_recognition.service
~~~

## Files

~~~text
.
├── main.py
├── image_capture.py
├── training.py
├── delete_user.py
├── display_monitor.py
├── facial_recognition.service
└── display_monitor.service
~~~

**Deployment:** runs on the Raspberry Pi hardware. This is an educational prototype, not a certified access-control product. Evaluate false accepts/rejects, enrollment security, liveness and fallback access before any real deployment.
