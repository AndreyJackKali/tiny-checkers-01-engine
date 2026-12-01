# Tiny Checkers 01 Engine

Deterministic Python 3.13 English draughts engine (`<= 4,096 B`) using 32-bit bitboards, iterative-deepening PVS with aspiration windows (`delta=35`), transposition table, deterministic soft-cutoff node budget (`5k/10k/20k` by gauntlet level), killer/history move ordering, LMR, reverse/normal futility pruning, and checkers-specific positional + endgame evaluation. Verified 0/1,577 oracle diffs with zero wall-clock reads and zero unseeded randomness.
