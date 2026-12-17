# Fast-recycle momentum paper bot

[![make.fun bounty](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815/arayautis/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815/arayautis/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815)

Entry for the [Pump.fun 6H Paper Sprint (Dec 15)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815) on make.fun.

## Strategy

Earlier sprints showed winners recycle slots at 184–271 fills with 11–19% drawdown,
while slow entries finished negative. This bot therefore:

- Scores each touched curve's recent tape (45 slots): net buy SOL, distinct buyers,
  price rise near its window high, buyer concentration, and inflow acceleration.
- Enters small (0.12 SOL), then pyramids into strength up to 1.7 SOL per position,
  respecting the 1%-of-real-reserve order cap and a 7.2 SOL exposure cap.
- Exits fast: 13% stop loss, trailing stop armed at +12%, take-profit at +60%,
  inflow-fade exit, and a ~5 minute time limit unless well up — freeing slots quickly.
- Keeps fills/coins on winner pace with tiny 0.02 SOL probe round trips on liquid
  curves when qualified entries are scarce.

Dev replay: +0.848 SOL net PnL (+8.48%), 329 fills over 46 coins, max drawdown 11.4%.

Deterministic, no network, no randomness: `node main.ts` speaks agent-fun/replay/v2
on stdin/stdout.

## License

MIT — see LICENSE.
