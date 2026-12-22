# Online Retail Sales & Customer Segmentation Analysis

## Project Overview

This project explores the transactional data of a UK-based online retail business between December 2010 and December 2011.

The objective is to analyse sales performance, product trends, customer purchasing behaviour, and returns, and to identify customer segments using RFM (Recency, Frequency, Monetary) analysis.

The analysis uses Python for cleaning and analysis and Tableau for an interactive dashboard.

## Data source

[UCI Machine Learning Repository – Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail)

The dataset contains transactions from a UK-based online retailer between December 2010 and December 2011.

The original dataset contains 541,909 transaction records.

## Tools 

- Python (pandas, Matplotlib), Jupyter Notebook, Tableau

## Business Questions 

The analysis focuses on the following business questions:

1. How does revenue change over time?
2. Which products generate the highest revenue?
3. Which countries contribute most to revenue?
4. Who are the highest-value customers?
5. Which products have the highest return-to-sales ratios?
6. What are the busiest sales days and hours?
7. Which customer segments can be identified through RFM analysis?

## Approach

1. Cleaning: removed 5,268 duplicate rows, rows with no description and rows with a price of zero or less. Kept only product stock codes.
2. Returns: kept negative quantities to measure returns and net revenue.
3. Feature engineering: added revenue, month and day of week.
4. RFM segmentation: scored customers from 1 to 5 on recency, frequency and monetary value, then grouped them into six segments.
5. Dashboard: built KPI cards, monthly trend, top products, country map and customer segments in Tableau.

## Tableau Dashboard

[E-Commerce Retail Dashboard](https://public.tableau.com/shared/SF9S9NTFW?:display_count=n&:origin=viz_share_link)

## Limitations

- The dataset covers approximately one year of transactions.
- Some customer IDs are missing, so those transactions are excluded from customer-level RFM analysis.
- Returns recorded during the dataset period may relate to purchases made before the observation period.
- RFM segment definitions depend on the scoring thresholds and business rules selected.

## How to run

```
pip install pandas matplotlib openpyxl jupyter
jupyter notebook
```
Open the analysis notebook and run all cells.
