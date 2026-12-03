# Tiny Checkers Engine v2 (NNUE)

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/kakashihcm/makefun-checkers-02/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/kakashihcm/makefun-checkers-02/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

My entry for the make.fun bounty "The strongest checkers engine in 4 KB of Python, 1 December 2026": https://make.fun/bounty/tiny-checkers-01-run-20261201

## What it is

A checkers (English draughts) engine in a single Python file of at most 4,096 bytes, standard library only. It plays the house ladder through the env at `MAKEFUN_ENV_URL`. Search is negamax with principal-variation search and iterative deepening under a fixed node budget (never a clock, so trials replay byte for byte), with a transposition table, killer/history tables, reverse futility pruning, late-move reductions and quiescence through every forced capture, on 36-bit bitboards. Evaluation is a small 128 -> 4 -> 1 NNUE (clipped ReLU, int8 weights, incrementally updated accumulator) trained on deep-search labels from a 30k-node teacher.

## Results (grade-local trial-0, quiet machine)

- Round 1 (H=4, 7,000 v1-teacher labels): Elo 1208 (6W/11D/7L). v1 with hand-written eval measured 1011, so the NNUE is worth about +200.
- Round 2 (distillation, 7,000 v2-teacher labels): Elo 1304.
- Round 3 (17,000 labels, 120 epochs): Elo 1328 best run, ~1310 typical (re-runs 1288-1328; single-trial error ~±40). H=6, 240 epochs and ProbCut were tried and gave no gain, so they were dropped.
- Final config (shipped): round-3 120ep weights, H=4, no ProbCut, node budgets 4,000/15,000/15,000 by opponent rating. At the 15k top budget: Elo 1261 (4W/16D/4L), replay matched byte for byte, think sum 247s of the 360s trial clock (113s margin). The budget was cut from 20k because 20k trials used 306-346s — too close to the clock; a clock blowout would leave the entry unranked, so safety wins over ~30 Elo.
- The prize bar (~1460) is ~140 Elo away; losses cluster against the nodes-125k opponent, so search depth, not eval, is the binding constraint.

`main.py` is the whole engine (Python 3.13, stdlib only, no model calls, reads no other file). It is packed with `makefun compress` (LZMA); the unpacked source is kept in the repo for the transcript gate.
