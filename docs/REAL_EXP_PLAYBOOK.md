# Real-Robot Experiment Runbook — Multi-Robot `CMAS vs OWN` + Zero-Shot 3-Color ACT

> **Stack**: Zero-Shot 3-Color × 3-Robot Real ACT Grasping (`skills/act_3color_pick.py`, `skills/green_room_skill.py`) + Carpet Doorway Handover + AprilTag `36h11` Final Sign Placement + NVIDIA NIM (`nvidia/nemotron-3-nano-omni-30b-a3b-reasoning`) + Onboard Wrist Camera only (no overhead camera).

```bash
REPO="${REPO:-$(pwd)}"
PY="${PY:-python3}"
SSH_CFG="${SSH_CFG:-$HOME/.ssh/ugrp_robots.conf}"
RAS1_IP="${RAS1_IP:-<RAS1_IP>}"
RAS2_IP="${RAS2_IP:-<RAS2_IP>}"
```

---

## Step 0 — Physical Setup, Wall Signs & NIM Healthcheck
1. **Wall signs (tape vertically, bottom edge ~5 cm above floor)**:
   - Print `docs/apriltag36h11_id0_1_2_80mm_A4.pdf` (3 pages: `ID 0 / 1 / 2`, 80 mm tag with 116 mm cut-guide box, A4 **100% actual size — do NOT scale-to-fit**).
   - **3-robot Ping-Pong line (`ugrp1,ras1,ras2`, `--sign-ids 0,1,2`)**:
     - Room 0 (`ugrp1`, `AprilTag ID 0`) ↔ Doorway 0|1 ↔ Room 1 (`ras1`, `AprilTag ID 1`) ↔ Doorway 1|2 ↔ Room 2 (`ras2`, `AprilTag ID 2`).
2. **Power on robots** with charged 2S Li-ion batteries (**`>= 6850 mV`** hard cutoff) and verify SSH aliases in `$SSH_CFG`.
3. **Quick NIM healthcheck** (`~/.config/nvidia/api_key`, mode `0600`):
   ```bash
   $PY "$REPO/experiments/run_real_comm_exp.py" --check-nim
   ```

---

## Step 1 — Fleet Preflight, Sync & Server Startup
```bash
# Check-only first (zero writes, zero motion):
bash "$REPO/experiments/preflight_fleet.sh"

# Sync configs, restore Auto WB=1, and start masterpi_robot_server.py:
bash "$REPO/experiments/preflight_fleet.sh" --apply --start-servers
```
Confirm all active robots report **`ONLINE | IDLE | BATTERY >= 6850 mV | AUTO_WB=1 | SERVER=UP | GO`**.

---

## Step 2 — Quick Skill Smoke Commands (`--dry-run` First)

```bash
# 1) Zero-shot ACT Pick + Doorway Handover (ras1, blue cube)
$PY "$REPO/skills/green_room_skill.py" pick-and-door-place --rig ras1 --color blue \
  --pick-policy act --door-detector carpet --direction right \
  --host "$RAS1_IP" --ssh-target ras1 --ssh-config "$SSH_CFG" \
  --calibration "$REPO/configs/ras1_green_20261223.json" \
  --min-battery-mv 6850 --out-dir "$REPO/runs/smoke_ras1_door" --dry-run

# 2) Zero-shot ACT Pick + AprilTag 36h11 Final Sign Place (ras2 -> ID 2, s4 <= 2400 enforced)
$PY "$REPO/skills/green_room_skill.py" pick-and-sign-place --rig ras2 --color red \
  --pick-policy act --sign 2 --marker-dict apriltag36h11 \
  --host "$RAS2_IP" --ssh-target ras2 --ssh-config "$SSH_CFG" \
  --calibration "$REPO/configs/ras2_green_oof_v2.json" \
  --min-battery-mv 6850 --out-dir "$REPO/runs/smoke_ras2_sign2" --dry-run
```

---

## Step 3 — 6-Trial 3-Robot Ping-Pong `CMAS vs OWN` Suite

`experiments/run_3r_live_suite.sh` runs forward (`0→1→2`) and reverse (`2→1→0`) trials across `none`, `drop_r2`, and `order_change` so no manual cube reset is required between consecutive trials, then builds `comparison_table.md` and `comparison_charts.png`.

```bash
# Dry-run verification (zero robot contact):
bash "$REPO/experiments/run_3r_live_suite.sh" --dry-run --planner replay --out /tmp/ugrp_3r_dry

# Live 6-trial suite (use --only 1,2 to resume/subset):
bash "$REPO/experiments/run_3r_live_suite.sh" --color green --planner nemotron --out "$REPO/runs/live_3r_pingpong"
```

---

## Mandatory Hardware Safety Invariants
| Check | Limit / Rule |
| --- | --- |
| Battery floor | **`>= 6850 mV`** (hard abort below cutoff, I2C glitch filter `5000..9000 mV`) |
| `ras2` / `ugrp1` `s4` | **`s4 <= 2400`** across ALL poses & runtime commands (`ras1` `offset_pwm=-100`, raw `s4 <= 2400`) |
| Wheel speed cap | Clamped to **`<= 0.40`** across all runtime policies |
| Carrying gripper | **Never call `init_servos`** while carrying (`s1 <= 1700` locked until floor-touch release) |
| White balance | `red` pick = `3800 K`; `blue`/`green`/`yellow` pick, doorway/sign search & `finally` = **`Auto WB=1`** |
| Secrets hygiene | `~/.config/nvidia/api_key` read per request, never printed, logged, or committed |
