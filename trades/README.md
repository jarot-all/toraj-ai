# Trades

**Every closed trade of [JAROT AI](https://jarot.ai/track-record/) and of the paper bots on
[jarot.ai/bots](https://jarot.ai/bots/), as plain CSV.** One file per bot and day, plus a daily summary. Wins and
losses both, unedited.

| | |
|---|---|
| **What** | Closed trades of JAROT AI (real money) and of every paper bot |
| **Update** | Once a day, shortly after midnight UTC (finished days only) |
| **Format** | CSV with a header row, UTF-8, times in UTC |
| **Cost** | Free. No key, no sign-up |

## Real money and paper money

`money` in `index.json` and in `daily.csv` says which one a bot trades.

- **`real`: JAROT AI** (`trades/jarot-ai/`). Real orders with real money on Binance USDT-M futures, the same trades
  as on the [track record](https://jarot.ai/track-record/). Results are after fees. Finished UTC days only; the
  running day and the open trades are on the site. Past results do not promise future ones.
- **`paper`: every other bot.** Simulated orders at real Binance futures prices, with fees and slippage counted.
  No real order is placed. Each bot has its own page with its live numbers.

Do not add real and paper results together.

## Files

```
trades/daily.csv                              every bot, one row per bot and day
trades/<bot>/summary.csv                      one bot, one row per day
trades/<bot>/YYYY/MM/YYYY-MM-DD.csv           the closed trades of one bot on one day (UTC, by close time)
trades/index.json                             every bot and every day in the archive, with its number of rows
```

## Columns of a day file

| Column | Meaning |
|---|---|
| `closed_utc` | When the trade closed, UTC, ISO 8601. |
| `opened_utc` | When it opened, UTC. |
| `symbol` | The symbol without `USDT`, e.g. `BTC`, `ETH`, `NVDA`. |
| `side` | `long` or `short`. |
| `leverage` | Leverage of the trade. Empty for JAROT AI. |
| `entry` | Entry price. |
| `exit` | Exit price. |
| `move_pct` | Price move in the trade's favour, in percent, before fees. Negative means against it. |
| `result_usd` | Result in dollars, after fees. Paper dollars for a paper bot, real dollars for JAROT AI. |
| `roe_pct` | Result as a percent of the margin used. Empty for JAROT AI. |
| `held_h` | Hours the trade was open. |
| `reason` | Why it closed: `target`, `stop`, `trailing_stop`, `time_limit` or `flip`. Empty for JAROT AI. |

The day files of JAROT AI have two more columns:

| Column | Meaning |
|---|---|
| `fees_usd` | Trading fees paid for the trade, in dollars. Already taken off in `result_usd`. |
| `by_owner` | Empty: the bot opened and closed the trade. `opened`: the owner opened it by hand, not the bot. `closed`: the bot opened it and the owner closed it by hand. These trades are on the same account, carry the same mark on the track record, and count in the summaries here as they do there. |

A column is empty when the site does not show that number for the bot.

## Columns of the summaries

| Column | Meaning |
|---|---|
| `day` | The UTC day. |
| `bot` | The bot's name on the site (`daily.csv` only). |
| `slug` | The bot's folder name here (`daily.csv` only). |
| `money` | `real` or `paper` (`daily.csv` only). |
| `trades` | Trades closed that day. |
| `wins` / `losses` | Trades with a result above zero / zero or below. |
| `winrate_pct` | Wins as a percent of trades. |
| `result_usd` | Sum of the results of the day, in dollars (paper or real, see `money`). |
| `best_usd` / `worst_usd` | Best and worst single trade of the day. |

## Good to know

- JAROT AI is complete here from its first real trade on 2026-11-10.
- Most paper bots are older than their first day here. Their earlier trades were not kept trade by trade, so the
  totals on a bot's page can be larger than the sum of this archive.
- A day marked `"complete": false` in `index.json` is missing some of its trades. It has a day file but no summary row.
- A paper bot can be started again with fresh paper capital. `started` in `index.json` is the start of its present
  run; the numbers on its page count from there.
- A bot that is switched off has no new files.
- Open trades are never in here, only closed ones, and only finished days.
- A day file can still gain a trade that was recorded late; its `rows` in `index.json` grows with it. Trades are never
  removed from a day file.

## Terms

Information only, not financial advice. Past results, real or paper, do not promise future ones. Paper results are
not real results. Many trades lose. Trading futures can lose money; do your own research.

The data may be used freely, also in your own research and tools, with a link to https://jarot.ai/.
