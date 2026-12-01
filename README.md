# Tiny Checkers 01 Engine

Deterministic Python 3.13 English draughts engine (`<= 4,096 B`) using 32-bit bitboards, iterative-deepening PVS with aspiration windows, transposition table, deterministic soft-cutoff node budget, killer/history move ordering, LMR, reverse/normal futility pruning, and checkers-specific positional + endgame evaluation. Zero wall-clock reads and zero unseeded randomness.
