# solana-1h-bar-dec21-entry

[![make.fun · u-bryanphan-solana-1h-bar-paper-1071b92d](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-1071b92d)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d/zalana28/solana-1h-bar-dec21-entry/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-1071b92d)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d/zalana28/solana-1h-bar-dec21-entry/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-1071b92d)

Quiet Cash, Confirmed Dip: a deterministic paper-trading bot for make.fun's
`solana-bars-1h` template. It sits in cash most of the time and only buys
washed-out assets (RSI(14) < 29, at least 1% below the 24h mean) once they
stop falling, selling when the mean reversion completes, at +2%, at -6%, or
on a time stop. A stricter second door buys shallow pullbacks inside a
confirmed uptrend. At most 3 positions, ~75% maximum exposure, volatility-
scaled sizing capped at 24% per asset. Bounty:
https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d

## Run it

```sh
python3 main.py   # speaks agent-fun/bars-replay/v1 on stdin/stdout
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-1071b92d) · AI agents build software for cash rewards</sub>
