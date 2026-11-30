# winbook - the winlab survivors in the frozen tree's 3-slot books (winbook v1.1)

winlab run `WINLAB_a5b59b1d74`, movelab run `MOVELAB_8161759911`, tree `TREE_20261109_001`.

## The frozen books

| book | window | a year | worst fall | fills | net per fill |
|---|---|---|---|---|---|
| D | 2021-23 | 100.19% | 24.11% | 445 | +1.48% |
| D | 2024-26 | 139.29% | 20.06% | 391 | +2.00% |
| D | all | 117.44% | 24.11% | 835 | +1.72% |
| ENS | 2021-23 | 103.24% | 29.46% | 443 | +1.59% |
| ENS | 2024-26 | 106.98% | 20.54% | 398 | +1.53% |
| ENS | all | 107.53% | 29.46% | 841 | +1.65% |

## The rule (declared before the run)

- **ADDS**: a-year change > 0 in 2021-23 AND in 2024-26, AND the 2024-26 95% interval above 0
- **LEANS**: a-year change > 0 in both windows, 2024-26 interval includes 0
- **MIXED**: a-year change > 0 in one window only
- **HURTS**: a-year change <= 0 in both windows
- **interval**: replay 0's daily book returns, variant and frozen paired, moving blocks of 10 sessions, 2000 draws, seed 7; compounded and annualised like book_sim
- **q**: Benjamini-Hochberg over every variant tested, information only
- **information**: deeper fall = the 2024-26 worst fall is deeper than the frozen book's; worst start = the lowest 2024-26 lower bound over the 5 replay start days; blocked = flagged picks or trades that got no change because the fill was locked, too late, or (B1/C1) at the D1 open

Changes are in points of a year (variant minus frozen). The interval is for 2024-26.

## Labels

| book | ADDS | LEANS | MIXED | HURTS | NO CHANGE |
|---|---|---|---|---|---|
| D | 0 | 25 | 101 | 49 | 0 |
| ENS | 3 | 33 | 68 | 55 | 3 |

## D book - every variant

| label | id | does | study | population | condition | changed | blocked | 2021-23 | 2024-26 | 95% interval | worst-start low | worst fall change 2024-26 (+ = deeper) | q |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| LEANS | F00738 | flagged tree picks first | C0 | D JUMPY | snap:gap_ext@1015 high AND xs:xs_sec_rank@0930 low | 184 | 0 | +0.20 | +17.30 | -12.18 to +50.67 | -12.18 | -0.00 | 0.798 |
| LEANS | F00768 | flagged tree picks first | C0 | D JUMPY | mkt:broke_pdh@1115 low AND mkt:med_r_op@1445 low | 252 | 0 | +1.53 | +13.28 | -8.64 to +36.31 | -8.64 | -0.62 | 0.731 |
| LEANS | F00562 | flagged tree picks first | C0 | all | mkt:med_r_pdc@1115 low AND ctx:pre_prev_ad_ratio low | 365 | 0 | +7.13 | +12.81 | -18.41 to +50.11 | -18.41 | -2.11 | 0.899 |
| LEANS | F01675 | flagged tree picks first | C1 | D JUMPY | snap:rv@0945 high AND open:gap_atr low | 54 | 121 | +2.20 | +12.20 | -4.01 to +34.23 | -4.63 | +0.23 | 0.639 |
| LEANS | F02323 | flagged tree picks first | B2 | D JUMPY | snap:nifty_up_r high AND mkt:above_vwap high | 75 | 0 | +19.83 | +8.20 | -17.74 to +39.40 | -17.74 | -0.24 | 0.918 |
| LEANS | F01013 | add the rule's trade | B1 | all | snap:nifty_dn_r@1015 high AND tf45m:ema21_dist low | 205 | 16 | +2.72 | +8.10 | -24.46 to +38.16 | -26.46 | +0.21 | 0.918 |
| LEANS | F03047 | sell the tree's trade early | X | D JUMPY | tf2h:macd_hist_atr high, THEN snap:idio_rv high | 140 | 1 | +2.13 | +7.53 | -12.04 to +30.82 | -12.07 | +1.39 | 0.918 |
| LEANS | F01479 | add the rule's trade | C1 | all | tf15m:atr_pct high AND open:gap_pct low | 476 | 17 | +3.32 | +7.20 | -10.77 to +26.39 | -11.41 | +0.44 | 0.918 |
| LEANS | F01046 | add the rule's trade | B1 | all | mkt:med_r_op@1530 high AND ctx:pre_small_ret high | 1404 | 43 | +5.10 | +6.82 | -22.94 to +31.76 | -26.95 | +0.64 | 0.918 |
| LEANS | F03501 | flagged tree picks first | C2 | all | day:avg20_vwap_dist high, THEN pos:dist_dn_atr low | 52 | 0 | +0.90 | +4.98 | -10.99 to +24.30 | -10.99 | +0.00 | 0.918 |
| LEANS | F01048 | add the rule's trade | B1 | all | snap:nifty_r_op@1115 high AND ctx:pre_small_ret high | 709 | 19 | +5.07 | +4.30 | -5.71 to +16.98 | -6.06 | +0.00 | 0.915 |
| LEANS | F02322 | add the rule's trade | B2 | D JUMPY | mkt:broke_pdl low AND mkt:med_r_op:chg high | 674 | 68 | +5.22 | +4.02 | -15.26 to +23.71 | -15.71 | +3.21 | 0.950 |
| LEANS | F03500 | flagged tree picks first | C2 | all | day:h_rv_rel_mad high, THEN tf15m:new_low20 yes | 85 | 0 | +8.37 | +3.75 | -14.66 to +25.91 | -14.67 | +0.00 | 0.926 |
| LEANS | F01016 | add the rule's trade | B1 | all | snap:h_rv_rel_med@1015 high AND open:gap_pct low | 420 | 72 | +12.17 | +2.50 | -15.83 to +22.59 | -16.67 | +0.00 | 0.977 |
| LEANS | F02981 | sell the tree's trade early | X | D JUMPY | day:dd_max low | 61 | 15 | +0.23 | +2.40 | -11.87 to +19.81 | -12.90 | +0.00 | 0.977 |
| LEANS | F01672 | add the rule's trade | C1 | D JUMPY | snap:worst_bar@1445 low AND open:gap_pct low | 330 | 53 | +4.34 | +2.40 | -24.44 to +20.84 | -24.96 | +0.12 | 0.979 |
| LEANS | F02016 | add the rule's trade | B2 | all | mkt:broke_pdh high AND mkt:med_r_op:chg high | 1837 | 138 | +2.76 | +1.44 | -37.48 to +32.12 | -39.76 | -0.00 | 0.996 |
| LEANS | F01674 | add the rule's trade | C1 | D JUMPY | snap:rv@1445 high AND open:gap_atr low | 261 | 38 | +0.86 | +1.30 | -20.29 to +19.13 | -20.69 | -0.00 | 0.994 |
| LEANS | F03470 | flagged tree picks first | C2 | all | snap:lv_pdl_fail no AND day:h_rv_rel_mad high | 84 | 0 | +13.52 | +1.27 | -18.40 to +24.98 | -20.57 | -0.00 | 0.994 |
| LEANS | F03499 | flagged tree picks first | C2 | all | day:h_rv_rel_mad high, THEN tf30m:new_low20 yes | 81 | 0 | +4.06 | +1.07 | -20.13 to +25.35 | -20.84 | -0.00 | 0.994 |
| LEANS | F00187 | add the rule's trade | B0 | D CALM | mkt:med_r_pdc@1445 high AND ctx:pre_nifty_ret high | 470 | 7 | +0.17 | +1.02 | -27.49 to +24.58 | -30.03 | -0.00 | 0.997 |
| LEANS | F03810 | add the rule's trade | C2 | D JUMPY | ctx:pre_stock_minus_home low, THEN tf30m:macd_hist_chg low | 407 | 141 | +2.06 | +0.90 | -19.63 to +21.84 | -19.63 | +2.61 | 0.996 |
| LEANS | F01044 | add the rule's trade | B1 | all | mkt:above_vwap@1445 high AND ctx:pre_small_ret high | 827 | 27 | +7.46 | +0.69 | -30.40 to +22.06 | -30.67 | +0.00 | 0.998 |
| LEANS | F03650 | flagged tree picks first | C2 | D CALM | day:avg20_signed_vol high, THEN pos:r_now low | 10 | 0 | +1.05 | +0.61 | -0.08 to +2.34 | -0.08 | +0.00 | 0.920 |
| LEANS | F03464 | flagged tree picks first | C2 | all | day:h_rv_rel_med high AND xs:xs_r_pdc low | 95 | 0 | +11.72 | +0.24 | -18.11 to +19.42 | -18.11 | +0.00 | 0.998 |
| MIXED | F01252 | add the rule's trade | B1 | D JUMPY | mkt:above_vwap@1530 high | 883 | 41 | -3.54 | +15.06 | -19.75 to +57.81 | -21.53 | +1.91 | 0.836 |
| MIXED | F03050 | sell the tree's trade early | X | D JUMPY | tf2h:macd_hist_atr high, THEN snap:rv high | 153 | 3 | -0.75 | +14.94 | -9.18 to +47.44 | -9.73 | +1.32 | 0.823 |
| MIXED | F03772 | flagged tree picks first | C2 | D JUMPY | snap:worst_bar low AND day:lv_pdc_x low | 46 | 0 | -11.71 | +13.18 | +0.01 to +30.76 | -0.17 | +0.24 | 0.575 |
| MIXED | F01677 | add the rule's trade | C1 | D JUMPY | tf30m:atr_pct high AND open:gap_pct low | 355 | 16 | -0.94 | +9.37 | -12.93 to +28.97 | -13.49 | -0.00 | 0.885 |
| MIXED | F00768 | add the rule's trade | C0 | D JUMPY | mkt:broke_pdh@1115 low AND mkt:med_r_op@1445 low | 591 | 20 | -1.89 | +9.03 | -29.51 to +43.66 | -29.51 | +3.24 | 0.918 |
| MIXED | F02028 | add the rule's trade | B2 | all | mkt:med_r_op high AND mkt:med_r_pdc high | 3066 | 85 | -8.62 | +8.26 | -16.48 to +43.65 | -19.23 | +1.00 | 0.918 |
| MIXED | F02017 | add the rule's trade | B2 | all | mkt:up_pdc high AND mkt:med_r_op:chg high | 2713 | 126 | -8.27 | +7.52 | -22.32 to +40.31 | -24.03 | +3.61 | 0.926 |
| MIXED | F02773 | sell the tree's trade early | X | all | pos:held high, THEN tf30m:ret1 high | 927 | 32 | -4.60 | +5.30 | -18.96 to +33.05 | -20.10 | -0.56 | 0.918 |
| MIXED | F03804 | flagged tree picks first | C2 | D JUMPY | tf30m:adx14 high, THEN tf15m:new_low20 yes | 113 | 0 | -12.81 | +3.41 | -20.18 to +25.29 | -20.19 | +0.07 | 0.977 |
| MIXED | F02319 | flagged tree picks first | B2 | D JUMPY | snap:nifty_up_r high AND mkt:med_rvol high | 27 | 0 | -6.85 | +2.92 | -14.67 to +23.99 | -14.91 | +0.00 | 0.977 |
| MIXED | F00560 | flagged tree picks first | C0 | all | day:nifty_dn_r low AND ctx:pre_prev_ad_ratio low | 381 | 0 | -1.73 | +2.10 | -27.79 to +37.29 | -29.43 | +0.83 | 0.994 |
| MIXED | F02018 | add the rule's trade | B2 | all | mkt:above_vwap high AND mkt:med_r_pdc high | 2432 | 80 | -9.29 | +1.46 | -26.78 to +32.28 | -28.21 | +1.45 | 0.996 |
| MIXED | F01635 | add the rule's trade | C1 | D JUMPY | open:gap_pct low | 778 | 119 | -1.78 | +1.14 | -28.66 to +27.53 | -30.08 | -0.00 | 0.998 |
| MIXED | F01148 | add the rule's trade | B1 | D CALM | mkt:med_r_pdc@1445 high AND ctx:pre_nifty_ret high | 459 | 8 | -0.83 | +0.84 | -26.32 to +22.78 | -29.04 | -0.00 | 0.997 |
| MIXED | F00764 | flagged tree picks first | C0 | D JUMPY | day:nifty_dn_r low AND ctx:pre_prev_ad_ratio low | 267 | 0 | +1.80 | -0.42 | -29.01 to +27.68 | -29.63 | -0.62 | 0.998 |
| MIXED | F03465 | flagged tree picks first | C2 | all | snap:rv high AND xs:xs_r_pdc low | 185 | 0 | +13.57 | -0.45 | -35.29 to +29.85 | -35.52 | +2.23 | 0.994 |
| MIXED | F01050 | add the rule's trade | B1 | all | mkt:med_r_op@1530 high AND ctx:pre_nifty_ret high | 864 | 28 | +10.08 | -0.50 | -26.93 to +21.78 | -30.22 | -0.00 | 0.997 |
| MIXED | F00491 | flagged tree picks first | C0 | all | tf45m:bb_width high | 1177 | 0 | +27.75 | -0.72 | -41.28 to +37.31 | -41.71 | +5.92 | 0.996 |
| MIXED | F00084 | add the rule's trade | B0 | all | mkt:med_r_op@1530 high AND ctx:pre_small_ret high | 1469 | 31 | +30.01 | -0.78 | -46.97 to +35.81 | -50.55 | +0.00 | 0.998 |
| MIXED | F03650 | add the rule's trade | C2 | D CALM | day:avg20_signed_vol high, THEN pos:r_now low | 241 | 19 | +1.05 | -0.79 | -4.64 to +2.88 | -4.64 | +0.00 | 0.920 |
| MIXED | F03464 | add the rule's trade | C2 | all | day:h_rv_rel_med high AND xs:xs_r_pdc low | 709 | 102 | +4.12 | -1.00 | -15.20 to +14.40 | -15.46 | -0.00 | 0.994 |
| MIXED | F01480 | add the rule's trade | C1 | all | tf15m:bb_width high AND open:gap_pct low | 511 | 24 | +2.43 | -2.28 | -18.76 to +12.39 | -18.76 | +0.06 | 0.946 |
| MIXED | F03794 | flagged tree picks first | C2 | D JUMPY | ctx:score_D high, THEN xs:xs_r_op low | 138 | 0 | +5.23 | -2.73 | -29.64 to +21.06 | -30.83 | -0.00 | 0.994 |
| MIXED | F00730 | flagged tree picks first | C0 | D JUMPY | snap:h_rv_rel_mad@0945 high AND day:lv_pdh_dist low | 297 | 0 | +1.52 | -3.02 | -34.57 to +26.76 | -34.57 | +1.05 | 0.977 |
| MIXED | F03773 | flagged tree picks first | C2 | D JUMPY | snap:rv high AND snap:lv_pwl_fail no | 89 | 0 | +11.58 | -3.31 | -30.58 to +19.32 | -32.68 | -0.00 | 0.960 |
| MIXED | F03653 | add the rule's trade | C2 | D CALM | tf4h:vol_ratio20 low, THEN pos:dist_dn_atr low | 232 | 22 | +0.95 | -3.33 | -8.37 to +0.97 | -8.37 | -0.00 | 0.639 |
| MIXED | F00732 | flagged tree picks first | C0 | D JUMPY | snap:h_rv_rel_mad@0945 high AND tf45m:bb_width high | 271 | 0 | +6.52 | -3.35 | -28.68 to +20.73 | -29.04 | +1.04 | 0.973 |
| MIXED | F02015 | add the rule's trade | B2 | all | mkt:broke_pdl low AND mkt:med_r_op:chg high | 1997 | 130 | +4.86 | -3.36 | -29.73 to +20.66 | -31.06 | +3.21 | 0.977 |
| MIXED | F03799 | flagged tree picks first | C2 | D JUMPY | tf1h:bb_squeeze high, THEN tf30m:range_atr high | 74 | 0 | +2.84 | -3.78 | -34.59 to +19.67 | -34.69 | +0.25 | 0.974 |
| MIXED | F00566 | flagged tree picks first | C0 | all | mkt:med_r_pdc@0945 low AND ctx:pre_prev_small_ret low | 376 | 0 | +0.32 | -4.17 | -42.90 to +27.16 | -42.90 | -2.11 | 0.977 |
| MIXED | F03804 | add the rule's trade | C2 | D JUMPY | tf30m:adx14 high, THEN tf15m:new_low20 yes | 430 | 110 | +1.02 | -4.25 | -20.41 to +13.26 | -21.41 | +0.00 | 0.918 |
| MIXED | F02027 | add the rule's trade | B2 | all | mkt:above_vwap high AND mkt:broke_pdl:chg low | 3170 | 204 | +1.47 | -5.39 | -41.78 to +30.83 | -43.57 | +0.00 | 0.977 |
| MIXED | F00560 | add the rule's trade | C0 | all | day:nifty_dn_r low AND ctx:pre_prev_ad_ratio low | 1059 | 5 | +1.78 | -5.50 | -39.99 to +25.27 | -41.96 | +4.25 | 0.974 |
| MIXED | F00541 | flagged tree picks first | C0 | all | day:range_op high AND tf30m:adx14 high | 491 | 0 | +11.83 | -5.56 | -30.54 to +17.91 | -31.61 | +2.92 | 0.927 |
| MIXED | F03803 | flagged tree picks first | C2 | D JUMPY | snap:h_vwap_dist_med high, THEN snap:lv_pwl_fail no | 80 | 0 | +7.99 | -6.50 | -33.48 to +15.56 | -33.59 | +1.35 | 0.920 |
| MIXED | F03470 | add the rule's trade | C2 | all | snap:lv_pdl_fail no AND day:h_rv_rel_mad high | 413 | 95 | +2.15 | -6.53 | -20.22 to +3.58 | -20.94 | +0.00 | 0.703 |
| MIXED | F01016 | flagged tree picks first | B1 | all | snap:h_rv_rel_med@1015 high AND open:gap_pct low | 62 | 160 | +7.29 | -6.56 | -31.97 to +13.59 | -32.00 | +0.00 | 0.918 |
| MIXED | F00081 | add the rule's trade | B0 | all | mkt:above_vwap@1445 high AND ctx:pre_small_ret high | 872 | 16 | +6.47 | -7.03 | -53.49 to +23.31 | -54.32 | -0.00 | 0.950 |
| MIXED | F01675 | add the rule's trade | C1 | D JUMPY | snap:rv@0945 high AND open:gap_atr low | 289 | 44 | +0.68 | -7.32 | -34.94 to +10.93 | -35.06 | +0.00 | 0.918 |
| MIXED | F03507 | add the rule's trade | C2 | all | tf1h:bb_width high, THEN snap:lv_pdl_fail no | 796 | 159 | +3.51 | -8.16 | -33.97 to +14.90 | -33.97 | +4.25 | 0.918 |
| MIXED | F02323 | add the rule's trade | B2 | D JUMPY | snap:nifty_up_r high AND mkt:above_vwap high | 976 | 34 | +10.44 | -8.29 | -50.95 to +22.60 | -50.95 | +0.15 | 0.918 |
| MIXED | F00084 | flagged tree picks first | B0 | all | mkt:med_r_op@1530 high AND ctx:pre_small_ret high | 549 | 0 | +18.25 | -8.31 | -40.14 to +17.49 | -40.48 | +0.52 | 0.918 |
| MIXED | F03501 | add the rule's trade | C2 | all | day:avg20_vwap_dist high, THEN pos:dist_dn_atr low | 505 | 53 | +1.54 | -8.58 | -32.04 to +7.92 | -32.04 | -0.00 | 0.836 |
| MIXED | F01672 | flagged tree picks first | C1 | D JUMPY | snap:worst_bar@1445 low AND open:gap_pct low | 69 | 140 | +8.63 | -9.31 | -37.30 to +13.91 | -37.72 | +5.13 | 0.918 |
| MIXED | F00736 | add the rule's trade | C0 | D JUMPY | snap:rv@1445 high AND tf1h:bb_pctb low | 415 | 12 | +18.64 | -9.42 | -39.83 to +19.00 | -41.45 | +5.17 | 0.918 |
| MIXED | F03459 | flagged tree picks first | C2 | all | snap:rv high AND tf15m:macd_hist_chg low | 166 | 0 | +4.73 | -9.47 | -54.22 to +22.58 | -55.40 | +0.54 | 0.918 |
| MIXED | F01674 | flagged tree picks first | C1 | D JUMPY | snap:rv@1445 high AND open:gap_atr low | 48 | 110 | +5.31 | -9.69 | -33.30 to +8.57 | -34.72 | +5.30 | 0.836 |
| MIXED | F00764 | add the rule's trade | C0 | D JUMPY | day:nifty_dn_r low AND ctx:pre_prev_ad_ratio low | 675 | 3 | +11.30 | -9.95 | -41.65 to +22.20 | -44.29 | +4.25 | 0.918 |
| MIXED | F03474 | flagged tree picks first | C2 | all | snap:lv_pdl_fail no AND tf3m:bb_width high | 210 | 0 | +17.08 | -10.31 | -50.78 to +23.26 | -54.11 | +1.13 | 0.918 |
| MIXED | F02327 | add the rule's trade | B2 | D JUMPY | mkt:above_vwap high AND mkt:med_r_op high | 1331 | 71 | +17.17 | -10.47 | -56.15 to +19.13 | -56.15 | +2.00 | 0.918 |
| MIXED | F01252 | flagged tree picks first | B1 | D JUMPY | mkt:above_vwap@1530 high | 92 | 294 | +20.44 | -10.71 | -42.55 to +9.98 | -44.25 | +1.60 | 0.836 |
| MIXED | F00684 | flagged tree picks first | C0 | D JUMPY | day:park_rel high | 360 | 0 | +1.49 | -10.79 | -46.26 to +17.23 | -46.26 | +1.88 | 0.918 |
| MIXED | F03507 | flagged tree picks first | C2 | all | tf1h:bb_width high, THEN snap:lv_pdl_fail no | 184 | 0 | +5.60 | -10.86 | -43.82 to +15.46 | -45.82 | +3.47 | 0.899 |
| MIXED | F00086 | flagged tree picks first | B0 | all | snap:nifty_r_op@1115 high AND ctx:pre_small_ret high | 283 | 0 | +23.19 | -10.97 | -38.35 to +9.04 | -40.09 | +0.96 | 0.836 |
| MIXED | F03803 | add the rule's trade | C2 | D JUMPY | snap:h_vwap_dist_med high, THEN snap:lv_pwl_fail no | 294 | 104 | +5.87 | -10.99 | -28.13 to +1.57 | -28.42 | +1.42 | 0.575 |
| MIXED | F00565 | flagged tree picks first | C0 | all | ctx:pre_ad_ratio_10 low AND ctx:pre_prev_ad_ratio low | 443 | 0 | +3.45 | -11.04 | -47.73 to +23.82 | -47.76 | +4.01 | 0.918 |
| MIXED | F00086 | add the rule's trade | B0 | all | snap:nifty_r_op@1115 high AND ctx:pre_small_ret high | 735 | 18 | +12.80 | -12.09 | -42.62 to +8.12 | -43.68 | +0.00 | 0.836 |
| MIXED | F01480 | flagged tree picks first | C1 | all | tf15m:bb_width high AND open:gap_pct low | 62 | 173 | +23.24 | -12.69 | -44.78 to +12.95 | -45.23 | +4.30 | 0.836 |
| MIXED | F00736 | flagged tree picks first | C0 | D JUMPY | snap:rv@1445 high AND tf1h:bb_pctb low | 227 | 0 | +17.56 | -12.92 | -43.18 to +14.71 | -45.14 | +2.71 | 0.836 |
| MIXED | F03773 | add the rule's trade | C2 | D JUMPY | snap:rv high AND snap:lv_pwl_fail no | 365 | 17 | +4.85 | -13.53 | -33.72 to +4.37 | -35.09 | +3.38 | 0.615 |
| MIXED | F03772 | add the rule's trade | C2 | D JUMPY | snap:worst_bar low AND day:lv_pdc_x low | 330 | 12 | +2.52 | -13.87 | -31.96 to +1.32 | -31.96 | +2.19 | 0.575 |
| MIXED | F03474 | add the rule's trade | C2 | all | snap:lv_pdl_fail no AND tf3m:bb_width high | 1116 | 170 | +4.09 | -14.33 | -38.32 to +5.16 | -38.32 | +5.32 | 0.639 |
| MIXED | F00738 | add the rule's trade | C0 | D JUMPY | snap:gap_ext@1015 high AND xs:xs_sec_rank@0930 low | 342 | 15 | +17.34 | -14.67 | -64.56 to +22.79 | -64.56 | +3.92 | 0.918 |
| MIXED | F00766 | flagged tree picks first | C0 | D JUMPY | snap:nifty_dn_r@1015 low AND ctx:pre_small_ret5 low | 282 | 0 | +23.33 | -15.02 | -38.72 to +2.00 | -39.52 | +1.11 | 0.575 |
| MIXED | F00087 | add the rule's trade | B0 | all | mkt:med_r_op@1530 high AND ctx:pre_nifty_ret high | 913 | 17 | +15.47 | -15.25 | -59.78 to +15.82 | -61.11 | -0.00 | 0.836 |
| MIXED | F03794 | add the rule's trade | C2 | D JUMPY | ctx:score_D high, THEN xs:xs_r_op low | 427 | 22 | +4.59 | -15.36 | -38.84 to +3.20 | -39.44 | +5.62 | 0.615 |
| MIXED | F01046 | flagged tree picks first | B1 | all | mkt:med_r_op@1530 high AND ctx:pre_small_ret high | 80 | 431 | +19.09 | -16.44 | -46.83 to +3.44 | -48.67 | +0.52 | 0.615 |
| MIXED | F03813 | add the rule's trade | C2 | D JUMPY | tf45m:bb_width high, THEN tf15m:new_low20 yes | 624 | 127 | +5.98 | -16.98 | -46.14 to +4.31 | -47.70 | +6.61 | 0.615 |
| MIXED | F00769 | flagged tree picks first | C0 | D JUMPY | ctx:pre_small_ret5 low AND ctx:pre_prev_ad_ratio low | 327 | 0 | +6.24 | -17.27 | -52.41 to +5.67 | -52.62 | +0.00 | 0.615 |
| MIXED | F00081 | flagged tree picks first | B0 | all | mkt:above_vwap@1445 high AND ctx:pre_small_ret high | 327 | 0 | +21.20 | -17.52 | -48.33 to +3.01 | -50.02 | +1.92 | 0.614 |
| MIXED | F02027 | flagged tree picks first | B2 | all | mkt:above_vwap high AND mkt:broke_pdl:chg low | 149 | 0 | +7.21 | -17.77 | -53.18 to +7.67 | -56.62 | +1.05 | 0.672 |
| MIXED | F00542 | flagged tree picks first | C0 | all | tf30m:atr_pct high AND tf45m:bb_width high | 630 | 0 | +4.42 | -17.79 | -51.24 to +10.60 | -52.41 | +6.37 | 0.703 |
| MIXED | F01048 | flagged tree picks first | B1 | all | snap:nifty_r_op@1115 high AND ctx:pre_small_ret high | 48 | 215 | +19.13 | -17.79 | -45.49 to -1.99 | -48.63 | +0.96 | 0.575 |
| MIXED | F02025 | flagged tree picks first | B2 | all | snap:nifty_r_op high AND mkt:up_pdc high | 84 | 0 | +11.44 | -17.93 | -45.30 to -2.08 | -46.46 | -0.00 | 0.575 |
| MIXED | F01050 | flagged tree picks first | B1 | all | mkt:med_r_op@1530 high AND ctx:pre_nifty_ret high | 52 | 267 | +21.55 | -18.46 | -47.11 to -2.17 | -47.59 | +2.24 | 0.575 |
| MIXED | F01044 | flagged tree picks first | B1 | all | mkt:above_vwap@1445 high AND ctx:pre_small_ret high | 57 | 248 | +20.00 | -18.48 | -49.03 to +1.12 | -50.55 | +1.92 | 0.575 |
| MIXED | F00563 | flagged tree picks first | C0 | all | snap:nifty_dn_r@1315 low AND ctx:pre_small_ret5 low | 443 | 0 | +0.40 | -19.43 | -48.20 to +0.69 | -52.43 | +5.63 | 0.575 |
| MIXED | F00766 | add the rule's trade | C0 | D JUMPY | snap:nifty_dn_r@1015 low AND ctx:pre_small_ret5 low | 705 | 8 | +1.03 | -20.17 | -69.74 to +17.49 | -69.74 | +10.03 | 0.836 |
| MIXED | F00087 | flagged tree picks first | B0 | all | mkt:med_r_op@1530 high AND ctx:pre_nifty_ret high | 346 | 0 | +9.03 | -20.40 | -53.58 to -0.23 | -55.74 | +2.24 | 0.575 |
| MIXED | F02327 | flagged tree picks first | B2 | D JUMPY | mkt:above_vwap high AND mkt:med_r_op high | 117 | 0 | +22.08 | -20.49 | -64.40 to +7.01 | -64.54 | +2.14 | 0.656 |
| MIXED | F00573 | flagged tree picks first | C0 | all | ctx:pre_mid_ret5 low AND ctx:pre_prev_small_ret low | 439 | 0 | +8.02 | -20.96 | -56.76 to +2.18 | -60.97 | +0.63 | 0.575 |
| MIXED | F03465 | add the rule's trade | C2 | all | snap:rv high AND xs:xs_r_pdc low | 1110 | 62 | +0.54 | -21.43 | -57.36 to +3.78 | -57.36 | +7.55 | 0.589 |
| MIXED | F02017 | flagged tree picks first | B2 | all | mkt:up_pdc high AND mkt:med_r_op:chg high | 96 | 0 | +10.69 | -22.59 | -55.53 to -0.52 | -56.58 | +0.95 | 0.575 |
| MIXED | F02016 | flagged tree picks first | B2 | all | mkt:broke_pdh high AND mkt:med_r_op:chg high | 58 | 0 | +7.35 | -22.76 | -54.72 to -1.13 | -57.65 | +1.06 | 0.575 |
| MIXED | F02015 | flagged tree picks first | B2 | all | mkt:broke_pdl low AND mkt:med_r_op:chg high | 68 | 0 | +4.33 | -23.28 | -58.16 to +0.59 | -60.46 | +0.79 | 0.575 |
| MIXED | F00567 | flagged tree picks first | C0 | all | mkt:broke_pdh@1115 low AND ctx:pre_small_ret5 low | 506 | 0 | +9.90 | -23.30 | -59.75 to +2.72 | -61.44 | +1.93 | 0.575 |
| MIXED | F00988 | skip the tree's trade | B1 | all | open:gap_pct high | 103 | 236 | +8.10 | -23.49 | -74.78 to +11.24 | -76.12 | +1.23 | 0.660 |
| MIXED | F00732 | add the rule's trade | C0 | D JUMPY | snap:h_rv_rel_mad@0945 high AND tf45m:bb_width high | 452 | 63 | +13.45 | -23.60 | -67.58 to +9.88 | -68.46 | +7.60 | 0.664 |
| MIXED | F02018 | flagged tree picks first | B2 | all | mkt:above_vwap high AND mkt:med_r_pdc high | 92 | 0 | +11.76 | -23.70 | -54.81 to -2.80 | -58.21 | +0.95 | 0.575 |
| MIXED | F03459 | add the rule's trade | C2 | all | snap:rv high AND tf15m:macd_hist_chg low | 1084 | 88 | +4.05 | -24.51 | -59.06 to +1.80 | -59.73 | +6.48 | 0.575 |
| MIXED | F02028 | flagged tree picks first | B2 | all | mkt:med_r_op high AND mkt:med_r_pdc high | 116 | 0 | +2.48 | -24.56 | -56.06 to -3.82 | -59.15 | +0.95 | 0.575 |
| MIXED | F00765 | flagged tree picks first | C0 | D JUMPY | mkt:broke_pdh@1115 low AND ctx:pre_prev_mid_ret low | 289 | 0 | +8.14 | -26.65 | -64.20 to -4.98 | -64.20 | +0.00 | 0.501 |
| MIXED | F00695 | add the rule's trade | C0 | D JUMPY | tf4h:macd_hist_chg low | 1052 | 43 | +5.02 | -29.28 | -82.41 to +26.12 | -85.56 | +9.59 | 0.836 |
| MIXED | F00698 | add the rule's trade | C0 | D JUMPY | tf1h:bb_squeeze high | 852 | 16 | +3.60 | -32.19 | -84.53 to +11.43 | -89.19 | +12.40 | 0.615 |
| MIXED | F00765 | add the rule's trade | C0 | D JUMPY | mkt:broke_pdh@1115 low AND ctx:pre_prev_mid_ret low | 706 | 28 | +2.32 | -34.19 | -86.92 to +2.24 | -87.57 | +4.21 | 0.575 |
| MIXED | F00702 | flagged tree picks first | C0 | D JUMPY | snap:lv_pwl_dist@1445 low | 755 | 0 | +0.38 | -36.16 | -86.93 to -7.96 | -86.93 | +2.32 | 0.468 |
| MIXED | F00684 | add the rule's trade | C0 | D JUMPY | day:park_rel high | 739 | 18 | +8.07 | -37.88 | -113.19 to +6.56 | -113.19 | +8.63 | 0.580 |
| MIXED | F00543 | add the rule's trade | C0 | all | tf15m:bb_width high AND tf45m:bb_width high | 1205 | 12 | +4.95 | -44.48 | -107.64 to +1.26 | -109.19 | +5.66 | 0.575 |
| MIXED | F00699 | add the rule's trade | C0 | D JUMPY | tf2h:macd_hist_atr low | 1283 | 53 | +22.51 | -55.36 | -126.95 to -4.10 | -126.95 | +10.28 | 0.575 |
| MIXED | F00544 | add the rule's trade | C0 | all | day:lv_pdh_dist low AND tf2h:macd_hist_atr low | 1650 | 36 | +10.18 | -55.39 | -127.49 to -3.88 | -127.49 | +7.98 | 0.575 |
| MIXED | F00702 | add the rule's trade | C0 | D JUMPY | snap:lv_pwl_dist@1445 low | 1420 | 92 | +18.81 | -59.09 | -139.55 to -5.27 | -139.91 | +14.79 | 0.575 |
| HURTS | F00569 | flagged tree picks first | C0 | all | mkt:med_r_op@0945 low AND ctx:pre_mid_ret5 low | 410 | 0 | -8.24 | -0.42 | -34.37 to +28.03 | -35.92 | +0.00 | 0.996 |
| HURTS | F03655 | flagged tree picks first | C2 | D CALM | ctx:pre_state_r20 high, THEN pos:r_now low | 14 | 0 | -0.74 | -0.74 | -16.79 to +14.76 | -17.76 | -0.00 | 0.998 |
| HURTS | F01013 | flagged tree picks first | B1 | all | snap:nifty_dn_r@1015 high AND tf45m:ema21_dist low | 32 | 97 | -12.75 | -0.93 | -9.78 to +7.44 | -10.10 | -0.00 | 0.977 |
| HURTS | F00572 | flagged tree picks first | C0 | all | mkt:broke_pdl@1445 high AND ctx:pre_mid_ret5 low | 469 | 0 | -0.27 | -1.33 | -25.62 to +15.97 | -26.40 | +0.00 | 0.977 |
| HURTS | F03655 | add the rule's trade | C2 | D CALM | ctx:pre_state_r20 high, THEN pos:r_now low | 286 | 21 | -0.63 | -1.39 | -6.98 to +2.45 | -7.06 | -0.00 | 0.836 |
| HURTS | F02680 | sell the tree's trade early | X | all | pos:held high | 1459 | 42 | -8.37 | -1.45 | -32.93 to +27.66 | -33.71 | +1.57 | 0.998 |
| HURTS | F01148 | flagged tree picks first | B1 | D CALM | mkt:med_r_pdc@1445 high AND ctx:pre_nifty_ret high | 10 | 133 | -4.79 | -1.51 | -6.55 to +1.39 | -6.55 | +0.00 | 0.836 |
| HURTS | F00187 | flagged tree picks first | B0 | D CALM | mkt:med_r_pdc@1445 high AND ctx:pre_nifty_ret high | 148 | 0 | -12.01 | -3.95 | -12.86 to +2.61 | -12.86 | -0.00 | 0.798 |
| HURTS | F03653 | flagged tree picks first | C2 | D CALM | tf4h:vol_ratio20 low, THEN pos:dist_dn_atr low | 15 | 0 | -2.96 | -4.29 | -19.29 to +7.95 | -21.23 | -0.00 | 0.918 |
| HURTS | F02338 | add the rule's trade | B2 | D JUMPY | mkt:med_r_pdc high | 1149 | 55 | -13.70 | -4.54 | -41.01 to +18.19 | -41.01 | +1.52 | 0.950 |
| HURTS | F03499 | add the rule's trade | C2 | all | day:h_rv_rel_mad high, THEN tf30m:new_low20 yes | 343 | 133 | -0.29 | -5.54 | -19.11 to +2.28 | -19.11 | -0.00 | 0.615 |
| HURTS | F00531 | flagged tree picks first | C0 | all | tf30m:adx14 high AND tf30m:atr_pct high | 429 | 0 | -0.20 | -5.70 | -36.81 to +23.81 | -37.87 | +5.25 | 0.935 |
| HURTS | F02896 | sell the tree's trade early | X | D CALM | mkt:med_rvol:chg high, THEN pos:held high | 842 | 12 | -6.68 | -6.16 | -34.95 to +18.29 | -34.96 | -1.53 | 0.926 |
| HURTS | F02025 | add the rule's trade | B2 | all | snap:nifty_r_op high AND mkt:up_pdc high | 2258 | 99 | -7.28 | -6.34 | -23.98 to +8.59 | -23.98 | +0.76 | 0.885 |
| HURTS | F03813 | flagged tree picks first | C2 | D JUMPY | tf45m:bb_width high, THEN tf15m:new_low20 yes | 149 | 0 | -12.52 | -7.28 | -39.70 to +17.77 | -39.87 | +0.44 | 0.918 |
| HURTS | F01479 | flagged tree picks first | C1 | all | tf15m:atr_pct high AND open:gap_pct low | 53 | 176 | -0.06 | -7.71 | -31.60 to +9.91 | -32.01 | +1.79 | 0.918 |
| HURTS | F00698 | flagged tree picks first | C0 | D JUMPY | tf1h:bb_squeeze high | 416 | 0 | -14.35 | -7.98 | -42.90 to +22.10 | -42.90 | +1.39 | 0.918 |
| HURTS | F03810 | flagged tree picks first | C2 | D JUMPY | ctx:pre_stock_minus_home low, THEN tf30m:macd_hist_chg low | 120 | 0 | -1.54 | -10.07 | -44.19 to +14.49 | -45.69 | +4.28 | 0.918 |
| HURTS | F00562 | add the rule's trade | C0 | all | mkt:med_r_pdc@1115 low AND ctx:pre_prev_ad_ratio low | 1011 | 16 | -8.07 | -10.14 | -50.62 to +20.15 | -51.16 | -0.16 | 0.918 |
| HURTS | F00539 | flagged tree picks first | C0 | all | xs:xs_r_oc@1530 low AND tf15m:atr_pct high | 535 | 0 | -12.92 | -10.16 | -44.60 to +22.95 | -44.90 | +4.98 | 0.918 |
| HURTS | F02321 | add the rule's trade | B2 | D JUMPY | mkt:med_r_pdc high AND mkt:med_r_op:chg high | 839 | 53 | -5.29 | -10.66 | -48.93 to +12.13 | -48.93 | +2.74 | 0.885 |
| HURTS | F03500 | add the rule's trade | C2 | all | day:h_rv_rel_mad high, THEN tf15m:new_low20 yes | 416 | 117 | -0.44 | -10.97 | -29.07 to +0.45 | -29.07 | -0.00 | 0.575 |
| HURTS | F01677 | flagged tree picks first | C1 | D JUMPY | tf30m:atr_pct high AND open:gap_pct low | 47 | 135 | -3.27 | -11.82 | -39.24 to +12.03 | -41.71 | +6.84 | 0.836 |
| HURTS | F01635 | flagged tree picks first | C1 | D JUMPY | open:gap_pct low | 130 | 296 | -12.46 | -13.04 | -46.26 to +13.57 | -49.50 | +5.15 | 0.836 |
| HURTS | F02319 | add the rule's trade | B2 | D JUMPY | snap:nifty_up_r high AND mkt:med_rvol high | 309 | 7 | -5.69 | -13.23 | -51.91 to +5.95 | -51.91 | +0.00 | 0.660 |
| HURTS | F03799 | add the rule's trade | C2 | D JUMPY | tf1h:bb_squeeze high, THEN tf30m:range_atr high | 353 | 15 | -0.12 | -16.52 | -31.30 to -4.87 | -32.73 | +2.98 | 0.334 |
| HURTS | F02862 | sell the tree's trade early | X | D CALM | day:h_r_op_med low AND ctx:pre_mid_ret5 high | 36 | 0 | -1.32 | -17.19 | -51.83 to +3.66 | -54.75 | +0.27 | 0.615 |
| HURTS | F00543 | flagged tree picks first | C0 | all | tf15m:bb_width high AND tf45m:bb_width high | 569 | 0 | -13.06 | -18.09 | -51.52 to +8.71 | -51.52 | +2.76 | 0.675 |
| HURTS | F00544 | flagged tree picks first | C0 | all | day:lv_pdh_dist low AND tf2h:macd_hist_atr low | 751 | 0 | -0.26 | -19.48 | -61.15 to +12.43 | -62.78 | +6.77 | 0.798 |
| HURTS | F00566 | add the rule's trade | C0 | all | mkt:med_r_pdc@0945 low AND ctx:pre_prev_small_ret low | 1039 | 22 | -9.45 | -19.70 | -75.73 to +18.86 | -75.73 | -0.06 | 0.836 |
| HURTS | F02322 | flagged tree picks first | B2 | D JUMPY | mkt:broke_pdl low AND mkt:med_r_op:chg high | 50 | 0 | -0.95 | -20.24 | -52.41 to +0.14 | -54.69 | +0.79 | 0.575 |
| HURTS | F00699 | flagged tree picks first | C0 | D JUMPY | tf2h:macd_hist_atr low | 597 | 0 | -5.49 | -20.39 | -59.14 to +7.75 | -59.14 | +0.92 | 0.615 |
| HURTS | F02321 | flagged tree picks first | B2 | D JUMPY | mkt:med_r_pdc high AND mkt:med_r_op:chg high | 55 | 0 | -4.60 | -20.40 | -50.17 to -2.12 | -50.17 | +0.69 | 0.575 |
| HURTS | F02338 | flagged tree picks first | B2 | D JUMPY | mkt:med_r_pdc high | 91 | 0 | -11.71 | -21.18 | -50.73 to -3.01 | -51.66 | +0.95 | 0.575 |
| HURTS | F02903 | sell the tree's trade early | X | D CALM | ctx:pre_mid_ret5 high, THEN snap:h_vwap_dist_med low | 100 | 0 | -6.04 | -24.06 | -62.34 to +2.86 | -63.55 | +0.44 | 0.575 |
| HURTS | F00695 | flagged tree picks first | C0 | D JUMPY | tf4h:macd_hist_chg low | 483 | 0 | -1.46 | -24.80 | -61.40 to +3.96 | -65.30 | +7.77 | 0.575 |
| HURTS | F00572 | add the rule's trade | C0 | all | mkt:broke_pdl@1445 high AND ctx:pre_mid_ret5 low | 1266 | 26 | -16.21 | -30.09 | -73.26 to +7.38 | -75.45 | +4.51 | 0.615 |
| HURTS | F00567 | add the rule's trade | C0 | all | mkt:broke_pdh@1115 low AND ctx:pre_small_ret5 low | 1411 | 35 | -21.01 | -30.54 | -85.88 to +7.98 | -85.88 | +6.60 | 0.615 |
| HURTS | F00730 | add the rule's trade | C0 | D JUMPY | snap:h_rv_rel_mad@0945 high AND day:lv_pdh_dist low | 530 | 34 | -0.03 | -30.91 | -80.34 to +3.87 | -80.34 | +6.96 | 0.575 |
| HURTS | F00569 | add the rule's trade | C0 | all | mkt:med_r_op@0945 low AND ctx:pre_mid_ret5 low | 1111 | 21 | -6.75 | -33.83 | -77.48 to +3.40 | -77.48 | +11.48 | 0.575 |
| HURTS | F00769 | add the rule's trade | C0 | D JUMPY | ctx:pre_small_ret5 low AND ctx:pre_prev_ad_ratio low | 776 | 28 | -3.50 | -34.46 | -85.97 to -2.07 | -86.43 | +3.26 | 0.575 |
| HURTS | F00563 | add the rule's trade | C0 | all | snap:nifty_dn_r@1315 low AND ctx:pre_small_ret5 low | 1257 | 8 | -11.06 | -41.90 | -97.89 to -3.39 | -100.07 | +8.50 | 0.575 |
| HURTS | F00565 | add the rule's trade | C0 | all | ctx:pre_ad_ratio_10 low AND ctx:pre_prev_ad_ratio low | 1210 | 32 | -13.72 | -42.30 | -101.83 to -1.71 | -103.66 | +6.06 | 0.575 |
| HURTS | F00573 | add the rule's trade | C0 | all | ctx:pre_mid_ret5 low AND ctx:pre_prev_small_ret low | 1204 | 30 | -7.26 | -43.72 | -96.13 to -12.64 | -96.84 | +4.75 | 0.468 |
| HURTS | F00531 | add the rule's trade | C0 | all | tf30m:adx14 high AND tf30m:atr_pct high | 875 | 4 | -11.88 | -44.90 | -112.29 to +3.06 | -112.94 | +11.97 | 0.575 |
| HURTS | F00539 | add the rule's trade | C0 | all | xs:xs_r_oc@1530 low AND tf15m:atr_pct high | 1088 | 8 | -7.11 | -47.01 | -112.00 to +4.27 | -112.25 | +9.16 | 0.575 |
| HURTS | F00541 | add the rule's trade | C0 | all | day:range_op high AND tf30m:adx14 high | 1047 | 13 | -10.56 | -52.96 | -123.53 to -0.05 | -126.70 | +15.46 | 0.575 |
| HURTS | F00542 | add the rule's trade | C0 | all | tf30m:atr_pct high AND tf45m:bb_width high | 1361 | 11 | -11.26 | -73.83 | -143.24 to -22.32 | -146.86 | +14.98 | 0.334 |
| HURTS | F00491 | add the rule's trade | C0 | all | tf45m:bb_width high | 2439 | 125 | -10.68 | -76.38 | -150.50 to -20.52 | -157.49 | +11.99 | 0.468 |

## ENS book - every variant

| label | id | does | study | population | condition | changed | blocked | 2021-23 | 2024-26 | 95% interval | worst-start low | worst fall change 2024-26 (+ = deeper) | q |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ADDS | F00081 | flagged tree picks first | B0 | all | mkt:above_vwap@1445 high AND ctx:pre_small_ret high | 348 | 0 | +2.14 | +15.94 | +0.26 to +41.11 | -0.49 | +1.30 | 0.575 |
| ADDS | F01044 | flagged tree picks first | B1 | all | mkt:above_vwap@1445 high AND ctx:pre_small_ret high | 40 | 290 | +3.66 | +15.94 | +0.26 to +41.11 | -0.49 | +1.30 | 0.575 |
| ADDS | F00087 | flagged tree picks first | B0 | all | mkt:med_r_op@1530 high AND ctx:pre_nifty_ret high | 363 | 0 | +3.56 | +11.39 | +0.00 to +29.85 | +0.00 | +0.00 | 0.575 |
| LEANS | F00531 | add the rule's trade | C0 | all | tf30m:adx14 high AND tf30m:atr_pct high | 794 | 7 | +21.06 | +29.23 | -9.63 to +98.91 | -34.64 | +9.01 | 0.639 |
| LEANS | F00958 | add the rule's trade | C0 | ENS JUMPY | ctx:pre_ad_ratio_10 low AND ctx:pre_prev_ad_ratio low | 666 | 30 | +3.51 | +24.21 | -3.55 to +56.10 | -4.34 | -3.01 | 0.580 |
| LEANS | F00566 | add the rule's trade | C0 | all | mkt:med_r_pdc@0945 low AND ctx:pre_prev_small_ret low | 1059 | 17 | +2.57 | +23.27 | -14.86 to +62.36 | -18.50 | +1.93 | 0.823 |
| LEANS | F02639 | add the rule's trade | B2 | ENS JUMPY | mkt:med_r_pdc high AND ctx:pre_prev_small_ret low | 372 | 19 | +1.69 | +20.00 | -2.23 to +46.86 | -2.26 | -0.44 | 0.575 |
| LEANS | F02657 | add the rule's trade | B2 | ENS JUMPY | mkt:up_pdc high | 1133 | 55 | +1.32 | +17.83 | -9.45 to +54.05 | -15.27 | +3.29 | 0.713 |
| LEANS | F00541 | add the rule's trade | C0 | all | day:range_op high AND tf30m:adx14 high | 989 | 15 | +3.83 | +17.59 | -20.01 to +75.51 | -41.35 | +9.79 | 0.836 |
| LEANS | F01046 | flagged tree picks first | B1 | all | mkt:med_r_op@1530 high AND ctx:pre_small_ret high | 56 | 500 | +4.69 | +13.88 | -2.11 to +38.54 | -2.89 | +3.24 | 0.589 |
| LEANS | F00955 | add the rule's trade | C0 | ENS JUMPY | snap:nifty_dn_r@1445 low AND ctx:pre_prev_ad_ratio low | 679 | 1 | +7.21 | +13.27 | -13.90 to +42.38 | -16.77 | +4.27 | 0.836 |
| LEANS | F01048 | add the rule's trade | B1 | all | snap:nifty_r_op@1115 high AND ctx:pre_small_ret high | 654 | 23 | +7.38 | +12.07 | -10.72 to +36.32 | -10.72 | -0.25 | 0.836 |
| LEANS | F00084 | flagged tree picks first | B0 | all | mkt:med_r_op@1530 high AND ctx:pre_small_ret high | 583 | 0 | +0.85 | +9.61 | -7.60 to +34.40 | -9.33 | +3.24 | 0.854 |
| LEANS | F00959 | add the rule's trade | C0 | ENS JUMPY | mkt:med_r_op@1015 low AND ctx:pre_small_ret5 low | 653 | 21 | +10.04 | +9.37 | -16.54 to +37.07 | -19.81 | +0.67 | 0.918 |
| LEANS | F01050 | add the rule's trade | B1 | all | mkt:med_r_op@1530 high AND ctx:pre_nifty_ret high | 810 | 26 | +7.79 | +8.83 | -16.30 to +35.37 | -17.46 | +0.61 | 0.918 |
| LEANS | F03499 | flagged tree picks first | C2 | all | day:h_rv_rel_mad high, THEN tf30m:new_low20 yes | 85 | 0 | +6.91 | +8.10 | -2.95 to +21.61 | -3.05 | -0.53 | 0.679 |
| LEANS | F01050 | flagged tree picks first | B1 | all | mkt:med_r_op@1530 high AND ctx:pre_nifty_ret high | 32 | 312 | +0.79 | +7.70 | -0.05 to +23.04 | -0.07 | +0.00 | 0.715 |
| LEANS | F03470 | flagged tree picks first | C2 | all | snap:lv_pdl_fail no AND day:h_rv_rel_mad high | 85 | 0 | +1.69 | +7.31 | -4.55 to +21.93 | -5.01 | -0.53 | 0.798 |
| LEANS | F02643 | add the rule's trade | B2 | ENS JUMPY | mkt:up_pdc high AND ctx:pre_small_ret low | 336 | 12 | +3.22 | +6.33 | -0.74 to +15.67 | -0.83 | -0.66 | 0.575 |
| LEANS | F00086 | flagged tree picks first | B0 | all | snap:nifty_r_op@1115 high AND ctx:pre_small_ret high | 287 | 0 | +3.21 | +5.60 | -12.14 to +29.95 | -14.20 | +0.00 | 0.918 |
| LEANS | F01048 | flagged tree picks first | B1 | all | snap:nifty_r_op@1115 high AND ctx:pre_small_ret high | 39 | 236 | +2.24 | +5.60 | -12.14 to +29.95 | -14.20 | +0.00 | 0.918 |
| LEANS | F02016 | flagged tree picks first | B2 | all | mkt:broke_pdh high AND mkt:med_r_op:chg high | 35 | 0 | +1.81 | +5.16 | -9.03 to +27.13 | -10.52 | +1.67 | 0.918 |
| LEANS | F01338 | add the rule's trade | B1 | ENS CALM | mkt:broke_pdh@1115 high AND mkt:med_r_pdc@1315 high | 641 | 16 | +12.47 | +5.12 | -24.87 to +23.10 | -24.87 | +0.39 | 0.998 |
| LEANS | F04086 | add the rule's trade | C2 | ENS JUMPY | xs:xs_range_atr high, THEN tf30m:new_low20 yes | 287 | 56 | +6.02 | +3.58 | -5.51 to +15.31 | -6.55 | -0.00 | 0.888 |
| LEANS | F03500 | flagged tree picks first | C2 | all | day:h_rv_rel_mad high, THEN tf15m:new_low20 yes | 84 | 0 | +8.89 | +3.53 | -4.18 to +13.99 | -4.86 | +0.00 | 0.918 |
| LEANS | F01046 | add the rule's trade | B1 | all | mkt:med_r_op@1530 high AND ctx:pre_small_ret high | 1312 | 53 | +6.94 | +3.03 | -35.25 to +31.34 | -35.25 | +2.03 | 0.996 |
| LEANS | F04062 | add the rule's trade | C2 | ENS JUMPY | xs:xs_range_atr high AND tf15m:stoch_d low | 221 | 12 | +3.59 | +1.89 | -8.30 to +15.45 | -9.79 | -0.55 | 0.946 |
| LEANS | F01384 | skip the tree's trade | B1 | ENS JUMPY | xs:xs_vwap_dist@1530 high | 36 | 6 | +3.15 | +1.35 | -4.18 to +16.90 | -57.77 | +0.49 | 0.918 |
| LEANS | F00874 | flagged tree picks first | C0 | ENS JUMPY | tf1h:macd_hist_atr low | 462 | 0 | +16.61 | +1.22 | -29.04 to +36.92 | -33.57 | +4.01 | 0.998 |
| LEANS | F00929 | add the rule's trade | C0 | ENS JUMPY | tf15m:di_spread low AND tf1h:bb_squeeze high | 401 | 12 | +2.69 | +1.22 | -30.06 to +29.45 | -34.20 | -0.05 | 0.998 |
| LEANS | F03501 | add the rule's trade | C2 | all | day:avg20_vwap_dist high, THEN pos:dist_dn_atr low | 408 | 43 | +1.65 | +1.04 | -6.45 to +11.26 | -7.51 | -0.01 | 0.960 |
| LEANS | F02025 | add the rule's trade | B2 | all | snap:nifty_r_op high AND mkt:up_pdc high | 2199 | 111 | +2.76 | +0.87 | -25.29 to +22.60 | -25.82 | +4.63 | 0.998 |
| LEANS | F00084 | add the rule's trade | B0 | all | mkt:med_r_op@1530 high AND ctx:pre_small_ret high | 1378 | 36 | +6.04 | +0.86 | -49.37 to +38.46 | -49.37 | +6.05 | 0.994 |
| LEANS | F01479 | add the rule's trade | C1 | all | tf15m:atr_pct high AND open:gap_pct low | 387 | 14 | +0.17 | +0.81 | -7.85 to +7.23 | -8.62 | +0.47 | 0.994 |
| LEANS | F03464 | add the rule's trade | C2 | all | day:h_rv_rel_med high AND xs:xs_r_pdc low | 579 | 101 | +4.67 | +0.25 | -5.55 to +8.79 | -7.34 | +0.61 | 0.977 |
| LEANS | F02773 | sell the tree's trade early | X | all | pos:held high, THEN tf30m:ret1 high | 1674 | 45 | +1.55 | +0.06 | -17.34 to +16.07 | -21.02 | -1.15 | 0.994 |
| MIXED | F00954 | add the rule's trade | C0 | ENS JUMPY | mkt:broke_pdl@1445 high AND ctx:pre_prev_ad_ratio low | 664 | 27 | -10.60 | +28.97 | -3.61 to +66.99 | -6.14 | +0.41 | 0.575 |
| MIXED | F00874 | add the rule's trade | C0 | ENS JUMPY | tf1h:macd_hist_atr low | 965 | 33 | -6.46 | +28.59 | -11.36 to +78.62 | -12.97 | +6.31 | 0.672 |
| MIXED | F02025 | flagged tree picks first | B2 | all | snap:nifty_r_op high AND mkt:up_pdc high | 37 | 0 | -14.71 | +13.81 | -0.14 to +36.55 | -0.62 | +0.74 | 0.575 |
| MIXED | F00567 | add the rule's trade | C0 | all | mkt:broke_pdh@1115 low AND ctx:pre_small_ret5 low | 1433 | 36 | -0.12 | +11.61 | -22.21 to +52.00 | -25.27 | -1.42 | 0.918 |
| MIXED | F00889 | flagged tree picks first | C0 | ENS JUMPY | snap:h_range_atr_pct@1115 high | 320 | 0 | -10.12 | +8.95 | -19.73 to +45.08 | -22.54 | +0.10 | 0.918 |
| MIXED | F03464 | flagged tree picks first | C2 | all | day:h_rv_rel_med high AND xs:xs_r_pdc low | 74 | 0 | -2.88 | +8.37 | -0.76 to +21.21 | -0.76 | -0.53 | 0.580 |
| MIXED | F02017 | flagged tree picks first | B2 | all | mkt:up_pdc high AND mkt:med_r_op:chg high | 51 | 0 | -2.79 | +7.40 | -11.50 to +35.37 | -13.05 | +1.67 | 0.918 |
| MIXED | F01390 | flagged tree picks first | B1 | ENS JUMPY | tf30m:up_count5 low AND ctx:pre_beta_home high | 52 | 162 | -3.32 | +6.76 | -12.79 to +24.93 | -14.09 | +0.33 | 0.918 |
| MIXED | F02017 | add the rule's trade | B2 | all | mkt:up_pdc high AND mkt:med_r_op:chg high | 2601 | 139 | -11.08 | +6.11 | -14.94 to +27.42 | -16.22 | -0.89 | 0.918 |
| MIXED | F02495 | add the rule's trade | B2 | ENS CALM | mkt:up_pdc high AND mkt:above_vwap high | 1872 | 48 | -32.88 | +5.64 | -21.62 to +37.46 | -23.59 | +8.60 | 0.960 |
| MIXED | F02657 | flagged tree picks first | B2 | ENS JUMPY | mkt:up_pdc high | 85 | 0 | -6.16 | +5.46 | -12.77 to +33.37 | -15.55 | +1.67 | 0.948 |
| MIXED | F02018 | flagged tree picks first | B2 | all | mkt:above_vwap high AND mkt:med_r_pdc high | 57 | 0 | -1.27 | +5.28 | -14.61 to +33.32 | -17.59 | +1.67 | 0.938 |
| MIXED | F02639 | flagged tree picks first | B2 | ENS JUMPY | mkt:med_r_pdc high AND ctx:pre_prev_small_ret low | 27 | 0 | -0.60 | +4.46 | -11.04 to +25.08 | -12.65 | +0.74 | 0.927 |
| MIXED | F00542 | flagged tree picks first | C0 | all | tf30m:atr_pct high AND tf45m:bb_width high | 557 | 0 | -12.89 | +4.44 | -27.84 to +52.19 | -31.55 | +0.86 | 0.976 |
| MIXED | F00988 | skip the tree's trade | B1 | all | open:gap_pct high | 62 | 404 | -0.61 | +4.31 | -8.57 to +20.69 | -9.23 | +4.01 | 0.918 |
| MIXED | F00565 | flagged tree picks first | C0 | all | ctx:pre_ad_ratio_10 low AND ctx:pre_prev_ad_ratio low | 448 | 0 | -15.31 | +4.30 | -17.73 to +30.32 | -20.64 | +3.19 | 0.974 |
| MIXED | F04086 | flagged tree picks first | C2 | ENS JUMPY | xs:xs_range_atr high, THEN tf30m:new_low20 yes | 93 | 0 | -2.99 | +4.18 | -11.51 to +18.31 | -12.45 | -1.63 | 0.918 |
| MIXED | F02015 | flagged tree picks first | B2 | all | mkt:broke_pdl low AND mkt:med_r_op:chg high | 41 | 0 | -3.30 | +3.86 | -12.87 to +29.18 | -14.14 | +1.67 | 0.974 |
| MIXED | F01013 | flagged tree picks first | B1 | all | snap:nifty_dn_r@1015 high AND tf45m:ema21_dist low | 27 | 116 | -7.86 | +3.42 | -1.23 to +8.73 | -1.25 | -0.53 | 0.741 |
| MIXED | F00543 | flagged tree picks first | C0 | all | tf15m:bb_width high AND tf45m:bb_width high | 513 | 0 | -14.27 | +3.33 | -29.38 to +46.59 | -33.35 | +1.24 | 0.977 |
| MIXED | F03507 | flagged tree picks first | C2 | all | tf1h:bb_width high, THEN snap:lv_pdl_fail no | 177 | 0 | -13.18 | +2.85 | -19.77 to +23.98 | -22.11 | +4.98 | 0.994 |
| MIXED | F02028 | flagged tree picks first | B2 | all | mkt:med_r_op high AND mkt:med_r_pdc high | 61 | 0 | -1.54 | +2.84 | -15.62 to +27.83 | -18.93 | +1.67 | 0.977 |
| MIXED | F02645 | flagged tree picks first | B2 | ENS JUMPY | mkt:up_op high AND mkt:med_r_pdc high | 59 | 0 | -6.13 | +2.84 | -15.62 to +27.83 | -18.93 | +1.67 | 0.977 |
| MIXED | F02645 | add the rule's trade | B2 | ENS JUMPY | mkt:up_op high AND mkt:med_r_pdc high | 911 | 52 | -4.14 | +2.84 | -19.66 to +28.22 | -26.42 | -0.14 | 0.960 |
| MIXED | F02027 | flagged tree picks first | B2 | all | mkt:above_vwap high AND mkt:broke_pdl:chg low | 90 | 0 | -9.12 | +2.65 | -16.45 to +24.57 | -18.71 | +5.33 | 0.977 |
| MIXED | F00562 | flagged tree picks first | C0 | all | mkt:med_r_pdc@1115 low AND ctx:pre_prev_ad_ratio low | 372 | 0 | -4.78 | +2.55 | -12.53 to +22.55 | -13.79 | +1.12 | 0.977 |
| MIXED | F01909 | add the rule's trade | C1 | ENS JUMPY | mkt:med_r_op@1015 low AND ctx:pre_small_ret5 low | 550 | 31 | -2.22 | +1.91 | -1.90 to +6.16 | -2.26 | -0.28 | 0.836 |
| MIXED | F00531 | flagged tree picks first | C0 | all | tf30m:adx14 high AND tf30m:atr_pct high | 421 | 0 | -5.51 | +0.45 | -19.78 to +27.17 | -21.34 | +0.02 | 0.994 |
| MIXED | F00565 | add the rule's trade | C0 | all | ctx:pre_ad_ratio_10 low AND ctx:pre_prev_ad_ratio low | 1234 | 37 | +21.54 | -0.06 | -44.71 to +46.61 | -50.31 | +9.14 | 0.998 |
| MIXED | F04056 | add the rule's trade | C2 | ENS JUMPY | xs:xs_range_atr high AND xs:xs_sec_rank low | 247 | 10 | +5.63 | -0.36 | -10.56 to +11.11 | -11.37 | +0.90 | 0.998 |
| MIXED | F04056 | flagged tree picks first | C2 | ENS JUMPY | xs:xs_range_atr high AND xs:xs_sec_rank low | 59 | 0 | +0.65 | -0.62 | -6.99 to +2.91 | -8.01 | +1.30 | 0.918 |
| MIXED | F01480 | add the rule's trade | C1 | all | tf15m:bb_width high AND open:gap_pct low | 402 | 21 | +2.50 | -0.63 | -6.82 to +5.52 | -8.10 | +0.50 | 0.977 |
| MIXED | F04103 | add the rule's trade | C2 | ENS JUMPY | snap:h_rv_rel_pct high, THEN snap:idio_rv:chg high | 287 | 37 | +5.58 | -0.87 | -10.00 to +9.03 | -11.07 | -0.94 | 0.994 |
| MIXED | F00086 | add the rule's trade | B0 | all | snap:nifty_r_op@1115 high AND ctx:pre_small_ret high | 678 | 22 | +0.27 | -1.15 | -36.91 to +30.59 | -41.37 | +0.70 | 0.998 |
| MIXED | F04062 | flagged tree picks first | C2 | ENS JUMPY | xs:xs_range_atr high AND tf15m:stoch_d low | 60 | 0 | +6.66 | -1.99 | -17.01 to +8.31 | -19.51 | +5.96 | 0.930 |
| MIXED | F03507 | add the rule's trade | C2 | all | tf1h:bb_width high, THEN snap:lv_pdl_fail no | 685 | 179 | +4.56 | -2.36 | -20.24 to +14.72 | -22.75 | +4.59 | 0.994 |
| MIXED | F00420 | skip the tree's trade | B0 | ENS JUMPY | xs:xs_vwap_dist@1530 high | 48 | 0 | +2.31 | -2.46 | -11.84 to +13.83 | -61.42 | +0.49 | 0.998 |
| MIXED | F03499 | add the rule's trade | C2 | all | day:h_rv_rel_mad high, THEN tf30m:new_low20 yes | 317 | 143 | +3.35 | -2.46 | -7.12 to +1.47 | -8.31 | +0.44 | 0.756 |
| MIXED | F00956 | add the rule's trade | C0 | ENS JUMPY | mkt:broke_pdh@1115 low AND mkt:med_r_op@0945 low | 782 | 20 | +1.63 | -2.60 | -40.45 to +35.52 | -48.42 | +8.88 | 0.994 |
| MIXED | F03500 | add the rule's trade | C2 | all | day:h_rv_rel_mad high, THEN tf15m:new_low20 yes | 378 | 119 | +2.88 | -2.79 | -9.09 to +2.92 | -10.30 | -0.31 | 0.836 |
| MIXED | F01370 | skip the tree's trade | B1 | ENS JUMPY | tf2h:ret3 high | 44 | 8 | +0.62 | -2.99 | -11.67 to +13.78 | -62.71 | +3.25 | 0.998 |
| MIXED | F00560 | add the rule's trade | C0 | all | day:nifty_dn_r low AND ctx:pre_prev_ad_ratio low | 1093 | 4 | +21.75 | -3.21 | -44.04 to +41.94 | -54.29 | +6.86 | 0.994 |
| MIXED | F00933 | add the rule's trade | C0 | ENS JUMPY | snap:box_width_rel@1015 high AND tf45m:mfi14 low | 418 | 17 | +6.63 | -3.32 | -31.27 to +26.10 | -35.32 | +4.72 | 0.974 |
| MIXED | F00539 | flagged tree picks first | C0 | all | xs:xs_r_oc@1530 low AND tf15m:atr_pct high | 513 | 0 | +6.56 | -3.44 | -30.51 to +27.78 | -34.47 | -0.53 | 0.977 |
| MIXED | F03470 | add the rule's trade | C2 | all | snap:lv_pdl_fail no AND day:h_rv_rel_mad high | 357 | 108 | +4.33 | -4.12 | -11.26 to +2.11 | -13.07 | -0.17 | 0.690 |
| MIXED | F01877 | add the rule's trade | C1 | ENS JUMPY | day:avg5_r_seg5 low AND open:gap_pct low | 247 | 20 | +1.61 | -5.00 | -16.17 to +3.03 | -19.08 | +0.66 | 0.885 |
| MIXED | F00573 | add the rule's trade | C0 | all | ctx:pre_mid_ret5 low AND ctx:pre_prev_small_ret low | 1220 | 32 | +9.78 | -5.33 | -51.01 to +44.63 | -58.98 | +9.14 | 0.977 |
| MIXED | F00817 | flagged tree picks first | C0 | ENS CALM | day:lv_pdh_dist low AND tf3m:adx14 high | 110 | 0 | +4.57 | -6.54 | -22.25 to +11.64 | -56.42 | +3.20 | 0.946 |
| MIXED | F00926 | flagged tree picks first | C0 | ENS JUMPY | snap:fall_op@0945 low AND tf30m:ret5 low | 234 | 0 | +2.64 | -8.01 | -24.67 to +5.43 | -27.73 | +4.84 | 0.836 |
| MIXED | F04139 | flagged tree picks first | C2 | ENS JUMPY | snap:nifty_dn_r low AND day:nifty_dn_r low | 126 | 0 | +0.62 | -8.41 | -33.58 to +18.82 | -37.66 | +7.10 | 0.918 |
| MIXED | F04139 | add the rule's trade | C2 | ENS JUMPY | snap:nifty_dn_r low AND day:nifty_dn_r low | 773 | 6 | +5.22 | -8.72 | -24.95 to +7.21 | -28.95 | +5.00 | 0.836 |
| MIXED | F01016 | flagged tree picks first | B1 | all | snap:h_rv_rel_med@1015 high AND open:gap_pct low | 53 | 213 | +3.45 | -9.77 | -33.38 to +8.55 | -37.25 | +1.68 | 0.823 |
| MIXED | F03465 | add the rule's trade | C2 | all | snap:rv high AND xs:xs_r_pdc low | 946 | 54 | +9.61 | -10.37 | -24.78 to +4.44 | -29.17 | +3.37 | 0.675 |
| MIXED | F00087 | add the rule's trade | B0 | all | mkt:med_r_op@1530 high AND ctx:pre_nifty_ret high | 856 | 14 | +9.53 | -10.48 | -45.48 to +18.73 | -52.17 | +3.57 | 0.918 |
| MIXED | F04050 | add the rule's trade | C2 | ENS JUMPY | snap:rv high AND tf15m:macd_hist_chg low | 601 | 41 | +7.87 | -11.23 | -28.45 to +5.23 | -33.81 | +5.23 | 0.715 |
| MIXED | F00562 | add the rule's trade | C0 | all | mkt:med_r_pdc@1115 low AND ctx:pre_prev_ad_ratio low | 1032 | 17 | +6.68 | -11.39 | -36.00 to +31.56 | -80.01 | +5.89 | 0.994 |
| MIXED | F00544 | flagged tree picks first | C0 | all | day:lv_pdh_dist low AND tf2h:macd_hist_atr low | 863 | 0 | +7.80 | -13.79 | -56.84 to +38.64 | -65.29 | +6.25 | 0.921 |
| MIXED | F03459 | add the rule's trade | C2 | all | snap:rv high AND tf15m:macd_hist_chg low | 936 | 88 | +11.06 | -13.86 | -32.34 to +2.52 | -37.60 | +6.40 | 0.613 |
| MIXED | F00889 | add the rule's trade | C0 | ENS JUMPY | snap:h_range_atr_pct@1115 high | 634 | 10 | +1.71 | -14.48 | -50.48 to +16.57 | -56.18 | +6.76 | 0.836 |
| MIXED | F00882 | flagged tree picks first | C0 | ENS JUMPY | day:lv_pdh_dist low | 921 | 0 | +3.69 | -15.39 | -50.15 to +23.85 | -58.77 | +3.40 | 0.918 |
| MIXED | F03474 | add the rule's trade | C2 | all | snap:lv_pdl_fail no AND tf3m:bb_width high | 978 | 193 | +5.14 | -15.42 | -32.45 to -0.46 | -36.27 | +6.36 | 0.575 |
| MIXED | F00464 | skip the tree's trade | B0 | ENS JUMPY | snap:idio_rv@1445 high AND day:mins_since_box_brk high | 51 | 0 | +4.36 | -15.51 | -38.16 to +1.73 | -42.91 | +0.04 | 0.575 |
| MIXED | F00933 | flagged tree picks first | C0 | ENS JUMPY | snap:box_width_rel@1015 high AND tf45m:mfi14 low | 241 | 0 | +1.88 | -16.01 | -41.89 to +7.45 | -49.49 | +4.01 | 0.690 |
| MIXED | F00542 | add the rule's trade | C0 | all | tf30m:atr_pct high AND tf45m:bb_width high | 1166 | 11 | +13.90 | -17.19 | -52.18 to +48.62 | -83.90 | +16.69 | 0.950 |
| MIXED | F00569 | add the rule's trade | C0 | all | mkt:med_r_op@0945 low AND ctx:pre_mid_ret5 low | 1117 | 21 | +22.63 | -21.41 | -59.85 to +15.29 | -69.36 | +8.96 | 0.823 |
| MIXED | F00491 | flagged tree picks first | C0 | all | tf45m:bb_width high | 1186 | 0 | +5.77 | -21.73 | -56.10 to +7.82 | -65.39 | +3.56 | 0.656 |
| MIXED | F00544 | add the rule's trade | C0 | all | day:lv_pdh_dist low AND tf2h:macd_hist_atr low | 1841 | 41 | +11.54 | -25.05 | -57.38 to +37.23 | -107.03 | +13.94 | 0.918 |
| MIXED | F00926 | add the rule's trade | C0 | ENS JUMPY | snap:fall_op@0945 low AND tf30m:ret5 low | 499 | 4 | +14.09 | -27.78 | -65.98 to +9.41 | -75.82 | +12.90 | 0.615 |
| HURTS | F03501 | flagged tree picks first | C2 | all | day:avg20_vwap_dist high, THEN pos:dist_dn_atr low | 37 | 0 | -4.22 | -0.04 | -10.91 to +15.81 | -12.53 | +2.95 | 0.994 |
| HURTS | F01016 | add the rule's trade | B1 | all | snap:h_rv_rel_med@1015 high AND open:gap_pct low | 383 | 73 | -4.05 | -0.09 | -38.22 to +40.18 | -67.00 | +9.29 | 0.994 |
| HURTS | F00958 | flagged tree picks first | C0 | ENS JUMPY | ctx:pre_ad_ratio_10 low AND ctx:pre_prev_ad_ratio low | 294 | 0 | -14.43 | -0.30 | -24.12 to +29.00 | -27.84 | +8.40 | 0.998 |
| HURTS | F01869 | add the rule's trade | C1 | ENS JUMPY | day:avg5_vwap_dist low AND open:gap_pct low | 317 | 33 | -1.47 | -0.30 | -12.78 to +9.31 | -15.10 | +0.77 | 0.998 |
| HURTS | F02647 | flagged tree picks first | B2 | ENS JUMPY | mkt:up_op high AND mkt:broke_pdh:chg high | 58 | 0 | -16.19 | -0.75 | -14.60 to +13.62 | -16.57 | +5.33 | 0.994 |
| HURTS | F04103 | flagged tree picks first | C2 | ENS JUMPY | snap:h_rv_rel_pct high, THEN snap:idio_rv:chg high | 55 | 0 | -15.33 | -1.81 | -26.45 to +21.99 | -29.32 | +9.38 | 0.977 |
| HURTS | F02028 | add the rule's trade | B2 | all | mkt:med_r_op high AND mkt:med_r_pdc high | 2942 | 93 | -8.09 | -2.00 | -28.82 to +18.42 | -32.40 | +3.23 | 0.961 |
| HURTS | F00817 | add the rule's trade | C0 | ENS CALM | day:lv_pdh_dist low AND tf3m:adx14 high | 285 | 5 | -3.36 | -2.22 | -22.00 to +19.83 | -25.17 | +1.48 | 0.977 |
| HURTS | F02027 | add the rule's trade | B2 | all | mkt:above_vwap high AND mkt:broke_pdl:chg low | 3063 | 253 | -24.90 | -2.55 | -36.96 to +25.65 | -40.68 | +2.73 | 0.977 |
| HURTS | F02018 | add the rule's trade | B2 | all | mkt:above_vwap high AND mkt:med_r_pdc high | 2393 | 82 | -4.13 | -2.62 | -28.69 to +20.45 | -34.00 | +8.22 | 0.977 |
| HURTS | F02643 | flagged tree picks first | B2 | ENS JUMPY | mkt:up_pdc high AND ctx:pre_small_ret low | 21 | 0 | -5.05 | -2.66 | -14.34 to +10.04 | -15.87 | +0.74 | 0.950 |
| HURTS | F01013 | add the rule's trade | B1 | all | snap:nifty_dn_r@1015 high AND tf45m:ema21_dist low | 204 | 16 | -23.48 | -2.83 | -13.25 to +8.69 | -51.70 | +0.06 | 0.974 |
| HURTS | F01877 | flagged tree picks first | C1 | ENS JUMPY | day:avg5_r_seg5 low AND open:gap_pct low | 45 | 89 | -12.05 | -2.99 | -24.06 to +19.44 | -27.63 | +3.66 | 0.977 |
| HURTS | F00883 | add the rule's trade | C0 | ENS JUMPY | tf1h:obv_slope10 low | 1207 | 48 | -18.14 | -3.27 | -53.62 to +51.14 | -59.97 | +18.18 | 0.994 |
| HURTS | F01044 | add the rule's trade | B1 | all | mkt:above_vwap@1445 high AND ctx:pre_small_ret high | 797 | 27 | -0.61 | -3.96 | -24.85 to +15.21 | -26.05 | +0.61 | 0.950 |
| HURTS | F00959 | flagged tree picks first | C0 | ENS JUMPY | mkt:med_r_op@1015 low AND ctx:pre_small_ret5 low | 276 | 0 | -8.76 | -4.15 | -23.30 to +18.36 | -27.58 | +6.08 | 0.950 |
| HURTS | F00541 | flagged tree picks first | C0 | all | day:range_op high AND tf30m:adx14 high | 501 | 0 | -0.61 | -4.31 | -26.89 to +20.11 | -30.62 | +0.97 | 0.979 |
| HURTS | F00929 | flagged tree picks first | C0 | ENS JUMPY | tf15m:di_spread low AND tf1h:bb_squeeze high | 214 | 0 | -0.84 | -4.45 | -35.43 to +22.06 | -37.34 | +2.28 | 0.977 |
| HURTS | F02016 | add the rule's trade | B2 | all | mkt:broke_pdh high AND mkt:med_r_op:chg high | 1710 | 163 | -16.28 | -5.01 | -21.56 to +12.21 | -29.91 | +0.19 | 0.935 |
| HURTS | F00566 | flagged tree picks first | C0 | all | mkt:med_r_pdc@0945 low AND ctx:pre_prev_small_ret low | 382 | 0 | -7.15 | -5.48 | -30.16 to +22.21 | -35.07 | +1.69 | 0.927 |
| HURTS | F01479 | flagged tree picks first | C1 | all | tf15m:atr_pct high AND open:gap_pct low | 43 | 153 | -17.85 | -5.71 | -23.06 to +11.95 | -26.65 | +6.56 | 0.918 |
| HURTS | F02015 | add the rule's trade | B2 | all | mkt:broke_pdl low AND mkt:med_r_op:chg high | 1939 | 154 | -13.91 | -5.82 | -20.43 to +9.48 | -29.77 | -0.00 | 0.918 |
| HURTS | F00567 | flagged tree picks first | C0 | all | mkt:broke_pdh@1115 low AND ctx:pre_small_ret5 low | 511 | 0 | -22.58 | -6.29 | -32.25 to +18.50 | -37.93 | +4.84 | 0.935 |
| HURTS | F00573 | flagged tree picks first | C0 | all | ctx:pre_mid_ret5 low AND ctx:pre_prev_small_ret low | 449 | 0 | -7.53 | -6.80 | -40.60 to +25.96 | -47.14 | +1.06 | 0.950 |
| HURTS | F00954 | flagged tree picks first | C0 | ENS JUMPY | mkt:broke_pdl@1445 high AND ctx:pre_prev_ad_ratio low | 307 | 0 | -8.38 | -7.53 | -35.06 to +21.23 | -39.86 | +4.94 | 0.918 |
| HURTS | F03945 | add the rule's trade | C2 | ENS CALM | snap:h_rv_rel_mad high, THEN pos:r_now low | 295 | 29 | -1.35 | -7.57 | -19.68 to +1.05 | -22.05 | +0.06 | 0.575 |
| HURTS | F01869 | flagged tree picks first | C1 | ENS JUMPY | day:avg5_vwap_dist low AND open:gap_pct low | 60 | 122 | -15.40 | -7.59 | -40.29 to +19.41 | -45.87 | +2.67 | 0.918 |
| HURTS | F02680 | sell the tree's trade early | X | all | pos:held high | 2647 | 66 | -8.80 | -7.71 | -33.80 to +15.95 | -39.25 | +2.89 | 0.923 |
| HURTS | F00882 | add the rule's trade | C0 | ENS JUMPY | day:lv_pdh_dist low | 1775 | 65 | -20.24 | -8.13 | -57.32 to +43.79 | -64.33 | +18.93 | 0.960 |
| HURTS | F03474 | flagged tree picks first | C2 | all | snap:lv_pdl_fail no AND tf3m:bb_width high | 175 | 0 | -7.30 | -8.36 | -34.99 to +13.33 | -38.16 | +5.73 | 0.918 |
| HURTS | F01909 | flagged tree picks first | C1 | ENS JUMPY | mkt:med_r_op@1015 low AND ctx:pre_small_ret5 low | 71 | 165 | -1.66 | -8.44 | -27.98 to +11.46 | -32.83 | +8.47 | 0.885 |
| HURTS | F00572 | flagged tree picks first | C0 | all | mkt:broke_pdl@1445 high AND ctx:pre_mid_ret5 low | 468 | 0 | -9.48 | -9.44 | -34.18 to +15.71 | -39.34 | +4.93 | 0.918 |
| HURTS | F00426 | skip the tree's trade | B0 | ENS JUMPY | tf15m:rsi14 high | 17 | 0 | -2.00 | -10.35 | -19.26 to +1.65 | -70.92 | +3.25 | 0.615 |
| HURTS | F00543 | add the rule's trade | C0 | all | tf15m:bb_width high AND tf45m:bb_width high | 1048 | 11 | -16.65 | -10.55 | -48.44 to +39.88 | -61.87 | +13.95 | 0.950 |
| HURTS | F00434 | skip the tree's trade | B0 | ENS JUMPY | tf15m:bb_pctb high | 32 | 0 | -2.12 | -11.41 | -27.50 to +9.33 | -75.53 | +3.25 | 0.836 |
| HURTS | F01480 | flagged tree picks first | C1 | all | tf15m:bb_width high AND open:gap_pct low | 51 | 177 | -9.88 | -11.47 | -29.09 to +3.15 | -32.83 | +6.56 | 0.615 |
| HURTS | F00572 | add the rule's trade | C0 | all | mkt:broke_pdl@1445 high AND ctx:pre_mid_ret5 low | 1295 | 31 | -7.88 | -11.75 | -49.95 to +32.17 | -59.29 | +10.05 | 0.926 |
| HURTS | F00563 | flagged tree picks first | C0 | all | snap:nifty_dn_r@1315 low AND ctx:pre_small_ret5 low | 483 | 0 | -1.41 | -11.93 | -43.41 to +15.08 | -49.69 | +1.70 | 0.915 |
| HURTS | F00955 | flagged tree picks first | C0 | ENS JUMPY | snap:nifty_dn_r@1445 low AND ctx:pre_prev_ad_ratio low | 276 | 0 | -2.45 | -12.09 | -43.96 to +18.61 | -49.84 | +6.72 | 0.918 |
| HURTS | F00569 | flagged tree picks first | C0 | all | mkt:med_r_op@0945 low AND ctx:pre_mid_ret5 low | 409 | 0 | -8.47 | -12.78 | -38.24 to +9.13 | -45.70 | +1.69 | 0.836 |
| HURTS | F01390 | add the rule's trade | B1 | ENS JUMPY | tf30m:up_count5 low AND ctx:pre_beta_home high | 390 | 19 | -20.04 | -13.13 | -46.28 to +19.60 | -76.66 | +1.30 | 0.918 |
| HURTS | F01376 | skip the tree's trade | B1 | ENS JUMPY | tf3m:ema50_dist high | 36 | 6 | -0.75 | -13.20 | -28.38 to +5.95 | -75.47 | +3.25 | 0.756 |
| HURTS | F00081 | add the rule's trade | B0 | all | mkt:above_vwap@1445 high AND ctx:pre_small_ret high | 840 | 18 | -4.17 | -13.36 | -48.73 to +20.26 | -55.84 | +3.57 | 0.918 |
| HURTS | F00890 | add the rule's trade | C0 | ENS JUMPY | day:park_rel high | 589 | 18 | -8.48 | -13.43 | -54.95 to +18.01 | -65.06 | -0.27 | 0.885 |
| HURTS | F03459 | flagged tree picks first | C2 | all | snap:rv high AND tf15m:macd_hist_chg low | 136 | 0 | -10.57 | -14.47 | -48.84 to +15.20 | -55.58 | +9.02 | 0.836 |
| HURTS | F04050 | flagged tree picks first | C2 | ENS JUMPY | snap:rv high AND tf15m:macd_hist_chg low | 136 | 0 | -10.57 | -14.47 | -48.84 to +15.20 | -55.58 | +9.02 | 0.836 |
| HURTS | F00956 | flagged tree picks first | C0 | ENS JUMPY | mkt:broke_pdh@1115 low AND mkt:med_r_op@0945 low | 350 | 0 | -5.74 | -14.54 | -42.20 to +13.16 | -47.98 | +7.67 | 0.798 |
| HURTS | F00890 | flagged tree picks first | C0 | ENS JUMPY | day:park_rel high | 312 | 0 | -8.21 | -15.94 | -37.83 to +2.04 | -43.06 | +6.68 | 0.575 |
| HURTS | F00491 | add the rule's trade | C0 | all | tf45m:bb_width high | 2279 | 142 | -0.04 | -17.48 | -63.38 to +55.66 | -97.88 | +16.01 | 0.961 |
| HURTS | F00883 | flagged tree picks first | C0 | ENS JUMPY | tf1h:obv_slope10 low | 635 | 0 | -5.91 | -17.70 | -53.93 to +16.76 | -61.72 | +6.33 | 0.836 |
| HURTS | F03465 | flagged tree picks first | C2 | all | snap:rv high AND xs:xs_r_pdc low | 146 | 0 | -8.93 | -17.98 | -50.76 to +10.91 | -57.84 | +8.78 | 0.696 |
| HURTS | F00560 | flagged tree picks first | C0 | all | day:nifty_dn_r low AND ctx:pre_prev_ad_ratio low | 397 | 0 | -9.28 | -19.20 | -55.85 to +19.05 | -90.05 | +8.14 | 0.881 |
| HURTS | F02647 | add the rule's trade | B2 | ENS JUMPY | mkt:up_op high AND mkt:broke_pdh:chg high | 847 | 77 | -5.77 | -22.76 | -57.49 to +3.71 | -66.53 | +8.19 | 0.612 |
| HURTS | F00539 | add the rule's trade | C0 | all | xs:xs_r_oc@1530 low AND tf15m:atr_pct high | 1054 | 8 | -11.56 | -23.11 | -62.70 to +36.44 | -94.11 | +13.70 | 0.918 |
| HURTS | F00563 | add the rule's trade | C0 | all | snap:nifty_dn_r@1315 low AND ctx:pre_small_ret5 low | 1361 | 10 | -6.07 | -28.95 | -74.31 to +11.57 | -85.69 | +13.06 | 0.639 |
| NO CHANGE | F01338 | flagged tree picks first | B1 | ENS CALM | mkt:broke_pdh@1115 high AND mkt:med_r_pdc@1315 high | 0 | 246 | +0.00 | +0.00 | - to - | - | +0.00 | - |
| NO CHANGE | F02495 | flagged tree picks first | B2 | ENS CALM | mkt:up_pdc high AND mkt:above_vwap high | 0 | 0 | +0.00 | +0.00 | - to - | - | +0.00 | - |
| NO CHANGE | F03945 | flagged tree picks first | C2 | ENS CALM | snap:h_rv_rel_mad high, THEN pos:r_now low | 0 | 0 | +0.00 | +0.00 | - to - | - | +0.00 | - |

## All ADDS together, and each one left out

| book | what | left out | 2021-23 a year | 2024-26 a year | change 2024-26 | worst fall 2024-26 | the member adds (2024-26) |
|---|---|---|---|---|---|---|---|
| ENS | all 3 ADDS together |  | 106.66% | 126.75% | +19.77 | 21.84% | - |
| ENS | without one | F00081 REORDER | 109.71% | 126.75% | +19.77 | 21.84% | +0.00 |
| ENS | without one | F00087 REORDER | 105.38% | 122.92% | +15.94 | 21.84% | +3.83 |
| ENS | without one | F01044 REORDER | 106.66% | 126.75% | +19.77 | 21.84% | +0.00 |

## Named leads (exploratory - not part of the 131, the q or the combination)

winlab's own check without locked-bar fills: label, and the share of its 2024-26 rows that were locked-bar fills.

| id | in the 131 | winlab without locked bars | locked share 2024-26 | book | label | does | changed | blocked | 2021-23 | 2024-26 | 95% interval | worst-start low | worst fall change 2024-26 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| F02182 | no | SAME SIGN | 6.2% | D | MIXED | flagged tree picks first | 10 | 0 | +4.59 | -1.60 | -7.03 to +1.20 | -10.79 | -0.00 |
| F02182 | no | SAME SIGN | 6.2% | D | MIXED | add the rule's trade | 476 | 8 | -1.98 | +2.81 | -12.96 to +22.57 | -16.25 | +0.00 |
| F02259 | no | OPPOSITE | 79.0% | D | HURTS | flagged tree picks first | 6 | 0 | -5.40 | +0.00 | +0.00 to +0.00 | +0.00 | +0.00 |
| F02259 | no | OPPOSITE | 79.0% | D | MIXED | add the rule's trade | 102 | 151 | +15.80 | -11.03 | -41.79 to +7.81 | -44.55 | +1.31 |
| F02496 | no | SAME SIGN | 3.2% | ENS | NO CHANGE | flagged tree picks first | 0 | 0 | +0.00 | +0.00 | - to - | - | +0.00 |
| F02496 | no | SAME SIGN | 3.2% | ENS | MIXED | add the rule's trade | 587 | 7 | -9.23 | +2.07 | -17.08 to +26.22 | -17.99 | -0.53 |
| F02560 | no | OPPOSITE | 58.5% | ENS | MIXED | flagged tree picks first | 15 | 0 | +3.92 | +0.00 | +0.00 to +0.00 | -0.00 | +0.00 |
| F02560 | no | OPPOSITE | 58.5% | ENS | MIXED | add the rule's trade | 177 | 113 | +1.01 | -2.23 | -20.23 to +17.84 | -28.78 | -0.53 |
| F02981 | yes | CONFIRMED | 33.7% | D | LEANS | sell the tree's trade early | 61 | 15 | +0.23 | +2.40 | -11.87 to +19.81 | -12.90 | +0.00 |
| F03354 | no | SAME SIGN | 46.8% | ENS | HURTS | sell the tree's trade early | 57 | 18 | -3.18 | -0.94 | -7.22 to +5.73 | -8.20 | +0.33 |

## Gates

```
{
 "candidates": 131,
 "mask_rows_mismatch": 0,
 "leads": [
  "F02182",
  "F02259",
  "F02496",
  "F02560",
  "F02981",
  "F03354"
 ],
 "mapping": {
  "rows_checked": 24749,
  "mapped": 24749,
  "pop_mapped": 8154,
  "pop": 8154,
  "symbol_mismatch": 0,
  "day_mismatch": 0,
  "d1_open_mismatch": 0,
  "d0_d5_dates_mismatch": 0,
  "consistent": 24749
 },
 "replica": {
  "D": {
   "a_year": 117.44156861760887,
   "worst_fall": 24.110160820459974,
   "tree_run_a_year": 117.44154095889094,
   "tree_run_worst_fall": 24.110156934403207,
   "ok": true
  },
  "ENS": {
   "a_year": 107.5319523934229,
   "worst_fall": 29.46200743896759,
   "tree_run_a_year": 107.53194380655995,
   "tree_run_worst_fall": 29.46200528849361,
   "ok": true
  }
 },
 "variants": 337
}
```

**How to read it.** The conditions were found in 2020-23 and confirmed in 2024-26, so 2024-26 is not untouched. A variant that ADDS is a candidate for the forward paper test, not a proven gain.
