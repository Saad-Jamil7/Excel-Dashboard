Supermarket Sales Analysis
📊 Dataset Overview
This repository contains analysis of supermarket sales data from January to March 2019 across three branches in Myanmar (Yangon, Mandalay, Naypyitaw). The dataset includes 405 transactions with detailed customer and product information.

📁 Files
supermarket_sales_-_Sheet1.xlsx - Original Excel file with two sheets:

Pivot Sheet: Summary statistics and KPIs

Raw Data: 405 transaction records with 22+ columns

🔑 Key Features
Total Revenue: $322,966.75

Time Period: Jan-Mar 2019

Locations: 3 cities in Myanmar

Transaction Count: 405 records

Product Lines: 6 categories (Food & Beverages, Sports & Travel, etc.)

🛠️ Technologies Used
Python (Pandas, NumPy)

Data Visualization (Matplotlib, Seaborn)

Jupyter Notebooks

Excel for initial data exploration

📈 Analysis Performed
Revenue Analysis - Monthly trends, branch performance

Customer Insights - Member vs. Normal, gender-based spending

Product Analysis - Best-selling categories, profitability

Time Analysis - Peak shopping hours, day-of-week patterns

Payment Analysis - Method preferences and trends

🚀 Quick Start
python
import pandas as pd

# Load the data
df = pd.read_excel('supermarket_sales_-_Sheet1.xlsx', sheet_name=1)
pivot = pd.read_excel('supermarket_sales_-_Sheet1.xlsx', sheet_name=0)

# Basic stats
print(f"Total Revenue: ${df['Total'].sum():,.2f}")
print(f"Average Rating: {df['Rating'].mean():.2f}")
📊 Sample Insights
Highest Revenue Month: January ($116,291.87)

Most Popular Payment: Cash (34.7% of transactions)

Top Product Line: Food & Beverages ($56,144.84)

Average Customer Rating: 7.0/10

🎯 Use Cases
Retail analytics and sales forecasting

Customer behavior analysis

Inventory optimization

Market basket analysis

Business intelligence dashboards

📝 Notes
Dataset contains clean, structured data with no missing values

Includes derived time-based features (hour, weekday, month)

Fixed 5% tax rate across all transactions

Gross margin percentage is consistent (4.76%)

*Data Source: Supermarket Sales Dataset (Jan-Mar 2019, Myanmar)*
Last Updated: 2024

