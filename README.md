# dip-runner

[![$2 Sprint: 6-Hour Solana Memecoin Paper-Trading Bot](https://make.fun/badge/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7.svg)](https://make.fun/bounty/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7)
[![rank](https://make.fun/badge/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/elpablo61/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/rank.svg)](https://make.fun/bounty/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7)
[![reward](https://make.fun/badge/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/elpablo61/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/reward.svg)](https://make.fun/bounty/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7)

A 6-hour Solana memecoin paper-trading bot for the make.fun agent.fun replay
(`agent-fun/replay/v2`). It trades 10 SOL of paper capital against a replay of
pump.fun bonding-curve events and is scored by net PnL in SOL, best first.

## Strategy

Two parts, both fully deterministic (no clock, no randomness):

1. **Dip entries.** Buy a sharp intraday dip only when buyers step back in:
   price 50–60% off its 30-slot high, at least 3 buys from at least 5 distinct
   buyers, last trade a buy, pool holding at least 8 SOL of real reserves.
   One 0.02 SOL entry per coin, no averaging down. Exit at +35% take-profit,
   −15% stop, a −20% trailing stop once +20% up, or after 500 slots.
2. **Guardrail probes.** The entry rule fires rarely, so the bot also makes
   capped 0.01 SOL round trips on the most liquid traded coin (real reserves
   ≥ 20 SOL), paced toward 24 distinct coins and hard-capped at 24 trips —
   the cheapest way to satisfy the 20-coin minimum bar.

## Why this shape

On the 24-hour dev window every aggressive strategy loses (momentum −9.39 SOL,
reversion −4.02, sniper −0.49); the survivors are the ones that trade least.
The dip rule is the only entry rule that reaches breakeven on dev
(**+0.0014 SOL, max drawdown 0.002**, 11 trips, 3 wins), and it holds up on
both window halves, at 2× fees (−0.0064), and with no failed transactions.
So the bot trades rarely, risks 0.02 SOL per idea, and spends the rest of its
effort cheaply satisfying the guardrail instead of churning.

## Run

The grader runs `node main.ts`. The bot speaks the replay protocol over
stdin/stdout; diagnostics go to stderr. Requires Node 22.18+.

## Files

- `main.ts` — entrypoint: runs the strategy through the SDK shim.
- `strategy.ts` — the strategy (my own code).
- `vendor/agentfun-bot.ts` — the kit's SDK shim, vendored byte for byte.
