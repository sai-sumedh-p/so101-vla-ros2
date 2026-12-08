# Autonomous Vision-Language-Action (VLA) Robotic Manipulation (SO-ARM101)

![ROS 2](https://img.shields.io/badge/ROS_2-Lyrical-22314E?logo=ros&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-26.04_LTS-E95420?logo=ubuntu&logoColor=white)
![Sim](https://img.shields.io/badge/Sim-Isaac_Sim_%7C_MuJoCo-76B900?logo=nvidia&logoColor=white)
![AI](https://img.shields.io/badge/Physical_AI-LeRobot_(ACT_%7C_SmolVLA)-FFD21E?logo=huggingface&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-blue.svg)

> **An autonomous, vision-guided 6-DOF robotic arm (3D-printed LeRobot SO-ARM101) using ROS 2 Lyrical, MoveIt 2, and NVIDIA Isaac Sim to pick, sort, and organize tabletop objects without hard-coded coordinates.**

<!-- Replace this placeholder once you save a compressed GIF in media/demo.gif -->
![Demo Preview](media/demo.gif)

---

## Overview
- **Zero Hard-Coded Coordinates:** Uses Imitation Learning (**ACT**) and Vision-Language-Action (**SmolVLA**) policies alongside a **YOLO** perception baseline.
- **Modular ROS 2 Architecture:** Built on **Ubuntu 26.04 LTS**, **ROS 2 Lyrical Luth**, **MoveIt 2**, and `ros2_control`.
- **Sim-to-Real Digital Twin:** Primary simulation in **NVIDIA Isaac Sim** (with **MuJoCo** backup) synced to a physical 3D-printed SO-ARM101 manipulator.

## Hardware & Software Stack
| Layer | Stack |
| :--- | :--- |
| **Manipulator** | 3D-Printed 6-DOF LeRobot SO-ARM101 + 6x Feetech STS3215 Servos + Waveshare UART Board |
| **Vision** | Dual USB Webcams (Overhead Workspace + Wrist-Mounted Camera) |
| **Middleware & Control** | Ubuntu 26.04 LTS, ROS 2 Lyrical Luth, MoveIt 2, `ros2_control` |
| **Simulation** | NVIDIA Isaac Sim (Primary), MuJoCo (Backup) |
| **AI & Perception** | Hugging Face LeRobot (ACT, SmolVLA), YOLO, Experiment/Telemetry Logging |

## Repository Structure
- `ros2_ws/src/` — Modular ROS 2 packages (`so101_description`, `so101_moveit_config`, `so101_hardware`, `so101_perception`, `so101_vla_bridge`)
- `sim/` — NVIDIA Isaac Sim (`isaac_sim/`) and MuJoCo (`mujoco/`) environments
- `docs/` — Architecture diagrams, BOM & assembly notes, and benchmark logs
- `media/` — Compressed demo GIFs and screenshots
- `scripts/` — Setup and utility scripts

## Quick Start

    git clone https://github.com/sai-sumedh-p/so101-vla-ros2.git
    cd so101-vla-ros2/ros2_ws
    rosdep install --from-paths src --ignore-src -r -y
    colcon build --symlink-install
    source install/setup.bash

## Datasets & Trained Checkpoints
*(Large datasets and model weights are hosted externally on Hugging Face Hub to keep this repository lightweight.)*
- **Dataset:** `[Add Hugging Face Dataset Link]`
- **Model Checkpoints (ACT / SmolVLA):** `[Add Hugging Face Model Link]`

## Project Roadmap
- [x] Repository setup & architecture planning
- [ ] **Review 1 (Dec 18, 2026):** SO-ARM101 URDF + MoveIt 2 + simulation digital twin + 3D-printed physical arm assembly
- [ ] **Review 2 (Feb 12, 2027):** Physical `ros2_control` + YOLO baseline + initial sim-to-real policy
- [ ] **Final Completion (Mar 15, 2027):** Full Physical AI manipulation + quantitative benchmarks

## Team
- **Sai Sumedh** (Project Lead) — [@sai-sumedh-p](https://github.com/sai-sumedh-p)
- **Teammate 2** — `[GitHub Link]`
- **Teammate 3** — `[GitHub Link]`
- **Teammate 4** — `[GitHub Link]`
