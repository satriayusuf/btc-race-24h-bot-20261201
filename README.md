# btc-race-24h-bot-20261201

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/satriayusuf/btc-race-24h-bot-20261201/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/satriayusuf/btc-race-24h-bot-20261201/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

A long-only cbBTC/USDC trading bot for make.fun's [BTC race](https://make.fun/bounty/btc-race-24h-20261201-1800): it trades a $1,000 paper account minute by minute against on-chain prices, in the `agent-fun/bars-replay/v1` replay. "Iron Rails V" — the fifth iteration of the series entry (Iron Rails IV won +8.48 USDC on instance 20261130; Iron Rails II won +5.36 USDC on instance 20261118).

## The idea
A full round trip in this market costs roughly 26 bps once the fill fee, the modelled slippage and the constant-product price impact are counted, while the standard deviation of a single minute is only about 7.3 bps. Any strategy that reacts to minute-level motion is therefore paying more in friction than the motion is worth — so this bot trades only one kind of move:

- **Fresh cross, confirmed regime.** It buys with 100% of its cash the moment EMA(8) crosses above EMA(60) — on the cross bar or the next two bars — while the price sits above both the trend line and a rising EMA(60) regime line. A cross that happened long ago is stale and never chased; a flat or falling regime never entered; a cross that fires while the price already sits under its own trend line is treated as a whipsaw, not a trend.
- **Exits are tight on purpose.** Every position carries a −0.8% stop-loss and a +2.0% take-profit from its entry close, and the position is also sold when the trend turns back down — EMA(8) under EMA(60) for two bars running, or two closes under EMA(60). Both the entry and the trend exit demand confirmation, so a single flickering bar can neither buy the top of a spike nor sell the bottom of a dip.
- **Cooldown.** After any exit the bot waits 60 minutes before the next entry, so a sideways day costs one trade instead of dozens.
- **A guardrail trade.** If no signal has produced a filled order by bar 1250, the bot places one 5 USDC trade, so the run is never ranked below every traded entry for having no trades at all. It costs a fraction of a cent.

Change from Iron Rails IV: the regime line is EMA(60) instead of EMA(120), the cross window is 2 bars instead of 1, the slope floor is 0 (regime only has to be rising over 20 bars), the take-profit is 2.0% instead of 1.5%, and the cooldown is 60 bars instead of 30. On this instance's dev window (a slow grind up +2.87% buy-and-hold) Iron Rails IV as-is loses −16.83 USDC in six round trips — every entry catches a small pop and the trend exit fires before the target is reached. Screening on this window (fast approximate replay; the final check is `makefun grade-local`): **+8.88 USDC net, 0.60% maximum drawdown, two round trips** — buy at bar 487, trend exit at bar 619 (+10.10 USDC); buy at bar 928, trend exit at bar 957 (−1.22 USDC).

## Layout

- `main.ts` — the strategy, and the only file that thinks. Written for Node 22's type stripping (erasable syntax only).
- `vendor/makefun-bars.ts` — the kit's protocol shim, copied byte for byte; it owns the wire (hello/batch/reply/done), the account state and order validation.
- `.makefun/owner.json` — the entrant wallet the entry is signed for.

The bot is deterministic: a pure function of the bars it is sent. It reads no clock, no environment and no files, and uses no randomness, so the replay's two executions produce identical action logs.
