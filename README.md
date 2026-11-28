# ML Notebooks

Notebooks renamed by content and grouped by dataset/topic.

## Folder structure

```
D:\ML\
â”œâ”€â”€ README.md
â”œâ”€â”€ iris/
â”‚   â””â”€â”€ iris_eda_visualizations.ipynb
â”œâ”€â”€ penguins/
â”‚   â”œâ”€â”€ 01_penguins_data_cleaning.ipynb
â”‚   â””â”€â”€ 02_penguins_decision_tree.ipynb
â”œâ”€â”€ project/
â”‚   â”œâ”€â”€ main.ipynb                          # Final project
â”‚   â””â”€â”€ results/
â”‚       â”œâ”€â”€ titanic_20run_summary.xlsx      # mean metrics per model (20 runs)
â”‚       â””â”€â”€ titanic_20run_all_runs.xlsx     # per-run metrics (80 runs Ã— 4 models)
â”œâ”€â”€ shap/
â”‚   â””â”€â”€ shap_explainer_demo.ipynb
â””â”€â”€ titanic/
    â”œâ”€â”€ 01_titanic_data_preprocessing.ipynb
    â”œâ”€â”€ 02_titanic_model_comparison_20_runs.ipynb
    â””â”€â”€ 03_titanic_stacking_vs_boosting.ipynb
```

## Final Project
| File | What it contains |
|---|---|
| `project/main.ipynb` | Final project â€” Titanic survival analysis: loads the seaborn Titanic dataset, explores it (`df.info()`, `df.describe()`), trains a Random Forest classifier, and evaluates it with accuracy score, classification report and a confusion-matrix heatmap. |

## titanic/
| File | What it contains |
|---|---|
| `01_titanic_data_preprocessing.ipynb` | Loads the seaborn Titanic dataset, drops `deck`, fills missing values, label-encodes categoricals, caps age outliers with IQR, and does a train/test split. No model training. |
| `02_titanic_model_comparison_20_runs.ipynb` | Full Titanic pipeline: cleaning, imputation, encoding, scaling, outlier removal, EDA plots, then Decision Tree / Logistic Regression / SVM / Random Forest trained over 20 independent runs with accuracy, precision, recall and F1 logged. |
| `03_titanic_stacking_vs_boosting.ipynb` | Titanic survival prediction comparing a single decision stump, AdaBoost, Gradient Boosting and a Stacking ensemble (KNN + SVC + Tree -> Logistic Regression), plus Decision Tree/Random Forest and SHAP explanations. |
| `project/results/titanic_20run_summary.xlsx` | Mean metrics per model across the 20 runs from notebook 02. |
| `project/results/titanic_20run_all_runs.xlsx` | Per-run metrics (20 runs x 4 models) from notebook 02. |

## penguins/
| File | What it contains |
|---|---|
| `01_penguins_data_cleaning.ipynb` | Loads the seaborn Penguins dataset, explores it, imputes numeric nulls with the mean, and label-encodes categorical columns. |
| `02_penguins_decision_tree.ipynb` | Penguins cleaning plus feature engineering (dummy encoding, min-max scaling, duplicate removal) and a Decision Tree species classifier with accuracy/classification report. Also contains a few pasted Titanic cells at the end. |

## iris/
| File | What it contains |
|---|---|
| `iris_eda_visualizations.ipynb` | Exploratory data analysis of the Iris dataset: histograms, scatter plot, per-species bar plots and a pairplot. |

## shap/
| File | What it contains |
|---|---|
| `shap_explainer_demo.ipynb` | Short SHAP snippet that builds a `TreeExplainer` and computes SHAP values for a model and `X_test` (expects both to already exist). |

## Duplicate check
All files were compared by MD5 hash â€” **no exact duplicate files were found**. Some notebooks share similar code patterns (e.g., titanic EDA cells appear in both `main.ipynb` and `02_titanic_model_comparison_20_runs.ipynb`, and SHAP/`TreeExplainer` is used in both `03_titanic_stacking_vs_boosting.ipynb` and `shap/shap_explainer_demo.ipynb`), but each serves a distinct purpose and none were removed.