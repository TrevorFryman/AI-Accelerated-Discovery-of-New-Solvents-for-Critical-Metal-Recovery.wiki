# Linear Regression Model Training and Evaluation

Create a Python script `linear_regression_model.py` in the `models` folder to train a Linear Regression model on the melting temperature dataset. The script will handle missing values, encode categorical variables, split the dataset, train the model, evaluate metrics, and save both the model and the results.

## User Review Required

> [!IMPORTANT]
> The target variable is `Tmelt, K`. The features are:
> - `Number of components` (numeric)
> - `Type of DES` (categorical: encoded via one-hot encoding)
> - `X#1 (molar fraction)` (numeric)
> - `X#2 (molar fraction)` (numeric)
> - `Phase diagram (Yes/No)` (categorical: encoded via one-hot/binary encoding)
> - `T#1` (numeric)
> - `T#2` (numeric)
>
> We will encapsulate the preprocessing (imputer, scaler, and encoder) and the estimator in a single `sklearn.pipeline.Pipeline` object. This ensures that any new data passed to the model for inference is processed consistently without manual step replication. The pipeline will be saved as `models/linear_regression.pkl`.

## Open Questions

None at this stage, the requirements are clear and complete.

## Proposed Changes

### Machine Learning Model Codebase

---

#### [NEW] [linear_regression_model.py](file:///c:/dev/PersonalPrediction/models/linear_regression_model.py)
This new script will perform the following actions:
1. **Load data**: Read the CSV `data/Melting_temperature_appended_35il_03082026.csv`.
2. **Handle target missing values**: Drop rows where the target `Tmelt, K` is missing (if any).
3. **Preprocessing Pipeline**:
   - Numeric features: Impute missing values with median, scale features using `StandardScaler`.
   - Categorical features: Impute missing values with most frequent value, encode categories using `OneHotEncoder(drop='first', handle_unknown='ignore')`.
4. **Split data**: Perform an 80/20 train/test split.
5. **Model training**: Train a `LinearRegression` model using the pipeline.
6. **Evaluation**:
   - Compute MAE, RMSE, and R² on the test set.
   - Print metrics to console.
   - Save metrics to `results/LinearRegression/evaluation_metrics.json`.
7. **Visualization**:
   - Create an Actual vs Predicted scatter plot using `matplotlib` and `seaborn`.
   - Save the plot to `results/LinearRegression/actual_vs_predicted.png`.
8. **Model Serialization**:
   - Save the complete pipeline as `models/linear_regression.pkl` using `pickle`.

## Verification Plan

### Automated Tests
- Run `python models/linear_regression_model.py` to execute the full workflow.
- Verify that the model `models/linear_regression.pkl` is saved successfully.
- Verify that `results/LinearRegression/evaluation_metrics.json` and `results/LinearRegression/actual_vs_predicted.png` are created and contain the correct content.
- Inspect the output metrics on the terminal.

# Random Forest Regressor Model Training and Evaluation

Create a Python script `random_forest_model.py` in the `models` folder to train a Random Forest model. The script will perform data cleaning, automatic preprocessing of numeric and categorical features, 5-fold cross validation, and generate evaluation plots and metrics.

## User Review Required

> [!IMPORTANT]
> The target variable is `Tmelt, K`.
> The feature selection will automatically drop high-cardinality text/identifying columns (`Component#1`, `Component#2`, `Reference (DOI)`, `Smiles#1`, `Smiles#2`), classifying the remaining features into numeric and categorical types.
>
> We will implement 5-Fold Cross-Validation:
> - For each fold, we fit the preprocessing and modeling pipeline on the training subset and validate on the holdout fold.
> - We will record the out-of-fold (OOF) predictions across the entire dataset to compute overall CV metrics (MAE, RMSE, R²).
> - The final model saved as `models/random_forest.pkl` will be trained on the *entire* dataset to leverage all available data points for future predictions.

## Open Questions

None at this stage.

## Proposed Changes

### Machine Learning Model Codebase

---

#### [NEW] [random_forest_model.py](file:///c:/dev/PersonalPrediction/models/random_forest_model.py)
This new script will perform the following:
1. **Load data**: Read the CSV `data/Melting_temperature_appended_35il_03082026.csv`.
2. **Handle target missing values**: Drop rows where the target `Tmelt, K` is missing.
3. **Feature Classification**:
   - Exclude ID/string columns: `Component#1`, `Component#2`, `Reference (DOI)`, `Smiles#1`, `Smiles#2`.
   - Categorical columns: `Type of DES`, `Phase diagram (Yes/No)`.
   - Numeric columns: `Number of components`, `X#1 (molar fraction)`, `X#2 (molar fraction)`, `T#1`, `T#2`.
4. **Preprocessing**:
   - Numeric: Median imputation and `StandardScaler`.
   - Categorical: Most frequent imputation and `OneHotEncoder(drop='first', sparse_output=False, handle_unknown='ignore')`.
5. **5-Fold Cross Validation**:
   - Initialize `KFold(n_splits=5, shuffle=True, random_state=42)`.
   - Loop through folds, tracking fold-level MAE, RMSE, and R².
   - Accumulate out-of-fold predictions.
6. **Overall Metrics & Serialization**:
   - Print fold-level and mean CV metrics.
   - Save CV metrics to `results/RandomForest/evaluation_metrics.json`.
   - Train final model on the complete dataset.
   - Save model to `models/random_forest.pkl`.
7. **Visualization**:
   - Create **Actual vs Predicted plot** using OOF predictions, saving to `results/RandomForest/actual_vs_predicted.png`.
   - Extract feature importances from the final model, match them with the encoded feature names, and create a **Feature Importance plot**, saving to `results/RandomForest/feature_importance.png`.

## Verification Plan

### Automated Tests
- Run `python models/random_forest_model.py`.
- Verify successful generation of `models/random_forest.pkl`.
- Verify generation of results under `results/RandomForest/` (metrics JSON and both PNG plots).
- Check stdout for details of cross-validation folds.

# Gradient Boosting Regressor Model Training and Evaluation

Create a Python script `gradient_boosting_model.py` in the `models` folder to train a Gradient Boosting model on the DES dataset. The script will perform data cleaning, automatic feature preprocessing, an 80/20 train/test split, model training, performance evaluation, and save the serialized model and plots.

## User Review Required

> [!IMPORTANT]
> The target variable is `Tmelt, K`.
> High-cardinality identifying columns (`Component#1`, `Component#2`, `Reference (DOI)`, `Smiles#1`, `Smiles#2`) will be dropped, and the remaining features will be classified into numeric and categorical types.
>
> We will train a scikit-learn `GradientBoostingRegressor`. 
>
> We will generate two plots in the results folder (`results/GradientBoosting`):
> 1. **Actual vs Predicted plot**: Showing how closely the predicted melting temperatures match actual ones on the test set.
> 2. **Residual plot**: Showing predictions vs residuals ($y_{actual} - y_{predicted}$) on the test set, which helps diagnose non-linearity, heteroscedasticity, or outliers.
>
> The final trained pipeline (preprocessing + regressor) will be serialized as `models/gradient_boosting.pkl`.

## Open Questions

None.

## Proposed Changes

### Machine Learning Model Codebase

---

#### [NEW] [gradient_boosting_model.py](file:///c:/dev/PersonalPrediction/models/gradient_boosting_model.py)
This new script will perform the following actions:
1. **Load data**: Read the CSV `data/Melting_temperature_appended_35il_03082026.csv`.
2. **Handle target missing values**: Drop rows where the target `Tmelt, K` is missing.
3. **Feature Classification**:
   - Exclude ID/string columns: `Component#1`, `Component#2`, `Reference (DOI)`, `Smiles#1`, `Smiles#2`.
   - Categorical columns: `Type of DES`, `Phase diagram (Yes/No)`.
   - Numeric columns: `Number of components`, `X#1 (molar fraction)`, `X#2 (molar fraction)`, `T#1`, `T#2`.
4. **Preprocessing**:
   - Numeric: Median imputation and `StandardScaler`.
   - Categorical: Most frequent imputation and `OneHotEncoder(drop='first', sparse_output=False, handle_unknown='ignore')`.
5. **Split data**: 80/20 train/test split.
6. **Model training**: Fit a `GradientBoostingRegressor(n_estimators=100, random_state=42)` on the training set.
7. **Evaluation**:
   - Compute test set MAE, RMSE, and R².
   - Print metrics to console and save to `results/GradientBoosting/evaluation_metrics.json`.
8. **Visualization**:
   - Create **Actual vs Predicted plot**, saving to `results/GradientBoosting/actual_vs_predicted.png`.
   - Create **Residual plot** (Residuals vs Predicted), saving to `results/GradientBoosting/residual_plot.png`.
9. **Model Serialization**:
   - Save the pipeline to `models/gradient_boosting.pkl`.

## Verification Plan

### Automated Tests
- Run `python models/gradient_boosting_model.py`.
- Verify generation of `models/gradient_boosting.pkl`.
- Verify generation of results under `results/GradientBoosting/` (metrics JSON, prediction plot, residual plot).
- Inspect the evaluation metrics printout.

# XGBoost Regressor Model Training and Evaluation

Create a Python script `xgboost_model.py` in the `models` folder to train an optimized XGBoost Regressor model on the DES dataset. The script will perform automatic feature preprocessing, 5-fold cross-validation grid search to tune key hyperparameters, evaluate performance on a holdout test set, and save the serialized model and plots.

## User Review Required

> [!IMPORTANT]
> The target variable is `Tmelt, K`.
> High-cardinality identifying columns (`Component#1`, `Component#2`, `Reference (DOI)`, `Smiles#1`, `Smiles#2`) will be dropped, and the remaining features will be classified into numeric and categorical types.
>
> We will train an `XGBRegressor` (XGBoost v3.2.0) with hyperparameter optimization via `GridSearchCV` with 5-fold cross-validation on the training set (80% split). The following parameters will be tuned:
> - `n_estimators`: [100, 200]
> - `max_depth`: [4, 6, 8]
> - `learning_rate`: [0.05, 0.1, 0.2]
>
> We will generate two plots in the results folder (`results/XGBoost`):
> 1. **Actual vs Predicted plot**: Showing predicted vs. actual melting temperatures on the test set using the best model.
> 2. **Feature Importance plot**: Visualizing the feature importances extracted from the best trained XGBoost estimator.
>
> The final optimized pipeline (preprocessing + XGBRegressor) will be serialized as `models/xgboost.pkl`.

## Open Questions

None.

## Proposed Changes

### Machine Learning Model Codebase

---

#### [NEW] [xgboost_model.py](file:///c:/dev/PersonalPrediction/models/xgboost_model.py)
This new script will perform the following actions:
1. **Load data**: Read the CSV `data/Melting_temperature_appended_35il_03082026.csv`.
2. **Handle target missing values**: Drop rows where the target `Tmelt, K` is missing.
3. **Feature Classification**:
   - Exclude ID/string columns: `Component#1`, `Component#2`, `Reference (DOI)`, `Smiles#1`, `Smiles#2`.
   - Categorical columns: `Type of DES`, `Phase diagram (Yes/No)`.
   - Numeric columns: `Number of components`, `X#1 (molar fraction)`, `X#2 (molar fraction)`, `T#1`, `T#2`.
4. **Preprocessing**:
   - Numeric: Median imputation and `StandardScaler`.
   - Categorical: Most frequent imputation and `OneHotEncoder(drop='first', sparse_output=False, handle_unknown='ignore')`.
5. **Split data**: 80/20 train/test split (`random_state=42`).
6. **Hyperparameter Optimization (5-Fold GridSearchCV)**:
   - Run `GridSearchCV` with 5 folds and `scoring='neg_root_mean_squared_error'` over the parameter grid.
   - Output best hyperparameters and best cross-validation RMSE to console.
7. **Evaluation**:
   - Compute test set MAE, RMSE, and R² using the best estimator.
   - Print metrics to console and save alongside best hyperparameters to `results/XGBoost/evaluation_metrics.json`.
8. **Visualization**:
   - Create **Actual vs Predicted plot**, saving to `results/XGBoost/actual_vs_predicted.png`.
   - Create **Feature Importance plot** (sorted by importance), saving to `results/XGBoost/feature_importance.png`.
9. **Model Serialization**:
   - Save the best pipeline to `models/xgboost.pkl`.

## Verification Plan

### Automated Tests
- Run `python models/xgboost_model.py`.
- Verify generation of `models/xgboost.pkl`.
- Verify generation of results under `results/XGBoost/` (metrics JSON, prediction plot, feature importance plot).
- Inspect the console output showing best hyperparameters and final test metrics.

### Results Achieved
- **Best Parameters**: `n_estimators=200`, `max_depth=8`, `learning_rate=0.1`
- **Best CV RMSE**: `19.40 K`
- **Test MAE**: `11.23 K` | **Test RMSE**: `17.53 K` | **Test R²**: `0.9510`

# RDKit Molecular Descriptor Generation

Create a Python script `generate_descriptors.py` in the `models` folder to compute RDKit molecular descriptors from the SMILES strings of both DES components and append them as new features to produce an enriched dataset.

## User Review Required

> [!IMPORTANT]
> The script reads `Smiles#1` and `Smiles#2` from the original dataset and computes 7 descriptors per component (14 total new columns) using RDKit:
>
> | Descriptor | RDKit Function |
> |---|---|
> | Molecular Weight | `Descriptors.MolWt` |
> | LogP | `Descriptors.MolLogP` |
> | TPSA | `Descriptors.TPSA` |
> | H-bond Donors | `rdMolDescriptors.CalcNumHBD` |
> | H-bond Acceptors | `rdMolDescriptors.CalcNumHBA` |
> | Rotatable Bonds | `rdMolDescriptors.CalcNumRotatableBonds` |
> | Ring Count | `rdMolDescriptors.CalcNumRings` |
>
> Column naming convention: `C1_MolWt`, `C1_LogP`, ... `C2_MolWt`, `C2_LogP`, ...
>
> Ionic SMILES (e.g., salt notation with `.`) are handled natively by RDKit — descriptors are computed on the full disconnected structure.
>
> Rows with unparseable SMILES will have their descriptor columns set to `NaN` and flagged in the console.
>
> The resulting enriched dataset will be saved to `results/RDKit_DescriptorGeneration/DES_RDKit_Features.csv`.

## Open Questions

None.

## Proposed Changes

### Descriptor Generation Codebase

---

#### [NEW] [generate_descriptors.py](file:///c:/dev/PersonalPrediction/models/generate_descriptors.py)
This new script will perform the following actions:
1. **Load data**: Read the CSV `data/Melting_temperature_appended_35il_03082026.csv`.
2. **Define descriptor function**: A helper `compute_descriptors(smiles)` that takes a SMILES string, parses it with `Chem.MolFromSmiles`, and returns a dict of the 7 descriptor values (or all `NaN` if parsing fails).
3. **Compute descriptors for Component 1**: Apply the helper to `Smiles#1`, prefix columns with `C1_`.
4. **Compute descriptors for Component 2**: Apply the helper to `Smiles#2`, prefix columns with `C2_`.
5. **Assemble enriched dataset**: Concatenate original dataframe with the 14 new descriptor columns.
6. **Report**: Print descriptor statistics (mean, std, null counts) and the number of failed SMILES parses.
7. **Save output**: Write to `results/RDKit_DescriptorGeneration/DES_RDKit_Features.csv`.

## Verification Plan

### Automated Tests
- Run `python models/generate_descriptors.py`.
- Verify that `results/RDKit_DescriptorGeneration/DES_RDKit_Features.csv` is created.
- Verify the output CSV has the original columns plus 14 new descriptor columns (`C1_*` and `C2_*`).
- Inspect the console output for any invalid SMILES warnings and descriptor summary statistics.

# Descriptor-Based Random Forest Regressor Model Training and Evaluation

Create a Python script `descriptor_based_random_forest.py` in the `models` folder to train a Random Forest model using RDKit molecular descriptors plus additional structural features. The script will perform data cleaning, automatic preprocessing of numeric and categorical features, hyperparameter tuning, 5-fold cross validation, and generate evaluation plots and metrics.

## User Review Required

> [!IMPORTANT]
> The target variable is `Tmelt, K`.
>
> The model uses the following feature set:
> - **All RDKit Descriptors** (14 features):
>   - Component 1: `C1_MolWt`, `C1_LogP`, `C1_TPSA`, `C1_HBD`, `C1_HBA`, `C1_RotBonds`, `C1_RingCount`
>   - Component 2: `C2_MolWt`, `C2_LogP`, `C2_TPSA`, `C2_HBD`, `C2_HBA`, `C2_RotBonds`, `C2_RingCount`
> - **Additional Features** (5 features):
>   - `X#1 (molar fraction)` — Molar fraction of component 1
>   - `X#2 (molar fraction)` — Molar fraction of component 2
>   - `Type of DES` — Categorical: type of Deep Eutectic Solvent
>   - `Number of components` — Number of DES components
>   - `Phase diagram (Yes/No)` — Categorical: phase diagram availability
>
> **Total: 19 features**
>
> We will implement:
> - **Hyperparameter Tuning**: GridSearchCV with 5-fold CV over parameter combinations for `n_estimators`, `max_depth`, `min_samples_split`, and `min_samples_leaf`.
> - **5-Fold Cross-Validation**: Using the best hyperparameters, we perform 5-fold CV and record out-of-fold (OOF) predictions across the entire dataset to compute overall CV metrics (MAE, RMSE, R²).
> - **Feature Importance Analysis**: Extract and visualize the most important features from the final model trained on the complete dataset.
> - The final model saved as `models/descriptor_based_random_forest.pkl` will be trained on the *entire* dataset to leverage all available data points for future predictions.

## Open Questions

None at this stage.

## Proposed Changes

### Machine Learning Model Codebase

---

#### [NEW] [descriptor_based_random_forest.py](file:///c:/dev/PersonalPrediction/models/descriptor_based_random_forest.py)
This new script will perform the following:
1. **Load data**: Read the CSV `data/RDKitDescriptorGeneration/DES_RDKit_Features.csv`.
2. **Handle target missing values**: Drop rows where the target `Tmelt, K` is missing.
3. **Feature Selection**:
   - Select all 14 RDKit descriptors (C1_* and C2_*).
   - Select additional structural features: `X#1 (molar fraction)`, `X#2 (molar fraction)`, `Type of DES`, `Number of components`, `Phase diagram (Yes/No)`.
   - Total of 19 features used in the model.
4. **Preprocessing**:
   - Numeric: Median imputation and `StandardScaler`.
   - Categorical: Most frequent imputation and `OneHotEncoder(drop='first', sparse_output=False, handle_unknown='ignore')`.
5. **Hyperparameter Tuning**:
   - Initialize `GridSearchCV` with `RandomForestRegressor` and parameter grid: `n_estimators` ∈ [100, 200], `max_depth` ∈ [10, 15, 20], `min_samples_split` ∈ [2, 5], `min_samples_leaf` ∈ [1, 2].
   - Perform 5-fold CV to identify the best hyperparameter combination.
6. **5-Fold Cross Validation**:
   - Initialize `KFold(n_splits=5, shuffle=True, random_state=42)`.
   - Loop through folds using the best hyperparameters, tracking fold-level MAE, RMSE, and R².
   - Accumulate out-of-fold predictions.
7. **Overall Metrics & Serialization**:
   - Print fold-level and mean CV metrics.
   - Save CV metrics (including best hyperparameters and best CV R² score) to `results/DescriptorBasedRandomForest/evaluation_metrics.json`.
   - Train final model on the complete dataset using best hyperparameters.
   - Save model to `models/descriptor_based_random_forest.pkl`.
8. **Visualization**:
   - Create **Actual vs Predicted plot** using OOF predictions, saving to `results/DescriptorBasedRandomForest/actual_vs_predicted.png`.
   - Extract feature importances from the final model, match them with the encoded feature names, and create a **Feature Importance plot**, saving to `results/DescriptorBasedRandomForest/feature_importance.png`.
   - Save feature importances to CSV: `results/DescriptorBasedRandomForest/feature_importances.csv`.

## Verification Plan

### Automated Tests
- Run `python models/descriptor_based_random_forest.py`.
- Verify successful generation of `models/descriptor_based_random_forest.pkl`.
- Verify generation of results under `results/DescriptorBasedRandomForest/` (metrics JSON, PNG plots, and CSV feature importances).
- Check stdout for details of hyperparameter tuning results, cross-validation folds, and metrics summary.