# E-commerce Orders: Data Cleaning & Transformation

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-Data%20Cleaning-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

A data cleaning and transformation project on an e-commerce orders dataset, built with Python, pandas and Matplotlib in Jupyter Notebook. The project covers duplicate removal, missing value analysis (column-wise and row-wise), data type correction, date standardization and validation of calculated fields.

## Table of Contents
- [Project Objective](#project-objective)
- [Dataset](#dataset)
- [Cleaning Workflow](#cleaning-workflow)
- [Missing Value Analysis](#missing-value-analysis)
- [Project Structure](#project-structure)
- [How to Run](#how-to-run)
- [Key Skills Demonstrated](#key-skills-demonstrated)
- [Author](#author)

## Project Objective
Raw order data often contains duplicates, missing values, inconsistent formats and incorrect calculations. This project turns the raw dataset into a clean, reliable dataset that is ready for analysis and reporting.

## Dataset
| Item | Details |
|------|---------|
| File | `ecommerce_orders.csv` |
| Rows (raw) | [add number] |
| Rows (cleaned) | [add number] |
| Key columns | order_id, customer_id, customer, product, category, quantity, unit_price, discount, line_total, order_date |

## Cleaning Workflow
| # | Column | Issue | Action |
|---|--------|-------|--------|
| 0 | All | Duplicate rows | Removed using `drop_duplicates()` |
| 1 | `product` | Extra spaces, inconsistent case, missing values | Trimmed, standardized to Title Case, missing set to `"Unknown"` |
| 2 | `customer_id` | Mixed / invalid types | Converted to nullable integer (`Int64`) |
| 3 | `category` | Missing and inconsistent values | Standardized text, missing set to `"Unknown"` |
| 4 | `discount` | Missing values, `%` symbols | Converted to numeric, missing set to `0.0` |
| 5 | `customer` | Name missing while `customer_id` exists | Recovered name by mapping from `customer_id` |
| 6 | `order_date` | Multiple date formats | Converted to a single format (`YYYY-MM-DD`) |
| 7 | `unit_price` | Currency symbols, commas, invalid values | Cleaned and converted to numeric, missing filled with product median |
| 8 | `line_total` | Values not matching the formula | Validated and corrected using `quantity × unit_price × (1 − discount)` |

## Missing Value Analysis
- Column-wise missing value summary table (count and percentage)
- Row-wise missing percentage per record
- Horizontal bar chart of missing values by column
- Histogram of row-wise missing value distribution

Results summary:
- Columns with the most missing values: [add column names]
- Rows with more than 50% missing values: [add number]
- Missing values after cleaning: [add number]

## Project Structure
```
Data Cleaning & Transformation/
├── Homework.ipynb          # Cleaning steps and homework tasks
├── new .ipynb              # Missing value analysis and visualizations
├── ecommerce_orders.csv    # Raw dataset
└── README.md


## How to Run
1. Clone the repository
   ```bash
   git clone https://github.com/Kaviii18/sales-data-cleaning-pandas.git
   cd sales-data-cleaning-pandas
   ```
2. Install the required libraries
   ```bash
   pip install pandas numpy matplotlib jupyter
   ```
3. Start Jupyter and open a notebook
   ```bash
   jupyter notebook
   ```
4. Run all cells in order (`Kernel → Restart & Run All`).

## Key Skills Demonstrated
- Data cleaning with pandas (`drop_duplicates`, `fillna`, `to_numeric`, `to_datetime`)
- Missing value analysis and visualization with Matplotlib
- Data type conversion and standardization
- Business rule validation (line total formula check)
- Version control with Git and GitHub

## Author
A.M.Kavindu Maleesha
GitHub: [@Kaviii18](https://github.com/Kaviii18)
