# Performance

## Throughput

`embsim-bench` runs a two-instruction loop — an increment and a backward jump —
and reports the median of five samples of two million instructions each, after
a hundred-thousand-instruction warmup. It is the same program and the same
method the Python original's benchmark used, so the two numbers compare
directly.

```bash
make bench
```

On one x86-64 Linux machine:

| | `mikrosim` (CPython 3) | `embsim` (Rust, release) | |
| --- | ---: | ---: | ---: |
| instrumented | 58,022 instr/s | 15,887,921 instr/s | 274× |
| `--fast` | 69,100 instr/s | 20,272,969 instr/s | 293× |

Treat these as a ratio, not an absolute. A tight two-instruction loop is the
best case: it is entirely in one memory region, takes one branch the predictor
learns immediately, and touches no MMIO. Real firmware runs slower in both
implementations, and the gap narrows where the work is in the observability
rather than in the instructions.

What `--fast` switches off is runtime coverage and per-instruction access
tracking. It is worth about 30% here and costs the coverage export, the MMIO
watch display, and watchpoints, so it belongs on soak runs rather than on the
runs you gate on.

## What the timing model claims

Cycles advance per simulated instruction under a configurable model:

```
cycles = base_cycles
       + fetch penalty from the code memory interface
       + load or store penalty from the data memory interface
       + branch penalty from the branch target buffer
```

There is no pipeline, no clock tree, and no modelled bus contention, and the
cycle costs are placeholders rather than measurements: `hard_cycles=10` is a
round number that puts a line fill an order of magnitude above a hit, not a
figure taken from a part. Nothing here has been calibrated against hardware.

So the model is a screening tool. It can rank two builds of the same firmware
and explain the ranking in terms of its own cache and branch events, which is
what makes it useful for judging an optimisation. It cannot predict what
silicon will do, and a percentage it produces is a percentage of its own
model. Treating one as a hardware result requires calibrating the cycle costs
against the exact binaries flashed to the exact board — which means having
both, and is a separate exercise from anything in this repository.

The distinction matters more than it sounds. A change that the model says
costs 0.2% can cost ten times that on a board, because the model is counting
events and the board is paying for them at a price the model was never told.

The branch target buffer is a small direct list with least-recently-inserted
replacement. By default it allocates only for backward branches, which is the
backward-taken heuristic, and treats two branches in the same word as aliasing.
Both are configurable; see [the stub format](hw-stubs.md).

`wfi` with a CLINT configured does not spin. The core stops clocking, the timer
fast-forwards to the next compare match, and the skipped cycles are reported
separately as `wfi_idle_cycles` rather than charged as executed instructions —
so an idle loop does not inflate the instruction count of a run that was mostly
asleep.

## Where the time goes

The hot path is fetch, decode, dispatch, commit. Three choices shape it:

- **The state has one owner.** No proxying, no per-access indirection.
- **Compressed instructions are expanded, not decoded separately**, so the
  execute path sees one instruction format.
- **Region lookup remembers its last hit.** Code and data accesses stay inside
  one region for long stretches, so a single remembered index captures what the
  original's four-entry move-to-front list did, without the list maintenance on
  every hit.

Peripheral lookup and the stub store are both page-indexed, so an ordinary RAM
miss stays constant-time however many devices or stubs a project configures.
