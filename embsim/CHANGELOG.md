# Changelog

All notable changes to this project are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[semantic versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.0] - 2026-12-21

### Changed

- One `embsim` command runs both RV32 and Cortex-M firmware, choosing the core
  from the ELF header (`--arch=rv32|arm` when there is no ELF to read, and
  `--cpu` or `--target` imply Arm). `embsim-arm` is gone.
- Profiling is `embsim profile`, replacing `embsim-optpipe`; it also reads the
  core from the ELF.
- Release archives contain only `embsim`. `embsim-difftest`, `embsim-covgate`
  and `embsim-bench` are development tools, built from source.
- Releases are downloaded from the public
  [release.kken.si](https://github.com/mikro-design/release.kken.si/releases)
  repository; `docs/integrating.md` no longer needs a token.

## [0.2.1] - 2026-12-19

### Added

- **A worked interrupt-routing example**, in `examples/interrupt-routing`: two
  peripherals both raising their own line 0, routed to two different
  interrupts, with real Cortex-M firmware that finds out which is which by
  being interrupted. The ELF is committed, so running it needs no toolchain.

  It is tested rather than described. One test starts both peripherals, loads
  that exact `stub.json` and that exact ELF into a real simulator, and checks
  the firmware exits zero. A second removes the router and asserts it exits
  100 — neither handler reached, because both line 0s became IRQ 0 — because
  without that the first test would pass whether or not routing did anything.

- **An interrupt router.** A peripheral numbers its own lines from zero and has
  no idea what the chip around it wired them to. `interrupt_router` in a stub
  file is that mapping, as configuration rather than code: `from`, `line`,
  `to`, and `enabled` for a line that exists but is not fitted. The first
  matching route wins; a disabled route matches and stops, because "not
  fitted" is a decision rather than an invitation to try the next rule. With
  nothing configured a line is delivered as its own number, which is what
  happened before, so adding a router cannot change an existing setup.

  The bus now records which peripheral raised an interrupt. Without that, two
  peripherals both calling something line 0 were the same interrupt and no
  routing could have separated them -- which is why this mattered little while
  every peripheral was written here and could be told the right number, and
  matters now that one can be a process someone else wrote.

  `default: "drop"` refuses anything unrouted and counts it, so a line that
  never arrives can be told from a line that never fired.

- **APB and AHB-Lite wrappers** in the cocotb example, because real RTL sits on
  a real bus and the made-up one it started with taught nobody anything. All
  three wrap the same register core: an APB slave and an AHB slave differ in
  how a transfer is *signalled*, not in what the registers do, and keeping the
  registers in one place stops the three drifting into three subtly different
  peripherals.

  Each has its own Verilator testbench, run from `cargo test`. APB inserts a
  wait state by default, so a driver that samples `PRDATA` without waiting for
  `PREADY` fails here rather than on a board, and the core sees one cycle per
  transfer so a stalled read does not increment twice. AHB puts the address and
  the data in different cycles, so the testbench does two writes back to back
  — the only way an address/data confusion shows up, and it writes the previous
  value to the current address when it is wrong.

  Five injected protocol faults, each confirmed to fail a testbench. Writing
  the AHB driver reproduced the mistake the simple wrapper had made earlier,
  sampling the read data a cycle before the transfer completed.

- **A worked cocotb example**, in `examples/cocotb-peripheral`: firmware in
  embsim, the peripheral it touches real Verilog under a simulator, every load
  and store crossing a socket to become a bus cycle.

  It is split so that the part which needs a simulator is the part with least
  in it. `bridge.py` — the socket, the framing, the protocol, the queue between
  the socket thread and the clock-edge loop — does not import cocotb and is
  tested by `cargo test` against the real simulator over a real socket. What is
  left in the testbench is turning a request into a bus cycle. The RTL has its
  own Verilator testbench needing no cocotb, and the three models of the
  peripheral — the Verilog, the fake used for testing, and the standalone
  Python example — implement the same thing so firmware cannot tell which it
  is talking to.

  Writing the Verilator testbench found three bugs that the cocotb file alone
  would have hidden: `rdata` was cleared the cycle after a read so every read
  returned zero; the interrupt re-fired the instant software cleared it, which
  made `STATUS` impossible to clear; and the fake read its base address once
  per loop rather than once per request, so the first access after the
  handshake used the pre-handshake value — a wrong offset exactly once, on the
  access hardest to explain.

- **A peripheral can live in another process.** `remote` in a stub file points
  a span of the address map at a socket, and what is on the other end is not
  this simulator's business: a Python model of a part nobody has written a
  driver for, a cocotb testbench driving real RTL, a script replaying a bench
  capture, a bridge to a board. Modelling a peripheral stops requiring a patch
  to this repository.

  The wire format is newline-delimited JSON, for the reason Surfer's WCP chose
  JSON: anything can speak it, in any language, over any transport. What is
  *not* borrowed is the assumption that every message deserves a reply. A
  waveform viewer's control protocol runs at human timescales; memory-mapped
  access is on the hot path, and this simulator retires around ten million
  instructions a second against a JSON round trip's fifty thousand. So reads
  block because the core cannot proceed without the value; writes are posted,
  which is where the round trips would have gone; interrupts arrive unprompted
  so a peripheral is never polled to find out it wants attention; and the poll
  for those runs about every thousand cycles rather than every cycle, because
  a system call per cycle costs more than the peripheral does.

  A dead peripheral is reported rather than read as zero, and one that stops
  answering fails after a timeout rather than hanging the simulator. Both of
  those are the difference between a run that fails and a run that quietly
  measures nothing.

  Peripherals pool two ways. Several processes, each its own connection and
  its own failure, by listing them. Or several spans of the address map over
  *one* connection with `regions`, which is what a process modelling a whole
  chip needs: those are register blocks of one peripheral rather than separate
  peripherals, and they share its state, its counters and its socket. Spans on
  one connection may not overlap, since which answered would otherwise be an
  accident of registration order.

  Tested against the reference peripheral in `examples/remote-peripheral` --
  ordinary Python that knows nothing about embsim beyond the protocol -- and
  against peers written to break one rule each, since something on the other
  end of a socket is not under this program's control and "it would not do
  that" is not a property. Ten injected faults, each confirmed to fail a test.

- **The lazy path for `VLSTM`.** With `FPCCR.LSPEN` set the store is promised
  rather than made: the space is reserved, `FPCAR` records where, and the
  registers keep their values until something uses the unit. Most Non-secure
  callees never touch floating point, and for those the whole transfer --
  thirty-four words out and thirty-four back -- never happens at all, because
  `VLLDM` cancels it by clearing one bit.

  It is safe for a reason worth stating: the values only have to be gone
  before another context can read them, and using the unit is the only way to
  read them, so that is where the deferred store is made -- ahead of the
  instruction that triggered it. `FPCCR.S` records which world promised the
  save, so it is written through that world's view of memory and not through
  the world that happened to reach for the unit.

  Eight injected faults, each put back and confirmed to fail a test.

### Fixed

- **RV32 compressed instructions respect the selected ISA.** With
  `--isa=rv32imc`, the simulator traps on Zcb instructions. Add `_zcb`
  to enable them. The default machine still supports Zcb.
- **Compressed hints retire normally.** Valid `c.slli` and `c.lui` encodings
  targeting `x0` advance the PC without changing registers. A zero immediate
  for `c.lui` remains reserved.
- **Windows release checksums use the same portable format as the other
  platforms.** The workflow had redirected `certutil`'s three-line report into
  the `.sha256` asset, so `sha256sum -c` could not consume it. Release sidecars
  are now written as `<digest>  <filename>` and verified before upload.

## [0.2.0] - 2026-09-03

The ARMv8-M profile, and a cache model that had been wrong since it was
written. Everything below was in Unreleased.


### Changed

- **One cache model, described by its policies.** `cache` and `wp-icache` are
  now presets -- a set of parameters under a short name -- over a single
  implementation whose lookup, replacement, fill choice and SRAM word width
  are each a parameter. Both presets behave exactly as before; every existing
  test passes unchanged, which is what says so.

  The reason is the drift. When they were separate implementations one counted
  every line an access touched and the other charged only for the line the
  first byte was in, so an unaligned load was free in one model and not the
  other -- a difference nobody chose and nothing caught. One implementation
  with switches cannot diverge like that.

  It also means nothing here is named after a particular part's behaviour. A
  user with a cache nobody has modelled writes
  `cache:lookup=predicted,replace=lru,word=8,...` and gets it, rather than
  waiting for a preset. The default remains no cache at all.

### Fixed

- **The cache statistics were printed in a shape nothing could parse.** They
  are read by tools that rank two builds, by name, so the format is an
  interface: `Code memory <counter>: <value>` and `Data memory <counter>:
  <value>`, one per line. It had been changed to something else, which does
  not fail loudly -- a regex that no longer matches reports zero rather than an
  error, so a downstream reader silently scored every run as having no cache
  events at all. A test now pins the exact strings.

- **The model did not represent the width of the SRAM array.** It is read a
  word at a time, so a four-byte instruction two bytes into a word spans the
  pair. Both words are usually in the same cache line and the tag lookup is
  the same, so nothing at line granularity could see it -- but it is a second
  read of the array, and a build that moves hot code across a word boundary
  pays for it. `word_fetches` and `split_word_fetches` now count it.
  `split_word_cycles` charges for it and defaults to zero, because what it
  costs is not known: the counters say how often it happens, which is the
  number a compiler can act on and the number a measurement calibrates.

- **Which empty way a fill takes was decided by accident.** With more than one
  way empty the implementation took the lowest-numbered, which is an
  assumption and was not written down or tested. The two candidates are
  indistinguishable on a warm cache and differ only while it fills, but they
  leave the predictor pointing at different ways and so diverge on the next
  access to a different set. It is now `fill_policy`, both settings are
  tested, and the documentation says it is a knob awaiting a measurement.

- **The generic cache ignored the size of an access.** It charged for the line
  containing the first byte and no other, so a load crossing a line boundary
  was counted once and paid once -- free at exactly the addresses where
  hardware charges most. It now touches every line the access covers, as the
  way-predicting model already did.

- **The way-predicting cache kept its prediction per set.** It is one piece of
  state for the whole cache: the next fetch probes the same physical way the
  last one used, even when it indexes a different set. That is the point of way
  prediction -- the saving comes from not powering the other ways, and the
  choice is made once per access rather than once per set.

  Getting it wrong flattered the cache. A per-set predictor remembers a way for
  each set independently and so predicts correctly far more often than any real
  one does, which moved the hit count, both miss counts, and *which way a
  full-set fill replaces* -- so it changed the contents of the cache from then
  on, not just the tally.

  None of the tests could tell the two models apart, which is why it survived;
  putting the old behaviour back now fails a test that walks two sets and
  catches the prediction carrying between them.

- **`reset_counter` left the memory interfaces counting.** A timed window
  opened with it reported a warm cache's cycles against a cold cache's miss
  count, so start-up traffic was attributed to whatever was being measured.
  The interfaces now have a `reset_stats` that zeroes counters and
  deliberately keeps the cache contents: the firmware's own start-up is what
  warmed them, and discarding that would make the window measure a machine
  that never runs.

- **`show_stats` reported nothing a cache saw.** It now prints hits, soft and
  hard misses, fills into empty ways as distinct from replacements of live
  ones, and hard misses split by whether they followed the previous line --
  which is the difference between wanting a prefetcher and wanting a bigger
  cache. `track_sets=true` adds a per-set hard-miss count for hunting a
  conflict. A flat interface prints nothing, having nothing to explain.

- **The performance documentation overstated what the model is.** The cycle
  costs are placeholders -- `hard_cycles=10` is a round number, not a
  measurement -- and nothing here has been calibrated against hardware. The
  model ranks two builds and explains the ranking in its own terms; a
  percentage it produces is a percentage of itself. Turning one into a
  hardware result needs the exact flashed binaries and the board, which is a
  separate exercise from anything in this repository.

### Added

- **The banked system control block.** Two worlds now means two of everything
  the exception model reads: the handler priorities, `SHCSR`, the fault status
  registers, `CCR`, `SCR`, `AIRCR.PRIGROUP`, and a SysTick each -- both of
  which run, because a timer whose period depended on how long the other world
  happened to execute would be the coupling banking exists to remove.

  Arbitration is the part that cannot be done by swapping. An exception
  pending in the world that is not running is still pending, so the priority
  comparison sees both worlds at once, clears the pending bit in the world it
  chose, and entry follows that choice rather than deciding again from state
  that has since moved on. `AIRCR.PRIS` maps every Non-secure priority into
  the bottom half of the range, so a Secure exception of any configurable
  priority preempts a Non-secure one; it is Secure-only to write, and does not
  exist without the extension.

  What is deliberately not banked is checked too: one interrupt controller,
  aimed a line at a time, whose enables, pending bits and priorities read as
  zero and are ignored for a Non-secure access to a line it does not own --
  the shared registers would otherwise say which interrupts the Secure world
  has armed, and let it disable them. And one BusFault with one `BFAR`,
  because there is one bus.

  Twelve injected faults, each put back and confirmed to fail a test. Two did
  not, first time: both tests were reaching into the state directly instead of
  going through the register interface, so a bank that existed but never moved
  would have passed them. Five more injections through the conformance
  program, which drives it as firmware does.

- **PMSAv8, banked, one protection unit per world.** A region is a base and a
  limit rather than a power-of-two span, so it can be any multiple of
  thirty-two bytes and needs no alignment beyond that; the subregions are gone
  with the size field that made them necessary; the permission field is two
  bits; and the memory type moves out into an index into `MPU_MAIR0` and
  `MPU_MAIR1`. Overlapping regions become an error the architecture leaves
  unpredictable, and the reading taken here is the one that refuses. Which
  form the unit has follows the profile: the registers are at the same
  addresses in both and several of their fields overlap by coincidence, so a
  table read with the wrong rules covers the wrong addresses rather than
  failing obviously, and nothing guesses.

  Checked against the architecture's rules written out again -- and written
  differently on purpose, the permission field as a four-row table rather than
  as bit tests -- over randomised region tables, more than a hundred thousand
  accesses, with a third of the cases drawing their bases from a narrow window
  so the regions overlap. Thirteen injected faults each put back and confirmed
  to fail a test, and five more through the conformance program, which drives
  the unit the way a driver does on a binary built for a real Cortex-M33.

  Writing that program found a real bug in the *existing* v7-M unit: the
  private peripheral bus was exempt from the protection unit for only the four
  kilobytes of system registers at `0xE000E000` rather than for the whole
  megabyte the architecture exempts. On an ARMv8-M core that fault the very
  stores that set the other world up, because the Non-secure alias of the
  register block is at the far end of the same region.

  And a disassembler bug the trace turned up on the way: `0b1111` in the
  first-operand field of a modified-immediate data operation means there is no
  first operand, so `MOV.W r3, #0xE000E000` was being rendered as an `ORR.W`
  through the program counter. The compare and test forms, which encode the
  same way with the destination discarded, were named after the operation
  underneath them rather than after themselves.

- **The ARMv8-M exception model.** Every exception now has a world it is
  delivered to: SecureFault is always Secure, `AIRCR.BFHFNMINS` hands BusFault,
  HardFault and NMI over, `NVIC_ITNS` aims each external interrupt one at a
  time, and the banked exceptions belong to whichever world raised them. The
  frame goes on the stack of the world that was interrupted; the handler runs
  on the target world's stack, from the target world's vector table.

  Crossing out of the Secure world into a handler that is not entitled to see
  it stacks the callee-saved registers and their integrity signature as well,
  and then empties the register file -- the general registers, the condition
  flags, and the whole floating-point unit. `EXC_RETURN` carries S, ES, DCRS
  and FType, and the return checks that the handler is in the world it claims,
  that a frame carrying the additional context is on the Secure stack, and
  that the signature is the one entry wrote. With `CLRM`, `VLSTM`, `VLLDM`,
  `NSACR`, and the Non-secure alias of the register block at `0xE002E000`
  that firmware uses to build the other world's vector table.

  There is no second implementation to compare any of this against -- Unicorn
  does not take M-profile exceptions, and on a Cortex-M33 cannot even be told
  which world one belongs to -- so the reference is the architecture's rules
  written out again as a state transformer, checked over 600 randomised
  entries and 600 entry-and-return round trips. The check is that every word
  the model says is written holds what it should *and that no other word of
  memory changed at all*, so a frame written at the wrong offset cannot pass.
  Eighteen injected faults were each put back and confirmed to fail a test;
  three of them did not, first time round, and those tests are sharper now.

  The conformance program does the same from firmware's side: it builds the
  Non-secure vector table, points the other world's VTOR at it through the
  alias, aims an interrupt with ITNS, and holds eight registers across it.

- **ARMv8-M TrustZone, as a selectable profile.** `embsim-arm --cpu=cortex-m33`
  builds the core with the security extension; without it the core is a
  Cortex-M3 and behaves exactly as before. The eight-region SAU with a
  configurable fixed unit alongside it, combined so the more secure answer
  wins; MSP, PSP, MSPLIM, PSPLIM, CONTROL, PRIMASK, BASEPRI, FAULTMASK and
  VTOR banked and swapped as a set, with the `_NS` register aliases; `SG`,
  `BXNS`, `BLXNS` and the function-return token with its integrity signature;
  `TT`, `TTT`, `TTA` and `TTAT`; SecureFault with `SFSR` and `SFAR`; and the
  stack limit registers. The v8-M exception model is not there yet — entry and
  return still use the ARMv7-M frame — and `docs/arm.md` says exactly what
  that leaves out.

  Unicorn's Cortex-M33 executes the four transition instructions and `TT`, so
  the differential harness compares them against it with `--cpu=cortex-m33`.
  It does not map the private peripheral bus, so its attribution unit can
  never be programmed and its core never changes security state; that half is
  checked against the architecture over randomised region tables, and by a
  conformance program built for a real Cortex-M33.

  Writing the attribution model out a second time found a real bug in the
  first: an absent fixed unit was reporting Secure everywhere, which combined
  with the SAU's answer would have made the SAU unable to expose anything at
  all. A core with no such unit reports Non-secure, leaving the SAU to decide.
- **The ARMv7E-M DSP extensions**: the saturating additions and their doubling
  forms, the parallel byte and halfword arithmetic in all six flavours, the
  halfword and dual multiplies with their accumulating and long forms, the
  most-significant-word multiplies, packing, selection, the sum of absolute
  differences, and the halfword saturations — with `APSR.Q` sticky and
  `APSR.GE` carrying one bit per lane. The disassembler renders all of them,
  and the differential harness generates them, so they are compared
  instruction for instruction against Unicorn.
- **Double-precision floating point on the ARM core**: sixteen registers
  aliasing the single-precision ones, the arithmetic and the four accumulate
  forms, comparisons, the conversions between the two precisions and to and
  from integers, `VLDR`/`VSTR`/`VLDM`/`VSTM`/`VPUSH`/`VPOP`, `VMOV` between
  core registers and either one double or two singles, and the `MVFR0` and
  `MVFR1` feature registers so a driver can ask rather than assume.
- **The ARMv7-M memory protection unit**: eight regions with their sizes,
  access permissions, execute-never bit and subregion masks, the register
  aliases that let a region table be written in one stream of stores, the rule
  that the highest-numbered region wins where two overlap, `PRIVDEFENA` and
  `HFNMIENA`, and the MemManage faults a violation raises -- `DACCVIOL` with
  the address in `MMFAR`, `IACCVIOL` for an instruction fetch, and `MSTKERR`
  and `MUNSTKERR` when it is the exception stacking that is refused. Its state
  travels in snapshots.
- **An ARMv7-M conformance suite**: eight self-checking programs covering
  exception entry and the stack frame, the faults and their escalation, the
  interrupt controller's priority and preemption rules, the banked stacks and
  the alignment entry performs, IT blocks, the branch forms, and the exclusive
  monitor. Two of the eight fail on purpose, and the runner asserts they are
  reported: a suite that cannot fail is not evidence of anything. The sources
  are in `tests/arm-conformance` and the binaries are committed, so nothing
  needs a toolchain to run them.

- Initial Rust port of the Python `mikrosim` simulator, as `embsim`.
- **RV32 core**: RV32I with the M, A, and integer C extensions, and the Zba,
  Zbb, Zbs, and Zcb bit-manipulation subsets. Machine mode with the WARL
  behaviour the privileged conformance tests check. All 67 bundled riscv-tests
  and the riscv-torture binary pass.
- **MMIO bus** with peripheral models, hardware stubs with scripted read
  sequences, function stubs, and detection mode.
- **MMIO capture and replay**, CMSIS-SVD register naming, and access reports in
  JSON, HTML, Markdown, and CSV.
- **Runtime coverage**: basic blocks, edges, branch outcomes, MMIO registers,
  and exception causes, with snapshots and diffs.
- **GDB remote stub**, tested against a real `gdb-multiarch`: target-description
  and memory-map XML, register and memory transfers, breakpoints, watchpoints,
  stepping, continue, Ctrl-C, no-ack mode, and `monitor` commands.
- **Performance model**: configurable instruction timing, a branch target
  buffer, and flat or cache memory-interface models.
- **RV32F and RV32D** on a hand-written soft-float backend, with all five IEEE
  754 rounding modes and the exception flags.
- **ARMv7-M front end**: a Cortex-M3 with Thumb-16 and Thumb-2 decode, IT
  blocks, the exception model with banked stacks and `EXC_RETURN`, the NVIC,
  SysTick, the SCB, the exclusive monitor, single-precision VFP, semihosting,
  and chip profiles for the nRF52, STM32F1, and STM32F4.
- **MMIO assertions** with masked validation, and `--assert-learn` to record
  what an assertion file does not yet cover.
- **Execution tracing**: Spike format, a detailed text form, JSON, and a
  trace-event format Perfetto reads, with optional gzip.
- **Snapshots** of complete simulator state for both cores, storing memory as
  its non-zero extents.
- **Segger RTT**: control-block discovery by signature scan, both ring buffers,
  a telnet data channel, and an OpenOCD-compatible command channel.
- **A terminal debugger** (`--debug`) driving the same target as the GDB stub:
  stepping, breakpoints, run-until conditions, registers, memory, MMIO history,
  and in-memory snapshots with diffs.
- **The optimisation pipeline** (`embsim-optpipe`): hotspot ranking, static
  instruction-mix analysis, threshold and self-organising-map classification,
  case documents, a knowledge store, validation, and a build-and-measure
  experiment loop.
- **Differential harnesses** (`embsim-difftest`) against Spike for RV32 and
  Unicorn for Cortex-M, with a reference-free smoke mode. 500,000 RV32
  sequences and 200,000 Cortex-M sequences have been compared against the real
  tools, covering the integer ISA, the M, A and bit-manipulation extensions,
  CSR access, both floating-point precisions, all forty-four compressed
  encodings, Thumb-2, IT blocks, and VFP.
- **An exact floating-point reference**: every soft-float operation checked
  against an arbitrary-precision rational computed with no host floating point
  at all, in all five rounding modes, on every `cargo test`.
- **Property tests** for the GDB stub and the MMIO bus: randomised sessions and
  access streams checked against the machine and against an independent model
  of the dispatch rules, rather than against a recorded answer.
- **`embsim` command-line front end** and `embsim-bench` throughput benchmark.

### Changed from `mikrosim`

- Traps and halts are one `Result` error type rather than two exception classes.
- Peripherals receive a narrow device context rather than a reference to the
  whole simulator, so a device cannot re-enter the bus.
- Read and write handlers are one device table rather than two keyed by address.
- Memory-interface models are selected by name rather than by importing a
  module path, removing the need for an import allowlist.
- XML entity and DOCTYPE declarations are refused outright rather than
  conditionally on a third-party parser being installed.
- A verification failure exits 1 rather than 4: a diverged MMIO replay is a
  statement about the firmware, not a configuration error.
- MMIO replay fails when the capture still expects accesses that never arrived,
  so a replay that stops early cannot pass.
- The disassembler renders SYSTEM, FENCE, the bit-manipulation instructions,
  and compressed instructions, which the original left as raw hex words.
- An oversized `qXfer` window is clamped rather than refused, so a debugger
  that asks for one byte too many gets a partial answer instead of losing the
  target description.
- Perfetto output is the Chrome trace-event JSON format rather than the binary
  protobuf the original hand-encoded, which Perfetto's UI reads just as well
  and a person can read too.
- The assertion assistant is `--assert-learn`, which records what a file does
  not cover and writes the additions, rather than prompting mid-run.
- The optimisation pipeline's knowledge store is a JSON document rather than
  SQLite; nothing queries across records, and the workspace has no
  dependencies.
- Experiments name their build command with `{flags}` and `{out}` substituted,
  rather than driving the one Makefile layout the original assumed.

### Fixed

Found by widening the differential generators to the whole ISA, by the exact
floating-point reference, and by the new property tests.

**Floating point.** The soft-float now computes on integers rather than on the
host's own floating point, which fixes a class of bugs at the root: the host
rounds to nearest whatever the guest selected, and its gradual underflow
destroys the low bits that decide a directed rounding and the inexact and
underflow flags.

- The fused multiply-adds rounded the product before adding it, which is a
  different instruction from the one either architecture specifies.
- Single-precision addition, division, and square root lost the sticky bit, so
  a huge value plus a tiny one looked exact and every directed rounding of it
  was wrong.
- Double-precision arithmetic reported overflow for `inf + 1`, and delivered an
  infinity under the rounding modes that call for the largest finite value.
- Underflow was judged on the delivered value rather than on the result rounded
  with an unbounded exponent, which misses a subnormal that rounds up to the
  smallest normal.
- Division did not normalise a subnormal dividend, so the quotient came out
  with too few significant bits.

**The ARM core.**

- `VNMLA` and `VNMLS` negated the wrong operand.
- NaN results were canonicalised, where ARM propagates the operand with its
  sign and payload.
- `DecodeImmShift` read a zero shift immediate as no shift in the Thumb-2
  shifted-register forms, where the architecture says 32 for LSR and ASR.
- `TST` inside an IT block did not write the flags. It has no encoding that
  leaves them alone, so unlike its neighbours it always does.
- A float-to-integer conversion of a NaN used the RISC-V rule and delivered the
  largest value; ARM delivers zero.
- Flush-to-zero and default-NaN mode were not implemented, so firmware that set
  either got the wrong answers silently.
- `VMSR` made FPSCR bits readable that this profile does not implement.

**The GDB stub.**

- A packet body was decoded as UTF-8, which replaced every byte above 0x7F with
  the replacement character. That corrupted the data and the length of every
  binary memory write, which is the packet GDB uses to load a program.

**`MRS APSR` answered zero for two of its fields.** The mask stopped at the
condition flags, so the sticky saturation bit and the greater-or-equal flags
— the two the DSP extension writes and `SEL` reads — could not be read back at
all. `MSR` to `APSR` also ignored its mask field, so a write naming one of the
two groups clobbered the other.

**The ARMv7-M instruction set and system behaviour.** Found by the new
conformance suite, which is this project's own because no redistributable one
exists for Cortex-M.

- `udf` in its 32-bit encoding was decoded as a hint and executed as a no-op.
  It is the encoding a compiler emits for a path that must not be reached, so
  the trap that would have caught such a path did nothing. The rest of that
  encoding space is undefined on this profile now too, rather than swallowed
  by a catch-all.
- Unprivileged thread mode could write `CONTROL`, `PRIMASK`, `BASEPRI`,
  `FAULTMASK`, and both stack pointers. On the part it cannot: those writes
  are ignored without privilege, which is what stops unprivileged code from
  granting itself privileges or unmasking interrupts. The masking registers
  also read as zero without privilege.

**The Cortex-M exception model.** Found by writing the ARMv7-M pseudocode out
again as a reference and comparing over randomised state, which is the only
way here: Unicorn does not take M-profile exceptions at all.

- The floating-point exception frame was laid out below the basic frame
  instead of above it. A fault handler reading the stacked program counter at
  its architectural offset from the frame pointer read `s6` instead, which is
  the standard way a HardFault handler reports where it faulted.
- `CONTROL.FPCA` was left set on exception entry, so a handler inherited a
  floating-point context that belonged to the code it interrupted.
- The IT state an exception return restored was then advanced by the branch
  that returned, so the interrupted instruction stream resumed one step into
  its own IT block.
- The stack-alignment flag was left in xPSR after the return that consumed it.
  It is a field of the stacked value, not of the register.
- Priority grouping was stored in `AIRCR.PRIGROUP` and never used: preemption
  compared raw priorities, so two interrupts whose priorities differed only in
  the subpriority field preempted each other, and `BASEPRI` masked on the raw
  value rather than on the group. Execution priority now follows the
  architecture's `ExecutionPriority`, taken over every active exception rather
  than the most recent one.

**The differential harness itself.**

- The data region was zeroed, so a load from the wrong address returned the
  same zero as a load from the right one. Every address calculation in every
  load was unchecked; a deliberately broken `c.lw` passed 1,500 sequences
  without a murmur. It is filled with random contents now, and the same bug is
  caught within a few dozen.
- The words read back after a run were found by decoding the sequence a second
  time, and the decoder only knew the integer stores -- so the floating-point
  stores and the atomics wrote to memory nothing ever compared. Each
  instruction declares its own now, and a test compares the whole data region
  against the probe set to catch a form that forgets.

**The RV32 core.**

- A store from the same hart broke an outstanding `lr` reservation, so an `sc`
  failed after any store the sequence had made itself. See
  [`docs/isa.md`](docs/isa.md).

### Fixed relative to `mikrosim`

- A `BL` whose offset field is all ones was decoded as a hint or barrier and
  the call was silently skipped.
- ELF segments were loaded at their virtual address, so a Cortex-M `.data`
  section was overwritten by the startup copy from unwritten flash and every
  initialised variable read as zero.
- The optimisation pipeline's instruction-mix fallback read counters nothing
  ever set, so a hotspot without a static analysis reported an empty mix.
- `--assert` without `--assert-writes` faulted on the first write, so an
  assertion file was unusable against firmware that wrote to the addresses it
  asserted on.

### Not carried over

The LLM client, which would need an HTTPS stack this dependency-free workspace
does not have. `embsim-optpipe` writes the case document that client would have
sent. See [`docs/porting-status.md`](docs/porting-status.md).
