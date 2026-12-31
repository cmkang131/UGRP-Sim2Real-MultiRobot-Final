# Zero-Shot Sim-to-Real Multi-Robot Collaboration: 3-Color ACT Grasping & LLM Communication (`CMAS vs OWN`)

A standalone, hardware-verified sim-to-real robotics framework for **3 heterogeneous MasterPi mobile manipulators** (`ugrp1`, `ras1`, `ras2`) collaborating across a 3-room green-wall arena using **only onboard wrist cameras** (no overhead camera, no motion capture).

- **RQ1 — Zero-Shot Sim-to-Real Manipulation**: Can a single red-cube ACT Transformer checkpoint (`step8000`, trained in MuJoCo simulation) transfer **zero-shot with zero retraining** across **3 cube colors (`red`, `blue`, `green`)** and **3 physically distinct robots (`ugrp1`, `ras1`, `ras2`)** via color-agnostic `seg5_v1` target injection and bidirectional canonical servo calibration?
- **RQ2 — Multi-Robot LLM Communication Architecture (`CMAS` vs `OWN`)**: How do Centralized Multi-Agent Planning (**`CMAS`**) and Decentralized Turn-Based Own-List Planning (**`OWN`**) compare in delivery rate (`R0`), LLM API calls, prompt token overhead, and fault resilience (`none`, `drop_r2` link drop, `order_change` mid-trial re-tasking)?

---

## System Architecture

```mermaid
flowchart LR
    subgraph Planner["LLM Communication Layer (experiments/run_real_comm_exp.py)"]
        P1["CMAS: 1 Central Call<br/>Joint Action List"]
        P2["OWN: Per-Robot Calls<br/>Sequential Own Lists"]
        NIM["NVIDIA NIM<br/>nemotron-3-nano-omni-30b-a3b-reasoning"]
        P1 --- NIM
        P2 --- NIM
    end

    subgraph Skills["Unified Physical Skills (skills/)"]
        ACT["act_3color_pick.py<br/>Zero-Shot 3-Color seg5_v1 +<br/>Bidirectional Servo Calibration"]
        GRS["green_room_skill.py<br/>Wall/Stall Guards + RAW Pan-Hold +<br/>Carpet Doorway / AprilTag 36h11 Place"]
        ACT --> GRS
    end

    subgraph Fleet["3-Room MasterPi Fleet (Onboard Wrist Camera Only)"]
        R0["Room 0: ugrp1<br/>AprilTag ID 0"]
        R1["Room 1: ras1<br/>AprilTag ID 1"]
        R2["Room 2: ras2<br/>AprilTag ID 2"]
        R0 <-->|"Doorway 0|1"| R1
        R1 <-->|"Doorway 1|2"| R2
    end

    Planner -->|"carry(box, sign)"| Skills
    Skills -->|"TCP :8765 / Cam :8766<br/>raw s4 <= 2400, batt >= 6850 mV"| Fleet
```

---

## Verified Hardware Results — RQ1: Zero-Shot 3-Color × 3-Robot Real ACT Grasping

All 4 audited live runs executed the **exact same MuJoCo-trained ACT Transformer (`step8000`) with zero retraining** across 3 cube colors and 3 physically different MasterPi robots (`max_raw_s4 <= 2313 <= 2400`, `wb_restored = true`, wheel speed clamped `<= 0.40`):

| Robot | Target Color | Policy (`zero retraining`) | Max Raw `s4` (Cap `2400`) | Pan-Hold Shift (`<= 45 px`) | Outcome |
| --- | --- | --- | :---: | :---: | --- |
| **`ras2`** | **Red** 30 mm | Real ACT (`step8000`) | `2236` | **`1.58 px`** | Rigid grasp & lift verified (`finished=True`) |
| **`ras2`** | **Red** 30 mm (sweep) | Real ACT (`step8000`) | `2313` | **`0.50 px`** | Rigid grasp verified (`ph_ok=True`); Stage 2 in the same run **aborted** (`lost sign 2 during approach`). A separate follow-up sign-place run then placed the cube at **`AprilTag ID 2`** (`finished=True`). |
| **`ugrp1`** | **Green** 30 mm | Real ACT (`step8000`) | `2263` | **`1.50 px`** | Rigid grasp verified (shadow-fallback `ok=True`, re-evaluated from saved frames); a separate follow-up sign-place run placed it at **`AprilTag ID 0`** (`finished=True`) |
| **`ras1`** | **Blue** 30 mm | Real ACT (`step8000`) | `2266` | **`1.41 px`** | Rigid grasp verified (`ph_ok=True`); Stage 2 sign search did not find `ID 1` in that run |

> The "placed" figures below are post-release verification frames taken after the arm retracts, so the wall tag is in view and the cube may sit below the frame edge.

### Visual Evidence (Real Wrist-Camera Captures & `seg5_v1` Overlays)

| `ras2` — Red Cube (ACT `seg5` t=25) | `ras2` — Rigid Pan-Hold (`1.58 px`) | `ras2` — Placed at `AprilTag ID 2` |
| :---: | :---: | :---: |
| ![ras2 red ACT seg5](results/figures/ras2_red_act_seg5_t025.jpg) | ![ras2 red pan verify](results/figures/ras2_red_act_verify_pan.jpg) | ![ras2 red placed ID 2](results/figures/ras2_red_placed_id2.jpg) |

| `ugrp1` — Green Cube (ACT `seg5` Close-Up) | `ugrp1` — Rigid Pan-Hold (`1.50 px`) | `ugrp1` — Placed at `AprilTag ID 0` |
| :---: | :---: | :---: |
| ![ugrp1 green ACT seg5](results/figures/ugrp1_green_act_seg5_closeup.jpg) | ![ugrp1 green pan verify](results/figures/ugrp1_green_act_verify_pan.jpg) | ![ugrp1 green placed ID 0](results/figures/ugrp1_green_placed_id0.jpg) |

| `ras1` — Blue Cube (ACT `seg5` t=25) | `ras1` — Rigid Pan-Hold (`1.41 px`) |
| :---: | :---: |
| ![ras1 blue ACT seg5](results/figures/ras1_blue_act_seg5_t025.jpg) | ![ras1 blue pan verify](results/figures/ras1_blue_act_verify_pan.jpg) |

---

## Live-NIM 3-Robot `CMAS vs OWN` Planning Benchmark *(Dry-Run)*

> **Transparency Note**: The benchmark below evaluates **live NVIDIA NIM (`nvidia/nemotron-3-nano-omni-30b-a3b-reasoning`, HTTP 200 ~`0.42 s`)** planning & full skill command generation across a **30-trial `--pick-policy act` dry-run matrix** (no physical wheel motion while the 3 robot batteries charge for the live 6-trial ping-pong run).

| Condition (3-Robot Line `ugrp1 → ras1 → ras2`) | Architecture | Delivery Rate `R0` | LLM API Calls | Prompt Tokens | Invalid Actions |
| --- | --- | :---: | :---: | :---: | :---: |
| **No Fault (`none`)** | **CMAS** | **100%** (1/1) | **2.0** | **744** | **0** |
| **No Fault (`none`)** | **OWN** | **100%** (1/1) | 18.0 | 8,093 | 8 |
| **Link Drop (`drop_r2`)** | **CMAS** | **100%** (1/1) | **2.0** | **744** | **0** |
| **Link Drop (`drop_r2`)** | **OWN** | **100%** (1/1) | 12.0 | 5,401 | 8 |
| **Order Change (`order_change`)** | **CMAS** | **100%** (1/1) | **2.0** | **762** | **0** |
| **Order Change (`order_change`)** | **OWN** | **100%** (1/1) | 6.0 | 2,476 | 0 |

Across the entire 30-trial verification matrix (18 live NIM + 12 offline `replay`): **`30/30 R0 = 1.00`, `aborted = 0`, `fault_recovered = 100%`**.

![CMAS vs OWN 3-Robot Dry-Run Benchmark](results/figures/cmas_vs_own_3r_dryrun_chart.png)

---

## Repository Structure

```text
UGRP-Sim2Real-MultiRobot-Final/
├── README.md
├── LICENSE                        # MIT
├── requirements.txt
├── docs/
│   ├── REAL_EXP_PLAYBOOK.md       # Step-by-step live hardware runbook
│   ├── TOMORROW_QUICKSTART.md     # 1-command launch checklist (KO/EN)
│   └── apriltag36h11_id0_1_2_80mm_A4.pdf
├── real_robot/                    # Minimal MasterPi calibration, camera, board, server & adapter runtime
├── harness/                       # Minimal ACT policy, rollout & seg5_v1 segmentation frontend
├── scripts/
│   └── masterpi_robot_server.py   # Pi-side I2C command & JPEG camera TCP server
├── skills/
│   ├── act_3color_pick.py         # Zero-shot 3-color x 3-robot closed-loop ACT executor
│   ├── green_room_skill.py        # Unified 4-mode skill CLI + wall/stall guards + doorway/sign placement
│   └── track_door_segment_v2.py   # Doorway line visual-servoing & P1-P4 safety guards
├── experiments/
│   ├── run_real_comm_exp.py       # CMAS vs OWN multi-robot planner & fault harness
│   ├── run_3r_live_suite.sh       # 6-trial 3-robot Ping-Pong suite runner (live & --dry-run)
│   ├── plot_comm_results.py       # 2x2 Okabe-Ito comparison chart generator
│   └── preflight_fleet.sh         # Zero-motion fleet SSH/battery/camera/WB preflight
├── configs/
│   ├── ras1_green_20261223.json
│   ├── ras2_green_oof_v2.json
│   └── ugrp1_exp.json
├── tests/
│   ├── test_green_room_skill.py   # 57 offline unit & mocked-session tests
│   ├── test_act_3color_pick.py    # 29 offline & real-ACT-model tests
│   ├── test_door_v2_unit.py       # 8 doorway-v2 safety & preset tests
│   └── fixtures/                  # Real wrist-camera & ArUco test fixtures
└── results/
    └── figures/                   # Audited hardware captures & benchmark charts
```

---

## Quickstart & Offline Verification

### 1. Install Core Dependencies
```bash
pip install -r requirements.txt
```
*(To run `tests/test_act_3color_pick.py` or live `--pick-policy act` inference, also install `torch` + `lerobot` and point `UGRP_ACT_MODEL` to the `solo-act-model-wide1-histmask-seg-step8000/actor` checkpoint.)*

### 2. Run Standalone Tests (`94/94` Passing)
```bash
# Syntax & shell checks
python3 -m py_compile skills/*.py experiments/*.py tests/*.py scripts/masterpi_robot_server.py
bash -n experiments/preflight_fleet.sh experiments/run_3r_live_suite.sh

# Core skill & doorway safety suites (65 tests, no GPU/model required)
python3 -m pytest -q tests/test_green_room_skill.py tests/test_door_v2_unit.py

# Zero-shot 3-color ACT suite (29 tests, requires torch + lerobot + UGRP_ACT_MODEL)
UGRP_ACT_MODEL=<path/to/solo-act-model-wide1-histmask-seg-step8000/actor> \
  <act-venv-python> -m pytest -q tests/test_act_3color_pick.py
```

### 3. Run Standalone 6-Trial 3-Robot Ping-Pong Dry-Run Suite
```bash
bash experiments/run_3r_live_suite.sh --dry-run --planner replay --out /tmp/final_repo_dry
cat /tmp/final_repo_dry/comparison_table.md
```

### 4. Live Robot Execution
See [docs/REAL_EXP_PLAYBOOK.md](docs/REAL_EXP_PLAYBOOK.md) for wall-sign printing, fleet preflight, and live 3-robot Ping-Pong execution.

---

## Known Limitations
- **Stage 2 doorway-line placement is not standalone yet.** `skills/track_door_segment_v2.py` runs on the robot and imports `green_wall_mapper`, `ras1_door_observation`, and `run_ras1_door_approach`, which this repo does not include. Unit tests stub them out. Sign placement (`pick-and-sign-place`) and picking do not depend on them.
- **`experiments/preflight_fleet.sh --apply`** expects `sync_fleet_servers.sh` and `configs/camera-chain.json`, which this repo does not include. Check-only mode (no `--apply`) works as-is.
- `tests/test_door_v2_unit.py::test_grasp_deterministic_rig_presets` checks the `s4` caps against `skills/green_room_skill.py` presets, because the original `grasp_deterministic.py` script is not part of this repo.
- The `CMAS vs OWN` numbers above come from a dry-run planning benchmark. Live 3-robot physical trials are still pending.

---

## Hardware Safety Invariants
- **Hard raw `s4 <= 2400`** across all static poses and closed-loop ACT/skill outputs (`ras1` uses `offset_pwm = -100`; `ras2`/`ugrp1` use `offset_pwm = 0`).
- **Battery floor `>= 6850 mV`** with I2C glitch filtering (`5000..9000 mV`) before and during execution.
- **Wheel-speed clamping `<= 0.40`** plus wall-collision & visual-stall guards.
- **Zero `init_servos` while carrying** (`s1 <= 1700` latched closed until floor-touch release).
- **Guaranteed `Auto WB = 1` & wheel stop in `finally`**.
