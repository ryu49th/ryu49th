<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ryu49th/ryu49th/HEAD/assets/banner-dark.svg">
  <img alt="Hi, I'm Ryu. I build robots end to end. An animated robot arm picks boxes off a conveyor and drops them into a bin." src="https://raw.githubusercontent.com/ryu49th/ryu49th/HEAD/assets/banner-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://ryu49th.github.io"><img alt="Portfolio: ryu49th.github.io" src="https://img.shields.io/badge/Portfolio-ryu49th.github.io-e8501a?style=for-the-badge"></a>
  <a href="https://www.linkedin.com/in/thanunnop-chukiattakul-b86715393/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Thanunnop-0A66C2?style=for-the-badge"></a>
  <a href="https://github.com/ryu49th/ryu49th/blob/HEAD/resume.pdf"><img alt="Resume (PDF)" src="https://img.shields.io/badge/Resume-PDF-30363d?style=for-the-badge"></a>
  <a href="https://github.com/ryu49th/ryu49th/blob/HEAD/cer.pdf"><img alt="Certificates (PDF)" src="https://img.shields.io/badge/Certificates-PDF-30363d?style=for-the-badge"></a>
</p>

I'm **Thanunnop "Ryu" Chukiattakul**, a Computer Engineering & Digital Technology (CEDT) student at Chulalongkorn University (GPAX 3.7). I've reached the podium at robot competitions in Beijing and Seoul and competed at **RoboCup 2026** in Incheon. These days I build whole robot systems: firmware, motion planning and state estimation, and the apps people use to talk to them.

- 🤖 Manipulation on **Walkie**, EIC Chula's RoboCup@Home robot
- 🌬️ Led the firmware for **AirRaiKorDee**, an air purifier whose head turns to scan the room
- 🦿 Gave a legged robot a camera-based state feed, and built an Isaac Lab setup that trains a biped to walk
- 🎯 Looking for internships in robotics, AI or web development

## 🚀 Featured projects

<table>
<tr>
<td width="280" valign="top">
<img src="https://raw.githubusercontent.com/ryu49th/ryu49th/HEAD/assets/walkie.webp" alt="Walkie, a mobile robot with a lift and two robot arms" width="280">
<br><sub>Photo: EIC Chula</sub>
</td>
<td valign="top">

### 🤖 [Walkie](https://github.com/EIC-Robocup/walkie-ros)
**RoboCup@Home robot · EIC Chula · 2026**

Manipulation for a home service robot: a mobile base with a lift and two OpenArm arms. We competed at **RoboCup 2026** in Incheon, Korea, in the RoboCup@Home Open Platform League ([certificate](https://ryu49th.github.io/assets/img/robocup-2026-certificate.webp)).

- **MoveIt 2** for both arms: planning, waypoint motion and named poses
- **ros2_control** controllers with gravity compensation and grasp detection
- **Pick-and-place** in Gazebo and Isaac Sim, with the depth camera's point cloud as collision
- **CAN** driver support for the T-Motor AK45-10

`ROS 2 Jazzy` `MoveIt 2` `ros2_control` `Isaac Sim` `CAN bus`

</td>
</tr>
</table>

<table>
<tr>
<td valign="top">

### 🌬️ [AirRaiKorDee](https://github.com/ryu49th/airraikordee)
**Smart air purifier · Embedded Systems course · 2026**

A purifier with a head that turns (camera and air outlet), a smart charging dock, a Thai voice assistant, and LINE and web apps. I own the repo, led the firmware for both microcontrollers and built much of the Jetson Nano gateway.

- **ESP32-S3 on FreeRTOS:** PM2.5 sensing, fan control, the turning head, IR remote, a USB link with ACK and retry
- **Wake word on the device** (Edge Impulse), streaming the spoken command to the gateway
- **ESP8266 charging dock:** power monitoring and a field-test mode that survives power cuts
- **Jetson Nano services:** fan decisions from PM2.5, the Thai voice pipeline, Gemini photo analysis, a 24-hour field test

`ESP32-S3` `FreeRTOS` `Edge Impulse` `Jetson Nano` `MQTT`

</td>
<td width="280" valign="top">
<img src="https://raw.githubusercontent.com/ryu49th/ryu49th/HEAD/assets/airraikordee-survey.webp" alt="The AirRaiKorDee purifier turning its head to scan the room, sped up 8 times" width="280">
<br><sub>Survey mode: the head sweeps the room (8×&nbsp;speed)</sub>
</td>
</tr>
</table>

<table>
<tr>
<td>

### 🦿 Legged robots: state estimation and RL walking
**2026**

- **Camera state feed:** swapped a Livox Mid-360 lidar and FAST-LIO for a RealSense D455 running OpenVINS on a Raspberry Pi 5 (ROS 2 Jazzy in Docker), sending base velocity and orientation to the walking policy over UDP
- **[Biped_v2 Isaac Lab](https://github.com/ryu49th/biped_v2_isaaclab):** an Isaac Lab extension that trains PPO velocity-tracking policies for a 10-DOF biped on flat and rough terrain
- **[Biped SLAM](https://github.com/ryu49th/biped_slam):** Livox Mid-360 bring-up on a Jetson AGX Xavier, the first step toward terrain mapping for foot placement

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ryu49th/ryu49th/HEAD/assets/legged-dark.png">
  <img alt="Two pipelines. On the robot: RealSense D455, then OpenVINS VIO, then a UDP bridge, then the RL walking policy. In simulation: Isaac Lab, then Biped_v2 tasks, then PPO training, then a walking policy. The middle two steps of each are the parts I built or integrated." src="https://raw.githubusercontent.com/ryu49th/ryu49th/HEAD/assets/legged-light.png" width="840">
</picture>

`Isaac Lab` `PPO` `OpenVINS` `RealSense D455` `ROS 2` `Docker` `Raspberry Pi 5` `Jetson`

</td>
</tr>
</table>

## 🧪 More projects

| | Project | What it is | Stack |
| :-: | :--- | :--- | :--- |
| 🏢 | **[CowOrk](https://fe-project-68-ruok.vercel.app)**<br><sub>[front end](https://github.com/ryu49th/fe-project-68-ruok) · [API](https://github.com/ryu49th/be-project-68-ruok)</sub> | Co-working space booking with admin tools. I'm the top contributor on both repos. | Next.js, TypeScript, Express, MongoDB |
| 🛍️ | **[OrangeRed](https://github.com/2110503-CEDT68/se-project-fe-68-2-orangered)** | Shop reservation platform, team of 6. My part: CI/CD, Playwright end-to-end tests, the shop-owner chat and responsive navigation. | Next.js, GitHub Actions, Docker, Playwright |
| 🚦 | **Bangkok traffic from CCTV** | What drives congestion in Bangkok, from about 61,000 images of 100 city cameras. My part: the exploratory analysis (private course repo). | Python, pandas, Jupyter |
| 🔍 | **[Smart Scanner](https://github.com/ryu49th/SmartScannerAPP)** | Visual search for retail products: Node.js runs the data flow, Python workers run YOLOv8 and vector similarity. | Node.js, React, Python, Docker |
| 📅 | **[WorkSync](https://github.com/ryu49th/i2cedt_project)** | AI team planner that matches tasks to members' skills and availability with Google Gemini. | Node.js, Express, MongoDB |
| 🦾 | **[ROS 2 robot arm](https://github.com/ryu49th/demo_arm_ros2_control)** | Grasping in simulation with MoveIt 2 and Gazebo Harmonic. | ROS 2 Jazzy, ros2_control |

## 🛠️ Toolbox

<p align="center">
  <img alt="ROS, Python, C++, C, TypeScript, JavaScript, Java, React, Next.js, Node.js, Express, MongoDB, Firebase, Docker, GitHub Actions, Vercel, Linux, Raspberry Pi, Arduino, OpenCV, Git" src="https://skillicons.dev/icons?i=ros,py,cpp,c,ts,js,java,react,nextjs,nodejs,express,mongodb,firebase,docker,githubactions,vercel,linux,raspberrypi,arduino,opencv,git&perline=11">
</p>

| 🤖 Robotics | 🔌 Embedded & edge | 🧠 AI & data |
| :--- | :--- | :--- |
| ROS 2, MoveIt 2, ros2_control, URDF, Gazebo, RViz, Isaac Sim / Isaac Lab, OpenVINS, RealSense, Livox, micro-ROS | ESP32, FreeRTOS, Edge Impulse, MQTT, CAN bus, I2C / I2S / UART, Jetson Nano / AGX Xavier, Raspberry Pi 5 | Reinforcement learning (PPO), YOLO, OpenCV, Gemini API, Claude API, pandas, Jupyter |

Also: Playwright for testing, and Fusion 360 and 3D printing for hardware.

## 🏆 Competition record

| | Result | Competition | Where |
| :-: | :--- | :--- | :--- |
| 🌏 | **Competitor**, RoboCup@Home Open Platform League ([certificate](https://ryu49th.github.io/assets/img/robocup-2026-certificate.webp)) | RoboCup 2026 | Incheon, South Korea |
| 🥇 | **First Prize**, Mini Sumo Auto Senior | RoboChallenge 2024 | Beijing, China |
| 🥉 | **Bronze Medal**, Mini Sumo RC | RoboChallenge 2024 | Beijing, China |
| 🥈 | **1st Runner-Up**, AI Line Tracing | World Robot League Festival 2024 | Seoul, South Korea |
| 🥈 | **Silver Medal**, Mega Sumo 3 kg | RoboChallenge 2023 | Beijing, China |
| 🏆 | **Champion**, Line Tracing Vision | Maker Robotics Challenge 2024 International Open | Thailand |
| 🏆 | **Champion**, Maze Solver | Maker Robotics Challenge 2022 | Thailand |
| 🏆 | **Winner**, Royal Trophy | 1st TO BE NUMBER ONE Youth Robotics Championship | Thailand |
| 🥈 | **1st Runner-Up**, Robo Rescue | TPA-OBEC Youth Robotics Competition 2023 | Thailand |
| 🥇 | **Gold Medal** | World Robot Games (WRG) Thailand Championship 2022 | Thailand |

## 👨‍🏫 Experience & activities

- **Manipulation, RoboCup@Home team** · EIC Chula (Engineering Innovator Club), 2026
- **Guest speaker** · basic robotics workshops at Ratwittaya School and Ban Rom Klao 4 School, 2024
- **Workshop participant** · Robotics & AI Ventures 2024, KMITL
- **POSN Camp 2 scholar** · Computer Science Olympiad camp at Naresuan University, 2023

<p align="center"><sub>Thanks for stopping by. Say hi on <a href="https://www.linkedin.com/in/thanunnop-chukiattakul-b86715393/">LinkedIn</a>, or see more on <a href="https://ryu49th.github.io">my portfolio</a>.</sub></p>
