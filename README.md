# Result tables

All from the **corrected** features (official GTV-1 outlines) unless a column says otherwise. Generated 28 Nov 2026 from the "Lung1 per-fold AUCs" spreadsheet and the project results files.

| File | What's in it |
|---|---|
| `survival_volume_plus_texture_corrected.csv` | 108 rows. Every task × model: mean AUC and SD at outer 3-, 5- and 10-fold, the all-folds mean, the share of folds beating volume, and sensitivity/specificity at a 0.5 cut-off. Covers 3-year survival and every subtype grouping, for volume-only, texture-only and four volume+texture combinations. |
| `subtype_groupings_corrected.csv` | 117 rows. All 13 subtype groupings × 9 models (auto, logistic regression, lasso, SVM, random forest, XGBoost, clinical+radiomic, clinical only, volume only), with per-fold means, SDs and share of folds beating volume. |
| `cross_cohort_size_audit.csv` | The four-cohort Cox analysis: C-index for volume, all features, and volume + size-free features, plus how many features stayed prognostic after volume adjustment. |
| `heldout_83_summary.csv` | The locked held-out set, scored once. Both feature files. |
| `original_vs_corrected_headlines.csv` | What the feature correction changed, analysis by analysis. |
| `survival_per_fold_corrected.csv` | **Every individual outer fold for the survival task:** 486 rows (9 models × 54 folds), each with its AUC, volume's AUC on the same fold, and the difference. This is the file to open if someone asks whether a difference is real. |

## Reading the numbers

- **AUC 0.50 is guessing.** 0.70 is modest. Nothing in this project exceeds 0.72.
- **"Auto" is the honest column** in the subtype table: the inner loop chose the algorithm. "Best of 5" or any single named algorithm is chosen after seeing results, so it flatters radiomics.
- **"Folds beating volume"** is a paired comparison on the same patients. 50% is a tie.
- **SD grows with the fold count** (0.06 at 3-fold, 0.08 at 5, 0.12 at 10) because each test fold holds fewer patients. Treat any difference smaller than the SD as noise.
- **The held-out numbers are the ones to quote.** Cross-validated numbers were used to choose things; the 83 patients were not.

## The full per-fold data

Every individual fold (4,213 subtype folds, 4,051 volume+texture folds) is in a separate spreadsheet that isn't included here.
