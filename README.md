#Retail Intelligence: From Raw Data to Actionable Business Insights | Python, SQL, Power BI & AI

End-to-end analysis of 3,900 retail purchases using Python (VS Code), Microsoft SQL Server and Power BI to understand spending patterns, customer segments, product preferences and subscription behavior.

Customer Behavior Dashboard

Dataset
3,900 rows and 18 columns
Customer: age, gender, location, subscription status
Purchase: item, category, amount, season, size, color
Behavior: discount applied, promo code used, previous purchases, purchase frequency, review rating, shipping type
37 missing values in review rating
Workflow
1. Data preparation (Python)
Loaded and explored the data with pandas (df.info(), df.describe())
Filled missing review ratings with the median rating of each category
Renamed columns to snake_case
Created age_group and purchase_frequency_days columns
Dropped promo_code_used as redundant with discount_applied
Loaded the cleaned data into SQL Server using SQLAlchemy and pyodbc
2. Business analysis (SQL Server)
Revenue by gender
Discount users with above-average spend
Top 5 products by review rating
Standard vs. Express shipping spend
Subscribers vs. non-subscribers
Most discount-dependent products
Customer segmentation (New, Returning, Loyal)
Top 3 products per category
Repeat buyers and subscriptions
Revenue by age group
3. Dashboard (Power BI)

Interactive view of customer count, average purchase amount, average rating, and revenue and sales by category and age group, with slicers for subscription status, gender, category and shipping type.

Key Insights
Male customers generated about 68% of revenue (157,890 of 233,081)
About 80% of customers (3,116) are in the Loyal segment
Only 27% of customers subscribe, and the rate is about the same among repeat buyers
Young Adults are the top revenue age group (62,143)
Clothing leads all categories in revenue and sales
Gloves have the highest average rating (3.86)
About half of Hat purchases used a discount
Recommendations
Promote exclusive benefits to increase subscriptions
Reward repeat buyers through loyalty programs
Review the discount policy to protect margins
Highlight top-rated and best-selling products in campaigns
Target high-revenue age groups and express-shipping users
How to Run
Install the libraries: pip install pandas pyodbc sqlalchemy
Install SQL Server and ODBC Driver 17, then create a database named customer_behaviour
In the Python script, set server to your own SQL Server name
Run the script to clean and load the data
Run the SQL queries in SSMS, then open the dashboard in Power BI Desktop
Author

R V R Sirisha · LinkedIn
