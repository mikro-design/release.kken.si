# Bundled test binaries

This repository ships prebuilt ELF binaries so that `cargo test` verifies the
core against real conformance suites with nothing to install. They fall into
two groups, and the distinction matters for licensing: the conformance
binaries come from upstream projects, and the examples are this project's own.

## This project's conformance binaries

| Directory | Binaries | Source | Licence |
| --- | ---: | --- | --- |
| `tests/elfs/arm-conformance` | 13 | `tests/arm-conformance` | BSD 3-Clause, with the rest of this repository |

There is no upstream conformance suite for Cortex-M that can be redistributed,
so this one is written here. Each binary is a self-checking program: it
exercises one part of the architecture, compares what happened against what
the manual says must happen, and exits through semihosting with zero for
success or with the number of the first check that failed. The numbers are
unique across the suite, so a failure names the rule that was broken:

| Numbers | Program | What it checks |
| --- | --- | --- |
| 100-199 | `exceptions` | Exception entry, the stack frame's contents and layout, `EXC_RETURN`, the configurable faults, and escalation to HardFault |
| 200-299 | `nvic` | Enabling, pending, priority order, preemption, priority grouping, `PRIMASK`, `BASEPRI`, `FAULTMASK`, PendSV, and SysTick |
| 300-399 | `stacks` | The banked stacks, the alignment entry performs and the return undoes, and what unprivileged thread mode may not do |
| 400-499 | `itblocks` | IT block shapes, the rule that a flag-setting encoding inside a block does not write flags, and that a failed condition skips the memory access too |
| 500-599 | `branches` | `bl`, `blx`, `bx`, `cbz`, `cbnz`, `tbb`, `tbh`, the narrow and wide encodings, and PC-relative addressing |
| 600-699 | `exclusive` | `ldrex`/`strex` and everything that has to make a store-exclusive fail |
| 700-799 | `mpu` | The protection unit's registers, the region rules, subregions, the permission table, execute-never, `PRIVDEFENA`, and the faults a violation raises |
| 800-899 | `vfp64` | Double-precision arithmetic and the accumulate forms, the rounding modes, the NaN rules, flush-to-zero, overflow, comparisons, the conversions, the aliasing of the double registers onto the single ones, `VMOV` to and from core registers, and the loads and stores |
| 900-998 | any | An exception arrived that the program defined no handler for; the number is 900 plus the exception |
| 1000-1099 | `dsp` | The sticky saturation flag, the greater-or-equal flags and `SEL` reading them, the halfword saturations, and the one dual-multiply corner where the architecture and the reference disagree |
| 1200-1299 | `mpu_v8` | The ARMv8-M protection unit: the region registers and that they hold a limit rather than a size, a span of ninety-six bytes at no particular alignment, the boundary at both ends, the four permission encodings, a disabled region and the background map, the attribute registers, and the other world's separate table reached through the Non-secure alias. Built for a Cortex-M33 |
| 1100-1199 | `trustzone` | The attribution unit's registers and what `TT` reports before and after programming them, the Non-secure callable gateway, `BLXNS` out and the function-return token back, `SG` in and `BXNS` out, the `_NS` register aliases, the stack limit registers, and an interrupt aimed at the other world -- built through the Non-secure alias of the register block, held across eight registers, and checked from both sides. Built for a Cortex-M33 rather than the M4 the rest of the suite targets |

Two more programs fail on purpose. `selftest_fail` stops at a check that does
not hold, and `selftest_unexpected` takes an exception it defined no handler
for. The runner asserts both are reported, with the right numbers: a
conformance suite that cannot fail is not evidence of anything.

`trustzone` is linked into sections the attribution unit is then pointed at,
so the Non-secure world it enters is one the compiler and linker built rather
than one the test wrote by hand: the program has to get the region granularity
and the section alignment right for anything to work at all.

These cover what the differential harness cannot reach. Unicorn, which it
compares against, does not take M-profile exceptions at all -- an `svc` is
handed to an interrupt hook and execution continues at the next instruction --
so the exception model, the interrupt controller, the banked stacks and the
faults have no reference to compare against. The generator does not branch
either, so the branch forms have none.

Rebuilding needs `arm-none-eabi-gcc`; the committed binaries mean `cargo test`
does not:

```bash
make -C tests/arm-conformance
```

`-ffile-prefix-map` keeps the build directory out of the debug information,
because the result is published.

## Upstream conformance binaries

| Directory | Binaries | Upstream | Licence |
| --- | ---: | --- | --- |
| `tests/elfs/riscv-tests` | 67 | [riscv-software-src/riscv-tests](https://github.com/riscv-software-src/riscv-tests) | BSD 3-Clause — `third_party/riscv-tests.LICENSE` |
| `tests/elfs/riscv-arch-test` | 91 | [riscv-non-isa/riscv-arch-test](https://github.com/riscv-non-isa/riscv-arch-test) | Apache 2.0, with BSD and CC-BY texts — `third_party/riscv-arch-test.COPYING.*` |
| `tests/elfs/riscv-torture` | 1 | [ucb-bar/riscv-torture](https://github.com/ucb-bar/riscv-torture) | BSD 3-Clause — `third_party/riscv-torture.LICENSE` |

Only the compiled binaries are included; the upstream source trees are not part
of this repository, and the binaries are not modified. Each upstream licence
text is reproduced verbatim in `third_party/`. If you redistribute this
repository or the binaries, those terms travel with them.

The RISC-V suites run on every `cargo test` through
`crates/embsim-rv32/tests/conformance.rs`, and the ARM one through
`crates/embsim-arm/tests/conformance.rs`. The RISC-V runner reports the pass
count per suite:

```
riscv-tests:     67/67 passed
riscv-arch-test: 91/91 passed
riscv-torture:    1/1 passed
```

`rv32ui-p-ma_data` is run permissively. That test asks whether misaligned
accesses *complete*, which is a property of a hart that supports them; running
it strictly would ask the opposite of the question it poses. The Python
original made the same exception.

## Strict suites

Four integration suites check the other half of correctness: not that a right
program produces a right answer, but that a wrong one is refused, and that the
defined-but-surprising cases come out exactly as specified.

| Suite | Covers |
| --- | --- |
| `crates/embsim-rv32/tests/strict_isa.rs` | Reserved encodings, the exact cause and `mtval` of every trap, division by zero and signed overflow, `x0` staying zero, WARL masking, counter inhibit, and the store-conditional rules |
| `crates/embsim-arm/tests/strict_thumb.rs` | The exception stack frame's layout and alignment padding, returns to either stack, PRIMASK and BASEPRI, IT-block scope across an exception, and the Thumb-32 decode boundary |
| `crates/embsim-mmio/tests/strict_bus.rs` | Device window edges, sub-word lanes, access widths reaching the device, strict against permissive policy, detection recording, and dispatch order |
| `crates/embsim-cli/tests/strict_rsp.rs` | Checksum rejection and retry, unsupported against malformed packets, register indices past the end, unbounded reads, transfer windows past the end, and no-ack mode |

They exist because that is where a simulator diverges from silicon quietly.
Writing them found four places where the *test* was wrong about the
architecture and the simulator was right, which is the outcome to hope for.

## This project's examples

`examples/` holds small firmware images written for this simulator, with their
sources, linker scripts, and Makefiles. They are covered by this repository's
own [licence](../LICENSE).

| Image | Exercises |
| --- | --- |
| `uart_polling.elf` | A polled UART driver: MMIO reads and writes, stubs, capture and replay |
| `matrix_example.elf` | A 16×16 integer matrix multiply: sustained computation, and the hotspot the optimisation pipeline is demonstrated on |
| `debug_example.elf` | Source-level debugging: functions, loops, and locals |
| `csr_example.elf` | CSR reads and writes |
| `arm/hello.elf` | Cortex-M semihosting |
| `arm/irq_example.elf`, `arm/irqprobe.elf` | The NVIC, SysTick, and exception entry and return |
| `arm/peripheral_example.elf` | A chip profile's peripherals |
| `arm/numtest.elf` | Integer formatting, used as the optimisation pipeline's experiment subject |
| `arm/rtt_example.elf` | A working Segger RTT implementation in firmware |
| `arm/ns16550_example.elf` | A 16550 driver: divisor latch, loopback self-test, polled transmit |

Rebuilding the RV32 examples needs a `riscv32-unknown-elf` toolchain; the ARM
ones need `arm-none-eabi-gcc`. Both Makefiles pass `-ffile-prefix-map` so a
rebuilt binary records no build directory — `make check-clean` fails if one
does.

The four RV32 example binaries were built before that flag was in place, and
their embedded paths were replaced in the compiled files rather than by
rebuilding, since their toolchain was not available. `readelf` decodes their
line tables and symbols normally, and all four run; rebuilding them with a
toolchain would remove the asterisk.

## What the test suite does not need

Nothing outside the repository. The suite installs nothing, reaches no
network, and binds only loopback sockets for the GDB and RTT session tests.
Spike, Unicorn, `gdb-multiarch`, and the cross-compilers are used by
`make difftest`, `make gdb-smoke`, and the example Makefiles when they are
present, and every one of those degrades to a skip or a smoke test when they
are not.
