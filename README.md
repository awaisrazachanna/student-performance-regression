````markdown
# Multiple Regression Analysis: Student Academic Performance

## Overview

This project analyzes factors affecting student academic performance using multiple regression analysis. The goal is to identify which academic, family, lifestyle, and access-related factors are associated with students’ final grades.

## Research Question

What factors are associated with students' final academic performance?

## Dataset

The dataset used is the **Student Performance Dataset** from the **UCI Machine Learning Repository**.

- File: `student-por.csv`
- Subject: Portuguese language course
- Observations: 649 students
- Variables: 33
- Target variable: `G3` — final grade

## Variables

### Dependent Variable

- `G3`: Final grade

### Explanatory Variables

The analysis includes variables such as:

- `studytime`
- `failures`
- `schoolsup`
- `paid`
- `Medu`
- `Fedu`
- `famsup`
- `famrel`
- `freetime`
- `goout`
- `Dalc`
- `Walc`
- `romantic`
- `internet`
- `higher`
- `age`
- `traveltime`
- `health`
- `absences`

`G1` and `G2` were excluded because they are previous grades and could dominate the prediction of the final grade.

## Methodology

The project follows these main steps:

1. Load and explore the dataset
2. Select dependent and explanatory variables
3. Check outliers using the IQR method
4. Check multicollinearity using VIF
5. Apply multiple linear regression
6. Interpret significant variables

## Results

The regression model produced the following results:

- R²: 0.303
- Adjusted R²: 0.281
- Number of observations: 649

The model explains about 28.1% of the variation in students’ final grades.

## Significant Factors

The significant variables were:

| Variable | Direction | Meaning |
|---|---|---|
| `failures` | Negative | More previous failures are linked with lower final grades |
| `higher` | Positive | Students aiming for higher education tend to perform better |
| `studytime` | Positive | More study time is linked with better performance |
| `schoolsup` | Negative | Support is likely given to students already facing difficulties |
| `health` | Negative | Health showed a small negative association |
| `internet` | Positive | Internet access may support academic performance |
| `Dalc` | Negative | Workday alcohol consumption is linked with lower grades |
| `romantic` | Negative | Romantic relationship status showed a small negative association |

## Key Findings

Previous failures had the strongest negative relationship with final grades. Higher education intention and study time were the strongest positive factors. Internet access also showed a small positive relationship with academic performance.

## Conclusion

The analysis shows that student performance is affected by multiple factors. Previous failures, higher education intention, and study time were the most important variables associated with final grades.

The model provides useful insights, but it does not explain all variation in performance. Other factors such as motivation, teaching quality, exam difficulty, and mental health may also influence student results.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Statsmodels
- Scikit-learn

## Repository Structure

```bash
.
├── data/
│   └── student-por.csv
├── notebooks/
│   └── regression_analysis.ipynb
├── outputs/
├── README.md
└── requirements.txt
````

## How to Run

Clone the repository:

```bash
git clone https://github.com/your-username/student-performance-regression.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the notebook:

```bash
jupyter notebook notebooks/regression_analysis.ipynb
```

## Author

Awais Ahmed Channa
Student ID: 25860645
Course: Data Statistics and Analysis

```
```
