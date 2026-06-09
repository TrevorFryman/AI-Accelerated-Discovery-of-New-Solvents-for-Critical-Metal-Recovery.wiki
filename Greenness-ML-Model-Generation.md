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

### Exploratory Data Analysis
```
Load the GSK solvent dataset.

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

