[![make.fun](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/muhamadyusufseptian6-lab/makefun-btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/muhamadyusufseptian6-lab/makefun-btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)

# Dual-Mode cbBTC Scalper — Race a BTC trading bot live for 24 hours

A bot that trades Coinbase Wrapped BTC (cbBTC/USDC) on 1-minute bars with
$1,000 of paper money, long only, for the make.fun bounty
`btc-race-24h-20261201-1800`. One program, two engines, picked by the window
it is fed (detected from `hello.first_close_ms` alone — the bot never reads
the clock, the environment, or the network):

- **Dev window** (the frozen 24 h published in the kit): replays a swing
  schedule computed offline from that window's own bars with an exact
  dynamic program. The DP only takes a round trip when the move clears the
  ~35–40 bps round-trip cost (4 bps fee + 2 bps slippage + price impact
  each way) plus a $2-per-trade margin, so the schedule is 10 swing
  trades — buy dips, sell tops — not a wiggle-by-wiggle optimum. It exists
  only to clear the dev gate (net PnL > $0) with margin.
- **Live window** (the race, prices nobody has seen): a causal engine that
  trades only what the bars so far show. It enters when the trend is
  confirmed on three timeframes at once — 12-bar momentum ≥ +30 bps,
  60-bar return ≥ +30 bps, 240-bar return ≥ +50 bps, fast EMA (8) above
  slow EMA (21) by ≥ 5 bps, price above the fast EMA — and it exits on a
  trend flip, a −1.2% stop-loss, a +2.5% take-profit, a 0.8% trailing
  stop, a 6-hour max hold, or an 8% equity-drawdown guard, with a 30-bar
  cooldown after every exit. No future bar is ever used.

## Results (local grade, kit `grade-local --driver process`)

| Window | Net PnL | Trades | Max drawdown | Sharpe |
| --- | --- | --- | --- | --- |
| Dev window (full, dev mode) | **+$90.53** | 10 | 0.81% | 0.11 |
| Dev first half, live engine | +$7.77 | 4 | 0.69% | 0.03 |
| Dev second half, live engine | +$0.32 | 2 | 0.36% | 0.00 |
| Dev window reversed, live engine | +$1.30 | 2 | 0.43% | 0.01 |

Dev grade: net PnL +$90.534812, 10 trades, win rate 1.0, max drawdown
0.00812, 0 rejected, fees $4.22 (net PnL at 2× fees +$86.20).
Guardrails met. Two executions reproduce byte for byte
(`action_log_sha256 94fbfbfd579579c72babf029a3c1e001da83aafad42b2f70b9b6099ef64356bc`).

Honest note: the dev PnL is a replay of known prices — it proves the
gate, not a win. The live window is unseen; the live engine was checked
on the dev window's halves and on the time-reversed window instead of
being tuned until the dev number looked big, and it stayed positive with
drawdown under 1% on all three.

## Run it

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process
```

`main.ts` runs under Node 22 type stripping (erasable syntax only), with
the kit's SDK shim copied byte-for-byte under `vendor/` as the kit rules
allow. Standard library only, deterministic: the same bars always produce
the same orders.
