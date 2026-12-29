[한국어](README.md) · **English**

# Wan Tae Kim <sub>김완태</sub>

**Robotics Software Engineer · Robot Perception and Imitation Learning**

Mechanical, Robotics and Energy Engineering, Dongguk University

I build perception and control software for robot manipulation. When a grasp becomes unreliable, I check what the camera can see and when the system records joint states and commands. On a custom dual-arm rig, this work **doubled the recording rate from 10 to 20 FPS**.

**Minister of Education Award** (2026) · **Minister of Trade, Industry and Energy Award** (2025) · [All 12 awards and competition results](#awards-and-competitions)

[Project index](https://github.com/users/KIM-WAN-TAE/projects/1/views/1) · [Experiment board](https://github.com/users/KIM-WAN-TAE/projects/1/views/2) · [Verified work](https://github.com/users/KIM-WAN-TAE/projects/1/views/3)

## Selected projects

### [Dual-arm manipulation with ACT](https://github.com/KIM-WAN-TAE/dual-arm-act-packing/blob/main/README.en.md)

I moved the overhead camera from 90° to 45° and added a close-up view to reduce gripper occlusion. After parallelizing leader and follower reads, I compared five action horizons at 20 FPS. **80 steps**, or four seconds of motion, gave the most stable grasps in this experiment.

[Recording and policy switching](https://github.com/KIM-WAN-TAE/dual-arm-act-packing/blob/main/src/dual_arm/scripts/lerobot_record.py) · [Command tests](https://github.com/KIM-WAN-TAE/dual-arm-act-packing/blob/main/tests/test_commands.py) · [Hardware control](https://github.com/KIM-WAN-TAE/dual-arm-act-packing/blob/project/arm-control/README.en.md)

### [SooMAC · 3D grasp poses for blocks and tools](https://github.com/KIM-WAN-TAE/soomac2.0/blob/master/README.en.md)

I used depth to fit the top face of each block and compared the shapes at both ends of a tool to locate its handle. The tool pose estimator succeeded in **18 of 20 trials**. In a separate block challenge, our team picked 24 of 41 blocks in five minutes, placing **second among eight teams**.

[My vision nodes](https://github.com/KIM-WAN-TAE/soomac2.0/blob/project/zeus-vision/README.en.md) · [Block detection commit](https://github.com/KIM-WAN-TAE/soomac2.0/commit/4fc963944) · [Tool delivery system](https://github.com/KIM-WAN-TAE/soomac2.0/blob/project/zeus-tools/README.en.md)

### [K1 · Bimanual water pouring in MuJoCo](https://github.com/KIM-WAN-TAE/k1-mujoco-water-pouring/blob/main/README.en.md)

I mirrored bottle and cup placements to compare both hands under matching conditions. From 161 attempts I selected **48 pairs of demonstrations, 96 in total**, where both sides met the 75–85 mL target. The dataset checker catches missing partners and out-of-range volumes before training.

[Dataset checks](https://github.com/KIM-WAN-TAE/k1-mujoco-water-pouring/blob/main/validation/dataset.py) · [PPO and DAPG training](https://github.com/KIM-WAN-TAE/k1-mujoco-water-pouring/blob/main/policy/pipeline.py)

## Autonomous driving

On the MACARON vision team, I worked on camera and LiDAR perception for traffic lights, obstacles and cone tracks.

| Project | Engineering problem | Implementation |
| --- | --- | --- |
| [Cone tracking](https://github.com/KIM-WAN-TAE/lidar-cone-tracking/blob/main/README.en.md) | Estimate a centerline from one visible boundary when the other disappears. | [RANSAC and offsets](https://github.com/KIM-WAN-TAE/lidar-cone-tracking/blob/main/track_geometry.py) |
| [Sensor fusion](https://github.com/KIM-WAN-TAE/autonomous-driving-sensor-fusion/blob/main/README.en.md) | Select timestamped GPS, IMU, camera and LiDAR samples despite out-of-order delivery. | [Sensor buffer](https://github.com/KIM-WAN-TAE/autonomous-driving-sensor-fusion/blob/main/sensor_sync.py) |
| [Traffic light vision](https://github.com/KIM-WAN-TAE/traffic-light-vision/blob/main/README.en.md) | Catch invalid boxes before training and classify color within the detected area. | [YOLO conversion](https://github.com/KIM-WAN-TAE/traffic-light-vision/blob/main/convert_labels.py) |
| [Intersection decisions](https://github.com/KIM-WAN-TAE/ros-traffic-light-mission/blob/main/README.en.md) | Accumulate stop, straight and left-turn evidence from a two-camera detector. | [State updates](https://github.com/KIM-WAN-TAE/ros-traffic-light-mission/blob/main/src/traffic/signal_state.py) |

## Language models and robot interfaces

- **[ROS 2 tool assistant](https://github.com/KIM-WAN-TAE/ros2-tool-assistant/blob/main/README.en.md)** · Distinguish “M3” from “3 cm” and normalize Korean tool aliases into a [validated command](https://github.com/KIM-WAN-TAE/ros2-tool-assistant/blob/main/llm_node/llm_node/commands.py).
- **[Gemma 3 for a temple guide](https://github.com/KIM-WAN-TAE/gemma-lora-gguf/blob/main/README.en.md)** · [Mask prompt tokens](https://github.com/KIM-WAN-TAE/gemma-lora-gguf/blob/main/supervision.py) for answer-only training, merge LoRA adapters and export a quantized GGUF model.

## Collaboration

- [ROBOTIS documentation · merged PR #136](https://github.com/ROBOTIS-GIT/docs/pull/136) · Documented the AI Worker screw-fastening task and GR00T N1.7 RL Token training with diagrams and videos.
- [Aris ice cream system](https://github.com/addinedu-advance-3rd/aris-repo-4/tree/main/aris_pkg/aris_pkg) · Team project integrating a robot arm, vision and ordering UI over ROS 2. [Package contribution](https://github.com/addinedu-advance-3rd/aris-repo-4/commit/ca98009)

## Awards and competitions

| Date | Event or organization | Result |
| --- | --- | --- |
| Aug 2026 | Accreditation Board for Engineering Education of Korea | **Minister of Education Award** |
| Jul 2026 | Institute of Control, Robotics and Systems | **Undergraduate Paper Award** · [Dual-arm packaging research](https://github.com/KIM-WAN-TAE/dual-arm-act-packing/blob/main/README.en.md) |
| Jun 2026 | Mechanical Engineering Capstone Design Fair | Top Excellence Award |
| May 2026 | Korean Society for Intellectual Property Education and Research | Outstanding Paper Award |
| Nov 2025 | [ZEUS Robot Challenge](https://github.com/KIM-WAN-TAE/soomac2.0/blob/master/README.en.md) | **Minister of Trade, Industry and Energy Award** |
| Nov 2025 | AIoT Capstone Design | Top Excellence Award |
| Nov 2025 | Korean Society for Intellectual Property Education and Research | Outstanding Paper Award |
| Jun 2025 | Robotic System Competition | **Grand Prize** |
| Nov 2024 | International University Student Creative Vehicle Competition | Finalist · 5th of 42 in qualifying |
| Dec 2023 | DACON News Article Layout Restoration Hackathon | Excellence Award · 5th of 120 |
| Oct 2023 | Seoul Software Academy, Learning Mate | Excellence Award |
| Nov 2021 | International University Student Creative Vehicle Competition | Silver Award |

## Research and presentations

- **2026 · First author** · Presented research on combining ACT imitation learning and MoveIt 2 motion planning for cosmetics packaging with a dual-arm robot using cycloidal reducers at the Institute of Control, Robotics and Systems.
- **2025 · First author** · Presented work on reinforcement learning for optimal routing of autonomous ships at ACK 2025.
- Reducing hallucinations in on-premises language models for intellectual property trial analysis
