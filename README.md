# data-analysis-and-data-cleaning
# Customer Data Cleaning and Analysis

Homework assignment for **Data Analysis & Data Cleaning** (Sessions 6, 7 and 8): NumPy, Pandas DataFrames, and handling messy data.

**Name:** Tejashwini Ajmera  
**Roll Number:** CH24B029  
**Department:** Chemical Engineering, IIT Madras

## Dataset

A **synthetic customer dataset** created for practice. It contains no real customer information. The notebook generates it automatically, so no separate upload is needed.

Columns: `Customer_ID`, `Name`, `Age`, `City`, `Join_Date`, `Annual_Spend`, `Gender`, `Email`

## What the notebook does

1. Explores the data
2. Handles missing values (median for `Age`, mode for `City`, unknown emails left blank)
3. Removes duplicate records
4. Fixes inconsistent text, gender labels, currency values and date formats
5. Detects outliers using the IQR method
6. Analyses annual spend with NumPy
7. Compares the data before and after cleaning

## Results

| Metric | Before | After |
|---|---|---|
| Rows | 27 | 25 |
| Missing values | 7 | 2 |
| Duplicate records | 2 | 0 |

Two potential outliers were found (an annual spend of ₹1,50,000 and an age of 41). Both were retained because they are plausible values.

## Files

- `session_8_data_cleaning_tejashwini.ipynb`: the complete notebook with outputs

## How to run

Open the notebook in [Google Colab](https://colab.research.google.com/) and select **Runtime → Run all**.

It uses Python with NumPy, Pandas (2.0 or later) and Matplotlib. Running it creates `synthetic_customer_dataset.csv` and `cleaned_customer_dataset.csv`.
