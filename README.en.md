<h1 align="center">Wan Tae Kim</h1>

<p align="center">
  <strong>Robotics Software Engineer</strong><br>
  Robot Learning &nbsp; / &nbsp; Manipulation &nbsp; / &nbsp; Autonomous Driving<br>
  <sub>Mechanical, Robotics and Energy Engineering · Dongguk University</sub>
</p>

<p align="center">
  <a href="#-robotis">ROBOTIS</a> ·
  <a href="#-autonomous-driving">Autonomous driving</a> ·
  <a href="#-selected-projects">Projects</a> ·
  <a href="#-awards-and-competitions">Awards</a> ·
  <a href="#-research">Research</a> ·
  <a href="https://github.com/users/KIM-WAN-TAE/projects/1/views/2">Board</a>
</p>

I build perception and control systems for **robot arms and autonomous vehicles**. At ROBOTIS, I worked on the last few millimeters of a grasp. On the MACARON vision team, I worked on a different question at speed — where should the car go when a row of cones disappears?

<p align="center">
  <code>Python</code> <code>C++</code> <code>ROS 2</code> <code>PyTorch</code> <code>MuJoCo</code> <code>Isaac Sim</code>
</p>

<p align="center"><strong>Minister of Education Award</strong> <sub>2026</sub>　·　<strong>Minister of Trade, Industry and Energy Award</strong> <sub>2025</sub></p>

## 🦾 ROBOTIS

**Robotics Intern** · AI Worker & K1 · Jul–Dec 2026

<table width="100%">
<tr>
<td align="center" width="270" valign="top">
<sub>AI WORKER</sub><br>
<strong>10.4% → 60.4%</strong><br>
Fastening<br>
<a href="https://github.com/KIM-WAN-TAE/KIM-WAN-TAE/blob/main/ROBOTIS.md#01--bimanual-screw-fastening">Team trials ↗</a>
</td>
<td align="center" width="270" valign="top">
<sub>TWO ROBOTS</sub><br>
<strong>10 consecutive</strong><br>
missions<br>
<a href="https://github.com/KIM-WAN-TAE/KIM-WAN-TAE/blob/main/ROBOTIS.md#02--from-navigation-to-grasping">Nav2 + BT ↗</a>
</td>
<td align="center" width="270" valign="top">
<sub>K1 · MUJOCO</sub><br>
<strong>5% → 70%</strong><br>
Pour and reseal<br>
<a href="https://github.com/KIM-WAN-TAE/KIM-WAN-TAE/blob/main/ROBOTIS.md#07--pouring-water-and-resealing-the-bottle">DAPG ↗</a>
</td>
</tr>
</table>

**On hardware** · I collected demonstrations and integrated the fastening policy. Our team went from 5 to 29 successful fastenings in 48 trials per condition. For transport and collection, I used Nav2 and behavior trees to wait for a stable base before moving the arm.

**In training** · I tuned [GR00T N1.7 across three cameras](https://github.com/KIM-WAN-TAE/KIM-WAN-TAE/blob/main/ROBOTIS.md#03--grounding-a-task-in-three-camera-views) to find the requested object and tested [TT-RTC](https://github.com/KIM-WAN-TAE/KIM-WAN-TAE/blob/main/ROBOTIS.md#04--keeping-actions-continuous-through-inference-delay) to keep new predictions from overwriting committed actions.

**In simulation** · I isolated [drill insertion](https://github.com/KIM-WAN-TAE/KIM-WAN-TAE/blob/main/ROBOTIS.md#05--isolating-the-last-two-millimeters) in Isaac Sim and integrated [K1 walking and carrying](https://github.com/KIM-WAN-TAE/KIM-WAN-TAE/blob/main/ROBOTIS.md#06--walking-to-a-box-and-handing-off-to-the-arms) in MuJoCo. For pouring, I designed rewards that accounted for whether the cap stayed on after release. On the same 20 unseen layouts, video review showed that the policy completed the task once with behavior cloning alone and 14 times with DAPG added.

[**Read all seven engineering notes →**](https://github.com/KIM-WAN-TAE/KIM-WAN-TAE/blob/main/ROBOTIS.md)　·　[Internship board](https://github.com/users/KIM-WAN-TAE/projects/1/views/5)　·　[Merged PR #136](https://github.com/ROBOTIS-GIT/docs/pull/136)

## 🏎 Autonomous driving

**MACARON · Vision team**　 /　 Perception, decision-making and path planning

Our team placed **5th out of 42 teams in qualifying** and advanced to the 2024 International University Student Creative Vehicle Competition final. We finished within the 2 min 25 s qualifying limit.

| Field problem | My contribution | Implementation |
| :--- | :--- | :--- |
| **A row of cones disappears on a bend** | I selected the longer visible boundary and offset it along the local normal to recover the track centerline. | [LiDAR path planning](https://github.com/KIM-WAN-TAE/lidar-cone-tracking/blob/main/README.en.md) · [Geometry](https://github.com/KIM-WAN-TAE/lidar-cone-tracking/blob/main/track_geometry.py) |
| **A stationary object appears to move** | I matched VLP-16 clusters to camera detections and used GPS and IMU data to account for the vehicle’s own motion before comparing frames. | [Sensor fusion](https://github.com/KIM-WAN-TAE/autonomous-driving-sensor-fusion/blob/main/README.en.md) · [Sensor buffer](https://github.com/KIM-WAN-TAE/autonomous-driving-sensor-fusion/blob/main/sensor_sync.py) |
| **Traffic lights are hard to see** | I used two BRIO 4K cameras to reduce blind spots, varied lighting in the training data and checked signal colors inside YOLO boxes. | [Traffic light vision](https://github.com/KIM-WAN-TAE/traffic-light-vision/blob/main/README.en.md) · [YOLO labels](https://github.com/KIM-WAN-TAE/traffic-light-vision/blob/main/convert_labels.py) |
| **A single detection can be misleading** | I tracked stop, straight and left-turn observations separately. When signal timing was uncertain, the vehicle followed the observed signal. | [Intersection logic](https://github.com/KIM-WAN-TAE/ros-traffic-light-mission/blob/main/README.en.md) · [State updates](https://github.com/KIM-WAN-TAE/ros-traffic-light-mission/blob/main/src/traffic/signal_state.py) |

## 🛠 Selected projects

### `01`　[Dual-arm packing with ACT](https://github.com/KIM-WAN-TAE/dual-arm-act-packing/blob/main/README.en.md)

`Hardware` `LeRobot` `Imitation learning`　 **10 → 20 FPS**

I built a dual-arm robot for cosmetics packaging. The gripper hid the object just before contact. I moved the overhead camera from 90° to 45°, added a close-up view and doubled the recording rate by reading the leader and follower in parallel. Of five action horizons, 80 steps gave the most stable grasps in this experiment.

[Recording and policy switching](https://github.com/KIM-WAN-TAE/dual-arm-act-packing/blob/main/src/dual_arm/scripts/lerobot_record.py) · [Command tests](https://github.com/KIM-WAN-TAE/dual-arm-act-packing/blob/main/tests/test_commands.py) · [Hardware control](https://github.com/KIM-WAN-TAE/dual-arm-act-packing/blob/project/arm-control/README.en.md)

### `02`　[SooMAC · Grasp poses for blocks and tools](https://github.com/KIM-WAN-TAE/soomac2.0/blob/master/README.en.md)

`Team lead` `ROS 2` `RGB-D`　 **18/20 tool poses**

I led the robot arm team. I used RANSAC to fit each block’s top face and compared the two ends of each tool to locate its handle. In the separate block challenge, our team picked 24 of 41 blocks in five minutes and placed second among eight teams.

[My vision nodes](https://github.com/KIM-WAN-TAE/soomac2.0/blob/project/zeus-vision/README.en.md) · [Block detection commit](https://github.com/KIM-WAN-TAE/soomac2.0/commit/4fc963944) · [Tool delivery system](https://github.com/KIM-WAN-TAE/soomac2.0/blob/project/zeus-tools/README.en.md)

### `03`　[K1 · Bimanual water pouring](https://github.com/KIM-WAN-TAE/k1-mujoco-water-pouring/blob/main/README.en.md)

`MuJoCo` `PPO` `DAPG`　 **48 mirrored pairs**

To compare both hands under matched conditions, I mirrored bottle and cup placements. From 161 attempts, I kept 96 teacher demonstrations where both sides of each pair met the 75–85 mL target. The public dataset checker flags missing partners and out-of-range pours.

[Dataset checks](https://github.com/KIM-WAN-TAE/k1-mujoco-water-pouring/blob/main/validation/dataset.py) · [PPO and DAPG training](https://github.com/KIM-WAN-TAE/k1-mujoco-water-pouring/blob/main/policy/pipeline.py)

## 🏆 Awards and competitions

**11 awards and one competition final** · 2021–2026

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

## 📚 Research

**2026　 /　 First author · Undergraduate Paper Award**

I combined ACT imitation learning and MoveIt 2 motion planning for cosmetics packaging on a dual-arm robot with cycloidal reducers. I presented this work at the Institute of Control, Robotics and Systems.

**2025　 /　 First author · ACK 2025**

I designed a reinforcement learning environment for autonomous ships and compared agents on their ability to find safe, efficient routes.

I also studied how to reduce hallucinations in on-premises language models used to analyze intellectual property cases.

## 🔎 Language models and robot interfaces

- **[ROS 2 tool assistant](https://github.com/KIM-WAN-TAE/ros2-tool-assistant/blob/main/README.en.md)** · Distinguish “M3” from “3 cm” and normalize Korean tool aliases into a [validated command](https://github.com/KIM-WAN-TAE/ros2-tool-assistant/blob/main/llm_node/llm_node/commands.py).
- **[Gemma 3 for a temple guide](https://github.com/KIM-WAN-TAE/gemma-lora-gguf/blob/main/README.en.md)** · [Mask prompt tokens](https://github.com/KIM-WAN-TAE/gemma-lora-gguf/blob/main/supervision.py) for answer-only training, merge LoRA adapters and export a quantized GGUF model.
- **[Aris ice cream system](https://github.com/addinedu-advance-3rd/aris-repo-4/tree/main/aris_pkg/aris_pkg)** · Helped integrate the arm, vision and ordering interface over ROS 2. [Package contribution](https://github.com/addinedu-advance-3rd/aris-repo-4/commit/ca98009)

---

<p align="center">
  <a href="https://github.com/users/KIM-WAN-TAE/projects/1/views/1">Project index</a>
  &nbsp; · &nbsp; <a href="https://github.com/users/KIM-WAN-TAE/projects/1/views/3">Verified work</a>
  &nbsp; · &nbsp; <a href="https://github.com/users/KIM-WAN-TAE/projects/1/views/4">Next experiments</a>
</p>
