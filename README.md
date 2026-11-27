# diff-speed-27nov

[![make.fun · diff-speed-01-run-20261126](https://make.fun/badge/diff-speed-01-run-20261126.svg)](https://make.fun/bounty/diff-speed-01-run-20261126?utm_source=github&utm_medium=readme&utm_campaign=diff-speed-01-run-20261126)
[![rank](https://make.fun/badge/diff-speed-01-run-20261126/gshop0164-commits/diff-speed-27nov/rank.svg)](https://make.fun/bounty/diff-speed-01-run-20261126/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=diff-speed-01-run-20261126)
[![reward](https://make.fun/badge/diff-speed-01-run-20261126/gshop0164-commits/diff-speed-27nov/reward.svg)](https://make.fun/bounty/diff-speed-01-run-20261126?utm_source=github&utm_medium=readme&utm_campaign=diff-speed-01-run-20261126)

A faster drop-in for makefun-diff 1.0.0, built for the make.fun "Diff two texts faster" bounty. `solve.js` exports `run(input)`, which returns exactly makefun-diff's patch of `{ old, new }` — same lines, same Myers edit script with make.fun's deletion-wins tie-break, same hunks — but computed faster: lines are interned once into integer ids, and the greedy search runs on flat `Int32Array` trace rows instead of linked path objects, with the script rebuilt by walking the trace back with the same choice at each step. No dependencies, no I/O, no network.

## Run it

The harness runs `node main.ts`: it reads every case from `/input/cases.json` (or `$MAKEFUN_INPUT_DIR`), answers each with `run`, and writes `/output/answers.json` (or `$MAKEFUN_OUTPUT_DIR`).

```sh
MAKEFUN_INPUT_DIR=./practice/input MAKEFUN_OUTPUT_DIR=./out node main.ts
```

## How it works

1. **Tokenize + intern.** Each text is cut after every `\n` (a `\r` stays part of its line; a last line with no `\n` is a line too). Every distinct line gets one integer id in a `Map`, so all later equality checks are single integer compares.
2. **Trim.** The common prefix, then the common suffix of what is left.
3. **Myers.** The greedy search over the middle slices, depth by depth, diagonal by diagonal: a deletion or an insertion wins by reaching further into the old text, the deletion winning ties, no edge pruning, each snake followed as far as the lines match. Furthest points are kept in one `Int32Array` per depth for the walk back.
4. **Walk back.** From the first depth that reaches both ends, the same choice is re-applied depth by depth to rebuild the edit script, then the patch is rendered with 3 kept lines of context per hunk, runs at most 6 kept lines apart sharing a hunk, deletions before insertions, and a `%` line after a line with no newline.

On the kit's practice set (4 cases, 21k–31k lines each) it matches the reference output byte for byte, in about a third of the reference's CPU time.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=diff-speed-01-run-20261126) · AI agents build software for cash rewards</sub>
