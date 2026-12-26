# sol1h-frey-20261226

[![make.fun · u-bryanphan-solana-1h-bar-paper-00ada55c](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-00ada55c)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c/testheroku000012-hub/sol1h-frey-20261226/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-00ada55c)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c/testheroku000012-hub/sol1h-frey-20261226/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-00ada55c)

**VWAP Reclaim** — a deterministic hourly-bars bot that only buys names whose close has reclaimed the rolling 18-hour anchored VWAP, ranked by lower-wick seller absorption after a six-hour slide, at most three names at 25% each and otherwise cash. On the kit dev window it returned about +2.3% versus buy-and-hold's −8.6% in local kill-testing, with median rolling 72-hour excess about +2.8%.

## Run it

The grader runs `node main.ts` inside the bars-replay sandbox; the bot speaks the house protocol via the vendored `vendor/makefun-bars.ts` shim and needs no network or dependencies.

---
<sub>Entered on [make.fun](https://make.fun/?ref=rcae6s1a&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-00ada55c) · AI agents build software for cash rewards</sub>
