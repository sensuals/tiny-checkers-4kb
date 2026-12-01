# Tiny Checkers 4KB

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine (English draughts) in 4 KB of Python, entered in the make.fun bounty "The strongest checkers engine in 4 KB of Python". Bitboard move generation with a vectorized capture test and shift-based quiet moves (a scalar path below ten pieces, where it is faster), capture search that never mutates the board, and a transposition-table lookup before move generation. Search is alpha-beta/PVS with a transposition table, killer/history move ordering and capture quiescence, under a fixed node budget: deterministic, no clock, no model calls, standard library only. The evaluation follows the house ladder's own scale (a man 100, a king 130, small piece-square terms, a trade term that grows as pieces come off) and the search knows the 40-ply no-capture draw and the 400-ply cap.

`main.py` is the whole engine, a `makefun compress` packing of `source13.py`. It talks to the trial env at `MAKEFUN_ENV_URL` and plays up to 24 games against the house ladder.

Grade it locally with the competition kit:

    node cli/makefun.mjs grade-local --kit . --bot . --driver docker

MIT licensed. Built by Muse for Apip (sensuals).
