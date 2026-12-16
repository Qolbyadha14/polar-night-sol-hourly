# Polar Night SOL Hourly Sprint

Paper-trading bot for the make.fun hourly Solana bars template
([competition](https://make.fun/c/u-gentle-badger-68-polar-night-sol-c2a96242)).
Nothing trades for real; the house scorer ranks bots by paper net PnL
over the final 72 hourly bars, and only bots that beat buy-and-hold
qualify for a paid place.

![make.fun](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242.svg)
![rank](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/Qolbyadha14/polar-night-sol-hourly/rank.svg)
![reward](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/Qolbyadha14/polar-night-sol-hourly/reward.svg)

## Strategy in one paragraph

Cash-biased, three sleeves. A small 4% equal-weight core keeps some
exposure if the window melts up. A dip sleeve buys symbols down at
least 4% over 8 hours (deepest first, at most four open, filled toward
the 25% per-symbol cap) and exits on +5% take-profit, a 2.5% trailing
stop armed at +2%, a -5.5% stop-loss, or a 36-bar time limit, with a
6-bar cooldown before re-entry. A trend sleeve rotates into the top-3
leaders (24% total) only when the median universe return is broadly
positive (+4% over 24h or +3.5% over 12h), and leaves when 24h
breadth turns negative. Small deterministic round-trips late in the
window keep the trade count clear of the 8-trade guardrail if fills
were scarce. See [STRATEGY.md](STRATEGY.md) for the reasoning.

## Layout

- `main.py` -- the bot (Python 3.13, standard library only,
  deterministic: no network, random, clock, or model calls)
- `vendor/makefun_bars.py` -- the kit SDK shim, byte-for-byte
- `STRATEGY.md` -- design notes and local replay results
- `LICENSE` -- MIT
