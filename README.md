# Hi, I'm J2MIN 👋

### Robotics & Autonomous Systems

IoT를 전공하고 있으며, 산업용 드론 개발과 비행 테스트 경험을 바탕으로  
**드론, 로보틱스, 자율주행 소프트웨어** 분야의 시스템 통합과 자율화에 관심을 두고 있습니다.

현재는 **PX4, ROS 2, Raspberry Pi 5** 기반 자율비행 시스템을 개발하고 있습니다.

---

## Featured Projects

### 🚁 Vertex — PX4 + ROS 2 Autonomous Drone

부품 단위 조립부터 자율비행 소프트웨어, 실기체 비행까지 **전 과정을 총괄해 제작한 12S 헥사콥터**입니다. 비행 중 차량을 찾아 좌표를 계산하고, 사람이 승인하면 그 차량을 중심으로 원형비행하며 LiDAR·RGB-D 데이터를 기록합니다.

**Flight Result**
- 2026-12-24, 승인부터 차량 중심 원형비행까지 실기체 첫 성공 (약 69초)

**Implemented**
- 기체 조립 및 Pixhawk 6X, Raspberry Pi 5, 센서, 짐벌 통합
- YOLOv8n + ByteTrack 차량 탐지와 픽셀 기반 지면 좌표 계산
- 승인 조건 검사, 조종사 개입 시 중단을 포함한 임무 상태 기계
- 실시간 영상, LiDAR, 기체 상태, 승인·정지를 다루는 웹 대시보드
- RealSense D455, Velodyne VLP-16, 드론 자세의 MCAP 녹화

**In Progress**
- 반복 비행 및 궤적·좌표 오차 정량화
- VIO / Localization
- Obstacle Avoidance

**Tech**
`PX4` `ROS 2 Jazzy` `uXRCE-DDS` `Pixhawk 6X` `Raspberry Pi 5` `RealSense D455` `Velodyne VLP-16` `YOLOv8n` `Python`

[View Repository →](https://github.com/J2MIN/px4-ros2-autonomous-drone)

---

### 🛰️ TrailGuard — Autonomous Drone Patrol System

비공식 탐방로를 자율 순찰하며 사람을 탐지하고, 관제 시스템과 연동해 현장 상황을 확인하고 대응할 수 있도록 만든 **졸업작품 프로젝트**입니다. 4인 팀의 **팀장으로 개발을 총괄**하며 부품 선정과 구매, 기체 조립부터 시스템 완성까지 주도했습니다.

**Implemented**
- Intel RealSense D455 영상 기반 사람 탐지
- Raspberry Pi 5에서 YOLOv8n 추론
- 사람 탐지 시 MAVLink 기반 ArduPilot BRAKE 제어
- 탐지 사진 및 위치 정보를 관제 시스템으로 전송
- 실시간 영상, 지도, 기체 상태, 배터리, 로그 모니터링
- 경고 방송, 정찰 재개, 강제 복귀, 녹화 및 캡처 기능
- FastAPI 기반 관제 연동 및 SQLite 로그 저장

**Tech**
`Pixhawk Cube Orange+` `Raspberry Pi 5` `RealSense D455` `YOLOv8n` `MAVLink` `ArduPilot` `FastAPI` `SQLite`

[View Repository →](https://github.com/J2MIN/trailguard)

---

### 🏎️ KartPilot — Autonomous Racing AI

[KartSim](https://github.com/kbl13350/KartSim) 환경에서 **PPO 강화학습으로 레이싱 주행을 학습하고 실험으로 검증**하는 연구 프로젝트입니다. 시뮬레이터, PPO, 물리엔진은 KartSim의 구현을 사용했고, **실험 설계, 학습, 검증, 분석**을 맡았습니다.

**Results**
- 최고 주행 기록 1:44.496 → **1:37.136** (차량과 학습 설정을 함께 변경)
- KartSim의 JavaScript·C++ 물리엔진을 비교해 C++ 사용 시 평균 학습 처리량 **58% 향상** 확인 (엔진별 3 seeds)
- 시뮬레이션이 빨라진 뒤 병목이 PPO 업데이트로 옮겨 간 것을 확인
- 두 엔진의 물리 동등성 테스트 4/4 통과
- 학습한 모델을 게임용 드라이버로 배포하고 일치성 검증

**Tech**
`Python` `PyTorch` `PPO` `Reinforcement Learning`

[View Repository →](https://github.com/J2MIN/KartPilot)

---

### 🏥 CareBridge

지역 보건 인력이 많은 환자 기록을 보다 효율적으로 검토할 수 있도록 설계한 **AI-assisted prioritization prototype**입니다. 7명이 함께한 베트남·한국 팀 프로젝트에서 **개발을 담당**했습니다.

**Highlights**
- 위험 신호 기반 우선순위 워크플로우
- Human-in-the-loop 의사결정 구조
- React / TypeScript 기반 웹 프로토타입
- 한국어 / 영어 / 베트남어 인터페이스
- GitHub Pages 기반 라이브 데모

[View Repository →](https://github.com/J2MIN/carebridge-console)  
[Open Live Demo →](https://j2min.github.io/carebridge-console/)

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
