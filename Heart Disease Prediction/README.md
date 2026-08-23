# Heart Disease Prediction

A binary classification project that predicts the presence of heart disease from a patient's clinical measurements.

## Files

| File | Description |
|---|---|
| `heart_disease.ipynb` | Notebook covering data exploration, preprocessing, and model training |
| `heart.csv` | Dataset — 1,026 patient records |

## Dataset

Clinical features used to predict heart disease presence:

- `age`, `sex`
- `chest_pain_type`
- `resting_blood_pressure`
- `cholestoral`
- `fasting_blood_sugar`
- `rest_ecg`
- `Max_heart_rate`
- `exercise_induced_angina`
- `oldpeak`
- `slope`
- `vessels_colored_by_flourosopy`
- `thalassemia`
- `target` — target variable (1 = heart disease present, 0 = absent)

## Approach

1. Load and explore the dataset with `pandas`, `matplotlib`, and `seaborn`
2. Split data into train/test sets with `train_test_split`
3. Scale features using `StandardScaler`
4. Address class imbalance in the target variable with **SMOTE** (`imblearn.over_sampling`)
5. Train and compare two models:
   - **Logistic Regression**
   - **Random Forest Classifier** (`n_estimators=100`, `max_depth=5`)
6. Evaluate models using accuracy score, confusion matrix, and classification report
7. Persist the trained model with `joblib`

## Libraries Used

`pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `imbalanced-learn`, `joblib`

## How to Run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn joblib
jupyter notebook heart_disease.ipynb
```
