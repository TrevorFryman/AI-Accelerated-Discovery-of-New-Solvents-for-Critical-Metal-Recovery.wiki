_This page is dedicated to all the results that were generated from the models. This includes reports, graphs, plots, .json code, and .cvs files._

# Exploratory Data Analysis

<img width="600" height="375" alt="hist_Number_of_components" src="https://github.com/user-attachments/assets/6592248c-d8d1-439c-9908-18e8b5028cd5" />
<img width="600" height="375" alt="hist_Tmelt_K" src="https://github.com/user-attachments/assets/c49c72dc-7fb2-4760-b339-90ba09d2f49f" />
<img width="600" height="375" alt="hist_Tnum1" src="https://github.com/user-attachments/assets/adf3e132-48f2-4b78-88b5-790cb642628c" />
<img width="600" height="375" alt="hist_Tnum2" src="https://github.com/user-attachments/assets/26111f5a-2830-4287-b1b4-eef73a660576" />
<img width="600" height="375" alt="hist_Xnum1_molar_fraction" src="https://github.com/user-attachments/assets/aab0f006-c003-488c-97ac-8c0904e9c5bb" />
<img width="600" height="375" alt="hist_Xnum2_molar_fraction" src="https://github.com/user-attachments/assets/33b95d75-cf64-4859-8171-6867fa6bf134" />
<img width="1050" height="375" alt="target_distribution_analysis" src="https://github.com/user-attachments/assets/46d4aba3-91e0-4ecd-ad46-712adbda90de" />
<img width="750" height="600" alt="correlation_matrix" src="https://github.com/user-attachments/assets/575af289-0e0d-4651-8e41-abdf556e1864" />

# Linear Regression

<img width="600" height="525" alt="actual_vs_predicted" src="https://github.com/user-attachments/assets/8084aa5b-f8ba-46f9-b537-ca1ab354dcb8" />

```json
{
    "MAE": 39.16859865641004,
    "RMSE": 48.772599573656436,
    "R2": 0.6206823372616763
}
```

# Random Forest

<img width="600" height="525" alt="actual_vs_predicted" src="https://github.com/user-attachments/assets/e1527bcc-a29c-4d4a-a4ff-8d416d959a7c" />


<img width="750" height="450" alt="feature_importance" src="https://github.com/user-attachments/assets/22a1ccb7-3c5b-47f2-9f1b-6350bff73b2b" />

```json
{
    "fold_metrics": [
        {
            "fold": 1,
            "MAE": 12.662956348258676,
            "RMSE": 18.873119846811772,
            "R2": 0.9432012663231968
        },
        {
            "fold": 2,
            "MAE": 12.168018261845386,
            "RMSE": 19.060432324883806,
            "R2": 0.9367655353723807
        },
        {
            "fold": 3,
            "MAE": 14.137375446384063,
            "RMSE": 23.614172420499514,
            "R2": 0.9059431957908917
        },
        {
            "fold": 4,
            "MAE": 15.33392155610974,
            "RMSE": 22.48537505045434,
            "R2": 0.9283844214902666
        },
        {
            "fold": 5,
            "MAE": 13.97377984039901,
            "RMSE": 22.579925745227406,
            "R2": 0.9127790803436575
        }
    ],
    "cv_averages": {
        "mean_MAE": 13.655210290599374,
        "std_MAE": 1.1267962837127115,
        "mean_RMSE": 21.322605077575368,
        "std_RMSE": 1.9647683638047246,
        "mean_R2": 0.9254146998640786,
        "std_R2": 0.014091281071749229
    },
    "overall_oof": {
        "MAE": 13.654715647557332,
        "RMSE": 21.41174433488974,
        "R2": 0.9259531433806663
    }
}
```

# Gradient Boosting

<img width="600" height="450" alt="residual_plot" src="https://github.com/user-attachments/assets/2678c711-3350-495e-860f-c5df361635f4" />
<img width="600" height="525" alt="actual_vs_predicted" src="https://github.com/user-attachments/assets/29faf56d-97ae-4f0b-9756-664b39ebd89a" />

```json
{
    "test_metrics": {
        "MAE": 15.965167422205907,
        "RMSE": 23.24761048912958,
        "R2": 0.9138197204116099
    }
}
```

# XGBoost

<img width="750" height="450" alt="feature_importance" src="https://github.com/user-attachments/assets/ccc28882-adb5-47a1-a66d-8afc84d1990c" />
<img width="600" height="525" alt="actual_vs_predicted" src="https://github.com/user-attachments/assets/de8ee290-8369-495e-8ed5-689ed1d4dc50" />

```json
{
    "best_hyperparameters": {
        "learning_rate": 0.1,
        "max_depth": 8,
        "n_estimators": 200
    },
    "cv_best_rmse": 19.396638172261262,
    "test_metrics": {
        "MAE": 11.22837101965757,
        "RMSE": 17.532888794193887,
        "R2": 0.950981703525182
    }
}
```

# RDKit Descriptor Generator

Generated a .csv file: [DES_RDKit_Features.csv](https://github.com/TrevorFryman/AI-Accelerated-Discovery-of-New-Solvents-for-Critical-Metal-Recovery/blob/main/PersonalPrediction/data/RDKitDescriptorGeneration/DES_RDKit_Features.csv)

The .csv file generated is too large for GitHub to make it searchable as it currently is. Therefore, human intervention is needed if the dataset is to be cleaned up for better searchability._

# Descriptor-Based Random Forest


<img width="750" height="600" alt="feature_importance" src="https://github.com/user-attachments/assets/be6589e5-5460-40ee-ab0b-69e4ccbf12dd" />
<img width="600" height="525" alt="actual_vs_predicted" src="https://github.com/user-attachments/assets/2d2ff570-3614-432b-a1b7-6e3d5557c829" />

_[Feature Importance Data Sheet](https://github.com/TrevorFryman/AI-Accelerated-Discovery-of-New-Solvents-for-Critical-Metal-Recovery/blob/main/PersonalPrediction/results/DescriptorBasedRandomForest/feature_importances.csv)_

```json
{
    "best_hyperparameters": {
        "regressor__max_depth": 20,
        "regressor__min_samples_leaf": 1,
        "regressor__min_samples_split": 2,
        "regressor__n_estimators": 100
    },
    "best_cv_r2_score": -2.542783467299133,
    "fold_metrics": [
        {
            "fold": 1,
            "MAE": 12.107353941324654,
            "RMSE": 18.568798581677413,
            "R2": 0.9450182107798365
        },
        {
            "fold": 2,
            "MAE": 12.486850292487034,
            "RMSE": 18.948385937993763,
            "R2": 0.9375067953901409
        },
        {
            "fold": 3,
            "MAE": 14.242567528717379,
            "RMSE": 23.55291874501295,
            "R2": 0.9064305177772721
        },
        {
            "fold": 4,
            "MAE": 13.893760598943285,
            "RMSE": 21.491730731519937,
            "R2": 0.9345740535137583
        },
        {
            "fold": 5,
            "MAE": 13.997678824888,
            "RMSE": 22.903908522712403,
            "R2": 0.9102581860485897
        }
    ],
    "cv_averages": {
        "mean_MAE": 13.34564223727207,
        "std_MAE": 0.8718878295667666,
        "mean_RMSE": 21.09314850378329,
        "std_RMSE": 2.0228958584616614,
        "mean_R2": 0.9267575527019195,
        "std_R2": 0.015462942705314541
    },
    "overall_oof": {
        "MAE": 13.34502494500091,
        "RMSE": 21.188701492494722,
        "R2": 0.9274877779038493
    }
}
```

# Model Comparison

_Main results can be seen on the "Simple Model Comparison" page

```json
{
    "Linear Regression": {
        "train": {
            "MAE": 37.947146988742915,
            "RMSE": 47.28419257416049,
            "R2": 0.6377111085520399
        },
        "test": {
            "MAE": 37.99935396814074,
            "RMSE": 47.39348287608884,
            "R2": 0.6418305757297498
        }
    },
    "Random Forest": {
        "train": {
            "MAE": 4.504669453241892,
            "RMSE": 7.2070471325646555,
            "R2": 0.991583378686431
        },
        "test": {
            "MAE": 10.837639422885557,
            "RMSE": 16.42899759115376,
            "R2": 0.9569598883114674
        }
    },
    "Gradient Boosting": {
        "train": {
            "MAE": 15.230054487156831,
            "RMSE": 21.1890038207341,
            "R2": 0.9272481332242017
        },
        "test": {
            "MAE": 15.633854807806275,
            "RMSE": 22.68447021067979,
            "R2": 0.9179443406480154
        }
    },
    "XGBoost": {
        "train": {
            "MAE": 2.513078060037893,
            "RMSE": 3.571682186080705,
            "R2": 0.9979328657705813
        },
        "test": {
            "MAE": 9.894527516713309,
            "RMSE": 15.142858355960392,
            "R2": 0.9634348821197151
        }
    },
    "comparison_summary": {
        "best_by_mae": {
            "model": "XGBoost",
            "mae": 9.894527516713309
        },
        "best_by_r2": {
            "model": "XGBoost",
            "r2": 0.9634348821197151
        },
        "dataset_info": {
            "total_samples": 2006,
            "train_samples": 1604,
            "test_samples": 402,
            "total_features": 21,
            "train_test_split": "80/20"
        }
    }
}
```

Model,Test MAE (K),Test RMSE (K),Test R²
XGBoost,9.894527516713309,15.142858355960392,0.9634348821197151
Random Forest,10.837639422885557,16.42899759115376,0.9569598883114674
Gradient Boosting,15.633854807806275,22.68447021067979,0.9179443406480154
Linear Regression,37.99935396814074,47.39348287608884,0.6418305757297498