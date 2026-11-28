# Hi, I'm J2MIN 👋

### Robotics & Autonomous Systems Developer

IoT를 전공하고 있으며, **Robotics, Autonomous Driving, Autonomous UAV Software** 분야를 중심으로 개발 경험을 쌓고 있습니다.

산업용 드론 개발과 비행 테스트 경험을 바탕으로, 센서와 비행제어 시스템을 통합해 실제 환경에서 동작하는 자율 시스템을 만드는 데 관심이 있습니다.

---

## About Me

- IoT 전공
- 산업용 드론 개발 및 비행 테스트 경험
- Pixhawk/PX4 기반 비행제어 및 센서 연동 경험
- ROS 2 기반 자율비행 시스템 개발
- LiDAR / Camera 기반 UAV 데이터 수집 및 연구
- 국내 학술대회 논문 작성 및 발표 경험

## Core Stack

### Robotics & Systems

![ROS 2](https://img.shields.io/badge/ROS%202-22314E?style=flat-square&logo=ros&logoColor=white)
![PX4](https://img.shields.io/badge/PX4-000000?style=flat-square)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

### Languages

![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

### Tools

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

---

## Featured Projects

### 🛰️ TrailGuard — Autonomous Drone Patrol System

졸업작품으로 개발한 **드론 기반 비공식 탐방로 순찰 및 관제 시스템**입니다.

드론이 순찰 중 사람을 실시간으로 탐지하면 자동으로 기동을 제어하고, 탐지 위치와 현장 정보를 관제 시스템에 전달해 상황 확인과 후속 조치를 지원하도록 구성했습니다.

**Key Features**
- YOLOv8n 기반 실시간 사람 탐지
- 사람 탐지 시 드론 자동 정지
- 탐지 사진 및 좌표 기반 관제 알림
- 경고 방송 및 순찰 재개
- 실시간 영상 / 지도 / 배터리 / 기체 상태 모니터링
- 탐지 및 관제 기록 관리

**Tech Stack**
- Raspberry Pi 5
- Intel RealSense D455
- YOLOv8n
- MAVLink / ArduPilot
- FastAPI
- SQLite

> Graduation Project

### 🚁 PX4 + ROS 2 Autonomous Drone

Pixhawk 5X와 Raspberry Pi 5를 기반으로 ROS 2 환경에서 자율비행 기능을 개발하고 있습니다.

**Implemented**
- Pixhawk 5X ↔ Raspberry Pi 5 UART 통신
- MAVLink 기반 통신 검증
- uXRCE-DDS 연결
- ROS 2 Jazzy ↔ PX4 연동
- `px4_msgs` 기반 PX4 데이터 수신

**Next**
- ROS 2 Offboard Control
- Intel RealSense D455 연동
- LiDAR 연동
- VIO / Localization
- Obstacle Avoidance
- Camera-based Object Tracking

[View Repository →](https://github.com/J2MIN/px4-ros2-autonomous-drone)

### 🏥 CareBridge

지역 보건 인력이 많은 환자 기록을 보다 효율적으로 검토할 수 있도록 설계한 **AI-assisted prioritization prototype**입니다.

**Highlights**
- 위험 신호 기반 우선순위 워크플로우
- Human-in-the-loop 의사결정 구조
- React / TypeScript 기반 웹 프로토타입
- 한국어 / 영어 / 베트남어 인터페이스
- GitHub Pages 기반 라이브 데모

[View Repository →](https://github.com/J2MIN/carebridge)  
[Open Live Demo →](https://j2min.github.io/carebridge/)

---

## Experience

### Industrial UAV Development

- 산업용 드론 개발 및 비행 테스트
- 비행제어장치와 센서 연동
- 실제 비행시험에서 발생하는 문제 분석 및 검증
- Pixhawk 기반 비행제어 시스템 구성 경험

### Undergraduate Research

- LiDAR 및 Camera 기반 UAV 데이터 수집
- 반복 비행시험 및 데이터 분석
- 드론 및 센서 시스템 관련 연구 수행
- 학술대회 논문 작성 및 발표

---

## Research & Publications

- **KCC 2026** — First Author / Presenter
- **KCC 2025** — Second Author

드론, 센서 시스템, 데이터 수집 및 분석과 관련된 연구를 수행하고 있습니다.

---

## Currently Working On

```text
PX4 + ROS 2
     ↓
RealSense D455 / LiDAR
     ↓
Perception & Localization
     ↓
Obstacle Avoidance
     ↓
Autonomous Flight
```

---

## Interests

- Robotics Software
- Autonomous Driving
- Autonomous UAV
- Sensor Fusion & Integration
- Computer Vision
- Localization & Navigation
