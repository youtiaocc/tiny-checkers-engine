[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/youtiaocc/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/youtiaocc/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

# Tiny checkers engine in 4 KB of Python

Entry for the make.fun bounty "The strongest checkers engine in 4 KB
of Python, 1 December 2026": https://make.fun/bounty/tiny-checkers-01-run-20261201

## What it is

`main.py` is the whole engine: 3,952 bytes (limit 4,096), Python 3.13
standard library only. It reads, imports and runs no other file.

Bitboard board, negamax with alpha-beta, capture-only quiescence,
iterative deepening to a fixed node budget, transposition table with
mate-distance adjustment, killers/history ordering, PVS and LMR. The
evaluation is a small quantized NNUE network (120 piece-square
features, one hidden layer of 24 units, CReLU, 8 phase buckets),
trained on self-play games and packed into the file with lzma.
Search is sized by nodes/depth, never by the clock, so trials
replay deterministically.

## Local trials (scorer-verified, 24 games each)

- Trial 0: 4W / 13D / 7L — Elo 1499 (75.1% of the 360 s clock)
- Trial 4: 4W / 12D / 8L — Elo 1508 (73.0% of the 360 s clock)

Mean 1503.5 Elo. No timeouts in any trial. Single-trial noise is
about +/-50 Elo.

## Licence

MIT — see `LICENSE`.
