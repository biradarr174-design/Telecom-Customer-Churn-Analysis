# Telecom customer churn analysis

**Power BI · Power Query · DAX**

Of **7,043 customers**, **1,869 left**. That gives an overall churn rate of **26.54%**, or just over one in four customers in the dataset.

## Results

| Metric | Calculation | Result |
| --- | --- | ---: |
| Customers retained | 7,043 − 1,869 | 5,174 |
| Churn rate | 1,869 ÷ 7,043 | 26.54% |
| Retention rate | 5,174 ÷ 7,043 | 73.46% |

## How I built the analysis

1. Cleaned missing values and corrected data types in Power Query.
2. Created DAX measures for churn and retention.
3. Built a Power BI dashboard to compare churn by tenure, contract type, demographics and payment method.

## Example DAX measures

These examples assume a table called `Customers` with one row per customer and a Yes/No churn field. Create each measure separately and format the rates as percentages.

~~~dax
Total Customers = COUNTROWS(Customers)

Churned Customers =
    COALESCE(CALCULATE([Total Customers], Customers[Churn] = "Yes"), 0)

Churn Rate = DIVIDE([Churned Customers], [Total Customers])

Retention Rate =
    DIVIDE([Total Customers] - [Churned Customers], [Total Customers])
~~~

## What I would investigate next

Compare contract types within the same tenure band. Check both the number of customers and the rate in each group before prioritizing retention outreach. A high percentage in a small group can represent only a few customers.

[Back to my portfolio](https://github.com/biradarr174-design)
