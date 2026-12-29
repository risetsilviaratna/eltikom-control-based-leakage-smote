# Results for the ELTIKOM manuscript (notebook v9)

Preset: **KAGGLE**

Run complete.

## Settings actually used (copy into Section II if they differ from the manuscript)
```
{
 "SEEDS": [
  42,
  43,
  44,
  45,
  46
 ],
 "RF_MAX_SAMPLES": 0.25,
 "SIGMAS": [
  0.1,
  0.2,
  0.3,
  0.5
 ],
 "SWARM": 10,
 "ITERS": 9,
 "BUDGET": 100,
 "K_FOLDS": 3,
 "N_MAX": 300,
 "MLT_B": 100,
 "MLT_FOLDS": 3,
 "MLT_PERM_MIN_H": 0.5,
 "BETA": 2.0,
 "TEST_FRAC": 0.2,
 "TUNE_FRAC": 0.6,
 "N_BLOCKS": 10,
 "SEARCH_FRAC": {
  "paysim": 0.05,
  "cc": 1.0
 },
 "REFIT_FRAC": {
  "paysim": 0.1,
  "cc": 1.0
 },
 "T5_FRAC": {
  "paysim": 0.1,
  "cc": 1.0
 },
 "MLT_FRAC": {
  "paysim": 0.1,
  "cc": 1.0
 },
 "KNN_EVAL_FRAC": {
  "paysim": 0.1,
  "cc": 1.0
 },
 "FINAL_FRAC": {
  "paysim": 0.1,
  "cc": 1.0
 }
}
```

## Environment
```
{
 "python": "3.13.18",
 "platform": "Linux-6.18.67+-x86_64-with-glibc2.39",
 "cpu_count": 4,
 "scikit-learn": "1.6.1",
 "imbalanced-learn": "0.14.2",
 "xgboost": "3.4.1",
 "shap": "0.54.1",
 "pandas": "2.3.3",
 "numpy": "2.1.3",
 "preset": "KAGGLE"
}
```

## Data integrity
```
{
 "paysim": {
  "file": "PS_20174392719_1491204439457_log.csv",
  "sha256": "16910f90577b0d981bf8ff289714510bb89bc71bff7d3f220f024e287e4eea6b",
  "rows == 6,362,620": true,
  "fraud == 8,213": true,
  "no missing values": true
 },
 "cc": {
  "file": "creditcard.csv",
  "sha256": "76274b691b16a6c49d3f159c883398e03ccd6d1ee12d9d8ee38f4b4b98551a89",
  "rows == 284,807": true,
  "fraud == 492": true,
  "no missing values": true
 }
}
```

## Temporal split (Section II.A)
```
{
 "paysim": {
  "n": 6362620,
  "fraud": 8213,
  "cutoff": 355,
  "train_n": 5113884,
  "train_fraud": 3963,
  "train_rate_pct": 0.07749491384630547,
  "test_n": 1248736,
  "test_fraud": 4250,
  "test_rate_pct": 0.3403441560105579,
  "tune_n": 3068330,
  "tune_fraud": 2649,
  "val_n": 2045554,
  "val_fraud": 1314,
  "block_fraud": [
   200,
   48,
   234,
   88,
   182,
   68,
   188,
   68,
   156,
   82
  ]
 },
 "cc": {
  "n": 284807,
  "fraud": 492,
  "cutoff": 145247.0,
  "train_n": 227845,
  "train_fraud": 417,
  "train_rate_pct": 0.18301915776075842,
  "test_n": 56962,
  "test_fraud": 75,
  "test_rate_pct": 0.1316667251852112,
  "tune_n": 136707,
  "tune_fraud": 263,
  "val_n": 91138,
  "val_fraud": 154,
  "block_fraud": [
   19,
   67,
   9,
   3,
   4,
   10,
   10,
   9,
   10,
   13
  ]
 }
}
```

## Leakage tests – PaySim (Table 4)
PRAUC(R) = 0.2885
Univariate screen flagged 3/9 positive controls, 0/4 negative controls, 0/8 candidates.
MLT flagged 2/9 positive controls (post-transaction 0/5, injected 2/4), 0/4 negative controls; candidates flagged: ['amount_to_balance_ratio'].

| feature                 | group     |    s_uni |   delta |       H |        p | flag_uni   | flag_mlt   |
|:------------------------|:----------|---------:|--------:|--------:|---------:|:-----------|:-----------|
| newbalanceOrig          | Positive  |   0.7083 |  0.0216 |  0.0303 | nan      | False      | False      |
| newbalanceDest          | Positive  |   0.5441 |  0.4356 |  0.6122 |   0.0099 | False      | False      |
| sender_is_drained       | Positive  |   0.7101 |  0.0237 |  0.0332 | nan      | False      | False      |
| diff_sender_balance     | Positive  |   0.9623 |  0.3277 |  0.4606 | nan      | False      | False      |
| diff_receiver_balance   | Positive  |   0.6141 |  0.4781 |  0.6719 |   0.0099 | False      | False      |
| L_0.1                   | Positive  |   1      |  0.7095 |  0.9972 |   0.0099 | True       | True       |
| L_0.2                   | Positive  |   0.9998 |  0.6958 |  0.978  |   0.0099 | True       | True       |
| L_0.3                   | Positive  |   0.9902 |  0.4669 |  0.6563 |   0.0099 | True       | False      |
| L_0.5                   | Positive  |   0.9215 |  0.1344 |  0.1889 | nan      | False      | False      |
| isFlaggedFraud          | Candidate |   0.5004 | -0.004  | -0.0057 | nan      | False      | False      |
| oldbalanceOrg           | Candidate |   0.8036 |  0.3931 |  0.5525 |   0.0099 | False      | False      |
| oldbalanceDest          | Candidate |   0.6331 |  0.0965 |  0.1356 | nan      | False      | False      |
| sender_is_zero          | Candidate |   0.6631 |  0.0616 |  0.0866 | nan      | False      | False      |
| receiver_is_zero        | Candidate |   0.6125 |  0.0728 |  0.1023 | nan      | False      | False      |
| is_merchant_dest        | Candidate |   0.6683 | -0.0058 | -0.0082 | nan      | False      | False      |
| amount_to_balance_ratio | Candidate |   0.6398 |  0.7061 |  0.9925 |   0.0099 | False      | True       |
| amount_exceeds_balance  | Candidate |   0.8177 |  0.3713 |  0.5218 |   0.0099 | False      | False      |
| noise_1                 | Negative  |   0.501  | -0.015  | -0.021  | nan      | False      | False      |
| noise_2                 | Negative  |   0.5033 | -0.0137 | -0.0192 | nan      | False      | False      |
| noise_3                 | Negative  |   0.507  | -0.0146 | -0.0205 | nan      | False      | False      |
| amount_permuted         | Negative  |   0.5052 | -0.0093 | -0.0131 | nan      | False      | False      |
| ALL_POST                | Group     | nan      |  0.607  |  0.8531 |   0.0099 | False      | True       |

## Leakage tests – Credit card (Table S2)
PRAUC(R) = 0.0127
Univariate screen flagged 3/4 positive controls, 0/4 negative controls, 0/0 candidates.
MLT flagged 2/4 positive controls (post-transaction 0/0, injected 2/4), 0/4 negative controls; candidates flagged: none.

| feature         | group    |   s_uni |   delta |       H |        p | flag_uni   | flag_mlt   |
|:----------------|:---------|--------:|--------:|--------:|---------:|:-----------|:-----------|
| L_0.1           | Positive |  1      |  0.9847 |  0.9973 |   0.0099 | True       | True       |
| L_0.2           | Positive |  0.9997 |  0.9403 |  0.9523 |   0.0099 | True       | True       |
| L_0.3           | Positive |  0.9914 |  0.5748 |  0.5822 |   0.0099 | True       | False      |
| L_0.5           | Positive |  0.9199 |  0.1062 |  0.1076 | nan      | False      | False      |
| noise_1         | Negative |  0.5195 | -0      | -0      | nan      | False      | False      |
| noise_2         | Negative |  0.5054 |  0.0007 |  0.0007 | nan      | False      | False      |
| noise_3         | Negative |  0.5046 | -0.0018 | -0.0018 | nan      | False      | False      |
| amount_permuted | Negative |  0.5174 | -0.0017 | -0.0018 | nan      | False      | False      |

### Figure 4 values
| dataset   | test       |   tau |   detection |   false_flag |
|:----------|:-----------|------:|------------:|-------------:|
| paysim    | MLT        |  0.5  |       0.556 |            0 |
| paysim    | MLT        |  0.55 |       0.556 |            0 |
| paysim    | MLT        |  0.6  |       0.556 |            0 |
| paysim    | MLT        |  0.65 |       0.444 |            0 |
| paysim    | MLT        |  0.7  |       0.222 |            0 |
| paysim    | MLT        |  0.75 |       0.222 |            0 |
| paysim    | MLT        |  0.8  |       0.222 |            0 |
| paysim    | MLT        |  0.85 |       0.222 |            0 |
| paysim    | MLT        |  0.9  |       0.222 |            0 |
| paysim    | MLT        |  0.95 |       0.222 |            0 |
| paysim    | univariate |  0.6  |       0.889 |            0 |
| paysim    | univariate |  0.65 |       0.778 |            0 |
| paysim    | univariate |  0.7  |       0.778 |            0 |
| paysim    | univariate |  0.75 |       0.556 |            0 |
| paysim    | univariate |  0.8  |       0.556 |            0 |
| paysim    | univariate |  0.85 |       0.556 |            0 |
| paysim    | univariate |  0.9  |       0.556 |            0 |
| paysim    | univariate |  0.95 |       0.444 |            0 |
| paysim    | univariate |  0.98 |       0.333 |            0 |
| cc        | MLT        |  0.5  |       0.75  |            0 |
| cc        | MLT        |  0.55 |       0.75  |            0 |
| cc        | MLT        |  0.6  |       0.5   |            0 |
| cc        | MLT        |  0.65 |       0.5   |            0 |
| cc        | MLT        |  0.7  |       0.5   |            0 |
| cc        | MLT        |  0.75 |       0.5   |            0 |
| cc        | MLT        |  0.8  |       0.5   |            0 |
| cc        | MLT        |  0.85 |       0.5   |            0 |
| cc        | MLT        |  0.9  |       0.5   |            0 |
| cc        | MLT        |  0.95 |       0.5   |            0 |
| cc        | univariate |  0.6  |       1     |            0 |
| cc        | univariate |  0.65 |       1     |            0 |
| cc        | univariate |  0.7  |       1     |            0 |
| cc        | univariate |  0.75 |       1     |            0 |
| cc        | univariate |  0.8  |       1     |            0 |
| cc        | univariate |  0.85 |       1     |            0 |
| cc        | univariate |  0.9  |       1     |            0 |
| cc        | univariate |  0.95 |       0.75  |            0 |
| cc        | univariate |  0.98 |       0.75  |            0 |

## Table 5 – with vs without SMOTE
| dataset   | model       | smote   | F1            | F2            | PR_AUC        |   Precision |   Recall |    MCC |   F2_mean |      dF1 |     W |        p |   p_holm |
|:----------|:------------|:--------|:--------------|:--------------|:--------------|------------:|---------:|-------:|----------:|---------:|------:|---------:|---------:|
| paysim    | RF          | No      | 0.992 ± 0.006 | 0.990 ± 0.010 | 0.998 ± 0.003 |      0.9937 |   0.9897 | 0.9917 |    0.9905 | nan      | nan   | nan      | nan      |
| paysim    | RF          | Yes     | 0.967 ± 0.016 | 0.979 ± 0.014 | 0.995 ± 0.004 |      0.9498 |   0.9865 | 0.9678 |    0.9787 |  -0.0242 |   0   |   0.002  |   0.0078 |
| paysim    | XGBoost     | No      | 0.983 ± 0.013 | 0.983 ± 0.014 | 0.998 ± 0.003 |      0.9842 |   0.9827 | 0.9834 |    0.983  | nan      | nan   | nan      | nan      |
| paysim    | XGBoost     | Yes     | 0.962 ± 0.027 | 0.983 ± 0.014 | 0.999 ± 0.003 |      0.9299 |   0.9976 | 0.9629 |    0.9829 |  -0.0214 |   3   |   0.0098 |   0.0098 |
| paysim    | LR          | No      | 0.223 ± 0.172 | 0.207 ± 0.129 | 0.243 ± 0.211 |      0.3539 |   0.2382 | 0.2514 |    0.2075 | nan      | nan   | nan      | nan      |
| paysim    | LR          | Yes     | 0.032 ± 0.018 | 0.075 ± 0.041 | 0.199 ± 0.194 |      0.0163 |   0.9943 | 0.1197 |    0.0752 |  -0.191  |   1   |   0.0039 |   0.0078 |
| paysim    | KNN         | No      | 0.611 ± 0.144 | 0.538 ± 0.142 | 0.580 ± 0.164 |      0.8342 |   0.5003 | 0.6376 |    0.5382 | nan      | nan   | nan      | nan      |
| paysim    | KNN         | Yes     | 0.237 ± 0.086 | 0.400 ± 0.116 | 0.225 ± 0.105 |      0.1423 |   0.7784 | 0.3274 |    0.4    |  -0.3741 |   0   |   0.002  |   0.0078 |
| paysim    | XGBoost-256 | No      | 0.853 ± 0.070 | 0.826 ± 0.084 | 0.912 ± 0.069 |      0.9049 |   0.8099 | 0.8551 |    0.8262 | nan      | nan   | nan      | nan      |
| paysim    | XGBoost-256 | Yes     | 0.956 ± 0.032 | 0.982 ± 0.013 | 0.999 ± 0.001 |      0.9165 |   1      | 0.9569 |    0.9815 |   0.1026 |   0   |   0.002  | nan      |
| cc        | RF          | No      | 0.729 ± 0.149 | 0.748 ± 0.105 | 0.776 ± 0.091 |      0.7286 |   0.7744 | 0.7397 |    0.7478 | nan      | nan   | nan      | nan      |
| cc        | RF          | Yes     | 0.813 ± 0.055 | 0.793 ± 0.075 | 0.765 ± 0.093 |      0.8623 |   0.7829 | 0.8177 |    0.7932 |   0.0841 |   9.5 |   0.1367 |   0.1367 |
| cc        | XGBoost     | No      | 0.754 ± 0.102 | 0.768 ± 0.092 | 0.780 ± 0.146 |      0.7521 |   0.7864 | 0.761  |    0.7684 | nan      | nan   | nan      | nan      |
| cc        | XGBoost     | Yes     | 0.370 ± 0.239 | 0.510 ± 0.191 | 0.759 ± 0.083 |      0.279  |   0.8194 | 0.442  |    0.5102 |  -0.3834 |   0   |   0.002  |   0.0078 |
| cc        | LR          | No      | 0.535 ± 0.217 | 0.503 ± 0.228 | 0.523 ± 0.211 |      0.6755 |   0.4943 | 0.5581 |    0.5031 | nan      | nan   | nan      | nan      |
| cc        | LR          | Yes     | 0.093 ± 0.112 | 0.179 ± 0.162 | 0.789 ± 0.104 |      0.0533 |   0.8783 | 0.188  |    0.1787 |  -0.4422 |   0   |   0.002  |   0.0078 |
| cc        | KNN         | No      | 0.567 ± 0.144 | 0.597 ± 0.166 | 0.570 ± 0.174 |      0.5762 |   0.6298 | 0.5836 |    0.5969 | nan      | nan   | nan      | nan      |
| cc        | KNN         | Yes     | 0.190 ± 0.177 | 0.299 ± 0.186 | 0.143 ± 0.129 |      0.1282 |   0.715  | 0.2679 |    0.2989 |  -0.377  |   0   |   0.002  |   0.0078 |
| cc        | XGBoost-256 | No      | 0.753 ± 0.098 | 0.775 ± 0.070 | 0.781 ± 0.083 |      0.7419 |   0.7987 | 0.7614 |    0.775  | nan      | nan   | nan      | nan      |
| cc        | XGBoost-256 | Yes     | 0.343 ± 0.252 | 0.476 ± 0.211 | 0.754 ± 0.094 |      0.2595 |   0.8194 | 0.4182 |    0.4763 |  -0.4103 |   0   |   0.002  | nan      |

## Table 6 – equal-budget search comparison (F2; diff = (e) minus variant)
| dataset   | metric   | variant       |   mean |     sd |   diff_e_minus |    ci_lo |    ci_hi |   W |        p |   p_holm |     F1 |   PR_AUC |    MCC |   Precision |   Recall |
|:----------|:---------|:--------------|-------:|-------:|---------------:|---------:|---------:|----:|---------:|---------:|-------:|---------:|-------:|------------:|---------:|
| paysim    | F2       | (a) Default   | 0.9657 | 0.0191 |        -0.0032 |  -0.0066 |   0.0001 |  10 |   0.084  |   0.084  | 0.9277 |   0.9907 | 0.93   |      0.8718 |   0.9933 |
| paysim    | F2       | (b) PSO-RF    | 0.9437 | 0.0646 |         0.0188 |   0.0133 |   0.025  |   0 |   0.002  |   0.0078 | 0.8832 |   0.9949 | 0.8928 |      0.8089 |   0.9976 |
| paysim    | F2       | (c) PSO-CW    | 0.9871 | 0.0103 |        -0.0247 |  -0.0328 |  -0.0164 |   0 |   0.002  |   0.0078 | 0.981  |   0.9977 | 0.9812 |      0.9715 |   0.9914 |
| paysim    | F2       | (d) Random    | 0.9595 | 0.0327 |         0.003  |   0.0014 |   0.0049 |   1 |   0.0039 |   0.0078 | 0.9128 |   0.9971 | 0.9174 |      0.8489 |   0.9957 |
| paysim    | F2       | (e) CS-PSO-SE | 0.9625 | 0.0263 |       nan      | nan      | nan      | nan | nan      | nan      | 0.9192 |   0.9958 | 0.9229 |      0.8584 |   0.9951 |

## Table S1 – sensitivity (F1, F3)
| dataset   | metric   | variant       |   mean |     sd |   diff_e_minus |    ci_lo |    ci_hi |   W |        p |   p_holm |
|:----------|:---------|:--------------|-------:|-------:|---------------:|---------:|---------:|----:|---------:|---------:|
| paysim    | F1       | (a) Default   | 0.9277 | 0.0348 |        -0.0085 |  -0.0145 |  -0.003  |   5 |   0.0195 |   0.0195 |
| paysim    | F1       | (b) PSO-RF    | 0.8832 | 0.1161 |         0.0359 |   0.0281 |   0.0442 |   0 |   0.002  |   0.0078 |
| paysim    | F1       | (c) PSO-CW    | 0.981  | 0.0174 |        -0.0618 |  -0.0785 |  -0.0446 |   0 |   0.002  |   0.0078 |
| paysim    | F1       | (d) Random    | 0.9128 | 0.0667 |         0.0064 |   0.0033 |   0.0098 |   1 |   0.0039 |   0.0078 |
| paysim    | F1       | (e) CS-PSO-SE | 0.9192 | 0.0544 |       nan      | nan      | nan      | nan | nan      | nan      |
| paysim    | F3       | (a) Default   | 0.9792 | 0.0142 |        -0.0009 |  -0.0034 |   0.0022 |  13 |   0.1602 |   0.1602 |
| paysim    | F3       | (b) PSO-RF    | 0.9687 | 0.0375 |         0.0097 |   0.0062 |   0.014  |   0 |   0.002  |   0.0078 |
| paysim    | F3       | (c) PSO-CW    | 0.9892 | 0.01   |        -0.0109 |  -0.0162 |  -0.0058 |   1 |   0.0039 |   0.0117 |
| paysim    | F3       | (d) Random    | 0.977  | 0.0187 |         0.0014 |   0.0005 |   0.0026 |   5 |   0.0195 |   0.0391 |
| paysim    | F3       | (e) CS-PSO-SE | 0.9784 | 0.016  |       nan      | nan      | nan      | nan | nan      | nan      |

## Selected configurations per seed (bound hits, SMOTE switch)
| dataset   | variant       |   seed |   search_F2 |   val_F2 | on_bound   |   smote_on |   cfg_s |   cfg_k |   cfg_r |   cfg_n |   cfg_d |   cfg_m |   cfg_l |   cfg_w |
|:----------|:--------------|-------:|------------:|---------:|:-----------|-----------:|--------:|--------:|--------:|--------:|--------:|--------:|--------:|--------:|
| paysim    | (b) PSO-RF    |     42 |      0.9843 |   0.9715 | l          |          1 |       1 |       5 |   1     |     178 |      15 |   0.341 |       1 | nan     |
| paysim    | (b) PSO-RF    |     43 |      0.9457 |   0.9724 | l          |          1 |       1 |       5 |   1     |     208 |      14 |   0.515 |       1 | nan     |
| paysim    | (b) PSO-RF    |     44 |      0.9653 |   0.9663 | l          |          1 |       1 |       5 |   1     |     278 |      34 |   0.326 |       1 | nan     |
| paysim    | (b) PSO-RF    |     45 |      0.9656 |   0.9705 | l          |          1 |       1 |       5 |   1     |     194 |      16 |   0.555 |       1 | nan     |
| paysim    | (b) PSO-RF    |     46 |      0.9867 |   0.8379 | nan        |          1 |       1 |       5 |   1     |     257 |       6 |   0.333 |      11 | nan     |
| paysim    | (c) PSO-CW    |     42 |      0.8788 |   0.9887 | d          |          0 |       0 |       5 |   1     |     243 |      40 |   0.348 |       7 |  65.504 |
| paysim    | (c) PSO-CW    |     43 |      0.7932 |   0.9887 | nan        |          0 |       0 |       5 |   1     |      85 |      28 |   0.346 |       5 |  53.666 |
| paysim    | (c) PSO-CW    |     44 |      0.8479 |   0.9823 | w          |          0 |       0 |       5 |   1     |      91 |      38 |   0.37  |      15 |  99.187 |
| paysim    | (c) PSO-CW    |     45 |      0.8194 |   0.9875 | w          |          0 |       0 |       5 |   1     |     286 |      35 |   0.507 |       8 |  99.283 |
| paysim    | (c) PSO-CW    |     46 |      0.9171 |   0.9883 | nan        |          0 |       0 |       5 |   1     |      73 |       6 |   0.626 |       6 |  33.666 |
| paysim    | (d) Random    |     42 |      0.9848 |   0.9587 | nan        |          1 |       1 |      18 |   0.208 |     251 |      30 |   0.765 |       3 | nan     |
| paysim    | (d) Random    |     43 |      0.9568 |   0.981  | nan        |          1 |       1 |      13 |   0.032 |     275 |      30 |   0.269 |       5 | nan     |
| paysim    | (d) Random    |     44 |      0.9623 |   0.9764 | nan        |          1 |       1 |       2 |   0.254 |     163 |      32 |   0.353 |       4 | nan     |
| paysim    | (d) Random    |     45 |      0.9475 |   0.9199 | nan        |          1 |       1 |      17 |   0.655 |     142 |      11 |   0.588 |      15 | nan     |
| paysim    | (d) Random    |     46 |      0.9974 |   0.9613 | nan        |          1 |       1 |      23 |   0.076 |      76 |      18 |   0.393 |       6 | nan     |
| paysim    | (e) CS-PSO-SE |     42 |      0.9859 |   0.9412 | nan        |          1 |       1 |      16 |   0.237 |      80 |      24 |   0.518 |       8 | nan     |
| paysim    | (e) CS-PSO-SE |     43 |      0.9499 |   0.9737 | n          |          1 |       1 |       4 |   0.321 |      50 |      22 |   0.85  |       2 | nan     |
| paysim    | (e) CS-PSO-SE |     44 |      0.9791 |   0.9815 | k,l        |          1 |       1 |       1 |   0.522 |     294 |      31 |   0.359 |       1 | nan     |
| paysim    | (e) CS-PSO-SE |     45 |      0.9642 |   0.9576 | nan        |          1 |       1 |       7 |   0.488 |     146 |      38 |   0.597 |       8 | nan     |
| paysim    | (e) CS-PSO-SE |     46 |      0.9974 |   0.9583 | nan        |          1 |       1 |      24 |   0.145 |      91 |      17 |   0.267 |       3 | nan     |

## Table 7 – temporal test periods
| dataset   | model                                         |   seed | cfg                                                                               |   Precision |   Recall |     F1 |     F2 |    MCC |   ROC_AUC |   PR_AUC |   TP |   FN |   FP |      TN |   no_skill |   fit_time |   infer_per_1000 |
|:----------|:----------------------------------------------|-------:|:----------------------------------------------------------------------------------|------------:|---------:|-------:|-------:|-------:|----------:|---------:|-----:|-----:|-----:|--------:|-----------:|-----------:|-----------------:|
| paysim    | (a) Default                                   |     44 | {"s": 1, "k": 5, "r": 1.0, "n": 100, "d": null, "m": "sqrt", "l": 1, "w": null}   |      0.9844 |   0.9958 | 0.9901 | 0.9935 | 0.99   |    1      |   0.9981 | 4232 |   18 |   67 | 1244419 |     0.0034 |    19.9857 |           0.0019 |
| paysim    | (b) PSO-RF                                    |     43 | {"s": 1, "k": 5, "r": 1.0, "n": 208, "d": 14, "m": 0.515, "l": 1, "w": null}      |      0.9872 |   0.996  | 0.9916 | 0.9942 | 0.9915 |    0.9988 |   0.997  | 4233 |   17 |   55 | 1244431 |     0.0034 |    67.9844 |           0.0027 |
| paysim    | (c) PSO-CW                                    |     42 | {"s": 0, "k": 5, "r": 1.0, "n": 243, "d": 40, "m": 0.348, "l": 7, "w": 65.504}    |      0.996  |   0.9941 | 0.9951 | 0.9945 | 0.995  |    1      |   0.9992 | 4225 |   25 |   17 | 1244469 |     0.0034 |    25.7597 |           0.0032 |
| paysim    | (c) PSO-CW without amount–balance features    |     42 | {"s": 0, "k": 5, "r": 1.0, "n": 243, "d": 40, "m": 0.348, "l": 7, "w": 65.504}    |      0.8742 |   0.6689 | 0.7579 | 0.7019 | 0.764  |    0.9893 |   0.8093 | 2843 | 1407 |  409 | 1244077 |     0.0034 |    26.7889 |           0.0036 |
| paysim    | (e) CS-PSO-SE                                 |     44 | {"s": 1, "k": 1, "r": 0.522, "n": 294, "d": 31, "m": 0.359, "l": 1, "w": null}    |      0.9911 |   0.9955 | 0.9933 | 0.9946 | 0.9933 |    1      |   0.9992 | 4231 |   19 |   38 | 1244448 |     0.0034 |    46.3043 |           0.0035 |
| paysim    | (e) CS-PSO-SE without amount–balance features |     44 | {"s": 1, "k": 1, "r": 0.522, "n": 294, "d": 31, "m": 0.359, "l": 1, "w": null}    |      0.8456 |   0.724  | 0.7801 | 0.7454 | 0.7817 |    0.99   |   0.8349 | 3077 | 1173 |  562 | 1243924 |     0.0034 |    54.9418 |           0.0046 |
| cc        | RF, no resampling                             |     42 | {"s": 0, "k": 5, "r": 1.0, "n": 100, "d": null, "m": "sqrt", "l": 1, "w": null}   |      0.9804 |   0.6667 | 0.7937 | 0.7123 | 0.8083 |    0.9509 |   0.7823 |   50 |   25 |    1 |   56886 |     0.0013 |    30.1168 |           0.0043 |
| cc        | RF + SMOTE 1:1                                |     42 | {"s": 1, "k": 5, "r": 1.0, "n": 100, "d": null, "m": "sqrt", "l": 1, "w": null}   |      0.8529 |   0.7733 | 0.8112 | 0.788  | 0.8119 |    0.9838 |   0.8212 |   58 |   17 |   10 |   56877 |     0.0013 |    63.3703 |           0.0055 |
| cc        | RF, balanced class weights                    |     42 | {"s": 0, "k": 5, "r": 1.0, "n": 100, "d": null, "m": "sqrt", "l": 1, "w": 545.39} |      0.9804 |   0.6667 | 0.7937 | 0.7123 | 0.8083 |    0.9375 |   0.797  |   50 |   25 |    1 |   56886 |     0.0013 |    15.6454 |           0.003  |

## SHAP mean |value| (Figure 7) – model: (c) PSO-CW
|                         |      0 |
|:------------------------|-------:|
| amount_to_balance_ratio | 0.1045 |
| amount_exceeds_balance  | 0.0643 |
| amount                  | 0.0263 |
| type_TRANSFER           | 0.0215 |
| hour_of_day             | 0.0149 |
| type_CASH_OUT           | 0.0146 |
| oldbalanceDest          | 0.0081 |
| oldbalanceOrg           | 0.0072 |
| is_merchant_dest        | 0.0071 |
| receiver_is_zero        | 0.0067 |
| type_PAYMENT            | 0.0065 |
| type_CASH_IN            | 0.0042 |
| sender_is_zero          | 0.0026 |
| type_DEBIT              | 0      |
| isFlaggedFraud          | 0      |

## Run time per stage (minutes)
```
{
 "Leakage tests": 61.2,
 "SMOTE comparison": 8.5,
 "Search comparison": 607.8,
 "Final test evaluation": 0.0,
 "SHAP": 0.5
}
```