# Hi there, I'm Nathan

I’m an Electrical Engineering student focused on control and robotics.

## What I Work On

#### [Multi-Robot Motion Planning Research](https://github.com/NathanPadhy/Constrained-Multi-Robot-Transport-)

- Researching motion planning for cooperative transport of a shared rigid payload with multiple mobile robots.
- Implemented a centralized kinodynamic RRT baseline in C++/OMPL with constraint correction for independently sampled robot controls.
- Currently developing a payload-centric planner in Python that samples linear and angular accelerations and derives compatible robot motions through rigid-body kinematics.
- Evaluating trajectory feasibility through robot speed and turn-rate limits, obstacle checks, and an interactive simulation with trajectory playback.


#### [Safe VLM-Guided Laboratory Manipulator](https://github.com/NathanPadhy/Safe-VLM-Guided-Labratory_Manipulator)

- Built a closed-loop MuJoCo simulation where Qwen3-VL uses camera images, simulator state, and lab protocols to guide test-tube sorting.
- Added a pose-based check that pauses sorting for a fallen tube and verifies its placement in a hazard bin before sorting resumes.


#### [Robotic Microscopy & Automation for Quantum Materials Research](https://github.com/NathanPadhy/Robotic-Microscopy-Automation)

- Designing robotic arm algorithms and motion planning for automated chip pickup and microscope placement.
- Developed CAD models for modular trays that hold graphene and hexagonal boron nitride (hBN) chips for robotic transfer to a microscope stage.
- Annotated RGB microscopy images to build a training dataset for an Ultralytics YOLO11 model to detect suitable graphene flakes.


#### [SLAM and Localization](https://github.com/NathanPadhy/ROS2-SLAM)

- Working with a physical ROS2 differential-drive robot platform using LiDAR and wheel odometry.
  - SLAM Toolbox for localization and occupancy mapping
  - RViz visualization of robot pose and mapping progress
  - Building the localization stack used for future physical planner testing

#### [Computer Vision - Habit Detection System](https://github.com/NathanPadhy/CV-Habit-Detection-System)

- Used Google MediaPipe + Python to develop a simple bad-habit detection algorithm.
  - Pose estimation and behavior detection
  - Keypoint-based detection logic

---

**Tools**

- ROS2
- MuJoCo
- Gymnasium RL environment
- Stable-Baselines3
- OMPL
- MoveIt 2
- SLAM Toolbox
- MATLAB
- Altera Quartus
- NI Multisim

**Languages**

- C / C++
- Python
- Verilog
- TypeScript
