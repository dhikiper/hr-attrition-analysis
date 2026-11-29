# HR Employee Attrition Analysis

Exploratory data analysis of the IBM HR Analytics dataset to identify the factors
associated with employee attrition.

## Business Questions
- What percentage of employees leave the company?
- Which factors are most associated with attrition?
- Which roles and departments are at the highest risk?

## Tools
Python, Pandas, Matplotlib, Seaborn, Kaggle Notebook

## Workflow
1. Data inspection (1,470 rows, 35 columns, no missing values)
2. Data cleaning (removed constant and ID columns, created numeric target)
3. Exploratory data analysis and visualization
4. Insights and recommendations

## Visualizations

### Overall Attrition
![Overall Attrition](images/01_overall_attrition.png)

### Attrition Rate by Category
![Attrition by Category](images/02_attrition_by_category.png)

### Numeric Features vs Attrition
![Numeric vs Attrition](images/03_numeric_vs_attrition.png)

### Attrition by Satisfaction Level
![Attrition by Satisfaction](images/04_attrition_by_satisfaction.png)

### Correlation with Attrition
![Correlation](images/05_correlation.png)

## Key Findings
- **Overall attrition:** 16.1% of employees left the company.
- **Overtime:** 30.5% attrition for overtime workers vs 10.4% for others (nearly 3x higher).
- **Job role:** Sales Representative had the highest attrition (39.8%); Research Director the lowest (2.5%).
- **Department:** Sales (20.6%) and Human Resources (19.0%) are higher than R&D (13.8%).
- **Marital status:** single employees left at 25.5% vs 10.1% (divorced).
- **Business travel:** frequent travelers left at 24.9% vs 8.0% for non-travelers.
- **Income and tenure:** leavers had a lower median income (3,202 vs 5,204) and shorter tenure (3 vs 6 years).
- **Satisfaction:** attrition was highest among employees with the lowest scores: 22.8% at job satisfaction level 1 vs 11.3% at level 4, 25.4% at environment satisfaction level 1 vs 13.5% at level 4, and 31.2% at work-life balance level 1 vs 14.2% at level 3.

## Recommendations
- Review overtime policy and workload distribution.
- Improve compensation and career paths for high-risk roles.
- Strengthen onboarding and retention programs for new employees.
- Reduce travel load or offer incentives for frequent travelers.
- Monitor employees with low work-life balance and environment satisfaction scores as an early warning signal.

## Limitations
- The dataset is fictional (created by IBM data scientists) and imbalanced.
- Findings show association, not causation.

## Links
- Kaggle notebook: https://www.kaggle.com/code/dhikipernando/hr-attrition-analysis-dhiki-pernando
- Dataset: https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset

## Author
Dhiki Pernando - [LinkedIn](https://www.linkedin.com/in/dhiki-pernando/) | [Portfolio](https://dhikiper.github.io/)
