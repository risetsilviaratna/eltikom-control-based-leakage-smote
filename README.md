# Control-Based Evaluation of Leakage Tests and SMOTE Tuning for Payment Fraud Detection under Temporal Validation — Code and Results

This repository holds the code, the complete experiment outputs, and the figures for the manuscript

> S. Ratna, M. Muflih, Arafat, Wagino, S. N. Ahda, N. Amalia, and A. L. Raznan, “Control-Based Evaluation of Leakage Tests and SMOTE Tuning for Payment Fraud Detection under Temporal Validation,” submitted to *Jurnal ELTIKOM: Jurnal Teknik Elektro, Teknologi Informasi dan Komputer* (revised version, Review Round 1).

The study asks two questions:

- **RQ1:** Do a univariate screen and the *conditional incremental-information test* (CIIT) detect known leaks? Their detection and false-flag rates are measured on positive controls (post-transaction features, injected leaks, realistic leaks) and negative controls (noise and legitimate but predictive features).
- **RQ2:** Does a joint PSO search over SMOTE and Random Forest settings (CS-PSO-SE) beat default settings, classifier-only PSO, class weighting, threshold tuning, and random search at an equal budget, under a temporal split?

All experiments run in **one Kaggle notebook** (`notebooks/fraud_detection_v10_eltikom_kaggle.ipynb`). It contains the stages of the first submission (v9) and the analyses added for the revision (sections v10-A to v10-F).

---

## Repository layout

```
eltikom-control-based-leakage-smote/
├── README.md
├── LICENSE                         # MIT (code); the datasets keep their own licenses
├── CITATION.cff
├── requirements.txt                # package versions of the final Kaggle session
├── .gitignore                      # keeps the raw CSV files out of the repository
├── notebooks/
│   └── fraud_detection_v10_eltikom_kaggle.ipynb
├── figures/                        # the figures of the manuscript, as exported by the notebook
│   ├── figure2_paysim_time.png
│   ├── figure3_leakage_detection.png
│   ├── figure4_convergence.png
│   ├── figure5_pr_curves.png
│   └── figure6_shap.png
└── results/
    └── eltikom_v8_outputs/KAGGLE/  # every output and checkpoint of the final run (186 files)
        ├── manuscript_results_v10.md   # every number of the revised manuscript, by table
        ├── v10_*.csv / v10_*.json      # analyses added in the revision
        ├── table*.csv, mlt_v9_*.json   # analyses of the first submission (still valid)
        ├── search_*.json, val_*.json   # per-seed search histories and block-level scores
        ├── t5_*.json, final_*.json     # SMOTE comparison and test-period evaluations
        ├── fig*.png, *_curve_values*.csv
        └── environment.json, dataset_integrity.json, split_summary.json, stage_times.json
```

Figure 1 (the research procedure) is a diagram drawn by the authors and is not produced by the notebook.

## Data

The datasets are **not redistributed** here. Download them from Kaggle:

| Dataset | Kaggle page | File | Rows / frauds | SHA-256 |
|---|---|---|---|---|
| PaySim (Synthetic Financial Datasets for Fraud Detection) | https://www.kaggle.com/datasets/ealaxi/paysim1 | `PS_20174392719_1491204439457_log.csv` | 6,362,620 / 8,213 | `16910f90577b0d981bf8ff289714510bb89bc71bff7d3f220f024e287e4eea6b` |
| European credit-card fraud (ULB Machine Learning Group) | https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud | `creditcard.csv` | 284,807 / 492 | `76274b691b16a6c49d3f159c883398e03ccd6d1ee12d9d8ee38f4b4b98551a89` |

The notebook checks the row and fraud counts and writes the checksums to `dataset_integrity.json`. Please respect the license on each dataset's Kaggle page.

**Temporal split** (from `split_summary.json`):

- PaySim: training = steps ≤ 355 (5,113,884 transactions, 3,963 frauds); test = later steps (1,248,736 transactions, 4,250 frauds).
- Credit card: the last 20% of transactions form the test period (56,962 transactions, 75 frauds).
- In each training period, the first 60% is the tuning window and the last 40% is split into ten contiguous validation blocks.
- The test periods are used only for the final evaluation.

## How to reproduce

### On Kaggle (recommended; this is how the reported results were produced)

1. Create a new Kaggle notebook and upload `notebooks/fraud_detection_v10_eltikom_kaggle.ipynb` (File → Import Notebook).
   (or download it from https://github.com/risetsilviaratna/eltikom-control-based-leakage-smote)
2. **Add Input → Datasets:** `ealaxi/paysim1` and `mlg-ulb/creditcardfraud`. The notebook finds the files automatically.
3. Settings: **Accelerator = None (CPU)**. Internet access is not needed.
4. Optional smoke test: set `PRESET = "SMOKE"` in section 0. This takes minutes and writes to a separate `SMOKE` folder.
5. Set `PRESET = "KAGGLE"` and run **Save Version → Save & Run All (Commit)**.

**Run time and sessions.** The total run time is about 29 h on 4 CPU cores (see `stage_times.json`):

| Stage | Minutes |
|---|---|
| Leakage tests (v9) | 61 |
| SMOTE comparison (v9) | 9 |
| Search comparison, 4 variants × 5 seeds (v9) | 608 |
| v10 leakage extensions | 31 |
| v10 SMOTE extras | 8 |
| v10 search extras ((c′), (f), re-tuned model, fitness re-scoring) | 180 |
| v10 test-period extras | 23 |
| v10 conditional permutations (B = 999) | ≈ 810 |

Kaggle stops a session after 12 h, so the notebook needs three sessions; it stops cleanly at 11.3 h and saves a checkpoint after every evaluation and permutation. To continue, add the output of the previous version as an input (**Add Input → Your Work**) and run again. The resume code copies `eltikom_v8_outputs/KAGGLE` back, and finished work is not repeated.

**Reusing the published results.** To rebuild the tables and figures without rerunning the 29 h:

1. Upload `results/` to Kaggle as a dataset.
2. Attach it as an input.
3. Run the notebook. Every stage loads its checkpoint and only the summaries are rebuilt, which takes a few minutes.

### Locally

```bash
git clone https://github.com/risetsilviaratna/eltikom-control-based-leakage-smote.git
cd eltikom-control-based-leakage-smote
pip install -r requirements.txt
export ELTIKOM_INPUT_ROOT=/path/to/folder/with/the/two/csv/files
export ELTIKOM_WORK_ROOT=/path/to/output/folder
jupyter nbconvert --to notebook --execute notebooks/fraud_detection_v10_eltikom_kaggle.ipynb \
    --ExecutePreprocessor.timeout=-1 --output executed.ipynb
```

When `ELTIKOM_INPUT_ROOT` is set, the dataset integrity checks only warn instead of stopping the run. To reuse the published checkpoints, copy `results/eltikom_v8_outputs` into `ELTIKOM_WORK_ROOT` before running.

## Methods in brief

**Leakage tests.**
- Univariate screen: s(x) = max(AUC, 1 − AUC); a feature is flagged if s ≥ 0.98.
- CIIT: H(f) = Δ(f) / (1 − PRAUC(R)). Δ(f) is the gain in PR-AUC of XGBoost (4,096 histogram bins) when f is added to a reference set R of features known at authorization (PaySim: type, amount, hour of day; credit card: amount, hour). PR-AUC is averaged over three expanding-window folds of a stratified 10% subsample of the training period.
- A feature is flagged if H ≥ 0.80 and p < 0.01. Both thresholds were fixed before the first run.
- p-values: the pre-specified unconditional permutations (B = 100), plus 999 permutations within strata of R (type × amount decile; amount decile × hour), with Holm adjustment.

**Controls.**
- Calibration positives: five post-transaction features and injected leaks y + N(0, σ²) with σ ∈ {0.1, 0.2, 0.3, 0.5}.
- Held-out positives: injected leaks with σ ∈ {0.15, 0.25, 0.4} and a new seed, plus three realistic leaks per dataset (target encoding on the full data, a label count per time unit, a future-window label statistic).
- Negatives: three noise features and a permuted amount; the legitimate PaySim candidates and V1–V28 serve as hard negatives.
- Groups: the post-transaction features, the noise controls, pre-transaction balances, mechanism features, all candidates, and V1–V28.

**Comparators.** Mutual information, a single-feature decision tree, drop-column importance, and adversarial validation, compared by a threshold-free ranking AUC.

**Search variants** (PaySim; F2 objective; 10 particles × 10 rounds = 100 evaluations; seeds 42–46):
- (a) default RF + SMOTE
- (b) PSO over RF settings with SMOTE fixed
- (c) PSO with a class weight w ∈ [1, 100]
- (c′) PSO with w ∈ [1, 2,000] on a log scale
- (d) random search
- (e) CS-PSO-SE (joint SMOTE switch, k, ratio and RF settings)
- (f) default RF with an F2-optimal threshold

Fitness: three time-ordered folds of a 5% subsample of the tuning window. Each tree is grown on a 25% bootstrap sample.

**Statistics.**
- Block bootstrap (resampling the ten validation blocks) and seed bootstrap; 10,000 replicates each.
- Wilcoxon signed-rank tests with Holm correction, reported descriptively because the blocks are dependent.
- Bootstrap of the test confusion matrix for test-period CIs; Wilson intervals for detection rates.
- A difference in F2 below 0.01 was declared in advance to be of no practical importance.

## Where each manuscript table and figure comes from

All files are in `results/eltikom_v8_outputs/KAGGLE/` unless stated otherwise. `manuscript_results_v10.md` gathers every number in one place.

| Manuscript item | Source file(s) |
|---|---|
| Table 1 (related work) | literature; not produced by the notebook |
| Table 2 (features and controls) | notebook section 3 (feature construction) |
| Table 3 (classifier settings) | notebook sections 5 and 7 (`XGB_PARAMS`, `baseline_models`) |
| Table 4 (search space) | notebook section 8 (`VARS`) and v10-C (`VARS["c2"]`) |
| Table 5 (leakage tests on calibration controls) | `v10_table5_leakage.csv`, `mlt_v9_paysim.json`, `mlt_v9_cc.json`, `v10_mlt_paysim.json`, `v10_mlt_cc.json` |
| Table 6 (detection and false-flag rates, ranking AUC) | `v10_table6_rates.csv`, `v10_ranking_auc.csv` |
| Table 7 (with and without SMOTE) | `table5_smote.csv`, `table5_blocks.csv`, `v10_table7_deltas.csv`, `v10_pooled_cc.json`, `v10_xgb_bin_sweep.csv` |
| Table 8 (search variants) | `table6_search.csv`, `v10_table8_search.csv`, `v10_fitness_rescore.csv`, `v10_search_summary.json`, `tableS1_beta_sensitivity.csv` (F1/F3 ranking) |
| Table 9 (test periods) | `table7_test.csv`, `v10_table9_test.csv`, `final_v9_*.json`, `final_v10_*.json` |
| Figure 2 | `fig2_paysim_time.png` → `figures/figure2_paysim_time.png` |
| Figure 3 | `fig3_leakage_detection_v10.png`, `fig3_curve_values_v10.csv` → `figures/figure3_leakage_detection.png` |
| Figure 4 | `fig4_convergence_v10.png` → `figures/figure4_convergence.png` |
| Figure 5 | `fig6_pr_test.png` → `figures/figure5_pr_curves.png` |
| Figure 6 | `fig7_shap.png`, `shap_mean_abs.csv` → `figures/figure6_shap.png` |

## Audit files

| File | Content |
|---|---|
| `dataset_integrity.json` | file names, SHA-256 checksums, and row/fraud checks |
| `split_summary.json` | cut-offs, sizes, and frauds of every period and validation block |
| `search_<dataset>_<variant>_<seed>.json` | selected configuration, fitness history per iteration, values on a search bound |
| `val_<dataset>_<variant>_<seed>.json` | block-level metrics of the refitted configuration (and the threshold of variant f) |
| `t5_<dataset>_<model>_<Yes/No>.json` | block-level metrics of the SMOTE comparison |
| `final_v9_*.json`, `final_v10_*.json` | test-period metrics, confusion counts, bootstrap CIs, PR curves |
| `v10_mlt_<dataset>.json` | every leakage item: Δ, H, s(x), bin sweep, five-seed H, comparators, permutation progress and p-values |
| `environment.json`, `stage_times.json`, `time_estimate.json` | software versions and run times |

## Environment

- Kaggle CPU notebook, 4 cores.
- Final session: Python 3.13.18, scikit-learn 1.6.1, imbalanced-learn 0.14.2, XGBoost 3.4.1, SHAP 0.54.1, pandas 2.3.3, NumPy 2.1.3.
- The first sessions, which produced the searches, ran on Python 3.13.15 with SHAP 0.52.0. The Kaggle image was updated in between. Checkpointed results were reloaded, not recomputed, and the SHAP values in `shap_mean_abs.csv` are identical in both sessions.

## Reproducibility notes

- All random steps use fixed seeds:
  - subsamples and models: 42
  - searches: 42–46
  - unconditional permutations: 1042 + b
  - conditional permutations: 5042 + b
  - held-out injected leaks: 2026 (PaySim) and 2027 (credit card)
- XGBoost and Random Forest use all CPU threads. On other hardware, results can differ in the last digits.
- The number of histogram bins in the leakage test was raised from 256 to 4,096 after a first run (v8). The v8 leakage results (`mlt_paysim.json`, `mlt_cc.json`, `table4_leakage_paysim.csv`, `tableS2_leakage_cc.csv`, `fig4_leakage_detection.png`) are kept for transparency but are **not** used in the manuscript. The bin sweep in `v10_mlt_*.json` reports the sensitivity to this choice.
- The `val_cc_a_*.json` files come from an aborted credit-card search (≈ 84 h); the manuscript reports no credit-card search.
- `fig5_convergence.png` and `manuscript_results.md` are superseded by `fig4_convergence_v10.png` and `manuscript_results_v10.md`.

## Naming notes

- **MLT → CIIT.** The first submission called the leakage test the “multivariate leakage test” (MLT). Following the reviewers, the manuscript now calls it the *conditional incremental-information test* (CIIT). File and variable names that contain `mlt`, and the v9 section headings and table numbers inside the notebook (e.g., “Table 4, Table S2”), refer to the first submission; the mapping above gives the revised numbering.
- **Variant names.** In the files, `c2` is variant (c′), `f` is the threshold-tuned RF, and `paysim_nb` is the PaySim feature set without any balance column.
- **XGBoost names.** In `t5_*` files, `XGBoost4096` is the XGBoost row of Table 7 and `XGBoost` is XGBoost-256.
- **Folder name.** The output folder is called `eltikom_v8_outputs` for historical reasons. The resume code looks for this name, so do not rename it.

## Citation

If you use this code, please cite the article (see `CITATION.cff`). The bibliographic details will be updated after publication.

## License

The code is released under the MIT License (see `LICENSE`). The datasets are not part of this repository and are subject to their own licenses on Kaggle.
