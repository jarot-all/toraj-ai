# News: positive and negative headlines

Headlines that [jarot.ai](https://jarot.ai/crypto-news/) marked positive or negative, one CSV per finished day (UTC).
Headlines without a good-news or bad-news word are not kept.

```
news/YYYY/MM/YYYY-MM-DD.csv   one finished day (UTC)
news/index.json               every day, with its number of rows
```

| Column | Meaning |
|---|---|
| `time_utc` | When the publisher released the headline, UTC, ISO 8601. |
| `group` | `crypto`, `world`, `korea` or `hongkong`: the list the headline belongs to. |
| `symbol` | The coin or stock the title names (for example `BTC`, `NVDA`). Empty for general market news. |
| `title` | The headline as published, cut at 140 characters. |
| `source` | The publisher. |
| `link` | The publisher's own article. |
| `sentiment` | `positive` or `negative`. |

The mark is a plain keyword count on the title (words like "surge" or "hack"), so it can be wrong. Headlines belong to
their publishers; no article text is stored here. A day file can still gain a headline that reached a feed late, for up
to 14 days. Information only, not financial advice.
