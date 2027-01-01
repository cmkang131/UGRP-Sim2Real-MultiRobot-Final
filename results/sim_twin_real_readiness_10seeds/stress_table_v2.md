# 10-Trial Randomized Real-Readiness Stress Test (Upgrades A/B/C + MuJoCo Telemetry)

- **Trials**: 4 (`blue_room0`, `--randomize-seed`, 100% REAL ACT `step8000`)
- **Leg 1 (`ugrp1` pick -> Doorway 0|1)**: `4/4 = 100.0%` (1st-try ACT pick: `4/4`)
- **Leg 2 (`ras2` pick -> AprilTag ID 1)**: `4/4 = 100.0%` (1st-try ACT pick: `4/4`)
- **Full 2-Robot E2E Relay**: **`4/4 = 100.0%`**
- **Zero Wall-Contact Trials (`0` steps on both robots)**: **`4/4`**
- **Zero Room-Violation Trials**: **`4/4`**
- **Doorway 0|1 Drop Accuracy (Leg 1 pass)**: median `5.46 cm` (mean `5.89 cm`)
- **Sign 1 Final Accuracy (E2E pass)**: median `32.39 cm` (mean `32.32 cm`)

| seed | E2E | ugrp1 ok (att) | door01 (dx, \|dy\|, dist cm) | ugrp1 wall (steps / N) | ras2 ok (att) | sign1 dist cm | ras2 wall (steps / N) | room viol | wall s | abort |
|---:|:---:|---|---:|---:|---|---:|---:|---:|---:|---|
| 5 | PASS | OK (1) | (+6.2, 5.9, 8.6) | 0 / 0.0 | OK (1) | 33.0 | 0 / 0.0 | 0 | 202.2 | - |
| 6 | PASS | OK (1) | (+3.6, 1.9, 4.1) | 0 / 0.0 | OK (1) | 31.5 | 0 / 0.0 | 0 | 223.1 | - |
| 7 | PASS | OK (1) | (+2.8, 3.8, 4.7) | 0 / 0.0 | OK (1) | 32.7 | 0 / 0.0 | 0 | 194.7 | - |
| 1 | PASS | OK (1) | (+6.0, 1.4, 6.2) | 0 / 0.0 | OK (1) | 32.1 | 0 / 0.0 | 0 | 167.6 | - |
