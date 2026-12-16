# Strategy notes

## What the scorer rewards

- Final window: 72 hourly bars (18-21 Dec 2026 UTC), no warm-up
  history, so the bot must decide from the first bar with no past.
- Rank: paper net PnL, higher first; a paid place additionally
  requires beating the house buy-and-hold baseline (fully invested,
  equal weight across FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF).
- Guardrails: at least 8 trades, max drawdown at most 25%, otherwise
  the entry ranks below every entry that meets them.
- Frictions: 1-bar latency, 10 bps fee + 5 bps slippage + pool impact,
  25% max weight per symbol, no shorts or leverage.

## Research before building

- The frozen dev tape (136 bars) falls for every symbol, roughly
  -3% to -14%; buy-and-hold there is about -$851 on 10,000 USDC.
  Cash alone beats buy-and-hold in that regime, but a fully invested
  baseline wins big in a melt-up, so pure cash is not enough.
- On that tape trailing momentum mean-reverts, so an always-on
  momentum rotation pays costs to chase noise. Momentum is kept only
  as breadth-gated insurance for a broad rally.
- Parameter sweeps on the dev tape plus rolling 72h windows put the
  chosen values on plateaus: core 4-6%, dip trigger -3.5% to -4%
  over 8 bars, take-profit 4-5%. The shipped combo (core 4%, trigger
  -4%) was best or near-best on both the full dev window and the
  rolling windows without being a lone spike.

## Local replay (protocol-level approximation)

Fills at next-bar open with fee, slippage, and pool impact modelled;
run twice with byte-identical replies.

- Dev 136h: net PnL +$180.84, 23 trades, max drawdown 4.66%
  (buy-and-hold about -$850.56).
- Rolling 72h windows (65): mean +$81.94, median +$2.79,
  min -$74.54, max +$550.81, beat buy-and-hold 48/65,
  at least 11 trades per window, worst drawdown 4.81%.

These are dev-tape numbers, not a forecast: the final window is
forward prices in an unknown regime. The design goal is to stay
close to cash in a falling tape, harvest sharp dips, and still
participate if the whole universe rallies.
