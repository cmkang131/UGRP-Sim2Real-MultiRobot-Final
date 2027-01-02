# Multi-3-Box CMAS vs OWN Comparison

18 trials in runs/sim_twin_multi3_v5_fair_20270101. R0 = all-3-boxes delivered / trials; Box% = mean(delivered_boxes/3).

| mode | robots | fault | planner | dry | R0 (n/N) | Box% | wall s (med) | LLM calls | prompt tok | comp tok | handovers | parallel waves | invalid | fault rec | fallback | aborted |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| cmas | 3 | drop_r2_persistent | nemotron | no | 0/3 = 0.00 | 0.0% | 7.2 | 3.0 | 2100.0 | 625.7 | 0.0 | 0.0 | 36 | 0/3 | - | 0 |
| cmas | 3 | none | nemotron | no | 1/3 = 0.33 | 77.8% | 378.2 | 5.0 | 4365.0 | 704.7 | 2.7 | 0.3 | 47 | - | - | 1 |
| hybrid | 3 | drop_r2_persistent | nemotron | no | 3/3 = 1.00 | 100.0% | 637.1 | 16.0 | 14095.7 | 788.0 | 4.0 | 0.0 | 96 | 3/3 | 3/3 | 0 |
| hybrid | 3 | none | nemotron | no | 1/3 = 0.33 | 55.6% | 408.7 | 5.7 | 5329.3 | 488.3 | 2.0 | 0.0 | 24 | - | 1/3 | 2 |
| own | 3 | drop_r2_persistent | nemotron | no | 3/3 = 1.00 | 100.0% | 704.6 | 15.0 | 13356.7 | 611.7 | 4.0 | 0.0 | 87 | 3/3 | - | 0 |
| own | 3 | none | nemotron | no | 3/3 = 1.00 | 100.0% | 663.7 | 15.0 | 14623.7 | 536.3 | 4.0 | 0.0 | 70 | - | - | 0 |
