# Machine Learning Prediction Models

A collection of beginner-to-intermediate machine learning projects, each tackling a different real-world prediction problem end-to-end — from raw CSV data to a trained, evaluated model. Every project lives in its own folder as a self-contained Jupyter notebook with its dataset, and has its own README with details.

## Projects

| Project | Problem Type | Techniques Used | Dataset |
|---|---|---|---|
| [Diabetes Prediction](./Diabetes%20Prediction) | Binary Classification | Logistic Regression, Random Forest, SMOTE | Pima Indians Diabetes dataset (768 rows) |
| [Heart Disease Prediction](./Heart%20Disease%20Prediction) | Binary Classification | Logistic Regression, Random Forest, SMOTE | Heart disease clinical dataset (1,026 rows) |
| [IPL Score Prediction](./Indian%20Premier%20League%20(IPL)%20Score%20Predicton) | Regression | Linear Regression, Decision Tree, Random Forest, AdaBoost | Ball-by-ball IPL match data (76k rows) |
| [Iris Model](./Iris%20Model) | Multi-class Classification | SVM, Decision Tree, KNN, Logistic Regression, Naive Bayes | Classic Iris flower dataset (150 rows) |
| [Employee Churn Prediction](./Predict%20Employee%20Churn%20with%20Decision%20Trees%20and%20Random%20Forests) | Binary Classification | Decision Trees, Random Forest, model visualization (Yellowbrick, Graphviz) | HR employee dataset (11,582 rows) |
| [Student Grade Prediction](./Student%20Grade%20Prediction%20and%20Analysis) | Regression | Linear/ElasticNet Regression, Random Forest, Extra Trees, Gradient Boosting, SVR | Student performance dataset (396 rows) |

## Repository Structure

```
Machine-Learning-Models/
├── Diabetes Prediction/
├── Heart Disease Prediction/
├── Indian Premier League (IPL) Score Predicton/
├── Iris Model/
├── Predict Employee Churn with Decision Trees and Random Forests/
├── Student Grade Prediction and Analysis/
└── README.md
```

Each folder contains:
- One or more `.ipynb` Jupyter notebooks with the full workflow (EDA → preprocessing → model training → evaluation)
- The raw dataset (`.csv`) used by the notebook(s)
- Its own `README.md` explaining the problem, dataset, and approach

## Tech Stack

- **Language:** Python 3
- **Core libraries:** `pandas`, `numpy`
- **Visualization:** `matplotlib`, `seaborn`, `yellowbrick`
- **Machine learning:** `scikit-learn`
- **Imbalanced data handling:** `imbalanced-learn` (SMOTE)
- **Environment:** Jupyter Notebook

## Getting Started

1. Clone the repository
   ```bash
   git clone https://github.com/Dhruv-kundu/Machine-Learning-Models.git
   cd Machine-Learning-Models
   ```
2. Install the common dependencies
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn jupyter
   ```
   (Some notebooks need extra packages — see that project's README.)
3. Navigate into a project folder and launch its notebook
   ```bash
   cd "Diabetes Prediction"
   jupyter notebook diabetes_analysis.ipynb
   ```

## Author

[Dhruv Kundu](https://github.com/Dhruv-kundu)
