# The ARM core

`embsim` runs Cortex-M images on this core when the ELF is an Arm one
(`--arch=arm` when there is no ELF to read). By default it models an ARMv7-M Cortex-M3
with the DSP extensions and an optional floating-point unit in both
precisions, which covers the profiles most Cortex-M firmware is built for.
`--cpu=cortex-m33` selects an ARMv8-M core with the security extension
instead.

Everything below the decoder is shared with the RV32 core: the same memory
map, the same MMIO bus and stubs, the same capture, replay, assertions,
coverage, tracing, snapshots, GDB stub, terminal debugger, and RTT. A workflow
written for one core works on the other.

## The core

- **Thumb-16 and Thumb-2**, including the load and store multiples, the
  register-controlled shifts, the saturating and bitfield instructions, the
  table branches, and the exclusive accesses with their monitor.
- **IT blocks**, with the condition state carried in xPSR and cleared correctly
  by a branch, an exception, or the last instruction of the block.
- **The exception model**: the stack frame push with its alignment adjustment,
  `EXC_RETURN` and the mode and stack it selects, banked MSP and PSP, priority
  grouping, tail chaining, late arrival, and the fault escalation to
  HardFault.

  This is checked against the architecture rather than against another
  simulator, because there is no other simulator to check it against: Unicorn,
  which the instruction-level differential uses, does not take M-profile
  exceptions at all. An `svc` is handed to an interrupt hook and execution
  continues at the next instruction, with no vector fetch, no stack frame and
  no `EXC_RETURN`; an undefined instruction and a faulting access come back as
  emulator errors rather than as HardFaults.

  So the reference is the ARMv7-M manual's own pseudocode -- `PushStack`,
  `ExceptionTaken`, `PopStack`, `ExceptionReturn`, and `ExecutionPriority` --
  written out again as a state transformer and compared against the simulator
  over randomised state: both stack pointers and their alignment, the mode,
  `CONTROL` including the floating-point context, the flags and the IT state,
  the whole register file, `VTOR`, `PRIGROUP`, the masking registers, and the
  active and pending sets. The check on entry is not only that the frame holds
  the right words but that no other word of memory changed, so a frame written
  at the wrong offset cannot pass by also writing the right values somewhere
  else.

  It found five things: the floating-point frame laid out below the basic one
  instead of above it, so a fault handler reading the stacked program counter
  at its fixed offset read `s6`; `CONTROL.FPCA` left set on entry, so a
  handler inherited a floating-point context that was not its own; the IT
  state restored by an exception return then advanced by the branch that
  returned; the stack-alignment flag left in xPSR after the return that
  consumed it; and priority grouping stored in `AIRCR` but never used, so two
  interrupts in the same group preempted each other.
- **The NVIC**: enable, pending, active, and priority registers, priority
  grouping through the SCB's AIRCR, BASEPRI, PRIMASK, and FAULTMASK.
- **The DSP extensions**: the saturating additions and their doubling forms,
  the parallel byte and halfword arithmetic in all six flavours -- plain,
  saturating and halving, signed and unsigned -- the halfword and dual
  multiplies with their accumulating and long forms, the most-significant-word
  multiplies with their rounding variants, packing, selection, the sum of
  absolute differences, and the halfword saturations. `APSR.Q` is sticky and
  `APSR.GE` carries one bit per lane, which `SEL` reads.

  One deliberate divergence from the reference the differential compares
  against. `SMLAD` and its relatives compute the whole expression -- both
  products and the accumulator -- and check the result once, which is what
  the architecture's own description does. QEMU checks the two additions
  separately and so reports saturation where the products overflow but the
  accumulator brings the total back into range. A filter accumulating near
  the top of its range would set the flag on almost every sample under that
  reading, which would make it useless; the conformance suite pins the
  behaviour this one has.
- **SysTick**: reload, current value, the count flag, and the interrupt.
- **The memory protection unit**: eight regions with their sizes, access
  permissions, execute-never bit and subregion masks, the rule that the
  highest-numbered region wins where two overlap, `PRIVDEFENA` and
  `HFNMIENA`, and the MemManage faults a violation raises -- `DACCVIOL` with
  the address in `MMFAR`, `IACCVIOL` for a fetch, and `MSTKERR` and
  `MUNSTKERR` when it is the exception stacking that is refused.

  A stacking violation escalates to HardFault here rather than taking
  MemManage first. The architecture would take MemManage, whose own entry
  pushes a frame to the same stack that just refused one and escalates when
  that fails too; with a stack guard region -- which is what produces this --
  the two paths end in the same place, and this one cannot recurse.
- **The SCB**: CPUID, ICSR, VTOR, AIRCR, SCR, CCR, the handler priorities, and
  the configurable fault status registers.
- **Floating point, single and double precision**: the arithmetic, the four
  accumulate forms, the comparisons, the conversions between the two
  precisions and to and from integers, the loads and stores including the
  multiple-register forms, `VMOV` between core registers and either one
  double or two singles, the `MVFR0` and `MVFR1` feature registers, and CPACR
  gating, on the same soft-float backend the RV32 core uses.

  Sixteen double-precision registers, which is what every M-profile part that
  has them has. They alias the thirty-two single-precision ones -- `d3` is
  `s6` and `s7` together, low half first -- so the two views are the same
  bytes seen two ways rather than two sets of state to keep in step. An
  encoding naming `d16` or above is undefined rather than an alias.

  Unicorn's M-profile unit is single-precision only, so the double-precision
  half has no second implementation to be compared against. The evidence is
  instead a decomposition: the arithmetic is the shared soft-float, checked
  against an exact arbitrary-precision reference; the layer ARM puts around it
  is written out again from the rules and compared over ten thousand random
  operand-and-mode combinations; and the encodings are checked by a
  conformance program the toolchain assembles, so a mistake in the hand-built
  encodings the randomised test uses cannot hide in both.

### Where ARM floating point differs from RISC-V

The two architectures share a soft-float backend but not their rules, and the
differences are the kind that produce a plausible wrong answer rather than an
obvious one:

- **NaNs propagate.** ARM delivers the first signalling NaN operand with its
  quiet bit set, or failing that the first quiet NaN, keeping the sign and
  payload the program put there. RISC-V replaces every NaN result with one
  canonical value. Only an operation with no NaN operand at all produces the
  default NaN.
- **The accumulate forms are not fused.** `VMLA` is a multiply and then a
  separate addition -- two roundings -- and each negation is applied to an
  operand before the addition rather than to its result, which is what decides
  the sign of a propagated NaN.
- **A NaN converts to zero.** `VCVT` to an integer delivers zero and raises
  invalid; RISC-V delivers the largest value of the destination type.
- **Flush-to-zero.** With `FPSCR.FZ` set, a subnormal operand is replaced by a
  zero of the same sign and IDC is raised, and a result below the smallest
  normal is replaced by a zero of its own sign and UFC is raised. A flushed
  result is *not* inexact: the flush replaces the rounding, so whatever the
  rounding would have reported never happened.
- **Default-NaN mode.** With `FPSCR.DN` set, every NaN result is the default
  NaN whatever the operands were.
- **FPSCR has bits this profile does not implement.** The exception-enable
  bits, because there are no trapped exceptions, and Stride and Len, because
  there is no vector mode. They read as zero however they are written.

## TrustZone

`--cpu=cortex-m33` (or `cortex-m23`, `cortex-m55`, or `v8m`) builds the core
with the ARMv8-M security extension. Without it the core is a Cortex-M3 and
behaves exactly as it did before: the profile gates the whole extension, so a
run that does not name it cannot be affected by any of this.

- **The attribution unit.** An eight-region SAU with the base and limit
  registers at `0xE000EDD0`, and a configurable fixed unit alongside it. The
  two are combined with the more secure answer winning, so software cannot
  relax what the silicon decided. An address no region covers is Secure, which
  is what makes a half-configured system closed rather than open.
- **Two worlds.** MSP, PSP, MSPLIM, PSPLIM, CONTROL, PRIMASK, BASEPRI,
  FAULTMASK and VTOR are banked, and the whole set swaps at once on a crossing:
  a half-swapped state would let one world read the other's stack pointer.
  `MRS`/`MSR` reach the other world's copy through the `_NS` aliases, from
  Secure state only.
- **The transitions.** `SG` in a Non-secure callable region is the only way
  into Secure code from outside it, and it records in the link register that
  the caller was Non-secure. `BXNS` goes back out; `BLXNS` calls out, leaving
  the return address on the Secure stack where the callee cannot reach it and
  a token in the link register instead. The token brings it back, and a frame
  whose integrity signature does not check out is refused.
- **`TT`, `TTT`, `TTA` and `TTAT`.** What a Secure function asks about a
  pointer it was handed, before it dereferences it. The security fields
  answer from Secure state only: the map of what is Secure is itself Secure.
- **SecureFault**, exception 7, with `SFSR` and `SFAR`: a Non-secure access to
  Secure memory (`AUVIOL`), an entry that is not a gateway (`INVEP`), an
  invalid return (`INVER`), and a bad integrity signature (`INVIS`).
- **The stack limits.** `MSPLIM` and `PSPLIM` fault instead of letting a
  stack run past its end, on a call and on an exception frame alike.
- **The exception model.** Every exception has a world it is delivered to:
  SecureFault is always Secure, `AIRCR.BFHFNMINS` hands BusFault, HardFault
  and NMI over, `NVIC_ITNS` aims each external interrupt one at a time, and
  the banked ones belong to whichever world raised them. The frame goes on the
  stack of the world that was interrupted, and the handler runs on the target
  world's stack, from the target world's vector table.

  Crossing out of the Secure world into a handler that is not entitled to see
  it pushes the callee-saved registers and their integrity signature as well,
  and then empties the register file -- the general registers, the condition
  flags, and the whole floating-point unit. `EXC_RETURN` records all of it:
  which world the frame is on, which world the handler is in, whether the
  additional context is there, and whether the floating-point context is. The
  return checks that the handler is in the world it claims, that a frame
  carrying the additional context is on the Secure stack, and that the
  signature is the one entry wrote.
- **`CLRM`, `VLSTM` and `VLLDM`**, and `NSACR`, which is the Secure world's
  decision about whether the Non-secure world has a floating-point unit at
  all.
- **The Non-secure alias of the register block** at `0xE002E000`, which is how
  Secure code builds the other world's vector table, stack and protection
  regions before handing over.
- **PMSAv8**, banked, one unit per world. A region is a base and a limit
  rather than a power-of-two span, so it can be any multiple of thirty-two
  bytes and needs no alignment beyond that; the subregions are gone with the
  size field that made them necessary; the permission field is two bits; and
  the memory type moves out into an index into `MPU_MAIR0`/`MPU_MAIR1`.
  Overlapping regions stop being a feature and become an error the
  architecture leaves unpredictable, and the reading that cannot hand out
  access the table did not mean to grant is no access.

  Which form the unit has follows the profile, because it has to: the
  registers are at the same addresses in both and several of their fields
  overlap by coincidence -- `MPU_RLAR.EN` sits where `MPU_RASR.ENABLE` does,
  and the limit sits across the size and subregion fields -- so a table
  written for one and read with the other's rules produces plausible nonsense
  rather than an obvious failure.

  The attribute registers are held so software reads back what it wrote.
  Nothing else is done with them: they describe cacheability and device
  ordering, and there are no caches here to describe.

- **The banked system control block.** Two worlds means two of everything the
  exception model reads: the system handler priorities, `SHCSR`, the fault
  status registers, `CCR`, `SCR`, `VTOR`, `AIRCR.PRIGROUP`, and a SysTick
  apiece -- both of which run, because a timer whose period depended on how
  long the other world happened to execute would be exactly the coupling
  banking exists to remove.

  Arbitration is the part that cannot be done by swapping. An exception
  pending in the world that is *not* running is still pending, so the priority
  comparison sees both worlds at once and entry follows whichever it chose.
  `AIRCR.PRIS` moves every Non-secure priority into the bottom half of the
  range, which is how the Secure world stays in front without having to agree
  a numbering with software it does not trust.

  What is deliberately *not* banked: there is one interrupt controller, aimed
  a line at a time by `NVIC_ITNS` -- and Non-secure accesses to its enables,
  pending bits and priorities read as zero and are ignored for every line it
  does not own, since the shared registers would otherwise say which
  interrupts the Secure world has armed. And there is one BusFault with one
  `BFAR`, because there is one bus.

- **Lazy floating-point context preservation.** With `FPCCR.LSPEN` clear,
  `VLSTM` stores the context and empties the unit there and then. With it set
  the store is only *promised*: the space is reserved, `FPCAR` records where,
  and the registers keep their values until something actually uses the unit.

  The promise is worth making because most Non-secure callees never touch
  floating point, and for those the whole transfer -- thirty-four words out
  and thirty-four back -- never happens: `VLLDM` cancels it by clearing one
  bit. It is safe because the values only have to be gone before another
  context can read them, and the only way to read them is to use the unit,
  which is where the deferred store is made. `FPCCR.S` records which world
  promised it, so the store goes through that world's view of memory rather
  than the one that happened to trigger it.

What is not there: `CLRM` is an ARMv8.1-M instruction rather than a v8.0-M
one, and is accepted whenever the profile is selected. Exception entry stacks
the floating-point frame eagerly; only `VLSTM` takes the lazy path.

Unicorn's Cortex-M33 executes `SG`, `BXNS`, `BLXNS` and `TT`, so those are
compared against it by the differential harness (`--cpu=cortex-m33`). It does
not map the private peripheral bus at all, so in Unicorn the attribution unit
can never be programmed and every address stays Secure for the whole of a run:
its core never changes security state, never banks a register, and never
raises a SecureFault. It does not take M-profile exceptions either, so none of
the exception model can be compared against it. It rejects `CLRM` outright,
and it accepts `VLSTM` and `VLLDM` and then does nothing -- the lazy choice,
which is as architectural as the eager one, so comparing the two would report
a difference that is not a disagreement.

All of that is checked against the architecture instead, over randomised
region tables and randomised machine state, and by a conformance program the
toolchain builds for a real Cortex-M33: it programs the attribution unit,
enters the Secure world through a gateway, calls out through `BLXNS`, and
holds eight registers across an interrupt aimed at the other world.

## Semihosting

`bkpt 0xAB` is treated as a semihosting call by default: `SYS_WRITE0`,
`SYS_WRITE`, `SYS_WRITEC`, `SYS_READC`, `SYS_OPEN`, `SYS_CLOSE`, `SYS_SEEK`,
`SYS_FLEN`, `SYS_ISTTY`, `SYS_CLOCK`, `SYS_TIME`, `SYS_ERRNO`, and the two exit
calls. `--no-semihosting` turns that off, and every `bkpt` then becomes a real
breakpoint.

That is how the bundled examples print:

```c
#include "semihost.h"

int main(void) {
    sh_write0("Cortex-M hello from embsim\n");
    sh_exit(0);
}
```

## Chip profiles

`--target=NAME` installs a profile, which maps a part's peripherals so a driver
written for it runs without a stub file:

| Profile | What it maps |
| --- | --- |
| `generic` | The Cortex-M system region only: NVIC, SysTick, SCB |
| `nrf52` | CLOCK, GPIO, UARTE, three TIMERs, two RTCs, SPIM, TWIM |
| `stm32f1` | RCC, four GPIO ports with their configuration registers, USART1, TIM2, DMA1, SPI1, I2C1 |
| `stm32f4` | RCC, four GPIO ports, two USARTs, three TIMs, DMA2, SPI1, I2C1 |

The models are partial by intent: they carry enough state for a driver's
initialisation and polling loops to make progress and be observed, not enough
to be a datasheet. Anything a profile does not model is still reachable through
`--stub`, `--detect`, and the assertion engine.

## Memory

With no `--mem-region`, the map is grown to cover what the ELF declares,
falling back to 512 KiB of flash at `0x00000000` and 128 KiB of SRAM at
`0x20000000`.

A segment is loaded at its **physical** address. A Cortex-M `.data` section is
linked to run from RAM and stored in flash, and the startup code copies it
across; loading it at the virtual address as well would let that copy overwrite
it with whatever the unwritten flash held. (The Python original did exactly
that, which is why its initialised variables read as zero.)

The initial stack pointer and reset vector are read from the vector table at
the image's base, as the hardware reads them.

## Debugging

```bash
embsim firmware.elf                  # GDB stub on port 3333
embsim firmware.elf --debug          # the terminal debugger
```

```text
$ gdb-multiarch firmware.elf
(gdb) target remote localhost:3333
```

The target description advertises `org.gnu.gdb.arm.m-profile`, its `.vfp`
extension when the VFP is present, and `org.gnu.gdb.arm.m-system` for the
special registers. GDB validates a description against the feature names it
knows and falls back to a built-in layout if it does not like one, so the names
matter more than they look: a wrong one produces a register file that silently
does not match what the stub transfers.

## Building the examples

The bundled Cortex-M examples are built with `arm-none-eabi-gcc`:

```bash
arm-none-eabi-gcc -mcpu=cortex-m3 -mthumb -nostdlib -nostartfiles -Os -g \
  -fno-tree-loop-distribute-patterns \
  -ffile-prefix-map="$PWD"=. \
  -T examples/arm/link.ld -o examples/arm/hello.elf \
  examples/arm/startup.c examples/arm/hello.c
```

`-ffile-prefix-map` keeps the build directory out of the debug info. A binary
built without it records the absolute path it was compiled in, which is not
something to commit; `make check-clean` fails the build if one does.

`-fno-tree-loop-distribute-patterns` keeps the compiler from turning a copy
loop into a call to `memcpy`, which a freestanding image has no library to
provide.
