# automatic-surveillance-robotic-arm
# 🤖 Automatic Surveillance and Arm Control Robot

## 📌 Project Overview

The **Automatic Surveillance and Arm Control Robot** is an IoT-based project designed to combine remote surveillance with robotic arm control. The system uses a Raspberry Pi 4 as the main controller to manage a five-degree-of-freedom robotic arm through a PCA9685 PWM servo driver.

A camera module provides surveillance, while a Wi-Fi-based web dashboard allows users to remotely send commands and control the robotic arm using a laptop or smartphone.

The project aims to reduce human involvement in handling objects in hazardous and difficult-to-access environments.

## 🎯 Objectives

- To develop a remotely controlled robotic arm.
- To integrate a camera for real-time surveillance.
- To control five servo motors using the PCA9685 driver.
- To establish wireless communication through Wi-Fi.
- To develop a web dashboard for robotic arm control.
- To explore future AI-based object detection and automation.

## ⚙️ Hardware Components

| Component | Purpose |
|---|---|
| Raspberry Pi 4 | Main controller |
| Raspberry Pi Camera Module | Surveillance |
| PCA9685 PWM Driver | Servo motor control |
| 5 Servo Motors | Robotic arm movement |
| Robotic Arm Structure | Mechanical assembly |
| External 5V/6V Supply | Servo power supply |

## 💻 Software and Technologies

- Python
- Raspberry Pi OS
- I2C Communication
- PWM Control
- Wi-Fi Communication
- Web Dashboard

## 🏗️ System Architecture

The system follows this communication structure:

1. The user sends commands through the web dashboard.
2. Commands are transmitted to Raspberry Pi 4 through Wi-Fi.
3. Raspberry Pi processes the received commands.
4. PCA9685 receives instructions through I2C communication.
5. PWM signals are generated to control the five servo motors.
6. The robotic arm performs the required movement.
7. The camera provides a surveillance view.

## 🔧 Working Principle

The robotic arm consists of five joints:

- **Base:** Rotates the complete arm left and right.
- **Shoulder:** Controls upward and downward movement.
- **Elbow:** Controls arm extension and bending.
- **Wrist:** Adjusts the end position.
- **Gripper:** Opens and closes to hold objects.

The system is designed for operator-controlled movement through a wireless dashboard.

## 📸 Project Images

Add your actual hardware photographs and diagrams in the `Images` folder.

Example:

![Hardware Model](Images/hardware_model.jpg)

## 📊 Current Project Status

- System architecture and block diagram – Completed
- Hardware component selection – Completed
- Robotic arm mechanical assembly – Partially completed
- Servo alignment and mounting – In progress
- Raspberry Pi and PCA9685 integration – To be verified
- Complete system testing – Pending

## 🚀 Future Enhancements

- Real-time camera streaming.
- AI-based object detection using YOLO.
- Automatic object tracking.
- Autonomous pick-and-place operations.
- ROS/ROS2 integration.
- Voice-controlled robotic arm.

## 🌍 Applications

- Industrial automation.
- Remote surveillance.
- Hazardous object handling.
- Laboratory applications.
- Educational robotics.
- Defence and inspection systems.

## 👩‍💻 Team Members

**Project developed by a team of five members**

Department of Electronics and Communication Engineering  
SRM University-AP, Andhra Pradesh, India.

## 👤 Author

**Y. Khyathi Sri**  
B.Tech – Electronics and Communication Engineering  
SRM University-AP

## 📄 Project Report

Refer to the `Report` folder for the complete project documentation.

---

⭐ If you find this project interesting, consider giving this repository a star!

**Project Domain:** Internet of Things (IoT), Robotics and Embedded Systems.
