**한국어** · [English](https://github.com/KIM-WAN-TAE/KIM-WAN-TAE/blob/main/README.en.md)

# 김완태 <sub>Wan Tae Kim</sub>

**Robotics · Robot Learning**　/　동국대학교 기계로봇에너지공학과

로봇이 물체를 보고 집어 옮기는 과정을 연구하고 구현합니다. 실물 로봇에서는 카메라와 모터의 데이터를 맞추고, 시뮬레이션에서는 같은 작업을 좌우로 바꿔 정책의 동작을 비교합니다.

| [실물 로봇 · 양팔 포장과 ACT 모방학습](https://github.com/KIM-WAN-TAE/dual-arm-act-packing) | [시뮬레이션 · K1 양손 물 따르기](https://github.com/KIM-WAN-TAE/k1-mujoco-water-pouring) |
| :--- | :--- |
| [![양팔 로봇이 초록 물체를 집는 실험 영상](media/packing.gif)](https://github.com/KIM-WAN-TAE/dual-arm-act-packing) | [![K1이 병을 기울이는 MuJoCo 시범 재생](media/pouring.gif)](https://github.com/KIM-WAN-TAE/k1-mujoco-water-pouring) |
| **10 → 20 FPS** · 리더 동작과 팔로워 관측을 병렬로 읽어 수집 주기를 개선했습니다. | **48쌍 · 시범 96개** · 목표 80 mL에 맞춰 좌우 배치를 짝지은 학습 데이터를 구성했습니다. |
| [수집·정책 전환](https://github.com/KIM-WAN-TAE/dual-arm-act-packing/blob/main/src/dual_arm/scripts/lerobot_record.py) · [명령 테스트](https://github.com/KIM-WAN-TAE/dual-arm-act-packing/blob/main/tests/test_commands.py) | [PPO·DAPG 학습](https://github.com/KIM-WAN-TAE/k1-mujoco-water-pouring/blob/main/policy/pipeline.py) · [데이터 검증](https://github.com/KIM-WAN-TAE/k1-mujoco-water-pouring/blob/main/validation/dataset.py) |

<sub>왼쪽은 실물 장비 실험, 오른쪽은 MuJoCo에서 생성한 시범 동작입니다. 각 영상을 누르면 전체 데모와 실험 조건을 볼 수 있습니다.</sub>

## 3D 인식과 파지 자세 추정

[SooMAC 팀 프로젝트](https://github.com/KIM-WAN-TAE/soomac2.0)에서 블록의 윗면을 RANSAC으로 찾고, PCA 장축이 프레임마다 뒤집히지 않도록 카메라 기준으로 방향을 맞췄습니다. 공구는 마스크 양 끝의 모양을 비교해 손잡이와 날을 구분했습니다. [블록 검출 커밋](https://github.com/KIM-WAN-TAE/soomac2.0/commit/4fc963944) · [공구 방향 코드](https://github.com/KIM-WAN-TAE/soomac2.0/blob/zeus_wt/src/vision_node/vision_node/tool_detect.py)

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

## 수상과 연구

| 연도 | 주요 기록 |
| --- | --- |
| 2025 | 제우스 로봇 챌린지 **산업통상자원부장관상** · Robotic System Competition **대상** |
| 2025 | AIOT 창의적 종합 설계 **최우수상** · 한국지식재산교육연구회 **우수논문상** |
| 2024 | 국제 대학생 창작 자동차 경진대회 **예선 5위 · 본선 진출** |
| 2023 | DACON 뉴스 기사 레이아웃 복구 해커톤 **우수상 · 5위** |

공동 연구 주제는 강화학습을 이용한 자율운항선박 최적항로 생성과 온프레미스 소형언어모델의 지식재산 심판 분석에서 발생하는 환각 저감입니다.
