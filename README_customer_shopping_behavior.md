# Customer Shopping Behavior Analysis

## Overview
This project analyzes customer shopping behavior using transactional data from **3,900 purchases** across multiple product categories. The objective is to turn raw customer and transaction data into business insights that can support decision-making in areas such as marketing, customer retention, product strategy, and subscription growth.

The project follows a full analytics workflow:
- loading and preparing data in **Python**
- performing **exploratory data analysis (EDA)**
- cleaning and transforming the dataset
- running business-focused **SQL queries** in a relational database
- building an interactive **Power BI dashboard**
- summarizing findings in a written report and presentation deck

This repository is designed to showcase practical data analytics skills across Python, SQL, data visualization, and business communication.

## Dataset
The dataset contains customer shopping records with variables related to:
- customer demographics such as age, gender, location, and subscription status
- purchase details such as item purchased, category, season, size, and purchase amount
- shopping behavior such as discount usage, purchase frequency, shipping type, review rating, and previous purchases

### Dataset Summary
- **Rows:** 3,900
- **Columns:** 18 in the raw dataset
- **Source file:** `customer_shopping_behavior.csv`
- **Missing values identified:** 37 values in the `Review Rating` column

## Tools and Technologies
- **Python** — data loading, cleaning, transformation, and EDA
- **Pandas** — data manipulation and preprocessing
- **Jupyter Notebook** — analysis workflow and documentation
- **SQLAlchemy / psycopg2** — database connection and data loading from Python
- **PostgreSQL / MySQL / SQL Server** — SQL-based business analysis
- **Power BI** — interactive dashboard development
- **Microsoft Word / PDF** — written report documentation
- **Gamma** — presentation design and slide deck generation

## Project Workflow

### 1. Data Loading and Initial Exploration
The dataset was imported into Python using Pandas. Initial exploration was carried out to understand the structure, data types, and descriptive statistics of the dataset.

Main tasks completed:
- loaded the CSV dataset into a DataFrame
- checked data types and completeness using `df.info()`
- reviewed summary statistics using `df.describe()`
- inspected missing values across all columns

### 2. Data Cleaning
The dataset was cleaned to improve consistency and readiness for analysis.

Main cleaning steps:
- identified missing values in the `Review Rating` column
- imputed missing review ratings using the **median rating within each product category**
- standardized column names into **snake_case** format for easier querying and documentation
- checked for redundant columns
- removed `promo_code_used` after verifying overlap with `discount_applied`

### 3. Feature Engineering
Additional features were created to improve business analysis.

Derived features include:
- **age_group** — created by grouping customers into age-based segments
- **purchase_frequency_days** — created by mapping purchase frequency labels to estimated day intervals

### 4. Database Integration
After cleaning, the processed dataset was loaded into a SQL database table for structured querying.

Typical workflow:
- connect Python to a relational database server
- push the cleaned DataFrame into a table named `customer`
- use SQL for business question analysis

Although the project can conceptually be adapted to **PostgreSQL, MySQL, or SQL Server**, the included files show implementation using **PostgreSQL**.

### 5. SQL Analysis
Business questions were answered using SQL queries on the cleaned dataset.

Example analysis areas included:
- revenue by gender
- high-spending discount users
- top-rated products
- shipping type and spend comparison
- subscriber vs. non-subscriber behavior
- discount-dependent products
- customer segmentation
- top products within each category
- repeat buyer subscription patterns
- revenue contribution by age group

### 6. Dashboard Development
An interactive dashboard was built in **Power BI** to communicate insights visually. The dashboard helps present patterns in customer spending, product performance, customer segments, and subscription-related behavior in a format suitable for business stakeholders.

### 7. Reporting and Presentation
The final insights were compiled into:
- a written report documenting the analysis, methods, and recommendations
- a presentation deck prepared for stakeholder-style communication

## Key Business Questions Answered
This project addresses questions such as:
- Which customer groups generate the most revenue?
- Do subscribers spend more than non-subscribers?
- Which products receive the highest ratings?
- Which products rely most heavily on discounts?
- Are repeat buyers more likely to subscribe?
- Which age groups contribute the most revenue?
- Which products perform best within each category?

## Dashboard
The Power BI dashboard is intended to provide a quick and interactive view of the main business insights from the project.

Key dashboard themes include:
- customer demographics
- revenue patterns
- subscription behavior
- product performance
- shipping and discount trends
- customer segmentation

Included dashboard file:
- `customer_behavior_dashboard.pbix`

## Results and Insights
The project highlights several practical business insights, including:
- spending differences across customer segments
- the value of subscription-based customers
- the performance of top-rated and most-purchased products
- the relationship between discount usage and product demand
- the contribution of age groups and shipping preferences to overall revenue

These findings can support decisions related to:
- targeted marketing
- loyalty program design
- discount strategy
- product promotion
- customer retention initiatives

## Business Recommendations
Based on the analysis, the following recommendations were proposed:
- promote stronger subscription benefits to increase subscriber conversion
- reward repeat buyers through loyalty initiatives
- review discount strategy to balance sales growth with margins
- feature top-rated and best-selling products in campaigns
- target high-value customer groups with more focused marketing efforts

## Project Files
The project package includes the following key files:
- `customer_shopping_behavior.csv` — raw dataset
- `Customer_Shopping_Behavior_Analysis.ipynb` — Python notebook for EDA and preprocessing
- `customer_shopping_behavior.sql` — SQL queries used for business analysis
- `customer_behavior_dashboard.pbix` — Power BI dashboard file
- `Customer_Shopping_Behavior.docx` / `Customer_Shopping_Behavior.pdf` — written report
- `Customer-Shopping-Behaviour-Analysis.pptx` — presentation deck

## How to Run

### Python Analysis
1. Make sure Python 3 is installed.
2. Install the required libraries:
   ```bash
   pip install pandas sqlalchemy psycopg2-binary jupyter
   ```
3. Place the dataset file in the same folder as the notebook.
4. Open and run:
   ```bash
   jupyter notebook
   ```
5. Run the notebook `Customer_Shopping_Behavior_Analysis.ipynb` step by step.

### SQL Analysis
1. Create a database in your SQL environment.
2. Load the cleaned dataset into a table named `customer`.
3. Open the SQL script:
   - `customer_shopping_behavior.sql`
4. Run the queries to reproduce the business analysis.

### Power BI Dashboard
1. Open `customer_behavior_dashboard.pbix` in Power BI Desktop.
2. Refresh the data source if needed.
3. Explore the dashboard visuals and filters.

## Recruiter Summary
This project demonstrates end-to-end data analytics capabilities, including:
- data cleaning and preprocessing in Python
- exploratory data analysis
- SQL-based business querying
- dashboard creation in Power BI
- business storytelling through reports and presentations

It is a practical example of how technical analysis can be translated into clear business insights.

## Future Improvements
Possible next steps for this project include:
- adding predictive models for customer segmentation or purchase behavior
- automating data refresh pipelines
- expanding the dashboard with drill-through and advanced KPI tracking
- deploying the project as a portfolio case study on GitHub or a personal website

## Author
Prepared as a data analytics project focused on customer shopping behavior, business insight generation, and dashboard-based reporting.
