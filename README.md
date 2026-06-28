# Mini Project : Machine Learning Prediction Models

A Machine Learning-based healthcare prediction system designed to assess the risk of **Heart Disease** and **Diabetes** using patient health data. This project applies data preprocessing, exploratory data analysis, visualization techniques, and machine learning algorithms to provide accurate health risk predictions.

---

## 📌 Overview

Healthcare risk prediction can help identify individuals who may be at risk of developing serious medical conditions. This project utilizes machine learning models to analyze medical attributes and predict the likelihood of:

* ❤️ Heart Disease
* 🩸 Diabetes

The project demonstrates the complete machine learning workflow, from data preprocessing and visualization to model training, evaluation, and deployment.

---

## 🚀 Features

* Heart Disease Risk Prediction
* Diabetes Risk Prediction
* Exploratory Data Analysis (EDA)
* Multiple Data Visualization Techniques
* Logistic Regression Model
* Random Forest Classifier Model
* Model Evaluation and Performance Analysis
* Saved Models using Joblib
* Data Scaling using StandardScaler

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Joblib
* Scikit-Learn

---

## 📂 Project Structure

```plaintext
Heart-Risk-Health-Risk-Predictor/
│
├── Diabetes/
│   ├── diabetes.csv
│   ├── diabetes_analysis.ipynb
│   ├── diabetes_model.pkl
│   ├── diabetes_rf_model.pkl
│   └── diabetes_scaler.pkl
│
├── Heart Disease/
│   ├── heart_disease.csv
│   ├── heart_model.pkl
│   ├── heart_rf_model.pkl
│   ├── heart_disease.ipynb
│   └── heart_scaler.pkl
│   
└── README.md
```

---

# ❤️ Heart Disease Prediction

## Features Used for Analysis

The Heart Disease model uses the following medical attributes:

| Feature                        |
| ------------------------------ |
| Age                            |
| Sex                            |
| Chest Pain Type                |
| Resting Blood Pressure         |
| Cholesterol                    |
| Fasting Blood Sugar            |
| Resting ECG                    |
| Maximum Heart Rate Achieved    |
| Exercise Induced Angina        |
| Oldpeak                        |
| Slope                          |
| Vessels Colored by Fluoroscopy |
| Thalassemia                    |
| Target                         |

These features help identify cardiovascular health risks and patterns associated with heart disease.

---

# 🩸 Diabetes Prediction

## Features Used for Analysis

The Diabetes model uses the following medical attributes:

| Feature                    |
| -------------------------- |
| Pregnancies                |
| Glucose                    |
| Blood Pressure             |
| Skin Thickness             |
| Insulin                    |
| BMI                        |
| Diabetes Pedigree Function |
| Age                        |
| Outcome                    |

These factors are commonly used to evaluate an individual's likelihood of developing diabetes.

---

## 📊 Data Analysis & Visualization

The datasets are explored and analyzed using various visualization techniques:

### Visualizations Used

* Histogram
* Count Plot
* Box Plot
* Bar Plot
* Scatter Plot
* Line Plot
* Pie Chart
* Heatmap
* Violin Plot
* Pair Plot

### Purpose of Visualization

* Understanding feature distributions
* Detecting outliers
* Analyzing feature relationships
* Identifying correlations
* Understanding class distributions

---

## 🤖 Machine Learning Models

Two machine learning algorithms were implemented and compared.

### 1️⃣ Logistic Regression

Logistic Regression is a supervised machine learning algorithm used for binary classification problems.

#### How It Works

1. Input features are collected from the dataset.
2. Data is standardized using StandardScaler.
3. The model calculates a weighted combination of features.
4. A sigmoid function converts the result into a probability value between 0 and 1.
5. Based on the probability score, the model predicts:

* 0 → Low Risk
* 1 → High Risk

#### Advantages

* Easy to understand
* Fast training and prediction
* Good baseline model
* Provides probability scores

---

### 2️⃣ Random Forest Classifier

Random Forest is an ensemble learning algorithm that combines multiple decision trees to improve prediction accuracy.

#### How It Works

1. Multiple random samples are created from the training dataset.
2. A decision tree is trained on each sample.
3. Each tree independently predicts the outcome.
4. Predictions from all trees are collected.
5. Majority voting determines the final prediction.

#### Advantages

* High prediction accuracy
* Handles complex relationships
* Resistant to overfitting
* Performs well on large datasets

---

## 📈 Model Comparison

| Feature               | Logistic Regression | Random Forest  |
| --------------------- | ------------------- | -------------- |
| Model Type            | Linear              | Ensemble       |
| Speed                 | Fast                | Moderate       |
| Interpretability      | High                | Medium         |
| Handles Non-linearity | No                  | Yes            |
| Overfitting Risk      | Low                 | Very Low       |
| Accuracy              | Good                | Usually Higher |

### Why Use Both Models?

Using both models allows comparison between a simple interpretable model and a powerful ensemble model. Logistic Regression offers explainability, while Random Forest captures complex relationships and often achieves higher accuracy.

---

## ⚙️ Workflow

### 1. Data Collection

* Load datasets using Pandas.

### 2. Data Cleaning

* Handle missing values
* Remove duplicates
* Check for inconsistencies

### 3. Data Preprocessing

* Feature scaling using StandardScaler
* Train-test split

### 4. Exploratory Data Analysis

* Statistical summaries
* Visualization and feature analysis

### 5. Model Training

* Logistic Regression
* Random Forest Classifier

### 6. Model Evaluation

* Accuracy Score
* Confusion Matrix
* Classification Report

### 7. Model Saving

* Save trained models using Joblib

---

## 📊 Evaluation Metrics

The models are evaluated using:

### - Accuracy Score

Measures the percentage of correct predictions.

### - Confusion Matrix

Provides detailed classification results.

### - Classification Report

Includes:

* Precision
* Recall
* F1-Score
* Support

These metrics help assess overall model performance.

---

## 📦 Installation

Clone the repository:

```bash
git clone https://github.com/Dhruv-kundu/Health-Risk-Predication.git
```

Move into the project directory:

```bash
cd Heart-Disease
```

Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib
```

---

## ▶️ Run the Project

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the notebooks and execute the cells to:

* Explore the datasets
* Visualize patterns
* Train machine learning models
* Evaluate model performance

---

## 🎯 Future Improvements

* Develop a Flask Web Application
* Create a Streamlit Dashboard
* Add Real-Time Predictions
* Improve Model Accuracy
* Deploy Models on Cloud Platforms
* Integrate Additional Healthcare Datasets

---

## 📚 Learning Outcomes

Through this project, you will learn:

* Data Cleaning
* Data Preprocessing
* Exploratory Data Analysis
* Data Visualization
* Feature Scaling
* Machine Learning Fundamentals
* Classification Algorithms
* Model Evaluation
* Model Serialization using Joblib

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.

Your support helps improve and maintain the project.

---

## 👨‍💻 Author

Developed as a Mini Project to explore the application of Machine Learning in Healthcare Risk Prediction.

If you found this project useful, consider giving it a ⭐ on GitHub.

## By DHRUV
