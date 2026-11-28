# condlab v1.0 - the state at each buy against the trade

Period 2021-01-04 .. 2026-09-22; 5071 tree trades (D and ENS ranks 1-3, planned, bought as the tree buys) and 14346 hypothetical (ranks 4-10, the tree's entries). Net after 0.35 points a round trip. Intervals: 95%, blocks of 10 days. You decide what passes; this report gives the numbers.

## 1. Relations with the net per trade (tree trades)

31 of 211 measures DIRECT and 29 INVERSE with a many-tests q at most 0.10. DIRECT = higher value, better trade; INVERSE = higher value, worse trade. Every row: condlab_relations.csv (also the worst dip, the best rise and all picks).

Open buys and setup buys differ by design (a setup buys a dip and holds fewer sessions), so a pooled relation can come from the mix alone. rho open / rho setup: the same measure inside each kind; a relation that is real at the buy shows in both.

**DIRECT** (strongest 15 by p)

| feature | family | rho | interval | q | years_same_sign | rho_open | open_rel | rho_setup | setup_rel | n |
|---|---|---|---|---|---|---|---|---|---|---|
| s_body | stock | +0.079 | [+0.038, +0.124] | 0.000 | 6 of 6 | +0.031 | NONE | +0.124 | DIRECT | 4975 |
| i_small_atr14p | index | +0.087 | [+0.031, +0.144] | 0.000 | 6 of 6 | +0.042 | NONE | +0.133 | DIRECT | 5071 |
| i_small_rv20 | index | +0.094 | [+0.038, +0.151] | 0.000 | 6 of 6 | +0.066 | DIRECT | +0.104 | DIRECT | 5071 |
| i_mid_atr14p | index | +0.086 | [+0.033, +0.140] | 0.000 | 5 of 6 | +0.045 | NONE | +0.126 | DIRECT | 5071 |
| i_mid_rv20 | index | +0.096 | [+0.042, +0.150] | 0.016 | 6 of 6 | +0.074 | DIRECT | +0.100 | DIRECT | 5071 |
| b_disp | breadth | +0.098 | [+0.048, +0.147] | 0.016 | 5 of 6 | +0.067 | DIRECT | +0.142 | DIRECT | 5071 |
| s_atr14p | stock | +0.082 | [+0.029, +0.131] | 0.025 | 5 of 6 | +0.024 | NONE | +0.092 | DIRECT | 5071 |
| s_rv20 | stock | +0.067 | [+0.021, +0.110] | 0.032 | 6 of 6 | +0.041 | NONE | +0.017 | NONE | 5071 |
| s_bbw20 | stock | +0.074 | [+0.024, +0.122] | 0.032 | 6 of 6 | +0.040 | NONE | +0.072 | NONE | 5071 |
| i_home_bbw_pct250 | home index | +0.072 | [+0.025, +0.122] | 0.032 | 6 of 6 | +0.062 | DIRECT | +0.075 | NONE | 4949 |
| i_n500_atr14p | index | +0.077 | [+0.022, +0.134] | 0.038 | 5 of 6 | +0.044 | NONE | +0.106 | DIRECT | 5071 |
| i_small_range5_atr | index | +0.083 | [+0.026, +0.140] | 0.041 | 5 of 6 | +0.036 | NONE | +0.153 | DIRECT | 5071 |
| i_home_bbw20 | home index | +0.073 | [+0.022, +0.123] | 0.041 | 6 of 6 | +0.051 | NONE | +0.096 | DIRECT | 4949 |
| i_home_range5_atr | home index | +0.077 | [+0.021, +0.129] | 0.045 | 5 of 6 | +0.025 | NONE | +0.162 | DIRECT | 4949 |
| i_mid_bbw20 | index | +0.077 | [+0.021, +0.136] | 0.049 | 5 of 6 | +0.059 | NONE | +0.107 | DIRECT | 5071 |

**INVERSE** (strongest 15 by p)

| feature | family | rho | interval | q | years_same_sign | rho_open | open_rel | rho_setup | setup_rel | n |
|---|---|---|---|---|---|---|---|---|---|---|
| i_mid_pos250 | index | -0.103 | [-0.160, -0.048] | 0.000 | 6 of 6 | -0.083 | INVERSE | -0.093 | NONE | 5071 |
| i_mid_dd250 | index | -0.120 | [-0.177, -0.067] | 0.000 | 6 of 6 | -0.091 | INVERSE | -0.124 | INVERSE | 5071 |
| i_nifty_dd250 | index | -0.092 | [-0.149, -0.036] | 0.000 | 6 of 6 | -0.063 | INVERSE | -0.106 | INVERSE | 5071 |
| i_n500_dd250 | index | -0.106 | [-0.162, -0.050] | 0.000 | 6 of 6 | -0.076 | INVERSE | -0.115 | INVERSE | 5071 |
| i_mid_pos50 | index | -0.090 | [-0.148, -0.034] | 0.016 | 6 of 6 | -0.037 | NONE | -0.139 | INVERSE | 5071 |
| i_n500_ret5 | index | -0.093 | [-0.151, -0.036] | 0.016 | 6 of 6 | +0.004 | NONE | -0.224 | INVERSE | 5071 |
| c_results | calendar | -0.090 | [-0.143, -0.037] | 0.016 | 6 of 6 | -0.062 | INVERSE | -0.139 | INVERSE | 5071 |
| i_small_dd250 | index | -0.085 | [-0.139, -0.027] | 0.025 | 6 of 6 | -0.058 | NONE | -0.093 | NONE | 5071 |
| i_nifty_ret5 | index | -0.085 | [-0.140, -0.029] | 0.025 | 6 of 6 | +0.006 | NONE | -0.199 | INVERSE | 5071 |
| i_n500_pos250 | index | -0.090 | [-0.144, -0.035] | 0.025 | 6 of 6 | -0.067 | INVERSE | -0.091 | NONE | 5071 |
| i_nifty_pos250 | index | -0.079 | [-0.134, -0.025] | 0.038 | 6 of 6 | -0.059 | NONE | -0.080 | NONE | 5071 |
| i_mid_ret5 | index | -0.091 | [-0.148, -0.033] | 0.041 | 6 of 6 | -0.001 | NONE | -0.222 | INVERSE | 5071 |
| i_n500_pos50 | index | -0.079 | [-0.137, -0.023] | 0.041 | 6 of 6 | -0.023 | NONE | -0.126 | INVERSE | 5071 |
| i_home_ret5 | home index | -0.081 | [-0.144, -0.023] | 0.045 | 4 of 6 | +0.018 | NONE | -0.231 | INVERSE | 4949 |
| i_n500_er10 | index | -0.074 | [-0.131, -0.016] | 0.064 | 3 of 6 | -0.005 | NONE | -0.162 | INVERSE | 5071 |

## 2. By weekday of the buy (tree trades)

| period | weekday | trades | mean_net | vs_other_days | vs_lo | vs_hi | mean_mae | win_pct |
|---|---|---|---|---|---|---|---|---|
| all years | Mon | 806 | +1.010 | -0.229 | -0.883 | +0.431 | -4.68 | 48.6 |
| all years | Tue | 1853 | +1.404 | +0.319 | -0.367 | +1.015 | -4.48 | 54.6 |
| all years | Wed | 817 | +1.196 | -0.007 | -0.815 | +0.828 | -4.38 | 53.5 |
| all years | Thu | 782 | +1.264 | +0.073 | -0.561 | +0.712 | -4.61 | 53.3 |
| all years | Fri | 797 | +0.893 | -0.367 | -1.014 | +0.251 | -4.69 | 51.2 |
| before 2024 | Mon | 473 | +0.846 | -0.449 | -1.286 | +0.416 | -4.63 | 48.6 |
| before 2024 | Tue | 981 | +1.528 | +0.470 | -0.421 | +1.440 | -4.30 | 55.1 |
| before 2024 | Wed | 466 | +0.702 | -0.620 | -1.434 | +0.189 | -4.42 | 51.7 |
| before 2024 | Thu | 464 | +1.370 | +0.179 | -0.625 | +1.057 | -4.26 | 57.3 |
| before 2024 | Fri | 454 | +1.294 | +0.088 | -0.712 | +0.900 | -4.33 | 55.7 |
| 2024 on | Mon | 333 | +1.243 | +0.074 | -0.950 | +1.133 | -4.76 | 48.6 |
| 2024 on | Tue | 872 | +1.266 | +0.141 | -0.930 | +1.199 | -4.68 | 54.0 |
| 2024 on | Wed | 351 | +1.853 | +0.799 | -0.724 | +2.348 | -4.34 | 55.8 |
| 2024 on | Thu | 318 | +1.109 | -0.082 | -1.112 | +0.932 | -5.12 | 47.5 |
| 2024 on | Fri | 343 | +0.362 | -0.966 | -1.897 | -0.019 | -5.17 | 45.2 |

Skipping a weekday or two in the real books (the whole window, each against the frozen books):

| rule | skipped_trades | a_year | fall | daily_diff_bp | diff_lo | diff_hi |
|---|---|---|---|---|---|---|
| skip buys on Mon | 806 | +92.81 | 32.04 | -0.63 | -5.33 | +4.13 |
| skip buys on Tue | 1853 | +79.07 | 37.79 | -3.60 | -9.47 | +2.56 |
| skip buys on Wed | 817 | +67.79 | 29.05 | -6.24 | -11.22 | -1.63 |
| skip buys on Thu | 782 | +82.59 | 30.88 | -2.82 | -7.09 | +1.42 |
| skip buys on Fri | 797 | +80.40 | 34.56 | -3.31 | -7.72 | +0.79 |
| skip buys on Mon and Tue | 2659 | +58.43 | 25.01 | -8.54 | -15.19 | -1.43 |
| skip buys on Mon and Wed | 1623 | +74.04 | 31.28 | -4.77 | -11.04 | +1.84 |
| skip buys on Mon and Thu | 1588 | +84.77 | 35.59 | -2.35 | -8.65 | +3.86 |
| skip buys on Mon and Fri | 1603 | +81.65 | 40.48 | -3.04 | -9.49 | +3.62 |
| skip buys on Tue and Wed | 2670 | +58.94 | 28.29 | -8.41 | -15.13 | -1.29 |
| skip buys on Tue and Thu | 2635 | +61.86 | 28.86 | -7.68 | -14.17 | -0.57 |
| skip buys on Tue and Fri | 2650 | +68.29 | 26.11 | -6.11 | -12.83 | +1.21 |
| skip buys on Wed and Thu | 1599 | +71.95 | 29.39 | -5.26 | -11.35 | +0.63 |
| skip buys on Wed and Fri | 1614 | +69.09 | 33.77 | -5.93 | -11.68 | -0.21 |
| skip buys on Thu and Fri | 1579 | +65.61 | 39.85 | -6.78 | -12.69 | -0.80 |

Frozen books, the whole window: a year +95.79%, worst fall 29.79%.

## 3. Skip rules chosen walk-forward (each year on the years before it)

- Per trade on the test years: +0.252% [-0.055, +0.558] (1332 of 4146 trades skipped); net +1.394% kept vs +1.142% all; worst dip -4.67% vs -4.51%.
- Skipping as many trades at random (same number each year, 2000 draws) did at least as well 0.4% of the time.
- The books on the test years: a year +58.21% vs frozen +91.69%; worst fall 34.57% vs 29.79%; daily difference -7.75 bp [-14.14, -1.41]. Random skips (100 draws): median a year +65.15%, median worst fall 32.16%; 74% of them earned at least as much a year, 70% fell no deeper.

| year | rule | train_gain | train_skip_share | test_skipped | test_gain |
|---|---|---|---|---|---|
| 2022 | skip when i_nifty_pos50 > 0.9011 (Q45) | +1.092 | 0.40 | 194 | -0.052 |
| 2023 | skip when i_mid_ret5 > 1.326 (Q45) | +0.659 | 0.40 | 398 | -0.026 |
| 2024 | skip when i_mid_rv20 <= 0.759 (Q12) | +0.585 | 0.40 | 195 | +0.527 |
| 2025 | skip when i_mid_rv20 <= 0.7869 (Q12) | +0.617 | 0.40 | 433 | +0.821 |
| 2026 | skip when i_small_rv20 <= 0.8266 (Q12) | +0.501 | 0.40 | 112 | +0.010 |

## 4. Skip rules fixed on the years before 2024, judged on 2024 on

The 30 rules with the largest training gain (5%-40% of trades skipped). Searching many rules on the same years always finds some that look good there; the test columns are years they never saw.

| rule | train_gain | train_skip_share | test_gain | test_gain_lo | test_gain_hi | test_skip_share |
|---|---|---|---|---|---|---|
| skip when i_mid_rv20 <= 0.759 (Q12) | +0.585 | 0.40 | +0.560 | +0.108 | +1.065 | 0.33 |
| skip when i_home_bbw20 <= 7.783 (Q12) | +0.572 | 0.39 | +0.484 | -0.066 | +1.076 | 0.43 |
| skip when i_home_rv20 <= 1.134 (Q12) | +0.493 | 0.39 | +0.419 | +0.009 | +0.868 | 0.36 |
| skip when v_chg5 <= -2.413 (Q12) | +0.466 | 0.40 | +0.115 | -0.394 | +0.663 | 0.41 |
| skip when i_n500_atr14p <= 0.9784 (Q12) | +0.417 | 0.40 | +0.809 | +0.194 | +1.496 | 0.44 |
| skip when i_home_bbw20 <= 5.701 (Q1) | +0.413 | 0.19 | +0.258 | +0.007 | +0.533 | 0.23 |
| skip when i_home_atr14p <= 1.679 (Q12) | +0.403 | 0.39 | +0.374 | -0.018 | +0.805 | 0.35 |
| skip when i_home_bbw_pct250 <= 0.304 (Q12) | +0.394 | 0.39 | +0.234 | -0.124 | +0.611 | 0.31 |
| skip when i_small_rv20 <= 0.8048 (Q12) | +0.385 | 0.40 | +0.395 | +0.019 | +0.832 | 0.29 |
| skip when r_beta250_small <= 0.8863 (Q12) | +0.364 | 0.40 | +0.343 | +0.000 | +0.701 | 0.26 |
| skip when i_home_range5_atr <= 2.103 (Q12) | +0.350 | 0.39 | +0.258 | -0.259 | +0.772 | 0.40 |
| skip when i_home_rv20 <= 0.8051 (Q1) | +0.337 | 0.19 | +0.156 | -0.017 | +0.351 | 0.14 |
| skip when v_pct250 <= 0.172 (Q12) | +0.328 | 0.40 | +0.013 | -0.319 | +0.326 | 0.20 |
| skip when i_n500_dd250 > -0.7088 (Q5) | +0.320 | 0.20 | +0.372 | +0.108 | +0.664 | 0.18 |
| skip when i_mid_bbw_pct250 <= 0.34 (Q12) | +0.318 | 0.40 | +0.786 | +0.219 | +1.411 | 0.41 |
| skip when i_nifty_pos250 > 0.9702 (Q5) | +0.316 | 0.20 | +0.279 | +0.082 | +0.513 | 0.13 |
| skip when i_nifty_dd250 > -0.8546 (Q5) | +0.299 | 0.20 | +0.337 | +0.077 | +0.618 | 0.17 |
| skip when i_mid_atr14p <= 1.142 (Q12) | +0.298 | 0.40 | +0.593 | +0.067 | +1.208 | 0.39 |
| skip when v_level <= 14.19 (Q12) | +0.297 | 0.40 | +0.823 | -0.039 | +1.821 | 0.58 |
| skip when i_n500_pos250 > 0.9775 (Q5) | +0.290 | 0.20 | +0.248 | +0.020 | +0.500 | 0.15 |
| skip when i_home_pos250 > 0.8551 (Q45) | +0.287 | 0.39 | -0.159 | -0.430 | +0.075 | 0.17 |
| skip when b_disp <= 2.579 (Q12) | +0.282 | 0.40 | +1.096 | +0.165 | +2.002 | 0.66 |
| skip when i_home_vr5_20 > 0.9853 (Q45) | +0.282 | 0.39 | -0.667 | -1.213 | -0.182 | 0.39 |
| skip when i_n500_range5_atr <= 2.266 (Q12) | +0.275 | 0.40 | +0.086 | -0.410 | +0.597 | 0.39 |
| skip when i_home_clv <= 0.3691 (Q12) | +0.273 | 0.39 | -0.170 | -0.655 | +0.286 | 0.46 |
| skip when i_mid_atr_pct250 <= 0.252 (Q12) | +0.270 | 0.40 | +0.351 | +0.003 | +0.750 | 0.28 |
| skip when r_atr_ratio <= 2.25 (Q1) | +0.267 | 0.20 | -0.083 | -0.286 | +0.098 | 0.12 |
| skip when r_beta250_small <= 0.6038 (Q1) | +0.262 | 0.20 | +0.168 | +0.001 | +0.370 | 0.07 |
| skip when i_n500_pos50 > 0.9666 (Q5) | +0.252 | 0.20 | +0.112 | -0.040 | +0.281 | 0.12 |
| skip when i_small_atr14p <= 1.202 (Q12) | +0.251 | 0.40 | +0.352 | -0.111 | +0.863 | 0.35 |

The top 5 in the books on the test years:

| rule | a_year | fall | daily_diff_bp | diff_lo | diff_hi |
|---|---|---|---|---|---|
| FROZEN (test years) | +103.41 | 29.79 | n/a | n/a | n/a |
| skip when i_mid_rv20 <= 0.759 (Q12) | +82.82 | 35.39 | -4.32 | -12.29 | +3.47 |
| skip when i_home_bbw20 <= 7.783 (Q12) | +67.36 | 37.26 | -7.85 | -17.90 | +1.01 |
| skip when i_home_rv20 <= 1.134 (Q12) | +71.15 | 35.11 | -6.93 | -15.72 | +1.15 |
| skip when v_chg5 <= -2.413 (Q12) | +39.11 | 34.78 | -15.34 | -27.07 | -3.57 |
| skip when i_n500_atr14p <= 0.9784 (Q12) | +89.57 | 33.35 | -2.85 | -13.78 | +8.11 |

## 5. A stock measure with a market measure (terciles fixed on the years before 2024)

| worst_cell | train_n | train_gap | test_n | test_gap | test_gap_lo | test_gap_hi |
|---|---|---|---|---|---|---|
| s_ret5 T1 x i_nifty_ret5 T3 | 188 | -2.966 | 140 | +1.083 | -2.167 | +4.617 |
| s_ret5 T1 x i_mid_ret5 T3 | 100 | -2.433 | 114 | +0.767 | -2.797 | +4.693 |
| r_corr60_small T1 x i_mid_dd250 T2 | 322 | -2.306 | 219 | -0.875 | -2.783 | +0.702 |
| s_atr14p T3 x i_nifty_ret5 T3 | 237 | -2.163 | 180 | +0.284 | -1.853 | +2.761 |
| s_atr14p T3 x i_n500_dd250 T3 | 161 | -1.908 | 127 | -0.688 | -2.976 | +1.639 |
| s_bbw_pct250 T3 x i_nifty_ret5 T3 | 291 | -1.884 | 235 | +0.620 | -1.126 | +2.556 |
| r_corr60_small T1 x i_nifty_ret5 T3 | 335 | -1.832 | 137 | +0.438 | -1.756 | +2.745 |
| s_atr14p T3 x i_mid_ret5 T3 | 192 | -1.829 | 148 | -0.128 | -2.741 | +2.735 |
| r_corr60_small T1 x i_home_range5_atr T1 | 300 | -1.820 | 199 | -0.019 | -1.265 | +0.949 |
| s_bbw20 T3 x i_nifty_ret5 T3 | 263 | -1.800 | 205 | +0.773 | -1.268 | +2.959 |
| s_body T3 x i_small_ret5 T3 | 264 | -1.724 | 175 | +0.798 | -1.532 | +3.278 |
| s_bbw20 T3 x i_mid_ret5 T3 | 239 | -1.675 | 189 | +0.699 | -1.462 | +2.897 |
| s_ret5 T1 x i_n500_dd250 T3 | 139 | -1.659 | 169 | -2.602 | -4.610 | +0.024 |
| s_rv20 T3 x i_mid_ret5 T3 | 254 | -1.640 | 205 | +0.296 | -1.932 | +2.516 |
| r_corr60_small T1 x i_mid_pos250 T2 | 325 | -1.594 | 217 | -0.495 | -1.810 | +0.814 |

## 6. The trades' life (tree trades, descriptive)

Hold from the eve's close: the gap at the buy plus the hold, split into the smallcap's part (the stock's beta to Smallcap 250 x the index from the eve's close to the exit day's close) and the stock's own part; worst day = the session of the hold with the lowest close (1 = the buy day). Known only after the buy: it explains, it is not a skip rule.

| by | group | trades | mean_net | gap_at_buy | smallcap_move | market_part | stock_part | smallcap_fell_pct | worst_day_mean | mae |
|---|---|---|---|---|---|---|---|---|---|---|
| outcome fifth | 1 worst | 1015 | -8.48 | +0.00 | -1.43 | -1.68 | -7.02 | 67.0 | 4.34 | -10.52 |
| outcome fifth | 2 | 1014 | -2.29 | +0.29 | +0.10 | +0.05 | -1.74 | 42.6 | 3.32 | -4.54 |
| outcome fifth | 3 | 1014 | +0.38 | +0.18 | +0.75 | +0.68 | +0.21 | 28.8 | 2.49 | -2.91 |
| outcome fifth | 4 | 1014 | +3.76 | +0.09 | +1.09 | +1.18 | +2.92 | 23.3 | 1.90 | -2.51 |
| outcome fifth | 5 best | 1014 | +12.66 | -0.18 | +1.95 | +2.18 | +9.68 | 18.0 | 1.40 | -2.28 |
| weekday | Mon | 806 | +1.01 | +0.19 | +0.51 | +0.52 | +0.67 | 36.4 | 2.88 | -4.68 |
| weekday | Tue | 1853 | +1.40 | -0.28 | +0.55 | +0.56 | +0.56 | 35.2 | 2.42 | -4.48 |
| weekday | Wed | 817 | +1.20 | +0.30 | +0.49 | +0.46 | +1.03 | 37.3 | 2.84 | -4.38 |
| weekday | Thu | 782 | +1.26 | +0.31 | +0.49 | +0.47 | +1.15 | 33.4 | 2.88 | -4.61 |
| weekday | Fri | 797 | +0.89 | +0.31 | +0.33 | +0.30 | +0.98 | 38.5 | 2.78 | -4.69 |
| weekday | Sat | 9 | -0.17 | +0.95 | -0.25 | -0.43 | +0.99 | 44.4 | 3.33 | -5.23 |
| weekday | Sun | 7 | +0.68 | +0.25 | +2.35 | +1.99 | -0.90 | 0.0 | 2.71 | -4.49 |

## 7. Stocks with at least 5 tree trades, worst first (descriptive: too few trades each to ban one)

| symbol | trades | mean_net | worst | losing_pct |
|---|---|---|---|---|
| KIRIINDUS | 8 | -19.39 | -27.32 | 100 |
| INDIAGLYCO | 8 | -7.76 | -11.83 | 100 |
| FUSION | 6 | -7.49 | -9.99 | 100 |
| FORCEMOT | 5 | -6.81 | -9.80 | 100 |
| GNA | 8 | -6.80 | -22.92 | 88 |
| COHANCE | 34 | -6.47 | -14.76 | 97 |
| NETWORK18 | 7 | -6.43 | -10.05 | 86 |
| VEEDOL | 14 | -6.30 | -25.42 | 86 |
| AQYLON | 26 | -6.24 | -46.38 | 54 |
| BALUFORGE | 5 | -6.24 | -11.97 | 100 |
| TSFINV | 7 | -5.67 | -13.01 | 71 |
| SRHHYPOLTD | 6 | -5.34 | -6.64 | 100 |
| AXITA | 6 | -5.30 | -15.13 | 83 |
| DREDGECORP | 6 | -5.06 | -8.24 | 100 |
| CIEINDIA | 9 | -4.84 | -13.01 | 89 |
| BLKASHYAP | 5 | -4.78 | -9.43 | 100 |
| KAYNES | 8 | -4.51 | -29.44 | 50 |
| SSWL | 13 | -4.44 | -10.09 | 85 |
| TRU | 11 | -4.43 | -25.42 | 91 |
| WHIRLPOOL | 5 | -4.41 | -8.21 | 80 |
| SURYAROSNI | 10 | -4.34 | -7.74 | 100 |
| AGARIND | 5 | -4.14 | -9.96 | 80 |
| POKARNA | 7 | -4.04 | -11.83 | 71 |
| GANECOS | 10 | -3.98 | -7.67 | 80 |
| SUMMITSEC | 11 | -3.86 | -16.49 | 82 |

## Data

- this book vs setuplab's tree_plan and tree_sim (frozen trees, 5 start days): D tree: trades same, values within 1.4e-13; ENS tree: trades same, values within 1.4e-13
- the frozen tree vs TREE.json's history: REPRODUCES (D tree +117.44% a year, worst fall 24.11%)
- picks: 27285 engine picks of D and ENS ranks 1-10 (21940 distinct), 8154 of them ranks 1-3; 0 distinct dropped (prices not matched: none)
- trades: 5071 tree trades (planned, before the 3-position limit) and 14346 hypothetical (ranks 4-10, the tree's entries), bought 2021-01-04 .. 2026-09-22
- time: 3.4 minutes
- libraries: python 3.13.12, pandas 2.3.3, numpy 2.4.1
- indices missing from the cache: none
- sector indices found (home index): NIFTYBANK, NIFTYAUTO, NIFTYFMCG, NIFTYIT, NIFTYMETAL, NIFTYPHARMA, NIFTYREALTY, NIFTYENERGY, NIFTYPSUBANK, NIFTYFINSERVICE, NIFTYMEDIA, NIFTYCONSUMPTION, NIFTYINFRA
- Smallcap 250's daily open usable (its gap): {'NIFTYSMLCAP250': True}
- breadth over 2495 cached stocks (stocks delisted before the cache was built are missing)
- the signal day's 3-minute features: not asked (--features3m)
