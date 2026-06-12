# Track 2 — RDKit Descriptor Model: Selection Justification & Fine-Tuning Plan

This document records the decision to carry the **Track 2 RDKit Descriptor + XGBoost** pipeline forward as the primary G-score prediction model for publication, the reasoning behind that decision, and a step-by-step plan for fine-tuning the model before final reporting.

---

## 1. Decision

**Selected model:** Track 2, RDKit Descriptor pipeline (`scripts/optimize_rdkit_model.py`, model artifact `models/rdkit_xgboost_model.pkl`).

**Current performance (optimized, pre-fine-tuning):**

| Set | RMSE | MAE | R² |
|---|---|---|---|
| Train | 0.5304 | 0.4065 | 0.8217 |
| Test (20% holdout) | 0.9475 | 0.7329 | 0.5016 |
| 5-fold OOF (full dataset) | 0.9331 | 0.7244 | 0.4636 |

Train–CV R² gap = 0.3581 (flagged as **overfitting** in `RDKit_Interpretability_Report.md`) — this is the main thing fine-tuning needs to address (see Section 3).

---

## 2. Why RDKit Descriptors (over Morgan Fingerprints and ChemBERTa)

### 2.1 Performance is competitive, not just "good enough"

| Pipeline | CV RMSE (mean±std) | CV R² | Test RMSE | Test R² | Train–CV Gap |
|---|---|---|---|---|---|
| Morgan Fingerprints | 0.8645 ± 0.0941 | 0.5318 | 0.7432 | 0.6933 | 0.4117 |
| **RDKit Descriptors** | 0.9278 ± 0.1036 | 0.4652 | 0.9475 | 0.5016 | **0.3635** |
| ChemBERTa Embeddings | 1.1710 ± 0.0709 | 0.1453 | 1.0996 | 0.3288 | 0.8524 |

The paired t-test on per-fold CV RMSE found Morgan vs. RDKit is **not statistically significant** (p = 0.0835, n=5 folds). In other words, with only 154 samples, we cannot confidently claim Morgan is actually better than RDKit — the apparent gap is within the noise. Given that, the tie-breaker should be the secondary criteria below, where RDKit wins clearly.

### 2.2 Smallest overfitting gap → most trustworthy generalization estimate

RDKit has the smallest train–CV R² gap (0.3635 vs. 0.4117 for Morgan and 0.8524 for ChemBERTa). For a 154-molecule dataset, a model that generalizes more predictably is more defensible in a publication than one with a marginally better point estimate but a wider train/test divergence.

### 2.3 Interpretability is the deciding factor for this publication

This is the core reason for the choice, and it directly answers "which figures are most useful for explanation":

- **7 named, physically meaningful descriptors** (MolWt, LogP, TPSA, NumHDonors, NumHAcceptors, NumRotatableBonds, RingCount) vs. 2048 anonymous fingerprint bits (Morgan) or 768 opaque transformer dimensions (ChemBERTa).
- **Feature importance and SHAP plots map directly onto chemistry concepts** a reviewer or reader can evaluate without decoding tooling:
  - `results/RDKit/feature_importance.png` — gain-based ranking
  - `results/RDKit/shap_summary.png` — per-sample SHAP beeswarm
  - `results/RDKit/shap_importance_bar.png` — mean |SHAP| ranking
- **TPSA, LogP, and RingCount emerge as the top drivers of G-score**, which is mechanistically interpretable: TPSA (polar surface area, linked to H-bonding capacity) had the strongest linear correlation with G-score in the EDA (r = 0.5210), and these same three properties (TPSA, LogP, HBD/HBA) are directly relevant to the hydrogen-bonding and polarity behavior that governs green-solvent selection and downstream DES (Deep Eutectic Solvent) melting-point prediction.
- Morgan's feature importance/SHAP plots would show "bit 1042 contributes X" — technically correct but not a narrative a reader can connect to molecular structure without an additional decoding step.

### 2.4 Computational efficiency and reproducibility

- 7 features vs. 2048 (Morgan) or 768 (ChemBERTa) → near-zero memory footprint (0.0082 MB vs. 2.41 MB / 0.90 MB), fastest training, and no dependency on a pretrained transformer (ChemBERTa requires downloading and running `seyonec/ChemBERTa-zinc-base-v1`).
- All descriptors are deterministic functions of the SMILES string computable with RDKit alone — easy for reviewers/readers to reproduce without GPU access or model downloads.

### 2.5 Summary

| Criterion | Winner |
|---|---|
| Raw CV/Test performance | Morgan (not statistically significant vs. RDKit) |
| Generalization stability (train–CV gap) | **RDKit** |
| Interpretability / publication figures | **RDKit** |
| Computational cost & reproducibility | **RDKit** |
| Mechanistic relevance to green-solvent/DES story | **RDKit** |

RDKit Descriptors is the model that best serves a publication whose value depends on *explaining why* a solvent has a given G-score, not just predicting the number.

---

## 3. Fine-Tuning Plan

The goal of fine-tuning is **not** to chase a marginally lower RMSE — it's to (a) shrink the overfitting gap, (b) get an honest, defensible generalization estimate given n=154, and (c) sharpen the interpretability story for the final figures. Each step below includes *what* to do, *why*, and *how to know if it worked*.

### Step 1 — Fix the evaluation protocol before touching hyperparameters

**What:** Switch from a single random 80/20 `train_test_split` + plain `KFold` to a **grouped, stratified split**, mirroring what Track 1 already did with `StratifiedGroupKFold`.

**Why:** The EDA found **2 duplicate-SMILES pairs** (Ethanol/IMS denatured ethanol; 2-Methylpentane/Petroleum spirit) in the 154-molecule dataset. If one duplicate ends up in the training fold and its twin in the test fold, the model is partially "tested" on a molecule it already memorized — this inflates test R² and is a common cause of the overfitting gap. Grouping by SMILES (or by canonical structure) ensures duplicates always land in the same fold. Stratifying by solvent class (Alcohols, Aromatics, etc.) keeps each fold chemically representative given there are 11 classes in 154 samples.

**How:**
```python
from sklearn.model_selection import StratifiedGroupKFold

groups = df["solvent_SMILES"]          # or a canonical SMILES column
strata = df["classification"]          # the 11-class label

sgkf = StratifiedGroupKFold(n_splits=5, shuffle=True, random_state=42)
splits = list(sgkf.split(X, strata, groups))
```
Use one fold as the held-out test set (as Track 1 did) and the remaining 4 for CV during tuning.

**Success check:** Re-run the *current* best hyperparameters under the new split. If the train–CV gap shrinks meaningfully even before re-tuning, this confirms leakage was inflating the gap.

---

### Step 2 — Expand the descriptor set slightly, but keep it interpretable

**What:** Add a small number of additional **named** RDKit descriptors that are mechanistically relevant to solvent greenness and are still human-interpretable, e.g.:

- `NumAromaticRings`
- `FractionCSP3` (sp3 carbon fraction — relates to "flatness"/aromaticity)
- `MolMR` (molar refractivity)
- `HeavyAtomCount`
- `NumAliphaticRings`
- `BertzCT` (molecular complexity)

**Why:** 7 descriptors is a very small feature space for an XGBoost model with 500 trees — there's a risk the model is "memorizing" combinations of 7 numbers rather than learning generalizable relationships. Adding 5–8 more *named* descriptors keeps the interpretability advantage (every feature is still chemically nameable and SHAP-explainable) while giving the model more legitimate signal to split on, which can reduce reliance on noise-fitting splits that cause overfitting.

**How:** Use `rdkit.Chem.Descriptors` and `rdkit.Chem.rdMolDescriptors` to compute the additional columns, append to `descriptors/RDKit_Features.csv`, and re-run feature importance/SHAP — if the new descriptors rank near the bottom and don't improve OOF R², drop them (keep the feature set small and justifiable).

**Success check:** OOF R² improves or stays flat *and* the train–CV gap does not widen. If the gap widens, the extra features are adding overfitting capacity without signal — revert.

---

### Step 3 — Regularize the XGBoost model directly

**What:** Add explicit regularization terms to the hyperparameter search that were **not** in the original grid:

- `reg_alpha` (L1): `[0, 0.01, 0.1, 0.5, 1.0, 2.0]`
- `reg_lambda` (L2): `[0.5, 1.0, 1.5, 2.0, 3.0, 5.0]`
- `gamma` (minimum loss reduction to split): `[0, 0.05, 0.1, 0.5, 1.0]`
- Cap `max_depth` to `[2, 3, 4]` (current best is already 3 — don't allow it to creep up)
- Keep `min_child_weight` options but bias toward higher values `[1, 2, 3, 5, 7, 10, 15]`

**Why:** The current best params (`n_estimators=500, max_depth=3, learning_rate=0.01, subsample=0.7, colsample_bytree=0.8, min_child_weight=1`) have **no L1/L2 penalty and no minimum split-loss threshold** — with `min_child_weight=1`, individual leaves can specialize to single training points. With only ~123 training samples (80% of 154), this is the most likely direct cause of the 0.36 train–CV gap.

**How:** Extend the existing `param_distributions` dict in `optimize_rdkit_model.py`:
```python
param_distributions = {
    "n_estimators": [50, 100, 200, 300, 500],
    "max_depth": [2, 3, 4],
    "learning_rate": [0.01, 0.02, 0.05, 0.1],
    "subsample": [0.5, 0.6, 0.7, 0.8, 0.9, 1.0],
    "colsample_bytree": [0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 1.0],
    "min_child_weight": [1, 2, 3, 5, 7, 10, 15],
    "reg_alpha": [0, 0.01, 0.1, 0.5, 1.0, 2.0],
    "reg_lambda": [0.5, 1.0, 1.5, 2.0, 3.0, 5.0],
    "gamma": [0, 0.05, 0.1, 0.5, 1.0],
}
```
Increase `n_iter` from 100 to ~200–300 to cover the larger search space (still cheap given 7–15 features and 154 rows).

**Success check:** Train R² should drop from 0.82 toward ~0.65–0.75, while OOF R² should hold steady or improve slightly. A shrinking gap with stable/improving OOF performance is the target signature of successful regularization.

---

### Step 4 — Use nested cross-validation for the final reported metric

**What:** Instead of "tune on train split, report on one held-out test split," run a **nested CV**: an outer 5-fold (grouped/stratified, from Step 1) loop where each outer fold's test score is computed from a model whose hyperparameters were tuned *only* on that fold's training data (inner CV).

**Why:** A single 80/20 split with n=154 means the "test set" is only ~31 molecules — the test R²/RMSE you report has high variance and could look good or bad somewhat by chance. Nested CV gives 5 independent test estimates, from which you can report a **mean ± 95% CI**, exactly as Track 2 already did for the descriptor comparison (`Final_Descriptor_Comparison_Report.md`, Section 2 — t-distribution CI with df=4). This is far more defensible in a paper than a single point estimate.

**How:** This is more code than the previous steps — recommend implementing it as a new script `scripts/finetune_rdkit_nested_cv.py`:
```python
from sklearn.model_selection import StratifiedGroupKFold, RandomizedSearchCV

outer_cv = StratifiedGroupKFold(n_splits=5, shuffle=True, random_state=42)
outer_scores = []

for train_idx, test_idx in outer_cv.split(X, strata, groups):
    inner_cv = StratifiedGroupKFold(n_splits=4, shuffle=True, random_state=42)
    search = RandomizedSearchCV(
        XGBRegressor(objective="reg:squarederror", random_state=42, n_jobs=-1),
        param_distributions=param_distributions,
        n_iter=150, scoring="neg_root_mean_squared_error",
        cv=inner_cv.split(X[train_idx], strata.iloc[train_idx], groups.iloc[train_idx]),
        random_state=42, n_jobs=-1,
    )
    search.fit(X[train_idx], y[train_idx])
    y_pred = search.best_estimator_.predict(X[test_idx])
    outer_scores.append(evaluate(y[test_idx], y_pred))  # (rmse, mae, r2)
```
Report mean ± 95% CI (t-distribution, df=4) across the 5 outer folds — same statistical framework already used in `Final_Descriptor_Comparison_Report.md`.

**Success check:** This step doesn't "improve" the model — it produces the number that should actually go in the paper. Compare the nested-CV mean RMSE/R² to the original single-split test metrics; if they're similar, the original split was representative. If they differ substantially, the nested-CV numbers are the ones to trust and report.

---

### Step 5 — Re-run interpretability analysis on the final model

**What:** After Steps 1–4 settle on a final hyperparameter set and feature set, regenerate:
- Feature importance plot (`feature_importance.png`)
- SHAP summary + bar plots (`shap_summary.png`, `shap_importance_bar.png`)
- Parity and residual plots (`parity_residual_plots.png`)
- Learning curve (`learning_curve.png`)

**Why:** If Step 2 changes the feature set or Steps 3–4 change which interactions the model relies on, the TPSA/LogP/RingCount ranking could shift. The publication figures must reflect the *final* model, not the pre-tuning one.

**How:** Re-run `optimize_rdkit_model.py` (extended with Steps 1–3) on the full dataset using the final hyperparameters, refit on all 154 samples for the deployed/reported model, but keep the nested-CV scores from Step 4 as the headline generalization metric (don't report train-set or single-split metrics as if they were generalization estimates).

**Success check:** TPSA should remain a top-2 driver (it has the strongest standalone correlation with G-score, r=0.5210, so this is a sanity check — if TPSA drops out entirely, investigate before trusting the new model).

---

### Step 6 — Optional: sanity-check against simpler baselines

**What:** Fit a plain `Ridge` or `ElasticNet` regression and a shallow `RandomForestRegressor` on the same 7 (or 7+N) RDKit descriptors, using the same nested-CV protocol.

**Why:** With n=154 and 7–15 features, a linear model with regularization sometimes matches a tuned XGBoost — and if it does, that's a *stronger* publication story ("a simple, fully transparent linear model with named coefficients achieves comparable performance"), since coefficients are even easier to communicate than SHAP values.

**How:**
```python
from sklearn.linear_model import RidgeCV
ridge_scores = []  # same nested-CV loop, swap estimator
```

**Success check:** If Ridge/ElasticNet underperforms XGBoost by a wide margin (e.g., R² gap > 0.1), this justifies the added complexity of XGBoost in the paper. If it's close, consider presenting both — a linear model for the interpretability narrative and XGBoost for the best-performance number.

---

## 4. Summary of Deliverables After Fine-Tuning

1. `descriptors/RDKit_Features.csv` — updated with any new descriptors from Step 2 (only if they help).
2. `scripts/finetune_rdkit_nested_cv.py` — new script implementing Steps 1, 3, 4.
3. `models/rdkit_xgboost_model_final.pkl` + `models/rdkit_final_params.json` — final model refit on all 154 samples with tuned hyperparameters.
4. `results/RDKit/` — regenerated `feature_importance.png`, `shap_summary.png`, `shap_importance_bar.png`, `parity_residual_plots.png`, `learning_curve.png` for the final model.
5. `reports/RDKit_Final_FineTuning_Report.md` — nested-CV mean ± 95% CI (RMSE, MAE, R²), final hyperparameters, final feature importance/SHAP rankings, and an explicit before/after comparison against the numbers in this document (Section 1).

---

## 5. Recommended Order of Operations

1. Step 1 (fix CV protocol) — do this first; it changes the baseline against which everything else is judged.
2. Step 3 (add regularization to the search) — cheap, directly targets the known overfitting gap.
3. Step 4 (nested CV) — wrap Steps 1+3 into the final evaluation protocol.
4. Step 2 (expand descriptors) — try only if Steps 1+3 don't sufficiently close the gap; re-run Step 4 to confirm it helps.
5. Step 5 (regenerate figures) — always last, on the final chosen configuration.
6. Step 6 (linear baseline) — optional, run in parallel with Step 4 for the paper's discussion section.

# RDKit Descriptor Interpretability Report

## 1. Model Architecture

- Algorithm: XGBoost Regressor (`xgboost.XGBRegressor`)
- Objective: `reg:squarederror`
- Input features (7): MolWt, LogP, TPSA, NumHDonors, NumHAcceptors, NumRotatableBonds, RingCount
- Target: G-score
- random_state: 42

## 2. Hyperparameters (Best Found via RandomizedSearchCV)

| Hyperparameter | Search Space | Best Value |
|---|---|---|
| n_estimators | [50, 100, 200, 300, 500] | 500 |
| max_depth | [2, 3, 4, 5, 6, 8] | 3 |
| learning_rate | [0.01, 0.02, 0.05, 0.1, 0.2, 0.3] | 0.01 |
| subsample | [0.5, 0.6, 0.7, 0.8, 0.9, 1.0] | 0.7 |
| colsample_bytree | [0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 1.0] | 0.8 |
| min_child_weight | [1, 2, 3, 5, 7, 10] | 1 |

Search configuration: `RandomizedSearchCV` with `n_iter=100`, 5-fold CV (`KFold(n_splits=5, shuffle=True, random_state=42)`), scoring=`neg_root_mean_squared_error`, performed on the training split only (80% of data; the test set was untouched during tuning).

Best training-CV RMSE during search: 0.9184

## 3. Baseline vs Optimized Comparison

| Model | Test RMSE | Test MAE | Test R2 | OOF RMSE | OOF MAE | OOF R2 |
|---|---|---|---|---|---|---|
| Baseline (default params) | 0.9805 | 0.7860 | 0.4663 | 0.9632 | 0.7529 | 0.4284 |
| Optimized (RandomizedSearchCV) | 0.9475 | 0.7329 | 0.5016 | 0.9331 | 0.7244 | 0.4636 |

## 4. Validation Metrics (80/20 Train-Test Split, Optimized Model)

| Set | RMSE | MAE | R2 |
|---|---|---|---|
| Train | 0.5304 | 0.4065 | 0.8217 |
| Test | 0.9475 | 0.7329 | 0.5016 |

## 5. Cross-Validation Results (5-Fold OOF, Full Dataset, Best Hyperparameters)

| Metric | Value |
|---|---|
| RMSE | 0.9331 |
| MAE | 0.7244 |
| R2 | 0.4636 |

## 6. Fit Assessment

- Train R2: 0.8217
- 5-fold OOF R2: 0.4636
- Gap: 0.3581
- **Assessment: Overfitting**

## 7. Feature Importance (XGBoost Gain-Based)

| Rank | Descriptor | Importance |
|---|---|---|
| 1 | TPSA | 0.2385 |
| 2 | NumHAcceptors | 0.1979 |
| 3 | NumHDonors | 0.1427 |
| 4 | NumRotatableBonds | 0.1267 |
| 5 | LogP | 0.1238 |
| 6 | MolWt | 0.0865 |
| 7 | RingCount | 0.0839 |

![Feature Importance](https://raw.githubusercontent.com/TrevorFryman/AI-Accelerated-Discovery-of-New-Solvents-for-Critical-Metal-Recovery/main/PersonalPrediction/Greenness%20ML%20Models/Track%202/results/RDKit/feature_importance.png)

## 8. SHAP Analysis

SHAP (SHapley Additive exPlanations) values were computed using `shap.TreeExplainer` on the full dataset with the optimized model.

| Rank | Descriptor | Mean |SHAP value| |
|---|---|---|
| 1 | TPSA | 0.6069 |
| 2 | LogP | 0.2991 |
| 3 | RingCount | 0.1477 |
| 4 | MolWt | 0.1184 |
| 5 | NumHAcceptors | 0.1168 |
| 6 | NumRotatableBonds | 0.1074 |
| 7 | NumHDonors | 0.0524 |

![SHAP Summary](https://raw.githubusercontent.com/TrevorFryman/AI-Accelerated-Discovery-of-New-Solvents-for-Critical-Metal-Recovery/main/PersonalPrediction/Greenness%20ML%20Models/Track%202/results/RDKit/shap_summary.png)

![SHAP Importance Bar](https://raw.githubusercontent.com/TrevorFryman/AI-Accelerated-Discovery-of-New-Solvents-for-Critical-Metal-Recovery/main/PersonalPrediction/Greenness%20ML%20Models/Track%202/results/RDKit/shap_importance_bar.png)

## 9. Which Descriptors Most Strongly Influence G-score Predictions

Based on both the gain-based feature importance and the SHAP analysis, `TPSA` is the descriptor with the largest mean absolute SHAP value (and therefore the strongest influence on G-score predictions), followed by `LogP` and `RingCount`. This is broadly consistent with the EDA finding that TPSA showed the strongest linear correlation with G-score among the descriptors examined.

## 10. Output Files

- Best model: `models/rdkit_xgboost_model.pkl`
- Best hyperparameters: `models/rdkit_best_params.json`
- Baseline plots: `results/RDKit/learning_curve.png`, `results/RDKit/parity_residual_plots.png`
- Feature importance: `results/RDKit/feature_importance.png`
- SHAP plots: `results/RDKit/shap_summary.png`, `results/RDKit/shap_importance_bar.png`
