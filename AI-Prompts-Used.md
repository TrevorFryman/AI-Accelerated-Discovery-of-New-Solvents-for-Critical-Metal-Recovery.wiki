_This page is dedicated to the documentation of the prompts used for the generation of the simple ML models._

Multiple prompts were used to facialtate my basic understanding of how to write a ML prompt and to get an idea of what works and what doesn't. Below will include the AI that was used, the justification of why it was used, and the results that were given.

# ChatGPT

| **Model** | **Prompt** | **Use** |
|-------|---------------------|---------|
| GPT-4o mini | Could you please give me some prompt examples I could put into Antigravity IDE that would help me generate multiple ML models to predict the melting point of DESs. I have a microsoft excel comma seperated values file full of data that it can be tested on. If you need anymore information from me to help generate better prompt ideas for me please let me know before generating the prompts. | General prompt generation |
| GPT-4o mini | The name of the file is Melting_temperature_appended_35il_03082026.csv. The column names are as follows: A is Number of components, B is Type of DES, C is Component#1, D is Component#2, E is X#1 (molar fraction), F is X#2 (molar fraction), G is Tmelt, K, H is Phase diagram (Yes/No), I is Reference (DOI), J is Smiles#1, K is T#1, L is Smiles#2, and M is T#2. The name of the melting point column is Tmelt, K. There are 2007 rows in the dataset. Yes there is a SMILES string for HBA and HBD. I gave you the column letter and what is provided in that column if you could please figure that out out (your question number 5). My goal is to develop multiple simple ML models that predict the melting point of new DESs. After multiple models are developed I will attempt and train them. From there I will select the most accurate model to fully develop. Ideally by the end of the day I have a few simple, and functional, ML models I can work with. | Clarifying questions for the AI |

These prompt was used to generate general ideas for prompts I could use since I was unfamiliar with the basics of vibe coding and creating a ML model. I used all the prompts that were provided on _Antigravity IDE_ and _VS Code_ to generate my simple ML models. I was given back 8 prompts to use. 

# Antigravity IDE
| **Model** | **Prompt** | **Use** |
|-------|---------------------|---------|
| Gemini 3.5 Flash (medium) | Load the file Melting_temperature_appended_35il_03082026.csv.

Perform a complete exploratory data analysis.

Tasks:

1. Display dataset shape.
2. Display column names.
3. Report missing values.
4. Report duplicate rows.
5. Summarize all numeric columns.
6. Identify categorical columns.
7. Create histograms for numeric variables.
8. Generate a correlation matrix.
9. Report the distribution of the target variable "Tmelt, K".
10. Recommend preprocessing steps for machine learning.

Save all plots in a folder called EDA.

Generate a complete Python script named exploratory_analysis.py. | Dataset Exploration |
| Gemini 3.5 Flash (medium) | Create a Python script named linear_regression_model.py.

Dataset:
Melting_temperature_appended_35il_03082026.csv - Target: - Tmelt, K -Features:- Number of components - Type of DES - X#1 (molar fraction) - X#2 (molar fraction) - Phase diagram - T#1 - T#2 - Requirements:

1. Handle missing values.
2. Encode categorical variables.
3. Split data 80/20.
4. Train a Linear Regression model.
5. Evaluate:
   - MAE
   - RMSE
   - R²
6. Create Actual vs Predicted plot.
7. Save model as linear_regression.pkl.
8. Save results in Results/LinearRegression.

Generate a complete executable Python script. | Linear Regression Model | 
| Gemini 3.5 Flash (medium) | Create a Python script named random_forest_model.py.

Dataset:
Melting_temperature_appended_35il_03082026.csv

Target:
Tmelt, K

Requirements:

1. Automatically preprocess numeric and categorical variables.
2. Train Random Forest Regressor.
3. Use 5-fold cross validation.
4. Report:
   - MAE
   - RMSE
   - R²
5. Generate feature importance plot.
6. Generate Actual vs Predicted plot.
7. Save model as random_forest.pkl.
8. Save plots and metrics.

Make the script production-ready. | Random Forest Model |
| Gemini 3.5 Flash (medium) | Create a Python script named gradient_boosting_model.py.

Train a Gradient Boosting Regressor using the DES dataset.

Requirements:

- Use preprocessing pipeline
- Handle categorical variables
- Perform train/test split
- Calculate MAE, RMSE, R²
- Save model
- Generate prediction plots
- Generate residual plots | Gradient Boosting Model |
| Claude Sonnet 4.6 (Thinking) | Create a Python script named xgboost_model.py.

Dataset:
Melting_temperature_appended_35il_03082026.csv

Target:
Tmelt, K

Requirements:

1. Install and use XGBoost.
2. Train XGBRegressor.
3. Perform 5-fold cross-validation.
4. Optimize:
   - n_estimators
   - max_depth
   - learning_rate
5. Report:
   - MAE
   - RMSE
   - R²
6. Save model.
7. Generate feature importance plot.
8. Generate actual vs predicted plot. | XGBoost Model |
| Claude Sonnet 4.6 (Thinking) | Using RDKit, generate molecular descriptors from:

- Smiles#1
- Smiles#2

For each component calculate:

- Molecular Weight
- LogP
- TPSA
- Number of H-bond Donors
- Number of H-bond Acceptors
- Rotatable Bonds
- Ring Count

Create a new dataset where descriptors from component 1 and component 2 are appended as new features.

Save the resulting file as:

DES_RDKit_Features.csv

Generate a complete Python script named generate_descriptors.py. | RDKit Descriptor Generation |

# VS Code
| Claude Haiku 4.5 | Using DES_RDKit_Features.csv:

Create a Random Forest Regression model predicting Tmelt, K.

Use all RDKit descriptors plus:

- X#1
- X#2
- Type of DES
- Number of components
- Phase diagram

Perform:

- Cross validation
- Hyperparameter tuning
- Feature importance analysis

Report:

MAE
RMSE
R²

Save model and plots. | Description-Based Random Forest | 
| Claude Haiku 4.5 | Create a Python script called compare_models.py.

Train and compare:

1. Linear Regression
2. Random Forest
3. Gradient Boosting
4. XGBoost

Use identical train/test splits.

Calculate:

- MAE
- RMSE
- R²

Generate:

1. Comparison table
2. Bar chart of metrics
3. Ranking of models

Save all results in Results/ModelComparison.

Recommend the best model based on MAE and R². | Model Comparison Script |