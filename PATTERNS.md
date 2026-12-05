> **PROVISIONAL**: 372 of 730 outcomes finished. The noise bar comes from the finished ones only, so verdicts can still change in the final report.

# patternlab v1.5 - every journey day, every outcome

Declaration sha16 7e692a8e5c027179. Costs 35 bp in the net columns. Selection excess = the pick's outcome minus the mean of its signal day's picks; timing excess = the selected days' mean minus the other days' mean. bp = basis points; for yes/no outcomes 100 bp = 1 percentage point of probability (ignore their net column). HIGHER / LOWER = the outcome is higher / lower than for the other picks: for returns HIGHER is better; for worst lows and for touching a fall, LOWER is better. A row 'D2 close' = decided with what was known at the close of D2, judged from the D3 open. Best highs, worst lows and touches measure how far a stock swings: volatility features win there by nature (volatile stocks swing more both ways) - useful for targets and stops, not an edge by themselves. Patterns that pick exactly the same rows are counted once (aliases = how many equivalent versions were found; all of them are in patterns_all.parquet). Raw price and index levels are never features; a feature whose value mostly tracks the calendar (|Spearman| > 0.7 with the date) keeps only its within-day forms and angles.

Rule: PASS = beats the noise bar (95th percentile, over every day/outcome/engine of the run, of the best noise |t| at its depth) AND confirmation 95% CI excludes 0 in its direction AND >=75% of years with >=30 rows share its sign AND the sign survives +-1 decile on every cut and leaving out any one year. WATCH = beats the bar and the confirmation mean has its sign. Else FAIL. Lockbox (from 2025-03-05) is spent: reported only.

Noise bars (one per family and depth, over every day, outcome and engine): selection depth 1: 8.54, selection depth 2: 10.72, selection depth 3: 10.68, timing depth 1: 11.89, timing depth 2: 11.94

## D: the average pick, before any pattern (mean of the outcome, discovery + confirmation)

| outcome | D0 | D1 | D2 | D3 | D4 | D5 | D6 | D7 | D8 | D9 |
|---|---|---|---|---|---|---|---|---|---|---|
| next open -> D5 close (at D0: the frozen trade) | 126.2 | 73.0 | 32.5 | 4.4 | -17.5 |  |  |  |  |  |
| next open -> D10 close | 204.1 | 150.9 | 110.2 | 82.2 | 59.4 | 35.3 | 17.0 | 0.6 | -19.2 | -28.1 |
| close -> next open (the overnight gap: not buyable at the open) | 26.0 | 39.2 | 42.3 | 43.4 | 41.9 | 40.7 | 41.6 | 40.8 | 40.9 | 39.0 |
| close -> next close (includes the gap: not buyable at the open) | 39.2 | 35.6 | 25.7 | 22.8 | 23.5 | 16.2 | 15.7 | 18.9 | 10.3 | 9.9 |
| next session, open -> close | 14.0 | -2.8 | -15.7 | -19.6 | -17.5 | -23.5 | -25.0 | -21.0 | -29.5 | -28.1 |
| next open -> close 2 sessions later | 49.8 | 23.4 | 7.6 | 4.4 | -0.9 | -7.5 | -5.7 | -10.1 | -19.2 | -17.5 |
| next open -> close 3 sessions later | 76.8 | 47.6 | 32.5 | 21.9 | 15.6 | 12.4 | 6.0 | 0.6 | -8.1 | -3.8 |
| next open -> close 5 sessions later | 126.2 | 91.0 | 67.4 | 59.2 | 48.3 | 35.3 | 28.5 | 26.2 | 22.2 | 30.4 |
| next open -> close 10 sessions later | 204.1 | 162.0 | 134.8 | 122.9 | 118.6 | 109.5 | 102.4 | 97.8 | 91.3 | 95.8 |
| best high within 1 session vs the next open | 263.1 | 243.1 | 232.5 | 226.5 | 227.3 | 221.7 | 220.6 | 221.7 | 214.2 | 215.4 |
| best high within 2 sessions vs the next open | 401.7 | 376.9 | 360.0 | 354.9 | 351.6 | 344.7 | 342.2 | 339.2 | 330.8 | 330.3 |
| best high within 3 sessions vs the next open | 511.1 | 481.2 | 464.0 | 456.4 | 451.2 | 442.9 | 436.9 | 433.4 | 423.0 | 422.7 |
| best high within 5 sessions vs the next open | 686.7 | 654.9 | 633.7 | 623.1 | 613.5 | 600.7 | 592.9 | 586.7 | 578.9 | 583.3 |
| best high within 10 sessions vs the next open | 1020.0 | 979.8 | 949.4 | 934.2 | 924.8 | 912.5 | 904.7 | 898.4 | 886.9 | 889.9 |
| worst low within 1 session vs the next open | -225.0 | -230.8 | -236.0 | -236.7 | -235.0 | -234.4 | -235.0 | -232.8 | -235.2 | -234.5 |
| worst low within 2 sessions vs the next open | -323.1 | -330.3 | -337.2 | -338.1 | -336.3 | -338.0 | -336.9 | -334.2 | -338.2 | -336.8 |
| worst low within 3 sessions vs the next open | -396.0 | -405.3 | -413.1 | -414.8 | -413.3 | -414.2 | -412.9 | -411.7 | -416.4 | -413.2 |
| worst low within 5 sessions vs the next open | -506.9 | -520.2 | -529.5 | -531.1 | -530.2 | -532.5 | -532.9 | -531.2 | -534.5 | -529.8 |
| worst low within 10 sessions vs the next open | -701.6 | -719.0 | -730.9 | -734.8 | -735.8 | -738.0 | -736.0 | -733.4 | -736.8 | -730.8 |
| touches +2% from the next open within 1 session (yes = 1) | 44.4% | 41.7% | 39.7% | 38.9% | 39.5% | 39.1% | 39.0% | 39.2% | 37.9% | 38.0% |
| touches +3% from the next open within 1 session (yes = 1) | 31.2% | 28.4% | 26.2% | 25.9% | 26.2% | 25.0% | 25.0% | 25.4% | 24.3% | 24.4% |
| touches +4% from the next open within 1 session (yes = 1) | 21.5% | 18.9% | 17.7% | 17.0% | 17.3% | 16.0% | 16.2% | 16.4% | 15.6% | 15.8% |
| touches +5% from the next open within 1 session (yes = 1) | 14.9% | 12.9% | 12.1% | 11.2% | 11.3% | 10.6% | 10.4% | 10.4% | 9.6% | 10.2% |
| touches +10% from the next open within 1 session (yes = 1) | 3.2% | 2.7% | 2.5% | 2.2% | 2.1% | 2.0% | 1.9% | 1.9% | 1.6% | 1.6% |
| touches +2% from the next open within 5 sessions (yes = 1) | 74.2% | 72.6% | 71.1% | 70.6% | 70.8% | 70.1% | 69.9% | 69.7% | 69.5% | 69.3% |
| touches +3% from the next open within 5 sessions (yes = 1) | 64.0% | 61.9% | 60.3% | 59.9% | 59.7% | 58.5% | 58.6% | 58.4% | 58.0% | 57.7% |
| touches +4% from the next open within 5 sessions (yes = 1) | 55.5% | 53.2% | 51.4% | 51.2% | 50.6% | 49.2% | 49.3% | 49.3% | 48.7% | 48.8% |
| touches +5% from the next open within 5 sessions (yes = 1) | 47.8% | 45.4% | 44.0% | 43.5% | 42.7% | 41.3% | 41.5% | 41.1% | 40.6% | 41.0% |
| touches +10% from the next open within 5 sessions (yes = 1) | 22.9% | 21.2% | 20.5% | 20.2% | 19.8% | 19.4% | 18.5% | 18.3% | 17.6% | 18.1% |
| touches -2% from the next open within 1 session (yes = 1) | 42.7% | 44.4% | 46.1% | 45.8% | 45.7% | 45.2% | 45.8% | 45.5% | 45.9% | 45.6% |
| touches -3% from the next open within 1 session (yes = 1) | 27.4% | 28.3% | 29.5% | 29.3% | 29.1% | 29.2% | 29.2% | 28.8% | 29.3% | 28.9% |
| touches -5% from the next open within 1 session (yes = 1) | 10.7% | 10.8% | 11.1% | 11.3% | 11.1% | 11.0% | 10.8% | 10.5% | 10.9% | 10.7% |
| touches -8% from the next open within 1 session (yes = 1) | 2.3% | 2.3% | 2.4% | 2.6% | 2.4% | 2.4% | 2.5% | 2.3% | 2.2% | 2.3% |
| touches -2% from the next open within 5 sessions (yes = 1) | 68.9% | 70.9% | 71.7% | 71.9% | 71.5% | 71.6% | 72.2% | 72.2% | 72.5% | 72.2% |
| touches -3% from the next open within 5 sessions (yes = 1) | 56.2% | 58.2% | 59.3% | 59.7% | 59.7% | 59.7% | 60.0% | 59.9% | 60.5% | 59.6% |
| touches -5% from the next open within 5 sessions (yes = 1) | 38.4% | 39.3% | 40.4% | 40.6% | 40.6% | 41.0% | 41.0% | 41.1% | 41.5% | 40.9% |
| touches -8% from the next open within 5 sessions (yes = 1) | 21.0% | 21.4% | 22.0% | 22.2% | 22.2% | 22.6% | 22.8% | 22.7% | 23.0% | 22.6% |

## ENS: the average pick, before any pattern (mean of the outcome, discovery + confirmation)

| outcome | D0 |
|---|---|
| next open -> D5 close (at D0: the frozen trade) | 129.5 |
| next open -> D10 close | 212.2 |
| close -> next open (the overnight gap: not buyable at the open) | 22.3 |
| close -> next close (includes the gap: not buyable at the open) | 43.5 |
| next session, open -> close | 22.0 |
| next open -> close 2 sessions later | 53.4 |
| next open -> close 3 sessions later | 80.1 |

## Where the PASS patterns are (261 of 744 day x outcome x family units; distinct row sets)

| engine | decided at | outcome | family | PASS | WATCH | strongest PASS | t | confirmation bp |
|---|---|---|---|---|---|---|---|---|
| D | D0 | close -> next open (the overnight gap: not buyable at the open) | selection | 55 | 1 | LOWER pr_rl_low >= 0.9315 (top 10%) AND rl_D_ema100 [1-day angle] >= 6.1 deg (top 20%) | -13.55 | -159.1 |
| D | D0 | worst low within 2 sessions vs the next open | selection | 45 | 4 | HIGHER pr_D_vol_yz_20 [std from the day's picks] < -0.551 (bottom 30%) AND pr_D_vol_yz_50 < 0.4505 (bottom 30%) | 17.03 | 59.7 |
| D | D0 | touches -5% from the next open within 5 sessions (yes = 1) | selection | 43 | 12 | LOWER pn_X_z_D_atr_pct [std from the day's picks] < -0.5586 (bottom 30%) AND pn_D_n_5pct_up_252 [std from the day's picks] < -0.5909 (bottom 30%) AND pr_D_bb_bw_20 [std from the day's picks] < -0.569 (bottom 30%) | -14.18 | -1257.1 |
| D | D0 | touches -3% from the next open within 1 session (yes = 1) | selection | 42 | 1 | LOWER rl_D_resistance1 < 0.0131 (bottom 30%) AND pr_D_vol_yz_20 [std from the day's picks] < -0.551 (bottom 30%) AND pn_D_range_pct < 2.554 (bottom 30%) | -16.81 | -1019.9 |
| D | D0 | worst low within 3 sessions vs the next open | selection | 41 | 9 | HIGHER pr_D_vol_yz_20 [std from the day's picks] < -0.551 (bottom 30%) AND pn_X_rank_D_range_pct [std from the day's picks] < -0.5763 (bottom 30%) | 16.96 | 86.2 |
| D | D0 | worst low within 5 sessions vs the next open | selection | 39 | 14 | HIGHER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5248 (bottom 30%) AND pr_D_n_5pct_up_252 < 0.3699 (bottom 30%) | 16.47 | 83.6 |
| D | D0 | touches -3% from the next open within 5 sessions (yes = 1) | selection | 37 | 0 | LOWER pr_D_vol_yz_20 [std from the day's picks] < -0.551 (bottom 30%) AND pn_X_rank_D_range_pct [std from the day's picks] < -0.5763 (bottom 30%) | -12.16 | -846.9 |
| D | D0 | touches +5% from the next open within 5 sessions (yes = 1) | selection | 35 | 7 | LOWER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5248 (bottom 30%) AND pr_D_ret_5d_roll_std [std from the day's picks] < -0.5302 (bottom 30%) | -12.75 | -595.8 |
| D | D0 | touches -2% from the next open within 1 session (yes = 1) | selection | 35 | 11 | LOWER pr_X_z_D_range_pct [std from the day's picks] < -0.5763 (bottom 30%) AND js_range [yesterday] < 0.02657 (bottom 30%) | -15.87 | -1674.6 |
| D | D0 | touches -8% from the next open within 5 sessions (yes = 1) | selection | 32 | 80 | LOWER pr_D_vol_yz_50 < 0.4505 (bottom 30%) AND pr_D_vol_yz_20 [std from the day's picks] < -0.551 (bottom 30%) | -13.02 | -1178.3 |
| D | D0 | worst low within 10 sessions vs the next open | selection | 31 | 9 | HIGHER pr_D_vol_yz_20 [std from the day's picks] < -0.551 (bottom 30%) AND zx_D_n_5pct_up_60 < -0.5876 (bottom 30%) | 15.34 | 147.9 |
| D | D0 | touches +2% from the next open within 1 session (yes = 1) | selection | 30 | 8 | LOWER pn_D_vol_yz_50 [std from the day's picks] < -0.5472 (bottom 30%) AND pn_X_z_D_range_pct < -0.5363 (bottom 30%) AND pr_D_realvol_60 [std from the day's picks] < -0.498 (bottom 30%) | -13.96 | -1613.1 |
| D | D0 | touches -5% from the next open within 1 session (yes = 1) | selection | 28 | 12 | LOWER pr_rl_D_support1 >= 0.6828 (top 30%) AND zx_X_z_D_atr_pct < -0.2339 (bottom 30%) | -12.16 | -265.2 |
| D | D0 | touches +4% from the next open within 5 sessions (yes = 1) | selection | 27 | 26 | LOWER pr_D_vol_yz_20 [std from the day's picks] < -0.551 (bottom 30%) AND pn_D_realvol_60 [std from the day's picks] < -0.5256 (bottom 30%) AND wl_pre_beta_mid [std from the day's picks] < -0.5535 (bottom 30%) | -12.57 | -847.3 |
| D | D0 | worst low within 1 session vs the next open | selection | 25 | 46 | HIGHER pn_X_z_D_range_pct [std from the day's picks] < -0.5822 (bottom 30%) | 16.96 | 33.6 |
| D | D0 | touches +3% from the next open within 5 sessions (yes = 1) | selection | 24 | 27 | LOWER pn_X_z_D_atr_pct [std from the day's picks] < -0.5586 (bottom 30%) AND wl_pre_beta_mid [std from the day's picks] < -0.5535 (bottom 30%) | -11.60 | -638.4 |
| D | D0 | touches -2% from the next open within 5 sessions (yes = 1) | selection | 18 | 9 | HIGHER pr_X_z_D_atr_pct [std from the day's picks] >= 0.8285 (top 20%) | 10.29 | 354.0 |
| D | D0 | best high within 2 sessions vs the next open | selection | 16 | 30 | LOWER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5248 (bottom 30%) | -15.57 | -46.9 |
| D | D0 | touches +3% from the next open within 1 session (yes = 1) | selection | 16 | 40 | LOWER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5248 (bottom 30%) | -13.63 | -715.5 |
| D | D0 | best high within 5 sessions vs the next open | selection | 15 | 15 | LOWER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5248 (bottom 30%) | -14.55 | -64.2 |
| D | D0 | best high within 1 session vs the next open | selection | 14 | 24 | LOWER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5248 (bottom 30%) | -14.80 | -39.2 |
| D | D0 | best high within 10 sessions vs the next open | selection | 14 | 61 | LOWER pn_D_vol_yz_20 < 0.02467 (bottom 30%) AND pn_D_vol_yz_50 [std from the day's picks] < -0.5472 (bottom 30%) | -16.28 | -283.8 |
| D | D0 | best high within 3 sessions vs the next open | selection | 13 | 21 | LOWER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5248 (bottom 30%) | -15.33 | -58.7 |
| D | D0 | touches +5% from the next open within 1 session (yes = 1) | selection | 12 | 23 | LOWER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5248 (bottom 30%) | -11.03 | -341.7 |
| D | D0 | touches +4% from the next open within 1 session (yes = 1) | selection | 11 | 24 | LOWER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5248 (bottom 30%) | -12.41 | -552.4 |
| D | D0 | touches +10% from the next open within 5 sessions (yes = 1) | selection | 11 | 39 | LOWER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5248 (bottom 30%) | -10.88 | -294.3 |
| D | D0 | touches +2% from the next open within 5 sessions (yes = 1) | selection | 3 | 0 | LOWER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5248 (bottom 30%) | -9.31 | -255.4 |
| D | D1 | worst low within 10 sessions vs the next open | selection | 73 | 1 | HIGHER pr_D_vol_yz_50 [std from the day's picks] < -0.5191 (bottom 30%) AND pn_D_days_since_5pct_up [5-day angle] >= 0.6 deg AND zx_D_n_5pct_up_60 < -0.5857 (bottom 30%) | 16.12 | 144.4 |
| D | D1 | close -> next open (the overnight gap: not buyable at the open) | selection | 72 | 1 | HIGHER js_clv [percentile among the day's picks] >= 0.8889 (top 20%) AND js_ret_c0 [1-day angle] >= 36.0 deg (top 20%) | 13.92 | 87.0 |
| D | D1 | touches -8% from the next open within 5 sessions (yes = 1) | selection | 60 | 47 | LOWER zx_D_ret_5d_roll_std [std from the day's picks] < -0.5852 (bottom 30%) AND zx_D_n_5pct_up_60 < -0.5857 (bottom 30%) AND pr_D_vol_yz_20 [std from the day's picks] < -0.5593 (bottom 30%) | -14.86 | -1489.8 |
| D | D1 | touches -2% from the next open within 5 sessions (yes = 1) | selection | 51 | 2 | HIGHER pr_rl_D_prev_low < 0.2489 (bottom 30%) AND rl_D_prev_low [std from the day's picks] < -0.4139 (bottom 30%) AND pr_rl_D_support1 [std from the day's picks] < -0.662 (bottom 30%) | 11.55 | 659.1 |
| D | D1 | worst low within 1 session vs the next open | selection | 42 | 4 | HIGHER pr_rl_D_support1 [std from the day's picks] >= 0.5858 (top 30%) | 18.12 | 39.6 |
| D | D1 | touches -2% from the next open within 1 session (yes = 1) | selection | 40 | 3 | LOWER js_range [std from the day's picks] < -0.5795 (bottom 30%) AND pr_D_vol_yz_20 [std from the day's picks] < -0.5593 (bottom 30%) | -15.39 | -1209.6 |
| D | D1 | worst low within 5 sessions vs the next open | selection | 38 | 1 | HIGHER pr_D_vol_yz_50 [std from the day's picks] < -0.5191 (bottom 30%) AND pn_D_days_since_5pct_up [5-day angle] >= 0.6 deg | 15.86 | 95.2 |
| D | D1 | worst low within 3 sessions vs the next open | selection | 37 | 1 | HIGHER pr_D_vol_yz_20 [std from the day's picks] < -0.5593 (bottom 30%) AND js_range [std from the day's picks] < -0.5795 (bottom 30%) | 18.08 | 90.9 |
| D | D1 | touches -3% from the next open within 5 sessions (yes = 1) | selection | 37 | 1 | LOWER pr_D_vol_yz_20 [std from the day's picks] < -0.5593 (bottom 30%) AND pn_D_n_5pct_up_252 [std from the day's picks] < -0.5906 (bottom 30%) | -12.87 | -878.7 |
| D | D1 | touches +3% from the next open within 1 session (yes = 1) | selection | 34 | 4 | LOWER pr_D_vol_yz_50 [std from the day's picks] < -0.5191 (bottom 30%) AND pn_D_vol_yz_50 < 0.02762 (bottom 30%) AND pn_X_rank_D_atr_pct [std from the day's picks] < -0.5286 (bottom 30%) | -12.76 | -827.4 |
| D | D1 | touches -5% from the next open within 1 session (yes = 1) | selection | 33 | 10 | LOWER zx_X_rank_D_atr_pct < -0.2422 (bottom 30%) AND pn_X_rank_D_atr_pct [std from the day's picks] < -0.5286 (bottom 30%) AND pr_D_vol_yz_20 [std from the day's picks] < -0.5593 (bottom 30%) | -14.50 | -364.9 |
| D | D1 | worst low within 2 sessions vs the next open | selection | 32 | 0 | HIGHER pr_D_vol_yz_20 [std from the day's picks] < -0.5593 (bottom 30%) AND pn_D_range_pct [std from the day's picks] < -0.5822 (bottom 30%) | 18.37 | 67.7 |
| D | D1 | touches -3% from the next open within 1 session (yes = 1) | selection | 31 | 2 | LOWER js_range < 0.02788 (bottom 30%) AND pr_D_vol_yz_50 [std from the day's picks] < -0.5191 (bottom 30%) | -16.28 | -1118.3 |
| D | D1 | touches -5% from the next open within 5 sessions (yes = 1) | selection | 28 | 0 | LOWER pn_X_z_D_atr_pct [std from the day's picks] < -0.5572 (bottom 30%) AND pn_X_rank_D_realvol_20 [std from the day's picks] < -0.5451 (bottom 30%) | -15.08 | -841.6 |
| D | D1 | best high within 5 sessions vs the next open | selection | 22 | 31 | LOWER pr_D_vol_yz_20 [std from the day's picks] < -0.5593 (bottom 30%) AND pn_D_vol_yz_20 < 0.02475 (bottom 30%) | -16.32 | -101.1 |
| D | D1 | best high within 10 sessions vs the next open | selection | 20 | 56 | LOWER pn_D_vol_yz_20 < 0.02475 (bottom 30%) AND pn_D_vol_yz_50 [std from the day's picks] < -0.5481 (bottom 30%) | -16.15 | -247.1 |
| D | D1 | touches +2% from the next open within 1 session (yes = 1) | selection | 19 | 3 | LOWER pn_D_atr_pct [std from the day's picks] < -0.8268 (bottom 20%) AND pn_X_rank_D_range_pct [std from the day's picks] < -0.5789 (bottom 30%) | -13.11 | -1240.7 |
| D | D1 | best high within 1 session vs the next open | selection | 18 | 15 | LOWER pr_D_vol_yz_20 [std from the day's picks] < -0.5593 (bottom 30%) AND js_range [2 days ago] < 0.02664 (bottom 30%) AND pn_X_z_D_atr_pct [std from the day's picks] < -0.5572 (bottom 30%) | -14.22 | -43.7 |
| D | D1 | best high within 2 sessions vs the next open | selection | 17 | 40 | LOWER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5286 (bottom 30%) AND pn_D_ret_5d_roll_std < 4.834 (bottom 30%) | -14.43 | -69.3 |
| D | D1 | best high within 3 sessions vs the next open | selection | 16 | 51 | LOWER pn_D_atr_pct [std from the day's picks] < -0.5539 (bottom 30%) AND pn_D_vol_yz_20 < 0.02475 (bottom 30%) | -14.47 | -58.3 |
| D | D1 | touches +4% from the next open within 5 sessions (yes = 1) | selection | 14 | 10 | LOWER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5286 (bottom 30%) | -10.59 | -223.9 |
| D | D1 | touches +5% from the next open within 5 sessions (yes = 1) | selection | 13 | 9 | LOWER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5286 (bottom 30%) AND pr_D_ret_5d_roll_std [std from the day's picks] < -0.527 (bottom 30%) | -12.12 | -589.9 |
| D | D1 | touches +4% from the next open within 1 session (yes = 1) | selection | 8 | 30 | LOWER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5286 (bottom 30%) | -11.14 | -418.9 |
| D | D1 | touches +5% from the next open within 1 session (yes = 1) | selection | 6 | 16 | LOWER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5286 (bottom 30%) | -9.76 | -182.3 |
| D | D1 | touches +10% from the next open within 5 sessions (yes = 1) | selection | 6 | 35 | LOWER pr_D_vol_yz_20 [std from the day's picks] < -0.5593 (bottom 30%) | -9.65 | -379.5 |
| D | D1 | touches +3% from the next open within 5 sessions (yes = 1) | selection | 5 | 11 | LOWER wl_s_atr14 [std from the day's picks] < -0.8265 (bottom 20%) | -9.47 | -521.4 |
| D | D2 | close -> next open (the overnight gap: not buyable at the open) | selection | 124 | 0 | HIGHER js_ret_c0 [1-day angle] >= 26.0 deg (top 20%) AND rl_high < 0.003592 (bottom 10%) | 15.01 | 161.9 |
| D | D2 | touches -8% from the next open within 5 sessions (yes = 1) | selection | 74 | 23 | LOWER zx_D_vol_yz_50 < -0.1914 (bottom 30%) AND pr_D_ret_5d_roll_std [std from the day's picks] < -0.5317 (bottom 30%) AND pn_D_n_5pct_up_60 [5-day angle] >= 0.0 deg and < 3.7 deg | -14.73 | -1108.7 |
| D | D2 | worst low within 10 sessions vs the next open | selection | 63 | 0 | HIGHER pr_D_realvol_60 [std from the day's picks] < -0.4926 (bottom 30%) AND pn_D_n_5pct_up_60 [5-day angle] >= 0.0 deg and < 3.7 deg AND pr_D_n_5pct_up_252 [std from the day's picks] < -0.5346 (bottom 30%) | 16.56 | 65.8 |
| D | D2 | worst low within 5 sessions vs the next open | selection | 57 | 2 | HIGHER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5226 (bottom 30%) AND pn_D_days_since_5pct_up [5-day angle] >= 0.6 deg AND pr_D_vol_yz_20 [std from the day's picks] < -0.556 (bottom 30%) | 16.96 | 102.0 |
| D | D2 | touches -5% from the next open within 1 session (yes = 1) | selection | 47 | 12 | LOWER pn_X_z_D_atr_pct < -0.2197 (bottom 30%) AND pn_D_days_since_5pct_up [5-day angle] >= 0.6 deg AND pr_D_vol_yz_20 [std from the day's picks] < -0.556 (bottom 30%) | -13.70 | -720.1 |
| D | D2 | touches -5% from the next open within 5 sessions (yes = 1) | selection | 47 | 1 | LOWER pn_X_z_D_atr_pct [std from the day's picks] < -0.5666 (bottom 30%) AND pn_D_days_since_5pct_up [5-day angle] >= 0.6 deg AND pr_D_realvol_60 [std from the day's picks] < -0.4926 (bottom 30%) | -16.38 | -867.5 |
| D | D2 | touches -2% from the next open within 1 session (yes = 1) | selection | 44 | 0 | LOWER pn_X_rank_D_range_pct [std from the day's picks] < -0.5803 (bottom 30%) AND pr_D_vol_yz_20 [std from the day's picks] < -0.556 (bottom 30%) | -16.56 | -1566.2 |
| D | D2 | worst low within 1 session vs the next open | selection | 41 | 0 | HIGHER pn_X_rank_D_range_pct [std from the day's picks] < -0.5803 (bottom 30%) AND js_mfe_o1 [1-day angle] < 16.4 deg | 19.05 | 57.8 |
| D | D2 | touches -3% from the next open within 1 session (yes = 1) | selection | 41 | 0 | LOWER pn_D_vol_yz_20 [std from the day's picks] < -0.8307 (bottom 20%) AND pn_D_n_5pct_up_252 [std from the day's picks] < -0.5909 (bottom 30%) | -15.97 | -1076.6 |
| D | D2 | worst low within 3 sessions vs the next open | selection | 38 | 0 | HIGHER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5226 (bottom 30%) AND pn_D_days_since_5pct_up [5-day angle] >= 0.6 deg AND pr_D_vol_yz_20 [std from the day's picks] < -0.556 (bottom 30%) | 17.72 | 80.7 |
| D | D2 | touches -3% from the next open within 5 sessions (yes = 1) | selection | 33 | 2 | LOWER pn_D_realvol_60 [std from the day's picks] < -0.5294 (bottom 30%) AND pr_D_n_5pct_up_252 [std from the day's picks] < -0.5346 (bottom 30%) AND pr_D_vol_yz_20 [std from the day's picks] < -0.556 (bottom 30%) | -13.53 | -1003.7 |
| D | D2 | touches +2% from the next open within 1 session (yes = 1) | selection | 32 | 8 | LOWER wl_s_atr14 [percentile among the day's picks] < 0.3333 (bottom 30%) AND js_range [2 days ago] < 0.02564 (bottom 30%) AND pn_X_rank_D_atr_pct [std from the day's picks] < -0.5226 (bottom 30%) | -12.43 | -1077.8 |
| D | D2 | touches -2% from the next open within 5 sessions (yes = 1) | selection | 30 | 2 | HIGHER pr_rl_D_prev_low [std from the day's picks] < -0.685 (bottom 30%) AND rl_D_support1 [std from the day's picks] < -0.322 (bottom 30%) | 11.50 | 554.8 |
| D | D2 | worst low within 2 sessions vs the next open | selection | 29 | 2 | HIGHER pr_D_vol_yz_20 [std from the day's picks] < -0.556 (bottom 30%) AND pr_D_n_5pct_up_252 < 0.3731 (bottom 30%) | 17.49 | 83.8 |
| D | D2 | best high within 5 sessions vs the next open | selection | 24 | 67 | LOWER zx_X_rank_D_atr_pct < -1.109 (bottom 20%) | -14.13 | -25.8 |
| D | D2 | best high within 2 sessions vs the next open | selection | 20 | 39 | LOWER wl_s_atr14 < 0.03438 (bottom 30%) AND pn_D_vol_yz_50 [std from the day's picks] < -0.5471 (bottom 30%) | -14.12 | -66.5 |
| D | D2 | best high within 3 sessions vs the next open | selection | 20 | 54 | LOWER pn_D_atr_pct [std from the day's picks] < -0.5637 (bottom 30%) AND wl_s_atr14 < 0.03438 (bottom 30%) | -15.38 | -104.1 |
| D | D2 | best high within 10 sessions vs the next open | selection | 17 | 67 | LOWER pn_D_vol_yz_20 < 0.02488 (bottom 30%) AND zx_D_vol_yz_20 [std from the day's picks] < -0.5696 (bottom 30%) | -15.61 | -203.4 |
| D | D2 | best high within 1 session vs the next open | selection | 13 | 27 | LOWER pn_X_z_D_atr_pct [std from the day's picks] < -0.5666 (bottom 30%) AND wl_s_atr14 < 0.03438 (bottom 30%) | -14.43 | -42.0 |
| D | D2 | touches +3% from the next open within 1 session (yes = 1) | selection | 13 | 23 | LOWER pn_D_vol_yz_50 [std from the day's picks] < -0.5471 (bottom 30%) AND pn_D_realvol_20 < 30.22 (bottom 30%) | -12.87 | -704.1 |
| D | D2 | touches +4% from the next open within 5 sessions (yes = 1) | selection | 12 | 28 | LOWER pn_D_vol_yz_50 [std from the day's picks] < -0.5471 (bottom 30%) AND pn_X_rank_D_atr_pct [std from the day's picks] < -0.5226 (bottom 30%) | -10.90 | -767.6 |
| D | D2 | touches +10% from the next open within 5 sessions (yes = 1) | selection | 12 | 74 | LOWER wl_s_atr14 < 0.03438 (bottom 30%) AND zx_D_n_5pct_up_252 < -0.8259 (bottom 20%) | -12.50 | -160.6 |
| D | D2 | touches +5% from the next open within 5 sessions (yes = 1) | selection | 11 | 19 | LOWER zx_X_rank_D_atr_pct < -1.109 (bottom 20%) | -10.54 | -372.7 |
| D | D2 | touches +4% from the next open within 1 session (yes = 1) | selection | 10 | 38 | LOWER pn_D_vol_yz_20 [std from the day's picks] < -0.5696 (bottom 30%) | -11.07 | -336.5 |
| D | D2 | touches +5% from the next open within 1 session (yes = 1) | selection | 9 | 53 | LOWER pn_X_rank_D_atr_pct < 0.1802 (bottom 20%) | -10.02 | -104.6 |
| D | D2 | touches +3% from the next open within 5 sessions (yes = 1) | selection | 2 | 6 | LOWER pr_D_vol_yz_50 [std from the day's picks] < -0.5237 (bottom 30%) | -8.84 | -424.8 |
| D | D3 | close -> next open (the overnight gap: not buyable at the open) | selection | 138 | 2 | HIGHER js_ret_c0 [1-day angle] >= 19.5 deg (top 20%) AND pr_rl_high < 0.05233 (bottom 10%) | 15.21 | 142.7 |
| D | D3 | touches -8% from the next open within 5 sessions (yes = 1) | selection | 67 | 0 | LOWER pr_D_vol_yz_50 [std from the day's picks] < -0.5247 (bottom 30%) AND pr_D_n_5pct_up_60 [std from the day's picks] < -0.5554 (bottom 30%) AND pr_D_vol_yz_20 [std from the day's picks] < -0.5525 (bottom 30%) | -15.15 | -1021.0 |
| D | D3 | worst low within 5 sessions vs the next open | selection | 57 | 4 | HIGHER pn_D_atr_pct [std from the day's picks] < -0.5628 (bottom 30%) AND pr_D_realvol_60 [std from the day's picks] < -0.4997 (bottom 30%) AND pn_D_n_5pct_up_60 [5-day angle] >= 0.0 deg and < 3.7 deg | 16.30 | 104.5 |
| D | D3 | worst low within 10 sessions vs the next open | selection | 56 | 0 | HIGHER pr_D_realvol_60 [std from the day's picks] < -0.4997 (bottom 30%) AND pn_D_n_5pct_up_60 [5-day angle] >= 0.0 deg and < 3.7 deg AND pn_D_vol_yz_50 [percentile among the day's picks] < 0.3333 (bottom 30%) | 16.10 | 111.8 |
| D | D3 | worst low within 3 sessions vs the next open | selection | 53 | 9 | HIGHER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5359 (bottom 30%) AND pn_D_days_since_5pct_up [5-day angle] >= 0.6 deg AND js_range [yesterday] < 0.02788 (bottom 30%) | 16.40 | 87.0 |
| D | D3 | worst low within 2 sessions vs the next open | selection | 44 | 0 | HIGHER pn_D_atr_pct [std from the day's picks] < -0.5628 (bottom 30%) AND pr_D_realvol_60 [std from the day's picks] < -0.4997 (bottom 30%) AND pn_X_rank_D_range_pct [std from the day's picks] < -0.5913 (bottom 30%) | 17.82 | 83.6 |
| D | D3 | worst low within 1 session vs the next open | selection | 35 | 0 | HIGHER pr_D_vol_yz_20 [std from the day's picks] < -0.5525 (bottom 30%) AND pn_X_rank_D_atr_pct [std from the day's picks] < -0.5359 (bottom 30%) AND pn_X_rank_D_range_pct [std from the day's picks] < -0.5913 (bottom 30%) | 18.28 | 63.5 |
| D | D3 | touches -2% from the next open within 1 session (yes = 1) | selection | 35 | 0 | LOWER pn_X_rank_D_range_pct [std from the day's picks] < -0.5913 (bottom 30%) AND js_range [2 days ago] < 0.02794 (bottom 30%) | -15.34 | -2013.5 |
| D | D3 | touches -3% from the next open within 1 session (yes = 1) | selection | 35 | 10 | LOWER pn_D_atr_pct [std from the day's picks] < -0.5628 (bottom 30%) AND zx_D_vol_yz_20 < -0.349 (bottom 30%) | -16.29 | -1064.0 |
| D | D3 | touches -5% from the next open within 1 session (yes = 1) | selection | 34 | 8 | LOWER pn_D_vol_yz_50 < 0.02758 (bottom 30%) AND pn_X_rank_D_atr_pct [std from the day's picks] < -0.5359 (bottom 30%) | -14.63 | -779.2 |
| D | D3 | touches +2% from the next open within 1 session (yes = 1) | selection | 30 | 22 | LOWER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5359 (bottom 30%) AND pn_D_n_5pct_up_252 [std from the day's picks] < -0.5906 (bottom 30%) AND pr_D_n_5pct_up_60 [std from the day's picks] < -0.5554 (bottom 30%) | -12.71 | -925.6 |
| D | D3 | touches +3% from the next open within 1 session (yes = 1) | selection | 29 | 14 | LOWER pn_X_rank_D_atr_pct [std from the day's picks] < -0.8398 (bottom 20%) AND pr_D_n_5pct_up_60 [std from the day's picks] < -0.5554 (bottom 30%) | -12.22 | -778.8 |
| D | D3 | touches -3% from the next open within 5 sessions (yes = 1) | selection | 27 | 2 | LOWER wl_s_atr14 [std from the day's picks] < -0.5652 (bottom 30%) AND pn_D_realvol_60 [std from the day's picks] < -0.524 (bottom 30%) AND pn_X_rank_D_atr_pct [std from the day's picks] < -0.5359 (bottom 30%) | -12.84 | -557.9 |
| D | D3 | best high within 1 session vs the next open | selection | 23 | 10 | LOWER pn_D_atr_pct [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_D_days_since_5pct_up [5-day angle] >= 0.6 deg AND pn_X_rank_D_atr_pct [std from the day's picks] < -0.5359 (bottom 30%) | -14.44 | -47.1 |
| D | D3 | touches -2% from the next open within 5 sessions (yes = 1) | selection | 21 | 2 | LOWER pr_D_vol_yz_20 [std from the day's picks] < -0.5525 (bottom 30%) | -9.80 | -365.2 |
| D | D3 | touches -5% from the next open within 5 sessions (yes = 1) | selection | 21 | 0 | LOWER pr_D_vol_yz_20 [std from the day's picks] < -0.5525 (bottom 30%) | -15.54 | -551.3 |
| D | D3 | best high within 5 sessions vs the next open | selection | 19 | 66 | LOWER pr_D_vol_yz_50 < 0.2081 (bottom 20%) AND zx_D_n_5pct_up_252 < -0.8185 (bottom 20%) | -15.01 | -14.0 |
| D | D3 | best high within 3 sessions vs the next open | selection | 18 | 30 | LOWER pn_D_atr_pct [percentile among the day's picks] < 0.3333 (bottom 30%) AND wl_s_atr14 < 0.03445 (bottom 30%) | -15.48 | -102.7 |
| D | D3 | touches +4% from the next open within 1 session (yes = 1) | selection | 18 | 11 | LOWER pn_X_rank_D_realvol_20 < 0.335 (bottom 30%) AND wl_s_atr14 [std from the day's picks] < -0.5652 (bottom 30%) | -12.10 | -408.4 |
| D | D3 | touches +5% from the next open within 1 session (yes = 1) | selection | 17 | 17 | LOWER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5359 (bottom 30%) AND pn_D_days_since_5pct_up [5-day angle] >= 0.6 deg | -11.17 | -411.2 |
| D | D3 | best high within 2 sessions vs the next open | selection | 16 | 15 | LOWER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5359 (bottom 30%) AND wl_s_atr14 < 0.03445 (bottom 30%) | -16.11 | -65.8 |
| D | D3 | best high within 10 sessions vs the next open | selection | 16 | 68 | LOWER pn_D_amihud_20 < 0.0007557 (bottom 30%) AND pr_D_n_5pct_up_252 < 0.3742 (bottom 30%) AND pr_D_n_5pct_up_60 [std from the day's picks] < -0.5554 (bottom 30%) | -15.73 | -108.8 |
| D | D3 | touches +5% from the next open within 5 sessions (yes = 1) | selection | 14 | 44 | LOWER pn_X_rank_D_atr_pct < 0.1864 (bottom 20%) | -9.80 | -310.3 |
| D | D3 | touches +10% from the next open within 5 sessions (yes = 1) | selection | 10 | 69 | LOWER zx_D_vol_yz_20 < -0.8437 (bottom 20%) AND zx_D_n_5pct_up_252 < -0.8185 (bottom 20%) | -12.45 | -237.7 |
| D | D3 | touches +4% from the next open within 5 sessions (yes = 1) | selection | 6 | 19 | LOWER pr_D_vol_yz_50 [std from the day's picks] < -0.5247 (bottom 30%) | -9.25 | -432.4 |
| D | D3 | touches +3% from the next open within 5 sessions (yes = 1) | selection | 1 | 11 | LOWER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5359 (bottom 30%) AND pr_D_realvol_60 [std from the day's picks] < -0.4997 (bottom 30%) AND pr_D_n_5pct_up_60 [std from the day's picks] < -0.5554 (bottom 30%) | -10.70 | -390.1 |
| D | D4 | close -> next open (the overnight gap: not buyable at the open) | selection | 117 | 2 | HIGHER js_ret_c0 [1-day angle] >= 16.9 deg (top 20%) AND rl_high < 0.003651 (bottom 10%) | 14.84 | 155.4 |
| D | D4 | touches -8% from the next open within 5 sessions (yes = 1) | selection | 61 | 1 | LOWER pr_D_ret_5d_roll_std [std from the day's picks] < -0.5276 (bottom 30%) AND pn_D_n_5pct_up_60 [5-day angle] >= 0.0 deg and < 3.7 deg AND pr_D_vol_yz_20 [std from the day's picks] < -0.5429 (bottom 30%) | -14.93 | -956.4 |
| D | D4 | worst low within 5 sessions vs the next open | selection | 60 | 0 | HIGHER pr_D_realvol_60 [std from the day's picks] < -0.4972 (bottom 30%) AND pn_D_days_since_5pct_up [5-day angle] >= 0.6 deg AND pr_D_vol_yz_50 [std from the day's picks] < -0.5302 (bottom 30%) | 16.81 | 101.4 |
| D | D4 | worst low within 10 sessions vs the next open | selection | 57 | 1 | HIGHER pn_D_atr_pct [std from the day's picks] < -0.5633 (bottom 30%) AND pn_D_n_5pct_up_252 [5-day angle] >= 0.0 deg and < 1.3 deg AND pn_D_vol_yz_20 [std from the day's picks] < -0.57 (bottom 30%) | 16.96 | 126.3 |
| D | D4 | touches -5% from the next open within 5 sessions (yes = 1) | selection | 46 | 0 | LOWER pr_D_vol_yz_20 [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_D_n_5pct_up_60 [5-day angle] >= 0.0 deg and < 3.7 deg | -15.94 | -575.0 |
| D | D4 | worst low within 3 sessions vs the next open | selection | 40 | 7 | HIGHER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5312 (bottom 30%) AND rl_D_resistance1 < 0.01364 (bottom 30%) AND pr_D_vol_yz_20 [std from the day's picks] < -0.5429 (bottom 30%) | 16.08 | 73.8 |
| D | D4 | touches +2% from the next open within 1 session (yes = 1) | selection | 36 | 8 | LOWER pn_X_rank_D_range_pct < 0.3563 (bottom 30%) AND pn_D_n_5pct_up_252 [percentile among the day's picks] < 0.35 (bottom 30%) AND pr_D_n_5pct_up_60 [std from the day's picks] < -0.5622 (bottom 30%) | -13.79 | -835.6 |
| D | D4 | worst low within 2 sessions vs the next open | selection | 35 | 7 | HIGHER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5312 (bottom 30%) AND rl_D_resistance1 < 0.01364 (bottom 30%) AND pr_D_vol_yz_20 [std from the day's picks] < -0.5429 (bottom 30%) | 16.35 | 65.1 |
| D | D4 | best high within 2 sessions vs the next open | selection | 26 | 63 | LOWER wl_s_atr14 < 0.03452 (bottom 30%) AND pn_D_vol_yz_20 [std from the day's picks] < -0.57 (bottom 30%) | -15.57 | -63.8 |
| D | D4 | touches -2% from the next open within 1 session (yes = 1) | selection | 25 | 0 | LOWER pr_rl_D_support1 [std from the day's picks] >= 0.5801 (top 30%) | -14.51 | -952.7 |
| D | D4 | touches -5% from the next open within 1 session (yes = 1) | selection | 25 | 38 | LOWER pn_D_atr_pct < 3.624 (bottom 30%) AND pn_X_relvol_20 [std from the day's picks] < -0.5671 (bottom 30%) | -12.01 | -384.5 |
| D | D4 | best high within 1 session vs the next open | selection | 24 | 27 | LOWER pr_D_vol_yz_20 [std from the day's picks] < -0.5429 (bottom 30%) AND pn_D_n_5pct_up_252 < 9 (bottom 30%) AND wl_s_atr14 [std from the day's picks] < -0.5663 (bottom 30%) | -16.58 | -31.0 |
| D | D4 | worst low within 1 session vs the next open | selection | 22 | 2 | HIGHER pn_D_range_pct [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_D_vol_yz_20 [std from the day's picks] < -0.57 (bottom 30%) | 16.37 | 58.8 |
| D | D4 | touches -2% from the next open within 5 sessions (yes = 1) | selection | 22 | 0 | LOWER pr_D_vol_yz_20 [std from the day's picks] < -0.5429 (bottom 30%) | -10.89 | -376.8 |
| D | D4 | touches -3% from the next open within 5 sessions (yes = 1) | selection | 21 | 0 | LOWER pn_D_vol_yz_20 [std from the day's picks] < -0.57 (bottom 30%) | -13.64 | -476.3 |
| D | D4 | best high within 3 sessions vs the next open | selection | 20 | 55 | LOWER wl_s_atr14 < 0.03452 (bottom 30%) AND pn_X_rank_D_realvol_20 [std from the day's picks] < -0.5414 (bottom 30%) | -14.24 | -43.0 |
| D | D4 | touches -3% from the next open within 1 session (yes = 1) | selection | 19 | 6 | LOWER pr_D_vol_yz_20 [std from the day's picks] < -0.5429 (bottom 30%) AND pn_D_atr_pct [std from the day's picks] < -0.5633 (bottom 30%) | -14.26 | -1041.7 |
| D | D4 | touches +3% from the next open within 5 sessions (yes = 1) | selection | 15 | 22 | LOWER pn_D_ret_5d_roll_std [percentile among the day's picks] < 0.3333 (bottom 30%) AND js_range [yesterday] < 0.02767 (bottom 30%) AND pn_D_realvol_60 [std from the day's picks] < -0.5321 (bottom 30%) | -11.52 | -1277.5 |
| D | D4 | best high within 10 sessions vs the next open | selection | 12 | 73 | LOWER pn_D_vol_yz_20 < 0.01935 (bottom 20%) AND zx_D_n_5pct_up_252 < -0.8143 (bottom 20%) | -15.35 | -69.5 |
| D | D4 | touches +3% from the next open within 1 session (yes = 1) | selection | 11 | 30 | LOWER pn_X_rank_D_atr_pct < 0.187 (bottom 20%) | -10.96 | -118.1 |
| D | D4 | best high within 5 sessions vs the next open | selection | 10 | 70 | LOWER pn_D_vol_yz_20 < 0.01935 (bottom 20%) AND zx_D_n_5pct_up_252 < -0.8143 (bottom 20%) | -14.29 | -60.2 |
| D | D4 | touches +4% from the next open within 1 session (yes = 1) | selection | 9 | 33 | LOWER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5312 (bottom 30%) | -10.60 | -382.7 |
| D | D4 | touches +10% from the next open within 5 sessions (yes = 1) | selection | 5 | 44 | LOWER zx_D_n_5pct_up_252 < -0.8143 (bottom 20%) AND pn_D_vol_yz_20 < 0.01935 (bottom 20%) | -13.25 | -254.7 |
| D | D4 | touches +10% from the next open within 1 session (yes = 1) | selection | 4 | 7 | LOWER zx_X_z_D_atr_pct < -0.2287 (bottom 30%) AND pr_D_vol_yz_20 [std from the day's picks] < -0.5429 (bottom 30%) | -11.59 | -79.7 |
| D | D4 | touches +5% from the next open within 1 session (yes = 1) | selection | 3 | 57 | LOWER zx_D_days_since_5pct_up >= 0.447 (top 20%) | -8.95 | -405.3 |
| D | D4 | touches +4% from the next open within 5 sessions (yes = 1) | selection | 3 | 50 | LOWER pn_D_vol_yz_50 [std from the day's picks] < -0.8349 (bottom 20%) | -9.23 | -527.3 |
| D | D5 | close -> next open (the overnight gap: not buyable at the open) | selection | 84 | 0 | HIGHER js_ret_c0 [1-day angle] >= 15.5 deg (top 20%) AND pr_rl_high < 0.05395 (bottom 10%) | 14.81 | 161.7 |
| D | D5 | worst low within 2 sessions vs the next open | selection | 55 | 0 | HIGHER pn_D_atr_pct [std from the day's picks] < -0.5635 (bottom 30%) AND pn_D_n_5pct_up_252 < 9 (bottom 30%) | 17.63 | 55.8 |
| D | D5 | worst low within 5 sessions vs the next open | selection | 54 | 0 | HIGHER pr_D_realvol_60 [std from the day's picks] < -0.5015 (bottom 30%) AND pn_D_n_5pct_up_60 [5-day angle] >= 0.0 deg and < 3.7 deg AND pr_D_vol_yz_20 [std from the day's picks] < -0.5395 (bottom 30%) | 18.16 | 97.8 |
| D | D5 | touches -3% from the next open within 1 session (yes = 1) | selection | 46 | 0 | LOWER pn_D_vol_yz_20 [std from the day's picks] < -0.5717 (bottom 30%) AND js_range < 0.02759 (bottom 30%) | -16.06 | -1202.2 |
| D | D5 | touches -8% from the next open within 5 sessions (yes = 1) | selection | 45 | 0 | LOWER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5312 (bottom 30%) AND pn_D_n_5pct_up_60 [5-day angle] >= 0.0 deg and < 3.7 deg AND pn_D_realvol_60 [percentile among the day's picks] < 0.3333 (bottom 30%) | -14.55 | -868.2 |
| D | D5 | touches -5% from the next open within 1 session (yes = 1) | selection | 42 | 4 | LOWER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5312 (bottom 30%) AND zx_D_vol_yz_50 < -0.1893 (bottom 30%) AND pn_D_n_5pct_up_252 < 9 (bottom 30%) | -14.04 | -548.0 |
| D | D5 | worst low within 1 session vs the next open | selection | 40 | 0 | HIGHER pn_X_z_D_atr_pct [std from the day's picks] < -0.5655 (bottom 30%) AND pn_D_n_5pct_up_252 < 9 (bottom 30%) | 17.91 | 43.8 |
| D | D5 | worst low within 10 sessions vs the next open | selection | 38 | 7 | HIGHER pn_D_vol_yz_50 [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_D_n_5pct_up_252 [5-day angle] >= 0.0 deg and < 1.3 deg | 16.69 | 91.7 |
| D | D5 | best high within 1 session vs the next open | selection | 37 | 45 | LOWER pr_rl_D_resistance2 [std from the day's picks] < -0.5857 (bottom 30%) AND pr_D_n_5pct_up_60 < 0.3514 (bottom 30%) AND zx_rl_D_resistance1 < -0.5083 (bottom 30%) | -13.96 | -41.6 |
| D | D5 | touches -2% from the next open within 5 sessions (yes = 1) | selection | 37 | 13 | LOWER pn_D_vol_yz_50 [percentile among the day's picks] < 0.3333 (bottom 30%) AND pr_D_realvol_60 [std from the day's picks] < -0.5015 (bottom 30%) AND pn_D_vol_yz_20 [std from the day's picks] < -0.5717 (bottom 30%) | -11.87 | -434.5 |
| D | D5 | worst low within 3 sessions vs the next open | selection | 36 | 0 | HIGHER pr_D_vol_yz_20 [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_D_vol_yz_50 [percentile among the day's picks] < 0.3333 (bottom 30%) | 17.43 | 80.6 |
| D | D5 | touches -2% from the next open within 1 session (yes = 1) | selection | 36 | 0 | LOWER rl_D_support1 >= -0.01259 (top 30%) AND pr_D_vol_yz_50 [std from the day's picks] < -0.5241 (bottom 30%) | -15.64 | -1142.0 |
| D | D5 | best high within 10 sessions vs the next open | selection | 32 | 66 | LOWER pn_X_z_D_atr_pct < -0.8806 (bottom 20%) AND pr_D_realvol_60 < 0.1938 (bottom 20%) AND zx_D_n_5pct_up_252 < -0.8111 (bottom 20%) | -15.26 | -40.8 |
| D | D5 | touches -3% from the next open within 5 sessions (yes = 1) | selection | 32 | 2 | LOWER pn_D_vol_yz_20 [std from the day's picks] < -0.5717 (bottom 30%) | -14.02 | -490.6 |
| D | D5 | touches -5% from the next open within 5 sessions (yes = 1) | selection | 29 | 3 | LOWER pn_D_vol_yz_20 [percentile among the day's picks] < 0.3333 (bottom 30%) | -14.67 | -530.4 |
| D | D5 | touches +2% from the next open within 1 session (yes = 1) | selection | 28 | 39 | LOWER pr_rl_D_resistance2 [std from the day's picks] < -0.5857 (bottom 30%) AND pr_D_n_5pct_up_60 [std from the day's picks] < -0.5728 (bottom 30%) | -11.31 | -782.0 |
| D | D5 | best high within 3 sessions vs the next open | selection | 26 | 48 | LOWER pr_D_vol_yz_50 < 0.2116 (bottom 20%) AND zx_D_n_5pct_up_252 < -0.8111 (bottom 20%) | -14.09 | -32.2 |
| D | D5 | touches +3% from the next open within 1 session (yes = 1) | selection | 21 | 55 | LOWER rl_D_support1 >= -0.01017 (top 20%) AND pr_D_n_5pct_up_60 [std from the day's picks] < -0.5728 (bottom 30%) | -11.66 | -406.0 |
| D | D5 | best high within 5 sessions vs the next open | selection | 20 | 74 | LOWER pr_D_vol_yz_50 < 0.2116 (bottom 20%) AND zx_D_n_5pct_up_252 < -0.8111 (bottom 20%) | -14.72 | -31.6 |
| D | D5 | best high within 2 sessions vs the next open | selection | 19 | 61 | LOWER pr_D_vol_yz_50 < 0.2116 (bottom 20%) AND zx_D_n_5pct_up_252 < -0.8111 (bottom 20%) | -13.28 | -32.4 |
| D | D5 | touches +4% from the next open within 1 session (yes = 1) | selection | 7 | 63 | LOWER pr_D_vol_yz_50 < 0.2116 (bottom 20%) | -9.77 | -240.3 |
| D | D5 | touches +10% from the next open within 5 sessions (yes = 1) | selection | 6 | 66 | LOWER pr_D_vol_yz_20 < 0.1946 (bottom 20%) | -10.59 | -435.3 |
| D | D5 | touches +5% from the next open within 1 session (yes = 1) | selection | 3 | 30 | LOWER pr_D_vol_yz_50 < 0.2116 (bottom 20%) | -9.23 | -172.0 |
| D | D5 | touches +5% from the next open within 5 sessions (yes = 1) | selection | 2 | 36 | LOWER pr_D_vol_yz_50 < 0.2116 (bottom 20%) | -9.38 | -330.2 |
| D | D5 | touches +4% from the next open within 5 sessions (yes = 1) | selection | 1 | 29 | LOWER pr_D_vol_yz_50 < 0.2116 (bottom 20%) | -8.67 | -409.7 |
| D | D6 | close -> next open (the overnight gap: not buyable at the open) | selection | 85 | 1 | HIGHER js_ret_1 [std from the day's picks] >= 0.7739 (top 20%) AND js_up_days [1-day angle] >= 38.2 deg | 14.06 | 61.4 |
| D | D6 | worst low within 3 sessions vs the next open | selection | 49 | 1 | HIGHER pr_D_vol_yz_50 [std from the day's picks] < -0.5219 (bottom 30%) AND pn_D_days_since_5pct_up [5-day angle] >= 0.6 deg AND pn_D_n_5pct_up_252 [5-day angle] >= 0.0 deg and < 1.3 deg | 17.67 | 63.8 |
| D | D6 | worst low within 5 sessions vs the next open | selection | 48 | 2 | HIGHER pn_D_vol_yz_50 [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_D_n_5pct_up_252 [5-day angle] >= 0.0 deg and < 1.3 deg | 17.47 | 66.1 |
| D | D6 | touches -2% from the next open within 5 sessions (yes = 1) | selection | 42 | 0 | LOWER pn_D_vol_yz_20 [std from the day's picks] < -0.8385 (bottom 20%) AND pn_X_z_D_range_pct [std from the day's picks] < -0.5901 (bottom 30%) | -11.69 | -884.3 |
| D | D6 | touches -3% from the next open within 5 sessions (yes = 1) | selection | 42 | 0 | LOWER pn_X_z_D_atr_pct [std from the day's picks] < -0.5635 (bottom 30%) AND pn_X_z_D_range_pct [std from the day's picks] < -0.5901 (bottom 30%) AND pn_D_vol_yz_20 [std from the day's picks] < -0.8385 (bottom 20%) | -13.64 | -1055.8 |
| D | D6 | worst low within 2 sessions vs the next open | selection | 41 | 1 | HIGHER pn_X_z_D_atr_pct [std from the day's picks] < -0.5635 (bottom 30%) AND pn_D_n_5pct_up_252 [5-day angle] >= 0.0 deg and < 1.3 deg AND pr_D_vol_yz_20 [std from the day's picks] < -0.5416 (bottom 30%) | 17.36 | 71.5 |
| D | D6 | touches -3% from the next open within 1 session (yes = 1) | selection | 41 | 0 | LOWER pr_D_vol_yz_20 [std from the day's picks] < -0.5416 (bottom 30%) AND js_range [std from the day's picks] < -0.5801 (bottom 30%) | -16.17 | -1196.4 |
| D | D6 | touches -8% from the next open within 5 sessions (yes = 1) | selection | 41 | 4 | LOWER pr_D_ret_5d_roll_std [std from the day's picks] < -0.5161 (bottom 30%) AND zx_D_n_5pct_up_60 < -0.5726 (bottom 30%) AND pr_D_vol_yz_50 [std from the day's picks] < -0.5219 (bottom 30%) | -13.01 | -467.9 |
| D | D6 | touches -5% from the next open within 5 sessions (yes = 1) | selection | 40 | 0 | LOWER pr_D_vol_yz_50 [std from the day's picks] < -0.5219 (bottom 30%) AND js_mfe_o1 [3-day angle] < 5.4 deg AND pr_D_realvol_60 [std from the day's picks] < -0.509 (bottom 30%) | -15.26 | -731.3 |
| D | D6 | worst low within 10 sessions vs the next open | selection | 39 | 8 | HIGHER pn_D_vol_yz_50 [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_D_n_5pct_up_252 [5-day angle] >= 0.0 deg and < 1.3 deg | 16.08 | 72.9 |
| D | D6 | touches -2% from the next open within 1 session (yes = 1) | selection | 36 | 0 | LOWER pr_D_vol_yz_20 [std from the day's picks] < -0.5416 (bottom 30%) AND js_range [std from the day's picks] < -0.5801 (bottom 30%) | -15.08 | -1402.7 |
| D | D6 | worst low within 1 session vs the next open | selection | 29 | 0 | HIGHER rl_D_support1 [std from the day's picks] >= 0.5824 (top 30%) AND pn_D_vol_yz_20 [percentile among the day's picks] < 0.3333 (bottom 30%) | 16.75 | 67.3 |
| D | D6 | touches +2% from the next open within 1 session (yes = 1) | selection | 29 | 1 | LOWER zx_X_rank_D_range_pct < -0.9868 (bottom 20%) AND pn_D_n_5pct_up_60 [std from the day's picks] < -0.6166 (bottom 30%) | -12.59 | -773.6 |
| D | D6 | touches -5% from the next open within 1 session (yes = 1) | selection | 25 | 0 | LOWER pn_D_vol_yz_50 < 0.02765 (bottom 30%) AND pr_D_days_since_5pct_up [std from the day's picks] >= 0.6285 (top 30%) | -12.87 | -647.0 |
| D | D6 | best high within 1 session vs the next open | selection | 24 | 39 | LOWER pr_D_vol_yz_50 < 0.2144 (bottom 20%) AND zx_X_z_D_range_pct < -0.4958 (bottom 30%) | -14.38 | -14.4 |
| D | D6 | touches +5% from the next open within 1 session (yes = 1) | selection | 23 | 52 | LOWER pr_D_vol_yz_50 < 0.2144 (bottom 20%) AND zx_X_z_D_range_pct < -0.4958 (bottom 30%) | -12.36 | -119.9 |
| D | D6 | touches +4% from the next open within 1 session (yes = 1) | selection | 19 | 29 | LOWER pr_D_vol_yz_50 < 0.2144 (bottom 20%) AND zx_X_z_D_range_pct < -0.4958 (bottom 30%) | -11.54 | -301.4 |
| D | D6 | best high within 10 sessions vs the next open | selection | 16 | 69 | LOWER pr_D_realvol_60 < 0.1961 (bottom 20%) AND zx_D_vol_yz_20 < -0.8272 (bottom 20%) AND zx_D_n_5pct_up_252 < -0.8098 (bottom 20%) | -15.65 | -97.5 |
| D | D6 | touches +3% from the next open within 1 session (yes = 1) | selection | 16 | 29 | LOWER pn_X_rank_D_range_pct [std from the day's picks] < -0.6002 (bottom 30%) AND pr_D_n_5pct_up_252 < 0.3794 (bottom 30%) | -13.06 | -771.1 |
| D | D6 | best high within 5 sessions vs the next open | selection | 12 | 56 | LOWER pr_D_vol_yz_50 < 0.2144 (bottom 20%) AND zx_D_n_5pct_up_252 < -0.8098 (bottom 20%) | -15.06 | -28.7 |
| D | D6 | best high within 2 sessions vs the next open | selection | 9 | 63 | LOWER pr_D_vol_yz_50 < 0.2144 (bottom 20%) | -12.74 | -21.4 |
| D | D6 | best high within 3 sessions vs the next open | selection | 8 | 77 | LOWER pr_D_vol_yz_50 < 0.2144 (bottom 20%) AND zx_D_n_5pct_up_252 < -0.8098 (bottom 20%) | -14.32 | -26.9 |
| D | D6 | touches +10% from the next open within 5 sessions (yes = 1) | selection | 8 | 63 | LOWER pr_D_vol_yz_50 < 0.2144 (bottom 20%) AND pr_D_n_5pct_up_252 < 0.2378 (bottom 20%) AND pr_D_amihud_60 < 0.3387 (bottom 30%) | -15.33 | -317.4 |
| D | D6 | touches +5% from the next open within 5 sessions (yes = 1) | selection | 2 | 47 | LOWER pr_D_vol_yz_50 < 0.2144 (bottom 20%) | -9.68 | -167.0 |
| D | D6 | touches +4% from the next open within 5 sessions (yes = 1) | selection | 1 | 23 | LOWER pr_D_vol_yz_50 < 0.2144 (bottom 20%) | -8.88 | -299.6 |
| D | D7 | close -> next open (the overnight gap: not buyable at the open) | selection | 119 | 0 | HIGHER zx_rl_D_prev_close < -0.3849 (bottom 30%) AND rl_high < 0.007745 (bottom 20%) AND js_ret_c0 [1-day angle] >= 12.2 deg (top 20%) | 14.18 | 112.3 |
| D | D7 | worst low within 5 sessions vs the next open | selection | 47 | 0 | HIGHER pr_D_realvol_60 [std from the day's picks] < -0.5043 (bottom 30%) AND pn_D_days_since_5pct_up [5-day angle] >= 0.6 deg AND pn_D_vol_yz_50 [percentile among the day's picks] < 0.3333 (bottom 30%) | 17.18 | 70.5 |
| D | D7 | worst low within 3 sessions vs the next open | selection | 46 | 0 | HIGHER pn_D_realvol_60 [std from the day's picks] < -0.5327 (bottom 30%) AND pn_D_days_since_5pct_up [5-day angle] >= 0.6 deg AND pn_D_vol_yz_50 [std from the day's picks] < -0.5499 (bottom 30%) | 18.53 | 52.9 |
| D | D7 | touches +10% from the next open within 5 sessions (yes = 1) | selection | 38 | 47 | LOWER pr_D_vol_yz_50 < 0.2189 (bottom 20%) AND zx_D_n_5pct_up_252 < -0.8099 (bottom 20%) AND pr_D_amihud_60 < 0.3384 (bottom 30%) | -15.86 | -324.0 |
| D | D7 | worst low within 2 sessions vs the next open | selection | 35 | 1 | HIGHER pn_D_vol_yz_50 [std from the day's picks] < -0.5499 (bottom 30%) AND pn_D_days_since_5pct_up [5-day angle] >= 0.6 deg AND pr_D_realvol_60 [std from the day's picks] < -0.5043 (bottom 30%) | 18.05 | 46.3 |
| D | D7 | touches -5% from the next open within 5 sessions (yes = 1) | selection | 34 | 0 | LOWER pr_D_vol_yz_50 [std from the day's picks] < -0.5187 (bottom 30%) AND pr_D_realvol_60 [std from the day's picks] < -0.5043 (bottom 30%) AND js_mfe_o1 [3-day angle] < 4.0 deg | -15.73 | -905.3 |
| D | D7 | touches -2% from the next open within 1 session (yes = 1) | selection | 32 | 0 | LOWER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5264 (bottom 30%) AND pr_D_vol_yz_50 [std from the day's picks] < -0.5187 (bottom 30%) AND pr_rl_D_support1 [std from the day's picks] >= 0.5801 (top 30%) | -15.39 | -1407.5 |
| D | D7 | touches -5% from the next open within 1 session (yes = 1) | selection | 32 | 6 | LOWER rl_D_support1 [percentile among the day's picks] >= 0.7778 (top 30%) AND pr_D_realvol_60 [std from the day's picks] < -0.5043 (bottom 30%) AND pn_D_days_since_5pct_up [5-day angle] >= 0.6 deg | -14.81 | -504.0 |
| D | D7 | worst low within 10 sessions vs the next open | selection | 31 | 1 | HIGHER pr_D_realvol_60 [std from the day's picks] < -0.5043 (bottom 30%) AND pr_D_vol_yz_50 [std from the day's picks] < -0.5187 (bottom 30%) | 14.40 | 83.4 |
| D | D7 | worst low within 1 session vs the next open | selection | 25 | 0 | HIGHER rl_D_support1 [percentile among the day's picks] >= 0.7778 (top 30%) AND pn_D_vol_yz_50 [percentile among the day's picks] < 0.3333 (bottom 30%) | 18.20 | 55.9 |
| D | D7 | touches -3% from the next open within 5 sessions (yes = 1) | selection | 25 | 1 | LOWER pn_D_vol_yz_20 [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_D_vol_yz_50 [std from the day's picks] < -0.5499 (bottom 30%) | -13.28 | -553.0 |
| D | D7 | touches +2% from the next open within 1 session (yes = 1) | selection | 22 | 17 | LOWER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5264 (bottom 30%) AND pn_X_z_D_realvol_20 < -0.4384 (bottom 30%) | -12.24 | -1232.4 |
| D | D7 | touches +4% from the next open within 1 session (yes = 1) | selection | 22 | 28 | LOWER zx_D_n_5pct_up_252 < -0.8099 (bottom 20%) AND pn_D_vol_yz_50 < 0.02759 (bottom 30%) | -12.71 | -92.0 |
| D | D7 | touches -8% from the next open within 5 sessions (yes = 1) | selection | 22 | 9 | LOWER pn_X_z_D_atr_pct < -0.198 (bottom 30%) AND js_mfe_o1 [3-day angle] < 4.0 deg AND pn_D_realvol_60 [std from the day's picks] < -0.5327 (bottom 30%) | -13.54 | -510.4 |
| D | D7 | touches -3% from the next open within 1 session (yes = 1) | selection | 21 | 0 | LOWER pn_X_rank_D_range_pct [std from the day's picks] < -0.578 (bottom 30%) AND pn_D_vol_yz_50 [percentile among the day's picks] < 0.3333 (bottom 30%) | -16.24 | -810.3 |
| D | D7 | touches -2% from the next open within 5 sessions (yes = 1) | selection | 20 | 2 | LOWER pn_D_vol_yz_50 [percentile among the day's picks] < 0.3333 (bottom 30%) AND pr_rl_D_support1 [std from the day's picks] >= 0.5801 (top 30%) AND pr_D_vol_yz_20 [percentile among the day's picks] < 0.3333 (bottom 30%) | -10.81 | -691.8 |
| D | D7 | best high within 1 session vs the next open | selection | 19 | 30 | LOWER pr_D_n_5pct_up_252 < 0.2375 (bottom 20%) AND pn_D_n_5pct_up_60 [5-day angle] >= 0.0 deg and < 3.8 deg AND pn_X_rank_D_atr_pct [std from the day's picks] < -0.5264 (bottom 30%) | -15.00 | -34.9 |
| D | D7 | touches +5% from the next open within 1 session (yes = 1) | selection | 19 | 37 | LOWER zx_D_n_5pct_up_252 < -0.8099 (bottom 20%) AND pn_D_n_5pct_up_60 [5-day angle] >= 0.0 deg and < 3.8 deg AND pr_D_n_5pct_up_60 < 0.3523 (bottom 30%) | -12.57 | -287.6 |
| D | D7 | best high within 10 sessions vs the next open | selection | 17 | 61 | LOWER pn_D_vol_yz_50 < 0.021 (bottom 20%) AND pr_D_n_5pct_up_60 [std from the day's picks] < -0.568 (bottom 30%) | -15.11 | -101.5 |
| D | D7 | touches +3% from the next open within 1 session (yes = 1) | selection | 11 | 32 | LOWER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5264 (bottom 30%) | -11.68 | -678.1 |
| D | D7 | best high within 2 sessions vs the next open | selection | 10 | 52 | LOWER pn_D_vol_yz_20 < 0.02527 (bottom 30%) AND pn_D_n_5pct_up_252 [percentile among the day's picks] < 0.35 (bottom 30%) | -14.43 | -63.3 |
| D | D7 | best high within 3 sessions vs the next open | selection | 7 | 58 | LOWER pr_D_vol_yz_50 < 0.2189 (bottom 20%) AND zx_D_n_5pct_up_252 < -0.8099 (bottom 20%) | -14.84 | -9.0 |
| D | D7 | best high within 5 sessions vs the next open | selection | 6 | 53 | LOWER pr_D_vol_yz_50 < 0.2189 (bottom 20%) AND zx_D_n_5pct_up_252 < -0.8099 (bottom 20%) | -15.18 | -10.5 |
| D | D7 | touches +4% from the next open within 5 sessions (yes = 1) | selection | 4 | 22 | LOWER pn_D_vol_yz_20 [std from the day's picks] < -0.8325 (bottom 20%) | -9.42 | -443.8 |
| D | D7 | touches +3% from the next open within 5 sessions (yes = 1) | selection | 1 | 12 | LOWER pn_D_atr_pct [std from the day's picks] < -0.5609 (bottom 30%) | -8.64 | -312.6 |
| D | D7 | touches +5% from the next open within 5 sessions (yes = 1) | selection | 1 | 41 | LOWER pr_D_vol_yz_50 < 0.2189 (bottom 20%) | -10.05 | -186.2 |
| D | D7 | touches -8% from the next open within 1 session (yes = 1) | selection | 1 | 3 | LOWER pn_D_days_since_5pct_up [percentile among the day's picks] >= 0.85 (top 20%) | -9.15 | -84.3 |
| D | D8 | close -> next open (the overnight gap: not buyable at the open) | selection | 129 | 0 | HIGHER js_ret_o1 [1-day angle] >= 12.0 deg (top 20%) AND pr_rl_high < 0.05886 (bottom 10%) | 14.15 | 155.4 |
| D | D8 | touches -5% from the next open within 1 session (yes = 1) | selection | 62 | 8 | LOWER zx_D_vol_yz_20 < -0.3023 (bottom 30%) AND pr_D_n_5pct_up_252 [std from the day's picks] < -0.5345 (bottom 30%) AND pn_X_z_D_atr_pct < -0.2026 (bottom 30%) | -13.58 | -356.8 |
| D | D8 | worst low within 3 sessions vs the next open | selection | 50 | 0 | HIGHER pn_D_realvol_60 [std from the day's picks] < -0.5369 (bottom 30%) AND pn_D_days_since_5pct_up [5-day angle] >= 0.6 deg AND pr_D_vol_yz_50 [std from the day's picks] < -0.5134 (bottom 30%) | 17.52 | 71.7 |
| D | D8 | worst low within 5 sessions vs the next open | selection | 48 | 0 | HIGHER pr_D_vol_yz_50 [std from the day's picks] < -0.5134 (bottom 30%) AND pn_D_n_5pct_up_60 [5-day angle] >= 0.0 deg and < 3.8 deg AND pn_D_vol_yz_20 [percentile among the day's picks] < 0.3333 (bottom 30%) | 17.25 | 94.7 |
| D | D8 | worst low within 1 session vs the next open | selection | 45 | 3 | HIGHER pr_rl_D_support1 [std from the day's picks] >= 0.5885 (top 30%) | 16.64 | 43.8 |
| D | D8 | worst low within 2 sessions vs the next open | selection | 44 | 0 | HIGHER pr_D_vol_yz_50 [std from the day's picks] < -0.5134 (bottom 30%) AND pn_D_days_since_5pct_up [5-day angle] >= 0.6 deg AND pn_D_realvol_60 [std from the day's picks] < -0.5369 (bottom 30%) | 17.59 | 64.4 |
| D | D8 | touches -8% from the next open within 5 sessions (yes = 1) | selection | 44 | 1 | LOWER pn_X_rank_D_atr_pct [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_D_bb_bw_20 [std from the day's picks] < -0.6027 (bottom 30%) AND pn_X_z_D_atr_pct [std from the day's picks] < -0.8326 (bottom 20%) | -13.54 | -832.1 |
| D | D8 | touches -5% from the next open within 5 sessions (yes = 1) | selection | 40 | 0 | LOWER pn_D_realvol_60 [std from the day's picks] < -0.5369 (bottom 30%) AND pn_X_z_D_atr_pct [std from the day's picks] < -0.563 (bottom 30%) AND pn_D_vol_yz_20 [std from the day's picks] < -0.575 (bottom 30%) | -14.73 | -1046.1 |
| D | D8 | touches +10% from the next open within 5 sessions (yes = 1) | selection | 34 | 40 | LOWER pr_D_amihud_60 < 0.222 (bottom 20%) AND pr_D_realvol_60 < 0.1998 (bottom 20%) AND zx_D_n_5pct_up_252 < -0.8104 (bottom 20%) | -13.84 | -279.3 |
| D | D8 | worst low within 10 sessions vs the next open | selection | 33 | 0 | HIGHER pn_D_atr_pct [percentile among the day's picks] < 0.2222 (bottom 20%) AND pn_D_bb_bw_20 [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_D_vol_yz_20 [std from the day's picks] < -0.575 (bottom 30%) | 15.38 | 139.1 |
| D | D8 | touches -2% from the next open within 1 session (yes = 1) | selection | 33 | 0 | LOWER rl_D_support1 >= -0.01256 (top 30%) AND pn_D_vol_yz_50 [std from the day's picks] < -0.5464 (bottom 30%) | -14.93 | -1725.3 |
| D | D8 | touches -3% from the next open within 5 sessions (yes = 1) | selection | 28 | 2 | LOWER pn_D_vol_yz_20 [percentile among the day's picks] < 0.2222 (bottom 20%) | -13.34 | -755.9 |
| D | D8 | touches -2% from the next open within 5 sessions (yes = 1) | selection | 26 | 0 | LOWER pn_D_vol_yz_20 [percentile among the day's picks] < 0.2222 (bottom 20%) | -11.37 | -532.2 |
| D | D8 | touches -3% from the next open within 1 session (yes = 1) | selection | 25 | 3 | LOWER pr_rl_D_support1 [std from the day's picks] >= 0.5885 (top 30%) AND pn_X_z_D_range_pct [std from the day's picks] < -0.5845 (bottom 30%) | -15.79 | -892.0 |
| D | D8 | best high within 5 sessions vs the next open | selection | 20 | 54 | LOWER pn_X_z_D_atr_pct < -0.8354 (bottom 20%) AND pn_D_vol_yz_50 < 0.02112 (bottom 20%) AND pr_D_n_5pct_up_60 [std from the day's picks] < -0.5735 (bottom 30%) | -15.47 | -27.9 |
| D | D8 | best high within 10 sessions vs the next open | selection | 20 | 64 | LOWER pn_D_vol_yz_50 < 0.02112 (bottom 20%) AND pr_D_n_5pct_up_60 [std from the day's picks] < -0.5735 (bottom 30%) AND pn_X_z_D_atr_pct < -0.8354 (bottom 20%) | -15.33 | -59.9 |
| D | D8 | touches +4% from the next open within 1 session (yes = 1) | selection | 14 | 31 | LOWER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5389 (bottom 30%) AND pr_D_n_5pct_up_252 < 0.2377 (bottom 20%) | -11.62 | -563.8 |
| D | D8 | touches +2% from the next open within 1 session (yes = 1) | selection | 11 | 30 | LOWER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5389 (bottom 30%) | -11.34 | -696.6 |
| D | D8 | best high within 3 sessions vs the next open | selection | 10 | 66 | LOWER pn_D_atr_pct [std from the day's picks] < -0.56 (bottom 30%) AND pn_X_z_D_amihud_20 < -0.5408 (bottom 30%) | -13.81 | -57.9 |
| D | D8 | touches +3% from the next open within 1 session (yes = 1) | selection | 9 | 54 | LOWER pn_D_atr_pct [percentile among the day's picks] < 0.2222 (bottom 20%) | -11.99 | -477.1 |
| D | D8 | best high within 1 session vs the next open | selection | 7 | 62 | LOWER zx_D_n_5pct_up_252 < -0.8104 (bottom 20%) AND pn_D_vol_yz_50 [std from the day's picks] < -0.5464 (bottom 30%) | -13.50 | -40.1 |
| D | D8 | best high within 2 sessions vs the next open | selection | 5 | 58 | LOWER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5389 (bottom 30%) | -11.66 | -24.6 |
| D | D8 | touches +4% from the next open within 5 sessions (yes = 1) | selection | 5 | 36 | LOWER pn_D_vol_yz_50 [std from the day's picks] < -0.8371 (bottom 20%) | -9.83 | -303.1 |
| D | D8 | touches +5% from the next open within 5 sessions (yes = 1) | selection | 4 | 41 | LOWER pn_D_vol_yz_50 [std from the day's picks] < -0.5464 (bottom 30%) | -10.10 | -282.0 |
| D | D8 | touches +5% from the next open within 1 session (yes = 1) | selection | 1 | 12 | LOWER pn_X_rank_D_atr_pct [std from the day's picks] < -0.8356 (bottom 20%) | -8.81 | -202.7 |
| D | D8 | touches +3% from the next open within 5 sessions (yes = 1) | selection | 1 | 33 | LOWER pn_D_vol_yz_20 [percentile among the day's picks] < 0.2222 (bottom 20%) | -8.96 | -445.1 |
| D | D9 | close -> next open (the overnight gap: not buyable at the open) | selection | 99 | 0 | HIGHER js_ret_o1 [1-day angle] >= 10.5 deg (top 20%) AND pr_rl_high < 0.05839 (bottom 10%) | 13.48 | 129.1 |
| D | D9 | touches -5% from the next open within 1 session (yes = 1) | selection | 68 | 1 | LOWER pn_D_vol_yz_20 [std from the day's picks] < -0.8363 (bottom 20%) AND pn_D_days_since_5pct_up [5-day angle] >= 0.6 deg | -13.86 | -382.1 |
| D | D9 | touches -8% from the next open within 5 sessions (yes = 1) | selection | 50 | 2 | LOWER pn_D_realvol_20 [std from the day's picks] < -0.5719 (bottom 30%) AND pn_X_rank_D_atr_pct [std from the day's picks] < -0.5339 (bottom 30%) AND pn_D_n_5pct_up_252 [5-day angle] >= 0.0 deg and < 1.3 deg | -13.02 | -671.4 |
| D | D9 | touches +10% from the next open within 5 sessions (yes = 1) | selection | 48 | 38 | LOWER pr_D_amihud_60 < 0.3382 (bottom 30%) AND pn_X_rank_D_realvol_20 < 0.1937 (bottom 20%) | -14.91 | -494.9 |
| D | D9 | worst low within 2 sessions vs the next open | selection | 44 | 1 | HIGHER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5339 (bottom 30%) AND pn_D_n_5pct_up_60 [5-day angle] >= 0.0 deg and < 3.8 deg AND pr_D_vol_yz_20 [std from the day's picks] < -0.5526 (bottom 30%) | 16.87 | 39.0 |
| D | D9 | touches -5% from the next open within 5 sessions (yes = 1) | selection | 43 | 0 | LOWER pn_D_realvol_60 [std from the day's picks] < -0.5387 (bottom 30%) AND pn_D_realvol_20 [std from the day's picks] < -0.5719 (bottom 30%) AND pn_D_vol_yz_20 [std from the day's picks] < -0.5789 (bottom 30%) | -13.53 | -1142.8 |
| D | D9 | best high within 5 sessions vs the next open | selection | 41 | 35 | LOWER pn_X_rank_D_atr_pct < 0.2123 (bottom 20%) AND pn_D_vol_yz_50 < 0.0211 (bottom 20%) AND pr_D_n_5pct_up_60 < 0.3532 (bottom 30%) | -15.86 | -29.8 |
| D | D9 | touches -3% from the next open within 1 session (yes = 1) | selection | 41 | 0 | LOWER js_range [std from the day's picks] < -0.5753 (bottom 30%) AND pn_D_atr_pct [std from the day's picks] < -0.5628 (bottom 30%) AND pr_D_vol_yz_20 [std from the day's picks] < -0.5526 (bottom 30%) | -15.92 | -1370.2 |
| D | D9 | touches -2% from the next open within 1 session (yes = 1) | selection | 39 | 0 | LOWER pn_X_rank_D_range_pct [std from the day's picks] < -0.5877 (bottom 30%) AND pr_D_vol_yz_20 [std from the day's picks] < -0.5526 (bottom 30%) | -15.67 | -1175.8 |
| D | D9 | worst low within 10 sessions vs the next open | selection | 37 | 0 | HIGHER pn_D_vol_yz_20 [std from the day's picks] < -0.5789 (bottom 30%) AND pr_D_bb_bw_20 [std from the day's picks] < -0.5407 (bottom 30%) AND pn_X_rank_D_atr_pct [std from the day's picks] < -0.5339 (bottom 30%) | 15.94 | 120.3 |
| D | D9 | worst low within 1 session vs the next open | selection | 36 | 0 | HIGHER pr_rl_D_support1 [std from the day's picks] >= 0.5878 (top 30%) AND pr_D_vol_yz_20 [std from the day's picks] < -0.5526 (bottom 30%) | 17.29 | 56.5 |
| D | D9 | worst low within 3 sessions vs the next open | selection | 36 | 0 | HIGHER pr_D_realvol_60 [std from the day's picks] < -0.5076 (bottom 30%) AND pn_D_days_since_5pct_up [5-day angle] >= 0.6 deg AND pn_D_vol_yz_50 [std from the day's picks] < -0.5498 (bottom 30%) | 17.25 | 46.4 |
| D | D9 | worst low within 5 sessions vs the next open | selection | 34 | 0 | HIGHER pr_D_vol_yz_50 [std from the day's picks] < -0.5187 (bottom 30%) AND pn_D_n_5pct_up_60 [5-day angle] >= 0.0 deg and < 3.8 deg | 16.52 | 51.7 |
| D | D9 | touches +2% from the next open within 1 session (yes = 1) | selection | 33 | 20 | LOWER pn_D_realvol_60 [std from the day's picks] < -0.5387 (bottom 30%) AND pn_D_bb_bw_20 < 0.128 (bottom 30%) AND pn_X_rank_D_atr_pct [std from the day's picks] < -0.5339 (bottom 30%) | -12.88 | -1195.6 |
| D | D9 | best high within 1 session vs the next open | selection | 32 | 23 | LOWER pr_D_vol_yz_20 [std from the day's picks] < -0.5526 (bottom 30%) AND pn_X_rank_D_atr_pct [std from the day's picks] < -0.5339 (bottom 30%) AND pn_D_days_since_5pct_up [5-day angle] >= 0.6 deg | -16.22 | -40.6 |
| D | D9 | touches +5% from the next open within 1 session (yes = 1) | selection | 29 | 4 | LOWER pn_D_realvol_60 [percentile among the day's picks] < 0.2222 (bottom 20%) AND pr_rl_D_resistance1 [std from the day's picks] < -0.584 (bottom 30%) AND pn_D_atr_pct [percentile among the day's picks] < 0.2222 (bottom 20%) | -11.50 | -290.5 |
| D | D9 | touches -3% from the next open within 5 sessions (yes = 1) | selection | 25 | 0 | LOWER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5339 (bottom 30%) AND pn_D_vol_yz_50 [percentile among the day's picks] < 0.3333 (bottom 30%) AND pn_D_vol_yz_20 [percentile among the day's picks] < 0.2222 (bottom 20%) | -12.96 | -805.6 |
| D | D9 | best high within 10 sessions vs the next open | selection | 22 | 61 | LOWER pr_D_vol_yz_50 < 0.2234 (bottom 20%) AND pr_D_n_5pct_up_60 [std from the day's picks] < -0.5818 (bottom 30%) AND pr_D_realvol_60 < 0.2066 (bottom 20%) | -15.07 | -77.7 |
| D | D9 | touches +4% from the next open within 1 session (yes = 1) | selection | 18 | 36 | LOWER pr_D_vol_yz_20 [std from the day's picks] < -0.5526 (bottom 30%) AND pn_D_atr_pct [percentile among the day's picks] < 0.2222 (bottom 20%) | -11.45 | -553.2 |
| D | D9 | best high within 3 sessions vs the next open | selection | 15 | 38 | LOWER pr_D_vol_yz_50 < 0.2234 (bottom 20%) AND pr_D_n_5pct_up_60 [std from the day's picks] < -0.5818 (bottom 30%) | -15.24 | -35.9 |
| D | D9 | touches +3% from the next open within 1 session (yes = 1) | selection | 15 | 39 | LOWER pn_D_atr_pct [percentile among the day's picks] < 0.2222 (bottom 20%) | -12.08 | -524.7 |
| D | D9 | best high within 2 sessions vs the next open | selection | 14 | 35 | LOWER pr_D_vol_yz_50 < 0.2234 (bottom 20%) | -14.37 | -14.6 |
| D | D9 | touches -2% from the next open within 5 sessions (yes = 1) | selection | 13 | 7 | LOWER pr_D_vol_yz_20 [std from the day's picks] < -0.8403 (bottom 20%) | -9.48 | -389.1 |
| D | D9 | touches +4% from the next open within 5 sessions (yes = 1) | selection | 12 | 32 | LOWER pr_D_n_5pct_up_252 [std from the day's picks] < -0.5347 (bottom 30%) AND pn_X_z_D_amihud_20 < -0.541 (bottom 30%) AND pn_D_vol_yz_50 [std from the day's picks] < -0.5498 (bottom 30%) | -11.44 | -1346.7 |
| D | D9 | touches +5% from the next open within 5 sessions (yes = 1) | selection | 12 | 24 | LOWER pn_X_rank_D_atr_pct [std from the day's picks] < -0.5339 (bottom 30%) AND pr_D_vol_yz_20 [std from the day's picks] < -0.5526 (bottom 30%) AND pr_D_n_5pct_up_252 [std from the day's picks] < -0.5347 (bottom 30%) | -12.11 | -876.6 |
| D | D9 | touches +10% from the next open within 1 session (yes = 1) | selection | 1 | 1 | LOWER pn_D_atr_pct [percentile among the day's picks] < 0.3333 (bottom 30%) AND pr_D_amihud_60 < 0.3382 (bottom 30%) AND pn_D_amihud_60 < 0.0008426 (bottom 30%) | -11.00 | -88.7 |
| ENS | D0 | close -> next open (the overnight gap: not buyable at the open) | selection | 50 | 3 | LOWER pr_rl_low >= 0.9321 (top 10%) AND rl_D_ema100 [1-day angle] >= 6.5 deg (top 20%) | -13.83 | -156.4 |

## PASS - returns (1072 distinct; strongest 40 shown)

**D | D3 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: js_ret_c0 [1-day angle] >= 19.5 deg (top 20%) AND pr_rl_high < 0.05233 (bottom 10%) - t 15.21 (bar 10.72, FDR 0.00) (+1 identical: the same rows through equivalent features)
- discovery: 524 rows, 355 days, excess 177.0 bp (day-mean 181.3, 95% CI 159.0 to 202.0), net 234.5 bp
- confirmation: 235 rows, excess 142.7 bp (95% CI 107.4 to 163.1), net 200.9 bp
- lockbox (spent, report only): 111 rows, excess 157.2 bp, net 153.3 bp
- years {"2020": 226.7, "2021": 177.1, "2022": 151.2, "2023": 126.2, "2024": 148.5} | jitter [150.8, 205.1, 121.9] | leave-one-year-out worst 152.4 bp

**D | D3 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: js_ret_c0 [1-day angle] >= 19.5 deg (top 20%) AND rl_high < 0.003705 (bottom 10%) - t 15.20 (bar 10.72, FDR 0.00)
- discovery: 524 rows, 349 days, excess 176.9 bp (day-mean 182.8, 95% CI 158.4 to 205.5), net 236.7 bp
- confirmation: 238 rows, excess 139.6 bp (95% CI 108.3 to 164.5), net 199.7 bp
- lockbox (spent, report only): 124 rows, excess 136.0 bp, net 153.5 bp
- years {"2020": 235.1, "2021": 182.2, "2022": 150.8, "2023": 109.4, "2024": 145.9} | jitter [147.8, 202.9, 121.3] | leave-one-year-out worst 149.9 bp

**D | D3 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: js_ret_o1 [1-day angle] >= 20.0 deg (top 20%) AND rl_high < 0.003705 (bottom 10%) - t 15.19 (bar 10.72, FDR 0.00)
- discovery: 525 rows, 349 days, excess 176.5 bp (day-mean 182.1, 95% CI 157.8 to 204.5), net 236.2 bp
- confirmation: 238 rows, excess 139.6 bp (95% CI 108.3 to 164.5), net 199.7 bp
- lockbox (spent, report only): 124 rows, excess 136.0 bp, net 153.5 bp
- years {"2020": 235.1, "2021": 180.8, "2022": 150.8, "2023": 109.4, "2024": 145.9} | jitter [147.6, 203.6, 121.1] | leave-one-year-out worst 149.5 bp

**D | D3 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: rl_D_sma50 [1-day angle] < -2.5 deg (bottom 30%) AND pr_rl_high < 0.05233 (bottom 10%) - t 15.10 (bar 10.72, FDR 0.00)
- discovery: 606 rows, 411 days, excess 152.9 bp (day-mean 152.8, 95% CI 127.3 to 177.2), net 202.4 bp
- confirmation: 251 rows, excess 135.9 bp (95% CI 104.6 to 155.3), net 192.5 bp
- lockbox (spent, report only): 130 rows, excess 133.2 bp, net 126.2 bp
- years {"2020": 213.2, "2021": 158.6, "2022": 143.2, "2023": 70.7, "2024": 141.7} | jitter [125.0, 173.1, 123.9, 90.3] | leave-one-year-out worst 133.6 bp

**D | D3 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: rl_D_sma50 [1-day angle] < -2.5 deg (bottom 30%) AND rl_high < 0.003705 (bottom 10%) - t 15.10 (bar 10.72, FDR 0.00)
- discovery: 611 rows, 407 days, excess 151.6 bp (day-mean 152.4, 95% CI 126.0 to 177.0), net 202.7 bp
- confirmation: 254 rows, excess 132.4 bp (95% CI 101.2 to 154.5), net 192.4 bp
- lockbox (spent, report only): 147 rows, excess 113.4 bp, net 127.6 bp
- years {"2020": 223.7, "2021": 166.5, "2022": 141.5, "2023": 61.7, "2024": 138.1} | jitter [125.0, 172.8, 120.2, 88.8] | leave-one-year-out worst 130.0 bp

**D | D3 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 3**: rl_D_sma50 [1-day angle] < -2.5 deg (bottom 30%) AND rl_high < 0.007613 (bottom 20%) AND pr_rl_high < 0.05233 (bottom 10%) - t 15.08 (bar 10.68, FDR 0.00)
- discovery: 603 rows, 408 days, excess 153.5 bp (day-mean 153.6, 95% CI 128.5 to 177.0), net 203.0 bp
- confirmation: 249 rows, excess 136.8 bp (95% CI 104.3 to 156.8), net 194.5 bp
- lockbox (spent, report only): 129 rows, excess 134.3 bp, net 129.7 bp
- years {"2020": 216.6, "2021": 158.6, "2022": 143.2, "2023": 70.7, "2024": 142.2} | jitter [125.8, 173.7, 124.2, 163.5, 153.2, 102.6] | leave-one-year-out worst 134.0 bp

**D | D3 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: rl_D_ema100 [1-day angle] < -1.9 deg (bottom 30%) AND rl_high < 0.003705 (bottom 10%) - t 15.07 (bar 10.72, FDR 0.00)
- discovery: 620 rows, 414 days, excess 148.8 bp (day-mean 149.2, 95% CI 123.4 to 173.6), net 199.0 bp
- confirmation: 255 rows, excess 128.7 bp (95% CI 96.5 to 153.0), net 188.2 bp
- lockbox (spent, report only): 147 rows, excess 113.6 bp, net 127.9 bp
- years {"2020": 217.8, "2021": 166.4, "2022": 140.2, "2023": 60.0, "2024": 134.0} | jitter [117.8, 173.4, 120.0, 86.0] | leave-one-year-out worst 127.8 bp

**D | D3 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: rl_D_ema50 [1-day angle] < -3.0 deg (bottom 30%) AND rl_high < 0.003705 (bottom 10%) - t 15.07 (bar 10.72, FDR 0.00)
- discovery: 607 rows, 409 days, excess 151.7 bp (day-mean 152.0, 95% CI 126.6 to 176.1), net 203.0 bp
- confirmation: 255 rows, excess 128.7 bp (95% CI 96.5 to 153.0), net 188.2 bp
- lockbox (spent, report only): 147 rows, excess 113.7 bp, net 127.7 bp
- years {"2020": 220.9, "2021": 165.8, "2022": 140.8, "2023": 64.8, "2024": 134.0} | jitter [115.9, 175.7, 121.7, 88.7] | leave-one-year-out worst 129.3 bp

**D | D3 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: js_ret_c0 [1-day angle] >= 19.5 deg (top 20%) AND zx_rl_high < -1.121 (bottom 10%) - t 15.05 (bar 10.72, FDR 0.00)
- discovery: 519 rows, 346 days, excess 174.5 bp (day-mean 179.6, 95% CI 159.2 to 199.5), net 232.0 bp
- confirmation: 208 rows, excess 152.6 bp (95% CI 112.1 to 175.0), net 208.3 bp
- lockbox (spent, report only): 82 rows, excess 159.1 bp, net 148.1 bp
- years {"2020": 202.5, "2021": 173.1, "2022": 156.8, "2023": 144.7, "2024": 156.9} | jitter [148.7, 202.1, 123.5] | leave-one-year-out worst 158.9 bp

**D | D3 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: js_ret_o1 [1-day angle] >= 20.0 deg (top 20%) AND zx_rl_high < -1.121 (bottom 10%) - t 15.05 (bar 10.72, FDR 0.00)
- discovery: 520 rows, 347 days, excess 174.1 bp (day-mean 179.1, 95% CI 158.2 to 199.1), net 231.8 bp
- confirmation: 208 rows, excess 152.6 bp (95% CI 112.1 to 175.0), net 208.3 bp
- lockbox (spent, report only): 82 rows, excess 159.1 bp, net 148.1 bp
- years {"2020": 202.5, "2021": 172.0, "2022": 156.8, "2023": 144.7, "2024": 156.9} | jitter [148.6, 202.8, 123.1] | leave-one-year-out worst 158.6 bp

**D | D3 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: rl_D_ema50 [1-day angle] < -3.0 deg (bottom 30%) AND pr_rl_high < 0.05233 (bottom 10%) - t 15.04 (bar 10.72, FDR 0.00)
- discovery: 603 rows, 412 days, excess 152.4 bp (day-mean 152.2, 95% CI 127.4 to 176.1), net 201.7 bp
- confirmation: 252 rows, excess 132.2 bp (95% CI 99.8 to 153.8), net 188.2 bp
- lockbox (spent, report only): 128 rows, excess 135.3 bp, net 128.9 bp
- years {"2020": 210.4, "2021": 156.1, "2022": 142.5, "2023": 74.8, "2024": 137.6} | jitter [114.8, 176.7, 125.1, 90.3] | leave-one-year-out worst 132.5 bp

**D | D3 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: rl_D_sma200 [1-day angle] < -1.1 deg (bottom 30%) AND pr_rl_high < 0.05233 (bottom 10%) - t 15.03 (bar 10.72, FDR 0.00)
- discovery: 627 rows, 429 days, excess 147.2 bp (day-mean 145.5, 95% CI 121.6 to 169.4), net 193.6 bp
- confirmation: 251 rows, excess 136.1 bp (95% CI 105.1 to 154.6), net 192.5 bp
- lockbox (spent, report only): 132 rows, excess 129.5 bp, net 121.1 bp
- years {"2020": 201.2, "2021": 159.0, "2022": 140.8, "2023": 63.6, "2024": 141.3} | jitter [114.4, 172.5, 122.8, 85.2] | leave-one-year-out worst 131.1 bp

**D | D3 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 3**: rl_D_ema50 [1-day angle] < -3.0 deg (bottom 30%) AND rl_high < 0.007613 (bottom 20%) AND pr_rl_high < 0.05233 (bottom 10%) - t 15.02 (bar 10.68, FDR 0.00)
- discovery: 600 rows, 409 days, excess 152.9 bp (day-mean 153.1, 95% CI 128.4 to 176.1), net 202.3 bp
- confirmation: 250 rows, excess 133.1 bp (95% CI 99.5 to 155.3), net 190.1 bp
- lockbox (spent, report only): 127 rows, excess 136.5 bp, net 132.4 bp
- years {"2020": 213.9, "2021": 156.1, "2022": 142.5, "2023": 74.8, "2024": 138.1} | jitter [115.5, 177.4, 125.5, 163.2, 152.7, 102.6] | leave-one-year-out worst 132.8 bp

**D | D3 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: rl_D_ema100 [1-day angle] < -1.9 deg (bottom 30%) AND pr_rl_high < 0.05233 (bottom 10%) - t 15.02 (bar 10.72, FDR 0.00)
- discovery: 612 rows, 416 days, excess 150.2 bp (day-mean 149.2, 95% CI 124.1 to 172.6), net 198.8 bp
- confirmation: 252 rows, excess 132.2 bp (95% CI 99.8 to 153.8), net 188.2 bp
- lockbox (spent, report only): 129 rows, excess 134.1 bp, net 124.5 bp
- years {"2020": 207.6, "2021": 157.3, "2022": 141.9, "2023": 69.2, "2024": 137.6} | jitter [117.8, 173.5, 123.1, 88.2] | leave-one-year-out worst 131.4 bp

**D | D3 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 3**: rl_D_sma200 [1-day angle] < -1.1 deg (bottom 30%) AND rl_high < 0.007613 (bottom 20%) AND pr_rl_high < 0.05233 (bottom 10%) - t 15.02 (bar 10.68, FDR 0.00)
- discovery: 624 rows, 426 days, excess 147.7 bp (day-mean 146.2, 95% CI 122.1 to 169.1), net 194.1 bp
- confirmation: 249 rows, excess 137.0 bp (95% CI 105.2 to 155.7), net 194.5 bp
- lockbox (spent, report only): 131 rows, excess 130.6 bp, net 124.4 bp
- years {"2020": 204.3, "2021": 159.0, "2022": 140.8, "2023": 63.6, "2024": 141.9} | jitter [115.0, 173.2, 123.1, 156.8, 147.4, 96.1] | leave-one-year-out worst 131.5 bp

**D | D3 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: rl_D_sma200 [1-day angle] < -1.1 deg (bottom 30%) AND rl_high < 0.003705 (bottom 10%) - t 15.01 (bar 10.72, FDR 0.00)
- discovery: 639 rows, 427 days, excess 144.2 bp (day-mean 145.2, 95% CI 119.2 to 168.7), net 191.4 bp
- confirmation: 255 rows, excess 132.9 bp (95% CI 102.5 to 154.8), net 192.3 bp
- lockbox (spent, report only): 149 rows, excess 111.9 bp, net 126.3 bp
- years {"2020": 211.6, "2021": 166.5, "2022": 139.1, "2023": 53.2, "2024": 138.0} | jitter [112.4, 171.6, 119.2, 83.1] | leave-one-year-out worst 126.4 bp

**D | D2 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: js_ret_c0 [1-day angle] >= 26.0 deg (top 20%) AND rl_high < 0.003592 (bottom 10%) - t 15.01 (bar 10.72, FDR 0.00) (+1 identical: the same rows through equivalent features)
- discovery: 526 rows, 345 days, excess 170.5 bp (day-mean 175.0, 95% CI 151.7 to 198.1), net 221.3 bp
- confirmation: 230 rows, excess 161.9 bp (95% CI 144.2 to 180.6), net 225.6 bp
- lockbox (spent, report only): 121 rows, excess 126.5 bp, net 131.7 bp
- years {"2020": 202.6, "2021": 192.6, "2022": 142.4, "2023": 111.1, "2024": 165.5} | jitter [146.9, 196.2, 108.3, 121.5] | leave-one-year-out worst 159.7 bp

**D | D3 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 3**: rl_D_ema100 [1-day angle] < -1.9 deg (bottom 30%) AND rl_high < 0.007613 (bottom 20%) AND pr_rl_high < 0.05233 (bottom 10%) - t 15.00 (bar 10.68, FDR 0.00)
- discovery: 609 rows, 413 days, excess 150.7 bp (day-mean 150.0, 95% CI 124.9 to 173.3), net 199.3 bp
- confirmation: 250 rows, excess 133.1 bp (95% CI 99.5 to 155.3), net 190.1 bp
- lockbox (spent, report only): 128 rows, excess 135.2 bp, net 128.0 bp
- years {"2020": 210.9, "2021": 157.3, "2022": 141.9, "2023": 69.2, "2024": 138.1} | jitter [118.5, 174.2, 123.7, 160.5, 150.5, 99.8] | leave-one-year-out worst 131.7 bp

**D | D3 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: pn_D_ema20_angle_deg [1-day angle] >= 12.8 deg (top 20%) AND rl_high < 0.003705 (bottom 10%) - t 14.99 (bar 10.72, FDR 0.00)
- discovery: 515 rows, 345 days, excess 176.0 bp (day-mean 182.6, 95% CI 158.8 to 205.5), net 236.9 bp
- confirmation: 242 rows, excess 139.2 bp (95% CI 108.5 to 164.4), net 199.2 bp
- lockbox (spent, report only): 121 rows, excess 137.4 bp, net 155.0 bp
- years {"2020": 235.2, "2021": 176.3, "2022": 151.8, "2023": 111.6, "2024": 145.3} | jitter [150.7, 189.8, 143.5, 120.8] | leave-one-year-out worst 148.6 bp

**D | D2 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: js_ret_c0 [1-day angle] >= 26.0 deg (top 20%) AND zx_rl_high < -1.139 (bottom 10%) - t 14.97 (bar 10.72, FDR 0.00) (+1 identical: the same rows through equivalent features)
- discovery: 517 rows, 344 days, excess 169.4 bp (day-mean 174.1, 95% CI 151.2 to 196.3), net 219.6 bp
- confirmation: 197 rows, excess 168.2 bp (95% CI 149.1 to 186.2), net 228.3 bp
- lockbox (spent, report only): 83 rows, excess 117.6 bp, net 91.9 bp
- years {"2020": 194.6, "2021": 179.8, "2022": 138.1, "2023": 148.7, "2024": 166.6} | jitter [149.7, 195.8, 121.5] | leave-one-year-out worst 162.3 bp

**D | D3 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: pn_D_ema20_angle_deg [1-day angle] >= 12.8 deg (top 20%) AND pr_rl_high < 0.05233 (bottom 10%) - t 14.96 (bar 10.72, FDR 0.00)
- discovery: 511 rows, 350 days, excess 176.8 bp (day-mean 181.1, 95% CI 159.3 to 202.7), net 236.0 bp
- confirmation: 239 rows, excess 143.3 bp (95% CI 111.3 to 163.8), net 201.0 bp
- lockbox (spent, report only): 109 rows, excess 156.3 bp, net 151.6 bp
- years {"2020": 226.0, "2021": 174.2, "2022": 153.2, "2023": 127.6, "2024": 149.0} | jitter [152.1, 191.8, 141.4, 120.8] | leave-one-year-out worst 152.2 bp

**D | D3 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 3**: pn_D_ema20_angle_deg [1-day angle] >= 12.8 deg (top 20%) AND rl_high < 0.007613 (bottom 20%) AND pr_rl_high < 0.05233 (bottom 10%) - t 14.96 (bar 10.68, FDR 0.00)
- discovery: 511 rows, 350 days, excess 176.8 bp (day-mean 181.1, 95% CI 159.3 to 202.7), net 236.0 bp
- confirmation: 238 rows, excess 143.8 bp (95% CI 112.8 to 164.1), net 202.2 bp
- lockbox (spent, report only): 108 rows, excess 157.8 bp, net 156.0 bp
- years {"2020": 226.0, "2021": 174.2, "2022": 153.2, "2023": 127.6, "2024": 149.0} | jitter [152.7, 191.8, 141.4, 184.2, 176.8, 135.2] | leave-one-year-out worst 152.4 bp

**D | D3 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: rl_D_sma50 [1-day angle] < -2.5 deg (bottom 30%) AND zx_rl_high < -1.121 (bottom 10%) - t 14.96 (bar 10.72, FDR 0.00)
- discovery: 600 rows, 398 days, excess 150.5 bp (day-mean 152.4, 95% CI 128.6 to 175.8), net 199.3 bp
- confirmation: 226 rows, excess 143.0 bp (95% CI 106.6 to 164.6), net 194.7 bp
- lockbox (spent, report only): 95 rows, excess 136.8 bp, net 123.1 bp
- years {"2020": 191.4, "2021": 151.3, "2022": 150.2, "2023": 77.2, "2024": 147.7} | jitter [121.5, 173.1, 126.6, 92.5] | leave-one-year-out worst 137.6 bp

**D | D3 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: rl_D_ema50 [1-day angle] < -3.0 deg (bottom 30%) AND zx_rl_high < -1.121 (bottom 10%) - t 14.94 (bar 10.72, FDR 0.00)
- discovery: 595 rows, 398 days, excess 151.3 bp (day-mean 153.7, 95% CI 130.4 to 176.3), net 199.9 bp
- confirmation: 227 rows, excess 138.9 bp (95% CI 94.9 to 159.7), net 190.0 bp
- lockbox (spent, report only): 93 rows, excess 139.8 bp, net 126.7 bp
- years {"2020": 191.3, "2021": 150.0, "2022": 149.4, "2023": 83.1, "2024": 143.3} | jitter [113.7, 175.6, 128.3, 92.3] | leave-one-year-out worst 136.9 bp

**D | D3 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: rl_D_ema100 [1-day angle] < -1.9 deg (bottom 30%) AND zx_rl_high < -1.121 (bottom 10%) - t 14.92 (bar 10.72, FDR 0.00)
- discovery: 603 rows, 402 days, excess 149.3 bp (day-mean 151.1, 95% CI 127.2 to 174.1), net 197.4 bp
- confirmation: 226 rows, excess 139.3 bp (95% CI 94.9 to 160.9), net 191.0 bp
- lockbox (spent, report only): 95 rows, excess 136.7 bp, net 119.0 bp
- years {"2020": 190.2, "2021": 151.2, "2022": 149.4, "2023": 75.1, "2024": 143.8} | jitter [116.4, 174.2, 126.3, 90.4] | leave-one-year-out worst 135.7 bp

**D | D2 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: rl_D_ema50 [1-day angle] < -3.3 deg (bottom 30%) AND rl_high < 0.003592 (bottom 10%) - t 14.90 (bar 10.72, FDR 0.00)
- discovery: 597 rows, 391 days, excess 149.6 bp (day-mean 152.2, 95% CI 128.2 to 176.2), net 193.2 bp
- confirmation: 244 rows, excess 150.8 bp (95% CI 132.3 to 169.9), net 215.0 bp
- lockbox (spent, report only): 142 rows, excess 109.1 bp, net 114.3 bp
- years {"2020": 185.3, "2021": 185.3, "2022": 127.5, "2023": 71.9, "2024": 154.4} | jitter [123.2, 166.2, 120.3, 89.6] | leave-one-year-out worst 141.1 bp

**D | D2 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: pn_D_ema20_angle_deg [1-day angle] >= 7.2 deg (top 30%) AND zx_rl_high < -1.139 (bottom 10%) - t 14.90 (bar 10.72, FDR 0.00)
- discovery: 570 rows, 375 days, excess 153.4 bp (day-mean 157.9, 95% CI 135.8 to 181.2), net 197.5 bp
- confirmation: 210 rows, excess 159.5 bp (95% CI 136.7 to 174.4), net 218.3 bp
- lockbox (spent, report only): 91 rows, excess 104.3 bp, net 79.1 bp
- years {"2020": 175.2, "2021": 167.1, "2022": 133.1, "2023": 108.3, "2024": 158.5} | jitter [130.2, 169.7, 112.7, 91.5] | leave-one-year-out worst 149.7 bp

**D | D3 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: rl_D_ema20 [1-day angle] < -6.0 deg (bottom 30%) AND rl_high < 0.003705 (bottom 10%) - t 14.89 (bar 10.72, FDR 0.00)
- discovery: 598 rows, 405 days, excess 151.2 bp (day-mean 153.0, 95% CI 129.3 to 176.1), net 203.2 bp
- confirmation: 254 rows, excess 131.0 bp (95% CI 98.3 to 151.1), net 191.4 bp
- lockbox (spent, report only): 145 rows, excess 115.4 bp, net 129.6 bp
- years {"2020": 219.7, "2021": 161.9, "2022": 140.2, "2023": 65.9, "2024": 136.6} | jitter [116.7, 176.8, 126.3, 89.8] | leave-one-year-out worst 129.8 bp

**D | D3 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: rl_D_sma200 [1-day angle] < -1.1 deg (bottom 30%) AND zx_rl_high < -1.121 (bottom 10%) - t 14.89 (bar 10.72, FDR 0.00)
- discovery: 613 rows, 411 days, excess 146.6 bp (day-mean 147.5, 95% CI 123.1 to 171.3), net 193.0 bp
- confirmation: 224 rows, excess 143.4 bp (95% CI 107.6 to 163.8), net 195.7 bp
- lockbox (spent, report only): 97 rows, excess 133.0 bp, net 114.3 bp
- years {"2020": 184.9, "2021": 151.3, "2022": 148.1, "2023": 70.9, "2024": 147.5} | jitter [114.8, 172.1, 125.4, 87.5] | leave-one-year-out worst 135.8 bp

**D | D2 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: rl_D_ema50 [1-day angle] < -3.3 deg (bottom 30%) AND zx_rl_high < -1.139 (bottom 10%) - t 14.88 (bar 10.72, FDR 0.00)
- discovery: 574 rows, 377 days, excess 152.2 bp (day-mean 156.7, 95% CI 133.9 to 180.2), net 196.2 bp
- confirmation: 210 rows, excess 160.0 bp (95% CI 136.3 to 174.4), net 218.8 bp
- lockbox (spent, report only): 89 rows, excess 108.3 bp, net 86.2 bp
- years {"2020": 175.2, "2021": 165.9, "2022": 131.9, "2023": 105.8, "2024": 159.1} | jitter [127.2, 163.8, 129.0, 91.0] | leave-one-year-out worst 148.7 bp

**D | D3 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: rl_D_sma20 [1-day angle] < -5.6 deg (bottom 30%) AND rl_high < 0.003705 (bottom 10%) - t 14.88 (bar 10.72, FDR 0.00)
- discovery: 594 rows, 403 days, excess 153.0 bp (day-mean 154.8, 95% CI 130.2 to 178.2), net 205.1 bp
- confirmation: 250 rows, excess 133.8 bp (95% CI 103.0 to 155.0), net 194.8 bp
- lockbox (spent, report only): 145 rows, excess 114.9 bp, net 129.0 bp
- years {"2020": 218.2, "2021": 168.7, "2022": 139.5, "2023": 64.7, "2024": 139.1} | jitter [114.9, 176.1, 121.5, 91.0] | leave-one-year-out worst 132.3 bp

**D | D3 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: rl_D_ema20 [1-day angle] < -6.0 deg (bottom 30%) AND pr_rl_high < 0.05233 (bottom 10%) - t 14.87 (bar 10.72, FDR 0.00)
- discovery: 596 rows, 410 days, excess 151.5 bp (day-mean 152.5, 95% CI 128.1 to 174.8), net 201.2 bp
- confirmation: 250 rows, excess 135.3 bp (95% CI 103.3 to 153.7), net 192.3 bp
- lockbox (spent, report only): 130 rows, excess 132.1 bp, net 123.6 bp
- years {"2020": 209.3, "2021": 152.2, "2022": 141.9, "2023": 76.5, "2024": 141.0} | jitter [115.5, 176.9, 129.1, 90.8] | leave-one-year-out worst 133.0 bp

**D | D2 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: pn_D_ema20_angle_deg [1-day angle] >= 7.2 deg (top 30%) AND rl_high < 0.003592 (bottom 10%) - t 14.86 (bar 10.72, FDR 0.00)
- discovery: 592 rows, 386 days, excess 150.5 bp (day-mean 153.7, 95% CI 129.2 to 178.2), net 194.4 bp
- confirmation: 244 rows, excess 150.0 bp (95% CI 131.1 to 169.0), net 213.7 bp
- lockbox (spent, report only): 143 rows, excess 108.0 bp, net 113.8 bp
- years {"2020": 184.0, "2021": 187.7, "2022": 128.4, "2023": 71.7, "2024": 153.6} | jitter [122.7, 171.5, 107.0, 89.7] | leave-one-year-out worst 141.1 bp

**D | D2 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: rl_D_ema100 [1-day angle] < -2.1 deg (bottom 30%) AND rl_high < 0.003592 (bottom 10%) - t 14.86 (bar 10.72, FDR 0.00)
- discovery: 601 rows, 391 days, excess 147.8 bp (day-mean 151.7, 95% CI 127.3 to 175.7), net 190.6 bp
- confirmation: 244 rows, excess 151.7 bp (95% CI 133.2 to 170.4), net 215.1 bp
- lockbox (spent, report only): 149 rows, excess 108.0 bp, net 113.2 bp
- years {"2020": 184.0, "2021": 185.5, "2022": 128.5, "2023": 67.8, "2024": 155.4} | jitter [122.9, 164.9, 119.6, 87.8] | leave-one-year-out worst 140.0 bp

**D | D3 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 3**: rl_D_ema20 [1-day angle] < -6.0 deg (bottom 30%) AND rl_high < 0.007613 (bottom 20%) AND pr_rl_high < 0.05233 (bottom 10%) - t 14.86 (bar 10.68, FDR 0.00)
- discovery: 593 rows, 407 days, excess 152.1 bp (day-mean 153.3, 95% CI 129.2 to 175.2), net 201.8 bp
- confirmation: 248 rows, excess 136.2 bp (95% CI 103.2 to 155.4), net 194.3 bp
- lockbox (spent, report only): 129 rows, excess 133.2 bp, net 127.1 bp
- years {"2020": 212.7, "2021": 152.2, "2022": 141.9, "2023": 76.5, "2024": 141.6} | jitter [116.3, 177.3, 129.5, 162.2, 151.8, 103.6] | leave-one-year-out worst 133.3 bp

**D | D3 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 3**: rl_D_sma50 [1-day angle] < -2.5 deg (bottom 30%) AND rl_high < 0.007613 (bottom 20%) AND zx_rl_high < -1.121 (bottom 10%) - t 14.85 (bar 10.68, FDR 0.00)
- discovery: 579 rows, 386 days, excess 154.4 bp (day-mean 156.7, 95% CI 132.8 to 179.4), net 205.2 bp
- confirmation: 221 rows, excess 144.3 bp (95% CI 109.8 to 165.3), net 198.5 bp
- lockbox (spent, report only): 90 rows, excess 143.8 bp, net 133.0 bp
- years {"2020": 201.5, "2021": 155.6, "2022": 152.5, "2023": 77.2, "2024": 147.2} | jitter [125.8, 176.0, 129.7, 171.4, 152.3, 104.9] | leave-one-year-out worst 139.6 bp

**D | D2 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: rl_D_sma50 [1-day angle] < -2.8 deg (bottom 30%) AND zx_rl_high < -1.139 (bottom 10%) - t 14.85 (bar 10.72, FDR 0.00)
- discovery: 580 rows, 382 days, excess 150.1 bp (day-mean 154.5, 95% CI 131.0 to 178.0), net 192.8 bp
- confirmation: 210 rows, excess 159.9 bp (95% CI 136.2 to 173.9), net 218.8 bp
- lockbox (spent, report only): 91 rows, excess 105.7 bp, net 83.9 bp
- years {"2020": 174.9, "2021": 165.1, "2022": 130.8, "2023": 98.3, "2024": 158.9} | jitter [125.8, 163.7, 127.2, 89.8] | leave-one-year-out worst 146.8 bp

**D | D3 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: rl_D_ema20 [1-day angle] < -6.0 deg (bottom 30%) AND zx_rl_high < -1.121 (bottom 10%) - t 14.85 (bar 10.72, FDR 0.00)
- discovery: 586 rows, 396 days, excess 151.7 bp (day-mean 154.8, 95% CI 131.4 to 177.6), net 200.9 bp
- confirmation: 224 rows, excess 142.0 bp (95% CI 103.3 to 162.2), net 194.4 bp
- lockbox (spent, report only): 94 rows, excess 138.1 bp, net 120.7 bp
- years {"2020": 193.4, "2021": 147.7, "2022": 148.7, "2023": 86.9, "2024": 146.7} | jitter [113.8, 175.0, 131.1, 93.1] | leave-one-year-out worst 138.0 bp

**D | D2 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: rl_D_sma50 [1-day angle] < -2.8 deg (bottom 30%) AND rl_high < 0.003592 (bottom 10%) - t 14.84 (bar 10.72, FDR 0.00)
- discovery: 604 rows, 396 days, excess 147.0 bp (day-mean 149.8, 95% CI 124.7 to 173.5), net 189.4 bp
- confirmation: 243 rows, excess 151.7 bp (95% CI 133.2 to 170.0), net 215.0 bp
- lockbox (spent, report only): 145 rows, excess 106.9 bp, net 111.5 bp
- years {"2020": 183.8, "2021": 185.5, "2022": 126.6, "2023": 66.7, "2024": 155.5} | jitter [121.5, 166.2, 120.0, 88.8] | leave-one-year-out worst 139.3 bp

**D | D2 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: rl_D_ema100 [1-day angle] < -2.1 deg (bottom 30%) AND zx_rl_high < -1.139 (bottom 10%) - t 14.84 (bar 10.72, FDR 0.00)
- discovery: 580 rows, 384 days, excess 149.9 bp (day-mean 153.7, 95% CI 129.4 to 177.2), net 193.2 bp
- confirmation: 209 rows, excess 160.8 bp (95% CI 137.4 to 175.6), net 220.0 bp
- lockbox (spent, report only): 92 rows, excess 105.3 bp, net 83.3 bp
- years {"2020": 174.4, "2021": 164.7, "2022": 131.9, "2023": 97.3, "2024": 159.9} | jitter [125.7, 162.3, 128.8, 89.2] | leave-one-year-out worst 147.0 bp

## PASS - swings and touches (6666 distinct; strongest 25 shown)

**D | D2 close -> worst low within 1 session vs the next open | selection | HIGHER depth 2**: pn_X_rank_D_range_pct [std from the day's picks] < -0.5803 (bottom 30%) AND js_mfe_o1 [1-day angle] < 16.4 deg - t 19.05 (bar 10.72, FDR 0.00) (+4 identical: the same rows through equivalent features)
- discovery: 2532 rows, 944 days, excess 58.1 bp (day-mean 65.5, 95% CI 56.8 to 75.3), net -191.5 bp
- confirmation: 595 rows, excess 57.8 bp (95% CI 50.7 to 79.5), net -229.2 bp
- lockbox (spent, report only): 807 rows, excess 48.2 bp, net -204.6 bp
- years {"2020": 73.7, "2021": 67.0, "2022": 60.5, "2023": 34.9, "2024": 59.0, "2025": 48.1} | jitter [41.8, 71.4, 49.6, 58.1, 59.2, 56.8] | leave-one-year-out worst 54.1 bp

**D | D2 close -> worst low within 1 session vs the next open | selection | HIGHER depth 2**: js_range [percentile among the day's picks] < 0.3333 (bottom 30%) AND js_mfe_o1 [1-day angle] < 16.4 deg - t 18.92 (bar 10.72, FDR 0.00)
- discovery: 2463 rows, 955 days, excess 59.7 bp (day-mean 62.1, 95% CI 54.2 to 70.3), net -198.5 bp
- confirmation: 643 rows, excess 57.5 bp (95% CI 46.9 to 73.1), net -238.1 bp
- lockbox (spent, report only): 754 rows, excess 47.6 bp, net -208.7 bp
- years {"2020": 75.2, "2021": 66.2, "2022": 60.9, "2023": 37.4, "2024": 56.7, "2025": 63.1} | jitter [48.4, 70.1, 50.7, 59.7, 60.4, 58.4] | leave-one-year-out worst 55.4 bp

**D | D2 close -> worst low within 1 session vs the next open | selection | HIGHER depth 2**: pn_X_z_D_range_pct [std from the day's picks] < -0.5897 (bottom 30%) AND js_mfe_o1 [1-day angle] < 16.4 deg - t 18.88 (bar 10.72, FDR 0.00) (+1 identical: the same rows through equivalent features)
- discovery: 2488 rows, 941 days, excess 59.1 bp (day-mean 66.3, 95% CI 57.3 to 76.2), net -194.4 bp
- confirmation: 640 rows, excess 57.6 bp (95% CI 50.0 to 79.5), net -232.9 bp
- lockbox (spent, report only): 844 rows, excess 47.6 bp, net -206.1 bp
- years {"2020": 74.7, "2021": 68.3, "2022": 60.7, "2023": 35.9, "2024": 57.6, "2025": 57.3} | jitter [46.7, 71.3, 50.8, 59.1, 60.1, 57.7] | leave-one-year-out worst 55.1 bp

**D | D2 close -> worst low within 1 session vs the next open | selection | HIGHER depth 2**: pn_D_range_pct [std from the day's picks] < -0.5874 (bottom 30%) AND js_mfe_o1 [1-day angle] < 16.4 deg - t 18.87 (bar 10.72, FDR 0.00) (+1 identical: the same rows through equivalent features)
- discovery: 2491 rows, 941 days, excess 59.0 bp (day-mean 66.4, 95% CI 57.6 to 76.4), net -194.5 bp
- confirmation: 638 rows, excess 56.9 bp (95% CI 50.1 to 78.7), net -232.6 bp
- lockbox (spent, report only): 836 rows, excess 46.3 bp, net -206.3 bp
- years {"2020": 74.8, "2021": 67.2, "2022": 60.8, "2023": 36.1, "2024": 57.2, "2025": 55.0} | jitter [47.1, 71.0, 50.7, 59.0, 60.0, 57.6] | leave-one-year-out worst 54.8 bp

**D | D2 close -> worst low within 1 session vs the next open | selection | HIGHER depth 2**: pn_D_range_pct [percentile among the day's picks] < 0.3333 (bottom 30%) AND js_mfe_o1 [1-day angle] < 16.4 deg - t 18.74 (bar 10.72, FDR 0.00) (+8 identical: the same rows through equivalent features)
- discovery: 2424 rows, 953 days, excess 59.5 bp (day-mean 62.8, 95% CI 54.6 to 71.4), net -198.0 bp
- confirmation: 631 rows, excess 57.4 bp (95% CI 47.0 to 72.8), net -237.9 bp
- lockbox (spent, report only): 748 rows, excess 46.5 bp, net -210.5 bp
- years {"2020": 76.7, "2021": 66.4, "2022": 60.3, "2023": 36.2, "2024": 56.7, "2025": 62.6} | jitter [47.7, 70.3, 51.4, 59.5, 60.2, 57.5] | leave-one-year-out worst 54.9 bp

**D | D2 close -> worst low within 1 session vs the next open | selection | HIGHER depth 2**: pr_rl_D_resistance1 [std from the day's picks] < -0.5944 (bottom 30%) AND js_mfe_o1 [1-day angle] < 16.4 deg - t 18.69 (bar 10.72, FDR 0.00) (+1 identical: the same rows through equivalent features)
- discovery: 2379 rows, 929 days, excess 58.4 bp (day-mean 64.2, 95% CI 54.9 to 73.8), net -191.1 bp
- confirmation: 550 rows, excess 45.2 bp (95% CI 33.4 to 66.3), net -248.1 bp
- lockbox (spent, report only): 755 rows, excess 48.6 bp, net -206.2 bp
- years {"2020": 74.7, "2021": 69.2, "2022": 62.4, "2023": 32.9, "2024": 49.0, "2025": 18.5} | jitter [43.8, 68.0, 49.6, 58.4, 60.5, 55.6] | leave-one-year-out worst 51.3 bp

**D | D2 close -> worst low within 1 session vs the next open | selection | HIGHER depth 2**: js_range [std from the day's picks] < -0.5847 (bottom 30%) AND js_mfe_o1 [1-day angle] < 16.4 deg - t 18.68 (bar 10.72, FDR 0.00)
- discovery: 2518 rows, 938 days, excess 58.2 bp (day-mean 65.5, 95% CI 56.6 to 74.9), net -196.3 bp
- confirmation: 642 rows, excess 57.9 bp (95% CI 49.4 to 78.7), net -233.0 bp
- lockbox (spent, report only): 851 rows, excess 45.4 bp, net -208.0 bp
- years {"2020": 74.2, "2021": 65.5, "2022": 60.5, "2023": 35.3, "2024": 58.0, "2025": 56.9} | jitter [46.1, 70.8, 51.4, 58.2, 59.0, 57.1] | leave-one-year-out worst 54.4 bp

**D | D7 close -> worst low within 3 sessions vs the next open | selection | HIGHER depth 3**: pn_D_realvol_60 [std from the day's picks] < -0.5327 (bottom 30%) AND pn_D_days_since_5pct_up [5-day angle] >= 0.6 deg AND pn_D_vol_yz_50 [std from the day's picks] < -0.5499 (bottom 30%) - t 18.53 (bar 10.68, FDR 0.00) (+3 identical: the same rows through equivalent features)
- discovery: 1818 rows, 885 days, excess 103.2 bp (day-mean 109.3, 95% CI 92.5 to 125.9), net -304.7 bp
- confirmation: 475 rows, excess 52.9 bp (95% CI 35.4 to 84.3), net -450.8 bp
- lockbox (spent, report only): 679 rows, excess 88.3 bp, net -305.8 bp
- years {"2020": 110.3, "2021": 118.0, "2022": 110.4, "2023": 77.9, "2024": 50.1, "2025": 73.5} | jitter [84.5, 115.1, 92.5, 101.4, 84.0, 114.1, 94.3] | leave-one-year-out worst 86.3 bp

**D | D7 close -> worst low within 3 sessions vs the next open | selection | HIGHER depth 3**: pr_D_realvol_60 [std from the day's picks] < -0.5043 (bottom 30%) AND pn_D_days_since_5pct_up [5-day angle] >= 0.6 deg AND pn_D_vol_yz_50 [std from the day's picks] < -0.5499 (bottom 30%) - t 18.46 (bar 10.68, FDR 0.00) (+1 identical: the same rows through equivalent features)
- discovery: 1819 rows, 882 days, excess 101.3 bp (day-mean 108.3, 95% CI 91.7 to 125.6), net -298.7 bp
- confirmation: 451 rows, excess 57.4 bp (95% CI 42.0 to 92.0), net -443.8 bp
- lockbox (spent, report only): 651 rows, excess 89.9 bp, net -303.3 bp
- years {"2020": 112.4, "2021": 114.6, "2022": 112.3, "2023": 72.8, "2024": 52.5, "2025": 94.6} | jitter [73.1, 114.9, 90.5, 99.4, 81.7, 111.8, 91.6] | leave-one-year-out worst 86.9 bp

**D | D2 close -> worst low within 1 session vs the next open | selection | HIGHER depth 2**: pr_rl_D_support1 [std from the day's picks] >= 0.5684 (top 30%) AND js_mfe_o1 [1-day angle] < 16.4 deg - t 18.38 (bar 10.72, FDR 0.00)
- discovery: 2597 rows, 950 days, excess 56.7 bp (day-mean 65.0, 95% CI 55.7 to 74.7), net -193.7 bp
- confirmation: 652 rows, excess 55.0 bp (95% CI 46.4 to 75.8), net -231.7 bp
- lockbox (spent, report only): 820 rows, excess 46.4 bp, net -205.8 bp
- years {"2020": 68.1, "2021": 62.9, "2022": 62.1, "2023": 36.8, "2024": 55.4, "2025": 52.2} | jitter [47.6, 72.2, 40.0, 56.7, 57.5, 55.5] | leave-one-year-out worst 53.5 bp

**D | D1 close -> worst low within 2 sessions vs the next open | selection | HIGHER depth 2**: pr_D_vol_yz_20 [std from the day's picks] < -0.5593 (bottom 30%) AND pn_D_range_pct [std from the day's picks] < -0.5822 (bottom 30%) - t 18.37 (bar 10.72, FDR 0.00) (+1 identical: the same rows through equivalent features)
- discovery: 1454 rows, 837 days, excess 93.3 bp (day-mean 95.2, 95% CI 80.7 to 110.4), net -239.7 bp
- confirmation: 333 rows, excess 67.7 bp (95% CI 51.8 to 102.9), net -346.3 bp
- lockbox (spent, report only): 467 rows, excess 69.7 bp, net -277.6 bp
- years {"2020": 127.5, "2021": 91.8, "2022": 104.7, "2023": 55.1, "2024": 71.4, "2025": 44.1} | jitter [74.1, 103.2, 83.2, 84.2, 98.2, 83.9] | leave-one-year-out worst 78.1 bp

**D | D2 close -> worst low within 1 session vs the next open | selection | HIGHER depth 2**: pr_rl_D_support2 [std from the day's picks] >= 0.5681 (top 30%) AND js_mfe_o1 [1-day angle] < 16.4 deg - t 18.37 (bar 10.72, FDR 0.00)
- discovery: 2598 rows, 950 days, excess 56.7 bp (day-mean 64.9, 95% CI 55.7 to 74.7), net -193.7 bp
- confirmation: 652 rows, excess 55.0 bp (95% CI 46.4 to 75.8), net -231.7 bp
- lockbox (spent, report only): 820 rows, excess 46.4 bp, net -205.8 bp
- years {"2020": 68.1, "2021": 62.7, "2022": 62.1, "2023": 36.8, "2024": 55.4, "2025": 52.2} | jitter [47.6, 72.2, 40.0, 56.7, 57.5, 55.5] | leave-one-year-out worst 53.5 bp

**D | D2 close -> worst low within 1 session vs the next open | selection | HIGHER depth 3**: pr_D_vol_yz_20 [std from the day's picks] < -0.556 (bottom 30%) AND js_mfe_o1 [1-day angle] < 16.4 deg AND pn_X_rank_D_atr_pct [std from the day's picks] < -0.5226 (bottom 30%) - t 18.36 (bar 10.68, FDR 0.00) (+4 identical: the same rows through equivalent features)
- discovery: 1817 rows, 848 days, excess 60.4 bp (day-mean 64.7, 95% CI 55.6 to 74.6), net -181.7 bp
- confirmation: 346 rows, excess 47.4 bp (95% CI 32.2 to 71.4), net -247.1 bp
- lockbox (spent, report only): 539 rows, excess 60.4 bp, net -187.5 bp
- years {"2020": 87.8, "2021": 57.5, "2022": 71.0, "2023": 36.1, "2024": 50.8, "2025": 27.4} | jitter [47.5, 69.7, 57.7, 60.4, 61.9, 57.0, 45.4, 71.0, 56.0] | leave-one-year-out worst 50.8 bp

**D | D7 close -> worst low within 3 sessions vs the next open | selection | HIGHER depth 3**: pn_D_realvol_60 [std from the day's picks] < -0.5327 (bottom 30%) AND pn_D_days_since_5pct_up [5-day angle] >= 0.6 deg AND pr_D_vol_yz_50 [std from the day's picks] < -0.5187 (bottom 30%) - t 18.34 (bar 10.68, FDR 0.00) (+1 identical: the same rows through equivalent features)
- discovery: 1813 rows, 879 days, excess 101.8 bp (day-mean 110.5, 95% CI 92.5 to 128.1), net -298.0 bp
- confirmation: 453 rows, excess 57.6 bp (95% CI 32.8 to 90.7), net -449.7 bp
- lockbox (spent, report only): 642 rows, excess 90.7 bp, net -298.7 bp
- years {"2020": 110.0, "2021": 115.4, "2022": 116.6, "2023": 72.1, "2024": 51.4, "2025": 108.2} | jitter [83.7, 114.2, 91.7, 100.1, 75.1, 116.9, 95.7] | leave-one-year-out worst 87.1 bp

**D | D1 close -> worst low within 2 sessions vs the next open | selection | HIGHER depth 2**: pr_D_vol_yz_20 [std from the day's picks] < -0.5593 (bottom 30%) AND js_range [std from the day's picks] < -0.5795 (bottom 30%) - t 18.31 (bar 10.72, FDR 0.00)
- discovery: 1454 rows, 834 days, excess 93.5 bp (day-mean 97.1, 95% CI 82.0 to 112.7), net -240.3 bp
- confirmation: 327 rows, excess 71.2 bp (95% CI 55.9 to 102.9), net -342.4 bp
- lockbox (spent, report only): 467 rows, excess 68.7 bp, net -277.1 bp
- years {"2020": 125.2, "2021": 96.7, "2022": 103.6, "2023": 55.4, "2024": 74.7, "2025": 49.3} | jitter [74.5, 103.8, 83.4, 82.2, 98.4, 83.8] | leave-one-year-out worst 79.9 bp

**D | D2 close -> worst low within 1 session vs the next open | selection | HIGHER depth 3**: pr_D_vol_yz_20 [std from the day's picks] < -0.556 (bottom 30%) AND js_mfe_o1 [1-day angle] < 16.4 deg AND pn_X_z_D_atr_pct [std from the day's picks] < -0.5666 (bottom 30%) - t 18.29 (bar 10.68, FDR 0.00) (+1 identical: the same rows through equivalent features)
- discovery: 1781 rows, 861 days, excess 61.5 bp (day-mean 65.5, 95% CI 57.2 to 74.9), net -184.6 bp
- confirmation: 365 rows, excess 43.8 bp (95% CI 29.5 to 69.0), net -259.8 bp
- lockbox (spent, report only): 564 rows, excess 58.1 bp, net -193.4 bp
- years {"2020": 87.8, "2021": 60.1, "2022": 71.8, "2023": 36.1, "2024": 48.9, "2025": 16.9} | jitter [48.6, 69.7, 59.0, 61.5, 62.9, 57.7, 46.3, 69.4, 56.8] | leave-one-year-out worst 51.3 bp

**D | D3 close -> worst low within 1 session vs the next open | selection | HIGHER depth 3**: pr_D_vol_yz_20 [std from the day's picks] < -0.5525 (bottom 30%) AND pn_X_rank_D_atr_pct [std from the day's picks] < -0.5359 (bottom 30%) AND pn_X_rank_D_range_pct [std from the day's picks] < -0.5913 (bottom 30%) - t 18.28 (bar 10.68, FDR 0.00) (+24 identical: the same rows through equivalent features)
- discovery: 1301 rows, 770 days, excess 70.2 bp (day-mean 73.8, 95% CI 62.9 to 85.6), net -173.0 bp
- confirmation: 243 rows, excess 63.5 bp (95% CI 42.8 to 79.3), net -223.0 bp
- lockbox (spent, report only): 396 rows, excess 54.9 bp, net -193.3 bp
- years {"2020": 92.1, "2021": 77.4, "2022": 65.6, "2023": 47.7, "2024": 59.8, "2025": 87.5} | jitter [56.9, 77.8, 67.2, 50.7, 76.7, 66.9, 56.3, 78.2, 63.4] | leave-one-year-out worst 62.7 bp

**D | D1 close -> worst low within 2 sessions vs the next open | selection | HIGHER depth 2**: pr_D_vol_yz_20 [std from the day's picks] < -0.5593 (bottom 30%) AND pn_X_rank_D_atr_pct [std from the day's picks] < -0.5286 (bottom 30%) - t 18.28 (bar 10.72, FDR 0.00) (+4 identical: the same rows through equivalent features)
- discovery: 2322 rows, 952 days, excess 71.2 bp (day-mean 75.8, 95% CI 65.3 to 88.1), net -258.6 bp
- confirmation: 470 rows, excess 57.0 bp (95% CI 39.9 to 88.7), net -349.1 bp
- lockbox (spent, report only): 716 rows, excess 65.4 bp, net -287.8 bp
- years {"2020": 92.6, "2021": 70.2, "2022": 83.6, "2023": 44.8, "2024": 59.2, "2025": 43.9} | jitter [54.1, 81.3, 67.0, 52.7, 80.9, 66.2] | leave-one-year-out worst 62.5 bp

**D | D2 close -> worst low within 1 session vs the next open | selection | HIGHER depth 3**: pr_D_vol_yz_20 [std from the day's picks] < -0.556 (bottom 30%) AND js_mfe_o1 [1-day angle] < 16.4 deg AND pn_D_atr_pct [std from the day's picks] < -0.5637 (bottom 30%) - t 18.28 (bar 10.68, FDR 0.00) (+1 identical: the same rows through equivalent features)
- discovery: 1781 rows, 861 days, excess 61.4 bp (day-mean 65.5, 95% CI 57.2 to 74.7), net -184.8 bp
- confirmation: 354 rows, excess 44.1 bp (95% CI 30.2 to 70.4), net -255.4 bp
- lockbox (spent, report only): 567 rows, excess 58.4 bp, net -193.3 bp
- years {"2020": 88.0, "2021": 60.0, "2022": 71.8, "2023": 35.8, "2024": 48.3, "2025": 21.7} | jitter [48.5, 69.6, 59.1, 61.4, 62.8, 57.4, 46.0, 69.9, 56.8] | leave-one-year-out worst 51.3 bp

**D | D1 close -> worst low within 2 sessions vs the next open | selection | HIGHER depth 2**: pr_D_vol_yz_20 [std from the day's picks] < -0.5593 (bottom 30%) AND pn_X_z_D_range_pct [std from the day's picks] < -0.5873 (bottom 30%) - t 18.27 (bar 10.72, FDR 0.00) (+1 identical: the same rows through equivalent features)
- discovery: 1457 rows, 841 days, excess 93.1 bp (day-mean 94.8, 95% CI 81.1 to 109.8), net -240.5 bp
- confirmation: 334 rows, excess 67.5 bp (95% CI 52.0 to 102.5), net -346.6 bp
- lockbox (spent, report only): 470 rows, excess 68.2 bp, net -277.1 bp
- years {"2020": 125.7, "2021": 91.8, "2022": 106.4, "2023": 54.9, "2024": 71.2, "2025": 44.1} | jitter [75.0, 102.6, 83.0, 84.6, 97.8, 83.6] | leave-one-year-out worst 78.3 bp

**D | D3 close -> worst low within 1 session vs the next open | selection | HIGHER depth 3**: pr_D_vol_yz_20 [std from the day's picks] < -0.5525 (bottom 30%) AND pn_X_rank_D_atr_pct [std from the day's picks] < -0.5359 (bottom 30%) AND pr_rl_D_support1 [std from the day's picks] >= 0.5871 (top 30%) - t 18.26 (bar 10.68, FDR 0.00) (+9 identical: the same rows through equivalent features)
- discovery: 1264 rows, 777 days, excess 71.8 bp (day-mean 74.5, 95% CI 63.3 to 86.7), net -170.9 bp
- confirmation: 226 rows, excess 73.6 bp (95% CI 54.1 to 94.1), net -216.5 bp
- lockbox (spent, report only): 380 rows, excess 61.9 bp, net -187.1 bp
- years {"2020": 92.5, "2021": 84.3, "2022": 70.2, "2023": 45.4, "2024": 71.4} | jitter [58.7, 79.5, 68.8, 53.5, 79.8, 69.4, 67.6, 78.8, 56.1] | leave-one-year-out worst 66.6 bp

**D | D7 close -> worst low within 1 session vs the next open | selection | HIGHER depth 2**: rl_D_support1 [percentile among the day's picks] >= 0.7778 (top 30%) AND pn_D_vol_yz_50 [percentile among the day's picks] < 0.3333 (bottom 30%) - t 18.20 (bar 10.72, FDR 0.00) (+11 identical: the same rows through equivalent features)
- discovery: 1286 rows, 840 days, excess 74.0 bp (day-mean 73.5, 95% CI 64.4 to 83.2), net -186.1 bp
- confirmation: 317 rows, excess 55.9 bp (95% CI 41.7 to 72.0), net -229.6 bp
- lockbox (spent, report only): 421 rows, excess 60.3 bp, net -191.1 bp
- years {"2020": 87.8, "2021": 83.4, "2022": 78.7, "2023": 45.9, "2024": 53.8, "2025": 73.4} | jitter [66.1, 79.6, 69.0, 69.4, 78.9, 64.4] | leave-one-year-out worst 66.3 bp

**D | D2 close -> worst low within 1 session vs the next open | selection | HIGHER depth 2**: rl_D_support1 [std from the day's picks] >= 0.5802 (top 30%) AND js_mfe_o1 [1-day angle] < 16.4 deg - t 18.20 (bar 10.72, FDR 0.00) (+3 identical: the same rows through equivalent features)
- discovery: 2548 rows, 936 days, excess 57.7 bp (day-mean 64.6, 95% CI 55.6 to 74.3), net -199.2 bp
- confirmation: 662 rows, excess 52.6 bp (95% CI 45.4 to 74.3), net -235.1 bp
- lockbox (spent, report only): 871 rows, excess 44.8 bp, net -208.2 bp
- years {"2020": 71.1, "2021": 62.5, "2022": 59.6, "2023": 39.2, "2024": 53.6, "2025": 45.2} | jitter [48.7, 67.0, 45.8, 57.7, 58.7, 56.4] | leave-one-year-out worst 53.4 bp

**D | D7 close -> worst low within 3 sessions vs the next open | selection | HIGHER depth 3**: pr_D_vol_yz_50 [std from the day's picks] < -0.5187 (bottom 30%) AND pn_D_days_since_5pct_up [5-day angle] >= 0.6 deg AND pr_D_realvol_60 [std from the day's picks] < -0.5043 (bottom 30%) - t 18.17 (bar 10.68, FDR 0.00)
- discovery: 1860 rows, 877 days, excess 98.1 bp (day-mean 109.4, 95% CI 92.1 to 128.0), net -293.4 bp
- confirmation: 444 rows, excess 56.0 bp (95% CI 31.5 to 90.2), net -450.5 bp
- lockbox (spent, report only): 624 rows, excess 90.5 bp, net -297.8 bp
- years {"2020": 110.1, "2021": 111.7, "2022": 117.1, "2023": 64.9, "2024": 49.4, "2025": 109.8} | jitter [70.5, 114.2, 92.5, 96.4, 69.4, 114.3, 86.8] | leave-one-year-out worst 84.3 bp

**D | D5 close -> worst low within 5 sessions vs the next open | selection | HIGHER depth 3**: pr_D_realvol_60 [std from the day's picks] < -0.5015 (bottom 30%) AND pn_D_n_5pct_up_60 [5-day angle] >= 0.0 deg and < 3.7 deg AND pr_D_vol_yz_20 [std from the day's picks] < -0.5395 (bottom 30%) - t 18.16 (bar 10.68, FDR 0.00)
- discovery: 1473 rows, 788 days, excess 136.0 bp (day-mean 152.4, 95% CI 131.8 to 174.8), net -339.2 bp
- confirmation: 298 rows, excess 97.8 bp (95% CI 76.4 to 139.5), net -547.1 bp
- lockbox (spent, report only): 521 rows, excess 113.7 bp, net -393.5 bp
- years {"2020": 157.9, "2021": 142.1, "2022": 189.9, "2023": 85.2, "2024": 83.5, "2025": 195.7} | jitter [96.4, 161.8, 121.2, 126.9, 129.5, 97.0, 165.6, 116.7] | leave-one-year-out worst 117.8 bp

## WATCH - returns (10 distinct; strongest 10 shown)

**D | D3 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: js_ret_c0 [1-day angle] >= 19.5 deg (top 20%) AND rl_high < 0.007613 (bottom 20%) - t 14.51 (bar 10.72, FDR 0.00)
- discovery: 751 rows, 460 days, excess 121.3 bp (day-mean 121.1, 95% CI 100.6 to 140.6), net 170.8 bp
- confirmation: 305 rows, excess 106.6 bp (95% CI 80.7 to 134.9), net 164.5 bp
- lockbox (spent, report only): 230 rows, excess 78.7 bp, net 88.5 bp
- years {"2020": 171.7, "2021": 125.4, "2022": 108.7, "2023": 57.0, "2024": 112.2} | jitter [86.7, 173.7, 39.5, -7.1, 176.9, 91.6] | leave-one-year-out worst 104.5 bp

**D | D3 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: js_ret_o1 [1-day angle] >= 20.0 deg (top 20%) AND rl_high < 0.007613 (bottom 20%) - t 14.50 (bar 10.72, FDR 0.00)
- discovery: 752 rows, 460 days, excess 121.1 bp (day-mean 120.6, 95% CI 101.1 to 140.0), net 170.3 bp
- confirmation: 305 rows, excess 106.6 bp (95% CI 80.7 to 134.9), net 164.5 bp
- lockbox (spent, report only): 232 rows, excess 76.2 bp, net 87.9 bp
- years {"2020": 171.7, "2021": 125.3, "2022": 108.0, "2023": 57.0, "2024": 112.2} | jitter [86.7, 175.6, 31.8, -7.0, 176.5, 91.8] | leave-one-year-out worst 104.3 bp

**D | D4 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: js_ret_o1 [1-day angle] >= 17.4 deg (top 20%) AND rl_high < 0.007546 (bottom 20%) - t 14.24 (bar 10.72, FDR 0.00)
- discovery: 752 rows, 481 days, excess 119.0 bp (day-mean 117.2, 95% CI 97.8 to 135.9), net 166.0 bp
- confirmation: 314 rows, excess 116.7 bp (95% CI 101.7 to 138.7), net 166.0 bp
- lockbox (spent, report only): 226 rows, excess 80.0 bp, net 76.8 bp
- years {"2020": 140.5, "2021": 138.5, "2022": 106.0, "2023": 66.1, "2024": 121.0} | jitter [81.9, 174.6, 32.0, -3.3, 174.3, 88.7] | leave-one-year-out worst 112.9 bp

**D | D4 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: js_ret_c0 [1-day angle] >= 16.9 deg (top 20%) AND rl_high < 0.007546 (bottom 20%) - t 14.21 (bar 10.72, FDR 0.00)
- discovery: 754 rows, 480 days, excess 118.5 bp (day-mean 117.0, 95% CI 96.9 to 136.6), net 165.4 bp
- confirmation: 314 rows, excess 117.3 bp (95% CI 102.2 to 138.7), net 166.5 bp
- lockbox (spent, report only): 228 rows, excess 79.5 bp, net 76.1 bp
- years {"2020": 140.5, "2021": 137.7, "2022": 105.5, "2023": 65.6, "2024": 121.6} | jitter [81.9, 177.7, 28.4, -3.8, 173.9, 88.6] | leave-one-year-out worst 112.7 bp

**D | D6 close -> close -> next open (the overnight gap: not buyable at the open) | selection | HIGHER depth 2**: js_ret_c0 [1-day angle] >= 13.4 deg (top 20%) AND rl_high < 0.00757 (bottom 20%) - t 13.39 (bar 10.72, FDR 0.00)
- discovery: 757 rows, 471 days, excess 110.3 bp (day-mean 110.2, 95% CI 87.5 to 132.2), net 152.2 bp
- confirmation: 306 rows, excess 105.3 bp (95% CI 73.9 to 125.4), net 160.6 bp
- lockbox (spent, report only): 229 rows, excess 64.1 bp, net 64.3 bp
- years {"2020": 139.5, "2021": 135.2, "2022": 90.4, "2023": 49.5, "2024": 113.0} | jitter [76.8, 166.7, 18.9, -2.8, 163.8, 83.1] | leave-one-year-out worst 101.4 bp

**D | D1 close -> close -> next open (the overnight gap: not buyable at the open) | selection | LOWER depth 1**: rl_low >= -0.005587 (top 20%) - t -12.03 (bar 8.54, FDR 0.00)
- discovery: 1923 rows, 781 days, excess -42.8 bp (day-mean -50.6, 95% CI -65.4 to -36.0), net -55.0 bp
- confirmation: 468 rows, excess -59.1 bp (95% CI -90.8 to -51.6), net -74.4 bp
- lockbox (spent, report only): 585 rows, excess -27.2 bp, net -44.1 bp
- years {"2020": -38.2, "2021": -55.5, "2022": -78.1, "2023": -15.2, "2024": -62.0, "2025": -36.6} | jitter [-31.1, -87.1, 1.5] | leave-one-year-out worst -39.5 bp

**ENS | D0 close -> close -> next open (the overnight gap: not buyable at the open) | selection | LOWER depth 1**: rl_low >= -0.005019 (top 20%) - t -11.61 (bar 8.54, FDR 0.00)
- discovery: 1932 rows, 823 days, excess -42.4 bp (day-mean -43.3, 95% CI -56.1 to -30.7), net -68.0 bp
- confirmation: 534 rows, excess -64.3 bp (95% CI -88.0 to -40.8), net -87.6 bp
- lockbox (spent, report only): 731 rows, excess -23.5 bp, net -55.3 bp
- years {"2020": -20.6, "2021": -69.5, "2022": -67.6, "2023": -15.2, "2024": -64.1, "2025": -66.5} | jitter [-26.4, -91.5, 6.6] | leave-one-year-out worst -41.8 bp

**D | D0 close -> close -> next open (the overnight gap: not buyable at the open) | selection | LOWER depth 1**: pr_rl_low >= 0.8228 (top 20%) - t -11.38 (bar 8.54, FDR 0.00)
- discovery: 1928 rows, 834 days, excess -43.2 bp (day-mean -42.9, 95% CI -57.6 to -30.3), net -60.6 bp
- confirmation: 556 rows, excess -53.7 bp (95% CI -72.8 to -35.7), net -72.5 bp
- lockbox (spent, report only): 549 rows, excess -23.5 bp, net -44.7 bp
- years {"2020": -25.4, "2021": -56.5, "2022": -85.3, "2023": -16.0, "2024": -57.3, "2025": -25.0} | jitter [-26.9, -87.3, 0.8] | leave-one-year-out worst -37.8 bp

**ENS | D0 close -> close -> next open (the overnight gap: not buyable at the open) | selection | LOWER depth 1**: pr_rl_low >= 0.8262 (top 20%) - t -11.29 (bar 8.54, FDR 0.00)
- discovery: 1932 rows, 838 days, excess -42.4 bp (day-mean -41.2, 95% CI -55.0 to -28.9), net -64.7 bp
- confirmation: 532 rows, excess -63.1 bp (95% CI -77.9 to -36.0), net -82.9 bp
- lockbox (spent, report only): 630 rows, excess -29.7 bp, net -52.2 bp
- years {"2020": -18.4, "2021": -68.9, "2022": -65.0, "2023": -18.0, "2024": -64.0, "2025": -55.8} | jitter [-27.0, -89.3, 4.4] | leave-one-year-out worst -41.6 bp

**ENS | D0 close -> close -> next open (the overnight gap: not buyable at the open) | selection | LOWER depth 1**: rl_low >= -0.006698 (top 30%) - t -10.07 (bar 8.54, FDR 0.00)
- discovery: 2898 rows, 912 days, excess -26.4 bp (day-mean -30.6, 95% CI -40.7 to -20.6), net -47.1 bp
- confirmation: 783 rows, excess -39.9 bp (95% CI -56.8 to -29.0), net -61.9 bp
- lockbox (spent, report only): 1127 rows, excess -12.4 bp, net -40.2 bp
- years {"2020": -10.5, "2021": -47.1, "2022": -45.3, "2023": -7.3, "2024": -40.4, "2025": -34.9} | jitter [-19.3, -42.4, 6.2] | leave-one-year-out worst -25.3 bp

## WATCH - swings and touches (5356 distinct; strongest 25 shown)

**D | D2 close -> worst low within 2 sessions vs the next open | selection | HIGHER depth 3**: pn_X_rank_D_atr_pct [std from the day's picks] < -0.5226 (bottom 30%) AND pr_rl_D_resistance2 < 0.3515 (bottom 30%) AND pn_D_realvol_60 < 38.23 (bottom 30%) - t 17.63 (bar 10.68, FDR 0.00) (+9 identical: the same rows through equivalent features)
- discovery: 1097 rows, 466 days, excess 80.1 bp (day-mean 102.3, 95% CI 83.2 to 120.8), net -178.4 bp
- confirmation: 70 rows, excess 111.7 bp (95% CI 101.0 to 194.2), net -219.3 bp
- lockbox (spent, report only): 225 rows, excess 99.6 bp, net -219.9 bp
- years {"2020": 123.3, "2021": 105.3, "2022": 138.8, "2023": 39.9, "2024": 109.2} | jitter [61.0, 100.5, 67.7, 77.2, 82.6, 76.0, 101.2, 71.9, 79.8] | leave-one-year-out worst 73.1 bp

**D | D2 close -> worst low within 2 sessions vs the next open | selection | HIGHER depth 3**: pn_X_rank_D_atr_pct [std from the day's picks] < -0.5226 (bottom 30%) AND pr_rl_D_resistance2 < 0.3515 (bottom 30%) AND pr_D_realvol_60 < 0.4416 (bottom 30%) - t 17.47 (bar 10.68, FDR 0.00) (+9 identical: the same rows through equivalent features)
- discovery: 1139 rows, 502 days, excess 80.0 bp (day-mean 97.4, 95% CI 79.0 to 114.2), net -185.0 bp
- confirmation: 70 rows, excess 105.7 bp (95% CI 91.8 to 184.7), net -214.6 bp
- lockbox (spent, report only): 202 rows, excess 95.1 bp, net -208.6 bp
- years {"2020": 116.1, "2021": 101.1, "2022": 143.7, "2023": 39.0, "2024": 102.9} | jitter [62.0, 99.0, 68.2, 78.3, 81.9, 75.2, 89.4, 74.3, 82.2] | leave-one-year-out worst 72.3 bp

**D | D0 close -> worst low within 5 sessions vs the next open | selection | HIGHER depth 3**: pn_D_atr_pct [std from the day's picks] < -0.5548 (bottom 30%) AND pr_D_n_5pct_up_252 < 0.3699 (bottom 30%) AND pr_D_vol_yz_20 [std from the day's picks] < -0.551 (bottom 30%) - t 17.16 (bar 10.68, FDR 0.00) (+1 identical: the same rows through equivalent features)
- discovery: 1264 rows, 606 days, excess 117.5 bp (day-mean 139.7, 95% CI 113.1 to 165.5), net -291.1 bp
- confirmation: 76 rows, excess 108.8 bp (95% CI 39.7 to 201.8), net -339.4 bp
- lockbox (spent, report only): 324 rows, excess 71.6 bp, net -404.8 bp
- years {"2020": 188.7, "2021": 116.2, "2022": 184.4, "2023": 60.7, "2024": 93.9} | jitter [84.5, 137.0, 110.6, 128.4, 109.7, 115.9, 85.0, 139.5, 110.8] | leave-one-year-out worst 99.8 bp

**D | D0 close -> worst low within 5 sessions vs the next open | selection | HIGHER depth 3**: pn_X_z_D_atr_pct [std from the day's picks] < -0.5586 (bottom 30%) AND pr_D_n_5pct_up_252 < 0.3699 (bottom 30%) AND pr_D_vol_yz_20 [std from the day's picks] < -0.551 (bottom 30%) - t 17.12 (bar 10.68, FDR 0.00) (+1 identical: the same rows through equivalent features)
- discovery: 1260 rows, 606 days, excess 117.5 bp (day-mean 139.8, 95% CI 113.3 to 165.6), net -291.3 bp
- confirmation: 78 rows, excess 113.2 bp (95% CI 42.1 to 203.3), net -344.8 bp
- lockbox (spent, report only): 324 rows, excess 71.6 bp, net -404.8 bp
- years {"2020": 189.5, "2021": 116.2, "2022": 184.4, "2023": 60.1, "2024": 99.0} | jitter [83.1, 137.3, 110.6, 128.4, 110.0, 115.9, 84.8, 139.8, 110.8] | leave-one-year-out worst 99.9 bp

**D | D1 close -> worst low within 1 session vs the next open | selection | HIGHER depth 3**: zx_D_vol_yz_50 < -0.1915 (bottom 30%) AND pn_D_downside_dev_60 [std from the day's picks] < -0.546 (bottom 30%) AND pn_X_rank_D_atr_pct [std from the day's picks] < -0.5286 (bottom 30%) - t 17.10 (bar 10.68, FDR 0.00) (+4 identical: the same rows through equivalent features)
- discovery: 1158 rows, 650 days, excess 62.4 bp (day-mean 66.0, 95% CI 56.0 to 76.1), net -160.9 bp
- confirmation: 91 rows, excess 57.6 bp (95% CI 23.0 to 107.9), net -193.7 bp
- lockbox (spent, report only): 345 rows, excess 67.1 bp, net -187.2 bp
- years {"2020": 85.3, "2021": 63.8, "2022": 72.4, "2023": 41.1, "2024": 67.7} | jitter [61.5, 67.4, 60.3, 53.7, 66.6, 57.8, 41.8, 70.0, 58.8] | leave-one-year-out worst 55.2 bp

**D | D1 close -> worst low within 1 session vs the next open | selection | HIGHER depth 3**: zx_D_vol_yz_50 < -0.1915 (bottom 30%) AND pn_D_downside_dev_60 [std from the day's picks] < -0.546 (bottom 30%) AND pr_D_vol_yz_20 [std from the day's picks] < -0.5593 (bottom 30%) - t 17.07 (bar 10.68, FDR 0.00)
- discovery: 1104 rows, 634 days, excess 64.2 bp (day-mean 67.5, 95% CI 56.9 to 78.2), net -161.0 bp
- confirmation: 83 rows, excess 54.1 bp (95% CI 16.0 to 107.0), net -195.4 bp
- lockbox (spent, report only): 331 rows, excess 64.9 bp, net -191.8 bp
- years {"2020": 88.6, "2021": 65.7, "2022": 74.6, "2023": 42.0, "2024": 65.6} | jitter [62.2, 68.3, 61.7, 55.3, 68.8, 59.5, 46.1, 73.0, 60.6] | leave-one-year-out worst 56.3 bp

**D | D1 close -> worst low within 1 session vs the next open | selection | HIGHER depth 3**: pr_D_vol_yz_50 < 0.4509 (bottom 30%) AND pn_D_downside_dev_60 [std from the day's picks] < -0.546 (bottom 30%) AND pn_X_rank_D_atr_pct [std from the day's picks] < -0.5286 (bottom 30%) - t 16.98 (bar 10.68, FDR 0.00) (+4 identical: the same rows through equivalent features)
- discovery: 1153 rows, 647 days, excess 63.5 bp (day-mean 67.6, 95% CI 56.4 to 78.3), net -160.7 bp
- confirmation: 92 rows, excess 52.6 bp (95% CI 15.7 to 103.9), net -193.0 bp
- lockbox (spent, report only): 336 rows, excess 66.0 bp, net -186.4 bp
- years {"2020": 88.6, "2021": 64.3, "2022": 74.3, "2023": 40.3, "2024": 61.8} | jitter [65.5, 65.9, 60.5, 53.6, 68.3, 58.6, 42.0, 71.4, 59.6] | leave-one-year-out worst 54.8 bp

**D | D0 close -> worst low within 5 sessions vs the next open | selection | HIGHER depth 2**: pr_D_vol_yz_20 [std from the day's picks] < -0.551 (bottom 30%) AND pr_D_n_5pct_up_252 < 0.3699 (bottom 30%) - t 16.97 (bar 10.72, FDR 0.00)
- discovery: 1468 rows, 625 days, excess 105.5 bp (day-mean 130.0, 95% CI 106.3 to 154.1), net -296.4 bp
- confirmation: 88 rows, excess 108.8 bp (95% CI 55.1 to 198.4), net -354.6 bp
- lockbox (spent, report only): 367 rows, excess 66.9 bp, net -421.5 bp
- years {"2020": 170.1, "2021": 103.3, "2022": 178.2, "2023": 54.3, "2024": 96.0} | jitter [74.8, 133.2, 88.5, 111.5, 101.0, 102.5] | leave-one-year-out worst 89.9 bp

**D | D1 close -> worst low within 1 session vs the next open | selection | HIGHER depth 3**: pr_D_vol_yz_50 < 0.4509 (bottom 30%) AND pn_D_downside_dev_60 [std from the day's picks] < -0.546 (bottom 30%) AND pr_D_vol_yz_20 [std from the day's picks] < -0.5593 (bottom 30%) - t 16.95 (bar 10.68, FDR 0.00)
- discovery: 1102 rows, 632 days, excess 65.3 bp (day-mean 68.7, 95% CI 57.7 to 79.6), net -161.0 bp
- confirmation: 88 rows, excess 49.8 bp (95% CI 9.9 to 103.6), net -199.3 bp
- lockbox (spent, report only): 322 rows, excess 63.7 bp, net -191.1 bp
- years {"2020": 91.9, "2021": 66.2, "2022": 76.1, "2023": 41.2, "2024": 59.9} | jitter [66.8, 68.0, 61.3, 55.2, 70.7, 60.4, 47.0, 74.1, 61.5] | leave-one-year-out worst 55.9 bp

**D | D0 close -> worst low within 3 sessions vs the next open | selection | HIGHER depth 3**: pn_X_rank_D_atr_pct [std from the day's picks] < -0.5248 (bottom 30%) AND pr_D_n_5pct_up_252 < 0.3699 (bottom 30%) AND pr_D_vol_yz_20 [std from the day's picks] < -0.551 (bottom 30%) - t 16.93 (bar 10.68, FDR 0.00) (+4 identical: the same rows through equivalent features)
- discovery: 1333 rows, 600 days, excess 90.5 bp (day-mean 110.0, 95% CI 91.6 to 128.9), net -238.6 bp
- confirmation: 76 rows, excess 76.3 bp (95% CI 31.8 to 167.4), net -263.4 bp
- lockbox (spent, report only): 324 rows, excess 61.1 bp, net -317.5 bp
- years {"2020": 137.0, "2021": 81.7, "2022": 156.3, "2023": 53.4, "2024": 69.2} | jitter [60.6, 112.8, 86.6, 97.6, 87.2, 88.4, 64.3, 110.6, 83.4] | leave-one-year-out worst 78.5 bp

**D | D0 close -> worst low within 5 sessions vs the next open | selection | HIGHER depth 3**: pn_D_atr_pct [std from the day's picks] < -0.5548 (bottom 30%) AND zx_D_n_5pct_up_252 < -0.4856 (bottom 30%) AND pr_D_vol_yz_20 [std from the day's picks] < -0.551 (bottom 30%) - t 16.82 (bar 10.68, FDR 0.00) (+1 identical: the same rows through equivalent features)
- discovery: 1252 rows, 601 days, excess 115.6 bp (day-mean 137.4, 95% CI 111.6 to 163.0), net -294.7 bp
- confirmation: 75 rows, excess 104.2 bp (95% CI 44.7 to 188.6), net -336.1 bp
- lockbox (spent, report only): 324 rows, excess 71.1 bp, net -405.9 bp
- years {"2020": 185.1, "2021": 110.8, "2022": 182.6, "2023": 60.7, "2024": 88.7} | jitter [82.1, 135.3, 108.8, 117.2, 107.0, 113.9, 82.4, 137.1, 109.3] | leave-one-year-out worst 97.4 bp

**D | D0 close -> worst low within 5 sessions vs the next open | selection | HIGHER depth 3**: pn_X_z_D_atr_pct [std from the day's picks] < -0.5586 (bottom 30%) AND pr_D_n_5pct_up_252 < 0.3699 (bottom 30%) AND pn_D_vol_yz_20 [std from the day's picks] < -0.5703 (bottom 30%) - t 16.81 (bar 10.68, FDR 0.00) (+3 identical: the same rows through equivalent features)
- discovery: 1238 rows, 609 days, excess 118.0 bp (day-mean 138.3, 95% CI 112.2 to 164.1), net -294.1 bp
- confirmation: 80 rows, excess 136.6 bp (95% CI 47.5 to 209.0), net -361.5 bp
- lockbox (spent, report only): 319 rows, excess 68.2 bp, net -414.7 bp
- years {"2020": 190.6, "2021": 114.8, "2022": 186.9, "2023": 58.5, "2024": 113.5} | jitter [83.2, 136.3, 113.8, 127.4, 111.0, 115.4, 86.8, 133.8, 112.3] | leave-one-year-out worst 101.8 bp

**D | D0 close -> worst low within 5 sessions vs the next open | selection | HIGHER depth 3**: pn_X_z_D_atr_pct [std from the day's picks] < -0.5586 (bottom 30%) AND zx_D_n_5pct_up_252 < -0.4856 (bottom 30%) AND pr_D_vol_yz_20 [std from the day's picks] < -0.551 (bottom 30%) - t 16.79 (bar 10.68, FDR 0.00) (+1 identical: the same rows through equivalent features)
- discovery: 1248 rows, 601 days, excess 115.6 bp (day-mean 137.5, 95% CI 111.7 to 162.9), net -295.0 bp
- confirmation: 76 rows, excess 104.0 bp (95% CI 45.5 to 187.4), net -336.6 bp
- lockbox (spent, report only): 324 rows, excess 71.1 bp, net -405.9 bp
- years {"2020": 186.0, "2021": 110.8, "2022": 182.6, "2023": 60.1, "2024": 88.7} | jitter [80.7, 135.5, 108.8, 117.1, 107.3, 113.9, 82.2, 137.4, 109.2] | leave-one-year-out worst 97.2 bp

**D | D0 close -> worst low within 3 sessions vs the next open | selection | HIGHER depth 3**: pn_X_rank_D_atr_pct [std from the day's picks] < -0.5248 (bottom 30%) AND pr_D_n_5pct_up_252 < 0.3699 (bottom 30%) AND pn_D_vol_yz_20 [std from the day's picks] < -0.5703 (bottom 30%) - t 16.77 (bar 10.68, FDR 0.00) (+9 identical: the same rows through equivalent features)
- discovery: 1265 rows, 601 days, excess 92.9 bp (day-mean 109.7, 95% CI 90.5 to 129.0), net -239.7 bp
- confirmation: 76 rows, excess 91.9 bp (95% CI 36.1 to 166.4), net -268.7 bp
- lockbox (spent, report only): 313 rows, excess 57.3 bp, net -327.0 bp
- years {"2020": 142.5, "2021": 83.1, "2022": 155.0, "2023": 54.1, "2024": 85.5} | jitter [61.7, 113.3, 89.8, 99.3, 90.4, 89.9, 66.9, 107.4, 85.7] | leave-one-year-out worst 81.1 bp

**D | D0 close -> worst low within 5 sessions vs the next open | selection | HIGHER depth 3**: wl_s_atr14 [std from the day's picks] < -0.5638 (bottom 30%) AND pr_D_n_5pct_up_252 < 0.3699 (bottom 30%) AND pr_D_vol_yz_20 [std from the day's picks] < -0.551 (bottom 30%) - t 16.75 (bar 10.68, FDR 0.00) (+1 identical: the same rows through equivalent features)
- discovery: 1219 rows, 607 days, excess 119.2 bp (day-mean 137.7, 95% CI 110.6 to 162.6), net -295.3 bp
- confirmation: 77 rows, excess 132.2 bp (95% CI 68.8 to 219.8), net -329.7 bp
- lockbox (spent, report only): 327 rows, excess 73.7 bp, net -400.5 bp
- years {"2020": 195.2, "2021": 116.5, "2022": 186.1, "2023": 58.9, "2024": 123.6} | jitter [93.4, 132.2, 111.9, 130.7, 110.2, 116.7, 85.6, 142.3, 111.3] | leave-one-year-out worst 101.6 bp

**D | D1 close -> touches -3% from the next open within 1 session (yes = 1) | selection | LOWER depth 3**: zx_X_z_D_atr_pct < -0.2311 (bottom 30%) AND pn_X_rank_D_atr_pct [std from the day's picks] < -0.5286 (bottom 30%) AND pn_X_rank_D_realvol_20 [std from the day's picks] < -0.5451 (bottom 30%) - t -16.74 (bar 10.68, FDR 0.00) (+29 identical: the same rows through equivalent features)
- discovery: 1298 rows, 610 days, excess -1290.0 bp (day-mean -1494.4, 95% CI -1744.3 to -1251.3), net 627.6 bp
- confirmation: 84 rows, excess -1354.2 bp (95% CI -2397.1 to -632.4), net 560.2 bp
- lockbox (spent, report only): 276 rows, excess -1401.9 bp, net 472.2 bp
- years {"2020": -1382.6, "2021": -1594.4, "2022": -1806.3, "2023": -724.6, "2024": -1362.8} | jitter [-1433.7, -1263.5, -1153.8, -811.2, -1495.9, -1196.3, -950.9, -1444.9, -1158.8] | leave-one-year-out worst -1194.7 bp

**D | D0 close -> worst low within 5 sessions vs the next open | selection | HIGHER depth 2**: pn_D_vol_yz_20 [std from the day's picks] < -0.5703 (bottom 30%) AND pr_D_n_5pct_up_252 < 0.3699 (bottom 30%) - t 16.73 (bar 10.72, FDR 0.00) (+1 identical: the same rows through equivalent features)
- discovery: 1371 rows, 627 days, excess 110.1 bp (day-mean 131.6, 95% CI 107.6 to 156.9), net -300.6 bp
- confirmation: 98 rows, excess 125.3 bp (95% CI 59.0 to 190.2), net -389.3 bp
- lockbox (spent, report only): 363 rows, excess 65.1 bp, net -432.1 bp
- years {"2020": 173.6, "2021": 104.7, "2022": 181.1, "2023": 57.3, "2024": 106.0} | jitter [79.0, 128.9, 97.3, 116.9, 106.5, 104.9] | leave-one-year-out worst 95.5 bp

**D | D0 close -> worst low within 3 sessions vs the next open | selection | HIGHER depth 2**: pr_D_vol_yz_20 [std from the day's picks] < -0.551 (bottom 30%) AND pr_D_n_5pct_up_252 < 0.3699 (bottom 30%) - t 16.72 (bar 10.72, FDR 0.00)
- discovery: 1468 rows, 625 days, excess 85.7 bp (day-mean 105.6, 95% CI 87.9 to 124.4), net -242.5 bp
- confirmation: 88 rows, excess 80.8 bp (95% CI 37.2 to 157.9), net -274.2 bp
- lockbox (spent, report only): 367 rows, excess 56.8 bp, net -327.1 bp
- years {"2020": 132.7, "2021": 77.0, "2022": 149.4, "2023": 49.3, "2024": 74.9} | jitter [60.7, 107.6, 71.6, 90.4, 84.0, 82.2] | leave-one-year-out worst 73.8 bp

**D | D0 close -> worst low within 3 sessions vs the next open | selection | HIGHER depth 2**: pn_D_vol_yz_20 [std from the day's picks] < -0.5703 (bottom 30%) AND pr_D_n_5pct_up_252 < 0.3699 (bottom 30%) - t 16.66 (bar 10.72, FDR 0.00) (+1 identical: the same rows through equivalent features)
- discovery: 1371 rows, 627 days, excess 89.1 bp (day-mean 106.3, 95% CI 88.7 to 124.6), net -244.7 bp
- confirmation: 98 rows, excess 96.1 bp (95% CI 46.5 to 155.4), net -302.2 bp
- lockbox (spent, report only): 363 rows, excess 51.7 bp, net -341.4 bp
- years {"2020": 134.8, "2021": 78.9, "2022": 149.9, "2023": 51.7, "2024": 88.7} | jitter [63.6, 105.8, 77.5, 94.2, 88.2, 84.0] | leave-one-year-out worst 78.3 bp

**D | D0 close -> worst low within 5 sessions vs the next open | selection | HIGHER depth 3**: wl_s_atr14 [std from the day's picks] < -0.5638 (bottom 30%) AND pr_D_n_5pct_up_252 < 0.3699 (bottom 30%) AND pn_D_vol_yz_20 [std from the day's picks] < -0.5703 (bottom 30%) - t 16.65 (bar 10.68, FDR 0.00) (+3 identical: the same rows through equivalent features)
- discovery: 1196 rows, 609 days, excess 120.3 bp (day-mean 137.9, 95% CI 111.2 to 163.5), net -297.0 bp
- confirmation: 81 rows, excess 141.2 bp (95% CI 72.5 to 210.2), net -352.2 bp
- lockbox (spent, report only): 324 rows, excess 71.2 bp, net -408.6 bp
- years {"2020": 194.4, "2021": 113.6, "2022": 188.6, "2023": 60.4, "2024": 128.8} | jitter [94.6, 131.8, 114.4, 130.8, 111.7, 117.1, 88.9, 135.4, 113.5] | leave-one-year-out worst 103.6 bp

**D | D0 close -> best high within 1 session vs the next open | selection | LOWER depth 2**: pn_X_rank_D_atr_pct [std from the day's picks] < -0.5248 (bottom 30%) AND pn_D_vol_yz_50 < 0.02079 (bottom 20%) - t -16.64 (bar 10.72, FDR 0.00) (+4 identical: the same rows through equivalent features)
- discovery: 1143 rows, 454 days, excess -65.7 bp (day-mean -87.1, 95% CI -103.2 to -71.5), net 61.5 bp
- confirmation: 40 rows, excess -31.3 bp (95% CI -100.9 to 45.3), net 89.2 bp
- lockbox (spent, report only): 301 rows, excess -71.3 bp, net 112.8 bp
- years {"2020": -80.6, "2021": -97.4, "2022": -132.1, "2023": -38.8, "2024": -31.3} | jitter [-51.3, -79.7, -54.3, -90.2, -48.3, -62.4] | leave-one-year-out worst -56.2 bp

**D | D0 close -> best high within 10 sessions vs the next open | selection | LOWER depth 3**: pr_D_vol_yz_20 < 0.1773 (bottom 20%) AND pr_D_realvol_60 < 0.1809 (bottom 20%) AND pn_D_vol_yz_50 [std from the day's picks] < -0.5472 (bottom 30%) - t -16.64 (bar 10.68, FDR 0.00)
- discovery: 1001 rows, 414 days, excess -249.0 bp (day-mean -311.6, 95% CI -375.6 to -251.7), net 383.7 bp
- confirmation: 31 rows, excess -159.5 bp (95% CI -393.7 to -91.6), net 381.6 bp
- lockbox (spent, report only): 141 rows, excess -252.6 bp, net 376.4 bp
- years {"2020": -338.8, "2021": -370.8, "2022": -396.3, "2023": -136.9, "2024": -159.5} | jitter [-291.8, -231.8, -234.5, -220.9, -261.4, -241.9, -191.0, -276.5, -225.2] | leave-one-year-out worst -206.9 bp

**D | D0 close -> best high within 10 sessions vs the next open | selection | LOWER depth 3**: pn_D_vol_yz_50 [std from the day's picks] < -0.5472 (bottom 30%) AND pn_D_realvol_60 < 26.98 (bottom 20%) AND pr_D_vol_yz_50 < 0.2017 (bottom 20%) - t -16.63 (bar 10.68, FDR 0.00)
- discovery: 951 rows, 395 days, excess -249.9 bp (day-mean -331.3, 95% CI -402.6 to -258.9), net 355.8 bp
- confirmation: 32 rows, excess -163.1 bp (95% CI -410.5 to -85.2), net 382.6 bp
- lockbox (spent, report only): 148 rows, excess -241.2 bp, net 379.8 bp
- years {"2020": -368.5, "2021": -376.3, "2022": -412.4, "2023": -144.0, "2024": -163.1} | jitter [-186.9, -280.6, -223.4, -340.6, -201.4, -242.6, -298.6, -237.4, -237.1] | leave-one-year-out worst -210.2 bp

**D | D0 close -> worst low within 5 sessions vs the next open | selection | HIGHER depth 2**: pr_D_vol_yz_20 [std from the day's picks] < -0.551 (bottom 30%) AND zx_D_n_5pct_up_252 < -0.4856 (bottom 30%) - t 16.63 (bar 10.72, FDR 0.00)
- discovery: 1456 rows, 619 days, excess 103.7 bp (day-mean 128.0, 95% CI 104.5 to 153.4), net -299.6 bp
- confirmation: 86 rows, excess 100.5 bp (95% CI 51.6 to 181.9), net -347.5 bp
- lockbox (spent, report only): 366 rows, excess 66.3 bp, net -422.1 bp
- years {"2020": 167.4, "2021": 98.8, "2022": 176.5, "2023": 53.9, "2024": 86.9} | jitter [72.6, 131.0, 87.1, 101.5, 98.7, 100.4] | leave-one-year-out worst 87.3 bp

**D | D1 close -> touches -3% from the next open within 1 session (yes = 1) | selection | LOWER depth 3**: pn_X_z_D_atr_pct < -0.221 (bottom 30%) AND pn_X_rank_D_atr_pct [std from the day's picks] < -0.5286 (bottom 30%) AND pn_X_rank_D_realvol_20 [std from the day's picks] < -0.5451 (bottom 30%) - t -16.61 (bar 10.68, FDR 0.00) (+19 identical: the same rows through equivalent features)
- discovery: 1293 rows, 610 days, excess -1287.3 bp (day-mean -1493.4, 95% CI -1741.4 to -1245.1), net 637.9 bp
- confirmation: 85 rows, excess -1350.0 bp (95% CI -2373.3 to -643.8), net 553.2 bp
- lockbox (spent, report only): 277 rows, excess -1396.8 bp, net 470.4 bp
- years {"2020": -1385.2, "2021": -1592.7, "2022": -1807.3, "2023": -711.2, "2024": -1358.4} | jitter [-1429.4, -1251.0, -1154.5, -809.2, -1493.8, -1193.4, -943.7, -1447.8, -1156.8] | leave-one-year-out worst -1190.8 bp

## Strongest 25 per engine and family (whatever the verdict)

| engine | family | decided at | outcome | depth | verdict | t | pattern |
|---|---|---|---|---|---|---|---|
| D | selection | D2 | mae_1 | 2 | PASS | 19.05 | HIGHER pn_X_rank_D_range_pct [std from the day's picks] < -0.5803 (bottom 30%) AND js_mfe_o1 [1-day angle] < 16.4 deg |
| D | selection | D2 | mae_1 | 2 | PASS | 18.92 | HIGHER js_range [percentile among the day's picks] < 0.3333 (bottom 30%) AND js_mfe_o1 [1-day angle] < 16.4 deg |
| D | selection | D2 | mae_1 | 2 | PASS | 18.88 | HIGHER pn_X_z_D_range_pct [std from the day's picks] < -0.5897 (bottom 30%) AND js_mfe_o1 [1-day angle] < 16.4 deg |
| D | selection | D2 | mae_1 | 2 | PASS | 18.87 | HIGHER pn_D_range_pct [std from the day's picks] < -0.5874 (bottom 30%) AND js_mfe_o1 [1-day angle] < 16.4 deg |
| D | selection | D2 | mae_1 | 2 | PASS | 18.74 | HIGHER pn_D_range_pct [percentile among the day's picks] < 0.3333 (bottom 30%) AND js_mfe_o1 [1-day angle] < 16.4 deg |
| D | selection | D2 | mae_1 | 2 | PASS | 18.69 | HIGHER pr_rl_D_resistance1 [std from the day's picks] < -0.5944 (bottom 30%) AND js_mfe_o1 [1-day angle] < 16.4 deg |
| D | selection | D2 | mae_1 | 2 | PASS | 18.68 | HIGHER js_range [std from the day's picks] < -0.5847 (bottom 30%) AND js_mfe_o1 [1-day angle] < 16.4 deg |
| D | selection | D7 | mae_3 | 3 | PASS | 18.53 | HIGHER pn_D_realvol_60 [std from the day's picks] < -0.5327 (bottom 30%) AND pn_D_days_since_5pct_up [5-day angle] >= 0.6 deg AND pn_D_vol_yz_50 [std from the day's picks] < -0.5499 (bottom 30%) |
| D | selection | D7 | mae_3 | 3 | PASS | 18.46 | HIGHER pr_D_realvol_60 [std from the day's picks] < -0.5043 (bottom 30%) AND pn_D_days_since_5pct_up [5-day angle] >= 0.6 deg AND pn_D_vol_yz_50 [std from the day's picks] < -0.5499 (bottom 30%) |
| D | selection | D2 | mae_1 | 2 | PASS | 18.38 | HIGHER pr_rl_D_support1 [std from the day's picks] >= 0.5684 (top 30%) AND js_mfe_o1 [1-day angle] < 16.4 deg |
| D | selection | D1 | mae_2 | 2 | PASS | 18.37 | HIGHER pr_D_vol_yz_20 [std from the day's picks] < -0.5593 (bottom 30%) AND pn_D_range_pct [std from the day's picks] < -0.5822 (bottom 30%) |
| D | selection | D2 | mae_1 | 2 | PASS | 18.37 | HIGHER pr_rl_D_support2 [std from the day's picks] >= 0.5681 (top 30%) AND js_mfe_o1 [1-day angle] < 16.4 deg |
| D | selection | D2 | mae_1 | 3 | PASS | 18.36 | HIGHER pr_D_vol_yz_20 [std from the day's picks] < -0.556 (bottom 30%) AND js_mfe_o1 [1-day angle] < 16.4 deg AND pn_X_rank_D_atr_pct [std from the day's picks] < -0.5226 (bottom 30%) |
| D | selection | D7 | mae_3 | 3 | PASS | 18.34 | HIGHER pn_D_realvol_60 [std from the day's picks] < -0.5327 (bottom 30%) AND pn_D_days_since_5pct_up [5-day angle] >= 0.6 deg AND pr_D_vol_yz_50 [std from the day's picks] < -0.5187 (bottom 30%) |
| D | selection | D1 | mae_2 | 2 | PASS | 18.31 | HIGHER pr_D_vol_yz_20 [std from the day's picks] < -0.5593 (bottom 30%) AND js_range [std from the day's picks] < -0.5795 (bottom 30%) |
| D | selection | D2 | mae_1 | 3 | PASS | 18.29 | HIGHER pr_D_vol_yz_20 [std from the day's picks] < -0.556 (bottom 30%) AND js_mfe_o1 [1-day angle] < 16.4 deg AND pn_X_z_D_atr_pct [std from the day's picks] < -0.5666 (bottom 30%) |
| D | selection | D3 | mae_1 | 3 | PASS | 18.28 | HIGHER pr_D_vol_yz_20 [std from the day's picks] < -0.5525 (bottom 30%) AND pn_X_rank_D_atr_pct [std from the day's picks] < -0.5359 (bottom 30%) AND pn_X_rank_D_range_pct [std from the day's picks] < -0.5913 (bottom 30%) |
| D | selection | D1 | mae_2 | 2 | PASS | 18.28 | HIGHER pr_D_vol_yz_20 [std from the day's picks] < -0.5593 (bottom 30%) AND pn_X_rank_D_atr_pct [std from the day's picks] < -0.5286 (bottom 30%) |
| D | selection | D2 | mae_1 | 3 | PASS | 18.28 | HIGHER pr_D_vol_yz_20 [std from the day's picks] < -0.556 (bottom 30%) AND js_mfe_o1 [1-day angle] < 16.4 deg AND pn_D_atr_pct [std from the day's picks] < -0.5637 (bottom 30%) |
| D | selection | D1 | mae_2 | 2 | PASS | 18.27 | HIGHER pr_D_vol_yz_20 [std from the day's picks] < -0.5593 (bottom 30%) AND pn_X_z_D_range_pct [std from the day's picks] < -0.5873 (bottom 30%) |
| D | selection | D3 | mae_1 | 3 | PASS | 18.26 | HIGHER pr_D_vol_yz_20 [std from the day's picks] < -0.5525 (bottom 30%) AND pn_X_rank_D_atr_pct [std from the day's picks] < -0.5359 (bottom 30%) AND pr_rl_D_support1 [std from the day's picks] >= 0.5871 (top 30%) |
| D | selection | D7 | mae_1 | 2 | PASS | 18.20 | HIGHER rl_D_support1 [percentile among the day's picks] >= 0.7778 (top 30%) AND pn_D_vol_yz_50 [percentile among the day's picks] < 0.3333 (bottom 30%) |
| D | selection | D2 | mae_1 | 2 | PASS | 18.20 | HIGHER rl_D_support1 [std from the day's picks] >= 0.5802 (top 30%) AND js_mfe_o1 [1-day angle] < 16.4 deg |
| D | selection | D7 | mae_3 | 3 | PASS | 18.17 | HIGHER pr_D_vol_yz_50 [std from the day's picks] < -0.5187 (bottom 30%) AND pn_D_days_since_5pct_up [5-day angle] >= 0.6 deg AND pr_D_realvol_60 [std from the day's picks] < -0.5043 (bottom 30%) |
| D | selection | D5 | mae_5 | 3 | PASS | 18.16 | HIGHER pr_D_realvol_60 [std from the day's picks] < -0.5015 (bottom 30%) AND pn_D_n_5pct_up_60 [5-day angle] >= 0.0 deg and < 3.7 deg AND pr_D_vol_yz_20 [std from the day's picks] < -0.5395 (bottom 30%) |
| D | timing | D2 | dn8_day_5 | 2 | WATCH | -12.27 | LOWER tree_cutoff = 0.0575163 AND mk_small_up50 = 1 |
| D | timing | D0 | dn8_day_5 | 2 | FAIL | -12.21 | LOWER tree_cutoff = 0.0575163 AND mk_small_up50 = 1 |
| D | timing | D0 | dn8_day_5 | 2 | FAIL | -12.18 | LOWER tree_cutoff = 0.0575163 AND mk_mid_up50 = 1 |
| D | timing | D3 | dn8_day_5 | 2 | WATCH | -12.18 | LOWER tree_cutoff = 0.0575163 AND mk_small_up50 = 1 |
| D | timing | D1 | dn8_day_5 | 2 | WATCH | -12.16 | LOWER tree_cutoff = 0.0575163 AND mk_small_up50 = 1 |
| D | timing | D2 | dn8_day_5 | 2 | WATCH | -12.10 | LOWER tree_cutoff = 0.0575163 AND mk_mid_up50 = 1 |
| D | timing | D3 | dn5_day_1 | 2 | WATCH | -12.09 | LOWER tree_cutoff = 0.0575163 AND mk_small_up50 = 1 |
| D | timing | D6 | dn8_day_5 | 2 | WATCH | -12.06 | LOWER tree_cutoff = 0.0575163 AND mk_small_up50 = 1 |
| D | timing | D4 | dn8_day_5 | 2 | WATCH | -12.06 | LOWER tree_cutoff = 0.0575163 AND mk_small_up50 = 1 |
| D | timing | D5 | dn8_day_5 | 2 | WATCH | -12.05 | LOWER tree_cutoff = 0.0575163 AND mk_small_up50 = 1 |
| D | timing | D3 | dn5_day_1 | 2 | WATCH | -12.02 | LOWER tree_cutoff = 0.0575163 AND mk_mid_up50 = 1 |
| D | timing | D9 | dn8_day_5 | 2 | WATCH | -12.01 | LOWER tree_cutoff = 0.0575163 AND mk_small_up50 = 1 |
| D | timing | D9 | mae_10 | 2 | WATCH | 12.01 | HIGHER tree_cutoff = 0.0575163 AND mk_small_up50 = 1 |
| D | timing | D0 | mae_10 | 2 | FAIL | 12.00 | HIGHER tree_cutoff = 0.0575163 AND mk_small_up50 = 1 |
| D | timing | D0 | dn5_day_1 | 2 | FAIL | -12.00 | LOWER tree_cutoff = 0.0575163 AND mk_mid_up50 = 1 |
| D | timing | D3 | dn8_day_5 | 2 | WATCH | -11.98 | LOWER tree_cutoff = 0.0575163 AND mk_mid_up50 = 1 |
| D | timing | D0 | mae_10 | 2 | FAIL | 11.98 | HIGHER tree_cutoff = 0.0575163 AND mk_mid_up50 = 1 |
| D | timing | D7 | dn8_day_5 | 2 | WATCH | -11.98 | LOWER tree_cutoff = 0.0575163 AND mk_small_up50 = 1 |
| D | timing | D7 | mae_10 | 2 | WATCH | 11.98 | HIGHER tree_cutoff = 0.0575163 AND mk_small_up50 = 1 |
| D | timing | D0 | dn5_day_1 | 2 | FAIL | -11.97 | LOWER tree_cutoff = 0.0575163 AND mk_small_up50 = 1 |
| D | timing | D1 | mae_10 | 2 | WATCH | 11.96 | HIGHER tree_cutoff = 0.0575163 AND mk_small_up50 = 1 |
| D | timing | D6 | mae_10 | 2 | WATCH | 11.94 | HIGHER tree_cutoff = 0.0575163 AND mk_small_up50 = 1 |
| D | timing | D3 | mae_10 | 2 | WATCH | 11.94 | HIGHER tree_cutoff = 0.0575163 AND mk_small_up50 = 1 |
| D | timing | D4 | mae_10 | 2 | FAIL | 11.93 | HIGHER tree_cutoff = 0.0575163 AND mk_small_up50 = 1 |
| D | timing | D2 | mae_10 | 2 | FAIL | 11.93 | HIGHER tree_cutoff = 0.0575163 AND mk_small_up50 = 1 |
| ENS | selection | D0 | gap_next | 2 | PASS | -13.83 | LOWER pr_rl_low >= 0.9321 (top 10%) AND rl_D_ema100 [1-day angle] >= 6.5 deg (top 20%) |
| ENS | selection | D0 | gap_next | 2 | PASS | -13.83 | LOWER pr_rl_low >= 0.9321 (top 10%) AND rl_D_ema20 [1-day angle] >= 14.4 deg (top 20%) |
| ENS | selection | D0 | gap_next | 2 | PASS | -13.81 | LOWER pr_rl_low >= 0.9321 (top 10%) AND rl_D_ema50 [1-day angle] >= 9.4 deg (top 20%) |
| ENS | selection | D0 | gap_next | 2 | PASS | -13.80 | LOWER pr_rl_low >= 0.9321 (top 10%) AND rl_D_sma20 [1-day angle] >= 8.1 deg (top 30%) |
| ENS | selection | D0 | gap_next | 2 | PASS | -13.76 | LOWER pr_rl_low >= 0.9321 (top 10%) AND rl_D_sma50 [1-day angle] >= 8.4 deg (top 20%) |
| ENS | selection | D0 | gap_next | 1 | PASS | -13.49 | LOWER rl_low >= -0.003099 (top 10%) |
| ENS | selection | D0 | gap_next | 3 | PASS | -13.33 | LOWER zx_rl_low >= 0.8263 (top 10%) AND rl_D_sma50 [1-day angle] >= 8.4 deg (top 20%) AND rl_low >= -0.003099 (top 10%) |
| ENS | selection | D0 | gap_next | 3 | PASS | -13.27 | LOWER zx_rl_low >= 0.8263 (top 10%) AND pn_D_dist_from_52wh [1-day angle] < -3.6 deg (bottom 20%) AND rl_low >= -0.003099 (top 10%) |
| ENS | selection | D0 | gap_next | 2 | PASS | -13.27 | LOWER rl_low [percentile among the day's picks] >= 0.85 (top 20%) AND rl_D_sma20 [1-day angle] >= 8.1 deg (top 30%) |
| ENS | selection | D0 | gap_next | 2 | PASS | -13.25 | LOWER rl_low [percentile among the day's picks] >= 0.85 (top 20%) AND rl_D_ema100 [1-day angle] >= 6.5 deg (top 20%) |
| ENS | selection | D0 | gap_next | 2 | PASS | -13.22 | LOWER rl_low [percentile among the day's picks] >= 0.85 (top 20%) AND pn_D_ema20_angle_deg [1-day angle] < -10.0 deg (bottom 30%) |
| ENS | selection | D0 | gap_next | 2 | PASS | -13.20 | LOWER rl_low [percentile among the day's picks] >= 0.85 (top 20%) AND rl_D_ema50 [1-day angle] >= 9.4 deg (top 20%) |
| ENS | selection | D0 | gap_next | 2 | PASS | -13.13 | LOWER rl_low [percentile among the day's picks] >= 0.85 (top 20%) AND rl_D_sma50 [1-day angle] >= 8.4 deg (top 20%) |
| ENS | selection | D0 | gap_next | 1 | PASS | -13.09 | LOWER pr_rl_low >= 0.9321 (top 10%) |
| ENS | selection | D0 | gap_next | 2 | PASS | -13.05 | LOWER rl_low [percentile among the day's picks] >= 0.85 (top 20%) AND rl_D_ema20 [1-day angle] >= 14.4 deg (top 20%) |
| ENS | selection | D0 | gap_next | 2 | PASS | -12.84 | LOWER zx_rl_low >= 0.8263 (top 10%) AND rl_D_ema20 [1-day angle] >= 14.4 deg (top 20%) |
| ENS | selection | D0 | gap_next | 2 | PASS | -12.81 | LOWER zx_rl_low >= 0.8263 (top 10%) AND rl_D_ema100 [1-day angle] >= 6.5 deg (top 20%) |
| ENS | selection | D0 | gap_next | 2 | PASS | -12.77 | LOWER rl_low [percentile among the day's picks] >= 0.85 (top 20%) AND rl_D_sma20 [1-day angle] >= 13.8 deg (top 20%) |
| ENS | selection | D0 | gap_next | 2 | PASS | -12.75 | LOWER zx_rl_low >= 0.8263 (top 10%) AND rl_D_ema50 [1-day angle] >= 9.4 deg (top 20%) |
| ENS | selection | D0 | gap_next | 2 | PASS | -12.74 | LOWER rl_low [percentile among the day's picks] >= 0.85 (top 20%) AND pn_X_z_D_gap_pct [std from the day's picks] < -0.4477 (bottom 30%) |
| ENS | selection | D0 | gap_next | 2 | PASS | -12.72 | LOWER zx_rl_low >= 0.8263 (top 10%) AND rl_D_sma20 [1-day angle] >= 8.1 deg (top 30%) |
| ENS | selection | D0 | gap_next | 2 | PASS | -12.66 | LOWER zx_rl_low >= 0.8263 (top 10%) AND rl_D_sma50 [1-day angle] >= 8.4 deg (top 20%) |
| ENS | selection | D0 | gap_next | 2 | PASS | -12.63 | LOWER zx_rl_low >= 0.8263 (top 10%) AND pn_D_ema20_angle_deg [1-day angle] < -10.0 deg (bottom 30%) |
| ENS | selection | D0 | gap_next | 2 | PASS | -12.62 | LOWER zx_rl_low >= 0.8263 (top 10%) AND pn_D_dist_from_52wh [1-day angle] < -3.6 deg (bottom 20%) |
| ENS | selection | D0 | gap_next | 2 | PASS | -12.47 | LOWER pr_rl_D_support1 [std from the day's picks] >= 0.6069 (top 30%) AND js_gap [std from the day's picks] < -0.4464 (bottom 30%) |
| ENS | timing | D0 | gap_next | 1 | FAIL | 6.97 | HIGHER sc_STAGED2_20260929_002_n [1-day angle] < -0.8 deg (bottom 30%) |
| ENS | timing | D0 | gap_next | 1 | FAIL | 6.57 | HIGHER sc_STAGED2_20260929_002_n [1-day angle] < -1.2 deg (bottom 20%) |
| ENS | timing | D0 | gap_next | 2 | FAIL | 6.43 | HIGHER mk_mid_intraday >= 0.003439 (top 30%) AND mk_mid_up50 = 1 |
| ENS | timing | D0 | gap_next | 2 | FAIL | 6.17 | HIGHER mk_small_intraday >= 0.004505 (top 20%) AND mk_mid_up50 = 1 |
| ENS | timing | D0 | gap_next | 2 | FAIL | 6.10 | HIGHER mk_mid_intraday >= 0.003439 (top 30%) AND mk_nifty_up50 = 1 |
| ENS | timing | D0 | gap_next | 2 | FAIL | 6.09 | HIGHER mk_mid_intraday >= 0.003439 (top 30%) AND mk_small_up50 = 1 |
| ENS | timing | D0 | gap_next | 2 | FAIL | 6.03 | HIGHER mk_small_intraday >= 0.004505 (top 20%) AND mk_small_up50 = 1 |
| ENS | timing | D0 | gap_next | 1 | FAIL | 6.01 | HIGHER sc_STAGED2_20260929_002_n [5-day angle] < -0.2 deg (bottom 30%) |
| ENS | timing | D0 | to_d10 | 2 | FAIL | 5.92 | HIGHER mk_nifty_vs_ma50 >= 0.0546 (top 20%) AND mk_nifty_ret20 >= 0.04035 (top 30%) |
| ENS | timing | D0 | gap_next | 2 | FAIL | 5.91 | HIGHER mk_small_intraday >= 0.004505 (top 20%) AND mk_nifty_up50 = 1 |
| ENS | timing | D0 | gap_next | 2 | FAIL | 5.84 | HIGHER mk_ad_ratio >= 0.6283 (top 20%) AND wl_pre_prev_high_stress = 0 |
| ENS | timing | D0 | gap_next | 2 | FAIL | 5.81 | HIGHER mk_mid_vs_ma50 [5-day angle] >= 2.8 deg (top 30%) AND pn_USDINR_stale [1-day angle] >= 0.1 deg |
| ENS | timing | D0 | gap_next | 2 | FAIL | 5.80 | HIGHER pn_NIFTYMIDCAP150_ret_1d >= 0.00657 (top 30%) AND mk_mid_up50 = 1 |
| ENS | timing | D0 | gap_next | 1 | FAIL | 5.79 | HIGHER sc_STAGED2_20260929_002_n [3-day angle] < -0.3 deg (bottom 30%) |
| ENS | timing | D0 | gap_next | 2 | FAIL | 5.78 | HIGHER mk_mid_intraday >= 0.005889 (top 20%) AND mk_small_up50 = 1 |
| ENS | timing | D0 | gap_next | 2 | FAIL | 5.78 | HIGHER mk_small_intraday >= 0.004505 (top 20%) AND wl_pre_prev_high_stress = 0 |
| ENS | timing | D0 | gap_next | 2 | FAIL | 5.74 | HIGHER mk_small_ret20 [1-day angle] >= 5.0 deg (top 30%) AND pn_NIFTYMIDCAP150_ret_1d >= 0.00657 (top 30%) |
| ENS | timing | D0 | gap_next | 2 | FAIL | 5.70 | HIGHER mk_small_vs_ma50 [5-day angle] >= 2.4 deg (top 30%) AND mk_small_up50 = 1 |
| ENS | timing | D0 | gap_next | 2 | FAIL | 5.70 | HIGHER mk_mid_intraday >= 0.003439 (top 30%) AND wl_pre_prev_high_stress = 0 |
| ENS | timing | D0 | gap_next | 2 | FAIL | 5.69 | HIGHER mk_small_vs_ma50 [5-day angle] >= 2.4 deg (top 30%) AND mk_mid_up50 = 1 |
| ENS | timing | D0 | gap_next | 1 | FAIL | 5.69 | HIGHER sc_STAGED2_20260929_002_n [5-day angle] < -0.4 deg (bottom 20%) |
| ENS | timing | D0 | gap_next | 2 | FAIL | 5.69 | HIGHER mk_mid_vs_ma50 [5-day angle] >= 2.8 deg (top 30%) AND pn_USDINR_stale [5-day angle] >= 0.1 deg |
| ENS | timing | D0 | gap_next | 2 | FAIL | 5.67 | HIGHER mk_mid_intraday >= 0.005889 (top 20%) AND mk_mid_up50 = 1 |
| ENS | timing | D0 | gap_next | 2 | FAIL | 5.66 | HIGHER mk_small_intraday >= 0.002543 (top 30%) AND mk_nifty_up50 = 1 |
| ENS | timing | D0 | to_d10 | 1 | FAIL | 5.64 | HIGHER mk_nifty_vs_ma50 >= 0.0546 (top 20%) |

Run: {"D": {"D0": {"rows": 15819, "forms": 6732, "conditions": 92210, "disc": 9639, "conf": 2762, "lock": 3198, "calendar_like_values_dropped": ["pn_X_universe_size", "pr_X_universe_size", "pr_MKT_D_realvol_20", "pr_MKT_D_rsi14", "pr_MKT_D_adx14", "pr_MKT_D_dist_from_52wh", "pr_MKT_D_drawdown_252", "pr_NIFTYBANK_close", "pr_NIFTYBANK_ret_1d", "pr_NIFTY500_close", "pr_NIFTY500_ret_1d", "pr_NIFTYMIDCAP150_close", "pr_NIFTYMIDCAP150_ret_1d", "pr_NIFTYSMLCAP250_close", "pr_NIFTYSMLCAP250_ret_1d", "pr_INDIAVIX_close", "pr_INDIAVIX_ret_1d", "pr_NIFTYAUTO_close", "pr_NIFTYAUTO_ret_1d", "pr_NIFTYFMCG_close", "pr_NIFTYFMCG_ret_1d", "pr_NIFTYIT_close", "pr_NIFTYIT_ret_1d", "pr_NIFTYMETAL_close", "pr_NIFTYMETAL_ret_1d", "pr_NIFTYPHARMA_close", "pr_NIFTYPHARMA_ret_1d", "pr_NIFTYREALTY_close", "pr_NIFTYREALTY_ret_1d", "pr_NIFTYENERGY_close", "pr_NIFTYENERGY_ret_1d", "pr_NIFTYPSUBANK_close", "pr_NIFTYPSUBANK_ret_1d", "pr_NIFTYFINSERVICE_close", "pr_NIFTYFINSERVICE_ret_1d", "pr_NIFTYMEDIA_close", "pr_NIFTYMEDIA_ret_1d", "pr_NIFTYCONSUMPTION_close", "pr_NIFTYCONSUMPTION_ret_1d", "pr_NIFTYINFRA_close", "pr_NIFTYINFRA_stale", "pr_NIFTYINFRA_ret_1d", "pr_USDINR_close", "pr_USDINR_stale", "pr_USDINR_ret_1d", "pr_CRUDEOIL_close", "pr_CRUDEOIL_ret_1d", "pr_GOLD_close", "pr_GOLD_stale", "pr_GOLD_ret_1d", "sc_STAGED2_20260929_002_n", "sc_STAGED_20260928_001_n", "sc_STAGEDC_20260929_001_n", "sc_STAGEDXC_20260929_001_n", "sc_STAGEDXE_20260929_001_n", "mk_vix", "mk_ad_n", "wl_pre_prev_date", "wl_pre_ad_n", "wl_pre_vix", "pm_pred_mfe_q50", "pm_pred_mfe_q80", "pm_prob_big"]}, "D1": {"rows": 15819, "forms": 6752, "conditions": 92425, "disc": 9629, "conf": 2762, "lock": 3208, "calendar_like_values_dropped": ["pn_X_universe_size", "pr_X_universe_size", "pr_MKT_D_realvol_20", "pr_MKT_D_rsi14", "pr_MKT_D_adx14", "pr_MKT_D_dist_from_52wh", "pr_MKT_D_drawdown_252", "pr_NIFTYBANK_close", "pr_NIFTYBANK_ret_1d", "pr_NIFTY500_close", "pr_NIFTY500_ret_1d", "pr_NIFTYMIDCAP150_close", "pr_NIFTYMIDCAP150_ret_1d", "pr_NIFTYSMLCAP250_close", "pr_NIFTYSMLCAP250_ret_1d", "pr_INDIAVIX_close", "pr_INDIAVIX_ret_1d", "pr_NIFTYAUTO_close", "pr_NIFTYAUTO_ret_1d", "pr_NIFTYFMCG_close", "pr_NIFTYFMCG_ret_1d", "pr_NIFTYIT_close", "pr_NIFTYIT_ret_1d", "pr_NIFTYMETAL_close", "pr_NIFTYMETAL_ret_1d", "pr_NIFTYPHARMA_close", "pr_NIFTYPHARMA_ret_1d", "pr_NIFTYREALTY_close", "pr_NIFTYREALTY_ret_1d", "pr_NIFTYENERGY_close", "pr_NIFTYENERGY_ret_1d", "pr_NIFTYPSUBANK_close", "pr_NIFTYPSUBANK_ret_1d", "pr_NIFTYFINSERVICE_close", "pr_NIFTYFINSERVICE_ret_1d", "pr_NIFTYMEDIA_close", "pr_NIFTYMEDIA_ret_1d", "pr_NIFTYCONSUMPTION_close", "pr_NIFTYCONSUMPTION_ret_1d", "pr_NIFTYINFRA_close", "pr_NIFTYINFRA_stale", "pr_NIFTYINFRA_ret_1d", "pr_USDINR_close", "pr_USDINR_stale", "pr_USDINR_ret_1d", "pr_CRUDEOIL_close", "pr_CRUDEOIL_ret_1d", "pr_GOLD_close", "pr_GOLD_stale", "pr_GOLD_ret_1d", "sc_STAGED2_20260929_002_n", "sc_STAGED_20260928_001_n", "sc_STAGEDC_20260929_001_n", "sc_STAGEDXC_20260929_001_n", "sc_STAGEDXE_20260929_001_n", "mk_vix", "mk_ad_n", "wl_pre_prev_date", "wl_pre_ad_n", "wl_pre_vix", "pm_pred_mfe_q50", "pm_pred_mfe_q80", "pm_prob_big"]}, "D2": {"rows": 15819, "forms": 6776, "conditions": 92631, "disc": 9619, "conf": 2762, "lock": 3218, "calendar_like_values_dropped": ["pn_X_universe_size", "pr_X_universe_size", "pr_MKT_D_realvol_20", "pr_MKT_D_rsi14", "pr_MKT_D_adx14", "pr_MKT_D_dist_from_52wh", "pr_MKT_D_drawdown_252", "pr_NIFTYBANK_close", "pr_NIFTYBANK_ret_1d", "pr_NIFTY500_close", "pr_NIFTY500_ret_1d", "pr_NIFTYMIDCAP150_close", "pr_NIFTYMIDCAP150_ret_1d", "pr_NIFTYSMLCAP250_close", "pr_NIFTYSMLCAP250_ret_1d", "pr_INDIAVIX_close", "pr_INDIAVIX_ret_1d", "pr_NIFTYAUTO_close", "pr_NIFTYAUTO_ret_1d", "pr_NIFTYFMCG_close", "pr_NIFTYFMCG_ret_1d", "pr_NIFTYIT_close", "pr_NIFTYIT_ret_1d", "pr_NIFTYMETAL_close", "pr_NIFTYMETAL_ret_1d", "pr_NIFTYPHARMA_close", "pr_NIFTYPHARMA_ret_1d", "pr_NIFTYREALTY_close", "pr_NIFTYREALTY_ret_1d", "pr_NIFTYENERGY_close", "pr_NIFTYENERGY_ret_1d", "pr_NIFTYPSUBANK_close", "pr_NIFTYPSUBANK_ret_1d", "pr_NIFTYFINSERVICE_close", "pr_NIFTYFINSERVICE_ret_1d", "pr_NIFTYMEDIA_close", "pr_NIFTYMEDIA_ret_1d", "pr_NIFTYCONSUMPTION_close", "pr_NIFTYCONSUMPTION_ret_1d", "pr_NIFTYINFRA_close", "pr_NIFTYINFRA_stale", "pr_NIFTYINFRA_ret_1d", "pr_USDINR_close", "pr_USDINR_stale", "pr_USDINR_ret_1d", "pr_CRUDEOIL_close", "pr_CRUDEOIL_ret_1d", "pr_GOLD_close", "pr_GOLD_stale", "pr_GOLD_ret_1d", "sc_STAGED2_20260929_002_n", "sc_STAGED_20260928_001_n", "sc_STAGEDC_20260929_001_n", "sc_STAGEDXC_20260929_001_n", "sc_STAGEDXE_20260929_001_n", "mk_vix", "mk_ad_n", "wl_pre_prev_date", "wl_pre_ad_n", "wl_pre_vix", "pm_pred_mfe_q50", "pm_pred_mfe_q80", "pm_prob_big"]}, "D3": {"rows": 15819, "forms": 6781, "conditions": 92720, "disc": 9609, "conf": 2762, "lock": 3228, "calendar_like_values_dropped": ["pn_X_universe_size", "pr_X_universe_size", "pr_MKT_D_realvol_20", "pr_MKT_D_rsi14", "pr_MKT_D_adx14", "pr_MKT_D_dist_from_52wh", "pr_MKT_D_drawdown_252", "pr_NIFTYBANK_close", "pr_NIFTYBANK_ret_1d", "pr_NIFTY500_close", "pr_NIFTY500_ret_1d", "pr_NIFTYMIDCAP150_close", "pr_NIFTYMIDCAP150_ret_1d", "pr_NIFTYSMLCAP250_close", "pr_NIFTYSMLCAP250_ret_1d", "pr_INDIAVIX_close", "pr_INDIAVIX_ret_1d", "pr_NIFTYAUTO_close", "pr_NIFTYAUTO_ret_1d", "pr_NIFTYFMCG_close", "pr_NIFTYFMCG_ret_1d", "pr_NIFTYIT_close", "pr_NIFTYIT_ret_1d", "pr_NIFTYMETAL_close", "pr_NIFTYMETAL_ret_1d", "pr_NIFTYPHARMA_close", "pr_NIFTYPHARMA_ret_1d", "pr_NIFTYREALTY_close", "pr_NIFTYREALTY_ret_1d", "pr_NIFTYENERGY_close", "pr_NIFTYENERGY_ret_1d", "pr_NIFTYPSUBANK_close", "pr_NIFTYPSUBANK_ret_1d", "pr_NIFTYFINSERVICE_close", "pr_NIFTYFINSERVICE_ret_1d", "pr_NIFTYMEDIA_close", "pr_NIFTYMEDIA_ret_1d", "pr_NIFTYCONSUMPTION_close", "pr_NIFTYCONSUMPTION_ret_1d", "pr_NIFTYINFRA_close", "pr_NIFTYINFRA_stale", "pr_NIFTYINFRA_ret_1d", "pr_USDINR_close", "pr_USDINR_stale", "pr_USDINR_ret_1d", "pr_CRUDEOIL_close", "pr_CRUDEOIL_ret_1d", "pr_GOLD_close", "pr_GOLD_stale", "pr_GOLD_ret_1d", "sc_STAGED2_20260929_002_n", "sc_STAGED_20260928_001_n", "sc_STAGEDC_20260929_001_n", "sc_STAGEDXC_20260929_001_n", "sc_STAGEDXE_20260929_001_n", "mk_vix", "mk_ad_n", "wl_pre_prev_date", "wl_pre_ad_n", "wl_pre_vix", "pm_pred_mfe_q50", "pm_pred_mfe_q80", "pm_prob_big"]}, "D4": {"rows": 15819, "forms": 6785, "conditions": 92796, "disc": 9599, "conf": 2762, "lock": 3238, "calendar_like_values_dropped": ["pn_X_universe_size", "pr_X_universe_size", "pr_MKT_D_realvol_20", "pr_MKT_D_rsi14", "pr_MKT_D_adx14", "pr_MKT_D_dist_from_52wh", "pr_MKT_D_drawdown_252", "pr_NIFTYBANK_close", "pr_NIFTYBANK_ret_1d", "pr_NIFTY500_close", "pr_NIFTY500_ret_1d", "pr_NIFTYMIDCAP150_close", "pr_NIFTYMIDCAP150_ret_1d", "pr_NIFTYSMLCAP250_close", "pr_NIFTYSMLCAP250_ret_1d", "pr_INDIAVIX_close", "pr_INDIAVIX_ret_1d", "pr_NIFTYAUTO_close", "pr_NIFTYAUTO_ret_1d", "pr_NIFTYFMCG_close", "pr_NIFTYFMCG_ret_1d", "pr_NIFTYIT_close", "pr_NIFTYIT_ret_1d", "pr_NIFTYMETAL_close", "pr_NIFTYMETAL_ret_1d", "pr_NIFTYPHARMA_close", "pr_NIFTYPHARMA_ret_1d", "pr_NIFTYREALTY_close", "pr_NIFTYREALTY_ret_1d", "pr_NIFTYENERGY_close", "pr_NIFTYENERGY_ret_1d", "pr_NIFTYPSUBANK_close", "pr_NIFTYPSUBANK_ret_1d", "pr_NIFTYFINSERVICE_close", "pr_NIFTYFINSERVICE_ret_1d", "pr_NIFTYMEDIA_close", "pr_NIFTYMEDIA_ret_1d", "pr_NIFTYCONSUMPTION_close", "pr_NIFTYCONSUMPTION_ret_1d", "pr_NIFTYINFRA_close", "pr_NIFTYINFRA_stale", "pr_NIFTYINFRA_ret_1d", "pr_USDINR_close", "pr_USDINR_stale", "pr_USDINR_ret_1d", "pr_CRUDEOIL_close", "pr_CRUDEOIL_ret_1d", "pr_GOLD_close", "pr_GOLD_stale", "pr_GOLD_ret_1d", "sc_STAGED2_20260929_002_n", "sc_STAGED_20260928_001_n", "sc_STAGEDC_20260929_001_n", "sc_STAGEDXC_20260929_001_n", "sc_STAGEDXE_20260929_001_n", "mk_vix", "mk_ad_n", "wl_pre_prev_date", "wl_pre_ad_n", "wl_pre_vix", "pm_pred_mfe_q50", "pm_pred_mfe_q80", "pm_prob_big"]}, "D5": {"rows": 15819, "forms": 6787, "conditions": 92840, "disc": 9589, "conf": 2762, "lock": 3248, "calendar_like_values_dropped": ["pn_X_universe_size", "pr_X_universe_size", "pr_MKT_D_realvol_20", "pr_MKT_D_rsi14", "pr_MKT_D_adx14", "pr_MKT_D_dist_from_52wh", "pr_MKT_D_drawdown_252", "pr_NIFTYBANK_close", "pr_NIFTYBANK_ret_1d", "pr_NIFTY500_close", "pr_NIFTY500_ret_1d", "pr_NIFTYMIDCAP150_close", "pr_NIFTYMIDCAP150_ret_1d", "pr_NIFTYSMLCAP250_close", "pr_NIFTYSMLCAP250_ret_1d", "pr_INDIAVIX_close", "pr_INDIAVIX_ret_1d", "pr_NIFTYAUTO_close", "pr_NIFTYAUTO_ret_1d", "pr_NIFTYFMCG_close", "pr_NIFTYFMCG_ret_1d", "pr_NIFTYIT_close", "pr_NIFTYIT_ret_1d", "pr_NIFTYMETAL_close", "pr_NIFTYMETAL_ret_1d", "pr_NIFTYPHARMA_close", "pr_NIFTYPHARMA_ret_1d", "pr_NIFTYREALTY_close", "pr_NIFTYREALTY_ret_1d", "pr_NIFTYENERGY_close", "pr_NIFTYENERGY_ret_1d", "pr_NIFTYPSUBANK_close", "pr_NIFTYPSUBANK_ret_1d", "pr_NIFTYFINSERVICE_close", "pr_NIFTYFINSERVICE_ret_1d", "pr_NIFTYMEDIA_close", "pr_NIFTYMEDIA_ret_1d", "pr_NIFTYCONSUMPTION_close", "pr_NIFTYCONSUMPTION_ret_1d", "pr_NIFTYINFRA_close", "pr_NIFTYINFRA_stale", "pr_NIFTYINFRA_ret_1d", "pr_USDINR_close", "pr_USDINR_stale", "pr_USDINR_ret_1d", "pr_CRUDEOIL_close", "pr_CRUDEOIL_ret_1d", "pr_GOLD_close", "pr_GOLD_stale", "pr_GOLD_ret_1d", "sc_STAGED2_20260929_002_n", "sc_STAGED_20260928_001_n", "sc_STAGEDC_20260929_001_n", "sc_STAGEDXC_20260929_001_n", "sc_STAGEDXE_20260929_001_n", "mk_vix", "mk_ad_n", "wl_pre_prev_date", "wl_pre_ad_n", "wl_pre_vix", "pm_pred_mfe_q80", "pm_prob_big"]}, "D6": {"rows": 15819, "forms": 6799, "conditions": 92965, "disc": 9579, "conf": 2762, "lock": 3258, "calendar_like_values_dropped": ["pn_X_universe_size", "pr_X_universe_size", "pr_MKT_D_realvol_20", "pr_MKT_D_rsi14", "pr_MKT_D_adx14", "pr_MKT_D_dist_from_52wh", "pr_MKT_D_drawdown_252", "pr_NIFTYBANK_close", "pr_NIFTYBANK_ret_1d", "pr_NIFTY500_close", "pr_NIFTY500_ret_1d", "pr_NIFTYMIDCAP150_close", "pr_NIFTYMIDCAP150_ret_1d", "pr_NIFTYSMLCAP250_close", "pr_NIFTYSMLCAP250_ret_1d", "pr_INDIAVIX_close", "pr_INDIAVIX_ret_1d", "pr_NIFTYAUTO_close", "pr_NIFTYAUTO_ret_1d", "pr_NIFTYFMCG_close", "pr_NIFTYFMCG_ret_1d", "pr_NIFTYIT_close", "pr_NIFTYIT_ret_1d", "pr_NIFTYMETAL_close", "pr_NIFTYMETAL_ret_1d", "pr_NIFTYPHARMA_close", "pr_NIFTYPHARMA_ret_1d", "pr_NIFTYREALTY_close", "pr_NIFTYREALTY_ret_1d", "pr_NIFTYENERGY_close", "pr_NIFTYENERGY_ret_1d", "pr_NIFTYPSUBANK_close", "pr_NIFTYPSUBANK_ret_1d", "pr_NIFTYFINSERVICE_close", "pr_NIFTYFINSERVICE_ret_1d", "pr_NIFTYMEDIA_close", "pr_NIFTYMEDIA_ret_1d", "pr_NIFTYCONSUMPTION_close", "pr_NIFTYCONSUMPTION_ret_1d", "pr_NIFTYINFRA_close", "pr_NIFTYINFRA_stale", "pr_NIFTYINFRA_ret_1d", "pr_USDINR_close", "pr_USDINR_stale", "pr_USDINR_ret_1d", "pr_CRUDEOIL_close", "pr_CRUDEOIL_ret_1d", "pr_GOLD_close", "pr_GOLD_stale", "pr_GOLD_ret_1d", "sc_STAGED2_20260929_002_n", "sc_STAGED_20260928_001_n", "sc_STAGEDC_20260929_001_n", "sc_STAGEDXC_20260929_001_n", "sc_STAGEDXE_20260929_001_n", "mk_vix", "mk_ad_n", "wl_pre_prev_date", "wl_pre_ad_n", "wl_pre_vix", "pm_pred_mfe_q80"]}, "D7": {"rows": 15819, "forms": 6799, "conditions": 92954, "disc": 9569, "conf": 2762, "lock": 3268, "calendar_like_values_dropped": ["pn_X_universe_size", "pr_X_universe_size", "pr_MKT_D_realvol_20", "pr_MKT_D_rsi14", "pr_MKT_D_adx14", "pr_MKT_D_dist_from_52wh", "pr_MKT_D_drawdown_252", "pr_NIFTYBANK_close", "pr_NIFTYBANK_ret_1d", "pr_NIFTY500_close", "pr_NIFTY500_ret_1d", "pr_NIFTYMIDCAP150_close", "pr_NIFTYMIDCAP150_ret_1d", "pr_NIFTYSMLCAP250_close", "pr_NIFTYSMLCAP250_ret_1d", "pr_INDIAVIX_close", "pr_INDIAVIX_ret_1d", "pr_NIFTYAUTO_close", "pr_NIFTYAUTO_ret_1d", "pr_NIFTYFMCG_close", "pr_NIFTYFMCG_ret_1d", "pr_NIFTYIT_close", "pr_NIFTYIT_ret_1d", "pr_NIFTYMETAL_close", "pr_NIFTYMETAL_ret_1d", "pr_NIFTYPHARMA_close", "pr_NIFTYPHARMA_ret_1d", "pr_NIFTYREALTY_close", "pr_NIFTYREALTY_ret_1d", "pr_NIFTYENERGY_close", "pr_NIFTYENERGY_ret_1d", "pr_NIFTYPSUBANK_close", "pr_NIFTYPSUBANK_ret_1d", "pr_NIFTYFINSERVICE_close", "pr_NIFTYFINSERVICE_ret_1d", "pr_NIFTYMEDIA_close", "pr_NIFTYMEDIA_ret_1d", "pr_NIFTYCONSUMPTION_close", "pr_NIFTYCONSUMPTION_ret_1d", "pr_NIFTYINFRA_close", "pr_NIFTYINFRA_stale", "pr_NIFTYINFRA_ret_1d", "pr_USDINR_close", "pr_USDINR_stale", "pr_USDINR_ret_1d", "pr_CRUDEOIL_close", "pr_CRUDEOIL_ret_1d", "pr_GOLD_close", "pr_GOLD_stale", "pr_GOLD_ret_1d", "sc_STAGED2_20260929_002_n", "sc_STAGED_20260928_001_n", "sc_STAGEDC_20260929_001_n", "sc_STAGEDXC_20260929_001_n", "sc_STAGEDXE_20260929_001_n", "mk_vix", "mk_ad_n", "wl_pre_prev_date", "wl_pre_ad_n", "wl_pre_vix", "pm_pred_mfe_q80"]}, "D8": {"rows": 15819, "forms": 6799, "conditions": 92943, "disc": 9559, "conf": 2762, "lock": 3278, "calendar_like_values_dropped": ["pn_X_universe_size", "pr_X_universe_size", "pr_MKT_D_realvol_20", "pr_MKT_D_rsi14", "pr_MKT_D_adx14", "pr_MKT_D_dist_from_52wh", "pr_MKT_D_drawdown_252", "pr_NIFTYBANK_close", "pr_NIFTYBANK_ret_1d", "pr_NIFTY500_close", "pr_NIFTY500_ret_1d", "pr_NIFTYMIDCAP150_close", "pr_NIFTYMIDCAP150_ret_1d", "pr_NIFTYSMLCAP250_close", "pr_NIFTYSMLCAP250_ret_1d", "pr_INDIAVIX_close", "pr_INDIAVIX_ret_1d", "pr_NIFTYAUTO_close", "pr_NIFTYAUTO_ret_1d", "pr_NIFTYFMCG_close", "pr_NIFTYFMCG_ret_1d", "pr_NIFTYIT_close", "pr_NIFTYIT_ret_1d", "pr_NIFTYMETAL_close", "pr_NIFTYMETAL_ret_1d", "pr_NIFTYPHARMA_close", "pr_NIFTYPHARMA_ret_1d", "pr_NIFTYREALTY_close", "pr_NIFTYREALTY_ret_1d", "pr_NIFTYENERGY_close", "pr_NIFTYENERGY_ret_1d", "pr_NIFTYPSUBANK_close", "pr_NIFTYPSUBANK_ret_1d", "pr_NIFTYFINSERVICE_close", "pr_NIFTYFINSERVICE_ret_1d", "pr_NIFTYMEDIA_close", "pr_NIFTYMEDIA_ret_1d", "pr_NIFTYCONSUMPTION_close", "pr_NIFTYCONSUMPTION_ret_1d", "pr_NIFTYINFRA_close", "pr_NIFTYINFRA_stale", "pr_NIFTYINFRA_ret_1d", "pr_USDINR_close", "pr_USDINR_stale", "pr_USDINR_ret_1d", "pr_CRUDEOIL_close", "pr_CRUDEOIL_ret_1d", "pr_GOLD_close", "pr_GOLD_stale", "pr_GOLD_ret_1d", "sc_STAGED2_20260929_002_n", "sc_STAGED_20260928_001_n", "sc_STAGEDC_20260929_001_n", "sc_STAGEDXC_20260929_001_n", "sc_STAGEDXE_20260929_001_n", "mk_vix", "mk_ad_n", "wl_pre_prev_date", "wl_pre_ad_n", "wl_pre_vix", "pm_pred_mfe_q80"]}, "D9": {"rows": 15819, "forms": 6799, "conditions": 92947, "disc": 9549, "conf": 2762, "lock": 3288, "calendar_like_values_dropped": ["pn_X_universe_size", "pr_X_universe_size", "pr_MKT_D_realvol_20", "pr_MKT_D_rsi14", "pr_MKT_D_adx14", "pr_MKT_D_dist_from_52wh", "pr_MKT_D_drawdown_252", "pr_NIFTYBANK_close", "pr_NIFTYBANK_ret_1d", "pr_NIFTY500_close", "pr_NIFTY500_ret_1d", "pr_NIFTYMIDCAP150_close", "pr_NIFTYMIDCAP150_ret_1d", "pr_NIFTYSMLCAP250_close", "pr_NIFTYSMLCAP250_ret_1d", "pr_INDIAVIX_close", "pr_INDIAVIX_ret_1d", "pr_NIFTYAUTO_close", "pr_NIFTYAUTO_ret_1d", "pr_NIFTYFMCG_close", "pr_NIFTYFMCG_ret_1d", "pr_NIFTYIT_close", "pr_NIFTYIT_ret_1d", "pr_NIFTYMETAL_close", "pr_NIFTYMETAL_ret_1d", "pr_NIFTYPHARMA_close", "pr_NIFTYPHARMA_ret_1d", "pr_NIFTYREALTY_close", "pr_NIFTYREALTY_ret_1d", "pr_NIFTYENERGY_close", "pr_NIFTYENERGY_ret_1d", "pr_NIFTYPSUBANK_close", "pr_NIFTYPSUBANK_ret_1d", "pr_NIFTYFINSERVICE_close", "pr_NIFTYFINSERVICE_ret_1d", "pr_NIFTYMEDIA_close", "pr_NIFTYMEDIA_ret_1d", "pr_NIFTYCONSUMPTION_close", "pr_NIFTYCONSUMPTION_ret_1d", "pr_NIFTYINFRA_close", "pr_NIFTYINFRA_stale", "pr_NIFTYINFRA_ret_1d", "pr_USDINR_close", "pr_USDINR_stale", "pr_USDINR_ret_1d", "pr_CRUDEOIL_close", "pr_CRUDEOIL_ret_1d", "pr_GOLD_close", "pr_GOLD_stale", "pr_GOLD_ret_1d", "sc_STAGED2_20260929_002_n", "sc_STAGED_20260928_001_n", "sc_STAGEDC_20260929_001_n", "sc_STAGEDXC_20260929_001_n", "sc_STAGEDXE_20260929_001_n", "mk_vix", "mk_ad_n", "wl_pre_prev_date", "wl_pre_ad_n", "wl_pre_vix", "pm_pred_mfe_q80"]}}, "ENS": {}}
