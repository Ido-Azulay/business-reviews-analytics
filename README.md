# Business Reviews Analytics

An academic data analytics project developed for a Big Data Analysis elective as part of my B.Sc. in Computer Science.

The project explores relationships between business characteristics, customer reviews, ratings, and business closure using Python and SQL.

It combines data processing, analytical SQL queries, database integration, and interactive data visualisation.

## Tech Stack

- **Programming:** Python, SQL
- **Data Processing:** Pandas, DuckDB
- **Database:** SQLite
- **Data Visualisation:** Streamlit, Matplotlib, Seaborn

## Project Overview

The project consists of two main components:

### 1. Data Processing — `finalProjectBD.py`

- Reads business and customer review datasets.
- Creates sample CSV files for analysis.
- Loads and processes data using DuckDB.
- Executes analytical SQL queries.
- Exports processed results to SQLite.

### 2. Interactive Dashboard — `BDprojectDashboard.py`

An interactive Streamlit dashboard presenting analytical results, including:

- Business survival and closure rates.
- Fast-food versus restaurant comparisons.
- Customer review ratings by time of day.
- Relationships between humour in reviews, ratings, and business outcomes.

## Running the Dashboard

Ensure Python is installed before proceeding.

**1. Clone the repository:**

```bash
git clone https://github.com/Ido-Azulay/business-reviews-analytics.git
cd business-reviews-analytics
```

**2. Install the required dependencies:**

```bash
pip install -r requirements.txt
```

**3. Launch the Streamlit dashboard:**

```bash
streamlit run BDprojectDashboard.py
```

The dashboard uses the included `db_results.sqlite` database, which contains previously generated analytical results.

## Data and Reproducibility

The original business and customer review datasets are not included in this repository.

The data processing script currently references local Windows file paths. Reproducing the complete data processing pipeline requires access to the original datasets and adjustments to these paths.

## Known Limitations & Future Improvements

- Make dataset and database paths configurable.
- Improve cross-platform compatibility.
- Improve reproducibility of the complete data processing pipeline.
- Introduce automated data validation and testing.
