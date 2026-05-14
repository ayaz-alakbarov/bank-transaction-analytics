# Bank Transaction Analytics

## Overview
End-to-end analysis of 2,512 bank transactions covering January 2023 to January 2024. 
The project identifies monthly spending patterns, transaction type breakdowns, 
and flags anomalous transactions using statistical outlier detection.

## Tools Used
- **PostgreSQL + DBeaver** — data storage and SQL analysis
- **Python (pandas, matplotlib, seaborn)** — data cleaning, analysis and anomaly detection
- **Tableau Public** — interactive dashboard

## Key Findings
- Debit transactions account for ~77% of total transaction volume
- 121 anomalous transactions detected with Z-score above 2.0, highest Z-score of 5.55
- Transaction volume peaked in September 2023 at $72,832

## Techniques Demonstrated
- SQL window functions for running balance calculation
- CTE-based anomaly detection using standard deviation
- Z-score outlier flagging in Python
- Interactive Tableau dashboard with cross-sheet filtering

## Dashboard
[View Live Dashboard](https://public.tableau.com/app/profile/ayaz.alakbarov/viz/Book1_17780959073980/BankTransactionAnalytics)

## Project Structure
- /sql — three analytical SQL queries
- /notebooks — Jupyter notebook with full Python analysis
- transactions_clean.csv — cleaned dataset exported for Tableau