# Rubik's Cube solver

[![make.fun bounty](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/xeraaGH/rubik-solver-20261206-e1/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/xeraaGH/rubik-solver-20261206-e1/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)

A two-phase Rubik's Cube solver for the [make.fun bounty](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206):
one Node 22 program (`main.ts`, no dependencies) answers a set of ten
scrambled cubes, searching many symmetry views of each cube (rotations and
the inverse) for a short solution in the half-turn metric. Pruning tables
and exact-distance tables near the goal are generated at startup; the work
per cube is capped by a fixed node budget, never by the clock, so repeated
runs write identical answers.

Run it locally against the kit's practice set:

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=<kit>/practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

Each instance `i001`..`i010` reads `cube.txt` (a 54-letter facelet string)
and writes `solution.txt` (a space-separated move string).
