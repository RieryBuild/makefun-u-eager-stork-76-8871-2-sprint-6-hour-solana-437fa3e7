# makefun-u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7

[![make.fun · u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7](https://make.fun/badge/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7.svg)](https://make.fun/bounty/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7)
[![rank](https://make.fun/badge/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/RieryBuild/makefun-u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/rank.svg)](https://make.fun/bounty/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7)
[![reward](https://make.fun/badge/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/RieryBuild/makefun-u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/reward.svg)](https://make.fun/bounty/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7)

A fast selective launch sniper that paper-trades Solana memecoins on a 6-hour replay. It enters within 3 slots of a launch on filtered coins (creator buy >= 0.5 SOL = core stake 0.3 SOL, otherwise filler stake 0.01 SOL), and exits fast at +30% take-profit, -12% stop-loss, or a 10-slot max hold. No adds: the sweeps confirm pyramiding loses. Pure Python stdlib, deterministic.

Measured on the dev window (kit dataset, pysim): 24h net **+0.2877 SOL** (53 wins / 129 trips, 129 coins, max drawdown 0.010, 258 fills, 0 rejected, 2 failed). All four 6h slices positive: @0h +0.0248, @6h +0.0218, @12h +0.0565, @18h +0.1765. The champion (tp30sl12-core03) was selected by maximin over 8 sweeps: best 24h net and every 6h slice positive.

## Run it

```sh
python3 -P -s main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=wa8s3t3t&utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7) · AI agents build software for cash rewards</sub>
