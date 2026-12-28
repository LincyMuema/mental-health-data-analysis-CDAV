# Mental Health Data Analysis and Visualization

An exploratory and statistical analysis of whether lifestyle factors (sleep, work hours, physical activity and stress) are related to reported mental health conditions, using survey-style data on 1,000 individuals.

Data analysis and visualization capstone project, 2025, by **Lincy Muema**.

## Key finding

**None of the four lifestyle factors had a statistically significant relationship with mental health condition in this dataset.** Together they explained about 0.1% of the variation (adjusted R² = 0.001).

## Research questions and results

| Question | Method | Result | Conclusion |
|---|---|---|---|
| Are sleep, work, activity and stress correlated with mental health condition? | Spearman correlation | Coefficients between -0.03 and 0.05 | Practically no correlation |
| Is stress level associated with mental health condition? | Chi-square test | χ² = 5.10, p = 0.078 | Not significant at 0.05 |
| Do work hours differ between people with and without a condition? | Welch's t-test | t = 1.18, p = 0.239 | Not significant at 0.05 |
| Do the four factors together predict mental health condition? | Multiple linear regression | F = 1.13, p = 0.340 | Model not significant |

## Selected charts

**Mental health condition by gender.** Women had the highest number of reported conditions (144), but the share was similar across groups, at roughly 50-53%.

![Mental health condition by gender](images/gender_vs_mental_health.png)

**Work hours by mental health condition.** The two groups have nearly the same median and spread.

![Work hours by mental health condition](images/work_hours_violin.png)

**Spearman correlation between variables**

![Correlation heatmap](images/correlation_heatmap.png)

## Dataset

[Mental Health Dataset, Kaggle (bhadramohit)](https://www.kaggle.com/datasets/bhadramohit/mental-health-dataset): 1,000 rows and 12 columns covering age, gender, occupation, country, mental health condition, severity, consultation history, stress level, sleep hours, work hours and physical activity hours.

`Severity` was dropped because about half its values (501 of 1,000) were missing. There were no duplicate rows.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, squarify, SciPy, statsmodels, Jupyter Notebook, PowerPoint

## Limitations

- The results show association only and cannot establish cause.
- Mental health condition is a yes/no outcome, so logistic regression would suit it better than the linear regression used here.
- The data has no information on factors such as trauma, finances or social support.

This is a student project for learning purposes and is not medical advice.
