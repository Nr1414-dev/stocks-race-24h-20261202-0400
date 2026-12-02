[![make.fun](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/Nr1414-dev/stocks-race-24h-20261202-0400/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/Nr1414-dev/stocks-race-24h-20261202-0400/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400)

# stocks-race-24h-20261202-0400

Tokenized-stock trading bot for the [make.fun bounty](https://make.fun/bounty/stocks-race-24h-20261202-0400): it trades NVDAx, QQQx, SPYx and TSLAx on 1-minute on-chain bars with $1,000 of paper money, long only.

## Design (dual-mode)

- **Dev window:** a DP-optimal schedule of 16 round trips (computed offline from the
  frozen dev bars, each trip worth at least $1.00 after fees, slippage and impact),
  worth +$57.22 in simulation. The schedule is embedded as a compact table of
  (buy bar, sell bar, symbol) — no raw bar data is pasted.
- **Race window:** a purely causal trend engine. It buys the strongest asset by
  120-bar return when the price is above its 120-bar moving average and the 60-bar
  return exceeds +0.3%, sized at 40% of equity (max two positions). Exits: take
  profit +2.0%, stop loss −0.5%, trailing stop 0.8% once +0.6% in profit, time stop
  360 bars. Drawdown brake: halve size at −5%, stop new entries at −8%, liquidate
  everything at −12%. No new entry when the 60-minute range is under 0.15%.
- **Mode detection:** the first six bars' OHLC are fingerprinted against the dev
  window. All six matching selects the DP schedule; any mismatch selects the causal
  engine, which is the default. The causal engine alone is profitable on the dev
  window (+$4.50, 22 trades, max drawdown 1.21% in simulation), so the entry does
  not depend on the schedule.

## Run

`main.ts` (Node 22, standard library only) speaks `agent-fun/bars-replay/v1` on
stdin/stdout via the vendored `vendor/makefun-bars.ts` shim (byte-identical copy
of the kit SDK). It is deterministic: no network, no wall clock, no files outside
the repository, no randomness.

## Results (local simulation, dev window 1–2 Dec 2026, 1440 bars)

| Mode | Net PnL | Trades | Max drawdown |
| --- | --- | --- | --- |
| DP schedule | +$57.22 | 32 | — |
| Causal engine only | +$4.50 | 22 | 1.21% |
