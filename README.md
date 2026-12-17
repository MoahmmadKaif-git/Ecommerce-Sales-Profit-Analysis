# E-commerce Sales & Profit Analyst

End-to-end analysis of e-commerce transaction data using Python, SQL Server, and Power BI. This project analyzes sales performance, profitability, customer behavior, and product performance to support data-driven business decisions.

## Project Summary

**Dataset:** Sample Superstore (2014-2017, 9,994 transactions)

**Key Metrics:**
- Total Sales: $2,297,200.86
- Total Profit: $286,397.02
- Profit Margin: 12.47%
- Total Orders: 5,009
- Unique Customers: 793
- Unique Products: 1,862

## Project Structure

```
e-commerce-sales-profit-analyst/
├── data/
│   ├── dictionary/
│   │   └── data_dictionary.csv          # Column definitions and descriptions
│   ├── raw/
│   │   └── ecommerce_raw.csv            # Original dataset (9,994 rows)
│   └── processed/
│       └── ecommerce_clean.csv          # Cleaned dataset with derived features
├── notebooks/
│   ├── ecommerce_analysis.ipynb        # Main analysis notebook
│   └── import_data_mssql.ipynb          # SQL Server data import script
├── sql/
│   ├── 01_Database_and_Table_setup/     # Database schema and table creation
│   ├── 02_Data_cleaning_sql/            # Data quality checks and cleaning
│   ├── 03_KPI_Analysis/                 # Key performance indicators
│   ├── 04_Customer_Analysis/            # Customer segmentation and analysis
│   ├── 05_Product_Analysis/             # Product performance analysis
│   ├── 06_Time_Series_Analysis/         # Trend analysis and forecasting
│   ├── 07_Advanced_Business_Question/   # 30 business questions with answers
│   ├── 08_ETL_Star_Schema/              # ETL scripts for dimensional modeling
│   └── ER_Diagram.png                   # Database entity relationship diagram
├── power BI/
│   ├── PowerBI.pbix                      # Power BI dashboard
│   └── Icon Images/                      # Dashboard icons and assets
├── screenshots/
│   ├── PowerBI_Screenshots/             # Dashboard visualizations
│   └── Notebook_Screenshots/            # Analysis visualizations
├── requirements.txt                      # Python dependencies
└── README.md                             # This file
```

## Setup

**Requirements:**
- Python 3.7+
- SQL Server
- Power BI Desktop
- Jupyter Notebook

**Installation:**
```bash
pip install -r requirements.txt
```

**Dependencies:** pandas, numpy, matplotlib, seaborn, scipy, jupyter, openpyxl, xlrd

## Data Description

**Source:** Sample Superstore Dataset (Public Domain)

**Primary Columns:** Order ID, Order Date, Ship Date, Customer ID, Customer Name, Segment, Region, Category, Sub-Category, Product Name, Sales, Quantity, Discount, Profit

**Derived Features:** Year, Quarter, Month, Week, Order-to-Ship Days, Profit Margin, Sales per Quantity, Discount Band

## Analysis Components

**Python Notebooks:**
- `ecommerce_analysis.ipynb` - Data cleaning, EDA, visualization (Plotly)
- `import_data_mssql.ipynb` - SQL Server data import via SQLAlchemy

**SQL Analysis (104+ queries):**
- Database setup (star schema, views, indexes)
- Data cleaning (NULL checks, duplicates, outliers)
- KPI analysis (core metrics, segment breakdowns)
- Customer analysis (RFM, cohorts, retention)
- Product analysis (performance, profitability matrix)
- Time series analysis (trends, YoY growth, seasonality)
- 30 business questions with comprehensive answers

**Power BI Dashboard:**
- Overview, Sales, Profit, Customer, and Product analysis tabs

## Key Findings

**Sales Performance:**
- Top Category: Technology ($836,154)
- Top Region: West ($725,458)
- Top State: California ($457,688)

**Profitability:**
- Most Profitable Category: Technology ($145,455)
- Loss-Making Transactions: 18.72% (1,871 transactions)
- Overall Profit Margin: 12.47%

**Product Insights:**
- Top Product: Canon imageCLASS 2200 Advanced Copier ($61,599 sales, $25,200 profit)
- Biggest Loss: Cubify CubeX 3D Printer (-$8,880)

**Customer Insights:**
- Average Revenue per Customer: $2,897
- Average Order Value: $458
- Customer Retention Rate: ~28%

**Discount Impact:**
- Average Discount: 15.62%
- No discount transactions: 47.98% (34% profit margin)
- 30%+ discount transactions: 11.67% (-91% profit margin)
- Strong negative correlation between discount and profit

## Technologies

Python (pandas, numpy, matplotlib, seaborn, scipy), SQL Server (T-SQL), Power BI, Jupyter Notebooks, SQLAlchemy

## Usage

**Run Analysis Notebook:**
```bash
jupyter notebook notebooks/ecommerce_analysis.ipynb
```

**Execute SQL Queries:**
```sql
USE ecommerce_analytics;
SELECT SUM(sales) AS total_sales, SUM(profit) AS total_profit FROM ecommerce_sales;
```

**Import to SQL Server:**
```bash
jupyter notebook notebooks/import_data_mssql.ipynb
```

**Open Dashboard:** Power BI Desktop > `power BI/PowerBI.pbix`

## Business Questions Addressed

Revenue, profit, category performance, loss-making products, discount impact, customer segmentation, regional analysis, monthly trends, customer lifetime value, retention rate, shipping modes, order value, profit margins, seasonality, growth rates. See `sql/07_Advanced_Business_Question/` for complete list.

## Database Schema

**Star Schema:**
- Dimensions: dim_customer, dim_product, dim_date, dim_location
- Fact Table: fact_sales
- Analytical Table: ecommerce_sales (denormalized)

ER Diagram: 

![ER Diagram](sql/ER_Diagram.png)

## Data Pipeline

Raw CSV > Data Cleaning > Processed CSV > SQL Server Import > Dimensional Modeling > Analysis > Visualization

## Visualizations

**Power BI:**

Dashboard Overview:

![Dashboard Overview](screenshots/PowerBI_Screenshots/Dashboard.png)

Profit Analysis: 

![Profit Analysis](screenshots/PowerBI_Screenshots/Profit.png)

Sales Breakdown: 

![Sales Breakdown](screenshots/PowerBI_Screenshots/Sales.png)

Customer Analysis: 

![Customer Analysis](screenshots/PowerBI_Screenshots/Customer.png)

Regional Performance: 

![Regional Performance](screenshots/PowerBI_Screenshots/Region.png)

**Notebook Analysis:**
![Monthly Sales Trends](screenshots/Notebook_Screenshots/Monthly_Sales_Trends.png)

![Monthly Profit Trends](screenshots/Notebook_Screenshots/Monthly_Profit_Trends.png)

![Sales by Category](screenshots/Notebook_Screenshots/Sales_by_Category.png)

![Profit by Category](screenshots/Notebook_Screenshots/Proft_by_Category.png)

![Sales by Region](screenshots/Notebook_Screenshots/Sales_by_Region.png)

![Top 10 Products by Sales](screenshots/Notebook_Screenshots/Top_10_Products_by_Sales.png)

![Discount vs Profit](screenshots/Notebook_Screenshots/Discount_vs_Profit.png)


## Acknowledgments

**Dataset**: Sample Superstore
**Tools**: Python, SQL Server, Power BI, Plotly
