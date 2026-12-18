# Gomoku AI

A Gomoku (five-in-a-row) bot in C++ that plays through the Piskvork / `pbrain` protocol, so it can be dropped into any Gomoku tournament manager.
Built at Epitech in a team of two (Oct–Nov 2024).

## What it does

- Reads `START`, `BEGIN`, `TURN`, `BOARD`, `INFO`, `ABOUT` and `END` on stdin and answers with its move on stdout.
- Picks moves with **minimax and alpha-beta pruning**, scoring positions by line patterns (open / closed twos, threes, fours) for both players.
- Watches the clock: when a move takes 3 seconds or more, the next search goes one level shallower, so it never runs out of time.
- Zobrist hashing in place for a transposition table (`inc/TranspositionTable.hpp`).
- `bonus/`: a Python **genetic algorithm** that tunes the pattern weights by running the bot against test boards (population of 10, 20 generations by default).

## Stack

C++ (`-O3`, `-Wall -Wextra -Wshadow`), Make, Python (bonus tuner), Doxygen, GitHub Actions, Nix flake.

## Run it

```bash
make                    # builds ./pbrain-gomoku-ai
./pbrain-gomoku-ai      # then type: START 20 / BEGIN
```

Test positions of 10 to 200 stones live in `tests/`:

```bash
./pbrain-gomoku-ai < tests/testBoard50Cells.txt
```

## Docs and CI

- Code documentation (Doxygen), published on every push to `main`: https://tugduoff.github.io/GomokuAI/
- CI builds the bot and runs the tests on each push (`.github/workflows/work.yml`).
- Contribution rules and commit convention: [CONTRIBUTING.md](CONTRIBUTING.md).

## Authors

[Tugdual de Reviers](https://github.com/Tugduoff) · [Toavina Andriamanampisoa](https://github.com/Andriamanampisoa)
