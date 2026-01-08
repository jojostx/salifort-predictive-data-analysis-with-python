# Salifort Motors: Predictive HR Data Analysis

## Project Overview
This project focuses on identifying the key factors that drive employee turnover at Salifort Motors, a fictional manufacturing company. By analyzing HR data and building predictive machine learning models, this analysis aims to provide data-driven insights to help the leadership team improve employee retention and reduce the costs associated with attrition.

## The Problem
Salifort Motors is experiencing a significant number of employees leaving the company. High turnover results in lost productivity and high recruitment/training costs. The goal is to:
- Predict whether an employee will leave based on their workplace metrics.
- Identify which variables (e.g., satisfaction level, workload, tenure) are the strongest predictors of turnover.

## Dataset
The dataset includes variables such as:

- Satisfaction Level: Self-reported job satisfaction (0–1).
- Last Evaluation: Performance review score (0–1).
- Number of Projects: Number of projects assigned.
- Average Monthly Hours: Average hours worked per month.
- Time_spend_company: Number of years spent at the company.
- Work Accident: Whether the employee had a workplace accident.
- Promotion: Whether the employee was promoted in the last 5 years.
- Department: The department they work in
- Salary: Their salary level (low/medium/high).

## Methodology (The PACE Framework)
The project follows the PACE (Plan, Analyze, Construct, Execute) framework:
- Plan: Understanding the business problem and data landscape.
- Analyze: Exploratory Data Analysis (EDA) and cleaning (handling 3,000+ duplicates and checking for outliers).
- Construct: Feature engineering and building multiple classification models.
- Execute: Evaluating model performance and providing actionable recommendations.

## Models Implemented
I compared multiple machine learning approaches to find the most accurate predictor:

- Logistic Regression: Provided a baseline for interpretability.
- Random Forest: Utilized to handle complex interactions and improve accuracy.
- XGBoost: Implemented for high-performance gradient boosting.

## Key Findings & Recommendations
- Workload: High monthly hours and a high number of projects are strong indicators of turnover.
- Tenure: Employees often reach a "tipping point" around their 3rd to 5th year.
- Strategy: Recommendations include capping project loads, investigating the high turnover in the Sales department, and rewarding long-tenured employees with better growth opportunities.

## How to Run

1. Clone the repository:
```Bash
git clone https://github.com/jojostx/salifort-predictive-data-analysis-with-python.git
```

2. Install the required libraries:
```Bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost
```

3. Open the Jupyter Notebook:
```Bash
jupyter notebook Salifort_Motors_project.ipynb
```

## Tools Used
- Language: Python
- Libraries: Pandas, NumPy, Matplotlib, Seaborn, Scikit-Learn, XGBoost
- Environment: Jupyter Notebook / Google Colab