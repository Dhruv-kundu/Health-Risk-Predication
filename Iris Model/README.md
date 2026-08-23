# Iris Model

A multi-class classification project on the classic Iris flower dataset, exploring several algorithms and how their decision boundaries and hyperparameters behave.

## Files

| File | Description |
|---|---|
| `iris.ipynb` | Trains and compares Decision Tree, KNN, SVM, Logistic Regression, and Naive Bayes classifiers |
| `SVM Iris.ipynb` | Focused deep-dive into Support Vector Machines — comparing kernels (`linear`, `poly`, `rbf`) and hyperparameters (`degree`, `gamma`, `C`), with decision-boundary visualizations |
| `iris_data.csv` | Dataset — 150 rows, 4 features + species label |

## Dataset

The classic Iris dataset with 4 numeric features and a species label:

- Sepal length, Sepal width, Petal length, Petal width
- Species (`Iris-setosa`, `Iris-versicolor`, `Iris-virginica`)

## Approach

**`iris.ipynb`:**
1. Load and preprocess the data (encoding, scaling, train/test split)
2. Train and compare five classifiers:
   - **Decision Tree Classifier** (entropy criterion)
   - **K-Nearest Neighbors** (`k=3`)
   - **Support Vector Machine** (RBF kernel)
   - **Logistic Regression**
   - **Gaussian Naive Bayes**
3. Visualize decision boundaries for the Decision Tree classifier
4. Compare accuracy across all models

**`SVM Iris.ipynb`:**
1. Train SVMs with different kernels (linear, polynomial, RBF) on two features at a time
2. Sweep over polynomial `degree`, RBF `gamma`, and regularization `C` to see their effect on the decision boundary
3. Plot decision boundaries for each configuration

## Libraries Used

`pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`

## How to Run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
jupyter notebook iris.ipynb
# or
jupyter notebook "SVM Iris.ipynb"
```
