# Employee Attrition Analysis using Python

## Project Overview
This project analyzes employee data to understand employee attrition (why employees leave a company). It explores different factors such as age, salary, department, overtime, job satisfaction and work experience to identify patterns related to employee turnover.

## Objectives
- Calculate the overall employee attrition rate.
- Analyze attrition across different departments.
- Understand the relationship between salary and employee attrition.
- Compare employees who work overtime with those who do not.
- Study attrition based on age and work experience.
- Identify important patterns through data visualization.

## Technologies Used
- **Python** – Programming language
- **Pandas** – Data cleaning and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization

## Dataset
**IBM HR Analytics Employee Attrition & Performance**

- Total Records: 1,470 employees
- Total Features: 35 columns
- Target Column: `Attrition`
- `Yes` = Employee left
- `No` = Employee stayed

Dataset Source: [Kaggle – IBM HR Analytics](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)

## Project Structure

```text
Employee-Attrition-Analysis/
│
├── data/
│   └── employee_attrition.csv
│
├── notebooks/
│   └── employee_attrition_analysis.ipynb
│
├── images/
│   └── charts and visualizations
│
├── requirements.txt
├── .gitignore
└── README.md
```

## Analysis Performed
1. Data loading and understanding.
2. Data cleaning and removal of unnecessary columns.
3. Exploratory Data Analysis (EDA).
4. Attrition analysis by department and overtime.
5. Salary, age and experience comparisons.
6. Correlation analysis.
7. Data visualization and key findings.

## Key Findings

- Overall employee attrition rate is **16.1%**.
- Employees working overtime have a higher attrition rate (30.5%).
- Employees who left had a lower average monthly income.
- Younger employees showed higher attrition.
- Attrition was highest among employees in their first two years at the company.
- Employees with lower job satisfaction showed higher attrition.


## Conclusion

This project helped identify patterns associated with employee attrition using Python and data analysis techniques. The analysis highlights how factors such as overtime, salary, age, experience and job satisfaction are associated with employee turnover.

