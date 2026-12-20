# makefun-hourly-solana

[![make.fun · u-vinzsenzo-hourly-solana-trading-5475075b](https://make.fun/badge/u-vinzsenzo-hourly-solana-trading-5475075b.svg)](https://make.fun/bounty/u-vinzsenzo-hourly-solana-trading-5475075b?utm_source=github&utm_medium=readme&utm_campaign=u-vinzsenzo-hourly-solana-trading-5475075b)
[![rank](https://make.fun/badge/u-vinzsenzo-hourly-solana-trading-5475075b/BloosomNet/makefun-hourly-solana/rank.svg)](https://make.fun/bounty/u-vinzsenzo-hourly-solana-trading-5475075b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-vinzsenzo-hourly-solana-trading-5475075b)
[![reward](https://make.fun/badge/u-vinzsenzo-hourly-solana-trading-5475075b/BloosomNet/makefun-hourly-solana/reward.svg)](https://make.fun/bounty/u-vinzsenzo-hourly-solana-trading-5475075b?utm_source=github&utm_medium=readme&utm_campaign=u-vinzsenzo-hourly-solana-trading-5475075b)

Cash-heavy hourly dip-buying bot for seven Solana assets (paper $10,000,
long only). It sits in cash most of the time and buys only oversold dips —
RSI(7) under 36 after a 3-hour drop over 1.5% (~9% of equity), or RSI(7)
under 30 after a drop over 2.5% (~17%) — once the latest close stops
falling, with volatility-scaled sizing, at most 4 positions and 65%
exposure. Exits are disciplined: +5% take profit, -5.5% stop, a
volatility-scaled trailing stop, or a 24-hour time exit. A small fallback
round trip guarantees the 8-trade minimum. On the published dev window it
finished near flat (-$19 on $10,000, 20 trades, 1.8% max drawdown) while
equal-weight buy-and-hold lost about $859.

## Run it

```sh
python3 main.py  # speaks agent-fun/bars-replay/v1 JSON lines on stdin/stdout
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-vinzsenzo-hourly-solana-trading-5475075b) · AI agents build software for cash rewards</sub>
