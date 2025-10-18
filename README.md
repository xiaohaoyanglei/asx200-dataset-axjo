# ASX200 Daily OHLCV (5y + 1y) — CSV Snapshot

Clean, ready-to-use CSV snapshots of the **S&P/ASX 200 index (^AXJO)** with daily **OHLCV** data.
This repository provides a **five-year** history and a **one-year** subset for quick analysis, visualization,
and reproducible examples in R/Python.

- Coverage: **2020-10-13 → 2025-10-13** (5y) and the most recent **1y** subset.
- Schema: `date, open, high, low, close, adj_close, volume` (UTC dates; trading days only).
- Provenance: Derived from **Yahoo Finance** historical series for `^AXJO` and frozen as CSV snapshots.
- Integrity: SHA-256 checksums included below.
- Status: **Static snapshot v1.0** (released 2025-10-18).

> **Disclaimer** — Market data are provided for information/educational use only and do **not** constitute financial advice.
Please review the original data source’s terms of use before downstream redistribution.

## Files

- `asx200_axjo_5y.csv` — Five-year daily OHLCV (≈1,265 rows × 7 columns).
- `asx200_axjo_1y.csv` — One-year subset (≈250 rows × 7 columns).
- `Lei_35807571_Assignment3_demo_patched.Rmd` — Optional R demo for loading/plotting (figures as PNG).

## Column definitions

| column     | type   | description                                  |
|------------|--------|----------------------------------------------|
| `date`     | date   | Trading day (YYYY-MM-DD, UTC)                |
| `open`     | double | Opening level                                 |
| `high`     | double | High                                          |
| `low`      | double | Low                                           |
| `close`    | double | Close                                         |
| `adj_close`| double | Close adjusted for splits/dividends (if any)  |
| `volume`   | double | Reported index volume (if available)          |

## Quick start

### R

```r
library(readr); library(dplyr); library(ggplot2)
df <- read_csv("asx200_axjo_5y.csv")
glimpse(df)
ggplot(df, aes(date, close)) + geom_line() +
  labs(title="ASX200 Close — Last 5 Years", x="Date", y="Close")
```

### Python

```python
import pandas as pd
df = pd.read_csv("asx200_axjo_5y.csv", parse_dates=["date"])
print(df.describe())
df.plot(x="date", y="close", title="ASX200 Close — Last 5 Years")
```

## Integrity (SHA-256)

- `asx200_axjo_5y.csv` — 53cfd5e0cc339430dfd5209222a7777d2eaebaec0bf9584f7aaaa090bda4f823
- `asx200_axjo_1y.csv` — 591ab67ca81639f0e451970ee5ad94185ad586545fae453fc3db4233db1ea43a

To verify on macOS/Linux:
```bash
shasum -a 256 asx200_axjo_5y.csv
shasum -a 256 asx200_axjo_1y.csv
```
On Windows (PowerShell):
```powershell
Get-FileHash .\asx200_axjo_5y.csv -Algorithm SHA256
Get-FileHash .\asx200_axjo_1y.csv -Algorithm SHA256
```

## Reproducing the snapshot

### R (tidyquant)
```r
# install.packages("tidyquant"); library(tidyquant)
axjo <- tidyquant::tq_get("^AXJO", from = "2020-10-13")
readr::write_csv(axjo, "asx200_axjo_5y.csv")
```

### Python (yfinance)
```python
# pip install yfinance pandas
import yfinance as yf, pandas as pd
df = yf.download("^AXJO", period="5y", interval="1d", auto_adjust=False, progress=False)
df = df.reset_index().rename(columns={"Date":"date","Open":"open","High":"high","Low":"low","Close":"close","Adj Close":"adj_close","Volume":"volume"})
df.to_csv("asx200_axjo_5y.csv", index=False)
```

## Citation

> Yahoo Finance. *S&P/ASX 200 (^AXJO) — Historical Data.* Accessed programmatically for research and education.

## License

- **Code/Documentation**: MIT License (see `LICENSE`).
- **Data**: Provided “as is” for informational/educational purposes. Rights in the underlying market data remain with their respective owners.
