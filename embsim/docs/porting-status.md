# Porting status

`embsim` is a port of the Python `mikrosim`. This page records what was carried
over, what was deliberately left behind, and what the port fixed on the way, so
the gap is visible rather than discovered.

Every subsystem of the original has an equivalent here, and the parts that are
equivalents by intent rather than by construction are listed under
[Deliberate departures](#deliberate-departures). What still has no equivalent
is listed under [Known gaps](#known-gaps) rather than left to be discovered.

## Ported and verified

| Area | Status |
| --- | --- |
| RV32I, M, A, C | Complete. All 67 bundled riscv-tests, 91 riscv-arch-test binaries, and the riscv-torture binary pass. |
| Zba, Zbb, Zbs, Zcb | Complete. |
| RV32F and RV32D | Complete, with a hand-written soft-float backend and the five IEEE 754 rounding modes. |
| Machine mode, CSRs, WARL | Complete, including the `rv32mi-p-csr` and `rv32mi-p-mcsr` behaviour. |
| Traps and interrupts | Complete. CLINT and a simplified PLIC. |
| ARMv7-M front end | Complete: Cortex-M3, Thumb-16 and Thumb-2, IT blocks, the exception model with banked stacks and `EXC_RETURN`, NVIC, SysTick, SCB, the exclusive monitor, and single-precision VFP. |
| Semihosting | Complete for both cores: the libgloss syscall set on RV32, the `bkpt 0xAB` operations on ARM. |
| Memory map and ELF loading | Complete, including RISC-V build attributes, symbols, and physical-address placement. |
| MMIO bus, stubs, function stubs | Complete. |
| MMIO capture and replay | Complete, and stricter: a replay that ends with accesses outstanding now fails. |
| MMIO assertions | Complete, with masked validation and `--assert-learn`. |
| CMSIS-SVD register naming | Complete. |
| MMIO reports | Complete: JSON, HTML, Markdown, CSV, with access-pattern detection, a heatmap, and a filterable timeline. |
| Runtime coverage | Complete, including snapshots and diffs. |
| Execution tracing | Complete: Spike-format, detailed, JSON, and a trace-event format Perfetto reads, with privilege, trap-return, RTT and assertion tracks and capped counter tracks. |
| Snapshots | Complete for both cores, storing memory as non-zero extents. |
| Target profiles | Complete: nRF52, STM32F1, STM32F4, and a generic profile. |
| Device models | Complete, including the NS16550A UART. |
| GDB remote stub | Complete for both cores, and tested against a real `gdb-multiarch`. |
| RTT | Complete: control-block discovery, both ring buffers, the data channel, and an OpenOCD-compatible command channel. |
| Interactive debugger | Complete, driving the same `DebugTarget` as the GDB stub. |
| Optimisation pipeline | Complete apart from the network client: hotspots, features, classification, the rule-based diagnosis and transform, cases, the knowledge store, validation, and the experiment loop. |
| Differential harnesses | Spike for RV32 and Unicorn for Cortex-M, run against both: 30,000 sequences matched. |
| Fuzzing | Random programs on both cores and random input to the ELF, JSON, and XML readers. |
| Performance model | Complete: timing, branch target buffer, and memory-interface models. |
| Disassembler | Complete for both cores, and wider than the original's. |
| Coverage gate | Complete, as `embsim-covgate`. |
| Command-line front ends | Complete: `embsim` (both cores, and `embsim profile`), plus the development tools `embsim-bench`, `embsim-difftest` and `embsim-covgate`. |

## Known gaps

What is left is three options, and each of them describes something this port
does not have rather than something it has not done.

- **`--assert-asm` and `--assert-verbose`** control how the interactive
  assertion assistant displays a prompt, and follow it into
  [not being ported](#deliberate-departures).
- **`--require-softfloat`** asks the original to fail rather than fall back
  from its optional MPFR-backed C library to its pure-Python float code. This
  port has one soft-float implementation and always uses it, so there is
  nothing to require.
- **`--benchmark-args`** passes arguments to the simulated program. It is
  accepted by the original, threaded through two call layers, and then never
  used -- the parameter appears only in a signature. Nothing was lost by not
  porting it.

Everything else the original does has an equivalent here. Where this port went
further than the original, it says so:

- The multiply-accumulate shape is recognised from two loads and a multiply,
  which is what a dot product is. The original required three loads, so the
  textbook `a[i] * b[i]` never matched it.
- A tight loop is recognised by the share of the hotspot it accounts for as
  well as by an absolute iteration count. The original tested only the count,
  so the shape never fired on a run shorter than ten thousand iterations --
  which is exactly the length of run someone profiles first.
- Polling is recognised as the same instruction reading the same address twice
  running, rather than any two consecutive reads of an address.

## Deliberate departures

Places where the port does not match the original, on purpose.

### Structural

- **Traps and halts are one `Result` error type.** They unwind through the same
  call chain and only the top of the run loop can tell them apart.
- **The CPU is not a separate object.** The original proxied every register and
  CSR access from a `CPUCore` back to the simulator through `__getattr__`, then
  added per-field forwarders to recover the cost. Here the state has one owner.
- **Peripherals get a narrow context**, not a reference to the whole simulator,
  so a device cannot re-enter the bus.
- **Read and write handlers are one device table**, not two keyed by address.
- **The CLINT lives in the simulator**, not behind the bus, because the CPU
  reads `mtime` directly when deciding how long a `wfi` may sleep.
- **Memory-interface models are selected by name**, not by importing a module
  path, so there is no allowlist to keep in step.
- **XML entity declarations are refused outright** rather than conditionally.
- **A verification failure exits 1**, not 4: a diverged replay is a statement
  about the firmware, not a configuration error.

### Formats and interfaces

- **Perfetto output is the Chrome trace-event JSON format**, not the binary
  protobuf the original hand-encoded in 914 lines. Perfetto's UI reads both;
  one of them can be read in a text editor when a trace looks wrong.
- **The assertion assistant is `--assert-learn`**, which records what an
  assertion file does not cover and writes the additions, rather than prompting
  between instructions. A prompt in the middle of a run is a poor fit for the
  place these are used, which is CI.
- **The knowledge store is a JSON document**, not SQLite. Nothing in the
  pipeline queries across records -- everything is looked up by run or by
  hotspot -- so a file any tool can read beats a dependency.
- **The RTT server is polled from the run loop**, not run in a thread. A thread
  would need a lock around the memory map that every instruction writes.
- **Experiments name their build command.** The original drove one particular
  Makefile layout (`config-<name>.mk`, `CONFIG=`, `TOOLCHAIN=`); here the
  operator supplies a command with `{flags}` and `{out}` substituted, which
  works against a Makefile, a script, or a compiler invoked directly.

### Not carried over

- **The LLM client itself.** The original could send a case to Anthropic,
  OpenAI, or a local Ollama server. That needs an HTTPS stack, and this
  workspace has no dependencies. What it would have sent -- the case document,
  with the instruction mix, the disassembly, the classification, and the
  constraints -- is written to a file by `embsim profile`, so the step is a
  `curl` or a paste away rather than absent. The *offline* half of that file is
  a gap rather than a departure, and is listed as one above.
- **The Python source-coverage gate.** `check_coverage_gate.py` thresholds a
  `coverage.py` report of the simulator's own source. That is a property of the
  language's tooling rather than of the simulator; the equivalent here is
  `cargo llvm-cov` in CI. The *runtime* coverage gate, which is about the
  firmware under test, is ported as `embsim-covgate`.
- **The source-rewriting experiments.** The original generated patch
  experiments but declined to run them ("only validated flag variants are
  executable"), so the port generates the flag variants it can actually
  measure.

## Bugs found while porting

Behaviour the port had to get right that the original got wrong.

- **`BL` with an all-ones offset field was decoded as a barrier.** The original
  tested the `op` field before bit 12, so `0xF7FFFFBC` -- `bl -136`, an
  ordinary backward call -- matched the hints-and-barriers branch and the call
  was silently skipped. Fixed in the decoder, the branch classifier, and the
  disassembler, with a regression test.
- **ELF segments were loaded at their virtual address.** A Cortex-M `.data`
  section is linked to run from RAM and stored in flash; loading it at the
  virtual address as well let the startup code's copy overwrite it with
  unwritten flash, so every initialised variable read as zero. Both front ends
  now place a segment at its physical address.
- **The instruction-mix fallback was dead code.** `feature_extractor` read
  per-class counters (`alu_count`, `mul_count`, ...) that nothing in the
  simulator ever set, so any hotspot without a static analysis reported an
  empty mix. The port measures the mix by decoding the hot blocks, which is the
  path that worked.
- **Continue did not step off a breakpoint.** The Python checked a skip flag
  before reporting a stop; an early draft of the port set the flag and never
  read it, so a second `continue` reported the same breakpoint forever. Now
  covered by a test and confirmed against a real `gdb-multiarch`.
- **An oversized `qXfer` window failed the transfer.** The original refused a
  window larger than the packet size; `embsim` clamps it, so a debugger that
  asks for one byte too many gets a valid partial answer rather than losing the
  target description.
- **`--assert` without `--assert-writes` was unusable.** Writes fell through to
  a strict-mode access fault, so an assertion file could only be used against
  firmware that never wrote to the addresses it asserted on. Writes are now
  absorbed into a shadow register file, which also lets a driver read back what
  it wrote.
