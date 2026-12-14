# Customer Churn Analysis

End-to-end customer churn analysis using Python, PostgreSQL, SQL, and Streamlit.

## Dashboard

- **Tableau Public:** [Customer Churn Analysis Dashboard](https://public.tableau.com/app/profile/ashish.sai.parikipandla/viz/CustomerChurnAnalysis_17923241466130/CustomerChurnAnalysisDashboard)

![Customer Churn Analysis Dashboard](screenshots/customer-churn-dashboard.png)

## Project Overview

This project analyzes telecom customer churn using the Telco Customer Churn dataset. It includes data cleaning, exploratory analysis, SQL-based business analysis, and a Streamlit app for interactive exploration.

## Repository Structure

```text
.
├── Customer_Churn_Analysis_Interview_Guide.pdf
├── data/
│   ├── raw/
│   │   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
│   └── processed/
│       └── telco_churn_clean.csv
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   └── 01_data_exploration.ipynb
├── python/
│   ├── data_cleaning.py
│   └── app.py
├── sql/
│   ├── 01_schema.sql
│   └── 02_business_analysis.sql
├── requirements.txt
└── LICENSE
```

## What’s Included

- **Data cleaning (`python/data_cleaning.py`)**: Cleans the raw Telco churn dataset (type fixes/validation) and exports a processed CSV.
- **SQL analysis (`sql/`)**:
  - `01_schema.sql`: Documents/inspects the `public.telco_customers` table.
  - `02_business_analysis.sql`: Business queries (overall churn, churn by contract type, etc.).
- **Notebooks (`notebooks/`)**: Data understanding and exploratory analysis.
- **Streamlit app (`python/app.py`)**: Interactive churn analytics dashboard powered by PostgreSQL + Plotly.
- **Tableau dashboard**: Interactive visual dashboard published on Tableau Public (link above).

## Tech Stack

- Python (pandas)
- PostgreSQL / SQL
- SQLAlchemy + psycopg
- Streamlit + Plotly
- Jupyter Notebooks
- Tableau Public

## Setup

1. Create and activate a virtual environment (optional but recommended).
2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

## Run the Data Cleaning Script

```bash
python python/data_cleaning.py
```

This reads the raw dataset from `data/raw/` and writes the cleaned output to `data/processed/telco_churn_clean.csv`.

## Run the Streamlit App

The Streamlit app (`python/app.py`) connects to a PostgreSQL database.

- Configure the database connection via Streamlit secrets (`.streamlit/secrets.toml`):

  ```toml
  [database]
  user = "YOUR_USER"
  password = "YOUR_PASSWORD"
  host = "localhost"
  port = 5432
  database = "churn_db"
  ```

- Then run:

  ```bash
  streamlit run python/app.py
  ```

## Data

- Raw dataset: `data/raw/WA_Fn-UseC_-Telco-Customer-Churn.csv`
- Cleaned dataset: `data/processed/telco_churn_clean.csv`

## License

This project is licensed under the terms of the [LICENSE](LICENSE) file.
