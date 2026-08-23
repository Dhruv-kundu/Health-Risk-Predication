# Student Grade Prediction and Analysis

A regression project that analyzes factors affecting student performance and predicts final grades from academic, social, and demographic data.

## Files

| File | Description |
|---|---|
| `Student Grade Analysis & Prediction.ipynb` | Notebook covering exploratory analysis and grade prediction |
| `student-mat.csv` | Dataset — 396 student records (Math course) |

## Dataset

Student demographic, social, and academic features, including:

- Demographics: `school`, `sex`, `age`, `address`, `famsize`, `Pstatus`
- Family background: `Medu`, `Fedu` (parents' education), `Mjob`, `Fjob`, `guardian`
- Academic: `studytime`, `failures`, `schoolsup`, `famsup`, `paid`, `higher`
- Lifestyle: `traveltime`, `activities`, `internet`, `romantic`, `freetime`, `goout`, `Dalc`, `Walc`, `health`, `absences`
- Grades: `G1`, `G2` (first/second period grades), `G3` — final grade (primary target)

## Approach

1. Explore the dataset with `pandas`, `seaborn`, and `cufflinks` (interactive plots), looking at how factors like study time, parental education, and social habits relate to grades
2. Encode categorical variables with `LabelEncoder` and scale features with `MinMaxScaler`
3. Split data into train/test sets
4. Train and compare multiple regression models to predict final grade (`G3`):
   - **Linear Regression**
   - **ElasticNet Regression**
   - **Random Forest Regressor**
   - **Extra Trees Regressor**
   - **Gradient Boosting Regressor**
   - **Support Vector Regressor (SVR)**
5. Evaluate models using MSE, MAE, and median absolute error

## Libraries Used

`pandas`, `numpy`, `matplotlib`, `seaborn`, `cufflinks`, `scikit-learn`, `scipy`

## How to Run

```bash
pip install pandas numpy matplotlib seaborn cufflinks scikit-learn scipy
jupyter notebook "Student Grade Analysis & Prediction.ipynb"
```
