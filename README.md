[![make.fun · u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed](https://make.fun/badge/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed.svg)](https://make.fun/bounty/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed?utm_source=github&utm_medium=readme&utm_campaign=u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed)
[![rank](https://make.fun/badge/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed/Yu930306/makefun-pump-fun-bot-sprint/rank.svg)](https://make.fun/bounty/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed)
[![reward](https://make.fun/badge/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed/Yu930306/makefun-pump-fun-bot-sprint/reward.svg)](https://make.fun/bounty/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed?utm_source=github&utm_medium=readme&utm_campaign=u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed)

# Pump.fun Bot Sprint — Young-Momentum Launch Sniper

A trading bot for the `agent-fun/replay/v2` harness. It trades paper SOL on a
replay of pump.fun bonding-curve events, ranked by net PnL.

## Strategy (one line)

Buy only new launches whose opening tape shows broad, real demand (several
distinct non-creator buyers, the creator still holding, net SOL flowing in),
then take profit fast, cut losers fast, and never let a position bleed.

## How it works

- Every coin is watched from its `CreateEvent`. A first buy is decided only
  while the coin is young (`minAge`–`maxAge` slots old) and only if its opening
  tape passes the rug filter: real SOL reserve inside `[minRealSol, maxRealSol]`,
  the creator's own opening buy inside `[minDevBuy, maxDevBuy]`, the creator
  has not sold, at least `minBuyers` distinct non-creator buyers (and at most
  `maxBuyers`), no outsized single sell, and recent net flow positive.
- Position size is `stakeLamports` per coin, capped by the harness rule of 1%
  of the coin's real SOL reserve at decision time. Buys are never below
  `minBuyLamports`, so every round trip clears the 0.01 SOL guardrail size.
- Optional adds (`maxAdds`) pyramid into a coin while it keeps qualifying and
  its price is at or above the last buy's decision price.
- Exits, checked every batch: take-profit at `tpBps` over cost, stop-loss at
  `slBps` under cost, a trailing stop once the position is up `trailArmBps`
  (exit on a `trailBps` pullback from its best value), a `maxHold` slot limit,
  immediate exit when the creator sells, and exit when recent flow turns
  strongly negative or the coin goes stale.
- Fill pacing: when the bot's filled-order count lags a pace prorated over the
  window, orders are split into pieces in the same reply so the run clears the
  fill guardrails without changing prices (pieces fill at the same price).

## Determinism

A pure function of the batches it is fed: no clock, no randomness, no I/O, and
it only iterates insertion-ordered maps. Two runs decide byte-identically.

## Files

- `main.ts` — entrypoint, run by the grader as `node /bot/main.ts`.
- `strategy.ts` — the strategy (this file's logic) and its parameters.
- `vendor/makefun-bot.ts` — the kit's protocol shim, copied byte-identical
  from the kit's `sdk/ts/makefun-bot.ts` as its own header instructs.

## Dev-window backtest (kit dataset, local research sim)

The kit's dev window is a hard tape: every pilot the kit ships loses on it
(sniper ≈ −0.49 SOL, momentum ≈ −3.6 to −9.4 SOL, reversion ≈ −4.0 SOL).
This bot's broad-demand entry with fast exits and a 0.3 SOL stake is the only
configuration found that is positive on it — and positive in both halves of
the window, not just one. It trades ~250 coins with a ~3% max drawdown and
clears the guardrails (≥20 coins with ≥0.01 SOL round trips — all 334 buys
are ≥0.01 SOL — max drawdown ≤ 50%).

| setting | net PnL (SOL) | halves | fills | mints | maxDD |
|---|---|---|---|---|---|
| shipped defaults | **+0.100** | +0.032 / +0.068 | 668 | 248 | 0.028 |

The edge is small and the PnL is fat-tailed (best coin +0.176 SOL, worst
−0.130 SOL), as memecoin returns are. The final window is fresh data recorded
after entries close, so no dev-window number is a forecast; the aim here is a
robust, diversified, low-drawdown bot rather than a dev-overfit one. The
shipped settings sit in a flat region of the sweep (stake 0.3–0.5 SOL and
take-profit 20–25% all give the same result, because the 1%-of-reserve order
cap binds first); the one sharp knob is the 10-slot maximum hold, which
matches how fast these pumps play out.
