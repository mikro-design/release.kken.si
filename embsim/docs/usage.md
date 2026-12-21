# Usage guide

## Setting up the machine

### Memory

With no `--mem-region`, `embsim` grows the memory map to cover whatever the ELF
declares, falling back to a default layout of 128 KiB of flash at `0x00000000`
and SRAM at `0x20000000`.

Name the regions yourself when the image expects a particular map:

```bash
embsim firmware.elf \
  --mem-region=0x00000000:0x20000:flash \
  --mem-region=0x20000000:0x10000:sram
```

`--mem-region` takes `START:SIZE[:NAME]` and may be repeated. Regions may not
overlap. Giving any region switches off the automatic covering, so the map is
exactly what you asked for.

An address outside every region is MMIO. What happens there depends on the
policy:

| | Read | Write |
| --- | --- | --- |
| `--strict` (default) | load access fault | store access fault |
| `--permissive` | returns zero | discarded |
| `--detect` | returns zero, recorded | discarded, recorded |

### ISA

`--isa=rv32imac` states what the core implements. This is the operator's
channel, not the ELF's: MISA describes the hart, while an ELF's `Tag_arch`
describes one object file. When an image declares an extension the core does
not have, `embsim` warns rather than reconfiguring itself — narrowing MISA to
match an ELF would leave the core claiming an ISA it does not have, and change
`mepc` alignment with it.

The default RV32 machine supports Zcb. When you specify an ISA, include
`_zcb` to enable those compressed instructions. For example, `--isa=rv32imc`
traps on `c.lbu` and `--isa=rv32imc_zcb` executes it.

### Interrupts

`--irq=clint` gives the standard core-local interruptor at `0x02000000`:
`msip`, `mtimecmp`, and `mtime`. `--irq=plic` gives a simplified
platform-level controller whose sources are driven programmatically.

`wfi` with a CLINT configured models the sleep: the core stops clocking, the
timer fast-forwards to the next compare match, and the skipped cycles are
recorded separately as idle time rather than charged as executed instructions.

### Peripherals

`--uart-base=0x10000000` maps a UART model. Transmitted bytes reach the
console; `--uart-input=STRING` preloads what the firmware will receive,
understanding `\n`, `\r`, `\t`, and `\0`.

`--uart-model` chooses which one:

| | |
| --- | --- |
| `simple` (default) | A minimal polled UART laid out like the SiFive one: data, and a ready bit for each direction |
| `ns16550a` | The 16550 register set most bare-metal drivers are written against |

The 16550 model carries the divisor latch, the line and modem control and
status registers, the FIFO control register, and the scratch register, so a
driver that programs a baud rate and reads it back, or runs the loopback
self-test at start-up, gets the answers it expects. It has no baud generator,
no FIFO depth, and no interrupts. `--uart-stride=N` spaces its registers out
for the parts that do, which a device tree spells `reg-shift`.

Queued input survives a driver clearing the FIFOs: it stands for what is still
to arrive on the wire rather than for what is already in the device. In
loopback the receive pin is disconnected, so the driver reads back its own byte
and the queued input waits.

`examples/arm/ns16550_example.c` is a working driver for it.

## Running

`--run` executes immediately. Without it, and without `--no-gdb-server`, the
front end waits for a debugger: the program does not start until one says so.

A session driven entirely from GDB still produces its artefacts. When a
debugger detaches after the program has finished, the simulator stops serving
and writes the reports, capture, and coverage it was asked for. Detaching
part-way through leaves the port open for a re-attach instead.

Three limits bound a run:

```bash
embsim firmware.elf --run --max-steps=1000000    # retired instructions
embsim firmware.elf --run --max-cycles=5000000   # simulated cycles
embsim firmware.elf --run --timeout=30           # wall-clock seconds
```

Reaching any of them exits 3.

### Exit codes

| Code | Meaning |
| --- | --- |
| 0 | The program exited zero, signalled pass through `tohost`, or stopped at a breakpoint |
| 1 | A verification check failed, or the program exited non-zero |
| 3 | A limit was reached |
| 4 | The configuration or the host was at fault |
| 5 | The ELF could not be read |

A verification failure outranks the program's own status: firmware that exits
zero while its MMIO traffic diverged from a capture has not passed.

## Conformance and `tohost`

Compliance suites signal pass and fail by storing to a `tohost` location whose
address is not fixed. `--tohost=auto` finds the symbol in the image:

```bash
embsim tests/elfs/riscv-tests/rv32ui-p-add --tohost=auto --run --no-gdb-server
```

`--tohost=0x80001000` names it explicitly. A store there ends the run with the
stored word as the status — read back from memory rather than taken from the
store, so a 64-bit `tohost` written as two words reports the whole value.

## Observing MMIO

```bash
embsim firmware.elf --run --mmio-watch --svd chip.svd
```

prints each access as it happens, with the fields a write changed:

```
[mmio] WRITE 0x40023800 RCC->CR  = 0x00000001  (pc 0x08000112, cycle 47)
         HSION = on (1)  (internal oscillator enable)
[mmio] READ  0x40023800 RCC->CR  = 0x00000003  (pc 0x08000118, cycle 51)
[mmio] WRITE 0x40023800 RCC->CR  = 0x00010001  (pc 0x08000124, cycle 66)
         HSEON : off (0) -> on (1)  (external oscillator enable)
```

Only the fields that moved are printed. A driver's polling loop touches the
same register thousands of times, and repeating the whole decode each time
would bury the one write that mattered. The first write to a register states
its fields rather than inventing a previous value for them.

With an SVD loaded, two more things are checked and reported on the line below
the access:

- **An access the register's own policy forbids** — a write to a read-only
  register, a read from a write-only one. The SVD describes the hardware, so
  this is a driver bug the device itself would never report.
- **A write that sets bits no field covers.** Reserved bits are reserved
  because writing them is undefined, and the bit positions are named.

`--mmio-quiet` shows only accesses that changed a field or raised a warning,
which is what makes a polling loop readable. `--mmio-filter=RCC` and
`--mmio-filter-addr=0x40000000:0x40100000` narrow it further; a value seen
while a filter hides it is still remembered, so lifting the filter does not
turn it into a false change.

The run ends with the last value of every register it touched:

```
MMIO summary: 61 accesses shown, 3 registers touched
  0x10000000 UART0->DATA  = 0x0000000a
  0x10000008 UART0->STATUS  = 0x00000001
```

### Reports

```bash
embsim firmware.elf --run \
  --report-json=mmio.json \
  --report-html=mmio.html \
  --report-md=mmio.md \
  --report-csv=mmio.csv
```

Each report carries a per-register summary — reads, writes, the PC of the first
access, and the last value — and the full ordered access log.
`--report-max-accesses=N` caps the log; the report says how many were dropped
rather than quietly truncating.

They also carry what the log *says*, which is the part worth reading first:

```
## What the driver did

- Polled: 0x1000000c
- Written, never read: UART0->DATA
- Read, never written: UART0->STATUS, 0x1000000c

## Busiest registers

| Register | Address | Accesses | Reads | Writes |
| --- | --- | ---: | ---: | ---: |
| 0x1000000c | 0x1000000c | 841 | 841 | 0 |
| UART0->DATA | 0x10000000 | 64 | 0 | 64 |
```

- **Polled** is the same instruction reading the same address twice running,
  which is a driver waiting for a bit rather than reading a value.
- **Written, never read** means nothing checked what the device made of it.
- **Read, never written** is a status or identity register.
- **Read-modify-write pairs** are counted, since each is a place two writers
  could race.

The HTML report draws the busiest twenty as a bar chart and gives the timeline
a filter box, because a log of thousands of accesses is only readable once you
can narrow it to the peripheral in question.

## Capture and replay

```bash
embsim firmware.elf --run --mmio-capture=baseline.mmio
embsim firmware.elf --run --mmio-replay=baseline.mmio
```

Strict replay checks operation, address, width, value, PC, and cycle, and stops
at the first divergence:

```
INFO: Halted: mmio-replay-mismatch at access 130: value 0x7a != 0x71: 1
ERROR: MMIO replay diverged at access 130: value 0x7a != 0x71
```

A replay that ends with accesses the capture still expected also fails: the run
stopped early, so the firmware was not fully verified.
`--mmio-replay-relaxed` reports mismatches and keeps going.

## Coverage

```bash
embsim firmware.elf --run --cov-export=coverage.json
```

The export has a `summary` a CI gate can threshold on and the detail behind it:

```json
{
  "unique_basic_blocks": 75,
  "branch_taken": 19,
  "branch_not_taken": 53,
  "unique_mmio_registers": 4,
  "unique_exception_causes": 1
}
```

Both counts for a branch matter. A conditional that was only ever taken has
half its behaviour untested, and a summary that reported only hits would hide
that.

From inside a debug session, `monitor cov snapshot before`, a bit of running,
`monitor cov snapshot after`, then `monitor cov diff before after` shows what a
particular sequence reached.

### Gating on it

`embsim-covgate`, a development tool built from this repository (it is not in
the release archives), turns an export into a build failure:

```bash
embsim firmware.elf --run --cov-export=coverage.json
embsim-covgate --json=coverage.json \
  --min-basic-blocks=40 \
  --min-branch-taken=12 \
  --min-branch-not-taken=12 \
  --min-mmio-registers=4
```

It exits 1 and names every threshold that was missed. A run that executed
nothing fails even with no thresholds given, which is what makes the gate safe
to add to a job before anyone has tuned it.

Thresholds live with the gate rather than the run, so one export can be checked
against different minimums — what a nightly soak demands is not what a pull
request does.

## Assertions

An assertion file states what a driver should see, and the run stops at the
first access that disagrees:

```json
{
  "assertions": {
    "0x10000000": {
      "width": 4,
      "comment": "UART status: transmitter empty and idle",
      "read": {"value": "0x60"}
    },
    "0x10000004": {
      "read": {"sequence": ["0x48", "0x69"]},
      "write": {"value": "0x0a", "mask": "0x000000ff"}
    }
  }
}
```

An entry may also be a bare number, which is the short form for a read-only
assertion, and a file whose only section is `hw_stubs` is accepted as read
assertions — so a stub file can be promoted into an assertion file without
being rewritten.

```bash
embsim firmware.elf --assert=uart.json --assert-writes --run
```

A `mask` on a write narrows the check to the bits that matter, which is what
makes an assertion survive the reserved bits of a register changing. A
`sequence` answers successive reads with successive values, so a polling loop
can be walked through a state machine. A sub-word access reaches the register
asserted at its enclosing word or halfword.

Writes are absorbed into a shadow register file rather than faulting, and a
subsequent read returns what the driver wrote unless an assertion says
otherwise. `--assert-writes` additionally checks the values written.

`--assert-learn` inverts the workflow: instead of failing on an access the file
does not cover, it records one and writes the additions to `--assert-out`. The
loop is assert what you know, learn what you do not, and iterate.

## Execution traces

```bash
embsim firmware.elf --run --trace=run.trace                      # spike format
embsim firmware.elf --run --trace=run.txt --trace-format=detailed
embsim firmware.elf --run --trace=run.json --trace-format=json
embsim firmware.elf --run --trace=run.json --trace-format=perfetto --trace-compress
```

| Format | What it is |
| --- | --- |
| `spike` | `core 0: 0x... (0x...) mnemonic`, the format Spike's log uses |
| `detailed` | The above plus register writes and memory accesses |
| `json` | One object per instruction, for a script to consume |
| `perfetto` | Chrome trace-event JSON, which Perfetto's UI opens directly |

A whole-run trace is large, so narrow it:

- `--trace-mmio-only` keeps only instructions that touched MMIO
- `--trace-pc-range=START:END` keeps only one region of code
- `--trace-compress` writes the file as gzip, under the name you gave it

For the Perfetto format, `--trace-hz` sets the cycle rate the timestamps are
derived from and `--trace-counters-every=N` samples the counters into their own
tracks.

A timeline carries more than the instructions:

| Track or event | What it shows |
| --- | --- |
| `privilege` | The mode the core is in, sampled at every change |
| `trap` / `trap return` | Where a handler began and where it ended |
| `mmio read` / `mmio write` | Each access, with its address, value, and register |
| `uart tx` / `uart rx` | Console traffic, byte by byte |
| `rtt up` / `rtt down` | Debug-channel traffic, with a printable preview |
| `assert pass` / `assert fail` | Each assertion checked, with expected and got |
| `progress` | Instructions and cycles retired |
| Per-peripheral counters | Reads and writes against each peripheral |

Counter tracks are capped, because a timeline with a track per register in a
busy peripheral is unusable:

| | |
| --- | --- |
| `--perfetto-register-counters` | Draw a track per register as well (off by default) |
| `--perfetto-max-register-counters=N` | Draw at most N of them |
| `--perfetto-max-peripheral-counters=N` | Draw at most N peripheral tracks |
| `--perfetto-no-register-counters` | Draw none |
| `--perfetto-no-peripheral-counters` | Draw none |

When a cap leaves something out, the trace ends with a `counter tracks omitted`
event naming what it dropped — a timeline that silently omits a peripheral is
worse than one that says it did, since the reader would conclude the firmware
never touched it.

## Snapshots

```bash
embsim firmware.elf --run --max-steps=1000000 --snapshot-save=after-init.json
embsim firmware.elf --snapshot-load=after-init.json --run
```

A snapshot carries the registers, the CSRs, memory, the bus configuration and
its stubs, and the breakpoints. Memory is stored as its non-zero extents in
base64, so a snapshot of a 16 MiB machine that has touched 40 KiB is 40 KiB
rather than 16 MiB.

A snapshot describes state, not a machine: restoring one into a simulator
configured differently — a different memory map, different peripherals, a
different ISA — is refused rather than half applied. A load happens after the
ELF and the configuration, so the state it carries wins over whatever loading
the image put there.

## The terminal debugger

`--debug` opens a debugger in the terminal rather than waiting for GDB:

```text
$ embsim firmware.elf --debug
Interactive debugger. Type 'help' for commands.
core   0: 0x00000000 (0x21000117) auipc sp, 0x21000
(embsim) break 0x104
(embsim) continue
Breakpoint hit at 0x00000104
(embsim) until reg a0 0x20000000
(embsim) mem 0x20000000 32
```

| Command | |
| --- | --- |
| `step`, `s`, Enter `[N]` | One instruction, or N of them |
| `continue`, `c` | Until a breakpoint, a halt, or an error |
| `until pc <addr>` | Until the PC reaches an address |
| `until reg <name> <val>` | Until a register holds a value |
| `reg [name]` | The registers, or one of them |
| `mem <addr> [count]` | Memory as words; the count is in bytes |
| `break`, `delete`, `list` | Breakpoints |
| `mmio` | The MMIO accesses seen so far |
| `monitor <command>` | The same commands GDB's `monitor` runs |
| `snapshot save\|load\|list` | In-memory snapshots, named |
| `snapshot diff <a> <b>` | What changed between two of them |

The snapshots here are in memory and last for the session; they are for
comparing two moments of one run, which is what `snapshot diff` is for:

```text
(embsim) snapshot diff before after
Snapshot diff: before -> after
  counters.instr_count: 0x1 -> 0x6
  cpu.pc: 0x4 -> 0x94
  cpu.regs[2]: 0x21000000 -> 0x20ffffd0
  memory: changed
```

The session ends at `quit` or when its input ends, so a scripted session is
just a file of commands on standard input.

## RTT

Firmware using Segger RTT writes into a ring buffer in RAM described by a
control block it places there; a host finds the block by scanning for its
signature. No hardware is involved, which is why it works against a simulator.

```bash
embsim firmware.elf --run --rtt              # data on 4444
embsim firmware.elf --run --rtt-port=9090
embsim firmware.elf --run --rtt-openocd      # data on 4001, commands on 4444
```

Connect with anything that speaks telnet:

```text
$ telnet 127.0.0.1 4444
embsim RTT ready
```

What you type reaches the firmware's down buffer with telnet's option
negotiation stripped out and its line endings normalised. The channel is polled
from the run loop, so output appears while the program is running and is
drained once more when it stops.

The command channel speaks OpenOCD's vocabulary:

```text
> riscv rtt setup 0x20000000 0x1000
OK
> riscv rtt start
Control block found at 0x20000000
> rtt server start 9090
OK
```

`rtt setup` points the scan at a range and, if that range is not backed by
memory, maps it. `examples/arm/rtt_example.c` is a complete working firmware
example.

## Going faster

`--fast` switches off runtime coverage and per-instruction access tracking. It
is worth about 30% and costs the coverage export, the MMIO watch display, and
watchpoints. Use it for long soak runs, not for the runs you are gating on.
