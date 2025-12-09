# 🎓 Academic Success AI: Student Performance Predictor

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-green?style=for-the-badge)

> **A Data Science project that analyzes behavioral data to predict student exam performance with 97% accuracy.**
> *Key Goal: Identify the critical habits—like study time and attendance—that drive academic success.*

---

## 📖 Overview

Understanding what drives academic success is crucial for educators. This project utilizes **Machine Learning (Linear Regression)** to predict a student's final exam score based on variables such as **Hours Studied**, **Attendance**, **Sleep Quality**, and **Previous Academic Performance**.

By analyzing these patterns, the model provides actionable insights into how lifestyle choices directly impact grades.

---

## 📊 Key Results & Insights

The model was trained on a dataset of student behaviors and achieved exceptional performance metrics.

### 1. Model Accuracy ($R^2 = 0.97$)
The model explains **97% of the variance** in exam scores. As shown in the scatter plot below, the predicted scores (Y-axis) align almost perfectly with the actual scores (X-axis), demonstrating high reliability.

![Actual vs Predicted](Prediction_Result.png)
*(Fig 1: Actual vs. Predicted Scores - The tight alignment to the red line indicates precise predictions)*

### 2. What drives success? (Feature Importance)
Using coefficient analysis, we determined which factors have the biggest impact.
* **Top Factor:** **Hours Studied** (Strongest positive impact).
* **Secondary Factor:** **Previous Scores** (Consistency matters).
* **Insight:** Tutoring sessions provided a measurable boost, while low attendance negatively impacted results.

![Feature Importance](Feature_Importance.png)
*(Fig 2: The most influential factors affecting student grades)*

### 3. Data Correlation & Distribution
We analyzed the relationships between variables to ensure the data was clean and logical before training. The heatmap confirms strong correlations between *Study Hours* and *Final Score*.

| Distribution of Scores | Correlation Matrix |
| :---: | :---: |
| ![Distribution](Distribution_Plot.png) | ![Correlation](Correlation_Heatmap.png) |
| *(Fig 3: Score Spread)* | *(Fig 4: Feature Relationships)* |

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
    git clone [https://github.com/manalejj/Academic-Success-AI.git](https://github.com/manalejj/Academic-Success-AI.git)
    ```
2.  Install dependencies:
    ```bash
    pip install pandas numpy scikit-learn matplotlib seaborn
    ```
3.  Run the simulation script to generate results:
    ```bash
    python run_model.py
    ```

---

## 📌 Conclusion
This project demonstrates that academic success is highly predictable based on study habits. With an **accuracy of 0.97**, this linear regression model serves as a powerful proof-of-concept for educational analytics tools.