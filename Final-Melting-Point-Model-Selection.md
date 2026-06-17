
Workflow Overview:
1. Assess the existing model
2. Optimize it
3. Validate it
4. Analyze limitations
5. Screen candidates
6. Estimate uncertainty
7. Generate ranked candidate lists
8. Produce publication-quality documentation

## Prompt
```

Research Goal:

The optimized model will be used to identify promising Deep Eutectic Solvent candidates for critical metal recovery.

This model will prioritize predicting Tmelt, K value that is provided in the following dataset: [dataset location].

Model optimization should prioritize generalization performance rather than maximizing training accuracy.

Avoid overfitting and select the model most likely to perform well on unseen DES candidates.

Every file that is generated should be saved to a folder relating to its file type. For example, .csv files saved to a folder named CSVs.

------------------------------------------------------------

EXISTING MODEL ASSESSMENT

Before optimization:

1. Load the existing XGBoost model.
2. Inspect the model architecture.
3. Inspect the preprocessing pipeline.
4. Identify:
   - Input features
   - Target variable
   - Hyperparameters
   - Training methodology
5. Verify compatibility between:
   - Existing model
   - Training dataset
   - Candidate dataset

Determine whether:

A. The existing model should be further optimized.

OR

B. A completely new model should be trained.

Justify the decision using model performance and dataset compatibility.

Document findings in:

Existing_Model_Assessment.md

------------------------------------------------------------

MODEL OPTIMIZATION PHASE

Before generating any predictions, perform a complete optimization and validation of the existing XGBoost model.

Objectives:
- Maximize predictive accuracy
- Improve model generalization
- Reduce overfitting
- Create the best possible model for candidate screening

Requirements:

1. Load the current XGBoost model and training dataset.

2. Evaluate current performance using:
   - RMSE
   - MAE
   - R²

3. Perform 5-fold cross-validation.

4. Analyze:
   - Overfitting
   - Underfitting
   - Learning curves
   - Residual distributions

5. Perform hyperparameter optimization using RandomizedSearchCV.

Tune:

- n_estimators
- max_depth
- learning_rate
- subsample
- colsample_bytree
- min_child_weight
- gamma
- reg_alpha
- reg_lambda

Suggested search ranges:

n_estimators:
[100, 200, 400, 600, 800]

max_depth:
[3, 4, 5, 6, 8, 10]

learning_rate:
[0.01, 0.03, 0.05, 0.1, 0.2]

subsample:
[0.6, 0.7, 0.8, 0.9, 1.0]

colsample_bytree:
[0.6, 0.7, 0.8, 0.9, 1.0]

min_child_weight:
[1, 3, 5, 7]

gamma:
[0, 0.1, 0.3, 0.5]

reg_alpha:
[0, 0.01, 0.1, 1]

reg_lambda:
[0.1, 1, 5, 10]

6. Compare baseline and optimized models.

7. Select the best-performing model based on:
   - Lowest cross-validation RMSE
   - Highest R²
   - Stability across folds

8. Save the optimized model.

Generate:

Optimized_Model_Report.md

Include:
- Baseline metrics
- Optimized metrics
- Hyperparameters
- Learning curve analysis
- Residual analysis
- Feature importance
- Recommendation for deployment

Do not generate candidate predictions until the optimization phase is completed and the optimized model is saved.

------------------------------------------------------------

ADVANCED MODEL IMPROVEMENT PHASE

Evaluate whether model performance can be improved through:

1. Additional molecular descriptors.
2. Morgan fingerprints.
3. RDKit descriptors.
4. ChemBERTa embeddings.
5. Feature engineering.
6. Feature selection.
7. Ensemble approaches.

If a significant improvement is identified, document it, but do not modify the existing workflow without user approval.

------------------------------------------------------------

DESCRIPTOR UTILIZATION CHECK

Determine whether the current XGBoost model uses molecular structure information.

Inspect whether the model incorporates:

- SMILES strings
- Morgan fingerprints
- RDKit descriptors
- ChemBERTa embeddings

If molecular structure information is not being used:

1. Quantify the limitation.
2. Estimate potential improvement opportunities.
3. Recommend descriptor-based enhancements.

Do not modify the workflow without user approval.

------------------------------------------------------------

Create a prediction and screening workflow using the optimized XGBoost model.

Load the optimized XGBoost model from:

Optimized Model/

Load the DES candidate dataset.

Predict Tmelt, K for every valid candidate.

------------------------------------------------------------

Candidate Validation

Before ranking candidates:

1. Verify required features exist.
2. Remove duplicate candidates.
3. Remove candidates with missing values.
4. Flag extrapolation risk if features fall outside the training data range.
5. Verify predicted Tmelt is physically reasonable.
6. Estimate prediction uncertainty.

For each prediction:

- Calculate uncertainty estimates where possible.
- Identify high-confidence predictions.
- Identify low-confidence predictions.

Flag candidates that have:

- High extrapolation risk
- High prediction uncertainty

Include uncertainty information in all output files.

------------------------------------------------------------

Physical Screening Rules

For each candidate:

Require:

Predicted Tmelt < T#1
Predicted Tmelt < T#2

Flag any candidates violating this rule.

------------------------------------------------------------

Generate Two Candidate Lists

RoomTemp Candidates:

Predicted Tmelt between 275 K and 298 K.

WarmTemp Candidates:

Predicted Tmelt between 298 K and 343 K.

------------------------------------------------------------

Ranking Criteria

Rank candidates using:

1. Prediction confidence.
2. Similarity to training data.
3. Physical plausibility.
4. Distance from target temperature range center.

Provide the ranking score used for each candidate.

Do not rank solely by predicted Tmelt.

------------------------------------------------------------

Output

Generate:

RoomTemp_Top25.csv

WarmTemp_Top25.csv

Prediction_Summary.csv

Generate:

Candidate_Master_List.csv

Include:

- Predicted Tmelt, K
- Confidence score
- Similarity score
- Screening status
- RoomTemp flag
- WarmTemp flag
- Ranking score

------------------------------------------------------------

Generate Report

Include:

- Number of candidates evaluated
- Number rejected
- Number retained
- Temperature distributions
- Top 25 RoomTemp candidates
- Top 25 WarmTemp candidates
- Potential risks
- Recommended candidates for experimental validation

Save as:

Candidate_Screening_Report.md
```

# Existing Model Assessment

*Generated: 2026-06-17 10:32*

## 1. Model Architecture
- **Type**: `XGBRegressor` wrapped in a `sklearn.Pipeline`
- **Pipeline steps**: preprocessor → regressor

## 2. Preprocessing Pipeline
| Stage | Numeric Features | Categorical Features |
|---|---|---|
| Imputation | Median | Most-frequent |
| Scaling | StandardScaler | OneHotEncoder (drop=first) |

## 3. Input Features
**Numeric** (5): `Number of components`, `X#1 (molar fraction)`, `X#2 (molar fraction)`, `T#1`, `T#2`

**Categorical** (2): `Type of DES`, `Phase diagram (Yes/No)`

**Excluded** (ID / SMILES / target): `Component#1`, `Component#2`, `Reference (DOI)`, `Smiles#1`, `Smiles#2`

## 4. Target Variable
- **`Tmelt, K`** (melting temperature, Kelvin)
- Range in dataset: 182.5 K – 603.0 K

## 5. Stored Hyperparameters
| Parameter | Value |
|---|---|
| `n_estimators` | 200 |
| `max_depth` | 8 |
| `learning_rate` | 0.1 |
| `subsample` | None |
| `colsample_bytree` | None |
| `min_child_weight` | None |
| `gamma` | None |
| `reg_alpha` | None |
| `reg_lambda` | None |

## 6. Baseline Performance
| Split | RMSE (K) | MAE (K) | R² |
|---|---|---|---|
| Train | 3.141 | 2.053 | 0.9984 |
| Test  | 17.533 | 11.228 | 0.9510 |
| 5-Fold CV (mean) | 18.642 ± 1.359 | 11.537 | 0.9428 ± 0.0106 |

> **Overfitting gap**: Train R² − Test R² = **0.0474** — moderate overfitting detected.

## 7. Descriptor Utilization Check
| Descriptor Type | Used? |
|---|---|
| SMILES strings | No — excluded from features |
| Morgan fingerprints | No |
| RDKit descriptors | No (dataset available but not used) |
| ChemBERTa embeddings | No |

> **Note**: RDKit features file found at `data/RDKitDescriptorGeneration/DES_RDKit_Features.csv` with 14 additional molecular descriptors per component (MolWt, LogP, TPSA, HBD, HBA, RotBonds, RingCount for each component). These are not currently used.

## 8. Dataset Compatibility
- **Training dataset**: `Melting_temperature_appended_35il_03082026.csv` — 2006 samples ✓
- **Candidate dataset**: Same file used for screening (no separate candidate file provided) ✓
- **RDKit features dataset**: Same 2006 samples with additional descriptors ✓

## 9. Decision
**→ OPTIMIZE: Further optimize the existing XGBoost model.**

Overfitting gap (train R²=0.9984 vs test R²=0.9510) of 0.0474 indicates the existing model is overfit. The original GridSearchCV searched only 18 combinations; a wider RandomizedSearchCV with regularization parameters has not been attempted.

### Optimization Plan
1. Expand hyperparameter search to include regularization (`gamma`, `reg_alpha`, `reg_lambda`, `min_child_weight`)
2. Use `RandomizedSearchCV` with `n_iter=120` over a broad search space
3. Optimize for 5-fold CV RMSE (generalization, not training accuracy)
4. Retrain best model on 100% of data for deployment

# Optimized Model Report

*Generated: 2026-06-17 10:33*

## 1. Baseline vs Optimized Metrics
| Metric | Baseline Train | Baseline Test | Baseline 5-Fold CV | Optimized Train | Optimized Test | Optimized 5-Fold CV |
|---|---|---|---|---|---|---|
| RMSE (K) | 3.141 | 17.533 | 18.642±1.359 | 0.759 | 16.739 | 17.384±1.222 |
| MAE (K)  | 2.053  | 11.228  | 11.537 | 0.513  | 10.763  | 10.879 |
| R²       | 0.9984 | 0.9510 | 0.9428±0.0106 | 0.9999 | 0.9553 | 0.9504±0.0086 |

> Improvement: Test RMSE Δ = +0.794 K | Test R² Δ = +0.0043 | CV RMSE Δ = +1.258 K

## 2. Optimized Hyperparameters
| Parameter | Baseline | Optimized |
|---|---|---|
| n_estimators | 200 | 800 |
| max_depth | 8 | 8 |
| learning_rate | 0.1 | 0.1 |
| subsample | — | 0.7 |
| colsample_bytree | — | 1.0 |
| min_child_weight | — | 1 |
| gamma | — | 0 |
| reg_alpha | — | 1 |
| reg_lambda | — | 5 |

> Overfitting gap (Train R² − Test R²): Baseline = 0.0474 → Optimized = 0.0446

## 3. Learning Curve Analysis
<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/009c608f-39a5-4cdd-bb38-4d90d7b32e71" />

## 4. Residual Analysis
<img width="1000" height="300" alt="image" src="https://github.com/user-attachments/assets/10abb1a7-220e-46b3-9a08-0abe04a2537c" />

## 5. Actual vs Predicted
<img width="1000" height="900" alt="image" src="https://github.com/user-attachments/assets/78f866e9-1dff-4ea7-8af9-8ef522563f65" />


## 6. Feature Importance (Top 10)
| Rank | Feature | Importance |
|---|---|---|
| 1 | `Phase diagram (Yes/No)_Yes` | 0.28311 |
| 2 | `Type of DES_IL` | 0.22341 |
| 3 | `X#2 (molar fraction)` | 0.19991 |
| 4 | `T#1` | 0.13935 |
| 5 | `X#1 (molar fraction)` | 0.06397 |
| 6 | `T#2` | 0.05025 |
| 7 | `Type of DES_5` | 0.04001 |
| 8 | `Number of components` | 0.00000 |

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/9eadedcb-8aba-421b-ba77-7fe123cc5d2d" />

## 7. Advanced Improvement Analysis
### Descriptor Utilization
The current model does **not** use molecular structure information.

| Enhancement | Estimated Improvement | Status |
|---|---|---|
| RDKit descriptors (14 features, already computed) | Moderate (~5–15% RMSE reduction) | Recommended |
| Morgan fingerprints (ECFP4, 1024-bit) | Moderate | Requires RDKit |
| ChemBERTa embeddings | High (if data volume sufficient) | Requires GPU/transformer |
| Feature engineering (T_ratio, ΔT_melt) | Low–moderate | Can be implemented |
| Ensemble (XGBoost + RF) | Low | Marginal for well-tuned single model |

> **Recommendation**: Adding the 14 pre-computed RDKit descriptors (from `DES_RDKit_Features.csv`) is the highest-value, lowest-effort enhancement. Morgan fingerprints would further improve coverage of structural diversity. Awaiting user approval before implementing.

## 8. Deployment Recommendation
- **Deploy**: `Models/xgboost_optimized.pkl` (trained on 100% of 2006 samples)
- **Expected CV RMSE**: 17.38 ± 1.22 K
- **Expected CV R²**: 0.9504 ± 0.0086
- **Confidence**: High for DES systems within training distribution; moderate for novel chemical classes
- **Monitoring**: Flag predictions where input features fall outside training range

# RDKit Descriptor Model Report

*Generated: 2026-06-17 10:43*

## 1. Feature Set
Total numeric features: **19** (original 5 + 14 RDKit molecular descriptors)

| Category | Features |
|---|---|
| Original numeric | `Number of components`, `X#1 (molar fraction)`, `X#2 (molar fraction)`, `T#1`, `T#2` |
| RDKit – Component 1 | `C1_MolWt`, `C1_LogP`, `C1_TPSA`, `C1_HBD`, `C1_HBA`, `C1_RotBonds`, `C1_RingCount` |
| RDKit – Component 2 | `C2_MolWt`, `C2_LogP`, `C2_TPSA`, `C2_HBD`, `C2_HBA`, `C2_RotBonds`, `C2_RingCount` |
| Categorical | `Type of DES`, `Phase diagram (Yes/No)` |

## 2. Performance Comparison
| Model | Test RMSE (K) | Test R2 | CV RMSE (K) | CV R2 |
|---|---|---|---|---|
| Baseline XGBoost | 17.533 | 0.9510 | 18.642 | 0.9428 |
| Optimized (no descriptors) | 16.739 | 0.9553 | 17.384 | 0.9504 |
| **RDKit Optimized** | **13.196** | **0.9722** | **15.553** | **0.9601** |

> Improvement over descriptor-free optimized: Test RMSE +3.543 K | CV RMSE +1.831 K

## 3. Optimized Hyperparameters
| Parameter | Value |
|---|---|
| `subsample` | 0.6 |
| `reg_lambda` | 1 |
| `reg_alpha` | 0.1 |
| `n_estimators` | 800 |
| `min_child_weight` | 5 |
| `max_depth` | 10 |
| `learning_rate` | 0.05 |
| `gamma` | 0 |
| `colsample_bytree` | 0.9 |

> Overfitting gap (Train R2=0.9998 vs Test R2=0.9722): 0.0275

## 4. Learning Curve
<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/e6e42209-2607-4278-943a-b66d08c7430b" />


## 5. Residual Analysis
<img width="1000" height="300" alt="image" src="https://github.com/user-attachments/assets/29a67d8b-c111-4350-8514-2a57ca2ed3a0" />

## 6. Actual vs Predicted
<img width="1000" height="900" alt="image" src="https://github.com/user-attachments/assets/6f5ee82e-0956-47ce-85c2-e56e0c3b3811" />


## 7. Feature Importance (Top 15)
| Rank | Feature | Importance |
|---|---|---|
| 1 | `Type of DES_IL` | 0.35093 |
| 2 | `Phase diagram (Yes/No)_Yes` | 0.15566 |
| 3 | `C1_LogP` | 0.10891 |
| 4 | `T#1` | 0.09751 |
| 5 | `X#2 (molar fraction)` | 0.04321 |
| 6 | `T#2` | 0.03414 |
| 7 | `X#1 (molar fraction)` | 0.03359 |
| 8 | `C2_HBA` | 0.02832 |
| 9 | `C1_TPSA` | 0.02121 |
| 10 | `C2_HBD` | 0.01995 |
| 11 | `Type of DES_5` | 0.01591 |
| 12 | `C2_TPSA` | 0.01449 |
| 13 | `C1_HBA` | 0.01042 |
| 14 | `C1_MolWt` | 0.00995 |
| 15 | `C2_MolWt` | 0.00955 |

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/79ea3a55-260a-4c2d-9286-b17c302efc6b" />

## 8. Model Comparison Chart
<img width="1000" height="300" alt="image" src="https://github.com/user-attachments/assets/b02c94d6-d77c-41df-a8fd-4090d8988f2c" />

## 9. Deployment
- Saved: `Models/xgboost_rdkit_optimized.pkl`
- CV RMSE: 15.55 +/- 1.52 K
- CV R2:   0.9601 +/- 0.0091