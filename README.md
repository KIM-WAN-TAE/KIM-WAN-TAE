<p><picture>
  <source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="media/profile-small-dark.svg">
  <source media="(max-width: 767px)" srcset="media/profile-small.svg">
  <source media="(prefers-color-scheme: dark)" srcset="media/profile-dark.svg">
  <img alt="Wan Tae Kim · Robotics Software Engineer | SG2 controller replay at 100 Hz with a 30 ms gap" src="media/profile.svg">
</picture></p>

### Physical AI · IL + RL

**ROBOTIS internship · Screw insertion**\
I collected demonstrations for [imitation learning][il] and integrated a policy refined with [reinforcement learning][rl]. For [SG2][timing], I interpolated 15 Hz actions at 100 Hz and tested [30 ms delay recovery][replay]. For [F2][f2], I verified a common 20 mm insertion stroke across 11 approach paths.

[Dual-arm packing][pack] — Doubled ACT recording from **10 to 20 FPS** by reading actions and observations in parallel.\
[K1 box transport][carry] — Mapped 23 joints by name to switch from walking to grasping in MuJoCo.\
[K1 water pouring][pour] — Initialized PPO and DAPG from the same policy trained on demonstrations.

### Service robots · Robotics Bootcamp

[Aris][aris] — Built a ROS 2 state machine for ice cream orders and [paused the arm][pause] when a hand came close.\
[Storagy][storagy] — Used Nav2 for indoor delivery and ArUco markers to align the robot for pickup.

### Robot vision and language

[ZEUS][blocks] — Estimated block poses from depth and identified [tool handles][zeus] by comparing both ends.\
[Tool assistant][tools] — Routed measurements and tool requests to separate ROS 2 topics.\
[Bongeunsa guide][guide] — Masked prompt tokens so Gemma 3 learned only from the guide’s answers.

### Autonomous driving · MACARON

[Sensor fusion][fusion] — Corrected for vehicle motion when tracking objects with cameras and LiDAR.\
[Traffic lights][lights] — Classified signal colors in HSV and [counted consecutive detections][signals] to filter flicker.\
[Cone tracking][cones] — Estimated the track centerline from a single visible row of cones.

[il]: https://github.com/KIM-WAN-TAE/cyclo_intelligence/blob/baab55c1799b48ff847c85696be0e37cc1ebeda4/cyclo_brain/algorithm/rl/rlt/stage2.py#L806-L857
[rl]: https://github.com/KIM-WAN-TAE/cyclo_intelligence/blob/baab55c1799b48ff847c85696be0e37cc1ebeda4/cyclo_brain/algorithm/rl/rlt/stage2.py#L923-L978
[timing]: https://github.com/KIM-WAN-TAE/sg2-screw-insertion/blob/5834e57d7010d2f74cd6dd44196902f5a451bf86/runtime/main_runtime/tt_rtc_timeline.py#L215-L264
[replay]: https://github.com/KIM-WAN-TAE/sg2-screw-insertion/blob/5834e57d7010d2f74cd6dd44196902f5a451bf86/replay_timing.py#L7-L38
[f2]: https://github.com/KIM-WAN-TAE/f2-screw-insertion/blob/ef6488ed9510d86613fbe9cec10312f514d7493e/verify_path.py#L24-L54
[pack]: https://github.com/KIM-WAN-TAE/dual-arm-act-packing/blob/a9437c99c367822e8cd94e6d0411f033b66e1c94/src/dual_arm/scripts/lerobot_record.py#L799-L816
[carry]: https://github.com/KIM-WAN-TAE/k1-mujoco-fetchman-xr1/blob/aac5b88550caa3bb7e0df60f707176efed671fd9/robot_state.py#L10-L27
[pour]: https://github.com/KIM-WAN-TAE/k1-mujoco-water-pouring/blob/4f3203fb19457296967b85a16acf8c485e25d807/policy/pipeline.py#L119-L130
[aris]: https://github.com/addinedu-advance-3rd/aris-repo-4/blob/bda747275834423c3b8a5dcb28a605c00573eab0/aris_pkg/aris_pkg/main/main_process.py#L453-L485
[pause]: https://github.com/addinedu-advance-3rd/aris-repo-4/blob/bda747275834423c3b8a5dcb28a605c00573eab0/aris_pkg/aris_pkg/main/main_process.py#L380-L394
[storagy]: https://github.com/addinedu-advance-3rd/storagy_4#readme
[blocks]: https://github.com/KIM-WAN-TAE/soomac2.0/blob/a520a4f2e1e5291635126831accaa8d7875ba59d/src/vision_node/vision_node/block_detect_node.py#L79-L104
[zeus]: https://github.com/KIM-WAN-TAE/soomac2.0/blob/a520a4f2e1e5291635126831accaa8d7875ba59d/src/vision_node/vision_node/tool_detect.py#L143-L194
[tools]: https://github.com/KIM-WAN-TAE/ros2-tool-assistant/blob/8d9100ce3161519e8e50a1820127c1c70a69c983/llm_node/llm_node/ros2_chat_node.py#L93-L118
[guide]: https://github.com/KIM-WAN-TAE/gemma-lora-gguf/blob/24c6046bf32c088e6a33e4aa875cf35f8c11281c/supervision.py#L4-L10
[fusion]: https://github.com/KIM-WAN-TAE/autonomous-driving-sensor-fusion/blob/0734ad50b599207b5cf2971c0f4c00f423d7977d/fusion_node.py#L193-L304
[lights]: https://github.com/KIM-WAN-TAE/traffic-light-vision/blob/dd5c132e73d1308dccdb27099dcfea3a367ecdb1/color_bgr2hsv_detect.py#L7-L29
[signals]: https://github.com/KIM-WAN-TAE/ros-traffic-light-mission/blob/a4a91b2613d8e55767268be88d223c108b90f6bc/src/traffic/signal_state.py#L4-L12
[cones]: https://github.com/KIM-WAN-TAE/lidar-cone-tracking/blob/5078e93f2d3386376935c27727d257d37ba72750/track_geometry.py#L27-L46
