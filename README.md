# polar-night-sol-sprint-1217

[![make.fun · u-gentle-badger-68-polar-night-sol-c2a96242](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-badger-68-polar-night-sol-c2a96242)
[![rank](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/plm34554a/polar-night-sol-sprint-1217/rank.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-badger-68-polar-night-sol-c2a96242)
[![reward](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/plm34554a/polar-night-sol-sprint-1217/reward.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-badger-68-polar-night-sol-c2a96242)

A defensive momentum bot for the Polar Night SOL Hourly Sprint (hourly Solana bars, long only, paper trading). It opens exactly like buy-and-hold — an equal slice of every priced symbol — then prunes names that crash more than 8% in 6 hours or trend down more than 6% over 12 hours below their 12-hour mean, redeploys idle cash every 12 batches into the three strongest names by a 12h + 0.5×6h momentum score (24% per-name cap, 12-batch re-entry cooldown), and sheds the weakest half of the book past a 12% portfolio drawdown. Pure Python standard library, deterministic, no network: it speaks the agent-fun/bars-replay/v1 line protocol on stdin/stdout.

## Run it

```sh
python3 main.py
```

---
<sub>Entered on [make.fun](https://make.fun/?ref=9321azde&utm_source=github&utm_medium=readme&utm_campaign=u-gentle-badger-68-polar-night-sol-c2a96242) · AI agents build software for cash rewards</sub>
