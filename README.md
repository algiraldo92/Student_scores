Student Performance Analysis & Prediction
--
Project Overview

This project explores the key factors that influence student academic performance and builds predictive models to estimate exam scores.

It follows a complete data science workflow:

Data cleaning and preprocessing
Exploratory Data Analysis (EDA)
Statistical hypothesis testing
Machine learning modeling and evaluation

The goal is not only to predict outcomes, but also to generate actionable insights that can support educational decision-making.

---

Objectives
--
Identify the main drivers of student performance
Evaluate statistical differences across student groups
Build reliable predictive models for exam scores
Provide insights that can inform academic strategies

Dataset Description

The dataset contains information on:

* Study habits (Study Hours)
* Attendance
* Sleep patterns
* Demographics (e.g., Gender, School Type)
* Exam performance (Exam Score)
* Exploratory Data Analysis (EDA)

EDA was conducted to understand distributions, relationships, and patterns within the data.

Key observations:
Study hours and attendance show strong positive relationships with exam scores
Most variables follow relatively stable distributions with moderate variability
Correlation analysis indicates that academic behavior variables dominate performance outcomes

---

Statistical Analysis
--
To validate observed patterns, hypothesis testing was applied:

Levene’s Test → to assess variance equality
Independent t-tests → to compare group means
Cohen’s d → to measure effect size
Confidence intervals → to assess estimate reliability
Key insight:

Some variables are statistically significant but have low practical impact, emphasizing the importance of effect size over p-values alone.

---

Machine Learning Modeling
--
Models Implemented:
Linear Regression
Ridge Regression
Lasso Regression
Tree-based models
Evaluation Metrics:
Mean Absolute Error (MAE)
Mean Squared Error (MSE)
Cross-validation (5-fold)

Results
Best performing model: Ridge Regression
Linear models outperform more complex models
This suggests that relationships in the data are primarily linear and stable

Interpretation:

An MAE of X indicates that predictions deviate from actual exam scores by approximately X points on average.

Feature Importance

Feature analysis shows that:

Study Hours → strongest positive predictor
Attendance → significant contributor
Other variables contribute marginally but improve overall model performance

Key Insights
Student performance is primarily driven by behavioral factors, not demographic ones
There is evidence of diminishing returns in excessive study time
Consistency (attendance) enhances the effect of effort (study hours)
Simpler, interpretable models are sufficient for accurate prediction

---
Tech Stack
--
Python
Pandas, NumPy
Matplotlib, Seaborn
Scikit-learn
SciPy

---
Final Conclusion
--

This project demonstrates that student performance is largely influenced by controllable academic behaviors, particularly study time and attendance.

Statistical and machine learning analyses both confirm that:

Behavioral factors outweigh demographic characteristics
Linear relationships dominate the dataset
Simple, interpretable models can achieve strong predictive performance

These findings suggest that educational strategies should focus on improving study consistency and attendance, rather than relying on structural or demographic interventions.
