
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

Every file that is generated should be saved to a folder relating to its file type. For example, .cvs files saved to a folder named CVSs.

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