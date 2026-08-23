# Diabetes Prediction

A binary classification project that predicts whether a patient has diabetes based on diagnostic health measurements.

## Files

| File | Description |
|---|---|
| `diabetes_analysis.ipynb` | Notebook covering data exploration, preprocessing, and model training |
| `diabetes.csv` | Dataset — 768 patient records |

## Dataset

The Pima Indians Diabetes dataset, with the following features:

- `Pregnancies` — number of pregnancies
- `Glucose` — plasma glucose concentration
- `BloodPressure` — diastolic blood pressure (mm Hg)
- `SkinThickness` — triceps skinfold thickness (mm)
- `Insulin` — 2-hour serum insulin (mu U/ml)
- `BMI` — body mass index
- `DiabetesPedigreeFunction` — a function scoring likelihood of diabetes based on family history
- `Age`
- `Outcome` — target variable (1 = diabetic, 0 = not diabetic)

## Approach

1. Load and explore the dataset with `pandas`, `matplotlib`, and `seaborn`
2. Split data into train/test sets with `train_test_split`
3. Scale features using `StandardScaler`
4. Address class imbalance in the target variable with **SMOTE** (`imblearn.over_sampling`)
5. Train and compare two models:
   - **Logistic Regression**
   - **Random Forest Classifier**
6. Evaluate models using accuracy score, confusion matrix, and classification report
7. Persist the trained model with `joblib`

## Libraries Used

`pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `imbalanced-learn`, `joblib`

## How to Run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn joblib
jupyter notebook diabetes_analysis.ipynb
```
