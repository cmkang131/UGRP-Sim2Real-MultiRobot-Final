# Multi-3-Box CMAS vs OWN Comparison

18 trials in runs/sim_twin_multi3_v4_gold_20270101. R0 = all-3-boxes delivered / trials; Box% = mean(delivered_boxes/3).

| mode | robots | fault | planner | dry | R0 (n/N) | Box% | wall s (med) | LLM calls | prompt tok | comp tok | handovers | parallel waves | invalid | fault rec | fallback | aborted |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| cmas | 3 | drop_r2_persistent | nemotron | no | 0/3 = 0.00 | 0.0% | 7.0 | 3.0 | 2100.0 | 699.3 | 0.0 | 0.0 | 37 | 0/3 | - | 0 |
| cmas | 3 | none | nemotron | no | 1/3 = 0.33 | 77.8% | 575.3 | 5.7 | 5151.0 | 842.3 | 3.3 | 0.7 | 58 | - | - | 1 |
| hybrid | 3 | drop_r2_persistent | nemotron | no | 2/3 = 0.67 | 88.9% | 721.4 | 18.0 | 15715.0 | 842.3 | 4.0 | 0.0 | 95 | 2/3 | 3/3 | 1 |
| hybrid | 3 | none | nemotron | no | 0/3 = 0.00 | 66.7% | 446.9 | 7.0 | 6495.0 | 623.7 | 2.0 | 0.0 | 46 | - | 3/3 | 3 |
| own | 3 | drop_r2_persistent | nemotron | no | 0/3 = 0.00 | 66.7% | 451.1 | 11.0 | 9444.3 | 469.7 | 2.7 | 0.0 | 64 | 0/3 | - | 3 |
| own | 3 | none | nemotron | no | 0/3 = 0.00 | 66.7% | 443.9 | 10.0 | 9282.3 | 416.0 | 2.3 | 0.0 | 61 | - | - | 3 |
