# Customer Churn Analysis

## Project Overview

This project analyzes customer churn in a telecommunications company using Python.

The main objective is to identify customer behavior patterns, explore factors associated with customer churn, and provide actionable business recommendations to improve customer retention.

## Dataset

**IBM Telco Customer Churn Dataset**

- 7,043 customer records
- 21 original columns
- Target variable: `Churn`

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Workflow

1. Data Loading and Exploration
2. Data Quality Assessment
3. Data Cleaning and Validation
4. Outlier Detection
5. Exploratory Data Analysis (EDA)
6. Data Visualization
7. Correlation Analysis
8. Bivariate Analysis
9. Multivariate Analysis
10. Business Recommendations

## Key Findings

- Overall customer churn rate: approximately **26.54%**.
- Month-to-month customers show higher churn.
- Fiber optic customers have higher churn than other internet service categories.
- Electronic Check users show the highest churn among payment methods.
- Customers without Online Security or Technical Support show higher churn rates.
- Early customer tenure is an important period for retention.

## High-Risk Customer Segments

| Customer Segment | Churn Rate | Customer Count |
|---|---:|---:|
| Month-to-month + Fiber optic + Tenure 0–12 months | 70.20% | 916 |
| Senior Citizen + Month-to-month + Electronic Check | 59.26% | 513 |
| Month-to-month + No Online Security + No Tech Support | 54.73% | 2,165 |

## Business Recommendations

- Improve customer onboarding and early retention.
- Encourage long-term contracts through suitable offers.
- Investigate Fiber optic customer satisfaction and service quality.
- Promote Online Security and Technical Support services.
- Review the Electronic Check payment experience.
- Develop targeted retention campaigns for high-risk segments.

## Repository Structure

```text
Customer-Churn-Analysis/
│
├── data/
│   └── Telco-Customer-Churn.csv
│
├── notebooks/
│   └── Customer_Churn_Analysis.ipynb
│
├── README.md
└── requirements.txt
```

## How to Run the Project

1. Clone or download this repository.
2. Install the required libraries:

```bash
pip install -r requirements.txt
```

3. Open the Jupyter Notebook inside the `notebooks` folder.
4. Run all cells.

**Note:** The notebook uses a relative dataset path. Run it from the repository root directory, or adjust the working directory accordingly.

## Conclusion

This project demonstrates how Python-based data analysis can transform customer data into meaningful business insights and support data-driven customer retention strategies.

**Note:** The findings represent statistical associations and do not establish causal relationships.