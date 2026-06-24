# Gimbal Stabilization and Targeting System

Independent embedded systems project (2026)

## Overview
Precision gimbal stabilization and real-time object tracking system built on a 
Raspberry Pi 5 running Linux, integrating a Hailo AI accelerator for inference 
and a SimpleBGC 32-bit controller for closed-loop pan-tilt control.

## Hardware
- Raspberry Pi 5 (Linux/Debian)
- Hailo AI accelerator (NPU, real-time object detection)
- SimpleBGC 32-bit gimbal controller
- AS5048A magnetic encoders
- GM6208 brushless motors

## Software Stack
- Python / pyserial — serial API interfacing with SimpleBGC (SBGC32 protocol)
- C — low-level control firmware
- Hailo SDK — inference pipeline configuration on NPU hardware

## Key Work
- Configured and deployed real-time inference pipeline on Hailo NPU
- Built Python scripts for hardware test automation, sensor data logging, 
  and closed-loop control via SBGC32 Serial API
- Calibrated AS5048A magnetic encoders and GM6208 motors for precise 
  angular positioning
- Maintained technical documentation for setup, calibration, and IMU configuration

## Skills Demonstrated
Python, C, Linux system configuration, serial communication, 
embedded AI hardware deployment, hardware test scripting, 
technical documentation
