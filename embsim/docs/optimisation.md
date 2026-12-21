# The optimisation pipeline

`embsim profile` answers two questions about a firmware image: where did the
run spend itself, and what kind of problem is that code. It is measurement
first — every claim it makes is traceable to a number it prints — and advice
second.

```text
$ embsim profile --top=3 firmware.elf
34261 instructions, 34902 cycles, 40 basic blocks entered (heuristic classifier)

main: 85.18% of the run, compute_bound_alu_heavy (confidence 0.65)
  - Apply strength reduction to the arithmetic in the loop
  - Simplify the expression algebraically before it is evaluated
  - Use a multiply-accumulate instruction where the target has one
init_matrix: 10.61% of the run, compute_bound_alu_heavy (confidence 0.60)
  ...

Hottest code:
  0x00000170  lw a4, 0(a5)                     x3840
  0x00000172  lw a1, 0(a3)                     x3840
  0x0000017a  mul a4, a4, a1                   x3840
  0x0000017e  add a2, a2, a4                   x3840
  0x00000180  bne a5, a6, 0x170                x3840
```

## How it measures

**Hotspots** come from the coverage model's basic-block entry counts,
attributed to the symbol that contains each block. The unit is the function
because that is what someone can go and change.

**The instruction mix** is measured statically: each hot block is decoded from
the ELF and weighted by how often it ran. Nothing is counted in the execution
path, so profiling a run of hundreds of millions of instructions costs the same
as running it. The walk stops at each block's control transfer, since what
follows in memory is not what runs next.

**The feature vector** is 29 numbers: the instruction mix, the shape of the
code, what the run cost, and what it ran on. The raw values are what a person
reads; a normalised copy scaled into `[0, 1]` is what distances are measured
in, because a distance is meaningless when one dimension counts in millions and
another in percent.

## How it classifies

Two classifiers, one vocabulary.

**Threshold rules** say what a person would say reading the numbers: more than
half the instructions are loads and stores, so this is memory-bound; the
division share is over 5%, so the divisions matter. Every rule that fires
contributes, because a hotspot can be both memory-bound and division-heavy and
naming only the first would hide half the problem.

**A self-organising map** learns the shapes that actually occur in one
codebase. It is only used once thirty hotspots have accumulated in a store —
before that it would be describing noise, and the rules are right whatever the
history. Each node is labelled from its own weight vector using the same
patterns the rules use, so both classifiers speak alike, and a hotspot near a
boundary reports its neighbours as secondary labels.

Pass `--store=FILE` to accumulate runs. The map is trained on what is already
stored, before the current run is added: classifying a hotspot with a map that
has just been shown it would be measuring the map against itself.

## What the code says

The classifier reads the instruction *mix*. The diagnosis reads the hotspot's
own instructions and recognises what they are doing:

| Shape | How it is recognised | What it means |
| --- | --- | --- |
| Pointer chase | A load whose value the next instruction branches on | The loop runs at the speed of load-to-use latency |
| Multiply-accumulate | Two loads, a multiply, and something to accumulate into | A dot product, filter, or matrix inner loop |
| Branch cascade | Four or more branches among the hottest lines | A switch or a state machine walking its input |
| Tight loop | A body of eight instructions or fewer that the hotspot spends itself in | The loop's own test and branch are a large share of it |

Only the hottest half of the excerpt counts, so a prologue that runs once does
not make a loop look branchy. The shapes are read off instruction *classes*
rather than mnemonics, so the same rules work on both cores.

Each finding carries the numbers it was read off, so it can be disagreed with:

```text
main: Multiply-accumulate inner loop
  [high] Multiply-accumulate inner loop -- load 27%, mul 13%, shift 0%
  ~15%  Unroll the inner loop two to four times
         two to four accumulators, summed at the end
  ~ 5%  Check the M extension is enabled
         -march=rv32imc
```

The percentages are estimates and are shown as estimates. Only the top three
are added into the total, and the total is capped: these numbers do not
compose, and a larger one would be a fiction.

## The goal

`--goal=speed` (the default) looks for cycles. `--goal=flash` looks for size,
which on a part with flash wait states is often the same thing — it puts `-Os`
at the top of the advice, asks for the compressed encodings on RV32, and
suggests letting the linker drop what is never called.

The goal reaches the experiments too, so `--goal=flash --experiment` builds and
measures size-oriented variants rather than speed-oriented ones.

## The case document

`--output=FILE` writes the full result: the hotspot, the run's counters, the
feature vector, the classification, the disassembly excerpt, the constraints an
optimisation must respect, and any earlier cases with the same diagnosis.

The constraints are stated rather than assumed, because they are the difference
between advice that can be applied and advice that cannot:

```json
{
  "exact_semantics_required": true,
  "no_heap": true,
  "inline_asm_allowed": false,
  "code_size_budget_pct": 10,
  "stack_budget_bytes": 256,
  "target_speedup_pct": 10
}
```

Supply your own with `--constraints=FILE`; anything the file does not mention
keeps its default.

This document is what the Python original sent to a language model. The port
has no HTTPS stack and no LLM client, so it writes the document instead — the
step is a `curl` or a paste away rather than absent.

## Experiments

`--experiment` goes further: it builds the flag variants the diagnosis
suggests, confirms each still computes the right answer, simulates it, and
compares. The variants come from two places — what the hotspot's own code
suggests, and whether the flags already in the baseline are earning their
place.

```bash
embsim profile firmware.elf --experiment \
  --baseline-flags=config.mk \
  --build-cmd="arm-none-eabi-gcc {flags} -T link.ld -o {out} startup.c main.c" \
  --build-out=build/variant-{id}.elf \
  --correctness-cmd="./run-tests.sh {elf}" \
  --arch=arm
```

```text
Experiment results
========================================================================
Variant                                      Speed      Code    Result
main: remove -funroll-loops                 +16.5%     +4.3%    accept
main: -Os instead of -O3                    +14.3%     +3.4%    accept
main: -O2 instead of -O3                    +11.0%     +4.6%    accept
main: -ftree-vectorize                       +8.8%     +4.8%    accept

Best accepted: main: remove -funroll-loops (+16.5% speed, +4.3% code)
```

- `{flags}` becomes the variant's flags as separate arguments, `{out}` its ELF
  path, `{id}` a name unique to the variant, and `{elf}` the built image for
  the correctness command. No shell is involved: the parts become an argument
  vector directly.
- A flag that could be read as shell or Make syntax never reaches a build
  command. The check is a whitelist of inert argument shapes, not escaping.
- The build environment is inherited minus anything whose name looks like a
  credential. A compiler has no use for one.
- **Correctness is checked before speed.** Without `--correctness-cmd` nothing
  can be accepted: the simulator can say a run ended the same way, not that it
  computed the right answer. A wrong program is arbitrarily fast.
- Cheap changes are tried before risky ones, so the first accepted result is
  the one that costs least to keep.
- Rejections are kept and reported. Knowing that `-funroll-loops` cost 4% of
  the flash and bought nothing is a result.

## Options

| | |
| --- | --- |
| `--arch=rv32\|arm` | Which core to profile on (default: read from the ELF) |
| `--top=N` | How many hotspots to report (default 5) |
| `--goal=speed\|flash` | What to optimise for (default speed) |
| `--max-steps=N` | The profiling run's instruction budget |
| `--uart-base=ADDR` | Map a polled UART, for firmware that prints |
| `--store=FILE` | Remember this run, and learn from earlier ones |
| `--constraints=FILE` | What an optimisation is allowed to do |
| `--output=FILE` | Write the full result as JSON |
| `--experiment` | Build and measure the variants suggested |
| `--min-speedup=PCT` | What counts as an improvement (default 3) |
| `--max-experiments=N` | How many variants to try (default 10) |

A run that hits its step budget exits 1: the shares it reports describe only
the part of the program that ran, and treating that as a profile of the whole
would be wrong.
