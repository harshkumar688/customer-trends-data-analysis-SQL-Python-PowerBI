# Technical Documentation: Customer Trends Data Analysis

## 1. Data Pipeline
1. **Ingestion:** Loaded customer_shopping_behavior.csv into Python (Customer_Shopping_Behavior_Analysis.ipynb).
2. **Cleaning & Feature Engineering:** Handled missing values, standardized categorical labels, and engineered age-group and purchase-frequency segments.
3. **SQL Layer:** Executed analytical queries in customer_behavior_sql_queries.sql covering revenue by gender, discount impact, top-rated products, and subscriber vs. non-subscriber spend.
4. **Visualization Layer:** Built customer_behavior_dashboard.pbix for interactive executive slicing.

## 2. Reproducibility
1. Open Customer_Shopping_Behavior_Analysis.ipynb in Jupyter / VS Code and run all cells.
2. Import the cleaned dataset into your SQL engine and run customer_behavior_sql_queries.sql.
3. Open customer_behavior_dashboard.pbix in Power BI Desktop to explore visuals.
