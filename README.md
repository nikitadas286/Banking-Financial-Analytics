# Banking & Financial Analysis

### An interactive dashboard exploring banking transactions, financial trends and regional activity.

---

## Project Overview

**Banking & Financial Analysis** is a dashboard project developed to examine banking transaction activity and present key financial indicators in one interactive view. It explores transaction value and volume, monthly transaction movement, transaction-type distribution, loan-category comparisons, account-balance behaviour and state-wise transaction contributions.

The dashboard includes interactive filters for **State**, **Month of Transaction Date**, **Transaction Type** and **Loan Type**.

## Project Objectives

| No. | Project Objective |
|---:|---|
| 1 | Analyse overall banking transaction value and transaction volume. |
| 2 | Understand monthly transaction trends and changes over time. |
| 3 | Compare transaction activity across transaction types and loan categories. |
| 4 | Examine state-wise contribution to transaction amount. |
| 5 | Explore the relationship between account balance and transaction amount. |
| 6 | Present key financial indicators through an interactive dashboard. |

## Dashboard Preview

<img width="1207" height="817" alt="Banking_Financial_Analysis" src="https://github.com/user-attachments/assets/46301035-91ef-4087-9ec2-a97a1b978610" />

## Key Performance Indicators (KPIs)

| KPI | Dashboard Value | Description |
|---|---:|---|
| **Total Transaction Amount** | ₹16,448,901,664 | Aggregate transaction value in the current dashboard view. |
| **Total Transactions** | 5,50,000 | Number of transaction records represented in the current view. |
| **Average Transaction Amount** | ₹29,907 | Average transaction value displayed by the dashboard. |
| **Average Credit Score** | 599.8 | Average credit score shown for records in the current view. |

> **Data scope:** The dashboard displays 550,000 transaction records. The Kaggle source is described as containing more than one million transactions; the dashboard count may represent a prepared or filtered subset.

## Dashboard Visuals & Analysis

| Visualization | What it shows | Key observation |
|---|---|---|
| **Loan vs No Loan Analysis** | Transaction amount across Auto, Business, Education, Gold, Home, No Loan and Personal categories. | **No Loan** has the largest visible transaction amount. |
| **Transaction Type Distribution** | Percentage composition of transaction activity by transaction type. | **RTGS** is the largest visible segment at **53.96%**. Net_Banking is 4.98%, UPI is 1.27% and ATM_Withdrawal is 0.81%. |
| **Monthly Transaction Trends** | Monthly transaction amount from January to December. | Values remain broadly within a similar range, with moderate month-to-month fluctuations. |
| **Balance vs Transaction Analysis** | Scatter plot comparing account balance with transaction amount. | Most observations cluster near lower balances and transaction amounts, with fewer high-value observations. |
| **City-wise Transaction Analysis** | Transaction amount comparison across states. | Maharashtra is the largest visible contributor at approximately **₹2.98 billion**. Since the category field is State, this is interpreted as state-wise analysis. |
| **Credit Score by Loan Type** | Loan-type categories with a measure on the horizontal axis. | The displayed bar labels look like monetary values rather than credit scores. Validate this visual before drawing credit-score conclusions. |

## Data Cleaning & Preprocessing

The dataset was inspected before visualization to identify incomplete values and prepare the data for analysis.

| Column | Missing values identified |
|---|---:|
| `loan_type` | **377,134** |

| No. | Data Cleaning Step |
|---:|---|
| 1 | Missing values in the `loan_type` column were handled during data cleaning. |
| 2 | After preprocessing, the processed data was saved as a separate **cleaned CSV file**. |
| 3 | The cleaned CSV file was then used as the data source for dashboard visualization and analysis. |

> **Reproducibility note:** The project report records that missing values were handled, but does not specify the exact treatment method. Add whether you removed rows, replaced values, or assigned a category so readers can reproduce the cleaning step accurately.

## Key Insights

| No. | Insight |
|---:|---|
| 1 | The dashboard displays a total transaction amount of approximately **₹16.45 billion** across **5.50 lakh** transaction records. |
| 2 | The displayed average transaction amount is **₹29,907**, and the average credit score is **599.8**. |
| 3 | RTGS represents the largest visible share of the transaction-type distribution (**53.96%**). |
| 4 | Maharashtra is the leading state in the visible state-wise comparison, at approximately **₹2.98 billion**. |
| 5 | The **No Loan** category has the largest visible transaction amount in the loan comparison. |
| 6 | Monthly transaction values appear broadly stable, with moderate fluctuations across the year. |
| 7 | The scatter plot shows a concentration of observations at lower account balances and transaction amounts, alongside a smaller number of high-value observations. |

## Interactive Filters

| Filter | Purpose |
|---|---|
| **State** | Explore transaction activity by state. |
| **Month of Transaction Date** | Filter the analysis by month. |
| **Transaction Type** | Focus on a particular transaction type. |
| **Loan Type** | Compare displayed metrics across loan categories. |

Selections can be used to examine how KPI cards and charts change across the chosen segments.

## Dataset

**Dataset:** https://www.kaggle.com/datasets/shivamb/bank-customer-segmentation

The source dataset is described as customer demographic and transaction data from an Indian bank. Its documented fields include customer and transaction identifiers, date of birth, gender, location, account balance, transaction date and time, and transaction amount.

The dashboard also includes **State**, **Transaction Type**, **Loan Type** and **Credit Score** fields in its prepared data model. These are dashboard fields and are not all listed among the original source fields described above.

## Tools & Technologies

| Tool / Technology |
|---|
| **CSV dataset** – prepared data source for the dashboard. |
| **Data cleaning and preprocessing** – handling missing values and saving a cleaned CSV. |
| **Dashboard / data visualization tool** – used to build KPI cards, charts and interactive filters. |
| **Pandas** |

## Key Findings

| No. | Finding |
|---:|---|
| 1 | The dashboard displays **550,000** records, while the Kaggle source is described as containing more than one million transactions. Document any filtering or row-selection steps if applicable. |
| 2 | The Transaction Type pie-chart percentages are reproduced from the dashboard. Confirm whether the visual uses transaction count or transaction amount before describing the percentages more specifically. |
| 3 | The visual titled **Credit Score by Loan Type** displays monetary-style values and an axis labelled Credit Score. Verify its measure and labels before interpreting it as a credit-score comparison. |
| 4 | The visual titled **City-wise Transaction Analysis** uses State categories and is therefore described here as state-wise analysis. |

## 📝 Conclusion

The Banking & Financial Analysis dashboard consolidates key banking metrics and transaction patterns into a single interactive view. It supports descriptive exploration of transaction volume and value, monthly movement, transaction types, loan categories, account balances and state-wise activity. The visible results highlight RTGS as the largest transaction-type segment, Maharashtra as the leading state in the displayed comparison, and No Loan as the largest category in the loan comparison by transaction amount.

---

## Author

**Nikita Das**

- [GitHub](https://github.com/nikitadas286)
- [LinkedIn](https://www.linkedin.com/in/nikita-laki-das-91786b2b3/)
