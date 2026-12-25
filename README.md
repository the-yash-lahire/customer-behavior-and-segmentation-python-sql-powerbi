
# Customer Behavior & Segmentation Analysis Dashboard

_An end-to-end Data Analytics project to analyze customer purchasing behavior, identify customer segments, and generate actionable business insights using Python, PostgreSQL, SQL, and Power BI._

---

## 📌 Table of Contents
- <a href="#overview">Overview</a>
- <a href="#business-problem">Business Problem</a>
- <a href="#dataset">Dataset</a>
- <a href="#tools--technologies">Tools & Technologies</a>
- <a href="#project-structure">Project Structure</a>
- <a href="#data-cleaning--preparation">Data Cleaning & Preparation</a>
- <a href="#dashboard">Dashboard</a>
- <a href="#how-to-run-this-project">How to Run This Project</a>
- <a href="#final-recommendations">Final Recommendations</a>
- <a href="#author--contact">Author & Contact</a>

---
<h2><a class="anchor" id="overview"></a>Overview</h2>

- The Customer Behavior & Segmentation Analysis project focuses on understanding customer purchasing patterns, identifying customer segments, and analyzing factors influencing shopping behavior.
- The project uses a customer shopping behavior dataset containing 3,900 customer records and 18 attributes, including customer demographics, product preferences, purchase amounts, subscription status, discount usage, shipping preferences, and previous purchase history.
- The main objective is to transform raw customer data into meaningful business insights through an end-to-end data analytics workflow.

- Project Workflow:
- Python: Data exploration, cleaning, and preprocessing.
- PostgreSQL: Database integration and SQL-based business analysis.
- Power BI: Interactive dashboard development and data visualization.
- A major focus of this project is customer segmentation, classifying customers into New, Returning, and Loyal groups based on their previous purchase history.

---
<h2><a class="anchor" id="business-problem"></a>Business Problem</h2>

- Retail businesses need to understand customer behavior to improve customer retention, optimize marketing strategies, and make informed business decisions.
- Without proper customer analysis, businesses may face challenges in:
- Identifying new, returning, and loyal customers.
- Understanding customer purchasing patterns and preferences.
- Evaluating revenue contribution across product categories.
- Analyzing subscription and discount behavior.
- Identifying customer groups based on purchasing history.
- Developing targeted customer engagement and retention strategies.

- Objective: Analyze customer shopping data, identify meaningful customer segments, uncover purchasing patterns, and present actionable business insights through an interactive Power BI dashboard.

---
<h2><a class="anchor" id="dataset"></a>Dataset</h2>

- CSV file located in `/data/` folder customer_shopping_behavior

---

<h2><a class="anchor" id="tools--technologies"></a>Tools & Technologies</h2>

- Python: Data exploration and preprocessing
- Pandas: Data cleaning and manipulation
- Jupyter Notebook: Python development environment
- PostgreSQL: Database management and SQL analysis
- SQLAlchemy: Connecting Python with PostgreSQL
- SQL: Business analysis and customer segmentation
- Power BI: Interactive dashboard development
- DAX: Measures and KPI calculation

---
<h2><a class="anchor" id="project-structure"></a>Project Structure</h2>

```
customer-behavior-analysis/
│
├── README.md
├── .gitignore
├── requirements.txt
├── Customer_Behavior_Segmentation_Report.pdf
│
├── data/                              # Dataset
│   └── customer_shopping_behavior.csv
│
├── notebook/                          # Python notebooks
│   └── customer_behavior_analysis.ipynb
│
├── script/                            # SQL analysis scripts
│   └── customer_trend_analysis.sql
│
├── dashboard/                         # Power BI dashboard
│   └── customer_behavior_dashboard.pbix
│
└── image/                             # Dashboard screenshots
    └── customer_behavior_dashboard.png
```

---
<h2><a class="anchor" id="data-cleaning--preparation"></a>Data Cleaning & Preparation</h2>

- The project follows a structured end-to-end data analytics workflow.
- Step 1: Data Cleaning & Preprocessing – Python
- Loaded the raw dataset into Python using Pandas and performed data exploration and preprocessing.
- Activities included:
- Examining dataset structure, data types, and descriptive statistics.
- Identifying and handling missing values in customer review ratings.
- Standardizing column names.
- Creating age groups using quartile-based segmentation.
- Converting purchase frequency categories into approximate numerical day intervals.
- Reviewing discount and promotional code fields.
- Removing redundant information.
- Step 2: Database Integration – Python & PostgreSQL
- Established a connection between Python and PostgreSQL using SQLAlchemy.
- Loaded the cleaned dataset into a PostgreSQL database.
- Prepared the database for structured SQL queries and business analysis.
- Step 3: Data Analysis – PostgreSQL
- Performed SQL-based analysis to answer important business questions.
- Customer Revenue Analysis
- Compared total revenue generated by male and female customers.
- Identified customers who used discounts but spent above the average purchase amount.
- Product Performance Analysis
- Identified the five products with the highest average review ratings.
- Analyzed products with the highest discount usage percentages.
- Identified the top three most purchased products within each category.
- Subscription & Shipping Analysis
- Compared average purchase amounts between Standard and Express shipping.
- Evaluated spending and revenue differences between subscribers and non-subscribers.
- Analyzed subscription behavior among repeat buyers.
- Customer Segmentatio.
- Classified customers into New, Returning, and Loyal segments based on previous purchase history.
- Calculated the number of customers in each segment.
- Demographic Analysis
- Analyzed revenue contribution across different age groups.
- SQL Concepts Applied
- Aggregate Functions
- GROUP BY and ORDER BY
- CASE Statements
- Subqueries
- Common Table Expressions (CTEs)
- Window Functions
- Conditional Aggregation
- Step 4: Data Visualization – Power BI
- Loaded the analyzed data into Power BI and developed an interactive dashboard to present key metrics, customer distribution, and purchasing behavior.

---
<h2><a class="anchor" id="dashboard"></a>Dashboard</h2>

- Power BI Dashboard shows:
- Customer Behavior Dashboard
- The Power BI dashboard provides an interactive overview of customer purchasing behavior, customer distribution, and business performance.

- Dashboard Components
1. Key Performance Indicators (KPIs)
- Number of Customers: 3.9K
- Average Review Rating: 3.75
- Average Purchase Amount: $59.76
- Total Revenue: $233K

2. Subscription Status
- A donut chart showing the distribution of subscribed and non-subscribed customers.
- Yes: 27%
- No: 73%

3. Sales by Category
- A column chart comparing purchase counts across product categories.
- Clothing: 1,737
- Accessories: 1,240
- Footwear: 599
- Outerwear: 324

4. Revenue by Category
- A column chart highlighting the revenue contribution of each product category.
- Clothing: $104K
- Accessories: $74K
- Footwear: $36K
- Outerwear: $19K

5. Total Sales by Age Group
- A horizontal bar chart comparing purchase amounts across different age groups.

6. Revenue by Age Group
- Visualizes revenue contribution across customer age groups to identify the highest-contributing demographic segment.

7. Interactive Filters
- The dashboard includes slicers for:
- Subscription Status
- Gender
- Product Category
- Shipping Type

![Customer Behavior Dashboard](image/customer-behavior-and-segmentation-dashboard.png)

---
<h2><a class="anchor" id="how-to-run-this-project"></a>How to Run This Project</h2>

- Step 1: Clone the Repository
``` bash
git clone https://github.com/the-yash-lahire/Customer-Behavior-Analysis.git
```

- Navigate to the project folder:
``` bash
cd Customer-Behavior-Analysis
```

- Step 2: Install Required Python Libraries

``` pip install pandas numpy sqlalchemy psycopg2-binary jupyter ```

- Step 3: Run the Jupyter Notebook

- jupyter notebook
- Open Customer behaviour analysis.ipynb and execute the cells to explore the data cleaning and preprocessing workflow.

- Step 4: Configure PostgreSQL

- Create a PostgreSQL database.
- Update the database connection details in the notebook.
- Execute the Python database connection and data-loading cells.
- Verify that the cleaned dataset has been successfully loaded into PostgreSQL.
- Note: Use your own database credentials or environment variables. Do not upload passwords to GitHub.
- Step 5: Execute SQL Queries
- Open customer_trend_analysis.sql in PostgreSQL or pgAdmin.
- Execute the queries to explore:
- Customer segmentation.
- Revenue analysis.
- Product performance.
- Subscription behavior.
- Purchasing patterns.
- Step 6: Open the Power BI Dashboard
- Open Customer behaviour analysis Dashboard.pbix using Power BI Desktop to explore the interactive dashboard.
- If required, update the data source connection to match your local environment.

---
<h2><a class="anchor" id="final-recommendations"></a>Final Recommendations</h2>

- Key Results
- Processed and analyzed 3,900 customer records.
- Classified customers into New, Returning, and Loyal segments.
- Identified that approximately 79.9% of customer records belong to the Loyal segment.
- Identified Clothing as the highest revenue-generating product category.
- Evaluated customer spending patterns across demographics and subscription status.
- Developed an interactive Power BI dashboard to communicate analytical findings.

- Conclusion
- The analysis highlights the importance of customer segmentation in understanding purchasing behavior and supporting customer retention strategies.
- By combining Python, PostgreSQL, SQL, and Power BI, this project demonstrates how data analytics can help businesses identify customer patterns, evaluate product performance, and make more informed business decisions.

---
<h2><a class="anchor" id="author--contact"></a>Author & Contact</h2>

**Yash Lahire**  
Aspiring Data Analyst | Python | SQL | Power BI | Excel

📧 Email: businesswithyash30@gmail.com  
🔗 [LinkedIn](www.linkedin.com/in/yash-lahire)  
🔗 [Github](github.com/the-yash-lahire)
