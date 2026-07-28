# AGENTS.md

Guidance for AI coding agents working in this repo. Read this before editing or
running anything.

## What this repo is

Personal solutions to Advent of Code (2018 & 2019 events) in Python. Each day's
`puzzle1.py`/`puzzle2.py` reads its input from a sibling `input.py` and prints the
answer to stdout. **There are no tests, no build step, no linter config, and no
dependencies beyond the Python standard library.** "Working" means "runs and prints
a number" — verify changes by executing the file and confirming it still produces
output without error.

## Running solutions — the working directory is critical

There are **two incompatible import styles** and getting this wrong is the #1 way
to break things:

### Style A — bare `import input` (run from INSIDE the day folder)

Applies to **all 2018 puzzles** and **`twenty_19/day1`**:

```bash
cd 2018/day1 && python3 puzzle1.py
cd twenty_19/day1 && python3 puzzle2.py
```

If you run these as `python3 -m ...` from the repo root they raise
`ModuleNotFoundError: No module named 'input'`. That is expected, not a bug — cd in.

### Style B — absolute `from twenty_19...` imports (run as a module from repo root)

Applies to **`twenty_19/day2` through `day15`**:

```bash
python3 -m twenty_19.day2.puzzle1
python3 -m twenty_19.day6.puzzle2
python3 -m twenty_19.day13.puzzle1
```

You **must** run from the repo root (the directory containing `twenty_19/`), because
the packages reference each other absolutely (e.g. `day13`'s `__init__` imports
`from twenty_19.day8 import print_image`).

> Exception: `twenty_19/day4` is self-contained (no `input.py`, no cross-package
> imports) and runs from anywhere.

**How to detect which style a file uses:** read line 1. `import input` → Style A
(cd into the folder). `from twenty_19...` → Style B (module from root).

## Repo layout (one line each)

```
2018/<day>/            2018 puzzles. Each: input.py, puzzle1.py, puzzle2.py. Style A.
twenty_19/<day>/       2019 puzzles, same per-day file shape. day2+ use Style B.
twenty_19/util/        Shared stdlib building blocks for the 2019 IntCode puzzles:
  __init__.py            IntCodeComputer + Memory + Instruction classes + OpMeta
  devices.py             IODevice ABC and impls: IOBuffer, UserUI, FrameBuffer, Joystick
  geometry.py            Coord (2D grid, north/south/east/west neighbours)
  output.py              ImagePrinter — ASCII rendering of flat pixel lists
  programs.py            Hard-coded IntCode programs (ac_diagnostic, etc.)
```

2019 coverage: **day1–day11, day13, day15**. `day12` and `day14` were never written.
(`day4` exists despite some older notes claiming otherwise.)

## Conventions & gotchas

- **`input.py` is a Python module, not a text file.** Puzzle data is stored as
  variables (`frequencies = [...]`, `memory = [...]`, `module_masses = [...]`),
  then imported. To change a day's input, edit the variable — do **not** add file
  reading or argparse.
- **Inputs are account-specific.** The numbers in these `input.py` files belong to
  the original author's AoC account and will not match a different account's
  expected answers. Don't "fix" a different-looking answer by altering input data.
- **`__init__.py` doubles as the day's helper module.** Several 2019 days put
  reusable logic (e.g. `Canvas` in day11, `Navigator`/`Map` in day15, `Amplifier`
  in day7, `GamePlayerDevice` in day13) in the package `__init__.py` and import it
  via `from twenty_19.dayN import ...`. When adding a class to a day, put it there.
- **`print()` is the result channel.** Solutions print the answer; there's no
  return value to assert on. Some 2019 IntCode puzzles also stream progress (grids,
  scores) to stdout while running — that's intentional, not debug noise.
- **`IntCodeComputer` is the hot path.** Defined in `twenty_19/util/__init__.py`.
  IO is pluggable (`input_func`/`out_func` callables or an `IODevice`). When
  extending it, keep `debug = False` at the top — flipping it `True` turns on
  verbose per-instruction tracing and is the supported way to inspect runs.
- **Python 3.6+ required.** Uses f-string-free `.format()` and `enum`/`abc`. No
  third-party packages.
- **`__pycache__/` and `*.pyc` are gitignored** — safe to delete; never commit.

## Do / Don't

- **Do** verify a change by actually running the affected `puzzle*.py` (using the
  correct run style above) and confirming it still prints cleanly.
- **Do** keep new day logic in `__init__.py` so absolute imports keep working.
- **Don't** introduce dependencies, pytest, type hints requirements, or a
  `requirements.txt` unless explicitly asked — the zero-dep, run-from-stdin-to-stdout
  nature is the point of this repo.
- **Don't** normalize the two import styles into one (e.g. rewriting 2018 to use
  absolute imports) without an explicit request; it would obscure the original work.
