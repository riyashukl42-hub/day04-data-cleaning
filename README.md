# Day 04 — Data Cleaning Deep Dive

## Problem statement
How do you systematically identify and fix every data quality issue in a real-world dataset — and write cleaning logic that can be reused on future projects?

## Dataset
- Source: Kaggle — Customer Personality Analysis
- 2,240 customers · 29 columns · marketing campaign data

## What was cleaned
- Missing Income values → filled with median
- Duplicate rows → dropped
- Age and Income outliers → removed using IQR method
- Inconsistent text formats → standardised to Title Case
- Wrong data types → dates converted, numeric types enforced

## New features engineered
- Age (from Year_Birth)
- TotalSpend (sum of 6 product categories)
- Tenure_Years (customer relationship length)

## Project structure
day04-data-cleaning/
├── data/
│   ├── marketing_campaign.csv
│   └── marketing_campaign_clean.csv
├── charts/
├── src/
│   └── cleaning.py
└── day04_data_cleaning.ipynb

## Tools used
Python · Pandas · NumPy · Matplotlib · VS Code
