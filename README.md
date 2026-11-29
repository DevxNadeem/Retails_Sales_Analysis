# Retail Sales Analysis: End-to-End SQL + Python Project
 
## Overview
 
An end-to-end analysis of retail transaction data. Python (pandas, SQLAlchemy) cleans the data and loads it into PostgreSQL. SQL then answers business questions on revenue, product performance, store performance, customer behavior and profitability.
 
**Stack:** Python 3.8+, pandas, NumPy, SQLAlchemy, psycopg2, PostgreSQL, Jupyter
 
---
 
## Pipeline
 
```
Kaggle dataset -> pandas (explore, clean, engineer features) -> PostgreSQL -> SQL analysis -> insights
```
 
1. **Setup**: Create the project folders and a virtual environment.
2. **Get the data**: Download the retail sales dataset with the Kaggle API (`kaggle datasets download -d <dataset-path>`) into `data/`.
3. **Explore**: Use `.info()`, `.describe()` and `.head()` to check types, ranges, nulls and distributions.
4. **Clean**: Remove duplicates, handle missing values, fix data types (dates to `datetime`, prices to `float`), strip currency symbols, and validate the result.
5. **Feature engineering**: Add `total_amount = unit_price * quantity`, plus `year`, `month`, `day_of_week` and `hour` from the transaction timestamp.
6. **Load**: Write the cleaned DataFrame to PostgreSQL with SQLAlchemy and verify row counts.
7. **Analyze**: Answer the business questions below in SQL.
8. **Document**: Save each query with its objective, approach and findings.
---
 
## Business Questions
 
| # | Question | SQL techniques |
|---|----------|----------------|
| 1 | Monthly and yearly revenue trend | `GROUP BY`, `DATE_TRUNC`, window functions (`LAG` for growth) |
| 2 | Top product categories by revenue and units sold | Aggregation, `RANK()` |
| 3 | Best and worst performing stores or cities | CTEs, `DENSE_RANK()` |
| 4 | Revenue split by payment method | Aggregation, percentage of total |
| 5 | Peak sales hours and days of the week | `EXTRACT`, `CASE` bucketing (morning / afternoon / evening) |
| 6 | Profit margin by store and category | Derived metrics, `HAVING` |
| 7 | Average rating per category | Aggregation, filtering |
| 8 | Repeat vs one-time customers (if customer ID exists) | CTEs, subqueries |
 
Example: month-over-month revenue growth
 
```sql
WITH monthly AS (
    SELECT DATE_TRUNC('month', sale_date) AS month,
           SUM(total_amount)              AS revenue
    FROM retail_sales
    GROUP BY 1
)
SELECT month,
       revenue,
       ROUND(100.0 * (revenue - LAG(revenue) OVER (ORDER BY month))
             / LAG(revenue) OVER (ORDER BY month), 2) AS mom_growth_pct
FROM monthly
ORDER BY month;
```
 
---
 
## Getting Started
 
```bash
git clone <repo-url>
cd retail-sales-analysis
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
```
 
1. Add your Kaggle API token to `~/.kaggle/kaggle.json`.
2. Download the dataset into `data/`.
3. Set your PostgreSQL credentials in a `.env` file (never commit it):
```
DB_URL=postgresql://user:password@localhost:5432/retail_db
```
4. Run `python main.py` to clean the data and load it into PostgreSQL.
5. Run the scripts in `sql_queries/` or open the notebook in `notebooks/`.
---
 
## Project Structure
 
```
|-- data/                # Raw and cleaned data
|-- sql_queries/         # One .sql file per business question
|-- notebooks/           # Exploration and cleaning notebooks
|-- main.py              # Clean, transform and load pipeline
|-- requirements.txt
|-- README.md
```
 
---
 
## Results and Insights
 
> Fill this in with your actual numbers. Findings stated without figures are not worth publishing.
 
- **Revenue:** <top categories, best month, YoY or MoM growth>
- **Stores:** <best and worst stores, gap between them>
- **Customer behavior:** <peak hours, preferred payment method, rating patterns>
- **Profitability:** <highest and lowest margin categories>
- **Recommendation:** <one concrete action the data supports>
---
 
## Future Enhancements
 
- Power BI or Tableau dashboard on top of the PostgreSQL tables
- Scheduled pipeline (Airflow or cron) for automated ingestion
- Sales forecasting with a time-series model
---

## Acknowledgments

- **Data Source**: Kaggle’s Walmart Sales Dataset
- **Inspiration**: Walmart’s business case studies on sales and supply chain optimization.

---
