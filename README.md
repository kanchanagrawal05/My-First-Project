# 🤖 Line Follower Robot with Obstacle Detection

<p align="center">
  <img src="project-demo.gif" width="500" alt="Line Follower Robot Demo"/>
</p>

---

## 📖 Project Overview

This project is a **Line Follower Robot with Obstacle Detection** that can follow a predefined line path and automatically stop or change its path when an obstacle is detected.

The robot integrates **IR sensors** for line detection and an **Ultrasonic sensor** for obstacle avoidance, making it suitable for **automation and robotics applications**.

---

## ⚡ Features

- ✅ **Line Following** using IR sensors
- ✅ **Obstacle Detection** using Ultrasonic sensor
- ✅ **Automatic Stop or Path Adjustment** when an obstacle is detected
- ✅ **Efficient and Low-Cost Hardware Setup**
- ✅ **Beginner-friendly IoT & Robotics Project**

---

## 🛠️ Components Used

| Component              | Description                      |
|------------------------|----------------------------------|
| Arduino UNO / Nano      | Microcontroller                  |
| IR Sensors              | Line detection                   |
| Ultrasonic Sensor (HC-SR04) | Obstacle detection            |
| Motor Driver (L298N)    | Controls motors                  |
| DC Motors + Wheels      | Robot movement                   |
| Battery Pack            | Power supply                     |

---

## 🧰 Software & Libraries

- **Arduino IDE**
- **C/C++ for Microcontroller Programming**
- Libraries:
  - `Servo.h` (if servo used for obstacle rotation)
  - `NewPing.h` (for ultrasonic sensor)

---

## ⚙️ Working Principle

1. **Line Following:**
   - IR sensors detect the **black line** on a white surface.
   - Motors adjust speed based on sensor readings.

2. **Obstacle Detection:**
   - Ultrasonic sensor measures distance to obstacles.
   - If the obstacle is within **threshold distance**, the robot **stops or changes path**.

<p align="center">
  <img src="circuit-diagram.png" width="500" alt="Circuit Diagram"/>
</p>

---

## 📂 Project Structure


