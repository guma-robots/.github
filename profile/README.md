<div align="center">
  <img src="https://www.lllrobots.com/assets/github-media/hero_banner_guma_unitree.png" alt="GUMA Robots — Open-Source Software Stack for Unitree Robots" width="100%">
  <h1>GUMA Robots</h1>
  <p><strong>Open-source runnable engineering stack for Unitree G1, H2-X, R1, Go2, As2-W &amp; B2 robots — browser 9-layer semantic map editor + Nav2 KeepoutFilter exporter, Quest 3 WebXR + 7-DoF IK + MuJoCo/SDK2 teleop, local HTTP/SSE/WebSocket control bridge, and ROS 2 CycloneDDS recipes.</strong></p>
  <p>
    <span>🌎 <strong>English</strong></span> |
    <a href="https://github.com/guma-robots/guma-unitree-devkit/blob/main/README_zh.md">🇨🇳 简体中文</a>
  </p>
  <p>
    <a href="https://github.com/guma-robots/guma-unitree-devkit/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-Apache_2.0_%7C_MIT-2563EB?style=flat-square" alt="License"></a>
    <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.10+"></a>
    <img src="https://img.shields.io/badge/Unitree-G1%20%7C%20H2--X%20%7C%20R1%20%7C%20Go2%20%7C%20As2--W%20%7C%20B2--Ex-0F172A?style=flat-square" alt="Unitree Whole Robots">
  </p>
  <p>
    <a href="#-real-hardware-demos"><strong>Real-Hardware Demos</strong></a> ·
    <a href="#-core-repositories"><strong>Core Repositories</strong></a> ·
    <a href="#-supported-unitree-robots"><strong>Supported Robots</strong></a> ·
    <a href="#-hardware-safety-note"><strong>Safety</strong></a> ·
    <a href="#-license--maintainer"><strong>License</strong></a>
  </p>
</div>

## 🎬 Real-Hardware Demos

> Click any animation below to watch the full **1080p HD** clip.

<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://www.lllrobots.com/assets/github-media/vid_g1_stage_choreo_1080p.mp4"><img src="https://www.lllrobots.com/assets/github-media/gif_g1_stage_choreo.gif" width="100%" alt="Unitree G1 Multi-Robot Stage Choreography"></a><br>
      <strong>Unitree G1 Multi-Robot Choreography</strong><br><sub>Synchronized multi-G1 stage routines</sub>
    </td>
    <td align="center" width="50%">
      <a href="https://www.lllrobots.com/assets/github-media/vid_g1_battle_1080p.mp4"><img src="https://www.lllrobots.com/assets/github-media/gif_g1_battle.gif" width="100%" alt="Unitree G1-Boxing Live Arena Battle"></a><br>
      <strong>Unitree G1 Dynamic Sparring</strong><br><sub>Dual-humanoid real-time balance &amp; recovery</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="https://www.lllrobots.com/assets/github-media/vid_g1_box_carrying_1080p.mp4"><img src="https://www.lllrobots.com/assets/github-media/gif_g1_box_carrying.gif" width="100%" alt="Unitree G1 Autonomous Box Carrying"></a><br>
      <strong>Unitree G1 Autonomous Box Carrying</strong><br><sub>Whole-body loco-manipulation with workspace &amp; payload limits</sub>
    </td>
    <td align="center" width="50%">
      <a href="https://www.lllrobots.com/assets/github-media/vid_g1_teleop_sonic_1080p.mp4"><img src="https://www.lllrobots.com/assets/github-media/gif_g1_teleop_sonic.gif" width="100%" alt="Quest 3 + SONIC Whole-Body Teleoperation"></a><br>
      <strong>Quest 3 WebXR + 7-DoF IK Teleop (<code>v2.0.0</code>)</strong><br><sub>Browser/Quest 3 WebXR console, 7-DoF DLS IK, MuJoCo 3.10/4.0 &amp; <code>rt/arm_sdk</code></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="https://www.lllrobots.com/assets/github-media/vid_semantic_map_studio_1080p.mp4"><img src="https://www.lllrobots.com/assets/github-media/gif_semantic_map_studio.gif" width="100%" alt="9-Layer Semantic Map Editor and Nav2 KeepoutFilter"></a><br>
      <strong>9-Layer Semantic Map Editor &amp; Nav2 (<code>v2.0.0</code>)</strong><br><sub>Browser map editor, ROS 2 <code>.pgm/.yaml</code> &amp; <code>.pcd</code> import, Nav2 <code>KeepoutFilter</code> export &amp; multi-floor A*</sub>
    </td>
    <td align="center" width="50%">
      <a href="https://www.lllrobots.com/assets/github-media/vid_as2w_oilfield_mission_1080p.mp4"><img src="https://www.lllrobots.com/assets/github-media/gif_as2w_oilfield_mission.gif" width="100%" alt="Unitree As2-W Oilfield Inspection Digital Twin"></a><br>
      <strong>Industrial Quadruped Patrol (As2-W / B2-Ex)</strong><br><sub>Oilfield &amp; substation autonomous patrol routes with hazard zones</sub>
    </td>
  </tr>
</table>

## ⭐ Core Repositories

Start with **`guma-unitree-devkit` (`v1.3.0`)** (unified CLI, `ROS 2` CycloneDDS Docker setup, MuJoCo &amp; `unitree_sdk2_python` recipes) or run any of the standalone `v2.0.0` tools directly:

| Repository | Scope | License |
| --- | --- | --- |
| 🏆 **[`guma-unitree-devkit`](https://github.com/guma-robots/guma-unitree-devkit)** (`v1.3.0`) | **GUMA Unitree Toolkit** — unified `guma` CLI, ROS 2 Humble + CycloneDDS 0.10.x Docker recipe, MuJoCo G1 PD guard &amp; `unitree_sdk2_python` state monitor | `Apache-2.0` |
| 🧱 **[`unitree-layered-semantic-map`](https://github.com/guma-robots/unitree-layered-semantic-map)** (`v2.0.0`) | Local browser 9-layer semantic map editor (`unitree-semantic-map edit`), ROS 2 `.pgm/.yaml` &amp; ASCII `.pcd` importer, Nav2 `KeepoutFilter` + `FollowWaypoints` exporter &amp; multi-floor A* router | `Apache-2.0` |
| 🧱 **[`unitree-sonic-quest3-teleop`](https://github.com/guma-robots/unitree-sonic-quest3-teleop)** (`v2.0.0`) | Interactive browser &amp; Meta Quest 3 WebXR console (`127.0.0.1:8766`), pure-Python 7-DoF dual-arm DLS IK, `MuJoCo` (`3.10` &amp; `4.0`) + `unitree_sdk2_python` `rt/arm_sdk` backends, `0.90x` URDF limiter &amp; E-stop watchdog | `MIT` |
| 🧱 **[`unitree-app-bridge-sdk`](https://github.com/guma-robots/unitree-app-bridge-sdk)** (`v2.0.0`) | Local HTTP + SSE + RFC 6455 WebSocket robot control bridge (`unitree-bridge`, `127.0.0.1:8899`) with HTML5 telemetry/WASD/E-stop cockpit, 50 Hz `--backend sim` &amp; official `unitree_sdk2_python` `--backend sdk2` (`G1`/`Go2`/`B2`) | `Apache-2.0` |
| 🧱 **[`unitree-quadruped-inspection-mission`](https://github.com/guma-robots/unitree-quadruped-inspection-mission)** (`v1.0.1`) | Autonomous patrol mission planner, 3D hazard geofences &amp; thermal/gauge/gas reporting for Unitree B2, B2-Ex, As2-W &amp; Go2-W | `Apache-2.0` |

<details>
<summary><strong>📦 Companion Modules (5 focused packages integrated into GUMA Unitree Toolkit)</strong></summary>

| Module | Focus | License |
| --- | --- | --- |
| [`unitree-sim2real-preflight-bench`](https://github.com/guma-robots/unitree-sim2real-preflight-bench) | Sim-to-Real deployment checker across Isaac Lab 3.0, MuJoCo &amp; `unitree_sdk2` (`G1 / H2-X / Go2 / B2`) | `Apache-2.0` |
| [`unitree-box-carrying-bench`](https://github.com/guma-robots/unitree-box-carrying-bench) | 7-state humanoid box-carrying state machine, workspace/payload checks &amp; replay evaluator (`G1 / H2-X`) | `Apache-2.0` |
| [`humanoid-motion-retarget-cluster`](https://github.com/guma-robots/humanoid-motion-retarget-cluster) (`v2.0.1`) | Zero-dependency `.bvh` → Unitree G1 29-DoF / H2-X 31-DoF kinematic retargeting CLI, native `.npz` export (`unitree_rl_mjlab` / MuJoCo) &amp; browser 3D skeleton + `0.90x` joint-limit heatmap viewer | `Apache-2.0` |
| [`unitree-embodied-brain-v1`](https://github.com/guma-robots/unitree-embodied-brain-v1) | Open skill registry, JSON Schema LLM/VLM tool exporter &amp; command trace simulator for Unitree robots | `AGPL-3.0` |
| [`dexhand-can-protocol-tools`](https://github.com/guma-robots/dexhand-can-protocol-tools) (`v2.0.0`) | Linux SocketCAN (`can0`/`vcan0`) + 50 Hz loopback CAN 2.0 codec, browser 6-finger slider &amp; grasp-preset testbench (`dexhand-can serve`) with E-stop &amp; `candump` overcurrent/drop/CRC-8 diagnostics | `MIT` |

</details>

## 🤖 Supported Unitree Robots

<p align="center">
  <img src="https://www.lllrobots.com/assets/github-media/hardware_support_matrix.png" width="100%" alt="Supported Unitree Whole-Robot Matrix">
</p>

## ⚠️ Hardware Safety Note

- Open-source CLI tools run safely without actuating live motors. Always validate policies in `unitree_mujoco`, use a load-rated overhead gantry for humanoids, and keep a wired hardware emergency stop within reach during physical runs.
- Check Unitree EDU SDK2 eligibility before secondary development (`As2 AIR/PRO` do not expose SDK2) and verify site hazardous-area certification (such as `Ex db mb IIB T4 Gb` for `Unitree B2-Ex`).
- Multi-robot choreography is scoped to Unitree G1 with physical floor rehearsal; Unitree H2 / H2-X is scoped to bipedal research and static display rather than stage dancing.

## 📄 License & Maintainer

Open-source repositories are licensed under **Apache-2.0**, **MIT**, or **AGPL-3.0** (see each repository's `LICENSE`).  
Maintained by [GUMA Robots](https://www.lllrobots.com/).
