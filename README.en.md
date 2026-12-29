[한국어](README.md) · **English**

# Wan Tae Kim <sub>김완태</sub>

**Robotics · Robot Learning**　/　Mechanical, Robotics and Energy Engineering, Dongguk University

I build systems that connect perception to robot manipulation. On hardware, I work on synchronizing camera observations and motor commands. In simulation, I compare behavior across mirrored task layouts.

| [Hardware · ACT for dual-arm packing](https://github.com/KIM-WAN-TAE/dual-arm-act-packing/blob/main/README.en.md) | [Simulation · K1 bimanual water pouring](https://github.com/KIM-WAN-TAE/k1-mujoco-water-pouring/blob/main/README.en.md) |
| :--- | :--- |
| [![Physical grasping experiment](media/packing.gif)](https://github.com/KIM-WAN-TAE/dual-arm-act-packing/blob/main/README.en.md) | [![K1 teacher trajectory replay in MuJoCo](media/pouring.gif)](https://github.com/KIM-WAN-TAE/k1-mujoco-water-pouring/blob/main/README.en.md) |
| **10 → 20 FPS** · Parallel leader and follower reads doubled the recording rate on the experimental rig. | **48 mirrored pairs · 96 demonstrations** · Collected paired training layouts around an 80 mL target. |
| [Recording and policy switching](https://github.com/KIM-WAN-TAE/dual-arm-act-packing/blob/main/src/dual_arm/scripts/lerobot_record.py) · [Tests](https://github.com/KIM-WAN-TAE/dual-arm-act-packing/blob/main/tests/test_commands.py) | [PPO and DAPG](https://github.com/KIM-WAN-TAE/k1-mujoco-water-pouring/blob/main/policy/pipeline.py) · [Dataset checks](https://github.com/KIM-WAN-TAE/k1-mujoco-water-pouring/blob/main/validation/dataset.py) |

<sub>Left, a physical grasping experiment. Right, a teacher demonstration replayed in MuJoCo. Open either preview for the full demo and evaluation conditions.</sub>

## 3D perception and grasp poses

For the [SooMAC team project](https://github.com/KIM-WAN-TAE/soomac2.0/blob/master/README.en.md), I fit block faces with RANSAC and aligned the PCA axis to a camera reference to prevent sign flips. For tools, I compared the two ends of each mask to distinguish handle from tip. [Block detection commit](https://github.com/KIM-WAN-TAE/soomac2.0/commit/4fc963944) · [Tool orientation code](https://github.com/KIM-WAN-TAE/soomac2.0/blob/zeus_wt/src/vision_node/vision_node/tool_detect.py)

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

## Awards and research

| Year | Selected achievements |
| --- | --- |
| 2025 | Minister of Trade, Industry and Energy Award, ZEUS Robot Challenge · Grand Prize, Robotic System Competition |
| 2025 | Top Prize, AIoT Capstone Design · Outstanding Paper Award, Korean intellectual property education research society |
| 2024 | Fifth in qualifying and advanced to the final at the international student vehicle competition |
| 2023 | Excellence Award, fifth place in the DACON news layout restoration hackathon |

My collaborative research covers reinforcement learning for autonomous ship routing and hallucination reduction in intellectual property trial analysis with on-premises small language models.
