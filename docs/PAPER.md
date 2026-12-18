# Paper trading record (Alpaca, QQQ)

Orders the bot actually placed in an Alpaca **paper** account: practice money, real order handling. It trades QQQ shares because Alpaca has no futures, using the same frozen settings and the same engine as the backtest. This page is rebuilt automatically after every close by `alpaca_bot.py` and `paper_report.py`.

Each trade is sized to risk about $75. The "$5,000 account" column shows what the same trade would have made with only $5,000 of cash and no borrowing.

Paper fills are optimistic: Alpaca's simulator does not model slippage or market impact.

**Days logged:** 49 (2026-10-12 to 2026-12-18)  
**Trades closed:** 2  
**Win rate:** 100% (2 of 2)  
**Average result:** +1.19 R per trade (NQ backtest: +0.13 R)  
**Practice profit:** $152  
**Same trades in a $5,000 account:** $48  
**Missed signals:** 1 (the engine saw a breakout but no order went out)  

18 more trades needed before this record means much. With fewer than 20 trades, any result is mostly luck.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="charts/paper-dark.png">
  <img src="charts/paper.png" alt="Cumulative paper-trading result in R against the backtest average and normal range" width="900">
</picture>

The grey band is the range the NQ futures backtest predicts about 95% of the time. QQQ is a different instrument on the same index, so treat it as a guide.

## Last 20 sessions

| Date | Outcome | Shares | Entry | Stop | Target | Exit | Result (R) | Practice profit | $5,000 account |
|---|---|---|---|---|---|---|---|---|---|
| 2026-12-18 | Hit target | 23 | 669.42 | 666.56 | 673.00 | 673.00 | +1.25 | $82 | $25 |
| 2026-12-17 | Skipped (trend filter) |  |  |  |  |  |  |  |  |
| 2026-12-16 | Skipped (trend filter) |  |  |  |  |  |  |  |  |
| 2026-12-15 | Skipped (trend filter) |  |  |  |  |  |  |  |  |
| 2026-12-14 | Skipped (trend filter) |  |  |  |  |  |  |  |  |
| 2026-12-11 | Skipped (trend filter) |  |  |  |  |  |  |  |  |
| 2026-12-10 | Skipped (trend filter) |  |  |  |  |  |  |  |  |
| 2026-12-09 | Skipped (trend filter) |  |  |  |  |  |  |  |  |
| 2026-12-08 | Skipped (trend filter) |  |  |  |  |  |  |  |  |
| 2026-12-07 | Skipped (trend filter) |  |  |  |  |  |  |  |  |
| 2026-12-04 | No breakout |  |  |  |  |  |  |  |  |
| 2026-12-03 | Hit target | 21 | 669.47 | 666.55 | 672.73 | 672.77 | +1.13 | $69 | $23 |
| 2026-12-02 | No breakout |  |  |  |  |  |  |  |  |
| 2026-12-01 | Skipped (trend filter) |  |  |  |  |  |  |  |  |
| 2026-11-30 | Skipped (trend filter) |  |  |  |  |  |  |  |  |
| 2026-11-27 | Skipped (trend filter) |  |  |  |  |  |  |  |  |
| 2026-11-25 | Skipped (trend filter) |  |  |  |  |  |  |  |  |
| 2026-11-24 | Skipped (trend filter) |  |  |  |  |  |  |  |  |
| 2026-11-23 | Skipped (trend filter) |  |  |  |  |  |  |  |  |
| 2026-11-20 | Skipped (trend filter) |  |  |  |  |  |  |  |  |

## Other orders in this account

Everything else that happened in the account: connection tests and anything not placed by the strategy. These are logged here so the record is complete, but they are **not** strategy trades and are left out of the win rate and profit figures above.

| Date | Time (ET) | Kind | Shares | Bought | Sold | Profit | What it was |
|---|---|---|---|---|---|---|---|
| 2026-10-12 | 09:32 | Test | 1 | 747.83 | 747.86 | $+0.03 | Connection test. Buy filled after 100 seconds, stop and target went live, closed by the test script. First fill in the account. |
| 2026-10-12 | 09:31 | Test | 1 |  |  |  | Connection test. Bracket order accepted, then cancelled after 8 seconds before it filled. |

Profit from these orders: $+0.03. Full list: [`paper/other_orders.csv`](../paper/other_orders.csv).

Full log: [`paper/alpaca_trades.csv`](../paper/alpaca_trades.csv). The `sim_outcome` and `sim_R` columns there show what the engine expected for the same day, so broker fills can be checked against it. Background: [logbook](LOGBOOK.md). Futures forward record: [FORWARD.md](FORWARD.md).
