# Using embsim from another project

For a tool that drives embsim rather than a person who runs it: a compiler
comparing two builds, a CI job gating on a regression, a script ranking
optimisations. What such a tool needs is a version it can pin, an output it
can parse, and a clear statement of what the numbers do and do not mean.

## Get a binary, not a build

Pin a release. A number that cannot be traced to a version is not evidence:

```bash
gh release download v0.2.1 --repo mikro-design/embsim -p 'embsim-linux-x86_64.tar.gz*'
sha256sum -c embsim-linux-x86_64.tar.gz.sha256
tar xzf embsim-linux-x86_64.tar.gz
./embsim-linux-x86_64/embsim --version
```

Verify before unpacking rather than after. A tarball that fails its own
checksum is not something to run and then check.

While the repository is private, the browser download URL returns **404**
without credentials — which reads as a missing file rather than a missing
token, and costs an afternoon if you take it at face value. The asset endpoint
is the one that works:

```bash
id=$(gh api repos/mikro-design/embsim/releases/tags/v0.2.1 \
     --jq '.assets[] | select(.name == "embsim-linux-x86_64.tar.gz") | .id')
gh api -H "Accept: application/octet-stream" \
     "repos/mikro-design/embsim/releases/assets/$id" > embsim-linux-x86_64.tar.gz
```

Either way needs a token with read access. Record the version you resolved in
whatever log holds the results.

## Configure the machine in one file

Everything about the modelled hardware goes in a stub file, passed with
`--stub`. That keeps a configuration under version control and diffable,
rather than spread across a command line:

```json
{
  "memif": {
    "code": "wp-icache:size=2048,line=32,ways=2,soft_cycles=1,hard_cycles=10",
    "data": "flat:penalty=0"
  }
}
```

[`hw-stubs.md`](hw-stubs.md) documents every section. The default, if you say
nothing, is `flat:penalty=0` — no cache and no cost. Nothing is modelled that
you did not ask for.

## The cache is parameters, not a menu

There is one cache model. `cache` and `wp-icache` are presets over it, so an
alternative hypothesis about a part is a configuration change rather than a
patch to this repository:

```json
"code": "cache:size=2048,line=32,ways=2,lookup=predicted,replace=lru,word=4,soft_cycles=1,hard_cycles=10"
```

That one asks whether a way-predicting cache evicts by age rather than by
prediction. Run both files, compare. `hw-stubs.md` has the parameter table.

This matters more than it looks: when the two caches were separate
implementations they drifted, and an unaligned load was free in one and not
the other. Nobody chose that and nothing caught it. One implementation with
switches cannot diverge that way.

## Read the counters back

The counters come back through the GDB stub's `monitor` commands, which is how
a script drives this without a person at a prompt: start embsim without
`--run` so it waits, connect, and send `monitor show_stats`. It prints one
counter per line, sorted:

```
Code memory model: code
Code memory accesses: 1
Code memory hard_misses: 0
Code memory hits: 1
Code memory invalid_fills: 0
Code memory misses: 0
Code memory nonsequential_hard_misses: 0
Code memory replacements: 0
Code memory sequential_hard_misses: 0
Code memory soft_misses: 0
Code memory split_word_fetches: 1
Code memory word_fetches: 2
Code memory writebacks: 0
```

That shape is an interface, not a log line. It is pinned by a test, and it
does not change without changing the tools that read it — because a parser
that stops matching reports *zero* rather than an error, and a silent zero is
worse than a crash. If you parse these, parse them as required fields when you
have configured a cache: a run that reports none had none.

A model whose only counter is its access count prints nothing at all, so
finding no lines means there was no cache rather than that the format moved.

## Measure a window, not a program

A timed window almost never starts at reset — firmware copies `.data`, zeroes
`.bss`, and runs board init first. `monitor reset_counter` zeroes the counters
and **deliberately leaves the cache warm**, so the window measures the machine
the firmware actually left behind:

```
monitor run_until_pc <start of the window>
monitor reset_counter
monitor run_until_pc <end of the window>
monitor show_stats
```

Clearing the contents instead would make the window colder than anything that
happens in practice. `monitor reset` does empty it, if that is what you want.

`monitor help` lists the rest: `run_steps`, `run_until_any_pc`, `load_elf` and
so on. These are monitor commands rather than commands of the terminal
debugger `--debug` opens — that is a different interface, for a person.

## What the numbers mean

**The cycle costs are placeholders.** `hard_cycles=10` is a round number
putting a line fill an order of magnitude above a hit. It is not measured from
any part, and neither is `soft_cycles` or `split_word_cycles`. Nothing here is
calibrated against hardware.

So a cycle total **ranks two builds of the same firmware**. It does not
predict a board. A change this model scores at a fraction of a percent can
cost ten times that in silicon, because the model counts events and the board
pays for them at a price the model was never told. Closing that gap needs the
exact flashed binaries and hardware measurements; it cannot be done from the
simulator side, and a report that presents a modelled percentage as a hardware
result is wrong in a way that is hard to catch later.

Counts are the durable part. `hard_misses`, `split_word_fetches` and the rest
are properties of the program, not of an assumed cycle cost — they are what a
compiler can act on and what a calibration would be fitted to.

### Assumptions worth challenging

Both are exposed as parameters because neither is derivable from what a warm
cache does, and both change the answer:

- **`fill_policy`** — which empty way a fill takes when several are empty.
  `lowest` or `predicted`. They differ only while the cache fills, but they
  leave the predictor pointing at different ways, so they diverge on the next
  access to a different set and stay diverged.
- **`replace`** — that a full set evicts the most recently read way rather
  than the least is a description, not a measurement.

## Ask for what you need

The counters above are what has been asked for so far. If you are modelling
something this does not expose, that is a reasonable thing to raise: the
useful cases have come from people running real workloads and finding the
model silent about the thing they cared about.
