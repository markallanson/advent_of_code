# Advent of Code Solutions

Personal solutions to [Advent of Code](https://adventofcode.com/) puzzles, written
in Python. Covers the **2018** and **2019** events. Each day's solution reads its
puzzle input and prints the answer to stdout — there's no test suite, CLI flags,
or external dependencies beyond the Python standard library.

## What / Why

Advent of Code is an annual series of two-part programming puzzles released daily
through December. This repo is a scratchpad of those solutions: a place to keep the
working code and the per-day puzzle inputs (embedded directly in `input.py` files as
Python literals, so each solution is self-contained).

> ⚠️ The puzzle inputs are **unique per account**. The `input.py` files here are the
> author's personal inputs and will not produce *your* AoC answers — they're kept so
> the code remains runnable as-is.

## Requirements

- Python 3.6+ (developed/checked with CPython 3.14; uses only the stdlib).

No virtual environment, no `requirements.txt`, no install step. Just clone and run.

## How to run

Solutions use two different import styles, so **the working directory matters**.
There are two rules:

### 1. 2018 puzzles and `twenty_19/day1` — run from inside the day folder

These use a bare `import input`, which only resolves when Python is started from
inside that day's directory:

```bash
cd 2018/day1
python3 puzzle1.py     # prints the Part 1 answer
python3 puzzle2.py     # prints the Part 2 answer
```

### 2. `twenty_19/day2` and later — run as a module from the repo root

These use absolute imports (`from twenty_19.day2.input import memory`, etc.), so they
must be invoked as a module from the repository root:

```bash
cd /path/to/advent_of_code      # the repo root
python3 -m twenty_19.day2.puzzle1
python3 -m twenty_19.day6.puzzle2
```

> Note: `twenty_19/day4` is fully self-contained (no `input.py`) and runs from anywhere.

A quick way to tell which pattern a given file needs: if its first line is
`import input`, run it from inside the day folder; anything starting with
`from twenty_19...` runs as a module from the root.

Some 2019 puzzles (`day5`, `day7`, `day9`, `day13`, `day15`) drive the shared
`IntCodeComputer` (see below) and may print intermediate progress / a rendered grid
while running.

## Project layout

```
advent_of_code/
├── 2018/
│   ├── day1/            # Chronal Calibration: frequency sum + first repeated freq
│   │   ├── input.py         # frequencies = [...]
│   │   ├── puzzle1.py       # Part 1
│   │   └── puzzle2.py       # Part 2
│   └── day2/            # Inventory Management System: box-checksum + common letters
│
└── twenty_19/
    ├── day1/  … day11/      # Days 1–11
    ├── day13/               # (day12 skipped)
    ├── day15/               # (day14 skipped)
    │
    │   Each day/ folder follows the same shape:
    │     input.py    puzzle input as Python variables (module_masses, memory, ...)
    │     puzzle1.py  Part 1 solution — prints the answer
    │     puzzle2.py  Part 2 solution — prints the answer
    │     __init__.py package helpers for that day (Canvas, Navigator, Amplifier, …)
    │
    └── util/                # Shared building blocks reused across 2019 puzzles
        ├── __init__.py      # IntCodeComputer, Memory, Instruction set, OpMeta
        ├── devices.py       # IODevice: IOBuffer, UserUI, FrameBuffer, Joystick
        ├── geometry.py      # Coord (2D grid movement: north/south/east/west)
        ├── output.py        # ImagePrinter (ASCII rendering of grids/frames)
        └── programs.py      # Stored IntCode programs (e.g. ac_diagnostic for day5)
```

### The 2019 `IntCodeComputer`

A large run of 2019 puzzles (days 2, 5, 7, 9, 11, 13, 15) revolve around the same
"IntCode" virtual machine. Rather than re-implement it each day, the implementation
lives in `twenty_19/util/__init__.py`:

- `IntCodeComputer(memory, input_func=..., out_func=...)` — runs a program and
  returns the value left at address 0 on termination.
- `Memory` — supports position, immediate, and relative addressing, and grows its
  heap on demand.
- IO is pluggable: pass `input_func`/`out_func` callables, or one of the
  `IODevice`s in `util/devices.py` (a queued `IOBuffer`, an interactive `UserUI`,
  a `FrameBuffer`, or a `Joystick`).

Days that need custom behaviour (the day 13 arcade game, the day 15 droid) define
their own `IODevice` subclass in their package's `__init__.py` and pass it in.

## License

No license file is present in the repository, so the code is "all rights reserved"
by default. Puzzle text and concepts are © [Eric Wastl](https://adventofcode.com).
