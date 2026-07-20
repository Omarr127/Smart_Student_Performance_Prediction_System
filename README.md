# 🎓 Smart Student Performance Prediction System

<div align="center">

## Machine Learning-Based Academic Performance Analytics

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Scikit--Learn-orange)
![Dataset](https://img.shields.io/badge/Dataset-20K%20Students-green)
![Status](https://img.shields.io/badge/Status-Completed-success)

</div>

---

# 📖 Overview

The **Smart Student Performance Prediction System** is a machine learning project that predicts students' academic outcomes using historical, behavioral, demographic, psychological, and institutional data.

The system simulates a real educational analytics pipeline that can support:

- Early identification of students at risk
- Personalized learning strategies
- Academic decision-making
- Data-driven educational planning

The project implements both:

- 📈 **Regression:** Predicting final numerical scores
- 🏆 **Classification:** Predicting final grades and pass/fail outcomes

---

# 🎯 Project Objectives

The main objectives of this project are:

- Analyze and understand a large educational dataset.
- Perform complete data preprocessing.
- Identify important factors affecting student performance.
- Build and compare multiple classical machine learning models.
- Optimize models using evaluation and comparison.
- Analyze model performance and interpret results.

---

# 📊 Dataset Description

Dataset:

```
Term_Project_Dataset_20K
```

Dataset characteristics:

- 👨‍🎓 20,000 student records
- 🔢 38 predictive features
- 📌 Multiple feature categories

---

# 🧩 Feature Categories

```text
Smart Student Performance Prediction System

│
├── 👤 Demographic Features
│   ├── Age
│   ├── Gender
│   ├── Parent Income
│   ├── Family Support
│   ├── Commute Time
│   └── Part-Time Job
│
├── 📚 Academic History
│   ├── Previous GPA
│   ├── Failed Courses
│   ├── Attendance Rate
│   ├── Study Hours
│   ├── Academic Warnings
│   └── Previous Scores
│
├── 🧠 Behavioral & Engagement Data
│   ├── Assignment Submission Rate
│   ├── Quiz Scores
│   ├── Lab Participation
│   ├── Library Visits
│   ├── Online Portal Usage
│   └── Discussion Activity
│
├── 🧘 Psychological Factors
│   ├── Stress Level
│   ├── Sleep Hours
│   ├── Motivation Level
│   ├── Concentration Level
│   └── Exam Anxiety
│
└── 🏫 Institutional Data
    ├── Course Difficulty
    ├── Teacher Experience
    ├── Class Size
    ├── Prerequisites
    └── Course Type
```

---

# 🎯 Prediction Targets

The system predicts three different student outcomes:

## 📈 Regression Target

### Final Score

Predicts the student's final numerical score:

```
0 - 100
```

---

## 🏅 Classification Targets

### Final Grade

Predicts:

```
A / B / C / D / F
```

### Pass / Fail

Binary classification:

```
Pass
Fail
```

---

# 🔬 Machine Learning Pipeline

```text
             Student Dataset
                    |
                    ▼
          Exploratory Data Analysis
                    |
                    ▼
          Data Preprocessing
                    |
     ┌──────────────┼──────────────┐
     │              │              │
 Missing Values   Encoding     Scaling
     │              │              │
     └──────────────┼──────────────┘
                    |
                    ▼
          Train / Validation / Test Split
                    |
                    ▼
          Machine Learning Models
                    |
                    ▼
          Model Evaluation & Comparison
                    |
                    ▼
          Best Performance Analysis
```

---

# 🛠 Data Preprocessing

The preprocessing pipeline includes:

✅ Missing value handling

- Removing missing target values
- Applying suitable feature imputation

✅ Categorical encoding

- Converting categorical variables into numerical representation

✅ Outlier detection

- Identifying abnormal values

✅ Feature scaling

- StandardScaler / MinMaxScaler

✅ Dataset splitting

- Training set
- Validation set
- Testing set

✅ Class imbalance handling

- SMOTE
- Sampling techniques

---

# 🤖 Machine Learning Models

## 📈 Regression Models

Used for predicting:

```
final_score
```

Models:

- Linear Regression
- K-Nearest Neighbors (KNN)
- Support Vector Regression (SVR)
- Artificial Neural Network (ANN)

---

## 🏆 Classification Models

### Final Grade Prediction

Models:

- Decision Tree
- Random Forest
- XGBoost

---

### Pass/Fail Prediction

Models:

- Logistic Regression
- Naive Bayes
- Support Vector Machine (SVM)

---

# 📊 Model Evaluation

## Regression Metrics

The regression models were evaluated using:

- MAE
- MSE
- RMSE
- R² Score
- Residual Error Analysis


## Classification Metrics

The classification models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix
- ROC Curve
- AUC Score

---

# 📈 Results

## Regression Results

### Linear Regression

```
MAE  : 4.13
RMSE : 5.25
R²   : 0.775
```

### SVR

```
MAE  : 4.38
RMSE : 5.53
R²   : 0.750
```

### KNN

```
MAE  : 6.32
RMSE : 7.89
R²   : 0.491
```

Linear Regression achieved the best regression performance among tested models.

---

# 🧠 Key Findings

The analysis shows that student performance is strongly influenced by:

- Previous GPA
- Attendance rate
- Study hours
- Assignment completion
- Quiz and midterm scores
- Motivation level
- Engagement activities

Machine learning models can provide valuable insights for early academic intervention and educational planning.

---

# 📂 Repository Structure

```text
Smart-Student-Performance-Prediction-System

│
├── Smart_Student_Performance_Prediction.ipynb
│
├── Dataset
│   └── Term_Project_Dataset_20K.csv
│
├── Results
│   ├── Performance Metrics
│   ├── Confusion Matrices
│   └── Visualization Plots
│
├── Presentation
│   └── Project Slides.pdf
│
├── Report
│   └── Technical Report.pdf
│
└── README.md
```

---

# 🚀 How to Run

## Using Google Colab

1. Clone the repository.

2. Upload the dataset.

3. Open:

```
Smart_Student_Performance_Prediction.ipynb
```

4. Run all cells sequentially.

The notebook will perform:

- Data analysis
- Visualization
- Preprocessing
- Model training
- Evaluation
- Comparison

---

# 🖼 Project Demo

<p align="center">
  <img src="images/model_results.png" width="800">
</p>

---

# 👥 Team Members

| Name | Student ID |
|---|---|
| Hagar Alsherbiny Atallah | 202301124 |
| Yara Mahmoud | 202300177 |
| Filopater Emad | 202301559 |
| Omar Tamer Samir | 202300713 |

---

# 🔮 Future Improvements

- Deploy as a web application.
- Add real-time student monitoring.
- Use deep learning models.
- Add explainable AI techniques (SHAP/LIME).
- Develop an early warning system for at-risk students.

---

# 📄 License

This project is developed for educational and research purposes.
