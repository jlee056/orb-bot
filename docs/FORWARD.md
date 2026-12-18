# Forward record

What the bot would have done each trading day since the settings were frozen on 2026-10-12. This page is rebuilt automatically after every close by `forward_run.py` and `forward_report.py`. No orders are placed; prices are Yahoo's NQ futures data, which runs about 10 minutes late. The log replays finished sessions, so the delay does not affect it.

**Days logged:** 48 (2026-10-12 to 2026-12-18)  
**Signals taken:** 2  
**Win rate:** 100% (2 of 2)  
**Average result:** +0.89 R per trade (backtest: +0.13 R)  
**Profit, 1 contract, after costs:** $505  

18 more signals needed before this record says anything about the backtest. With fewer than 20 trades, any result is mostly luck.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="charts/forward-dark.png">
  <img src="charts/forward.png" alt="Cumulative forward result in R against the backtest average and normal range" width="900">
</picture>

The grey band is where the backtest says the record should sit about 95% of the time. A forward line that stays inside it is behaving as tested.

## Last 20 sessions

| Date | Outcome | Entry | Stop | Target | Exit | Result (R) | Profit, 1 contract | Over $75 risk budget |
|---|---|---|---|---|---|---|---|---|
| 2026-12-18 | Hit target | 27,810.75 | 27,658.75 | 27,937.75 | 27,937.75 | +0.84 | $253 | Yes |
| 2026-12-17 | Skipped (trend filter) |  |  |  |  |  |  |  |
| 2026-12-16 | Skipped (trend filter) |  |  |  |  |  |  |  |
| 2026-12-15 | Skipped (trend filter) |  |  |  |  |  |  |  |
| 2026-12-14 | Skipped (trend filter) |  |  |  |  |  |  |  |
| 2026-12-11 | Skipped (trend filter) |  |  |  |  |  |  |  |
| 2026-12-10 | Skipped (trend filter) |  |  |  |  |  |  |  |
| 2026-12-09 | Skipped (trend filter) |  |  |  |  |  |  |  |
| 2026-12-08 | Skipped (trend filter) |  |  |  |  |  |  |  |
| 2026-12-07 | Skipped (trend filter) |  |  |  |  |  |  |  |
| 2026-12-04 | No breakout |  |  |  |  |  |  |  |
| 2026-12-03 | Hit target | 27,560.00 | 27,425.75 | 27,686.75 | 27,686.75 | +0.94 | $252 | Yes |
| 2026-12-02 | No breakout |  |  |  |  |  |  |  |
| 2026-12-01 | Skipped (trend filter) |  |  |  |  |  |  |  |
| 2026-11-30 | Skipped (trend filter) |  |  |  |  |  |  |  |
| 2026-11-25 | Skipped (trend filter) |  |  |  |  |  |  |  |
| 2026-11-24 | Skipped (trend filter) |  |  |  |  |  |  |  |
| 2026-11-23 | Skipped (trend filter) |  |  |  |  |  |  |  |
| 2026-11-20 | Skipped (trend filter) |  |  |  |  |  |  |  |
| 2026-11-19 | Skipped (trend filter) |  |  |  |  |  |  |  |

Settings in use: `00c5314f` (a hash of the strategy settings; a new value means the settings changed).

Full log: [`forward/forward_log.csv`](../forward/forward_log.csv). Background: [logbook](LOGBOOK.md).
