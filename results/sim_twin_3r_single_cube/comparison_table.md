# CMAS vs OWN — real-robot trials

10 trials in runs/sim_twin_3r_act_cmas_vs_own_20270101. R0 = delivered/trials. Tokens: replay = len/4 estimate, nemotron = API usage.
Dry-run rows did not move robots and are not results.

| mode | robots | fault | planner | dry | R0 (n/N) | wall s (median) | LLM calls (mean) | prompt tok (mean) | completion tok (mean) | handovers (mean) | invalid | fault recovered | aborted |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| cmas | 3 | drop_r2 | nemotron | no | 1/1 = 1.00 | 214.6 | 2.0 | 744.0 | 152.0 | 2.0 | 0 | 1/1 | 0 |
| cmas | 3 | none | nemotron | no | 3/3 = 1.00 | 232.8 | 2.3 | 904.7 | 200.3 | 2.0 | 5 | - | 0 |
| cmas | 3 | order_change | nemotron | no | 1/1 = 1.00 | 145.1 | 2.0 | 762.0 | 197.0 | 1.0 | 0 | 1/1 | 0 |
| own | 3 | drop_r2 | nemotron | no | 1/1 = 1.00 | 234.5 | 9.0 | 3781.0 | 172.0 | 2.0 | 4 | 1/1 | 0 |
| own | 3 | none | nemotron | no | 3/3 = 1.00 | 223.6 | 9.0 | 3794.0 | 179.0 | 2.0 | 15 | - | 0 |
| own | 3 | order_change | nemotron | no | 1/1 = 1.00 | 148.4 | 6.0 | 2437.0 | 120.0 | 1.0 | 0 | 1/1 | 0 |
