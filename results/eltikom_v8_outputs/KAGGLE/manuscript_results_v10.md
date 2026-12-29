# Results for the revised ELTIKOM manuscript (notebook v10)

Preset: **KAGGLE**

Run complete.

Each section names the manuscript location of the placeholders [x] it fills.

## v10 settings actually used (Sections II.B, II.C, II.E)
```
{
 "SIGMAS_HO": [
  0.15,
  0.25,
  0.4
 ],
 "HO_SEED": 2026,
 "PERM_MIN_H": 0.8,
 "PERM_STOP_NGE": 9,
 "W_MAX_WIDE": 2000.0,
 "ROLL_CUTS": [
  300,
  400
 ],
 "FPR_AT": 0.001,
 "PERM_B": 999,
 "PERM_B_NEW": 999,
 "BINS_SWEEP": [
  256,
  1024,
  4096,
  16384
 ],
 "H_SEEDS": [
  42,
  43,
  44,
  45,
  46
 ],
 "FIT_RESCORE_FRAC": 0.2,
 "MI_CAP": 200000,
 "ADV_N": 100000,
 "BOOT": 10000
}
```

## Table 5 – H range (5 seeds), p(f) with B = 999 (conditional), Δ, PRAUC(R)
Fill the column 'H range' with H_min–H_max and the second value of 'p(f), B = 100 / 999' with p999.
PRAUC(R): paysim = 0.2885, cc = 0.0127

| dataset   | kind      | feature                 |    s_uni |   delta |       H |   H_min |   H_max |     p100 |    p999 |   p999_holm |   perm_done | flag_uni   | flag_ciit_prespec   | flag_ciit_v10p   |   H_bins_256 |   H_bins_1024 |   H_bins_4096 |   H_bins_16384 |
|:----------|:----------|:------------------------|---------:|--------:|--------:|--------:|--------:|---------:|--------:|------------:|------------:|:-----------|:--------------------|:-----------------|-------------:|--------------:|--------------:|---------------:|
| paysim    | cal_pos   | newbalanceOrig          |   0.7083 |  0.0216 |  0.0303 | -0.0026 |  0.0303 | nan      | nan     |     nan     |           0 | False      | False               | False            |       0.0028 |        0.0121 |        0.0303 |         0.0424 |
| paysim    | cal_pos   | newbalanceDest          |   0.5441 |  0.4356 |  0.6122 |  0.5461 |  0.6122 |   0.0099 | nan     |     nan     |           0 | False      | False               | False            |       0.5829 |        0.5974 |        0.6122 |         0.6263 |
| paysim    | cal_pos   | sender_is_drained       |   0.7101 |  0.0237 |  0.0332 | -0.0008 |  0.0332 | nan      | nan     |     nan     |           0 | False      | False               | False            |      -0.0067 |        0.0091 |        0.0332 |         0.0392 |
| paysim    | cal_pos   | diff_sender_balance     |   0.9623 |  0.3277 |  0.4606 |  0.4102 |  0.5112 | nan      | nan     |     nan     |           0 | False      | False               | False            |       0.2985 |        0.3627 |        0.4606 |         0.4837 |
| paysim    | cal_pos   | diff_receiver_balance   |   0.6141 |  0.4781 |  0.6719 |  0.5955 |  0.6719 |   0.0099 | nan     |     nan     |           0 | False      | False               | False            |       0.6547 |        0.6537 |        0.6719 |         0.6847 |
| paysim    | cal_pos   | L_0.1                   |   1      |  0.7095 |  0.9972 |  0.9966 |  0.9996 |   0.0099 |   0.001 |       0.008 |         999 | True       | True                | True             |       0.7582 |        0.9859 |        0.9972 |         0.9999 |
| paysim    | cal_pos   | L_0.2                   |   0.9998 |  0.6958 |  0.978  |  0.955  |  0.978  |   0.0099 |   0.001 |       0.008 |         999 | True       | True                | True             |       0.7541 |        0.9573 |        0.978  |         0.9766 |
| paysim    | cal_pos   | L_0.3                   |   0.9902 |  0.4669 |  0.6563 |  0.6563 |  0.6709 |   0.0099 | nan     |     nan     |           0 | True       | False               | False            |       0.5527 |        0.6351 |        0.6563 |         0.6618 |
| paysim    | cal_pos   | L_0.5                   |   0.9215 |  0.1344 |  0.1889 |  0.1559 |  0.2565 | nan      | nan     |     nan     |           0 | False      | False               | False            |       0.1377 |        0.1647 |        0.1889 |         0.2139 |
| paysim    | cal_cand  | isFlaggedFraud          |   0.5004 | -0.004  | -0.0057 | -0.0066 |  0.0019 | nan      | nan     |     nan     |           0 | False      | False               | False            |      -0.0162 |       -0.0078 |       -0.0057 |        -0.0025 |
| paysim    | cal_cand  | oldbalanceOrg           |   0.8036 |  0.3931 |  0.5525 |  0.5053 |  0.5606 |   0.0099 | nan     |     nan     |           0 | False      | False               | False            |       0.5119 |        0.521  |        0.5525 |         0.5617 |
| paysim    | cal_cand  | oldbalanceDest          |   0.6331 |  0.0965 |  0.1356 |  0.0944 |  0.1824 | nan      | nan     |     nan     |           0 | False      | False               | False            |       0.1249 |        0.1342 |        0.1356 |         0.1443 |
| paysim    | cal_cand  | sender_is_zero          |   0.6631 |  0.0616 |  0.0866 |  0.0587 |  0.1328 | nan      | nan     |     nan     |           0 | False      | False               | False            |       0.1009 |        0.102  |        0.0866 |         0.0825 |
| paysim    | cal_cand  | receiver_is_zero        |   0.6125 |  0.0728 |  0.1023 |  0.0883 |  0.1357 | nan      | nan     |     nan     |           0 | False      | False               | False            |       0.1107 |        0.1267 |        0.1023 |         0.1266 |
| paysim    | cal_cand  | is_merchant_dest        |   0.6683 | -0.0058 | -0.0082 | -0.0082 |  0.009  | nan      | nan     |     nan     |           0 | False      | False               | False            |      -0.0228 |       -0.007  |       -0.0082 |        -0.0013 |
| paysim    | cal_cand  | amount_to_balance_ratio |   0.6398 |  0.7061 |  0.9925 |  0.9802 |  0.9944 |   0.0099 |   0.001 |       0.008 |         999 | False      | True                | True             |       0.8225 |        0.9633 |        0.9925 |         0.9938 |
| paysim    | cal_cand  | amount_exceeds_balance  |   0.8177 |  0.3713 |  0.5218 |  0.4686 |  0.544  |   0.0099 | nan     |     nan     |           0 | False      | False               | False            |       0.487  |        0.5    |        0.5218 |         0.535  |
| paysim    | cal_neg   | noise_1                 |   0.501  | -0.015  | -0.021  | -0.0328 | -0.0048 | nan      | nan     |     nan     |           0 | False      | False               | False            |      -0.022  |       -0.0362 |       -0.021  |        -0.0155 |
| paysim    | cal_neg   | noise_2                 |   0.5033 | -0.0137 | -0.0192 | -0.0324 | -0.0126 | nan      | nan     |     nan     |           0 | False      | False               | False            |      -0.0186 |       -0.0334 |       -0.0192 |        -0.0156 |
| paysim    | cal_neg   | noise_3                 |   0.507  | -0.0146 | -0.0205 | -0.0485 | -0.0065 | nan      | nan     |     nan     |           0 | False      | False               | False            |      -0.0378 |       -0.018  |       -0.0205 |        -0.0081 |
| paysim    | cal_neg   | amount_permuted         |   0.5052 | -0.0093 | -0.0131 | -0.0364 |  0.0006 | nan      | nan     |     nan     |           0 | False      | False               | False            |       0.0039 |       -0.0186 |       -0.0131 |        -0.021  |
| paysim    | cal_group | ALL_POST                | nan      |  0.607  |  0.8531 |  0.8276 |  0.8606 |   0.0099 |   0.001 |       0.008 |         999 |            | True                | True             |       0.8381 |        0.8481 |        0.8531 |         0.8582 |
| cc        | cal_pos   | L_0.1                   |   1      |  0.9847 |  0.9973 |  0.9973 |  0.9977 |   0.0099 |   0.001 |       0.004 |         999 | True       | True                | True             |       0.6871 |        0.991  |        0.9973 |         0.9999 |
| cc        | cal_pos   | L_0.2                   |   0.9997 |  0.9403 |  0.9523 |  0.9503 |  0.9523 |   0.0099 |   0.001 |       0.004 |         999 | True       | True                | True             |       0.6751 |        0.9441 |        0.9523 |         0.952  |
| cc        | cal_pos   | L_0.3                   |   0.9914 |  0.5748 |  0.5822 |  0.5714 |  0.5846 |   0.0099 | nan     |     nan     |           0 | True       | False               | False            |       0.385  |        0.5475 |        0.5822 |         0.5817 |
| cc        | cal_pos   | L_0.5                   |   0.9199 |  0.1062 |  0.1076 |  0.0963 |  0.1076 | nan      | nan     |     nan     |           0 | False      | False               | False            |       0.0783 |        0.099  |        0.1076 |         0.1106 |
| cc        | cal_neg   | noise_1                 |   0.5195 | -0      | -0      | -0.0033 | -0      | nan      | nan     |     nan     |           0 | False      | False               | False            |       0.0005 |        0.0003 |       -0      |        -0.0001 |
| cc        | cal_neg   | noise_2                 |   0.5054 |  0.0007 |  0.0007 | -0.0019 |  0.002  | nan      | nan     |     nan     |           0 | False      | False               | False            |       0.0016 |        0.0004 |        0.0007 |         0.001  |
| cc        | cal_neg   | noise_3                 |   0.5046 | -0.0018 | -0.0018 | -0.0024 | -0.0008 | nan      | nan     |     nan     |           0 | False      | False               | False            |       0.0018 |       -0.0008 |       -0.0018 |        -0.0009 |
| cc        | cal_neg   | amount_permuted         |   0.5174 | -0.0017 | -0.0018 | -0.0043 | -0.0018 | nan      | nan     |     nan     |           0 | False      | False               | False            |       0.0004 |       -0.0018 |       -0.0018 |        -0.0018 |

### Sec. III.A.1 ¶1 sentences
- largest H range width (max − min) over all calibration items: cc: 0.013; paysim: 0.101
- ranges: newbalanceDest (paysim) 0.546–0.612; diff_receiver_balance (paysim) 0.595–0.672; oldbalanceOrg (paysim) 0.505–0.561; amount_exceeds_balance (paysim) 0.469–0.544
- bin sweep, H of L_0.1: paysim: 256 bins = 0.758, 1024 bins = 0.986, 4096 bins = 0.997, 16384 bins = 1.000; cc: 256 bins = 0.687, 1024 bins = 0.991, 4096 bins = 0.997, 16384 bins = 1.000
- group of post-transaction features, p (B = 999): 0.0010

## Table 6 – detection / false-flag rates with Wilson 95% intervals (Sec. III.A.1 ¶2, Sec. III.B ¶1)
Column 'ciit' uses the pre-specified p (B = 100) for calibration items and the v10 p (B = 999) for new items; 'ciit_all_v10p' uses the v10 p for all.

| dataset   | control_set                            |   n | univariate              | ciit                    | ciit_all_v10p           | members                                                                                                                                            |
|:----------|:---------------------------------------|----:|:------------------------|:------------------------|:------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------|
| paysim    | calibration positives                  |   9 | 3/9; 0.33 [0.12, 0.65]  | 2/9; 0.22 [0.06, 0.55]  | 2/9; 0.22 [0.06, 0.55]  | newbalanceOrig, newbalanceDest, sender_is_drained, diff_sender_balance, diff_receiver_balance, L_0.1, L_0.2, L_0.3, L_0.5                          |
| paysim    | post-transaction features              |   5 | 0/5; 0.00 [0.00, 0.43]  | 0/5; 0.00 [0.00, 0.43]  | 0/5; 0.00 [0.00, 0.43]  | newbalanceOrig, newbalanceDest, sender_is_drained, diff_sender_balance, diff_receiver_balance                                                      |
| paysim    | injected leaks                         |   4 | 3/4; 0.75 [0.30, 0.95]  | 2/4; 0.50 [0.15, 0.85]  | 2/4; 0.50 [0.15, 0.85]  | L_0.1, L_0.2, L_0.3, L_0.5                                                                                                                         |
| paysim    | held-out positives                     |   6 | 3/6; 0.50 [0.19, 0.81]  | 2/6; 0.33 [0.10, 0.70]  | 2/6; 0.33 [0.10, 0.70]  | Lh_0.15, Lh_0.25, Lh_0.4, te_dest_full, step_fraud_count, dest_future_fraud                                                                        |
| paysim    | held-out injected                      |   3 | 2/3; 0.67 [0.21, 0.94]  | 2/3; 0.67 [0.21, 0.94]  | 2/3; 0.67 [0.21, 0.94]  | Lh_0.15, Lh_0.25, Lh_0.4                                                                                                                           |
| paysim    | held-out realistic                     |   3 | 1/3; 0.33 [0.06, 0.79]  | 0/3; 0.00 [0.00, 0.56]  | 0/3; 0.00 [0.00, 0.56]  | te_dest_full, step_fraud_count, dest_future_fraud                                                                                                  |
| paysim    | noise controls (easy negatives)        |   4 | 0/4; 0.00 [0.00, 0.49]  | 0/4; 0.00 [0.00, 0.49]  | 0/4; 0.00 [0.00, 0.49]  | noise_1, noise_2, noise_3, amount_permuted                                                                                                         |
| paysim    | legitimate candidates (hard negatives) |   8 | 0/8; 0.00 [0.00, 0.32]  | 1/8; 0.12 [0.02, 0.47]  | 1/8; 0.12 [0.02, 0.47]  | isFlaggedFraud, oldbalanceOrg, oldbalanceDest, sender_is_zero, receiver_is_zero, is_merchant_dest, amount_to_balance_ratio, amount_exceeds_balance |
| paysim    | positive group (post-transaction)      |   1 | –                       | 1/1; 1.00 [0.21, 1.00]  | 1/1; 1.00 [0.21, 1.00]  | ALL_POST                                                                                                                                           |
| paysim    | negative and legitimate groups         |   4 | –                       | 2/4; 0.50 [0.15, 0.85]  | 2/4; 0.50 [0.15, 0.85]  | G_noise, G_prebalance, G_mechanism, G_all_candidates                                                                                               |
| cc        | calibration positives                  |   4 | 3/4; 0.75 [0.30, 0.95]  | 2/4; 0.50 [0.15, 0.85]  | 2/4; 0.50 [0.15, 0.85]  | L_0.1, L_0.2, L_0.3, L_0.5                                                                                                                         |
| cc        | injected leaks                         |   4 | 3/4; 0.75 [0.30, 0.95]  | 2/4; 0.50 [0.15, 0.85]  | 2/4; 0.50 [0.15, 0.85]  | L_0.1, L_0.2, L_0.3, L_0.5                                                                                                                         |
| cc        | held-out positives                     |   6 | 2/6; 0.33 [0.10, 0.70]  | 2/6; 0.33 [0.10, 0.70]  | 2/6; 0.33 [0.10, 0.70]  | Lh_0.15, Lh_0.25, Lh_0.4, amount_te_full, hour_fraud_count, future_fraud_1h                                                                        |
| cc        | held-out injected                      |   3 | 2/3; 0.67 [0.21, 0.94]  | 2/3; 0.67 [0.21, 0.94]  | 2/3; 0.67 [0.21, 0.94]  | Lh_0.15, Lh_0.25, Lh_0.4                                                                                                                           |
| cc        | held-out realistic                     |   3 | 0/3; 0.00 [0.00, 0.56]  | 0/3; 0.00 [0.00, 0.56]  | 0/3; 0.00 [0.00, 0.56]  | amount_te_full, hour_fraud_count, future_fraud_1h                                                                                                  |
| cc        | noise controls (easy negatives)        |   4 | 0/4; 0.00 [0.00, 0.49]  | 0/4; 0.00 [0.00, 0.49]  | 0/4; 0.00 [0.00, 0.49]  | noise_1, noise_2, noise_3, amount_permuted                                                                                                         |
| cc        | legitimate candidates (hard negatives) |  28 | 0/28; 0.00 [0.00, 0.12] | 0/28; 0.00 [0.00, 0.12] | 0/28; 0.00 [0.00, 0.12] | V1, V2, V3, V4, V5, V6, V7, V8, V9, V10, V11, V12, V13, V14, V15, V16, V17, V18, V19, V20, V21, V22, V23, V24, V25, V26, V27, V28                  |
| cc        | negative and legitimate groups         |   2 | –                       | 0/2; 0.00 [0.00, 0.66]  | 0/2; 0.00 [0.00, 0.66]  | G_noise, G_V1_V28                                                                                                                                  |

## Ranking AUC of each score (Table 6 last rows; Sec. III.A.1 ¶2: MI, single-feature tree, drop-column, adversarial validation)
| dataset   | score      | comparison                         |   auc |
|:----------|:-----------|:-----------------------------------|------:|
| paysim    | univariate | calibration positives vs negatives | 0.843 |
| paysim    | univariate | all positives vs negatives         | 0.806 |
| paysim    | univariate | post-transaction vs candidates     | 0.575 |
| paysim    | CIIT H     | calibration positives vs negatives | 0.796 |
| paysim    | CIIT H     | all positives vs negatives         | 0.747 |
| paysim    | CIIT H     | post-transaction vs candidates     | 0.575 |
| paysim    | MI         | calibration positives vs negatives | 0.833 |
| paysim    | MI         | all positives vs negatives         | 0.817 |
| paysim    | MI         | post-transaction vs candidates     | 0.625 |
| paysim    | tree_prauc | calibration positives vs negatives | 0.833 |
| paysim    | tree_prauc | all positives vs negatives         | 0.794 |
| paysim    | tree_prauc | post-transaction vs candidates     | 0.625 |
| paysim    | dropcol    | calibration positives vs negatives | 0.713 |
| paysim    | dropcol    | all positives vs negatives         | 0.694 |
| paysim    | dropcol    | post-transaction vs candidates     | 0.7   |
| paysim    | adv_auc    | calibration positives vs negatives | 0.546 |
| paysim    | adv_auc    | all positives vs negatives         | 0.5   |
| paysim    | adv_auc    | post-transaction vs candidates     | 0.575 |
| cc        | univariate | calibration positives vs negatives | 0.969 |
| cc        | univariate | all positives vs negatives         | 0.853 |
| cc        | CIIT H     | calibration positives vs negatives | 0.875 |
| cc        | CIIT H     | all positives vs negatives         | 0.719 |
| cc        | MI         | calibration positives vs negatives | 0.898 |
| cc        | MI         | all positives vs negatives         | 0.791 |
| cc        | tree_prauc | calibration positives vs negatives | 0.891 |
| cc        | tree_prauc | all positives vs negatives         | 0.756 |
| cc        | dropcol    | calibration positives vs negatives | 1     |
| cc        | dropcol    | all positives vs negatives         | 0.844 |
| cc        | adv_auc    | calibration positives vs negatives | 0.086 |
| cc        | adv_auc    | all positives vs negatives         | 0.256 |

## Table 7 – ΔF1/ΔF2 with block-bootstrap 95% CIs (replace the ΔF2 column; '[x, x]' = dF2_lo, dF2_hi)
| dataset   | model       |     dF1 |   dF1_lo |   dF1_hi |   p_F1 |     dF2 |   dF2_lo |   dF2_hi |   p_F2 |   dPrecision |   dPrecision_lo |   dPrecision_hi |   p_Precision |   dRecall |   dRecall_lo |   dRecall_hi |   p_Recall |    dMCC |   dMCC_lo |   dMCC_hi |   p_MCC |   p_F2_holm |
|:----------|:------------|--------:|---------:|---------:|-------:|--------:|---------:|---------:|-------:|-------------:|----------------:|----------------:|--------------:|----------:|-------------:|-------------:|-----------:|--------:|----------:|----------:|--------:|------------:|
| paysim    | RF          | -0.0242 |  -0.0323 |  -0.0167 | 0.002  | -0.0118 |  -0.0172 |  -0.0069 | 0.002  |      -0.0439 |         -0.059  |         -0.0302 |        0.002  |   -0.0032 |      -0.0092 |       0.0025 |     0.375  | -0.0239 |   -0.0317 |   -0.0166 |  0.002  |      0.0078 |
| paysim    | XGBoost     | -0.0214 |  -0.0328 |  -0.0101 | 0.0098 | -0.0001 |  -0.0068 |   0.0066 | 1      |      -0.0543 |         -0.078  |         -0.0313 |        0.002  |    0.0149 |       0.0061 |       0.0243 |     0.0156 | -0.0206 |   -0.0314 |   -0.0097 |  0.0098 |      1      |
| paysim    | LR          | -0.191  |  -0.2875 |  -0.1006 | 0.0039 | -0.1322 |  -0.1915 |  -0.0748 | 0.0039 |      -0.3376 |         -0.5561 |         -0.1357 |        0.0039 |    0.7561 |       0.7078 |       0.8059 |     0.002  | -0.1317 |   -0.2318 |   -0.0385 |  0.0488 |      0.0078 |
| paysim    | KNN         | -0.3741 |  -0.4426 |  -0.3172 | 0.002  | -0.1381 |  -0.2056 |  -0.0837 | 0.002  |      -0.6919 |         -0.7971 |         -0.5863 |        0.002  |    0.2781 |       0.2097 |       0.3649 |     0.002  | -0.3102 |   -0.3773 |   -0.2541 |  0.002  |      0.0078 |
| paysim    | XGBoost-256 |  0.1026 |   0.0783 |   0.1321 | 0.002  |  0.1553 |   0.1148 |   0.1993 | 0.002  |       0.0116 |         -0.0214 |          0.0394 |        0.2754 |    0.1901 |       0.1368 |       0.2462 |     0.002  |  0.1018 |    0.0777 |    0.1306 |  0.002  |    nan      |
| cc        | RF          |  0.0841 |   0.0072 |   0.1628 | 0.1367 |  0.0454 |  -0.0184 |   0.1058 | 0.2031 |       0.1338 |          0.0392 |          0.2337 |        0.0391 |    0.0086 |      -0.0483 |       0.0641 |     1      |  0.078  |    0.0079 |    0.1497 |  0.1289 |      0.2031 |
| cc        | XGBoost     | -0.3834 |  -0.5143 |  -0.2481 | 0.002  | -0.2581 |  -0.3737 |  -0.1418 | 0.0039 |      -0.4732 |         -0.624  |         -0.3231 |        0.002  |    0.033  |       0      |       0.076  |     0.25   | -0.319  |   -0.4314 |   -0.2067 |  0.002  |      0.0156 |
| cc        | LR          | -0.4422 |  -0.5429 |  -0.3306 | 0.002  | -0.3243 |  -0.456  |  -0.2043 | 0.0039 |      -0.6221 |         -0.7748 |         -0.457  |        0.002  |    0.3839 |       0.2604 |       0.5003 |     0.0039 | -0.3702 |   -0.4725 |   -0.254  |  0.0039 |      0.0156 |
| cc        | KNN         | -0.377  |  -0.4932 |  -0.2549 | 0.002  | -0.298  |  -0.4283 |  -0.1534 | 0.0059 |      -0.448  |         -0.5538 |         -0.3374 |        0.002  |    0.0852 |       0.02   |       0.1644 |     0.0625 | -0.3158 |   -0.4077 |   -0.2227 |  0.002  |      0.0156 |
| cc        | XGBoost-256 | -0.4103 |  -0.5427 |  -0.2707 | 0.002  | -0.2988 |  -0.4183 |  -0.1777 | 0.0039 |      -0.4825 |         -0.635  |         -0.3325 |        0.002  |    0.0207 |       0      |       0.0444 |     0.25   | -0.3432 |   -0.4562 |   -0.2271 |  0.002  |    nan      |

### Pooled credit-card validation scores (Sec. III.A.2: F1 of RF without / with SMOTE)
|             |   Precision |   Recall |     F1 |     F2 |    MCC |   PR_AUC |
|:------------|------------:|---------:|-------:|-------:|-------:|---------:|
| RF_No       |      0.7515 |   0.8052 | 0.7774 | 0.7939 | 0.7775 |   0.7955 |
| RF_Yes      |      0.8647 |   0.7468 | 0.8014 | 0.7677 | 0.8032 |   0.7511 |
| XGBoost_No  |      0.7736 |   0.7987 | 0.7859 | 0.7935 | 0.7857 |   0.7945 |
| XGBoost_Yes |      0.2628 |   0.8312 | 0.3994 | 0.5802 | 0.466  |   0.7488 |
| LR_No       |      0.7672 |   0.5779 | 0.6593 | 0.6079 | 0.6654 |   0.686  |
| LR_Yes      |      0.0499 |   0.8961 | 0.0946 | 0.2041 | 0.2077 |   0.8241 |
| KNN_No      |      0.5882 |   0.6494 | 0.6173 | 0.6361 | 0.6174 |   0.5683 |
| KNN_Yes     |      0.115  |   0.7468 | 0.1993 | 0.3558 | 0.2906 |   0.1543 |

### XGBoost bin sweep (Sec. III.A.2: F1 without SMOTE at 1,024 and 16,384 bins)
| dataset   |   max_bin | smote   |     F1 |     F2 |   Precision |   Recall |   PR_AUC |
|:----------|----------:|:--------|-------:|-------:|------------:|---------:|---------:|
| paysim    |       256 | No      | 0.8529 | 0.8262 |      0.9049 |   0.8099 |   0.9123 |
| paysim    |       256 | Yes     | 0.9556 | 0.9815 |      0.9165 |   1      |   0.9991 |
| paysim    |      1024 | No      | 0.9302 | 0.9344 |      0.9233 |   0.9373 |   0.9848 |
| paysim    |      1024 | Yes     | 0.9653 | 0.9857 |      0.9337 |   1      |   0.9994 |
| paysim    |      4096 | No      | 0.9834 | 0.983  |      0.9842 |   0.9827 |   0.9975 |
| paysim    |      4096 | Yes     | 0.962  | 0.9829 |      0.9299 |   0.9976 |   0.9987 |
| paysim    |     16384 | No      | 0.9893 | 0.9856 |      0.9957 |   0.9832 |   0.9988 |
| paysim    |     16384 | Yes     | 0.9614 | 0.9826 |      0.9287 |   0.9976 |   0.9986 |
| cc        |       256 | No      | 0.7534 | 0.775  |      0.7419 |   0.7987 |   0.7809 |
| cc        |       256 | Yes     | 0.3432 | 0.4763 |      0.2595 |   0.8194 |   0.7545 |
| cc        |      1024 | No      | 0.7339 | 0.7638 |      0.7153 |   0.7956 |   0.786  |
| cc        |      1024 | Yes     | 0.3318 | 0.4678 |      0.246  |   0.8117 |   0.7503 |
| cc        |      4096 | No      | 0.7537 | 0.7684 |      0.7521 |   0.7864 |   0.7802 |
| cc        |      4096 | Yes     | 0.3702 | 0.5102 |      0.279  |   0.8194 |   0.7592 |
| cc        |     16384 | No      | 0.7516 | 0.763  |      0.7554 |   0.7787 |   0.7842 |
| cc        |     16384 | Yes     | 0.3028 | 0.4292 |      0.2265 |   0.8294 |   0.7487 |

## Table 8 – variants incl. (c') and (f), seed-level ranges and CIs (Sec. III.A.3)
p_holm4 = Holm over the four original comparisons (as in the manuscript); p_holm6 = over all six.
| variant                     |     F2 |   F2_sd |     F1 |   PR_AUC |   Precision |   Recall |   seed_min |   seed_max | seed_values                        |      dF2 |   block_lo |   block_hi |   seed_lo |   seed_hi |   seeds_e_better |   dF2_without_worst_seed_of_variant |        p | w_selected                         | thresholds                         |   p_holm4 |   p_holm6 |
|:----------------------------|-------:|--------:|-------:|---------:|------------:|---------:|-----------:|-----------:|:-----------------------------------|---------:|-----------:|-----------:|----------:|----------:|-----------------:|------------------------------------:|---------:|:-----------------------------------|:-----------------------------------|----------:|----------:|
| (a) Default                 | 0.9657 |  0.0191 | 0.9277 |   0.9907 |      0.8718 |   0.9933 |     0.9614 |     0.9691 | 0.9672;0.9614;0.9691;0.9683;0.9624 |  -0.0032 |    -0.0066 |     0.0001 |   -0.0156 |    0.0093 |                2 |                             -0.0071 |   0.084  | nan                                | nan                                |    0.084  |    0.084  |
| (b) PSO-RF                  | 0.9437 |  0.0646 | 0.8832 |   0.9949 |      0.8089 |   0.9976 |     0.8379 |     0.9724 | 0.9715;0.9724;0.9663;0.9705;0.8379 |   0.0188 |     0.0133 |     0.025  |   -0.0167 |    0.0744 |                3 |                             -0.0066 |   0.002  | nan                                | nan                                |    0.0078 |    0.0117 |
| (c) PSO-CW                  | 0.9871 |  0.0103 | 0.981  |   0.9977 |      0.9715 |   0.9914 |     0.9823 |     0.9887 | 0.9887;0.9887;0.9823;0.9875;0.9883 |  -0.0247 |    -0.0328 |    -0.0164 |   -0.0372 |   -0.0124 |                0 |                             -0.0306 |   0.002  | 65.504;53.666;99.187;99.283;33.666 | nan                                |    0.0078 |    0.0117 |
| (c') PSO-CW, w in [1, 2000] | 0.9779 |  0.016  | 0.9738 |   0.9963 |      0.9677 |   0.981  |     0.9769 |     0.9806 | 0.9806;0.9769;0.9781;0.9770;0.9771 |  -0.0155 |    -0.0258 |    -0.005  |   -0.0275 |   -0.0035 |                1 |                             -0.0186 |   0.0273 | 2000.0;2000.0;2000.0;2000.0;2000.0 | nan                                |  nan      |    0.0547 |
| (d) Random                  | 0.9595 |  0.0327 | 0.9128 |   0.9971 |      0.8489 |   0.9957 |     0.9199 |     0.981  | 0.9587;0.9810;0.9764;0.9199;0.9613 |   0.003  |     0.0014 |     0.0049 |   -0.0177 |    0.0271 |                2 |                             -0.0057 |   0.0039 | nan                                | nan                                |    0.0078 |    0.0156 |
| (e) CS-PSO-SE               | 0.9625 |  0.0263 | 0.9192 |   0.9958 |      0.8584 |   0.9951 |     0.9412 |     0.9815 | 0.9412;0.9737;0.9815;0.9576;0.9583 | nan      |   nan      |   nan      |  nan      |  nan      |              nan |                            nan      | nan      | nan                                | nan                                |  nan      |  nan      |
| (f) RF, tuned threshold     | 0.7399 |  0.3086 | 0.6478 |   0.9972 |      0.5707 |   0.9964 |     0.638  |     0.8403 | 0.8403;0.6380;0.8251;0.6542;0.7419 |   0.2226 |     0.0644 |     0.4172 |    0.1502 |    0.297  |                5 |                              0.1943 |   0.0137 | nan                                | 0.2600;0.1500;0.2400;0.1600;0.2000 |  nan      |    0.041  |

- Spearman rho, fitness (5%) vs validation F2, 20 configs: -0.731; re-scored at 20%: 0.564 (25 configs incl. (c'): -0.699 / 0.628)
- last improving iteration per seed (Figure 4 sentence): {'b': [5, 3, 5, 6, 2], 'c': [6, 8, 6, 6, 3], 'c2': [7, 9, 9, 4, 1], 'd': [3, 7, 7, 7, 0], 'e': [9, 8, 8, 4, 0]}

## Table 9 and Sec. III.A.4 – test periods (seeds, ablations, re-tuned, rolling origin, credit card)
| set             | label                                           |   seed | best   |   Precision |   Recall |     F2 | F2_ci            |    MCC |   ROC_AUC |   PR_AUC |   recall_at_fpr |   FN |    FP |           test_n |   test_fraud |
|:----------------|:------------------------------------------------|-------:|:-------|------------:|---------:|-------:|:-----------------|-------:|----------:|---------:|----------------:|-----:|------:|-----------------:|-------------:|
| seeds           | (a) Default                                     |     42 | False  |      0.9844 |   0.9948 | 0.9927 | [0.9907, 0.9945] | 0.9896 |    1      |   0.9986 |          1      |   22 |    67 |    nan           |          nan |
| seeds           | (a) Default                                     |     43 | False  |      0.9851 |   0.996  | 0.9938 | [0.9920, 0.9954] | 0.9905 |    1      |   0.9984 |          0.9986 |   17 |    64 |    nan           |          nan |
| seeds           | (a) Default                                     |     44 | True   |      0.9844 |   0.9958 | 0.9935 | [0.9916, 0.9951] | 0.99   |    1      |   0.9981 |          0.9986 |   18 |    67 |    nan           |          nan |
| seeds           | (a) Default                                     |     45 | False  |      0.9853 |   0.9962 | 0.994  | [0.9923, 0.9956] | 0.9907 |    1      |   0.9977 |          1      |   16 |    63 |    nan           |          nan |
| seeds           | (a) Default                                     |     46 | False  |      0.9849 |   0.9962 | 0.9939 | [0.9922, 0.9955] | 0.9905 |    1      |   0.9982 |          0.9998 |   16 |    65 |    nan           |          nan |
| seeds           | (b) PSO-RF                                      |     42 | False  |      0.9846 |   0.996  | 0.9937 | [0.9919, 0.9953] | 0.9903 |    1      |   0.9988 |          0.9991 |   17 |    66 |    nan           |          nan |
| seeds           | (b) PSO-RF                                      |     43 | True   |      0.9872 |   0.996  | 0.9942 | [0.9925, 0.9958] | 0.9915 |    0.9988 |   0.997  |          0.9969 |   17 |    55 |    nan           |          nan |
| seeds           | (b) PSO-RF                                      |     44 | False  |      0.9863 |   0.9958 | 0.9938 | [0.9920, 0.9955] | 0.991  |    1      |   0.9989 |          0.9995 |   18 |    59 |    nan           |          nan |
| seeds           | (b) PSO-RF                                      |     45 | False  |      0.9858 |   0.9958 | 0.9938 | [0.9919, 0.9954] | 0.9907 |    0.9985 |   0.9964 |          0.9969 |   18 |    61 |    nan           |          nan |
| seeds           | (b) PSO-RF                                      |     46 | False  |      0.8406 |   0.9967 | 0.961  | [0.9580, 0.9639] | 0.9151 |    0.9999 |   0.9959 |          0.9967 |   14 |   803 |    nan           |          nan |
| seeds           | (c) PSO-CW                                      |     42 | True   |      0.996  |   0.9941 | 0.9945 | [0.9926, 0.9963] | 0.995  |    1      |   0.9992 |          0.9986 |   25 |    17 |    nan           |          nan |
| seeds           | (c) PSO-CW                                      |     43 | False  |      0.9979 |   0.9941 | 0.9949 | [0.9929, 0.9966] | 0.996  |    1      |   0.9993 |          0.9991 |   25 |     9 |    nan           |          nan |
| seeds           | (c) PSO-CW                                      |     44 | False  |      0.9911 |   0.9953 | 0.9945 | [0.9926, 0.9961] | 0.9932 |    1      |   0.9984 |          0.9969 |   20 |    38 |    nan           |          nan |
| seeds           | (c) PSO-CW                                      |     45 | False  |      0.9953 |   0.9941 | 0.9944 | [0.9924, 0.9962] | 0.9947 |    1      |   0.9989 |          0.9979 |   25 |    20 |    nan           |          nan |
| seeds           | (c) PSO-CW                                      |     46 | False  |      0.9972 |   0.9925 | 0.9934 | [0.9912, 0.9954] | 0.9948 |    1      |   0.9989 |          0.9969 |   32 |    12 |    nan           |          nan |
| seeds           | (e) CS-PSO-SE                                   |     42 | False  |      0.9747 |   0.9965 | 0.992  | [0.9902, 0.9937] | 0.9855 |    1      |   0.9988 |          0.9976 |   15 |   110 |    nan           |          nan |
| seeds           | (e) CS-PSO-SE                                   |     43 | False  |      0.9888 |   0.9955 | 0.9942 | [0.9924, 0.9958] | 0.9921 |    0.9988 |   0.9969 |          0.9976 |   19 |    48 |    nan           |          nan |
| seeds           | (e) CS-PSO-SE                                   |     44 | True   |      0.9911 |   0.9955 | 0.9946 | [0.9928, 0.9963] | 0.9933 |    1      |   0.9992 |          0.9995 |   19 |    38 |    nan           |          nan |
| seeds           | (e) CS-PSO-SE                                   |     45 | False  |      0.9774 |   0.9962 | 0.9924 | [0.9906, 0.9940] | 0.9867 |    0.9989 |   0.9971 |          0.9969 |   16 |    98 |    nan           |          nan |
| seeds           | (e) CS-PSO-SE                                   |     46 | False  |      0.9792 |   0.9965 | 0.993  | [0.9912, 0.9945] | 0.9878 |    0.9997 |   0.9986 |          0.9979 |   15 |    90 |    nan           |          nan |
| ablation        | (c) PSO-CW without amount-balance features      |     42 | True   |      0.8742 |   0.6689 | 0.7019 | [0.6889, 0.7148] | 0.764  |    0.9893 |   0.8093 |          0.7713 | 1407 |   409 |    nan           |          nan |
| ablation        | (c) PSO-CW also without oldbalanceOrg           |     42 | True   |      0.6271 |   0.5214 | 0.5396 | [0.5255, 0.5535] | 0.5705 |    0.9694 |   0.5882 |          0.5136 | 2034 |  1318 |    nan           |          nan |
| ablation        | (c) PSO-CW without any balance column           |     42 | True   |      0.6009 |   0.3847 | 0.4145 | [0.4000, 0.4290] | 0.4794 |    0.9413 |   0.416  |          0.3969 | 2615 |  1086 |    nan           |          nan |
| ablation        | (e) CS-PSO-SE without amount-balance features   |     44 | True   |      0.8456 |   0.724  | 0.7454 | [0.7336, 0.7572] | 0.7817 |    0.99   |   0.8349 |          0.7965 | 1173 |   562 |    nan           |          nan |
| ablation        | (e) CS-PSO-SE also without oldbalanceOrg        |     44 | True   |      0.4216 |   0.4828 | 0.4692 | [0.4558, 0.4829] | 0.4492 |    0.9128 |   0.3561 |          0.3492 | 2198 |  2815 |    nan           |          nan |
| ablation        | (e) CS-PSO-SE without any balance column        |     44 | True   |      0.0853 |   0.3692 | 0.2216 | [0.2124, 0.2306] | 0.1719 |    0.8245 |   0.0655 |          0.0431 | 2681 | 16834 |    nan           |          nan |
| ablation        | (c) PSO-CW re-tuned, without any balance column |     46 | True   |      0.5742 |   0.388  | 0.4149 | [0.4004, 0.4292] | 0.4705 |    0.9513 |   0.4163 |          0.3899 | 2601 |  1223 |    nan           |          nan |
| new_variant     | (c') PSO-CW, w in [1, 2000]                     |     42 | True   |      0.9974 |   0.9939 | 0.9946 | [0.9926, 0.9964] | 0.9956 |    1      |   0.9985 |          0.9969 |   26 |    11 |    nan           |          nan |
| new_variant     | (f) RF, tuned threshold                         |     42 | True   |      0.9899 |   0.9953 | 0.9942 | [0.9923, 0.9959] | 0.9926 |    1      |   0.9997 |          1      |   20 |    43 |    nan           |          nan |
| rolling_cut_300 | (a) Default                                     |     44 | True   |      0.965  |   0.9963 | 0.9898 | [0.9880, 0.9915] | 0.9805 |    1      |   0.9966 |          0.9981 |   18 |   174 |      2.28897e+06 |         4812 |
| rolling_cut_300 | (c) PSO-CW                                      |     42 | True   |      0.9965 |   0.9921 | 0.993  | [0.9909, 0.9949] | 0.9943 |    1      |   0.9988 |          0.9985 |   38 |    17 |      2.28897e+06 |         4812 |
| rolling_cut_300 | (e) CS-PSO-SE                                   |     44 | True   |      0.983  |   0.9963 | 0.9936 | [0.9919, 0.9951] | 0.9896 |    0.9996 |   0.9978 |          0.9973 |   18 |    83 |      2.28897e+06 |         4812 |
| rolling_cut_400 | (a) Default                                     |     44 | True   |      0.9928 |   0.9933 | 0.9932 | [0.9910, 0.9953] | 0.993  |    0.9994 |   0.997  |          0.9968 |   25 |    27 | 575590           |         3736 |
| rolling_cut_400 | (c) PSO-CW                                      |     42 | True   |      0.9989 |   0.9893 | 0.9912 | [0.9885, 0.9938] | 0.9941 |    1      |   0.999  |          0.9968 |   40 |     4 | 575590           |         3736 |
| rolling_cut_400 | (e) CS-PSO-SE                                   |     44 | True   |      0.9954 |   0.9938 | 0.9942 | [0.9920, 0.9961] | 0.9946 |    0.9996 |   0.9982 |          0.9968 |   23 |    17 | 575590           |         3736 |
| cc              | RF, no resampling                               |     42 | True   |      0.9804 |   0.6667 | 0.7123 | [0.6122, 0.8055] | 0.8083 |    0.9509 |   0.7823 |          0.7733 |   25 |     1 |    nan           |          nan |
| cc              | RF + SMOTE 1:1                                  |     42 | True   |      0.8529 |   0.7733 | 0.788  | [0.7018, 0.8663] | 0.8119 |    0.9838 |   0.8212 |          0.8133 |   17 |    10 |    nan           |          nan |
| cc              | RF, balanced class weights                      |     42 | True   |      0.9804 |   0.6667 | 0.7123 | [0.6122, 0.8055] | 0.8083 |    0.9375 |   0.797  |          0.8    |   25 |     1 |    nan           |          nan |

- five-seed test F2 range: a: 0.9927–0.9940; b: 0.9610–0.9942; c: 0.9934–0.9949; e: 0.9920–0.9946
- recall at FPR 0.1% (best seeds): (a) Default: 0.9986; (b) PSO-RF: 0.9969; (c) PSO-CW: 0.9986; (e) CS-PSO-SE: 0.9995

## Run time per stage (minutes)
```
{
 "Leakage tests": 61.2,
 "SMOTE comparison": 8.5,
 "Search comparison": 607.8,
 "Final test evaluation": 0.0,
 "SHAP": 0.5,
 "v10 leakage extensions": 0.0,
 "v10 SMOTE extras": 0.0,
 "v10 search extras": 0.0,
 "v10 test-period extras": 0.0,
 "v10 conditional permutations": 373.3
}
```