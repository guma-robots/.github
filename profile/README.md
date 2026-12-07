# GUMA Robots — Open-Source Engineering Suite for Unitree Robotics

**GUMA Robots** (`github.com/guma-robots`) directly ships **3 Phase-1 clean-room open-source repositories** verified by **53 passing offline unit tests** covering **serialized Quest 3 teleoperation framing & declarative SONIC pre-flight validation**, **Open 9-Layer Semantic Map standards & read-only HTML viewing**, and **humanoid `0.90x` descriptor kinematic QA & clustering** for **Unitree G1 EDU, H2 / H2-X (25p9), R1, Go2 EDU, As2 EDU, and B2** engineers in 2026. Maintained by **GUMA Robots** (Shanghai)—builders of **GUMA Robots Studio** and **GUMA Motion Studio** (<https://www.lllrobots.com/en/>).

## 1. Phase-1 Open-Source Repositories (`53/53` Offline Code Tests PASS)

| Repository | Offline Scope (Zero External Dependencies) | Verified Tests | License |
| --- | --- | --- | --- |
| [`unitree-sonic-quest3-teleop`](https://github.com/guma-robots/unitree-sonic-quest3-teleop) | Serialized Quest 3 6-DoF frame simulator, strict Boolean dead-man/E-stop latching, finite velocity guard & declarative SONIC `0.90x` pre-flight (zero weights) | `18/18` PASS | `MIT` |
| [`unitree-layered-semantic-map`](https://github.com/guma-robots/unitree-layered-semantic-map) | Open 9-layer semantic map JSON Schema (`L1`–`L9`), finite geometry, unique road-node IDs, fence-vs-waypoint/road-edge audit & offline 7-overlay HTML5 viewer | `19/19` PASS | `Apache-2.0` |
| [`humanoid-motion-retarget-cluster`](https://github.com/guma-robots/humanoid-motion-retarget-cluster) | Descriptor-level `0.90x` kinematic QA (`--strict` CI gate), structured CLI error JSON, pure-Python deterministic clustering & static HTML5 Canvas scatter plot (`24` synthetic descriptors) | `16/16` PASS | `Apache-2.0` |

## 2. Architecture, Clean-Room Safety & Open-Core Diagrams

![GUMA Robots Phase-1 Open-Source Suite](https://raw.githubusercontent.com/guma-robots/.github/main/docs/arch_pipeline.svg)

![Fail-Closed Safety and Pre-Flight Boundary](https://raw.githubusercontent.com/guma-robots/.github/main/docs/safety_gate_flow.svg)

![Open-Source Scope vs Commercial Studio Products](https://raw.githubusercontent.com/guma-robots/.github/main/docs/opencore_scope.svg)

## 3. Open-Source Code Licenses vs. Optional Commercial Software (`GUMA Robots`)

| Category | Open-Source Repositories (`MIT` / `Apache-2.0`) | Optional Commercial Software & Hardware Orders (`GUMA Robots`) |
| --- | --- | --- |
| **Governing Terms** | Each repository's `MIT` or `Apache-2.0` license governs all code, schemas, docs, and original SVG diagrams in that repo, including commercial use | Separate proprietary software agreements, support SLAs, and written hardware order terms ([`COMMERCIAL_LICENSE.md`](https://github.com/guma-robots/.github/blob/main/COMMERCIAL_LICENSE.md)) |
| **Semantic Mapping & Fleet Console** | Open 9-layer JSON Schema, offline validator & read-only HTML viewer | **GUMA Robots Studio**: multi-session mapping, captured CAD/PDF alignment example (`3.4 mm` residual in recorded console demo) & 6 geofence tools |
| **Motion QA & Stage Choreography** | Descriptor `0.90x` QA, clustering & static HTML plot (`24` synthetic samples) | **GUMA Motion Studio**: 7-mode performance console backed by **140,966 indexed library entries (with 140,946 simulation-screened in our multi-speed workflow)**; floor rehearsal required |
| **Unitree Hardware & Bundles** | Hardware specs remain subject to Unitree SKU documentation & written confirmation | Written EXW/FOB/DDP quote within 1 business day; complimentary Pro single-robot entitlements available under approved written terms for qualified complete-robot orders |

## 4. Try Live Now — Zero-Login 3D Sandbox, Experience Center & Direct Desk

- **Zero-Login 25,645-Point 3D Virtual Sandbox**: [Launch GUMA Robots Studio 3D Sandbox](https://www.lllrobots.com/studio-demo/?lang=en&utm_source=github&utm_medium=org_profile&utm_campaign=guma-robots) — inspect LiDAR point clouds, navigation tracks, and safety fences directly in your browser without signup.

- **Unitree Robotics Experience Center Shanghai**: [Book an On-Site Visit or 15-Min Live Video Walkthrough](https://www.lllrobots.com/en/shanghai-showroom.html?utm_source=github&utm_medium=org_profile&utm_campaign=guma-robots) — 1F, Bldg 3, Zone B, Lane 188 Yizhou Rd, Shanghai (live physical G1, H2, Go2, and As2 hardware).

- **1080P Software Walkthroughs**: [GUMA Robots Studio Demos](https://www.lllrobots.com/en/studio.html?utm_source=github&utm_medium=org_profile&utm_campaign=guma-robots) · [GUMA Motion Studio Demos](https://www.lllrobots.com/en/motion-studio.html?utm_source=github&utm_medium=org_profile&utm_campaign=guma-robots)

- **Written Quote Within 1 Business Day (EXW / FOB / DDP)**: <https://www.lllrobots.com/en/contact.html?source=g1-edu&utm_source=github&utm_medium=org_profile&utm_campaign=guma-robots#rfq-form>

- **Overseas WhatsApp Business Desk**: [+86 199 0379 9558](https://wa.me/8619903799558?text=Hi%20GUMA%20Robots%2C%20I%20found%20github.com%2Fguma-robots%20and%20would%20like%20a%20Unitree%20quote%20and%20live%20demo.) · **Direct Hotline**: `+86 400-160-6010`

## 5. Honest Engineering Boundaries

Offline pre-flight validators verify serialized frames, JSON schemas, and descriptor bounds only; physical robot deployment remains `PENDING` until validated with `unitree_mujoco`, a load-rated overhead gantry (for humanoids), and a wired hardware emergency stop. Commercial **GUMA Motion Studio** clips are simulation-screened and require physical floor rehearsal prior to live events; Unitree H2 / H2-X (25p9) remains scoped to bipedal research and static display rather than commercial stage dancing.
