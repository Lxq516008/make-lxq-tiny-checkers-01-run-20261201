# Tidewall: a tiny checkers engine

[![Tiny checkers](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![Rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Lxq516008/make-lxq-tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![Reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Lxq516008/make-lxq-tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

An entry for make.fun's `tiny-checkers-01-run-20261201`. `main.py` is a single-file Python 3.13
(stdlib only) engine for American checkers, under 4 KB. It plays through the bounty's HTTP env.

- 32-square bitboards with shift-based move generation and a recursive multi-jump search
- PVS negamax with iterative deepening, late-move reductions, a transposition table, and
  killer/history move ordering
- capture-only quiescence at the horizon, with exact handling of the 40-ply no-capture draw
- eval: material (king 1.35), man advancement and centre tables, king centrality, mobility,
  and a trade-down bonus for the side ahead
- deterministic: a fixed node bank per trial, split over the games that remain; no clock reads,
  no randomness

`main.py` is packed with `makefun compress` from a readable source that is shipped in the bundle.

License: MIT.
