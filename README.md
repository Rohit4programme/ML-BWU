# ML Notebooks

ML notebooks organized by dataset/topic, renamed by content. Final project is kept at `project/main.ipynb`.

## Folder Structure

```
ML-BWU\
|-- README.md
|-- project/
|   |-- main.ipynb                          # Final project
|   |-- results/
|       |-- titanic_20run_summary.xlsx      # Mean metrics per model (20 runs)
|       |-- titanic_20run_all_runs.xlsx     # Per-run metrics (80 runs x 4 models)
|-- titanic/
|   |-- 01_titanic_data_preprocessing.ipynb
|   |-- 02_titanic_model_comparison_20_runs.ipynb
|   |-- 03_titanic_stacking_vs_boosting.ipynb
|-- penguins/
|   |-- 01_penguins_data_cleaning.ipynb
|   |-- 02_penguins_decision_tree.ipynb
|-- iris/
|   |-- iris_eda_visualizations.ipynb
|-- shap/
|   |-- shap_explainer_demo.ipynb
```

## Final Project

| File | Description |
|---|---|
| `project/main.ipynb` | Titanic survival analysis: loads the seaborn Titanic dataset, explores it (`df.info()`, `df.describe()`), trains a Random Forest classifier, and evaluates it with accuracy score, classification report, and a confusion-matrix heatmap. |

## titanic/

| File | Description |
|---|---|
| `01_titanic_data_preprocessing.ipynb` | Loads the seaborn Titanic dataset, drops `deck`, fills missing values, label-encodes categoricals, caps age outliers with IQR, and does a train/test split. No model training. |
| `02_titanic_model_comparison_20_runs.ipynb` | Full Titanic pipeline: cleaning, imputation, encoding, scaling, outlier removal, EDA plots, then Decision Tree / Logistic Regression / SVM / Random Forest trained over 20 independent runs with accuracy, precision, recall, and F1 logged. |
| `03_titanic_stacking_vs_boosting.ipynb` | Titanic survival prediction comparing a single decision stump, AdaBoost, Gradient Boosting, and a Stacking ensemble (KNN + SVC + Tree -> Logistic Regression), plus Decision Tree/Random Forest and SHAP explanations. |
| `project/results/titanic_20run_summary.xlsx` | Mean metrics per model across the 20 runs from notebook 02. |
| `project/results/titanic_20run_all_runs.xlsx` | Per-run metrics (20 runs x 4 models) from notebook 02. |

## penguins/

| File | Description |
|---|---|
| `01_penguins_data_cleaning.ipynb` | Loads the seaborn Penguins dataset, explores it, imputes numeric nulls with the mean, and label-encodes categorical columns. |
| `02_penguins_decision_tree.ipynb` | Penguins cleaning plus feature engineering (dummy encoding, min-max scaling, duplicate removal) and a Decision Tree species classifier with accuracy/classification report. Also contains a few pasted Titanic cells at the end. |

## iris/

| File | Description |
|---|---|
| `iris_eda_visualizations.ipynb` | Exploratory data analysis of the Iris dataset: histograms, scatter plot, per-species bar plots, and a pairplot. |

## shap/

| File | Description |
|---|---|
| `shap_explainer_demo.ipynb` | Short SHAP snippet that builds a `TreeExplainer` and computes SHAP values for a model and `X_test` (expects both to already exist). |

## Duplicate Check

All files were compared by MD5 hash — **no exact duplicate files were found**. Some notebooks share similar code patterns (e.g., Titanic EDA cells appear in both `project/main.ipynb` and `titanic/02_titanic_model_comparison_20_runs.ipynb`, and SHAP/`TreeExplainer` is used in both `titanic/03_titanic_stacking_vs_boosting.ipynb` and `shap/shap_explainer_demo.ipynb`), but each serves a distinct purpose and none were removed.
