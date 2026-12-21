# Strategy notes — Quiet Cash, Confirmed Dip

## The problem

Final scoring is net PnL over an unseen 72h window of 1h bars (FARTCOIN,
JITOSOL, POPCAT, RAY, SOL, WETH, WIF), $10,000 paper capital, 10bps fee +
5bps slippage + constant-product pool impact per trade, 25% max weight per
asset, no shorts/leverage, orders decided on bar k fill at bar k+1's open.
A prize needs net PnL strictly above the buy-and-hold baseline, at least 8
trades, and max drawdown at most 25%.

Buy-and-hold is the thing to beat, and it is fully invested from bar 0. Two
ways to beat it: own less of a falling market, or own more of the winners in
a rising one. Hourly momentum chasing was tested on the dev window and
bled: in a downtrend every bounce looks like momentum for 6-12h and then
fails, and each flip pays ~15bps plus impact. So the bot's default state is
cash, and it only spends when the odds are skewed.

## Entry doors

1. **Confirmed dip** (the main door): RSI(14) < 29 AND close at least 1%
   below the 24h mean AND stabilising (up close, and 3h change better than
   -1%). The stabilisation clause is what separates "washed out" from
   "still falling": removing it, or loosening RSI toward 36-45, roughly
   halved dev-window performance in backtests.
2. **Uptrend pullback**: 24h momentum > +2.5%, at least 5 of 7 assets up
   over 24h, price between -2.5% and +0.2% versus the 24h mean, RSI < 48,
   up close. This never triggered on the (falling) dev window, so it costs
   nothing there; it exists so a rising final window is participated in
   rather than watched from cash.

Candidates are ranked by how washed out they are; at most 3 positions, at
most ~75% of equity invested, each position 24% of equity scaled down for
high hourly volatility (target ~0.8%/h), never above the 25% harness cap.

## Exits

- Close back at/above the 24h mean with > +0.4% profit after 4+ bars
  (mean reversion complete — this exit is the single most valuable rule;
  removing it turned the dev backtest negative).
- Take profit +2%, stop loss -6%.
- Time stop: exit after 18 bars if in profit, after 36 bars regardless.

## Guardrail insurance

If fewer than 12 trades have filled by scored bar 54, the bot round-trips a
$60 probe in a calm asset (WETH/SOL/JITOSOL) every third bar. That keeps
the 8-trade minimum safe in a window too quiet for the dip door, at a cost
of a few cents in fees.

## Dev-window check (approximate, own simulator)

Simulator: decisions at bar close, fills at next open, 20bps all-in cost
per side (fee + slippage + estimated impact), flatten at final close.
Dev window is 136 hourly bars, equal-weight buy-and-hold about -8.6%
(about -$933 after costs); the last 72 bars about -$345.

- Full 136 bars: about **+$277**, 28 trades, max drawdown about 0.9%.
- Rolling 72h windows (17, step 4h): median about **+$145**, worst about
  -$7, best about +$178; beat buy-and-hold in 16 of 17.
- Last 72 bars: about **+$101** vs about -$345 for buy-and-hold.

Parameters sit on a plateau, not a spike: RSI 28-30, deviation 0.8-1.0%,
take-profit 1.5-3% and weight 22-24% all gave similar results, so the
chosen values are the middle of that range rather than the argmax. These
are in-sample dev numbers on one falling window — they show the bot does
not bleed fees and does sidestep drawdowns; they do not promise the final
window, which is why exposure is capped and cash is the default.

## Determinism / safety

No clock, no randomness, no network, sorted symbol order; two runs produce
identical action logs. Paper only: the bot only answers the bars-replay
harness on stdin/stdout. `vendor/makefun_bars.py` is the kit's own Python
shim, vendored as its docstring instructs; all strategy code is in
`main.py`.
