<div align="center">

<img src="./assets/raspberry-pi-face-recognition-banner.svg" alt="Raspberry Pi 5 face recognition project banner" width="100%"/>

# Face Recognition using Raspberry Pi 5

**An edge-computing face-recognition project designed to run locally on Raspberry Pi 5 hardware.**

[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](https://python.org/) [![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-5-C51A4A?logo=raspberrypi&logoColor=white)](https://www.raspberrypi.com/) [![Computer Vision](https://img.shields.io/badge/Computer_Vision-OpenCV-5C3EE8?logo=opencv&logoColor=white)](https://opencv.org/) [![Edge AI](https://img.shields.io/badge/AI-Edge_Computing-0f766e)](#)

</div>

## Overview

This project explores local face recognition on a Raspberry Pi 5, with hardware feedback integrated into the recognition workflow. The design is intended for edge-device operation rather than a cloud-hosted web application.

## Hardware integration

- Raspberry Pi 5 as the local compute device.
- GPIO-driven LED feedback for recognition states.
- OLED display for device-side status information.
- systemd service integration for managed startup/runtime.

## Project characteristics

- Local, device-oriented processing.
- Computer-vision based face recognition.
- Physical feedback through GPIO and OLED components.
- Linux service management for deployment on the Pi.

## Deployment

This is a hardware-dependent edge project. It is **not a Vercel deployment target**. Run it on the configured Raspberry Pi hardware and follow the wiring, dependency and service configuration used by the source files in this repository.

## Repository

[Browse the source code](https://github.com/AzmatSiddiqui18/Face-Recognition-using-Raspberry-Pi-5)
