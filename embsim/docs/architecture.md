# Architecture

## Crates

```
embsim-core   errors, constants, memory map, ELF, memif models, JSON, XML, logging,
              soft float, gzip, base64, tracing, snapshots, coverage, RTT
embsim-mmio   the bus, peripheral handlers, stubs, observers, capture/replay, SVD,
              reports, assertions, device models
embsim-rv32   CSRs, compressed expansion, execute, floating point, the simulator,
              the disassembler, the debug target
embsim-arm    Thumb-16 and Thumb-2, the exception model, the NVIC, VFP, chip
              profiles, the disassembler, the debug target
embsim-gdb    the remote serial protocol stub and the terminal debugger
embsim-opt    hotspots, features, classification, cases, the knowledge store,
              validation, experiments
embsim-diff   random sequence generation and the reference bridges
embsim-cli    argument parsing, session setup, and `embsim` and the development tools
```

The dependency graph is acyclic and shallow:

```
core ← mmio ← rv32 ─┬→ gdb → core
              arm ──┘   ↓
                ↓      cli
          opt, diff ────┘
```

`embsim-gdb` depends only on `embsim-core`. It talks to a `DebugTarget` trait
rather than to a simulator, which is what lets one stub and one terminal
debugger serve both cores: the two architectures differ in their register file
and architecture name and in nothing else either of them cares about.

## No external dependencies

The workspace builds with `cargo build` and nothing else. The Python original
declared no dependencies either, and a verification simulator that has to build
reproducibly inside a firmware CI job is worth more than the generality a
serialization or logging framework would add. So JSON, XML, argument parsing,
the ELF reader, the logger, and the GDB stub are all hand-rolled, each to the
width the project actually needs.

The two places this is a security property rather than a convenience:

- The XML reader refuses `DOCTYPE` and `ENTITY` declarations outright. An
  entity is the only construct in XML that can make a reader expand something
  it was not given, and SVD has no use for one.
- Memory-interface models are selected by name from a fixed match. The original
  imported a module path from the command line and needed an allowlist to stop
  that being arbitrary code execution.

## One owner for the state

The Python original had a `CPUCore` object that proxied every register, CSR, and
memory access back to the `RV32Sim` through `__getattr__`. The indirection cost
measurably on the hot path and was eventually papered over with an explicit
property forwarder per field.

Here the architectural state lives in one `Rv32Sim` struct, and the core is
`impl` blocks over it split across modules by subject: `csr.rs`,
`compressed.rs`, `exec.rs`, `sim.rs`. The borrow checker makes the one-owner
arrangement the natural one, and the split is for readability rather than for
ownership.

## The bus boundary

A load or store resolves in order:

1. **The core-local interruptor**, if the address is in its window. The CLINT
   is core-local by definition — the CPU reads `mtime` and `mtimecmp` directly
   when deciding how long a `wfi` may sleep — so routing it through the bus
   would have meant shared ownership or a lock on the step path.
2. **A modelled peripheral**, from the device table.
3. **A configured stub**.
4. **Ordinary memory**.
5. **Nothing**, which faults, reads zero, or is recorded, depending on policy.

Peripherals receive a `DeviceCtx` — the clock, the PC, an interrupt line, and a
byte sink — rather than a reference to the simulator. Every device in the
original could re-enter the bus and in principle the CPU through its
back-reference; handing a device only what a device needs makes that
unrepresentable rather than merely discouraged.

Read and write handlers are one table of devices rather than two keyed by
address. A device with both had to register itself twice in the original and
keep two views of its own state in step.

## Traps and halts

Rust has no exceptions, so both are one `SimError`:

```rust
pub enum SimError {
    Trap(Trap),      // recoverable: the run loop enters mtvec and continues
    Halt(Halt),      // the simulation is over
    Config(String),
    OutOfRange { .. },
    Elf(String),
    Io(String),
}
```

They unwind through the same call chain — a trap raised inside a load handler
and a `tohost` write that ends the run — and only the top of the loop is in a
position to tell them apart. Making that explicit at every call site is the
honest encoding.

`step()` handles traps and returns `Err` only for a halt. `step_no_trap_handling()`
hands the trap to the caller, which is what a differential harness comparing
against a reference implementation needs.

## Coverage collection

The bus collects each instruction's MMIO transactions into a small per-instruction
buffer; the core folds them into the coverage model after the instruction
retires. The alternative — giving the bus a coverage sink — would have made
`embsim-mmio` depend on a model that belongs to the core.

## Testing

| Layer | Where |
| --- | --- |
| Unit | Alongside the code, in `#[cfg(test)] mod tests` |
| Conformance | `crates/embsim-rv32/tests/conformance.rs`, running the bundled riscv-tests |
| Whole stack | `crates/embsim-cli/tests/end_to_end.rs`, driving real firmware through the CLI path |
| Protocol | `crates/embsim-cli/tests/gdb_session.rs`, speaking RSP over a socket pair |
| Real debugger | `make gdb-smoke`, driving the stub with `gdb-multiarch` |

The RSP tests speak the protocol directly rather than through `gdb`, so the
wire behaviour is checked on every `cargo test` with no toolchain to install.
`make gdb-smoke` covers the other half: that a real debugger agrees.
