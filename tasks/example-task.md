# Example task — REPLACE ME

This is a deliberately neutral example showing the task-file convention.
Delete it and add your own under `tasks/` (any `.md` file; its full text
becomes the agent's task). The template ships no project-specific prompts.

## Objective

Build a small CLI tool called `fib` in this repository that prints the first
N Fibonacci numbers and supports `--json` output.

## Deliverables

1. `fib.py` — argument parsing, `--json`, sensible exit codes.
2. `test_fib.py` — unit tests covering N=0, N=1, large N, and `--json`.
3. `PROGRESS.md` — running log the agent appends to after every turn.

## Definition of done

- `python3 -m pytest test_fib.py` passes.
- `python3 fib.py 10` prints `0 1 1 2 3 5 8 13 21 34`.
- `PROGRESS.md` documents what was done and what remains.

## Notes for multi-turn runs

State does not survive between turns except on the filesystem, so keep
everything on disk (this task asks for exactly that via `PROGRESS.md`).
When this file is used with the default `Wazi Agent Task` workflow
(6 turns), each turn completes the next coherent chunk and the runner
carries the tail of the previous turn's answer into the next prompt.
