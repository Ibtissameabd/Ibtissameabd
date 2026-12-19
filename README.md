# Hi, I'm Ibtissame 👋

**5th-year Engineering Student · Embedded Systems, IoT & Robotics**
ENSA Oujda (GSEIR) · Oujda, Morocco

I work from requirements to tested results: I design, test, measure and fix. My experience covers condition-based maintenance and industrial IoT at **OCP Group**, robotics under **ROS / ROS2**, and mechatronic design. I'm also interested in automotive embedded software (CAN, requirements, verification & validation) and embedded AI.

📌 **Looking for a 5-month end-of-studies internship (PFE) starting February 2027**, open to relocation, in embedded systems, robotics, IoT, or automotive embedded software / V&V.

🌐 **Portfolio:** https://ibtissameabd.github.io/ibtissame-portfolio/
💼 **LinkedIn:** https://www.linkedin.com/in/ibtissame-abdoussi-6b39a331b
✉️ **Email:** ibtissam.abdoussi.23@ump.ac.ma

---

## 🔧 Tech & tools

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2FC%2B%2B-00599C?style=flat&logo=cplusplus&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![ROS](https://img.shields.io/badge/ROS%20%2F%20ROS2-22314E?style=flat&logo=ros&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32%20%2F%20ESP8266-E7352C?style=flat&logo=espressif&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat&logo=raspberrypi&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat&logo=mqtt&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB%20%2F%20Simulink-0076A8?style=flat)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)

| Area | Skills |
|------|--------|
| **Embedded systems** | C / C++, PIC16F / PIC18F, ESP32 / ESP8266, Raspberry Pi 4, CAN, UART, I2C, SPI |
| **Robotics & control** | ROS1 / ROS2, OpenCV, cv_bridge, MATLAB / Simulink, PID, kinematics (Denavit–Hartenberg, IGM / DGM) |
| **IoT & supervision** | MQTT, InfluxDB, Node-RED, REST API, TCP/IP, UDP, Wi-Fi |
| **Mobile** | Android (Java, XML views) |
| **Electronics & CAD** | Proteus, EasyEDA, Fusion 360, KiCad (basics) |
| **Digital & low level** | VHDL, Verilog, Assembly |
| **Industrial automation** | PLC, TIA Portal, Ladder, GRAFCET |
| **Data & ML** | FFT, RMS, kurtosis, image processing, MLP, Isolation Forest |
| **V&V** | Test planning, benchmarking (accuracy & latency), fail-safe design, root cause analysis |

---

## 🚀 Projects

### 1. 🚁 "Mission RC" Android app to pilot a DJI Tello drone
`Academic project` · 11/2026 – present

- Android application (Java, XML views) to pilot a DJI Tello drone over direct Wi-Fi: commands sent over UDP, H.264 video stream received
- Control interface: joysticks (altitude, rotation, movement), takeoff / landing, telemetry (battery, signal, height, speed), photo capture and video recording, emergency stop

**Stack:** Android · Java · XML · UDP · H.264 video · Wi-Fi · DJI Tello

### 2. 🤖 "Watch" visual supervision robot inspired by R-Stepps
`Academic project · Robotics & CAD` · 10/2026 – present

4-wheel-drive mobile robot that streams live video to a remote station to supervise planting operations.
- Requirements specification, system architecture and component selection
- Full 3D modeling of the chassis and sensor mounts in **Fusion 360**
- Validation plan and an automatic emergency stop if communication is lost

**Stack:** Fusion 360 · Raspberry Pi · Camera streaming · Wi-Fi · Mobile robot 4WD · Fail-safe

### 3. 👁️ Vision-based line-following robot under ROS
`Academic project · Vision & ROS` · 09/2026 – present

Mobile robot developed under **ROS** that follows a line using an RGB camera.
- Image processing with **OpenCV** and **cv_bridge**, with proportional (P) control
- Evaluation of maximum speed and of the influence of camera tilt angle

**Stack:** ROS · Python · OpenCV · cv_bridge · Computer vision · Mobile robotics

### 4. 🏆 Chronic disease diagnosis system using breath analysis
`1st place · Miathon'03` · 04/2026 – 06/2026

- Design of an embedded system for early diagnosis of chronic diseases
- Analysis of gas biomarkers and data processing
- ESP32-based system with a multi-gas sensor for gaseous biomarker acquisition, signal processing and analysis
- Explored AI-based approaches for intelligent data analysis

**Stack:** ESP32 · Embedded system · Multi-gas sensors · AI · Signal processing · Medical IoT

### 5. 🦾 Modeling and control of a 6-axis robotic arm (DOFBOT Pi)
`End-of-year project (PFA)` · 03/2026 – 07/2026

- **ROS1** architecture and comparison of DGM / IGM models; evaluation of accuracy and computation time
- Forward kinematics (**Denavit–Hartenberg**) and two inverse-kinematics solvers in Python on Raspberry Pi 4 (Ubuntu, ROS), driving the servos through the **Arm_Lib** library
- Hybrid analytical solver: under 0.5 cm error in about 0.5–2 s
- MLP solver trained on **300,000 synthetic samples**: under 1 cm error and about 10× faster
- Verified the forward model against measured positions, then found and corrected a gripper-length projection error that caused over 30% position error above 60° wrist tilt

**Stack:** ROS1 · Raspberry Pi 4 · Python · Machine Learning (MLP) · IGM / DGM · Denavit–Hartenberg · Arm_Lib · Ubuntu

### 6. ❄️ Connected medical cold chain monitoring
`Industrial IoT & Cloud` · 10/2025 – 01/2026

Complete IoT solution for continuous temperature and humidity monitoring of refrigerated units in medical analysis laboratories. DHT11 / ESP8266 sensor node sending data to a Django REST API, with a real-time dashboard and automated alerts (Email, Telegram, WhatsApp).

**Stack:** ESP8266 · DHT11 · Django REST · Cloud · Telegram API

### 7. 🎛️ Optimization and control of dynamic systems with MATLAB / Simulink
`Academic project · Control` · 04/2025 – 06/2025

- Modeling, frequency analysis and design of PI, PD and PID controllers
- Validation of stability and robustness

**Stack:** MATLAB / Simulink · Control engineering · PID control

### 8. 🔥 Early forest fire detection and remote alert system
`Personal project · 🏆 1st prize, Best Prototype, IFMEREE 2025` · 11/2024 – 04/2025

Complete embedded system combining computer vision and environmental sensors for early detection of fire outbreaks in forest areas. Real-time alert pipeline through a Flask web interface, with connected emergency management.

**Stack:** Computer vision · IoT · Flask · Embedded C · Fire sensors · Real-time alerts

### 9. 🏡 Autonomous smart eco-friendly house
`IoT & Energy Efficiency` · 11/2024 – 03/2025

Autonomous housing prototype with a motorized dual-axis solar tracker to maximize photovoltaic capture, an automated roof driven by weather conditions, and a rainwater collection circuit reused for automatic watering.

**Stack:** IoT · Arduino · Dual-axis solar tracker · Energy management · Sensors & servomotors

---

## 🏭 Experience highlight: OCP Group (07/2026 – 09/2026)

Condition-based maintenance & industrial IoT intern:
- Criticality analysis of conveyors (FMECA logic, DMAIC, Ishikawa)
- Sensor → DAQ → 4G gateway → server architecture with MQTT and REST API
- Python simulation of 5 fault scenarios with FFT / RMS / kurtosis indicators and Isolation Forest anomaly detection
- Flask web app "Production & Downtime" replacing manual Excel consolidation (dashboard, PDF/Excel reports, RBAC, audit log)
- Contribution to a team digital twin project (AAS model, OPC UA interface)

---

## 🤝 Clubs & activities

- **Head of the Media Team**, GSEIR Club (2025 – 2026): organized robotics / IoT workshops, led a team, took part in competitions
- **Educational Facilitator**, Maison des Sciences Orientale (2023 – 2026): science and technology workshops for children
- **Active Member**, ENSAO Sports Club (2022 – present): organized sports events, including the 2024 inter-university tournament ceremony

## 🌍 Languages

Arabic (native) · French (fluent) · English (B2) · Spanish (fluent)