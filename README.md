<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/profile-dark.svg">
  <img alt="Wan Tae Kim · Robotics Software Engineer" src="media/profile.svg">
</picture></p>

<h3><picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/physical-ai-dark.svg">
  <img alt="01 · Physical AI" src="media/physical-ai.svg">
</picture></h3>

- **[ROBOTIS internship · SG2][sg2]** — Interpolated 15 Hz policy outputs for 100 Hz arm control during screw insertion.
- **[Dual-arm packing][act]** — Raised the ACT recording rate from **10 to 20 FPS** by reading actions and observations in parallel.
- **[K1 humanoid][k1]** — Mapped **23 joints** between walking and grasping controllers in MuJoCo.
- **[K1 water pouring][pouring]** — Trained PPO and DAPG from the same starting policy learned from demonstrations.

<h3><picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/robotics-dark.svg">
  <img alt="02 · Robotics" src="media/robotics.svg">
</picture></h3>

- **[ZEUS grasping][blocks]** — Estimated block poses from depth images and [identified tool handles][tools] by comparing both ends.
- **[ROS 2 tool assistant][assistant]** — Routed `12 cm` as a measurement and `M3` as a tool request.

<h3><picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/autonomous-driving-dark.svg">
  <img alt="03 · Autonomous Driving" src="media/autonomous-driving.svg">
</picture></h3>

- **[Sensor fusion][fusion]** — Matched camera detections to LiDAR clusters to track objects as the vehicle moved.
- **[Cone tracking][cones]** — Estimated the track centerline from a single visible row of cones.

[sg2]: https://github.com/KIM-WAN-TAE/sg2-screw-insertion/blob/main/runtime/main_runtime/tt_rtc_timeline.py#L215-L264
[act]: https://github.com/KIM-WAN-TAE/dual-arm-act-packing/blob/main/src/dual_arm/scripts/lerobot_record.py#L803-L808
[k1]: https://github.com/KIM-WAN-TAE/k1-mujoco-fetchman-xr1/blob/main/robot_state.py#L20-L27
[pouring]: https://github.com/KIM-WAN-TAE/k1-mujoco-water-pouring/blob/main/policy/pipeline.py#L119-L125
[blocks]: https://github.com/KIM-WAN-TAE/soomac2.0/blob/project/zeus-vision/src/vision_node/vision_node/block_detect_node.py#L79-L104
[tools]: https://github.com/KIM-WAN-TAE/soomac2.0/blob/project/zeus-vision/src/vision_node/vision_node/tool_detect.py#L143-L194
[assistant]: https://github.com/KIM-WAN-TAE/ros2-tool-assistant/blob/main/llm_node/llm_node/ros2_chat_node.py#L93-L118
[fusion]: https://github.com/KIM-WAN-TAE/autonomous-driving-sensor-fusion/blob/main/fusion_node.py#L193-L304
[cones]: https://github.com/KIM-WAN-TAE/lidar-cone-tracking/blob/main/track_geometry.py#L27-L46
