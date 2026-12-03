# GCC PDP-6 execution-price adapter v4

Date: 2026-12-03. GCC commits 6f517f8c and 60f5eebb;
testkit commit 78d2e123.

## Scope

GCC remains the sole compiler price consumer. V4 extends the
ordinary Type 166 speed cost adapter to unsigned SImode DIV/MOD
and selected register-pair 71-bit arithmetic and constant shift
expansions. Other processors, portable defaults without explicit
PDP-6 tuning, -Os, wider division, and unsupported RTL forms retain
their previous price rules.

## Legality versus profitability

The original low UDIV/UMOD cost discouraged generic reciprocal
multiplication because a normalized 71-bit DImode value cannot
represent every 72-bit product. Increasing the execution estimate
without an independent correctness constraint could admit that
expansion. The new TARGET_NO_RECIPROCAL_HIGH_PART hook in
expand_mult_highpart explicitly declines SImode reciprocal
high-product expansion for the active Type 166 speed profile with
71-bit DImode. It is conservative for signed as well as unsigned
reciprocal calculations; this is not a new high-product algorithm.
The generic default is false and other target profiles retain their
existing behavior. The previous positive-constant direct division
hook and fallback costs remain in place.

## Scalar estimates

The generated pdp6-prices-v4.h imports v3. Its fixed components
come from the versioned CONTROL and ADDSUB-MODEL manifests.
The testkit generator derive-gcc-pdp6-prices-v4.py can verify the
header with --check. The GCC build requires no Python or emulator.

Unsigned division estimates include the positive-divisor DIV
sequence with dividend-pair setup, sign-bit clearing, the v2
arithmetic allowance and result copy. The general divisor path
includes its special +1 handling and high-bit compare path;
the longer ordinary path is selected. Memory operands include
the forced word load where applicable. These are scalar tuning
estimates before reload, not exhaustive latency bounds.

The DI estimates include the actual register-pair ADD, SUB and
MUL templates, carry branch and sign normalization, and possible
register copies. SUB uses the longer portable complement/add
estimate for both native and portable configurations; the initial
implementation depended on a macro belonging to concurrent
uncommitted native-subtraction work. The follow-up commit removes
this dependency. Constant shifts from 0 through 70 use the
combined shift base and per-position term, plus the packing and
sign-restoration sequences applicable to the template. Variable
counts, nonregister DI arithmetic operands and wider division
are not covered by this addition.

## Validation

The private v3 binary was preserved as baseline; the v4 compiler
was built using the same private source and build directory.
Both builds contain the same unrelated native-subtraction
working-tree edits. The pricing commits exclude those edits.
A clean-commit-only compiler build has not been run.

The expanded selection contains 171 registered sources. Four
unregistered imported sources were excluded after the runner
rejected the initial selection before executing it. The new
fixture gcc-pdp6-price-wide-v4.c checks 71-bit addition,
subtraction, multiplication, and left/right shift boundaries
using independently computed modular expected values.

Both the v3 baseline and final v4 candidate pass all 724 cells.
All paired assembly, measured execution ticks and decoded
object/resident sizes are identical.

| Metric | V3 | Final V4 |
| --- | ---: | ---: |
| Semantic passes | 724 | 724 |
| Instruction intervals | 3856461 | 3856461 |
| Logical ticks | 27133854858 | 27133854858 |
| Summed object words | 387884 | 387884 |
| Summed resident words | 812016 | 812016 |

The initial v4 candidate also passed all 724 cells. The complete
regression was repeated after removing the macro dependency.
A debugger check on the initial v4 build returned null from
expand_mult_highpart for large-constant division, and the unsigned
cost helper returned 93124 ticks (0x16bc4). The initial multi-CPU
O2/Os compile comparison was identical. No additional optimization
gain is demonstrated by this suite. Generator verification and
ownership audit passed (663 scripts, zero issues).

Evidence: HOME/tmp/gcc-pdp6-price-v4.MoMj3mr3.
Final candidate: cc1-candidate-v4-3.
Candidate not installed. No KCC or emulator modification.

## Remaining

Price reachable wider division and other runtime expansions,
nonregister multiword arithmetic, memory-result and byte
instructions and indirect addressing. Complete the source-derived
instruction-form inventory and coverage gate. The static floating
ADD/SUB model and scalar policy still require improvement.
PDP-6 remains active before KA10, KS10, KI10 and KL10.
