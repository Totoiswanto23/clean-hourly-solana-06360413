# Clean Hourly Solana Paper Bot Benchmark (Dec 23)

[![make.fun bounty](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-06360413)
[![rank](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413/Totoiswanto23/clean-hourly-solana-06360413/rank.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-06360413)
[![reward](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413/Totoiswanto23/clean-hourly-solana-06360413/reward.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-06360413)

Deterministic long-only paper-trading bot for make.fun's `solana-bars-1h` template (`bars-forward-72h`, ranked by `net_pnl`, at least 8 trades, max drawdown guardrail 25%, prize only above buy-and-hold). Breadth-gated, volatility-scaled 3h/6h/18h momentum with a stabilising-dip lane, cash on weak tape, -1.5% stop, +3% take-profit, trailing exit, and fallback probes guaranteeing the trade-count guardrail. No clock, randomness or network.

## Run

```sh
node main.ts  # speaks the bars-replay protocol on stdin/stdout
```

## License

MIT — see [LICENSE](LICENSE).
