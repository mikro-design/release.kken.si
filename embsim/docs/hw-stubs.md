# Hardware stub and configuration format

`--stub=FILE` loads a JSON document that can configure the machine and stand in
for hardware the simulator does not model. Every section is optional.

```json
{
  "strict": true,
  "timing": { "base_cycles": 1, "load_penalty": 2 },
  "branch_predictor": { "enabled": true, "entries": 16 },
  "memif": { "code": "cache:size=8192,line=32", "data": "flat:penalty=1" },
  "interrupt_controller": "clint",
  "memory_regions": [
    { "start": "0x00000000", "end": "0x00020000", "name": "flash" },
    { "start": "0x20000000", "end": "0x20010000", "name": "sram" }
  ],
  "hw_stubs": {
    "0x40021000": 1,
    "0x40021004": { "value": 0, "width": 4 },
    "0x40021008": { "sequence": [0, 0, 1], "hold_last": true, "width": 4 }
  },
  "func_stubs": { "0x08000400": 0 },
  "tohost_addr": "0x80001000",
  "tohost_size": 8
}
```

Addresses may be written as JSON numbers or as strings in any base.

## Hardware stubs

A stub is a value at an address. It is not a device model: it has no side
effects beyond the value it returns.

### Scalar

```json
"0x40021000": 1
"0x40021004": { "value": "0xff", "width": 4 }
```

`width` is the register width in bytes and defaults to 4. An access must fall
inside it; a wider one falls through to whatever else claims the address.

Sub-word reads and writes work as the bus would: a byte read at `base + 2` of a
word-wide stub returns byte 2 of its value, and a byte write updates that lane
alone.

### Sequences

A status register that becomes ready after a few polls:

```json
"0x40021008": { "sequence": [0, 0, 1], "width": 4 }
```

Successive reads return `0`, `0`, `1`, and then:

| | Behaviour after the sequence |
| --- | --- |
| default (`hold_last`) | keeps returning the last element |
| `"hold_last": false` | falls back to `value` |
| `"repeat": true` | starts over |

Holding the last value is the default because a status register that has
reached its ready state stays ready.

A **write retires the sequence.** The value written is what the next read
returns. Without that, a driver that writes a register and reads it back would
see the script instead of what it just wrote, which is the opposite of what the
test is checking.

## Function stubs

```json
"func_stubs": { "0x08000400": 0 }
```

An entry PC that returns a value instead of executing. The simulator sets `a0`
and jumps to `ra`. This replaces an entire call — a hardware initialisation
routine, say — which is what lets a driver test run without the peripheral the
routine talks to.

## Machine configuration

### `timing`

| Field | Default | Meaning |
| --- | --- | --- |
| `base_cycles` | 1 | Cycles charged per instruction |
| `load_penalty` | 0 | Extra cycles for a load |
| `store_penalty` | 0 | Extra cycles for a store |
| `branch_penalty` | 1 | A taken branch the predictor did not have |
| `mispredict_penalty` | 1 | The predictor had an entry and it was wrong |

### `branch_predictor`

| Field | Default | Meaning |
| --- | --- | --- |
| `enabled` | true | |
| `entries` | 8 | Branch target buffer size |
| `store_forward` | false | Allocate for forward branches too |
| `alias_word` | true | Two branches in one word share an entry |

`store_forward` is off by default, which is the backward-taken heuristic: a
loop branch is worth an entry and a forward branch guarding an error path is
not.

### `remote`

A peripheral that lives in another process, reached over a socket.

```json
"remote": {
  "base": "0x40000000",
  "width": "0x1000",
  "connect": "127.0.0.1:5555",
  "name": "counter",
  "timeout_ms": 10000
}
```

`connect` is `host:port` for TCP or `unix:/path` for a Unix socket. The
connection is made when the configuration is loaded, so a peripheral that is
not there is a startup error rather than a wrong value the first time firmware
touches the address.

Peripherals pool two ways, and they are different things.

**Several processes**, each its own connection, by giving a list. Unrelated
peripherals, each with its own state and its own failure — one dying does not
take the others with it:

```json
"remote": [
  { "base": "0x40000000", "width": "0x1000", "connect": "127.0.0.1:5555" },
  { "base": "0x50000000", "width": "0x100",  "connect": "unix:/tmp/rtl.sock" }
]
```

**Several spans on one connection**, with `regions`. A process modelling a
whole chip answers at more than one address and should not need a socket and a
second copy of its own state for each — these are register blocks of one
peripheral, not separate peripherals, and they share a view of themselves:

```json
"remote": {
  "connect": "unix:/tmp/soc.sock",
  "name": "soc",
  "regions": [
    { "base": "0x40000000", "width": "0x1000" },
    { "base": "0x50000000", "width": "0x100" }
  ]
}
```

Spans on one connection may not overlap: which one answered would otherwise be
an accident of registration order. The handshake advertises them all in
`regions`, and repeats the first as `base`/`width` so a peripheral that only
ever expected one keeps working.

What is on the other end is not this simulator's business: a Python model of a
part nobody has written a driver for, a cocotb testbench driving real RTL, a
script replaying a bench capture, a bridge to a board on a desk. Two worked
examples:

- `examples/remote-peripheral` — a hundred lines of ordinary Python that knows
  nothing about embsim beyond the protocol.
- `examples/cocotb-peripheral` — the same peripheral as Verilog, driven from
  firmware through a cocotb testbench. Its socket half does not import cocotb
  and is tested by `cargo test`; the RTL is checked by a Verilator testbench
  that needs no cocotb either.

#### The protocol

Newline-delimited JSON, one message per line, in both directions.

| | |
| --- | --- |
| `{"t":"hello","version":1,"base":...,"width":...,"name":...}` | → answered with the same shape. A version mismatch is refused at startup |
| `{"t":"read","addr":...,"size":...,"seq":N,"pc":...}` | → `{"t":"value","seq":N,"value":...}`. The `seq` must match |
| `{"t":"write","addr":...,"size":...,"value":...}` | **no reply** |
| `{"t":"sync","seq":N}` | → `{"t":"ack","seq":N}` |
| `{"t":"irq","line":N,"level":true}` | ← at any time, unprompted |
| `{"t":"reset"}` | → no reply |

The asymmetry is the design, and it is where this differs from a waveform
viewer's control protocol like Surfer's WCP — which is also JSON over a socket,
and a good model for the shape, but runs at human timescales. Memory-mapped
access is on the hot path: this simulator retires around ten million
instructions a second and a JSON round trip is around fifty thousand. So:

- **Reads block**, because the core cannot proceed without the value.
- **Writes are posted.** No reply is sent or waited for. A driver writes far
  more often than it reads, and this is where the round trips would have gone.
  One connection is an ordered stream, so a posted write has already reached
  the peripheral before any later read — nothing has to be synchronised to
  make that true.
- **Interrupts arrive unprompted**, so a peripheral is never polled to find out
  it wants attention. The simulator looks for them roughly every thousand
  cycles; a system call per cycle would cost more than the peripheral does.
- **`sync` is for a peripheral that processes asynchronously**, and is not sent
  on every access.

A peripheral that stops answering fails the access and is reported, after
`timeout_ms`. It does not hang the simulator, and it does not read as zero — a
dead peripheral returning zeros is indistinguishable from a register that
reads zero, which is the worst way for this to fail.

### `interrupt_router`

A peripheral numbers its own interrupt lines from zero and has no idea what the
chip around it wired them to. It should not have to: a UART model that knows it
is IRQ 5 on one part and IRQ 12 on another is a model of a board rather than of
a UART. That mattered little while every peripheral was written here and could
be told the right number; it matters now that one can be a process someone else
wrote.

```json
"interrupt_router": {
  "default": "drop",
  "routes": [
    { "from": "counter", "line": 0, "to": 17 },
    { "from": "uart", "to": 5 },
    { "line": 3, "to": 9, "enabled": false }
  ]
}
```

| | |
| --- | --- |
| `from` | The peripheral's name. Omitted, the rule matches any peripheral |
| `line` | The peripheral's own line number. Omitted, any line from that peripheral |
| `to` | The interrupt number the controller is told about |
| `enabled` | A route can be present and off, which is how a board describes a line that exists but is not fitted |
| `default` | `passthrough` (the default) delivers an unmatched line as its own number; `drop` refuses it |

The first matching route wins, so a specific rule goes before a general one. A
**disabled route still matches and stops**: "this line is not fitted" is a
decision, and falling through to a later rule would turn it into "try the next
idea".

With nothing configured, a line is delivered as its own interrupt number — what
happened before there was a router — so adding one cannot change an existing
configuration.

Two peripherals both calling something line 0 are two different interrupts. The
bus records which one raised it, which is what makes that distinguishable at
all; before, they were the same interrupt and no routing could have separated
them. Set `default` to `drop` once the routes are written down: an interrupt
nobody wired up is more likely a mistake than something to guess at, and the
router counts what it dropped so a line that never arrives can be told from a
line that never fired.

### `memif`

`code` and `data` each take a `kind[:key=value,...]` specification.

```
flat:penalty=2
cache:size=16384,line=32,ways=2,hit_cycles=1,miss_cycles=10,writeback_cycles=4
```

The default, if you say nothing, is `flat:penalty=0`: no cache and no cost.
Nothing is modelled that you did not ask for.

There is one cache model, described by its policies rather than by whose part
it is. The named kinds are **presets** -- a set of parameters under a short
name -- and not separate implementations:

| | |
| --- | --- |
| `cache` | `lookup=parallel, replace=lru`, word as wide as the line |
| `wp-icache` | `lookup=predicted, replace=predicted, word=4` |

so these two are the same cache:

```text
wp-icache:size=2048,line=32,ways=2,soft_cycles=1,hard_cycles=10
cache:size=2048,line=32,ways=2,lookup=predicted,replace=predicted,word=4,soft_cycles=1,hard_cycles=10
```

That matters because when they *were* separate implementations they drifted:
one counted every line an access touched and the other charged only for the
line the first byte was in, so an unaligned load was free in one model and not
the other. One implementation with switches cannot drift like that, and a
cache nobody has modelled is described rather than requested.

| Parameter | |
| --- | --- |
| `size`, `line`, `ways` | Geometry. Sets and line size must be powers of two |
| `lookup` | `parallel` reads every way at once. `predicted` reads the way the last access used and the others only if that misses |
| `replace` | `lru` evicts the least recently used. `predicted` evicts the way the last access used -- the *most* recent, the opposite of LRU |
| `fill_policy` | Which empty way a fill takes when more than one is empty: `lowest` or `predicted` |
| `word` | Width of a physical SRAM word |
| `hit_cycles` | A hit, or a hit in the predicted way |
| `soft_cycles` | A hit in a way the prediction did not name (`lookup=predicted` only) |
| `hard_cycles`, `miss_cycles` | A line fill. Two names for one number, because both are in use |
| `writeback_cycles` | Evicting a dirty line |
| `split_word_cycles` | Each extra SRAM word an access reads |
| `track_sets` | Report hard misses per set |

With `lookup=predicted` the prediction is **one piece of state for the whole
cache**, not one per set: the next access probes the same physical way as the
last one even when it indexes a different set. That is the point of way
prediction -- the saving comes from not powering the other ways, and that
choice is made once per access. Modelling it per set instead predicts
correctly far more often than any real predictor does, and it changes the hit
count, both miss counts, and which way a full-set fill replaces.

`track_sets=true` adds a hard-miss count per set, which is worth turning on
only when hunting a conflict between two hot lines.

`word` defaults to the line size for `cache` -- a model that says nothing
about the array -- and to four bytes for `wp-icache`. The array is read a word
at a time, so a four-byte instruction two bytes into a word
spans the pair -- invisible at line granularity, because both words are
usually in the same line and the tag lookup is the same, but a second read of
the array all the same. `word_fetches` and `split_word_fetches` count it.
`split_word_cycles` charges for it and is **zero by default**, because what it
costs is not known: the counters say how often it happens, which is the number
a compiler can act on and the number a measurement would be calibrated
against.

`fill_policy` picks which empty way a fill takes when more than one is empty:
`lowest` (the default) or `predicted`. This is an assumption rather than a
measurement. The two are indistinguishable on a warm cache and differ only
while it fills, but they leave the predictor pointing at different ways, so
they diverge on the next access to a different set and stay diverged. It is a
knob so that the question can be settled by measuring a part rather than by
whichever behaviour was written first.

### Reading the counters back

`show_stats` prints every counter a model has, one per line, as
`Code memory <counter>: <value>` and `Data memory <counter>: <value>`. That is
an interface, not a log line -- tools rank builds by reading those names -- so
it does not change without changing them too, and a test pins the exact
strings. A model whose only counter is its access count prints nothing, so a
reader that finds no lines can conclude there was no cache rather than
guessing whether the format moved.

The cycle numbers are placeholders. `hard_cycles=10` says a line fill costs
about ten times a hit; it is not measured from any part, and neither is
`soft_cycles`. Set them to whatever your own measurements say before reading
anything but a comparison out of the result.

A cache geometry that is not a power of two is a configuration error rather
than something to round: an index derived from a non-power-of-two set count
would not correspond to any cache a target could have.

### `interrupt_controller`

`"clint"`, `"plic"`, `"none"`, or an object with a `type` and options:

```json
"interrupt_controller": { "type": "clint", "base_addr": "0x02000000" }
```

## Generating a stub file

`--detect` records every unmodelled address a run touches, and
`--save-hw-accesses=FILE` writes a template:

```json
{
  "hw_stubs": {
    "0x10000008": {
      "value": 0,
      "access_type": "read",
      "access_count": 1663,
      "pc_locations": ["0x00000046"],
      "values_read": ["0x00", "0x00"]
    }
  }
}
```

`pc_locations` is the useful part: it names where in the firmware the access
came from, which is what tells you which register it is and therefore what
value the stub should return.
