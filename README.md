# Hi, I'm J2MIN 👋

### Robotics & Autonomous Systems

IoT를 전공하고 있으며, 산업용 드론 개발과 비행 테스트 경험을 바탕으로  
**드론, 로보틱스, 자율주행 소프트웨어** 분야의 시스템 통합과 자율화에 관심을 두고 있습니다.

현재는 **PX4, ROS 2, Raspberry Pi 5** 기반 자율비행 시스템을 개발하고 있습니다.

---

## Featured Projects

### 🛰️ TrailGuard — Autonomous Drone Patrol System

비공식 탐방로를 자율 순찰하며 사람을 탐지하고, 관제 시스템과 연동해 현장 상황을 확인하고 대응할 수 있도록 만든 **졸업작품 프로젝트**입니다.

**Implemented**
- Intel RealSense D455 영상 기반 사람 탐지
- Raspberry Pi 5에서 YOLOv8n 추론
- 사람 탐지 시 MAVLink 기반 ArduPilot BRAKE 제어
- 탐지 사진 및 위치 정보를 관제 시스템으로 전송
- 실시간 영상, 지도, 기체 상태, 배터리, 로그 모니터링
- 경고 방송, 정찰 재개, 강제 복귀, 녹화 및 캡처 기능
- FastAPI 기반 관제 연동 및 SQLite 로그 저장

**Tech**
`Raspberry Pi 5` `RealSense D455` `YOLOv8n` `MAVLink` `ArduPilot` `FastAPI` `SQLite`

---

### 🚁 PX4 + ROS 2 Autonomous Drone

Pixhawk 5X와 Raspberry Pi 5를 기반으로 **ROS 2와 PX4를 직접 연동한 자율비행 플랫폼**을 개발하고 있습니다.

**Implemented**
- Pixhawk 5X ↔ Raspberry Pi 5 UART 통신
- MAVLink 통신 검증
- uXRCE-DDS 연결
- ROS 2 Jazzy ↔ PX4 연동
- `px4_msgs` 기반 PX4 데이터 수신

**In Progress**
- ROS 2 Offboard Control
- RealSense D455 / LiDAR 연동
- VIO / Localization
- Obstacle Avoidance
- Camera-based Object Tracking

[View Repository →](https://github.com/J2MIN/px4-ros2-autonomous-drone)

---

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
- 비행제어장치 및 센서 연동
- 실제 비행시험에서 발생하는 문제 분석 및 검증
- Pixhawk 기반 비행제어 시스템 구성

### Undergraduate Research
- LiDAR 및 Camera 기반 UAV 데이터 수집
- 반복 비행시험 및 데이터 분석
- 드론 및 센서 시스템 관련 연구
- 학술대회 논문 작성 및 발표

---

## Research & Publications

### KCC 2026
**영상 품질과 시간 효율을 고려한 드론 비행 속도 제어 방법**  
First Author / Presenter

- Intel RealSense D455를 장착한 드론으로 건물 벽면 자동 비행 데이터 수집
- Variance of Laplacian 기반 영상 선명도와 SSIM 기반 프레임 중복률 평가
- 1.0 / 1.5 / 2.0 m/s 고정 속도 조건에서 영상 품질과 시간 효율 비교
- 선명도와 중복률 임계치를 이용한 규칙 기반 적응형 속도 전략 제안

### KCC 2025
**3D 라이다 SLAM과 카메라 객체 인식을 활용한 자율주행 실내 로봇 시스템**  
Second Author

- Velodyne 3D LiDAR와 LeGO-LOAM 기반 실내 3D SLAM
- YOLO 기반 2D 객체 인식 및 손동작 인식
- 객체 정보를 SLAM map 좌표계에 투영한 의미 기반 지도 구성
- 객체 라벨과 손동작 명령을 활용한 사용자 중심 자율주행 시스템 구현

---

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
