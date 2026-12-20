# Hourly Solana Trading Bot Sprint

[![make.fun · u-vinzsenzo-hourly-solana-trading-5475075b](https://make.fun/badge/u-vinzsenzo-hourly-solana-trading-5475075b.svg)](https://make.fun/bounty/u-vinzsenzo-hourly-solana-trading-5475075b?utm_source=github&utm_medium=readme&utm_campaign=u-vinzsenzo-hourly-solana-trading-5475075b)
[![rank](https://make.fun/badge/u-vinzsenzo-hourly-solana-trading-5475075b/liuyue449-spec/u-vinzsenzo-hourly-solana-trading-5475075b/rank.svg)](https://make.fun/bounty/u-vinzsenzo-hourly-solana-trading-5475075b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-vinzsenzo-hourly-solana-trading-5475075b)
[![reward](https://make.fun/badge/u-vinzsenzo-hourly-solana-trading-5475075b/liuyue449-spec/u-vinzsenzo-hourly-solana-trading-5475075b/reward.svg)](https://make.fun/bounty/u-vinzsenzo-hourly-solana-trading-5475075b?utm_source=github&utm_medium=readme&utm_campaign=u-vinzsenzo-hourly-solana-trading-5475075b)

An entry for the [make.fun](https://make.fun/c/u-vinzsenzo-hourly-solana-trading-5475075b) bounty **Hourly Solana Trading Bot Sprint**.

## What it does

`main.py` is a long-only paper-trading bot for the
`agent-fun/bars-replay/v1` hourly-bar replay: $10,000 of paper money
across seven Solana assets (FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH,
WIF), orders decided on one bar filling at the next bar's open.
Nothing is traded for real.

The strategy is breadth-driven momentum with a cash defence:

- **Scoring.** Each asset is scored on 12h and 24h log returns plus
  the fast/slow EMA (6/18) gap, penalised by recent hourly
  volatility. Only assets in an uptrend (price at/above the slow EMA,
  non-negative momentum) are eligible; the four strongest are held,
  with a small incumbency bonus so names do not rotate on noise.
- **Exposure dial.** How much equity is invested at all follows
  market breadth (share of assets trending up) and the median 24h
  momentum: a broad rally is ridden near fully invested in the
  leaders, a broad slide parks most of the money in cash — the main
  lever for beating the equal-weight buy-and-hold baseline, which
  stays fully invested in both directions. Entry is staged (exposure
  capped until a day of history backs the scores) and a portfolio
  drawdown circuit breaker de-risks after a 3%/6% drawdown.
- **Weights.** Near-equal across the chosen names, mildly tilted by
  score and volatility, always inside the 25% per-asset cap.
- **Exits.** A volatility-scaled trailing stop (3.2 hourly sigmas,
  clamped to 3.5%–6.5%) and a confirmed trend break are checked
  every bar. Rebalances run every twelve bars and only trade weight
  deltas of at least 5% of equity, so fees (10 bps + 5 bps slippage
  per side) do not eat the edge. Rotations sell first and buy on the
  next bar, since sale proceeds cannot fund a same-reply buy.

The bot is deterministic — no clock, environment or randomness — so
the two graded executions produce identical action logs. The wire
protocol (hello / batch / reply / done, one JSON line each) is
implemented directly in `main.py`, standard library only.

## Local check

On the kit's published dev window (136 hourly bars, a falling market
where buy-and-hold loses about 8.6%), a local replay simulator
(next-open fills, modelled fees/slippage/impact) puts this bot at
about −1.3% with a 1.5% max drawdown and 26 trades; across rolling
72-hour slices of that window it beats buy-and-hold in five of nine.
Synthetic regime tests (correlated hourly paths) show the same
shape: strongly ahead of buy-and-hold in downtrends and reversals,
behind in a sustained straight-line rally, where the cash defence
and staged entry lag a fully invested baseline by design.

## Run it

```sh
python3 main.py   # speaks agent-fun/bars-replay/v1 on stdin/stdout
```

## License

MIT — see [LICENSE](LICENSE).
