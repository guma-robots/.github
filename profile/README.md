<div align="center">
  <img src="https://www.lllrobots.com/assets/github-media/hero_banner_guma_unitree.png" alt="GUMA Robots — Open-Source Software Stack for Unitree Robots" width="100%">
  <h1>GUMA Robots</h1>
  <p><strong>Open-source software stack for Unitree G1, H2-X, R1, Go2, As2-W &amp; B2 robots — from Meta Quest 3 teleoperation and 9-layer 3D semantic maps to Sim-to-Real deployment and industrial patrol.</strong></p>
  <p>
    <span>🌎 <strong>English</strong></span> |
    <a href="https://github.com/guma-robots/guma-unitree-devkit/blob/main/README_zh.md">🇨🇳 简体中文</a>
  </p>
  <p>
    <a href="https://github.com/guma-robots/guma-unitree-devkit/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-Apache_2.0_%7C_MIT-2563EB?style=flat-square" alt="License"></a>
    <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.10+"></a>
    <img src="https://img.shields.io/badge/Unitree-G1%20%7C%20H2--X%20%7C%20R1%20%7C%20Go2%20%7C%20As2--W%20%7C%20B2--Ex-0F172A?style=flat-square" alt="Unitree Whole Robots">
    <a href="https://www.lllrobots.com/studio-demo/?lang=en&utm_source=github&utm_medium=org_profile&utm_campaign=guma-robots"><img src="https://img.shields.io/badge/3D_Sandbox-Try_Free_Online-16A34A?style=flat-square" alt="Live 3D Sandbox"></a>
    <a href="https://www.lllrobots.com/en/opensource-hub.html?utm_source=github&utm_medium=org_profile&utm_campaign=guma-robots"><img src="https://img.shields.io/badge/Docs-Open_Source_Hub-7C3AED?style=flat-square" alt="Open Source Hub"></a>
  </p>
  <p>
    <a href="#-real-hardware-demos"><strong>Real-Hardware Demos</strong></a> ·
    <a href="#-flagship-toolkit--core-pillars"><strong>Core Repositories</strong></a> ·
    <a href="#-supported-unitree-robots"><strong>Supported Robots</strong></a> ·
    <a href="#-guma-commercial-studios"><strong>GUMA Studios</strong></a> ·
    <a href="#-try-live--get-in-touch"><strong>3D Sandbox &amp; Contact</strong></a>
  </p>
</div>

## 🎬 Real-Hardware Demos

> Click any animation below to watch the full **1080p HD** clip.

<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://www.lllrobots.com/assets/github-media/vid_g1_stage_choreo_1080p.mp4"><img src="https://www.lllrobots.com/assets/github-media/gif_g1_stage_choreo.gif" width="100%" alt="Unitree G1 Multi-Robot Stage Choreography"></a><br>
      <strong>Unitree G1 Multi-Robot Stage Choreography</strong><br><sub>Synchronized multi-G1 stage routines powered by GUMA Motion Studio</sub>
    </td>
    <td align="center" width="50%">
      <a href="https://www.lllrobots.com/assets/github-media/vid_g1_battle_1080p.mp4"><img src="https://www.lllrobots.com/assets/github-media/gif_g1_battle.gif" width="100%" alt="Unitree G1-Boxing Live Arena Battle"></a><br>
      <strong>Unitree G1-Boxing Live Arena Battle</strong><br><sub>Real-time dual-humanoid dynamic sparring &amp; balance recovery</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="https://www.lllrobots.com/assets/github-media/vid_g1_box_carrying_1080p.mp4"><img src="https://www.lllrobots.com/assets/github-media/gif_g1_box_carrying.gif" width="100%" alt="Unitree G1 Autonomous Box Carrying"></a><br>
      <strong>Unitree G1 Autonomous Box Carrying</strong><br><sub>Whole-body loco-manipulation with workspace &amp; payload limits</sub>
    </td>
    <td align="center" width="50%">
      <a href="https://www.lllrobots.com/assets/github-media/vid_g1_teleop_sonic_1080p.mp4"><img src="https://www.lllrobots.com/assets/github-media/gif_g1_teleop_sonic.gif" width="100%" alt="Quest 3 + SONIC Whole-Body Teleoperation"></a><br>
      <strong>Quest 3 + SONIC Whole-Body Teleop</strong><br><sub>30–120 Hz UDP loopback bridge, URDF joint limits &amp; watchdog E-stop</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="https://www.lllrobots.com/assets/github-media/vid_semantic_map_studio_1080p.mp4"><img src="https://www.lllrobots.com/assets/github-media/gif_semantic_map_studio.gif" width="100%" alt="GUMA Robots Studio 9-Layer Semantic Map"></a><br>
      <strong>9-Layer 3D Semantic SLAM Map</strong><br><sub>Multi-zone navigation waypoints, obstacle zones &amp; safety geofences</sub>
    </td>
    <td align="center" width="50%">
      <a href="https://www.lllrobots.com/assets/github-media/vid_as2w_oilfield_mission_1080p.mp4"><img src="https://www.lllrobots.com/assets/github-media/gif_as2w_oilfield_mission.gif" width="100%" alt="Unitree As2-W Oilfield Inspection Digital Twin"></a><br>
      <strong>Industrial Quadruped Patrol (As2-W / B2-Ex)</strong><br><sub>Oilfield &amp; substation autonomous patrol routes with hazard zones</sub>
    </td>
  </tr>
</table>

## ⭐ Flagship Toolkit & Core Pillars

Start with **`guma-unitree-devkit`** — our unified open-source toolkit that brings every module together under a single `pip install` and `guma` CLI — or dive straight into one of our three focused pillars:

| Repository | What You Can Build | License |
| --- | --- | --- |
| 🏆 **[`guma-unitree-devkit`](https://github.com/guma-robots/guma-unitree-devkit)** | **GUMA Unitree Toolkit** — all-in-one CLI &amp; Python stack for Unitree G1, H2-X, R1, Go2, As2-W &amp; B2: teleop, 3D maps, retargeting, Sim2Real checks &amp; industrial patrol | `Apache-2.0` |
| 🧱 **[`unitree-sonic-quest3-teleop`](https://github.com/guma-robots/unitree-sonic-quest3-teleop)** | Real-time Meta Quest 3 + SONIC whole-body teleoperation bridge (`30–120 Hz` UDP) with URDF joint clamping and watchdog E-stop | `MIT` |
| 🧱 **[`unitree-layered-semantic-map`](https://github.com/guma-robots/unitree-layered-semantic-map)** | Open 9-layer 3D semantic maps, multi-floor A* routing, safety geofences &amp; standalone HTML5 map viewer | `Apache-2.0` |
| 🧱 **[`unitree-quadruped-inspection-mission`](https://github.com/guma-robots/unitree-quadruped-inspection-mission)** | Autonomous patrol mission planner, 3D hazard geofences &amp; thermal/gauge/gas reporting for Unitree B2, B2-Ex, As2-W &amp; Go2-W | `Apache-2.0` |

<details>
<summary><strong>📦 Companion Modules (6 focused packages integrated into GUMA Unitree Toolkit)</strong></summary>

| Module | Focus | License |
| --- | --- | --- |
| [`unitree-sim2real-preflight-bench`](https://github.com/guma-robots/unitree-sim2real-preflight-bench) | Sim-to-Real deployment checker across Isaac Lab 3.0, MuJoCo &amp; `unitree_sdk2` (`G1 / H2-X / Go2 / B2`) | `Apache-2.0` |
| [`unitree-box-carrying-bench`](https://github.com/guma-robots/unitree-box-carrying-bench) | 7-state humanoid box-carrying state machine, workspace/payload checks &amp; replay evaluator (`G1 / H2-X`) | `Apache-2.0` |
| [`humanoid-motion-retarget-cluster`](https://github.com/guma-robots/humanoid-motion-retarget-cluster) | Humanoid motion retargeting QA, joint-limit checks, clustering &amp; HTML5 scatter-plot viewer | `Apache-2.0` |
| [`unitree-embodied-brain-v1`](https://github.com/guma-robots/unitree-embodied-brain-v1) | Open skill registry, JSON Schema LLM/VLM tool exporter &amp; command trace simulator for Unitree robots | `AGPL-3.0` |
| [`unitree-app-bridge-sdk`](https://github.com/guma-robots/unitree-app-bridge-sdk) | Lightweight App/DDS state bridge schema, task command orchestrator &amp; session replay CLI | `Apache-2.0` |
| [`dexhand-can-protocol-tools`](https://github.com/guma-robots/dexhand-can-protocol-tools) | Low-level CAN 2.0A/2.0B frame codec, CRC-8 checker &amp; SocketCAN log replay utility for robotic actuators | `MIT` |

</details>

## 🤖 Supported Unitree Robots

<p align="center">
  <img src="https://www.lllrobots.com/assets/github-media/hardware_support_matrix.png" width="100%" alt="Supported Unitree Whole-Robot Matrix">
</p>

## 🚀 GUMA Commercial Studios

<p align="center">
  <img src="https://www.lllrobots.com/assets/github-media/studio_ui_showcase.png" width="100%" alt="GUMA Robots Studio and GUMA Motion Studio Interface Showcase">
</p>

| Layer | Open-Source Stack (`Apache-2.0` / `MIT` / `AGPL-3.0`) | Turnkey Commercial Software &amp; Hardware (**GUMA Robots**) |
| --- | --- | --- |
| **Spatial Mapping &amp; Fleet Ops** | Open 9-layer semantic map schema, multi-floor routing, patrol planner &amp; browser viewer | **[GUMA Robots Studio](https://www.lllrobots.com/en/studio.html?utm_source=github&utm_medium=org_profile&utm_campaign=guma-robots)** — multi-session 3D mapping, CAD/PDF alignment, 6 geofence tools &amp; multilingual RAG voice AI |
| **Motion &amp; Stage Choreography** | Motion descriptor QA, clustering &amp; visualization | **[GUMA Motion Studio](https://www.lllrobots.com/en/motion-studio.html?utm_source=github&utm_medium=org_profile&utm_campaign=guma-robots)** — 7-mode performance console backed by **140,966 indexed motion entries** (140,946 simulation-screened) for Unitree G1 |
| **Unitree Hardware &amp; Integration** | Standardized Python tooling &amp; SDK2 workflows | Genuine Unitree whole-robot supply, on-site deployment &amp; EXW/FOB/DDP quotes ([`COMMERCIAL_LICENSE.md`](https://github.com/guma-robots/.github/blob/main/COMMERCIAL_LICENSE.md)) |

## 🌐 Try Live & Get in Touch

- **Zero-Login 3D Virtual Sandbox**: [Launch GUMA Robots Studio 3D Sandbox](https://www.lllrobots.com/studio-demo/?lang=en&utm_source=github&utm_medium=org_profile&utm_campaign=guma-robots) — explore LiDAR point clouds, navigation paths, and safety fences directly in your browser.
- **Open-Source Ecosystem Hub**: [Browse All Repositories &amp; Engineering Guides](https://www.lllrobots.com/en/opensource-hub.html?utm_source=github&utm_medium=org_profile&utm_campaign=guma-robots)
- **Unitree Robotics Experience Center Shanghai**: [Book an On-Site Visit or Live Video Walkthrough](https://www.lllrobots.com/en/shanghai-showroom.html?utm_source=github&utm_medium=org_profile&utm_campaign=guma-robots) — 1F, Bldg 3, Zone B, Lane 188 Yizhou Rd, Shanghai.
- **Quotes &amp; Integration Inquiries (1 Business Day)**: [Request a Written Quote](https://www.lllrobots.com/en/contact.html?source=g1-edu&utm_source=github&utm_medium=org_profile&utm_campaign=guma-robots#rfq-form) · WhatsApp [+86 199 0379 9558](https://wa.me/8619903799558?text=Hi%20GUMA%20Robots%2C%20I%20found%20github.com%2Fguma-robots%20and%20would%20like%20a%20Unitree%20quote%20and%20live%20demo.) · Hotline `+86 400-160-6010`

## ⚠️ Hardware Safety Note

- Open-source CLI tools run safely without actuating live motors. Always validate policies in `unitree_mujoco`, use a load-rated overhead gantry (for humanoids), and keep a wired hardware emergency stop in reach during physical runs.
- Check Unitree EDU SDK2 eligibility before secondary development (`As2 AIR/PRO` do not expose SDK2) and verify site hazardous-area certification (such as `Ex db mb IIB T4 Gb` for `Unitree B2-Ex`).
- Multi-robot stage choreography is scoped to Unitree G1 with physical floor rehearsal; Unitree H2 / H2-X is scoped to bipedal research and static display rather than stage dancing.
