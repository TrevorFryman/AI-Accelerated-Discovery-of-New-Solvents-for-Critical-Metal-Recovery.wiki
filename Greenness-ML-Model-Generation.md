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
Each time there is a dashed line, such as "-----------", that separates sections of the prompt. Please pause and complete the task above it, and then report if that task was a success. If it is successful, ask the user if you can continue to the next section of the prompt. If it was not successful, provide a summary of what the issues were and offer the user options to fix them. Do not worry about the entire prompt as a whole. Only work section by section so that the workflow remains clean and organized. If a part of the prompt is successful, but there is the possibility of any issues that come up, pause whatever section you are currently working on, and please alert the user. If you have any questions, now is the time to ask before continuing.
------------------------------------------------------------------------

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
Each time there is a dashed line, such as "-----------", that separates sections of the prompt. Please pause and complete the task above it, and then report if that task was a success. If it is successful, ask the user if you can continue to the next section of the prompt. If it was not successful, provide a summary of what the issues were and offer the user options to fix them. Do not worry about the entire prompt as a whole. Only work section by section so that the workflow remains clean and organized. If a part of the prompt is successful, but there is the possibility of any issues that come up, pause whatever section you are currently working on, and please alert the user. If you have any questions, now is the time to ask before continuing.
------------------------------------------------------------------------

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
Each time there is a dashed line, such as "-----------", that separates sections of the prompt. Please pause and complete the task above it, and then report if that task was a success. If it is successful, ask the user if you can continue to the next section of the prompt. If it was not successful, provide a summary of what the issues were and offer the user options to fix them. Do not worry about the entire prompt as a whole. Only work section by section so that the workflow remains clean and organized. If a part of the prompt is successful, but there is the possibility of any issues that come up, pause whatever section you are currently working on, and please alert the user. If you have any questions, now is the time to ask before continuing.
------------------------------------------------------------------------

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
### Track 1
* Project Architecture and Exploratory Data Analysis: Claude Sonnet 4.6 (Thinking) on Antigravity IDE for all of the prompt.

* Model Construction: Claude Sonnet 4.6 (Thinking) on Antigravity IDE for setup and implementation plan, Gemini 3.5 Flash (Medium) on Antigravity IDE for everything up to training the ChemBERTa model, Raptor mini (Preview) on VS Code for the remainder of the prompt.

* Fine-Tuning and Model Comparison: GPT-5 mini (Medium) on VS Code for all of the prompt.

### Track 2
* Exploratory Data Analysis: 

* Morgan Fingerprints:

* RDKit:

* Model Comparison: 
