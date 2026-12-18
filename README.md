
<p align="center">
  <img src="hero.svg" width="100%" alt="Club RoboGenius — Open Source Robotics Community">
</p>

<div align="center">

[![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)](https://www.arduino.cc/)
[![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)](https://www.espressif.com/)
[![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)](https://isocpp.org/)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)](https://opencv.org/)

[![Stars](https://img.shields.io/github/stars/Robo-Genius/Robotics-X-RoboGenius?style=flat-square&color=yellow)](https://github.com/Robo-Genius/Robotics-X-RoboGenius/stargazers)
[![Forks](https://img.shields.io/github/forks/Robo-Genius/Robotics-X-RoboGenius?style=flat-square&color=blue)](https://github.com/Robo-Genius/Robotics-X-RoboGenius/forks)
[![Contributors](https://img.shields.io/github/contributors/Robo-Genius/Robotics-X-RoboGenius?style=flat-square&color=green)](https://github.com/Robo-Genius/Robotics-X-RoboGenius/graphs/contributors)
[![Last Commit](https://img.shields.io/github/last-commit/Robo-Genius/Robotics-X-RoboGenius?style=flat-square)](https://github.com/Robo-Genius/Robotics-X-RoboGenius/commits/main)

**Imagine. Design. Build. Innovate.**

[Explore Projects](#-featured-projects) •
[Technology Stack](#-technology-stack) •
[Contribute](#-contribute-to-robogenius) •
[Our Vision](#-our-vision) •
[Website](https://www.robogenius.dev/)

</div>

---

## 🌌 Beyond the Code

Robotics is more than assembling components and writing instructions.

It is about transforming curiosity into experimentation, ideas into prototypes, and prototypes into intelligent systems.

**Robotics-X RoboGenius** is an open-source robotics initiative by Club RoboGenius at the National School of Applied Sciences of Fès (ENSA Fès), Morocco.

This repository brings together robotics experiments, embedded systems, computer vision, artificial intelligence and mechanical engineering projects.

Our goal is to create a collaborative engineering space where students can learn, experiment, document their work and build upon the knowledge of previous generations.

> From the first blinking LED to intelligent autonomous machines — every experiment is a step forward.

---

## ⚡ Featured Projects

### 🤖 01 — Self-Balancing Robot

![Control Systems](https://img.shields.io/badge/Domain-Control_Systems-2563EB)
![Arduino](https://img.shields.io/badge/Hardware-Arduino_Uno-00979D)
![PID](https://img.shields.io/badge/Algorithm-PID_Control-059669)

A two-wheel inverted-pendulum robot designed to explore real-time stabilization, feedback control and embedded engineering.

**Engineering highlights:**

- MPU6050 IMU and DMP sensor fusion.
- Real-time pitch estimation.
- Closed-loop PID stabilization.
- L298N motor driver.
- Embedded C++ firmware.
- SolidWorks mechanical design.
- Interactive PID simulation.

```mermaid
flowchart LR
    A[MPU6050] --> B[Pitch Estimation]
    B --> C[PID Controller]
    C --> D[Motor Driver]
    D --> E[DC Motors]
    E --> F[Robot Motion]
    F -. Feedback .-> A
```

[**Explore the project, firmware, CAD and documentation →**](https://github.com/Marwane-Haddane/self-balancing-robot)

---

### 🦾 02 — AIRA | Dobot Magician AI Desktop App

![Artificial Intelligence](https://img.shields.io/badge/Domain-Artificial_Intelligence-7C3AED)
![Digital Twin](https://img.shields.io/badge/Simulation-3D_Digital_Twin-2563EB)
![Robotic Arm](https://img.shields.io/badge/Hardware-Dobot_Magician-059669)

An AI-assisted desktop robotics studio connecting digital creativity with physical robotic execution.

**Engineering highlights:**

- AI-assisted portrait generation.
- SVG path generation for robotic plotting.
- Interactive Three.js digital twin.
- Operator validation before execution.
- Physical Dobot Magician Classic integration.

```mermaid
flowchart LR
    A[Photo] --> B[AI Sketch]
    B --> C[SVG Paths]
    C --> D[Digital Twin]
    D --> E[Operator Validation]
    E --> F[Robotic Arm]
```

[**Explore the application and technical documentation →**](https://github.com/Marwane-Haddane/dobot-ai-desktop-app)

---

## 🧩 Robotics Project Collection

A growing collection of experiments across multiple engineering disciplines.

| Project | Engineering domain | Focus |
|---|---|---|
| [AI Voice Executer](./Ai%20voice%20executer/) | Artificial Intelligence | Voice-based commands |
| [Bluetooth AgriCar](./BluetoothAgriCar/) | Agricultural Robotics | Wireless robotic vehicle |
| [CYD PS4 Memory Game](./CYD-PS4-MemoryGame/) | Embedded Systems | ESP32 display and Bluetooth controller |
| [Face Recognition](./FaceRecog/) | Computer Vision | Facial recognition experiments |
| [Smart Car](./SmartCar%20%28computer%20vision%29/) | Intelligent Mobility | Computer vision and robotics |
| [Smart Eco Home](./SmartEcoHome/) | IoT & Automation | Smart home systems |
| [Suiveur Bluetooth Car](./SuiveurBluetoothCar/) | Mobile Robotics | Robotic navigation and wireless control |
| [Self-Balancing Robot](https://github.com/Marwane-Haddane/self-balancing-robot) | Control Engineering | PID and sensor fusion |
| [AIRA — Dobot AI](https://github.com/Marwane-Haddane/dobot-ai-desktop-app) | AI & Industrial Robotics | Digital twin and robotic plotting |

Additional experiments explore ESP32-CAM image streaming and processing.

Standalone repositories remain the primary source for their respective firmware, documentation, CAD models and media.

---

## 🛠 Technology Stack

<div align="center">

### Embedded Systems & Hardware

![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white)
![Sensors](https://img.shields.io/badge/Sensors_&_Actuators-334155?style=for-the-badge)

### Programming & Intelligence

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![AI](https://img.shields.io/badge/Artificial_Intelligence-7C3AED?style=for-the-badge)

### Design, Simulation & Control

![SolidWorks](https://img.shields.io/badge/SolidWorks-DA291C?style=for-the-badge)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white)
![PID](https://img.shields.io/badge/PID_Control-059669?style=for-the-badge)
![Sensor Fusion](https://img.shields.io/badge/Sensor_Fusion-2563EB?style=for-the-badge)

</div>

---

## 🧠 Engineering Ecosystem

Our projects explore the interaction between hardware, software and intelligence.

```mermaid
flowchart TD
    A[Robotics Engineering] --> B[Perception]
    A --> C[Intelligence]
    A --> D[Control]
    A --> E[Mechanical Design]

    B --> B1[Cameras]
    B --> B2[Sensors and IMUs]

    C --> C1[Computer Vision]
    C --> C2[Artificial Intelligence]

    D --> D1[Embedded Systems]
    D --> D2[Feedback Control]

    E --> E1[CAD and Prototyping]
    E --> E2[Actuators and Mechanisms]

    B1 --> F[Intelligent Robotic Systems]
    B2 --> F
    C1 --> F
    C2 --> F
    D1 --> F
    D2 --> F
    E1 --> F
    E2 --> F
```

---

## 📂 Repository Structure

```text
Robotics-X-RoboGenius/
│
├── Ai voice executer/
├── BluetoothAgriCar/
├── CYD-PS4-MemoryGame/
├── Dobot-AI-Desktop-App/
├── FaceRecog/
├── Self-Balancing-Robot/
├── SmartCar (computer vision)/
├── SmartEcoHome/
├── SuiveurBluetoothCar/
│
│── hero.svg
│── contribution-workflow.svg
│
└── README.md
```

Each project can evolve independently while remaining part of the RoboGenius engineering ecosystem.

---

## 🔭 Our Vision

We believe that the most interesting engineering challenges exist at the intersection of multiple disciplines.

Our long-term ambition is to explore intelligent robotic systems that combine:

- Autonomous navigation.
- Computer vision and environmental perception.
- Artificial intelligence and decision-making.
- Wireless communication and IoT.
- Embedded systems and real-time control.
- Mechanical design and digital simulation.

### Future Exploration

| Research direction | Objective |
|---|---|
| 🤖 Autonomous Robotics | Intelligent and independent robotic navigation |
| 👁️ Computer Vision | Real-time object detection and perception |
| 🧠 Artificial Intelligence | AI-assisted robotic decision-making |
| 🌐 Connected Robotics | IoT communication and remote monitoring |
| 📱 Mobile Integration | Mobile interfaces for robotic control |
| 🛰️ Sensor Fusion | More reliable environmental and motion estimation |
| 🦾 Digital Twins | Connecting virtual simulation with physical robots |

These directions represent future ambitions rather than completed implementations.

---

## 🤝 Contribute to RoboGenius

Robotics-X is designed to grow with its community.

Whether you are taking your first steps with Arduino or experimenting with advanced robotics, your contribution is welcome.

<p align="center">
  <img src="contribution-workflow.svg" width="100%" alt="Fork, Clone, Branch, Develop, Pull Request and Merge">
</p>

### Getting Started

**1. Fork this repository.**

**2. Clone your fork.**

```bash
git clone https://github.com/YOUR-USERNAME/Robotics-X-RoboGenius.git
cd Robotics-X-RoboGenius
```

**3. Create a development branch.**

```bash
git switch -c feat/my-robotics-project
```

**4. Add your project or improvement.**

Include source code, documentation and relevant technical resources.

**5. Commit and push your changes.**

```bash
git add .
git commit -m "Add new robotics project"
git push origin feat/my-robotics-project
```

**6. Open a pull request.**

Submit your contribution to the official RoboGenius repository for review.

### What Can You Contribute?

- New robotics and embedded systems projects.
- Improvements to existing firmware.
- Mechanical designs and CAD models.
- Technical documentation and tutorials.
- Circuit diagrams and simulations.
- Bug fixes and performance improvements.
- Experimental results and demonstrations.

### Recommended Project Structure

```text
Your-Robotics-Project/
├── README.md
├── firmware/
├── electronics/
├── mechanical/
├── documentation/
└── media/
```

Document your hardware, dependencies, setup instructions and known limitations. Include only resources you have permission to share.

**A well-documented experiment is as valuable to the community as a successful prototype.**

---

## 👥 People Behind the Projects

### Original Author & Initiator

<a href="https://github.com/Marwane-Haddane">
  <img src="https://github.com/Marwane-Haddane.png" width="80" alt="Marwane Haddane">
</a>

**[Marwane Haddane](https://github.com/Marwane-Haddane)**

Engineering student in Cybersecurity and Digital Development  
Robotics, AI & Embedded Systems Enthusiast  
President of Club RoboGenius — 2026–2027

The original collection was initiated by Marwane Haddane and has evolved into a shared robotics repository for the RoboGenius community.

### Open-Source Contributors

<a href="https://github.com/Robo-Genius/Robotics-X-RoboGenius/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=Robo-Genius/Robotics-X-RoboGenius" alt="Repository contributors">
</a>

Every contribution helps preserve knowledge, improve projects and inspire future engineers.

---

## 🌍 About Club RoboGenius

**National School of Applied Sciences of Fès — ENSA Fès, Morocco**

RoboGenius is a student robotics club dedicated to technical learning, experimentation, innovation and collaborative engineering.

Through robotics projects, workshops, competitions and community initiatives, we encourage students to turn their knowledge into practical engineering experiences.

<div align="center">

[![Website](https://img.shields.io/badge/Website-robogenius.dev-2563EB?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.robogenius.dev/)
[![GitHub](https://img.shields.io/badge/GitHub-RoboGenius-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Robo-Genius)

</div>

---

## ⭐ Support the Community

If you find this repository useful, consider starring it, sharing it with other robotics enthusiasts or contributing your own engineering experiments.

<div align="center">

[![Star Repository](https://img.shields.io/badge/⭐_Star-This_Repository-F59E0B?style=for-the-badge)](https://github.com/Robo-Genius/Robotics-X-RoboGenius)
[![Fork Repository](https://img.shields.io/badge/Fork-Contribute-2563EB?style=for-the-badge&logo=github)](https://github.com/Robo-Genius/Robotics-X-RoboGenius/fork)

---

### IMAGINATION → INNOVATION

*Built with curiosity. Driven by engineering. Powered by community.*

**Club RoboGenius · ENSA Fès · Morocco**

</div>
