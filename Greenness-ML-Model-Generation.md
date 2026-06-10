## Objective: 
Create a personalized model for predicting a solvent's greenness.
* Model that finds the G-score of solvents
* Provided the GSK_dataset to train the model
* Used regression model: XGBoost
* Three different models using different descriptors:
> * Morgan fingerprints
> * ChemBERTa
> * RDKit
* Test the models using
> * RMSE
> * R2
> * MAE
* Model Validation
> * Cross-Validation
> * Model Stability
> * Out-of-Fold Predictions
* Steps:
> 1. Exploratory Data Analysis
> 2. Model Prompts / Model construction
> 3. Fine-tuning
> 4. Model Comparison 
>> i. Before and after fine-tuning

## Prompts:

### Project Constraints
```
Project Context:

Goal:
Predict solvent G-scores using XGBoost.

Descriptor methods being compared:
1. Morgan Fingerprints
2. RDKit Descriptors
3. ChemBERTa Embeddings

Requirements:
- Use identical train/test splits
- Use identical random seeds
- Use identical evaluation metrics
- Use RMSE, MAE, and R²
- Save all outputs to organized folders

Do not modify previous scripts unless explicitly instructed.
```

### Exploratory Data Analysis
```
Load the GSK_dataset.csv.

Perform an initial inspection of the dataset.

Tasks:
1. Display dataset dimensions.
2. Display column names.
3. Display data types.
4. Report missing values.
5. Report duplicate rows.
6. Print the first 10 rows.

Generate:
- dataset_inspection.py
- dataset_summary.md

Do not perform modeling.

Analyze the target variable (G-score).

Tasks:
1. Generate histogram.
2. Generate density plot.
3. Generate boxplot.
4. Calculate:
   - Mean
   - Median
   - Standard deviation
   - Min
   - Max
   - Skewness

Create a markdown report explaining the distribution.

Save plots in:
results/EDA/

Perform a complete data quality assessment.

Tasks:
1. Detect missing values.
2. Detect duplicate records.
3. Detect invalid SMILES.
4. Detect outliers in G-score.
5. Summarize data cleaning recommendations.

Generate:
Data_Quality_Report.md

Do not modify the dataset.
------------------------------------------------------------------------
Using RDKit:
1. Convert all SMILES to molecules.
2. Calculate:
   - Molecular Weight
   - LogP
   - TPSA

Create:
- Histograms
- Pair plots
- Correlation matrix

Generate a molecular diversity report.

Combine all EDA analyses into a single report.

Include:
- Dataset overview
- Data quality findings
- G-score distribution
- Molecular diversity analysis
- Recommendations for machine learning

Save as:
EDA_Report_Final.md

Generate publication-quality figures.
```

### Morgan Fingerprints
```
Using the SMILES column from the GSK_dataset.csv:

Generate Morgan fingerprints.

Requirements:
- Radius = 2
- nBits = 2048

Save fingerprints as:
Morgan_Features.csv

Generate:
generate_morgan_features.py

Validate the fingerprints and generate a summary report.
------------------------------------------------------------------------
Load Morgan_Features.csv.

Train an XGBoost regression model for Morgan fingerprints.

Target:
G-score

Requirements:
- 80/20 train-test split
- random_state=42

Report:
- RMSE
- MAE
- R²

Generate:
train_morgan_baseline.py

Using the Morgan fingerprint model:

Perform:
- 5-fold cross-validation
- Out-of-fold predictions

Calculate:
- RMSE
- MAE
- R²

Generate parity plots and residual plots.
------------------------------------------------------------------------
Optimize the Morgan fingerprint XGBoost model.

Tune:
- n_estimators
- max_depth
- learning_rate
- subsample

Use RandomizedSearchCV.

Save the best model.

Create a complete Morgan fingerprint model report.

Include:
- Model architecture
- Hyperparameters
- Validation metrics
- Cross-validation results
- Strengths
- Weaknesses

Save as:
Morgan_Model_Report.md
```

### RDKit
```
Using RDKit:

Generate molecular descriptors from all solvent SMILES in the GSK_dataset.csv file.

Include:
- Molecular Weight
- LogP
- TPSA
- HBD
- HBA
- Rotatable Bonds
- Ring Count

Save as:
RDKit_Features.csv
------------------------------------------------------------------------
Load RDKit_Features.csv.

Train an XGBoost regression model.

Target:
G-score

Report:
- RMSE
- MAE
- R²

Save model.

Evaluate the RDKit XGBoost model.

Perform:
- 5-fold cross-validation
- Out-of-fold predictions

Generate:
- Residual plots
- Parity plots
------------------------------------------------------------------------
Optimize the RDKit descriptor model.

Tune:
- n_estimators
- max_depth
- learning_rate
- subsample

Compare baseline and optimized models.

Analyze the optimized RDKit model.

Generate:
- Feature importance plot
- SHAP analysis

Determine which descriptors most strongly influence G-score predictions.

Create:
RDKit_Interpretability_Report.md
```

### ChemBERTa
```
Using ChemBERTa:

Generate molecular embeddings from solvent SMILES in the GSK_dataset.csv file.

Requirements:
- Use pretrained ChemBERTa model
- Generate embeddings for every solvent

Save as:
ChemBERTa_Features.csv

Generate:
generate_chemberta_embeddings.py
------------------------------------------------------------------------
Load ChemBERTa_Features.csv.

Train an XGBoost regression model.

Target:
G-score

Calculate:
- RMSE
- MAE
- R²

Save model.

Evaluate the ChemBERTa model.

Perform:
- 5-fold cross-validation
- Out-of-fold predictions

Generate:
- Residual plots
- Prediction plots
------------------------------------------------------------------------
Optimize the ChemBERTa XGBoost model.

Tune:
- n_estimators
- max_depth
- learning_rate
- subsample

Compare baseline and optimized performance.

Create a complete ChemBERTa model report.

Include:
- Embedding generation methodology
- XGBoost architecture
- Validation metrics
- Cross-validation results
- Advantages
- Limitations

Save as:
ChemBERTa_Model_Report.md
```
### Model Comparison
```
Compare Morgan Fingerprints, RDKit Descriptors, and ChemBERTa embeddings using identical XGBoost workflows.

Generate:
1. Model comparison table
2. RMSE comparison
3. MAE comparison
4. R² comparison
5. Statistical significance testing
6. Computational cost comparison
7. Recommendation for future solvent and DES property prediction

Save as:
Final_Descriptor_Comparison_Report.md
```

## AI Agents Used

* Exploratory Data Analysis: 

* Morgan Fingerprints:

* RDKit:

* Model Comparison: 
