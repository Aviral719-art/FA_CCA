# Financial Analytics (BCB701) CCA

**A Cloud-Data Mini-Project: Analysing an Equity Portfolio in Snowflake**

Aviral Shrivastava | USN 1BY23CB007 | Roll number R = 7  
Dept. of CSBS, BMSIT&M, Bengaluru | AY 2026-27

## Basket
SBIN, NESTLEIND, BAJAJFINSV, SBILIFE, PNB (NSE) and XRP-USD, with NIFTY 50 as benchmark.
Window: 1 November 2022 to 31 October 2025, daily data from Yahoo Finance (adjusted).

## Files
| File | What it is |
|---|---|
| `Aviral_1BY23CB007_CCA_Report.pdf` | Final report |
| `Aviral_1BY23CB007_queries.sql` | Snowflake worksheet with all queries |
| `all_prices.csv` | Price data for all seven instruments (5,548 rows) |
| `Outputs/Graphs/` | Charts used in the report |
| `Outputs/Tables/` | Snowflake result screenshots |
| `*.ipynb` | Colab notebook: data download, Snowflake load and charts |

Colab: https://colab.research.google.com/drive/1ieCoPUg6yXqu51nbali0cP4vvz9Be4Ox?usp=sharing

## How to run
1. Run the notebook up to the upload step to create `ALL_PRICES` in Snowflake.
2. Run the SQL file in a Snowflake worksheet.
3. Run the remaining notebook cells for the charts.
