# Edge-AI Conveyor Quality Inspection & Automated Sorting System

An automated quality-control and mechatronic sorting prototype designed to detect shape and colour defects on a moving conveyor belt in real time using edge computer vision and synchronised electromechanical actuation.

> **Note:** This repository preserves the system architecture, hardware integration details, servo routing calibration, and validation benchmarks for the prototype.

## Overview

Manual visual inspection on high-speed production lines is slow and prone to human fatigue. This system automates defect detection and physical separation by combining a **Raspberry Pi 4** running a custom-trained **YOLOv8** object detection model with a stepper-driven conveyor belt and a dual-servo diverter gate. Classified inspection events and confidence scores are logged in real time to **Firebase Firestore** for remote yield tracking.

## Hardware Architecture

* **Edge Compute Unit:** Raspberry Pi 4 (Raspberry Pi OS) running Python inference, GPIO motor control, and cloud telemetry synchronisation.
* **Optical Input:** USB Camera Module mounted overhead in a fixed wooden gantry frame for consistent region-of-interest capture.
* **Conveyor Drive:** NEMA 17 stepper motor driven by a high-current **TB6600** microstep driver to maintain steady, controlled linear workpiece transport.
* **Sorting Actuation:** Dual **MG995** high-torque servo motors controlling a mechanical diverter gate that routes items into a three-channel collection tray.
* **Power Distribution:** Dedicated power rails isolating the Raspberry Pi logic supply from high-current stepper and servo motor loads.

## System Pipeline

1. **Image Acquisition:** The overhead camera captures continuous frames of workpieces moving along the conveyor belt.
2. **Edge Inference:** Frames are passed to a YOLOv8 model (annotated via Roboflow) trained to classify items into three categories: `correct`, `shape_defect`, and `colour_defect`.
3. **Synchronized Mechanical Sorting:** Based on the predicted class, the Raspberry Pi generates PWM control signals to position the dual MG995 diverter gates in sync with conveyor travel time.
4. **Cloud Telemetry:** Each detection event, class label, and confidence score is pushed to Firebase Firestore alongside local CSV logs.

## Mechanical Sorting Calibration

The three-way diverter gate uses coordinated angular positioning across two MG995 servo motors to route inspected units into designated output channels:

| Classification Outcome | Output Channel | Servo Motor 1 Angle | Servo Motor 2 Angle |
| :--- | :--- | :---: | :---: |
| **Correct Product** | Center Bin | 45° | 135° |
| **Shape Defect** | Right Bin | 20° | 90° |
| **Color Defect** | Left Bin | 90° | 160° |

## Validation & Performance Benchmarks

The integrated prototype was evaluated across **250 test units** spanning acceptable parts, deformed shapes, and colour mismatches:

* **Overall Sorting Accuracy:** **94.8%** (237 / 250 units accurately classified and physically routed)
* **Category Breakdown:**
  * Correct Products: **96.0%**
  * Shape Defects: **94.7%**
  * Color Defects: **93.3%**
* **Average Processing Latency:** **88 ms** per frame on Raspberry Pi 4

## Hardware Setup & Block Diagram

### System Block Diagram
![System Block Diagram](docs/system_block_diagram.png)

### Physical Conveyor & Sorting Setup
<img src="docs/conveyor_prototype.jpeg" alt="Conveyor Prototype" width="400" />

### Real-Time YOLOv8 Detection Outputs
<p>
  <img src="docs/detect_correct.png" alt="Correct Detection 0.92" width="240" />
  <img src="docs/detect_shape.png" alt="Shape Defect Detection 0.80" width="240" />
  <img src="docs/detect_colour.png" alt="Colour Defect Detection 0.91" width="240" />
</p>
