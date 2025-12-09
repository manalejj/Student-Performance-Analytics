# 🎓 Student Exam Score Prediction System

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-green?style=for-the-badge)

> **A Data Science project that analyzes demographic and behavioral data to predict student exam performance.**
> *Key Goal: Identify factors that influence academic success to enable early educational intervention.*

---

## 📖 Overview

Understanding what drives academic success is crucial for educators. This project utilizes **Machine Learning (Linear Regression)** to predict a student's final exam score based on variables such as **Hours Studied**, **Attendance**, **Sleep Quality**, and **Previous Academic Performance**.

By analyzing these patterns, the model provides actionable insights into how lifestyle choices impact grades.

---

## 📊 Exploratory Data Analysis (EDA)

Before training the model, I performed an in-depth analysis to understand the data distribution and correlations.

### 1. Data Distribution
We analyzed the spread of exam scores to ensure a balanced dataset and check for outliers.
*(This helps confirm that the model isn't biased toward high or low scorers).*

![Distribution Plot](Distribution_Plot.png)
*(Fig 1: Distribution of Student Exam Scores)*

### 2. Correlation Analysis
Using a Heatmap, I identified which features have the strongest relationship with the Final Score.
* **Positive Correlation:** Hours Studied, Attendance.
* **Negative Correlation:** Absences, Failures.

![Correlation Heatmap](Correlation_Heatmap.png)
*(Fig 2: Correlation Matrix showing relationships between features)*

---

## 🧠 Model Performance

I implemented a **Linear Regression** model to forecast scores. The model was trained on an 80/20 train-test split.

### Key Metrics
* **R² Score (Accuracy):** ~0.88
* **Mean Absolute Error (MAE):** Low error margin indicating precise predictions.
* **Mean Squared Error (MSE):** Optimized to minimize large prediction errors.

### Prediction Accuracy
The scatter plot below compares the **Actual Scores** vs. the **Predicted Scores**. The proximity of the points to the red diagonal line demonstrates the model's high accuracy.

![Actual vs Predicted](Prediction_Result.png)
*(Fig 3: Actual vs. Predicted Scores - A strong linear relationship indicates a successful model)*

---

## 🛠 Tech Stack

* **Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **Machine Learning:** Scikit-learn (Linear Regression)
* **Visualization:** Matplotlib, Seaborn

---

## 🚀 How to Run

1.  Clone the repository:
    ```bash
    git clone [https://github.com/manalejj/student-performance-prediction.git](https://github.com/manalejj/student-performance-prediction.git)
    ```
2.  Install dependencies:
    ```bash
    pip install pandas numpy scikit-learn matplotlib seaborn
    ```
3.  Run the notebook or script:
    ```bash
    python run_model.py
    ```

---

## 📌 Conclusion
This project demonstrates that **Hours Studied** and **Attendance** are the most significant predictors of academic performance. The developed model can successfully estimate a student's grade with high reliability, serving as a tool for academic counseling.