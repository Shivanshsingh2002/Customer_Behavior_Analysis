# 📊 Customer Behavior Analysis | End-to-End Data Analytics Project

## 1. Overview

This project demonstrates an end-to-end data analytics workflow, transforming raw data into meaningful business insights using Python, SQL, and Power BI.

The objective is to analyze customer behavior, identify trends and patterns, solve business-related questions, and present actionable insights through an interactive Power BI dashboard.

The project covers the complete analytics lifecycle, from data loading and cleaning to SQL analysis and data visualization.

## 2. Dataset

- **Dataset Name:** Customer Behavior Analysis
- **File Format:** CSV / Excel
- **Description:** The dataset contains customer-related information used to analyze purchasing patterns, preferences, and behavioral trends.
- **Objective:** Extract meaningful insights and identify important customer trends to support data-driven decision-making.

## 3. Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data loading, cleaning, and analysis |
| Pandas & NumPy | Data manipulation and preprocessing |
| Matplotlib & Seaborn | Exploratory Data Analysis (EDA) |
| PostgreSQL / MySQL / SQL Server | Database management and SQL analysis |
| Power BI | Interactive dashboard development |
| Microsoft Excel | Data inspection and validation |
| Git & GitHub | Version control and project documentation |

## 4. Project Workflow

### Step 1: Data Loading
- Imported the dataset into Python using Pandas.
- Examined the dataset structure, dimensions, and data types.
- Identified important columns and business attributes.

### Step 2: Exploratory Data Analysis (EDA)
- Analyzed numerical and categorical variables.
- Identified patterns, trends, and distributions.
- Checked missing values, duplicate records, and outliers.
- Used visualizations to understand relationships between variables.

### Step 3: Data Cleaning & Feature Engineering
- Handled missing and duplicate values.
- Corrected inconsistent data types and formats.
- Identified and treated outliers where appropriate.
- Created new features to improve analytical insights.
- Prepared a clean dataset for further analysis.

### Step 4: SQL Analysis
- Loaded the cleaned dataset into PostgreSQL / MySQL / SQL Server.
- Performed data analysis using SQL queries.
- Used JOINs, GROUP BY, subqueries, CTEs, and window functions.
- Answered business questions using structured queries.
- Identified key metrics and performance trends.

### Step 5: Power BI Dashboard
- Connected Power BI to the analyzed dataset.
- Created meaningful KPIs and interactive visualizations.
- Developed charts, tables, and slicers.
- Designed an interactive dashboard to communicate business insights.

## 5. Dashboard Preview

The Power BI dashboard provides an interactive view of important customer metrics, purchasing trends, and behavioral patterns.

### Dashboard Highlights
- Key Performance Indicators (KPIs)
- Customer purchasing behavior analysis
- Customer segmentation and category-wise comparisons
- Sales and revenue trends
- Interactive filters and slicers
- Business insights and recommendations

![Power BI Dashboard](images/dashboard.png)

## 6. Key Results & Insights

The analysis focuses on identifying meaningful customer behavior patterns and generating actionable business insights.

### Key Findings
- Identified important customer purchasing trends.
- Analyzed customer behavior across different categories.
- Discovered relationships between customer attributes and purchasing patterns.
- Evaluated business performance using SQL-based metrics.
- Presented findings through an interactive Power BI dashboard.

**Business Recommendations:** Based on the analytical findings, recommendations are provided to improve customer engagement, understand purchasing preferences, and support better business decisions.

## 7. Project Structure

```text
Customer_Behavior_Analysis/
│
├── Dataset/
│   └── raw_data.csv
│
├── Python/
│   ├── data_loading.ipynb
│   ├── EDA.ipynb
│   └── data_cleaning.ipynb
│
├── SQL/
│   └── analysis_queries.sql
│
├── PowerBI/
│   └── dashboard.pbix
│
├── images/
│   └── dashboard.png
│
└── README.md
```

## 8. How to Run

### Prerequisites
- Python 3.x
- Jupyter Notebook
- PostgreSQL / MySQL / SQL Server
- Power BI Desktop

### Step 1: Clone the Repository

```bash
git clone https://github.com/Shivanshsingh2002/Customer_Behavior_Analysis.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Customer_Behavior_Analysis
```

### Step 3: Install Python Libraries

```bash
pip install pandas numpy matplotlib seaborn sqlalchemy jupyter
```

### Step 4: Run Python Notebooks

```bash
jupyter notebook
```

Run the notebooks in the following order:

1. Data Loading
2. Exploratory Data Analysis
3. Data Cleaning & Feature Engineering

### Step 5: Perform SQL Analysis

- Create a database in your preferred SQL platform.
- Import the cleaned dataset.
- Execute the SQL queries available in the `SQL` folder.

### Step 6: Open Power BI Dashboard

- Open the `.pbix` file using Power BI Desktop.
- Configure the database connection if required.
- Refresh the dataset to explore the dashboard.

## 9. Author

**Shivansh Singh**

Aspiring Data Analyst | Python | SQL | Power BI

- **GitHub:** [Shivansh Singh](https://github.com/Shivanshsingh2002)
- **LinkedIn:** [Shivansh Singh](https://www.linkedin.com/in/shivansh-singh-088649240/)

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback.

**Project Focus:** Data Cleaning | EDA | Feature Engineering | SQL Analytics | Power BI | Business Intelligence
