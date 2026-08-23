# Predict Employee Churn with Decision Trees and Random Forests

A binary classification project predicting whether an employee will quit, using an HR dataset, with an emphasis on visualizing and interpreting the trained trees.

## Files

| File | Description |
|---|---|
| `prediction.ipynb` | Notebook covering EDA, model training, and model interpretation/visualization |
| `employee_data.csv` | HR dataset — 11,582 employee records |

> **Note:** The notebook reads the dataset from `data/employee_data.csv`. If running it as-is, either move the CSV into a `data/` subfolder or update the path in the notebook to `employee_data.csv`.

## Dataset

HR features used to predict employee churn:

- `satisfaction_level`, `last_evaluation`
- `number_project`, `average_montly_hours`, `time_spend_company`
- `Work_accident`
- `promotion_last_5years`
- `department`, `salary`
- `quit` — target variable (1 = employee left, 0 = stayed)

## Approach

1. Load the data and check class balance of the target (`quit` vs. `stayed`) with `yellowbrick.target.ClassBalance`
2. Encode categorical features and split into train/test sets (stratified by target)
3. Train and compare:
   - **Decision Tree Classifier**
   - **Random Forest Classifier**
4. Report training vs. testing accuracy for each model to check for overfitting
5. Visualize:
   - The trained decision tree structure with `graphviz` / `export_graphviz`
   - Feature importances with `yellowbrick.model_selection.FeatureImportances`
   - ROC/AUC curves with `yellowbrick.classifier.ROCAUC`
6. Use interactive widgets (`ipywidgets`) to explore how tree depth and other hyperparameters affect performance

## Libraries Used

`pandas`, `numpy`, `matplotlib`, `pandas_profiling`, `scikit-learn`, `yellowbrick`, `graphviz`, `ipywidgets`

## How to Run

```bash
pip install pandas numpy matplotlib scikit-learn yellowbrick graphviz ipywidgets pandas-profiling
jupyter notebook prediction.ipynb
```

Graphviz visualizations also require the [Graphviz system package](https://graphviz.org/download/) to be installed separately (not just the Python bindings).
