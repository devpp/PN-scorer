# PN Signals Scorer

A mobile-friendly screener scorecard for intraday options trading. Upload a screener CSV, and the app filters every stock through four hard gates, scores the survivors on the key indicators, compares the top picks, and lets you log your daily trades to review performance later.

Built to go with the **PN Supertrend + BB + RSI Signals** Pine Script v6 indicator (3-minute chart, Indian index and stock options on NSE). It runs entirely in your browser: **your CSV and history never leave your device.**

> Educational tool only. Not financial advice. Check the live chart, volume and option liquidity before acting.

**Live app:** `https://<your-username>.github.io/<repo-name>/`

---

## Features

- **Buy (CE) and Sell (PE) modes** with their own thresholds
- **Four hard gates**, then a **12-point score** on the key indicators
- **Tiers:** Top candidate, Watch, Skip, and near misses (3 of 4 gates)
- **Top pick vs next 2:** a hero card for the best stock, then the next two with differences shown as chips
- **KPI tiles and a gate funnel** showing where stocks drop out
- **History tab:** save the day's picks, tick the stocks you actually traded, record your entry and close, and see win rate and average return
- **Editable thresholds** and **column mapping** for different screener exports
- **Backup and restore** of your history as copyable text

---

## How the screening works

### 1. Gates (all four must pass)

| | Buy (CE) | Sell (PE) |
|---|---|---|
| RSI (5m) | above 70 | below 40 |
| Supertrend (5m) | close above | close below |
| Bollinger (5m) | close above upper band | close below lower band |
| Pivot | close above R1 | close below S1 |

Stocks passing 3 of 4 gates are shown as **near misses**, with the failed gate named.

### 2. Score (12 points)

| Check | Points |
|---|---|
| Price on the right side of the daily Supertrend | 3 |
| Stop distance to the 5m Supertrend: 1% or less (up to 1.5% gets 1) | 2 |
| Room to the daily Bollinger band of at least 2% | 1 |
| 5m ADX above 25 | 1 |
| Daily ADX above 20 | 1 |
| Traded value (volume x price) of at least 25 Cr | 1 |
| RSI not stretched (70 to 75 for buy, 30 to 40 for sell) | 1 |
| 5m Rate of Change of at least 1% in the trade direction | 1 |
| 5m Money Flow Index in range (60 to 80 for buy, 20 to 40 for sell) | 1 |

ROC and MFI only count if your CSV has those columns; the maximum score adjusts automatically. All thresholds are editable in the app.

### 3. Tiers

| Tier | Meaning |
|---|---|
| **Top candidate** | About 83% of the maximum or more (10 or more out of 12) |
| **Watch** | About 58% or more (7 to 9 out of 12). Needs extra confirmation |
| **Skip** | Below that |
| **Near miss / Fails a gate** | Did not pass all four gates |

---

## CSV format

Export your screener results with a header row. Columns are matched by header name, and you can correct any match under **Check column mapping**.

| Needed | Example header |
|---|---|
| Name, Price, Volume | `Name`, `Price`, `Volume` |
| Close (5 min) | `Close Price (5 Min)` |
| Supertrend, 5m and daily | `Supertrend (5 Min)`, `Supertrend` |
| Upper Bollinger, 5m and daily (lower for sell mode) | `Upper Bollinger Bands (5 Min)`, `Upper Bollinger Bands` |
| Pivot R1 (S1 for sell mode) | `Resistance 1 (Standard)` |
| RSI | `RSI (14, 5 Min)` |
| ADX, 5m and daily | `Average Directional Index (14, 5 Min)`, `Average Directional Index (14)` |
| Optional: ROC and MFI, 5m | `Rate of Change (12, 5 Min)`, `Money Flow Index (14, 5 Min)` |

---

## Using the app

1. Choose **Buy (CE)** or **Sell (PE)**.
2. Upload your CSV.
3. Read the top pick, the next two, and the full ranked list.
4. Tap **Save analysis**, and tick the stocks you traded.
5. At the end of the day, open **History**, then enter your actual entry and close (or upload an end-of-day CSV to fill closing prices), and tap **Save changes**.

---

## Deploy on GitHub Pages

The whole app is one file, so the repo only needs two files:

```
index.html   (the app)
README.md
```

1. Create a **public** repository.
2. Add the app file named **`index.html`** at the root of the repo.
3. Go to **Settings, then Pages**. Under Source choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. After a minute or two the app is live at `https://<your-username>.github.io/<repo-name>/`.
5. On your phone, open the link and use **Add to Home Screen**.

To update, edit `index.html` in the repo and commit. The site refreshes in about a minute.

---

## Data and privacy

- Your CSV is read in the browser and is never uploaded.
- History is saved in the browser's **localStorage** (key `pn_scorer_log_v1`), separately for each site address and each browser.
- Clearing site data, using private mode, or switching browser, device or domain means the history will not be there. Use **History, then Backup and restore** to copy it somewhere safe and paste it back to restore, for example when moving to a new phone.

There is no server or database. Everything is a single static page (`index.html`), so there is nothing to install or maintain.

---

## Limitations

- A screening aid, not a complete strategy: there is no fixed stop-loss or target, position sizing, or backtest.
- Signals depend on the quality and timing of your CSV export. The Price column is a snapshot at export time.
- Intraday option risks still apply: theta decay in squeezes, expiry-day volatility, and the need to cap risk per trade.

---

## Credits

Author: praveenbecks. Companion to the PN Supertrend + BB + RSI Signals Pine Script v6 indicator.
