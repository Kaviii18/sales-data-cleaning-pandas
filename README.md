# sales-data-cleaning-pandas
Data cleaning and missing value analysis of a sales orders dataset using Python, pandas and matplotlib.

# Sales Data Cleaning with Pandas

## Overview
This project cleans a sales orders dataset using Python (pandas) in Jupyter Notebook,
and visualizes missing values using matplotlib.

## Tools Used
- Python 3
- pandas, numpy
- matplotlib
- Jupyter Notebook

## Cleaning Steps
1. Product column: trimmed spaces, standardized text, missing -> "Unknown"
2. Customer ID: converted to integer type (Int64), invalid values handled
3. Category: cleaned text, missing -> "Unknown"
4. Discount: converted to numeric, missing -> 0.0
5. Customer: filled missing names using Customer ID mapping
6. Order date: converted to one format (YYYY-MM-DD)
7. Unit price: removed symbols, converted to numeric, filled missing values
8. Line total: verified using the formula `quantity * unit_price * (1 - discount)`

## Missing Value Analysis
- Column-wise missing value summary table
- Row-wise missing percentage
- Bar chart and histogram visualizations

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook data_cleaning.ipynb
```

## Author
A.M.Kavindu Maleesha
