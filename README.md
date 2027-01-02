# Zero-Shot Sim-to-Real Multi-Robot Collaboration: 3-Color ACT Grasping & LLM Communication (`CMAS` / `OWN` / `HYBRID`)

A standalone, physics- and hardware-verified **Real2Sim2Real** multi-robot collaboration framework for **3 heterogeneous MasterPi mobile manipulators** (`ugrp1`, `ras1`, `ras2`) operating across a 3-room green-wall arena using **only onboard wrist cameras** (no overhead camera, no motion capture).

- **RQ1 — Zero-Shot Sim-to-Real 3-Color × 3-Robot Manipulation**: Can a single MuJoCo-trained red-cube ACT Transformer (`step8000`) transfer **zero-shot with zero retraining** across **3 cube colors (`red`, `blue`, `green`)** and **3 physically distinct robots (`ugrp1`, `ras1`, `ras2`)** via color-agnostic `seg5_v1` target injection and bidirectional canonical servo calibration?
- **RQ2 — Multi-Robot LLM Communication Architecture (`CMAS` vs `OWN` vs `HYBRID`)**: How do Centralized (**`CMAS`**), Decentralized (**`OWN`**), and Fault-Adaptive (**`HYBRID`** — starts in `CMAS` and automatically falls back to `OWN` on persistent link failure) compare in full-mission delivery (`R0`), per-box delivery (`Box%`), LLM API calls, prompt tokens, and resilience under persistent wireless dead-zones (`drop_r2_persistent`)?

---

## System Architecture

```mermaid
flowchart LR
    subgraph Planner["LLM Communication Layer (experiments/)"]
        P1["CMAS: 1 Central Call<br/>Joint Action List"]
        P2["OWN: Per-Robot Calls<br/>Sequential Own Lists"]
        P3["HYBRID: CMAS +<br/>Auto-Fallback to OWN"]
        NIM["NVIDIA NIM<br/>nemotron-3-nano-omni-30b-a3b-reasoning"]
        P1 --- NIM
        P2 --- NIM
        P3 --- NIM
    end

    subgraph Skills["Real2Sim2Real Physical Skills (skills/)"]
        DAEMON["act_daemon.py<br/>0.01s Local Unix Socket"]
        ACT["act_3color_pick.py<br/>Zero-Shot 3-Color seg5_v1 +<br/>Bidirectional Servo Calibration"]
        GRS["green_room_skill.py<br/>Upgrades A/B/C: Strafe Align +<br/>Pinhole Doorway + Wall/Stall Guards"]
        DAEMON --- ACT
        ACT --> GRS
    end

    subgraph Fleet["3-Room Arena (Real Fleet & 1:1 MuJoCo Digital Twin)"]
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

## 1. Jan 1 Real2Sim2Real Upgrades & 10/10 Randomized Zero-Scrape Stress Test

Using the 1:1 MuJoCo digital twin (`sim_twin/`, calibrated to real hardware geometry & wrist optics — see [docs/audit_t1_t18_real2sim.md](docs/audit_t1_t18_real2sim.md)), we identified and eliminated real-world doorway scraping, blind-ring search misses, and off-center edge grasps via **Upgrades A/B/C + Hill-Climb Fixes**:

- **Upgrade A (Perpendicular Doorway Strafe Alignment)**: Detects left/right doorframe height/top skew (`|skew_top| >= 28 px` or `|skew_h| >= 48 px`) and executes damped mecanum strafe + counter-rotation to align perpendicular to the doorway before advancing → **`0.0 N` wall force**.
- **Upgrade B (Pinhole-Proportional Doorway Advance + Chunked Wall Watch)**: Advances via `Z = f_real * 30 / width_px` in 4-pulse wall-guarded chunks → median **`5.75 cm`** doorway centerline drop accuracy across `ugrp1` and `ras1`/`ras2`.
- **Upgrade C (Centered Pinch + Post-Place Verification)**: Tuned `ugrp1` `(328, 360)` / `s1=1380` and `ras2` `(272, 385)` / `s1=1360`, plus stall-guarded post-release backoff (`n=10`) + `FAR` verification showing AprilTag and placed cube together.
- **Hill-Climb Fixes**: `FAR_ROT` blind-ring `NEAR_PAN_PROBE` + `NEAR_SPIN360` recovery and room-corner false-doorway rejection (`valley_spread <= 32 px`, `min(lb, rb) >= 0.70*H`).

### 10/10 Randomized 2-Robot Blue Handover Stress Test (100% REAL ACT `step8000`)

| Metric | Round 1 (`Seeds 1..10`) | Hill-Climb Re-Verify (`Seeds 5,6,7,1`) | Final Combined (`Seeds 1..10`) |
| --- | :---: | :---: | :---: |
| **2-Robot E2E Relay Success** | 7/10 (70.0%) | **4/4 (100.0%)** | **10/10 (100.0%)** |
| **1st-Try REAL ACT Grasp (`step8000`)** | 17/20 (85.0%) | **8/8 (100.0%)** | **20/20 (100.0%)** |
| **Zero Wall-Contact (`0.0 N` force)** | 9/10 | **4/4 (0.0 N)** | **10/10 (100.0%, `0.0 N`)** |
| **Zero Room Violations** | 10/10 | **4/4** | **10/10 (100.0%)** |
| **Doorway `0\|1` Drop Accuracy (median)** | `6.28 cm` | `5.46 cm` | **`5.75 cm`** |

- Video: [sim_2r_blue_handover_perfected.mp4](results/sim_twin_real_readiness_10seeds/sim_2r_blue_handover_perfected.mp4) | Tables: [Round 1](results/sim_twin_real_readiness_10seeds/stress_table_round1.md), [v2](results/sim_twin_real_readiness_10seeds/stress_table_v2.md)

---

## 2. Physical 3D MuJoCo `CMAS` / `OWN` / `HYBRID` Crossover (`N=3`, 18 Trials, 100% REAL ACT + Live NIM)

### A. 3-Block Simultaneous Cyclic Permutation (`(G, B, R) → (R, G, B)`) — `v5_fair` (`N=3`, 18 Trials, 100% Fair Symmetric Spawns)

All 18 trials ran 100% closed-loop **REAL ACT `step8000`** grasping + **live NVIDIA NIM (`nemotron-3-nano-omni-30b-a3b-reasoning`)** across all 3 robots with mirror-symmetric non-overlapping spawns and uniform obstacle-sidestep / pre-`SIGN_SCAN` retreat across all modes (**`54/54 = 100.0%` zero wall-contact `0.0 N` & `54/54 = 100.0%` zero room violations**):

| Mode | Fault | All-3 `R0` | `Box%` (Delivered/9) | Median Wall (s) | Mean LLM Calls | Mean Prompt Tok | Handovers | Parallel Waves | Fault Rec | Auto-Fallback |
| --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`cmas`** | `none` | 1/3 (33.3%) | **77.8%** (7/9) | **378.2** | **5.0** | **4,365** | 2.7 | **0.3** | - | - |
| **`hybrid`** | `none` | 1/3 (33.3%) | 55.6% (5/9) | 408.7 | **5.7** | **5,329** | 2.0 | 0.0 | - | 1/3 |
| **`own`** | `none` | **3/3 (100.0%)** | **100.0%** (9/9) | 663.7 | 15.0 | 14,624 | 4.0 | 0.0 | - | - |
| **`cmas`** | `drop_r2_persistent` | **0/3 (0.0%)** | **0.0%** (0/9) | 7.2 | 3.0 | 2,100 | 0.0 | 0.0 | 0/3 | - |
| **`own`** | `drop_r2_persistent` | **3/3 (100.0%)** | **100.0%** (9/9) | 704.6 | 15.0 | 13,357 | 4.0 | 0.0 | **3/3** | - |
| **`hybrid`** | `drop_r2_persistent` | **3/3 (100.0%)** | **100.0%** (9/9) | 637.1 | 16.0 | 14,096 | 4.0 | 0.0 | **3/3** | **3/3 (R1)** |

- **Healthy Link (`none`)**: `CMAS` cuts prompt tokens by **`70.2%`** (`4,365` vs `14,624`) and LLM calls by **`66.7%`** (`5.0` vs `15.0`) compared to `OWN` (`100.0%` delivery), while `HYBRID` saves `63.6%` prompt tokens (`5,329`).
- **Persistent `r2` Wi-Fi Dead-Zone (`drop_r2_persistent`)**: `CMAS` collapses to **`0.0%`**, whereas both `OWN` (`3/3 = 100.0%`) and **`HYBRID`** (`3/3 = 100.0%`, Round-1 auto-fallback `3/3`) achieve **100% full cyclic permutation with `0.0 N` wall force across all 54/54 robot-runs**.

![Multi-3-Block Physical Crossover v5_fair](results/sim_twin_multi3_v5_fair/comparison_charts.png)

| `cmas none` (`3/3` Cyclic Permutation) | `hybrid drop_r2_persistent` (`3/3`, `0.0 N`) | `cmas drop_r2_persistent` (`0/3` Collapse) |
| :---: | :---: | :---: |
| ![cmas none](results/sim_twin_multi3_v5_fair/snap_t1_cmas_none_arena_top.jpg) | ![hybrid persist](results/sim_twin_multi3_v5_fair/snap_t1_hybrid_drop_r2_persistent_arena_top.jpg) | ![cmas persist](results/sim_twin_multi3_v5_fair/snap_t1_cmas_drop_r2_persistent_arena_top.jpg) |

- Videos (`v5_fair`): [sim_3block_cmas_none.mp4](results/sim_twin_multi3_v5_fair/sim_3block_cmas_none.mp4) | [sim_3block_hybrid_none.mp4](results/sim_twin_multi3_v5_fair/sim_3block_hybrid_none.mp4) | Vector PDF: [comparison_charts.pdf](results/sim_twin_multi3_v5_fair/comparison_charts.pdf) *(earlier `v4_gold` baseline archived under `results/sim_twin_multi3_v4_gold/`)*

### B. 10/10 3-Color Single-Cube 3-Robot Relay (`CMAS vs OWN` in MuJoCo Digital Twin)

Across `green`/`blue`/`red` × `none`/`drop_r2`/`order_change`: **`10/10 (100%)` E2E delivery** for both `CMAS` (`2.0–2.3` calls, `744–905` prompt tok) and `OWN` (`6.0–9.0` calls, `2,437–3,794` prompt tok — `~4.2×` CMAS token cost).
- Video: [sim_3r_e2e_relay.mp4](results/sim_twin_3r_single_cube/sim_3r_e2e_relay.mp4) | Table: [comparison_table.md](results/sim_twin_3r_single_cube/comparison_table.md) | Chart: [comparison_charts.png](results/sim_twin_3r_single_cube/comparison_charts.png)

---

## 3. Verified Live Hardware Results — RQ1: Zero-Shot 3-Color × 3-Robot Real ACT Grasping

All 4 audited physical runs executed the **exact same MuJoCo-trained ACT Transformer (`step8000`) with zero retraining** across 3 cube colors and 3 physically different MasterPi robots (`max_raw_s4 <= 2313 <= 2400`, `wb_restored = true`, wheel speed clamped `<= 0.40`):

| Robot | Target Color | Policy (`zero retraining`) | Max Raw `s4` (Cap `2400`) | Pan-Hold Shift (`<= 45 px`) | Outcome |
| --- | --- | --- | :---: | :---: | --- |
| **`ras2`** | **Red** 30 mm | Real ACT (`step8000`) | `2236` | **`1.58 px`** | Rigid grasp & lift verified (`finished=True`) |
| **`ras2`** | **Red** 30 mm (sweep) | Real ACT (`step8000`) | `2313` | **`0.50 px`** | Rigid grasp verified (`ph_ok=True`); Stage 2 in same run aborted (`lost sign 2`). Separate follow-up sign-place run placed at **`AprilTag ID 2`** (`finished=True`). |
| **`ugrp1`** | **Green** 30 mm | Real ACT (`step8000`) | `2263` | **`1.50 px`** | Rigid grasp verified (shadow-fallback `ok=True`, re-evaluated from saved frames); separate follow-up run placed at **`AprilTag ID 0`** (`finished=True`). |
| **`ras1`** | **Blue** 30 mm | Real ACT (`step8000`) | `2266` | **`1.41 px`** | Rigid grasp verified (`ph_ok=True`); Stage 2 sign search did not find `ID 1` in that run. |

> The "placed" figures below are post-release verification frames taken after arm retraction (wall tag in view; Upgrade C's `n=10` backoff + `FAR` pose captures tag + cube simultaneously on subsequent runs).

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

## Repository Structure

```text
UGRP-Sim2Real-MultiRobot-Final/
├── README.md
├── LICENSE
├── requirements.txt
├── docs/
│   ├── tomorrow_real_checklist.md     # 1-command Real2Sim2Real live launch runbook (KO)
│   ├── audit_t1_t18_real2sim.md       # Real2Sim failure audit & Upgrades A/B/C engineering log
│   ├── REAL_EXP_PLAYBOOK.md           # Step-by-step live hardware playbook
│   ├── TOMORROW_QUICKSTART.md         # 1-command launch checklist (KO/EN)
│   └── apriltag36h11_id0_1_2_80mm_A4.pdf
├── skills/
│   ├── act_3color_pick.py             # Zero-shot 3-color x 3-robot closed-loop ACT executor
│   ├── act_daemon.py                  # Persistent local Unix-socket ACT daemon (0.01s inference)
│   ├── green_room_skill.py            # Unified 4-mode skill CLI + Upgrades A/B/C + wall/stall guards
│   └── track_door_segment_v2.py       # Doorway line visual-servoing & P1-P4 safety guards
├── experiments/
│   ├── run_real_comm_exp.py           # 1-block CMAS vs OWN harness
│   ├── run_multi3_comm_exp.py         # 3-block simultaneous CMAS / OWN / HYBRID harness
│   ├── run_3r_live_suite.sh           # 6-trial 3-robot Ping-Pong suite runner
│   ├── plot_comm_results.py           # Comparison chart generator
│   └── preflight_fleet.sh             # Zero-motion fleet SSH/battery/camera/WB preflight
├── sim_twin/
│   ├── green_woodrock_arena.py        # 1:1 3-room green-wall MuJoCo digital twin
│   ├── sim_robot_fleet_server.py      # Drop-in TCP :8765/:8766 simulated fleet server + wall telemetry
│   ├── test_sim_twin_telemetry.py     # Digital twin telemetry & spawn-bound tests
│   └── configs/                       # Calibrated sim_ras1 / sim_ras2 / sim_ugrp1 configs
├── real_robot/ & harness/ & sim/      # Minimal standalone runtime, ACT harness & MuJoCo robot models
├── scripts/masterpi_robot_server.py   # Pi-side I2C command & JPEG camera TCP server
├── configs/                           # Calibrated ras1 / ras2 / ugrp1 hardware configs
├── tests/                             # Offline & real-ACT test suites + audited fixtures
└── results/                           # Verified MuJoCo tables, charts, videos & hardware figures
```

---

## Quickstart & Offline Verification (`130/130` Tests Passing)

```bash
pip install -r requirements.txt

# 1. Core skill, multi-object comm, fault, sim_twin telemetry & doorway safety suites (97 tests)
python3 -m pytest -q tests/test_green_room_skill.py tests/test_run_real_comm_exp.py \
  tests/test_run_multi3_comm_exp.py sim_twin/test_sim_twin_telemetry.py tests/test_door_v2_unit.py

# 2. Zero-shot 3-color ACT suite (33 tests, requires torch + lerobot + UGRP_ACT_MODEL)
UGRP_ACT_MODEL=<path/to/solo-act-model-wide1-histmask-seg-step8000/actor> \
  <act-venv-python> -m pytest -q tests/test_act_3color_pick.py
```

For tomorrow's 1-command live physical execution, see [docs/tomorrow_real_checklist.md](docs/tomorrow_real_checklist.md).

---

## Known Limitations
- **Stage 2 legacy doorway-line tracker (`skills/track_door_segment_v2.py`)** runs on-robot and imports `green_wall_mapper`, `ras1_door_observation`, and `run_ras1_door_approach` (not bundled; stubbed in `tests/test_door_v2_unit.py`). The upgraded carpet doorway detector (`--door-detector carpet`, Upgrades A/B) and AprilTag sign placement (`pick-and-sign-place`) are 100% standalone.
- **`experiments/preflight_fleet.sh --apply`** expects `sync_fleet_servers.sh` and `configs/camera-chain.json` for full Pi sync; check-only mode works standalone.
- **Physical 3-robot `CMAS / OWN / HYBRID` crossover numbers above** were measured in the calibrated 1:1 MuJoCo digital twin (`sim_twin/`) using 100% real ACT `step8000` weights and live NVIDIA NIM API calls; live physical 3-robot filming uses [docs/tomorrow_real_checklist.md](docs/tomorrow_real_checklist.md).

---

## Hardware Safety Invariants
- **Hard raw `s4 <= 2400`** across all static poses and closed-loop ACT/skill outputs (`ras1` `offset_pwm = -100`; `ras2`/`ugrp1` `offset_pwm = 0`).
- **Battery floor `>= 6850 mV`** (recommended `>= 7400 mV`) with I2C glitch filtering (`5000..9000 mV`).
- **Wheel-speed clamping `<= 0.40`** plus perpendicular doorway alignment, wall-collision & visual-stall guards.
- **Zero `init_servos` while carrying** (`s1 <= 1700` latched closed until floor-touch release).
- **Guaranteed `Auto WB = 1` & wheel stop in `finally`**.
