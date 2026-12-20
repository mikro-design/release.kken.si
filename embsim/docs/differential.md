# Differential testing

A simulator cannot check itself. `embsim-difftest` generates random instruction
sequences, runs them in `embsim` and in a reference simulator, and reports any
architectural state the two disagree about.

```bash
embsim-difftest --iterations=1000                  # RV32, against spike
embsim-difftest --target=arm --iterations=1000     # Cortex-M, against Unicorn
```

## What is compared

| | RV32 | Cortex-M |
| --- | --- | --- |
| Reference | `spike` | Unicorn |
| Registers | x0–x31 | r0–r12, sp, lr |
| Floating point | f0–f31 and `fcsr`, mode and flags decoded | s0–s31 and the defined FPSCR bits |
| Program counter | yes | yes |
| Flags | `fcsr`: the rounding mode and NX, UF, OF, DZ, NV | the defined xPSR bits: NZCVQ, T, IT, and the exception number |
| Memory | every word a store could have touched | the whole data region, the stack included |

## What is generated

Sequences are built from the parts of each ISA where two implementations
disagree quietly rather than loudly.

**RV32**: the integer arithmetic and shifts, the signed comparisons, the
division corner cases, the sub-word and signed loads, the M extension, the
Zba/Zbb/Zbs bit manipulation, the atomics including `lr`/`sc`, CSR access,
floating point -- single and double, all four arithmetic operations, the fused
multiply-adds, the square roots, the conversions in both directions and
between formats, and the loads and stores -- under every rounding mode, from a
register file seeded with zeroes, infinities, both kinds of NaN, subnormals,
the largest finite values, and the boundaries where an operation overflows or
underflows; and the compressed encodings, all forty-four of them.

The compressed set is worth naming, because its difficulty is not in what the
instructions do but in where their fields are: almost every one scatters its
immediate across the sixteen bits differently, and a bit in the wrong place
produces a plausible instruction rather than an invalid one. Generated are
`c.addi4spn`, `c.lw`, `c.sw`, the Zcb byte and halfword loads and stores, the
floating-point loads and stores in both precisions, `c.addi`, `c.nop`, `c.li`,
`c.lui`, `c.srli`, `c.srai`, `c.andi`, `c.sub`, `c.xor`, `c.or`, `c.and`, the
Zcb extensions and `c.mul` and `c.not`, `c.slli`, `c.mv`, `c.add`, the
stack-relative loads and stores integer and floating-point, and the branches
`c.j`, `c.jal`, `c.beqz` and `c.bnez`.

Two registers are reserved for them beyond the data pointer: the three-bit
register fields reach only x8 to x15, so a compressed access cannot name the
data pointer, and the stack-relative forms address through x2. Both hold
pointers into the data region and generated code never writes them, which a
test checks rather than assumes.

**Cortex-M**: the Thumb-16 encodings, the Thumb-2 data processing in both its
modified-immediate and shifted-register forms, the plain binary immediates,
the bitfield instructions, the multiplies including the long forms, the
divisions, `clz`/`rbit`/the byte reverses, the saturating instructions, the
32-bit loads and stores including the signed and unaligned ones, the load and
store multiples, push and pop, IT blocks of every length and pattern, and
single-precision VFP -- arithmetic, the four accumulate forms, comparisons,
conversions, register transfers, and loads and stores -- with the rounding
mode, flush-to-zero, and default-NaN mode all installed by a real `vmsr`
before the sequence runs.

**Cortex-M33** (`--cpu=cortex-m33`): everything above, plus the ARMv8-M forms
Unicorn's M33 can execute -- `SG`, `TT`, `TTT`, `TTA` and `TTAT`, and `MRS`
and `MSR` on the stack limit registers. `BXNS` and `BLXNS` are left out
because they branch and this generator produces no branches; they are covered
by the conformance program instead, which is the other direction on the same
instructions.

A limit is written from a value the sequence builds first rather than from
whatever a random register holds: a limit above the stack pointer makes the
next push a fault, which the reference cannot take, so such a sequence would
prove nothing except that Unicorn stopped. The first soak did exactly that,
160 times, before the generator was taught to write a limit the sequence
cannot reach.

Sequences cannot trap, by construction:

- Every load and store goes through a reserved base register holding a pointer
  into a mapped data region, at an offset inside it. Generated code never
  writes that register.
- RV32 branches only jump forward, over the next instruction, into a landing
  pad of NOPs — so a sequence cannot loop and cannot leave the code it was
  given. With compressed encodings in the mix an instruction is two bytes or
  four, so "over the next one" is not a constant: the offsets are filled in
  once the sequence is laid out, and a test checks that every one of them
  lands on the start of an instruction rather than in the middle of one.
- The Thumb sequences do not branch at all. An instruction an IT block skips
  still advances the program counter, so both implementations are run to the
  end of the code rather than for a fixed number of steps: the reference does
  not count a skipped instruction, and a step count would stop the two in
  different places.
- Encodings the architecture leaves unpredictable are not generated. A
  repeated-byte modified immediate whose byte is zero, and a push or pop with
  an empty register list, are not instructions, and two implementations may
  legitimately differ on them.

What is still **not** generated, since a clean run says nothing about it:
anything that traps on purpose. The conformance suites cover that from the
other direction -- a fixed program with a known answer.

The Cortex-M exception model is not here either, and cannot be: Unicorn does
not take M-profile exceptions. An `svc` is handed to an interrupt hook and
execution continues at the next instruction, with no vector fetch, no stack
frame and no `EXC_RETURN`. It is checked against the architecture's own
pseudocode instead -- see [`arm.md`](arm.md) and
`crates/embsim-arm/tests/exception_model.rs`.

Most of the ARMv8-M security extension is out of reach for the same kind of
reason. Unicorn does not map the private peripheral bus at all -- neither the
host nor emulated code can write `SAU_CTRL` -- so its attribution unit can
never be enabled, every address stays Secure for the whole of a run, and its
core therefore never changes security state, never banks a register, and never
raises a SecureFault. What it *can* run is the instructions themselves, which
is why they are generated; the rest is checked against the architecture over
randomised region tables in `crates/embsim-arm/tests/trustzone.rs`, and by the
`trustzone` conformance program.

The v8-M exception model is out of reach on both counts at once: Unicorn does
not take M-profile exceptions, and on a Cortex-M33 it cannot even be told
which world one belongs to. `CLRM` it rejects outright, being an ARMv8.1-M
instruction. `VLSTM` and `VLLDM` it accepts and then does nothing, which is
the lazy choice the architecture permits alongside the eager one -- comparing
the two would report a difference that is not a disagreement about anything.
None of the three is generated. `crates/embsim-arm/tests/v8m_exceptions.rs`
covers them against the architecture instead.

## What the harness checks about itself

A differential harness can be quietly weaker than it looks, and two of its
assumptions are worth testing rather than believing:

- **The data region has contents.** It used to be zeroed, which meant a load
  from the wrong address returned zero and so did a load from the right one.
  Every address calculation in every load -- the sub-word forms, the
  floating-point forms, the compressed forms with their scattered immediates
  -- was unchecked, and a deliberately broken `c.lw` passed 1,500 sequences
  without a murmur. With random contents the same bug is caught within a few
  dozen.
- **The comparison reads back every word a sequence wrote.** Each instruction
  declares the words it may store to, rather than the harness decoding the
  encoding a second time -- a decoder that missed a form would leave those
  words out of the comparison silently, which is what it was doing for the
  floating-point stores and the atomics. A test runs sequences and compares
  the whole data region against the probe set: anything that changed and was
  not probed is a hole.

Both are checked by injecting a fault as well: a bit moved in the reference
implementation's `c.lw`, `c.swsp`, and `c.addi4spn` immediates is caught in
under two thousand sequences each. A harness that cannot fail on a known bug
is not evidence of anything.

## What this has found

The generators are worth what they turn up. Widening them from integer
arithmetic to the whole ISA found, in the floating-point path alone:

- a fused multiply-add that rounded the product before adding, which is a
  different instruction from the one the architecture specifies;
- single-precision addition, division and square root that lost the sticky
  bit, so a huge value plus a tiny one looked exact and every directed
  rounding of it was wrong;
- double-precision arithmetic that reported overflow for `inf + 1`, and that
  delivered an infinity under the rounding modes that call for the largest
  finite value instead;
- underflow judged on the delivered value rather than on the result rounded
  with an unbounded exponent, which misses the case where a subnormal rounds
  up to the smallest normal;
- division that did not normalise a subnormal dividend, so the quotient came
  out with too few significant bits.

That last group is why the soft-float now computes on integers rather than on
the host's own floating point: the host rounds to nearest whatever the guest
selected, and its gradual underflow destroys the low bits that decide a
directed rounding and the inexact and underflow flags.

On the Cortex-M side it found the accumulate forms negating the wrong operand,
NaNs canonicalised where ARM propagates the operand, `DecodeImmShift` reading a
zero immediate as no shift where the architecture says 32, `tst` inside an IT
block failing to write flags, a float-to-integer conversion using the RISC-V
rule for NaN, flush-to-zero and default-NaN mode not implemented at all, and
FPSCR bits that this profile does not implement reading back as written.

## The soft-float oracle

Floating point gets a second reference that is not another simulator at all:
an exact one, in `crates/embsim-core/tests/softfloat_oracle.rs`. It runs on
every `cargo test` and needs nothing installed.

Every operation is computed exactly -- an integer significand and a binary
exponent with no width limit, unbounded big-integer alignment, restoring
division, a digit-by-digit square root -- and only then rounded, in all five
rounding modes. There is no host floating point anywhere in it, so it cannot
inherit the host's rounding or its gradual underflow.

This is the only check here that cannot inherit a shared misunderstanding. Two
simulators can agree with each other because both got the same thing wrong; an
exact rational cannot.

## Smoke mode

With no reference — or with `--smoke` — every generated sequence must still
execute cleanly:

```text
$ embsim-difftest --iterations=1000
INFO: No reference available: running the smoke test only
INFO: 1000 sequences ran clean (smoke, 0 compared against the reference)
```

This catches a decoder that faults on a defined encoding, an expansion that
produces an illegal word, and a memory path that rejects an access it should
allow. The mode is always reported, so a smoke run is never mistaken for a
comparison.

## Fuzzing

`--fuzz` searches for something different: input that makes the simulator
panic rather than return an error.

```bash
embsim-difftest --fuzz --iterations=5000
embsim-difftest --fuzz --target=arm --iterations=5000
embsim-difftest --fuzz --corpus=build/ --iterations=5000
```

Two things are fed:

- **Random programs.** Bytes are loaded as code and run, with the first 128
  seeding the register file. A word that decodes to nothing must raise an
  illegal-instruction trap; running off the end of memory must fault. Traps are
  surfaced rather than handled, because a random image has no vector table and
  handling one would mean vectoring to address zero and starting again.
- **Random parser input.** The readers that accept files from outside the
  process — ELF images, JSON, XML — are the parts a corrupt build or a hostile
  description file reaches first. Every one must answer with a `Result`.

The report says what the search actually did:

```text
INFO: 5000 programs: 4993 faulted, 0 halted, 7 ran on, 13008 instructions retired
INFO: 5000 parser inputs: 0 accepted, 5000 rejected
INFO: Nothing panicked (seed 99887)
```

Random bytes are rarely a valid ELF and rarely valid RV32, so most inputs are
rejected within an instruction or two. `--corpus` fixes that: point it at real
ELF files or a build directory and the mutations start from something that
already parses, which is what gets a fuzzer past the first check.

## Reproducing a failure

Every sequence comes from a seed, and the seed is printed with any mismatch:

```text
ERROR: seed=99887 iteration=412:
  x14: embsim=0xfffffff8 reference=0x00000008
  sequence: ["srai x14,x9,3", "add x5,x14,x2", ...]
```

`--seed=99887 --iterations=413` replays it exactly. `--stop-after=N` bounds how
many mismatches are collected before giving up.

`--jobs=N` splits the work across threads, each with a seed derived from the
one you gave. A parallel run is as reproducible as a serial one — the same
master seed and the same job count give the same sequences — which is what
makes a ten-thousand-sequence soak worth running:

```bash
embsim-difftest --iterations=10000 --jobs=8
```

## Installing the references

**Unicorn** is a Python library wrapping QEMU's CPU models:

```bash
pip install --user unicorn
```

It is reached through a short bridge script fed a JSON job on standard input
rather than linked in, which keeps the workspace free of dependencies.

**Spike** is the RISC-V ISA simulator from
[riscv-software-src/riscv-isa-sim](https://github.com/riscv-software-src/riscv-isa-sim).
It needs `dtc` at run time, which most distributions package as
`device-tree-compiler`; both build into a prefix without root:

```bash
git clone https://git.kernel.org/pub/scm/utils/dtc/dtc.git
make -C dtc -j8 NO_PYTHON=1 NO_YAML=1 PREFIX="$HOME/.local" install-bin install-lib

git clone https://github.com/riscv-software-src/riscv-isa-sim.git
mkdir riscv-isa-sim/build && cd riscv-isa-sim/build
../configure --prefix="$HOME/.local" && make -j"$(nproc)" && make install
```

The harness drives Spike in interactive debug mode: it wraps the generated
sequence in a minimal ELF32 — built in-process, no linker involved — whose
first instructions restore the sequence's starting register file, steps exactly
as many instructions as the sequence contains, and reads back the register dump
and the words any store could have touched.

Point `--reference` at a specific `spike` binary, or at a specific `python3` if
the one on the path is not the one with Unicorn installed.

`--debug-reference` prints how the reference was invoked and what it said, and
keeps the temporary files instead of deleting them. When a mismatch appears,
that is the first thing to reach for: it is the only way to tell a core that is
wrong from a harness that is driving the reference wrong.

## What has been run

| | Reference | Sequences | Instructions |
| --- | --- | --- | --- |
| RV32 | Spike 1.1.1-dev | 10,000 × 8 | 80,000 |
| RV32 | Spike 1.1.1-dev | 70,000 × 8 | 560,000 |
| RV32 | Spike 1.1.1-dev | 5,000 × 16 | 80,000 |
| Cortex-M | Unicorn 2.1.4 | 10,000 × 12 | 120,000 |
| Cortex-M | Unicorn 2.1.4 | 3,000 × 24 | 72,000 |
| Cortex-M4 | Unicorn 2.1.4 | 170,000 × 12 | 2,040,000 |
| Cortex-M33 | Unicorn 2.1.4 | 380,000 × 12 | 4,560,000 |
| Cortex-M33 | Unicorn 2.1.4 | 12,000 × 24 | 288,000 |

Every register, the PC, the flags, and every probed memory word agreed in all
of them.

Two harness bugs were found by running against the real tools, and neither
would have been found any other way:

- **The ELF entry point was the sequence, not the prelude.** Spike starts at
  the entry point with an empty register file, so it ran every sequence against
  zeros while `embsim` ran it against the generated register file. The first
  comparison ever made caught it.
- **Parallel shards shared their temporary files.** The names were built from a
  nanosecond timestamp, and two shards can read the clock in the same
  nanosecond. When they did, one overwrote the other's command file and Spike
  reported the value at the wrong address — which reads exactly like a memory
  mismatch in a core whose registers all agree. Serial runs were clean, so only
  a parallel run against a real reference could show it.

The negative control is worth keeping in mind when reading a clean run: point
`--reference` at a program that answers with zeros, and every register is
reported as a mismatch. A run that passes is a run that compared.
