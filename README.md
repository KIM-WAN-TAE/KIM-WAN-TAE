**한국어** · [English](https://github.com/KIM-WAN-TAE/KIM-WAN-TAE/blob/main/README.en.md)

# 김완태 <sub>Wan Tae Kim</sub>

**로봇 소프트웨어 엔지니어 · 로봇 비전과 모방학습**

동국대학교 기계로봇에너지공학과

로봇이 물체를 보고 집어 옮기는 데 필요한 인식과 제어 소프트웨어를 만듭니다. 파지가 흔들릴 때는 카메라에 물체가 어떻게 보이는지, 관절 상태와 조작 명령이 언제 기록되는지부터 확인합니다. 직접 만든 양팔 로봇에서는 이 과정을 거쳐 **데이터 수집 속도를 10 FPS에서 20 FPS로 높였습니다.**

**교육부 장관상**(2026) · **산업통상자원부 장관상**(2025) · [수상 및 대회 기록 12건](#수상-및-대회-기록)

[프로젝트 한눈에 보기](https://github.com/users/KIM-WAN-TAE/projects/1/views/1) · [실험 보드](https://github.com/users/KIM-WAN-TAE/projects/1/views/2) · [검증 기록](https://github.com/users/KIM-WAN-TAE/projects/1/views/3)

## 대표 프로젝트

### [양팔 로봇 · ACT 모방학습](https://github.com/KIM-WAN-TAE/dual-arm-act-packing)

그리퍼가 물체를 가리는 순간을 줄이기 위해 상단 카메라를 90°에서 45°로 옮기고 손끝 시점을 추가했습니다. 리더의 명령과 팔로워의 관측을 병렬로 읽도록 수집 코드를 바꾼 뒤, 같은 20 FPS에서 행동 묶음 길이 다섯 가지를 비교했습니다. 이 파지 실험에서는 4초 분량인 **80스텝**이 가장 안정적이었습니다.

[데이터 수집과 정책 교체](https://github.com/KIM-WAN-TAE/dual-arm-act-packing/blob/main/src/dual_arm/scripts/lerobot_record.py) · [명령 처리 테스트](https://github.com/KIM-WAN-TAE/dual-arm-act-packing/blob/main/tests/test_commands.py) · [하드웨어 제어](https://github.com/KIM-WAN-TAE/dual-arm-act-packing/tree/project/arm-control)

### [SooMAC · 블록과 공구의 3D 파지 자세 추정](https://github.com/KIM-WAN-TAE/soomac2.0)

블록은 깊이 영상에서 윗면을 추정하고, 공구는 양 끝의 형상을 비교해 손잡이 방향을 구했습니다. 공구 자세 추정 실험에서는 **20회 중 18회** 올바른 자세를 얻었습니다. 별도의 블록 공통 미션에서는 팀이 5분 동안 41개 중 24개를 집어 **8팀 중 2위**를 기록했습니다.

[제가 구현한 비전 노드](https://github.com/KIM-WAN-TAE/soomac2.0/tree/project/zeus-vision) · [블록 검출 커밋](https://github.com/KIM-WAN-TAE/soomac2.0/commit/4fc963944) · [공구 전달 시스템](https://github.com/KIM-WAN-TAE/soomac2.0/tree/project/zeus-tools)

### [K1 · MuJoCo 양손 물 따르기](https://github.com/KIM-WAN-TAE/k1-mujoco-water-pouring)

오른손과 왼손의 결과를 같은 조건에서 비교하려고 병과 컵의 배치를 좌우로 뒤집어 짝을 만들었습니다. 161회 시도에서 양쪽 모두 목표 범위인 75–85 mL를 충족한 **48쌍, 시범 96개**를 선별했습니다. 학습 전에 짝이 빠졌거나 부피 기준을 벗어난 데이터를 자동으로 검사합니다.

[시범 검증](https://github.com/KIM-WAN-TAE/k1-mujoco-water-pouring/blob/main/validation/dataset.py) · [PPO와 DAPG 학습](https://github.com/KIM-WAN-TAE/k1-mujoco-water-pouring/blob/main/policy/pipeline.py)

## 자율주행 인지와 경로 계획

MACARON 비전팀에서 카메라와 LiDAR를 활용해 신호등, 장애물, 라바콘을 인식하고 주행 판단에 연결했습니다.

| 프로젝트 | 해결한 문제 | 구현 |
| --- | --- | --- |
| [라바콘 트랙](https://github.com/KIM-WAN-TAE/lidar-cone-tracking) | 한쪽 경계가 끊긴 구간에서 남은 경계의 법선 방향으로 중앙 경로 추정 | [RANSAC과 경로 계산](https://github.com/KIM-WAN-TAE/lidar-cone-tracking/blob/main/track_geometry.py) |
| [센서 융합](https://github.com/KIM-WAN-TAE/autonomous-driving-sensor-fusion) | 카메라·LiDAR·GPS·IMU의 도착 순서가 달라도 최신 시점의 샘플 선택 | [센서 버퍼](https://github.com/KIM-WAN-TAE/autonomous-driving-sensor-fusion/blob/main/sensor_sync.py) |
| [신호등 인식](https://github.com/KIM-WAN-TAE/traffic-light-vision) | 라벨 좌표 오류를 학습 전에 검출하고 박스 안에서 신호 색상 판별 | [YOLO 변환기](https://github.com/KIM-WAN-TAE/traffic-light-vision/blob/main/convert_labels.py) |
| [교차로 판단](https://github.com/KIM-WAN-TAE/ros-traffic-light-mission) | 두 카메라의 검출 결과에서 정지·직진·좌회전 관측을 따로 누적 | [상태 전이](https://github.com/KIM-WAN-TAE/ros-traffic-light-mission/blob/main/src/traffic/signal_state.py) |

## 언어 모델과 로봇 인터페이스

- **[ROS 2 공구 전달 도우미](https://github.com/KIM-WAN-TAE/ros2-tool-assistant)** · “M3”와 “3 cm”를 서로 다른 입력으로 처리합니다. 한국어 공구 별칭과 작업 구역을 [공통 명령 형식](https://github.com/KIM-WAN-TAE/ros2-tool-assistant/blob/main/llm_node/llm_node/commands.py)으로 변환합니다.
- **[봉은사 안내 로봇용 Gemma 3](https://github.com/KIM-WAN-TAE/gemma-lora-gguf)** · 답변 토큰만 학습하도록 [질문을 마스킹](https://github.com/KIM-WAN-TAE/gemma-lora-gguf/blob/main/supervision.py)하고 LoRA 어댑터 병합과 GGUF 변환을 연결했습니다.

## 협업과 오픈소스

- [ROBOTIS 기술 문서 기여 · 병합된 PR #136](https://github.com/ROBOTIS-GIT/docs/pull/136)　AI Worker의 나사 체결 작업과 GR00T N1.7 RL Token 학습 과정을 도표와 시연 영상으로 정리했습니다.
- [Aris 아이스크림 제조 시스템](https://github.com/addinedu-advance-3rd/aris-repo-4/tree/main/aris_pkg/aris_pkg)　로봇팔과 비전, 주문 화면을 ROS 2로 연결한 팀 프로젝트입니다. [패키지 기여 기록](https://github.com/addinedu-advance-3rd/aris-repo-4/commit/ca98009)

## 수상 및 대회 기록

| 시기 | 대회·기관 | 결과 |
| --- | --- | --- |
| 2026.08 | 한국공학교육인증원 | **교육부 장관상** |
| 2026.07 | 제어로봇시스템학회 | **학부생 논문상** · [양팔 로봇 패키징 연구](https://github.com/KIM-WAN-TAE/dual-arm-act-packing) |
| 2026.06 | Mechanical Engineering Capstone Design Fair | 최우수상 |
| 2026.05 | 한국지식재산교육연구회 | 우수논문상 |
| 2025.11 | [제우스 로봇 챌린지](https://github.com/KIM-WAN-TAE/soomac2.0) | **산업통상자원부 장관상** |
| 2025.11 | AIOT 창의적 종합 설계 | 최우수상 |
| 2025.11 | 한국지식재산교육연구회 | 우수논문상 |
| 2025.06 | Robotic System Competition | **대상** |
| 2024.11 | 국제 대학생 창작 자동차 경진대회 | 본선 진출 · 예선 42팀 중 5위 |
| 2023.12 | DACON 뉴스 기사 레이아웃 복구 해커톤 | 우수상 · 120팀 중 5위 |
| 2023.10 | 청년취업사관학교 러닝메이트 | 우수상 |
| 2021.11 | 국제 대학생 창작 자동차 경진대회 | 은상 |

## 논문 발표 및 연구

- **2026 · 제1저자**　「사이클로이드 감속기 기반 양팔로봇의 ACT-MoveIt2 융합 제어 및 패키징 공정 응용」을 제어로봇시스템학회에서 발표했습니다. 화장품 포장 작업에 ACT 모방학습과 MoveIt 2 경로 계획을 함께 적용했습니다.
- **2025 · 제1저자**　「강화학습 기반 자율운항선박의 최적항로 생성 연구」를 ACK 2025에서 발표했습니다.
- 온프레미스 소형 언어 모델을 이용한 지식재산 심판 분석과 환각 저감
