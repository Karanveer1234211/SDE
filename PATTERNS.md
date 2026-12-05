# patternlab v1.1 - every journey day

Declaration sha16 f7f64d9717f46c09. Costs 35 bp in the net columns. Selection excess = the pick's outcome minus the mean of its signal day's picks; timing excess = the selected days' mean minus the other days' mean. bp = basis points. A row 'D2 close' means: decided with what was known at the close of D2, judged from the D3 open. Yes/no outcomes (col<=n): 100 bp = 1 percentage point of probability; ignore their net column.

Rule: PASS = beats the noise bar (95th percentile, over every day/outcome/engine of the run, of the best noise |t| at its depth) AND confirmation 95% CI excludes 0 in its direction AND >=75% of years with >=30 rows share its sign AND the sign survives +-1 decile on every cut and leaving out any one year. WATCH = beats the bar and the confirmation mean has its sign. Else FAIL. Lockbox (from 2025-03-05) is spent: reported only.

Noise bars (one per family and depth, over every day and outcome): selection depth 1: 5.47, selection depth 2: 6.46, selection depth 3: 6.96, timing depth 1: 6.37, timing depth 2: 6.27

## The average pick by decision day (before any pattern)

| engine | decided at | outcome | rows | mean bp | net bp | 95% CI (day means) |
|---|---|---|---|---|---|---|
| D | D0 close | next open -> D5 close (at D0: the frozen trade) | 12401 | 126.2 | 91.2 | 73.2 to 179.7 |
| D | D0 close | next session, open -> close | 12401 | 14.0 | -21.0 | 4.5 to 23.1 |
| D | D1 close | next open -> close 5 sessions later | 12391 | 91.0 | 56.0 | 38.3 to 146.4 |
| D | D1 close | next session, open -> close | 12391 | -2.8 | -37.8 | -11.7 to 6.4 |
| D | D2 close | next open -> close 5 sessions later | 12381 | 67.4 | 32.4 | 14.0 to 122.9 |
| D | D2 close | next session, open -> close | 12381 | -15.7 | -50.7 | -24.6 to -6.8 |
| D | D3 close | next open -> close 5 sessions later | 12371 | 59.2 | 24.2 | 6.3 to 112.7 |
| D | D3 close | next session, open -> close | 12371 | -19.6 | -54.6 | -28.5 to -10.5 |
| D | D4 close | next open -> close 5 sessions later | 12361 | 48.3 | 13.3 | -4.2 to 103.9 |
| D | D4 close | next session, open -> close | 12361 | -17.5 | -52.5 | -25.9 to -8.5 |
| D | D5 close | next open -> close 5 sessions later | 12350 | 35.3 | 0.3 | -15.9 to 90.3 |
| D | D5 close | next session, open -> close | 12351 | -23.5 | -58.5 | -32.3 to -14.5 |
| D | D6 close | next open -> close 5 sessions later | 12340 | 28.5 | -6.5 | -23.7 to 82.9 |
| D | D6 close | next session, open -> close | 12341 | -25.0 | -60.0 | -33.9 to -16.4 |
| D | D7 close | next open -> close 5 sessions later | 12330 | 26.2 | -8.8 | -23.6 to 81.8 |
| D | D7 close | next session, open -> close | 12331 | -21.0 | -56.0 | -28.8 to -12.5 |
| D | D8 close | next open -> close 5 sessions later | 12320 | 22.2 | -12.8 | -28.9 to 78.3 |
| D | D8 close | next session, open -> close | 12321 | -29.5 | -64.5 | -37.5 to -19.8 |
| D | D9 close | next open -> close 5 sessions later | 12310 | 30.4 | -4.6 | -22.9 to 87.7 |
| D | D9 close | next session, open -> close | 12310 | -28.1 | -63.1 | -36.5 to -19.3 |
| ENS | D0 close | next open -> D5 close (at D0: the frozen trade) | 12485 | 129.5 | 94.5 | 80.1 to 183.9 |
| ENS | D0 close | next session, open -> close | 12486 | 22.0 | -13.0 | 12.7 to 30.8 |
| ENS | D1 close | next open -> close 5 sessions later | 12475 | 92.3 | 57.3 | 41.3 to 146.5 |
| ENS | D1 close | next session, open -> close | 12476 | -3.8 | -38.8 | -12.3 to 5.0 |
| ENS | D2 close | next open -> close 5 sessions later | 12465 | 75.6 | 40.6 | 25.1 to 130.2 |
| ENS | D2 close | next session, open -> close | 12466 | -12.9 | -47.9 | -21.3 to -4.2 |
| ENS | D3 close | next open -> close 5 sessions later | 12455 | 63.2 | 28.2 | 12.1 to 116.4 |
| ENS | D3 close | next session, open -> close | 12455 | -17.6 | -52.6 | -26.1 to -9.0 |
| ENS | D4 close | next open -> close 5 sessions later | 12445 | 51.0 | 16.0 | 0.8 to 101.7 |
| ENS | D4 close | next session, open -> close | 12445 | -16.7 | -51.7 | -25.0 to -8.4 |
| ENS | D5 close | next open -> close 5 sessions later | 12435 | 41.4 | 6.4 | -7.4 to 93.7 |
| ENS | D5 close | next session, open -> close | 12435 | -20.2 | -55.2 | -28.1 to -11.6 |
| ENS | D6 close | next open -> close 5 sessions later | 12425 | 38.4 | 3.4 | -10.4 to 89.5 |
| ENS | D6 close | next session, open -> close | 12425 | -21.0 | -56.0 | -29.5 to -12.0 |
| ENS | D7 close | next open -> close 5 sessions later | 12415 | 35.4 | 0.4 | -11.6 to 85.0 |
| ENS | D7 close | next session, open -> close | 12415 | -22.8 | -57.8 | -30.7 to -14.2 |
| ENS | D8 close | next open -> close 5 sessions later | 12405 | 38.1 | 3.1 | -11.1 to 87.2 |
| ENS | D8 close | next session, open -> close | 12405 | -26.9 | -61.9 | -35.0 to -19.0 |
| ENS | D9 close | next open -> close 5 sessions later | 12395 | 44.4 | 9.4 | -5.4 to 95.0 |
| ENS | D9 close | next session, open -> close | 12395 | -23.1 | -58.1 | -31.3 to -14.4 |

## PASS (7428)

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: js_ret_5 [std from the day's picks] < -0.4992 (bottom 30%) AND pn_D_downside_dev_60 [1-day angle] >= 1.9 deg AND pn_D_ll_run [5-day angle] >= 12.0 deg - t 7.21 (bar 6.96, FDR 0.00)
- discovery: 520 rows, 355 days, excess 130.3 bp (day-mean 131.9, 95% CI 101.5 to 163.9), net 129.1 bp
- confirmation: 196 rows, excess 41.0 bp (95% CI 1.8 to 74.0), net 26.0 bp
- lockbox (spent, report only): 224 rows, excess 19.3 bp, net 27.3 bp
- years {"2020": 135.4, "2021": 132.7, "2022": 142.2, "2023": 89.6, "2024": 45.0, "2025": 24.4} | jitter [140.4, 133.4, 105.7, 100.9, 130.0, 130.6, 106.8, 118.1] | leave-one-year-out worst 93.5 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_score [percentile among the day's picks] >= 0.7778 (top 30%) AND zx_rl_D_ema20 [5-day angle] >= 8.7 deg (top 20%) AND pn_D_downside_dev_60 [1-day angle] >= 1.9 deg - t 7.08 (bar 6.96, FDR 0.00)
- discovery: 500 rows, 353 days, excess 137.3 bp (day-mean 142.0, 95% CI 103.1 to 183.6), net 134.9 bp
- confirmation: 198 rows, excess 38.2 bp (95% CI 4.7 to 87.5), net 19.4 bp
- lockbox (spent, report only): 216 rows, excess 28.0 bp, net 32.4 bp
- years {"2020": 151.6, "2021": 129.1, "2022": 136.0, "2023": 141.0, "2024": 45.5, "2025": 9.2} | jitter [115.1, 140.3, 120.4, 117.2, 136.2, 139.6, 120.6, 116.7, 165.1] | leave-one-year-out worst 99.0 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: zx_rl_D_ema50 [3-day angle] >= 11.7 deg (top 10%) AND pn_D_hl_run [1-day angle] >= 0.0 deg and < 32.6 deg AND zx_X_z_D_drawdown_252 [5-day angle] < -3.9 deg (bottom 20%) - t 6.98 (bar 6.96, FDR 0.00)
- discovery: 686 rows, 377 days, excess 108.2 bp (day-mean 113.1, 95% CI 82.5 to 146.8), net 120.1 bp
- confirmation: 285 rows, excess 52.4 bp (95% CI 9.4 to 104.9), net 75.7 bp
- lockbox (spent, report only): 345 rows, excess 46.5 bp, net 64.1 bp
- years {"2020": 207.8, "2021": 121.6, "2022": 84.9, "2023": 95.5, "2024": 51.5, "2025": 54.8} | jitter [73.1, 94.7, 99.7, 99.8, 111.6, 99.8] | leave-one-year-out worst 82.0 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: zx_rl_D_ema50 [3-day angle] >= 11.7 deg (top 10%) AND pn_D_hl_run [1-day angle] >= 0.0 deg and < 32.6 deg AND pn_X_z_D_drawdown_252 [5-day angle] < -4.0 deg (bottom 20%) - t 6.96 (bar 6.96, FDR 0.00)
- discovery: 687 rows, 378 days, excess 107.8 bp (day-mean 112.4, 95% CI 80.7 to 146.4), net 119.6 bp
- confirmation: 285 rows, excess 52.4 bp (95% CI 9.4 to 104.9), net 75.7 bp
- lockbox (spent, report only): 345 rows, excess 46.5 bp, net 64.1 bp
- years {"2020": 207.8, "2021": 120.6, "2022": 84.9, "2023": 95.5, "2024": 51.5, "2025": 54.8} | jitter [72.9, 94.3, 99.4, 98.6, 111.6, 99.8] | leave-one-year-out worst 82.0 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: zx_rl_D_ema50 [3-day angle] >= 11.7 deg (top 10%) AND pn_D_hl_run [1-day angle] >= 0.0 deg and < 32.6 deg AND zx_D_drawdown_252 [5-day angle] < -3.9 deg (bottom 20%) - t 6.96 (bar 6.96, FDR 0.00)
- discovery: 687 rows, 378 days, excess 107.8 bp (day-mean 112.4, 95% CI 80.7 to 146.4), net 119.6 bp
- confirmation: 285 rows, excess 52.4 bp (95% CI 9.4 to 104.9), net 75.7 bp
- lockbox (spent, report only): 345 rows, excess 46.5 bp, net 64.1 bp
- years {"2020": 207.8, "2021": 120.6, "2022": 84.9, "2023": 95.5, "2024": 51.5, "2025": 54.8} | jitter [72.9, 94.3, 99.4, 98.6, 111.6, 99.8] | leave-one-year-out worst 82.0 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 2**: sc_STAGEDXC_20260929_001_score [percentile among the day's picks] >= 0.7778 (top 30%) AND pn_D_hl_run [1-day angle] >= 0.0 deg and < 32.6 deg - t 6.63 (bar 6.46, FDR 0.00)
- discovery: 1236 rows, 682 days, excess 67.4 bp (day-mean 68.4, 95% CI 50.5 to 85.8), net 60.2 bp
- confirmation: 429 rows, excess 31.7 bp (95% CI 6.5 to 64.9), net 16.3 bp
- lockbox (spent, report only): 505 rows, excess 16.5 bp, net 18.0 bp
- years {"2020": 56.2, "2021": 74.4, "2022": 77.5, "2023": 56.9, "2024": 36.1, "2025": 9.1} | jitter [55.9, 70.0, 65.1, 58.9, 33.9] | leave-one-year-out worst 52.7 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 2**: sc_STAGEDXC_20260929_001_rank [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_D_ll_run [5-day angle] >= 12.0 deg - t 6.58 (bar 6.46, FDR 0.00)
- discovery: 860 rows, 556 days, excess 82.9 bp (day-mean 88.0, 95% CI 67.0 to 110.1), net 80.4 bp
- confirmation: 292 rows, excess 34.3 bp (95% CI 2.4 to 101.8), net 15.3 bp
- lockbox (spent, report only): 321 rows, excess 10.0 bp, net 15.0 bp
- years {"2020": 68.5, "2021": 94.2, "2022": 96.8, "2023": 61.7, "2024": 44.2, "2025": -17.3} | jitter [66.2, 88.5, 67.4, 54.5, 78.7, 92.9] | leave-one-year-out worst 62.3 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 2**: sc_STAGEDXC_20260929_001_score [percentile among the day's picks] >= 0.7778 (top 30%) AND pn_D_ll_run [5-day angle] >= 12.0 deg - t 6.57 (bar 6.46, FDR 0.00)
- discovery: 874 rows, 564 days, excess 81.5 bp (day-mean 86.7, 95% CI 65.7 to 108.0), net 78.0 bp
- confirmation: 299 rows, excess 37.5 bp (95% CI 10.1 to 101.8), net 17.8 bp
- lockbox (spent, report only): 357 rows, excess 8.3 bp, net 13.1 bp
- years {"2020": 67.8, "2021": 91.0, "2022": 95.7, "2023": 61.1, "2024": 47.7, "2025": -17.3} | jitter [67.7, 86.3, 66.7, 52.1, 77.1, 91.7] | leave-one-year-out worst 62.2 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 2**: zx_rl_D_ema50 [3-day angle] >= 11.7 deg (top 10%) AND pn_D_ll_run [5-day angle] >= 12.0 deg - t 6.55 (bar 6.46, FDR 0.00)
- discovery: 605 rows, 365 days, excess 110.4 bp (day-mean 124.2, 95% CI 92.0 to 155.2), net 124.1 bp
- confirmation: 229 rows, excess 51.8 bp (95% CI 14.5 to 105.7), net 53.6 bp
- lockbox (spent, report only): 335 rows, excess 24.7 bp, net 41.4 bp
- years {"2020": 130.2, "2021": 127.3, "2022": 102.7, "2023": 72.0, "2024": 48.6, "2025": 61.0} | jitter [71.0, 94.5, 107.0, 120.3] | leave-one-year-out worst 84.6 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 2**: sc_STAGEDXE_20260929_001_rank < 3 (bottom 20%) AND ph_D_mdi14_rrank20 >= 0.9083 (top 20%) - t 6.51 (bar 6.46, FDR 0.00)
- discovery: 493 rows, 367 days, excess 120.9 bp (day-mean 123.3, 95% CI 88.6 to 158.2), net 108.0 bp
- confirmation: 158 rows, excess 53.9 bp (95% CI 12.5 to 97.3), net 63.5 bp
- lockbox (spent, report only): 217 rows, excess 37.9 bp, net 38.1 bp
- years {"2020": 142.4, "2021": 148.1, "2022": 85.1, "2023": 121.3, "2024": 58.7} | jitter [161.2, 94.2, 78.4, 93.4, 93.6, 138.3] | leave-one-year-out worst 92.3 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: rl_D_prev_high [percentile among the day's picks] < 0.3333 (bottom 30%) AND zx_D_drawdown_252 [1-day angle] >= 2.1 deg (top 30%) AND sc_STAGEDXE_20260929_001_score [percentile among the day's picks] < 0.3333 (bottom 30%) - t -8.63 (bar 6.96, FDR 0.00)
- discovery: 917 rows, 660 days, excess -172.6 bp (day-mean -171.3, 95% CI -220.7 to -120.2), net -113.4 bp
- confirmation: 302 rows, excess -78.3 bp (95% CI -185.1 to -11.8), net -0.2 bp
- lockbox (spent, report only): 328 rows, excess -64.4 bp, net -2.0 bp
- years {"2020": -134.6, "2021": -262.6, "2022": -169.7, "2023": -104.8, "2024": -80.4, "2025": -65.5} | jitter [-167.9, -161.3, -156.4, -144.0, -179.1, -159.8, -157.5, -176.9, -157.6] | leave-one-year-out worst -120.7 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: pr_rl_D_prev_high [percentile among the day's picks] < 0.3333 (bottom 30%) AND zx_D_drawdown_252 [1-day angle] >= 2.1 deg (top 30%) AND sc_STAGEDXE_20260929_001_score [percentile among the day's picks] < 0.3333 (bottom 30%) - t -8.63 (bar 6.96, FDR 0.00)
- discovery: 917 rows, 660 days, excess -172.6 bp (day-mean -171.3, 95% CI -220.7 to -120.2), net -113.4 bp
- confirmation: 302 rows, excess -78.3 bp (95% CI -185.1 to -11.8), net -0.2 bp
- lockbox (spent, report only): 328 rows, excess -64.4 bp, net -2.0 bp
- years {"2020": -134.6, "2021": -262.6, "2022": -169.7, "2023": -104.8, "2024": -80.4, "2025": -65.5} | jitter [-167.9, -161.3, -156.4, -144.0, -179.1, -159.8, -157.5, -176.9, -157.6] | leave-one-year-out worst -120.7 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: zx_rl_D_prev_high [percentile among the day's picks] < 0.3333 (bottom 30%) AND zx_D_drawdown_252 [1-day angle] >= 2.1 deg (top 30%) AND sc_STAGEDXE_20260929_001_score [percentile among the day's picks] < 0.3333 (bottom 30%) - t -8.63 (bar 6.96, FDR 0.00)
- discovery: 917 rows, 660 days, excess -172.6 bp (day-mean -171.3, 95% CI -220.7 to -120.2), net -113.4 bp
- confirmation: 302 rows, excess -78.3 bp (95% CI -185.1 to -11.8), net -0.2 bp
- lockbox (spent, report only): 328 rows, excess -64.4 bp, net -2.0 bp
- years {"2020": -134.6, "2021": -262.6, "2022": -169.7, "2023": -104.8, "2024": -80.4, "2025": -65.5} | jitter [-167.9, -161.3, -156.4, -144.0, -179.1, -159.8, -157.5, -176.9, -157.6] | leave-one-year-out worst -120.7 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND rl_D_prev_high [percentile among the day's picks] < 0.3333 (bottom 30%) AND zx_D_drawdown_252 [1-day angle] >= 2.1 deg (top 30%) - t -8.19 (bar 6.96, FDR 0.00)
- discovery: 841 rows, 632 days, excess -172.9 bp (day-mean -172.2, 95% CI -216.0 to -127.0), net -103.7 bp
- confirmation: 291 rows, excess -120.6 bp (95% CI -220.3 to -19.6), net -20.6 bp
- lockbox (spent, report only): 330 rows, excess -35.8 bp, net 12.7 bp
- years {"2020": -217.6, "2021": -210.1, "2022": -146.2, "2023": -106.3, "2024": -118.5, "2025": -134.9} | jitter [-151.2, -152.5, -167.0, -147.6, -168.6, -150.4, -150.1, -183.1, -154.9] | leave-one-year-out worst -145.2 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND pr_rl_D_prev_high [percentile among the day's picks] < 0.3333 (bottom 30%) AND zx_D_drawdown_252 [1-day angle] >= 2.1 deg (top 30%) - t -8.19 (bar 6.96, FDR 0.00)
- discovery: 841 rows, 632 days, excess -172.9 bp (day-mean -172.2, 95% CI -216.0 to -127.0), net -103.7 bp
- confirmation: 291 rows, excess -120.6 bp (95% CI -220.3 to -19.6), net -20.6 bp
- lockbox (spent, report only): 330 rows, excess -35.8 bp, net 12.7 bp
- years {"2020": -217.6, "2021": -210.1, "2022": -146.2, "2023": -106.3, "2024": -118.5, "2025": -134.9} | jitter [-151.2, -152.5, -167.0, -147.6, -168.6, -150.4, -150.1, -183.1, -154.9] | leave-one-year-out worst -145.2 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND zx_rl_D_prev_high [percentile among the day's picks] < 0.3333 (bottom 30%) AND zx_D_drawdown_252 [1-day angle] >= 2.1 deg (top 30%) - t -8.19 (bar 6.96, FDR 0.00)
- discovery: 841 rows, 632 days, excess -172.9 bp (day-mean -172.2, 95% CI -216.0 to -127.0), net -103.7 bp
- confirmation: 291 rows, excess -120.6 bp (95% CI -220.3 to -19.6), net -20.6 bp
- lockbox (spent, report only): 330 rows, excess -35.8 bp, net 12.7 bp
- years {"2020": -217.6, "2021": -210.1, "2022": -146.2, "2023": -106.3, "2024": -118.5, "2025": -134.9} | jitter [-151.2, -152.5, -167.0, -147.6, -168.6, -150.4, -150.1, -183.1, -154.9] | leave-one-year-out worst -145.2 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND pn_X_rank_D_rsi14 [1-day angle] >= 5.6 deg (top 30%) AND pr_rl_D_prev_close [percentile among the day's picks] < 0.3333 (bottom 30%) - t -8.16 (bar 6.96, FDR 0.00)
- discovery: 961 rows, 681 days, excess -157.4 bp (day-mean -154.9, 95% CI -199.4 to -111.5), net -91.8 bp
- confirmation: 287 rows, excess -177.0 bp (95% CI -283.6 to -59.4), net -71.1 bp
- lockbox (spent, report only): 331 rows, excess -40.5 bp, net -7.5 bp
- years {"2020": -152.0, "2021": -254.6, "2022": -145.1, "2023": -73.5, "2024": -174.2, "2025": -198.1} | jitter [-130.6, -140.5, -166.7, -143.2, -160.3, -131.0, -150.7, -162.1, -148.4] | leave-one-year-out worst -139.8 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND pr_D_rsi14 [1-day angle] >= 5.6 deg (top 30%) AND pr_rl_D_prev_close [percentile among the day's picks] < 0.3333 (bottom 30%) - t -8.16 (bar 6.96, FDR 0.00)
- discovery: 961 rows, 681 days, excess -157.4 bp (day-mean -154.9, 95% CI -199.4 to -111.5), net -91.8 bp
- confirmation: 287 rows, excess -177.0 bp (95% CI -283.6 to -59.4), net -71.1 bp
- lockbox (spent, report only): 331 rows, excess -40.5 bp, net -7.5 bp
- years {"2020": -152.0, "2021": -254.6, "2022": -145.1, "2023": -73.5, "2024": -174.2, "2025": -198.1} | jitter [-130.6, -140.5, -166.7, -143.2, -160.3, -131.0, -150.7, -162.1, -148.4] | leave-one-year-out worst -139.8 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND pr_X_rank_D_rsi14 [1-day angle] >= 5.6 deg (top 30%) AND pr_rl_D_prev_close [percentile among the day's picks] < 0.3333 (bottom 30%) - t -8.16 (bar 6.96, FDR 0.00)
- discovery: 961 rows, 681 days, excess -157.4 bp (day-mean -154.9, 95% CI -199.4 to -111.5), net -91.8 bp
- confirmation: 287 rows, excess -177.0 bp (95% CI -283.6 to -59.4), net -71.1 bp
- lockbox (spent, report only): 331 rows, excess -40.5 bp, net -7.5 bp
- years {"2020": -152.0, "2021": -254.6, "2022": -145.1, "2023": -73.5, "2024": -174.2, "2025": -198.1} | jitter [-130.6, -140.5, -166.7, -143.2, -160.3, -131.0, -150.7, -162.1, -148.4] | leave-one-year-out worst -139.8 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND pr_X_z_D_rsi14 [1-day angle] >= 5.6 deg (top 30%) AND pr_rl_D_prev_close [percentile among the day's picks] < 0.3333 (bottom 30%) - t -8.16 (bar 6.96, FDR 0.00)
- discovery: 961 rows, 681 days, excess -157.4 bp (day-mean -154.9, 95% CI -199.4 to -111.5), net -91.8 bp
- confirmation: 287 rows, excess -177.0 bp (95% CI -283.6 to -59.4), net -71.1 bp
- lockbox (spent, report only): 331 rows, excess -40.5 bp, net -7.5 bp
- years {"2020": -152.0, "2021": -254.6, "2022": -145.1, "2023": -73.5, "2024": -174.2, "2025": -198.1} | jitter [-130.6, -140.5, -166.7, -143.2, -160.3, -131.0, -150.7, -162.1, -148.4] | leave-one-year-out worst -139.8 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND zx_X_rank_D_rsi14 [1-day angle] >= 5.6 deg (top 30%) AND pr_rl_D_prev_close [percentile among the day's picks] < 0.3333 (bottom 30%) - t -8.16 (bar 6.96, FDR 0.00)
- discovery: 961 rows, 681 days, excess -157.4 bp (day-mean -154.9, 95% CI -199.4 to -111.5), net -91.8 bp
- confirmation: 287 rows, excess -177.0 bp (95% CI -283.6 to -59.4), net -71.1 bp
- lockbox (spent, report only): 331 rows, excess -40.5 bp, net -7.5 bp
- years {"2020": -152.0, "2021": -254.6, "2022": -145.1, "2023": -73.5, "2024": -174.2, "2025": -198.1} | jitter [-130.6, -140.5, -166.7, -143.2, -160.3, -131.0, -150.7, -162.1, -148.4] | leave-one-year-out worst -139.8 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: pn_D_WQ_33 [std from the day's picks] < -0.8989 (bottom 20%) AND js_ret_5 [1-day angle] >= 13.0 deg (top 30%) AND sc_STAGEDC_20260929_001_rank [3-day angle] >= 2.3 deg (top 30%) - t -8.10 (bar 6.96, FDR 0.00)
- discovery: 654 rows, 482 days, excess -197.2 bp (day-mean -194.7, 95% CI -241.7 to -143.4), net -146.5 bp
- confirmation: 186 rows, excess -191.3 bp (95% CI -301.6 to -13.7), net -154.0 bp
- lockbox (spent, report only): 259 rows, excess -51.8 bp, net -48.8 bp
- years {"2020": -189.1, "2021": -255.2, "2022": -177.2, "2023": -161.2, "2024": -179.3} | jitter [-217.7, -178.7, -153.8, -175.6, -214.2, -190.7, -175.2, -195.1, -210.2] | leave-one-year-out worst -180.5 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: zx_D_WQ_33 [std from the day's picks] < -0.8989 (bottom 20%) AND js_ret_5 [1-day angle] >= 13.0 deg (top 30%) AND sc_STAGEDC_20260929_001_rank [3-day angle] >= 2.3 deg (top 30%) - t -8.10 (bar 6.96, FDR 0.00)
- discovery: 654 rows, 482 days, excess -197.2 bp (day-mean -194.7, 95% CI -241.7 to -143.4), net -146.5 bp
- confirmation: 186 rows, excess -191.3 bp (95% CI -301.6 to -13.7), net -154.0 bp
- lockbox (spent, report only): 259 rows, excess -51.8 bp, net -48.8 bp
- years {"2020": -189.1, "2021": -255.2, "2022": -177.2, "2023": -161.2, "2024": -179.3} | jitter [-217.7, -178.7, -153.8, -175.6, -214.2, -190.7, -175.2, -195.1, -210.2] | leave-one-year-out worst -180.5 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: rl_D_prev_high [percentile among the day's picks] < 0.3333 (bottom 30%) AND zx_D_drawdown_252 [1-day angle] >= 2.1 deg (top 30%) AND sc_STAGEDXE_20260929_001_score [std from the day's picks] < -0.8553 (bottom 20%) - t -8.07 (bar 6.96, FDR 0.00)
- discovery: 728 rows, 585 days, excess -180.2 bp (day-mean -186.2, 95% CI -235.0 to -136.4), net -110.8 bp
- confirmation: 232 rows, excess -90.7 bp (95% CI -190.1 to -20.0), net 15.8 bp
- lockbox (spent, report only): 288 rows, excess -45.9 bp, net 17.9 bp
- years {"2020": -152.1, "2021": -299.1, "2022": -148.6, "2023": -112.1, "2024": -77.9, "2025": -176.9} | jitter [-174.9, -167.1, -170.5, -153.4, -188.3, -189.6, -155.2, -197.6, -158.9] | leave-one-year-out worst -124.1 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: pr_rl_D_prev_high [percentile among the day's picks] < 0.3333 (bottom 30%) AND zx_D_drawdown_252 [1-day angle] >= 2.1 deg (top 30%) AND sc_STAGEDXE_20260929_001_score [std from the day's picks] < -0.8553 (bottom 20%) - t -8.07 (bar 6.96, FDR 0.00)
- discovery: 728 rows, 585 days, excess -180.2 bp (day-mean -186.2, 95% CI -235.0 to -136.4), net -110.8 bp
- confirmation: 232 rows, excess -90.7 bp (95% CI -190.1 to -20.0), net 15.8 bp
- lockbox (spent, report only): 288 rows, excess -45.9 bp, net 17.9 bp
- years {"2020": -152.1, "2021": -299.1, "2022": -148.6, "2023": -112.1, "2024": -77.9, "2025": -176.9} | jitter [-174.9, -167.1, -170.5, -153.4, -188.3, -189.6, -155.2, -197.6, -158.9] | leave-one-year-out worst -124.1 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: zx_rl_D_prev_high [percentile among the day's picks] < 0.3333 (bottom 30%) AND zx_D_drawdown_252 [1-day angle] >= 2.1 deg (top 30%) AND sc_STAGEDXE_20260929_001_score [std from the day's picks] < -0.8553 (bottom 20%) - t -8.07 (bar 6.96, FDR 0.00)
- discovery: 728 rows, 585 days, excess -180.2 bp (day-mean -186.2, 95% CI -235.0 to -136.4), net -110.8 bp
- confirmation: 232 rows, excess -90.7 bp (95% CI -190.1 to -20.0), net 15.8 bp
- lockbox (spent, report only): 288 rows, excess -45.9 bp, net 17.9 bp
- years {"2020": -152.1, "2021": -299.1, "2022": -148.6, "2023": -112.1, "2024": -77.9, "2025": -176.9} | jitter [-174.9, -167.1, -170.5, -153.4, -188.3, -189.6, -155.2, -197.6, -158.9] | leave-one-year-out worst -124.1 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_score [std from the day's picks] < -0.4985 (bottom 30%) AND rl_D_prev_high [percentile among the day's picks] < 0.3333 (bottom 30%) AND zx_D_drawdown_252 [1-day angle] >= 2.1 deg (top 30%) - t -8.07 (bar 6.96, FDR 0.00)
- discovery: 832 rows, 614 days, excess -171.3 bp (day-mean -167.9, 95% CI -209.8 to -119.3), net -126.4 bp
- confirmation: 298 rows, excess -131.0 bp (95% CI -219.3 to -41.9), net -36.1 bp
- lockbox (spent, report only): 330 rows, excess -37.3 bp, net 1.2 bp
- years {"2020": -168.8, "2021": -224.0, "2022": -149.5, "2023": -127.5, "2024": -132.3, "2025": -122.6} | jitter [-159.8, -177.9, -149.7, -151.5, -161.6, -147.8, -148.8, -180.5, -151.3] | leave-one-year-out worst -143.2 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_score [std from the day's picks] < -0.4985 (bottom 30%) AND pr_rl_D_prev_high [percentile among the day's picks] < 0.3333 (bottom 30%) AND zx_D_drawdown_252 [1-day angle] >= 2.1 deg (top 30%) - t -8.07 (bar 6.96, FDR 0.00)
- discovery: 832 rows, 614 days, excess -171.3 bp (day-mean -167.9, 95% CI -209.8 to -119.3), net -126.4 bp
- confirmation: 298 rows, excess -131.0 bp (95% CI -219.3 to -41.9), net -36.1 bp
- lockbox (spent, report only): 330 rows, excess -37.3 bp, net 1.2 bp
- years {"2020": -168.8, "2021": -224.0, "2022": -149.5, "2023": -127.5, "2024": -132.3, "2025": -122.6} | jitter [-159.8, -177.9, -149.7, -151.5, -161.6, -147.8, -148.8, -180.5, -151.3] | leave-one-year-out worst -143.2 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_score [std from the day's picks] < -0.4985 (bottom 30%) AND zx_rl_D_prev_high [percentile among the day's picks] < 0.3333 (bottom 30%) AND zx_D_drawdown_252 [1-day angle] >= 2.1 deg (top 30%) - t -8.07 (bar 6.96, FDR 0.00)
- discovery: 832 rows, 614 days, excess -171.3 bp (day-mean -167.9, 95% CI -209.8 to -119.3), net -126.4 bp
- confirmation: 298 rows, excess -131.0 bp (95% CI -219.3 to -41.9), net -36.1 bp
- lockbox (spent, report only): 330 rows, excess -37.3 bp, net 1.2 bp
- years {"2020": -168.8, "2021": -224.0, "2022": -149.5, "2023": -127.5, "2024": -132.3, "2025": -122.6} | jitter [-159.8, -177.9, -149.7, -151.5, -161.6, -147.8, -148.8, -180.5, -151.3] | leave-one-year-out worst -143.2 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND rl_D_prev_high [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_X_rank_D_drawdown_252 [1-day angle] >= 2.3 deg (top 30%) - t -8.06 (bar 6.96, FDR 0.00)
- discovery: 777 rows, 599 days, excess -167.8 bp (day-mean -169.5, 95% CI -213.7 to -122.5), net -91.8 bp
- confirmation: 242 rows, excess -129.8 bp (95% CI -256.6 to -37.0), net -46.5 bp
- lockbox (spent, report only): 262 rows, excess 4.7 bp, net 77.2 bp
- years {"2020": -181.2, "2021": -252.4, "2022": -146.4, "2023": -80.4, "2024": -125.2, "2025": -159.3} | jitter [-141.7, -145.6, -166.3, -169.7, -158.7, -149.2, -156.5, -157.2, -161.1] | leave-one-year-out worst -134.3 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND rl_D_prev_high [percentile among the day's picks] < 0.3333 (bottom 30%) AND pr_D_drawdown_252 [1-day angle] >= 2.3 deg (top 30%) - t -8.06 (bar 6.96, FDR 0.00)
- discovery: 777 rows, 599 days, excess -167.8 bp (day-mean -169.5, 95% CI -213.7 to -122.5), net -91.8 bp
- confirmation: 242 rows, excess -129.8 bp (95% CI -256.6 to -37.0), net -46.5 bp
- lockbox (spent, report only): 262 rows, excess 4.7 bp, net 77.2 bp
- years {"2020": -181.2, "2021": -252.4, "2022": -146.4, "2023": -80.4, "2024": -125.2, "2025": -159.3} | jitter [-141.7, -145.6, -166.3, -169.7, -158.7, -149.2, -156.5, -157.2, -161.1] | leave-one-year-out worst -134.3 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND rl_D_prev_high [percentile among the day's picks] < 0.3333 (bottom 30%) AND pr_X_rank_D_drawdown_252 [1-day angle] >= 2.3 deg (top 30%) - t -8.06 (bar 6.96, FDR 0.00)
- discovery: 777 rows, 599 days, excess -167.8 bp (day-mean -169.5, 95% CI -213.7 to -122.5), net -91.8 bp
- confirmation: 242 rows, excess -129.8 bp (95% CI -256.6 to -37.0), net -46.5 bp
- lockbox (spent, report only): 262 rows, excess 4.7 bp, net 77.2 bp
- years {"2020": -181.2, "2021": -252.4, "2022": -146.4, "2023": -80.4, "2024": -125.2, "2025": -159.3} | jitter [-141.7, -145.6, -166.3, -169.7, -158.7, -149.2, -156.5, -157.2, -161.1] | leave-one-year-out worst -134.3 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND rl_D_prev_high [percentile among the day's picks] < 0.3333 (bottom 30%) AND pr_X_z_D_drawdown_252 [1-day angle] >= 2.3 deg (top 30%) - t -8.06 (bar 6.96, FDR 0.00)
- discovery: 777 rows, 599 days, excess -167.8 bp (day-mean -169.5, 95% CI -213.7 to -122.5), net -91.8 bp
- confirmation: 242 rows, excess -129.8 bp (95% CI -256.6 to -37.0), net -46.5 bp
- lockbox (spent, report only): 262 rows, excess 4.7 bp, net 77.2 bp
- years {"2020": -181.2, "2021": -252.4, "2022": -146.4, "2023": -80.4, "2024": -125.2, "2025": -159.3} | jitter [-141.7, -145.6, -166.3, -169.7, -158.7, -149.2, -156.5, -157.2, -161.1] | leave-one-year-out worst -134.3 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND rl_D_prev_high [percentile among the day's picks] < 0.3333 (bottom 30%) AND zx_X_rank_D_drawdown_252 [1-day angle] >= 2.3 deg (top 30%) - t -8.06 (bar 6.96, FDR 0.00)
- discovery: 777 rows, 599 days, excess -167.8 bp (day-mean -169.5, 95% CI -213.7 to -122.5), net -91.8 bp
- confirmation: 242 rows, excess -129.8 bp (95% CI -256.6 to -37.0), net -46.5 bp
- lockbox (spent, report only): 262 rows, excess 4.7 bp, net 77.2 bp
- years {"2020": -181.2, "2021": -252.4, "2022": -146.4, "2023": -80.4, "2024": -125.2, "2025": -159.3} | jitter [-141.7, -145.6, -166.3, -169.7, -158.7, -149.2, -157.0, -157.2, -161.1] | leave-one-year-out worst -134.3 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND pr_rl_D_prev_high [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_X_rank_D_drawdown_252 [1-day angle] >= 2.3 deg (top 30%) - t -8.06 (bar 6.96, FDR 0.00)
- discovery: 777 rows, 599 days, excess -167.8 bp (day-mean -169.5, 95% CI -213.7 to -122.5), net -91.8 bp
- confirmation: 242 rows, excess -129.8 bp (95% CI -256.6 to -37.0), net -46.5 bp
- lockbox (spent, report only): 262 rows, excess 4.7 bp, net 77.2 bp
- years {"2020": -181.2, "2021": -252.4, "2022": -146.4, "2023": -80.4, "2024": -125.2, "2025": -159.3} | jitter [-141.7, -145.6, -166.3, -169.7, -158.7, -149.2, -156.5, -157.2, -161.1] | leave-one-year-out worst -134.3 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND pr_rl_D_prev_high [percentile among the day's picks] < 0.3333 (bottom 30%) AND pr_D_drawdown_252 [1-day angle] >= 2.3 deg (top 30%) - t -8.06 (bar 6.96, FDR 0.00)
- discovery: 777 rows, 599 days, excess -167.8 bp (day-mean -169.5, 95% CI -213.7 to -122.5), net -91.8 bp
- confirmation: 242 rows, excess -129.8 bp (95% CI -256.6 to -37.0), net -46.5 bp
- lockbox (spent, report only): 262 rows, excess 4.7 bp, net 77.2 bp
- years {"2020": -181.2, "2021": -252.4, "2022": -146.4, "2023": -80.4, "2024": -125.2, "2025": -159.3} | jitter [-141.7, -145.6, -166.3, -169.7, -158.7, -149.2, -156.5, -157.2, -161.1] | leave-one-year-out worst -134.3 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND pr_rl_D_prev_high [percentile among the day's picks] < 0.3333 (bottom 30%) AND pr_X_rank_D_drawdown_252 [1-day angle] >= 2.3 deg (top 30%) - t -8.06 (bar 6.96, FDR 0.00)
- discovery: 777 rows, 599 days, excess -167.8 bp (day-mean -169.5, 95% CI -213.7 to -122.5), net -91.8 bp
- confirmation: 242 rows, excess -129.8 bp (95% CI -256.6 to -37.0), net -46.5 bp
- lockbox (spent, report only): 262 rows, excess 4.7 bp, net 77.2 bp
- years {"2020": -181.2, "2021": -252.4, "2022": -146.4, "2023": -80.4, "2024": -125.2, "2025": -159.3} | jitter [-141.7, -145.6, -166.3, -169.7, -158.7, -149.2, -156.5, -157.2, -161.1] | leave-one-year-out worst -134.3 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND pr_rl_D_prev_high [percentile among the day's picks] < 0.3333 (bottom 30%) AND pr_X_z_D_drawdown_252 [1-day angle] >= 2.3 deg (top 30%) - t -8.06 (bar 6.96, FDR 0.00)
- discovery: 777 rows, 599 days, excess -167.8 bp (day-mean -169.5, 95% CI -213.7 to -122.5), net -91.8 bp
- confirmation: 242 rows, excess -129.8 bp (95% CI -256.6 to -37.0), net -46.5 bp
- lockbox (spent, report only): 262 rows, excess 4.7 bp, net 77.2 bp
- years {"2020": -181.2, "2021": -252.4, "2022": -146.4, "2023": -80.4, "2024": -125.2, "2025": -159.3} | jitter [-141.7, -145.6, -166.3, -169.7, -158.7, -149.2, -156.5, -157.2, -161.1] | leave-one-year-out worst -134.3 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND pr_rl_D_prev_high [percentile among the day's picks] < 0.3333 (bottom 30%) AND zx_X_rank_D_drawdown_252 [1-day angle] >= 2.3 deg (top 30%) - t -8.06 (bar 6.96, FDR 0.00)
- discovery: 777 rows, 599 days, excess -167.8 bp (day-mean -169.5, 95% CI -213.7 to -122.5), net -91.8 bp
- confirmation: 242 rows, excess -129.8 bp (95% CI -256.6 to -37.0), net -46.5 bp
- lockbox (spent, report only): 262 rows, excess 4.7 bp, net 77.2 bp
- years {"2020": -181.2, "2021": -252.4, "2022": -146.4, "2023": -80.4, "2024": -125.2, "2025": -159.3} | jitter [-141.7, -145.6, -166.3, -169.7, -158.7, -149.2, -157.0, -157.2, -161.1] | leave-one-year-out worst -134.3 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND zx_rl_D_prev_high [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_X_rank_D_drawdown_252 [1-day angle] >= 2.3 deg (top 30%) - t -8.06 (bar 6.96, FDR 0.00)
- discovery: 777 rows, 599 days, excess -167.8 bp (day-mean -169.5, 95% CI -213.7 to -122.5), net -91.8 bp
- confirmation: 242 rows, excess -129.8 bp (95% CI -256.6 to -37.0), net -46.5 bp
- lockbox (spent, report only): 262 rows, excess 4.7 bp, net 77.2 bp
- years {"2020": -181.2, "2021": -252.4, "2022": -146.4, "2023": -80.4, "2024": -125.2, "2025": -159.3} | jitter [-141.7, -145.6, -166.3, -169.7, -158.7, -149.2, -156.5, -157.2, -161.1] | leave-one-year-out worst -134.3 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND zx_rl_D_prev_high [percentile among the day's picks] < 0.3333 (bottom 30%) AND pr_D_drawdown_252 [1-day angle] >= 2.3 deg (top 30%) - t -8.06 (bar 6.96, FDR 0.00)
- discovery: 777 rows, 599 days, excess -167.8 bp (day-mean -169.5, 95% CI -213.7 to -122.5), net -91.8 bp
- confirmation: 242 rows, excess -129.8 bp (95% CI -256.6 to -37.0), net -46.5 bp
- lockbox (spent, report only): 262 rows, excess 4.7 bp, net 77.2 bp
- years {"2020": -181.2, "2021": -252.4, "2022": -146.4, "2023": -80.4, "2024": -125.2, "2025": -159.3} | jitter [-141.7, -145.6, -166.3, -169.7, -158.7, -149.2, -156.5, -157.2, -161.1] | leave-one-year-out worst -134.3 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND zx_rl_D_prev_high [percentile among the day's picks] < 0.3333 (bottom 30%) AND pr_X_rank_D_drawdown_252 [1-day angle] >= 2.3 deg (top 30%) - t -8.06 (bar 6.96, FDR 0.00)
- discovery: 777 rows, 599 days, excess -167.8 bp (day-mean -169.5, 95% CI -213.7 to -122.5), net -91.8 bp
- confirmation: 242 rows, excess -129.8 bp (95% CI -256.6 to -37.0), net -46.5 bp
- lockbox (spent, report only): 262 rows, excess 4.7 bp, net 77.2 bp
- years {"2020": -181.2, "2021": -252.4, "2022": -146.4, "2023": -80.4, "2024": -125.2, "2025": -159.3} | jitter [-141.7, -145.6, -166.3, -169.7, -158.7, -149.2, -156.5, -157.2, -161.1] | leave-one-year-out worst -134.3 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND zx_rl_D_prev_high [percentile among the day's picks] < 0.3333 (bottom 30%) AND pr_X_z_D_drawdown_252 [1-day angle] >= 2.3 deg (top 30%) - t -8.06 (bar 6.96, FDR 0.00)
- discovery: 777 rows, 599 days, excess -167.8 bp (day-mean -169.5, 95% CI -213.7 to -122.5), net -91.8 bp
- confirmation: 242 rows, excess -129.8 bp (95% CI -256.6 to -37.0), net -46.5 bp
- lockbox (spent, report only): 262 rows, excess 4.7 bp, net 77.2 bp
- years {"2020": -181.2, "2021": -252.4, "2022": -146.4, "2023": -80.4, "2024": -125.2, "2025": -159.3} | jitter [-141.7, -145.6, -166.3, -169.7, -158.7, -149.2, -156.5, -157.2, -161.1] | leave-one-year-out worst -134.3 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND zx_rl_D_prev_high [percentile among the day's picks] < 0.3333 (bottom 30%) AND zx_X_rank_D_drawdown_252 [1-day angle] >= 2.3 deg (top 30%) - t -8.06 (bar 6.96, FDR 0.00)
- discovery: 777 rows, 599 days, excess -167.8 bp (day-mean -169.5, 95% CI -213.7 to -122.5), net -91.8 bp
- confirmation: 242 rows, excess -129.8 bp (95% CI -256.6 to -37.0), net -46.5 bp
- lockbox (spent, report only): 262 rows, excess 4.7 bp, net 77.2 bp
- years {"2020": -181.2, "2021": -252.4, "2022": -146.4, "2023": -80.4, "2024": -125.2, "2025": -159.3} | jitter [-141.7, -145.6, -166.3, -169.7, -158.7, -149.2, -157.0, -157.2, -161.1] | leave-one-year-out worst -134.3 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: rl_D_prev_high [percentile among the day's picks] < 0.3333 (bottom 30%) AND zx_D_drawdown_252 [1-day angle] >= 2.1 deg (top 30%) AND sc_STAGEDC_20260929_001_rank [std from the day's picks] >= 0.2527 (top 30%) - t -8.05 (bar 6.96, FDR 0.00)
- discovery: 826 rows, 613 days, excess -166.6 bp (day-mean -162.9, 95% CI -206.1 to -114.7), net -116.8 bp
- confirmation: 262 rows, excess -145.3 bp (95% CI -266.4 to -45.5), net -53.8 bp
- lockbox (spent, report only): 313 rows, excess -34.0 bp, net -4.0 bp
- years {"2020": -167.1, "2021": -210.7, "2022": -155.9, "2023": -114.1, "2024": -145.7, "2025": -142.0} | jitter [-143.7, -160.1, -140.6, -145.3, -175.7, -147.4, -153.5, -179.2, -149.9] | leave-one-year-out worst -147.8 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: pr_rl_D_prev_high [percentile among the day's picks] < 0.3333 (bottom 30%) AND zx_D_drawdown_252 [1-day angle] >= 2.1 deg (top 30%) AND sc_STAGEDC_20260929_001_rank [std from the day's picks] >= 0.2527 (top 30%) - t -8.05 (bar 6.96, FDR 0.00)
- discovery: 826 rows, 613 days, excess -166.6 bp (day-mean -162.9, 95% CI -206.1 to -114.7), net -116.8 bp
- confirmation: 262 rows, excess -145.3 bp (95% CI -266.4 to -45.5), net -53.8 bp
- lockbox (spent, report only): 313 rows, excess -34.0 bp, net -4.0 bp
- years {"2020": -167.1, "2021": -210.7, "2022": -155.9, "2023": -114.1, "2024": -145.7, "2025": -142.0} | jitter [-143.7, -160.1, -140.6, -145.3, -175.7, -147.4, -153.5, -179.2, -149.9] | leave-one-year-out worst -147.8 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: zx_rl_D_prev_high [percentile among the day's picks] < 0.3333 (bottom 30%) AND zx_D_drawdown_252 [1-day angle] >= 2.1 deg (top 30%) AND sc_STAGEDC_20260929_001_rank [std from the day's picks] >= 0.2527 (top 30%) - t -8.05 (bar 6.96, FDR 0.00)
- discovery: 826 rows, 613 days, excess -166.6 bp (day-mean -162.9, 95% CI -206.1 to -114.7), net -116.8 bp
- confirmation: 262 rows, excess -145.3 bp (95% CI -266.4 to -45.5), net -53.8 bp
- lockbox (spent, report only): 313 rows, excess -34.0 bp, net -4.0 bp
- years {"2020": -167.1, "2021": -210.7, "2022": -155.9, "2023": -114.1, "2024": -145.7, "2025": -142.0} | jitter [-143.7, -160.1, -140.6, -145.3, -175.7, -147.4, -153.5, -179.2, -149.9] | leave-one-year-out worst -147.8 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND pn_X_rank_D_rsi14 [1-day angle] >= 5.6 deg (top 30%) AND rl_D_prev_low [std from the day's picks] < -0.4139 (bottom 30%) - t -8.05 (bar 6.96, FDR 0.00)
- discovery: 888 rows, 631 days, excess -160.5 bp (day-mean -163.3, 95% CI -208.1 to -119.0), net -102.3 bp
- confirmation: 267 rows, excess -186.4 bp (95% CI -297.4 to -73.5), net -78.0 bp
- lockbox (spent, report only): 336 rows, excess -31.5 bp, net 2.0 bp
- years {"2020": -147.1, "2021": -256.0, "2022": -161.2, "2023": -80.0, "2024": -178.0, "2025": -250.1} | jitter [-138.1, -138.4, -172.7, -143.5, -166.7, -129.6, -133.6, -156.9, -147.0] | leave-one-year-out worst -146.6 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND pn_X_rank_D_rsi14 [1-day angle] >= 5.6 deg (top 30%) AND zx_rl_D_prev_low [std from the day's picks] < -0.4139 (bottom 30%) - t -8.05 (bar 6.96, FDR 0.00)
- discovery: 888 rows, 631 days, excess -160.5 bp (day-mean -163.3, 95% CI -208.1 to -119.0), net -102.3 bp
- confirmation: 267 rows, excess -186.4 bp (95% CI -297.4 to -73.5), net -78.0 bp
- lockbox (spent, report only): 336 rows, excess -31.5 bp, net 2.0 bp
- years {"2020": -147.1, "2021": -256.0, "2022": -161.2, "2023": -80.0, "2024": -178.0, "2025": -250.1} | jitter [-138.1, -138.4, -172.7, -143.5, -166.7, -129.6, -133.6, -156.9, -147.0] | leave-one-year-out worst -146.6 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND pr_D_rsi14 [1-day angle] >= 5.6 deg (top 30%) AND rl_D_prev_low [std from the day's picks] < -0.4139 (bottom 30%) - t -8.05 (bar 6.96, FDR 0.00)
- discovery: 888 rows, 631 days, excess -160.5 bp (day-mean -163.3, 95% CI -208.1 to -119.0), net -102.3 bp
- confirmation: 267 rows, excess -186.4 bp (95% CI -297.4 to -73.5), net -78.0 bp
- lockbox (spent, report only): 336 rows, excess -31.5 bp, net 2.0 bp
- years {"2020": -147.1, "2021": -256.0, "2022": -161.2, "2023": -80.0, "2024": -178.0, "2025": -250.1} | jitter [-138.1, -138.4, -172.7, -143.5, -166.7, -129.6, -133.6, -156.9, -147.0] | leave-one-year-out worst -146.6 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND pr_D_rsi14 [1-day angle] >= 5.6 deg (top 30%) AND zx_rl_D_prev_low [std from the day's picks] < -0.4139 (bottom 30%) - t -8.05 (bar 6.96, FDR 0.00)
- discovery: 888 rows, 631 days, excess -160.5 bp (day-mean -163.3, 95% CI -208.1 to -119.0), net -102.3 bp
- confirmation: 267 rows, excess -186.4 bp (95% CI -297.4 to -73.5), net -78.0 bp
- lockbox (spent, report only): 336 rows, excess -31.5 bp, net 2.0 bp
- years {"2020": -147.1, "2021": -256.0, "2022": -161.2, "2023": -80.0, "2024": -178.0, "2025": -250.1} | jitter [-138.1, -138.4, -172.7, -143.5, -166.7, -129.6, -133.6, -156.9, -147.0] | leave-one-year-out worst -146.6 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND pr_X_rank_D_rsi14 [1-day angle] >= 5.6 deg (top 30%) AND rl_D_prev_low [std from the day's picks] < -0.4139 (bottom 30%) - t -8.05 (bar 6.96, FDR 0.00)
- discovery: 888 rows, 631 days, excess -160.5 bp (day-mean -163.3, 95% CI -208.1 to -119.0), net -102.3 bp
- confirmation: 267 rows, excess -186.4 bp (95% CI -297.4 to -73.5), net -78.0 bp
- lockbox (spent, report only): 336 rows, excess -31.5 bp, net 2.0 bp
- years {"2020": -147.1, "2021": -256.0, "2022": -161.2, "2023": -80.0, "2024": -178.0, "2025": -250.1} | jitter [-138.1, -138.4, -172.7, -143.5, -166.7, -129.6, -133.6, -156.9, -147.0] | leave-one-year-out worst -146.6 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND pr_X_rank_D_rsi14 [1-day angle] >= 5.6 deg (top 30%) AND zx_rl_D_prev_low [std from the day's picks] < -0.4139 (bottom 30%) - t -8.05 (bar 6.96, FDR 0.00)
- discovery: 888 rows, 631 days, excess -160.5 bp (day-mean -163.3, 95% CI -208.1 to -119.0), net -102.3 bp
- confirmation: 267 rows, excess -186.4 bp (95% CI -297.4 to -73.5), net -78.0 bp
- lockbox (spent, report only): 336 rows, excess -31.5 bp, net 2.0 bp
- years {"2020": -147.1, "2021": -256.0, "2022": -161.2, "2023": -80.0, "2024": -178.0, "2025": -250.1} | jitter [-138.1, -138.4, -172.7, -143.5, -166.7, -129.6, -133.6, -156.9, -147.0] | leave-one-year-out worst -146.6 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND pr_X_z_D_rsi14 [1-day angle] >= 5.6 deg (top 30%) AND rl_D_prev_low [std from the day's picks] < -0.4139 (bottom 30%) - t -8.05 (bar 6.96, FDR 0.00)
- discovery: 888 rows, 631 days, excess -160.5 bp (day-mean -163.3, 95% CI -208.1 to -119.0), net -102.3 bp
- confirmation: 267 rows, excess -186.4 bp (95% CI -297.4 to -73.5), net -78.0 bp
- lockbox (spent, report only): 336 rows, excess -31.5 bp, net 2.0 bp
- years {"2020": -147.1, "2021": -256.0, "2022": -161.2, "2023": -80.0, "2024": -178.0, "2025": -250.1} | jitter [-138.1, -138.4, -172.7, -143.5, -166.7, -129.6, -133.6, -156.9, -147.0] | leave-one-year-out worst -146.6 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND pr_X_z_D_rsi14 [1-day angle] >= 5.6 deg (top 30%) AND zx_rl_D_prev_low [std from the day's picks] < -0.4139 (bottom 30%) - t -8.05 (bar 6.96, FDR 0.00)
- discovery: 888 rows, 631 days, excess -160.5 bp (day-mean -163.3, 95% CI -208.1 to -119.0), net -102.3 bp
- confirmation: 267 rows, excess -186.4 bp (95% CI -297.4 to -73.5), net -78.0 bp
- lockbox (spent, report only): 336 rows, excess -31.5 bp, net 2.0 bp
- years {"2020": -147.1, "2021": -256.0, "2022": -161.2, "2023": -80.0, "2024": -178.0, "2025": -250.1} | jitter [-138.1, -138.4, -172.7, -143.5, -166.7, -129.6, -133.6, -156.9, -147.0] | leave-one-year-out worst -146.6 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND zx_X_rank_D_rsi14 [1-day angle] >= 5.6 deg (top 30%) AND rl_D_prev_low [std from the day's picks] < -0.4139 (bottom 30%) - t -8.05 (bar 6.96, FDR 0.00)
- discovery: 888 rows, 631 days, excess -160.5 bp (day-mean -163.3, 95% CI -208.1 to -119.0), net -102.3 bp
- confirmation: 267 rows, excess -186.4 bp (95% CI -297.4 to -73.5), net -78.0 bp
- lockbox (spent, report only): 336 rows, excess -31.5 bp, net 2.0 bp
- years {"2020": -147.1, "2021": -256.0, "2022": -161.2, "2023": -80.0, "2024": -178.0, "2025": -250.1} | jitter [-138.1, -138.4, -172.7, -143.5, -166.7, -129.6, -133.6, -156.9, -147.0] | leave-one-year-out worst -146.6 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND zx_X_rank_D_rsi14 [1-day angle] >= 5.6 deg (top 30%) AND zx_rl_D_prev_low [std from the day's picks] < -0.4139 (bottom 30%) - t -8.05 (bar 6.96, FDR 0.00)
- discovery: 888 rows, 631 days, excess -160.5 bp (day-mean -163.3, 95% CI -208.1 to -119.0), net -102.3 bp
- confirmation: 267 rows, excess -186.4 bp (95% CI -297.4 to -73.5), net -78.0 bp
- lockbox (spent, report only): 336 rows, excess -31.5 bp, net 2.0 bp
- years {"2020": -147.1, "2021": -256.0, "2022": -161.2, "2023": -80.0, "2024": -178.0, "2025": -250.1} | jitter [-138.1, -138.4, -172.7, -143.5, -166.7, -129.6, -133.6, -156.9, -147.0] | leave-one-year-out worst -146.6 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND rl_D_prev_high [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_X_z_D_drawdown_252 [1-day angle] >= 2.1 deg (top 30%) - t -8.05 (bar 6.96, FDR 0.00)
- discovery: 841 rows, 631 days, excess -170.9 bp (day-mean -169.1, 95% CI -213.9 to -125.4), net -103.0 bp
- confirmation: 292 rows, excess -118.7 bp (95% CI -220.2 to -17.7), net -19.4 bp
- lockbox (spent, report only): 331 rows, excess -35.1 bp, net 14.3 bp
- years {"2020": -217.0, "2021": -204.4, "2022": -146.2, "2023": -105.9, "2024": -116.3, "2025": -134.9} | jitter [-149.7, -149.8, -168.5, -149.4, -164.6, -148.9, -151.0, -183.1, -145.6] | leave-one-year-out worst -144.4 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND pr_rl_D_prev_high [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_X_z_D_drawdown_252 [1-day angle] >= 2.1 deg (top 30%) - t -8.05 (bar 6.96, FDR 0.00)
- discovery: 841 rows, 631 days, excess -170.9 bp (day-mean -169.1, 95% CI -213.9 to -125.4), net -103.0 bp
- confirmation: 292 rows, excess -118.7 bp (95% CI -220.2 to -17.7), net -19.4 bp
- lockbox (spent, report only): 331 rows, excess -35.1 bp, net 14.3 bp
- years {"2020": -217.0, "2021": -204.4, "2022": -146.2, "2023": -105.9, "2024": -116.3, "2025": -134.9} | jitter [-149.7, -149.8, -168.5, -149.4, -164.6, -148.9, -151.0, -183.1, -145.6] | leave-one-year-out worst -144.4 bp

**D | D1 close -> next open -> close 5 sessions later | selection | AVOID depth 3**: sc_STAGEDC_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND zx_rl_D_prev_high [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_X_z_D_drawdown_252 [1-day angle] >= 2.1 deg (top 30%) - t -8.05 (bar 6.96, FDR 0.00)
- discovery: 841 rows, 631 days, excess -170.9 bp (day-mean -169.1, 95% CI -213.9 to -125.4), net -103.0 bp
- confirmation: 292 rows, excess -118.7 bp (95% CI -220.2 to -17.7), net -19.4 bp
- lockbox (spent, report only): 331 rows, excess -35.1 bp, net 14.3 bp
- years {"2020": -217.0, "2021": -204.4, "2022": -146.2, "2023": -105.9, "2024": -116.3, "2025": -134.9} | jitter [-149.7, -149.8, -168.5, -149.4, -164.6, -148.9, -151.0, -183.1, -145.6] | leave-one-year-out worst -144.4 bp

## WATCH (6527)

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_rank [percentile among the day's picks] < 0.3333 (bottom 30%) AND js_ret_5 [std from the day's picks] < -0.4992 (bottom 30%) AND pn_D_hl_run [1-day angle] >= 0.0 deg and < 32.6 deg - t 7.47 (bar 6.96, FDR 0.00)
- discovery: 801 rows, 553 days, excess 100.3 bp (day-mean 97.0, 95% CI 72.8 to 119.6), net 90.4 bp
- confirmation: 260 rows, excess 24.6 bp (95% CI -21.8 to 55.0), net 14.3 bp
- lockbox (spent, report only): 244 rows, excess 15.7 bp, net 18.8 bp
- years {"2020": 110.6, "2021": 109.3, "2022": 98.6, "2023": 79.5, "2024": 26.8, "2025": 11.2} | jitter [92.3, 99.4, 88.2, 95.0, 111.0, 87.4, 89.8, 76.2] | leave-one-year-out worst 74.3 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_score [percentile among the day's picks] >= 0.7778 (top 30%) AND js_ret_5 [std from the day's picks] < -0.4992 (bottom 30%) AND pn_D_hl_run [1-day angle] >= 0.0 deg and < 32.6 deg - t 7.44 (bar 6.96, FDR 0.00)
- discovery: 811 rows, 561 days, excess 98.8 bp (day-mean 94.8, 95% CI 71.8 to 118.4), net 88.3 bp
- confirmation: 267 rows, excess 30.4 bp (95% CI -13.3 to 59.5), net 19.1 bp
- lockbox (spent, report only): 270 rows, excess 14.4 bp, net 16.6 bp
- years {"2020": 108.2, "2021": 106.7, "2022": 97.9, "2023": 79.3, "2024": 33.5, "2025": 11.2} | jitter [87.7, 97.8, 92.8, 93.7, 109.2, 85.9, 88.8, 74.6] | leave-one-year-out worst 75.1 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_rank [percentile among the day's picks] < 0.3333 (bottom 30%) AND js_ret_5 [std from the day's picks] < -0.4992 (bottom 30%) AND rl_D_ema100 [1-day angle] >= 6.1 deg (top 20%) - t 7.40 (bar 6.96, FDR 0.00)
- discovery: 546 rows, 383 days, excess 143.1 bp (day-mean 142.5, 95% CI 106.5 to 180.3), net 136.3 bp
- confirmation: 193 rows, excess 8.2 bp (95% CI -33.8 to 49.2), net -0.7 bp
- lockbox (spent, report only): 177 rows, excess 11.8 bp, net 9.0 bp
- years {"2020": 172.3, "2021": 155.2, "2022": 125.7, "2023": 116.8, "2024": 19.2, "2025": -41.4} | jitter [130.8, 148.9, 123.2, 145.0, 150.9, 127.1, 118.2, 126.4, 164.7] | leave-one-year-out worst 95.3 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_rank [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_D_hl_run [1-day angle] >= 0.0 deg and < 32.6 deg AND js_ret_5 [percentile among the day's picks] < 0.3333 (bottom 30%) - t 7.37 (bar 6.96, FDR 0.00)
- discovery: 792 rows, 568 days, excess 101.3 bp (day-mean 98.8, 95% CI 76.4 to 121.9), net 91.8 bp
- confirmation: 256 rows, excess 30.6 bp (95% CI -16.6 to 64.8), net 24.1 bp
- lockbox (spent, report only): 232 rows, excess 22.9 bp, net 26.7 bp
- years {"2020": 101.5, "2021": 111.1, "2022": 108.0, "2023": 76.4, "2024": 33.1, "2025": 16.9} | jitter [97.6, 99.2, 89.8, 94.1, 77.9, 89.8, 119.7, 93.0] | leave-one-year-out worst 76.7 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_rank [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_D_dist_from_52wh [3-day angle] < -1.5 deg (bottom 30%) AND pn_D_hl_run [3-day angle] >= 0.0 deg and < 12.0 deg - t 7.37 (bar 6.96, FDR 0.00)
- discovery: 682 rows, 441 days, excess 105.4 bp (day-mean 112.5, 95% CI 85.8 to 140.1), net 105.9 bp
- confirmation: 263 rows, excess 2.8 bp (95% CI -36.7 to 43.6), net -1.8 bp
- lockbox (spent, report only): 280 rows, excess 11.2 bp, net 17.4 bp
- years {"2020": 78.3, "2021": 143.9, "2022": 95.3, "2023": 107.3, "2024": 11.1, "2025": -30.3} | jitter [84.3, 111.3, 91.1, 93.3, 108.7, 97.3, 98.9, 93.5] | leave-one-year-out worst 60.9 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_score [percentile among the day's picks] >= 0.7778 (top 30%) AND pn_D_dist_from_52wh [3-day angle] < -1.5 deg (bottom 30%) AND pn_D_hl_run [3-day angle] >= 0.0 deg and < 12.0 deg - t 7.35 (bar 6.96, FDR 0.00)
- discovery: 688 rows, 445 days, excess 104.3 bp (day-mean 111.0, 95% CI 84.6 to 138.7), net 103.8 bp
- confirmation: 265 rows, excess 3.9 bp (95% CI -36.8 to 40.4), net -1.0 bp
- lockbox (spent, report only): 310 rows, excess 8.1 bp, net 13.1 bp
- years {"2020": 76.5, "2021": 140.9, "2022": 96.5, "2023": 106.1, "2024": 12.4, "2025": -30.3} | jitter [90.8, 110.4, 83.7, 91.7, 107.3, 95.7, 98.1, 92.6] | leave-one-year-out worst 61.2 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_score [percentile among the day's picks] >= 0.7778 (top 30%) AND pn_D_hl_run [1-day angle] >= 0.0 deg and < 32.6 deg AND js_ret_5 [percentile among the day's picks] < 0.3333 (bottom 30%) - t 7.33 (bar 6.96, FDR 0.00)
- discovery: 800 rows, 575 days, excess 99.8 bp (day-mean 96.5, 95% CI 73.6 to 118.9), net 89.9 bp
- confirmation: 260 rows, excess 34.9 bp (95% CI -8.7 to 68.4), net 28.5 bp
- lockbox (spent, report only): 252 rows, excess 19.6 bp, net 23.7 bp
- years {"2020": 99.4, "2021": 108.8, "2022": 107.0, "2023": 76.2, "2024": 38.1, "2025": 16.9} | jitter [89.2, 97.6, 97.4, 93.0, 76.4, 87.3, 118.2, 91.4] | leave-one-year-out worst 76.8 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_score [percentile among the day's picks] >= 0.7778 (top 30%) AND js_ret_5 [std from the day's picks] < -0.4992 (bottom 30%) AND rl_D_ema100 [1-day angle] >= 6.1 deg (top 20%) - t 7.32 (bar 6.96, FDR 0.00)
- discovery: 551 rows, 387 days, excess 140.7 bp (day-mean 138.7, 95% CI 101.3 to 178.7), net 133.0 bp
- confirmation: 196 rows, excess 10.8 bp (95% CI -31.2 to 52.3), net 0.9 bp
- lockbox (spent, report only): 192 rows, excess 13.8 bp, net 14.7 bp
- years {"2020": 172.3, "2021": 151.6, "2022": 122.1, "2023": 116.8, "2024": 22.2, "2025": -41.4} | jitter [123.1, 148.0, 128.8, 142.4, 149.3, 125.1, 115.5, 126.0, 159.7] | leave-one-year-out worst 94.1 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_rank [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_D_hl_run [3-day angle] >= 0.0 deg and < 12.0 deg AND rl_D_prev_high [percentile among the day's picks] >= 0.7778 (top 30%) - t 7.31 (bar 6.96, FDR 0.00)
- discovery: 625 rows, 502 days, excess 117.6 bp (day-mean 110.7, 95% CI 76.6 to 143.0), net 110.7 bp
- confirmation: 200 rows, excess 2.7 bp (95% CI -50.5 to 30.2), net -20.6 bp
- lockbox (spent, report only): 207 rows, excess 23.0 bp, net 11.6 bp
- years {"2020": 106.2, "2021": 149.7, "2022": 119.6, "2023": 88.5, "2024": 9.9, "2025": -30.1} | jitter [104.6, 121.4, 99.9, 100.4, 105.1, 107.9, 119.2, 114.1] | leave-one-year-out worst 75.3 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_rank [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_D_hl_run [3-day angle] >= 0.0 deg and < 12.0 deg AND pr_rl_D_prev_high [percentile among the day's picks] >= 0.7778 (top 30%) - t 7.31 (bar 6.96, FDR 0.00)
- discovery: 625 rows, 502 days, excess 117.6 bp (day-mean 110.7, 95% CI 76.6 to 143.0), net 110.7 bp
- confirmation: 200 rows, excess 2.7 bp (95% CI -50.5 to 30.2), net -20.6 bp
- lockbox (spent, report only): 207 rows, excess 23.0 bp, net 11.6 bp
- years {"2020": 106.2, "2021": 149.7, "2022": 119.6, "2023": 88.5, "2024": 9.9, "2025": -30.1} | jitter [104.6, 121.4, 99.9, 100.4, 105.1, 107.9, 119.2, 114.1] | leave-one-year-out worst 75.3 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_rank [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_D_hl_run [3-day angle] >= 0.0 deg and < 12.0 deg AND zx_rl_D_prev_high [percentile among the day's picks] >= 0.7778 (top 30%) - t 7.31 (bar 6.96, FDR 0.00)
- discovery: 625 rows, 502 days, excess 117.6 bp (day-mean 110.7, 95% CI 76.6 to 143.0), net 110.7 bp
- confirmation: 200 rows, excess 2.7 bp (95% CI -50.5 to 30.2), net -20.6 bp
- lockbox (spent, report only): 207 rows, excess 23.0 bp, net 11.6 bp
- years {"2020": 106.2, "2021": 149.7, "2022": 119.6, "2023": 88.5, "2024": 9.9, "2025": -30.1} | jitter [104.6, 121.4, 99.9, 100.4, 105.1, 107.9, 119.2, 114.1] | leave-one-year-out worst 75.3 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_rank [percentile among the day's picks] < 0.3333 (bottom 30%) AND rl_D_sma50 [3-day angle] >= 5.8 deg (top 20%) AND js_ret_5 [std from the day's picks] < -0.4992 (bottom 30%) - t 7.29 (bar 6.96, FDR 0.00)
- discovery: 619 rows, 417 days, excess 128.1 bp (day-mean 133.6, 95% CI 99.9 to 168.6), net 127.6 bp
- confirmation: 204 rows, excess 25.8 bp (95% CI -31.2 to 66.3), net 8.7 bp
- lockbox (spent, report only): 217 rows, excess 11.2 bp, net 15.1 bp
- years {"2020": 156.3, "2021": 143.2, "2022": 107.3, "2023": 112.1, "2024": 31.6, "2025": -2.0} | jitter [120.4, 133.1, 106.4, 104.6, 134.9, 117.0, 128.5, 136.4, 114.4] | leave-one-year-out worst 90.6 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_score [percentile among the day's picks] >= 0.7778 (top 30%) AND rl_D_sma50 [3-day angle] >= 5.8 deg (top 20%) AND js_ret_5 [std from the day's picks] < -0.4992 (bottom 30%) - t 7.26 (bar 6.96, FDR 0.00)
- discovery: 622 rows, 419 days, excess 127.0 bp (day-mean 131.7, 95% CI 97.6 to 167.6), net 126.1 bp
- confirmation: 210 rows, excess 33.1 bp (95% CI -17.4 to 71.7), net 14.8 bp
- lockbox (spent, report only): 240 rows, excess 14.8 bp, net 18.1 bp
- years {"2020": 156.3, "2021": 140.3, "2022": 106.9, "2023": 112.1, "2024": 40.1, "2025": -2.0} | jitter [106.8, 132.0, 121.2, 103.0, 134.7, 114.5, 128.3, 135.0, 113.5] | leave-one-year-out worst 92.3 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_rank [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_D_hl_run [3-day angle] >= 0.0 deg and < 12.0 deg AND js_ret_5 [percentile among the day's picks] < 0.3333 (bottom 30%) - t 7.23 (bar 6.96, FDR 0.00)
- discovery: 784 rows, 576 days, excess 99.7 bp (day-mean 97.0, 95% CI 69.7 to 122.5), net 92.6 bp
- confirmation: 261 rows, excess 7.9 bp (95% CI -28.9 to 34.4), net -0.8 bp
- lockbox (spent, report only): 229 rows, excess 30.4 bp, net 24.2 bp
- years {"2020": 87.6, "2021": 126.0, "2022": 104.3, "2023": 75.5, "2024": 11.7, "2025": -12.9} | jitter [87.2, 103.9, 86.8, 95.8, 81.8, 82.5, 109.6, 90.2] | leave-one-year-out worst 65.3 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_rank [percentile among the day's picks] < 0.3333 (bottom 30%) AND js_ret_5 [std from the day's picks] < -0.4992 (bottom 30%) AND pn_D_downside_dev_60 [1-day angle] >= 1.9 deg - t 7.21 (bar 6.96, FDR 0.00)
- discovery: 509 rows, 378 days, excess 138.8 bp (day-mean 139.6, 95% CI 104.8 to 175.9), net 129.2 bp
- confirmation: 173 rows, excess 6.3 bp (95% CI -35.9 to 55.4), net -6.0 bp
- lockbox (spent, report only): 169 rows, excess 14.2 bp, net 0.5 bp
- years {"2020": 133.9, "2021": 145.5, "2022": 152.9, "2023": 103.5, "2024": 19.9, "2025": -58.5} | jitter [123.5, 133.7, 123.0, 142.7, 146.7, 122.5, 114.6, 127.4, 152.1] | leave-one-year-out worst 89.5 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_score [percentile among the day's picks] >= 0.7778 (top 30%) AND pn_D_hl_run [3-day angle] >= 0.0 deg and < 12.0 deg AND pr_rl_D_sma5 >= 0.9576 (top 20%) - t 7.20 (bar 6.96, FDR 0.00)
- discovery: 632 rows, 421 days, excess 119.0 bp (day-mean 116.3, 95% CI 81.9 to 149.5), net 117.8 bp
- confirmation: 279 rows, excess 0.2 bp (95% CI -44.7 to 18.9), net -7.9 bp
- lockbox (spent, report only): 338 rows, excess 21.2 bp, net 20.3 bp
- years {"2020": 134.0, "2021": 126.8, "2022": 109.1, "2023": 110.0, "2024": 8.5, "2025": -33.9} | jitter [98.2, 122.0, 111.9, 112.1, 107.5, 98.5, 150.8, 64.4] | leave-one-year-out worst 71.6 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: js_ret_5 [percentile among the day's picks] < 0.3333 (bottom 30%) AND zx_X_z_D_dist_from_52wh [3-day angle] < -2.2 deg (bottom 30%) AND sc_STAGEDXC_20260929_001_rank [percentile among the day's picks] < 0.3333 (bottom 30%) - t 7.19 (bar 6.96, FDR 0.00)
- discovery: 713 rows, 517 days, excess 104.2 bp (day-mean 106.3, 95% CI 80.4 to 131.6), net 95.0 bp
- confirmation: 268 rows, excess 29.3 bp (95% CI -9.8 to 77.9), net 11.6 bp
- lockbox (spent, report only): 191 rows, excess 7.6 bp, net -7.2 bp
- years {"2020": 121.1, "2021": 114.2, "2022": 95.6, "2023": 82.2, "2024": 39.1, "2025": -20.4} | jitter [97.0, 117.6, 95.8, 86.2, 122.7, 93.3, 88.0, 105.2, 91.7] | leave-one-year-out worst 72.7 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_rank [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_D_dist_from_52wh [3-day angle] < -1.5 deg (bottom 30%) AND js_ret_5 [percentile among the day's picks] < 0.3333 (bottom 30%) - t 7.18 (bar 6.96, FDR 0.00)
- discovery: 722 rows, 508 days, excess 107.1 bp (day-mean 112.7, 95% CI 86.2 to 140.1), net 102.8 bp
- confirmation: 228 rows, excess 18.7 bp (95% CI -29.8 to 49.5), net 14.3 bp
- lockbox (spent, report only): 235 rows, excess 14.3 bp, net 16.3 bp
- years {"2020": 83.2, "2021": 150.7, "2022": 94.3, "2023": 94.4, "2024": 30.0, "2025": -35.9} | jitter [96.5, 104.3, 96.2, 89.9, 116.5, 96.4, 103.5, 115.0, 102.2] | leave-one-year-out worst 68.9 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_rank [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_D_hl_run [3-day angle] >= 0.0 deg and < 12.0 deg AND zx_D_downside_dev_60 [1-day angle] >= 1.3 deg (top 30%) - t 7.18 (bar 6.96, FDR 0.00)
- discovery: 620 rows, 431 days, excess 113.3 bp (day-mean 116.2, 95% CI 85.8 to 145.6), net 116.7 bp
- confirmation: 244 rows, excess 2.5 bp (95% CI -38.8 to 32.9), net -9.7 bp
- lockbox (spent, report only): 257 rows, excess 8.4 bp, net 3.5 bp
- years {"2020": 112.6, "2021": 112.3, "2022": 120.7, "2023": 100.7, "2024": 19.6, "2025": -63.8} | jitter [87.4, 125.2, 92.0, 100.0, 104.3, 95.3, 128.5, 89.7] | leave-one-year-out worst 69.3 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_rank [percentile among the day's picks] < 0.3333 (bottom 30%) AND js_ret_5 [std from the day's picks] < -0.4992 (bottom 30%) AND rl_D_ema50 [3-day angle] >= 6.2 deg (top 20%) - t 7.17 (bar 6.96, FDR 0.00)
- discovery: 623 rows, 419 days, excess 125.8 bp (day-mean 132.3, 95% CI 97.5 to 167.1), net 122.3 bp
- confirmation: 208 rows, excess 20.1 bp (95% CI -33.8 to 57.1), net 9.6 bp
- lockbox (spent, report only): 217 rows, excess 8.8 bp, net 11.3 bp
- years {"2020": 144.5, "2021": 128.9, "2022": 116.6, "2023": 116.2, "2024": 25.0, "2025": -6.6} | jitter [119.7, 128.5, 106.8, 126.8, 131.0, 115.4, 108.6, 140.9, 100.4] | leave-one-year-out worst 90.8 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_rank [percentile among the day's picks] < 0.3333 (bottom 30%) AND zx_rl_D_ema20 [5-day angle] >= 8.7 deg (top 20%) AND pn_D_downside_dev_60 [1-day angle] >= 1.9 deg - t 7.16 (bar 6.96, FDR 0.00)
- discovery: 495 rows, 349 days, excess 139.9 bp (day-mean 145.7, 95% CI 107.5 to 187.5), net 138.5 bp
- confirmation: 195 rows, excess 34.2 bp (95% CI -1.8 to 86.0), net 15.7 bp
- lockbox (spent, report only): 197 rows, excess 27.9 bp, net 29.8 bp
- years {"2020": 151.6, "2021": 132.8, "2022": 140.0, "2023": 141.0, "2024": 40.6, "2025": 9.2} | jitter [122.0, 141.8, 115.2, 118.9, 139.9, 140.0, 123.7, 121.0, 165.1] | leave-one-year-out worst 98.8 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_score [percentile among the day's picks] >= 0.7778 (top 30%) AND rl_D_prev_high [percentile among the day's picks] >= 0.7778 (top 30%) AND pn_D_hl_run [3-day angle] >= 0.0 deg and < 12.0 deg - t 7.16 (bar 6.96, FDR 0.00)
- discovery: 633 rows, 506 days, excess 114.2 bp (day-mean 108.1, 95% CI 74.7 to 140.2), net 106.3 bp
- confirmation: 202 rows, excess 3.7 bp (95% CI -49.8 to 34.5), net -19.5 bp
- lockbox (spent, report only): 233 rows, excess 16.3 bp, net 2.9 bp
- years {"2020": 105.9, "2021": 146.2, "2022": 113.4, "2023": 85.9, "2024": 11.0, "2025": -30.1} | jitter [98.8, 118.3, 106.2, 104.7, 115.4, 111.6, 98.4, 102.1] | leave-one-year-out worst 73.4 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_score [percentile among the day's picks] >= 0.7778 (top 30%) AND pr_rl_D_prev_high [percentile among the day's picks] >= 0.7778 (top 30%) AND pn_D_hl_run [3-day angle] >= 0.0 deg and < 12.0 deg - t 7.16 (bar 6.96, FDR 0.00)
- discovery: 633 rows, 506 days, excess 114.2 bp (day-mean 108.1, 95% CI 74.7 to 140.2), net 106.3 bp
- confirmation: 202 rows, excess 3.7 bp (95% CI -49.8 to 34.5), net -19.5 bp
- lockbox (spent, report only): 233 rows, excess 16.3 bp, net 2.9 bp
- years {"2020": 105.9, "2021": 146.2, "2022": 113.4, "2023": 85.9, "2024": 11.0, "2025": -30.1} | jitter [98.8, 118.3, 106.2, 104.7, 115.4, 111.6, 98.4, 102.1] | leave-one-year-out worst 73.4 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_score [percentile among the day's picks] >= 0.7778 (top 30%) AND zx_rl_D_prev_high [percentile among the day's picks] >= 0.7778 (top 30%) AND pn_D_hl_run [3-day angle] >= 0.0 deg and < 12.0 deg - t 7.16 (bar 6.96, FDR 0.00)
- discovery: 633 rows, 506 days, excess 114.2 bp (day-mean 108.1, 95% CI 74.7 to 140.2), net 106.3 bp
- confirmation: 202 rows, excess 3.7 bp (95% CI -49.8 to 34.5), net -19.5 bp
- lockbox (spent, report only): 233 rows, excess 16.3 bp, net 2.9 bp
- years {"2020": 105.9, "2021": 146.2, "2022": 113.4, "2023": 85.9, "2024": 11.0, "2025": -30.1} | jitter [98.8, 118.3, 106.2, 104.7, 115.4, 111.6, 98.4, 102.1] | leave-one-year-out worst 73.4 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_score [percentile among the day's picks] >= 0.7778 (top 30%) AND js_ret_5 [std from the day's picks] < -0.4992 (bottom 30%) AND rl_D_ema50 [3-day angle] >= 6.2 deg (top 20%) - t 7.15 (bar 6.96, FDR 0.00)
- discovery: 627 rows, 422 days, excess 124.7 bp (day-mean 130.3, 95% CI 96.5 to 163.9), net 120.6 bp
- confirmation: 213 rows, excess 26.3 bp (95% CI -21.6 to 63.2), net 14.2 bp
- lockbox (spent, report only): 239 rows, excess 13.6 bp, net 15.7 bp
- years {"2020": 144.5, "2021": 126.0, "2022": 116.1, "2023": 116.2, "2024": 32.1, "2025": -6.6} | jitter [107.2, 127.5, 120.5, 126.7, 129.7, 114.5, 106.9, 139.3, 100.4] | leave-one-year-out worst 92.0 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_rank [percentile among the day's picks] < 0.3333 (bottom 30%) AND rl_D_ema100 [1-day angle] >= 6.1 deg (top 20%) AND js_ret_5 [percentile among the day's picks] < 0.3333 (bottom 30%) - t 7.15 (bar 6.96, FDR 0.00)
- discovery: 532 rows, 379 days, excess 141.8 bp (day-mean 141.8, 95% CI 107.0 to 177.8), net 138.0 bp
- confirmation: 196 rows, excess 23.3 bp (95% CI -25.6 to 54.2), net 15.4 bp
- lockbox (spent, report only): 175 rows, excess 20.1 bp, net 20.5 bp
- years {"2020": 162.9, "2021": 158.1, "2022": 127.8, "2023": 110.9, "2024": 35.7, "2025": -30.1} | jitter [130.9, 146.4, 120.9, 120.6, 124.6, 164.0, 129.8, 161.6, 133.9] | leave-one-year-out worst 97.6 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: js_ret_5 [std from the day's picks] < -0.4992 (bottom 30%) AND pn_D_downside_dev_60 [1-day angle] >= 1.9 deg AND sc_STAGEDXC_20260929_001_score [percentile among the day's picks] >= 0.7778 (top 30%) - t 7.15 (bar 6.96, FDR 0.00)
- discovery: 515 rows, 383 days, excess 136.2 bp (day-mean 135.8, 95% CI 97.3 to 172.2), net 125.7 bp
- confirmation: 177 rows, excess 12.4 bp (95% CI -26.5 to 60.9), net -0.6 bp
- lockbox (spent, report only): 185 rows, excess 14.6 bp, net 6.9 bp
- years {"2020": 133.9, "2021": 141.9, "2022": 148.2, "2023": 103.8, "2024": 26.8, "2025": -58.5} | jitter [140.0, 144.9, 120.3, 111.4, 122.8, 152.0, 122.9, 132.9, 122.3] | leave-one-year-out worst 90.0 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: js_ret_5 [percentile among the day's picks] < 0.3333 (bottom 30%) AND zx_X_z_D_dist_from_52wh [3-day angle] < -2.2 deg (bottom 30%) AND sc_STAGEDXC_20260929_001_score [percentile among the day's picks] >= 0.7778 (top 30%) - t 7.14 (bar 6.96, FDR 0.00)
- discovery: 719 rows, 522 days, excess 102.7 bp (day-mean 103.9, 95% CI 77.8 to 129.5), net 93.4 bp
- confirmation: 273 rows, excess 33.0 bp (95% CI -5.4 to 80.3), net 14.2 bp
- lockbox (spent, report only): 205 rows, excess 5.5 bp, net -8.2 bp
- years {"2020": 117.8, "2021": 112.2, "2022": 95.3, "2023": 81.4, "2024": 43.3, "2025": -20.4} | jitter [94.4, 116.3, 94.7, 85.3, 120.9, 92.2, 90.9, 103.9, 83.1] | leave-one-year-out worst 73.3 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: js_ret_5 [percentile among the day's picks] < 0.3333 (bottom 30%) AND sc_STAGEDXE_20260929_001_rank < 6 (bottom 30%) AND pn_D_dist_from_52wh [3-day angle] < -1.5 deg (bottom 30%) - t 7.13 (bar 6.96, FDR 0.00)
- discovery: 738 rows, 482 days, excess 103.8 bp (day-mean 106.0, 95% CI 79.2 to 134.7), net 100.5 bp
- confirmation: 243 rows, excess 15.8 bp (95% CI -25.3 to 53.8), net 23.3 bp
- lockbox (spent, report only): 289 rows, excess 11.3 bp, net 17.2 bp
- years {"2020": 84.5, "2021": 138.4, "2022": 83.3, "2023": 120.4, "2024": 19.2, "2025": 1.7} | jitter [100.1, 109.4, 97.7, 79.6, 118.7, 90.0, 80.3, 108.9, 92.2] | leave-one-year-out worst 67.5 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_score [percentile among the day's picks] >= 0.7778 (top 30%) AND pn_D_dist_from_52wh [3-day angle] < -1.5 deg (bottom 30%) AND js_ret_5 [percentile among the day's picks] < 0.3333 (bottom 30%) - t 7.13 (bar 6.96, FDR 0.00)
- discovery: 728 rows, 513 days, excess 105.6 bp (day-mean 110.2, 95% CI 84.4 to 136.5), net 100.7 bp
- confirmation: 230 rows, excess 20.2 bp (95% CI -27.7 to 52.2), net 14.9 bp
- lockbox (spent, report only): 250 rows, excess 13.8 bp, net 17.7 bp
- years {"2020": 81.3, "2021": 147.9, "2022": 94.0, "2023": 93.5, "2024": 31.7, "2025": -35.9} | jitter [95.6, 103.6, 92.1, 87.6, 114.5, 95.5, 100.8, 113.7, 100.9] | leave-one-year-out worst 68.8 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_score [percentile among the day's picks] >= 0.7778 (top 30%) AND pn_D_hl_run [3-day angle] >= 0.0 deg and < 12.0 deg AND pn_X_z_D_ema20_angle_deg [3-day angle] < -10.5 deg (bottom 20%) - t 7.13 (bar 6.96, FDR 0.00)
- discovery: 497 rows, 361 days, excess 132.3 bp (day-mean 138.2, 95% CI 104.2 to 170.8), net 127.0 bp
- confirmation: 189 rows, excess 1.7 bp (95% CI -43.0 to 40.0), net 0.0 bp
- lockbox (spent, report only): 210 rows, excess 35.7 bp, net 36.0 bp
- years {"2020": 164.4, "2021": 114.9, "2022": 133.6, "2023": 128.9, "2024": 3.3} | jitter [115.7, 143.0, 115.8, 120.7, 122.9, 98.2, 163.2, 108.7] | leave-one-year-out worst 81.9 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_score [percentile among the day's picks] >= 0.7778 (top 30%) AND rl_D_ema100 [1-day angle] >= 6.1 deg (top 20%) AND js_ret_5 [percentile among the day's picks] < 0.3333 (bottom 30%) - t 7.11 (bar 6.96, FDR 0.00)
- discovery: 535 rows, 381 days, excess 140.4 bp (day-mean 139.6, 95% CI 105.3 to 176.4), net 136.2 bp
- confirmation: 198 rows, excess 25.0 bp (95% CI -23.1 to 57.5), net 16.1 bp
- lockbox (spent, report only): 188 rows, excess 19.1 bp, net 24.2 bp
- years {"2020": 162.9, "2021": 154.3, "2022": 127.1, "2023": 110.9, "2024": 37.7, "2025": -30.1} | jitter [120.7, 145.7, 129.1, 118.7, 124.1, 161.6, 127.3, 160.0, 132.7] | leave-one-year-out worst 97.8 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 2**: sc_STAGEDXC_20260929_001_rank [percentile among the day's picks] < 0.3333 (bottom 30%) AND js_ret_5 [percentile among the day's picks] < 0.3333 (bottom 30%) - t 7.11 (bar 6.46, FDR 0.00)
- discovery: 1301 rows, 840 days, excess 72.2 bp (day-mean 69.7, 95% CI 50.9 to 88.9), net 56.3 bp
- confirmation: 371 rows, excess 20.5 bp (95% CI -12.6 to 50.4), net 3.0 bp
- lockbox (spent, report only): 348 rows, excess 17.3 bp, net 12.4 bp
- years {"2020": 73.0, "2021": 86.4, "2022": 88.8, "2023": 37.8, "2024": 23.3, "2025": 4.5} | jitter [65.9, 75.0, 61.2, 63.2, 84.9, 59.6] | leave-one-year-out worst 53.2 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXE_20260929_001_rank < 6 (bottom 30%) AND pn_X_z_D_ema20_angle_deg [3-day angle] < -10.5 deg (bottom 20%) AND pn_D_hl_run [3-day angle] >= 0.0 deg and < 12.0 deg - t 7.11 (bar 6.96, FDR 0.00)
- discovery: 552 rows, 352 days, excess 123.8 bp (day-mean 128.4, 95% CI 95.8 to 159.9), net 126.2 bp
- confirmation: 216 rows, excess 6.2 bp (95% CI -41.5 to 39.9), net -0.2 bp
- lockbox (spent, report only): 259 rows, excess 30.9 bp, net 38.8 bp
- years {"2020": 168.3, "2021": 121.0, "2022": 109.5, "2023": 124.3, "2024": 0.8, "2025": 28.8} | jitter [100.7, 160.7, 106.0, 105.2, 139.8, 100.3, 112.1, 113.4] | leave-one-year-out worst 81.7 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: js_ret_5 [std from the day's picks] < -0.4992 (bottom 30%) AND pn_D_downside_dev_60 [1-day angle] >= 1.9 deg AND pn_D_ll_run [3-day angle] >= 28.1 deg - t 7.11 (bar 6.96, FDR 0.00)
- discovery: 512 rows, 335 days, excess 129.1 bp (day-mean 130.0, 95% CI 97.4 to 164.0), net 136.1 bp
- confirmation: 188 rows, excess 20.9 bp (95% CI -47.1 to 67.6), net 21.4 bp
- lockbox (spent, report only): 202 rows, excess -4.9 bp, net 6.8 bp
- years {"2020": 114.9, "2021": 140.4, "2022": 147.3, "2023": 77.3, "2024": 12.8, "2025": 50.7} | jitter [131.8, 133.7, 103.3, 100.9, 130.8, 127.2, 119.8] | leave-one-year-out worst 83.9 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: js_ret_5 [std from the day's picks] < -0.4992 (bottom 30%) AND zx_X_z_D_dist_from_52wh [3-day angle] < -2.2 deg (bottom 30%) AND sc_STAGEDXC_20260929_001_rank [percentile among the day's picks] < 0.3333 (bottom 30%) - t 7.10 (bar 6.96, FDR 0.00)
- discovery: 734 rows, 524 days, excess 99.1 bp (day-mean 99.5, 95% CI 73.4 to 125.1), net 91.0 bp
- confirmation: 271 rows, excess 23.5 bp (95% CI -17.4 to 72.4), net 6.8 bp
- lockbox (spent, report only): 198 rows, excess 7.6 bp, net -3.2 bp
- years {"2020": 123.3, "2021": 101.2, "2022": 96.3, "2023": 75.3, "2024": 34.0, "2025": -39.1} | jitter [103.7, 110.4, 92.4, 87.1, 111.0, 89.4, 76.9, 104.5, 86.8] | leave-one-year-out worst 70.3 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: js_ret_5 [std from the day's picks] < -0.4992 (bottom 30%) AND sc_STAGEDXE_20260929_001_rank < 6 (bottom 30%) AND rl_D_ema100 [1-day angle] >= 6.1 deg (top 20%) - t 7.10 (bar 6.96, FDR 0.00)
- discovery: 589 rows, 376 days, excess 129.5 bp (day-mean 128.9, 95% CI 93.3 to 165.4), net 123.2 bp
- confirmation: 210 rows, excess 9.0 bp (95% CI -34.7 to 51.2), net 12.2 bp
- lockbox (spent, report only): 226 rows, excess 3.0 bp, net 9.2 bp
- years {"2020": 156.4, "2021": 140.5, "2022": 108.2, "2023": 122.1, "2024": 7.2, "2025": 16.4} | jitter [129.6, 135.8, 112.1, 115.9, 154.1, 119.1, 105.6, 109.7, 155.3] | leave-one-year-out worst 86.6 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_rank [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_D_mdi14_rrank20 >= 1 (top 10%) AND pr_D_WQ_29 >= 0.9422 (top 20%) - t 7.10 (bar 6.96, FDR 0.00)
- discovery: 479 rows, 335 days, excess 128.9 bp (day-mean 128.4, 95% CI 88.6 to 167.6), net 124.8 bp
- confirmation: 162 rows, excess 18.5 bp (95% CI -24.7 to 85.1), net 2.1 bp
- lockbox (spent, report only): 189 rows, excess 30.7 bp, net 31.6 bp
- years {"2020": 125.7, "2021": 151.6, "2022": 112.4, "2023": 124.7, "2024": 27.3, "2025": -18.8} | jitter [116.5, 131.3, 115.9, 103.2, 113.6, 129.6, 127.8] | leave-one-year-out worst 84.6 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_rank [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_D_hl_run [1-day angle] >= 0.0 deg and < 32.6 deg AND pn_X_z_D_pos_in_52w_range [3-day angle] < -4.7 deg (bottom 20%) - t 7.10 (bar 6.96, FDR 0.00)
- discovery: 571 rows, 413 days, excess 109.5 bp (day-mean 113.9, 95% CI 86.7 to 141.2), net 103.7 bp
- confirmation: 205 rows, excess 22.5 bp (95% CI -6.3 to 77.8), net 18.3 bp
- lockbox (spent, report only): 187 rows, excess 42.9 bp, net 54.7 bp
- years {"2020": 151.4, "2021": 100.3, "2022": 95.7, "2023": 127.2, "2024": 19.1, "2025": 36.9} | jitter [101.5, 107.0, 90.7, 99.4, 94.8, 103.5, 114.0, 94.4] | leave-one-year-out worst 79.7 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_rank [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_D_hl_run [1-day angle] >= 0.0 deg and < 32.6 deg AND zx_D_pos_in_52w_range [3-day angle] < -4.7 deg (bottom 20%) - t 7.10 (bar 6.96, FDR 0.00)
- discovery: 571 rows, 413 days, excess 109.5 bp (day-mean 113.9, 95% CI 86.7 to 141.2), net 103.7 bp
- confirmation: 205 rows, excess 22.5 bp (95% CI -6.3 to 77.8), net 18.3 bp
- lockbox (spent, report only): 187 rows, excess 42.9 bp, net 54.7 bp
- years {"2020": 151.4, "2021": 100.3, "2022": 95.7, "2023": 127.2, "2024": 19.1, "2025": 36.9} | jitter [101.5, 107.0, 90.7, 99.4, 94.8, 103.5, 114.0, 94.4] | leave-one-year-out worst 79.7 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: js_ret_5 [std from the day's picks] < -0.4992 (bottom 30%) AND sc_STAGEDXE_20260929_001_rank < 6 (bottom 30%) AND pn_D_hl_run [1-day angle] >= 0.0 deg and < 32.6 deg - t 7.10 (bar 6.96, FDR 0.00)
- discovery: 801 rows, 516 days, excess 94.6 bp (day-mean 87.4, 95% CI 65.4 to 111.7), net 88.2 bp
- confirmation: 282 rows, excess 25.8 bp (95% CI -21.2 to 54.0), net 26.2 bp
- lockbox (spent, report only): 310 rows, excess 6.2 bp, net 14.2 bp
- years {"2020": 101.5, "2021": 98.8, "2022": 82.5, "2023": 104.0, "2024": 20.8, "2025": 52.6} | jitter [91.3, 105.7, 80.8, 84.8, 111.9, 84.0, 85.1, 77.2] | leave-one-year-out worst 70.8 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: js_ret_5 [std from the day's picks] < -0.4992 (bottom 30%) AND pn_D_downside_dev_60 [1-day angle] >= 1.9 deg AND pn_D_hl_run [1-day angle] >= 0.0 deg and < 32.6 deg - t 7.10 (bar 6.96, FDR 0.00)
- discovery: 696 rows, 427 days, excess 112.5 bp (day-mean 109.0, 95% CI 80.1 to 140.2), net 108.7 bp
- confirmation: 247 rows, excess 30.5 bp (95% CI -25.1 to 72.3), net 6.4 bp
- lockbox (spent, report only): 286 rows, excess 23.1 bp, net 25.4 bp
- years {"2020": 72.3, "2021": 132.4, "2022": 132.3, "2023": 83.5, "2024": 28.8, "2025": 37.6} | jitter [113.3, 115.5, 88.2, 89.9, 105.1, 121.3, 99.5, 108.5] | leave-one-year-out worst 77.1 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_score [percentile among the day's picks] >= 0.7778 (top 30%) AND pn_D_hl_run [3-day angle] >= 0.0 deg and < 12.0 deg AND js_ret_5 [percentile among the day's picks] < 0.3333 (bottom 30%) - t 7.09 (bar 6.96, FDR 0.00)
- discovery: 792 rows, 583 days, excess 97.1 bp (day-mean 94.0, 95% CI 67.7 to 120.4), net 89.8 bp
- confirmation: 263 rows, excess 11.1 bp (95% CI -21.4 to 35.5), net 3.4 bp
- lockbox (spent, report only): 250 rows, excess 21.6 bp, net 16.0 bp
- years {"2020": 85.0, "2021": 123.2, "2022": 100.2, "2023": 75.0, "2024": 15.4, "2025": -12.9} | jitter [85.6, 102.6, 87.3, 94.0, 79.4, 78.0, 107.1, 87.9] | leave-one-year-out worst 64.6 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_rank [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_D_hl_run [3-day angle] >= 0.0 deg and < 12.0 deg AND js_ret_5 [std from the day's picks] < -0.4992 (bottom 30%) - t 7.09 (bar 6.96, FDR 0.00)
- discovery: 786 rows, 570 days, excess 95.5 bp (day-mean 90.6, 95% CI 63.2 to 117.9), net 83.9 bp
- confirmation: 263 rows, excess 6.8 bp (95% CI -33.0 to 33.6), net 1.3 bp
- lockbox (spent, report only): 241 rows, excess 23.5 bp, net 17.1 bp
- years {"2020": 99.6, "2021": 116.9, "2022": 88.3, "2023": 75.2, "2024": 9.9, "2025": -11.6} | jitter [81.6, 100.8, 81.8, 91.7, 76.0, 88.6, 112.5, 88.8] | leave-one-year-out worst 62.4 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_score [percentile among the day's picks] >= 0.7778 (top 30%) AND pn_D_hl_run [1-day angle] >= 0.0 deg and < 32.6 deg AND pn_X_z_D_pos_in_52w_range [3-day angle] < -4.7 deg (bottom 20%) - t 7.09 (bar 6.96, FDR 0.00)
- discovery: 577 rows, 418 days, excess 108.5 bp (day-mean 112.0, 95% CI 85.0 to 140.3), net 101.6 bp
- confirmation: 208 rows, excess 24.1 bp (95% CI -4.0 to 78.8), net 18.6 bp
- lockbox (spent, report only): 210 rows, excess 44.2 bp, net 54.1 bp
- years {"2020": 151.4, "2021": 97.8, "2022": 95.6, "2023": 127.2, "2024": 21.1, "2025": 36.9} | jitter [89.3, 104.6, 101.8, 98.2, 93.8, 102.5, 112.8, 93.3] | leave-one-year-out worst 79.3 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_score [percentile among the day's picks] >= 0.7778 (top 30%) AND pn_D_hl_run [1-day angle] >= 0.0 deg and < 32.6 deg AND zx_D_pos_in_52w_range [3-day angle] < -4.7 deg (bottom 20%) - t 7.09 (bar 6.96, FDR 0.00)
- discovery: 577 rows, 418 days, excess 108.5 bp (day-mean 112.0, 95% CI 85.0 to 140.3), net 101.6 bp
- confirmation: 208 rows, excess 24.1 bp (95% CI -4.0 to 78.8), net 18.6 bp
- lockbox (spent, report only): 210 rows, excess 44.2 bp, net 54.1 bp
- years {"2020": 151.4, "2021": 97.8, "2022": 95.6, "2023": 127.2, "2024": 21.1, "2025": 36.9} | jitter [89.3, 104.6, 101.8, 98.2, 93.8, 102.5, 112.8, 93.3] | leave-one-year-out worst 79.3 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: js_ret_5 [std from the day's picks] < -0.4992 (bottom 30%) AND pn_D_downside_dev_60 [1-day angle] >= 1.9 deg AND sc_STAGEDXE_20260929_001_rank < 6 (bottom 30%) - t 7.09 (bar 6.96, FDR 0.00)
- discovery: 541 rows, 364 days, excess 129.5 bp (day-mean 130.7, 95% CI 94.8 to 165.3), net 119.6 bp
- confirmation: 186 rows, excess 11.4 bp (95% CI -44.9 to 57.6), net 13.8 bp
- lockbox (spent, report only): 212 rows, excess 4.9 bp, net 6.7 bp
- years {"2020": 122.5, "2021": 143.4, "2022": 129.5, "2023": 111.6, "2024": 15.7, "2025": -7.0} | jitter [133.4, 134.7, 110.3, 107.3, 108.6, 154.8, 120.5, 143.9, 120.8] | leave-one-year-out worst 86.8 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: js_ret_5 [percentile among the day's picks] < 0.3333 (bottom 30%) AND sc_STAGEDXE_20260929_001_rank < 6 (bottom 30%) AND zx_X_z_D_dist_from_52wh [3-day angle] < -2.2 deg (bottom 30%) - t 7.09 (bar 6.96, FDR 0.00)
- discovery: 712 rows, 484 days, excess 101.6 bp (day-mean 104.8, 95% CI 78.3 to 130.8), net 97.6 bp
- confirmation: 280 rows, excess 29.0 bp (95% CI -4.5 to 78.2), net 17.6 bp
- lockbox (spent, report only): 235 rows, excess 15.3 bp, net 15.8 bp
- years {"2020": 128.8, "2021": 99.4, "2022": 90.0, "2023": 107.5, "2024": 34.5, "2025": 3.5} | jitter [93.6, 113.5, 94.9, 66.3, 124.4, 88.1, 86.0, 119.1, 89.1] | leave-one-year-out worst 74.5 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_rank [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_D_hl_run [1-day angle] >= 0.0 deg and < 32.6 deg AND pr_D_WQ_29 >= 0.9422 (top 20%) - t 7.09 (bar 6.96, FDR 0.00)
- discovery: 607 rows, 423 days, excess 111.0 bp (day-mean 113.4, 95% CI 81.3 to 147.5), net 107.0 bp
- confirmation: 216 rows, excess 24.0 bp (95% CI -12.1 to 77.7), net 8.6 bp
- lockbox (spent, report only): 237 rows, excess 29.4 bp, net 39.5 bp
- years {"2020": 116.5, "2021": 121.4, "2022": 87.9, "2023": 140.6, "2024": 26.7, "2025": 12.8} | jitter [96.8, 113.9, 100.8, 98.0, 90.2, 97.3, 113.1, 108.3] | leave-one-year-out worst 77.7 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: zx_rl_D_ema50 [3-day angle] >= 11.7 deg (top 10%) AND pn_D_hl_run [1-day angle] >= 0.0 deg and < 32.6 deg AND pr_D_WQ_29 >= 0.9422 (top 20%) - t 7.08 (bar 6.96, FDR 0.00)
- discovery: 624 rows, 379 days, excess 115.6 bp (day-mean 120.9, 95% CI 87.5 to 154.4), net 121.7 bp
- confirmation: 223 rows, excess 40.2 bp (95% CI -12.6 to 85.6), net 55.3 bp
- lockbox (spent, report only): 348 rows, excess 36.1 bp, net 49.0 bp
- years {"2020": 204.1, "2021": 125.8, "2022": 94.9, "2023": 96.3, "2024": 43.2, "2025": 31.8} | jitter [82.4, 101.6, 104.8, 105.3, 96.9, 146.1] | leave-one-year-out worst 86.1 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_score [percentile among the day's picks] >= 0.7778 (top 30%) AND pn_D_hl_run [1-day angle] >= 0.0 deg and < 32.6 deg AND pr_D_WQ_29 >= 0.9422 (top 20%) - t 7.08 (bar 6.96, FDR 0.00)
- discovery: 615 rows, 428 days, excess 109.7 bp (day-mean 111.9, 95% CI 80.4 to 143.6), net 104.9 bp
- confirmation: 220 rows, excess 29.3 bp (95% CI -3.9 to 81.9), net 12.5 bp
- lockbox (spent, report only): 269 rows, excess 31.4 bp, net 40.3 bp
- years {"2020": 113.0, "2021": 118.7, "2022": 88.4, "2023": 140.6, "2024": 33.1, "2025": 12.8} | jitter [99.3, 111.6, 98.8, 97.2, 88.9, 96.3, 110.9, 108.2] | leave-one-year-out worst 79.2 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXE_20260929_001_rank < 6 (bottom 30%) AND pn_D_ll_run [5-day angle] >= 12.0 deg AND rl_D_prev_high [percentile among the day's picks] >= 0.7778 (top 30%) - t 7.08 (bar 6.96, FDR 0.00)
- discovery: 503 rows, 396 days, excess 125.8 bp (day-mean 124.0, 95% CI 94.7 to 154.6), net 116.3 bp
- confirmation: 179 rows, excess 44.8 bp (95% CI -5.7 to 97.1), net 17.9 bp
- lockbox (spent, report only): 198 rows, excess -2.4 bp, net 13.1 bp
- years {"2020": 147.5, "2021": 126.1, "2022": 125.6, "2023": 100.2, "2024": 42.0, "2025": 55.4} | jitter [124.3, 135.2, 110.8, 91.1, 123.9, 130.1, 113.3, 122.4, 133.1] | leave-one-year-out worst 96.5 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXE_20260929_001_rank < 6 (bottom 30%) AND pn_D_ll_run [5-day angle] >= 12.0 deg AND pr_rl_D_prev_high [percentile among the day's picks] >= 0.7778 (top 30%) - t 7.08 (bar 6.96, FDR 0.00)
- discovery: 503 rows, 396 days, excess 125.8 bp (day-mean 124.0, 95% CI 94.7 to 154.6), net 116.3 bp
- confirmation: 179 rows, excess 44.8 bp (95% CI -5.7 to 97.1), net 17.9 bp
- lockbox (spent, report only): 198 rows, excess -2.4 bp, net 13.1 bp
- years {"2020": 147.5, "2021": 126.1, "2022": 125.6, "2023": 100.2, "2024": 42.0, "2025": 55.4} | jitter [124.3, 135.2, 110.8, 91.1, 123.9, 130.1, 113.3, 122.4, 133.1] | leave-one-year-out worst 96.5 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXE_20260929_001_rank < 6 (bottom 30%) AND pn_D_ll_run [5-day angle] >= 12.0 deg AND zx_rl_D_prev_high [percentile among the day's picks] >= 0.7778 (top 30%) - t 7.08 (bar 6.96, FDR 0.00)
- discovery: 503 rows, 396 days, excess 125.8 bp (day-mean 124.0, 95% CI 94.7 to 154.6), net 116.3 bp
- confirmation: 179 rows, excess 44.8 bp (95% CI -5.7 to 97.1), net 17.9 bp
- lockbox (spent, report only): 198 rows, excess -2.4 bp, net 13.1 bp
- years {"2020": 147.5, "2021": 126.1, "2022": 125.6, "2023": 100.2, "2024": 42.0, "2025": 55.4} | jitter [124.3, 135.2, 110.8, 91.1, 123.9, 130.1, 113.3, 122.4, 133.1] | leave-one-year-out worst 96.5 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: js_ret_5 [std from the day's picks] < -0.4992 (bottom 30%) AND pn_D_downside_dev_60 [1-day angle] >= 1.9 deg AND js_ret_1 [yesterday] < -0.02788 (bottom 20%) - t 7.08 (bar 6.96, FDR 0.00)
- discovery: 485 rows, 314 days, excess 144.6 bp (day-mean 152.3, 95% CI 117.0 to 187.9), net 158.1 bp
- confirmation: 176 rows, excess 39.3 bp (95% CI -6.5 to 97.0), net 29.7 bp
- lockbox (spent, report only): 181 rows, excess 27.0 bp, net 51.9 bp
- years {"2020": 128.0, "2021": 167.5, "2022": 134.6, "2023": 147.4, "2024": 38.1, "2025": 44.2} | jitter [146.9, 148.1, 122.4, 125.0, 122.4, 170.6, 162.5, 133.5, 124.2] | leave-one-year-out worst 102.5 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_rank [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_D_hl_run [3-day angle] >= 0.0 deg and < 12.0 deg AND pn_X_z_D_downside_dev_60 [1-day angle] >= 1.3 deg (top 30%) - t 7.07 (bar 6.96, FDR 0.00)
- discovery: 621 rows, 431 days, excess 110.2 bp (day-mean 113.1, 95% CI 84.0 to 141.5), net 113.0 bp
- confirmation: 241 rows, excess 0.6 bp (95% CI -41.7 to 27.0), net -10.0 bp
- lockbox (spent, report only): 256 rows, excess 6.0 bp, net 2.3 bp
- years {"2020": 108.1, "2021": 112.3, "2022": 120.7, "2023": 88.7, "2024": 16.6, "2025": -63.7} | jitter [87.2, 120.9, 89.6, 98.7, 101.5, 94.5, 125.7, 84.5] | leave-one-year-out worst 66.1 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_score [percentile among the day's picks] >= 0.7778 (top 30%) AND js_ret_5 [std from the day's picks] < -0.4992 (bottom 30%) AND zx_X_z_D_dist_from_52wh [3-day angle] < -2.2 deg (bottom 30%) - t 7.07 (bar 6.96, FDR 0.00)
- discovery: 742 rows, 531 days, excess 97.6 bp (day-mean 97.1, 95% CI 69.6 to 124.3), net 89.1 bp
- confirmation: 279 rows, excess 28.1 bp (95% CI -9.3 to 75.7), net 10.0 bp
- lockbox (spent, report only): 219 rows, excess 8.9 bp, net -2.1 bp
- years {"2020": 120.1, "2021": 99.3, "2022": 96.1, "2023": 73.8, "2024": 39.0, "2025": -39.1} | jitter [86.0, 103.2, 75.3, 102.5, 108.7, 91.2, 86.1, 109.1, 87.6] | leave-one-year-out worst 71.0 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_rank [percentile among the day's picks] < 0.3333 (bottom 30%) AND ph_D_mdi14_rrank20 >= 0.9083 (top 20%) AND pr_D_WQ_29 >= 0.9422 (top 20%) - t 7.06 (bar 6.96, FDR 0.00)
- discovery: 476 rows, 346 days, excess 127.8 bp (day-mean 129.0, 95% CI 88.7 to 172.0), net 121.0 bp
- confirmation: 144 rows, excess 18.4 bp (95% CI -18.5 to 75.5), net 1.6 bp
- lockbox (spent, report only): 187 rows, excess 25.5 bp, net 28.8 bp
- years {"2020": 115.4, "2021": 150.9, "2022": 107.3, "2023": 142.9, "2024": 23.7} | jitter [117.7, 135.1, 114.1, 105.3, 130.6, 125.5, 109.9, 139.1, 108.8] | leave-one-year-out worst 87.2 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_rank [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_D_hl_run [1-day angle] >= 0.0 deg and < 32.6 deg AND zx_rl_D_ema20 [5-day angle] >= 8.7 deg (top 20%) - t 7.06 (bar 6.96, FDR 0.00)
- discovery: 647 rows, 428 days, excess 110.1 bp (day-mean 114.7, 95% CI 82.6 to 145.6), net 107.9 bp
- confirmation: 253 rows, excess 30.9 bp (95% CI -12.7 to 77.4), net 26.0 bp
- lockbox (spent, report only): 257 rows, excess 33.7 bp, net 51.5 bp
- years {"2020": 134.3, "2021": 104.1, "2022": 92.1, "2023": 147.6, "2024": 27.5, "2025": 46.4} | jitter [90.8, 116.0, 93.2, 101.7, 97.0, 94.8, 126.7, 83.2] | leave-one-year-out worst 81.3 bp

**D | D0 close -> next session, open -> close | selection | PREFER depth 3**: sc_STAGEDXC_20260929_001_score [percentile among the day's picks] >= 0.7778 (top 30%) AND pn_D_hl_run [1-day angle] >= 0.0 deg and < 32.6 deg AND rl_D_prev_high [percentile among the day's picks] >= 0.7778 (top 30%) - t 7.05 (bar 6.96, FDR 0.00)
- discovery: 694 rows, 530 days, excess 104.1 bp (day-mean 105.7, 95% CI 77.5 to 134.0), net 91.4 bp
- confirmation: 221 rows, excess 28.8 bp (95% CI -17.3 to 67.8), net -5.4 bp
- lockbox (spent, report only): 239 rows, excess 18.9 bp, net 25.7 bp
- years {"2020": 101.3, "2021": 109.3, "2022": 117.1, "2023": 82.0, "2024": 34.7, "2025": 1.5} | jitter [92.7, 96.1, 111.4, 94.6, 81.9, 97.9, 97.7, 110.4] | leave-one-year-out worst 76.7 bp

## Strongest 25 per engine and family (whatever the verdict)

| engine | family | decided at | outcome | depth | verdict | t | pattern |
|---|---|---|---|---|---|---|---|
| D | selection | D6 | ret_5 | 3 | PASS | -9.64 | sc_STAGEDXE_20260929_001_score [std from the day's picks] < -0.8892 (bottom 20%) AND pr_D_WQ_29 [5-day angle] < -12.2 deg (bottom 30%) AND ph_X_z_D_drawdown_252 [5-day angle] >= 2.9 deg (top 30%) |
| D | selection | D5 | ret_5 | 3 | WATCH | -9.49 | sc_STAGEDXE_20260929_001_score [percentile among the day's picks] < 0.3333 (bottom 30%) AND ph_X_z_D_dist_from_52wl [3-day angle] >= 3.7 deg (top 30%) AND pr_D_pdi14 [3-day angle] >= 7.9 deg (top 20%) |
| D | selection | D9 | ret_5 | 3 | FAIL | -9.37 | pr_D_rsi7 [5-day angle] >= 5.7 deg (top 30%) AND wl_pre_state_flow20 [std from the day's picks] < -0.5396 (bottom 30%) AND zh_D_macd_hist [3-day angle] >= 6.8 deg (top 30%) |
| D | selection | D5 | ret_5 | 3 | WATCH | -9.37 | sc_STAGEDXE_20260929_001_score [percentile among the day's picks] < 0.3333 (bottom 30%) AND ph_X_z_D_dist_from_52wl [3-day angle] >= 3.7 deg (top 30%) AND pr_rl_D_ema100 [3-day angle] < -0.8 deg (bottom 30%) |
| D | selection | D7 | ret_5 | 3 | FAIL | -9.34 | sc_STAGED_20260928_001_rank >= 424 (top 20%) AND pr_D_pdi14 [3-day angle] >= 3.1 deg (top 30%) AND sc_STAGEDXE_20260929_001_rank [std from the day's picks] >= 0.9335 (top 20%) |
| D | selection | D7 | ret_5 | 3 | WATCH | -9.31 | sc_STAGED2_20260929_002_rank [std from the day's picks] >= 0.5192 (top 30%) AND pr_D_pdi14 [3-day angle] >= 3.1 deg (top 30%) AND sc_STAGED_20260928_001_rank >= 424 (top 20%) |
| D | selection | D7 | ret_5 | 3 | WATCH | -9.28 | sc_STAGED_20260928_001_rank >= 424 (top 20%) AND zh_X_rank_D_rsi14 [3-day angle] >= 5.1 deg (top 30%) AND sc_STAGED2_20260929_002_rank [std from the day's picks] >= 0.5192 (top 30%) |
| D | selection | D5 | ret_5 | 3 | WATCH | -9.28 | sc_STAGEDXE_20260929_001_score [percentile among the day's picks] < 0.3333 (bottom 30%) AND zx_D_rsi7 [3-day angle] >= 13.5 deg (top 20%) AND ph_X_z_D_dist_from_52wl [3-day angle] >= 3.7 deg (top 30%) |
| D | selection | D9 | ret_5 | 3 | FAIL | -9.27 | zh_rl_D_ema20 [5-day angle] < -8.5 deg (bottom 20%) AND wl_pre_state_flow20 [std from the day's picks] < -0.5396 (bottom 30%) AND zh_X_rank_D_rsi14 [5-day angle] >= 4.2 deg (top 30%) |
| D | selection | D6 | ret_5 | 3 | PASS | -9.26 | sc_STAGEDXE_20260929_001_score [std from the day's picks] < -0.8892 (bottom 20%) AND pr_D_WQ_29 [5-day angle] < -12.2 deg (bottom 30%) AND ph_X_rank_D_drawdown_252 [5-day angle] >= 2.9 deg (top 30%) |
| D | selection | D5 | ret_5 | 3 | WATCH | -9.23 | sc_STAGEDXE_20260929_001_score [5-day angle] < -11.7 deg (bottom 30%) AND ph_X_z_D_dist_from_52wl [3-day angle] >= 3.7 deg (top 30%) AND pr_D_pdi14 [3-day angle] >= 7.9 deg (top 20%) |
| D | selection | D9 | ret_5 | 3 | WATCH | -9.22 | zh_rl_D_ema20 [5-day angle] < -8.5 deg (bottom 20%) AND wl_pre_state_flow20 [std from the day's picks] < -0.5396 (bottom 30%) AND zx_X_rank_D_rsi14 [5-day angle] >= 3.1 deg (top 30%) |
| D | selection | D9 | ret_5 | 3 | WATCH | -9.22 | zh_rl_D_ema20 [5-day angle] < -8.5 deg (bottom 20%) AND wl_pre_state_flow20 [std from the day's picks] < -0.5396 (bottom 30%) AND pr_X_z_D_rsi14 [5-day angle] >= 3.1 deg (top 30%) |
| D | selection | D9 | ret_5 | 3 | WATCH | -9.22 | zh_rl_D_ema20 [5-day angle] < -8.5 deg (bottom 20%) AND wl_pre_state_flow20 [std from the day's picks] < -0.5396 (bottom 30%) AND pn_X_rank_D_rsi14 [5-day angle] >= 3.1 deg (top 30%) |
| D | selection | D9 | ret_5 | 3 | WATCH | -9.22 | zh_rl_D_ema20 [5-day angle] < -8.5 deg (bottom 20%) AND wl_pre_state_flow20 [std from the day's picks] < -0.5396 (bottom 30%) AND pr_X_rank_D_rsi14 [5-day angle] >= 3.1 deg (top 30%) |
| D | selection | D9 | ret_5 | 3 | WATCH | -9.22 | zh_rl_D_ema20 [5-day angle] < -8.5 deg (bottom 20%) AND wl_pre_state_flow20 [std from the day's picks] < -0.5396 (bottom 30%) AND pr_D_rsi14 [5-day angle] >= 3.1 deg (top 30%) |
| D | selection | D5 | ret_5 | 3 | FAIL | -9.21 | sc_STAGEDXE_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND ph_X_z_D_dist_from_52wl [3-day angle] >= 6.5 deg (top 20%) AND ph_X_rank_D_donch_pos_20 [percentile among the day's picks] >= 0.75 (top 30%) |
| D | selection | D5 | ret_5 | 3 | WATCH | -9.20 | sc_STAGEDXE_20260929_001_score [percentile among the day's picks] < 0.3333 (bottom 30%) AND ph_X_z_D_dist_from_52wl [3-day angle] >= 3.7 deg (top 30%) AND js_mfe_o1 [1-day angle] >= 7.3 deg |
| D | selection | D9 | ret_5 | 3 | WATCH | -9.18 | zh_rl_D_sma20 [5-day angle] < -8.6 deg (bottom 20%) AND wl_pre_state_r20 [std from the day's picks] < -0.7845 (bottom 20%) AND zx_X_rank_D_rsi14 [5-day angle] >= 3.1 deg (top 30%) |
| D | selection | D9 | ret_5 | 3 | WATCH | -9.18 | zh_rl_D_sma20 [5-day angle] < -8.6 deg (bottom 20%) AND wl_pre_state_r20 [std from the day's picks] < -0.7845 (bottom 20%) AND pr_D_rsi14 [5-day angle] >= 3.1 deg (top 30%) |
| D | selection | D9 | ret_5 | 3 | WATCH | -9.18 | zh_rl_D_sma20 [5-day angle] < -8.6 deg (bottom 20%) AND wl_pre_state_r20 [std from the day's picks] < -0.7845 (bottom 20%) AND pr_X_rank_D_rsi14 [5-day angle] >= 3.1 deg (top 30%) |
| D | selection | D9 | ret_5 | 3 | WATCH | -9.18 | zh_rl_D_sma20 [5-day angle] < -8.6 deg (bottom 20%) AND wl_pre_state_r20 [std from the day's picks] < -0.7845 (bottom 20%) AND pr_X_z_D_rsi14 [5-day angle] >= 3.1 deg (top 30%) |
| D | selection | D9 | ret_5 | 3 | WATCH | -9.18 | zh_rl_D_sma20 [5-day angle] < -8.6 deg (bottom 20%) AND wl_pre_state_r20 [std from the day's picks] < -0.7845 (bottom 20%) AND pn_X_rank_D_rsi14 [5-day angle] >= 3.1 deg (top 30%) |
| D | selection | D9 | ret_5 | 3 | FAIL | -9.17 | zh_rl_D_ema20 [5-day angle] < -8.5 deg (bottom 20%) AND wl_pre_state_flow20 [std from the day's picks] < -0.5396 (bottom 30%) AND ph_X_z_D_dist_from_52wh [5-day angle] >= 2.3 deg (top 30%) |
| D | selection | D5 | ret_5 | 3 | WATCH | -9.16 | sc_STAGEDXE_20260929_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND ph_X_z_D_dist_from_52wl [3-day angle] >= 3.7 deg (top 30%) AND pr_D_pdi14 [3-day angle] >= 7.9 deg (top 20%) |
| D | timing | D0 | to_d5 | 2 | FAIL | -6.19 | pn_NIFTYINFRA_close >= 5142 (top 30%) AND mk_small_up50 = 1 |
| D | timing | D0 | to_d5 | 2 | FAIL | -6.15 | pn_NIFTYINFRA_close >= 5142 (top 30%) AND mk_mid_up50 = 1 |
| D | timing | D0 | to_d5 | 2 | FAIL | -6.06 | pn_NIFTYINFRA_close >= 5142 (top 30%) AND pn_NIFTYSMLCAP250_close >= 9453 (top 30%) |
| D | timing | D0 | to_d5 | 2 | FAIL | -6.04 | pn_NIFTYINFRA_close >= 5142 (top 30%) AND wl_pre_high_stress = 0 |
| D | timing | D0 | to_d5 | 2 | FAIL | -6.04 | pn_NIFTYINFRA_close >= 5142 (top 30%) AND mk_high_stress = 0 |
| D | timing | D0 | to_d5 | 2 | FAIL | -5.87 | pn_NIFTYSMLCAP250_close >= 9453 (top 30%) AND mk_mid_up50 = 1 |
| D | timing | D0 | to_d5 | 2 | FAIL | -5.86 | pn_NIFTYSMLCAP250_close >= 9453 (top 30%) AND mk_nifty_up50 = 1 |
| D | timing | D0 | to_d5 | 2 | FAIL | -5.86 | pn_NIFTYSMLCAP250_close >= 9453 (top 30%) AND mk_small_up50 = 1 |
| D | timing | D0 | to_d5 | 2 | FAIL | -5.84 | pn_NIFTYINFRA_close >= 5142 (top 30%) AND mk_nifty_up50 = 1 |
| D | timing | D0 | to_d5 | 2 | FAIL | -5.55 | pn_NIFTYINFRA_close >= 5142 (top 30%) AND wl_pre_prev_high_stress = 0 |
| D | timing | D1 | ret_5 | 2 | FAIL | -5.53 | pn_NIFTYINFRA_close >= 5143 (top 30%) AND wl_pre_prev_high_stress = 0 |
| D | timing | D0 | to_d5 | 2 | FAIL | -5.51 | pn_NIFTYSMLCAP250_close >= 9453 (top 30%) AND pn_NIFTYMETAL_close >= 5882 (top 30%) |
| D | timing | D1 | ret_5 | 2 | FAIL | -5.51 | pn_NIFTYSMLCAP250_close >= 9454 (top 30%) AND mk_small_up50 = 1 |
| D | timing | D1 | ret_5 | 2 | FAIL | -5.47 | pn_NIFTYINFRA_close >= 5143 (top 30%) AND mk_high_stress = 0 |
| D | timing | D9 | ret_1 | 2 | FAIL | 5.46 | pn_NIFTYFMCG_close >= 4.555e+04 (top 20%) AND pn_NIFTYAUTO_close >= 1.318e+04 (top 20%) |
| D | timing | D1 | ret_5 | 2 | FAIL | -5.46 | pn_NIFTYMETAL_close >= 5883 (top 30%) AND wl_pre_prev_high_stress = 0 |
| D | timing | D9 | ret_1 | 2 | FAIL | 5.42 | pn_NIFTYFMCG_close >= 4.555e+04 (top 20%) AND sc_STAGED2_20260929_002_n >= 821 (top 30%) |
| D | timing | D9 | ret_1 | 2 | FAIL | 5.42 | pn_NIFTYFMCG_close >= 4.555e+04 (top 20%) AND sc_STAGEDC_20260929_001_n >= 821 (top 30%) |
| D | timing | D9 | ret_1 | 2 | FAIL | 5.42 | pn_NIFTYFMCG_close >= 4.555e+04 (top 20%) AND sc_STAGEDXC_20260929_001_n >= 821 (top 30%) |
| D | timing | D9 | ret_1 | 2 | FAIL | 5.42 | pn_NIFTYFMCG_close >= 4.555e+04 (top 20%) AND sc_STAGEDXE_20260929_001_n >= 821 (top 30%) |
| D | timing | D9 | ret_1 | 2 | FAIL | 5.42 | pn_NIFTYFMCG_close >= 4.555e+04 (top 20%) AND sc_STAGED_20260928_001_n >= 821 (top 30%) |
| D | timing | D9 | ret_1 | 2 | FAIL | 5.42 | mk_ad_n >= 1821 (top 20%) AND sc_STAGED2_20260929_002_n >= 821 (top 30%) |
| D | timing | D9 | ret_1 | 2 | FAIL | 5.42 | mk_ad_n >= 1821 (top 20%) AND sc_STAGED_20260928_001_n >= 821 (top 30%) |
| D | timing | D9 | ret_1 | 2 | FAIL | 5.42 | mk_ad_n >= 1821 (top 20%) AND sc_STAGEDC_20260929_001_n >= 821 (top 30%) |
| D | timing | D9 | ret_1 | 2 | FAIL | 5.42 | mk_ad_n >= 1821 (top 20%) AND sc_STAGEDXE_20260929_001_n >= 821 (top 30%) |
| ENS | selection | D6 | ret_5 | 3 | PASS | -9.32 | sc_STAGED_20260928_001_score [percentile among the day's picks] < 0.3333 (bottom 30%) AND rl_D_sma20 [5-day angle] < -2.7 deg (bottom 30%) AND pn_D_mdi14 [5-day angle] < -9.1 deg (bottom 10%) |
| ENS | selection | D5 | ret_5 | 3 | PASS | -9.31 | sc_STAGED2_20260929_002_rank [percentile among the day's picks] >= 0.8889 (top 20%) AND pr_D_dist_from_52wl [5-day angle] >= 2.7 deg (top 20%) AND sc_STAGED_20260928_001_score [5-day angle] < -14.4 deg (bottom 20%) |
| ENS | selection | D5 | ret_5 | 3 | PASS | -9.31 | sc_STAGED2_20260929_002_rank [percentile among the day's picks] >= 0.8889 (top 20%) AND pr_X_z_D_dist_from_52wl [5-day angle] >= 2.7 deg (top 20%) AND sc_STAGED_20260928_001_score [5-day angle] < -14.4 deg (bottom 20%) |
| ENS | selection | D5 | ret_5 | 3 | PASS | -9.31 | sc_STAGED2_20260929_002_rank [percentile among the day's picks] >= 0.8889 (top 20%) AND zx_X_rank_D_dist_from_52wl [5-day angle] >= 2.7 deg (top 20%) AND sc_STAGED_20260928_001_score [5-day angle] < -14.4 deg (bottom 20%) |
| ENS | selection | D5 | ret_5 | 3 | PASS | -9.31 | sc_STAGED2_20260929_002_rank [percentile among the day's picks] >= 0.8889 (top 20%) AND pr_X_rank_D_dist_from_52wl [5-day angle] >= 2.7 deg (top 20%) AND sc_STAGED_20260928_001_score [5-day angle] < -14.4 deg (bottom 20%) |
| ENS | selection | D5 | ret_5 | 3 | PASS | -9.31 | sc_STAGED2_20260929_002_rank [percentile among the day's picks] >= 0.8889 (top 20%) AND pn_X_rank_D_dist_from_52wl [5-day angle] >= 2.7 deg (top 20%) AND sc_STAGED_20260928_001_score [5-day angle] < -14.4 deg (bottom 20%) |
| ENS | selection | D6 | ret_5 | 3 | WATCH | -9.29 | sc_STAGED_20260928_001_score [percentile among the day's picks] < 0.3333 (bottom 30%) AND rl_D_sma5 [std from the day's picks] < -0.4294 (bottom 30%) AND pn_D_mdi14 [5-day angle] < -9.1 deg (bottom 10%) |
| ENS | selection | D6 | ret_5 | 3 | WATCH | -9.29 | sc_STAGED_20260928_001_score [percentile among the day's picks] < 0.3333 (bottom 30%) AND zx_rl_D_sma5 [std from the day's picks] < -0.4294 (bottom 30%) AND pn_D_mdi14 [5-day angle] < -9.1 deg (bottom 10%) |
| ENS | selection | D6 | ret_5 | 3 | PASS | -9.20 | sc_STAGED_20260928_001_score [percentile among the day's picks] < 0.3333 (bottom 30%) AND zh_D_drawdown_252 [5-day angle] >= 4.1 deg (top 30%) AND pn_D_mdi14 [5-day angle] < -9.1 deg (bottom 10%) |
| ENS | selection | D5 | ret_5 | 3 | PASS | -9.18 | sc_STAGED_20260928_001_score [std from the day's picks] < -0.7942 (bottom 20%) AND sc_STAGEDXC_20260929_001_score [5-day angle] < -17.5 deg (bottom 20%) AND sc_STAGED2_20260929_002_rank [percentile among the day's picks] >= 0.8889 (top 20%) |
| ENS | selection | D6 | ret_5 | 3 | PASS | -9.17 | sc_STAGED_20260928_001_score [percentile among the day's picks] < 0.3333 (bottom 30%) AND zh_rl_D_sma20 [5-day angle] < -6.9 deg (bottom 30%) AND pn_D_mdi14 [5-day angle] < -9.1 deg (bottom 10%) |
| ENS | selection | D6 | ret_5 | 3 | PASS | -9.15 | sc_STAGED_20260928_001_score [percentile among the day's picks] < 0.3333 (bottom 30%) AND zx_D_ema20_angle_deg [5-day angle] >= 5.7 deg (top 30%) AND pn_D_mdi14 [5-day angle] < -9.1 deg (bottom 10%) |
| ENS | selection | D6 | ret_5 | 3 | WATCH | -9.14 | sc_STAGED_20260928_001_score [percentile among the day's picks] < 0.3333 (bottom 30%) AND zx_rl_D_ema20 [5-day angle] < -14.1 deg (bottom 10%) AND pn_D_mdi14 [5-day angle] < -9.1 deg (bottom 10%) |
| ENS | selection | D6 | ret_5 | 3 | WATCH | -9.14 | sc_STAGED_20260928_001_score [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_X_z_D_ema20_angle_deg [5-day angle] >= 13.8 deg (top 10%) AND pn_D_mdi14 [5-day angle] < -9.1 deg (bottom 10%) |
| ENS | selection | D6 | ret_5 | 3 | PASS | -9.11 | sc_STAGED_20260928_001_score [percentile among the day's picks] < 0.3333 (bottom 30%) AND zx_rl_D_ema20 [5-day angle] < -5.9 deg (bottom 30%) AND pn_D_mdi14 [5-day angle] < -9.1 deg (bottom 10%) |
| ENS | selection | D6 | ret_5 | 3 | PASS | -9.10 | sc_STAGED_20260928_001_rank [percentile among the day's picks] >= 0.7778 (top 30%) AND pn_D_mdi14 [5-day angle] < -9.1 deg (bottom 10%) AND sc_STAGED_20260928_001_score [percentile among the day's picks] < 0.3333 (bottom 30%) |
| ENS | selection | D6 | ret_5 | 2 | PASS | -9.10 | sc_STAGED_20260928_001_score [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_D_mdi14 [5-day angle] < -9.1 deg (bottom 10%) |
| ENS | selection | D5 | ret_5 | 2 | PASS | -9.10 | sc_STAGED_20260928_001_score [percentile among the day's picks] < 0.2222 (bottom 20%) AND pn_X_rank_D_dist_from_52wl [5-day angle] >= 2.7 deg (top 20%) |
| ENS | selection | D5 | ret_5 | 3 | PASS | -9.10 | sc_STAGED_20260928_001_rank [percentile among the day's picks] >= 0.8889 (top 20%) AND zx_X_rank_D_dist_from_52wl [5-day angle] >= 2.7 deg (top 20%) AND sc_STAGED_20260928_001_score [percentile among the day's picks] < 0.2222 (bottom 20%) |
| ENS | selection | D5 | ret_5 | 3 | PASS | -9.10 | sc_STAGED_20260928_001_rank [percentile among the day's picks] >= 0.8889 (top 20%) AND pn_X_rank_D_dist_from_52wl [5-day angle] >= 2.7 deg (top 20%) AND sc_STAGED_20260928_001_score [percentile among the day's picks] < 0.2222 (bottom 20%) |
| ENS | selection | D5 | ret_5 | 2 | PASS | -9.10 | sc_STAGED_20260928_001_score [percentile among the day's picks] < 0.2222 (bottom 20%) AND pr_X_z_D_dist_from_52wl [5-day angle] >= 2.7 deg (top 20%) |
| ENS | selection | D5 | ret_5 | 2 | PASS | -9.10 | sc_STAGED_20260928_001_score [percentile among the day's picks] < 0.2222 (bottom 20%) AND pr_X_rank_D_dist_from_52wl [5-day angle] >= 2.7 deg (top 20%) |
| ENS | selection | D5 | ret_5 | 3 | PASS | -9.10 | sc_STAGED_20260928_001_rank [percentile among the day's picks] >= 0.8889 (top 20%) AND pr_D_dist_from_52wl [5-day angle] >= 2.7 deg (top 20%) AND sc_STAGED_20260928_001_score [percentile among the day's picks] < 0.2222 (bottom 20%) |
| ENS | selection | D5 | ret_5 | 2 | PASS | -9.10 | sc_STAGED_20260928_001_score [percentile among the day's picks] < 0.2222 (bottom 20%) AND zx_X_rank_D_dist_from_52wl [5-day angle] >= 2.7 deg (top 20%) |
| ENS | selection | D5 | ret_5 | 3 | PASS | -9.10 | sc_STAGED_20260928_001_rank [percentile among the day's picks] >= 0.8889 (top 20%) AND pr_X_z_D_dist_from_52wl [5-day angle] >= 2.7 deg (top 20%) AND sc_STAGED_20260928_001_score [percentile among the day's picks] < 0.2222 (bottom 20%) |
| ENS | timing | D1 | ret_5 | 2 | FAIL | -5.78 | pn_NIFTYINFRA_close >= 5143 (top 30%) AND wl_pre_prev_high_stress = 0 |
| ENS | timing | D1 | ret_5 | 2 | FAIL | -5.63 | pn_NIFTYINFRA_close >= 5143 (top 30%) AND mk_high_stress = 0 |
| ENS | timing | D1 | ret_5 | 2 | FAIL | -5.53 | pn_NIFTYINFRA_close >= 5143 (top 30%) AND mk_small_up50 = 1 |
| ENS | timing | D5 | ret_5 | 2 | FAIL | 5.47 | wl_pre_nifty_ret20 >= 0.04012 (top 30%) AND pn_MKT_D_adx14 >= 29.01 (top 30%) |
| ENS | timing | D5 | ret_5 | 2 | FAIL | 5.42 | wl_pre_nifty_vs_ma50 >= 0.04061 (top 30%) AND pn_NIFTYMEDIA_close < 1684 (bottom 30%) |
| ENS | timing | D0 | to_d5 | 2 | FAIL | -5.42 | pn_NIFTYSMLCAP250_close >= 9453 (top 30%) AND mk_small_up50 = 1 |
| ENS | timing | D0 | to_d5 | 2 | FAIL | -5.39 | pn_NIFTYINFRA_close >= 5143 (top 30%) AND mk_small_up50 = 1 |
| ENS | timing | D5 | ret_5 | 2 | FAIL | 5.38 | mk_nifty_vs_ma50 >= 0.0411 (top 30%) AND wl_pre_nifty_ret20 >= 0.04012 (top 30%) |
| ENS | timing | D4 | ret_5 | 2 | FAIL | 5.36 | wl_pre_nifty_vs_ma50 >= 0.04063 (top 30%) AND pn_NIFTYMEDIA_close < 1684 (bottom 30%) |
| ENS | timing | D1 | ret_5 | 2 | FAIL | -5.35 | pn_NIFTYSMLCAP250_close >= 9454 (top 30%) AND mk_small_up50 = 1 |
| ENS | timing | D0 | to_d5 | 2 | FAIL | -5.35 | pn_NIFTYINFRA_close >= 5143 (top 30%) AND mk_mid_up50 = 1 |
| ENS | timing | D6 | ret_5 | 2 | FAIL | 5.33 | mk_nifty_vs_ma50 >= 0.04113 (top 30%) AND wl_pre_nifty_ret20 >= 0.04009 (top 30%) |
| ENS | timing | D0 | to_d5 | 2 | FAIL | -5.30 | pn_NIFTYINFRA_close >= 5143 (top 30%) AND wl_pre_high_stress = 0 |
| ENS | timing | D0 | to_d5 | 2 | FAIL | -5.30 | pn_NIFTYINFRA_close >= 5143 (top 30%) AND mk_high_stress = 0 |
| ENS | timing | D1 | ret_5 | 2 | FAIL | -5.29 | pn_NIFTYMETAL_close >= 5883 (top 30%) AND wl_pre_prev_high_stress = 0 |
| ENS | timing | D0 | to_d5 | 2 | FAIL | -5.28 | pn_NIFTYINFRA_close >= 5143 (top 30%) AND mk_nifty_up50 = 1 |
| ENS | timing | D6 | ret_5 | 2 | FAIL | 5.27 | wl_pre_nifty_vs_ma50 >= 0.05321 (top 20%) AND wl_pre_nifty_ret20 >= 0.04009 (top 30%) |
| ENS | timing | D5 | ret_5 | 2 | FAIL | 5.26 | wl_pre_nifty_ret20 >= 0.04012 (top 30%) AND pn_MKT_D_adx14 >= 32.43 (top 20%) |
| ENS | timing | D1 | ret_5 | 1 | FAIL | -5.24 | pn_NIFTYINFRA_close >= 5143 (top 30%) |
| ENS | timing | D6 | ret_5 | 2 | FAIL | 5.24 | wl_pre_nifty_ret20 >= 0.04009 (top 30%) AND wl_pre_nifty_vs_ma50 >= 0.04061 (top 30%) |
| ENS | timing | D3 | ret_5 | 2 | FAIL | 5.23 | wl_pre_nifty_vs_ma50 >= 0.04067 (top 30%) AND pn_NIFTYMEDIA_close < 1684 (bottom 30%) |
| ENS | timing | D6 | ret_5 | 2 | FAIL | 5.21 | wl_pre_nifty_vs_ma50 >= 0.04061 (top 30%) AND pn_NIFTYMEDIA_close < 1684 (bottom 30%) |
| ENS | timing | D7 | ret_5 | 2 | FAIL | 5.18 | mk_nifty_vs_ma50 >= 0.04113 (top 30%) AND wl_pre_nifty_ret20 >= 0.04009 (top 30%) |
| ENS | timing | D0 | to_d5 | 2 | FAIL | -5.18 | pn_NIFTYSMLCAP250_close >= 9453 (top 30%) AND mk_mid_up50 = 1 |
| ENS | timing | D2 | ret_5 | 2 | FAIL | -5.16 | pn_NIFTYINFRA_close >= 5146 (top 30%) AND mk_high_stress = 0 |

Run: {"D": {"D0": {"rows": 15819, "forms": 6695, "conditions": 91686, "disc": 9639, "conf": 2762, "lock": 3198}, "D1": {"rows": 15819, "forms": 6715, "conditions": 91901, "disc": 9629, "conf": 2762, "lock": 3208}, "D2": {"rows": 15819, "forms": 6739, "conditions": 92107, "disc": 9619, "conf": 2762, "lock": 3218}, "D3": {"rows": 15819, "forms": 6744, "conditions": 92196, "disc": 9609, "conf": 2762, "lock": 3228}, "D4": {"rows": 15819, "forms": 6748, "conditions": 92272, "disc": 9599, "conf": 2762, "lock": 3238}, "D5": {"rows": 15819, "forms": 6749, "conditions": 92302, "disc": 9589, "conf": 2762, "lock": 3248}, "D6": {"rows": 15819, "forms": 6760, "conditions": 92413, "disc": 9579, "conf": 2762, "lock": 3258}, "D7": {"rows": 15819, "forms": 6760, "conditions": 92402, "disc": 9569, "conf": 2762, "lock": 3268}, "D8": {"rows": 15819, "forms": 6760, "conditions": 92391, "disc": 9559, "conf": 2762, "lock": 3278}, "D9": {"rows": 15819, "forms": 6760, "conditions": 92395, "disc": 9549, "conf": 2762, "lock": 3288}}, "ENS": {"D0": {"rows": 16257, "forms": 6696, "conditions": 91630, "disc": 9658, "conf": 2828, "lock": 3551}, "D1": {"rows": 16257, "forms": 6716, "conditions": 91867, "disc": 9648, "conf": 2828, "lock": 3561}, "D2": {"rows": 16257, "forms": 6739, "conditions": 92080, "disc": 9638, "conf": 2828, "lock": 3571}, "D3": {"rows": 16257, "forms": 6744, "conditions": 92175, "disc": 9628, "conf": 2828, "lock": 3581}, "D4": {"rows": 16257, "forms": 6748, "conditions": 92247, "disc": 9618, "conf": 2828, "lock": 3591}, "D5": {"rows": 16257, "forms": 6749, "conditions": 92269, "disc": 9608, "conf": 2828, "lock": 3601}, "D6": {"rows": 16257, "forms": 6760, "conditions": 92385, "disc": 9598, "conf": 2828, "lock": 3611}, "D7": {"rows": 16257, "forms": 6760, "conditions": 92361, "disc": 9588, "conf": 2828, "lock": 3621}, "D8": {"rows": 16257, "forms": 6760, "conditions": 92361, "disc": 9578, "conf": 2828, "lock": 3631}, "D9": {"rows": 16257, "forms": 6758, "conditions": 92349, "disc": 9568, "conf": 2828, "lock": 3641}}}
