# GUMA Robots — Open-Source Engineering Suite for Unitree Robotics

**GUMA Robots** (`github.com/guma-robots`) publishes **10 clean-room open-source flagship code repositories** (`11` public repositories including `.github`) verified by **294 passing offline unit tests** spanning both **humanoid and industrial quadruped stacks**—a **unified `guma` CLI devkit**, **Isaac Lab / MuJoCo / `unitree_sdk2` Sim2Real pre-flight validator**, **Unitree App/DDS state bridge & task orchestrator**, **industrial quadruped oilfield/substation/fire inspection mission planner**, **runnable `127.0.0.1` UDP loopback Quest 3 teleop bridge, watchdog & URDF `0.90x` limiter**, **Open 9-Layer Semantic Maps**, **humanoid `0.90x` motion QA & clustering**, **v1.0 single-robot skill orchestration**, **7-state autonomous box-carrying benchmarks**, and **CAN 2.0 robotic-hand diagnostics** for **Unitree G1 EDU, H2 / H2-X, R1, Go2 EDU / Go2-W, As2 EDU / As2-W, and B2 / B2-Ex** engineers in 2026. Maintained by **GUMA Robots** (Shanghai)—builders of **GUMA Robots Studio** and **GUMA Motion Studio** (<https://www.lllrobots.com/en/>).

## 1. Live Open-Source Flagship Repositories (`294/294` Offline Code Tests PASS)

| Repository | Verified Offline Scope (Zero External Dependencies) | Tests | License |
| --- | --- | --- | --- |
| [`unitree-sonic-quest3-teleop`](https://github.com/guma-robots/unitree-sonic-quest3-teleop) | Runnable `127.0.0.1` UDP loopback teleop bridge (`sonic-quest3-teleop`, `v1.1.0`, `30–120 Hz`), thread-safe watchdog / clock-skew / rate-limit `DAMPING_ESTOP` latch, DTD/XXE-safe URDF XML per-joint `0.90x` limiter (`G1 29-DoF` / `H2-X 31-DoF`) & `loopback-demo --strict` | `67/67` PASS | `MIT` |
| [`guma-unitree-devkit`](https://github.com/guma-robots/guma-unitree-devkit) | Unified pure-Python stdlib CLI (`guma`, `v1.2.0`, `pip install --no-deps` verified) exposing 10 offline subcommands (`catalog`, `doctor`, `map`, `teleop`, `retarget`, `bench`, `can`, `brain-v1`, `mission`, `sim2real`) with fail-closed `--strict` CI exit codes | `60/60` PASS | `Apache-2.0` |
| [`unitree-app-bridge-sdk`](https://github.com/guma-robots/unitree-app-bridge-sdk) | Normalized Unitree App/DDS state bridge schema (`G1/H2-X/Go2/B2/As2`), fail-closed task orchestrator with unconditional `emergency_stop`/`damping_stop` bypass & offline session replay CLI | `27/27` PASS | `Apache-2.0` |
| [`unitree-sim2real-preflight-bench`](https://github.com/guma-robots/unitree-sim2real-preflight-bench) | Offline Sim2Real pre-flight validator (`unitree-sim2real`, `v1.0.0`, `pip install --no-deps`) for Isaac Lab 3.0 / MuJoCo / `unitree_sdk2` (`G1/H2-X/Go2/B2` joint order, `0.90x` PD gains/torque, `50Hz/500Hz` decimation, obs dims, fail-closed `--strict`) | `24/24` PASS | `Apache-2.0` |
| [`unitree-embodied-brain-v1`](https://github.com/guma-robots/unitree-embodied-brain-v1) | Historical v1.0 single-robot skill registry, deterministic JSON Schema tool exporter, read-only & unconditional E-stop executor & offline supervisor (zero API keys) | `21/21` PASS | `AGPL-3.0` |
| [`unitree-quadruped-inspection-mission`](https://github.com/guma-robots/unitree-quadruped-inspection-mission) | Industrial quadruped (`B2 / B2-Ex / As2-W / Go2-W`) oilfield, substation & fire-response mission planner, 2D/3D hazardous-zone geofence guard, thermal/gauge/gas report schema validator & fail-closed offline replay CLI | `20/20` PASS | `Apache-2.0` |
| [`unitree-box-carrying-bench`](https://github.com/guma-robots/unitree-box-carrying-bench) | 7-state humanoid box-carrying FSM (`approach`..`place`/`safe_abort`), `G1/H2-X` workspace/payload/`0.90x` guard & offline replay evaluator (`--strict`) | `20/20` PASS | `Apache-2.0` |
| [`dexhand-can-protocol-tools`](https://github.com/guma-robots/dexhand-can-protocol-tools) | Pure-Python 11/29-bit CAN 2.0 codec, CRC-8 (`0x07`) & offline SocketCAN `candump` heartbeat/temp/current diagnoser (`--strict`) for complete G1/H2 EDU labs | `20/20` PASS | `MIT` |
| [`unitree-layered-semantic-map`](https://github.com/guma-robots/unitree-layered-semantic-map) | Open 9-layer semantic map JSON Schema (`L1`–`L9`), finite geometry, unique road-node IDs, fence crossing audit & offline 7-overlay HTML5 viewer | `19/19` PASS | `Apache-2.0` |
| [`humanoid-motion-retarget-cluster`](https://github.com/guma-robots/humanoid-motion-retarget-cluster) | Descriptor `0.90x` kinematic QA (`--strict` CI gate), structured CLI error JSON, pure-Python clustering & static HTML5 Canvas plot (`24` synthetic samples) | `16/16` PASS | `Apache-2.0` |

## 2. Unified CLI, Sim2Real Pre-Flight & Quadruped Mission Quickstart (Python 3.10+ Stdlib Only)

```bash
# Unified GUMA Unitree Devkit CLI v1.2.0 (10 offline subcommands, 60/60 tests PASS)
git clone https://github.com/guma-robots/guma-unitree-devkit.git
cd guma-unitree-devkit
# Optional one-command editable/venv install (zero third-party runtime dependencies)
pip install --no-deps . && guma --version && guma --help
# Or run directly without installation
PYTHONPATH=src python3 -B -m guma_devkit catalog
PYTHONPATH=src python3 -B -m guma_devkit doctor --dds-xml examples/sample_cyclonedds.xml --strict
PYTHONPATH=src python3 -B -m guma_devkit map examples/sample_semantic_map.json --strict
PYTHONPATH=src python3 -B -m guma_devkit teleop examples/sample_teleop_frame.json --strict
PYTHONPATH=src python3 -B -m guma_devkit retarget examples/sample_motion_descriptor.json --strict
PYTHONPATH=src python3 -B -m guma_devkit bench examples/sample_box_episode.json --strict
PYTHONPATH=src python3 -B -m guma_devkit can examples/sample_candump.log --strict
PYTHONPATH=src python3 -B -m guma_devkit brain-v1 examples/sample_brain_plan.json --strict
PYTHONPATH=src python3 -B -m guma_devkit mission examples/sample_quadruped_mission.json --strict
PYTHONPATH=src python3 -B -m guma_devkit sim2real examples/sample_sim2real_bundle.json --strict
python3 -IB -m unittest discover -s tests -v

# Runnable Quest 3 UDP Loopback Teleop Bridge, Watchdog & URDF 0.90x Limiter (v1.1.0, 67/67 tests PASS)
git clone https://github.com/guma-robots/unitree-sonic-quest3-teleop.git
cd unitree-sonic-quest3-teleop
pip install --no-deps . && sonic-quest3-teleop --version
sonic-quest3-teleop loopback-demo --strict
python3 -IB -m unittest discover -s tests -v

# Sim2Real Pre-Flight Validator (Isaac Lab 3.0 / MuJoCo / unitree_sdk2, v1.0.0, 24/24 tests PASS)
git clone https://github.com/guma-robots/unitree-sim2real-preflight-bench.git
cd unitree-sim2real-preflight-bench
pip install --no-deps . && unitree-sim2real --version
unitree-sim2real audit-bundle examples/sample_g1_bundle.json --strict
python3 -IB -m unittest discover -s tests -v

# Industrial Quadruped Inspection Mission Toolkit (Unitree B2 / B2-Ex / As2-W / Go2-W, 20/20 tests PASS)
git clone https://github.com/guma-robots/unitree-quadruped-inspection-mission.git
cd unitree-quadruped-inspection-mission
PYTHONPATH=src python3 -B -m unitree_quadruped_mission profiles
PYTHONPATH=src python3 -B -m unittest discover -s tests -v
```

## 3. Architecture, Clean-Room Safety & Open-Core Diagrams

![GUMA Robots Open-Source Engineering Suite](https://raw.githubusercontent.com/guma-robots/.github/main/docs/arch_pipeline.svg)

![Fail-Closed Safety and Pre-Flight Boundary](https://raw.githubusercontent.com/guma-robots/.github/main/docs/safety_gate_flow.svg)

![Open-Source Scope vs Commercial Studio Products](https://raw.githubusercontent.com/guma-robots/.github/main/docs/opencore_scope.svg)

## 4. Open-Source Code Licenses vs. Optional Commercial Software (`GUMA Robots`)

| Category | Open-Source Repositories (`MIT` / `Apache-2.0` / `AGPL-3.0`) | Optional Commercial Software & Hardware Orders (`GUMA Robots`) |
| --- | --- | --- |
| **Governing Terms** | Each repository's `LICENSE` governs all code, schemas, docs, and original SVG diagrams in that repo (`unitree-embodied-brain-v1` offers dual AGPL-3.0 + commercial option) | Separate proprietary software agreements, support SLAs, and written hardware order terms ([`COMMERCIAL_LICENSE.md`](https://github.com/guma-robots/.github/blob/main/COMMERCIAL_LICENSE.md)) |
| **Semantic Mapping & Fleet Console** | Open 9-layer JSON Schema, offline validator, quadruped mission/geofence validator & read-only HTML viewer | **GUMA Robots Studio**: multi-session mapping, captured CAD/PDF alignment example (`3.4 mm` residual in recorded console demo) & 6 geofence tools |
| **Motion QA & Stage Choreography** | Descriptor `0.90x` QA, clustering & static HTML plot (`24` synthetic samples) | **GUMA Motion Studio**: 7-mode performance console backed by **140,966 indexed library entries (with 140,946 simulation-screened in our multi-speed workflow)**; floor rehearsal required |
| **Unitree Hardware & Bundles** | Hardware specs remain subject to Unitree SKU documentation & written confirmation | Written EXW/FOB/DDP quote within 1 business day; complimentary Pro single-robot entitlements available under approved written terms for qualified complete-robot orders |

## 5. Try Live Now — Open-Source Hub, Zero-Login 3D Sandbox & Experience Center

- **GUMA Open-Source Ecosystem Hub**: [Browse All 10 Repositories & Engineering Guides](https://www.lllrobots.com/en/opensource-hub.html?utm_source=github&utm_medium=org_profile&utm_campaign=guma-robots)

- **Zero-Login 25,645-Point 3D Virtual Sandbox**: [Launch GUMA Robots Studio 3D Sandbox](https://www.lllrobots.com/studio-demo/?lang=en&utm_source=github&utm_medium=org_profile&utm_campaign=guma-robots) — inspect LiDAR point clouds, navigation tracks, and safety fences directly in your browser without signup.

- **Unitree Robotics Experience Center Shanghai**: [Book an On-Site Visit or 15-Min Live Video Walkthrough](https://www.lllrobots.com/en/shanghai-showroom.html?utm_source=github&utm_medium=org_profile&utm_campaign=guma-robots) — 1F, Bldg 3, Zone B, Lane 188 Yizhou Rd, Shanghai (live physical G1, H2, Go2, and As2 hardware).

- **1080P Software Walkthroughs**: [GUMA Robots Studio Demos](https://www.lllrobots.com/en/studio.html?utm_source=github&utm_medium=org_profile&utm_campaign=guma-robots) · [GUMA Motion Studio Demos](https://www.lllrobots.com/en/motion-studio.html?utm_source=github&utm_medium=org_profile&utm_campaign=guma-robots)

- **Written Quote Within 1 Business Day (EXW / FOB / DDP)**: <https://www.lllrobots.com/en/contact.html?source=g1-edu&utm_source=github&utm_medium=org_profile&utm_campaign=guma-robots#rfq-form>

- **Overseas WhatsApp Business Desk**: [+86 199 0379 9558](https://wa.me/8619903799558?text=Hi%20GUMA%20Robots%2C%20I%20found%20github.com%2Fguma-robots%20and%20would%20like%20a%20Unitree%20quote%20and%20live%20demo.) · **Direct Hotline**: `+86 400-160-6010`

## 6. Honest Engineering Boundaries

Offline pre-flight validators, quadruped mission/geofence checks, simulation replay benchmarks, normalized App/DDS state bridges, and candump diagnosers verify serialized payloads, JSON schemas, and offline captures only; physical robot deployment remains `PENDING` until validated with `unitree_mujoco`, site-specific hazardous-area certifications (such as `Ex db mb IIB T4 Gb` for Unitree B2-Ex), a load-rated overhead gantry (for humanoids), and a wired hardware emergency stop. Commercial **GUMA Motion Studio** clips are simulation-screened and require physical floor rehearsal prior to live events; Unitree H2 / H2-X remains scoped to bipedal research and static display rather than commercial stage dancing.
