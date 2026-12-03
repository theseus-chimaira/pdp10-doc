# GCC PDP-6 execution-price adapter v1

Date: 2026-12-03. GCC commit 3976f2c7; testkit commit 4fe20491.

## Scope

GCC is the sole consumer of compiler execution prices. KCC remains
unchanged and is retained as a workload for validating timing models.
The processor completion order remains PDP-6, KA10, KS10, KI10, KL10.
This adapter is a limited integration milestone, not a complete price
table or a release of the source-complete timing model.

## Integration

pdp10_speed_cost_v1 in gcc/config/pdp10/pdp10.c is called from two
RTX_COSTS case groups. It returns -1 for unsupported expressions,
preserving their original cost logic. The first implementation
accepts ordinary SImode SET expressions with a register first operand,
and a supported register or constant second operand. It excludes
extended addressing, size optimization, other architecture/tuning
targets and the implicit portable default. Explicit base architecture
with PDP-6 tuning is accepted. A different explicit tune overrides
the PDP-6 architecture selection.

The nominal IT0-to-IT0 ticks are normalized to the GCC cost units:
ceil(4*ticks/4351), with 4351 the measured AC-to-AC MOVE.
This upward conversion and the conservative unknown arithmetic
carry term are initial scalar policy choices, not calibrated
hardware measurements.

| Expression | Operand | Ticks |
| --- | --- | ---: |
| PLUS (ADD) | AC | 5701 |
| MINUS (SUB) | AC | 5901 |
| PLUS (ADDI) | nonnegative 18-bit constant | 5321 |
| PLUS (SUBI) | negative 18-bit constant | 5521 |
| AND/IOR/XOR | AC | 4831 |
| AND/IOR/XOR | unsigned 18-bit constant | 4451 |
| ASH/LSH/ROT | ordinary constant count | 4650 + 75*count |

Rotation counts use the shorter equivalent direction. ADD and SUB
include the verified maximum 705-tick arithmetic carry allowance.
Sources are the testkit PDP6-PRICE-FORMS, PRICE-CONTROL and
PRICE-ADDSUB-MODEL 20261203 V1 manifests. The existing MULT/DIV
costs include semantic and register-pressure constraints on RTL
expansions; no single hardware instruction price replaces these.
No changes to the portable ISA selection, instruction templates,
register layout, KCC or emulator are part of this commit.

## Validation

Private baseline and candidate builds use a common snapshot of
GCC 56e328d3 with the already-present unrelated native-subtraction
working-tree edits in pdp10.h and pdp10.md. The candidate adds
only the pricing adapter. Neither the installed compiler nor
the existing build directories were modified. The source commit
excludes the unrelated edits; a clean-commit-only build was not
separately executed.

Both builds pass the same 372 PDP-6 GCC semantic cells (32 native,
340 base, all registered optimization levels). Generated assembly,
opcode counts and per-cell timing are identical. Each build executes
1213389 intervals and 8152406869 nominal ticks. The comparison
therefore establishes no observed regression and no observed
optimization gain for this sample selection.

A direct debugger check of the first call from rtx_cost returns
6 for -march=pdp6 -O2 and for -march=base -mtune=pdp6 -O2.
It returns -1 for -march=base -O2, -march=ka10 -O2,
-march=pdp6 -Os and -march=pdp6 -mtune=ka10 -O2.
The targeted compile probe for PDP-6, base, KA10, KI10, KS10
and KL10 at O2/Os also produces identical assembly across builds.

Evidence: HOME/tmp/gcc-pdp6-price-v1.Uz0Xr3xM.
The candidate is not installed into PDP10_PREFIX.

## Remaining

Extend the source-derived inventory and the compiler-facing adapter
to all required forms, including expansion-aware MULT/DIV, moves,
memory addressing, byte operations and floating point. Establish a
common offline price generation and scalar selection policy rather
than scattering costs. Preserve size-first optimization and existing
semantic guards. Require complete coverage and comparative semantic,
size and timing gates before declaring a processor price model
ready for deployment. No corresponding KCC integration is planned.
