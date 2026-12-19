# Kijani Fresh Hub – Agricultural Transactions Data Cleaning and Analysis

## 1. Project Overview

This project focuses on cleaning, preparing, and analysing agricultural transaction data for Kijani Fresh Hub.

The dataset contains 1,500 agricultural transaction records covering product categories, quantities, prices, revenue, costs, profits, transportation methods, spoilage, customer ratings, and destination towns.

The main objective is to transform the original raw dataset into a clean, structured, and reliable dataset suitable for further analysis and business decision-making.

## 2. Project Objectives

- Inspect the raw agricultural transaction dataset.
- Identify and handle missing values.
- Standardise inconsistent categorical values.
- Correct and validate the profit column.
- Convert the date column into the appropriate datetime format.
- Check for duplicate records and inconsistencies.
- Prepare a cleaned dataset for exploratory data analysis.

## 3. Project Structure

The project is organised as follows:

```text
kijani-fresh-hub/
│
├── data/
│   ├── kijani_agri_hub_2025.csv
│   └── kijani_clean_doc.csv
│
├── notebooks/
│   └── kijani_agri_hub.ipynb
│
└── README.md
```

**File descriptions:**

- `kijani_agri_hub_2025.csv`: Original raw dataset obtained for the project.
- `kijani_clean_doc.csv`: Cleaned dataset produced after data preparation.
- `kijani_agri_hub.ipynb`: Jupyter Notebook containing the data inspection and cleaning process.

## 4. Dataset Description

The dataset contains 1,500 rows and 14 columns.

The columns include:

| Column | Description |
|---|---|
| transaction_id | Unique transaction identifier |
| date | Transaction date |
| origin_farm | Farm where the produce originated |
| destination_town | Town receiving the produce |
| product_category | General category of the agricultural product |
| product_name | Name of the agricultural product |
| quantity_kg | Quantity supplied in kilograms |
| unit_price_kes | Selling price per unit |
| total_revenue | Total revenue generated |
| cost_price_kes | Cost price per kilogram |
| transport_mode | Mode of transportation |
| spoilage_kg | Quantity lost through spoilage |
| profit | Profit generated from the transaction |
| rating | Customer rating |

## 5. Data Cleaning and Preparation

The following activities were carried out during the cleaning process:

### Handling Missing Values

Missing values were identified and handled in relevant columns, including:

- `destination_town`
- `profit`
- `rating`

### Profit Calculation

The profit column was calculated using:

```python
profit = total_revenue - (cost_price_kes * quantity_kg)
```

The calculated values were checked against the transaction revenue and cost figures.

### Standardising Product Categories

Inconsistent capitalisation and category labels were standardised to ensure consistency across:

- Fruits
- Vegetables
- Grains

### Date Formatting

The date column was converted into a proper datetime format using Pandas.

### Duplicate Checks

The dataset was checked for duplicate records to improve data consistency.

### Data Validation

The cleaned dataset was inspected to confirm that the cleaning operations had been applied correctly.

## 6. Tools and Technologies

The following tools and libraries were used:

- Python
- Pandas
- NumPy
- Jupyter Notebook
- CSV

## 7. Data Quality Summary

The initial dataset contained missing values and inconsistent category labels.

The cleaning process addressed the following issues:

| Data Quality Issue | Raw Dataset | Cleaned Dataset |
|---|---:|---:|
| Total records | 1,500 | 1,500 |
| Missing destination towns | 88 | 0 |
| Missing profit values | 147 | 0 |
| Missing ratings | 215 | 0 |
| Duplicate records | 0 | 0 |
| Product category variations | 9 | 3 |
| Date format | Mixed | Standardised |

## 8. Loading the Datasets

To load the original raw dataset:

```python
import pandas as pd
import numpy as np

kijani_agri_hub = pd.read_csv("data/kijani_agri_hub_2025.csv")
```

To load the cleaned dataset:

```python
kijani_clean_doc = pd.read_csv(
    "data/kijani_clean_doc.csv",
    parse_dates=["date"]
)
```

## 9. Potential Areas of Analysis

The cleaned dataset can support further exploratory data analysis, including:

- Revenue and profit analysis.
- Product category performance.
- Sales performance by destination town.
- Farm-level production and revenue comparisons.
- Transportation and spoilage analysis.
- Customer rating analysis.
- Monthly and seasonal transaction trends.

## 10. Data Quality Considerations

Some missing values were handled through imputation. In particular:

- Missing destination towns were filled using Nairobi.
- Missing customer ratings were filled using the median rating.

These imputed values should be treated as estimates rather than confirmed original observations. This is important when interpreting geographical performance and customer satisfaction results.

## 11. Conclusion

The Kijani Fresh Hub project demonstrates the importance of data cleaning and preparation before performing data analysis.

By addressing missing values, correcting calculated fields, standardising categorical data, and converting dates, the project produces a more consistent dataset suitable for further analysis.

The cleaned dataset provides a foundation for understanding agricultural transactions, profitability, product performance, transportation efficiency, and business operations.

## RECOMMENDATIONS
12.1 After calculating the total profit for each town, I found that Nairobi recorded the highest profit; Eldoret had the lowest total profit. Intensify adverts in Nairobi in order to maintain the high record of profits. Also solve the issue of pricing of products in Eldoret in order make the prices fair to consumers.
12.2 After going through information concerning average spoilage in each product category, I found out that fruits suffered more spoilage than any other category. Grains were not untouched, but arrived in a much better condition than than the other two categories.
In order to curb this product spoilage issue, I recommend that Kijani reduces the quantity of fruits being transported, or better still, transport them in a cool temperature. If the latter can be done for the grains and vegetables too, it could also lower their chances of spoiling.
12.3  Manage Volatile Monthly Sales
**Evidence:** Total Revenue is highly volatile across the year. 
Revenue peaked sharply in **April at about 4.6M**, after rising from a low of 
**about 2.6M in February**. It then dropped again to about 3.0M in June and 
3.0M in September, before stabilising at around 3.5M from October to December. 
Total revenue for the year was **42,638,422**.

**Recommendation:** Kijani should stop ordering a fixed amount every month:
1. **Plan for the April peak** - Increase stock and staffing in March ahead of April, when demand is highest, to avoid stock-outs.
2. **Protect the February dip** - Reduce orders in January/February and run a promotion or bundle offer in February to lift sales when they are lowest.
3. **Use a flexible ordering system** - Base each month's order on the previous month's trend instead of a flat monthly order, so Kijani does not over-stock in low months (like June and September) and cause spoilage.
