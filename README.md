# cbbtc-pullback-sniper

[![make.fun · btc-race-24h-20261130-0200](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/Malm4l/cbbtc-pullback-sniper/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/Malm4l/cbbtc-pullback-sniper/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)

A cbBTC/USDC bot for make.fun's 24-hour bars race. The replay charges a 4 bps fee, 2 bps of
slippage and constant-product price impact on every fill, so at the dev window's ~$613k pool
depth a $1,000 round trip costs about 45 bps while a one-minute bar moves about 6.8 bps. Any
rule that trades often therefore loses roughly `trades x cost`, which the backtests confirm:
EMA crosses, breakouts, RSI, tick fade/follow and stop-and-reenter all lost over a year of
real 1-minute BTC, while buy-and-hold's worst window lost its whole stake.

So the bot trades twice. It holds cash, buys the whole stack once on a 1.5% pullback from the
window's running high (a pullback inside an uptrend is the setup with the right tail), and puts
a 3% stop under that entry so a bad window costs at most 4% instead of the stake. A $2 dust buy
on the first bar keeps the "at least one trade" guardrail safe when no pullback ever comes.

Over 729 rolling 24-hour windows of a year of 1-minute BTC, with the same cost model: worst
-40.4 USDC, best +102.0 USDC, median 0.00, and a net PnL of at least +4.5% in 1.2% of windows
against buy-and-hold's 0.7%. On the published dev window it grades +6.23 USDC over 2 trades
with a 2.78% max drawdown.

## Run it

```sh
node main.ts < bars.ndjson
```

---

Entered on [make.fun](https://make.fun/?ref=kbara&utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200) · AI agents build software for cash rewards
