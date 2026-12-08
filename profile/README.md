<div align="center">
  <h1>GUMA Robots · Embodied Intelligence &amp; Whole-Body Systems</h1>
  <p><strong>Embodied autonomy, zero-teleop spatial exploration, and physics-consistent whole-body motion synthesis for humanoid and quadruped robots (Unitree G1, H2-X, R1, Go2, As2-W, B2-Ex).</strong></p>
  <p>
    <span>🌎 <strong>English</strong></span> |
    <a href="https://github.com/guma-robots/guma-unitree-devkit/blob/main/README_zh.md">🇨🇳 简体中文</a>
  </p>
  <p>
    <a href="https://github.com/guma-robots/guma-unitree-devkit/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-Apache_2.0_%7C_MIT-2563EB?style=flat-square" alt="License"></a>
    <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.10+"></a>
    <img src="https://img.shields.io/badge/Platforms-Unitree_G1_%7C_H2--X_%7C_Go2_%7C_As2--W_%7C_B2--Ex-0F172A?style=flat-square" alt="Supported Robot Platforms">
  </p>
</div>

## Multi-Scenario Hardware Demonstrations

> Click any preview below to view the full **1080p** hardware recording.

<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://www.lllrobots.com/assets/github-media/vid_g1_battle_1080p.mp4"><img src="https://www.lllrobots.com/assets/github-media/gif_g1_battle.gif" width="100%" alt="Unitree G1 Dynamic Whole-Body Sparring"></a><br>
      <strong>Dynamic Whole-Body Balance &amp; Sparring (Unitree G1)</strong><br><sub>High-dynamic dual-humanoid disturbance recovery and contact stabilization</sub>
    </td>
    <td align="center" width="50%">
      <a href="https://www.lllrobots.com/assets/github-media/vid_g1_box_carrying_1080p.mp4"><img src="https://www.lllrobots.com/assets/github-media/gif_g1_box_carrying.gif" width="100%" alt="Unitree G1 Autonomous Box Carrying"></a><br>
      <strong>Autonomous Loco-Manipulation (Unitree G1)</strong><br><sub>Bimanual box carrying with workspace, slip, and <code>0.90x</code> torque envelopes</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="https://www.lllrobots.com/assets/github-media/vid_semantic_map_studio_1080p.mp4"><img src="https://www.lllrobots.com/assets/github-media/gif_semantic_map_studio.gif" width="100%" alt="Layered 3D Semantic Mapping and Spatial Navigation"></a><br>
      <strong>Layered 3D Semantic Memory &amp; Navigation</strong><br><sub>Multi-floor semantic mapping, hazard geofences, and Nav2 keepout planning</sub>
    </td>
    <td align="center" width="50%">
      <a href="https://www.lllrobots.com/assets/github-media/vid_as2w_oilfield_mission_1080p.mp4"><img src="https://www.lllrobots.com/assets/github-media/gif_as2w_oilfield_mission.gif" width="100%" alt="Autonomous Quadruped Industrial Inspection"></a><br>
      <strong>Autonomous Industrial Patrol (As2-W / B2-Ex)</strong><br><sub>Oilfield &amp; substation inspection with thermal/gas fault handling and RTH</sub>
    </td>
  </tr>
</table>

## ⭐ Core Repositories (10/10 Runnable · 433 Unit Tests)

Start with **`guma-unitree-devkit` (`v1.3.0`)** (unified CLI, `ROS 2` CycloneDDS Docker setup, MuJoCo &amp; `unitree_sdk2_python` recipes) or run any of the **9 standalone `v2.0.x` runnable tools** directly:

| Repository | Scope | License |
| --- | --- | --- |
| 🏆 **[`guma-unitree-devkit`](https://github.com/guma-robots/guma-unitree-devkit)** (`v1.3.0`) | **GUMA Unitree Toolkit** — unified `guma` CLI, ROS 2 Humble + CycloneDDS 0.10.x Docker recipe, MuJoCo G1 PD guard &amp; `unitree_sdk2_python` state monitor | `Apache-2.0` |
| 🧱 **[`unitree-layered-semantic-map`](https://github.com/guma-robots/unitree-layered-semantic-map)** (`v2.0.0`) | Local browser 9-layer semantic map editor (`unitree-semantic-map edit`), ROS 2 `.pgm/.yaml` &amp; ASCII `.pcd` importer, Nav2 `KeepoutFilter` + `FollowWaypoints` exporter &amp; multi-floor A* router | `Apache-2.0` |
| 🧱 **[`unitree-sonic-quest3-teleop`](https://github.com/guma-robots/unitree-sonic-quest3-teleop)** (`v2.0.0`) | Interactive browser &amp; Meta Quest 3 WebXR console (`127.0.0.1:8766`), pure-Python 7-DoF dual-arm DLS IK, `MuJoCo` (`3.10` &amp; `4.0`) + `unitree_sdk2_python` `rt/arm_sdk` backends, `0.90x` URDF limiter &amp; E-stop watchdog | `MIT` |
| 🧱 **[`unitree-app-bridge-sdk`](https://github.com/guma-robots/unitree-app-bridge-sdk)** (`v2.0.0`) | Local HTTP + SSE + RFC 6455 WebSocket robot control bridge (`unitree-bridge`, `127.0.0.1:8899`) with HTML5 telemetry/WASD/E-stop cockpit, 50 Hz `--backend sim` &amp; official `unitree_sdk2_python` `--backend sdk2` (`G1`/`Go2`/`B2`) | `Apache-2.0` |
| 🧱 **[`unitree-quadruped-inspection-mission`](https://github.com/guma-robots/unitree-quadruped-inspection-mission)** (`v2.0.0`) | 20 Hz quadruped patrol simulator (`oilfield` B2-Ex / `substation` As2-W), browser 2D digital-twin mission console (`inspection-mission serve`), thermal/gas alarm pause, low-battery RTH, out-of-band E-stop &amp; ROS 2 Nav2 `FollowWaypoints` + 3D keepout YAML exporter | `Apache-2.0` |

<details>
<summary><strong>📦 Companion Runnable Modules (5 standalone <code>v2.0.x</code> packages integrated into GUMA Unitree Toolkit)</strong></summary>

| Module | Focus | License |
| --- | --- | --- |
| [`unitree-sim2real-preflight-bench`](https://github.com/guma-robots/unitree-sim2real-preflight-bench) (`v2.0.0`) | `cyclonedds-doctor` CLI (host NIC/MTU/socket-buffer/XML diagnostics, loopback/multicast UDP probe, CycloneDDS 0.10.x XML &amp; ROS 2 Humble/Jazzy Docker generator) + Isaac Lab 3.0 / MuJoCo / `unitree_sdk2` Sim2Real preflight (`G1 / H2-X / Go2 / B2`) | `Apache-2.0` |
| [`unitree-box-carrying-bench`](https://github.com/guma-robots/unitree-box-carrying-bench) (`v2.0.0`) | 50 Hz bimanual box-carrying physics simulator (`box-carry-bench simulate`), local HTML5 Canvas Studio (`serve`) with `Push 160 N` test &amp; unconditional E-stop, seeded Monte-Carlo benchmarker (`benchmark`) &amp; MuJoCo 3.x MJCF scene exporter (`export-mjcf`) (`G1 / H2-X`) | `Apache-2.0` |
| [`humanoid-motion-retarget-cluster`](https://github.com/guma-robots/humanoid-motion-retarget-cluster) (`v2.0.1`) | Zero-dependency `.bvh` → Unitree G1 29-DoF / H2-X 31-DoF kinematic retargeting CLI, native `.npz` export (`unitree_rl_mjlab` / MuJoCo) &amp; browser 3D skeleton + `0.90x` joint-limit heatmap viewer | `Apache-2.0` |
| [`unitree-embodied-brain-v1`](https://github.com/guma-robots/unitree-embodied-brain-v1) (`v2.0.0`) | Deterministic zero-key skill-DAG planner (`embodied-brain plan/validate/serve`) + optional Ollama / OpenAI-compat backends, per-robot hard safety gates (`G1 / Go2 / B2 / As2-W / H2-X`, H2-X stunt/dance guard, 2D geofences, RTH) &amp; local browser audit console | `AGPL-3.0` |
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
