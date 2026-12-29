<h1 align="center">Wan Tae Kim</h1>

<p align="center">
  <strong>Robotics Software Engineer</strong><br>
  Robot Learning · Manipulation · Autonomous Driving · 3D Perception
</p>

This profile is organized by project category. Each repository keeps its own
runtime, experiments, and reproduction instructions.

## Robot manipulation and learning

| Repository | Focus |
| --- | --- |
| [k1-mujoco-fetchman-xr1](https://github.com/KIM-WAN-TAE/k1-mujoco-fetchman-xr1) | FetchMan locomotion and XR-1 bimanual box handling in MuJoCo |
| [k1-mujoco-water-pouring](https://github.com/KIM-WAN-TAE/k1-mujoco-water-pouring) | Bimanual water-pouring simulation with PPO and DAPG |
| [dual-arm-act-packing](https://github.com/KIM-WAN-TAE/dual-arm-act-packing) | ACT imitation learning for dual-arm packing |
| [soomac2.0](https://github.com/KIM-WAN-TAE/soomac2.0) | RGB-D grasp-pose estimation for blocks and tools |

## Robot operation and teleoperation

| Repository | Focus |
| --- | --- |
| [f2-screw-insertion](https://github.com/KIM-WAN-TAE/f2-screw-insertion) | F2 drill approach planning with 11 insertion paths |
| [sg2-screw-insertion](https://github.com/KIM-WAN-TAE/sg2-screw-insertion) | SG2 relative teleoperation and TT-RTC timing |
| [ros2-tool-assistant](https://github.com/KIM-WAN-TAE/ros2-tool-assistant) | Korean voice/web commands translated into ROS 2 actions |

`f2-screw-insertion` and `sg2-screw-insertion` share the `waypoint_telep`
foundation, but retain separate robot-specific adapters and configuration.

## Autonomous driving and perception

| Repository | Focus |
| --- | --- |
| [autonomous-driving-sensor-fusion](https://github.com/KIM-WAN-TAE/autonomous-driving-sensor-fusion) | Camera, LiDAR, GPS, and IMU synchronization and fusion |
| [lidar-cone-tracking](https://github.com/KIM-WAN-TAE/lidar-cone-tracking) | Cone-boundary tracking and path generation from LiDAR |
| [traffic-light-vision](https://github.com/KIM-WAN-TAE/traffic-light-vision) | YOLO label conversion and HSV traffic-light classification |
| [ros-traffic-light-mission](https://github.com/KIM-WAN-TAE/ros-traffic-light-mission) | Dual-camera traffic-light state decisions in ROS 1 |

## Generative AI and model tooling

| Repository | Focus |
| --- | --- |
| [gemma-lora-gguf](https://github.com/KIM-WAN-TAE/gemma-lora-gguf) | Gemma 3 LoRA training, adapter merge, and GGUF export |

## Archived or upstream repositories

These repositories are kept for history or upstream reference rather than as
current portfolio projects.

| Repository | Note |
| --- | --- |
| [ai_worker](https://github.com/KIM-WAN-TAE/ai_worker) | Fork |
| [cyclo_intelligence](https://github.com/KIM-WAN-TAE/cyclo_intelligence) | Fork |
| [docs](https://github.com/KIM-WAN-TAE/docs) | Fork |
| [carla](https://github.com/KIM-WAN-TAE/carla) | Fork |

## Repositories that share code

- `waypoint_telep` is intentionally maintained in the F2 and SG2 repositories
  because the common planner is paired with different hardware adapters.
- Common behavior should be changed in both implementations only when the
  interface is compatible; robot-specific configuration stays local.
- Exact duplicate files inside a single experiment are treated as generated
  snapshots until their import and artifact paths are migrated.

## Links

- [ROBOTIS internship notes](https://github.com/KIM-WAN-TAE/KIM-WAN-TAE/blob/main/ROBOTIS.md)
- [All projects](https://github.com/users/KIM-WAN-TAE/projects/1/views/1)
