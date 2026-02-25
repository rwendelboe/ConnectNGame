# AGENTS.md

## Cursor Cloud specific instructions

This is a single-file C++ console game (Connect N). No package manager, build system, or external services are needed.

### Build & Run

```bash
g++ -o ConnectNgame ConnectNgame.cpp
./ConnectNgame
```

The game is interactive (reads from stdin). To test non-interactively, pipe input:

```bash
echo -e "3\n0\n1\n2" | ./ConnectNgame
```

The first input is the connection size (3, 4, 5, or 6). Subsequent inputs are column numbers for player moves.

### Notes

- Compilation produces warnings (unused variables, assignment-as-condition in `while` loop) — these are pre-existing in the source and not build failures.
- There is no test suite, linter, or CI configuration. Validation is done by compiling and running the game.
- The compiled binary (`ConnectNgame`) is gitignored and should not be committed.
