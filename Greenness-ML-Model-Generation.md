# Creating a Machine Learning Model to Predict Greenness of a Solvent
_Two tracks were developed for vibe coding. Track 1 is more condensed and features fewer prompts, giving the AI agents more freedom to develop code. This track will be highly reliant on human input for fine-tuning. Track 2 features more prompts, making the AI agents follow specific instructions. Fine-tuning will be done here, but it will not be as detailed since optimization and tuning are requested in the prompts._

## Objective: 
Create a personalized model for predicting a solvent's greenness.
* Model that finds the G-score of solvents
* Provided the GSK_dataset to train the model
* Used regression model: XGBoost
* Three different models using different descriptors:
> * Morgan fingerprints
> * RDKit
> * ChemBERTa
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

## Track 1 Prompts:

### Project Architecture and Exploratory Data Analysis
```
You are an expert in cheminformatics, machine learning, and Python development.

I am developing a machine learning workflow to predict the greenness score (G-score) of solvents using the GSK solvent sustainability dataset.

Project Goal:
Develop three separate XGBoost regression models that predict solvent G-scores using different molecular representations while keeping all machine learning settings identical.

Representations to Compare:
1. Morgan Fingerprints
2. RDKit Molecular Descriptors
3. ChemBERTa Embeddings

The purpose of the project is to determine which molecular representation produces the most accurate and robust predictions while controlling for the machine learning algorithm.

Requirements:
1. Create a complete project structure.
2. Generate reproducible Python scripts.
3. Use best practices for cheminformatics workflows.
4. Create folders for:
   * data
   * descriptors
   * models
   * results
   * figures
   * notebooks
   * logs

Exploratory Data Analysis Tasks:

1. Load the GSK solvent dataset.
2. Display:
   * dataset shape
   * column names
   * missing values
   * duplicate entries
3. Summarize the target G-score distribution.
4. Create:
   * histogram of G-score
   * boxplot of G-score
   * correlation analysis where applicable
5. Identify data quality issues.
6. Produce an EDA report saved as EDA_Report.md.

Generate:
* exploratory_analysis.py
* EDA_Report.md
* all figures saved automatically

Ensure all code is production-ready and thoroughly commented.
```

### Model Construction
_First three lines of the prompt were added by suggestion after running the "Project Architecture and Exploratory Data Analysis" prompt_
```
Reorganize the figures and results folders moving the recently generated files into a folder named "EDA" so that the results and figures generated from the following models can be organized into their own respective folders.

When splitting the data for train/test sets, ensure duplicate SMILES are kept in the same split to prevent data leakage. 

Stratify by Classification to ensure all solvent families are represented in both train and test sets.
Build a complete machine learning workflow for solvent G-score prediction.

Dataset:
GSK solvent sustainability dataset.

Target Variable:
G-score

Machine Learning Model:
XGBoost Regressor

Create three independent pipelines:

Pipeline A:
Morgan Fingerprints

Pipeline B:
RDKit Molecular Descriptors

Pipeline C:
ChemBERTa Embeddings

Requirements:
1. Use identical train/test splits across all pipelines.
2. Use identical random seeds.
3. Use identical XGBoost hyperparameters initially.
4. Store each descriptor set separately.
5. Save each trained model.

Evaluation Metrics:
* RMSE
* MAE
* R²

Validation Requirements:
1. 5-fold Cross Validation
2. Out-of-Fold Predictions
3. Model Stability Analysis across multiple random seeds
4. Learning Curves
5. Residual Analysis

Outputs:

For each model generate:
* training metrics
* test metrics
* cross-validation metrics
* parity plot (actual vs predicted)
* residual plot
* feature importance plot where applicable

Save all outputs into organized folders.

Generate the following scripts:
* generate_morgan_features.py
* generate_rdkit_features.py
* generate_chemberta_features.py
* train_morgan_xgb.py
* train_rdkit_xgb.py
* train_chemberta_xgb.py

All scripts should be executable independently.
```

### Fine-Tuning and Comparison
```
Using the previously trained Morgan, RDKit, and ChemBERTa XGBoost models, perform a rigorous comparison study.

Tasks:
1. Fine-tune each XGBoost model independently using:
   * n_estimators
   * max_depth
   * learning_rate
   * subsample
   * colsample_bytree
2. Use randomized search or Bayesian optimization.
3. Compare model performance before and after optimization.

Evaluation Metrics:
* RMSE
* MAE
* R²

Validation:
* 5-fold Cross Validation
* Out-of-Fold Predictions
* Model Stability Analysis

Generate:
1. Model comparison table
2. Statistical summary table
3. Performance ranking
4. Before-vs-after tuning comparison
5. Publication-quality figures

Create:
* compare_models.py
* hyperparameter_optimization.py
* final_model_report.md

The final report should explain:
* Which descriptor representation performed best
* Which representation was most computationally efficient
* Which representation is recommended for future solvent and DES property prediction projects
* Limitations of each representation
* Future work recommendations
```

## Track 2 Prompts:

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
IMPORTANT WORKFLOW INSTRUCTIONS

Each time you encounter a dashed line ("-----------"), treat everything above that line as a single independent task.

Workflow Rules:

1. Complete ONLY the current section.
2. Do not continue beyond the next dashed line.
3. After completing the section:

   * Report what was completed.
   * Report any warnings or potential issues.
   * Report whether the task was successful.
4. If successful:

   * Stop execution.
   * Ask the user whether to continue to the next section.
5. If unsuccessful:

   * Stop execution.
   * Explain the issue.
   * Suggest fixes.
6. Never skip ahead to future sections.
7. Treat each section as an independent checkpoint.

Furthermore: 
* Do not generate placeholder code.
* Do not assume column names.
* Inspect the dataset first and use the actual column names found in the file.

----------------------------------------------------------------

TASK 1: Dataset Inspection

Load GSK_dataset.csv.

Perform an initial inspection of the dataset.

Tasks:

1. Display dataset dimensions.
2. Display column names.
3. Display data types.
4. Report missing values.
5. Report duplicate rows.
6. Print the first 10 rows.

Generate:

* dataset_inspection.py
* dataset_summary.md

Do not perform modeling.

----------------------------------------------------------------

TASK 2: Target Variable Analysis

Analyze the target variable (G-score).

Tasks:

1. Generate histogram.
2. Generate density plot.
3. Generate boxplot.
4. Calculate:

   * Mean
   * Median
   * Standard deviation
   * Min
   * Max
   * Skewness

Create a markdown report explaining the distribution.

Save plots in:
results/EDA/

----------------------------------------------------------------

TASK 3: Data Quality Assessment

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

----------------------------------------------------------------

TASK 4: Molecular Diversity Analysis

Using RDKit:

1. Convert all SMILES to molecules.
2. Calculate:

   * Molecular Weight
   * LogP
   * TPSA

Create:

* Histograms
* Pair plots
* Correlation matrix

Generate a molecular diversity report.

----------------------------------------------------------------

TASK 5: Final EDA Report

Combine all EDA analyses into a single report.

Include:

* Dataset overview
* Data quality findings
* G-score distribution
* Molecular diversity analysis
* Recommendations for machine learning

Save as:
EDA_Report_Final.md

Generate publication-quality figures.
```

### Morgan Fingerprints
```
GLOBAL WORKFLOW INSTRUCTIONS

Each time there is a dashed line, such as "-----------", that separates sections of the prompt.

Treat everything above the dashed line as a single independent task.

Workflow Rules:

1. Complete ONLY the current section.
2. Never begin the next section until the user explicitly approves continuation.
3. Do not worry about future sections.
4. After completing the section:

   * Report what was completed.
   * Report any warnings or potential issues.
   * Report whether the task was successful.
5. If successful:

   * Stop execution.
   * Ask the user if you may continue.
6. If unsuccessful:

   * Stop execution.
   * Explain the issue.
   * Suggest possible fixes.
7. If you detect any potential issue that may impact future model comparison, stop and notify the user before continuing.
8. Do not generate placeholder code.
9. Do not assume dataset column names.
10. Inspect the dataset first and use the actual column names found in the file.
11. Use reproducible workflows whenever possible.
12. Use:

    * random_state=42
    * numpy random seed 42
13. Do not fit preprocessing or feature scaling on the full dataset before train-test splitting.
14. If you have questions or require clarification, ask before proceeding.

PROJECT-SPECIFIC CONTEXT

This prompt represents a single independent descriptor pipeline.

Pipeline:
Morgan Fingerprints

This pipeline should be developed independently of all other descriptor pipelines.

Do not reference, import, modify, or assume the existence of:
- RDKit descriptor pipelines
- ChemBERTa pipelines

The purpose of this workflow is to create a standalone Morgan Fingerprint + XGBoost model that can later be compared against other descriptor pipelines.

All generated files, reports, plots, and models should remain specific to this pipeline.

FUTURE COMPARISON REQUIREMENT

The results from this Morgan Fingerprint pipeline will later be compared directly against RDKit Descriptor and ChemBERTa Embedding pipelines.

To ensure a fair comparison:

- Use identical train/test split methodology.
- Use random_state=42.
- Use identical evaluation metrics.
- Use identical validation procedures whenever possible.
- Document all preprocessing and modeling decisions.

Do not introduce methodology changes that would prevent fair comparison between descriptor pipelines.

FILE ORGANIZATION REQUIREMENTS

All generated files must be specific to the Morgan Fingerprint pipeline.

Suggested structure:

descriptors/
    Morgan_Features.csv

scripts/
    generate_morgan_features.py
    train_morgan_baseline.py

models/
    morgan_xgboost_model.pkl

results/
    Morgan/

reports/
    Morgan_Model_Report.md

Do not overwrite files from previous tasks unless explicitly instructed.

------------------------------------------------------------------------

Using the SMILES column from the GSK_dataset.csv:

Before generating fingerprints, inspect the dataset and identify the actual SMILES column. Do not assume the column name is "SMILES".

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
- Learning curve analysis

Determine whether the model appears to be:
- Underfitting
- Overfitting
- Appropriately fit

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
- colsample_bytree
- min_child_weight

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
GLOBAL WORKFLOW INSTRUCTIONS

Each time there is a dashed line, such as "-----------", that separates sections of the prompt.

Treat everything above the dashed line as a single independent task.

Workflow Rules:

1. Complete ONLY the current section.
2. Never begin the next section until the user explicitly approves continuation.
3. Do not worry about future sections.
4. After completing the section:

   * Report what was completed.
   * Report any warnings or potential issues.
   * Report whether the task was successful.
5. If successful:

   * Stop execution.
   * Ask the user if you may continue.
6. If unsuccessful:

   * Stop execution.
   * Explain the issue.
   * Suggest possible fixes.
7. If you detect any potential issue that may impact future model comparison, stop and notify the user before continuing.
8. Do not generate placeholder code.
9. Do not assume dataset column names.
10. Inspect the dataset first and use the actual column names found in the file.
11. Use reproducible workflows whenever possible.
12. Use:

    * random_state=42
    * numpy random seed 42
13. Do not fit preprocessing or feature scaling on the full dataset before train-test splitting.
14. If you have questions or require clarification, ask before proceeding.

PROJECT-SPECIFIC CONTEXT

This prompt represents a single independent descriptor pipeline.

Pipeline:
RDKit Descriptors

This pipeline should be developed independently of all other descriptor pipelines.

Do not reference, import, modify, or assume the existence of:

* Morgan Fingerprint pipelines
* ChemBERTa pipelines

The purpose of this workflow is to create a standalone RDKit Descriptor + XGBoost model that can later be compared against other descriptor pipelines.

All generated files, reports, plots, and models should remain specific to this pipeline.

FUTURE COMPARISON REQUIREMENT

The results from this RDKit Descriptor pipeline will later be compared directly against Morgan Fingerprint and ChemBERTa Embedding pipelines.

To ensure a fair comparison:

* Use identical train/test split methodology.
* Use random_state=42.
* Use identical evaluation metrics.
* Use identical validation procedures whenever possible.
* Document all preprocessing and modeling decisions.

Do not introduce methodology changes that would prevent fair comparison between descriptor pipelines.

FILE ORGANIZATION REQUIREMENTS

All generated files must be specific to the RDKit Descriptor pipeline.

Suggested structure:

descriptors/
RDKit_Features.csv

scripts/
generate_rdkit_features.py
train_rdkit_baseline.py

models/
rdkit_xgboost_model.pkl

results/
RDKit/

reports/
RDKit_Interpretability_Report.md

Do not overwrite files from previous tasks unless explicitly instructed.

------------------------------------------------------

Using the SMILES column from the GSK_dataset.csv:

Before generating descriptors, inspect the dataset and identify the actual SMILES column. Do not assume the column name is "SMILES".

Using RDKit:

Generate molecular descriptors from all solvent SMILES.

Include:

* Molecular Weight
* LogP
* TPSA
* HBD
* HBA
* Rotatable Bonds
* Ring Count

Save as:
RDKit_Features.csv

Generate:
generate_rdkit_features.py

Validate the descriptors and generate a summary report.

------------------------------------------------------

Load RDKit_Features.csv.

Train an XGBoost regression model for RDKit descriptors.

Target:
G-score

Requirements:

* 80/20 train-test split
* random_state=42

Report:

* RMSE
* MAE
* R²

Generate:
train_rdkit_baseline.py

Using the RDKit descriptor model:

Perform:

* 5-fold cross-validation
* Out-of-fold predictions
* Learning curve analysis

Determine whether the model appears to be:

* Underfitting
* Overfitting
* Appropriately fit

Calculate:

* RMSE
* MAE
* R²

Generate:

* Residual plots
* Parity plots

------------------------------------------------------

Optimize the RDKit descriptor XGBoost model.

Tune:

* n_estimators
* max_depth
* learning_rate
* subsample
* colsample_bytree
* min_child_weight

Use RandomizedSearchCV.

Save the best model.

Compare baseline and optimized models.

Analyze the optimized RDKit model.

Generate:

* Feature importance plot
* SHAP analysis

Determine which descriptors most strongly influence G-score predictions.

Create:
RDKit_Interpretability_Report.md
```

### ChemBERTa
```
GLOBAL WORKFLOW INSTRUCTIONS

Each time there is a dashed line, such as "-----------", that separates sections of the prompt.

Treat everything above the dashed line as a single independent task.

Workflow Rules:

1. Complete ONLY the current section.
2. Never begin the next section until the user explicitly approves continuation.
3. Do not worry about future sections.
4. After completing the section:

   * Report what was completed.
   * Report any warnings or potential issues.
   * Report whether the task was successful.
5. If successful:

   * Stop execution.
   * Ask the user if you may continue.
6. If unsuccessful:

   * Stop execution.
   * Explain the issue.
   * Suggest possible fixes.
7. If you detect any potential issue that may impact future model comparison, stop and notify the user before continuing.
8. Do not generate placeholder code.
9. Do not assume dataset column names.
10. Inspect the dataset first and use the actual column names found in the file.
11. Use reproducible workflows whenever possible.
12. Use:

    * random_state=42
    * numpy random seed 42
13. Do not fit preprocessing or feature scaling on the full dataset before train-test splitting.
14. If you have questions or require clarification, ask before proceeding.

PROJECT-SPECIFIC CONTEXT

This prompt represents a single independent descriptor pipeline.

Pipeline:
ChemBERTa Embeddings

This pipeline should be developed independently of all other descriptor pipelines.

Do not reference, import, modify, or assume the existence of:

* Morgan Fingerprint pipelines
* RDKit Descriptor pipelines

The purpose of this workflow is to create a standalone ChemBERTa Embedding + XGBoost model that can later be compared against other descriptor pipelines.

All generated files, reports, plots, and models should remain specific to this pipeline.

FUTURE COMPARISON REQUIREMENT

The results from this ChemBERTa Embedding pipeline will later be compared directly against Morgan Fingerprint and RDKit Descriptor pipelines.

To ensure a fair comparison:

* Use identical train/test split methodology.
* Use random_state=42.
* Use identical evaluation metrics.
* Use identical validation procedures whenever possible.
* Document all preprocessing and modeling decisions.

Do not introduce methodology changes that would prevent fair comparison between descriptor pipelines.

FILE ORGANIZATION REQUIREMENTS

All generated files must be specific to the ChemBERTa Embedding pipeline.

Suggested structure:

descriptors/
ChemBERTa_Features.csv

scripts/
generate_chemberta_embeddings.py
train_chemberta_baseline.py

models/
chemberta_xgboost_model.pkl

results/
ChemBERTa/

reports/
ChemBERTa_Model_Report.md

Do not overwrite files from previous tasks unless explicitly instructed.

--------------------------------------------------------------------

Using the SMILES column from the GSK_dataset.csv:

Before generating embeddings, inspect the dataset and identify the actual SMILES column. Do not assume the column name is "SMILES".

Using ChemBERTa:

Generate molecular embeddings from solvent SMILES.

Requirements:

* Use a pretrained ChemBERTa model
* Generate embeddings for every solvent
* Document the specific ChemBERTa model used
* Save embedding dimensionality information

Save as:
ChemBERTa_Features.csv

Generate:
generate_chemberta_embeddings.py

Validate the embeddings and generate a summary report.

--------------------------------------------------------------------

Load ChemBERTa_Features.csv.

Train an XGBoost regression model for ChemBERTa embeddings.

Target:
G-score

Requirements:

* 80/20 train-test split
* random_state=42

Report:

* RMSE
* MAE
* R²

Generate:
train_chemberta_baseline.py

Using the ChemBERTa model:

Perform:

* 5-fold cross-validation
* Out-of-fold predictions
* Learning curve analysis

Determine whether the model appears to be:

* Underfitting
* Overfitting
* Appropriately fit

Calculate:

* RMSE
* MAE
* R²

Generate:

* Residual plots
* Prediction plots

--------------------------------------------------------------------

Optimize the ChemBERTa XGBoost model.

Tune:

* n_estimators
* max_depth
* learning_rate
* subsample
* colsample_bytree
* min_child_weight

Use RandomizedSearchCV.

Save the best model.

Compare baseline and optimized performance.

Create a complete ChemBERTa model report.

Include:

* Embedding generation methodology
* ChemBERTa model information
* XGBoost architecture
* Hyperparameters
* Validation metrics
* Cross-validation results
* Advantages
* Limitations
* Recommendations for future solvent-property prediction studies

Save as:
ChemBERTa_Model_Report.md
```

### Model Comparison
```
GLOBAL WORKFLOW INSTRUCTIONS

This prompt represents the final descriptor comparison stage of the project.

The Morgan Fingerprint, RDKit Descriptor, and ChemBERTa Embedding pipelines have already been completed independently.

Do not retrain models unless necessary.

Use previously generated model outputs, reports, metrics, plots, and saved models whenever possible.

The purpose of this workflow is to determine which descriptor representation is most suitable for future solvent-property and DES-property prediction studies.

--------------------------------------------------------

Compare Morgan Fingerprints, RDKit Descriptors, and ChemBERTa Embeddings using identical XGBoost workflows.

Verify that all pipelines used:

* random_state=42
* identical train/test split methodology
* identical evaluation metrics
* identical validation procedures

If methodology differences are detected, report them before continuing.

--------------------------------------------------------

Generate a descriptor comparison study.

Include:

1. Model Comparison Table

For each descriptor representation report:

* RMSE
* MAE
* R²
* Cross-validation RMSE
* Cross-validation MAE
* Cross-validation R²

--------------------------------------------------------

2. Statistical Analysis

Perform:

* Paired statistical comparison where appropriate
* Confidence interval estimation
* Comparison of cross-validation distributions

Report whether performance differences appear meaningful or likely due to random variation.

--------------------------------------------------------

3. Computational Cost Analysis

Compare:

* Descriptor generation time
* Model training time
* Inference time
* Memory requirements
* Feature dimensionality

Determine which descriptor representation is most computationally efficient.

--------------------------------------------------------

4. Model Robustness Analysis

Compare:

* Cross-validation stability
* Variance between folds
* Evidence of overfitting
* Evidence of underfitting

Rank descriptor representations by robustness.

--------------------------------------------------------

5. Interpretability Analysis

Compare:

* Ease of interpretation
* Explainability
* Feature transparency

Discuss advantages and limitations of:

* Morgan Fingerprints
* RDKit Descriptors
* ChemBERTa Embeddings

--------------------------------------------------------

6. Final Recommendation

Determine:

* Best overall predictive performance
* Best computational efficiency
* Best interpretability
* Best balance of performance and cost

Recommend the descriptor representation that should be used for future solvent-property prediction.

Also recommend the descriptor representation that should be used for future Deep Eutectic Solvent melting-point prediction.

Provide justification using quantitative results.

--------------------------------------------------------

Generate:

* Descriptor_Comparison_Table.csv
* Descriptor_Comparison_Figures/
* Final_Descriptor_Comparison_Report.md

Include publication-quality figures and summary tables.
```

## AI Agents Used
### Track 1
* Project Architecture and Exploratory Data Analysis: Claude Sonnet 4.6 (Thinking) on Antigravity IDE for all of the prompt.

* Model Construction: Claude Sonnet 4.6 (Thinking) on Antigravity IDE for setup and implementation plan, Gemini 3.5 Flash (Medium) on Antigravity IDE for everything up to training the ChemBERTa model, Raptor mini (Preview) on VS Code for the remainder of the prompt.

* Fine-Tuning and Model Comparison: GPT-5 mini (Medium) on VS Code for all of the prompt.

### Track 2
* Exploratory Data Analysis: 

* Morgan Fingerprints:

* RDKit:

* Model Comparison: 
