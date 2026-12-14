<div align="center">

<h1>GUMA Robots</h1>
<h3>Embodied Autonomy, Zero-Teleop Spatial Exploration, and Physics-Consistent Whole-Body Systems</h3>

<p>
  <strong>🌎 English</strong> |
  <a href="https://github.com/guma-robots/guma-robots-studio/blob/main/README_zh.md">🇨🇳 简体中文 (Robots Studio)</a> ·
  <a href="https://github.com/guma-robots/guma-motion-studio/blob/main/README_zh.md">🇨🇳 简体中文 (Motion Studio)</a>
</p>

<p>
  <img src="https://img.shields.io/badge/Platforms-Unitree_G1_%7C_H2--X_%7C_R1_%7C_Go2_%7C_As2--W_%7C_B2--Ex-0F172A?style=flat-square" alt="Unitree Platforms">
  <img src="https://img.shields.io/badge/Flagship_Systems-2_Core_Architectures_%2B_Open_CLIs-2563EB?style=flat-square" alt="2 Core Architectures + Open CLIs">
  <img src="https://img.shields.io/badge/Verified_Tests-472_Passing_(0_Deps)-0D9488?style=flat-square" alt="472 Passing Tests (0 External Dependencies)">
  <a href="https://github.com/guma-robots/guma-unitree-devkit/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-Apache_2.0_%7C_MIT-475569?style=flat-square" alt="License"></a>
</p>

<p>
  <a href="#flagship-systems"><strong>Flagship Systems</strong></a> ·
  <a href="#industrial-application-tracks"><strong>Industrial Tracks</strong></a> ·
  <a href="#multi-scenario-hardware-demonstrations"><strong>Hardware Demonstrations</strong></a> ·
  <a href="#supporting-open-source-utilities"><strong>Open-Source Utilities</strong></a> ·
  <a href="#hardware-safety-boundary"><strong>Safety</strong></a>
</p>

<p>
  <a href="https://github.com/guma-robots/awesome-unitree-robotics"><strong>📚 Featured Resource Index: Awesome Unitree Robotics (80+ Verified SDKs, WBC, Teleop, SLAM &amp; Papers)</strong></a>
  &nbsp;·&nbsp; <a href="https://github.com/guma-robots/awesome-unitree-robotics/blob/main/README_zh.md">中文导航</a>
</p>

<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://github.com/guma-robots/guma-robots-studio"><img src="https://www.lllrobots.com/assets/github-media/gif_guma_robots_studio_zero_teleop.gif" width="100%" alt="GUMA Robots Studio Zero-Teleop Brain and L0-L6 Spatial Memory"></a><br>
      <strong>Zero-Teleop Brain &times; L0–L6 Spatial Memory</strong><br>
      <sub><a href="https://github.com/guma-robots/guma-robots-studio"><code>guma-robots-studio</code></a> · <a href="https://github.com/guma-robots/guma-robots-studio/blob/main/tools/validate_semantic_map.py"><code>validate_semantic_map.py</code></a> (18 tests)</sub>
    </td>
    <td align="center" width="50%">
      <a href="https://github.com/guma-robots/guma-motion-studio"><img src="https://www.lllrobots.com/assets/github-media/gif_guma_motion_studio_orchestration.gif" width="100%" alt="GUMA Motion Studio Multi-Scene Orchestration and 50 Hz SONIC Anti-Jitter"></a><br>
      <strong>Multi-Scene Orchestration &times; 50 Hz SONIC Anti-Jitter</strong><br>
      <sub><a href="https://github.com/guma-robots/guma-motion-studio"><code>guma-motion-studio</code></a> · <a href="https://github.com/guma-robots/guma-motion-studio/blob/main/tools/audit_seam_continuity.py"><code>audit_seam_continuity.py</code></a> (18 tests)</sub>
    </td>
  </tr>
</table>

</div>

---

## Flagship Systems

Our engineering research centers on two foundational embodied robotics systems built for physical humanoid and quadruped fleets:

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>1. <a href="https://github.com/guma-robots/guma-robots-studio"><code>guma-robots-studio</code></a></h3>
      <p><strong>Zero-Teleop Embodied Brain, Autonomous Spatial Exploration &amp; Full-HRI Skill Bus</strong></p>
      <a href="https://github.com/guma-robots/guma-robots-studio"><img src="https://www.lllrobots.com/assets/github-media/arch_guma_robots_studio_paper.png" width="100%" alt="GUMA Robots Studio Architecture"></a>
      <ul>
        <li><strong>Full-HRI Natural Trigger (Zero Teleop)</strong>: Natural language (10+ languages, full-duplex barge-in) and multimodal intent dispatch <strong>30+ modular Studio skills</strong> via fail-closed deterministic Skill-DAGs — eliminating 1-to-1 joystick operators.</li>
        <li><strong>Autonomous Spatial Exploration &amp; L0–L6 Memory</strong>: Frontier exploration, LiDAR SLAM + CAD/PDF prior alignment (<code>3.4 mm</code> residual), multi-floor semantic world model, and fleet-wide map sync.</li>
        <li><strong>Runnable Open CLI (<code>0</code> Deps · 18 Tests)</strong>: <a href="https://github.com/guma-robots/guma-robots-studio/blob/main/tools/validate_semantic_map.py"><code>tools/validate_semantic_map.py</code></a> validates <code>guma_l0_l6_semantic_map/1.0</code> geofences/topology and exports an interactive 2D/2.5D HTML5 visualizer.</li>
        <li><strong>Status</strong>: Public architecture spec, 32-skill matrix, open CLI &amp; hardware demos live; full runtime <em>Coming Soon</em>.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>2. <a href="https://github.com/guma-robots/guma-motion-studio"><code>guma-motion-studio</code></a></h3>
      <p><strong>Multi-Scenario Whole-Body Orchestration, Neural Seam Stitching &amp; 50 Hz Physics Anti-Jitter</strong></p>
      <a href="https://github.com/guma-robots/guma-motion-studio"><img src="https://www.lllrobots.com/assets/github-media/arch_guma_motion_studio_paper.png" width="100%" alt="GUMA Motion Studio Architecture"></a>
      <ul>
        <li><strong>7-Format Multi-Scenario Orchestrator (<code>perf_program/v1</code>)</strong>: Sparring, narrative stage drama, interactive theater, martial arts, dialogue &amp; synchronized <code>1–12×</code> Unitree G1 fleets atop <strong>140,966</strong> clips / <strong>57,321</strong> tempo-audited phrases.</li>
        <li><strong>Deterministic Seam Contract &amp; MotionBricks M1</strong>: Two-pass transition graph + resident GPU neural bridge (<code>~19 ms/seam</code>) + planner auto-repair loop.</li>
        <li><strong>50 Hz Closed-Loop Physics Anti-Jitter Gate</strong>: Mandatory MuJoCo / SONIC v1.1 pass enforcing foot-ground, <code>ArmGuard</code>, <code>&gt;= 0.45 m</code> spacing, <code>&gt;= 0.55 m</code> pelvis, and <code>&gt;= 60°/0.3 s</code> damping.</li>
        <li><strong>Runnable Open CLI (<code>0</code> Deps · 18 Tests)</strong>: <a href="https://github.com/guma-robots/guma-motion-studio/blob/main/tools/audit_seam_continuity.py"><code>tools/audit_seam_continuity.py</code></a> audits <code>perf_program/v1</code> seams, 3rd-derivative jerk RMS, and multi-robot clearances.</li>
      </ul>
    </td>
  </tr>
</table>

---

## Industrial Application Tracks

Built atop `GUMA Robots Studio` (`L0–L6` semantic mapping, `3.4 mm` CAD prior alignment, 5-class virtual safety fences) and runnable mission templates in [`unitree-quadruped-inspection-mission`](https://github.com/guma-robots/unitree-quadruped-inspection-mission):

| Application Track | Platforms | Engineering Focus | Runnable Template &amp; Architecture |
| :--- | :--- | :--- | :--- |
| **Oil &amp; Gas Inspection** | `B2-Ex` · `As2-W` | Zone-1 Ex eligibility gates, wellhead/dike patrol, 4-gas (`H2S/CH4/CO/O2`) &amp; thermal alarm pause, safe RTH | [`oilfield_b2_ex_mission.json`](https://github.com/guma-robots/unitree-quadruped-inspection-mission/blob/main/examples/oilfield_b2_ex_mission.json) · [System Note](https://www.lllrobots.com/en/solutions/oil-gas-inspection.html) |
| **Quadruped Campus Logistics** | `B2` · `B2-W` · `As2-W` | Heavy payload (`40 kg` sustained on `B2`), stair/ramp negotiation, access-gate &amp; elevator interlocks, autonomous dock return | [`quadruped_logistics_campus.yaml`](https://github.com/guma-robots/unitree-quadruped-inspection-mission/blob/main/missions/quadruped_logistics_campus.yaml) · [System Note](https://www.lllrobots.com/en/solutions/quadruped-logistics.html) |
| **Power Grid &amp; 500 kV Substation** | `B2` · `As2-W` | Dual-spectrum IR bushing thermography, SF6 breaker dial OCR, acoustic PD &amp; cable-tunnel patrol under rain/EMI | [`power_grid_substation_500kv.yaml`](https://github.com/guma-robots/unitree-quadruped-inspection-mission/blob/main/missions/power_grid_substation_500kv.yaml) · [System Note](https://www.lllrobots.com/en/solutions/power-grid-inspection.html) |

> *Client-Site Confidentiality (NDA):* Due to energy, utility-grid, and industrial manufacturing site NDA obligations, confidential customer facility layouts and active production workstations are never disclosed publicly. Visual demonstrations use 1:1 digital-twin renders and non-confidential hardware verification runs.

---

## Multi-Scenario Hardware Demonstrations

> Click any preview below to view the full **1080p** physical-hardware / closed-loop recording.

<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://www.lllrobots.com/assets/github-media/vid_g1_battle_1080p.mp4"><img src="https://www.lllrobots.com/assets/github-media/gif_g1_battle.gif" width="100%" alt="Unitree G1 Dynamic Whole-Body Sparring"></a><br>
      <strong>Dynamic Whole-Body Balance &amp; Sparring (Unitree G1)</strong><br><sub>High-impulse dual-humanoid disturbance recovery and upper-limb envelope protection</sub>
    </td>
    <td align="center" width="50%">
      <a href="https://www.lllrobots.com/assets/github-media/vid_motion_studio_retarget_1080p.mp4"><img src="https://www.lllrobots.com/assets/github-media/gif_motion_studio_retarget.gif" width="100%" alt="50 Hz Video-to-Motion Retargeting and Anti-Jitter"></a><br>
      <strong>50 Hz Retargeting &amp; Physics Anti-Jitter (Unitree G1)</strong><br><sub>Monocular motion capture → 29-DoF retargeting → closed-loop physics verification</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="https://www.lllrobots.com/assets/github-media/vid_semantic_map_studio_1080p.mp4"><img src="https://www.lllrobots.com/assets/github-media/gif_semantic_map_studio.gif" width="100%" alt="Layered 3D Semantic Memory and Spatial Navigation"></a><br>
      <strong>Layered 3D Semantic Memory &amp; Navigation</strong><br><sub>Autonomous spatial mapping, L0–L6 semantic zones, hazard geofences &amp; Nav2 keepout planning</sub>
    </td>
    <td align="center" width="50%">
      <a href="https://www.lllrobots.com/assets/github-media/vid_as2w_oilfield_mission_1080p.mp4"><img src="https://www.lllrobots.com/assets/github-media/gif_as2w_oilfield_mission.gif" width="100%" alt="Autonomous Quadruped Industrial Patrol"></a><br>
      <strong>Autonomous Industrial Inspection (As2-W / B2-Ex)</strong><br><sub>Zero-teleop oilfield &amp; substation patrol with thermal/4-gas fault handling and safe RTH</sub>
    </td>
  </tr>
</table>

---

## Supporting Open-Source Utilities

Alongside the two flagship system specifications and their zero-dependency open-standard CLIs (`validate_semantic_map.py` + `audit_seam_continuity.py`, 36 tests), we maintain **10 zero-dependency pure-Python `3.10+` open-source utilities** (**436** utility tests — **472 total passing tests** org-wide) for everyday Unitree ROS 2, MuJoCo, SocketCAN, and SDK2 workflows:

<details>
<summary><strong>Expand all 10 runnable open-source utilities (<code>guma-unitree-devkit</code> + 9 standalone <code>v2.0.x</code> tools)</strong></summary>

| Repository | Version | Focus | License |
| :--- | :---: | :--- | :---: |
| [`guma-unitree-devkit`](https://github.com/guma-robots/guma-unitree-devkit) | `v1.3.0` | Unified `guma` CLI, ROS 2 Humble + CycloneDDS Docker recipe, MuJoCo G1 guard &amp; `unitree_sdk2_python` state monitor | `Apache-2.0` |
| [`unitree-layered-semantic-map`](https://github.com/guma-robots/unitree-layered-semantic-map) | `v2.0.0` | Browser 9-layer semantic map editor, ROS 2 `.pgm/.yaml` &amp; `.pcd` importer, Nav2 `KeepoutFilter` + `FollowWaypoints` exporter &amp; multi-floor A* | `Apache-2.0` |
| [`unitree-sonic-quest3-teleop`](https://github.com/guma-robots/unitree-sonic-quest3-teleop) | `v2.0.0` | Browser &amp; Meta Quest 3 WebXR console, 7-DoF DLS IK, MuJoCo 3.10/4.0 &amp; `rt/arm_sdk` backends, `0.90x` URDF limiter &amp; E-stop watchdog | `MIT` |
| [`unitree-app-bridge-sdk`](https://github.com/guma-robots/unitree-app-bridge-sdk) | `v2.0.0` | Local HTTP + SSE + RFC 6455 WebSocket bridge (`unitree-bridge`) with HTML5 cockpit, 50 Hz sim &amp; `unitree_sdk2_python` backend | `Apache-2.0` |
| [`unitree-quadruped-inspection-mission`](https://github.com/guma-robots/unitree-quadruped-inspection-mission) | `v2.0.0` | 20 Hz quadruped mission simulator (`B2`/`B2-Ex`/`As2-W`), oilfield + campus logistics + 500 kV grid YAML/JSON templates, thermal/gas pause, RTH &amp; Nav2 exporter | `Apache-2.0` |
| [`unitree-sim2real-preflight-bench`](https://github.com/guma-robots/unitree-sim2real-preflight-bench) | `v2.0.0` | `cyclonedds-doctor` host NIC/MTU/UDP/XML diagnostics, ROS 2 Humble/Jazzy Docker generator &amp; Isaac Lab / MuJoCo / SDK2 Sim2Real checks | `Apache-2.0` |
| [`unitree-box-carrying-bench`](https://github.com/guma-robots/unitree-box-carrying-bench) | `v2.0.0` | 50 Hz coupled ZMP + shoulder torque (`0.90x`) + friction-cone slip simulator, Canvas Studio, Monte-Carlo benchmarker &amp; MuJoCo MJCF exporter | `Apache-2.0` |
| [`humanoid-motion-retarget-cluster`](https://github.com/guma-robots/humanoid-motion-retarget-cluster) | `v2.0.1` | Zero-dependency `.bvh` → Unitree G1 / H2-X retargeting CLI, native `.npz` export &amp; browser 3D skeleton + `0.90x` heatmap viewer | `Apache-2.0` |
| [`unitree-embodied-brain-v1`](https://github.com/guma-robots/unitree-embodied-brain-v1) | `v2.0.0` | Deterministic zero-key Skill-DAG planner + optional Ollama / OpenAI-compat backends, per-robot hard safety gates &amp; browser audit console | `AGPL-3.0` |
| [`dexhand-can-protocol-tools`](https://github.com/guma-robots/dexhand-can-protocol-tools) | `v2.0.0` | Linux SocketCAN (`can0`/`vcan0`) + 50 Hz loopback CAN 2.0 codec, 6-finger browser testbench with E-stop &amp; `candump` diagnoser | `MIT` |

</details>

---

## Hardware Safety Boundary

- Open-source utilities run strictly offline or on local loopback without actuating physical motors unless explicitly connected by the operator. Always validate policies in `unitree_mujoco`, use a load-rated overhead gantry for humanoids, and keep a wired hardware emergency stop within reach during live runs.
- Verify Unitree EDU SDK2 eligibility before secondary development (`As2 AIR/PRO` do not expose SDK2) and confirm hazardous-area compliance (e.g., `Ex db mb IIB T4 Gb` for `Unitree B2-Ex`) before industrial deployment.
- Dynamic multi-robot orchestration is scoped strictly to **Unitree G1 (29-DoF)**; **Unitree H2 / H2-X** is scoped to bipedal research, static showcase, and custom SDK integration.

---

## License & Maintainer

Open-source repositories are licensed under **Apache-2.0**, **MIT**, or **AGPL-3.0** (see each repository's `LICENSE`).  
Maintained by [GUMA Robots](https://www.lllrobots.com/).
