# Indian Premier League (IPL) First Innings Score Prediction

A regression project that predicts the final score of the first innings of an IPL cricket match, based on the match state at a given point (overs bowled, current score, wickets, recent run rate, etc.).

## Files

| File | Description |
|---|---|
| `First Innings Score Prediction - IPL.ipynb` | Notebook covering data preprocessing, feature engineering, and model training |
| `ipl.csv` | Ball-by-ball IPL dataset — 76,015 rows |

## Dataset

Ball-by-ball match data with fields including:

- `mid`, `date`, `venue`
- `bat_team`, `bowl_team`, `batsman`, `bowler`
- `runs`, `wickets`, `overs`
- `runs_last_5`, `wickets_last_5` — run rate/wicket momentum in the last 5 overs
- `striker`, `non-striker`
- `total` — target variable (final first-innings score)

## Approach

1. Load the dataset and convert the `date` column to a proper `datetime` object
2. Filter to a consistent set of teams and drop the first 5 overs of each innings (to ensure meaningful momentum features)
3. One-hot encode categorical columns (`bat_team`, `bowl_team`)
4. Split data into train/test sets
5. Train and compare four regression models:
   - **Linear Regression**
   - **Decision Tree Regressor**
   - **Random Forest Regressor**
   - **AdaBoost Regressor** (using Linear Regression as the base learner)
6. Evaluate each model with MAE and RMSE
7. Wrap the best model in a `predict_score()` helper function that takes live match state as input

## Libraries Used

`pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`

## How to Run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
jupyter notebook "First Innings Score Prediction - IPL.ipynb"
```
