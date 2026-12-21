# embsim

A deterministic firmware-verification simulator for RV32 and ARMv7-M, written
in Rust with no external crates.

It is for the things that are awkward on real hardware: running a driver
against a peripheral that does not exist yet, proving a bring-up sequence still
does what it did last month, debugging a fault at source level in CI, and
finding which loop is eating the flash budget. It is not a cycle-accurate SoC
emulator, and it does not claim to be.

```console
$ embsim firmware.elf --uart-base=0x10000000 --run --no-gdb-server
UART Polling Test
Waiting for characters...
INFO: Halted: exit: 0
```

It is a port of [`mikrosim`](https://github.com/mikro-design/mikrosim.py), the
Python simulator of the same design, and keeps its file formats and option
names so existing stub files, captures, and scripts carry over.

## Install

Prebuilt binaries for Linux, macOS (Intel and Apple Silicon), and Windows are
attached to each [release](https://github.com/mikro-design/embsim/releases),
with SHA-256 sums:

```bash
tar xzf embsim-linux-x86_64.tar.gz && cd embsim-linux-x86_64 && ./embsim --version
```

Or build it, which needs nothing but a Rust toolchain because there are no
dependencies to fetch:

```bash
git clone https://github.com/mikro-design/embsim.git
cd embsim && cargo build --release      # about ten seconds
```

`cargo install --path crates/embsim-cli` puts `embsim` on your path.

## One command

| | |
| --- | --- |
| `embsim firmware.elf` | Run and debug RV32 (RISC-V) or Arm Cortex-M firmware; the core is read from the ELF |
| `embsim profile firmware.elf` | Say where a run spends its time, and why |

The release archives contain only `embsim`. The workspace also builds three
tools for embsim's own development and CI -- `embsim-difftest` (compare
against Spike or Unicorn, and fuzz both cores), `embsim-covgate` (fail a build
on too little coverage) and `embsim-bench` (throughput) -- which are not
shipped.

## Two cores, one machine underneath

`embsim` runs RV32 and Cortex-M images, choosing the core from the ELF header
(`--arch=rv32|arm` when there is no ELF to read). Everything
below the decoder is shared — memory map, MMIO bus, stubs, capture, replay,
assertions, coverage, tracing, snapshots, GDB, RTT — so a workflow written for
one works on the other.

```bash
embsim firmware.elf --target=stm32f4 --run --no-gdb-server
```

`--target` installs a chip profile (`generic`, `nrf52`, `stm32f1`, `stm32f4`)
so a driver written for that part runs without a stub file.

| Area | What is there |
| --- | --- |
| RV32 | RV32I with M, A, C, the Zba/Zbb/Zbs/Zcb subsets, and F and D on a hand-written soft-float backend; machine mode with the WARL behaviour the privileged tests check |
| ARMv7-M | Cortex-M3: Thumb-16 and Thumb-2, IT blocks, the DSP extensions, the exception model with banked stacks and `EXC_RETURN`, NVIC, SysTick, SCB, the memory protection unit, the exclusive monitor, and floating point in both precisions |
| ARMv8-M | `--cpu=cortex-m33`: TrustZone -- the attribution unit, the banked register set, `SG`/`BXNS`/`BLXNS`, `TT`, SecureFault, the stack limits, the exception model with its additional state context, integrity signatures and per-exception targeting, and a PMSAv8 protection unit and system control block for each world |
| Debugging | GDB remote sessions on both cores, a terminal debugger, and the Segger RTT data and command channels |
| Verification | MMIO capture and replay, assertions, hardware stubs, peripherals in another process over a socket (including real RTL under cocotb), CMSIS-SVD naming, access reports, runtime coverage, snapshots, execution traces |
| Analysis | Hotspot profiling with optimisation advice, differential testing, and fuzzing |
| Hosts | Linux, macOS, and Windows |

## What it is good for

**Debug firmware at source level, in CI or by hand.** The GDB stub is tested
against a real `gdb-multiarch` on both cores; `--debug` opens a terminal
debugger instead when the question is small.

```console
$ embsim firmware.elf --debug
(embsim) break 0x104
(embsim) continue
Breakpoint hit at 0x00000104
(embsim) until reg a0 0x20000000
```

**See what a driver does to hardware that is not there.** Detection mode
records every unmodelled access and writes a stub template; assertions turn a
known-good sequence into a contract that fails the run at the first
disagreement.

```console
$ embsim firmware.elf --mmio-watch --svd chip.svd --run
[mmio] WRITE 0x40023800 RCC->CR  = 0x00010001  (pc 0x08000124, cycle 66)
         HSEON : off (0) -> on (1)  (external oscillator enable)
```

**Regress a bring-up sequence.** Record the MMIO traffic once, replay it on
every commit; a diverged run stops at the first difference and names it.

**Gate on what the tests actually reached.** Runtime coverage counts basic
blocks, edges, branch outcomes both ways, MMIO registers and exception causes.
`--cov-export` writes it as JSON for CI to check.

**Find the slow part.** `embsim profile` ranks the functions a run spent itself
in, then reads their instructions rather than just their instruction mix:

```console
$ embsim profile --top=1 firmware.elf
main: 85.18% of the run, compute_bound_alu_heavy (confidence 0.65)
main: Multiply-accumulate inner loop
  [high] Multiply-accumulate inner loop -- load 27%, mul 13%, shift 0%
  ~15%  Unroll the inner loop two to four times
         two to four accumulators, summed at the end
```

With `--experiment` it builds the variants it suggests, checks each still
computes the right answer, measures it, and keeps only what is faster.

The [usage guide](docs/usage.md) covers all of this properly.

## How it is checked

A simulator that is wrong is worse than no simulator, so the evidence matters
more than the feature list.

| | |
| --- | --- |
| **Conformance** | 67 riscv-tests, 91 riscv-arch-test binaries, a riscv-torture binary, and a hand-written Cortex-M suite, run on every `cargo test` |
| **Differential** | 500,000 random RV32 sequences against Spike 1.1.1, and 760,000 random Cortex-M sequences against Unicorn 2.1.4 — on a Cortex-M4 and on a Cortex-M33 — comparing every register, the floating-point registers and their flags, the PC, the status word, and every byte a store could have touched |
| **An exact reference** | Every floating-point operation checked against an arbitrary-precision rational computed with no floating point at all, in all five rounding modes, on every `cargo test` |
| **The architecture as the reference** | The Cortex-M exception model — entry, return, priority arbitration, and on ARMv8-M the two worlds' frames and the state that crosses between them — against the architecture's own rules written out again, over randomised state. Unicorn does not take M-profile exceptions, so there is nothing else to compare it to |
| **Real debuggers** | An actual `gdb-multiarch` driven through 23 checks on both cores, in CI |
| **Property tests** | Randomised GDB sessions checked against the machine they describe, randomised bus traffic checked against an independent model of the dispatch rules |
| **Fuzzing** | Random programs on both cores, and random bytes to the ELF, JSON, and XML readers |
| **Platforms** | The whole suite runs on Linux, macOS, and Windows on every push |
| **Strict suites** | 53 tests that check the core *refuses* what the specification forbids: reserved encodings, exact trap causes and values, WARL masking, the exception frame layout, BASEPRI's backwards numbering, bus window boundaries, and malformed RSP packets |
| **Tests** | 862 of them, in the same commits as the code they cover |

The differential generators cover the integer ISA, the M, A and bit-manipulation
extensions, CSR access, floating point in both precisions, and all forty-four
compressed encodings on the RV32 side; and Thumb-16, Thumb-2, IT blocks, the
DSP extensions, single-precision VFP, and the ARMv8-M security instructions
Unicorn can execute, on the Cortex-M side — the
double-precision half has no reference to compare against, and is covered from
the architecture instead. What they still do not reach, stated because a clean
run should not be read as more than it is: anything that traps on purpose, and
on the ARM side the branches, since the generator does not branch. The
conformance suites cover both from the other direction — a fixed program with a
known answer.

[`docs/differential.md`](docs/differential.md) has the details, including what
this found: a fused multiply-add that was not fused, single precision losing
its sticky bit, underflow judged on the wrong value, `DecodeImmShift` reading a
zero as no shift, `tst` not setting flags inside an IT block, a GDB stub that
corrupted every byte above 0x7F on its way in, a floating-point exception frame
laid out backwards, priority grouping that was stored and never used, and a
harness that could not see a wrong load address because it had zeroed the
memory it was loading from.

## Limits

- RV64, the vector extensions, supervisor and user modes beyond the CSR
  machinery, an MMU, and PMP enforcement are not implemented.
- The ARM core is a Cortex-M3 with the DSP extensions and an optional
  floating-point unit. `--cpu=cortex-m33` adds TrustZone, the ARMv8-M
  exception model, a PMSAv8 protection unit for each world, and a banked
  system control block. Exception entry stacks the floating-point frame
  eagerly -- only `VLSTM` takes the lazy path -- and the ARMv8.1-M
  instructions beyond `CLRM` are not implemented.
- Peripheral models are partial by intent: enough for a driver to make
  progress and be observed, not a datasheet.
- Time advances per simulated instruction, not from a modelled clock tree. The
  timing model is cycle-approximate and says so.
- The GDB target is a single-thread bare-metal process: no multiprocess,
  non-stop, reverse execution, or flash programming.
- The GDB and RTT servers bind to loopback and have no authentication.
  `monitor` commands reach the filesystem with the simulator's permissions.

## Performance

Measured with `embsim-bench`, running the same loop the Python original's
benchmark used so the numbers compare directly:

| | `mikrosim` (Python 3) | `embsim` (Rust) | |
| --- | ---: | ---: | ---: |
| instrumented | 58,000 instr/s | 15,000,000 instr/s | 259× |
| `--fast` | 69,000 instr/s | 17,900,000 instr/s | 260× |

One machine, and meant as a ratio. Reproduce with `make bench`.

## Library use

The front ends are thin. The simulator embeds directly:

```rust
use embsim_rv32::{Rv32Config, Rv32Sim};

let mut sim = Rv32Sim::new(Rv32Config::default());
sim.add_memory_region(0x8000_0000, 0x8002_0000, "ram")?;
sim.load_elf("firmware.elf")?;
sim.init_stack_pointer()?;

sim.run(1_000_000)?;
println!("halted: {:?}, code {:?}", sim.halt_reason, sim.exit_code);
```

## Development

```bash
make test          # the whole suite, including the conformance ELFs
make lint          # rustfmt and clippy, as CI runs them
make gdb-smoke     # drive the stub with a real gdb-multiarch
make difftest      # random sequences against a reference, or in smoke mode
make fuzz          # random programs and parser input
make bench         # throughput
make check-clean   # refuse to publish anything carrying a local path
```

## Documentation

- [Usage guide](docs/usage.md) — every option, with worked examples
- [ISA support and limits](docs/isa.md)
- [The ARM core](docs/arm.md)
- [Hardware stub format](docs/hw-stubs.md)
- [The optimisation pipeline](docs/optimisation.md)
- [Differential testing](docs/differential.md)
- [Architecture](docs/architecture.md) — how the crates fit together, and why
- [Porting status](docs/porting-status.md) — what came across from the Python, what did not, and the bugs found on the way
- [Performance](docs/performance.md)
- [Integrating from another project](docs/integrating.md) — pinning a release, configuring the machine, and what the numbers mean
- [Bundled test binaries](docs/test-elfs.md)
- [Examples](examples/README.md) — including peripherals in another process, real RTL under cocotb, and interrupt routing

## Contributing

Issues and pull requests are welcome. Keep behaviour changes covered by tests
and run `make lint test` first; `CONTRIBUTING.md` has the rest.

## License

[BSD 3-Clause](LICENSE). The bundled conformance binaries come from upstream
RISC-V suites under their own licences — see
[docs/test-elfs.md](docs/test-elfs.md) and `third_party/`.
