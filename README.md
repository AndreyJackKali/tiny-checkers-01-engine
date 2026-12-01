# Tiny Checkers 01 Engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/AndreyJackKali/tiny-checkers-01-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/AndreyJackKali/tiny-checkers-01-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Deterministic Python 3.13 English draughts engine (`<= 4,096 B`) for [make.fun/bounty/tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201) using 32-bit bitboards, iterative-deepening PVS with aspiration windows (`delta=35`), transposition table, deterministic soft-cutoff node budget (`5k/10k/20k` by gauntlet level), killer/history move ordering, LMR, reverse/normal futility pruning, and checkers-specific positional + endgame evaluation. Verified 0/1,577 oracle diffs with zero wall-clock reads and zero unseeded randomness.
