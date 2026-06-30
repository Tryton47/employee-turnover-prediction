# Employee Turnover Prediction — Salifort Motors HR Analytics

## Overview

This project analyzes HR data from Salifort Motors to understand why employees leave the company and to build a model that predicts whether a given employee is likely to leave. The dataset contains 14,999 employee records (11,991 after removing duplicates) with 10 features covering satisfaction scores, workload, tenure, evaluation scores, and department. The final model — a Random Forest classifier — achieves 96.2% accuracy, 87.0% precision, 90.4% recall, and an AUC of 0.938 on held-out test data, with workload-related features (last evaluation score, number of projects, tenure, and an engineered "overworked" flag) emerging as the strongest predictors of attrition.

## Business Understanding

Salifort Motors' HR department wanted to understand what factors make an employee more likely to leave, and whether attrition could be predicted before it happens. High turnover is costly: it disrupts teams, increases recruiting and onboarding spend, and can signal deeper issues with workload or management. The goal of this project was to provide HR with both descriptive insights (what's driving attrition) and a predictive model that could help flag at-risk employees for proactive retention efforts.

## Data Understanding

The dataset (sourced from a [public Kaggle HR analytics dataset](https://www.kaggle.com/datasets/mfaisalqureshi/hr-analytics-and-job-prediction)) includes the following features per employee: satisfaction level, last evaluation score, number of projects, average monthly hours, tenure, work accident history, whether they left, recent promotion status, department, and salary tier.

Data cleaning involved:
- Standardizing column names to `snake_case`
- Removing 3,008 duplicate rows (~20% of the original data) — closely inspecting these rows for plausibility, since it's statistically very unlikely that real employees would share identical values across every column
- Reviewing outliers in `tenure` using boxplots

After cleaning, 16.8% of employees in the dataset had left the company.

Exploratory analysis surfaced several patterns:
- Employees with **7 projects** had a 100% attrition rate in this dataset
- A distinct cluster of employees who left were working **240–315+ hours/month** (well above the ~167 hour monthly norm) with satisfaction scores near zero — consistent with burnout
- A second, smaller cluster of employees who left had **short tenure and low satisfaction**, suggesting early disengagement unrelated to overwork
- Average satisfaction was lower among employees who left (mean 0.44, median 0.41) than those who stayed (mean 0.67, median 0.69)
- No single department stood out as having a disproportionately higher attrition rate
- Long-tenured employees were not concentrated among the highest earners, and very few employees who worked the longest hours were promoted in the last five years

![Correlation Heatmap](images/correlation_heatmap.png)

## Modeling and Evaluation

Two modeling approaches were explored: logistic regression and tree-based models (decision tree and random forest).

An important modeling decision was made around the `satisfaction_level` feature. While it's a strong predictor, it's also collected through self-report and is conceptually close to the outcome it predicts (an employee's stated satisfaction is closely entangled with their decision to leave), which raises the risk of data leakage and an overly optimistic, less generalizable model. Two versions of the random forest model were trained: one including `satisfaction_level`, and one without it. The version without `satisfaction_level` was selected as the final model, since it relies on more objective, business-actionable signals (workload, evaluation, tenure) and is less likely to be inflated by leakage.

**Final model (Random Forest, without `satisfaction_level`) — test set performance:**

| Metric | Score |
|---|---|
| Accuracy | 96.2% |
| Precision | 87.0% |
| Recall | 90.4% |
| F1-score | 88.7% |
| AUC | 0.938 |

Feature importance analysis showed that **last evaluation score, number of projects, tenure, and whether an employee was "overworked"** (an engineered feature flagging unusually high monthly hours) were by far the most influential predictors — together accounting for the large majority of the model's decision-making, with department and salary tier contributing comparatively little.

![Feature Importance](images/feature_importance.png)
![Confusion Matrix](images/confusion_matrix.png)

## Conclusion

Employee attrition at Salifort Motors appears to be strongly tied to overwork rather than department or pay tier. Two attrition profiles emerge from the data: overworked, high-performing employees on too many projects who burn out, and a smaller group of newer, dissatisfied employees who disengage early. Since the model relies on workload and evaluation data rather than self-reported satisfaction, it can realistically be used to flag at-risk employees using data HR already has on hand.

**Recommendations for HR:**
- Cap project load — employees with 7 simultaneous projects left at a 100% rate in this dataset
- Monitor average monthly hours and flag employees consistently working far above the ~167 hour/month norm
- Investigate the promotion pipeline — very few high-hour employees were promoted, which may be compounding burnout-driven attrition
- Treat early-tenure, low-satisfaction employees as a separate retention problem from the overwork-driven group, since the interventions likely differ

**Future work:** incorporate historical satisfaction trends (rather than a single snapshot), test the model's stability across different time periods, and validate findings with HR stakeholders before using model output to drive individual-level interventions.

## Repository Structure

```
employee-turnover-prediction/
│
├── README.md
├── requirements.txt
│
├── data/
│   └── HR_capstone_dataset.csv
│
├── notebooks/
│   └── employee_turnover_prediction.ipynb
│
├── models/
│   ├── hr_rf1.pickle      # Random Forest including satisfaction_level
│   └── hr_rf2.pickle      # Final Random Forest (excludes satisfaction_level)
│
├── images/
│   ├── correlation_heatmap.png
│   ├── feature_importance.png
│   └── confusion_matrix.png
│
└── docs/
    └── executive_summary.pptx   # 4-slide non-technical summary for stakeholders
```

## Tools Used

Python, pandas, NumPy, scikit-learn, Matplotlib, seaborn

## Data Source

[HR Analytics and Job Prediction dataset (Kaggle)](https://www.kaggle.com/datasets/mfaisalqureshi/hr-analytics-and-job-prediction)
