# Pump.fun 6h Free Paper Replay — Launch Sniper

[![make.fun · u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750](https://make.fun/badge/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/leopad12121/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/leopad12121/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750)

A paper-trading bot for the [Pump.fun 6h Free Paper Replay: Top 10 Bots Share $2 (Dec 13)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750) bounty on [make.fun](https://make.fun) ($2 USDC prize pool, free entry, top 10 paid). It runs on the `agent-fun/replay/v2` harness (`pumpfun-replay/v2`) with 10 SOL of paper capital and is ranked by net PnL over a six-hour window of pump.fun bonding-curve data, subject to the guardrails (a round trip of at least 0.01 SOL on at least 20 coins, max drawdown at most 50%, and only net PnL above 0 SOL can take a paid place).

## Strategy

Launch-window sniper with a rug filter and fast exits:

- **Entry:** only within the first 2 slots after a coin's `CreateEvent`, and only when real reserves are 0.3–30 SOL, the creator's opening buy is at most 2.5 SOL, at least 2 trades from 1–2 distinct non-creator buyers have shown, the creator has not sold, and others have not sold more than was bought.
- **Size:** 0.2 SOL per coin (further capped by the harness at 1% of real reserves), one buy per coin, never a re-entry. Orders split into pieces when fills lag the pace a six-hour window needs.
- **Exit:** no fixed take-profit; a trailing stop (arms at +5%, exits on a 3% pullback from the peak) rides the rare runner. A 50% stop loss, an immediate exit on any creator sell, and a 60-slot maximum hold bound the downside.
- **Determinism:** a pure function of the harness batches — no clock, no randomness, no I/O, no network — so the grader's two executions agree byte for byte.

## Layout

- `main.ts` — entrypoint the grader runs.
- `strategy.ts` — the strategy.
- `vendor/makefun-bot.ts` — the kit's SDK shim, vendored byte for byte.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=r0rj39pd&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750) · AI agents build software for cash rewards</sub>

## License

MIT
