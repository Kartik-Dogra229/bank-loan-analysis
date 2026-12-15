# Bank Loan Portfolio Analysis

End-to-end analysis of 38,576 personal loan records to find default risk patterns and support underwriting decisions.

**Tools:** Excel, Python (Pandas), SQL (CTEs, window functions), Power BI (DAX, slicers)

## Dashboard Preview

### Overview
![Dashboard overview](images/dashboard-overview.png)

### Detailed View
![Dashboard detailed view](images/dashboard-view.png)

## Key Findings

- The overall default rate is **13.8%**.
- Loans with **60-month terms** and **low credit grades** show higher risk.
- **Small-business loans** are the riskiest loan purpose, with a **25.6%** default rate.

## Recommendation

Apply stricter underwriting guidelines to small-business loans, 60-month terms and low credit grades.

## Approach

1. **Data cleaning (Python, Pandas):** fixed date formats and engineered income and DTI (debt-to-income) fields.
2. **Risk segmentation (SQL):** wrote queries using CTEs and window functions.
3. **Dashboard (Power BI):** built DAX measures and slicers to explore default rates by term, credit grade and loan purpose.

## Repository Structure

```
bank-loan-analysis/
├── images/          # dashboard screenshots
└── README.md
```

## Author

**Kartik Dogra**
[LinkedIn](https://linkedin.com/in/kartik-dogra-120019416) | [GitHub](https://github.com/Kartik-Dogra229)
