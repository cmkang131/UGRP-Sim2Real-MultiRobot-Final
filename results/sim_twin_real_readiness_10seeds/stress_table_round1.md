# 10-Trial Randomized Real-Readiness Stress Test (Upgrades A/B/C + MuJoCo Telemetry)

- **Trials**: 10 (`blue_room0`, `--randomize-seed`, 100% REAL ACT `step8000`)
- **Leg 1 (`ugrp1` pick -> Doorway 0|1)**: `10/10 = 100.0%` (1st-try ACT pick: `10/10`)
- **Leg 2 (`ras2` pick -> AprilTag ID 1)**: `7/10 = 70.0%` (1st-try ACT pick: `7/10`)
- **Full 2-Robot E2E Relay**: **`7/10 = 70.0%`**
- **Zero Wall-Contact Trials (`0` steps on both robots)**: **`9/10`**
- **Zero Room-Violation Trials**: **`10/10`**
- **Doorway 0|1 Drop Accuracy (Leg 1 pass)**: median `6.28 cm` (mean `7.14 cm`)
- **Sign 1 Final Accuracy (E2E pass)**: median `32.22 cm` (mean `32.59 cm`)

| seed | E2E | ugrp1 ok (att) | door01 (dx, \|dy\|, dist cm) | ugrp1 wall (steps / N) | ras2 ok (att) | sign1 dist cm | ras2 wall (steps / N) | room viol | wall s | abort |
|---:|:---:|---|---:|---:|---|---:|---:|---:|---:|---|
| 1 | PASS | OK (1) | (+7.4, 0.9, 7.4) | 0 / 0.0 | OK (1) | 32.0 | 0 / 0.0 | 0 | 168.9 | - |
| 2 | PASS | OK (1) | (+5.2, 1.3, 5.3) | 0 / 0.0 | OK (1) | 32.2 | 0 / 0.0 | 0 | 212.5 | - |
| 3 | PASS | OK (1) | (+3.0, 3.1, 4.3) | 0 / 0.0 | OK (1) | 36.3 | 0 / 0.0 | 0 | 175.1 | - |
| 4 | PASS | OK (1) | (+5.3, 3.2, 6.2) | 0 / 0.0 | OK (1) | 33.0 | 0 / 0.0 | 0 | 208.8 | - |
| 5 | FAIL | OK (1) | (+7.0, 3.5, 7.9) | 0 / 0.0 | FAIL (0) | - | 0 / 0.0 | 0 | 144.4 | ras2:blue cube not visible in NEAR after 2 back pulses |
| 6 | FAIL | OK (1) | (+2.5, 0.4, 2.5) | 0 / 0.0 | FAIL (0) | - | 0 / 0.0 | 0 | 160.6 | ras2:blue cube not visible in NEAR after 2 back pulses |
| 7 | FAIL | OK (1) | (-18.9, 7.2, 20.2) | 702 / 4.2 | FAIL (0) | - | 0 / 0.0 | 0 | 148.5 | ras2:blue cube not visible in NEAR after 2 back pulses |
| 8 | PASS | OK (1) | (+6.3, 0.3, 6.3) | 0 / 0.0 | OK (1) | 31.9 | 0 / 0.0 | 0 | 177.5 | - |
| 9 | PASS | OK (1) | (+2.4, 1.8, 3.0) | 0 / 0.0 | OK (1) | 29.5 | 0 / 0.0 | 0 | 206.9 | - |
| 10 | PASS | OK (1) | (+7.5, 3.3, 8.2) | 0 / 0.0 | OK (1) | 33.2 | 0 / 0.0 | 0 | 211.2 | - |
