# OSCRV
Onboard Surveillance Camera Robotic Vehicle
# Onboard Surveillance Camera Robotic Vehicle (OSCRV)

## Project Overview

The **Onboard Surveillance Camera Robotic Vehicle (OSCRV)** is an IoT-based smart surveillance system designed to provide remote monitoring, mobility, and enhanced security. Unlike traditional CCTV cameras that are fixed at a particular location, this robotic vehicle can move around an area while transmitting live video footage to the user.

The project uses ESP32-CAM modules to provide real-time video surveillance and wireless communication. Users can remotely control the movement of the robotic vehicle and monitor their surroundings through a web-based interface.

The system also incorporates multiple sensors and intelligent features to improve security, including motion detection, temperature and humidity monitoring, and face recognition.

## Key Features

- **Live Video Streaming:** Real-time video monitoring using the ESP32-CAM module.
- **Remote Robot Control:** Wireless control of forward, backward, left, and right movements.
- **Motor Control:** DC motor operation using an L298N motor driver.
- **Camera Pan and Tilt:** Servo motor-based camera positioning for a wider viewing area.
- **Face Recognition:** Identification of known and unknown faces for improved surveillance.
- **Motion Detection:** Detection of movement using sensors.
- **Environmental Monitoring:** Temperature and humidity monitoring.
- **Security Notifications:** Alert functionality for detecting suspicious activity.
- **Wireless Connectivity:** Remote monitoring and control through internet-based communication.

## Hardware Components

- ESP32-CAM Module
- ESP32 Microcontroller
- L298N Motor Driver
- DC Geared Motors
- Servo Motors
- PIR Motion Sensor
- DHT11 Temperature and Humidity Sensor
- Robot Chassis and Wheels
- Rechargeable Battery
- Connecting Wires and Power Supply

## Software and Technologies

- Arduino IDE
- Embedded C/C++
- ESP32 Camera Library
- Wi-Fi Communication
- Web-Based Control Interface
- Blynk Platform
- Face Recognition
- Telegram Bot Integration (where applicable)

## Working Principle

The ESP32-CAM acts as the primary camera and communication unit. It captures live video and transmits the footage over a wireless network.

The user can access the robotic vehicle remotely through a control interface to operate its motors and adjust the camera direction using servo motors.

Sensors installed on the vehicle monitor environmental conditions and detect motion. The face recognition functionality helps identify known and unknown individuals. Security alerts can be generated when suspicious activity is detected.

## Project Objectives

1. To develop a low-cost mobile surveillance system.
2. To overcome the limitations of fixed CCTV cameras.
3. To enable real-time video monitoring from remote locations.
4. To integrate multiple sensors for improved security.
5. To implement face recognition for identifying individuals.
6. To provide wireless control and monitoring capabilities.

## Repository Structure

```text
OSCRV/
│
├── README.md
├── CONTRIBUTORS.md
│
├── 01_esp32_cam_motor_control.ino
├── 02_esp32_cam_face_recognition.ino
└── 03_esp32_cam_telegram_pir_dht11.ino
```

## Applications

- Smart Home Surveillance
- Office and Building Security
- Remote Area Monitoring
- Industrial Surveillance
- Mobile Security Systems

## Future Improvements

- AI-based object detection.
- Autonomous navigation and obstacle avoidance.
- GPS-based location tracking.
- Improved battery management.
- Cloud-based video storage.
- Enhanced real-time security notifications.

## Conclusion

The Onboard Surveillance Camera Robotic Vehicle demonstrates the integration of embedded systems, IoT, robotics, and intelligent surveillance technologies. By combining mobility, live video streaming, sensor monitoring, and face recognition, the project aims to provide a flexible and economical alternative to conventional fixed surveillance systems.





