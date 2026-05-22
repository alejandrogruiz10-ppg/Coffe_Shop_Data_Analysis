# Coffee Shop Data Analysis

## Project Overview

This project focuses on analyzing transactional data from a coffee shop to uncover sales patterns, customer behavior, and operational insights.

The dataset contained missing values, inconsistent formatting, and invalid entries, requiring extensive data cleaning and preprocessing before performing exploratory data analysis (EDA).

The analysis was developed using Python and focuses on transforming raw transactional data into business insights that could support decision-making and operational optimization.

---

## Business Problem

The coffee shop wanted to better understand:

- Which products generate the most revenue
- Customer purchasing behavior
- Sales trends across days and months
- Preferred payment methods
- Differences between in-store and takeaway sales

---

## Dataset Information

- Rows: 10,000
- Columns: 8
- Data Type: Transactional retail sales data

### Main Issues Identified

- Missing values
- Invalid categorical entries (`ERROR`, `UNKNOWN`)
- Numeric columns stored as text
- Missing transaction dates
- Inconsistent formatting

---

## Technologies Used

- Python
- pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Data Cleaning Process

The project included several preprocessing steps:

- Standardization of column names
- Cleaning categorical variables
- Numeric conversion with `pd.to_numeric()`
- Reconstruction of missing numeric values
- Date transformation with `pd.to_datetime()`
- Duplicate validation
- Missing value handling
- Median-based price imputation
- Feature engineering

---

## Feature Engineering

Additional variables were created to support analysis:

- Month
- Year
- Day of Week
- Weekend Indicator
- Item Category (Food vs Drink)

Categorical variables were later encoded using one-hot encoding for correlation analysis.

---

## Key KPIs

| KPI | Value |
|---|---|
| Total Revenue | $84,809 |
| Average Ticket Size | $8.92 |
| Total Transactions | 9,504 |
| Top Revenue Product | SALAD |

---

## Main Insights

- Food products generated higher overall revenue than drinks.
- SALAD was the highest revenue-generating item.
- Sales remained relatively stable across weekdays and months.
- Digital payment methods were widely used among valid payment categories.
- Most transactions were concentrated in lower sales ranges, which is common in retail coffee businesses.
- In-store and takeaway sales showed similar revenue levels.

---

## Correlation Analysis

Correlation analysis showed that:

- Quantity and unit price had the strongest positive relationship with sales.
- Food items were associated with higher transaction values.
- Payment methods and location variables showed weak correlation with sales.

---

## Business Recommendations

- Promote high-margin food products through combo offers.
- Improve operational tracking for missing payment and location data.
- Continue optimizing digital payment options.
- Use targeted promotions during lower-performing months.
- Monitor product-level profitability for menu optimization.

---

## Repository Structure

```text
Coffee_Shop_Data_Analysis/
│
├── CAFE_DATA_ANALYSIS.ipynb
├── dirty_cafe_sales.csv
├── data.csv
└── README.md
```

---

## Future Improvements

Possible future extensions of this project include:

- Power BI dashboard development
- Sales forecasting models
- Customer segmentation analysis
- Product profitability analysis
- Anomaly detection for transactional behavior

---

## Author

José Alejandro Gutiérrez Ruiz

- LinkedIn: www.linkedin.com/in/jose-alejandro-gutierrez
- GitHub: https://github.com/alejandrogruiz10-ppg
