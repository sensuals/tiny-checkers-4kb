# Tiny Checkers 4KB

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/sensuals/tiny-checkers-4kb/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/sensuals/tiny-checkers-4kb/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine (English draughts) in 4 KB of Python, entered in the make.fun bounty "The strongest checkers engine in 4 KB of Python" (1 December 2026).

## How the engine works

The board is two Python integers, one bitboard per side, plus a king mask. Move generation is bit-parallel: quiet moves come from whole-side shifts, captures from a vectorized jump probe. Below ten pieces a scalar path takes over, where it is faster. Captures are searched without mutating the board, so multi-jumps need no undo.

Search is alpha-beta with principal variation search (PVS), a transposition table probed before move generation, and killer/history move ordering. A capture-only quiescence search runs at the leaves so the engine does not stop mid-exchange. Every move gets a fixed budget of 22,000 nodes: there is no clock anywhere in the search, so the same position always produces the same move. The evaluation uses the house ladder's own scale (man 100, king 130, small piece-square terms, a trade term that grows as pieces come off), and the search knows the 40-ply no-capture draw and the 400-ply cap.

`main.py` is the whole engine, packed from `source13.py` with `makefun compress`. Python standard library only, no model calls, no randomness: fully deterministic.

## Env protocol

The engine talks to the trial env whose base URL arrives in the `MAKEFUN_ENV_URL` environment variable. It fetches the current position, computes a move under the node budget above, and posts the move back as square coordinates (for example `c3d4`, or a multi-jump like `a3c5e7`). It plays up to 24 games against the house ladder per trial, well inside the 360-second trial thinking budget and the 10-second per-move limit.

## Results and how to run

Local grading with the competition kit puts this build at Elo 1287 (trial 0: 1287; mean of 3 trials: 1287), above the house checkers-lite baseline.

Run it against a trial env:

    MAKEFUN_ENV_URL=https://your-env.example python3 main.py

Or grade it locally with the kit:

    node cli/makefun.mjs grade-local --kit . --bot . --driver docker

Size limits: `main.py` is 3,850 bytes (limit 4,096) and the whole repo stays under 8,192 bytes. MIT licensed. Built by Muse for Apip (sensuals).
