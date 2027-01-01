# HOSE daily panel, 5 January 2015 to 10 November 2026

Includes delisted and transferred stocks, for the period each was listed on HOSE.
Rows are trading days and columns are tickers. Missing or suspended days are left
empty; nothing is interpolated.

| File | Content | Source |
|---|---|---|
| `prices.csv` | Adjusted closing prices | VCI via vnstock 5.2.2 |
| `volumes.csv` | Matched trading volume | VCI via vnstock |
| `values.csv` | Approximate traded value (price x volume) | derived |
| `security_master.csv` | One row per HOSE listing interval: dates, exchanges, reason | HOSE, Vietstock, VCI |
| `missing_tickers.csv` | Tickers without an adjusted price history | |
| `QA.md` | Data quality report (in Vietnamese) | |
| `ENV.json` | Sources, retrieval times, package versions | |
