# Data Analysis & Pandas Projects

This repository contains two Python data analysis projects using **Pandas**, **NumPy**, **Matplotlib**, **Seaborn**, and **Scikit-learn**.

---

## 1. Pandas Programs

### Description
This project contains 13 Python programs using Pandas and NumPy.

### Topics Covered
- DataFrame creation
- Row and column sum
- Handling missing values
- Grouping and aggregation
- Merging DataFrames
- MultiIndex
- Applying functions
- Lambda functions
- Text operations

### Conclusion
These programs help to understand basic Pandas operations.

---

## 2. Exploratory Data Analysis & Feature Engineering for Flight Price Prediction

### Description
An end-to-end Exploratory Data Analysis (EDA) and Feature Engineering workflow on the Flight Price Prediction dataset (`economy.csv` and `business.csv`, 300,261 combined records) to inspect data quality, uncover pricing patterns, and prepare a clean, model-ready dataset (`flight_price_cleaned_engineered.csv`)[cite: 1].

### Tasks & Topics Covered
- **Task 1 – Data Loading and Initial Inspection:** Loading and combining datasets, inspecting shapes, data types, non-null counts, and summary statistics.
- **Task 2 – Data Quality Assessment:** Checking missing values, removing exact duplicate records, cleaning comma-formatted prices, inspecting malformed durations, and analyzing price outliers using IQR.
- **Task 3 – Exploratory Data Analysis (EDA):** Visualizing price distributions and relationships across airlines, cabin class (`Economy` vs. `Business`), source/destination cities, number of stops, flight duration, departure hour, and journey dates.
- **Task 4 – Date and Time Feature Engineering:** Extracting numeric day, month, year, departure hour/minute, and arrival hour/minute components and removing raw date/time strings.
- **Task 5 – Stops and Duration Transformation:** Mapping stop descriptions (`non-stop`, `1-stop`, `2+-stop`) to ordinal numbers and converting duration strings into total elapsed minutes (`duration_minutes`).
- **Task 6 – Categorical Feature Encoding:** Applying One-Hot Encoding (`OneHotEncoder`) to nominal features (`airline`, `from`, `to`, `class`) while preserving row alignment and keeping `price` unencoded.
- **Task 7 – Final Dataset Validation:** Verifying zero missing values, zero remaining object/string columns, exact row preservation (300,259 rows, 32 columns), and exporting the final dataset to CSV.

### Conclusion
This project demonstrates how raw, inconsistently formatted flight-listing data can be systematically audited, visualized, cleaned, and transformed into a purely numeric, analysis-ready dataset for machine learning prediction tasks.
