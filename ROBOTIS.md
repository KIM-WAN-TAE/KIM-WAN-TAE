[← Wan Tae Kim](https://github.com/KIM-WAN-TAE)　 /　 **ROBOTIS**　 /　 July – December 2026

# From camera observations to physical contact

During my internship, I worked on AI Worker and the K1 humanoid. A recurring problem was deciding when a robot was ready for its next action. A navigation goal could be reached while the base was still moving. A drill could touch a screw without fastening it. A cap could look closed until the fingers let go.

I used separate checks for each transition. The seven projects below describe my contribution and the evidence available for each result.

[Hardware](#hardware) · [Robot learning](#robot-learning) · [Simulation](#simulation)

## Hardware

### 01 · Bimanual screw fastening

**AI Worker · GR00T N1.7 · RL Token**

One arm held the motor while the other operated the drill. The bit could reach the screw and still slip. I collected bimanual demonstrations, distinguished policy predictions from commands actually sent during operator interventions, integrated the trained policy and checked fastening on the robot.

The team counted a trial as successful only when the screw was fastened. The baseline completed **5 of 48 trials**. With reinforcement learning, the robot completed **29 of 48**, a gain of 50 percentage points. Among those 29 successes, the average time from first contact to withdrawal was **4.10 seconds**. That interval excludes the approach.

I also documented the training and evaluation procedure in the [ROBOTIS technical story](https://github.com/ROBOTIS-GIT/docs/blob/f222deab7546f659c06043b4a40df101dfa8d4f1/docusaurus/technical-story/ai-worker-gr00t-rl-training.mdx), merged in [PR #136](https://github.com/ROBOTIS-GIT/docs/pull/136).

[SG2 operator handoff](https://github.com/KIM-WAN-TAE/sg2-screw-insertion/blob/main/README.en.md) · [F2 insertion trajectories](https://github.com/KIM-WAN-TAE/f2-screw-insertion/blob/main/README.en.md)

### 02 · From navigation to grasping

**Two physical robots · ROS 2 · Nav2 · Behavior Trees · Open-RMF**

A robot arriving at a shelf could still be settling when its arm started to move. I tuned the final approach and integrated a Behavior Tree that checked position, heading and sustained low speed before handing control to the arm. Joint error and gripper feedback determined when the mission could advance.

The two robots completed **10 consecutive transport and collection cycles** in the hardware trial. I checked destination conflicts separately in simulation. When both robots requested one location, the dispatcher assigned an alternative or held the second request. A separate Nav2 obstacle test finished 9.1 cm from the goal.

## Robot learning

### 03 · Grounding a task in three camera views

**GR00T N1.7 · Vision-language models · PyTorch**

The head camera might show the whole bottle while a wrist camera sees only an edge. I aligned demonstrations, camera frames and object masks, then compared how each view contributed to training. A small visible fragment needed different handling from a view containing only background.

I compared image patches with the current instruction and adjusted foreground criteria by camera. A synthetic GPU check included all three views and produced gradients for every trainable parameter. That check verified the training path. Grasp performance requires a separate physical evaluation.

### 04 · Keeping actions continuous through inference delay

**TT-RTC · Bimanual policies**

A controller can already be executing part of a motion when the next prediction arrives. I integrated the tuned vision model, tested delays from zero to six steps and checked that the policy preserved commands already committed to the robot.

For a 32-step prediction with six committed actions, the learning objective covers the remaining 26 steps. I verified the saved model against the tuned weights. All **494 tensors** matched after reload, and **72 software tests** passed for TT-RTC behavior. These counts describe software checks.

[Replay a 30 ms inference gap at 100 and 200 Hz](https://github.com/KIM-WAN-TAE/sg2-screw-insertion/blob/main/replay_timing.py)

## Simulation

### 05 · Isolating the last two millimeters

**Isaac Sim · Inverse kinematics · Contact evaluation**

To study failures after reaching the screw, I isolated insertion from the initial approach. A teacher controller brought the tool to about 2 mm before contact. The policy then corrected the right arm while the left arm held the workpiece steady.

I checked contact, forward travel, rotation and seating after withdrawal. In one passing rollout, the tool advanced **3.67 mm** after contact and turned **8.18 revolutions**. The screw remained seated for two seconds after withdrawal. This is a single insertion example with a prepared start state.

### 06 · Walking to a box and handing off to the arms

**K1 · MuJoCo · FetchMan · SONIC · XR-1**

I connected visual approach planning, walking and two-arm manipulation. The approach target updated as the box moved. Before handing control to the arms, I checked body velocity and foot contact. In the demonstration design, I kept operator targets, measured joint states and applied commands separate.

| Test | What passed |
| --- | --- |
| Box moved once during approach | **69 of 75** trials reached alignment. |
| Stationary box, 10 integrated trials | **10** reached the shelf, **9** lifted the box, **5** carried it and **3** completed placement. |

The largest loss occurred between lifting and carrying. That made grip retention during walking the next issue to investigate. The two tests used different scenarios and success criteria.

[K1 source, Case 02 video and offline checks](https://github.com/KIM-WAN-TAE/k1-mujoco-fetchman-xr1/blob/main/README.en.md) · [Per-trial outcomes](https://github.com/KIM-WAN-TAE/k1-mujoco-fetchman-xr1/blob/main/results/cases.csv)

### 07 · Pouring water and resealing the bottle

**K1 · MuJoCo · Four-finger hands · Behavior cloning and DAPG**

A robot could pour the right amount yet leave the cap loose. I designed rewards for bottle and cap alignment, thread engagement and stability after release. I compared behavior cloning (BC) with BC followed by demonstration-augmented policy gradient (DAPG) training.

In a video review of the **same 20 unseen layouts**, BC completed the full task once. BC plus DAPG completed it **14 times**. In one layout both policies poured successfully, but only the second secured the cap. This is why I scored the full sequence through release.

The [public K1 repository](https://github.com/KIM-WAN-TAE/k1-mujoco-water-pouring/blob/main/README.en.md) documents a separate set of 96 mirrored teacher demonstrations and the training pipeline. The 20-layout review above is a separate experiment.

---

[Back to the portfolio](https://github.com/KIM-WAN-TAE) · [Public projects](https://github.com/users/KIM-WAN-TAE/projects/1/views/1)
