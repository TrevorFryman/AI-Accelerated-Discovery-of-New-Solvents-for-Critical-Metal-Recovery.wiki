# Exploratory Analysis

```python
import os
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

def run_eda():
    # 0. Setup directories
    output_dir = os.path.join('results', 'EDA')
    os.makedirs(output_dir, exist_ok=True)
    
    # Load dataset
    csv_path = os.path.join('data', 'Melting_temperature_appended_35il_03082026.csv')
    if not os.path.exists(csv_path):
        print(f"Error: Dataset not found at {csv_path}")
        return
        
    df = pd.read_csv(csv_path)
    
    print("=" * 60)
    print("EXPLORATORY DATA ANALYSIS")
    print("=" * 60)
    
    # 1. Dataset shape
    print("\n1. Dataset Shape:")
    print(f"   Rows: {df.shape[0]}, Columns: {df.shape[1]}")
    
    # 2. Column names
    print("\n2. Column Names:")
    for col in df.columns:
        print(f"   - {col}")
        
    # 3. Missing values
    print("\n3. Missing Values:")
    missing = df.isnull().sum()
    missing_pct = (df.isnull().sum() / len(df)) * 100
    missing_df = pd.DataFrame({'Missing Values': missing, 'Percentage (%)': missing_pct})
    print(missing_df[missing_df['Missing Values'] > 0])
    if missing.sum() == 0:
        print("   No missing values detected in the dataset.")
        
    # 4. Duplicate rows
    print("\n4. Duplicate Rows:")
    duplicates = df.duplicated().sum()
    print(f"   Number of duplicate rows: {duplicates}")
    if duplicates > 0:
        print(f"   Percentage of duplicates: {(duplicates / len(df)) * 100:.2f}%")
        
    # 5. Summarize all numeric columns
    print("\n5. Summary Statistics for Numeric Columns:")
    numeric_cols = df.select_dtypes(include=[np.number]).columns.tolist()
    print(df[numeric_cols].describe().T)
    
    # 6. Identify categorical columns
    print("\n6. Categorical Columns:")
    categorical_cols = df.select_dtypes(exclude=[np.number]).columns.tolist()
    for col in categorical_cols:
        unique_vals = df[col].nunique()
        print(f"   - {col}: {unique_vals} unique values (Example: {df[col].dropna().iloc[0] if unique_vals > 0 else 'N/A'})")
        
    # 7. Create histograms for numeric variables
    print("\n7. Generating Histograms...")
    # Plot style settings
    sns.set_theme(style="whitegrid")
    
    # We will plot individual histograms and save them
    for col in numeric_cols:
        plt.figure(figsize=(8, 5))
        sns.histplot(df[col].dropna(), kde=True, color='royalblue', bins=30)
        plt.title(f'Distribution of {col}', fontsize=14, pad=15)
        plt.xlabel(col, fontsize=12)
        plt.ylabel('Count', fontsize=12)
        plt.tight_layout()
        plot_name = col.replace(',', '').replace(' ', '_').replace('#', 'num').replace('(', '').replace(')', '').replace('/', '_')
        plt.savefig(os.path.join(output_dir, f'hist_{plot_name}.png'), dpi=300)
        plt.close()
        print(f"   Saved histogram for {col} to results/EDA/hist_{plot_name}.png")
        
    # 8. Generate a correlation matrix
    print("\n8. Generating Correlation Matrix...")
    if len(numeric_cols) > 1:
        corr_matrix = df[numeric_cols].corr()
        plt.figure(figsize=(10, 8))
        # Mask for upper triangle
        mask = np.triu(np.ones_like(corr_matrix, dtype=bool))
        sns.heatmap(corr_matrix, mask=mask, annot=True, fmt=".2f", cmap="coolwarm", 
                    vmin=-1, vmax=1, square=True, linewidths=.5,
                    cbar_kws={"shrink": .8})
        plt.title('Correlation Matrix of Numeric Variables', fontsize=16, pad=20)
        plt.tight_layout()
        plt.savefig(os.path.join(output_dir, 'correlation_matrix.png'), dpi=300)
        plt.close()
        print("   Saved correlation matrix heatmap to results/EDA/correlation_matrix.png")
    else:
        print("   Not enough numeric columns for a correlation matrix.")
        
    # 9. Report the distribution of the target variable "Tmelt, K"
    target_col = "Tmelt, K"
    if target_col in df.columns:
        print(f"\n9. Target Variable '{target_col}' Distribution Details:")
        target_summary = df[target_col].describe()
        print(target_summary)
        
        # Specific plot for the target variable with QQ-plot and boxplot
        fig, axes = plt.subplots(1, 2, figsize=(14, 5))
        
        # Histplot + KDE
        sns.histplot(df[target_col].dropna(), kde=True, color='teal', bins=30, ax=axes[0])
        axes[0].set_title(f'Histogram & KDE of {target_col}', fontsize=12)
        axes[0].set_xlabel(target_col)
        
        # Boxplot
        sns.boxplot(x=df[target_col].dropna(), color='lightseagreen', ax=axes[1])
        axes[1].set_title(f'Boxplot of {target_col}', fontsize=12)
        axes[1].set_xlabel(target_col)
        
        plt.suptitle(f'Distribution Analysis of Target: {target_col}', fontsize=16, y=1.02)
        plt.tight_layout()
        plt.savefig(os.path.join(output_dir, 'target_distribution_analysis.png'), dpi=300)
        plt.close()
        print(f"   Saved detailed target distribution plot to results/EDA/target_distribution_analysis.png")
    else:
        print(f"\n9. Warning: Target variable '{target_col}' not found in dataset columns.")
        
    # 10. Recommend preprocessing steps for machine learning
    print("\n10. Preprocessing Recommendations for ML:")
    print("   [A] Feature Engineering on SMILES & Component names:")
    print("       - The Smiles columns (Smiles#1, Smiles#2) can be used to generate molecular descriptors")
    print("         (e.g., Mordred, RDKit descriptors) or molecular fingerprints (e.g., Morgan / ECFP4)")
    print("         to capture structural information of the DES components.")
    print("       - Component name columns (Component#1, Component#2) are text labels and should be dropped")
    print("         or mapped if SMILES are used.")
    print("   [B] Handling Missing/Constant Columns:")
    print("       - Drop columns that are constant or have no predictive value (e.g., 'Number of components'")
    print("         which is likely constant, or reference columns like 'Reference (DOI)').")
    print("   [C] Scaling Numeric Features:")
    print("       - The numeric descriptors and molar fractions (X#1, X#2) have different scales.")
    print("       - Use StandardScaler or MinMaxScaler on the numeric features before training ML models")
    print("         (especially for models sensitive to scale, like Ridge, SVM, Neural Networks).")
    print("   [D] Handling Multicollinearity:")
    print("       - Check correlation matrix for highly correlated descriptors and remove redundant ones.")
    print("       - Molar fractions (X#1 and X#2) sum to 1.0 (or close to it) for binary systems, meaning one is")
    # Let's check if they sum to 1
    # We will write a check in python to see if X#1 + X#2 is indeed 1.
    print("         completely redundant. Drop one of the molar fraction columns to avoid perfect collinearity.")
    print("   [E] Categorical Encoding:")
    print("       - Encode 'Phase diagram (Yes/No)' to binary (1/0) or one-hot encode categorical features if used.")
    print("       - 'Type of DES' is categorical/ordinal (numeric but represents DES type category like Type III, etc.).")
    print("         Should be verified if it should be treated as categorical or numeric.")
    
    print("\n" + "=" * 60)
    print("EDA COMPLETE. All outputs and plots are saved.")
    print("=" * 60)

if __name__ == "__main__":
    run_eda()
```

# Linear Regression

```python
import os
import pickle
import json
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import OneHotEncoder, StandardScaler
from sklearn.compose import ColumnTransformer
from sklearn.pipeline import Pipeline

def train_and_evaluate():
    # 1. Setup paths and directories
    dataset_path = os.path.join('data', 'Melting_temperature_appended_35il_03082026.csv')
    results_dir = os.path.join('results', 'LinearRegression')
    os.makedirs(results_dir, exist_ok=True)
    os.makedirs('models', exist_ok=True)
    
    # 2. Load dataset
    if not os.path.exists(dataset_path):
        raise FileNotFoundError(f"Dataset not found at {dataset_path}")
    
    print(f"Loading dataset from: {dataset_path}")
    df = pd.read_csv(dataset_path)
    
    # Target and Features
    target_col = 'Tmelt, K'
    
    # Map requested features to actual CSV column names
    feature_mapping = {
        'Number of components': 'Number of components',
        'Type of DES': 'Type of DES',
        'X#1 (molar fraction)': 'X#1 (molar fraction)',
        'X#2 (molar fraction)': 'X#2 (molar fraction)',
        'Phase diagram': 'Phase diagram (Yes/No)',
        'T#1': 'T#1',
        'T#2': 'T#2'
    }
    
    # Verify columns exist in dataframe
    for feat_name, col_name in feature_mapping.items():
        if col_name not in df.columns:
            raise KeyError(f"Required feature column '{col_name}' (for {feat_name}) not found in the dataset.")
    if target_col not in df.columns:
        raise KeyError(f"Target column '{target_col}' not found in the dataset.")
        
    # 3. Handle missing values
    # Drop rows where target is missing, as we cannot train or validate on them
    initial_len = len(df)
    df = df.dropna(subset=[target_col])
    dropped_target_rows = initial_len - len(df)
    if dropped_target_rows > 0:
        print(f"Dropped {dropped_target_rows} rows with missing target values.")
        
    X = df[list(feature_mapping.values())]
    y = df[target_col]
    
    # 4. Split data 80/20
    X_train, X_test, y_train, y_test = train_test_split(
        X, y, test_size=0.2, random_state=42
    )
    print(f"Data split completed. Train shape: {X_train.shape}, Test shape: {X_test.shape}")
    
    # Define numeric and categorical columns
    numeric_features = [
        feature_mapping['Number of components'],
        feature_mapping['X#1 (molar fraction)'],
        feature_mapping['X#2 (molar fraction)'],
        feature_mapping['T#1'],
        feature_mapping['T#2']
    ]
    categorical_features = [
        feature_mapping['Type of DES'],
        feature_mapping['Phase diagram']
    ]
    
    # 5. Build Preprocessing & Modeling Pipeline
    # Impute and scale numeric features
    numeric_transformer = Pipeline(steps=[
        ('imputer', SimpleImputer(strategy='median')),
        ('scaler', StandardScaler())
    ])
    
    # Impute and encode categorical features
    categorical_transformer = Pipeline(steps=[
        ('imputer', SimpleImputer(strategy='most_frequent')),
        ('onehot', OneHotEncoder(drop='first', handle_unknown='ignore', sparse_output=False))
    ])
    
    # Combine preprocessing steps
    preprocessor = ColumnTransformer(
        transformers=[
            ('num', numeric_transformer, numeric_features),
            ('cat', categorical_transformer, categorical_features)
        ]
    )
    
    # Full pipeline: Preprocessor + LinearRegression
    pipeline = Pipeline(steps=[
        ('preprocessor', preprocessor),
        ('regressor', LinearRegression())
    ])
    
    # 6. Train model
    print("Training Linear Regression model...")
    pipeline.fit(X_train, y_train)
    print("Model training completed successfully.")
    
    # 7. Evaluate
    y_pred = pipeline.predict(X_test)
    mae = mean_absolute_error(y_test, y_pred)
    rmse = np.sqrt(mean_squared_error(y_test, y_pred))
    r2 = r2_score(y_test, y_pred)
    
    print("\n" + "=" * 40)
    print("EVALUATION METRICS (Test Set):")
    print(f"  Mean Absolute Error (MAE):     {mae:.4f} K")
    print(f"  Root Mean Squared Error (RMSE): {rmse:.4f} K")
    print(f"  R² Score:                       {r2:.4f}")
    print("=" * 40 + "\n")
    
    # Save metrics to results directory
    metrics = {
        'MAE': float(mae),
        'RMSE': float(rmse),
        'R2': float(r2)
    }
    metrics_path = os.path.join(results_dir, 'evaluation_metrics.json')
    with open(metrics_path, 'w') as f:
        json.dump(metrics, f, indent=4)
    print(f"Saved evaluation metrics to: {metrics_path}")
    
    # 8. Create Actual vs Predicted plot
    sns.set_theme(style="whitegrid")
    plt.figure(figsize=(8, 7))
    
    # Scatter plot
    sns.scatterplot(x=y_test, y=y_pred, alpha=0.6, color='royalblue', edgecolor='w', s=60)
    
    # Perfect prediction reference line
    min_val = min(y_test.min(), y_pred.min())
    max_val = max(y_test.max(), y_pred.max())
    plt.plot([min_val, max_val], [min_val, max_val], color='firebrick', linestyle='--', linewidth=2, label='Perfect Prediction')
    
    # Customise plot design
    plt.title('Actual vs. Predicted Melting Temperature (Linear Regression)', fontsize=14, pad=15, fontweight='bold')
    plt.xlabel('Actual Tmelt (K)', fontsize=12)
    plt.ylabel('Predicted Tmelt (K)', fontsize=12)
    
    # Add textbox with metrics
    metric_text = f"MAE: {mae:.2f} K\nRMSE: {rmse:.2f} K\nR²: {r2:.4f}"
    bbox_props = dict(boxstyle="round,pad=0.5", fc="white", ec="gray", alpha=0.9)
    plt.text(0.05, 0.95, metric_text, transform=plt.gca().transAxes, fontsize=11,
             verticalalignment='top', bbox=bbox_props)
    
    plt.legend(loc='lower right', fontsize=11)
    plt.tight_layout()
    
    plot_path = os.path.join(results_dir, 'actual_vs_predicted.png')
    plt.savefig(plot_path, dpi=300)
    plt.close()
    print(f"Saved Actual vs Predicted plot to: {plot_path}")
    
    # 9. Save model pipeline
    model_path = os.path.join('models', 'linear_regression.pkl')
    with open(model_path, 'wb') as f:
        pickle.dump(pipeline, f)
    print(f"Saved serialized model pipeline to: {model_path}")
    
    print("\nWorkflow completed successfully.")

if __name__ == '__main__':
    train_and_evaluate()
```

# Random Forest

```python
import os
import pickle
import json
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.model_selection import KFold
from sklearn.ensemble import RandomForestRegressor
from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import OneHotEncoder, StandardScaler
from sklearn.compose import ColumnTransformer
from sklearn.pipeline import Pipeline
from sklearn.base import clone

def train_and_evaluate_rf():
    # 1. Setup paths and directories
    dataset_path = os.path.join('data', 'Melting_temperature_appended_35il_03082026.csv')
    results_dir = os.path.join('results', 'RandomForest')
    os.makedirs(results_dir, exist_ok=True)
    os.makedirs('models', exist_ok=True)
    
    # 2. Load dataset
    if not os.path.exists(dataset_path):
        raise FileNotFoundError(f"Dataset not found at {dataset_path}")
    
    print(f"Loading dataset from: {dataset_path}")
    df = pd.read_csv(dataset_path)
    
    # Target definition
    target_col = 'Tmelt, K'
    if target_col not in df.columns:
        raise KeyError(f"Target column '{target_col}' not found in the dataset.")
        
    # Handle missing targets (drop rows where Tmelt, K is null)
    initial_len = len(df)
    df = df.dropna(subset=[target_col])
    dropped_target_rows = initial_len - len(df)
    if dropped_target_rows > 0:
        print(f"Dropped {dropped_target_rows} rows with missing target values.")
        
    # 3. Automatic Feature Identification
    # Exclude ID, reference and structural text/SMILES columns from features
    exclude_cols = ['Component#1', 'Component#2', 'Reference (DOI)', 'Smiles#1', 'Smiles#2', target_col]
    feature_cols = [col for col in df.columns if col not in exclude_cols]
    
    X = df[feature_cols]
    y = df[target_col]
    
    # Automatically separate numeric and categorical columns
    numeric_features = X.select_dtypes(include=['number']).columns.tolist()
    categorical_features = X.select_dtypes(exclude=['number']).columns.tolist()
    
    print("\nAutomatically identified features:")
    print(f"  Numeric features:     {numeric_features}")
    print(f"  Categorical features: {categorical_features}")
    print(f"  Total features count: {len(numeric_features) + len(categorical_features)}")
    print(f"  Dataset shape:        {X.shape}\n")
    
    # 4. Setup Preprocessing Pipelines
    # Preprocessing for numerical data: median imputation and scaling
    numeric_transformer = Pipeline(steps=[
        ('imputer', SimpleImputer(strategy='median')),
        ('scaler', StandardScaler())
    ])
    
    # Preprocessing for categorical data: most frequent imputation and one-hot encoding
    categorical_transformer = Pipeline(steps=[
        ('imputer', SimpleImputer(strategy='most_frequent')),
        ('onehot', OneHotEncoder(drop='first', handle_unknown='ignore', sparse_output=False))
    ])
    
    # Combine preprocessors
    preprocessor = ColumnTransformer(
        transformers=[
            ('num', numeric_transformer, numeric_features),
            ('cat', categorical_transformer, categorical_features)
        ]
    )
    
    # Define complete pipeline with Random Forest Regressor
    pipeline = Pipeline(steps=[
        ('preprocessor', preprocessor),
        ('regressor', RandomForestRegressor(n_estimators=100, random_state=42, n_jobs=-1))
    ])
    
    # 5. 5-Fold Cross-Validation
    print("Executing 5-Fold Cross-Validation...")
    kf = KFold(n_splits=5, shuffle=True, random_state=42)
    oof_predictions = np.zeros(len(df))
    fold_metrics = []
    
    for fold, (train_idx, val_idx) in enumerate(kf.split(X, y)):
        X_train, X_val = X.iloc[train_idx], X.iloc[val_idx]
        y_train, y_val = y.iloc[train_idx], y.iloc[val_idx]
        
        # Clone the pipeline to ensure independence of folds
        fold_pipeline = clone(pipeline)
        fold_pipeline.fit(X_train, y_train)
        
        # Generate predictions on validation fold
        val_preds = fold_pipeline.predict(X_val)
        oof_predictions[val_idx] = val_preds
        
        # Calculate metrics for the current fold
        fold_mae = mean_absolute_error(y_val, val_preds)
        fold_rmse = np.sqrt(mean_squared_error(y_val, val_preds))
        fold_r2 = r2_score(y_val, val_preds)
        
        fold_metrics.append({
            'fold': fold + 1,
            'MAE': float(fold_mae),
            'RMSE': float(fold_rmse),
            'R2': float(fold_r2)
        })
        print(f"  Fold {fold + 1} - MAE: {fold_mae:.4f} K, RMSE: {fold_rmse:.4f} K, R²: {fold_r2:.4f}")
        
    # Calculate overall metrics based on out-of-fold predictions
    cv_mae = mean_absolute_error(y, oof_predictions)
    cv_rmse = np.sqrt(mean_squared_error(y, oof_predictions))
    cv_r2 = r2_score(y, oof_predictions)
    
    # Calculate mean and standard deviation across folds
    mean_mae = np.mean([f['MAE'] for f in fold_metrics])
    std_mae = np.std([f['MAE'] for f in fold_metrics])
    mean_rmse = np.mean([f['RMSE'] for f in fold_metrics])
    std_rmse = np.std([f['RMSE'] for f in fold_metrics])
    mean_r2 = np.mean([f['R2'] for f in fold_metrics])
    std_r2 = np.std([f['R2'] for f in fold_metrics])
    
    print("\n" + "=" * 55)
    print("5-FOLD CROSS-VALIDATION SUMMARY:")
    print(f"  MAE (Mean ± Std):   {mean_mae:.4f} ± {std_mae:.4f} K")
    print(f"  RMSE (Mean ± Std):  {mean_rmse:.4f} ± {std_rmse:.4f} K")
    print(f"  R² (Mean ± Std):    {mean_r2:.4f} ± {std_r2:.4f}")
    print("-" * 55)
    print("OVERALL OUT-OF-FOLD (OOF) PERFORMANCE:")
    print(f"  Overall OOF MAE:    {cv_mae:.4f} K")
    print(f"  Overall OOF RMSE:   {cv_rmse:.4f} K")
    print(f"  Overall OOF R²:     {cv_r2:.4f}")
    print("=" * 55 + "\n")
    
    # Save metrics to results directory
    metrics_summary = {
        'fold_metrics': fold_metrics,
        'cv_averages': {
            'mean_MAE': mean_mae,
            'std_MAE': std_mae,
            'mean_RMSE': mean_rmse,
            'std_RMSE': std_rmse,
            'mean_R2': mean_r2,
            'std_R2': std_r2
        },
        'overall_oof': {
            'MAE': cv_mae,
            'RMSE': cv_rmse,
            'R2': cv_r2
        }
    }
    metrics_path = os.path.join(results_dir, 'evaluation_metrics.json')
    with open(metrics_path, 'w') as f:
        json.dump(metrics_summary, f, indent=4)
    print(f"Saved evaluation metrics to: {metrics_path}")
    
    # 6. Train Final Model on Complete Dataset
    print("Training final Random Forest model on complete dataset...")
    pipeline.fit(X, y)
    print("Final model training completed successfully.")
    
    # 7. Generate Feature Importance Plot
    # Retrieve feature names out of the preprocessing ColumnTransformer
    feature_names = pipeline.named_steps['preprocessor'].get_feature_names_out()
    
    # Clean feature names (remove ColumnTransformer class prefixes: num__ and cat__)
    clean_feature_names = []
    for name in feature_names:
        if name.startswith('num__'):
            clean_feature_names.append(name[5:])
        elif name.startswith('cat__'):
            clean_feature_names.append(name[5:])
        else:
            clean_feature_names.append(name)
            
    # Retrieve feature importances from regressor
    importances = pipeline.named_steps['regressor'].feature_importances_
    
    # Create DataFrame and sort features by importance
    importance_df = pd.DataFrame({
        'Feature': clean_feature_names,
        'Importance': importances
    }).sort_values(by='Importance', ascending=False)
    
    # Generate feature importance bar plot
    sns.set_theme(style="whitegrid")
    plt.figure(figsize=(10, 6))
    sns.barplot(x='Importance', y='Feature', data=importance_df, palette='viridis', hue='Feature', legend=False)
    plt.title('Feature Importances (Random Forest Regressor)', fontsize=14, pad=15, fontweight='bold')
    plt.xlabel('Importance Value', fontsize=12)
    plt.ylabel('Feature Name', fontsize=12)
    plt.tight_layout()
    
    importance_plot_path = os.path.join(results_dir, 'feature_importance.png')
    plt.savefig(importance_plot_path, dpi=300)
    plt.close()
    print(f"Saved Feature Importance plot to: {importance_plot_path}")
    
    # 8. Create Actual vs Predicted Plot
    plt.figure(figsize=(8, 7))
    
    # Scatter plot of actual vs OOF predicted
    sns.scatterplot(x=y, y=oof_predictions, alpha=0.6, color='teal', edgecolor='w', s=60)
    
    # Perfect prediction reference line
    min_val = min(y.min(), oof_predictions.min())
    max_val = max(y.max(), oof_predictions.max())
    plt.plot([min_val, max_val], [min_val, max_val], color='firebrick', linestyle='--', linewidth=2, label='Perfect Prediction')
    
    # Customise plot design
    plt.title('Actual vs. Predicted Melting Temperature (5-Fold CV OOF)', fontsize=14, pad=15, fontweight='bold')
    plt.xlabel('Actual Tmelt (K)', fontsize=12)
    plt.ylabel('Predicted Tmelt (K)', fontsize=12)
    
    # Add textbox with metrics
    metric_text = f"OOF MAE: {cv_mae:.2f} K\nOOF RMSE: {cv_rmse:.2f} K\nOOF R²: {cv_r2:.4f}"
    bbox_props = dict(boxstyle="round,pad=0.5", fc="white", ec="gray", alpha=0.9)
    plt.text(0.05, 0.95, metric_text, transform=plt.gca().transAxes, fontsize=11,
             verticalalignment='top', bbox=bbox_props)
    
    plt.legend(loc='lower right', fontsize=11)
    plt.tight_layout()
    
    pred_plot_path = os.path.join(results_dir, 'actual_vs_predicted.png')
    plt.savefig(pred_plot_path, dpi=300)
    plt.close()
    print(f"Saved Actual vs Predicted plot to: {pred_plot_path}")
    
    # 9. Save Serialized Model Pipeline
    model_path = os.path.join('models', 'random_forest.pkl')
    with open(model_path, 'wb') as f:
        pickle.dump(pipeline, f)
    print(f"Saved serialized model pipeline to: {model_path}")
    
    print("\nWorkflow completed successfully.")

if __name__ == '__main__':
    train_and_evaluate_rf(
```

# Gradient Boosting

```python
import os
import pickle
import json
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.model_selection import train_test_split
from sklearn.ensemble import GradientBoostingRegressor
from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import OneHotEncoder, StandardScaler
from sklearn.compose import ColumnTransformer
from sklearn.pipeline import Pipeline

def train_and_evaluate_gb():
    # 1. Setup paths and directories
    dataset_path = os.path.join('data', 'Melting_temperature_appended_35il_03082026.csv')
    results_dir = os.path.join('results', 'GradientBoosting')
    os.makedirs(results_dir, exist_ok=True)
    os.makedirs('models', exist_ok=True)
    
    # 2. Load dataset
    if not os.path.exists(dataset_path):
        raise FileNotFoundError(f"Dataset not found at {dataset_path}")
    
    print(f"Loading dataset from: {dataset_path}")
    df = pd.read_csv(dataset_path)
    
    # Target definition
    target_col = 'Tmelt, K'
    if target_col not in df.columns:
        raise KeyError(f"Target column '{target_col}' not found in the dataset.")
        
    # Handle missing targets (drop rows where Tmelt, K is null)
    initial_len = len(df)
    df = df.dropna(subset=[target_col])
    dropped_target_rows = initial_len - len(df)
    if dropped_target_rows > 0:
        print(f"Dropped {dropped_target_rows} rows with missing target values.")
        
    # 3. Automatic Feature Identification
    # Exclude ID, reference and structural text/SMILES columns from features
    exclude_cols = ['Component#1', 'Component#2', 'Reference (DOI)', 'Smiles#1', 'Smiles#2', target_col]
    feature_cols = [col for col in df.columns if col not in exclude_cols]
    
    X = df[feature_cols]
    y = df[target_col]
    
    # Automatically separate numeric and categorical columns
    numeric_features = X.select_dtypes(include=['number']).columns.tolist()
    categorical_features = X.select_dtypes(exclude=['number']).columns.tolist()
    
    print("\nAutomatically identified features:")
    print(f"  Numeric features:     {numeric_features}")
    print(f"  Categorical features: {categorical_features}")
    print(f"  Total features count: {len(numeric_features) + len(categorical_features)}")
    print(f"  Dataset shape:        {X.shape}\n")
    
    # 4. Setup Preprocessing Pipelines
    # Preprocessing for numerical data: median imputation and scaling
    numeric_transformer = Pipeline(steps=[
        ('imputer', SimpleImputer(strategy='median')),
        ('scaler', StandardScaler())
    ])
    
    # Preprocessing for categorical data: most frequent imputation and one-hot encoding
    categorical_transformer = Pipeline(steps=[
        ('imputer', SimpleImputer(strategy='most_frequent')),
        ('onehot', OneHotEncoder(drop='first', handle_unknown='ignore', sparse_output=False))
    ])
    
    # Combine preprocessors
    preprocessor = ColumnTransformer(
        transformers=[
            ('num', numeric_transformer, numeric_features),
            ('cat', categorical_transformer, categorical_features)
        ]
    )
    
    # Define complete pipeline with Gradient Boosting Regressor
    pipeline = Pipeline(steps=[
        ('preprocessor', preprocessor),
        ('regressor', GradientBoostingRegressor(n_estimators=100, random_state=42))
    ])
    
    # 5. Perform Train/Test Split (80/20)
    X_train, X_test, y_train, y_test = train_test_split(
        X, y, test_size=0.2, random_state=42
    )
    print(f"Data split completed. Train shape: {X_train.shape}, Test shape: {X_test.shape}")
    
    # 6. Train model
    print("Training Gradient Boosting Regressor...")
    pipeline.fit(X_train, y_train)
    print("Model training completed successfully.")
    
    # 7. Evaluate on Test Set
    y_pred = pipeline.predict(X_test)
    mae = mean_absolute_error(y_test, y_pred)
    rmse = np.sqrt(mean_squared_error(y_test, y_pred))
    r2 = r2_score(y_test, y_pred)
    
    print("\n" + "=" * 45)
    print("EVALUATION METRICS (Test Set):")
    print(f"  Mean Absolute Error (MAE):     {mae:.4f} K")
    print(f"  Root Mean Squared Error (RMSE): {rmse:.4f} K")
    print(f"  R² Score:                       {r2:.4f}")
    print("=" * 45 + "\n")
    
    # Save metrics to results directory
    metrics_summary = {
        'test_metrics': {
            'MAE': float(mae),
            'RMSE': float(rmse),
            'R2': float(r2)
        }
    }
    metrics_path = os.path.join(results_dir, 'evaluation_metrics.json')
    with open(metrics_path, 'w') as f:
        json.dump(metrics_summary, f, indent=4)
    print(f"Saved evaluation metrics to: {metrics_path}")
    
    # 8. Create Actual vs Predicted Plot
    sns.set_theme(style="whitegrid")
    plt.figure(figsize=(8, 7))
    
    # Scatter plot
    sns.scatterplot(x=y_test, y=y_pred, alpha=0.6, color='darkviolet', edgecolor='w', s=60)
    
    # Perfect prediction reference line
    min_val = min(y_test.min(), y_pred.min())
    max_val = max(y_test.max(), y_pred.max())
    plt.plot([min_val, max_val], [min_val, max_val], color='firebrick', linestyle='--', linewidth=2, label='Perfect Prediction')
    
    # Customise plot design
    plt.title('Actual vs. Predicted Melting Temperature (Gradient Boosting)', fontsize=14, pad=15, fontweight='bold')
    plt.xlabel('Actual Tmelt (K)', fontsize=12)
    plt.ylabel('Predicted Tmelt (K)', fontsize=12)
    
    # Add textbox with metrics
    metric_text = f"MAE: {mae:.2f} K\nRMSE: {rmse:.2f} K\nR²: {r2:.4f}"
    bbox_props = dict(boxstyle="round,pad=0.5", fc="white", ec="gray", alpha=0.9)
    plt.text(0.05, 0.95, metric_text, transform=plt.gca().transAxes, fontsize=11,
             verticalalignment='top', bbox=bbox_props)
    
    plt.legend(loc='lower right', fontsize=11)
    plt.tight_layout()
    
    pred_plot_path = os.path.join(results_dir, 'actual_vs_predicted.png')
    plt.savefig(pred_plot_path, dpi=300)
    plt.close()
    print(f"Saved Actual vs Predicted plot to: {pred_plot_path}")
    
    # 9. Create Residual Plot (Residuals vs Predicted)
    residuals = y_test - y_pred
    plt.figure(figsize=(8, 6))
    
    # Scatter plot of residuals
    sns.scatterplot(x=y_pred, y=residuals, alpha=0.6, color='mediumorchid', edgecolor='w', s=60)
    
    # Zero line
    plt.axhline(y=0, color='firebrick', linestyle='--', linewidth=2, label='Zero Residual')
    
    # Customise plot design
    plt.title('Residuals vs. Predicted Melting Temperature (Gradient Boosting)', fontsize=14, pad=15, fontweight='bold')
    plt.xlabel('Predicted Tmelt (K)', fontsize=12)
    plt.ylabel('Residuals (K)', fontsize=12)
    plt.legend(loc='upper right', fontsize=11)
    plt.tight_layout()
    
    residual_plot_path = os.path.join(results_dir, 'residual_plot.png')
    plt.savefig(residual_plot_path, dpi=300)
    plt.close()
    print(f"Saved Residual plot to: {residual_plot_path}")
    
    # 10. Save Serialized Model Pipeline
    model_path = os.path.join('models', 'gradient_boosting.pkl')
    with open(model_path, 'wb') as f:
        pickle.dump(pipeline, f)
    print(f"Saved serialized model pipeline to: {model_path}")
    
    print("\nWorkflow completed successfully.")

if __name__ == '__main__':
    train_and_evaluate_gb()
```

# XGBoost

```python
import os
import pickle
import json
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.model_selection import train_test_split, GridSearchCV
from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import OneHotEncoder, StandardScaler
from sklearn.compose import ColumnTransformer
from sklearn.pipeline import Pipeline
from xgboost import XGBRegressor

def train_and_evaluate_xgb():
    # 1. Setup paths and directories
    dataset_path = os.path.join('data', 'Melting_temperature_appended_35il_03082026.csv')
    results_dir = os.path.join('results', 'XGBoost')
    os.makedirs(results_dir, exist_ok=True)
    os.makedirs('models', exist_ok=True)

    # 2. Load dataset
    if not os.path.exists(dataset_path):
        raise FileNotFoundError(f"Dataset not found at {dataset_path}")

    print(f"Loading dataset from: {dataset_path}")
    df = pd.read_csv(dataset_path)

    # Target definition
    target_col = 'Tmelt, K'
    if target_col not in df.columns:
        raise KeyError(f"Target column '{target_col}' not found in the dataset.")

    # Handle missing targets
    initial_len = len(df)
    df = df.dropna(subset=[target_col])
    dropped = initial_len - len(df)
    if dropped > 0:
        print(f"Dropped {dropped} rows with missing target values.")

    # 3. Automatic Feature Identification
    # Exclude ID, reference and structural text/SMILES columns from features
    exclude_cols = [
        'Component#1', 'Component#2', 'Reference (DOI)',
        'Smiles#1', 'Smiles#2', target_col
    ]
    feature_cols = [col for col in df.columns if col not in exclude_cols]

    X = df[feature_cols]
    y = df[target_col]

    numeric_features = X.select_dtypes(include=['number']).columns.tolist()
    categorical_features = X.select_dtypes(exclude=['number']).columns.tolist()

    print("\nAutomatically identified features:")
    print(f"  Numeric features:     {numeric_features}")
    print(f"  Categorical features: {categorical_features}")
    print(f"  Total features count: {len(numeric_features) + len(categorical_features)}")
    print(f"  Dataset shape:        {X.shape}\n")

    # 4. Setup Preprocessing Pipelines
    numeric_transformer = Pipeline(steps=[
        ('imputer', SimpleImputer(strategy='median')),
        ('scaler', StandardScaler())
    ])

    categorical_transformer = Pipeline(steps=[
        ('imputer', SimpleImputer(strategy='most_frequent')),
        ('onehot', OneHotEncoder(drop='first', handle_unknown='ignore', sparse_output=False))
    ])

    preprocessor = ColumnTransformer(
        transformers=[
            ('num', numeric_transformer, numeric_features),
            ('cat', categorical_transformer, categorical_features)
        ]
    )

    # Full pipeline
    pipeline = Pipeline(steps=[
        ('preprocessor', preprocessor),
        ('regressor', XGBRegressor(
            objective='reg:squarederror',
            random_state=42,
            n_jobs=-1,
            verbosity=0
        ))
    ])

    # 5. Perform 80/20 Train/Test Split
    X_train, X_test, y_train, y_test = train_test_split(
        X, y, test_size=0.2, random_state=42
    )
    print(f"Data split completed. Train: {X_train.shape}, Test: {X_test.shape}")

    # 6. Hyperparameter Optimization via 5-Fold GridSearchCV
    param_grid = {
        'regressor__n_estimators': [100, 200],
        'regressor__max_depth': [4, 6, 8],
        'regressor__learning_rate': [0.05, 0.1, 0.2]
    }

    print(f"\nStarting 5-Fold GridSearchCV over {2 * 3 * 3} parameter combinations...")
    grid_search = GridSearchCV(
        estimator=pipeline,
        param_grid=param_grid,
        cv=5,
        scoring='neg_root_mean_squared_error',
        n_jobs=-1,
        verbose=1
    )
    grid_search.fit(X_train, y_train)

    best_params = grid_search.best_params_
    best_cv_rmse = -grid_search.best_score_

    print("\n" + "=" * 50)
    print("BEST HYPERPARAMETERS (5-Fold CV):")
    for param, value in best_params.items():
        clean_param = param.replace('regressor__', '')
        print(f"  {clean_param}: {value}")
    print(f"  Best CV RMSE: {best_cv_rmse:.4f} K")
    print("=" * 50 + "\n")

    # 7. Evaluate Best Model on Test Set
    best_pipeline = grid_search.best_estimator_
    y_pred = best_pipeline.predict(X_test)

    mae = mean_absolute_error(y_test, y_pred)
    rmse = np.sqrt(mean_squared_error(y_test, y_pred))
    r2 = r2_score(y_test, y_pred)

    print("EVALUATION METRICS (Test Set):")
    print(f"  Mean Absolute Error (MAE):      {mae:.4f} K")
    print(f"  Root Mean Squared Error (RMSE): {rmse:.4f} K")
    print(f"  R² Score:                       {r2:.4f}")
    print("=" * 50 + "\n")

    # Save metrics and best parameters to JSON
    metrics_summary = {
        'best_hyperparameters': {
            k.replace('regressor__', ''): v for k, v in best_params.items()
        },
        'cv_best_rmse': float(best_cv_rmse),
        'test_metrics': {
            'MAE': float(mae),
            'RMSE': float(rmse),
            'R2': float(r2)
        }
    }
    metrics_path = os.path.join(results_dir, 'evaluation_metrics.json')
    with open(metrics_path, 'w') as f:
        json.dump(metrics_summary, f, indent=4)
    print(f"Saved evaluation metrics to: {metrics_path}")

    # 8. Feature Importance Plot
    # Retrieve feature names from the best pipeline's preprocessor
    feature_names = best_pipeline.named_steps['preprocessor'].get_feature_names_out()
    clean_feature_names = []
    for name in feature_names:
        if name.startswith('num__'):
            clean_feature_names.append(name[5:])
        elif name.startswith('cat__'):
            clean_feature_names.append(name[5:])
        else:
            clean_feature_names.append(name)

    importances = best_pipeline.named_steps['regressor'].feature_importances_

    importance_df = pd.DataFrame({
        'Feature': clean_feature_names,
        'Importance': importances
    }).sort_values(by='Importance', ascending=False)

    sns.set_theme(style="whitegrid")
    plt.figure(figsize=(10, 6))
    sns.barplot(
        x='Importance', y='Feature',
        data=importance_df,
        palette='plasma',
        hue='Feature',
        legend=False
    )
    plt.title('Feature Importances (XGBoost Regressor)', fontsize=14, pad=15, fontweight='bold')
    plt.xlabel('Importance Value (gain)', fontsize=12)
    plt.ylabel('Feature Name', fontsize=12)
    plt.tight_layout()

    importance_plot_path = os.path.join(results_dir, 'feature_importance.png')
    plt.savefig(importance_plot_path, dpi=300)
    plt.close()
    print(f"Saved Feature Importance plot to: {importance_plot_path}")

    # 9. Actual vs Predicted Plot
    plt.figure(figsize=(8, 7))
    sns.scatterplot(x=y_test, y=y_pred, alpha=0.6, color='darkorange', edgecolor='w', s=60)

    min_val = min(y_test.min(), y_pred.min())
    max_val = max(y_test.max(), y_pred.max())
    plt.plot(
        [min_val, max_val], [min_val, max_val],
        color='firebrick', linestyle='--', linewidth=2, label='Perfect Prediction'
    )

    plt.title('Actual vs. Predicted Melting Temperature (XGBoost)', fontsize=14, pad=15, fontweight='bold')
    plt.xlabel('Actual Tmelt (K)', fontsize=12)
    plt.ylabel('Predicted Tmelt (K)', fontsize=12)

    metric_text = f"MAE: {mae:.2f} K\nRMSE: {rmse:.2f} K\nR²: {r2:.4f}"
    bbox_props = dict(boxstyle="round,pad=0.5", fc="white", ec="gray", alpha=0.9)
    plt.text(
        0.05, 0.95, metric_text,
        transform=plt.gca().transAxes, fontsize=11,
        verticalalignment='top', bbox=bbox_props
    )

    plt.legend(loc='lower right', fontsize=11)
    plt.tight_layout()

    pred_plot_path = os.path.join(results_dir, 'actual_vs_predicted.png')
    plt.savefig(pred_plot_path, dpi=300)
    plt.close()
    print(f"Saved Actual vs Predicted plot to: {pred_plot_path}")

    # 10. Save Best Model Pipeline
    model_path = os.path.join('models', 'xgboost.pkl')
    with open(model_path, 'wb') as f:
        pickle.dump(best_pipeline, f)
    print(f"Saved serialized model pipeline to: {model_path}")

    print("\nWorkflow completed successfully.")

if __name__ == '__main__':
    train_and_evaluate_xgb()
```

# RDKit Descriptor Generation

```python
import os
import pandas as pd
import numpy as np
from rdkit import Chem
from rdkit.Chem import Descriptors, rdMolDescriptors

# Suppress RDKit warnings for invalid SMILES
from rdkit import RDLogger
RDLogger.DisableLog('rdApp.*')

# ---------------------------------------------------------------------------
# Descriptor Configuration
# ---------------------------------------------------------------------------
DESCRIPTOR_MAP = {
    'MolWt':       lambda mol: Descriptors.MolWt(mol),
    'LogP':        lambda mol: Descriptors.MolLogP(mol),
    'TPSA':        lambda mol: Descriptors.TPSA(mol),
    'HBD':         lambda mol: rdMolDescriptors.CalcNumHBD(mol),
    'HBA':         lambda mol: rdMolDescriptors.CalcNumHBA(mol),
    'RotBonds':    lambda mol: rdMolDescriptors.CalcNumRotatableBonds(mol),
    'RingCount':   lambda mol: rdMolDescriptors.CalcNumRings(mol),
}

def compute_descriptors(smiles: str) -> dict:
    """
    Compute RDKit molecular descriptors from a SMILES string.

    Parameters
    ----------
    smiles : str
        A valid (or potentially invalid) SMILES string.

    Returns
    -------
    dict
        Dictionary of descriptor name -> float value.
        All values are NaN if the SMILES cannot be parsed.
    """
    nan_result = {name: np.nan for name in DESCRIPTOR_MAP}
    
    if not isinstance(smiles, str) or smiles.strip() == '':
        return nan_result
    
    mol = Chem.MolFromSmiles(smiles)
    if mol is None:
        return nan_result
    
    result = {}
    for name, func in DESCRIPTOR_MAP.items():
        try:
            result[name] = func(mol)
        except Exception:
            result[name] = np.nan
    return result


def generate_descriptors():
    # 1. Setup paths and directories
    dataset_path = os.path.join('data', 'Melting_temperature_appended_35il_03082026.csv')
    results_dir = os.path.join('results', 'RDKit_DescriptorGeneration')
    output_path = os.path.join(results_dir, 'DES_RDKit_Features.csv')
    os.makedirs(results_dir, exist_ok=True)

    # 2. Load dataset
    if not os.path.exists(dataset_path):
        raise FileNotFoundError(f"Dataset not found at: {dataset_path}")

    print(f"Loading dataset from: {dataset_path}")
    df = pd.read_csv(dataset_path)
    print(f"Dataset shape: {df.shape}  ({len(df)} rows, {len(df.columns)} columns)\n")

    # Verify required SMILES columns are present
    for col in ['Smiles#1', 'Smiles#2']:
        if col not in df.columns:
            raise KeyError(f"Required column '{col}' not found in dataset.")

    # 3. Compute descriptors for Component 1 (Smiles#1)
    print("Computing descriptors for Component 1 (Smiles#1)...")
    c1_records = df['Smiles#1'].apply(compute_descriptors)
    c1_df = pd.DataFrame(c1_records.tolist()).add_prefix('C1_')

    c1_failed = c1_df['C1_MolWt'].isna().sum()
    if c1_failed > 0:
        print(f"  [WARNING] {c1_failed} SMILES in Smiles#1 could not be parsed -> set to NaN.")
    else:
        print(f"  All {len(df)} Smiles#1 entries parsed successfully.")

    # 4. Compute descriptors for Component 2 (Smiles#2)
    print("\nComputing descriptors for Component 2 (Smiles#2)...")
    c2_records = df['Smiles#2'].apply(compute_descriptors)
    c2_df = pd.DataFrame(c2_records.tolist()).add_prefix('C2_')

    c2_failed = c2_df['C2_MolWt'].isna().sum()
    if c2_failed > 0:
        print(f"  [WARNING] {c2_failed} SMILES in Smiles#2 could not be parsed -> set to NaN.")
    else:
        print(f"  All {len(df)} Smiles#2 entries parsed successfully.")

    # 5. Assemble enriched dataset
    df_enriched = pd.concat([df, c1_df, c2_df], axis=1)

    new_cols = list(c1_df.columns) + list(c2_df.columns)
    print(f"\nNew descriptor columns added ({len(new_cols)} total):")
    for col in new_cols:
        print(f"  - {col}")

    # 6. Report descriptor statistics
    print("\n" + "=" * 55)
    print("DESCRIPTOR SUMMARY STATISTICS:")
    print("=" * 55)
    print(df_enriched[new_cols].describe().T.to_string())

    null_counts = df_enriched[new_cols].isnull().sum()
    if null_counts.any():
        print("\nNull counts per descriptor column:")
        print(null_counts[null_counts > 0].to_string())
    else:
        print("\nNo null values in any descriptor column.")

    # 7. Save enriched dataset
    df_enriched.to_csv(output_path, index=False)
    print(f"\n{'=' * 55}")
    print(f"Enriched dataset saved to: {output_path}")
    print(f"Final dataset shape: {df_enriched.shape}  "
          f"({len(df_enriched)} rows, {len(df_enriched.columns)} columns)")
    print(f"{'=' * 55}")
    print("\nWorkflow completed successfully.")


if __name__ == '__main__':
    generate_descriptors()
```

# Descriptor-Based Random Forest

```python
import os
import pickle
import json
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.model_selection import KFold, GridSearchCV
from sklearn.ensemble import RandomForestRegressor
from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import OneHotEncoder, StandardScaler
from sklearn.compose import ColumnTransformer
from sklearn.pipeline import Pipeline
from sklearn.base import clone

def train_and_evaluate_descriptor_based_rf():
    # 1. Setup paths and directories
    dataset_path = os.path.join('data', 'RDKitDescriptorGeneration', 'DES_RDKit_Features.csv')
    results_dir = os.path.join('results', 'DescriptorBasedRandomForest')
    os.makedirs(results_dir, exist_ok=True)
    os.makedirs('models', exist_ok=True)
    
    # 2. Load dataset
    if not os.path.exists(dataset_path):
        raise FileNotFoundError(f"Dataset not found at {dataset_path}")
    
    print(f"Loading dataset from: {dataset_path}")
    df = pd.read_csv(dataset_path)
    
    # Target definition
    target_col = 'Tmelt, K'
    if target_col not in df.columns:
        raise KeyError(f"Target column '{target_col}' not found in the dataset.")
        
    # Handle missing targets (drop rows where Tmelt, K is null)
    initial_len = len(df)
    df = df.dropna(subset=[target_col])
    dropped_target_rows = initial_len - len(df)
    if dropped_target_rows > 0:
        print(f"Dropped {dropped_target_rows} rows with missing target values.")
    
    # 3. Feature Selection
    # Exclude ID, reference and structural text/SMILES columns from features
    exclude_cols = ['Component#1', 'Component#2', 'Reference (DOI)', 'Smiles#1', 'Smiles#2', target_col]
    
    # Define feature columns: all RDKit descriptors + specified additional features
    rdkit_descriptors = [
        'C1_MolWt', 'C1_LogP', 'C1_TPSA', 'C1_HBD', 'C1_HBA', 'C1_RotBonds', 'C1_RingCount',
        'C2_MolWt', 'C2_LogP', 'C2_TPSA', 'C2_HBD', 'C2_HBA', 'C2_RotBonds', 'C2_RingCount'
    ]
    
    additional_features = [
        'X#1 (molar fraction)', 'X#2 (molar fraction)',
        'Type of DES', 'Number of components', 'Phase diagram (Yes/No)'
    ]
    
    feature_cols = rdkit_descriptors + additional_features
    
    # Verify all feature columns exist in the dataset
    missing_cols = [col for col in feature_cols if col not in df.columns]
    if missing_cols:
        raise KeyError(f"Missing feature columns in dataset: {missing_cols}")
    
    X = df[feature_cols]
    y = df[target_col]
    
    # Automatically separate numeric and categorical columns
    numeric_features = X.select_dtypes(include=['number']).columns.tolist()
    categorical_features = X.select_dtypes(exclude=['number']).columns.tolist()
    
    print("\nAutomatically identified features:")
    print(f"  RDKit Descriptors: {rdkit_descriptors}")
    print(f"  Additional Features: {additional_features}")
    print(f"  Numeric features:     {numeric_features}")
    print(f"  Categorical features: {categorical_features}")
    print(f"  Total features count: {len(numeric_features) + len(categorical_features)}")
    print(f"  Dataset shape:        {X.shape}\n")
    
    # 4. Setup Preprocessing Pipelines
    # Preprocessing for numerical data: median imputation and scaling
    numeric_transformer = Pipeline(steps=[
        ('imputer', SimpleImputer(strategy='median')),
        ('scaler', StandardScaler())
    ])
    
    # Preprocessing for categorical data: most frequent imputation and one-hot encoding
    categorical_transformer = Pipeline(steps=[
        ('imputer', SimpleImputer(strategy='most_frequent')),
        ('onehot', OneHotEncoder(drop='first', handle_unknown='ignore', sparse_output=False))
    ])
    
    # Combine preprocessors
    preprocessor = ColumnTransformer(
        transformers=[
            ('num', numeric_transformer, numeric_features),
            ('cat', categorical_transformer, categorical_features)
        ]
    )
    
    # Define complete pipeline with Random Forest Regressor
    pipeline = Pipeline(steps=[
        ('preprocessor', preprocessor),
        ('regressor', RandomForestRegressor(random_state=42, n_jobs=-1))
    ])
    
    # 5. Hyperparameter Tuning via GridSearchCV
    print("Performing Hyperparameter Tuning with GridSearchCV...")
    param_grid = {
        'regressor__n_estimators': [100, 200],
        'regressor__max_depth': [10, 15, 20],
        'regressor__min_samples_split': [2, 5],
        'regressor__min_samples_leaf': [1, 2]
    }
    
    grid_search = GridSearchCV(
        pipeline,
        param_grid,
        cv=5,
        scoring='r2',
        n_jobs=-1,
        verbose=2
    )
    
    grid_search.fit(X, y)
    best_pipeline = grid_search.best_estimator_
    
    print(f"\nBest Hyperparameters: {grid_search.best_params_}")
    print(f"Best CV R² Score: {grid_search.best_score_:.4f}\n")
    
    # 6. 5-Fold Cross-Validation with Best Hyperparameters
    print("Executing 5-Fold Cross-Validation with best hyperparameters...")
    kf = KFold(n_splits=5, shuffle=True, random_state=42)
    oof_predictions = np.zeros(len(df))
    fold_metrics = []
    
    for fold, (train_idx, val_idx) in enumerate(kf.split(X, y)):
        X_train, X_val = X.iloc[train_idx], X.iloc[val_idx]
        y_train, y_val = y.iloc[train_idx], y.iloc[val_idx]
        
        # Clone the best pipeline to ensure independence of folds
        fold_pipeline = clone(best_pipeline)
        fold_pipeline.fit(X_train, y_train)
        
        # Generate predictions on validation fold
        val_preds = fold_pipeline.predict(X_val)
        oof_predictions[val_idx] = val_preds
        
        # Calculate metrics for the current fold
        fold_mae = mean_absolute_error(y_val, val_preds)
        fold_rmse = np.sqrt(mean_squared_error(y_val, val_preds))
        fold_r2 = r2_score(y_val, val_preds)
        
        fold_metrics.append({
            'fold': fold + 1,
            'MAE': float(fold_mae),
            'RMSE': float(fold_rmse),
            'R2': float(fold_r2)
        })
        print(f"  Fold {fold + 1} - MAE: {fold_mae:.4f} K, RMSE: {fold_rmse:.4f} K, R²: {fold_r2:.4f}")
        
    # Calculate overall metrics based on out-of-fold predictions
    cv_mae = mean_absolute_error(y, oof_predictions)
    cv_rmse = np.sqrt(mean_squared_error(y, oof_predictions))
    cv_r2 = r2_score(y, oof_predictions)
    
    # Calculate mean and standard deviation across folds
    mean_mae = np.mean([f['MAE'] for f in fold_metrics])
    std_mae = np.std([f['MAE'] for f in fold_metrics])
    mean_rmse = np.mean([f['RMSE'] for f in fold_metrics])
    std_rmse = np.std([f['RMSE'] for f in fold_metrics])
    mean_r2 = np.mean([f['R2'] for f in fold_metrics])
    std_r2 = np.std([f['R2'] for f in fold_metrics])
    
    print("\n" + "=" * 55)
    print("5-FOLD CROSS-VALIDATION SUMMARY:")
    print(f"  MAE (Mean ± Std):   {mean_mae:.4f} ± {std_mae:.4f} K")
    print(f"  RMSE (Mean ± Std):  {mean_rmse:.4f} ± {std_rmse:.4f} K")
    print(f"  R² (Mean ± Std):    {mean_r2:.4f} ± {std_r2:.4f}")
    print("-" * 55)
    print("OVERALL OUT-OF-FOLD (OOF) PERFORMANCE:")
    print(f"  Overall OOF MAE:    {cv_mae:.4f} K")
    print(f"  Overall OOF RMSE:   {cv_rmse:.4f} K")
    print(f"  Overall OOF R²:     {cv_r2:.4f}")
    print("=" * 55 + "\n")
    
    # Save metrics to results directory
    metrics_summary = {
        'best_hyperparameters': {str(k): v for k, v in grid_search.best_params_.items()},
        'best_cv_r2_score': float(grid_search.best_score_),
        'fold_metrics': fold_metrics,
        'cv_averages': {
            'mean_MAE': mean_mae,
            'std_MAE': std_mae,
            'mean_RMSE': mean_rmse,
            'std_RMSE': std_rmse,
            'mean_R2': mean_r2,
            'std_R2': std_r2
        },
        'overall_oof': {
            'MAE': cv_mae,
            'RMSE': cv_rmse,
            'R2': cv_r2
        }
    }
    metrics_path = os.path.join(results_dir, 'evaluation_metrics.json')
    with open(metrics_path, 'w') as f:
        json.dump(metrics_summary, f, indent=4)
    print(f"Saved evaluation metrics to: {metrics_path}")
    
    # 7. Train Final Model on Complete Dataset
    print("Training final Descriptor-Based Random Forest model on complete dataset...")
    best_pipeline.fit(X, y)
    print("Final model training completed successfully.")
    
    # 8. Generate Feature Importance Plot
    # Retrieve feature names out of the preprocessing ColumnTransformer
    feature_names = best_pipeline.named_steps['preprocessor'].get_feature_names_out()
    
    # Clean feature names (remove ColumnTransformer class prefixes: num__ and cat__)
    clean_feature_names = []
    for name in feature_names:
        if name.startswith('num__'):
            clean_feature_names.append(name[5:])
        elif name.startswith('cat__'):
            clean_feature_names.append(name[5:])
        else:
            clean_feature_names.append(name)
            
    # Retrieve feature importances from regressor
    importances = best_pipeline.named_steps['regressor'].feature_importances_
    
    # Create DataFrame and sort features by importance
    importance_df = pd.DataFrame({
        'Feature': clean_feature_names,
        'Importance': importances
    }).sort_values(by='Importance', ascending=False)
    
    # Generate feature importance bar plot
    sns.set_theme(style="whitegrid")
    plt.figure(figsize=(10, 8))
    sns.barplot(x='Importance', y='Feature', data=importance_df, palette='viridis', hue='Feature', legend=False)
    plt.title('Feature Importances (Descriptor-Based Random Forest Regressor)', fontsize=14, pad=15, fontweight='bold')
    plt.xlabel('Importance Value', fontsize=12)
    plt.ylabel('Feature Name', fontsize=12)
    plt.tight_layout()
    
    importance_plot_path = os.path.join(results_dir, 'feature_importance.png')
    plt.savefig(importance_plot_path, dpi=300)
    plt.close()
    print(f"Saved Feature Importance plot to: {importance_plot_path}")
    
    # 9. Create Actual vs Predicted Plot
    plt.figure(figsize=(8, 7))
    
    # Scatter plot of actual vs OOF predicted
    sns.scatterplot(x=y, y=oof_predictions, alpha=0.6, color='steelblue', edgecolor='w', s=60)
    
    # Perfect prediction reference line
    min_val = min(y.min(), oof_predictions.min())
    max_val = max(y.max(), oof_predictions.max())
    plt.plot([min_val, max_val], [min_val, max_val], color='firebrick', linestyle='--', linewidth=2, label='Perfect Prediction')
    
    # Customise plot design
    plt.title('Actual vs. Predicted Melting Temperature (5-Fold CV OOF)\nDescriptor-Based Random Forest', 
              fontsize=14, pad=15, fontweight='bold')
    plt.xlabel('Actual Tmelt (K)', fontsize=12)
    plt.ylabel('Predicted Tmelt (K)', fontsize=12)
    
    # Add textbox with metrics
    metric_text = f"OOF MAE: {cv_mae:.2f} K\nOOF RMSE: {cv_rmse:.2f} K\nOOF R²: {cv_r2:.4f}"
    bbox_props = dict(boxstyle="round,pad=0.5", fc="white", ec="gray", alpha=0.9)
    plt.text(0.05, 0.95, metric_text, transform=plt.gca().transAxes, fontsize=11,
             verticalalignment='top', bbox=bbox_props)
    
    plt.legend(loc='lower right', fontsize=11)
    plt.tight_layout()
    
    pred_plot_path = os.path.join(results_dir, 'actual_vs_predicted.png')
    plt.savefig(pred_plot_path, dpi=300)
    plt.close()
    print(f"Saved Actual vs Predicted plot to: {pred_plot_path}")
    
    # 10. Save Serialized Model Pipeline
    model_path = os.path.join('models', 'descriptor_based_random_forest.pkl')
    with open(model_path, 'wb') as f:
        pickle.dump(best_pipeline, f)
    print(f"Saved serialized model pipeline to: {model_path}")
    
    # 11. Save top feature importances to CSV
    importance_csv_path = os.path.join(results_dir, 'feature_importances.csv')
    importance_df.to_csv(importance_csv_path, index=False)
    print(f"Saved feature importances to: {importance_csv_path}")
    
    print("\nWorkflow completed successfully.")

if __name__ == '__main__':
    train_and_evaluate_descriptor_based_rf()
```

# Model Comparison Script

```python
import os
import json
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.ensemble import RandomForestRegressor, GradientBoostingRegressor
from xgboost import XGBRegressor
from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import OneHotEncoder, StandardScaler
from sklearn.compose import ColumnTransformer
from sklearn.pipeline import Pipeline

def train_and_compare_models():
    # 1. Setup paths and directories
    dataset_path = os.path.join('data', 'RDKitDescriptorGeneration', 'DES_RDKit_Features.csv')
    results_dir = os.path.join('results', 'ModelComparison')
    os.makedirs(results_dir, exist_ok=True)
    os.makedirs('models', exist_ok=True)
    
    # 2. Load dataset
    if not os.path.exists(dataset_path):
        raise FileNotFoundError(f"Dataset not found at {dataset_path}")
    
    print(f"Loading dataset from: {dataset_path}")
    df = pd.read_csv(dataset_path)
    
    # Target definition
    target_col = 'Tmelt, K'
    if target_col not in df.columns:
        raise KeyError(f"Target column '{target_col}' not found in the dataset.")
        
    # Handle missing targets
    initial_len = len(df)
    df = df.dropna(subset=[target_col])
    dropped_target_rows = initial_len - len(df)
    if dropped_target_rows > 0:
        print(f"Dropped {dropped_target_rows} rows with missing target values.")
    
    # 3. Feature Selection
    exclude_cols = ['Component#1', 'Component#2', 'Reference (DOI)', 'Smiles#1', 'Smiles#2', target_col]
    feature_cols = [col for col in df.columns if col not in exclude_cols]
    
    X = df[feature_cols]
    y = df[target_col]
    
    # Automatically separate numeric and categorical columns
    numeric_features = X.select_dtypes(include=['number']).columns.tolist()
    categorical_features = X.select_dtypes(exclude=['number']).columns.tolist()
    
    print(f"\nDataset Summary:")
    print(f"  Total features: {len(feature_cols)}")
    print(f"  Numeric features: {len(numeric_features)}")
    print(f"  Categorical features: {len(categorical_features)}")
    print(f"  Dataset shape: {X.shape}\n")
    
    # 4. Train/Test Split (80/20) - Identical for all models
    print("Creating train/test split (80/20)...")
    X_train, X_test, y_train, y_test = train_test_split(
        X, y, test_size=0.2, random_state=42
    )
    
    print(f"  Train set size: {len(X_train)} samples")
    print(f"  Test set size: {len(X_test)} samples\n")
    
    # 5. Setup Preprocessing Pipeline
    numeric_transformer = Pipeline(steps=[
        ('imputer', SimpleImputer(strategy='median')),
        ('scaler', StandardScaler())
    ])
    
    categorical_transformer = Pipeline(steps=[
        ('imputer', SimpleImputer(strategy='most_frequent')),
        ('onehot', OneHotEncoder(drop='first', handle_unknown='ignore', sparse_output=False))
    ])
    
    preprocessor = ColumnTransformer(
        transformers=[
            ('num', numeric_transformer, numeric_features),
            ('cat', categorical_transformer, categorical_features)
        ]
    )
    
    # 6. Define Models
    models = {
        'Linear Regression': Pipeline(steps=[
            ('preprocessor', preprocessor),
            ('regressor', LinearRegression())
        ]),
        'Random Forest': Pipeline(steps=[
            ('preprocessor', preprocessor),
            ('regressor', RandomForestRegressor(n_estimators=100, random_state=42, n_jobs=-1))
        ]),
        'Gradient Boosting': Pipeline(steps=[
            ('preprocessor', preprocessor),
            ('regressor', GradientBoostingRegressor(n_estimators=100, random_state=42))
        ]),
        'XGBoost': Pipeline(steps=[
            ('preprocessor', preprocessor),
            ('regressor', XGBRegressor(n_estimators=100, random_state=42, n_jobs=-1))
        ])
    }
    
    # 7. Train and Evaluate Models
    print("=" * 70)
    print("MODEL TRAINING AND EVALUATION")
    print("=" * 70)
    
    results = {}
    
    for model_name, pipeline in models.items():
        print(f"\nTraining {model_name}...")
        pipeline.fit(X_train, y_train)
        
        # Predictions on both train and test sets
        y_train_pred = pipeline.predict(X_train)
        y_test_pred = pipeline.predict(X_test)
        
        # Calculate metrics
        train_mae = mean_absolute_error(y_train, y_train_pred)
        test_mae = mean_absolute_error(y_test, y_test_pred)
        
        train_rmse = np.sqrt(mean_squared_error(y_train, y_train_pred))
        test_rmse = np.sqrt(mean_squared_error(y_test, y_test_pred))
        
        train_r2 = r2_score(y_train, y_train_pred)
        test_r2 = r2_score(y_test, y_test_pred)
        
        results[model_name] = {
            'train': {
                'MAE': float(train_mae),
                'RMSE': float(train_rmse),
                'R2': float(train_r2)
            },
            'test': {
                'MAE': float(test_mae),
                'RMSE': float(test_rmse),
                'R2': float(test_r2)
            }
        }
        
        print(f"  Train - MAE: {train_mae:.4f} K, RMSE: {train_rmse:.4f} K, R²: {train_r2:.4f}")
        print(f"  Test  - MAE: {test_mae:.4f} K, RMSE: {test_rmse:.4f} K, R²: {test_r2:.4f}")
    
    print("\n" + "=" * 70)
    print("MODEL COMPARISON RESULTS")
    print("=" * 70 + "\n")
    
    # 8. Create Comparison Table
    comparison_data = []
    for model_name, metrics in results.items():
        test_metrics = metrics['test']
        comparison_data.append({
            'Model': model_name,
            'Test MAE (K)': test_metrics['MAE'],
            'Test RMSE (K)': test_metrics['RMSE'],
            'Test R²': test_metrics['R2']
        })
    
    comparison_df = pd.DataFrame(comparison_data)
    comparison_df = comparison_df.sort_values('Test MAE (K)')
    
    print("Test Set Performance Comparison:")
    print(comparison_df.to_string(index=False))
    print()
    
    # 9. Ranking
    print("Model Ranking by MAE (lower is better):")
    for idx, (_, row) in enumerate(comparison_df.iterrows(), 1):
        print(f"  {idx}. {row['Model']}: MAE = {row['Test MAE (K)']:.4f} K, R² = {row['Test R²']:.4f}")
    
    print("\nModel Ranking by R² (higher is better):")
    r2_ranking = comparison_df.sort_values('Test R²', ascending=False)
    for idx, (_, row) in enumerate(r2_ranking.iterrows(), 1):
        print(f"  {idx}. {row['Model']}: R² = {row['Test R²']:.4f}, MAE = {row['Test MAE (K)']:.4f} K")
    
    # 10. Recommendation
    best_mae_model = comparison_df.iloc[0]['Model']
    best_mae_value = comparison_df.iloc[0]['Test MAE (K)']
    
    best_r2_model = r2_ranking.iloc[0]['Model']
    best_r2_value = r2_ranking.iloc[0]['Test R²']
    
    print("\n" + "=" * 70)
    print("RECOMMENDATION")
    print("=" * 70)
    print(f"\n✓ BEST by MAE: {best_mae_model}")
    print(f"  Mean Absolute Error: {best_mae_value:.4f} K")
    
    print(f"\n✓ BEST by R²: {best_r2_model}")
    print(f"  R² Score: {best_r2_value:.4f}")
    
    # Combined score: lower MAE + higher R²
    if best_mae_model == best_r2_model:
        print(f"\n✓ OVERALL BEST: {best_mae_model}")
        print(f"  This model excels in both MAE and R² metrics.")
    else:
        # Calculate normalized scores for overall ranking
        mae_scores = comparison_df['Test MAE (K)'].values
        r2_scores = comparison_df['Test R²'].values
        
        mae_normalized = (mae_scores - mae_scores.min()) / (mae_scores.max() - mae_scores.min())
        r2_normalized = (r2_scores.max() - r2_scores) / (r2_scores.max() - r2_scores.min())
        
        combined_scores = mae_normalized + r2_normalized
        best_overall_idx = np.argmin(combined_scores)
        best_overall_model = comparison_df.iloc[best_overall_idx]['Model']
        
        print(f"\n✓ OVERALL BEST (Combined MAE + R²): {best_overall_model}")
        print(f"  Balanced performance across both metrics.")
    
    print("\n" + "=" * 70 + "\n")
    
    # 11. Save Results to JSON
    results['comparison_summary'] = {
        'best_by_mae': {
            'model': best_mae_model,
            'mae': float(best_mae_value)
        },
        'best_by_r2': {
            'model': best_r2_model,
            'r2': float(best_r2_value)
        },
        'dataset_info': {
            'total_samples': int(len(df)),
            'train_samples': int(len(X_train)),
            'test_samples': int(len(X_test)),
            'total_features': int(len(feature_cols)),
            'train_test_split': '80/20'
        }
    }
    
    metrics_path = os.path.join(results_dir, 'comparison_results.json')
    with open(metrics_path, 'w') as f:
        json.dump(results, f, indent=4)
    print(f"Saved comparison results to: {metrics_path}")
    
    # 12. Save Comparison Table to CSV
    csv_path = os.path.join(results_dir, 'model_comparison.csv')
    comparison_df.to_csv(csv_path, index=False)
    print(f"Saved comparison table to: {csv_path}")
    
    # 13. Generate Bar Chart Comparing Metrics
    fig, axes = plt.subplots(1, 3, figsize=(15, 5))
    
    # MAE Comparison
    axes[0].bar(comparison_df['Model'], comparison_df['Test MAE (K)'], color='steelblue', alpha=0.7, edgecolor='black')
    axes[0].set_title('Mean Absolute Error (MAE)\nLower is Better', fontsize=12, fontweight='bold')
    axes[0].set_ylabel('MAE (K)', fontsize=11)
    axes[0].tick_params(axis='x', rotation=45)
    for i, v in enumerate(comparison_df['Test MAE (K)']):
        axes[0].text(i, v + 0.5, f'{v:.2f}', ha='center', va='bottom', fontsize=10)
    
    # RMSE Comparison
    axes[1].bar(comparison_df['Model'], comparison_df['Test RMSE (K)'], color='coral', alpha=0.7, edgecolor='black')
    axes[1].set_title('Root Mean Squared Error (RMSE)\nLower is Better', fontsize=12, fontweight='bold')
    axes[1].set_ylabel('RMSE (K)', fontsize=11)
    axes[1].tick_params(axis='x', rotation=45)
    for i, v in enumerate(comparison_df['Test RMSE (K)']):
        axes[1].text(i, v + 0.5, f'{v:.2f}', ha='center', va='bottom', fontsize=10)
    
    # R² Comparison
    axes[2].bar(comparison_df['Model'], comparison_df['Test R²'], color='mediumseagreen', alpha=0.7, edgecolor='black')
    axes[2].set_title('R² Score\nHigher is Better', fontsize=12, fontweight='bold')
    axes[2].set_ylabel('R²', fontsize=11)
    axes[2].tick_params(axis='x', rotation=45)
    axes[2].set_ylim([0.8, 1.0])
    for i, v in enumerate(comparison_df['Test R²']):
        axes[2].text(i, v + 0.005, f'{v:.4f}', ha='center', va='bottom', fontsize=10)
    
    plt.tight_layout()
    chart_path = os.path.join(results_dir, 'model_comparison_chart.png')
    plt.savefig(chart_path, dpi=300, bbox_inches='tight')
    plt.close()
    print(f"Saved comparison chart to: {chart_path}")
    
    # 14. Generate Ranking Visualization
    fig, ax = plt.subplots(figsize=(10, 6))
    
    # Create ranking based on MAE (primary) and R² (secondary)
    ranking_data = comparison_df.copy()
    ranking_data['Rank'] = range(1, len(ranking_data) + 1)
    
    colors = ['gold', 'silver', '#CD7F32', 'lightblue']
    bars = ax.barh(ranking_data['Model'], ranking_data['Test MAE (K)'], color=colors, alpha=0.8, edgecolor='black', linewidth=1.5)
    
    ax.set_xlabel('Test MAE (K)', fontsize=12, fontweight='bold')
    ax.set_title('Model Ranking by MAE (Lower is Better)', fontsize=14, fontweight='bold', pad=20)
    
    # Add rank numbers and MAE values
    for i, (model, mae, r2) in enumerate(zip(ranking_data['Model'], ranking_data['Test MAE (K)'], ranking_data['Test R²'])):
        rank = i + 1
        ax.text(mae + 0.2, i, f"#{rank}: MAE={mae:.2f}K, R²={r2:.4f}", 
                va='center', fontsize=10, fontweight='bold')
    
    plt.tight_layout()
    ranking_path = os.path.join(results_dir, 'model_ranking.png')
    plt.savefig(ranking_path, dpi=300, bbox_inches='tight')
    plt.close()
    print(f"Saved model ranking chart to: {ranking_path}")
    
    # 15. Create Detailed Comparison Heatmap
    fig, ax = plt.subplots(figsize=(10, 6))
    
    # Prepare data for heatmap (normalized)
    heatmap_data = comparison_df[['Model', 'Test MAE (K)', 'Test RMSE (K)', 'Test R²']].set_index('Model')
    
    # Normalize each column to 0-1 scale for better visualization
    heatmap_normalized = heatmap_data.copy()
    heatmap_normalized['Test MAE (K)'] = 1 - (heatmap_data['Test MAE (K)'] - heatmap_data['Test MAE (K)'].min()) / (heatmap_data['Test MAE (K)'].max() - heatmap_data['Test MAE (K)'].min())
    heatmap_normalized['Test RMSE (K)'] = 1 - (heatmap_data['Test RMSE (K)'] - heatmap_data['Test RMSE (K)'].min()) / (heatmap_data['Test RMSE (K)'].max() - heatmap_data['Test RMSE (K)'].min())
    heatmap_normalized['Test R²'] = (heatmap_data['Test R²'] - heatmap_data['Test R²'].min()) / (heatmap_data['Test R²'].max() - heatmap_data['Test R²'].min())
    
    sns.heatmap(heatmap_normalized, annot=heatmap_data, fmt='.4f', cmap='RdYlGn', 
                cbar_kws={'label': 'Normalized Score (Higher is Better)'}, ax=ax, linewidths=1, linecolor='black')
    
    ax.set_title('Model Performance Heatmap\n(Normalized Scores: Higher is Better)', fontsize=14, fontweight='bold', pad=20)
    ax.set_ylabel('Model', fontsize=12, fontweight='bold')
    ax.set_xlabel('Metric', fontsize=12, fontweight='bold')
    
    plt.tight_layout()
    heatmap_path = os.path.join(results_dir, 'model_comparison_heatmap.png')
    plt.savefig(heatmap_path, dpi=300, bbox_inches='tight')
    plt.close()
    print(f"Saved comparison heatmap to: {heatmap_path}")
    
    print("\nWorkflow completed successfully.")

if __name__ == '__main__':
    train_and_compare_models()
```