# JAROT AI signal history

**Every past signal of [JAROT AI](https://jarot.ai/), free and open, as plain CSV.** One file per day, updated daily.

JAROT AI is an AI trading assistant that scans Binance USDT-M futures around the clock: about 50 top coins and 20 stock
contracts (US, Korea, Hong Kong). For every symbol it gives a side (`long`, `short` or `neutral`) and a strength from
0 to 100. This repository is the archive of those calls, kept unedited so anyone can check them.

| | |
|---|---|
| **What** | The first signal of every hour, for every symbol |
| **Since** | 2026-11-06 |
| **Update** | Once a day, shortly after midnight UTC (finished days only) |
| **Format** | CSV with a header row, UTF-8, times in UTC |
| **Cost** | Free. No key, no sign-up |

## Why it is public

Anyone can claim good signals afterwards. Here the calls are written down day by day, the wrong ones too, so you can
test them against real prices yourself before you trust them.

## Get the data

```bash
git clone https://github.com/jarot-all/toraj-ai.git
```

Later, `git pull` brings the new days.

```
signals/YYYY/MM/YYYY-MM-DD.csv   one finished day (UTC)
index.json                       every day in the repository, with its number of rows
```

## Columns

| Column | Meaning |
|---|---|
| `time_utc` | Time of the scan, UTC, ISO 8601. One row per symbol per hour: the first scan of that hour. |
| `symbol` | The symbol without `USDT`, e.g. `BTC`, `ETH`, `NVDA`. |
| `market` | `crypto`, `us`, `kr` or `hk`. |
| `signal` | `long`, `short` or `neutral`. |
| `strength` | 0 to 100. How strong the signal is. |
| `stage` | `neutral` (no call), `lean` (leans to one side) or `watch` (the bot was ready to trade it). |
| `price` | The futures price at the scan. |

A few rows of one day:

```csv
time_utc,symbol,market,signal,strength,stage,price
2026-12-06T00:00:16Z,BTC,crypto,neutral,48,neutral,43061.4
2026-12-06T00:00:16Z,ANT,us,long,58,lean,128.88
2026-12-06T00:00:16Z,INTC,us,short,56,lean,57.18
```

Most rows are `neutral`: the scan only takes a side when enough of its checks agree.

## Example: load everything with Python

```python
import glob
import pandas as pd

files = sorted(glob.glob("signals/*/*/*.csv"))
df = pd.concat((pd.read_csv(f, parse_dates=["time_utc"]) for f in files), ignore_index=True)

calls = df[df["signal"] != "neutral"]
print(len(df), "rows,", len(calls), "calls with a side")
print(calls.groupby(["market", "signal"]).size())
```

To test a call, compare its `price` with the price of the same symbol some hours later, which is in the later rows.

## Trades

The same repository keeps every closed trade of JAROT AI and of the paper bots: one CSV per bot and day in `trades/`,
and a daily summary of all bots in `trades/daily.csv`. Finished days only, times in UTC.

- **JAROT AI** (`trades/jarot-ai/`): real money, the trades of the [track record](https://jarot.ai/track-record/),
  results after fees. Past results do not promise future ones.
- **Paper bots** of [jarot.ai/bots](https://jarot.ai/bots/): paper money, no real order.

Columns and notes: [trades/README.md](trades/README.md).

## News headlines

Positive and negative headlines for coins and stocks, one CSV per finished day in `news/`. Neutral headlines are not
kept. Columns and notes: [news/README.md](news/README.md).

## Live data

This repository holds the past only. For now:

- [Live signals](https://jarot.ai/live-signals/) on the site
- [API](https://jarot.ai/developers/) at `api.jarot.ai`: the same fields as JSON, free key on every plan
- [Track record](https://jarot.ai/track-record/): the real trades of the bot, wins and losses

## Good to know

- A signal is the scan's reading of one moment. The bot trades only a small part of them, after more checks.
- Stages follow the rules of the strategy version of that day; versions are listed in the
  [changelog](https://jarot.ai/changelogs/).
- Stock contracts get signals at all hours, also while their home exchange is closed.
- Files of past days are not rewritten.

## Terms

Information only, not financial advice. A signal is not a promise of profit and many signals are wrong. Trading
futures can lose money; do your own research.

The data may be used freely, also in your own research and tools, with a link to https://jarot.ai/.
